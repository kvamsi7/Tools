# pstack

pstack is a free, MIT-licensed plugin of engineering skills for coding agents, by Lauren Tan (@poteto). It started in Cursor and also supports Claude Code. It pushes the agent to read the code first, compare designs, prove that a change works, and keep the change small.

This is a guide, not a copy. The source is [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack). Facts here were checked against version 0.15.51 on 2026-12-27. The prompts were written for this guide and have not been run.

## Set it up in Claude Code

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
/pstack:setup-pstack
```

The last command asks for a reasoning budget and a model for each role. Start a new session afterwards, because the choices apply to new sessions.

- **Budget:** `large` is the default and costs the most. `small` is a sensible first choice.
- **Updates:** Claude Code doesn't update this plugin by itself. Run `claude plugin update pstack@cursor-plugins`.
- **Names:** pstack's own docs use Cursor names. In Claude Code add the prefix, so `/how` becomes `/pstack:how`.

## Which skill to use

Start with `/pstack:poteto-mode` and your goal. It picks a playbook, such as bug fix, feature or refactoring, and calls the other skills when it needs them. Use a single skill when you want only that part.

| You want to | Use |
|---|---|
| Do a real task from start to finish | `/pstack:poteto-mode` |
| Understand how code works now | `/pstack:how` |
| Learn why it was built that way | `/pstack:why` |
| Get one plain explanation of both | `/pstack:teach` |
| Agree on types and boundaries before coding | `/pstack:architect` |
| Get several attempts and merge the best parts | `/pstack:arena` |
| Run the same check over many parts | `/pstack:swarm` |
| Have reviewers try to break finished code | `/pstack:interrogate` |
| Find what a small change could break | `/pstack:blast-radius` |
| Fix a bug by writing a failing test first | `/pstack:tdd` |
| Improve a prompt before sending it | `/pstack:sharpen` |
| Get the last reply in simpler words | `/pstack:bro` |
| Ask which skill fits | `/pstack:poteto-help` |

## Prompts to copy

Swap in your own features, numbers and limits.

### Understand code, with no changes

```text
/pstack:how how does login work, from the request to the session being saved?
```

```text
/pstack:why was the retry limit set to five? Does the reason still hold?
```

```text
/pstack:poteto-mode Investigate why background jobs time out every few hours. Tell me what we know, what evidence you used, and your best hypotheses. Don't change any code yet.
```

### Fix a bug

```text
/pstack:poteto-mode Fix duplicate emails on signup. Reproduce it first. Keep the API unchanged. Done means one signup sends one email, shown by a test that fails before the fix and passes after it.
```

### Design something new

```text
/pstack:architect Design a notification service for email, SMS and push. Callers should not know which provider is used. Show me the interface and two options, and wait for my approval before writing code.
```

### Choose between approaches

```text
/pstack:arena Compare a Postgres job table, Redis and SQS for background jobs. We run 50k jobs a day with a team of 3. Judge on failure handling, operating effort and cost. Design only, no code.
```

### Change an existing design

Send these one at a time.

```text
/pstack:how how does billing work today, and who calls it?
```

```text
/pstack:architect Split billing out of the orders module. Keep the public API unchanged and make each step reversible. Wait for my approval before writing code.
```

### Review a finished branch

```text
/pstack:interrogate Review the whole branch. Don't change anything. Report only real bugs or regressions, not style.
```

## What to put in a prompt

1. **The goal.** What is wrong, or what you want.
2. **The done check.** Something that can pass or fail. "Make it better" can't.
3. **The proof.** Real output, a before-and-after number, or a screenshot.
4. **What you know.** A symptom, a log line, or steps to reproduce.
5. **The limits.** "Don't change any code yet", or "keep the API unchanged".

For design work, add real numbers (traffic, data size, team size) and what to judge on. "What would make this the wrong choice?" is a good follow-up.

Leave out your theory of the cause at first, because the agent will search only where you point. Also leave out long lists of skills, because `poteto-mode` already orders them.

## Starting points for common design choices

These are general rules of thumb, not part of pstack.

| Choice | Start with | Switch when |
|---|---|---|
| Monolith or microservices | Modular monolith | Teams or parts need to deploy or scale separately |
| SQL or NoSQL | SQL | Access patterns are simple and scale is very large |
| Sync call or queue | Sync call | Work is slow, spiky or needs retries |
| REST or GraphQL | REST | Many clients need different data shapes |
| Single agent or multi-agent | Single agent with tools | Work splits into independent parts |

## Pitfalls

- **Work code:** get your company's approval first. The code and chat history that the skills read go to your model provider.
- **Pull requests:** tasks that change code use a separate Git worktree and end by opening a pull request. Say so in the prompt if you don't want one.
- **Cost:** review panels and subagents use a lot of tokens. Skip pstack for one-line fixes.
- **`architect with checkpoint` is not an option.** Write "wait for my approval before writing code".
- **`interrogate` needs something to run.** It drops every finding it can't prove with a run, so it does little for a design that exists only on paper.
- **Claude Code has fewer features than Cursor here.** Steps that need Cursor-only features are skipped with a note. Reviewers from other vendors run on your session's Claude model instead, so you lose some variety.

## Sources

- [pstack README](https://github.com/cursor/plugins/blob/main/pstack/README.md)
- [pstack guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/README.md), ten short pages
- [Claude Code differences](https://github.com/cursor/plugins/blob/main/pstack/docs/harness/claude-code.md)
