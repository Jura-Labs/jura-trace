# Getting started with Jura Trace

> *Install Jura Trace, check your first image and read the result. About 10 minutes.*

This guide is for Jura Trace 1.3.0. The installers are on the [latest release page](https://github.com/Jura-Labs/jura-trace/releases/latest) and at [juralabs.org/download](https://juralabs.org/download).

Jura Trace is free, open-source software for examining images on your own computer. It reads Content Credentials and file details and looks for signs of editing and AI generation, then shows what each check found. It does not prove that an image is genuine. It also reads the structure, history and any Content Credentials of PDF files. It does not examine video or audio.

The fuller, illustrated guides are on the website:

- [Install guide](https://juralabs.org/jura-trace/install)
- [Check your first image](https://juralabs.org/jura-trace/getting-started), with a practice pack of four images
- [Protect your images](https://juralabs.org/jura-trace/protect): sign a copy with Content Credentials
- [Working offline with Jura Trace](https://juralabs.org/updates/working-offline-with-jura-trace): what runs on your computer and what connects
- [FAQ](https://juralabs.org/jura-trace/faq)

---

## Contents

1. [Before you begin](#1-before-you-begin)
2. [Download and check the installer](#2-download-and-check-the-installer)
3. [Install](#3-install)
4. [First launch](#4-first-launch)
5. [Check your first image](#5-check-your-first-image)
6. [Where your data lives](#6-where-your-data-lives)
7. [What connects to the internet](#7-what-connects-to-the-internet)
8. [Sending feedback](#8-sending-feedback)

---

## 1. Before you begin

| | Requirement |
|---|---|
| macOS | macOS 13 or later, on Apple silicon. Intel Macs are not supported. |
| Windows | Windows 10 or later, 64-bit. |
| Linux | Ubuntu 22.04 or later, x86-64. |
| Memory | Designed for 8 GB. No graphics card needed. |
| Disk space | Allow 3 GB free during installation. The installed app uses about 1.2 GB, plus space for your database. |

You don't need an account. There isn't one.

---

## 2. Download and check the installer

From the [latest release page](https://github.com/Jura-Labs/jura-trace/releases/latest), download the file for your computer:

| Computer | File |
|---|---|
| Mac (Apple silicon) | `JuraTrace-1.3.0-macOS-AppleSilicon.dmg` |
| Windows, recommended | `JuraTrace-1.3.0-Windows-x64.msi` |
| Windows, alternative installer | `JuraTrace-1.3.0-Windows-x64-setup.exe` |
| Linux | `JuraTrace-1.3.0-Linux-x86_64.AppImage` or `JuraTrace-1.3.0-Linux-x86_64.deb` |
| Linux server, no desktop | `JuraTrace-1.3.0-Linux-x86_64-server.tar.gz` |

Check the file against `SHA256SUMS.txt` from the same release:

- macOS and Linux: `shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- Windows: `certutil -hashfile <filename> SHA256`, then compare with the line in `SHA256SUMS.txt`

The macOS and Windows installers are code-signed. The Linux files are not, so check their hash.

---

## 3. Install

**macOS.** Open the `.dmg`, drag **Jura Trace** onto **Applications**, then open it from Applications. The app is signed and notarised by Apple. If you are offline and macOS has not yet checked the app, right-click Jura Trace, choose **Open** and confirm.

**Windows.** Run the `.msi` (or the `.exe`) and accept the defaults. If SmartScreen shows "Windows protected your PC", choose **More info**, then **Run anyway**.

**Linux.** For the DEB package: `sudo apt install ./JuraTrace-1.3.0-Linux-x86_64.deb`. For the AppImage: make it executable (`chmod +x`) and run it.

The [install guide](https://juralabs.org/jura-trace/install) has screenshots for each step.

---

## 4. First launch

- Jura Trace asks which **network mode** to use. **Enhanced** is selected by default. **Standard** turns off the automatic connections and the optional online features. You can change it at any time in **Settings**, under **Network access**. Section 7 lists what each mode does.
- On first launch with an internet connection, Jura Trace currently makes one update check **before** it shows the network question. If you don't want that connection, disconnect before you open the app for the first time. This will be fixed in a later release ([#406](https://github.com/Jura-Labs/jura-trace-dev/issues/406)).
- The **Analysis Engine** is the part of Jura Trace that runs the editing and AI checks. It takes a little while to start the first time. Content Credentials and file details appear straight away; the other checks join in when Home or Check shows "Analysis Engine running".

---

## 5. Check your first image

1. On the first screen, choose **Try a sample image**. The same four practice images are in the [practice pack](https://juralabs.org/jura-trace/getting-started).
2. Or open **Check** and drag an image onto the drop area. A Quick check takes about 15 seconds; a Deep check, about a minute, runs more checks for signs of editing.

A result has three parts:

- **Four lines of evidence:** Content Credentials, Signs of editing, Signs of AI and File details. Open any row to see the detail behind it and what that check cannot rule out.
- **A combined signal score** out of 100. Higher means fewer signs of editing or AI. It is a guide to where to look first, not a finding.
- **A band** (High Trust, Uncertain, Low Trust or Inconclusive) and one suggested next step.

A check cannot prove that an image is genuine. If no Content Credentials are found, that does not show the image was manipulated. Most shared pictures have lost their camera details and credentials, so Uncertain is a common result.

To keep a record, use the **Save evidence** menu: a PDF report, a case ZIP or a signed Examination Record. The file's SHA-256 is in the Examination Record and the case ZIP, not in the PDF report.

[Check your first image](https://juralabs.org/jura-trace/getting-started) walks through five example results and what each one means.

---

## 6. Where your data lives

Your library, fingerprints, watermark register, check history and activity log are in one database file, `jura_trace.db`:

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/org.juralabs.trace/` |
| Windows | `%APPDATA%\org.juralabs.trace\` |
| Linux | `~/.local/share/org.juralabs.trace/` |

Your signing certificate and key are kept separately, in a `certs` folder beside the database. Back up both. To make a backup, use **Settings**, **Data and backups**, **Create snapshot**.

Jura Trace does not encrypt its database. Use your computer's disk encryption and a strong password.

---

## 7. What connects to the internet

The image checks always run on your computer, and your images are not uploaded to Jura Labs. Some features connect:

| Feature | Enhanced (default) | Standard |
|---|---|---|
| Automatic update check | At most once a day | Off |
| Weather lookup (sends a location and date to Open-Meteo) | When you press the button | Off |
| Scheduled checks of Watched Locations | While the app is open | Off |
| Online Content Credentials | Fetched | Not fetched |
| Reverse image search (your own Google key) | Asks before each search | Off |
| Time-stamp when signing (sends a hash of the signature to DigiCert, never the image) | Required: signing fails without a connection | Asks once and remembers; you can sign without one |
| Checking for updates by hand, checking a web address | Connects | Connects |

To sign without a connection, use Standard network mode and choose to sign without a time-stamp. In Enhanced mode, signing offline currently stops with a general error; a clearer message is planned ([#405](https://github.com/Jura-Labs/jura-trace-dev/issues/405)).

**Settings**, **Privacy and network** lists the connections the app has made. The OpenStreetMap link opens in your browser and is not on that list.

[Working offline with Jura Trace](https://juralabs.org/updates/working-offline-with-jura-trace) explains each connection.

---

## 8. Sending feedback

### Bugs

Open an issue using the bug-report template:

<https://github.com/Jura-Labs/jura-trace/issues/new/choose>

Please include:

- the Jura Trace version
- your operating system and version (for example macOS 15.4 or Windows 11 23H2)
- the steps that lead to the problem
- a screenshot, if it helps

### Security issues

**Please don't file these as public issues.** See [SECURITY.md](https://github.com/Jura-Labs/jura-trace/blob/main/SECURITY.md) for how to report them.

### General enquiries

Email **hello@juralabs.org** or visit <https://juralabs.org>.

---

*Jura Labs CIC. Updated for Jura Trace 1.3.0, December 2026.*
