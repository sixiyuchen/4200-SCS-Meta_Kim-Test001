# Phase 6: scs-app 应用集成层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-006 |
| 阶段 | Phase 6 / Task 20 |
| 本阶段新增设计编号 | SCS-DR-APP-01 ~ SCS-DR-APP-04 |
| 追溯（已固化）设计编号 | SCS-DR-ARC-01（五层架构 Layer 5 落地）、SCS-DR-ARC-02（单向依赖验证）、SCS-DR-ARC-03（进程内插件装配点）、SCS-DR-PLG-08（ISCSPluginRegistry 接口规约）、SCS-DR-RES-01（IResourceManager 装配）、SCS-DR-DRV-04（PXIeBusFactory 调用） |
| 前置阶段 | Phase 1（scs-sdk）、Phase 2（scs-spi）、Phase 3（scs-driver）、Phase 4（scs-hal）、Phase 5（scs-core） |
| 追溯需求 | SCS-NFR-22（模块化架构）、SCS-NFR-23（插件式硬件驱动）、SCS-FR-RES-02、SCS-FR-RES-03、SCS-FR-LIB-01、SCS-FR-LIB-02、SCS-FR-RUN-01 |
| 版本 | v1.1 |
| 日期 | 2026-06-12 |

---

## 1. 阶段目标

在 Phase 1~5 五个底层模块（scs-sdk / scs-spi / scs-driver / scs-hal / scs-core）已分别构建为静态库的基础上，建立 SCS 平台的 **应用集成层（Layer 5，scs-app）**，作为连接 Layer 1-4 的"装配车间"。本阶段目标是：

- 实现 **服务注册表** `ServiceRegistry`：以 Service Locator 模式集中持有各层单例（IPXIeBus、IResourceManager、ISCSScheduler、ISCSPluginRegistry）的访问入口；
- 实现 **插件注册表** `PluginManager`（继承 `scs::plugin::ISCSPluginRegistry`）：MVP 阶段采用编译期手动注册模式，并预留 `scanDirectory()` 扩展点供 Phase 7 动态加载；
- 实现 **应用上下文** `ApplicationContext`：以 Meyer's 单例形式按序组装各层实例，并在销毁时逆序释放；
- 实现 **应用引导器** `Bootstrap`：作为静态工具类对外提供 `initialize()` / `shutdown()` 入口，封装 try-catch 错误处理与降级策略；
- scs-app 编译为 **静态库**，与下层模块保持一致；
- **不包含** `main.cpp`，可执行入口由后续 Phase 8 UI 层提供。

**MVP 约束**：

- 新增源码文件 ≤ 9 个（4 头文件 + 4 实现文件 + 1 个 CMakeLists.txt），并修改根 `CMakeLists.txt`；
- 仅依赖 Qt5::Core（无 GUI / Widgets / Concurrent）；
- 命名空间统一为 `scs::app`；
- 头文件目录使用 `include/scs/app/`，与其他模块（scs::core、scs::hal、scs::driver）路径风格一致；
- 不引入第三方依赖（除已有的 Qt5）。

---

## 2. 架构位置与上下游关系

### 2.1 五层架构定位

```
┌─────────────────────────────────────────────────────────┐
│ Layer 6: scs-ui（Phase 8 实现）                          │  ← 通过 ServiceRegistry 获取所有单例
│   QApplication / MainWindow / 用户交互                    │
└─────────────────────────────────────────────────────────┘
                          ↕  ServiceRegistry::instance()
┌─────────────────────────────────────────────────────────┐
│ Layer 5: scs-app  ← 本阶段                               │
│   ServiceRegistry      （Service Locator）               │
│   PluginManager        （ISCSPluginRegistry 实现）       │
│   ApplicationContext   （单例组装与生命周期管理）         │
│   Bootstrap            （初始化/关闭入口工具类）          │
└─────────────────────────────────────────────────────────┘
                          ↕  各层接口（公开 API）
┌─────────────────────────────────────────────────────────┐
│ Layer 4: scs-core      DefaultScheduler                  │
│ Layer 2: scs-hal       ResourceManagerImpl               │
│ Layer 1: scs-driver    PXIeBusFactory / IPXIeBus         │
│ Layer 0: scs-sdk       CancellationToken / Log / Error   │
│         scs-spi        所有接口规范                       │
└─────────────────────────────────────────────────────────┘
```

### 2.2 与前后阶段的关系

| 维度 | 关联模块 | 接口/类型 | 说明 |
|------|---------|----------|------|
| 向下依赖 | scs-sdk（Phase 1） | `SCS_LOG_*`、`SCSException`、`ErrorCode` | 日志与异常 |
| 向下依赖 | scs-spi（Phase 2） | `IResourceManager`、`ISCSScheduler`、`ISCSPluginRegistry`、`PluginInfo`、`ISCSTestStep` | 接口规范，PluginManager 实现侧 |
| 向下依赖 | scs-driver（Phase 3） | `IPXIeBus`、`PXIeBusFactory::create()` | 总线工厂 |
| 向下依赖 | scs-hal（Phase 4） | `ResourceManagerImpl` | 资源管理器具体实现 |
| 向下依赖 | scs-core（Phase 5） | `DefaultScheduler` | 调度器具体实现 |
| 横向依赖 | Qt5::Core | `QString`、`QMutex`、`QList` | 基础容器 |
| 向上被依赖 | scs-ui（Phase 8） | `Bootstrap::initialize()`、`ServiceRegistry::instance()` | 启动入口与服务获取 |
| 显式不依赖 | Qt5::Gui / Qt5::Widgets | — | scs-app 不持有任何 UI |
| 显式不依赖 | scs-plugins（Phase 7） | — | 由 PluginManager 反向被插件注册（编译期手动注册或后续动态加载） |

> **关键约束**：scs-app 链接顺序为 `scs-sdk + scs-spi + scs-driver + scs-hal + scs-core + Qt5::Core`。禁止 scs-app 头文件中出现 `#include <QtWidgets/...>` 或 `#include <QtGui/...>`。

---

## 3. 目录结构与文件清单

### 3.1 MVP 阶段文件规划（共 9 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                              # ← 修改（新增 add_subdirectory(scs-app)）
└── scs-app/
    ├── CMakeLists.txt                          # 1. 构建脚本
    ├── include/scs/app/
    │   ├── ServiceRegistry.h                   # 2. 服务注册表（Service Locator）
    │   ├── PluginManager.h                     # 3. 插件注册表实现
    │   ├── ApplicationContext.h                # 4. 应用上下文（生命周期管理）
    │   └── Bootstrap.h                         # 5. 引导器（静态入口）
    └── src/
        ├── ServiceRegistry.cpp                 # 6. ServiceRegistry 实现
        ├── PluginManager.cpp                   # 7. PluginManager 实现
        ├── ApplicationContext.cpp              # 8. ApplicationContext 实现
        └── Bootstrap.cpp                       # 9. Bootstrap 实现
```

**文件总数**：9 个新源文件 + 1 个根 CMake 修改 = 10 项变更。

### 3.2 命名约定

| 维度 | 约定 |
|------|------|
| 命名空间 | `scs::app`（与 `scs::core`、`scs::hal`、`scs::driver` 风格一致） |
| 公共头文件目录 | `scs-app/include/scs/app/` |
| 头文件 include 形式 | `#include <scs/app/Bootstrap.h>` |
| 类名 | UpperCamelCase；私有成员 `m_` 前缀 |
| 文件名 | 与类名一一对应 |

---

## 4. 依赖关系

### 4.1 编译依赖链

```
scs-app
  ├── PUBLIC:  scs-spi    (传递 scs-sdk + Qt5::Core)
  ├── PUBLIC:  Qt5::Core  (QList / QString / QMutex)
  ├── PRIVATE: scs-driver (PXIeBusFactory)
  ├── PRIVATE: scs-hal    (ResourceManagerImpl)
  └── PRIVATE: scs-core   (DefaultScheduler)
```

> **链接策略**：scs-app 公开头文件仅暴露 `ISCSPluginRegistry` 等 SPI 接口（继承自 scs-spi），具体实现头（`ResourceManagerImpl.h`、`DefaultScheduler.h`、`PXIeBusFactory.h`）只在 .cpp 中 include，因此 scs-driver/scs-hal/scs-core 作为 PRIVATE 依赖即可。

### 4.2 命名空间规范

| 层次 | 命名空间 | 说明 |
|------|---------|------|
| 公共接口 | `scs::app` | ServiceRegistry、PluginManager、ApplicationContext、Bootstrap |
| 跨模块引用 | `scs::driver::IPXIeBus`、`scs::hal::ResourceManagerImpl`、`scs::core::DefaultScheduler` | 各层具体类型 |

### 4.3 层内依赖（无循环）

