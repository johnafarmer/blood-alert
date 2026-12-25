# Independent classic format checks

These tests use the original source's layouts and tables to check the public Blood interfaces. The fixtures are small, hand-built byte strings with invented settings and pixels.

- `codec` covers each compression command, its count limits, overlapping copies, pack boundaries and file name IDs.
- `mix` covers plain, extended, nested and protected headers, indexed reads and body digests.
- `ini` covers line handling, typed values, edits, text, base64 and the digest of the saved text.
- `catalog` checks the thirteen scenario lists and the script, theater and tile values used with them.
- `art` covers key and delta sprite frames, template holes, fonts, shapes, string tables, palettes, PCX and CPS.

The combined fixture opens a scenario and a sprite out of an archive, then reads settings, a packed overlay byte and the pixels of a delta frame. Seeded cases feed short noise, cuts and byte changes to the readers. The tests expect typed errors for invalid data when the original would read beyond the supplied bytes.

Run from the game's own folder with `blood test classic/checks`. For more malformed inputs, run `blood test classic/checks/reader_tests.blood -k seeded --seeds 1024`.
