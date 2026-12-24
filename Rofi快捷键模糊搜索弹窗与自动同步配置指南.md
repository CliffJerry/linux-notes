# 用 Rofi + Markdown 打造全软件快捷键模糊搜索弹窗（Niri / Wayland）

- **记录日期**：2026-12-24
- **环境**：Arch Linux · Niri 26.04 (Wayland) · Rofi · `wl-clipboard`

---

## 一、整体架构与文件说明

这套方案把**快捷键数据**直接存放在 Git 托管的 Markdown 文件里，用一个轻量 Bash 脚本实时解析表格并交给 Rofi 渲染弹窗，实现：
- **随时按 `Super + F2` 呼出**（再按一次或 `Esc` 关闭）
- **中英文实时模糊搜索**（搜“截图”“复制”“Neovim”“工作区”等都能秒出结果）
- **按 `Enter` 自动复制快捷键文本**到系统剪贴板
- **单份数据源**：同一份 `常用快捷键速查表.md` 既可作为 GitHub 上的美观 Markdown 笔记，又直接驱动桌面弹窗，修改后无需重启立即生效

涉及的 7 个文件如下：

| 文件路径 | 作用 |
| :--- | :--- |
| `~/agy-demo/notes/常用快捷键速查表.md` | 快捷键数据源（分“自动同步区”与“手动维护区”，方便 Git 同步） |
| `~/.config/rofi/scripts/sync-cheatsheet.py` | 自动扫描 Niri / Fcitx5 / Kitty / Fish 配置并刷新自动同步区 |
| `~/.config/rofi/scripts/cheatsheet.sh` | 解析 Markdown 表格、弹出前兜底校验更新时间并启动 Rofi |
| `~/.config/rofi/scripts/cheatsheet.rasi` | Rofi 速查表主题样式（与 `Mod+Tab` 启动器配色统一） |
| `~/.config/niri/keybinds.kdl` | 绑定 `Mod+F2` 热键呼出速查表 |
| `~/.config/systemd/user/cheatsheet-sync.path` | Linux 内核 `inotify` 监听 4 个配置文件变动 |
| `~/.config/systemd/user/cheatsheet-sync.service` | 配置文件变动时自动执行 `sync-cheatsheet.py` |

---

## 二、完整配置步骤

### 步骤 1：创建 Markdown 快捷键数据源

文件路径：`~/agy-demo/notes/常用快捷键速查表.md`

按标准 Markdown 三列表格书写（第 1 列：软件分类，第 2 列：快捷键，第 3 列：功能说明）：

```markdown
## Niri 窗口管理与桌面

| 分类 | 快捷键 | 功能说明 |
| :--- | :--- | :--- |
| Niri | `Super + F1` / `Super + ?` | 显示 Niri 内置快捷键提示浮层 |
| Niri | `Super + F2` | 打开本快捷键速查表（支持中英文模糊搜索） |
```

> 只要以 `|` 开头的三列表格行都会被脚本自动抓取，表头（`分类`）和分隔线（`:---`）会被自动跳过。

---

### 步骤 2：编写 Rofi 启动与解析脚本

文件路径：`~/.config/rofi/scripts/cheatsheet.sh`

