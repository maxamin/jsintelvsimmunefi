# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.olympusdao.finance | 1052 | critical | critical 1, high 10, medium 50, low 4 | 36 | 0 |

## app.olympusdao.finance — risk 1052 (critical)

- Score: findings 1012 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...1678 (len 17)`
  - [high] hardcoded_secret: `aws-...aFt1 (len 34)`
  - [high] hardcoded_secret: `aws-...jQLF (len 34)`
  - [high] hardcoded_secret: `aws-...g2YW (len 34)`
  - [high] hardcoded_secret: `aws-...3jmf (len 34)`
  - [high] taint_to_sink: `loca...1683 (len 46)`
  - [high] taint_to_sink: `loca...1683 (len 39)`
  - [high] taint_to_sink: `loca...1739 (len 46)`
  - [high] hardcoded_secret: `[../...aFt1 (len 142)`
  - [high] hardcoded_secret: `[../...g2YW (len 86)`
- Sensitive endpoints: `/accounts`, `/accounts/utils/parseAccount.js`, `/accounts/utils/publicKeyToAddress.js`, `/admin/epoch-rewards/`, `/admin/epoch-rewards/42/prepare`, `/admin/epoch-rewards/42/submit`, `/admin/multisig/members`, `/admin/multisig/members?`, `/admin/multisig/members?chainId=11155111`, `/api/early_access_features/?token=`, `/api/product_tours/?token=`, `/api/surveys/?token=`, `/api/web_experiments/?token=`, `/auth.server`, `/auth/login` (+21 more)

