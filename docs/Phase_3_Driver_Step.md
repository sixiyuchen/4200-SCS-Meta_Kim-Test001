# Phase 3: scs-driver 驱动层 — 阶段设计文档

| 项目 | 值 |
|------|------|
| 文档编号 | SCS-PHASE-003 |
| 阶段 | Phase 3 / Task 5 |
| 覆盖设计编号 | SCS-DR-DRV-01 ~ SCS-DR-DRV-10（基于 SCS-DR-RES-12/13/14 细化） |
| 前置阶段 | Phase 1（scs-sdk 横切支撑）、Phase 2（scs-spi 接口规范） |
| 追溯需求 | SCS-FR-SYS-01、SCS-FR-SYS-02、SCS-FR-SYS-03、SCS-FR-SYS-05、SCS-FR-SYS-07、SCS-NFR-01、SCS-NFR-02、SCS-NFR-03、SCS-NFR-22、SCS-NFR-23 |
| 版本 | v1.0 |
| 日期 | 2026-05-27 |

---

## 1. 阶段目标

在 Phase 1（scs-sdk 横切支撑）与 Phase 2（scs-spi 接口规范）已就绪的基础上，建立 SCS 平台的 **驱动层（Layer 1，scs-driver）**。本阶段目标是：

- 提供 **PXIe 总线通信抽象接口** `IPXIeBus`，封装板卡发现、寄存器 I/O、DMA、中断四类原子能力；
- 提供 **后端工厂** `PXIeBusFactory`，基于编译期 CMake 选项（`SCS_PXIE_BACKEND=mock|linux|win-sdk`）选择具体后端；
- 提供 **完整的 Mock 后端**（`PXIeBusMock`）：内置 4 SMU + 1 CVU + 2 PMU + 1 RPM 默认板卡注册表，支持寄存器读写模拟、DMA 异步回放、中断注入与故障注入，使无硬件 CI/CD 与本地开发完全可用；
- 提供 **Linux 后端骨架**（`PXIeBusLinux`）：方法签名完整但实现返回 `ErrorCode::DriverNotReady` + qWarning，留待 Phase 4+ 实机适配；
- 通过 **编译期后端选择**（非运行时分支），对齐 SCS-NFR-03 "一套源码三架构编译"；
- 驱动层错误码空间限定为 **3000~3999**（沿用 scs-sdk `ErrorCode` 枚举的 Driver 段）。

本阶段为 MVP 阶段，单阶段新增源文件 ≤ 10 个，先实现"核心接口 + Mock 后端 + Linux 骨架"，不引入 Windows SDK 后端（后端可在 Phase 4 之后按需补充）。

---

## 2. 架构位置与上下游关系

### 2.1 五层架构定位

```
┌─────────────────────────────────────────────────────────┐
│ Layer 4: UI / Layer 3: Plugins / Layer 2: HAL / Core    │  ← 不直接见 driver
└─────────────────────────────────────────────────────────┘
                          ↕  仅通过 IResource / IResourceManager 间接使用
┌─────────────────────────────────────────────────────────┐
│ Layer 2: scs-hal                                        │  ← Phase 4 实现
│   IResource 实现：ISMUResource / ICVUResource / IPMUResource │
│   通过 IPXIeBus 调用底层硬件                               │
└─────────────────────────────────────────────────────────┘
                          ↕  IPXIeBus（本阶段产出）
┌─────────────────────────────────────────────────────────┐
│ Layer 1: scs-driver  ← 本阶段                           │
│   IPXIeBus 抽象 + PXIeBusFactory + Mock/Linux 后端      │
└─────────────────────────────────────────────────────────┘
                          ↕  内核驱动 / 模拟器
┌─────────────────────────────────────────────────────────┐
│ OS Kernel: /dev/pxie* （Linux）/ Windows PXIe SDK / 内存 │
└─────────────────────────────────────────────────────────┘
```

### 2.2 与前后阶段的关系

| 维度 | 关联模块 | 接口/类型 | 说明 |
|------|---------|----------|------|
| 向下依赖 | scs-sdk（Phase 1） | `ErrorCode`、`SCSException`、`Log/SCS_LOG_*`、`SCS_DISABLE_COPY_MOVE`、`SCS_PLATFORM_*` | 错误码、日志、宏 |
| 横向依赖 | Qt5::Core | `QString`、`QStringList`、`QList`、`QHash`、`QMutex`、`QThread`、`QDebug`、`QPair` | 容器与线程原语 |
| 向上被依赖 | scs-hal（Phase 4） | `IPXIeBus`、`PXIeBusFactory`、`PxieBoardDescriptor`、`BoardKind` | 通过 `std::unique_ptr<IPXIeBus>` 注入 |
| 显式不依赖 | scs-spi | — | **驱动层禁止依赖 scs-spi**；`IResource/IResourceManager` 由 HAL 层负责实现，与本层解耦 |
| 显式不依赖 | scs-core / scs-plugins / scs-ui | — | 同上 |

> **关键约束**：scs-driver 是平台最底层模块，**仅依赖 scs-sdk + Qt5::Core + 标准库**。任何 scs-spi/scs-hal/scs-core 的反向依赖都属于设计违规，CMake 配置中必须禁止 `target_link_libraries(scs-driver ... scs-spi)`。

---

## 3. 目录结构与文件清单

### 3.1 MVP 阶段文件规划（共 8 个新文件 + 1 个根 CMake 修改）

```
SCS-Platform/
├── CMakeLists.txt                                # ← 修改（新增 add_subdirectory(scs-driver)）
└── scs-driver/
    ├── CMakeLists.txt                            # 1. 构建脚本（含 SCS_PXIE_BACKEND 选项处理）
    ├── include/scs/driver/
    │   ├── IPXIeBus.h                            # 2. 核心接口（含 BoardKind、PxieBoardDescriptor、回调类型别名）
    │   └── PXIeBusFactory.h                      # 3. 工厂头文件
    └── src/
        ├── PXIeBusFactory.cpp                    # 4. 工厂实现（编译期分支创建后端实例）
        ├── mock/
        │   ├── PXIeBusMock.h                     # 5. Mock 后端声明
        │   └── PXIeBusMock.cpp                   # 6. Mock 后端实现（含板卡表/寄存器表/故障注入）
        └── linux/
            ├── PXIeBusLinux.h                    # 7. Linux 后端声明（骨架）
            └── PXIeBusLinux.cpp                  # 8. Linux 后端骨架实现（TODO 占位）
```

**文件总数**：8 个新源文件 + 1 个根 CMake 修改 = 9 项变更。

### 3.2 Phase 4+ 预留扩展槽位（本阶段不实现）

```
scs-driver/src/win-sdk/                           # Windows 4200A SDK 桥接（P2 优先级）
scs-driver/src/loongson/                          # 龙芯定制后端（如需要）
scs-driver/src/common/PXIeErrorMap.cpp            # 后端错误码到 ErrorCode 的统一映射
tests/test_driver_mock.cpp                        # Mock 后端单元测试（在 Phase 3 验证阶段使用）
```

---

## 4. 详细接口设计（完整可编译代码）

### 4.1 IPXIeBus.h — 核心抽象接口

**设计编号**：SCS-DR-DRV-01（IPXIeBus 抽象）、SCS-DR-DRV-02（板卡描述符）、SCS-DR-DRV-03（DMA 与中断回调）  
**命名空间**：`scs::driver`  
**追溯需求**：[SCS-FR-SYS-01]、[SCS-FR-SYS-02]、[SCS-FR-SYS-05]、[SCS-NFR-01]、[SCS-NFR-23]

#### 4.1.1 #include 依赖

```
scs-driver/include/scs/driver/IPXIeBus.h
  └─→ <QtCore/QString>           // backendName / lastErrorMessage
  └─→ <QtCore/QStringList>       // capabilities / negotiateCapabilities
  └─→ <QtCore/QList>             // discover 返回容器
  └─→ <cstdint>                  // uint8_t / uint16_t / uint32_t
  └─→ <cstddef>                  // size_t
  └─→ <functional>               // std::function（回调类型别名）
  └─→ <memory>                   // 暂用，留作 unique_ptr 传递
  └─→ scs/sdk/SCSError.h         // ErrorCode（来自 scs-sdk）
```

> 设计要点：本头文件**不引用 Qt5 GUI 组件**、**不引用 scs-spi 任何头文件**，符合层级单向依赖约束。

#### 4.1.2 完整代码

