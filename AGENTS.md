# AGENTS.md

> AGENTS.md is the canonical instruction file for AI agents working in this repo. There is intentionally no `CLAUDE.md` symlink: with one in place, when Claude Code is started outside this repository and an agent then reads AGENTS.md directly, Claude Code loads the same content a second time.

## This is a public repository

Everything here is visible to the world. Act accordingly.

## Language

All external communication in English: commits, issues, PRs, comments, code comments, docs. An example or test fixture that only carries meaning in a particular language is written in that language — this repo is *about* full-width scripts, so the corpus is full of them by design.

## Information Hygiene

Never write: private repository names or issue numbers, Slack IDs, session URLs, internal architecture details, internal project names or codenames. Org names (`delight-co`) and public user names (`carrotRakko`, `iku-min`) are fine. GitHub keeps history (PR edits, dangling SHAs) — the only safe strategy is never writing it in the first place.

## Signature

AI-authored commits, PRs, issues, and comments end with:

```
✍️ Author: {AI agent name} with @{GitHub username of the human} (session {session identifier})
```

The line itself discloses AI authorship: only AI-authored changes carry it, the agent name (for example, Claude Code) says which AI agent wrote the change, and the handle names the human the agent works with. It does not claim that the human reviewed the text — human review, where it happens, shows up in the pull request's reviews. This is an instruction for agents working in this repo, not a requirement on human contributors. The session identifier is the working session's opaque short id (for example the first 8 hex characters); it lets a change be traced back to the session that produced it. It is an identifier, not a link — session URLs stay out of this repository (see Information Hygiene). An agent whose harness has no such identifier omits the clause rather than inventing one.

## The corpus is the spec

`corpus/cases.jsonl` pins behavior **including deliberate losses**. Changing an expectation is a spec change, not a test fix: it must be argued against [SPEC.md](SPEC.md)'s principles (visible failure over silent misdirection) and called out explicitly in the PR.

## No hard-wrapping in prose

One paragraph (or list item) per line — docs are read with soft wrap.
