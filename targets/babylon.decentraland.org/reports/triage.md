# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | babylon.decentraland.org | 5430 | critical | critical 3, high 6, medium 489 | 0 | 0 |

## babylon.decentraland.org — risk 5430 (critical)

- Score: findings 5430 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...3777 (len 21)`
  - [critical] dangerous_eval: `eval...6335 (len 18)`
  - [critical] taint_to_sink: `prom...3777 (len 31)`
  - [high] hardcoded_secret: `aws-...hYWF (len 34)`
  - [high] hardcoded_secret: `aws-...v41S (len 34)`
  - [high] taint_to_sink: `prom...9543 (len 32)`
  - [high] taint_to_sink: `prom...5249 (len 33)`
  - [high] taint_to_sink: `prom...5250 (len 33)`
  - [high] taint_to_sink: `prom...6332 (len 33)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`

