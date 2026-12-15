---
name: Bug report
about: Report a crash, hang, or feature issue in NijiN.nknmod (Z 8 v3.12)
title: "[Bug] "
labels: bug
---

## Environment
- **NKNMOD Build ID** (from OSD header, e.g. `261215E`):
- **Camera Firmware** (confirm Nikon Z 8 official `C:3.12`):
- **Memory Card** (brand/model; confirm native CFexpress Type B, NOT CFe-2230 adapter):
- **Lens / Adapter**:
- **Shooting Mode & Enabled NKNMOD Options**:

## Steps to Reproduce
1.
2.
3.

## Expected vs Actual Behavior
- **Expected**:
- **Actual**:

## Diagnostic Files
Capture via `DISP + i` -> `Debug` -> `Dump Memory to Card` -> `Core RAM+ROM (~398 MB)` (or `Quick Live Debug (<1 MB)`), saved to `NKNDUMP\DUMPxxxx\`.

- [ ] Attached `NKNMOD.LOG`
- [ ] Attached `NKNDIAG.BIN` (and `NKCR.BIN` if present)
- [ ] Attached `NKNINST.LOG` (for SAPP install/backup issues)
- [ ] Confirmed **NO** copyrighted Nikon ROM/SNOR binaries (`NOR_FULL.BIN`, `S4.BIN`, `S4RO.BIN`, `LDR.BIN`, `SNORUSR.BIN`) are uploaded publicly
