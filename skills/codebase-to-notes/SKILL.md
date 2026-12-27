---
name: codebase-to-notes
description: Explain a codebase as plain-English, linked Obsidian notes. Use to get a grip on an unfamiliar repo or service, write a "start here" overview, trace a request or flow through the code, mirror source files as readable notes, refresh those notes after code changes, or quiz the user on how the code works.
---

# Codebase to notes

Help the user understand a codebase by writing short, linked notes about it in their Obsidian vault. The notes explain the code in plain English. They never replace it.

## Inputs

- **Repo:** the code to explain. Default to the current directory.
- **Vault root:** the folder that Obsidian opens as a vault. If you don't know it, ask. Look for a `.obsidian` folder to confirm it.
- **Output:** `<vault root>/Projects/<repo-name>/`, unless the user names another folder.

## Rules

- Treat the repo as read-only. Write only inside the output folder.
- Never copy secret values, such as keys, tokens or passwords, into a note. Name the setting and say what it is for.
- Confirm every call and import in the code before you write it down. If you can't tell, for example with dynamic dispatch or dependency injection, write "unclear" and say why.
- Don't overwrite a note that you didn't generate, or text the user added to one. Keep the user's text under a `## My notes` heading.

## Pick a mode

Use the mode the user asks for. If they only name a repo, run **Overview** and stop.

| Mode | User asks for | You produce |
|---|---|---|
| Overview | "Help me understand this repo" | `_Start Here.md` |
| Trace | "Follow POST /orders" | One flow note, plus a file note for each file on the path |
| Mirror | "Document this folder" or "the whole repo" | One note per source file |
| Update | "Refresh the notes" | Changes to the notes the code changes affect |
| Quiz | "Test me" | Questions in chat, one at a time |

For a new repo, suggest this order: Overview, then Trace one common request, then Quiz. Mirroring everything first makes more notes than anyone will read.

### Overview

Read the README, the build and config files, and the entry points. Then write `_Start Here.md`:

1. **What it does:** 2-4 sentences.
2. **Entry points:** routes, commands, jobs and event consumers, each with its file.
3. **Main flows:** the 3-5 that matter most, each as a few steps.
4. **Data stores and external services:** what each is used for.
5. **Folder map:** one line per main folder.
6. **Read next:** the one flow to trace first, and why.
7. **Commit:** the full hash the notes describe, from `git rev-parse HEAD`.

Notes for most files won't exist yet. Write a file path as plain code until its note exists, then turn it into a link.

### Trace

Follow one request, command or job from entry point to result. Write `Flows/<flow name>.md`:

1. One sentence on what starts the flow and what it ends with.
2. Numbered steps in the order they run. Each step has the function, linked to its note, what it does, and what it reads or writes.
3. **If it fails:** what happens at each step that can fail, and what is left half-done.

Include middleware, queues and background jobs on the path. Create any missing file note. In those notes, cover the functions on this path fully and list the others by name under `## Not covered yet`. Add the flow to `_Start Here.md`.

### Mirror

1. List the source files in scope. Skip tests, generated files, dependencies, lock files and secrets.
2. Do one folder of up to 5 files, then stop and ask the user to review the style.
3. After they approve, go folder by folder.
4. At the end, run the checks below.

### Update

1. Read the old commit from `_Start Here.md`. Run `git diff --name-status <old commit> HEAD`, and check `git status` for uncommitted changes.
2. Update the notes for changed files. Also fix the "Called by" and "Calls" lines in notes that link to them.
3. For a deleted or renamed file, delete or rename its note and fix the links to it. If the note has a `## My notes` section, ask first.
4. Record the new commit in `_Start Here.md`.

If the old commit no longer exists, say so and compare the notes with the code directly.

### Quiz

Ask 5 questions about one flow, one at a time. Wait for each answer. Include at least one "what breaks if this step fails?" and one "which files would change if...?". Check each answer against the code, not the notes, and link to the note that explains anything missed.

## File notes

Mirror the repo's folder tree and add `.md` to the full file name: `src/billing.py` becomes `src/billing.py.md`.

```markdown
---
source: src/billing.py
tags: [codebase-notes]
---
# billing.py

Charges customers and records the result. The order flow uses it after stock is reserved.

## Imports
- [[Projects/shop/src/db.py.md|db.py]]: saves payments
- `stripe` (external): talks to the payment provider

## charge_card
Charges a saved card once for an order.
- **In:** order ID, amount in cents
- **Out:** payment ID
- **Side effects:** calls Stripe, adds a row to `payments`
- **Errors:** raises `CardDeclined` if the bank refuses. A timeout is retried twice.
- **Calls:** [[Projects/shop/src/db.py.md#save_payment|save_payment]]
- **Called by:** [[Projects/shop/src/orders.py.md#place_order|place_order]]

## Gotchas
- The amount is in cents, but the order stores dollars.
```

- Leave out a line or section that has nothing to say. A tiny function gets one line.
- List calls to the repo's own functions in the order they run. Leave out standard library calls.
- For a class, use one heading per method, named `ClassName.method`, so that headings stay unique.
- For a file with no functions, such as config, types or templates, explain what it holds and who uses it.
- Add gotchas only when they are real.

## Links

- Write links from the vault root and include the heading: `[[Projects/shop/src/billing.py.md#charge_card|charge_card]]`.
- Link only to notes and headings that exist. Otherwise, write the name as plain code.
- Inside a table, escape the pipe: `\|`.
- Obsidian links can't contain `[`, `]`, `#`, `^` or `|` in a path. Replace each one in the note's file name with `-`, keep the real path in `source`, and tell the user. If two files would get the same name, add a number.
- Obsidian hides folders that start with a dot. Put notes for `.github/` in `dot-github/`.

## Style

- Write short, simple sentences for someone who hasn't seen the code.
- Say what happens and why it matters, not what each line does.
- No filler, no praise and no pasted code blocks.

## Checks before you finish

Use a short throwaway script for the first two, not your eye.

1. Every link points to a note and heading that exist.
2. Every source file in scope has a note, or is listed as skipped with a reason.
3. Pick 3 notes and compare every "Calls" and "Called by" line with the code.

Report what you wrote, what you skipped, anything marked "unclear", and the result of each check. Say plainly when a check failed or didn't run.
