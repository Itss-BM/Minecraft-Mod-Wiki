# Status, Level & Stats

Press ++v++ to open the **Status Window**. It shows your name, level, XP, job, title, HP and MP, your five stats and your free **Ability Points**.

<div class="system-window"><span class="sw-title">LEVEL UP!</span>[You have reached level 2.]</div>

## Levels and XP

| | |
|---|---|
| Starting point | Level 1, every stat at **10**, 0 XP |
| XP to the next level | **100 × your current level** (level 1 → 2 needs 100, level 9 → 10 needs 900) |
| Total XP to reach level L | 50 × L × (L − 1). Level 10 = 4,500 XP · level 40 = 78,000 XP · level 70 = 241,500 XP |
| Points per level | **3** free stat points (changeable in the [config](../reference/config.md)) |
| On level-up | HP and MP refill completely, with a **LEVEL UP!** pop-up |
| Max level | None |

Your level, stats, gold, skills and shadows are **kept when you die**.

### Where XP comes from

- **Killing hostile monsters.** XP = half the monster's max HP (at least 1). Gold = 10 × that XP. A 20-HP zombie gives 10 XP and 100 gold; [Baran](../bestiary.md) gives 350 XP and 3,500 gold. Monsters inside gates have more HP, so they are worth more. See the [Bestiary](../bestiary.md).
- **Clearing dungeons:** a lump sum for everyone inside when the boss dies ([table](../gates/index.md#rewards)).
- **Quests:** story chapters, the Emergency Quest and data-pack quests.
- **Party members** within 32 blocks get half of every kill's XP.

## Stats

A stat only starts to matter **above 10**, so a fresh player plays like vanilla Minecraft. Spend points in the Status Window (click **+**) or with `/sl stat <name>`.

| Stat | Each point above 10 gives |
|---|---|
| **STR** Strength | +0.2 attack damage (+1 per 5 points) · +2% block-breaking speed |
| **AGI** Agility | +0.5% movement speed · +1% attack speed |
| **VIT** Vitality | +0.5 max health (one heart per 4 points) · +0.1 armour toughness |
| **INT** Intelligence | **+10 max MP** · +0.1 MP per second · more shadows out at once |
| **PER** Perception | No effect yet (planned: critical hits and sensing enemies) |

!!! tip "What to spend points on"
    - **Melee build:** STR first, then AGI for attack speed, and some VIT.
    - **Skill/shadow build:** INT. Every skill costs MP, and the number of shadows you can have out is **2 + INT ÷ 5**.
    - PER does nothing yet, so leave it alone for now.

## HP and MP

| | Formula | At the start |
|---|---|---|
| Max HP | 20 + 0.5 × (VIT − 10), plus class and title bonuses | 20 (10 hearts) |
| Max MP | 10 × INT | 100 |
| MP regeneration | 0.5 + 0.1 × INT per second, plus class bonus (Mage +1, Healer +0.5) | 1.5 / s |

The MP bar sits at the top left of the screen. HP uses the normal Minecraft hearts.

## Hunter rank

Your rank is measured from your level at a **Mana Measuring Device**:

| Rank | <span class="rank e">E</span> | <span class="rank d">D</span> | <span class="rank c">C</span> | <span class="rank b">B</span> | <span class="rank a">A</span> | <span class="rank s">S</span> |
|---|---|---|---|---|---|---|
| Level | 1–9 | 10+ | 25+ | 40+ | 55+ | 70+ |

Your rank only goes up when you **get measured again**. See [Ranks & the Association](../hunters/association.md).
