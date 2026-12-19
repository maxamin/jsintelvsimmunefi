# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.renzoprotocol.com | 1869 | critical | critical 6, high 2, medium 108, low 23 | 14 | 0 |

## app.renzoprotocol.com — risk 1869 (critical)

- Score: findings 1829 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 162 (len 20)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func... 488 (len 20)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...4yMD (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
- Sensitive endpoints: `/api/auth/login`, `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/governor/token_list`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`, `/v1/tokens/`, `/v1/tokens/{}/`, `https://explorer-api.zklink.io/tokens/tvl?isall=true`

