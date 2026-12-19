# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 10
- Hosts with a critical/high finding: 7

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | portal.astar.network | 2638 | critical | critical 9, high 9, medium 120, low 46 | 12 | 0 |
| 2 | burndrop-poc.astar.network | 792 | critical | critical 1, high 2, medium 57, low 2 | 9 | 0 |
| 3 | lockdrop.astar.network | 383 | critical | critical 1, high 5, medium 4, low 1 | 17 | 0 |
| 4 | safe.astar.network | 306 | critical | critical 2, medium 7 | 9 | 0 |
| 5 | gas.astar.network | 254 | critical | critical 1, high 3, medium 1 | 6 | 0 |
| 6 | docs.astar.network | 183 | critical | critical 1, medium 5, low 7 | 3 | 0 |
| 7 | astar.network | 146 | high | high 1, medium 7 | 9 | 0 |
| 8 | studio.astar.network | 7 | low | low 1 | 1 | 0 |
| 9 | forum.astar.network | 3 | low | low 1 | 0 | 0 |
| 10 | yoki.astar.network | 0 | none | — | 0 | 0 |

## portal.astar.network — risk 2638 (critical)

- Score: findings 2598 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 8 (len 18)`
  - [critical] dangerous_eval: `Func... 201 (len 20)`
  - [critical] dangerous_eval: `Func... 218 (len 20)`
  - [critical] dangerous_eval: `Func... 219 (len 20)`
  - [critical] dangerous_eval: `Func... 220 (len 20)`
  - [critical] dangerous_eval: `Func... 251 (len 20)`
  - [critical] dangerous_eval: `Func... 258 (len 20)`
  - [critical] dangerous_eval: `eval... 537 (len 16)`
  - [critical] dangerous_eval: `Func... 538 (len 20)`
  - [high] hardcoded_secret: `aws-...A0GS (len 34)`
- Sensitive endpoints: `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`, `/v1/token/price/`, `/v1/{}/nft/owned/{}?pageKey=1&pageSize=100`, `/v1/{}/token/tvl/1`

## burndrop-poc.astar.network — risk 792 (critical)

- Score: findings 756 + endpoints 36 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...e 59 (len 19)`
  - [high] taint_to_sink: `loca...1263 (len 46)`
  - [high] taint_to_sink: `loca...1469 (len 46)`
  - [medium] postmessage_missing_origin: `wind...1226 (len 66)`
  - [medium] postmessage_missing_origin: `wind...1228 (len 66)`
  - [medium] postmessage_missing_origin: `wind...1240 (len 66)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...e 22 (len 36)`
  - [medium] prototype_pollution: `dyna...e 23 (len 36)`
  - [medium] prototype_pollution: `dyna...e 35 (len 36)`
- Sensitive endpoints: `/v1/account/{}/balance`, `/v1/account/{}/history`, `/v1/convert/tokens`, `/v1/profile/account`, `/v1/profile/account/{}`, `/v1/profile/reverse/{}`, `/v1/profile/suggestions/{}`, `/v1/sessions/{}`, `/v1/sessions/{}/revoke`

## lockdrop.astar.network — risk 383 (critical)

- Score: findings 343 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `[../...gfT9 (len 92)`
  - [high] hardcoded_secret: `[../...ureL (len 60)`
  - [high] hardcoded_secret: `aws-...gfT9 (len 34)`
  - [high] hardcoded_secret: `aws-...ureL (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] taint_to_sink: `loca...ne 2 (len 38)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/AccountId.js`, `/AccountIndex.js`, `/account`, `/account.js`, `/accounts`, `/accounts/index.js`, `/authCipher`, `/internal/animate`, `/internal/streams/BufferList`, `/internal/streams/async_iterator`, `/internal/streams/buffer_list`, `/internal/streams/destroy`, `/internal/streams/from`, `/internal/streams/state`, `/internal/streams/stream` (+2 more)

## safe.astar.network — risk 306 (critical)

- Score: findings 270 + endpoints 36 + exposure 0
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
- Sensitive endpoints: `/_next/static/chunks/pages/settings-63361f329a2594f4.js`, `/_next/static/chunks/pages/user-settings-077edb97c3824a8d.js`, `/account`, `/account/page`, `/account/route`, `/apps/open?safe=&amp;appUrl=https%3A%2F%2Fapps.safe.protofire.io%2Ftx-builder`, `/settings`, `/user-settings`, `/welcome/accounts`

## gas.astar.network — risk 254 (critical)

- Score: findings 230 + endpoints 24 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `[../...zxwB (len 132)`
  - [high] hardcoded_secret: `[../...zxwB (len 92)`
  - [high] hardcoded_secret: `aws-...zxwB (len 34)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
- Sensitive endpoints: `/AccountId.js`, `/AccountIndex.js`, `/GraphQLError.mjs`, `/account.js`, `/accounts/index.js`, `/graphql`

## docs.astar.network — risk 183 (critical)

- Score: findings 171 + endpoints 12 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...e 27 (len 36)`
  - [medium] prototype_pollution: `dyna...e 31 (len 36)`
  - [medium] prototype_pollution: `dyna...e 38 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] reflected_param_candidate: `para...ndex (len 136)`
  - [low] reflected_param_candidate: `para...less (len 84)`
  - [low] hardcoded_secret: `high...ass= (len 32)`
  - [low] reflected_param_candidate: `para...bile (len 80)`
- Sensitive endpoints: `/Users/suguruseo/Documents/Astar`, `/accounts`, `/graphql`

## astar.network — risk 146 (high)

- Score: findings 110 + endpoints 36 + exposure 0
- Top findings:
  - [high] hardcoded_secret: `aws-...A0GS (len 34)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 8 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 3 (len 35)`
- Sensitive endpoints: `/blog/astar-network-s-350-million-token-burn-is-complete-44/`, `/blog/astar-network-unveils-astar-surge-a-pre-deposit-campaign-by-key-soneium-projects-driving-ecosystem-growth-160/`, `/blog/astr-dynamic-tokenomics-update-194/`, `/blog/launching-astar-studio-a-developer-console-with-a-200-k-grant-program-24/`, `/blog/tokenomics-3-0-233/`, `/ja/blog/astar-network-unveils-astar-surge-a-pre-deposit-campaign-by-key-soneium-projects-driving-ecosystem-growth-160/`, `/ja/blog/tokenomics-3-0-234/`, `/ko/blog/astar-network-unveils-astar-surge-a-pre-deposit-campaign-by-key-soneium-projects-driving-ecosystem-growth-160/`, `/ko/blog/tokenomics-3-0-235/`

## studio.astar.network — risk 7 (low)

- Score: findings 3 + endpoints 4 + exposure 0
- Top findings:
  - [low] cloud_bucket_reference: `gcs:....png (len 74)`
- Sensitive endpoints: `/config.env.365f645576e6074b.js`

## forum.astar.network — risk 3 (low)

- Score: findings 3 + endpoints 0 + exposure 0
- Top findings:
  - [low] reflected_param_candidate: `para...ing} (len 70)`

## yoki.astar.network — risk 0 (none)

- Score: findings 0 + endpoints 0 + exposure 0

