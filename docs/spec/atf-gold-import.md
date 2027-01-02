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

## Archive map

ATF Gold ships six EALIB archives. Counts are entries in each archive's own
directory; no name appears in more than one archive, so every resource has
exactly one home.

| ATF Gold | Entries | Holds | Where | Fighters Anthology role |
|---|---|---|---|---|
| `ATF_1.LIB` | 959 | art: 947 PIC, 12 FNT | installed; disc `SETUP.ESA` | `FA_1.LIB` |
| `ATF_2.LIB` | 4,187 | everything the game runs on: shapes, type files, missions, theaters (4 T2), dialogs, menus, sounds, 102 XMI and 9 MUS scores | installed; disc `SETUP.ESA` | `FA_2.LIB` |
| `ATF_4B.LIB` | 100 | recorded in-flight music, `AIRnnn.11K` | installed; disc `SETUP.ESA` | optional recorded music (`FA_4B.LIB`) |
| `ATF_10.LIB` | 91 | recorded menu, briefing, win and lose music (all 22 names in `music::MAIN`/`BRIEF`/`WIN`/`LOSE`), aircraft narration, 35 CB8 films | disc only, loose beside `SETUP.ESA` | optional recorded music (`FA_4D.LIB`) |
| `ATF_3.LIB` | 831 | 244 INF reference entries, 587 PIC | disc only, loose | none yet |
| `ATF_4C.LIB` | 41 | campaign medals, promotions and end screens with their speech | disc only, loose | none yet |

Every name the importer asks for by name, checked against the archive
directories (extraction tools that rewrite `&` to `_` on disk hide this; the
archives use `&` like Fighters Anthology):

| Importer list | Found | Archive | Absent in ATF Gold |
|---|---|---|---|
| `MENU_ART` | 39 of 42 | `ATF_1` | `CHOOSEV.PIC`, `CHOOSEU.PIC`, `CHOOSEM.PIC` |
| `MENU_DATA` | 10 of 10 | `ATF_2` | |
| `DEBRIEF_ART` | 7 of 9 | `ATF_1` | `DEBSCU.PIC`, `DEBSCV.PIC` |
| `DEBRIEF_DATA` | 4 of 4 | `ATF_2` | |
| `MULTIPLAYER_ART` | 35 of 35 | `ATF_1` | |
| `MULTIPLAYER_DATA` | 25 of 26 | `ATF_2` | `MC_NATF.DLG` |
| `SLIDER_ART` | 3 of 3 | `ATF_1` | |
| ejection `RESOURCES` | 16 of 17 | `ATF_2` | `KBAIL.SEQ` |
| music scores | 9 of 9 | `ATF_2` | |
| recorded music tracks | 22 of 22 | `ATF_10` | |
| creator resources | 18 of 18 | `ATF_1`, `ATF_2` | |

The resources chosen by content rather than name (aircraft dependencies,
theater scenes, ground targets, radio speech) are read from `ATF_1` and
`ATF_2` together, as from `FA_1` and `FA_2`; which of them resolve is found
by running the import.

Unresolved: what a player sees in Fighters Anthology where the seven absent
files are used (three aircraft-choice screen variants, two debrief screens,
one multiplayer dialog, one ejection sequence), and whether ATF Gold shows
something else there.

## Aircraft list

Research of 2027-01-01, from `tore-formats/src/aircraft.rs` and the ATF
Gold archives (`ATF_1`, `ATF_2`, Patch 2 install and disc give the same
directories).

### How T.O.R.E uses it

