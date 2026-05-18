# ROV Control Station Agent Guide

## 项目定位

本目录用于开发 PC 侧 C# / .NET 10 上位机：

- 工程位置：`D:\Code\ROV_code\ROV_Control_Station\ROV_V1_net10`
- 技术栈：C# + .NET 10 + WPF + MVVM + `CommunityToolkit.Mvvm` + `WPF UI`
- 部署目标：岸上端 PC / Win11 调试电脑
- 主要职责：操作者 UI、DS5 输入采集、PC->Jetson UDP 控制发送、Jetson 遥测接收显示、日志和配置入口

正式主链固定为：

```text
DS5 手柄
    -> PC 侧 C# 上位机
    -> UDP / JSON / 网线
    -> Jetson Orin NX Super 上的 rov_gateway
    -> USB Serial / PKT 文本协议
    -> Teensy 4.1
    -> 8 路推进器 PWM
```

重要边界：

- C# 上位机不要直接连接 Teensy。
- C# 上位机不要生成或发送 Teensy 串口 `PKT`，这是 Jetson `rov_gateway` 的职责。
- C# 上位机不要实现推进器混控、PWM 输出、Teensy 串口扫描、网关协议转换或下位机安全兜底。
- 图像 / 视频链路后续单独做，不塞进 control JSON。
- MAVLink 暂不进入第一版；第一版已收敛为 JSON over UDP。
- 不使用 WinForms、WinUI、Avalonia 或 MAUI；项目目标平台只考虑 Windows。

## 开发前必须阅读

上位机相关修改前，先确认这些文件：

- `D:\Code\ROV_code\ROV_Control_Station\ROV_V1_net10\agent.md`
- `D:\Code\ROV_code\ROV_Control_Station\ROV_V1_net10\项目主文档.md`
- `D:\Code\ROV_code\ROV_Control_Station\ROV_V1_net10\开发进展.md`
- `D:\Code\ROV_code\Controller\README.md`
- `D:\Code\ROV_code\Controller\ds5_teensy_demo.py`
- `D:\Code\ROV_code\Controller\ds5_reader.py`
- `D:\Code\ROV_code\ROV_Control_Station\rov_gateway_remote_work\README.md`
- `D:\Code\ROV_code\ROV_Control_Station\rov_gateway_remote_work\src\rov_gateway\app.py`
- `D:\Code\ROV_code\ROV_Control_Station\rov_gateway_remote_work\src\rov_gateway\udp_gateway.py`
- `D:\Code\ROV_code\ROV_Control_Station\rov_gateway_remote_work\src\rov_gateway\protocol_teensy.py`
- `D:\Code\ROV_code\ROV_Teensy41\doc\Teensy\Protocol.md`
- `D:\Code\ROV_code\ROV_Teensy41\lib\Telemetry\Telemetry.cpp`

UI 视觉和信息架构优先参考：

- `D:\Code\ROV_code\Project Reference\上位机UI参考\V2\XMU ROV Control Station V1 - Editable Dashboard.png`

## 当前通信契约

### PC -> Jetson

Jetson 默认监听：

```text
192.168.10.2:14550 UDP
```

PC 有线网口建议：

```text
IP:   192.168.10.1
Mask: 255.255.255.0
Gateway/DNS: 留空
```

C# 上位机第一版发送 JSON：

```json
{
  "type": "control",
  "seq": 1,
  "timestamp_ms": 0,
  "lx": 0.0,
  "ly": 0.0,
  "rx": 0.0,
  "ry": 0.0,
  "l2": 0.0,
  "r2": 0.0,
  "buttons": 0
}
```

默认控制发送频率先用 `50Hz`，必须做成配置项。DS5 轮询建议默认 `100Hz`，同样做成配置项。

### Jetson -> Teensy

Jetson `rov_gateway` 将 control JSON 转成 Teensy 当前协议：

```text
PKT <seq> <lx> <ly> <rx> <ry> <l2> <r2> <buttons>
```

这一步只在 Jetson 做，C# 上位机不参与。

### Jetson -> PC

Jetson 回传 telemetry JSON，C# 上位机需要容错接收和显示：

