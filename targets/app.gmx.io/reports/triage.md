# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 2
- Hosts with a critical/high finding: 2

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.gmx.io | 6318 | critical | critical 6, high 12, medium 500, low 66 | 302 | 0 |
| 2 | v1.app.gmx.io | 2976 | critical | critical 8, high 14, medium 151, low 22 | 164 | 0 |

## app.gmx.io — risk 6318 (critical)

- Score: findings 6278 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func... 763 (len 20)`
  - [critical] dangerous_eval: `Func...1514 (len 21)`
  - [critical] dangerous_eval: `Func...e 59 (len 19)`
  - [critical] dangerous_eval: `Func...e 14 (len 19)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [high] hardcoded_secret: `[../...v0SL (len 107)`
  - [high] hardcoded_secret: `[../...qFzI (len 107)`
  - [high] hardcoded_secret: `[../...v0SL (len 107)`
  - [high] hardcoded_secret: `[../...qFzI (len 107)`
- Sensitive endpoints: `/Account.js`, `/AccountNotFoundScreen-DhcKHa7w.mjs`, `/AccountPnlSummarySkeletonStructure`, `/AuthenticateWithWalletScreen-knEi68EB.mjs`, `/Authenticator.js`, `/Authorization.js`, `/AuthorizationTempo.js`, `/GraphQLError.mjs`, `/account-events/:account?`, `/accounts`, `/accounts/:account`, `/accounts/utils/parseAccount.js`, `/accounts/utils/publicKeyToAddress.js`, `/api/upload`, `/api/user` (+287 more)

## v1.app.gmx.io — risk 2976 (critical)

- Score: findings 2936 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 8 (len 18)`
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [critical] dangerous_eval: `Func...e 45 (len 19)`
  - [critical] dangerous_eval: `Func...e 80 (len 19)`
  - [critical] dangerous_eval: `Func... 764 (len 20)`
  - [critical] dangerous_eval: `Func... 814 (len 20)`
  - [critical] dangerous_eval: `Func...e 44 (len 19)`
  - [critical] dangerous_eval: `Func...e 51 (len 19)`
  - [high] hardcoded_secret: `[../...qnps (len 97)`
  - [high] hardcoded_secret: `[../...fQ0C (len 111)`
- Sensitive endpoints: `/AccountPnlSummarySkeletonStructure`, `/GraphQLError.mjs`, `/accounts`, `/accounts/`, `/accounts/:account`, `/accounts/utils/parseAccount.js`, `/accounts/utils/publicKeyToAddress.js`, `/accounts?`, `/api/upload`, `/api/user`, `/graphql`, `/internal/constants`, `/internal/debug`, `/internal/hidden.js`, `/internal/identifiers` (+149 more)

