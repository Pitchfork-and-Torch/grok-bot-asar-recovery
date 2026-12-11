# Changelog

## v1.1.2 Skip an unreadable backup (2026-12-10)

- A backup that is not a readable asar is skipped. The next backup is tried instead of stopping with an error.
- A current app.asar that is not a readable asar is treated as missing tree-sitter, so a healthy backup can still be restored.
- `-WhatIf` prints the copies it would make and leaves every file as it is. It no longer reports a failed restore.
- The manual copy example names one backup file and uses `-LiteralPath`, so a wildcard cannot select the wrong file.

## v1.1.1 Card refresh (2026-10-11)

The infographic and README stamps print 1.1.1.
Restore rules are unchanged from 1.1.0: a healthy archive is left alone, and a backup missing tree-sitter is refused.

## v1.1.0 Refuse a broken restore (2026-10-01)

- The restore script reads the asar header before copying.
- A current archive that already lists `tree-sitter/package.json` with a size is left alone.
- Backups missing that file, and any file with `broken` in the name, are not restored.
- `-CheckOnly` reports the header and writes nothing.

## v1.0.0 (2026-08-13)

- Restore script and runbook for the empty `dist/deps` stub that hid `tree-sitter`.
