# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.bean.money | 1672 | critical | critical 7, high 1, medium 84, low 24 | 5 | 0 |

## app.bean.money — risk 1672 (critical)

- Score: findings 1652 + endpoints 20 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 534 (len 20)`
  - [critical] dangerous_eval: `Func... 635 (len 20)`
  - [critical] dangerous_eval: `Func... 642 (len 20)`
  - [critical] dangerous_eval: `eval...1204 (len 17)`
  - [critical] dangerous_eval: `eval...1228 (len 17)`
  - [critical] dangerous_eval: `Func...1235 (len 21)`
  - [critical] dangerous_eval: `Func...1276 (len 21)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] taint_to_sink: `loca... 103 (len 41)`
  - [medium] taint_to_sink: `loca...1247 (len 42)`
- Sensitive endpoints: `/graphql`, `/v1/config`, `/v1/session`, `/v1/session/challenge`, `/v1/session/verify`

