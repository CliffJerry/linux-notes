# AGY 命令行使用速查

> Antigravity CLI（`agy`）常用操作：切换模型 / 推理深度 / 执行模式、查看历史会话、新建会话。
> 底部状态栏示例：`auto · Gemini Neon · high` → 依次为 **执行模式 · 模型 · 推理深度**。

---

## 一、切换模型

| 场景 | 操作 |
| --- | --- |
| 对话内切换 | 输入 `/model`，方向键选择后回车 |
| 查看可用模型 | 终端运行 `agy models` |
| 启动时指定 | `agy --model <模型名>` |

---

## 二、切换推理深度（effort）

| 场景 | 操作 |
| --- | --- |
| 打开选择面板 | `/effort` |
| 直接切换 | `/effort low`、`/effort medium`、`/effort high`、`/effort xhigh` |
| 启动时指定 | `agy --effort medium` |

可选值：`none | low | medium | high | xhigh | max`（具体以模型支持为准）。

> 💡 日常问答、改配置用 `low` / `medium` 响应更快；复杂排错再切 `high`。

---

## 三、切换执行模式（mode）

**快捷键：`Shift + Tab` 循环切换**

| 模式 | 行为 |
| --- | --- |
| `default` | 改文件、执行命令前都先询问 |
| `accept-edits` | 工作区内改文件自动通过，执行命令前询问 |
| `auto` | 自动放行安全编辑和沙箱内命令 |
| `plan` | 先调研、出方案，不直接改文件（也可直接发 `/plan`） |

启动时指定：`agy --mode <accept-edits|auto|plan>`

---

## 四、查看 / 恢复历史会话

### 对话内

| 命令 | 作用 |
| --- | --- |
| `/resume` | 弹出历史会话列表，可搜索并切换（别名 `/switch`、`/conversation`） |
| `/resume <会话ID前缀>` | 直接跳转到指定会话 |

### 终端里

| 命令 | 作用 |
| --- | --- |
| `agy conversations list` | 列出所有历史会话及占用空间 |
| `agy conversations clean` | 清理旧会话 |
| `agy conversations compact` | 压缩空闲会话（保留原始备份） |
| `agy -c` / `agy --continue` | 续接最近一次对话 |
| `agy -r <会话ID>` / `agy --resume <会话ID>` | 恢复指定对话 |
| `agy agentview` | 打开所有会话的全局总览 |

---

## 五、新建会话

### 在当前界面内

| 命令 | 作用 |
| --- | --- |
| `/new` | 开启新会话（与 `/clear` 等价） |
| `/clear` | 清空当前上下文，从零开始 |
| `/resume` | 新会话里回到之前的会话 |

> 旧会话不会删除，随时可以用 `/resume` 切回。

### 在终端里（另开窗口）

| 命令 | 作用 |
| --- | --- |
| `agy` | 启动全新会话 |
| `agy -i "问题"` | 带首个问题启动，之后继续交互 |
| `agy -p "问题"` | 单次问答，输出结果后退出 |

> ⚠️ 新会话**不继承**旧会话的上下文。需要引用之前内容时，要么在原会话里完成，要么在提示里写清楚背景（或用 `@文件` 引用笔记）。

> 💡 会话太长会变慢：换新话题时直接 `/new`，需要时再 `/resume` 回来；也可用 `/compact` 压缩当前会话。

---

## 六、其他常用

| 操作 | 说明 |
| --- | --- |
| `?`（输入框为空时） | 查看当前界面全部快捷键 |
| `/` 或 `/help` | 查看全部斜杠命令 |
| `/config`（`/settings`） | 打开设置（`~/.gemini/antigravity-cli/settings.json`） |
| `/usage` | 查看配额用量 |
| `/compact` | 压缩当前会话上下文 |
| `!命令` | 直接执行 shell 命令 |
| `@路径` | 引用文件 |
| `Ctrl + G` | 用外部编辑器编辑当前输入 |
| `Ctrl + V` | 粘贴图片/视频 |
| `Ctrl + O` | 展开/折叠执行步骤 |
| `Esc` | 中断当前回合 / 关闭面板；空输入时按两次打开回退选择 |
| `Ctrl + D` 两次 / `/exit` | 退出 |
