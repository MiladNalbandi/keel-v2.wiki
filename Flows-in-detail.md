# Flows in detail

| Flow | What it does |
|---|---|
| **feature** | web check (and web docs when needed) → spec (with questions) ◆ → plan → contract ◆ → per criterion: failing test, code, review ◆ → integration, security, full review, e2e, smoke → ship |
| **change** | small change without a spec: trivial (one commit) or 1–3 criteria; too big → hands over to feature |
| **quick** | one agent makes the change and a test → keel runs the tests (2 fix rounds) → your one look ◆ → one commit; no spec, no ship |
| **implement** | the usual order, not test-first: the code → its tests → keel runs them; pass → one commit, done; fail → a fix and the tests again (2 rounds); no gate |
| **small** | a short plan with 1–3 criteria ◆ → per criterion a failing test and the code → one review (its blocking findings fixed, 2 rounds) → your one look ◆; no ship |
| **fix** | reproduce the bug as a failing test ◆ → find the cause (parallel investigators) ◆ → fix → regression test → ship |
| **diagnose** | a bug you cannot reproduce yet: 3–4 guesses, one investigator each → hand to fix or feature, or write a note ◆ |
| **spike** | research before building: frame → web docs → one researcher per angle → findings with one recommendation ◆ → a feature flow, or drop |
| **review** | read-only review of the branch, one reviewer per lens; the report word for word ◆ |
| **review-pr** | <!-- 0.18.21: the review-pr flow: one line here --> |
| **lint** | run the project's formatters and linters (from its stacks and `.keel/config.yml`) → fix the findings without changing behaviour (2 rounds) → `chore(lint)` commit → report ◆ |
| **cover** | measure coverage of the changed lines → per gap: test / delete / accept with a reason ◆ |
| **ship** | which steps run ◆ → verify, static checks, release tests, coverage, deps, audit, trace, lens reviewers, spec walk → final review ◆ → knowledge → PR body ◆ (never pushes) |
| **hunt** · **hunt-next** | read-only bug hunt: hunters per lens, provers reproduce each candidate, a report; the top bug goes to fix (or feature) |
| **init** · **knowledge-refresh** | set a project up (architecture, setup checks, knowledge) · refresh `docs/knowledge/` |
| **plugin** | spec ◆ → `keel-plugin new` → each criterion test first ◆ → `keel-plugin lint` and the plugin's tests → review ◆ |

◆ = keel stops and waits for you. The flows are YAML files in `content/workflows/`; the **Workflows** page edits them.
A workflow can sit in a **Folder** (type a name above the blocks; the list groups by folder), and the page shows how
often it ran and opens its last run. A workflow does not need agents: a few code steps (`run: npm test`) and a gate
automate a task without any model. KeelBot writes one for you when you ask.

**Start a flow › How big is it?** lists quick, implement, small, change and feature with their steps and estimate, and
marks the one that fits your words (or fix for a bug). You pick. In keel TUI: `/flow [workflow] [idea…]`.

Each flow below has a short picture and what it asks you.

### feature

```
 web_check ─ WEB? ─yes─ web_docs ─┐
            └─no──────────────────┴─ spec ─ explore ─ plan ─◆ spec gate ─◆ options
   ─ contract ─◆─ per criterion: red ─ green ─ AC review ─◆
   ─ integration ◆ ─ security ─ full review ─ e2e ◆ ─ smoke ◆ ─ ship ─ ADR ─ done
```

- **web_check**: does the spec need facts from outside the repository (a vendor API, a webhook, a library, a
  standard)? Only on yes does **web_docs** run (see [Web research](Web-research)).
- **The interview** (spec step): the explorer asks you questions when the request leaves something open. Several
  answers can be ticked; the recommended ones come first.
  <!-- 0.18.21: the interview with lens questions -->
- **Spec gate**: **approve**, **edit** (a note on what to change), **rewrite** (one section), **review** (a reviewer
  reads the spec first), **order** (plan the build order again), **reject** (the interview starts again).
- **Options**: which optional phases run (integration gate, security, e2e, smoke).
- **Contract gate** (only when the plan changes the API contract): approve, change, or amend the spec.
- **AC gate** per criterion. An agent may say the spec needs an amendment: you approve it, or change it.
- **Security**: a security auditor reads the diff (plus a dependency triager when `verify deps` failed).
  <!-- 0.18.21: per-finding security decisions -->
- **e2e** and **smoke** run for criteria tagged `[E2E]` or `[SMOKE]`. No e2e command: keel asks whether to write the
  specs without running them.
- Then the **ship** part (below). <!-- 0.18.21: the ready-to-ship stop -->

#### The spec

The spec has numbered criteria (`AC-1 [API] …`), a UI mockup with four states (default, empty, loading, error) for each
`[WEB]` criterion, a request path (each hop marked new or changed) for each `[API]` one, a Migration section for a
schema change, Validation and security rules, Out of scope, Smoke checks and Open questions. A journey that needs a
browser is tagged `[E2E]`; a check that must also pass after a deploy, `[SMOKE]`.

<!-- 0.18.21: the spec layout: Goal, User stories, Interview answers, Findings, ACs with [API]/[WEB]/[E2E]/[SMOKE], Definition of done, and so on -->

### change

