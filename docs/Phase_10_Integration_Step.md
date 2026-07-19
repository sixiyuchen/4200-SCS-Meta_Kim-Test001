# Phase 10: 端到端集成验证 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-010 |
| 阶段 | Phase 10 / Task 45 |
| 覆盖设计编号 | SCS-DR-INT-01（端到端集成验证）、SCS-DR-INT-02（全栈数据流一致性）|
| 前置阶段 | Phase 1（scs-sdk）、Phase 2（scs-spi）、Phase 3（scs-driver）、Phase 4（scs-hal）、Phase 5（scs-core）、Phase 6（scs-app）、Phase 7（scs-plugins）、Phase 8（scs-core-data）、Phase 9（scs-ui-base） |
| 追溯需求 | SCS-NFR-09（数据完整性）、SCS-NFR-22（模块化架构）、SCS-FR-RUN-01（启动执行）、SCS-FR-DAT-01（实时数据流落盘） |
| 版本 | v1.0 |
| 日期 | 2026-06-01 |

---

## 1. 阶段目标与定位

### 1.1 Phase 10 在架构中的位置

Phase 10 是 SCS 平台 Alpha MVP 的**最终集成验证阶段**。与 Phase 1-9 不同，本阶段**不引入任何新业务逻辑代码**，仅编写程序化的端到端（E2E）集成测试，验证从 Bootstrap 启动到结果文件输出的完整数据流通路。

```
┌───────────────────────────────────────────────────────────────┐
│ Phase 10: 端到端集成测试（本阶段）                              │
│   验证对象：全栈 Bootstrap → 执行 → 数据流转 → 文件输出        │
│   新增文件：tests/test_e2e_integration.cpp (约 800 行)         │
│   新增代码：0 行业务逻辑，纯测试代码                            │
└───────────────────────────────────────────────────────────────┘
         ↕ 调用并验证所有已有模块
┌───────────────────────────────────────────────────────────────┐
│ Layer 7: scs-ui-base  (Phase 9)                               │
│ Layer 6: scs-plugins  VdsIdStep (Phase 7)                     │
│ Layer 5a: scs-core    DefaultScheduler (Phase 5)              │
│ Layer 5b: scs-core-data  ResultRouter/JsonLines/CSV (Phase 8) │
│ Layer 4: scs-hal      ResourceManager (Phase 4)               │
│ Layer 3: scs-driver   PXIeBus Mock (Phase 3)                  │
│ Layer 2: scs-spi      接口层 (Phase 2)                        │
│ Layer 1: scs-sdk      基础类型 (Phase 1)                      │
│ Layer 0: scs-app      Bootstrap / ServiceRegistry (Phase 6)   │
└───────────────────────────────────────────────────────────────┘
```

### 1.2 验证目标

本阶段的核心验证目标是证明**全栈数据通路完整无断裂**：

1. **Bootstrap 启动**：`Bootstrap::initialize()` 成功完成，ServiceRegistry 中四项服务全部注册。
2. **插件查询与创建**：通过 `ISCSPluginRegistry` 查询并实例化 `VdsIdStep`。
3. **调度执行**：`DefaultScheduler::execute()` 驱动 VdsIdStep 完成三阶段生命周期。
4. **数据流转**：DataPoint 经 `ResultRouter` 扇出至 `JsonLinesResultSink` + `RunSummary`。
5. **文件输出**：`.jsonl`、`.meta.json`、`.csv` 三种持久化产物内容正确且一致。

### 1.3 与 Phase 1-9 的关系

| Phase | 模块 | Phase 10 验证内容 |
|-------|------|-------------------|
| Phase 1 | scs-sdk | DataPoint 结构体序列化正确性 |
| Phase 2 | scs-spi | IResultListener 回调签名兼容 |
| Phase 3 | scs-driver | Mock 后端通道 acquire/release 正常 |
| Phase 4 | scs-hal | ResourceManager 通道分配不泄漏 |
| Phase 5 | scs-core | DefaultScheduler 三阶段执行 + 取消 |
| Phase 6 | scs-app | Bootstrap 初始化/关闭 + ServiceRegistry |
| Phase 7 | scs-plugins | VdsIdStep 完整执行并生成正确数据 |
| Phase 8 | scs-core-data | ResultRouter/JsonLines/RunSummary/CsvExporter 联动 |
| Phase 9 | scs-ui-base | （非 E2E 范围，UI 层独立测试） |

### 1.4 设计原则

1. **零新业务代码**：本阶段仅新增测试文件，不修改任何 Phase 1-9 的源代码。
2. **Mock 后端隔离**：全部测试在 `SCS_PXIE_BACKEND=mock` 环境下运行，无需真实硬件。
3. **文件系统隔离**：每个测试用例使用 `QTemporaryDir` 独立临时目录，互不干扰。
4. **延续测试风格**：使用 `<cassert> + std::cout` 风格，与 Phase 1-9 测试保持一致，不引入第三方测试框架。
5. **超时保护**：异步执行轮询等待，30 秒超时保护防止死锁。

---

## 2. 全栈数据流图

### 2.1 三阶段调用链路

Phase 10 集成测试覆盖的完整数据流分为三个阶段：

```
════════════════════════════════════════════════════════════════════
                 阶段一：启动与初始化
════════════════════════════════════════════════════════════════════

    Bootstrap::initialize()                [scs-app/include/scs/app/Bootstrap.h]
         │
         ├── ApplicationContext::initialize()
         │       ├── PXIeBusMock 构造        [scs-driver/src/PXIeBusMock.h]
         │       ├── ResourceManager 构造     [scs-hal/include/scs/hal/ResourceManager.h]
         │       ├── DefaultScheduler 构造    [scs-core/include/scs/core/DefaultScheduler.h]
         │       └── PluginManager 构造       [scs-plugins]
         │
         ├── ServiceRegistry::registerBus(bus)
         ├── ServiceRegistry::registerResourceManager(rm)
         ├── ServiceRegistry::registerScheduler(scheduler)
         └── ServiceRegistry::registerPluginRegistry(registry)
                                             [scs-app/include/scs/app/ServiceRegistry.h]

════════════════════════════════════════════════════════════════════
                 阶段二：步骤执行
════════════════════════════════════════════════════════════════════

    ISCSPluginRegistry::createInstance("VdsId")
         │                                   [scs-spi/include/scs/spi/ISCSPluginRegistry.h]
         ▼
    VdsIdStep* step                          [scs-plugins/include/scs/plugins/VdsIdStep.h]
         │
    DefaultScheduler::addListener(&router)   [scs-core/include/scs/core/DefaultScheduler.h]
         │
    ISCSScheduler::execute(step, planId)     [scs-spi/include/scs/spi/ISCSScheduler.h]
         │
         ├── prePlanRun(ctx)  → 资源申请（MockBus acquire channel）
         ├── run(ctx)         → Vgs×Vds 嵌套扫描 → onDataPoint()×N
         └── postPlanRun(ctx) → 资源释放

    在 run 阶段，DefaultScheduler 广播事件：
         │
         ├── notifyPlanStarted(planId, startTime)
         ├── notifyStepStarted(planId, stepId, stepClass)
         │   （DataPoint 不经 DefaultScheduler 路由，由 VdsIdStep 直接通过 setResultListener 上报）
         ├── notifyStepFinished(planId, stepId, verdict, elapsedMs)
         └── notifyPlanCompleted(planId, finalVerdict, totalMs)

════════════════════════════════════════════════════════════════════
                 阶段三：结果导出
════════════════════════════════════════════════════════════════════

    ResultRouter (IResultListener)            [scs-core-data/include/scs/data/ResultRouter.h]
         │
         ├── JsonLinesResultSink::onXxx()    → .jsonl 文件（逐行 JSON）
         │                                    [scs-core-data/include/scs/data/JsonLinesResultSink.h]
         │
         └── RunSummary::onXxx()             → .meta.json 摘要
                                              [scs-core-data/include/scs/data/RunSummary.h]

    CsvExporter::exportFromJsonl(jsonl, csv)  → .csv 离线导出
                                              [scs-core-data/include/scs/data/CsvExporter.h]
```

