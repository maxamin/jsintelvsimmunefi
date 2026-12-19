# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.nodle.com | 194 | critical | critical 1, medium 9 | 1 | 0 |

## app.nodle.com — risk 194 (critical)

- Score: findings 190 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 5 (len 35)`
  - [medium] prototype_pollution: `dyna...e 13 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/_next/static/chunks/polyfills-78c92fac7aa8fdd8.js`

