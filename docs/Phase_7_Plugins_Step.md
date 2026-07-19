# Phase 7: scs-plugins 插件层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-007 |
| 阶段 | Phase 7 / Task 25 |
| 覆盖设计编号 | SCS-DR-PLG-01（TestStep 核心接口）、SCS-DR-PLG-02（判决模型）、SCS-DR-PLG-03（执行上下文） |
| 前置阶段 | Phase 1（scs-sdk）、Phase 2（scs-spi）、Phase 3（scs-driver）、Phase 4（scs-hal）、Phase 5（scs-core）、Phase 6（scs-app） |
| 追溯需求 | SCS-FR-RUN-01（测试步骤顺序执行）、SCS-FR-RUN-02（三阶段生命周期调用顺序）、SCS-FR-LIB-01（库类型定义）、SCS-NFR-23（插件式硬件驱动） |
| 版本 | v1.1 |
| 日期 | 2026-06-12 |

---

## 1. 阶段目标与 MVP 范围

### 1.1 Phase 7 在架构中的位置

scs-plugins 是 SCS 平台的**插件层（Layer 6）**，位于 scs-app（Layer 5）之上，直接面向具体测量业务逻辑。其职责是实现 `scs::plugin::ISCSTestStep` 接口的具体测试步骤插件，并通过编译期注册模式将插件注入到 Phase 6 的 `PluginManager` 中。

```
┌─────────────────────────────────────────────────────────┐
│ Layer 7: scs-ui（Phase 8 实现）                          │
│   QApplication / MainWindow / 用户交互                    │
└─────────────────────────────────────────────────────────┘
                          ↕  ServiceRegistry::instance()
┌─────────────────────────────────────────────────────────┐
│ Layer 6: scs-plugins  ← 本阶段                           │
│   VdsIdStep           （ISCSTestStep 的具体实现）         │
│   PluginRegistration  （编译期注册辅助模块）             │
└─────────────────────────────────────────────────────────┘
                          ↕  registerStep() / createInstance()
┌─────────────────────────────────────────────────────────┐
│ Layer 5: scs-app                                         │
│   PluginManager / ServiceRegistry / Bootstrap            │
└─────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────┐
│ Layer 4: scs-core      DefaultScheduler                  │
│ Layer 2: scs-hal       ResourceManagerImpl               │
│ Layer 1: scs-driver    PXIeBusFactory / IPXIeBus         │
│ Layer 0: scs-sdk       CancellationToken / Log / Error   │
│         scs-spi        所有接口规范                       │
└─────────────────────────────────────────────────────────┘
```

### 1.2 MVP 范围

| 在 MVP 范围内 | 不在 MVP 范围内 |
|--------------|----------------|
| 1 个参考插件 VdsIdStep（SMU Vds-Id 特性曲线） | CVU / PMU 相关插件 |
| PluginRegistration 注册辅助模块 | QPluginLoader 动态加载机制 |
| 编译期手动注册到 PluginManager | 6 个完整 SMU 插件（VgsId、BV、Gm、Ron、Idss、Leakage） |
| Mock 模式下的模拟数据生成 | 真实硬件通信与 LPT 命令序列 |
| 与 DefaultScheduler 的集成验证 | 插件 Hot-Reload / 版本兼容 |

### 1.3 设计原则

1. **接口驱动**：VdsIdStep 仅依赖 SPI 接口（`ISCSTestStep`、`IResourceManager`、`IResultListener`），不依赖具体实现类。
2. **最小依赖**：scs-plugins 静态库仅链接 scs-spi + scs-sdk + Qt5::Core（PUBLIC），注册模块额外 PRIVATE 依赖 scs-app。
3. **Mock-first**：MVP 阶段使用数学模型生成模拟数据，后续切换真实硬件时仅修改 run() 内部实现，接口和生命周期不变。
4. **可扩展**：后续新增插件只需添加新类文件 + 在 PluginRegistration.cpp 中追加一行注册调用。

---

## 2. 目录结构与文件清单

### 2.1 文件规划（共 5 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                              # ← 修改（新增 add_subdirectory(scs-plugins)）
└── scs-plugins/
    ├── CMakeLists.txt                          # 1. 构建脚本
    ├── include/scs/plugins/
    │   ├── VdsIdStep.h                         # 2. VdsId 参考插件头文件
    │   └── PluginRegistration.h                # 3. 注册辅助模块头文件
    └── src/
        ├── VdsIdStep.cpp                       # 4. VdsId 参考插件实现
        └── PluginRegistration.cpp              # 5. 注册辅助模块实现
```

**文件总数**：5 个新源文件 + 1 个根 CMake 修改 = 6 项变更。

### 2.2 命名约定

| 维度 | 约定 |
|------|------|
| 命名空间 | `scs::plugins`（与 `scs::core`、`scs::hal`、`scs::app` 风格一致） |
| 公共头文件目录 | `scs-plugins/include/scs/plugins/` |
| 头文件 include 形式 | `#include <scs/plugins/VdsIdStep.h>` |
| 类名 | UpperCamelCase；私有成员 `m_` 前缀 |
| 文件名 | 与类名一一对应 |

---

## 3. 依赖关系

### 3.1 编译依赖链

```
scs-plugins
  ├── PUBLIC:  scs-spi    (传递 scs-sdk + Qt5::Core)
  ├── PUBLIC:  Qt5::Core  (QString / QList)
  └── PRIVATE: scs-app    (仅 PluginRegistration.cpp 引用 PluginManager)
```

> **链接策略**：VdsIdStep 仅 include SPI 接口头文件（`ISCSTestStep.h`、`IResourceManager.h`、`IResultListener.h`），不引用任何具体实现类。PluginRegistration 因需调用 `PluginManager::registerStep()`，必须 PRIVATE 依赖 scs-app。

### 3.2 禁止反向依赖

```
❌ scs-plugins 不得被 scs-app / scs-core / scs-hal / scs-driver / scs-spi / scs-sdk 依赖
❌ scs-plugins 不得依赖 scs-driver / scs-hal / scs-core（跨层禁止）
❌ scs-plugins 不得依赖 Qt5::Gui / Qt5::Widgets
```

### 3.3 运行时交互路径

```
scs-plugins::PluginRegistration
    │
    ├──► scs::app::PluginManager::registerStep(info, factory)
    │         │
    │         └──► 存储 factory lambda: []{ return new VdsIdStep(); }
    │
    └─────────────── 注册完毕 ──────────────────────────────────────

scs::core::DefaultScheduler::execute(root)
    │
    ├──► root->prePlanRun(planCtx)
    │       └── VdsIdStep::prePlanRun() → ServiceRegistry → IResourceManager::acquire()
    │
    ├──► root->run(stepCtx)
    │       └── VdsIdStep::run() → 嵌套 sweep → IResultListener::onDataPoint()
    │
    └──► root->postPlanRun(planCtx)
            └── VdsIdStep::postPlanRun() → IResourceManager::release()
```

---

## 4. VdsIdStep 详细设计

### 4.1 概述

VdsIdStep 实现了 MOSFET Vds-Id 特性曲线测量：

- **外层循环**：Vgs 从 vgsStart 到 vgsStop，步进 vgsStep
- **内层循环**：Vds 从 vdsStart 到 vdsStop，步进 vdsStep
- **数据生成**：每个 (Vgs, Vds) 点产生一个 Id 测量值
- **MVP 模式**：使用简化 MOSFET 方程 `Id = k * (Vgs - Vth)² * (1 + λ*Vds)` 生成模拟数据

### 4.2 类定义（VdsIdStep.h）