```
 triage ─◆ scope: trivial ─ change ─ commit ─ ship
                │ small ── per criterion: red ─ green ─◆ ── ship
                └ feature ─► starts a feature flow with the criteria
```

- **Scope gate**: trivial, small or feature (the triage's choice is recommended). Trivial means no test could notice
  a difference. A change that rests on outside docs the repository does not hold is a feature, so its flow does the
  web research.

### quick

```
 preflight ─ implement (change + a test) ─ run the tests (2 fix rounds) ─ diff ─◆ look ─ commit ─ done
```

- **Look**: you see the diff once; approve, or send it back with a reason.

### implement

```
 preflight ─ implement (code) ─ tests ─ run them ─ pass ─ commit ─ done
                                            └ fail ─ fix ─ run again (2 rounds)
```

- No gate. keel asks only when the tests still fail after the rounds.

### small

```
 preflight ─ plan (1–3 criteria) ─◆ ─ per criterion: red ─ green ─ review (2 fix rounds) ─ diff ─◆ look ─ done
```

- **Plan gate**: approve the 1–3 criteria, or send the plan back. Criteria you write in the request are used as they are.
- **Look**: one look at the whole diff.

### fix

```
 bug report ─ reproduce ─◆ R ─ hypotheses ─ investigators ─ plan ─◆ F ─ fix ─ regression e2e ─ ship
                                              │ no cause: a stronger model once, then diagnose
```

- **Gate R**: the failing test that shows the bug: **investigate** or **stop** (the test stays on the branch).
- **Gate F**: the cause and the fix plan: **fix**, or **feature** (it was a missing requirement).

### diagnose

```
 frame (3–4 guesses) ─ one investigator per guess ─ rank + recipe ─◆ ─ fix │ feature │ note
```

- **Diagnosis gate**: **fix** (starts a fix flow with the recipe), **feature** (starts a feature flow with the
  evidence), or **unresolved** (keel writes a note).

### spike

```
 frame (2–4 angles) ─ web docs ─ one researcher per angle ─ findings + recommendation ─◆ ─ spec │ drop
```

- **Spike result**: **spec** starts a feature flow from the findings; **drop** ends it. Send it back with a note to
  research again from "frame".

### review

```
 scope ─ one reviewer per lens (correctness, security, performance, architecture, assertions) ─ report ─◆
```

- **Review report**: read it; send it back to review again. Nothing is changed.

### review-pr

<!-- 0.18.21: the review-pr flow: what it does, what it asks, and its ASCII diagram -->

### lint

```
 scope ─ run the checks ─ fail ─ fix (no behaviour change) ─ run again (2 rounds) ─ chore(lint) commit ─ report ─◆
```

### cover

```
 measure ─ fails ─◆ per group: test │ delete │ accept ─ write ─ review ─ commit ─ measure again ─ report
```

- **Per group**: **test** (write a test), **delete** (the lines cannot be reached), **accept** (with a reason).
- When coverage cannot be measured: **try again** or **go on**.

### ship

```
 ◆ which steps ─ verify ─ lint ─ release ─ cover ─ deps ─ audit ─ trace ─ lens reviewers ─ spec walk
   ─◆ final review ─ knowledge update ─ PR body ─◆ open the PR (never pushes)
```

- **Which steps run**: optional and deferred steps can be skipped (static checks, release tests, coverage, deps, the
  reviewers).
- **Final review**: every verdict on one page; send it back to fix.
- **Open the PR**: the PR body; keel never pushes.

### hunt and hunt-next

```
 hunt:      start ─◆ lenses ─ deps ─ one hunter per lens ─ provers ─ group ─ report ─ commit ─◆ triage
 hunt-next: take the top group ─ defect ─► fix flow │ unspecified ─► feature flow │ nothing open ─► end
```

- **Lenses**: tick the lenses to hunt with (or stop). In semi mode keel also stops after the candidates and after the
  verdicts.
- **Triage**: **take** the top group (starts hunt-next), **close** a finding (fixed, accepted or won't fix, with a note),
  or **stop**.

### init

```
 discover ─ architecture ─◆ questions ─◆ setup plan ─ write config
   ─ ladder + knowledge ─ setup-doctor ─ ladder again ─◆ a rung keeps failing ─ knowledge check ─ commit
   ─◆ audit now: hunt │ skip ─◆ hand over
```

- **Questions**: where the app runs while you develop, how services run (when there is no compose file), and which
  knowledge sections keel writes (tick several). The defaults are pre-selected.
- **Setup plan**: the commands keel will use, before it writes `.keel/config.yml`.
- **A rung keeps failing**: **fix**, **exclude** it, or **accept** it. One setup-doctor looks at all failing rungs and
  first looks for a cause they share; its next round continues the same session.
  <!-- 0.18.21: the init doctor fix -->
- **Audit now**: start a bug hunt, or skip.

### knowledge-refresh

```
 one librarian per section ─ knowledge check ─ commit
```

- No gate. The check accepts a citation like `.../owner/Pet.java:46`; real problems go back to the writer.

### plugin

```
 spec ─◆ ─ keel-plugin new ─ per criterion: red ─ green ─ review ─◆ ─ keel-plugin lint ─ the plugin's tests ─◆ review
```

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#flows-in-detail) · [All pages](Home)
