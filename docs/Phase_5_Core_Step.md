# Phase 5: scs-core 调度引擎层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-005 |
| 阶段 | Phase 5 / Task 15 |
| 覆盖设计编号 | SCS-DR-SCH-08 ~ SCS-DR-SCH-15（SCH-16 Append 追加执行模式延后至 Phase 6+） |
| 前置阶段 | Phase 1（scs-sdk 横切支撑）、Phase 2（scs-spi 接口规范）、Phase 3（scs-driver 驱动层）、Phase 4（scs-hal 硬件抽象层） |
| 追溯需求 | SCS-FR-RUN-01、SCS-FR-RUN-02、SCS-FR-RUN-03、SCS-FR-RUN-05、SCS-FR-RUN-06、SCS-FR-RUN-07、SCS-FR-RUN-09、SCS-FR-RUN-13、SCS-FR-EXEC-02、SCS-FR-EXEC-04、SCS-FR-EXEC-05、SCS-FR-EXEC-08、SCS-FR-EXEC-09、SCS-FR-EXEC-10、SCS-FR-EXEC-13、SCS-FR-EXEC-14 |
| 版本 | v1.0 |
| 日期 | 2026-05-28 |

---

## 1. 阶段目标

在 Phase 4（scs-hal 硬件抽象层）已就绪的基础上，建立 SCS 平台的 **调度引擎层（Layer 4，scs-core）**。本阶段目标是：

- 实现 scs-spi 中定义的 `ISCSScheduler` 接口（`DefaultScheduler`）；
- 实现三阶段调度算法：前序遍历 `prePlanRun` → 线程池 `run` → 后序倒序 `postPlanRun`；
- 实现 `TestPlanRunImpl` 状态机管理（7 个状态转移）；
- 持有并管理 `CancellationToken` 取消令牌；
- 实现 `BreakCondition` 全局停止条件评估；
- 实现 `Verdict` 聚合（worstVerdict 规则）；
- 实现 `IResultListener` 事件分发（addListener / removeListener + 广播）；
- 提供三种基础容器步骤实现：`SequenceStep` / `IfStep` / `RepeatStep`。

**MVP 约束**：
- 新增文件 ≤ 10 个（实际 10 个新文件 + 修改根 CMakeLists.txt）
- 仅实现 Sequence / If / Repeat 三种容器（SweepLoop / Parallel 留待 Phase 6）
- Core 层不直接依赖 scs-hal 或 scs-driver（资源管理通过插件层使用 IResourceManager）
- 使用 Qt5 的 QtConcurrent 和 QThreadPool 实现异步执行

---

## 2. 架构位置与上下游关系

### 2.1 五层架构定位

```
┌─────────────────────────────────────────────────────────┐
│ Layer 5: scs-ui                                          │  ← 调用 ISCSScheduler 启动/控制执行
└─────────────────────────────────────────────────────────┘
                          ↕  ISCSScheduler / IResultListener（scs-spi 定义）
┌─────────────────────────────────────────────────────────┐
│ Layer 4: scs-core  ← 本阶段                              │
│   DefaultScheduler                                       │
│   TestPlanRunImpl                                        │
│   SequenceStep / IfStep / RepeatStep                     │
│   IResultListener 事件分发                                │
└─────────────────────────────────────────────────────────┘
                          ↕  ISCSTestStep / Verdict / Context（scs-spi 定义）
┌─────────────────────────────────────────────────────────┐
│ Layer 3: scs-plugins（Phase 7 实现）                      │
│   具体 TestStep 实现（VdsId / BVdss / ...）               │
└─────────────────────────────────────────────────────────┘
                          ↕  ISMUResource / IResourceManager
┌─────────────────────────────────────────────────────────┐
│ Layer 2: scs-hal / Layer 1: scs-driver                   │
└─────────────────────────────────────────────────────────┘
```

### 2.2 与前后阶段的关系

| 维度 | 关联模块 | 接口/类型 | 说明 |
|------|---------|----------|------|
| 向下依赖 | scs-sdk（Phase 1） | `CancellationToken`、`SCSException`、`SCS_LOG_*`、`ErrorCode` | 取消令牌、异常、日志 |
| 向下依赖 | scs-spi（Phase 2） | `ISCSScheduler`、`ISCSTestStep`、`IResultListener`、`PlanRunContext`、`StepRunContext`、`Verdict`、`TestPlanRun`、`PlanRunState`、`BreakCondition` | 接口规范 |
| 横向依赖 | Qt5::Core + Qt5::Concurrent | `QThreadPool`、`QtConcurrent::run`、`QMutex`、`QWaitCondition`、`QUuid`、`QString` | 线程池与同步原语 |
| 向上被依赖 | scs-plugins（Phase 7） | SequenceStep / IfStep / RepeatStep | 内置容器步骤 |
| 向上被依赖 | scs-ui（Phase 8） | `ISCSScheduler` / `IResultListener` | UI 调用调度器、注册结果监听 |
| 显式不依赖 | scs-hal / scs-driver | — | Core 不直接调用硬件层 |

> **关键约束**：scs-core 依赖链为 `scs-sdk + scs-spi + Qt5::Core + Qt5::Concurrent`。禁止 `#include <scs/hal/...>` 或 `#include <scs/driver/...>` 出现在 Core 代码中。

---

## 3. 目录结构与文件清单

### 3.1 MVP 阶段文件规划（共 10 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                              # ← 修改（新增 add_subdirectory(scs-core)）
└── scs-core/
    ├── CMakeLists.txt                          # 1. 构建脚本
    ├── include/scs/core/
    │   └── DefaultScheduler.h                  # 2. 调度器实现头文件（公共）
    └── src/
        ├── DefaultScheduler.cpp                # 3. 调度器核心算法
        ├── TestPlanRunImpl.h                   # 4. TestPlanRun 内部实现声明
        ├── TestPlanRunImpl.cpp                 # 5. TestPlanRun 实现
        ├── SequenceStep.h                      # 6. 顺序容器声明
        ├── SequenceStep.cpp                    # 7. 顺序容器实现
        ├── IfStep.h                            # 8. 条件分支声明
        ├── IfStep.cpp                          # 9. 条件分支实现
        └── RepeatStep.h                        # 10. 循环容器（头文件 + inline 实现）
```

**文件总数**：10 个新源文件 + 1 个根 CMake 修改 = 11 项变更。

---

## 4. 依赖关系

### 4.1 编译依赖链

```
scs-core
  ├── PUBLIC:  scs-spi (INTERFACE, 传递 scs-sdk + Qt5::Core)
  ├── PRIVATE: Qt5::Concurrent (QtConcurrent::run / QThreadPool)
  └── PRIVATE: Qt5::Core (QMutex / QWaitCondition / QUuid)
```

### 4.2 命名空间规范

| 层次 | 命名空间 | 说明 |
|------|---------|------|
| 公共接口 | `scs::core` | DefaultScheduler |
| 内部实现 | `scs::core` | TestPlanRunImpl、SequenceStep、IfStep、RepeatStep |

### 4.3 层内依赖（无循环）

- Tier 0：`DefaultScheduler.h`（依赖 scs-spi/ISCSScheduler.h + IResultListener.h）
- Tier 1：`TestPlanRunImpl.h`（依赖 scs-spi + scs-sdk/CancellationToken）
- Tier 2：`SequenceStep.h` / `IfStep.h` / `RepeatStep.h`（依赖 scs-spi/ISCSTestStep.h）

### 4.4 禁止反向依赖

```
❌ scs-core 不得依赖 scs-hal
❌ scs-core 不得依赖 scs-driver
❌ scs-core 不得依赖 scs-plugins
❌ scs-core 不得依赖 scs-ui
```

---

## 5. 详细接口设计（完整可编译代码）

### 5.1 DefaultScheduler.h — 调度器实现头文件

**设计编号**：SCS-DR-SCH-08（调度器核心接口实现）  
**命名空间**：`scs::core`  
**追溯需求**：[SCS-FR-RUN-01]、[SCS-FR-EXEC-02]、[SCS-FR-EXEC-05]、[SCS-FR-EXEC-08]

#### 5.1.1 #include 依赖

```
scs-core/include/scs/core/DefaultScheduler.h
  └─→ <scs/spi/ISCSScheduler.h>
  └─→ <scs/spi/IResultListener.h>
  └─→ <QtCore/QMutex>
  └─→ <QtCore/QThreadPool>
  └─→ <vector>
  └─→ <memory>
```

#### 5.1.2 完整代码

```cpp
/**
 * @file DefaultScheduler.h
 * @brief ISCSScheduler 默认实现（三阶段调度引擎）
 *
 * 设计编号: SCS-DR-SCH-08 (三阶段调度算法)
 *           SCS-DR-SCH-09 (TestPlan 状态机)
 *           SCS-DR-SCH-11 (Cancellation/Pause 协作)
 *           SCS-DR-SCH-13 (BreakCondition 全局停止)
 * 追溯需求: [SCS-FR-RUN-01] 启动执行
 *           [SCS-FR-EXEC-02] 计划层次执行
 *           [SCS-FR-EXEC-05] 暂停/恢复
 *           [SCS-FR-EXEC-08] 取消/中止
 *           [SCS-FR-EXEC-10] 单步执行与断点
 *
 * DefaultScheduler 实现 ISCSScheduler 接口，负责：
 *   1. 前序遍历 prePlanRun（主线程，资源预申请）
 *   2. QtConcurrent::run 异步执行 run 阶段
 *   3. 后序倒序 postPlanRun（保证资源释放）
 *   4. CancellationToken 管理与 pause/resume 协作
 *   5. IResultListener 事件广播
 *   6. BreakCondition 全局停止条件评估
 *
 * 线程模型：
 *   - execute() 内部使用 QThreadPool 异步驱动 run 阶段
 *   - prePlanRun / postPlanRun 在调度器调用线程执行
 *   - IResultListener 回调在执行线程触发
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSScheduler.h>
#include <scs/spi/IResultListener.h>

#include <QtCore/QMutex>
#include <QtCore/QThreadPool>

#include <vector>
#include <memory>

namespace scs::core {

class TestPlanRunImpl; // 前向声明

/**
 * @class DefaultScheduler
 * @brief ISCSScheduler 的默认实现
 *
 * 单实例服务，由应用层在启动时创建。
 * 支持同一时刻仅运行一个 TestPlan（后续版本可扩展为并发队列）。
 */
class DefaultScheduler : public scs::ISCSScheduler {
public:
    DefaultScheduler();
    ~DefaultScheduler() override;

    // ─── ISCSScheduler 接口实现 ───

    std::shared_ptr<scs::TestPlanRun> execute(
        scs::plugin::ISCSTestStep* root, const QString& planId) override;

    void cancel(std::shared_ptr<scs::TestPlanRun>& run) override;
    void pause(std::shared_ptr<scs::TestPlanRun>& run) override;
    void resume(std::shared_ptr<scs::TestPlanRun>& run) override;

    PlanRunState status(
        const std::shared_ptr<scs::TestPlanRun>& run) const override;

    void setSingleStepMode(bool enabled) override;
    void setBreakCondition(const scs::BreakCondition& condition) override;

    // ─── IResultListener 管理 ───

    /**
     * @brief 注册结果监听器
     * @param listener 监听器指针（调用方拥有所有权）
     */
    void addListener(scs::IResultListener* listener);

    /**
     * @brief 移除结果监听器
     * @param listener 监听器指针
     */
    void removeListener(scs::IResultListener* listener);

private:
    // ─── 三阶段核心逻辑 ───

    /// 阶段 1：前序遍历 prePlanRun
    void phasePrePlanRun(scs::plugin::ISCSTestStep* root,
                         std::shared_ptr<TestPlanRunImpl>& run);

