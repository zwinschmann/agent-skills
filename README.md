# agent-skills

Writing and design skills for AI coding agents. Each skill is a folder with a `SKILL.md`, so it works in any agent that loads skills that way: Claude Code, Hermes Agent, Codex and others.

| Skill | Use it to |
|---|---|
| [`kernighan-style`](skills/kernighan-style) | Rewrite technical text in Brian Kernighan's plain, direct style: active voice, one idea per sentence, no jargon. |
| [`jobs-ive`](skills/jobs-ive) | Pick which of the three design skills below fits the task. |
| [`jobs-ive-1-essence`](skills/jobs-ive-1-essence) | Decide what to build and what to cut. |
| [`jobs-ive-2-form`](skills/jobs-ive-2-form) | Give something its form: layout, type, colour, motion, copy tone. |
| [`jobs-ive-3-review`](skills/jobs-ive-3-review) | Review a design, feature or spec against one consistent standard. |

## Install

Copy the skill folders you want into your agent's skills directory.

```sh
git clone https://github.com/zwinschmann/agent-skills.git
cp -R agent-skills/skills/* ~/.claude/skills/      # Claude Code
cp -R agent-skills/skills/* ~/.hermes/skills/      # Hermes Agent
cp -R agent-skills/skills/* ~/.codex/skills/       # Codex (or $CODEX_HOME/skills)
```

Codex also reads skills from `.agents/skills/` inside a repository. Copy them there to share them with everyone who works in that repo.

Then start a new session. In Claude Code, run a skill with `/kernighan-style "your text"` or let the agent pick it up from its description.

## Licence

MIT. See [LICENSE](LICENSE).
