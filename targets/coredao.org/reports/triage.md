# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 8
- Hosts with a critical/high finding: 5

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | stake.coredao.org | 192 | high | high 3, low 12 | 9 | 0 |
| 2 | coredao.org | 188 | high | high 1, low 36 | 12 | 0 |
| 3 | safe.coredao.org | 150 | high | high 2, low 10 | 66 | 0 |
| 4 | scan.coredao.org | 135 | high | high 2, low 5 | 41 | 0 |
| 5 | developer.coredao.org | 46 | high | high 1, low 2 | 0 | 0 |
| 6 | docs.coredao.org | 33 | low | low 3 | 6 | 0 |
| 7 | whitepaper.coredao.org | 10 | low | low 2 | 1 | 0 |
| 8 | contract-verifier.coredao.org | 3 | low | low 1 | 0 | 0 |

## stake.coredao.org — risk 192 (high)

- Score: findings 156 + endpoints 36 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...9096 (len 22)`
  - [high] dangerous_eval: `eval...5667 (len 18)`
  - [high] dangerous_eval: `eval...ne 1 (len 14)`
  - [low] prototype_pollution: `nest...7691 (len 73)`
  - [low] prototype_pollution: `nest...1569 (len 73)`
  - [low] prototype_pollution: `nest...3585 (len 73)`
  - [low] prototype_pollution: `nest...3593 (len 73)`
  - [low] prototype_pollution: `nest...4529 (len 73)`
  - [low] prototype_pollution: `nest...0277 (len 73)`
  - [low] prototype_pollution: `nest...0285 (len 73)`
- Sensitive endpoints: `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`

## coredao.org — risk 188 (high)

- Score: findings 148 + endpoints 40 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...3139 (len 21)`
  - [low] cloud_bucket_reference: `aws-....com (len 54)`
  - [low] hardcoded_secret: `sha1...fadb (len 33)`
  - [low] hardcoded_secret: `high...nFnv (len 32)`
  - [low] hardcoded_secret: `high...9EkC (len 32)`
  - [low] hardcoded_secret: `sha2...7972 (len 35)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] prototype_pollution: `nest...9900 (len 72)`
  - [low] prototype_pollution: `nest...0178 (len 73)`
  - [low] cloud_bucket_reference: `aws-....com (len 54)`
- Sensitive endpoints: `/api/core-auth/login`, `/api/core-auth/me`, `/api/core-auth/nonce`, `/api/core-auth/refresh`, `/v1/account/{}/balance`, `/v1/account/{}/history?projectId={}${n?`, `/v1/convert/allowance?projectId={}&tokenAddress={}&userAddress={}`, `/v1/convert/tokens?projectId={}&chainId={}`, `/v1/profile/account`, `/v1/profile/account/{}?projectId={}`, `/v1/profile/reverse/{}?projectId={}`, `/v1/profile/suggestions/{}?projectId={}`

## safe.coredao.org — risk 150 (high)

- Score: findings 110 + endpoints 40 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func... 236 (len 20)`
  - [high] dangerous_eval: `Func...ne 1 (len 18)`
  - [low] hardcoded_secret: `high...9EkC (len 32)`
  - [low] hardcoded_secret: `sha2...7972 (len 35)`
  - [low] hardcoded_secret: `sha1...fadb (len 33)`
  - [low] prototype_pollution: `nest... 205 (len 71)`
  - [low] prototype_pollution: `nest... 236 (len 71)`
  - [low] prototype_pollution: `nest... 243 (len 71)`
  - [low] prototype_pollution: `nest... 262 (len 71)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
- Sensitive endpoints: `/AccountItem`, `/_next/static/chunks/pages/settings-3c97a3a3a1371628.js`, `/account`, `/api/auth/`, `/authTokens:generate`, `/internal`, `/internal/SwitchBase`, `/internal/animate`, `/internal/assert/assertion_error`, `/internal/constants`, `/internal/debug`, `/internal/errors`, `/internal/identifiers`, `/internal/parse-options`, `/internal/re` (+51 more)

## scan.coredao.org — risk 135 (high)

- Score: findings 95 + endpoints 40 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...e 57 (len 19)`
  - [high] dangerous_eval: `eval...ne 1 (len 14)`
  - [low] prototype_pollution: `nest...e 94 (len 70)`
  - [low] prototype_pollution: `nest...e 99 (len 70)`
  - [low] prototype_pollution: `nest... 369 (len 71)`
  - [low] prototype_pollution: `nest...e 23 (len 70)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
- Sensitive endpoints: `/_app.config.js?v=0.0.0-0478d3d1f428`, `/api/chain/address_internalTxn`, `/api/chain/contract_internal_transactions`, `/api/chain/forget_password`, `/api/chain/home_search_token`, `/api/chain/reset_password`, `/api/chain/search_token_balance`, `/api/chain/token_holding_list`, `/api/chain/token_holding_page`, `/api/chain/token_info`, `/api/chain/token_price`, `/api/chain/top_accounts`, `/api/chain/transaction_authorization`, `/api/chain/transaction_internalTxns2`, `/api/chain/update_token_info` (+26 more)

## developer.coredao.org — risk 46 (high)

- Score: findings 46 + endpoints 0 + exposure 0
- Top findings:
  - [high] dangerous_eval: `eval...ne 1 (len 14)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`

## docs.coredao.org — risk 33 (low)

- Score: findings 9 + endpoints 24 + exposure 0
- Top findings:
  - [low] hardcoded_secret: `jwt:...DKSU (len 16)`
  - [low] hardcoded_secret: `md5_...c9e7 (len 32)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
- Sensitive endpoints: `/docs/Dev-Guide/core-wallet-config`, `/docs/Dev-Guide/erc20-tokens`, `/docs/Dev-Guide/network-config`, `/docs/Learn/core-token/tokenomics`, `/docs/Node/config/full-node`, `/docs/Node/validator/validator-register`

## whitepaper.coredao.org — risk 10 (low)

- Score: findings 6 + endpoints 4 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...2F%7 (len 135)`
  - [low] reflected_param_candidate: `para...2F%7 (len 135)`
- Sensitive endpoints: `/core-white-paper-v1.0.7/tokenomics`

## contract-verifier.coredao.org — risk 3 (low)

- Score: findings 3 + endpoints 0 + exposure 0
- Top findings:
  - [low] prototype_pollution: `nest...ne 1 (len 69)`

