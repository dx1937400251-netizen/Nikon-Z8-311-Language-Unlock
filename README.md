# Nikon Z 8 (C:Ver. 3.11) All-Language Unlock Plugin for ZFlashKit

# 尼康 Z 8（C:Ver. 3.11）多国语言 / 简体中文解锁插件（ZFlashKit 版）

> **⚠️ 版本红线与免责声明 / CRITICAL VERSION RED-LINE & DISCLAIMER**
>
> **【中文】**
> - **本仓库为独立非商业开源项目，与尼康公司（Nikon Corporation）无任何关联，亦未获其授权。**
> - **仅适用于尼康 Z 8 固件 C:Ver. 3.11**（安装前插件引擎会自动核对机内固件版本与完整性，非 3.11 机身会自动拒绝写入）。
> - **本仓库为仿真与离线校验通过版本**：已在开源仿真环境（`WonderLantern/z8-qemu`）中完成多语言菜单切换、全菜单遍历及虚拟卡 RAW 拍摄/回放验证，并通过 `AnyZcam/ZFlashCore` 离线回放校验。但刷写非官方插件始终存在不可逆变砖及失去官方保修的风险，**一切操作后果由使用者自行承担！**
> - **净室与版权合规声明**：本仓库**不包含**任何尼康官方或修改版固件包（`.bin` / `.bi`）、加密或签名密钥、原厂机器码、内部内存地址/逆向笔记或相机 UI 截图。仓库仅提供符合 `SAPLUGIN v6` 规范的 395 字节差分插件文件（零字节原厂代码）。
>
> **【English】**
> - **Independent, non-commercial open-source project — NOT affiliated with or endorsed by Nikon Corporation.**
> - **Strictly for Nikon Z 8 firmware C:Ver. 3.11** (the installer verifies live firmware identity before writing and refuses incompatible versions).
> - **Verified in emulation and offline replay** (`WonderLantern/z8-qemu` menu/capture/playback simulation + `AnyZcam/ZFlashCore` offline plugin verification). Modifying camera firmware carries irreversible bricking and warranty-voiding risks. **Provided "AS IS" with NO warranty — proceed strictly at your own risk!**
> - **Clean-Room & Copyright Compliance**: This repository contains **NO** Nikon firmware binaries (`.bin` / `.bi`), **NO** cryptographic or signing keys, **NO** proprietary machine code, **NO** internal memory addresses/reverse-engineering notes, and **NO** camera UI screenshots. It distributes only a 395-byte `SAPLUGIN v6` plugin file containing zero original Nikon bytes.

---

## 功能简介 / Overview

- **适用机型 / Target Camera**：Nikon Z 8（支持所有区域版本：JPN / CHN / USA / EUR 等）
- **适用固件 / Target Firmware**：C:Ver. 3.11
- **主要功能 / Feature**：解除区域语言显示限制，在设定菜单的语言选项中解锁机身内置的全部多国语言（含简体中文、繁体中文、日语、英语、韩语等），随时可自由切换。
- **可逆安装 / Reversible**：通过 [`AnyZcam/ZFlashKit`](https://github.com/AnyZcam/ZFlashKit) 安装，自动创建回滚记录，随时可点击 **Revert** 一键无损恢复原厂状态。

---

## 插件文件信息 / Plugin File

| 项目 / Field | 值 / Value |
| :--- | :--- |
| 文件路径 / File | [`plugins/z8-lang-unlock-c311.zplugin`](plugins/z8-lang-unlock-c311.zplugin) |
| 格式 / Format | `SAPLUGIN v6`（`AnyZcam/ZFlashKit` 原生格式） |
| 文件大小 / Size | `395` bytes |
| SHA-256 | `0a4b0eafe30f70dff1955e6c48bdeb751410c667ff22df49e1f51f32c92d709f` |
| 影响范围 / Scope | 仅 2 个 NOR 擦除单元，零字节原厂代码，支持一键 `Revert` |

---

## 安装与卸载教程 / Installation & Revert Guide

### 1. 准备条件 / Prerequisites
1. 确认你的尼康 Z 8 当前固件版本为 **C:Ver. 3.11**，并使用**满电原厂 EN-EL15c 电池**。
2. 准备一张 **CFexpress 2.0（PCIe 3.0）Type B 存储卡**（容量 ≤ 2 TB）。
   - ⚠️ **注意**：根据 `ZFlashKit` 官方硬件限制，**CFexpress 4.0（PCIe 4.0）卡与 4 TB 卡无法引导服务模式**，请勿使用。
3. 从 [`AnyZcam/ZFlashKit`](https://github.com/AnyZcam/ZFlashKit/releases/latest) 下载并安装适用于 Windows 11 或 macOS 12+ 的客户端。

### 2. 安装步骤 / Install Steps
1. 下载本仓库中的 [`plugins/z8-lang-unlock-c311.zplugin`](plugins/z8-lang-unlock-c311.zplugin)，建议核对 SHA-256 为 `0a4b0eafe30f70dff1955e6c48bdeb751410c667ff22df49e1f51f32c92d709f`。
2. 打开 **ZFlashKit**，选择 **Nikon Z8**，按照软件界面指引准备好 CFexpress 2.0 引导卡。
3. 将卡插入相机 **CFexpress 卡槽（卡槽 1）**，按 ZFlashKit 页面提示的组合键开机进入服务模式，并使用 USB 数据线连接电脑。
4. 在 ZFlashKit 中选择 `z8-lang-unlock-c311.zplugin`，确认只读预检通过后点击 **Install**。
5. 等待进度提示完成，断开 USB 并正常关机；再次常规开机（不按组合键）后，进入 `设定菜单 → 语言 (Language)` 选择 **`中文(简体)`** 或其他任意内置语言即可。

### 3. 恢复原厂 / Revert to Stock
如需卸载插件并恢复 100% 原始出厂状态，只需再次用引导卡进入服务模式连接 ZFlashKit，点击 **Revert** 即可一键无损还原。

---

## 致谢 / Acknowledgements

- [AnyZcam/ZFlashKit](https://github.com/AnyZcam/ZFlashKit) & [AnyZcam/ZFlashCore](https://github.com/AnyZcam/ZFlashCore) — 尼康 Z 系列可逆插件桌面端与服务模式底层框架
- [WonderLantern/z8-qemu](https://github.com/WonderLantern/z8-qemu) — 用于离线菜单与功能验证的仿真测试框架

## License

Released under the [MIT License](LICENSE). Provided strictly for educational and personal device localization purposes.