```cpp
/**
 * @file IPXIeBus.h
 * @brief PXIe 总线通信抽象接口（Layer 1 驱动层公共契约）
 *
 * 设计编号: SCS-DR-DRV-01 (IPXIeBus 抽象)
 *           SCS-DR-DRV-02 (板卡描述符)
 *           SCS-DR-DRV-03 (DMA 与中断回调)
 * 追溯需求: [SCS-FR-SYS-01] PXIe 板卡自动枚举
 *           [SCS-FR-SYS-02] 寄存器读写
 *           [SCS-FR-SYS-05] DMA 数据传输
 *           [SCS-NFR-01]    目标操作系统（中标麒麟 V10）
 *           [SCS-NFR-23]    插件式硬件驱动
 *
 * IPXIeBus 是 SCS 驱动层（scs-driver）暴露给硬件抽象层（scs-hal）的
 * 唯一公共契约，封装四类原子能力：
 *   1. 总线生命周期（open / close）
 *   2. 板卡发现与能力协商（discover / negotiateCapabilities）
 *   3. 寄存器与 DMA 数据通路（readRegister / writeRegister / readBlock / writeBlock / startDma / abortDma）
 *   4. 中断与时钟同步（registerInterrupt / setReferenceClock / synchronizedReset）
 *
 * 后端实现策略（编译期选择，无运行时分支）：
 *   - SCS_PXIE_BACKEND=mock     → PXIeBusMock      （CI/CD 与无硬件开发）
 *   - SCS_PXIE_BACKEND=linux    → PXIeBusLinux     （中标麒麟/x86_64/aarch64 实机）
 *   - SCS_PXIE_BACKEND=win-sdk  → PXIeBusWinSdk    （Phase 4+ 预留）
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <QtCore/QString>
#include <QtCore/QStringList>
#include <QtCore/QList>
#include <cstdint>
#include <cstddef>
#include <functional>
#include <memory>

#include <scs/sdk/SCSError.h>

namespace scs::driver {

// ─────────────────────────────────────────────────────────
// 4.1.A 板卡类别与描述符
// ─────────────────────────────────────────────────────────

/**
 * @enum BoardKind
 * @brief 板卡类别（驱动层视角，与 HAL 的 ResourceType 解耦）
 *
 * 驱动层不关心 SMU / CVU / PMU 之间的能力差异，仅按板卡固件描述符
 * 的 vendorId/deviceId 解析为 BoardKind 标签，便于 HAL 层后续映射。
 *
 * 默认值 Unknown（=0）保证 PxieBoardDescriptor 的零初始化语义合法。
 */
enum class BoardKind : int {
    Unknown = 0,  ///< 未识别（vendorId/deviceId 不在已知映射表中）
    Smu     = 1,  ///< Source-Measure Unit
    Cvu     = 2,  ///< Capacitance-Voltage Unit
    Pmu     = 3,  ///< Pulse Measure Unit
    Pgu     = 4,  ///< Pulse Generator Unit
    Rpm     = 5,  ///< Remote PreAmp/Switch Module
    Preamp  = 6,  ///< 4200-PA 前置放大器
    Chassis = 7,  ///< 机箱控制器
    Switch  = 8   ///< 开关矩阵
};

/**
 * @struct PxieBoardDescriptor
 * @brief 板卡描述（PCI 配置空间 + 固件描述符的合并视图）
 *
 * 由 IPXIeBus::discover() 在板卡枚举阶段填充，HAL 层按 kind 字段
 * 选择对应的 IResource 实现进行包装。
 */
struct PxieBoardDescriptor {
    int          busIndex     = -1;                ///< PXIe 机箱编号（多机箱场景，单机箱默认 0）
    int          slot         = -1;                ///< PXIe 槽位号（1..N，0 保留给机箱控制器）
    uint16_t     vendorId     = 0;                 ///< PCI Vendor ID
    uint16_t     deviceId     = 0;                 ///< PCI Device ID
    uint32_t     revision     = 0;                 ///< 板卡硬件 revision
    BoardKind    kind         = BoardKind::Unknown;///< 解析后的板卡类别
    QString      model;                            ///< 型号字符串（如 "4200-SMU" / "4210-CVU"）
    QString      firmware;                         ///< 固件版本字符串（如 "FW 1.2.7"）
    QString      serialNumber;                     ///< 板卡序列号
    QStringList  capabilities;                     ///< 能力标签（如 "PA","HighPower","RPM","DMA64"）
};

// ─────────────────────────────────────────────────────────
// 4.1.B 回调类型别名
// ─────────────────────────────────────────────────────────

/**
 * @typedef DmaCompletionCallback
 * @brief DMA 传输完成回调
 *
 * 触发时机：
 *   - 成功：errorCode == ErrorCode::Success，data 指向 host 缓冲区，size 为实际传输字节数；
 *   - 失败：errorCode != Success，data 可能为 nullptr，size 可能为 0。
 *
 * 线程模型：在驱动后端的 IO 线程中触发，回调内部不应阻塞主线程；
 * 实现侧应注意：data 指针生命周期仅在回调内有效，调用方需立即拷贝。
 *
 * @param errorCode 完成状态（Success / Driver* / Cancelled / Timeout）
 * @param data      数据缓冲区只读视图（host 缓冲区）
 * @param size      实际传输的字节数
 */
using DmaCompletionCallback =
    std::function<void(scs::ErrorCode errorCode, const uint8_t* data, std::size_t size)>;

/**
 * @typedef InterruptCallback
 * @brief 板卡中断回调
 *
 * 触发时机：板卡中断线断言、事件触发寄存器置位时由后端 IO 线程调用。
 *
 * @param interruptId 中断标识（由 registerInterrupt 时声明的 ID，
 *                    支持业务自定义编号或固件预定义中断号）
 */
using InterruptCallback = std::function<void(uint32_t interruptId)>;

// ─────────────────────────────────────────────────────────
// 4.1.C IPXIeBus 接口
// ─────────────────────────────────────────────────────────

/**
 * @class IPXIeBus
 * @brief PXIe 总线抽象接口（纯虚）
 *
 * 实现要求：
 *   - 派生类必须保证 open() 之后才能调用其余 I/O 方法；
 *   - 状态查询方法（isOpen / lastErrorCode / lastErrorMessage / backendName）
 *     可在任意时刻调用，必须线程安全；
 *   - 寄存器 I/O 与 DMA 方法允许多线程调用，由实现侧负责加锁；
 *   - 析构时若 isOpen() 仍为 true，实现应自动调用 close()。
 *
 * 错误码约定：所有方法在内部错误时返回 ErrorCode::Driver* 段（3000~3999）；
 * 调用方可通过 lastErrorMessage() 获取人类可读的错误描述。
 */
class IPXIeBus {
public:
    virtual ~IPXIeBus() = default;

    // ─── 4.1.C.1 总线生命周期 ───

    /**
     * @brief 打开总线（加载驱动、申请内核资源、复位板卡）
     * @return Success / DriverNotReady / DriverHardwareError
     */
    virtual scs::ErrorCode open() = 0;

    /**
     * @brief 关闭总线（释放内核资源、注销中断、停止 DMA）
     * @return Success / DriverCommError
     *
     * close() 应保证幂等：重复调用不返回错误。
     */
    virtual scs::ErrorCode close() = 0;

    /**
     * @brief 查询当前总线是否已打开
     * @return true=已打开；false=未打开或已关闭
     */
    virtual bool isOpen() const = 0;

    // ─── 4.1.C.2 板卡发现与能力协商 ───

    /**
     * @brief 枚举当前机箱内全部板卡
     * @param boardsOut [out] 板卡描述列表（按 slot 升序）
     * @return Success / DriverNotReady（总线未打开）/ DriverCommError
     */
    virtual scs::ErrorCode discover(QList<PxieBoardDescriptor>& boardsOut) = 0;

    /**
     * @brief 板卡能力协商
     * @param slot     板卡槽位号
     * @param capsOut  [out] 能力标签列表（如 ["proto:1.2","DMA64","LLEC"]）
     * @return Success / DriverNotReady / DriverCommError / ResourceNotFound
     */
    virtual scs::ErrorCode negotiateCapabilities(int slot, QStringList& capsOut) = 0;

    // ─── 4.1.C.3 寄存器 I/O ───

    /**
     * @brief 读取 32-bit 寄存器
     * @param slot     板卡槽位号
     * @param offset   寄存器字节偏移（4 字节对齐）
     * @param valueOut [out] 读出的 32-bit 值
     * @return Success / DriverCommError / OutOfRange
     */
    virtual scs::ErrorCode readRegister(int slot, uint32_t offset, uint32_t& valueOut) = 0;

    /**
     * @brief 写入 32-bit 寄存器
     * @param slot   板卡槽位号
     * @param offset 寄存器字节偏移（4 字节对齐）
     * @param value  待写入的 32-bit 值
     * @return Success / DriverCommError / OutOfRange
     */
    virtual scs::ErrorCode writeRegister(int slot, uint32_t offset, uint32_t value) = 0;

    /**
     * @brief 块读取（连续多寄存器或 BAR 内存区域）
     * @param slot       板卡槽位号
     * @param offset     起始字节偏移（4 字节对齐）
     * @param bufferOut  [out] 用户缓冲区指针（不得为 nullptr）
     * @param size       要读取的字节数（4 字节对齐）
     * @return Success / NullPointer / OutOfRange / DriverCommError
     */
    virtual scs::ErrorCode readBlock(int slot, uint32_t offset,
                                     uint8_t* bufferOut, std::size_t size) = 0;

    /**
     * @brief 块写入（连续多寄存器或 BAR 内存区域）
     * @param slot   板卡槽位号
     * @param offset 起始字节偏移（4 字节对齐）
     * @param data   用户数据指针（不得为 nullptr）
     * @param size   要写入的字节数（4 字节对齐）
     * @return Success / NullPointer / OutOfRange / DriverCommError
     */
    virtual scs::ErrorCode writeBlock(int slot, uint32_t offset,
                                      const uint8_t* data, std::size_t size) = 0;

    // ─── 4.1.C.4 DMA ───

    /**
     * @brief 启动 DMA 传输（异步）
     * @param slot     板卡槽位号
     * @param channel  DMA 通道号（0..N-1，N 来自 negotiateCapabilities）
     * @param buffer   host 端缓冲区（必须保活至 callback 触发或 abortDma 完成）
     * @param size     传输字节数
     * @param callback 完成回调（在驱动 IO 线程触发）
     * @return Success（已加入队列）/ DriverNotReady / OutOfRange / ResourceBusy
     */
    virtual scs::ErrorCode startDma(int slot, int channel,
                                    uint8_t* buffer, std::size_t size,
                                    DmaCompletionCallback callback) = 0;

    /**
     * @brief 中止 DMA 传输
     * @param slot    板卡槽位号
     * @param channel DMA 通道号
     * @return Success / DriverCommError / ResourceNotFound
     *
     * 实现应保证：abortDma 返回前回调一定不会再被触发；若回调已在 IO 线程
     * 中执行，必须等待其结束。
     */
    virtual scs::ErrorCode abortDma(int slot, int channel) = 0;

    // ─── 4.1.C.5 中断 ───

    /**
     * @brief 注册中断回调
     * @param slot         板卡槽位号
     * @param interruptId  中断 ID
     * @param callback     回调函数
     * @return Success / ResourceBusy（同 ID 已注册）/ ResourceNotFound
     */
    virtual scs::ErrorCode registerInterrupt(int slot, uint32_t interruptId,
                                             InterruptCallback callback) = 0;

    /**
     * @brief 注销中断回调
     * @param slot         板卡槽位号
     * @param interruptId  中断 ID
     * @return Success / ResourceNotFound
     */
    virtual scs::ErrorCode unregisterInterrupt(int slot, uint32_t interruptId) = 0;

    // ─── 4.1.C.6 时钟与同步 ───

    /**
     * @brief 选择参考时钟源
     * @param source 时钟源标识："InternalOsc" / "ChassisClk10MHz" / "ExternalClk"
     * @return Success / InvalidArgument / DriverCommError
     */
    virtual scs::ErrorCode setReferenceClock(const QString& source) = 0;

    /**
     * @brief 同步重置（将多板卡的 t=0 时刻对齐）
     * @param slots 待对齐的槽位列表（空列表表示对齐当前所有已 open 的板卡）
     * @return Success / DriverCommError / ResourceNotFound
     */
    virtual scs::ErrorCode synchronizedReset(const QList<int>& slots) = 0;

    // ─── 4.1.C.7 诊断 ───

    /// 最近一次错误码（线程安全）
    virtual scs::ErrorCode lastErrorCode() const = 0;

    /// 最近一次错误消息（线程安全）
    virtual QString lastErrorMessage() const = 0;

    /// 后端标识，用于日志/诊断（"mock" / "linux-pcie" / "win-sdk"）
    virtual QString backendName() const = 0;

protected:
    IPXIeBus() = default;
    IPXIeBus(const IPXIeBus&) = delete;
    IPXIeBus& operator=(const IPXIeBus&) = delete;
    IPXIeBus(IPXIeBus&&) = delete;
    IPXIeBus& operator=(IPXIeBus&&) = delete;
};

} // namespace scs::driver
```

