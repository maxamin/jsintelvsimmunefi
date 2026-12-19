# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | atteberywedding.com | 2260 | critical | critical 1, high 2, medium 199, low 22 | 6 | 0 |

## atteberywedding.com — risk 2260 (critical)

- Score: findings 2236 + endpoints 24 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval... 116 (len 16)`
  - [high] hardcoded_secret: `[Fir...RRWs (len 47)`
  - [high] hardcoded_secret: `goog...RRWs (len 27)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 5 (len 35)`
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...e 14 (len 36)`
  - [medium] prototype_pollution: `dyna...e 22 (len 36)`
  - [medium] prototype_pollution: `dyna...e 23 (len 36)`
  - [medium] prototype_pollution: `dyna...e 27 (len 36)`
- Sensitive endpoints: `/AuthTokenProvider`, `/admin`, `/api/generate-auth-token-request`, `/authTokens:generate`, `/authwrapper`, `/useRootClose`