```bash
#!/usr/bin/env bash
# Rofi 快捷键速查表弹窗（自动解析 ~/agy-demo/notes/常用快捷键速查表.md 中的 Markdown 表格）
# 支持中英文模糊搜索；按 Enter 可将选中条目的快捷键复制到系统剪贴板

CHEATSHEET_FILE="${CHEATSHEET_FILE:-$HOME/agy-demo/notes/常用快捷键速查表.md}"
THEME_FILE="$HOME/.config/rofi/scripts/cheatsheet.rasi"

# 若 Rofi 已打开则直接关闭（实现同一快捷键开关切换）
if pgrep -x rofi >/dev/null; then
    pkill -x rofi
    exit 0
fi

if [[ ! -f "$CHEATSHEET_FILE" ]]; then
    notify-send "快捷键速查表" "未找到文件: $CHEATSHEET_FILE" 2>/dev/null || true
    exit 1
fi

# 解析 Markdown 表格行并输出带 Pango 色彩标记的 Rofi 列表
CHOICE=$(awk -F'|' '
function trim(s) {
    gsub(/^[ \t]+|[ \t]+$/, "", s)
    return s
}
function escape_pango(s) {
    gsub(/&/, "\\&amp;", s)
    gsub(/</, "\\&lt;", s)
    gsub(/>/, "\\&gt;", s)
    return s
}
/^\|/ {
    cat  = trim($2)
    key  = trim($3)
    desc = trim($4)
    if (cat == "" || cat == "分类" || cat ~ /^:?-+:?$/) next
    gsub(/\\`/, "\001", key)
    gsub(/`+/, "", key)
    gsub(/\001/, "`", key)
    key = trim(key)

    printf "<span color=\"#2FC6D8\" weight=\"bold\">[%s]</span>  <span color=\"#F9E2AF\" weight=\"bold\">%s</span>  <span color=\"#6C7086\">—</span>  %s\n", \
        escape_pango(cat), escape_pango(key), escape_pango(desc)
}
' "$CHEATSHEET_FILE" | rofi -dmenu -i -markup-rows \
    -p " 快捷键速查" \
    -mesg "输入中文或按键名实时过滤 · 按 Enter 复制快捷键 · Esc 关闭" \
    -theme "$THEME_FILE")

# 选中条目按 Enter 后，提取中间的快捷键文本写入 Wayland 剪贴板
if [[ -n "$CHOICE" ]] && command -v wl-copy >/dev/null 2>&1; then
    PLAIN=$(printf '%s' "$CHOICE" | sed -E 's/<[^>]+>//g')
    KEY_TEXT=$(printf '%s' "$PLAIN" | sed -E 's/^\[[^]]+\][[:space:]]+//; s/[[:space:]]+—[[:space:]].*$//')
    printf '%s' "$KEY_TEXT" | wl-copy
    notify-send "已复制快捷键" "$KEY_TEXT" 2>/dev/null || true
fi
```

赋予脚本可执行权限：
```bash
chmod +x ~/.config/rofi/scripts/cheatsheet.sh
```

---

### 步骤 3：编写 Rofi 速查表主题样式

文件路径：`~/.config/rofi/scripts/cheatsheet.rasi`

采用与 `Mod + Tab` 启动器（`launchers/type-6/style-8.rasi`）一致的深海蓝 + 紫红高亮配色，窗口宽度 `920px`，显示 `14` 行并带滚动条与隔行斑马纹：
- 字体：`JetBrainsMono Nerd Font, Noto Sans CJK SC 12`
- 主背景：`#030B16` / 交替行背景：`#061326` / 选中高亮：`#CB43A6`
- 分类标签青色 `#2FC6D8`、快捷键暖黄色 `#F9E2AF`、说明文字纯白 `#FFFFFF`

---

### 步骤 4：在 Niri 中绑定快捷键

在 `~/.config/niri/keybinds.kdl` 的 `binds { ... }` 内添加：

```kdl
// Mod+F2 opens the searchable Rofi cheatsheet backed by ~/agy-demo/notes/常用快捷键速查表.md.
// Mod+F2：打开支持中英文模糊搜索的全软件快捷键速查表（Rofi）。
Mod+F2 hotkey-overlay-title="搜索全软件快捷键速查表 (Rofi)" { spawn-sh "/home/jerry/.config/rofi/scripts/cheatsheet.sh"; }
```

校验 Niri 配置无误（Niri 会自动热重载）：
```bash
niri validate -c ~/.config/niri/config.kdl
```

---

### 步骤 5：配置修改后自动触发更新（双保险机制）

