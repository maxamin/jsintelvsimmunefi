# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 8
- Hosts with a critical/high finding: 4

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | safe.boba.network | 3528 | critical | critical 10, high 12, medium 196, low 16 | 153 | 0 |
| 2 | hub.boba.network | 677 | critical | critical 1, high 2, medium 44, low 7 | 9 | 0 |
| 3 | gateway.safe.boba.network | 348 | critical | critical 2, high 1, medium 5, low 6 | 15 | 0 |
| 4 | forum.boba.network | 183 | medium | medium 18, low 1 | 0 | 0 |
| 5 | boba.network | 126 | low | low 42 | 0 | 0 |
| 6 | faucet.sepolia.boba.network | 118 | high | high 1, medium 5 | 7 | 0 |
| 7 | docs.boba.network | 48 | medium | medium 2, low 4 | 4 | 0 |
| 8 | gateway.boba.network | 0 | none | — | 0 | 0 |

## safe.boba.network — risk 3528 (critical)

- Score: findings 3488 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...2081 (len 21)`
  - [critical] dangerous_eval: `Func...0559 (len 22)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 3 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 10 (len 19)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
- Sensitive endpoints: `/AccountItem`, `/AccountItem.Button`, `/AccountItem.Content`, `/AccountItem.Group`, `/AccountItem.Info`, `/AccountItem.Link`, `/AccountItemBalance`, `/AccountItemButton`, `/AccountItemChainBadge`, `/AccountItemCheckbox`, `/AccountItemContent`, `/AccountItemContextMenu`, `/AccountItemGroup`, `/AccountItemIcon`, `/AccountItemInfo` (+138 more)

## hub.boba.network — risk 677 (critical)

- Score: findings 641 + endpoints 36 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...7033 (len 21)`
  - [high] taint_to_sink: `loca...e 33 (len 44)`
  - [high] taint_to_sink: `loca...7033 (len 46)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 5 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...e 11 (len 36)`
  - [medium] prototype_pollution: `dyna...e 20 (len 36)`
  - [medium] postmessage_missing_origin: `wind...ne 3 (len 63)`
- Sensitive endpoints: `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`

## gateway.safe.boba.network — risk 348 (critical)

- Score: findings 308 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] taint_to_sink: `loca...ne 2 (len 38)`
  - [medium] prototype_pollution: `dyna...2641 (len 39)`
  - [low] hardcoded_secret: `high...ed\n (len 32)`
  - [low] hardcoded_secret: `high.../"\n (len 32)`
- Sensitive endpoints: `./swagger-ui-bundle.js`, `./swagger-ui-init.js`, `./swagger-ui-standalone-preset.js`, `./swagger-ui.css`, `/v1/auth/logout`, `/v1/auth/nonce`, `/v1/auth/verify`, `/v1/export/chains/{chainId}/{safeAddress}`, `/v1/export/{jobId}/status`, `/v1/register/notifications`, `/v1/users`, `/v1/users/wallet`, `/v1/users/wallet/add`, `/v1/users/wallet/{walletAddress}`, `/v2/register/notifications`

## forum.boba.network — risk 183 (medium)

- Score: findings 183 + endpoints 0 + exposure 0
- Top findings:
  - [medium] prototype_pollution: `dyna...ne 5 (len 35)`
  - [medium] prototype_pollution: `dyna... 126 (len 37)`
  - [medium] prototype_pollution: `dyna... 127 (len 37)`
  - [medium] prototype_pollution: `dyna... 128 (len 37)`
  - [medium] prototype_pollution: `dyna... 129 (len 37)`
  - [medium] prototype_pollution: `dyna... 131 (len 37)`
  - [medium] prototype_pollution: `dyna... 133 (len 37)`
  - [medium] prototype_pollution: `dyna... 137 (len 37)`
  - [medium] prototype_pollution: `dyna... 140 (len 37)`
  - [medium] prototype_pollution: `dyna... 147 (len 37)`

## boba.network — risk 126 (low)

- Score: findings 126 + endpoints 0 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...?id= (len 57)`
  - [low] cloud_bucket_reference: `aws-....svg (len 119)`
  - [low] reflected_param_candidate: `para...?id= (len 57)`
  - [low] cloud_bucket_reference: `aws-....svg (len 119)`
  - [low] reflected_param_candidate: `para...?id= (len 57)`
  - [low] cloud_bucket_reference: `aws-....svg (len 119)`
  - [low] reflected_param_candidate: `para...?id= (len 57)`
  - [low] cloud_bucket_reference: `aws-....svg (len 119)`
  - [low] reflected_param_candidate: `para...?id= (len 57)`
  - [low] cloud_bucket_reference: `aws-....svg (len 119)`

## faucet.sepolia.boba.network — risk 118 (high)

- Score: findings 90 + endpoints 28 + exposure 0
- Top findings:
  - [high] taint_to_sink: `prom...ne 3 (len 29)`
  - [medium] postmessage_missing_origin: `wind...ne 3 (len 63)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] taint_to_sink: `prom...ne 3 (len 31)`
  - [medium] taint_to_sink: `prom...ne 3 (len 25)`
  - [medium] taint_to_sink: `prom...ne 3 (len 23)`
- Sensitive endpoints: `/RestoreSession`, `/useRootClose`, `/users`, `/users/`, `/users/123`, `/users/456`, `/users/matt`

## docs.boba.network — risk 48 (medium)

- Score: findings 32 + endpoints 16 + exposure 0
- Top findings:
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] hardcoded_secret: `jwt:...3NEc (len 16)`
  - [low] hardcoded_secret: `high..."}}} (len 32)`
  - [low] hardcoded_secret: `high...8"}} (len 32)`
  - [low] hardcoded_secret: `high...true (len 32)`
- Sensitive endpoints: `/account-abstraction/index`, `/addresses/token-addresses`, `/blog/authors/all-sebastien-lorber-articles`, `/blog/authors/yangshun`

## gateway.boba.network — risk 0 (none)

- Score: findings 0 + endpoints 0 + exposure 0

