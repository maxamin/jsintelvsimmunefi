# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | brand.wpengine.com | 219 | critical | critical 1, medium 1, low 23 | 40 | 0 |

## brand.wpengine.com — risk 219 (critical)

- Score: findings 179 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `eval...ne 1 (len 14)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [low] form_without_csrf_token: `POST...ield (len 66)`
  - [low] reflected_param_candidate: `para...port (len 85)`
  - [low] form_without_csrf_token: `POST...ield (len 59)`
  - [low] hardcoded_secret: `high...D975 (len 32)`
  - [low] form_without_csrf_token: `POST...ield (len 66)`
  - [low] reflected_param_candidate: `para...port (len 85)`
  - [low] form_without_csrf_token: `POST...ield (len 59)`
  - [low] form_without_csrf_token: `POST...ield (len 66)`
- Sensitive endpoints: `/?redirectToken=`, `/?redirectToken=F7BE1C42-54F8-4F51-8CC3A99B9F242C2B`, `/?redirectToken=app.js`, `/?redirectToken=manifest`, `/?redirectToken=resource.css`, `/api/internal/brand/theme/style-sheet?touch-point=SIGN_IN_PAGE&v=997742bb529b9249ce89ab69944861e10ca90dfb72f5ec481739d7ac49d31bd0da2f133a613b51be4b7e4927b97b0156`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=0fuBsisXeOvfOQHKx1SkOxtpxZnEttVjvfN0j6vFA6jdLuwcJ6LeysfpFTwinz2zliefcpPpeJsnbSipkqzzBA%3D%3D&expiry=1792550848259`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=3kKbEzq1nOReqhApqFlB%2BofHvzs1Kcz1kDI409kTlJXlwIPLMJ%2FjvUI9VfOW%2FHjnRjGgKqKGwAXRcdIl52ELDA%3D%3D&expiry=1792550847579`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=40P0F6HSRsnPFe5UQKkwdLtb68cY%2B8y8n8HLMP9FSjeu97HUdBlMtN6KjGBjTDqh4mbogCLKg%2BGF%2B0tEvRNgDQ%3D%3D&expiry=1792550848407`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=9X4Xbh482mqXzmZfrrtG%2Bi1Ujoz4HLu17ADTjkgNxGZB%2F8y2ZM5lMrMiYaM01H5qvr2qOp%2BAxnJvmAOQ69RRBA%3D%3D&expiry=1792550847570`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=DkTn3rY%2FlP%2FC7jex61lhL%2BJNuU9EnGgMYDYTR8GVbuFjKnILn5F5J6udLbR6tcUHmlTqKVHVyX7VVA4oQgILBg%3D%3D&expiry=1792550847577`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=E6CwVf61mpMxAMhiBM8upFSlK2pF1QWkv1tInpzOYCuPHKcIf1stVUDVUzMExEVsrpctxIiu1ZMw0CMgdV4NCg%3D%3D&expiry=1792550854620`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=GW6VNOz%2BY1ow8r1Zvkb0x7wtWyAbV3vT6wBAl8Nt4uYmseRvNizIdkGbIRuVvoSW1HR0bgWyWwIojPB8IEq0Ag%3D%3D&expiry=1792550847672`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=HDpcJdwJqpHkht0K01U9ChPHDDFMQwSLqDM9mMgmvVX9wyV%2FsX3GXzDXNU7G%2FaqHsgqmqHkm8MCKxZptt98JCg%3D%3D&expiry=1792550848306`, `/files/ba884b79-caed-41e0-81b2-0b5f3d897345?version=a0b1ec4b&account_id=4A8DCCFF-6575-48D7-B98C9E1A6E0F42D8&signature=KIaT6HMMGxCogLY4QMpkzfKb8EvN9gIHbzs19VA7P98HkbsUy4Ol0sUN68aPPE%2BW57DZOjzgb%2F7J%2B%2FsNgoI3Dg%3D%3D&expiry=1792550848271` (+25 more)

