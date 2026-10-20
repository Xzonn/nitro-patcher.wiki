# 补丁包支持的功能

## 直接替换 ROM 内的文件

补丁包中的普通文件按照路径匹配 ROM 内的已有文件。路径匹配不区分大小写，反斜杠和正斜杠会按同一种路径处理。

支持的路径包括：

- NitroFS 文件，例如 `data/message/message.dat`。
- ARM9 和 ARM7 overlay 文件，例如 `overlay/overlay_0003.bin` 和 `overlay/overlay7_0003.bin`。
- `arm9.bin`、`arm7.bin`、`banner.bin`、`header.bin`、`fnt.bin`、`overarm9.bin` 和 `overarm7.bin` 等系统文件。

工具会重建 ROM 的文件偏移、FAT、必要的校验值和填充。格式 2 支持在 `data/` 下新增文件，以及新增 ARM9、ARM7 overlay 并扩展对应的 overlay 表。删除 NitroFS 文件和 overlay 不受支持。替换 `fnt.bin`、overlay 表或其他系统结构时，仍需保持相应的结构约束。

格式 1 和普通 NDS 替换 `header.bin` 时只采用游戏标题和游戏代码。格式 2 的 DSi 增强 ROM 同时采用装载地址、入口、MBK、SCFG、权限、区域、Title ID 和程序参数等语义字段；物理偏移、长度、摘要及 CRC 根据输出重新计算。

## DSi 增强 ROM

格式 2 完整处理 DSi 增强卡带的 ARM9i/ARM7i、Modcrypt、程序与 overlay HMAC、扇区摘要和块摘要。根目录的 `arm9i.bin`、`arm7i.bin` 及对应的 `xdelta/` 成员表示去除 Modcrypt 后的程序，长度采用头部声明的逻辑长度。它们不占用 NitroFS 文件编号。合法空程序的 Xdelta 来源为空。

没有有效修改时保留原始 ROM 字节；发生修改时，原位置容纳得下的内容沿用原位置，其他情况重新规划受影响的区域。合法省略的摘要表和 Modcrypt 保持省略，缺失的程序数据、矛盾的字段及无法确定的加密状态会终止处理。替换头部不能清空现有 DSi 程序描述或改变标题类型。DSi 独占卡带和 DSiWare 不受支持。

格式 2 的 DSi 补丁结果包含 `dsi`，分别返回程序 HMAC、Banner HMAC、摘要树与签名的 `valid`、`invalid`、`not-applicable` 状态。输出保留原签名字节；签名覆盖的头部内容发生变化后，官方 RSA 签名会失效。数据摘要通过与官方固件允许启动属于独立检查。格式 1 保留原有 DSi 保存行为。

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

## 新增 NitroFS 文件

在 `metadata.json` 中设置 `"formatVersion": 2`。`data/` 下尚未存在的成员会创建文件及缺失的父目录；`xdelta/data/` 下尚未存在的目标以空内容作为差分源。零长度文件可以新增。ZIP 目录记录不会单独创建空目录。

路径匹配继续不区分大小写。新增名称采用优先选中的补丁成员名称，重复成员采用最后一项；已有名称及其原始编码字节保持不变。新名称必须能用 Shift_JIS 完整表示，每个组件编码后为 1 至 127 字节。空组件、`.`、`..`、NUL 和文件与目录重名冲突会报错。

实际新增文件时，工具按名称编码字节排序，重新生成 FNT、分配文件编号并扩充 FAT，同时更新 overlay 表的文件编号并保留无名 FAT 数据。游戏直接引用文件编号的代码或数据需要使用最终编号。仅替换已有文件时，格式 2 沿用现有序列化流程。新增文件与 `fnt.bin` 的完整替换或 Xdelta 替换同时出现时会报错。

格式 1 继续忽略不存在的目标。已发布的旧工具可能忽略格式 2 补丁中的新增文件并返回成功，发布时应明确要求使用支持格式 2 的工具。

## 新增 overlay

使用 `nitro-patcher` 1.0.0 或更新版本，并在 `metadata.json` 中设置 `"formatVersion": 2`。新增 overlay 需要同时提供文件内容和对应 overlay 表中的记录：

- ARM9 使用 `overlay/overlay_0344.bin` 这样的路径，对应根目录的 `overarm9.bin`。
- ARM7 使用 `overlay/overlay7_0003.bin` 这样的路径，对应根目录的 `overarm7.bin`。

文件名中的数字为十进制 overlay ID，不足四位时在左侧补零。表格必须保留原有 overlay ID，并包含新增 ID 的 RAM 地址、RAM 大小、BSS 大小、静态初始化范围及压缩、签名标记。每个 ID 必须有对应文件；重复 ID、缺少文件或删除已有 ID 都会报错。

overlay 文件和 overlay 表均可直接提供完整内容，或使用对应的 `xdelta/` 成员。新增 overlay 的 Xdelta 来源为空；原 ROM 没有对应 overlay 表时，表格的 Xdelta 来源也为空。完整内容与 Xdelta 同时存在时仍优先采用 Xdelta。

工具会扩展 ARM9、ARM7 overlay 表和 FAT，更新头部中的表格偏移及大小，并重新分配文件编号、更新 FNT 和表格中的文件引用。overlay ID 与 FAT 文件编号相互独立；表格提供的文件编号会按输出布局重写。压缩 overlay 的压缩大小字段根据实际文件长度更新。新增 overlay 与 `fnt.bin` 的完整替换或 Xdelta 替换同时出现时会报错。

DSi 增强 ROM 中，带签名标记的 ARM9 overlay 数量发生变化时，补丁必须提供配套的 `arm9.bin` 或 `xdelta/arm9.bin`；ARM9 内部的 overlay 摘要表布局沿用该 ARM9。数量不变时，工具按现有布局更新 overlay HMAC。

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
  "formatVersion": 2,
  "id": "example-patch",
  "author": "补丁作者或汉化组",
  "name": "补丁名称",
  "homepage": "https://example.com/patch",
  "version": "1.0.0",
  "isBeta": false
}
```

`formatVersion` 表示 XZP 补丁格式版本，独立于补丁作品的 `version`。缺少元数据或该字段时使用格式 1，整数 `1` 和 `2` 分别选择对应格式。显式提供的值必须是正的安全整数；其他正整数属于不支持的版本。字段无效或版本不受支持时，在预处理和 ROM 解析之前终止。

`metadata.json` 无法解码为 UTF-8、JSON 损坏或根节点无效时，沿用警告行为并按元数据不存在处理。展示字段缺失时会被静默忽略；格式错误的展示字段会产生 warning 并被忽略。其他格式正确的字段仍会返回。

## 补丁说明

根目录可包含 UTF-8 编码的 `README.md` 或 `README.txt`。CLI 会渲染 Markdown 或显示纯文本；两个文件同时存在时优先使用 `README.md`。

## ZIP 格式和资源限制

补丁包支持普通的单磁盘 ZIP，以及“存储”和 Deflate 两种压缩方式。以下格式不受支持：

- ZIP64。
- 加密 ZIP。
- 分卷或多磁盘 ZIP。
- Deflate 以外的压缩算法。

程序还会检查 ZIP 项目数量、声明大小、实际解压大小、CRC32 和重叠的数据区域，并限制单个 Xdelta 窗口和最终 ROM 的大小。损坏或超出限制的补丁包会报错。
