# 2026-12-18 自动剪辑项目 AutoClip

## 一句话判断

AutoClip 是一个本机优先的 AI 视频剪辑工具，适合把播客、访谈、课程和游戏直播回放等长视频自动整理成适合发布的短视频。

## 原项目

- GitHub：[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)
- 官网：[autoclip.tv](https://autoclip.tv/)
- 收录日期：2026-12-18
- 许可证：MIT
- 当前分类：视频处理

## 能做什么

- 从视频链接、本地视频或直播回放导入素材
- 自动寻找高光片段并生成短视频
- 自动取景和适配竖屏平台
- 生成或烧录字幕
- 生成封面、标题和发布文案
- 面向抖音、小红书、TikTok、YouTube Shorts、Instagram Reels、B 站等平台准备输出
- 提供桌面端、CLI 和 MCP 能力，便于接入 AI Agent 工作流

## 适合什么时候考虑

- 需要把长播客、访谈或课程批量转成短视频
- 需要在本机完成剪辑和渲染，减少原始视频上传
- 想把视频处理接入 Claude Code、Cursor、Codex 等 AI Agent
- 需要同时准备字幕、封面和发布文案

## 使用门槛

- 桌面端支持 macOS 和 Windows，具体要求以原项目文档为准
- CLI 和 MCP 方式需要 Python 3.10 以上以及 FFmpeg
- 云端分析、转录或图片生成可能需要用户自己的 API Key
- 也可以使用 Ollama、LM Studio、Whisper 或 SenseVoice 组合进行更本地化的处理

## 快速入口

```bash
# macOS 桌面端
brew install --cask autoclip

# MCP / CLI
uvx autoclip-mcp

# 从源码运行 Web 版本
git clone https://github.com/zhouxiaoka/autoclip.git
cd autoclip
cp env.example .env
mkdir -p data logs uploads
docker compose up -d --build
```

上面的命令来自原项目公开文档。实际使用前请查看原项目的安装说明、系统要求和版本变化。

## 优点

- 本机优先，适合对原始视频隐私敏感的场景
- 覆盖从素材导入到短视频发布准备的较完整流程
- 同时提供桌面端、命令行和 MCP 接口
- MIT 许可证，便于评估和二次集成

## 注意事项

- 本资料只记录项目能力和收录时的信息，未把原项目宣传内容当作本地验证结果
- 不同模型、视频类型和平台设置可能显著影响输出质量和处理时长
- 云模型、云端语音识别和发布服务可能产生额外费用
- 使用前需要核对原项目当前版本、系统兼容性、许可证和第三方服务条款

## 验证状态

截至 2026-12-18，本资料完成了仓库信息和公开文档整理，尚未在本机完成完整安装与端到端运行验证。验证记录见 [notes.md](notes.md)。
