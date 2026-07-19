# Phase 1: 构建系统重建 + scs-sdk 横切支撑层 — 详细设计方案

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-001 |
| 阶段 | Phase 1 / Task 1 |
| 覆盖设计编号 | SCS-DR-BLD-01~06, SCS-DR-NFR-01~03 |
| 版本 | v1.0 |
| 日期 | 2026-05-26 |

---

## 1. 阶段目标

建立全新的项目构建基础设施和横切支撑库（scs-sdk），为后续所有层（Layer 1~5）提供：
- 统一的 CMake 构建框架（跨平台、多架构）
- 公共类型系统
- 分层错误码与异常体系
- 可扩展的日志框架
- 协作式取消令牌机制
- 平台适配宏与工具宏

归档旧代码（scs-api / scs-app / scs-driver → `_legacy/`），确保新架构从零开始。

---

## 2. 目录结构

```
SCS-Platform/
├── CMakeLists.txt                          # 根构建配置
├── cmake/
│   ├── platform.cmake                      # 平台/架构检测
│   └── compiler.cmake                      # 编译器选项/ASAN
├── scs-sdk/
│   ├── CMakeLists.txt                      # SDK 静态库构建
│   ├── include/scs/sdk/
│   │   ├── SCSTypes.h                      # 公共类型
│   │   ├── SCSError.h                      # 错误码 + 异常
│   │   ├── SCSLog.h                        # 日志接口
│   │   ├── SCSMacros.h                     # 平台宏 + 工具宏
│   │   ├── SCSCancellationToken.h          # 取消令牌
│   │   └── SCSVersion.h.in                 # 版本模板
│   └── src/
│       ├── SCSLog.cpp                      # 日志实现
│       └── SCSCancellationToken.cpp        # 取消令牌实现
├── tests/
│   ├── CMakeLists.txt                      # 测试构建
│   ├── test_sdk_log.cpp                    # 日志单元测试
│   └── test_sdk_cancellation.cpp           # 取消令牌单元测试
└── _legacy/                                # 归档旧代码
    ├── scs-api/
    ├── scs-app/
    └── scs-driver/
```

**文件总数**：15 个新增文件 + 3 个归档目录

---

## 3. 构建系统设计

### 3.1 根 CMakeLists.txt

**设计决策**：

| 决策项 | 选择 | 理由 |
|--------|------|------|
| CMake 最低版本 | 3.20 | 支持 `cmake_path`、改进的 preset 支持 |
| C++ 标准 | C++17 REQUIRED | 设计文档 §11 要求；需 std::optional / structured bindings |
| C 标准 | C11 | 驱动层可能含 C 代码 |
| 扩展 | OFF | 强制标准合规，避免 GCC 扩展依赖 |
| 编译命令导出 | ON | 支持 clangd / IDE 索引 |

**构建选项**：

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `SCS_BUILD_TESTS` | ON | 控制测试编译 |
| `SCS_BUILD_MOCK` | ON | 控制 Mock 驱动编译（Phase 3 使用） |

**子目录添加顺序**（依赖序）：
1. `scs-sdk`（当前阶段）
2. `scs-spi`（Phase 2）
3. `scs-driver`（Phase 3）
4. `scs-hal`（Phase 4）
5. `scs-plugins`（Phase 4）
6. `scs-core`（Phase 5）
7. `scs-ui`（Phase 6）

**演进说明**（v1.0 复验发现）：根 `CMakeLists.txt` 在 Phase 5/6/7/8/9 实施过程中，
已按"新模块依赖关系"扩展为以下顺序（与设计文档的 7 项初稿相比有新增项，
但 Phase 1 自身的 `scs-sdk` 仍然位于依赖序最前，未破坏 Phase 1 验收标准）：

1. `scs-sdk`        ← Phase 1（本阶段）
2. `scs-spi`        ← Phase 2
3. `scs-driver`     ← Phase 3
4. `scs-hal`        ← Phase 4
5. `scs-core`       ← Phase 5
6. `scs-core-data`  ← Phase 8
7. `scs-app`        ← Phase 6
8. `scs-plugins`    ← Phase 7
9. `scs-ui-base`    ← Phase 9

后续 Phase 进一步扩展不影响 Phase 1 已交付的"scs-sdk 横切支撑层"。

### 3.2 平台检测（cmake/platform.cmake）

**架构检测逻辑**：

| CMAKE_SYSTEM_PROCESSOR 匹配 | SCS_ARCH 值 | 目标平台 |
|------------------------------|-------------|---------|
| AMD64 / x86_64 / x64 | `x86_64` | 开发机 |
| aarch64 / ARM64 / arm64 | `aarch64` | 飞腾/鲲鹏（主交付） |
| loongarch64 | `loongarch64` | 龙芯（V1.x 路线图） |
| 其他 | 原始值 + WARNING | 未知架构 |

