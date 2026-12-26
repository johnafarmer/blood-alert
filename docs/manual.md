# Playing Blood Alert

Start the game with `./blood-alert`. If you have the source and no program yet, [build it](building.md) first.

## First steps

1. Choose **Play skirmish**, pick a battlefield and press **Launch skirmish**. For a story, start one of the two campaigns.
2. You begin with a Mobile construction yard. Click it, then click it once more: it unfolds into your base. If it does not unfold, move your units off the ground around and below it, or drive it onto open ground away from trees, ore, and water.
3. Under **Build** on the right, click the Power plant. When it is ready, click it again and then a free place near your base.
4. Build an Ore refinery next. It comes with an Ore truck, which earns your money by itself. In campaigns it doesn't look for ore under the shroud. If it waits by the refinery, explore the ground, then choose it and click some ore.
5. Build barracks for soldiers, then a Vehicle works for tanks. **Train** lists what they make.
6. Keep the power lamps above the mark. With too little power everything is built slowly, and radar and Arc towers go dark.
7. Drag a box round your army and click the enemy.

A tooltip says what each thing is for, what it costs and what it needs.

## Controls

| Mouse | |
|---|---|
| Left click | Choose. With units chosen: go there, attack, enter, capture. The pointer shows which |
| Left drag | Health bars show which units the box will choose when you let go. Hold Shift to add to your choice |
| Double click on a unit | Choose all of its kind in view |
| Right click | Take back one thing: the building in hand, repair or sale, then the choice |
| Edge or corner of the window | Scroll in that direction, even just past the edge. Slower with the right button held |

| Held with a click | |
|---|---|
| Shift | Add to the choice or take out of it |
| Control | Attack whatever is there, the ground and your own as well |
| Alt | Go there without stopping to fight |
| Control and Alt | Guard that thing or place |
| Q | Add this place to the way |

| Key | |
|---|---|
| Arrows | Scroll |
| 1 to 0 | Choose a group. Control makes it, Shift adds it, Alt or a second tap goes there |
| N, B | Next and previous unit |
| E | Everything in view |
| S, G, X | Stop, guard, scatter |
| F | Keep formation, for a group |
| H, Home | To your base, to what is chosen |
| T, Y | Repair, sell |
| U | Zoom the radar |
| A | Ally with the house of the chosen unit, or end it. Not in campaigns |
| F9 to F12 | Go to a kept view. With Shift, Control or Alt: keep this one |
| Page Up, Page Down | Scroll the building strip |
| Escape, Space | Menu |
| F1 to F7 | In a match between machines: a line to one of the other players alone, in the order of their seats. Not once you are beaten |
| F8 | In a match between machines: a line to all players |

All of it works without a mouse: Tab goes to the panel, Shift with the arrows moves the pointer, Enter clicks.

### Your own keys