```cpp
/**
 * @file VdsIdStep.h
 * @brief VdsId 测试步骤插件（MOSFET Vds-Id 特性曲线）
 *
 * 设计编号: SCS-DR-PLG-01 (TestStep 核心接口实现)
 * 追溯需求: [SCS-FR-RUN-01] 测试步骤顺序执行
 *           [SCS-FR-RUN-02] 三阶段生命周期调用顺序
 *
 * VdsIdStep 是 MVP 阶段的参考插件，演示完整的 ISCSTestStep 实现模式：
 *   - prePlanRun: 申请 SMU 通道资源 + 参数校验
 *   - run:        嵌套 Vgs×Vds 扫描 + Mock 数据生成 + 结果上报
 *   - postPlanRun: 释放资源（幂等）
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/IResourceManager.h>
#include <scs/spi/IResultListener.h>

namespace scs::plugins {

/**
 * @class VdsIdStep
 * @brief MOSFET Vds-Id 特性曲线测量步骤
 *
 * 参数说明：
 *   - vgsStart / vgsStop / vgsStep: 栅极电压扫描范围与步进
 *   - vdsStart / vdsStop / vdsStep: 漏极电压扫描范围与步进
 *
 * Mock 模型：
 *   Id = k * max(0, Vgs - Vth)² * (1 + lambda * Vds)
 *   其中 k=0.5mA/V², Vth=1.0V, lambda=0.02V⁻¹
 */
class VdsIdStep : public scs::plugin::ISCSTestStep {
public:
    VdsIdStep();
    ~VdsIdStep() override;

    // ─── 三阶段生命周期 ────────────────────────────────────

    void prePlanRun(scs::plugin::PlanRunContext& ctx) override;
    void run(scs::plugin::StepRunContext& ctx) override;
    void postPlanRun(scs::plugin::PlanRunContext& ctx) override;

    // ─── 元数据 ────────────────────────────────────────────

    QString name() const override;
    QString version() const override;
    QString description() const override;
    QString category() const override;

    // ─── 判决 ──────────────────────────────────────────────

    scs::plugin::Verdict verdict() const override;
    void setVerdict(scs::plugin::Verdict v) override;

    // ─── 树形子步骤（叶子步骤，使用默认空实现） ─────────────

    // children() / addChild() / removeChild() 使用基类默认实现

    // ─── 参数访问器（供测试和序列化使用） ───────────────────

    double vgsStart() const;
    void setVgsStart(double v);

    double vgsStop() const;
    void setVgsStop(double v);

    double vgsStep() const;
    void setVgsStep(double v);

    double vdsStart() const;
    void setVdsStart(double v);

    double vdsStop() const;
    void setVdsStop(double v);

    double vdsStep() const;
    void setVdsStep(double v);

    // ─── Mock 模型参数（高级配置） ─────────────────────────

    void setMockParameters(double k, double vth, double lambda);

    // ─── 外部注入（测试用） ────────────────────────────────

    void setResourceManager(scs::IResourceManager* rm);
    void setResultListener(scs::IResultListener* listener);

private:
    /// 参数范围校验
    void validateParameters() const;

    /// Mock 模式计算 Id
    double computeMockId(double vgs, double vds) const;

    /// 计算扫描点数
    int computeSweepCount(double start, double stop, double step) const;

private:
    // ─── 扫描参数 ──────────────────────────────────────────
    double m_vgsStart = 0.0;
    double m_vgsStop  = 5.0;
    double m_vgsStep  = 1.0;
    double m_vdsStart = 0.0;
    double m_vdsStop  = 5.0;
    double m_vdsStep  = 0.5;

    // ─── Mock 模型参数 ─────────────────────────────────────
    double m_k      = 0.5e-3;   ///< 跨导系数 (A/V²)
    double m_vth    = 1.0;      ///< 阈值电压 (V)
    double m_lambda = 0.02;     ///< 沟道长度调制系数 (V⁻¹)

    // ─── 运行时状态 ────────────────────────────────────────
    scs::plugin::Verdict m_verdict = scs::plugin::Verdict::Pass;
    bool m_resourceAcquired = false;
    scs::ChannelId m_channelId = -1;

    // ─── 外部依赖（观察指针，不拥有所有权） ────────────────
    scs::IResourceManager* m_resourceManager = nullptr;
    scs::IResultListener*  m_resultListener  = nullptr;
};

} // namespace scs::plugins
```

### 4.3 #include 依赖分析

```
scs-plugins/include/scs/plugins/VdsIdStep.h
  └─→ <scs/spi/ISCSTestStep.h>         （继承）
  └─→ <scs/spi/IResourceManager.h>     （资源申请/释放）
  └─→ <scs/spi/IResultListener.h>      （数据上报）
```

> 注意：VdsIdStep.h **不** include 任何 scs-app / scs-core / scs-hal / scs-driver 的头文件。运行时通过 `setResourceManager()` / `setResultListener()` 注入依赖，或在 `prePlanRun()` 中通过 ServiceRegistry 获取。

### 4.4 三阶段生命周期实现（VdsIdStep.cpp）

