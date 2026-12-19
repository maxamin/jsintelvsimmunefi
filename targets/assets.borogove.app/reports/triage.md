# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | assets.borogove.app | 2182 | critical | critical 1, high 1, medium 202, low 2 | 4 | 0 |

## assets.borogove.app — risk 2182 (critical)

- Score: findings 2166 + endpoints 16 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval... 116 (len 16)`
  - [high] hardcoded_secret: `goog..._V-A (len 27)`
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...e 15 (len 36)`
  - [medium] prototype_pollution: `dyna...e 19 (len 36)`
  - [medium] prototype_pollution: `dyna...e 27 (len 36)`
  - [medium] prototype_pollution: `dyna...e 28 (len 36)`
  - [medium] prototype_pollution: `dyna...e 32 (len 36)`
  - [medium] prototype_pollution: `dyna...e 34 (len 36)`
  - [medium] prototype_pollution: `dyna...e 36 (len 36)`
- Sensitive endpoints: `/AuthTokenProvider`, `/__/firebase/6.6.2/firebase-auth.js`, `/authwrapper`, `/v1/token`

