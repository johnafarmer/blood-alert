# What the field covers

Everything in a classic scenario file that has a place on the map, as typed records, and what those records make of the 128 by 128 cells when the game begins. All paths below are in the `CODE` folder of the source release.

## Use it

```blood
let reading = blood_alert.classic.field.Field.read(document, trigger_names)
for problem in reading.problems { /* problem.section, problem.key, problem.flaw */ }
for unit in reading.field.units { /* unit.kind.number(), unit.house.number(), unit.cell, unit.facing */ }
let squares = reading.field.squares(
    { template, tile => land_of(template, tile) }, // from the pictures of the templates
    { building => footprint_of(building) },        // from the rules
    { land => tracks_can_drive(land) },            // from the rules
)
```

- **Records** in `Field` are the file as it stands. **Squares** are what the original has in each cell once it has read them all.
- **A cell** is its number, `row * 128 + column`. `cell_at`, `column` and `row` turn it.
- **A trigger** is a place in the list of names the caller gives, from 0.
- **A mission or trigger** the file writes as `None`, or leaves out, is `.None` and no problem.
- **The land of a tile** is `catalog.Land.from_control(tiles.control(tile))`, with the `art.Tiles` of the template.
- `classic/example/field.blood` uses every public function and is meant to be copied from.

## Sections

| Section | Entry | Here |
|---|---|---|
| `Basic` | `NewINIFormat` | Read to choose the layout. Written as 3 |
| `Map` | `Theater`, `X`, `Y`, `Width`, `Height` | `Field.theater`, `Field.bounds` |
| `Waypoints` | `0` to `100` = cell | `Field.waypoints`. 98 is home, 99 reinforcements, 100 special reinforcements |
| `CellTriggers` | cell = trigger | `Field.cell_triggers` |
| `MapPack` | Base64, packed | `Field.tiles`: template and tile |
| `OverlayPack` | Base64, packed | `Field.overlays` |
| `OVERLAY` | cell = overlay | `Field.overlays` |
| `TERRAIN` | cell = terrain | `Field.terrain` |
| `SMUDGE` | any = smudge, cell, depth | `Field.smudges` |
| `UNITS` | any = house, unit, strength, cell, facing, mission, trigger | `Field.units` |
| `SHIPS` | any = house, vessel, strength, cell, facing, mission, trigger | `Field.vessels` |
| `INFANTRY` | any = house, infantry, strength, cell, spot, mission, facing, trigger | `Field.infantry` |
| `AIRCRAFT` | any = house, aircraft, strength, cell, facing, mission | `Field.aircraft` |
| `STRUCTURES` | any = house, building, strength, cell, facing, trigger, sellable, rebuild | `Field.buildings` |
| `Base` | `Player` = house, `Count`, `000` and up = building, cell | `Field.base` |

## Formats

| `NewINIFormat` | Map pack | Overlays |
|---|---|---|
| none, 0, 1 | Template and tile together for each cell | `OVERLAY` |
| 2 | The same | `OverlayPack`, and `OVERLAY` when there is also a section `Overlay` |
| 3 and any other, below 0 too | All templates, then all tiles | As for 2, but below 0 only `OVERLAY` |

The original looks for `Overlay` and reads `OVERLAY`, and tells the two apart. So the older section beside a pack is as good as never read.

## Functions

| Original | Here |
|---|---|
| DISPLAY.CPP `DisplayClass::Read_INI`, MAP.CPP `Set_Map_Dimensions` | `Field.read` |
| MAP.CPP `Read_Binary`, `Write_Binary` | `Field.read`, `Field.write` |
| MAP.CPP `In_Radar` | `Bounds.contains` |
| MAP.CPP `Overpass`, CELL.CPP `Tiberium_Adjust` | `Field.squares`, how much ore and gems |
| INLINE.H `XY_Cell`, `Cell_X`, `Cell_Y` | `cell_at`, `column`, `row` |
| CELL.CPP `Clear_Icon`, and the choice of a tile in `Draw_It` | `Tile.picture` |
| CELL.CPP `Recalc_Attributes` | `Field.squares`, the land |
| CELL.CPP `Wall_Update` | `Field.squares`, the sides of walls |
| OVERLAY.CPP `Read_INI`, `Mark` | `Field.read`, `Field.squares`. The rule for crates: `Field.remove_crates` |
| COORD.CPP `Distance`, BUILDING.CPP `Center_Coord` | `Field.squares`, the owners of walls |
| TERRAIN.CPP `Read_INI`, `Unlimbo` | `Field.read` |
| SMUDGE.CPP `Read_INI`, `Mark` | `Field.read`, `Field.squares` |
| UNIT.CPP, VESSEL.CPP, INFANTRY.CPP, AIRCRAFT.CPP, BUILDING.CPP `Read_INI` | `Field.read`, `hit_points` |
| UNIT.CPP `Unlimbo`, the facing | `UnitEntry.facing` |
| CONST.CPP `StoppingCoordAbs` | `Spot.leptons` |
| BUILDING.CPP `Unlimbo`, `Can_Enter_Cell`, TECHNO.CPP `Legal_Placement`, BDATA.CPP `Bib_And_Offset` | `wall_of`, `BuildingEntry.stands` |
| BASE.CPP `Read_INI` | `Field.read` |
| The `Write_INI` of all of these | `Field.write` |

