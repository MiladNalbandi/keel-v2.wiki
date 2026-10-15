# Problems

Run `keel2 doctor` first. The most common ones:

| You see | Do this |
|---|---|
| "Docker is not running" | start Docker Desktop (keel2 starts it on a Mac) |
| "not a git repository" | say yes when keel2 offers `git init` |
| port 8080 is busy | nothing: keel2 uses the next free port and tells you |
| an agent "is not logged in" | Connections › Set up login |
| your tests start containers | `keel2 start --docker <folder>` |

All commands: `keel2 help` (logs, tokens, backup, restore, uninstall …).

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#problems) · [All pages](Home)
