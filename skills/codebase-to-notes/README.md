# codebase-to-notes

Turns a codebase into short, plain-English notes in your Obsidian vault. Each source file can get its own note, with links to the functions it calls, the functions that call it, and the files it imports. The aim is to get a grip on a service quickly, whether it's for work or your own.

The agent follows [SKILL.md](SKILL.md). This page is for you. The skill is new and has not been run on a real repo yet, so review its first notes closely.

## Use it

[Install it](../README.md#install-a-skill-in-claude-code), open Claude Code in the repo you want to understand, and work in this order:

**1. Get the big picture**

```text
/codebase-to-notes Give me an overview of this repo. My vault is at <VAULT_PATH>.
```

**2. Follow one real request**

```text
/codebase-to-notes Trace POST /orders from entry point to response.
```

**3. Test yourself**

```text
/codebase-to-notes Quiz me on the POST /orders flow.
```

**4. Make one small change.** Predict which files it affects before you ask the agent. The gaps show you what to read next.

**5. Add more when you need it**

```text
/codebase-to-notes Mirror src/billing as notes.
```

```text
/codebase-to-notes Update the notes for the latest changes.
```

Tracing a few flows first is better than documenting every file. You get fewer notes, and you'll read them.

## What you get

```text
Projects/shop/
  _Start Here.md          what it does, entry points, main flows
  Flows/
    POST orders.md        one request, step by step
  src/
    billing.py.md         one note per source file
    orders.py.md
```

## Without installing it

For another agent, paste the contents of [SKILL.md](SKILL.md) as the instructions, then add your request. For a quick try, paste this instead:

```text
Create a plain-English mirror of a code repo in my Obsidian vault.
Repo: <REPO_PATH> (read only, never edit it)
Output: <VAULT_PATH>/Projects/<repo-name>/

First write _Start Here.md: what the service does, its entry points, main flows, data stores, external services, and the commit you read.

Then mirror the folder tree with one note per source file (src/billing.py -> src/billing.py.md). Skip tests, generated files, dependencies, lock files and secrets. Never copy secret values.

Each note has:
1. Purpose, in 1-2 sentences.
2. Imports: link internal files, and say why each external package is used.
3. One heading per function: what it does, inputs, outputs, side effects, errors, what it calls in order, and what calls it.
4. Gotchas, only if real.

Link from the vault root with the heading: [[Projects/<repo-name>/src/billing.py.md#charge_card|charge_card]]. Confirm every call and import in the code. If unsure, write "unclear".

Use short, simple sentences. Say what happens and why, not line by line. No filler and no pasted code.

Do one folder of up to 5 files, then stop for my review.
```

## Limits

- **Work repos:** check that your company allows its code in an AI tool, and explanations of it in your personal vault.
- **Notes go stale.** When a note and the code disagree, trust the code and run an update.
- **The agent can miss a call,** most often with dynamic calls or dependency injection. It should mark those "unclear".

## Tools that do something similar

We haven't tried these. The descriptions come from their own pages.

| Tool | What it does | Difference |
|---|---|---|
| [Graphify](https://github.com/Graphify-Labs/graphify) | Parses code on your machine into a graph of files, functions and calls, and can export it to Obsidian | Good at finding connections in big repos, with less explanation of each file |
| [repo2obsidean](https://github.com/martinvelezf/repo2obsidean) | Writes one linked note per class and method for Python, Go and JavaScript | One note per class or method, not per file |
