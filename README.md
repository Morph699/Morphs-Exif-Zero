
<img width="896" height="387" alt="image" src="https://github.com/user-attachments/assets/aaa95efd-a2e9-4d1e-ba93-464579c9de66" />

# Morphs EXIF-Zero (v1.22)
### Professional Zero-RAM Metadata Scrubber, Format Converter & Privacy Shield

**Morphs EXIF-Zero** is a high-performance, privacy-first image sanitization and conversion workstation designed to run entirely inside your browser or mobile container. Built specifically to eliminate dangerous data leaks before sharing photos online, EXIF-Zero strips GPS coordinates, camera hardware signatures, timestamps, Photoshop/IPTC blocks, and embedded metadata with forensic precision—all while operating with **zero cloud dependencies** and **zero risk of mobile browser RAM crashes**.

---

### Key Capabilities & Architecture

* **Zero-RAM Vault Technology (IndexedDB Ingestion):**  
  Unlike typical web utilities that store multi-megabyte image buffers directly in active JavaScript memory, EXIF-Zero streams and offloads scrubbed image blobs into an isolated local IndexedDB vault (`MorphsExifZeroVault`). Even on resource-constrained mobile phones and Android WebViews, you can batch-process hundreds of high-resolution camera photos smoothly without memory crashes, UI stalls, or app reloads.

* **Forensic Metadata & GPS Leak Elimination:**  
  Instantly scans and neutralizes all hidden tracking footprints:
  * **Critical GPS Leaks:** Exact latitude, longitude, altitude, and timestamps.
  * **Camera & Hardware Fingerprints:** Camera make, exact model, body serial number, lens model, artist/owner names, software tags, and copyright information.
  * **Extended Metadata Segments:** Embedded Adobe XMP packets, Photoshop IPTC (APP13) blocks, JPEG comments (COM), and PNG/WebP metadata chunks (`eXIf`, `tEXt`, `iTXt`, `zTXt`, `tIME`).

* **Format Converter & Alpha Matte Swatches:**  
  * Convert between JPEG, PNG, and WebP, or preserve each photo’s native format with **Auto (True Format)** mode.
  * Converts transparent PNG or WebP images to JPEG without ugly black block artifacts by blending transparent pixels onto customizable Alpha Matte swatches (Pure White, Slate Grey, or Deep Black).

* **Smart Resizing & Target-KB Squish:**  
  * **Proportional Resizing:** Scale photos from 10% up to 200%, or set Max Edge targets (1080p HD, 1920p Full HD, 2K QHD, 4K UHD, or custom pixel bounds).
  * **Original-Size Lock (Never Enlarge):** Enforces a safeguard ensuring small photos never upscale, stretch, or pixelate.
  * **Target-KB Squish Engine:** Iterative compression targeter that automatically dials in image quality to squish outputs under exact size ceilings (≤ 100 KB, ≤ 200 KB, ≤ 500 KB, ≤ 1 MB) for strict website upload limits.

* **Before / After Split Comparator (1×–8× Loupe):**  
  Inspect image clarity and compression side-by-side using an interactive split-slider. Includes 1×, 2×, 4×, and 8× zoom levels with smooth touch/pointer dragging so you can verify zero perceptual quality loss before exporting.

* **Hybrid Local & High-Volume Export Pipeline:**  
  * **Local Batch Save (≤ 200 Files):** Save scrubbed batches directly into a dedicated folder via the native File System Access API (`Save All to Folder`) or trigger sequential direct downloads. Automatically adjusts between desktop browsers, mobile browsers, and embedded WebViews.
  * **Streaming .ZIP Engine (STORE Method 0):** Assembles clean .ZIP archives with ultra-fast unrolled 4-way CRC-32 processing and instant fingerprint deduplication. Supports multi-part volume chunking (25 MB, 50 MB, 80 MB, 180 MB, or single .ZIP) to prevent mobile browser memory ceilings.
  * **Live Termux HTTP Receiver Pipe:** Pro users on Android can start an offline receiver server (`127.0.0.1:8765`) in Termux to pipe scrubbed archives straight into `/sdcard/Download/exif-zero/` without fighting Android WebView download restrictions.
  * **Ephemeral Cloud Bridge & Share Sheet:** 1-hour secure bridge link generation (TmpFiles/Litterbox) and native mobile OS share sheet integration.

* **WCAG AAA Contrast Engine & Theme Mixer:**  
  Includes 10 ultra-high-contrast theme palettes (Soft Slate Light, OLED Dark Stealth, Matrix Green, Cyber Yellow, Cyberpunk Pink, Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset Amber), 4 dynamic typography scales, and a 2-theme **Morphs Theme Mixer** slider in Slot 11 to blend custom UI themes on the fly.

* **Hardware Notch / Digitizer Buffer Shield:**  
  One-tap safe-zone buffer pushes active touch controls down by 54px to clear camera notches, hole-punch cutouts, or dead digitizer touch zones.

---

### Tier Breakdown

| Feature / Limit | Core Free | Supporter (`'D'`) | Standard (`'S'`) | Pro Premier (`'P'`) |
| :--- | :---: | :---: | :---: | :---: |
| **Queue / Batch Limit** | **10 Photos** | **15 Photos** | **25 Photos** | **Unlimited** |
| **EXIF / GPS Inspection** | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **EXIF Removal & Local Save** | ✅ Unlocked | ✅ Unlocked | ✅ Unlocked | ✅ Unlocked |
| **Local Batch Save (≤ 200 Files)** | ✅ Up to 10 | ✅ Up to 15 | ✅ Up to 25 | ✅ Up to 200 |
| **Themes & Customization** | Slate & Stealth | + Matrix Green & Badge | + Cyber Yellow & Pink | + All 10 Themes + Theme Mixer |
| **Typography Scaling** | Small & Medium | Small & Medium | + Large Scale | + XL Scale |
| **Before / After Split Loupe** | 🔒 | 🔒 | ✅ 1×–8× Zoom | ✅ 1×–8× Zoom |
| **Resize Strategy** | 🔒 | 🔒 | ✅ ≤ 120% / 1080p | ✅ ≤ 200% / 4K / Custom |
| **Format Conversion & Matte** | Auto / JPEG | Auto / JPEG | Auto / JPEG | ✅ PNG / WebP + Alpha Matte |
| **Target-KB Squish Engine** | 🔒 | 🔒 | 🔒 | ✅ 100 KB – 1 MB Auto |
| **Zero-RAM .ZIP Ingestion** | 🔒 | 🔒 | 🔒 | ✅ Unlimited (1.5 GB+) |
| **.ZIP Volume Batch Packing** | 🔒 | 🔒 | 🔒 | ✅ Lossless STORE Chunking |
| **Termux Integration** | 🔒 | 🔒 | ✅ .sh Shell Scripts | ✅ Live HTTP Pipe (`:8765`) |
| **Cloud Bridge & OS Share** | 🔒 | 🔒 | 🔒 | ✅ Direct Upload & Share |

---

### Privacy & Runtime Guarantees

* **100% Client-Side:** Photos never touch remote servers for scrubbing or processing. Everything happens in your device's browser engine using HTML5 Canvas, Web Crypto, and IndexedDB.
* **Zero Telemetry / Zero Tracking:** Completely air-gapped processing logic with no background analytics, trackers, or cookies.
* **WebView Safe Hot-Reset:** Master factory resets clear IndexedDB, storage caches, and state purely in RAM—never calling `window.location.reload()`, keeping Android WebViews and AppCreator24 builds 100% stable without connection drops.
