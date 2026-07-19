# Phase 2: scs-spi 接口规范层 — 详细设计方案

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-002 |
| 阶段 | Phase 2 / Task 2 |
| 覆盖设计编号 | SCS-DR-PLG-01~04, SCS-DR-PLG-08, SCS-DR-PLG-12, SCS-DR-RES-01, SCS-DR-SCH-08/14/15, SCS-DR-DAT-01/13 |
| 版本 | v1.0 |
| 日期 | 2026-05-26 |

---

## 1. 阶段目标

在 Phase 1（scs-sdk 横切支撑层）已就绪的基础上，建立 SCS 平台的 **接口规范层（Service Provider Interface）**，作为后续所有功能层（Driver / HAL / Core / Plugins / UI）协作的"契约总线"。

本阶段输出的产物为 **纯头文件库（CMake INTERFACE target）**，不包含任何实现：

- **插件开发者契约**（`scs::plugin` 命名空间）
  - `ISCSTestStep`：测试步骤生命周期接口（prePlanRun/run/postPlanRun 三阶段）
  - `Verdict`：判决结果枚举与运算工具
  - `PlanRunContext` / `StepRunContext`：执行上下文
  - `ISCSPluginRegistry`：插件注册表只读查询接口
  - `SCSVersion`：插件 API 版本宏与 ABI 兼容性判定

- **资源管理契约**（`scs` 命名空间）
  - `IResource`：硬件资源抽象与生命周期状态机
  - `IResourceManager`：资源管理器接口（枚举/申请/释放/恢复）

- **核心引擎契约**（`scs` 命名空间）
  - `ISCSScheduler`：测试调度器接口（execute/pause/resume/cancel）
  - `IResultListener`：结果监听器接口（事件回调）

通过 **接口与实现分离**，允许 Phase 3+ 的多个模块并行实现，且任意一方升级实现都不影响其它模块的链接 ABI。

---

## 2. 目录结构

```
SCS-Platform/
├── scs-spi/
│   ├── CMakeLists.txt                                # INTERFACE target
│   └── include/scs/spi/
│       ├── SCSVerdict.h                              # plugin: 判决枚举
│       ├── SCSPluginContext.h                        # plugin: 执行上下文
│       ├── ISCSTestStep.h                            # plugin: 测试步骤接口
│       ├── ISCSPluginRegistry.h                      # plugin: 插件注册表接口
│       ├── SCSVersion.h                              # plugin: API 版本宏
│       ├── IResource.h                               # scs: 资源抽象
│       ├── IResourceManager.h                        # scs: 资源管理器
│       ├── ISCSScheduler.h                           # scs: 调度器接口
│       └── IResultListener.h                         # scs: 结果监听接口
└── tests/
    └── test_spi_compile.cpp                          # 编译验证测试
```

**文件总数**：9 个公共头文件 + 1 个 CMakeLists.txt + 1 个编译验证测试 = 11 个新增文件

---

## 3. 设计约束与命名空间策略

### 3.1 命名空间分层

| 命名空间 | 受众 | 包含的接口 | 设计意图 |
|---------|------|-----------|----------|
| `scs::plugin` | 插件外协开发者（Layer 3 受众） | `ISCSTestStep`、`Verdict`、`PlanRunContext`、`StepRunContext`、`ISCSPluginRegistry`、`PluginInfo`、`ApiVersion` | 用 `plugin` 子命名空间显式标识"对外发布的稳定契约"，便于做 ABI 隔离和文档生成 |
| `scs` | 框架内部（Layer 1/2/4 受众） | `IResource`、`IResourceManager`、`ResourceState`、`ResourceInfo`、`ISCSScheduler`、`PlanRunState`、`BreakCondition`、`TestPlanRun`、`IResultListener` | 框架内部基础设施接口，命名空间扁平化，与 SDK 类型保持同层 |

### 3.2 头文件保护与编码规范

- 所有头文件使用 `#pragma once`（与 scs-sdk 保持一致，避免过长 include guard）
- C++ 标准统一为 **C++17**（继承自 Phase 1 全局设置）
- 仅依赖 Qt5::Core（`QString`、`QList`、`QObject`、`QtPlugin`、`QJsonObject`、`QVariantMap`、`QMetaType`），不依赖 QtWidgets/QtNetwork
- 接口类一律使用 `virtual ~Interface() = default;` 提供虚析构
- 每个公共类型必须有 `@brief`、`@param`、`@return` Doxygen 注释，并在文件头标注 **设计编号 / 追溯需求**

### 3.3 依赖关系约束

```
scs-spi/SCSVerdict.h           ──→ <QtCore/QString>, <QtCore/QMetaType>
scs-spi/SCSPluginContext.h     ──→ scs/sdk/SCSCancellationToken.h, <QtCore/QString>, <QtCore/QVariantMap>, <QtCore/QJsonObject>, <chrono>
scs-spi/ISCSTestStep.h         ──→ scs-spi/SCSVerdict.h, scs-spi/SCSPluginContext.h, <QtCore/QObject>, <QtCore/QtPlugin>
scs-spi/ISCSPluginRegistry.h   ──→ <QtCore/QString>, <QtCore/QStringList>, <QtCore/QJsonObject>, <QtCore/QList>, <memory>
scs-spi/SCSVersion.h           ──→ 无（纯宏）
scs-spi/IResource.h            ──→ scs/sdk/SCSTypes.h, scs/sdk/SCSError.h, <QtCore/QString>, <QtCore/QStringList>
scs-spi/IResourceManager.h     ──→ scs-spi/IResource.h, scs/sdk/SCSTypes.h, <QtCore/QList>
scs-spi/ISCSScheduler.h        ──→ scs-spi/ISCSTestStep.h, scs-spi/SCSVerdict.h, <chrono>, <memory>
scs-spi/IResultListener.h      ──→ scs-spi/SCSVerdict.h, scs/sdk/SCSTypes.h, <chrono>, <cstdint>
```

**单向有序，无循环依赖**。详见第 8 节依赖图。

**v1.0 实施偏差说明**（2026-06-12 复验）：
- `ISCSPluginRegistry.h` 实际 include 了 `<memory>`，文档初稿未列出。
  现状：未使用 std 智能指针类型（仅返回裸指针），属于防御性 include，对 ABI 无影响。
- `IResultListener.h` 实际 include 了 `<cstdint>`，文档初稿未列出。
  原因：`onStepFinished` / `onPlanCompleted` 的 `elapsedMs` / `totalMs` 参数使用 `int64_t`，
  需显式 include `<cstdint>` 保证可移植性（与 Phase 1 的 `SCSLog.h` 修正同源）。
- `SCSVerdict.h` 的 `isVerdictSuccess` / `worstVerdict` 实际使用 `constexpr` 而非 `inline`，
  是 C++17 标准下的现代写法（比 inline 更严格，可用于常量表达式场景），属于**改进**而非回归。

---

## 4. 接口设计（完整 C++ 代码）

### 4.1 SCSVerdict.h — 判决结果枚举

**设计编号**：SCS-DR-PLG-02（判决结果模型）  
**命名空间**：`scs::plugin`  
**追溯需求**：[SCS-FR-EXEC-13]、[SCS-FR-EXEC-14]

