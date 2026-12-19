# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | dash.instadapp.io | 217 | high | high 3, low 19 | 444 | 0 |

## dash.instadapp.io — risk 217 (high)

- Score: findings 177 + endpoints 40 + exposure 0
- Top findings:
  - [high] hardcoded_secret: `[web...---- (len 146)`
  - [high] hardcoded_secret: `priv...---- (len 50)`
  - [high] dangerous_eval: `Func...ne 1 (len 18)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
  - [low] prototype_pollution: `nest...e 30 (len 70)`
  - [low] prototype_pollution: `nest... 211 (len 71)`
  - [low] prototype_pollution: `nest... 336 (len 71)`
  - [low] prototype_pollution: `nest... 368 (len 71)`
  - [low] prototype_pollution: `nest... 217 (len 71)`
  - [low] prototype_pollution: `nest... 219 (len 71)`
- Sensitive endpoints: `/Authorize`, `/AuthorizeAlertmanager`, `/AuthorizeAlertsource`, `/InternalEvents`, `/admin`, `/admin/access`, `/admin/api`, `/admin/authentication`, `/admin/authentication/:provider`, `/admin/authentication/ldap`, `/admin/extensions`, `/admin/general`, `/admin/ldap-sync-status`, `/admin/ldap/`, `/admin/ldap/reload` (+429 more)

