# Engine boot tests with real mods

`test/boot_test.sh <core> <engine> <pak> <workdir>` forces an engine with the
file name tag, runs 4,000 frames pressing START every 300, and checks the
engine's log: models loaded, a level entered (its data released at the end),
no error shutdown, clean unload. **Boots** means all of these; it is a boot
test, not a play-through.

Core: `make ENGINES_EXTRA=all` (branch `sab`, December 2026), Linux x86_64,
test frontend `test/frontend`.

Mods used (the closest available to each build):

| mod | made for |
|---|---|
| *Streets of Rage Z Megamix* 1.8 | v3.0 Build 3373 |
| *The City of Kaos* 0.1 | v3.0 Build 4453 |
| *Super Final Fight Gold Plus* Rev. 3 | v3.0 Build 4153 |
| *Final Fight: Revival of Rage* | 2018 (needs ≥ 6315 animations) |
| *Mighty Final Fight Forever* 1.00 | v4.0 Build 7555 |
| *Saint Seiya Sagas* | v4.0 Build 7735 |

## Main engines

| engine | upstream | mod | result |
|---|---|---|---|
| 3711 | 2012-07-04 | Streets of Rage Z Megamix | boots (on 4153 the same mod is refused: a script that build no longer compiles) |
| 4153 | 2015-04-23 | Super Final Fight Gold Plus | boots |
| 6391 | 2018-08-21 | Final Fight: Revival of Rage | boots |
| 7555 | 2024-01-09 | Mighty Final Fight Forever | boots |
| 7735 | 2025-05-04 | Saint Seiya Sagas | boots |
| 8025, 8025_webm | 2026 | the synthetic test mod with PNG images (`test/make_test_mod.py --png`) | boots; **no real mod tested**: build 8025 loads still images only as PNG (upstream bd1033d5, 2026-06-01), every real mod above uses GIF images and is refused at its first background |

## Extra engines

| engine | upstream tag | mod | result |
|---|---|---|---|
| 4432 | 2017-03-31 | The City of Kaos | boots |
| 4453 | 2017-04-08 | The City of Kaos | boots |
| 4456 | 2017-04-18 | The City of Kaos | boots |
| 4574 | 2017-12-31 | The City of Kaos | boots |
| 4580 | 2017-12-31 | The City of Kaos | boots |
| 4583 | 2017-12-31 | The City of Kaos | boots |
| 4596 | 2018-01-07 | The City of Kaos | boots |
| 4624 | 2018-01-09 | The City of Kaos | boots |
| 4626 | 2018-01-21 | The City of Kaos | boots |
| 4642 | 2018-01-27 | The City of Kaos | boots |
| 4665 | 2018-02-05 | The City of Kaos | boots |
| 4682 | 2018-02-16 | The City of Kaos | boots |
| 4696 (and 4699, 4701) | 2018-02-24 | The City of Kaos | boots |
| 4742 | 2018-03-17 | The City of Kaos | boots |
| 4750 | 2018-03-24 | The City of Kaos | boots |
| 4905 | 2018-04-04 | The City of Kaos | boots |
| 5134 | 2018-05-06 | The City of Kaos | boots (Revival of Rage: refused, "Invalid animation name") |
| 6119 | 2018-05-13 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6175 | 2018-05-22 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6187 | 2018-05-31 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6196 | 2018-06-03 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6203 | 2018-06-06 | The City of Kaos | **upstream bug**: crashes joining model scripts (lcmScriptJoinMain); the tag stands for 6212 |
| 6212 | 2018-06-19 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6223 | 2018-06-30 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6238 (and 6240, 6245) | 2018-07-02 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6258 | 2018-07-05 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6271 | 2018-07-08 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6276 | 2018-07-09 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6291 | 2018-07-11 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6297 | 2018-07-13 | The City of Kaos | boots (Revival of Rage: refused, the same) |
| 6315 | 2018-07-15 | Final Fight: Revival of Rage | boots |
| 6325 | 2018-07-16 | Final Fight: Revival of Rage | boots |
| 6330 | 2018-07-19 | Final Fight: Revival of Rage | boots |
| 6384 | 2018-08-07 | Final Fight: Revival of Rage | boots |
| 6385 | 2018-08-08 | Final Fight: Revival of Rage | boots |
| 6390 | 2018-08-14 | — | alias of 6391 (same sources) |
| 7142 | 2019-12-08 | Final Fight: Revival of Rage | boots (MFF Forever: refused, A.I. move "boomerang") |
| 7530 (and 7533) | 2023-12-31 | Mighty Final Fight Forever | boots (Revival of Rage: refused, a script constant) |

A refusal is the engine rejecting a command, animation or constant the mod
needs (the mod was made for a newer build): the engine stops with its
message on screen and the core reports it, as with a standalone OpenBOR of
that build.

Still to test with a mod of their own era: 8025 / 8025_webm (a real mod
with PNG images), and, for a second opinion, the 5134 … 6297 builds with a mod of
May–July 2018.