---

### 4.2 PXIeBusFactory.h — 后端工厂头文件

**设计编号**：SCS-DR-DRV-04（编译期后端选择）  
**命名空间**：`scs::driver`  
**追溯需求**：[SCS-NFR-03]、[SCS-NFR-22]

#### 4.2.1 #include 依赖

```
scs-driver/include/scs/driver/PXIeBusFactory.h
  └─→ <memory>                              // std::unique_ptr
  └─→ <QtCore/QString>                      // currentBackendName 返回值
  └─→ scs/driver/IPXIeBus.h                 // IPXIeBus 接口
```

#### 4.2.2 完整代码

```cpp
/**
 * @file PXIeBusFactory.h
 * @brief PXIe 总线后端工厂（编译期选择）
 *
 * 设计编号: SCS-DR-DRV-04 (编译期后端选择)
 * 追溯需求: [SCS-NFR-03] 一套源码三架构编译
 *           [SCS-NFR-22] 模块化架构
 *
 * 工厂函数根据 CMake 选项 SCS_PXIE_BACKEND 编译期生成对应实例：
 *   - mock      → 创建 PXIeBusMock
 *   - linux     → 创建 PXIeBusLinux
 *   - win-sdk   → 创建 PXIeBusWinSdk（Phase 4+ 预留）
 *
 * 同一构建产物中只链接一个后端，运行时无 if/switch 分支。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <memory>
#include <QtCore/QString>

#include <scs/driver/IPXIeBus.h>

namespace scs::driver {

/**
 * @class PXIeBusFactory
 * @brief PXIe 总线工厂（仅静态方法，无实例）
 */
class PXIeBusFactory {
public:
    /**
     * @brief 创建当前编译期所选后端的 IPXIeBus 实例
     * @return 新实例的所有权转移给调用方；构造失败时返回 nullptr
     *
     * 调用方需自行调用 open() 以激活总线。
     */
    static std::unique_ptr<IPXIeBus> create();

    /**
     * @brief 返回当前编译期后端名称
     * @return "mock" / "linux-pcie" / "win-sdk"
     *
     * 与 IPXIeBus::backendName() 返回值一致，但可在 create() 之前调用，
     * 用于诊断日志与启动横幅。
     */
    static QString currentBackendName();

private:
    PXIeBusFactory() = delete;
    ~PXIeBusFactory() = delete;
};

} // namespace scs::driver
```

---

### 4.3 PXIeBusFactory.cpp — 后端工厂实现

**设计编号**：SCS-DR-DRV-04  
**追溯需求**：[SCS-NFR-03]

#### 4.3.1 #include 依赖

```
scs-driver/src/PXIeBusFactory.cpp
  └─→ scs/driver/PXIeBusFactory.h
  └─→ scs/sdk/SCSLog.h
  └─→ （编译期分支）"mock/PXIeBusMock.h" 或 "linux/PXIeBusLinux.h"
```

#### 4.3.2 完整代码

```cpp
/**
 * @file PXIeBusFactory.cpp
 * @brief PXIe 总线后端工厂实现
 *
 * 设计编号: SCS-DR-DRV-04
 *
 * 通过 CMake 在编译命令行注入 SCS_PXIE_BACKEND_MOCK / _LINUX / _WIN_SDK
 * 三个互斥宏；本文件根据宏选择性 include 后端头文件并实例化。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/driver/PXIeBusFactory.h>
#include <scs/sdk/SCSLog.h>

#if defined(SCS_PXIE_BACKEND_MOCK)
    #include "mock/PXIeBusMock.h"
#elif defined(SCS_PXIE_BACKEND_LINUX)
    #include "linux/PXIeBusLinux.h"
#elif defined(SCS_PXIE_BACKEND_WIN_SDK)
    #error "win-sdk backend not implemented in MVP Phase 3"
#else
    #error "SCS_PXIE_BACKEND macro not defined; please configure with -DSCS_PXIE_BACKEND=mock|linux"
#endif

namespace scs::driver {

std::unique_ptr<IPXIeBus> PXIeBusFactory::create() {
#if defined(SCS_PXIE_BACKEND_MOCK)
    SCS_LOG_INFO("scs-driver", "Creating PXIeBusMock backend");
    return std::make_unique<PXIeBusMock>();
#elif defined(SCS_PXIE_BACKEND_LINUX)
    SCS_LOG_INFO("scs-driver", "Creating PXIeBusLinux backend");
    return std::make_unique<PXIeBusLinux>();
#else
    return nullptr;
#endif
}

QString PXIeBusFactory::currentBackendName() {
#if defined(SCS_PXIE_BACKEND_MOCK)
    return QStringLiteral("mock");
#elif defined(SCS_PXIE_BACKEND_LINUX)
    return QStringLiteral("linux-pcie");
#else
    return QStringLiteral("unknown");
#endif
}

} // namespace scs::driver
```

---

### 4.4 PXIeBusMock.h — Mock 后端声明

**设计编号**：SCS-DR-DRV-05（Mock 后端）、SCS-DR-DRV-06（板卡注册表）、SCS-DR-DRV-07（故障注入）  
**命名空间**：`scs::driver`  
**追溯需求**：[SCS-NFR-22]、[SCS-NFR-23]、[SCS-FR-SYS-07]

#### 4.4.1 #include 依赖

```
scs-driver/src/mock/PXIeBusMock.h
  └─→ scs/driver/IPXIeBus.h
  └─→ <QtCore/QHash>                        // 寄存器表
  └─→ <QtCore/QPair>                        // QHash key
  └─→ <QtCore/QMutex>                       // 线程安全
  └─→ <QtCore/QString>
  └─→ <atomic>                              // open 状态
  └─→ <unordered_map>                       // 中断回调表
  └─→ <vector>                              // 故障注入队列
```

#### 4.4.2 完整代码

```cpp
/**
 * @file PXIeBusMock.h
 * @brief PXIe 总线 Mock 后端（无硬件 CI/CD 与本地开发使用）
 *
 * 设计编号: SCS-DR-DRV-05 (Mock 后端)
 *           SCS-DR-DRV-06 (板卡注册表)
 *           SCS-DR-DRV-07 (故障注入)
 * 追溯需求: [SCS-NFR-22] 模块化架构
 *           [SCS-NFR-23] 插件式硬件驱动
 *           [SCS-FR-SYS-07] 模拟器后端
 *
 * 默认配置：4 SMU + 1 CVU + 2 PMU + 1 RPM（共 8 块板卡，slot 1..8）。
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/driver/IPXIeBus.h>

#include <QtCore/QHash>
#include <QtCore/QPair>
#include <QtCore/QMutex>
#include <QtCore/QString>

#include <atomic>
#include <unordered_map>
#include <vector>

namespace scs::driver {

/**
 * @class PXIeBusMock
 * @brief IPXIeBus 的纯软件模拟实现
 *
 * 关键能力：
 *   - 板卡注册表：在构造时填充 4 SMU + 1 CVU + 2 PMU + 1 RPM
 *   - 寄存器表：QHash<QPair<slot, offset>, value> 模拟所有寄存器读写
 *   - DMA：在调用线程中同步触发回调（保留异步语义但简化实现），
 *          数据从 host buffer 复制（"loopback" 回放）
 *   - 中断：registerInterrupt 仅登记回调，testInjectInterrupt() 可手动触发
 *   - 故障注入：injectError(slot, errorCode) 使指定 slot 的下一次 I/O 返回错误
 *
 * 线程安全：所有 I/O 方法以 m_mutex 串行化；状态查询是 atomic。
 */
class PXIeBusMock final : public IPXIeBus {
public:
    PXIeBusMock();
    ~PXIeBusMock() override;

    // ─── 总线生命周期 ───
    scs::ErrorCode open() override;
    scs::ErrorCode close() override;
    bool isOpen() const override;

    // ─── 板卡发现与能力协商 ───
    scs::ErrorCode discover(QList<PxieBoardDescriptor>& boardsOut) override;
    scs::ErrorCode negotiateCapabilities(int slot, QStringList& capsOut) override;

    // ─── 寄存器 I/O ───
    scs::ErrorCode readRegister(int slot, uint32_t offset, uint32_t& valueOut) override;
    scs::ErrorCode writeRegister(int slot, uint32_t offset, uint32_t value) override;
    scs::ErrorCode readBlock(int slot, uint32_t offset,
                             uint8_t* bufferOut, std::size_t size) override;
    scs::ErrorCode writeBlock(int slot, uint32_t offset,
                              const uint8_t* data, std::size_t size) override;

    // ─── DMA ───
    scs::ErrorCode startDma(int slot, int channel,
                            uint8_t* buffer, std::size_t size,
                            DmaCompletionCallback callback) override;
    scs::ErrorCode abortDma(int slot, int channel) override;

    // ─── 中断 ───
    scs::ErrorCode registerInterrupt(int slot, uint32_t interruptId,
                                     InterruptCallback callback) override;
    scs::ErrorCode unregisterInterrupt(int slot, uint32_t interruptId) override;

    // ─── 时钟与同步 ───
    scs::ErrorCode setReferenceClock(const QString& source) override;
    scs::ErrorCode synchronizedReset(const QList<int>& slots) override;

    // ─── 诊断 ───
    scs::ErrorCode lastErrorCode() const override;
    QString lastErrorMessage() const override;
    QString backendName() const override;

    // ─── Mock 专用：测试钩子 ───

    /**
     * @brief 注入错误：使指定 slot 的下一次 I/O 调用返回指定错误码
     * @param slot      目标槽位号；-1 表示对所有 slot 生效
     * @param errorCode 注入的错误码（建议使用 Driver* 段）
     */
    void injectError(int slot, scs::ErrorCode errorCode);

    /**
     * @brief 清除所有已注入的错误
     */
    void clearInjectedErrors();

    /**
     * @brief 手动触发已注册的中断（仅 Mock 用，便于单元测试）
     * @param slot         槽位号
     * @param interruptId  中断 ID
     */
    void testInjectInterrupt(int slot, uint32_t interruptId);

    /**
     * @brief 替换默认板卡注册表（用于自定义测试场景）
     * @param boards 新板卡列表
     *
     * 仅在 isOpen() == false 时允许调用，否则忽略并设置 lastError。
     */
    void overrideBoardTable(const QList<PxieBoardDescriptor>& boards);

private:
    /// 注入构造默认 8 板卡注册表（4 SMU + 1 CVU + 2 PMU + 1 RPM）
    void buildDefaultBoardTable();

    /// 弹出并应用 slot 对应的注入错误（若有），返回应使用的错误码
    scs::ErrorCode consumeInjectedError(int slot);

    /// 设置 lastError（线程安全）
    void setLastError(scs::ErrorCode code, const QString& message);

private:
    mutable QMutex                m_mutex;
    std::atomic<bool>             m_open{false};

    QList<PxieBoardDescriptor>    m_boards;
    QHash<QPair<int, uint32_t>, uint32_t> m_registers;     ///< 寄存器表

    /// 中断回调表：key = (slot << 32) | interruptId
    std::unordered_map<uint64_t, InterruptCallback> m_interrupts;

    /// 故障注入队列：(slot, errorCode)，slot == -1 表示通配
    std::vector<std::pair<int, scs::ErrorCode>> m_injectedErrors;

    /// 诊断字段
    mutable QMutex                m_errMutex;
    scs::ErrorCode                m_lastError{scs::ErrorCode::Success};
    QString                       m_lastErrorMsg;

    QString                       m_referenceClock{"InternalOsc"};
};

} // namespace scs::driver
```

