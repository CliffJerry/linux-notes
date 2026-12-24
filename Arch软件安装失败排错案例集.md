# Arch Linux 软件安装失败排错案例集

> 记录日常使用 `pacman` / `paru` / `yay` 安装软件时遇到的典型失败案例、完整排查思路与可复用的诊断命令。

---

## 案例 1：`paru -S pot-translation-bin` 报 404 且拉出 82 个编译依赖

- **记录日期**：2026-12-24
- **触发命令**：`paru -S pot-translation-bin`

### 一、报错现象
安装一个看似轻量的 `-bin` 预编译软件，却突然提示安装 **82 个包**（包含 `clang`、`cmake`、`meson`、`ruby-*`、`apache`、`php`、`samba`、`gst-plugins-bad` 等），随后下载失败退出：

```text
:: Proceed with installation? [Y/n]
Total ( 8/82) ...
error: failed retrieving file 'meson-1.13.0-1-any.pkg.tar.zst' from mirrors.ustc.edu.cn : The requested URL returned error: 404
error: failed retrieving file 'glib2-docs-2.90.2-1-x86_64.pkg.tar.zst' from mirrors.ustc.edu.cn : The requested URL returned error: 404
error: failed to commit transaction (failed to retrieve some files)
Errors occurred, no packages were upgraded.
```

---

### 二、表面原因 vs 真正根因

1. **表面原因（为什么报 404）**：
   - Arch Linux 是滚动发行版，镜像站很快会删除旧版本号的包文件。本地同步数据库（`/var/lib/pacman/sync/`）略旧，仍按旧版本号去请求 `meson-1.13.0-1` 和 `glib2-docs-2.90.2-1`，导致镜像站返回 `404`。
2. **真正根因（为什么一个 `-bin` 包会拉出 82 个编译依赖）**：
   - 查看 `pot-translation-bin` 的 `PKGBUILD` 发现其依赖老旧的 **`webkit2gtk`**（4.0 版本）；
   - Arch 官方仓库早已移除 `webkit2gtk`（仅保留新版 `webkit2gtk-4.1`），导致 `webkit2gtk` 与 `libsoup` 跌落到了 AUR；
   - `paru` 自动从 AUR 拉取 `webkit2gtk` 准备**从 C++ 源码现编**（编译耗时 1–2 小时且污染系统），那 82 个包全是 `webkit2gtk` 的编译期依赖（`makedepends`）。

---

### 三、标准排错步骤（遇到类似问题照着查）

#### 第 1 步：查看 `pacman` 日志，确认实际试图安装的依赖清单
```bash
tail -n 30 /var/log/pacman.log
```
如果发现一个普通软件突然要装 `clang`、`cmake`、`meson`、`ninja`、`gtk-doc`、`rust` 等大量构建工具，**立刻警惕有底层依赖跌落到了 AUR 正在源码编译**。

#### 第 2 步：检查 AUR 助手拉取了哪些源码包与 `PKGBUILD`
```bash
# 查看 paru 刚拉取的 AUR 目录（yay 路径为 ~/.cache/yay/）
ls -la ~/.cache/paru/clone/
# 本次输出：libsoup  pot-translation-bin  webkit2gtk  <-- 一眼看出多余的底层包！

# 查看目标包的依赖声明
cat ~/.cache/paru/clone/pot-translation-bin/PKGBUILD | grep -E '^(depends|makedepends)='
```
本次查到关键行：
```bash
depends=('webkit2gtk' 'gtk3' 'libayatana-appindicator' 'xdotool' 'libxcb' 'libxrandr' 'tesseract' 'tessdata')
```

#### 第 3 步：如何检查某个依赖是否在官方库中丢失（核心技巧）

