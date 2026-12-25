# What the mission part covers

Everything in a scenario file that is script and setup and not map, as records, and back into a file. All paths below are in the `CODE` folder of the source release.

```blood
let read = blood_alert.classic.mission.Script.read(blood_alert.classic.ini.Document.parse(bytes)?)
for problem in read.problems { /* problem.section, problem.key, problem.flaw, problem.text */ }
let trigger = read.script.triggers[0].clone()
if trigger.then.value is .Team(n) { /* read.script.teams[n] */ }
read.script.write(mut document)?
```

`classic/example/mission.blood` uses every public function and is meant to be copied from.

- **A place in a list is the original's number.** Teams, triggers and houses stand in the order of the file and of the catalog, none is ever left out, and `Value.number` gives the number the original would hold.
- **A reference that is there can be followed.** `.Team(n)`, `.Trigger(n)`, `.Waypoint(n)`, `.Flag(n)`, `.Text(n)` and `.Cell(n)` are always inside their lists. All else is `.Absent` and listed as a problem. A waypoint can still be one the scenario gives no cell. That is listed too.
- **Problems never stop the reading.** Lines that the settings file itself lost are in `Document.problems`.

## Functions

| Original | Here |
|---|---|
| SCENARIO.CPP `Read_Scenario_INI`, the parts on [Basic], houses, teams, triggers and briefing | `Script.read` |
| `Write_Scenario_INI`, the same parts | `Script.write` |
| `Read_Scenario_INI`, the money carried over | `Basic.carried_over` |
| `Fill_In_Data`, triggers with "Allow Win" | `Trigger.is_holding_win`. The game counts them for each house |
| `Fill_In_Data`, the lists of triggers | `Trigger.attach` says which lists a trigger goes in. The game keeps the lists |
| `Set_Scenario_Name` from parts | `FileName.text` |
| `Set_Scenario_Name` from a name | `scenario_number` |
| `Disect_Scenario_Name` | `FileName.parse` |
| `Do_Win`, the name of the next scenario without a choice on the map | `FileName.sequel` |
| INI.CPP `Get_TextBlock` as the briefing uses it, MISSION.INI | `briefing`, `Script.briefing` |
| HOUSE.CPP `HouseClass::Read_INI`, `Write_INI`, `HouseStaticClass` | `HouseSetup`, `HouseSetup.new`, `tech`, `limits`, `wits` |
| CCINI.CPP `Get_Owners`, `Put_Owners` | `HouseSetup.allies` |
| TEAMTYPE.CPP `Read_INI`, `Fill_In`, `Write_INI`, `Build_INI_Entry` | `Team`, inside `Script.read` and `Script.write` |
| TEAMTYPE.CPP, the lookup of members | `Kind.from_name` |
| TRIGTYPE.CPP `Read_INI`, `Fill_In`, `Write_INI`, `Build_INI_Entry` | `Trigger`, inside `Script.read` and `Script.write` |
| TEVENT.CPP and TACTION.CPP `Read_INI`, `Build_INI_Entry` | `Cause`, `Effect` |
| `TriggerTypeClass::Attaches_To` | `Trigger.attach` |
| TRIGGER.CPP `Spring`, how events and actions combine | `Trigger.fires`, `Trigger.forced` |
| TACTION.CPP, the actions on teams | `Trigger.teams` |
| REINF.CPP `_Create_Group`, `_Need_To_Take`, `_Consists_Only_Of_Infantry`, `Do_Reinforcements` | `Team.arrival`, `Kind.loan`, `Kind.way` |
| DISPLAY.CPP `Calculated_Cell` | `Gate.nearest`, `Gate.cells` |
| EXPAND.CPP `ExpandNames`, `Expansion_Dialog` | `expansion_files`, `expansion_number` |
| SESSION.CPP `Is_Mission_Counterstrike`, `Is_Mission_Aftermath`, and the choice of a disc in `Read_Scenario_INI` | `Release.of_file` |

## Entries

| Section | Entry | Here |
|---|---|---|
| Basic | Name | `title`, 43 letters |
| Basic | Player | `player` |
| Basic | Intro, Brief, Action, Win, Lose | `intro`, `brief`, `action`, `win`, `lose` |
| Basic | Theme | `theme` |
| Basic | CarryOverMoney, CarryOverCap | `carry_over_share`, `carry_over_cap` |
| Basic | Percent | `base_percent` |
| Basic | ToCarryOver, ToInherit, TimerInherit | `is_carried_over`, `is_inheriting`, `is_clock_inherited` |
| Basic | CivEvac, EndOfGame, NoSpyPlane, SkipScore | `is_civilian_evacuation`, `is_last`, `has_no_spy_plane`, `is_score_skipped` |
| Basic | OneTimeOnly, SkipMapSelect, TruckCrate, FillSilos, Official | `is_one_time_only`, `is_map_choice_skipped`, `is_truck_crate`, `is_money_in_silos`, `is_official` |
| Basic | NewINIFormat | `Reading.format`. Always written as 3 |
| each house | TechLevel, Credits, IQ, Edge, PlayerControl, Allies | `tech_level`, `credits`, `iq`, `edge`, `is_player_controlled`, `allies` |
| each house | MaxBuilding, MaxUnit, MaxInfantry, MaxVessel | `max_buildings`, `max_units`, `max_infantry`, `max_vessels` |
| each house | Firepower, Groundspeed, Airspeed, Armor, ROF, Cost, BuildTime | Rules. `Script.write` leaves them |
| TeamTypes | each line | `Team` |
| Trigs | each line | `Trigger` |
| Briefing | all lines | `Script.briefing` |
| Waypoints | 0 to 100 | Only looked at to see which are set. `Field.waypoints` has them |

