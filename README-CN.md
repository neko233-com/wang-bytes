# wang-bytes

[English](README.md) | 简体中文

纯 Wang 十六进制字节读写辅助库，作为二进制格式库（image、audio、font、archive、msgpack 等）的通用依赖，避免重复实现 hex/U16/I16/U32 读写。

## API

- `HexVal`、`HexDigit`、`HexByte`、`IsHex`、`BytesLen`
- `ReadU8`、`ReadU16BE/LE`、`ReadI16BE/LE`、`ReadU32BE/LE`
- `WriteU8`、`WriteU16BE/LE`、`WriteU32BE/LE`
- `ByteAt`、`SliceBytes`、`Concat`

## 依赖示例

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
```

```wang
import ByteCodec;
```

## 测试

```bash
wang test tests/Bytes.test.wang
wang test --native tests/Bytes.test.wang
```

越界字节读取返回 0，多字节读取对缺失位置补 0；切片限制于现有输入，负偏移拒绝。偏移和长度先检查后乘法，不需要大数据即可验证 int64 极端值。外部 hex 先用 `IsHex` 验证。

## 显式严格十六进制窗口读取

`ReadUnsignedHexWindow(raw, byteOffset, width, littleEndian)` 和 `ReadSignedHexWindow(...)` 显式严格读取调用方提供的 ASCII 十六进制 `bytes`，不改变旧字符串补零接口。偏移和宽度以原始字节零为基准、按解码字节计数；宽度 1–4，原始总字节数为偶数且可由官方 `bytes.Len()` 表示。`littleEndian=false` 表示大端。读取期间调用方保证缓冲稳定。仅验证选中配对；成功不表示未选部分或全字符串合法。不全量扫描/复制、不裁剪/填充/去空白、不声称支持超过 2 GiB。`HexWindowReadResult` 包含 `Ok`、`Error`、`Value`、`BytesRead`；成功时 Error 为空且读取宽度精确（零值也成功），拒绝时 Value/BytesRead 为零，原因包括 `Width`、`OddLength`、`Offset`、`Incomplete`、`InvalidHex`。旧 API 保持不变。

增量用例：`tests/StrictHexWindow.test.wang`，不重复旧测试组。

## 显式有界独立十六进制窗口解码

`DecodeHexWindow(raw, byteOffset, byteCount, maxBytes)` 返回 `HexWindowDecodeResult`，其中 `Data` 是独立的解码字节缓冲区，`Ok`、`Error` 和 `BytesRead` 表示结果与实际读取数量。调用期间输入 ASCII 缓冲区必须保持不变。偏移和长度按解码字节计数，原始总长度必须为偶数且不超过 2,147,483,647 字节。显式预算 `maxBytes` 为 0–1 MiB（1,048,576 字节）。先检查范围及全部选中十六进制配对，再分配结果；不检查未选部分，不复制整个输入、不输出部分结果、不填充或规范化文本。合法偏移下零长度成功；拒绝返回空 Data、BytesRead=0，原因包括 `Budget`、`Count`、`Extent`、`OddLength`、`Offset`、`Incomplete`、`InvalidHex`。旧接口保持不变。

实际增量验收：官方 Wang 1.1.0、CWANG=0、Mac ARM64，严格所有权检查 2/2，`tests/DecodeHexWindow.test.wang` 的 Source 2/2、Native 2/2（小样本、独立缓冲区和拒绝条件）。未测试大型输入、吞吐性能、其他平台、WBC 或依赖迁移。
