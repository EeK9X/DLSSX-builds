# DLSSX guide

Keeps the latest DLSS files from NVIDIA (github.com/NVIDIA/DLSS) and swaps them into your games. Formerly DLSS Sorter.

Three tabs: DLSS files, Games and Settings. Ctrl+Tab or Ctrl+1 / Ctrl+2 / Ctrl+3 switches.

## DLSS files

One folder per type, NVIDIA-signed 64-bit release builds only:

- `SR\nvngx_dlss.dll`: Super Resolution (DLSS upscaling, DLAA)
- `RR\nvngx_dlssd.dll`: Ray Reconstruction
- `FG\nvngx_dlssg.dll`: Frame Generation
- `NR\nvngx_dlssnr.dll`: DLSS 5 Neural Rendering (see below)
- `versions.txt`: version and SHA-256 of each file ("versions (DLSSX).txt" if another program has a versions.txt there)

Check for new DLSS only looks up NVIDIA's latest release. Download / Update to fetches only the three SDK files (about 115 MB). Drop an SDK zip or folder on the window, or click the drop area to choose one. If it's NVIDIA's own SDK, DLSSX offers to move it to the Recycle Bin afterwards. Any other folder or zip stays where it is.

NR is not in NVIDIA's SDK. DLSSX accepts an nvngx_dlssnr.dll only if it is NVIDIA-signed, a known audited build, or a patch build that passes DLSSX's own audit (below). Anything else is refused.

