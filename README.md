<div align="center">

# 🕌 Mihrab Pro Widget (`محراب برو`)

**A Masjid-inspired, frameless floating desktop prayer widget for Windows, macOS, Linux, Android, and iOS.**

[![License: MIT](https://img.shields.io/badge/License-MIT-d8b25c.svg?style=for-the-badge)](mihrab-pro-widget-complete/mihrab-pro-widget/LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20iOS%20%7C%20Android-11382c.svg?style=for-the-badge)](#installation)
[![Prayer API](https://img.shields.io/badge/Prayer%20Times-AlAdhan%20Live%20API-2dd4bf.svg?style=for-the-badge)](#features)
[![Zero Bloat](https://img.shields.io/badge/Size-%3C%2025%20KB%20Core-f2d58a.svg?style=for-the-badge)](#quick-start)

<br/>

![Mihrab Pro Widget Main Preview](mihrab-pro-widget-complete/mihrab-pro-widget/assets/screenshot-main.png)

</div>

---

## ✨ Why Mihrab Pro Widget?

Most prayer apps sit hidden inside a browser tab or phone menu. **Mihrab Pro Widget** lives directly on your desktop with an authentic **Masjid silhouette crown** (central pointed dome, gold crescent finial, and twin flanking minarets) paired with an emerald 8-pointed Islamic geometric lattice and a sacred sanctuary hero card.

### Key Features

| Feature | Description |
| :--- | :--- |
| 🕌 **Masjid Silhouette Shell** | Frameless, transparent floating widget crowned with a central dome, gold crescent, and twin minarets that double as a drag handle. |
| ⏳ **Live Adhan & Iqama Countdowns** | Real-time tabular countdown (`HH:MM:SS`) to the next prayer with customizable Iqama offset (`+10` to `+25` mins). |
| 🔔 **Maqam Hijaz Audio & OS Alerts** | Built-in Web Audio API synthesized Adhan & Iqama chimes plus native desktop push notifications. |
| ✅ **7-Day Salah Accountability Log** | One-click status tracking (`✓ Prayed`, `⏰ Late`, `✕ Missed`) with a 7-day habit matrix saved locally. |
| 📍 **Auto GPS & City Search** | Automatic geolocation with Hijri & Gregorian calendars, Qibla bearing (`°`), and instant global city lookup. |
| 📿 **Built-in Adhkar & Tasbih** | Post-prayer Adhkar view with an interactive 33-bead digital Tasbih counter. |
| 🌐 **Bilingual Arabic / English** | Instant RTL/LTR toggle (`EN | ع`) with *Amiri*, *Tajawal*, and *Plus Jakarta Sans* typography. |

---

## 📸 Screenshots

| Main Floating Masjid Widget (`اليوم`) | 7-Day Prayer Log, Qibla & Adhan Settings (`السجل`) |
| :---: | :---: |
| ![Main Widget](mihrab-pro-widget-complete/mihrab-pro-widget/assets/screenshot-main.png) | ![Log and Settings](mihrab-pro-widget-complete/mihrab-pro-widget/assets/screenshot-log.png) |

---

## 🚀 Installation

### Option 1: Instant Zero-Install Run (Any OS)
1. Clone or download this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/mihrab-pro-widget.git
   cd mihrab-pro-widget/mihrab-pro-widget-complete/mihrab-pro-widget
   ```
2. Double-click `index.html` to launch it immediately in any modern browser, or install it as a standalone **Progressive Web App (PWA) / Desktop Window**:
   - **Chrome / Edge / Brave:** Open `index.html` → Click **⋮ (Menu)** → **Cast, save, and share** → **Install page as app…**
   - **macOS Safari:** Open `index.html` → **File** → **Add to Dock…**

---

### Option 2: Native Floating Transparent Desktop Widget (Windows, macOS, Linux)

Run **Mihrab Pro Widget** as a borderless, always-on-top desktop widget with transparent background support via Electron:

#### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher

#### Step-by-Step Setup
```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/mihrab-pro-widget.git
cd mihrab-pro-widget/mihrab-pro-widget-complete/mihrab-pro-widget

# 2. Install Electron dependencies
npm install

# 3. Launch the floating Masjid widget
npm start
```

#### Build Native Installers (`.exe`, `.dmg`, `.AppImage`)
```bash
# Windows Installer (.exe)
npm run build:win

# macOS Disk Image (.dmg)
npm run build:mac

# Linux AppImage (.AppImage)
npm run build:linux
```

---

### Option 3: iOS & Android Home Screen Widget
1. Host `index.html` for free via **GitHub Pages** (`Settings → Pages → Deploy from branch: main`).
2. **iPhone / iPad (iOS):** Open your GitHub Pages URL in **Safari** → Tap **Share** → **Add to Home Screen**.
3. **Android:** Open your GitHub Pages URL in **Chrome** → Tap **⋮** → **Add to Home screen** / **Install app**.

---

## 🗂️ Repository Structure

```text
mihrab-pro-widget/
├── README.md                         # Main repository documentation
└── mihrab-pro-widget-complete/
    └── mihrab-pro-widget/
        ├── assets/
        │   ├── screenshot-main.png   # Floating Masjid widget showcase
        │   └── screenshot-log.png    # 7-day log, Qibla & settings showcase
        ├── index.html                # Complete self-contained Mihrab Pro Widget UI & logic
        ├── main.js                   # Frameless transparent Electron desktop host
        ├── package.json              # Cross-platform build scripts (Win / Mac / Linux)
        ├── LICENSE                   # MIT License
        └── README.md                 # Project-specific documentation
```

---

## 🤝 Contributing

Contributions, new sanctuary wallpapers, and additional Adhan recitations are welcome!
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/new-sanctuary`)
3. Commit your changes (`git commit -m "Add Al-Aqsa sanctuary theme"`)
4. Push to the branch (`git push origin feature/new-sanctuary`)
5. Open a Pull Request

---

<div align="center">
  <sub>Built with devotion for the global Ummah • Powered by AlAdhan Prayer Times API</sub>
</div>