---

### 4.5 PXIeBusMock.cpp — Mock 后端实现

**设计编号**：SCS-DR-DRV-05/06/07  
**追溯需求**：[SCS-NFR-22]、[SCS-NFR-23]、[SCS-FR-SYS-07]

#### 4.5.1 #include 依赖

```
scs-driver/src/mock/PXIeBusMock.cpp
  └─→ "PXIeBusMock.h"
  └─→ scs/sdk/SCSLog.h
  └─→ <QtCore/QMutexLocker>
  └─→ <cstring>                             // memcpy
  └─→ <algorithm>                           // std::find_if
```

#### 4.5.2 完整代码

```cpp
/**
 * @file PXIeBusMock.cpp
 * @brief PXIe 总线 Mock 后端实现
 *
 * 设计编号: SCS-DR-DRV-05 / 06 / 07
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include "PXIeBusMock.h"

#include <scs/sdk/SCSLog.h>

#include <QtCore/QMutexLocker>
#include <cstring>
#include <algorithm>

namespace scs::driver {

namespace {
constexpr const char* kModule = "scs-driver/mock";

inline uint64_t makeIntrKey(int slot, uint32_t id) {
    return (static_cast<uint64_t>(slot) << 32) | id;
}

inline bool isAligned4(uint32_t v)  { return (v & 0x3u) == 0; }
inline bool isAligned4(std::size_t v) { return (v & 0x3u) == 0; }
} // namespace

// ─────────────────────────────────────────────────────────
// 构造与析构
// ─────────────────────────────────────────────────────────

PXIeBusMock::PXIeBusMock() {
    buildDefaultBoardTable();
}

PXIeBusMock::~PXIeBusMock() {
    if (m_open.load()) {
        (void)close();
    }
}

// ─────────────────────────────────────────────────────────
// 总线生命周期
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::open() {
    bool expected = false;
    if (!m_open.compare_exchange_strong(expected, true)) {
        return scs::ErrorCode::Success; // 幂等
    }
    SCS_LOG_INFO(kModule, "PXIeBusMock opened: 8 boards (4 SMU + 1 CVU + 2 PMU + 1 RPM)");
    setLastError(scs::ErrorCode::Success, {});
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::close() {
    bool expected = true;
    if (!m_open.compare_exchange_strong(expected, false)) {
        return scs::ErrorCode::Success; // 幂等
    }
    QMutexLocker lk(&m_mutex);
    m_interrupts.clear();
    m_injectedErrors.clear();
    SCS_LOG_INFO(kModule, "PXIeBusMock closed");
    return scs::ErrorCode::Success;
}

bool PXIeBusMock::isOpen() const {
    return m_open.load();
}

// ─────────────────────────────────────────────────────────
// 板卡发现与能力协商
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::discover(QList<PxieBoardDescriptor>& boardsOut) {
    if (!m_open.load()) {
        setLastError(scs::ErrorCode::DriverNotReady, "discover before open");
        return scs::ErrorCode::DriverNotReady;
    }
    QMutexLocker lk(&m_mutex);
    boardsOut = m_boards;
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::negotiateCapabilities(int slot, QStringList& capsOut) {
    if (!m_open.load()) {
        setLastError(scs::ErrorCode::DriverNotReady, "negotiateCapabilities before open");
        return scs::ErrorCode::DriverNotReady;
    }
    QMutexLocker lk(&m_mutex);
    auto it = std::find_if(m_boards.cbegin(), m_boards.cend(),
                           [slot](const PxieBoardDescriptor& d) { return d.slot == slot; });
    if (it == m_boards.cend()) {
        setLastError(scs::ErrorCode::ResourceNotFound,
                     QStringLiteral("slot %1 not found").arg(slot));
        return scs::ErrorCode::ResourceNotFound;
    }
    capsOut = it->capabilities;
    capsOut.prepend(QStringLiteral("proto:1.2"));
    return scs::ErrorCode::Success;
}

// ─────────────────────────────────────────────────────────
// 寄存器 I/O
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::readRegister(int slot, uint32_t offset, uint32_t& valueOut) {
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    if (!isAligned4(offset)) {
        setLastError(scs::ErrorCode::OutOfRange, "register offset not 4B aligned");
        return scs::ErrorCode::OutOfRange;
    }
    QMutexLocker lk(&m_mutex);
    if (auto code = consumeInjectedError(slot); code != scs::ErrorCode::Success) {
        return code;
    }
    valueOut = m_registers.value(qMakePair(slot, offset), 0u);
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::writeRegister(int slot, uint32_t offset, uint32_t value) {
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    if (!isAligned4(offset)) {
        setLastError(scs::ErrorCode::OutOfRange, "register offset not 4B aligned");
        return scs::ErrorCode::OutOfRange;
    }
    QMutexLocker lk(&m_mutex);
    if (auto code = consumeInjectedError(slot); code != scs::ErrorCode::Success) {
        return code;
    }
    m_registers.insert(qMakePair(slot, offset), value);
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::readBlock(int slot, uint32_t offset,
                                      uint8_t* bufferOut, std::size_t size) {
    if (!bufferOut)            return scs::ErrorCode::NullPointer;
    if (!m_open.load())        return scs::ErrorCode::DriverNotReady;
    if (!isAligned4(offset) || !isAligned4(size)) {
        setLastError(scs::ErrorCode::OutOfRange, "block offset/size not 4B aligned");
        return scs::ErrorCode::OutOfRange;
    }
    QMutexLocker lk(&m_mutex);
    if (auto code = consumeInjectedError(slot); code != scs::ErrorCode::Success) {
        return code;
    }
    for (std::size_t i = 0; i < size; i += 4) {
        const uint32_t v = m_registers.value(qMakePair(slot, offset + static_cast<uint32_t>(i)), 0u);
        std::memcpy(bufferOut + i, &v, 4);
    }
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::writeBlock(int slot, uint32_t offset,
                                       const uint8_t* data, std::size_t size) {
    if (!data)                 return scs::ErrorCode::NullPointer;
    if (!m_open.load())        return scs::ErrorCode::DriverNotReady;
    if (!isAligned4(offset) || !isAligned4(size)) {
        setLastError(scs::ErrorCode::OutOfRange, "block offset/size not 4B aligned");
        return scs::ErrorCode::OutOfRange;
    }
    QMutexLocker lk(&m_mutex);
    if (auto code = consumeInjectedError(slot); code != scs::ErrorCode::Success) {
        return code;
    }
    for (std::size_t i = 0; i < size; i += 4) {
        uint32_t v = 0;
        std::memcpy(&v, data + i, 4);
        m_registers.insert(qMakePair(slot, offset + static_cast<uint32_t>(i)), v);
    }
    return scs::ErrorCode::Success;
}

// ─────────────────────────────────────────────────────────
// DMA
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::startDma(int slot, int channel,
                                     uint8_t* buffer, std::size_t size,
                                     DmaCompletionCallback callback) {
    if (!buffer)        return scs::ErrorCode::NullPointer;
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    if (channel < 0 || channel > 7) {
        setLastError(scs::ErrorCode::OutOfRange, "DMA channel out of range");
        return scs::ErrorCode::OutOfRange;
    }
    {
        QMutexLocker lk(&m_mutex);
        if (auto code = consumeInjectedError(slot); code != scs::ErrorCode::Success) {
            if (callback) callback(code, nullptr, 0);
            return code;
        }
    }
    // Mock 策略：直接同步回调（数据来自 host buffer 自身 = loopback）
    if (callback) {
        callback(scs::ErrorCode::Success, buffer, size);
    }
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::abortDma(int slot, int channel) {
    SCS_UNUSED(slot);
    SCS_UNUSED(channel);
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    return scs::ErrorCode::Success; // mock 同步 DMA 永远已完成
}

// ─────────────────────────────────────────────────────────
// 中断
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::registerInterrupt(int slot, uint32_t interruptId,
                                              InterruptCallback callback) {
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    QMutexLocker lk(&m_mutex);
    const auto key = makeIntrKey(slot, interruptId);
    if (m_interrupts.find(key) != m_interrupts.end()) {
        setLastError(scs::ErrorCode::ResourceBusy, "interrupt already registered");
        return scs::ErrorCode::ResourceBusy;
    }
    m_interrupts.emplace(key, std::move(callback));
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::unregisterInterrupt(int slot, uint32_t interruptId) {
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    QMutexLocker lk(&m_mutex);
    const auto key = makeIntrKey(slot, interruptId);
    auto it = m_interrupts.find(key);
    if (it == m_interrupts.end()) {
        setLastError(scs::ErrorCode::ResourceNotFound, "interrupt not registered");
        return scs::ErrorCode::ResourceNotFound;
    }
    m_interrupts.erase(it);
    return scs::ErrorCode::Success;
}

// ─────────────────────────────────────────────────────────
// 时钟与同步
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::setReferenceClock(const QString& source) {
    static const QStringList kAllowed = {
        QStringLiteral("InternalOsc"),
        QStringLiteral("ChassisClk10MHz"),
        QStringLiteral("ExternalClk")
    };
    if (!kAllowed.contains(source)) {
        setLastError(scs::ErrorCode::InvalidArgument,
                     QStringLiteral("unsupported clock source: ") + source);
        return scs::ErrorCode::InvalidArgument;
    }
    QMutexLocker lk(&m_mutex);
    m_referenceClock = source;
    return scs::ErrorCode::Success;
}

scs::ErrorCode PXIeBusMock::synchronizedReset(const QList<int>& slots) {
    if (!m_open.load()) return scs::ErrorCode::DriverNotReady;
    QMutexLocker lk(&m_mutex);
    // Mock 策略：清空指定 slot 的寄存器表
    if (slots.isEmpty()) {
        m_registers.clear();
        return scs::ErrorCode::Success;
    }
    for (auto it = m_registers.begin(); it != m_registers.end(); ) {
        if (slots.contains(it.key().first)) {
            it = m_registers.erase(it);
        } else {
            ++it;
        }
    }
    return scs::ErrorCode::Success;
}

// ─────────────────────────────────────────────────────────
// 诊断
// ─────────────────────────────────────────────────────────

scs::ErrorCode PXIeBusMock::lastErrorCode() const {
    QMutexLocker lk(&m_errMutex);
    return m_lastError;
}

QString PXIeBusMock::lastErrorMessage() const {
    QMutexLocker lk(&m_errMutex);
    return m_lastErrorMsg;
}

QString PXIeBusMock::backendName() const {
    return QStringLiteral("mock");
}

// ─────────────────────────────────────────────────────────
// Mock 专用钩子
// ─────────────────────────────────────────────────────────

void PXIeBusMock::injectError(int slot, scs::ErrorCode errorCode) {
    QMutexLocker lk(&m_mutex);
    m_injectedErrors.emplace_back(slot, errorCode);
}

void PXIeBusMock::clearInjectedErrors() {
    QMutexLocker lk(&m_mutex);
    m_injectedErrors.clear();
}

void PXIeBusMock::testInjectInterrupt(int slot, uint32_t interruptId) {
    InterruptCallback cb;
    {
        QMutexLocker lk(&m_mutex);
        auto it = m_interrupts.find(makeIntrKey(slot, interruptId));
        if (it == m_interrupts.end()) return;
        cb = it->second;
    }
    if (cb) cb(interruptId);
}

void PXIeBusMock::overrideBoardTable(const QList<PxieBoardDescriptor>& boards) {
    if (m_open.load()) {
        setLastError(scs::ErrorCode::ResourceBusy,
                     "overrideBoardTable rejected while bus is open");
        return;
    }
    QMutexLocker lk(&m_mutex);
    m_boards = boards;
}

// ─────────────────────────────────────────────────────────
// 私有辅助
// ─────────────────────────────────────────────────────────

void PXIeBusMock::buildDefaultBoardTable() {
    auto make = [](int slot, BoardKind kind, const QString& model,
                   uint16_t did, const QStringList& caps) {
        PxieBoardDescriptor d;
        d.busIndex     = 0;
        d.slot         = slot;
        d.vendorId     = 0x10E5; // 自定义虚拟 vendor
        d.deviceId     = did;
        d.revision     = 1;
        d.kind         = kind;
        d.model        = model;
        d.firmware     = QStringLiteral("mock-fw-1.2");
        d.serialNumber = QStringLiteral("MOCK-%1").arg(slot, 4, 10, QLatin1Char('0'));
        d.capabilities = caps;
        return d;
    };

    m_boards.clear();
    m_boards << make(1, BoardKind::Smu, QStringLiteral("4200-SMU"),  0x4200, {"IV-sweep","Pulse"})
             << make(2, BoardKind::Smu, QStringLiteral("4200-SMU"),  0x4200, {"IV-sweep","Pulse"})
             << make(3, BoardKind::Smu, QStringLiteral("4210-SMU"),  0x4210, {"IV-sweep","Pulse","HighPower"})
             << make(4, BoardKind::Smu, QStringLiteral("4210-SMU"),  0x4210, {"IV-sweep","Pulse","HighPower"})
             << make(5, BoardKind::Cvu, QStringLiteral("4210-CVU"),  0x4211, {"CVU","ACBias"})
             << make(6, BoardKind::Pmu, QStringLiteral("4225-PMU"),  0x4225, {"Pulse","WaveformCapture"})
             << make(7, BoardKind::Pmu, QStringLiteral("4225-PMU"),  0x4225, {"Pulse","WaveformCapture"})
             << make(8, BoardKind::Rpm, QStringLiteral("4225-RPM"),  0x4226, {"RPM","SwitchPMU"});
}

scs::ErrorCode PXIeBusMock::consumeInjectedError(int slot) {
    for (auto it = m_injectedErrors.begin(); it != m_injectedErrors.end(); ++it) {
        if (it->first == slot || it->first == -1) {
            const auto code = it->second;
            m_injectedErrors.erase(it);
            QMutexLocker el(&m_errMutex);
            m_lastError = code;
            m_lastErrorMsg = QStringLiteral("injected error on slot %1").arg(slot);
            return code;
        }
    }
    return scs::ErrorCode::Success;
}

void PXIeBusMock::setLastError(scs::ErrorCode code, const QString& message) {
    QMutexLocker lk(&m_errMutex);
    m_lastError = code;
    m_lastErrorMsg = message;
}

} // namespace scs::driver
```

