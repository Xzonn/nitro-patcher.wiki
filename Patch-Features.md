# 补丁包支持的功能

## 直接替换 ROM 内的文件

补丁包中的普通文件按照路径匹配 ROM 内的已有文件。路径匹配不区分大小写，反斜杠和正斜杠会按同一种路径处理。

支持的路径包括：

- NitroFS 文件，例如 `data/message/message.dat`。
- ARM9 和 ARM7 覆盖文件，例如 `overlay/overlay_0003.bin` 和 `overlay/overlay7_0003.bin`。
- `arm9.bin`、`arm7.bin`、`banner.bin`、`header.bin`、`fnt.bin`、`overarm9.bin` 和 `overarm7.bin` 等系统文件。

工具会重建 ROM 的文件偏移、FAT、必要的校验值和填充。它不支持新增或删除 NitroFS 文件，也不支持改变覆盖文件数量。替换 `fnt.bin`、覆盖表或其他系统结构时，仍需保持原 ROM 的结构约束。

替换 `header.bin` 时，目前只采用其中的游戏标题和游戏代码；其他头部字段由工具根据重建结果维护。

## 单文件 Xdelta 补丁

较大的文件可以使用 VCDIFF/Xdelta，避免在补丁包中保存完整副本。补丁路径是在原路径前增加 `xdelta/`，且不需要额外添加 `.xdelta` 后缀：

```text
xdelta/data/archive/large.bin
```

对应的源文件是原始 ROM 中的：

```text
data/archive/large.bin
```

可以使用 `xdelta3` 生成：

```sh
xdelta3 -e -S none -s original/data/archive/large.bin modified/data/archive/large.bin patch/xdelta/data/archive/large.bin
```

必须使用 `-S none` 禁用 Xdelta 的二次压缩。补丁读取器不支持 DJW 等 secondary compression 或自定义代码表。

如果补丁包同时包含某个文件的完整替换和 Xdelta 补丁，`xdelta/` 下的补丁优先。

## 整个 ROM 的预处理补丁

如果多个原始 ROM 版本需要先统一成同一个中间版本，可以加入：

```text
preprocessing/<原始ROM的MD5>.xdelta
```

这个 Xdelta 以用户提供的完整原始 ROM 为源，以一个可正常解析的中间 ROM 为目标。预处理完成后，工具再对中间 ROM 应用普通文件替换和单文件 Xdelta。

`md5.txt` 始终检查用户最初提供的 ROM，而不是预处理后的中间 ROM。

## 原始 ROM 版本校验

根目录的 `md5.txt` 可以列出一个或多个兼容 ROM 的 MD5。匹配时不区分十六进制字母大小写。

MD5 不匹配时，结果状态为 `MD5_MISMATCH`，但工具仍会生成 ROM。使用者必须检查状态。

## 补丁元数据

根目录可包含以下 `metadata.json`：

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

缺失或格式错误的字段会被忽略，其他格式正确的字段仍会返回。

## 补丁说明

根目录可包含 UTF-8 编码的 `README.md` 或 `README.txt`。CLI 会渲染 Markdown 或显示纯文本；两个文件同时存在时优先使用 `README.md`。

## ZIP 格式和资源限制

补丁包支持普通的单磁盘 ZIP，以及“存储”和 Deflate 两种压缩方式。以下格式不受支持：

- ZIP64。
- 加密 ZIP。
- 分卷或多磁盘 ZIP。
- Deflate 以外的压缩算法。

程序还会检查 ZIP 项目数量、声明大小、实际解压大小、CRC32 和重叠的数据区域，并限制单个 Xdelta 窗口和最终 ROM 的大小。损坏或超出限制的补丁包会报错。
