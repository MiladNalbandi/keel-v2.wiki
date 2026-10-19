# Native mode (no Docker)

```bash
keel2 start --native ~/Projects/shop        # Java 21, uv and git on this computer; Node 20+ for the agent CLIs
```

keel runs on your computer instead of in a container: the engine and the api start from `~/.keel2/<KEEL_NAME>/`
(the release is downloaded and checked once; `keel2 update` gets the next one, `keel2 update --rollback` goes back).
Every other command works the same: `status`, `stop`, `logs`, `doctor`, `mcp`, `tui`, `add`, `backup` … (keel TUI uses
this computer's Node 20+).

**Agents run as you**: they can read what you can (your SSH keys, other projects, your network). In Docker they only
see the project folders. Docker stays the default; use native mode only on a computer and projects you trust. keel
gives the agent CLIs a home of their own under its data folder, so your own `~/.claude`, `~/.codex` and
`~/.copilot` are never touched.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#native-mode-no-docker) · [All pages](Home)
