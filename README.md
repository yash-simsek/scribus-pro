<h1 align="center">Scribus Pro - Desktop Publishing and PDF Preflight for Windows 10/11</h1>

<p align="center"><i>Production layout tool for magazine, brochure and newsletter workflows on Windows 10 and 11. This page documents system requirements, frame and style configuration, preflight rules, CLI flags and known Windows fixes for prepress operators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ea580c?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Scribus Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://yash-simsek.github.io/scribus-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Scribus Pro is a frame-based page layout application that assembles text, image and vector content into master pages, applies paragraph and character styles, then exports print-ready PDF and runs a preflight pass against color and font rules. It targets the Windows 10/11 desktop and stores all document state in a project folder plus per-user profile directories.

### What It Does

Builds multi-page documents from master pages and reusable frames, applies named styles, manages CMYK and spot color swatches, and exports PDF/X-1a, PDF/X-4 and PDF 1.7 output with embedded or subset fonts. Preflight checks report missing glyphs, low-resolution images, RGB objects in a CMYK document, and overprint conflicts.

### Who It Is For

Prepress operators, in-house marketing teams and freelance designers producing newsletters, brochures and small magazines. It suits users who need deterministic master-page inheritance and a repeatable preflight report before sending files to a commercial print shop.

### What Ships in the Build

The installer includes the layout engine, the preflight and PDF export modules, a resource editor for styles and swatches, a Python scripting console, and a `scribus-cli.exe` helper used for batch export and preflight from scripts or scheduled tasks.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2-core 1.6 GHz | 4-core 2.8 GHz or better |
| RAM | 4 GB | 16 GB for 200+ page documents |
| Display | 1366 x 768, 100% scaling | 1920 x 1080 or higher, 125% scaling |
| Storage | 1.5 GB free on system drive | 5 GB SSD, plus scratch space equal to largest project |
| Fonts and color | System fonts only | ICC profiles and licensed font sets installed for accurate preflight |

## Key Features

* **Master Page Inheritance** , defines headers, footers and guides once and propagates them across all child pages.
* **Frame-Based Layout** , positions text, image and vector frames on a grid with linked overflow chains between text frames.
* **Paragraph and Character Styles** , stores style trees in the document and applies them consistently across pages.
* **Print-Ready PDF Export** , writes PDF/X-1a, PDF/X-4 and PDF 1.7 with embedded or subset fonts and CMYK conversion.
* **Preflight Rules** , flags missing glyphs, low-resolution images, RGB objects and overprint conflicts before export.
* **Color Management** , assigns ICC input and output profiles and converts spot colors to process with a defined rendering intent.
* **Python Scripting Console** , automates frame creation, style assignment and batch export without leaving the application.
* **Batch Export Helper** , runs `scribus-cli.exe` over a folder of documents to export PDF and write preflight logs.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\ScribusPro\prefs.xml` | User preferences: units, grid, autosave interval, recent documents |
| `%APPDATA%\ScribusPro\keybindings.xml` | Custom keyboard shortcut map |
| `%LOCALAPPDATA%\ScribusPro\cache\` | Thumbnail cache, font metrics cache and render cache |
| `%LOCALAPPDATA%\ScribusPro\logs\` | Preflight and export logs, rotated per session |
| `%PROGRAMDATA%\ScribusPro\profiles\` | Shared ICC profiles and color sets available to all users |
| `%PROGRAMDATA%\ScribusPro\preflight.rules` | Machine-wide preflight rule set and severity thresholds |

| Setting | Default | Notes |
|---|---|---|
| Autosave interval | 10 minutes | Configurable in Preferences, range 1 to 60 minutes |
| Update channel | Stable | Switch to `beta` for early build access |
| Preflight strictness | Standard | `Relaxed`, `Standard`, `Strict`; Strict blocks export on any error |
| Log level | Info | `Error`, `Warn`, `Info`, `Debug`; Debug writes full preflight traces |
| Telemetry | Off | Usage statistics opt-in only; off by default |
| PDF embedding policy | Subset | Change to `Embed All` for maximum print shop compatibility |
| Default scratch folder | `%TEMP%\ScribusPro` | Point to a fast SSD for large documents |

## Format Comparison

| Format | Type | Font embedding | Preflight support | When to pick |
|---|---|---|---|---|
| PDF/X-1a | Print PDF | Subset or embed all | Full rule set, 12 checks | Print shops requiring guaranteed CMYK |
| PDF/X-4 | Print PDF | Embed all | Full rule set, 12 checks | Modern workflows with transparency and layers |
| PDF 1.7 | General PDF | Optional | Reduced rule set, 6 checks | Office delivery or in-house printing |
| PDF 1.4 | General PDF | Optional | Reduced rule set, 4 checks | Legacy RIPs that reject newer PDF features |

| Export target | Typical output size per 32-page doc | Export time (SSD) | Preflight errors caught |
|---|---|---|---|
| PDF/X-1a | 28 to 45 MB | 12 to 22 s | 12 |
| PDF/X-4 | 35 to 60 MB | 18 to 35 s | 12 |
| PDF 1.7 | 22 to 40 MB | 9 to 16 s | 6 |
| PDF 1.4 | 20 to 38 MB | 8 to 14 s | 4 |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New document | `Ctrl+N` |
| Open document | `Ctrl+O` |
| Save document | `Ctrl+S` |
| Export as PDF | `Ctrl+Shift+E` |
| Run preflight check | `Ctrl+Shift+P` |
| Insert text frame | `T` |
| Insert image frame | `I` |
| Toggle preview mode | `Ctrl+Alt+P` |
| Zoom to page | `Ctrl+Shift+F` |
| Open scripting console | `Alt+S` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--export` | none | Export the open or specified document to PDF |
| `--format` | `pdfx1a` \| `pdfx4` \| `pdf17` \| `pdf14` | Select the PDF export target |
| `--preflight` | `relaxed` \| `standard` \| `strict` | Run preflight before export and set the rule threshold |
| `--outdir` | path | Write output PDF and preflight log to the given folder |
| `--log` | path | Write a detailed preflight log to the given file |
| `--batch` | folder | Process every supported document in the folder |
| `--norecurse` | none | Do not recurse into subfolders during batch processing |
| `--quiet` | none | Suppress console output, useful for scheduled tasks |

