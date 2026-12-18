# 2026-12-18 交互式架构图与代码理解工具 Archify

## 一句话判断

Archify 是一个面向 AI Agent 的可视化解释 Skill，能把想法、计划、代码库或问题转成可交互的架构图、流程图、一页式解答和可导出的演示材料，适合用于代码理解、系统设计、技术分享和 PR 讲解。

## 原项目

- GitHub：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- 官网：[archify.si](https://archify.si/)
- 收录日期：2026-12-18
- 当前版本：v3.3.5
- 许可证：Apache-2.0
- 当前分类：开发工具

## 能做什么

- 把文字描述、计划、问题或代码仓库转成交互式 HTML 可视化
- 提供 10 类图表，包括架构图、流程图、时序图、数据流图、生命周期图、ERD、类图、树形图、时间线和瀑布图
- 支持生成一页式 Explainer，把结论、步骤、图表、表格、代码和来源放在同一页面
- 提供 Architecture Diagnosis，分析依赖环、耦合热点、复杂度热点和分层规则问题
- 支持 Story 讲解和 1080p 视频导出
- 支持 PR/MR walkthrough，用图讲解代码变更
- 支持在图中聚焦节点、追踪上下游、查看路径、比较角色和切换主题
- 通过 Agent Skill 集成到 Claude Code、Codex CLI、Cursor、OpenCode 等工具

## 适合什么时候考虑

- 想把复杂代码库或系统设计画成容易理解的交互式图
- 需要让 AI 阅读仓库后输出有源码依据的架构说明
- 需要为技术分享、方案评审或 PR 编写可视化讲解
- 想把一段复杂问题整理成可分享的一页式说明
- 希望在 Claude Code、Codex 或其他 Agent 中复用绘图和代码分析能力

## 使用门槛

- 主要通过 Agent Skill 使用，需要先安装到对应 Agent
- 使用 Agent 安装时需要 Node.js 18+ 的本地工具环境
- 可生成独立 HTML 文件，但图表生成质量和准确性仍取决于 Agent 读取的代码、输入描述和后续校验
- 自动 Mermaid 解析、托管分享和所见即所得编辑不在当前项目范围内
- 第三方在线服务和付费计划由各自服务商提供，需单独核对服务条款和费用

## 快速入口

```bash
# 让 Agent 安装 Archify
# 把下面这句话发给 Claude Code、Codex CLI 或 Cursor：
# Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt

# 以 Codex 为例的安装命令
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent codex --global --copy --yes
```

安装后可以直接向 Agent 发出请求：

```text
Use Archify to diagram a web request: Browser calls the API,
the API checks Redis, and a cache miss queries PostgreSQL and fills the cache.
```

也可以让它分析仓库：

```text
Analyze this repository, then use archify to create a high-level runtime architecture diagram.
```

## 优点

- 输入范围广，既支持从描述生成，也支持基于仓库和 PR 生成
- 输出是可交互的 HTML，不只是静态图片
- 提供架构诊断、源码关联、校验和可重复生成的流程
- 支持多种图表和导出形式，适合技术沟通和分享
- 支持多个主流 AI Agent，不只绑定一个工具
- Apache-2.0 许可证，便于评估、使用和二次开发

## 注意事项

- 图表是对代码或描述的抽象，生成结果仍需要人工核对
- 诊断结果和源码关联需要结合具体仓库、版本和提交检查
- 安装方式、Agent 兼容性和导出能力可能随版本变化
- 本资料完成了公开文档整理，尚未在本机完成安装和实际图表生成验证

## 验证状态

截至 2026-12-18，已检查原项目仓库、README、中文 README、版本和目录信息，尚未在本机完成安装、仓库分析和导出验证。验证记录见 [notes.md](notes.md)。
