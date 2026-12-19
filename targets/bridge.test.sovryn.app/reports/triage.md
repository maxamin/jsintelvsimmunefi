# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bridge.test.sovryn.app | 620 | critical | critical 2, high 8, medium 7, low 10 | 0 | 0 |

## bridge.test.sovryn.app — risk 620 (critical)

- Score: findings 620 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] taint_to_sink: `loca...ne 2 (len 42)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...tf+p (len 34)`
  - [high] hardcoded_secret: `aws-...V213 (len 34)`
  - [high] hardcoded_secret: `aws-...ZDB0 (len 34)`
  - [high] hardcoded_secret: `aws-...T05D (len 34)`
  - [high] hardcoded_secret: `aws-...u8io (len 34)`
  - [high] hardcoded_secret: `aws-...tnwK (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`

