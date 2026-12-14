# Getting Started with Jura Trace

> *A 10-minute walkthrough for new users — install, run your first verification, and see Content Credentials in action.*

This guide tracks the current release on the [Releases page](https://github.com/Jura-Labs/jura-trace/releases).

---

## Contents

1. [Before you begin](#1-before-you-begin)
2. [Install on macOS](#2-install-on-macos)
3. [Install on Windows](#3-install-on-windows)
4. [First launch](#4-first-launch)
5. [Try Content Credentials verification](#5-try-content-credentials-verification)
6. [Try forensic analysis on an unsigned image](#6-try-forensic-analysis-on-an-unsigned-image)
7. [Where things live](#7-where-things-live)
8. [Common questions](#8-common-questions)
9. [Sending feedback](#9-sending-feedback)

---

## 1. Before you begin

**System requirements**

| | macOS | Windows |
|---|---|---|
| Version | macOS 12 (Monterey) or later | Windows 10 or later (x64) |
| Architecture | Apple Silicon (M-series) | x64 |
| Disk space | 800 MB | 800 MB |
| Network | Optional (used for Content Credentials trust checks) | Optional |

**What gets installed**

- The Jura Trace desktop application
- A small Python analysis service that runs locally on your computer (port 8200)
- A local REST API on port 8300 (used by the desktop app itself)
- A local SQLite database storing your verification history

**What does NOT happen**

- No images, video or audio leave your computer
- No accounts, no telemetry, no analytics
- No background processes when the app is closed

---

## 2. Install on macOS

### Download

Open **[the latest release page](https://github.com/Jura-Labs/jura-trace/releases/latest)** and download:

```
Jura.Trace_0.9.0_aarch64.dmg     (Apple Silicon)
```

> **Intel Mac?** This build is Apple Silicon only. A universal binary is planned for a future release.

### Install

1. **Double-click** the downloaded `.dmg` file. A window opens showing the **Jura Trace** app icon and an **Applications** folder.
2. **Drag** the Jura Trace icon onto the Applications folder.
3. **Eject** the DMG (right-click the disk icon on your desktop → Eject).
4. Open **Applications** in Finder, find **Jura Trace**, and **double-click** to launch.

### First-launch security prompt

This build is signed with our Apple Developer ID and notarised by Apple. You should **not** see the "unidentified developer" warning. If you do, right-click the app and choose **Open** — macOS will remember your choice for future launches.

---

## 3. Install on Windows

### Download

Open **[the latest release page](https://github.com/Jura-Labs/jura-trace/releases/latest)** and download **one** of:

```
Jura.Trace_0.9.0_x64_en-US.msi          (recommended for most users)
Jura.Trace_0.9.0_x64-setup.exe          (NSIS installer — better for re-installs)
```

> **Which one?** The `.msi` is the standard Windows installer — best for first installs and IT-managed deployments. The `.exe` (NSIS) handles re-installs more gracefully if you have an older version already installed.

### Install

1. **Double-click** the downloaded installer.
2. Windows will show a **SmartScreen** warning ("Windows protected your PC"). Click **More info** → **Run anyway**. This warning will disappear in a future build once Microsoft's reputation system has seen enough downloads of our signed binary.
3. Follow the installer prompts (default options are fine).
4. Launch **Jura Trace** from the Start menu.

### Optional: install FFmpeg for video / audio analysis

> **Note**: Video and audio analysis are planned for a future release. FFmpeg can be installed now; the features will activate automatically when they become available.

Image verification works out of the box. Video and audio require FFmpeg:

- **With winget** (Windows 10 1709+): open PowerShell and run:
  ```
  winget install Gyan.FFmpeg
  ```
- **Without winget** (Windows Server, locked-down enterprise SKUs): the in-app **Settings → Setup Wizard** has a step-by-step guide for downloading the static binary from gyan.dev.

---

## 4. First launch

When Jura Trace starts for the first time:

- A small one-time setup runs (~5 seconds) — initialising the local database and starting the analysis service
- The app opens to the **Home** screen
- The top of the screen shows your activity counters (all zeroes on first run) and a **"Welcome to Jura Trace"** card with a button to start verifying

You don't need to log in or create an account. There isn't one.

**Quick orientation**

| Menu item | What it does |
|---|---|
| **Home** | Activity overview, analysis service status |
| **Check** | Drag in an image or document → see what Jura Trace finds |
| **Protect** | Add Content Credentials to your own files |
| **History** | Your past checks and Watched Locations |
| **Settings** | Network mode, optional add-ons, data location |
| **Help** | In-app documentation, methodology, FAQ |

---

## 5. Try Content Credentials verification

 **Content Credentials** are a cryptographic provenance standard ([C2PA](https://c2pa.org)) that lets cameras and editing tools embed a tamper-evident record of how an image was created. Jura Trace verifies these credentials and shows you the full chain in plain English.

### Step A — Get a test image with valid Content Credentials

Pick **any** of these sources:

#### If you have a Pixel phone (8, 8a, 9, 9a, 9 Pro)

Recent Pixel cameras embed C2PA Content Credentials in every photo by default — including Magic Editor and Zoom Enhance edits. Just **AirDrop or transfer one of your own Pixel photos** to your computer.

#### If you use Adobe Photoshop, Lightroom, or Firefly

Any export from these tools (with Content Credentials enabled in preferences) will have valid credentials. Export a recent edit and use that.

#### Or use a sample we know works

Adobe maintains a permanent C2PA test image at:

```
https://opensource.contentauthenticity.org/docs/manifest/examples/CAICAI.jpg
```

Right-click → Save as. Download it to your Desktop.

### Step B — Check it in Jura Trace

1. Open **Jura Trace**
2. Click **Check** in the menu
3. **Drag the downloaded image** onto the upload area in the centre of the page (or click to browse)
4. Wait ~5–15 seconds while the analysis runs

### Step C — Read the results

You'll see a layered, progressive disclosure of what was found:

#### **L1 — The seal (top of the page)**

A small badge with the Content Credentials `cr` icon if credentials are present. Colour indicates trust level: green (verified).

#### **L2 — Provenance summary**

A plain-English single line. Examples:
- *"Created by Pixel Camera on 5 August 2025 — verified."*
- *"Edited in Adobe Photoshop, originally from Adobe Firefly — verified."*
- *"AI-generated by Adobe Firefly — verified."*

#### **L3 — Full detail panel**

Click **"Show full details"** to open a panel showing:
- The full **manifest chain** — every step the image went through (Capture → Edit → Export, etc.)
- For each step: who signed it, what action was performed, when it happened
- Validation status of the cryptographic signatures
- Any warnings (e.g. expired certificates, untrusted signers)
- The ten automatic forensic detectors (thirteen in total; three available on demand)' results, displayed alongside the C2PA chain

#### **L4 — Raw data (for the technically curious)**

A "Show raw validation codes" toggle reveals the exact c2pa-rs validation outcomes — useful for cross-checking against the C2PA spec.

### What to look for

- **Green dots** in the manifest chain timeline = each step's signature validated
- The **Active manifest** is the most recent edit; the **Origin manifest** is the original capture
- **AI-generated** content (e.g. Firefly exports) caps the trust score at 25% — by design, because the producer self-declared AI generation
- **Composite-AI** content (e.g. Pixel Zoom Enhance — real photos with AI-edited regions) caps trust at 55% — a real photograph with declared AI components

---

## 6. Try forensic analysis on an unsigned image

Most images on the web don't have Content Credentials — they're just JPEGs. Jura Trace also runs **ten automatic forensic detectors (thirteen in total; three available on demand)** that look for signs of manipulation independently of any cryptographic provenance.

### Try this

1. Find any **AI-generated image without Content Credentials** — e.g. a Stable Diffusion or Midjourney output, or any image you can find on Reddit's r/midjourney
2. Drag it onto the **Check** page
3. Open the **"Is this AI-generated?"** card

You should see signals from:
- **AI image check** (the GBM v4 classifier combined with the B2 AI image probe, from v1.3.0)
- **CLIP zero-shot AI/authentic detector** (if enabled)
- **EXIF anomaly** detector (looks for AI-pipeline traces in metadata)
- **JPEG ghost** (looks for re-compression artefacts that suggest editing)
- And more

Each detector has a confidence and a one-line explanation. The trust score combines them with a documented formula (see **Help → Methodology** in-app for the full breakdown).

### What's normal

- A real photo with no C2PA: usually scores 75-95% trust ("Good") — most detectors return null/low
- An AI-generated image: usually scores 5-30% trust ("Low") — multiple detectors flag concerns
- A real photo with no metadata at all (e.g. a screenshot of a screenshot): may score "Mixed" — detectors can't disprove AI without metadata to anchor against

This is the **honest output** Jura Trace's brand promise commits to: certainty when warranted, uncertainty when warranted, and full disclosure of how each verdict was reached.

---

## 7. Where things live

**macOS**

| | Path |
|---|---|
| App | `/Applications/Jura Trace.app` |
| User data | `~/Library/Application Support/org.juralabs.trace/` |
| Verification database | `~/Library/Application Support/org.juralabs.trace/jura_archive.db` |
| Logs | `~/Library/Logs/jura-trace/` |
| Sidecar service log | `~/Library/Logs/jura-trace/sidecar.log` |

**Windows**

| | Path |
|---|---|
| App | `C:\Program Files\Jura Trace\` |
| User data | `%APPDATA%\org.juralabs.trace\` |
| Verification database | `%APPDATA%\org.juralabs.trace\jura_archive.db` |
| Logs | `%APPDATA%\jura-trace\logs\` |

---

## 8. Common questions

### Why does my computer fan run during a verification?

The forensic detectors do real CPU work, especially the deepfake classifier and CLIP probe. A typical image takes 5–15 seconds and the fan calms down once analysis is complete.

### What is "Network mode"?

In **Settings → Network Access** you'll see two options:
- **Enhanced (default)**: allows the automatic update check (once a day at startup), the historical weather lookup used by one detector, Content Credentials stored online that a file points to, Watched Locations and a trusted timestamp when you sign.
- **Standard**: turns those off. Signing asks once whether to add a timestamp.

Content Credentials inside a file are read the same way in both modes. A file whose credentials are stored online is shown as not read in Standard mode, so its result can differ between modes. Reverse image search is a separate choice: it needs your own Google key and asks before each image is sent. Jura Trace does not contact certificate authorities for revocation checks (OCSP/CRL). Settings lists every connection the app has made.

### My Pixel image shows "Concern" even though it's a real photo!

This is **expected** for **Pixel Zoom Enhance** photos. They use AI to add detail — Pixel itself declares this in the Content Credentials as `compositeWithTrainedAlgorithmicMedia`. Jura Trace honours that declaration and caps trust at 55% (yellow / "Mixed signals"). If you take a normal Pixel photo (no Zoom Enhance, no Magic Editor), trust should land in the green.

### Is anything sent to a server?

Your files are analysed on your own machine. Jura Trace makes a small number of network calls, and each one is either something you asked for or something you can turn off:

- **Update check.** When you press Check for Updates, and once a day at startup in Enhanced mode.
- **Timestamp when you sign.** Signing sends a hash derived from your file to `timestamp.digicert.com` so the signature carries a trusted time. The app shows you this before it seals anything.
- **A URL you paste.** Verify by URL fetches the address you gave it.
- **Weather lookup.** One detector cross-references historical weather for a stated time and place. Enhanced mode only.

Standard mode turns off the automatic update check and the weather lookup. It does not cover the timestamp request made when you sign.

The image itself **never** leaves your device.

---

## 9. Sending feedback

### Bugs

Open an issue using the bug-report template:

<https://github.com/Jura-Labs/jura-trace/issues/new/choose>

Please include:
- The Jura Trace version (visible in **Help → About** in-app, also in the footer)
- Your OS and version (e.g. macOS 15.4, Windows 11 23H2)
- Steps to reproduce
- A screenshot if relevant
- Sidecar log if a verification failed (path in [§7 Where things live](#7-where-things-live))

### Security issues

**Please don't file these as public issues.** See [SECURITY.md](https://github.com/Jura-Labs/jura-trace/blob/main/SECURITY.md) for the responsible disclosure process.

### General enquiries

Email **hello@juralabs.org**

### General

- Website: <https://juralabs.org>

---

*Thank you for using Jura Trace. The honest output you'll see is the result of months of calibration work: every detector has a documented false-positive rate, every claim has evidence behind it, and the trust-score formula is published in-app.*

*— Jura Labs CIC, June 2026*
