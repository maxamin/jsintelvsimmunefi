# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bitocracy.test.sovryn.app | 599 | critical | critical 2, high 7, medium 7, low 15 | 1 | 0 |

## bitocracy.test.sovryn.app — risk 599 (critical)

- Score: findings 595 + endpoints 4 + exposure 0
- Top findings:
  - [critical] taint_to_sink: `loca...ne 2 (len 42)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `aws-...V213 (len 34)`
  - [high] hardcoded_secret: `aws-...ZDB0 (len 34)`
  - [high] hardcoded_secret: `aws-...T05D (len 34)`
  - [high] hardcoded_secret: `aws-...tnwK (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...tf+p (len 34)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
- Sensitive endpoints: `/graphql`

