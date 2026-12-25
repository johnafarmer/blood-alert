# Little models

The release has no pictures. Every vehicle, ship, aircraft, turret, soldier, shot and effect is a solid model of our own after the design paintings, fired into sprites by the kiln.

In the last column "On purpose" is a choice that stays, and "Left out" is something the original has and this game does not.

| Original | In | Left out, or different on purpose |
|---|---|---|
| Drawing in `UNIT.CPP` | All 22 vehicles from 32 sides, turrets that turn apart and kick back, dishes, masts and coils that spin, a harvester's load, digging and tipping, a launcher with and without its rocket, carrier doors, ants that walk and bite. In a match for flags a carrier flies the flag of the house it belongs to (`Kit.draw_flag`) | Tracks and wheels don't turn, as in the original |
| Drawing in `INFANTRY.CPP`, `IDATA.CPP` | Every soldier in every pose of `DO_*` with the source's number of pictures | On purpose: idle and dying soldiers keep their facing, where the original has one side for these |
| Drawing in `VESSEL.CPP`, `VDATA.CPP` | All seven ships from 32 sides, turrets at the original's distances, the cruiser's two, the landing craft's ramp, the missile submarine's hatches | On purpose: landing craft and carriers turn like the others, where the original draws them from one side only |
| Drawing in `AIRCRAFT.CPP` | All seven aircraft from 32 sides, rotors that turn slower on the ground, the transport's door, shadows, the bobbing of one that hovers | |
| `ANIM.CPP`, `ADATA.CPP` | Every animation: explosions, fire, smoke, splashes, flashes, parachutes with their lines, corpses, the arc's victims, badges from crates and for the special powers, the great blast | On purpose: the dead lie at every speed as long as they do at the speed the original comes set to |
| Drawing in `BULLET.CPP` | Every shot that can be seen, the leaping dog included, drawn as its rules say: from one of 32 sides or always from the north, tumbling by the tick of the match, half seen through, as a ripple, as another shot, or not at all | See "Shots" below |
| Guns in `BUILDING.CPP` | The gun turret, the aircraft gun and the missile battery turn on a base like their paintings | Every other building has a painting, so none needs a model |
| `KEYFRAME.CPP`, `SPRITE.CPP` | A cache of finished drawings takes their place | On purpose: the game shows no pictures in the original's format. Reading them is in `classic/` |
| `Electric_Zap` in `TECHNO.CPP` | Three strands of lightning from muzzle to target, a new shape each time | On purpose: they stay a third of a second, where the original shows them for one picture |
| Shimmer, iron curtain and chrono in `TECHNO.CPP` | As a veil over soldiers, machines, ships, aircraft and buildings: cloaked things bend what is behind them, the iron curtain is dark red steel that pulses, what has just jumped is pale, and what `FLASHER.CPP` flashes is lit up. A building wears them as it rises too | |
| `Render` in `VORTEX.CPP` | The vortex growing, turning, hiding and closing, drawing in the ground below it, and its bolt | On purpose: the ground bends by a formula of ours. The original has tables for it that are not in the release |
| `Do_BW_Fade` and `Do_Fade_AI` in `SCENARIO.CPP`, and who calls for them in `HOUSE.CPP`, `TEAM.CPP`, `TECHNO.CPP` and `UNIT.CPP` | The whole picture loses its color in 15 ticks and gets it back in 15, for everyone, when a chronosphere sends something or a chrono tank jumps. The color comes back at once when a construction vehicle that was sent unfolds, or when a thing of the player's that is chosen to go is destroyed (`view/grey.blood`) | On purpose: the flashes where something leaves and where it arrives are ours. No page of a match that is over is grey, nor the one that sets the color, and nothing stays grey with the last tick of a match or a recording. The loss of what another side has chosen to send shows nothing, since the choice is known to that side alone until it is sent |

## Speed

Drawings are noted first and then laid down in bands of rows on all cores (`Surface.gather`, `Kit.settle`), water and the edge of the unseen among them. New ground is painted on all cores too. What a picture shows for the first time is fired all at once (`Kit.put`). Drawings in team colors are let go once they take up 192 MB, and come back from what was fired (`Kit.air`). A window that changes its size keeps the old drawings, stretched, until new ones are ready (`app/fresh.blood`).

`DRAW_SPEED=FOLDER blood test tests/speed_tests.blood --release --engine native --timeout 1700 --show-output` measures three battles at 2560 by 1440, whole and in parts, and prints a digest of their pictures. With `BLOOD_THREADS=1` it uses one core. On a machine with 24 threads and a load of 5 to 16, half of all pictures of each battle were done within 2 to 3 ms with all cores, and within 3 to 3.5 ms with one.

Open: a picture that shows a large drawing for the first time still takes longer, up to 80 ms in Long front, because one drawing is fired on one core. After an hour of Long front with the view moving about, the program holds 1.2 GB.

## Shots

`Draw_It` and `Shape_Number` in `BULLET.CPP`, with our models in place of the picture files.

| Rule | What is drawn |
|---|---|
| `Rotates` | `yes`: the nearest of 32 sides. `no`: the side that points north, wherever the shot flies. By our own table every shot whose model has a front turns. The grenade, which looks the same from every side, the parachute and the two great missiles, which stand upright, don't |
| `Frames` | The tick of the match modulo this number, spread over the eight steps of the model. A solid shot goes head over heels, an eighth of a turn each step. Fire, a wake, a parachute and the dog go through the eight moments they have. It stands still while the match does, and is the same on every machine and in a replay. Between two ticks only the place moves |
| `Translucent` | What is behind it shows through, half where the shot is black and less the brighter it is, down to nothing at full light (`Veil.Ghost`). So a fireball is as bright and as orange over snow as over grass, and the ground shows in its tail |
| `UnderWater` | A ripple, with the veil of cloaked things, and half of the shot's own color. `Translucent` adds nothing to it |
| `Image` | The model of the shot it names. Everything else, the shade too, goes by the shot's own rules |
| `Inviso`, `Image=none` | Nothing, not even a shade |
| `Shadow` | A shade on the ground, only while the shot is above it |

What differs from the original:

- `Translucent` there hands the drawing a table that knows one color, that of shadows, so a picture without that color comes out solid. Here the ground shows through, and only fire stays nearly as solid as there.
- With more than eight `Frames` a step stays for several ticks, and with a number that does not divide eight some steps are skipped: seven go through seven of the eight. The original has a picture for each frame.
- `Rotates` and `Frames` together turn and tumble. The original adds the two numbers up and shows the picture that happens to be there.
- Ours alone, by the screen's clock and also while the match is paused: without `Frames` a fireball flickers, a torpedo's wake bubbles, a parachute sways and a leaping dog moves its legs. None of them turns or tumbles by it.
- The shade is a plain oval. The original draws the shape of the shot.
- A shot in the air is drawn as high as it is, with a shade or without. The original raises only one with `Shadow`.
- The puffs behind a shot go by the kind of the shot, as they are part of the match. The original leaves fire in place of smoke behind one whose picture has the file name of the fireball.
- A scenario that makes an unseen shot visible shows it here. The original has not loaded its picture by then.

No other picture shows a shot: the radar has none, in the original neither, and the build strip and the map editor show only what can be built or placed.
