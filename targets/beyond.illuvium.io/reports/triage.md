# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | beyond.illuvium.io | 1575 | critical | critical 6, high 10, medium 46, low 25 | 13 | 0 |

## beyond.illuvium.io — risk 1575 (critical)

- Score: findings 1535 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 14 (len 19)`
  - [critical] dangerous_eval: `Func... 728 (len 20)`
  - [critical] dangerous_eval: `Func... 737 (len 20)`
  - [high] hardcoded_secret: `aws-...Xjok (len 34)`
  - [high] hardcoded_secret: `aws-...3ZM7 (len 34)`
  - [high] hardcoded_secret: `aws-...qi6s (len 34)`
  - [high] hardcoded_secret: `aws-...luMY (len 34)`
- Sensitive endpoints: `/_next/static/chunks/pages/logout-80c624c29a62ff88.js`, `/api/v2/addresses/{}/tokens?type={}`, `/logout`, `/v1/chains/{chain_name}/accounts/{account_address}/collections`, `/v1/chains/{chain_name}/accounts/{account_address}/nfts`, `/v1/chains/{chain_name}/collections/{contract_address}/nfts/{token_id}`, `/v1/chains/{chain_name}/collections/{contract_address}/nfts/{token_id}/owners`, `/v1/chains/{chain_name}/passport/users/{user_id}/linked-addresses`, `/v1/chains/{chain_name}/tokens`, `/v1/chains/{chain_name}/tokens/{contract_address}`, `/v1/chains/{}/tokens?verification_status=verified&is_canonical=true`, `/v1/sdk/session-activity/check`, `/v2/logout`