```json
{
  "type": "telemetry",
  "seq": 1,
  "gateway_time_ms": 0,
  "pc_alive": true,
  "pc_last_rx_age_ms": 12,
  "pc_remote": "192.168.10.1:50000",
  "teensy_connected": true,
  "teensy_port": "/dev/ttyACM0",
  "teensy_last_rx_age_ms": 20,
  "status": "OK",
  "latest": {
    "CTRL": "CTRL{...}",
    "SYS": "SYS{...}",
    "DS5": "DS5{...}",
    "MIX": "MIX{...}",
    "PWM": "PWM{...}"
  },
  "counts": {
    "udp_rx": 1,
    "udp_tx": 1,
    "udp_malformed": 0,
    "teensy_tx": 1,
    "teensy_rx": 1
  }
}
```

PC 超时阈值当前在 gateway 侧是 `300ms`。V1 只显示 WARN / 日志，不在 PC 侧自行设计急停或停机策略。

## DS5 输入约定

第一阶段 C# 使用 `Vortice.DirectInput`。Python demo 目前的语义参考：

- 摇杆范围：`lx/ly/rx/ry` 为 `-1.0~1.0`，`ly/ry` 已做前推为正的方向修正
- 扳机范围：`l2/r2` 为 `0.0~1.0`
- 死区默认：`0.08`
- buttons 为 `uint32` 位图

当前 Teensy 手动控制主要使用离散按键：

| 控件 | bit | 当前下位机语义 |
| --- | --- | --- |
| Cross | 0 | 下潜 |
| Circle | 1 | 顺时针 yaw |
| Square | 2 | 逆时针 yaw |
| Triangle | 3 | 上浮 |
| L3 | 7 | thrust_limit 减 10% |
| R3 | 8 | thrust_limit 加 10% |
| R1 | 10 | MANUAL / AUTO 切换 |
| D-pad Up | 11 | 前进 |
| D-pad Down | 12 | 后退 |
| D-pad Left | 13 | 左移 |
| D-pad Right | 14 | 右移 |

DirectInput 下的实际轴和按钮编号仍需在 Windows 11 + DS5 上实测，不能直接假设与 pygame 完全一致。

## 已确认技术栈

第一版固定使用：

| 层级 | 选择 |
| --- | --- |
| 语言 | C# |
| 运行时 | .NET 10 |
| 桌面 UI | WPF |
| 架构 | MVVM |
| MVVM 工具库 | `CommunityToolkit.Mvvm` |
| 现代控件库 | `WPF UI` |
| 网络 | `System.Net.Sockets` / UDP |
| JSON | `System.Text.Json` |
| 平台 | Windows only |

技术边界：

- `CommunityToolkit.Mvvm` 用于 `ObservableObject`、`RelayCommand`、属性通知和命令绑定。
- `WPF UI` 用于现代化窗口、主题、按钮、卡片、图标、导航等视觉控件。
- 业务逻辑不能依赖具体 UI 控件库；UDP、遥测解析、DS5、日志等放在 Service / Model / ViewModel 层。
- 第一版不引入 Prism / ReactiveUI。

## 建议模块边界

第一版先做核心闭环，模块保持轻量：

| 模块 | 职责 |
| --- | --- |
| `AppShell` / `MainWindow` | WPF 主窗口、顶栏、三栏布局和全局命令 |
| `ControlStationState` | 当前配置、连接、输入、遥测、告警和日志快照 |
| `Ds5InputService` | DirectInput 设备枚举、轮询、死区、扳机归一化、按钮位图 |
| `ControlCommandBuilder` | 用最新 DS5 快照生成 PC->Jetson control JSON |
| `GatewayUdpClient` | 单 UDP socket 收发，绑定本地临时端口，向 Jetson 发送 control 并接收 telemetry |
| `GatewayTelemetryParser` | 解析 telemetry JSON，缓存 `latest.CTRL/SYS/DS5/MIX/PWM` 原始标签 |
| `TeensyTagParser` | 将 `CTRL{}`、`SYS{}`、`DS5{}`、`MIX{}`、`PWM{}` 解析为 UI 友好字段 |
| `LogService` | UI 日志、告警、文件落盘入口 |
| `ConfigService` | Jetson IP/端口、发送频率、死区、显示和日志配置 |
| `SafetyUiService` | 管理本地急停按钮状态；V1 只发送零输入或预留命令，不声称已完成执行层急停 |
| `VideoPlaceholderService` | V1 视频占位；真实视频链路后续单独接入 |

