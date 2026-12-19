# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 0

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | client-web-test.aurapp.is | 10213 | medium | medium 1019, low 1 | 5 | 0 |

## client-web-test.aurapp.is — risk 10213 (medium)

- Score: findings 10193 + endpoints 20 + exposure 0
- Top findings:
  - [medium] hardcoded_secret: `twit...EEEE (len 33)`
  - [medium] prototype_pollution: `dyna...e 28 (len 36)`
  - [medium] prototype_pollution: `dyna...e 36 (len 36)`
  - [medium] prototype_pollution: `dyna...e 80 (len 36)`
  - [medium] prototype_pollution: `dyna... 105 (len 37)`
  - [medium] prototype_pollution: `dyna... 106 (len 37)`
  - [medium] prototype_pollution: `dyna... 107 (len 37)`
  - [medium] prototype_pollution: `dyna... 114 (len 37)`
  - [medium] prototype_pollution: `dyna... 115 (len 37)`
  - [medium] prototype_pollution: `dyna... 120 (len 37)`
- Sensitive endpoints: `/api/merchant-web/customer/set-profile-image`, `/api/merchant-web/login`, `/api/merchant-web/password-change-request`, `/api/merchant-web/password-change-verify`, `/api/merchant-web/validate-session`

