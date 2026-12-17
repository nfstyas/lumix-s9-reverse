# lumix-s9-reverse

> Panasonic LUMIX DC-S9（`MC8259` / `pvc04v`，固件 V2.1）的固件结构、密钥获取方法、整机仿真、实机服务控制台注入与社区生态跟踪研究笔记。
>
> 面向**自有设备**的互操作与逆向学习。不提供绕过签名的方法。

## 结论速览

| 问题 | 答案 | 等级 |
|---|---|---|
| 固件能解吗 | 能。容器结构完全解析，55 分区，加密部分用本机取到的密钥可 100% 校验通过 | `[实测]` |
| 密钥能静态拿到吗 | 固件里没有，必须从设备 RAM 读；但这把密钥后被社区仓库 `lumix-s9-prores422` 明文公开（见 [01 §5.4](docs/zh/01-固件与密钥.md)） | `[实测]` |
| 能改固件刷回去吗 | 不能。`+0x220` 是 ECDSA P-256 签名，私钥在厂商侧 | `[实测]` |
| 标定/设置数据在哪 | 实机 EEPROM 的 8 个 `eep_*` 分区；应用启动后把它打包到 RAM `0x1_0F81_0000`（`0x86400` B）。更新包里的是**空白模板**。控制台 `dq` 约 65 KB/s，8.4 秒就能 dump 完 | `[实测]` |
| 能做模拟器吗 | 能。`hesperus` 0.8.1 原生模拟器（Rust，不依赖 QEMU）；导入实机 EEPROM 后界面变中文，7-tap 走完首启进入拍摄界面（live view 画面未建模） | `[实测]` |
| 能跑自己的代码吗 | 能。服务模式下 `eq` 写 RAM + 改命令表指针，断电即恢复 | `[实测]` |
| 能当 USB host 接 SSD 吗 | 不能。控制台 `sethosttrue` 尾调用是空桩（`0x11ccd49a0: ret`），插 SSD 无 VBUS；也还没有 S9 外接 SSD 方案（S5 II 有 `lightbulb`） | `[实测]` |
| 社区"蓝牙闪光灯 mod"能用吗 | 只对 BLE GATT 的 LED 灯有效（`bt_flash`）；神牛 iT32 是 2.4G X 系统，不沾边 | `[实测]` |

## 文档

| 篇 | 内容 |
|---|---|
| [01 固件与密钥](docs/zh/01-固件与密钥.md) | UPD 容器、55 项分区表、加密方案、密钥获取与验证、根文件系统与私有模块 |
| [02 模拟器搭建](docs/zh/02-模拟器搭建.md) | 两条路线：QEMU `s5m2` 机器（§1–§6，NAND 打包、用户态修复）；`hesperus` 原生模拟器 v0.8.1（§7，构建、互证、合成 flash、EEPROM 导入、首启） |
| [03 实机控制台与注入](docs/zh/03-实机控制台与注入.md) | 两种 USB 身份、脚本化进出、`dq`/`eq`/`dd`/`db` 语义、注入闭环验证、USB host 探路（`sethosttrue` 空桩） |
| [04 踩坑与判据](docs/zh/04-踩坑与判据.md) | 失败现象对照表、探针方法论（含读未映射 MMIO 卡死、DSTS 动态位等新坑） |
| [05 进展总结（12-05 → 12-17）](docs/zh/05-进展总结.md) | 时间线摘要（细节指向 01–04 与 02 §7）：生态盘点、模拟器验证、USB host 探路、EEPROM dump、首启到拍摄界面、引用致谢 |

## 时间线（2026-12-05 → 12-17）

- **12-05** 固件结构 / 密钥链 / 服务控制台 / QEMU 整机仿真（01–04 篇）
- **12-12** 生态盘点；复建 `hesperus`（当时叫 `novem`）并与基线互证：`fw info` IV 逐项一致、`fw decrypt` **51/51 SHA 全过**、`fw apply` 合成 256 MiB flash 后跑出相机 UI
- **12-15** 读 S5 II 的 `LoredCast/lightbulb`，整理 S9 对应的硬件块与 host 栈（无现成 SSD 方案）
- **12-17** 控制台 `dq` dump 实机 EEPROM（RAM 副本 8 分区）；`hesperus camera import` 导入 → 中文界面 → 7-tap 首启 → 拍摄界面；离线反汇编证实 `sethosttrue` 是空桩

## 关键事实速查