```
Tier 0：ServiceRegistry.h     （仅依赖 scs-spi 接口）
Tier 1：PluginManager.h       （依赖 scs-spi/ISCSPluginRegistry.h）
Tier 2：ApplicationContext.h  （依赖 ServiceRegistry + PluginManager + scs-spi 接口）
Tier 3：Bootstrap.h           （依赖 ApplicationContext）
```

### 4.4 禁止反向依赖

```
❌ scs-app 不得被 scs-core / scs-hal / scs-driver / scs-spi / scs-sdk 依赖
❌ scs-app 不得依赖 scs-ui / scs-plugins
❌ scs-app 不得依赖 Qt5::Gui / Qt5::Widgets
```

---

## 5. 详细接口设计（完整可编译代码）

### 5.1 ServiceRegistry.h — 服务注册表

**设计编号**：SCS-DR-APP-03（Service Locator 模式）
**追溯设计**：SCS-DR-ARC-03（进程内插件装配点）  
**命名空间**：`scs::app`  
**追溯需求**：[SCS-NFR-22] 模块化架构

#### 5.1.1 #include 依赖

```
scs-app/include/scs/app/ServiceRegistry.h
  └─→ <scs/spi/IResourceManager.h>
  └─→ <scs/spi/ISCSScheduler.h>
  └─→ <scs/spi/ISCSPluginRegistry.h>
```

> 注意：`IPXIeBus.h` 位于 `scs-driver/include/scs/driver/`，由于工厂返回 `unique_ptr<IPXIeBus>` 在 ApplicationContext 中持有，因此 ServiceRegistry 头文件需要 include `<scs/driver/IPXIeBus.h>` 以暴露指针类型。

#### 5.1.2 完整代码

```cpp
/**
 * @file ServiceRegistry.h
 * @brief 服务注册表（Service Locator）— 集中持有各层单例的访问入口
 *
 * 设计编号: SCS-DR-APP-03 (Service Locator 模式)
 * 追溯设计: SCS-DR-ARC-03 (进程内插件装配点)
 * 追溯需求: [SCS-NFR-22] 模块化架构
 *
 * ServiceRegistry 是 scs-app 在初始化阶段填充、运行期只读访问的全局服务表。
 * 它本身不负责单例的生命周期（由 ApplicationContext 持有 unique_ptr 拥有），
 * 仅作为"地址簿"提供 raw 指针获取。
 *
 * 线程安全：
 *   - 注册（registerXxx）只在 ApplicationContext::initialize() 期间发生（单线程）
 *   - 获取（busPtr/resourceManager/...）在运行期为只读，无需加锁
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/IResourceManager.h>
#include <scs/spi/ISCSScheduler.h>
#include <scs/spi/ISCSPluginRegistry.h>
#include <scs/driver/IPXIeBus.h>

namespace scs::app {

/**
 * @class ServiceRegistry
 * @brief Meyer's 单例 — 集中暴露各层服务接口指针
 *
 * 使用约束：
 *   1. 注册阶段：ApplicationContext::initialize() 按顺序调用 registerXxx()
 *   2. 运行阶段：UI / 测试 / 插件通过 instance().xxxXxx() 获取服务
 *   3. 销毁阶段：ApplicationContext::shutdown() 调用 reset() 清空
 *
 * 不持有所有权——返回的 raw 指针所指对象的生命周期由 ApplicationContext 管理。
 */
class ServiceRegistry {
public:
    /**
     * @brief 获取全局唯一实例（Meyer's 单例）
     */
    static ServiceRegistry& instance();

    // ─── 注册接口（仅在初始化阶段调用）────────────────────────

    /// 注册 PXIe 总线指针（不接管所有权）
    void registerBus(scs::driver::IPXIeBus* bus);

    /// 注册资源管理器（不接管所有权）
    void registerResourceManager(scs::IResourceManager* mgr);

    /// 注册调度器（不接管所有权）
    void registerScheduler(scs::ISCSScheduler* scheduler);

    /// 注册插件注册表（不接管所有权）
    void registerPluginRegistry(scs::plugin::ISCSPluginRegistry* registry);

    // ─── 查询接口（运行期只读）─────────────────────────────────

    /// 返回 PXIe 总线；未注册时返回 nullptr
    scs::driver::IPXIeBus* bus() const;

    /// 返回资源管理器；未注册时返回 nullptr
    scs::IResourceManager* resourceManager() const;

    /// 返回调度器；未注册时返回 nullptr
    scs::ISCSScheduler* scheduler() const;

    /// 返回插件注册表；未注册时返回 nullptr
    scs::plugin::ISCSPluginRegistry* pluginRegistry() const;

    /**
     * @brief 重置所有指针为 nullptr（仅在 shutdown 时调用）
     */
    void reset();

private:
    ServiceRegistry() = default;
    ~ServiceRegistry() = default;
    ServiceRegistry(const ServiceRegistry&) = delete;
    ServiceRegistry& operator=(const ServiceRegistry&) = delete;

private:
    scs::driver::IPXIeBus*               m_bus            = nullptr;
    scs::IResourceManager*               m_resourceMgr    = nullptr;
    scs::ISCSScheduler*                  m_scheduler      = nullptr;
    scs::plugin::ISCSPluginRegistry*     m_pluginRegistry = nullptr;
};

} // namespace scs::app
```

### 5.2 ServiceRegistry.cpp

```cpp
/**
 * @file ServiceRegistry.cpp
 * @brief ServiceRegistry 的实现
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/app/ServiceRegistry.h>

namespace scs::app {

ServiceRegistry& ServiceRegistry::instance() {
    static ServiceRegistry s_instance;
    return s_instance;
}

void ServiceRegistry::registerBus(scs::driver::IPXIeBus* bus) {
    m_bus = bus;
}

void ServiceRegistry::registerResourceManager(scs::IResourceManager* mgr) {
    m_resourceMgr = mgr;
}

void ServiceRegistry::registerScheduler(scs::ISCSScheduler* scheduler) {
    m_scheduler = scheduler;
}

void ServiceRegistry::registerPluginRegistry(scs::plugin::ISCSPluginRegistry* registry) {
    m_pluginRegistry = registry;
}

scs::driver::IPXIeBus* ServiceRegistry::bus() const {
    return m_bus;
}

scs::IResourceManager* ServiceRegistry::resourceManager() const {
    return m_resourceMgr;
}

scs::ISCSScheduler* ServiceRegistry::scheduler() const {
    return m_scheduler;
}

scs::plugin::ISCSPluginRegistry* ServiceRegistry::pluginRegistry() const {
    return m_pluginRegistry;
}

void ServiceRegistry::reset() {
    m_bus            = nullptr;
    m_resourceMgr    = nullptr;
    m_scheduler      = nullptr;
    m_pluginRegistry = nullptr;
}

} // namespace scs::app
```

---

### 5.3 PluginManager.h — 插件管理器（ISCSPluginRegistry 实现）

**设计编号**：SCS-DR-APP-04（PluginManager MVP 编译期注册）
**追溯设计**：SCS-DR-PLG-08（ISCSPluginRegistry 接口规约）  
**命名空间**：`scs::app`  
**追溯需求**：[SCS-FR-LIB-01]、[SCS-FR-LIB-02]、[SCS-NFR-23]

#### 5.3.1 #include 依赖

```
scs-app/include/scs/app/PluginManager.h
  └─→ <scs/spi/ISCSPluginRegistry.h>     （继承）
  └─→ <scs/spi/ISCSTestStep.h>           （createInstance 返回类型）
  └─→ <QtCore/QHash>
  └─→ <QtCore/QMutex>
  └─→ <functional>
```

#### 5.3.2 完整代码