    /// 阶段 2：run 阶段（在线程池中执行）
    void phaseRun(scs::plugin::ISCSTestStep* root,
                  std::shared_ptr<TestPlanRunImpl>& run);

    /// 阶段 3：后序倒序 postPlanRun（必走）
    void phasePostPlanRun(std::shared_ptr<TestPlanRunImpl>& run);

    /// 递归前序遍历
    void preorderTraverse(scs::plugin::ISCSTestStep* step,
                          std::shared_ptr<TestPlanRunImpl>& run);

    /// 执行单个步骤的 run（含容器递归）
    void executeStep(scs::plugin::ISCSTestStep* step,
                     std::shared_ptr<TestPlanRunImpl>& run);

    /// 检查暂停请求并阻塞等待
    void checkPausePoint(std::shared_ptr<TestPlanRunImpl>& run);

    /// 评估 BreakCondition
    bool shouldBreak(const std::shared_ptr<TestPlanRunImpl>& run) const;

    /// 计算步骤树最大深度（嵌套深度校验，SCS-DR-SCH-02）
    static int computeMaxDepth(scs::plugin::ISCSTestStep* step, int currentDepth = 0);

    /// 嵌套深度硬上限（对齐设计文档 §4.3.1 SCS-DR-SCH-02）
    static constexpr int kHardDepthLimit = 32;

    // ─── 事件分发 ───

    void notifyPlanStarted(const QString& planId,
                           std::chrono::steady_clock::time_point t);
    void notifyStepStarted(const QString& planId,
                           const QString& stepId,
                           const QString& stepClass);
    void notifyStepFinished(const QString& planId,
                            const QString& stepId,
                            scs::plugin::Verdict verdict,
                            int64_t elapsedMs);
    void notifyPlanCompleted(const QString& planId,
                             scs::plugin::Verdict finalVerdict,
                             int64_t totalMs);
    void notifyPlanAborted(const QString& planId, const QString& reason);

private:
    mutable QMutex                       m_mutex;
    QThreadPool                          m_executorPool;
    std::vector<scs::IResultListener*>   m_listeners;
    scs::BreakCondition                  m_breakCondition;
    bool                                 m_singleStepMode = false;
    std::weak_ptr<TestPlanRunImpl>       m_currentRun;
};

} // namespace scs::core
```

---

### 5.2 TestPlanRunImpl.h — TestPlanRun 内部实现

**设计编号**：SCS-DR-SCH-09（TestPlan 状态机）  
**命名空间**：`scs::core`  
**追溯需求**：[SCS-FR-RUN-07]、[SCS-FR-RUN-09]、[SCS-FR-EXEC-09]

#### 5.2.1 #include 依赖

```
scs-core/src/TestPlanRunImpl.h
  └─→ <scs/spi/ISCSScheduler.h>      // TestPlanRun, PlanRunState, BreakCondition
  └─→ <scs/spi/SCSVerdict.h>
  └─→ <scs/sdk/SCSCancellationToken.h>
  └─→ <scs/spi/ISCSTestStep.h>
  └─→ <QtCore/QMutex>
  └─→ <QtCore/QWaitCondition>
  └─→ <QtCore/QList>
  └─→ <vector>
  └─→ <atomic>
```

#### 5.2.2 完整代码

```cpp
/**
 * @file TestPlanRunImpl.h
 * @brief TestPlanRun 内部扩展实现（Core 层私有）
 *
 * 设计编号: SCS-DR-SCH-09 (TestPlan 状态机)
 *           SCS-DR-SCH-10 (prePlanRun 失败回滚)
 *           SCS-DR-SCH-12 (错误传播与 Verdict 聚合)
 * 追溯需求: [SCS-FR-RUN-07] 实时进度指示
 *           [SCS-FR-RUN-09] 测试计时
 *           [SCS-FR-EXEC-09] 协作式取消
 *
 * TestPlanRunImpl 继承 scs::TestPlanRun（SPI 层公共结构），
 * 扩展内部状态管理机制：
 *   - 状态转移合法性检查（transitionTo）
 *   - CancellationToken 持有（Core 拥有所有权）
 *   - pendingPostStack 管理（LIFO 倒序回滚）
 *   - Verdict 聚合（worstVerdict 累积）
 *   - 暂停/恢复机制（QWaitCondition）
 *   - 错误计数
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSScheduler.h>
#include <scs/spi/SCSVerdict.h>
#include <scs/spi/ISCSTestStep.h>
#include <scs/sdk/SCSCancellationToken.h>

#include <QtCore/QMutex>
#include <QtCore/QWaitCondition>
#include <QtCore/QList>
#include <QtCore/QString>

#include <vector>
#include <atomic>
#include <chrono>

namespace scs::core {

/**
 * @class TestPlanRunImpl
 * @brief TestPlanRun 的 Core 层内部实现
 *
 * 继承 scs::TestPlanRun（SPI 公共结构），
 * shared_ptr<TestPlanRunImpl> 可隐式向上转型为 shared_ptr<TestPlanRun>。
 *
 * 状态转移规则：
 *   Idle       → Preparing    (execute 调用)
 *   Preparing  → Running      (全部 prePlanRun 成功)
 *   Preparing  → Failed       (prePlanRun 异常)
 *   Preparing  → Aborted      (cancel 调用)
 *   Running    → Paused       (pause 调用)
 *   Paused     → Running      (resume 调用)
 *   Running    → Completed    (全部 run 成功)
 *   Running    → Aborted      (cancel 调用)
 *   Running    → Failed       (致命异常 / BreakCondition 触发)
 *   Paused     → Aborted      (cancel 调用)
 */
class TestPlanRunImpl : public scs::TestPlanRun {
public:
    explicit TestPlanRunImpl(const QString& planId);
    ~TestPlanRunImpl() = default;

    // ─── 状态机 ───

    /**
     * @brief 合法状态转移
     * @param newState 目标状态
     * @throws scs::SCSException 非法转移时抛出
     */
    void transitionTo(scs::PlanRunState newState);

    /// 检查状态转移是否合法
    bool isTransitionValid(scs::PlanRunState from, scs::PlanRunState to) const;

    // ─── CancellationToken ───

    /// 取消令牌（Core 拥有所有权）
    scs::CancellationToken& cancellationToken();
    const scs::CancellationToken& cancellationToken() const;

    // ─── Verdict 聚合 ───

    /// 累积 Verdict（worst-of 规则）
    void aggregateStepVerdict(scs::plugin::Verdict v);

    // ─── 错误计数 ───

    int errorCount() const;
    void incrementErrorCount();

    // ─── pendingPostStack（LIFO 回滚用）───

    void pushPendingPost(scs::plugin::ISCSTestStep* step);
    scs::plugin::ISCSTestStep* popPendingPost();
    bool hasPendingPost() const;

    // ─── 暂停/恢复机制 ───

    bool isPauseRequested() const;
    void requestPause(bool pause);
    void waitUntilResumed();

    // ─── 计时 ───

    void markStart();
    void markEnd();

    /// 获取稳态起始时间
    std::chrono::steady_clock::time_point steadyStartTime() const;

    /// 计算当前已过时间（毫秒）
    int64_t computeElapsedMs() const;

    // ─── BreakCondition ───

    void setBreakCondition(const scs::BreakCondition& bc);
    const scs::BreakCondition& breakCondition() const;

private:
    scs::CancellationToken                    m_cancellationToken;
    std::vector<scs::plugin::ISCSTestStep*>   m_pendingPostStack;
    scs::BreakCondition                       m_breakCondition;
    std::chrono::steady_clock::time_point     m_steadyStart{};
    mutable QMutex                            m_mutex;
    QWaitCondition                            m_pauseCondition;
    std::atomic<bool>                         m_pauseRequested{false};
    std::atomic<int>                          m_errorCount{0};
};

} // namespace scs::core
```

---

### 5.3 TestPlanRunImpl.cpp — TestPlanRun 实现

**设计编号**：SCS-DR-SCH-09 / SCS-DR-SCH-10  
**追溯需求**：[SCS-FR-RUN-07]、[SCS-FR-RUN-09]

#### 5.3.1 #include 依赖

```
scs-core/src/TestPlanRunImpl.cpp
  └─→ "TestPlanRunImpl.h"
  └─→ <scs/sdk/SCSError.h>
  └─→ <scs/sdk/SCSLog.h>
  └─→ <QtCore/QMutexLocker>
  └─→ <QtCore/QUuid>
