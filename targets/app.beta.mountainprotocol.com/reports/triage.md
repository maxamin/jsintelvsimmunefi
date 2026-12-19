# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.beta.mountainprotocol.com | 591 | critical | critical 1, high 11, medium 2, low 1 | 7 | 0 |

## app.beta.mountainprotocol.com — risk 591 (critical)

- Score: findings 563 + endpoints 28 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...ne 3 (len 14)`
  - [high] hardcoded_secret: `aws-...tfor (len 34)`
  - [high] hardcoded_secret: `[../...ntic (len 104)`
  - [high] hardcoded_secret: `[../...rnal (len 104)`
  - [high] hardcoded_secret: `[../...mand (len 110)`
  - [high] hardcoded_secret: `[../...onse (len 110)`
  - [high] hardcoded_secret: `[../...onse (len 110)`
  - [high] hardcoded_secret: `[../...onse (len 110)`
  - [high] hardcoded_secret: `[../...nput (len 110)`
  - [high] hardcoded_secret: `[../...ntic (len 110)`
- Sensitive endpoints: `/AuthenticationHelper`, `/Authenticator`, `/AuthenticatorIconBackground`, `/AuthenticatorTitle`, `/api/interfaces/IRequestConfig`, `/users/123`, `/users/456`

