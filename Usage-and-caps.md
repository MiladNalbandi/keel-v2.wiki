# Usage and caps

keel counts every agent call: tokens, money, model and effort. **Budget** shows today, this month, per flow and per
agent, and the caps. The bar on top of every page shows each provider's fullest window. keel TUI's top line shows the
tokens and money of today and this month; `/budget` and `keel_budget` show the rest.

- **Real numbers**: failed, cancelled and out-of-turns calls count too. A long step counts while it runs (Claude Code
  and opencode report tokens as they go). A resumed Claude session is counted once.
- **Plan usage**: for each provider that is set up, what its plan says is used and what remains (5 hours, week,
  month), with where the number came from and how old it is. The Claude card shows the live weekly number. Before a
  subscription agent, keel warns at 80% of a plan window and pauses at 95%.
- **Copilot** costs its premium requests × the model's multiplier × $0.04 (models included in the plan cost $0). Set
  your own multipliers and prices in `prices.json` in keel's data folder.

```
 Start a flow ─ keel's estimate ─ cap = high end + 30% (when above the Settings cap)
      │
      ▼
 the flow runs ─ tokens reach the cap ─◆ cap gate ─ approve ─ the cap goes up by at least half of what the flow used
                                                └ stop
```

- **Token cap per flow**: Settings (default 500,000 tokens). **When a flow reaches its cap**: pause (default), go on
  with a cheaper model, or stop. A flow started without a cap (MCP, keel TUI, the API, a KeelBot button) gets the
  estimate's high end plus 30%, and says so.
- **Your own caps** (Budget): per day, per flow, per step, and API spend per month. **Accounts**: tokens in the last 5
  hours for a Claude or Codex subscription, Copilot premium requests this month (300 by default), and USD spent on API
  keys this month (100 by default). 0 = not set.

---
From [docs/GUIDE.md](https://github.com/MiladNalbandi/keel-v2/blob/main/docs/GUIDE.md#usage-and-caps) · [All pages](Home)
