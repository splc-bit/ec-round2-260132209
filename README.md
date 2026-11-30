# ec-round2-260132209 · 四自由度舵机机械臂

CVIR 机甲大师 2026 电控组二轮考核。
技术主线：**STM32 + PWM + I2C + USB（CDC / Custom HID） + CMake**。

---

## 1 硬件

| 项目 | 型号 / 规格 | 备注 |
|---|---|---|
| 主控板 | STM32F103C8T6 最小系统板 | 
| 舵机 | SG90 *2 MG90 *2 | 50Hz，脉宽 500~2500µs|
| 舵机电源 | 5V 独立电源 | **与主控共地，禁止从板载 3.3V/5V 取电** |
| 调试器 | ST-Link V2 | SWD |
| 串口 | USB-TTL（CH340） | 115200 8N1，用于调试打印 |

## 2 工具链版本

| 工具 | 版本 |
|---|---|
| STM32CubeMX | 6.18.0 |
| arm-none-eabi-gcc | 14.3.1（STM32CubeCLT 自带） |
| CMake | 4.4.3 |
| Ninja | 1.13.2 |

> 评审会在干净目录按 README 重新构建，以上版本号必须与实际一致。

## 3 构建

```bash
# Debug
cmake --preset Debug
cmake --build --preset Debug

# Release
cmake --preset Release
cmake --build --preset Release
```

等价命令（未使用预设时）：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## 4 目录结构

```
.
├── Core/                 CubeMX 生成的应用与 HAL 入口
│   ├── Inc/
│   └── Src/
├── Drivers/              CMSIS + HAL
├── application/          任务与行为层：控制节拍、插补、状态机
├── bsp/                  板级驱动：PWM、I2C、USART、GPIO、USB 传输
├── components/           可复用组件：MPU6050 驱动、轨迹规划
├── protocol/             帧编解码 + CRC8 + 传输接口（全工程唯一一份）
├── cmake/                工具链文件
├── docs/                 设计说明、检查表、截图
├── CMakeLists.txt
├── CMakePresets.json
└── *.ioc                 CubeMX 工程文件
```

## 5 接线表

| 功能 | 引脚 | 外设 / 说明 |
|---|---|---|
| 底座舵机 q1 | PA0 | TIM2_CH1 |
| 肩舵机 q2 | PA1 | TIM2_CH2 |
| 肘舵机 q3 | PA2 | TIM2_CH3 |
| 夹爪舵机 q4 | PA3 | TIM2_CH4 |
| MPU6050 SCL | PB6 | I2C1 |
| MPU6050 SDA | PB7 | I2C1 |
| 调试串口 TX | PA9 | USART1 |
| 调试串口 RX | PA10 | USART1 |
| USB D− / D+ | PA11 / PA12 | USB_DEVICE FS |
| LED | PC13 | 1Hz 闪烁 |
| 按键 | PB12 | 上拉输入 |

## 6 协议实现

实现《CVIR 通讯协议 V1.0》，与任务书附件一一致。

- 帧格式：`A5 | type | N | payload[N] | CRC8`
- 多字节字段小端序；角度单位 0.1°，int16（900 = 90.0°）
- CRC8：poly `0x07`，init `0x00`，不反射，不输出异或
- 载荷长度 `N > 32` 判为越界

| 类型 | 名称 | 方向 | 载荷 |
|---|---|---|---|
| 0x10 | 状态上报 | 设备 → 上位机 | 19B |
| 0x20 | 目标角度 | 上位机 → 设备 | 11B |
| 0x21 | 模式切换 | 上位机 → 设备 | 1B |
| 0x22 | 急停 | 上位机 → 设备 | 1B |
| 0x23 | 心跳 | 双向 | 1B |
| 0x24 | 版本查询/应答 | 双向 | 2B |

- 协议解析代码位置：`protocol/`（CDC 与 HID 共用同一份，传输层只做封装）
- 传输层实现：`bsp/bsp_usb_cdc.c`、`bsp/bsp_usb_hid.c`

## 7 任务进度

- [ ] T0 板级自检与供电确认
- [ ] T1 单轴 PWM 驱动（四路 50Hz，500~2500µs，步进 ≤2µs）
- [ ] T2 多轴联动与插补（≥200Hz，梯形 / S 曲线）
- [ ] T3 标定与限位保护（上电回零，软限位钳位）
- [ ] T4 I²C 姿态检测（MPU6050，零偏校准，失效安全态）
- [ ] T5a CDC 虚拟串口上报（20~50Hz，10 分钟无丢帧）
- [ ] （选做）T5b Custom HID 双向
- [ ] （选做）T6 状态机
- [ ] （选做）A1 运动学逆解
- [ ] （选做）A2 自制控制器

## 8 AI 使用记录

见 [AI.MD](AI.MD)。相关 commit message 末尾带 `AI:` 与 `Verified:` 两行。

## 9 演示视频

（链接待填）

## 10 设计说明

见 `docs/`：（待填）
