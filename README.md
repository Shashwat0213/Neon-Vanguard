```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NEON VANGUARD — Arcade Space Shooter</title>
  <style>
    :root {
      --bg: #050714;
      --card: rgba(10, 16, 40, 0.85);
      --border: rgba(0, 243, 255, 0.3);
      --cyan: #00f3ff;
      --magenta: #ff007f;
      --green: #00ffaa;
      --gold: #ffd700;
      --text: #e2eeff;
      --muted: #8ea8cc;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: radial-gradient(circle at top, #0d1638 0%, var(--bg) 65%);
      color: var(--text);
      font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
      line-height: 1.65;
      padding: 28px 16px 60px;
      min-height: 100vh;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
    }

    .hero {
      text-align: center;
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 22px;
      padding: 36px 24px;
      margin-bottom: 24px;
      box-shadow: 0 0 36px rgba(0, 243, 255, 0.14);
    }

    .badge {
      display: inline-block;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 2px;
      color: var(--magenta);
      border: 1px solid rgba(255, 0, 127, 0.5);
      background: rgba(255, 0, 127, 0.12);
      padding: 4px 14px;
      border-radius: 999px;
      margin-bottom: 14px;
      text-transform: uppercase;
    }

    h1 {
      font-size: clamp(2rem, 6vw, 3.2rem);
      font-weight: 900;
      letter-spacing: 2.5px;
      background: linear-gradient(135deg, #00f3ff 15%, #ffffff 50%, #ff007f 85%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 14px rgba(0, 243, 255, 0.4));
      margin-bottom: 12px;
    }

    .hero p {
      max-width: 600px;
      margin: 0 auto 24px;
      color: var(--muted);
      font-size: 15px;
    }

    .cta-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 15px 32px;
      border-radius: 14px;
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 1.5px;
      text-decoration: none;
      text-transform: uppercase;
      color: #040714;
      background: linear-gradient(90deg, var(--cyan), var(--green));
      box-shadow: 0 0 24px rgba(0, 243, 255, 0.45);
      transition: transform 0.15s ease, box-shadow 0.2s ease;
    }

    .cta-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 32px rgba(0, 243, 255, 0.75);
    }

    .cta-btn.pink {
      color: #ffffff;
      background: linear-gradient(90deg, var(--magenta), #ff5500);
      box-shadow: 0 0 24px rgba(255, 0, 127, 0.45);
    }

    .section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 24px;
      margin-bottom: 20px;
    }

    h2 {
      font-size: 1.25rem;
      color: var(--cyan);
      letter-spacing: 1px;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    ul, ol {
      padding-left: 20px;
      color: var(--text);
    }

    li {
      margin-bottom: 10px;
    }

    li strong {
      color: #ffffff;
    }

    .ships-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin: 12px 0 16px;
    }

    .ship-card {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(0, 243, 255, 0.22);
      border-radius: 12px;
      padding: 14px;
    }

    .ship-card h3 {
      font-size: 15px;
      color: var(--gold);
      margin-bottom: 4px;
    }

    .ship-card p {
      font-size: 13px;
      color: var(--muted);
    }

    pre {
      background: #03050e;
      border: 1px solid rgba(0, 243, 255, 0.25);
      border-radius: 12px;
      padding: 16px;
      overflow-x: auto;
      font-family: 'Cascadia Code', 'Fira Code', Consolas, monospace;
      font-size: 13px;
      color: #9be7ff;
    }

    a.inline-link {
      color: var(--cyan);
      text-decoration: none;
      font-weight: 700;
    }

    a.inline-link:hover {
      text-decoration: underline;
    }

    .footer-cta {
      text-align: center;
      margin-top: 28px;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Hero Section -->
    <header class="hero">
      <div class="badge">HTML5 Canvas • Progressive Web App</div>
      <h1>🚀 NEON VANGUARD</h1>
      <p>
        A fast-paced, retro-futuristic arcade space shooter. Pilot your starfighter through endless waves of cyber-alien fleets, unleash EMP blasts, and defeat massive Dreadnought bosses right from your mobile or desktop browser.
      </p>
      <a class="cta-btn" href="https://shashwat0213.github.io/Neon-Vanguard/" target="_blank" rel="noopener noreferrer">
        ▶ Play Live Website
      </a>
    </header>

    <!-- Key Features -->
    <section class="section">
      <h2>🎮 Key Features</h2>
      <div class="ships-grid">
        <div class="ship-card">
          <h3>VIPER X</h3>
          <p>Balanced twin-laser interceptor built for agile precision.</p>
        </div>
        <div class="ship-card">
          <h3>PHANTOM</h3>
          <p>High-speed craft equipped with permanent rapid spread-shot.</p>
        </div>
        <div class="ship-card">
          <h3>TITAN</h3>
          <p>Heavy armored vessel with extra hull integrity, starting shield & bonus EMP charge.</p>
        </div>
      </div>
      <ul>
        <li><strong>Wave &amp; Boss Progression:</strong> Escalating enemy types (<em>Scouts</em>, <em>Seekers</em>, <em>Tanks</em>) with a <strong>Dreadnought Boss</strong> encounter every 3 waves.</li>
        <li><strong>Power-Ups &amp; Tactical Weapons:</strong> Collect <strong>Rapid Fire</strong>, <strong>3X Triple Shot</strong>, <strong>Energy Shields</strong>, and <strong>EMP Blasts</strong> to clear the screen in critical moments.</li>
        <li><strong>Synthesized Retro Audio:</strong> Zero-dependency Web Audio API sound effects with a quick HUD mute toggle.</li>
        <li><strong>Progressive Web App (PWA):</strong> Installable on Android, iOS, and Desktop with full offline support via Service Worker caching.</li>
      </ul>
    </section>

    <!-- Controls -->
    <section class="section">
      <h2>🕹️ Controls</h2>
      <ul>
        <li><strong>Mobile / Touch:</strong> Drag anywhere on the screen to steer your ship.</li>
        <li><strong>Desktop / Mouse:</strong> Click and drag (or move cursor while holding) to steer.</li>
        <li><strong>Auto-Fire:</strong> Enabled by default (can be toggled anytime from the top-right HUD).</li>
        <li><strong>EMP Blast:</strong> Tap the <strong>⚡ EMP</strong> button at the bottom-left to wipe out enemy projectiles and damage all threats on screen.</li>
      </ul>
    </section>

    <!-- PWA Installation -->
    <section class="section">
      <h2>📲 Install as an App (PWA)</h2>
      <ol>
        <li>Open the live game link in <strong>Chrome</strong>, <strong>Edge</strong>, or <strong>Safari</strong>:<br />
          👉 <a class="inline-link" href="https://shashwat0213.github.io/Neon-Vanguard/" target="_blank" rel="noopener noreferrer">https://shashwat0213.github.io/Neon-Vanguard/</a>
        </li>
        <li>Tap the <strong>Install App</strong> button on the start screen (or open browser menu <strong>⋮</strong> → <strong>Install app / Add to Home Screen</strong>).</li>
        <li>Launch <strong>Neon Vanguard</strong> directly from your home screen in full-screen mode—even offline!</li>
      </ol>
    </section>

    <!-- Project Structure -->
    <section class="section">
      <h2>📂 Project Structure</h2>
      <pre>Neon-Vanguard/
├── index.html             # Complete game engine, UI overlays &amp; audio synthesizer
├── manifest.webmanifest   # PWA configuration &amp; display settings
├── sw.js                  # Service Worker for offline caching
├── icon-192.png           # App icon (192x192)
├── icon-512.png           # App icon (512x512)
└── README.md              # Project documentation</pre>
    </section>

    <!-- Bottom Launch Button -->
    <div class="footer-cta">
      <a class="cta-btn pink" href="https://shashwat0213.github.io/Neon-Vanguard/" target="_blank" rel="noopener noreferrer">
        🚀 Launch Neon Vanguard
      </a>
    </div>
  </div>
</body>
</html>
```