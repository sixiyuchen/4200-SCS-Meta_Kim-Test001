# Phase 9: scs-ui-base UI 基础框架层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-009 |
| 阶段 | Phase 9 / Task 40 |
| 覆盖设计编号 | SCS-DR-UIB-01（主窗口框架）、SCS-DR-UIB-02（项目管理）、SCS-DR-UIB-03（测试计划编辑器）、SCS-DR-UIB-04（属性面板）、SCS-DR-UIB-05（执行控制集成）、SCS-DR-UIB-06（项目/计划文件格式） |
| 前置阶段 | Phase 1（scs-sdk）、Phase 2（scs-spi）、Phase 5（scs-core）、Phase 6（scs-app）、Phase 7（scs-plugins）、Phase 8（scs-core-data） |
| 追溯需求 | 主窗口与菜单：SCS-FR-UI-01/UI-06/UI-07/UI-09；项目管理：SCS-FR-PRJ-01/PRJ-02/PRJ-03/PRJ-04；计划树编辑：SCS-FR-PRJ-05/PRJ-07/PRJ-08；步骤参数编辑：SCS-FR-CFG-01/CFG-02；执行/停止：SCS-FR-RUN-01/RUN-02；状态栏：SCS-FR-UI-13/RUN-08；非功能：SCS-NFR-22（模块化架构） |
| 版本 | v1.0 |
| 日期 | 2026-06-01 |

---

## 1. 阶段目标与 MVP 范围

### 1.1 Phase 9 在架构中的位置

scs-ui-base 是 SCS 平台 Alpha MVP 的**最终交付物**——一个可运行的 Qt Widgets 桌面应用程序（`scs-ui.exe`）。它位于全栈最顶层（Layer 7），通过 `scs::app::Bootstrap` 启动 Phase 6 的 `ApplicationContext`，再经由 `ServiceRegistry` 间接消费 Phase 5（调度器）/ Phase 7（插件）/ Phase 8（数据持久化）的服务能力，将测试自动化框架的内核能力暴露给最终用户。

```
┌──────────────────────────────────────────────────────────────┐
│ Layer 7: scs-ui-base ← 本阶段（可执行程序 scs-ui.exe）      │
│   ┌────────────────────────────────────────────────────┐    │
│   │ MainWindow (QMainWindow)                            │    │
│   │  ├── MenuBar / ToolBar / StatusBar                  │    │
│   │  └── QSplitter                                      │    │
│   │       ├── TestPlanEditor (QTreeWidget) [LEFT]       │    │
│   │       └── PropertyPanel  (QFormLayout) [RIGHT]      │    │
│   ├── ProjectManager (QObject)   ── .scsproj.json I/O   │    │
│   └── main.cpp ── QApplication + Bootstrap::initialize   │    │
└──────────────────────────────────────────────────────────────┘
                 ↕ ServiceRegistry::instance()
┌──────────────────────────────────────────────────────────────┐
│ Layer 6: scs-app                                              │
│   ApplicationContext / ServiceRegistry / PluginManager /     │
│   Bootstrap                                                   │
└──────────────────────────────────────────────────────────────┘
                 ↕
┌──────────────────────────────────────────────────────────────┐
│ Layer 5b: scs-core-data    Layer 5a: scs-core                │
│   ResultRouter / Sinks       DefaultScheduler                 │
└──────────────────────────────────────────────────────────────┘
                 ↕
┌──────────────────────────────────────────────────────────────┐
│ Layer 0/1/2: scs-sdk + scs-spi + scs-driver                  │
└──────────────────────────────────────────────────────────────┘
```

> scs-ui-base **直接**链接 `scs-app + scs-core-data + scs-plugins + Qt5::{Core,Gui,Widgets}`；**通过 scs-app 间接传递**对 scs-core / scs-driver / scs-hal / scs-spi / scs-sdk 的依赖。这是平台中**唯一**可使用 Qt5::Gui / Qt5::Widgets 的模块。

### 1.2 MVP 范围

| 在 MVP 范围内 | 不在 MVP 范围内 |
|--------------|----------------|
| `MainWindow` — 菜单栏 / 工具栏 / 状态栏 / 中央 QSplitter | 浮动 Dock 布局 / 多文档界面（MDI） |
| `ProjectManager` — `.scsproj.json` 新建 / 打开 / 保存 | 最近文件列表 / 自动恢复 / 工作区切换 |
| `TestPlanEditor` — `QTreeWidget` 步骤树 + 右键添加/删除 | 拖拽排序 / 子计划引用 / 折叠状态持久化 |
| `PropertyPanel` — 硬编码 `VdsIdStep` 参数定义的简化版 | `Q_PROPERTY` 反射自动 UI / 公式联动编辑器 |
| `main.cpp` — Bootstrap 启动、QMainWindow 显示 | `splash screen` / 主题切换 / 国际化（i18n） |
| `ServiceRegistry::scheduler()` 触发 execute / cancel | 实时图表视图 / 数据回放 / 历史浏览 |
| `IResultListener` → Qt signal/slot 状态栏反馈 | 测试报告生成 / 数据导出 UI 向导 |
| 6-8 个非 GUI 单元测试用例 | GUI 自动化测试（QTest spontaneous） |

### 1.3 设计原则

1. **薄壳原则（Thin UI）**：所有业务逻辑下沉到 scs-app / scs-core / scs-core-data；UI 仅负责呈现与事件转发，不再承担运算或持久化。
2. **服务定位（Service Locator）**：通过 `scs::app::ServiceRegistry::instance()` 获取调度器与插件管理器，UI 不持有这两个服务的所有权。
3. **简化优先**：`PropertyPanel` 的 MVP 版本采用硬编码 schema（仅识别 `VdsIdStep`），将反射式自动 UI 推迟到后续阶段，确保 Alpha 可运行。
4. **跨线程信号槽**：调度器在工作线程触发 `IResultListener` 回调，UI 通过 `Qt::QueuedConnection` 投递事件至主线程，杜绝 widget 的跨线程访问。
5. **JSON 文件优先**：项目 / 计划文件均使用 `QJsonDocument` 读写，文本可读、可 diff，便于版本控制与脚本生成。
6. **失败可见**：Bootstrap 失败、文件 IO 失败、解析失败一律以 `QMessageBox::critical` 提示用户，避免静默错误。

### 1.4 设计编号追溯

| 设计编号 | 描述 | 本阶段实现位置 |
|---------|------|---------------|
| SCS-DR-UIB-01 | 主窗口框架（菜单/工具栏/状态栏/中央区） | `MainWindow` |
| SCS-DR-UIB-02 | 项目文件 .scsproj.json 管理 | `ProjectManager` |
| SCS-DR-UIB-03 | 测试计划树编辑（添加/删除/选中） | `TestPlanEditor` |
| SCS-DR-UIB-04 | 步骤属性面板（参数编辑） | `PropertyPanel` |
| SCS-DR-UIB-05 | 执行控制集成（execute/cancel/状态反馈） | `MainWindow::onExecute/onStop` |
| SCS-DR-UIB-06 | .scsproj.json / .scsplan.json 文件格式 | §4 文件格式 |

---

## 2. 目录结构与文件清单

### 2.1 文件规划（共 10 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                              # ← 修改（新增 add_subdirectory(scs-ui-base)）
└── scs-ui-base/
    ├── CMakeLists.txt                          # 1. 构建脚本
    ├── include/scs/ui/
    │   ├── MainWindow.h                        # 2. 主窗口
    │   ├── ProjectManager.h                    # 3. 项目管理
    │   ├── TestPlanEditor.h                    # 4. 计划编辑器
    │   └── PropertyPanel.h                     # 5. 属性面板
    └── src/
        ├── main.cpp                            # 6. 程序入口
        ├── MainWindow.cpp                      # 7.
        ├── ProjectManager.cpp                  # 8.
        ├── TestPlanEditor.cpp                  # 9.
        └── PropertyPanel.cpp                   # 10.
