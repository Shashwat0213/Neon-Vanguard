# 🚀 NEON VANGUARD

<p align="center">
  <a href="https://shashwat0213.github.io/Neon-Vanguard/" target="_blank">
    <img src="https://img.shields.io/badge/▶_PLAY_LIVE_WEBSITE-00F3FF?style=for-the-badge&logo=googlechrome&logoColor=050714" alt="Play Live Website" />
  </a>
</p>

**Neon Vanguard** is a fast-paced, retro-futuristic HTML5 Canvas arcade space shooter built as a Progressive Web App (PWA). Pilot your starfighter through endless waves of cyber-alien fleets, unleash EMP blasts, and defeat massive Dreadnought bosses right from your mobile or desktop browser.

---

## 🎮 Key Features

- **3 Selectable Starfighters:**
  - **Viper X:** Balanced twin-laser interceptor.
  - **Phantom:** High-speed craft with permanent rapid spread-shot.
  - **Titan:** Heavy armored vessel with extra hull integrity, starting shield, and bonus EMP charge.
- **Wave & Boss Progression:** Escalating enemy types (*Scouts*, *Seekers*, *Tanks*) with a **Dreadnought Boss** encounter every 3 waves.
- **Power-Ups & Tactical Weapons:** Collect **Rapid Fire**, **3X Triple Shot**, **Energy Shields**, and **EMP Blasts** to clear the screen in critical moments.
- **Synthesized Retro Audio:** Zero-dependency Web Audio API sound effects with a quick HUD mute toggle.
- **Progressive Web App (PWA):** Installable on Android, iOS, and Desktop with full offline support via Service Worker caching.

---

## 🕹️ Controls

- **Mobile / Touch:** Drag anywhere on the screen to steer your ship.
- **Desktop / Mouse:** Click and drag (or move cursor while holding) to steer.
- **Auto-Fire:** Enabled by default (can be toggled anytime from the top-right HUD).
- **EMP Blast:** Tap the **⚡ EMP** button at the bottom-left to wipe out enemy projectiles and damage all threats on screen.

---

## 📲 Install as an App (PWA)

1. Open the live game link in **Chrome**, **Edge**, or **Safari**:  
   👉 **[https://shashwat0213.github.io/Neon-Vanguard/](https://shashwat0213.github.io/Neon-Vanguard/)**
2. Tap the **Install App** button on the start screen (or open browser menu **⋮** → **Install app / Add to Home Screen**).
3. Launch **Neon Vanguard** directly from your home screen in full-screen mode—even offline!

---

## 📂 Project Structure

```text
Neon-Vanguard/
├── index.html             # Complete game engine, UI overlays & audio synthesizer
├── manifest.webmanifest   # PWA configuration & display settings
├── sw.js                  # Service Worker for offline caching
├── icon-192.png           # App icon (192x192)
├── icon-512.png           # App icon (512x512)
└── README.md              # Project documentation
