# Plugins: Database, Git and CI/CD

Turn them on in **Control › Plugins**: in **Installed**, the plugin's **This project** switch (or **For every
project**); its own page lists every project with its switch. Nothing new to learn: they add to the
pages you use.

- **Database**: add the project's database in **Connections › Databases** (keel suggests what docker compose,
  `.env.example` or Spring's config name; the password is saved encrypted). Then:
  - ask KeelBot data questions ("which players have no score?") — it reads the schema, runs one read-only query and
    shows the rows; `/sql` does it directly;
  - **Map › Database (ER) › Query**: click a table for its first rows, or write SQL;
  - workflows get `db:query`, `db:check` (a data check: `expect: none`), `db:change` and `db:migrate` blocks — a
    workflow of code steps only checks your data with no model and no tokens.
  A change of data (INSERT, UPDATE, DELETE) runs only on a **local** or **test** database: keel counts the rows first,
  then you press **Run it**. Staging and prod are read only for everyone. Schema changes belong in your migrations.
- **Git**: add a token in **Connections › GitHub**. Then **Code › Source control** shows the branch against its
  remote and main, **Push**, **Update from main**, **Switch branch**, **New branch**, a commit box, and the pull
  request with its CI checks and review comments (**Ask KeelBot to address the comments**). KeelBot reads git and the
  PR (`/commit`, `/pr`, `/sync`, `/branch` draft the next step) and gives buttons; workflows get `git:sync`,
  `git:push`, `git:pr`, `git:pr-checks` (wait for CI), `git:branch` and `git:cleanup`. keel never force-pushes and never
  pushes to main.
  Under **Branches**, click a branch (for example `feat/test`) to open it as a tab: the files it changed since it left
  main (click one for its diff), its commits that main does not have, **Switch to feat/test**, and **Ask KeelBot to
  review it**. Switching keeps your uncommitted work; git stops when a change would be lost.
- **Database tool (Code page)**: with the Database plugin on, the Code page gets a **Database** activity, like the
  database window of an IntelliJ IDE: every connection as a tree of tables and columns (keys, types, foreign keys).
  Click a table for its data (and its structure); press the console icon on a connection for a query console
  (⌘↵ runs the statement under the cursor). Several connections side by side: a local, a test and a read-only prod.
- **CI/CD**: keel watches the pipelines on GitHub Actions (with the GitHub token) and tells you when one fails.
  **Run › Jobs › Pipelines** shows the runs; open a failed one for its failed jobs and the end of the log, then
  **Fix it** (the ci-fix flow: read the failure, fix, commit, push, wait for CI), **Run the failed jobs again**, or
  **Ask KeelBot why** (`/ci`). **Settings › When CI fails**: tell me, start the fix flow by itself, or nothing.
- **Claude Code**: `keel2 mcp` adds the read tools (`keel_db_query`, `keel_git_status`, `keel_ci_failure` …);
  `keel2 mcp --write` also the acting ones, and each waits for your **Allow** in keel's Inbox.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#plugins-database-git-and-cicd) · [All pages](Home)
