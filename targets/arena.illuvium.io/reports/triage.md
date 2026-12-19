# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | arena.illuvium.io | 1186 | critical | critical 6, high 2, medium 40, low 22 | 23 | 0 |

## arena.illuvium.io — risk 1186 (critical)

- Score: findings 1146 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 14 (len 19)`
  - [critical] dangerous_eval: `Func...1009 (len 21)`
  - [critical] dangerous_eval: `Func...1018 (len 21)`
  - [high] hardcoded_secret: `aws-...ZQOD (len 34)`
  - [high] hardcoded_secret: `aws-...fQ0C (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/_next/static/chunks/pages/logout-f7c87f25e1001312.js`, `/_next/static/chunks/pages/signup-2786e81a8e562357.js`, `/api/v2/addresses/{}/tokens?type={}`, `/logout`, `/v1/assets/{token_address}/{token_id}`, `/v1/chains/{chain_name}/accounts/{account_address}/collections`, `/v1/chains/{chain_name}/accounts/{account_address}/nfts`, `/v1/chains/{chain_name}/collections/{contract_address}/nfts/{token_id}`, `/v1/chains/{chain_name}/collections/{contract_address}/nfts/{token_id}/owners`, `/v1/chains/{chain_name}/passport/users/{user_id}/linked-addresses`, `/v1/chains/{chain_name}/tokens`, `/v1/chains/{chain_name}/tokens/{contract_address}`, `/v1/chains/{}/tokens?verification_status=verified&is_canonical=true`, `/v1/mintable-token/{token_address}/{token_id}`, `/v1/passport/users` (+8 more)

