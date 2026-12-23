![Airplane Plus IVA Repacked](https://rjoande.github.io/headers/airplane-plus-iva.jpg)

[![Version](https://img.shields.io/github/v/release/Rjoande/Airplane-Plus-IVA-Pack?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/Airplane-Plus-IVA-Pack/releases)

# Airplane Plus IVA Repacked

Functional IVAs for all 19 cockpits of [Airplane Plus](https://github.com/net-lisias-ksp/AirplanePlus),
for Kerbal Space Program 1.12.x. Each IVA is built inside the Airplane Plus cockpit interior and filled
with [ASET](https://github.com/StoneBlue/ASET-Consolidated-Props) props driven by
[MOARdV's Avionics Systems](https://github.com/FirstPersonKSP/AvionicsSystems) (MAS), so you can fly
the aircraft from the pilot seat: multifunction displays, flight instruments and working switches.

## About this pack

Airplane Plus IVA Pack was created by **Thilen03**, who released versions 1.1 to 1.4 in 2022 with IVAs
for five cockpits. In 2026 Thilen03 handed the repository over to me (Rjoande), and I have taken over
its maintenance.

Version 1.5.0 is the first release since then. It brings the five original IVAs up to date by moving
them to Avionics Systems, and expands the pack with IVAs for the 14 cockpits that had none, so every
Airplane Plus cockpit now has one. I will keep maintaining the pack: bug reports and suggestions are
welcome on the [forum thread](https://forum.kerbalspaceprogram.com/topic/232330-112x-airplane-plus-iva-repacked-functional-mas-ivas-for-all-19-airplane-plus-cockpits/) or the
[issue tracker](https://github.com/Rjoande/Airplane-Plus-IVA-Pack/issues).

![MK1 Business Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk1-business.jpg)
![MK1 Supersonic Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk1-supersonic.jpg)
![Size 2 Commercial Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/size2-commercial.jpg)
![Size 2 Non-Commercial Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/size2-non-commercial.jpg)
![Mk3 Cargo Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk3-cargo.jpg)
![MK3S1.5 Viewer's Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk3s15-viewers.jpg)

## Features

- An IVA for every Airplane Plus cockpit, from the small MK1 fighters to the Mk3 cargo plane.
- Glass cockpits with ALCOR multifunction displays on jets, airliners, cargo planes and some helicopters;
  classic gauges on the older and lighter aircraft.
- Working flight instruments: attitude indicator, HSI, altimeter, radar altimeter, vertical speed,
  airspeed, heading and turn coordinator.
- Working switches for SAS, lights, landing gear, brakes and engines, toggles or push buttons
  depending on the cockpit.
- A HUD in the MK1 Non-Commercial Cockpit.
- Nothing is replaced: each IVA is an extra option of the cockpit, next to its default IVA, so the
  pack can live alongside other IVA mods.
- Config only: no plugin.

## How to use

In the editor, right-click the cockpit and use the IVA switch in the part menu (added by Reviva) to
pick **APIP**. The choice is saved with the vessel; the default IVA of the cockpit stays available in
the same menu.

The multifunction displays start on a standby page: use the buttons around the screen to move
between pages.

## Cockpits

| Cockpit | Panel | IVA |
|---|---|---|
| MK1 Non-Commercial Cockpit | glass, with HUD | from 1.4, now on MAS |
| MK1 Inline Non-Commercial Cockpit | glass | new in 1.5.0 |
| MK1 Business Cockpit | glass | new in 1.5.0 |
| MK1 Viewer's Cockpit | classic | from 1.4, now on MAS |
| MK1 Viewer's Cockpit II | glass | new in 1.5.0 |
| MK1 Caged Inline Cockpit | classic | new in 1.5.0 |
| MK1/0 Caged Inline Cockpit | classic | new in 1.5.0 |
| MK1 Supersonic Cockpit | classic | new in 1.5.0 |
| Mk2 Non-Commercial Cockpit | glass | new in 1.5.0 |
| Mk2/Object 1.44 Non-Commercial Cockpit | glass | new in 1.5.0 |
| Size 1.5 Cockpit | glass | from 1.4, now on MAS |
| Size 2 Commercial Cockpit | glass | new in 1.5.0 |
| Size 2 Droopnose Cockpit | glass | new in 1.5.0 |
| Size 2 Viewer's Cockpit | glass | new in 1.5.0 |
| Size 2 Viewer's Cockpit II | glass | new in 1.5.0 |
| Size 2 Non-Commercial Cockpit | glass | new in 1.5.0 |
| Mk3 Cargo Cockpit | glass | new in 1.5.0 |
| MK3S1 Cockpit | classic | from 1.4, now on MAS |
| MK3S1.5 Viewer's Cockpit | classic | from 1.4, now on MAS |

## Requirements

**Required:**
- [Airplane Plus](https://github.com/net-lisias-ksp/AirplanePlus/releases)
- [ASET Consolidated Props Pack](https://github.com/StoneBlue/ASET-Consolidated-Props/releases)
- [ASET Consolidated Avionics Pack](https://github.com/StoneBlue/ASET-Consolidated-Avionics/releases)
- [MOARdV's Avionics Systems](https://github.com/FirstPersonKSP/AvionicsSystems/releases)
- [Reviva](https://github.com/FirstPersonKSP/reviva/releases)
- [B9 Part Switch](https://github.com/blowfishpro/B9PartSwitch/releases)
- [Module Manager](https://github.com/sarbian/ModuleManager/releases)

RasterPropMonitor is no longer needed by the pack (ASET may still install it as its own dependency).

**Optional:**
- [FreeIva](https://github.com/FirstPersonKSP/FreeIva/releases): walk around inside the cockpits.
  It covers all of them except the MK1 Non-Commercial and MK1 Inline Non-Commercial Cockpits.

## Installation

1. Install all required dependencies.
2. Copy `GameData/Airplane-Plus-Iva-Pack` from the zip into the `GameData` folder of KSP.

**Updating from 1.4:** delete the old `GameData/Airplane-Plus-Iva-Pack` folder before copying the new
one. Version 1.5.0 no longer replaces the default IVAs: on existing vessels, pick **APIP** again in the
part menu.

## Known issues

- MK1 Supersonic Cockpit: the SAS and BRAKES labels under the attitude indicator are partly hidden by
  its bezel.

## Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload
the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `<ModName>_<issue number or forum nick>.zip`, with
`Airplane-Plus-Iva-Pack` as the mod name (for example
`Airplane-Plus-Iva-Pack_issue12.zip`), and mention it in your issue or forum post.

Useful files, in order of importance:

- `KSP.log`, in the KSP folder;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- `GameData/ModuleManager.ConfigCache`: the IVAs are selected through Reviva
  patches, so it shows which IVA each cockpit actually gets;
- screenshots of the IVA (F1, saved in `Screenshots/`), with the name of the
  cockpit and the IVA chosen in the part menu;
- the `.craft` file, if the problem only shows up on a specific vessel.

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete.

**Privacy.** Logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before uploading:
a nickname is fine. Files are deleted once the issue is closed.

## Credits

- **Thilen03**, author of the original pack and of the first five IVAs.
- **blackheart612**, author of Airplane Plus: the cockpit interiors, and the IVA textures of the
  original five cockpits.
- **Alexustas** and **Stone Blue**, ASET props and avionics.
- **MOARdV** and the FirstPersonKSP maintainers, Avionics Systems and Reviva.
- The RasterPropMonitor authors, HUD and EVA handle models.

## License

The pack is licensed [CC BY-NC-SA 4.0](LICENSE). Some folders keep the license of the files they
come from (ASET CC BY-NC-SA 3.0, Avionics Systems prop configs CC BY-SA 4.0, RasterPropMonitor
GPL-3.0): each has a `NOTICE.txt`, and the exceptions are listed in [LICENSE](LICENSE).
