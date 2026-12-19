# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bitocracy-guardian.sovryn.app | 492 | critical | critical 1, high 7, medium 6, low 16 | 1 | 0 |

## bitocracy-guardian.sovryn.app — risk 492 (critical)

- Score: findings 488 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...Qcd+ (len 34)`
  - [high] hardcoded_secret: `aws-...ujOq (len 34)`
  - [high] hardcoded_secret: `aws-...RET1 (len 34)`
  - [high] hardcoded_secret: `aws-...zDJA (len 34)`
  - [high] hardcoded_secret: `aws-...DZfd (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] postmessage_missing_origin: `wind...ne 2 (len 63)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
- Sensitive endpoints: `/graphql`

