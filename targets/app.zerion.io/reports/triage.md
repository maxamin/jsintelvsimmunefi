# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | app.zerion.io | 5434 | critical | critical 10, high 12, medium 200, low 638 | 220 | 0 |

## app.zerion.io — risk 5434 (critical)

- Score: findings 5394 + endpoints 40 + exposure 0
- Top findings:
  - [critical] dangerous_eval: `Func... 566 (len 20)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...ne 3 (len 18)`
  - [critical] dangerous_eval: `Func...e 31 (len 19)`
  - [critical] dangerous_eval: `Func...e 42 (len 19)`
  - [critical] taint_to_sink: `loca...e 31 (len 43)`
  - [critical] dangerous_eval: `Func...ne 1 (len 18)`
  - [critical] dangerous_eval: `Func...e 58 (len 19)`
  - [critical] dangerous_eval: `eval...e 12 (len 15)`
  - [critical] dangerous_eval: `Func...e 16 (len 19)`
- Sensitive endpoints: `/assets/KeyboardShortcut-Bi25vP3i.js`, `/assets/MotionConfig-DfzKiyuU.js`, `/assets/NotificationSettingsButton-CDgr7thD.js`, `/assets/SettingsRow-p3xOt8A5.js`, `/assets/configured-chains-BfQ8ESmR-nU7SpZF_.js`, `/assets/export-UanTGQ0V.js`, `/assets/exportHistoryProgressStore-Uh5N1NKR.js`, `/assets/exports-CPusikLJ-Cs50klnC.js`, `/assets/getSendTokenFormSearch-D6t42-SF.js`, `/assets/maxBy-m08jwtx1.js`, `/assets/resolveTokenValue-Dd1uwrtD.js`, `/assets/root-BoFXUgdf.js`, `/assets/roundTokenValue-BA2B1RZG.js`, `/assets/settings-BbhyQE8d.js`, `/assets/settings-e4LNSubg.js` (+205 more)