---

### 4.6 PXIeBusLinux.h — Linux 后端骨架声明

**设计编号**：SCS-DR-DRV-08（Linux 后端骨架）  
**命名空间**：`scs::driver`  
**追溯需求**：[SCS-NFR-01]、[SCS-NFR-02]、[SCS-NFR-03]

#### 4.6.1 #include 依赖

```
scs-driver/src/linux/PXIeBusLinux.h
  └─→ scs/driver/IPXIeBus.h
  └─→ <atomic>
  └─→ <QtCore/QString>
  └─→ <QtCore/QMutex>
```

#### 4.6.2 完整代码

```cpp
/**
 * @file PXIeBusLinux.h
 * @brief Linux PCIe 后端骨架（中标麒麟 V10 / x86_64 / aarch64）
 *
 * 设计编号: SCS-DR-DRV-08 (Linux 后端骨架)
 * 追溯需求: [SCS-NFR-01] 目标操作系统（中标麒麟 V10）
 *           [SCS-NFR-02] 多 CPU 架构支持
 *           [SCS-NFR-03] 一套源码三架构编译
 *
 * 本头文件在 MVP Phase 3 阶段仅提供方法签名骨架，所有方法返回
 * ErrorCode::DriverNotReady，留待 Phase 4+ 实机适配时填充。
 *
 * 实现路线图：
 *   1. 通过 libpciaccess / pciutils 枚举 vendor=10E5 的 PCIe 设备
 *   2. 通过 ioctl 与内核驱动 /dev/pxie0 交互完成 BAR 映射
 *   3. 用 mmap 映射 BAR0/BAR1 实现 readRegister / writeRegister
 *   4. 用 IOCTL_SETUP_DMA + 异步 IO 线程实现 startDma
 *   5. 用 epoll 监听 eventfd 实现中断分发
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#pragma once

#include <scs/driver/IPXIeBus.h>

#include <QtCore/QString>
#include <QtCore/QMutex>

#include <atomic>

namespace scs::driver {

/**
 * @class PXIeBusLinux
 * @brief Linux PCIe 实机后端（骨架）
 *
 * MVP 阶段：所有方法返回 DriverNotReady + qWarning("Not implemented")。
 * Phase 4+ 阶段：替换为 mmap/ioctl/eventfd 真实实现。
 */
class PXIeBusLinux final : public IPXIeBus {
public:
    PXIeBusLinux();
    ~PXIeBusLinux() override;

    scs::ErrorCode open() override;
    scs::ErrorCode close() override;
    bool isOpen() const override;

    scs::ErrorCode discover(QList<PxieBoardDescriptor>& boardsOut) override;
    scs::ErrorCode negotiateCapabilities(int slot, QStringList& capsOut) override;

    scs::ErrorCode readRegister(int slot, uint32_t offset, uint32_t& valueOut) override;
    scs::ErrorCode writeRegister(int slot, uint32_t offset, uint32_t value) override;
    scs::ErrorCode readBlock(int slot, uint32_t offset,
                             uint8_t* bufferOut, std::size_t size) override;
    scs::ErrorCode writeBlock(int slot, uint32_t offset,
                              const uint8_t* data, std::size_t size) override;

    scs::ErrorCode startDma(int slot, int channel,
                            uint8_t* buffer, std::size_t size,
                            DmaCompletionCallback callback) override;
    scs::ErrorCode abortDma(int slot, int channel) override;

    scs::ErrorCode registerInterrupt(int slot, uint32_t interruptId,
                                     InterruptCallback callback) override;
    scs::ErrorCode unregisterInterrupt(int slot, uint32_t interruptId) override;

    scs::ErrorCode setReferenceClock(const QString& source) override;
    scs::ErrorCode synchronizedReset(const QList<int>& slots) override;

    scs::ErrorCode lastErrorCode() const override;
    QString lastErrorMessage() const override;
    QString backendName() const override;

private:
    /// 统一返回 DriverNotReady 并记录 qWarning
    scs::ErrorCode notImplemented(const char* fn);

private:
    mutable QMutex     m_errMutex;
    std::atomic<bool>  m_open{false};
    scs::ErrorCode     m_lastError{scs::ErrorCode::Success};
    QString            m_lastErrorMsg;
};

} // namespace scs::driver
```