- At start DLSSX quietly checks RHI (a few KB). If a newer NR is there, the button reads "Get `<version>`".
- Get latest downloads the newest NR for your GPU only if it's newer than yours, then checks it. RTX 50: NVIDIA's signed build. RTX 20-40: a patch build (NVIDIA's build only runs on RTX 50). Source: RHI (github.com/RankFTW/rhi-repo, "dlssnr-" releases; nvngx_dlssnr.dll only). Each download must match GitHub's SHA-256. Release names don't say whether a build is NVIDIA's or a patch, so DLSSX checks the file itself and remembers the result, so nothing is downloaded twice.
- After each game scan, and with Scan games, the newest valid copy in your games is added if it is newer. A patch build in the library is not replaced by a newer NVIDIA build automatically.
- An NR folder you fill by hand works too: DLSSX checks the DLL when it opens the folder and records it in versions.txt. One it can't verify shows "Not verified" and isn't used; Choose file audits it.
- Choose file, or drop an NR DLL or a folder holding one: a newer copy replaces yours, a different build of the same version switches to it, an older one is refused.

### Audit of patch builds

Automatic, no need to send files for review. A patch can't keep NVIDIA's signature, so DLSSX compares it byte by byte with NVIDIA's signed build of the same version (taken from your games or RHI, kept in NR\base). If no signed original of that version exists (RHI has none for 310.9.16), only builds already audited by hand are accepted, matched by SHA-256. It passes only if headers, imports, exports, pointers and the signature block are unchanged, code changes are at most 64 bytes of simple instructions (no calls, system calls or jumps out of a function), and changed data holds no URLs, file names or embedded programs.

The result is saved in NR\audit.txt and remembered in DLSSX.ini, for that file and your Windows account only. It proves the file is NVIDIA's code with small, harmless edits; it can't prove a patch works on your GPU.

NR is never copied into games.

## Games

DLSSX lists Steam, Epic, GOG, Xbox app, EA app, Ubisoft Connect and Battle.net games that ship DLSS. Add folder covers anything else.

Version tags: amber = older than yours, green = same.

- **Update game:** replaces older DLSS files with yours. The original stays next to each file as .dlssx.
- **Restore original:** puts the originals back.
- **Update all:** updates every listed game, except ones with anti-cheat DLSSX knows.

An original is only removed once it is back in place. If a disk fills up or a game is running, nothing changes.

If a game updates its own DLSS files later, Restore and the uninstall leave the new files alone. The next Update game keeps those as the originals.

Games managed by Materia are left to Materia. Double-click a game to open its folder. If Windows blocks a game folder, DLSSX offers to restart as administrator.

## Driver override (NVIDIA GPUs)

Sets the selected game's DLSS files, preset and render scale in its NVIDIA driver profile. Default hands control back to the game. Restart the game to apply.

DLSSX asks the driver which profile it uses for the game's own exe, by its full path, and changes only that one. If the driver has none, DLSSX makes one for that game.

**Undo settings saved to the wrong game?** Versions up to 2.8.4 could save a choice in another game's profile. Dead Island 2's went to the first Dead Island, for example. DLSSX looks for these once when it starts and lists what it found. Undo puts that profile back to what it was before DLSSX, and Keep leaves it. After an Undo, check the preset of the game you meant.

**DLSS: Newest** makes the driver load its own newest DLSS (SR, RR and FG) in place of the game's files, the same setting as the NVIDIA app's DLSS Override, without the NVIDIA app. Game files stay untouched, so it's the way to update DLSS in games with anti-cheat (e.g. Easy Anti-Cheat). If DLSSX replaced that game's files earlier, it offers to put the originals back first. With no preset set, the preset becomes Latest, as the NVIDIA app does. Turn on the DLSS indicator (Settings) to see which DLSS version the game really loads.

**Render scale:** DLAA 100%, Ultra Quality 77%, Quality 67%, Balanced 58%, Performance 50%, Ultra Performance 33%, or Custom (any value from 33 to 100%, by slider or typing). Works only if the game uses DLSS Super Resolution. The NVIDIA app may undo it for games it hasn't approved.

**Online games:** changing DLSS files in games with anti-cheat can get you banned. DLSSX asks first when it finds one of the common anti-cheat systems. It can't know them all, so check before updating an online game.

## Settings

Theme (Dark, Light or Match Windows), text size, check at startup, DLSS indicator, settings copy and uninstall.

**About** is the last card: version, credits, license, Check for updates and a Ko-fi link (opens only when you click it).

**Text size:** a slider with 5 stops, 70% to 150% (100% = 14 px body text). The window resizes to fit the new size on its monitor, and does not remember a size you drag it to. No text is ever under 10 px. An older saved 175% or 200% loads as 150%.

The window can be resized: drag any edge or the grip at the bottom right. The whole window scales with its width. When it is shorter than the page, the page scrolls under the header and tabs (wheel, PgUp/PgDn, Tab, or drag the thin bar at the right). Dialogs follow the text size, not the window's width.

**DLSS indicator:** NVIDIA's on-screen text in the game's corner that shows the DLSS version, preset and render size, for every game. It's a system-wide driver setting, so Windows asks for administrator rights.

**Portable:** unzip anywhere and run DLSSX.exe. Settings are in the Data folder next to it; the DLSS files go to its DLSS folder unless you choose another one. Nothing is installed and no shortcuts are made. Deleting the folder removes DLSSX, apart from any settings copy you chose and the changes listed under Uninstall. Settings from 2.0-2.4 (DLSSX.ini next to the exe) move into Data on first start. A new version unzipped into its own folder (e.g. DLSSX_2.5 beside DLSSX_2.4) copies the settings from the newest sibling folder.

**Settings copy** (optional): on first start DLSSX asks whether to keep a copy of its settings outside its folder, in AppData\Roaming\DLSSX Settings (recommended) or a folder you choose. The copy is updated on every change and a new DLSSX offers to restore it. If the folder already holds other DLSSX settings, those are kept beside the copy as "DLSSX (previous).ini". Settings > Settings copy > Change picks another place or restores from a folder.

**Updates:** Settings > Check for updates looks for a newer DLSSX on GitHub. "Check at startup" (on by default) does the same at most once a day, silently: it contacts GitHub once, shows nothing when you're offline, and never downloads or installs. A newer version shows as a line in Settings and a dot on the Settings tab. Turn the switch off to stop the daily check. Install update downloads it, checks its SHA-256 (no checksum, no install), replaces the app files, keeps your settings and DLSS files, and restarts. If anything fails, the old version stays. Builds come from the public DLSSX-builds repo on GitHub; no account is needed.

**Uninstall:** Settings > Uninstall DLSSX, or run DLSSX.exe --uninstall.

- **Uninstall and keep my settings:** saves them to the settings copy folder (or one you choose) first.
- **Uninstall and delete everything:** also deletes the settings copy and the DLSS files inside DLSSX's folder.

DLSSX then offers to put back the original DLSS files in your games and the NVIDIA driver settings as they were before it changed them, including the DLSS indicator if DLSSX turned it on. It deletes only its own files; a DLSS folder outside its folder, and any files you added, stay. If an original can't be put back (the game is running, or Windows blocks its folder), DLSSX asks before it removes anything. Games changed in the driver with 2.8.0 or older go back to Default, because their earlier settings weren't noted. Driver settings made with 2.4 or older aren't recorded: set those games back to Default before uninstalling.

## First run on Windows

DLSSX isn't code-signed yet, so Windows may warn you the first time you run it.

- "Windows protected your PC" (Microsoft Defender SmartScreen): click More info, then Run anyway.
- Smart App Control (Windows 11): when it's on, Windows blocks apps that aren't signed. There's no Run anyway button and no way to allow a single app, so DLSSX can't run on a PC with Smart App Control on.
- Administrator prompt: it shows "Publisher: Unknown". That's expected for an app that isn't signed.

**Administrator rights:** DLSSX asks only when a change needs them: turning the DLSS indicator on or off (a system-wide NVIDIA setting) or replacing DLSS files in a protected game folder. It has no service, driver or startup entry, and everything else works without them.

