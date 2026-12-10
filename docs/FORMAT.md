# The CompactFlash image format

How `cffs` lays out a CompactFlash image: the same format the AC6502 BIOS reads and writes, in BIOS 1.x and 2.x.
The [README](../README.md) says how to install and use the tool.

The card is divided into up to **256 "disk" banks of 1 MB each** (2048 sectors × 512 bytes), for a maximum usable capacity of **256 MB**. Each disk is an independent flat filesystem: a single 512-byte directory sector (holding up to 16 entries in 8.3 filename format) followed by contiguous data sectors. Disk 0 is the default; other commands target a disk with the `--disk` / `-d` flag. This mirrors `DISK n` in BIOS BASIC (and `#NN` in the BIOS 1.x Monitor).

The card is split into disk banks of 2048 sectors (1 MB) each. Disk `n`'s
directory sector lives at absolute LBA `n × 2048`, and its data sectors follow
contiguously within the same 1 MB region. Within a disk, layout is:

| Region    | Disk-relative LBA | Size       | Description                          |
|-----------|-------------------|------------|--------------------------------------|
| Directory | 0                 | 512 bytes  | Up to 16 × 32-byte directory entries |
| Data      | 1 – 2047          | Remainder  | Contiguous file data sectors         |

Directory entry **start sectors are stored disk-relative** (1–2047); the tool
adds the disk's base LBA when reading or writing data.

Each directory entry is 32 bytes:

| Offset | Length | Field        |
|--------|--------|--------------|
| 0      | 8      | Filename     |
| 8      | 3      | Extension    |
| 11     | 1      | Flags        |
| 12     | 2      | Start sector |
| 14     | 2      | File size    |
| 16     | 16     | Reserved     |
