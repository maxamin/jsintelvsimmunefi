# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | deactivated-v1.shellprotocol.io | 83 | high | high 1, low 1 | 65 | 0 |

## deactivated-v1.shellprotocol.io — risk 83 (high)

- Score: findings 43 + endpoints 40 + exposure 0
- Top findings:
  - [high] dangerous_eval: `eval...ne 2 (len 14)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
- Sensitive endpoints: `/authCipher`, `/authereum-bd7dee80.js`, `/internal/AsyncSubject`, `/internal/BehaviorSubject`, `/internal/Notification`, `/internal/Observable`, `/internal/ReplaySubject`, `/internal/Scheduler`, `/internal/Subject`, `/internal/Subscriber`, `/internal/Subscription`, `/internal/SwitchBase`, `/internal/config`, `/internal/observable/ConnectableObservable`, `/internal/observable/bindCallback` (+50 more)

