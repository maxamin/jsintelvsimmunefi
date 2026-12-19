# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bridge.q.org | 415 | critical | critical 1, high 6, medium 6, low 5 | 0 | 0 |

## bridge.q.org — risk 415 (critical)

- Score: findings 415 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...4yNz (len 34)`
  - [high] hardcoded_secret: `aws-...2VIq (len 34)`
  - [high] hardcoded_secret: `aws-...8iD2 (len 34)`
  - [high] hardcoded_secret: `aws-...41MD (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 39)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`

