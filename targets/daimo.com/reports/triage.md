# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 2
- Hosts with a critical/high finding: 0

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | daimo.com | 95 | medium | medium 1, low 15 | 81 | 0 |
| 2 | docs.daimo.com | 34 | low | low 6 | 4 | 0 |

## daimo.com — risk 95 (medium)

- Score: findings 55 + endpoints 40 + exposure 0
- Top findings:
  - [medium] postmessage_missing_origin: `wind... 182 (len 65)`
  - [low] prototype_pollution: `nest...e 14 (len 70)`
  - [low] prototype_pollution: `nest... 247 (len 71)`
  - [low] prototype_pollution: `nest... 271 (len 71)`
  - [low] reflected_param_candidate: `para...q=75 (len 73)`
  - [low] hardcoded_secret: `high...xuEb (len 32)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] hardcoded_secret: `md5_...1111 (len 32)`
  - [low] hardcoded_secret: `high...Dt1v (len 32)`
  - [low] hardcoded_secret: `high...wNYB (len 32)`
- Sensitive endpoints: `/_next/image?url=%2Fblog%2Farticle-1.png&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fblog%2Farticle-2.png&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fblog%2Farticle-3.png&amp;w=3840&amp;q=75`, `/_next/static/chunks/app/account/page-6471c0300e4794e7.js?dpl=dpl_F2xWVaK8ftcbkfsU6EZPnRH3QsYQ`, `/_next/static/chunks/app/dashboard/layout-c752bd9c268340ba.js?dpl=dpl_F2xWVaK8ftcbkfsU6EZPnRH3QsYQ`, `/_next/static/chunks/app/dashboard/page-66d783205bf95691.js?dpl=dpl_F2xWVaK8ftcbkfsU6EZPnRH3QsYQ`, `/api/v1/custom_jwt_account/authenticate`, `/api/v1/custom_jwt_account/link`, `/api/v1/embedded_wallets/:address/recovery/key_material`, `/api/v1/farcaster/authenticate`, `/api/v1/guest/authenticate`, `/api/v1/mfa/passkeys/init`, `/api/v1/mfa/passwordless_sms/init`, `/api/v1/oauth/authenticate`, `/api/v1/oauth/init` (+66 more)

## docs.daimo.com — risk 34 (low)

- Score: findings 18 + endpoints 16 + exposure 0
- Top findings:
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] cloud_bucket_reference: `aws-....com (len 43)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] cloud_bucket_reference: `aws-....com (len 43)`
- Sensitive endpoints: `/advanced/sessions`, `/api-reference/retrieve-session`, `/guides/sessions`, `/v1/sessions/`