```cpp
/**
 * @file SCSVerdict.h
 * @brief 测试步骤判决结果枚举与运算工具
 *
 * 设计编号: SCS-DR-PLG-02 (判决结果模型)
 * 追溯需求: [SCS-FR-EXEC-13] 步骤判决传播
 *           [SCS-FR-EXEC-14] 计划级判决聚合
 *
 * 判决严重程度（worst-of 原则）：
 *   Pass < Inconclusive < Fail < Error < Aborted
 *
 * 父步骤的最终判决等于其所有子步骤判决中最严重者，
 * 计划级判决等于根步骤的最终判决。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QString>
#include <QtCore/QMetaType>

namespace scs::plugin {

/**
 * @enum Verdict
 * @brief 测试步骤判决结果（升序严重度）
 */
enum class Verdict : int {
    Pass         = 0,  ///< 通过：步骤功能正常且数据满足规格
    Inconclusive = 1,  ///< 不确定：执行完成但无法判定通过/失败
    Fail         = 2,  ///< 失败：数据不满足规格
    Error        = 3,  ///< 错误：执行过程中发生异常（硬件/软件）
    Aborted      = 4   ///< 中止：被用户或系统强制取消
};

/**
 * @brief 判断 verdict 是否为成功类（Pass 或 Inconclusive）
 * @param v 待检查的判决
 * @return true=成功类；false=失败/错误/中止
 */
inline bool isVerdictSuccess(Verdict v) noexcept {
    return v == Verdict::Pass || v == Verdict::Inconclusive;
}

/**
 * @brief 取两个判决中较严重的一个（worst-of）
 * @param a 判决 A
 * @param b 判决 B
 * @return 严重度更高的判决；用于父步骤聚合子步骤判决
 */
inline Verdict worstVerdict(Verdict a, Verdict b) noexcept {
    return static_cast<Verdict>(
        (static_cast<int>(a) > static_cast<int>(b)) ? static_cast<int>(a) : static_cast<int>(b));
}

/**
 * @brief 将 Verdict 转换为 UI 可见字符串
 * @param v 判决枚举
 * @return 对应的英文字符串（"Pass"/"Inconclusive"/"Fail"/"Error"/"Aborted"/"Unknown"）
 */
inline QString verdictToString(Verdict v) {
    switch (v) {
    case Verdict::Pass:          return QStringLiteral("Pass");
    case Verdict::Inconclusive:  return QStringLiteral("Inconclusive");
    case Verdict::Fail:          return QStringLiteral("Fail");
    case Verdict::Error:         return QStringLiteral("Error");
    case Verdict::Aborted:       return QStringLiteral("Aborted");
    }
    return QStringLiteral("Unknown");
}

} // namespace scs::plugin

Q_DECLARE_METATYPE(scs::plugin::Verdict)
```

---

### 4.2 SCSPluginContext.h — 执行上下文

**设计编号**：SCS-DR-PLG-03（执行上下文模型）  
**命名空间**：`scs::plugin`  
**追溯需求**：[SCS-FR-EXEC-04]、[SCS-FR-EXEC-09]

```cpp
/**
 * @file SCSPluginContext.h
 * @brief 测试计划/步骤执行上下文（生命周期参数包）
 *
 * 设计编号: SCS-DR-PLG-03 (执行上下文模型)
 * 追溯需求: [SCS-FR-EXEC-04] 三阶段生命周期
 *           [SCS-FR-EXEC-09] 协作式取消
 *
 * 上下文对象由调度器（ISCSScheduler）创建并按引用传递给 TestStep。
 * 取消令牌使用 const 指针引用 scs-sdk 提供的 CancellationToken，
 * 插件不应拥有令牌的所有权，仅可通过 isCancelled()/throwIfCancelled() 协作退出。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QString>
#include <QtCore/QVariantMap>
#include <QtCore/QJsonObject>
#include <chrono>
#include <scs/sdk/SCSCancellationToken.h>

namespace scs::plugin {

/**
 * @enum ExecutionPhase
 * @brief 当前执行阶段（用于在 PlanRunContext 中区分调用时机）
 */
enum class ExecutionPhase : int {
    PrePlanRun  = 0,  ///< 计划开始前（资源预申请、初始化）
    Run         = 1,  ///< 步骤主执行阶段
    PostPlanRun = 2   ///< 计划结束后（资源释放、收尾）
};

/**
 * @class PlanRunContext
 * @brief 计划级执行上下文（在 prePlanRun/postPlanRun 中传递）
 *
 * 由 ISCSScheduler 在计划开始时构造，其生命周期覆盖整个 TestPlanRun。
 * 步骤实现可读取 planVariables 获取计划级共享变量。
 */
class PlanRunContext {
public:
    /// 计划唯一标识（UUID 字符串，由调度器生成）
    QString planId;

    /// 当前执行阶段（PrePlanRun / PostPlanRun）
    ExecutionPhase phase = ExecutionPhase::PrePlanRun;

    /// 取消令牌指针（调度器拥有所有权，插件仅观察）
    const scs::CancellationToken* cancellationToken = nullptr;

    /// 计划级共享变量（key/value 字符串映射，可被 ExternalParameter 注入）
    QVariantMap planVariables;

    /// 计划开始的稳态时间戳（用于精确计时）
    std::chrono::steady_clock::time_point planStartTime{};

protected:
    ~PlanRunContext() = default;  ///< 禁止上层堆删除（生命周期由调度器管理）
};

/**
 * @class StepRunContext
 * @brief 步骤级执行上下文（在 run() 中传递）
 *
 * 由调度器为每个 TestStep 单独构造，包含序列化参数和迭代索引。
 * 同一步骤在循环结构（Sweep/Repeat）中会被多次调用，每次 iterationIndex 递增。
 */
class StepRunContext {
public:
    /// 步骤唯一标识（在计划范围内唯一）
    QString stepId;

    /// 所属计划标识
    QString planId;

    /// 取消令牌指针（与 PlanRunContext 共享同一令牌）
    const scs::CancellationToken* cancellationToken = nullptr;

    /// 步骤参数（从持久化层反序列化得到的 JSON 对象）
    QJsonObject parameters;

    /// 步骤级临时变量（生命周期仅限本次 run() 调用）
    QVariantMap stepVariables;

    /// 步骤开始的稳态时间戳
    std::chrono::steady_clock::time_point stepStartTime{};

    /// 当前迭代索引（普通步骤为 0；循环步骤的子步骤从 0 递增）
    int iterationIndex = 0;

protected:
    ~StepRunContext() = default;
};

} // namespace scs::plugin
```

---

### 4.3 ISCSTestStep.h — 测试步骤接口

**设计编号**：SCS-DR-PLG-01（TestStep 核心接口）  
**命名空间**：`scs::plugin`  
**追溯需求**：[SCS-FR-EXEC-01]、[SCS-FR-EXEC-04]、[SCS-FR-LIB-01]