There is no page for them, as in the original. Write them into `settings.json`, in the folder named under [Save, load and watch again](#save-load-and-watch-again), beside what is there already. They count from the next start. What you leave out keeps its usual key:

```json
{ "keys": { "KeyScatter": "J", "KeyBookmark1": "K", "KeyStop": "Ctrl+S", "KeyOption2": "None" } }
```

| Entries | For |
|---|---|
| `KeyNext`, `KeyPrevious`, `KeySelectView` | Next and previous unit, everything in view |
| `KeyStop`, `KeyGuard`, `KeyScatter`, `KeyFormation` | Orders |
| `KeyBase`, `KeyHome1`, `KeyHome2` | To your base, to what is chosen |
| `KeyRepairToggle`, `KeySellToggle`, `KeyMapToggle`, `KeyAlliance` | Repair, sell, zoom the radar, ally |
| `KeySidebarUp`, `KeySidebarDown` | Scroll the building strip |
| `KeyScrollLeft`, `KeyScrollRight`, `KeyScrollUp`, `KeyScrollDown` | Scroll by one cell. They have no key of their own at first |
| `KeyOption1`, `KeyOption2` | Menu |
| `KeyTeam1` to `KeyTeam10`, `KeyBookmark1` to `KeyBookmark4` | Groups, kept views |
| `KeySelect1`, `KeySelect2`, `KeyForceAttack1`, `KeyForceAttack2`, `KeyForceMove1`, `KeyForceMove2`, `KeyQueueMove1`, `KeyQueueMove2` | Held with a click, in the order of the table above: Shift, Control, Alt, Q |

A key is a letter, a digit or another sign as it is without Shift, `F1` to `F12`, `Left`, `Right`, `Up`, `Down`, `Home`, `End`, `PageUp`, `PageDown`, `Space`, `Backspace`, `Delete`, or `None`. Those held with a click can also be `Shift`, `Ctrl` or `Alt`. The orders and jumps take others along with them, such as `Ctrl+G` or `Shift+X`. Where an action has two entries, either key does it, so change both to be rid of the usual one.

Two actions on one key both happen. The digits always call groups, unless another action has the digit. Escape always opens the menu, and Escape, Tab, Enter and Shift with the arrows can't be given away. Menus and the map editor keep their keys. An action you give to one of F1 to F8 works in campaigns and skirmishes. In a match between machines those eight only open the lines to the other players. What can't be used is told on the page of the options, and that one thing stays as it was.

## Matches between machines

**Join network match** on the title asks for your name, nation and color. They are kept for the next time, and are the same in a skirmish. Then host a match, or join one by its address. If somebody has your color already, you get the first free one, and nobody gets in under a name that is taken. Without a name you go by your nation. The host chooses the battlefield, the rules, the teams and the computer players. In the lobby everyone sees who is in and what the match will be, and can write to the others. The host can still change the settings there, and can remove a guest, who can come back. The match begins once all are in and the host is done with the settings, two seconds after the last change. When two people are left, one can offer a draw in the menu, and if the other accepts, the match ends without a winner.

**Save match for all** in the menu keeps the match on every player's machine. To go on, one of you hosts and takes **Resume saved match**, and the others join as always. All who were in the match have to be back, each with the save on their own machine: it holds the proof of whose seat is whose, so keep it to yourself. The host proves a seat like everyone else, and your game leaves a host who can't. There is one such save, apart from your own ten.

## Save, load and watch again

The menu saves into ten slots and lists them newest first. A match between machines has a save of its own, see above. Every match is recorded by itself, and **Watch replay** on the title shows any of them, with a pause and four speeds. Going on from a saved game makes a recording of its own and leaves the earlier one alone.

Saves and recordings belong to the version and the rules they were made with. Others refuse them, and the lists say why. A saved game from a version that only runs matches a little differently goes on, but isn't recorded from there. What counts as another version is worked out at each start by short trials ([app/trials.blood](../app/trials.blood)). A change they don't meet can slip through, and then the recording's own checks find it.

They are in `~/.local/share/blood-alert`, or in `blood-alert` under `XDG_DATA_HOME` if you have set that. `--data FOLDER` puts them elsewhere.

## What there is to play

**Skirmish**, against up to seven computer players at three levels:

| Battlefield | Players | Land |
|---|---|---|
| Quarry road | 2 | Woods |
| Larch valley | 2 | Woods and lakes |
| Whiteout | 2 | Snow and lakes |
| The narrows | 2 | Woods and sea |
| Crossfire | 4 | Woods |
| Four lakes | 4 | Woods and lakes |
| Icebreaker | 4 | Snow and sea |
| Long front | 8 | Woods and lakes |

The setup also has **Capture the flag**, against computers and against people. Everyone's Mobile construction yard carries a flag and plants it where it unfolds. Drive any vehicle over an enemy's flag, bring it to your own, and that enemy is beaten. The computer guards its base but doesn't go after flags. Without bases there are none.

**Campaigns.** Each side has fourteen missions, and some let you choose where to strike:

| | Meridian Compact | Foundry Bloc |
|---|---|---|
| 1 | Red on the glass | First spark |
| 2 | Hold the crossing | Timber line, two places |
| 3 | Timber bridge, two places | Cold steel |
| 4 | Quiet hands | Winter rail, two places |
| 5 | Ore ledger, three places | Iron convoy |
| 6 | Long run north, two places | Red water, two places |
| 7 | Subsurface line | Silent depth |
| 8 | Cold harbor, two places | Borrowed minds, two places |
| 9 | Iron blockade, two places | Dark switchboard |
| 10 | Below the wire | Iron anvil |
| 11 | Blind watch, two places | Red horizon, two places |
| 12 | Broken shield | Under the cap |
| 13 | Last approach | Outer wall, two places |
| 14 | Blood moon rising | Cape of glass |

What became of Dr. Kellen's soil samples is told to whoever holds Shift and clicks on the right corner of the title.

The credits roll after a campaign, and after a click on the upper left corner of the title.

**Against each other.** One player hosts, the others type the host's address and port. The match starts by itself once every seat for a person is taken. The game listens only while a host waits for players, on the port the host chose, and it never touches a firewall. If a firewall is on, its owner has to let that port in. The lines between the machines are not encrypted, so whoever can listen in on the network can read them. Play on a network you trust. All need the same version and the same rules.

## Your own maps and rules

**Rules.** Put a file called `rules.ini` into the folder of your saves, or start with `--rules FILE`. It changes units, weapons, settings and which music is heard in battle, with the original's section and setting names. The game says line by line what it could not use. A mission of your own can bring rules as well. What it asks for in vain is on the options page while you play it. [Our numbers](balance.md) lists what they are without it.

**Maps.** Draw your own with "Open map editor" on the title screen: ground, ore, walls, trees, starts, vehicles, soldiers, ships, aircraft, buildings, the computer's base, houses, briefings, and the teams and triggers of a mission. "Test map" plays it at once. Saved maps lie in the folder `maps` beside your saves. Scenario files in the original's format that you put there yourself (`.ini` or `.mpr`) count too. Battlefields with two starts or more stand in the skirmish setup after the built-in ones, and missions are under "Your own missions". If a file can't be read, that list says why. The host of a network match can choose a battlefield of their own as well: the others get it with the match, and it is never put into their folder.

## What is not the original's

The release holds the program's source and nothing else: no `rules.ini`, no maps or missions, no pictures, no sounds, music, speech or films. So these are our own, and nothing here claims to be the original's:

- every number for cost, strength, speed and weapons, in [balance.md](balance.md)
- all battlefields, missions, names and stories
- all pictures, sounds, music and voices, with all 39 pieces of music

How things behave does come from the source. [The coverage pages](coverage/) say part by part what is in, what is missing and what is different on purpose. There are no films, and nothing stands in for them.

[LICENSE.md](../LICENSE.md) and [NOTICE.md](../NOTICE.md) say where the game comes from and on what terms.