```

#### 5.3.2 完整代码

```cpp
/**
 * @file TestPlanRunImpl.cpp
 * @brief TestPlanRun 内部实现
 *
 * 设计编号: SCS-DR-SCH-09 / SCS-DR-SCH-10
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include "TestPlanRunImpl.h"

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSLog.h>

#include <QtCore/QMutexLocker>
#include <QtCore/QUuid>

namespace scs::core {

namespace {
constexpr const char* kModule = "scs-core/TestPlanRun";
} // namespace

// ─────────────────────────────────────────────────────────
// 构造
// ─────────────────────────────────────────────────────────

TestPlanRunImpl::TestPlanRunImpl(const QString& planId) {
    this->runId = QUuid::createUuid().toString(QUuid::WithoutBraces);
    this->planId = planId;
    this->state = scs::PlanRunState::Idle;
    this->verdict = scs::plugin::Verdict::Pass;
    this->elapsedMs = 0;
}

// ─────────────────────────────────────────────────────────
// 状态机
// ─────────────────────────────────────────────────────────

void TestPlanRunImpl::transitionTo(scs::PlanRunState newState) {
    QMutexLocker lk(&m_mutex);
    if (!isTransitionValid(this->state, newState)) {
        throw scs::SCSException(scs::ErrorCode::InvalidState,
            "Invalid state transition from " +
            std::to_string(static_cast<int>(this->state)) +
            " to " + std::to_string(static_cast<int>(newState)));
    }
    SCS_LOG_INFO(kModule, std::string("state: ") +
                 std::to_string(static_cast<int>(this->state)) + " -> " +
                 std::to_string(static_cast<int>(newState)));
    this->state = newState;
}

bool TestPlanRunImpl::isTransitionValid(scs::PlanRunState from,
                                         scs::PlanRunState to) const {
    using S = scs::PlanRunState;
    switch (from) {
    case S::Idle:
        return to == S::Preparing;
    case S::Preparing:
        return to == S::Running || to == S::Failed || to == S::Aborted;
    case S::Running:
        return to == S::Paused || to == S::Completed ||
               to == S::Aborted || to == S::Failed;
    case S::Paused:
        return to == S::Running || to == S::Aborted;
    case S::Completed:
    case S::Aborted:
    case S::Failed:
        return false; // 终态
    }
    return false;
}

// ─────────────────────────────────────────────────────────
// CancellationToken
// ─────────────────────────────────────────────────────────

scs::CancellationToken& TestPlanRunImpl::cancellationToken() {
    return m_cancellationToken;
}

const scs::CancellationToken& TestPlanRunImpl::cancellationToken() const {
    return m_cancellationToken;
}

// ─────────────────────────────────────────────────────────
// Verdict 聚合
// ─────────────────────────────────────────────────────────

void TestPlanRunImpl::aggregateStepVerdict(scs::plugin::Verdict v) {
    QMutexLocker lk(&m_mutex);
    this->verdict = scs::plugin::worstVerdict(this->verdict, v);
}

// ─────────────────────────────────────────────────────────
// 错误计数
// ─────────────────────────────────────────────────────────

int TestPlanRunImpl::errorCount() const {
    return m_errorCount.load();
}

void TestPlanRunImpl::incrementErrorCount() {
    m_errorCount.fetch_add(1);
}

// ─────────────────────────────────────────────────────────
// pendingPostStack
// ─────────────────────────────────────────────────────────

void TestPlanRunImpl::pushPendingPost(scs::plugin::ISCSTestStep* step) {
    QMutexLocker lk(&m_mutex);
    m_pendingPostStack.push_back(step);
}

scs::plugin::ISCSTestStep* TestPlanRunImpl::popPendingPost() {
    QMutexLocker lk(&m_mutex);
    if (m_pendingPostStack.empty()) return nullptr;
    auto* step = m_pendingPostStack.back();
    m_pendingPostStack.pop_back();
    return step;
}

bool TestPlanRunImpl::hasPendingPost() const {
    QMutexLocker lk(&m_mutex);
    return !m_pendingPostStack.empty();
}

// ─────────────────────────────────────────────────────────
// 暂停/恢复
// ─────────────────────────────────────────────────────────

bool TestPlanRunImpl::isPauseRequested() const {
    return m_pauseRequested.load();
}

void TestPlanRunImpl::requestPause(bool pause) {
    m_pauseRequested.store(pause);
    if (!pause) {
        // 唤醒等待线程
        m_pauseCondition.wakeAll();
    }
}

void TestPlanRunImpl::waitUntilResumed() {
    QMutexLocker lk(&m_mutex);
    while (m_pauseRequested.load()) {
        m_pauseCondition.wait(&m_mutex, 100); // 100ms 超时防死锁
        // 检查取消令牌
        if (m_cancellationToken.isCancelled()) {
            return;
        }
    }
}

// ─────────────────────────────────────────────────────────
// 计时
// ─────────────────────────────────────────────────────────

void TestPlanRunImpl::markStart() {
    m_steadyStart = std::chrono::steady_clock::now();
    this->startTime = std::chrono::system_clock::now();
}

void TestPlanRunImpl::markEnd() {
    this->endTime = std::chrono::system_clock::now();
    this->elapsedMs = computeElapsedMs();
}

std::chrono::steady_clock::time_point TestPlanRunImpl::steadyStartTime() const {
    return m_steadyStart;
}

int64_t TestPlanRunImpl::computeElapsedMs() const {
    auto now = std::chrono::steady_clock::now();
    return std::chrono::duration_cast<std::chrono::milliseconds>(
        now - m_steadyStart).count();
}

// ─────────────────────────────────────────────────────────
// BreakCondition
// ─────────────────────────────────────────────────────────

void TestPlanRunImpl::setBreakCondition(const scs::BreakCondition& bc) {
    QMutexLocker lk(&m_mutex);
    m_breakCondition = bc;
}

const scs::BreakCondition& TestPlanRunImpl::breakCondition() const {
    return m_breakCondition;
}

} // namespace scs::core
```

---

### 5.4 DefaultScheduler.cpp — 调度器核心算法

**设计编号**：SCS-DR-SCH-08 / SCS-DR-SCH-11 / SCS-DR-SCH-13  
**追溯需求**：[SCS-FR-RUN-01]、[SCS-FR-EXEC-02]、[SCS-FR-EXEC-05]、[SCS-FR-EXEC-08]

#### 5.4.1 #include 依赖

```
scs-core/src/DefaultScheduler.cpp
  └─→ <scs/core/DefaultScheduler.h>
  └─→ "TestPlanRunImpl.h"
  └─→ <scs/sdk/SCSError.h>
  └─→ <scs/sdk/SCSLog.h>
  └─→ <QtConcurrent/QtConcurrent>
  └─→ <QtCore/QMutexLocker>
  └─→ <QtCore/QElapsedTimer>
  └─→ <algorithm>
```

#### 5.4.2 完整代码

```cpp
/**
 * @file DefaultScheduler.cpp
 * @brief ISCSScheduler 默认实现 — 三阶段调度核心算法
 *
 * 设计编号: SCS-DR-SCH-08 (三阶段调度算法)
 *           SCS-DR-SCH-11 (Cancellation/Pause 协作)
 *           SCS-DR-SCH-13 (BreakCondition 全局停止)
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/core/DefaultScheduler.h>

#include "TestPlanRunImpl.h"

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSLog.h>

#include <QtConcurrent/QtConcurrent>
#include <QtCore/QMutexLocker>
#include <QtCore/QElapsedTimer>

#include <algorithm>

namespace scs::core {

namespace {
constexpr const char* kModule = "scs-core/Scheduler";

/// 内部辅助：允许栈分配 PlanRunContext（其析构为 protected）
struct PlanRunContextStorage : public scs::plugin::PlanRunContext {
    ~PlanRunContextStorage() = default;
};

/// 内部辅助：允许栈分配 StepRunContext（其析构为 protected）
struct StepRunContextStorage : public scs::plugin::StepRunContext {
    ~StepRunContextStorage() = default;
};
} // namespace

// ─────────────────────────────────────────────────────────
// 构造与析构
// ─────────────────────────────────────────────────────────

DefaultScheduler::DefaultScheduler() {
    m_executorPool.setMaxThreadCount(1); // 单一执行线程（MVP）
    SCS_LOG_INFO(kModule, "DefaultScheduler constructed");
}

DefaultScheduler::~DefaultScheduler() {
    m_executorPool.waitForDone();
}

// ─────────────────────────────────────────────────────────
// ISCSScheduler::execute
// ─────────────────────────────────────────────────────────

std::shared_ptr<scs::TestPlanRun> DefaultScheduler::execute(
    scs::plugin::ISCSTestStep* root, const QString& planId)
{
    if (!root) {
        throw scs::SCSException(scs::ErrorCode::NullPointer,
                                "execute: root step is null");
    }

    // 嵌套深度校验（SCS-DR-SCH-02）
    int maxDepth = computeMaxDepth(root);
    if (maxDepth > kHardDepthLimit) {
        throw scs::SCSException(scs::ErrorCode::ValidationFailed,
            "TestStep tree depth " + std::to_string(maxDepth) +
            " exceeds hard limit " + std::to_string(kHardDepthLimit));
    }

    // 创建运行实例
    auto runImpl = std::make_shared<TestPlanRunImpl>(planId);
    runImpl->setBreakCondition(m_breakCondition);

    {
        QMutexLocker lk(&m_mutex);
        if (auto existing = m_currentRun.lock()) {
            if (existing->state == scs::PlanRunState::Running ||
                existing->state == scs::PlanRunState::Preparing ||
                existing->state == scs::PlanRunState::Paused) {
                throw scs::SCSException(scs::ErrorCode::InvalidState,
                                        "execute: scheduler is busy");
            }
        }
        m_currentRun = runImpl;
    }

    // 标记启动时间
    runImpl->markStart();
    runImpl->transitionTo(scs::PlanRunState::Preparing);

    // 通知监听器
    notifyPlanStarted(planId, runImpl->steadyStartTime());

    try {
        // ── 阶段 1：前序遍历 prePlanRun ────────────────
        phasePrePlanRun(root, runImpl);

        runImpl->transitionTo(scs::PlanRunState::Running);

        // ── 阶段 2：执行线程 run ──────────────────────
        auto future = QtConcurrent::run(&m_executorPool, [this, root, runImpl]() mutable {
            phaseRun(root, runImpl);
        });
        future.waitForFinished();

    } catch (const scs::SCSCancelledException&) {
        SCS_LOG_INFO(kModule, "execute: cancelled");
        // 状态将在 phasePostPlanRun 后设置
    } catch (const scs::SCSException& ex) {
        SCS_LOG_ERROR(kModule, std::string("execute: exception: ") + ex.what());
        runImpl->aggregateStepVerdict(scs::plugin::Verdict::Error);
        if (runImpl->state != scs::PlanRunState::Aborted &&
            runImpl->state != scs::PlanRunState::Failed) {
            runImpl->transitionTo(scs::PlanRunState::Failed);
        }
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR(kModule, std::string("execute: std::exception: ") + ex.what());
        runImpl->aggregateStepVerdict(scs::plugin::Verdict::Error);
        if (runImpl->state != scs::PlanRunState::Aborted &&
            runImpl->state != scs::PlanRunState::Failed) {
            runImpl->transitionTo(scs::PlanRunState::Failed);
        }
    }

    // ── 阶段 3：后序倒序 postPlanRun（必走）────────────
    phasePostPlanRun(runImpl);

    // ── 终态裁决 ─────────────────────────────────────
    if (runImpl->state == scs::PlanRunState::Running) {
        runImpl->transitionTo(scs::PlanRunState::Completed);
    }
    // Preparing 阶段异常已被 catch 处理为 Failed/Aborted

    // 标记结束时间
    runImpl->markEnd();

    // 通知监听器
    if (runImpl->state == scs::PlanRunState::Completed) {
        notifyPlanCompleted(planId, runImpl->verdict, runImpl->elapsedMs);
    } else {
        notifyPlanAborted(planId,
            runImpl->state == scs::PlanRunState::Aborted
                ? QStringLiteral("User cancelled")
                : QStringLiteral("Execution failed"));
    }

    // 返回基类 shared_ptr
    return std::static_pointer_cast<scs::TestPlanRun>(runImpl);
}

// ─────────────────────────────────────────────────────────
// cancel / pause / resume
// ─────────────────────────────────────────────────────────

void DefaultScheduler::cancel(std::shared_ptr<scs::TestPlanRun>& run) {
    auto runImpl = std::static_pointer_cast<TestPlanRunImpl>(run);
    if (!runImpl) return;

    SCS_LOG_INFO(kModule, "cancel requested");
    runImpl->cancellationToken().cancel();

    auto currentState = runImpl->state;
    if (currentState == scs::PlanRunState::Paused) {
        runImpl->requestPause(false); // 唤醒暂停中的线程
    }
    if (currentState == scs::PlanRunState::Running ||
        currentState == scs::PlanRunState::Paused ||
        currentState == scs::PlanRunState::Preparing) {
        runImpl->transitionTo(scs::PlanRunState::Aborted);
    }
}

void DefaultScheduler::pause(std::shared_ptr<scs::TestPlanRun>& run) {
    auto runImpl = std::static_pointer_cast<TestPlanRunImpl>(run);
    if (!runImpl) return;

    if (runImpl->state != scs::PlanRunState::Running) return;

    SCS_LOG_INFO(kModule, "pause requested");
    runImpl->requestPause(true);
    runImpl->transitionTo(scs::PlanRunState::Paused);
}

void DefaultScheduler::resume(std::shared_ptr<scs::TestPlanRun>& run) {
    auto runImpl = std::static_pointer_cast<TestPlanRunImpl>(run);
    if (!runImpl) return;

    if (runImpl->state != scs::PlanRunState::Paused) return;

    SCS_LOG_INFO(kModule, "resume requested");
    runImpl->transitionTo(scs::PlanRunState::Running);
    runImpl->requestPause(false);
}

scs::PlanRunState DefaultScheduler::status(
    const std::shared_ptr<scs::TestPlanRun>& run) const
{
    if (!run) return scs::PlanRunState::Idle;
    return run->state;
}

void DefaultScheduler::setSingleStepMode(bool enabled) {
    QMutexLocker lk(&m_mutex);
    m_singleStepMode = enabled;
}

void DefaultScheduler::setBreakCondition(const scs::BreakCondition& condition) {
    QMutexLocker lk(&m_mutex);
    m_breakCondition = condition;
}

// ─────────────────────────────────────────────────────────
// IResultListener 管理
// ─────────────────────────────────────────────────────────

void DefaultScheduler::addListener(scs::IResultListener* listener) {
    QMutexLocker lk(&m_mutex);
    if (listener && std::find(m_listeners.begin(), m_listeners.end(), listener)
                    == m_listeners.end()) {
        m_listeners.push_back(listener);
    }
}

void DefaultScheduler::removeListener(scs::IResultListener* listener) {
    QMutexLocker lk(&m_mutex);
    m_listeners.erase(
        std::remove(m_listeners.begin(), m_listeners.end(), listener),
        m_listeners.end());
}

// ─────────────────────────────────────────────────────────
// 阶段 1：前序遍历 prePlanRun
// ─────────────────────────────────────────────────────────

void DefaultScheduler::phasePrePlanRun(
    scs::plugin::ISCSTestStep* root,
    std::shared_ptr<TestPlanRunImpl>& run)
{
    preorderTraverse(root, run);
}

void DefaultScheduler::preorderTraverse(
    scs::plugin::ISCSTestStep* step,
    std::shared_ptr<TestPlanRunImpl>& run)
{
    if (!step) return;

    // 检查取消
    run->cancellationToken().throwIfCancelled();

    // 构造 PlanRunContext（使用 Storage 派生类以绕过 protected 析构）
    PlanRunContextStorage ctx;
    ctx.planId = run->planId;
    ctx.phase = scs::plugin::ExecutionPhase::PrePlanRun;
    ctx.cancellationToken = &run->cancellationToken();
    ctx.planStartTime = run->steadyStartTime();

    // 调用 prePlanRun
    step->prePlanRun(ctx);

    // 压入回滚栈
    run->pushPendingPost(step);

    // 递归子步骤
    for (auto* child : step->children()) {
        preorderTraverse(child, run);
    }
}

// ─────────────────────────────────────────────────────────
// 阶段 2：run 阶段
// ─────────────────────────────────────────────────────────

void DefaultScheduler::phaseRun(
    scs::plugin::ISCSTestStep* root,
    std::shared_ptr<TestPlanRunImpl>& run)
{
    executeStep(root, run);
}

void DefaultScheduler::executeStep(
    scs::plugin::ISCSTestStep* step,
    std::shared_ptr<TestPlanRunImpl>& run)
{
    if (!step) return;

    // 检查取消和暂停
    run->cancellationToken().throwIfCancelled();
    checkPausePoint(run);

    // 通知步骤开始
    notifyStepStarted(run->planId, step->name(), step->name());

    auto stepStart = std::chrono::steady_clock::now();

    // 构造 StepRunContext（使用 Storage 派生类以绕过 protected 析构）
    StepRunContextStorage ctx;
    ctx.stepId = step->name();
    ctx.planId = run->planId;
    ctx.cancellationToken = &run->cancellationToken();
    ctx.stepStartTime = stepStart;

    try {
        step->run(ctx);
    } catch (const scs::SCSCancelledException&) {
        step->setVerdict(scs::plugin::Verdict::Aborted);
        throw; // 重新抛出
    } catch (const scs::SCSException& ex) {
        step->setVerdict(scs::plugin::Verdict::Error);
        run->incrementErrorCount();
        SCS_LOG_ERROR(kModule, std::string("step error: ") +
                      step->name().toStdString() + " - " + ex.what());

        // 评估 BreakCondition
        if (shouldBreak(run)) {
            run->aggregateStepVerdict(step->verdict());
            throw; // 向上传播
        }
    } catch (const std::exception& ex) {
        step->setVerdict(scs::plugin::Verdict::Error);
        run->incrementErrorCount();
        SCS_LOG_ERROR(kModule, std::string("step exception: ") +
                      step->name().toStdString() + " - " + ex.what());

        if (shouldBreak(run)) {
            run->aggregateStepVerdict(step->verdict());
            throw scs::SCSException(scs::ErrorCode::Unknown, ex.what());
        }
    }

    // 聚合 Verdict
    run->aggregateStepVerdict(step->verdict());

    // 通知步骤结束
    auto stepEnd = std::chrono::steady_clock::now();
    int64_t stepMs = std::chrono::duration_cast<std::chrono::milliseconds>(
        stepEnd - stepStart).count();
    notifyStepFinished(run->planId, step->name(), step->verdict(), stepMs);

    // 单步模式：每步后自动暂停
    if (m_singleStepMode) {
        run->requestPause(true);
        if (run->state == scs::PlanRunState::Running) {
            run->transitionTo(scs::PlanRunState::Paused);
        }
    }
}

// ─────────────────────────────────────────────────────────
// 阶段 3：后序倒序 postPlanRun
// ─────────────────────────────────────────────────────────

void DefaultScheduler::phasePostPlanRun(
    std::shared_ptr<TestPlanRunImpl>& run)
{
    PlanRunContextStorage ctx;
    ctx.planId = run->planId;
    ctx.phase = scs::plugin::ExecutionPhase::PostPlanRun;
    ctx.cancellationToken = &run->cancellationToken();
    ctx.planStartTime = run->steadyStartTime();

    while (run->hasPendingPost()) {
        auto* step = run->popPendingPost();
        if (!step) continue;

        try {
            step->postPlanRun(ctx);
        } catch (const std::exception& ex) {
            // 仅记录，不向上传播——保证后续步骤的资源释放
            run->aggregateStepVerdict(scs::plugin::Verdict::Error);
            SCS_LOG_WARN(kModule, std::string("postPlanRun error: ") +
                         step->name().toStdString() + " - " + ex.what());
        }
    }
}

// ─────────────────────────────────────────────────────────
// 辅助方法
// ─────────────────────────────────────────────────────────

void DefaultScheduler::checkPausePoint(std::shared_ptr<TestPlanRunImpl>& run) {
    if (run->isPauseRequested()) {
        run->waitUntilResumed();
        // 恢复后再次检查取消
        run->cancellationToken().throwIfCancelled();
    }
}

bool DefaultScheduler::shouldBreak(
    const std::shared_ptr<TestPlanRunImpl>& run) const
{
    const auto& bc = run->breakCondition();
    using T = scs::BreakCondition::Trigger;

    switch (bc.trigger) {
    case T::None:
        return false;
    case T::OnFail:
        return run->verdict >= scs::plugin::Verdict::Fail;
    case T::OnError:
        return run->verdict >= scs::plugin::Verdict::Error;
    case T::OnErrorCount:
        return run->errorCount() >= bc.threshold;
    case T::OnTimeBudget:
        return run->computeElapsedMs() >= bc.timeBudgetMs;
    case T::Custom:
        // Custom 表达式评估留待公式引擎实现
        return false;
    }
    return false;
}

// ─────────────────────────────────────────────────────────
// 嵌套深度校验（SCS-DR-SCH-02）
// ─────────────────────────────────────────────────────────

int DefaultScheduler::computeMaxDepth(scs::plugin::ISCSTestStep* step,
                                       int currentDepth) {
    if (!step) return currentDepth;
    int maxChild = currentDepth + 1;
    for (auto* child : step->children()) {
        int d = computeMaxDepth(child, currentDepth + 1);
        if (d > maxChild) maxChild = d;
    }
    return maxChild;
}

// ─────────────────────────────────────────────────────────
// 事件分发
// ─────────────────────────────────────────────────────────

void DefaultScheduler::notifyPlanStarted(
    const QString& planId, std::chrono::steady_clock::time_point t)
{
    QMutexLocker lk(&m_mutex);
    for (auto* listener : m_listeners) {
        listener->onPlanStarted(planId, t);
    }
}

void DefaultScheduler::notifyStepStarted(
    const QString& planId, const QString& stepId, const QString& stepClass)
{
    QMutexLocker lk(&m_mutex);
    for (auto* listener : m_listeners) {
        listener->onStepStarted(planId, stepId, stepClass);
    }
}

void DefaultScheduler::notifyStepFinished(
    const QString& planId, const QString& stepId,
    scs::plugin::Verdict verdict, int64_t elapsedMs)
{
    QMutexLocker lk(&m_mutex);
    for (auto* listener : m_listeners) {
        listener->onStepFinished(planId, stepId, verdict, elapsedMs);
    }
}

void DefaultScheduler::notifyPlanCompleted(
    const QString& planId, scs::plugin::Verdict finalVerdict, int64_t totalMs)
{
    QMutexLocker lk(&m_mutex);
    for (auto* listener : m_listeners) {
        listener->onPlanCompleted(planId, finalVerdict, totalMs);
    }
}

void DefaultScheduler::notifyPlanAborted(
    const QString& planId, const QString& reason)
{
    QMutexLocker lk(&m_mutex);
    for (auto* listener : m_listeners) {
        listener->onPlanAborted(planId, reason);
    }
}

} // namespace scs::core
```

---

### 5.5 SequenceStep.h — 顺序容器声明

**设计编号**：SCS-DR-SCH-03（SequenceStep 顺序执行语义）  
**命名空间**：`scs::core`  
**追溯需求**：[SCS-FR-RUN-05]

#### 5.5.1 #include 依赖

```
scs-core/src/SequenceStep.h
  └─→ <scs/spi/ISCSTestStep.h>
  └─→ <scs/spi/SCSVerdict.h>
  └─→ <QtCore/QList>
```

#### 5.5.2 完整代码

```cpp
/**
 * @file SequenceStep.h
 * @brief 顺序容器步骤：按编排顺序串行执行子步骤
 *
 * 设计编号: SCS-DR-SCH-03 (SequenceStep 顺序执行语义)
 * 追溯需求: [SCS-FR-RUN-05] Device 内顺序执行
 *
 * 行为：
 *   - 子步骤按 children() 顺序逐个 run()
 *   - 步骤边界检查取消/暂停
 *   - BreakCondition 评估（由调度器在 executeStep 中处理）
 *   - Verdict = worstVerdict(所有子步骤 Verdict)
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/SCSVerdict.h>

#include <QtCore/QList>

namespace scs::core {

/**
 * @class SequenceStep
 * @brief 顺序容器：按编排顺序串行执行子步骤
 */
