# Phase 8: scs-core-data 数据持久化层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-008 |
| 阶段 | Phase 8 / Task 30 |
| 覆盖设计编号 | SCS-DR-DAT-13（IResultListener 接口）、SCS-DR-DAT-14（JSON Lines 结果格式 + .meta.json）、SCS-DR-DAT-15（多 Sink 路由） |
| 前置阶段 | Phase 1（scs-sdk）、Phase 2（scs-spi）、Phase 5（scs-core）、Phase 6（scs-app）、Phase 7（scs-plugins） |
| 追溯需求 | SCS-FR-DAT-01（实时数据流落盘）、SCS-FR-DAT-04（测试上下文关联）、SCS-FR-DAT-06（RunSummary 输出）、SCS-FR-DAT-07（JSON Lines 存储格式）、SCS-FR-DAT-08（CSV 导出格式）、SCS-FR-DAT-12（DataPoint 路由唯一性）、SCS-FR-RUN-16（结果文件大小上限）、SCS-NFR-09（数据完整性） |
| 版本 | v1.1 |
| 日期 | 2026-06-12 |

---

## 1. 阶段目标与 MVP 范围

### 1.1 Phase 8 在架构中的位置

scs-core-data 是 SCS 平台的**数据持久化层（Layer 5b）**，与 scs-core 平级。它通过实现 `scs::IResultListener` 接口监听调度器（`DefaultScheduler`）广播的执行事件，并将事件流序列化为 **JSON Lines（.jsonl）** 文件落盘，同时生成一份运行摘要元数据（**.meta.json**），并支持事后从 .jsonl 文件离线导出 **CSV**。

```
┌─────────────────────────────────────────────────────────┐
│ Layer 7: scs-ui（未来阶段）                              │
│   实时表格视图 / 曲线视图 / 历史回放                       │
└─────────────────────────────────────────────────────────┘
                 ↕ 订阅 ResultRouter 或读取 .jsonl
┌─────────────────────────────────────────────────────────┐
│ Layer 6: scs-plugins   VdsIdStep 等业务插件               │
└─────────────────────────────────────────────────────────┘
                 ↕ onDataPoint / onPlan*
┌─────────────────────────────────────────────────────────┐
│ Layer 5a: scs-core     DefaultScheduler                  │
│            └── addListener(IResultListener*)             │
└─────────────────────────────────────────────────────────┘
                 ↕ broadcast 事件
┌─────────────────────────────────────────────────────────┐
│ Layer 5b: scs-core-data ← 本阶段                         │
│   ResultRouter         （多 Sink 扇出 / IResultListener）│
│   JsonLinesResultSink  （.jsonl 落盘）                   │
│   RunSummary           （.meta.json 摘要生成）            │
│   CsvExporter          （.jsonl → .csv 离线导出）        │
└─────────────────────────────────────────────────────────┘
                 ↕
┌─────────────────────────────────────────────────────────┐
│ Layer 0/1: scs-sdk + scs-spi + Qt5::Core                │
│   DataPoint / Verdict / IResultListener / QFile / QJson │
└─────────────────────────────────────────────────────────┘
```

> 数据持久化层与 scs-core 解耦：scs-core-data 仅依赖 `scs-spi` 提供的 `IResultListener` 抽象，**不**依赖 `DefaultScheduler` 的具体实现，理论上可被任意广播 IResultListener 事件的调度器复用。

### 1.2 MVP 范围

| 在 MVP 范围内 | 不在 MVP 范围内 |
|--------------|----------------|
| `ResultRouter` — 多 sink 扇出广播 | HDF5 旁路 sink（高带宽科学数据格式） |
| `JsonLinesResultSink` — JSON Lines 文件落盘 + 50 MB 轮转 | 多线程无锁队列（lock-free SPSC ring buffer） |
| `RunSummary` — `.meta.json` 运行摘要 | 实时 UI 推送 sink（`RealtimeUISink` via Qt signal） |
| `CsvExporter` — 静态工具类，事后从 .jsonl 导出 .csv | 数据库/SQLite 持久化 |
| 与 `DefaultScheduler::addListener()` 的集成方式说明 | 增量重放 / 数据回放器 |
| 8 个以上单元/集成测试用例 | 数据保留策略 / 自动清理 |

### 1.3 设计原则

1. **接口驱动**：所有 sink 均实现 `scs::IResultListener`，可通过 `ResultRouter` 任意组合。
2. **最小依赖**：仅依赖 `scs-spi + scs-sdk + Qt5::Core`；不引入 scs-core / scs-hal / scs-driver / scs-app / Qt5::Gui。
3. **零拷贝优先**：JSON 序列化采用 `QJsonDocument::toJson(Compact)` 直写文件，行尾追加 `\n`；不构造中间字符串缓冲池。
4. **Crash-safe**：每行写入后立即 `flush()`，保证进程异常退出时已写出的事件不丢失。
5. **可移植**：JSON Lines 是事实标准（jsonlines.org），便于 Python/Pandas/JupyterLab 即时分析。

### 1.4 设计编号追溯

| 设计编号 | 描述 | 本阶段实现位置 |
|---------|------|---------------|
| SCS-DR-DAT-13 | IResultListener 接口（结果监听器） | `ResultRouter` / `JsonLinesResultSink` / `RunSummary` 继承实现 |
| SCS-DR-DAT-14 | JSON Lines 结果格式 + .meta.json 摘要 | `JsonLinesResultSink` / `RunSummary` |
| SCS-DR-DAT-15 | 多 Sink 路由（观察者模式扇出） | `ResultRouter::addSink/removeSink` / `CsvExporter`（离线形态） |

---

## 2. 目录结构与文件清单

### 2.1 文件规划（共 9 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                              # ← 修改（新增 add_subdirectory(scs-core-data)）
└── scs-core-data/
    ├── CMakeLists.txt                          # 1. 构建脚本
    ├── include/scs/data/
    │   ├── ResultRouter.h                      # 2. 多 Sink 扇出器
    │   ├── JsonLinesResultSink.h               # 3. JSON Lines 持久化 sink
    │   ├── CsvExporter.h                       # 4. CSV 静态导出工具
    │   └── RunSummary.h                        # 5. 运行摘要生成器
    └── src/
        ├── ResultRouter.cpp                    # 6.
        ├── JsonLinesResultSink.cpp             # 7.
        ├── CsvExporter.cpp                     # 8.
        └── RunSummary.cpp                      # 9.
```

**文件总数**：9 个新源文件 + 1 个根 CMake 修改 = 10 项变更。
**符合约束**：MVP 范围内不超过 10 个新文件。

### 2.2 命名约定

| 维度 | 约定 |
|------|------|
| 命名空间 | `scs::data`（与 `scs::core` / `scs::plugins` 风格一致） |
| 公共头文件目录 | `scs-core-data/include/scs/data/` |
| 头文件 include 形式 | `#include <scs/data/ResultRouter.h>` |
| 类名 | UpperCamelCase；私有成员 `m_` 前缀 |
| 文件名 | 与类名一一对应 |
| 静态库 target | `scs-core-data` |

---

## 3. 类设计详解

### 3.1 ResultRouter — 多 Sink 扇出器

#### 3.1.1 概述

`ResultRouter` 是 scs-core-data 对外暴露的**唯一注册到 `DefaultScheduler` 的监听器**。它本身实现 `IResultListener`，并维护一份内部 sink 列表，将每个回调原样转发给所有已注册的 sink。

