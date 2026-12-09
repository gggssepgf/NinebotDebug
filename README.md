# Ninebot Debug

面向九号（Ninebot）电动两轮车仪表控制器的 Android 调试与刷写工具，支持 BLE 扫描与 Encryption2 认证、DIS/TFT 固件高速写入与原厂恢复、MZMIX2024 灯效控制以及 MZ3 30 车速显示开关控制。

> **项目说明**：本项目基于原版仓库 [EVWD1337/NinebotDebug](https://github.com/EVWD1337/NinebotDebug) 进行功能增强与问题修复，在保留原版多车型支持的基础上，新增了 TFT Wi-Fi P2P 高速刷写、DIS 蓝牙 OTA 加速、MZ3 30 可控速度显示 DIS + 车机菜单「彩蛋功能」TFT 固件套件，以及 BLE 扫描/配对与救砖交互修复。

## 相对原版的主要优化

- **TFT Wi-Fi P2P 高速刷写**：适配九号车机官方 TCP 16868 协议（自动通过 BLE `0xE3`/`0xEB`/`0xEF` 获取车机热点凭据并直连 SoftAP，128 包窗口 / 16 KB 每 ACK），4 MB 级彩屏固件可在数秒至十余秒内完成写入；不支持 Wi-Fi 或连接失败时支持一键回退至蓝牙兼容写入。
- **DIS 蓝牙 OTA 传输加速**：启用 `CONNECTION_PRIORITY_HIGH`、2M PHY 协商、写锁通知驱动及 224 B Flash 扇区对齐分片，大幅缩短 DIS 蓝牙刷写耗时。
- **MZ3 30 完整可控方案（DIS + TFT + 实时开关）**：
  - 内置 `MZ3_30_speed_toggle.bin` 可控速度显示 DIS 固件（默认保持原厂 25 km/h 表显限制，读写 `DIS[0xFE]` 掉电保存），并在车辆页提供实时勾选开关。
  - 内置 `MZ3_30_TFT_v607_stock.bin`（原厂 v607 / `v2.5.15` 恢复包）与 `MZ3_30_TFT_v607_egg.bin`（3 分区安全补丁包，不修改 Recovery），在车机「设置」菜单第 3 项新增「彩蛋功能」开关，用于**直接在车机端实时切换是否解除 25 km/h 表显限速、显示车辆真实车速**（读写 `DIS[0xFE]`，`0x5A01` 开启真实车速显示 / `0x5A00` 恢复原厂 25 km/h 表显，掉电保存，并与 App 端开关双向实时同步；车机屏幕说明文案刻意低调显示为「开启后可以解锁某些彩蛋功能」）。
- **BLE 扫描、配对与救砖体验修复**：
  - 修复 14 位车辆序列号（如 `4LDA...`）蓝牙广播过滤漏检问题并保留扫描元数据。
  - 修复 Encryption2 临时密钥切换窗口期内旧密钥回包导致的 MAC 校验失败断连问题。
  - 允许在连接蓝牙前预先选择本地 DIS/TFT 固件，且已预选 TFT 固件时跳过鉴权后的额外状态读取，方便在车机异常重启窗口期内快速刷回官方固件。

## 核心功能

- **车辆连接与识别**：支持九号 BLE 过滤扫描与无过滤扫描，根据车辆 SN 前 4 位自动匹配车型方案（车型表维护于 [`VehicleModelCatalog.java`](app/src/main/java/com/reawork/tftpatcher/VehicleModelCatalog.java)），并支持手动切换车型方案。
- **Encryption2 身份认证**：支持本地密钥持久化（Android KeyStore）与临时配对认证。
- **推荐固件与本地固件刷写**：
  - 所有固件写入均采用二次独立确认，刷写过程按实测速率动态估算剩余时间（ETA）。
  - 除内置推荐固件外，支持通过系统文件选择器加载任意自定义 `.bin` 格式的 DIS / TFT 固件。
- **车型特色扩展**：
  - **MZMIX2024**：P 档灯、行车灯、功率峰值爆闪配置与灯效固件 v7。
  - **MZ3 30**：可控速度显示实时开关（`DIS[0xFE]`）及配套彩屏「彩蛋功能」固件（车机设置菜单内直接切换真实车速显示开关）。

## 支持车型与内置固件

内置固件均存放在 [`app/src/main/assets/`](app/src/main/assets/)，完整文件名与 SHA-256 校验值见 [`app/src/main/assets/README.md`](app/src/main/assets/README.md)。

| 车型方案 | 自动识别码（SN 前 4 位） | 内置 DIS 固件 | 内置 TFT 固件 | 说明 |
| --- | --- | --- | --- | --- |
| **MZMIX2024** | `0WDA` 等 | 原厂 v601 / 仅解速 / 时间电压 V1（`0xB1`）/ 灯效 v7 | 原厂 v341 | 支持 P 档灯、行车灯与功率爆闪 |
| **未测试固件** | 手动选择 | 时间电压 V2（`0x33`，与保护板一致） | 原厂 v341 | MZMIX2024 修正电压源方案 |
| **MZ3 30** | `4LDA` / `4LDB` | 原厂 v2.37.8412 / 固定解速 / **可控速度显示（默认不解锁）** | **原厂 v607** / **彩蛋功能 v607（车机真实车速开关）** | App 与车机「设置」第 3 项「彩蛋功能」双向切换是否解除 25 km/h 表显限速 |
| **FZ330** | `36DC` | 原厂 61358 / 速度解锁 v4 | 暂无 | 第三方提供，可通过本地文件刷写 TFT |
| **Mmax2 110P** | `1RDA` / `1RDF` | 原厂 v6.4.1 / 速度解锁 | 暂无 | 第三方提供 |
| **MZ MIX 25** | `2PDE` | 原厂 v3.1.5 / 速度解锁 | 暂无 | 第三方提供 |
| **F2z 110** | 手动选择 | 原厂 v865 / 速度解锁 / 跨包兼容恢复 | 临时固件 v342 | 保留跨包救砖恢复镜像 |
| **F2z 110 Max** | 手动选择 | 原厂 2401 / 速度解锁 | 暂无 | `RAW D3X2FCT` 容器 |

> **MZ3 30 配套使用提示**：
> 1. 需先刷入 **DIS · MZ3 30 可控速度显示固件（默认不解锁）**，车辆页勾选框和车机「彩蛋功能」开关才会生效；切勿在未适配固件上写入 `DIS[0xFE]`。
> 2. 刷入 **TFT · MZ3 30 彩蛋功能固件 · v607** 后，车机「设置」菜单第 3 项会出现「彩蛋功能」开关（实际功能即实时切换是否解除 25 km/h 表显限速、显示真实车速；车机端说明文字低调显示为「开启后可以解锁某些彩蛋功能」），可在仪表端或 App 端随时切换且状态双向同步、掉电保持。

## 构建说明

### 环境要求

- JDK 17
- Android SDK 34
- Gradle 8.7（已包含 Wrapper）

### 编译 Debug APK

Linux / macOS：

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk
./gradlew assembleDebug
```

Windows（PowerShell）：

```powershell
$env:JAVA_HOME = "C:\path\to\jdk-17"
$env:ANDROID_HOME = "C:\path\to\android-sdk"
.\gradlew.bat assembleDebug
```

构建产物位于：`app/build/outputs/apk/debug/app-debug.apk`。

### 发布签名配置

仓库不包含签名密钥。如需本地构建 Release 包，可在项目根目录创建不提交至 Git 的 `keystore.properties`：

```properties
storeFile=/absolute/path/to/release.jks
storePassword=change-me
keyAlias=release
keyPassword=change-me
```

## 源码结构

```text
app/src/main/java/com/reawork/tftpatcher/
  VehicleHandshakeActivity.java  主界面：扫描、认证、车型方案、DIS/TFT OTA 与控制项
  VehicleBleClient.java          BLE GATT 通信、Encryption2 帧收发、DIS/TFT 蓝牙 OTA 与热点凭据读取
  TftWifiOtaClient.java          TFT Wi-Fi P2P SoftAP 连接与 TCP 16868 高速 OTA 传输
  NinebotEncryption2.java        Encryption2 会话加密与校验
  NinebotTea.java                DIS/TFT OTA 容器 TEA 加解密
  PairingKeyStore.java           Android KeyStore 本地配对密钥存储
  VehicleModelCatalog.java       车辆 SN 前缀与车型映射表
  AppUi.java / AppDialog.java    统一深色界面控件与弹窗封装
  Lighting* / PBreath* / Power*  MZMIX2024 灯效控制与功率诊断模块
  SettingsActivity.java          设置页与版本检查
  ContributorsActivity.java      贡献者页面
```

## 相关项目

- 原版上游仓库：[EVWD1337/NinebotDebug](https://github.com/EVWD1337/NinebotDebug)
- 配套 LSPosed 模块与 MZ3 30 固件补丁脚本：[MZ3SpeedToggle](https://github.com/gggssepgf/MZ3SpeedToggle)（在九号出行 App「九号实验室」中注入原生风格开关，并提供可复现的 DIS / TFT 固件补丁脚本）

## 安全说明

- 固件刷写会直接修改车辆控制器与仪表程序，执行前请务必核对车型方案、目标板（DIS / TFT）和固件来源，并在刷写期间保持车辆上电、勿锁车或断电。
- 本仓库仅包含源码与界面实际引用的推荐固件；APK 产物、签名密钥、抓包日志、个人车辆序列号等不会纳入版本控制。

## 许可证

应用源代码基于 [MIT License](LICENSE) 开源。AndroidX/Material 组件以及 Ninebot 相关名称、通信协议与原厂固件版权归各自权利人所有。
