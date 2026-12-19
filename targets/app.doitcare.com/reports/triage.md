# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.doitcare.com | 3574 | critical | critical 5, high 3, medium 291, low 4 | 8 | 0 |

## app.doitcare.com — risk 3574 (critical)

- Score: findings 3542 + endpoints 32 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 82 (len 19)`
  - [critical] dangerous_eval: `Func...1066 (len 21)`
  - [critical] dangerous_eval: `Func...2024 (len 21)`
  - [critical] dangerous_eval: `Func... 100 (len 20)`
  - [critical] dangerous_eval: `eval... 116 (len 16)`
  - [high] hardcoded_secret: `[web...vYeQ (len 59)`
  - [high] hardcoded_secret: `goog...vYeQ (len 27)`
  - [high] hardcoded_secret: `goog...vYeQ (len 27)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...e 33 (len 36)`
- Sensitive endpoints: `/AuthLayout.vue?vue&type=script&lang=js&`, `/AuthLayout.vue?vue&type=template&id=4d5d2192&`, `/UserProfile.vue?vue&type=script&lang=js&`, `/UserProfile.vue?vue&type=template&id=79c3ddf8&`, `/Users.vue?vue&type=script&lang=js&`, `/Users.vue?vue&type=template&id=5b8cc498&`, `/authTokens:generate`, `/users`

