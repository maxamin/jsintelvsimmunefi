# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.benqi.fi | 1127 | critical | critical 2, high 2, medium 84, low 1 | 1 | 0 |

## app.benqi.fi — risk 1127 (critical)

- Score: findings 1123 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 3 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...jQLF (len 34)`
  - [high] hardcoded_secret: `aws-...aFt1 (len 34)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
- Sensitive endpoints: `/_next/static/chunks/82564270c2fababc.js`

