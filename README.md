# koon-A-Squshy

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
<title>Koon a squishy</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Nunito:wght@600;700;800&family=Quicksand:wght@500;600;700&display=swap" rel="stylesheet" />
<style>
  :root {
    --lav-100: #fbf3ff;
    --lav-200: #f3dcff;
    --lav-300: #e5b8ff;
    --pink-200: #ffd4eb;
    --pink-300: #ff9fd2;
    --pink-400: #ff6fb9;
    --magenta: #d946ef;
    --berry-700: #6b2166;
    --berry-800: #4c144a;
    --berry-900: #350b35;
    --cream: #fff9fb;
    --shadow-berry: rgba(76, 20, 74, 0.28);
    --sat: env(safe-area-inset-top, 0px);
    --sab: env(safe-area-inset-bottom, 0px);
    --sal: env(safe-area-inset-left, 0px);
    --sar: env(safe-area-inset-right, 0px);
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
    -webkit-user-select: none;
  }

  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100dvh;
    overflow: hidden;
    font-family: 'Fredoka', 'Nunito', 'Quicksand', sans-serif;
    background: linear-gradient(145deg, #f8d8ff 0%, #ffd0ea 50%, #e7c6ff 100%);
    color: var(--berry-800);
    touch-action: manipulation;
  }

  /* Subtle dreamy paper/grain + polka texture overlay */
  body::after {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 2;
    opacity: 0.055;
    background-image:
      radial-gradient(#fff 1.2px, transparent 1.2px),
      repeating-linear-gradient(45deg, rgba(168,85,247,0.35) 0 2px, transparent 2px 14px);
    background-size: 26px 26px, 28px 28px;
  }

  /* Main canvas covers viewport */
  #gameCanvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    touch-action: none;
    cursor: none;
    z-index: 1;
  }

  /* Puffy kawaii pill button style */
  .pill-btn {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    border: 3px solid var(--berry-800);
    border-radius: 999px;
    background: linear-gradient(180deg, #fff8fc 0%, #ffd8ee 100%);
    color: var(--berry-800);
    font-family: 'Fredoka', 'Nunito', 'Quicksand', sans-serif;
    font-weight: 600;
    font-size: 13px;
    padding: 6px 12px;
    letter-spacing: 0.35px;
    box-shadow:
      0 4px 0 var(--berry-800),
      0 6px 14px var(--shadow-berry),
      inset 0 2px 0 rgba(255, 255, 255, 0.9);
    cursor: pointer;
    transition: transform 0.14s cubic-bezier(.34,1.56,.64,1), box-shadow 0.12s ease, filter 0.15s ease;
    white-space: nowrap;
  }
  .pill-btn::before {
    content: "";
    position: absolute;
    top: 3px;
    left: 12%;
    right: 12%;
    height: 36%;
    border-radius: 999px;
    background: linear-gradient(180deg, rgba(255,255,255,0.85), rgba(255,255,255,0.1));
    pointer-events: none;
  }
  .pill-btn:hover { filter: brightness(1.04); transform: translateY(-1px); }
  .pill-btn:active {
    transform: translateY(3px) scale(0.97);
    box-shadow: 0 1px 0 var(--berry-800), 0 2px 6px var(--shadow-berry), inset 0 2px 0 rgba(255,255,255,0.7);
  }
  .pill-btn.active {
    background: linear-gradient(180deg, #ff9fd2 0%, #d946ef 100%);
    color: #fff;
    text-shadow: 0 1px 0 rgba(76,20,74,0.5);
  }
  .pill-btn.gold {
    background: linear-gradient(180deg, #fff5b8 0%, #ffc857 100%);
  }
  .pill-btn.mint {
    background: linear-gradient(180deg, #e0fff2 0%, #9ff5d0 100%);
  }
  .pill-btn.lav {
    background: linear-gradient(180deg, #f3e0ff 0%, #cf9fff 100%);
  }
  .pill-btn.dev {
    background: linear-gradient(180deg, rgba(243,232,255,0.92) 0%, rgba(216,180,254,0.92) 100%);
    color: #581c87;
    border-style: dashed;
  }
  .pill-btn.icon-only {
    width: 38px;
    height: 38px;
    padding: 0;
    font-size: 17px;
  }

  /* HUD Layer */
  #hud {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 10;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: calc(8px + var(--sat)) calc(10px + var(--sar)) calc(8px + var(--sab)) calc(10px + var(--sal));
  }
  #hud > * { pointer-events: auto; }

  .top-hud {
    display: flex;
    flex-direction: column;
    gap: 6px;
    max-width: 100%;
  }

  .hud-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    flex-wrap: wrap;
  }

  .hud-group {
    display: flex;
    align-items: center;
    gap: 6px;
    flex-wrap: wrap;
  }

  /* Mini audio box & visualizer */
  .audio-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: rgba(255, 248, 252, 0.88);
    border: 3px solid var(--berry-800);
    border-radius: 999px;
    padding: 3px 10px 3px 6px;
    box-shadow: 0 3px 0 var(--berry-800), inset 0 2px 0 #fff;
    backdrop-filter: blur(8px);
  }
  .audio-pill input[type="range"] {
    width: 58px;
    accent-color: #d946ef;
    cursor: pointer;
  }
  #vizCanvas {
    width: 44px;
    height: 22px;
    border-radius: 8px;
    background: rgba(233, 184, 255, 0.35);
    display: block;
  }

  /* Progress Bar Card */
  .progress-wrap {
    align-self: center;
    width: min(560px, 100%);
    background: rgba(255, 248, 252, 0.88);
    background-image: radial-gradient(rgba(216,180,254,0.22) 1.5px, transparent 1.5px);
    background-size: 14px 14px;
    border: 3px solid var(--berry-800);
    border-radius: 22px;
    padding: 5px 10px 6px;
    box-shadow: 0 4px 0 var(--berry-800), 0 8px 18px var(--shadow-berry), inset 0 2px 0 #fff;
    backdrop-filter: blur(8px);
  }
  /* Dev Popover Strip */
  #devStrip {
    display: none;
    align-self: center;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
    gap: 6px;
    background: rgba(250, 245, 255, 0.94);
    border: 3px dashed #7e22ce;
    border-radius: 999px;
    padding: 5px 12px;
    box-shadow: 0 4px 0 var(--berry-800), 0 8px 18px var(--shadow-berry);
    backdrop-filter: blur(8px);
    animation: jellyPop 0.22s cubic-bezier(.34,1.56,.64,1);
  }
  #devStrip.open { display: flex; }
  @keyframes jellyPop {
    0% { transform: scale(0.85) translateY(-6px); opacity: 0; }
    100% { transform: scale(1) translateY(0); opacity: 1; }
  }
  .progress-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 12px;
    font-weight: 700;
    margin-bottom: 4px;
    gap: 8px;
  }
  .progress-track {
    position: relative;
    height: 12px;
    border-radius: 999px;
    background: #efd6f7;
    border: 2px solid var(--berry-800);
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    width: 0%;
    border-radius: 999px;
    background: linear-gradient(90deg, #ff7ec7, #c084fc, #ff9fd2);
    background-size: 200% 100%;
    animation: shimmerBar 2.8s linear infinite;
    transition: width 0.25s cubic-bezier(.34,1.56,.64,1);
    box-shadow: inset 0 2px 0 rgba(255,255,255,0.6);
  }
  @keyframes shimmerBar {
    0% { background-position: 0% 50%; }
    100% { background-position: 200% 50%; }
  }

  /* Bottom Dock */
  .bottom-dock {
    display: flex;
    flex-direction: column;
    gap: 6px;
    width: 100%;
    max-width: 980px;
    align-self: center;
  }

  .tools-bar {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    flex-wrap: wrap;
  }

  .tool-btn {
    padding: 5px 10px;
    font-size: 12px;
    border-radius: 16px;
  }

  .item-strip-shell {
    display: flex;
    align-items: center;
    gap: 6px;
    background: rgba(255, 245, 252, 0.88);
    border: 3px solid var(--berry-800);
    border-radius: 24px;
    padding: 5px 7px;
    box-shadow: 0 5px 0 var(--berry-800), 0 10px 22px var(--shadow-berry), inset 0 2px 0 #fff;
    backdrop-filter: blur(10px);
  }

  .item-strip {
    display: flex;
    align-items: center;
    gap: 6px;
    overflow-x: auto;
    scroll-behavior: smooth;
    padding: 2px 2px 4px;
    flex: 1;
    scrollbar-width: none;
  }
  .item-strip::-webkit-scrollbar { display: none; }

  .item-chip {
    position: relative;
    flex: 0 0 auto;
    width: 58px;
    height: 54px;
    border-radius: 16px;
    border: 2.5px solid var(--berry-800);
    background: linear-gradient(180deg, #fff, #ffe6f5);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    box-shadow: 0 3px 0 var(--berry-800);
    transition: transform 0.14s cubic-bezier(.34,1.56,.64,1);
    padding: 2px;
  }
  .item-chip:hover { transform: translateY(-2px); }
  .item-chip.active {
    background: linear-gradient(180deg, #ff9fd2, #c084fc);
    transform: translateY(-3px) scale(1.06);
    box-shadow: 0 4px 0 var(--berry-800), 0 0 0 3px #fff;
  }
  .item-chip.locked {
    background: linear-gradient(180deg, #eadcf0, #d4c0df);
    opacity: 0.8;
    cursor: not-allowed;
  }
  .item-chip .chip-emoji { font-size: 21px; line-height: 1; }
  .item-chip .chip-num {
    font-size: 9px;
    font-weight: 700;
    color: var(--berry-800);
    margin-top: 2px;
    line-height: 1;
  }
  .item-chip.active .chip-num { color: #fff; }
  .item-chip .lock-badge {
    position: absolute;
    bottom: -4px;
    background: var(--berry-800);
    color: #fff;
    font-size: 9px;
    font-weight: 700;
    padding: 1px 5px;
    border-radius: 999px;
    line-height: 1.2;
  }

  /* Welcome Screen Overlay */
  #welcomeScreen {
    position: fixed;
    inset: 0;
    z-index: 50;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    background:
      radial-gradient(circle at 18% 22%, rgba(255, 255, 255, 0.72) 0%, transparent 40%),
      radial-gradient(circle at 82% 78%, rgba(255, 168, 224, 0.72) 0%, transparent 44%),
      repeating-linear-gradient(45deg, rgba(255,255,255,0.18) 0 14px, transparent 14px 28px),
      repeating-linear-gradient(-45deg, rgba(217,70,239,0.06) 0 14px, transparent 14px 28px),
      radial-gradient(rgba(255,255,255,0.55) 2.5px, transparent 2.5px),
      linear-gradient(145deg, #f3c4ff 0%, #ffb7df 48%, #d7b2ff 100%);
    background-size: auto, auto, auto, auto, 32px 32px, auto;
    transition: opacity 0.45s ease, transform 0.45s ease;
  }
  #welcomeScreen.hidden {
    opacity: 0;
    transform: scale(1.06);
    pointer-events: none;
  }

  .welcome-card {
    position: relative;
    width: min(440px, 96vw);
    background:
      radial-gradient(rgba(255,159,210,0.22) 2px, transparent 2px),
      linear-gradient(180deg, rgba(255,250,254,0.96), rgba(255,226,245,0.95));
    background-size: 20px 20px, auto;
    border: 4px solid var(--berry-800);
    border-radius: 36px;
    padding: 28px 22px 24px;
    text-align: center;
    box-shadow:
      0 10px 0 var(--berry-800),
      0 22px 45px rgba(76, 20, 74, 0.3),
      inset 0 4px 0 rgba(255,255,255,0.95);
    animation: floatCard 3.6s ease-in-out infinite;
  }
  @keyframes floatCard {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-7px); }
  }

  .game-title {
    font-family: 'Fredoka', 'Nunito', 'Quicksand', sans-serif;
    font-weight: 700;
    font-size: clamp(38px, 9.5vw, 54px);
    line-height: 1.06;
    margin: 4px 0 10px;
    background: linear-gradient(180deg, #ff7ec7 0%, #c084fc 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    -webkit-text-stroke: 1.5px rgba(255, 255, 255, 0.85);
    filter: drop-shadow(0 5px 0 rgba(107, 33, 102, 0.22));
    letter-spacing: 0.8px;
  }

  .subtitle {
    font-family: 'Nunito', 'Quicksand', sans-serif;
    font-size: 15px;
    font-weight: 700;
    color: var(--berry-700);
    margin-bottom: 18px;
    letter-spacing: 0.25px;
  }

  .subtitle {
    font-size: 15px;
    font-weight: 600;
    color: var(--berry-700);
    margin-bottom: 18px;
  }

  .play-btn {
    width: 100%;
    max-width: 240px;
    font-size: 24px;
    padding: 14px 28px;
    background: linear-gradient(180deg, #ff96cf 0%, #e13ef2 100%);
    color: #fff;
    border-width: 4px;
    box-shadow: 0 7px 0 var(--berry-800), 0 14px 24px rgba(192,38,211,0.35), inset 0 3px 0 rgba(255,255,255,0.65);
    animation: jellyPulse 2.2s ease-in-out infinite;
    margin-bottom: 16px;
  }
  @keyframes jellyPulse {
    0%, 100% { transform: scale(1, 1); }
    50% { transform: scale(1.04, 0.97); }
  }

  .welcome-toggles {
    display: flex;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 14px;
  }

  .headphone-tip {
    display: inline-block;
    font-size: 12px;
    font-weight: 700;
    color: var(--berry-700);
    background: rgba(255, 255, 255, 0.78);
    border: 2px dashed #c084fc;
    border-radius: 999px;
    padding: 5px 14px;
  }

  .floater {
    position: absolute;
    font-size: 28px;
    pointer-events: none;
    animation: bob 3s ease-in-out infinite;
    filter: drop-shadow(0 4px 6px rgba(76,20,74,0.2));
  }
  @keyframes bob {
    0%, 100% { transform: translateY(0) rotate(-6deg); }
    50% { transform: translateY(-10px) rotate(6deg); }
  }

  /* Modal (Shop & Scenes) */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 40;
    background: rgba(53, 11, 53, 0.45);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease;
  }
  .modal-backdrop.open {
    opacity: 1;
    pointer-events: auto;
  }
  .modal-card {
    width: min(560px, 100%);
    max-height: 82dvh;
    overflow-y: auto;
    background:
      radial-gradient(rgba(216,180,254,0.22) 1.8px, transparent 1.8px),
      repeating-linear-gradient(90deg, rgba(255,182,225,0.12) 0 18px, transparent 18px 36px),
      linear-gradient(180deg, #fff9fd 0%, #ffe6f5 100%);
    background-size: 22px 22px, auto, auto;
    border: 4px solid var(--berry-800);
    border-radius: 30px;
    padding: 18px;
    box-shadow: 0 10px 0 var(--berry-800), 0 24px 48px rgba(0,0,0,0.3);
  }
  .modal-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
    gap: 10px;
  }
  .modal-title {
    font-family: 'Fredoka', 'Nunito', 'Quicksand', sans-serif;
    font-weight: 700;
    font-size: 25px;
    margin: 0;
    color: var(--berry-800);
    letter-spacing: 0.4px;
  }
  .grid-cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 10px;
  }
  .shop-item {
    background: #fff;
    border: 3px solid var(--berry-800);
    border-radius: 20px;
    padding: 10px 12px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 8px;
    box-shadow: 0 4px 0 var(--berry-800);
  }
  .shop-item-top {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .shop-item-icon {
    font-size: 26px;
    width: 42px;
    height: 42px;
    border-radius: 14px;
    background: #fce7f3;
    border: 2px solid var(--berry-800);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .shop-item-name { font-weight: 700; font-size: 14px; line-height: 1.1; }
  .shop-item-desc { font-size: 11px; color: var(--berry-700); opacity: 0.9; }
  .scene-preview {
    height: 48px;
    border-radius: 14px;
    border: 2px solid var(--berry-800);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 22px;
  }

  /* Celebratory Unlock Toast */
  #toast {
    position: fixed;
    top: calc(108px + var(--sat));
    left: 50%;
    transform: translate(-50%, -24px) scale(0.85);
    z-index: 45;
    background: linear-gradient(180deg, #fff8d6 0%, #ffb6e1 100%);
    border: 3.5px solid var(--berry-800);
    border-radius: 999px;
    padding: 8px 18px;
    font-weight: 700;
    font-size: 15px;
    color: var(--berry-800);
    box-shadow: 0 6px 0 var(--berry-800), 0 12px 24px rgba(76,20,74,0.3);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease, transform 0.35s cubic-bezier(.34,1.56,.64,1);
    white-space: nowrap;
    max-width: 92vw;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  #toast.show {
    opacity: 1;
    transform: translate(-50%, 0) scale(1);
  }

  @media (max-width: 600px) {
    .pill-btn { font-size: 11.5px; padding: 5px 9px; }
    .pill-btn.icon-only { width: 34px; height: 34px; font-size: 15px; }
    .audio-pill input[type="range"] { width: 42px; }
    .item-chip { width: 52px; height: 48px; }
    .item-chip .chip-emoji { font-size: 18px; }
    .grid-cards { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<canvas id="gameCanvas"></canvas>

<!-- In-Game HUD -->
<div id="hud">
  <div class="top-hud">
    <div class="hud-row">
      <div class="hud-group">
        <button class="pill-btn icon-only" id="homeBtn" title="Home">🏠</button>
        <button class="pill-btn gold" id="shopBtn">🛍️ Shop <span id="currencyBadge">0</span></button>
        <button class="pill-btn lav" id="scenesBtn">🎀 Scenes</button>
        <button class="pill-btn mint" id="redipBtn">✨ Re-Dip</button>
        <button class="pill-btn dev" id="devToggleBtn" title="Developer Testing Tools">🛠️ DEV</button>
      </div>
      <div class="hud-group">
        <button class="pill-btn active" id="bgmBtn">🎵 On</button>
        <div class="audio-pill">
          <button class="pill-btn icon-only" id="sfxMuteBtn" style="width:28px;height:28px;font-size:13px;border-width:2px;box-shadow:0 2px 0 var(--berry-800);" title="Mute SFX">🔊</button>
          <input type="range" id="sfxVol" min="0" max="1" step="0.05" value="0.85" aria-label="SFX Volume" />
          <canvas id="vizCanvas" width="88" height="44"></canvas>
        </div>
      </div>
    </div>

    <!-- Mini Developer Testing Strip -->
    <div id="devStrip">
      <button class="pill-btn gold" id="devAdd100">+100 Cracks</button>
      <button class="pill-btn gold" id="devAdd1000">+1000 Cracks</button>
      <button class="pill-btn lav" id="devUnlockAll">Unlock All 25</button>
      <button class="pill-btn" id="devReset">Reset Save</button>
    </div>

    <!-- Crack Milestone Progress Bar -->
    <div class="progress-wrap">
      <div class="progress-meta">
        <span id="activeItemLabel">🧈 #1 Hard Wax Butter Bar</span>
        <span id="progressLabel">0 / 15 cracks → Lavender Sugar Wax Cube</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="progressFill"></div>
      </div>
    </div>
  </div>

  <!-- Bottom Dock: Tools + Item Strip -->
  <div class="bottom-dock">
    <div class="tools-bar" id="toolsBar"></div>
    <div class="item-strip-shell">
      <button class="pill-btn icon-only" id="prevItemBtn" title="Previous Item">◀</button>
      <div class="item-strip" id="itemStrip"></div>
      <button class="pill-btn icon-only" id="nextItemBtn" title="Next Item">▶</button>
    </div>
  </div>
</div>

<!-- Celebratory Unlock Toast -->
<div id="toast">✨ New ASMR Toy Unlocked!</div>

<!-- Welcome Screen Overlay -->
<div id="welcomeScreen">
  <div class="welcome-card">
    <div class="floater" style="top:-22px;left:-14px;">🧁</div>
    <div class="floater" style="top:-18px;right:-10px;animation-delay:0.8s;">🍓</div>
    <div class="floater" style="bottom:-18px;left:12px;animation-delay:1.4s;">✨</div>
    <div class="floater" style="bottom:-20px;right:14px;animation-delay:0.4s;">💜</div>

    <div style="font-size:13px;font-weight:700;letter-spacing:1px;color:#a21caf;text-transform:uppercase;">First-Person ASMR Toybox</div>
    <h1 class="game-title">Koon a squishy</h1>
    <div class="subtitle">Squish, tap, crack &amp; re-dip 25 dreamy sensory treats!</div>

    <button class="pill-btn play-btn" id="playBtn">Play ✨</button>

    <div class="welcome-toggles">
      <button class="pill-btn active" id="welcomeBgmBtn">🎵 Music: On</button>
      <button class="pill-btn active" id="welcomeSfxBtn">🎧 ASMR SFX: On</button>
    </div>

    <div class="headphone-tip">Best with headphones 🎧 for crisp stereo ASMR</div>
  </div>
</div>

<!-- Shop Modal -->
<div class="modal-backdrop" id="shopModal">
  <div class="modal-card">
    <div class="modal-header">
      <h2 class="modal-title">🛍️ Crack Shop</h2>
      <div style="display:flex;align-items:center;gap:8px;">
        <span class="pill-btn gold" style="pointer-events:none;">✨ <span id="shopCurrency">0</span></span>
        <button class="pill-btn icon-only" id="closeShopBtn">✕</button>
      </div>
    </div>
    <div class="grid-cards" id="shopGrid"></div>
  </div>
</div>

<!-- Scenes Modal -->
<div class="modal-backdrop" id="scenesModal">
  <div class="modal-card">
    <div class="modal-header">
      <h2 class="modal-title">🎀 Desk Scenes</h2>
      <button class="pill-btn icon-only" id="closeScenesBtn">✕</button>
    </div>
    <div class="grid-cards" id="scenesGrid"></div>
  </div>
</div>

<script>
(() => {
  'use strict';

  /* =========================================================
     1. DATA: 25 ASMR ITEMS, 5 TOOLS, 6 SCENES, SHOP UPGRADES
     ========================================================= */
  const ITEMS = [
    { id:1,  name:'Hard Wax Butter Bar',     unlock:0,   emoji:'🧈', shape:'bar',      base:'#fff3a8', top:'#fffbe0', side:'#edd86e', accent:'#f7d94c', sound:'wax',    particle:'#fff2a6', gloss:0.35, wobble:0.35 },
    { id:2,  name:'Nail Polish Strawberry',  unlock:0,   emoji:'🍓', shape:'bar',      base:'#ff75b5', top:'#ffa3ce', side:'#e0438e', accent:'#ff2e88', sound:'enamel', particle:'#ff8cc6', gloss:0.95, wobble:0.25 },
    { id:3,  name:'Soft Wax Four-Bump Bar',  unlock:0,   emoji:'🧈', shape:'fourbump', base:'#ffe1a1', top:'#fff0cc', side:'#e6bc6a', accent:'#ffd166', sound:'wax',    particle:'#ffe5a3', gloss:0.45, wobble:0.55 },
    { id:4,  name:'Plaster Milk Carton Bar', unlock:0,   emoji:'🥛', shape:'bar',      base:'#f7f3f5', top:'#ffffff', side:'#dcd3db', accent:'#4a3b47', sound:'chalk',  particle:'#ffffff', gloss:0.08, wobble:0.12 },
    { id:5,  name:'Jelly Amber Bar',         unlock:0,   emoji:'🍯', shape:'bar',      base:'#e8913a', top:'#ffbe73', side:'#b85d19', accent:'#ffd08a', sound:'jelly',  particle:'#ffb561', gloss:0.98, wobble:0.95 },

    { id:6,  name:'Lavender Sugar Wax Cube', unlock:15,  emoji:'🪻', shape:'cube',     base:'#c9a0ff', top:'#e5ccff', side:'#a171e0', accent:'#ffffff', sound:'wax',    particle:'#e0c3ff', gloss:0.4,  wobble:0.4 },
    { id:7,  name:'Pink Marshmallow Puff',   unlock:30,  emoji:'☁️', shape:'puff',     base:'#ffc6e2', top:'#ffe8f3', side:'#f29bc6', accent:'#ffffff', sound:'foam',   particle:'#ffd9eb', gloss:0.12, wobble:0.92 },
    { id:8,  name:'Glazed Berry Donut',      unlock:45,  emoji:'🍩', shape:'donut',    base:'#d96aa8', top:'#ff9ad2', side:'#b54b87', accent:'#fff59d', sound:'enamel', particle:'#ffb5df', gloss:0.88, wobble:0.45 },
    { id:9,  name:'Matcha Mochi Pillow',     unlock:60,  emoji:'🍵', shape:'pillow',   base:'#9be09f', top:'#c7f2c9', side:'#72ba76', accent:'#f3ffe8', sound:'foam',   particle:'#b8f0bb', gloss:0.18, wobble:0.88 },
    { id:10, name:'Crystal Violet Jelly',    unlock:75,  emoji:'🔮', shape:'cube',     base:'#a855f7', top:'#d8b4fe', side:'#7e22ce', accent:'#f5d0fe', sound:'jelly',  particle:'#d8b4fe', gloss:0.99, wobble:0.98 },
    { id:11, name:'Honeycomb Wax Hexagon',   unlock:90,  emoji:'🐝', shape:'hex',      base:'#f7b93e', top:'#ffe082', side:'#d48f17', accent:'#fff8d6', sound:'wax',    particle:'#ffd56b', gloss:0.5,  wobble:0.32 },
    { id:12, name:'Cotton Candy Foam Roll',  unlock:110, emoji:'🍭', shape:'roll',     base:'#ffa8dc', top:'#d4eaff', side:'#e87ec0', accent:'#ffffff', sound:'foam',   particle:'#ffd0f0', gloss:0.15, wobble:0.86 },
    { id:13, name:'Taro Paste Swirl Roll',   unlock:130, emoji:'🍥', shape:'roll',     base:'#b794f4', top:'#e9d8fd', side:'#8f6bd1', accent:'#fff5fb', sound:'foam',   particle:'#d6bcfa', gloss:0.25, wobble:0.78 },
    { id:14, name:'Frosted Vanilla Wafer',   unlock:150, emoji:'🧇', shape:'bar',      base:'#f5dcb3', top:'#fff8eb', side:'#d6b078', accent:'#fffdf7', sound:'chalk',  particle:'#fff0d4', gloss:0.22, wobble:0.16 },
    { id:15, name:'Bubblegum Slime Jar',     unlock:175, emoji:'🫧', shape:'jar',      base:'#ff74c4', top:'#ffb8e2', side:'#d93e9a', accent:'#fff',    sound:'jelly',  particle:'#ff99d6', gloss:0.96, wobble:1.0 },
    { id:16, name:'Peach Sorbet Wax Scoop',  unlock:200, emoji:'🍑', shape:'scoop',    base:'#ffb08e', top:'#ffd9c7', side:'#e3825b', accent:'#fff1e6', sound:'wax',    particle:'#ffcbb3', gloss:0.42, wobble:0.45 },
    { id:17, name:'Pudding Caramel Dome',    unlock:230, emoji:'🍮', shape:'dome',     base:'#ffd97d', top:'#6e3b1e', side:'#e0ad43', accent:'#fff3c4', sound:'jelly',  particle:'#ffe299', gloss:0.92, wobble:0.98 },
    { id:18, name:'Choco-Mint Crackle Bark', unlock:260, emoji:'🍫', shape:'bar',      base:'#7be3c3', top:'#4b2e26', side:'#4db899', accent:'#b9ffea', sound:'chalk',  particle:'#8ff2d4', gloss:0.55, wobble:0.2 },
    { id:19, name:'Lychee Jelly Pearls',     unlock:290, emoji:'🧋', shape:'cluster',  base:'#ffe6f2', top:'#ffffff', side:'#f2b8d5', accent:'#ff99c8', sound:'jelly',  particle:'#ffffff', gloss:0.94, wobble:0.9 },
    { id:20, name:'Starlight Moon Cake',     unlock:320, emoji:'🌙', shape:'circle',   base:'#a78bfa', top:'#fde68a', side:'#7c3aed', accent:'#fef9c3', sound:'enamel', particle:'#fde047', gloss:0.85, wobble:0.35 },
    { id:21, name:'Velvet Rose Clay Heart',  unlock:355, emoji:'💗', shape:'heart',    base:'#f472b6', top:'#fbcfe8', side:'#db2777', accent:'#fff1f2', sound:'foam',   particle:'#f9a8d4', gloss:0.28, wobble:0.65 },
    { id:22, name:'Crushed Ice Berry Cup',   unlock:390, emoji:'🍧', shape:'jar',      base:'#d946ef', top:'#e0f2fe', side:'#9333ea', accent:'#bae6fd', sound:'enamel', particle:'#e0f2fe', gloss:0.95, wobble:0.4 },
    { id:23, name:'Custard Cream Puff',      unlock:430, emoji:'🥐', shape:'puff',     base:'#fde68a', top:'#fffbeb', side:'#d9a648', accent:'#fef3c7', sound:'chalk',  particle:'#fef08a', gloss:0.32, wobble:0.6 },
    { id:24, name:'Rainbow Wax Ribbon Coil', unlock:470, emoji:'🌈', shape:'roll',     base:'#ff8fab', top:'#a0e7e5', side:'#c77dff', accent:'#ffe66d', sound:'wax',    particle:'#ffd6ff', gloss:0.6,  wobble:0.55 },
    { id:25, name:'Royal Galaxy Crown',      unlock:510, emoji:'👑', shape:'crown',    base:'#7e22ce', top:'#f472b6', side:'#4c1d95', accent:'#fde047', sound:'enamel', particle:'#fde047', gloss:0.98, wobble:0.45 }
  ];

  const TOOLS = [
    { id:'finger', name:'Finger', icon:'👆', power:1, radius:34, desc:'Soft squish' },
    { id:'thumb',  name:'Thumb',  icon:'👍', power:2, radius:50, desc:'Deep crush' },
    { id:'nail',   name:'Nail',   icon:'💅', power:1, radius:20, desc:'Crisp tap' },
    { id:'blade',  name:'Picker', icon:'🥄', power:2, radius:28, desc:'Flake snap' },
    { id:'wand',   name:'Re-Glaze', icon:'🪄', power:0, radius:44, desc:'Gloss dip' }
  ];

  const SCENES = [
    { id:'kitty',    name:'Pastel Kitty Desk',      cost:0,   emoji:'🐱', bg1:'#f9dcff', bg2:'#ffd4ec', desk:'#fff1fa', line:'#f0b6df' },
    { id:'cafe',     name:'Starlight Cloud Cafe',   cost:0,   emoji:'☕', bg1:'#2b1747', bg2:'#4c216e', desk:'#3b1e5c', line:'#7b4aa8' },
    { id:'picnic',   name:'Strawberry Milk Picnic', cost:40,  emoji:'🧺', bg1:'#ffe3f0', bg2:'#ffc4df', desk:'#fff5f9', line:'#ff9ec8' },
    { id:'y2k',      name:'Holo Y2K Vanity Table',  cost:90,  emoji:'💿', bg1:'#d8f3ff', bg2:'#f6c8ff', desk:'#f5ebff', line:'#c5a3ff' },
    { id:'lavender', name:'Lavender Dream Studio',  cost:150, emoji:'🪻', bg1:'#e9d5ff', bg2:'#f5d0fe', desk:'#faf5ff', line:'#d8b4fe' },
    { id:25 && 'sakura', name:'Sakura Tea Room Desk', cost:220, emoji:'🌸', bg1:'#ffdbe7', bg2:'#f3d1ff', desk:'#fff6f9', line:'#f9a8d4' }
  ];

  const SHOP_UPGRADES = [
    { id:'power',    name:'Juicy Press',      icon:'💪', desc:'+1 crack per tap',            baseCost:25,  max:5 },
    { id:'combo',    name:'Combo Sparkle',    icon:'✨', desc:'Faster combo multiplier',     baseCost:35,  max:5 },
    { id:'lucky',    name:'Double Pop',       icon:'🍀', desc:'Chance for bonus +2 cracks',  baseCost:45,  max:5 },
    { id:'autoredip',name:'Auto Shimmer Dip', icon:'🪄', desc:'Soft auto-gloss on shatter',  baseCost:60,  max:3 }
  ];

  /* =========================================================
     2. STATE & PERSISTENCE (localStorage)
     ========================================================= */
  const SAVE_KEY = 'koon_a_squishy_save_v1';
  const defaultState = {
    totalCracks: 0,
    currency: 0,
    unlockedItems: [1,2,3,4,5],
    activeItemId: 1,
    activeTool: 'finger',
    unlockedScenes: ['kitty', 'cafe'],
    activeScene: 'kitty',
    upgrades: { power:0, combo:0, lucky:0, autoredip:0 },
    bgmOn: true,
    sfxOn: true,
    sfxVol: 0.85
  };

  let state = loadState();
  function loadState() {
    try {
      const raw = localStorage.getItem(SAVE_KEY);
      if (!raw) return structuredClone(defaultState);
      const parsed = JSON.parse(raw);
      return {
        ...structuredClone(defaultState),
        ...parsed,
        upgrades: { ...defaultState.upgrades, ...(parsed.upgrades || {}) }
      };
    } catch {
      return structuredClone(defaultState);
    }
  }
  function saveState() {
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(state)); } catch {}
  }

  /* =========================================================
     3. WEB AUDIO API PROCEDURAL ASMR & LO-FI MUSIC ENGINE
     ========================================================= */
  class AudioEngine {
    constructor() {
      this.ctx = null;
      this.master = null;
      this.sfxGain = null;
      this.bgmGain = null;
      this.analyser = null;
      this.dataArr = null;
      this.bgmTimer = null;
      this.bgmStep = 0;
      this.noiseBuf = null;
    }

    init() {
      if (this.ctx) {
        if (this.ctx.state === 'suspended') this.ctx.resume();
        return;
      }
      const AC = window.AudioContext || window.webkitAudioContext;
      this.ctx = new AC();
      this.master = this.ctx.createGain();
      this.master.gain.value = 0.9;

      this.analyser = this.ctx.createAnalyser();
      this.analyser.fftSize = 64;
      this.dataArr = new Uint8Array(this.analyser.frequencyBinCount);

      this.sfxGain = this.ctx.createGain();
      this.sfxGain.gain.value = state.sfxOn ? state.sfxVol : 0;

      this.bgmGain = this.ctx.createGain();
      this.bgmGain.gain.value = state.bgmOn ? 0.22 : 0;

      this.sfxGain.connect(this.master);
      this.bgmGain.connect(this.master);
      this.master.connect(this.analyser);
      this.analyser.connect(this.ctx.destination);

      // Short clean filtered noise buffer for soft crack transients
    const len = this.ctx.sampleRate * 0.28;
    this.noiseBuf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
    const d = this.noiseBuf.getChannelData(0);
    for (let i = 0; i < len; i++) {
      d[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.042));
    }
    this.startBGM();
    }

    setSfx(on, vol = state.sfxVol) {
      state.sfxOn = on;
      state.sfxVol = vol;
      if (this.sfxGain && this.ctx) {
        this.sfxGain.gain.setTargetAtTime(on ? vol : 0, this.ctx.currentTime, 0.03);
      }
      saveState();
    }

    setBgm(on) {
      state.bgmOn = on;
      if (this.bgmGain && this.ctx) {
        this.bgmGain.gain.setTargetAtTime(on ? 0.22 : 0, this.ctx.currentTime, 0.18);
      }
      saveState();
    }

    // Gentle ~70 BPM lo-fi kalimba/music-box loop
    startBGM() {
      if (this.bgmTimer) return;
      const chords = [
        [261.63, 329.63, 392.00, 493.88], // Cmaj7
        [220.00, 261.63, 329.63, 392.00], // Am7
        [174.61, 220.00, 261.63, 329.63], // Fmaj7
        [196.00, 246.94, 293.66, 392.00]  // G6
      ];
      const melody = [523.25, 659.25, 587.33, 783.99, 659.25, 523.25, 493.88, 392.00];
      const beatMs = 428; // ~70 BPM eighth pulse

      this.bgmTimer = setInterval(() => {
        if (!this.ctx || !state.bgmOn || this.ctx.state !== 'running') return;
        const now = this.ctx.currentTime;
        const chord = chords[Math.floor(this.bgmStep / 4) % chords.length];
        const note = chord[this.bgmStep % chord.length];
        this.playKalimba(note, now, 0.18, 1.3);
        if (this.bgmStep % 2 === 0) {
          const mel = melody[Math.floor(this.bgmStep / 2) % melody.length];
          this.playKalimba(mel, now + 0.03, 0.09, 0.9);
        }
        this.bgmStep++;
      }, beatMs);
    }

    playKalimba(freq, time, vol, dur) {
      if (!this.ctx || !this.bgmGain) return;
      const o = this.ctx.createOscillator();
      const g = this.ctx.createGain();
      o.type = 'sine';
      o.frequency.setValueAtTime(freq, time);
      g.gain.setValueAtTime(0.0008, time);
      g.gain.linearRampToValueAtTime(vol, time + 0.012);
      g.gain.exponentialRampToValueAtTime(0.0008, time + dur);
      o.connect(g);
      g.connect(this.bgmGain);
      o.start(time);
      o.stop(time + dur + 0.04);
    }

    transient(freq, q, vol, dur, delay = 0) {
      if (!this.ctx || !this.sfxGain || !this.noiseBuf) return;
      const now = this.ctx.currentTime + delay;
      const src = this.ctx.createBufferSource();
      src.buffer = this.noiseBuf;
      const filt = this.ctx.createBiquadFilter();
      filt.type = 'bandpass';
      filt.frequency.setValueAtTime(freq, now);
      filt.Q.setValueAtTime(q, now);
      const g = this.ctx.createGain();
      g.gain.setValueAtTime(0.001, now);
      g.gain.linearRampToValueAtTime(vol, now + 0.004);
      g.gain.exponentialRampToValueAtTime(0.001, now + dur);
      src.connect(filt);
      filt.connect(g);
      g.connect(this.sfxGain);
      src.start(now);
      src.stop(now + dur + 0.02);
    }

    // Crisp reference-inspired micro-crackle cluster (rapid dry snaps & wrapper crinkles)
    crackleCluster(baseFreq, count, spreadMs, vol, q = 3.2) {
      for (let i = 0; i < count; i++) {
        const delay = (i * spreadMs + Math.random() * spreadMs * 0.9) / 1000;
        const f = baseFreq * (0.78 + Math.random() * 0.58);
        const dur = 0.018 + Math.random() * 0.028;
        this.transient(f, q * (0.85 + Math.random() * 0.35), vol * (0.65 + Math.random() * 0.45), dur, delay);
      }
    }

    // Soft surface rub/slide transient (matches the gentle scrape before cracking in the reference)
    slideWhoosh(startFreq, endFreq, dur, vol, delay = 0) {
      if (!this.ctx || !this.sfxGain || !this.noiseBuf) return;
      const now = this.ctx.currentTime + delay;
      const src = this.ctx.createBufferSource();
      src.buffer = this.noiseBuf;
      const filt = this.ctx.createBiquadFilter();
      filt.type = 'bandpass';
      filt.frequency.setValueAtTime(startFreq, now);
      filt.frequency.exponentialRampToValueAtTime(endFreq, now + dur);
      filt.Q.setValueAtTime(1.8, now);
      const g = this.ctx.createGain();
      g.gain.setValueAtTime(0.001, now);
      g.gain.linearRampToValueAtTime(vol, now + dur * 0.25);
      g.gain.exponentialRampToValueAtTime(0.001, now + dur);
      src.connect(filt);
      filt.connect(g);
      g.connect(this.sfxGain);
      src.start(now);
      src.stop(now + dur + 0.03);
    }

    playASMR(soundType, toolId, intensity = 1) {
      if (!this.ctx || !state.sfxOn) return;
      const now = this.ctx.currentTime;
      const item = getActiveItem();
      // Unique acoustic fingerprint per item ID (1..25) so every object sounds distinct
      const idPitch = 0.78 + ((item.id * 17) % 13) * 0.05;
      const pitchJitter = idPitch * (0.94 + Math.random() * 0.12);

      // Tool-specific acoustic shaping
      const toolMod = {
        finger: { q: 1.0, freq: 1.0, dur: 1.0 },
        thumb:  { q: 0.78, freq: 0.76, dur: 1.3 },
        nail:   { q: 2.1, freq: 1.42, dur: 0.65 },
        blade:  { q: 2.6, freq: 1.65, dur: 0.58 },
        wand:   { q: 1.4, freq: 1.25, dur: 1.2 }
      }[toolId] || { q: 1, freq: 1, dur: 1 };

      if (toolId === 'wand') {
        // Glossy shimmer chime tuned to the item
        [659, 880, 1175, 1568].forEach((f, i) => {
          const o = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          o.type = i % 2 === 0 ? 'triangle' : 'sine';
          o.frequency.setValueAtTime(f * (0.85 + (item.id % 7) * 0.05), now + i * 0.042);
          g.gain.setValueAtTime(0.001, now + i * 0.042);
          g.gain.linearRampToValueAtTime(0.085, now + i * 0.042 + 0.01);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.042 + 0.28);
          o.connect(g); g.connect(this.sfxGain);
          o.start(now + i * 0.042); o.stop(now + i * 0.042 + 0.3);
        });
        return;
      }

      // Layer 1: Reference-style crisp tapping & dry slide contact signature
      if (toolId === 'nail') {
        // Rapid hollow fingernail double-tap
        [0, 0.045].forEach((d, idx) => {
          const o = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          o.type = 'triangle';
          o.frequency.setValueAtTime((idx === 0 ? 1850 : 2150) * pitchJitter, now + d);
          o.frequency.exponentialRampToValueAtTime(640 * idPitch, now + d + 0.028);
          g.gain.setValueAtTime((idx === 0 ? 0.16 : 0.12) * intensity, now + d);
          g.gain.exponentialRampToValueAtTime(0.001, now + d + 0.036);
          o.connect(g); g.connect(this.sfxGain);
          o.start(now + d); o.stop(now + d + 0.04);
          this.transient(3100 * pitchJitter, 4.8, 0.14 * intensity, 0.022, d);
        });
      } else if (toolId === 'blade') {
        // Short dry slide followed by crisp metallic flake crackle
        this.slideWhoosh(1800 * idPitch, 3200 * idPitch, 0.055, 0.14 * intensity, 0);
        this.crackleCluster(3200 * pitchJitter, 4, 16, 0.18 * intensity, 5.2);
      } else if (toolId === 'thumb') {
        // Soft padded thumb thump + slow crisp crinkle tail
        const o = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        o.type = 'sine';
        o.frequency.setValueAtTime(140 * idPitch, now);
        o.frequency.exponentialRampToValueAtTime(58, now + 0.1);
        g.gain.setValueAtTime(0.24 * intensity, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.11);
        o.connect(g); g.connect(this.sfxGain);
        o.start(now); o.stop(now + 0.12);
        this.crackleCluster(1650 * pitchJitter, 5, 22, 0.14 * intensity, 3.0);
      } else {
        // Finger: light dry surface tap
        this.transient(1500 * pitchJitter, 3.4, 0.15 * intensity, 0.024, 0);
      }

      // Layer 2: Object material signature with reference-style multi-snap crinkle clusters
      switch (soundType) {
        case 'wax':
          this.slideWhoosh(1200 * idPitch, 2100 * idPitch, 0.045, 0.09 * intensity, 0.005);
          this.crackleCluster(2100 * pitchJitter * toolMod.freq, 6, 18, 0.22 * intensity, 3.6 * toolMod.q);
          break;
        case 'enamel': {
          // Glassy ping + sparkling rapid chip crackles
          const o = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          o.type = item.id === 25 ? 'sine' : 'triangle';
          o.frequency.setValueAtTime(2250 * pitchJitter * toolMod.freq, now);
          o.frequency.exponentialRampToValueAtTime(980 * idPitch, now + 0.06 * toolMod.dur);
          g.gain.setValueAtTime(0.13 * intensity, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.07 * toolMod.dur);
          o.connect(g); g.connect(this.sfxGain);
          o.start(now); o.stop(now + 0.08 * toolMod.dur);
          this.crackleCluster(3400 * pitchJitter * toolMod.freq, 5, 14, 0.2 * intensity, 5.2);
          break;
        }
        case 'chalk':
          // Dry chalky snap + dusty multi-crackle tail
          this.transient(920 * pitchJitter * toolMod.freq, 2.2 * toolMod.q, 0.24 * intensity, 0.04 * toolMod.dur);
          this.crackleCluster(1950 * pitchJitter * toolMod.freq, 7, 17, 0.19 * intensity, 2.8 * toolMod.q);
          break;
        case 'foam': {
          // Soft puff compression + delicate micro-crinkle
          const o = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          o.type = 'sine';
          o.frequency.setValueAtTime(195 * pitchJitter * toolMod.freq, now);
          o.frequency.exponentialRampToValueAtTime(78 * idPitch, now + 0.11 * toolMod.dur);
          g.gain.setValueAtTime(0.22 * intensity, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.13 * toolMod.dur);
          o.connect(g); g.connect(this.sfxGain);
          o.start(now); o.stop(now + 0.14 * toolMod.dur);
          this.slideWhoosh(680 * idPitch, 1180 * idPitch, 0.065, 0.09 * intensity, 0.01);
          this.crackleCluster(2400 * pitchJitter, 4, 24, 0.09 * intensity, 2.4);
          break;
        }
        case 'jelly': {
          // Wet glossy wobble + bubble pop snaps
          const o = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          o.type = 'sine';
          o.frequency.setValueAtTime(270 * pitchJitter * toolMod.freq, now);
          o.frequency.exponentialRampToValueAtTime(660 * pitchJitter, now + 0.05 * toolMod.dur);
          o.frequency.exponentialRampToValueAtTime(230 * idPitch, now + 0.125 * toolMod.dur);
          g.gain.setValueAtTime(0.18 * intensity, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.14 * toolMod.dur);
          o.connect(g); g.connect(this.sfxGain);
          o.start(now); o.stop(now + 0.15 * toolMod.dur);
          this.crackleCluster(1600 * pitchJitter, 4, 20, 0.12 * intensity, 3.2);
          break;
        }
      }
    }

    playMilestoneChime() {
      if (!this.ctx || !state.sfxOn) return;
      const now = this.ctx.currentTime;
      [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
        this.playKalimba(f, now + i * 0.075, 0.18, 0.8);
      });
    }
  }
  const audio = new AudioEngine();

  /* =========================================================
     4. CANVAS & PHYSICS STATE
     ========================================================= */
  const canvas = document.getElementById('gameCanvas');
  const ctx = canvas.getContext('2d');
  const vizCanvas = document.getElementById('vizCanvas');
  const vctx = vizCanvas.getContext('2d');

  let W = 0, H = 0, dpr = 1;
  function resize() {
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = Math.floor(W * dpr);
    canvas.height = Math.floor(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  window.addEventListener('resize', resize);
  resize();

  const pointer = { x: W * 0.5, y: H * 0.55, down: false, visible: false };
  const toy = {
    damage: 0,       // 0..100 crack damage
    squish: 0,       // spring value
    squishVel: 0,
    shake: 0,
    redipAnim: 0,    // 0..1 glossy wave overlay
    cracks: []       // { x, y, len, angle, depth }
  };
  let combo = 0, lastTapTime = 0;
  let particles = [];
  let popups = [];

  function getActiveItem() {
    return ITEMS.find(i => i.id === state.activeItemId) || ITEMS[0];
  }
  function getActiveScene() {
    return SCENES.find(s => s.id === state.activeScene) || SCENES[0];
  }

  function addCracks(amount, px, py) {
    const item = getActiveItem();
    const now = performance.now();
    const comboWindow = 900 + state.upgrades.combo * 180;
    combo = (now - lastTapTime < comboWindow) ? Math.min(combo + 1, 12) : 1;
    lastTapTime = now;

    // Bonus double pop upgrade
    let gained = amount + state.upgrades.power;
    if (Math.random() < state.upgrades.lucky * 0.14) gained += 2;

    state.totalCracks += gained;
    state.currency += gained;

    toy.damage = Math.min(100, toy.damage + 11 + amount * 4);
    toy.squishVel += 0.34 * (0.6 + item.wobble * 0.6);
    toy.shake = Math.min(9, 2.5 + gained * 0.9);

    // Local crack lines relative to toy center
    const cx = W * 0.5, cy = H * 0.52;
    for (let i = 0; i < 2; i++) {
      toy.cracks.push({
        x: (px - cx) * 0.65 + (Math.random() - 0.5) * 26,
        y: (py - cy) * 0.65 + (Math.random() - 0.5) * 20,
        len: 16 + Math.random() * 34,
        angle: Math.random() * Math.PI * 2,
        branches: Math.random() > 0.45
      });
    }
    if (toy.cracks.length > 48) toy.cracks.splice(0, toy.cracks.length - 48);

    // Spawn chip/flake/sparkle particles
    const count = 8 + gained * 2;
    for (let i = 0; i < count; i++) {
      const ang = Math.random() * Math.PI * 2;
      const spd = 2.2 + Math.random() * 5.2;
      particles.push({
        x: px, y: py,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd - 2.2,
        size: 4 + Math.random() * 7,
        color: i % 3 === 0 ? '#ffffff' : item.particle,
        life: 1,
        decay: 0.02 + Math.random() * 0.02,
        rot: Math.random() * 6,
        vrot: (Math.random() - 0.5) * 0.25,
        kind: item.sound === 'jelly' ? 'drop' : 'chip'
      });
    }

    const words = ['CRACK!', 'SQUISH!', 'SNAP!', 'POP!', 'CRISP!'];
    const label = combo >= 5 ? `${words[Math.floor(Math.random()*words.length)]} +${gained}` : `+${gained}`;
    popups.push({
      x: px + (Math.random() - 0.5) * 30,
      y: py - 24,
      vy: -2.1,
      text: label,
      life: 1,
      color: combo >= 5 ? '#d946ef' : '#6b2166',
      scale: combo >= 5 ? 1.25 : 1.0
    });

    audio.playASMR(item.sound, state.activeTool, Math.min(1.3, 0.85 + combo * 0.05));

    // Shatter & optional auto re-dip
    if (toy.damage >= 100) {
      spawnConfetti(cx, cy, 24);
      popups.push({ x: cx, y: cy - 50, vy: -1.6, text: 'SHATTER! ✨', life: 1.2, color: '#ff3b9a', scale: 1.45 });
      if (state.upgrades.autoredip > 0) {
        triggerRedip(true);
      } else {
        toy.damage = 78;
      }
    }

    checkUnlocks();
    saveState();
    updateHUD();
  }

  function triggerRedip(silent = false) {
    toy.redipAnim = 1;
    toy.damage = 0;
    toy.cracks = [];
    if (!silent) audio.playASMR('jelly', 'wand', 1);
    popups.push({ x: W * 0.5, y: H * 0.42, vy: -1.5, text: 'Fresh Glaze! ✨', life: 1.1, color: '#a855f7', scale: 1.2 });
    spawnConfetti(W * 0.5, H * 0.5, 14);
  }

  function spawnConfetti(x, y, count = 26) {
    const colors = ['#ff7ec7', '#c084fc', '#fde047', '#67e8f9', '#fff'];
    for (let i = 0; i < count; i++) {
      const ang = Math.random() * Math.PI * 2;
      const spd = 3 + Math.random() * 6;
      particles.push({
        x, y,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd - 3.5,
        size: 5 + Math.random() * 6,
        color: colors[i % colors.length],
        life: 1.1,
        decay: 0.015 + Math.random() * 0.01,
        rot: Math.random() * 6,
        vrot: (Math.random() - 0.5) * 0.3,
        kind: 'confetti'
      });
    }
  }

  function checkUnlocks() {
    let newlyUnlocked = null;
    for (const item of ITEMS) {
      if (!state.unlockedItems.includes(item.id) && state.totalCracks >= item.unlock) {
        state.unlockedItems.push(item.id);
        newlyUnlocked = item;
      }
    }
    if (newlyUnlocked) {
      state.activeItemId = newlyUnlocked.id;
      toy.damage = 0;
      toy.cracks = [];
      toy.redipAnim = 0.85;
      audio.playMilestoneChime();
      spawnConfetti(W * 0.5, H * 0.48, 38);
      showToast(`🎉 Unlocked #${newlyUnlocked.id}: ${newlyUnlocked.emoji} ${newlyUnlocked.name}!`);
      renderItemStrip();
    }
  }

  let toastTimer = null;
  function showToast(msg) {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.remove('show'), 2900);
  }

  /* =========================================================
     5. INPUT HANDLING (Pointer + Multi-Touch)
     ========================================================= */
  function isInsideToy(x, y) {
    const cx = W * 0.5, cy = H * 0.52;
    const rx = Math.min(180, W * 0.38);
    const ry = Math.min(130, H * 0.24);
    return Math.abs(x - cx) <= rx && Math.abs(y - cy) <= ry;
  }

  canvas.addEventListener('pointerdown', (e) => {
    audio.init();
    pointer.x = e.clientX;
    pointer.y = e.clientY;
    pointer.down = true;
    pointer.visible = true;

    if (state.activeTool === 'wand') {
      triggerRedip(false);
      return;
    }
    if (isInsideToy(e.clientX, e.clientY)) {
      const tool = TOOLS.find(t => t.id === state.activeTool) || TOOLS[0];
      addCracks(tool.power, e.clientX, e.clientY);
    } else {
      toy.squishVel += 0.08;
    }
  });

  window.addEventListener('pointermove', (e) => {
    pointer.x = e.clientX;
    pointer.y = e.clientY;
    pointer.visible = true;
  });
  window.addEventListener('pointerup', () => { pointer.down = false; });

  /* =========================================================
     6. RENDERING: DESK, 25 TOYS, CRACKS, HANDS, PARTICLES
     ========================================================= */
  function roundRect(c, x, y, w, h, r) {
    c.beginPath();
    c.roundRect(x, y, w, h, r);
  }

  function drawDeskScene() {
    const scene = getActiveScene();
    const grad = ctx.createLinearGradient(0, 0, 0, H);
    grad.addColorStop(0, scene.bg1);
    grad.addColorStop(1, scene.bg2);
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, W, H);

    // Low-opacity kawaii background patterns (diagonal candy stripes + bokeh bubbles + stars)
    ctx.save();
    ctx.globalAlpha = 0.08;
    ctx.fillStyle = '#ffffff';
    for (let x = -H; x < W + H; x += 56) {
      ctx.beginPath();
      ctx.moveTo(x, 0);
      ctx.lineTo(x + 24, 0);
      ctx.lineTo(x - H + 24, H);
      ctx.lineTo(x - H, H);
      ctx.closePath();
      ctx.fill();
    }
    ctx.restore();

    // Soft floating bokeh circles & tiny 4-point twinkling stars
    ctx.save();
    const time = performance.now() * 0.001;
    for (let i = 0; i < 14; i++) {
      const bx = ((i * 173) % (W || 800));
      const by = ((i * 97) % (H || 600)) + Math.sin(time + i) * 8;
      ctx.globalAlpha = 0.14;
      ctx.fillStyle = i % 2 === 0 ? '#ffffff' : scene.line;
      ctx.beginPath();
      ctx.arc(bx, by, 12 + (i % 4) * 9, 0, Math.PI * 2);
      ctx.fill();

      // 4-point twinkle star
      const sx = ((i * 227 + 60) % (W || 800));
      const sy = ((i * 131 + 40) % (H || 600));
      const sr = 5 + Math.sin(time * 2 + i) * 2;
      ctx.globalAlpha = 0.28;
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.moveTo(sx, sy - sr);
      ctx.quadraticCurveTo(sx, sy, sx + sr, sy);
      ctx.quadraticCurveTo(sx, sy, sx, sy + sr);
      ctx.quadraticCurveTo(sx, sy, sx - sr, sy);
      ctx.quadraticCurveTo(sx, sy, sx, sy - sr);
      ctx.fill();
    }
    ctx.restore();

    // Subtle kawaii desk mat
    const matW = Math.min(W * 0.88, 680);
    const matH = Math.min(H * 0.56, 380);
    const mx = (W - matW) * 0.5;
    const my = H * 0.52 - matH * 0.5;

    ctx.save();
    ctx.fillStyle = 'rgba(76,20,74,0.14)';
    roundRect(ctx, mx, my + 12, matW, matH, 42);
    ctx.fill();

    ctx.fillStyle = scene.desk;
    ctx.strokeStyle = scene.line;
    ctx.lineWidth = 5;
    roundRect(ctx, mx, my, matW, matH, 42);
    ctx.fill();
    ctx.stroke();

    // Pastel gingham weave inside desk mat
    ctx.save();
    roundRect(ctx, mx, my, matW, matH, 42);
    ctx.clip();
    ctx.fillStyle = scene.line;
    ctx.globalAlpha = 0.08;
    for (let x = mx; x < mx + matW; x += 44) ctx.fillRect(x, my, 22, matH);
    for (let y = my; y < my + matH; y += 44) ctx.fillRect(mx, y, matW, 22);

    // Decorative mat dots & tiny hearts
    ctx.globalAlpha = 0.22;
    for (let x = mx + 36; x < mx + matW - 24; x += 64) {
      for (let y = my + 34; y < my + matH - 24; y += 64) {
        ctx.beginPath();
        ctx.arc(x, y, 4, 0, Math.PI * 2);
        ctx.fill();
      }
    }
    ctx.restore();
    ctx.restore();
  }

  function drawActiveItem() {
    const item = getActiveItem();
    const cx = W * 0.5;
    const cy = H * 0.52;

    // Spring squish physics
    const k = 0.16, damp = 0.78;
    const force = -toy.squish * k;
    toy.squishVel = (toy.squishVel + force) * damp;
    toy.squish += toy.squishVel;
    toy.shake *= 0.82;
    if (toy.redipAnim > 0) toy.redipAnim = Math.max(0, toy.redipAnim - 0.025);

    const sx = 1 + toy.squish * 0.16;
    const sy = 1 - toy.squish * 0.16;
    const shakeX = (Math.random() - 0.5) * toy.shake;
    const shakeY = (Math.random() - 0.5) * toy.shake;
    const scale = Math.min(1, W / 480);

    ctx.save();
    ctx.translate(cx + shakeX, cy + shakeY);
    ctx.scale(sx * scale, sy * scale);

    // Ground shadow
    ctx.fillStyle = 'rgba(76,20,74,0.22)';
    ctx.beginPath();
    ctx.ellipse(0, 74, 148, 34, 0, 0, Math.PI * 2);
    ctx.fill();

    // Outline color
    ctx.lineWidth = 6;
    ctx.strokeStyle = '#4c144a';

    // Highly varied silhouettes & textures for all 25 ASMR items
    if (item.id === 1) {
      // Hard Wax Butter Bar with melting drip & embossed curl
      ctx.fillStyle = item.side; roundRect(ctx, -142, -26, 284, 98, 22); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; roundRect(ctx, -142, -62, 284, 98, 22); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top;
      ctx.beginPath();
      ctx.moveTo(-136, -34);
      ctx.bezierCurveTo(-90, 12, -55, -24, -10, 6);
      ctx.bezierCurveTo(35, -18, 82, 16, 136, -32);
      ctx.lineTo(136, -56); ctx.lineTo(-136, -56); ctx.closePath();
      ctx.fill();
      ctx.fillStyle = '#f6d44b';
      ctx.beginPath(); ctx.ellipse(90, -38, 24, 13, 0.2, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    } else if (item.id === 2) {
      // Nail Polish Strawberry Bar with berry seeds & glossy glaze drip
      ctx.fillStyle = item.side; roundRect(ctx, -138, -28, 276, 102, 34); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; roundRect(ctx, -138, -64, 276, 102, 34); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top;
      ctx.beginPath();
      ctx.moveTo(-130, -30);
      for (let x = -130; x <= 130; x += 43) {
        ctx.quadraticCurveTo(x + 21, (x % 86 === 0 ? 4 : -18), x + 43, -30);
      }
      ctx.lineTo(130, -58); ctx.lineTo(-130, -58); ctx.closePath(); ctx.fill();
      ctx.fillStyle = '#fff5b8';
      [[-88,8],[-58,28],[-18,32],[28,24],[68,18],[98,4]].forEach(([sx,sy]) => {
        ctx.beginPath(); ctx.ellipse(sx, sy, 4, 6, 0.25, 0, Math.PI * 2); ctx.fill();
      });
    } else if (item.id === 4) {
      // Plaster Milk Carton Bar (gabled roof silhouette & cow spots)
      ctx.fillStyle = item.side;
      ctx.beginPath();
      ctx.moveTo(-112, 64); ctx.lineTo(-112, -40); ctx.lineTo(-78, -86);
      ctx.lineTo(78, -86); ctx.lineTo(112, -40); ctx.lineTo(112, 64); ctx.closePath();
      ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base;
      roundRect(ctx, -112, -40, 224, 104, 14); ctx.fill(); ctx.stroke();
      ctx.fillStyle = '#ff9fd2';
      ctx.fillRect(-108, -36, 216, 22);
      ctx.fillStyle = '#4a3b47';
      [[-76,22,22,14],[74,30,26,16],[42,-14,14,10]].forEach(([x,y,rw,rh]) => {
        ctx.beginPath(); ctx.ellipse(x, y, rw, rh, 0.3, 0, Math.PI * 2); ctx.fill();
      });
    } else if (item.id === 5) {
      // Jelly Amber Bar with internal bubbles & translucent glow
      ctx.fillStyle = 'rgba(184,93,25,0.88)'; roundRect(ctx, -140, -28, 280, 100, 30); ctx.fill(); ctx.stroke();
      ctx.fillStyle = 'rgba(255,176,84,0.82)'; roundRect(ctx, -140, -64, 280, 100, 30); ctx.fill(); ctx.stroke();
      ctx.fillStyle = 'rgba(255,245,214,0.65)';
      [[-86,18,10],[-44,34,7],[56,22,12],[92,-12,8],[18,-26,6]].forEach(([bx,by,r]) => {
        ctx.beginPath(); ctx.arc(bx, by, r, 0, Math.PI * 2); ctx.fill();
      });
    } else if (item.id === 11) {
      // Honeycomb Wax Hexagon with cell grid
      ctx.fillStyle = item.base;
      ctx.beginPath();
      for (let i = 0; i < 6; i++) {
        const a = Math.PI / 3 * i - Math.PI / 6;
        const hx = Math.cos(a) * 116, hy = Math.sin(a) * 86;
        i === 0 ? ctx.moveTo(hx, hy) : ctx.lineTo(hx, hy);
      }
      ctx.closePath(); ctx.fill(); ctx.stroke();
      ctx.strokeStyle = 'rgba(160,92,10,0.45)'; ctx.lineWidth = 3;
      [[-45,-18],[0,-36],[45,-18],[-45,26],[45,26]].forEach(([cx0,cy0]) => {
        ctx.beginPath();
        for (let i = 0; i < 6; i++) {
          const a = Math.PI / 3 * i;
          const x = cx0 + Math.cos(a) * 18, y = cy0 + Math.sin(a) * 14;
          i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
        }
        ctx.closePath(); ctx.stroke();
      });
      ctx.strokeStyle = '#4c144a'; ctx.lineWidth = 6;
    } else if (item.id === 12) {
      // Cotton Candy Foam Roll on striped paper cone
      ctx.fillStyle = '#fff5f8';
      ctx.beginPath(); ctx.moveTo(-22, 46); ctx.lineTo(22, 46); ctx.lineTo(0, 96); ctx.closePath(); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base;
      [[-58,-10,56],[58,-10,56],[-28,-38,54],[28,-38,54],[0,-16,66]].forEach(([x,y,r]) => {
        ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI * 2); ctx.fill();
      });
      ctx.strokeStyle = '#4c144a'; ctx.lineWidth = 5;
      ctx.beginPath(); ctx.ellipse(0, -14, 114, 72, 0, 0, Math.PI * 2); ctx.stroke();
    } else if (item.id === 13 || item.id === 24) {
      // Swirl Roll / Rainbow Wax Ribbon Coil
      ctx.fillStyle = item.side; roundRect(ctx, -118, -32, 236, 102, 50); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base;
      ctx.beginPath(); ctx.ellipse(0, -10, 116, 68, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      const colors = item.id === 24 ? ['#ff8fab','#ffe66d','#a0e7e5','#c77dff'] : [item.top, item.side, item.accent];
      colors.forEach((col, i) => {
        ctx.strokeStyle = col; ctx.lineWidth = 10;
        ctx.beginPath(); ctx.ellipse(0, -10, 86 - i * 20, 48 - i * 12, 0, 0, Math.PI * 1.65); ctx.stroke();
      });
      ctx.strokeStyle = '#4c144a'; ctx.lineWidth = 6;
    } else if (item.id === 19) {
      // Lychee Jelly Pearl Cluster (7 glossy pearls)
      [[-76,20,38],[76,20,38],[-42,36,40],[42,36,40],[-44,-22,42],[44,-22,42],[0,6,48]].forEach(([px,py,r]) => {
        ctx.fillStyle = item.base;
        ctx.beginPath(); ctx.arc(px, py, r, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        ctx.fillStyle = 'rgba(255,255,255,0.75)';
        ctx.beginPath(); ctx.ellipse(px - r*0.3, py - r*0.3, r*0.32, r*0.18, -0.5, 0, Math.PI * 2); ctx.fill();
      });
    } else if (item.id === 20) {
      // Starlight Glaze Moon Cake (scalloped round + crescent stamp)
      ctx.fillStyle = item.base;
      ctx.beginPath();
      for (let i = 0; i <= 16; i++) {
        const a = (i / 16) * Math.PI * 2;
        const r = i % 2 === 0 ? 112 : 96;
        const x = Math.cos(a) * r, y = Math.sin(a) * (r * 0.72);
        i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
      }
      ctx.closePath(); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top;
      ctx.beginPath(); ctx.arc(0, -40, 22, 0.25 * Math.PI, 1.75 * Math.PI); ctx.fill();
    } else if (item.shape === 'cube') {
      ctx.fillStyle = item.side; roundRect(ctx, -95, -52, 190, 125, 28); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; roundRect(ctx, -95, -76, 190, 125, 28); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top; roundRect(ctx, -78, -62, 156, 38, 18); ctx.fill();
      if (item.id === 6 || item.id === 10) {
        ctx.fillStyle = 'rgba(255,255,255,0.75)';
        [[-52,-32],[46,-26],[28,26],[-38,34]].forEach(([sx,sy]) => {
          ctx.beginPath(); ctx.arc(sx, sy, 5, 0, Math.PI * 2); ctx.fill();
        });
      }
    } else if (item.shape === 'donut') {
      ctx.fillStyle = item.side; ctx.beginPath(); ctx.ellipse(0, 14, 120, 78, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; ctx.beginPath(); ctx.ellipse(0, -6, 120, 76, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top; ctx.beginPath(); ctx.ellipse(0, -10, 108, 64, 0, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = '#fff1fa'; ctx.beginPath(); ctx.ellipse(0, -8, 38, 22, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      // Rainbow sprinkles
      const spColors = ['#fff59d','#a5f3fc','#fbcfe8','#bbf7d0'];
      [[-72,-28,0.4],[66,-24,-0.5],[-48,28,0.9],[54,26,-0.7],[0,-50,0.2]].forEach(([x,y,r],i) => {
        ctx.save(); ctx.translate(x,y); ctx.rotate(r);
        ctx.fillStyle = spColors[i % spColors.length];
        roundRect(ctx, -8, -3, 16, 6, 3); ctx.fill();
        ctx.restore();
      });
    } else if (item.shape === 'heart') {
      ctx.fillStyle = item.base;
      ctx.beginPath();
      ctx.moveTo(0, 68);
      ctx.bezierCurveTo(-140, 10, -120, -95, 0, -34);
      ctx.bezierCurveTo(120, -95, 140, 10, 0, 68);
      ctx.fill(); ctx.stroke();
    } else if (item.shape === 'circle' || item.shape === 'scoop' || item.shape === 'dome' || item.shape === 'puff' || item.shape === 'pillow') {
      ctx.fillStyle = item.side; ctx.beginPath(); ctx.ellipse(0, 14, 122, 74, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; ctx.beginPath(); ctx.ellipse(0, -8, 122, 74, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top; ctx.beginPath(); ctx.ellipse(-18, -32, 66, 26, -0.15, 0, Math.PI * 2); ctx.fill();
      if (item.id === 17) {
        // Cherry on pudding
        ctx.fillStyle = '#ff2e63';
        ctx.beginPath(); ctx.arc(0, -68, 18, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      }
      if (item.id === 9) {
        // Matcha leaf
        ctx.fillStyle = '#4ade80';
        ctx.beginPath(); ctx.ellipse(24, -64, 18, 9, -0.4, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      }
    } else if (item.shape === 'fourbump') {
      ctx.fillStyle = item.side; roundRect(ctx, -142, -32, 284, 98, 26); ctx.fill(); ctx.stroke();
      for (let i = 0; i < 4; i++) {
        ctx.fillStyle = item.base; roundRect(ctx, -134 + i * 68, -68, 62, 112, 24); ctx.fill(); ctx.stroke();
        ctx.fillStyle = item.top; ctx.beginPath(); ctx.ellipse(-103 + i * 68, -42, 18, 10, 0, 0, Math.PI * 2); ctx.fill();
      }
    } else if (item.shape === 'jar') {
      ctx.fillStyle = item.side; roundRect(ctx, -98, -56, 196, 128, 34); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; roundRect(ctx, -90, -34, 180, 96, 28); ctx.fill();
      ctx.fillStyle = item.top; ctx.beginPath(); ctx.ellipse(0, -52, 82, 20, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      if (item.id === 22) {
        // Mini spoon sticking out of shaved ice cup
        ctx.save(); ctx.translate(46, -68); ctx.rotate(0.45);
        ctx.fillStyle = '#bae6fd'; roundRect(ctx, -8, -28, 16, 48, 8); ctx.fill(); ctx.stroke();
        ctx.restore();
      }
    } else if (item.shape === 'crown') {
      ctx.fillStyle = item.base;
      ctx.beginPath();
      ctx.moveTo(-115, 55); ctx.lineTo(-125, -45); ctx.lineTo(-55, -5);
      ctx.lineTo(0, -72); ctx.lineTo(55, -5); ctx.lineTo(125, -45);
      ctx.lineTo(115, 55); ctx.closePath(); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.accent;
      [[-120,-45],[0,-72],[120,-45]].forEach(([x,y]) => {
        ctx.beginPath(); ctx.arc(x, y, 14, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      });
      ctx.fillStyle = '#fde047';
      [[-60,26],[0,20],[60,26]].forEach(([x,y]) => {
        ctx.beginPath(); ctx.arc(x, y, 8, 0, Math.PI * 2); ctx.fill();
      });
    } else {
      // Classic bar (Wafer / Choco-Mint / etc.)
      ctx.fillStyle = item.side; roundRect(ctx, -142, -32, 284, 104, 30); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.base; roundRect(ctx, -142, -64, 284, 104, 30); ctx.fill(); ctx.stroke();
      ctx.fillStyle = item.top; roundRect(ctx, -122, -48, 244, 30, 15); ctx.fill();
    }

    // Kawaii face
    ctx.fillStyle = '#4c144a';
    ctx.beginPath(); ctx.arc(-36, -6, 6.5, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath(); ctx.arc(36, -6, 6.5, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#ff8cc6';
    ctx.beginPath(); ctx.ellipse(-56, 8, 12, 7, 0, 0, Math.PI * 2); ctx.fill();
    ctx.beginPath(); ctx.ellipse(56, 8, 12, 7, 0, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#4c144a'; ctx.lineWidth = 4; ctx.lineCap = 'round';
    ctx.beginPath(); ctx.arc(0, 2, 12, 0.15 * Math.PI, 0.85 * Math.PI); ctx.stroke();

    // Specular gloss highlight
    if (item.gloss > 0.2) {
      ctx.fillStyle = `rgba(255,255,255,${item.gloss * 0.48})`;
      ctx.beginPath(); ctx.ellipse(-70, -40, 44, 11, -0.15, 0, Math.PI * 2); ctx.fill();
    }

    // Crack lines
    ctx.strokeStyle = '#3b0b38';
    ctx.lineWidth = 3;
    ctx.lineCap = 'round';
    for (const c of toy.cracks) {
      const x2 = c.x + Math.cos(c.angle) * c.len;
      const y2 = c.y + Math.sin(c.angle) * c.len;
      ctx.beginPath();
      ctx.moveTo(c.x, c.y);
      ctx.lineTo((c.x + x2) * 0.5 + 4, (c.y + y2) * 0.5 - 3);
      ctx.lineTo(x2, y2);
      ctx.stroke();
      if (c.branches) {
        ctx.beginPath();
        ctx.moveTo((c.x + x2) * 0.5, (c.y + y2) * 0.5);
        ctx.lineTo(x2 + Math.cos(c.angle + 0.9) * 14, y2 + Math.sin(c.angle + 0.9) * 14);
        ctx.stroke();
      }
    }

    // Re-dip shimmer wave
    if (toy.redipAnim > 0) {
      ctx.fillStyle = `rgba(255, 255, 255, ${toy.redipAnim * 0.65})`;
      ctx.beginPath();
      ctx.ellipse(0, -10, 155 * (1.2 - toy.redipAnim * 0.3), 85, 0, 0, Math.PI * 2);
      ctx.fill();
    }

    ctx.restore();
  }

  function drawHandCursor() {
    if (!pointer.visible) return;
    const pressOffset = pointer.down ? 9 : 0;
    const s = pointer.down ? 0.92 : 1.0;

    ctx.save();
    ctx.translate(pointer.x, pointer.y + pressOffset);
    ctx.scale(s, s);
    ctx.lineJoin = 'round';
    ctx.lineCap = 'round';

    // Soft contact shadow
    ctx.fillStyle = 'rgba(76, 20, 74, 0.2)';
    ctx.beginPath();
    ctx.ellipse(2, 16, 26, 12, 0, 0, Math.PI * 2);
    ctx.fill();

    const stroke = '#4c144a';
    const skin = '#ffe6f0';
    const skinShade = '#f7c8dc';

    if (state.activeTool === 'finger') {
      // Cute 2D pointing index finger
      ctx.rotate(-0.22);
      ctx.fillStyle = skinShade;
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 3.5;
      roundRect(ctx, -12, -16, 24, 52, 12);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = skin;
      roundRect(ctx, -10, -14, 17, 46, 10);
      ctx.fill();

      // Glossy pastel pink fingernail
      ctx.fillStyle = '#ff9fd2';
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 2.5;
      roundRect(ctx, -8, -14, 16, 16, 7);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = 'rgba(255,255,255,0.85)';
      ctx.beginPath();
      ctx.ellipse(-3, -9, 3, 5, 0.2, 0, Math.PI * 2);
      ctx.fill();
    } else if (state.activeTool === 'thumb') {
      // Wide cushioned 2D thumb for deep squishes
      ctx.rotate(-0.18);
      ctx.fillStyle = skinShade;
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 3.8;
      roundRect(ctx, -20, -16, 40, 50, 20);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = skin;
      roundRect(ctx, -17, -13, 30, 44, 16);
      ctx.fill();

      // Broad glossy thumb nail
      ctx.fillStyle = '#d8b4fe';
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 2.5;
      roundRect(ctx, -13, -13, 26, 17, 8);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = 'rgba(255,255,255,0.8)';
      ctx.beginPath();
      ctx.ellipse(-5, -7, 6, 3, -0.1, 0, Math.PI * 2);
      ctx.fill();
    } else if (state.activeTool === 'nail') {
      // Long manicured kawaii almond nail
      ctx.rotate(-0.15);
      ctx.fillStyle = skin;
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 3.5;
      roundRect(ctx, -11, -2, 22, 42, 11);
      ctx.fill(); ctx.stroke();

      // Long pointed pastel-magenta nail
      ctx.fillStyle = '#ff6fb9';
      ctx.beginPath();
      ctx.moveTo(-10, 4);
      ctx.quadraticCurveTo(-11, -26, 0, -32);
      ctx.quadraticCurveTo(11, -26, 10, 4);
      ctx.closePath();
      ctx.fill(); ctx.stroke();

      // Nail highlight & tiny star decal
      ctx.fillStyle = 'rgba(255,255,255,0.85)';
      ctx.beginPath();
      ctx.ellipse(-3, -14, 2.5, 9, 0.12, 0, Math.PI * 2);
      ctx.fill();
    } else if (state.activeTool === 'blade') {
      // Cute 2D pastel metal flake picker / mini spatula
      ctx.rotate(-0.42);
      ctx.fillStyle = '#e2e8f0';
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 3.2;
      ctx.beginPath();
      ctx.moveTo(-9, -22);
      ctx.lineTo(9, -22);
      ctx.lineTo(6, 6);
      ctx.lineTo(-6, 6);
      ctx.closePath();
      ctx.fill(); ctx.stroke();

      // Handle
      ctx.fillStyle = '#c084fc';
      roundRect(ctx, -8, 6, 16, 34, 8);
      ctx.fill(); ctx.stroke();

      ctx.fillStyle = 'rgba(255,255,255,0.75)';
      ctx.fillRect(-5, -18, 3.5, 18);
    } else if (state.activeTool === 'wand') {
      // 2D glossy star re-glaze wand
      ctx.rotate(-0.35);
      ctx.fillStyle = '#d8b4fe';
      ctx.strokeStyle = stroke;
      ctx.lineWidth = 3.2;
      roundRect(ctx, -5, -4, 10, 44, 5);
      ctx.fill(); ctx.stroke();

      // 5-point golden star head
      ctx.fillStyle = '#fde047';
      ctx.beginPath();
      for (let i = 0; i < 10; i++) {
        const a = (i * Math.PI) / 5 - Math.PI / 2;
        const r = i % 2 === 0 ? 18 : 8;
        const x = Math.cos(a) * r;
        const y = -12 + Math.sin(a) * r;
        i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
      }
      ctx.closePath();
      ctx.fill(); ctx.stroke();
    }

    ctx.restore();
  }

  function drawParticlesAndPopups() {
    for (let i = particles.length - 1; i >= 0; i--) {
      const p = particles[i];
      p.x += p.vx;
      p.y += p.vy;
      p.vy += 0.22;
      p.rot += p.vrot;
      p.life -= p.decay;
      if (p.life <= 0) { particles.splice(i, 1); continue; }

      ctx.save();
      ctx.globalAlpha = Math.max(0, p.life);
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillStyle = p.color;
      ctx.strokeStyle = '#4c144a';
      ctx.lineWidth = 1.5;
      if (p.kind === 'drop') {
        ctx.beginPath(); ctx.arc(0, 0, p.size * 0.65, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
      } else {
        ctx.fillRect(-p.size * 0.5, -p.size * 0.5, p.size, p.size * 0.7);
        ctx.strokeRect(-p.size * 0.5, -p.size * 0.5, p.size, p.size * 0.7);
      }
      ctx.restore();
    }

    for (let i = popups.length - 1; i >= 0; i--) {
      const t = popups[i];
      t.y += t.vy;
      t.life -= 0.022;
      if (t.life <= 0) { popups.splice(i, 1); continue; }
      ctx.save();
      ctx.globalAlpha = Math.min(1, t.life);
      ctx.font = `700 ${Math.round(20 * t.scale)}px Fredoka, sans-serif`;
      ctx.textAlign = 'center';
      ctx.lineWidth = 5;
      ctx.strokeStyle = '#fff';
      ctx.strokeText(t.text, t.x, t.y);
      ctx.fillStyle = t.color;
      ctx.fillText(t.text, t.x, t.y);
      ctx.restore();
    }
  }

  function drawVisualizer() {
    vctx.clearRect(0, 0, vizCanvas.width, vizCanvas.height);
    const bars = 8;
    const bw = vizCanvas.width / bars;
    let data = null;
    if (audio.analyser && audio.dataArr) {
      audio.analyser.getByteFrequencyData(audio.dataArr);
      data = audio.dataArr;
    }
    for (let i = 0; i < bars; i++) {
      const val = data ? data[i * 2] / 255 : 0.15;
      const h = Math.max(5, val * vizCanvas.height);
      vctx.fillStyle = i % 2 === 0 ? '#ec4899' : '#a855f7';
      vctx.fillRect(i * bw + 2, vizCanvas.height - h, bw - 4, h);
    }
  }

  function loop() {
    drawDeskScene();
    drawActiveItem();
    drawParticlesAndPopups();
    drawHandCursor();
    drawVisualizer();
    requestAnimationFrame(loop);
  }

  /* =========================================================
     7. UI RENDERING: HUD, TOOLS, ITEM STRIP, SHOP, SCENES
     ========================================================= */
  function updateHUD() {
    document.getElementById('currencyBadge').textContent = state.currency;
    document.getElementById('shopCurrency').textContent = state.currency;

    const item = getActiveItem();
    document.getElementById('activeItemLabel').textContent = `${item.emoji} #${item.id} ${item.name}`;

    const next = ITEMS.find(i => !state.unlockedItems.includes(i.id));
    if (next) {
      const pct = Math.min(100, Math.round((state.totalCracks / next.unlock) * 100));
      document.getElementById('progressFill').style.width = `${pct}%`;
      document.getElementById('progressLabel').textContent = `${state.totalCracks} / ${next.unlock} → ${next.emoji} ${next.name}`;
    } else {
      document.getElementById('progressFill').style.width = '100%';
      document.getElementById('progressLabel').textContent = `${state.totalCracks} cracks • All 25 Unlocked! 👑`;
    }

    const bgmBtn = document.getElementById('bgmBtn');
    bgmBtn.textContent = state.bgmOn ? '🎵 On' : '🎵 Off';
    bgmBtn.classList.toggle('active', state.bgmOn);
    document.getElementById('sfxMuteBtn').textContent = state.sfxOn ? '🔊' : '🔇';
    document.getElementById('sfxVol').value = state.sfxVol;
  }

  function renderTools() {
    const bar = document.getElementById('toolsBar');
    bar.innerHTML = '';
    for (const t of TOOLS) {
      const btn = document.createElement('button');
      btn.className = `pill-btn tool-btn ${state.activeTool === t.id ? 'active' : ''}`;
      btn.textContent = `${t.icon} ${t.name}`;
      btn.onclick = () => {
        audio.init();
        state.activeTool = t.id;
        saveState();
        renderTools();
      };
      bar.appendChild(btn);
    }
  }

  function renderItemStrip() {
    const strip = document.getElementById('itemStrip');
    strip.innerHTML = '';
    for (const item of ITEMS) {
      const unlocked = state.unlockedItems.includes(item.id);
      const active = state.activeItemId === item.id;
      const chip = document.createElement('button');
      chip.className = `item-chip ${active ? 'active' : ''} ${unlocked ? '' : 'locked'}`;
      chip.title = unlocked ? item.name : `Unlocks at ${item.unlock} cracks`;
      chip.innerHTML = `
        <span class="chip-emoji">${unlocked ? item.emoji : '🔒'}</span>
        <span class="chip-num">#${item.id}</span>
        ${unlocked ? '' : `<span class="lock-badge">${item.unlock}</span>`}
      `;
      chip.onclick = () => {
        if (!unlocked) {
          showToast(`🔒 ${item.name} unlocks at ${item.unlock} cracks!`);
          return;
        }
        audio.init();
        state.activeItemId = item.id;
        toy.damage = 0; toy.cracks = []; toy.redipAnim = 0.5;
        saveState();
        renderItemStrip();
        updateHUD();
      };
      strip.appendChild(chip);
    }
  }

  function switchRelative(dir) {
    const list = state.unlockedItems.slice().sort((a,b) => a - b);
    const idx = list.indexOf(state.activeItemId);
    const nextIdx = (idx + dir + list.length) % list.length;
    state.activeItemId = list[nextIdx];
    toy.damage = 0; toy.cracks = []; toy.redipAnim = 0.5;
    saveState();
    renderItemStrip();
    updateHUD();
  }

  function renderShop() {
    const grid = document.getElementById('shopGrid');
    grid.innerHTML = '';
    for (const u of SHOP_UPGRADES) {
      const lvl = state.upgrades[u.id] || 0;
      const maxed = lvl >= u.max;
      const cost = u.baseCost + lvl * Math.round(u.baseCost * 0.8);
      const card = document.createElement('div');
      card.className = 'shop-item';
      card.innerHTML = `
        <div class="shop-item-top">
          <div class="shop-item-icon">${u.icon}</div>
          <div>
            <div class="shop-item-name">${u.name} <span style="color:#a855f7;">Lv.${lvl}/${u.max}</span></div>
            <div class="shop-item-desc">${u.desc}</div>
          </div>
        </div>
        <button class="pill-btn ${maxed ? 'lav' : 'gold'}" ${maxed ? 'disabled' : ''}>
          ${maxed ? 'MAXED ✨' : `Buy • ${cost} cracks`}
        </button>
      `;
      const btn = card.querySelector('button');
      if (!maxed) {
        btn.onclick = () => {
          if (state.currency < cost) { showToast('Need more cracks! Keep squishing 💖'); return; }
          state.currency -= cost;
          state.upgrades[u.id] = lvl + 1;
          audio.playMilestoneChime();
          saveState();
          renderShop();
          updateHUD();
        };
      }
      grid.appendChild(card);
    }
  }

  function renderScenes() {
    const grid = document.getElementById('scenesGrid');
    grid.innerHTML = '';
    for (const s of SCENES) {
      const unlocked = state.unlockedScenes.includes(s.id);
      const active = state.activeScene === s.id;
      const card = document.createElement('div');
      card.className = 'shop-item';
      card.innerHTML = `
        <div class="scene-preview" style="background:linear-gradient(135deg,${s.bg1},${s.bg2});">${s.emoji}</div>
        <div class="shop-item-name">${s.name}</div>
        <button class="pill-btn ${active ? 'active' : unlocked ? 'mint' : 'gold'}">
          ${active ? 'Equipped ✓' : unlocked ? 'Use Scene' : `Unlock • ${s.cost}`}
        </button>
      `;
      card.querySelector('button').onclick = () => {
        if (unlocked) {
          state.activeScene = s.id;
        } else {
          if (state.currency < s.cost) { showToast('Need more cracks to unlock this scene! 🎀'); return; }
          state.currency -= s.cost;
          state.unlockedScenes.push(s.id);
          state.activeScene = s.id;
          audio.playMilestoneChime();
        }
        saveState();
        renderScenes();
        updateHUD();
      };
      grid.appendChild(card);
    }
  }

  /* =========================================================
     8. WIRE UP BUTTONS & STARTUP
     ========================================================= */
  const welcome = document.getElementById('welcomeScreen');
  const welcomeBgmBtn = document.getElementById('welcomeBgmBtn');
  const welcomeSfxBtn = document.getElementById('welcomeSfxBtn');

  document.getElementById('playBtn').onclick = () => {
    audio.init();
    welcome.classList.add('hidden');
  };
  document.getElementById('homeBtn').onclick = () => welcome.classList.remove('hidden');
  document.getElementById('redipBtn').onclick = () => { audio.init(); triggerRedip(false); };
  document.getElementById('prevItemBtn').onclick = () => switchRelative(-1);
  document.getElementById('nextItemBtn').onclick = () => switchRelative(1);

  document.getElementById('bgmBtn').onclick = () => { audio.init(); audio.setBgm(!state.bgmOn); updateHUD(); };
  document.getElementById('sfxMuteBtn').onclick = () => { audio.init(); audio.setSfx(!state.sfxOn); updateHUD(); };
  document.getElementById('sfxVol').oninput = (e) => { audio.init(); audio.setSfx(true, parseFloat(e.target.value)); updateHUD(); };

  welcomeBgmBtn.onclick = () => {
    audio.init(); audio.setBgm(!state.bgmOn);
    welcomeBgmBtn.textContent = `🎵 Music: ${state.bgmOn ? 'On' : 'Off'}`;
    welcomeBgmBtn.classList.toggle('active', state.bgmOn);
    updateHUD();
  };
  welcomeSfxBtn.onclick = () => {
    audio.init(); audio.setSfx(!state.sfxOn);
    welcomeSfxBtn.textContent = `🎧 ASMR SFX: ${state.sfxOn ? 'On' : 'Off'}`;
    welcomeSfxBtn.classList.toggle('active', state.sfxOn);
    updateHUD();
  };

  const shopModal = document.getElementById('shopModal');
  const scenesModal = document.getElementById('scenesModal');
  document.getElementById('shopBtn').onclick = () => { renderShop(); shopModal.classList.add('open'); };
  document.getElementById('closeShopBtn').onclick = () => shopModal.classList.remove('open');
  document.getElementById('scenesBtn').onclick = () => { renderScenes(); scenesModal.classList.add('open'); };
  document.getElementById('closeScenesBtn').onclick = () => scenesModal.classList.remove('open');

  // DEV testing strip controls
  const devStrip = document.getElementById('devStrip');
  document.getElementById('devToggleBtn').onclick = () => {
    devStrip.classList.toggle('open');
  };
  document.getElementById('devAdd100').onclick = () => {
    audio.init();
    state.totalCracks += 100;
    state.currency += 100;
    checkUnlocks();
    saveState();
    updateHUD();
    showToast('🛠️ DEV: Added +100 Cracks!');
  };
  document.getElementById('devAdd1000').onclick = () => {
    audio.init();
    state.totalCracks += 1000;
    state.currency += 1000;
    checkUnlocks();
    saveState();
    updateHUD();
    showToast('🛠️ DEV: Added +1000 Cracks!');
  };
  document.getElementById('devUnlockAll').onclick = () => {
    audio.init();
    state.unlockedItems = ITEMS.map(i => i.id);
    state.unlockedScenes = SCENES.map(s => s.id);
    audio.playMilestoneChime();
    saveState();
    renderItemStrip();
    updateHUD();
    showToast('🛠️ DEV: Unlocked all 25 items & scenes!');
  };
  document.getElementById('devReset').onclick = () => {
    state = structuredClone(defaultState);
    toy.damage = 0;
    toy.cracks = [];
    saveState();
    renderTools();
    renderItemStrip();
    updateHUD();
    showToast('🛠️ DEV: Progress reset to start!');
  };

  window.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowLeft') switchRelative(-1);
    if (e.key === 'ArrowRight') switchRelative(1);
    if (e.key.toLowerCase() === 'r') triggerRedip(false);
  });

  renderTools();
  renderItemStrip();
  updateHUD();
  loop();
})();
</script>
</body>
</html>