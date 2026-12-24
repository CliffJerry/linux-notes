# Navi 命令行中文速查工具配置与使用指南

- **记录日期**：2026-12-24
- **适用环境**：Arch Linux · Kitty · Fish Shell · `navi` + `fzf`
- **速查库路径**：`~/agy-demo/notes/cheats/`（随 `notes/` 仓库统一通过 Git 管理）

---

## 一、Navi 是什么

`navi` 是一款基于 `fzf` 的终端交互式命令行速查表工具。与普通的静态笔记不同，它可以：
1. **中英文实时模糊搜索**：直接搜中文功能（如“解压”“端口”“孤儿包”“转发”）或命令名；
2. **附带中文注释与参数含义**：每条命令都清楚写明常用参数的作用，避免死记硬背；
3. **交互式动态填参**：选中带 `<参数>` 的命令后，`navi` 会自动列出候选值（如当前目录文件、运行中的 systemd 服务、已安装的 pacman 包、Git 分支等）供选择；
4. **无缝回填终端命令行**：与 Fish 集成后，按 `Ctrl + G` 选完直接把拼好的完整命令填入光标处，确认无误再按回车执行。

---

## 二、安装与启用

`navi` 和 `fzf` 均位于 Arch Linux 官方 `extra` 仓库：

```fish
# 1. 安装 navi 与 fzf
sudo pacman -S navi fzf

# 2. 重载 Fish 配置，使 Ctrl + G 快捷键生效
reload
```

验证安装与速查库加载：
```fish
navi --version
navi info cheats-path
```

---

## 三、相关文件与架构总览

| 文件路径 | 作用 |
| :--- | :--- |
| `~/.config/navi/config.yaml` | Navi 主配置文件（配色列宽、`fzf` 外观、速查库路径） |
| `~/agy-demo/notes/cheats/linux-files.cheat` | 文件查找、打包解压、权限、软链、磁盘与文本搜索（14 条） |
| `~/agy-demo/notes/cheats/linux-system.cheat` | 端口监听、进程、内存/CPU、`systemd` 与日志、网络与代理测试（17 条） |
| `~/agy-demo/notes/cheats/arch-pacman.cheat` | Arch Linux `pacman` / `paru` 包管理、孤儿包与缓存清理（11 条） |
| `~/agy-demo/notes/cheats/git-gh.cheat` | Git 日常提交/分支/回滚/储藏与 `gh` 建库指令（13 条） |
| `~/agy-demo/notes/cheats/ssh-desktop.cheat` | SSH 连接/密钥/转发、`rsync` 及 Niri/Waybar/Fcitx5 维护指令（11 条） |
| `~/agy-demo/notes/cheats/translate-ocr.cheat` | 划词翻译、截图 OCR、翻译引擎配置及桌面快捷键速查入口（9 条） |
| `~/.config/fish/config.fish` | 通过 `navi widget fish \| source` 绑定终端 `Ctrl + G` 呼出 |
| `~/agy-demo/notes/常用快捷键速查表.md` | 第一栏已收录 `Ctrl + G` 入口，按 `Super + F2` 也可随时查到 |

---

## 四、核心配置说明

### 1. Navi 主配置（`~/.config/navi/config.yaml`）

```yaml
style:
  tag:
    color: cyan
    width_percentage: 22   # 左侧分类标签列宽占比
    min_width: 16
  comment:
    color: yellow
    width_percentage: 48   # 中间中文说明列宽占比（加大宽度防止中文截断）
    min_width: 30
  snippet:
    color: white           # 右侧实际命令模板颜色

finder:
  command: fzf
  overrides: --height 60% --layout=reverse --border=rounded --prompt=" Linux指令速查 > "

cheats:
  paths:
    - /home/jerry/agy-demo/notes/cheats

shell:
  command: bash
```

### 2. Fish Shell 快捷键集成（`~/.config/fish/config.fish`）

```fish
# 初始化 Navi 交互式指令速查表（在终端按 Ctrl+G 随时用中文搜索 Linux 指令）
if command -v navi >/dev/null
    navi widget fish | source
end
```

---

## 五、日常使用方式

### 1. 终端随时呼出（最常用）
- 在 Fish 终端任意位置按下 **`Ctrl + G`**：
  1. 输入中文关键词（例如 `端口`、`解压`、`日志`、`回滚`、`孤儿`）或命令名过滤；
  2. 上下键选中目标指令，按 **Enter**；
  3. 若指令包含 `<参数>`，按提示选择候选值或直接手动输入；
  4. 最终命令会自动填回 Fish 命令行，检查无误后按 **Enter** 执行。

### 2. 直接命令调用
```fish
# 打开全量速查界面并直接执行选中命令
navi

# 只输出拼好的命令，不立即执行（适合复制或二次编辑）
navi --print

# 带初始关键词直接过滤（例如直接查 systemd 相关）
navi --query "systemd"

# 浏览并按需导入社区维护的开源速查库
navi repo browse
```

---

## 六、如何编写与扩展自己的 `.cheat` 文件

在 `~/agy-demo/notes/cheats/` 目录下，你可以直接编辑现有 `.cheat` 文件，或新建任意 `xxx.cheat` 文件（例如 `docker.cheat`、`python.cheat`），保存后**立即生效，无需重启**。

### `.cheat` 语法速查

| 语法前缀 | 含义 | 示例 |
| :--- | :--- | :--- |
| `% 标签1, 标签2` | 声明该区块的分类标签（可搜索） | `% docker, 容器, 运维` |
| `# 中文说明` | 显示在列表中的中文功能说明与参数注释 | `# 查看运行中容器（-a 包含已停止容器）` |
| 普通命令行 | 实际指令模板，用 `<变量名>` 标出交互参数 | `docker logs -f --tail <行数> <容器名>` |
| `$ 变量名: 命令` | 为 `<变量名>` 动态生成下拉候选列表 | `$ 容器名: docker ps --format '{{.Names}}'` |
| `; 注释` | 元信息注释，不会在 Navi 界面显示 | `; 仅作者阅读的内部备注` |

### 扩展模板示例

```bash
% docker, 容器

# 实时查看指定容器日志（-f 持续跟踪 --tail 仅看最后 N 行）
docker logs -f --tail <行数> <容器名>

# 进入运行中的容器交互终端（-i 交互 -t 伪终端）
docker exec -it <容器名> <Shell>

$ 行数: printf "50\n100\n200\n"
$ 容器名: docker ps --format '{{.Names}}'
$ Shell: printf "bash\nsh\n"
```

---

## 七、同步与迁移提示

- **同步到 GitHub**：所有 `.cheat` 文件都在 `~/agy-demo/notes/cheats/` 中，在 `~/agy-demo/notes` 目录执行 `git add . && git commit -m "docs: update navi cheats" && git push` 即可一起备份。
- **迁移目录路径**：如果以后移动了 `notes/` 目录，只需把 `~/.config/navi/config.yaml` 中 `cheats.paths` 的路径同步改掉即可。
