# Controls & Commands

## Keys

You can rebind every key under **Options → Controls → Key Binds → Solo Leveling**.

| Key | Action |
|---|---|
| ++v++ | **Status Window**: level, stats, HP/MP, title. The button in its top-left corner opens the System Inventory |
| ++j++ | **Quest Window**: Daily Quest, story chapter, other quests |
| ++k++ | **Skill Window**: all skills you know; put active skills into slots |
| ++z++ ++x++ ++c++ ++r++ | Cast the skill in **slot 1 / 2 / 3 / 4** |
| ++b++ | **System Shop**: buy and sell for gold |
| ++u++ | **Shadow Window**: your shadow army |
| ++g++ | **Call / recall** all your shadows |
| ++h++ | Switch the shadows' **command** (Follow → Attack → Guard) |
| ++o++ | **Hunter Window**: party, guild and hiring NPC hunters |
| ++n++ | Show or hide **monster nameplates** |

!!! note
    All keys except ++n++ work only when no other screen is open.

## Daily-quest moves

The Daily Quest exercises use the **sneak** key. Each press counts as one rep; holding it down does not count more.

| Exercise | How |
|---|---|
| Push-up | Stand on the ground, **look down**, press sneak |
| Sit-up | Stand on the ground, **look up**, press sneak |
| Squat | Stand on the ground, **look straight ahead**, press sneak |
| Running | **Sprint** on the ground (riding doesn't count) |

## Commands for everyone

Every command starts with `/sl`.

| Command | What it does |
|---|---|
| `/sl status` | Shows your status in chat. While you have free points, each stat gets a clickable **[+]** |
| `/sl stat <str\|agi\|vit\|int\|per>` | Spends one free point on that stat |
| `/sl title set <wolf_assassin\|overcame_adversity\|none>` | Wears a title you have unlocked |
| `/sl party invite <player>` · `accept` · `leave` · `kick <player>` · `list` | [Parties](../hunters/parties-guilds.md) |
| `/sl guild create <name>` · `invite <player>` · `accept` · `leave` · `kick <player>` · `info` · `storage` | [Guilds](../hunters/parties-guilds.md) |
| `/sl story off` · `on` | Leaves or resumes the [story campaign](../system/quests.md#the-story-campaign) |
| `/sl association` | Tells you where this world's **Hunter Association** is |
| `/sl class` | Opens the class choice again if you haven't picked a class yet |
| `/sl jobchange accept` | Accepts the Job Change offer (same as clicking **[Accept]** in chat) |
| `/sl opening accept` · `decline` | Answers the System in the opening |

## Operator commands

These need operator permission (cheats on, or `/op`). They are meant for testing and server admins.

| Command | What it does |
|---|---|
| `/sl level set <1-1000>` | Sets your level (XP back to 0; stat points unchanged) |
| `/sl xp add <n>` · `/sl gold add <n>` · `/sl points add <n>` | Gives XP, gold or free stat points |
| `/sl mana set <n>` | Sets your MP |
| `/sl title unlock <id>` | Unlocks a title |
| `/sl notify <text>` | Shows a System pop-up |
| `/sl quest complete` · `reset` | Completes or resets today's Daily Quest |
| `/sl quest give <id>` · `drop <id>` | Starts or removes a quest, e.g. `minecraftmod:first_hunt` |
| `/sl penalty start` · `stop` | Starts or ends the Penalty Zone |
| `/sl story chapter <1-14>` | Jumps to a story chapter |
| `/sl gate open <e\|d\|c\|b\|a\|s\|red> [white_tiger\|hunters\|knights]` | Opens a gate 10 blocks ahead, optionally claimed by an NPC guild |
| `/sl gate double` · `castle` · `jeju` | Goes straight into the Double Dungeon, Demon Castle or Jeju Island |
| `/sl gate leave` · `close` · `break` | Leaves the dungeon; removes or breaks gates within 64 blocks |
| `/sl opening start` · `skip` | Restarts or skips the opening |