```

**文件总数**：10 个新源文件 + 1 个根 CMake 修改 = 11 项变更。

### 2.2 命名约定

| 维度 | 约定 |
|------|------|
| 命名空间 | `scs::ui` |
| 公共头文件目录 | `scs-ui-base/include/scs/ui/` |
| 头文件 include 形式 | `#include <scs/ui/MainWindow.h>` |
| 类名 | UpperCamelCase；Q_OBJECT 元对象继承自 `QObject` 派系 |
| 私有成员 | `m_` 前缀 |
| 槽函数 | `onXxx` 前缀（如 `onNewProject`） |
| 信号 | 动词式现在时（如 `projectChanged`） |
| 可执行 target | `scs-ui` |

---

## 3. 类设计详解

### 3.1 main.cpp — 程序入口

#### 3.1.1 概述

`main.cpp` 是 Alpha MVP 的程序入口，负责：

1. 创建 `QApplication`（Qt 事件循环宿主）
2. 调用 `scs::app::Bootstrap::initialize()` 启动全栈服务（PXIe 总线 → 资源管理器 → 调度器 → 插件注册表）
3. 创建 `MainWindow` 并 show
4. 进入 `QApplication::exec()` 事件循环
5. 退出后调用 `scs::app::Bootstrap::shutdown()` 释放资源

#### 3.1.2 实现要点

```cpp
/**
 * @file main.cpp
 * @brief scs-ui 程序入口
 *
 * 设计编号: SCS-DR-ARC-02 (启动时序)
 * 追溯需求: [SCS-FR-UI-01] 主窗口整体布局
 *           [SCS-NFR-22]   模块化架构
 *
 * 启动流程：
 *   1. QApplication 构造（事件循环 + GUI 平台插件）
 *   2. Bootstrap::initialize() —— 失败弹窗并退出
 *   3. MainWindow show
 *   4. exec() 阻塞至窗口关闭
 *   5. Bootstrap::shutdown()
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <QtWidgets/QApplication>
#include <QtWidgets/QMessageBox>

#include <scs/app/Bootstrap.h>
#include <scs/ui/MainWindow.h>

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    QApplication::setApplicationName("SCS Platform");
    QApplication::setOrganizationName("SCS Team");
    QApplication::setApplicationVersion("0.1.0-alpha");

    const int rc = scs::app::Bootstrap::initialize();
    if (rc != 0) {
        QMessageBox::critical(nullptr,
            QObject::tr("启动失败"),
            QObject::tr("Bootstrap::initialize 失败，错误码=%1").arg(rc));
        return rc;
    }

    scs::ui::MainWindow w;
    w.show();
    const int code = QApplication::exec();

    scs::app::Bootstrap::shutdown();
    return code;
}
```

> 不要在 `Bootstrap::initialize()` 之前创建 `MainWindow` —— 主窗口构造函数会通过 `ServiceRegistry::instance().scheduler()` 获取调度器，此时若服务未注册将得到 nullptr。

---

### 3.2 MainWindow — 主窗口

#### 3.2.1 概述

`MainWindow` 继承 `QMainWindow`，是用户与 SCS 平台交互的根容器。它聚合 `ProjectManager`、`TestPlanEditor`、`PropertyPanel` 三个组件，通过菜单栏 / 工具栏触发命令，通过状态栏反馈运行状态。

#### 3.2.2 头文件（MainWindow.h）

```cpp
/**
 * @file MainWindow.h
 * @brief SCS 主窗口（QMainWindow 顶层）
 *
 * 设计编号: SCS-DR-UIB-01 (主窗口框架)
 *           SCS-DR-UIB-05 (执行控制集成)
 * 追溯需求: [SCS-FR-UI-01]  主窗口整体布局
 *           [SCS-FR-UI-06]  文件菜单
 *           [SCS-FR-UI-07]  运行菜单
 *           [SCS-FR-UI-09]  帮助菜单
 *           [SCS-FR-UI-13]  状态栏信息显示
 *           [SCS-FR-RUN-01] 启动执行
 *           [SCS-FR-RUN-02] 中止执行
 *           [SCS-FR-RUN-08] 状态栏显示（执行中/已中止）
 *
 * 布局：
 *   QMainWindow
 *     ├── MenuBar  : 文件 / 运行 / 帮助
 *     ├── ToolBar  : 新建 / 打开 / 保存 | 执行 / 停止
 *     ├── Central  : QSplitter(Horizontal)
 *     │              ├── TestPlanEditor   (left,  stretch=1)
 *     │              └── PropertyPanel    (right, stretch=2)
 *     └── StatusBar: 状态文本 + 进度提示
 *
 * 服务依赖（通过 ServiceRegistry）：
 *   - scs::ISCSScheduler*  —— 触发 execute / cancel
 *   - scs::plugin::ISCSPluginRegistry* —— 提供给 TestPlanEditor
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtWidgets/QMainWindow>

#include <memory>

class QAction;
class QLabel;
class QSplitter;

namespace scs {
struct TestPlanRun;
class ISCSScheduler;
namespace plugin { class ISCSPluginRegistry; }
}

namespace scs::ui {

class ProjectManager;
class TestPlanEditor;
class PropertyPanel;

/**
 * @class MainWindow
 * @brief SCS 主窗口
 */
class MainWindow : public QMainWindow {
    Q_OBJECT
public:
    explicit MainWindow(QWidget* parent = nullptr);
    ~MainWindow() override;

protected:
    /// 窗口关闭前提示保存未保存的修改
    void closeEvent(QCloseEvent* event) override;

private slots:
    // 文件菜单
    void onNewProject();
    void onOpenProject();
    void onSaveProject();
    void onSaveProjectAs();
    void onExit();

    // 运行菜单
    void onExecute();
    void onStop();

    // 帮助菜单
    void onAbout();

    // 来自子组件的信号
    void onProjectChanged(const QString& name);
    void onProjectModified(bool dirty);
    void onStepSelected(const QString& stepClass, const QVariantMap& params);
    void onParameterChanged(const QString& key, const QVariant& value);

private:
    void createActions();
    void createMenuBar();
    void createToolBar();
    void createCentralWidget();
    void createStatusBar();

    /// 拉取 ServiceRegistry 中的服务指针，弹窗失败时禁用相关功能
    void resolveServices();

    /// 设置标题：[*] <projectName> — SCS Platform
    void updateWindowTitle();

private:
    // ─── 子组件（MainWindow 拥有所有权，QObject 父子关系自动析构）
    ProjectManager*  m_projectMgr  = nullptr;
    TestPlanEditor*  m_planEditor  = nullptr;
    PropertyPanel*   m_propertyPnl = nullptr;

    // ─── 服务（不拥有所有权）
    scs::ISCSScheduler*                m_scheduler = nullptr;
    scs::plugin::ISCSPluginRegistry*   m_plugins   = nullptr;

    // ─── UI 元素
    QSplitter* m_splitter = nullptr;
    QLabel*    m_statusLabel = nullptr;

    QAction* m_actNew    = nullptr;
    QAction* m_actOpen   = nullptr;
    QAction* m_actSave   = nullptr;
    QAction* m_actSaveAs = nullptr;
    QAction* m_actExit   = nullptr;
    QAction* m_actRun    = nullptr;
    QAction* m_actStop   = nullptr;
    QAction* m_actAbout  = nullptr;

    // ─── 当前运行实例（执行中持有，停止后清空）
    std::shared_ptr<scs::TestPlanRun> m_currentRun;
};

} // namespace scs::ui
```

#### 3.2.3 关键实现要点

- `createActions()` 集中创建所有 `QAction`，分别注册到菜单栏与工具栏（同一对象多视图复用）。
- `createCentralWidget()` 使用 `QSplitter(Qt::Horizontal)`，左 1 / 右 2 stretch；首次启动 `setSizes({250, 550})`。
- `resolveServices()` 在构造末尾调用：`m_scheduler = ServiceRegistry::instance().scheduler()`、`m_plugins = ServiceRegistry::instance().pluginRegistry()`。两者任一为 nullptr 时禁用执行按钮并提示"运行环境未就绪"。
- `onExecute()` 流程：构造插件树 → `m_scheduler->execute(root, planId)` → 保存返回的 `shared_ptr` → 状态栏切换为"运行中"。
- `onStop()` 流程：若 `m_currentRun` 非空，调用 `m_scheduler->cancel(m_currentRun)`；状态栏切换为"已请求停止"。
- `closeEvent()` 中如果 `m_projectMgr->isModified()` 为 true，弹出"保存/丢弃/取消"三选项对话框。