> **⚠️ DataPoint 双重注入说明**
>
> `DefaultScheduler` 只广播 Plan/Step 级别事件（PlanStarted / StepStarted / StepFinished / PlanCompleted / PlanAborted），**不转发 DataPoint**。
> DataPoint 由 `VdsIdStep` 直接通过 `m_resultListener->onDataPoint()` 上报。
> 因此测试代码需要**双重注入**：
> ```cpp
> sched->addListener(&router);            // 接收 Plan/Step 事件
> vdsStep->setResultListener(&router);    // 接收 DataPoint 事件
> ```
> 若只做 `sched->addListener()` 而缺少 `setResultListener()`，.jsonl 文件中将不含任何 DataPoint 行。

### 2.2 涉及的所有模块和关键类

| 模块 | 关键类 | 头文件路径 | 在 E2E 中的角色 |
|------|--------|-----------|----------------|
| scs-sdk | `DataPoint`, `DataSet` | `scs-sdk/include/scs/sdk/SCSTypes.h` | 数据载体 |
| scs-spi | `IResultListener` | `scs-spi/include/scs/spi/IResultListener.h` | 事件回调接口 |
| scs-spi | `ISCSTestStep` | `scs-spi/include/scs/spi/ISCSTestStep.h` | 步骤抽象 |
| scs-spi | `ISCSScheduler` | `scs-spi/include/scs/spi/ISCSScheduler.h` | 调度器接口 |
| scs-spi | `ISCSPluginRegistry` | `scs-spi/include/scs/spi/ISCSPluginRegistry.h` | 插件查询 |
| scs-spi | `Verdict` | `scs-spi/include/scs/spi/SCSVerdict.h` | 判决枚举 |
| scs-driver | `PXIeBusMock` | `scs-driver/src/PXIeBusMock.h` | Mock 硬件通道 |
| scs-hal | `ResourceManager` | `scs-hal/include/scs/hal/ResourceManager.h` | 通道分配 |
| scs-core | `DefaultScheduler` | `scs-core/include/scs/core/DefaultScheduler.h` | 三阶段调度引擎 |
| scs-app | `Bootstrap` | `scs-app/include/scs/app/Bootstrap.h` | 启动入口 |
| scs-app | `ServiceRegistry` | `scs-app/include/scs/app/ServiceRegistry.h` | 服务定位 |
| scs-plugins | `VdsIdStep` | `scs-plugins/include/scs/plugins/VdsIdStep.h` | 参考插件 |
| scs-core-data | `ResultRouter` | `scs-core-data/include/scs/data/ResultRouter.h` | 多 Sink 扇出 |
| scs-core-data | `JsonLinesResultSink` | `scs-core-data/include/scs/data/JsonLinesResultSink.h` | .jsonl 持久化 |
| scs-core-data | `RunSummary` | `scs-core-data/include/scs/data/RunSummary.h` | .meta.json 摘要 |
| scs-core-data | `CsvExporter` | `scs-core-data/include/scs/data/CsvExporter.h` | CSV 离线导出 |

---

## 3. 端到端测试设计

### 3.1 测试前提条件

#### 3.1.1 编译环境
- **编译器**：MinGW GCC 7.3（严格 C++17）
- **Qt 版本**：Qt 5.14.2（仅 Qt5::Core）
- **CMake**：>= 3.14
- **Mock 后端**：`SCS_PXIE_BACKEND=mock`（CMake 选项）
- **构建测试**：`SCS_BUILD_TESTS=ON`

#### 3.1.2 Mock 后端要求
- 所有硬件通道操作通过 `PXIeBusMock` 完成
- 无需真实 PXIe 硬件连接
- Mock 模式下 VdsIdStep 使用 MOSFET 数学模型生成数据

#### 3.1.3 状态隔离要求
- 每个测试用例使用独立的 `QTemporaryDir` 存放输出文件
- 测试之间通过 `Bootstrap::shutdown()` + `Bootstrap::initialize()` 重置全局单例状态
- 单例（ServiceRegistry）在测试前后状态一致
- 不依赖测试执行顺序（各用例独立）

### 3.2 测试用例矩阵（10 个用例）

| 分组 | 用例 ID | 名称 | 验证点 |
|------|---------|------|--------|
| 启动与初始化 | TC-E2E-001 | Bootstrap 完整性验证 | `initialize()` 返回 0，4 项服务指针非 null |
| 启动与初始化 | TC-E2E-002 | 服务获取与插件查询 | `pluginRegistry->pluginByName("VdsId")` 返回有效 PluginInfo，`createInstance("VdsId")` 非 null |
| 步骤执行 | TC-E2E-003 | VdsIdStep 正常执行与数据生成 | 默认参数产生 ≥20 个 DataPoint，verdict=Pass |
| 步骤执行 | TC-E2E-004 | 参数验证与越界处理 | 设置非法参数 → verdict=Error，postPlanRun 仍被调用（资源不泄漏） |
| 步骤执行 | TC-E2E-005 | 取消执行路径（降级） | MVP 同步阻塞调度器下：大网格执行不死锁，cancel() 安全（no-op），状态为 Completed 或 Aborted |
| 结果持久化 | TC-E2E-006 | JsonLines 完整性 | .jsonl 每行 JSON 有效解析，事件类型计数正确 |
| 结果持久化 | TC-E2E-007 | RunSummary 摘要生成 | .meta.json 包含 planRunId/planId/verdict/stepCount/totalMs |
| 结果持久化 | TC-E2E-008 | CsvExporter 离线导出 | .csv 数据行 ≥20，元数据注释行存在 |
| 端到端集成 | TC-E2E-009 | 全栈数据流一致性 | JsonLines/Summary/CSV 三处 DataPoint 计数一致 |
| 端到端集成 | TC-E2E-010 | 多次运行隔离性 | 3 次顺序运行各生成独立 planRunId，互不覆盖 |

### 3.3 每个用例详细设计

---

#### TC-E2E-001: Bootstrap 完整性验证

**前提条件**：
- SCS_PXIE_BACKEND=mock
- 进程未初始化（或已 shutdown）

**执行步骤**：
```cpp
// 1. 初始化
int rc = scs::app::Bootstrap::initialize();

// 2. 获取注册表引用
auto& reg = scs::app::ServiceRegistry::instance();

// 3. 验证四项服务
auto* bus    = reg.bus();
auto* rm     = reg.resourceManager();
auto* sched  = reg.scheduler();
auto* plugin = reg.pluginRegistry();

// 4. 清理
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- `rc == 0`（初始化成功）
- `Bootstrap::isInitialized() == true`
- `bus != nullptr`
- `rm != nullptr`
- `sched != nullptr`
- `plugin != nullptr`
- shutdown 后 `Bootstrap::isInitialized() == false`

**预期输出**：`[PASS] TC-E2E-001: Bootstrap 完整性验证`

---

#### TC-E2E-002: 服务获取与插件查询

**前提条件**：
- Bootstrap 已初始化

**执行步骤**：
```cpp
// 1. 初始化（含内置插件注册）
scs::app::Bootstrap::initialize();
auto& reg = scs::app::ServiceRegistry::instance();
// 注册内置插件（Bootstrap 不自动注册，需显式调用）
auto* pm = dynamic_cast<scs::app::PluginManager*>(reg.pluginRegistry());
scs::plugins::registerAllPlugins(*pm);

// 2. 获取 PluginRegistry
auto* pluginReg = reg.pluginRegistry();

// 3. 按名称查询 VdsId 插件信息
auto info = pluginReg->pluginByName("VdsId");

// 4. 创建实例
auto* step = pluginReg->createInstance("VdsId");

// 5. 验证元数据
// 6. 清理
delete step;
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- `pluginReg != nullptr`
- `pluginReg->count() >= 1`
- `info.name == "VdsId"`
- `info.loaded == true`
- `info.category` 非空
- `step != nullptr`
- `step->name() == "VdsId"`

**预期输出**：`[PASS] TC-E2E-002: 服务获取与插件查询`

---

#### TC-E2E-003: VdsIdStep 正常执行与数据生成

**前提条件**：
- Bootstrap 已初始化
- QTemporaryDir 可用