- `AircraftId` is a compiled enum of reviewed identities. `ALL` (70) is
  what the importer resolves; `SELECTABLE` (72) adds two runtime variants
  (`Faxx` on the `F22N` record, `TornadoClean` on the Tornado's).
- Each identity carries hand-reviewed names: its `.PT` record, `.HUD`,
  model stem (`<stem>.SH`), cockpit picture, instrument panel
  (`~<cockpit>_P.PIC`) and, for most, a `.PTS`. `dependency_report` stops
  at the first of these that the archives lack ("aircraft import missing
  A4E.PT").
- Around 80 files across the simulation, AI, session and app use the enum
  for per-aircraft behaviour: extra stations, bay rules, flight-model
  corrections, guns, radar, probe groups, helicopter and powered-lift
  flags, cockpit sheets.
- Record corrections (`aircraft_corrections.rs`) apply only while every
  replaced value still holds the retail number, so a different ATF record
  is read as it is. Station changes (`aircraft_stations.rs`) are "guarded
  additions" by row index; whether each guard holds for the ATF records is
  not yet checked.
- The Quick Mission creator offers only identities whose record was
  imported and parses as that identity, so a pack without some aircraft
  already shows a shorter list there. Other readers of `ALL` (AI wings,
  missions, replays, the network wire) have not been checked for absent
  aircraft.

### What ATF Gold carries

53 of the 70 identities find every reviewed file in ATF Gold. 17 do not:

| Missing in ATF Gold | Identities |
| --- | --- |
| The record and model | `A4E`, `F22N` (so also `Faxx`), `V22`, `AH64`, `CH47`, `MIG17F`, `F4B`, `F4J`, `B747`, `A310`, `M25`, `A7V` |
| Only the reviewed HUD | `MIG21` (`MIG21.HUD`), `F4E` and `F4G` (`F4.HUD`), `F104` and `A10` (`F104_C.HUD`) |

For the five HUD-only cases the ATF record names a HUD that is present:
`MIG21.PT` names `SU33.HUD`, `F4E.PT` and `A10.PT` name `F14CC.HUD`,
`F104.PT` names `F14.HUD`. The ATF records therefore differ from Fighters
Anthology's at least there; how far they differ elsewhere is not measured.

ATF Gold has 105 `.PT` records; 47 are on no T.O.R.E list. With a cockpit
panel in the archives, so likely flyable by the player: `ASTOVL` (with
`ASTOVLE`, `ASTOVLF`, `ASTOVLV` skins, panel `~AST_P`), `E2000` (`~EF2_P`),
`F29` (`~F29_P`), `SEAHAR` (`~SEA_P`), `~MOTH` and `~QUE` (`~~MOTH_P`,
`~~QUE_P`). The rest are AI or scenery aircraft: `A6`, `EA6`, `AN74`,
`AURORA`, `BLIMP`, `C17`, `C5`, `E8`, `IL96`, `KC135`, `SH60`, `CMCHE`,
`GAZ`/`GAZE`/`GAZV`, `KA50`, `TIGRE`, `SFR`/`SFRV`, `FSX`, `J7E`, `MIG27`,
`MIG29M`, `MR3`/`MR3E`, `Q5`, `SPE`, `SU24`, `SU33`, `SU37` and the drones
`DRNA1`, `DRNA2`, `DRND1`, `DRND2`, `DRNR1`, `DRNR2`, `DRNR2E`, `DRNR3`.
(`ASTOVL.PT` and `F29.PT` name `AST.SH` and `F29.SH`; each record names
its own model and HUD, as the FA ones do.)

### Plan

A. **(Done, 53 aircraft.) Per-game list (implementation, small).** `ALL` becomes a list per
   game. For ATF Gold: the 53 identities above, plus the five HUD-only
   cases with a per-game HUD name taken from the ATF record (spec-derived),
   58 in all. The importer passes the source's list. Check that every
   reader of `ALL` copes with absent aircraft, as the Quick Mission
   creator does. Expected result: the import gets past aircraft and
   reaches theaters and ground targets.
   As coded: `AircraftId::ATF_GOLD` holds the 53 identities with every
   reviewed file, and `AircraftId::imported(game)` gives the importer its
   list. The five HUD-only cases are left out, because the runtime reads
   `AircraftId::hud()` by the reviewed name (`tore-app` `aircraft.rs`,
   `assets.rs`, `weather.rs`); they need a HUD name per game there first.
   Loading an ATF pack is a further step: the pack check in `tore-app`
   `assets.rs` requires every identity of `ALL`, every theater and the
   seven files ATF Gold lacks.
   With the list in place the disc import passes the aircraft and stops at
   the shared combat resources: "FA combat profile missing &AIREXP3.11K".
   ATF Gold has `&AIREXP1` and `&AIREXP2` but not `&AIREXP3`, `4` or `5`;
   the other 66 of the 69 `COMBAT_RESOURCES` are present. The sounds come
   from FA's explosion table (`0x4f46c8`, `tore-sim` `combat/blast.rs`);
   ATF Gold's own table is not yet found.
B. **ATF-only player aircraft (implementation, per aircraft).** Each needs a
   new identity with the reviewed names above, a label, probe group and
   flags, and a flight check, the same work T.O.R.E's bomber and variant
   batches did. Start with the ATF Gold headline aircraft (`ASTOVL` and its
   skins, `E2000`, `F29`, `SEAHAR`); `~MOTH` and `~QUE` last.
C. **ATF-only AI aircraft (later).** Transports, helicopters, drones and
   the remaining jets, needed where ATF missions place them.
D. **Record differences (research).** Compare the same-named ATF and FA
   records field by field wherever T.O.R.E has a reviewed correction or
   station change, so those tunings are kept only where they still fit.

## Explosion table

Research of 2027-01-01, same method as the flares: strings, then the
pointers to them, then the record run. Layout as in
[explosions](../formats/explosions.md) (48-byte records, types 15 to 38).

| Build | Table base (type 0) | Type 15 record | Index code |
| --- | --- | --- | --- |
| ATF Gold 1.00 (disc) | `0x4e6b00` | `0x4e6dd0` | `0x48ace4`: `lea ebp,[eax+eax*2+0x4e6b00]` |
| ATF Gold 1.00F Patch 2 | `0x4d72c0` | `0x4d7590` | `0x43cdb4`: `lea ebp,[eax+eax*2+0x4d72c0]` |

The Windows 11 fix leaves the data section unchanged, so the fixed
`atf.exe` carries the Patch 2 table at the same address. FA's table is at
`0x4f46c8`.

Both builds hold the same 24 records (types 15 to 38; type 39 is not a
record), and every value T.O.R.E models (size, lifetime, surface flag,
full and silent distances) equals FA's row for row. The recordings differ
in six rows only:

| Types | FA (`tore-sim` `combat/blast.rs`) | ATF Gold |
| --- | --- | --- |
| 28, 29 (heavy flak) | `&AIREXP1`, `2`, `4`, `5` | `&AIREXP1`, `2` |
| 30 to 33 (aircraft destroyed and its substitutes) | `&AIREXP1`, `2`, `3` | `&AIREXP1`, `2` |

So the three recordings the import misses are FA-only by design, not
absent data. For the port:

- `aircraft::COMBAT_RESOURCES` needs a per-game form without `&AIREXP3`,
  `4` and `5` for ATF Gold (import and pack check).
- `combat/blast.rs` needs ATF Gold's six rows, or the rows read from the
  executable at import as the flare layout is (`TORE_FLARE_V1`). Either
  way the game must know which game its pack came from, the same need as
  the per-game HUD names and the pack check.

As coded (2027-01-01):

- A pack's game: `source::Build::game()` and `Source::game()` (Fighters
  Anthology when the entry is missing or names no reviewed build, as for
  every earlier pack). `Assets::game` holds it; the app hands it to the
  audio with `Audio::set_game`.
- `aircraft::combat_resources(game)` leaves out
  `FIGHTERS_ANTHOLOGY_ONLY_COMBAT_RESOURCES` for ATF Gold; the importer
  (`dependencies_for`) and the pack check use it.
- `blast::sounds_in(game, kind)` and `blast::recording_in` give ATF Gold's
  rows 28 to 33 `&AIREXP1` and `&AIREXP2`; the spatial audio plays by the
  pack's game. Every other number of the table is shared, so the drawing,
  sizes and sound distances are unchanged. `recording` stays Fighters
  Anthology's, for the offline tools and tests.
- With this the disc import passes every combat check and stops in the
  pack check at `UKR.T2` (item 4 of Remaining import gaps).

## Remaining import gaps (survey)

Research run of 2027-01-01 against the mounted ATF Gold disc, after the
per-game aircraft list. A temporary local patch (never committed) turned
every first-missing-name stop after the aircraft step into a report line,
ran the real import once, and checked the final pack check's lists by name.
Presence only: files that are present but fail to parse would show up
later. Everything not listed here was found.

| Step | Missing in ATF Gold | Why |
| --- | --- | --- |
| Shared combat resources (`COMBAT_RESOURCES`, also the pack check) | `&AIREXP3.11K`, `&AIREXP4.11K`, `&AIREXP5.11K` | From FA's explosion table (`0x4f46c8`); ATF Gold has only `&AIREXP1` and `2` |
| Theaters (pack check `THEATERS`) | `APA`, `CUB`, `GRE`, `IRA`, `LFA`, `NSK`, `PGU`, `SPA`, `TVIET`, `WTA` | ATF Gold has four full theaters: `BAL`, `EGY`, `FRA`, `VLA` (`.MM` and `.T2`) |
| Theater scenery (`scene_dependencies`) | 236 textures for `KURILE.MM`, 28 for `UKR.MM` | ATF Gold carries `KURILE.MM`, `UKR.MM` and `VIET.MM` without their `.T2` or textures; the importer takes every recognised base layout |
| Pack check fixed names | `UKR.T2`, `TVI0.PIC` | The pack check assumes FA's Ukraine and Vietnam |
| Ground-target templates (`surface_set`, soft) | 76 templates from T.O.R.E's copy of FA's template table (`~QAP*`, `~QC*`, ..., `~QWT*`), plus 58 unit and object records named by FA's Vietnam templates (`~QVAAA.M` and others) | ATF Gold has its own 36 Quick Mission templates for its four theaters: `~QB*` (Baltic), `~QE*` (Egypt), `~QF*` (France), `~QV*` (Vladivostok), so T.O.R.E's FA `~QV` names collide in prefix only |
| Menu art, debrief, multiplayer, ejection | The seven FA-only files of the archive map | As above |
| Aircraft in the pack check | Every name of the 17 identities left out | The pack check walks `ALL` |

Found in full: the ordnance sounds, the music scores and their tracks, the
other 66 combat resources, every file of the 53 ATF Gold identities, and
no station-seed or BRF-string dependency of their records is missing.
Radio phrases stay unavailable (table not researched, optional).

What this means for the port, in order:

1. (Done for the import.) Theaters per game: T.O.R.E's theater list and
   the scene layouts it takes become per game (ATF Gold: `BAL`, `EGY`,
   `FRA`, `VLA`), and the pack check's fixed Ukraine and Vietnam names
   follow the game. As coded: `theater::game_theaters(game)`; the importer
   takes scene layouts and theater resources only for those codes, so the
   leftover `KURILE.MM`, `UKR.MM` and `VIET.MM` are skipped. With the
   combat check bypassed locally for one run, the disc import then passes
   scenery and ground targets and stops at the pack check (combat
   resources first); the pack check is item 4.
   Found on that run: from the disc, `ATF_4B.LIB` is a compressed entry of
   `SETUP.ESA`, which the container reader cannot serve in place, so the
   in-flight music is unavailable from the disc (optional; an installed
   folder has it loose). Fighters Anthology's music archives are stored
   entries.
2. (Researched, see Explosion table.) Explosion table: ATF Gold's table
   equals FA's except that six rows drop `&AIREXP3`, `4` and `5`.
3. Ground-target templates: find ATF Gold's template table in `atf.exe`
   (research, like the creator lists).
4. (Done, see Pack check.) Pack check per game: read the game from the
   pack's source entry and check that game's lists (aircraft, theaters,
   the seven FA-only files).
5. After these, parse checks on present files, then a first load in the
   game.

## Pack check

Research and code of 2027-01-02. The game's pack check (`tore-app`
`assets.rs`, `Assets::decode`) now reads the pack's game (`Assets::game`,
from the source entry) and checks that game's lists:

