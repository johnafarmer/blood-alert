# What the catalog covers

Every type list the classic map, mission and rules files refer to, in the original's order and under its names, with the facts about map pieces and scripts that are built into the original. All paths below are in the `CODE` folder of the source release.

## Every list works the same way

For a list `X`:

| Call | Gives |
|---|---|
| `X.from_name(name)` | The member with this name. None for anything unknown, `<none>` and the empty text included |
| `X.from_number(number)` | The member with this number. None below 0 and past the end |
| `x.number()` | Its place in the original's list, from 0 |
| `x.name()` | Its name as the original writes it |
| `X.all()` | The whole list in order |

Each list also derives `std.arena.Ordinal`, so `std.arena.Arena<X, T>` is a table with one entry per member.

```blood
let kind = blood_alert.classic.catalog.Unit.from_name("4tnk") ?? .LightTank
let event = blood_alert.classic.catalog.Event.from_number(12) ?? .None
let needs = event.need()
```

`classic/example/catalog.blood` uses every public function here and is meant to be copied from. It is one part of a small program that exits 0 only if everything in it held. From the game's own folder:

```sh
blood build blood_alert.classic.example.main -o /tmp/classic-example && /tmp/classic-example
```

## The lists

| Original | Here | Count | Names from | Name lookup | File |
|---|---|---|---|---|---|
| `HousesType` in DEFINES.H | `House` | 20 | HDATA.CPP | `HouseTypeClass::From_Name` | `houses.blood` |
| `PlayerColorType` in DEFINES.H | `ColorScheme` | 11 | the constants | none in the original | `houses.blood` |
| `StructType` in DEFINES.H | `Building` | 87 | BDATA.CPP | `BuildingTypeClass::From_Name` | `buildings.blood` |
| `UnitType` in DEFINES.H | `Unit` | 22 | UDATA.CPP | `UnitTypeClass::From_Name` | `forces.blood` |
| `InfantryType` in DEFINES.H | `Infantry` | 26 | IDATA.CPP | `InfantryTypeClass::From_Name` | `forces.blood` |
| `VesselType` in DEFINES.H | `Vessel` | 7 | VDATA.CPP | `VesselTypeClass::From_Name` | `forces.blood` |
| `AircraftType` in DEFINES.H | `Aircraft` | 7 | AADATA.CPP | `AircraftTypeClass::From_Name` | `forces.blood` |
| `WeaponType` in DEFINES.H | `Weapon` | 43 | RULES.CPP `Heap_Maximums` | `Weapon_From_Name` | `weapons.blood` |
| `WarheadType` in DEFINES.H | `Warhead` | 9 | RULES.CPP `Heap_Maximums` | `CCINIClass::Get_WarheadType` | `weapons.blood` |
| `BulletType` in DEFINES.H | `Projectile` | 18 | BBDATA.CPP | `CCINIClass::Get_BulletType` | `weapons.blood` |
| `ArmorType` in DEFINES.H | `Armor` | 5 | CONST.CPP `ArmorName` | `Armor_From_Name` | `weapons.blood` |
| `SpecialWeaponType` in DEFINES.H | `SpecialWeapon` | 8 | CONST.CPP `SpecialWeaponName` | none in the original | `weapons.blood` |
| `OverlayType` in DEFINES.H | `Overlay` | 25 | ODATA.CPP | `OverlayTypeClass::From_Name` | `overlays.blood` |
| `CrateType` in DEFINES.H | `Crate` | 18 | CONST.CPP `CrateNames` | `Crate_From_Name` | `overlays.blood` |
| `SmudgeType` in DEFINES.H | `Smudge` | 15 | SDATA.CPP | `SmudgeTypeClass::From_Name` | `terrain.blood` |
| `TerrainType` in DEFINES.H | `Terrain` | 35 | TDATA.CPP | `TerrainTypeClass::From_Name` | `terrain.blood` |
| `TemplateType` in DEFINES.H | `Template` | 401 | CDATA.CPP | `TemplateTypeClass::From_Name` | `templates.blood` |
| `TheaterType` in DEFINES.H | `Theater` | 3 | CONST.CPP `Theaters` | `Theater_From_Name` | `ground.blood` |
| `LandType` in DEFINES.H | `Land` | 9 | RULES.CPP `Land_Types` | none in the original | `ground.blood` |
| `SpeedType` in DEFINES.H | `Speed` | 5 | RULES.CPP `Land_Types`, `Winged` named here | none in the original | `ground.blood` |
| `MissionType` in DEFINES.H | `Mission` | 23 | CONST.CPP `Missions` | `MissionClass::Mission_From_Name` | `missions.blood` |
| `TeamMissionType` in TEAMTYPE.H | `TeamMission` | 17 | TEAMTYPE.CPP `TMissions` | `TeamTypeClass::Mission_From_Name` | `missions.blood` |
| `QuarryType` in DEFINES.H | `Quarry` | 12 | CONST.CPP `QuarryName` | none in the original | `missions.blood` |
| `FormationType` in DEFINES.H | `Formation` | 9 | CONST.CPP `FormationName` | none in the original | `missions.blood` |
| `TEventType` in TEVENT.H | `Event` | 33 | TEVENT.CPP `EventText` | `Event_From_Name` | `triggers.blood` |
| `TActionType` in TACTION.H | `Action` | 37 | TACTION.CPP `ActionText` | `Action_From_Name` | `triggers.blood` |
| `PersistantType` in TRIGTYPE.H | `Persistence` | 3 | TRIGTYPE.CPP, the editor's list | none in the original | `triggers.blood` |
| `MultiStyleType` in TRIGTYPE.H | `Pairing` | 4 | the constants | none in the original | `triggers.blood` |
| `SourceType` in DEFINES.H | `Edge` | 5 | CONST.CPP `SourceName` | `Source_From_Name` | `scenarios.blood` |
| `DiffType` in DEFINES.H | `Difficulty` | 3 | RULES.CPP `Difficulty` | none in the original | `scenarios.blood` |
| `ThemeType` in DEFINES.H | `Theme` | 39 | THEME.CPP `_themes` | `ThemeClass::From_Name` | `themes.blood` |
| `VocType` in DEFINES.H | `Sound` | 165 | AUDIO.CPP `SoundEffectName` | `Voc_From_Name` | `sounds.blood` |
| `VoxType` in DEFINES.H | `Speech` | 116 | AUDIO.CPP `Speech` | none in the original | `sounds.blood` |
| `VQType` in DEFINES.H | `Movie` | 101 | CONST.CPP `VQName` | `CCINIClass::Get_VQType` | `pictures.blood` |
| `AnimType` in DEFINES.H | `Animation` | 80 | ADATA.CPP | `Anim_From_Name` | `pictures.blood` |

