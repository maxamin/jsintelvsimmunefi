# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.paribus.io | 1369 | critical | critical 2, high 2, medium 108, low 3 | 0 | 0 |

## app.paribus.io — risk 1369 (critical)

- Score: findings 1369 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 430 (len 20)`
  - [critical] dangerous_eval: `Func... 450 (len 20)`
  - [high] taint_to_sink: `loca...e 55 (len 44)`
  - [high] taint_to_sink: `loca... 483 (len 45)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] postmessage_missing_origin: `wind... 430 (len 65)`