```bash
scribus-cli.exe --batch "D:\Layouts\Issue03" --format pdfx4 --preflight strict --outdir "D:\Proofs" --log "D:\Proofs\preflight.log"
```

| Exit Code | Meaning |
|---|---|
| 0 | Export and preflight completed with no errors |
| 1 | Preflight reported errors, export blocked or marked failed |
| 2 | Invalid argument or unsupported file format |
| 3 | Output path not writable or missing |
| 4 | License check failed or profile not found |

## Troubleshooting

### PDF export fails at the font embedding step

Export aborts with a font embedding error, usually on a licensed or system-protected typeface.

1. Open `File > Preferences > Fonts` and check the status of the font flagged in the log.
2. Replace the flagged system font with an installed licensed font in the style that uses it.
3. Set the PDF embedding policy to `Subset` or `Embed All`.
4. Re-run `Ctrl+Shift+P` preflight before re-exporting with `Ctrl+Shift+E`.

### Preflight reports RGB objects in a CMYK document

Strict preflight returns errors because imported images or vector fills carry an RGB color space.

1. Open the preflight report and note the page and object IDs listed.
2. Convert the offending images to CMYK in an external editor, or apply a color conversion in `Preferences > Color Management`.
3. Replace RGB swatches with defined CMYK or spot swatches.
4. Re-run preflight with `Standard` to confirm only warnings remain.

### Text reflows or overflows differently after windows update

Pages that previously fit now overflow because a fallback font substituted for a licensed font.

1. Open `Document > Fonts` and confirm all fonts show an `OK` status with no substitutions.
2. Reinstall the missing font family system-wide, then restart Scribus Pro.
3. Reload the document and check linked text frames for overflow indicators.
4. Clear `%LOCALAPPDATA%\ScribusPro\cache\` so metrics are recomputed.

### Batch export hangs on large documents

`scribus-cli.exe --batch` stalls on a folder containing 200+ page documents.

1. Add `--norecurse` to limit scope, or split the folder into smaller batches.
2. Move the default scratch folder to an SSD under `Preferences > Paths`.
3. Close other memory-heavy applications; workstations with under 16 GB RAM may swap during large exports.
4. Re-run with `--log` to identify the specific document that stalled.

## FAQ

### Can Scribus Pro open InDesign IDML files?

Yes. It imports IDML with partial fidelity: text, styles, master pages and images usually survive, but complex transparency, nonlinear object effects and some linked-object behaviors need manual repair after import. Run preflight before assuming the layout matches.

### Does preflight inspect linked images outside the project folder?

Yes, unless the link is broken or the path is relative and unresolved. Preflight reads the actual image files to check resolution and color space, so keep the linked-image folder on the same machine and mounted before running `Ctrl+Shift+P`.

### Can I run preflight on a proof PDF I did not export from Scribus Pro?

Only partially. Basic preflight accepts external PDFs to flag low-resolution images and missing fonts, but RGB, overprint and spot-color checks are limited to documents opened as native projects. For a full rule set, run preflight on the native project before export.

## Notes

Scribus Pro is a Windows desktop layout application; Scribus is an independent open-source project and all trademarks belong to their respective owners. Feature availability, preflight rule counts and export output vary by build version and installed profile set.