- Theaters: `theater::game_theaters(game)`, each `.MM` and `.T2` (FA: the
  sixteen, as before by `.MM`; ATF Gold: `BAL`, `EGY`, `FRA`, `VLA`). The
  fixed `UKR.T2`/`UKR.MM` and the `TVI0.PIC` check stay Fighters
  Anthology's.
- Aircraft: `AircraftId::imported(game)`.
- Menu, debrief and multiplayer lists: less
  `selection::FIGHTERS_ANTHOLOGY_ONLY` for ATF Gold
  (`selection::carried`).
- Main-menu backgrounds: `menu::backgrounds(game)`. Both ATF builds name
  `CHOOSE3`, `CHOOSEM` and `CHOOSEAC` together (disc `0xd8ce0`, Patch 2
  `0xe1520` in the file) and the archives carry `CHOOSE3.PIC`,
  `CHOOSEAC.PIC` and `CHOOSEM.MNU`, so ATF Gold's backgrounds are
  `CHOOSEAC` and `CHOOSE3`. The menu palette before a background is chosen
  is the first background's (FA: `CHOOSEV`, as before).
- Debrief backgrounds: the debrief draws one of those the pack carries.
  Both ATF builds name `DEBSCR` and `DEBSC3` beside `BRIEFSCR` and
  `BRIEFSC3` (disc `0xd8d80`, Patch 2 `0xe15c0`).