**执行步骤**：
```cpp
// 1. 初始化
scs::app::Bootstrap::initialize();
auto& reg = scs::app::ServiceRegistry::instance();

// 2. 配置数据持久化
QTemporaryDir tmpDir;
scs::data::ResultRouter router;
scs::data::JsonLinesResultSink jsonlSink;
scs::data::RunSummary summary;

jsonlSink.open(tmpDir.path() + "/run.jsonl");
summary.setOutputDir(tmpDir.path());
summary.setPlanRunId("e2e-003-run");
router.addSink(&jsonlSink);
router.addSink(&summary);

// 3. 注册 listener 到调度器
auto* sched = dynamic_cast<scs::core::DefaultScheduler*>(reg.scheduler());
sched->addListener(&router);

// 4. 创建 VdsIdStep 并显式设置较小参数空间以加速测试
auto* step = reg.pluginRegistry()->createInstance("VdsId");
auto* vdsStep = dynamic_cast<scs::plugins::VdsIdStep*>(step);
// Vgs 0~3 step 1 (4点) × Vds 0~2 step 0.5 (5点) = 恰好 20 点
vdsStep->setVgsStart(0.0); vdsStep->setVgsStop(3.0); vdsStep->setVgsStep(1.0);
vdsStep->setVdsStart(0.0); vdsStep->setVdsStop(2.0); vdsStep->setVdsStep(0.5);
// ⚠️ 必须通过 setResultListener 注入，DataPoint 不经调度器路由
vdsStep->setResultListener(&router);

// 5. 执行
auto runPtr = reg.scheduler()->execute(step, "plan-e2e-003");

// 6. 等待完成
waitForCompletion(reg.scheduler(), runPtr, 30000);

// 7. 关闭 sink
jsonlSink.close();

// 8. 验证
// 9. 清理
sched->removeListener(&router);
delete step;
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- `runPtr != nullptr`
- `runPtr->state == PlanRunState::Completed`
- `runPtr->verdict == Verdict::Pass`
- .jsonl 文件存在且包含 ≥20 个 DataPoint 事件行
- .jsonl 中 PlanStarted 事件 planId == "plan-e2e-003"
- .jsonl 中 PlanCompleted 事件 verdict == "Pass"

**预期输出**：`[PASS] TC-E2E-003: VdsIdStep 正常执行与数据生成`

---

#### TC-E2E-004: 参数验证与越界处理

**前提条件**：
- Bootstrap 已初始化

**执行步骤**：
```cpp
// 1. 初始化
scs::app::Bootstrap::initialize();
auto& reg = scs::app::ServiceRegistry::instance();

// 2. 创建 VdsIdStep 并设置非法参数
auto* step = reg.pluginRegistry()->createInstance("VdsId");
auto* vdsStep = dynamic_cast<scs::plugins::VdsIdStep*>(step);
// 设置 vgsStart > vgsStop（非法范围）
vdsStep->setVgsStart(10.0);
vdsStep->setVgsStop(0.0);
vdsStep->setVgsStep(1.0);

// 3. 配置监听器
QTemporaryDir tmpDir;
scs::data::ResultRouter router;
scs::data::JsonLinesResultSink jsonlSink;
jsonlSink.open(tmpDir.path() + "/error_run.jsonl");
router.addSink(&jsonlSink);
auto* sched = dynamic_cast<scs::core::DefaultScheduler*>(reg.scheduler());
sched->addListener(&router);

// 4. 执行（应触发参数校验失败）
auto runPtr = reg.scheduler()->execute(step, "plan-e2e-004");
waitForCompletion(reg.scheduler(), runPtr, 30000);
jsonlSink.close();

// 5. 验证
// 6. 清理
sched->removeListener(&router);
delete step;
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- `runPtr->state == PlanRunState::Completed` 或 `PlanRunState::Failed`
- `runPtr->verdict == Verdict::Error`
- .jsonl 中存在 StepFinished 事件且 verdict=="Error"
- postPlanRun 被调用（通过观察 .jsonl 中 PlanCompleted 事件存在来间接验证）

**预期输出**：`[PASS] TC-E2E-004: 参数验证与越界处理`

---

#### TC-E2E-005: 取消执行路径（降级）

**前提条件**：
- Bootstrap 已初始化
- **重要约束**：`DefaultScheduler::execute()` 在 MVP 阶段为**同步阻塞**实现（内部调用 `future.waitForFinished()`），调用方无法在执行期间从外部注入 `cancel()`。本用例因此**降级**为"同步大网格执行安全性验证"。

**执行步骤**：
```cpp
// 1. 初始化（含内置插件注册）
scs::app::Bootstrap::initialize();
auto& reg = scs::app::ServiceRegistry::instance();
auto* pm = dynamic_cast<scs::app::PluginManager*>(reg.pluginRegistry());
scs::plugins::registerAllPlugins(*pm);

// 2. 创建 VdsIdStep（使用大范围参数以延长执行时间）
auto* step = reg.pluginRegistry()->createInstance("VdsId");
auto* vdsStep = dynamic_cast<scs::plugins::VdsIdStep*>(step);
// Vgs 0~10 step 0.1 (101步) × Vds 0~10 step 0.1 (101步) = 10201 点
vdsStep->setVgsStart(0.0); vdsStep->setVgsStop(10.0); vdsStep->setVgsStep(0.1);
vdsStep->setVdsStart(0.0); vdsStep->setVdsStop(10.0); vdsStep->setVdsStep(0.1);
// ⚠️ 必须通过 setResultListener 注入，DataPoint 不经调度器路由
vdsStep->setResultListener(&router);

// 3. 配置监听器
QTemporaryDir tmpDir;
scs::data::ResultRouter router;
scs::data::JsonLinesResultSink jsonlSink;
jsonlSink.open(tmpDir.path() + "/cancel_run.jsonl");
router.addSink(&jsonlSink);
auto* sched = dynamic_cast<scs::core::DefaultScheduler*>(reg.scheduler());
sched->addListener(&router);

// 4. 同步执行（阻塞直到全部完成）
auto runPtr = reg.scheduler()->execute(step, "plan-e2e-005");
waitForCompletion(reg.scheduler(), runPtr, 30000);

// 5. 执行返回后调用 cancel（状态已为终态，为 no-op，验证不崩溃）
reg.scheduler()->cancel(runPtr);
jsonlSink.close();

// 6. 验证
// 7. 清理
sched->removeListener(&router);
delete step;
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- `runPtr->state == PlanRunState::Completed` **或** `PlanRunState::Aborted`（均可接受）
- .jsonl 中 PlanStarted 事件数 == 1
- .jsonl 中存在 PlanCompleted **或** PlanAborted 终止事件
- 调用 `cancel()` 后不发生崩溃（no-op 安全验证）

**预期输出**：`[PASS] TC-E2E-005: 取消执行路径`

> **降级说明**：真正的"执行中取消"路径需要异步调度器支持，留待后续版本（DefaultScheduler 改为真正异步立即返回）后恢复。

---

#### TC-E2E-006: JsonLines 完整性

**前提条件**：
- TC-E2E-003 风格的正常执行已完成，产出 .jsonl 文件

**执行步骤**：
```cpp
// 1. 执行一轮完整的 VdsIdStep（默认参数）
// ... 同 TC-E2E-003 启动/执行/等待流程 ...

// 2. 逐行解析 .jsonl
QFile f(jsonlPath);
f.open(QIODevice::ReadOnly);
EventCounts counts = parseJsonlEvents(jsonlPath);

// 3. 验证事件完整性
```

**验证断言列表**：
- 文件非空且可打开
- 每一行均为合法 JSON（`QJsonParseError::NoError`）
- 每行包含 `ts` 字段（ISO 8601 格式）
- 每行包含 `event` 字段
- PlanStarted 事件数 == 1
- StepStarted 事件数 == 1
- StepFinished 事件数 == 1
- PlanCompleted 事件数 == 1
- DataPoint 事件数 ≥ 20
- 事件顺序正确：PlanStarted 在第一行，PlanCompleted 在最后一行

**预期输出**：`[PASS] TC-E2E-006: JsonLines 完整性`

---

#### TC-E2E-007: RunSummary 摘要生成

**前提条件**：
- 正常执行完成后 RunSummary 已写出 .meta.json

**执行步骤**：
```cpp
// 1. 执行一轮完整的 VdsIdStep
// ... 同 TC-E2E-003 启动/执行/等待流程 ...

// 2. 读取 .meta.json
QFile metaFile(summary.lastMetaPath());
metaFile.open(QIODevice::ReadOnly);
QJsonObject obj = QJsonDocument::fromJson(metaFile.readAll()).object();

