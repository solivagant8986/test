<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Language of Love — 22,186 Sentences in 117 Languages</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
    body {
      background: #020105;
      color: #fff;
      font-family: 'Cormorant Garamond', serif;
      height: 100vh;
      width: 100vw;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #app-stage {
      position: relative;
      height: 100vh;
      aspect-ratio: 9 / 16;
      max-width: 100vw;
      background: #05030a;
      overflow: hidden;
      box-shadow: 0 0 80px rgba(255, 111, 174, 0.14);
      transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #app-stage.fullscreen-mode {
      aspect-ratio: unset;
      width: 100vw;
      height: 100vh;
    }

    canvas#gl-canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: grab;
    }
    canvas#gl-canvas:active { cursor: grabbing; }

    #hud-top-left {
      position: absolute;
      top: 28px;
      left: 24px;
      z-index: 10;
      pointer-events: none;
      transition: top 0.3s ease;
    }
    .has-mockup #hud-top-left { top: 64px; }

    .hud-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: rgba(255, 209, 227, 0.55);
      margin-bottom: 2px;
    }
    .hud-counter {
      font-family: 'JetBrains Mono', monospace;
      font-size: 26px;
      font-weight: 600;
      color: #fff;
      text-shadow: 0 0 18px rgba(255, 111, 174, 0.7);
      line-height: 1.1;
      margin-bottom: 12px;
    }
    .hud-counter span.dim {
      font-size: 14px;
      font-weight: 400;
      color: rgba(255, 255, 255, 0.35);
    }
    .hud-sub {
      font-family: 'JetBrains Mono', monospace;
      font-size: 15px;
      color: #5dffb0;
      text-shadow: 0 0 12px rgba(93, 255, 176, 0.5);
    }

    #ending-quote {
      position: absolute;
      bottom: 15%;
      left: 8%;
      right: 8%;
      text-align: center;
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: clamp(19px, 4.2vw, 26px);
      line-height: 1.4;
      color: #ffd1e3;
      text-shadow: 0 0 20px rgba(255, 111, 174, 0.8), 0 2px 10px rgba(0,0,0,0.9);
      opacity: 0;
      transform: translateY(10px);
      transition: opacity 1.2s ease, transform 1.2s ease;
      pointer-events: none;
      z-index: 12;
    }
    #ending-quote.visible {
      opacity: 1;
      transform: translateY(0);
    }

    #pov-caption {
      position: absolute;
      bottom: 54px;
      left: 0;
      right: 0;
      text-align: center;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.03em;
      color: rgba(255, 255, 255, 0.75);
      background: linear-gradient(to top, rgba(5,3,10,0.85), transparent);
      padding: 16px 16px 8px;
      pointer-events: none;
      z-index: 10;
      transition: bottom 0.3s ease;
    }
    .has-mockup #pov-caption { bottom: 138px; }

    #controls-bar {
      position: absolute;
      bottom: 10px;
      left: 12px;
      right: 12px;
      height: 36px;
      background: rgba(15, 10, 25, 0.75);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 111, 174, 0.25);
      border-radius: 20px;
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 0 12px;
      z-index: 20;
      opacity: 0.4;
      transition: opacity 0.25s ease;
    }
    #app-stage:hover #controls-bar, #controls-bar:focus-within { opacity: 1; }

    .ctrl-btn {
      background: none;
      border: none;
      color: #ffd1e3;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      cursor: pointer;
      padding: 4px 6px;
      border-radius: 6px;
      transition: background 0.2s, color 0.2s;
      white-space: nowrap;
    }
    .ctrl-btn:hover { background: rgba(255, 111, 174, 0.2); color: #fff; }
    .ctrl-btn.active { color: #5dffb0; }

    #timeline-slider {
      flex: 1;
      accent-color: #ff6fae;
      height: 4px;
      cursor: pointer;
    }
    #time-display {
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      color: rgba(255,255,255,0.7);
      min-width: 38px;
      text-align: right;
    }

    #mockup-top {
      display: none;
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 36px;
      background: rgba(18, 14, 28, 0.92);
      border-bottom: 1px solid rgba(255,255,255,0.08);
      align-items: center;
      padding: 0 14px;
      gap: 7px;
      z-index: 15;
    }
    .has-mockup #mockup-top { display: flex; }
    .dot { width: 10px; height: 10px; border-radius: 50%; }
    .dot.r { background: #ff5f56; }
    .dot.y { background: #ffbd2e; }
    .dot.g { background: #27c93f; }
    .win-title {
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      color: rgba(255,255,255,0.65);
      margin-left: 8px;
    }

    #mockup-code {
      display: none;
      position: absolute;
      bottom: 50px; left: 10px; right: 10px;
      height: 82px;
      background: rgba(10, 8, 18, 0.88);
      border: 1px solid rgba(93, 255, 176, 0.2);
      border-radius: 8px;
      padding: 8px 12px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      line-height: 1.45;
      color: #5dffb0;
      overflow: hidden;
      z-index: 14;
      pointer-events: none;
    }
    .has-mockup #mockup-code { display: block; }
    #code-scroll-inner { animation: scrollCode 18s linear infinite; white-space: pre; }
    @keyframes scrollCode {
      0% { transform: translateY(0); }
      100% { transform: translateY(-50%); }
    }

    #loader {
      position: absolute;
      inset: 0;
      background: #05030a;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 50;
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      color: #ff6fae;
      letter-spacing: 0.15em;
      transition: opacity 0.6s ease;
    }
  </style>

  <script type="importmap">
    {
      "imports": {
        "three": "https://jsdelivr.net",
        "three/addons/": "https://jsdelivr.net"
      }
    }
  </script>
</head>
<body>

  <div id="app-stage">
    <div id="loader">WEAVING 22,186 LOVE LETTERS...</div>

    <div id="mockup-top">
      <span class="dot r"></span>
      <span class="dot y"></span>
      <span class="dot g"></span>
      <span class="win-title">Language_of_Love — React · Three.js</span>
    </div>

    <div id="hud-top-left">
      <div class="hud-label">sentences</div>
      <div class="hud-counter"><span id="sentence-count">0</span> <span class="dim">/ 22,186</span></div>
      <div class="hud-label">languages</div>
      <div class="hud-sub">117 <span class="dim" style="color:rgba(255,255,255,0.35)">/ 117</span></div>
    </div>

    <div id="ending-quote">
      “Love has no language, yet every language knows how to express it.”
    </div>

    <div id="pov-caption">pov: i wrote I love you 22,000 times... in 117 languages</div>

    <div id="mockup-code">
      <div id="code-scroll-inner"></div>
    </div>

    <div id="controls-bar">
      <button class="ctrl-btn" id="btn-play" title="Space">❚❚</button>
      <button class="ctrl-btn" id="btn-replay" title="Phím R">↻ Replay</button>
      <input type="range" id="timeline-slider" min="0" max="29" step="0.01" value="0" />
      <span id="time-display">00.0s</span>
      <button class="ctrl-btn" id="btn-aspect" title="Đổi 9:16 / Full">⛶</button>
      <button class="ctrl-btn" id="btn-mockup" title="Khung quay màn hình">{ }</button>
    </div>

    <canvas id="gl-canvas"></canvas>
  </div>

  <script type="module">
    import * as THREE from 'three';
    import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
    import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
    import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
    import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // =========================================================================
    // 1. CẤU HÌNH THAM SỐ DỄ CHỈNH SỬA
    // =========================================================================
    const CONFIG = {
      TOTAL_INSTANCES: 22186,     // Tổng số mảnh chữ ghép thành bông hồng
      DURATION: 29.0,             // Tổng thời lượng phim (giây)
      CAMERA_SPEED: 1.0,          // Hệ số tốc độ phát (1.0 = chuẩn 29s)
      BLOOM_STRENGTH: 1.25,       // Độ rực sáng Bloom
      BLOOM_RADIUS: 0.82,         // Độ lan tỏa ánh sáng
      BLOOM_THRESHOLD: 0.14,      // Ngưỡng phát sáng
      COLORS: {
        bg: 0x05030a,
        petalCore:  new THREE.Color('#c2185b'), // Hồng đậm lõi hoa
        petalMid:   new THREE.Color('#ff6fae'), // Hồng neon thân cánh
        petalEdge:  new THREE.Color('#ffd1e3'), // Hồng phấn sáng mép cánh
        stemMint:   new THREE.Color('#5dffb0'), // Xanh mint thân & lá
