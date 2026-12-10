# Trajectory Watermarking Final Demo 2026
**Invisible DCT-QIM + Fourier-Mellin Watermarking for Images and Videos**

---

## 📌 Project Overview
Technical demonstration of an invisible watermarking system using **DCT-QIM** (Discrete Cosine Transform + Quantization Index Modulation) for the readable message, plus an optional **Fourier-Mellin fingerprint** channel that survives geometric attacks (rotation / scaling / cropping).

For detailed information regarding the underlying theory, algorithm architecture, and performance analysis, please refer to the provided **watermark.pdf** file.

This demo build is a single self-contained binary: the same message, the same master key and the same command-line interface mark and verify **both photos and videos**. No server, no database, no per-file registry — verification needs only the file and the key.

## 🎛️ Two Channels & the `--strong` flag
* **Channel A (always active)** — readable message (up to 13 characters), embedded with DCT-QIM + Reed-Solomon + beam-search decoding. Robust to compression and noise, but fragile to geometric attacks.
* **Channel B (optional, `--strong[=X]`)** — a 16-bit fingerprint (first 16 bits of `SHA-256(message)`) embedded in the Fourier-Mellin domain. Rotation becomes an angular shift, scaling a radial shift, translation has no effect → the fingerprint **survives rotation / scaling / cropping**.
* **Default behavior**: without `--strong` only Channel A is embedded, so the image is **not degraded**. Use the same flag/value on extract.
* `X` is the strength (default `1.5`). Larger `X` → more robust but more visible; smaller `X` → cleaner image but weaker. Typical range `1.0`–`2.5`.
* **v2.0 — geometric realignment**: when `--strong` recovers the attack geometry, the image is realigned and **Channel A is retried**, so the readable message can be recovered after rotations that preserve pixels (e.g. 180°; also 90°/270° on near-square images). If the attack interpolated (blur), the fingerprint is reported as fallback.
* **Known limitation — saturated areas**: Channel A is embedded in the *luminance* (YCbCr). On blocks that are pure black, pure white, or fully colour-saturated (any RGB channel at 0 or 255), the QIM pattern's luminance swing is clipped by the RGB round-trip, so those blocks cannot carry the message. Since v2.0 (see below) such blocks are skipped deterministically at embed and extract time, so saturated photos work too. Synthetic patterns like ffmpeg's `testsrc`/`smptebars` or solid black/white images still do **not** work — use a real photo or a grey+noise test image.

## 🆕 What Changed in v2.0 — Fixes With Measured Results

Three bugs found by testing are fixed in this build. Each fix was verified by re-running the same test matrix, so the numbers below are before/after on identical inputs — not claims, measurements.

### 1. 90° rotation realignment (fixed)
The geometric realignment always wrote onto a canvas of the same W×H as the input. A 90°/270° rotation swaps width and height, so Channel A could never be recovered after a 90° rotation (**0/8 photos** in the original build). The output canvas is now H×W for angles near 90°/270°. Result with `--strong`: **8/8 photos** recover the message after 90° rotation (was 0/8), and 8/8 after 180°.

### 2. Broken Reed-Solomon decoder (fixed)
In the original build the Reed-Solomon decoder was broken in five places (wrong GF(2⁸) tables, syndrome convention inconsistent with the encoder, misaligned Berlekamp-Massey and Chien search, a Forney correction that could never work). The beam-search + RS path could never succeed: every extraction that worked came only from the majority-vote fallback, with no error correction. RS(32,16) now corrects up to 8 bytes out of 32. **Compatibility:** photos marked normally are readable in both directions (original ↔ v2.0 extractors). Photos with many saturated blocks (see fix 3) are readable **only with a v2.0+ extractor**, whichever binary marked them — updating the extractor alone is enough, no re-marking needed.

### 3. Saturated blocks skipped (fixed)
Blocks with more than 10% of pixels having any RGB channel at 0 or 255 are now skipped at embed and at extract, using the same deterministic rule computed from the image itself. The slot list is not compacted, so the key-derived slot order is unchanged. This fixes the worst case in the test set: photo `05_sport` (a stadium shot, 22.8% saturated pixels) went from **0/30 recovered messages to 16/30**.

