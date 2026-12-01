# lumix-upd-toolkit

**Universal, zero-dependency reverse-engineering & modding toolkit for Panasonic Lumix & Leica (rebadged Venus Engine) `UPD` camera firmwares (MN103S / AM33).**

<p align="center">
  <img src="https://img.shields.io/badge/Verified_Models-42-2563EB?style=for-the-badge" alt="42 Verified Models" />
  <img src="https://img.shields.io/badge/Decompiled_C_Functions-380K%2B-059669?style=for-the-badge" alt="380K+ Functions" />
  <img src="https://img.shields.io/badge/Avg_Clean_Decompilation-99.91%25-10B981?style=for-the-badge" alt="99.91% Clean" />
  <img src="https://img.shields.io/badge/Partial_encMode%3D3-3_Models-D97706?style=for-the-badge" alt="3 Partial encMode=3" />
</p>

| Verified Cameras | Decompiled C Functions | Avg. Clean Rate | Generations Cracked |
| :---: | :---: | :---: | :---: |
| **42** *(39 Lumix + 3 Leica)* | **380,000+** *(Ghidra 12.2 MN103S)* | **99.91%** | `encMode=1` (MT19937) · `encMode=2` (AES-128-CBC) · Raw 34B M4/3 |

<p align="center">
  <a href="#verified-camera-compatibility-42-models">Compatibility</a> ·
  <a href="#partial-support--newer-encmode--3--hashmode--3-containers-read-only-no-cfw">Partial <code>encMode=3</code></a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#how-panasonic-upd-mode-2-works">Crypto Specs</a>
</p>