---

### 3.3 ProjectManager — 项目管理

#### 3.3.1 概述

`ProjectManager` 是 `QObject` 派生类，负责 `.scsproj.json` 的内存模型与磁盘 IO。MVP 范围内仅维护一个最小 `Project` 结构（项目名 + 文件路径 + 关联计划路径），不引入项目级配置或多计划集合。

#### 3.3.2 头文件（ProjectManager.h）

```cpp
/**
 * @file ProjectManager.h
 * @brief 项目（.scsproj.json）管理器
 *
 * 设计编号: SCS-DR-UIB-02 (项目管理)
 *           SCS-DR-UIB-06 (项目/计划文件格式)
 * 追溯需求: [SCS-FR-PRJ-01] 新建项目
 *           [SCS-FR-PRJ-02] 打开已有项目
 *           [SCS-FR-PRJ-03] 保存与另存为
 *           [SCS-FR-PRJ-04] 关闭项目
 *
 * 简化的项目数据模型：
 *   struct Project {
 *     QString name;          // 项目显示名
 *     QString filePath;      // 当前 .scsproj.json 绝对路径（""=未保存）
 *     QString testPlanPath;  // 关联的 .scsplan.json 路径（相对或绝对）
 *   };
 *
 * 持久化：QJsonDocument + QFile，UTF-8 编码，Indented 模式。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtCore/QObject>
#include <QtCore/QString>

namespace scs::ui {

/**
 * @class ProjectManager
 * @brief 项目状态机 + .scsproj.json IO
 */
class ProjectManager : public QObject {
    Q_OBJECT
public:
    explicit ProjectManager(QObject* parent = nullptr);
    ~ProjectManager() override;

    // ─── 项目数据访问 ─────────────────────────────────────────

    /// 当前项目名（newProject 后即非空）
    QString name() const;

    /// 当前 .scsproj.json 文件绝对路径（""=尚未 saveAs）
    QString filePath() const;

    /// 关联的 .scsplan.json 路径（相对项目目录，"plan.scsplan.json" 默认）
    QString testPlanPath() const;

    /// 是否打开了项目
    bool hasProject() const;

    /// 是否有未保存的修改（任意 setter 调用后置 true，save 后清零）
    bool isModified() const;

    /// 显式标记为脏（如 TestPlanEditor / PropertyPanel 通过 MainWindow 转发）
    void markModified();

    // ─── 项目操作 ─────────────────────────────────────────────

    /**
     * @brief 新建项目（仅在内存中）
     * @param name 项目显示名
     *
     * 失败时抛出 std::invalid_argument（name 为空时）。
     * 成功后 emit projectChanged(name) 与 projectModified(false)。
     */
    void newProject(const QString& name);

    /**
     * @brief 从磁盘打开 .scsproj.json
     * @param filePath 绝对路径
     * @return true=成功；false=文件不存在 / 解析失败 / schemaVersion 不兼容
     *
     * 失败时不修改内部状态。
     */
    bool openProject(const QString& filePath);

    /**
     * @brief 保存到当前 filePath
     * @return true=成功；false=未保存过（无 filePath）或写入失败
     */
    bool saveProject();

    /**
     * @brief 另存到指定路径
     * @param filePath 目标 .scsproj.json 绝对路径
     * @return true=成功；false=路径无效或写入失败
     */
    bool saveProjectAs(const QString& filePath);

    /**
     * @brief 关闭当前项目（清空内部状态）
     */
    void closeProject();

    /**
     * @brief 设置关联的计划文件路径（由 TestPlanEditor::savePlan 调用）
     */
    void setTestPlanPath(const QString& path);

signals:
    /// 项目身份发生变化（new / open 后）
    void projectChanged(const QString& name);

    /// 修改状态变化（dirty 标志）
    void projectModified(bool dirty);

private:
    QString m_name;
    QString m_filePath;
    QString m_testPlanPath;
    bool    m_hasProject = false;
    bool    m_modified   = false;
};

} // namespace scs::ui
```

#### 3.3.3 关键实现要点

- `openProject()`：读取 → `QJsonDocument::fromJson()` → 校验 `schemaVersion == "1.0.0"` → 读取 `name` / `testPlanPath`；任一失败返回 false。
- `saveProjectAs()`：构造 `QJsonObject` → `QJsonDocument(obj).toJson(QJsonDocument::Indented)` → `QFile::write`。父目录不存在时使用 `QDir::mkpath` 递归创建。
- `markModified()`：将 `m_modified = true` 并 emit `projectModified(true)`。任意成功的 save 后置 false 并 emit `projectModified(false)`。

---

### 3.4 TestPlanEditor — 测试计划编辑器

#### 3.4.1 概述

`TestPlanEditor` 是 `QWidget` 派生组件，使用 `QTreeWidget` 展示计划树。MVP 阶段支持：

- 通过右键菜单"添加步骤"（从 `ISCSPluginRegistry::allPlugins()` 拉取可用步骤名）
- 右键"删除步骤"（删除当前选中节点）
- 选中变化时 emit `stepSelected(stepClass, params)`，驱动右侧 PropertyPanel 刷新
- 计划保存/加载：`.scsplan.json` 序列化前序遍历的步骤树

> MVP 中 `parameters` 字段存于树节点的 `Qt::UserRole+1` 数据中（`QVariantMap`），不立即映射到 `ISCSTestStep` 实例；真正的插件实例化发生在 `MainWindow::onExecute()` 内部。

#### 3.4.2 头文件（TestPlanEditor.h）

```cpp
/**
 * @file TestPlanEditor.h
 * @brief 测试计划树编辑器（基于 QTreeWidget）
 *
 * 设计编号: SCS-DR-UIB-03 (测试计划编辑器)
 *           SCS-DR-UIB-06 (项目/计划文件格式)
 * 追溯需求: [SCS-FR-PRJ-05] 项目树层级定义
 *           [SCS-FR-PRJ-07] Test节点与Action节点
 *           [SCS-FR-PRJ-08] 添加与删除节点
 *
 * 树节点每项使用三个 UserRole 槽位携带元数据：
 *   Qt::UserRole + 0 : QString stepId   (UUID)
 *   Qt::UserRole + 1 : QString stepClass (插件 name)
 *   Qt::UserRole + 2 : QVariantMap parameters
 *
 * 插件名列表由 ISCSPluginRegistry::allPlugins() 拉取，
 * 通过 setPluginRegistry() 在构造期注入（不接管所有权）。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtCore/QVariantMap>
#include <QtWidgets/QWidget>

class QTreeWidget;
class QTreeWidgetItem;
class QPoint;

namespace scs::plugin { class ISCSPluginRegistry; }

namespace scs::ui {

/**
 * @class TestPlanEditor
 * @brief 测试计划编辑器
 */
class TestPlanEditor : public QWidget {
    Q_OBJECT
public:
    explicit TestPlanEditor(QWidget* parent = nullptr);
    ~TestPlanEditor() override;

    /**
     * @brief 注入插件注册表（不接管所有权）
     */
    void setPluginRegistry(scs::plugin::ISCSPluginRegistry* registry);

    /**
     * @brief 从 .scsplan.json 加载计划
     * @return true=成功；false=文件不存在或解析失败
     */
    bool loadPlan(const QString& filePath);

    /**
     * @brief 保存当前计划到 .scsplan.json
     * @return true=成功；false=写入失败
     */
    bool savePlan(const QString& filePath);

    /**
     * @brief 清空当前树（用于 closeProject）
     */
    void clear();

    /**
     * @brief 当前选中步骤的 stepClass（无选中时返回 ""）
     */
    QString selectedStepClass() const;

    /**
     * @brief 当前选中步骤的 parameters（无选中时返回空 map）
     */
    QVariantMap selectedParameters() const;

    /**
     * @brief 用 PropertyPanel 提交的参数更新当前选中节点
     */
    void updateSelectedParameters(const QVariantMap& params);

    /**
     * @brief 计划名（用于 .scsplan.json 顶层 "name" 字段）
     */
    QString planName() const;
    void    setPlanName(const QString& name);

signals:
    /// 选中变化 —— 驱动 PropertyPanel 切换 schema
    void stepSelected(const QString& stepClass, const QVariantMap& params);

    /// 树结构变更（添加/删除/重命名）—— 触发项目 dirty 标记
    void planModified();

private slots:
    void onCustomContextMenu(const QPoint& pos);
    void onCurrentItemChanged(QTreeWidgetItem* current, QTreeWidgetItem* previous);

private:
    /// 创建一个 SequenceStep 根节点（当 plan 为空时自动建立）
    QTreeWidgetItem* ensureRoot();

    /// 创建一个新的 step 子项；返回新节点
    QTreeWidgetItem* appendStepItem(QTreeWidgetItem* parent,
                                    const QString& stepClass,
                                    const QString& stepId = QString(),
                                    const QVariantMap& params = {});

    /// 递归序列化为 QJsonObject
    QJsonObject serializeNode(const QTreeWidgetItem* item) const;

    /// 递归从 QJsonObject 反序列化（appendStepItem 串接）
    void deserializeNode(QTreeWidgetItem* parent, const QJsonObject& obj);

    /// 生成 UUID 字符串（无大括号，36 字符）
    static QString newUuid();

private:
    QTreeWidget*                       m_tree     = nullptr;
    scs::plugin::ISCSPluginRegistry*   m_registry = nullptr;
    QString                            m_planId;
    QString                            m_planName;
};

} // namespace scs::ui
```