设计目标：
- 调度器只感知一个 listener（路由器），降低 `m_listeners` 锁竞争。
- 业务层（scs-app / 测试）通过 `ResultRouter::addSink()` 动态增减 sink，**无需操作调度器**。
- sink 列表的增删与遍历采用 `QMutex` 保护，保证 sink 注册期与执行期的并发安全。

#### 3.1.2 头文件（ResultRouter.h）

```cpp
/**
 * @file ResultRouter.h
 * @brief 多 Sink 扇出路由器（IResultListener 一对多分发）
 *
 * 设计编号: SCS-DR-DAT-13 (IResultListener 接口)
 *           SCS-DR-DAT-15 (多 Sink 路由)
 * 追溯需求: [SCS-FR-DAT-01] 实时数据流落盘
 *           [SCS-FR-DAT-04] 测试上下文关联
 *
 * ResultRouter 实现 scs::IResultListener 接口，并将每个回调
 * 原样转发给已注册的所有内部 sink（也是 IResultListener）。
 *
 * 典型用法：
 *   ResultRouter router;
 *   JsonLinesResultSink jsonl;
 *   RunSummary          summary;
 *   router.addSink(&jsonl);
 *   router.addSink(&summary);
 *   scheduler->addListener(&router);   // 调度器只感知 router
 *
 * 线程模型：
 *   - addSink / removeSink 可在任意线程调用，QMutex 串行化
 *   - on* 回调由调度器内部线程触发，转发期间持有共享锁
 *   - 单个 sink 自身需保证回调线程安全
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/IResultListener.h>

#include <QtCore/QMutex>

#include <vector>

namespace scs::data {

/**
 * @class ResultRouter
 * @brief IResultListener 一对多扇出路由器
 */
class ResultRouter : public scs::IResultListener {
public:
    ResultRouter();
    ~ResultRouter() override;

    // ─── Sink 管理 ───────────────────────────────────────────

    /**
     * @brief 注册一个 sink
     * @param sink 监听器指针（调用方拥有所有权，不接管生命周期）
     *
     * 重复注册同一指针会被忽略（去重）。
     */
    void addSink(scs::IResultListener* sink);

    /**
     * @brief 移除一个 sink
     * @param sink 监听器指针
     *
     * 若指针未注册则静默忽略。移除后立即生效，
     * 后续广播不再发送给该 sink。
     */
    void removeSink(scs::IResultListener* sink);

    /**
     * @brief 当前已注册 sink 数量（仅供测试与诊断）
     */
    int sinkCount() const;

    /**
     * @brief 清空所有 sink（仅供 shutdown 与测试使用）
     */
    void clear();

    // ─── IResultListener 接口实现（向所有 sink 扇出）───────

    void onPlanStarted(const QString& planId,
                       std::chrono::steady_clock::time_point startTime) override;
    void onStepStarted(const QString& planId,
                       const QString& stepId,
                       const QString& stepClass) override;
    void onStepFinished(const QString& planId,
                        const QString& stepId,
                        scs::plugin::Verdict verdict,
                        int64_t elapsedMs) override;
    void onDataPoint(const QString& planId,
                     const QString& stepId,
                     const scs::DataPoint& data) override;
    void onDataSet(const QString& planId,
                   const QString& stepId,
                   const scs::DataSet& data) override;
    void onPlanCompleted(const QString& planId,
                         scs::plugin::Verdict finalVerdict,
                         int64_t totalMs) override;
    void onPlanAborted(const QString& planId, const QString& reason) override;

private:
    /// 创建 sink 列表的快照（在 mutex 保护下复制），
    /// 便于在不持锁的状态下完成扇出，避免回调期间 sink 调用 addSink/removeSink 死锁。
    std::vector<scs::IResultListener*> snapshot() const;

private:
    mutable QMutex                       m_mutex;
    std::vector<scs::IResultListener*>   m_sinks;
};

} // namespace scs::data
```

#### 3.1.3 关键实现要点

- `addSink()` 内部去重：`std::find` 检查后追加。
- 回调内部使用 `snapshot()` 复制指针 vector，**释放锁后再调用 sink**。该模式与 `DefaultScheduler::notifyXxx` 一致，避免 sink 在回调中调用 `addSink/removeSink` 时的递归锁。
- `clear()` 用于 shutdown 流程；不调用 sink 的析构（不拥有所有权）。

---

### 3.2 JsonLinesResultSink — JSON Lines 持久化

#### 3.2.1 概述

`JsonLinesResultSink` 将每一次 `IResultListener` 回调序列化为单行 JSON 对象，追加写入 `.jsonl` 文件。每行独立可解析，进程异常退出时已写入的行不会损坏。

文件按 50 MB 阈值自动轮转：原文件重命名为 `<base>.<index>.jsonl`，新事件继续写入 `<base>.jsonl`。轮转在写入前判断，保证新事件不跨文件。

#### 3.2.2 头文件（JsonLinesResultSink.h）

```cpp
/**
 * @file JsonLinesResultSink.h
 * @brief JSON Lines 文件持久化 sink
 *
 * 设计编号: SCS-DR-DAT-14 (JSON Lines 结果格式)
 *           SCS-DR-DAT-15 (多 Sink 路由)
 * 追溯需求: [SCS-FR-DAT-01] 实时数据流落盘
 *           [SCS-FR-DAT-07] JSON Lines 存储格式
 *           [SCS-FR-DAT-08] CSV 导出格式
 *           [SCS-FR-RUN-16] 结果文件大小上限
 *
 * 文件格式：每个事件一行 JSON 对象，UTF-8 编码，行尾 \n。
 * 文件大小达到 50 MB 时自动轮转，原文件重命名为
 *   <base>.<index>.jsonl
 *
 * 线程模型：QMutex 串行化所有写入操作；每行写入后立即 flush。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/IResultListener.h>

#include <QtCore/QFile>
#include <QtCore/QMutex>
#include <QtCore/QString>

#include <memory>

namespace scs::data {

/**
 * @class JsonLinesResultSink
 * @brief 将 IResultListener 事件序列化为 .jsonl 文件
 */
class JsonLinesResultSink : public scs::IResultListener {
public:
    /// 单文件大小上限（默认 50 MB），超限触发轮转
    static constexpr qint64 DEFAULT_ROTATE_BYTES = 50LL * 1024 * 1024;

    JsonLinesResultSink();
    ~JsonLinesResultSink() override;

    // ─── 文件控制 ────────────────────────────────────────────

    /**
     * @brief 打开（或创建）输出文件
     * @param filePath 目标 .jsonl 路径（建议带 .jsonl 后缀）
     *
     * 若文件已存在则以 Append 模式打开，保留旧数据；
     * 父目录不存在时自动创建（递归）。
     * 失败时不抛异常，但 isOpen() 会返回 false 且日志记录 ERROR。
     */
    void open(const QString& filePath);

    /**
     * @brief 关闭文件并 flush（幂等）
     */
    void close();

    /**
     * @brief 文件是否成功打开
     */
    bool isOpen() const;

    /**
     * @brief 当前活动文件路径（未打开时返回空）
     */
    QString currentFilePath() const;

    /**
     * @brief 设置轮转阈值（字节，默认 50MB；测试可调小）
     */
    void setRotateBytes(qint64 bytes);

    // ─── IResultListener 接口实现 ────────────────────────────

    void onPlanStarted(const QString& planId,
                       std::chrono::steady_clock::time_point startTime) override;
    void onStepStarted(const QString& planId,
                       const QString& stepId,
                       const QString& stepClass) override;
    void onStepFinished(const QString& planId,
                        const QString& stepId,
                        scs::plugin::Verdict verdict,
                        int64_t elapsedMs) override;
    void onDataPoint(const QString& planId,
                     const QString& stepId,
                     const scs::DataPoint& data) override;
    void onDataSet(const QString& planId,
                   const QString& stepId,
                   const scs::DataSet& data) override;
    void onPlanCompleted(const QString& planId,
                         scs::plugin::Verdict finalVerdict,
                         int64_t totalMs) override;
    void onPlanAborted(const QString& planId, const QString& reason) override;

private:
    /// 写入一行 JSON 字节流（不含末尾 \n，由本函数追加）
    void writeLine(const QByteArray& jsonCompact);

    /// 在写入前检查并执行轮转
    void rotateIfNeeded();

    /// 生成当前 ISO 8601 时间戳（含本地时区偏移）
    static QString iso8601Now();

private:
    mutable QMutex            m_mutex;
    std::unique_ptr<QFile>    m_file;
    QString                   m_filePath;
    qint64                    m_rotateBytes = DEFAULT_ROTATE_BYTES;
    int                       m_rotateIndex = 0;
};

} // namespace scs::data
```

