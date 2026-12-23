# Arctium Mod Manager

A local tool for Arctium model/texture mods (WoW). It previews modded models next to the original game models, lets you try on modded gear textures, mix hairstyles between versions of a body model, and builds your mod folders in a fixed load order into **one** Arctium mod folder plus **one** file-mapping file.

It only reads your game folder and mod folders. It writes only inside its own folder and the build output folder (default `Output\`, changeable under Folders; it must be empty or an earlier output, because every build replaces its contents). It listens on localhost only. The only internet access is the optional file list download described below, and only when you press its button.

By MasterRoshiHehe.

## Build (Windows 10/11, nothing to install)

There is no prebuilt exe on purpose: an unsigned downloaded exe gets flagged by antivirus heuristics. Build it on the PC that will run it:

```powershell
git clone https://github.com/MasterRoshiHehe/ArctiumModManager.git
cd ArctiumModManager
powershell -NoProfile -File .\build.ps1
```

This compiles `src\ArctiumModManager.cs` with the C# compiler built into Windows (`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`) and puts `Arctium Mod Manager.exe` in the repo folder. Keep it there: it serves the `web\` folder next to it.

Put the folder on the **same drive as your mod folders**, so Build can use hard links (no extra disk space).

## Use

1. Run `Arctium Mod Manager.exe`. On first start it reads the Arctium app's settings to find your game folder, mods folder and Arctium data, and shows them for you to confirm.
2. A window opens with the tool (Edge or Chrome app window). A tray icon has Open / Change folders / Quit.
3. **Load order & build**: set the order (top wins), press **Build my Arctium folder**.
4. In the Arctium app, one time only: turn off your other mod folders, add the output folder (default `<this folder>\Output`) as a mod folder, and the `LoadOrder-mappings.txt` inside it as a file mapping.
5. Start the game through Arctium. After any change: Build again and restart the game.

Bright green body/item in game = a texture with an unknown file ID. Build checks for this and reports it.

Build also checks that every modded model comes with its own skin files (`.skin`, LOD skins included). A model drawn with the game's skins can crash the game or look wrong (for example a succubus mod whose LOD skins had names the file list didn't know). What Build does about it, all shown at the top of its report:
- Mod files named after their file ID (wow.export names like `models/unknown/unk_exp00_7845092/7845092.m2`, `..._skin_color_<id>.blp`) and skins/anims named after their model (`succubus_lod01.skin`) are placed from the IDs the mod's own model lists. The lines are added to `extra-mappings.txt`.
- Skins a model still lacks are filled with a copy of the mod's own skin.
- A model that ships no skins and whose vertex count differs from the game's is left out (the game's model is used).
- Files that still can't be placed are listed per mod.

Switching a mod off also removes the per-file picks that use it (picks otherwise keep its files in the build). Picks made later from a switched-off mod still work. The Load order tab has a button to remove leftover picks from switched-off mods.

After starting the game, Arctium's console says `Loaded N modded files`. The build report says what N should be close to; a much lower N means files under names Arctium doesn't know.

The Models tab shows skinned parts (separate models some races use for eyebrows, feathers and so on) together with the body, and says which mod or the game each comes from.

## File list (Arctium 0.4 and newer)

To know which game file a mod file replaces, the tool needs a file list (`FileDataID;path` lines). Arctium 0.3 kept one in `LocalState\apps\704159964\mappings\filemapping.txt`; **Arctium 0.4 leaves that file empty** and keeps its list inside the app. Without a list, Playable characters and most models disappear.

The tool now merges these lists into `filelist\merged.csv` (rebuilt only when one of them changes):

1. Arctium's own `filemapping.txt`, while it still has content. A copy is saved in `filelist\arctium-filemapping.csv`, so it keeps working after Arctium updates. **If you're still on Arctium 0.3, start the tool once before updating Arctium.**
2. That saved copy, when Arctium's file is empty.
3. `data\arctium-0.3-names.csv` (in this repo): about 6,900 Forever-only names from Arctium 0.3 (`models/creature/unk_exp00_...` folders, the Skyborne body, ...) that the community listfile doesn't have or names differently. Mod packs use these names.
4. A listfile you pick under **Folders > File list**, or `listfile.csv` / `community-listfile.csv` next to the exe.
5. The community listfile from [wowdev/wow-listfile](https://github.com/wowdev/wow-listfile), downloaded to `filelist\` when you press **Download / Update community listfile** (Folders > File list, or the prompt at start when no list exists at all). It's about 150 MB of text.

If one file has several names (Arctium's and the community's), both work: mod files under either name are matched to the same game file. The status line shows which lists are in use. When Arctium's own list doesn't know a built file's name (with Arctium 0.4: any built file), Build adds a line for it to `LoadOrder-mappings.txt`, so Arctium loads it whatever names it uses internally.

## Is this safe?

- **Source only, built on your PC** with the C# compiler that ships with Windows. No packages, no packer, no obfuscation, no bundled DLLs. You can read every line in `src\` and `web\`.
- **Network**: a web server on `localhost` (ports 8765-8784) for its own window. It refuses requests from any other web page (it checks the Host and Origin headers and requires a header that only its own page sends). The only outgoing connection is the optional file list download from `github.com/wowdev/wow-listfile` (plain text, never run), started only by a button.
- **Reads**: your WoW folder, your mods folder, the Arctium app's data folder (config and file list), and the mod folders Arctium lists.
- **Writes**: only `settings.json`, `profile.json`, `extra-mappings.txt`, `log.txt`, `url.txt`, `backups\`, `filelist\` in its own folder, and the build output folder. It never writes to the game, your mods or Arctium's config.
- **No** admin rights, registry, startup entries, scheduled tasks, telemetry or other processes. It opens its window with Edge (or Chrome) in app mode.
- An unsigned exe can still get a generic antivirus hit (see HANDOFF section 9). `build.ps1` prints the exe's SHA256 so you can compare a rebuild.

## For developers / Claude

`HANDOFF.md` explains the whole design: Arctium facts, the local HTTP API, CASC/DB2/M2/BLP formats, character and item tables, the hair merge, the build, and known pitfalls (most importantly: never write into an existing file in `Output\`, it can be a hard link to a mod file). `dev\` has Node test scripts for the parsers.