#### 3.4.3 关键实现要点

- 构造函数中 `m_tree->setHeaderLabel("Test Plan")`、`setContextMenuPolicy(Qt::CustomContextMenu)` 并连接 `customContextMenuRequested`。
- 右键菜单包含两个动作：
  1. **Add Step …** —— 子菜单列出 `m_registry->allPlugins()`（按 `category` 分组），点击后通过 `appendStepItem()` 加入子节点。
  2. **Remove Step** —— 仅在选中非根节点时启用。
- `onCurrentItemChanged()` 中读取 UserRole 数据并 emit `stepSelected(stepClass, params)`。
- `loadPlan()` 校验 `schemaVersion == "1.0.0"` 与 `root` 字段存在；`planId` / `name` 写回内部成员。
- `savePlan()` 输出 §4.2 文件格式；写入完成后**不**主动 emit `planModified()`（save 是清零 dirty 的语义动作）。

---

### 3.5 PropertyPanel — 属性面板

#### 3.5.1 概述

`PropertyPanel` 是 `QWidget` 派生组件，根据当前选中步骤的 `stepClass` 动态构造表单。MVP 阶段**硬编码**对 `VdsIdStep` 的支持（4 个浮点参数 + 1 个枚举参数），其它 stepClass 显示提示文本"参数编辑暂未支持"。

> 选择硬编码而非反射：MVP 范围排除 `Q_PROPERTY` 反射 / `QMetaObject` 解析；即便插件实现了元属性，MVP UI 也不读取，避免引入元对象 → JSON schema → widget 的双层映射复杂度。

#### 3.5.2 VdsIdStep 参数 schema（硬编码）

| 键 | 类型 | 编辑器 | 默认值 | 范围/选项 |
|----|------|-------|--------|----------|
| `vdsStart` | double | QDoubleSpinBox | 0.0  | -200.0 … 200.0，step=0.1 |
| `vdsStop`  | double | QDoubleSpinBox | 5.0  | -200.0 … 200.0，step=0.1 |
| `vdsStep`  | double | QDoubleSpinBox | 0.5  | 0.001 … 50.0，step=0.01 |
| `vgsValue` | double | QDoubleSpinBox | 1.0  | -200.0 … 200.0，step=0.1 |
| `compliance` | double | QDoubleSpinBox | 0.1  | 1e-9 … 1.0，step=0.001 |
| `range`    | string | QComboBox      | `Auto` | `Auto` / `2nA` / `20uA` / `2mA` |
| `note`     | string | QLineEdit      | ""   | 自由文本 |

#### 3.5.3 头文件（PropertyPanel.h）

```cpp
/**
 * @file PropertyPanel.h
 * @brief 步骤参数编辑面板（MVP 简化版）
 *
 * 设计编号: SCS-DR-UIB-04 (属性面板)
 * 追溯需求: [SCS-FR-CFG-01] 关键参数视图
 *           [SCS-FR-CFG-02] 全部参数视图与视图切换
 *
 * MVP 行为：
 *   - 仅识别 stepClass == "VdsIdStep"
 *   - 通过硬编码 schema 动态创建 QFormLayout 控件
 *   - 控件值变化 emit parameterChanged(key, value)
 *
 * 后续阶段（Phase 10+）将引入 Q_PROPERTY 反射 + JSON schema 驱动。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtCore/QVariantMap>
#include <QtWidgets/QWidget>

#include <QtCore/QHash>

class QFormLayout;
class QLabel;

namespace scs::ui {

/**
 * @class PropertyPanel
 * @brief 步骤参数面板
 */
class PropertyPanel : public QWidget {
    Q_OBJECT
public:
    explicit PropertyPanel(QWidget* parent = nullptr);
    ~PropertyPanel() override;

    /**
     * @brief 绑定到一个步骤
     * @param stepClass 插件 name（决定 schema）
     * @param params    现有参数值（覆盖默认值）
     *
     * 内部清空现有控件后按 schema 重新创建；空字符串 stepClass
     * 表示"无选中"，显示占位提示。
     */
    void bindToStep(const QString& stepClass, const QVariantMap& params);

    /**
     * @brief 收集当前控件值为 QVariantMap
     */
    QVariantMap getParameters() const;

    /**
     * @brief 当前绑定的 stepClass
     */
    QString currentStepClass() const;

    /**
     * @brief 解绑（清空控件，显示空白占位）
     */
    void clear();

signals:
    /// 控件值变化（实时触发，每次按键/滑动即可）
    void parameterChanged(const QString& key, const QVariant& value);

private:
    /// 销毁所有动态控件并清空 m_editors
    void clearEditors();

    /// 构建 VdsIdStep 的硬编码 schema
    void buildVdsIdSchema(const QVariantMap& params);

    /// 显示"参数编辑暂未支持: <stepClass>"占位
    void showUnsupportedPlaceholder(const QString& stepClass);

private:
    QFormLayout*         m_form     = nullptr;
    QLabel*              m_placeholder = nullptr;
    QString              m_stepClass;
    /// key → QWidget*（QDoubleSpinBox / QComboBox / QLineEdit）
    QHash<QString, QWidget*> m_editors;
};

} // namespace scs::ui
```

#### 3.5.4 关键实现要点

- `bindToStep("", {})` 等同于 `clear()`；其它未识别的 stepClass 调用 `showUnsupportedPlaceholder`。
- `buildVdsIdSchema()`：按 §3.5.2 表逐项创建 widget；信号连接示例：
  - `QDoubleSpinBox::valueChanged(double)` → `lambda → emit parameterChanged(key, QVariant(value))`。
  - `QComboBox::currentTextChanged(const QString&)` → `lambda → emit parameterChanged(key, QVariant(text))`。
  - `QLineEdit::textChanged(const QString&)` → 同上。
- `getParameters()`：遍历 `m_editors`，按控件类型回读：`qobject_cast<QDoubleSpinBox*>::value()` / `QComboBox::currentText()` / `QLineEdit::text()`。

---

## 4. 文件格式

### 4.1 .scsproj.json（项目文件）

简化版字段（schemaVersion 1.0.0）：

