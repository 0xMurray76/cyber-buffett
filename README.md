# Cyber-Buffett

一个基于 [奥马哈来信](https://omaha-letters-buffett.vercel.app/) 的开源 Agent Skill。用它查投资术语、核对巴菲特原话、跨年读信，或者用股东信里的方法分析一家企业。支持中文与英文提问。

An open-source Agent Skill for looking up investing terms, finding Buffett's words in context, tracing changes in his thinking, and analyzing a business with the framework documented in his letters.

## 安装 · Install

### ChatGPT

从 [GitHub Releases](https://github.com/Alexlee9898/buffett-letters/releases/latest) 下载 **cyber-buffett.zip**。在支持 Skills 上传的 ChatGPT 工作区打开 **Plugins → Skills → Add → Upload from your computer**，选择技能包。原生 Skills 和上传权限由套餐及工作区设置决定。 [ChatGPT Skills 帮助](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

如果你的 ChatGPT 没有 Skills 入口，可以在普通聊天中添加 [SKILL.md](cyber-buffett/SKILL.md) 和问题相关的 [索引或参考文件](cyber-buffett/references/index.md)，再请 ChatGPT 按技能步骤查阅原文。直接引文和实时公司资料需要联网或用户提供原件。

**For a ChatGPT workspace with skill uploads enabled**, download **cyber-buffett.zip** from Releases and upload it under Plugins → Skills → Add. In a regular chat, attach `SKILL.md` and the relevant reference files, then ask ChatGPT to follow the workflow.

### Claude Code

全局安装 · Personal install

```bash
git clone https://github.com/Alexlee9898/buffett-letters.git
mkdir -p ~/.claude/skills
cp -R buffett-letters/cyber-buffett ~/.claude/skills/
```

在 Claude Code 输入 `/cyber-buffett` 和你的问题。只在某个项目中使用时，把技能文件夹复制到该项目的 `.claude/skills/`。 [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)

### Codex 与其他 Agent · Codex and other agents

Codex 将技能文件夹复制到 `~/.agents/skills/` 或项目下的 `.agents/skills/`，用 `$cyber-buffett` 调用。其他兼容 [Agent Skills 规范](https://agentskills.io/specification) 的客户端可以导入整个 [cyber-buffett 目录](cyber-buffett)。技能由 Markdown 与公开来源链接组成。 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)

从旧版升级时，按上面的步骤安装 `cyber-buffett`。安装后使用新版命令调用。只需保留一个版本时，可以移除旧的 `buffett-letters` 技能。

## 试试这些问题 · Try it

- “护城河是什么意思？”也可以只输入“护城河”、“護城河”或“economic moat”。[打开投资术语词典](cyber-buffett/references/wiki/concepts.md)
- “巴菲特说的所有者收益包含什么？给我英文原文的出处，并说明维持性资本开支怎么处理。”
- “从登普斯特、伯克希尔纺织到喜诗糖果，给我一条看懂投资方法变化的读信路线。”
- “按巴菲特的框架拆这家公司。用最新可取得的年报解释它怎样赚钱，什么证据支持护城河，以及什么情况能推翻你的结论。”

## 资料与许可 · Sources and license

技能附有 1965–2024 财年 60 份年信的入口、42 项合伙企业文件、特别信件及公司和概念索引。早期记录和合伙人信包含档案转录或扫描，引用时需逐封核对作者和日期。2025 财年接任后的股东信列为背景资料。

知识库的组织方式参考 [Karpathy 的 LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)。[维护说明](cyber-buffett/references/maintenance.md) 说明如何补充资料、更新专题和校验引文。

[MIT 许可证](LICENSE) 适用于本项目的原创技能说明及整理材料。信件、译文和有版权的第三方资料由各自权利人保有权利，并通过来源链接访问。此项目独立维护。