// 3. 验证字段
```

**验证断言列表**：
- .meta.json 文件存在且可打开
- JSON 解析成功，是合法 JSON Object
- `obj["planRunId"]` == 设置的 planRunId
- `obj["planId"]` == 执行时的 planId
- `obj["verdict"]` == "Pass"
- `obj["stepCount"].toInt()` >= 1
- `obj["errorCount"].toInt()` == 0
- `obj["totalMs"].toInt()` >= 0（极快执行可能为 0ms，不强求 > 0）
- `obj["aborted"].toBool()` == false
- `obj["startTime"]` 非空（ISO 8601 格式）
- `obj["endTime"]` 非空

**预期输出**：`[PASS] TC-E2E-007: RunSummary 摘要生成`

---

#### TC-E2E-008: CsvExporter 离线导出

**前提条件**：
- 正常执行完成后 .jsonl 文件已写出

**执行步骤**：
```cpp
// 1. 执行一轮完整的 VdsIdStep
// ... 同 TC-E2E-003 启动/执行/等待流程 ...

// 2. 离线导出 CSV
scs::data::CsvOptions opts;
opts.lineEnding = QStringLiteral("\n");
opts.withHeaderComment = true;
bool ok = scs::data::CsvExporter::exportFromJsonl(jsonlPath, csvPath, opts);

// 3. 读取并验证 CSV
QFile csvFile(csvPath);
csvFile.open(QIODevice::ReadOnly);
QString content = QString::fromUtf8(csvFile.readAll());
QStringList lines = content.split('\n', Qt::SkipEmptyParts);
```

**验证断言列表**：
- `exportFromJsonl` 返回 true
- CSV 文件存在且可打开
- 存在以 `#` 开头的元数据注释行（至少 planId、verdict）
- 存在表头行 `StepId,X,Y,TimestampNs`
- 数据行数 ≥ 20
- 第一个数据行可按逗号分割为 4 列
- X 列和 Y 列为有效数字
- TimestampNs 列为非负整数

**预期输出**：`[PASS] TC-E2E-008: CsvExporter 离线导出`

---

#### TC-E2E-009: 全栈数据流一致性

**前提条件**：
- 正常执行完成后 .jsonl、.meta.json、.csv 均已生成

**执行步骤**：
```cpp
// 1. 执行一轮完整的 VdsIdStep
// ... 同 TC-E2E-003 启动/执行/等待流程 + CSV 导出 ...

// 2. 分别统计三处数据源中的数据点数量
int jsonlDataPoints = parseJsonlEvents(jsonlPath).dataPointCount;
int csvDataRows     = countCsvDataRows(csvPath);
auto metaObj        = parseMetaJson(metaPath);

// 3. 交叉验证一致性
```

**验证断言列表**：
- .jsonl 中 DataPoint 事件数 == CSV 数据行数
- .meta.json 中 stepCount >= 1
- .meta.json 中 verdict 与 .jsonl PlanCompleted 事件的 verdict 一致
- .meta.json 中 totalMs 与 .jsonl PlanCompleted 事件的 elapsedMs 一致
- .jsonl 中 PlanStarted 事件的 planId 与 .meta.json 中 planId 一致
- CSV 头部注释 `# planId=` 与 .meta.json 中 planId 一致
- CSV 头部注释 `# finalVerdict=` 与 .meta.json 中 verdict 一致

**预期输出**：`[PASS] TC-E2E-009: 全栈数据流一致性`

---

#### TC-E2E-010: 多次运行隔离性

**前提条件**：
- Bootstrap 已初始化

**执行步骤**：
```cpp
// 1. 初始化
scs::app::Bootstrap::initialize();
auto& reg = scs::app::ServiceRegistry::instance();

// 2. 连续执行 3 次，每次使用独立目录和 planRunId
QTemporaryDir tmpDir;
std::vector<QString> runIds;
std::vector<QString> metaPaths;

for (int i = 0; i < 3; ++i) {
    QString subDir = tmpDir.path() + QString("/run_%1").arg(i);
    QDir().mkpath(subDir);
    
    scs::data::ResultRouter router;
    scs::data::JsonLinesResultSink jsonlSink;
    scs::data::RunSummary summary;
    
    jsonlSink.open(subDir + "/run.jsonl");
    summary.setOutputDir(subDir);
    QString runId = QString("run-010-%1").arg(i);
    summary.setPlanRunId(runId);
    router.addSink(&jsonlSink);
    router.addSink(&summary);
    
    auto* sched = dynamic_cast<scs::core::DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);
    
    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, QString("plan-%1").arg(i));
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    
    jsonlSink.close();
    sched->removeListener(&router);
    
    runIds.push_back(runPtr->runId);
    metaPaths.push_back(summary.lastMetaPath());
    delete step;
}

// 3. 验证隔离性
scs::app::Bootstrap::shutdown();
```

**验证断言列表**：
- 3 个 runPtr->runId 互不相同
- 3 个 .meta.json 文件均存在
- 3 个 .meta.json 中 planRunId 各不相同
- 3 个 .jsonl 文件独立存在，内容不混合
- 每个 .jsonl 的 planId 匹配对应的执行参数

**预期输出**：`[PASS] TC-E2E-010: 多次运行隔离性`

---

## 4. 测试实现规范

### 4.1 代码结构

