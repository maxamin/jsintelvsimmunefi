# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bridge.wepiggy.com | 260 | critical | critical 2, high 1, medium 2 | 0 | 0 |

## bridge.wepiggy.com — risk 260 (critical)

- Score: findings 260 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] taint_to_sink: `loca...ne 1 (len 42)`
  - [high] taint_to_sink: `loca...ne 1 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 38)`

