# 电气、接线与供电

## 2026-12-01 电气联调进展

| 项目 | 本次结果 | 待核验 |
| --- | --- | --- |
| 舵机参数 | 使用飞特 FD 工具修改舵机 ID，关节编号见下表。地址 `19` 的卸载条件由 `4` 改为 `13`。 | 逐颗回读编号与卸载条件，核对关节对应关系、零位、方向和限位。 |
| 调试板总线 | 飞特 HD-1910-C001 舵机和 `imu_to_dxl` 小板已接入 HUB。FE-URT-2 扫描到了下表的全部舵机 ID 和 IMU 的 ID `200`，舵机可使能并输出扭矩。 | 记录扫描截图、供电条件和各关节反馈，验证主控侧总线通信及 IMU 数据。 |
| HAT 转接线 | HAT 侧与飞特线束的接头不同，已安排采购 `AMP2.0-3P ↔ JST EH 3P` 反向转接线。 | 到货后按板卡丝印和原理图做断电导通核对，再测试 `Radxa → HAT → HUB`。 |
| Radxa 镜像 | Radxa Zero 3W 已烧录 Microduck 镜像，能连上 `microduck` 热点。 | 补记镜像版本，确认 Studio 可访问并读取舵机与 IMU。 |
| 发热 | 已记录发热问题。 | 记录发热部位、供电电压、持续时间、舵机是否使能及温度，定位原因。 |

调试板扫描验证的是 `电脑 → FE-URT-2 → HUB → 舵机 / IMU` 这条链路。主控经 HAT 读写设备、IMU 姿态反馈和整机运动仍待验证。

### 舵机和 IMU 编号

| 右腿 ID | 关节 | 左腿 ID | 关节 | 头颈 ID | 关节 |
| --- | --- | --- | --- | --- | --- |
| 10 | 右髋偏航（yaw） | 20 | 左髋偏航（yaw） | 30 | 颈俯仰 |
| 11 | 右髋横滚（roll） | 21 | 左髋横滚（roll） | 31 | 头俯仰 |
| 12 | 右髋俯仰（pitch） | 22 | 左髋俯仰（pitch） | 32 | 头偏航（yaw） |
| 13 | 右膝 | 23 | 左膝 | 33 | 头横滚（roll） |
| 14 | 右踝 | 24 | 左踝 | 34 | 嘴 |

`imu_to_dxl` 小板的总线 ID 由固件固定为 `200`，与舵机共用总线。检测到 `200` 后，仍需通过主控读取 IMU 数据并核对姿态方向。

### 地址 `19` 的卸载条件