```cpp
/**
 * @file PluginManager.h
 * @brief PluginManager — ISCSPluginRegistry 的具体实现
 *
 * 设计编号: SCS-DR-APP-04 (PluginManager MVP 编译期注册)
 * 追溯设计: SCS-DR-PLG-08 (ISCSPluginRegistry 接口规约)
 * 追溯需求: [SCS-FR-LIB-01] 库类型定义
 *           [SCS-FR-LIB-02] 库类型分类浏览
 *           [SCS-NFR-23]    插件式硬件驱动
 *
 * MVP 阶段加载策略：
 *   - 编译期手动注册：通过 registerStep(info, factory) 在应用启动时
 *     由内置插件代码主动登记（无需独立 .so/.dll 文件）
 *   - scanDirectory()：保留接口签名，方法体为空，留待 Phase 7 接入 QPluginLoader
 *
 * 线程安全：
 *   - 注册（registerStep）期间使用互斥锁保护
 *   - 查询（allPlugins / pluginByName / ...）使用同一互斥锁，保证一致性
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/spi/ISCSPluginRegistry.h>
#include <scs/spi/ISCSTestStep.h>

#include <QtCore/QHash>
#include <QtCore/QMutex>

#include <functional>

namespace scs::app {

/**
 * @class PluginManager
 * @brief 插件注册表的应用层实现
 *
 * 实现 scs::plugin::ISCSPluginRegistry 全部 7 个纯虚方法。
 * 由 ApplicationContext 持有，运行期通过 ServiceRegistry 暴露。
 */
class PluginManager : public scs::plugin::ISCSPluginRegistry {
public:
    /// 工厂函数类型：返回堆分配的 ISCSTestStep 实例
    using StepFactory = std::function<scs::plugin::ISCSTestStep*()>;

    PluginManager();
    ~PluginManager() override;

    // ─── ISCSPluginRegistry 接口实现 ─────────────────────────

    QList<scs::plugin::PluginInfo> allPlugins() const override;
    QList<scs::plugin::PluginInfo> pluginsByCategory(
        const QString& categoryPrefix) const override;
    scs::plugin::PluginInfo pluginByName(const QString& name) const override;
    QStringList categories() const override;
    QList<scs::plugin::PluginInfo> failedPlugins() const override;
    int count() const override;
    scs::plugin::ISCSTestStep* createInstance(const QString& name) const override;

    // ─── 注册 / 加载扩展接口（实现侧）────────────────────────

    /**
     * @brief 编译期手动注册一个插件（MVP）
     * @param info     插件元信息（必填字段：name、displayName、version、category）
     * @param factory  工厂函数（返回堆分配的 ISCSTestStep*；调用方拥有所有权）
     * @return 注册是否成功（重复 name 时返回 false）
     */
    bool registerStep(const scs::plugin::PluginInfo& info, StepFactory factory);

    /**
     * @brief 取消一条注册（仅供测试和重启场景使用）
     */
    bool unregisterStep(const QString& name);

    /**
     * @brief 扫描指定目录下的 .so/.dll 插件文件（Phase 7 实现）
     * @param dirPath 插件目录路径
     * @return 本次扫描成功加载的数量；MVP 阶段固定返回 0
     *
     * MVP 占位：方法体为空，仅记录日志后返回 0；
     * Phase 7 将引入 QPluginLoader 实现动态加载。
     */
    int scanDirectory(const QString& dirPath);

    /// 清空所有已注册插件（仅 shutdown / 测试用）
    void clear();

private:
    /// 已成功加载的插件条目
    struct Entry {
        scs::plugin::PluginInfo info;
        StepFactory             factory;
    };

private:
    mutable QMutex                      m_mutex;
    QHash<QString, Entry>               m_plugins;        ///< name → 条目
    QList<scs::plugin::PluginInfo>      m_failedPlugins;  ///< 加载失败列表
};

} // namespace scs::app
```

### 5.4 PluginManager.cpp

```cpp
/**
 * @file PluginManager.cpp
 * @brief PluginManager 实现
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/app/PluginManager.h>
#include <scs/sdk/SCSLog.h>

#include <QtCore/QSet>
#include <QtCore/QStringList>
#include <algorithm>

namespace scs::app {

PluginManager::PluginManager() = default;

PluginManager::~PluginManager() = default;

// ─── ISCSPluginRegistry 接口实现 ─────────────────────────────

QList<scs::plugin::PluginInfo> PluginManager::allPlugins() const {
    QMutexLocker locker(&m_mutex);
    QList<scs::plugin::PluginInfo> result;
    result.reserve(m_plugins.size());
    for (auto it = m_plugins.cbegin(); it != m_plugins.cend(); ++it) {
        result.append(it.value().info);
    }
    // 按 name 升序，输出稳定
    std::sort(result.begin(), result.end(),
              [](const scs::plugin::PluginInfo& a,
                 const scs::plugin::PluginInfo& b) {
                  return a.name < b.name;
              });
    return result;
}

QList<scs::plugin::PluginInfo> PluginManager::pluginsByCategory(
    const QString& categoryPrefix) const
{
    QMutexLocker locker(&m_mutex);
    QList<scs::plugin::PluginInfo> result;
    for (auto it = m_plugins.cbegin(); it != m_plugins.cend(); ++it) {
        const auto& info = it.value().info;
        if (info.category.startsWith(categoryPrefix)) {
            result.append(info);
        }
    }
    std::sort(result.begin(), result.end(),
              [](const scs::plugin::PluginInfo& a,
                 const scs::plugin::PluginInfo& b) {
                  return a.name < b.name;
              });
    return result;
}

scs::plugin::PluginInfo PluginManager::pluginByName(const QString& name) const {
    QMutexLocker locker(&m_mutex);
    auto it = m_plugins.constFind(name);
    if (it == m_plugins.cend()) {
        return {};  // 默认构造的空 PluginInfo（name 为空）
    }
    return it.value().info;
}

QStringList PluginManager::categories() const {
    QMutexLocker locker(&m_mutex);
    QSet<QString> uniq;
    for (auto it = m_plugins.cbegin(); it != m_plugins.cend(); ++it) {
        uniq.insert(it.value().info.category);
    }
    QStringList result = uniq.values();
    result.sort();
    return result;
}

QList<scs::plugin::PluginInfo> PluginManager::failedPlugins() const {
    QMutexLocker locker(&m_mutex);
    return m_failedPlugins;
}

int PluginManager::count() const {
    QMutexLocker locker(&m_mutex);
    return m_plugins.size();
}

scs::plugin::ISCSTestStep* PluginManager::createInstance(const QString& name) const {
    QMutexLocker locker(&m_mutex);
    auto it = m_plugins.constFind(name);
    if (it == m_plugins.cend() || !it.value().factory) {
        return nullptr;
    }
    return it.value().factory();
}

// ─── 扩展接口 ─────────────────────────────────────────────

bool PluginManager::registerStep(
    const scs::plugin::PluginInfo& info, StepFactory factory)
{
    if (info.name.isEmpty() || !factory) {
        SCS_LOG_WARN("PluginManager",
                     "reject invalid registration (empty name or null factory)");
        return false;
    }

    QMutexLocker locker(&m_mutex);
    if (m_plugins.contains(info.name)) {
        SCS_LOG_WARN("PluginManager",
                     "duplicate plugin name: " + info.name.toStdString());
        return false;
    }

    Entry e;
    e.info        = info;
    e.info.loaded = true;
    e.factory     = std::move(factory);
    m_plugins.insert(info.name, std::move(e));

    SCS_LOG_INFO("PluginManager",
                 "registered: " + info.name.toStdString() +
                 " (" + info.category.toStdString() + ") v" +
                 info.version.toStdString());
    return true;
}

bool PluginManager::unregisterStep(const QString& name) {
    QMutexLocker locker(&m_mutex);
    return m_plugins.remove(name) > 0;
}

int PluginManager::scanDirectory(const QString& dirPath) {
    // MVP 阶段：占位实现，留给 Phase 7 接入 QPluginLoader。
    SCS_LOG_INFO("PluginManager",
                 "scanDirectory(" + dirPath.toStdString() +
                 ") skipped (dynamic loading deferred to Phase 7)");
    return 0;
}

void PluginManager::clear() {
    QMutexLocker locker(&m_mutex);
    m_plugins.clear();
    m_failedPlugins.clear();
}

} // namespace scs::app
```

---

### 5.5 ApplicationContext.h — 应用上下文

**设计编号**：SCS-DR-APP-01（应用上下文生命周期）、SCS-DR-APP-02（启动时序入口）
**追溯设计**：SCS-DR-ARC-01（五层架构 Layer 5 落地）、SCS-DR-ARC-02（单向依赖验证）  
**命名空间**：`scs::app`

#### 5.5.1 #include 依赖（头文件）

```
scs-app/include/scs/app/ApplicationContext.h
  └─→ <scs/sdk/SCSError.h>             （ErrorCode）
  └─→ <memory>
```

> 注意：实现侧具体类型（`ResourceManagerImpl`、`DefaultScheduler`、`PluginManager`）在头文件中仅以**前向声明**出现，通过 `unique_ptr` 的不完整类型机制避免传递依赖。它们在 `ApplicationContext.cpp` 中通过 `make_unique` 构造并以具体类型存储（而非接口指针），使析构期可直接调用 `ResourceManagerImpl::shutdown()` 等派生类方法而无需 `dynamic_cast`。ServiceRegistry 中仍以接口指针注册（自动向上转型），上层 UI 仍按接口访问。

#### 5.5.2 完整代码