#### 3.2.3 序列化字段约定

每行 JSON 对象至少包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `ts` | string | 事件落盘时刻的 ISO 8601 时间戳（含时区，如 `2026-05-29T14:23:51.482+08:00`） |
| `event` | string | 事件类型（见 §4） |
| `planId` | string | 计划标识（除 `PlanStarted` 外均存在） |
| `stepId` | string | 步骤标识（仅 step / data 事件存在） |
| `verdict` | string | `Pass` / `Inconclusive` / `Fail` / `Error` / `Aborted`（仅 `StepFinished` / `PlanCompleted`） |
| `elapsedMs` | number | 步骤或计划耗时（毫秒） |
| `dp` | object | DataPoint 事件专属：`{x, y, ts_ns}` |
| `dpCount` | number | DataSet 事件专属：批量数据点数量 |
| `dpFirst` / `dpLast` | object | DataSet 事件专属：首点与末点（用于快速预览） |
| `reason` | string | `PlanAborted` 事件的中止原因 |
| `stepClass` | string | `StepStarted` 事件的步骤类名 |

> DataSet 事件 **不**展开整个数据数组（避免单行过大）。完整数据点通过 `onDataPoint` 已逐点落盘；`DataSet` 行作为"批次完成"标记使用。

---

### 3.3 CsvExporter — CSV 离线导出

#### 3.3.1 概述

`CsvExporter` 是**静态工具类**，不实现 `IResultListener`。其职责是从已写入的 `.jsonl` 文件中提取 `DataPoint` 事件，输出为 CSV，用于 Excel / Origin / MATLAB 离线分析。

#### 3.3.2 头文件（CsvExporter.h）

```cpp
/**
 * @file CsvExporter.h
 * @brief 从 .jsonl 文件离线导出 CSV
 *
 * 设计编号: SCS-DR-DAT-15 (多 Sink 路由 — 离线 CsvExporter 形态)
 * 追溯需求: [SCS-FR-DAT-12] DataPoint 路由唯一性
 *
 * CsvExporter 是静态工具类，无状态。读取 .jsonl 中的 DataPoint
 * 事件并写出 CSV；非 DataPoint 事件作为元数据写入 CSV 头部注释行。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtCore/QString>

namespace scs::data {

/**
 * @struct CsvOptions
 * @brief CSV 导出选项
 */
struct CsvOptions {
    /// 列分隔符（默认逗号；中文 Excel 建议使用分号）
    char separator = ',';

    /// 是否在文件头写入 UTF-8 BOM（中文 Excel 兼容）
    bool withBom = false;

    /// 行尾符（默认 CRLF，便于 Windows 应用直接打开）
    QString lineEnding = QStringLiteral("\r\n");

    /// 是否在 CSV 头部写入元数据注释行（# 前缀）
    bool withHeaderComment = true;
};

/**
 * @class CsvExporter
 * @brief 静态工具类（不可实例化）
 */
class CsvExporter {
public:
    CsvExporter() = delete;

    /**
     * @brief 从 .jsonl 文件离线导出 CSV
     * @param jsonlPath 输入 .jsonl 文件路径
     * @param csvPath   输出 .csv 文件路径
     * @param opts      导出选项
     * @return true=成功；false=输入打不开 / 输出打不开 / 解析错误
     *
     * 输出列：StepId, X, Y, TimestampNs
     * 当 opts.withHeaderComment == true 时，文件头追加：
     *   # planId=<id>
     *   # startTime=<iso>
     *   # endTime=<iso>
     *   # finalVerdict=<verdict>
     *   # totalMs=<ms>
     */
    static bool exportFromJsonl(const QString& jsonlPath,
                                const QString& csvPath,
                                const CsvOptions& opts = CsvOptions{});
};

} // namespace scs::data
```

#### 3.3.3 实现要点

- 单遍流式读取，逐行 `QFile::readLine()` → `QJsonDocument::fromJson()`。
- 仅当 `event == "DataPoint"` 时输出数据行；`PlanStarted` / `PlanCompleted` 等用于填充头部注释。
- 字段值若包含分隔符或引号，按 RFC 4180 转义（双引号包围 + 双引号转义）。
- `withBom == true` 时第一字节写入 `0xEF 0xBB 0xBF`。

---

### 3.4 RunSummary — 运行摘要生成器

#### 3.4.1 概述

`RunSummary` 实现 `IResultListener`，在计划生命周期内累计统计信息，并在 `onPlanCompleted` / `onPlanAborted` 时写出 `<base>.meta.json` 摘要文件。摘要文件路径默认与 .jsonl 同目录、同 base name。

#### 3.4.2 头文件（RunSummary.h）

