# Fate/unlimited codes: native PC port with rollback netplay

> [!IMPORTANT]
> **No game files here.** This repository and its downloads contain **none of *Fate/unlimited codes'* files or
> data**: no disc image, no graphics, sound, music, movies, text or saves. **You need your own copy of the game.** The
> port runs from **your own disc image** every time it starts, and it does nothing without it.
>
> Please don't ask for, share or link game files or disc images here. Issues and comments that do are deleted.
>
> *How it works:* `ps2run.exe` is the game's program, recompiled into a native PC program with
> [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp). Everything it shows and plays is read from
> your disc image.

A fan-made native PC port of the PS2 fighting game *Fate/unlimited codes* (Japan, SLPM-55108), with:

- **Rollback netplay** (GekkoNet), with an automatic input delay in two feels, Responsive and Smooth;
- **Rooms** for up to 8 players: two seats, a queue, Accept, and everyone else watches live;
- **Practice mode** with frame data, move lists in English, input history and recordings;
- **Widescreen** for every screen shape;
- **Moonlit, the launcher:** a casual match search (also from inside the practice), friends, your profile and match
  history;
- **A benchmark** in the launcher: how the game runs on your PC, in words and numbers, and the speed of your own matches.

It is not affiliated with or endorsed by Type-Moon, Cavia, Eighting or Capcom.

**Current release: Release 1.4.1** (test 26): [`builds/FateUC-Release-1.4.1.zip`](builds/FateUC-Release-1.4.1.zip). What's in it and
its SHA-256: [RELEASES.md](RELEASES.md). It plays with Release 1.4 (both are test 26), and doesn't connect with
Release 1.3 or older; the screens say so.

## Get started

You need Windows 10 or 11 (64-bit), **your own disc image** of *Fate/unlimited codes* (Japan, SLPM-55108) as an `.iso`
file, and a controller, an arcade stick or the keyboard.

1. Download the current release's zip from [`builds`](builds): click it, then **Download raw file** (top right).
2. Right-click the zip, **Properties**, tick **Unblock**, **OK**. Then extract it into a folder of its own.
3. Put your `.iso` into that folder, or into the folder above it so that every release finds it.
4. Double-click **`FateUC.exe`**, the launcher (Moonlit). The programs are not signed, so Windows may say "Windows
   protected your PC": press **More info**, then **Run anyway**. If Windows asks whether `ps2run.exe` may use the
   network, allow it. Its new look needs Microsoft Edge WebView2 (Windows 11 has it; Windows 10 gets it with Edge);
   without it the launcher opens its classic screens.
5. The first start checks the game and your disc, and asks for your name: the one other players see.

The [tester guide](TESTER-GUIDE.md) has the rest: playing online, rooms, reporting, and what to do when something
goes wrong. The zip's `README.txt` is the full manual (every setting, key and file).

## Play

| In Moonlit, the launcher | What it does |
| --- | --- |
| **Home** | Play offline, Practice against the dummy, **Find a casual match**, and **Host** or **Join** with a 5-digit code |
| **Lobby** | The casual search (your region first, after a minute anyone; practise while you wait), and rooms for up to 8 (in the classic screens for now): two seats, a queue, Accept, and everyone else watches live |
| **Friends** | Your friends and what they play, requests, and the players you met recently |
| **History** | Your online sessions and matches |
| **Replays** | Your replays, and the **Benchmark**: the game plays a CPU match by itself and says how it runs on your PC; **Measure a match...** measures one of your own |
| **Settings** | Profile (your name, stats and player id), Play (the window, and the game's own settings: keys, controllers, picture), Online (Responsive or Smooth, your region, the match sound, Select + R1), Game files (the disc), About (credits), Report (Report a problem, your report zips), Classic layout |

- No port forwarding is needed in most homes: the games meet through a small code server, ask the router to open
  the port, or call each other at once. When they can't get through, the windows say why.
- In the game: **F1** opens the menu (**Start** in practice), **F4** shows or hides the session line (ping, input
  delay, rollbacks), **F11** switches full screen. In a practice started from the launcher, **Select + R1** starts
  and stops the casual search, and the menu's **Network** tab does too.

## Report a problem

Press **Report a problem** in the launcher's **Settings > Report** (it needs a GitHub account). It opens a new issue
here with the build, your setup, the ping and your PC already filled in, and it shows your report zip. Write what happened,
then drag **both players'** report zips into the box. You can also open an issue yourself with the **Report** template.

**Issues are public.** The report zips hide IP addresses, codes and your Windows user folder, but anyone can read
what you write and attach. Never attach game files, disc images or `.state` files.

## Credits

 with thanks: [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) by
  Samir Nuri and exoteric33 (MIT), the recompiler and runtime this port grew from, and ran-j's
  [PS2Recomp](https://github.com/ran-j/PS2Recomp), which recompiled the game first;
  [GekkoNet](https://github.com/PureFighter/fateuc-native)  (BSD-2)
  miniupnpc (BSD-3), zpp_bits (MIT), SDL2 and SDL_GameControllerDB (zlib), wgpu-native (MIT and Apache-2.0), the DirectX Shader
  Compiler and Play!'s MPEG tables (BSD-2); nemesis2000's 16:9 patch, where our widescreen started; the Mizuumi wiki's
  Fate/unlimited codes pages, for the names of the moves. Their licences are in the zip's `licenses` folder.
- **Made with Claude** (Anthropic): the code was written with Claude, an AI model, under PureFighter's direction.
- *Fate/unlimited codes* is by Type-Moon, Cavia, Eighting and Capcom, and its names and marks are theirs. This
  project contains none of the game's files or data.
