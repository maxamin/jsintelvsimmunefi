# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.silo.finance | 2257 | critical | critical 8, medium 139, low 21 | 1 | 0 |

## app.silo.finance — risk 2257 (critical)

- Score: findings 2253 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 4 (len 18)`
  - [critical] dangerous_eval: `eval...ne 6 (len 14)`
  - [critical] dangerous_eval: `Func...ne 4 (len 18)`
  - [critical] dangerous_eval: `eval...ne 6 (len 14)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
- Sensitive endpoints: `/api/user`

