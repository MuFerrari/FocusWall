<p align="center">
  <img src="https://github.com/MuFerrari/focus_wall/blob/main/docs/logo_timer.png" alt="FocusWall" width="150"/>

<h1 align="center">FocusWall</h1>

<h3 align="center">Time Control & Website Blocking Extension</h3>

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)]()
[![Edge Add-ons](https://img.shields.io/badge/Edge-Extension-0078D4?style=for-the-badge&logo=microsoft-edge&logoColor=white)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)]()

> **Control your time. Eliminate distractions. Execute with discipline.**  
> FocusWall enforces digital boundaries by tracking usage and blocking access when limits are reached.
</p>

---

## 📋 Index

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Architecture & Technologies](#-architecture--technologies)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [How to Use](#-how-to-use)
- [Use Cases](#-use-cases)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 About the Project

**FocusWall** is a browser extension for Chrome and Microsoft Edge designed to **enforce productivity through controlled web usage**.

Unlike traditional blockers that rely on manual discipline, FocusWall acts as a **behavioral enforcement system** — automatically tracking time spent on specific websites and blocking access once predefined limits are exceeded.

### The Problem

| Without Control | With FocusWall |
|---|---|
| Endless scrolling | Time-limited usage |
| Loss of focus | Enforced discipline |
| Reactive behavior | Proactive control |
| “Just 5 more minutes” → 2 hours | Hard stop at limit |

---

## ✨ Features

### ⏱️ 1. Real-Time Usage Tracking
> *Core engine*

- Tracks time spent per domain
- Works across multiple tabs
- Persistent storage using `chrome.storage`

---

### 🚫 2. Automatic Website Blocking
> *Enforcement layer*

- Blocks access when limit is reached
- Redirects or overlays a blocking screen
- Prevents interaction with the page
Limit: 30 minutes (youtube.com)

[00:29:59] → Access allowed
[00:30:00] → 🚫 BLOCKED


---

### ⚙️ 3. Custom Time Limits

- Define limits per website
- Flexible configuration:
  - Daily limits
  - Session limits (future)

---

### 📊 4. Activity Insights (Planned)

- Time analytics dashboard
- Most time-consuming websites
- Behavioral patterns

---

### 🔐 5. Hard Enforcement Mode (Planned)

> No bypass. No excuses.

- Disable temporary overrides
- Lock settings with password
- Ideal for high-focus environments

---

## 🏗️ Architecture & Technologies

### Core Architecture


📦 Extension (Manifest V3)
├── background.js → time tracking & logic
├── content.js → UI blocking & page interaction
├── popup/ → user interface
└── chrome.storage → persistence


---

### Suggested Stack


Frontend:

JavaScript / TypeScript
HTML + CSS (or React for popup UI)

Storage:

chrome.storage.local

Browser APIs:

chrome.tabs
chrome.storage
chrome.scripting

Tooling:

Vite / Webpack
ESLint + Prettier

---

## 📦 Prerequisites

- Google Chrome `v114+`
- Microsoft Edge `v114+`

### For Development:

- Node.js `v18+`
- npm or pnpm

---

## 🚀 Installation

### Development Mode

```bash
# Clone repository
git clone https://github.com/your-username/focuswall.git

cd focuswall
Load Extension
1. Go to: edge://extensions or chrome://extensions
2. Enable "Developer Mode"
3. Click "Load unpacked"
4. Select project folder
🧭 How to Use
Basic Flow
Open the extension popup
Add a website (e.g. youtube.com)
Set a time limit (e.g. 30 minutes)
Start browsing
What happens:
Time is tracked automatically
When limit is reached:
→ Access is blocked instantly
🎯 Use Cases
👨‍💻 Developer

Problem: Constant distraction (YouTube, Reddit)
Solution: Controlled access during coding sessions

🎓 Student

Problem: Loss of focus during study
Solution: Hard limits on distracting platforms

🧠 High-Performance Individual

Problem: Lack of discipline enforcement
Solution: External system enforcing behavioral constraints

🗺️ Roadmap
v0.1 — MVP
✅ Track time per domain
✅ Basic blocking system

v0.2 — UX Improvements
🔲 Popup UI for configuration
🔲 Better blocking screen

v0.3 — Intelligence
🔲 Usage analytics dashboard
🔲 Smart suggestions

v1.0 — Public Release
🔲 Chrome Web Store
🔲 Edge Add-ons
🔲 Cross-device sync
🤝 Contributing
Fork the project
Create your branch:
git checkout -b feature/my-feature
Commit:
git commit -m "feat: add feature"
Push:
git push origin feature/my-feature
Open Pull Request
📄 License

This project is licensed under the MIT License.

<div align="center">

Built for execution, not intention.

FocusWall is not about productivity. It’s about control.

</div> ```