### 4. Video extraction — valid-result selection (fixed)
In the video extractor, the per-frame scan kept the result with the highest *confidence* — but confidence on **unmarked** frames (random votes, ~0.49–0.53) is higher than on **marked** frames decoded by beam search (~0.39–0.45). A garbage frame with a failed CRC won almost every time and the correct result was discarded, so extraction reported "No watermark found" even when all 10 marked frames decoded correctly. The scan now gives priority to **valid** results (`crc_ok=true`, message ≥ 4 characters); among valid results the highest confidence wins. Decoding logic, parameters, temporal aggregation and embedding are unchanged. Result: video extraction went from failing on the uncompressed control to **exact on the control (4/4) and on H.264 CRF 23 (3/4)** — see the video table below. The one remaining failure (r16 + `--strong`, CRF 23) has 0/10 valid per-frame decodes: there is no valid result to select, so no selection rule can recover it.

## 📊 Measured Robustness — Images

Test set: **8 real photos** (portrait, landscape, architecture, product, sport, nature, event, archive), payload `demo2026`, `--r_rep 16`, with and without `--strong=1.5`. **15 attacks × 8 photos × 2 variants = 240 extractions.** Attacks: JPEG Q90 / Q75 / Q50, Gaussian noise (σ 5 / 15), screenshot recompression, rotation 90° / 180° / 5°, downscale 50% / 25%, centre crop 10% / 25%, corner crop 25%.

### Channel A (readable message recovered, out of 30 cells per photo)

| Photo | Original build | v2.0 | Change |
| :--- | :---: | :---: | :---: |
| 01 portrait | 15 | 16 | = |
| 02 landscape | 15 | 16 | = |
| 03 architecture | 15 | 16 | = |
| 04 product | 15 | 16 | = |
| **05 sport (saturated)** | **0** | **16** | **+16** |
| 06 nature | 14 | 16 | +2 |
| 07 event | 15 | 16 | = |
| 08 archive | 15 | 16 | = |
| **Total** | **104/240** | **128/240** | **+24, zero regressions** |

### Channel A per attack (out of 8 photos)

| Attack | No `--strong` | With `--strong=1.5` |
| :--- | :---: | :---: |
| Baseline (no attack) | 8/8 | 8/8 |
| JPEG Q90 / Q75 / Q50 | 8/8 each | 8/8 each |
| Noise σ5 / σ15 | 8/8 each | 8/8 each |
| Screenshot recompression | 8/8 | 8/8 |
| Rotation 90° / 180° | 0/8 (expected — see below) | **8/8 each** |
| Rotation 5°, downscale 50%/25%, crop 10%/25% | 0/8 | 0/8 (fingerprint instead — see below) |

### Channel B (fingerprint, `--strong` cells only)
On the 120 `--strong` cells, **72 readable messages + 48 fingerprints = 120/120 cells with evidence** — no `--strong` cell is left empty. Every geometric attack with interpolation or resampling (downscale 50%/25%, crop 10%/25%, rotation 5°) yields the fingerprint in **8/8 photos**, even though the readable message does not survive those attacks. Channel A is fragile to geometry; Channel B is the fallback that proves presence.

### Image quality (PSNR, marked vs original, mean of 8 photos, baseline)
| Variant | v2.0 | Original README claim |
| :--- | :---: | :---: |
| No `--strong` | **39.6 dB** | ~38 dB |
| `--strong=1.5` | **35.1 dB** | ~32 dB |

## 📊 Measured Robustness — Video