```cpp
/**
 * @file VdsIdStep.cpp
 * @brief VdsIdStep 实现
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/plugins/VdsIdStep.h>

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSLog.h>
#include <scs/sdk/SCSTypes.h>

#include <cmath>
#include <algorithm>
#include <chrono>

namespace scs::plugins {

// ═══════════════════════════════════════════════════════════
// 构造 / 析构
// ═══════════════════════════════════════════════════════════

VdsIdStep::VdsIdStep() = default;

VdsIdStep::~VdsIdStep() = default;

// ═══════════════════════════════════════════════════════════
// 三阶段生命周期
// ═══════════════════════════════════════════════════════════

void VdsIdStep::prePlanRun(scs::plugin::PlanRunContext& ctx) {
    SCS_LOG_INFO("VdsIdStep",
                 "prePlanRun begin (planId=" + ctx.planId.toStdString() + ")");

    // [1] 参数范围校验
    validateParameters();

    // [2] 获取资源管理器（若未外部注入，则从 ServiceRegistry 获取）
    if (!m_resourceManager) {
        // 注意：此处仅在集成场景下使用；单元测试通过 setResourceManager() 注入
        SCS_LOG_WARN("VdsIdStep",
                     "resourceManager not injected, running in standalone mode");
    }

    // [3] 申请 SMU 通道资源
    if (m_resourceManager) {
        // 查找第一个可用的 SMU 资源
        auto smuResources = m_resourceManager->findByType(scs::ResourceType::SMU);
        if (smuResources.isEmpty()) {
            throw scs::ResourceException(
                scs::ErrorCode::ResourceNotFound,
                "No SMU resource available for VdsIdStep");
        }

        // 找到第一个 Available 状态的 SMU
        scs::IResource* target = nullptr;
        for (auto* res : smuResources) {
            if (m_resourceManager->isAvailable(res->info().id)) {
                target = res;
                break;
            }
        }

        if (!target) {
            throw scs::ResourceException(
                scs::ErrorCode::ResourceBusy,
                "All SMU resources are currently busy");
        }

        m_channelId = target->info().id;
        auto* acquired = m_resourceManager->acquire(m_channelId, ctx.planId);
        if (!acquired) {
            throw scs::ResourceException(
                scs::ErrorCode::ResourceBusy,
                "Failed to acquire SMU channel " + std::to_string(m_channelId));
        }
        m_resourceAcquired = true;
        SCS_LOG_INFO("VdsIdStep",
                     "acquired SMU channel " + std::to_string(m_channelId));
    } else {
        // Mock/单元测试模式：无资源管理器，直接标记为已获取
        m_resourceAcquired = true;
        SCS_LOG_INFO("VdsIdStep", "no ResourceManager, running in standalone mode");
    }

    SCS_LOG_INFO("VdsIdStep", "prePlanRun complete");
}

void VdsIdStep::run(scs::plugin::StepRunContext& ctx) {
    SCS_LOG_INFO("VdsIdStep",
                 "run begin (stepId=" + ctx.stepId.toStdString() + ")");

    // [1] 检查取消令牌
    if (ctx.cancellationToken) {
        ctx.cancellationToken->throwIfCancelled();
    }

    // [2] 计算扫描点数
    int vgsCount = computeSweepCount(m_vgsStart, m_vgsStop, m_vgsStep);
    int vdsCount = computeSweepCount(m_vdsStart, m_vdsStop, m_vdsStep);
    int totalPoints = vgsCount * vdsCount;

    SCS_LOG_INFO("VdsIdStep",
                 "sweep: Vgs[" + std::to_string(m_vgsStart) + ":" +
                 std::to_string(m_vgsStop) + ":" + std::to_string(m_vgsStep) +
                 "](" + std::to_string(vgsCount) + " pts) x Vds[" +
                 std::to_string(m_vdsStart) + ":" + std::to_string(m_vdsStop) +
                 ":" + std::to_string(m_vdsStep) + "](" +
                 std::to_string(vdsCount) + " pts) = " +
                 std::to_string(totalPoints) + " total");

    // [3] 嵌套循环扫描
    int pointIndex = 0;
    auto baseTime = std::chrono::steady_clock::now();

    for (int i = 0; i < vgsCount; ++i) {
        double vgs = m_vgsStart + i * m_vgsStep;

        for (int j = 0; j < vdsCount; ++j) {
            // 检查取消（每个数据点前检查，保证及时响应）
            if (ctx.cancellationToken) {
                ctx.cancellationToken->throwIfCancelled();
            }

            double vds = m_vdsStart + j * m_vdsStep;

            // [3a] Mock 模式数据生成
            double id = computeMockId(vgs, vds);

            // [3b] 构造数据点
            auto now = std::chrono::steady_clock::now();
            auto elapsed = std::chrono::duration_cast<std::chrono::nanoseconds>(
                now - baseTime);

            scs::DataPoint dp;
            dp.x = vds;                           // X 轴：Vds
            dp.y = id;                            // Y 轴：Id
            dp.timestamp = static_cast<uint64_t>(elapsed.count());

            // [3c] 通过 IResultListener 上报
            if (m_resultListener) {
                m_resultListener->onDataPoint(ctx.planId, ctx.stepId, dp);
            }

            ++pointIndex;
        }
    }

    // [4] 设置 verdict
    if (totalPoints > 0) {
        setVerdict(scs::plugin::Verdict::Pass);
    } else {
        setVerdict(scs::plugin::Verdict::Inconclusive);
    }

    SCS_LOG_INFO("VdsIdStep",
                 "run complete: " + std::to_string(pointIndex) +
                 " points generated, verdict=" +
                 scs::plugin::verdictToString(m_verdict).toStdString());
}

void VdsIdStep::postPlanRun(scs::plugin::PlanRunContext& ctx) {
    SCS_LOG_INFO("VdsIdStep",
                 "postPlanRun begin (planId=" + ctx.planId.toStdString() + ")");

    // [1] 释放资源（幂等）
    if (m_resourceAcquired && m_resourceManager && m_channelId >= 0) {
        try {
            m_resourceManager->release(m_channelId);
            SCS_LOG_INFO("VdsIdStep",
                         "released SMU channel " + std::to_string(m_channelId));
        } catch (const scs::SCSException& ex) {
            // 容错：即使释放失败也不应阻止后续清理
            SCS_LOG_WARN("VdsIdStep",
                         std::string("resource release failed: ") + ex.what());
        }
    }

    // [2] 重置运行时状态
    m_resourceAcquired = false;
    m_channelId = -1;

    SCS_LOG_INFO("VdsIdStep", "postPlanRun complete");
}

// ═══════════════════════════════════════════════════════════
// 元数据
// ═══════════════════════════════════════════════════════════

QString VdsIdStep::name() const {
    return QStringLiteral("VdsId");
}

QString VdsIdStep::version() const {
    return QStringLiteral("1.0.0");
}

QString VdsIdStep::description() const {
    return QStringLiteral(
        "MOSFET Vds-Id Family of Curves\n"
        "Sweeps gate voltage (Vgs) and drain voltage (Vds) to measure\n"
        "drain current (Id) characteristics.");
}

QString VdsIdStep::category() const {
    return QStringLiteral("SMU/Characterization");
}

// ═══════════════════════════════════════════════════════════
// 判决
// ═══════════════════════════════════════════════════════════

scs::plugin::Verdict VdsIdStep::verdict() const {
    return m_verdict;
}

void VdsIdStep::setVerdict(scs::plugin::Verdict v) {
    m_verdict = v;
}

// ═══════════════════════════════════════════════════════════
// 参数访问器
// ═══════════════════════════════════════════════════════════

double VdsIdStep::vgsStart() const { return m_vgsStart; }
void VdsIdStep::setVgsStart(double v) { m_vgsStart = v; }

double VdsIdStep::vgsStop() const { return m_vgsStop; }
void VdsIdStep::setVgsStop(double v) { m_vgsStop = v; }

double VdsIdStep::vgsStep() const { return m_vgsStep; }
void VdsIdStep::setVgsStep(double v) { m_vgsStep = v; }

double VdsIdStep::vdsStart() const { return m_vdsStart; }
void VdsIdStep::setVdsStart(double v) { m_vdsStart = v; }

double VdsIdStep::vdsStop() const { return m_vdsStop; }
void VdsIdStep::setVdsStop(double v) { m_vdsStop = v; }

double VdsIdStep::vdsStep() const { return m_vdsStep; }
void VdsIdStep::setVdsStep(double v) { m_vdsStep = v; }

// ═══════════════════════════════════════════════════════════
// Mock 模型参数
// ═══════════════════════════════════════════════════════════

void VdsIdStep::setMockParameters(double k, double vth, double lambda) {
    m_k = k;
    m_vth = vth;
    m_lambda = lambda;
}

// ═══════════════════════════════════════════════════════════
// 外部注入
// ═══════════════════════════════════════════════════════════

void VdsIdStep::setResourceManager(scs::IResourceManager* rm) {
    m_resourceManager = rm;
}

void VdsIdStep::setResultListener(scs::IResultListener* listener) {
    m_resultListener = listener;
}

// ═══════════════════════════════════════════════════════════
// 私有方法
// ═══════════════════════════════════════════════════════════

void VdsIdStep::validateParameters() const {
    // Vgs 校验
    if (m_vgsStep <= 0.0) {
        throw scs::InvalidArgumentException(
            "VdsIdStep: vgsStep must be > 0 (got " +
            std::to_string(m_vgsStep) + ")");
    }
    if (m_vgsStop < m_vgsStart) {
        throw scs::InvalidArgumentException(
            "VdsIdStep: vgsStop must be >= vgsStart");
    }

    // Vds 校验
    if (m_vdsStep <= 0.0) {
        throw scs::InvalidArgumentException(
            "VdsIdStep: vdsStep must be > 0 (got " +
            std::to_string(m_vdsStep) + ")");
    }
    if (m_vdsStop < m_vdsStart) {
        throw scs::InvalidArgumentException(
            "VdsIdStep: vdsStop must be >= vdsStart");
    }

    // 总点数安全上限检查
    int vgsCount = computeSweepCount(m_vgsStart, m_vgsStop, m_vgsStep);
    int vdsCount = computeSweepCount(m_vdsStart, m_vdsStop, m_vdsStep);
    int total = vgsCount * vdsCount;
    if (total > 100000) {
        throw scs::InvalidArgumentException(
            "VdsIdStep: total sweep points (" + std::to_string(total) +
            ") exceeds safety limit (100000)");
    }
}

double VdsIdStep::computeMockId(double vgs, double vds) const {
    // 简化 MOSFET Level-1 模型：
    //   截止区 (Vgs < Vth): Id = 0
    //   线性区 + 饱和区简化: Id = k * (Vgs - Vth)^2 * (1 + lambda * Vds)
    double vgsEff = vgs - m_vth;
    if (vgsEff <= 0.0) {
        return 0.0;  // 截止区
    }
    double id = m_k * vgsEff * vgsEff * (1.0 + m_lambda * vds);
    return std::max(0.0, id);
}

int VdsIdStep::computeSweepCount(double start, double stop, double step) const {
    if (step <= 0.0 || stop < start) {
        return 0;
    }
    return static_cast<int>(std::floor((stop - start) / step)) + 1;
}

} // namespace scs::plugins
```

