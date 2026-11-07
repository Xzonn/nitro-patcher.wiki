# 使用 CLI

## 安装

可以直接通过 `npx` 运行：

```sh
npx nitro-patcher original.nds patch.xzp patched.nds
```

也可以全局安装后使用：

```sh
npm install --global nitro-patcher
nitro-patcher original.nds patch.xzp patched.nds
```

也可以使用命名参数：

```sh
npx nitro-patcher --input original.nds --patch patch.xzp --output patched.nds
```

也可以使用对应的短参数：

```sh
npx nitro-patcher -i original.nds -p patch.xzp -o patched.nds
```

`-i`、`-p`、`-o` 分别对应 `--input`、`--patch`、`--output`。命名参数和位置参数不能混用。

三个位置参数依次是：

1. 未修改的原始 ROM。
2. ZIP 格式的补丁包。扩展名可以是 `.zip` 或 `.xzp`。
3. 要生成的 ROM。使用 `--dry-run` 时可以省略。

输出路径不能与原始 ROM 或补丁包相同。建议始终输出到新文件，并保留原始 ROM。

## 试运行

使用 `--dry-run` 可以完整执行补丁流程并计算结果，但不会写入输出 ROM：

```sh
npx nitro-patcher --dry-run original.nds patch.xzp
```

对应的命名参数写法是：

```sh
npx nitro-patcher --dry-run --input original.nds --patch patch.xzp
```

短参数写法：

```sh
npx nitro-patcher --dry-run -i original.nds -p patch.xzp
```

试运行也可以保留第三个输出参数，但该文件不会被创建或修改。与 `--json` 同时使用时，输出中会包含 `"dryRun": true`。

## 查看处理结果

默认输出示例：

```text
补丁元数据：
作者：补丁作者
名称：补丁名称
主页：https://example.com/patch
版本：1.0.0（测试版）

补丁说明：
使用说明

请先备份存档。

SUCCESS

原始 ROM 的 MD5：0123456789abcdef0123456789abcdef
生成 ROM 的 MD5：fedcba9876543210fedcba9876543210
```

自动化脚本可以使用 `--json`：

```sh
npx nitro-patcher --json original.nds patch.xzp patched.nds
```

输出示例：

```json
{
  "returnValue": "SUCCESS",
  "inputMd5": "0123456789abcdef0123456789abcdef",
  "outputMd5": "fedcba9876543210fedcba9876543210",
  "metadata": {
    "id": "example-patch",
    "name": "补丁名称",
    "version": "1.0.0",
    "isBeta": true
  },
  "readme": {
    "format": "markdown",
    "content": "# 使用说明\n\n请先备份存档。"
  }
}
```

默认模式会显示面向用户的元数据，还会渲染 `README.md` 或直接显示 `README.txt`。`--json` 模式会为程序保留全部原始元数据字段和 README 内容；补丁包没有对应文件时，其值为 `null`。

`returnValue` 有两种可能：

- `SUCCESS`：原始 ROM 的 MD5 与补丁包中的要求一致，或者补丁包没有提供 `md5.txt`。
- `MD5_MISMATCH`：原始 ROM 的 MD5 不在 `md5.txt` 中。工具仍会生成输出 ROM，因此不要把这个结果当作成功；请改用补丁作者指定的 ROM 版本重新操作。

## 创建 XZP 补丁

使用 `nitro-patcher` 1.2.0 或更新版本，从原始 ROM 和修改后的 ROM 自动生成补丁：

```sh
npx nitro-patcher create --input original.nds --modified modified.nds --output patch.xzp
```

短参数写法：

```sh
npx nitro-patcher create -i original.nds -m modified.nds -o patch.xzp
```

`-m` 对应 `--modified`，指定修改后的 ROM。输出路径不能覆盖原始 ROM 或修改后的 ROM。

创建补丁也支持 `--dry-run` 和 `--json`：

```sh
npx nitro-patcher create --dry-run --json -i original.nds -m modified.nds
```

试运行可以省略输出路径；提供输出路径时，该文件不会被创建或修改。JSON 输出示例：

```json
{
  "changedFiles": 32,
  "warnings": [],
  "dryRun": true
}
```

`changedFiles` 表示补丁包含的文件修改数量。默认模式把警告写入标准错误输出；`--json` 模式把警告保存在 `warnings` 数组中。出现 warning 时仍会生成补丁，请查看提示并使用原始 ROM 应用补丁进行检查。

文件内容与 Xdelta 的选择规则，以及补充作者、版本和说明的方法，见[创建补丁包](Creating-Patches#自动创建)。

## 其他参数

使用完整模式提取和检查 DSi 增强 ROM：

```sh
npx nitro-patcher extract --input original.nds --output extracted --dsi-mode complete
npx nitro-patcher inspect --input original.nds --json --dsi-mode complete
```

完整提取包含 `arm9i.bin` 和 `arm7i.bin`；完整检查的 JSON 增加 `dsi` 校验结果。省略 `--dsi-mode` 时使用 `legacy`。应用补丁的 DSi 模式由 `metadata.json.formatVersion` 决定，`patch` 不接受该参数。格式 2 的 DSi 补丁 JSON 同样返回 `dsi`；格式 1 和普通 NDS 补丁保留原有结果字段。

创建补丁时省略 `--dsi-mode`，由工具根据输入 ROM 自动选择处理模式。

```sh
npx nitro-patcher --help
npx nitro-patcher --version
```
