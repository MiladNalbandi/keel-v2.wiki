# How a flow works

```
 you: "show each player's rank"
   │
   ▼
 spec ─◆─ red ─ green ─◆─ … (one loop per criterion) … ─ review ─◆─ done
        │     │       │                                          │
        │     │       └ you approve each criterion               └ you approve the end
        │     └ an agent writes the smallest code that passes; keel commits it
        └ you approve the criteria; an agent writes a failing test, keel checks it fails, then commits it
```

- The flow is a [LangGraph](https://github.com/langchain-ai/langgraph) graph; the agents are LangChain or CLI agents.
- keel runs the tests and makes the commits itself, on its own branch (`feat/…`). It never pushes, and it never
  commits files you changed yourself.
- keel's commits are by you, and end with `Co-Authored-By: KeelBot <keel.dev.bot@gmail.com>`, so GitHub shows both.
  Settings › Git: **KeelBot as co-author** (on by default) and **Commit author** (`Name <email>`; empty: the
  project's git name — in Docker there is none, so set it there, or the commits are by KeelBot alone).
- Every step, file change, command and token is visible: **Live agents**, **Jobs**, **Budget**.
- **Several flows at once**: while a flow runs in the project folder, the next one runs in a worktree of its own
  (a copy of the project on its own branch, under `.keel/worktrees/`), so neither touches the other's files. Press
  **Start** on three tasks, or **Start another flow** on the Flow page. The Flow page then shows a board: each flow,
  the files two flows both change, the branches that will not merge cleanly, and an order to merge them in. The
  Inbox groups their gates by flow. On top of the Flow page, a tab for each flow that runs or waits switches between
  them, and **History** lists every flow of the project (all, or one workflow's); **Open** shows any of them with all
  its details.
- When something needs you, keel plays a sound, shows a pop-up and its mascot jumps.
- keel v2 has its own guard, rules, agents, skills and MCP server. [keel v1](https://github.com/MiladNalbandi/keel) is a
  separate project and is not in the image.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#how-a-flow-works) · [All pages](Home)