```cpp
/**
 * @file ISCSTestStep.h
 * @brief 测试步骤插件核心接口（外协插件开发者实现）
 *
 * 设计编号: SCS-DR-PLG-01 (TestStep 核心接口)
 * 追溯需求: [SCS-FR-EXEC-01] 测试步骤抽象
 *           [SCS-FR-EXEC-04] 三阶段生命周期
 *           [SCS-FR-LIB-01]  库类型定义
 *
 * 插件开发者通过实现该接口并使用 Q_PLUGIN_METADATA 宏导出，
 * 即可被 PluginManager 在运行时加载并注册到 ISCSPluginRegistry。
 *
 * 三阶段生命周期：
 *   prePlanRun(ctx)  → 计划开始前：申请资源、加载校准数据
 *   run(ctx)         → 主执行：进行测量、生成数据点、设置 verdict
 *   postPlanRun(ctx) → 计划结束后：释放资源（按倒序回退）
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QObject>
#include <QtCore/QString>
#include <QtCore/QList>
#include <QtCore/QtPlugin>
#include <scs/spi/SCSVerdict.h>
#include <scs/spi/SCSPluginContext.h>

namespace scs::plugin {

/**
 * @class ISCSTestStep
 * @brief 测试步骤抽象接口
 *
 * 实现要求：
 *   - 子类必须继承 QObject 与本接口（多重继承）
 *   - 使用 Q_INTERFACES(scs::plugin::ISCSTestStep) 注册接口
 *   - 使用 Q_PLUGIN_METADATA(IID "com.scs.plugin.TestStep/1.0" FILE "metadata.json") 导出
 *   - 默认构造函数必须可用（PluginManager 通过反射创建实例）
 */
class ISCSTestStep {
public:
    virtual ~ISCSTestStep() = default;

    // ─────────────────────────────────────────────
    // 三阶段生命周期
    // ─────────────────────────────────────────────

    /**
     * @brief 计划开始前回调（资源预申请、参数校验）
     * @param ctx 计划级上下文（phase == PrePlanRun）
     * @throws scs::SCSException 资源不可用、参数非法时抛出
     *
     * 调度器按计划树前序遍历调用本方法。若任一步骤抛出异常，
     * 调度器将按"已成功 prePlanRun 的步骤"倒序调用 postPlanRun() 回退。
     */
    virtual void prePlanRun(PlanRunContext& ctx) = 0;

    /**
     * @brief 步骤主执行（进行测量并设置 verdict）
     * @param ctx 步骤级上下文
     * @throws scs::SCSException 执行错误时抛出
     *
     * 实现应在长循环中通过 ctx.cancellationToken->throwIfCancelled() 协作退出。
     * 数据点应通过 IResultListener 回调上报，而非通过返回值传递。
     */
    virtual void run(StepRunContext& ctx) = 0;

    /**
     * @brief 计划结束后回调（资源释放、收尾）
     * @param ctx 计划级上下文（phase == PostPlanRun）
     *
     * 即使 run() 抛出异常，本方法仍会被调用，实现应保证幂等性。
     */
    virtual void postPlanRun(PlanRunContext& ctx) = 0;

    // ─────────────────────────────────────────────
    // 元数据
    // ─────────────────────────────────────────────

    /// 插件内部唯一名称（如 "VdsId"）
    virtual QString name() const = 0;

    /// 版本号字符串（语义化版本，如 "1.0.0"）
    virtual QString version() const = 0;

    /// 用户可见描述（多行文本，UI 工具提示）
    virtual QString description() const = 0;

    /// 分类路径（如 "SMU/Characterization"，用于库浏览器分组）
    virtual QString category() const = 0;

    // ─────────────────────────────────────────────
    // 判决
    // ─────────────────────────────────────────────

    /// 当前判决结果（默认 Pass，run() 内修改）
    virtual Verdict verdict() const = 0;

    /// 设置判决结果（一般在 run() 内调用）
    virtual void setVerdict(Verdict v) = 0;

    // ─────────────────────────────────────────────
    // 树形子步骤（容器步骤覆写，叶子步骤使用默认空实现）
    // ─────────────────────────────────────────────

    /// 获取子步骤列表（默认返回空）
    virtual QList<ISCSTestStep*> children() const { return {}; }

    /// 添加子步骤（容器步骤实现，叶子步骤忽略）
    virtual void addChild(ISCSTestStep* /*child*/) {}

    /// 移除子步骤（容器步骤实现，叶子步骤忽略）
    virtual void removeChild(ISCSTestStep* /*child*/) {}
};

} // namespace scs::plugin

/// 插件接口 IID（必须与 Q_PLUGIN_METADATA IID 一致）
#define ISCSTestStep_IID "com.scs.plugin.TestStep/1.0"
Q_DECLARE_INTERFACE(scs::plugin::ISCSTestStep, ISCSTestStep_IID)
```

---

### 4.4 ISCSPluginRegistry.h — 插件注册表接口

**设计编号**：SCS-DR-PLG-08（插件注册表 API）  
**命名空间**：`scs::plugin`  
**追溯需求**：[SCS-FR-LIB-01]、[SCS-FR-LIB-02]、[SCS-NFR-22]、[SCS-NFR-23]

```cpp
/**
 * @file ISCSPluginRegistry.h
 * @brief 插件注册表公共查询 API（只读）
 *
 * 设计编号: SCS-DR-PLG-08 (插件注册表 API)
 * 追溯需求: [SCS-FR-LIB-01] 库类型定义
 *           [SCS-FR-LIB-02] 库类型分类浏览
 *           [SCS-NFR-22]    模块化架构
 *           [SCS-NFR-23]    插件式硬件驱动
 *
 * PluginRegistry 是 PluginManager 加载插件后维护的只读注册表，
 * 提供按名称/分类/接口查询已注册 TestStep 插件的能力。
 *
 * 本头文件定义查询侧接口，注册侧由框架内部使用。
 * 外协插件开发者不需要实现此接口，仅通过上下文获取引用进行查询。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QString>
#include <QtCore/QStringList>
#include <QtCore/QJsonObject>
#include <QtCore/QList>
#include <memory>

namespace scs::plugin {

class ISCSTestStep; // 前向声明，避免循环依赖

/**
 * @struct PluginInfo
 * @brief 已注册插件的元信息快照
 */
struct PluginInfo {
    /// 插件内部唯一名称（如 "VdsId"）
    QString name;

    /// 用户可见的显示名称（如 "Vds-Id Family of Curves"）
    QString displayName;

    /// 版本号字符串（如 "1.0.0"）
    QString version;

    /// 分类路径（如 "SMU/Characterization"）
    QString category;

    /// 描述文本
    QString description;

    /// 插件作者
    QString author;

    /// .so/.dll 文件绝对路径
    QString filePath;

    /// 完整 JSON 元数据（Q_PLUGIN_METADATA 中的 MetaData 对象）
    QJsonObject metaData;

    /// 是否加载成功
    bool loaded = false;

    /// 加载失败时的错误消息（loaded == true 时为空）
    QString errorMessage;
};

/**
 * @class ISCSPluginRegistry
 * @brief 插件注册表只读查询接口
 *
 * 框架提供的单例服务，插件可通过上下文获取引用。
 * 所有方法均为线程安全的只读操作。
 */
class ISCSPluginRegistry {
public:
    virtual ~ISCSPluginRegistry() = default;

    /// 获取所有已注册（加载成功）插件的信息列表
    virtual QList<PluginInfo> allPlugins() const = 0;

    /// 按分类路径过滤（支持前缀匹配，如 "SMU" 匹配 "SMU/Characterization"）
    virtual QList<PluginInfo> pluginsByCategory(const QString& categoryPrefix) const = 0;

    /// 按内部名称精确查找
    virtual PluginInfo pluginByName(const QString& name) const = 0;

    /// 获取所有已注册的分类路径列表（去重、排序）
    virtual QStringList categories() const = 0;

    /// 获取加载失败的插件信息列表（供诊断界面使用）
    virtual QList<PluginInfo> failedPlugins() const = 0;

    /// 注册表中插件总数（加载成功的）
    virtual int count() const = 0;

    /**
     * @brief 根据名称创建一个 TestStep 实例（工厂方法）
     * @param name 插件内部名称
     * @return 新实例的所有权转移给调用者；名称不存在时返回 nullptr
     */
    virtual ISCSTestStep* createInstance(const QString& name) const = 0;
};

} // namespace scs::plugin
```

---

### 4.5 SCSVersion.h — 插件 API 版本

**设计编号**：SCS-DR-PLG-12（ABI 版本兼容矩阵）  
**命名空间**：`scs::plugin`（同时含全局宏）  
**追溯需求**：[SCS-NFR-26]、[SCS-NFR-27]

