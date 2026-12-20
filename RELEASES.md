# Releases

## Release 1.4.1 (test 26), 20 December 2026

Moonlit, the new launcher with a casual match search, the search inside the practice, clearer tabs and input
display, and the launcher's colours in the game. **It plays with Release 1.4**: both are test 26, the same game
underneath. It doesn't play with Release 1.3 or older.

- **Moonlit, the launcher (0.12.5).** A new look, and the lobby: **Find a casual match** (Home or the Lobby tab)
  pairs you with someone who has the same game version, your region first and after a minute anyone. The room asks
  you both to accept, one of you hosts, and there's no code to type; after a match it asks again for a rematch.
  Casual matches are never rated. You can practise while you wait, and you hear a sound when a match is found (the
  launcher's own chime, or your own `.wav`). **Friends:** send a request from Recently played or by a player id.
  Your player id, and a backup of it, are in **Settings > Profile**. Rooms (Lobby), Host and Join (Home), History,
  the Benchmark (Replays) and Reports (Settings > Report) are all still there, and **Settings > Classic layout**
  opens the old screens. Its notes are `README-launcher.txt`. The new look needs Microsoft Edge WebView2 (Windows 11
  has it; Windows 10 gets it with Edge); without it the launcher opens the classic screens.
- **Search while you practise.** The practice menu (Start) has a new tab, **Network**: Search for a casual match /
  Stop searching, the time the search runs, your region, and what the launcher says. It works in a practice started
  from the launcher. **Select + R1** (Back + RB on Xbox, Share + R1 on PlayStation) starts and stops the search
  without opening the menu; Select + Cross still plays your recording. While the launcher searches, a line at the
  bottom centre of the screen says so, with a blinking dot and the time; then **Match found:** and the other
  player's name, until the prompt asks you both to accept. Your practice closes and the match starts.
- **Clearer tabs.** The practice menu's tabs are buttons on a band of their own, the open one light cyan. With five
  tabs they use short names: Training, Record & play, Network, Game, Display. L1 and R1 (or Tab) switch them.
- **A clearer input display.** In the input history and the stick display, the buttons you aren't pressing are
  greyed and see-through, so the layout shows only faintly; the pressed ones are bright, with white symbols and a
  white edge. The newest line has a band behind it.
- **The launcher's colours** (navy, light cyan and white) in the quick menu, the practice screens, the match prompt
  and the vote after a match. `keys.ini` `menu_highlight = amber` keeps the solid amber bar of the row you're on.
- **The same game as Release 1.4.** A match recorded with Release 1.4 replays the same on 1.4.1, checkpoint for
  checkpoint. More of the game's vector programs are built in (374, Release 1.4 had 315).

**Download** [`builds/FateUC-Release-1.4.1.zip`](builds/FateUC-Release-1.4.1.zip). To update from Release 1.4, close
the game and the launcher, then either copy the new folder's files over your Release 1.4 folder (your keys,
settings, name and history stay), or extract it into a new folder: at its first start, **4. Older settings** brings
your keys, controller settings and disc choice from the old one. This release contains none of the game's files or
data either: it runs from your own disc image.

**Try first:** a practice from the launcher, then **Network > Search for a casual match** (or Select + R1) and the
line at the bottom of the screen; the input history (Training tab). With a friend on 1.4.1: **Find a casual match**
at the same time.

**SHA-256** of `FateUC-Release-1.4.1.zip` (33,764,864 bytes): `930bfa9808bcb4732401378e5ffa5ca646424144b9f28a8ddb3f6a8a4fda6f1a`

## Release 1.4 (test 26), 28 November 2026

The benchmark in the launcher, the vote after a match fixed, and watching tested. **Both players need Release 1.4**:
it doesn't play with Release 1.3 or older (the game's simulation changed), with codes or in rooms.