```json
{
  "schemaVersion": "1.0.0",
  "name": "ProjectName",
  "testPlanPath": "plan.scsplan.json"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `schemaVersion` | string | 文件格式版本（强校验，不匹配则 openProject 返回 false） |
| `name` | string | 项目显示名（不可为空） |
| `testPlanPath` | string | 关联计划文件路径（相对项目文件目录或绝对路径） |

> MVP 不引入 `description` / `createdAt` / `author` / 多计划集合等字段；保留扩展空间但不实现。

### 4.2 .scsplan.json（测试计划文件）

```json
{
  "schemaVersion": "1.0.0",
  "planId": "9f2c3a01-4ed0-4d2b-8f3f-1d1f9d2b9e10",
  "name": "Vds-Id Sweep Plan",
  "root": {
    "stepId": "00000000-0000-0000-0000-000000000001",
    "stepClass": "SequenceStep",
    "name": "Root",
    "enabled": true,
    "parameters": {},
    "children": [
      {
        "stepId": "00000000-0000-0000-0000-000000000002",
        "stepClass": "VdsIdStep",
        "name": "VdsId Sweep",
        "enabled": true,
        "parameters": {
          "vdsStart": 0.0,
          "vdsStop": 5.0,
          "vdsStep": 0.5,
          "vgsValue": 1.0,
          "compliance": 0.1,
          "range": "Auto",
          "note": ""
        },
        "children": []
      }
    ]
  }
}
```

字段说明：

| 字段 | 类型 | 说明 |
|------|------|------|
| `schemaVersion` | string | "1.0.0"，强校验 |
| `planId` | string | UUID（首次保存时由 TestPlanEditor 生成） |
| `name` | string | 计划显示名 |
| `root` | object | 根节点；MVP 默认 `SequenceStep` 作为根容器 |
| `root.stepId` | string | UUID |
| `root.stepClass` | string | 插件 name（应在 `ISCSPluginRegistry::allPlugins()` 中存在） |
| `root.name` | string | 步骤显示名；为空则 UI 回退显示 `stepClass`（追溯 SCS-FR-PRJ-07） |
| `root.enabled` | bool | 是否参与执行；缺省值 `true`；执行引擎在 `false` 时跳过该子树（追溯 SCS-FR-PRJ-10） |
| `root.parameters` | object | 任意 key→value（保存时按 PropertyPanel 输出原样写入） |
| `root.children` | array | 子节点，结构与 root 一致（递归） |

### 4.3 编码与缩进

- UTF-8 无 BOM
- `QJsonDocument::Indented` 模式（4 空格缩进）
- 文件结尾追加 `\n`（Qt 默认行为）

---

## 5. 集成方式

### 5.1 启动时序

```
main()
  ├─► QApplication app(argc, argv)
  ├─► Bootstrap::initialize()
  │    ├─► ApplicationContext::instance().initialize()
  │    │    ├─► 创建 IPXIeBus / IResourceManager / DefaultScheduler / PluginManager
  │    │    └─► ServiceRegistry 注册全部 4 个服务
  │    └─► 返回 0（成功）或非零错误码
  ├─► MainWindow w
  │    ├─► createCentralWidget()  ── 创建子组件
  │    ├─► resolveServices()      ── 拉取 scheduler / pluginRegistry
  │    └─► m_planEditor->setPluginRegistry(m_plugins)
  ├─► w.show()
  ├─► QApplication::exec()
  └─► Bootstrap::shutdown()
```

### 5.2 ServiceRegistry 访问示例

```cpp
// MainWindow::resolveServices()
auto& reg = scs::app::ServiceRegistry::instance();
m_scheduler = reg.scheduler();
m_plugins   = reg.pluginRegistry();

if (!m_scheduler || !m_plugins) {
    QMessageBox::warning(this, tr("服务未就绪"),
        tr("调度器或插件注册表未注册，部分功能将不可用。"));
    m_actRun->setEnabled(false);
    m_actStop->setEnabled(false);
}
```

### 5.3 执行计划

`MainWindow::onExecute()` 伪代码：

```cpp
void MainWindow::onExecute() {
    if (!m_scheduler || !m_plugins) return;
    if (m_currentRun) {
        QMessageBox::information(this, tr("提示"), tr("已有运行实例，请先停止。"));
        return;
    }

    // 1. 由 TestPlanEditor 序列化为临时 JSON
    QJsonObject planJson = m_planEditor->serializeToJson();   // 内部封装

    // 2. 由 PluginFactory 递归构造 ISCSTestStep* 树（MVP 简化：仅 SequenceStep + VdsIdStep）
    scs::plugin::ISCSTestStep* root = buildStepTree(planJson["root"].toObject(), m_plugins);
    if (!root) {
        QMessageBox::warning(this, tr("构造失败"), tr("无法将计划实例化为可执行步骤树。"));
        return;
    }

    // 3. 启动调度器（异步）
    try {
        m_currentRun = m_scheduler->execute(root, planJson["planId"].toString());
        m_statusLabel->setText(tr("运行中…"));
        m_actRun->setEnabled(false);
        m_actStop->setEnabled(true);
    } catch (const std::exception& ex) {
        QMessageBox::critical(this, tr("执行失败"), QString::fromUtf8(ex.what()));
        delete root; root = nullptr;
    }
}
```

> `buildStepTree()` 是 MainWindow.cpp 内的本地静态函数：根据 `stepClass` 调 `m_plugins->createInstance(name)`，将 parameters 写入插件实例（MVP 阶段通过 setProperty 或硬编码 setter；详细映射在 Phase 10 实现反射后简化）。

### 5.4 调度状态反馈（IResultListener → UI）

调度器在工作线程触发回调，UI 必须经队列连接投递到主线程：

```cpp
// 在 ApplicationContext::initialize() 中已注册 ResultRouter 到 scheduler
// 此处由 MainWindow 追加一个 UI 适配 sink：

class UiStatusSink : public QObject, public scs::IResultListener {
    Q_OBJECT
public:
    void onPlanCompleted(const QString&, scs::plugin::Verdict v, int64_t totalMs) override {
        QMetaObject::invokeMethod(this, "notifyCompleted",
            Qt::QueuedConnection,
            Q_ARG(int, static_cast<int>(v)),
            Q_ARG(qint64, totalMs));
    }
    void onPlanAborted(const QString&, const QString& reason) override {
        QMetaObject::invokeMethod(this, "notifyAborted",
            Qt::QueuedConnection, Q_ARG(QString, reason));
    }
    // 其它回调省略 …
signals:
    void notifyCompleted(int verdict, qint64 totalMs);
    void notifyAborted(const QString& reason);
};
```

`MainWindow::onExecute()` 内通过 `connect(uiSink, &UiStatusSink::notifyCompleted, this, [&](int v, qint64 t){ /* 更新状态栏 */ })` 完成跨线程汇总。

> MVP 阶段允许将 `UiStatusSink` 作为 `MainWindow` 的内部嵌套类实现；不强求暴露公共头文件。

---

## 6. CMakeLists.txt 设计

### 6.1 scs-ui-base/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────────────────
# scs-ui-base: UI 基础框架层（Layer 7，可执行程序）
# ─────────────────────────────────────────────────────────
# 依赖: scs-app + scs-core-data + scs-plugins
#        Qt5::Core + Qt5::Gui + Qt5::Widgets
# 通过 scs-app 间接依赖: scs-core / scs-driver / scs-hal / scs-spi / scs-sdk
# ─────────────────────────────────────────────────────────

# Qt MOC 自动处理 Q_OBJECT
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 REQUIRED COMPONENTS Core Gui Widgets)

set(SCS_UI_BASE_SOURCES
    src/main.cpp
    src/MainWindow.cpp
    src/ProjectManager.cpp
    src/TestPlanEditor.cpp
    src/PropertyPanel.cpp
)

set(SCS_UI_BASE_HEADERS
    include/scs/ui/MainWindow.h
    include/scs/ui/ProjectManager.h
    include/scs/ui/TestPlanEditor.h
    include/scs/ui/PropertyPanel.h
)

add_executable(scs-ui
    ${SCS_UI_BASE_SOURCES}
    ${SCS_UI_BASE_HEADERS}
)

target_include_directories(scs-ui
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(scs-ui
    PRIVATE
        scs-app
        scs-core-data
        scs-plugins
        Qt5::Core
        Qt5::Gui
        Qt5::Widgets
)

target_compile_features(scs-ui PRIVATE cxx_std_17)

if(MSVC)
    target_compile_options(scs-ui PRIVATE /W4 /WX)
else()
    target_compile_options(scs-ui PRIVATE -Wall -Wextra -Werror)
endif()

# ─── Windows 子系统：避免显示控制台窗口（Release 模式可选）
if(WIN32)
    set_target_properties(scs-ui PROPERTIES
        WIN32_EXECUTABLE TRUE
    )
endif()

# ─── 安装
install(TARGETS scs-ui RUNTIME DESTINATION bin)
```

