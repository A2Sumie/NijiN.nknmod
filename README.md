<p align="center">
  <img src="assets/lockup/nijin-lockup-transparent.svg" alt="NijiN" width="420">
</p>

# NijiN.nknmod

> **Author, Community & Support / 作者、交流群与支持**
> - **Author / 作者**: A2Sumie · Bilibili [`@共星`](https://space.bilibili.com/3546931909364051) · [`@格子A2Si_苏和郡`](https://space.bilibili.com/2127237409) · X [`@kA2Sumie`](https://x.com/kA2Sumie) · Xiaohongshu `kA2Sumie`
> - **QQ Groups / 交流群**: `161717573` · `1108781835`
> - **Support / 支持本项目**: Follow [`@227SMEJ`](https://x.com/227SMEJ) · [`@sally_amaki`](https://x.com/sally_amaki) · [`@sallyamakiofficial`](https://www.youtube.com/@sallyamakiofficial) · [`@227_Official`](https://space.bilibili.com/3546378326248411) and [★ Star on GitHub](https://github.com/A2Sumie/NijiN.nknmod) — *Your goodwill is the greatest support / 您的一点心意就是最好的支持.*

**Binary-Only Releases (`NKNMOD` Camera Runtime) · Host Tools & SAPP Bootloader Open-Source at [`A2Sumie/NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen)**

**Camera-side `nknmod` source code is NOT open-sourced yet (binary Release only).**  
*(Check [LICENSE](LICENSE) (Apache-2.0) and feel free to RE)*

---

> [!CAUTION]
> **Critical Hardware & Firmware Warnings / 重要刷机风险警告**
>
> - **SAPP**: Using CFe-2230 adapters for SAPP patching may $\color{#A51D2D}{\underline{\textbf{BRICK}}}$ your device. Use a native CFexpress Type B memory card only.  
>   *使用 CFe-2230 转接卡套进行 SAPP 刷写可能导致设备变砖，请务必使用原装 CFexpress Type B 储存卡。*
> - **Firmware Target**: **Nikon Z 8 official firmware `C:3.12` ONLY.** `3.11`, `3.11`-based mods, and unofficial `"4.XX"` firmware will **NOT** work and **will** $\color{#A51D2D}{\underline{\textbf{BRICK}}}$ your device.  
>   *仅限尼康 Z 8 官方 `C:3.12` 固件使用；`3.11`、基于 `3.11` 的修改版及非官方 `"4.XX"` 固件均无法工作且会变砖。*
> - **Card Capacity (`> 3 TB`)**: SAPP will **NOT** boot on cards larger than **3 TB**; NKNMOD itself has not been tested on `> 3 TB` cards.  
>   *SAPP 不会在 `> 3 TB` 的储存卡上引导，且尚未测试 NKNMOD 本身是否能在该类卡上工作。*
> - **IPU Slot-5 Permanent Hard Lock**: `NKNMOD` and `nknopen` permanently block writes/loads to IPU Slot 5 (`slot 5` / `760` / `0x02F8`, stock AE/AWB/ADL) and never modify AF motor servo commands.

> [!WARNING]
> **Disclaimer (AS-IS) / 免责声明**
>
> This software and all prebuilt binaries are provided strictly **"AS IS"**, without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, or non-infringement. The authors accept zero liability for bricked cameras, hardware damage, corrupted media, data loss, or voided warranties. Use entirely at your own risk. Independent project under [Apache-2.0](LICENSE) containing zero Nikon firmware bytes; not affiliated with Nikon Corporation.  
> *本软件及全部预编译产物均按“现状（AS-IS）”提供，不作任何明示或暗示担保。作者不对设备变砖、硬件损坏、储存卡故障、数据丢失或失去保修承担任何责任，一切风险由使用者自行承担。本项目为独立项目（Apache-2.0，不含任何尼康固件字节），与尼康公司无任何关联。*

---

Prebuilt external runtime extension (`NKNMOD.BIN`), charging-safe Cave #0 loader stub (`ml_stub.bin`), on-demand diagnostic overlays (`NKNPROBE.BIN`, `NKNACM.BIN`), `NKNEXT` extensions (`CEVABRST.NKX`, `NKNSCOP.NKX`, `NPUCSTM.NKX`, `POSESKEL.NKX`, `FACEPRIO.NKX`, `SUBJEYE.NKX`, `FULLDET.NKX`), Route-1/Slot-8 clean-room AI model bundles, 17 Cinema Video Logs, and 57 hardware Picture Control LUTs (51 Film + 6 Signature) for **Nikon Z 8 official firmware `C:3.12`**.

> **Open-Source Companion Tools**: Cross-platform host CLI/GUI (macOS Apple Silicon `arm64`, Windows x64, Android APK, WebUSB) and all 10 EXPEED 7 AArch64 EL3 SAPP recovery payloads (`firmware/nknboot/`) are open-source in [`A2Sumie/NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen). Keyless volatile firmware patch metadata lives in [`A2Sumie/NijiN.nknvolatile`](https://github.com/A2Sumie/NijiN.nknvolatile).

## Release v1 Binary Asset Layout (Ready for Final Certified Pack)

| Release Asset | Contents & Role |
|---|---|
| `NijiN-nknmod-Z8-3.12-v1.0-261220B.zip` | Main Z 8 `C:3.12` runtime bundle (`build 261220B`, `818,301 B`, zero source files, zero Slot-5): `NKNMOD.BIN`, `ml_stub.bin` + `ml_stub.txt`, `NKNPROBE.BIN`, `NKNACM.BIN`, all 7 `NKNEXT/*.NKX` (`CEVABRST`, `FACEPRIO`, `FULLDET`, `NKNSCOP`, `NPUCSTM`, `POSESKEL`, `SUBJEYE`), 17 Cinema Logs (`presets/*.ZLG`), `SHA256SUMS.txt`, `README.txt`, `LICENSE`. |
| `NijiN-nknmod-Z8-3.12-v1.0-Models.tar.gz` | Clean-room Apache-2.0 AI model pack (`18,201,683 B`, `10` flat `.BIN` + `8` unpacked Route-1 Drop-In subdirectories under `NKNMOD/NKNMDL/` with dual IEEE CRC-32; zero OEM weights; IPU Slot 5 permanently locked out). |
| Host & Card Prep Utilities | Download `nknopen` (Windows x64 / macOS Apple Silicon `.app` / Android APK) from [`A2Sumie/NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen) to run `nknopen z8 patch-bin`, `nknopen z8 card stage [--disable ...]`, and `nknopen z8 card verify`. |

### Unified Card Layout (`\NKNMOD\`)

Keep the card root clean (`DCIM\`, `NIKON\`, `NKNMOD\`, plus BootFW/SAPP root files `SAPPLED.BIN`, `ML_STUB.BIN`, `ML_STUB.TXT`, `NKNBKP.TXT`, `NKNREC.TXT` only when staging/flashing):

```text
<CARD>:\
├── DCIM\
├── NIKON\
└── NKNMOD\
    ├── NKNMOD.BIN           # Core runtime extension (SD-first: B:\ -> A:\)
    ├── NKNMOD.CFG           # NKNC 64B + NKX2 TLV config (incl. 22-bit module mask)
    ├── NKNBOOT.CFG          # Optional 64B boot-order config (sd-first/cfe-first/...)
    ├── NKNPROBE.BIN         # On-demand CMOS/MMIO probe overlay
    ├── NKNACM.BIN           # On-demand USB CDC-ACM console overlay
    ├── NKNEXT\              # CEVABRST.NKX, NKNSCOP.NKX, POSESKEL.NKX, FACEPRIO.NKX, SUBJEYE.NKX, FULLDET.NKX, NPUCSTM.NKX
    ├── NKNMDL\              # Slot-8 .BIN & unpacked Route-1 drop-in model dirs (Slot 5 locked)
    ├── LOG\                 # 17 Cinema Video Log .ZLG files
    ├── LUT\                 # 6 Signature + 51 Film hardware .ZLT LUTs (up to 64 slots)
    ├── PROF\                # User profile slots (P1..P6 + custom .CFG)
    ├── FACE\                # Face Priority gallery (FACES.DB)
    ├── GYRO\                # Passive Gyroflow .GCSV v1.3 logs
    └── SND\                 # Custom shutter WAV files
```

## Highlights (`Release v1` on Z 8 `C:3.12`)

Press **`DISP + i`** in shooting mode to open the **8-tab EN / 日本語 / 简体中文 OSD** (`LEFT`/`RIGHT` switch tabs, `UP`/`DOWN` select rows, `OK` confirms, `○`/`-` markers). Tap the **top-right touch-only `Modules` pill** (excluded from all physical D-pad/dial/`OK` focus rings) to toggle any of the **22 individual modules** via `NKX2_TAG_MOD_MASK (0x001C)` with non-destructive setting preservation and automatic empty-tab collapse (`Core / OSD / Disarm / Slot-5 Lock` stay permanently protected). Hold **`MENU`** at power-on for instant stock bypass.

| Area | Capabilities |
|---|---|
| **Still & Computational (`CEVABRST.NKX`)** | RAW Pre-Release (`Off / 4..16 fr`), NEF Preview Quality/Size + playback zoom fix, 10-bit SDR HEIF, HE RAW `bpp` override, custom Shutter WAV, **10-mode `CEVABRST.NKX`** (NEON Align Stack 1x, SuperRes 2x, HDR Fusion, **IMX609 `DG-AETTR` Dual-Gain Linear Fusion**, Live ND/Composite/Lighten/Darken/Crowd Trim, 6-axis IMU `.BIM` fusion, 14-bit RAW Focus Stack, optical HDF/Halation/CA) + Quick Launch from LiveView `BKT` & 3-tab Playback Workbench. |
| **Video, Log, Scopes & Gyro** | **17 hardware Cinema Video Logs** (`2,048 B` `.ZLG` incl. `Log3G10`, `DWG/DI`, `LogC3/C4`, `S-Log3`, `C-Log2/3`, `V-Log`, `F-Log2 C`, `N-Log Clean`, `Apple Log 2`, `ACEScct`), N-RAW / ProRes / H.265 bitrate trims, Open Gate 3:2 & Anamorphic Desqueeze, real-time **`NKNSCOP.NKX`** (Waveform/RGB Parade/Vectorscope/Histogram/False Color), and **100% passive zero-IBIS-hook Gyroflow `.GCSV` v1.3**. |
| **LUT & Native UI** | Up to **64 hardware MIPU LUT slots** (6 original Z 8 Signature LUTs + 51 Film LUTs, `Fn1`/`AF-ON` starring), plus zero-flash-write **Native UI runtime label replacement** (displays active LUT/Log name directly in Nikon's Picture Control / N-Log slots). |
| **AF Assist & AI Extensions (Zero Motor Servo Touch)** | Universal Electronic Focus Limiter, Custom `a3` Lock-On curves & Subject-Detect `a3=4/5` unclamp, Optical Trap Focus, Focus Guide, MF Subject Detect, `GX_ASSIST` vertical-edge body refinement, `PUS` unstick, and **`NKNEXT` v2 AI assists** (`POSESKEL.NKX`, `FACEPRIO.NKX`, `SUBJEYE.NKX`, `FULLDET.NKX`, Route-1 Drop-In models — Slot 5 permanently locked). |
| **Exposure, Sensor & System** | RAW ETTR / Highlight Ceiling, independent Flash FEC / e3 control, DX-to-FX unlock, Dual-Gain ISO crossover, Black-Level Hole Fix, Readout Trim + Sensor Link Guard, 78-item **My Menu**, per-module **Module Manager**, SD-first multi-copy boot manager, and on-demand `NKNPROBE` / `NKNACM` diagnostics. |

## Installation & Flashing

Two clean installation routes (both require **Z 8 official `C:3.12`**, battery **`>= 50%`**, native CFexpress Type B card for SAPP):

1. **Recommended — Offline `.bin` Patcher (`nknopen z8 patch-bin`)**:
   - Use [`nknopen`](https://github.com/A2Sumie/NijiN.nknopen) with your own official Nikon `Z_8_0312.bin` and the release `ml_stub.bin` to build an installable `Z_8_0313.bin` (verifies all 4 untouched internal modules + official EG SHA-256 whitelist; keyless metadata auto-fetched from `A2Sumie/NijiN.nknvolatile` or BYOK offline).
   - Stage `\NKNMOD\` onto your SD or CFexpress card with `nknopen z8 card stage --card <MNT> [--disable <mod,...>]` and verify with `nknopen z8 card verify --card <MNT>`.
   - Revert anytime via a `--revert` stock image (`Z_8_0314.bin`) or by holding `MENU` / removing the card.
2. **Headless / Touch SAPP Card Route (Full NOR + NAND Backup First)**:
   - Back up full 128 MB `NOR_FULL.BIN` + `NAND_PHY.BIN` + `NAND_LOG.BIN` into `NKNDUMP\DUMP0001\` (~174 s measured on Z 8 CFexpress) before patching Cave #0 `ml_stub.bin` (`0x196000`) + single hook word `0xD6AFB8`.
   - Copy `NKNDUMP\DUMP0001\` to permanent PC storage immediately.

### Headless SAPP LED Status Reference

| Card-Access LED Pattern | Meaning |
|---|---|
| 1 quick blink + 2 quick blinks | SAPP booted; starting card backup pipeline in ~2 s |
| Steady toggling (~2.5–4 min) | Backing up full `NOR_FULL.BIN` (~37 s) + `NAND_PHY.BIN` (~2 min) + `NAND_LOG.BIN` (~13 s) |
| Solid ON (~1 s) | Backup succeeded; running 4 KiB canary check and patching `ML_STUB.BIN` |
| 3 slow blinks, then reboot | All succeeded; triggers disarmed (`*.DON`) and clean PG12 reboot into Z 8 |
| 6 rapid blinks × 3 bursts, then OFF | **Backup failed — SNOR untouched**, card safely powered down. Check `NKNINST.LOG` (`>= 500 MB` free required). |
| 4 rapid blinks × 3 bursts, then OFF | **Patch verification failed** (backup preserved in `NKNDUMP\`). Check `NKNINST.LOG` (confirm official Z 8 `C:3.12`). |
| Endless steady ~4.5 Hz fast blink | **Nikon stock BootFW error** before entering `SAPPLED.BIN` (SNOR untouched). Check native CFexpress card, MBR+`0x80`, single slot. |

## Self-Dump & Bug Reporting

1. Press **`DISP + i`** -> **`System` / `Debug`** tab -> **`Dump Memory to Card`** (`Quick Live Debug (<1 MB)` for UI/config issues or `Core RAM+ROM (~398 MB)` for crashes).
2. Open an issue on [GitHub Issues](https://github.com/A2Sumie/NijiN.nknmod/issues) with the OSD build ID, attached lens/adapter, enabled modules, and **`NKNMOD.LOG`**, **`NKNDIAG.BIN`**, **`NKCR.BIN`** (if present), or **`NKNINST.LOG`**.

> [!IMPORTANT]
> **Do NOT upload raw Nikon firmware / ROM / SNOR dumps** (`NOR_FULL.BIN`, `S4.BIN`, `S4RO.BIN`, `LDR.BIN`, `SNORUSR.BIN`, `OCROM.BIN`) publicly on GitHub Issues.

## Related NijiN Projects

- [`NijiN.nknopen`](https://github.com/A2Sumie/NijiN.nknopen) — Open-source cross-platform camera service CLI/GUI, Android APK, WebUSB & EXPEED 7 SAPP payloads (`firmware/nknboot/`)
- [`NijiN.nknvolatile`](https://github.com/A2Sumie/NijiN.nknvolatile) — Keyless public volatile metadata manifest for `nknopen z8 patch-bin` / `fw-unpack`
- [`NijiN.LiteBurstSuite`](https://github.com/A2Sumie/NijiN.LiteBurstSuite) — Deterministic multi-frame RAW & RGB imaging suite (Metal / Vulkan / SIMD)
- [`NijiN.WaveletRawDec`](https://github.com/A2Sumie/NijiN.WaveletRawDec) — Clean-room C++20/C99 decoder for Nikon TicoRAW (`.NEV`/`.NEF` HE/HE\*) & Sony ARW6
- [`NijiN.converters`](https://github.com/A2Sumie/NijiN.converters) — Firmware releases & Android `ConvMan` for BORYOZA Sony E-to-Nikon Z adapters
- [`NijiN.z8-qemu`](https://github.com/A2Sumie/NijiN.z8-qemu) — QEMU 11.1.1 Nikon Z 8 emulation workbench & dynamic verification harness

## License

Licensed under the [Apache License 2.0](LICENSE).  
**Camera-side `nknmod` source code is NOT open-sourced yet (binary Release only).** *(Check [LICENSE](LICENSE) (Apache-2.0) and feel free to RE)*
