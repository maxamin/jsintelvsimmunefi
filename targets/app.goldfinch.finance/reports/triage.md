# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.goldfinch.finance | 734 | critical | critical 3, high 2, medium 20, low 38 | 17 | 0 |

## app.goldfinch.finance — risk 734 (critical)

- Score: findings 694 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `[web...ureL (len 114)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 39)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/GraphQLError.mjs`, `/_next/static/chunks/pages/account-cd985534ab12ec25.js`, `/_next/static/chunks/pages/dashboard-899680e225e2a335.js`, `/account`, `/account-button`, `/api/gfi-grants?account=`, `/graphql`, `/graphql/generated`, `/graphql/subscriptions`, `/internal/focus-sentinel.js`, `/internal/hidden.js`, `/internal/open-closed.js`, `/internal/portal-force-root.js`, `/internal/stack-context.js`, `/users` (+2 more)

