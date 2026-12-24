# 在 VS Code 中打开笔记文件夹并使用 `gh` + `git` 上传到 GitHub 指南

- **适用目录**：`/home/jerry/agy-demo/notes`
- **前置工具**（当前系统均已安装）：VS Code (`code`)、Git (`git`)、GitHub CLI (`gh`)

---

## 一、在 VS Code 中打开 `notes` 文件夹

任选下面一种方式：

### 方式 1：终端命令行直接打开（最快捷）
```bash
code ~/agy-demo/notes
```

### 方式 2：在 VS Code 界面打开
1. 按 `Mod + C`（或从应用启动器）打开 VS Code。
2. 按快捷键 **`Ctrl + K` 再按 `Ctrl + O`**（菜单栏 `File -> Open Folder...`）。
3. 选择 `/home/jerry/agy-demo/notes`，点击 **OK**。

### 打开 VS Code 内置终端
在 VS Code 窗口内按 **``Ctrl + ` ``**（键盘左上角波浪号键），下方会弹出集成终端，且当前工作目录默认就在 `~/agy-demo/notes`。后续所有命令都在这里执行。

---

## 二、检查 Git 与 GitHub CLI (`gh`) 登录状态

### 1. 检查 Git 用户名和邮箱
```bash
git config --global user.name
git config --global user.email
```
如果输出为空，先配置一次（替换为你自己的名字和 GitHub 邮箱）：
```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

### 2. 检查 `gh` 登录状态
```bash
gh auth status
```
如果尚未登录，执行下面命令按提示完成浏览器授权登录：
```bash
gh auth login
```
交互选项推荐：
- Where do you use GitHub? → **GitHub.com**
- Preferred protocol for Git operations? → **HTTPS**（或已配好密钥则选 **SSH**）
- Authenticate Git with your GitHub credentials? → **Yes**
- How would you like to authenticate GitHub CLI? → **Login with a web browser**（复制终端里的一次性验证码，在浏览器粘贴确认即可）

---

## 三、初始化本地 Git 仓库并提交笔记

在 VS Code 终端中确认当前位于 `notes` 目录：
```bash
pwd
# 应输出 /home/jerry/agy-demo/notes
```

执行初始化与首次提交：
```bash
# 1. 初始化本地 Git 仓库，并将默认分支命名为 main
git init -b main

# 2. 查看当前待提交文件
git status

# 3. 将当前目录所有笔记加入暂存区
git add .

# 4. 创建首次提交
git commit -m "docs: init notes repository"
```

---

## 四、使用 `gh` 指令创建 GitHub 仓库并推送

将下面的 `<仓库名>` 替换为你想要的仓库名称（例如 `linux-notes` 或 `my-notes`）。

### 方式 A：一条 `gh` 命令直接创建并推送（推荐）
```bash
# 创建【私有】仓库并绑定 origin 且推送 main 分支
gh repo create my-notes --private --source=. --remote=origin --push

# 如果希望创建【公开】仓库，把 --private 换成 --public：
# gh repo create my-notes --public --source=. --remote=origin --push
```

参数说明：
- `my-notes`：指定要创建的 GitHub 仓库名（也可写 `用户名/仓库名`）
- `--private` / `--public`：设为私有仓库或公开仓库
- `--source=.`：将当前本地目录作为源码仓库
- `--remote=origin`：自动添加名为 `origin` 的远程仓库地址
- `--push`：创建完成后自动把本地 `main` 分支推送到 GitHub

### 方式 B：分步创建仓库再手动推送（更直观理解 Git 流程）
```bash
# 1. 在 GitHub 上创建空仓库（不自动 push）
gh repo create my-notes --private --description "Linux 与开发环境排障笔记"

# 2. 关联远程仓库地址（替换 <你的GitHub用户名>）
git remote add origin https://github.com/<你的GitHub用户名>/my-notes.git

# 3. 推送本地 main 分支并建立追踪关系
git push -u origin main
```

### 验证是否上传成功
```bash
# 查看远程仓库地址
git remote -v

# 用浏览器直接打开刚创建的 GitHub 仓库页面
gh repo view --web
```

---

## 五、后续新增或修改笔记后的日常上传流程

以后每次在 `notes/` 里写完或改完 Markdown 文档，只需 3 条命令即可同步到 GitHub：

```bash
# 1. 查看变动
git status

# 2. 暂存所有改动
git add .

# 3. 提交并写明修改说明
git commit -m "docs: add new note"

# 4. 推送到 GitHub
git push
```

也可以直接在 VS Code 左侧的 **源代码管理（Source Control，`Ctrl + Shift + G`）** 面板里点 `+` 暂存、输入提交信息后点 **Commit & Sync** 完成推送。

---

## 六、常见问题速查

| 现象 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| `gh repo create` 提示未认证 | 尚未登录 `gh` | 执行 `gh auth login` 完成授权 |
| `git commit` 提示 `Author identity unknown` | 未设置 Git 用户名/邮箱 | 执行 `git config --global user.name` 与 `user.email` |
| `git push` 连接超时 | 终端未走代理或网络波动 | 确认 Clash Party 的 TUN 模式已开启，或临时设置 `set -gx https_proxy http://127.0.0.1:7890` |
| 提示仓库名已存在 | GitHub 账号下已有同名仓库 | 换一个新仓库名，或直接用 `git remote add origin <已有仓库URL>` 关联 |
| `git push origin` 报错找不到远程仓库 | 建库时 `--remote=` 拼写错误（如误写成 `orgin`） | 先用 `git remote -v` 检查名称，再用 `git remote rename <误拼名> origin` 修正 |