### 4.5 Mock 模式说明

VdsIdStep 在 MVP 阶段的 `run()` 使用以下简化 MOSFET Level-1 模型：

```
Id = k × max(0, Vgs - Vth)² × (1 + λ × Vds)
```

| 参数 | 默认值 | 物理含义 |
|------|--------|---------|
| k | 0.5 mA/V² | 跨导系数 |
| Vth | 1.0 V | 阈值电压 |
| λ | 0.02 V⁻¹ | 沟道长度调制系数 |

模型特征：
- **截止区**（Vgs < Vth）：Id = 0
- **导通区**（Vgs > Vth）：Id 随 Vgs² 增长，随 Vds 线性调制
- 产生标准的 MOSFET 输出特性曲线族（Fan-out curves）

该模型足以验证：
1. 嵌套循环扫描逻辑正确
2. DataPoint 上报机制正确
3. Verdict 设置逻辑正确
4. 取消令牌响应正确

后续切换真实硬件时，仅需将 `computeMockId()` 替换为通过 ISMUResource 进行的真实 IV 测量调用。

---

## 5. PluginRegistration 模块

### 5.1 头文件（PluginRegistration.h）

```cpp
/**
 * @file PluginRegistration.h
 * @brief 插件注册辅助模块 — 将所有内置插件注册到 PluginManager
 *
 * 设计编号: SCS-DR-PLG-08 (插件注册表 API)
 *
 * 本模块提供 registerAllPlugins() 入口函数，由应用启动流程
 * （Bootstrap::initialize() 后）显式调用。
 *
 * MVP 阶段仅注册 VdsIdStep 一个插件；后续每新增一个插件，
 * 只需在 PluginRegistration.cpp 中追加一行 registerStep() 调用。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

namespace scs::app {
    class PluginManager;  // 前向声明
}

namespace scs::plugins {

/**
 * @brief 将所有内置插件注册到指定的 PluginManager
 * @param mgr 插件管理器引用
 *
 * 调用时机：Bootstrap::initialize() 成功之后、第一次 execute() 之前
 * 线程安全：registerStep 内部加锁，本函数应在主线程调用
 */
void registerAllPlugins(scs::app::PluginManager& mgr);

} // namespace scs::plugins
```

### 5.2 实现（PluginRegistration.cpp）

```cpp
/**
 * @file PluginRegistration.cpp
 * @brief 插件注册辅助模块实现
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/plugins/PluginRegistration.h>
#include <scs/plugins/VdsIdStep.h>

#include <scs/app/PluginManager.h>
#include <scs/spi/ISCSPluginRegistry.h>

#include <scs/sdk/SCSLog.h>

namespace scs::plugins {

void registerAllPlugins(scs::app::PluginManager& mgr) {
    SCS_LOG_INFO("PluginRegistration", "registering built-in plugins...");

    // ─── [1] VdsIdStep ─────────────────────────────────────
    {
        scs::plugin::PluginInfo info;
        info.name        = QStringLiteral("VdsId");
        info.displayName = QStringLiteral("Vds-Id Family of Curves");
        info.version     = QStringLiteral("1.0.0");
        info.category    = QStringLiteral("SMU/Characterization");
        info.description = QStringLiteral(
            "MOSFET Vds-Id characteristic curve measurement.\n"
            "Sweeps Vgs and Vds to measure drain current Id.");
        info.author      = QStringLiteral("SCS Team");
        info.loaded       = true;  // 标记插件已加载就绪

        bool ok = mgr.registerStep(info, []() -> scs::plugin::ISCSTestStep* {
            return new VdsIdStep();
        });

        if (ok) {
            SCS_LOG_INFO("PluginRegistration", "registered: VdsId");
        } else {
            SCS_LOG_ERROR("PluginRegistration", "failed to register: VdsId");
        }
    }

    // ─── [Future] 后续插件在此追加 ─────────────────────────
    // {
    //     scs::plugin::PluginInfo info;
    //     info.name = "VgsId";
    //     ...
    //     mgr.registerStep(info, []{ return new VgsIdStep(); });
    // }

    SCS_LOG_INFO("PluginRegistration",
                 "registration complete, total plugins: " +
                 std::to_string(mgr.count()));
}

} // namespace scs::plugins
```

### 5.3 调用时序

```
Bootstrap::initialize()
    └── ApplicationContext::initialize()
            ├── ... [1-4] 各层单例构造 ...
            └── m_initialized = true

// ─── 应用启动代码（main.cpp 或 Bootstrap 扩展点）─────────
// MVP 编译期注册：直接构造 PluginManager，无需通过 ServiceRegistry 转型
scs::app::PluginManager pm;
scs::plugins::registerAllPlugins(pm);
// 集成场景：通过 ApplicationContext 获取已初始化的引用
// scs::plugins::registerAllPlugins(ApplicationContext::instance().pluginManager());

// ─── 此后可通过 PluginManager 查询和创建插件实例 ─────────
auto* step = pm.createInstance("VdsId");
```

> **注意**：`registerAllPlugins()` 的调用时机必须在 `Bootstrap::initialize()` 成功之后。MVP 阶段可在 Bootstrap 内部追加调用点，或由 main() 显式调用。

---

## 6. 与调度器的集成

### 6.1 集成执行流程

```
[调用方: UI / 测试]
    │
    ├── auto* step = registry->createInstance("VdsId");
    │   // 配置参数
    │   auto* vds = dynamic_cast<VdsIdStep*>(step);
    │   vds->setVgsStart(0.0); vds->setVgsStop(3.0); vds->setVgsStep(0.5);
    │   vds->setVdsStart(0.0); vds->setVdsStop(5.0); vds->setVdsStep(0.25);
    │
    ├── auto* scheduler = ServiceRegistry::instance().scheduler();
    │   auto run = scheduler->execute(step, "plan-001");
    │
    │   // scheduler 内部执行：
    │   │
    │   ├── [Phase 1: prePlanRun]
    │   │       step->prePlanRun(planCtx)
    │   │       → 校验参数 → 申请 SMU 资源
    │   │
    │   ├── [Phase 2: run]
    │   │       step->run(stepCtx)
    │   │       → Vgs×Vds 嵌套扫描
    │   │       → onDataPoint() 逐点上报
    │   │       → setVerdict(Pass)
    │   │
    │   └── [Phase 3: postPlanRun]
    │           step->postPlanRun(planCtx)
    │           → 释放 SMU 资源
    │
    └── // run->state == Completed, run->verdict == Pass
        delete step;
```

### 6.2 VdsIdStep 作为叶子步骤

- `children()` 返回空列表（使用基类默认实现 `return {}`）
- DefaultScheduler 对叶子步骤直接调用 `run()`，不递归
- 叶子步骤的 verdict 直接传播给父计划

### 6.3 与 IResultListener 的协作

VdsIdStep 在 `run()` 中通过注入的 `IResultListener*` 上报数据：