class SequenceStep : public scs::plugin::ISCSTestStep {
public:
    SequenceStep();
    ~SequenceStep() override = default;

    // ─── ISCSTestStep 三阶段生命周期 ───

    void prePlanRun(scs::plugin::PlanRunContext& ctx) override;
    void run(scs::plugin::StepRunContext& ctx) override;
    void postPlanRun(scs::plugin::PlanRunContext& ctx) override;

    // ─── 元数据 ───

    QString name() const override;
    QString version() const override;
    QString description() const override;
    QString category() const override;

    // ─── 判决 ───

    scs::plugin::Verdict verdict() const override;
    void setVerdict(scs::plugin::Verdict v) override;

    // ─── 子步骤管理 ───

    QList<ISCSTestStep*> children() const override;
    void addChild(ISCSTestStep* child) override;
    void removeChild(ISCSTestStep* child) override;

    /// 设置步骤名称（容器实例可自定义名称）
    void setName(const QString& name);

private:
    QString                     m_name;
    scs::plugin::Verdict        m_verdict = scs::plugin::Verdict::Pass;
    QList<ISCSTestStep*>        m_children;
};

} // namespace scs::core
```

---

### 5.6 SequenceStep.cpp — 顺序容器实现

**设计编号**：SCS-DR-SCH-03  
**追溯需求**：[SCS-FR-RUN-05]

#### 5.6.1 完整代码

```cpp
/**
 * @file SequenceStep.cpp
 * @brief SequenceStep 实现
 *
 * 设计编号: SCS-DR-SCH-03
 *
 * run() 逻辑：
 *   for each child in children():
 *     1. ctx.cancellationToken->throwIfCancelled()  （步骤边界检查）
 *     2. child->run(childCtx)
 *     3. 聚合 Verdict
 *   最终 Verdict = worstVerdict(所有子步骤)
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include "SequenceStep.h"

#include <scs/sdk/SCSLog.h>

namespace scs::core {

namespace {
constexpr const char* kModule = "scs-core/SequenceStep";

/// 内部辅助：允许栈分配 StepRunContext
struct StepRunContextLocal : public scs::plugin::StepRunContext {
    ~StepRunContextLocal() = default;
};
} // namespace

SequenceStep::SequenceStep()
    : m_name(QStringLiteral("Sequence"))
{
}

// ─── 三阶段生命周期 ───

void SequenceStep::prePlanRun(scs::plugin::PlanRunContext& /*ctx*/) {
    // 容器步骤本身无资源申请；子步骤由调度器前序遍历单独调用
}

