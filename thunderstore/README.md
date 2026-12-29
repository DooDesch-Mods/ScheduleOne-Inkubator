# Inkubator - In-Game Tattoo Pack Editor for Schedule I

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/inkubator](https://support.doodesch.de/inkubator).

> ⚠️ **A required mod is missing on Thunderstore?** Thunderstore sometimes takes one of my library mods off its listing, and then r2modman and Gale can't install it. Get it from Nexus Mods or GitHub instead and put the DLL into the `Mods` folder of your profile. Stuck? Ask in the [Discord](https://mods.doodesch.de).
>
> - **SideHustle:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2232) · [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-SideHustle/releases/latest)
> - **Sideload:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2360) · [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Sideload/releases/latest)
> - **WhatsDab:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2361) · [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-WhatsDab/releases/latest)

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2233) or [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Inkubator/releases/latest).

**Make a tattoo pack without ever leaving the game.** Inkubator opens a 3D tattoo editor right from the main
menu: import your PNGs, place and scale them on the character, preview them live on the real menu rig, and
export a complete, ready-to-publish [Inkorporated](https://thunderstore.io/c/schedule-i/p/DooDesch/Inkorporated/)
tattoo mod - manifest, license and a resized icon included. Built on [S1API](https://github.com/ifBars/S1API)
and launched through the Side Hustle hub.

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![S1API](https://img.shields.io/badge/S1API-required-orange)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/inkubator.svg)](https://polyfill.doomods.com/mod/inkubator)

[![MLVScan Inkubator.dll](https://mlvscan.com/attestations/att_nVBybDsaMiyMNAgj45l_j9Vb/badge.svg)](https://mlvscan.com/attestations/att_nVBybDsaMiyMNAgj45l_j9Vb)

## Features

- **In-game tattoo editor** - design a whole pack from the main menu, no image software or JSON needed.
- **Import and place** - drop PNGs in a folder, then place, move, scale, rotate and flip each tattoo on a UV canvas.
- **Live preview** - every change is baked onto the menu character instantly, with turn and camera-zoom controls.
- **Chest, arms and face** - author tattoos per body part, each with its own name, shop price and shop id.
- **One-click export** - produces a complete Inkorporated pack (manifest, baked textures, README, LICENSE and a 256x256 icon, auto-resized from any source image).

## Requirements

- Schedule I (IL2CPP, current Steam public build)
- MelonLoader 0.7.3+
- S1API (ifBars/S1API_Forked) - pulled in as a dependency
- Side Hustle 3.5.0+ - the main-menu hub Inkubator launches from
- Inkorporated - only needed to *use* the packs you export, not to run the editor

## How it works

Open Side Hustle from the main menu and launch Inkubator. Drop your PNGs in the import folder, place them on
the character per body part, set names and prices, fill in the pack details and hit Export. Your finished
pack lands in `UserData/Inkubator/Exports/`, ready to zip and upload. Anyone who installs your pack together
with Inkorporated gets your tattoos in the in-game tattoo shop.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## Credits

DooDesch - mod author. Built on [S1API](https://github.com/ifBars/S1API) by ifBars. UI icons from
[Lucide](https://lucide.dev). MIT licensed.