```cpp
/**
 * @file ApplicationContext.h
 * @brief 应用上下文 — 各层单例的生命周期管理
 *
 * 设计编号: SCS-DR-APP-01 (应用上下文生命周期)
 * 追溯设计: SCS-DR-ARC-01 (五层架构 Layer 5 落地)
 *           SCS-DR-ARC-02 (单向依赖验证)
 * 追溯需求: [SCS-FR-RES-02] 资源枚举与查询
 *           [SCS-FR-RES-03] 资源申请与释放
 *           [SCS-NFR-22]    模块化架构
 *
 * ApplicationContext 持有 Layer 1-4 的全部单例 unique_ptr：
 *   - IPXIeBus            （由 PXIeBusFactory::create() 构造）
 *   - IResourceManager    （由 ResourceManagerImpl 构造）
 *   - ISCSScheduler       （由 DefaultScheduler 构造）
 *   - ISCSPluginRegistry  （由 PluginManager 构造）
 *
 * 生命周期：
 *   - initialize() 按依赖顺序构造、注册到 ServiceRegistry、调用必要的 init
 *   - shutdown() 反向销毁、复位 ServiceRegistry
 *
 * 线程模型：
 *   - initialize() / shutdown() 必须在主线程调用，且互斥
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/sdk/SCSError.h>

#include <memory>

// 前向声明 — 避免在公共头文件中暴露实现头
namespace scs::driver { class IPXIeBus; }
namespace scs::hal    { class ResourceManagerImpl; }
namespace scs::core   { class DefaultScheduler; }

namespace scs::app {

class PluginManager;

/**
 * @class ApplicationContext
 * @brief Meyer's 单例 — 全局唯一的应用上下文
 *
 * 不直接被 UI/插件使用；UI 通过 ServiceRegistry 间接访问。
 * 仅 Bootstrap 直接调用 initialize() / shutdown()。
 */
class ApplicationContext {
public:
    /// 获取全局唯一实例
    static ApplicationContext& instance();

    /**
     * @brief 按序构造各层单例并注册到 ServiceRegistry
     * @return ErrorCode::Success     全部成功
     *         ErrorCode::DriverNotReady    总线 / 资源管理器初始化失败（已降级）
     *         ErrorCode::InternalError     调度器或插件注册表创建失败（致命）
     *
     * 启动顺序：
     *   1. PXIeBusFactory::create() → IPXIeBus
     *   2. ResourceManagerImpl(bus) + initialize() → IResourceManager
     *   3. DefaultScheduler() → ISCSScheduler
     *   4. PluginManager() → ISCSPluginRegistry
     *   5. ServiceRegistry::registerXxx() 全部注册
     *
     * 任一阶段失败时，已构造的单例会被反向释放（析构顺序与构造相反）。
     */
    scs::ErrorCode initialize();

    /**
     * @brief 反向销毁所有单例，复位 ServiceRegistry
     *
     * 析构顺序：PluginManager → DefaultScheduler →
     *           ResourceManagerImpl → IPXIeBus
     * 重复调用幂等。
     */
    void shutdown();

    /// 是否已成功初始化
    bool isInitialized() const;

private:
    ApplicationContext() = default;
    ~ApplicationContext();
    ApplicationContext(const ApplicationContext&) = delete;
    ApplicationContext& operator=(const ApplicationContext&) = delete;

private:
    std::unique_ptr<scs::driver::IPXIeBus>          m_bus;
    std::unique_ptr<scs::hal::ResourceManagerImpl>  m_resourceMgr;   // 具体类型，可直接调用 shutdown()
    std::unique_ptr<scs::core::DefaultScheduler>    m_scheduler;     // 具体类型
    std::unique_ptr<PluginManager>                  m_pluginMgr;     // 具体类型 + 语义命名

    bool m_initialized = false;
};

} // namespace scs::app
```

### 5.6 ApplicationContext.cpp

```cpp
/**
 * @file ApplicationContext.cpp
 * @brief ApplicationContext 实现 — 各层单例组装
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/app/ApplicationContext.h>
#include <scs/app/ServiceRegistry.h>
#include <scs/app/PluginManager.h>

// 各层具体实现头（仅在 .cpp 中可见）
#include <scs/driver/PXIeBusFactory.h>
#include <scs/hal/ResourceManagerImpl.h>
#include <scs/core/DefaultScheduler.h>

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSLog.h>

namespace scs::app {

ApplicationContext& ApplicationContext::instance() {
    static ApplicationContext s_instance;
    return s_instance;
}

ApplicationContext::~ApplicationContext() {
    if (m_initialized) {
        shutdown();
    }
}

bool ApplicationContext::isInitialized() const {
    return m_initialized;
}

scs::ErrorCode ApplicationContext::initialize() {
    if (m_initialized) {
        SCS_LOG_WARN("ApplicationContext", "already initialized");
        return scs::ErrorCode::Success;
    }

    auto& reg = ServiceRegistry::instance();

    // ─── [1] 创建 PXIe 总线 ─────────────────────────────────
    try {
        m_bus = scs::driver::PXIeBusFactory::create();
        if (!m_bus) {
            SCS_LOG_ERROR("ApplicationContext",
                          "PXIeBusFactory::create() returned null");
            // 降级：保持 m_bus 为空，资源管理器构造时按 nullptr 处理
        } else {
            SCS_LOG_INFO("ApplicationContext",
                         "bus backend: " +
                         scs::driver::PXIeBusFactory::currentBackendName().toStdString());
        }
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("ApplicationContext",
                      std::string("bus creation exception: ") + ex.what());
        // 降级，继续
    }

    // ─── [2] 创建并初始化资源管理器 ─────────────────────────
    try {
        m_resourceMgr = std::make_unique<scs::hal::ResourceManagerImpl>(std::move(m_bus));
        scs::ErrorCode ec = m_resourceMgr->initialize();
        if (ec != scs::ErrorCode::Success) {
            SCS_LOG_WARN("ApplicationContext",
                         "ResourceManager init returned ec=" +
                         std::to_string(static_cast<int>(ec)) +
                         " (continuing with empty resource list)");
        }
        reg.registerBus(m_resourceMgr->bus());
        reg.registerResourceManager(m_resourceMgr.get());
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("ApplicationContext",
                      std::string("ResourceManager construction failed: ") + ex.what());
        m_resourceMgr.reset();
        reg.reset();
        return scs::ErrorCode::DriverNotReady;
    }

    // ─── [3] 创建调度器 ─────────────────────────────────────
    try {
        m_scheduler = std::make_unique<scs::core::DefaultScheduler>();
        reg.registerScheduler(m_scheduler.get());
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("ApplicationContext",
                      std::string("Scheduler creation failed: ") + ex.what());
        // 调度器创建失败为致命错误：回滚已构造的资源管理器
        m_resourceMgr.reset();
        reg.reset();
        return scs::ErrorCode::InternalError;
    }

    // ─── [4] 创建插件注册表 ─────────────────────────────────
    try {
        m_pluginMgr = std::make_unique<PluginManager>();
        reg.registerPluginRegistry(m_pluginMgr.get());
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("ApplicationContext",
                      std::string("PluginManager creation failed: ") + ex.what());
        m_scheduler.reset();
        m_resourceMgr.reset();
        reg.reset();
        return scs::ErrorCode::InternalError;
    }

    m_initialized = true;
    SCS_LOG_INFO("ApplicationContext", "initialize() complete");
    return scs::ErrorCode::Success;
}

void ApplicationContext::shutdown() {
    if (!m_initialized && !m_pluginMgr && !m_scheduler && !m_resourceMgr) {
        return;  // 幂等
    }

    SCS_LOG_INFO("ApplicationContext", "shutdown() begin");

    // 反向销毁
    ServiceRegistry::instance().reset();

    m_pluginMgr.reset();
    m_scheduler.reset();

    if (m_resourceMgr) {
        m_resourceMgr->shutdown();
    }
    m_resourceMgr.reset();
    m_bus.reset();  // 通常 m_bus 已转移，仅保险

    m_initialized = false;
    SCS_LOG_INFO("ApplicationContext", "shutdown() complete");
}

} // namespace scs::app
```

---

### 5.7 Bootstrap.h — 引导器

**设计编号**：SCS-DR-APP-02（启动时序入口）
**追溯设计**：SCS-DR-ARC-02（单向依赖验证）  
**命名空间**：`scs::app`

#### 5.7.1 完整代码