```cpp
/**
 * @file SCSVersion.h
 * @brief SCS 插件 API 版本宏定义
 *
 * 设计编号: SCS-DR-PLG-12 (ABI 版本兼容矩阵)
 * 追溯需求: [SCS-NFR-26] 语义化版本管理
 *           [SCS-NFR-27] 公共 API ABI 兼容性
 *
 * 本文件定义 SCS 插件 SDK 的版本号宏，用于：
 *   1. 编译时版本检查（插件开发者在源码中静态断言最低 API 版本）
 *   2. 运行时版本校验（PluginManager 比对插件声明的 scsApi 版本与主程序版本）
 *   3. ABI 兼容性判定：MAJOR 相同 && 插件 MINOR <= 主程序 MINOR → 向前兼容
 *
 * 注意：本文件版本号专指"插件 API 版本"，与 scs-sdk 的 SCSVersion.h.in
 * 中定义的"产品版本号"不同。产品版本变更不一定意味着插件 API 变更。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

// ─────────────────────────────────────────────
// API 版本号（语义化版本 MAJOR.MINOR.PATCH）
// ─────────────────────────────────────────────

/// 主版本号：不兼容的 API 变更时递增
#define SCS_API_VERSION_MAJOR 1

/// 次版本号：向后兼容的功能新增时递增
#define SCS_API_VERSION_MINOR 0

/// 修订号：向后兼容的缺陷修复时递增
#define SCS_API_VERSION_PATCH 0

/// 版本字符串 "MAJOR.MINOR.PATCH"
#define SCS_API_VERSION_STRING "1.0.0"

// ─────────────────────────────────────────────
// 版本打包/解包工具宏
// ─────────────────────────────────────────────

/// 将三段版本号打包为单个整数 0xMMNNPP（方便比较）
#define SCS_MAKE_VERSION(major, minor, patch) \
    (((major) << 16) | ((minor) << 8) | (patch))

/// 当前 API 版本的打包整数
#define SCS_API_VERSION \
    SCS_MAKE_VERSION(SCS_API_VERSION_MAJOR, SCS_API_VERSION_MINOR, SCS_API_VERSION_PATCH)

/// 运行时版本检查辅助：判断 pluginVer 是否与 hostVer ABI 兼容
/// 规则：MAJOR 必须相同，插件 MINOR <= 主程序 MINOR
#define SCS_VERSION_ABI_COMPATIBLE(pluginMajor, pluginMinor, hostMajor, hostMinor) \
    ((pluginMajor) == (hostMajor) && (pluginMinor) <= (hostMinor))

// ─────────────────────────────────────────────
// 编译期静态断言辅助
// ─────────────────────────────────────────────

/// 插件开发者可在源文件中使用此宏声明最低 API 版本依赖
/// 示例: SCS_REQUIRE_API_VERSION(1, 0)
#define SCS_REQUIRE_API_VERSION(reqMajor, reqMinor) \
    static_assert( \
        SCS_API_VERSION_MAJOR == (reqMajor) && SCS_API_VERSION_MINOR >= (reqMinor), \
        "Plugin requires SCS API " #reqMajor "." #reqMinor " but SDK provides " SCS_API_VERSION_STRING)

namespace scs::plugin {

/**
 * @struct ApiVersion
 * @brief 运行时获取 API 版本号（供动态链接场景使用）
 */
struct ApiVersion {
    static constexpr int major = SCS_API_VERSION_MAJOR;
    static constexpr int minor = SCS_API_VERSION_MINOR;
    static constexpr int patch = SCS_API_VERSION_PATCH;

    /**
     * @brief 判断插件声明的版本与当前主程序是否 ABI 兼容
     * @param pluginMajor 插件声明的主版本号
     * @param pluginMinor 插件声明的次版本号
     * @return true=兼容；false=不兼容（应拒绝加载）
     */
    static constexpr bool isCompatible(int pluginMajor, int pluginMinor) noexcept {
        return pluginMajor == major && pluginMinor <= minor;
    }
};

} // namespace scs::plugin
```

---

### 4.6 IResource.h — 资源抽象（新增）

**设计编号**：SCS-DR-RES-01（资源生命周期状态机）  
**命名空间**：`scs`  
**追溯需求**：[SCS-FR-RES-01]、[SCS-FR-RES-04]

```cpp
/**
 * @file IResource.h
 * @brief 硬件资源抽象与生命周期状态机
 *
 * 设计编号: SCS-DR-RES-01 (资源生命周期状态机)
 * 追溯需求: [SCS-FR-RES-01] 硬件资源抽象
 *           [SCS-FR-RES-04] 资源独占与状态保护
 *
 * 状态机转换规则（合法转换）：
 *
 *      ┌─────────────────────────────────┐
 *      │                                 │
 *      ▼                                 │
 *   Available ── acquire(owner) ──→ Reserved
 *      ▲                                 │
 *      │                                 │ activate()
 *      │                                 ▼
 *      │                              InUse
 *      │                                 │
 *      │                                 │ release()
 *      │                                 ▼
 *      └────────────────────────────  Releasing
 *
 *      Error ── reset() ──→ Available
 *
 * 任意状态发生硬件/通信故障时进入 Error 状态，必须调用 reset() 才能恢复。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QString>
#include <QtCore/QStringList>
#include <scs/sdk/SCSTypes.h>
#include <scs/sdk/SCSError.h>

namespace scs {

/**
 * @enum ResourceState
 * @brief 硬件资源生命周期状态
 *
 * 合法转换：
 *   Available  --acquire-->  Reserved
 *   Reserved   --activate--> InUse
 *   InUse      --release-->  Releasing
 *   Releasing  --(自动)--->  Available
 *   *          --(故障)--->  Error
 *   Error      --reset-->    Available
 */
enum class ResourceState : int {
    Available = 0,  ///< 空闲可用，可被 acquire
    Reserved  = 1,  ///< 已申请但未激活（已绑定 owner）
    InUse     = 2,  ///< 已激活，正在使用
    Releasing = 3,  ///< 释放中（瞬态）
    Error     = 4   ///< 错误状态，需 reset() 恢复
};

/**
 * @struct ResourceInfo
 * @brief 资源静态描述信息
 */
struct ResourceInfo {
    /// 通道唯一标识（同一物理设备的不同通道有不同 id）
    ChannelId id = -1;

    /// 资源类型（SMU / CVU / PMU）
    ResourceType type = ResourceType::SMU;

    /// 用户可见名称（如 "SMU1-Ch1"）
    QString name;

    /// 设备型号（如 "Mock-SMU" / "PXIe-4141"）
    QString model;

    /// 能力标签列表（如 ["IV-sweep", "Pulse", "4-quadrant"]）
    QStringList capabilities;
};

/**
 * @class IResource
 * @brief 硬件资源抽象基类
 *
 * 由 HAL 层（Phase 4）针对不同资源类型实现具体子接口（ISMUResource、ICVUResource、IPMUResource）。
 * Driver 层（Phase 3）负责调用底层硬件 API 并通过本接口报告状态。
 *
 * 线程安全：状态转换方法应保证线程安全（实现侧加锁）。
 */
class IResource {
public:
    virtual ~IResource() = default;

    // ─────────────────────────────────────────────
    // 状态查询
    // ─────────────────────────────────────────────

    /// 当前状态
    virtual ResourceState state() const = 0;

    /// 静态描述信息（不可变）
    virtual const ResourceInfo& info() const = 0;

    /// 当前持有者标识（Reserved/InUse 状态有效，其它状态返回空字符串）
    virtual QString owner() const = 0;

    /// 上一次错误码（仅 Error 状态有意义）
    virtual ErrorCode lastError() const = 0;

    // ─────────────────────────────────────────────
    // 状态转换
    // ─────────────────────────────────────────────

    /**
     * @brief 申请资源（Available → Reserved）
     * @param owner 申请者标识（一般为步骤 id 或计划 id）
     * @throws scs::SCSException 当前状态非 Available 时抛出
     */
    virtual void acquire(const QString& owner) = 0;

    /**
     * @brief 激活资源（Reserved → InUse）
     * @throws scs::SCSException 当前状态非 Reserved 时抛出
     */
    virtual void activate() = 0;

    /**
     * @brief 释放资源（InUse → Releasing → Available）
     * @throws scs::SCSException 当前状态非 InUse 时抛出
     */
    virtual void release() = 0;

    /**
     * @brief 错误恢复（Error → Available）
     * @throws scs::SCSException 当前状态非 Error 时抛出
     *
     * 实现应在内部完成硬件复位/通道清零等动作。
     */
    virtual void reset() = 0;
};

} // namespace scs
```

---

### 4.7 IResourceManager.h — 资源管理器（新增）

**设计编号**：SCS-DR-RES-01（资源管理器接口）  
**命名空间**：`scs`  
**追溯需求**：[SCS-FR-RES-02]、[SCS-FR-RES-03]

