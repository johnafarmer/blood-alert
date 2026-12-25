# What the front door, the archives and the settings files cover

What each function of the original became, for `blood_alert.classic` itself and for `codec`, `mix` and `ini`. "Not covered" means nothing here does it. The other parts have pages of their own: [catalog](catalog/COVERAGE.md), [art](art/COVERAGE.md), [field](field/COVERAGE.md) and [mission](mission/COVERAGE.md). All paths are in the `CODE` folder of the source release.

## Functions

### The front door

| Original | Here |
|---|---|
| `SCENARIO.CPP` `Read_Scenario_INI`: the order, the digest, MISSION.INI | `load_scenario` |
| `Read_Scenario_INI`: the scenario's own rules | `Scenario.document`, for `rules.Rules.read` of the game |
| `Set_Scenario_Name` and `Expansion_Dialog`: the number | `Scenario.number` |
| `Write_Scenario_INI` | `Scenario.write` |
| `CCFILE.CPP` `Open`: a loose file goes before the archives | `find_file` |
| `Fill_In_Data`, `Suggested_New_Team`, `AI_Unit`, the action that forces a trigger: who uses a trigger or a team | `Flaw.UnusedTrigger`, `Flaw.UnusedTeam` |
| `Attaches_To` against what the map hangs triggers on | `Flaw.NotForCells`, `Flaw.NotForObjects` |
| Asking for the right disc, and picking a direction and a variation by chance | Not covered |

### `codec`

| Original | Here |
|---|---|
| `LCW.CPP` `LCW_Uncomp`, `LCWUNCMP.CPP` `LCW_Uncompress` | `lcw_decode` |
| `LCWCOMP.ASM` `LCW_Comp` | `lcw_encode` |
| `LCWSTRAW.CPP` `LCWStraw::Get`, unpacking | `pack_decode` |
| `LCWPIPE.CPP`, unpacking | Not covered. The maps are read with `LCWStraw` |
| `LCWSTRAW.CPP`, `LCWPIPE.CPP`, packing | `pack_encode` |
| `XORDELTA.ASM` `Apply_XOR_Delta` | `xor_delta` |
| `XORDELTA.ASM`, drawing a delta straight onto a wider page | Not covered. `KEYFRAME.CPP` doesn't use it |
| `KEYFRAME.CPP` `Build_Frame` and the frame headers | `Sprite` in `art` |
| `CRC.CPP` `CRCEngine`, `MIXFILE.CPP` `Offset`, the id of a name | `name_id` |

### `mix`

| Original | Here |
|---|---|
| `MIXFILE.CPP` constructor | `Archive.open` |
| `Offset`, `Retrieve`, in one archive | `Archive.find`, `Archive.read` |
| `Offset`, through all archives | `find_in` |
| `Cache`, the digest | `Archive.check_digest` |
| The index itself | `Archive.entries`, `Archive.problems` |
| Protected headers (`PKStraw`, `PKey`) | Refused |
| `Finder`, `Free` and loading into memory | Not covered. The caller holds the archives |
| No counterpart | `write_archive` |

### `ini`

| Original | Here |
|---|---|
| `INI.CPP` `Load`, `Strip_Comments`, `READLINE.CPP` | `Document.parse`, `Document.problems` |
| `CCINI.CPP` `Load` with the digest | `Document.parse`, `Document.digest` |
| `Save` | `Document.write` |
| `CCINI.CPP` `Save` with the digest | `Document.write_with_digest` |
| `Find_Section`, `Find_Entry`, `Is_Present` | `Document.has_section`, `Document.find` |
| `Section_Count`, `Entry_Count`, `Get_Entry` | `Document.sections`, `Document.entries` |
| `Clear` | `Document.remove`, `Document.remove_section`, `Document.new` |
| `Get_String`, `Put_String` | `Document.text`, `Document.put` |
| `Get_Int`, `Put_Int` | `Document.int`, `Document.put_int`. Writing with an `h` or `$` mark is not covered |
| `Get_Hex`, `Put_Hex` | `Document.hex`, `Document.put_hex` |
| `Get_Bool`, `Put_Bool` | `Document.bool`, `Document.put_bool` |
| `Get_Fixed`, `Put_Fixed` | `Document.fixed`, `Document.put_fixed` |
| `CCINI.CPP` `Get_Lepton`, `Put_Lepton` | `Document.leptons`, `Document.put_leptons` |
| `CCINI.CPP` `Get_MPHType`, `Put_MPHType` | `Document.speed`, `Document.put_speed` |
| `Get_TextBlock`, `Put_TextBlock` | `Document.text_block`, `Document.put_text_block` |
| `Get_UUBlock`, `Put_UUBlock`, `B64*.CPP`, `BASE64.CPP` | `Document.block`, `Document.put_block` |
| Splitting at commas in `Get_Owners`, `Get_Buildings` and others | `Document.list`, `split_list` |
| `From_Name` of triggers and teams | `Names` |
| `atoi`, as the callers use it on parts of a list | `leading_int` |
| `FIXED.CPP`, `FIXED.H`: from a whole number, reading, writing, times a whole number | `Fixed` |
| `FIXED.CPP`, `FIXED.H`: the other ways to make one, and the other arithmetic | Not covered. `Fixed.raw` is there to work with |
| `CCINI.CPP`: reads that need lists of types (`Get_HousesType` and the like) | `from_name` of each list in `catalog`, which `mission` and `field` use for what a scenario has |
| `CCINI.CPP` `Get_Unique_ID` | Not covered |
| `Get_PKey`, `Put_PKey` | Left out on purpose |

