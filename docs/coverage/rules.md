# Rules

`Rules.standard()` starts from the traits in the source and lays our numbers over them. The files called `rules/balance_*.blood` hold every number the release leaves to its missing rules file. Those are original to Blood Alert, as are all player-facing names in `rules/titles.blood`. [Our numbers](../balance.md) lists them.

`Rules.apply(file)` lays a rules file of the original's kind over the rules, and `Rules.read(scenario)` does the same with the rules a parsed scenario brings. The original does not look for `[MultiplayerDefaults]` in a scenario, so neither does this. Both return what the file said in vain, with a reason for each. The game applies a player's `rules.ini`, and over it the rules a mission brings, for as long as that mission lasts. The original lays the player's file down again before each mission, which scales the speed of the vortex once more. Here it is laid once.

In the last column "On purpose" is a choice that stays, and "Left out" is something the original has and this game does not.

| Original | In | Left out, or different on purpose |
|---|---|---|
| `RULES.CPP` | The general settings with the source's own defaults, crate odds, and every key of a rules file. A warhead without `Verses`, a kind of ground, a difficulty, the crate prizes, `Incoming` and two keys of `[Aftermath]` start over from plain values when a file has their section, as in the original. With `FineDiffControl` a mission, and a computer in a skirmish, has five steps of difficulty in place of three. In the two between, `Light` and `Tough`, the player has the normal handicap, and all others are held back or helped as on an easy or a hard game | Left out: what a few keys do, listed below. On purpose: how some values are read, below too. `[ThemeControl]` is read by the same reader, `rules/read_themes.blood`, and is no part of `Rules`, on purpose: music is for each player's own ear, so a save, a recording or a match between machines never asks for the same. What it does is in `app.md`. The add-on's fractions have the values the source plainly means, since its own come out as whole numbers |
| `IDATA.CPP` | All 26 soldiers, how many pictures each has of a pose, `Read_INI` | On purpose: where a pose lies in a picture file and the color tables of civilians, since the drawings are ours. Pips are in `view.md`, voices in `app.md` |
| `UDATA.CPP` | All 22 vehicles, `Read_INI` | On purpose: number of sides, lists of pictures and shifts for drawing, since the drawings are ours: see `kiln.md` |
| `BDATA.CPP` | All 87 buildings, cells filled, exits, moving pictures, `Read_INI` | On purpose: number of sides, overlap lists and picture flags, which only the original's drawing needs |
| `AADATA.CPP` | All 7 aircraft | On purpose: number of sides and the flag for a rotor of its own, since the drawings are ours |
| `VDATA.CPP` | All 7 ships | |
| `TECHNO.CPP`, `TechnoTypeClass` | Defaults of the constructor, `Read_INI` | On purpose: `Image` takes the picture of another kind, on the field and on the build strip: a soldier's for a soldier, a building's for a building, any other's for the rest. The original takes any file name. A scenario comes too late for it, as in the original, except in the original for buildings that have a picture for each kind of land |
| `ADATA.CPP` | All 80 animations | On purpose: where the source counts frames in a picture that is not in the release, the count is ours |
| `ODATA.CPP`, `SDATA.CPP`, `TDATA.CPP` | All overlays, smudges, trees and other terrain with the cells they block | On purpose: overlap lists and radar flags, since the drawings and the radar are ours: see `ground.md` |
| `HDATA.CPP` | House names and neutral edges, both sides, `Read_INI` | On purpose: file suffixes, since no file is found by them. Colors are in `view.md`, voices in `app.md` |
| `WEAPON.CPP`, `WARHEAD.CPP`, `BBDATA.CPP` | Every weapon, warhead and shot by name, `Read_INI`. What it says of the look of a shot (`Image`, `Rotates`, `Frames`, `Translucent`, `UnderWater`, `Inviso`, `Shadow`) is how the shot is drawn: see `kiln.md` | On purpose: all their numbers are ours, since the source holds only empty defaults. Ours say `Rotates=yes` for every shot whose model has a front. `Image` of a shot takes the name of another shot, and `none` for no picture, where the original takes any file name. A scenario comes too late for it, as in the original |
| `CONST.CPP` | Crate odds, names of missions, crates and armor | Left out: the list of films, since the release has none |
| `INFANTRY.CPP`, `MasterDoControls` | How fast a pose runs and whether it can be cut short | |
| `MISSION.CPP`, `MissionControlClass` | The conduct each mission allows, `Read_INI` | On purpose: its values are ours |

## Different on purpose when reading a rules file

| Key | The original | Here | Why |
|---|---|---|---|
| `Strength` above 65535, `ROT` of a shot above 255 | Starts again from 0: 70000 gives 4464, and 256 gives a missile that can't turn | Stops at 65535 and at 255 | The number was meant to be big. Below 0 both count down from the top, as in the original |
| `Name` | Room for 24 names. The rest show no name or a wrong one | Every kind can be named | It is a limit of memory. The first file to name a kind is the one that counts, as in the original |
| `Speed` left out | The present speed is scaled to percent and back, and can lose a little each time | It stays | A file that says nothing about speed should not change it |
| `Image` left out of a shot's section | The shot has no picture from then on | It keeps the picture it has | Whoever changes only how a shot flies still wants to see it |
| `Image` of a shot with an unknown name | No picture | It keeps the picture it has, and the player is told | The names are of files that the release does not have, and the shot would vanish without a word |
| `Prerequisite` with a building past the 32nd, such as `FACF` | Shifts a 32-bit number too far, which its language leaves undefined | The building gets a bit of its own. No house ever has it, so what needs it can't be built | There is nothing defined to follow |
| `[MultiplayerDefaults]` | Each opening of the setup sets `CaptureTheFlag` anew | The keys say how the setup starts. What the player chose for flags before is kept and counts more | The options keep it |
| `NamedCivilians` | Off, a civilian or a village house shows no name, even if a file gives it one | One that a file names shows it. The oil pump has a name in any case | Whoever writes a name wants it read |
| `[Maximums]` | `Players` sets the most players, and most of the rest sizes memory | `Unit`, `Building`, `Infantry` and `Vessel` are taken: a computer player stops at a sixth of each, its aircraft at a sixth of `Unit`, unless a scenario sets its own. `Players` and the other sizes are listed as of no use | Seats are set by the map, and there is no memory to size |

