# Where keel keeps its files (layouts)

keel reads keel v1's `layout:` from `.keel/config.yml`: `repo` (specs in `docs/specs` or `specs`, `docs/knowledge`,
`docs/adr`, `docs/RUNNING.md`, committed with your code), `keel` (all of it in `.keel/`, which keel hides from git in
`.git/info/exclude`) or `external` (`.keel` is a link to a folder outside the repo; add that folder too:
`keel2 add <folder>`). A new project gets `keel`. A project that has keel files in `docs/` keeps them there. A project
with both `.keel/specs` and `docs/specs` shows both in the Wiki and in Code › keel files. KeelBot's exported chats go to
`.keel/chats/`.

keel keeps every version of these files in its own database, because `.keel/` is not in git: each Wiki page of a
spec, a knowledge section or a decision has a **History** (who changed it, in which step, a diff, Restore), Code ›
keel files shows a file that went missing with a **Restore** button, and the Flow page lists what keel applied
(branch, commits, files).

In the **Wiki** (0.17.3) every menu section (Specs, Knowledge base, Workflows, Runbook, Decisions) opens and closes
with its ▾/▸ title; a closed one shows how many pages it has, keel remembers your choice per project in this browser,
and the section of the page you read stays open (on a phone, the same in the Page dropdown). Each spec has a pill:
**built**, **in progress**, **stopped** or **not built**. A spec's page shows its **Build status**: the flow that built
it (a link), the flow that builds it now (its phase, the gate it waits at, **Open the flow**), **Resume** for a stopped
flow (only the last stopped flow can be resumed; otherwise it says why), and **Start a flow from this spec** (the
feature flow, started from this spec and its criteria, with the estimate first). keel knows this from the flows that
wrote the spec (its History) and the flows started from it.

<!-- 0.18.21: the wiki page layout -->

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#where-keel-keeps-its-files-layouts) · [All pages](Home)