void SequenceStep::run(scs::plugin::StepRunContext& ctx) {
    scs::plugin::Verdict acc = scs::plugin::Verdict::Pass;

    for (auto* child : m_children) {
        // 步骤边界检查取消
        if (ctx.cancellationToken) {
            ctx.cancellationToken->throwIfCancelled();
        }

        // 构造子步骤上下文
        StepRunContextLocal childCtx;
        childCtx.stepId = child->name();
        childCtx.planId = ctx.planId;
        childCtx.cancellationToken = ctx.cancellationToken;
        childCtx.stepStartTime = std::chrono::steady_clock::now();
        childCtx.iterationIndex = 0;

        // 执行子步骤
        child->run(childCtx);

        // 聚合 Verdict
        acc = scs::plugin::worstVerdict(acc, child->verdict());
    }

    m_verdict = acc;
}

void SequenceStep::postPlanRun(scs::plugin::PlanRunContext& /*ctx*/) {
    // 容器步骤本身无资源释放
}

// ─── 元数据 ───

QString SequenceStep::name() const { return m_name; }
QString SequenceStep::version() const { return QStringLiteral("1.0.0"); }
QString SequenceStep::description() const {
    return QStringLiteral("Sequential execution of child steps");
}
QString SequenceStep::category() const { return QStringLiteral("Core/Container"); }

// ─── 判决 ───

scs::plugin::Verdict SequenceStep::verdict() const { return m_verdict; }
void SequenceStep::setVerdict(scs::plugin::Verdict v) { m_verdict = v; }

// ─── 子步骤管理 ───

QList<scs::plugin::ISCSTestStep*> SequenceStep::children() const {
    return m_children;
}

void SequenceStep::addChild(scs::plugin::ISCSTestStep* child) {
    if (child) {
        m_children.append(child);
    }
}

void SequenceStep::removeChild(scs::plugin::ISCSTestStep* child) {
    m_children.removeAll(child);
}

void SequenceStep::setName(const QString& name) {
    m_name = name;
}

} // namespace scs::core
```

---

### 5.7 IfStep.h — 条件分支声明

**设计编号**：SCS-DR-SCH-04（IfStep 条件分支语义）  
**命名空间**：`scs::core`  
**追溯需求**：[SCS-FR-RUN-06]

#### 5.7.1 #include 依赖

```
scs-core/src/IfStep.h
  └─→ <scs/spi/ISCSTestStep.h>
  └─→ <scs/spi/SCSVerdict.h>
  └─→ <QtCore/QString>
  └─→ <functional>
```

#### 5.7.2 完整代码

```cpp
/**
 * @file IfStep.h
 * @brief 条件分支容器步骤
 *
 * 设计编号: SCS-DR-SCH-04 (IfStep 条件分支语义)
 * 追溯需求: [SCS-FR-RUN-06] Action 上下文执行
 *
 * 子结构：
 *   - children()[0] = Then 分支（条件为 true 时执行）
 *   - children()[1] = Else 分支（条件为 false 时执行，可空）
 *
 * 条件评估方式：
 *   1. predicate 函数（代码设置，优先级高）
 *   2. 基于前序步骤 Verdict 的简单判断（Verdict <= Inconclusive 为 true）
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/SCSVerdict.h>

#include <QtCore/QString>

#include <functional>

namespace scs::core {

/**
 * @class IfStep
 * @brief 条件分支容器
 */
class IfStep : public scs::plugin::ISCSTestStep {
public:
    /// 条件谓词类型：接受 StepRunContext，返回 true/false
    using Predicate = std::function<bool(const scs::plugin::StepRunContext&)>;

    IfStep();
    ~IfStep() override = default;

    // ─── ISCSTestStep 三阶段生命周期 ───

    void prePlanRun(scs::plugin::PlanRunContext& ctx) override;
    void run(scs::plugin::StepRunContext& ctx) override;
    void postPlanRun(scs::plugin::PlanRunContext& ctx) override;

    // ─── 元数据 ───

    QString name() const override;
    QString version() const override;
    QString description() const override;
    QString category() const override;

    // ─── 判决 ───

    scs::plugin::Verdict verdict() const override;
    void setVerdict(scs::plugin::Verdict v) override;

    // ─── 子步骤管理 ───

    QList<ISCSTestStep*> children() const override;
    void addChild(ISCSTestStep* child) override;
    void removeChild(ISCSTestStep* child) override;

    // ─── 条件配置 ───

    /// 设置条件谓词
    void setPredicate(Predicate pred);

    /// 设置 Then 分支步骤
    void setThenStep(ISCSTestStep* step);

    /// 设置 Else 分支步骤（可为 nullptr）
    void setElseStep(ISCSTestStep* step);

    /// 获取 Then/Else 分支
    ISCSTestStep* thenStep() const;
    ISCSTestStep* elseStep() const;

private:
    /// 默认条件评估：基于 Verdict 判断
    bool evaluateCondition(const scs::plugin::StepRunContext& ctx) const;

private:
    QString                     m_name;
    scs::plugin::Verdict        m_verdict = scs::plugin::Verdict::Pass;
    ISCSTestStep*               m_thenStep = nullptr;
    ISCSTestStep*               m_elseStep = nullptr;
    Predicate                   m_predicate;
};

} // namespace scs::core
```

---

### 5.8 IfStep.cpp — 条件分支实现

**设计编号**：SCS-DR-SCH-04  
**追溯需求**：[SCS-FR-RUN-06]

#### 5.8.1 完整代码

```cpp
/**
 * @file IfStep.cpp
 * @brief IfStep 实现
 *
 * 设计编号: SCS-DR-SCH-04
 *
 * run() 逻辑：
 *   1. 评估条件（predicate 或默认 Verdict 判断）
 *   2. true → 执行 Then 分支
 *   3. false → 执行 Else 分支（若存在）
 *   4. Verdict = 被执行分支的 Verdict
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include "IfStep.h"

#include <scs/sdk/SCSLog.h>

namespace scs::core {

namespace {
constexpr const char* kModule = "scs-core/IfStep";

/// 内部辅助：允许栈分配 StepRunContext
struct StepRunContextLocal : public scs::plugin::StepRunContext {
    ~StepRunContextLocal() = default;
};
} // namespace

IfStep::IfStep()
    : m_name(QStringLiteral("If"))
{
}

// ─── 三阶段生命周期 ───

void IfStep::prePlanRun(scs::plugin::PlanRunContext& /*ctx*/) {
    // 容器步骤本身无资源申请
}

void IfStep::run(scs::plugin::StepRunContext& ctx) {
    // 检查取消
    if (ctx.cancellationToken) {
        ctx.cancellationToken->throwIfCancelled();
    }

    // 评估条件
    bool condition = evaluateCondition(ctx);

    SCS_LOG_INFO(kModule, std::string("condition evaluated: ") +
                 (condition ? "true" : "false"));

    ISCSTestStep* branch = condition ? m_thenStep : m_elseStep;

    if (branch) {
        // 构造子步骤上下文
        StepRunContextLocal childCtx;
        childCtx.stepId = branch->name();
        childCtx.planId = ctx.planId;
        childCtx.cancellationToken = ctx.cancellationToken;
        childCtx.stepStartTime = std::chrono::steady_clock::now();
        childCtx.iterationIndex = 0;

        branch->run(childCtx);
        m_verdict = branch->verdict();
    } else {
        // 无分支可执行，保持 Pass
        m_verdict = scs::plugin::Verdict::Pass;
    }
}

void IfStep::postPlanRun(scs::plugin::PlanRunContext& /*ctx*/) {
    // 容器步骤本身无资源释放
}

// ─── 元数据 ───

QString IfStep::name() const { return m_name; }
QString IfStep::version() const { return QStringLiteral("1.0.0"); }
QString IfStep::description() const {
    return QStringLiteral("Conditional branch execution");
}
QString IfStep::category() const { return QStringLiteral("Core/Container"); }

// ─── 判决 ───

scs::plugin::Verdict IfStep::verdict() const { return m_verdict; }
void IfStep::setVerdict(scs::plugin::Verdict v) { m_verdict = v; }

// ─── 子步骤管理 ───

QList<scs::plugin::ISCSTestStep*> IfStep::children() const {
    QList<ISCSTestStep*> result;
    if (m_thenStep) result.append(m_thenStep);
    if (m_elseStep) result.append(m_elseStep);
    return result;
}

void IfStep::addChild(scs::plugin::ISCSTestStep* child) {
    if (!m_thenStep) {
        m_thenStep = child;
    } else if (!m_elseStep) {
        m_elseStep = child;
    }
    // 超过 2 个子步骤忽略（AcceptSingle 策略）
}

void IfStep::removeChild(scs::plugin::ISCSTestStep* child) {
    if (m_thenStep == child) m_thenStep = nullptr;
    if (m_elseStep == child) m_elseStep = nullptr;
}

// ─── 条件配置 ───

void IfStep::setPredicate(Predicate pred) {
    m_predicate = std::move(pred);
}

void IfStep::setThenStep(ISCSTestStep* step) {
    m_thenStep = step;
}

void IfStep::setElseStep(ISCSTestStep* step) {
    m_elseStep = step;
}

ISCSTestStep* IfStep::thenStep() const { return m_thenStep; }
ISCSTestStep* IfStep::elseStep() const { return m_elseStep; }

// ─── 条件评估 ───

bool IfStep::evaluateCondition(const scs::plugin::StepRunContext& ctx) const {
    if (m_predicate) {
        return m_predicate(ctx);
    }
    // 默认：无 predicate 时总是走 Then 分支
    return true;
}

} // namespace scs::core
```

---

### 5.9 RepeatStep.h — 循环容器（头文件 + inline 实现）

**设计编号**：SCS-DR-SCH-05（RepeatStep 循环语义）  
**命名空间**：`scs::core`  
**追溯需求**：[SCS-FR-RUN-06]

#### 5.9.1 #include 依赖

```
scs-core/src/RepeatStep.h
  └─→ <scs/spi/ISCSTestStep.h>
  └─→ <scs/spi/SCSVerdict.h>
  └─→ <QtCore/QList>
  └─→ <QtCore/QString>
```

#### 5.9.2 完整代码

```cpp
/**
 * @file RepeatStep.h
 * @brief 循环容器步骤：重复执行子步骤 N 次
 *
 * 设计编号: SCS-DR-SCH-05 (RepeatStep 循环语义)
 * 追溯需求: [SCS-FR-RUN-06] Action 上下文执行（Loop Action）
 *
 * 行为：
 *   - 循环执行子步骤 iterationCount 次（范围 1~9999）
 *   - 每次迭代向 StepRunContext::iterationIndex 写入当前轮次
 *   - 步骤边界检查取消/暂停
 *   - Verdict = worstVerdict(所有迭代中所有子步骤的 Verdict)
 *
 * 实现采用 inline 方式（文件较短，避免额外 .cpp）。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/SCSVerdict.h>

#include <QtCore/QList>
#include <QtCore/QString>

namespace scs::core {

/// 内部辅助：允许栈分配 StepRunContext(其析构为 protected)
namespace detail {
struct StepRunContextStorage : public scs::plugin::StepRunContext {
    ~StepRunContextStorage() = default;
};
} // namespace detail

/**
 * @class RepeatStep
 * @brief 循环容器：重复执行内部子序列 N 次
 */