## Read, and without effect

These keys are read and kept, and nothing goes by them. The player is not told.

| Key | In the original |
|---|---|
| `BaseSizeAdd`, `ChronoTechLevel`, `FlashLowPower`, `BuildDelay` of a difficulty, `Proximity` of a shot | Without effect as well |
| `MovieTime` | How long the film gets that the Windows build records from its own screen, a tool of its makers for finding faults. There is no such recorder here, so there is nothing for it to set |
| `Gigundo` of a shot | Which cells are drawn again under a large shot. The whole field is drawn for every picture here, and a shot is drawn from five cells outside the view on, further than the largest reaches. So it comes to the same |

## Limits

The original takes any number that fits its memory, and can come to grief over it. Here every number is held to what a match can multiply and add up, far beyond any sensible use, and the player is told which number the game goes by. Nothing a rules file says, and no rule in a scenario, ends the program or makes it hang.

| Number | Held to |
|---|---|
| Any number without a line of its own | A million either way |
| `Cost`, `ROF`, `Arm`, crate odds and numbers, money, delays in ticks, `MinDamage`, `MaxDamage` | 0 to a million |
| `Strength`, `RepairStep`, `URepairStep` | 0 to 65535 |
| `Power` | 100,000 either way |
| `Storage` | 0 to 100,000 |
| `Points`, `Spread`, `GoldValue`, `GemValue` | 0 to 10,000 |
| `BailCount`, `Frames`, `InfantryBaseMult` | 0 to 1,000 |
| `Ammo` | -1, which never runs out, to 1,000 |
| `OreTruckRate` | 1 to 1,000 |
| `ROT` | 0 to 255 |
| `CrateMinimum`, `CrateMaximum` | 0 to 255 |
| `Range`, `GuardRange`, `OreNearScan`, `OreFarScan` | 128 cells, across the largest map |
| `Sight`, `Passengers`, `BadgerBombCount` | 0 to 100 |
| `Gravity` | 1 to 100 |
| `GapRadius` | 0 to 64 cells |
| `FireSupress` | 16 cells |
| `MessageDelay` | 40, with which a message stays ten minutes. With 0 none can be read, as in the original |
| `BridgeStrength` | 1 to a million |
| `ConditionRed`, `ConditionYellow` | The whole |
| Edges of houses and difficulties, `GameSpeedBias` | A hundred times over |
| In a scenario: `Credits`, `TechLevel`, `MaxUnit` and its like | Fifty million, 1,000, a million |

Shares multiplied on top of each other stop at a billion, a house's money at fifty million in cash and as much in ore, and a wide blast at the edge of the map.

`app/odd_rules_tests.blood` sets every key to the largest number, the smallest, 0, 1 and a word, by itself, all at once and in mixtures, and plays a crowded match and a mission by it.

## Which fields are whose

| Type | From the source | Ours |
|---|---|---|
| Every kind | Short name, where shots leave it, `is_nominal`, `is_selectable`, `is_legal_target`, `is_insignificant`, `is_immune`, `is_turret_equipped` | Name shown, cost, strength, armor, sight, speed, turn rate, tech level, prerequisites, owners, points, weapons, ammo, passengers, guard range, `is_crew`, `is_cloakable`, `is_self_healing`, `is_exploding` |
| Infantry | Launch frames, pictures of each pose, `is_female`, `is_crawling`, `is_civilian`, `is_crushable`, `is_scanner` | `is_capture`, `is_bomber`, `is_dog`, `is_fraidy_cat` |
| Units | Death animation, turret offset, `is_crusher`, `is_harvester`, `is_crate_goodie`, `is_radar_equipped`, `is_lock_turret`, `is_jammer`, `is_gapper` | Tracks or wheels, `is_no_fire_while_moving` |
| Buildings | Size, cells filled, exits, what it makes, first facing, moving pictures, `is_fake`, `is_wall` | Power, drain, storage, `adjacent`, `is_base`, `is_bibbed`, `is_captureable`, `is_powered`, standing on water |
| Aircraft | `is_fixed_wing`, `is_rotor_equipped`, home, landing speed | None beyond every kind |
| Vessels | Death animation, turret offset, `is_scanner` | None beyond every kind |
| Weapons, warheads, shots | Names and order | Everything else |
| Animations | Size, biggest frame, delay, first frame, loop, damage, sound, successor, all flags | Frame count where the source says -1 |
| Overlays, terrain, smudges | Everything | None |
| Ground | None | Speeds and where building is allowed |
| Difficulties | None | All three |