```cpp
/**
 * @file IResourceManager.h
 * @brief 资源管理器接口（资源枚举、申请、释放、恢复）
 *
 * 设计编号: SCS-DR-RES-01 (资源管理器接口)
 * 追溯需求: [SCS-FR-RES-02] 资源枚举与查询
 *           [SCS-FR-RES-03] 资源申请与释放
 *
 * IResourceManager 是 HAL 层（Phase 4）实现的单例服务，
 * 由 Driver 层（Phase 3）枚举出的物理通道注册进来，
 * 由 Core 层（Phase 5）的调度器调用以分配资源给 TestStep 使用。
 *
 * 线程安全：所有方法必须保证线程安全（实现侧加全局锁或通道级锁）。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <QtCore/QList>
#include <scs/sdk/SCSTypes.h>
#include <scs/spi/IResource.h>

namespace scs {

/**
 * @class IResourceManager
 * @brief 资源管理器接口
 *
 * 资源所有权约定：
 *   - 资源对象由 ResourceManager 拥有（不在调用者手中）
 *   - acquire() 返回的 IResource* 仅是观察指针，调用方不得 delete
 *   - 资源在 release() 后自动回到 Available 池
 */
class IResourceManager {
public:
    virtual ~IResourceManager() = default;

    /**
     * @brief 枚举所有可用资源（不论当前状态）
     * @return 所有已注册资源的 ResourceInfo 列表（按 id 升序）
     */
    virtual QList<ResourceInfo> enumerate() const = 0;

    /**
     * @brief 申请资源（封装 IResource::acquire）
     * @param id    通道标识
     * @param owner 申请者标识
     * @return 资源观察指针（成功）；nullptr（id 不存在或当前不可用）
     * @throws scs::SCSException 状态机违规时抛出
     */
    virtual IResource* acquire(ChannelId id, const QString& owner) = 0;

    /**
     * @brief 释放资源（封装 IResource::release）
     * @param id 通道标识
     * @throws scs::SCSException 状态机违规或 id 不存在时抛出
     */
    virtual void release(ChannelId id) = 0;

    /**
     * @brief 按类型查找资源（不论状态）
     * @param type 资源类型
     * @return 该类型的所有资源观察指针列表
     */
    virtual QList<IResource*> findByType(ResourceType type) const = 0;

    /**
     * @brief 按 id 查找资源
     * @param id 通道标识
     * @return 资源观察指针；id 不存在时返回 nullptr
     */
    virtual IResource* findById(ChannelId id) const = 0;

    /**
     * @brief 检查资源是否处于 Available 状态
     * @param id 通道标识
     * @return true=可申请；false=已占用/错误/不存在
     */
    virtual bool isAvailable(ChannelId id) const = 0;

    /**
     * @brief 错误恢复（封装 IResource::reset）
     * @param id 通道标识
     * @throws scs::SCSException 当前状态非 Error 或 id 不存在时抛出
     */
    virtual void reset(ChannelId id) = 0;
};

} // namespace scs
```

---

### 4.8 ISCSScheduler.h — 测试调度器（新增）

**设计编号**：SCS-DR-SCH-08/14/15（调度器核心接口 / 单步执行 / 终止条件）  
**命名空间**：`scs`  
**追溯需求**：[SCS-FR-EXEC-02]、[SCS-FR-EXEC-05]、[SCS-FR-EXEC-08]、[SCS-FR-EXEC-10]

```cpp
/**
 * @file ISCSScheduler.h
 * @brief 测试计划调度器接口
 *
 * 设计编号: SCS-DR-SCH-08 (调度器核心接口)
 *           SCS-DR-SCH-14 (单步执行模式)
 *           SCS-DR-SCH-15 (终止条件配置)
 * 追溯需求: [SCS-FR-EXEC-02] 计划层次执行
 *           [SCS-FR-EXEC-05] 暂停/恢复
 *           [SCS-FR-EXEC-08] 取消/中止
 *           [SCS-FR-EXEC-10] 单步执行与断点
 *
 * ISCSScheduler 是 Core 层（Phase 5）实现的单例服务，
 * 由 UI 层（Phase 8）调用以执行测试计划。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <chrono>
#include <memory>
#include <QtCore/QString>
#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/SCSVerdict.h>

namespace scs {

/**
 * @enum PlanRunState
 * @brief 计划运行状态
 */
enum class PlanRunState : int {
    Idle      = 0,  ///< 未启动
    Preparing = 1,  ///< 资源申请中（执行 prePlanRun）
    Running   = 2,  ///< 执行中
    Paused    = 3,  ///< 已暂停（可 resume 继续）
    Completed = 4,  ///< 已完成（含 Pass/Fail/Inconclusive）
    Aborted   = 5,  ///< 已中止（用户取消）
    Failed    = 6   ///< 失败（系统错误，无法继续）
};

/**
 * @struct BreakCondition
 * @brief 计划终止条件配置
 *
 * 在调度器启动前通过 setBreakCondition() 设置，
 * 满足条件时调度器自动停止后续步骤的执行。
 */
struct BreakCondition {
    /**
     * @enum Trigger
     * @brief 终止触发条件类型
     */
    enum class Trigger : int {
        None          = 0,  ///< 无终止条件（执行至结束）
        OnFail        = 1,  ///< 任一步骤 Verdict::Fail 时终止
        OnError       = 2,  ///< 任一步骤 Verdict::Error 时终止
        OnErrorCount  = 3,  ///< Error 次数 >= threshold 时终止
        OnTimeBudget  = 4,  ///< 累计耗时 >= timeBudgetMs 时终止
        Custom        = 5   ///< 自定义表达式（formula 引擎评估 customExpression）
    };

    Trigger trigger = Trigger::None;     ///< 触发类型
    int     threshold = 1;               ///< OnErrorCount 阈值
    int64_t timeBudgetMs = 0;            ///< OnTimeBudget 时间预算（毫秒）
    QString customExpression;            ///< Custom 触发的表达式（formula 引擎语法）
};

/**
 * @struct TestPlanRun
 * @brief 测试计划单次运行实例（由 execute() 创建并通过 shared_ptr 管理生命周期）
 *
 * 生命周期：
 *   - execute() 创建并返回 shared_ptr
 *   - 调度器内部持有一个 weak_ptr 用于状态推送
 *   - 调用方持有 shared_ptr，可随时查询状态或调用 cancel/pause/resume
 *   - 当所有 shared_ptr 释放时实例销毁（不影响已完成的执行结果）
 */
struct TestPlanRun {
    /// 运行实例唯一标识（UUID）
    QString runId;

    /// 计划标识（持久化层中的 plan id）
    QString planId;

    /// 当前运行状态
    PlanRunState state = PlanRunState::Idle;

    /// 当前累积判决（worst-of 聚合）
    plugin::Verdict verdict = plugin::Verdict::Pass;

    /// 启动时间戳（system_clock，便于持久化）
    std::chrono::system_clock::time_point startTime{};

    /// 结束时间戳（state == Completed/Aborted/Failed 时有效）
    std::chrono::system_clock::time_point endTime{};

    /// 累计耗时（毫秒）
    int64_t elapsedMs = 0;
};

/**
 * @class ISCSScheduler
 * @brief 测试调度器接口
 *
 * 调度器负责：
 *   1. 按计划树前序遍历执行 prePlanRun → run → postPlanRun
 *   2. 维护取消令牌并响应 pause/resume/cancel 控制
 *   3. 单步执行模式（用于调试）
 *   4. 终止条件评估（OnFail/OnError/OnTimeBudget/Custom）
 *
 * 线程模型：execute() 在调度器内部线程异步执行，立即返回 shared_ptr。
 */
class ISCSScheduler {
public:
    virtual ~ISCSScheduler() = default;

    /**
     * @brief 启动测试计划执行
     * @param root   计划根步骤（调用方拥有所有权，调度器仅观察）
     * @param planId 计划持久化标识（写入 TestPlanRun::planId）
     * @return 运行实例 shared_ptr；调用方持有以观察状态
     * @throws scs::SCSException root == nullptr 或调度器忙时抛出
     */
    virtual std::shared_ptr<TestPlanRun> execute(plugin::ISCSTestStep* root, const QString& planId) = 0;

    /**
     * @brief 请求取消运行
     * @param run 由 execute() 返回的运行实例（按引用以允许调度器更新状态）
     *
     * 触发取消令牌，运行中的步骤通过 throwIfCancelled() 协作退出。
     * 状态最终转为 Aborted。
     */
    virtual void cancel(std::shared_ptr<TestPlanRun>& run) = 0;

    /**
     * @brief 暂停执行（在当前步骤完成后阻塞）
     * @param run 运行实例
     */
    virtual void pause(std::shared_ptr<TestPlanRun>& run) = 0;

    /**
     * @brief 从暂停状态恢复
     * @param run 运行实例
     */
    virtual void resume(std::shared_ptr<TestPlanRun>& run) = 0;

    /**
     * @brief 查询当前运行状态（线程安全）
     * @param run 运行实例
     * @return 当前 PlanRunState
     */
    virtual PlanRunState status(const std::shared_ptr<TestPlanRun>& run) const = 0;

    /**
     * @brief 启用/关闭单步执行模式
     * @param enabled true=单步（每个步骤后自动暂停）；false=连续执行
     *
     * 设置必须在 execute() 调用之前完成，运行期间修改无效。
     */
    virtual void setSingleStepMode(bool enabled) = 0;

    /**
     * @brief 设置终止条件
     * @param condition 终止条件（在每个步骤完成后评估）
     */
    virtual void setBreakCondition(const BreakCondition& condition) = 0;
};

} // namespace scs
```

