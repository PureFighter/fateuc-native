# Tester guide

Thanks for testing the native PC port of *Fate/unlimited codes* with rollback netplay. This page is all you need:
installing, playing a session with friends, and reporting. The zip's `README.txt` is the full manual (every setting,
key and file).

> [!IMPORTANT]
> This project contains **none of the game's files or data**. You play from **your own disc image**, made from your
> own copy of the game. Nobody here can give you the game: please don't ask for it, and never share disc images or
> game files in issues or comments.

## 1. What you need

- Windows 10 or 11 (64-bit).
- Your own disc image of *Fate/unlimited codes* (Japan, SLPM-55108) as an `.iso` file.
- A controller, an arcade stick or the keyboard.
- For online: a normal home connection. Port forwarding is not needed in most homes. A cable beats Wi-Fi.
- To report: a free GitHub account.

## 2. Install (about 5 minutes)

1. Open the current release's zip in [`builds`](builds) (the front page names it) and press **Download raw file**
   (the download button at the top right of the file's page).
2. Right-click the zip, **Properties**, tick **Unblock**, **OK**.
3. Extract it into a folder of its own, for example `Documents\FateUC\FateUC-Release-1.4.1` (not inside Program
   Files).
4. Put your `.iso` into that folder, or one level up (`Documents\FateUC`) so that every release finds it.
5. Double-click **`FateUC.exe`**, the launcher (Moonlit). The programs are not signed, so Windows may say "Windows
   protected your PC": press **More info**, then **Run anyway**. If Windows asks whether `ps2run.exe` may use the
   network, allow it. Its new look needs Microsoft Edge WebView2 (Windows 11 has it; Windows 10 gets it with Edge);
   without it the launcher opens its classic screens, which **Settings > Classic layout** also opens.
6. The first start checks the game and your disc, can bring your keys and controller settings over from an older
   folder, and asks for your name: the one other players see. You can change it later in **Settings > Profile**.

## 3. Play

- **Start with practice:** **Home > Practice** puts you straight into a fight against the dummy. Check your
  controller and the picture there first.
- **1 against 1:** one player presses **Host** and gets a 5-digit code, and sends it to the other player only. The
  other player presses **Join** and types it.
- **Casual match:** press **Find a casual match** (Home or the **Lobby** tab). The launcher pairs you with someone who
  has the same game version, the room asks you both to accept, and the match starts with no code to type. You can
  practise while you wait: in the practice, **Select + R1** or the menu's **Network** tab starts and stops the search.
- **Rooms:** one player makes a room in the **Lobby** tab and shares its 6-digit code. Up to 8 players join. Two of
  them **Sit**, both press **Accept**, and the match starts by itself. Everyone else watches it live, and anyone
  waiting can press **Practice** until their turn.
- **In the game:** **F1** opens the menu (**Start** in practice), **F4** shows or hides the session line (ping, input
  delay, rollbacks), **F11** switches full screen. **Cross** confirms and **Circle** goes back in every menu.
- **Keyboard:** **W A S D** to move, **U** Square (L), **I** Triangle (M), **J** Cross, **K** Circle (H); Enter and Esc
  also confirm and go back in menus. Change them in **F1 > Change keys**.
- **Feel:** in **Settings > Online**, **Responsive** has the least input delay, and **Smooth** adds a frame where
  that steadies the picture. Try both and tell us which you prefer at your distance.

## 4. A test session

1. Agree on a time with your friends. Everyone uses the **same release**: different releases don't connect
   (Release 1.4 and 1.4.1 are the same game, and play together).
2. The release's notes in [RELEASES.md](RELEASES.md) say what to try first; then just play.
3. Keep the launcher open while you play. When a game closes, the launcher packs a **report zip** for that session
   (**Settings > Report**, then **The reports on this PC**).
4. Afterwards, each player reports (section 5). A session where everything went well is worth a report too.

## 5. Report

1. Press **Report a problem** in the launcher, in **Settings > Report**. It needs a GitHub account. Your browser
   opens a new issue here with the build, your setup, the ping and your PC filled in, and a folder opens with your
   report zip selected.
2. Write what happened, when, and whether it happened again.
3. Drag **both players'** report zips into the box. Pictures or a short video help a lot: drag them in too.
4. One problem per issue. Without the launcher, open **Issues > New issue** and choose **Report**.

Good to know:

- **Issues are public.** The report zips hide IP addresses, codes and your Windows user folder, but anyone can read
  what you write and attach.
- If a game freezes, wait about **10 seconds** before closing it. Its log then says what each part of the program
  was doing.
- If a game closes by itself, the launcher says how it ended. Run **`Check why the game closed.bat`** in the release's
  folder and attach the text file it writes.
- Never attach your disc image, game files or `.state` files.

## 6. When a new release comes out

- The front page names it, and [RELEASES.md](RELEASES.md) says what changed. PureFighter announces new releases.
- Both players need the new release: older and newer releases don't connect, unless its notes say it plays with
  the one before (as Release 1.4.1 does with 1.4).
- Extract the new zip into a new folder next to the old one. At its first start, **4. Older settings** brings your
  keys, controller settings and disc choice over; type your name again. Keep the old folder until the new one works
  for you. Or close the game and the launcher and copy the new release's files over the old folder: your name and
  history stay too.

## 7. If something goes wrong

| What you see | What to do |
| --- | --- |
| "Windows protected your PC" | **More info**, then **Run anyway** |
| The launcher can't find the disc | Put the `.iso` in the release's folder or the folder above, or pick it in the launcher. Since Release 1.3 an `.iso` of another game or program is passed over, and the launcher says which |
| Can't connect | Check that you're both on the same release, read what the window says, swap who hosts, try again; then report with both zips |
| My controls aren't kept after a restart | Since Release 1.3, **F1 > Change keys**, **F1 > Controllers** and the game's own CONTROLLER SETTINGS are all kept. If one isn't, report it with the zip |
| The game won't close, or the launcher says a game is already running | Since Release 1.2 a game that hasn't closed 8 seconds after you quit ends itself. In the launcher, **Close it...** (then **End it...**) closes a game started outside it |
| The controller does nothing, or shows up twice | In the game's **F1 > Controllers** (or the launcher's **Settings > Play > Open the game's settings**), set Controllers to **XInput only** or **DirectInput only** |
| Hitches, slowdown, input lag, characters jumping | Note the ping and input delay (F4) and when it happened, and report. For slowdown on your own PC, run the launcher's **Benchmark** (under **Replays**; twice the first time) and attach its zip (**Make a zip for an issue**) |
| "DESYNC" | Write down what each screen showed, and report with both zips |

## 8. Who's who

- **PureFighter** runs the project and decides what comes next.
- The code is written with Claude (Anthropic), an AI model. The [front page](README.md#credits) has the credits.
