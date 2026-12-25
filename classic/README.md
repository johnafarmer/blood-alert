# Classic data

Reads and writes the file formats of the original game that Blood Alert is based on, in Blood. Pure functions over bytes and records: no files, clock, chance or screen. It holds no game data.

## Start here

```blood
// The game reads the files. `loose` are those that lie beside the archives, and they go first.
let archives = [blood_alert.classic.mix.Archive.open(move archive_bytes)?]
let bytes = blood_alert.classic.find_file(loose, archives, "SCG05EA.INI")?
let missions = blood_alert.classic.ini.Document.parse(blood_alert.classic.find_file(loose, archives, "MISSION.INI") ?? [])
    ?? blood_alert.classic.ini.Document.new()

let scenario = blood_alert.classic.load_scenario("SCG05EA.INI", bytes, missions)?
for problem in scenario.problems { /* problem.section, problem.key, problem.flaw, problem.text */ }
for unit in scenario.field.units { /* unit.house.number(), unit.kind.number(), unit.cell, unit.trigger */ }
let remarks = rules.read(scenario.document.clone()) // the scenario's own rules, over the game's `rules.Rules`

scenario.field.units[0].cell = 2580
let changed = scenario.write()? // the bytes of a file that reads back equal
```

[example/scenario.blood](example/scenario.blood) is this trip as a program that compiles, and each part has an example beside it. From the game's own folder:

```sh
blood build blood_alert.classic.example.main -o /tmp/classic-example
/tmp/classic-example
```

## The parts

| Namespace | What it gives |
|---|---|
| `blood_alert.classic` | The front door: a whole scenario from bytes, one list of problems, and back to bytes: [COVERAGE.md](COVERAGE.md) |
| `blood_alert.classic.mission` | The script and setup of a scenario: basic settings, houses, team types, triggers, reinforcements, briefing, file names: [mission/COVERAGE.md](mission/COVERAGE.md) |
| `blood_alert.classic.field` | Everything with a place on the map: ground, overlays, units, buildings and what they make of each cell: [field/COVERAGE.md](field/COVERAGE.md) |
| `blood_alert.classic.catalog` | Every type list the files name, by name and by number, with its built-in facts: [catalog/COVERAGE.md](catalog/COVERAGE.md) |
| `blood_alert.classic.art` | Pictures, palettes, terrain tiles with their land, fonts and texts: [art/COVERAGE.md](art/COVERAGE.md) |
| `blood_alert.classic.ini` | Settings files: sections, entries, typed values, edits, the digest: [COVERAGE.md](COVERAGE.md#ini) |
| `blood_alert.classic.mix` | Archives that hold many files, looked up by name: [COVERAGE.md](COVERAGE.md#mix) |
| `blood_alert.classic.codec` | Unpacking and packing: LCW blocks, map packs, picture deltas, name ids: [COVERAGE.md](COVERAGE.md#codec) |

`blood map --sig 'blood_alert.classic*'` lists every public function, and `blood show --docs NAME` explains one.

## Good to know

- **A number is the original's.** A cell is `row * 128 + column`. A type's `number()` is its place in the original's list. A team or a trigger is its place in `script.teams` or `script.triggers`, and that place is always there.
- **A problem never stops a scenario.** The record is there with what the original makes of it, or is left out where it can't be used, and `problems` says so.
- **Text** is ordinary `str`. The files hold one byte for each letter, by code page 437.
- **Names** of sections and keys tell capitals apart. Names of files in archives don't.
- **A key that is there twice** gives its first value. `Document.entries` shows both.
- **An archive in an archive** opens with `Archive.open(outer.find("inner.mix")?.to_vec())`.

## What the game brings

- The bytes of files, and the order of the archives.
- The rules, and their reader. A scenario's own rules are in `scenario.document`.
- Sizes of buildings, who carries passengers, and what can drive where: parameters of `Field.squares` and `Team.arrival`.
- Everything that happens once the match runs: whether events hold, what actions do, what a computer player decides.
- What a game of many players changes: the first units, new crates, and `Field.remove_crates` for those of the file.

## What is refused

| What | How it says so |
|---|---|
| An archive with a protected header. There are no keys here and no way around it | `mix.OpenError.Protected` |
| A damaged archive or picture | `mix.OpenError` and the errors of `art` |
| A scenario file without a section, or changed after its digest was made. Maps 1 to 24 for many players are read with a wrong digest too, as in the original | `LoadError` |
| Writing what would not read back the same, such as a line of more than 127 letters | `WriteError`, with the section and the entry |

## What is not covered

Movies, music, speech, saved games, the scenario editor, choosing the next mission on the campaign map, and picking one of several variations by chance. The COVERAGE.md of each part has its details, and what works differently from the original.

Where the code comes from and its license: [NOTICE.md](NOTICE.md) and [LICENSE.md](LICENSE.md).
