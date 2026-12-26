# Building Blood Alert

Everything here runs from the game's own folder, the one with `package.blood`.

For an Apple silicon Mac, see [how to make the Mac app](mac.md).

## Build it

You need [Blood](https://blood-lang.org), and Clang 16 or newer with lld. The toolchain is pinned to 0.0.21 in `package.blood`, and Blood downloads that version by itself. The one package the game uses is Blood's own `image`. With Socket Firewall installed, `sfw blood pkg fetch` checks it on its way in.

```sh
blood pkg fetch
blood build --release -o blood-alert
./blood-alert
```

On Linux it needs SDL2 on the machine it is played on (`sdl2` or `sdl2-compat`, on Debian and Ubuntu `libsdl2-2.0-0`). The program finds it when it starts, so checking, testing and building need no SDL2. The x86-64 build needs a processor with AVX2 (x86-64-v3). The program finds its `assets` folder by itself, beside the program.

## Without a window

```sh
./blood-alert --skirmish quarry --seed 1 --ticks 200 --digest 50 --shot x.png
./blood-alert --mission SCG01EA --script clicks.txt --size 1440x900
./blood-alert --replay FILE
```

The first lets computer players fight, prints digests to compare and draws the last tick. The second acts out clicks and keys. The third plays a recording back, says how much of it went the same way, and fails if any of it went another. A script has a line for each deed, with the beat it comes at first, 15 beats to a second:

```
10 click left 640 420
20 key g
22 type Hello
30 shot menu.png
40 press left 200 200
44 release left 500 420
60 quit
```

[app/script.blood](../app/script.blood) lists every word, `--help` every option. The same script always gives the same run. Only in the lobby of a match between machines the beats go by the clock.

Two programs on one machine can prove that both see the same world. Both print the same digests. Each plays by the name, nation and color in its `--data` folder, if it has one, and the host's `--skirmish` can name a map of that folder. Use two terminals. Start the host in the first:

```sh
./blood-alert --host 4000 --skirmish crossfire --players 2 --ticks 3000 --digest 500 --orders 1
```

Give it a moment to start, then run the guest in the second, within a minute:

```sh
./blood-alert --join 127.0.0.1:4000 --ticks 3000 --digest 500 --orders 2
```

`--resume PORT` in place of `--host PORT` goes on with the match that was saved together in the `--data` folder.

If the setup page was last left with **Capture the flag** on, a host started with the same `--data FOLDER` plays for flags too.
