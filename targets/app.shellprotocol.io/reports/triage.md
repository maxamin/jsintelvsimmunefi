# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.shellprotocol.io | 333 | critical | critical 1, high 3, medium 6, low 11 | 5 | 0 |

## app.shellprotocol.io — risk 333 (critical)

- Score: findings 313 + endpoints 20 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `[web...ureL (len 120)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna... 172 (len 37)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] taint_to_sink: `loca...ne 2 (len 45)`
  - [medium] taint_to_sink: `loca... 172 (len 41)`
  - [medium] taint_to_sink: `loca...ne 2 (len 37)`
- Sensitive endpoints: `/accountant-bg.9221a3b7a02e080a491fc5fb2b0d919d.png`, `/accountant.4dc016546f11018f8421e7db1283a7d5.png`, `/accounts/utils/parseAccount.js`, `/users/123`, `/users/456`

