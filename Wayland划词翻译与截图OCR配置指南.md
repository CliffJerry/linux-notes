# Wayland 划词翻译与截图 OCR 配置指南（Niri + Rofi + Tesseract）

- **记录日期**：2026-12-24
- **环境**：Arch Linux · Niri 26.04 (Wayland) · Rofi · `grim` + `slurp` + `tesseract` · Python 3 标准库
- **特点**：零额外第三方依赖、零后台常驻内存、支持中英自动互译与多引擎切换（含免 API Key 方案）

---

## 一、快捷键一览

| 快捷键 | 功能 | 对应命令 |
| :--- | :--- | :--- |
| **`Super + Alt + T`** | 划词 / 剪贴板翻译（优先读鼠标划选，空则读剪贴板，弹窗按 Enter 复制译文） | `~/.config/rofi/scripts/translate.py selection` |
| **`Super + Alt + C`** | 框选截图翻译（`slurp` + `grim` 截图 → `tesseract` 中英文识字 → 自动翻译） | `~/.config/rofi/scripts/translate.py ocr-translate` |
| **`Super + Alt + O`** | 框选截图纯 OCR 识字（识别结果自动写入 Wayland 剪贴板） | `~/.config/rofi/scripts/translate.py ocr` |
| **`Super + Alt + I`** | 弹出输入框手动输入文本翻译 | `~/.config/rofi/scripts/translate.py input` |

---

## 二、相关文件总览

| 文件路径 | 作用 |
| :--- | :--- |
| `~/.config/rofi/scripts/translate.py` | 翻译与 OCR 核心脚本（纯 Python 标准库） |
| `~/.config/rofi/translate.json` | 翻译引擎与 API 配置文件 |
| `~/.config/rofi/scripts/translate.rasi` | Rofi 翻译结果弹窗主题（支持长段落自动换行） |
| `~/.config/niri/keybinds.kdl` | Niri 快捷键绑定（修改后自动同步至 `常用快捷键速查表.md`） |
| `~/agy-demo/notes/cheats/translate-ocr.cheat` | Navi 命令行速查条目（终端按 `Ctrl + G` 搜“翻译”或“OCR”） |

---

## 三、翻译引擎切换说明（`~/.config/rofi/translate.json`）

打开配置文件：
```fish
nvim ~/.config/rofi/translate.json
```

修改 `"provider"` 字段即可立即切换，无需重启任何服务：

| `"provider"` 值 | 说明 | 是否需要 API Key |
| :--- | :--- | :---: |
| **`mymemory_free`**（默认） | 免费翻译接口，不易限流，开箱即用 | 否 |
| **`edge_free`** | Microsoft Edge 免费翻译接口 | 否 |
| **`google_free`** | Google Translate 免费接口（共享节点可能触发 429） | 否 |
| **`gemini_cli`** | 调用本机 `@google/gemini-cli`（个人 Google 账号 OAuth 登录） | **否** |
| **`openai`** | 任意 OpenAI 兼容 API（OpenAI / DeepSeek / 智谱 / 硅基流动 / Ollama） | 是 |
| **`gemini_api`** | Google Gemini API（截图翻译会自动启用多模态直接识图翻译） | 是 |
| **`deepl`** | DeepL Free / Pro API | 是 |

> 当 `"fallback_to_free": true` 开启时，主引擎临时超时或报错会自动按 `edge_free` → `google_free` → `mymemory_free` 顺序回退，避免白屏。

### 启用个人账号免 Key 的 `gemini_cli` 模式
1. 在终端运行一次 `gemini`，按提示通过浏览器用个人 Google 账号完成 OAuth 授权登录。
2. 将 `~/.config/rofi/translate.json` 中的 `"provider"` 改为 `"gemini_cli"` 即可。

---

## 四、终端快速测试命令

```fish
# 英译中测试
~/.config/rofi/scripts/translate.py --test "Scrollable-tiling Wayland compositor for Linux"

# 中译英测试
~/.config/rofi/scripts/translate.py --test "在终端按快捷键直接弹出划词翻译窗口"
```
