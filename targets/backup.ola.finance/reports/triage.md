# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | backup.ola.finance | 397 | critical | critical 1, high 6, medium 5, low 1 | 1 | 0 |

## backup.ola.finance — risk 397 (critical)

- Score: findings 393 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...4yNz (len 34)`
  - [high] hardcoded_secret: `aws-...2VIq (len 34)`
  - [high] hardcoded_secret: `aws-...8iD2 (len 34)`
  - [high] hardcoded_secret: `aws-...4zMz (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] postmessage_missing_origin: `wind...ne 2 (len 63)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
- Sensitive endpoints: `/static/css/2.52fadc81.chunk.css`

