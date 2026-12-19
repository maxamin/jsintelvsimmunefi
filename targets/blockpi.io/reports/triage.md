# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 5
- Hosts with a critical/high finding: 3

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | blockpi.io | 1330 | critical | critical 2, medium 110, low 6 | 3 | 0 |
| 2 | dashboard.blockpi.io | 717 | critical | critical 2, medium 51, low 1 | 1 | 0 |
| 3 | public.blockpi.io | 443 | critical | critical 1, high 1, medium 30, low 1 | 0 | 0 |
| 4 | docs.blockpi.io | 130 | low | low 30 | 14 | 0 |
| 5 | status.blockpi.io | 0 | none | — | 0 | 0 |

## blockpi.io — risk 1330 (critical)

- Score: findings 1318 + endpoints 12 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...ne 9 (len 14)`
  - [critical] dangerous_eval: `Func...e 41 (len 19)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 5 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 8 (len 35)`
- Sensitive endpoints: `/_nuxt/_chainKey_.B6s_XyZA.css`, `/_nuxt/hashkey_capital-w.BXuF2LUO.svg`, `/_nuxt/hashkey_capital.D0nIlTC6.svg`

## dashboard.blockpi.io — risk 717 (critical)

- Score: findings 713 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 33 (len 19)`
  - [critical] dangerous_eval: `Func...e 63 (len 19)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 6 (len 35)`
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...e 14 (len 36)`
  - [medium] prototype_pollution: `dyna...e 15 (len 36)`
  - [medium] prototype_pollution: `dyna...e 19 (len 36)`
  - [medium] prototype_pollution: `dyna...e 23 (len 36)`
  - [medium] prototype_pollution: `dyna...e 25 (len 36)`
- Sensitive endpoints: `/_nuxt/dashboard.CEyCNU4N.css`

## public.blockpi.io — risk 443 (critical)

- Score: findings 443 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 4 (len 18)`
  - [high] hardcoded_secret: `aws-...s+xb (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`

## docs.blockpi.io — risk 130 (low)

- Score: findings 90 + endpoints 40 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...s%2F (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
  - [low] reflected_param_candidate: `para...s%2F (len 135)`
  - [low] reflected_param_candidate: `para...k-x- (len 135)`
- Sensitive endpoints: `/basic-tutorials/account-management`, `/basic-tutorials/account-management/deposit`, `/basic-tutorials/account-management/email-notifications-setting`, `/basic-tutorials/account-management/purchase-packages`, `/basic-tutorials/account-management/set-auto-scaling`, `/basic-tutorials/account-management/set-auto-scaling-1`, `/basic-tutorials/api-key`, `/basic-tutorials/api-key/customize-endpoint-advanced-features`, `/basic-tutorials/api-key/generate-an-api-key`, `/basic-tutorials/api-key/statistic-page`, `/basic-tutorials/registration-and-login`, `/basic-tutorials/registration-and-login/link-and-login-with-web3-wallet`, `/build/account-abstraction-erc-4337`, `/build/account-abstraction-erc-4337/bundler-service`

## status.blockpi.io — risk 0 (none)

- Score: findings 0 + endpoints 0 + exposure 0

