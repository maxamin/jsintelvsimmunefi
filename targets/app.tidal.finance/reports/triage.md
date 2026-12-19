# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.tidal.finance | 11707 | critical | critical 7, high 1, medium 1091, low 7 | 9 | 0 |

## app.tidal.finance — risk 11707 (critical)

- Score: findings 11671 + endpoints 36 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...5553 (len 22)`
  - [critical] dangerous_eval: `Func...5596 (len 22)`
  - [critical] dangerous_eval: `Func...9633 (len 22)`
  - [critical] dangerous_eval: `Func...e 30 (len 19)`
  - [critical] dangerous_eval: `Func...e 35 (len 19)`
  - [critical] dangerous_eval: `eval...e 53 (len 15)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna... 128 (len 37)`
- Sensitive endpoints: `/account.component`, `/account.component.css`, `/account.component.css.shim.ngstyle`, `/account.component.html`, `/account/account.component`, `/account/account.component.ngfactory`, `/api/v1/token-gas-price?tokenAddress=`, `/internal/symbol/observable`, `/internal/symbol/rxSubscriber`

