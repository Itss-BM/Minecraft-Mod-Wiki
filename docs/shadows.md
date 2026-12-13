# Shadow Army

<div class="system-window"><span class="sw-title">ARISE</span>[Extraction successful: Igris has become your shadow.]</div>

Once you've become a **Necromancer** through the [Job Change](tutorials/job-change.md), you can raise the monsters you defeat as **shadows**: loyal, purple-tinted copies that fight for you.

## Shadow Extraction

| | |
|---|---|
| **Which monsters** | Any **hostile** monster, killed by **you or one of your shadows**, including the mod's bosses. Also hunters who **betrayed** you. Not creepers, the Ender Dragon, the Wither, animals or villagers |
| **Corpse lifetime** | **20 seconds** in black haze |
| **Range** | Within **6 blocks**, and only your own corpses |
| **Tries** | **3** per corpse; after the third failure it crumbles to ash |
| **Cost** | **20 MP** per try (1 s cooldown) |
| **Chance per try** | 1 − (monster's max HP ÷ (30 + 8 × your level)), **halved for bosses**, always between 5% and 95% |

**Examples of the chance:**

- An Armored Knight (50 HP) at level 40: 1 − 50 ÷ 350 ≈ **86%**.
- Baran (700 HP, boss) at level 70: (1 − 700 ÷ 590) is below zero, so the chance is the minimum **5%**.

Level up before you go after a boss you want to keep.

A successful extraction summons the new shadow right away, for free, if you have room.

## Shadow ranks

Shadows rank up by **getting kills**. Each rank makes them stronger and costs more MP to call. When a shadow ranks up, it heals fully.

| Rank | Total kills | HP & damage | MP to call | MP to reform |
|---|---|---|---|---|
| Normal | 0 | ×1.00 | 5 | 10 |
| Elite | 20 | ×1.25 | 8 | 15 |
| Knight | 60 | ×1.50 | 11 | 20 |
| Elite Knight | 150 | ×1.75 | 14 | 25 |
| Commander | 400 | ×2.00 | 17 | 30 |
| Marshal | 1,000 | ×2.25 | 20 | 35 |

**Starting rank:**

- **Normal:** most monsters.
- **Elite:** monsters with 40+ HP.
- **Knight:** monsters with 100+ HP, and all bosses.

Kills still count from 0, so a shadow that starts at Knight needs 150 total kills to become an Elite Knight.

## Named shadows

| Shadow | How you get it |
|---|---|
| ![](assets/icons/igris_spawn_egg.png){.icon} **Igris** | Arise him at the end of the [Job Change](tutorials/job-change.md). Starts at **Knight** rank |
| ![](assets/icons/ant_king_spawn_egg.png){.icon} **Beru** | Kill the **Ant King** yourself in the [Jeju Island raid](tutorials/jeju-island.md) and Arise him. Starts at **Elite Knight** rank |

Give any other shadow a name in the Shadow Window (up to 24 characters). Fans of the anime name their Ice Bear *Tank*, their High Orc Shaman *Tusk* and their Wyvern *Kaisel*.

!!! info "Risen hunters"
    A traitor hunter you raise keeps their **role and rank**. A risen healer still heals your party, and a risen tank still draws aggro.

## Commands and controls

| Key | Action |
|---|---|
| ++g++ | If any shadows are out: recall them all. Otherwise, call shadows (in list order) up to your limit, paying each one's call cost |
| ++h++ | Switch the army's command |
| ++u++ | **Shadow Window**: every shadow with its rank, kills and state, plus **Call / Recall** and **Rename** buttons |

| Command | Behaviour |
|---|---|
| **Follow** | Stay within 4 blocks of you; teleport to you if more than 24 blocks away |
| **Attack** | Like Follow, and also attack any hostile within 20 blocks |
| **Guard** | Hold the spot where they stood; attack hostiles within 10 blocks |

In every mode, shadows attack whatever **hurt you** or whatever **you hit** in the last 10 seconds.

## Limits and reforming

- **Shadows out at once:** 2 + INT ÷ 5 (rounded down). INT 10 → 4, INT 20 → 6, INT 50 → 12.
- When a shadow falls, it **reforms at your side after 3 seconds**, paying its reform cost. With too little MP it waits ("Needs MP").
- Shadows can't hurt you or each other, never despawn, are fire-resistant, and drop no loot or XP.
- They're recalled when you log out or change dimension. Your army is **kept when you die**.

## Shadow Exchange

Kill Demon King **Baran** yourself to learn **Shadow Exchange** (50 MP, 30 s cooldown): swap places with the shadow you're looking at, otherwise your farthest shadow. Send a shadow ahead on **Attack** and then swap to it, or put one on **Guard** at a doorway and swap back to it when a fight goes badly.

!!! note
    Changing dimension yourself recalls all your shadows, so after a portal trip, call them out again before you swap.