### 6.2 根 CMakeLists.txt 修改

在根 `SCS-Platform/CMakeLists.txt` 的 `add_subdirectory(scs-plugins)` 之后追加：

```cmake
add_subdirectory(scs-ui-base)
```

### 6.3 依赖矩阵

| 依赖 | 类型 | 用途 |
|------|------|------|
| `scs-app` | PRIVATE | `Bootstrap` / `ServiceRegistry` / `PluginManager` |
| `scs-core-data` | PRIVATE | `ResultRouter` 等（可选直接使用，MVP 由 scs-app 集成） |
| `scs-plugins` | PRIVATE | 业务步骤插件实现（VdsIdStep 等） |
| `Qt5::Core` | PRIVATE | QObject / QFile / QJsonDocument |
| `Qt5::Gui` | PRIVATE | QAction / 字体 / 图标 |
| `Qt5::Widgets` | PRIVATE | QMainWindow / QSplitter / QTreeWidget / QFormLayout 等 |

> 仅 scs-ui-base 允许链接 Qt5::Gui / Qt5::Widgets；其它模块若发现链接关系应被根 CMake 校验脚本拦截。

---

## 7. 线程模型

### 7.1 三类线程

| 线程 | 职责 | 进入方式 |
|------|------|---------|
| **UI 主线程** | 所有 widget 创建/更新；菜单/工具栏槽函数 | `QApplication::exec()` |
| **测试工作线程** | 调度器 `phaseRun` 执行步骤；插件 `run()` 阻塞 IO | `QThreadPool::start()`（DefaultScheduler 内部） |
| **回调线程** | `IResultListener` 7 个回调（与工作线程同） | DefaultScheduler::notifyXxx 直调 |

### 7.2 跨线程通信策略

1. **工作线程 → UI 线程**：所有 `IResultListener` 适配 sink（如 `UiStatusSink`）通过 `QMetaObject::invokeMethod(... Qt::QueuedConnection ...)` 或 `emit` 信号（接收方 widget 在主线程，自动 Auto 连接降级为 Queued）将事件投递到主线程的事件队列。
2. **UI 线程 → 工作线程**：通过 `m_scheduler->execute/cancel/pause/resume` 调用，DefaultScheduler 内部以 mutex 保护状态，UI 调用方无需额外同步。
3. **禁止**：UI 主线程内**绝不**直接 `wait()` 或 `join()` 工作线程；停止操作走协作式取消（`cancel` → `CancellationToken::throwIfCancelled` → 步骤抛出 → 调度器进入 postPlanRun → 最终触发 `onPlanAborted`）。

### 7.3 关闭时序

```
MainWindow::closeEvent
  ├─ 若 m_currentRun 非空：
  │   ├─ scheduler->cancel(m_currentRun)
  │   └─ 等待 onPlanAborted 回调（最多 5s 超时；MVP 不实现复杂等待）
  ├─ 提示保存未保存项目
  └─ event->accept() → 主窗口销毁
QApplication::exec() 返回
  └─ Bootstrap::shutdown()
        └─ ApplicationContext::shutdown()  —— 析构调度器、释放硬件资源
```

> MVP 中 `closeEvent` 不强制等待回调；调度器在 ApplicationContext::shutdown 中可被强制停止。

---

## 8. 错误处理策略

### 8.1 启动期错误

| 场景 | 行为 |
|------|------|
| `Bootstrap::initialize()` 返回非零 | `QMessageBox::critical` 显示错误码 → `return rc` 退出 |
| `ServiceRegistry::scheduler()` 返回 nullptr | `QMessageBox::warning` 提示"服务未就绪" → 禁用 Run/Stop 动作 |
| Qt 平台插件加载失败（如 xcb 缺失） | Qt 自身 abort 并打印诊断；Phase 9 不额外处理 |

### 8.2 文件 IO 错误

| 场景 | 行为 |
|------|------|
| `openProject()` 文件不存在 | `QMessageBox::warning` "文件不存在: <path>" |
| `openProject()` JSON 解析失败 | `QMessageBox::warning` "项目文件损坏: <parser msg>" |
| `openProject()` schemaVersion 不匹配 | `QMessageBox::warning` "不支持的项目版本: <v>" |
| `saveProject()` 写入失败 | `QMessageBox::warning` "保存失败: <QFile::errorString()>" |
| `loadPlan()` 同上 | `QMessageBox::warning` 错误描述 |

### 8.3 运行期错误

| 场景 | 行为 |
|------|------|
| `scheduler->execute()` 抛出 `SCSException` | `QMessageBox::critical` 显示原因；`m_currentRun` 保持 nullptr |
| `IResultListener::onPlanAborted` 触发 | 状态栏显示 "已中止: <reason>"；恢复 Run 按钮可点击 |
| `IResultListener::onPlanCompleted` Verdict==Error | 状态栏红色文本 "执行错误"；不弹窗（避免阻塞批量执行） |

### 8.4 资源清理

- 任意 `QMessageBox::critical` 后**不**调用 `QApplication::quit()`，让用户决定下一步操作。
- 析构期：MainWindow 通过 Qt 父子关系自动销毁子组件；服务由 ApplicationContext 管理生命周期，UI 不参与释放。

---

## 9. 测试策略

### 9.1 测试范围与边界

MVP 阶段**仅**编写**非 GUI 逻辑测试**：

- ✅ ProjectManager 的 JSON 序列化/反序列化、状态机、modified 标志
- ✅ TestPlanEditor 内部的计划树序列化（通过临时实例化但不 show）
- ✅ PropertyPanel 的参数收集（构造但不 show 可在没有显示环境下执行 QWidget）
- ❌ MainWindow 的菜单点击、工具栏布局（需 spontaneous 事件，跳过）
- ❌ 跨线程信号槽（依赖完整调度器集成，留待 Phase 10 集成测试）

> 提示：在无显示环境的 CI 容器中，`QApplication` 改用 `QGuiApplication` 或 `offscreen` 平台插件即可创建 widget；MVP 测试要求开发者本机 Qt 环境正常。

### 9.2 测试目录与构建

```
SCS-Platform/tests/
├── test_ui_base.cpp              # ← 新增（Phase 9 测试）
└── CMakeLists.txt                # ← 追加 add_executable
```

### 9.3 测试用例清单（6-8 个）

| # | 用例名 | 验证点 |
|---|-------|--------|
| 1 | `test_project_new_save_load` | newProject + saveProjectAs + 重新 openProject 后 name/testPlanPath 一致 |
| 2 | `test_project_modified_flag` | newProject 后 modified=false；markModified 后 true；save 后归零 |
| 3 | `test_project_invalid_schema` | openProject 非 JSON / schemaVersion!="1.0.0" 返回 false 且不污染状态 |
| 4 | `test_plan_serialize_roundtrip` | TestPlanEditor 构造 root + 1 子节点 → savePlan → loadPlan → 节点 stepClass / params 一致 |
| 5 | `test_plan_uuid_generation` | savePlan 后 planId 非空且符合 UUID 格式（36 字符含 4 dash） |
| 6 | `test_property_panel_vdsid_defaults` | bindToStep("VdsIdStep", {}) → getParameters() 含 7 个键，默认值与 §3.5.2 一致 |
| 7 | `test_property_panel_vdsid_override` | bindToStep("VdsIdStep", {"vdsStop":10.0}) → 控件显示 10.0；getParameters 回读一致 |
| 8 | `test_property_panel_unsupported` | bindToStep("UnknownStep", {}) → getParameters 返回空 map；currentStepClass=="UnknownStep" |

### 9.4 测试文件（test_ui_base.cpp）

