# Several project folders

`keel2 start <folder>` gives keel one folder. To add projects from other places, name them, several at once:

```bash
keel2 add ~/Projects/api ~/Work/web ~/Projects/clients   # each a git repo, or a folder of git repos
keel2 folders                                            # the main folder and the added ones
keel2 remove ~/Work/web                                  # off the list; keel keeps its history
```

The list is kept per keel in `~/.config/keel2/<KEEL_NAME>.folders`. If keel runs, `add` and `remove` restart it once
(they ask first when agents are working). Each added folder is mounted at the **same path** as on your computer, and
every git repo in it becomes a project (a folder of repos: each repo directly inside it). More repos later? All
projects › Add projects lets you pick them. A folder that no longer exists is skipped (`keel2 folders` marks it).

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#several-project-folders) · [All pages](Home)