---

### 4.7 PXIeBusLinux.cpp — Linux 后端骨架实现

#### 4.7.1 #include 依赖

```
scs-driver/src/linux/PXIeBusLinux.cpp
  └─→ "PXIeBusLinux.h"
  └─→ scs/sdk/SCSLog.h
  └─→ <QtCore/QDebug>
  └─→ <QtCore/QMutexLocker>
```

#### 4.7.2 完整代码

```cpp
/**
 * @file PXIeBusLinux.cpp
 * @brief Linux PCIe 后端骨架实现（MVP Phase 3 仅占位）
 *
 * 设计编号: SCS-DR-DRV-08
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include "PXIeBusLinux.h"

#include <scs/sdk/SCSLog.h>

#include <QtCore/QDebug>
#include <QtCore/QMutexLocker>

namespace scs::driver {

namespace {
constexpr const char* kModule = "scs-driver/linux";
} // namespace

PXIeBusLinux::PXIeBusLinux() {
    SCS_LOG_INFO(kModule, "PXIeBusLinux skeleton constructed (MVP placeholder)");
}

PXIeBusLinux::~PXIeBusLinux() {
    if (m_open.load()) {
        (void)close();
    }
}

scs::ErrorCode PXIeBusLinux::notImplemented(const char* fn) {
    qWarning() << "[scs-driver/linux] Not implemented:" << fn;
    QMutexLocker lk(&m_errMutex);
    m_lastError = scs::ErrorCode::DriverNotReady;
    m_lastErrorMsg = QStringLiteral("Linux backend method not implemented: %1").arg(fn);
    return scs::ErrorCode::DriverNotReady;
}

scs::ErrorCode PXIeBusLinux::open()  { m_open.store(false); return notImplemented("open"); }
scs::ErrorCode PXIeBusLinux::close() { m_open.store(false); return scs::ErrorCode::Success; }
bool PXIeBusLinux::isOpen() const    { return m_open.load(); }

scs::ErrorCode PXIeBusLinux::discover(QList<PxieBoardDescriptor>& boardsOut) {
    boardsOut.clear();
    return notImplemented("discover");
}

scs::ErrorCode PXIeBusLinux::negotiateCapabilities(int slot, QStringList& capsOut) {
    SCS_UNUSED(slot); capsOut.clear();
    return notImplemented("negotiateCapabilities");
}

scs::ErrorCode PXIeBusLinux::readRegister(int slot, uint32_t offset, uint32_t& valueOut) {
    SCS_UNUSED(slot); SCS_UNUSED(offset); valueOut = 0;
    return notImplemented("readRegister");
}

scs::ErrorCode PXIeBusLinux::writeRegister(int slot, uint32_t offset, uint32_t value) {
    SCS_UNUSED(slot); SCS_UNUSED(offset); SCS_UNUSED(value);
    return notImplemented("writeRegister");
}

scs::ErrorCode PXIeBusLinux::readBlock(int slot, uint32_t offset,
                                       uint8_t* bufferOut, std::size_t size) {
    SCS_UNUSED(slot); SCS_UNUSED(offset); SCS_UNUSED(bufferOut); SCS_UNUSED(size);
    return notImplemented("readBlock");
}

scs::ErrorCode PXIeBusLinux::writeBlock(int slot, uint32_t offset,
                                        const uint8_t* data, std::size_t size) {
    SCS_UNUSED(slot); SCS_UNUSED(offset); SCS_UNUSED(data); SCS_UNUSED(size);
    return notImplemented("writeBlock");
}

scs::ErrorCode PXIeBusLinux::startDma(int slot, int channel,
                                      uint8_t* buffer, std::size_t size,
                                      DmaCompletionCallback callback) {
    SCS_UNUSED(slot); SCS_UNUSED(channel); SCS_UNUSED(buffer); SCS_UNUSED(size);
    if (callback) callback(scs::ErrorCode::DriverNotReady, nullptr, 0);
    return notImplemented("startDma");
}

scs::ErrorCode PXIeBusLinux::abortDma(int slot, int channel) {
    SCS_UNUSED(slot); SCS_UNUSED(channel);
    return notImplemented("abortDma");
}

scs::ErrorCode PXIeBusLinux::registerInterrupt(int slot, uint32_t interruptId,
                                               InterruptCallback callback) {
    SCS_UNUSED(slot); SCS_UNUSED(interruptId); SCS_UNUSED(callback);
    return notImplemented("registerInterrupt");
}

scs::ErrorCode PXIeBusLinux::unregisterInterrupt(int slot, uint32_t interruptId) {
    SCS_UNUSED(slot); SCS_UNUSED(interruptId);
    return notImplemented("unregisterInterrupt");
}

scs::ErrorCode PXIeBusLinux::setReferenceClock(const QString& source) {
    SCS_UNUSED(source);
    return notImplemented("setReferenceClock");
}

scs::ErrorCode PXIeBusLinux::synchronizedReset(const QList<int>& slots) {
    SCS_UNUSED(slots);
    return notImplemented("synchronizedReset");
}

scs::ErrorCode PXIeBusLinux::lastErrorCode() const {
    QMutexLocker lk(&m_errMutex);
    return m_lastError;
}

QString PXIeBusLinux::lastErrorMessage() const {
    QMutexLocker lk(&m_errMutex);
    return m_lastErrorMsg;
}

QString PXIeBusLinux::backendName() const {
    return QStringLiteral("linux-pcie");
}

} // namespace scs::driver
```

---

## 5. CMake 构建配置

### 5.1 scs-driver/CMakeLists.txt

```cmake
# ─────────────────────────────────────────────────────────
# scs-driver: PXIe 驱动层（Layer 1）
# ─────────────────────────────────────────────────────────
# 仅依赖 scs-sdk + Qt5::Core；不依赖 scs-spi。
# 通过 SCS_PXIE_BACKEND 选项编译期选择后端（mock | linux | win-sdk）。
# ─────────────────────────────────────────────────────────

# ─── 后端选择 ────────────────────────────────────────────
set(SCS_PXIE_BACKEND "mock" CACHE STRING
    "PXIe driver backend: mock | linux | win-sdk")
set_property(CACHE SCS_PXIE_BACKEND PROPERTY STRINGS "mock" "linux" "win-sdk")

message(STATUS "[scs-driver] SCS_PXIE_BACKEND = ${SCS_PXIE_BACKEND}")

# ─── 核心源码（与后端无关） ──────────────────────────────
set(SCS_DRIVER_SOURCES
    src/PXIeBusFactory.cpp
)

# ─── 后端源码（条件编译） ────────────────────────────────
if(SCS_PXIE_BACKEND STREQUAL "mock")
    list(APPEND SCS_DRIVER_SOURCES
        src/mock/PXIeBusMock.cpp
    )
    set(SCS_DRIVER_BACKEND_DEFINE SCS_PXIE_BACKEND_MOCK)
elseif(SCS_PXIE_BACKEND STREQUAL "linux")
    list(APPEND SCS_DRIVER_SOURCES
        src/linux/PXIeBusLinux.cpp
    )
    set(SCS_DRIVER_BACKEND_DEFINE SCS_PXIE_BACKEND_LINUX)
elseif(SCS_PXIE_BACKEND STREQUAL "win-sdk")
    message(FATAL_ERROR "[scs-driver] win-sdk backend not implemented in MVP Phase 3")
else()
    message(FATAL_ERROR "[scs-driver] Unknown SCS_PXIE_BACKEND: ${SCS_PXIE_BACKEND}")
endif()

# ─── target ──────────────────────────────────────────────
add_library(scs-driver STATIC ${SCS_DRIVER_SOURCES})

target_include_directories(scs-driver
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src     # 后端实现头文件（mock/linux）
)

target_compile_definitions(scs-driver
    PRIVATE ${SCS_DRIVER_BACKEND_DEFINE}
)

# ─── 链接 ────────────────────────────────────────────────
find_package(Qt5 REQUIRED COMPONENTS Core)
target_link_libraries(scs-driver
    PUBLIC  scs-sdk Qt5::Core
)

# 显式禁止反向依赖 scs-spi（CMake 静态校验，违规会导致 configure 失败）
get_target_property(_drv_links scs-driver LINK_LIBRARIES)
if(_drv_links)
    foreach(_lib ${_drv_links})
        if(_lib STREQUAL "scs-spi")
            message(FATAL_ERROR "[scs-driver] illegal back-dependency on scs-spi")
        endif()
    endforeach()
endif()

# ─── 安装 ────────────────────────────────────────────────
install(DIRECTORY include/ DESTINATION include)
install(TARGETS scs-driver EXPORT SCSTargets
        ARCHIVE DESTINATION lib)
```

### 5.2 根 CMakeLists.txt 调整

在 `SCS-Platform/CMakeLists.txt` 已有内容基础上追加：

```cmake
# ─── 子目录 ──────────────────────────────────────────────
add_subdirectory(scs-sdk)
add_subdirectory(scs-spi)
add_subdirectory(scs-driver)        # ← Phase 3 新增
# 后续阶段：
# add_subdirectory(scs-hal)
# add_subdirectory(scs-core)
# ...
```

