# Jura Trace — Downloads

Official downloads for **Jura Trace**, a desktop app that checks photos on your own laptop, without uploading them, published by Jura Labs Community Interest Company (UK, Companies House 17117467).

[![Latest release](https://img.shields.io/github/v/release/Jura-Labs/jura-trace?include_prereleases&label=latest)](https://github.com/Jura-Labs/jura-trace/releases/latest)
[![Licence: AGPL-3.0-or-later](https://img.shields.io/badge/licence-AGPL--3.0--or--later-5A85B5)](LICENSE)
[![C2PA Validator-Conformant](https://img.shields.io/badge/C2PA-Validator--Conformant-5A85B5)](https://spec.c2pa.org/conformance-explorer/)
[![CAI Member](https://img.shields.io/badge/CAI-Member-5B8A5F)](https://contentauthenticity.org)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23674914.svg)](https://doi.org/10.5281/zenodo.23674914)
[![Winner, OpenUK Awards 2026, Security](https://img.shields.io/badge/OpenUK%20Awards%202026-Winner%2C%20Security-5B8A5F)](https://openuk.uk/awards/)
[![Website](https://img.shields.io/badge/website-juralabs.org-5A85B5)](https://juralabs.org)

> 📥 **The canonical download surface for current installers is [juralabs.org](https://juralabs.org).** The Releases page on this repository remains available as a stable mirror.

**Documentation**: read the [Methodology overview](docs/methodology.md) (two-page C2PA + forensic algorithm) before evaluating, citing, or writing about Jura Trace. Public wiki: [github.com/Jura-Labs/jura-trace/wiki](https://github.com/Jura-Labs/jura-trace/wiki).

---


## What is Jura Trace?

Jura Trace examines images and reports what it finds. Honestly, and without certainty where none exists. Everything runs on your device.

- **15 forensic checks**, 14 for images and 1 for PDFs: camera metadata, error level analysis, noise, copy-move, the AI image check (GBM v4 with the B2 probe), JPEG ghost, regional ELA, colour temperature, DCT and Fourier run in a Deep check; neighbouring pixels, shadow consistency and splice boundary can be started from a Deep result; a PDF gets its own details check. Quick runs camera metadata, ELA and the two AI checks. Content Credentials and the watermark lookup are counted apart. [Full list](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/forensic-checks.md).
- **C2PA Validator-Conformant** since 6 May 2026, publicly listed on the [C2PA Conforming Products List](https://spec.c2pa.org/conformance-explorer/) from 31 May 2026. Record identifier `019d8d83-ed1c-787c-920c-8fad67b55cbe`, spec version 2.2, image formats JPEG / PNG / TIFF / WebP. The first UK validator on that list, and the only Community Interest Company on it. Full L1 to L4 progressive disclosure aligned with the C2PA UX Recommendations v1.4. Trust-list aware (Adobe, Microsoft, Google, Truepic and others).
- **Local-first.** No cloud, no accounts, no telemetry. Checks run on your computer and your images are not uploaded to Jura Labs. In Enhanced mode (the default) Jura Trace may connect for: the daily update check (which sends the operating system, install type and version, nothing else), a historical weather lookup, Content Credentials stored online that a file points to, Watched Locations you add, and a trusted timestamp when you sign. Standard mode, in Settings, turns these off, except that signing asks once about the timestamp. Reverse image search runs only with your own Google key and only after you confirm each image. Settings lists every connection the app has made. Jura Trace does not check certificate revocation (OCSP/CRL).
- **Cross-platform.** macOS (Apple Silicon), Windows (x64) and Linux (x86_64) are shipping.

## Download

The canonical download surface is **[juralabs.org](https://juralabs.org)**. For specific historical builds you can also browse the [Releases](https://github.com/Jura-Labs/jura-trace/releases) page on this repository.

| Platform | Installer | Signing |
|---|---|---|
| **macOS** (Apple Silicon) | `JuraTrace-<version>-macOS-AppleSilicon.dmg` | Apple Developer ID, Jura Labs CIC (notarised) |
| **Windows** (x64) | `JuraTrace-<version>-Windows-x64.msi` (recommended) <br> `JuraTrace-<version>-Windows-x64-setup.exe` (NSIS) | Azure Trusted Signing |
| **Linux** (x86_64) | `JuraTrace-<version>-Linux-x86_64.AppImage` <br> `JuraTrace-<version>-Linux-x86_64.deb` | No platform code signing on Linux. Check the file against `SHA256SUMS.txt` on the release |

Filenames carry the version of the release you are looking at, so take them
from the release page rather than typing them.

Step-by-step install and first-verification walkthrough: **[GETTING_STARTED.md](GETTING_STARTED.md)**.

## Releases

v1.3.0 was released on 13 December 2026 and is the current public release.
It brings a new AI image check (the B2 probe, combined with the GBM v4
classifier) with fewer false alarms on real photographs, a learned check
that sets the AI checks aside for scans and screenshots, clearer wording and
menus, and the Examination Record. Its test results are in the model cards
attached to the release. v1.2.0 (20 October 2026) added the `jura` command
line, a local REST API, the Verification Record and a Linux server download. The
[Releases](https://github.com/Jura-Labs/jura-trace/releases) page on this
repository is the record of what has shipped.

## For journalists, funders, and partners

If you are evaluating Jura Trace for editorial coverage, a funding decision, or a partnership conversation, the following resources are the right starting points.

**Read the methodology before you write.** A two-page technical overview of the C2PA implementation and the forensic methodology (the 15 forensic checks, how a check is scored, model results and known limits) is published at **[docs/methodology.md](docs/methodology.md)**. Each check is described in [The forensic checks in Jura Trace 1.3](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/forensic-checks.md), and the score in [How Jura Trace 1.3 scores a check](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/scoring.md). Every quantitative claim is anchored to a specific file in the source tree, reproducible under the AGPL.

**Verifiable conformance status.** Validator-Conformant on the public [C2PA Conforming Products List](https://spec.c2pa.org/conformance-explorer/) since 2026-05-31. Record identifier `019d8d83-ed1c-787c-920c-8fad67b55cbe`, spec version 2.2, JPEG / PNG / TIFF / WebP. The first UK validator on that list, the only Community Interest Company on it, and the tenth validator worldwide by conformance date. Content Authenticity Initiative member from 2026-05-28.

**OpenUK Awards 2026.** Jura Labs CIC won the Security award at the OpenUK Awards 2026, for Jura Trace. The awards were presented on 5 November 2026. See [openuk.uk/awards](https://openuk.uk/awards/).

**Press contact.** Email `hello@juralabs.org`. Direct contact with the founder Paul Griffiths is available for technical or editorial briefings on request. Press kit (logos, screenshots, founder headshot, embedded preview video) is published at juralabs.org/press from 15 June 2026.

**Wider documentation.** A public wiki mirror of the in-app help is live now at [github.com/Jura-Labs/jura-trace/wiki](https://github.com/Jura-Labs/jura-trace/wiki). Includes the full Methodology page, Format Support matrix, and Glossary.

**Try it.** Installers in the [Releases](https://github.com/Jura-Labs/jura-trace/releases) tab on this repository are signed (Apple Developer ID for macOS, Azure Trusted Signing for Windows) and run without further setup.

## Licence

**AGPL-3.0-or-later.** Free and open source for anyone, on the AGPL's terms. See [`LICENSE`](LICENSE) for the full text.

The project switched to AGPL-3.0-or-later on 2026-05-06. Earlier releases were published under PolyForm Noncommercial 1.0.0; rc.21 onwards are AGPL-3.0-or-later.

## Source code

The source is published at **[github.com/Jura-Labs/jura-trace-dev](https://github.com/Jura-Labs/jura-trace-dev)**, under AGPL-3.0-or-later, with development, issues and pull requests in the open there since 8 September 2026. That is the repository to read, build, cite or contribute to.

This repository holds the signed installers and the auto-updater endpoint only. GitHub auto-generates `Source code (zip/tar.gz)` archives for every release here; **those archives are empty placeholders** and do not contain the Jura Trace source.

The earlier public snapshot at codeberg.org/jura-labs/jura-trace is frozen at v1.0.0 (21 June 2026) and now points here. Jura Trace was first published on Codeberg because we support what Codeberg stands for; in July 2026 its members voted to discourage single-maintainer, AI-assisted projects with heavy build needs, which describes this one honestly, and Codeberg offers no macOS or Windows build runners.

## On the use of Generative AI in this codebase

Jura Trace is developed by one maintainer (Paul Griffiths) with Anthropic's Claude as a coding and documentation assistant. Much of the code, tests and documentation is first drafted with Claude. Work drafted with it is marked in the source history, either by a `Co-Authored-By: Claude` line or by the `claude-trace` author name. Older commits are not marked consistently.

**Decisions are the maintainer's.** Architecture (the Tauri / Rust / Python sidecar / SvelteKit structure, the signing modes, the trust-score weighting, the local-first design, which checks ship, the licence) is decided by the maintainer. AI may be consulted on trade-offs but does not decide.

**Everything is reviewed before it lands.** Nothing reaches `main` without the maintainer's review, and CI must pass.

**Tests and thresholds.** Tests are often drafted with AI. The maintainer decides what must be tested, reviews each test and signs off the results. Detector thresholds and calibration are set by the maintainer, not by AI.

**Sources are checked by a person.** Calibration figures, recall tables, specification references, trust-list fingerprints, conformance record identifiers and citations are checked against primary sources by the maintainer.

**Security-sensitive code** (signing, key handling, network boundaries, file-system access, IPC permissions, certificate handling, trust evaluation) gets explicit human review however it was drafted.

**Results** shown to users come from the shipped detectors and thresholds set by a person. No large language model is in the result. See [GENAI_USE_POLICY.md](GENAI_USE_POLICY.md).


## About

- **Developer:** [Jura Labs Community Interest Company](https://juralabs.org) (UK, Companies House 17117467).
- **Licence:** [AGPL-3.0-or-later](LICENSE).
- **Source code:** [github.com/Jura-Labs/jura-trace-dev](https://github.com/Jura-Labs/jura-trace-dev).
- **Security:** see [SECURITY.md](SECURITY.md) for vulnerability disclosure.
- **Contact:** `hello@juralabs.org`.

Copyright © 2025-2026 Paul Griffiths. Published by Jura Labs CIC with the copyright holder's permission.