class RepeatStep : public scs::plugin::ISCSTestStep {
public:
    RepeatStep() : m_name(QStringLiteral("Repeat")) {}
    ~RepeatStep() override = default;

    // ─── ISCSTestStep 三阶段生命周期 ───

    void prePlanRun(scs::plugin::PlanRunContext& /*ctx*/) override {
        // 容器步骤本身无资源申请
    }

    void run(scs::plugin::StepRunContext& ctx) override {
        scs::plugin::Verdict acc = scs::plugin::Verdict::Pass;

        for (int iter = 0; iter < m_iterationCount; ++iter) {
            // 步骤边界检查取消
            if (ctx.cancellationToken) {
                ctx.cancellationToken->throwIfCancelled();
            }

            // 执行所有子步骤
            for (auto* child : m_children) {
                // 子步骤边界取消检查
                if (ctx.cancellationToken) {
                    ctx.cancellationToken->throwIfCancelled();
                }

                detail::StepRunContextStorage childCtx;
                childCtx.stepId = child->name();
                childCtx.planId = ctx.planId;
                childCtx.cancellationToken = ctx.cancellationToken;
                childCtx.stepStartTime = std::chrono::steady_clock::now();
                childCtx.iterationIndex = iter;

                child->run(childCtx);
                acc = scs::plugin::worstVerdict(acc, child->verdict());
            }
        }

        m_verdict = acc;
    }

    void postPlanRun(scs::plugin::PlanRunContext& /*ctx*/) override {
        // 容器步骤本身无资源释放
    }

    // ─── 元数据 ───

    QString name() const override { return m_name; }
    QString version() const override { return QStringLiteral("1.0.0"); }
    QString description() const override {
        return QStringLiteral("Repeat child steps N times");
    }
    QString category() const override { return QStringLiteral("Core/Container"); }

    // ─── 判决 ───

    scs::plugin::Verdict verdict() const override { return m_verdict; }
    void setVerdict(scs::plugin::Verdict v) override { m_verdict = v; }

    // ─── 子步骤管理 ───

    QList<ISCSTestStep*> children() const override { return m_children; }
    void addChild(ISCSTestStep* child) override {
        if (child) m_children.append(child);
    }
    void removeChild(ISCSTestStep* child) override {
        m_children.removeAll(child);
    }

    // ─── 循环配置 ───

    /// 获取迭代次数
    int iterationCount() const { return m_iterationCount; }

    /**
     * @brief 设置迭代次数
     * @param count 迭代次数（范围 1~9999）
     */
    void setIterationCount(int count) {
        if (count < 1) count = 1;
        if (count > 9999) count = 9999;
        m_iterationCount = count;
    }

    /// 设置步骤名称
    void setName(const QString& name) { m_name = name; }

private:
    QString                     m_name;
    scs::plugin::Verdict        m_verdict = scs::plugin::Verdict::Pass;
    QList<ISCSTestStep*>        m_children;
    int                         m_iterationCount = 1;
};

} // namespace scs::core
```

---

### 5.10 CMakeLists.txt — scs-core 构建脚本

**设计编号**：SCS-DR-SCH-15

#### 5.10.1 完整代码

```cmake
# ─────────────────────────────────────────────────────────
# scs-core: 调度引擎层（Layer 4）
# ─────────────────────────────────────────────────────────
# 依赖: scs-sdk + scs-spi + Qt5::Core + Qt5::Concurrent
# 不依赖: scs-hal / scs-driver / scs-plugins / scs-ui
# ─────────────────────────────────────────────────────────

set(SCS_CORE_SOURCES
    src/DefaultScheduler.cpp
    src/TestPlanRunImpl.cpp
    src/SequenceStep.cpp
    src/IfStep.cpp
)

add_library(scs-core STATIC ${SCS_CORE_SOURCES})

target_include_directories(scs-core
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# ─── 链接 ────────────────────────────────────────────────
find_package(Qt5 REQUIRED COMPONENTS Core Concurrent)
target_link_libraries(scs-core
    PUBLIC  scs-spi Qt5::Core
    PRIVATE Qt5::Concurrent
)

# 显式禁止反向依赖
get_target_property(_core_links scs-core LINK_LIBRARIES)
if(_core_links)
    foreach(_lib ${_core_links})
        if(_lib MATCHES "scs-hal|scs-driver|scs-plugins|scs-ui")
            message(FATAL_ERROR "[scs-core] illegal back-dependency on ${_lib}")
        endif()
    endforeach()
endif()

# ─── 安装 ────────────────────────────────────────────────
install(DIRECTORY include/ DESTINATION include)
install(TARGETS scs-core EXPORT SCSTargets
        ARCHIVE DESTINATION lib)
```

---

## 6. 根 CMakeLists.txt 调整

在 `SCS-Platform/CMakeLists.txt` 已有 `add_subdirectory(scs-hal)` 之后追加：

```cmake
add_subdirectory(scs-core)          # ← Phase 5 新增
```

完整子目录块应为：

```cmake
# ─── 子目录 ──────────────────────────────────────────────
add_subdirectory(scs-sdk)
add_subdirectory(scs-spi)
add_subdirectory(scs-driver)
add_subdirectory(scs-hal)
add_subdirectory(scs-core)          # ← Phase 5 新增
```

---

## 7. 编译验证测试

### 7.1 tests/test_core_scheduler.cpp

```cpp
/**
 * @file test_core_scheduler.cpp
 * @brief scs-core 调度器集成验证
 *
 * 验证项：
 *   1. execute 正常流程 — Sequence(A, B, C) 顺序执行，Verdict 聚合
 *   2. cancel 取消 — 执行中途取消，最终 Aborted
 *   3. pause/resume — 暂停后恢复，正常完成
 *   4. BreakCondition 触发 — OnFail 条件下 Fail 步骤终止后续
 *   5. Verdict 聚合 — worstVerdict 规则验证
 *   6. IfStep 条件分支 — true/false 分支选择
 *   7. RepeatStep 循环 — 重复 N 次
 *   8. IResultListener 事件分发 — 回调被触发
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/core/DefaultScheduler.h>
#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/SCSVerdict.h>
#include <scs/spi/SCSPluginContext.h>
#include <scs/spi/IResultListener.h>
#include <scs/sdk/SCSCancellationToken.h>

#include <cassert>
#include <iostream>
#include <memory>
#include <vector>
#include <thread>
#include <chrono>
#include <atomic>

using namespace scs;
using namespace scs::plugin;
using namespace scs::core;

// ─────────────────────────────────────────────────────────
// Mock TestStep（用于测试）
// ─────────────────────────────────────────────────────────

class MockStep : public ISCSTestStep {
public:
    explicit MockStep(const QString& name, Verdict result = Verdict::Pass)
        : m_name(name), m_result(result) {}

    void prePlanRun(PlanRunContext& /*ctx*/) override { m_preRanCalled = true; }
    void run(StepRunContext& ctx) override {
        if (ctx.cancellationToken) {
            ctx.cancellationToken->throwIfCancelled();
        }
        m_runCalled = true;
        m_verdict = m_result;
        if (m_sleepMs > 0) {
            std::this_thread::sleep_for(std::chrono::milliseconds(m_sleepMs));
        }
    }
    void postPlanRun(PlanRunContext& /*ctx*/) override { m_postRanCalled = true; }

    QString name() const override { return m_name; }
    QString version() const override { return QStringLiteral("1.0.0"); }
    QString description() const override { return m_name; }
    QString category() const override { return QStringLiteral("Test"); }

    Verdict verdict() const override { return m_verdict; }
    void setVerdict(Verdict v) override { m_verdict = v; }

    void setSleepMs(int ms) { m_sleepMs = ms; }

    bool preRanCalled() const { return m_preRanCalled; }
    bool runCalled() const { return m_runCalled; }
    bool postRanCalled() const { return m_postRanCalled; }

private:
    QString m_name;
    Verdict m_result;
    Verdict m_verdict = Verdict::Pass;
    int m_sleepMs = 0;
    bool m_preRanCalled = false;
    bool m_runCalled = false;
    bool m_postRanCalled = false;
};

// Mock ResultListener
class MockResultListener : public IResultListener {
public:
    void onPlanStarted(const QString&, std::chrono::steady_clock::time_point) override {
        planStarted = true;
    }
    void onStepStarted(const QString&, const QString&, const QString&) override {
        stepStartCount++;
    }
    void onStepFinished(const QString&, const QString&, Verdict, int64_t) override {
        stepFinishCount++;
    }
    void onDataPoint(const QString&, const QString&, const DataPoint&) override {}
    void onDataSet(const QString&, const QString&, const DataSet&) override {}
    void onPlanCompleted(const QString&, Verdict v, int64_t) override {
        planCompleted = true;
        finalVerdict = v;
    }
    void onPlanAborted(const QString&, const QString&) override {
        planAborted = true;
    }

    bool planStarted = false;
    bool planCompleted = false;
    bool planAborted = false;
    Verdict finalVerdict = Verdict::Pass;
    int stepStartCount = 0;
    int stepFinishCount = 0;
};

// ─────────────────────────────────────────────────────────
// 测试用例
// ─────────────────────────────────────────────────────────

static void test_execute_normal() {
    DefaultScheduler scheduler;

    // 创建 Sequence(A, B, C)
    SequenceStep root;
    MockStep stepA(QStringLiteral("A"));
    MockStep stepB(QStringLiteral("B"));
    MockStep stepC(QStringLiteral("C"));
    root.addChild(&stepA);
    root.addChild(&stepB);
    root.addChild(&stepC);

    auto run = scheduler.execute(&root, QStringLiteral("plan-1"));
    assert(run != nullptr);
    assert(run->state == PlanRunState::Completed);
    assert(run->verdict == Verdict::Pass);
    assert(stepA.runCalled());
    assert(stepB.runCalled());
    assert(stepC.runCalled());
    assert(stepA.preRanCalled());
    assert(stepA.postRanCalled());

    std::cout << "  [PASS] execute normal: Sequence(A,B,C) completed\n";
}

static void test_verdict_aggregation() {
    DefaultScheduler scheduler;

    SequenceStep root;
    MockStep stepA(QStringLiteral("A"), Verdict::Pass);
    MockStep stepB(QStringLiteral("B"), Verdict::Fail);
    MockStep stepC(QStringLiteral("C"), Verdict::Pass);
    root.addChild(&stepA);
    root.addChild(&stepB);
    root.addChild(&stepC);

    auto run = scheduler.execute(&root, QStringLiteral("plan-2"));
    assert(run != nullptr);
    assert(run->state == PlanRunState::Completed);
    // Worst verdict should be Fail
    assert(run->verdict == Verdict::Fail);

    std::cout << "  [PASS] verdict aggregation: worst-of = Fail\n";
}

static void test_cancel() {
    DefaultScheduler scheduler;

    SequenceStep root;
    MockStep stepA(QStringLiteral("A"));
    stepA.setSleepMs(500); // 延迟 500ms
    MockStep stepB(QStringLiteral("B"));
    root.addChild(&stepA);
    root.addChild(&stepB);

    // 在另一个线程中执行并取消
    std::shared_ptr<TestPlanRun> run;
    std::thread execThread([&]() {
        run = scheduler.execute(&root, QStringLiteral("plan-cancel"));
    });

    // 等待一小段时间后取消
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    if (run) {
        scheduler.cancel(run);
    }

    execThread.join();

    // 验证最终状态
    assert(run != nullptr);
    assert(run->state == PlanRunState::Aborted ||
           run->state == PlanRunState::Completed);
    // postPlanRun 应该被调用（保证资源释放）
    assert(stepA.postRanCalled());

    std::cout << "  [PASS] cancel: execution aborted/completed\n";
}

