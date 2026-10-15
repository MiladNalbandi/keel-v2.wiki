# Flows in detail

| Flow | What it does |
|---|---|
| **feature** | spec (with questions) → plan → contract → per criterion: failing test, code, review ◆ → security, full review, e2e, smoke → ship |
| **change** | small change without a spec: trivial (one commit) or 1–3 criteria; too big → hands over to feature |
| **fix** | reproduce the bug as a failing test ◆ → find the cause (parallel investigators) ◆ → fix → regression test → ship |
| **diagnose** | a bug you cannot reproduce yet: 3–4 guesses, one investigator each → hand to fix or feature, or write a note |
| **review** | read-only review of the branch, one reviewer per lens; the report word for word |
| **lint** | run the project's formatters and linters (from its stacks and `.keel/config.yml`) → fix the findings without changing behaviour (2 rounds) → `chore(lint)` commit → report ◆ |
| **cover** | measure coverage of the changed lines → per gap: test / delete / accept with a reason |
| **ship** | verify, static checks, release tests, coverage, deps, audit, trace, lens reviewers, final review ◆, memory, PR body ◆ (never pushes) |
| **hunt** · **hunt-next** | read-only bug hunt: hunters per lens, provers reproduce each candidate twice, a report; the top bug goes to fix |
| **init** · **knowledge-refresh** | set a project up (architecture, setup checks, knowledge) · refresh `docs/knowledge/` |

◆ = keel stops and waits for you. The flows are YAML files in `content/workflows/`; the **Workflows** page edits them.
A workflow can sit in a **Folder** (type a name above the blocks; the list groups by folder), and the page shows how
often it ran and opens its last run. A workflow does not need agents: a few code steps (`run: npm test`) and a gate
automate a task without any model. KeelBot writes one for you when you ask.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#flows-in-detail) · [All pages](Home)
