# 嵌入式

ESP32 系列的项目，从裸机驱动到端侧模型推理和云端看板。
每个概念单独开一个，作为学习过程的记录，主线项目在下面单独列出。

## 主线项目

| 项目                                                                       | 内容                                                                                                        |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| ** esp32-fall-detect (https://github.com/Palpitatese/esp32-fall-detect)** | 腕戴式跌倒检测（ESP32-S3 + MPU6050）：1D-CNN 四类姿态识别 + 冲击/静止双重门限。真摔召回 **88.9%**，全天佩戴误报 **0.32 次/小时**，含完整固件、云端看板与实测数据 |
| ** esp32-sensor (https://github.com/Palpitatese/24_Web)**                       | 物联网监控后台：Flask + Socket.IO + MQTT + SQLite，部署在阿里云，全链路数据上云与可视化                                              |

## 记录

代码是当时的实验快照，非最终形态。

### 实时系统 FreeRTOS与传感器

| 仓库                                                       | 学到什么                           |
| -------------------------------------------------------- | ------------------------------ |
| [03_freertos](https://github.com/Palpitatese/03_freertos) | 控制LED闪烁 + 无源蜂鸣器 + 按键删除任务       |
| [04_freertos](https://github.com/Palpitatese/04_freertos) | 任务的挂起与恢复                       |
| [05_freertos](https://github.com/Palpitatese/05_freertos) | 类似防近视报警器：光敏 + 超声波 + 蜂鸣器 + 一键开关 |
| [06_freeRTOS](https://github.com/Palpitatese/06_freeRTOS) | 二值信号量 / 计数信号量的任务间同步            |
| [08_-MQTT-](https://github.com/Palpitatese/08_-MQTT-)     | 架构重构：把单线程代码拆成"生产者/消费者"双任务      |

### WiFi / MQTT

| 仓库                                                                       | 学到什么                       |
| ------------------------------------------------------------------------ | -------------------------- |
| [11_wifi_STA](https://github.com/Palpitatese/11_wifi_STA)                 | WiFi STA初始化、事件回调、断线重连      |
| [12_wifi-mqtt](https://github.com/Palpitatese/12_wifi-mqtt)               | MQTT连接、订阅、收消息、指令判断         |
| [14_wifi-mqtt](https://github.com/Palpitatese/14_wifi-mqtt)               | 通过MQTT下发 on/off 控制LED状态    |
| [15_wifi-mqtt](https://github.com/Palpitatese/15_wifi-mqtt)               | 断网主动重连 + 离线遗嘱消息            |
| [22_wifi-mqtt-bme280](https://github.com/Palpitatese/22_wifi-mqtt-bme280) | 大main.c 拆成独立模块组件，h暴露接口、c隐藏 |

传感器驱动

| 仓库                                                     | 学到什么                                |
| ------------------------------------------------------ | ----------------------------------- |
| [07_I2C](https://github.com/Palpitatese/07_I2C)         | 独立驱动 BME280：I2C 读芯片 ID、校准参数、原始数据    |
| [30_mpu6050](https://github.com/Palpitatese/30_mpu6050) | MPU6050 组件化：I2C 通信、数据拼接、单位换算、独立采集任务 |

架构与工程化

| 仓库                                                     | 学到什么                                    |
| ------------------------------------------------------ | --------------------------------------- |
| [20_-](https://github.com/Palpitatese/20_-)             | 尝试手写环形缓冲区                               |
| [21](https://github.com/Palpitatese/21)                 | 命令表与命令解析器                               |
| [23_ota-](https://github.com/Palpitatese/23_ota-)       | 16MB Flash 双 OTA 分区、ota_mgr 组件、后台独立下载任务 |
| [25_storage](https://github.com/Palpitatese/25_storage) | 断网本地缓存 + 网络恢复后自动补发                      |

---

> 学习记录类仓库为阶段性实验快照，主线项目请直接看 `esp32-fall-detect`。
