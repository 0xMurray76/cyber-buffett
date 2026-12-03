# Cyber-Buffett

基于[奥马哈来信](https://omaha-letters-buffett.vercel.app/)的开源 Agent Skill。用中文或英文查巴菲特的原话、理解投资术语、追踪他跨年的思想变化，也可以用股东信里的方法拆解一家企业。回答会尽量给出可核对的原信或公司披露。

An open-source Agent Skill for reading Warren Buffett’s letters, learning investing terms, and analyzing businesses from primary sources.

**当前版本 v2.0.0** · [下载 cyber-buffett.zip](https://github.com/Alexlee9898/buffett-letters/releases/latest/download/cyber-buffett.zip) · [查看发布记录](https://github.com/Alexlee9898/buffett-letters/releases)

## 可以怎么用 · What to ask

| 用途 | 可以这样问 |
| --- | --- |
| [查投资术语](cyber-buffett/references/wiki/concepts.md) | 「护城河是什么意思？用喜诗糖果举个例子。」也可以只输入「護城河」或 `economic moat`。 |
| [核对巴菲特原话](cyber-buffett/references/index.md) | 「巴菲特怎么定义所有者收益？给我英文出处，说明维持性资本开支怎么处理。」 |
| [跨年读信](cyber-buffett/references/wiki/reading-paths.md) | 「从登普斯特、伯克希尔纺织到喜诗糖果，给我一条看懂巴菲特投资方法变化的读信路线。」 |
| [拆解企业](cyber-buffett/references/wiki/company-framework.md) | 「用我上传的年报分析这家企业。它怎样赚钱？什么证据支持护城河？什么情况会推翻这个判断？」 |

## 安装 · Install

### ChatGPT

在支持技能上传的工作区打开 **Plugins → Skills → Add → Upload from your computer**，选择下载的 **cyber-buffett.zip**。上传完成后，可以直接提问「用 Cyber-Buffett 解释什么是护城河」。技能入口和上传权限取决于工作区设置。 [ChatGPT Skills 官方说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

如果没有 Skills 入口，可以在普通聊天中上传 `SKILL.md` 和相关参考文件，再请 ChatGPT 按文件中的步骤回答。比如查术语时一起上传 `references/wiki/concepts.md`。这些文件都在 ZIP 内。

### Claude Code

```bash
git clone https://github.com/Alexlee9898/buffett-letters.git
mkdir -p ~/.claude/skills
cp -R buffett-letters/cyber-buffett ~/.claude/skills/
```

在 Claude Code 输入 `/cyber-buffett 护城河是什么意思？`。只在某个项目中使用时，把 `cyber-buffett` 文件夹复制到该项目的 `.claude/skills/`。 [Claude Code Skills 官方说明](https://code.claude.com/docs/en/skills)

### Codex 与其他 Agent · Codex and other agents

将解压后的 `cyber-buffett` 文件夹放入 `~/.agents/skills/` 或项目的 `.agents/skills/`，然后用 `$cyber-buffett` 调用。其他兼容 Agent Skills 的客户端可导入同一目录。 [Codex Skills 官方说明](https://learn.chatgpt.com/docs/build-skills) · [Agent Skills 规范](https://agentskills.io/specification)

已有旧版的用户可以安装新版技能，并改用 `cyber-buffett` 调用。旧版安装目录或工作区条目名是 `buffett-letters`。

**English quick start.** Upload the ZIP from the Skills tab in a supported ChatGPT workspace. For Claude Code or Codex, copy the `cyber-buffett` folder to `~/.claude/skills/` or `~/.agents/skills/` respectively, then invoke `/cyber-buffett` or `$cyber-buffett`.

## 资料覆盖与引用 · Sources

内置 50 个中英投资术语、1965–2024 财年 60 份伯克希尔年度股东信的索引、42 项合伙企业档案，以及特别信件、公司案例和人物索引。2025 财年的股东信由格雷格·阿贝尔撰写，列为交接背景资料。 [查看资料索引](cyber-buffett/references/index.md)

安装包内的词典和阅读路线可离线查阅。核实逐字引文、特定数字或企业最新情况时，需要打开链接中的原件或使用你提供的资料。部分早期信件通过档案转录或扫描件查阅。

知识库采用 Karpathy 的 LLM Wiki 方法，将跨年主题和公司案例链接回来源。 [LLM Wiki 原文](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [维护说明](cyber-buffett/references/maintenance.md)

[MIT 许可证](LICENSE)适用于项目原创的技能说明及整理材料。信件、译文和第三方资料由各自权利人保有权利，并通过来源链接访问。
