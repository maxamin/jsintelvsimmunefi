# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | beanstalk-ui.netlify.app | 1672 | critical | critical 7, high 1, medium 84, low 24 | 5 | 0 |

## beanstalk-ui.netlify.app — risk 1672 (critical)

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
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
- Sensitive endpoints: `/graphql`, `/v1/config`, `/v1/session`, `/v1/session/challenge`, `/v1/session/verify`

