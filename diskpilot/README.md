# DiskPilot

A two-panel file manager for the Amiga, Windows and Linux. Free to use.

On a PC it opens Amiga disk images (`.adf`, `.dms`, `.adz`), hard disk
images (`.hdf`) and archives (`.lha`, `.lzx`, `.zip`) like folders, shows
Amiga IFF pictures, searches and downloads from Aminet, starts disk images
in WinUAE or FS-UAE, and reads and writes real Amiga floppies with a
[Greaseweazle](https://github.com/keirf/greaseweazle).

Also: a right-click menu (Shift-F10) with "Extract here", checksums with
TOSEC disk names, rename by pattern, the Recycle Bin / Trash, and an
update check. "What's new" in the About window lists every version's
changes.

Web page: **https://prdamrican.github.io/distribution/diskpilot/**

## Download (version 0.31)

- **[Windows](https://github.com/PrdAmrican/distribution/raw/main/diskpilot/DiskPilot-Windows.zip)** (Windows 10 and 11)
- **[Linux](https://github.com/PrdAmrican/distribution/raw/main/diskpilot/DiskPilot-Linux.tar.gz)** (x86-64)
- **[Amiga disk image](https://github.com/PrdAmrican/distribution/raw/main/diskpilot/DiskPilot-Amiga.adf)** (`.adf`, to write to a floppy)
- **[Amiga files](https://github.com/PrdAmrican/distribution/raw/main/diskpilot/DiskPilot-Amiga.zip)** (`.zip`, for a hard drive or an emulator)

## Installing

**Windows:** unzip and run `DiskPilot.exe`. There is no installer. Windows
may say "Windows protected your PC" because DiskPilot isn't signed with a paid
certificate: click **More info**, then **Run anyway**. It doesn't mean a
virus was found.

**Linux:** unpack, then run `sh install.sh` in that folder to add DiskPilot
to your applications menu. To run it without installing, use `./diskpilot`
(if it won't start, run `chmod +x diskpilot diskpilot-text` first).

**Amiga:** write the `.adf` to a floppy, or unzip the `.zip` onto a hard
drive, then double-click **Install-DiskPilot**. Needs AmigaOS 3.0 or newer
and a 68020 or better.

## Contact

DiskPilot © Aaron Bond. Questions or ideas: cyberlink@qwkslva.com ·
https://www.qwkslva.com/software.html
