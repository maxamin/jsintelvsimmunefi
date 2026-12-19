# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | 2023.paragonsdao.com | 1995 | critical | critical 5, high 6, medium 123, low 3 | 4 | 0 |

## 2023.paragonsdao.com — risk 1995 (critical)

- Score: findings 1979 + endpoints 16 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 141 (len 20)`
  - [critical] dangerous_eval: `Func...3940 (len 21)`
  - [critical] dangerous_eval: `Func...4083 (len 21)`
  - [critical] dangerous_eval: `Func...e 30 (len 19)`
  - [critical] dangerous_eval: `Func...e 37 (len 19)`
  - [high] hardcoded_secret: `aws-...fQ0C (len 34)`
  - [high] hardcoded_secret: `aws-...ZQOD (len 34)`
  - [high] hardcoded_secret: `aws-...+4zq (len 34)`
  - [high] hardcoded_secret: `aws-...BhdG (len 34)`
  - [high] hardcoded_secret: `aws-...4zMz (len 34)`
- Sensitive endpoints: `/graphql`, `/v1/auth/nonce`, `/v1/auth/verify`, `/v1/register/notifications`

