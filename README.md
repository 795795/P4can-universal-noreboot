# P4can Universal Summon

**v3.35.3-summon-noreboot** · 简体中文 | [English](README.en.md)

一个面向特斯拉的 **CAN 总线解锁固件**，刷在 Waveshare ESP32-P4-WIFI6（3×TWAI）开发板上。它在原车 CAN 总线上读取、改写、重发特定报文，实现**无限距离召唤**与 **TLSSC / 召唤解锁**，并修复原版固件上车后**车机反复重启**的问题。

以上游 [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock) v3.35.3 为基线，**原生功能全部保留**，只做加法。

> ⚠️ **硬件要求**：仅支持 **32 MB Flash 的 REV3 板子**。16 MB 或 REV1 板子刷入会变砖，需 USB 救砖。

> ⚠️ **使用前必读**：本固件会改写车辆 CAN 总线报文，属于高风险改装。请先阅读文末的[免责声明](#免责声明)。

---

## 核心特性

### 1. 无限距离召唤

原车召唤受蓝牙 / UWB 距离限制，通常只有 ±85 m 左右。本固件把召唤距离**从蓝牙范围扩展到 4G/5G 覆盖的任何地方**——只要手机有网络，车在有网络的地方，就能召唤。

**工作原理**

固件在 CHASSIS 总线上同时监听两路位置报文：

| 报文 | 来源 | 作用 |
|---|---|---|
| `0x309` | 车端 | 车辆自身 GPS 位置 |
| `0x3DB` | 手机端 | 手机上报给车的位置 |

固件把 `0x3DB` 里的手机坐标**改写成车端 `0x309` 的坐标**，让车端认为手机就在车旁边，从而放行召唤指令。

**安全机制**

- **只改坐标，不动标志位** — `0x3DB` 的 byte7 高 7 位原样保留，只替换经纬度，不破坏车端的其它判断
- **10 Hz 心跳补发** — 手机帧之间由固件按 100 ms 间隔持续补发，车端不会因丢帧而中断
- **5 秒新鲜度失效** — 手机信号丢失超过 5 秒立即停止改写，状态回到待机。**松手即停**的语义完整保留
- **真实帧新鲜度检查** — 只在两路报文都真实、新鲜时才动作，不凭空造帧
- **Model Y L 自动排除** — 该车型不支持，固件会识别并拒绝发送，不会乱发报文

> 本功能在编译期**强制开启**，没有 NVS 开关也没有网页开关，不存在"忘了关"的情况。

### 2. 免重启修复

原版固件上车后会导致**车机反复重启**。本固件移植了针对性的修复逻辑：

- **缓存车端 `0x331` 报文**，在车端静默窗口内按 100 ms 间隔补发修正值
- **车端在发就让位** — 检测到车端自己正在发 `0x331` 时立即让位，绝不与车端帧交替注入总线
- **已达标值不重复发** — 车端报文已是目标值时直接跳过，不做无谓的总线负载
- 需要同时开启 **Banned Car** 与 **TLSSC Restore** 两个开关才生效（前置条件在界面上有明确提示）

### 3. 界面设计

采用本仓库自研的仪表板界面：

- **首页** — 灯光面板与常用开关，一屏可达
- **设置页** — 车型 / 拓扑 / 转向方式选择，以及各功能开关
- **免重启状态指示** — 实时显示补发窗口、缓存状态与计数
- **明确的错误提示** — 车型未配置时直接提示「车型未配置 · 请先到设置页选择车型」，而不是静默禁用

相比上游界面，**移除了 More 页及其后端依赖**，界面更干净，固件体积也更小。

### 4. 原生功能全部保留

上游 v3.35.3 的功能一个没删，包括：

Nag-killer · Advanced EAP · EU 解锁 · 召唤解锁（±85 m）· TLSSC 区域激活 · Continuous AP · ISA 提示音抑制 · 国家 / 地图区域伪装 · 视觉限速设置 · 踏板地图 · S3XY 按钮蓝牙 · 关闭「确认自由变道」· 关闭驾驶员监控 · 灯光（实验性）· 电池预热（Beta）· SmartShift · 抓包 · Wi-Fi 上行

部分功能需要有效的 EAP / FSD 订阅。

---

## 快速上手

### 第一步：接线

| 物理总线 | 控制器 | TX | RX |
| --- | --- | --- | --- |
| CAN 1 BODY | CAN 1 | GPIO20 | GPIO21 |
| CAN 2 CHASSIS | CAN 2 | GPIO22 | GPIO23 |
| CAN 3 PARTY | CAN 3 | GPIO26 | GPIO27 |

**2026 年 4 月之后的 Model Y / YL**（使用 YL 车型配置）：

| 物理总线 | 控制器 | TX | RX |
| --- | --- | --- | --- |
| CAN 1 VH | CAN 1 | GPIO20 | GPIO21 |
| CAN 2 BODY | CAN 2 | GPIO22 | GPIO23 |
| CAN 3 PARTY | CAN 3 | GPIO26 | GPIO27 |

推荐硬件配置：ESP32-P4 + 3 × SN65HVD230，移除 120 Ω 终端电阻，开启高速模式。

### 第二步：刷机

从 [`firmware/`](firmware/) 目录下载：

| 文件 | 用途 |
|---|---|
| `P4can-universal-summon-v3.35.3-REV3.X-OTA.bin` | **OTA 升级包**，在网页里直接上传，保留原有配置 |
| `P4can-universal-summon-v3.35.3-REV3.X-FULLFLASH.merged.bin` | 32 MB 整片镜像，USB 线刷用，会清空全部数据 |

已刷过本固件的用户走 OTA 即可，页面地址是 `http://192.168.4.1/update`。

### 第三步：连接与使用

1. 板子上电后会自动开一个热点
   - 名称：**`P4-CAN-XXXX`**（XXXX 是 MAC 地址末两位）
   - 密码：**`12345678`**
2. 手机或电脑连上这个热点
3. 浏览器打开 **`http://192.168.4.1`**
4. **先到设置页选择车型**（这一步必须做，否则功能开关会被禁用并给出提示）
5. 按需开启功能。免重启需要同时打开 **Banned Car** 和 **TLSSC Restore**

热点名称和密码可以在设置页里改，改完存进 NVS，重启后仍然生效。

---

## 相对上游的改动

| 文件 | 改动 |
|---|---|
| `pin_config.h` | CAN2（CHASSIS）引脚改为 **GPIO22 / GPIO23**。上游 v3.35.2+ 默认改成了 50/49，与本板实际接线不符 |
| `summon_range_unlock.h` | 新增。无限距离召唤，编译期强制开启 |
| `eap_norestart.h` | 新增。免重启修复 |
| `service_settings.h` | `chinaRestoreActive()` 升级为「Banned Car + TLSSC Restore」双开关 |
| `vehicle_profile.h` | 新增 TLSSC / Banned 能力判断，Model Y L 不支持 |
| `packet_capture.h`、`p4_uplink.h` | 抓包与 Wi-Fi 上行 |
| `web_api.h` | 补充界面依赖的端点：`/api/capture/*`、`/api/features/banned`、`/api/features/tlssc-restore`、`/api/wifi/uplink`、`/api/summon-range/stats` |
| `dashboard_source.html`、`index_html.h` | 换用本仓库界面，移除 More 页 |

### 已修复的移植缺陷

`canTxBarrierMutex` 是非递归互斥锁。`sruTick()` 与 `eapNrTick()` 在**已持有该锁**的情况下调用 `canTxEpochSnapshot()`，后者内部再次取同一把锁必然失败并返回 0，使 `epoch != 0u` 恒为假——结果是 **10 Hz 召唤心跳**和**免重启补发**永远不会发送。

现已改为持锁期间直接读 `canTxBarrierState.epoch`，与其它已验证的发送路径一致。

这个缺陷在纯 API 回归里测不出来（两个功能都要收到车端帧才会动作），是通过台架注入真实报文发现的。

### 验证状态

| 项目 | 状态 |
|---|---|
| 编译（REV3 / REV1） | ✅ 通过 |
| 界面依赖的 API 端点 | ✅ 与固件路由逐项匹配 |
| 功能开关读写 | ✅ 16 项写操作 + 21 项只读状态 |
| 抓包流程 | ✅ 启动 / 取帧 / 导出 CSV / 停止 / 清空 |
| 召唤坐标改写、标志位保留、10 Hz 心跳、5 秒失效、Model Y L 排除 | ✅ 台架注入验证 |
| 免重启缓存、补发、让位、去重 | ✅ 台架注入验证 |
| **实车 CAN 报文与实际召唤 / 免重启效果** | ⚠️ **尚未实车验证** |

> 台架验证是把合成帧从硬件 RX 的同一入口投递、让全部解码器与发送门控按真实路径执行，但**发送侧只捕获不上总线**。所以它证明了「决策与报文内容正确」，**不能证明物理层**（收发器、波特率、端接电阻）。上车前请确认 CAN1 / CAN3 的端接。

---

## 致谢

本固件站在三个项目的肩膀上：

- [**06066060606060/P4can-universal-unlock**](https://github.com/06066060606060/P4can-universal-unlock) — 提供 v3.35.3 基线与全部原生功能。本固件保留了它的全部特性，只是做了整合与板级适配。
- [**lipanlp/Tesla-P4CAN-Ultra**](https://github.com/lipanlp/Tesla-P4CAN-Ultra) — 无限距离召唤的原始实现。
- [**Kaiser-DMr/p4can-firmware-ban-reboot-fix**](https://github.com/Kaiser-DMr/p4can-firmware-ban-reboot-fix) — 免重启修复的原始实现。

上游的 Android 仪表板：[下载 APK](https://github.com/06066060606060/t2can-universal-unlock/releases/tag/android_1.2.1)

上游社区：[Discord](https://discord.gg/euPbYG8Npc)

---

## 编译

使用 Arduino-ESP32 3.3.12，配置如下：

- 开发板：`ESP32P4 Dev Module`
- Chip variant：**按你的芯片版本选择**
- Flash size：32 MB
- Partition scheme：`app3M_fat9M_16MB`
- PSRAM：enabled
- USB mode：Hardware CDC/JTAG
- CDC on boot：enabled

postv3（REV3 板子）：

```text
esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=32M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio
```

prev3（REV1 板子）：

```text
esp32:esp32:esp32p4:ChipVariant=prev3,FlashSize=32M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio
```

### 芯片版本

编译前请确认你的 ESP32-P4 芯片版本是 **V1.X 还是 V3.X**，选错会导致无法启动。

---

## 免责声明

> 本项目仅供**学习、研究与个人实验**使用。刷机、接线、改装均属高风险操作，使用本固件即表示你已阅读并接受以下全部条款。

**1. 风险自负**

本固件会读取、改写并重发车辆 CAN 总线报文，可能影响车辆的功能、行为与安全系统。一切后果——包括但不限于车辆损坏、功能异常、数据丢失、交通事故、财产损失与人身伤害——**由使用者自行承担**，作者与贡献者不承担任何责任。

**2. 无限距离召唤需要人工看护**

本固件让召唤距离突破蓝牙 / UWB 限制。召唤时车辆会在**无人近距离观察**的情况下自行移动，因此：

- 必须在**视线可及、周围无障碍物**的地方使用，全程有人值守；
- 松手即停机制依赖手机端报文持续到达（5 秒无报文即停止改写），**不要把它当作可靠的自动刹车**；
- 禁止在公共道路、拥挤区域、坡道、充电桩旁等存在安全风险的场所使用。

**3. 实车效果尚未验证**

本版本的召唤与免重启逻辑通过台架注入验证了报文内容与决策路径，**发送侧未真实上总线，实车 CAN 报文与实际车辆效果尚未实车验证**（详见[验证状态](#验证状态)）。首次上车请务必在安全场地、做好随时断电的准备。

**4. 保修与合规**

改装 CAN 总线可能导致**车辆保修失效**，也可能与当地法规、保险条款或车辆软件协议冲突。请自行确认所在地区的合法性，**不得用于任何非法用途**。

**5. 无任何担保**

本项目按「**现状（AS IS）**」提供，不提供任何明示或暗示的担保，包括但不限于适销性、特定用途适用性与不侵权的担保。作者不承诺提供技术支持、后续维护或问题修复。

**6. 第三方代码**

本固件包含来自上游项目的代码（见[致谢](#致谢)），这些代码由其各自作者按其各自条款提供，作者不对其正确性或适用性作出保证。

---

## 许可证

GNU GPL v3 或更高版本。
