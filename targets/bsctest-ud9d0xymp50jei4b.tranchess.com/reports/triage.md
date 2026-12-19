# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bsctest-ud9d0xymp50jei4b.tranchess.com | 1579 | critical | critical 5, high 3, medium 89, low 23 | 0 | 0 |

## bsctest-ud9d0xymp50jei4b.tranchess.com — risk 1579 (critical)

- Score: findings 1579 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 117 (len 20)`
  - [critical] dangerous_eval: `Func... 137 (len 20)`
  - [critical] dangerous_eval: `eval... 146 (len 16)`
  - [critical] dangerous_eval: `Func... 262 (len 20)`
  - [critical] dangerous_eval: `Func... 269 (len 20)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...vcj2 (len 34)`
  - [high] taint_to_sink: `loca...e 37 (len 44)`
  - [medium] postmessage_missing_origin: `wind... 262 (len 65)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`

