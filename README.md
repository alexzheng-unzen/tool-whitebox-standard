# tool-whitebox-standard

> A seven-checkpoint transparency standard for tools built for non-technical users — so the person on the other end can trust and QA the tool themselves, instead of trusting the engineer who built it.

A Claude Code / Claude agent **skill**. It turns "does it work?" into "can the user *see* it working, catch it when it's wrong, and operate it without me?"

## When to use
- Building or reviewing any tool a **non-engineer** will operate.
- The user wants a tool they can **verify / QA themselves**.
- Deciding whether a tool is *done* — beyond "it works on my machine."

## Install
```bash
# drop it into your skills directory
git clone https://github.com/alexzheng-unzen/tool-whitebox-standard.git ~/.claude/skills/tool-whitebox-standard
```
Or copy `SKILL.md` into `~/.claude/skills/tool-whitebox-standard/`. Start a new session — Claude loads it automatically when the scenario matches.

## What's inside
- `SKILL.md` — the skill, bilingual (English / 中文).

---
**中文**：给非技术同事做工具时的「白盒化」标准——七项透明检查点，让对方能自己信、自己 QA，而不是被迫信工程师。适用于任何要交给非技术同事用的工具。安装：把本仓库 clone / 拷进 `~/.claude/skills/tool-whitebox-standard/`，开新会话即自动按场景加载。

By **Alex Zheng** · [MIT](LICENSE)
