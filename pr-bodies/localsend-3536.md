Fixes #3536

## Summary

A long received file name was cut on Windows even though Windows allows it, and the cut also removed the file's extension. With this change, a name that fits the target filesystem is left as it is. A name that really is too long is shortened before its extension, so `.mp4` survives.

## Root cause

`packages/core/src/util/filename.rs` cut every name at 255 UTF-8 bytes, whatever the target filesystem. That limit is right for ext4 and APFS. NTFS and FAT/exFAT instead limit names to 255 UTF-16 code units. The name in the issue is 116 characters, 116 UTF-16 code units and 314 UTF-8 bytes, so it is legal on Windows but was cut to 253 bytes. The cut was also made at the end of the name, which removed the extension.

## What changed

- `Rules::Windows` now measures names in UTF-16 code units. `Fat`, `Hfs`, `Posix` and `Universal` still measure UTF-8 bytes. `Fat` stays on bytes because Android selects it for all storage, and internal storage (ext4, f2fs) limits names to 255 bytes. A name never has more UTF-16 code units than UTF-8 bytes, so a name within the byte limit also fits FAT/exFAT.
- When a name has to be cut, an extension of up to 10 units (dot included) is kept, and the part before it is cut. A leading dot (a hidden file) is not treated as an extension. A longer "extension" is cut like the rest of the name.
- `is_valid` uses the same measure, so it still agrees with `sanitize` (`test_is_valid_matches_sanitize` covers every rule set).

## How it was tested

- New `test_long_names_by_the_filesystem_limit`:
  - The name from the issue comes back unchanged under `Windows`, and is cut with its extension kept under `Fat`, `Hfs`, `Posix` and `Universal`.
  - Under `Hfs`, `Posix` and `Universal` it is cut to 255 bytes or fewer and keeps `.mp4`.
  - Characters outside the BMP count as two UTF-16 code units.
- New `test_truncation_keeps_a_short_extension`: covers a short extension, a long "extension" and a hidden file's leading dot.
- Both new tests fail on `main`. The first one fails with exactly the truncated name reported in the issue.
- `cargo test --features full` in `packages/core` passes, except `test_register_over_ipv6`. That test fails on `main` too in my environment, which has no IPv6 loopback.
- `cargo clippy --features full --all-targets` gives no warnings in the changed file, and `rustfmt --check` is clean for it.

## Not tested

- Receiving a long name in the app on Windows, Android, macOS or Linux.
