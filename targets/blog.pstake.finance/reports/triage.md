# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | blog.pstake.finance | 5007 | critical | critical 1, medium 55, low 1451 | 1 | 0 |

## blog.pstake.finance — risk 5007 (critical)

- Score: findings 5003 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 6 (len 35)`
  - [medium] prototype_pollution: `dyna...e 20 (len 36)`
  - [medium] prototype_pollution: `dyna...e 23 (len 36)`
  - [medium] prototype_pollution: `dyna...e 26 (len 36)`
  - [medium] prototype_pollution: `dyna...e 29 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/admin-ajax.php`

