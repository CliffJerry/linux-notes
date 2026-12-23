# Fcitx5 + Rime 切到英文后无法切回中文排查与修复笔记

- **记录日期**：2026-12-24
- **环境信息**：Arch Linux · Niri 26.04 (Wayland) · Fcitx5 · Rime (`luna_pinyin_simp`)
- **备份位置**：`~/.config/fcitx5/.backup/`（保留修改前的 `config` 与 `profile`）

---

## 一、出现了什么问题

### 1. 现象
使用 Fcitx5 + Rime 输入法时，一旦切换到英文模式，反复按 `Shift` 或 `Super + Space` 很难再切回中文，偶尔连续多按几次 `CapsLock` 和 `Shift` 才会恢复中文输入。

### 2. 根本原因（3 个配置冲突叠加）

1. **左 `Shift` 双层切换打架（主因）**
   - **外层（Fcitx5）**：`~/.config/fcitx5/config` 将 `Shift_L` 设为 `AltTriggerKeys`，负责在系统英文键盘（`keyboard-us`）与中文输入法（`rime`）之间切换。
   - **内层（Rime）**：系统默认配置 `/usr/share/rime-data/default.yaml` 同时将 `Shift_L` 设为 `inline_ascii`（切换 Rime 内部 `ascii_mode` 英文态），并将 `Caps_Lock` 设为 `clear`（清除内部英文态）。
   - **死循环机制**：按一次左 `Shift` 时，Rime 内部进入英文态，同时 Fcitx5 切到 `keyboard-us`；再按左 `Shift` 切回 `rime` 时，Rime 内部仍停留在英文态，导致用户以为没切回中文，再次按左 `Shift` 又切回 `keyboard-us`，陷入“两层英文来回切”的死循环。多按 `CapsLock` 恰好触发了 Rime 的 `Caps_Lock: clear`，误打误撞才恢复中文。

```mermaid
flowchart LR
    A["Rime 中文"] -- "按左 Shift" --> B["Rime 内部变英文 + Fcitx5 切到 keyboard-us"]
    B -- "再按左 Shift" --> C["Fcitx5 切回 Rime（但内部仍是英文）"]
    C -- "以为没切回，再按左 Shift" --> B
    C -- "偶发多按 CapsLock (clear)" --> A
```

2. **`Super + Space` 热键撞车**
   - `~/.config/fcitx5/config` 中，`[Hotkey/TriggerKeys]`（切换输入法）与 `[Hotkey/EnumerateGroupForwardKeys]`（切换分组）同时绑定了 `Super+space`。
3. **多余输入法分组**
   - `~/.config/fcitx5/profile` 中存在两个分组：`Default`（包含 `keyboard-us` + `rime`）和多余的 `分组`（仅包含 `rime`）。按下 `Super + Space` 时会在两个分组间串组，进一步扰乱中英文状态。

---

## 二、总共修改了几处

核心思路：**只保留 Fcitx5 一层中英文切换（`keyboard-us` ↔ `rime`），禁用 Rime 内部英文切换，并清理冲突热键与冗余分组。**

本次共修改 / 新增 **3 处配置文件**：

| 序号 | 文件路径 | 操作类型 | 修改目的 |
| :---: | :--- | :---: | :--- |
| 1 | `~/.local/share/fcitx5/rime/default.custom.yaml` | 新增（并编译） | 禁用 Rime 内部 `Shift_L`/`Shift_R`/`Caps_Lock` 切英文（设为 `noop`） |
| 2 | `~/.config/fcitx5/config` | 修改 | 清空与 `Super+space` 冲突的分组切换热键，补充 `Control+space` 触发键 |
| 3 | `~/.config/fcitx5/profile` | 修改 | 删除冗余的 `分组`，仅保留唯一的 `Default` 分组（`keyboard-us` + `rime`） |

---

## 三、修改详情与源代码前后对比

### 修改 1：禁用 Rime 内部中英文切换

- **目标文件**：`~/.local/share/fcitx5/rime/default.custom.yaml`（用于覆盖 `/usr/share/rime-data/default.yaml` 中的默认行为）

#### 原始生效配置（`/usr/share/rime-data/default.yaml` 第 63–71 行）
```yaml
ascii_composer:
  good_old_caps_lock: true
  switch_key:
    Shift_L: inline_ascii
    Shift_R: commit_text
    Control_L: noop
    Control_R: noop
    Caps_Lock: clear
    Eisu_toggle: clear
```

#### 修改后新增配置（`~/.local/share/fcitx5/rime/default.custom.yaml`）
```yaml
# 禁用 Rime 内部 Shift / CapsLock 中英文切换，统一交由 Fcitx5 在 keyboard-us 与 Rime 之间单层切换
# 彻底避免 Fcitx5 与 Rime 两层英文状态打架导致切不回中文
patch:
  ascii_composer/good_old_caps_lock: true
  ascii_composer/switch_key:
    Shift_L: noop
    Shift_R: noop
    Control_L: noop
    Control_R: noop
    Caps_Lock: noop
    Eisu_toggle: noop
```

