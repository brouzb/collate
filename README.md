<div align="center">

# Collate

**A single-file, 100% offline text corpus manager built for multilingual AI workflows.**

Drop multiple `.txt` or `.md` files, inspect them in Card or Table view with automatic Persian/Arabic RTL and Latin LTR alignment, track live selection coverage and token estimates, and export AI-ready Markdown or plain text.

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2563EB?style=flat-square)](https://brouzb.github.io/collate/)
[![Release](https://img.shields.io/badge/Release-v1.0.0-111827?style=flat-square)](https://github.com/brouzb/collate/releases/tag/v1.0.0)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-059669?style=flat-square)](#-privacy--architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-6B7280?style=flat-square)](LICENSE)

[Open Live Demo](https://brouzb.github.io/collate/) · [Download Offline Single File](https://github.com/brouzb/collate/releases/download/v1.0.0/collate-offline.html) · [Report Bug](https://github.com/brouzb/collate/issues/new?template=bug_report.md)

</div>

---

## Features

- **100% Offline & Single-File:** Runs directly from a standalone `index.html` in any modern browser. No build step, no server, no CDN calls, and no external dependencies.
- **Automatic RTL / LTR Detection:** Automatically aligns Persian and Arabic documents right-to-left (`dir="rtl"`) and Latin or other scripts left-to-right (`dir="ltr"`), with per-file manual override (`Auto / LTR / RTL`).
- **Deterministic Natural Sorting:** Regardless of drag-and-drop order, files are always numbered and sorted naturally by filename (e.g., `chapter-2.txt` before `chapter-10.txt`).
- **Live Corpus Bar & AI Token Estimation:** Real-time proportional bar showing the exact percentage of total characters selected, live character count, and estimated LLM token count.
- **Card & Table Views:** Seamlessly toggle between visual cards and a dense data table while preserving selections, `Shift+Click` range selection, and quick range expressions (e.g., `1-5, 8`).
- **AI-Ready Exports:** Prepends each filename as a structured Markdown heading (`## filename`) with three export styles (`Markdown`, `Fenced Markdown`, `Plain Text`), one-click clipboard copy, and `.md` / `.txt` downloads.
- **Light & Dark Themes:** Clean three-layer design tokens with persistent theme preference via `localStorage`.

## Quick Start

### Option 1: Use Online (Client-Side Only)
Open the hosted static version at **[https://brouzb.github.io/collate/](https://brouzb.github.io/collate/)**. All files stay strictly in browser memory and are never uploaded anywhere.

### Option 2: Run 100% Offline
1. Download [`collate-offline.html`](https://github.com/brouzb/collate/releases/download/v1.0.0/collate-offline.html) from the latest release (or clone this repo and open `index.html`).
2. Double-click the file to open it in any browser—even with Wi-Fi disabled.
3. Drag and drop your text files into the window, select the items you need, and copy or export.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `/` | Focus search / filter input |
| `V` | Toggle between Card view and Table view |
| `P` | Open or close the live export preview drawer |
| `Ctrl/Cmd + A` | Select all visible files |
| `Shift + Click` | Select a contiguous range of files |
| `Esc` | Close active drawer or modal |

## Privacy & Architecture

- **Zero network traffic:** No analytics, no telemetry, no external fonts or scripts.
- **Local processing:** Files are read purely client-side via the browser `FileReader` API with automatic UTF-8 BOM stripping.
- **Single-file portability:** All CSS tokens, SVG icons, and vanilla JavaScript live inside `index.html`.

## Contributing

Contributions, bug reports, and feature ideas are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE) © 2026 Behrouz Rouzbehani.