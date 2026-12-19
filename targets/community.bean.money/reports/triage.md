# JSIntel Triage — hosts that matter, ranked

- Hosts ranked: 1
- Hosts with a critical/high finding: 1

| Rank | Host | Risk | Max sev | Findings | Sensitive eps | Services |
|---:|---|---:|---|---|---:|---:|
| 1 | community.bean.money | 175 | high | high 3, low 9 | 7 | 0 |

## community.bean.money — risk 175 (high)

- Score: findings 147 + endpoints 28 + exposure 0
- Top findings:
  - [high] dangerous_eval: `eval...ne 2 (len 14)`
  - [high] hardcoded_secret: `priv...---- (len 46)`
  - [high] hardcoded_secret: `priv...---- (len 46)`
  - [low] reflected_param_candidate: `para...bc1a (len 135)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
  - [low] reflected_param_candidate: `para...82e1 (len 135)`
  - [low] prototype_pollution: `nest...ne 1 (len 69)`
  - [low] reflected_param_candidate: `para...82e1 (len 135)`
  - [low] reflected_param_candidate: `para...82e1 (len 135)`
  - [low] prototype_pollution: `nest...ne 2 (len 69)`
- Sensitive endpoints: `/_next/image?url=https%3A%2F%2Fassets.super.so%2F24ee9048-bc34-4e20-87bc-190b6da4b7a3%2Fimages%2F19ae5b7d-741d-4295-bc1a-e447377f385f%2Ffavicon.ico&amp;w=32&amp;q=75`, `/_next/image?url=https%3A%2F%2Fassets.super.so%2F24ee9048-bc34-4e20-87bc-190b6da4b7a3%2Fimages%2F39bf29a3-2de6-4fb5-869b-c6b3ac9a3d3a%2Ffavicon.ico&amp;w=32&amp;q=75`, `/_next/image?url=https%3A%2F%2Fassets.super.so%2F24ee9048-bc34-4e20-87bc-190b6da4b7a3%2Fimages%2F6febbf92-d193-48ec-82e1-8df7da0e3f4f%2Ffavicon.ico&amp;w=32&amp;q=75`, `/_next/image?url=https%3A%2F%2Fassets.super.so%2F24ee9048-bc34-4e20-87bc-190b6da4b7a3%2Fimages%2Fdd11033a-79ac-4f60-a164-b3cec0147e66%2Ffavicon3.ico&amp;w=32&amp;q=75`, `/api/membership/logout`, `/api/password`, `/recordings/s1e17-xtoken-terminal`

