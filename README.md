# CatNote 桌面版 & 单文件绿色发行版

CatNote 是一个**本地优先的 AI 学习笔记工作台与知识图谱阅读器**。

本仓库在 `vX.Y.Z` 正式版本中同时提供 **桌面客户端** 与 **单文件绿色版** 各平台安装包。

---

## 快速下载与使用

### 1. 桌面客户端（推荐，独立窗口 + 自动检查更新）

| 适用电脑 | 下载文件 | 安装与启动 |
| :--- | :--- | :--- |
| **Mac (Apple Silicon M1/M2/M3/M4)** | `CatNote_<版本>_aarch64.dmg`（或 `CatNote-aarch64-apple-darwin.app.zip`） | 打开 `.dmg` 将 `CatNote.app` 拖入应用程序目录（或解压 `.app.zip` 后直接打开） |
| **Mac (Intel 芯片)** | `CatNote_<版本>_x64.dmg`（或 `CatNote-x86_64-apple-darwin.app.zip`） | 打开 `.dmg` 将 `CatNote.app` 拖入应用程序目录（或解压 `.app.zip` 后直接打开） |
| **Windows 10 / 11 (64 位)** | `CatNote_<版本>_x64-setup.exe` | 双击运行安装向导，安装完成后从桌面或开始菜单启动 |

> 桌面客户端启动时会自动检查最新版本，当有大版本发布时会弹窗提示一键下载安装更新（基于签名校验）。

### 2. 单文件绿色版（零环境依赖，解压即用）

无需安装 Node、Bun、Git 或 Python，下载解压即可运行：

| 适用电脑 | 下载文件 | 启动方式 |
| :--- | :--- | :--- |
| **Mac (Apple Silicon M1/M2/M3/M4)** | `CatNote-macOS-AppleSilicon.zip` | 解压后双击 `启动 CatNote.command` |
| **Mac (Intel 芯片)** | `CatNote-macOS-Intel.zip` | 解压后双击 `启动 CatNote.command` |
| **Windows 10 / 11 (64 位)** | `CatNote-Windows-x64.zip` | 解压后直接双击 `catnote.exe`（后台静默运行，在设置页可关闭服务） |

**[下载最新正式版本](https://github.com/HXR-I/catnote-release/releases/latest)**

---

## 首次打开如遇系统安全拦截

由于当前单文件尚未购买商业签名证书，首次双击时系统可能弹出拦截提示，放行一次即可正常使用：

- **macOS 提示“无法验证开发者”或“已损坏”**：
  1. 右键点击 `CatNote.app` 或 `启动 CatNote.command` → 选择 **「打开」** → 点击 **「仍要打开」**；
  2. 或打开 **「系统设置 → 隐私与安全性」**，在页面底部点击 **「仍要打开」**；
  3. 如仍被拦截，可在终端执行 `xattr -cr /Applications/CatNote.app`（桌面版）或对解压目录执行 `xattr -cr`。
- **Windows 提示“Windows 已保护你的电脑”**：
  - 点击弹框中的 **「更多信息」** → 再点击 **「仍要运行」**。

---

## 2 分钟首次配置

启动后会自动拉起默认浏览器并弹出 **3 步引导向导**：

1. **确认笔记目录**：默认为 `~/CatNote`（也可在程序同级新建名为 `vault` 的文件夹，自动启用便携 U 盘模式）。
2. **接入 AI 模型**：选择常用服务商（DeepSeek、智谱 GLM、Moonshot Kimi、Google Gemini、OpenAI、OpenRouter、Anthropic 等），贴入 API Key 并点击「测试连接」。
3. **开始使用**：所有笔记均以纯 Markdown 保存在本地文件夹，即使电脑未装 Git，内置的零依赖 Git 引擎也会为每次审核入库自动留存本地版本历史。

---

## 一键热更（在线自动升级）

- 每次启动 CatNote 时，应用会在后台读取 [`updates` 热更新通道](https://github.com/HXR-I/catnote-release/releases/tag/updates) 的 `manifest.json`。此预发布通道仅供应用内更新使用。
- 发现新版本后，界面顶部会自动弹出更新提示条：
  1. 点击 **「一键热更」**，程序会自动流式下载对应平台的最新可执行文件；
  2. 强制进行 **SHA-256 完整性校验** 后原子替换并自动重启刷新页面（全部过程约数秒，你的本地笔记与配置完全不受影响）；
  3. 若直连 GitHub 较慢，可点开更新条上的 **「镜像设置」** 填入加速前缀（如 `https://ghfast.top/`）。

---

## 高级启动参数（可选）

如果需要同时管理多个笔记库或自定义端口，可在终端传入参数：

```bash
# 指定笔记目录
./catnote --vault /你的/笔记目录

# 指定端口（默认 25173）
./catnote --port 5180

# 启动服务但不自动打开浏览器
./catnote --no-open
```