飞特将十进制地址 `19`（`0x13`）定义为卸载条件，用位掩码选择哪些异常会让舵机停止输出扭矩。按飞特文档的位定义，值 `4` 只启用过热卸载。改为 `13`（`1 + 4 + 8`）后，仍保留过热卸载，并启用电压异常和过流卸载。本次记录了写入值，各舵机的回读值和保护触发结果待确认。[飞特 STS 内存表](https://ftservo.github.io/ftservo-wiki/reference/parameter/memory-sts/)

## 接线总图

下图按上游飞特版整理，用于核对设备间的连接。具体端口号、电源路径和针脚定义以本机板卡修订版、丝印及实物测量为准。[上游 3D 接线图](https://fanhao375.github.io/microduck-replica/wiring3d/) · [上游电控硬件资料](https://github.com/fanhao375/microduck-replica/tree/master/hardware)

```mermaid
flowchart LR
    Battery[电池] --> Banana[香蕉板 / 电池接口板]
    Banana -->|供电| HUB[HUB 分线板]
    Radxa[Radxa Zero 3W] ---|40 针排针 / UART 与供电| HAT[RPI Robot HAT]
    HAT -.->|TTL 总线 / 转接线待验证| HUB
    HUB --- R[右腿舵机 ID 10–14]
    HUB --- L[左腿舵机 ID 20–24]
    HUB --- Head[头颈舵机 ID 30–34]
    HUB --- IMU[总线 IMU 板 ID 200]
    Radxa ---|MIPI CSI| Camera[IMX219 相机]
    HAT ---|I²C| ToF[VL53L8CX ToF]
    HAT ---|音频输出| Speaker[扬声器]
```

### 连接表

| 起点 | 终点 | 信号或用途 | 本机状态 |
| --- | --- | --- | --- |
| 电脑 USB | FE-URT-2 USB-C | 连接 FD 调试工具 | 已通过调试板扫描到舵机和 IMU。 |
| FE-URT-2 TTL 口 | HUB | 调试时接入 TTL 总线 | 调试板与 HUB 两端的具体针脚待补记。 |
| HUB | 左腿、右腿和头颈舵机 | 共用 TTL 数据线、舵机供电和地 | 已扫描到各舵机，扭矩输出初步验证。 |
| HUB | `imu_to_dxl` 小板 | 共用 TTL 总线，ID `200` | 已发现设备，姿态数据待验证。 |
| Radxa 40 针排针 | HAT | 主控与扩展板的接口 | Radxa 已启动并开热点，排针与 HAT 的通信和供电待联调确认。 |
| HAT TTL 口 | HUB | 主控侧舵机与 IMU 总线 | 反向转接线到货后，核对 `GND`、`V+` 和 `DATA` 的端到端对应关系。 |
| 电池 | 香蕉板 → HUB | 上游整机供电参考 | 本机电池、香蕉板、HUB 与 HAT 的供电路径及电压待确认。 |
| Radxa CSI | IMX219 相机 | 摄像头排线 | 按[采购清单](../bom.md)尚未采购。 |
| HAT I²C 扩展口 | VL53L8CX ToF | 距离测量 | 按[采购清单](../bom.md)尚未采购。 |
| HAT 音频输出 | 扬声器 | 音频播放 | 按[采购清单](../bom.md)尚未采购。 |

### 总线、三针接头与 HAT

- **总线协议**　舵机共用单线半双工 TTL 总线，控制端按设备 ID 发送飞特串行指令。HUB 将设备并接到同一总线，主控可逐个寻址。`imu_to_dxl` 小板在飞特路线下用兼容飞特的固件应答。11 月 23 日的单舵机测试使用 `1 Mbps`，本次联调的波特率待补记。[飞特 HD-1910-C001](https://ftservo.github.io/ftservo-wiki/products/models/hd-1910-c001/main/) · [上游飞特及 IMU 适配](https://github.com/fanhao375/microduck-replica/tree/master/software)
- **三针接头**　飞特舵机原装线为 `AMP2.0-3P`（2.0 mm 间距），上游 RPI Robot HAT 的 TTL 口为 `JST EH 3P`（2.5 mm 间距）。HUB 和 IMU 小板的座子随修订版变化，按本机实物核对系列与针序。转接线到货后，逐针确认两端的地、电源、数据对应关系。[上游板卡 BOM](https://github.com/fanhao375/microduck-replica/blob/master/BOM.md) · [上游新版板卡说明](https://github.com/fanhao375/microduck-replica/tree/master/hardware/新版)
- **HAT**　HAT 是 *Hardware Attached on Top* 的缩写。本项目参考的 Pollen Robotics RPI Robot HAT 通过 40 针排针连接主控，提供半双工舵机总线接口、供电分配、I²C 外设接口和音频接口；相机直接接 Radxa 的 CSI 口。[Raspberry Pi HAT 说明](https://datasheets.raspberrypi.com/product/product-catalogue-2023.pdf) · [上游硬件方案](https://github.com/fanhao375/microduck-replica/blob/master/docs/hardware-teardown.en.md)

## 通电检查记录

| 日期 | 测试链路 | 检查项目 | 读数或结果 |
| --- | --- | --- | --- |
| 2026-11-23 | 电脑 → FE-URT-2 → 单颗 HD-1910-C001 | 通信及外接供电 | FD 在 COM5、`1 Mbps` 搜到 ID `1`，软件反馈 `6.0 V`、`30 °C`。[单舵机调试记录](../../docs/build-log/2026-11-23-mechanical-assembly-servo-check.md) |
| 2026-12-01 | 电脑 → FE-URT-2 → HUB → 舵机和 IMU | 多设备扫描、舵机扭矩使能 | 已搜到 15 个舵机 ID 与 IMU ID `200`；电压、电流、温度读数待补。 |
| 2026-12-01 | 终端 → `microduck` 热点 → Radxa | 镜像启动与热点连接 | 热点可连接；镜像版本与 Studio 联调结果待补。 |

实际接线照片和端子标注存放到 `images/wiring/`。整机通电前按实际板卡和电源规格核对极性、电压与线束，异常时断电并记录发热部位、通电时长和工作状态。
