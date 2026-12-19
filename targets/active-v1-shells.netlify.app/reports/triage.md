# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | active-v1-shells.netlify.app | 203 | critical | critical 1, high 1, medium 2, low 1 | 65 | 0 |

## active-v1-shells.netlify.app — risk 203 (critical)

- Score: findings 163 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] hardcoded_secret: `high...h"}} (len 32)`
- Sensitive endpoints: `/authCipher`, `/authereum-bd7dee80.js`, `/internal/AsyncSubject`, `/internal/BehaviorSubject`, `/internal/Notification`, `/internal/Observable`, `/internal/ReplaySubject`, `/internal/Scheduler`, `/internal/Subject`, `/internal/Subscriber`, `/internal/Subscription`, `/internal/SwitchBase`, `/internal/config`, `/internal/observable/ConnectableObservable`, `/internal/observable/bindCallback` (+50 more)

