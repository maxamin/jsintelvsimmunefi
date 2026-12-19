# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.pact.fi | 792 | critical | critical 1, high 1, medium 51, low 34 | 42 | 0 |

## app.pact.fi — risk 792 (critical)

- Score: findings 752 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...ne 6 (len 14)`
  - [high] hardcoded_secret: `aws-...mQyB (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 8 (len 35)`
- Sensitive endpoints: `/api/v1/admin/analytics/block`, `/api/v1/admin/analytics/entity?kind={}&id=${encodeURIComponent`, `/api/v1/admin/analytics?chain={}&window=${r`, `/api/v1/admin/contracts`, `/api/v1/admin/contracts?chain={}`, `/api/v1/admin/farms?chain={}`, `/api/v1/admin/kanban`, `/api/v1/admin/kanban/cards`, `/api/v1/admin/kanban/cards?id={}`, `/api/v1/admin/kanban/comments`, `/api/v1/admin/kanban/comments?cardId={}`, `/api/v1/admin/kanban/comments?id={}`, `/api/v1/admin/kanban/import`, `/api/v1/admin/kanban/labels`, `/api/v1/admin/kanban/labels?id={}` (+27 more)