```
机型 ID        MC8259
容器           UPD\0，块大小 512，encMode=3
分区           55 项（42 加密 / 9 明文 / 4 空），92 B/项
算法           5 轮 AES-128-CBC，每分区独立 IV
校验           明文 SHA-256 存于分区项 +0x1C
签名           ECDSA P-256 r‖s 64 B @ 0x220
密钥           16 B，按机型一把，指纹 6f86818ea989b4c6（SHA-256 前 16 位）
平台           1× Cortex-A53 跑 Linux 4.19.124 + 3 核跑 RTOS
标定副本       RAM 0x1_0F81_0000，0x86400 B（eep_ow_a/b, adj, fix, act_a/b, exp_a/b 顺序打包）
服务控制台     04da:2370 →(0x34 命令+拔插)→ 04da:fffe + /dev/ttyACM0（HJ Shell）
```

EEPROM 8 分区在 flash 的落点（`camera import` 使用）：

| 分区 | flash 偏移 | 大小 | 标记 |
|---|---:|---:|---|
| `eep_ow_a` / `eep_ow_b` | `0x6060000` / `0x6080000` | `0x20000` | 尾字 `0x7DFF` |
| `eep_adj` | `0x60A0000` | `0x20000` | 无 |
| `eep_fix` | `0x60C0000` | `0x20000` | 无 |
| `eep_act_a` / `eep_act_b` | `0x60E0000` / `0x6100000` | `0x200` | 每 512 B 尾 `0x1234` |
| `eep_exp_a` / `eep_exp_b` | `0x6120000` / `0x6140000` | `0x3000` | 每 512 B 尾 `0x1234` |

## 证据等级

全文用三种标记，请按标记判断可信度：

- `[实测]` 在自有设备或本机复现过，数字可查
- `[同代推断]` 由 S5M2 / S5M2X 等同平台机型外推，S9 未逐项复核
- `[待核实]` 尚未验证

## 相关仓库与引用（截至 2026-12-17）

| 仓库 | 我们用了什么 |
|---|---|
| [`hesperus-project/hesperus-emulator`](https://github.com/hesperus-project/hesperus-emulator)（原 `FilipNone/hesperus-novem`，GPL-3.0-or-later） | 原生模拟器本体；`docs/hardware.md` 的硬件图与 RAM 布局；`camera import` / `--controller` / `--readings`。我们做的：构建、逐项互证与实测 |
| [`wlxz-v/lumix-s9-mod`](https://github.com/wlxz-v/lumix-s9-mod) | RAM-only 调制条目与状态参考（v1.8.0，45★，25 条）；`bt_flash`（PR #4，@blink1xxxx1）BLE 闪光灯方案；PR #6 USB 通信修复 |
| [`wlxz-v/latent-venus`](https://github.com/wlxz-v/latent-venus) | State 8 持久化底座、SD 双文件自启包、中文 OSD 菜单包 |
| [`wlxz-v/lumix-s9-prores422`](https://github.com/wlxz-v/lumix-s9-prores422) | ProRes 422 / 422 HQ 内录解锁（RAM-only 派发器 + Bank-7 补丁，v0.9.0-beta.3）；其文档明文公开了 S9 密钥（见 [01 §5.4](docs/zh/01-固件与密钥.md)）；我们用自解分区复核其 `verify_project.py --require-fw` 全部通过 |
| [`LoredCast/lightbulb`](https://github.com/LoredCast/lightbulb)（GPL-2.0-or-later，S5 II） | USB-C SSD 实现（只读参考，未复制代码）：xHCI/MSC/exFAT 分层、寄存器常量、exFAT 写入器算法 |
| [`iampaulc/lumix-s9-firmware-tools`](https://github.com/iampaulc/lumix-s9-firmware-tools) / [`iampaulc/open-camera-firmware`](https://github.com/iampaulc/open-camera-firmware) | UPD 容器/分区结构的独立实现，与我们的 CSV 互相印证 |
| [`wynnmod/s5m2-emulator`](https://github.com/wynnmod/s5m2-emulator) | QEMU `s5m2` 机器模型（12-05 整机仿真的底座） |
| Magic Lumix | 服务模式注入架构的方法论 |
| [`frxncyyy/nova`](https://github.com/frxncyyy/nova) | GX80/GX85 的 SD 固件 mod，邻域参考 |

## 免责声明

本项目仅面向个人自有设备的逆向学习与互操作研究，与 Panasonic 无任何关联。修改固件、写入服务模式内存可能导致保修失效、设备异常甚至永久损坏。风险自负。

## 致谢

方法论参考了公开的 LUMIX 逆向工作，包括 Magic Lumix 的服务模式注入架构、`wynnmod/s5m2-emulator` 的 QEMU 机器模型，以及 S5M2X / S5 / GH5 一线的固件研究成果。各仓库结论按其自述与证据等级引用，详见 [05 · 引用与致谢](docs/zh/05-进展总结.md#6-引用与致谢)。
