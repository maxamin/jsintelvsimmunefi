# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app-stage.sommelier.finance | 1620 | critical | critical 6, high 11, medium 52, low 20 | 0 | 0 |

## app-stage.sommelier.finance — risk 1620 (critical)

- Score: findings 1620 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 23 (len 19)`
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [critical] dangerous_eval: `Func...e 15 (len 19)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...iAhB (len 34)`
  - [high] hardcoded_secret: `aws-...QgA3 (len 34)`
  - [high] hardcoded_secret: `aws-...hYan (len 34)`
  - [high] hardcoded_secret: `aws-...QXxx (len 34)`