为了让每次修改 Niri / Fcitx5 / Kitty / Fish 配置后都能**自动刷新** `常用快捷键速查表.md`，配置了以下两层自动触发机制：

1. **自动同步脚本**（`~/.config/rofi/scripts/sync-cheatsheet.py`）：
   - 自动解析以下 4 个配置文件：
     - `~/.config/niri/keybinds.kdl`（提取所有带 `hotkey-overlay-title="..."` 的快捷键）
     - `~/.config/fcitx5/config`（提取切换与翻页快捷键）
     - `~/.config/kitty/kitty.conf`（提取自定义 `map` 快捷键）
     - `~/.config/fish/config.fish`（提取自定义 `bind` 与所有 `abbr -a` 缩写）
   - 仅更新 `常用快捷键速查表.md` 中 `<!-- AUTO-SYNC:START -->` 到 `<!-- AUTO-SYNC:END -->` 之间的内容，**绝不覆盖下方的手动维护区**。

2. **后台内核实时监听（`systemd --user` `.path` 单元，零常驻 CPU 占用）**：
   - `~/.config/systemd/user/cheatsheet-sync.service`：
     ```ini
     [Unit]
     Description=Sync keyboard shortcuts from Niri/Fcitx5/Kitty/Fish into 常用快捷键速查表.md

     [Service]
     Type=oneshot
     ExecStart=/usr/bin/python3 %h/.config/rofi/scripts/sync-cheatsheet.py
     ```
   - `~/.config/systemd/user/cheatsheet-sync.path`：
     ```ini
     [Unit]
     Description=Watch Niri/Fcitx5/Kitty/Fish configs and auto-update 常用快捷键速查表.md

     [Path]
     PathChanged=%h/.config/niri/keybinds.kdl
     PathChanged=%h/.config/fcitx5/config
     PathChanged=%h/.config/kitty/kitty.conf
     PathChanged=%h/.config/fish/config.fish
     Unit=cheatsheet-sync.service

     [Install]
     WantedBy=default.target
     ```
   - 启用与查看状态命令：
     ```bash
     systemctl --user daemon-reload
     systemctl --user enable --now cheatsheet-sync.path
     systemctl --user status cheatsheet-sync.path cheatsheet-sync.service
     ```

3. **弹出前按需兜底同步**：
   - `cheatsheet.sh` 在呼出 Rofi 前会自动比对 4 个配置文件与 `常用快捷键速查表.md` 的修改时间；如果任一配置文件更新，先毫秒级执行一次 `sync-cheatsheet.py` 再渲染弹窗。

---

## 三、日常使用与维护

1. **呼出速查表**：任意界面按 **`Super + F2`**。
2. **修改系统配置自动同步**：
   - 以后修改 `keybinds.kdl`、`config.fish`、`kitty.conf` 或 `fcitx5/config` 并保存，`systemd --user` 会在几十毫秒内自动更新 `~/agy-demo/notes/常用快捷键速查表.md` 的自动同步区。
   - 如需手动立即触发一次，可直接运行：`python3 ~/.config/rofi/scripts/sync-cheatsheet.py`。
3. **手动新增其他软件快捷键**（如 Neovim、VS Code、浏览器等）：
   - 直接编辑 `~/agy-demo/notes/常用快捷键速查表.md` 底部的 **手动维护区**，按 `| 分类 | 快捷键 | 功能说明 |` 格式添加即可，自动同步不会覆盖该区域。
4. **如果以后移动了 `notes/` 文件夹位置**：
   - 同步修改 `~/.config/rofi/scripts/cheatsheet.sh` 第 5 行的 `CHEATSHEET_FILE` 以及 `~/.config/rofi/scripts/sync-cheatsheet.py` 中的 `CHEATSHEET_PATH`。
5. **同步到 GitHub**：
   - 在 `~/agy-demo/notes` 目录下运行 `git add . && git commit -m "docs: update cheatsheet" && git push` 即可一并备份。
