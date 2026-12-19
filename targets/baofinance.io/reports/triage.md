# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 2
- Hosts with a critical/high finding: 2

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.baofinance.io | 833 | critical | critical 3, high 6, medium 28, low 3 | 1 | 0 |
| 2 | www.baofinance.io | 312 | critical | critical 2, medium 7, low 2 | 9 | 0 |

## app.baofinance.io — risk 833 (critical)

- Score: findings 829 + endpoints 4 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [high] taint_to_sink: `loca...ne 1 (len 43)`
  - [high] hardcoded_secret: `aws-...MQ18 (len 34)`
  - [high] hardcoded_secret: `aws-...SDYk (len 34)`
  - [high] hardcoded_secret: `aws-...MQ18 (len 34)`
  - [high] hardcoded_secret: `aws-...Dg4V (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/graphql`

## www.baofinance.io — risk 312 (critical)

- Score: findings 276 + endpoints 36 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
  - [low] reflected_param_candidate: `para...q=75 (len 73)`
- Sensitive endpoints: `/_next/image?url=%2Fimages%2Flogos%2FAura.avif&amp;w=3840&amp;q=75`, `/_next/image?url=%2Ftokens%2FETH.png&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FbaoBTC-pink.svg&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FbaoETH-pink.svg&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FbaoUSD-pinksvg.svg&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FrETH.png&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FsUSDe.webp&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FweETH.webp&amp;w=128&amp;q=75`, `/_next/image?url=%2Ftokens%2FwstETH.png&amp;w=128&amp;q=75`