```cpp
/**
 * @file RunSummary.h
 * @brief 运行摘要元数据生成器（.meta.json）
 *
 * 设计编号: SCS-DR-DAT-14 (JSON Lines 结果格式 — .meta.json 摘要子项)
 * 追溯需求: [SCS-FR-DAT-06] 运行摘要
 *           [SCS-FR-DAT-08] CSV 导出格式
 *
 * RunSummary 监听 IResultListener 事件，累计统计：
 *   - planId / planRunId / startTime / endTime / totalMs
 *   - verdict（最终聚合判决）
 *   - stepCount（已完成步骤数）
 *   - errorCount（Verdict::Error 步骤数）
 *   - abortReason（若中止）
 *
 * 在 onPlanCompleted 或 onPlanAborted 时写出 .meta.json。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/IResultListener.h>

#include <QtCore/QMutex>
#include <QtCore/QString>

namespace scs::data {

/**
 * @class RunSummary
 * @brief 运行摘要 sink — 写出 .meta.json
 */
class RunSummary : public scs::IResultListener {
public:
    RunSummary();
    ~RunSummary() override;

    /**
     * @brief 设置 .meta.json 输出目录
     * @param dir 目录路径；不存在时自动创建
     *
     * 文件名规则：<dir>/<planRunId>.meta.json
     * 当 planRunId 为空（未由调用方设置）时使用 planId。
     */
    void setOutputDir(const QString& dir);

    /**
     * @brief 显式设置 planRunId（一般由 scs-app 在 execute() 后注入）
     */
    void setPlanRunId(const QString& runId);

    /**
     * @brief 上一次写出的 .meta.json 路径（测试与诊断用）
     */
    QString lastMetaPath() const;

    // ─── IResultListener 接口实现 ────────────────────────────

    void onPlanStarted(const QString& planId,
                       std::chrono::steady_clock::time_point startTime) override;
    void onStepStarted(const QString& planId,
                       const QString& stepId,
                       const QString& stepClass) override;
    void onStepFinished(const QString& planId,
                        const QString& stepId,
                        scs::plugin::Verdict verdict,
                        int64_t elapsedMs) override;
    void onDataPoint(const QString& planId,
                     const QString& stepId,
                     const scs::DataPoint& data) override;
    void onDataSet(const QString& planId,
                   const QString& stepId,
                   const scs::DataSet& data) override;
    void onPlanCompleted(const QString& planId,
                         scs::plugin::Verdict finalVerdict,
                         int64_t totalMs) override;
    void onPlanAborted(const QString& planId, const QString& reason) override;

private:
    /// 写出 .meta.json（在 onPlanCompleted/onPlanAborted 调用）
    void writeMeta();

    /// 重置内部状态（每次 onPlanStarted 调用）
    void reset();

    /// 生成 ISO 8601 时间戳
    static QString iso8601Now();

private:
    mutable QMutex m_mutex;

    QString  m_outputDir;
    QString  m_planRunId;
    QString  m_planId;
    QString  m_startTimeIso;
    QString  m_endTimeIso;
    QString  m_finalVerdict;
    QString  m_abortReason;
    QString  m_lastMetaPath;
    int64_t  m_totalMs    = 0;
    int      m_stepCount  = 0;
    int      m_errorCount = 0;
    bool     m_aborted    = false;
    bool     m_active     = false;   ///< onPlanStarted 已触发但未结束
};

} // namespace scs::data
```

#### 3.4.3 .meta.json 字段示例

```json
{
  "planRunId": "9f2c3a01-4ed0-4d2b-8f3f-1d1f9d2b9e10",
  "planId": "characterization_smu_vdsid",
  "startTime": "2026-05-29T14:23:51.482+08:00",
  "endTime":   "2026-05-29T14:24:09.117+08:00",
  "totalMs": 17635,
  "verdict": "Pass",
  "stepCount": 12,
  "errorCount": 0,
  "aborted": false,
  "abortReason": ""
}
```

---

## 4. JSON Lines 格式规范

### 4.1 编码与行格式

- **编码**：UTF-8，无 BOM（CSV 才用 BOM）
- **行尾**：`\n`（LF），跨平台一致
- **每行**：单个 JSON 对象，**不可跨行**；不允许空行
- **键序**：约定按下表顺序，便于人眼快速对齐（实际 `QJsonDocument::Compact` 不强制保证顺序，但代码中使用 `QJsonObject` 插入顺序作为最佳努力）

### 4.2 事件类型枚举

| `event` 值 | 触发回调 | 必填字段 | 可选字段 |
|-----------|---------|---------|---------|
| `PlanStarted` | onPlanStarted | ts, event, planId | — |
| `StepStarted` | onStepStarted | ts, event, planId, stepId, stepClass | — |
| `DataPoint` | onDataPoint | ts, event, planId, stepId, dp{x,y,ts_ns} | — |
| `DataSet` | onDataSet | ts, event, planId, stepId, dpCount | dpFirst, dpLast |
| `StepFinished` | onStepFinished | ts, event, planId, stepId, verdict, elapsedMs | — |
| `PlanCompleted` | onPlanCompleted | ts, event, planId, verdict, elapsedMs | — |
| `PlanAborted` | onPlanAborted | ts, event, planId, reason | — |

### 4.3 时间戳格式

ISO 8601 带毫秒和时区偏移：

```
2026-05-29T14:23:51.482+08:00
```

实现：

```cpp
QString JsonLinesResultSink::iso8601Now() {
    return QDateTime::currentDateTime().toString(Qt::ISODateWithMs);
}
```

### 4.4 示例片段

```json
{"ts":"2026-05-29T14:23:51.482+08:00","event":"PlanStarted","planId":"smu_vdsid"}
{"ts":"2026-05-29T14:23:51.490+08:00","event":"StepStarted","planId":"smu_vdsid","stepId":"vdsid-1","stepClass":"VdsId"}
{"ts":"2026-05-29T14:23:51.502+08:00","event":"DataPoint","planId":"smu_vdsid","stepId":"vdsid-1","dp":{"x":0.0,"y":0.0,"ts_ns":12000000}}
{"ts":"2026-05-29T14:23:51.504+08:00","event":"DataPoint","planId":"smu_vdsid","stepId":"vdsid-1","dp":{"x":0.5,"y":0.000255,"ts_ns":14000000}}
{"ts":"2026-05-29T14:24:09.110+08:00","event":"StepFinished","planId":"smu_vdsid","stepId":"vdsid-1","verdict":"Pass","elapsedMs":17620}
{"ts":"2026-05-29T14:24:09.117+08:00","event":"PlanCompleted","planId":"smu_vdsid","verdict":"Pass","elapsedMs":17635}
```

### 4.5 文件轮转

```
当 currentFile.size() + nextLine.size() > rotateBytes 时：
    1. close()  （已写入的内容已 flush）
    2. 重命名 <base>.jsonl → <base>.<++rotateIndex>.jsonl
    3. 重新 open(<base>.jsonl, Append)
    4. 继续写入新行
```

> 轮转在写入前判断，**保证单行不跨文件**。50 MB 阈值在生产环境可通过 `setRotateBytes()` 调整；测试中常设为 4096 字节以快速触发。

---

## 5. CSV 导出格式规范

### 5.1 头部元数据（注释行）

当 `opts.withHeaderComment == true` 时，CSV 文件首部按以下格式写入元数据（每行以 `#` 开头）：

```
# planId=smu_vdsid
# startTime=2026-05-29T14:23:51.482+08:00
# endTime=2026-05-29T14:24:09.117+08:00
# finalVerdict=Pass
# totalMs=17635
```

> Excel 等工具会将 `#` 行视为普通文本行（数据列错位）。中文 Excel 用户可关闭注释（`withHeaderComment = false`），仅输出标准数据表。

### 5.2 数据行

列定义（固定 4 列，可在后续版本扩展为可选 Verdict / ElapsedMs 列）：

```
StepId,X,Y,TimestampNs
```

示例输出（`opts.separator = ','`, `withBom = false`, `lineEnding = "\r\n"`）：

```csv
# planId=smu_vdsid
# startTime=2026-05-29T14:23:51.482+08:00
# endTime=2026-05-29T14:24:09.117+08:00
# finalVerdict=Pass
# totalMs=17635
StepId,X,Y,TimestampNs
vdsid-1,0,0,12000000
vdsid-1,0.5,0.000255,14000000
vdsid-1,1,0.001020,16000000
```

### 5.3 分隔符与编码

| 选项 | 默认 | 说明 |
|------|------|------|
| `separator` | `,` | 中文 Excel 建议改为 `;` 避免与小数点冲突（区域设置） |
| `withBom` | `false` | 中文 Excel 直接打开建议改为 `true` |
| `lineEnding` | `"\r\n"` | Windows 友好；Linux 工具均兼容 |
| `withHeaderComment` | `true` | 用于人眼回溯；机器消费时建议关闭 |

### 5.4 RFC 4180 转义

若字段值包含分隔符、引号、换行符，按 RFC 4180：

