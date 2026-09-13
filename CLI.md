# 使用 CLI 给 ROM 打补丁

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

三个位置参数依次是：

1. 未修改的原始 ROM。
2. ZIP 格式的补丁包。扩展名可以是 `.zip` 或 `.xzp`。
3. 要生成的 ROM。

输出路径不能与原始 ROM 或补丁包相同。建议始终输出到新文件，并保留原始 ROM。

## 查看处理结果

默认输出示例：

```text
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
  "outputMd5": "fedcba9876543210fedcba9876543210"
}
```

`returnValue` 有两种可能：

- `SUCCESS`：原始 ROM 的 MD5 与补丁包中的要求一致，或者补丁包没有提供 `md5.txt`。
- `MD5_MISMATCH`：原始 ROM 的 MD5 不在 `md5.txt` 中。工具仍会生成输出 ROM，因此不要把这个结果当作成功；请改用补丁作者指定的 ROM 版本重新操作。

## 其他参数

```sh
npx nitro-patcher --help
npx nitro-patcher --version
```
