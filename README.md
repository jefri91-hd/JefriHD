# Jefri HD for Fatal Frame

**[Download JefriHD-Setup.exe](https://github.com/jefri91-hd/JefriHD/releases/download/v1.0.0/JefriHD-Setup.exe)** · [Release notes and offline files](https://github.com/jefri91-hd/JefriHD/releases/tag/v1.0.0)

Download just the Windows installer. It fetches the ten texture archives from GitHub, checks their SHA-256 hashes, and installs 3,058 HD textures and one combined PCSX2 patch.

| Version 1.0.0 | Requirements |
| --- | --- |
| Game | Fatal Frame for PS2, US edition · SLUS-20388 · CRC 339A0B8C |
| Emulator | Tested with PCSX2 2.8.2 on Windows x64 |
| Storage | 4.36 GB download · 4.69 GB installed · Allow 10 GB free during setup |

Bring your own copy of the game and BIOS. The original cinematics play from the game. This pack contains no game image, BIOS, emulator, saves or replacement videos.

## Install

1. Run PCSX2 once, then close it. If you have an older texture pack or patch for Fatal Frame, move it outside the active texture and patch folders first.
2. Open **JefriHD-Setup.exe**. Select your PCSX2 data folder, usually `Documents\PCSX2`. It must contain `inis\PCSX2.ini`. Setup reads custom texture and patch locations from this file.
3. Leave **Enable Jefri HD and texture loading for this game** checked. Click **Install Jefri HD**.
4. Start PCSX2, boot Fatal Frame from the beginning and load a memory card save. Avoid loading a save state from before installation on the first boot.

To install offline, put all ten ZIPs beside the installer and leave them zipped. If a download is interrupted, run setup again to resume.

## What changes

- HD gameplay textures for characters, environments and interface elements
- A 16:9 view for gameplay and the camera viewfinder
- Lighting, character rendering, photo filtering, map and screen effect adjustments
- English caption patches

## Verify or remove

Open the game's properties in PCSX2. Check that **Jefri HD - Fatal Frame** and texture replacement loading are enabled. Running setup again checks the installed files.

To remove the pack, disable its patch, close PCSX2 and move these two items out of the active folders. If you use custom paths, start from the texture and patch folders configured in PCSX2.

- `textures\SLUS-20388\replacements\Jefri HD`
- `patches\SLUS-20388_339A0B8C_JefriHD.pnach`

If you enabled texture loading only for this pack, you can turn it off for this game. When setup changes an existing per-game settings file, it keeps a backup in `%LOCALAPPDATA%\JefriHD\1.0.0\SettingsBackup`.

## Credits

Base textures by [Janley](https://gbatemp.net/threads/fatal-frame-1-hd-remaster.621827/). Includes [PCSX2 community patches](https://github.com/PCSX2/pcsx2_patches), including the cutscene widescreen value ported from pgert. Jefri HD is an unofficial fan project.