**平台编译定义**：
- Windows: `SCS_PLATFORM_WINDOWS`, `_CRT_SECURE_NO_WARNINGS`, `NOMINMAX`
- Linux: `SCS_PLATFORM_LINUX`
- 架构: `SCS_ARCH_${SCS_ARCH}`（如 `SCS_ARCH_x86_64`）

### 3.3 编译器配置（cmake/compiler.cmake）

| 配置项 | GCC/Clang | MSVC | 说明 |
|--------|-----------|------|------|
| 警告级别 | `-Wall -Wextra -Wpedantic` | `/W4 /utf-8` | 严格模式 |
| PIC | `CMAKE_POSITION_INDEPENDENT_CODE ON` | N/A | 为后续 .so 插件准备 |
| ASAN | `-fsanitize=address -fno-omit-frame-pointer` | `/fsanitize=address` | 可选，默认 OFF |

---

## 4. scs-sdk 接口设计

### 4.1 SCSTypes.h — 公共类型定义

**命名空间**：`scs`

```cpp
namespace scs {

using ChannelId = int32_t;           // 硬件通道标识

struct DataPoint {
    double x;                        // 自变量（电压/频率/时间）
    double y;                        // 因变量（电流/电容/响应）
    uint64_t timestamp;              // 采样时间戳（纳秒）
};

using DataSet = std::vector<DataPoint>;  // 测量数据集

enum class ResourceType : uint8_t {
    SMU = 0,    // 源测量单元
    CVU = 1,    // 电容-电压单元
    PMU = 2     // 脉冲测量单元
};

enum class BackendType : uint8_t {
    Mock = 0,   // 模拟器后端
    PXIe = 1    // PXIe 真实硬件后端
};

} // namespace scs
```

**设计说明**：
- `DataPoint` 是所有测量数据的最小单元，供 Layer 4 结果收集器使用
- `ResourceType` 对应三类硬件模块，贯穿 Layer 1~4
- `BackendType` 用于 Driver Factory 选择驱动实现

### 4.2 SCSError.h — 错误码与异常体系

**错误码分层规则**：

| 段位 | 域 | 用途层级 |
|------|------|---------|
| 0 | Success | 全局 |
| 1000~1999 | 通用错误 | 全局 |
| 2000~2999 | 资源错误 | Layer 2 (HAL) |
| 3000~3999 | 驱动错误 | Layer 1 (Driver) |
| 4000~4999 | 插件错误 | Layer 3 (Plugin) |
| 5000~5999 | 持久化错误 | Layer 4 (Core) |

**异常类继承体系**：

```
std::runtime_error
  └── SCSException (含 ErrorCode m_code)
        ├── InvalidArgumentException (ErrorCode::InvalidArgument)
        ├── TimeoutException (ErrorCode::Timeout)
        ├── ResourceException (可配置 ErrorCode)
        └── SCSCancelledException (ErrorCode::Cancelled)
```

**设计约束**：
- 所有异常必须携带 ErrorCode，便于上层捕获后分级处理
- 每个域的错误码预留 1000 个编号空间，支持后续扩展
- SCSException 继承 std::runtime_error，兼容标准 catch 体系
- `SCSCancelledException` 是与 `CancellationToken::throwIfCancelled()` 配对的专用异常类型（v1.0 实现期补充），
  便于 `catch` 分支精确识别"协作式取消"语义，而非依赖 `code() == ErrorCode::Cancelled` 字符串匹配

### 4.3 SCSLog.h — 日志框架

**架构模式**：策略模式（Strategy Pattern）

```
┌──────────────┐     ┌──────────────┐
│ Log (静态)    │────→│ ILogger      │ ← 抽象接口
│  init()      │     │  log()       │
│  shutdown()  │     │  setLevel()  │
│  info()...   │     │  level()     │
└──────────────┘     └──────┬───────┘
                            │ implements
                     ┌──────┴───────┐
                     │ConsoleLogger │ ← 默认实现
                     │  时间戳输出   │
                     │  stderr 分流  │
                     └──────────────┘
```

**日志级别**（升序严重度）：

| 级别 | 值 | 用途 |
|------|------|------|
| Trace | 0 | 细粒度调试（循环内） |
| Debug | 1 | 调试信息 |
| Info | 2 | 运行状态（默认） |
| Warning | 3 | 潜在问题 |
| Error | 4 | 可恢复错误 |
| Fatal | 5 | 不可恢复，需终止 |

**ConsoleLogger 输出格式**：
```
HH:MM:SS.mmm [LEVEL][module] message
```

**分流策略**：
- Trace ~ Warning → stdout
- Error + Fatal → stderr