```
原值: a,b"c
输出: "a,b""c"
```

`StepId` 在 SCS 平台中均为合法标识符（不含特殊字符），但实现仍统一走转义函数以保证正确性。

---

## 6. 集成方式

### 6.1 与 DefaultScheduler 的集成

scs-core-data 自身**不**依赖 scs-core，因此**不会**在静态库内部直接调用 `DefaultScheduler::addListener`。集成代码由以下两类调用方驱动：

#### 6.1.1 应用层集成（scs-app）

```cpp
// 伪代码：在 ApplicationContext::initialize() 末尾或 main() 启动后
auto* router  = new scs::data::ResultRouter();
auto* jsonl   = new scs::data::JsonLinesResultSink();
auto* summary = new scs::data::RunSummary();

jsonl->open("F:/scs-runs/run_001.jsonl");
summary->setOutputDir("F:/scs-runs/");
summary->setPlanRunId("9f2c3a01-...");

router->addSink(jsonl);
router->addSink(summary);

// DefaultScheduler::addListener() 是具体类方法（不在 ISCSScheduler 接口中），
// 通过 ServiceRegistry 获取 DefaultScheduler* 直接调用；禁止 dynamic_cast。
auto* sched = ServiceRegistry::instance().defaultScheduler();
sched->addListener(router);
```

> **禁用 dynamic_cast**：与 Phase 7 R6 整改方向一致。`addListener` 是 `DefaultScheduler` 具体类方法，通过 `ServiceRegistry::defaultScheduler()` 直接获取，无需向下转型，避免编译期 RTTI 依赖。`addListener` 的指针所有权由调用方保留；scs-core-data 不接管生命周期。

#### 6.1.2 测试集成

测试代码在测试夹具中直接构造 `ResultRouter` 并 `addListener` 到测试用 `DefaultScheduler` 实例（详见 §9）。

### 6.2 与 IResultListener 来源解耦

scs-core-data 仅消费 `scs-spi/include/scs/spi/IResultListener.h` 接口。任意调度器实现（包括未来的并发调度器、远程调度代理）只要广播该接口，scs-core-data 即可无缝接入，无需改动。

### 6.3 多 Sink 组合策略

| 场景 | sink 组合 |
|------|-----------|
| 生产运行（持久化 + 摘要） | `JsonLinesResultSink` + `RunSummary` |
| 单步调试 | 仅 `JsonLinesResultSink`（小阈值轮转） |
| 离线回放 | 不订阅；事后用 `CsvExporter` 转换 |
| 未来 UI 接入 | 追加 `RealtimeUISink`（Phase 9 规划） |

---

## 7. CMakeLists.txt 设计

### 7.1 scs-core-data/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────────────────
# scs-core-data: 数据持久化层（Layer 5b）
# ─────────────────────────────────────────────────────────
# 依赖: scs-spi + scs-sdk (PUBLIC, 通过 scs-spi 传递)
#        Qt5::Core (PUBLIC, QFile / QJsonDocument / QDateTime)
# 不依赖: scs-driver / scs-hal / scs-core / scs-app / scs-plugins
#          Qt5::Gui / Qt5::Widgets / Qt5::Network
# ─────────────────────────────────────────────────────────

set(SCS_CORE_DATA_SOURCES
    src/ResultRouter.cpp
    src/JsonLinesResultSink.cpp
    src/CsvExporter.cpp
    src/RunSummary.cpp
)

set(SCS_CORE_DATA_HEADERS
    include/scs/data/ResultRouter.h
    include/scs/data/JsonLinesResultSink.h
    include/scs/data/CsvExporter.h
    include/scs/data/RunSummary.h
)

add_library(scs-core-data STATIC
    ${SCS_CORE_DATA_SOURCES}
    ${SCS_CORE_DATA_HEADERS}
)

