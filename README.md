<img width="2048" height="2048" alt="image" src="https://github.com/user-attachments/assets/004ad696-3a1f-41ee-8321-e3d8a1eb3ab4" />

Morphs EXIF-Zero is a lightweight, 100% on-device privacy utility that strips
hidden tracking metadata from your photos and archives without ever uploading
your originals to a server. Built for both desktop browsers and Android WebView
containers, it handles everything from single snapshots to 1.5 GB+ .ZIP archives
(1,000+ photos) without exhausting mobile memory.

Key Capabilities

  - Complete Metadata & GPS Removal: Strips EXIF tags, GPS coordinates,
    camera/lens serial numbers, timestamps, Adobe XMP packets, IPTC/Photoshop
    profiles, JPEG comments, and PNG metadata chunks (eXIf, tEXt, iTXt, zTXt,
    tIME) while normalizing EXIF orientation so photos always display upright.
  - Zero-RAM Architecture & IndexedDB Scrub Vault: Indexes .ZIP Central
    Directories without loading full archives into RAM, offloads scrubbed image
    blobs directly to IndexedDB as each photo finishes, immediately purges GPU
    canvas buffers, and uses mobile-safe 2-stream concurrency to prevent
    out-of-memory crashes on large batches.
  - Smart Additive Loading: Load multiple loose images and multiple .ZIP
    archives additively in one flow. Automatically skips already-scrubbed
    _exifzero files to prevent re-processing or double-resizing, and detects
    duplicate .ZIP archives via SHA-256 Central Directory fingerprinting.
  - Format Conversion, Matte Fill & Smart Resizing:
      - Convert to JPEG, PNG, WebP, or keep Auto (True Format).
      - Fill transparent areas when converting to JPEG using White, Slate Grey,
        or Black matte presets with a live color swatch preview.
      - Resize by Scale (%) or Max Edge (px) with an Original-Size Lock to
        prevent accidental upscaling/blur, plus Target-KB Squish (100 KB–1 MB)
        or manual quality control.
  - 4-Tab Guided Workflow:
    1.  Load: Add photos/.ZIPs, run pre-scrub EXIF/GPS leak scans, and
        optionally start & ping the Termux local server before scrubbing.
    2.  Scrub: Configure format, matte, resize, and quality settings. Options
        automatically minimize and Tab 1 locks during active batches, with full
        Pause / Stop / Background Stabilize-Resume support.
    3.  Queue: Browse paginated results (20 per page) with leak-status filters
        (GPS Leaks, Has EXIF, Scrubbed, Pending), inspect raw metadata tags, and
        compare originals vs. scrubbed copies with a 1×–8× Zoom & Pan Split
        Loupe.
    4.  Export: Live Per-Volume .ZIP planner using Pure Lossless STORE
        (Method 0) with 1 MB chunked CRC-32 (25 MB, 50 MB, 80 MB, 180 MB, or
        Single ZIP), live Ping Server check, sequential RAM-safe batching, and 4
        export pathways: Termux Local (127.0.0.1:8765), Direct Save, Cloud Link,
        and OS Share.
  - High-Contrast Ergonomics: Includes 10 WCAG AAA themes + Custom Theme Mixer
    (Slot 11), 4 typography scales, a Notch / Dead-Zone Safe Buffer, and
    In-Memory Factory Reset with zero page reloads.
