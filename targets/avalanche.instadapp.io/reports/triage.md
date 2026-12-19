# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | avalanche.instadapp.io | 925 | critical | critical 2, high 9, medium 10, low 75 | 19 | 0 |

## avalanche.instadapp.io — risk 925 (critical)

- Score: findings 885 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...a1Aw (len 34)`
  - [high] hardcoded_secret: `aws-...AMAg (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] hardcoded_secret: `aws-...4zMz (len 34)`
  - [high] hardcoded_secret: `aws-...4yNz (len 34)`
  - [high] hardcoded_secret: `aws-...2VIq (len 34)`
  - [high] hardcoded_secret: `aws-...8iD2 (len 34)`
- Sensitive endpoints: `/aave/tokens`, `/aave/v2/tokens`, `/aave/v3/etherfi/tokens`, `/aave/v3/lido/tokens`, `/aave/v3/tokens`, `/compound/tokens`, `/euler/tokens`, `/graphql`, `/mainnet/atokens/allowances`, `/mainnet/ctokens/allowances`, `/mainnet/ctokens/balances`, `/mainnet/tokens/providers`, `/spark/tokens`, `/v1/account/`, `/v1/convert/tokens?projectId=` (+4 more)