## What the original does that is easy to miss

- **Aircraft are never read.** `Read_Scenario_INI` calls the readers of terrain, units, vessels, infantry, buildings, the base, overlays and smudges. `AircraftClass::Read_INI` is there and nothing calls it, and nothing writes the section. It is read and written here. A game that wants what the original does ignores `Field.aircraft`. Their strength is the plain share, without the last step of `hit_points`.
- **Map size.** The limit of 96 by 96 cells is not compiled in this release (`FIXIT_VERSION_3`). The bounds are taken as they are.
- **The home cell** that a file doesn't name is 10 cells right of the corner of the bounds and 8 down. That is the Windows version. The DOS version has half of both.
- **Template 255** is `Arrow03` in the list, and clear ground in a cell. `Tile` keeps it, and `Tile.picture` and `Field.squares` take it for clear.
- **Bare ground indoors** is rock, whatever lies on it.
- **Terrain doesn't change the land** of a cell. It blocks the cell by standing there.
- **Overlays** in the first row and past the first cell of the last row are not laid.
- **Walls given as buildings** turn into overlays that belong to their house. Walls given as overlays go to the owner of the nearest building.
- **Craters** all come out as `Crater1`, so only an entry that says `CR1` keeps its depth.
- **Paving** from the file takes the owner away from its cells. Paving under a building of a base gives them to its house.
- **Outside the bounds** units, ships, soldiers and terrain are put down all the same. Walls given as buildings, aircraft and smudges are not. A building is not put up when any cell of it or its paving is outside, but a construction yard always is.

## Differences

Where the original crashes, or reads or writes memory that isn't its own, the entry is left out and listed as a problem.

- A line that stops before its strength, cell, facing or spot is left out. The original crashes. An aircraft line without a facing faces north, as there.
- A cell number off the grid is left out. The original uses it, or its low bits.
- A spot above 4, an unknown number in a pack and an unknown theater are listed. The original reads past its tables.
- Bounds that reach off the grid are cut to it, and bounds without a cell in them are those of a file that names none.
- A base entry that is missing or names no building is left out, and the later ones move up. The original crashes or keeps a building of no kind.
- A base whose `Player` is no known house has `.None`, like one without a `Player`. In the original the first is nobody's and the second is the player's.
- A pack that goes bad keeps the blocks before the bad one, as there. The cells after it are empty. In the original's overlays they repeat what was in memory.
- A pack of more than 32,000 bytes is read and written whole. The original cuts it at the size of its buffer.
- Crates stay in the records until `Field.remove_crates`. Where [OVERLAY] puts a crate on top of an overlay of the pack, that overlay is gone then too.
- When both [OVERLAY] and a pack are read, only the last overlay of a cell counts. The original also keeps the sides of a wall that was replaced.
- `hit_points` never gives more than the most. For a strength far above 256 or below 0 the original can overflow into a negative number.
- Outside the bounds the land is worked out for the theater of this map. The original still has the theater of the map before.
- The original takes no more things than the rules allow of each. There is no limit here.
- Terrain and smudges that share a cell are all written. From the second on their keys end in a slash and a number to stay apart, which changes nothing when they are read. The original writes one entry for each cell with a smudge, as it is by then.
- `Field.write` puts back the smudges and the walls as they were in the file, and not what has become of them.

## Left to the game

- Which of the four pictures of ore or gems a cell in play shows, which the original draws lots for, and what the ore is worth (`Overpass`).
- The land of a tile from its picture, footprints and paving of buildings, full strength, and what tracks can drive on. They come in as parameters.
- What a unit does with its mission. In a game of more than one player the original ignores the mission of the computer's units and lets them choose.
- Attaching triggers, and moving on soldiers who find their spot taken.
- Making players' first units and new crates in a game of more than one player (`Create_Units`, `Place_Random_Crate`).
