# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 4
- Hosts with a critical/high finding: 3

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.bean.money | 1672 | critical | critical 7, high 1, medium 84, low 24 | 5 | 0 |
| 2 | community.bean.money | 815 | critical | critical 3, medium 49, low 3 | 4 | 0 |
| 3 | bean.money | 459 | critical | critical 2, medium 12, low 33 | 40 | 0 |
| 4 | docs.bean.money | 6 | low | low 2 | 0 | 0 |

## app.bean.money — risk 1672 (critical)

- Score: findings 1652 + endpoints 20 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 534 (len 20)`
  - [critical] dangerous_eval: `Func... 635 (len 20)`
  - [critical] dangerous_eval: `Func... 642 (len 20)`
  - [critical] dangerous_eval: `eval...1204 (len 17)`
  - [critical] dangerous_eval: `eval...1228 (len 17)`
  - [critical] dangerous_eval: `Func...1235 (len 21)`
  - [critical] dangerous_eval: `Func...1276 (len 21)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 6 (len 35)`
- Sensitive endpoints: `/graphql`, `/v1/config`, `/v1/session`, `/v1/session/challenge`, `/v1/session/verify`

## community.bean.money — risk 815 (critical)

- Score: findings 799 + endpoints 16 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
  - [medium] prototype_pollution: `dyna...e 23 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 4 (len 35)`
- Sensitive endpoints: `/_next/image?url=https%3A%2F%2Fassets.super.so%2F24ee9048-bc34-4e20-87bc-190b6da4b7a3%2Fimages%2F6febbf92-d193-48ec-82e1-8df7da0e3f4f%2Ffavicon.ico&amp;w=32&amp;q=75`, `/api/membership/logout`, `/api/password`, `/recordings/s1e17-xtoken-terminal`

## bean.money — risk 459 (critical)

- Score: findings 419 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 30)`
  - [medium] taint_to_sink: `loca...ne 1 (len 28)`
  - [medium] taint_to_sink: `loca...ne 1 (len 29)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/assets/uploads/b13.png`, `/assets/uploads/b14.png`, `/assets/uploads/b15.png`, `/assets/uploads/basin-beanfts.png`, `/assets/uploads/bean-logo-128.png`, `/assets/uploads/bean-lusd-curve-pool-announcement.png`, `/assets/uploads/bean-peg-mechanics.jpeg`, `/assets/uploads/bean-price-10.png`, `/assets/uploads/bean-siloed-lp.png`, `/assets/uploads/beanft-barn-raise.png`, `/assets/uploads/beanprice11.png`, `/assets/uploads/beanprice12.png`, `/assets/uploads/beansiloo.jpeg`, `/assets/uploads/beanstalk-pod-rate.png`, `/assets/uploads/beanstalk-weather.png` (+25 more)

## docs.bean.money — risk 6 (low)

- Score: findings 6 + endpoints 0 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...2Fgi (len 135)`
  - [low] reflected_param_candidate: `para...2Fgi (len 135)`

