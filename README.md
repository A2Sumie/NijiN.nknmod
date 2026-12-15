<p align="center">
  <img src="assets/lockup/nijin-lockup-transparent.svg" alt="NijiN" width="420">
</p>

# NijiN.nknmod

> **Author, Community & Support / 作者、交流群与支持**
> - **Author / 作者**: A2Sumie · Bilibili [`@共星`](https://space.bilibili.com/3546931909364051) · [`@格子A2Si_苏和郡`](https://space.bilibili.com/2127237409) · X [`@kA2Sumie`](https://x.com/kA2Sumie) · Xiaohongshu `kA2Sumie`
> - **QQ Groups / 交流群**: `161717573` · `1108781835`
> - **Support / 支持本项目**: Follow [`@227SMEJ`](https://x.com/227SMEJ) · [`@sally_amaki`](https://x.com/sally_amaki) · [`@sallyamakiofficial`](https://www.youtube.com/@sallyamakiofficial) · [`@227_Official`](https://space.bilibili.com/3546378326248411) and [★ Star on GitHub](https://github.com/A2Sumie/NijiN.nknmod) — *Your goodwill is the greatest support / 您的一点心意就是最好的支持.*

**Pre-Release Download: [`v0.1.0-pre.261215G` (Nikon Z 8 v3.12 All-in-One Card Bundle + Windows Card Tool)](https://github.com/A2Sumie/NijiN.nknmod/releases/tag/v0.1.0-pre.261215G)**

**Source Code coming soon...**  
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

> [!WARNING]
> **Disclaimer (AS-IS) / 免责声明**
>
> This software and all prebuilt binaries are provided strictly **"AS IS"**, without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, or non-infringement. The authors accept zero liability for bricked cameras, hardware damage, corrupted media, data loss, or voided warranties. Use entirely at your own risk. Independent open-source project under [Apache-2.0](LICENSE) containing zero Nikon firmware bytes; not affiliated with Nikon Corporation.  
> *本软件及全部预编译产物均按“现状（AS-IS）”提供，不作任何明示或暗示担保。作者不对设备变砖、硬件损坏、储存卡故障、数据丢失或失去保修承担任何责任，一切风险由使用者自行承担。本项目为独立开源项目（Apache-2.0，不含任何尼康固件字节），与尼康公司无任何关联。*

---

External runtime extension (`NKNMOD.BIN`), charging-safe Cave #0 loader stub (`ML_STUB.BIN`), headless LED-only backup-then-patch SAPP (`SAPPLED.BIN`), and standalone Windows card-partition utility (`z8-card-tool.exe`) for **Nikon Z 8 official firmware `C:3.12`**.

## Package Contents (`v0.1.0-pre.261215G`)

Download **`NijiN-nknmod-Z8-3.12-261215G-prerelease.zip`** from the [Pre-Release page](https://github.com/A2Sumie/NijiN.nknmod/releases/tag/v0.1.0-pre.261215G).

| Path in Archive | Role |
|---|---|
| `card_root/SAPPLED.BIN` | Headless LED-only Z 8 SAPP (`z8-led build 261215G`). Keeps screen dark; backs up full NOR + NAND first (real-hardware verified ~174 s on Z 8 CFexpress with hardware `CRC32X` + 64 KiB NVMe bursts), then patches `ML_STUB.BIN`, auto-disarms triggers, and reboots cleanly via PG12. |
| `card_root/ML_STUB.BIN` | 2,412 B Cave #0 charging-safe resident loader (`0x40196000`). Exits immediately on USB-C power-off charging (`MAIN_ON == 0`); holding `MENU` at power-on bypasses all mods cleanly. |
| `card_root/NKNBKP.TXT` | One-shot full NOR (128 MB) + physical/logical NAND backup trigger (`SCOPE=ALL`). Auto-renames to `NKNBKP.DON` on success. |
| `card_root/NKNREC.TXT` | One-shot `ML_STUB.BIN` installer manifest with SHA-256 verification. Runs only after full backup succeeds; auto-renames to `NKNREC.DON`. |
| `card_root/NKNMOD.BIN` | Runtime extension loaded from card root (`build 261215E`). Toggled in shooting mode via `DISP + i`. |
| `card_root/NKNPROBE.BIN` | On-demand CMOS/MMIO probe overlay (launched from `Debug` tab). |
| `card_root/NKNACM.BIN` | On-demand USB CDC-ACM debug console overlay (launched from `Debug` tab). |
| `windows/z8-card-tool.exe` | Standalone Windows x64 GUI for lossless `GPT <-> MBR` conversion and MBR partition 1 `0x80` active boot-flag toggling. Zero external DLLs; hides Windows OS drives. |
| `optional_uninstall/NKNREC.TXT` | Optional `ACTION=UNINSTALL_STUB` trigger to restore SNOR back to 100% factory stock. |

## Features (`build 261215E`)

Press **`DISP + i`** in normal shooting mode to toggle the 7-tab on-screen overlay (`LEFT`/`RIGHT` switch tabs, `UP`/`DOWN` select rows, `OK` opens pickers or executes actions). Hold **`MENU`** while powering on for one-shot stock bypass, or use **`Debug -> Disarm (Stock Mode)`** for persistent stock boot until re-armed via `DISP + i`.

| OSD Tab | Capabilities |
|---|---|
| **Still** | **RAW Pre-Release** (`Off / 4 / 8 / 12 / 14 / 16 fr` HE/HE* RAW pre-capture with electronic shutter speaker muted), **NEF Preview Quality & Size** (`Fix 128 KB`, `Fix 1.2 MB`, `1080p`, `Max Q100` with automatic playback zoom dimension fix), **10-bit SDR HEIF**, **HE RAW bitrate override (`bpp`)**, custom **Shutter Sound WAV** (`\NKNWAV\`). |
| **Video** | **Video Log Curve** (12 built-in cinema Log curves — RED Log3G10, DaVinci DWG/DI, ARRI LogC3 & LogC4, Sony S-Log3 S-Gamut3 & S-Gamut3.Cine, Canon Log 2 & 3, Panasonic V-Log, Blackmagic Film Gen5, DJI D-Log & D-Log2 — plus user 2,048 B `.ZLG` files from `\NKNLOG\`), **N-RAW bitrate override**, **ProRes 422 quality tier**, **H.265 bitrate**, **Portrait Auto-Rotate**, experimental **3:2 Open Gate** & **Anamorphic Desqueeze** (`1.33x / 1.5x / 1.8x / 2.0x`). |
| **Focus** | **Focus Guide** (manual focus rangefinder with configurable activation trigger and direction), **MF Subject Detect**, **Focal Length & Magnification HUD**, hardware **LiveView Sharpen**, **Focus Edge Overlay**, **LiveView Status Bar**. |
| **Exposure** | **Auto Exposure (RAW / ETTR)** with configurable **Highlight Ceiling** offset and exposure-shift lock, **Flash Mode / FEC / e3 Background Scope**, **Auto-ISO Min Shutter** trim. |
| **LUT** | Hardware **Picture Control LUT** browser loading 1,024 B `.ZLT` files from `A:\NKNLUT\` or `B:\NKNLUT\`, target slot assignment, and live refresh. |
| **Sensor** | **DX Lens Full-Frame** unlock (`DX -> FX`), **Dual-Gain ISO Point** crossover override, **Black-Level Hole Fix**, **Dual-Gain Alt Shoot**, **Readout Speed Trim** with **ADC Ramp Sync** and auto-reverting **Sensor Link Guard**. |
| **Debug** | **USB Data Mode / Link Speed**, **PTP Debug Access**, **Save Diagnostic Log**, **Dump Memory to Card**, on-demand **CMOS Probe** & **USB-ACM Console** overlays, **Disarm (Stock Mode)**, **Safe Exit (Restore All)**. |

## How to Install

### Prerequisites

1. Verify your camera is a **Nikon Z 8** running **official firmware `C:3.12`** (check Setup Menu -> Firmware Version).
2. Use a **native CFexpress Type B card** (exFAT or FAT32, NOT a CFe-2230 adapter) with at least **500 MB free space** for the mandatory full NOR + NAND backup.
3. Charge battery to **>= 50%** and do not pull the card or battery while the card-access LED is active.

### Step-by-Step Flashing

1. **Copy card files**: Extract the Pre-Release zip and drag **all 7 files** inside `card_root/` directly onto the root of your CFexpress card.
2. **Enable MBR `0x80` on Windows**: Close any File Explorer windows open on the card, then run `windows\z8-card-tool.exe` (accept the Administrator UAC prompt):
   - Select your CFexpress card from the removable-disk dropdown.
   - If the card is **GPT**, click **`1. GPT -> MBR + Set 0x80 (Enable SAPP)`** (lossless; all files stay intact).
   - If the card is already **Pure MBR** with flag `0x00`, click **`2. Set 0x80 Flag (MBR Only)`**.
3. **Boot headless SAPP**: Eject the card safely, insert into **Z 8 CFexpress Slot 1**, hold **`ISO + AF-ON + Shutter Full`** for ~2 seconds while switching power **ON**, and release once the card-access LED blinks (`1 blink + 2 blinks`). The screen stays dark throughout.
4. **Wait for backup + patch (~2.5–4 min, measured ~174 s on Z 8 CFexpress)**:
   - SAPP streams full **128 MB `NOR_FULL.BIN`**, **`NAND_PHY.BIN`**, and **`NAND_LOG.BIN`** into `NKNDUMP\DUMP0001\`.
   - Only after backup finishes with zero errors does SAPP run a 4 KiB canary check at `0x1C0000`, write `ML_STUB.BIN` into Cave #0 (`0x196000`), and patch the single call word at `0xD6AFB8`.
   - On completion, SAPP renames `NKNBKP.TXT`, `NKNREC.TXT`, and `SAPPLED.BIN` to `*.DON`, writes `NKNINST.LOG`, blinks **3 slow pulses**, and triggers a clean PG12 reboot directly into stock Z 8 + `NKNMOD.BIN`.
5. **Save your backup (and optionally restore card partition table)**:
   - Insert the card back into Windows and **copy `NKNDUMP\DUMP0001\` to permanent PC storage** (this is your unbrick golden backup).
   - *(Optional)* Run `windows\z8-card-tool.exe` and click **`3. Clear 0x80 Flag (Normal Boot)`** or **`4. MBR -> GPT (Restore Stock GPT)`** (both lossless; `SAPPLED.BIN` is already auto-parked as `SAPPLED.DON`, so normal boot works either way).
6. **Verify**: Insert the card into Z 8, power on normally, and press **`DISP + i`** to open the NKNMOD OSD.

### Headless SAPP LED Status Reference

| Card-Access LED Pattern | Meaning |
|---|---|
| 1 quick blink + 2 quick blinks | SAPP booted; starting card backup pipeline in ~2 s |
| Steady toggling (~2.5–4 min) | Backing up full `NOR_FULL.BIN` (~37 s) + `NAND_PHY.BIN` (~2 min) + `NAND_LOG.BIN` (~13 s) |
| Solid ON (~1 s) | Backup succeeded; running 4 KiB canary check and patching `ML_STUB.BIN` |
| 3 slow blinks, then reboot | All succeeded; triggers disarmed (`*.DON`) and clean PG12 reboot into Z 8 |
| 6 rapid blinks × 3 bursts, then OFF | **Backup failed — SNOR untouched**, card safely powered down (no reboot loop). Safe to power off / pull battery and check `NKNINST.LOG` on card root (most common cause: < 500 MB free space) |
| 4 rapid blinks × 3 bursts, then OFF | **Patch verification failed** (backup preserved in `NKNDUMP\`), card safely powered down (no reboot loop). Safe to power off / pull battery and check `NKNINST.LOG` (confirm camera runs official Z 8 `C:3.12`) |
| Endless steady ~4.5 Hz fast blink | **Nikon stock BootFW error** before entering `SAPPLED.BIN` (SNOR untouched). Safe to pull battery; check card type (no CFe-2230 adapter), single slot, MBR+`0x80`, filesystem, or re-copy `SAPPLED.BIN` |

### Reverting SNOR to 100% Factory Stock

1. Rename `SAPPLED.DON` back to `SAPPLED.BIN` (or copy `SAPPLED.BIN` from `card_root/`).
2. Copy `optional_uninstall\NKNREC.TXT` (`ACTION=UNINSTALL_STUB`) to the card root (ensure `NKNBKP.TXT` is not present).
3. Enable MBR `0x80` with `z8-card-tool.exe`, insert card, hold **`ISO + AF-ON + Shutter Full`** at power-on, and wait for 3 slow blinks. SNOR hook `0xD6AFB8` and Cave #0 `0x196000` return to factory bytes.

## Self-Dump & Bug Reporting

When reporting a crash, hang, playback glitch, or feature bug, capture an on-camera forensic dump right when the issue occurs:

1. Press **`DISP + i`** to open the OSD (or if a feature just misbehaved, open OSD immediately before powering off).
2. Switch to the **`Debug`** tab (`RIGHT` arrow) and select **`Dump Memory to Card`**.
3. Choose **`Core RAM+ROM (~398 MB)`** (the full ~300–400 MB diagnostic snapshot covering RTOS RAM, Core 3 Linux, Stage-4 code/RODATA, Sub-Proc/DSP RAM, runtime heap, live context, and logs), or **`Quick Live Debug (<1 MB)`** for minor menu/UI issues.
4. Wait ~3–5 seconds until the OSD reports completion. Files are written into a fresh folder **`NKNDUMP\DUMPxxxx\`** on your card:
   - `NKNMOD.LOG` — text diagnostic summary, active hooks, and counters
   - `NKNDIAG.BIN` — 128 KiB structured telemetry & event ring buffer
   - `NKCR.BIN` — crash/exception capture (present if an abort occurred)
   - `LIVE_CTX.BIN` + memory region `.BIN` files (`RAM.BIN`, `SZHEAP.BIN`, `SUBP.BIN`, `S4.BIN`, etc.)

### Opening a GitHub Issue

Open a report on the [Issues tab](https://github.com/A2Sumie/NijiN.nknmod/issues) including:
- Exact build ID shown in the OSD header (e.g. `261215E`), lens / adapter attached, and camera shooting mode.
- Step-by-step reproduction notes and which NKNMOD options were enabled.
- Attach **`NKNMOD.LOG`**, **`NKNDIAG.BIN`**, **`NKCR.BIN`** (if present), and **`NKNINST.LOG`** (for SAPP installation issues).

> [!IMPORTANT]
> **Do NOT upload raw Nikon firmware / ROM / SNOR calibration dumps** (`NOR_FULL.BIN`, `S4.BIN`, `S4RO.BIN`, `LDR.BIN`, `SNORUSR.BIN`, `OCROM.BIN`) publicly on GitHub Issues — they contain copyrighted Nikon firmware and camera-specific serial/calibration data. Keep the full `Core RAM+ROM (~398 MB)` folder locally and share only non-ROM diagnostic files unless a maintainer requests specific non-ROM RAM slices privately.

## Related NijiN Projects

- [`NijiN.LiteBurstSuite`](https://github.com/A2Sumie/NijiN.LiteBurstSuite) — Deterministic multi-frame RAW & RGB imaging suite (Metal / Vulkan / SIMD)
- [`NijiN.WaveletRawDec`](https://github.com/A2Sumie/NijiN.WaveletRawDec) — Clean-room C++20/C99 decoder for Nikon TicoRAW (`.NEV`/`.NEF` HE/HE\*) & Sony ARW6
- [`NijiN.converters`](https://github.com/A2Sumie/NijiN.converters) — Firmware releases & Android `ConvMan` for BORYOZA Sony E-to-Nikon Z adapters
- [`NijiN.z8-qemu`](https://github.com/A2Sumie/NijiN.z8-qemu) — QEMU 11.1.1 Nikon Z 8 emulation workbench & dynamic verification harness

## License

Licensed under the [Apache License 2.0](LICENSE).  
**Source Code coming soon...** *(Check [LICENSE](LICENSE) (Apache-2.0) and feel free to RE)*
