# Config

The mod's settings are in `config/minecraftmod-common.toml`. On a server, edit the server's copy. In single-player you can also change them in-game via **Mods → System: Hunter's Awakening → Config**.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `statPointsPerLevel` | 3 | 0–100 | Free stat points per level-up |
| `dailyPushUps` | 25 | 1–10,000 | Push-ups in the Daily Quest |
| `dailySitUps` | 25 | 1–10,000 | Sit-ups in the Daily Quest |
| `dailySquats` | 25 | 1–10,000 | Squats in the Daily Quest |
| `dailyRunBlocks` | 2,000 | 1–100,000 | Blocks to run in the Daily Quest |
| `dailyRewardPoints` | 3 | 0–100 | Stat points for finishing the Daily Quest |
| `dailyRewardGold` | 1,000 | 0–1,000,000 | Gold for finishing the Daily Quest |
| `penaltySeconds` | 240 | 10–3,600 | How long you must survive in the Penalty Zone |

The file also has `logDirtBlock`, `magicNumber`, `magicNumberIntroduction` and `items`. They're left over from the mod template and do nothing in the game.

## Data packs

- **Quests:** `data/<namespace>/quest/*.json`. See [Quests](../system/quests.md#custom-quests-data-packs).
- **Random Box loot:** `data/minecraftmod/loot_table/gameplay/random_box.json`
