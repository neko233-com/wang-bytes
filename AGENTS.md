# wang-bytes agent guidance

- Load [the repository skill](.agents/skills/wang-bytes/SKILL.md) before changing or consuming this library. It contains exact API routing, known bounds, source pin and targeted validation.
- Follow Wang canonical `const` / `var`, `@Test`, PascalCase names and exact import paths where the current compiler supports them.
- Prefer local incremental checks; reuse the configured shared dependency cache. Keep logs, temporary fixtures and generated build data out of commits. Do not assume authority to contact an external service or push unrelated files.
- Update the skill when public APIs, failure semantics, dependencies, or verification commands change.

<!-- wang-cwang-policy:v2 -->
## Native dependency policy

- Default validation and final acceptance for every official Wang library/feature, including optional TLS, H2, H3 and QUIC, require explicit `CWANG=0` with compiler-shipped verified target providers. No user-installed external archive, native library or C toolchain for official features. Prefer only affected VM/WBC or supported stock native tests.
- Never silently set `CWANG=1` or retry using a hosted toolchain after a stock failure. Unset transitional behavior or a link-only artifact is not proof of stock native execution. Report unsupported targets and actual gaps honestly.
- `CWANG=1` is restricted to an explicitly selected user-supplied foreign C ABI, dynamic library or external provider. Current official adapters that still need a separately supplied archive may have explicitly selected `CWANG=1` transitional compatibility receipts only; this is not final/default acceptance. Keep exact pins and do not broaden runtime/platform claims.
<!-- /wang-cwang-policy:v2 -->

## Cross-platform text and byte contracts

- Source and generic text input must admit LF and CRLF with the same logical line semantics. Specify whether each format accepts, preserves or rejects mixed EOL, isolated CR, and a missing final newline. Distinguish logical line/column from raw byte offsets in diagnostics and edits.
- Generate ordinary source, documentation and scripts as LF unless a caller or protocol explicitly requires another EOL. Honor explicit Git attributes and compare canonical Git blob identity separately from raw checkout-byte hashes; do not depend on host defaults.
- Never bulk-normalize the repository or modify binary/codec data, checksum/signature input, byte-exact literals or golden wire fixtures because an adjacent text file uses a different EOL. Hex input and decoded bytes retain their existing format contract; do not silently trim or rewrite them.
- When an affected text path changes, use tiny LF/CRLF, mixed/refusal, final-newline and raw-offset/hash controls as appropriate. Reuse unchanged exact evidence; do not rerun unrelated full suites.

- Strict `ReadUnsignedHexWindow` / `ReadSignedHexWindow`: caller-owned stable ASCII `bytes`, decoded offset and exact width 1–4, even raw extent within stock `bytes.Len()`, validate selected pairs only. Inspect `Ok` rather than Value alone; no partial result, implicit padding or entire-buffer validity claim. Keep legacy permissive APIs unchanged and use only the new `tests/StrictHexWindow.test.wang` affected cohort. No >2 GiB support or dependent pin migration claim.
