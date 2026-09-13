# 创建补丁包

补丁包本质上是一个 ZIP 文件。最简单的补丁只需把修改后的文件按照 ROM 内的路径放入 ZIP；应用补丁时，同名文件会替换 ROM 中原有的文件。

## 1. 准备原始 ROM 和修改后的 ROM

保留一份未经修改的原始 ROM，例如：

```text
original.nds
modified.nds
```

不要直接覆盖原始 ROM，也不要把任何 ROM 文件放进最终发布的补丁包。

## 2. 分别解包两个 ROM

可以使用 `ndstool` 提取文件。下面的命令分别在 `original` 和 `modified` 目录中执行：

```sh
ndstool -x ../original.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

```sh
ndstool -x ../modified.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

`ndstool` 在这里仅用于解包。最终 ROM 应使用 `nitro-patcher` 从原始 ROM 和补丁包生成。

## 3. 收集发生变化的文件

新建一个补丁目录，只复制发生变化的文件，并保持它们在解包目录中的相对路径。例如：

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

如果只修改了 `data/message/message.dat`，补丁包中就只需要放这个文件；不必加入其他未变化的文件。

补丁只能替换 ROM 中已经存在的文件，不能新增或删除 NitroFS 文件。补丁包中找不到对应 ROM 路径的普通文件会被忽略。

## 4. 添加原始 ROM 的 MD5 校验

建议在补丁目录根部创建 `md5.txt`，每行填写一个兼容的原始 ROM MD5：

```text
# 日版 1.0
0123456789abcdef0123456789abcdef

# 日版 1.1
fedcba9876543210fedcba9876543210
```

空行和以 `#` 开头的行会被忽略。每个有效校验值必须正好包含 32 个十六进制字符。

如果不提供 `md5.txt`，则不会对 ROM 的哈希值进行校验，因此公开发布的补丁通常应当提供它。

## 5. 添加补丁元数据

可以在补丁目录根部创建 `metadata.json`：

```json
{
  "id": "example-patch",
  "author": "补丁作者或汉化组",
  "name": "补丁名称",
  "homepage": "https://example.com/patch",
  "version": "1.0.0",
  "isBeta": false
}
```

`id` 用于唯一标识补丁，同一补丁的不同版本应使用相同的 `id`。五个文本字段应为字符串，`isBeta` 应为布尔值。缺失或格式错误的元数据字段会被单独忽略，不影响其他正确字段。`metadata.json` 是可选文件。

## 6. 添加补丁说明

可以在补丁目录根部添加 UTF-8 编码的 `README.md` 或 `README.txt`。CLI 应用补丁后会显示该文件；`README.md` 会渲染为终端格式。两个文件同时存在时优先使用 `README.md`。

## 7. 打包

把补丁目录中的内容压缩成普通 ZIP 文件。`md5.txt`、`metadata.json`、`README.md`、`data` 等项目必须直接位于压缩包根部，不能在外面再套一层 `patch` 目录。

正确：

```text
patch.xzp
├── metadata.json
├── README.md
├── md5.txt
└── data/
    └── message/message.dat
```

错误：

```text
patch.xzp
└── patch/
    ├── metadata.json
    ├── README.md
    ├── md5.txt
    └── data/
```

补丁包可以使用 `.zip` 或 `.xzp` 扩展名。压缩格式应使用普通 ZIP 的“存储”或 Deflate；不要使用加密、分卷或 ZIP64。

## 8. 验证补丁

使用全新的原始 ROM 应用补丁：

```sh
npx nitro-patcher --json original.nds patch.xzp test-output.nds
```

确认返回 `SUCCESS`，并记录输入、输出 MD5。

确认无误后，可以发布 `.xzp` 补丁包及说明文档。
