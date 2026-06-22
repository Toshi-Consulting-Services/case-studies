# Utility Apps — A suite of focused browser extensions

## Overview

Utility Apps is a suite of five Chrome extensions, each built on **Manifest V3** and aimed at a single, well-defined job — from reclaiming screen time to bending any web player to your will. Across the suite the engineering bias is the same: keep the footprint small, do the heavy lifting in content scripts, and persist state with Chrome's own storage rather than a backend.

Several of the extensions are explicitly **vanilla-JS, zero-dependency** builds with no build step — most notably Ultimate Media Controller (its manifest declares `minimum_chrome_version: 111` and the README markets "Vanilla JS — no build" and "Dependencies: 0"). Where third-party code is used it is local and minimal: Digital Wellbeing bundles `chart.min.js` and `tailwind.min.css` for its dashboard, and Frontend Snipper bundles `jszip.min.js` to package exports. **Privacy is local-first by design** in the cases that state it: Digital Wellbeing keeps "all data stored in the user's browser; no external servers required," and Ultimate Media Controller states "Everything runs locally in your browser. No data is collected, sent, or shared." (CSS Layout Visualizer, ThemeForge, and Frontend Snipper similarly persist only to `chrome.storage` / the local download, with no server calls in their source.)

## Problem Statement

Browsers ship powerful primitives but expose almost none of them to the user. Each extension in the suite targets a concrete, everyday friction:

- **Screen time gets away from families.** Parents want visibility and gentle limits without shipping their kids' browsing to a cloud service. [NEEDS CONFIRMATION]
- **Every site caps media at 100% volume and hides its EQ.** Quiet lectures, bass-light podcasts, and players that snap your playback speed back to 1× are a daily annoyance. [NEEDS CONFIRMATION]
- **Lifting a component's real, computed styles out of a live page is tedious** — browser defaults and global resets pollute what you copy. Frontend Snipper exists to extract "pixel-perfect" structure plus resolved CSS.
- **CSS layout is invisible.** Developers reason about Flexbox, Grid, the box model, positioning, overflow, and z-index from numbers in DevTools rather than seeing them on the page. [NEEDS CONFIRMATION]
- **Sites dictate their own palette.** Readers who want dark, dimmed, or neon themes on arbitrary pages have no universal switch. [NEEDS CONFIRMATION]

Building these as five small, independent extensions — rather than one monolith — keeps each one auditable, fast, and shippable on its own. [NEEDS CONFIRMATION]

## Case Study

### Digital Wellbeing

A "beautiful, privacy-first" screen-time tracker and parental-control dashboard. It tracks usage sessions, surfaces daily/weekly analytics in a full dashboard, and gives parents quick controls from a compact popup. Technically it leans on the MV3 service worker (`background.js`) for timers and limits, a content script for page-level monitoring, and the `declarativeNetRequest`, `alarms`, `idle`, and `unlimitedStorage` permissions to enforce limits and persist history locally; the dashboard renders charts via a bundled `chart.min.js`, and `dashboard.html` is wired as the extension's `options_page`.

![Digital Wellbeing popup](screenshots/digital-wellbeing.png)

### Ultimate Media Controller

A dependency-free controller that takes over **volume (0–600%)**, **playback speed (0.1×–16×)**, and **3-band EQ (Bass/Mid/Treble, ±15 dB) plus L/R balance** for any `<video>` or `<audio>` on any site — YouTube, Netflix, Twitch, Vimeo, embeds, SPAs, Shadow DOM, and iframes included. The core technical approach is a lazily-built **Web Audio** chain (MediaElementSource → low-shelf → peaking → high-shelf → stereo pan → gain → limiter) that only wires up the moment you adjust a control, so it stays idle-by-default; a **MAIN-world shim** force-opens Shadow DOM and emits SPA-navigation events to keep hidden or swapped players under control, and the top frame fans settings out to every iframe. It ships a **draggable on-page glass HUD** plus a toolbar popup, browser-level `commands` (e.g. `Alt+Shift+V` to toggle the HUD), and a Safe Mode fallback for cross-origin media that can't be routed through Web Audio.

![Ultimate Media Controller popup](screenshots/ultimate-media-controller.png)

![Banner](screenshots/ultimate-media-controller-banner.png)

### Frontend Snipper

A developer tool that extracts a page's visual HTML structure and its **fully resolved computed CSS** into a single portable `.zip` (an `index.html` + `styles.css`, with fonts and online font links bundled in). It has **no popup** — the whole UI is a glassmorphic sidebar injected via a Shadow DOM content script (`content/ui.js`), with `content/snipper.js` doing the style compilation. Notable engineering: a **CSS Inheritance Resolution Engine** that writes only the style differences against ancestors (avoiding grey browser defaults), and an **iframe isolation technique** that reads pure browser defaults from a sandboxed iframe so global resets in the host page don't pollute the output. It requests `activeTab`, `scripting`, and `downloads`, and uses a bundled `jszip.min.js` to compile the archive.

![Frontend Snipper](screenshots/frontend-snipper-logo.png)

### CSS Layout Visualizer

Overlays visual indicators for CSS layout models — **Flexbox, Grid, Box Model, positioning, overflow, and z-index** — directly on any webpage. From its popup the user toggles up to six color-coded modes (plus options for labels, rulers, and dimming non-matching elements); the content script (`content/visualizer.js`) walks `document.querySelectorAll('*')`, reads `getComputedStyle`, and renders absolutely-positioned custom `<clviz-overlay>` / `<clviz-panel>` elements that use `all: initial` resets to avoid clashing with the host page. State (active modes) persists in `chrome.storage.local` across popup open/close, a hover-inspect mode renders a live info card of computed properties, and overlays re-flow on window resize. A guard variable prevents double-injection per tab.

![CSS Layout Visualizer popup](screenshots/css-layout-visualizer.png)

### ThemeForge

Applies **Dark, Light, Dim, Cyberpunk/Neon, and fully Custom** color themes to any webpage instantly (one CSS file per theme ships in `themes/`). The interesting technical detail is how it dodges site Content-Security-Policy: rather than injecting a `<style>` tag from the content script, the **background service worker injects theme CSS via `chrome.scripting.insertCSS()`**, which CSP cannot block. The content script's job shrinks to asking the background to restore the saved theme on load and answering `getTheme` queries from the popup; the active theme is tracked via a `data-themeforge` attribute on `<html>` and persisted per-URL through `chrome.storage`.

![ThemeForge popup](screenshots/theme-forge.png)

## Repositories

- **Digital Wellbeing** — https://github.com/prithwiraj84/Digital-Wellbeing-Parental-Control-Web-Chrome-Extension
- **Ultimate Media Controller** — https://github.com/prithwiraj84/Ultimate-Media-Controller
- **Frontend Snipper** — https://github.com/prithwiraj84/Frontend-Snipper
- **CSS Layout Visualizer** — https://github.com/Official-Avi/css-layout-visualizer-main
- **ThemeForge** — https://github.com/Official-Avi/theme-extention-main
