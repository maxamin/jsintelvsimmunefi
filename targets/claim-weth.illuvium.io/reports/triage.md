# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | claim-weth.illuvium.io | 523 | critical | critical 2, high 6, medium 4, low 1 | 23 | 0 |

## claim-weth.illuvium.io — risk 523 (critical)

- Score: findings 483 + endpoints 40 + exposure 0
- Top findings:
  - [critical] taint_to_sink: `loca...ne 2 (len 42)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `aws-...2NTe (len 34)`
  - [high] hardcoded_secret: `aws-...AwOA (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `[../...ureL (len 101)`
  - [high] hardcoded_secret: `[../...ureL (len 60)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
- Sensitive endpoints: `/account`, `/api?module=account&action=balance&address=`, `/api?module=account&action=txlist&address=`, `/authCipher`, `/internal`, `/internal/breakLoop`, `/internal/doLimit`, `/internal/doParallel`, `/internal/eachOfLimit`, `/internal/initialParams`, `/internal/map`, `/internal/once`, `/internal/onlyOnce`, `/internal/setImmediate`, `/internal/streams/BufferList` (+8 more)