```cpp
/**
 * @file test_e2e_integration.cpp
 * @brief Phase 10: 端到端集成验证测试
 *
 * 覆盖全栈数据通路：Bootstrap → 执行 → 数据流转 → 文件输出
 * 10 个用例，验证 SCS 平台 Alpha MVP 的完整集成性。
 *
 * 环境要求：SCS_PXIE_BACKEND=mock, SCS_BUILD_TESTS=ON
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */

// ─── 系统头文件 ──────────────────────────────────────────────
#include <cassert>
#include <chrono>
#include <iostream>
#include <memory>
#include <thread>
#include <vector>

// ─── Qt 头文件 ───────────────────────────────────────────────
#include <QtCore/QCoreApplication>
#include <QtCore/QDir>
#include <QtCore/QFile>
#include <QtCore/QJsonDocument>
#include <QtCore/QJsonObject>
#include <QtCore/QTemporaryDir>
#include <QtCore/QThread>

// ─── SCS 头文件 ──────────────────────────────────────────────
#include <scs/app/Bootstrap.h>
#include <scs/app/ServiceRegistry.h>
#include <scs/app/PluginManager.h>              // PluginManager 具体类（dynamic_cast）
#include <scs/core/DefaultScheduler.h>
#include <scs/data/ResultRouter.h>
#include <scs/data/JsonLinesResultSink.h>
#include <scs/data/RunSummary.h>
#include <scs/data/CsvExporter.h>
#include <scs/plugins/VdsIdStep.h>
#include <scs/plugins/PluginRegistration.h>     // registerAllPlugins()
#include <scs/spi/ISCSPluginRegistry.h>
#include <scs/spi/ISCSScheduler.h>
#include <scs/spi/ISCSTestStep.h>               // ISCSTestStep 基类
#include <scs/spi/IResultListener.h>            // IResultListener 接口
#include <scs/spi/SCSVerdict.h>
#include <scs/sdk/SCSTypes.h>

using namespace scs;
using namespace scs::app;
using namespace scs::core;
using namespace scs::data;
// 注：scs::plugin 命名空间中的符号使用明确前缀（如 scs::plugin::Verdict::Pass）
using namespace scs::plugins;

// ════════════════════════════════════════════════════════════════
//  Helper 工具函数
// ════════════════════════════════════════════════════════════════

/**
 * @brief 轮询等待执行完成
 * @param scheduler 调度器指针
 * @param run 运行实例
 * @param maxMs 最大等待时间（毫秒），默认 30000
 *
 * 每 10ms 轮询一次 scheduler->status(run)，
 * 若状态达到终态（Completed / Aborted / Failed）则返回。
 * 超时则触发 assert 失败。
 */
void waitForCompletion(ISCSScheduler* scheduler,
                       std::shared_ptr<TestPlanRun>& run,
                       int maxMs = 30000)
{
    auto start = std::chrono::steady_clock::now();
    while (true) {
        PlanRunState st = scheduler->status(run);
        if (st == PlanRunState::Completed ||
            st == PlanRunState::Aborted ||
            st == PlanRunState::Failed) {
            break;
        }
        auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
        assert(elapsed < maxMs && "waitForCompletion: TIMEOUT");
        QThread::msleep(10);
    }
}

/**
 * @brief 确保 Bootstrap 初始化完毕并注册内置插件
 *
 * Bootstrap::initialize() 只完成服务注册（bus/rm/scheduler/pluginRegistry），
 * 不包含插件注册。必须额外调用 registerAllPlugins() 才能使 VdsIdStep 可查询。
 * 此辅助函数封装上述两步，供各测试用例统一调用。
 */
static void ensureBootstrapReady() {
    if (Bootstrap::isInitialized()) {
        Bootstrap::shutdown();
    }
    int rc = Bootstrap::initialize();
    assert(rc == 0 && "Bootstrap::initialize() failed");

    auto* pluginReg = ServiceRegistry::instance().pluginRegistry();
    auto* pm = dynamic_cast<PluginManager*>(pluginReg);
    assert(pm != nullptr);
    scs::plugins::registerAllPlugins(*pm);
}

/**
 * @struct EventCounts
 * @brief .jsonl 事件计数统计
 */
struct EventCounts {
    int planStarted   = 0;
    int stepStarted   = 0;
    int stepFinished  = 0;
    int dataPoint     = 0;
    int dataSet       = 0;
    int planCompleted = 0;
    int planAborted   = 0;
    int totalLines    = 0;
    bool allValidJson = true;
};

/**
 * @brief 解析 .jsonl 文件并统计各事件类型数量
 * @param path .jsonl 文件路径
 * @return EventCounts 统计结果
 */
EventCounts parseJsonlEvents(const QString& path) {
    EventCounts c;
    QFile f(path);
    if (!f.open(QIODevice::ReadOnly)) return c;
    while (!f.atEnd()) {
        QByteArray line = f.readLine();
        if (line.endsWith('\n')) line.chop(1);
        if (line.isEmpty()) continue;
        QJsonParseError err;
        QJsonDocument doc = QJsonDocument::fromJson(line, &err);
        if (err.error != QJsonParseError::NoError || !doc.isObject()) {
            c.allValidJson = false;
            continue;
        }
        c.totalLines++;
        QString event = doc.object()["event"].toString();
        if (event == "PlanStarted")   ++c.planStarted;
        else if (event == "StepStarted")  ++c.stepStarted;
        else if (event == "StepFinished") ++c.stepFinished;
        else if (event == "DataPoint")    ++c.dataPoint;
        else if (event == "DataSet")      ++c.dataSet;
        else if (event == "PlanCompleted") ++c.planCompleted;
        else if (event == "PlanAborted")  ++c.planAborted;
    }
    return c;
}

/**
 * @brief 计算 CSV 文件中的数据行数（排除注释行和表头）
 * @param csvPath CSV 文件路径
 * @return 数据行数
 */
int countCsvDataRows(const QString& csvPath) {
    QFile f(csvPath);
    if (!f.open(QIODevice::ReadOnly)) return 0;
    int count = 0;
    bool headerSeen = false;
    while (!f.atEnd()) {
        QString line = QString::fromUtf8(f.readLine()).trimmed();
        if (line.isEmpty()) continue;
        if (line.startsWith('#')) continue;
        if (!headerSeen && line.startsWith("StepId")) {
            headerSeen = true;
            continue;
        }
        if (headerSeen) ++count;
    }
    return count;
}

/**
 * @brief 解析 .meta.json 文件为 QJsonObject
 */
QJsonObject parseMetaJson(const QString& path) {
    QFile f(path);
    if (!f.open(QIODevice::ReadOnly)) return {};
    return QJsonDocument::fromJson(f.readAll()).object();
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-001: Bootstrap 完整性验证
// ════════════════════════════════════════════════════════════════

static void test_bootstrap_integrity() {
    int rc = Bootstrap::initialize();
    assert(rc == 0 && "Bootstrap::initialize() failed");
    assert(Bootstrap::isInitialized());

    auto& reg = ServiceRegistry::instance();
    assert(reg.bus() != nullptr);
    assert(reg.resourceManager() != nullptr);
    assert(reg.scheduler() != nullptr);
    assert(reg.pluginRegistry() != nullptr);

    Bootstrap::shutdown();
    assert(!Bootstrap::isInitialized());

    std::cout << "[PASS] TC-E2E-001: Bootstrap 完整性验证\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-002: 服务获取与插件查询
// ════════════════════════════════════════════════════════════════

static void test_service_plugin_query() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();

    auto* pluginReg = reg.pluginRegistry();
    assert(pluginReg != nullptr);
    assert(pluginReg->count() >= 1);

    auto info = pluginReg->pluginByName("VdsId");
    assert(info.name == "VdsId");
    assert(info.loaded == true);
    assert(!info.category.isEmpty());

    auto* step = pluginReg->createInstance("VdsId");
    assert(step != nullptr);
    assert(step->name() == "VdsId");

    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-002: 服务获取与插件查询\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-003: VdsIdStep 正常执行与数据生成
// ════════════════════════════════════════════════════════════════

static void test_vdsid_normal_execution() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;
    assert(tmpDir.isValid());

    // 配置数据持久化
    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    RunSummary summary;
    const QString jsonlPath = tmpDir.path() + "/run.jsonl";
    jsonlSink.open(jsonlPath);
    summary.setOutputDir(tmpDir.path());
    summary.setPlanRunId("e2e-003-run");
    router.addSink(&jsonlSink);
    router.addSink(&summary);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    // 创建并执行
    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-003");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 验证
    assert(runPtr->state == PlanRunState::Completed);
    assert(runPtr->verdict == Verdict::Pass);

    EventCounts ec = parseJsonlEvents(jsonlPath);
    assert(ec.allValidJson);
    assert(ec.dataPoint >= 20);
    assert(ec.planStarted == 1);
    assert(ec.planCompleted == 1);

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-003: VdsIdStep 正常执行与数据生成\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-004: 参数验证与越界处理
// ════════════════════════════════════════════════════════════════

static void test_vdsid_invalid_params() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    jsonlSink.open(tmpDir.path() + "/error_run.jsonl");
    router.addSink(&jsonlSink);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    // 创建步骤并设置非法参数
    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto* vdsStep = dynamic_cast<VdsIdStep*>(step);
    assert(vdsStep != nullptr);
    vdsStep->setVgsStart(10.0);
    vdsStep->setVgsStop(0.0);   // 非法：start > stop
    vdsStep->setVgsStep(1.0);

    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-004");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 验证 verdict = Error
    assert(runPtr->verdict == Verdict::Error);

    // 验证 postPlanRun 仍执行（PlanCompleted 事件存在）
    EventCounts ec = parseJsonlEvents(tmpDir.path() + "/error_run.jsonl");
    assert(ec.planCompleted == 1 || ec.planAborted == 1);

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-004: 参数验证与越界处理\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-005: 取消执行路径
// ════════════════════════════════════════════════════════════════

static void test_vdsid_cancel_execution() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    jsonlSink.open(tmpDir.path() + "/cancel_run.jsonl");
    router.addSink(&jsonlSink);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    // 创建步骤（大范围参数以延长执行时间）
    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto* vdsStep = dynamic_cast<VdsIdStep*>(step);
    vdsStep->setVgsStart(0.0);
    vdsStep->setVgsStop(10.0);
    vdsStep->setVgsStep(0.1);
    vdsStep->setVdsStart(0.0);
    vdsStep->setVdsStop(10.0);
    vdsStep->setVdsStep(0.1);

    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-005");

    // 短暂等待后取消
    QThread::msleep(50);
    reg.scheduler()->cancel(runPtr);
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 验证
    assert(runPtr->state == PlanRunState::Aborted);
    EventCounts ec = parseJsonlEvents(tmpDir.path() + "/cancel_run.jsonl");
    assert(ec.planAborted == 1);

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-005: 取消执行路径\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-006: JsonLines 完整性
// ════════════════════════════════════════════════════════════════

static void test_jsonlines_completeness() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    const QString jsonlPath = tmpDir.path() + "/complete.jsonl";
    jsonlSink.open(jsonlPath);
    router.addSink(&jsonlSink);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-006");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 逐行验证
    EventCounts ec = parseJsonlEvents(jsonlPath);
    assert(ec.allValidJson && "Some lines are not valid JSON");
    assert(ec.planStarted == 1);
    assert(ec.stepStarted >= 1);
    assert(ec.stepFinished >= 1);
    assert(ec.dataPoint >= 20);
    assert(ec.planCompleted == 1);
    assert(ec.totalLines == ec.planStarted + ec.stepStarted + ec.stepFinished
                          + ec.dataPoint + ec.dataSet + ec.planCompleted + ec.planAborted);

    // 验证第一行是 PlanStarted，最后一行是 PlanCompleted
    QFile f(jsonlPath);
    f.open(QIODevice::ReadOnly);
    QByteArray firstLine = f.readLine();
    assert(QJsonDocument::fromJson(firstLine).object()["event"] == "PlanStarted");
    QByteArray lastLine;
    while (!f.atEnd()) {
        QByteArray l = f.readLine().trimmed();
        if (!l.isEmpty()) lastLine = l;
    }
    assert(QJsonDocument::fromJson(lastLine).object()["event"] == "PlanCompleted");

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-006: JsonLines 完整性\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-007: RunSummary 摘要生成
// ════════════════════════════════════════════════════════════════

static void test_runsummary_meta() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    RunSummary summary;
    jsonlSink.open(tmpDir.path() + "/summary.jsonl");
    summary.setOutputDir(tmpDir.path());
    summary.setPlanRunId("e2e-007-run");
    router.addSink(&jsonlSink);
    router.addSink(&summary);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-007");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 验证 .meta.json
    QString metaPath = summary.lastMetaPath();
    assert(QFile::exists(metaPath));

    QJsonObject obj = parseMetaJson(metaPath);
    assert(!obj.isEmpty());
    assert(obj["planRunId"].toString() == "e2e-007-run");
    assert(obj["planId"].toString() == "plan-e2e-007");
    assert(obj["verdict"].toString() == "Pass");
    assert(obj["stepCount"].toInt() >= 1);
    assert(obj["errorCount"].toInt() == 0);
    assert(obj["totalMs"].toInt() >= 0);  // 极快执行可能为 0ms
    assert(obj["aborted"].toBool() == false);
    assert(!obj["startTime"].toString().isEmpty());
    assert(!obj["endTime"].toString().isEmpty());

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-007: RunSummary 摘要生成\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-008: CsvExporter 离线导出
// ════════════════════════════════════════════════════════════════

static void test_csv_export() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    const QString jsonlPath = tmpDir.path() + "/csv_src.jsonl";
    const QString csvPath   = tmpDir.path() + "/export.csv";
    jsonlSink.open(jsonlPath);
    router.addSink(&jsonlSink);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-008");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 离线导出
    CsvOptions opts;
    opts.lineEnding = QStringLiteral("\n");
    opts.withHeaderComment = true;
    bool ok = CsvExporter::exportFromJsonl(jsonlPath, csvPath, opts);
    assert(ok && "CsvExporter::exportFromJsonl failed");

    // 验证 CSV 内容
    QFile csvFile(csvPath);
    assert(csvFile.open(QIODevice::ReadOnly));
    QString content = QString::fromUtf8(csvFile.readAll());

    assert(content.contains("# planId=plan-e2e-008"));
    assert(content.contains("StepId,X,Y,TimestampNs"));

    int dataRows = countCsvDataRows(csvPath);
    assert(dataRows >= 20);

    // 验证首行数据格式
    QStringList lines = content.split('\n', Qt::SkipEmptyParts);
    for (const auto& line : lines) {
        if (line.startsWith('#') || line.startsWith("StepId")) continue;
        QStringList cols = line.split(',');
        assert(cols.size() == 4);
        bool xOk = false, yOk = false;
        cols[1].toDouble(&xOk);
        cols[2].toDouble(&yOk);
        assert(xOk && yOk);
        break; // 验证第一行数据即可
    }

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-008: CsvExporter 离线导出\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-009: 全栈数据流一致性
// ════════════════════════════════════════════════════════════════

static void test_full_dataflow_consistency() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;

    ResultRouter router;
    JsonLinesResultSink jsonlSink;
    RunSummary summary;
    const QString jsonlPath = tmpDir.path() + "/consistency.jsonl";
    const QString csvPath   = tmpDir.path() + "/consistency.csv";
    jsonlSink.open(jsonlPath);
    summary.setOutputDir(tmpDir.path());
    summary.setPlanRunId("e2e-009-run");
    router.addSink(&jsonlSink);
    router.addSink(&summary);

    auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
    sched->addListener(&router);

    auto* step = reg.pluginRegistry()->createInstance("VdsId");
    auto runPtr = reg.scheduler()->execute(step, "plan-e2e-009");
    waitForCompletion(reg.scheduler(), runPtr, 30000);
    jsonlSink.close();

    // 导出 CSV
    CsvOptions opts;
    opts.lineEnding = QStringLiteral("\n");
    CsvExporter::exportFromJsonl(jsonlPath, csvPath, opts);

    // 三源数据一致性验证
    EventCounts ec = parseJsonlEvents(jsonlPath);
    int csvDataRows = countCsvDataRows(csvPath);
    QJsonObject meta = parseMetaJson(summary.lastMetaPath());

    // (1) jsonl DataPoint 数 == CSV 数据行数
    assert(ec.dataPoint == csvDataRows);

    // (2) meta verdict == jsonl PlanCompleted verdict
    // 从 jsonl 提取 PlanCompleted verdict
    QFile f(jsonlPath);
    f.open(QIODevice::ReadOnly);
    QString jsonlVerdict;
    while (!f.atEnd()) {
        QByteArray line = f.readLine();
        QJsonObject obj = QJsonDocument::fromJson(line).object();
        if (obj["event"].toString() == "PlanCompleted") {
            jsonlVerdict = obj["verdict"].toString();
            break;
        }
    }
    assert(meta["verdict"].toString() == jsonlVerdict);

    // (3) meta planId == jsonl planId
    assert(meta["planId"].toString() == "plan-e2e-009");

    // (4) CSV 头部注释 planId 一致
    QFile csvFile(csvPath);
    csvFile.open(QIODevice::ReadOnly);
    QString csvContent = QString::fromUtf8(csvFile.readAll());
    assert(csvContent.contains("# planId=plan-e2e-009"));

    sched->removeListener(&router);
    delete step;
    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-009: 全栈数据流一致性\n";
}

// ════════════════════════════════════════════════════════════════
//  TC-E2E-010: 多次运行隔离性
// ════════════════════════════════════════════════════════════════

static void test_multiple_runs_isolation() {
    Bootstrap::initialize();
    auto& reg = ServiceRegistry::instance();
    QTemporaryDir tmpDir;
    assert(tmpDir.isValid());

    std::vector<QString> runIds;
    std::vector<QString> metaPaths;
    std::vector<QString> jsonlPaths;

    for (int i = 0; i < 3; ++i) {
        QString subDir = tmpDir.path() + QString("/run_%1").arg(i);
        QDir().mkpath(subDir);

        ResultRouter router;
        JsonLinesResultSink jsonlSink;
        RunSummary summary;
        QString jsonlPath = subDir + "/run.jsonl";
        jsonlSink.open(jsonlPath);
        summary.setOutputDir(subDir);
        summary.setPlanRunId(QString("run-010-%1").arg(i));
        router.addSink(&jsonlSink);
        router.addSink(&summary);

        auto* sched = dynamic_cast<DefaultScheduler*>(reg.scheduler());
        sched->addListener(&router);

        auto* step = reg.pluginRegistry()->createInstance("VdsId");
        auto runPtr = reg.scheduler()->execute(step,
                          QString("plan-010-%1").arg(i));
        waitForCompletion(reg.scheduler(), runPtr, 30000);
        jsonlSink.close();

        runIds.push_back(runPtr->runId);
        metaPaths.push_back(summary.lastMetaPath());
        jsonlPaths.push_back(jsonlPath);

        sched->removeListener(&router);
        delete step;
    }

    // 验证隔离性
    // (1) 3 个 runId 互不相同
    assert(runIds[0] != runIds[1]);
    assert(runIds[1] != runIds[2]);
    assert(runIds[0] != runIds[2]);

    // (2) 3 个 .meta.json 均存在
    for (const auto& p : metaPaths) {
        assert(QFile::exists(p));
    }

    // (3) planRunId 各不相同
    for (int i = 0; i < 3; ++i) {
        QJsonObject obj = parseMetaJson(metaPaths[i]);
        assert(obj["planRunId"].toString() == QString("run-010-%1").arg(i));
    }

    // (4) 各 .jsonl planId 匹配对应执行参数
    for (int i = 0; i < 3; ++i) {
        QFile f(jsonlPaths[i]);
        f.open(QIODevice::ReadOnly);
        QByteArray firstLine = f.readLine();
        QJsonObject obj = QJsonDocument::fromJson(firstLine).object();
        assert(obj["planId"].toString() == QString("plan-010-%1").arg(i));
    }

    Bootstrap::shutdown();
    std::cout << "[PASS] TC-E2E-010: 多次运行隔离性\n";
}

// ════════════════════════════════════════════════════════════════
//  main — 测试驱动入口
// ════════════════════════════════════════════════════════════════

int main(int argc, char* argv[]) {
    QCoreApplication app(argc, argv);
    std::cout << "═══════════════════════════════════════════════\n";
    std::cout << "[Phase 10] E2E Integration Test Suite\n";
    std::cout << "═══════════════════════════════════════════════\n";

    int passed = 0, failed = 0;

    auto RUN = [&](const char* name, void(*fn)()) {
        try {
            fn();
            ++passed;
        } catch (const std::exception& e) {
            std::cout << "[FAIL] " << name << ": " << e.what() << "\n";
            ++failed;
            if (Bootstrap::isInitialized()) Bootstrap::shutdown();
        } catch (...) {
            std::cout << "[FAIL] " << name << ": unknown exception\n";
            ++failed;
            if (Bootstrap::isInitialized()) Bootstrap::shutdown();
        }
    };

    RUN("TC-E2E-001: Bootstrap完整性",    test_bootstrap_integrity);
    RUN("TC-E2E-002: 插件查询",           test_service_plugin_query);
    RUN("TC-E2E-003: VdsIdStep正常执行",  test_vdsid_normal_execution);
    RUN("TC-E2E-004: 参数验证越界处理",   test_vdsid_invalid_params);
    RUN("TC-E2E-005: 取消执行路径",       test_vdsid_cancel_execution);
    RUN("TC-E2E-006: JsonLines完整性",    test_jsonlines_completeness);
    RUN("TC-E2E-007: RunSummary摘要",     test_runsummary_meta);
    RUN("TC-E2E-008: CsvExporter导出",    test_csv_export);
    RUN("TC-E2E-009: 数据流一致性",       test_full_dataflow_consistency);
    RUN("TC-E2E-010: 多次运行隔离",       test_multiple_runs_isolation);

    std::cout << "═══════════════════════════════════════════════\n";
    std::cout << "[Phase 10] Results: " << passed << " passed, "
              << failed << " failed, " << (passed + failed) << " total\n";
    std::cout << "═══════════════════════════════════════════════\n";

    return (failed == 0) ? 0 : 1;
}
```

