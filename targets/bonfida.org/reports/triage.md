# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 2
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | www.bonfida.org | 600 | critical | critical 4, medium 20 | 0 | 0 |
| 2 | utils.bonfida.org | 98 | medium | medium 6, low 10 | 2 | 0 |

## www.bonfida.org — risk 600 (critical)

- Score: findings 600 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
  - [medium] prototype_pollution: `dyna...e 17 (len 36)`
  - [medium] prototype_pollution: `dyna...e 25 (len 36)`
  - [medium] prototype_pollution: `dyna...e 33 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`

## utils.bonfida.org — risk 98 (medium)

- Score: findings 90 + endpoints 8 + exposure 0
- Top findings:
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 6 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...e 83 (len 36)`
  - [medium] prototype_pollution: `dyna... 426 (len 37)`
  - [low] hardcoded_secret: `high...ast. (len 32)`
  - [low] hardcoded_secret: `high...ent. (len 32)`
  - [low] hardcoded_secret: `high...}\n} (len 32)`
  - [low] hardcoded_secret: `high...ugh! (len 32)`
- Sensitive endpoints: `02.03.01_Required_accounts.html`, `02.03.04.02_Account_data.html`

