# Inbox and run modes

**Inbox** lists everything that waits for you in every project: gates, the explorer's questions, a check that keeps
failing, a budget pause, a new dependency. Answer it there or open its flow.

Each flow has a run mode. Pick it in *Start a flow* (the default is in Settings), and change it on the Flow page while
the flow runs.

| Run mode | keel decides by itself |
|---|---|
| **manual** (default) | nothing: it stops at every gate |
| **important** | a criterion's gate, when its checks pass and its review is clean |
| **auto** | every gate it can decide (plain approve, the default choice, the recommended answers); each is logged and listed in the final review and the PR body; it never opens a PR |
| **readonly** | nothing; agents cannot edit, write or commit anything |

In every mode keel still stops for the token cap, a new dependency, a secret in a commit, a check that keeps failing,
and anything only you can answer. It never pushes.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#inbox-and-run-modes) · [All pages](Home)
