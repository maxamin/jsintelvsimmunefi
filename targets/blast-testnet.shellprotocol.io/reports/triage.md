# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | blast-testnet.shellprotocol.io | 218 | high | high 3, medium 6, low 6 | 5 | 0 |

## blast-testnet.shellprotocol.io — risk 218 (high)

- Score: findings 198 + endpoints 20 + exposure 0
- Top findings:
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [high] hardcoded_secret: `[web...ureL (len 120)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna... 172 (len 37)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] taint_to_sink: `loca...ne 2 (len 45)`
  - [medium] taint_to_sink: `loca... 172 (len 41)`
  - [medium] taint_to_sink: `loca...ne 2 (len 37)`
  - [low] hardcoded_secret: `md5_...5213 (len 32)`
- Sensitive endpoints: `/accountant-bg.9221a3b7a02e080a491fc5fb2b0d919d.png`, `/accountant.4dc016546f11018f8421e7db1283a7d5.png`, `/users/123`, `/users/456`, `https://staging-points-api.shellprotocol.io/points/prices/current`

