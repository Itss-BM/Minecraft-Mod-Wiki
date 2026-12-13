# Quests & Story

Press ++j++ for the **Quest Window**. Quest pop-ups appear at the top of the screen:

<div class="system-window"><span class="sw-title">QUEST</span>[You have received a new quest: The Weakest Hunter]</div>

## Quest types

| Type | What it is |
|---|---|
| **Daily Quest** | "Preparation to Become Powerful": a workout every real-world day. Skip it and you go to the Penalty Zone. [Tutorial →](../tutorials/daily-quest.md) |
| **Story (Main)** | The 14-chapter campaign below |
| **Emergency Quest** | Appears when traitor hunters turn on you |
| **Secret Quest** | "Courage of the Weak", in the [opening](../tutorials/double-dungeon.md) |
| **Job Change Quest** | Offered at level 40. [Tutorial →](../tutorials/job-change.md) |

## The Daily Quest in short

| Goal | Default |
|---|---|
| Push-ups | 25 |
| Sit-ups | 25 |
| Squats | 25 |
| Running | 2,000 blocks |

- **Reward:** full HP and MP, **3 stat points, 1,000 gold and a Random Box**.
- **Bonus:** do **double** of every goal and you also get a **Demon Castle Key** (once a day).
- **Resets:** at **real-world midnight** (server clock).
- **If you skip it:** the next day starts with the [Penalty Zone](../tutorials/daily-quest.md#the-penalty-zone).

## The story campaign

After the opening, the story leads you through the anime's arcs one chapter at a time. Each chapter opens with a title card. You can pause it with `/sl story off` and continue with `/sl story on`.

| # | Chapter | Goals | Reward |
|---|---|---|---|
| 1 | The Weakest Hunter | Get measured at the Association · clear any dungeon | 200 XP · 1,000 gold |
| 2 | Reawakening | Reach level 5 · travel 2,000 blocks | 300 XP · 3 points |
| 3 | Instant Dungeon | Kill 10 Steel-Fanged Raikans · kill the Blue Venom-Fanged Kasaka | 3,000 gold · D-Rank Instant Dungeon Key |
| 4 | Dungeon & Lizards | Clear a C-rank or higher dungeon · defeat a traitor | 1,000 XP · 8,000 gold |
| 5 | Dungeon & Prisoners | Reach level 20 · clear 2 C-rank or higher dungeons | 5 points · 5,000 gold |
| 6 | Yoo Jinho's Raid Party | Partner with Yoo Jinho · get paid by him 3 times | 2,000 XP · 10,000 gold |
| 7 | Job Change | Become a Necromancer · raise 3 shadows | 3,000 XP · 5 points |
| 8 | Red Gate | Kill an Ice Bear · kill Baruka | 4,000 XP · 10 points |
| 9 | Demon Castle | Kill Cerberus | 5,000 XP · 30,000 gold |
| 10 | Retesting Rank | Get measured at rank S | 10 points · 20,000 gold |
| 11 | The Hunters Guild's Gate | Fight beside Cha Hae-In · clear an A-rank or higher dungeon | 6,000 XP · 50,000 gold |
| 12 | Return to the Demon Castle | Kill the Demon King Baran | 10,000 XP · 10 points |
| 13 | Jeju Island | Kill the Ant King | 15,000 XP · 20 points |
| 14 | Recruitment | Found your own guild | 5,000 XP · 100,000 gold |

!!! tip
    "Clear a dungeon" means you are **inside** when its boss dies. Your party or hired hunters can land the last hit.

## Emergency Quest

<div class="system-window"><span class="sw-title">EMERGENCY QUEST</span>Kill the enemies who want to kill you</div>

Hired hunters sometimes turn traitor after a boss dies, and traitor parties can ambush you. The System then tells you to defeat all of them.

- **Reward:** 800 XP and 2 stat points **per traitor**.
- The Association also pays a **bounty** for each one.

## Custom quests (data packs)

Quests are JSON files in `data/<namespace>/quest/`. Goals can be `kill`, `collect`, `travel`, `level`, `rank`, `clear`, `job` and `signal`. Rewards can be `xp`, `gold`, `points`, `items` and `title`. The mod ships **First Hunt** (`minecraftmod:first_hunt`: kill 3 Raikans, carry 5 bones, travel 500 blocks → 300 XP, 500 gold, 2 Healing Potions). Nothing starts it automatically, so an operator has to give it with `/sl quest give minecraftmod:first_hunt`.