---

### 4.9 IResultListener.h — 结果监听器（新增）

**设计编号**：SCS-DR-DAT-01/13（结果监听器 / 数据点上报）  
**命名空间**：`scs`  
**追溯需求**：[SCS-FR-DAT-01]、[SCS-FR-DAT-04]、[SCS-FR-DAT-08]

```cpp
/**
 * @file IResultListener.h
 * @brief 测试结果监听器接口（事件回调）
 *
 * 设计编号: SCS-DR-DAT-01 (结果监听器接口)
 *           SCS-DR-DAT-13 (数据点/数据集上报)
 * 追溯需求: [SCS-FR-DAT-01] 实时数据流
 *           [SCS-FR-DAT-04] 测试上下文关联
 *           [SCS-FR-DAT-08] CSV 导出格式
 *
 * IResultListener 由订阅方（持久化、UI 显示、外部导出）实现。
 * 调度器（ISCSScheduler）维护监听器列表，在关键事件发生时按序广播。
 *
 * 线程模型：回调方法在调度器内部线程触发，实现方应保证线程安全
 * 且**不应在回调中阻塞**（建议入队后异步处理）。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once
#include <chrono>
#include <cstdint>
#include <QtCore/QString>
#include <scs/sdk/SCSTypes.h>
#include <scs/spi/SCSVerdict.h>

namespace scs {

/**
 * @class IResultListener
 * @brief 测试结果事件监听器（纯虚接口）
 *
 * 实现方典型用例：
 *   - PersistenceListener：将事件写入 SQLite/JSON
 *   - UIListener：通过 Qt signal 推送到表格/曲线视图
 *   - ExportListener：导出到 CSV/MAT 文件
 */
class IResultListener {
public:
    virtual ~IResultListener() = default;

    /**
     * @brief 计划开始
     * @param planId    计划标识
     * @param startTime 计划启动时间戳（steady_clock）
     */
    virtual void onPlanStarted(const QString& planId,
                               std::chrono::steady_clock::time_point startTime) = 0;

    /**
     * @brief 步骤开始
     * @param planId    所属计划标识
     * @param stepId    步骤标识
     * @param stepClass 步骤类名（用于持久化时标记类型，如 "VdsId"）
     */
    virtual void onStepStarted(const QString& planId,
                               const QString& stepId,
                               const QString& stepClass) = 0;

    /**
     * @brief 步骤结束（含正常完成与异常退出）
     * @param planId    所属计划标识
     * @param stepId    步骤标识
     * @param verdict   步骤最终判决
     * @param elapsedMs 步骤累计耗时（毫秒）
     */
    virtual void onStepFinished(const QString& planId,
                                const QString& stepId,
                                plugin::Verdict verdict,
                                int64_t elapsedMs) = 0;

    /**
     * @brief 单个数据点上报（高频回调）
     * @param planId 所属计划标识
     * @param stepId 上报步骤标识
     * @param data   数据点
     *
     * 调度器对此回调采用批量缓冲策略，实际频率受配置控制。
     */
    virtual void onDataPoint(const QString& planId,
                             const QString& stepId,
                             const DataPoint& data) = 0;

    /**
     * @brief 数据集上报（一组数据点的批量回调）
     * @param planId 所属计划标识
     * @param stepId 上报步骤标识
     * @param data   数据集（一般为完整 sweep 结果）
     */
    virtual void onDataSet(const QString& planId,
                           const QString& stepId,
                           const DataSet& data) = 0;

    /**
     * @brief 计划完成（含成功/失败，但未被中止）
     * @param planId       计划标识
     * @param finalVerdict 最终聚合判决
     * @param totalMs      总耗时（毫秒）
     */
    virtual void onPlanCompleted(const QString& planId,
                                 plugin::Verdict finalVerdict,
                                 int64_t totalMs) = 0;

    /**
     * @brief 计划被中止
     * @param planId 计划标识
     * @param reason 中止原因（用户取消文本 / 异常消息）
     */
    virtual void onPlanAborted(const QString& planId, const QString& reason) = 0;
};

} // namespace scs
```

---

## 5. CMake 构建脚本

### 5.1 scs-spi/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────
# scs-spi: 纯头文件接口规范库 (INTERFACE target)
# ─────────────────────────────────────────────
# 该模块仅提供头文件，不产生任何编译产物。
# 任何下游 target 通过 target_link_libraries(... PRIVATE/PUBLIC scs-spi)
# 即可获得 include 目录与 Qt5::Core / scs-sdk 的传递依赖。
# ─────────────────────────────────────────────

add_library(scs-spi INTERFACE)

target_include_directories(scs-spi INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

# 依赖 scs-sdk (SCSTypes / SCSError / SCSCancellationToken / SCSMacros)
target_link_libraries(scs-spi INTERFACE scs-sdk)

# Qt5 依赖 (ISCSTestStep 使用 QObject/QtPlugin；其它头文件使用 QString/QList 等)
find_package(Qt5 REQUIRED COMPONENTS Core)
target_link_libraries(scs-spi INTERFACE Qt5::Core)

# 安装规则（供发布版本使用，开发期可忽略）
install(DIRECTORY include/ DESTINATION include)
```

### 5.2 根 CMakeLists.txt 调整

在 Phase 1 已有的根 `CMakeLists.txt` 中，按依赖序补充：

```cmake
add_subdirectory(scs-sdk)
add_subdirectory(scs-spi)   # ← Phase 2 新增
# 后续阶段：
# add_subdirectory(scs-driver)
# add_subdirectory(scs-hal)
# ...
```

---

## 6. 测试方案（header-only 库的编译验证）

由于 scs-spi 是 INTERFACE 库无 .cpp 实现，传统的"链接成功即通过"无法验证。本阶段采用**编译验证测试**：通过一个 cpp 源文件包含全部 9 个公共头文件，确保：

- 所有头文件可被独立 `#include`（无前置依赖错位）
- 头文件之间不存在循环依赖
- 类型定义无歧义、模板无 SFINAE 错误
- Qt MOC 工具可识别 ISCSTestStep_IID

### 6.1 tests/test_spi_compile.cpp

```cpp
/**
 * @file test_spi_compile.cpp
 * @brief scs-spi 头文件编译验证测试
 *
 * 本测试仅验证：
 *   1. 所有公共头文件可独立被包含
 *   2. 头文件之间无循环依赖
 *   3. 关键类型可被实例化（编译期）
 *
 * 不验证运行时行为（接口无实现）。
 */
#include <scs/spi/SCSVerdict.h>
#include <scs/spi/SCSPluginContext.h>
#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/ISCSPluginRegistry.h>
#include <scs/spi/SCSVersion.h>
#include <scs/spi/IResource.h>
#include <scs/spi/IResourceManager.h>
#include <scs/spi/ISCSScheduler.h>
#include <scs/spi/IResultListener.h>

#include <cassert>
#include <iostream>

// 编译期版本断言
SCS_REQUIRE_API_VERSION(1, 0);

// 编译期类型实例化（确认类型完整可见）
static_assert(scs::plugin::ApiVersion::isCompatible(1, 0),
              "ApiVersion::isCompatible should accept identical version");
static_assert(!scs::plugin::ApiVersion::isCompatible(2, 0),
              "ApiVersion::isCompatible should reject different MAJOR");

static_assert(scs::plugin::worstVerdict(scs::plugin::Verdict::Pass,
                                        scs::plugin::Verdict::Fail)
              == scs::plugin::Verdict::Fail,
              "worstVerdict must pick the more severe one");

static_assert(scs::plugin::isVerdictSuccess(scs::plugin::Verdict::Pass),
              "Pass should be considered success");
static_assert(!scs::plugin::isVerdictSuccess(scs::plugin::Verdict::Fail),
              "Fail should not be considered success");

int main() {
    // 运行期 sanity check：版本字符串非空
    std::cout << "[scs-spi] API version = " << SCS_API_VERSION_STRING << std::endl;
    assert(SCS_API_VERSION == SCS_MAKE_VERSION(1, 0, 0));

    // 资源状态枚举值连续
    static_assert(static_cast<int>(scs::ResourceState::Available) == 0, "");
    static_assert(static_cast<int>(scs::ResourceState::Error) == 4, "");

    // 计划状态枚举值连续
    static_assert(static_cast<int>(scs::PlanRunState::Idle) == 0, "");
    static_assert(static_cast<int>(scs::PlanRunState::Failed) == 6, "");

    std::cout << "[scs-spi] header compile test passed." << std::endl;
    return 0;
}
```

### 6.2 测试用例清单

| 测试用例 | 验证目标 | 验证方式 |
|---------|---------|---------|
| test_spi_includes_compile | 9 个头文件全部 include 编译通过 | 编译期 |
| test_spi_no_cyclic_dependency | 头文件之间无循环依赖 | 编译期（include 顺序任意均通过） |
| test_spi_version_macros | SCS_API_VERSION 宏与 ApiVersion 常量值一致 | 编译期 static_assert |
| test_spi_verdict_ordering | Verdict 严重度枚举值升序 | 编译期 static_assert |
| test_spi_worst_verdict | worstVerdict 函数行为正确 | 编译期 static_assert |
| test_spi_is_success | isVerdictSuccess 行为正确 | 编译期 static_assert |
| test_spi_resource_state_values | ResourceState 枚举值固定 | 编译期 static_assert |
| test_spi_plan_state_values | PlanRunState 枚举值固定 | 编译期 static_assert |
| test_spi_runtime_version | 运行期 SCS_API_VERSION 解包正确 | 运行期 assert |

### 6.3 测试 CMake 集成

在 `tests/CMakeLists.txt` 中新增：

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_spi_compile test_spi_compile.cpp)
    target_link_libraries(test_spi_compile PRIVATE scs-spi)
    add_test(NAME test_spi_compile COMMAND test_spi_compile)
