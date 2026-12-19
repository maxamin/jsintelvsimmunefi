# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | client.nodle.com | 668 | critical | critical 2, high 2, medium 38 | 2 | 0 |

## client.nodle.com — risk 668 (critical)

- Score: findings 660 + endpoints 8 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [high] hardcoded_secret: `aws-...jQLF (len 34)`
  - [high] hardcoded_secret: `aws-...aFt1 (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
- Sensitive endpoints: `/v1/address/{address}/tokens`, `/v1/mesh-connect/linktoken`

