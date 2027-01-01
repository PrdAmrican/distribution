# CyberLink64 Term

A PETSCII terminal for the Commodore 64, written in machine language. It
was made to go with Connections64 BBS, and works with any PETSCII BBS. With
Connections64 BBS it does more: the BBS recognises it, skips its questions,
and file transfers start by themselves.

It shares that BBS's serial driver and its XMODEM, Punter and ZMODEM code,
so both ends of a transfer run the same routines.

## What you need

- A C64 with an ACIA at **$DE00**: the C64 Ultimate's modem emulation
  (turn its modem emulation on in the Ultimate's settings, with the
  ACIA at $DE00), a SwiftLink cartridge, or VICE's ACIA.
- An **REU of 512 KB or more** (the Ultimate has one: turn it on in
  its settings). Transfers, the capture buffer and the scrollback
  use it.
- A disk drive for downloads (any of 8 to 11).

## Starting it

    LOAD"CYBERLINK.PRG",8
    RUN

(or mount `CyberLink64-Term.d64` on the Ultimate and run it from its file
browser). The title screen shows
for a few seconds (or until you press a key), then the list of keys.

Settings and the dialling
directory are kept in `cyberlink.cfg` on the drive CyberLink64 Term was
loaded from. (Settings saved by earlier versions, as `uterm.cfg`, are
read if there's no `cyberlink.cfg` yet.)

## Trying it in VICE

Start VICE's x64sc with the **ACIA** switched on at **$DE00** and a
**512 KB REU** (both are under the emulator's I/O extensions settings),
attach `CyberLink64-Term.d64` as drive 8 and run it. To reach a BBS over
the network, point VICE's ACIA at a modem emulator or a TCP bridge of your
choice. To have files to upload, copy them onto a disk image with VICE's
`c1541`:

    c1541 mydisk.d64 -write myfile.prg myfile.prg

## Keys

| Key | Does |
|-----|------|
| **F1** | Menu: hang up, scrollback, transfers, disk directory, DOS command, capture, options, quit |
| **F2** | Scrollback: look back at what has scrolled off the screen |
| **F3** | Receive a file (ZMODEM, XMODEM, Punter) |
| **F5** | Send a file (ZMODEM, XMODEM, XMODEM-1K, Punter) |
| **F7** | Dialling directory |
| **RUN/STOP** | Cancels a transfer (and is sent to the BBS otherwise) |
| everything else | goes to the BBS (or the modem, before you're connected) |

## Calling a BBS

- **F7** shows the dialling directory: 10 entries. Press a number to
  dial it, **A** to dial an address you type, **E** to edit an entry
  (name, then address like `bbs.example.com:6400`), **H** to hang up.
- **S** saves the directory to a file and **L** loads one, so you can
  keep several phone books, swap between them, or share one. RETURN at
  the name gives `phonebook`; RETURN at the drive gives your download
  drive. Saving over a file asks first, and loading asks before it
  replaces your 10 entries (the loaded book then stays as your
  directory). The file is plain SEQ text: a first line reading
  `CyberLink64 directory`, then each entry's name and address on
  lines of their own, empty entries as empty lines. You can write one
  on a PC and copy it onto a disk with the disk tool.
- Or type modem commands yourself: `ATDT bbs.example.com:6400`.
- The C64 Ultimate's modem takes `host:port` addresses directly.
- With **auto-redial** on (options, **9**), a dial from the directory
  that gets BUSY, NO ANSWER or NO CARRIER is tried again every 10
  seconds, up to 99 times. Any key stops it.

## The screen

- **Status line**: the bottom row shows whether you're online, how long
  you've been on, the speed, and "cap" while capture is on. Turn it off
  in the options (**8**) to give the BBS all 25 rows.
- **Scrollback** (**F2**): everything that scrolls off the top, and
  every screen the BBS clears, is kept in the REU: the last 1024 lines.
  **CRSR up/down** moves a line, **F1** / **F7** a page, **HOME** goes
  to the oldest line, **CLR** to the newest, and **RETURN** (or F2,
  RUN/STOP) goes back. The BBS can keep sending meanwhile: what arrives
  waits and shows when you come back.
- **Sounds**: a chime when a call connects, a short tune when a
  transfer finishes (a low one if it fails), two notes when the line
  drops, and a ding when the BBS sends a bell (CTRL-G). Option **0**
  turns them off.

## With Connections64 BBS

(This part is for callers of a Connections64 BBS; the terminal works the
same everywhere else.)

When you connect, the BBS asks its usual quiet question; CyberLink64 Term
answers with its ID, and the BBS:

- picks PETSCII and 40 columns for you: no terminal or width questions;
- uses ZMODEM for every transfer, without asking.

**Downloading**: in a file area press **D** and the file's number. The
transfer starts by itself, and the file is saved on your download
drive under its BBS name, as the right type (PRG, SEQ or USR).

**Uploading**: press **U**, give the name, type and description as
usual. When the BBS is ready, CyberLink64 Term shows the files on your
upload drive: type a number and it's sent.

## With other BBSes

- **Telnet** BBSes work: CyberLink64 Term answers the telnet questions
  a BBS asks when you connect (yes to binary, echo and
  suppress-go-ahead, a polite no to the rest), hides telnet's control
  bytes, and handles telnet's doubled `$FF` bytes in both directions,
  so files with `$FF` bytes come through intact.
- **ZMODEM** downloads start by themselves with any BBS that sends the
  usual ZMODEM start; uploads too, when the BBS sends ZMODEM's "ready
  to receive".
- For **XMODEM** and **Punter**, start the transfer on the BBS, then
  press **F3** (receive) or **F5** (send) and choose the protocol.
  XMODEM asks for a name and file type; Punter brings the type with it.

## During a transfer

The screen shows the bytes so far. **RUN/STOP** cancels it: CyberLink
64 Term tells the other end, then clears the line (it can take a few
seconds for data already on its way to stop arriving) and goes back to
the terminal. A file that won't fit on the drive is turned away before
it's sent (ZMODEM) or isn't saved (XMODEM, Punter), and if the name is
already on the disk you can replace it or give a new one.

## The menu (F1)

- **D** dialling directory, **H** hang up, **B** scrollback (as F2)
- **R** / **S** receive / send a file (as F3 / F5)
- **$** a disk directory (any drive), **@** a DOS command (`s:oldfile`,
  `n:newdisk,id`, `i`...)
- **C** capture the session on or off: everything received goes into
  the REU (up to 128 KB). **W** writes it to disk as a SEQ file,
  **E** empties it.
- **A** about: what CyberLink64 Term can do, its version, copyright
  and contact address.
- **O** options: download drive, upload drive, baud rate (2400 to
  38400), screen, border and text colours, carrier detect (with it on,
  a dropped line ends a transfer at once), **8** status line,
  **9** auto-redial, **0** sounds. **S** saves them.
- **Q** quit.

## Not in this version

- 80 columns (it would need a software 80-column screen).
- ANSI screens: Connections64 BBS sends this terminal PETSCII. On other
  BBSes, choose PETSCII or Commodore graphics.