### 4.2 异步等待处理

```cpp
/**
 * 异步等待策略：
 *
 * 1. 轮询机制：
 *    - 每 10ms 检查一次 scheduler->status(run)
 *    - 判断终态：Completed / Aborted / Failed
 *
 * 2. 超时保护：
 *    - 默认 30 秒超时
 *    - 超时触发 assert 失败，避免测试永久挂起
 *
 * 3. 为什么不用 QEventLoop + signal/slot：
 *    - DefaultScheduler 异步执行使用 QThreadPool
 *    - 不保证 IResultListener 回调在 QEventLoop 事件循环线程
 *    - 轮询方式更简单可靠，避免信号跨线程竞态
 */
void waitForCompletion(ISCSScheduler* scheduler,
                       std::shared_ptr<TestPlanRun>& run,
                       int maxMs = 30000)
{
    auto start = std::chrono::steady_clock::now();
    while (true) {
        PlanRunState st = scheduler->status(run);
        if (st == PlanRunState::Completed ||
            st == PlanRunState::Aborted ||
            st == PlanRunState::Failed) {
            break;
        }
        auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
        assert(elapsed < maxMs && "waitForCompletion: TIMEOUT exceeded");
        QThread::msleep(10);  // 10ms 间隔，避免 CPU 空转
    }
}
```

