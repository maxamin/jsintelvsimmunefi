# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | admin.sovryn.app | 853 | critical | critical 2, high 15, medium 5, low 1 | 0 | 0 |

## admin.sovryn.app — risk 853 (critical)

- Score: findings 853 + endpoints 0 + exposure 0
- Top findings:
  - [critical] taint_to_sink: `loca...ne 2 (len 42)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `aws-...rhcK (len 34)`
  - [high] hardcoded_secret: `aws-...ItBQ (len 34)`
  - [high] hardcoded_secret: `aws-...NDNy (len 34)`
  - [high] hardcoded_secret: `aws-...GgIY (len 34)`
  - [high] hardcoded_secret: `aws-...Iasy (len 34)`
  - [high] hardcoded_secret: `aws-...gjXQ (len 34)`
  - [high] hardcoded_secret: `aws-...2BQZ (len 34)`

