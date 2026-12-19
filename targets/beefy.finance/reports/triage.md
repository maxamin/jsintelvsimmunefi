# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 5
- Hosts with a critical/high finding: 3

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | beefy.finance | 3969 | high | high 96, medium 8, low 3 | 21 | 0 |
| 2 | app.beefy.finance | 359 | critical | critical 1, medium 22, low 13 | 0 | 0 |
| 3 | snapshot.beefy.finance | 304 | critical | critical 1, medium 20 | 1 | 0 |
| 4 | docs.beefy.finance | 11 | low | low 1 | 2 | 0 |
| 5 | vote.beefy.finance | 0 | none | — | 0 | 0 |

## beefy.finance — risk 3969 (high)

- Score: findings 3929 + endpoints 40 + exposure 0
- Top findings:
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...Zu5W (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
  - [high] hardcoded_secret: `aws-...EBQS (len 34)`
- Sensitive endpoints: `/188e83011db859b30f0b32c7dcd02fa1.svg`, `/InternalLink`, `/articles/back-to-our-beefy-bnb-chain-roots/`, `/articles/introducing-bevelo-beefy-s-latest-escrowed-token/`, `/articles/offering-true-transparency-with-beefy-s-treasury-dashboard/`, `/articles/tokenized-stocks/`, `/static/0c4cd54c07d70d49232facdf3e0ea789/37523/cover.png`, `/static/0c4cd54c07d70d49232facdf3e0ea789/b3608/cover.png`, `/static/0c4cd54c07d70d49232facdf3e0ea789/eee22/cover.png`, `/static/147703e2facd65b91e8315f965142bf1/37523/q2-20.png`, `/static/147703e2facd65b91e8315f965142bf1/90359/q2-20.png`, `/static/212233867ac92fa9c9ddcae7586c11b7/37523/kava_deploy.png`, `/static/212233867ac92fa9c9ddcae7586c11b7/eee22/kava_deploy.png`, `/static/212233867ac92fa9c9ddcae7586c11b7/f4281/kava_deploy.png`, `/static/26b709684696f30ac2fa2fc738cc62d3/37523/24-12.png` (+6 more)

## app.beefy.finance — risk 359 (critical)

- Score: findings 359 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 61 (len 19)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...e 10 (len 36)`
  - [medium] prototype_pollution: `dyna...e 18 (len 36)`
  - [medium] prototype_pollution: `dyna...e 26 (len 36)`
  - [medium] prototype_pollution: `dyna...e 34 (len 36)`
  - [medium] prototype_pollution: `dyna...e 38 (len 36)`
  - [medium] prototype_pollution: `dyna...e 39 (len 36)`
  - [medium] prototype_pollution: `dyna...e 41 (len 36)`
  - [medium] prototype_pollution: `dyna...e 50 (len 36)`

## snapshot.beefy.finance — risk 304 (critical)

- Score: findings 300 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 42 (len 19)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
  - [medium] prototype_pollution: `dyna...e 17 (len 36)`
  - [medium] prototype_pollution: `dyna...e 25 (len 36)`
  - [medium] prototype_pollution: `dyna...e 33 (len 36)`
  - [medium] prototype_pollution: `dyna...e 37 (len 36)`
  - [medium] prototype_pollution: `dyna...e 38 (len 36)`
  - [medium] prototype_pollution: `dyna...e 40 (len 36)`
  - [medium] prototype_pollution: `dyna...e 41 (len 36)`
  - [medium] prototype_pollution: `dyna...e 42 (len 36)`
- Sensitive endpoints: `/assets/BIFI-TOKEN-7c3429a2.svg`

## docs.beefy.finance — risk 11 (low)

- Score: findings 3 + endpoints 8 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...ook- (len 135)`
- Sensitive endpoints: `/beefy-products/beefy-escrowed-tokens`, `/ecosystem/bifi-token`

## vote.beefy.finance — risk 0 (none)

- Score: findings 0 + endpoints 0 + exposure 0

