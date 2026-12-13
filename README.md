# Cambly Study · Mac 英语训练室

[下载最新 Mac 版（Apple 芯片）](https://github.com/gundam/CamblyStudy-Downloads/releases/latest) · [查看历史版本](https://github.com/gundam/CamblyStudy-Downloads/releases)

在最新版本页面的 Assets 中下载 `CamblyStudy-版本号-arm64.zip`，解压后把 **Cambly Study.app** 拖入「应用程序」再打开。后续在首页点「检查更新」，有新版本时点「下载更新」，保存工作后点「重启并安装」。

## 第一次练习

1. 打开「英语训练室」，展开「内置口语练习」，选择一个话题。10 个话题和示范回答可离线浏览，无需 Cambly 账号。
2. 点「自己回答」，输入英文或点「开始说话」。Apple 语音识别可能联网，首次使用需授权。也可以导入带发言人姓名的会议文本，选择自己并核对预览。
3. 在「AI 设置」中选择本机 Ollama 或在线模型。默认本机模型为 `qwen3.5:4b`，需自行安装 Ollama 和模型。在线模式支持 OpenAI、DeepSeek 和兼容 Chat Completions 的 HTTPS 服务。填写自己的模型和 API Key，测试连接并保存。
4. 点「生成反馈和练习」。反馈基于文本，包含改写建议、口语练习及词语填空。

## 数据与权限

- 安装包不含个人课堂记录、会议原文或预置 API Key。最近 10 次训练保存在本机，可在训练室清除。
- 在线模式会将待点评的文字发至所选服务，服务商可能收费。请先确认有权分享相关内容。在线密钥用 macOS 钥匙串支持的本机加密存储。
- 同步个人 Cambly 课程为可选功能，需在本机 Chrome 手动登录，重建课程资料还需要 Python 环境。应用不代填密码。

本仓库仅分发 Mac 应用、版本说明和更新校验文件。项目源码仓库不公开。