**线程安全**：Log 类的静态方法依赖单一 shared_ptr，初始化/关闭应在主线程完成。ConsoleLogger 的 stdout/stderr 输出本身是线程安全的（行缓冲）。

**头文件依赖修正**（v1.0 复验发现）：`SCSLog.h` 使用 `uint8_t` 作为 `LogLevel` 底层类型，
必须显式 `#include <cstdint>`，避免通过间接 include 传递导致跨编译器可移植性风险。
本项已在 v1.0 实施期修复。

**便捷宏**：
```cpp
SCS_LOG_TRACE(module, msg)
SCS_LOG_DEBUG(module, msg)
SCS_LOG_INFO(module, msg)
SCS_LOG_WARN(module, msg)
SCS_LOG_ERROR(module, msg)
SCS_LOG_FATAL(module, msg)
```

### 4.4 SCSMacros.h — 平台宏

| 宏 | 用途 | 说明 |
|------|------|------|
| `SCS_PLATFORM_WINDOWS` / `SCS_PLATFORM_LINUX` | 平台分支编译 | 编译期检测 |
| `SCS_EXPORT` / `SCS_IMPORT` | 符号导出/导入 | Windows: dllexport/dllimport; Linux: visibility |
| `SCS_SDK_API` | SDK 库符号控制 | 编译 SDK 时为 EXPORT，使用时为 IMPORT |
| `SCS_DISABLE_COPY(Class)` | 禁止拷贝 | delete copy ctor/assign |
| `SCS_DISABLE_MOVE(Class)` | 禁止移动 | delete move ctor/assign |
| `SCS_DISABLE_COPY_MOVE(Class)` | 全禁止 | 组合宏 |
| `SCS_ASSERT(cond)` | 调试断言 | 封装 assert |
| `SCS_ASSERT_MSG(cond, msg)` | 带消息断言 | assert + message |
| `SCS_UNUSED(x)` | 抑制未使用警告 | (void)(x) |

**导出宏使用模式**（后续各模块统一遵循）：
```cmake
# 模块自身 CMakeLists.txt
target_compile_definitions(scs-xxx PRIVATE SCS_XXX_BUILD)
```
```cpp
// 模块头文件
#if defined(SCS_XXX_BUILD)
    #define SCS_XXX_API SCS_EXPORT
#else
    #define SCS_XXX_API SCS_IMPORT
#endif
```

### 4.5 SCSCancellationToken.h — 协作式取消令牌

**设计模式**：Observer + Token 模式

**接口定义**：

```cpp
namespace scs {

class CancellationToken {
public:
    CancellationToken();
    ~CancellationToken() = default;

    void cancel();                                    // 发起取消（仅首次生效）
    bool isCancelled() const;                        // 轮询检查
    void throwIfCancelled() const;                   // 条件抛出 SCSException
    void onCancelled(std::function<void()> callback); // 注册取消回调
    void reset();                                    // 重置状态

private:
    std::atomic<bool> m_cancelled;                   // 原子状态标志
    std::mutex m_mutex;                              // 保护回调列表
    std::vector<std::function<void()>> m_callbacks;  // 取消回调列表
};

using CancellationTokenPtr = std::shared_ptr<CancellationToken>;
CancellationTokenPtr makeCancellationToken();

} // namespace scs
```

**并发安全设计**：

| 操作 | 线程安全机制 | 说明 |
|------|-------------|------|
| `cancel()` | `compare_exchange_strong` | 确保仅触发一次 |
| `isCancelled()` | `atomic::load()` | 无锁读取 |
| `onCancelled()` | `mutex` 保护 + 已取消时立即回调 | 避免注册遗漏 |
| `reset()` | `mutex` 保护 + atomic store | 清空回调 + 重置标志 |

**使用场景**（后续阶段）：
- TestPlanRunner 创建令牌，传递给每个 TestStep 的 StepRunContext
- 用户点击"停止"→ 调用 cancel() → 所有正在运行的步骤通过 throwIfCancelled() 或 isCancelled() 感知
- 支持 prePlanRun 倒序回退（参考设计文档 §4.6）

### 4.6 SCSVersion.h.in — 版本注入

**CMake 模板变量**：

| 模板变量 | 来源 | 生成值（当前） |
|---------|------|------------|
| `@SCS_VERSION_MAJOR@` | PROJECT_VERSION_MAJOR | 1 |
| `@SCS_VERSION_MINOR@` | PROJECT_VERSION_MINOR | 0 |
| `@SCS_VERSION_PATCH@` | PROJECT_VERSION_PATCH | 0 |

**生成文件路径**：`${CMAKE_CURRENT_BINARY_DIR}/include/scs/sdk/SCSVersion.h`