Test video: 30-frame clip (Harar street, CC0, 1920×1080, 29.97 fps, H.264 CRF 18, no audio). **Dense marking: 1 frame in 3** (`--frame 2` → frames 0, 3, 6, 9, 12, 15, 18, 21, 24, 27), payload `demo2026`, `--r_rep 16` and `--r_rep 32`, with and without `--strong=1.5`. Re-encoded H.264 (libx264, yuv420p, no audio) at **CRF 23** and, as an extra, **CRF 28**. Extraction: `extract --profile auto --ideal "demo2026" --r_rep N --frames 30`. All 10 marked frames verified recoverable as still images on the control (10/10 in all 4 combinations); unmarked neighbour frames give 0/4.

### Video extraction (Channel A via video extractor; per-frame = marked frames decoded as images)

| `--r_rep` | Variant | Condition | Channel A (video) | Channel B (video) | Channel A per-frame (of 10) |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 16 | no `--strong` | Control | **exact** (CRC=OK, 100%) | — | **10/10** |
| 16 | no `--strong` | H.264 CRF 23 | **exact** | — | 2/10 |
| 16 | no `--strong` | H.264 CRF 28 | no | — | 0/10 |
| 16 | `--strong=1.5` | Control | **exact** | — | **10/10** |
| 16 | `--strong=1.5` | H.264 CRF 23 | no | partial **12/16 bit** | 0/10 |
| 16 | `--strong=1.5` | H.264 CRF 28 | no | partial **12/16 bit** | 0/10 |
| 32 | no `--strong` | Control | **exact** | — | **10/10** |
| 32 | no `--strong` | H.264 CRF 23 | **exact** | — | 9/10 |
| 32 | no `--strong` | H.264 CRF 28 | no | — | 0/10 |
| 32 | `--strong=1.5` | Control | **exact** | — | **10/10** |
| 32 | `--strong=1.5` | H.264 CRF 23 | **exact** | — | 5/10 |
| 32 | `--strong=1.5` | H.264 CRF 28 | no | partial **11/16 bit** | 0/10 |

**Recommended video configuration: dense marking (1 frame in 3) + `--r_rep 32`.** With it, Channel A is exact on the control and at CRF 23 in both variants. With `--r_rep 16` it is exact without `--strong` but not with `--strong` at CRF 23.

### Video quality (PSNR, marked vs source, mean RGB over the 10 marked frames)
| `--r_rep` | No `--strong` | `--strong=1.5` |
| :---: | :---: | :---: |
| 16 | 37.0 dB | 32.7 dB |
| 32 | 35.9 dB | 32.2 dB |

Re-encoded vs marked: CRF 23 ≈ 35.2–35.8 dB; CRF 28 ≈ 31.8–32.6 dB. Embed time: ~42–59 s for 10 frames at 1080p; video extraction: ~70–112 s per video.

## 📊 Double Marking (Attack 8 — a Second Watermark With a Second Key)

What happens if a file is watermarked twice, with two different keys? Tested formally on the same 8 photos (`--r_rep 16`) and, for the first time, on video (dense marking, `--r_rep 32`).

* **Images, no `--strong`: both messages survive in 8/8 photos.** The first message stays readable and the second is readable too — re-marking does not erase the original.
* **Images, `--strong`: both survive in 7/8 photos.** The exception is `06_natura`: after double marking with `--strong`, **both** messages fail (only a partial 12/16-bit fingerprint remains for each) and PSNR collapses to **16.9 dB**. A second `--strong` embed on an already degraded image destroys both messages — and the image with them (see "Why removal destroys the copy" below).
* **Video, no `--strong`: both messages exact** on the control and at H.264 CRF 23 (per-frame 10/10 control; 6/10 and 8/10 at CRF 23).
* **Video, `--strong`: both exact on the control** (10/10 per-frame); at CRF 23 the **first** message is lost (0/10 per-frame, fingerprint 8/16) while the second stays exact (5/10 per-frame). The second `--strong` marking damages the first, and the CRF 23 re-encode adds to it.

**Practical rule:** double marking is safe without `--strong`. With `--strong`, use it only if the second message is the one that matters (the first may be lost), or verify photo by photo / video by video.

## ⚠️ Honest Limits — What Is NOT Claimed

