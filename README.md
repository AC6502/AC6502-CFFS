AC6502-CFFS
===========

`cffs` is a command-line tool that makes and edits CompactFlash card images for the AC6502 computers. Put programs
and files on a card image from your computer, then use the image in a machine or an emulator.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/tools)** · **[Install](#install)**

## What it does

- Create blank CF images by byte size or by disk-bank count
- Add, remove, list, and extract files on any of up to 256 disk banks
- Defragment a disk to reclaim gaps
- Display per-disk statistics

A card holds up to 256 disks of 1 MB each, the disks that `DISK n` selects in the BIOS's BASIC. Each disk holds up
to 16 files with 8.3 names. [docs/FORMAT.md](docs/FORMAT.md) describes the format byte by byte.

## Install

You need [Node.js](https://nodejs.org/) 18 or later. The package is called `cffs-image-tool`; the command it
installs is `cffs`.

```bash
npm install -g cffs-image-tool
```

## Usage

```bash
# Create a 1 MB image (a single disk bank; this is the default size)
cffs create disk.img

# Create a larger image by byte size (32 disk banks)
cffs create disk.img --size 32M

# Create an image sized by disk-bank count (256 disks = 256 MB)
cffs create disk.img --disks 256

# Add a file (defaults to disk 0)
cffs add disk.img firmware.bin

# List files
cffs list disk.img

# Extract a file
cffs extract disk.img FIRMWARE.BIN output.bin

# Show disk info
cffs info disk.img

# Remove a file
cffs remove disk.img FIRMWARE.BIN

# Defragment
cffs defrag disk.img

# Clear all entries on a disk
cffs clear disk.img
```

`cffs --help` lists the commands, and `cffs <command> --help` the options of one.

### Selecting a disk

All file commands (`add`, `remove`, `list`, `extract`, `defrag`, `clear`, `info`)
default to disk 0. Use `--disk` / `-d` (0–255) to target another bank:

```bash
# Add a file to disk 3
cffs add disk.img map.dat --disk 3

# List disk 3
cffs list disk.img -d 3

# Show stats for disk 3
cffs info disk.img -d 3
```

A file may not spill past its disk's 1 MB region; adding a file that would
exceed it fails with a "not enough space on disk" error, matching the BIOS
disk-full guard. The chosen disk must also exist within the image's size.

### On the machine

The format is the same in BIOS 1.x and 2.0, so an image built here works with both.
These BASIC commands read and write the files, on the disk selected with `DISK n`:

| Command | What it does |
|---------|--------------|
| `DIR`, `DISK n`, `DEL "name"`, `FORMAT` | List, select, delete and erase, as the tool's `list`, `--disk`, `remove` and `clear` do |
| `LOAD "name"` / `SAVE "name"` | A tokenized BASIC program image at `$0800`, with no header (bastok's `.prg`) |
| `BLOAD addr,"name"` / `BSAVE addr,len,"name"` | Raw bytes at any address |
| `VLOAD "name",addr` | **BIOS 2.0:** copies a file into PICOVDP video memory at `addr`, exactly its length |

Filenames are 8.3, and a file is at most 65,535 bytes (its size is 16-bit), which is
also the most `VLOAD` can place. See the guide's [Storage](https://docs.ac6502.org/using/storage) chapter.
To make the `.prg` from a BASIC listing, use [bastok](https://github.com/AC6502/AC6502-BASTOK). The
[AC6502 Emulator](https://github.com/AC6502/AC6502-EMULATOR) mounts an image built here as its CF card.

## Building from source

```bash
npm install
npm run build
```

The compiled output is written to the `dist/` directory; run it with `node dist/cli.js` or `npx cffs`. To run
directly from TypeScript without compiling:

```bash
npm run dev -- <command> [options]
```

## More in this repository

- **[docs/FORMAT.md](docs/FORMAT.md):** the image format: the disk banks, the directory sector and its 32-byte
  entries.

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT: see [LICENSE](LICENSE).
