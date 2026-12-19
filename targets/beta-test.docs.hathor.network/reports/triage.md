# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 0

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | beta-test.docs.hathor.network | 152 | medium | medium 4, low 24 | 29 | 0 |

## beta-test.docs.hathor.network — risk 152 (medium)

- Score: findings 112 + endpoints 40 + exposure 0
- Top findings:
  - [medium] hardcoded_secret: `cred...672< (len 31)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] hardcoded_secret: `cred...672< (len 31)`
  - [low] cloud_bucket_reference: `aws-....com (len 44)`
  - [low] cloud_bucket_reference: `aws-....pdf (len 67)`
  - [low] cloud_bucket_reference: `aws-....pdf (len 46)`
  - [low] cloud_bucket_reference: `aws-....pdf (len 53)`
  - [low] reflected_param_candidate: `para...6c91 (len 122)`
  - [low] cloud_bucket_reference: `aws-....pdf (len 67)`
- Sensitive endpoints: `/explanations/features/fee-based-tokens`, `/icons/build-private-blockchain-dark.png`, `/icons/build-private-blockchain-light.png`, `/references/core/highlighted-configurations`, `/references/core/http-api/cpu-profiler`, `/references/core/http-api/dashboard-tx`, `/references/core/http-api/profiler`, `/references/core/http-api/schemas/profilerpost`, `/references/core/http-api/schemas/sendtoken`, `/references/core/http-api/schemas/thinwalletsendtoken`, `/references/core/http-api/send-tokens`, `/references/core/http-api/token`, `/references/core/http-api/token-history`, `/references/headless-wallet/configuration`, `/references/headless-wallet/configuration-string` (+14 more)

