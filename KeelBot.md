# KeelBot

Open the Code page and press **⌘I** (or the KeelBot button at the bottom of the left bar), or open **KeelBot** in the
menu. Ask about the project in plain words. KeelBot reads the code, the knowledge pages, the map and the code graph,
and every answer links to the lines (`file:line` opens the editor there).

KeelBot also knows keel itself: the workflows this project can run and its flows. It gives you buttons; nothing
starts or is saved until you press one.

- **Which workflow?** Ask "how do I add a weekly report page?": KeelBot names the workflow that fits and why, and
  gives a **Start the flow** button with a title (you can change it) and the request every agent gets.
- **About a running flow**: "why does Euro prices wait?", "how far is the fix?", "what did it cost?".
- **A workflow of your own**: "make a workflow that runs the linters and the tests, then stops for a look". KeelBot
  writes it with only the steps the task needs (code steps only when no model is needed); keel checks it on the spot
  and shows what it runs. **Save the workflow** (into a folder if you like), or **Ask KeelBot to fix it** when the
  check finds a problem.

- **More room**: hide keel's menu with ‹ next to the bell (or ⌘\; ☰ brings it back); drag KeelBot's left edge to make it wider; **Focus** (in
  the status bar at the bottom, or ⇧⌘\) hides everything but the code; ⤢ in the panel (or **KeelBot** in the menu)
  opens KeelBot alone on its own page, where a `file:line` link opens the Code page at that line. The status bar also
  shows the code graph index and **↻ Rebuild**.
- **Point at things**: select lines and press **Ask** (or ⌘I); type `@` for a file, a symbol or a criterion of the
  running flow; the open file always goes along.
- **Commands**: type `/` — `/explain`, `/where`, `/review`, `/plan`, `/gate` (what the waiting gate asks), `/test`. A
  project can add its own in `.keel/plugins/<name>/plugin.yml` (see `plugins/keelbot/content/plugins/core/plugin.yml`).
- **Ask mode changes nothing**: no edit, no new file, no command that changes files or git, whatever the model.
- **Fix mode** (while a flow waits at a gate): switch to **Fix** and tell KeelBot what to change. It works inside the
  rules of the flow's phase. A command that changes something waits for your OK in the panel or the Inbox (**Allow
  once**, **Always**, **Deny**). The panel lists every changed file with its diff and **Undo**. **Done** runs the tests
  and lets keel commit only those files; if the tests fail, one click hands the failure back to KeelBot.
- **Side sessions** (any time): switch to **Side** to try an idea in KeelBot's own copy of the project (a git
  worktree on its own branch). Nothing touches your project folder or a running flow. **Keep** runs the tests and
  commits on that branch. Then **Make a task**, **Start a flow on the branch** (a change flow writes the tests for it),
  or **Throw away**.
- **Costs**: each answer shows its tokens and time; the budget bar counts them. Claude and Codex continue their own
  session, so a follow-up question is cheap (the context stays cached).
- The model is the `helper` agent's (Agents page); change it for one chat in the panel.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#keelbot) · [All pages](Home)