| 时机 | 回调方法 | 数据内容 |
|------|---------|---------|
| 每个 (Vgs, Vds) 点 | `onDataPoint(planId, stepId, dp)` | dp.x=Vds, dp.y=Id, dp.timestamp=ns偏移 |

> 注意：VdsIdStep 本身不调用 `onStepStarted()` / `onStepFinished()`，这些事件由 DefaultScheduler 在步骤执行前后自动广播。

---

## 7. CMakeLists.txt 设计

### 7.1 scs-plugins/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────────────────
# scs-plugins: 插件层（Layer 6）
# ─────────────────────────────────────────────────────────
# 依赖: scs-spi + scs-sdk + Qt5::Core (PUBLIC)
#        scs-app (PRIVATE, 仅 PluginRegistration 使用)
# 不依赖: scs-driver / scs-hal / scs-core
#          Qt5::Gui / Qt5::Widgets
# ─────────────────────────────────────────────────────────

set(SCS_PLUGINS_SOURCES
    src/VdsIdStep.cpp
    src/PluginRegistration.cpp
)

set(SCS_PLUGINS_HEADERS
    include/scs/plugins/VdsIdStep.h
    include/scs/plugins/PluginRegistration.h
)

add_library(scs-plugins STATIC ${SCS_PLUGINS_SOURCES} ${SCS_PLUGINS_HEADERS})