```cpp
/**
 * @file Bootstrap.h
 * @brief Bootstrap — 应用启动 / 关闭的对外入口
 *
 * 设计编号: SCS-DR-APP-02 (启动时序入口)
 * 追溯设计: SCS-DR-ARC-02 (单向依赖验证)
 *
 * Bootstrap 是一个静态工具类（不可实例化），封装：
 *   - initialize(): 调用 ApplicationContext::initialize() 并将 ErrorCode 转为 int
 *   - shutdown():   调用 ApplicationContext::shutdown()
 *
 * UI 层（Phase 8）的 main() 应在 QApplication 构造之后立即调用 initialize()，
 * 在 QApplication::exec() 返回之后调用 shutdown()。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

namespace scs::app {

/**
 * @class Bootstrap
 * @brief 应用引导器（仅静态方法，无实例）
 */
class Bootstrap {
public:
    /**
     * @brief 初始化所有底层服务
     * @return 0 = 成功；非 0 = 错误码（与 scs::ErrorCode 整型值一致）
     *
     * 内部实现等价于：
     *   return static_cast<int>(ApplicationContext::instance().initialize());
     */
    static int initialize();

    /**
     * @brief 关闭所有服务并释放资源
     *
     * 等价于：ApplicationContext::instance().shutdown();
     */
    static void shutdown();

    /**
     * @brief 查询是否已初始化
     */
    static bool isInitialized();

private:
    Bootstrap() = delete;
    ~Bootstrap() = delete;
};

} // namespace scs::app
```

### 5.8 Bootstrap.cpp

```cpp
/**
 * @file Bootstrap.cpp
 * @brief Bootstrap 实现
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/app/Bootstrap.h>
#include <scs/app/ApplicationContext.h>

#include <scs/sdk/SCSError.h>
#include <scs/sdk/SCSLog.h>

namespace scs::app {

int Bootstrap::initialize() {
    try {
        scs::ErrorCode ec = ApplicationContext::instance().initialize();
        if (ec != scs::ErrorCode::Success) {
            SCS_LOG_ERROR("Bootstrap",
                          "initialize() failed with ec=" +
                          std::to_string(static_cast<int>(ec)));
        }
        return static_cast<int>(ec);
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("Bootstrap",
                      std::string("uncaught exception during initialize(): ") + ex.what());
        return static_cast<int>(scs::ErrorCode::InternalError);
    } catch (...) {
        SCS_LOG_ERROR("Bootstrap", "unknown exception during initialize()");
        return static_cast<int>(scs::ErrorCode::InternalError);
    }
}

void Bootstrap::shutdown() {
    try {
        ApplicationContext::instance().shutdown();
    } catch (const std::exception& ex) {
        SCS_LOG_ERROR("Bootstrap",
                      std::string("exception during shutdown(): ") + ex.what());
    } catch (...) {
        SCS_LOG_ERROR("Bootstrap", "unknown exception during shutdown()");
    }
}

bool Bootstrap::isInitialized() {
    return ApplicationContext::instance().isInitialized();
}

} // namespace scs::app
```

---

## 6. ISCSPluginRegistry 接口回顾

