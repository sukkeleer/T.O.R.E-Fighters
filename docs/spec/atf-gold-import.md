# ATF Gold import tables

> **T.O.R.E: Tasteful Opinionated Reverse Engineered.**
> The thing being reverse engineered is the *experience*, not the executable. We
> trace what a player does and what the game does back, down to the numbers they
> would notice. How the original code achieved it is history: useful evidence,
> never a blueprint. If a sentence below reads like an instruction to reproduce
> the original's internals, it is out of date.
> <!-- tore-header v2 -->

Research mode. Fork-only work (branch `atf-gold`): what T.O.R.E needs from
ATF Gold's executable to import that game the way it imports Fighters
Anthology. Companion to [first-run-import](first-run-import.md), whose
folder and disc detection now also recognises ATF Gold
(`crates/tore-import/src/media_source.rs`, `Game::AtfGold`).

## Evidence and build identity

Read from the owner's retail ATF Gold disc and its retail patch. No retail
bytes are committed; the scanner that found these tables lives outside this
repository (`tools/scan_exe_tables.py` in the owner's remaster project) and
prints addresses only. All addresses are virtual addresses, image base
`0x400000`.

| Build | File | Size | SHA-256 |
|---|---|---|---|
| 1.00 (disc) | `ATF.EXE` in the disc's `SETUP.ESA`, as installed | 1,161,728 | `7b42bca56fdc8ba2588e5551704fbd7785d2fd0265d21447bd227b2bed213662` |
| 1.00F Patch 2 | `ATF.EXE` after the retail patch | 1,170,944 | `b13aa5180041f4cedf58e2bcb05173098685d84e20b5da28852f673a4d31725d` |

A Patch 2 executable that a player has patched to start on current Windows
(27 `CLI`/`STI` bytes replaced with `NOP` at code addresses in
`0x45d060..0x45d71d`) has another fingerprint
(`1a8408d77269f485106c13fa9972f8a81f41f546577fff3614b7e7f83c3795af`) and the
same tables at the same addresses. Whether to accept it is an open decision.

Both builds carry the same three tables in the same grammars the Fighters
Anthology readers already accept. The option texts of the two builds are
byte-identical; only addresses differ.

## Quick Mission creator lists

One dispatch table of 65 branch addresses, each to a `mov eax, list; ret` stub
or to a no-list branch, in the grammar of `ui::creator::Image::list`.

| | 1.00 (disc) | Patch 2 |
|---|---|---|
| Table start (entry 0, not a list) | `0x4624ec` | `0x42936c` |
| Field dispatch (entries 1..30) | `0x4624f0` | `0x429370` |
| No-list branches | `0x462417`, `0x462469` | `0x429297`, `0x4292e9` |
| Target dispatch (entries 61..64) | `0x4625e0` | `0x429460` |

Entries 1..30 correspond one to one with Fighters Anthology's 30 creator
fields (field ids 3..32), with the same no-list positions (ids 6, 9, 12, 23,
26, 29, 30). Two counts differ from the Fighters Anthology contract
(`COUNTS` in `ui/creator.rs`), which a player sees as shorter lists:

| Field ids | Meaning | Fighters Anthology | ATF Gold |
|---|---|---|---|
| 3, 20 | nationality of each side | 60 | 20 (American ... Belorussian) |
| 13 | theater | 16 | 4 (Egypt, Vladivostok, France, the Baltics) |

All other field counts match Fighters Anthology exactly (6, 4, 7, 3, 6, 2, 2,
and 4, 4 for ids 31, 32).

Target lists: Fighters Anthology has 16, one per theater. ATF Gold has 4, in
theater order, with 8, 8, 8 and 9 options (Egypt ends with a canal defense,
France has an aircraft factory, the Baltics list has 9).

Entries 31..60 hold further lists Fighters Anthology does not read through
this table: wing assignments (`Wing 1.`..), and the multiplayer options
(repeat count, delay, range, missiles, bullets, sides, scoring, time, kill
limit). Not needed for the first import; recorded for the multiplayer work.

## Cloud layout

Same grammar as `weather::clouds`.

| | 1.00 (disc) | Patch 2 |
|---|---|---|
| Repeat call (`6A 02 68 00 00 00 02`) | `0x49991a` | `0x4949ca` |
| `cloud1.SH` string | `0x4e96e0` | `0x4ec2d0` |
| First 26-byte record | `0x4e96f0` | `0x4ec2e0` |

Period `0x2000000` (f8), 2 subdivisions. Nine patches, masks alternating 1
and 2, every x and z inside the period, yaw 0, followed by an all-zero
record. The call is the high-detail branch (taken when a detail setting at
`0x54be94` in Patch 2 is 2 or more); the low-detail branch pushes the same
records without the subdivision argument, as in Fighters Anthology.

## Lens flare

Same grammar as `weather::flare`: nine 12-byte circles followed by a
zero-radius record.

| | 1.00 (disc) | Patch 2 |
|---|---|---|
| First record | `0x4dda30` | `0x4ec8e8` |

Offsets (percent) 80, 30, -30, -80, -100, -120, -160, -220, -300; radii 8, 5,
5, 8, 15, 4, 6, 12, 8; fill 266 for the fifth circle, 265 for the rest.

## Radio phrases

Optional for import. Not yet looked for: the Fighters Anthology stem table
(`radio::STEMS`) is a list of 8-byte phrase/recording pointer pairs; ATF
Gold's wing and airport speech needs its own pass.

## What the import needs

1. Two ATF build identities with the addresses above, kept apart from the
   two `FA.EXE` builds so a Fighters Anthology pack can never be read with
   ATF addresses.
2. A creator contract per game: the same 33 + 16 list shape for Fighters
   Anthology, and 33 + 4 with counts 20/4 for ATF Gold, or a cache format
   that carries its own counts.
3. Reading ATF content from ATF archives (`ATF_1.LIB`, `ATF_2.LIB`, ...):
   the archive map is the next research step.
