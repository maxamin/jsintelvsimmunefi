# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | config.safe.astar.network | 73 | high | high 1, low 3 | 6 | 0 |

## config.safe.astar.network — risk 73 (high)

- Score: findings 49 + endpoints 24 + exposure 0
- Top findings:
  - [high] dangerous_eval: `Func...ne 2 (len 18)`
  - [low] reflected_param_candidate: `para...xt=/ (len 39)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
- Sensitive endpoints: `/accounts/login/?next=/`, `/static/drf-yasg/swagger-ui-dist/oauth2-redirect.html`, `/static/drf-yasg/swagger-ui-dist/swagger-ui-bundle.js`, `/static/drf-yasg/swagger-ui-dist/swagger-ui-standalone-preset.js`, `/static/drf-yasg/swagger-ui-dist/swagger-ui.css`, `/static/drf-yasg/swagger-ui-init.js`