This repository gives camera owners, researchers, and tinkerers the tools to **inspect, decrypt, unpack, analyze, modify, repack, and re-sign** their own Panasonic Lumix firmware `.bin` files — including models that were never supported by PTool.

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.bin` update file downloaded from Panasonic's support site.

---

## Verified Camera Compatibility (42 Models)

<details open>
<summary><strong>Micro Four Thirds — M4/3 (9 models: <code>encMode=2</code> AES-128-CBC &amp; Raw 34-byte Framed)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DMC-GH2** *(M4/3 `encMode=2`)* | Venus Engine FHD (MN103S) | `GH2__V11.bin`, `GH2__V12.bin` | 2 | `0x40000000` | **100% Bit-for-Bit (AES-128-CBC)** | [lumix-gh2-firmware-tools](https://github.com/iampaulc/lumix-gh2-firmware-tools) |
| **DMC-GF2** *(M4/3 `encMode=2`)* | Venus Engine FHD (MN103S) | `GF2__V11.bin` | 2 | `0x40000000` | **100% Bit-for-Bit (AES-128-CBC)** | [lumix-gf2-firmware-tools](https://github.com/iampaulc/lumix-gf2-firmware-tools) |
| **DMC-GF3** *(M4/3 `encMode=2`)* | Venus Engine FHD (MN103S) | `GF3__V12.bin` | 2 | `0x40000000` | **100% Bit-for-Bit (AES-128-CBC)** | [lumix-gf3-firmware-tools](https://github.com/iampaulc/lumix-gf3-firmware-tools) |
| **DMC-G3** *(M4/3 `encMode=2`)* | Venus Engine FHD (MN103S) | `G3___V12.bin` | 2 | `0x40000000` | **100% Bit-for-Bit (AES-128-CBC)** | [lumix-g3-firmware-tools](https://github.com/iampaulc/lumix-g3-firmware-tools) |
| **DMC-GX1** *(M4/3 `encMode=2`)* | Venus Engine FHD (MN103S) | `GX1__V11.bin` | 2 | `0x40000000` | **100% Bit-for-Bit (AES-128-CBC)** | [lumix-gx1-firmware-tools](https://github.com/iampaulc/lumix-gx1-firmware-tools) |
| **DMC-G1** *(M4/3 Raw Plaintext)* | Venus Engine HD (MN103S) | `G1___150.bin` | 1 | `0x40000000` | **Plaintext (34-byte framed)** | [lumix-g1-firmware-tools](https://github.com/iampaulc/lumix-g1-firmware-tools) |
| **DMC-G2** *(M4/3 Raw Plaintext)* | Venus Engine HD II (MN103S) | `G2___V11.bin` | 1 | `0x40000000` | **Plaintext (34-byte framed)** | [lumix-g2-firmware-tools](https://github.com/iampaulc/lumix-g2-firmware-tools) |
| **DMC-GF1** *(M4/3 Raw Plaintext)* | Venus Engine HD (MN103S) | `GF1__122.bin` | 1 | `0x40000000` | **Plaintext (34-byte framed)** | [lumix-gf1-firmware-tools](https://github.com/iampaulc/lumix-gf1-firmware-tools) |
| **DMC-GH1** *(M4/3 Raw Plaintext)* | Venus Engine HD (MN103S) | `GH1__132.bin` | 1 | `0x40000000` | **Plaintext (34-byte framed)** | [lumix-gh1-firmware-tools](https://github.com/iampaulc/lumix-gh1-firmware-tools) |

</details>

<details>
<summary><strong>Travel Zoom — TZ / ZS Series (5 models: <code>encMode=1</code> MT19937)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DMC-TZ6 / DMC-ZS1** | Venus Engine IV (MN103S) | `TZ6__120.bin`, `TZ6__130.bin` | 10 | `0x77900000` | **100% Bit-for-Bit + Real Hardware Flash** | [lumix-tz6-firmware-tools](https://github.com/iampaulc/lumix-tz6-firmware-tools) |
| **DMC-TZ7 / DMC-ZS3** | Venus Engine HD (MN103S) | `TZ7__130.bin` | 13 | `0x77900000` | **100% Bit-for-Bit** | [lumix-tz7-firmware-tools](https://github.com/iampaulc/lumix-tz7-firmware-tools) |
| **DMC-TZ8 / DMC-ZS5** | Venus Engine HD II (MN103S) | `TZ8__V11.bin` | 15 | `0x77900000` | **100% Bit-for-Bit** | [lumix-tz8-firmware-tools](https://github.com/iampaulc/lumix-tz8-firmware-tools) |
| **DMC-TZ10 / DMC-ZS7** | Venus Engine HD II (MN103S) | `TZ10_V12.bin` | 16 | `0x77880000` | **100% Bit-for-Bit** | [lumix-tz10-firmware-tools](https://github.com/iampaulc/lumix-tz10-firmware-tools) |
| **DMC-TZ20 / DMC-ZS10** | Venus Engine FHD (MN103S) | `TZ20_V12.bin` | 17 | `0x7b600000` | **100% Bit-for-Bit** | [lumix-tz20-firmware-tools](https://github.com/iampaulc/lumix-tz20-firmware-tools) |

</details>

<details>
<summary><strong>Enthusiast &amp; Bridge — LX / FZ Series (4 models: <code>encMode=1</code> MT19937)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DMC-LX3** | Venus Engine IV (MN103S) | `LX3__220.bin` | 8 | `0x77be0000` | **100% Bit-for-Bit** | [lumix-lx3-firmware-tools](https://github.com/iampaulc/lumix-lx3-firmware-tools) |
| **DMC-LX5** | Venus Engine FHD (MN103S) | `LX5__V20.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-lx5-firmware-tools](https://github.com/iampaulc/lumix-lx5-firmware-tools) |
| **DMC-FZ45 / DMC-FZ40** | Venus Engine HD II (MN103S) | `FZ45_V11.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-fz45-firmware-tools](https://github.com/iampaulc/lumix-fz45-firmware-tools) |
| **DMC-FZ100** | Venus Engine FHD (MN103S) | `FZ100V13.bin` | 15 | `0x7b800000` | **100% Bit-for-Bit** | [lumix-fz100-firmware-tools](https://github.com/iampaulc/lumix-fz100-firmware-tools) |

</details>

<details>
<summary><strong>Rugged — FT / TS Series (3 models: <code>encMode=1</code> MT19937)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DMC-FT1 / DMC-TS1** | Venus Engine HD (MN103S) | `FT1__120.bin` | 13 | `0x77900000` | **100% Bit-for-Bit** | [lumix-ft1-firmware-tools](https://github.com/iampaulc/lumix-ft1-firmware-tools) |
| **DMC-FT2 / DMC-TS2** | Venus Engine HD II (MN103S) | `FT2__V11.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-ft2-firmware-tools](https://github.com/iampaulc/lumix-ft2-firmware-tools) |
| **DMC-FT3 / DMC-TS3** | Venus Engine FHD (MN103S) | `FT3__V12.bin` | 17 | `0x7b700000` | **100% Bit-for-Bit** | [lumix-ft3-firmware-tools](https://github.com/iampaulc/lumix-ft3-firmware-tools) |

</details>

<details>
<summary><strong>Compact — FS / FX / FH / FP / LS / S / ZX Series (18 models: <code>encMode=1</code> MT19937)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DMC-FS7** | Venus Engine IV (MN103S) | `FS7__110.bin` | 11 | `0x55be0000` | **100% Bit-for-Bit** | [lumix-fs7-firmware-tools](https://github.com/iampaulc/lumix-fs7-firmware-tools) |
| **DMC-FS15** | Venus Engine IV (MN103S) | `FS15_130.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs15-firmware-tools](https://github.com/iampaulc/lumix-fs15-firmware-tools) |
| **DMC-FS25** | Venus Engine IV (MN103S) | `FS25_110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs25-firmware-tools](https://github.com/iampaulc/lumix-fs25-firmware-tools) |
| **DMC-FX40 / DMC-FX48** | Venus Engine V (MN103S) | `FX40_110.bin` | 13 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fx40-firmware-tools](https://github.com/iampaulc/lumix-fx40-firmware-tools) |
| **DMC-FX550 / DMC-FX580** | Venus Engine V (MN103S) | `FX550110.bin` | 13 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fx550-firmware-tools](https://github.com/iampaulc/lumix-fx550-firmware-tools) |
| **DMC-ZX3 / DMC-ZR3** | Venus Engine HD II (MN103S) | `ZX3__V11.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-zx3-firmware-tools](https://github.com/iampaulc/lumix-zx3-firmware-tools) |
| **DMC-FH22 / DMC-FS33** | Venus Engine IV (MN103S) | `FH22_V12.bin` | 12 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fh22-firmware-tools](https://github.com/iampaulc/lumix-fh22-firmware-tools) |
| **DMC-FP1** | Venus Engine IV (MN103S) | `FP1__V11.bin` | 12 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fp1-firmware-tools](https://github.com/iampaulc/lumix-fp1-firmware-tools) |
| **DMC-FP2** | Venus Engine IV (MN103S) | `FP2__V11.bin` | 12 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fp2-firmware-tools](https://github.com/iampaulc/lumix-fp2-firmware-tools) |
| **DMC-FP3** | Venus Engine IV (MN103S) | `FP3__V13.bin` | 12 | `0x77900000` | **100% Bit-for-Bit** | [lumix-fp3-firmware-tools](https://github.com/iampaulc/lumix-fp3-firmware-tools) |
| **DMC-FS4** | Venus Engine IV (MN103S) | `FS4__110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs4-firmware-tools](https://github.com/iampaulc/lumix-fs4-firmware-tools) |
| **DMC-FS6** | Venus Engine IV (MN103S) | `FS6__110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs6-firmware-tools](https://github.com/iampaulc/lumix-fs6-firmware-tools) |
| **DMC-FS42** | Venus Engine IV (MN103S) | `FS42_110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs42-firmware-tools](https://github.com/iampaulc/lumix-fs42-firmware-tools) |
| **DMC-FS62** | Venus Engine IV (MN103S) | `FS62_110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-fs62-firmware-tools](https://github.com/iampaulc/lumix-fs62-firmware-tools) |
| **DMC-FX70** | Venus Engine HD II (MN103S) | `FX70_V11.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-fx70-firmware-tools](https://github.com/iampaulc/lumix-fx70-firmware-tools) |
| **DMC-FX700** | Venus Engine FHD (MN103S) | `FX700V11.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-fx700-firmware-tools](https://github.com/iampaulc/lumix-fx700-firmware-tools) |
| **DMC-LS85** | Venus Engine IV (MN103S) | `LS85_110.bin` | 11 | `0x75be0000` | **100% Bit-for-Bit** | [lumix-ls85-firmware-tools](https://github.com/iampaulc/lumix-ls85-firmware-tools) |
| **DMC-S1 / DMC-S3** | Venus Engine VI (MN103S) | `S1___V11.bin` | 12 | `0x77900000` | **100% Bit-for-Bit** | [lumix-s1-firmware-tools](https://github.com/iampaulc/lumix-s1-firmware-tools) |

</details>

<details>
<summary><strong>Leica — Rebadged Venus Engine (3 models: <code>encMode=1</code> MT19937)</strong></summary>

| Model | SoC / CPU | Firmware Tested | Partitions | SDRAM VMA (auto) | Roundtrip SHA-256 | Companion Repo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Leica D-Lux 4** *(LX3)* | Venus Engine IV (MN103S) | `DLX4_220.bin` | 8 | `0x77be0000` | **100% Bit-for-Bit** | [lumix-dlux4-firmware-tools](https://github.com/iampaulc/lumix-dlux4-firmware-tools) |
| **Leica D-Lux 5** *(LX5)* | Venus Engine FHD (MN103S) | `DL5__V20.bin` | 15 | `0x77880000` | **100% Bit-for-Bit** | [lumix-dlux5-firmware-tools](https://github.com/iampaulc/lumix-dlux5-firmware-tools) |
| **Leica V-Lux 20** *(TZ10)* | Venus Engine HD II (MN103S) | `VL20_V20.bin` | 16 | `0x77880000` | **100% Bit-for-Bit** | [lumix-vlux20-firmware-tools](https://github.com/iampaulc/lumix-vlux20-firmware-tools) |

</details>

Any other 2008–2012 Panasonic Lumix or rebadged Leica camera using **`UPD\0`** containers with `encMode = 1` and `hashMode = 2` (e.g. `FZ38`, `FZ47/48`, `FZ150`, `V-Lux 2/3/30`, etc.) is a prime candidate. Pull requests adding newly tested models to the tables above are welcome!

### Partial Support — Newer `encMode = 3 / hashMode = 3` Containers (Read-Only, NO CFW)

> [!WARNING]
> **Partial progress only — Custom Firmware (CFW) / flashing is NOT possible on `encMode = 3` models.**
> `lumix_fw_tool.mjs` (`info` and `unpack`) verifies the outer CRC-32 and parses/extracts the unencrypted `encMode = 3` container header (`"panasonic"` @ `0x200`, 64-byte ECDSA P-256 signature @ `0x220`, inner `UPD\0` @ `0x2A0`, and 92-byte partition entries @ `0x2EC` containing each partition's plaintext `SHA-256` and 16-byte `IV`).
> However, all code partitions (`flg = 3`, e.g. `boot`, `loader1..3`, `program`, `postboot1..5`, `osdover`, `osddata`) remain **individually encrypted** and the container is protected by an **ECDSA P-256 digital signature**, so modifying, repacking, or flashing custom firmware is **not supported**.

| Model | Firmware Tested | Format | Partitions | Support Level |
| :--- | :--- | :--- | :--- | :--- |
| **DMC-LF1** | `LF1__V12.bin` | `encMode=3 / hashMode=3` | 24 (8 plain/sparse, 16 encrypted) | **Partial (Read-only `info`/`unpack` — NO CFW)** |
| **DMC-ZS60 / DMC-TZ80 / TZ81 / TZ82** | `ZS60_V12.bin` | `encMode=3 / hashMode=3` | 22 (4 plain/sparse, 18 encrypted) | **Partial (Read-only `info`/`unpack` — NO CFW)** |
| **DMC-SZ9** | `SZ9__V13.bin` | `encMode=3 / hashMode=3` | 26 (5 plain/sparse, 21 encrypted) | **Partial (Read-only `info`/`unpack` — NO CFW)** |

*(Other 2013+ Lumix models in the same `encMode = 3` generation — such as **GM1, GM5, GX7, GH3, GH4, LX100, TZ60/ZS40, TZ70/ZS50**, etc. — are expected to share this container layout.)*

#### Help Unlock `encMode = 3` (Hardware / Bootloader Dump Needed)
Unlike `encMode = 1` and `encMode = 2`, the `.bin` update files alone do not expose the per-partition decryption keys, and the ECDSA P-256 signature blocks unauthenticated flashes. If you own an `encMode = 3` camera (or a donor/parts board) and have experience with hardware dumping:
- **What helps**: a raw **SPI NOR flash / NAND / bootloader dump** (e.g. via an SOIC-8 clip + **CH341A** / Raspberry Pi SPI programmer, or UART/JTAG service pads) from a 2013+ Lumix body.
- **How to contribute**: open a GitHub Issue or PR with your camera model, hardware setup, and dump details so we can reverse-engineer the bootloader key schedule together.

---

## How Panasonic `UPD` Mode 2 Works

Panasonic's `UPD` container (`0x000..0x1FF` plaintext outer header, `0x200..EOF` encrypted payload) uses a custom stream cipher built on **Mersenne Twister (`MT19937`)** with a **plaintext-parity index skip**:

1. **PRNG Initialization**: Standard `MT19937` (`N=624`, `M=397`, `MATRIX_A=0x9908B0DF`) seeded via `init_by_array()` with a 16-byte Little-Endian key (`0c9ef8efe6cd114f1f441e3e6735c285`).
2. **Stream Cipher** (for each 32-bit Little-Endian word $P_i$ from `payloadOffset` to EOF):
   $$C_i = P_i \oplus \text{temper}(W_{\text{idx}})$$
   $$\text{idx} \leftarrow \text{idx} + 1 + (\text{popcount}_{32}(P_i) \bmod 2)$$
   *Even bit-count plaintext words advance `idx` by `+1`; odd bit-count words skip an extra MT19937 word (`+2`).*
3. **Integrity Check**: Bytes `0x040..0x04F` of the outer header store `MD5(Plaintext[payloadOffset .. payloadOffset + payloadLength])`.
4. **Update Acceptance Gate (`buildRev`)**: Bytes `0x01C..0x01D` (mirrored at `payloadOffset + 0x10` and `program + 0x802`) store a monotonic 16-bit **build revision counter** (e.g. `0x0049` on TZ6 v1.20 → `0x004B` on v1.30). The camera's updater checks `newRev > currentRev` before prompting for an update; `encrypt --version X.YY` now bumps this counter automatically (or you can set an explicit value via `--rev 0x004C`).
5. **Hardware OSD CLUT Palette (`eep_fix` Mirror & Signed YCbCr)**: On Venus Engine IV (verified on DMC-TZ6), OSD CLUT palettes at `program + 0xF600` are **mirrored in `06_eep_fix.bin` (`+0x4600`)**, which overwrites `0x7790B000..0x7790FFFF` at boot — so palette mods must patch both partitions. Each 16-bit LE entry encodes `(Y << 8) | (Cb4 << 4) | Cr4` where `Cb4` and `Cr4` are **signed 4-bit two's complement** (`0x0 = 0`, `0x1..0x7 = +16..+112`, `0x8..0xF = -128..-16`).

---

## Quick Start

Requires **[Node.js](https://nodejs.org/) v18+** (zero `npm install` needed).

```bash
# 1. Inspect header metadata (model, version, encMode, hashMode, MD5, entropy)
node lumix_fw_tool.mjs info FIRMWARE.bin

# 2. Decrypt & verify MD5 integrity
node lumix_fw_tool.mjs decrypt FIRMWARE.bin FIRMWARE_DECRYPTED.bin

# 3. Instant X-ray scan (SDRAM VMA, code cave, service files, RAW/AVCHD, OSD battery lockout)
node lumix_fw_tool.mjs scan FIRMWARE_DECRYPTED.bin

# 4. Unpack all internal partitions + partitions.json manifest
node lumix_fw_tool.mjs unpack FIRMWARE_DECRYPTED.bin ./decrypted_partitions

# 5. Repack edited partitions back into a decrypted firmware image
node lumix_fw_tool.mjs repack FIRMWARE_DECRYPTED.bin ./decrypted_partitions FIRMWARE_MOD_DEC.bin

# 6. Re-encrypt & re-sign (recalculates MD5 @0x040, updates BCD version & bumps buildRev)
node lumix_fw_tool.mjs encrypt FIRMWARE_MOD_DEC.bin FIRMWARE_CUSTOM.bin --version 1.40
# Optional explicit build revision override:
# node lumix_fw_tool.mjs encrypt FIRMWARE_MOD_DEC.bin FIRMWARE_CUSTOM.bin --version 1.40 --rev 0x004c

# 7. Wrap 01_program.bin as an ELF32 EM_MN10300 for Ghidra (auto-detects SDRAM load address)
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin program.elf auto
```

### Custom Key Override
If a Lumix model uses a different 16-byte MT19937 seed, pass `--key <32-hex-chars>` to `decrypt` or `encrypt`:
```bash
node lumix_fw_tool.mjs decrypt MODEL.bin MODEL_DEC.bin --key 0c9ef8efe6cd114f1f441e3e6735c285
```

---

## Full Ghidra 12.x Decompilation Workflow (MN103S / AM33)

1. Install **Ghidra 12.x** with the **GhidraMn10300** processor module (`mn10300:LE:32:default`).
2. Wrap `01_program.bin` using `wrap-elf ... auto`.
3. Import into Ghidra GUI or run headless with the bundled `ghidra_scripts/ExportAllC.java` to export every function to plain C:
   ```bash
   analyzeHeadless ./ghidra_project fw_proj \
     -import program.elf \
     -processor "mn10300:LE:32:default" \
     -scriptPath ./ghidra_scripts \
     -postScript ExportAllC.java ./decompiled program_all.c -overwrite
   ```

---

## Disclaimer & Safety Warning

- **Use at your own risk.** Flashing modified firmware to a camera can permanently brick it if `00_boot.bin` or critical startup code is damaged. Never modify `00_boot.bin`, always test roundtrip SHA-256 first, and always flash with a fully charged battery.
- This project is an independent, clean-room reverse-engineering toolkit for research, interoperability, and hardware ownership. It is not affiliated with or endorsed by Panasonic Corporation.
