# Folders in the container

| Folder | What |
|---|---|
| `/workspace` | your project (one git repo, or a folder of repos); its real path with `--docker` |
| the same path as on your computer | each folder added with `keel2 add`, and a worktree's repository git folder |
| `/data` | keel's database, flow checkpoints, encrypted logins, `prices.json` |
| `/opt/keel-v2/content` | keel v2's agents, skills, stacks, packs, templates and workflows |
| `/opt/keel-v2/cli` | keel TUI (`keel-tui.mjs`) |
| `/opt/keel-v1-optional` | only with `--with-keel-v1`: that keel v1 checkout, read-only, for its MCP server |

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#folders-in-the-container) · [All pages](Home)
