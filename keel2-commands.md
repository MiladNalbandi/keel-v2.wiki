# keel2 commands

`keel2` starts and manages keel. `keel2 help` lists everything.

| Command | What it does |
|---|---|
| `keel2` | in a terminal while keel runs: keel TUI; otherwise the help (`KEEL_TUI_DEFAULT=0`: always the help) |
| `keel2 start [folder]` | start keel for a project (default: this folder) and open the browser |
| `keel2 start --docker [dir]` | the same, and the project's tests may use your Docker (Testcontainers, compose) |
| `keel2 start --native [dir]` | keel on this computer without Docker (see [Native mode](Native-mode-no-Docker)) |
| `keel2 start --core` · `--safe` · `--with-keel-v1 <checkout>` | core only · only the image's plugins · also keel v1's MCP server |
| `keel2 stop` · `restart` | stop keel / start it again with the same project, options and image (they ask when agents work; `--force` does not) |
| `keel2 add <folder…>` · `remove <folder…>` · `folders` | more project folders (see [Several project folders](Several-project-folders)) |
| `keel2 status` | is keel running, for which project, on which port, which edition |
| `keel2 tui` | keel TUI (see [keel TUI](keel-TUI-keel2-tui)) |
| `keel2 open [--print]` | the dashboard, signed in |
| `keel2 auth key` · `auth reset` | print the sign-in key · make a new one |
| `keel2 logs` | follow keel's log |
| `keel2 doctor` | check Docker, the port, the image and the project, and say how to fix problems |
| `keel2 update [--rollback]` | the newest image (native: release) and a restart; `--rollback` goes back one version (native) |
| `keel2 token <tool>` · `tokens` | save a login or key · list them (hints only) |
| `keel2 backup [file]` · `restore <file>` | keel's data to a .tgz file and back |
| `keel2 sql` | open keel's SQLite database |
| `keel2 mcp [--write\|--admin]` | keel's MCP server (see [MCP](Use-keel-from-Claude-Code-or-Claude-Desktop-MCP)) |
| `keel2 plugins list\|install\|remove\|search\|update\|rollback\|safe` | manage plugins from the terminal |
| `keel2 uninstall [--all]` | remove the container (`--all`: also keel's data, after you confirm) |
| `keel2 version` | keel2's version and the image |

Settings (environment): `PORT` (default 8080; a busy port moves to the next free one), `KEEL_NAME`, `KEEL_VOLUME`,
`KEEL_IMAGE`, `KEEL_OPEN=0` (no browser), `KEEL_DOCKER=1`, `KEEL_PLUGINS=on|image|off`. Get a new `keel2` script with
`curl -fsSL https://raw.githubusercontent.com/MiladNalbandi/keel-v2/main/install.sh | bash`.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#keel2-commands) · [All pages](Home)
