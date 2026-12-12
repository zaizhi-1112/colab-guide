# 用 Google Colab 借一张云端显卡

**闯子勇闯AGI** 的六节中文互动教程。从第一次选择 GPU，到用 Blender 渲染第一帧。

**[下载完整教程 ZIP](https://github.com/zaizhi-1112/colab-guide/archive/refs/heads/main.zip)** · [查看 HTML 文件](./index.html)

解压后用浏览器打开 `index.html`。教程和练习本都在这一个文件里。转发时，单独发这个 HTML 就行。

## 可以跟着做什么？

1. 在中文界面模拟新建笔记本、选择硬件和保存配置。
2. 对照 Google AI 各档会员，了解每月的 Colab 计算单元。
3. 按用途比较 CPU、GPU 和 TPU。
4. 连接后核对显卡型号和显存，用完释放运行时。
5. 从第五课下载 Blender 练习本，先渲染一个立方体。
6. 输入实际帧耗时，估算总时长与用量，模拟中断后从哪一帧继续。

本地阅读和模拟无需登录，不消耗 Colab 额度。在 Google Colab 中连接机器、运行练习本会使用云端资源。会员价格和权益以所在地区及账号显示为准。

## 让 Agent 帮你搭个渲染台

在本机选 Blender 工程、看进度，让 Colab 的显卡渲染。比如，用 GPT 构思镜头或生成脚本，再交给电脑上的 Codex、使用 Gemini 的 Google Antigravity（反重力）、Claude Code 等 Agent。完成授权后，可通过 [Colab CLI](https://developers.googleblog.com/introducing-the-google-colab-cli/) 或在兼容的客户端使用 [Colab MCP](https://developers.googleblog.com/announcing-the-colab-mcp-server-connect-any-ai-agent-to-google-colab/) 连接云端。

![闯子勇闯AGI 的 Colab 渲染控制台，显示显卡选择、运行时和最近任务](render-console.png)

图里的 G4 是偏好，成功完成空场景测试的那次用的是 L4。具体分配看当时的供应。本仓库提供教程和示例图，控制台需另行搭建。请自己完成登录，别把密码或令牌贴给 Agent。

### 可直接复制的提示词

> 帮我在这台电脑上搭一个仅本机可访问的 Blender 渲染控制台。让 GPT 或其他 Agent 生成的脚本和工程能从指定文件夹导入，通过 Google 官方 Colab CLI 或 MCP 连接云端。先检查环境和权限，列出需要安装的软件、要上传的文件和预计会消耗的资源，等我确认后再操作。
> 
> 控制台要显示本机剩余空间、实际分到的 GPU、任务进度和失败原因。优先申请 G4，拿不到时问我是否改用 L4。先试一帧，确认画面和耗时后再分段渲染。每段下载并校验，断线后从上次保存的位置继续。完成后只释放本次任务创建的运行时，保留本地工程和成片。

## 署名与致谢

教程制作与自媒体署名 **闯子勇闯AGI**。转发时请保留作者名和[教程仓库链接](https://github.com/zaizhi-1112/colab-guide)。

这页的 UI 借鉴了之前一位大佬分享的 **Plus Guide**。原页面提到了 Evan26Ma/chatgpt-plus-guide，本来想给 UI 原作者署个名，可惜一直没找到本人，呜呜呜。如果你知道是谁，欢迎[来告诉我](https://github.com/zaizhi-1112/colab-guide/issues)，我好补上署名。