## How names are matched

All lookups of the original compare whole names with `stricmp`: upper and lower case are the same, and spaces, dots and commas count. Where a name stands twice in a list, the first member wins. That holds for `Animation` (`BURN-S`, `BURN-M`, `BURN-L`, `SAMFIRE`, `MINIGUN`, `VEH-HIT2`), `Sound` (`x`) and `Speech` (`none`, `NOFUNDS1`, `AARRIVE1`), so there a member's name does not always lead back to it.

| Original | What is special | Here |
|---|---|---|
| `ThemeClass::From_Name` | Looks for the text inside the full titles when no file name fits, with case | `Theme.from_name`, with the English titles |
| `Armor_From_Name` | Unknown text is `ARMOR_NONE` | None. Write `?? .None` |
| `Crate_From_Name` | Unknown text is `CRATE_MONEY` | None. Write `?? .Money` |
| `Event_From_Name`, `Action_From_Name` | Unknown text is number 0 | None. Write `?? .None` |
| `Owner_From_Name` | `soviet`, `allies` and `allied` mean a side. `Multi1` to `Multi8` mean nobody | `Houses.from_name` |
| `CCINIClass::Get_Owners` | Adds up a list with commas | `Houses.from_list` |
| `CCINIClass::Get_TerrainType` | Cuts the text at the first comma | Left to the reader of the entry |
| `Name_From_Source`, `Mission_Name`, `Voc_Name`, `Speech_Name`, `Base_Name` | Have a word such as `None` or `none` for no member | Left to the writer of the entry |