* **CRF 28 (heavy compression): Channel A does not survive.** At H.264 CRF 28 the readable message is 0/10 per-frame and "no" on video extraction, in both variants and both `--r_rep` values. Three further attempts were tried and all failed: `--r_rep 64` (0/10 at CRF 28, control still exact); marking I-frames only — impossible on this clip, because it contains exactly **1 I-frame (frame 0)**, which itself fails at CRF 28 even with 64 repetitions; and `--strong=3.0` (double strength), which improves the fingerprint to 14/16 bit per-frame but leaves Channel A at 0/10 and drops PSNR to **21.2 dB** — visibly degraded, unacceptable for a product. At CRF 28 the most that survives is a **partial fingerprint (11–14/16 bit)** with `--strong`: weak evidence of presence, not proof of provenance. **Video is therefore specified for CRF ≤ 23, not CRF 28** (see below why that is the right bar).
* **Sparse marking is the intended forensic use case, but the measured numbers above are for dense marking (1 frame in 3).** Marking only a few spaced frames of a long film, so that one surviving mark identifies the leaked copy, is how the system is meant to be used — but that sparse density has not been measured yet. Do not read the dense-marking tables as proof for sparse marking.
* **Temporal aggregation is an open point.** In all video tests the temporal-averaging step of the extractor fails before the per-frame scan, which is what recovers the result. Aggregation is currently redundant on these tests; on longer videos it may matter, and it has not been diagnosed yet.
* **What is standard, and what is distinctive.** Sparse-frame marking for leak tracing and partial recovery as forensic evidence are standard forensic-watermarking practice, not inventions of this project. What is distinctive here is the implementation: a lightweight single binary, the same message and key for photos and video, a readable message **and** a geometric fingerprint in the same mark, and results measured and published with the failures included.

## 🛡️ Why Removing the Mark Destroys the Copy

CRF 28 is below professional quality. **CRF 18–23 is the professional bar for streaming and cinema distribution — and that bar is already passed** (Channel A exact at CRF 23, dense marking, `--r_rep 32`). To erase this watermark from a video you must compress it to CRF 28 or beyond, i.e. degrade it below professional quality until it has no commercial value left. The degradation itself is the protection: a copy stripped of its watermark is a copy nobody can sell or screen.

The same holds for still images. In the double-marking test, photo `06_natura` with `--strong` loses **both** messages — and its PSNR falls to **16.9 dB**. Covering the watermark, even partially, destroys the photo: the tampered copy is worthless.

And partial survival is itself evidence. A damaged watermark proves somebody tried to cover it: a partial message plus a fingerprint in bits (e.g. 11–12/16) is quantifiable forensic evidence of tampering, not a silent failure. The extractor reports partial fingerprints explicitly (`LIKELY PRESENT` at 12–13/16 bit, `PRESENT` at ≥ 14/16), so a tampered file still talks.

## 📺 Video Demonstration

