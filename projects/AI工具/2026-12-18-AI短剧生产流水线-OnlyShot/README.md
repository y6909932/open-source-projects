# 2026-12-18 AI 短剧生产流水线 OnlyShot

## 一句话判断

OnlyShot 是一个面向 Claude Code 的 AI 短剧生产 Skill，把一句话题材想法串成市场情报、剧本、分镜、分镜图、视频片段和自动初剪，适合需要批量探索竖屏 AI 短剧生产流程的团队或个人。

## 原项目

- GitHub：[A-cat-with-carrots/OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot)
- 收录日期：2026-12-18
- 当前版本：v0.7.0
- 许可证：MIT
- 当前分类：AI 工具

## 能做什么

- 从一句话题材开始，生成市场情报、IP 简报、故事架构、节奏地图、角色和场景设定
- 生成逐集剧本、分镜表和可用于图像/视频模型的 prompt
- 通过即梦 Dreamina CLI 生成角色参考图、分镜图和视频片段
- 先用分镜图确认构图，再进入视频生成，降低修改成本
- 将视频片段自动拼接成初剪，加入对白字幕和 AI 标识
- 提供上线前合规检查清单
- 沉淀了 17 种即梦使用失败模式及对应处理方法

## 适合什么时候考虑

- 想研究或试跑 AI 微短剧的完整生产流程
- 需要从剧本到分镜图、视频片段再到初剪的统一工作流
- 希望把短剧创作拆成可检查、可迭代的多个文件阶段
- 想在 Claude Code 中通过 Skill 复用一套结构化创作流程
- 暂时没有即梦 CLI 时，也可以只使用市场情报、剧本、分镜和 prompt 生成部分

## 使用门槛

- 需要 Claude Code
- Python 3.10+，用于脚本执行、出图和初剪
- 完整出片需要安装并登录即梦 Dreamina CLI
- 自动初剪需要带 libass 的 FFmpeg
- 即梦生成会消耗积分，项目 README 给出了按积分估算的成本示例
- 上线前需要核对平台、版权、AI 标识和相关法规要求

## 快速入口

```bash
# 安装到 Claude Code 全局 skills
git clone https://github.com/A-cat-with-carrots/OnlyShot ~/.claude/skills/ai-short-drama

# 重启 Claude Code 后，在 Claude Code 中描述一个短剧想法
```

即梦 CLI 安装和登录：

```bash
curl -fsSL https://jimeng.jianying.com/cli | bash
dreamina login
dreamina user_credit
```

不使用即梦 CLI 时，可以按项目 README 的“轻量模式”先生成剧本、分镜和 prompt，再手工放到其他图像/视频工具中生成。

## 优点

- 流程覆盖从创意到初剪的多个关键阶段
- 每个阶段落成独立文件，方便人工检查、修改和回溯
- 先做分镜图再生成视频，有利于控制构图和减少高成本重试
- 支持没有即梦 CLI 的轻量模式
- 已有失败模式、合规清单和版本更新记录

## 注意事项

- 主要面向 Claude Code Skill，不是独立桌面软件
- 视频生成依赖即梦及其他外部模型服务，成本和可用性会变化
- 市场热点、积分价格、平台规则和合规要求具有时效性
- 项目宣传的“可发布”不等于已经通过具体平台审核，实际发布前仍需人工检查和测试
- 本资料完成了公开文档整理，尚未在本机完成全流程验证

## 验证状态

截至 2026-12-18，已检查原项目仓库、README、CHANGELOG 和目录信息，尚未在本机完成安装、即梦登录和端到端出片验证。验证记录见 [notes.md](notes.md)。
