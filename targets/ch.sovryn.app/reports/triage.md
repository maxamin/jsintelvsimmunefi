# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | ch.sovryn.app | 568 | critical | critical 2, high 7, medium 7, low 6 | 0 | 0 |

## ch.sovryn.app — risk 568 (critical)

- Score: findings 568 + endpoints 0 + exposure 0
- Top findings:
  - [critical] taint_to_sink: `loca...ne 2 (len 42)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `aws-...V213 (len 34)`
  - [high] hardcoded_secret: `aws-...ZDB0 (len 34)`
  - [high] hardcoded_secret: `aws-...T05D (len 34)`
  - [high] hardcoded_secret: `aws-...u8io (len 34)`
  - [high] hardcoded_secret: `aws-...tnwK (len 34)`
  - [high] hardcoded_secret: `aws-...vLZu (len 34)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`

