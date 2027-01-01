<!DOCTYPE html>  
<html lang="ru">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />  
  <title>I love you &lt;3</title>  
  
  <!-- Чистый современный шрифт Inter -->  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />  
  
  <!-- Telegram WebApp SDK -->  
  <script src="https://telegram.org/js/telegram-web-app.js"></script>  
  
  <style>  
    :root {  
      --bg-top: #080412;  
      --bg-mid: #1c0b2b;  
      --bg-bottom: #3a1130;  
      --rose: #ff5c9c;  
      --rose-soft: #ffc2dc;  
      --gold: #f8d49c;  
      --text-main: #fff8fb;  
      --text-muted: rgba(255, 224, 236, 0.72);  
    }  
  
    * {  
      margin: 0;  
      padding: 0;  
      box-sizing: border-box;  
      -webkit-tap-highlight-color: transparent;  
      user-select: none;  
    }  
  
    html, body {  
      width: 100%;  
      height: 100%;  
      height: 100dvh;  
      overflow: hidden;  
      background: linear-gradient(180deg, var(--bg-top) 0%, var(--bg-mid) 48%, var(--bg-bottom) 100%);  
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;  
      color: var(--text-main);  
      touch-action: none;  
    }  
  
    /* Мягкое атмосферное свечение фона */  
    .ambient-sky {  
      position: fixed;  
      inset: 0;  
      pointer-events: none;  
      z-index: 1;  
      background:  
        radial-gradient(circle at 50% 42%, rgba(255, 118, 175, 0.08) 0%, transparent 55%),  
        radial-gradient(circle at 15% 88%, rgba(255, 92, 156, 0.14) 0%, transparent 45%),  
        radial-gradient(circle at 85% 88%, rgba(230, 72, 128, 0.14) 0%, transparent 45%);  
      transition: opacity 3s ease;  
    }  
  
    .revealed .ambient-sky {  
      background:  
        radial-gradient(circle at 50% 40%, rgba(255, 180, 210, 0.15) 0%, transparent 56%),  
        radial-gradient(circle at 50% 85%, rgba(248, 212, 156, 0.12) 0%, transparent 48%),  
        radial-gradient(circle at 15% 90%, rgba(255, 92, 156, 0.2) 0%, transparent 45%),  
        radial-gradient(circle at 85% 90%, rgba(230, 72, 128, 0.2) 0%, transparent 45%);  
    }  
  
    /* Canvas для звёзд, салютов, фонариков, лепестков и сердечек */  
    #fx-canvas {  
      position: fixed;  
      inset: 0;  
      width: 100%;  
      height: 100%;  
      z-index: 2;  
      pointer-events: none;  
    }  
  
    /* ================================  
       ФАЗА 0: НАЧАЛЬНЫЙ ЭКРАН  
    ================================ */  
    .start-screen {  
      position: fixed;  
      inset: 0;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      z-index: 10;  
      padding: 24px;  
      transition: opacity 1.1s cubic-bezier(0.22, 1, 0.36, 1), transform 1.2s cubic-bezier(0.22, 1, 0.36, 1);  
    }  
  
    .start-screen.hidden {  
      opacity: 0;  
      transform: scale(1.18);  
      pointer-events: none;  
    }  
  
    .heart-btn-wrap {  
      position: relative;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      margin-bottom: 24px;  
    }  
  
    .idle-ring {  
      position: absolute;  
      width: 112px;  
      height: 112px;  
      border-radius: 50%;  
      border: 1px solid rgba(255, 178, 210, 0.38);  
      animation: idlePulseRing 2.8s ease-out infinite;  
      pointer-events: none;  
    }  
  
    .idle-ring:nth-child(2) {  
      animation-delay: 1.4s;  
    }  
  
    @keyframes idlePulseRing {  
      0% { transform: scale(0.9); opacity: 0.7; }  
      100% { transform: scale(2.15); opacity: 0; }  
    }  
  
    .heart-btn {  
      position: relative;  
      width: 102px;  
      height: 102px;  
      border: 1px solid rgba(255, 224, 236, 0.3);  
      border-radius: 50%;  
      background: radial-gradient(circle at 35% 30%, rgba(255, 148, 194, 0.32), rgba(200, 42, 102, 0.2) 65%, rgba(20, 8, 30, 0.55));  
      box-shadow:  
        0 0 36px rgba(255, 92, 156, 0.42),  
        inset 0 0 20px rgba(255, 210, 228, 0.28);  
      backdrop-filter: blur(10px);  
      -webkit-backdrop-filter: blur(10px);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      cursor: pointer;  
      animation: heartBreath 2.2s ease-in-out infinite;  
      transition: transform 0.2s ease;  
    }  
  
    .heart-btn:active {  
      transform: scale(0.92);  
    }  
  
    .heart-btn svg {  
      width: 48px;  
      height: 48px;  
      fill: url(#btnHeartGrad);  
      filter: drop-shadow(0 0 12px rgba(255, 110, 168, 0.75));  
    }  
  
    @keyframes heartBreath {  
      0%, 100% { transform: scale(1); }  
      50% { transform: scale(1.07); }  
    }  
  
    .prompt-text {  
      font-size: 15px;  
      font-weight: 400;  
      letter-spacing: 0.04em;  
      color: var(--text-muted);  
      text-shadow: 0 0 16px rgba(255, 118, 175, 0.45);  
      animation: captionGlow 2.8s ease-in-out infinite;  
    }  
  
    @keyframes captionGlow {  
      0%, 100% { opacity: 0.7; }  
      50% { opacity: 1; }  
    }  
  
    /* ================================  
       ФАЗА 2: БОТАНИЧЕСКИЙ САД (SVG)  
       Медленно растёт 1.0s – 4.5s  
    ================================ */  
    .garden {  
      position: fixed;  
      inset: 0;  
      pointer-events: none;  
      z-index: 4;  
      overflow: hidden;  
    }  
  
    .plant {  
      position: absolute;  
      bottom: -24px;  
      transform-origin: bottom center;  
      filter: drop-shadow(0 0 14px rgba(255, 110, 168, 0.25));  
    }  
  
    .plant svg {  
      width: 100%;  
      height: 100%;  
      display: block;  
      overflow: visible;  
    }  
  
    /* Анимация прорастания стебля */  
    .stem {  
      stroke-dasharray: 280;  
      stroke-dashoffset: 280;  
      transition: stroke-dashoffset 2.4s cubic-bezier(0.22, 1, 0.36, 1) var(--stem-delay, 0.8s);  
    }  
  
    .revealed .stem {  
      stroke-dashoffset: 0;  
    }  
  
    /* Анимация раскрытия листьев */  
    .leaf {  
      transform-box: fill-box;  
      transform-origin: center bottom;  
      opacity: 0;  
      transform: scale(0.1) rotate(-18deg);  
      transition:  
        opacity 1.2s ease var(--leaf-delay, 1.5s),  
        transform 1.6s cubic-bezier(0.34, 1.4, 0.64, 1) var(--leaf-delay, 1.5s);  
    }  
  
    .revealed .leaf {  
      opacity: 0.92;  
      transform: scale(1) rotate(0deg);  
    }  
  
    /* Послойное распускание бутона */  
    .bloom-outer {  
      transform-box: fill-box;  
      transform-origin: center;  
      opacity: 0;  
      transform: scale(0.05) rotate(-25deg);  
      transition:  
        opacity 1.2s ease var(--bloom-delay, 2.0s),  
        transform 2.0s cubic-bezier(0.22, 1, 0.36, 1) var(--bloom-delay, 2.0s);  
    }  
  
    .bloom-inner {  
      transform-box: fill-box;  
      transform-origin: center;  
      opacity: 0;  
      transform: scale(0.05) rotate(25deg);  
      transition:  
        opacity 1.2s ease calc(var(--bloom-delay, 2.0s) + 0.45s),  
        transform 1.8s cubic-bezier(0.22, 1, 0.36, 1) calc(var(--bloom-delay, 2.0s) + 0.45s);  
    }  
  
    .revealed .bloom-outer,  
    .revealed .bloom-inner {  
      opacity: 1;  
      transform: scale(1) rotate(0deg);  
    }  
  
    /* Лёгкое покачивание после роста */  
    .revealed .sway {  
      transform-origin: bottom center;  
      animation: breezeSway var(--sway-dur, 6s) ease-in-out infinite alternate;  
      animation-delay: calc(var(--bloom-delay, 2.0s) + 1.2s);  
    }  
  
    @keyframes breezeSway {  
      0% { transform: rotate(-2.2deg); }  
      100% { transform: rotate(2.2deg); }  
    }  
  
    /* Позиции цветов по краям и снизу */  
    .p-left-1 { left: -28px; width: clamp(135px, 38vw, 220px); height: clamp(220px, 54vw, 340px); --stem-delay: 0.7s; --leaf-delay: 1.4s; --bloom-delay: 2.0s; --sway-dur: 6.2s; }  
    .p-right-1 { right: -28px; width: clamp(135px, 38vw, 220px); height: clamp(220px, 54vw, 340px); --stem-delay: 0.9s; --leaf-delay: 1.6s; --bloom-delay: 2.2s; --sway-dur: 6.8s; }  
    .p-left-2 { left: 10%; width: clamp(100px, 28vw, 165px); height: clamp(165px, 42vw, 250px); --stem-delay: 1.1s; --leaf-delay: 1.9s; --bloom-delay: 2.5s; --sway-dur: 5.6s; }  
    .p-right-2 { right: 10%; width: clamp(100px, 28vw, 165px); height: clamp(165px, 42vw, 250px); --stem-delay: 1.25s; --leaf-delay: 2.0s; --bloom-delay: 2.65s; --sway-dur: 5.9s; }  
    .p-center-l { left: 26%; width: clamp(86px, 24vw, 140px); height: clamp(135px, 34vw, 210px); --stem-delay: 1.4s; --leaf-delay: 2.1s; --bloom-delay: 2.9s; --sway-dur: 5.1s; }  
    .p-center-r { right: 26%; width: clamp(86px, 24vw, 140px); height: clamp(135px, 34vw, 210px); --stem-delay: 1.55s; --leaf-delay: 2.2s; --bloom-delay: 3.05s; --sway-dur: 5.3s; }  
    .p-center-mid { left: 50%; transform: translateX(-50%); width: clamp(92px, 26vw, 148px); height: clamp(120px, 30vw, 190px); --stem-delay: 1.7s; --leaf-delay: 2.35s; --bloom-delay: 3.25s; --sway-dur: 4.8s; }  
  
    /* ================================  
       ФАЗА 5: НАДПИСЬ "I love you <3"  
       Обычный чистый современный шрифт  
       Появляется по буквам с 4.8s до 7.2s  
    ================================ */  
    .message-layer {  
      position: fixed;  
      inset: 0;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      padding: 24px;  
      z-index: 6;  
      pointer-events: none;  
      transform: translateY(-7vh);  
    }  
  
    .love-title {  
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;  
      font-weight: 500;  
      font-size: clamp(2.1rem, 8.8vw, 3.6rem);  
      letter-spacing: 0.01em;  
      line-height: 1.25;  
      color: var(--text-main);  
      text-align: center;  
      text-shadow: 0 2px 24px rgba(255, 160, 198, 0.32), 0 0 8px rgba(255, 255, 255, 0.25);  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: center;  
      gap: 0;  
    }  
  
    .love-title .char {  
      display: inline-block;  
      opacity: 0;  
      transform: translateY(14px) scale(0.96);  
      filter: blur(4px);  
      transition:  
        opacity 0.9s cubic-bezier(0.22, 1, 0.36, 1),  
        transform 0.9s cubic-bezier(0.22, 1, 0.36, 1),  
        filter 0.9s ease;  
    }  
  
    .love-title .char.space {  
      width: 0.32em;  
    }  
  
    .revealed .love-title .char {  
      opacity: 1;  
      transform: translateY(0) scale(1);  
      filter: blur(0);  
    }  
  
    .revealed .love-title.breathing {  
      animation: titleBreath 4.2s ease-in-out infinite;  
    }  
  
    @keyframes titleBreath {  
      0%, 100% {  
        transform: scale(1);  
        text-shadow: 0 2px 24px rgba(255, 160, 198, 0.28), 0 0 8px rgba(255, 255, 255, 0.2);  
      }  
      50% {  
        transform: scale(1.028);  
        text-shadow: 0 4px 32px rgba(255, 160, 198, 0.48), 0 0 14px rgba(255, 240, 246, 0.4);  
      }  
    }  
  
    .love-hint {  
      margin-top: 14px;  
      font-size: 13px;  
      font-weight: 300;  
      letter-spacing: 0.04em;  
      color: var(--text-muted);  
      opacity: 0;  
      transform: translateY(10px);  
      transition: opacity 1.4s ease 6.8s, transform 1.4s ease 6.8s;  
    }  
  
    .revealed .love-hint {  
      opacity: 0.78;  
      transform: translateY(0);  
    }  
  
    /* ================================  
       КНОПКА «СНАЧАЛА» (Вверху справа)  
    ================================ */  
    .replay-btn {  
      position: fixed;  
      top: calc(env(safe-area-inset-top, 14px) + 14px);  
      right: calc(env(safe-area-inset-right, 14px) + 14px);  
      z-index: 20;  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      padding: 8px 14px;  
      border-radius: 999px;  
      border: 1px solid rgba(255, 214, 232, 0.24);  
      background: rgba(18, 7, 28, 0.48);  
      backdrop-filter: blur(10px);  
      -webkit-backdrop-filter: blur(10px);  
      color: rgba(255, 232, 242, 0.9);  
      font-family: 'Inter', sans-serif;  
      font-size: 12px;  
      font-weight: 400;  
      cursor: pointer;  
      opacity: 0;  
      transform: translateY(-10px);  
      pointer-events: none;  
      transition: opacity 1s ease 5.6s, transform 1s ease 5.6s, background 0.2s ease;  
    }  
  
    .revealed .replay-btn {  
      opacity: 0.85;  
      transform: translateY(0);  
      pointer-events: auto;  
    }  
  
    .replay-btn:active {  
      background: rgba(255, 92, 156, 0.25);  
    }  
  
    .replay-btn svg {  
      width: 14px;  
      height: 14px;  
      stroke: currentColor;  
      fill: none;  
      stroke-width: 1.9;  
      stroke-linecap: round;  
      stroke-linejoin: round;  
    }  
  </style>  
</head>  
<body>  
  <!-- Градиенты для SVG -->  
  <svg width="0" height="0" style="position:absolute">  
    <defs>  
      <linearGradient id="btnHeartGrad" x1="0%" y1="0%" x2="100%" y2="100%">  
        <stop offset="0%" stop-color="#ffe0ee" />  
        <stop offset="50%" stop-color="#ff5c9c" />  
        <stop offset="100%" stop-color="#c9185b" />  
      </linearGradient>  
  
      <linearGradient id="stemGrad" x1="0%" y1="100%" x2="0%" y2="0%">  
        <stop offset="0%" stop-color="#142e24" />  
        <stop offset="100%" stop-color="#488f71" />  
      </linearGradient>  
  
      <radialGradient id="roseGrad" cx="50%" cy="65%" r="65%">  
        <stop offset="0%" stop-color="#9e0b46" />  
        <stop offset="55%" stop-color="#f24b8f" />  
        <stop offset="100%" stop-color="#ffcce2" />  
      </radialGradient>  
  
      <radialGradient id="sakuraGrad" cx="50%" cy="70%" r="70%">  
        <stop offset="0%" stop-color="#ff74aa" />  
        <stop offset="55%" stop-color="#ffc4dd" />  
        <stop offset="100%" stop-color="#fff5f9" />  
      </radialGradient>  
  
      <radialGradient id="lilyGrad" cx="50%" cy="65%" r="65%">  
        <stop offset="0%" stop-color="#f2b8d0" />  
        <stop offset="50%" stop-color="#ffe8f2" />  
        <stop offset="100%" stop-color="#ffffff" />  
      </radialGradient>  
    </defs>  
  </svg>  
  
  <div class="ambient-sky"></div>  
  <canvas id="fx-canvas"></canvas>  
  
  <!-- Ботанический сад (стебли, листья, розы, сакура, лилии) -->  
  <div class="garden" id="garden" aria-hidden="true">  
    <!-- Левая большая роза -->  
    <div class="plant p-left-1">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 180 280">  
          <path class="stem" d="M90 280 C84 220, 104 165, 88 92" stroke="url(#stemGrad)" stroke-width="4.2" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M90 202 C54 190, 38 166, 48 152 C72 158, 84 176, 90 202Z" fill="#2c634d"/>  
          <path class="leaf" d="M92 168 C128 156, 142 134, 134 120 C110 126, 98 144, 92 168Z" fill="#35755c"/>  
          <g transform="translate(88, 86)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-34" rx="22" ry="30" fill="url(#roseGrad)"/>  
              <ellipse cx="32" cy="-12" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(72 32 -12)"/>  
              <ellipse cx="20" cy="26" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(144 20 26)"/>  
              <ellipse cx="-20" cy="26" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(-144 -20 26)"/>  
              <ellipse cx="-32" cy="-12" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(-72 -32 -12)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="19" fill="#ff5c9c"/>  
              <circle cx="0" cy="0" r="12" fill="#ffcce2"/>  
              <circle cx="0" cy="0" r="5" fill="#fff9fc"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Правая большая роза -->  
    <div class="plant p-right-1">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 180 280">  
          <path class="stem" d="M90 280 C96 220, 76 165, 92 92" stroke="url(#stemGrad)" stroke-width="4.2" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M90 198 C126 186, 142 162, 132 148 C108 154, 96 172, 90 198Z" fill="#2c634d"/>  
          <path class="leaf" d="M88 164 C52 152, 38 130, 46 116 C70 122, 82 140, 88 164Z" fill="#35755c"/>  
          <g transform="translate(92, 86)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-34" rx="22" ry="30" fill="url(#roseGrad)"/>  
              <ellipse cx="32" cy="-12" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(72 32 -12)"/>  
              <ellipse cx="20" cy="26" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(144 20 26)"/>  
              <ellipse cx="-20" cy="26" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(-144 -20 26)"/>  
              <ellipse cx="-32" cy="-12" rx="22" ry="30" fill="url(#roseGrad)" transform="rotate(-72 -32 -12)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="19" fill="#ff5c9c"/>  
              <circle cx="0" cy="0" r="12" fill="#ffcce2"/>  
              <circle cx="0" cy="0" r="5" fill="#fff9fc"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Сакура слева -->  
    <div class="plant p-left-2">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 150 220">  
          <path class="stem" d="M75 220 C68 175, 84 130, 72 78" stroke="url(#stemGrad)" stroke-width="3.4" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M75 152 C44 142, 36 124, 42 114 C62 118, 70 132, 75 152Z" fill="#2f6951"/>  
          <g transform="translate(72, 72)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-26" rx="15" ry="24" fill="url(#sakuraGrad)"/>  
              <ellipse cx="24" cy="-8" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(72 24 -8)"/>  
              <ellipse cx="15" cy="21" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(144 15 21)"/>  
              <ellipse cx="-15" cy="21" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(-144 -15 21)"/>  
              <ellipse cx="-24" cy="-8" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(-72 -24 -8)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="8" fill="#ffe6f2"/>  
              <circle cx="0" cy="0" r="3.5" fill="#f8d49c"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Сакура справа -->  
    <div class="plant p-right-2">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 150 220">  
          <path class="stem" d="M75 220 C82 175, 66 130, 78 78" stroke="url(#stemGrad)" stroke-width="3.4" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M75 152 C106 142, 114 124, 108 114 C88 118, 80 132, 75 152Z" fill="#2f6951"/>  
          <g transform="translate(78, 72)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-26" rx="15" ry="24" fill="url(#sakuraGrad)"/>  
              <ellipse cx="24" cy="-8" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(72 24 -8)"/>  
              <ellipse cx="15" cy="21" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(144 15 21)"/>  
              <ellipse cx="-15" cy="21" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(-144 -15 21)"/>  
              <ellipse cx="-24" cy="-8" rx="15" ry="24" fill="url(#sakuraGrad)" transform="rotate(-72 -24 -8)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="8" fill="#ffe6f2"/>  
              <circle cx="0" cy="0" r="3.5" fill="#f8d49c"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Белая лилия слева от центра -->  
    <div class="plant p-center-l">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 140 190">  
          <path class="stem" d="M70 190 C65 148, 76 112, 70 68" stroke="url(#stemGrad)" stroke-width="3" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M70 136 C44 128, 36 110, 44 102 C60 106, 66 120, 70 136Z" fill="#2e6b52"/>  
          <g transform="translate(70, 62)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-24" rx="11" ry="26" fill="url(#lilyGrad)"/>  
              <ellipse cx="21" cy="-8" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(60 21 -8)"/>  
              <ellipse cx="14" cy="18" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(120 14 18)"/>  
              <ellipse cx="-14" cy="18" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(-120 -14 18)"/>  
              <ellipse cx="-21" cy="-8" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(-60 -21 -8)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="6" fill="#f8d49c"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Белая лилия справа от центра -->  
    <div class="plant p-center-r">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 140 190">  
          <path class="stem" d="M70 190 C75 148, 64 112, 70 68" stroke="url(#stemGrad)" stroke-width="3" fill="none" stroke-linecap="round"/>  
          <path class="leaf" d="M70 136 C96 128, 104 110, 96 102 C80 106, 74 120, 70 136Z" fill="#2e6b52"/>  
          <g transform="translate(70, 62)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-24" rx="11" ry="26" fill="url(#lilyGrad)"/>  
              <ellipse cx="21" cy="-8" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(60 21 -8)"/>  
              <ellipse cx="14" cy="18" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(120 14 18)"/>  
              <ellipse cx="-14" cy="18" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(-120 -14 18)"/>  
              <ellipse cx="-21" cy="-8" rx="11" ry="26" fill="url(#lilyGrad)" transform="rotate(-60 -21 -8)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="6" fill="#f8d49c"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  
    <!-- Центральный цветок -->  
    <div class="plant p-center-mid">  
      <div class="sway" style="width:100%;height:100%;">  
        <svg viewBox="0 0 140 170">  
          <path class="stem" d="M70 170 C68 134, 72 104, 70 66" stroke="url(#stemGrad)" stroke-width="3" fill="none" stroke-linecap="round"/>  
          <g transform="translate(70, 62)">  
            <g class="bloom-outer">  
              <ellipse cx="0" cy="-22" rx="14" ry="22" fill="url(#roseGrad)"/>  
              <ellipse cx="21" cy="-7" rx="14" ry="22" fill="url(#roseGrad)" transform="rotate(72 21 -7)"/>  
              <ellipse cx="13" cy="18" rx="14" ry="22" fill="url(#roseGrad)" transform="rotate(144 13 18)"/>  
              <ellipse cx="-13" cy="18" rx="14" ry="22" fill="url(#roseGrad)" transform="rotate(-144 -13 18)"/>  
              <ellipse cx="-21" cy="-7" rx="14" ry="22" fill="url(#roseGrad)" transform="rotate(-72 -21 -7)"/>  
            </g>  
            <g class="bloom-inner">  
              <circle cx="0" cy="0" r="9" fill="#ffcce2"/>  
              <circle cx="0" cy="0" r="4" fill="#fff"/>  
            </g>  
          </g>  
        </svg>  
      </div>  
    </div>  
  </div>  
  
  <!-- Начальный экран -->  
  <div class="start-screen" id="startScreen">  
    <div class="heart-btn-wrap">  
      <div class="idle-ring"></div>  
      <div class="idle-ring"></div>  
      <button class="heart-btn" id="openBtn" aria-label="Нажми сюда">  
        <svg viewBox="0 0 24 24">  
          <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>  
        </svg>  
      </button>  
    </div>  
    <div class="prompt-text">Нажми сюда ✨</div>  
  </div>  
  
  <!-- Главная фраза обычным чистым шрифтом -->  
  <div class="message-layer">  
    <h1 class="love-title" id="loveTitle" aria-label="I love you <3"></h1>  
    <p class="love-hint">нажми или проведи по экрану</p>  
  </div>  
  
  <!-- Кнопка «Сначала» -->  
  <button class="replay-btn" id="replayBtn" title="Сначала">  
    <svg viewBox="0 0 24 24">  
      <path d="M3 12a9 9 0 1 0 3-6.7L3 8" />  
      <path d="M3 3v5h5" />  
    </svg>  
    <span>Сначала</span>  
  </button>  
  
  <script>  
    (function () {  
      // Инициализация Telegram WebApp  
      try {  
        if (window.Telegram && window.Telegram.WebApp) {  
          const tg = window.Telegram.WebApp;  
          tg.ready();  
          tg.expand();  
          if (tg.setHeaderColor) tg.setHeaderColor('#080412');  
          if (tg.setBackgroundColor) tg.setBackgroundColor('#080412');  
        }  
      } catch (e) {}  
  
      const canvas = document.getElementById('fx-canvas');  
      const ctx = canvas.getContext('2d');  
      const startScreen = document.getElementById('startScreen');  
      const openBtn = document.getElementById('openBtn');  
      const replayBtn = document.getElementById('replayBtn');  
      const loveTitle = document.getElementById('loveTitle');  
  
      // Разбиваем фразу "I love you <3" по буквам для плавного появления  
      const phrase = 'I love you <3';  
      const charEls = [];  
      for (let i = 0; i < phrase.length; i++) {  
        const ch = phrase[i];  
        const span = document.createElement('span');  
        span.className = ch === ' ' ? 'char space' : 'char';  
        span.textContent = ch === ' ' ? '\u00A0' : ch;  
        // Плавная задержка от 4.8s до ~6.8s  
        span.style.transitionDelay = (4.8 + i * 0.14).toFixed(2) + 's';  
        loveTitle.appendChild(span);  
        charEls.push(span);  
      }  
  
      let width = 0;  
      let height = 0;  
      let dpr = Math.min(window.devicePixelRatio || 1, 2);  
      let isRevealed = false;  
      let revealStartTime = 0;  
      let lastHeartSpawn = 0;  
      let lastPetalSpawn = 0;  
      let lastLanternSpawn = 0;  
      let lastDragSpawn = 0;  
      let timers = [];  
  
      const heartColors = ['#ff5c9c', '#ffc2dc', '#f24b8f', '#f8d49c', 'rgba(255,255,255,0.88)', '#e63973'];  
      const petalColors = ['#ffd4e6', '#ff9ec4', '#ffeaf3', '#f9c2d8'];  
      const sparkColors = ['#ffffff', '#ffe4b5', '#ffd6e7', '#ffb3d1', '#f8d49c'];  
  
      const stars = [];  
      const rings = [];  
      const lanterns = [];  
      const petals = [];  
      const hearts = [];  
      const sparkles = [];  
  
      function resizeCanvas() {  
        width = window.innerWidth;  
        height = window.innerHeight;  
        canvas.width = width * dpr;  
        canvas.height = height * dpr;  
        canvas.style.width = width + 'px';  
        canvas.style.height = height + 'px';  
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);  
      }  
  
      function initStars() {  
        stars.length = 0;  
        const count = Math.min(Math.floor((width * height) / 8500), 90);  
        for (let i = 0; i < count; i++) {  
          const isBokeh = Math.random() < 0.22;  
          stars.push({  
            x: Math.random() * width,  
            y: Math.random() * height,  
            r: isBokeh ? Math.random() * 16 + 6 : Math.random() * 1.6 + 0.5,  
            vx: (Math.random() - 0.5) * 0.12,  
            vy: -(Math.random() * 0.2 + 0.05),  
            alpha: isBokeh ? Math.random() * 0.07 + 0.025 : Math.random() * 0.75 + 0.2,  
            phase: Math.random() * Math.PI * 2,  
            speed: Math.random() * 0.022 + 0.008,  
            isBokeh,  
            color: sparkColors[Math.floor(Math.random() * sparkColors.length)]  
          });  
        }  
      }  
  
      function drawHeart(x, y, size, color, alpha, rot) {  
        ctx.save();  
        ctx.translate(x, y);  
        ctx.rotate(rot);  
        ctx.globalAlpha = Math.max(0, Math.min(1, alpha));  
        ctx.fillStyle = color;  
        ctx.shadowColor = color;  
        ctx.shadowBlur = size * 0.5;  
  
        ctx.beginPath();  
        const top = size * 0.3;  
        ctx.moveTo(0, top);  
        ctx.bezierCurveTo(0, 0, -size / 2, 0, -size / 2, top);  
        ctx.bezierCurveTo(-size / 2, (size + top) / 2, 0, (size + top) / 1.15, 0, size);  
        ctx.bezierCurveTo(0, (size + top) / 1.15, size / 2, (size + top) / 2, size / 2, top);  
        ctx.bezierCurveTo(size / 2, 0, 0, 0, 0, top);  
        ctx.closePath();  
        ctx.fill();  
        ctx.restore();  
      }  
  
      function spawnRing(x, y, delayMs = 0) {  
        const id = setTimeout(() => {  
          rings.push({ x, y, r: 24, maxR: Math.max(width, height) * 0.75, alpha: 0.75 });  
        }, delayMs);  
        timers.push(id);  
      }  
  
      function spawnHeartBurst(cx, cy, count = 20, speedScale = 1) {  
        for (let i = 0; i < count; i++) {  
          const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.25;  
          const speed = (Math.random() * 2.8 + 1.1) * speedScale;  
          hearts.push({  
            x: cx,  
            y: cy,  
            vx: Math.cos(angle) * speed,  
            vy: Math.sin(angle) * speed - 0.5,  
            size: Math.random() * 12 + 7,  
            color: heartColors[Math.floor(Math.random() * heartColors.length)],  
            life: 1,  
            decay: Math.random() * 0.008 + 0.006,  
            rot: (Math.random() - 0.5) * 0.6,  
            vRot: (Math.random() - 0.5) * 0.025,  
            sway: Math.random() * Math.PI * 2,  
            isBurst: true  
          });  
        }  
      }  
  
      function spawnHeartSkyFirework(cx, cy) {  
        // Салют в форме сердца в небе  
        const count = 26;  
        for (let i = 0; i < count; i++) {  
          const t = (Math.PI * 2 * i) / count;  
          const hx = 16 * Math.pow(Math.sin(t), 3);  
          const hy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));  
          const scale = 0.16 + Math.random() * 0.04;  
          sparkles.push({  
            x: cx,  
            y: cy,  
            vx: hx * scale,  
            vy: hy * scale,  
            size: Math.random() * 2.6 + 1.4,  
            color: i % 3 === 0 ? '#f8d49c' : '#ffc2dc',  
            life: 1,  
            decay: Math.random() * 0.008 + 0.007,  
            gravity: 0.012  
          });  
        }  
      }  
  
      function spawnParallaxHeart() {  
        const depth = Math.random(); // 0 = далеко, 1 = близко  
        hearts.push({  
          x: Math.random() * width,  
          y: height + 24,  
          vx: (Math.random() - 0.5) * 0.4,  
          vy: -(0.7 + depth * 1.6),  
          size: 7 + depth * 14,  
          color: heartColors[Math.floor(Math.random() * heartColors.length)],  
          life: 0.85,  
          decay: 0.0018 + (1 - depth) * 0.001,  
          rot: (Math.random() - 0.5) * 0.5,  
          vRot: (Math.random() - 0.5) * 0.018,  
          sway: Math.random() * Math.PI * 2,  
          isBurst: false  
        });  
      }  
  
      function spawnPetal(x = Math.random() * width, y = -16) {  
        petals.push({  
          x,  
          y,  
          vx: Math.random() * 1.2 - 0.2,  
          vy: Math.random() * 1.1 + 0.6,  
          rx: Math.random() * 6 + 4,  
          ry: Math.random() * 3.2 + 2,  
          rot: Math.random() * Math.PI * 2,  
          vRot: (Math.random() - 0.5) * 0.04,  
          sway: Math.random() * Math.PI * 2,  
          color: petalColors[Math.floor(Math.random() * petalColors.length)],  
          alpha: Math.random() * 0.55 + 0.35  
        });  
      }  
  
      function spawnLantern() {  
        lanterns.push({  
          x: Math.random() * width * 0.9 + width * 0.05,  
          y: height + 30,  
          r: Math.random() * 7 + 5,  
          vy: -(Math.random() * 0.55 + 0.35),  
          sway: Math.random() * Math.PI * 2,  
          alpha: Math.random() * 0.45 + 0.25,  
          color: Math.random() < 0.65 ? '#f8d49c' : '#ffb8d6'  
        });  
      }  
  
      function spawnSparkleBurst(cx, cy, count = 20) {  
        for (let i = 0; i < count; i++) {  
          const angle = Math.random() * Math.PI * 2;  
          const speed = Math.random() * 3.4 + 0.6;  
          sparkles.push({  
            x: cx,  
            y: cy,  
            vx: Math.cos(angle) * speed,  
            vy: Math.sin(angle) * speed,  
            size: Math.random() * 2.8 + 1.1,  
            color: sparkColors[Math.floor(Math.random() * sparkColors.length)],  
            life: 1,  
            decay: Math.random() * 0.015 + 0.01,  
            gravity: 0.025  
          });  
        }  
      }  
  
      function clearTimers() {  
        timers.forEach((id) => clearTimeout(id));  
        timers = [];  
      }  
  
      function triggerReveal() {  
        if (isRevealed) return;  
        isRevealed = true;  
        revealStartTime = performance.now();  
  
        document.body.classList.add('revealed');  
        startScreen.classList.add('hidden');  
        loveTitle.classList.remove('breathing');  
  
        try {  
          if (window.Telegram && window.Telegram.WebApp && window.Telegram.WebApp.HapticFeedback) {  
            window.Telegram.WebApp.HapticFeedback.impactOccurred('medium');  
          }  
        } catch (e) {}  
  
        const cx = width / 2;  
        const cy = height / 2;  
  
        // Фаза 1 (0–1.5s): Волны света и россыпь искр/лепестков из центра  
        spawnRing(cx, cy, 0);  
        spawnRing(cx, cy, 320);  
        spawnRing(cx, cy, 680);  
        spawnSparkleBurst(cx, cy, 42);  
        for (let i = 0; i < 16; i++) spawnPetal(cx + (Math.random() - 0.5) * 60, cy + (Math.random() - 0.5) * 40);  
  
        // Фаза 3 (2–5s): Мягкие салюты-сердечки в верхней части неба  
        timers.push(setTimeout(() => spawnHeartSkyFirework(width * 0.28, height * 0.24), 2100));  
        timers.push(setTimeout(() => spawnHeartSkyFirework(width * 0.74, height * 0.22), 2900));  
        timers.push(setTimeout(() => spawnHeartSkyFirework(width * 0.5, height * 0.19), 3800));  
        timers.push(setTimeout(() => spawnHeartSkyFirework(width * 0.34, height * 0.3), 4600));  
  
        // Фаза 5: Включаем мягкое дыхание текста после завершения появления букв  
        timers.push(setTimeout(() => {  
          if (isRevealed) loveTitle.classList.add('breathing');  
        }, 7600));  
      }  
  
      function replaySequence() {  
        clearTimers();  
        isRevealed = false;  
        revealStartTime = 0;  
  
        document.body.classList.remove('revealed');  
        startScreen.classList.remove('hidden');  
        loveTitle.classList.remove('breathing');  
  
        rings.length = 0;  
        hearts.length = 0;  
        sparkles.length = 0;  
        petals.length = 0;  
        lanterns.length = 0;  
      }  
  
      function interactiveBurst(clientX, clientY, small = false) {  
        if (!isRevealed) return;  
        spawnHeartBurst(clientX, clientY, small ? 3 : 8, small ? 0.65 : 1);  
        spawnSparkleBurst(clientX, clientY, small ? 4 : 12);  
        if (!small) {  
          for (let i = 0; i < 3; i++) spawnPetal(clientX, clientY);  
        }  
      }  
  
      function handlePointerDown(e) {  
        if (!isRevealed || e.target.closest('#replayBtn')) return;  
        const p = e.touches ? e.touches[0] : e;  
        interactiveBurst(p.clientX, p.clientY, false);  
      }  
  
      function handlePointerMove(e) {  
        if (!isRevealed || e.target.closest('#replayBtn')) return;  
        const now = performance.now();  
        if (now - lastDragSpawn < 95) return;  
        if (e.type === 'mousemove' && e.buttons === 0) return;  
        lastDragSpawn = now;  
        const p = e.touches ? e.touches[0] : e;  
        interactiveBurst(p.clientX, p.clientY, true);  
      }  
  
      function animate(now) {  
        ctx.clearRect(0, 0, width, height);  
  
        const elapsed = isRevealed ? (now - revealStartTime) / 1000 : 0;  
  
        // 1. Звёзды и мягкое боке  
        for (let i = 0; i < stars.length; i++) {  
          const s = stars[i];  
          s.x += s.vx;  
          s.y += s.vy;  
          s.phase += s.speed;  
          if (s.y < -20) { s.y = height + 20; s.x = Math.random() * width; }  
          if (s.x < -20) s.x = width + 20;  
          if (s.x > width + 20) s.x = -20;  
  
          const tw = s.isBokeh ? 1 : (0.45 + 0.55 * Math.sin(s.phase));  
          ctx.save();  
          ctx.globalAlpha = s.alpha * tw;  
          ctx.fillStyle = s.color;  
          ctx.beginPath();  
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);  
          ctx.fill();  
          ctx.restore();  
        }  
  
        // Потоки частиц по фазам после нажатия  
        if (isRevealed) {  
          // Фонарики (с 2.0s)  
          if (elapsed > 1.8 && now - lastLanternSpawn > 1300) {  
            lastLanternSpawn = now;  
            if (lanterns.length < 14) spawnLantern();  
          }  
          // Лепестки сакуры (с 1.6s)  
          if (elapsed > 1.4 && now - lastPetalSpawn > 320) {  
            lastPetalSpawn = now;  
            if (petals.length < 36) spawnPetal();  
          }  
          // Параллакс-сердечки (с 3.2s)  
          if (elapsed > 3.0 && now - lastHeartSpawn > 200) {  
            lastHeartSpawn = now;  
            if (hearts.length < 75) spawnParallaxHeart();  
          }  
        }  
  
        // 2. Ударные волны света (Фаза 1)  
        for (let i = rings.length - 1; i >= 0; i--) {  
          const r = rings[i];  
          r.r += 5.5;  
          r.alpha *= 0.968;  
          if (r.alpha < 0.015 || r.r > r.maxR) {  
            rings.splice(i, 1);  
            continue;  
          }  
          ctx.save();  
          ctx.globalAlpha = r.alpha;  
          ctx.strokeStyle = '#ffd6e7';  
          ctx.lineWidth = 2;  
          ctx.shadowColor = '#ff7ab3';  
          ctx.shadowBlur = 18;  
          ctx.beginPath();  
          ctx.arc(r.x, r.y, r.r, 0, Math.PI * 2);  
          ctx.stroke();  
          ctx.restore();  
        }  
  
        // 3. Парящие фонарики / тёплые орбы  
        for (let i = lanterns.length - 1; i >= 0; i--) {  
          const l = lanterns[i];  
          l.sway += 0.02;  
          l.x += Math.sin(l.sway) * 0.35;  
          l.y += l.vy;  
          if (l.y < -30) {  
            lanterns.splice(i, 1);  
            continue;  
          }  
          ctx.save();  
          ctx.globalAlpha = l.alpha;  
          const g = ctx.createRadialGradient(l.x, l.y, 1, l.x, l.y, l.r * 2.2);  
          g.addColorStop(0, '#ffffff');  
          g.addColorStop(0.35, l.color);  
          g.addColorStop(1, 'transparent');  
          ctx.fillStyle = g;  
          ctx.beginPath();  
          ctx.arc(l.x, l.y, l.r * 2.2, 0, Math.PI * 2);  
          ctx.fill();  
          ctx.restore();  
        }  
  
        // 4. Падающие лепестки сакуры  
        for (let i = petals.length - 1; i >= 0; i--) {  
          const p = petals[i];  
          p.sway += 0.03;  
          p.x += p.vx + Math.sin(p.sway) * 0.55;  
          p.y += p.vy;  
          p.rot += p.vRot;  
          if (p.y > height + 24 || p.x > width + 30) {  
            petals.splice(i, 1);  
            continue;  
          }  
          ctx.save();  
          ctx.translate(p.x, p.y);  
          ctx.rotate(p.rot);  
          ctx.globalAlpha = p.alpha;  
          ctx.fillStyle = p.color;  
          ctx.beginPath();  
          ctx.ellipse(0, 0, p.rx, p.ry, 0, 0, Math.PI * 2);  
          ctx.fill();  
          ctx.restore();  
        }  
  
        // 5. Сердечки (параллакс + всплески)  
        for (let i = hearts.length - 1; i >= 0; i--) {  
          const h = hearts[i];  
          h.sway += 0.035;  
          h.x += h.vx + Math.sin(h.sway) * 0.35;  
          h.y += h.vy;  
          h.rot += h.vRot;  
          h.life -= h.decay;  
          if (h.life <= 0 || h.y < -50) {  
            hearts.splice(i, 1);  
            continue;  
          }  
          drawHeart(h.x, h.y, h.size, h.color, h.life, h.rot);  
        }  
  
        // 6. Искры и салюты-сердечки  
        for (let i = sparkles.length - 1; i >= 0; i--) {  
          const s = sparkles[i];  
          s.x += s.vx;  
          s.y += s.vy;  
          s.vy += s.gravity;  
          s.vx *= 0.985;  
          s.life -= s.decay;  
          if (s.life <= 0) {  
            sparkles.splice(i, 1);  
            continue;  
          }  
          ctx.save();  
          ctx.globalAlpha = Math.max(0, s.life);  
          ctx.fillStyle = s.color;  
          ctx.shadowColor = s.color;  
          ctx.shadowBlur = 10;  
          ctx.beginPath();  
          ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);  
          ctx.fill();  
          ctx.restore();  
        }  
  
        requestAnimationFrame(animate);  
      }  
  
      window.addEventListener('resize', () => {  
        resizeCanvas();  
        initStars();  
      });  
  
      openBtn.addEventListener('click', triggerReveal);  
      replayBtn.addEventListener('click', replaySequence);  
      document.addEventListener('mousedown', handlePointerDown);  
      document.addEventListener('mousemove', handlePointerMove);  
      document.addEventListener('touchstart', handlePointerDown, { passive: true });  
      document.addEventListener('touchmove', handlePointerMove, { passive: true });  
  
      resizeCanvas();  
      initStars();  
      requestAnimationFrame(animate);  
    })();  
  </script>  
</body>  
</html>  
  
