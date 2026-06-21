# 小智 AI 语音助手 (XiaoZhi ESP-32)

<div align="center">

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5-blue)
![LVGL](https://img.shields.io/badge/LVGL-v9-purple)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

## 📖 项目简介

**小智 AI 语音助手** 是一款基于 ESP32 系列芯片的端侧 AI 语音对话机器人。支持实时语音唤醒、语音识别（ASR）、文本转语音（TTS）和 AI 大语言模型对话，同时具备显示交互、IoT 设备控制、OTA 固件升级等丰富功能。

> 项目基于 [xiaozhi-esp32](https://github.com/WikingXu/xiaozhi-esp32) 开发。

### 核心特性

- 🎤 **语音唤醒** — 支持离线唤醒词检测（基于 ESP-SR 框架），免提激活
- 💬 **AI 对话** — 通过 WebSocket/MQTT 连接云端 AI 服务，实现自然语言对话
- 🔊 **高质量音频** — Opus 编解码、I2S 音频输入输出、支持 AEC 回声消除
- 📟 **显示交互** — 基于 LVGL 的图形界面，显示表情、状态、电池、网络等信息
- ☁️ **OTA 升级** — 支持远程固件升级，自动检查新版本
- 🧩 **IoT 控制** — 通过对话控制智能家居设备（灯、音箱等）
- 🔌 **多板支持** — 模块化板级支持，兼容 16+ 种开发板
- 📶 **双协议** — 支持 MQTT+UDP 和 WebSocket 两种通信协议

## 🧰 技术栈

| 技术 | 用途 |
|------|------|
| **ESP-IDF v5.x** | 乐鑫物联网开发框架 |
| **LVGL v9** | 嵌入式图形库，驱动显示屏与 UI |
| **ESP-SR** | 乐鑫语音识别框架（唤醒词 + VAD） |
| **I2S** | 数字音频接口，连接麦克风与扬声器 |
| **Opus** | 音频编解码器，低延迟语音传输 |
| **MQTT** | 物联网消息协议（默认通信方式） |
| **WebSocket** | 全双工通信协议（可选替代 MQTT） |
| **ESP-ADF** | ESP32 音频开发框架组件 |
| **FreeRTOS** | 实时操作系统，多任务调度 |

## 🔧 硬件需求

### 推荐开发板

本项目支持以下开发板（在 `menuconfig` 中选择 `Board Type`）：

| 开发板 | 芯片 | 备注 |
|--------|------|------|
| 面包板新版接线 (WiFi) | ESP32-S3 | 基础 WiFi 方案 |
| 面包板新版接线 (ML307 AT) | ESP32-S3 | 4G 数传方案 |
| 面包板新版接线 (WiFi) + LCD | ESP32-S3 | WiFi + 屏幕显示 |
| ESP-BOX-3 | ESP32-S3 | 乐鑫官方 AIoT 开发套件 |
| M5Stack CoreS3 | ESP32-S3 | M5Stack 核心控制器 |
| Kevin Box 1 / 2 | ESP32-S3 | 第三方桌面 AI 盒子 |
| 正点原子 DNESP32S3 / BOX | ESP32-S3 | 原子系列开发板 |
| 立创·实战派 ESP32-S3/C3 | ESP32-S3 / C3 | 立创系列开发板 |
| ESP-SparkBot | ESP32-S3 | 机器人开发板 |
| AtomS3R + Echo Base | ESP32-S3 | M5Atom 系列 |
| Waveshare ESP32-S3-Touch-AMOLED-1.8 | ESP32-S3 | 微雪 AMOLED 屏 |
| ESP32-S3-Korvo2-V3 | ESP32-S3 | 乐鑫语音开发板 |
| 虾哥 Mini C3 | ESP32-C3 | 低成本方案 |
| Kevin C3 | ESP32-C3 | 低成本方案 |
| 神奇按钮 Magiclick 2.4 | ESP32-S3 | 按钮交互方案 |

### 推荐硬件清单（面包板 DIY 方案）

| 组件 | 型号/规格 | 数量 |
|------|-----------|------|
| 主控 | ESP32-S3-DevKitC 或兼容板 | 1 |
| 麦克风 | INMP441 (I2S MEMS) | 1 |
| 扬声器 | MAX98357 + 3W 喇叭 | 1 |
| 显示屏（可选） | SSD1306 OLED 128×32 / ST7789 LCD | 1 |
| 电源 | 5V/2A USB 供电 | 1 |
| 按钮 | 轻触开关 × 若干 | 按需 |

### 引脚连接表（面包板 WiFi 方案）

以下为标准 `bread-compact-wifi` 开发板配置：

#### I2S 音频（单工模式）

| 信号 | GPIO | 说明 |
|------|------|------|
| MIC_WS | GPIO4 | 麦克风帧时钟 |
| MIC_SCK | GPIO5 | 麦克风位时钟 |
| MIC_DIN | GPIO6 | 麦克风数据输入 |
| SPK_DOUT | GPIO7 | 扬声器数据输出 |
| SPK_BCLK | GPIO15 | 扬声器位时钟 |
| SPK_LRCK | GPIO16 | 扬声器帧时钟 |

#### 按钮

| 功能 | GPIO | 说明 |
|------|------|------|
| BOOT | GPIO0 | 启动/功能键 |
| TOUCH | GPIO47 | 触摸/唤醒按键 |
| VOL_UP | GPIO40 | 音量增加 |
| VOL_DOWN | GPIO39 | 音量减小 |
| RESET_NVS | GPIO1 | 重置 NVS 配置 |
| RESET_FACTORY | GPIO2 | 恢复出厂设置 |

#### 内置 LED

| 信号 | GPIO | 说明 |
|------|------|------|
| LED | GPIO48 | 状态指示灯 |

#### 屏幕（I2C）

| 信号 | GPIO | 说明 |
|------|------|------|
| SDA | GPIO41 | I2C 数据 |
| SCL | GPIO42 | I2C 时钟 |

## 🚀 构建与烧录

### 环境要求

- [ESP-IDF v5.x](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/) 开发环境
- Python 3.8+

### 快速开始

```bash
# 1. 设置 ESP-IDF 环境
. $HOME/esp/esp-idf/export.sh

# 2. 克隆项目
git clone --recursive https://github.com/luckyang167-dotcom/xiaozhi-esp32-bot.git
cd xiaozhi-esp32

# 3. 配置项目
idf.py set-target esp32s3   # 或 esp32c3
idf.py menuconfig
# 在菜单中设置：
#   - Board Type → 选择你的开发板
#   - Connection Type → MQTT+UDP 或 WebSocket
#   - OTA Version URL → OTA 检查地址
#   - WebSocket URL / Access Token（如果使用 WebSocket）

# 4. 编译
idf.py build

# 5. 烧录
idf.py -p /dev/ttyUSB0 flash

# 6. 监控日志
idf.py -p /dev/ttyUSB0 monitor
```

### 分区表配置

项目支持多种分区方案：

| 分区文件 | 说明 |
|----------|------|
| `partitions.csv` | 默认：2×4MB OTA + 模型分区 |
| `partitions_4M.csv` | 4MB Flash 精简版 |
| `partitions_8M.csv` | 8MB Flash 版 |

### 芯片配置

- **ESP32-S3**：使用 `sdkconfig.defaults.esp32s3`，开启 PSRAM、240MHz、8线 SPI RAM
- **ESP32-C3**：使用 `sdkconfig.defaults.esp32c3`，精简配置

### 常见问题

**Q: 编译报错找不到组件？**

```bash
idf.py reconfigure
idf.py clean
```

**Q: 烧录后无法启动？**

检查串口波特率（默认 115200），确认分区表与 Flash 大小匹配。

**Q: 怎么配网？**

首次启动会自动进入配网模式，连接 Wi-Fi 后可通过手机配置。

## 📁 项目结构

```
xiaozhi-esp32/
├── main/                     # 核心代码
│   ├── application.cc/h      # 应用主逻辑、状态机、音频处理
│   ├── main.cc               # 入口函数（NVS 初始化、事件循环）
│   ├── ota.cc/h              # OTA 远程升级
│   ├── settings.cc/h         # NVS 持久化存储
│   ├── background_task.cc/h  # 后台任务调度器
│   ├── system_info.cc/h      # 系统信息（Flash/内存/芯片型号）
│   ├── audio_codecs/         # 音频编解码器（ES8311/ES8388/Box 等）
│   ├── audio_processing/     # 音频处理 & 唤醒词检测
│   ├── boards/               # 板级支持包（各开发板配置）
│   ├── display/              # 显示驱动（LCD/OLED/无屏）
│   ├── fonts/                # LVGL 字体（FontAwesome + 中文字体）
│   ├── protocols/            # 通信协议（MQTT/WebSocket）
│   ├── led/                  # LED 指示灯（单灯/灯环）
│   └── iot/                  # IoT 设备控制（灯/音箱等）
├── docs/                     # 文档
├── CMakeLists.txt            # 顶层构建配置
├── sdkconfig.defaults        # 默认 SDK 配置
├── partitions.csv            # 分区表
└── flash.sh                  # 烧录脚本
```

## 🧠 工作原理

1. **启动初始化** → 初始化 NVS、I2S 音频、LVGL 显示、网络连接
2. **唤醒检测** → ESP-SR 离线唤醒词引擎监听麦克风
3. **语音识别** → 检测到唤醒词后，打开音频通道，将音频流式发送到云端进行 ASR
4. **AI 处理** → 云端大语言模型处理用户输入，生成响应文本
5. **语音合成** → 云端 TTS 将文本转为 Opus 音频流回传
6. **播放响应** → 设备解码 Opus → PCM → I2S 输出到扬声器
7. **表情交互** → 对话期间显示屏同步更新表情和文字

## 📜 许可证

本项目基于 MIT 许可证开源，详见 [LICENSE](LICENSE)。

---

<div align="center">
Made with ❤️ by the XiaoZhi AI Community
</div>
