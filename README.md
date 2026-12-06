# CatNote 单文件绿色发行版

CatNote 是一个**本地优先的 AI 学习笔记工作台与知识图谱阅读器**。

本仓库用于托管 CatNote 的全平台单文件绿色安装包与在线热更清单（每次源码更新会自动构建发布到 [Latest Release](https://github.com/HXR-I/catnote-release/releases/tag/latest)）。

---

## 快速下载与使用（零环境依赖）

无需安装 Node、Bun、Git 或 Python，下载解压即可运行：

| 适用电脑 | 下载文件 | 启动方式 |
| :--- | :--- | :--- |
| **Mac (Apple Silicon M1/M2/M3/M4)** | `CatNote-macOS-AppleSilicon.zip` | 解压后双击 `启动 CatNote.command` |
| **Mac (Intel 芯片)** | `CatNote-macOS-Intel.zip` | 解压后双击 `启动 CatNote.command` |
| **Windows 10 / 11 (64 位)** | `CatNote-Windows-x64.zip` | 解压后直接双击 `catnote.exe`（后台静默运行，在设置页可关闭服务） |

👉 前往下载最新压缩包：**[GitHub Releases (latest)](https://github.com/HXR-I/catnote-release/releases/tag/latest)**

---

## 首次打开如遇系统安全拦截

由于当前单文件尚未购买商业签名证书，首次双击时系统可能弹出拦截提示，放行一次即可正常使用：

- **macOS 提示“无法验证开发者”**：
  1. 右键点击 `启动 CatNote.command` → 选择 **「打开」** → 点击 **「仍要打开」**；
  2. 或打开 **「系统设置 → 隐私与安全性」**，在页面底部点击 **「仍要打开」**。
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

- 每次启动 CatNote 时，应用会在后台检查 [Latest Release](https://github.com/HXR-I/catnote-release/releases/tag/latest) 的 `manifest.json`。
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

# 指定端口（默认 5173）
./catnote --port 5180

# 启动服务但不自动打开浏览器
./catnote --no-open
```
