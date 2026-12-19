# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.mux.network | 1907 | critical | critical 5, high 1, medium 127, low 19 | 38 | 0 |

## app.mux.network — risk 1907 (critical)

- Score: findings 1867 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 17 (len 19)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 24 (len 19)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 7 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 8 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
- Sensitive endpoints: `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/128/card/92`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/132/card/95`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/141/card/104`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/142/card/105`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/143/card/106`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/144/card/107`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/145/card/108`, `/api/public/dashboard/5fe8cebe-328e-4334-8fb3-52c98fc8ef71/dashcard/146/card/109`, `/api/public/dashboard/6b3de106-7994-4981-9bec-c91788771ccf/dashcard/134/card/97`, `/api/public/dashboard/6b3de106-7994-4981-9bec-c91788771ccf/dashcard/138/card/101`, `/api/public/dashboard/6b3de106-7994-4981-9bec-c91788771ccf/dashcard/139/card/102`, `/api/public/dashboard/6b3de106-7994-4981-9bec-c91788771ccf/dashcard/140/card/103`, `/api/public/dashboard/7dd3e435-a646-4445-995b-b619d4b88aad/dashcard/345/card/263`, `/api/public/dashboard/7dd3e435-a646-4445-995b-b619d4b88aad/dashcard/346/card/264`, `/api/public/dashboard/7dd3e435-a646-4445-995b-b619d4b88aad/dashcard/348/card/266` (+23 more)