### 4.3 临时目录隔离

```cpp
/**
 * 临时目录策略：
 *
 * 1. 每个测试用例在函数入口构造 QTemporaryDir：
 *    QTemporaryDir tmpDir;
 *    assert(tmpDir.isValid());
 *
 * 2. 所有输出文件（.jsonl / .meta.json / .csv）写入 tmpDir.path() 下
 *
 * 3. QTemporaryDir 析构时自动删除临时目录及所有内容
 *    - 即使测试失败（assert 抛异常），栈展开仍能析构
 *    - 不会在磁盘上留下残留测试产物
 *
 * 4. 多次运行测试（TC-E2E-010）使用子目录隔离：
 *    tmpDir.path() + "/run_0/"
 *    tmpDir.path() + "/run_1/"
 *    tmpDir.path() + "/run_2/"
 */
```

---

## 5. CMakeLists.txt 配置

在 `tests/CMakeLists.txt` 末尾追加：

```cmake
# ─── Phase 10: E2E 端到端集成测试 ─────────────────────────────
if(SCS_BUILD_TESTS)
    add_executable(test_e2e_integration test_e2e_integration.cpp)
    target_link_libraries(test_e2e_integration PRIVATE
        scs-app
        scs-core
        scs-core-data
        scs-plugins
        scs-hal
        scs-driver
        scs-spi
        scs-sdk
        Qt5::Core
    )
    # 允许测试访问 DefaultScheduler（addListener）
    target_include_directories(test_e2e_integration PRIVATE
        ${CMAKE_SOURCE_DIR}/scs-core/src
    )
    add_test(NAME test_e2e_integration COMMAND test_e2e_integration)
    set_tests_properties(test_e2e_integration PROPERTIES
        TIMEOUT 60
        ENVIRONMENT "SCS_PXIE_BACKEND=mock"
    )
endif()
```

### 5.1 链接依赖说明

| 依赖库 | 链接原因 |
|--------|---------|
| `scs-app` | Bootstrap / ServiceRegistry |
| `scs-core` | DefaultScheduler（addListener 需要具体类） |
| `scs-core-data` | ResultRouter / JsonLinesResultSink / RunSummary / CsvExporter |
| `scs-plugins` | VdsIdStep 具体类（dynamic_cast） |
| `scs-hal` | ResourceManager（通过 scs-app 间接需要） |
| `scs-driver` | PXIeBusMock（通过 scs-app 间接需要） |
| `scs-spi` | ISCSScheduler / IResultListener / ISCSPluginRegistry |
| `scs-sdk` | DataPoint / DataSet 类型 |
| `Qt5::Core` | QFile / QJsonDocument / QTemporaryDir / QThread |

### 5.2 编译选项

- 继承根 CMakeLists.txt 的 `-Wall -Wextra -Werror`
- C++17 标准（通过 scs-sdk 传递 `cxx_std_17`）
- `TIMEOUT 60`：CTest 执行超时保护（覆盖 10 个用例的总时间）

---

## 6. 技术风险与缓解

| 风险 | 影响 | 可能性 | 缓解措施 |
|------|------|--------|---------|
| 异步执行等待超时 | 测试挂起 | 中 | 30 秒轮询超时 + CTest 60 秒硬超时双重保护 |
| 单例状态污染 | 跨测试影响 | 高 | 每个测试独立调用 `Bootstrap::shutdown()` + `initialize()` 重置 |
| ServiceRegistry 单例竞争 | 多测试并发问题 | 低 | 测试顺序执行（CTest 串行）；ServiceRegistry 注册阶段单线程 |
| 资源竞争（Mock 通道） | 通道泄漏 | 中 | Mock 模式单通道 + postPlanRun 保证释放 + 参数校验失败仍走完三阶段 |
| JSON 解析失败 | 误判通过/失败 | 低 | `parseJsonlEvents` 逐行断言 + `allValidJson` 标志位 |
| QTemporaryDir 空间不足 | 文件写入失败 | 极低 | CI 环境磁盘充裕；单次运行数据 < 1 MB |
| DefaultScheduler 忙碌拒绝 | execute() 抛异常 | 中 | 每次测试确保前一运行完成后再启动下一次 |
| 编译器兼容性（GCC 7.3） | C++17 特性不完整 | 低 | 仅使用 GCC 7.3 确认支持的 C++17 子集（结构化绑定、if constexpr、nested namespace） |

---

## 7. 验收标准

- [ ] `tests/test_e2e_integration.cpp` 编译 **0 error / 0 warning**
- [ ] CTest 全量通过（12/12：之前 11 个 + 新增 `test_e2e_integration`）
- [ ] 10 个子用例全部输出 `[PASS]`
- [ ] TC-E2E-001: Bootstrap 初始化成功，4 项服务非 null
- [ ] TC-E2E-002: 插件查询 VdsId 成功，createInstance 返回非 null
- [ ] TC-E2E-003: VdsIdStep 正常执行，≥20 DataPoint，verdict=Pass
- [ ] TC-E2E-004: 非法参数触发 Error verdict，postPlanRun 仍被调用
- [ ] TC-E2E-005: cancel() 后状态 Aborted，PlanAborted 事件存在
- [ ] TC-E2E-006: .jsonl 每行有效 JSON，事件计数正确，顺序正确
- [ ] TC-E2E-007: .meta.json 包含完整字段（planRunId/planId/verdict/stepCount/totalMs）
- [ ] TC-E2E-008: .csv 数据行 ≥20，元数据注释行存在，列格式正确
- [ ] TC-E2E-009: JsonLines/Summary/CSV 三处数据点计数一致，verdict 一致
- [ ] TC-E2E-010: 3 次运行各生成独立 runId 和 .meta.json，planId 各不同
- [ ] 生成的 `.jsonl` / `.meta.json` / `.csv` 内容正确（详见 §8 示例）
- [ ] Phase 1-9 全量测试无回归（所有已有 CTest 仍 PASS）
- [ ] 无新增业务逻辑代码（仅 test 文件 + CMake 修改）

