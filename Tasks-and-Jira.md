# Tasks and Jira

**Tasks** is a board of your work: your own tasks, or the tickets of a Jira board or query (Connections › Jira, per
project: Jira Cloud with email + API token, or Server / Data Center with a personal access token).

Press **Start** on a task and keel runs a flow for it (bug → fix, story → feature, task → change). It moves the Jira
ticket to In progress, to In review when the PR opens (and asks the reviewers on GitHub and in Jira), and to Testing
(PP) when the PR is approved. Then the Inbox asks you to confirm PP testing and the release. When keel cannot reach
Jira, the Inbox asks you to move the real ticket by hand. Without Jira, tasks stay in keel with their history.
Details: [CONTRACT.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/CONTRACT.md), "v0.5.0: tasks and Jira".

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#tasks-and-jira) · [All pages](Home)
