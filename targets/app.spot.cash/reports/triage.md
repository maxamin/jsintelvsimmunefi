# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.spot.cash | 1056 | critical | critical 2, high 1, medium 77, low 14 | 1 | 0 |

## app.spot.cash — risk 1056 (critical)

- Score: findings 1052 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...2268 (len 21)`
  - [critical] dangerous_eval: `Func...2375 (len 21)`
  - [high] hardcoded_secret: `aws-...jQLF (len 34)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...e 18 (len 36)`
  - [medium] prototype_pollution: `dyna...e 25 (len 36)`
  - [medium] prototype_pollution: `dyna...e 33 (len 36)`
  - [medium] prototype_pollution: `dyna...e 60 (len 36)`
  - [medium] prototype_pollution: `dyna...e 67 (len 36)`
- Sensitive endpoints: `/graphql`

