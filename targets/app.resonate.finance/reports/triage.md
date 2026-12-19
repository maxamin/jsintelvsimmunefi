# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.resonate.finance | 1381 | critical | critical 1, high 5, medium 105, low 9 | 1 | 0 |

## app.resonate.finance — risk 1381 (critical)

- Score: findings 1377 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 334 (len 20)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...4yNz (len 34)`
  - [high] hardcoded_secret: `aws-...2VIq (len 34)`
  - [high] hardcoded_secret: `aws-...8iD2 (len 34)`
  - [high] hardcoded_secret: `aws-...41MD (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...e 11 (len 36)`
- Sensitive endpoints: `/icons/Blank_Token.svg`

