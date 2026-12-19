# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.marsecosystem.com | 312 | critical | critical 1, high 4, medium 3, low 6 | 1 | 0 |

## app.marsecosystem.com — risk 312 (critical)

- Score: findings 308 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...0tLS (len 34)`
  - [high] hardcoded_secret: `[../...ureL (len 60)`
  - [high] hardcoded_secret: `[ass...0tLS (len 68)`
  - [medium] postmessage_missing_origin: `wind...ne 2 (len 63)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] reflected_param_candidate: `para...RVKV (len 70)`
  - [low] hardcoded_secret: `high...s"]} (len 32)`
- Sensitive endpoints: `/internal`