- **The benchmark is built in.** The launcher's new **Benchmark** tab runs it: the game plays a CPU match by itself
  (Saber against Archer, about 2 minutes; don't touch it, Esc stops it) and then says how the game runs on your PC
  (full speed, small dips, too slow), what to try, and the numbers: speed in the fight, the slowest frames, frame
  times, stutter, button to screen, the processor and the graphics card, each with its change since your last run.
  `Benchmark.bat` runs the same without the launcher. Your keys, controllers and settings are never used.
- **Measure a match...** (on Benchmark and History) measures one of your own matches the same way. Only matches
  played with this release can be measured.
- **Make a zip for an issue** packs a run's numbers and logs; **Report a problem** then fills the issue with the main
  numbers. The first run after a new release or graphics driver can show a hitch while the graphics card prepares
  the game's effects: run it again for your PC's usual numbers.
- **Both players pick after a match again.** In the vote, Cross and Circle both pick, whichever you press. In 1.3 a
  player who pressed Circle could not pick, and when the time ran out the game went to Character Select. No press
  reaches the game's own menu until the vote has decided, and watchers see each pick under the score.
- **Watching was tested** with one to three watchers: from the start, late (during a round, during the vote, after
  a rematch), over a slow and a lossy connection, with different screen shapes and button layouts. Each followed the
  match to its end with the same game as the players. `Watch test - one PC.bat` plays a scripted session with two
  watchers on your PC (a few minutes, nothing to press) and leaves one zip with every log.
- **The launcher (0.9.0)** has the Benchmark tab (Ctrl+6).

**Download** [`builds/old/FateUC-RollbackTest-26.zip`](builds/old/FateUC-RollbackTest-26.zip). To update, close the game and the launcher, then
either copy the new folder's files over your Release 1.3 folder (your keys, settings, name and history stay), or
extract it into a new folder: at its first start, **4. Older settings** brings your keys, controller settings and disc
choice from the old one. This release contains none of the game's files or data either: it runs from your own disc
image.

**Try first:** the Benchmark tab (twice), then a match online and its vote with Circle; if you can, watch a room's
match or run the watch test.

**SHA-256** of `FateUC-RollbackTest-26.zip` (32,436,672 bytes): `e5eb335e773ef8fbc741c293a89fa7b79449af5028ddacf95ebf45744511aac3`

## Release 1.3 (test 25), 21 November 2026

Menus, buttons and keys, from your notes. **Both players need Release 1.3**: it doesn't play with Release 1.2 or
older (the game's simulation changed), with codes or in rooms.

- **Cross confirms and Circle goes back** in every menu: the game's own (title, main menu, character and stage
  select, OPTION, the pause menu, after a match) and ours (the F1 menu, the practice menu, Change keys, MATCH READY,
  the game's own window). In a fight the buttons keep their meaning (Circle is H, Cross is RG). The game's own
  pictures of the buttons still show a circle beside "decide". `menu_confirm = circle` in `data\keys.ini` brings back
  the old way.
- **The game's own button settings are kept:** CONTROLLER SETTINGS (in OPTION, or the pause menu in a fight) is
  remembered on your PC and used in Play offline, practice, Host/Join and rooms. Online each player keeps their own:
  the two games send them to each other when they connect, and watchers and replays get them too.
- **The score at the end of a match:** while both players pick Rematch, Character Select or Main Menu, each player's
  wins in the session show on their own side (in a room, the set's score).
- **Menus:** the chosen line of the F1 and practice menus has a see-through white-grey bar, and L1/R1 switch the
  tabs. Long lists (Change keys, the move list) have two levels: Cross goes into the list, which scrolls; Circle comes
  back out.
- **New default keys** for a new `keys.ini`: **W A S D** to move, **U** Square (L), **I** Triangle (M), **J** Cross,
  **K** Circle (H), O R1, P L1, Esc Start. An existing `keys.ini` keeps your keys: **F1 > Change keys > Put back the
  default keys** takes the new ones.
- **The disc image is checked:** the launcher and the game take only an `.iso` of Fate/unlimited codes (SLPM-55108).
  An Android installer or another game's `.iso` in the same folder is passed over, with words, and a wrong file you
  choose is refused (before, the first `.iso` by name could be taken and the game closed at once).
- **The launcher (0.8.1):** **Report a problem** is at the bottom right of its window on every tab, with a note that
  it needs a GitHub account.

**Download** [`builds/old/FateUC-RollbackTest-25.zip`](builds/old/FateUC-RollbackTest-25.zip). To update, close the game and the launcher, then
either copy the new folder's files over your Release 1.2 folder (your keys, settings, name and history stay), or
extract it into a new folder: at its first start, **4. Older settings** brings your keys, controller settings and disc
choice from the old one. This release contains none of the game's files or data either: it runs from your own disc
image.

**Try first:** the game's menus and character select with Cross; your CONTROLLER SETTINGS in the game, then a restart;
the practice menu and Change keys; after a match, the score while you pick.

**SHA-256** of `FateUC-RollbackTest-25.zip` (32,374,067 bytes): `23247ff78cddf7e292e7cef240300c2fa84a181da26aaf094f51e0c37c965656`

## Release 1.2 (test 24), 20 November 2026

Fixes for the first reports, thank you for them. **Both players need Release 1.2**: it doesn't play with Release 1 or
1.1 (the game's simulation changed), with codes or in rooms.

- **Practice no longer freezes when you choose a stage** (issues #1 and #2), and **quitting no longer leaves the game
  stuck** in Windows until Task Manager ends it. Both came from one wait in the game's drawing queue that could miss
  its wake-up while a stage loaded. It's fixed, and a game that still hasn't closed 8 seconds after you quit now ends
  itself (exit code 8), with what was still running in its log.
- **The launcher (0.7.0) and the game stay in step.** A game started by hand (`ps2run.exe`), or one stuck after
  quitting, no longer makes the launcher's starts do nothing: the launcher says so and offers to close it. Requests
  and replies left over from an earlier start are set aside and never act on a later game. When the game doesn't
  start, the launcher says why and what to do.
- **Your controls and settings** are saved whole at each change, a save that fails says so on screen, and controller
  files work in folders with non-English letters. **Older settings** at the first start now also brings your
  controller's button layout. The game's own **OPTION > BUTTON CONFIG** is not kept yet: use **F1 > Change keys** or
  **F1 > Controllers**, which are kept and work online too. The game tells you once when you change its BUTTON CONFIG.
- **Choppy sound at moves like Saber's 236L:** we couldn't make it happen here, but a likely cause is handled: the
  graphics card's programs for the effects a run meets are kept in `data\hw\pipelines.txt` and made before the game
  starts, from the second start on. If you still hear it, please report it: the log now says what each stutter
  waited for.
- **11 more of the game's VU1 programs are built in** (met on stages 1, 3, 4, 5 and 10), instead of running in
  the slower interpreter.
- **Rooms and Host/Join:** a player back from a dropped connection gets the seat that waited; a match whose opponent
  left first ends instead of holding the room; a comeback the room service refuses leaves the room at once, with
  words; Sit, Accept or a start pressed twice counts once.

**Download** [`builds/old/FateUC-RollbackTest-24.zip`](builds/old/FateUC-RollbackTest-24.zip). To update, close the game and the launcher, then
either copy the new folder's files over your Release 1.1 folder (your keys, settings, name and history stay), or
extract it into a new folder: at its first start, **4. Older settings** brings your keys, controller settings and disc
choice from the old one. This release contains none of the game's files or data either: it runs from your own disc
image.

**Try first:** Practice, choosing different stages from the practice menu; quitting the game, from the launcher and
from a game started by hand; then a session or a room with a friend.

**SHA-256** of `FateUC-RollbackTest-24.zip` (32,328,231 bytes): `476a4a265f4c68729f55c7e45fa202a3a26e37c9911a51636f3574f16429d003`

## Release 1.1 (test 23), 20 November 2026

A small update of Release 1. **It plays with Release 1**, with codes and in rooms, so nobody has to update at the
same time.

- **Quieter sound by default:** 75% of Release 1's level. Set your own with a line in `data\keys.ini`, from
  `volume = 0` to `volume = 100` (100 is Release 1's level); the game reads it when it starts. The key tones (F5, F8,
  F9) follow it too.
- **Shorter credits** in `CREDITS.txt`, which the launcher's Settings > About shows.

**Download** [`builds/old/FateUC-RollbackTest-23-1.1.zip`](builds/old/FateUC-RollbackTest-23-1.1.zip). To update a Release 1 folder, copy the zip's
files over it: your keys, settings, name and history stay. This release contains none of the game's files or data
either: it runs from your own disc image.

**SHA-256** of `FateUC-RollbackTest-23-1.1.zip` (31,463,935 bytes): `541355d65bdeb4c0430bfcf9f71cec15d5e0223d96abb36e0808a72c99be47a2`

## Release 1 (test 23), 20 November 2026

> [!IMPORTANT]
> **No game files here.** This release contains **none of *Fate/unlimited codes'* files or data**: no disc image, no
> graphics, sound, music, movies, text or saves. **You need your own copy of the game.** The port runs from **your
> own disc image** every time it starts, and it does nothing without it. Please don't ask for, share or link game
> files or disc images here.
>
> *How it works:* `ps2run.exe` is the game's program, recompiled into a native PC program with
> [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp). Everything it shows and plays is read from
> your disc image.

The first public release of the native PC port of *Fate/unlimited codes* (PS2, Japan, SLPM-55108) with rollback
netplay. Both players need Release 1: older test builds don't connect to it.

**Download** [`builds/old/FateUC-RollbackTest-23.zip`](builds/old/FateUC-RollbackTest-23.zip), then follow
[Get started](https://github.com/PureFighter/fateuc-native#get-started) and the
[tester guide](https://github.com/PureFighter/fateuc-native/blob/main/TESTER-GUIDE.md).

### What it has
- Rollback netplay (GekkoNet) with an automatic input delay in two feels, **Responsive** and **Smooth**; 5-digit
  codes to play one other player, with no port forwarding in most homes.
- **Rooms** for up to 8 players: two seats, a queue, Accept, sets of first to 1, 2 or 3, and everyone else watching
  live in their own window; practice while you wait for your turn.
- **Practice mode** with the dummy's settings, recordings, frame data, English move lists and input history.
- **Widescreen** for every screen shape, controllers and arcade sticks, and a launcher with your profile and
  match history.

### New since the last test build
- **A clean screen:** no test labels, no connection report after each match (it is on the launcher's Reports tab),
  and messages such as "controller connected" go to the log only. F4 still shows or hides the session line.
- **Report a problem** in the launcher: it opens a new issue here with the build, your setup, the ping and your PC
  filled in, and shows your report zip to drag in.
- The code server has a new address; older test builds can't use its codes or rooms any more.

### What to try first
- A room with three or more players: Sit and Accept, watching, practice while you wait, and who stays after a set.
- Report a problem after a session: is everything in the new issue right, and nothing private in it?
- Responsive and Smooth at your distance: which feels better?

Rooms have been tested in the lab and against the live service, but not yet by players on several PCs: tell us how
it goes, good or bad.

**SHA-256** of `FateUC-RollbackTest-23.zip` (31,462,875 bytes): `4df57bf8b9615a122e45ae9bc291b8c665660ca82024a45ed8ee1acef848aab9`