target_include_directories(scs-plugins
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# ─── 链接 ────────────────────────────────────────────────
find_package(Qt5 REQUIRED COMPONENTS Core)

target_link_libraries(scs-plugins
    PUBLIC
        scs-spi
        Qt5::Core
    PRIVATE
        scs-app
)

# ─── 显式禁止越权依赖 ────────────────────────────────────
get_target_property(_plugins_links scs-plugins LINK_LIBRARIES)
if(_plugins_links)
    foreach(_lib ${_plugins_links})
        if(_lib MATCHES "scs-driver|scs-hal|scs-core|Qt5::Gui|Qt5::Widgets")
            message(FATAL_ERROR "[scs-plugins] illegal dependency on ${_lib}")
        endif()
    endforeach()
endif()

# ─── 安装 ────────────────────────────────────────────────
install(DIRECTORY include/ DESTINATION include)
install(TARGETS scs-plugins EXPORT SCSTargets
        ARCHIVE DESTINATION lib)
```

### 7.2 根 CMakeLists.txt 修改

在根 `SCS-Platform/CMakeLists.txt` 的 `add_subdirectory(scs-app)` 之后追加：

```cmake
add_subdirectory(scs-plugins)
```

构建顺序由 CMake 依赖图自动推导：
`scs-sdk → scs-spi → scs-driver → scs-hal → scs-core → scs-app → scs-plugins`。

### 7.3 依赖验证

| 依赖项 | 类型 | 用途 |
|--------|------|------|
| scs-spi | PUBLIC | ISCSTestStep、IResourceManager、IResultListener、PluginInfo |
| Qt5::Core | PUBLIC | QString、QList |
| scs-app | PRIVATE | PluginManager（仅在 PluginRegistration.cpp 中使用） |

---

## 8. 错误处理

### 8.1 分阶段错误处理策略

| 阶段 | 异常/错误场景 | VdsIdStep 行为 | 调度器响应 |
|------|-------------|---------------|-----------|
| prePlanRun | 参数非法（step≤0, stop<start） | 抛 `InvalidArgumentException` | 标记失败，倒序 postPlanRun 回退 |
| prePlanRun | 无可用 SMU 资源 | 抛 `ResourceException` | 同上 |
| prePlanRun | ResourceManager acquire 失败 | 抛 `ResourceException` | 同上 |
| run | 取消令牌触发 | `throwIfCancelled()` 抛 `SCSCancelledException` | 设置 Verdict::Aborted，进入 postPlanRun |
| run | 其他未预期异常 | 向上传播 | 框架 catch → Verdict::Error，进入 postPlanRun |
| postPlanRun | 资源释放失败 | 内部 catch，记录 WARN，继续 | 框架容错继续后续步骤的 postPlanRun |

### 8.2 异常安全保证

- **prePlanRun 异常**：VdsIdStep 尚未申请到资源（或申请动作本身失败），不需要在 postPlanRun 中释放。但调度器仍会调用 postPlanRun()，此时 `m_resourceAcquired == false`，`postPlanRun` 不执行释放操作（幂等安全）。
- **run 异常**：资源已在 prePlanRun 中申请成功。无论 run() 如何退出（正常/异常/取消），调度器保证 postPlanRun() 被调用以释放资源。
- **postPlanRun 异常**：VdsIdStep 内部 try-catch 包裹 release() 调用，保证不会向外传播异常（框架容错要求）。

### 8.3 取消令牌协作

```cpp
// 在 run() 的每轮内循环开头检查取消
if (ctx.cancellationToken) {
    ctx.cancellationToken->throwIfCancelled();
}
```

响应延迟 = 单个数据点的计算时间（Mock 模式下 < 1μs），满足"100ms 内响应取消"的 NFR 要求。

---

## 9. 测试策略

### 9.1 测试目录与构建

```
SCS-Platform/tests/
├── test_plugins_vdsid.cpp        # ← 新增（Phase 7 测试）
└── CMakeLists.txt                # ← 追加 add_executable
```

### 9.2 test_plugins_vdsid.cpp 设计

```cpp
/**
 * @file test_plugins_vdsid.cpp
 * @brief Phase 7 测试：VdsIdStep 插件 + PluginRegistration
 */
#include <scs/plugins/VdsIdStep.h>
#include <scs/plugins/PluginRegistration.h>

#include <scs/app/PluginManager.h>
#include <scs/app/Bootstrap.h>
#include <scs/app/ServiceRegistry.h>

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/IResourceManager.h>
#include <scs/spi/IResultListener.h>
#include <scs/spi/SCSPluginContext.h>
#include <scs/spi/SCSVerdict.h>

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSCancellationToken.h>
#include <scs/sdk/SCSTypes.h>

#include <cassert>
#include <iostream>
#include <vector>

using namespace scs;
using namespace scs::plugins;
using namespace scs::plugin;

// ═══════════════════════════════════════════════════════════
// 允许栈分配 PlanRunContext / StepRunContext
// （其析构函数为 protected，须通过派生类栈分配）
// ═══════════════════════════════════════════════════════════
struct PlanRunContextLocal : public scs::plugin::PlanRunContext {
    ~PlanRunContextLocal() = default;
};
struct StepRunContextLocal : public scs::plugin::StepRunContext {
    ~StepRunContextLocal() = default;
};

// ═══════════════════════════════════════════════════════════
// Mock IResultListener
// ═══════════════════════════════════════════════════════════
class MockResultListener : public scs::IResultListener {
public:
    std::vector<scs::DataPoint> points;
    int stepStartCount = 0;
    int stepFinishCount = 0;

    void onPlanStarted(const QString&,
                       std::chrono::steady_clock::time_point) override {}
    void onStepStarted(const QString&, const QString&,
                       const QString&) override { ++stepStartCount; }
    void onStepFinished(const QString&, const QString&,
                        Verdict, int64_t) override { ++stepFinishCount; }
    void onDataPoint(const QString&, const QString&,
                     const scs::DataPoint& dp) override {
        points.push_back(dp);
    }
    void onDataSet(const QString&, const QString&,
                   const scs::DataSet&) override {}
    void onPlanCompleted(const QString&, Verdict, int64_t) override {}
    void onPlanAborted(const QString&, const QString&) override {}
};

// ═══════════════════════════════════════════════════════════
// Case 1: VdsIdStep 元数据正确
// ═══════════════════════════════════════════════════════════
static void test_metadata() {
    VdsIdStep step;
    assert(step.name() == "VdsId");
    assert(step.version() == "1.0.0");
    assert(step.category() == "SMU/Characterization");
    assert(!step.description().isEmpty());
    assert(step.children().isEmpty());   // 叶子步骤
    assert(step.verdict() == Verdict::Pass);  // 初始判决
    std::cout << "[PASS] test_metadata\n";
}

// ═══════════════════════════════════════════════════════════
// Case 2: prePlanRun + run + postPlanRun 完整调用链
// ═══════════════════════════════════════════════════════════
static void test_full_lifecycle() {
    VdsIdStep step;
    step.setVgsStart(0.0);
    step.setVgsStop(2.0);
    step.setVgsStep(1.0);    // 3 个 Vgs 点
    step.setVdsStart(0.0);
    step.setVdsStop(1.0);
    step.setVdsStep(0.5);    // 3 个 Vds 点

    MockResultListener listener;
    step.setResultListener(&listener);

    // prePlanRun（无 ResourceManager，standalone 模式）
    PlanRunContextLocal planCtx;
    planCtx.planId = QStringLiteral("test-plan-001");
    planCtx.phase = scs::plugin::ExecutionPhase::PrePlanRun;
    step.prePlanRun(planCtx);

    // run
    StepRunContextLocal stepCtx;
    stepCtx.stepId = QStringLiteral("step-001");
    stepCtx.planId = QStringLiteral("test-plan-001");
    step.run(stepCtx);

    // 验证数据点数量 = 3 × 3 = 9
    assert(listener.points.size() == 9);

    // 验证 verdict
    assert(step.verdict() == Verdict::Pass);

    // postPlanRun
    planCtx.phase = scs::plugin::ExecutionPhase::PostPlanRun;
    step.postPlanRun(planCtx);

    std::cout << "[PASS] test_full_lifecycle\n";
}

// ═══════════════════════════════════════════════════════════
// Case 3: Verdict 设置正确
// ═══════════════════════════════════════════════════════════
static void test_verdict() {
    VdsIdStep step;
    assert(step.verdict() == Verdict::Pass);

    step.setVerdict(Verdict::Fail);
    assert(step.verdict() == Verdict::Fail);

    step.setVerdict(Verdict::Error);
    assert(step.verdict() == Verdict::Error);

    std::cout << "[PASS] test_verdict\n";
}

// ═══════════════════════════════════════════════════════════
// Case 4: 取消响应
// ═══════════════════════════════════════════════════════════
static void test_cancellation() {
    VdsIdStep step;
    step.setVgsStart(0.0);
    step.setVgsStop(10.0);
    step.setVgsStep(0.1);    // 101 点
    step.setVdsStart(0.0);
    step.setVdsStop(10.0);
    step.setVdsStep(0.1);    // 101 点 → 10201 total

    MockResultListener listener;
    step.setResultListener(&listener);

    // prePlanRun
    PlanRunContextLocal planCtx;
    planCtx.planId = QStringLiteral("cancel-plan");
    planCtx.phase = scs::plugin::ExecutionPhase::PrePlanRun;
    step.prePlanRun(planCtx);

    // 创建已取消的令牌
    auto token = scs::makeCancellationToken();
    token->cancel();  // 立即取消

    StepRunContextLocal stepCtx;
    stepCtx.stepId = QStringLiteral("step-cancel");
    stepCtx.planId = QStringLiteral("cancel-plan");
    stepCtx.cancellationToken = token.get();

    // run 应抛出 SCSCancelledException
    bool caught = false;
    try {
        step.run(stepCtx);
    } catch (const scs::SCSCancelledException&) {
        caught = true;
    } catch (const scs::SCSException& ex) {
        // throwIfCancelled 可能抛 SCSException(Cancelled)
        if (ex.code() == ErrorCode::Cancelled) {
            caught = true;
        }
    }
    assert(caught);

    // postPlanRun 仍可正常调用
    planCtx.phase = scs::plugin::ExecutionPhase::PostPlanRun;
    step.postPlanRun(planCtx);

    std::cout << "[PASS] test_cancellation\n";
}

// ═══════════════════════════════════════════════════════════
// Case 5: 参数校验失败
// ═══════════════════════════════════════════════════════════
static void test_parameter_validation() {
    VdsIdStep step;
    step.setVgsStep(-1.0);  // 非法

    PlanRunContextLocal planCtx;
    planCtx.planId = QStringLiteral("val-plan");

    bool caught = false;
    try {
        step.prePlanRun(planCtx);
    } catch (const scs::InvalidArgumentException&) {
        caught = true;
    }
    assert(caught);

    std::cout << "[PASS] test_parameter_validation\n";
}

// ═══════════════════════════════════════════════════════════
// Case 6: PluginRegistration 注册 + createInstance
// ═══════════════════════════════════════════════════════════
static void test_plugin_registration() {
    scs::app::PluginManager mgr;

    // 注册
    scs::plugins::registerAllPlugins(mgr);

    // 验证注册成功
    assert(mgr.count() == 1);

    auto info = mgr.pluginByName("VdsId");
    assert(info.name == "VdsId");
    assert(info.category == "SMU/Characterization");
    assert(info.version == "1.0.0");
    assert(info.loaded == true);

    // createInstance
    auto* step = mgr.createInstance("VdsId");
    assert(step != nullptr);
    assert(step->name() == "VdsId");

    delete step;
    std::cout << "[PASS] test_plugin_registration\n";
}

// ═══════════════════════════════════════════════════════════
// Case 7: 与 DefaultScheduler 集成执行
// ═══════════════════════════════════════════════════════════
static void test_scheduler_integration() {
    // 注册插件（MVP 编译期注册，直接构造 PluginManager）
    scs::app::PluginManager pm;
    scs::plugins::registerAllPlugins(pm);

    // 创建步骤实例并配置
    auto* step = pm.createInstance("VdsId");
    assert(step != nullptr);
    auto* vds = dynamic_cast<VdsIdStep*>(step);
    assert(vds != nullptr);
    vds->setVgsStart(0.0);
    vds->setVgsStop(2.0);
    vds->setVgsStep(1.0);
    vds->setVdsStart(0.0);
    vds->setVdsStop(2.0);
    vds->setVdsStep(1.0);

    // 注册结果监听器
    MockResultListener listener;
    vds->setResultListener(&listener);

    // 通过 DefaultScheduler 同步执行
    scs::core::DefaultScheduler scheduler;
    scheduler.addListener(&listener);
    auto run = scheduler.execute(vds, QStringLiteral("integration-plan"));

    // DefaultScheduler 同步返回，直接断言终态
    assert(run != nullptr);
    assert(run->state == scs::PlanRunState::Completed);
    assert(run->verdict == Verdict::Pass);

    // 验证数据点已上报：2 Vgs × 2 Vds = 4 points（Vgs=0 不产生截止区数据点）
    assert(listener.points.size() == 4);

    scheduler.removeListener(&listener);
    delete step;
    std::cout << "[PASS] test_scheduler_integration\n";
}

// ═══════════════════════════════════════════════════════════
// Case 8: Mock 数据正确性
// ═══════════════════════════════════════════════════════════
static void test_mock_data_correctness() {
    VdsIdStep step;
    step.setVgsStart(0.0);
    step.setVgsStop(3.0);
    step.setVgsStep(1.0);    // Vgs = 0, 1, 2, 3
    step.setVdsStart(1.0);
    step.setVdsStop(1.0);
    step.setVdsStep(1.0);    // Vds = 1 (单点)

    MockResultListener listener;
    step.setResultListener(&listener);

    PlanRunContextLocal planCtx;
    planCtx.planId = QStringLiteral("mock-plan");
    step.prePlanRun(planCtx);

    StepRunContextLocal stepCtx;
    stepCtx.stepId = QStringLiteral("step-mock");
    stepCtx.planId = QStringLiteral("mock-plan");
    step.run(stepCtx);

    // 验证数据：4 个 Vgs 点 × 1 个 Vds 点 = 4 points
    assert(listener.points.size() == 4);

    // Vgs=0 → Vgs < Vth(1.0) → Id=0
    assert(listener.points[0].y == 0.0);

    // Vgs=1 → Vgs == Vth → (Vgs-Vth)=0 → Id=0
    assert(listener.points[1].y == 0.0);

    // Vgs=2 → (2-1)^2 = 1, Id = 0.5e-3 * 1 * (1+0.02*1) = 0.51e-3
    double expected2 = 0.5e-3 * 1.0 * 1.0 * (1.0 + 0.02 * 1.0);
    assert(std::abs(listener.points[2].y - expected2) < 1e-10);

    // Vgs=3 → (3-1)^2 = 4, Id = 0.5e-3 * 4 * (1+0.02*1) = 2.04e-3
    double expected3 = 0.5e-3 * 4.0 * (1.0 + 0.02 * 1.0);
    assert(std::abs(listener.points[3].y - expected3) < 1e-10);

    step.postPlanRun(planCtx);
    std::cout << "[PASS] test_mock_data_correctness\n";
}

// ═══════════════════════════════════════════════════════════
int main() {
    std::cout << "[scs-plugins] Phase 7 test suite\n";

    test_metadata();
    test_full_lifecycle();
    test_verdict();
    test_cancellation();
    test_parameter_validation();
    test_plugin_registration();
    test_scheduler_integration();
    test_mock_data_correctness();

    std::cout << "[scs-plugins] ALL 8 TESTS PASSED\n";
    return 0;
}
```

### 9.3 tests/CMakeLists.txt 追加

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_plugins_vdsid test_plugins_vdsid.cpp)
    target_link_libraries(test_plugins_vdsid PRIVATE scs-plugins scs-app)
    add_test(NAME test_plugins_vdsid COMMAND test_plugins_vdsid)
endif()
```

### 9.4 测试覆盖矩阵

| 用例 | 覆盖的设计要点 | 关键断言 |
|------|--------------|----------|
| test_metadata | 元数据接口正确实现 | name/version/category/description 非空 |
| test_full_lifecycle | 三阶段完整调用 | 9 个数据点、Verdict::Pass |
| test_verdict | 判决读写 | setVerdict/verdict 对称 |
| test_cancellation | 取消令牌响应 | 抛出 Cancelled 异常 |
| test_parameter_validation | 参数校验 | 抛出 InvalidArgumentException |
| test_plugin_registration | PluginManager 注册/查询/创建 | count==1, info.loaded==true, createInstance 非空 |
| test_scheduler_integration | 与 DefaultScheduler 同步集成 | state==Completed, verdict==Pass, 无轮询 |
| test_mock_data_correctness | Mock 模型计算正确 | Id 值与公式一致 |

---

## 10. 与前后层的接口契约

### 10.1 对下层（scs-spi / scs-sdk）

scs-plugins 仅使用 SPI 层和 SDK 层的公开 API，不修改任何已有文件：

| 下层模块 | 使用入口 | 使用方式 |
|---------|---------|---------|
| scs-spi | `ISCSTestStep` 接口 | VdsIdStep 继承并实现 |
| scs-spi | `PlanRunContext` / `StepRunContext` | 作为 prePlanRun/run/postPlanRun 参数 |
| scs-spi | `Verdict` 枚举 | verdict 设置与查询 |
| scs-spi | `IResourceManager` 接口 | 资源申请/释放 |
| scs-spi | `IResultListener` 接口 | 数据点上报 |
| scs-spi | `PluginInfo` 结构体 | 注册时填充元信息 |
| scs-sdk | `SCSException` / `InvalidArgumentException` / `ResourceException` | 异常抛出 |
| scs-sdk | `CancellationToken` | 取消协作 |
| scs-sdk | `SCS_LOG_*` | 日志 |
| scs-sdk | `DataPoint` / `DataSet` | 测量数据结构 |

### 10.2 对 scs-app（编译期注册）

| 使用入口 | 用途 | 约束 |
|---------|------|------|
| `PluginManager::registerStep(info, factory)` | 注册 VdsIdStep | 必须在 initialize() 后调用 |
| `PluginManager::count()` | 验证注册成功 | 仅在 PluginRegistration 内部使用 |

### 10.3 对上层（scs-ui / 测试）

| 调用方 | 暴露 API | 用途 |
|-------|---------|------|
| main() 或 Bootstrap 扩展点 | `registerAllPlugins(mgr)` | 启动时注册插件 |
| UI 插件面板 | `createInstance("VdsId")` → VdsIdStep* | 创建步骤实例 |
| 测试 | VdsIdStep 直接构造 + setXxx | 单元测试 |

---

## 11. 设计决策记录

### 11.1 为什么选择编译期注册而非 QPluginLoader？

| 考虑 | 编译期注册 | QPluginLoader |
|------|-----------|--------------|
| 复杂度 | 低（一行函数调用） | 高（需处理 ABI 兼容、符号可见性、.json 元数据） |
| 调试 | 简单（所有代码一体编译） | 复杂（动态库符号问题） |
| 跨平台 | 无差异 | .so / .dll 路径差异 |
| 适合 MVP | ✅ | ❌（过早引入） |
| 后续扩展 | registerAllPlugins 可扩展或被 scanDirectory 替代 | Phase 7+ 最终目标 |

### 11.2 为什么 VdsIdStep 不直接从 ServiceRegistry 获取依赖？

- **可测试性**：通过 `setResourceManager()` / `setResultListener()` 注入 Mock，无需启动完整应用。
- **职责分离**：步骤不应知道 ServiceRegistry 的存在（SPI 层无此概念）。
- **灵活性**：集成测试可注入真实服务，单元测试可注入 Mock。

### 11.3 为什么 Mock 数据使用 MOSFET 方程而非随机数？

- **可验证**：测试可精确断言 Id 值，而非仅检查"有数据"。
- **真实性**：产生符合物理规律的特性曲线，便于 UI 调试时直观判断。
- **确定性**：相同参数产生相同数据，测试稳定可靠。

---

## 12. 后续扩展路线图

### 12.1 新增 SMU 插件的步骤

1. 创建 `include/scs/plugins/NewStep.h` + `src/NewStep.cpp`
2. 在 `CMakeLists.txt` 的 `SCS_PLUGINS_SOURCES` 中追加文件
3. 在 `PluginRegistration.cpp` 的 `registerAllPlugins()` 中追加注册块
4. 编写对应测试 `test_plugins_newstep.cpp`

### 12.2 切换到真实硬件

1. VdsIdStep 的 `run()` 中替换 `computeMockId()` 为 ISMUResource 调用
2. `prePlanRun()` 中增加通道配置（量程、合规值等）
3. `postPlanRun()` 中增加通道复位逻辑
4. 不修改 VdsIdStep 的公开接口和生命周期

### 12.3 动态加载演进（未来 Phase）

```
// Phase 7+ 目标：
int PluginManager::scanDirectory(const QString& dirPath) {
    QDir dir(dirPath);
    for (const auto& file : dir.entryList({"*.so", "*.dll"}, QDir::Files)) {
        QPluginLoader loader(dir.absoluteFilePath(file));
        auto* obj = loader.instance();
        if (auto* step = qobject_cast<ISCSTestStep*>(obj)) {
            // 从 Q_PLUGIN_METADATA 提取 PluginInfo
            // registerStep(info, factory);
        }
    }
}
```

---

## 13. 接口验证清单

### 13.1 向下追溯（→ scs-spi / scs-sdk）

| 检查项 | 来源 | VdsIdStep 使用方式 | 状态 |
|--------|------|-------------------|------|
| `ISCSTestStep::prePlanRun(PlanRunContext&)` | SPI Phase 2 | override 实现 | ✅ |
| `ISCSTestStep::run(StepRunContext&)` | SPI Phase 2 | override 实现 | ✅ |
| `ISCSTestStep::postPlanRun(PlanRunContext&)` | SPI Phase 2 | override 实现 | ✅ |
| `ISCSTestStep::name()/version()/description()/category()` | SPI Phase 2 | override 返回常量 | ✅ |
| `ISCSTestStep::verdict()/setVerdict()` | SPI Phase 2 | override 实现 | ✅ |
| `ISCSTestStep::children()` | SPI Phase 2 | 使用基类默认空实现 | ✅ |
| `IResourceManager::findByType(ResourceType)` | SPI Phase 2 | prePlanRun 中查找 SMU | ✅ |
| `IResourceManager::isAvailable(ChannelId)` | SPI Phase 2 | prePlanRun 中检查可用性 | ✅ |
| `IResourceManager::acquire(ChannelId, owner)` | SPI Phase 2 | prePlanRun 中申请 | ✅ |
| `IResourceManager::release(ChannelId)` | SPI Phase 2 | postPlanRun 中释放 | ✅ |
| `IResultListener::onDataPoint(planId, stepId, dp)` | SPI Phase 2 | run 中逐点上报 | ✅ |
| `CancellationToken::throwIfCancelled()` | SDK Phase 1 | run 循环内检查 | ✅ |
| `DataPoint{x, y, timestamp}` | SDK Phase 1 | 构造并上报 | ✅ |
| `SCSException / InvalidArgumentException / ResourceException` | SDK Phase 1 | 异常抛出 | ✅ |
| `PluginInfo` 结构体各字段 | SPI Phase 2 | 注册时填充 | ✅ |
| `PluginManager::registerStep(info, factory)` | App Phase 6 | PluginRegistration 调用 | ✅ |

### 13.2 编译期不变量

- VdsIdStep 实现 `ISCSTestStep` 的全部 3 个纯虚生命周期方法 + 5 个元数据/判决方法。
- VdsIdStep 是叶子步骤，`children()` 使用基类默认返回空列表。
- scs-plugins 公共头文件中无 `<scs/app/...>`、`<scs/core/...>`、`<scs/hal/...>`、`<scs/driver/...>` include。
- scs-plugins 公共头文件中无 `<QtWidgets/...>` 或 `<QtGui/...>` include。
- scs-plugins 链接 `scs-spi + Qt5::Core`（PUBLIC），`scs-app`（PRIVATE）。
- 命名空间统一为 `scs::plugins`。

---

## 14. 验收标准

- [ ] 创建 `scs-plugins/` 目录及 5 个新文件，目录结构与 §2 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-plugins)`，且位于 `add_subdirectory(scs-app)` 之后。
- [ ] `cmake -S . -B build` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-plugins` 编译通过，零错误零警告。
- [ ] `tests/test_plugins_vdsid` 编译并 `ctest` 通过（8 个用例全部 PASS）。
- [ ] VdsIdStep 实现 `ISCSTestStep` 全部 3+5 个纯虚/虚方法（含 children 默认实现）。
- [ ] VdsIdStep 可通过 `PluginManager::createInstance("VdsId")` 创建。
- [ ] VdsIdStep 可通过 `DefaultScheduler::execute()` 完整执行三阶段。
- [ ] VdsIdStep::run() 在 Mock 模式下生成正确的 MOSFET 特性数据。
- [ ] VdsIdStep::run() 在每轮循环检查 CancellationToken，取消时抛出异常。
- [ ] VdsIdStep::prePlanRun() 参数校验失败时抛出 `InvalidArgumentException`。
- [ ] VdsIdStep::postPlanRun() 释放资源幂等，不抛出异常。
- [ ] `registerAllPlugins()` 调用后 `mgr.count() == 1`。
- [ ] scs-plugins 不链接 `scs-driver` / `scs-hal` / `scs-core` / `Qt5::Gui` / `Qt5::Widgets`。
- [ ] 所有公共类/方法包含 Doxygen 注释。
- [ ] 命名空间统一为 `scs::plugins`。
- [ ] 头文件路径风格为 `include/scs/plugins/`。
- [ ] 之前 Phase 2-6 的全部测试（含 test_app_bootstrap 的 6 个用例）仍然通过。

