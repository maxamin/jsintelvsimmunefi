# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | brand.illuvium.io | 500 | critical | critical 2, medium 11, low 54 | 7 | 0 |

## brand.illuvium.io — risk 500 (critical)

- Score: findings 472 + endpoints 28 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func... 280 (len 20)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 30)`
  - [medium] taint_to_sink: `loca...ne 1 (len 28)`
  - [medium] taint_to_sink: `loca...ne 1 (len 29)`
- Sensitive endpoints: `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fbanner-arena.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-1.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-2.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-3.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-4.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-5.webp&amp;w=3840&amp;q=75`, `/_next/image?url=%2Fimages%2Fgames%2Farena%2Fwrong-sample-6.webp&amp;w=3840&amp;q=75`