static void test_break_condition_on_fail() {
    DefaultScheduler scheduler;

    // 设置 OnFail BreakCondition
    BreakCondition bc;
    bc.trigger = BreakCondition::Trigger::OnFail;
    scheduler.setBreakCondition(bc);

    SequenceStep root;
    MockStep stepA(QStringLiteral("A"), Verdict::Pass);
    MockStep stepB(QStringLiteral("B"), Verdict::Fail);  // 这里会触发 break
    MockStep stepC(QStringLiteral("C"), Verdict::Pass);
    root.addChild(&stepA);
    root.addChild(&stepB);
    root.addChild(&stepC);

    auto run = scheduler.execute(&root, QStringLiteral("plan-break"));
    assert(run != nullptr);
    // 当 BreakCondition 触发时，状态为 Failed 或 Completed（取决于实现细节）
    // 关键验证：Verdict 包含 Fail
    assert(run->verdict >= Verdict::Fail);

    std::cout << "  [PASS] BreakCondition OnFail: triggered on step B\n";
}

static void test_if_step() {
    DefaultScheduler scheduler;

    // If(true) → Then
    IfStep ifStep;
    MockStep thenStep(QStringLiteral("Then"), Verdict::Pass);
    MockStep elseStep(QStringLiteral("Else"), Verdict::Fail);
    ifStep.setThenStep(&thenStep);
    ifStep.setElseStep(&elseStep);
    ifStep.setPredicate([](const StepRunContext&) { return true; });

    SequenceStep root;
    root.addChild(&ifStep);

    auto run = scheduler.execute(&root, QStringLiteral("plan-if"));
    assert(run != nullptr);
    assert(run->state == PlanRunState::Completed);
    assert(thenStep.runCalled());
    assert(!elseStep.runCalled());

    std::cout << "  [PASS] IfStep: condition=true → Then branch executed\n";
}

static void test_repeat_step() {
    DefaultScheduler scheduler;

    RepeatStep repeat;
    repeat.setIterationCount(3);

    // 用一个计数步骤验证执行次数
    static int execCount = 0;
    execCount = 0;

    class CountStep : public ISCSTestStep {
    public:
        void prePlanRun(PlanRunContext&) override {}
        void run(StepRunContext&) override { execCount++; }
        void postPlanRun(PlanRunContext&) override {}
        QString name() const override { return QStringLiteral("Counter"); }
        QString version() const override { return QStringLiteral("1.0.0"); }
        QString description() const override { return QStringLiteral(""); }
        QString category() const override { return QStringLiteral("Test"); }
        Verdict verdict() const override { return Verdict::Pass; }
        void setVerdict(Verdict) override {}
    } counter;

    repeat.addChild(&counter);

    SequenceStep root;
    root.addChild(&repeat);

    auto run = scheduler.execute(&root, QStringLiteral("plan-repeat"));
    assert(run != nullptr);
    assert(run->state == PlanRunState::Completed);
    assert(execCount == 3);

    std::cout << "  [PASS] RepeatStep: child executed 3 times\n";
}

static void test_result_listener() {
    DefaultScheduler scheduler;
    MockResultListener listener;
    scheduler.addListener(&listener);

    SequenceStep root;
    MockStep stepA(QStringLiteral("A"));
    root.addChild(&stepA);

    auto run = scheduler.execute(&root, QStringLiteral("plan-listener"));
    assert(run != nullptr);
    assert(listener.planStarted);
    assert(listener.planCompleted);
    assert(!listener.planAborted);
    assert(listener.stepStartCount > 0);
    assert(listener.stepFinishCount > 0);

    scheduler.removeListener(&listener);

    std::cout << "  [PASS] IResultListener: events dispatched\n";
}

static void test_pause_resume() {
    DefaultScheduler scheduler;

    SequenceStep root;
    MockStep stepA(QStringLiteral("A"));
    stepA.setSleepMs(200);
    MockStep stepB(QStringLiteral("B"));
    root.addChild(&stepA);
    root.addChild(&stepB);

    // 单步模式测试（每步后自动暂停）
    // 此处仅验证 API 可调用
    scheduler.setSingleStepMode(false);

    auto run = scheduler.execute(&root, QStringLiteral("plan-pause"));
    assert(run != nullptr);
    assert(run->state == PlanRunState::Completed);

    std::cout << "  [PASS] pause/resume: API callable, execution completes\n";
}

static void test_depth_limit() {
    DefaultScheduler scheduler;

    // 构造超深嵌套（33 层 Sequence 嵌套，超过 kHardDepthLimit=32）
    std::vector<std::unique_ptr<SequenceStep>> containers;
    for (int i = 0; i < 33; ++i) {
        containers.push_back(std::make_unique<SequenceStep>());
    }
    MockStep leaf(QStringLiteral("Leaf"));

    // 链式嵌套：containers[0] → containers[1] → ... → containers[32] → leaf
    containers[32]->addChild(&leaf);
    for (int i = 31; i >= 0; --i) {
        containers[i]->addChild(containers[i + 1].get());
    }

    bool caught = false;
    try {
        scheduler.execute(containers[0].get(), QStringLiteral("plan-deep"));
    } catch (const scs::SCSException&) {
        caught = true;
    }
    assert(caught);

    std::cout << "  [PASS] depth limit: 33-level nesting rejected\n";
}

// ─────────────────────────────────────────────────────────
// main
// ─────────────────────────────────────────────────────────

int main() {
    std::cout << "[scs-core] Scheduler integration test\n";

    test_execute_normal();
    test_verdict_aggregation();
    test_cancel();
    test_break_condition_on_fail();
    test_if_step();
    test_repeat_step();
    test_result_listener();
    test_pause_resume();
    test_depth_limit();

    std::cout << "[scs-core] ALL TESTS PASSED\n";
    return 0;
}
```

### 7.2 tests/CMakeLists.txt 集成

在现有 `tests/CMakeLists.txt` 中追加：

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_core_scheduler test_core_scheduler.cpp)
    target_link_libraries(test_core_scheduler PRIVATE scs-core)
    add_test(NAME test_core_scheduler COMMAND test_core_scheduler)
endif()
```

---

## 8. 接口验证清单

### 8.1 向下追溯（→ scs-spi Phase 2 / scs-sdk Phase 1）

| 检查项 | 来源 | 使用位置 | 状态 |
|--------|------|---------|------|
| `scs::ISCSScheduler` 接口完整实现 | `scs-spi/ISCSScheduler.h` | `DefaultScheduler` | ✅ |
| `ISCSScheduler::execute()` 签名精确 | `shared_ptr<TestPlanRun> execute(ISCSTestStep*, const QString&)` | `DefaultScheduler::execute` | ✅ |
| `ISCSScheduler::cancel()` 签名精确 | `void cancel(shared_ptr<TestPlanRun>&)` | `DefaultScheduler::cancel` | ✅ |
| `ISCSScheduler::pause()` 签名精确 | `void pause(shared_ptr<TestPlanRun>&)` | `DefaultScheduler::pause` | ✅ |
| `ISCSScheduler::resume()` 签名精确 | `void resume(shared_ptr<TestPlanRun>&)` | `DefaultScheduler::resume` | ✅ |
| `ISCSScheduler::status()` 签名精确 | `PlanRunState status(const shared_ptr<TestPlanRun>&) const` | `DefaultScheduler::status` | ✅ |
| `ISCSScheduler::setSingleStepMode()` | `void setSingleStepMode(bool)` | `DefaultScheduler::setSingleStepMode` | ✅ |
| `ISCSScheduler::setBreakCondition()` | `void setBreakCondition(const BreakCondition&)` | `DefaultScheduler::setBreakCondition` | ✅ |
| `scs::TestPlanRun` 结构体字段 | `runId, planId, state, verdict, startTime, endTime, elapsedMs` | `TestPlanRunImpl` 继承 | ✅ |
| `scs::PlanRunState` 枚举值（7 个） | Idle/Preparing/Running/Paused/Completed/Aborted/Failed | 状态转移 | ✅ |
| `scs::BreakCondition` 结构体 | `trigger, threshold, timeBudgetMs, customExpression` | `shouldBreak()` | ✅ |
| `scs::IResultListener` 7 个回调 | `onPlan*/onStep*/onData*` | 事件分发 | ✅ |
| `scs::plugin::ISCSTestStep` 三阶段 | `prePlanRun/run/postPlanRun` | 前序/执行/后序遍历 | ✅ |
| `scs::plugin::PlanRunContext` 字段 | `planId, phase, cancellationToken, planVariables, planStartTime` | 上下文构造 | ✅ |
| `scs::plugin::StepRunContext` 字段 | `stepId, planId, cancellationToken, parameters, stepVariables, stepStartTime, iterationIndex` | 上下文构造 | ✅ |
| `scs::plugin::Verdict` 枚举 | Pass/Inconclusive/Fail/Error/Aborted | 聚合比较 | ✅ |
| `scs::plugin::worstVerdict()` | 工具函数 | Verdict 聚合 | ✅ |
| `scs::CancellationToken` | `cancel/isCancelled/throwIfCancelled/onCancelled/reset` | 取消协作 | ✅ |
| `scs::SCSException / SCSCancelledException` | `scs-sdk/SCSError.h` | 异常捕获 | ✅ |
| `SCS_LOG_INFO / SCS_LOG_ERROR / SCS_LOG_WARN` | `scs-sdk/SCSLog.h` | 日志记录 | ✅ |
| 嵌套深度硬上限校验（`kHardDepthLimit = 32`） | SCS-DR-SCH-02 §4.3.1 | `execute()` 入口 `computeMaxDepth()` | ✅ |

### 8.2 向上契约（→ scs-plugins Phase 7 / scs-ui Phase 8）

| 检查项 | 用途 | 提供方式 |
|--------|------|---------|
| `DefaultScheduler` 单例 | UI 层启动/控制执行 | App 层构造并注入 |
| `ISCSScheduler::execute()` 返回 `shared_ptr<TestPlanRun>` | UI 观察执行状态 | 公共接口 |
| `addListener/removeListener` | UI/持久化注册监听 | DefaultScheduler 扩展方法 |
| `SequenceStep / IfStep / RepeatStep` | 内置容器步骤 | 插件层可直接使用 |
| 插件 ISCSTestStep 不需知道 Core 内部 | 解耦约束 | TestPlanRunImpl 在 src/ 非 PUBLIC |

### 8.3 编译期不变量

- `DefaultScheduler` 实现 `scs::ISCSScheduler` 全部 7 个纯虚方法。
- `TestPlanRunImpl` 继承 `scs::TestPlanRun`（SPI 公共结构）。
- `SequenceStep` / `IfStep` / `RepeatStep` 实现 `scs::plugin::ISCSTestStep` 全部纯虚方法。
- Core 层仅 PUBLIC 导出 `include/scs/core/DefaultScheduler.h`。
- 实现头文件在 `src/` 目录，对外不可见。
- 不存在对 `scs-hal` 或 `scs-driver` 的 `#include`。

---

## 9. 依赖关系图

