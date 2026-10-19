# Several project folders

`keel2 start <folder>` gives keel one folder. To add projects from other places, name them, several at once:

```bash
keel2 add ~/Projects/api ~/Work/web ~/Projects/clients   # each a git repo, or a folder of git repos
keel2 folders                                            # the main folder and the added ones
keel2 remove ~/Work/web                                  # off the list; keel keeps its history
```

The list is kept per keel in `~/.config/keel2/<KEEL_NAME>.folders`. If keel runs, `add` and `remove` restart it once
(they ask first when agents are working), with the image keel runs now (only `keel2 update` takes a new one). Each
added folder is mounted at the **same path** as on your computer, and every git repo in it becomes a project (a folder
of repos: each repo directly inside it). More repos later? All projects › Add projects lets you pick them. A folder
that no longer exists is skipped (`keel2 folders` marks it).

**A second keel** (`KEEL_NAME=keel-lab PORT=8097 ./keel2 start …`) gets its own data: the volume is `<KEEL_NAME>-data` (`keel-data` only for the default `keel-v2`; `KEEL_VOLUME` sets another). keel2 refuses to start a keel, restore a backup or delete data on a volume another running keel uses: two keels on one volume would write one database at the same time.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#several-project-folders) · [All pages](Home)
