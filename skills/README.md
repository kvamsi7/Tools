# Skills

One folder per agent skill, with enough context to read it later, copy a prompt, or install it.

| Skill | Use it when | What is here |
|---|---|---|
| [pstack](pstack/README.md) | You want an agent to design, build, fix or review code carefully | Guide to someone else's plugin: setup, prompts, pitfalls |
| [codebase-to-notes](codebase-to-notes/README.md) | You want to understand a codebase through plain-English, linked Obsidian notes | A skill you can install, plus a guide and prompts to paste |

## Install a skill in Claude Code

Only folders with a `SKILL.md` can be installed. From the root of this repo:

```bash
mkdir -p ~/.claude/skills
cp -R skills/codebase-to-notes ~/.claude/skills/
```

That makes it available in every project on your machine. To share it with a team through one repo, copy it to `.claude/skills/` in that repo instead. Then type `/codebase-to-notes`. If it doesn't appear, run `/reload-skills`.

`pstack` is a plugin with its own installer. See [its guide](pstack/README.md#set-it-up-in-claude-code).

## Add a skill

1. Create `skills/<skill-name>/`, in lower case with hyphens.
2. Write a `README.md`: what it is, when to use it, setup, prompts to copy, limits and sources.
3. For our own skills, add a `SKILL.md` that the agent follows. For someone else's, link to the source and don't copy it.
4. Add a row to the table above.
