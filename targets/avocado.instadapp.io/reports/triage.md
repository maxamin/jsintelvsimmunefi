# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | avocado.instadapp.io | 644 | critical | critical 1, medium 45, low 18 | 22 | 0 |

## avocado.instadapp.io — risk 644 (critical)

- Score: findings 604 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 82 (len 19)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] taint_to_sink: `loca...ne 4 (len 50)`
  - [medium] taint_to_sink: `loca...e 42 (len 46)`
  - [medium] taint_to_sink: `loca...e 82 (len 40)`
  - [medium] taint_to_sink: `loca...ne 4 (len 38)`
  - [medium] taint_to_sink: `loca...e 16 (len 39)`
  - [medium] taint_to_sink: `loca...e 20 (len 39)`
  - [medium] taint_to_sink: `loca...e 39 (len 39)`
  - [medium] taint_to_sink: `loca...e 83 (len 38)`
- Sensitive endpoints: `/accounts/utils/parseAccount.js`, `/accounts/utils/publicKeyToAddress.js`, `/api/_auth/session`, `/api/auth/login`, `/api/auth/logout`, `/api/auth/nonce`, `/api/tokens`, `/api/user/contact`, `/api/user/contacts`, `/api/user/settings`, `/authorization/serializeAuthorizationList.js`, `/internal.js`, `/internal/bytes.js`, `/internal/constants`, `/internal/debug` (+7 more)