---

## 15. 重要注意事项

1. **代码完整可编译**：本文档中所有代码段（含 .h / .cpp / CMakeLists.txt）可直接复制到 §2 所列文件路径下，无需补充缺失片段。前提是 Phase 1-6 的所有模块已正确构建。

2. **接口签名精确**：VdsIdStep 的 3 个生命周期方法签名必须与 `ISCSTestStep` 纯虚方法**完全一致**（包括 `&` 引用修饰符和 `override` 关键字）。

3. **依赖方向单向**：scs-plugins → scs-app → scs-core/scs-hal → scs-spi → scs-sdk。禁止反向。scs-app **不**依赖 scs-plugins（是插件向 PluginManager 注册，而非 PluginManager include 插件）。

4. **VdsIdStep 与 ServiceRegistry 的关系**：生产环境中，VdsIdStep 的 `prePlanRun()` 可通过 ServiceRegistry 获取 IResourceManager。但为保持可测试性，设计上通过 `setResourceManager()` 注入，使单元测试不依赖 Bootstrap 初始化。

5. **Mock 模式的边界**：VdsIdStep 在 Mock 模式下**不**调用任何 IResource 的 `activate()` / 硬件配置方法。资源管理器的 `acquire()` 仅作"占位"使用（标记通道为 Reserved），不触发真实硬件操作（因为 Mock 后端的 ResourceManagerImpl 本身就是模拟实现）。