target_include_directories(scs-core-data
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# ─── Qt5 链接 ────────────────────────────────────────────
find_package(Qt5 REQUIRED COMPONENTS Core)

target_link_libraries(scs-core-data
    PUBLIC
        scs-spi
        Qt5::Core
)

# ─── 显式禁止越权依赖 ────────────────────────────────────
get_target_property(_data_links scs-core-data LINK_LIBRARIES)
if(_data_links)
    foreach(_lib ${_data_links})
        if(_lib MATCHES "scs-driver|scs-hal|scs-core$|scs-app|scs-plugins|Qt5::Gui|Qt5::Widgets|Qt5::Network")
            message(FATAL_ERROR "[scs-core-data] illegal dependency on ${_lib}")
        endif()
    endforeach()
endif()

# ─── 编译选项（与其他模块一致）───────────────────────────
target_compile_features(scs-core-data PUBLIC cxx_std_17)

if(MSVC)
    target_compile_options(scs-core-data PRIVATE /W4 /WX)
else()
    target_compile_options(scs-core-data PRIVATE -Wall -Wextra -Werror)
endif()

# ─── 安装 ────────────────────────────────────────────────
install(DIRECTORY include/ DESTINATION include)
install(TARGETS scs-core-data EXPORT SCSTargets
        ARCHIVE DESTINATION lib)
```

### 7.2 根 CMakeLists.txt 修改

在根 `SCS-Platform/CMakeLists.txt` 的 `add_subdirectory(scs-core)` 之后追加：

```cmake
add_subdirectory(scs-core-data)
```

构建顺序由 CMake 依赖图自动推导：

```
scs-sdk → scs-spi → scs-core-data
                  ↘ scs-driver → scs-hal → scs-core → scs-app → scs-plugins
```

scs-core-data 与 scs-driver / scs-hal / scs-core 处于**并行构建分支**，可在多核机器上加速编译。

### 7.3 依赖矩阵

| 依赖 | 类型 | 用途 |
|------|------|------|
| `scs-spi` | PUBLIC | `IResultListener` / `DataPoint` / `Verdict` |
| `Qt5::Core` | PUBLIC | `QFile` / `QJsonDocument` / `QDateTime` / `QMutex` |
| `scs-sdk` | 间接 PUBLIC | 通过 scs-spi 传递（`SCSTypes.h`） |

> 严格规约：scs-core-data 公共头文件 `include/scs/data/*.h` 中**不得**出现 `<scs/core/...>` / `<scs/app/...>` / `<scs/hal/...>` / `<scs/driver/...>` / `<scs/plugins/...>` / `<QtGui/...>` / `<QtWidgets/...>` 任何 include。

---

## 8. 错误处理策略

### 8.1 文件打开失败

| 场景 | 行为 |
|------|------|
| 父目录不存在 | `JsonLinesResultSink::open` 调用 `QDir::mkpath` 递归创建 |
| 路径无写权限 | `QFile::open` 返回 false，记录 `SCS_LOG_ERROR`，`isOpen()` 返回 false，所有后续 on* 回调静默丢弃（避免运行时异常中断调度器） |
| 磁盘已满 | `writeLine` 中 `QFile::write` 返回 -1，记录 `SCS_LOG_ERROR`，**不抛异常**（保护调度器线程） |

### 8.2 写入失败

- 单次 `write()` 返回小于预期字节数：记录 WARN 并尝试一次重写；二次失败记录 ERROR 并跳过该行。
- `flush()` 失败：记录 WARN，不中断后续写入。

### 8.3 JSON 序列化失败

- `QJsonDocument::toJson()` 在合法对象输入下不会失败；防御性检查 `isEmpty()` 后跳过该行。
- 字符串字段含非 UTF-8 字符：`QString` 内部统一为 UTF-16，`toJson` 自动转 UTF-8，无需额外处理。

### 8.4 ResultRouter 中 sink 抛异常

- 每个 sink 调用包裹在 `try/catch(...)` 中：捕获异常后记录 WARN，继续广播后续 sink。
- 调度器线程不会因单个 sink 故障而中断。

### 8.5 RunSummary 在 onPlanStarted 之前收到事件

- `onStepStarted` 等事件在 `m_active == false` 时记录 WARN 并丢弃。
- 这种情况通常意味着调度器实现不规范；MVP 仅做防御性处理。

### 8.6 .meta.json 写入失败

- `RunSummary::writeMeta` 失败时记录 ERROR，但不影响后续运行。
- `lastMetaPath()` 在失败时仍返回目标路径（便于诊断）。

---

## 9. 测试策略

### 9.1 测试目录与构建

```
SCS-Platform/tests/
├── test_core_data.cpp           # ← 新增（Phase 8 测试）
└── CMakeLists.txt               # ← 追加 add_executable
```

### 9.2 测试夹具与 Mock

```cpp
/**
 * @file test_core_data.cpp
 * @brief Phase 8 测试：scs-core-data 数据持久化层
 */
#include <scs/data/ResultRouter.h>
#include <scs/data/JsonLinesResultSink.h>
#include <scs/data/CsvExporter.h>
#include <scs/data/RunSummary.h>

#include <scs/spi/IResultListener.h>
#include <scs/spi/SCSVerdict.h>
#include <scs/sdk/SCSTypes.h>

#include <QtCore/QCoreApplication>
#include <QtCore/QDir>
#include <QtCore/QFile>
#include <QtCore/QJsonDocument>
#include <QtCore/QJsonObject>
#include <QtCore/QTemporaryDir>

#include <cassert>
#include <chrono>
#include <iostream>

using namespace scs;
using namespace scs::data;
using namespace scs::plugin;

// MockSink: 计数 IResultListener，用于 ResultRouter 测试
class MockSink : public scs::IResultListener {
public:
    int planStarted = 0, stepStarted = 0, stepFinished = 0;
    int dataPoint = 0, dataSet = 0, planCompleted = 0, planAborted = 0;

    void onPlanStarted(const QString&,
                       std::chrono::steady_clock::time_point) override { ++planStarted; }
    void onStepStarted(const QString&, const QString&,
                       const QString&) override { ++stepStarted; }
    void onStepFinished(const QString&, const QString&,
                        Verdict, int64_t) override { ++stepFinished; }
    void onDataPoint(const QString&, const QString&,
                     const DataPoint&) override { ++dataPoint; }
    void onDataSet(const QString&, const QString&,
                   const DataSet&) override { ++dataSet; }
    void onPlanCompleted(const QString&, Verdict, int64_t) override { ++planCompleted; }
    void onPlanAborted(const QString&, const QString&) override { ++planAborted; }
};

// Case 1: ResultRouter 扇出 — 单 sink
static void test_router_single_sink() {
    ResultRouter router;
    MockSink sink;
    router.addSink(&sink);
    assert(router.sinkCount() == 1);

    DataPoint dp{1.0, 2.0, 1000};
    router.onDataPoint("p", "s", dp);
    router.onPlanCompleted("p", Verdict::Pass, 100);

    assert(sink.dataPoint == 1);
    assert(sink.planCompleted == 1);
    std::cout << "[PASS] test_router_single_sink\n";
}

// Case 2: ResultRouter 扇出 — 多 sink + addSink 去重
static void test_router_multi_sink_dedup() {
    ResultRouter router;
    MockSink a, b;
    router.addSink(&a);
    router.addSink(&b);
    router.addSink(&a);   // 重复注册应被忽略
    assert(router.sinkCount() == 2);

    router.onPlanStarted("p", std::chrono::steady_clock::now());
    router.onStepStarted("p", "s", "Vds");

    assert(a.planStarted == 1 && a.stepStarted == 1);
    assert(b.planStarted == 1 && b.stepStarted == 1);

    router.removeSink(&a);
    assert(router.sinkCount() == 1);
    router.onStepFinished("p", "s", Verdict::Pass, 50);
    assert(a.stepFinished == 0);   // 已移除
    assert(b.stepFinished == 1);

    std::cout << "[PASS] test_router_multi_sink_dedup\n";
}

// Case 3: JsonLinesResultSink 基础写入与每行可解析
static void test_jsonl_basic_write() {
    QTemporaryDir tmp;
    assert(tmp.isValid());
    const QString path = tmp.path() + "/run.jsonl";

    JsonLinesResultSink sink;
    sink.open(path);
    assert(sink.isOpen());

    sink.onPlanStarted("p1", std::chrono::steady_clock::now());
    sink.onStepStarted("p1", "s1", "VdsId");
    DataPoint dp{0.5, 0.001, 12000};
    sink.onDataPoint("p1", "s1", dp);
    sink.onStepFinished("p1", "s1", Verdict::Pass, 17);
    sink.onPlanCompleted("p1", Verdict::Pass, 30);
    sink.close();

    QFile f(path);
    assert(f.open(QIODevice::ReadOnly));
    int line = 0;
    while (!f.atEnd()) {
        QByteArray ln = f.readLine();
        if (ln.endsWith('\n')) ln.chop(1);
        if (ln.isEmpty()) continue;
        QJsonParseError err;
        QJsonDocument d = QJsonDocument::fromJson(ln, &err);
        assert(err.error == QJsonParseError::NoError);
        assert(d.isObject());
        assert(d.object().contains("event"));
        ++line;
    }
    assert(line == 5);
    std::cout << "[PASS] test_jsonl_basic_write\n";
}

// Case 4: JSON Lines 字段完整性（DataPoint / Verdict / reason）
static void test_jsonl_field_completeness() {
    QTemporaryDir tmp;
    JsonLinesResultSink sink;
    const QString path = tmp.path() + "/fields.jsonl";
    sink.open(path);
    sink.onDataPoint("plan", "step", DataPoint{1.5, 2.5, 99999});
    sink.onStepFinished("plan", "step", Verdict::Fail, 88);
    sink.onPlanAborted("plan", "user-cancel");
    sink.close();

    QFile f(path);
    assert(f.open(QIODevice::ReadOnly));
    auto lines = QString::fromUtf8(f.readAll()).split('\n', Qt::SkipEmptyParts);
    assert(lines.size() == 3);

    auto obj0 = QJsonDocument::fromJson(lines[0].toUtf8()).object();
    auto dpObj = obj0["dp"].toObject();
    assert(obj0["event"] == "DataPoint");
    assert(qFuzzyCompare(dpObj["x"].toDouble(), 1.5));
    assert(qFuzzyCompare(dpObj["y"].toDouble(), 2.5));
    assert(dpObj["ts_ns"].toDouble() == 99999.0);

    auto obj1 = QJsonDocument::fromJson(lines[1].toUtf8()).object();
    assert(obj1["verdict"] == "Fail" && obj1["elapsedMs"].toInt() == 88);

    auto obj2 = QJsonDocument::fromJson(lines[2].toUtf8()).object();
    assert(obj2["event"] == "PlanAborted" && obj2["reason"] == "user-cancel");
    std::cout << "[PASS] test_jsonl_field_completeness\n";
}

// Case 5: JsonLinesResultSink 文件轮转
static void test_jsonl_rotation() {
    QTemporaryDir tmp;
    JsonLinesResultSink sink;
    sink.setRotateBytes(256);   // 极小阈值快速触发
    const QString path = tmp.path() + "/rotate.jsonl";
    sink.open(path);

    for (int i = 0; i < 200; ++i) {
        sink.onDataPoint("plan", "step",
                         DataPoint{double(i), double(i) * 0.5, uint64_t(i * 1000)});
    }
    sink.close();

    QDir d(tmp.path());
    QStringList list = d.entryList({"rotate*.jsonl"}, QDir::Files);
    assert(list.size() >= 2);   // 主文件 + 至少 1 个轮转文件
    std::cout << "[PASS] test_jsonl_rotation (rotated files=" << list.size() << ")\n";
}

// Case 6: RunSummary 正常完成与中止两种路径
static void test_runsummary_meta() {
    QTemporaryDir tmp;

    {   // 正常完成
        RunSummary summary;
        summary.setOutputDir(tmp.path());
        summary.setPlanRunId("run-xyz");
        summary.onPlanStarted("plan-1", std::chrono::steady_clock::now());
        summary.onStepStarted("plan-1", "s1", "VdsId");
        summary.onStepFinished("plan-1", "s1", Verdict::Pass, 10);
        summary.onStepStarted("plan-1", "s2", "VgsId");
        summary.onStepFinished("plan-1", "s2", Verdict::Error, 12);
        summary.onPlanCompleted("plan-1", Verdict::Error, 25);

        QFile f(summary.lastMetaPath());
        assert(f.open(QIODevice::ReadOnly));
        auto obj = QJsonDocument::fromJson(f.readAll()).object();
        assert(obj["planRunId"] == "run-xyz" && obj["planId"] == "plan-1");
        assert(obj["verdict"] == "Error");
        assert(obj["stepCount"].toInt() == 2 && obj["errorCount"].toInt() == 1);
        assert(obj["totalMs"].toInt() == 25 && obj["aborted"].toBool() == false);
    }

    {   // 中止路径
        RunSummary summary;
        summary.setOutputDir(tmp.path());
        summary.setPlanRunId("run-abort");
        summary.onPlanStarted("plan-a", std::chrono::steady_clock::now());
        summary.onStepStarted("plan-a", "s1", "VdsId");
        summary.onPlanAborted("plan-a", "user-cancel");

        QFile f(summary.lastMetaPath());
        assert(f.open(QIODevice::ReadOnly));
        auto obj = QJsonDocument::fromJson(f.readAll()).object();
        assert(obj["aborted"].toBool() == true);
        assert(obj["abortReason"] == "user-cancel");
    }
    std::cout << "[PASS] test_runsummary_meta\n";
}

// Case 7: CsvExporter 离线导出
static void test_csv_export() {
    QTemporaryDir tmp;
    const QString jsonl = tmp.path() + "/src.jsonl";
    const QString csv   = tmp.path() + "/out.csv";
    {
        JsonLinesResultSink sink;
        sink.open(jsonl);
        sink.onPlanStarted("p", std::chrono::steady_clock::now());
        sink.onStepStarted("p", "s1", "VdsId");
        sink.onDataPoint("p", "s1", DataPoint{0.0, 0.0, 1000});
        sink.onDataPoint("p", "s1", DataPoint{0.5, 0.001, 2000});
        sink.onDataPoint("p", "s1", DataPoint{1.0, 0.002, 3000});
        sink.onPlanCompleted("p", Verdict::Pass, 50);
        sink.close();
    }
    CsvOptions opts; opts.lineEnding = QStringLiteral("\n");
    assert(CsvExporter::exportFromJsonl(jsonl, csv, opts));
    QFile f(csv);
    assert(f.open(QIODevice::ReadOnly));
    QString text = QString::fromUtf8(f.readAll());
    assert(text.contains("# planId=p"));
    assert(text.contains("StepId,X,Y,TimestampNs"));
    assert(text.contains("s1,0,0,1000"));
    assert(text.contains("s1,1,0.002,3000"));
    std::cout << "[PASS] test_csv_export\n";
}

// Case 8: 集成 — Router + Jsonl + Summary 联动
static void test_integration_router_jsonl_summary() {
    QTemporaryDir tmp;
    ResultRouter router;
    JsonLinesResultSink jsonl;
    RunSummary summary;
    const QString jsonlPath = tmp.path() + "/integration.jsonl";
    jsonl.open(jsonlPath);
    summary.setOutputDir(tmp.path());
    summary.setPlanRunId("integ-001");
    router.addSink(&jsonl);
    router.addSink(&summary);

    router.onPlanStarted("plan-i", std::chrono::steady_clock::now());
    for (int i = 0; i < 10; ++i) {
        const QString sid = QString("s%1").arg(i);
        router.onStepStarted("plan-i", sid, "VdsId");
        router.onDataPoint("plan-i", sid,
                           DataPoint{double(i), double(i)*2.0, uint64_t(i*1000)});
        router.onStepFinished("plan-i", sid, Verdict::Pass, 5);
    }
    router.onPlanCompleted("plan-i", Verdict::Pass, 60);
    jsonl.close();

    // .jsonl 行数 = 1 + 10*3 + 1 = 32
    QFile f1(jsonlPath);
    assert(f1.open(QIODevice::ReadOnly));
    int lines = 0;
    while (!f1.atEnd()) {
        if (!f1.readLine().trimmed().isEmpty()) ++lines;
    }
    assert(lines == 32);
    assert(QFile::exists(summary.lastMetaPath()));
    std::cout << "[PASS] test_integration_router_jsonl_summary\n";
}

int main(int argc, char** argv) {
    QCoreApplication app(argc, argv);
    std::cout << "[scs-core-data] Phase 8 test suite\n";

    test_router_single_sink();
    test_router_multi_sink_dedup();
    test_jsonl_basic_write();
    test_jsonl_field_completeness();
    test_jsonl_rotation();
    test_runsummary_meta();
    test_csv_export();
    test_integration_router_jsonl_summary();

    std::cout << "[scs-core-data] ALL 8 TESTS PASSED\n";
    return 0;
}
```

### 9.3 tests/CMakeLists.txt 追加

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_core_data test_core_data.cpp)
    target_link_libraries(test_core_data PRIVATE scs-core-data Qt5::Core)
    add_test(NAME test_core_data COMMAND test_core_data)
endif()
```

### 9.4 测试覆盖矩阵

| 用例 | 覆盖的设计要点 | 关键断言 |
|------|--------------|---------|
| test_router_single_sink | 基础扇出 | dataPoint==1, planCompleted==1 |
| test_router_multi_sink_dedup | 多 sink + 去重 + 移除 | sinkCount==2，移除后停止接收 |
| test_jsonl_basic_write | JSON Lines 写入与可解析 | 5 行有效 JSON |
| test_jsonl_field_completeness | DataPoint/Verdict/reason 字段 | 字段值精确匹配 |
| test_jsonl_rotation | 50MB（256B 测试值）轮转 | 至少出现 2 个文件 |
| test_runsummary_meta | .meta.json 字段完整与中止路径 | stepCount/errorCount/totalMs 一致; aborted=true 与 abortReason |
| test_csv_export | .jsonl → .csv 离线导出 | header + 3 行数据 |
| test_integration_router_jsonl_summary | Router + jsonl + summary 联动 | 32 行 + .meta.json 同时存在 |
| test_jsonl_dataset_fields | onDataSet dpCount/dpFirst/dpLast + 空集合 | dpCount==3/0, dpFirst/dpLast 存在性 |

---

## 10. 接口契约与验证清单

### 10.1 向下追溯（→ scs-spi / scs-sdk）

| 检查项 | 来源 | scs-core-data 使用方式 | 状态 |
|-------|------|-------------------------|------|
| `IResultListener` 接口 | spi Phase 2 | `ResultRouter` / `JsonLinesResultSink` / `RunSummary` 继承 | ✅ |
| `IResultListener::onPlanStarted` 等 7 个回调 | spi Phase 2 | 全部 override 实现 | ✅ |
| `DataPoint{x, y, timestamp}` | sdk Phase 1 | 序列化到 `dp{x,y,ts_ns}` | ✅ |
| `DataSet = vector<DataPoint>` | sdk Phase 1 | 提取 size + 首末点 | ✅ |
| `plugin::Verdict` 枚举 | spi Phase 2 | `verdictToString` 序列化 | ✅ |
| `plugin::verdictToString` | spi Phase 2 | 调用 | ✅ |

### 10.2 向上调用方（← scs-core / scs-app）

| 调用方 | 暴露 API | 用途 |
|-------|---------|------|
| scs-app（生产集成） | `ResultRouter::addSink` + 注册到 `DefaultScheduler::addListener` | 启动时挂接 sink |
| 测试代码 | 直接构造 `ResultRouter` / `JsonLinesResultSink` 等 | 单元/集成测试 |
| 离线工具 | `CsvExporter::exportFromJsonl(...)` | 事后转换为 CSV |

---

## 11. 设计决策记录

| 决策 | 选择 | 理由 |
|------|------|------|
| sink 所有权 | **不接管**，由调用方持有 | 与 `DefaultScheduler::addListener` 风格一致；测试可使用栈对象，便于多 router 组合 |
| DataSet 序列化 | 仅记录 count + first/last | 一次 sweep 数千点的完整数组会触发频繁轮转；逐点已通过 DataPoint 落盘 |
| CsvExporter 形态 | 静态工具类（不实现 IResultListener） | 无状态；避免误用为实时 sink（CSV 不适合高频追加） |
| JSON 序列化 | `QJsonDocument` 而非手写字符串 | 自动转义控制字符；与 Qt 生态对齐；未来可切换 CBOR/二进制 |
| 轮转阈值 | 50 MB | Pandas/Excel/文本编辑器友好上限；约 26 万点；可通过 `setRotateBytes()` 调整 |
| 摘要文件形态 | 独立 `.meta.json` | 工具/UI 快速读取无需扫描 .jsonl；与 MLflow 等 ETL 模式一致 |
| 线程模型 | MVP 同步广播（QMutex + snapshot），Phase 9+ 异步演进 | crash-safe + flush 策略要求同步语义；异步队列在 MVP 阶段属于过度工程；接口不变，未来可平滑演进 |

---

## 12. 后续扩展路线图

| Phase | 扩展点 | 关键变更 |
|-------|--------|---------|
| Phase 9 | `RealtimeUISink` (QObject + signal/slot) | 通过 `ResultRouter::addSink` 挂接，零侵入 |
| Phase 10 | `Hdf5Sink`（科学数据高吞吐） | 第三方 hdf5 依赖 + 独立子模块编译开关 |
| 性能优化 | SPSC 无锁队列 + 后台 IO 线程 | 调度器 push → 后台 IO pop+写盘；接口不变 |
| 离线分析 | `JsonlReplayer::replayTo(IResultListener*)` | 顺序回放 .jsonl，UI 完整还原历史曲线 |

---

## 13. 验收标准

- [ ] 创建 `scs-core-data/` 目录及 9 个新文件，目录结构与 §2 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-core-data)`，且位于 `add_subdirectory(scs-core)` 之后。
- [ ] `cmake -S . -B build` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-core-data` 编译通过，**0 error / 0 warning**。
- [ ] `tests/test_core_data` 编译并 `ctest` 通过（9 个用例全部 PASS）。
- [ ] `ResultRouter` 可注册多个 sink，扇出与去重正确。
- [ ] `JsonLinesResultSink` 写出的每一行均为合法 JSON 且包含正确的 `event` / `ts` 字段。
- [ ] `JsonLinesResultSink` 在达到 `rotateBytes` 阈值时正确轮转。
- [ ] `RunSummary` 生成的 `.meta.json` 包含 planRunId / planId / startTime / endTime / totalMs / verdict / stepCount / errorCount。
- [ ] `RunSummary` 在中止路径下写出 `aborted=true` 与 `abortReason`。
- [ ] `CsvExporter::exportFromJsonl` 能从 .jsonl 提取 DataPoint 并输出包含头部注释的 CSV。
- [ ] `scs-core-data` **不**链接 `scs-driver` / `scs-hal` / `scs-core` / `scs-app` / `scs-plugins` / `Qt5::Gui` / `Qt5::Widgets` / `Qt5::Network`。
- [ ] 所有公共类/方法包含 Doxygen 注释。
- [ ] 命名空间统一为 `scs::data`。
- [ ] 头文件路径风格为 `include/scs/data/`。
- [ ] 之前 Phase 1-7 的全部测试仍然通过（无回归）。

