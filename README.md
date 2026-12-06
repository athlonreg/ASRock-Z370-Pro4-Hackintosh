# ASRock Z370 Pro4 Hackintosh
Hackintosh EFI Bootloader for ASRock Z370 Pro4

当前目标为 **OpenCore 1.0.8 RELEASE + macOS Tahoe 26.7.3**。仓库提供核心配置与 BE200 实验配置两个分支；两者都尚未在这台 ASRock Z370 Pro4 实机上完成 Tahoe 26.7.3 验证，不能把静态校验通过等同于硬件功能正常。

## EFI 分支

| 分支 | 用途 | BE200 Wi-Fi / 蓝牙 |
| ---- | ---- | ------------------ |
| `update/opencore-1.0.8-tahoe-26.7.3` | 核心引导、Vega、有线网卡及原 USB 配置 | 不加载实验驱动 |
| `experimental/be200-tahoe-26.7.3` | 在核心配置上单独测试 BE200 与 OCLP-CustoMac | 加载实验驱动，未经本机验证 |

“核心配置”只表示不包含 BE200 实验组件，不代表 Tahoe 26.7.3 已完成适配认证。测试时必须保留一个可启动的回退 EFI，不要直接覆盖唯一可用的 EFI 分区。

## 详细配置

| 类型     | 配置                                                       |
| -------- | ---------------------------------------------------------- |
| 处理器   | 英特尔 Core i7-8700 3.2GHz 六核心十二线程                  |
| 主板     | 华擎 Z370 Pro4                                             |
| 内存     | 海盗船 DDR4 3200MHz 16GB x 2                               |
| 硬盘     | 三星 SM961 256GB、海康威视 C2000 Pro 1TB、西部数据蓝盘 2TB |
| 显卡     | 华擎 AMD Radeon RX Vega 56 8GB (已刷 Vega 64)              |
| 显示器   | 华硕 VG258QR 24.5寸 1080P 165Hz                            |
| 无线网卡 | Intel BE200                                                |
| 以太网卡 | Intel I219V + RTL8125 2.5G                                 |
| 声卡     | ALC892                                                     |

## 核心配置组件

