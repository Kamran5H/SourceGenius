# ⚡ Source Genius — Autonomous Amazon Brand Website Finder

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/mv3/intro/)
[![Playwright](https://img.shields.io/badge/Playwright-Automated%20Browser-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)
[![VPN Controller](https://img.shields.io/badge/Stealth-Auto--Rotating%20VPN%20Proxy-FF4500?style=for-the-badge)](https://github.com/Kamran5H/SourceGenius)
[![Throughput](https://img.shields.io/badge/Throughput-10k%2B%20Brands%20%2F%20Day-10B981?style=for-the-badge)](https://github.com/Kamran5H/SourceGenius)

**Enterprise-grade Amazon wholesale sourcing pipeline combining a Manifest V3 Chrome Extension, anti-bot Playwright brand reader, automated VPN rotator, and multi-engine DNS discovery cascade.**

[Architecture](#-system-architecture) • [Components](#-core-components) • [Search Cascade](#-multi-tier-website-search-cascade) • [Quickstart](#-quick-start) • [License](#-license)

</div>

---

## 🌟 Executive Overview

**Source Genius** is a full-stack automated intelligence platform built for professional Amazon wholesale distributors, private-label sourcers, and e-commerce aggregators. It automates the tedious manual bottleneck of locating direct manufacturer and brand owner websites from raw Amazon ASINs and product listings.

By orchestrating an anti-detection Chrome sidepanel extension, a local headless browser reader, an automated Windows VPN rotator, and a 6-tier search cascade, Source Genius reliably uncovers official brand domains, wholesale inquiry contact endpoints, and direct supplier relationships at scale.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Amazon Product Listing / ASIN Batch] --> B[Chrome Extension: Manifest V3 Sidepanel]
    B -->|Local Loopback API: 127.0.0.1| C[Playwright Brand Reader Daemon]
    
    subgraph AntiDetection [Resilient Ingestion Engine]
        C -->|Anti-Bot Flags Patched| D[Amazon DOM Parser]
        E[VPN Controller Daemon] -->|Auto-Rotate IP on Challenge| D
    end
    
    D -->|Extract Verified Brand Entity| F{Multi-Tier Domain Cascade}
    
    subgraph SearchCascade [Autonomous Verification Cascade]
        F --> G1[Tier 1: Direct DNS & WHOIS Probing]
        F --> G2[Tier 2: DuckDuckGo Zero-Telemetry]
        F --> G3[Tier 3: Yahoo & Mojeek Search Fallback]
        F --> G4[Tier 4: Brave Search API]
    end
    
    SearchCascade -->|Rank & Validate Domain| H[Official Brand Domain Resolved]
    H --> B
    H -->|Cloud Streaming POST| I[Google Sheets / Apps Script Sync]
    H --> J[(Local SQLite Warehouse / CSV Export)]
```

---

## 🧩 Core Components

### 1. `brand-finder-extension-v7.1.11/` — Manifest V3 Chrome Extension (`v7.1.54`)
The primary operator console. Running natively in the Chrome Sidepanel, it provides:
- Live status telemetry, real-time extraction queues, and lead tables with `validateResult()` quality gating
- Automated tab listener and tabless fast-path extracting ASINs and brands directly from Amazon
- Adaptive AIMD rate controller with `_sgRuntime` backoff persistence across MV3 service-worker restarts
- Integrated `watchdog.js` and `stealth.js` content scripts plus Google Sheets sync (`user-livewrite.gs`)

### 2. `amazon-playwright-scraper/` — Standalone Keyword→ASIN Playwright Reader
A local Node.js/Express server (`server.js` on `127.0.0.1:3000`) that drives real headed Chromium instances via Playwright to search Amazon by keyword and extract validated ASIN records (`validateAsinRecord()`), quarantining malformed rows into `*.needs_review.csv`.

### 3. `sg-vpn-controller/` — Companion IP-Rotation Chrome Extension (MV3)
A dedicated Manifest V3 extension that rotates outbound proxy endpoints for `amazon.*` domains via deterministic `chrome.proxy` PAC routing (`; DIRECT` fallback) or optional native-host VPN control.

### 4. `sg-vpn-native-host/` — Native Messaging Host
Node.js native-messaging host (`host.mjs`) and AutoHotkey automation script (`UrbanVPN.ahk`) for desktop VPN fallback integration.

---

## 🔍 Multi-Tier Website Search Cascade

Source Genius validates official brand domains through an intelligent fallback cascade:

| Tier | Engine / Protocol | Characteristics |
| :--- | :--- | :--- |
| **Tier 1** | **Direct DNS Probing** | Tries `[brand].com`, `[brand].co`, `get[brand].com` with MX/A record verification. |
| **Tier 2** | **DuckDuckGo API** | High-precision zero-telemetry search matching brand keywords and trademark entities. |
| **Tier 3** | **Yahoo & Mojeek** | Independent search index fallback avoiding Google rate limits. |
| **Tier 4** | **Brave Search API** | Global privacy-preserving web index for ambiguous or international brand names. |

---

## ⚡ Quick Start

### 1. Clone & Run Unit Tests
```bash
git clone https://github.com/Kamran5H/SourceGenius.git
cd SourceGenius

# Run the 65-test verification suite (Node.js built-in test runner)
npm test
```

### 2. Launch Local Playwright Reader
```bash
cd amazon-playwright-scraper
npm install
node server.js
```

### 3. Load Extension in Chrome
1. Navigate to `chrome://extensions/` in Google Chrome.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select the `brand-finder-extension-v7.1.11/` folder (and optionally `sg-vpn-controller/`).
4. Open the Source Genius Sidepanel and begin sourcing!

---

## 📜 License

This project is open-source and released under the [MIT License](LICENSE).  
Copyright (c) 2024-2026 **Kamran Ashraf**.

---

<div align="center">

<a href="https://github.com/Kamran5H">
  <img src="https://raw.githubusercontent.com/Kamran5H/Kamran5H/main/assets/kamran-developer-badge.png" width="85" height="85" style="border-radius: 50%; border: 2px solid #00F2FE; box-shadow: 0 4px 14px rgba(0,0,0,0.18);" alt="Developer: Kamran Ashraf" />
</a>

<br/>

### 👨‍💻 **Developer:** [Kamran Ashraf](https://github.com/Kamran5H)
*AI Systems Architect • Computational Physical Chemist • Automation Pioneer*

[![Developer Profile](https://img.shields.io/badge/GitHub-Kamran5H-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kamran5H)
[![Developer Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-00F2FE?style=flat-square&logo=vercel&logoColor=black)](https://kamranashraf.is-a.dev/)
[![Contact Email](https://img.shields.io/badge/Email-chkamran32b%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:chkamran32b@gmail.com)

</div>

