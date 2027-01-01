# CyberLink64 Term

A PETSCII terminal for the Commodore 64, written in machine language.
Call any PETSCII BBS over a modem or telnet, and send and receive files
with ZMODEM, XMODEM or Punter. Free to use.

It was made to go with Connections64 BBS, which recognises it, skips its
setup questions and starts ZMODEM transfers by itself, and it works with
any other BBS too.

Also: a 10-entry dialling directory you can save and load, with
auto-redial; a 1024-line scrollback kept in the REU; session capture to a
SEQ file; telnet support (doubled `$FF` bytes and all); a disk directory
and DOS commands on drives 8 to 11; a status line, sounds, and options
saved to disk.

Web page: **https://prdamrican.github.io/distribution/cyberlink64-term/**

## Download (version 1.1)

- **[Disk image](https://github.com/PrdAmrican/distribution/raw/main/cyberlink64-term/CyberLink64-Term.d64)** (`.d64`, for the C64 Ultimate, a real drive or VICE)
- **[Program](https://github.com/PrdAmrican/distribution/raw/main/cyberlink64-term/cyberlink.prg)** (`.prg`, 21 KB)
- **[Everything](https://github.com/PrdAmrican/distribution/raw/main/cyberlink64-term/CyberLink64-Term.zip)** (`.zip`: program, disk image and manual)

## What you need

- A C64 with an ACIA at `$DE00`: the C64 Ultimate's modem emulation, a
  SwiftLink cartridge, or VICE's ACIA.
- An REU of 512 KB or more (the Ultimate has one: turn it on in its
  settings).
- A disk drive for downloads (any of 8 to 11).

## Starting it

    LOAD"CYBERLINK.PRG",8
    RUN

or run it from the Ultimate's file browser. Press a key past the title
screen, then **F7** for the dialling directory. The full keys and options
are in the [manual](MANUAL.md).

## Contact

CyberLink64 Term © Aaron Bond. Questions or ideas: cyberlink@qwkslva.com ·
https://www.qwkslva.com/software.html
