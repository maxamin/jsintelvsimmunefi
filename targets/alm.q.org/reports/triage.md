# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | alm.q.org | 26273 | critical | critical 5, medium 2575, low 1 | 5 | 0 |

## alm.q.org — risk 26273 (critical)

- Score: findings 26253 + endpoints 20 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...3707 (len 22)`
  - [critical] dangerous_eval: `Func...9913 (len 23)`
  - [critical] dangerous_eval: `Func...9946 (len 23)`
  - [critical] dangerous_eval: `eval...1831 (len 19)`
  - [critical] dangerous_eval: `Func...3642 (len 23)`
  - [medium] prototype_pollution: `dyna...e 16 (len 36)`
  - [medium] prototype_pollution: `dyna...e 20 (len 36)`
  - [medium] prototype_pollution: `dyna...e 55 (len 36)`
  - [medium] prototype_pollution: `dyna... 160 (len 37)`
  - [medium] prototype_pollution: `dyna... 218 (len 37)`
- Sensitive endpoints: `/account`, `/authCipher`, `/internal/streams/BufferList`, `/internal/streams/destroy`, `/internal/streams/stream`