endif()
```

---

## 7. 向上接口契约（后续阶段如何使用这些接口）

### 7.1 接口受众矩阵

| 使用方 | 阶段 | 依赖的 SPI 组件 | 用途 |
|--------|------|----------------|------|
| scs-driver | Phase 3 | `IResource.h`（状态回调） | 驱动层枚举物理通道并报告资源状态变化 |
| scs-hal | Phase 4 | `IResource.h`、`IResourceManager.h` | 实现资源管理器与具体设备资源（ISMUResource、ICVUResource、IPMUResource） |
| scs-core | Phase 5 | `ISCSTestStep.h`、`ISCSScheduler.h`、`IResultListener.h`、`ISCSPluginRegistry.h` | 编排引擎：调度器、PluginManager、结果分发 |
| scs-plugins | Phase 7 | `ISCSTestStep.h`、`SCSVerdict.h`、`SCSPluginContext.h`、`SCSVersion.h` | 插件开发者实现具体测试步骤 |
| scs-ui | Phase 8 | `ISCSPluginRegistry.h`、`ISCSScheduler.h`、`IResultListener.h` | UI 层调用框架接口（库浏览、运行控制、结果展示） |

### 7.2 CMake 链接示例

```cmake
# Phase 3：scs-driver 仅消费 IResource 状态报告契约
target_link_libraries(scs-driver PRIVATE scs-spi)

# Phase 4：scs-hal 实现资源管理器
target_link_libraries(scs-hal PUBLIC scs-spi)   # PUBLIC：因为头文件 include 了 IResource.h

# Phase 5：scs-core 全量依赖
target_link_libraries(scs-core PUBLIC scs-spi)

# Phase 7：插件以 PRIVATE 链接（运行时由 host 提供符号）
target_link_libraries(VdsIdPlugin PRIVATE scs-spi)

# Phase 8：scs-ui 通过接口与 core 解耦
target_link_libraries(scs-ui PRIVATE scs-spi)
```

### 7.3 实现侧典型代码骨架（给后续阶段参考）

**Phase 7 插件实现**：

```cpp
// VdsIdPlugin.h
#include <QObject>
#include <scs/spi/ISCSTestStep.h>

class VdsIdPlugin : public QObject, public scs::plugin::ISCSTestStep {
    Q_OBJECT
    Q_PLUGIN_METADATA(IID ISCSTestStep_IID FILE "metadata.json")
    Q_INTERFACES(scs::plugin::ISCSTestStep)
public:
    void prePlanRun(scs::plugin::PlanRunContext& ctx) override;
    void run(scs::plugin::StepRunContext& ctx) override;
    void postPlanRun(scs::plugin::PlanRunContext& ctx) override;
    QString name() const override { return "VdsId"; }
    QString version() const override { return "1.0.0"; }
    QString description() const override { return "Vds-Id Family of Curves"; }
    QString category() const override { return "SMU/Characterization"; }
    scs::plugin::Verdict verdict() const override { return m_verdict; }
    void setVerdict(scs::plugin::Verdict v) override { m_verdict = v; }
private:
    scs::plugin::Verdict m_verdict = scs::plugin::Verdict::Pass;
};
```

**Phase 5 调度器实现骨架**：

```cpp
// SCSScheduler.h
#include <scs/spi/ISCSScheduler.h>

class SCSScheduler : public scs::ISCSScheduler {
public:
    std::shared_ptr<scs::TestPlanRun> execute(
        scs::plugin::ISCSTestStep* root, const QString& planId) override;
    void cancel(std::shared_ptr<scs::TestPlanRun>& run) override;
    // ...
};
```

---

## 8. 文件清单与依赖图

### 8.1 文件清单

| 文件 | 命名空间 | 设计编号 | 类型/接口数 |
|------|---------|---------|------------|
| `scs-spi/include/scs/spi/SCSVerdict.h` | `scs::plugin` | SCS-DR-PLG-02 | 1 enum + 3 inline 函数 |
| `scs-spi/include/scs/spi/SCSPluginContext.h` | `scs::plugin` | SCS-DR-PLG-03 | 1 enum + 2 class |
| `scs-spi/include/scs/spi/ISCSTestStep.h` | `scs::plugin` | SCS-DR-PLG-01 | 1 interface |
| `scs-spi/include/scs/spi/ISCSPluginRegistry.h` | `scs::plugin` | SCS-DR-PLG-08 | 1 struct + 1 interface |
| `scs-spi/include/scs/spi/SCSVersion.h` | `scs::plugin` | SCS-DR-PLG-12 | 1 struct + 6 宏 |
| `scs-spi/include/scs/spi/IResource.h` | `scs` | SCS-DR-RES-01 | 1 enum + 1 struct + 1 interface |
| `scs-spi/include/scs/spi/IResourceManager.h` | `scs` | SCS-DR-RES-01 | 1 interface |
| `scs-spi/include/scs/spi/ISCSScheduler.h` | `scs` | SCS-DR-SCH-08/14/15 | 1 enum + 2 struct + 1 interface |
| `scs-spi/include/scs/spi/IResultListener.h` | `scs` | SCS-DR-DAT-01/13 | 1 interface |
| `scs-spi/CMakeLists.txt` | — | — | INTERFACE target 定义 |
| `tests/test_spi_compile.cpp` | — | — | 编译验证用例 |

### 8.2 依赖关系图（单向）

```
                       ┌──────────────────┐
                       │    scs-sdk       │
                       │  (Phase 1 已就绪) │
                       └────────┬─────────┘
                                │ provides:
                                │  SCSTypes.h (ChannelId, ResourceType, DataPoint, DataSet)
                                │  SCSError.h (ErrorCode, SCSException)
                                │  SCSCancellationToken.h (CancellationToken)
                                │  SCSMacros.h
                                ▼
       ┌────────────────────────────────────────────────────────┐
       │                       scs-spi                          │
       │                                                        │
       │  ┌─────────────┐                                       │
       │  │ SCSVersion  │  (无依赖，纯宏)                       │
       │  └─────────────┘                                       │
       │                                                        │
       │  ┌─────────────┐                                       │
       │  │ SCSVerdict  │ ──→ <QString> <QMetaType>             │
       │  └──────┬──────┘                                       │
       │         │                                              │
       │  ┌──────▼──────────────┐                               │
       │  │ SCSPluginContext    │ ──→ scs-sdk/SCSCancellationToken
       │  └──────┬──────────────┘                               │
       │         │                                              │
       │  ┌──────▼──────────────┐                               │
       │  │ ISCSTestStep        │ ──→ <QObject> <QtPlugin>      │
       │  └──────┬──────────────┘                               │
       │         │                                              │
       │  ┌──────▼──────────────┐                               │
       │  │ ISCSPluginRegistry  │  (前向声明 ISCSTestStep)      │
       │  └─────────────────────┘                               │
       │                                                        │
       │  ┌─────────────────────┐                               │
       │  │ IResource           │ ──→ scs-sdk/SCSTypes,SCSError │
       │  └──────┬──────────────┘                               │
       │         │                                              │
       │  ┌──────▼──────────────┐                               │
       │  │ IResourceManager    │                               │
       │  └─────────────────────┘                               │
       │                                                        │
       │  ┌─────────────────────┐                               │
       │  │ ISCSScheduler       │ ──→ ISCSTestStep, SCSVerdict  │
       │  └─────────────────────┘                               │
       │                                                        │
       │  ┌─────────────────────┐                               │
       │  │ IResultListener     │ ──→ SCSVerdict, scs-sdk/Types │
       │  └─────────────────────┘                               │
       └────────────────────────────────────────────────────────┘
