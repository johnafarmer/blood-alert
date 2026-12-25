<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/banner.jpg">
    <img src="docs/images/banner.webp" width="100%" alt="BLOOD ALERT in bone letters. Blood runs down over them and drips into a dark pool that mirrors it all.">
  </picture>
</p>

<h3 align="center">Every ore field is paid for in blood.</h3>

<p align="center">A strategy game of bases, armies and ore, written in the <a href="https://blood-lang.org">Blood</a> programming language.</p>

<p align="center"><img src="docs/images/divider.jpg" width="100%" alt="A thin slice of the same dark pool."></p>

## A base at work

<p align="center"><img src="docs/images/battlefield.jpg" width="100%" alt="A battlefield seen from above at an angle. A base of gray buildings with red stripes stands on grass between two fields of golden ore: power plants with cooling towers, refineries, a radar dish and a vehicle works. Gray tanks wait along a dirt road. A panel on the right shows the money, a small map and the tanks and soldiers that can be made."></p>

This is the game itself, during Cape of glass, the last mission of one of its two campaigns.

## Play it

**[Download Blood Alert 0.1.0 for Linux](https://github.com/johnafarmer/blood-alert/releases/download/v0.1.0/Blood-Alert-0.1.0-linux-x86_64.tar.gz)** (308 MB). Then unpack it and start the game:

```sh
tar xzf Blood-Alert-0.1.0-linux-x86_64.tar.gz
cd Blood-Alert
./blood-alert
```

It needs x86-64 Linux with glibc 2.38 or newer, SDL2 (the package `sdl2` or `sdl2-compat`, on Debian and Ubuntu `libsdl2-2.0-0`) and a processor with AVX2, which most have had since 2013. On an older one it stops at once. The [release page](https://github.com/johnafarmer/blood-alert/releases/tag/v0.1.0) has the checksums and the source, and you can also [build it yourself](docs/building.md).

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

## Where it comes from

How things behave is adapted from released source code and rewritten in Blood. [The coverage pages](docs/coverage/) say part by part what is in, what is missing and what is different on purpose.

That release had no maps, missions, pictures, sounds or table of numbers. The battlefields, missions, stories, pictures, music and voices here are this project's own, and so are the [numbers for cost, strength and speed](docs/balance.md). [NOTICE.md](NOTICE.md) names the source and says what was changed.

## What to know first

* Only Linux has been tested for this version.
* It needs a working graphics driver with OpenGL. Without one the game can stop at the start and say that the window can't be drawn in.
* The lines between machines are not encrypted. Play on a network you trust.
* Six mission briefings are text only. The others are read aloud.
* There are no films, and nothing stands in for them.
* [Blood](https://github.com/anomalyco/blood) itself is at an early stage, and the part of it that keeps memory safe has known gaps.

## License

GNU General Public License version 3 with additional terms, all in [LICENSE.md](LICENSE.md). The program also contains parts of Blood, whose notices are in [licenses/blood/](licenses/blood/). There is no warranty.
