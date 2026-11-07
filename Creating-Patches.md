# 创建补丁包

补丁包本质上是一个 ZIP 文件。最简单的补丁只需把修改后的文件按照 ROM 内的路径放入 ZIP；应用补丁时，同名文件会替换 ROM 中原有的文件。

## 自动创建

使用 `nitro-patcher` 1.2.0 或更新版本，直接提供两个 ROM：

```sh
npx nitro-patcher create --input original.nds --modified modified.nds --output patch.xzp
```

按文件生成补丁时，未变化的文件会跳过。

大小比较使用 ZIP 压缩前的字节数。涉及文件删除等无法按文件保存的修改时，工具会尝试使用整份 ROM 的预处理差分，并显示对应 warning。

生成的补丁包含原始 ROM 的 MD5 校验。发布前可以编辑补丁包内的 `metadata.json` 和 `readme.md`，填写名称、作者、版本和使用说明，格式见下文。

创建时显示的 warning 会保留在处理结果中。生成后，使用原始 ROM 应用补丁进行检查：

```sh
npx nitro-patcher patch --input original.nds --patch patch.xzp --output test-output.nds
```

试运行和 JSON 输出用法见[使用 CLI](CLI#创建-xzp-补丁)。

## 手动创建

### 1. 准备原始 ROM 和修改后的 ROM

保留一份未经修改的原始 ROM，例如：

```text
original.nds
modified.nds
```

不要直接覆盖原始 ROM，也不要把任何 ROM 文件放进最终发布的补丁包。

### 2. 分别解包两个 ROM

可以使用 `ndstool` 提取文件。下面的命令分别在 `original` 和 `modified` 目录中执行：

```sh
ndstool -x ../original.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

```sh
ndstool -x ../modified.nds -9 arm9.bin -7 arm7.bin -y9 overarm9.bin -y7 overarm7.bin -d data -y overlay -t banner.bin -h header.bin
```

`ndstool` 在这里仅用于解包。最终 ROM 应使用 `nitro-patcher` 从原始 ROM 和补丁包生成。

DSi 增强 ROM 使用完整提取模式，取得去除 Modcrypt 后的 ARM9i/ARM7i：

```sh
npx nitro-patcher extract --input original.nds --output original --dsi-mode complete
npx nitro-patcher extract --input modified.nds --output modified --dsi-mode complete
```

对应补丁必须设置 `"formatVersion": 2`。修改后的头部应保留完整的 DSi 语义字段；缺少 DSi 数据的旧汉化 ROM 需要以完整同版本原版为基础制作修改内容。

### 3. 收集发生变化的文件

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

在 `metadata.json` 中设置 `"formatVersion": 2` 后，补丁可以在 `data/` 下新增文件，缺失的父目录会自动创建，也可以新增 ARM9、ARM7 overlay。省略该字段或设置为 `1` 时，补丁仅替换已有文件，找不到对应 ROM 路径的普通文件会被忽略。删除 NitroFS 文件和 overlay 不受支持。

#### 新增 overlay

新增 `overlay/overlay_0344.bin` 这样的 ARM9 overlay 时，补丁根目录需要同时放入修改后的 `overarm9.bin`；新增 `overlay/overlay7_0003.bin` 这样的 ARM7 overlay 时，需要放入修改后的 `overarm7.bin`。表格须保留已有 overlay ID，并包含新增 overlay 的装载信息和标记。overlay ID 使用十进制，不足四位时在文件名中补零。

文件内容和表格均可使用对应的 `xdelta/` 成员；新增文件或原 ROM 中不存在的表格以空文件作为差分源。工具自动扩展表格和 FAT，更新表格大小、文件编号及引用。新增 overlay 时应省略 `fnt.bin`，由工具根据最终文件布局生成。

DSi 增强 ROM 的带签名标记 ARM9 overlay 数量发生变化时，需要一并提供配套的 `arm9.bin` 或 `xdelta/arm9.bin`，其内部 overlay 摘要表布局由该 ARM9 提供。此类补丁应要求使用 `nitro-patcher` 1.0.0 或更新版本。完整规则见[新增 overlay](Patch-Features#新增-overlay)。

### 4. 添加原始 ROM 的 MD5 校验

建议在补丁目录根部创建 `md5.txt`，每行填写一个兼容的原始 ROM MD5：

```text
# 日版 1.0
0123456789abcdef0123456789abcdef

# 日版 1.1
fedcba9876543210fedcba9876543210
```

空行和以 `#` 开头的行会被忽略。每个有效校验值必须正好包含 32 个十六进制字符。

如果不提供 `md5.txt`，则不会对 ROM 的哈希值进行校验，因此公开发布的补丁通常应当提供它。

### 5. 添加补丁元数据

可以在补丁目录根部创建 `metadata.json`：

```json
{
  "formatVersion": 2,
  "id": "example-patch",
  "author": "补丁作者或汉化组",
  "name": "补丁名称",
  "homepage": "https://example.com/patch",
  "version": "1.0.0",
  "isBeta": false
}
```

`formatVersion` 表示 XZP 补丁格式版本，独立于补丁作品的 `version`。支持的值为整数 `1` 和 `2`，省略时使用格式 1；显式无效的字段值和不支持的版本会终止补丁应用。元数据无法解码、JSON 损坏或根节点无效时，按元数据不存在处理，使用格式 1。

`id` 用于唯一标识补丁，同一补丁的不同版本应使用相同的 `id`。五个文本字段应为字符串，`isBeta` 应为布尔值。这些展示字段缺失时会被静默忽略；格式错误时会产生 warning 并被忽略。其他正确字段不受影响。`metadata.json` 是可选文件。

新增文件名称必须能够用 Shift_JIS 完整表示，每个名称编码后最多 127 字节。已有路径的大小写会保留，新路径采用补丁成员的大小写。实际新增文件时，工具重新生成 FNT 并分配文件编号；游戏中直接引用文件编号的代码或数据需要使用输出 ROM 的编号。仅替换已有文件时，格式 2 沿用现有序列化流程。

新增文件与 `fnt.bin` 的完整替换或 Xdelta 替换不能同时使用。发布格式 2 补丁时，应要求使用支持格式 2 的工具；已发布的旧程序可能忽略新增文件并返回成功。

### 6. 添加补丁说明

可以在补丁目录根部添加 UTF-8 编码的 `README.md` 或 `README.txt`。CLI 应用补丁后会显示该文件；`README.md` 会渲染为终端格式。两个文件同时存在时优先使用 `README.md`。

### 7. 打包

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

### 8. 验证补丁

使用全新的原始 ROM 应用补丁：

```sh
npx nitro-patcher --json original.nds patch.xzp test-output.nds
```

确认返回 `SUCCESS`，并记录输入、输出 MD5。

确认无误后，可以发布 `.xzp` 补丁包及说明文档。