The developer snapshot paths that name `DEBSCV.PIC` and the preview tools
that default to `UKR` stay Fighters Anthology's.

### Aircraft names

With the lists per game, the pack check stopped on 21 of the 53 ATF Gold
records: "unreviewed FA aircraft variant". The record's short name equals
the reviewed one, but its long name differs: Fighters Anthology's carry
padding (`F- 14D Tomcat`, `F-  5E Tiger`) or an `(AIR)` tag
(`E-3 AWACS Sentry (AIR)`), ATF Gold's do not (`F-14D Tomcat`,
`E-3 (AWACS) Sentry`), and the F-22's is `F-22A` for `F- 22A Raptor`.
`AircraftId::atf_gold_names` holds ATF Gold's pair for those 21, and the
parser accepts either reviewed pair. Read from the Patch 2 archives; every
one of the 53 records then parses.

### Disc data and Patch 2 data differ

The importer's research above read the installed Patch 2 archives. The
disc's archives (inside `SETUP.ESA`) are the 1.00 data, and they are not
the same:

- `ATF_1`: 959 entries in both; 2 pictures differ.
- `ATF_2`: 4215 entries on the disc, 4187 installed. Every record and
  module differs (all `.PT`, `.JT`, `.NT`, `.OT`, `.SEE`, `.ECM`, `.GAS`,
  `.HUD`, `.DLG`, `.MNU`, `.CAM`, `.MC`; 28 of 247 `.M`; 2 of 11 `.TXT`).
  Patch 2 rebuilt them.