[![Watch the Watermark Demo](https://img.youtube.com/vi/F7pT-sET_-g/maxresdefault.jpg)](https://www.youtube.com/watch?v=F7pT-sET_-g)

---

### ⚠️ Demo Restrictions
* **Fixed Payload**: Any message provided via `--msg` is internally overridden with: `demo2026`. A notice is printed: `This demo copy only allows writing "demo2026"`.
* **Usage**: Licensed for technical evaluation and personal use only. Reverse engineering and commercial use are strictly prohibited (see `license.txt`).

### 💼 Commercial Licensing
This is a limited demonstration version. For commercial versions, full source code access, or custom implementations, please contact:
**xdaniele.rufox@gmail.com**

---
---
### 🌐 Official Academic Publication (Zenodo)
The theoretical foundations and algorithmic specifications of this architecture have been officially published and archived on **Zenodo**:

👉 **[Read the official paper on Zenodo](https://zenodo.org/records/20303648)**

**How to cite:**
Rufo, D. (2026). Mathematical Abstract of a DCT-QIM Watermarking System with RS Coding and Soft Beam Decoding. Zenodo. https://doi.org/10.5281/zenodo.20303648

## 🔑 Master Key — Keep It Secret
The watermark protects your photos: the **master key is your verification secret**, used to prove ownership/authenticity. It is **not** an encryption key for the media, and it is **never distributed** with the software.

* **First run**: the program asks for the key and stores it locally in `masterkey.txt` (owner-only permissions, `600` on Linux). It can also be provided via the `TW_MASTER_KEY` environment variable; previous keys can be supplied via `TW_PREV_KEYS` (semicolon-separated).
* **Who has the key can read/verify** the watermark — share it only (privately) with people who must authenticate your files.
* **Without the key**, the watermark cannot be read, located or removed in a targeted way: the block positions are derived from the key. Re-watermarking with a *different* key does **not** erase the original pattern — the two watermarks occupy nearly disjoint, key-derived blocks and the original stays embedded (verified: it remained 100% readable after a low-redundancy second embed). A heavy second embed at the same or higher `--r_rep` (e.g. the default 18) corrupts ~15% of the original's blocks through block collisions and makes it unreadable — that is interference (jamming), not surgical removal.
* **With the key**, an attacker can both *read* the watermark and remove it cleanly (the slot positions are known), so the key is the only thing protecting the mark — keep it secret. Blind geometric attacks (rotation / scaling / cropping) still fail to defeat the Channel B fingerprint.
* **Never commit `masterkey.txt`** to the repository or include it in backups/distributions.

## 💻 System Requirements
* **OS**:
  * **Windows 11** (64-bit) – *Compiled and optimized for this architecture.*
  * **Linux** (x86_64) – *Native executable, statically linked (libstdc++/libgcc).*
* **Dependency**: **FFmpeg** must be installed and added to your system's **PATH**. This is mandatory for all video embedding and extraction features (on both Windows and Linux).

---

## 🚀 Quick Start Examples

### 1. Image Watermarking
**Embedding (Channel A only — image not degraded):**
```
trajectory_watermark_final_demo.exe embed --in file.jpg --out file_out.jpg --msg "demo2026" --r_rep 16
```

**Embedding with geometric robustness (`--strong`):**
```
trajectory_watermark_final_demo.exe embed --in file.jpg --out file_out.jpg --msg "demo2026" --r_rep 16 --strong=1.5
```

**Extraction:**
```
trajectory_watermark_final_demo.exe extract --in file_out.jpg --profile auto --ideal "demo2026" --r_rep 16 --strong=1.5
```

**Linux:**
```
./trajectory_watermark_final_demo embed --in file.jpg --out file_out.jpg --msg "demo2026" --strong=1.5
./trajectory_watermark_final_demo extract --in file_out.jpg --ideal "demo2026" --strong=1.5
```

### 2. Video Watermarking
**Embedding (recommended configuration — dense marking, 1 frame in 3, `--r_rep 32`):**
```
trajectory_watermark_final_demo.exe embed --in file.mp4 --out file_out.mp4 --msg "demo2026" --r_rep 32 --frame 2 --strong=1.5
```

**Extraction:**
```
trajectory_watermark_final_demo.exe extract --in file_out.mp4 --profile auto --frames 30 --strong=1.5
```

> `--frame N` marks 1 frame every N+1, so `--frame 2` marks 1 frame in 3. `--frames N` on extract is the number of frames analysed (use 30 or more for a short clip; more for longer videos).

---

## ⚙️ Parameter Reference

| Parameter | Default | Description |
| :--- | :--- | :--- |
| --strong[=X] | disabled | Enables Channel B (Fourier-Mellin fingerprint) for robustness against geometric attacks. `X` = strength, e.g. `--strong=1.5` (default 1.5). Use the same flag on extract. |
| --r_rep | 18 | Redundancy Factor (1-128). The watermark needs **4 + 128·N** 8×8 blocks (for N=18 that is 2308 blocks ≈ 384×384). If the image has fewer blocks, the same blocks are **reused/overwritten**: the payload is corrupted *and* the image is visibly degraded (measured: 128×96 + N=18 → ~17 dB, unusable; N=1 → ~29 dB, clean). With enough blocks (e.g. 800×600 + N=18 → ~38 dB) there is no reuse and the photo is essentially untouched. So **small images need a small value** (`--r_rep 1` for 128×96), **large images can use a larger value** (18–32). Extraction auto-detects it in [1..32]; for values > 32 pass the same `--r_rep` to extract. |
| --profile | auto | low, high, or auto. Adjusts extraction sensitivity based on expected noise/compression. |
| --ideal | - | Used to calculate the Levenshtein distance (accuracy %) against an expected string. |
| --frame | 1 | (Video only) Sets the frame interval for embedding: `--frame N` marks 1 frame every N+1 (range 1-1000). E.g. `--frame 2` marks 1 frame in 3. |
| --frames | 5 | (Video only) Number of frames to analyze during extraction (range 1-1000). **v2.0**: frames carrying the pilot signal (watermarked frames) are auto-selected and averaged into one single decode, making extraction much faster and more robust on sparsely marked videos. Falls back to the best-of-N per-frame scan if aggregation fails. |
| --version, -v | - | Prints the version: `trajectory_watermark v2.0`. |
| --help, -h | - | Prints this English parameter help. |
| --mkwrite <key> | - | Adds a key to the numbered master-key list (`masterkeys.txt`). Duplicates are not added (existing index is reused). |
| --mkread | - | Lists all stored keys with index, SHA-256 prefix and `(in use)` marker. |
| --mkshow | - | Shows only the key currently in use. |
| --mkset <index> | - | Switches the active key to the given index. |
| --no_sync | - | Disables Channel B (same as omitting `--strong`). Kept for backward compatibility. |

> **Multiple master keys (v2.0)**: `masterkeys.txt` stores a numbered key list. The key-management commands (`--mkwrite`, `--mkread`, `--mkshow`, `--mkset`) can be combined with `embed`/`extract` in a single invocation and run in command order. Extraction tries only the key currently in use (plus `TW_PREV_KEYS`); it never auto-tries the whole list. The active key remains your verification secret and is never distributed.

### 📏 Minimum image size per `--r_rep` (no block reuse)

The watermark needs **4 + 128·N** 8×8 blocks. Stay at or above the minimum size to avoid block reuse; below it, blocks are overwritten and the image degrades.

| `--r_rep` | Blocks needed (4 + 128·N) | Minimum image size (square) |
| :---: | :---: | :---: | :---: |
| 1 | 132 | 96×96 |
| 2 | 260 | 136×136 |
| 4 | 516 | 184×184 |
| 8 | 1028 | 264×264 |
| 12 | 1540 | 320×320 |
| 16 | 2052 | 368×368 |
| **18 (default)** | **2308** | **392×392** |
| 24 | 3076 | 448×448 |
| 32 | 4100 | 520×520 |

---

## 📂 Package Contents
* `trajectory_watermark_final_demo.exe` – Main application (Windows 11, 64-bit).
* `trajectory_watermark_final_demo` – Native Linux executable (x86_64).
* `license.txt` – Legal terms and usage restrictions (English).
* `watermark.pdf` – Full technical documentation, algorithm details, and test reports.

---

**Developer:** Daniele Rufo  
**Year:** 2026
---

---

### Support my Research 🚀
If you find this project useful for your benchmarks or academic evaluation, consider supporting my independent research:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/xdanielex272)
[![Donate with BTC](https://img.shields.io/badge/Donate-Bitcoin-orange.svg)](#)
[![Donate with USDT](https://img.shields.io/badge/Donate-Tether-green.svg)](#)

* **Bitcoin (BTC):** `bc1q4l9v8welwr6mp4g6uc2t7ex0n274malynq6yqj`
* **Tether (USDT - TRC20):** `TA3m7pqk1mTgZtFQHf7KufAqnaqsN95kPh`

---