| 组件 | 版本 | 来源 / 说明 |
| ---- | ---- | ----------- |
| OpenCore | 1.0.8 RELEASE | [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)，包含 `BOOTx64.efi`、`OpenCore.efi`、OpenRuntime、OpenCanopy、ResetNvramEntry、ToggleSipEntry、OpenShell、ResetSystem |
| Lilu | 1.7.2 | [Acidanthera](https://github.com/acidanthera/Lilu/releases/tag/1.7.2) |
| VirtualSMC | 1.3.8 | [Acidanthera](https://github.com/acidanthera/VirtualSMC/releases/tag/1.3.8) |
| SMCProcessor | 1.3.8 | VirtualSMC 官方 RELEASE 包 |
| SMCSuperIO | 1.3.8 | VirtualSMC 官方 RELEASE 包 |
| WhateverGreen | 1.7.1 | [Acidanthera](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1) |
| AppleALC | 1.9.8 | [Acidanthera](https://github.com/acidanthera/AppleALC/releases/tag/1.9.8) |
| NVMeFix | 1.1.3 | [Acidanthera](https://github.com/acidanthera/NVMeFix/releases/tag/1.1.3) |
| RestrictEvents | 1.1.6 | [Acidanthera](https://github.com/acidanthera/RestrictEvents/releases/tag/1.1.6) |
| LucyRTL8125Ethernet | 1.2.4 | [Mieze](https://github.com/Mieze/LucyRTL8125Ethernet/releases/tag/V1.2.4) |
| IntelMausi | 1.0.8 | [Acidanthera](https://github.com/acidanthera/IntelMausi/releases/tag/1.0.8)，版本不变，重新使用官方 RELEASE 包 |
| USBInjectAll | 0.7.5 | 保留原 EFI 文件，未重新生成端口映射 |
| HfsPlus.efi | 无独立版本号 | [OcBinaryData](https://github.com/acidanthera/OcBinaryData) 快照 `640e7e9240938f2529e725351e1e1150dc3569db` |
| 引导 Resources | OcBinaryData 快照 | 与 HfsPlus 使用同一快照；原 `Acidanthera\GoldenGate` 主题资源仍可用 |

OpenCore 1.0.8 RELEASE 对应提交为 `6fe4d15cb66596d99d8cfedce69d8fc6dad71886`。OcBinaryData 快照中 HfsPlus 路径最近一次变更为 `c2a98980d30e39a571a2843ab26aa8d2b9188094`（2023-01-04）。

### 保留的硬件配置

- `SSDT-VEGA.aml` 与其 DSL 源文件未修改，继续包含原 Vega PowerPlay、`ATY,Iriri`、Vega 64 型号及 HDAU 属性。
- `SSDT-PLUG-_PR.PR00.aml` 与其 DSL 源文件未修改。
- ALC892 仍使用 `PciRoot(0x0)/Pci(0x1f,0x3)`，`layout-id` 保持整数 `1`。
- USBInjectAll 0.7.5 及其配置保持不变；未删除或重绘 USB 端口。
- SMBIOS 型号仍为 `MacPro7,1`，SystemSerialNumber、MLB、SystemUUID 和 ROM 均未重新生成或替换。文档和校验报告不展示这些字段的实际值。

### 配置修复

- 按 OpenCore 1.0.8 `Sample.plist` 补齐五个 UEFI Driver 条目的 `HideVerbose` 字段。
- UEFI Driver 顺序为 OpenRuntime → HfsPlus → OpenCanopy → ResetNvramEntry → ToggleSipEntry。
- 将实际文件 `HFSPlus.efi` 重命名为配置引用的 `HfsPlus.efi`，避免在大小写敏感文件系统上失配。
- 使用 VirtualSMC 1.3.8 官方包替换 VirtualSMC、SMCProcessor、SMCSuperIO 中原先含 Git 冲突标记且无法解析的 `Info.plist`。
- 核心分支不加载 AMFIPass、AirportItlwm、IOSkywalkFamily、IO80211FamilyLegacy、IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup 及对应 IOSkywalk Block；这些组件只在原始备份和实验分支中保留。
- 未把 Sample.plist 中其他机器的示例 DeviceProperties、NVRAM 或 ACPI 示例盲目加入本机配置。

## BE200 实验边界

实验分支额外使用以下组件，核心分支的 `OpenCore` 目录中不包含这些文件：

| 组件 | 版本 | 来源 |
| ---- | ---- | ---- |
| AirportItlwm.kext | 2.0.0（AirportItlwm-Tahoe） | [kgp-macPro/AirportItlwm-Tahoe](https://github.com/kgp-macPro/AirportItlwm-Tahoe/releases/tag/v2.0.0) |
| IntelBluetoothFirmware.kext | 2.5.1 | [lshbluesky/IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware/releases/tag/v2.5.1) |
| IntelBTPatcher.kext | 2.5.1 | 同上 |
| BlueToolFixup.kext | 2.7.2 | [Acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2) |
| AMFIPass.kext | 1.4.1 | 从原 EFI 备份恢复，增加 `-amfipassbeta` |
| IOSkywalkFamily.kext | 1.0 | 从原 EFI 备份恢复 |
| IO80211FamilyLegacy.kext | 12.0 | 从原 EFI 备份恢复 |
| AirPortBrcmNIC.kext（插件） | 14.0 | 随原 IO80211FamilyLegacy 恢复 |

实验配置默认使用 VHT，不添加 `-itlwmhe`、`-itlwmbf` 或 `-novht`。启动参数只新增 `-amfipassbeta`；`DisableIoMapper=false` 只是 mapped DMA 测试路径的配置前提，不能证明 AppleVTD 已启用，也不能证明 BE200 实际使用 mapped DMA。

实验分支同时恢复原 IOSkywalk Block 和 `bluetoothExternalDongleFailed`、`bluetoothInternalControllerInfo` 两个蓝牙 NVRAM 参数。被注释的 Broadcom IOName 仿冒条目作为历史配置保留，但键名仍以 `#` 开头、不会启用，也没有把它冒充为 BE200 的 PCI 路径。

**仅安装 AirportItlwm.kext 不足以让 BE200 工作。** 该驱动要求 [OCLP-CustoMac 3.0.0+](https://github.com/kgp-macPro/OCLP-CustoMac/releases/tag/v3.0.0) 以及与当前 Tahoe 系统匹配的 Ventura Legacy/Modern Wireless 根补丁、KDK 和安全设置。仓库不附带 OCLP 应用，也没有执行任何根卷补丁。系统更新后必须按对应版本文档重新核对补丁状态。

原 BIOS 建议中的“VT-d 禁用”与 AirportItlwm-Tahoe 的 AppleVTD/mapped DMA 测试目标存在冲突。实验前应按 OCLP-CustoMac 与 AirportItlwm-Tahoe 文档核对 VT-d、DMAR 和实际 DMA 模式，不要仅修改 OpenCore 字段后就认定环境满足要求。

AirportItlwm-Tahoe 2.0.0 的公开 BE200 测试记录基于 Tahoe 26.7.2，并非 26.7.3，也不是这块 ASRock Z370 Pro4。以下项目均未在本机验证：BE200 控制器识别、Wi-Fi 联网及 VHT/HE 实际协商模式、蓝牙配对、睡眠唤醒、AirDrop、Handoff、Continuity，以及 OCLP 根补丁后的系统稳定性。Wi-Fi 7 EHT/MLO、6GHz 和 320MHz 不属于该 2.0.0 路径的支持承诺。

## Tahoe 26.7.3 注意事项

- AppleALC 项目说明指出，macOS 26 自 DP2 起移除 AppleHDA；需要 AppleHDA 的配置可能需要额外恢复措施。AppleALC 1.9.8 与原 `layout-id=1` 被保留，但这不足以证明 ALC892 在 Tahoe 26.7.3 上可用，仓库也没有加入未经验证的音频根补丁。
- Lilu 1.7.2、NVMeFix 1.1.3、RestrictEvents 1.1.6 的发布说明包含 macOS 26 相关修复或常量，但不代表整台机器已通过 Tahoe 验证。
- Vega SSDT、USBInjectAll、I219V、RTL8125 的配置完成了静态一致性检查；显卡加速、音频输入输出、全部 USB 端口、有线网络及睡眠唤醒仍需实机测试。
- `revpatch=sbvmm`、`ipc_control_port_options=0`、`csr-active-config`、`SecureBootModel=Disabled` 等原设置未被擅自重写。修改 SIP 或安全策略会降低系统保护，测试后应按实际使用情况复核。

## 安装与回退

1. 挂载 EFI 分区并备份现有 `EFI` 目录，保留另一个可启动介质。
2. 将所选分支中 `OpenCore/BOOT` 和 `OpenCore/OC` 两个目录复制到 EFI 分区的 `EFI` 目录内。
3. 首次测试前再次核对 BIOS、目标 macOS 版本、OCLP/KDK 要求及 SMBIOS，不要在不同机器之间直接复用序列号信息。
4. 核心分支用于排除 BE200 实验组件干扰；实验分支只用于单独测试 BE200/OCLP 组合。
5. 出现无法启动、根补丁异常或网络驱动问题时，停止继续写入系统卷，恢复先前可启动的 EFI。

原始 OpenCore 已保存为 `Backup/OpenCore-master-0b2ec0d.zip`，基线为 `0b2ec0d12fcc324fc3747a16391d736b9a83824b`，ZIP SHA-256：

```text
878b891a92921f8a0182df8733daa34c1035791e9396d70b8c70f54ed75cb843
```

备份内含有原 SMBIOS 数据，分发备份时应按敏感配置处理。

## 静态校验

2026-12-06 使用 OpenCore 1.0.8 官方包中的 `Utilities/ocvalidate/ocvalidate` 校验核心配置：

```text
Completed validating OpenCore/OC/config.plist in 1 ms. No issues found.
```

附加静态检查结果：

- 所有启用的 ACPI、Kext、UEFI Driver、Tool 路径及 Kext 可执行文件均存在。
- BOOTx64、OpenCore、官方 Drivers/Tools、核心 RELEASE Kexts、HfsPlus 和 Resources 均与各自官方来源逐文件一致；USBInjectAll 与原 EFI 一致。
- 所有启用 Kext 的 Info.plist 均可解析。
- Lilu 在 VirtualSMC、SMCProcessor、SMCSuperIO、AppleALC 等 Lilu 插件之前加载。
- ALC892 `layout-id=1`、USBInjectAll 0.7.5、Vega SSDT 和 SMBIOS 前后保持一致。
- `SSDT-VEGA.aml` SHA-256：`375001d3210fa5fdd1b4b59ab7841a95ae8e7303185cbfb67aef4c04159dac56`。
- `SSDT-PLUG-_PR.PR00.aml` SHA-256：`5c58ee91d3109ee21c7ef2cb411e6d3a589ba5a16a5880ce62e1672e984d260a`。

实验分支使用同一 OpenCore 1.0.8 校验工具得到：

```text
Completed validating OpenCore/OC/config.plist in 1 ms. No issues found.
```

实验分支共 19 个启用 Kext，附加顺序为 IOSkywalkFamily → IO80211FamilyLegacy → AirPortBrcmNIC → AMFIPass → AirportItlwm → IntelBluetoothFirmware → IntelBTPatcher → BlueToolFixup。静态审计确认：

- 所有启用路径和 plist 检查无错误，IOSkywalk Block、`-amfipassbeta`、蓝牙 NVRAM 和 `DisableIoMapper=false` 均符合本分支的实验设计。
- `-itlwmhe`、`-itlwmbf`、`-novht` 均未加入。
- AMFIPass、IOSkywalkFamily、IO80211FamilyLegacy 与原 EFI 备份逐文件一致；AirportItlwm、IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup 与各自官方发布包逐文件一致。
- AirportItlwm-Tahoe 2.0.0 ZIP SHA-256 为 `a05274cdd6c04a9bf8b1c95fa8c866977f80b67c9ad4a92486b375199b4f536a`，与发布方 `SHA256SUMS-r14.txt` 一致。
- AirportItlwm 可执行文件 SHA-256 为 `ab8688febf2ccc78984ea6b2b9be933cb14317bc7951983330ffadab32d3a2f8`，与 2.0.0 安装文档一致。
- ALC892、USBInjectAll、Vega SSDT、SMBIOS 以及被注释的历史 Broadcom 条目均与原配置保持一致。

配置与主程序 SHA-256：

| 文件 | SHA-256 |
| ---- | ------- |
| 核心分支 `OpenCore/OC/config.plist` | `e85815b07cb61502ce199abb9e8d5db46b5049280d24b3ad48e1f975a743ce6c` |
| 实验分支 `OpenCore/OC/config.plist` | `2685c7b86b372326fae970e733432b7b97485b91913b959216ac084a7196f291` |
| 两分支共用的 `OpenCore/BOOT/BOOTx64.efi` | `d0163dfbe5d2ea46aececd7d7349acfa5b75dfed2993e8489816f3dda71914c8` |
| 两分支共用的 `OpenCore/OC/OpenCore.efi` | `9ef21f9d846a992c030fa5858736a6d9efa70a3b4ad88b8d747338bb457b14d4` |

这些结果只覆盖配置结构、路径、版本、二进制来源和保留项，不构成真实硬件验证，也不表示 OCLP 根补丁已执行。

## BIOS

- 高级 -> CPU 配置 -> CFG Lock -- 关闭
- 高级 -> CPU 配置 -> Intel 虚拟化技术 -- 开启
- 高级 -> USB 配置 -> XHCI Hand-off -- Enabled
- 引导 -> 闪速启动 -- 关闭
- 引导 -> CSM(兼容性支持模块) -> CSM -- 关闭
- 高级 -> 芯片组配置 -> Above 4G Decoding -- 禁用(有核显的可以启用)
- 高级 -> 芯片组配置 -> VT-d -- 禁用(有核显的可以启用)
- 高级 -> 芯片组配置 -> IGPU 多监视器 -- 禁用(有核显的可以启用)
- 高级 -> 芯片组配置 -> 共享内存 -- 1024M(有核显的设置)

## 致谢

- wyhtc
- [vit9696](https://github.com/vit9696)
- [Acidanthera](https://github.com/acidanthera)
- [RehabMan](https://github.com/RehabMan)
- so on ...

