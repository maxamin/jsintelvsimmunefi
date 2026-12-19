# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | checkout.zksync.io | 667 | critical | critical 3, high 3, medium 22, low 9 | 0 | 0 |

## checkout.zksync.io — risk 667 (critical)

- Score: findings 667 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...AgNA (len 34)`
  - [high] hardcoded_secret: `aws-...ACAR (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] hardcoded_secret: `face...AAD7 (len 34)`
  - [medium] hardcoded_secret: `face...AAAB (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] postmessage_missing_origin: `wind...ne 1 (len 63)`

