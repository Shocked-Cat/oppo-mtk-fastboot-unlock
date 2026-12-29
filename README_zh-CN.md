## [English](README.md)

# 解锁 Fastboot — 适用于 Oppo MediaTek（Android 11–14 通用版）的 Bootloader 解锁工具

本仓库中的脚本用于基于原厂 *preloader* 创建修改版，并将其中的 Fastboot 锁定标志改为解锁状态。

## 一般说明

- 经测试发现，在 Realme 设备上刷入修改版 preloader 后，将无法再通过实体按键进入 Fastboot 模式；但仍可通过 `adb reboot bootloader` 命令等方式进入 Fastboot。
- Android 10 和 Android 15 及以上版本不支持此补丁。Android 9 也可能不支持，目前只在一台设备上进行过测试。这一限制与处理器型号无关。
- 在不进行校验的情况下，无法完整修改 RAW 部分；我也不知道该如何实现。因此，本仓库提供的方法无法帮助你绕过许多 Oppo 和 Realme 设备上的 LK 校验。

---

## 操作说明

除了使用 Python 脚本，你也可以使用以下工具：在线网站 [PLOnline](https://lf-repo.github.io/PLOnline/)（[开源代码](https://github.com/LF-Repo/PLOnline)），或已编译的可执行文件 [PLPatcher](https://github.com/LF-Repo/PLPatcher/releases/tag/1.0.1)。

**请注意：这些项目与我没有直接关系；我不会跟踪它们是否仍然适用，也没有参与其开发。它们可能大多是通过 Vibe Code 创建的，不过这总比使用那些会窃取个人数据的 `.exe` 文件好……**

- 下载并安装 [Python](https://www.python.org/downloads)，版本需为 3.4 或更高（MTKclient 对应的 Python 版本为 3.10–3.13）。
- 使用 [mtkclient](https://github.com/bkerler/mtkclient)（包括其图形界面）、[GeekFlashTool](https://gitee.com/geekflashtool) 或 [Penumbra](https://github.com/shomykohai/penumbra)，从你的 Oppo 设备读取 preloader（boot1）镜像。如果当前活动槽位是 B，则必须对 boot2 应用补丁。如果设备没有 A/B 槽位，则仍必须对 boot1 应用补丁。
- 将备份的 preloader 放在 `preloader_path.py` 所在目录，并将文件命名为 `boot1.bin`，然后双击运行 Python 脚本。也可以在命令提示符（cmd）中通过命令行运行：`path_preloader.py [input file]`。
- 脚本运行完成后，生成的 preloader 将保存在 `preloader_path` 文件夹中，文件名为 `boot1.bin`。
- 使用受支持的工具将生成的 preloader 写入设备。
- 务必在开发者选项中启用 OEM 解锁（OEM Unlock）。
- 使用 ADB 执行 `adb reboot bootloader` 命令，进入已解锁的 Fastboot 模式。
- 进入 Fastboot 后，执行 `fastboot flashing unlock` 命令。
- 按音量上键或音量下键确认解锁 Bootloader。为避免误操作，请仔细阅读设备在收到解锁请求后屏幕上显示的提示。
- 至此，Bootloader 解锁过程终于完成！

---

## 补丁成功生成时的日志示例

```text
Dev. Max_Shocked-Cat - GitHub
Mode: Default
boot1.bin found state: successfully
Memory type: EMMC_BOOT
Flag block find state: successfully
lock state: 22 (lock)
Write range zeros: 0x800:0x2000
Jump offset code: 0x800 to 0x2000
--------------------
Change BRLYT offset
0x20d: 08 -> 20
0x21d: 08 -> 20
0x211: 08 -> 10
0x212: 08 -> 10
0x221: 08 -> 10
0x222: 08 -> 10
--------------------
Write flag block to: 0x1000
Fastboot lock state: 0x22 -> 00
Create new preloader to: С:\mtkclient\mtkclient_2.0.1\preloader_path\boot1.bin
Press Enter to close
```

---

## 设备支持信息

[点击此处查看已测试设备列表](https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock/blob/main/support_list.md)

- DAA 出现问题并不一定意味着设备不支持解锁，尤其是在尚未测试 `auth_sv5.auth` 的情况下。你可以尝试使用 mtkclient 以外的其他工具。
- 通常可以使用 `oppo_decrypt`，从官方 OFP 或 OZIP 更新包中轻松提取 `auth_sv5.auth` 文件。
- 如果你使用此补丁成功解锁了任何 Oppo 设备的 Bootloader，请提交 Issue，告知我们该方法适用的新设备型号。最好同时提供原版 preloader 和补丁文件，并注明 Android 版本，以及用于读取和写入 preloader 的软件。如果此方法未能奏效，也欢迎反馈。你也可以通过 Telegram 联系我。

## 免责声明

本软件按**“现状”**提供，不作任何明示或默示的担保。使用本工具即表示你知悉并接受以下条款：

- 修改 preloader 或刷入修改后的镜像存在导致设备**永久损坏（变砖）**的高风险。
- 因使用、误用或无法使用本软件而产生的任何后果，均由你自行承担。
- 本项目的维护者和贡献者，对由此可能造成的任何设备损坏、数据丢失、设备故障或法律问题，**不承担任何责任**。
- 本项目仅用于**教育和研究目的**，不得用于非法或未经授权的用途。
- 通过 OTA 升级会覆盖你的 preloader；但如果你按照本仓库预期的方式使用，只会导致 Fastboot 被锁定，而不会使设备变砖。
- 你也可以自行更新 preloader 的 RAW 部分，这应该不会造成问题；但请谨慎操作，因为更新 RAW 可能会引入额外的锁定措施或修复内容。此外，从 Android 14 升级到 Android 15 可能产生不可预料的结果。

只有在充分理解所有风险及其影响后，才应继续操作。

---

## 本项目采用 AGPL-3.0 许可证。详情请参阅 [LICENSE](LICENSE) 文件。

---
