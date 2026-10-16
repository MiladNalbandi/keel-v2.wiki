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

**Control › Plugins** has three tabs:

- **Installed:** every plugin with its version and an On switch. Turning a plugin on or off restarts keel (about 30 s).
  A plugin that others need goes off together with them, and one that needs others turns them on. Database, Git,
  CI/CD and Code Review also have a **This project** switch: they are on only for the projects you choose.
- **Marketplace:** plugins you can add, with who made them, what they may do ("Runs code in keel"), and what they
  need. keel checks each package's signature before it installs. The public marketplace opens soon; until then it
  shows the plugins of the catalogs you add.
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

Make your own plugin: [docs/plugins/17-publish-your-plugin.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/plugins/17-publish-your-plugin.md). How it all works:
[docs/plugins/README.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/plugins/README.md).

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#plugins-and-the-marketplace) · [All pages](Home)
