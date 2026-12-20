# NijiN.nknmod `v0.1.0-pre.261220B` — Nikon Z 8 `C:3.12` Pre-release (Certified)

> **Author, Community & Support / 作者、交流群与支持**
> - **Author / 作者**: A2Sumie · Bilibili [`@共星`](https://space.bilibili.com/3546931909364051) · [`@格子A2Si_苏和郡`](https://space.bilibili.com/2127237409) · X [`@kA2Sumie`](https://x.com/kA2Sumie) · Xiaohongshu `kA2Sumie`
> - **QQ Groups / 交流群**: `161717573` · `1108781835`
> - **Support / 支持本项目**: Follow [`@227SMEJ`](https://x.com/227SMEJ) · [`@sally_amaki`](https://x.com/sally_amaki) · [`@sallyamakiofficial`](https://www.youtube.com/@sallyamakiofficial) · [`@227_Official`](https://space.bilibili.com/3546378326248411) and [★ Star on GitHub](https://github.com/A2Sumie/NijiN.nknmod) — *Your goodwill is the greatest support / 您的一点心意就是最好的支持.*

> [!CAUTION]
> - **SAPP**: Using CFe-2230 adapters for SAPP patching may $\color{#A51D2D}{\underline{\textbf{BRICK}}}$ your device. Use a native CFexpress Type B card only. (*使用 CFe-2230 转接卡套进行 SAPP 刷写可能导致设备变砖，请务必使用原装 CFexpress Type B 储存卡。*)
> - **Firmware Target**: **Nikon Z 8 official firmware `C:3.12` ONLY.** `3.11`, `3.11`-based mods, and unofficial `"4.XX"` firmware will **NOT** work and **will** $\color{#A51D2D}{\underline{\textbf{BRICK}}}$ your device.
> - **Card Capacity (`> 3 TB`)**: SAPP will **NOT** boot on cards larger than **3 TB**.
> - **Distribution Scope**: Binary-only Release (`nknmod` camera-side source code is not open-sourced yet; zero Nikon firmware bytes; Apache-2.0 AS-IS). Open-source host CLI/GUI, Android APK, WebUSB & EXPEED 7 SAPP payloads live in [`A2Sumie/NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen).

## Release Assets & Verified SHA-256 Checksums

| Release Asset | Size | SHA-256 |
|---|---:|---|
| **`NijiN-nknmod-Z8-3.12-v1.0-261220B.zip`** | `818,301 B` (`0.78 MiB`) | `0ccbe2308f632996e8697c54abf1d1dc58ab60fb7223cb98487660e721967a12` |
| **`NijiN-nknmod-Z8-3.12-v1.0-Models.tar.gz`** | `18,201,683 B` (`17.36 MiB`) | `e2c78a763f159e294fcb289a6cb8cc4a34ea29b6c50adef37dcc93af46ef3f5a` |

*(Note: `NijiN-nknmod-Z8-3.12-v1.0-Models.tar.gz` ships with `SubjEyeNet-v2.2` and will be updated with `SubjEyeNet-v2.3` once validation completes.)*

## Certified Core Binaries Inside `NijiN-nknmod-Z8-3.12-v1.0-261220B.zip`

| File | Size | CRC-32 / Notes | SHA-256 |
|---|---:|---|---|
| `NKNMOD.BIN` | `963,576 B` | `build 261220B`, `crc32=0x47cf9d90`, `49.42%` cave budget | `079890834bbcdaf3cfc8b659033d0205735cd3ffb698a6aee1c49d9ce459d4ce` |
| `ml_stub.bin` | `3,760 B` | Cave #0 charging-safe SD-first loader (`0x40196000`) | `2c10e74165948efd3c762671d46695a502b8fbca9d88e43ec09395ef034e5953` |
| `NKNPROBE.BIN` | `58,168 B` | On-demand CMOS/MMIO probe overlay | `aadb1145c0be9523895ff0b5a96f7ccd50a38af12500955e2aa75b135a685760` |
| `NKNACM.BIN` | `33,708 B` | On-demand USB CDC-ACM debug console overlay | `e95b74fa3a1c6067e680398aff630dc71ac6691e6aade84322483b9a276fe905` |
| `NKNEXT/CEVABRST.NKX` | `127,790 B` | `crc32=0x85b514ac` — 10-mode CevaBurst + IMX609 `DG-AETTR` + optical HDF/CA | `515375fc00901c5e47affc9b889b33882fb6ace7041603f7d6a9ad3ebac4b88f` |
| `NKNEXT/NKNSCOP.NKX` | `33,216 B` | `crc32=0x59c4a778` — Real-time Waveform/Parade/Vectorscope/False Color | `015265dc6153cbd6b1b040142e99560e0c6a46bd0f1733963c113a8022543136` |
| `NKNEXT/SUBJEYE.NKX` | `26,728 B` | `crc32=0x1ad49686` — Universal Bird/Animal/Vehicle/Human Eye AF assist | `9fd3541395cd190cb258e2eca990418bd724523428c427e93d48d9902353274f` |
| `NKNEXT/FACEPRIO.NKX` | `25,852 B` | `crc32=0x7de9235b` — Face Priority Registration AF (`FACES.DB`) | `4050cb41498000a65cab694ac383e98d6ca30510dd33a2651e817371cacdece4` |
| `NKNEXT/POSESKEL.NKX` | `23,936 B` | `crc32=0x0e08020f` — 7-Keypoint Pose/Skeleton Occlusion AF assist | `648cf3aec0255e2acc1596775a4a12e024e28365c9973f3ac9965a96169c4f67` |
| `NKNEXT/FULLDET.NKX` | `20,806 B` | `crc32=0x3e4e1f50` — Full-Frame Subject Detect & Dual-NPU AF routing | `7dffb386caebc223eedd4995f0336471cb0fb2cccd343dc74bf7e3bcf207a56a` |
| `NKNEXT/NPUCSTM.NKX` | `6,416 B` | `crc32=0x15ffc41f` — Custom Slot-8 NPU Pipeline bridge | `a1801220388bbf280f769caae05d79a891c15f844f3f646c1b0621df3956f564` |
| `presets/*.ZLG` (17) | `34,816 B` | 17 hardware Cinema Video Log presets (`2,048 B` each) | See inner `SHA256SUMS.txt` |

## What's New in Release v1 (`build 261220B`)

- **Granular 22-Module Disabling (`NKX2_TAG_MOD_MASK = 0x001C`) & Touch-Only `Modules` Pill**: Toggle any of the 22 runtime modules individually from the top-right touch-only header pill (completely unreachable by physical D-pad/dial/`OK` keys) or offline via `nknopen z8 profile modules` / `z8 card stage --disable`. Includes boot-time hook pre-filtering (`mask=0 -> 1` core patch), live hot-rollback, automatic empty-tab collapse, and non-destructive setting & My Menu pin retention (`Core / OSD / Disarm / Slot-5 Lock` permanently protected).
- **LiveView `BKT` Quick Launch & 3-Tab Playback Workbench**: Supports all 4 S1 modes (`DENOISE` / `SR2X` / `FENCE` / `DGHDR`) + `S2_AUTOHDR`, clean staggered `BKT + +/-` / `BKT + ISO` / `hold BKT + dial` chord pass-through, auto-hiding R2 toast with Mini-HUD restore, and unmasked LiveView Sub-Command Dial lockout so Nikon's Aperture dial stays untouched.
- **Dual-NPU AI v2 Extensions & Route-1 Drop-In Models (`10` flat `.BIN` + `8` unpacked Route-1 dirs)**: Zero AF motor servo modification (Gate `6G-3`) and permanent IPU Slot-5 (`760` / `0x02F8`) lockout; includes `GX_ASSIST` vertical-edge body refinement in Hybrid mode and Wide-Area ROI pruning.
- **Unified `\NKNMOD\` Card Layout, 8-Tab EN/JA/ZH OSD, 17 Cinema Logs & Passive Gyroflow `.GCSV` v1.3**: Verified end-to-end with `nknopen z8 card-stage` + `z8 card-verify` (`56` staged files, `ok=true, errors=0, slot5=0`) and QEMU 5/5 scenarios (`362/362` byte-exact rollback, `0` faults).

## Quick Install

1. Download [`nknopen`](https://github.com/A2Sumie/NijiN.nknopen) (macOS Apple Silicon `.app` / Windows x64 / Android APK).
2. Patch your official `Z_8_0312.bin` offline using `ml_stub.bin` (`nknopen z8 patch-bin --in Z_8_0312.bin --stub ml_stub.bin --out Z_8_0313.bin --version 03.13`).
3. Extract `NijiN-nknmod-Z8-3.12-v1.0-261220B.zip` (and optionally `NijiN-nknmod-Z8-3.12-v1.0-Models.tar.gz`) and run:
   ```bash
   nknopen z8 card stage --card <CARD_MNT> --dist <UNZIPPED_NKNMOD_DIR> \
     --models-dir <UNZIPPED_MODELS_DIR>/NKNMOD/NKNMDL --include-stub
   nknopen z8 card verify <CARD_MNT>
   ```
4. Boot camera normally and press **`DISP + i`** to open the OSD (hold **`MENU`** at power-on for instant stock bypass).

## Companion Repositories

- Open-Source Host Tools, GUIs, Android APK, WebUSB & EXPEED 7 SAPP (`firmware/nknboot/`): [`A2Sumie/NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen)
- Keyless Volatile Firmware Patch Metadata (`z8 patch-bin` / `fw-unpack`): [`A2Sumie/NijiN.nknvolatile`](https://github.com/A2Sumie/NijiN.nknvolatile)
