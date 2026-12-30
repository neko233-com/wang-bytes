# wang-bytes

English | [简体中文](README-CN.md)

Reusable pure Wang binary helpers over hex strings. Generic dependency for binary format libraries (image, audio, font, archive, msgpack...): depend on it instead of duplicating hex/U16/I16/U32 read/write code.

## API

- `HexVal`, `HexDigit`, `HexByte`, `IsHex`, `BytesLen`
- `ReadU8`, `ReadU16BE/LE`, `ReadI16BE/LE`, `ReadU32BE/LE`
- `WriteU8`, `WriteU16BE/LE`, `WriteU32BE/LE`
- `ByteAt`, `SliceBytes`, `Concat`

Out-of-range byte reads return zero; multi-byte reads zero-fill unavailable bytes. Slices clamp to available input and reject negative offsets. Offset and requested length are checked before multiplication; int64-extreme requests do not require any large allocation. Validate external hex first with `IsHex`.

## Dependency example

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
```

```wang
import ByteCodec;
```

## Test

```bash
wang test tests/Bytes.test.wang
wang test --native tests/Bytes.test.wang
```
