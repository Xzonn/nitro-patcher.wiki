# Supported Patch Package Features

## Directly Replace Files in the ROM

Ordinary files in a patch package are matched against existing files in the ROM by path. Path matching is case-insensitive, and backslashes and forward slashes are treated as the same path separator.

Supported paths include:

- NitroFS files, such as `data/message/message.dat`.
- ARM9 and ARM7 overlay files, such as `overlay/overlay_0003.bin` and `overlay/overlay7_0003.bin`.
- System files such as `arm9.bin`, `arm7.bin`, `banner.bin`, `header.bin`, `fnt.bin`, `overarm9.bin`, and `overarm7.bin`.

The tool rebuilds ROM file offsets, the FAT, required checksums, and padding. It does not support adding or deleting NitroFS files, or changing the number of overlay files. Replacements for `fnt.bin`, overlay tables, or other system structures must still preserve the structural constraints of the original ROM.

When replacing `header.bin`, only its game title and game code are currently used; other header fields are maintained by the tool based on the rebuilt result.

## Xdelta Patches for Individual Files

Large files can use VCDIFF/Xdelta to avoid storing a complete copy in the patch package. The patch path is formed by adding `xdelta/` before the original path, with no additional `.xdelta` extension required:

```text
xdelta/data/archive/large.bin
```

The corresponding source file in the original ROM is:

```text
data/archive/large.bin
```

You can generate it using `xdelta3`:

```sh
xdelta3 -e -S none -s original/data/archive/large.bin modified/data/archive/large.bin patch/xdelta/data/archive/large.bin
```

You must use `-S none` to disable Xdelta secondary compression. The patch reader does not support secondary compression such as DJW or custom code tables.

If a patch package contains both a complete replacement and an Xdelta patch for the same file, the patch under `xdelta/` takes priority.

## Whole-ROM Preprocessing Patches

If several original ROM versions need to be normalized to the same intermediate version first, add:

```text
preprocessing/<MD5 of the original ROM>.xdelta
```

This Xdelta uses the complete original ROM provided by the user as its source and a valid, parseable intermediate ROM as its target. After preprocessing, the tool applies ordinary file replacements and per-file Xdelta patches to the intermediate ROM.

`md5.txt` always checks the ROM originally provided by the user, not the intermediate ROM produced by preprocessing.

## Original ROM Version Check

The root-level `md5.txt` can list the MD5 values of one or more compatible ROMs. Hexadecimal letter case is ignored during matching.

If the MD5 does not match, the result status is `MD5_MISMATCH`, but the tool still generates a ROM. Users must check the status.

## Patch Metadata

The root can contain the following `metadata.json`:

```json
{
  "id": "example-patch",
  "author": "Patch author or localization team",
  "name": "Patch name",
  "homepage": "https://example.com/patch",
  "version": "1.0.0",
  "isBeta": false
}
```

Missing or incorrectly formatted fields are ignored; other valid fields are still returned.

## Patch Instructions

The root can contain a UTF-8 encoded `README.md` or `README.txt`. The CLI renders Markdown or displays plain text; `README.md` takes priority if both files are present.

## ZIP Format and Resource Limits

Patch packages support regular single-disk ZIP archives with either Store or Deflate compression. The following formats are not supported:

- ZIP64.
- Encrypted ZIP archives.
- Split or multi-disk ZIP archives.
- Compression algorithms other than Deflate.

The program also checks ZIP entry counts, declared sizes, actual uncompressed sizes, CRC32 values, and overlapping data regions, and limits the size of individual Xdelta windows and the final ROM. Damaged patch packages or packages that exceed these limits will result in an error.
