# Plugins and the Marketplace

From 0.17.0 keel is a small **core** with **plugins**. The core runs flows, workflows, agents, gates, the Inbox,
the budget and connections. Each other part is a plugin with its own version:

| Plugin | What it adds | Needs |
|---|---|---|
| **Code** | the Code page (the IDE) | |
| **Git**, **Code Review**, **Database**, **CI/CD** | their panels in Code, their workflow steps and agent tools | Code (CI/CD also Git) |
| **KeelBot** | the chat (⌘I) and its commands | |
| **Map**, **Graph**, **Wiki** | their pages | |
| **Tasks**, **Jira** | the task board and Jira tickets | Jira needs Tasks |
| **keel Product** (beta) | initiatives and teams | Tasks and Jira |

**Control › Plugins** has these tabs:

- **Installed:** every plugin with its version and an On switch. Turning a plugin on or off restarts keel (about 30 s).
  A plugin that others need goes off together with them, and one that needs others turns them on. Database, Git,
  CI/CD and Code Review also have a **This project** switch: they are on only for the projects you choose.
- **Marketplace:** things you can add, with who made them, what they may do ("Runs code in keel"), and what they
  need. keel checks each package's signature before it installs. The switch at the top finds **Plugins · Workflows ·
  Rules · Skills · Stacks**: preview (a workflow's steps, what a rule pack stops and in which phases), install, update
  and uninstall. **Publish** a workflow from Build › Workflows. The public marketplace opens soon; until then it shows
  the catalogs you add.
- **Skills** (0.18.6): know-how an agent reads before it works. **From keel** lists keel's own skills (in every
  project already): **Agents…** picks which agents load each. A catalog's skill opens with its whole text and keel's
  review (its size in tokens, its sections); **Install** asks which agents should load it; **Update** asks before it
  replaces a copy you changed; **Remove** takes it away. A skill only adds words to a prompt: keel's rules still decide
  what an agent may do. The same from keel TUI (`/skills`, `/skill attach <id> <agent…>`, `/skill install <name>`,
  `/create skill <what it should teach>`) and from MCP (`keel_skills`, `keel_skill_attach`, `keel_skill_market_install`,
  `keel_skill_create`); KeelBot gives a **Save the skill** card.
- **Stacks** (0.18.9): how a project builds and tests (its test layers, commands and tools). **From keel** lists
  keel's own stacks: they are used wherever they are detected, and a keel pack has **Install pack**. A catalog's stack
  opens with its YAML, every command it runs and keel's check against your project; **Install** saves it as
  `.keel/stacks/<name>.yml`; **Update** and **Remove** as for skills.
- **Sources and rules:** the catalogs keel reads (add one with its URL and public key), and, for plugin authors, a
  `.kplug` file from a path in `/data` (keel marks it **unsigned**).

Click a plugin to see its page: its parts (engine, api, web, content), permissions, versions and what it needs. For
Database, Git, CI/CD and Code Review it also shows what each adds (KeelBot tools, workflow blocks, commands) and a
**Projects** list with a switch per project.
Agents cannot install plugins; they can only **ask**, and you approve in the Inbox.

Start keel with fewer plugins:

| Command | What you get |
|---|---|
| `keel2 start` | keel with every plugin (the `:latest` image) |
| `keel2 start --core` | keel's core only (the `:core` image); add plugins in Control › Plugins |
| `keel2 start --safe` | only the plugins that came with keel, none you installed (when a plugin breaks keel) |

Make your own plugin: [docs/plugins/17-publish-your-plugin.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/plugins/17-publish-your-plugin.md), or let keel build it:
the **plugin** workflow writes its spec (you approve), scaffolds it with `keel-plugin new`, builds each criterion test
first, then runs `keel-plugin lint` and the plugin's tests (`scripts/plugin-check.sh`) and ends at a review gate. A
plugin can also add commands, panels and full-screen modes to keel TUI (`contributes.tui`; data only, no plugin code
runs in the terminal app). How it all works: [docs/plugins/README.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/plugins/README.md).

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#plugins-and-the-marketplace) · [All pages](Home)
