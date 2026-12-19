# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.superbots.finance | 1299 | critical | critical 5, high 7, medium 51, low 3 | 0 | 0 |

## app.superbots.finance — risk 1299 (critical)

- Score: findings 1299 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 31 (len 19)`
  - [critical] dangerous_eval: `Func... 172 (len 20)`
  - [critical] dangerous_eval: `Func... 179 (len 20)`
  - [critical] dangerous_eval: `Func... 184 (len 20)`
  - [critical] dangerous_eval: `Func... 208 (len 20)`
  - [high] taint_to_sink: `loca...e 31 (len 44)`
  - [high] taint_to_sink: `loca...e 93 (len 44)`
  - [high] taint_to_sink: `loca... 142 (len 45)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...4yNz (len 34)`