暂不建立复杂中间件、消息总线、插件系统或完整 MVVM 框架。WPF 可以先用清晰的 ViewModel + Service 分层，等核心链路稳定后再抽象。

## V2 UI 约束

第一版 UI 按 V2 参考图落地为“控制站仪表盘”，不是欢迎页：

- 顶部：产品名、版本、系统状态、模式、通信延迟、电池电压、深度、时间。
- 左侧：窄导航栏 + `连接与输入`，显示 UDP 网络、Teensy、DS5、控制预览和摇杆 / 扳机输入。
- 中央：主视频大区域，V1 显示“等待 Jetson 视频流”占位；下方是报警与日志。
- 右侧：`IMU 姿态`、`ROV 系统状态`、电气 / 泄漏 / 通信链路等摘要。
- 未接入数据统一显示 `--`、`未接入` 或 `等待`，不要伪装成真实遥测。

第一版真实可显示的数据优先级：

1. UDP 目标、连接状态、回传延迟、收发计数。
2. Jetson telemetry 中的 `pc_alive / pc_last_rx_age_ms / teensy_connected / teensy_port / teensy_last_rx_age_ms`。
3. `latest.CTRL / SYS / DS5 / MIX / PWM` 原始文本和解析出的模式、动作、PWM。
4. DS5 本地输入预览。
5. 日志和告警。

## 工程原则

- 主线程只负责 UI；DS5 轮询、UDP 收发、日志写入都放后台任务。
- 网络和手柄循环可取消、可重启，退出软件时要释放 socket 和 DirectInput 设备。
- 解析 telemetry 时必须容忍字段缺失、未知字段、类型异常和乱序。
- UI 上明确区分 PC->Jetson、Jetson->Teensy、Teensy 回传三个状态，不混成一个“已连接”。
- 默认配置来自文件或常量，并在 UI 中显示当前值。
- 不允许硬编码只适配某一次联调端口；Jetson IP、端口、发送频率、死区必须可配置。

## 验证要求

无硬件时至少完成：

- `dotnet build`
- 使用模拟 telemetry JSON 验证解析器和 UI 状态更新
- 使用模拟 DS5 快照验证 control JSON 生成
- 使用 Jetson dry-run 验证 UDP 收发

有硬件时额外验证：

- C# 上位机能稳定向 `192.168.10.2:14550` 发送 control JSON
- Jetson 能回传 telemetry，UI 能显示 `pc_alive`、`teensy_connected`、`latest.*` 和 `counts.*`
- DS5 输入预览与发出的 control JSON 一致
- 不与 Python demo 同时向同一个 gateway 发控制包

## 文档维护规则

每次完成上位机相关改动后：

1. 更新 `开发进展.md` 的模块状态。
2. 追加当日完成内容、验证方式和遗留问题。
3. 如果协议、部署方式、UI 信息架构发生变化，同步更新 `项目主文档.md`。
4. 如果影响后续 agent 工作规则，同步更新本文件。
5. 如果所在目录没有 git 仓库，明确说明无法在该目录提交；不要误提交到 `Controller` 或 `ROV_Teensy41`。

## 当前已确认

- C# 第一版采用“轻量 ViewModel + Service”，不引入 Prism / ReactiveUI。
- V1 UI 先做一个仪表盘主界面，左侧导航先保留视觉结构。
- 下一步先实现 Jetson/Teensy telemetry 显示闭环，再接 DS5 控制闭环。
- 急停功能暂不进入第一阶段，等下半年 Jetson/Teensy 安全协议明确后再做。
- DS5 mapping debug 面板等实现 DS5 功能映射时再做。

## 当前待确认

- 视频第一版是否只做占位，不接 LibVLCSharp / FFmpeg。
- C# 上位机目录是否初始化独立 git 仓库，方便后续按“每个可用功能后 commit”执行。
- 本机开发环境需要安装 .NET 10 SDK；当前命令行仅检测到 runtime，无法执行 `dotnet build`。
