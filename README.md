# CatNote 桌面版

CatNote 是一个**本地优先的 AI 学习笔记工作台与知识图谱阅读器**。

正式版提供 macOS 和 Windows 桌面安装包。

---

## 快速下载与使用

| 适用电脑 | 下载文件 | 安装与启动 |
| :--- | :--- | :--- |
| **Mac · Apple 芯片（M 系列）** | `CatNote-<版本>-macOS-Apple-Silicon.dmg`（或 `CatNote-<版本>-macOS-Apple-Silicon.app.zip`） | 打开 `.dmg` 将 `CatNote.app` 拖入应用程序目录（或解压 `.app.zip` 后直接打开） |
| **Mac · Intel 芯片** | `CatNote-<版本>-macOS-Intel.dmg`（或 `CatNote-<版本>-macOS-Intel.app.zip`） | 打开 `.dmg` 将 `CatNote.app` 拖入应用程序目录（或解压 `.app.zip` 后直接打开） |
| **Windows 10 / 11 · 64 位** | `CatNote-<版本>-Windows-x64-Setup.exe` | 双击运行安装向导，安装完成后从桌面或开始菜单启动 |

> 桌面客户端启动时检查更新，发现新版本后可下载安装经过签名校验的更新包。

**[下载最新正式版本](https://github.com/HXR-I/catnote-release/releases/latest)**

---

## 首次打开如遇系统安全拦截

首次安装遇到系统拦截时，可按下面的方式打开桌面应用。

- **macOS 提示“无法验证开发者”或“已损坏”**：
  1. 右键点击 `CatNote.app` → 选择 **「打开」** → 点击 **「仍要打开」**；
  2. 或打开 **「系统设置 → 隐私与安全性」**，在页面底部点击 **「仍要打开」**；
  3. 如仍被拦截，可在终端执行 `xattr -cr /Applications/CatNote.app`。
- **Windows 提示“Windows 已保护你的电脑”**：
  - 点击弹框中的 **「更多信息」** → 再点击 **「仍要运行」**。

---

## 2 分钟首次配置

首次启动桌面应用后，按引导完成以下设置。

1. **确认笔记目录**：默认为 `~/CatNote`。
2. **接入 AI 模型**：选择常用服务商（DeepSeek、智谱 GLM、Moonshot Kimi、Google Gemini、OpenAI、OpenRouter、Anthropic 等），贴入 API Key 并点击「测试连接」。
3. **开始使用**：所有笔记均以纯 Markdown 保存在本地文件夹，即使电脑未装 Git，内置的零依赖 Git 引擎也会为每次审核入库自动留存本地版本历史。

---

## 从旧绿色版迁移

旧绿色版仍可下载，原有更新通道停留在 [v1.8.1](https://github.com/HXR-I/catnote-release/releases/tag/v1.8.1)。安装桌面版后，在首次配置中选择原有笔记目录即可继续使用。
