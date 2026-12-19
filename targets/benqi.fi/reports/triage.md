# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 2
- Hosts with a critical/high finding: 2

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.benqi.fi | 1237 | critical | critical 2, high 2, medium 95, low 1 | 1 | 0 |
| 2 | benqi.fi | 126 | critical | critical 1, medium 2, low 2 | 0 | 0 |

## app.benqi.fi — risk 1237 (critical)

- Score: findings 1233 + endpoints 4 + exposure 0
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

## benqi.fi — risk 126 (critical)

- Score: findings 126 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [medium] hardcoded_secret: `inst...gMSA (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] hardcoded_secret: `high...n\n} (len 32)`
  - [low] hardcoded_secret: `high...n\n} (len 32)`