```cpp
/**
 * @file test_ui_base.cpp
 * @brief Phase 9 测试：scs-ui-base 非 GUI 逻辑
 */
#include <scs/ui/ProjectManager.h>
#include <scs/ui/TestPlanEditor.h>
#include <scs/ui/PropertyPanel.h>

#include <QtWidgets/QApplication>
#include <QtCore/QTemporaryDir>
#include <QtCore/QFile>
#include <QtCore/QJsonDocument>
#include <QtCore/QJsonObject>

#include <cassert>
#include <iostream>

using namespace scs::ui;

// ─── Case 1: 新建 / 保存 / 重载
static void test_project_new_save_load() {
    QTemporaryDir tmp; assert(tmp.isValid());
    const QString path = tmp.path() + "/demo.scsproj.json";

    {
        ProjectManager mgr;
        mgr.newProject("DemoProject");
        mgr.setTestPlanPath("plan.scsplan.json");
        assert(mgr.saveProjectAs(path));
    }
    {
        ProjectManager mgr;
        assert(mgr.openProject(path));
        assert(mgr.name() == "DemoProject");
        assert(mgr.testPlanPath() == "plan.scsplan.json");
        assert(mgr.isModified() == false);
    }
    std::cout << "[PASS] test_project_new_save_load\n";
}

// ─── Case 2: dirty flag 流转
static void test_project_modified_flag() {
    QTemporaryDir tmp;
    ProjectManager mgr;
    mgr.newProject("Demo");
    assert(!mgr.isModified());
    mgr.markModified();
    assert(mgr.isModified());
    assert(mgr.saveProjectAs(tmp.path() + "/p.scsproj.json"));
    assert(!mgr.isModified());
    std::cout << "[PASS] test_project_modified_flag\n";
}

// ─── Case 3: 非法 JSON / schema 版本
static void test_project_invalid_schema() {
    QTemporaryDir tmp;
    const QString bad = tmp.path() + "/bad.scsproj.json";
    QFile f(bad); assert(f.open(QIODevice::WriteOnly));
    f.write("{ this is not valid json");
    f.close();

    ProjectManager mgr;
    assert(!mgr.openProject(bad));
    assert(!mgr.hasProject());

    const QString badV = tmp.path() + "/badv.scsproj.json";
    QFile f2(badV); assert(f2.open(QIODevice::WriteOnly));
    f2.write(R"({"schemaVersion":"9.9.9","name":"X"})");
    f2.close();
    assert(!mgr.openProject(badV));
    std::cout << "[PASS] test_project_invalid_schema\n";
}

// ─── Case 4: 计划树序列化往返
static void test_plan_serialize_roundtrip() {
    QTemporaryDir tmp;
    const QString path = tmp.path() + "/p.scsplan.json";

    TestPlanEditor editor;     // 构造但不 show
    editor.setPlanName("Roundtrip");
    QVariantMap params;
    params.insert("vdsStart", 0.0);
    params.insert("vdsStop", 5.0);
    editor.appendDefaultRootWithChild("VdsIdStep", params);  // 测试辅助
    assert(editor.savePlan(path));

    TestPlanEditor editor2;
    assert(editor2.loadPlan(path));
    assert(editor2.planName() == "Roundtrip");
    // 选中第一个子节点并断言参数
    editor2.selectFirstChildForTest();   // 测试辅助
    auto p = editor2.selectedParameters();
    assert(qFuzzyCompare(p.value("vdsStop").toDouble(), 5.0));
    std::cout << "[PASS] test_plan_serialize_roundtrip\n";
}

// ─── Case 5: planId UUID 生成
static void test_plan_uuid_generation() {
    QTemporaryDir tmp;
    const QString path = tmp.path() + "/uuid.scsplan.json";
    TestPlanEditor editor;
    editor.appendDefaultRootWithChild("VdsIdStep", {});
    assert(editor.savePlan(path));

    QFile f(path); assert(f.open(QIODevice::ReadOnly));
    auto obj = QJsonDocument::fromJson(f.readAll()).object();
    const QString id = obj["planId"].toString();
    assert(id.size() == 36);
    assert(id.count('-') == 4);
    std::cout << "[PASS] test_plan_uuid_generation\n";
}

// ─── Case 6: VdsIdStep 默认值
static void test_property_panel_vdsid_defaults() {
    PropertyPanel panel;
    panel.bindToStep("VdsIdStep", {});
    auto p = panel.getParameters();
    assert(p.size() == 7);
    assert(qFuzzyCompare(p.value("vdsStart").toDouble(), 0.0));
    assert(qFuzzyCompare(p.value("vdsStop").toDouble(), 5.0));
    assert(qFuzzyCompare(p.value("vdsStep").toDouble(), 0.5));
    assert(p.value("range").toString() == "Auto");
    std::cout << "[PASS] test_property_panel_vdsid_defaults\n";
}

// ─── Case 7: VdsIdStep 覆盖默认值
static void test_property_panel_vdsid_override() {
    PropertyPanel panel;
    QVariantMap params;
    params.insert("vdsStop", 10.0);
    params.insert("range", "2mA");
    panel.bindToStep("VdsIdStep", params);
    auto p = panel.getParameters();
    assert(qFuzzyCompare(p.value("vdsStop").toDouble(), 10.0));
    assert(p.value("range").toString() == "2mA");
    // 未覆盖的字段维持默认
    assert(qFuzzyCompare(p.value("vdsStart").toDouble(), 0.0));
    std::cout << "[PASS] test_property_panel_vdsid_override\n";
}

// ─── Case 8: 未支持步骤类型
static void test_property_panel_unsupported() {
    PropertyPanel panel;
    panel.bindToStep("UnknownStep", {});
    assert(panel.currentStepClass() == "UnknownStep");
    assert(panel.getParameters().isEmpty());
    std::cout << "[PASS] test_property_panel_unsupported\n";
}

int main(int argc, char** argv) {
    // QApplication 而非 QCoreApplication —— PropertyPanel 创建 QWidget
    QApplication app(argc, argv);
    std::cout << "[scs-ui-base] Phase 9 test suite\n";

    test_project_new_save_load();
    test_project_modified_flag();
    test_project_invalid_schema();
    test_plan_serialize_roundtrip();
    test_plan_uuid_generation();
    test_property_panel_vdsid_defaults();
    test_property_panel_vdsid_override();
    test_property_panel_unsupported();

    std::cout << "[scs-ui-base] ALL 8 TESTS PASSED\n";
    return 0;
}
```

> 测试中 `appendDefaultRootWithChild` / `selectFirstChildForTest` 是 `TestPlanEditor` 暴露的测试辅助方法（在头文件中以 `// for tests` 注释标注，非用户 API）。若不希望污染公共头，可改为 `friend class TestPlanEditor_Test` 友元写法。

### 9.5 tests/CMakeLists.txt 追加

```cmake
if(SCS_BUILD_TESTS)
    add_executable(test_ui_base test_ui_base.cpp)
    set_target_properties(test_ui_base PROPERTIES AUTOMOC ON)
    target_link_libraries(test_ui_base
        PRIVATE
            scs-ui-base-objects   # 见下文说明
            Qt5::Core Qt5::Gui Qt5::Widgets
    )
    add_test(NAME test_ui_base COMMAND test_ui_base)
endif()
```

> 由于 `scs-ui` 是可执行程序，不能直接 link，故在 `scs-ui-base/CMakeLists.txt` 中**额外**导出一个 `OBJECT` 库 `scs-ui-base-objects`（含除 `main.cpp` 外的所有源文件），既被 `scs-ui` 链接，也被 `test_ui_base` 链接。该 OBJECT 库不视为新文件，仅 CMake 配置项。

---

## 10. 接口契约与验证清单

### 10.1 向下追溯（→ scs-app / scs-core / scs-spi）

