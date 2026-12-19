# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | admin.polkastarter.com | 265 | critical | critical 1, high 2, medium 5, low 5 | 5 | 0 |

## admin.polkastarter.com — risk 265 (critical)

- Score: findings 245 + endpoints 20 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `prom...ne 2 (len 29)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] taint_to_sink: `prom...ne 2 (len 25)`
  - [medium] taint_to_sink: `prom...ne 2 (len 24)`
  - [low] reflected_param_candidate: `para...15-1 (len 72)`
  - [low] reflected_param_candidate: `para...15-1 (len 72)`
- Sensitive endpoints: `/api/v3/auth/wallets/`, `/auth`, `/webauthn/registration`, `/webauthn/registration/message`, `/webauthn/session`

