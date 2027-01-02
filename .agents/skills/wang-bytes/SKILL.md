---
name: wang-bytes
description: "Read and write byte-oriented hex windows with explicit endian choice."
---

<!-- wang-library-agent-skill:v1 -->
# wang-bytes

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-bytes`, manifest version `0.1.0`, entry `src/ByteCodec.wang`.
- Source revision: `44e15f7b388dbb69010033fe22d0ef0464b548de` (reviewed source, not a release tag).
- Catalog source evidence: `44e15f7b388dbb69010033fe22d0ef0464b548de` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/ByteCodec.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import ByteCodec;`. Do not silently update an existing lock.

## Choose the API

`ByteAt`, `ReadU16BE`, `ReadU32LE`, `WriteU32BE`, `SliceBytes`, `IsHex`

- Validate hex shape and byte ranges before reads; choose signed/unsigned and endian-specific helpers for wire formats.

## Boundaries

- Hex helpers are not large streaming or memory-mapped buffers; callers own protocol length/overflow admission.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Bytes.test.wang`.
- Example from repo root: `wang test tests/Bytes.test.wang --strict -j 1` and `wang test tests/Bytes.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## Strict hex-window reads

`ReadUnsignedHexWindow(raw, byteOffset, width, littleEndian)` and `ReadSignedHexWindow(...)` are opt-in exact reads from caller-owned ASCII hex `bytes`, not the legacy zero-fill string helpers. `byteOffset` and `width` count decoded bytes from raw byte zero; widths 1–4, even total raw length, stock-representable `bytes.Len()` extent. Set `littleEndian` to false for big endian. The caller must keep the raw buffer stable while reading. Only selected pairs are checked; a successful result does not certify unselected bytes or the entire hex string. No whole-buffer scan/copy, whitespace trimming, clipping, padding, or >2 GiB support claim. `HexWindowReadResult` has `Ok`, `Error`, `Value`, `BytesRead`; success has empty Error and exact width (valid zero is success), refusal has zero Value/BytesRead and reason `Width`, `OddLength`, `Offset`, `Incomplete`, or `InvalidHex`. The older APIs remain unchanged.

Use only `tests/StrictHexWindow.test.wang` for this affected group. Do not treat legacy permissive APIs as strict or silently migrate pinned consumers.

## Bounded owned hex-window decoding (opt-in)

`DecodeHexWindow(raw, byteOffset, byteCount, maxBytes)` returns independent decoded `bytes` in `HexWindowDecodeResult.Data`, with `Ok`, `Error` and exact `BytesRead`. The caller keeps the ASCII input buffer unchanged throughout the call. Offsets and counts use decoded bytes; total raw length must be even and at most 2,147,483,647 bytes. The explicit caller budget `maxBytes` is 0–1 MiB (1,048,576 bytes). Admission and all selected hex pairs are checked before allocating the decoded result; unselected pairs are not examined. No whole-input copy, partial output, padding or text normalization. A zero count at an admitted offset succeeds; refusal returns empty Data and zero BytesRead with `Budget`, `Count`, `Extent`, `OddLength`, `Offset`, `Incomplete` or `InvalidHex`. Existing APIs are unchanged.

Affected evidence: official Wang 1.1.0, CWANG=0, Mac ARM64; strict ownership 2/2 and selected Source 2/2 + Native 2/2 in `tests/DecodeHexWindow.test.wang` (small literal windows, ownership independence and refusal controls). No giant input, peak throughput, other target, WBC or dependent migration claim.
