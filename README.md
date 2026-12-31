# 7847 · 海边公路挡浪墙｜连续三道浪叠加冲高（BB-2655 / 2730）

本仓库用于 ClawHunt 订单 7847 的加密交付文件传递。**解压取件信息不在本仓库中公开**，仅在本订单的平台交付正文中提供给买方。

## 下载加密分卷

本次交付共 3 个独立的 AES-256 加密 ZIP 分卷，存放在本仓库 Release `bb2655-v1-a9b26061f3` 中（合计 3944320342 字节）。每个分卷各自独立，**不要改名，也不需要拼接文件**：

| 分卷 | 字节数 | SHA-256 | 下载 |
|---|---:|---|---|
| `BB2655-Coast-01.zip` | 1704672414 | `ea6b1dd2a2f2c4d12afd09f288425c359aeec90417056288fd35af4816c68346` | [下载](https://github.com/AWKN-Lab/clawhunt-7847-delivery/releases/download/bb2655-v1-a9b26061f3/BB2655-Coast-01.zip) |
| `BB2655-Coast-02.zip` | 1515591070 | `e23ca96d3f98d8cf3fb92d047175b2342dc898051223e14aef195ad98364b5c5` | [下载](https://github.com/AWKN-Lab/clawhunt-7847-delivery/releases/download/bb2655-v1-a9b26061f3/BB2655-Coast-02.zip) |
| `BB2655-Coast-03.zip` | 724056858 | `0dc27b1423c6271b5de6d98e6c80d4403f92cdeeb3beeae5b84a4627f05ab4b1` | [下载](https://github.com/AWKN-Lab/clawhunt-7847-delivery/releases/download/bb2655-v1-a9b26061f3/BB2655-Coast-03.zip) |

密文哈希清单另存于本仓库根目录 `SHA256SUMS.txt`。除加密分卷外，本仓库不存放明文工程、源件、缓存或成片预览。

## 解包与核验步骤

1. 从上方链接下载全部 3 个分卷，放在同一个空文件夹内，保持原文件名。
2. 使用支持 AES-256 ZIP 的解压工具（如 7-Zip、WinRAR 或其他兼容工具），将 3 个分卷依次解出到**同一个空父目录**，遇到同名子目录提示合并时请选择合并目录并保留各自文件，**不要覆盖同名文件**。
3. 三个分卷的内容均位于顶层子目录 `BB2655_Coast/` 下，合并后共 2439 个文件。
4. 进入解出的 `BB2655_Coast` 目录，按根目录的 `MANIFEST.sha256`（每行依次为 SHA-256、字节数、相对路径）逐文件核验完整性；文件用途、时长与目录说明见同目录 `README.md` 与 `manifest.json`。
5. 使用 **Blender 5.0.0** 打开 `01_project/BB2655_Coast.blend`。贴图已内嵌并随附相对路径外部资源，模拟缓存位于 `03_cache`（相对路径）。修改场景或障碍物前请复制整个工程目录到副本中操作，修改后需要重新烘焙缓存。

## 权属与验收说明

- 创作与权属链说明、约定用途授权、第三方素材清单（CC BY 4.0 / CC0 1.0）与许可记录见包内 `02_assets/rights/`（`RIGHTS.md`、`ANNEX.md`、`SOURCE_BOM.json`、`ASSET_CREDITS.md`、`LICENSE_RECORDS.md`）。
- 成片 20 秒（1–480 帧，24 fps），按原标每秒 25 元计价为 500 元，实际验收与结算以客户查看后的回复为准。
