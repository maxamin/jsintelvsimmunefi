# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 4
- Hosts with a critical/high finding: 2

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | bsx.fi | 340 | critical | critical 2, medium 14 | 0 | 0 |
| 2 | loan.bsx.fi | 278 | critical | critical 1, high 3, medium 3 | 7 | 0 |
| 3 | docs.bsx.fi | 226 | medium | medium 12, low 22 | 29 | 0 |
| 4 | rustdocs.bsx.fi | 60 | medium | medium 2 | 112 | 0 |

## bsx.fi — risk 340 (critical)

- Score: findings 340 + endpoints 0 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 9 (len 35)`
  - [medium] prototype_pollution: `dyna...e 17 (len 36)`
  - [medium] prototype_pollution: `dyna...e 25 (len 36)`
  - [medium] prototype_pollution: `dyna...e 33 (len 36)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] taint_to_sink: `loca...ne 1 (len 30)`

## loan.bsx.fi — risk 278 (critical)

- Score: findings 250 + endpoints 28 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func...ne 2 (len 18)`
  - [high] hardcoded_secret: `[../...b3rb (len 92)`
  - [high] hardcoded_secret: `aws-...b3rb (len 34)`
  - [high] taint_to_sink: `loca...ne 2 (len 43)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] taint_to_sink: `loca...ne 2 (len 39)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `/AccountId.js`, `/AccountIndex.js`, `/AccountSelector.scss`, `/GraphQLError.mjs`, `/account.js`, `/accounts/index.js`, `/graphql`

## docs.bsx.fi — risk 226 (medium)

- Score: findings 186 + endpoints 40 + exposure 0
- Top findings:
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 2 (len 35)`
- Sensitive endpoints: `/accounts`, `/cn/create_account`, `/cn/img/create-account/create_account.jpg`, `/cn/img/create-account/metadata.jpg`, `/cn/tokenomics`, `/create_account`, `/de/create_account`, `/de/img/create-account/create_account.jpg`, `/de/img/create-account/metadata.jpg`, `/de/img/tokenomics/distribution.jpg`, `/de/img/tokenomics/vestings.jpg`, `/de/tokenomics`, `/es/create_account`, `/es/img/create-account/create_account.jpg`, `/es/img/create-account/metadata.jpg` (+14 more)

## rustdocs.bsx.fi — risk 60 (medium)

- Score: findings 20 + endpoints 40 + exposure 0
- Top findings:
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
  - [medium] prototype_pollution: `dyna...ne 1 (len 35)`
- Sensitive endpoints: `../../../settings.html`, `../../basilisk_runtime/struct.GenesisConfig.html`, `../../common_runtime/type.AccountId.html`, `../../dyn_clone/sealed/struct.Private.html`, `../../frame_system_rpc_runtime_api/trait.AccountNonceApi.html`, `../../memory_db/struct.HashKey.html`, `../../sc_client_api/backend/struct.KeyIterator.html`, `../../sc_keystore/enum.Error.html`, `../../sc_service/config/struct.Configuration.html`, `../../settings.html`, `../../sp_consensus_aura/sr25519/type.AuthorityId.html`, `../../sp_keystore/type.SyncCryptoStorePtr.html`, `../../sp_session/trait.SessionKeys.html`, `../../sp_storage/struct.StorageKey.html`, `../../sp_storage/struct.TrackedStorageKey.html` (+97 more)