为确保 `PluginManager` 实现与 SPI 严格对齐，本节摘录 [`ISCSPluginRegistry`](file:///f:/03 - work/01 - code/4200A-SCS/SCS-Platform/scs-spi/include/scs/spi/ISCSPluginRegistry.h) 完整签名（Phase 2 已固化）：

```cpp
namespace scs::plugin {

struct PluginInfo {
    QString     name;            ///< 内部唯一名称
    QString     displayName;     ///< 用户可见显示名
    QString     version;         ///< 版本号
    QString     category;        ///< 分类路径（"SMU/Characterization"）
    QString     description;
    QString     author;
    QString     filePath;        ///< .so/.dll 路径（MVP 留空）
    QJsonObject metaData;        ///< Q_PLUGIN_METADATA 元数据
    bool        loaded = false;
    QString     errorMessage;
};

class ISCSPluginRegistry {
public:
    virtual ~ISCSPluginRegistry() = default;

    virtual QList<PluginInfo> allPlugins() const = 0;
    virtual QList<PluginInfo> pluginsByCategory(const QString& categoryPrefix) const = 0;
    virtual PluginInfo        pluginByName(const QString& name) const = 0;
    virtual QStringList       categories() const = 0;
    virtual QList<PluginInfo> failedPlugins() const = 0;
    virtual int               count() const = 0;
    virtual ISCSTestStep*     createInstance(const QString& name) const = 0;
};

} // namespace scs::plugin
```

`PluginManager` 实现一一对应：

| 接口签名 | 实现状态 | 备注 |
|---------|---------|------|
| `QList<PluginInfo> allPlugins() const` | ✅ | 加锁、按 name 排序输出 |
| `QList<PluginInfo> pluginsByCategory(const QString&) const` | ✅ | 前缀匹配 + 按 name 排序 |
| `PluginInfo pluginByName(const QString&) const` | ✅ | 不存在时返回默认构造 |
| `QStringList categories() const` | ✅ | 去重 + 字典序排序 |
| `QList<PluginInfo> failedPlugins() const` | ✅ | MVP 空列表（无加载失败入口） |
| `int count() const` | ✅ | 已成功条目计数 |
| `ISCSTestStep* createInstance(const QString&) const` | ✅ | 调用工厂；nullptr on miss |

---

## 7. 初始化时序图

### 7.1 Bootstrap → ApplicationContext → 各层

```
[main 线程]                                  [ServiceRegistry]
     │
     ▼
Bootstrap::initialize()
     │
     ├─→ ApplicationContext::instance().initialize()
     │       │
     │       ├─[1]→ scs::driver::PXIeBusFactory::create()
     │       │         └─ unique_ptr<IPXIeBus>  (mock | linux | win-sdk)
     │       │
     │       ├─[2]→ make_unique<ResourceManagerImpl>(std::move(bus))
     │       │         └─ rmImpl->initialize()
     │       │              ├─ bus->open()
     │       │              ├─ bus->discover()
     │       │              └─ createResourcesFromBoards()
     │       │         registerBus(rmImpl->bus()) ───────────────────► m_bus
     │       │         registerResourceManager(rmImpl.get()) ────────► m_resourceMgr
     │       │
     │       ├─[3]→ make_unique<DefaultScheduler>()
     │       │         registerScheduler(...) ────────────────────────► m_scheduler
     │       │
     │       ├─[4]→ make_unique<PluginManager>()
     │       │         registerPluginRegistry(...) ──────────────────► m_pluginMgr
     │       │
     │       └─[5]   m_initialized = true
     │
     └─→ return ErrorCode::Success → 0
```

### 7.2 关闭时序

```
Bootstrap::shutdown()
     │
     └─→ ApplicationContext::shutdown()
            │
            ├─→ ServiceRegistry::reset()              ← 先解除引用
            ├─→ m_pluginMgr.reset()                 ← LIFO 反向销毁
            ├─→ m_scheduler.reset()
            ├─→ m_resourceMgr->shutdown()              ← 释放资源 + bus->close()
            ├─→ m_resourceMgr.reset()
            └─→ m_bus.reset()                         ← 通常已转移，保险一手
```

### 7.3 状态时序（成功路径）

```
state:        Idle ──► BusCreated ──► RmInitialized ──► SchedulerReady ──► Ready
construct:    -        IPXIeBus      IResourceManager   ISCSScheduler     ISCSPluginRegistry
ServiceReg:   empty    +bus          +bus,+rm           +bus,+rm,+sched   全部 4 项
```

### 7.4 状态时序（驱动失败降级路径）

```
state:    Idle ──► BusNull ──► RmInitFailed ──► SchedulerReady ──► Ready(降级)
                  (warn)        (warn,空清单)    (success)         (continue)
```

---

## 8. 错误处理策略

| 阶段 | 异常 / 错误 | 处理策略 | 返回值 |
|------|-----------|---------|--------|
| [1] Bus 创建 | `PXIeBusFactory::create()` 抛异常或返回 nullptr | 记录 ERROR，`m_bus = nullptr`；继续 RM 阶段（RM 接受 null bus 时枚举为空） | 不返回 |
| [2] RM initialize | 返回非 Success | 记录 WARN；保持 RM 实例（资源清单为空） | Success（继续） |
| [2] RM 构造异常 | `bad_alloc` 等 | 记录 ERROR；reset 全部；ServiceRegistry::reset() | `DriverNotReady` |
| [3] Scheduler 创建 | 任何异常 | 记录 ERROR；回滚 RM；`reset()` | `InternalError`（致命） |
| [4] PluginManager 创建 | 任何异常 | 记录 ERROR；回滚 Scheduler+RM；`reset()` | `InternalError`（致命） |
| 顶层 | 未捕获异常（含 `...`） | `Bootstrap::initialize` catch 顶层并返回 `InternalError` | int 错误码 |

**关键不变量**：

1. **失败时 ServiceRegistry 必复位**：避免出现"半初始化"状态，下层调用方看到的 `instance().scheduler()` 要么全部非空（成功），要么全部 nullptr（失败）。
2. **降级与致命的边界**：驱动 / 资源管理失败 = 降级（业务可继续，仅资源池为空）；调度器 / 插件注册表失败 = 致命（业务无意义，应用应退出）。
3. **shutdown 幂等**：可被重复调用而不引发崩溃。

---

## 9. CMakeLists.txt 设计

### 9.1 scs-app/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────────────────
# scs-app: 应用集成层（Layer 5）
# ─────────────────────────────────────────────────────────
# 依赖: scs-sdk + scs-spi + scs-driver + scs-hal + scs-core + Qt5::Core
# 不依赖: Qt5::Gui / Qt5::Widgets / scs-ui / scs-plugins
# ─────────────────────────────────────────────────────────

set(SCS_APP_SOURCES
    src/ServiceRegistry.cpp
    src/PluginManager.cpp
    src/ApplicationContext.cpp
    src/Bootstrap.cpp
)

set(SCS_APP_HEADERS
    include/scs/app/ServiceRegistry.h
    include/scs/app/PluginManager.h
    include/scs/app/ApplicationContext.h
    include/scs/app/Bootstrap.h
)

add_library(scs-app STATIC ${SCS_APP_SOURCES} ${SCS_APP_HEADERS})

target_include_directories(scs-app
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# ─── 链接 ────────────────────────────────────────────────
find_package(Qt5 REQUIRED COMPONENTS Core)

target_link_libraries(scs-app
    PUBLIC
        scs-spi
        Qt5::Core
    PRIVATE
        scs-driver
        scs-hal
        scs-core
)

# ─── 显式禁止反向 / 越权依赖 ─────────────────────────────
get_target_property(_app_links scs-app LINK_LIBRARIES)
if(_app_links)
    foreach(_lib ${_app_links})
        if(_lib MATCHES "scs-ui|scs-plugins|Qt5::Gui|Qt5::Widgets")
            message(FATAL_ERROR "[scs-app] illegal dependency on ${_lib}")
        endif()
    endforeach()
endif()

# ─── 安装 ────────────────────────────────────────────────
install(DIRECTORY include/ DESTINATION include)
install(TARGETS scs-app EXPORT SCSTargets
        ARCHIVE DESTINATION lib)
```

### 9.2 根 CMakeLists.txt 修改

在根 `SCS-Platform/CMakeLists.txt` 的 `add_subdirectory(scs-core)` 之后追加：

```cmake
add_subdirectory(scs-app)
```

构建顺序由 CMake 依赖图自动推导：
`scs-sdk → scs-spi → scs-driver → scs-hal → scs-core → scs-app`。

---

## 10. 与前后层的接口契约

### 10.1 对下层（scs-core / scs-hal / scs-driver / scs-spi / scs-sdk）

scs-app 仅 **使用** 各层的公开 API，不要求下层做任何修改：

| 下层模块 | 使用入口 | 使用方式 |
|---------|---------|---------|
| scs-driver | `PXIeBusFactory::create()`、`PXIeBusFactory::currentBackendName()` | ApplicationContext.cpp 中调用 |
| scs-hal | `ResourceManagerImpl(std::unique_ptr<IPXIeBus>)`、`initialize()`、`shutdown()` | ApplicationContext.cpp 中实例化 |
| scs-core | `DefaultScheduler()`（默认构造） | ApplicationContext.cpp 中实例化 |
| scs-spi | `IResourceManager`、`ISCSScheduler`、`ISCSPluginRegistry`、`PluginInfo`、`ISCSTestStep`、`ErrorCode` | 头文件 include |
| scs-sdk | `SCS_LOG_*`、`SCSException`、`ErrorCode` | 日志与异常 |

### 10.2 对上层（scs-ui / scs-plugins / 测试）

| 调用方 | 暴露 API | 用途 |
|-------|---------|------|
| scs-ui main() | `Bootstrap::initialize()` / `Bootstrap::shutdown()` | 启动 / 关闭 |
| scs-ui MainWindow | `ServiceRegistry::instance().scheduler()` | 启动测试计划 |
| scs-ui ResourceView | `ServiceRegistry::instance().resourceManager()->enumerate()` | 显示资源清单 |
| scs-ui PluginPalette | `ServiceRegistry::instance().pluginRegistry()->categories()` 等 | 库浏览面板 |
| scs-plugins 注册器 | `PluginManager::registerStep(info, factory)` | MVP 编译期手动注册 |
| 测试 | `Bootstrap::initialize()` + `ServiceRegistry::instance().xxx()` | 集成测试 |
| 集成测试 | `PluginManager pm; pm.registerStep(info, factory);` | 直接构造，避免依赖 `dynamic_cast` |

### 10.3 调用契约不变量

1. **必须先 `initialize()` 才能访问 ServiceRegistry**：未初始化时所有 getter 返回 `nullptr`，调用方必须判空。
2. **运行期 ServiceRegistry 只读**：调用 `registerXxx()` / `reset()` 仅限 `ApplicationContext` 内部（虽然访问修饰符为 public，但语义上是私有契约）。
3. **shutdown 幂等性**：UI 层无需检查 `isInitialized()`。
4. **PluginManager 注册时机**：必须在 `initialize()` 之后、`scheduler()->execute()` 调用之前。

---

## 11. 测试策略

### 11.1 测试目录与构建

```
SCS-Platform/tests/
├── test_app_bootstrap.cpp        # ← 新增（Phase 6 测试）
└── CMakeLists.txt                # ← 追加 add_executable
```

### 11.2 test_app_bootstrap.cpp 要点

```cpp
/**
 * @file test_app_bootstrap.cpp
 * @brief Phase 6 集成测试：scs-app 启动 / 关闭流程
 */
#include <scs/app/Bootstrap.h>
#include <scs/app/ServiceRegistry.h>
#include <scs/app/ApplicationContext.h>
#include <scs/app/PluginManager.h>

#include <scs/spi/ISCSTestStep.h>
#include <scs/spi/ISCSPluginRegistry.h>
#include <scs/spi/SCSPluginContext.h>
#include <scs/spi/SCSVerdict.h>
#include <scs/sdk/SCSError.h>

#include <cassert>
#include <iostream>
#include <memory>

using namespace scs;
using namespace scs::app;

// ─────────────────────────────────────────────────────────
// Case 1: initialize() 成功，所有 ServiceRegistry getter 非空
// ─────────────────────────────────────────────────────────
static void test_bootstrap_initialize() {
    int rc = Bootstrap::initialize();
    assert(rc == static_cast<int>(ErrorCode::Success));
    assert(Bootstrap::isInitialized());

    auto& reg = ServiceRegistry::instance();
    assert(reg.bus()             != nullptr);  // mock 后端始终非空
    assert(reg.resourceManager() != nullptr);
    assert(reg.scheduler()       != nullptr);
    assert(reg.pluginRegistry()  != nullptr);

    Bootstrap::shutdown();
    std::cout << "[PASS] test_bootstrap_initialize\n";
}

// ─────────────────────────────────────────────────────────
// Case 2: shutdown 后 ServiceRegistry 全部为 nullptr
// ─────────────────────────────────────────────────────────
static void test_shutdown_clears_registry() {
    Bootstrap::initialize();
    Bootstrap::shutdown();

    auto& reg = ServiceRegistry::instance();
    assert(reg.bus()             == nullptr);
    assert(reg.resourceManager() == nullptr);
    assert(reg.scheduler()       == nullptr);
    assert(reg.pluginRegistry()  == nullptr);
    assert(!Bootstrap::isInitialized());

    std::cout << "[PASS] test_shutdown_clears_registry\n";
}

// ─────────────────────────────────────────────────────────
// Case 3: shutdown 幂等
// ─────────────────────────────────────────────────────────
static void test_shutdown_idempotent() {
    Bootstrap::initialize();
    Bootstrap::shutdown();
    Bootstrap::shutdown();   // 不应崩溃
    std::cout << "[PASS] test_shutdown_idempotent\n";
}

// ─────────────────────────────────────────────────────────
// Case 4: PluginManager 手动注册 + 查询
// ─────────────────────────────────────────────────────────
namespace {

class FakeTestStep : public scs::plugin::ISCSTestStep {
public:
    void prePlanRun(scs::plugin::PlanRunContext& /*ctx*/) override {}
    void run(scs::plugin::StepRunContext& /*ctx*/) override {
        m_verdict = scs::plugin::Verdict::Pass;
    }
    void postPlanRun(scs::plugin::PlanRunContext& /*ctx*/) override {}

    QString name()        const override { return QStringLiteral("fake"); }
    QString version()     const override { return QStringLiteral("1.0.0"); }
    QString description() const override { return QStringLiteral("Fake test step for unit tests"); }
    QString category()    const override { return QStringLiteral("Test/Fake"); }

    scs::plugin::Verdict verdict() const override { return m_verdict; }
    void setVerdict(scs::plugin::Verdict v) override { m_verdict = v; }

private:
    scs::plugin::Verdict m_verdict = scs::plugin::Verdict::Pass;
};

scs::plugin::PluginInfo makeFakeInfo() {
    scs::plugin::PluginInfo info;
    info.name        = QStringLiteral("fake");
    info.displayName = QStringLiteral("Fake Step");
    info.version     = QStringLiteral("1.0.0");
    info.category    = QStringLiteral("Test");
    info.description = QStringLiteral("Fake test step");
    info.author      = QStringLiteral("SCS Team");
    return info;
}

} // namespace

static void test_plugin_register_and_query() {
    // 直接构造 PluginManager 实例进行测试，
    // 避免依赖 ApplicationContext，提高测试隔离度。
    PluginManager pm;

    bool ok = pm.registerStep(makeFakeInfo(),
        []() -> scs::plugin::ISCSTestStep* { return new FakeTestStep(); });
    assert(ok);
    assert(pm.count() == 1);

    // 重复注册应失败
    bool dup = pm.registerStep(makeFakeInfo(),
        []() -> scs::plugin::ISCSTestStep* { return new FakeTestStep(); });
    assert(!dup);

    auto found = pm.pluginByName(QStringLiteral("fake"));
    assert(found.name == QStringLiteral("fake"));
    assert(found.loaded == true);

    auto byCat = pm.pluginsByCategory(QStringLiteral("Test"));
    assert(byCat.size() == 1);

    auto cats = pm.categories();
    assert(cats.contains(QStringLiteral("Test")));

    std::unique_ptr<scs::plugin::ISCSTestStep> step(
        pm.createInstance(QStringLiteral("fake")));
    assert(step != nullptr);
    assert(step->name() == QStringLiteral("fake"));
    assert(step->category() == QStringLiteral("Test/Fake"));

    assert(pm.createInstance(QStringLiteral("nope")) == nullptr);

    std::cout << "[PASS] test_plugin_register_and_query\n";
}

// ─────────────────────────────────────────────────────────
// Case 5: scanDirectory MVP 占位
// ─────────────────────────────────────────────────────────
static void test_scan_directory_stub() {
    PluginManager pm;
    int n = pm.scanDirectory(QStringLiteral("./plugins"));
    assert(n == 0);  // MVP 阶段固定返回 0
    std::cout << "[PASS] test_scan_directory_stub\n";
}

// ─────────────────────────────────────────────────────────
// Case 6: failedPlugins / 空状态
// ─────────────────────────────────────────────────────────
static void test_initial_empty_state() {
    PluginManager pm;
    assert(pm.count() == 0);
    assert(pm.allPlugins().isEmpty());
    assert(pm.failedPlugins().isEmpty());
    assert(pm.categories().isEmpty());
    std::cout << "[PASS] test_initial_empty_state\n";
}

// ─────────────────────────────────────────────────────────
// 测试隔离要点：
//   由于 ServiceRegistry::instance() 与 ApplicationContext::instance()
//   均为 Meyer's 单例，跨用例状态会被污染。每个 ServiceRegistry 用例
//   入口应显式调用 ServiceRegistry::instance().reset()；每个
//   ApplicationContext 用例入口应检查 isInitialized() 并按需先 shutdown()，
//   确保用例独立可重放。
//   PluginManager 相关测试（Case 4/5/6）直接构造局部实例，无此问题。
// ─────────────────────────────────────────────────────────

int main() {
    std::cout << "[scs-app] Phase 6 integration test\n";

    test_bootstrap_initialize();
    test_shutdown_clears_registry();
    test_shutdown_idempotent();
    test_plugin_register_and_query();
    test_scan_directory_stub();
    test_initial_empty_state();

    std::cout << "[scs-app] ALL TESTS PASSED\n";
    return 0;
}
```

### 11.3 tests/CMakeLists.txt 集成

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_app_bootstrap test_app_bootstrap.cpp)
    target_link_libraries(test_app_bootstrap PRIVATE scs-app)
    add_test(NAME test_app_bootstrap COMMAND test_app_bootstrap)
endif()
```

> 注：测试用例直接构造 `PluginManager` 实例进行注册与查询测试，无需 `dynamic_cast`。由于 `PluginManager` 头文件通过 scs-app 的 PUBLIC include 路径暴露，测试侧可直接 `#include <scs/app/PluginManager.h>` 访问。生产侧 UI 层只通过 `ISCSPluginRegistry*` 访问。

---

## 12. 接口验证清单

### 12.1 向下追溯（→ scs-spi / scs-driver / scs-hal / scs-core）

| 检查项 | 来源 | 使用位置 | 状态 |
|--------|------|---------|------|
| `scs::plugin::ISCSPluginRegistry` 7 个纯虚方法实现 | `scs-spi/ISCSPluginRegistry.h` | `PluginManager` | ✅ |
| `scs::plugin::PluginInfo` 字段使用 | `scs-spi/ISCSPluginRegistry.h` | `PluginManager::registerStep` | ✅ |
| `scs::driver::PXIeBusFactory::create()` 签名 | `unique_ptr<IPXIeBus>` | `ApplicationContext::initialize` [1] | ✅ |
| `scs::hal::ResourceManagerImpl(unique_ptr<IPXIeBus>)` | ctor | `ApplicationContext::initialize` [2] | ✅ |
| `scs::hal::ResourceManagerImpl::initialize()` → ErrorCode | 公有方法 | [2] | ✅ |
| `scs::hal::ResourceManagerImpl::shutdown()` | 公有方法 | `ApplicationContext::shutdown` | ✅ |
| `scs::hal::ResourceManagerImpl::bus()` | 诊断方法 | 注册到 ServiceRegistry | ✅ |
| `scs::core::DefaultScheduler()` 默认构造 | ctor | [3] | ✅ |
| `scs::hal::ResourceManagerImpl` 具体类型存储 | `unique_ptr<ResourceManagerImpl>` | `ApplicationContext::m_resourceMgr` | ✅ |
| `scs::core::DefaultScheduler` 具体类型存储 | `unique_ptr<DefaultScheduler>` | `ApplicationContext::m_scheduler` | ✅ |
| `PluginManager` 具体类型存储 | `unique_ptr<PluginManager>` | `ApplicationContext::m_pluginMgr` | ✅ |
| `scs::ErrorCode` 枚举值 Success/DriverNotReady/InternalError | `scs-sdk/SCSError.h` | initialize 返回值 | ✅ |
| `SCS_LOG_INFO/WARN/ERROR` | `scs-sdk/SCSLog.h` | 各 .cpp | ✅ |

### 12.2 向上契约（→ scs-ui Phase 8 / 测试 / 插件）

| 检查项 | 用途 | 提供方式 |
|--------|------|---------|
| `Bootstrap::initialize() / shutdown()` | UI main 入口 | 静态方法 |
| `ServiceRegistry::instance().bus/resourceManager/scheduler/pluginRegistry` | UI 获取服务 | Meyer's 单例 |
| `PluginManager::registerStep` | 插件注册（编译期） | 直接构造 `PluginManager` 实例（无需 `dynamic_cast`） |
| 头文件路径 `<scs/app/...>` | 上层 include | PUBLIC include directories |

### 12.3 编译期不变量

- `PluginManager` 实现 `scs::plugin::ISCSPluginRegistry` 全部 7 个纯虚方法（继承且非抽象）。
- `ServiceRegistry` 是非可拷贝、非可移动的 Meyer's 单例。
- `ApplicationContext` 是非可拷贝、非可移动的 Meyer's 单例。
- `Bootstrap` 不可实例化（构造 / 析构 deleted）。
- scs-app 公共头文件中无任何 `<QtWidgets/...>` / `<QtGui/...>` include。
- scs-app 公共头文件中无任何 `<scs/hal/...>` / `<scs/core/...>` 实现头 include（仅出现在 .cpp 中）。
- scs-app 链接 `Qt5::Core`，不链接 `Qt5::Gui` / `Qt5::Widgets` / `Qt5::Concurrent`。

---

## 13. 依赖关系图

```
                       ┌─────────────────────┐
                       │      scs-sdk        │
                       │  (Phase 1 已就绪)    │
                       │  SCS_LOG_*           │
                       │  SCSException        │
                       │  ErrorCode           │
                       └──────────┬──────────┘
                                  │
                       ┌──────────▼──────────┐
                       │      scs-spi        │
                       │  (Phase 2 已就绪)    │
                       │  IResourceManager    │
                       │  ISCSScheduler       │
                       │  ISCSPluginRegistry  │
                       │  ISCSTestStep        │
                       │  PluginInfo          │
                       └──────────┬──────────┘
            ┌─────────────────────┼─────────────────────┐
            │                     │                     │
   ┌────────▼────────┐   ┌────────▼────────┐   ┌────────▼────────┐
   │   scs-driver    │   │     scs-hal     │   │    scs-core     │
   │ (Phase 3 已就绪) │   │ (Phase 4 已就绪) │   │ (Phase 5 已就绪) │
   │ PXIeBusFactory  │   │ ResourceManager │   │ DefaultScheduler│
   │ IPXIeBus        │   │     Impl        │   │                 │
   └────────┬────────┘   └────────┬────────┘   └────────┬────────┘
            │                     │                     │
            └─────────────────────┼─────────────────────┘
                                  │
                       ┌──────────▼──────────┐
                       │      scs-app        │
                       │  (Phase 6 本阶段)    │
                       │                     │
                       │  include/scs/app/   │
                       │  ┌────────────────┐ │
                       │  │ServiceRegistry │ │
                       │  │PluginManager   │ │
                       │  │AppContext      │ │
                       │  │Bootstrap       │ │
                       │  └────────────────┘ │
                       └──────────┬──────────┘
                                  │
                       ┌──────────▼──────────┐
                       │      scs-ui         │
                       │  (Phase 8 待实现)    │
                       │  QApplication       │
                       │  MainWindow         │
                       └─────────────────────┘
```

**外部依赖**：

- Qt5::Core：`QString`、`QList`、`QHash`、`QSet`、`QMutex`、`QStringList`
- 标准库：`<memory>`、`<functional>`、`<algorithm>`

**禁止依赖**：

- ❌ scs-ui（反向依赖）
- ❌ scs-plugins（反向依赖：插件依赖 scs-app 而非反向）
- ❌ Qt5::Gui、Qt5::Widgets（scs-app 无界面）
- ❌ Qt5::Concurrent（无异步线程逻辑；调度器自身已使用）

---

## 14. 验收标准

- [ ] 创建 `scs-app/` 目录及 9 个新文件，目录结构与 §3 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-app)`，且位于 scs-core 系列子模块（scs-core / scs-core-data）之后、scs-plugins 之前。
- [ ] `cmake -S . -B build` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-app` 编译通过，零错误零警告。
- [ ] `tests/test_app_bootstrap` 编译并 `ctest` 通过（6 个用例全部 PASS）。
- [ ] `scs-app` 仅链接 `scs-spi + Qt5::Core + scs-driver + scs-hal + scs-core`（PRIVATE 三项）。
- [ ] `scs-app` 不链接 `Qt5::Gui` / `Qt5::Widgets` / `scs-ui` / `scs-plugins`（CMake 守卫触发即 FATAL_ERROR）。
- [ ] `PluginManager` 实现 `scs::plugin::ISCSPluginRegistry` 全部 7 个纯虚方法。
- [ ] `ServiceRegistry` 各 getter 在 `Bootstrap::initialize()` 后返回非空指针（mock 后端）。
- [ ] `ServiceRegistry` 各 getter 在 `Bootstrap::shutdown()` 后返回 nullptr。
- [ ] `Bootstrap::shutdown()` 幂等（重复调用不崩溃）。
- [ ] `PluginManager::registerStep` 拒绝重名注册并记录 WARN。
- [ ] `PluginManager::pluginsByCategory` 前缀匹配语义正确（"SMU" 匹配 "SMU/Characterization"）。
- [ ] `PluginManager::categories()` 输出去重 + 字典序排序。
- [ ] `PluginManager::scanDirectory()` MVP 阶段固定返回 0 且记录 INFO 日志。
- [ ] `Bootstrap::initialize()` 顶层 catch 所有异常，统一返回 `int(ErrorCode::InternalError)`。
- [ ] 所有公共类 / 方法包含 Doxygen 注释。
- [ ] 命名空间统一为 `scs::app`。
- [ ] 头文件路径风格为 `include/scs/app/`（不是 `include/scs-app/`）。
- [ ] scs-app 公共头文件中不出现 `<scs/hal/...>` 或 `<scs/core/...>` 实现头 include。

---

## 15. 重要注意事项

1. **代码完整可编译**：本文档中所有代码段（含 .h / .cpp / CMakeLists.txt）可直接复制到 §3 所列文件路径下，无需补充缺失片段。

2. **接口签名精确**：`PluginManager` 的 7 个 override 必须与 `scs-spi/ISCSPluginRegistry.h` 中的纯虚方法签名 **完全一致**（包括 `const`、引用、返回类型）。`PluginInfo` 必须按值返回（不是引用），与 SPI 一致。

3. **Bus 所有权流转**：`PXIeBusFactory::create()` 返回 `unique_ptr<IPXIeBus>`，随后 **整体移动** 进入 `ResourceManagerImpl` 构造函数。`ApplicationContext::m_bus` 在移动后变为空；ServiceRegistry 中保留的 `IPXIeBus*` 通过 `rmImpl->bus()` 取出，由 RM 间接拥有。这一点与 `Phase_4_HAL_Step.md` 中 RM 的所有权模型一致。

4. **不强制要求 PluginManager 出现在头文件**：UI / 插件如需调用 `registerStep`，必须 include `<scs/app/PluginManager.h>` 并直接构造实例或通过 `PluginManager*` 获取。这既保留了"通过 SPI 接口使用注册表"的纯净度，又不损失实现侧的注册能力。ApplicationContext 内部持有 `unique_ptr<PluginManager>` 具体类型，可无需 `dynamic_cast` 直接调用注册方法。

5. **降级策略具体化**：
   - **驱动失败** → `m_bus = nullptr`，RM 接受 null bus 情况下其 `enumerate()` 返回空，调度器仍可运行容器步骤（无资源类步骤）。
   - **资源枚举失败** → 记录 WARN，但 RM 实例仍存活，业务可继续。
   - **调度器 / 插件注册表创建失败** → 致命错误，应用应退出。

6. **shutdown 顺序约定**：先 `ServiceRegistry::reset()` 解除外部引用 → 再反向销毁实例。这避免了"销毁 RM 时 UI 仍持有 ServiceRegistry 中的 RM 指针"的悬空风险（虽然 raw 指针不能控制此情况，但至少 ServiceRegistry 自身的视图是一致的）。

7. **不引入 main.cpp**：scs-app 是 **静态库**，编译产物为 `libscs-app.a`。可执行入口由 Phase 8 scs-ui 提供，调用形式预计为：
   ```cpp
   int main(int argc, char** argv) {
       QApplication app(argc, argv);
       int rc = scs::app::Bootstrap::initialize();
       if (rc != 0) return rc;
       MainWindow w; w.show();
       int code = app.exec();
       scs::app::Bootstrap::shutdown();
       return code;
   }
   ```

8. **MVP 阶段不动态加载 .so/.dll**：`scanDirectory()` 仅记录日志后返回 0。Phase 7 引入 `QPluginLoader` 时，将填充该方法体并向 `m_failedPlugins` 写入加载失败的条目（含 `errorMessage`）。

9. **Qt 严格 C++17 模式兼容性**：`PluginManager` 中 `QHash::insert` 与 `std::move` 配合在 MinGW 7.3 下需注意 `Entry` 满足可移动语义；本设计中 `Entry` 仅含 `PluginInfo` 与 `std::function`，均为可移动构造类型，无需特殊处理。

10. **文档与版本年份**：本文档与各源文件的版权年份均为 2026，与 Phase 1/2/3/4/5 保持一致。

11. **字段类型选用具体类而非接口指针的理由**：ApplicationContext 持有的 `unique_ptr` 成员选用 `ResourceManagerImpl`/`DefaultScheduler`/`PluginManager` 具体类型，而非 `IResourceManager`/`ISCSScheduler`/`ISCSPluginRegistry` 接口指针。因为：
   1. 析构期需调用 `ResourceManagerImpl::shutdown()`、`m_pluginMgr->registerStep()` 等**仅在派生类**暴露的方法，使用接口指针需要 `dynamic_cast`；
   2. 头文件已通过前向声明避免传递依赖；
   3. ServiceRegistry 中仍以接口指针注册（`reg.registerResourceManager(m_resourceMgr.get())` 自动向上转型），上层 UI 仍按接口访问。

12. **scanDirectory 的 Phase 7 演化路径**：MVP 阶段 `PluginManager::scanDirectory()` 仅记录日志后返回 0，不写入 `m_failedPlugins`。Phase 7 接入 `QPluginLoader` 后，应在该方法内部按顺序：(a) 元数据 Schema 校验失败 → 写入 `m_failedPlugins` 并 continue；(b) ABI 不兼容 → 写入 `m_failedPlugins` 并 continue；(c) `instance()` 失败 → 写入 `m_failedPlugins`；(d) 接口 cast 失败 → 卸载并写入 `m_failedPlugins`；(e) 成功 → 调用现有的 `registerStep()` 通路。`m_failedPlugins` 的写入入口集中在 `scanDirectory()` 内，无需改动 `registerStep()`。