| 检查项 | 来源 | scs-ui-base 使用方式 | 状态 |
|-------|------|---------------------|------|
| `Bootstrap::initialize/shutdown` | scs-app Phase 6 | `main()` 中调用 | ✅ |
| `ServiceRegistry::scheduler/pluginRegistry` | scs-app Phase 6 | `MainWindow::resolveServices` 拉取 | ✅ |
| `ISCSScheduler::execute/cancel` | scs-spi Phase 2 | `MainWindow::onExecute/onStop` | ✅ |
| `ISCSPluginRegistry::allPlugins/createInstance` | scs-spi Phase 2 | `TestPlanEditor` 列表 + `MainWindow::buildStepTree` | ✅ |
| `IResultListener` 7 个回调 | scs-spi Phase 2 | `UiStatusSink` 实现 | ✅ |
| `Verdict` 枚举 | scs-spi Phase 2 | 状态栏文本映射 | ✅ |

### 10.2 向上调用方（← 用户 / 操作系统）

| 调用方 | 暴露 API | 用途 |
|-------|---------|------|
| 操作系统 | `scs-ui.exe` 入口 | 启动应用 |
| 用户 | 菜单/工具栏/树/表单 | 项目管理 + 计划编辑 + 执行 |
| 测试代码 | `ProjectManager` / `TestPlanEditor` / `PropertyPanel` 公共方法 | 单元测试 |

---

## 11. 设计决策记录

| 决策 | 选择 | 理由 |
|------|------|------|
| UI 框架 | Qt Widgets（非 QML） | MVP 范围、跨线程信号槽天然契合调度器；MinGW GCC 7.3 + Qt 5.14.2 已全栈验证 |
| MainWindow 子组件所有权 | Qt 父子关系 | `MainWindow` 析构自动销毁；无需 `unique_ptr` |
| 调度器/插件管理器获取方式 | `ServiceRegistry` 单例 | 与 Phase 6 设计一致；UI 不持有所有权 |
| 项目/计划文件格式 | JSON | 文本可读、可 diff、QJsonDocument 内置；后续可扩展 |
| PropertyPanel 实现方式 | 硬编码 schema | MVP 范围排除反射；Phase 10 可平滑切换为 Q_PROPERTY 反射 |
| 跨线程通信 | Qt::QueuedConnection | 避免在工作线程访问 widget；与 Qt 事件循环天然契合 |
| 计划树存储 | `QTreeWidget` + UserRole 数据 | 内置展开/折叠；无需自定义 model |
| stepId 生成 | `QUuid::createUuid().toString(QUuid::WithoutBraces)` | 36 字符 UUID v4，唯一性充足 |
| 中文 UI | Qt::tr() 包装但 MVP 不发布翻译文件 | 保留 i18n 路径，Phase 10+ 引入 .ts/.qm |
| 退出时未保存提示 | `closeEvent` 弹三选项对话框 | 用户期望；与 Word/Notepad 一致 |

---

## 12. 后续扩展路线图

| Phase | 扩展点 | 关键变更 |
|-------|--------|---------|
| Phase 10 | Q_PROPERTY 反射自动 UI | `PropertyPanel` 改为读取 `QMetaObject` 属性表，自动生成控件 |
| Phase 11 | 实时图表视图 | 新增 `ChartView`（QtCharts），订阅 `ResultRouter` 的 DataPoint 事件 |
| Phase 12 | 公式联动编辑器 | 集成 formula 引擎，参数表单支持 `=expr` 语法 |
| Phase 13 | 浮动 Dock 布局 | `MainWindow` 改为 `QDockWidget`，支持自定义工作区 |
| Phase 14 | 国际化 i18n | `lupdate` / `lrelease`，发布 `scs_zh_CN.qm` / `scs_en_US.qm` |
| Phase 15 | 测试报告生成 UI | 新增"报告"菜单项，调用 scs-core-data 的 CsvExporter / Pdf 模块 |

---

## 13. 验收标准

- [ ] 创建 `scs-ui-base/` 目录及 10 个新文件，目录结构与 §2 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-ui-base)`，且位于 `add_subdirectory(scs-plugins)` 之后。
- [ ] `cmake -S . -B build` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-ui` 编译通过，**0 error / 0 warning**。
- [ ] `scs-ui.exe` 可启动，主窗口显示菜单/工具栏/状态栏/分割器三区域。
- [ ] 文件菜单：新建项目 → 保存为 `.scsproj.json` → 重新打开同文件 → 名称回显正确。
- [ ] TestPlanEditor 右键可添加 SequenceStep / VdsIdStep；选中节点后 PropertyPanel 出现对应控件。
- [ ] PropertyPanel 修改 `vdsStop` → 项目标题出现 `[*]` 修改标记 → 保存后消失。
- [ ] 工具栏"执行"按钮：调用 `scheduler->execute`，状态栏显示"运行中"；"停止"按钮：调用 `scheduler->cancel`，状态栏显示"已中止"。
- [ ] `tests/test_ui_base` 编译并 `ctest` 通过（**8 个用例全部 PASS**）。
- [ ] `scs-ui-base` **仅**链接 `scs-app / scs-core-data / scs-plugins / Qt5::Core / Qt5::Gui / Qt5::Widgets`；**不**直接链接 `scs-core / scs-driver / scs-hal / scs-spi / scs-sdk / Qt5::Network / Qt5::Sql / Qt5::Charts`。
- [ ] 所有公共类/方法包含 Doxygen 注释。
- [ ] 命名空间统一为 `scs::ui`。
- [ ] 头文件路径风格为 `include/scs/ui/`。
- [ ] 之前 Phase 1-8 的全部测试仍然通过（无回归）。

---

## 14. 重要注意事项

1. **代码完整可编译**：本文档中所有头文件代码段（`MainWindow.h` / `ProjectManager.h` / `TestPlanEditor.h` / `PropertyPanel.h`）可直接复制到 §2 所列文件路径下，作为开发起点；`.cpp` 实现需遵循各 `.h` 头文件的方法签名与文档约定（含 Q_OBJECT 宏、信号声明、虚函数 override）。

2. **接口签名精确**：
   - `IResultListener` 派生的 sink 必须实现全部 7 个纯虚回调，签名与 `scs::IResultListener` 完全一致（含 `chrono::steady_clock::time_point`、`int64_t`、`override` 关键字）。
   - `ServiceRegistry::instance().scheduler()` 返回类型为 `scs::ISCSScheduler*`（基类指针）；如需调用 `addListener` 等子类扩展，需 `dynamic_cast<scs::core::DefaultScheduler*>` 后判空再使用。

3. **依赖方向单向**：scs-ui-base 仅依赖 scs-app + scs-core-data + scs-plugins + Qt5::{Core,Gui,Widgets}。**不**直接依赖 scs-core / scs-spi / scs-sdk / scs-driver / scs-hal（通过 scs-app 间接传递）。**唯一**允许使用 Qt5::Gui / Qt5::Widgets 的模块。

4. **Q_OBJECT 与 AUTOMOC**：所有继承自 `QObject`（含 `QMainWindow` / `QWidget`）的类必须包含 `Q_OBJECT` 宏；CMakeLists 必须设置 `CMAKE_AUTOMOC ON`。否则信号槽连接将在运行期失败。

5. **跨线程安全**：调度器回调线程与 UI 主线程不同；任何更新 widget 的代码必须经 `Qt::QueuedConnection` 或 `QMetaObject::invokeMethod`。**禁止**在 `IResultListener::onXxx` 直接调用 `QLabel::setText` 等 GUI API。

6. **文件路径处理**：`QFileDialog::getOpenFileName/getSaveFileName` 返回的路径在 Windows 上使用 `/` 分隔符；`QDir::toNativeSeparators` 仅在向用户展示时使用，存盘路径保持 `/`。父目录不存在时使用 `QDir::mkpath` 递归创建。

7. **环境与 MVP 边界**：严格 C++17 + Qt 5.14.2 + MinGW GCC 7.3 + Windows 10/11；本阶段不实现 Q_PROPERTY 反射 / 实时图表 / 公式联动 / Dock 布局 / i18n / 报告生成，作为后续 Phase 的扩展点。版权年份 2026，与 Phase 1-8 一致。

8. **Alpha MVP 验收标志**：`scs-ui.exe` 可双击启动，从 UI 完成"新建项目 → 添加 VdsIdStep → 调整参数 → 执行 → 状态栏显示 Pass"全流程，即视为 Alpha MVP 交付完成。