- 28 entries are on the disc only: Quick Mission templates for Kurile
  (`~QK*`), Ukraine (`~QU*`) and FA's Vietnam (`~QV` `AAA`, `BARG`,
  `BRDG`, `BUNK`, `CARGO`, `COMM`, `SAM`, `STRG`, `TRUCK`). The survey's
  "needed by `~QVAAA.M`" gaps came from these.
- Four disc dialogs have no `CODE` section (sections `.reloc`, `$$DOSX`
  only): `NETIPX2.DLG`, `NETJOIN.DLG`, `NETNEW.DLG`, `NEWNET.DLG`. The pack
  check stops on `NEWNET.DLG` when importing from the disc. The Patch 2
  copies have one and parse, as do all 88 Patch 2 dialogs and 12 menus.

So an import from the disc reads 1.00 data, while the game the owner plays
is Patch 2. (Resolved below: the installed game is now the source.) Importing the installed folder reads Patch 2 data; it needs
the Windows 11 fixed `atf.exe` (`1a8408d7...`) accepted, whose data
section and table addresses equal Patch 2's (owner decision).

## What the import needs

1. Two ATF build identities with the addresses above, kept apart from the
   two `FA.EXE` builds so a Fighters Anthology pack can never be read with
   ATF addresses.
2. (Done.) A creator contract per game: the same 33 + 16 list shape for Fighters
   Anthology, and 33 + 4 with counts 20/4 for ATF Gold, or a cache format
   that carries its own counts.
3. (Done.) Archive names by game: `ATF_1.LIB` where the importer reads `FA_1.LIB`,
   `ATF_2.LIB` for `FA_2.LIB`, and `ATF_4B.LIB` and `ATF_10.LIB` as the
   optional recorded music. From a disc, `ATF_10.LIB` is a loose file beside
   the container, not a container entry, so a disc source must also look
   beside its container.
4. A fallback where the seven absent files are used, or leaving those
   screens out for ATF Gold.
5. An aircraft list per game (see Aircraft list, Plan A to D). 58 of the
   70 Fighters Anthology identities can be imported from ATF Gold, five of
   them with the HUD the ATF record names; 47 ATF-only records have no
   identity yet.

## Installed Patch 2 with the Windows 11 fix

Owner decision of 2027-01-02: import from the installed, patched game. Its
`atf.exe` (`1a8408d7...`) carries the community Windows 11 fix. Compared
with Patch 2's (`b13aa518...`, kept as `atf.exe.bak`), the file has the same
size and differs in 30 bytes in 24 runs, all in `.text` between `0x45d060`
and `0x45d71e`: each `cli` (`fa`) or `sti` (`fb`) made `nop` (`90`). No byte
of any data table changes, so `Build::AtfPatch2Win11` has Patch 2's layout
in every address (spec-derived; the test checks the two layouts are equal
but for build, name and hash).

Result, importing `game/` with `--import-only`: the pack is written. The
game then loads it (pack check passes), starts in ATF Gold's first theater
(`BAL`, opinionated, since ATF Gold's own start theater is untraced) when
`--theater` is not given, and the snapshot background is the game's first
(FA: `CHOOSEV`, as before). Main menu, outside view and cockpit of the
F/A-18D in `BAL` render from ATF Gold's data.

Open, seen on that run: `BAL` places `HAWKRDR.NT` surface units, which ATF
Gold's archives lack ("does not aim: missing HAWKRDR.NT"). They do not stop
the load.

