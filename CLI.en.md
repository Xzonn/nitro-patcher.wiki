# Use the CLI

## Installation

You can run it directly through `npx`:

```sh
npx nitro-patcher original.nds patch.xzp patched.nds
```

You can also install it globally before use:

```sh
npm install --global nitro-patcher
nitro-patcher original.nds patch.xzp patched.nds
```

You can also use named options:

```sh
npx nitro-patcher --input original.nds --patch patch.xzp --output patched.nds
```

The corresponding short options are also supported:

```sh
npx nitro-patcher -i original.nds -p patch.xzp -o patched.nds
```

`-i`, `-p`, and `-o` correspond to `--input`, `--patch`, and `--output`, respectively. Named options and positional arguments cannot be mixed.

The three positional arguments are, in order:

1. The unmodified original ROM.
2. A ZIP-format patch package. Its extension can be `.zip` or `.xzp`.
3. The ROM to generate. This can be omitted when using `--dry-run`.

The output path cannot be the same as the original ROM or the patch package. It is recommended that you always output to a new file and keep the original ROM.

## Dry Run

Use `--dry-run` to execute the complete patch process and calculate the result without writing an output ROM:

```sh
npx nitro-patcher --dry-run original.nds patch.xzp
```

The equivalent named-option form is:

```sh
npx nitro-patcher --dry-run --input original.nds --patch patch.xzp
```

Using short options:

```sh
npx nitro-patcher --dry-run -i original.nds -p patch.xzp
```

You can also keep the third output argument during a dry run, but that file will not be created or modified. When combined with `--json`, the output includes `"dryRun": true`.

## Check the Result

Example default output:

```text
补丁元数据：
作者：Patch author
名称：Patch name
主页：https://example.com/patch
版本：1.0.0（测试版）

补丁说明：
Instructions

Back up your save data first.

SUCCESS

原始 ROM 的 MD5：0123456789abcdef0123456789abcdef
生成 ROM 的 MD5：fedcba9876543210fedcba9876543210
```

Automation scripts can use `--json`:

```sh
npx nitro-patcher --json original.nds patch.xzp patched.nds
```

Example output:

```json
{
  "returnValue": "SUCCESS",
  "inputMd5": "0123456789abcdef0123456789abcdef",
  "outputMd5": "fedcba9876543210fedcba9876543210",
  "metadata": {
    "id": "example-patch",
    "name": "Patch name",
    "version": "1.0.0",
    "isBeta": true
  },
  "readme": {
    "format": "markdown",
    "content": "# Instructions\n\nBack up your save data first."
  }
}
```

In the default mode, user-facing metadata is displayed. The CLI also renders `README.md` or displays `README.txt` as plain text. In `--json` mode, all raw metadata fields and README content are retained for programs; the value is `null` when the corresponding file is not present in the patch package.

`returnValue` has two possible values:

- `SUCCESS`: The original ROM's MD5 matches the requirements in the patch package, or the patch package does not provide `md5.txt`.
- `MD5_MISMATCH`: The original ROM's MD5 is not in `md5.txt`. The tool will still generate an output ROM, so do not treat this result as a success. Try again with the ROM version specified by the patch creator.

## Create an XZP Patch

Use `nitro-patcher` 1.2.0 or later to generate a patch from an original ROM and a modified ROM:

```sh
npx nitro-patcher create --input original.nds --modified modified.nds --output patch.xzp
```

Using short options:

```sh
npx nitro-patcher create -i original.nds -m modified.nds -o patch.xzp
```

`-m` corresponds to `--modified` and specifies the modified ROM. The output path cannot overwrite either input ROM.

Patch creation also supports `--dry-run` and `--json`:

```sh
npx nitro-patcher create --dry-run --json -i original.nds -m modified.nds
```

The output path can be omitted during a dry run. If provided, that file is not created or modified. Example JSON output:

```json
{
  "changedFiles": 32,
  "warnings": [],
  "dryRun": true
}
```

`changedFiles` is the number of file changes included in the patch. Default output writes warnings to standard error; `--json` includes them in the `warnings` array. Warnings allow patch generation to continue. Read them and apply the patch to the original ROM to check the result.

See [Create a Patch Package](Creating-Patches.en#automatic-creation) for the file storage rules and instructions for adding an author, version, and README.

## Other Options

Extract and inspect DSi-enhanced ROMs in complete mode:

```sh
npx nitro-patcher extract --input original.nds --output extracted --dsi-mode complete
npx nitro-patcher inspect --input original.nds --json --dsi-mode complete
```

Complete extraction includes `arm9i.bin` and `arm7i.bin`. Complete inspection adds `dsi` verification results to JSON output. Omitting `--dsi-mode` selects `legacy`. Patching selects its mode from `metadata.json.formatVersion`; `patch` does not accept this option. Format 2 DSi patch JSON also includes `dsi`. Format 1 and ordinary NDS patch results retain their existing fields.

Omit `--dsi-mode` when creating a patch. The tool selects its processing mode from the input ROMs.

```sh
npx nitro-patcher --help
npx nitro-patcher --version
```