## Formats

| Format | Team type | Event | Action |
|---|---|---|---|
| 0 | Five flags of their own, a part that counts for nothing after the origin, the trigger at the end | Six parts: the event, two for nothing, the team's name, the value, one for nothing | Team and trigger by name. The trigger can come later in the file |
| 1 | As 0 | The event and one number, the team's or the value | As 0 |
| 2 and up | One number for the flags, the trigger after the origin | The event, the team's number, the value | The action, the team's and the trigger's number, the value |

Format 3 differs from 2 in the map alone. `Script.write` writes format 3, so a document with an older map needs its map put in again as well.

A type beside an event, an action or a step is in the low 8 bits of its number, and a sound in the low 16. The original keeps the types and a whole number in the same place, sets that number to -1 first, and compiles its lists to the smallest size that holds them (the makefile does not ask for more). A line that means house 1 can so say -255.

## Where the match takes over

`Team.arrival` tells who comes, in what order, who rides in what, whether they go back, by land, sea or air, and from which edge or waypoint. The game decides:

- whether there is room for more units at all. What can't be made is missing from the group
- which kinds carry passengers. That is a rule, and `Team.arrival` asks for it
- whether a building or a vehicle near the waypoint lets infantry out, and whether an ant hill is there
- which cell of `Gate.cells` is free and passable, and where to start along the edge when no waypoint says so
- whether an airfield is free for a plane to stay
- the way aircraft face, by chance

`Trigger.fires` is told which events hold. The game finds that out (`TEventClass::operator()`), carries out the actions (`TActionClass::operator()`), counts what a semi-persistent trigger still hangs on, and removes or resets it after that.

## Differences from the original

Where the original stops, or reads memory that isn't its own:

- A line that ends too soon gives a record with 0 or none for what is missing.
- A house, team, trigger, waypoint, flag, text or cell that isn't there is none.
- An unknown player's house is Greece.
- An unknown first member of a team is left out as any other is. The original stops there when more follow, keeps empty places, and reads the other members as steps.
- Members past 5 and steps past 20 are dropped.
- A format under 0 is read as the newest.

Where it goes on in a way that no record here can hold, all listed as problems:

- An unknown event is no event. In the original it always holds, though nothing asks for it unless the other event does.
- An unknown way for the two events to go together is `Only`. In the original such a trigger goes off only when it is forced.
- Credits that don't fit in 32 bits are cut to the most that does.
- The two pieces of music called quiet (-3) and pick another (-2) have no member in the catalog and are absent.
- The number beside an event or action that needs none is dropped.

Writing:

- The limit on money carried over is written as it is. The original writes a hundredth of it, which it reads back as it stands.
- The share of money is written with three digits rounded up, so that it reads back the same.
- A tech level of 1, the limits of a house and the houses of many player games are written whenever they are set. The original leaves them out, so they read back differently.
- Other entries in [Basic] and in the sections of houses stay. The original clears them.
- `Script.write` refuses a script that would not read back the same, and `Document.write` refuses a line of more than 127 letters, which a team with many steps can reach.

File names:

- `FileName.parse` gives none for a name of another form. The original takes any other letter for Greece, for the west, or for a variation past the last.
- Lower case counts as upper case. In the original that differs from function to function.

## Not here

- **The largest number of team types and trigger types.** It is a rule (`TeamType` and `TrigType` in [Maximums]). The original drops team types past it and stops at triggers past it.
- **Whether a scenario's digest has to match.** The original refuses one that does not, except for many player maps 1 to 24. `Document.digest` and `scenario_number` say what is needed.
- **Picking a direction and a variation by chance**, which needs to know the files that are there.
- **Which scenarios the campaign map offers** (MAPSEL.CPP), and the text of tutorial lines.
- **Objects carried over between missions**, and starting the clock that is inherited.
- **Special deliveries** (`Create_Special_Reinforcement`, `Create_Air_Reinforcement`), which are made by powers during a match and by no record of a scenario.
- **Which team the computer makes next** (`Suggested_New_Team`).
- **The scenario editor**: dialogs, and lines of text that describe a trigger or a team.
