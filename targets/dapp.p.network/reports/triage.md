# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | dapp.p.network | 358 | high | high 5, medium 1, low 36 | 24 | 0 |

## dapp.p.network — risk 358 (high)

- Score: findings 318 + endpoints 40 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...1011 (len 21)`
  - [high] dangerous_eval: `eval...1020 (len 17)`
  - [high] dangerous_eval: `Func...1053 (len 21)`
  - [high] dangerous_eval: `Func...1111 (len 21)`
  - [high] dangerous_eval: `eval...2097 (len 17)`
  - [medium] postmessage_missing_origin: `wind...5570 (len 66)`
  - [low] hardcoded_secret: `sha1...cec5 (len 33)`
  - [low] hardcoded_secret: `sha1...748f (len 33)`
  - [low] hardcoded_secret: `sha2...2342 (len 35)`
  - [low] prototype_pollution: `nest...e 70 (len 70)`
- Sensitive endpoints: `/v1/account/{}`, `/v1/account/{}/transaction/{}`, `/v1/account/{}/transactions`, `/v1/chain/get_account`, `/v1/chain/get_accounts_by_authorizers`, `/v1/chain/get_required_keys`, `/v1/history/get_controlled_accounts`, `/v1/history/get_key_accounts`, `/v1/key`, `/v1/key/export`, `/v1/key/import`, `/v1/key/list`, `/v1/master-key/export`, `/v1/multisig/export`, `/v2/accounts` (+9 more)

