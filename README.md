# Inkubator - Design and Export Custom Tattoo Mods In-Game

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/inkubator](https://support.doodesch.de/inkubator).

**Download:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2233) · [Thunderstore](https://thunderstore.io/c/schedule-i/p/DooDesch/Inkubator/) · [GitHub Releases](https://github.com/DooDesch-Mods/ScheduleOne-Inkubator/releases)

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2233) or [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Inkubator/releases/latest).

📖 **Documentation:** [docs.doodesch.de/mods/inkubator/](https://docs.doodesch.de/mods/inkubator/)

> Make a tattoo pack without ever leaving the game. Inkubator opens a 3D tattoo editor right from
> the main menu: import your PNGs, place and scale them on the character, preview them live on the
> real menu rig, and export a complete, ready-to-publish [Inkorporated](https://www.nexusmods.com/schedule1/mods/2214)
> tattoo mod - manifest, license and a resized icon included. Built on
> [S1API](https://github.com/ifBars/S1API) and launched through the
> [Side Hustle](https://www.nexusmods.com/schedule1/mods/2232) hub.

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![S1API](https://img.shields.io/badge/S1API-required-orange)
![Side Hustle](https://img.shields.io/badge/Side%20Hustle-required-orange)
![Status](https://img.shields.io/badge/status-working-brightgreen)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/inkubator.svg)](https://polyfill.doomods.com/mod/inkubator)

[![MLVScan Inkubator.dll](https://mlvscan.com/attestations/att_nVBybDsaMiyMNAgj45l_j9Vb/badge.svg)](https://mlvscan.com/attestations/att_nVBybDsaMiyMNAgj45l_j9Vb)

## Features

- **In-game tattoo editor.** No image software, no JSON, no rebuilds - design a whole pack from the main menu.
- **Import and place.** Drop PNGs into the import folder, then place, move, scale, rotate and flip each tattoo on a UV canvas.
- **Live preview on the real character.** Every change is baked onto the menu rig instantly, with turn and camera-zoom controls (the camera follows the face when you edit a face tattoo).
- **Chest, arms and face.** Author tattoos per body part, each with its own name, shop price and auto-generated shop id.
- **One-click export.** Produces a complete Inkorporated pack: a `manifest.json`, the baked textures, a `README`, a `LICENSE` and a 256x256 `icon.png` (auto-resized from any source image), zipped and ready to publish.
- **Pick your icon in-app.** Choose a cover image from your imports; it is resized to Thunderstore's 256x256 on export.

## Requirements

| Component | Version / Source |
|-----------|------------------|
| Schedule I | IL2CPP, current Steam public build |
| MelonLoader | 0.7.3+ |
| S1API | [ifBars/S1API_Forked](https://github.com/ifBars/S1API) (pulled in as a dependency) |
| Side Hustle 3.5.0+ | [Side Hustle](https://www.nexusmods.com/schedule1/mods/2232) - the main-menu hub Inkubator launches from |
| Inkorporated | [Inkorporated](https://www.nexusmods.com/schedule1/mods/2214) - only needed to *use* the packs you export, not to run the editor |

## Installation

### Recommended: Nexus Mods

1. Install **MelonLoader 0.7.3+** for Schedule I ([melonwiki.xyz](https://melonwiki.xyz/)).
2. Download Inkubator from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2233) and install it with Vortex,
   or put **`Inkubator.dll`** into your Schedule I `Mods/` folder and `SixLabors.ImageSharp.dll` into `UserLibs/`.
3. Get S1API ([Nexus page](https://www.nexusmods.com/schedule1/mods/1194)) and Side Hustle ([Nexus page](https://www.nexusmods.com/schedule1/mods/2232)) the same way.

### Thunderstore mod manager

Install with a Schedule I mod manager (Thunderstore Mod Manager, r2modman or Gale). It pulls in MelonLoader,
S1API and Side Hustle automatically. The [Thunderstore page](https://thunderstore.io/c/schedule-i/p/DooDesch/Inkubator/) has the package.

### Manual

1. Install MelonLoader 0.7.3+ for Schedule I.
2. Install S1API and Side Hustle.
3. Drop `Inkubator.dll` into your Schedule I `Mods/` folder.
4. Drop `SixLabors.ImageSharp.dll` into your Schedule I `UserLibs/` folder (needed for WebP/GIF imports).

## How to use it

1. From the main menu, open **Side Hustle** and launch **Inkubator**.
2. Use **Open import folder** and drop your tattoo PNGs in there, then refresh.
3. Pick a body part, add a tattoo, place your image on the canvas and watch it appear on the character.
4. Set each tattoo's name and price, fill in the pack details (name, author, version, license, cover icon).
5. Hit **Export mod**. Your finished pack lands in `UserData/Inkubator/Exports/<pack>/`, ready to zip and upload.

Anyone who installs your pack together with Inkorporated gets your tattoos in the in-game tattoo shop.

## Configuration

Inkubator has no settings to configure - it is a self-contained editor. Developer tools (self tests,
auto-open flags) exist only in Debug builds and never ship.

## Compatibility

IL2CPP build only. The editor runs in menu space and loads no save, so it does not interact with an
active game.

## Build it yourself

You need Windows, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and Schedule I with MelonLoader and
this mod's requirements installed. Start the game once with them, then run this in an empty folder:

```powershell
git clone https://github.com/DooDesch-Mods/ScheduleOne-Stash Stash
git clone https://github.com/DooDesch-Mods/ScheduleOne-Inkubator
powershell -ExecutionPolicy Bypass -File Stash/tools/copy-game-libs.ps1 -GameRoot "C:\Program Files (x86)\Steam\steamapps\common\Schedule I"
dotnet build ScheduleOne-Inkubator -c Release
```

The DLL is in `ScheduleOne-Inkubator/bin/Release/net6.0/`. [Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) holds the build files my mods share, and the
script copies the DLLs you need out of your own game. Pull requests are welcome.

## Use as a dependency

Inkubator is a finished mod and has no public API. If your mod needs part of what it does, ask first instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Open an issue and describe what your mod needs. I will tell you the best way to get it.
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-Inkubator/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## Credits

- DooDesch - mod author.
- Built on [S1API](https://github.com/ifBars/S1API) by ifBars.
- Launched through the [Side Hustle](https://www.nexusmods.com/schedule1/mods/2232) hub.
- Exports packs for [Inkorporated](https://www.nexusmods.com/schedule1/mods/2214).
- UI icons from [Lucide](https://lucide.dev) (ISC).

## License

[MIT](LICENSE.md).