#### 生效效果对比（编译产物 `build/default.yaml`）
```diff
 ascii_composer:
   good_old_caps_lock: true
   switch_key:
-    Shift_L: inline_ascii
-    Shift_R: commit_text
+    Shift_L: noop
+    Shift_R: noop
     Control_L: noop
     Control_R: noop
-    Caps_Lock: clear
-    Eisu_toggle: clear
+    Caps_Lock: noop
+    Eisu_toggle: noop
```

---

### 修改 2：解除 Fcitx5 `Super + Space` 热键冲突

- **目标文件**：`~/.config/fcitx5/config`（第 12–30 行）

#### 修改前源代码
```ini
[Hotkey/TriggerKeys]
0=Super+space
1=Zenkaku_Hankaku
2=Hangul

[Hotkey/ActivateKeys]
0=Hangul_Hanja

[Hotkey/DeactivateKeys]
0=Hangul_Romaja

[Hotkey/AltTriggerKeys]
0=Shift_L

[Hotkey/EnumerateGroupForwardKeys]
0=Super+space

[Hotkey/EnumerateGroupBackwardKeys]
0=Shift+Super+space
```

#### 修改后源代码
```ini
[Hotkey/TriggerKeys]
0=Super+space
1=Control+space
2=Zenkaku_Hankaku
3=Hangul

[Hotkey/ActivateKeys]
0=Hangul_Hanja

[Hotkey/DeactivateKeys]
0=Hangul_Romaja

[Hotkey/AltTriggerKeys]
0=Shift_L

[Hotkey/EnumerateGroupForwardKeys]

[Hotkey/EnumerateGroupBackwardKeys]
```

#### 逐行 Diff 对比
```diff
 [Hotkey/TriggerKeys]
 0=Super+space
-1=Zenkaku_Hankaku
-2=Hangul
+1=Control+space
+2=Zenkaku_Hankaku
+3=Hangul

 [Hotkey/AltTriggerKeys]
 0=Shift_L

 [Hotkey/EnumerateGroupForwardKeys]
-0=Super+space

 [Hotkey/EnumerateGroupBackwardKeys]
-0=Shift+Super+space
```

---

### 修改 3：清理 Fcitx5 冗余输入法分组

- **目标文件**：`~/.config/fcitx5/profile`

#### 修改前源代码
```ini
[Groups/0]
# Group Name
Name=分组
# Layout
Default Layout=us
# Default Input Method
DefaultIM=rime

[Groups/0/Items/0]
# Name
Name=rime
# Layout
# Layout=

[Groups/1]
# Group Name
Name=Default
# Layout
Default Layout=us
# Default Input Method
DefaultIM=rime

[Groups/1/Items/0]
# Name
Name=keyboard-us
# Layout
# Layout=

[Groups/1/Items/1]
# Name
Name=rime
# Layout
# Layout=

[GroupOrder]
0=Default
1=分组
```

#### 修改后源代码
```ini
[Groups/0]
# Group Name
Name=Default
# Layout
Default Layout=us
# Default Input Method
DefaultIM=rime

[Groups/0/Items/0]
# Name
Name=keyboard-us
# Layout
Layout=

[Groups/0/Items/1]
# Name
Name=rime
# Layout
Layout=

[GroupOrder]
0=Default
```

#### 逐行 Diff 对比
```diff
 [Groups/0]
 # Group Name
-Name=分组
+Name=Default
 # Layout
 Default Layout=us
 # Default Input Method
 DefaultIM=rime

 [Groups/0/Items/0]
 # Name
-Name=rime
-# Layout
-# Layout=
-
-[Groups/1]
-# Group Name
-Name=Default
-# Layout
-Default Layout=us
-# Default Input Method
-DefaultIM=rime
-
-[Groups/1/Items/0]
-# Name
 Name=keyboard-us
 # Layout
-# Layout=
+Layout=

-[Groups/1/Items/1]
+[Groups/0/Items/1]
 # Name
 Name=rime
 # Layout
-# Layout=
+Layout=

 [GroupOrder]
 0=Default
-1=分组
```

---

## 四、部署生效与验证记录

> 注意：修改 `fcitx5` 配置前必须先退出运行中的 `fcitx5`，否则进程退出时会把内存中的旧 `profile` 写回覆盖磁盘。

```bash
# 1. 退出正在运行的 fcitx5
fcitx5-remote -e

# 2. 完成上述 3 处文件修改后，重新编译 Rime 配置
rime_deployer --build ~/.local/share/fcitx5/rime /usr/share/rime-data ~/.local/share/fcitx5/rime/build

# 3. 后台重新启动 fcitx5
nohup fcitx5 -d >/dev/null 2>&1 &

# 4. 验证中英文切换正常
fcitx5-remote -n   # keyboard-us
fcitx5-remote -t
fcitx5-remote -n   # rime
fcitx5-remote -t
fcitx5-remote -n   # keyboard-us
```

### 修复后的最终按键行为
- **中英文切换（单层，无状态冲突）**：轻按左 **`Shift`**、**`Super + Space`** 或 **`Ctrl + Space`**
- **大小写锁定**：**`CapsLock`** 仅做纯大小写切换，不再干扰中英文输入状态
