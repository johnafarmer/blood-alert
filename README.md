<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/banner.jpg">
    <img src="docs/images/banner.webp" width="100%" alt="BLOOD ALERT in bone letters. Blood runs over them and drips into a dark, rippling pool that catches soft streaks of red light.">
  </picture>
</p>

<h3 align="center">Every ore field is paid for in blood.</h3>

<p align="center">The released Command &amp; Conquer Red Alert source, rewritten from C++ in the <a href="https://blood-lang.org">Blood</a> programming language, with its own name, art, music, missions and maps.</p>

<p align="center"><img src="docs/images/divider.jpg" width="100%" alt="A thin slice of the same dark pool."></p>

## The trailer

<p align="center">
  <a href="https://github.com/johnafarmer/blood-alert/releases/download/v0.1.1/Blood-Alert-trailer.mp4"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/trailer.jpg">
    <img src="docs/images/trailer.webp" width="100%" alt="Moments from the trailer, without sound. Tanks and buildings blow up and blood hits the lens. A tank is chosen, one line of the game's own Blood code fires it, and barrels explode. A missile strikes a base, blood floods the screen, and BLOOD ALERT stands there in bone letters.">
  </picture></a>
</p>

**[Get the whole trailer, with sound](https://github.com/johnafarmer/blood-alert/releases/download/v0.1.1/Blood-Alert-trailer.mp4)** (41 seconds, 52 MB). The battles are the game's own. The blood on the lens was added. Narrator's voice: Kokoro-82M by hexgrad, Apache 2.0.

## A base at work

<p align="center"><img src="docs/images/battlefield.jpg" width="100%" alt="A battlefield seen from above at an angle. A base of gray buildings with red stripes stands on grass between two fields of golden ore: power plants with cooling towers, refineries, a radar dish and a vehicle works. Gray tanks wait along a dirt road. A panel on the right shows the money, a small map and the tanks and soldiers that can be made."></p>

This is the game itself, during Cape of glass, the last mission of one of its two campaigns.

## Play it

**[Download Blood Alert 0.1.1 for Mac](https://github.com/johnafarmer/blood-alert/releases/download/v0.1.1/Blood-Alert-0.1.1-macos-arm64.zip)** for Apple silicon and macOS 15 or later. Unzip it, drag **Blood Alert** to Applications and double-click it. SDL2 is included.

**[Download Blood Alert 0.1.1 for Linux](https://github.com/johnafarmer/blood-alert/releases/download/v0.1.1/Blood-Alert-0.1.1-linux-x86_64.tar.gz)**. Unpack it and start the game.

```sh
tar xzf Blood-Alert-0.1.1-linux-x86_64.tar.gz
cd Blood-Alert
./blood-alert
```

On Linux you need glibc 2.38 or newer, SDL2 (the package `sdl2` or `sdl2-compat`, on Debian and Ubuntu `libsdl2-2.0-0`) and an x86-64 processor with AVX2, which most have had since 2013. On an older one it stops at once.

The [release page](https://github.com/johnafarmer/blood-alert/releases/tag/v0.1.1) has the checksums and the source. You can also build it yourself on [Mac](docs/mac.md) or [Linux](docs/building.md).

## First steps

1. Choose **Play skirmish**, pick a battlefield and press **Launch skirmish**.
2. Click your Mobile construction yard, then click it once more. It unfolds into your base. If it finds no room, move the units around it out of the way first.
3. Under **Build**, click the Power plant. When it is ready, click it again and then a free place near your base.
4. Build an Ore refinery the same way. Its Ore truck earns your money by itself.
5. Build barracks and a Vehicle works. **Train** lists what they make.
6. Drag a box round your army and click the enemy.

The [manual](docs/manual.md) has every key and everything else a player can do.

## What is here

* **Skirmish** on eight battlefields for two to eight players, against the computer at three levels.
* **Two campaigns** of fourteen missions each. Some let you choose where to strike.
* **Matches between machines.** One player hosts, and the others join by address.
* **A map editor** for battlefields and missions of your own.
* **Saves and replays.** Every match is recorded by itself.

## Written in Blood

The game is 67,000 lines of Blood and another 36,000 of tests. There is no C or C++ in this repository. SDL2 opens the window, takes the keys and plays the sound. The rules, the computer players, the missions, the map editor, the drawing and the matches between machines are all Blood.

**An order to fire.** The original's reasons why a gun can't fire became one type, and a tank acts on the answer:

```blood
pub enum Fire { Ready, NoAmmo, Facing, Reloading, Turning, Illegal, Cannot, Moving, Range, Cloaked, Busy }
```

```blood
match can_fire(w, r, i, aim, which) {
    .Ready => w.fire(r, i, aim, which)
    .Facing => {
        // turn the turret, or the whole tank, toward the target
    }
    .Cloaked => w.uncloak(r, i)
    _ => {}
}
```

The whole of it is in [sim/arms_act.blood](sim/arms_act.blood).

**A war that can't look at the clock.** In Blood, a function that reads a file, the time or the network has to say so after the word `needs`. Nothing in [sim/](sim/), where the war is worked out, asks for any of them. Try to read the clock in there, and the game doesn't build:

```
this call needs `std.sys.Clock`, which the enclosing definition does not hold
  --> sim/step.blood:12:15
   |
12 |     let now = std.sys.Clock.now()
```

**So every machine sees the same war.** The same start and the same orders always give the same battle. That is what replays and matches between machines stand on: they send orders, not armies. `World.digest` boils the whole state down to one number, and this skirmish gives the same three on Linux and on a Mac:

```
$ ./blood-alert --skirmish quarry --seed 1 --ticks 600 --digest 200
tick 200 digest 7f1f79f2c99b7733
tick 400 digest 4e3ef26a7cc3f89d
tick 600 digest 71e1a64a2444c3a9
```

**Change it and play.** One command builds the whole game. [Building Blood Alert](docs/building.md) has the few things you need first.

```sh
blood build --release -o blood-alert
```

| To read | Start at |
| --- | --- |
| One tick of the war | [sim/step.blood](sim/step.blood) |
| How a gun picks, aims and fires | [sim/arms_act.blood](sim/arms_act.blood) |
| What every unit costs and can do | [rules/](rules/) |
| The missions | [maps/](maps/) |
| The window, keys and sound | [host/](host/) |

## Where it comes from

How things behave is adapted from the Command & Conquer Red Alert source code that Electronic Arts released under the GPL, and rewritten in Blood. [The coverage pages](docs/coverage/) say part by part what is in, what is missing and what is different on purpose.

That release had no maps, missions, pictures, sounds or table of numbers. The battlefields, missions, stories, pictures, music and voices here are this project's own, and so are the [numbers for cost, strength and speed](docs/balance.md). [NOTICE.md](NOTICE.md) names the source and says what was changed. Blood Alert is not affiliated with or endorsed by Electronic Arts, whose trademarks those names are.

## What to know first

* On Linux it needs a working graphics driver with OpenGL. Without one the game can stop at the start and say that the window can't be drawn in.
* The lines between machines are not encrypted. Play on a network you trust.
* Six mission briefings are text only. The others are read aloud.
* There are no films, and nothing stands in for them.
* [Blood](https://github.com/anomalyco/blood) itself is at an early stage, and the part of it that keeps memory safe has known gaps.

Found a bug? Fork it and fix it.

## License

Free to play, read, change and pass on, under the same terms.

GNU General Public License version 3 with additional terms, all in [LICENSE.md](LICENSE.md). The program also contains parts of Blood, whose notices are in [licenses/blood/](licenses/blood/). There is no warranty.
