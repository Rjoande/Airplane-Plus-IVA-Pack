# Airplane Plus IVA Pack

Functional IVAs for all 19 cockpits of [Airplane Plus](https://github.com/net-lisias-ksp/AirplanePlus),
for Kerbal Space Program 1.12.x. Each IVA is built on the Airplane Plus cockpit interior, with
[ASET](https://github.com/StoneBlue/ASET-Consolidated-Props) props driven by
[MOARdV's Avionics Systems](https://github.com/FirstPersonKSP/AvionicsSystems) (MAS): multifunction
displays, HSI, working switches, lamps and gauges.

Originally made by Thilen03 (versions 1.1–1.4, five cockpits), now maintained by Rjoande.

![MK1 Business Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk1-business.jpg)
![MK1 Supersonic Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk1-supersonic.jpg)
![Size 2 Commercial Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/size2-commercial.jpg)
![Size 2 Non-Commercial Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/size2-non-commercial.jpg)
![Mk3 Cargo Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk3-cargo.jpg)
![MK3S1.5 Viewer's Cockpit](https://raw.githubusercontent.com/Rjoande/Airplane-Plus-IVA-Pack/main/docs/images/mk3s15-viewers.jpg)

## How to use

The pack does not replace the default IVA of any cockpit. In the editor, right-click the cockpit and
use the IVA switch in the part menu (added by Reviva) to pick **APIP**. The choice is saved with the
vessel.

## Cockpits

| Cockpit | IVA |
|---|---|
| MK1 Non-Commercial Cockpit | from 1.4, now on MAS |
| MK1 Inline Non-Commercial Cockpit | new in 1.5.0 |
| MK1 Business Cockpit | new in 1.5.0 |
| MK1 Viewer's Cockpit | from 1.4, now on MAS |
| MK1 Viewer's Cockpit II | new in 1.5.0 |
| MK1 Caged Inline Cockpit | new in 1.5.0 |
| MK1/0 Caged Inline Cockpit | new in 1.5.0 |
| MK1 Supersonic Cockpit | new in 1.5.0 |
| Mk2 Non-Commercial Cockpit | new in 1.5.0 |
| Mk2/Object 1.44 Non-Commercial Cockpit | new in 1.5.0 |
| Size 1.5 Cockpit | from 1.4, now on MAS |
| Size 2 Commercial Cockpit | new in 1.5.0 |
| Size 2 Droopnose Cockpit | new in 1.5.0 |
| Size 2 Viewer's Cockpit | new in 1.5.0 |
| Size 2 Viewer's Cockpit II | new in 1.5.0 |
| Size 2 Non-Commercial Cockpit | new in 1.5.0 |
| Mk3 Cargo Cockpit | new in 1.5.0 |
| MK3S1 Cockpit | from 1.4, now on MAS |
| MK3S1.5 Viewer's Cockpit | from 1.4, now on MAS |

## Dependencies

- [Airplane Plus](https://github.com/net-lisias-ksp/AirplanePlus/releases)
- [ASET Consolidated Props Pack](https://github.com/StoneBlue/ASET-Consolidated-Props/releases)
- [ASET Consolidated Avionics Pack](https://github.com/StoneBlue/ASET-Consolidated-Avionics/releases)
- [MOARdV's Avionics Systems](https://github.com/FirstPersonKSP/AvionicsSystems/releases)
- [Reviva](https://github.com/FirstPersonKSP/reviva/releases)
- [B9 Part Switch](https://github.com/blowfishpro/B9PartSwitch/releases)
- [Module Manager](https://github.com/sarbian/ModuleManager/releases)

RasterPropMonitor is not needed by the pack (ASET may still install it as its own dependency).

Supported: [FreeIva](https://github.com/FirstPersonKSP/FreeIva/releases), which covers all
cockpits except the MK1 Non-Commercial and MK1 Inline Non-Commercial.

## Installation

Copy `GameData/Airplane-Plus-Iva-Pack` into the `GameData` folder of KSP and install the
dependencies. When updating from 1.4, delete the old `Airplane-Plus-Iva-Pack` folder first.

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

## Credits and license

- Thilen03, author of the original pack.
- blackheart612, author of Airplane Plus: cockpit interiors and the IVA textures of the 1.4 cockpits.
- Alexustas and Stone Blue, ASET props; MOARdV and the FirstPersonKSP maintainers, Avionics Systems;
  the RasterPropMonitor authors, HUD and EVA handle models.

The pack is licensed [CC BY-NC-SA 4.0](LICENSE). Some folders keep the license of the files they
come from (ASET CC BY-NC-SA 3.0, Avionics Systems prop configs CC BY-SA 4.0, RasterPropMonitor
GPL-3.0): each has a `NOTICE.txt`, and the exceptions are listed in [LICENSE](LICENSE).
