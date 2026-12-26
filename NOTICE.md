# Notice

Blood Alert is a modified work. It is not the original program and must not be presented as it.

- **Based on:** the Command & Conquer Red Alert source code released by Electronic Arts Inc. (archive revision `0dc09bb1d6188d1ec79ab4765b22a48b75ffee32`). Copyright 2025 Electronic Arts Inc.
- **License:** GNU General Public License version 3 or later, as the source files say, with the additional terms Electronic Arts added under section 7. `LICENSE.md` is the supplied file, unchanged. It covers this whole folder.
- **What changed:** from December 2026 on, the game has been rewritten in the Blood language for this project. The definitions, rules and behavior are adapted from the original C++ and changed along the way. Each adapted file says so at its top. The drawings, words, missions, maps and sounds are new work made for Blood Alert.
- **Pictures:** those in `assets/art/` were made with OpenAI's image model, and each carries a record that says so.
- **Sounds, music and voices:** those in `assets/audio/` were made with OpenAI Sound and edited for Blood Alert. The voices are synthetic: every spoken take used a stock VoiceCaster voice. The words were written for this game.
- **What is not here:** the release came without the retail rules file, maps, missions, sprites, recordings and movies, and none of them have been added. Numbers the release leaves out were chosen for this game. They are marked as original in `rules/`, and a rules file of your own can replace them.
- **Trademarks:** Command & Conquer and Red Alert are trademarks of Electronic Arts Inc. They are named here only to state the origin. Blood Alert has no affiliation with, or endorsement from, Electronic Arts.

There is no warranty. See `LICENSE.md`.

## Parts of Blood in the built program

The built program also contains parts of Blood's standard library and of its `image` package. They are Copyright (c) 2026 Anomaly, under the MIT license. That license and the notices for the works Blood builds on are in `licenses/blood/`, copied unchanged from Blood 0.0.21.

The source of both is public at <https://github.com/anomalyco/blood>, tag `v0.0.21`, in `std/` and `pkg/image/`. The Linux download also carries the source of `image`, in `third-party-source/`.

## SDL2

The Mac app includes [SDL 2.32.10](https://github.com/libsdl-org/SDL/tree/release-2.32.10) for the window, controls and sound. Copyright (C) 1997-2025 Sam Lantinga. See [its zlib license](licenses/sdl2/LICENSE.txt). On Linux the game uses the system's copy of SDL2.
