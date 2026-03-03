# 🚀 WeChat AI Assistant (Mobile Edition) - 微信移动端全自动 AI 助手

[![Python Version](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-Commercial-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android-green.svg)](https://developer.android.com/studio/releases/platform-tools)

**这不仅仅是一个自动化脚本，这是你的 24/7 全能 AI 助教。**

基于深度学习和计算机视觉技术，专为微信移动端设计的全自动 AI 交互系统。它像真人一样“看”屏幕、“听”语音、“写”回复，完美模拟人类操作逻辑，彻底解放你的双手。

---

## 🎬 演示视频

> 点击下方链接或复制到浏览器，观看完整功能演示：

[▶ WeiXinAI Mobile 演示视频](https://dsideal.obs.cn-north-1.myhuaweicloud.com/HuangHai/WeiXin/WeiXinAIMobile.mp4)

---

## 🌟 为什么这个项目值 168 元？

在市面上动辄几千元的微信营销软件中，本项目凭借其**独特的非侵入式架构**和**极致的 AI 体验**脱颖而出。它不仅是一个工具，更是 AI 时代开发者必备的落地实战案例。

> 💡 **姊妹项目推荐**：如果你更倾向于在电脑端进行办公自动化，欢迎关注我们的 [WeChat AI Assistant (PC Edition)](file:///d:/dsWork/AiBase/AiWeiXinPC/README.md) —— 拥有更华丽的 Fluent UI 界面和更强大的 Windows 窗口控制能力！

### 1. 🎓 深度学习价值
通过本项目，你将掌握：
- **Android 自动化精髓**：深入理解 `UIAutomator2` 的底层操作逻辑。
- **计算机视觉实战**：学习如何利用 `OpenCV` 模板匹配与 `EasyOCR` 文字识别解决真实场景下的 UI 自动化难题。
- **多模态 AI 集成**：掌握大模型（LLM）与语音合成（TTS）在移动端闭环运行的全套流程。

### 2. ⚡ 节约大量开发时间
- **现成的框架**：无需从零开始调试 ADB 连接、截图分析、文字提取等琐碎逻辑。
- **直接商用/集成**：核心代码可直接移植到你的客服系统、私域运营工具中，省去数周的研发与踩坑时间。

### 3. 🤖 AI 时代的落地先锋
大模型要想真正为人服务，必须具备“手”和“耳朵”：
- **落地微信客服**：AI 助手是目前最有效的私域转化工具，本项目提供了完整的微信端 AI 客服落地方案。
- **智能交互闭环**：实现了从“感知（看/听）”到“思考（LLM）”再到“行动（自动回复）”的完整链路。

### 4. 🧠 智商在线：深度集成 LLM
不只是简单的关键词匹配。集成最新大模型（如 Qwen），能够理解复杂的上下文语境，识别家长咨询意图，甚至能以“大张老师”的专业教育人设提供情绪价值。

### 2. 👁️ 视力超群：CV + OCR 双重加持
- **不封号**：不修改微信内存，不拦截协议。完全基于 `OpenCV` 图像识别和 `EasyOCR` 文字识别，像真人一样观察屏幕。
- **精准定位**：通过模板匹配算法，自动识别语音图标、未读红点、发送按钮，适配各种屏幕尺寸。

### 3. 🎙️ 声色俱佳：多模态交互
- **语音识别**：自动将收到的语音消息“长按转文字”并读取内容。
- **语音回复**：集成 TTS 引擎，能够模拟真人语速合成语音并自动发送，让沟通更有温度。

### 4. ⚙️ 极简部署：轻量化运行
- **零数据库依赖**：采用纯内存状态管理，即开即用，无需配置复杂的 SQL 环境。
- **自动化导航**：支持自动搜索好友、进入聊天框、监控新消息，全流程自动化。

---

## 🛠️ 技术核心

| 模块 | 技术实现 | 功能描述 |
| :--- | :--- | :--- |
| **视觉引擎** | OpenCV + EasyOCR | 屏幕内容解析、图标定位、文字提取 |
| **自动化驱动** | UIAutomator2 | 模拟点击、滑动、长按、输入 |
| **大脑中枢** | LLM (LlmUtil) | 语义理解、人设模拟、智能回复生成 |
| **音频引擎** | QwenTTS + Audio Tools | 语音合成、语速控制、自动化发送 |
| **状态控制** | Memory-only Logic | 消息去重、元数据校验、防死循环机制 |

---

## 📂 项目结构概览

- [Start.py](file:///d:/dsWork/AiBase/AiWeiXinMobile/Start.py) : **项目启动入口**。启动 GUI 控制台。
- [Config/Config.py](file:///d:/dsWork/AiBase/AiWeiXinMobile/Config/Config.py) : **配置文件**。包含 LLM API Key、Doris 数据库等核心配置。
- [Util/WxUtil.py](file:///d:/dsWork/AiBase/AiWeiXinMobile/Util/WxUtil.py) : **核心工具库**。包含图像识别、OCR 封装、UI 操作等所有底层逻辑。
- [Util/LlmUtil.py](file:///d:/dsWork/AiBase/AiWeiXinMobile/Util/LlmUtil.py) : **大模型工具**。负责与通义千问等 LLM 交互。
- [Util/AlyTtsKit.py](file:///d:/dsWork/AiBase/AiWeiXinMobile/Util/AlyTtsKit.py) : **语音合成工具**。负责文字转语音播报。
- [Test/](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/) : **功能测试目录**。包含所有 T1-T7 诊断脚本及核心监控脚本。
- [Templates/](file:///d:/dsWork/AiBase/AiWeiXinMobile/Templates) : **视觉资产**。存放所有微信 UI 元素的匹配模板。

---

## 🧪 开发者工具箱 (Test Scripts)

为了让开发者能够快速调试和验证各个核心功能模块，我们提供了一系列测试脚本。这些脚本不仅是测试工具，更是理解本项目底层逻辑的最佳教材：

### 1. 基础诊断模块 (T1 - T7)

这些脚本是系统的“基石”，每个脚本专门负责解决一个核心交互或感知难题。

| 脚本 | 称号 | 技术核心 | 详细功能描述 |
| :--- | :--- | :--- | :--- |
| [T1](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T1_OpenChat_ActionTest.py) | **“自动驾驶仪”** | `uiautomator2` + 搜索匹配 | **路径规划**：模拟点击搜索、输入好友名称、进入聊天窗口。验证搜索逻辑是否失效，确保机器人能准确找到目标。 |
| [T2](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T2_Vision_StaticTest.py) | **“火眼金睛”** | `OpenCV` + `Geometric Analysis` | **视觉解析**：识别屏幕上的所有消息气泡、语音图标、未读红点。通过几何分析判定发送者（ME/OTHER/SYS），并生成标注调试图。 |
| [T3](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T3_Voice_ActionTest.py) | **“听力测试员”** | `Async OCR` + 长按交互 | **多模态转换**：执行“长按语音 -> 点击转文字 -> 提取内容”的闭环。支持异步处理多条语音，自动处理“隐藏文字”以恢复界面状态。 |
| [T4](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T4_Text_StaticTest.py) | **“逻辑分析师”** | `EasyOCR` + 坐标邻近算法 | **消息聚合**：专门针对文字消息进行 OCR 识别。解决长文本换行、多条短消息合并的判定痛点，将零碎的 OCR 结果聚合为语义完整的对话。 |
| [T5](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T5_SendText_ActionTest.py) | **“妙笔生花”** | 控件注入 + 焦点控制 | **文本投送**：测试自动切换输入法、填充文字并点击“发送”。通过几何偏移规避键盘遮挡，确保回复内容精准触达。 |
| [T6](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T6_SendAudio_ActionTest.py) | **“声控专家”** | `d.touch.down/up` 物理模拟 | **模式切换压力测试**：模拟频繁切换键盘/语音模式，执行高精度的长按录音。实现毫秒级的交互同步，验证 UI 状态机的鲁棒性。 |
| [T7](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/T7_TTS_VoiceReply.py) | **“AI 播音员”** | `Qwen-TTS` + 多线程同步 | **端到端回复闭环**：集成 TTS 引擎，实现“按住录音 -> 播放 AI 语音 -> 释放发送”。通过 `playback_start_event` 确保录音与播音完美对齐。 |

### 2. 全能监控脚本 (核心业务)

| 脚本 | 称号 | 核心使命 | 详细功能描述 |
| :--- | :--- | :--- | :--- |
| [ReplyTxt](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/ChatMonitorAll_ReplyTxt.py) | **“文字版全能助手”** | 实时监控并智能回复文字。 | 循环监控界面，提取消息后调用 LLM 生成回复并自动发送文字。 |
| [ReplyAudio](file:///d:/dsWork/AiBase/AiWeiXinMobile/Test/ChatMonitorAll_ReplyAudio.py) | **“语音版全能助手”** | 实时监控并智能回复语音。 | 监控界面消息，调用 LLM 后通过 TTS 合成语音并模拟长按发送语音。 |

---

## � 自动化功能验证指南 (Testing Guide)

为了确保程序在您的手机上运行正常，请按照以下指导构造测试场景：

### **1. 基础诊断脚本测试要求**

| 脚本 | 推荐测试场景 (手机端状态) | 验证重点 |
| :--- | :--- | :--- |
| **T1** | 停留在微信**主界面**（看到好友列表）。 | 是否能自动点击搜索、输入名称并进入正确的对话框。 |
| **T2** | 停留在**聊天窗口**，包含：1. 时间戳；2. 对方发的文字；3. 我发的文字。 | 观察日志中的 `sender` 判定是否准确，文字提取是否完整。 |
| **T3** | 停留在**聊天窗口**，且最后一条消息是**语音消息**。 | 是否能成功触发“长按 -> 转文字”并提取到语音内容。 |
| **T4** | 停留在**聊天窗口**，包含多条连续的短消息或长文本。 | 验证程序是否能将同一个人连续发送的消息合并为一段话。 |
| **T5** | 停留在**聊天窗口**，确保输入框未被键盘遮挡。 | 验证是否能自动输入预设文本并成功点击“发送”按钮。 |
| **T6** | 停留在**聊天窗口**。 | 验证程序是否能自动切换到语音模式，并执行长按录音发送。 |
| **T7** | 停留在**聊天窗口**，需提前配置好 TTS API Key。 | 验证从“AI 生成回复 -> 语音合成 -> 自动发送”的完整闭环。 |

### **2. 核心提示**
- **背景主题**：请使用微信官方默认背景，避免复杂的自定义壁纸干扰视觉识别。
- **无障碍/安全设置**：部分机型（如小米、华为）需要在开发者选项中额外开启“USB 调试（安全设置）”，否则无法模拟点击。
- **输入法**：建议切换为微信自带输入法或系统默认输入法，避免第三方输入法弹窗干扰。

---

## �💰 获取方式

**仅需 168 元，即可获得完整源码及技术支持！**

> ⚠️ **温馨提示：拒绝白嫖，从我做起**
> 各位猿友，开发不易，头发难保。这一行行代码都是熬出来的，这一个个 Bug 都是薅头发换来的。大家都是同行，深知码农之苦，还请高抬贵手，**拒绝白嫖**。168 块钱买不了吃亏买不了上当，但能给作者买瓶生发水，支持更多硬核项目开源！

1. **购买价值**：
   - 节省数周的研发时间。
   - 获得成熟的“视觉驱动型”自动化框架。
   - 包含“大张老师”专业教育人设 Prompt。
2. **联系方式**：
   - 👤 联系人：糖豆爸爸
   - 📞 微信：superhuanghai
   - 📧 备注：购买 AiWeiXinMobile 项目
   - 🖼️ **扫码添加微信**：
     <img src="https://video.edusoa.com/HuangHai/superhuanghai.jpg" width="200" />

---

## � 手机连接指南 (ADB)

为了让程序能够控制您的安卓手机，您需要确保手机已正确通过 ADB (Android Debug Bridge) 连接：

### 1. 开启手机开发者模式
- 打开手机 **设置** -> **关于手机**。
- 连续点击 **版本号** (通常是 7 次)，直到提示“您已处于开发者模式”。

### 2. 启用 USB 调试
- 返回 **设置** -> **系统/更多设置** -> **开发者选项**。
- 找到并开启 **USB 调试**。
- (部分机型如小米/华为) 还需开启 **USB 调试(安全设置)** 以允许模拟点击。

### 3. 连接电脑并授权
- 使用原装数据线将手机连接至电脑。
- 手机端会弹出“是否允许 USB 调试”的授权对话框，请勾选 **始终允许** 并点击确定。

### 4. 验证连接状态
- 在电脑端打开命令行 (CMD/PowerShell)，输入：
  ```bash
  adb devices
  ```
- 如果看到类似 `LKN5T19620000818  device` 的输出，说明连接成功！

---

## �🚀 快速开始

1. **环境准备**：
   - 确保 ADB 已安装并配置到系统环境变量（[下载 ADB 官方工具](https://developer.android.com/studio/releases/platform-tools)）。
   - 安装 Python 依赖：
     ```bash
     pip install uiautomator2 opencv-python easyocr numpy qfluentwidgets qasync
     ```
2. **初始化设备 (仅首次运行)**：
   - 运行以下命令确保 `uiautomator2` 服务在手机端安装：
     ```bash
     python -m uiautomator2 init
     ```
3. **启动运行**：
   - 运行 `python Start.py` 启动可视化控制台。
   - 运行 `python ChatMonitorAll_ReplyTxt.py` 开启文字监控。
   - 运行 `python ChatMonitorAll_ReplyAudio.py` 开启全模态助手。

---

## 📜 免责声明
本项目仅供学习和研究使用，请勿用于任何违反微信服务协议或法律法规的用途。因使用本项目导致的任何后果由使用者自行承担。

---

**🔥 立即联系，开启你的 AI 自动化之旅！**
