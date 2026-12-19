# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.harvest.finance | 904 | critical | critical 2, high 2, medium 50, low 28 | 15 | 0 |

## app.harvest.finance — risk 904 (critical)

- Score: findings 864 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...fQ0C (len 34)`
  - [high] hardcoded_secret: `aws-...ZQOD (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/api/2024-05-05/account/connect`, `/api/2024-05-05/account/disconnect`, `/api/2024-05-05/accounts`, `/api/2024-05-05/login/{}/callback?clientId={}`, `/api/2024-05-05/login/{}?clientId={}`, `/v1/accounts`, `/v1/accounts/data-types`, `/v1/accounts/{address}`, `/v1/accounts/{address}/data-settings`, `/v1/auth/nonce`, `/v1/auth/verify`, `/v1/register/notifications`, `/v2/account`, `/v2/tokens`, `/v2/tokens?`