| 诊断命令 | 作用与判断方法 |
| :--- | :--- |
| `pacman -Si <包名>` | **只查官方及已启用的同步仓库**（`core`/`extra`/`multilib`/`archlinuxcn`）。若返回 `error: package '...' was not found`，说明**官方库已无此包** |
| `pacman -Ss '^<包名前缀>'` | 搜索官方库里是否存在**新版本号替代包**（例如 `pacman -Ss '^webkit2gtk'` 可看到官方只保留了 `webkit2gtk-4.1`） |
| `paru -Si <包名> \| grep -E '^(Repository\|Depends On\|Make Deps)'` | 查看该包实际来自哪个仓库：若 `Repository : aur`，即确认已掉出官方库；同时可一眼看到它拖家带口拉了多少 `Make Deps` |
| `pacman -Qqm` | 列出本机**已安装但目前不在官方同步库**里的所有包（AUR 包 + 已被官方移除的旧包） |
| `pacman -Qdt` | 检查本机是否有因卸载软件残留的孤儿依赖 |

实际验证示例：
```bash
# 1. 查 webkit2gtk 是否还在官方库
pacman -Si webkit2gtk
# 输出: error: package 'webkit2gtk' was not found  -> 确认官方库已移除！

# 2. 查官方库里的替代版本
pacman -Ss '^webkit2gtk'
# 输出: extra/webkit2gtk-4.1 ...  -> 官方已迁移至 4.1

# 3. 查 AUR 版 webkit2gtk 到底拉了多少编译依赖
paru -Si webkit2gtk | grep -E '^(Repository|Depends On|Make Deps)'
```

#### 第 4 步：解决 404 报错的正确姿势（避开部分升级坑）
如果确认要装的包都在官方库、单纯因为本地数据库过期报 `404`：
```bash
# 正确：始终做全系统同步升级后再装新包
sudo pacman -Syu
sudo pacman -S <包名>

# 错误（切勿单独使用！）：
# sudo pacman -Sy <包名>   <-- 会造成部分升级（Partial Upgrade），可能引发动态库不兼容！
```
如果刷新后某个镜像源仍 404，可用 `reflector` 或编辑 `/etc/pacman.d/mirrorlist` 切换同步正常的镜像站。

#### 第 5 步：清理失败残留并选择更优替代方案
遇到老旧 AUR 包依赖已退库的大型 C++ 组件（如 `webkit2gtk`、`qt5-webkit`、`electron` 老版本）：
1. **及时止损，清理未完成的构建缓存**：
   ```bash
   rm -rf ~/.cache/paru/clone/{libsoup,webkit2gtk,pot-translation-bin}
   ```
2. **优先选替代路线**：
   - 使用自带运行时的 **Flatpak**（如 `flatpak install flathub com.pot_app.pot`）或 **AppImage**，不污染宿主机系统库；
   - 或改用维护活跃/零重型依赖的原生替代方案（如本次改用 `Python + Tesseract + Rofi` 轻量脚本实现划词与截图 OCR 翻译）。

---

## 附：Arch 安装失败高频报错速查表

| 常见报错关键词 | 常见根因 | 推荐排查 / 处理命令 |
| :--- | :--- | :--- |
| `The requested URL returned error: 404` | 本地索引落后于镜像站，或镜像站同步异常 | 先 `sudo pacman -Syu`，再重试安装；必要时换镜像源 |
| 安装小软件却拉出几十上百个编译包 | 某个依赖已从官方库移除、跌落至 AUR 需源码编译 | 用 `pacman -Si <依赖>` 核实是否丢库，查看 `PKGBUILD`，避免硬编 |
| `signature from "..." is unknown trust` / `invalid or corrupted package (PGP signature)` | 本地密钥环过期 | `sudo pacman -Sy archlinux-keyring archlinuxcn-keyring` 后再 `sudo pacman -Syu` |
| `exists in filesystem`（文件冲突） | 手动安装过同名文件或旧包残留 | 先用 `pacman -Qo <文件路径>` 查归属，确认无归属包再清理冲突文件 |
| `could not satisfy dependencies` | 镜像不同步或 AUR 旧包锁死了旧版依赖 | 先确认是否需 `sudo pacman -Syu`，再查 `pacman -Si` 核对依赖版本 |
