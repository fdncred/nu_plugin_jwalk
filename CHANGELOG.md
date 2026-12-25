# Changelog

## 0.32.0 - 2026-12-25

- Update to Nushell 0.118.0.
- Update the `walkdir` engine to walkdir 3, which opens files relative to their parent directory. A directory renamed or swapped for a symlink during a walk no longer breaks it.
- Update the `dua` engine to dua-core 7.1, which fixes duplicated paths when the root ends in `..`.
- A file time outside the range Nushell supports shows as an empty string.
- Update all other dependencies and remove chrono.
