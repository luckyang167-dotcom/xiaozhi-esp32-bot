# XiaoZhi ESP-32 项目指南

## 项目概述

小智 AI 语音助手 — 基于 ESP32-S3/C3 的端侧 AI 对话机器人。通过 I2S 麦克风/扬声器实现语音交互，连接云端 AI 服务进行语音识别和大模型对话。

## 构建命令

```bash
# 设置环境
. $HOME/esp/esp-idf/export.sh

# 设置目标芯片
idf.py set-target esp32s3

# 配置
idf.py menuconfig

# 编译
idf.py build

# 烧录 + 监控
idf.py -p /dev/ttyUSB0 flash monitor
```

## 代码架构

- `main/application.cc` — 状态机核心，控制聊天状态流转 (Idle → Connecting → Listening → Speaking)
- `main/main.cc` — 入口，初始化 NVS、事件循环、启动 Application
- `main/boards/` — 板级抽象，每个子目录代表一种硬件配置
- `main/protocols/` — MQTT 和 WebSocket 双协议实现
- `main/audio_codecs/` — 各音频芯片驱动 (ES8311/ES8388/Box/NoAudio)
- `main/audio_processing/` — ESP-SR 唤醒词 + VAD 检测
- `main/display/` — LVGL 显示 (LCD/OLED/无屏三种后端)
- `main/ota.cc` — OTA 升级，从 HTTP URL 下载固件到 ota_0/ota_1 分区
- `main/settings.cc` — NVS 封装，读写配置到 flash
- `main/led/` — LED 状态指示（单灯/WS2812 灯环）

## 关键概念

### 设备状态机

```
kDeviceStateUnknown → kDeviceStateStarting → kDeviceStateIdle
                                 ↓
kDeviceStateIdle → (唤醒词/按钮触发) → kDeviceStateConnecting
                                                              ↓
kDeviceStateConnecting → (音频通道就绪) → kDeviceStateListening
                                                              ↓
kDeviceStateListening → (说话结束/服务器响应) → kDeviceStateSpeaking
                                                              ↓
kDeviceStateSpeaking → (TTS 播放完毕) → kDeviceStateIdle 或 kDeviceStateListening
```

### 音频流

```
MIC → I2S_IN → [重采样 16kHz] → [ESP-SR VAD/唤醒] → [Opus 编码] → MQTT/WebSocket → 云端
扬声器 ← I2S_OUT ← [重采样] ← [Opus 解码] ← MQTT/WebSocket ← 云端
```

### 添加新开发板

1. 在 `main/boards/` 下新建子目录
2. 实现 `config.h`（定义 GPIO 引脚和采样率）
3. 实现板级 C++ 类（继承 Board）
4. 在 `main/Kconfig.projbuild` 注册新的板类型
5. 在 `main/CMakeLists.txt` 添加新文件

### 通信协议

- 默认 **MQTT+UDP**：MQTT 传控制信令，UDP 传音频流
- 备选 **WebSocket**：单一连接传所有数据

### OTA 更新流程

1. 启动后访问 OTA URL 检查版本
2. 有新版本 → 下载固件到备用 OTA 分区
3. 验证通过 → 设置启动分区 → 重启

## 调试提示

- 日志标签：`main`, `Application`, `Ota`, `Board`, `Codec`, `Protocol`
- 状态切换日志：`STATE: idle|connecting|listening|speaking`
- 内存监控：`Free internal: X minimal internal: Y` 每 10 秒输出
- ESP-SR 唤醒词：默认 `"你好小智"`（nihaoxiaozhi）

## 关键文件

| 文件 | 作用 |
|------|------|
| `main/main.cc` | 入口点 |
| `main/application.cc` | 核心状态机与音频处理 |
| `main/application.h` | 状态枚举与 API |
| `main/CMakeLists.txt` | 构建配置 |
| `main/Kconfig.projbuild` | menuconfig 菜单 |
| `main/protocols/protocol.h` | 协议抽象基类 |
| `main/audio_codecs/audio_codec.h` | 音频编解码器基类 |
| `main/boards/common/board.h` | 板级抽象基类 |
| `sdkconfig.defaults` | 默认配置 |
| `partitions.csv` | 分区表 |

## 编码规范

- C++17 标准
- ESP-IDF 风格命名：`snake_case` 函数和变量，`PascalCase` 类名
- I2S/Callback 回调函数用 `IRAM_ATTR` 标注
- 跨任务通信统一走 `Application::Schedule()` 主循环调度
