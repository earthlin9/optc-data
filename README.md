# ONE PIECE Treasure Cruise data

**Browse it on [optc.wiki](https://optc.wiki)**, the OPTC wiki this data is pulled for.

The master data of ONE PIECE Treasure Cruise (Global, English), straight from the
game: units, skills, evolutions, limit breaks, Pirate Rumble, quests, events,
summons, materials and ships. One JSON file per game table, updated automatically
within a few hours of each game update.

Only the game's own tables are here. Nothing is worked out or added on top, and
there is no art or audio.

## About optc.wiki

[optc.wiki](https://optc.wiki) is a fan-made wiki for One Piece Treasure Cruise by
E9 Studio, built on this data. It is one fast place to look up every character's
Special, Captain Ability, Sailor Abilities, Support, Potentials and stats, and to
plan Pirate Rumble teams. Names, stats, skills and art come from the game's own
files, so they match what you see in the game, and pages update as soon as the
game does.

- [Characters](https://optc.wiki/en/characters): every unit, with its skills, stats,
  evolutions and limit break, and where to get it
- [Tier list](https://optc.wiki/en/tier-list): captains, crew, support and Pirate
  Rumble
- Pirate Rumble: every character's [Rumble kit and cost](https://optc.wiki/en/rumble-characters),
  a [team builder](https://optc.wiki/en/rumble-builder) and the
  [current top 100 teams](https://optc.wiki/en/rumble-ranking)
- [Sugo-Fests](https://optc.wiki/en/sugo-fests), [ships](https://optc.wiki/en/ships),
  [materials](https://optc.wiki/en/materials), the [Main Story islands](https://optc.wiki/en/story),
  the [Medal Exchange](https://optc.wiki/en/exchange) and the game's [notices](https://optc.wiki/en/notices)

## Layout

| Path | What |
|---|---|
| `data/<Table>.json` | One game table: a JSON array, one row per line, sorted by the game's own key (`serverId_`, `uniqueId_`, `questId_`...). Table and column names are the game's own. |
| `data/<Table>/<NNN>.json` | A table too big for one file, in parts. Read them in order. |
| `version.json` | The game's master data version and app version, and each table's row count. |

Text columns that hold JSON (rules, buffs, drop lists) are written as JSON objects,
not strings. Times are unix seconds.

Two columns are left out because they change on rows the game didn't touch: `id_`,
the client's own row number (it shifts when rows are added, and no table refers to
it), and `updateTimestamp_`, which the game rewrites in bulk. Without them, each
commit shows only what the update really changed.

## Joining tables

- A unit is `MstCharacter_`. `serverId_` is the game's own unit number, which every
  other table and the game's assets use. `id_` is only a row number.
- `logbookId_` is the Character Log number players know.
- Skills join on the unit's skill id columns: `leaderSkillId_` to `MstLeaderSkill_`,
  `abilityId_` to `MstAbility_`, and so on.

The commit history is a changelog: each commit is one game update.

## Notice

ONE PIECE Treasure Cruise and its data belong to © Eiichiro Oda/Shueisha, Toei
Animation and Bandai Namco Entertainment Inc. This is an unofficial fan project,
not affiliated with or endorsed by them.
