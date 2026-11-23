# ADHD Bionic Reader Extension

A high-performance Chrome extension designed for ADHD and neurodivergent readers. It guides eye saccades through text faster using the Bionic Reading method, paired with dual-sensory Text-to-Speech (TTS), distraction reduction, and reader view.

---

## ⚡ 1-Click Install

| Browser | Install |
|---------|---------|
| **Google Chrome / Edge / Brave / Chromium** | [![Install for Chrome](https://img.shields.io/badge/Chrome-Install_Now-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzmihon/ADHD-Bionic-Reader/releases/latest/download/ADHD_Bionic-Reader_Chrome.zip) |
| **Mozilla Firefox** | [![Install for Firefox](https://img.shields.io/badge/Firefox-Install_Now-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://github.com/amzmihon/ADHD-Bionic-Reader/releases/latest/download/ADHD_Bionic-Reader_Firefox.zip) |

### Chrome / Chromium Quick Setup

1. **Download** — Click the Chrome badge above to download the latest `.zip`.
2. **Unzip** — Extract the downloaded archive to a folder on your computer.
3. **Install** — Open `chrome://extensions/`, enable **Developer mode** (top-right toggle), click **Load unpacked**, and select the extracted folder.
4. Done! The 🔤 icon appears in your toolbar — click it to configure.

### Firefox Quick Setup

1. **Download** — Click the Firefox badge above to download the latest `.zip`.
2. **Unzip** — Extract the archive to a folder on your computer.
3. **Install** — Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and select any file inside the extracted folder.
4. Done! The extension is active on the current session.

> [!TIP]
> For permanent Firefox installation, the extension must be signed via [Firefox Add-ons (AMO)](https://addons.mozilla.org/). Stay tuned for the published listing!

---

## What's New in v1.1 (Performance & Modern Web Overhaul)

- **High-Performance Non-Blocking Architecture**: Conforms to **The Modern Web Guidance** (`break-up-long-tasks`). Uses `scheduler.yield()` to chunk heavy DOM processing into sub-6ms slices, keeping Interaction to Next Paint (INP) under 16ms and eliminating browser freezes on large pages (Wikipedia, Reddit, Substack).
- **Native C++ TreeWalker Processing**: Replaced slow recursive JavaScript DOM traversals with native `document.createTreeWalker(NodeFilter.SHOW_TEXT)` running in linear $O(N)$ time.
- **Zero Layout-Thrashing Floating TTS**: Redesigned the floating audio widget with `position: fixed` and viewport transforms, removing continuous layout queries on scroll.
- **Surgical Memory Management**: Highlight ranges are tracked via `WeakMap<TextNode, Range[]>`, preventing memory leaks and avoiding deep DOM queries on node removal.
- **Native Brand Kit Icons**: Replaced blurry placeholder assets with high-contrast, scalable vector-derived icons (`16px`, `48px`, `128px`) engineered for instant recognition in the Chrome toolbar.
- **Keyboard Shortcuts**:
  - `Alt + B`: Toggle Bionic Reading mode on/off instantly.
  - `Alt + R`: Toggle Distraction-Free Reader View.

---

## Features

- **Bionic Reading Mode**: Automatically emboldens the start of words for quicker reading and reduced cognitive fatigue.
- **Fixation & Boldness Sliders**: Fine-tune the fixation percentage (10%–100%) and stroke weight (0.1x–5.0x) to match your personal focus comfort.
- **Text-to-Speech (TTS)**: Floating audio controls for selected text with auto language detection.
- **Distraction Reduction (Focus Mode)**: Softly dims non-essential media (videos, banners, ads) to keep attention locked onto the text.
- **ADHD Peripheral Breathing Border**: Gentle pulsing visual anchor on viewport edges for calming focus.
- **Distraction-Free Reader View**: Strips away sidebars, ads, and clutter into clean typography using Readability.
- **Domain Blacklist**: One-click disabling on interactive web apps or sites where bionic text is unneeded.

---

## Installation (Developer Mode — From Source)

> [!NOTE]
> Prefer the [⚡ 1-Click Install](#-1-click-install) above for the fastest setup. Use these steps only if you want to develop or modify the extension locally.

1. Clone this repository: `git clone https://github.com/amzmihon/ADHD-Bionic-Reader.git`
2. Open Chrome (or any Chromium-based browser) and navigate to `chrome://extensions/`.
3. Enable **Developer mode** using the toggle in the top-right corner.
4. Click on **Load unpacked**.
5. Select the `ADHD_Bionic-Reader Extantion Unpacked Loader` directory from the cloned repository.
6. If already installed, simply click the **Refresh (↻)** button on the extension card to load the latest build.

---

## Permissions Used

- `storage`: For saving user preferences and domain blacklists.
- `activeTab`: To interact with the current page.
- `tts`: Chrome Text-to-Speech engine.
- `contextMenus`: Right-click "Read Bionic Text" option.

---

## Built With

- Modern Web APIs: CSS Custom Highlight API (`::highlight`), `scheduler.yield()`, `TreeWalker`, Shadow DOM
- Manifest V3 Service Workers & Isolated Content Scripts
- Vanilla HTML / Modern CSS
