<p align="center">
  <img src=".github/assets/kova-banner.svg" alt="Kova" width="700" />
</p>

<p align="center">
  <strong>Record once. Polish instantly.</strong>
</p>

<p align="center">
  <a href="https://usekova.app"><img src="https://img.shields.io/badge/website-usekova.app-F5A623?style=flat-square&labelColor=0D0D0F" alt="Website" /></a>
  <a href="https://github.com/Kova-App/Kova/releases/latest"><img src="https://img.shields.io/github/v/release/Kova-App/Kova?style=flat-square&color=F5A623&labelColor=0D0D0F&label=download" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%2013+-0D0D0F?style=flat-square&labelColor=0D0D0F" alt="Platform" />
  <img src="https://img.shields.io/badge/arch-Apple%20Silicon%20%7C%20Intel-0D0D0F?style=flat-square&labelColor=0D0D0F" alt="Architecture" />
  <a href="https://github.com/Kova-App/Kova/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-proprietary-0D0D0F?style=flat-square&labelColor=0D0D0F" alt="License" /></a>
</p>

---

Kova is a macOS screen recorder with a built-in AI editor. It captures your screen in up to 4K, then uses AI to automatically trim dead air, add cinematic zoom keyframes on every click, adjust pacing, and polish your footage into a publish-ready video. One click.

<br />

## Features

<table>
  <tr>
    <td width="50%">
      <h3>AI Auto-Polish</h3>
      <p>Hit one button and Kova's AI analyzes your recording — trimming silence, adding smooth zoom paths on clicks, adjusting speed for engagement, and inserting annotations. What used to take 30 minutes now takes seconds.</p>
    </td>
    <td width="50%">
      <h3>4K Recording Engine</h3>
      <p>Capture your entire screen, a single window, or a custom region. Kova records system audio and microphone simultaneously, with a live webcam overlay that floats on screen during recording.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>Cinematic Auto-Zoom</h3>
      <p>Kova tracks your cursor at 10Hz and generates spline-interpolated zoom paths. Every click gets a smooth, cinematic camera movement — like a professional videographer is following your screen.</p>
    </td>
    <td width="50%">
      <h3>Instant Export</h3>
      <p>Hardware-accelerated encoding delivers publish-ready MP4s in seconds with fastStart for instant web playback. Export to MP4 or GIF, then share however you want.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>Agentic AI Review</h3>
      <p>After the initial AI edit, an agent visually reviews the rendered video frame-by-frame using tool calls — seeking, screenshotting, adjusting zooms, removing bad cuts — then presents a cherry-pick list so you control the final result.</p>
    </td>
    <td width="50%">
      <h3>Full Editor</h3>
      <p>Timeline with multi-track lanes for zooms, trims, speed changes, and annotations. Drag to resize, click to select, keyboard shortcuts for everything. Glass UI that gets out of your way.</p>
    </td>
  </tr>
</table>

<br />

## Install

### Download

Go to the [**Releases**](https://github.com/Kova-App/Kova/releases/latest) page and download the DMG for your architecture:

| File | Architecture |
|------|-------------|
| `Kova-Mac-arm64-*.dmg` | Apple Silicon (M1/M2/M3/M4) |
| `Kova-Mac-x64-*.dmg` | Intel |

### Setup

1. Open the `.dmg` file
2. Drag **Kova** into **Applications**
3. Launch Kova — macOS will ask for **Screen Recording** and **Accessibility** permissions
4. Grant permissions in **System Settings > Privacy & Security**

> **Note:** On first launch, macOS may show "Kova can't be opened because Apple cannot check it for malicious software." Right-click the app and select **Open** to bypass this.

<br />

## How It Works

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│         │     │         │     │         │
│ Record  │────▶│ Polish  │────▶│  Share  │
│         │     │         │     │         │
│  ⌘⇧R    │     │  AI ✨  │     │  MP4/GIF│
└─────────┘     └─────────┘     └─────────┘
```

1. **Record** — Press `⌘⇧R` to capture your screen with system audio, mic, and webcam
2. **Polish** — Click the AI Edit button and let the AI trim, zoom, and pace your video
3. **Share** — Export as MP4 or GIF and publish anywhere

<br />

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Start/Stop Recording | `⌘⇧R` |
| Add Zoom Region | `Z` |
| Add Trim Region | `T` |
| Add Speed Region | `S` |
| Add Annotation | `A` |
| Add Keyframe | `K` |
| Delete Selected | `⌫` |
| Cycle Annotations | `Tab` / `⇧Tab` |
| Play/Pause | `Space` |

<br />

## System Requirements

| | Minimum |
|---|---------|
| **OS** | macOS 13 Ventura |
| **Chip** | Apple Silicon or Intel |
| **RAM** | 8 GB |
| **Disk** | 200 MB for app + space for recordings |

<br />

## Pricing

| Free | Pro — $49 lifetime |
|------|-------------------|
| All core features | Everything in Free |
| Unlimited recordings | No watermark |
| Kova watermark on exports | AI Auto-Polish |
| | All future updates |

<p align="center">
  <a href="https://usekova.app/pricing">
    <img src="https://img.shields.io/badge/Get%20Lifetime%20Access-$49-F5A623?style=for-the-badge&labelColor=0D0D0F" alt="Get Lifetime Access" />
  </a>
</p>

<br />

## Permissions

Kova needs the following macOS permissions to function:

| Permission | Why |
|-----------|-----|
| **Screen Recording** | To capture your screen content |
| **Accessibility** | To track cursor position for auto-zoom |
| **Camera** *(optional)* | For webcam overlay during recording |
| **Microphone** *(optional)* | To record voiceover audio |

All processing happens **locally on your Mac**. Recordings never leave your device unless you explicitly export and share them. AI editing uses a secure cloud API for the language model only — no video data is transmitted.

<br />

## Feedback & Support

- **Issues:** [GitHub Issues](https://github.com/Kova-App/Kova/issues)
- **Website:** [usekova.app](https://usekova.app)
- **Email:** support@usekova.app

<br />

---

<p align="center">
  <img src=".github/assets/kova-icon-macos.svg" alt="Kova" width="48" />
</p>

<p align="center">
  <sub>Built by <a href="https://github.com/Kova-App">Kova</a></sub>
</p>
