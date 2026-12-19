# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | api.wombat.exchange | 2279 | critical | critical 4, high 4, medium 158, low 33 | 21 | 0 |

## api.wombat.exchange — risk 2279 (critical)

- Score: findings 2239 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...5540 (len 21)`
  - [critical] dangerous_eval: `Func...5674 (len 21)`
  - [high] taint_to_sink: `loca...5506 (len 46)`
  - [high] hardcoded_secret: `aws-...ZQOD (len 34)`
  - [high] hardcoded_secret: `aws-...fQ0C (len 34)`
  - [high] hardcoded_secret: `aws-...4zMz (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fanalytics.00b68ec8.svg&amp;w=48&amp;q=75`, `/_next/image?url=https%3A%2F%2Fraw.githubusercontent.com%2Flifinance%2Ftypes%2Fmain%2Fsrc%2Fassets%2Ficons%2Fchains%2Fbsc.svg&amp;w=96&amp;q=75`, `/_next/static/chunks/pages/dashboard-3d70371ada3ea48b.js`, `/_next/static/chunks/pages/token-withdrawal-df2470554029f37c.js`, `/api/lifi/tokens?chainId={}`, `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/accounts`, `/v1/accounts/data-types`, `/v1/accounts/{address}`, `/v1/accounts/{address}/data-settings`, `/v1/auth/nonce`, `/v1/auth/verify`, `/v1/convert/tokens`, `/v1/profile/account` (+6 more)

