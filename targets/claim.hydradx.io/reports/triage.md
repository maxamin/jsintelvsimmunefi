# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | claim.hydradx.io | 656 | critical | critical 3, high 2, medium 23, low 2 | 110 | 0 |

## claim.hydradx.io — risk 656 (critical)

- Score: findings 616 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 42 (len 19)`
  - [critical] dangerous_eval: `Func...e 44 (len 19)`
  - [critical] dangerous_eval: `Func...e 48 (len 19)`
  - [high] hardcoded_secret: `aws-...VcTE (len 34)`
  - [high] hardcoded_secret: `[web...VcTE (len 115)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 6 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 8 (len 35)`
- Sensitive endpoints: `/AccountId.js`, `/AccountIndex.js`, `/account`, `/account.js`, `/accounts/index.js`, `/internal`, `/internal/assert/assertion_error`, `/internal/errors`, `/internal/streams/async_iterator`, `/internal/streams/buffer_list`, `/internal/streams/destroy`, `/internal/streams/from`, `/internal/streams/state`, `/internal/streams/stream`, `/internal/util/comparisons` (+95 more)