**实用扩展**（v1.0 实施期补充）：除上述三段宏外，实际生成的头文件还包含
`SCS_VERSION_STRING`，定义为 `"MAJOR.MINOR.PATCH"` 拼接字符串，
便于日志、持久化、UI 显示等场景直接使用字符串形式版本号。
本扩展未破坏 ABI，向后兼容。

---

## 5. 实现要点

### 5.1 SCSLog.cpp

- 使用 `std::chrono::system_clock` 获取毫秒级时间戳
- 跨平台时间格式化：Windows 用 `localtime_s`，POSIX 用 `localtime_r`
- Error/Fatal 输出到 stderr，其他输出到 stdout
- 未初始化时（s_logger == nullptr）所有日志调用静默忽略

### 5.2 SCSCancellationToken.cpp

- `cancel()` 使用 CAS（compare_exchange_strong）确保回调只执行一次
- `onCancelled()` 加锁后检查状态：若已取消则立即执行回调，否则加入列表
- `throwIfCancelled()` 抛出 `SCSException(ErrorCode::Cancelled, ...)`
- `reset()` 在锁内同时清空回调列表和重置原子标志

---

## 6. 测试方案

### 6.1 日志系统测试（test_sdk_log.cpp）

| 测试用例 | 验证目标 |
|---------|---------|
| test_log_init_shutdown | Log::init/shutdown 正常工作，无崩溃 |
| test_log_levels | 6 个级别全部可调用，无异常 |
| test_log_level_filter | setLevel 后低级别消息被过滤 |
| test_console_logger | ConsoleLogger 实例化和输出无崩溃 |

### 6.2 取消令牌测试（test_sdk_cancellation.cpp）

| 测试用例 | 验证目标 |
|---------|---------|
| test_create_token | 创建后 isCancelled() == false |
| test_cancel | cancel() 后 isCancelled() == true |
| test_callback_triggered | 注册的回调在 cancel() 时被调用 |
| test_callback_after_cancel | 已取消后注册的回调立即执行 |
| test_throw_if_cancelled | 取消后调用 throwIfCancelled() 抛出异常，ErrorCode 正确 |
| test_reset | reset() 后恢复 isCancelled() == false |

### 6.3 测试框架

- 使用 main() + assert() 方式（无外部测试框架依赖）
- 通过 CMake `add_test` + `ctest` 集成
- 每个测试函数独立，失败时输出具体位置信息

---

## 7. 向上接口契约（供 Phase 2+ 使用）

后续阶段对 scs-sdk 的依赖：

| 使用方 | 依赖的 SDK 组件 | 用途 |
|--------|---------------|------|
| scs-spi (Phase 2) | SCSTypes.h, SCSError.h, SCSMacros.h | 类型定义、异常基类、导出宏 |
| scs-driver (Phase 3) | SCSTypes.h, SCSError.h, SCSLog.h | 类型、错误上报、驱动日志 |
| scs-hal (Phase 4) | SCSCancellationToken.h, SCSError.h | 资源生命周期取消、异常传递 |
| scs-core (Phase 5) | 全部 | 完整依赖 |
| scs-ui (Phase 6) | SCSLog.h, SCSTypes.h | 日志显示、数据类型 |

**CMake 链接方式**：
```cmake
target_link_libraries(scs-xxx PRIVATE scs-sdk)  # 或 PUBLIC（若头文件暴露 SDK 类型）
```

---

## 8. 文件清单与依赖图

```
scs-sdk/include/scs/sdk/SCSMacros.h     ← 无依赖（纯宏）
scs-sdk/include/scs/sdk/SCSTypes.h      ← <cstdint>, <string>, <vector>, <memory>
scs-sdk/include/scs/sdk/SCSError.h      ← <stdexcept>, <string>
scs-sdk/include/scs/sdk/SCSLog.h        ← <string>, <memory>, <functional>
scs-sdk/include/scs/sdk/SCSCancellationToken.h ← <atomic>, <functional>, <memory>, <vector>, <mutex>
scs-sdk/include/scs/sdk/SCSVersion.h.in ← 无依赖（CMake 生成）

scs-sdk/src/SCSLog.cpp                  ← SCSLog.h, <iostream>, <chrono>, <iomanip>, <sstream>
scs-sdk/src/SCSCancellationToken.cpp    ← SCSCancellationToken.h, SCSError.h
```

**无循环依赖**：SDK 内部头文件之间不存在相互 include 关系。

---

## 9. 验收标准

- [ ] CMake configure 通过（零 WARNING）
- [ ] cmake --build 编译通过（零错误零警告）
- [ ] libscs-sdk.a 静态库成功生成
- [ ] SCSVersion.h 正确生成（包含 1.0.0 版本号）
- [ ] ctest 全部 10 个用例通过
- [ ] 旧代码已归档至 _legacy/，不参与构建