并在文件头部"构建选项"区块新增（与现有 `SCS_BUILD_MOCK` 选项区分）：

```cmake
# 默认 mock 后端，方便开发与 CI；实机部署时手动切换为 linux
if(NOT DEFINED SCS_PXIE_BACKEND)
    set(SCS_PXIE_BACKEND "mock" CACHE STRING "PXIe driver backend")
endif()
```

---

## 6. 编译验证测试

### 6.1 tests/test_driver_mock.cpp

> 在 Phase 3.4 阶段（任务 #7 之后）创建。本节给出完整代码作为 Phase 3.2 接口验证的基线。

```cpp
/**
 * @file test_driver_mock.cpp
 * @brief scs-driver Mock 后端集成验证
 *
 * 验证项：
 *   1. 板卡发现 — 8 块默认板卡，slot 1..8，类别正确
 *   2. 寄存器读写 — write→read 一致性
 *   3. DMA — 同步 loopback 回调被触发，数据完整
 *   4. 中断 — register + 手动注入 → 回调被触发
 *   5. 故障注入 — 注入错误后下一次 I/O 返回该错误
 *
 * Copyright (c) 2026 SCS Team. All rights reserved.
 */
#include <scs/driver/IPXIeBus.h>
#include <scs/driver/PXIeBusFactory.h>

// 仅 mock 构建中可访问 PXIeBusMock 钩子
#if defined(SCS_PXIE_BACKEND_MOCK)
    #include "../scs-driver/src/mock/PXIeBusMock.h"
#endif

#include <cassert>
#include <cstring>
#include <iostream>
#include <vector>
#include <atomic>

using namespace scs;
using namespace scs::driver;

static void test_discover(IPXIeBus& bus) {
    QList<PxieBoardDescriptor> boards;
    assert(bus.discover(boards) == ErrorCode::Success);
    assert(boards.size() == 8);

    int smu = 0, cvu = 0, pmu = 0, rpm = 0;
    for (const auto& b : boards) {
        switch (b.kind) {
            case BoardKind::Smu: ++smu; break;
            case BoardKind::Cvu: ++cvu; break;
            case BoardKind::Pmu: ++pmu; break;
            case BoardKind::Rpm: ++rpm; break;
            default: break;
        }
    }
    assert(smu == 4 && cvu == 1 && pmu == 2 && rpm == 1);
    std::cout << "  [PASS] discover: 4 SMU + 1 CVU + 2 PMU + 1 RPM\n";
}

static void test_register_io(IPXIeBus& bus) {
    assert(bus.writeRegister(1, 0x100, 0xCAFEBABEu) == ErrorCode::Success);
    uint32_t v = 0;
    assert(bus.readRegister(1, 0x100, v) == ErrorCode::Success);
    assert(v == 0xCAFEBABEu);

    // 块 I/O
    std::vector<uint8_t> tx(16, 0xAB);
    assert(bus.writeBlock(2, 0x200, tx.data(), tx.size()) == ErrorCode::Success);
    std::vector<uint8_t> rx(16, 0);
    assert(bus.readBlock(2, 0x200, rx.data(), rx.size()) == ErrorCode::Success);
    assert(std::memcmp(tx.data(), rx.data(), tx.size()) == 0);

    // 错位偏移应失败
    assert(bus.writeRegister(1, 0x101, 0) == ErrorCode::OutOfRange);
    std::cout << "  [PASS] register I/O + alignment check\n";
}

static void test_dma(IPXIeBus& bus) {
    std::vector<uint8_t> buf(64, 0x55);
    std::atomic<bool> done{false};
    ErrorCode cbCode = ErrorCode::Unknown;
    std::size_t cbSize = 0;

    auto rc = bus.startDma(3, 0, buf.data(), buf.size(),
        [&](ErrorCode e, const uint8_t* /*data*/, std::size_t s) {
            cbCode = e; cbSize = s; done = true;
        });
    assert(rc == ErrorCode::Success);
    assert(done.load());
    assert(cbCode == ErrorCode::Success);
    assert(cbSize == 64);
    std::cout << "  [PASS] DMA loopback 64B\n";
}

static void test_interrupt(IPXIeBus& bus) {
#if defined(SCS_PXIE_BACKEND_MOCK)
    auto* mock = dynamic_cast<PXIeBusMock*>(&bus);
    assert(mock != nullptr);

    std::atomic<int> hits{0};
    auto rc = bus.registerInterrupt(5, 42, [&](uint32_t id) {
        if (id == 42) ++hits;
    });
    assert(rc == ErrorCode::Success);

    mock->testInjectInterrupt(5, 42);
    mock->testInjectInterrupt(5, 42);
    assert(hits.load() == 2);

    assert(bus.unregisterInterrupt(5, 42) == ErrorCode::Success);
    std::cout << "  [PASS] interrupt register + manual fire\n";
#endif
}

static void test_fault_injection(IPXIeBus& bus) {
#if defined(SCS_PXIE_BACKEND_MOCK)
    auto* mock = dynamic_cast<PXIeBusMock*>(&bus);
    assert(mock != nullptr);

    mock->injectError(1, ErrorCode::DriverCommError);
    uint32_t v = 0;
    assert(bus.readRegister(1, 0x100, v) == ErrorCode::DriverCommError);
    // 下一次应恢复正常
    assert(bus.readRegister(1, 0x100, v) == ErrorCode::Success);

    mock->clearInjectedErrors();
    std::cout << "  [PASS] fault injection one-shot semantics\n";
#endif
}

int main() {
    std::cout << "[scs-driver] backend = "
              << PXIeBusFactory::currentBackendName().toStdString() << "\n";

    auto bus = PXIeBusFactory::create();
    assert(bus != nullptr);
    assert(bus->open() == ErrorCode::Success);
    assert(bus->isOpen());

    test_discover(*bus);
    test_register_io(*bus);
    test_dma(*bus);
    test_interrupt(*bus);
    test_fault_injection(*bus);

    assert(bus->close() == ErrorCode::Success);
    assert(!bus->isOpen());

    std::cout << "[scs-driver] mock backend test PASSED\n";
    return 0;
}
```

### 6.2 tests/CMakeLists.txt 集成

```cmake
if(SCS_BUILD_TESTS AND SCS_PXIE_BACKEND STREQUAL "mock")
    add_executable(test_driver_mock test_driver_mock.cpp)
    target_link_libraries(test_driver_mock PRIVATE scs-driver)
    target_compile_definitions(test_driver_mock PRIVATE SCS_PXIE_BACKEND_MOCK)
    add_test(NAME test_driver_mock COMMAND test_driver_mock)
endif()
```

### 6.3 用例覆盖矩阵

| 用例 | 验证目标 | 关联设计编号 |
|------|---------|-------------|
| test_discover | 默认 8 板卡（4+1+2+1）枚举正确 | SCS-DR-DRV-06 |
| test_register_io | 寄存器 R/W 与 4B 对齐校验 | SCS-DR-DRV-01 |
| test_dma | DMA 异步回调签名与数据传输 | SCS-DR-DRV-03 |
| test_interrupt | 中断 register + 触发 + unregister | SCS-DR-DRV-03 |
| test_fault_injection | 故障注入一次性消费语义 | SCS-DR-DRV-07 |

---

## 7. 接口验证清单

### 7.1 向下追溯（→ scs-sdk Phase 1）

| 检查项 | 来源 | 使用位置 | 状态 |
|--------|------|---------|------|
| `scs::ErrorCode::Success / Driver*` | `scs-sdk/SCSError.h` | 全部 IPXIeBus 方法返回值 | ✅ |
| `scs::ErrorCode::ResourceBusy / ResourceNotFound` | 同上 | 中断 / 板卡查找 | ✅ |
| `scs::ErrorCode::NullPointer / OutOfRange / InvalidArgument` | 同上 | 块 I/O / 时钟参数校验 | ✅ |
| `SCS_LOG_INFO / SCS_LOG_WARN` | `scs-sdk/SCSLog.h` | 工厂、Mock、Linux 后端 | ✅ |
| `SCS_DISABLE_COPY_MOVE` 等宏 | `scs-sdk/SCSMacros.h` | IPXIeBus 通过 protected 拷贝/移动删除等价实现 | ✅ |
| `SCS_UNUSED` | `scs-sdk/SCSMacros.h` | Linux 骨架未使用参数 | ✅ |

### 7.2 向上契约（→ scs-hal Phase 4）

| 检查项 | 用途 | 提供方式 |
|--------|------|---------|
| `BoardKind` → `scs::ResourceType` 映射 | HAL 层根据 kind 创建对应 IResource | HAL 内部映射表（不入侵 driver） |
| `PxieBoardDescriptor::capabilities` | 透传给 ISMU/ICVU/IPMUResource::info().capabilities | 字符串原样传递 |
| `IPXIeBus*` 通过 `std::unique_ptr` 注入 HAL | HAL 层 ResourceManager 持有 bus 实例并调用 readRegister 等 | HAL 构造时调用 `PXIeBusFactory::create()` 并 open() |
| `DmaCompletionCallback` 在 HAL 包装为 IResource 数据流 | PMU 波形采集走 DMA 通路 | HAL 提供 lambda 桥接到 IResultListener |
| `lastErrorCode/lastErrorMessage` | HAL 在 IResource::reset() 内部读取诊断 | 直接调用 |
| `backendName` | UI 启动横幅 + 日志区分 | `qDebug() << bus->backendName()` |

### 7.3 编译期不变量

- `BoardKind::Unknown == 0` 保证 `PxieBoardDescriptor{}` 默认初始化为 Unknown。
- `IPXIeBus` 有虚析构 `= default`，删除拷贝/移动构造与赋值。
- 所有 I/O 方法返回 `scs::ErrorCode`，不抛 C++ 异常（异常仅出现在 SDK 提供的 `SCSException` 中，本层禁止抛出，便于跨平台 ABI 稳定）。
- 后端选择宏 `SCS_PXIE_BACKEND_MOCK / _LINUX / _WIN_SDK` 互斥，由 CMake 注入；缺失时编译失败。