SHA-1 and writing base64 come from Blood's `std`, which gives the same bytes as `SHA.CPP` and `Base64_Encode`. The one exception is data of 512 MiB and more, where `SHA.CPP` loses the top of the length. Reading base64 is written here, because `Base64_Decode` takes damaged text that `std` refuses.

## Differences

Where the original reads or writes memory that isn't its own, never stops, or silently loses data, this layer gives an error or lists a problem.

**The front door**
- A wrong digest is judged by the number in the name: SCM01 to SCM24 are read, all others refused. The original means the same maps and says so, but in a game of many players its number is the place in the list of maps, which a file doesn't know.
- A map that is read with a wrong digest has that as a problem. The original says nothing.
- `Scenario.number` is the number in the name for maps for many players too, and not the place in the list.
- The original never looks whether the script and the map fit together. What doesn't is a problem here, and is read as it stands.
- A waypoint without a cell is listed for every entry that uses it. The original goes on with cell -1. A transport helicopter that has no waypoint to unload at goes for waypoint 99. That is not checked, because the rules say what is a transport.
- `Scenario.write` refuses what would not read back the same, and names the entry. For two triggers or teams with one name it can name a record that refers to them. The original writes it.
- Problems come by section and entry. Only what the file itself lost has a line. Problems of sections that were dropped as empty come last.
- `MISSION.INI` tells capitals apart in the names of its sections, so give the scenario's name in capitals, as the original has it.

**`codec`**
- Every unpacker checks its input. `lcw_decode` also refuses a block that holds more than the caller allows. The original does neither.
- `lcw_encode` makes other bytes than `LCW_Comp`, though both unpack to the same.
- Runs of fewer than 4 bytes unpack right. The original's C++ version breaks on them.
- A pack that stops inside a block before the wanted bytes are out gives an error. The original keeps the blocks before it and says nothing. `PackError.good` is how many bytes those hold: ask `pack_decode` again for that many to go on as the original does.
- A picture delta may skip past the end of the picture once, right before its end. One that goes on out there is refused, for the original writes wherever it leads.
- A block that is damaged, or unpacks to another size than it says, gives the same error. The original hands on what lies in its buffer.

**`mix`**
- An archive whose body is shorter than its header says doesn't open. The original only notices when it loads the body or checks the digest.
- An index out of order is searched from the start. The original's search can miss files in it.
- Of files with the same id the first in the index is found. In the original it depends on its library's search.
- A file that lies outside the body gives an error. Files that overlap are read.
- An archive of no files is written in the extended form, because the plain form of it can't be read.

**`ini`**
- Of repeated sections or keys the first is read. In the original it depends on its library's sort and search. `put`, `remove` and `remove_section` reach all with that name, so what was put in is what is read.
- Names must be the same. The original compares checksums, so there two different names can be taken for one.
- Digests are checked whenever there is one. The original's callers can turn that off.
- `write` refuses an entry that would not read back the same. The original writes it.
- `put_text_block` refuses a text without a blank to cut at. The original drops the rest of the text.
- Values put in by an edit are read back whole. The original's buffers cut them at 127 letters.
- A number too big for 32 bits keeps its low bits, and a fraction of 32 or more digits counts as 0. The first is undefined in the original's language, and the second stops the original.

Oddities of the original that are kept, because its files depend on what it does:

- The last line is dropped when no line feed ends it, and so are entries without a value.
- Text that is no number is 0, but the fallback when it is read as hexadecimal. "beach" ends in h and is 0xBEAC.
- Fractions under a tenth are written wrong: 1/16 comes out as "0.62". Fractions of 7 digits and more can be read wrong.
- A missing speed gives a little less than its fallback: 255 gives 253.
- Damaged base64 gives wrong bytes and no error.
