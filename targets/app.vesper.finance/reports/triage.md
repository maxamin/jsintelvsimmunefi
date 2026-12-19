# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.vesper.finance | 937 | critical | critical 5, high 2, medium 29, low 9 | 11 | 0 |

## app.vesper.finance — risk 937 (critical)

- Score: findings 897 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `aws-...4zMz (len 34)`
  - [high] hardcoded_secret: `aws-...pMM6 (len 34)`
  - [medium] postmessage_missing_origin: `wind...ne 1 (len 63)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 39)`
- Sensitive endpoints: `/base/pools?nextInternalLocale=en&amp;sort=earning-rate-asc`, `/base/pools?nextInternalLocale=en&amp;sort=my-deposits-asc`, `/base/pools?nextInternalLocale=en&amp;sort=name-asc`, `/base/pools?nextInternalLocale=en&amp;sort=pool-deposits-asc`, `/eth/pools?nextInternalLocale=en&amp;filter=conservative`, `/eth/pools?nextInternalLocale=en&amp;filter=grow`, `/eth/pools?nextInternalLocale=en&amp;sort=earning-rate-asc`, `/eth/pools?nextInternalLocale=en&amp;sort=my-deposits-asc`, `/eth/pools?nextInternalLocale=en&amp;sort=name-asc`, `/eth/pools?nextInternalLocale=en&amp;sort=pool-deposits-asc`, `/v1/register/notifications`