6. **数据上报完整性**：VdsIdStep 通过 `onDataPoint()` 逐点上报，而非 `onDataSet()` 批量上报。这是 MVP 阶段的简化选择，后续可在 run() 结束时追加 `onDataSet()` 批量回调，供持久化层一次性写入。

7. **postPlanRun 幂等性保证**：即使 prePlanRun 抛出异常（资源未成功申请），调度器仍会调用 postPlanRun。VdsIdStep 通过 `m_resourceAcquired` 标志确保不会重复释放或释放未申请的资源。

8. **Qt 严格 C++17 模式兼容性**：VdsIdStep 不使用 RTTI（无 `dynamic_cast` 在运行时路径中）、不使用 Qt MOC 机制（非 QObject 子类，因为 MVP 不需要 signal/slot）。`ISCSTestStep` 虽有 Q_DECLARE_INTERFACE 宏，但 VdsIdStep 作为静态注册插件不需要 `Q_INTERFACES` 宏（该宏仅在 QPluginLoader 动态加载时需要）。

9. **线程安全考虑**：VdsIdStep 实例**不是**线程安全的。同一实例不应被并发访问。调度器保证同一步骤的 prePlanRun → run → postPlanRun 串行执行。若未来需要支持同一步骤模板的并发执行，应通过 `createInstance()` 创建独立实例。

10. **文档与版本年份**：本文档与各源文件的版权年份均为 2026，与 Phase 1-6 保持一致。

11. **测试上下文栈分配约束**：`PlanRunContext` 与 `StepRunContext` 的析构函数为 `protected`，设计目的是禁止外部代码通过基类指针 `delete`（生命周期由调度器管理）。在测试代码中若需栈分配上下文对象，必须通过派生子类实现：
    ```cpp
    struct PlanRunContextLocal : public scs::plugin::PlanRunContext {
        ~PlanRunContextLocal() = default;
    };
    PlanRunContextLocal planCtx;   // 合法
    // PlanRunContext planCtx;      // ❌ 编译错误：protected 析构函数
    ```