The original has no name lookup for the lists marked so in the table above. There `from_name` uses the same rule.

## Facts

| Original | Here |
|---|---|
| Records of HDATA.CPP, `HOUSEF_ALLIES`, `HOUSEF_SOVIET`, `HOUSEF_OTHERS` | `House.facts`: side, color scheme, suffix, prefix. `ALLIES`, `SOVIET`, `EVERYBODY`, `NOBODY` |
| Records of ODATA.CPP | `Overlay.facts`: land, wall with damage levels and points, gold or gems, crate and the other flags |
| Records of SDATA.CPP | `Smudge.facts`: width, height, crater, bib |
| Records of TDATA.CPP | `Terrain.facts`: theaters, base point, immune, water |
| `TerrainTypeClass::Occupy_List`, `Overlap_List` | `Terrain.occupied`, `Terrain.overlapped` |
| Records of CDATA.CPP | `Template.theaters` |
| The table in `TemplateTypeClass::Land_Type` | `Land.from_control` |
| `Theaters` in CONST.CPP | `Theater.facts`: root and suffix |
| `Event_Needs`, `Action_Needs`, `TeamMission_Needs` | `Event.need`, `Action.need`, `TeamMission.need` |
| `NeedType` in DEFINES.H | `Need`, the 21 things such a value can be. A plain enum: no file holds one, so it has no number and no name |
| `Attaches_To` | `Event.attach` |
| `_themes` in THEME.CPP, titles in ENG/CONQUER.TXT | `Theme.facts`: title, seconds, owners, battle, repeats |

## Which version of the source

The lists change with a few defines. This is the state in the source release, which is the one executable for the base game and both expansions.

| Define | State | Set in | What it does to the lists |
|---|---|---|---|
| `FIXIT_CSII` | on | DEFINES.H | 2 infantry, 4 units, 1 vessel, 6 weapons, 1 warhead, 8 themes and 25 sounds, all of Aftermath |
| `FIXIT_CARRIER` | on | DEFINES.H | The vessel `Helicarrier` and the weapon `AirAssault` |
| `FIXIT_PHASETRANSPORT` | on | DEFINES.H | The unit `PhaseTransport` |
| `FIXIT_ANTS` | on | DEFINES.H | 3 buildings, 3 units, the weapon `Mandible`, the template `AntHill`, the animation `AntDeath`, and names for 2 sounds |
| `ENGLISH` | on | MAKEFILE, unless French or German is asked for | Speech 19 is `TANK01`. In the other languages it is `none` |
| `WIN32` | on | MAKEFILE, for the Windows build | Nothing |
| `VIC` | on | ANIM.CPP | `Anim_From_Name` does its work. Without it, it finds nothing |
| `RELEASE_VERSION` | on | DEFINES.H | With it `SCENARIO_EDITOR` and `CHEAT_KEYS` are off |
| `SCENARIO_EDITOR` | off | DEFINES.H | `SpecialWeaponName` is not built. The names are used here all the same |
| `OBSOLETE`, `NEVER` | off | nowhere | Old tables, not used here |

## Differences from the original

- A number outside a list gives None. The original uses it as it is and reads past its tables.
- A control byte above 15 gives None. The original reads past its table of 16.
- Unknown text for armor, crates, events and actions gives None, and the caller picks the original's fallback.
- The second search for a theme uses the English titles. The original searches the titles of the language it was built for.
- `Special` is the house the original calls `HOUSE_JP`, after its name in the files.

## Not here

- **Template sizes.** Width, height and the control bytes of the tiles are in the template picture files, which are not in the source. The reader in `classic/art/` takes them from there.
- **What rules can change.** Costs, strength, footprints, weapon numbers, animation timing, crate odds, movement costs, the house multipliers and the strength and armor of terrain pieces are for the rules reader.
- **What an action attaches to.** The original asks that of events alone.
- **Sound priority and the endings for each side's voices.** They belong to playing sounds.
- **Lists no file refers to**, such as mouse pointers, radio messages, facings and infantry animation steps.
- **Lists with content from the scenario.** Team types and triggers are found by name in the scenario itself, in `classic/mission/`.
