# Cyber-Buffett

用中文或英文查巴菲特的原话、理解投资术语、追踪他的思想变化，也可以用股东信里的方法拆解一家企业。

An open-source Agent Skill for reading Warren Buffett’s letters, learning investing terms, and analyzing businesses from primary sources.

[当前版本 v2.1.0](https://github.com/Alexlee9898/buffett-letters/releases/tag/v2.1.0) · [单文件入口与 17 个原文定位](cyber-buffett/references/quickstart.md) · [投资术语词典](cyber-buffett/references/wiki/concepts.md)

## 在 ChatGPT 里一句话使用 · Use in ChatGPT

把下面一句话发给可以联网的 ChatGPT，把最后的问题换成你想问的内容。

```text
请联网读取 https://raw.githubusercontent.com/Alexlee9898/buffett-letters/main/cyber-buffett/references/quickstart.md ，然后用 Cyber-Buffett 回答「护城河是什么意思？」
```

常见问题只需读取这个文件。逐字核验时，再按页码打开原信。ChatGPT 如果无法打开 GitHub，可以把[单文件入口](cyber-buffett/references/quickstart.md)的正文复制到聊天中，或直接用这句简版指令。

```text
请用 Cyber-Buffett 的方式解释护城河，用一句话说明它怎样保护企业的长期资本回报，并用喜诗糖果举例。出处指向巴菲特 2007 财年股东信 PDF 第 5–6 页。如果读不到原信，给出处并标明逐字引文尚未核对。
```

想把 Cyber-Buffett 留在工作区供以后使用，可以在支持 Skills 的工作区发送下面这句，再按 ChatGPT 的提示确认安装。 [ChatGPT Skills 官方说明](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

```text
请读取 https://github.com/Alexlee9898/buffett-letters/tree/main/cyber-buffett 中的 SKILL.md 和 references，创建 Cyber-Buffett 技能，并在准备好后提示我安装。
```

## 可以怎么用 · What to ask

| 用途 | 可以这样问 |
| --- | --- |
| [查投资术语](cyber-buffett/references/wiki/concepts.md) | 「护城河是什么意思？用喜诗糖果举个例子。」也可以只输入「護城河」或 `economic moat`。 |
| [核对巴菲特原话](cyber-buffett/references/index.md) | 「巴菲特怎么定义所有者收益？给我英文出处，说明维持性资本开支怎么处理。」 |
| [跨年读信](cyber-buffett/references/wiki/reading-paths.md) | 「从登普斯特、伯克希尔纺织到喜诗糖果，给我一条看懂巴菲特投资方法变化的读信路线。」 |
| [拆解企业](cyber-buffett/references/wiki/company-framework.md) | 「用我上传的年报分析这家企业。它怎样赚钱？什么证据支持护城河？什么情况会推翻这个判断？」 |

## Claude Code、Codex 与其他 Agent

先克隆仓库。

```bash
git clone https://github.com/Alexlee9898/buffett-letters.git
```

- **Claude Code**　将仓库中的 `cyber-buffett` 文件夹复制到 `~/.claude/skills/` 或项目的 `.claude/skills/`，输入 `/cyber-buffett 护城河是什么意思？`。 [Claude Code Skills 官方说明](https://code.claude.com/docs/en/skills)
- **Codex**　将同一文件夹复制到 `~/.agents/skills/` 或项目的 `.agents/skills/`，用 `$cyber-buffett` 调用。 [Codex Skills 官方说明](https://learn.chatgpt.com/docs/build-skills)
- **其他 Agent**　兼容 Agent Skills 的客户端可导入整个 `cyber-buffett` 目录。 [Agent Skills 规范](https://agentskills.io/specification)

已有旧版的用户可以安装新版技能，并改用 `cyber-buffett` 调用。旧版技能名是 `buffett-letters`。

**English quick start.** Ask ChatGPT to read the quickstart and answer your question using Cyber-Buffett. In Claude Code or Codex, copy the skill directory to your skills folder and use `/cyber-buffett` or `$cyber-buffett`. [Open the quickstart](https://raw.githubusercontent.com/Alexlee9898/buffett-letters/main/cyber-buffett/references/quickstart.md)

## 资料覆盖与引用 · Sources

内置 50 个中英投资术语、1965–2024 财年 60 份伯克希尔年度股东信的索引、42 项合伙企业档案，以及特别信件、公司案例和人物索引。2025 财年的股东信由格雷格·阿贝尔撰写，列为交接背景资料。 [查看资料索引](cyber-buffett/references/index.md)

词典和阅读路线可直接在仓库中查阅。核实逐字引文、特定数字或企业最新情况时，需要打开链接中的原件或使用你提供的资料。部分早期信件通过档案转录或扫描件查阅。

知识库采用 Karpathy 的 LLM Wiki 方法，将跨年主题和公司案例链接回来源。 [LLM Wiki 原文](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [维护说明](cyber-buffett/references/maintenance.md)

[MIT 许可证](LICENSE)适用于项目原创的技能说明及整理材料。信件、译文和第三方资料由各自权利人保有权利，并通过来源链接访问。
