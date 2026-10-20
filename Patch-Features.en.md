# Supported Patch Package Features

## Directly Replace Files in the ROM

Ordinary files in a patch package are matched against existing files in the ROM by path. Path matching is case-insensitive, and backslashes and forward slashes are treated as the same path separator.

Supported paths include:

- NitroFS files, such as `data/message/message.dat`.
- ARM9 and ARM7 overlay files, such as `overlay/overlay_0003.bin` and `overlay/overlay7_0003.bin`.
- System files such as `arm9.bin`, `arm7.bin`, `banner.bin`, `header.bin`, `fnt.bin`, `overarm9.bin`, and `overarm7.bin`.

The tool rebuilds ROM file offsets, the FAT, required checksums, and padding. Format 2 supports adding files under `data/` and adding ARM9 or ARM7 overlays with expanded overlay tables. Deleting NitroFS files and overlays is unsupported. Replacements for `fnt.bin`, overlay tables, or other system structures must still preserve their structural constraints.

Format 1 and ordinary NDS header replacements use the game title and game code. Format 2 DSi-enhanced replacements also use semantic fields such as load addresses, entry points, MBK, SCFG, permissions, region, Title ID, and program parameters. Physical offsets, lengths, digests, and CRCs are calculated from the output.

## DSi-enhanced ROMs

Format 2 handles ARM9i/ARM7i, Modcrypt, program and overlay HMACs, sector digests, and block digests. Root `arm9i.bin` and `arm7i.bin` files and their `xdelta/` counterparts contain programs with Modcrypt removed, using the header-declared logical length. They do not consume NitroFS file IDs. An originally empty program uses an empty Xdelta source.

An unchanged ROM retains its original bytes. Modified contents retain their positions when they fit; affected regions are replanned otherwise. Legally omitted digest tables and Modcrypt stay omitted. Missing programs, contradictory fields, and ambiguous encryption states terminate processing. Replacement headers cannot clear existing DSi program descriptions or change the title type. DSi-exclusive cartridges and DSiWare are unsupported.

Format 2 DSi results include `dsi`, with independent `valid`, `invalid`, and `not-applicable` states for program HMACs, Banner HMAC, digest trees, and signatures. Output preserves the original signature bytes. Changes to signed header contents invalidate the official RSA signature. Data integrity and official firmware boot acceptance are separate checks. Format 1 retains legacy DSi saving behavior.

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

## Add NitroFS Files

Set `"formatVersion": 2` in `metadata.json`. Missing targets under `data/` create files and any missing parent directories. Missing targets under `xdelta/data/` use empty content as the delta source. Zero-length files are supported. ZIP directory records do not independently create empty directories.

Path matching remains case-insensitive. New names use the selected patch member's spelling; duplicate members use the final entry. Existing names retain their original encoded bytes. New names must be exactly representable in Shift_JIS and contain 1 to 127 encoded bytes per component. Empty components, `.`, `..`, NUL, and file/directory conflicts cause errors.

Actual additions sort names by encoded bytes, regenerate the FNT, assign file IDs, and expand the FAT. Overlay file IDs are updated and unnamed FAT data is preserved. Game code or data referencing file IDs directly must use the final IDs. Format 2 retains existing serialization behavior when only replacing existing files. Combining additions with a direct or Xdelta replacement of `fnt.bin` causes an error.

Format 1 continues to ignore missing targets. Older released tools may ignore format 2 additions and report success; require a tool supporting format 2 when distributing these packages.

## Add Overlays

Use `nitro-patcher` 1.0.0 or later and set `"formatVersion": 2` in `metadata.json`. Adding an overlay requires both its file contents and a matching entry in the corresponding overlay table:

- ARM9 uses paths such as `overlay/overlay_0344.bin`, with root-level `overarm9.bin`.
- ARM7 uses paths such as `overlay/overlay7_0003.bin`, with root-level `overarm7.bin`.

The filename contains the decimal overlay ID, padded to four digits when shorter. The table must retain existing overlay IDs and supply the new ID's RAM address, RAM size, BSS size, static-initializer range, and compression/signature flags. Every ID requires a corresponding file. Duplicate IDs, missing files, and removal of existing IDs cause errors.

Overlay files and tables can be supplied as complete contents or corresponding `xdelta/` members. New overlays use an empty Xdelta source. A table absent from the original ROM also uses an empty source. Xdelta retains priority when both complete contents and a delta are present.

The tool expands the ARM9/ARM7 overlay tables and FAT, updates table offsets and sizes in the header, reassigns file IDs, and updates the FNT and table file references. Overlay IDs and FAT file IDs are independent; supplied file IDs are rewritten for the output layout. Compressed overlay size fields follow the actual file lengths. Combining overlay additions with a direct or Xdelta replacement of `fnt.bin` causes an error.

For DSi-enhanced ROMs, changing the number of signed ARM9 overlays requires a matching `arm9.bin` or `xdelta/arm9.bin` replacement. The internal overlay digest table layout is taken from that ARM9. When the count is unchanged, the tool updates overlay HMACs using the existing layout.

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
  "formatVersion": 2,
  "id": "example-patch",
  "author": "Patch author or localization team",
  "name": "Patch name",
  "homepage": "https://example.com/patch",
  "version": "1.0.0",
  "isBeta": false
}
```

`formatVersion` identifies the XZP format independently of the patch release's `version`. Missing metadata or a missing field selects format 1. Integers `1` and `2` select the corresponding format. Explicit values must be positive safe integers; other positive integers identify unsupported versions. Invalid fields and unsupported versions stop execution before preprocessing and ROM parsing.

Invalid UTF-8, damaged JSON, and invalid root values retain the existing warning behavior and are treated as absent metadata. Missing display fields are silently ignored; incorrectly formatted display fields produce a warning and are ignored. Other valid display fields are still returned.

## Patch Instructions

The root can contain a UTF-8 encoded `README.md` or `README.txt`. The CLI renders Markdown or displays plain text; `README.md` takes priority if both files are present.

## ZIP Format and Resource Limits

Patch packages support regular single-disk ZIP archives with either Store or Deflate compression. The following formats are not supported:

- ZIP64.
- Encrypted ZIP archives.
- Split or multi-disk ZIP archives.
- Compression algorithms other than Deflate.

The program also checks ZIP entry counts, declared sizes, actual uncompressed sizes, CRC32 values, and overlapping data regions, and limits the size of individual Xdelta windows and the final ROM. Damaged patch packages or packages that exceed these limits will result in an error.
