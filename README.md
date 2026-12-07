# ADHD Bionic Reader Extension

A high-performance browser extension designed for ADHD and neurodivergent readers. It guides eye saccades through text faster using the Bionic Reading method, paired with Text-to-Speech (TTS), distraction reduction, and a clean reader view.

**Works on Chrome · Edge · Brave · Firefox** — and any Chromium-based browser.

---

## ⚡ 1-Click Install

| Browser | Install | How |
|---------|---------|-----|
| **Chrome / Edge / Brave** | [![Install for Chrome](https://img.shields.io/badge/Chrome-Download_&_Install-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzmihon/ADHD-Bionic-Reader/releases/latest/download/ADHD_Bionic-Reader_Chrome.zip) | 1. Download the `.zip` → 2. Unzip → 3. Open `chrome://extensions/` → Enable **Developer mode** → **Load unpacked** → Select the folder |
| **Firefox** | [![Install for Firefox](https://img.shields.io/badge/Firefox-Download_&_Install-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://github.com/amzmihon/ADHD-Bionic-Reader/releases/latest/download/ADHD_Bionic-Reader_Firefox.zip) | 1. Download the `.zip` → 2. Unzip → 3. Open `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on** → Select any file in the folder |

> [!TIP]
> After installing, the 🔤 icon appears in your toolbar — click it to open the control panel and start reading!

### 📺 Installation Tutorial

**1. Download & Unzip the Release**

![Download and Unzip](assets/gif/install-step-1-download.gif)

**2. Enable Developer Mode & Load Unpacked**

![Load Unpacked Extension](assets/gif/install-step-2-load.gif)

---

## 🎬 Extension Demo

![ADHD Bionic Reader Demo](assets/gif/extension-demo.gif)

---

## Features

- **Bionic Reading Mode** — Automatically emboldens the start of words for quicker reading and reduced cognitive fatigue.
- **Fixation & Boldness Sliders** — Fine-tune the fixation percentage (10%–100%) and stroke weight (0.1×–5.0×) to match your personal focus comfort.
- **Text-to-Speech (TTS)** — Floating audio controls for selected text with auto language detection.
- **Distraction Reduction (Focus Mode)** — Softly dims non-essential media (videos, banners, ads) to keep attention locked on text.
- **ADHD Peripheral Breathing Border** — Gentle pulsing visual anchor on viewport edges for calming focus.
- **Distraction-Free Reader View** — Strips away sidebars, ads, and clutter into clean typography using Readability.
- **Domain Blacklist** — One-click disabling on interactive web apps or sites where bionic text is unneeded.
- **Keyboard Shortcuts** — `Alt+B` toggles Bionic Reading, `Alt+R` toggles Reader View.

---

## What's New in v1.2

- **Cross-Browser Support** — Now available for Firefox alongside all Chromium-based browsers.
- **High-Performance Non-Blocking Architecture** — Uses `scheduler.yield()` to chunk heavy DOM processing into sub-6ms slices, keeping INP under 16ms and eliminating browser freezes on large pages.
- **Native TreeWalker Processing** — Replaced recursive DOM traversals with native `document.createTreeWalker(NodeFilter.SHOW_TEXT)` running in linear O(N) time.
- **Zero Layout-Thrashing Floating TTS** — Redesigned with `position: fixed` and viewport transforms, removing continuous layout queries on scroll.
- **Surgical Memory Management** — Highlight ranges tracked via `WeakMap<TextNode, Range[]>`, preventing memory leaks.
- **Native Brand Kit Icons** — High-contrast, scalable vector-derived icons (`16px`, `48px`, `128px`) for instant recognition in the toolbar.

---

## Installation from Source (Developer Mode)

> [!NOTE]
> Prefer the [⚡ 1-Click Install](#-1-click-install) above for the fastest setup. Use these steps only if you want to develop or modify the extension locally.

```bash
git clone https://github.com/amzmihon/ADHD-Bionic-Reader.git
```

**Chrome / Chromium:**
1. Open `chrome://extensions/` → Enable **Developer mode** (top-right toggle).
2. Click **Load unpacked** → Select the `ADHD_Bionic-Reader Extantion Unpacked Loader` directory.

**Firefox:**
1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** → Select any file inside the `extension_firefox` directory.

---

## Permissions Used

| Permission | Purpose |
|------------|---------|
| `storage` | Saving user preferences and domain blacklists |
| `activeTab` | Interacting with the current page |
| `tts` | Chrome Text-to-Speech engine |
| `contextMenus` | Right-click "Read Bionic Text" option |

---

## Built With

- Modern Web APIs: CSS Custom Highlight API (`::highlight`), `scheduler.yield()`, `TreeWalker`, Shadow DOM
- Manifest V3 Service Workers & Isolated Content Scripts
- Vanilla HTML / Modern CSS

---

## License

This project is open source. See the repository for details.
