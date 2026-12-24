# Google 日历 MCP 接入 Antigravity (`agy`) 配置指南

- **记录日期**：2026-12-24
- **MCP Server**：`@cocal/google-calendar-mcp`（支持完整读写：查询日程、创建事件、修改/删除日程、查空闲时段）
- **Antigravity 全局 MCP 配置文件**：`~/.gemini/config/mcp_config.json`
- **OAuth 凭证存放路径**：`~/.config/google-calendar-mcp/gcp-oauth.keys.json`

---

## 一、已为你预先配置好的本地文件

### 1. `~/.gemini/config/mcp_config.json`
```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "/usr/bin/node",
      "args": [
        "/home/jerry/.local/share/google-calendar-mcp/node_modules/@cocal/google-calendar-mcp/build/index.js"
      ],
      "env": {
        "GOOGLE_OAUTH_CREDENTIALS": "/home/jerry/.config/google-calendar-mcp/gcp-oauth.keys.json"
      }
    }
  }
}
```
*(已通过国内镜像独立安装至 `~/.local/share/google-calendar-mcp/`，避免每次启动卡 `npx` 缓存)*

### 2. 凭证目录
已提前创建 `~/.config/google-calendar-mcp/`（权限 `700`，仅当前用户可读）。

---

## 二、在 Google Cloud Console 创建 OAuth 桌面凭证（仅需操作一次，免费）

> 个人使用 Google Calendar API 完全免费，不需要绑卡、不需要付费。

1. 打开 **[Google Cloud Console](https://console.cloud.google.com/)** 并用你的 Google 账号登录。
2. 顶部项目栏新建一个项目（例如命名为 `my-calendar-mcp`）并选中它。
3. **启用 Google Calendar API**：
   - 左侧菜单：**API 和服务（APIs & Services）→ 库（Library）**
   - 搜索 **`Google Calendar API`**，点击 **启用（Enable）**。
4. **配置 OAuth 同意屏幕（OAuth consent screen / Google Auth Platform）**：
   - 进入 **API 和服务 → OAuth 同意屏幕**（或左侧 **Google Auth Platform → 品牌 / 目标对象**）：
     - 应用名称随便填（如 `AGY Calendar`），支持邮箱与开发者联系邮箱填你自己的 Gmail。
     - 目标对象（Audience）选择 **外部（External）**。
     - 在 **测试用户（Test users）** 中，**务必添加你自己的 Gmail 邮箱**！
   - *(可选进阶)*：如果保持「测试中（Testing）」状态，OAuth 令牌每 7 天会过期一次需要重新授权；点击 **发布应用（Publish App）** 后令牌可长期有效（个人自用无需提交 Google 审核）。
5. **创建 OAuth 客户端 ID**：
   - 进入 **API 和服务 → 凭据（Credentials）** → 点顶部 **+ 创建凭据 → OAuth 客户端 ID**。
   - **应用类型务必选：`桌面应用（Desktop app）`**（不要选 Web 应用！）。
   - 名称填 `agy-desktop`，点击 **创建**。
6. **下载并放置凭证 JSON**：
   - 在弹窗中点击 **下载 JSON**（文件名类似 `client_secret_xxxx.apps.googleusercontent.com.json`）。
   - 把下载好的文件移动到指定路径并改名：
     ```fish
     mv ~/Downloads/client_secret_*.json ~/.config/google-calendar-mcp/gcp-oauth.keys.json
     chmod 600 ~/.config/google-calendar-mcp/gcp-oauth.keys.json
     ```

---

## 三、首次授权与重启生效

### 1. 在终端完成首次 OAuth 浏览器授权
```fish
set -lx GOOGLE_OAUTH_CREDENTIALS "$HOME/.config/google-calendar-mcp/gcp-oauth.keys.json"
npx -y @cocal/google-calendar-mcp auth
```
- 命令会自动打开浏览器，选择你的 Google 账号；
- 若出现「Google 尚未验证此应用」提示，点击左下角 **高级（Advanced） → 转至 xxx（不安全）**（这是你自己创建的个人 OAuth 应用，安全无风险），勾选允许日历权限；
- 授权成功后，Token 会自动保存到 `~/.config/google-calendar-mcp/tokens.json`。

### 2. 重启 `agy` 生效
退出当前 `agy`（输入 `/exit`）后重新运行 `agy`。重启后直接对我说：
- “读取我本周的 Google 日历日程，帮我安排学习计划”
- “帮我在明天上午 9 点添加一个 2 小时的 Linux 学习日程”

---

## 四、常见问题排查

| 问题 | 解决方法 |
| :--- | :--- |
| 浏览器授权提示 `Access blocked: ... has not completed the Google verification process` | 回到 Google Cloud 的 **OAuth 同意屏幕 → 目标对象 → 测试用户**，确认已把你的 Gmail 加进测试用户列表 |
| 每隔 7 天就需要重新登录 | 在 OAuth 同意屏幕点 **发布应用（Publish App）**，然后重跑一次 `npx -y @cocal/google-calendar-mcp auth` |
| 授权时浏览器跳转 `localhost` 超时 | 确认 Clash Party 规则模式下 `localhost` / `127.0.0.1` 走直连（你当前的 `RULE-SET,private` 已默认直连） |
| 需要手动重新授权或切换账号 | `rm -f ~/.config/google-calendar-mcp/tokens.json` 后重跑第 三.1 步 |
