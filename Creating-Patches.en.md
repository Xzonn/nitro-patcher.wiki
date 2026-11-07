# Create a Patch Package

A patch package is essentially a ZIP file. The simplest patch only needs to place the modified files in the ZIP according to their paths in the ROM. When the patch is applied, files with matching names replace the original files in the ROM.

## Automatic Creation

Use `nitro-patcher` 1.2.0 or later and provide both ROMs directly:

```sh
npx nitro-patcher create --input original.nds --modified modified.nds --output patch.xzp
```

For a per-file patch, unchanged files are skipped.

Sizes are compared before ZIP compression. For changes that cannot be stored per file, such as deleted files, the tool attempts a whole-ROM preprocessing delta and reports a warning.

The generated patch includes the original ROM's MD5 check. Before distributing it, edit `metadata.json` and `readme.md` inside the package to add a name, author, version, and instructions, using the formats below.

Creation warnings are included in the result. After generation, apply the patch to the original ROM to check it:

```sh
npx nitro-patcher patch --input original.nds --patch patch.xzp --output test-output.nds
```

See [Use the CLI](CLI.en#create-an-xzp-patch) for dry runs and JSON output.

## Manual Creation

### 1. Prepare the Original and Modified ROMs

Keep an unmodified copy of the original ROM, for example:

```text
original.nds
modified.nds
```

Do not overwrite the original ROM directly, and do not put any ROM files into the final patch package.

### 2. Unpack Both ROMs

You can use `ndstool` to extract the files. Run the following commands in the `original` and `modified` directories, respectively:

```sh
ndstool -x ../original.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

```sh
ndstool -x ../modified.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

`ndstool` is used only for unpacking here. The final ROM should be generated from the original ROM and the patch package using `nitro-patcher`.

Use complete extraction for DSi-enhanced ROMs to obtain ARM9i/ARM7i with Modcrypt removed:

```sh
npx nitro-patcher extract --input original.nds --output original --dsi-mode complete
npx nitro-patcher extract --input modified.nds --output modified --dsi-mode complete
```

These patches require `"formatVersion": 2`. A modified header must retain complete DSi semantic fields. Translations whose ROMs lack DSi data require a complete original of the same revision as the base for their changes.

### 3. Collect the Changed Files

Create a patch directory, copy only the files that have changed, and preserve their relative paths from the unpacked directory. For example:

```text
patch/
├── arm9.bin
├── banner.bin
├── data/
│   ├── message/message.dat
│   └── ui/title.bin
└── overlay/
    └── overlay_0003.bin
```

If only `data/message/message.dat` was modified, the patch package only needs to contain that file; unchanged files do not need to be included.

Set `"formatVersion": 2` in `metadata.json` to add files under `data/`, including missing parent directories, or add ARM9/ARM7 overlays. Omitting this field or setting it to `1` replaces existing files and ignores ordinary members without a matching ROM path. Deleting NitroFS files and overlays is unsupported.

#### Add Overlays

For a new ARM9 overlay such as `overlay/overlay_0344.bin`, include the modified `overarm9.bin` at the patch root. For an ARM7 overlay such as `overlay/overlay7_0003.bin`, include the modified `overarm7.bin`. The table must retain existing overlay IDs and include the new overlay's loading information and flags. Filename IDs are decimal, padded to four digits when shorter.

Both files and tables can use corresponding `xdelta/` members. New files and tables absent from the original ROM use an empty delta source. The tool expands the tables and FAT and updates table sizes, file IDs, and references. Omit `fnt.bin` when adding overlays so the tool can generate it for the final file layout.

For DSi-enhanced ROMs, changing the number of signed ARM9 overlays requires a matching `arm9.bin` or `xdelta/arm9.bin`, which supplies the internal overlay digest table layout. Require `nitro-patcher` 1.0.0 or later for these patches. See [Add Overlays](Patch-Features.en#add-overlays) for the complete rules.

### 4. Add an MD5 Check for the Original ROM

It is recommended that you create `md5.txt` at the root of the patch directory and put the MD5 of each compatible original ROM on a separate line:

```text
# Japanese version 1.0
0123456789abcdef0123456789abcdef

# Japanese version 1.1
fedcba9876543210fedcba9876543210
```

Blank lines and lines beginning with `#` are ignored. Each valid checksum must contain exactly 32 hexadecimal characters.

If `md5.txt` is not provided, the ROM's hash will not be checked, so publicly released patches should generally provide it.

### 5. Add Patch Information

You can create `metadata.json` at the root of the patch directory:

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

`formatVersion` identifies the XZP package format independently of the patch release's `version`. Supported values are integers `1` and `2`; an omitted field selects format 1. Explicitly invalid values and unsupported versions stop patch application. Undecodable metadata, damaged JSON, or an invalid root value is treated as absent metadata and selects format 1.

`id` uniquely identifies the patch. Different versions of the same patch should use the same `id`. The five text fields should be strings, and `isBeta` should be a boolean. Missing display fields are silently ignored; incorrectly formatted display fields produce a warning and are ignored. Other valid fields are unaffected. `metadata.json` is optional.

New names must be exactly representable in Shift_JIS and occupy at most 127 encoded bytes per component. Existing path capitalization is retained; new names use the selected patch member's capitalization. Adding files regenerates the FNT and assigns file IDs. Game code or data that references file IDs directly must use the output ROM's IDs. Format 2 uses the existing serialization behavior when only replacing existing files.

Adding files cannot be combined with a direct or Xdelta replacement of `fnt.bin`. Require a tool supporting format 2 when distributing these patches: older released tools may ignore additions and report success.

### 6. Add Patch Instructions

You can add a UTF-8 encoded `README.md` or `README.txt` at the root of the patch directory. The CLI displays this file after applying the patch; `README.md` is rendered for the terminal. If both files are present, `README.md` takes priority.

### 7. Create the Archive

Compress the contents of the patch directory into a regular ZIP file. Items such as `md5.txt`, `metadata.json`, `README.md`, and `data` must be located directly at the root of the archive, without an additional outer `patch` directory.

Correct:

```text
patch.xzp
├── metadata.json
├── README.md
├── md5.txt
└── data/
    └── message/message.dat
```

Incorrect:

```text
patch.xzp
└── patch/
    ├── metadata.json
    ├── README.md
    ├── md5.txt
    └── data/
```

The patch package can use the `.zip` or `.xzp` extension. Use a regular ZIP archive with either Store or Deflate compression; do not use encryption, split archives, or ZIP64.

### 8. Verify the Patch

Apply the patch to a fresh copy of the original ROM:

```sh
npx nitro-patcher --json original.nds patch.xzp test-output.nds
```

Confirm that it returns `SUCCESS`, and record the input and output MD5 values.

After confirming that everything is correct, you can publish the `.xzp` patch package and its documentation.
