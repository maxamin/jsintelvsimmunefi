# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.baofinance.io | 833 | critical | critical 3, high 6, medium 28, low 3 | 1 | 0 |

## app.baofinance.io — risk 833 (critical)

- Score: findings 829 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [high] hardcoded_secret: `aws-...MQ18 (len 34)`
  - [high] hardcoded_secret: `aws-...SDYk (len 34)`
  - [high] hardcoded_secret: `aws-...MQ18 (len 34)`
  - [high] hardcoded_secret: `aws-...Dg4V (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 1 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/graphql`

