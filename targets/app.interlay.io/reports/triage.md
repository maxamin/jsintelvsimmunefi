# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.interlay.io | 639 | critical | critical 1, high 6, medium 25, low 3 | 13 | 0 |

## app.interlay.io — risk 639 (critical)

- Score: findings 599 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...zxwB (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...MwIS (len 34)`
  - [high] hardcoded_secret: `aws-...tHFr (len 34)`
  - [high] hardcoded_secret: `[../...zxwB (len 127)`
  - [high] hardcoded_secret: `[../...ureL (len 60)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/AccountId.js`, `/AccountIndex.js`, `/GraphQLError.mjs`, `/account.js`, `/accounts`, `/accounts/index.js`, `/internal/streams/BufferList`, `/internal/streams/async_iterator`, `/internal/streams/buffer_list`, `/internal/streams/destroy`, `/internal/streams/from`, `/internal/streams/state`, `/internal/streams/stream`