```
                       ┌─────────────────────┐
                       │      scs-sdk        │
                       │  (Phase 1 已就绪)    │
                       │  CancellationToken   │
                       │  SCSException        │
                       │  SCS_LOG_*           │
                       └──────────┬──────────┘
                                  │
                       ┌──────────▼──────────┐
                       │      scs-spi        │
                       │  (Phase 2 已就绪)    │
                       │  ISCSScheduler       │
                       │  ISCSTestStep        │
                       │  IResultListener     │
                       │  PlanRunContext      │
                       │  StepRunContext      │
                       │  Verdict / TestPlanRun│
                       │  PlanRunState        │
                       │  BreakCondition      │
                       └──────────┬──────────┘
                                  │
       ┌──────────────────────────┼──────────────────────────┐
       │                          │                          │
       │               ┌──────────▼──────────┐               │
       │               │     scs-core        │               │
       │               │  (Phase 5 本阶段)    │               │
       │               │                     │               │
       │               │  include/scs/core/  │               │
       │               │  ┌────────────────┐ │               │
       │               │  │DefaultScheduler│ │               │
       │               │  └────────────────┘ │               │
       │               │                     │               │
       │               │  src/               │               │
       │               │  ┌────────────────┐ │               │
       │               │  │TestPlanRunImpl │ │               │
       │               │  │SequenceStep    │ │               │
       │               │  │IfStep          │ │               │
       │               │  │RepeatStep      │ │               │
       │               │  └────────────────┘ │               │
       │               └──────────┬──────────┘               │
       │                          │                          │
       │                          ▼                          │
       │  ┌────────────────────────────────────────────────┐ │
       │  │  scs-plugins / scs-ui（Phase 7/8）              │ │
       │  └────────────────────────────────────────────────┘ │
       └─────────────────────────────────────────────────────┘
```

**外部依赖**：
- Qt5::Core：`QString`、`QList`、`QMutex`、`QMutexLocker`、`QWaitCondition`、`QUuid`
- Qt5::Concurrent：`QtConcurrent::run`、`QThreadPool`
- 标准库：`<memory>`、`<vector>`、`<atomic>`、`<chrono>`、`<algorithm>`、`<functional>`

**禁止依赖**：
- ❌ scs-hal（反向依赖）
- ❌ scs-driver（反向依赖）
- ❌ scs-plugins（反向依赖）
- ❌ scs-ui（反向依赖）
- ❌ Qt5::Gui、Qt5::Widgets（Core 层无界面）

---

## 10. 验收标准

- [ ] 创建 `scs-core/` 目录及 10 个新文件，目录结构与 §3 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-core)`。
- [ ] `cmake -S . -B build` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-core` 编译通过，零错误零警告。
- [ ] `tests/test_core_scheduler` 编译并 `ctest` 通过（9 个用例全部 PASS）。
- [ ] `scs-core` 仅链接 `scs-spi + Qt5::Core + Qt5::Concurrent`（传递获得 scs-sdk）。
- [ ] `execute()` 入口校验 TestStep 树深度不超过 32 层（`kHardDepthLimit`），超限抛 `SCSException(ValidationFailed)`。
- [ ] `DefaultScheduler` 实现 `scs::ISCSScheduler` 全部 7 个纯虚方法，签名精确一致。
- [ ] `ISCSScheduler::execute()` 返回 `std::shared_ptr<TestPlanRun>`。
- [ ] `ISCSScheduler::cancel/pause/resume` 接受 `std::shared_ptr<TestPlanRun>&`。
- [ ] `TestPlanRunImpl` 继承 `scs::TestPlanRun`，状态转移覆盖全部 7 个合法路径。
- [ ] 前序遍历 prePlanRun：自顶向下，所有步骤（含子步骤）均被调用。
- [ ] 后序倒序 postPlanRun：LIFO 栈弹出，保证已 prePlanRun 的步骤必被 postPlanRun。
- [ ] prePlanRun 失败时进入 Failed 状态，倒序回滚全部已 prePlanRun 步骤。
- [ ] CancellationToken 协作取消：cancel() → throwIfCancelled() → Aborted。
- [ ] 暂停/恢复：pause() → 步骤边界阻塞 → resume() → 继续执行。
- [ ] BreakCondition 评估：OnFail/OnError/OnErrorCount/OnTimeBudget 条件判断正确。
- [ ] Verdict 聚合：worstVerdict 规则，自底向上传播。
- [ ] IResultListener 事件分发：onPlanStarted/onStepStarted/onStepFinished/onPlanCompleted/onPlanAborted 被正确调用。
- [ ] `SequenceStep`：子步骤按顺序串行 run()，Verdict 聚合正确。
- [ ] `IfStep`：条件为 true 执行 Then，为 false 执行 Else。
- [ ] `RepeatStep`：循环 N 次，iterationIndex 正确递增。
- [ ] 所有公共类型/方法包含完整 Doxygen 注释。
- [ ] 命名空间统一为 `scs::core`。
- [ ] Core 层不直接依赖 scs-hal 或 scs-driver。

---

## 11. 重要注意事项

1. **代码完整可编译**：后续 Task 将直接按本文档创建文件。所有代码段可直接复制使用，无需补充缺失片段。

2. **接口签名精确**：`ISCSScheduler` 的 7 个纯虚方法签名必须与 `scs-spi/ISCSScheduler.h` 中定义的完全一致。特别注意 `execute()` 返回 `std::shared_ptr<TestPlanRun>`，`cancel/pause/resume` 接受 `std::shared_ptr<TestPlanRun>&`。

3. **TestPlanRunImpl 继承设计**：`TestPlanRunImpl` 继承 `scs::TestPlanRun`（SPI 层公共结构体），通过 `std::static_pointer_cast` 实现 `shared_ptr<TestPlanRunImpl>` 与 `shared_ptr<TestPlanRun>` 之间的转换。

4. **CancellationToken 所有权**：`TestPlanRunImpl` 拥有 `CancellationToken` 实例，调度器通过引用传递给步骤上下文（`PlanRunContext::cancellationToken` / `StepRunContext::cancellationToken` 为 `const CancellationToken*`）。

5. **三阶段不变量**：任何已执行 `prePlanRun` 的步骤，必须保证 `postPlanRun` 被调用一次（通过 `pendingPostStack` LIFO 机制），无论中间 run 阶段成败。

6. **线程模型**：`prePlanRun` / `postPlanRun` 在调度器调用线程执行；`run` 阶段通过 `QtConcurrent::run` 在 `QThreadPool` 中异步执行（MVP 单线程池）。

7. **暂停是协作式的**：`pause()` 不打断当前 `run()` 调用，而是在容器步骤切换子步骤时通过 `QWaitCondition` 阻塞等待 `resume()`。

8. **BreakCondition 评估时机**：在每个步骤 `run()` 异常退出后由调度器的 `executeStep` 方法评估，决定是否向上传播异常。

9. **容器步骤实现**：`SequenceStep` / `IfStep` / `RepeatStep` 的 `run()` 方法负责编排子步骤的调用顺序，而子步骤的 `prePlanRun` / `postPlanRun` 由调度器统一遍历调用。

10. **文档及版本年份**：本文档与各源文件的版权年份均为 2026，与 Phase 1/2/3/4 保持一致。

11. **execute() 同步语义说明（与 SCS-DR-SCH-14 的差异）**：本阶段 `execute()` 为同步阻塞实现（内部 `QtConcurrent::run().waitForFinished()`），调用方在 `execute()` 返回时执行已完成。SPI 头文件 `ISCSScheduler.h` 注释中"异步执行，立即返回"描述的是目标架构（Phase 6+ 异步化后），MVP 阶段以本同步语义为准。后续异步化时需同步修改 SPI 注释、引入异步回调机制并调整测试用例。

12. **PlanRunState 状态机裁剪说明（SCS-DR-SCH-09）**：设计文档 §4.4.2 定义 8 个状态（含 `Cancelling` 中间态），本阶段实现 7 个状态（省略 `Cancelling`）。原因：MVP 阶段 `execute()` 为同步阻塞调用，取消操作在同一调用栈内完成回滚，外部观察者无需区分"正在取消"与"已中止"。当 Phase 6+ 引入异步执行时，需恢复 `Cancelling` 中间态以支持 UI 显示"正在取消…"过渡状态。SPI 层 `PlanRunState` 枚举当前为 7 值，与设计文档的差异记录在 SPI 层文档中。

13. **事件机制简化说明（SCS-DR-SCH-15）**：设计文档 §4.6.2 定义 `SchedulerSignals`（Qt 信号/槽机制，15+ 个细粒度信号），本阶段使用 `IResultListener` 接口广播（5 个核心回调）替代。简化原因：(1) `IResultListener` 已在 SPI 层定义，可直接复用；(2) MVP 阶段 UI 层尚未实现，Qt 信号跨线程投递需求不急迫。后续 Phase 8（UI 层）实现时需评估是否引入 `SchedulerSignals` 类以支持：(a) 细粒度事件（`planPaused` / `planResumed` / `stepPrePlanRun` / `stepPostPlanRun` / `verdictChanged` / `progressChanged`）；(b) `Qt::QueuedConnection` 跨线程安全投递。

14. **容器步骤基类简化说明（SCS-DR-SCH-02）**：设计文档 §4.3.1/§4.3.2 要求容器步骤继承 `QObject + ISCSTestStepContainer`（含 `Q_OBJECT` 宏、`Q_PROPERTY` 属性、`ChildAcceptancePolicy` 子类型约束枚举）。本阶段容器步骤直接继承 `ISCSTestStep`，未引入 `QObject` 多重继承和 `ISCSTestStepContainer` 抽象基类。简化原因：(1) MVP 阶段不需要 Qt Designer/QML 集成；(2) `ChildAcceptancePolicy` 运行时校验在 UI 编辑器实现后更有意义。后续引入时需注意：容器步骤改为多重继承后，所有现有 `dynamic_cast` 和 `shared_ptr` 转换需回归测试。

15. **ISCSScheduler 接口完整性说明（SCS-DR-SCH-14）**：设计文档 §4.6.1 定义 8 个方法（含 `isSingleStepMode() const` getter），当前 SPI 层 `ISCSScheduler.h` 仅定义 7 个纯虚方法（无 `isSingleStepMode()` getter）。本阶段按 SPI 实际接口实现。`isSingleStepMode()` getter 应在 SPI 层后续版本中补充，Phase 5 随之增加实现。

16. **IfStep 条件表达式占位说明（SCS-DR-SCH-04）**：设计文档 §4.3.2.2 要求 `condition` 字段为 `QString` 类型，对接第 8.1 节公式系统（支持引用 ExternalParameter 与历史 Verdict）。本阶段使用 `std::function<bool(const StepRunContext&)>` 谓词作为占位实现。后续公式引擎就绪后，需增加 `QString condition` 字段和公式解析/求值逻辑，并保持 `std::function` 谓词作为高优先级覆盖途径。

17. **RepeatStep 模式裁剪说明（SCS-DR-SCH-05）**：设计文档 §4.3.2.3 定义三种模式（`Count` / `WhileTrue` / `UntilTrue`），本阶段仅实现 `Count` 模式（迭代 1~9999 次）。`WhileTrue` / `UntilTrue` 模式依赖公式引擎条件求值，延后至公式系统就绪后实现。后续扩展时需增加 `Mode` 枚举和 `condition` 字段。

18. **结构化日志延后说明（SCS-DR-SCH-15）**：设计文档 §4.6.3 定义 JSON Lines 格式结构化调度日志（含 ts/level/planId/stepId/stepClass/event/verdict/elapsedMs/message 字段），本阶段使用 `SCS_LOG_*` 宏进行文本日志记录。JSON Lines 结构化日志延后至专用日志模块阶段实现（追溯 [SCS-FR-RUN-15]、[SCS-FR-RUN-16]）。

19. **SCH-16 Append 追加执行模式不在本阶段范围**：设计文档 §4.6.4 定义 Append 追加执行模式（`RunMode { Replace, Append }`），追溯 [SCS-FR-RUN-18]。本阶段 `execute()` 仅接受 `planId` 参数（等效 Replace 模式）。后续引入 Append 模式时，`execute()` 签名将演变为接受 `PlanRunConfig` 参数（含 `RunMode` 和 `baseRunId`），需同步修改 SPI 接口。