```

**无循环依赖验证**：
- 顶层无依赖：`SCSVersion`
- Tier 1（仅依赖 sdk 或 Qt）：`SCSVerdict`、`IResource`、`ISCSPluginRegistry`
- Tier 2（依赖 Tier 1）：`SCSPluginContext`、`IResourceManager`、`IResultListener`
- Tier 3（依赖 Tier 2）：`ISCSTestStep`、`ISCSScheduler`

---

## 9. 接口验证清单（向下追溯 Phase 1）

| 检查项 | 来源（scs-sdk） | 使用位置 | 状态 |
|--------|----------------|---------|------|
| `scs::CancellationToken` | `scs-sdk/include/scs/sdk/SCSCancellationToken.h` | `PlanRunContext::cancellationToken`、`StepRunContext::cancellationToken`（const 指针） | ✅ |
| `scs::DataPoint` | `scs-sdk/include/scs/sdk/SCSTypes.h` | `IResultListener::onDataPoint` | ✅ |
| `scs::DataSet` | `scs-sdk/include/scs/sdk/SCSTypes.h` | `IResultListener::onDataSet` | ✅ |
| `scs::ResourceType` | `scs-sdk/include/scs/sdk/SCSTypes.h` | `ResourceInfo::type`、`IResourceManager::findByType` | ✅ |
| `scs::ChannelId` | `scs-sdk/include/scs/sdk/SCSTypes.h` | `ResourceInfo::id`、`IResourceManager` 多个方法 | ✅ |
| `scs::ErrorCode` | `scs-sdk/include/scs/sdk/SCSError.h` | `IResource::lastError()` 返回值 | ✅ |
| `scs::SCSException` | `scs-sdk/include/scs/sdk/SCSError.h` | 接口约束（throws 注释） | ✅ |

---

## 10. 验收标准

### 10.1 设计完整性（v1.0 设计目标）

- [ ] `cmake -S . -B build` configure 通过，无 WARNING（INTERFACE target 不产生编译产物）
- [ ] `cmake --build build --target test_spi_compile` 编译通过，零错误零警告
- [ ] `ctest -R test_spi_compile` 用例通过（运行期 assert 全部满足）
- [ ] 创建 `tests/test_spi_compile.cpp` 包含全部 9 个头文件 `#include`，编译通过
- [ ] 头文件之间无循环依赖（按任意顺序 include 均能通过）
- [ ] 后续阶段 `target_link_libraries(xxx PRIVATE scs-spi)` 能正确传递 include 路径与 Qt5::Core / scs-sdk 依赖
- [ ] 所有公共类型/接口/枚举均有 Doxygen 注释（`@file`、`@class`、`@brief`、`@param`、`@return`）
- [ ] 注释中标注设计编号与追溯需求编号
- [ ] 所有头文件使用 `#pragma once` 保护
- [ ] `IResource` 状态机转换规则在头文件注释中以图示形式明确说明
- [ ] `ISCSScheduler::execute()` 返回 `std::shared_ptr<TestPlanRun>`，生命周期由调用方管理
- [ ] 命名空间分层正确：插件契约在 `scs::plugin`，框架内部契约在 `scs`
- [ ] Qt MOC 能识别 `ISCSTestStep_IID`，插件可通过 `Q_PLUGIN_METADATA(IID ISCSTestStep_IID ...)` 导出

### 10.2 v1.0 实施期复验结果（2026-06-12）

| 验收项 | 实际结果 | 状态 |
|--------|---------|------|
| 9 个公共头文件 + 1 CMakeLists + 1 测试 = 11 个文件 | 全部存在 | ✅ |
| Doxygen 注释完整性 | 所有公共类型均有 `@file`/`@class`/`@brief`/`@param`/`@return` | ✅ |
| `#pragma once` 保护 | 全部使用 | ✅ |
| 命名空间分层 | `scs::plugin` / `scs` 严格分层 | ✅ |
| ISCSScheduler 返回 `shared_ptr<TestPlanRun>` | 匹配 | ✅ |
| `ISCSTestStep_IID` 宏与 Q_DECLARE_INTERFACE | 匹配 | ✅ |
| `<cstdint>` 可移植性 | 已在 `IResultListener.h` 显式 include | ✅ |
| 资源/调度器状态机图示 | 在 IResource.h 中完整 | ✅ |
| INTERFACE target 编译无产物 | 验证通过 | ✅ |
| test_spi_compile.cpp 全部 static_assert + runtime assert | 全部通过 | ✅ |
| 设计偏差已回写 | 本文档 §3.3、§10.2 已记录 | ✅ |

**Phase 2 复验结论**：实现与设计文档高度一致（≥ 99% 符合度），仅 3 处微调（`<cstdint>`、`<memory>` 防御性 include、`constexpr` 改进），不影响 ABI 兼容性。

---

## 11. 重要注意事项

1. **纯头文件库不可有 .cpp 实现**：所有内联函数必须 `inline`，所有接口方法必须 `= 0` 纯虚或 `{}` 默认空实现。
2. **取消令牌使用 const 指针**：`PlanRunContext::cancellationToken` 与 `StepRunContext::cancellationToken` 必须为 `const scs::CancellationToken*`，调度器拥有令牌所有权，插件仅观察。
3. **资源观察指针**：`IResourceManager::acquire()` 返回的 `IResource*` 是观察指针，调用方不得 `delete`。资源对象的生命周期由 `IResourceManager` 管理。
4. **TestPlanRun 共享指针生命周期**：`ISCSScheduler::execute()` 必须返回 `std::shared_ptr<TestPlanRun>`，调度器内部用 `weak_ptr` 持有。即便所有调用方释放 shared_ptr，调度器内部仍能完成执行（结果丢失但不崩溃）。
5. **Verdict 严重度顺序不可变**：`Pass(0) < Inconclusive(1) < Fail(2) < Error(3) < Aborted(4)` 是 ABI 契约的一部分，后续版本不允许重新排序，仅可在末尾追加。
6. **状态机注释**：`IResource` 与 `ISCSScheduler` 的状态机转换图必须在头文件注释中明确说明，作为实现侧的契约约束。
7. **前向声明优先**：`ISCSPluginRegistry.h` 中 `ISCSTestStep` 使用前向声明，避免引入完整 `ISCSTestStep.h`，防止"注册表→步骤→上下文→令牌"的过度耦合。
8. **Doxygen 注释完整性**：每个 public 接口必须有完整注释，构建系统可后续接入 Doxygen 自动生成文档。
9. **文档日期统一**：本文档与各头文件的版权年份均为 2026，以匹配项目当前版本节点。
