# Use keel from Claude Code or Claude Desktop (MCP)

keel has an MCP server with three levels; each includes the one below:

| level | how | adds |
|---|---|---|
| read (default) | `keel2 mcp` | status, timeline, next step, phase rules, dashboard links, flows, Inbox, live agents, budget, specs (with history), knowledge, search, read a file, engine actions, keel's rules, workflows, agents (one agent's steps live), KeelBot's chats and changes, diagrams in ASCII (`keel_diagram`), skills, stacks, the formats and checks that save nothing (`keel_format`, `keel_workflow_check`, `keel_rule_check`, `keel_stack_check`), the marketplace search, the Database, Git and CI/CD read tools |
| write | `keel2 mcp --write` | decide or send back a gate, answer the Inbox (several answers, a choice and a reason), start, stop and resume flows, set a run mode, start an agent, ask KeelBot (`keel_keelbot_ask`, also `mode=edit`) and keep or undo its changes, create workflows, rule packs, agents, skills and stacks, attach skills, set an agent's model and effort, restore a spec, git / PR / CI / database writes, Code Review comments and submits |
| admin | `keel2 mcp --admin` | delete flows, add and remove projects, change workflows, install and change rules |

```bash
keel2 mcp --print-config                                 # the Claude Code line and Claude Desktop JSON per level
claude mcp add keel-v2 -- "$(command -v keel2)" mcp --write
```

Pushes, database changes, deletes, stops and saves ask you first in the client; a client that cannot ask is refused
unless you add `--yes`. `--allow keel_status,keel_approve_gate` keeps only those tools. `keel_answer(ask_person=true)`
asks you through the client's own form when it has one. Everything the client changes shows on the flow's timeline as
"via MCP · <client>: <tool>". keel's own agents always get the read level.

| keel v1 MCP | keel v2 MCP |
|---|---|
| keel_status, keel_projects, keel_timeline, keel_next, keel_explain | the same names |
| keel_dashboard (flow, map, er) | keel_dashboard (flow, map, er) |
| — | keel_flows, keel_inbox, keel_live, keel_budget, keel_specs, keel_knowledge, keel_search, keel_read_file, keel_actions (read); write and admin tools (v1 has none) |

keel v1 is a separate project; its MCP server can be added like any other: `keel2 start --with-keel-v1 <keel
checkout>`, then turn on "keel v1 (optional)" in Tools.

**xal**: `clients/xal/` is a keel plugin for [xal](https://github.com/xal-sh/xal), a terminal coding harness, with
`/keel:status`, `/keel:flow`, `/keel:approve`, `/keel:watch`, `/keel:diagram` and more (it signs in with `keel2 auth key`).

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#use-keel-from-claude-code-or-claude-desktop-mcp) · [All pages](Home)
