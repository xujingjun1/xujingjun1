<h1>许境钧 · 嵌入式软件工程师（MCU 固件方向）</h1>

物联网工程 2027 届本科 · 广东深圳 / 广州 · 求职方向：嵌入式软件工程师（MCU 固件）

---

## 技术栈

| 类别 | 内容 |
|---|---|
| 语言 | C（主力）、Python（脚本与模型） |
| MCU | STM32F103C8T6（GPIO / ADC / PWM / 定时器 / 外部中断 / UART / I2C） |
| 通信协议 | UART 自定义变长帧（状态机解析、校验、重同步）、I2C、WS2812 单总线时序 |
| 实时系统 | FreeRTOS（学习中，在项目中实践任务划分与优先级设计） |
| 硬件与调试 | 原理图与数据手册阅读、示波器、逻辑分析仪、万用表、最小系统焊接与故障修复 |
| 工具 | Git、Keil MDK、STM32CubeMX |
| 模型侧（加分） | YOLO 训练与鲁棒性评估、数据增强策略设计 |

---

## 项目

| 项目 | 说明 | 状态 |
|---|---|---|
| [stm32-fire-warning-fw](https://github.com/xujingjun1/stm32-fire-warning-fw) | STM32 + FreeRTOS 多模态火灾预警终端固件（UART 帧协议层已完成，PC 单元测试 16 断言全过） | 进行中 |
| [stm32-voice-smart-home](https://github.com/xujingjun1/stm32-voice-smart-home) | 语音识别智能家居（USART3 中断+空闲收帧 / WS2812 位带时序 / USB VCP / ADC） | 已完成 |
| [road-scene-detection](https://github.com/xujingjun1/road-scene-detection) | 道路场景检测模型鲁棒性优化（零结构改动、零参数增量） | 已完成 |
| [wanheqi-bridge](https://github.com/xujingjun1/wanheqi-bridge) | 让 Muse 助手经 Tailscale 私网读写 Windows 单个文件夹的极简文件桥（纯 Python 标准库，无删除、无命令执行、默认只读） | 已发布 v0.1.1 |
| [xiaozhangben-web](https://github.com/xujingjun1/xiaozhangben-web) | 小账本：温暖的生活记账 Web 应用（Vue 3 + TypeScript + Capacitor，含 OCR 识别账单） | 已上线 |
| k210-vision | K210 视觉端（YOLO → ONNX → nncase INT8 量化 → K210 KPU 推理） | 筹备中（暂未开源） |

---

## 一句话自我介绍

> 本科物联网工程，主攻 STM32 固件开发；在做「STM32 实时控制 + K210 边缘视觉推理」两级异构火灾预警系统，
> 做过 YOLO 模型训练与鲁棒性优化。能读原理图和数据手册，习惯用示波器和逻辑分析仪定位接口问题。

---

## 联系

- 邮箱：2837984967@qq.com
