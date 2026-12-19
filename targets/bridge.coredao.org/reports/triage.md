# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bridge.coredao.org | 8638 | critical | critical 38, high 24, medium 377, low 24 | 9 | 0 |

## bridge.coredao.org — risk 8638 (critical)

- Score: findings 8602 + endpoints 36 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...2231 (len 21)`
  - [critical] dangerous_eval: `Func...2240 (len 21)`
  - [critical] dangerous_eval: `Func...2646 (len 21)`
  - [critical] dangerous_eval: `Func...3023 (len 21)`
  - [critical] dangerous_eval: `Func...3833 (len 21)`
  - [critical] dangerous_eval: `Func...2231 (len 21)`
  - [critical] dangerous_eval: `Func...2240 (len 21)`
  - [critical] dangerous_eval: `Func...2646 (len 21)`
  - [critical] dangerous_eval: `Func...3023 (len 21)`
  - [critical] dangerous_eval: `Func...3833 (len 21)`
- Sensitive endpoints: `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`

