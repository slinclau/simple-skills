# simple-skills

[![Latest release](https://img.shields.io/github/v/release/slinclau/simple-skills)](https://github.com/slinclau/simple-skills/releases/latest)

Practical skills for LLM agents. Works with any AI tool that accepts a system prompt — coding agents, chat assistants, API integrations, and more.

---

## Skills

| Skill | Description |
|---|---|
| `research-quality` | Rigorous research, writing, and editing discipline. Never invents facts or fills gaps with plausible-sounding numbers. States assumptions upfront, distinguishes verified claims from estimates, touches only what was asked, and delivers concrete outputs with a clear completion state. Inspired by [Karpathy's vibe coding rules](https://karpathy.ai/vibe-coding), adapted for knowledge work. |
| `roam` | Keep a laptop awake with the lid closed so a running agent isn't interrupted (`roam`, `roam off`, `roam status`). Verifies the real state after each toggle. macOS, Linux (systemd) and Windows. Not auto-loaded: invoke it by name. |

---

## Install

### Claude Code (coding agent)

```
/plugin install simple-skills --marketplace slinclau/simple-skills
```

On older Claude Code versions, add the marketplace first:

```
/plugin marketplace add slinclau/simple-skills
/plugin install simple-skills@simple-skills
```

Skills are then available as `simple-skills:research-quality` and `simple-skills:roam` via the `Skill` tool.

### Claude.ai Projects

Open your Project → **Project instructions** → paste the contents of [`skills/research-quality/SKILL.md`](skills/research-quality/SKILL.md). All conversations in that project will follow the skill rules.

### ChatGPT

**Custom instructions** (applies to all chats): Settings → Personalization → Custom Instructions → paste skill content in "How would you like ChatGPT to respond?".

**GPT builder**: System prompt → paste skill content.

**Per-conversation**: paste skill content at the start of any chat.

### Gemini (CLI)

Copy `GEMINI.md` to your project root, or add this line to your existing `GEMINI.md`:

```
@https://raw.githubusercontent.com/slinclau/simple-skills/main/skills/research-quality/SKILL.md
```

### Gemini (web / Gems)

Open a Gem → **Instructions** → paste the contents of `skills/research-quality/SKILL.md`.

### Cursor / Windsurf / Copilot / Codex / other coding agents

Copy `AGENTS.md` to your project root. Most coding agents auto-read this file. Alternatively paste the skill content into your agent's rules file (`.cursorrules`, `.windsurfrules`, `.github/copilot-instructions.md`, etc.).

### API / custom integrations

Paste the skill content into your system prompt:

```python
system_prompt = open("skills/research-quality/SKILL.md").read()
```

Works with OpenAI, Anthropic, Google, Mistral, or any API that accepts a system prompt.

---

## Adding skills

Each skill lives in `skills/<skill-name>/SKILL.md` with a YAML frontmatter block:

```markdown
---
name: your-skill-name
description: One or two sentences describing when the agent should invoke this skill.
---

# Skill content here
```

After adding a skill, reference it in `GEMINI.md` and `AGENTS.md`, and add a row to the Skills table above.
