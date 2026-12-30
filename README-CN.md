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
