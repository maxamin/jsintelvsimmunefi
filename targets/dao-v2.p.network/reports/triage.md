# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | dao-v2.p.network | 53 | high | high 1, low 3 | 1 | 0 |

## dao-v2.p.network — risk 53 (high)

- Score: findings 49 + endpoints 4 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...ne 2 (len 18)`
  - [low] hardcoded_secret: `md5_...5213 (len 32)`
  - [low] hardcoded_secret: `sha2...0122 (len 35)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
- Sensitive endpoints: `/v1/register/notifications`