---

## 8. 预期输出文件格式

### 8.1 .jsonl 示例内容

```json
{"ts":"2026-06-01T10:30:00.100+08:00","event":"PlanStarted","planId":"plan-e2e-003"}
{"ts":"2026-06-01T10:30:00.102+08:00","event":"StepStarted","planId":"plan-e2e-003","stepId":"vdsid-1","stepClass":"VdsId"}
{"ts":"2026-06-01T10:30:00.110+08:00","event":"DataPoint","planId":"plan-e2e-003","stepId":"vdsid-1","dp":{"x":0.0,"y":0.0,"ts_ns":10000000}}
{"ts":"2026-06-01T10:30:00.112+08:00","event":"DataPoint","planId":"plan-e2e-003","stepId":"vdsid-1","dp":{"x":0.5,"y":0.0,"ts_ns":12000000}}
{"ts":"2026-06-01T10:30:00.114+08:00","event":"DataPoint","planId":"plan-e2e-003","stepId":"vdsid-1","dp":{"x":1.0,"y":0.0,"ts_ns":14000000}}
{"ts":"2026-06-01T10:30:00.116+08:00","event":"DataPoint","planId":"plan-e2e-003","stepId":"vdsid-1","dp":{"x":1.5,"y":0.000125,"ts_ns":16000000}}
{"ts":"2026-06-01T10:30:00.118+08:00","event":"DataPoint","planId":"plan-e2e-003","stepId":"vdsid-1","dp":{"x":2.0,"y":0.000510,"ts_ns":18000000}}
{"ts":"2026-06-01T10:30:00.500+08:00","event":"StepFinished","planId":"plan-e2e-003","stepId":"vdsid-1","verdict":"Pass","elapsedMs":398}
{"ts":"2026-06-01T10:30:00.501+08:00","event":"PlanCompleted","planId":"plan-e2e-003","verdict":"Pass","elapsedMs":401}
```

字段说明：
- `ts`：ISO 8601 时间戳（含毫秒 + 时区偏移）
- `event`：事件类型（PlanStarted / StepStarted / DataPoint / StepFinished / PlanCompleted / PlanAborted）
- `planId`：计划标识
- `stepId`：步骤标识（仅 step/data 事件）
- `stepClass`：步骤类名（仅 StepStarted）
- `dp`：DataPoint 数据（`{x, y, ts_ns}`）
- `verdict`：判决字符串（仅 StepFinished / PlanCompleted）
- `elapsedMs`：耗时毫秒数
- `reason`：中止原因（仅 PlanAborted）

### 8.2 .meta.json 示例内容

```json
{
  "planRunId": "e2e-003-run",
  "planId": "plan-e2e-003",
  "startTime": "2026-06-01T10:30:00.100+08:00",
  "endTime": "2026-06-01T10:30:00.501+08:00",
  "totalMs": 401,
  "verdict": "Pass",
  "stepCount": 1,
  "errorCount": 0,
  "aborted": false,
  "abortReason": ""
}
```

字段说明：
- `planRunId`：由调用方通过 `setPlanRunId()` 设置的唯一运行标识
- `planId`：计划标识（与 execute() 参数一致）
- `startTime` / `endTime`：运行起止时间（ISO 8601）
- `totalMs`：总耗时（毫秒）
- `verdict`：最终聚合判决（worst-of）
- `stepCount`：已完成步骤数
- `errorCount`：Verdict::Error 的步骤数
- `aborted`：是否因取消而中止
- `abortReason`：中止原因字符串（正常完成时为空）

### 8.3 .csv 示例内容

```csv
# planId=plan-e2e-003
# startTime=2026-06-01T10:30:00.100+08:00
# endTime=2026-06-01T10:30:00.501+08:00
# finalVerdict=Pass
# totalMs=401
StepId,X,Y,TimestampNs
vdsid-1,0,0,10000000
vdsid-1,0.5,0,12000000
vdsid-1,1,0,14000000
vdsid-1,1.5,0.000125,16000000
vdsid-1,2,0.00051,18000000
vdsid-1,2.5,0.001148,20000000
vdsid-1,3,0.002040,22000000
vdsid-1,3.5,0.003188,24000000
vdsid-1,4,0.004590,26000000
vdsid-1,4.5,0.006248,28000000
vdsid-1,5,0.008160,30000000
```

格式说明：
- 前 5 行以 `#` 开头为元数据注释（CsvOptions.withHeaderComment == true 时输出）
- 第 6 行为列头：`StepId,X,Y,TimestampNs`
- 后续行为数据：每行对应一个 DataPoint 事件
- 列分隔符：逗号（CsvOptions.separator 默认值）
- 行尾：`\n`（测试中设置 `opts.lineEnding = "\n"`）

---

## 9. 重要注意事项

1. **不修改现有代码**：Phase 10 仅新增 `tests/test_e2e_integration.cpp` 和修改 `tests/CMakeLists.txt`。任何 Phase 1-9 的源代码不应被改动。

2. **Bootstrap 生命周期管理**：每个测试函数必须在末尾调用 `Bootstrap::shutdown()`。若测试通过 assert 失败中途退出，`main` 中的 `try/catch` 会捕获并继续执行后续测试，但需注意 Bootstrap 可能未被 shutdown。为安全起见，每个测试开头应先确认 `!Bootstrap::isInitialized()` 或执行一次 shutdown 后再 initialize。

3. **DefaultScheduler 的 addListener/removeListener 配对**：每个测试必须在结束前 `removeListener`，否则指向已析构 `ResultRouter` 的悬空指针会在下一次执行时引发 UAF（use-after-free）。

4. **Mock 后端约束**：`SCS_PXIE_BACKEND=mock` 环境下，VdsIdStep 使用数学模型生成数据，不依赖真实硬件。测试验证的是数据流通路的正确性，不验证物理测量精度。

5. **编译环境严格约束**：C++17 / Qt 5.14.2 / MinGW GCC 7.3。不使用 C++20 特性（如 `std::format`、`concepts`）。不使用 Qt MOC（无 Q_OBJECT 宏）。

6. **CTest 总数变化**：Phase 10 完成后，CTest 总测试数从 11 增加到 12（新增 `test_e2e_integration`）。

7. **测试执行顺序**：虽然各测试设计为独立的（不依赖顺序），但建议按 TC-E2E-001 → 010 顺序执行，从基础验证逐步升级到复杂集成验证，便于定位首个失败点。

8. **Bootstrap 不自动注册插件**：`Bootstrap::initialize()` 只完成四项服务的注册（bus / resourceManager / scheduler / pluginRegistry），不包含插件注册。TC-E2E-002 及以后所有需要访问 `VdsIdStep` 的用例，都必须在 `initialize()` 之后调用 `scs::plugins::registerAllPlugins(*pm)`，或统一使用 `ensureBootstrapReady()` 辅助函数。

9. **DataPoint 双重注入约束**：`DefaultScheduler` 不转发 DataPoint 事件，DataPoint 由 `VdsIdStep` 直接通过 `m_resultListener` 上报。所有需要验证数据点数量的测试用例（TC-E2E-003/006/008/009/010），必须在 `execute()` 之前调用 `vdsStep->setResultListener(&router)`，否则 `.jsonl` 文件中将不含任何 DataPoint 行，导致断言失败。

10. **TC-E2E-005 取消路径为降级验证**：由于 `DefaultScheduler::execute()` 在 MVP 阶段为同步阻塞实现（`future.waitForFinished()` 使调用方阻塞直到执行完成），无法在执行期间从外部注入 `cancel()`。TC-E2E-005 因此降级为"大网格同步执行安全性验证"，真正的取消路径测试留待调度器改为异步后恢复。