---

## 8. 依赖关系图

```
                       ┌─────────────────────┐
                       │      scs-sdk        │
                       │  (Phase 1 已就绪)    │
                       └──────────┬──────────┘
                                  │ provides:
                                  │  SCSError.h   (ErrorCode)
                                  │  SCSLog.h     (Log/SCS_LOG_*)
                                  │  SCSMacros.h  (SCS_UNUSED 等)
                                  ▼
       ┌──────────────────────────────────────────────────────┐
       │                     scs-driver                       │
       │                                                      │
       │  include/scs/driver/                                 │
       │  ┌──────────────────────────┐                        │
       │  │ IPXIeBus.h               │ ──→ Qt5::Core / <stl>  │
       │  └─────────────┬────────────┘                        │
       │                │                                     │
       │  ┌─────────────▼────────────┐                        │
       │  │ PXIeBusFactory.h         │                        │
       │  └─────────────┬────────────┘                        │
       │                │                                     │
       │  src/                                                │
       │  ┌─────────────▼────────────┐                        │
       │  │ PXIeBusFactory.cpp        │ ──→ #if SCS_PXIE_BACKEND_MOCK   include "mock/PXIeBusMock.h"
       │  │                          │     #elif _LINUX               include "linux/PXIeBusLinux.h"
       │  └─────────────┬────────────┘                        │
       │                │                                     │
       │  ┌─────────────▼────────────┐    ┌──────────────────┐│
       │  │ src/mock/PXIeBusMock.{h,cpp} │  │ src/linux/PXIeBusLinux.{h,cpp} │
       │  │  - 默认 8 板卡注册表       │    │  - 骨架 (TODO)   ││
       │  │  - QHash 寄存器表        │    │  - 全方法返回     ││
       │  │  - DMA loopback         │    │    DriverNotReady││
       │  │  - 故障注入             │    │                  ││
       │  └──────────────────────────┘    └──────────────────┘│
       └──────────────────────────────────────────────────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │     scs-hal         │  ← Phase 4
                       │  (后续阶段)          │
                       └─────────────────────┘
```

**外部依赖**：
- Qt5::Core：`QString`、`QStringList`、`QList`、`QHash`、`QPair`、`QMutex`、`QDebug`
- 标准库：`<memory>`、`<functional>`、`<cstdint>`、`<cstddef>`、`<atomic>`、`<unordered_map>`、`<vector>`、`<algorithm>`、`<cstring>`

**禁止依赖**：
- ❌ scs-spi（反向依赖，违反层级单向性）
- ❌ scs-hal、scs-core、scs-plugins、scs-ui（反向依赖）
- ❌ Qt5::Gui、Qt5::Widgets（驱动层是无界面运行时）

**层内依赖**（无循环）：
- Tier 0：`IPXIeBus.h`（无层内依赖）
- Tier 1：`PXIeBusFactory.h`（依赖 IPXIeBus.h）
- Tier 2：`PXIeBusMock.h`、`PXIeBusLinux.h`（实现 IPXIeBus.h）
- Tier 3：`PXIeBusFactory.cpp`（编译期 include 一个 Tier 2 头文件）

---

## 9. 错误处理策略

### 9.1 错误码空间（沿用 scs-sdk）

| 错误码 | 数值 | 触发场景 |
|--------|------|---------|
| `Success` | 0 | 全部成功路径 |
| `InvalidArgument` | 1001 | `setReferenceClock` 接收未知时钟源 |
| `NullPointer` | 1002 | `readBlock/writeBlock/startDma` 缓冲区指针为 nullptr |
| `OutOfRange` | 1003 | 寄存器偏移非 4 字节对齐；DMA 通道 < 0 或 > 7 |
| `Cancelled` | 1005 | 上层（HAL/Core）取消传播；本层不主动产生 |
| `ResourceBusy` | 2000 | 中断 ID 重复注册；`overrideBoardTable` 在 isOpen 时调用 |
| `ResourceNotFound` | 2001 | slot 不在板卡表；中断 ID 未注册即注销 |
| `DriverNotReady` | 3000 | 总线未 open；Linux 骨架默认返回值 |
| `DriverCommError` | 3001 | 寄存器读写超时；DMA 异常；故障注入默认 |
| `DriverHardwareError` | 3002 | 板卡固件协议版本不匹配（保留，未在 MVP 触发） |

### 9.2 重试策略（向上提示）

驱动层**不内置重试**（避免与 HAL/Core 的取消语义冲突）。任何瞬时通信错误均直接返回 `DriverCommError`，由调用方决定是否重试。

后续阶段（Phase 4 HAL）建议的重试规则：
- `DriverCommError` 可重试 1 次（间隔 10 ms）；
- `DriverNotReady` 不可重试，直接传播；
- `DriverHardwareError` 触发 `IResource` 进入 `Error` 状态。

### 9.3 异常约束

- **本层禁止抛出 C++ 异常**：所有公共方法以返回值方式传递错误码。
- 仅在 `PXIeBusFactory::create()` 触发的内存分配 OOM 场景下，可由 `std::bad_alloc` 上抛（此为 C++ 标准行为，无须本层处理）。
- 这一约束保证驱动层在 noexcept 边界外仍 ABI 稳定，便于将来对接其它语言绑定（C ABI）。

---

## 10. 验收标准

- [ ] 创建 `scs-driver/` 目录及 8 个新文件，目录结构与 §3 一致。
- [ ] 修改根 `CMakeLists.txt`，新增 `add_subdirectory(scs-driver)`。
- [ ] `cmake -S . -B build -DSCS_PXIE_BACKEND=mock` configure 通过，零 WARNING。
- [ ] `cmake --build build --target scs-driver` 编译通过，零错误零警告。
- [ ] `cmake -S . -B build_linux -DSCS_PXIE_BACKEND=linux` 也能 configure + build 通过（骨架编译）。
- [ ] `tests/test_driver_mock` 在 mock 配置下编译并 `ctest` 通过（5 个用例全部 PASS）。
- [ ] `scs-driver` 仅链接 `scs-sdk` 与 `Qt5::Core`，CMake 静态校验拒绝任何 `scs-spi` 依赖。
- [ ] `scs-driver/include/scs/driver/IPXIeBus.h` 可被外部模块独立 `#include` 而无前置依赖。
- [ ] 所有公共类型/方法包含完整 Doxygen 注释（@file/@brief/@param/@return）。
- [ ] 所有头文件标注设计编号（SCS-DR-DRV-01..08）与追溯需求（SCS-FR-SYS-* / SCS-NFR-*）。
- [ ] 命名空间统一为 `scs::driver`；驱动层错误码限定在 3000~3999 段。
- [ ] `BoardKind` 枚举默认值为 `Unknown=0`，保证零初始化语义合法。
- [ ] Mock 后端默认板卡注册表为 4 SMU + 1 CVU + 2 PMU + 1 RPM，slot 1..8。
- [ ] Linux 骨架的全部方法均返回 `ErrorCode::DriverNotReady` 且发出 `qWarning("Not implemented: <fn>")`。
- [ ] `PXIeBusFactory::create()` 在编译期分支决议，运行时无 `if (backend == "mock")` 分支。

---

## 11. 重要注意事项

1. **驱动层最小依赖原则**：`scs-driver` 是平台地基，向下仅允许依赖 `scs-sdk` 与 `Qt5::Core`；任何反向依赖（如 `#include <scs/spi/...>`、`#include <scs/hal/...>`）都属于设计违规，CMake 已在 §5.1 加入静态拦截。

2. **编译期后端选择，非运行时分支**：`PXIeBusFactory::create()` 通过宏 `#if defined(SCS_PXIE_BACKEND_MOCK)` 选择具体 `make_unique`，最终二进制只链接一个后端 .o 文件，对齐 SCS-NFR-03。

3. **Mock 后端是 CI/CD 的唯一支柱**：在无实物硬件的 GitHub Actions / 自建 CI 上，mock 必须能跑通全部 Phase 4+ 的 HAL 单元测试。后续 Phase 4 在编写 IResource 实现时，**必须先以 Mock 跑通，再切换到 Linux 后端做实机验证**。

4. **板卡 slot 编号约定**：slot 0 保留给机箱控制器；业务板卡从 slot 1 开始；本设计的默认 8 板卡编号为 1..8。任何后续测试与示例都不得使用 slot 0 作为业务通道。

5. **DMA 回调线程模型**：Mock 实现采用同步直接回调（最简语义），实机后端必须在专用 IO 线程中触发回调。HAL 层在桥接到 IResultListener 时必须考虑回调可能与主线程并发。

6. **故障注入是测试钩子，不是产品功能**：`injectError`、`testInjectInterrupt`、`overrideBoardTable` 仅在 `PXIeBusMock` 上提供，不出现在 `IPXIeBus` 接口上。HAL 层与上层代码绝不应 `dynamic_cast<PXIeBusMock*>`，仅测试代码可以这样做。

7. **错误码 3000~3999 段是契约**：`DriverNotReady=3000` / `DriverCommError=3001` / `DriverHardwareError=3002` 已在 scs-sdk `SCSError.h` 中固定，本阶段不允许新增驱动错误码（如需扩展，先升级 scs-sdk 并同步更新 Phase 1 文档）。

8. **Linux 骨架不删除**：MVP Phase 3 的 Linux 后端代码 **必须保留** 在仓库中，即使未实现。这样在 Phase 4 切换 `-DSCS_PXIE_BACKEND=linux` 时不会出现"找不到目标"的链接错误，便于持续集成在多平台并行验证。

9. **后续 Phase 4 接入点**：HAL 在构造 `ResourceManager` 时即调用 `PXIeBusFactory::create()` 并 `open()`，整个进程生命周期持有该 `unique_ptr<IPXIeBus>`。HAL 的 IResource 实现持有指向 bus 的裸指针（不 own），确保 bus 比所有 resource 长寿。

10. **文档与版本年份**：本文档与各源文件的版权年份均为 2026，与 Phase 1/Phase 2 保持一致；任何复制片段时不要遗漏版权声明。