---

## 14. 重要注意事项

1. **代码完整可编译**：本文档中所有代码段（含 .h / 测试文件 / CMakeLists.txt）可直接复制到 §2 所列文件路径下，作为开发的起点；.cpp 实现需遵循各 .h 头文件的方法签名与文档约定。

2. **接口签名精确**：`ResultRouter` / `JsonLinesResultSink` / `RunSummary` 的 7 个 `IResultListener` 回调签名必须与 `scs::IResultListener` 纯虚方法**完全一致**（包括 `chrono::steady_clock::time_point`、`int64_t`、`override` 关键字）。

3. **依赖方向单向**：scs-core-data 只依赖 scs-spi（PUBLIC，间接传递 scs-sdk）+ Qt5::Core。**不**依赖 scs-core / scs-app / scs-plugins，避免环依赖。集成由 scs-app（或测试）从外部完成 `addListener`。

4. **线程安全 & Crash-safe**：所有公开方法使用 QMutex 串行化；回调采用快照模式避免再入死锁。每行 JSON 写入后立即 `flush()`，保证进程崩溃时已写入事件不丢失。

5. **序列化与路径细节**：Verdict 使用 `verdictToString()` 转字符串以便人眼阅读；`open()` 接受绝对/相对路径，父目录不存在时自动 `QDir::mkpath()`；`QJsonObject` 输出按键名排序，测试代码不依赖字段顺序。

6. **CSV BOM 与 Excel**：`withBom = true` 时输出 UTF-8 BOM（0xEF 0xBB 0xBF），中文 Excel 才能正确识别 UTF-8 编码；不带 BOM 则在中文 Excel 中可能乱码。

7. **环境与 MVP 边界**：严格 C++17 + Qt 5.14.2 + MinGW GCC 7.3，不使用 RTTI / MOC；本阶段不实现 HDF5 / RealtimeUISink / 无锁队列 / 数据回放，作为后续 Phase 的扩展点。版权年份 2026，与 Phase 1-7 一致。

8. **设计编号修订**（v1.1）：本阶段使用的 SCS-DR-DAT-13/14/15 编号已与 `SCS_Software_Design.md` v1.4（DAT 域 17 个权威编号）对齐。原 v1.0 中 SCS-DR-DAT-01/06/07/16 引用为编号错位，已废止。
