```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DW Volumetric Tetris 3D</title>
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Premium Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Plus+Jakarta+Sans:wght@300;400;600;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Plus Jakarta Sans', 'sans-serif'],
            display: ['Space Grotesk', 'sans-serif'],
            cyber: ['Orbitron', 'sans-serif'],
          },
          colors: {
            cyber: {
              bg: '#05070C',
              card: '#0C111D',
              border: '#1B2535',
              accent: '#06B6D4',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #05070C;
      color: #F3F4F6;
      font-family: 'Plus Jakarta Sans', sans-serif;
      overflow-x: hidden;
    }
    .neon-glow-cyan {
      box-shadow: 0 0 20px rgba(6, 182, 212, 0.4);
    }
    .text-glow-cyan {
      text-shadow: 0 0 10px rgba(6, 182, 212, 0.6);
    }
    .text-glow-dw {
      text-shadow: 0 0 15px rgba(236, 72, 153, 0.8);
    }
    /* Touch behaviors */
    .touch-none {
      touch-action: none;
    }
    /* Background grid animations for Live Themes */
    @keyframes pulseGrid {
      0%, 100% { opacity: 0.15; }
      50% { opacity: 0.35; }
    }
    .live-grid-anim {
      animation: pulseGrid 4s ease-in-out infinite;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between p-4 md:p-6 select-none">

  <!-- ==================== PAGE 1: LOADING PAGE ==================== -->
  <div id="loadingPage" class="fixed inset-0 bg-cyber-bg z-50 flex flex-col items-center justify-between p-8 text-center transition-all duration-1000">
    <div></div> <!-- Spacer -->
    
    <div class="flex flex-col items-center gap-6">
      <!-- Animated Wireframe Tech Logo (Divine Wisdom Symbol) -->
      <div class="relative w-28 h-28 flex items-center justify-center">
        <!-- Spinning Outer Ring -->
        <div class="absolute inset-0 border-4 border-t-cyan-500 border-r-pink-500 border-b-purple-500 border-l-transparent rounded-full animate-spin"></div>
        <!-- Inner Glow Pulsing Sphere -->
        <div class="w-16 h-16 rounded-full bg-gradient-to-br from-cyan-400 to-pink-500 flex items-center justify-center font-cyber font-black text-2xl text-cyber-bg shadow-[0_0_25px_#06b6d4] animate-pulse">
          DW
        </div>
      </div>

      <!-- High Tech Titles -->
      <div>
        <h2 class="text-xs uppercase tracking-[0.4em] text-cyan-400 font-bold font-cyber mb-1">SYSTEM COGNITION</h2>
        <h1 class="text-3xl md:text-4xl font-cyber font-black tracking-tight text-white mb-2">NEON METRIC 3D</h1>
        <div class="text-[11px] font-mono text-pink-400 tracking-wider uppercase font-bold text-glow-dw">
          POWERED BY DW (Divine Wisdom)
        </div>
      </div>

      <!-- Progressive Tech Progress Bar -->
      <div class="w-64 bg-slate-950/80 border border-cyber-border rounded-full h-3 p-0.5 overflow-hidden shadow-[0_0_15px_rgba(0,0,0,0.5)]">
        <div id="loadingProgressBar" class="h-full bg-gradient-to-r from-cyan-400 via-indigo-500 to-pink-500 rounded-full transition-all duration-300" style="width: 0%;"></div>
      </div>
      
      <!-- Real-time Loading Status -->
      <span id="loadingStatusText" class="text-[10px] font-mono text-gray-400 tracking-widest uppercase">Initializing core matrix...</span>
    </div>

    <!-- Divine Wisdom Copyright Footer -->
    <div class="text-[10px] font-mono text-slate-600 tracking-widest uppercase">
      DIVINE WISDOM QUANTUM SYSTEMS © 2026
    </div>
  </div>


  <!-- ==================== PAGE 2: HUB/MENU PAGE ==================== -->
  <div id="hubPage" class="hidden min-h-screen flex flex-col justify-between p-4 md:p-6 max-w-4xl mx-auto w-full transition-all duration-500">
    <header class="flex flex-col items-center gap-2 border-b border-cyber-border pb-6 mb-4">
      <div class="text-[10px] font-mono tracking-[0.3em] text-pink-400 uppercase font-bold text-glow-dw">POWERED BY DW (DIVINE WISDOM)</div>
      <h1 class="text-4xl md:text-5xl font-cyber font-black text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-indigo-400 to-pink-500 tracking-wider">NEON TETRIS 3D</h1>
    </header>

    <div class="space-y-6 flex-1 flex flex-col justify-center">
      
      <!-- LINE 1: PLAY SIMULATION -->
      <div class="bg-gradient-to-r from-cyan-950/20 to-slate-950 border border-cyber-border rounded-2xl p-4 flex flex-col md:flex-row items-center justify-between gap-4 hover:border-cyan-500/40 transition">
        <div>
          <h3 class="font-cyber font-bold text-lg text-cyan-400 flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 animate-pulse"></span>
            LINE 01: SIMULATION INITIATE
          </h3>
          <p class="text-xs text-gray-400">Launch standard volumetric 3D block geometry engine.</p>
        </div>
        <button id="playBtn" class="bg-gradient-to-r from-cyan-500 to-indigo-500 hover:brightness-110 active:scale-95 text-slate-950 font-cyber font-bold py-3.5 px-8 rounded-xl shadow-[0_0_15px_rgba(6,182,212,0.3)] transition text-sm">
          PLAY GAME
        </button>
      </div>

      <!-- LINE 2: HIGH SCORE MODULE -->
      <div class="bg-slate-950/60 border border-cyber-border rounded-2xl p-4 flex items-center justify-between gap-4">
        <div>
          <h3 class="font-cyber font-bold text-xs uppercase tracking-wider text-pink-400">LINE 02: HIGH SCORE ARCHIVE</h3>
          <p class="text-[11px] text-gray-400">Latest stored high metrics within local registry.</p>
        </div>
        <div class="bg-pink-950/20 border border-pink-900/50 rounded-xl px-4 py-2 text-right">
          <div class="text-[10px] text-pink-400 uppercase font-mono tracking-widest font-bold">Local Record</div>
          <div id="hubHighScore" class="text-xl font-cyber font-black text-white text-glow-dw">000000</div>
        </div>
      </div>

      <!-- LINE 3: LEVELS / DIFFICULTY SELECTION -->
      <div class="bg-slate-950/60 border border-cyber-border rounded-2xl p-4">
        <h3 class="font-cyber font-bold text-xs uppercase tracking-wider text-purple-400 mb-3">LINE 03: SIMULATION COGNITIVE SPEEDS (LEVELS)</h3>
        <div class="grid grid-cols-4 gap-2">
          <button id="levelEasy" class="py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyber-border" onclick="selectDifficulty('easy')">
            EASY
          </button>
          <button id="levelNormal" class="py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyan-500/50 bg-cyan-500/10 text-cyan-400" onclick="selectDifficulty('normal')">
            NORMAL
          </button>
          <button id="levelHard" class="py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyber-border" onclick="selectDifficulty('hard')">
            HARD
          </button>
          <button id="levelHarder" class="py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyber-border" onclick="selectDifficulty('harder')">
            HARDER
          </button>
        </div>
      </div>

      <!-- LINE 4: THEME DESIGNATORS -->
      <div class="bg-slate-950/60 border border-cyber-border rounded-2xl p-4 space-y-4">
        <div>
          <h3 class="font-cyber font-bold text-xs uppercase tracking-wider text-amber-400">LINE 04: VOLUMETRIC THEME MODULES</h3>
          <p class="text-[11px] text-gray-500">Pick live reactive ambient themes or static classical variations.</p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- LIVE THEMES -->
          <div class="space-y-2">
            <span class="text-[10px] text-indigo-400 font-cyber font-bold uppercase tracking-widest">3 Live Pulsing Themes</span>
            <div class="grid grid-cols-3 gap-1.5">
              <button id="themePlasma" class="py-2 rounded-lg text-[10px] font-bold border border-cyan-500 bg-cyan-950/20 text-cyan-400" onclick="selectTheme('plasma')">PLASMA</button>
              <button id="themeGrid" class="py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900" onclick="selectTheme('grid')">GRID</button>
              <button id="themeVolcano" class="py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900" onclick="selectTheme('volcano')">VOLCANO</button>
            </div>
          </div>

          <!-- NORMAL THEMES -->
          <div class="space-y-2">
            <span class="text-[10px] text-gray-400 font-cyber font-bold uppercase tracking-widest">3 Normal Classic Themes</span>
            <div class="grid grid-cols-3 gap-1.5">
              <button id="themeClassic" class="py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900" onclick="selectTheme('classic')">CLASSIC</button>
              <button id="themeMono" class="py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900" onclick="selectTheme('mono')">MONO</button>
              <button id="themeRoyal" class="py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900" onclick="selectTheme('royal')">ROYAL</button>
            </div>
          </div>
        </div>
      </div>

      <!-- LINE 5: HOW TO PLAY GUIDE -->
      <div id="howToPlayBtn" class="bg-slate-950/60 border border-cyber-border rounded-2xl p-4 cursor-pointer hover:border-pink-500/40 transition">
        <div class="flex items-center justify-between">
          <div>
            <h3 class="font-cyber font-bold text-xs uppercase tracking-wider text-pink-400">LINE 05: MANUAL COGNITION MODULE</h3>
            <p class="text-[11px] text-gray-400">Expand standard interactive rules, mobile swipes & key binds.</p>
          </div>
          <svg class="w-5 h-5 text-pink-400 animate-pulse" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </div>
        
        <!-- Interactive manual body -->
        <div id="manualContent" class="hidden mt-4 pt-3 border-t border-cyber-border text-xs text-gray-400 space-y-2">
          <p><strong>Mobile Swipes:</strong> Swipe left or right directly on the active grid area to slide falling volumetric blocks. Drag down directly to trigger soft/fast drop. Double-tap the canvas area to perform clockwise volumetric rotations.</p>
          <p><strong>Keyboard Play:</strong> Use arrow keys left/right to slide, Arrow Up to rotate, Arrow Down for soft-dropping, and spacebar to perform instant hard drops.</p>
          <p><strong>Hold Mechanics:</strong> Press 'C' or 'Shift' keys (or tap hold box) to preserve active blocks inside hold memory nodes.</p>
        </div>
      </div>

    </div>

    <!-- Mute & Unmute controls on Hub Page -->
    <footer class="text-center text-[10px] text-slate-600 mt-6 pt-4 border-t border-cyber-border">
      DIVINE WISDOM QUANTUM LABS • ALL MATRIX PROTOCOLS INITIATED
    </footer>
  </div>


  <!-- ==================== PAGE 3: ACTIVE GAME SIMULATION ==================== -->
  <div id="gamePage" class="hidden min-h-screen flex flex-col justify-between w-full max-w-6xl mx-auto transition-all duration-500">
    <!-- Active Game Header -->
    <header class="flex justify-between items-center border-b border-cyber-border pb-4 mb-4">
      <div class="flex items-center gap-3">
        <button id="backToHubBtn" class="py-1.5 px-3 rounded-lg bg-cyber-card border border-cyber-border hover:border-pink-500/50 hover:bg-slate-900 text-xs font-cyber font-bold text-pink-400 flex items-center gap-2">
          ← HUB
        </button>
        <span class="text-xs uppercase font-cyber tracking-widest text-cyan-400 font-bold hidden md:inline">Simulation Node active</span>
      </div>

      <div class="text-center">
        <span class="text-[9px] font-cyber tracking-wider text-pink-500 font-bold text-glow-dw block">POWERED BY DW (DIVINE WISDOM)</span>
        <h2 class="text-lg font-cyber font-black tracking-widest">3D METRIC ENGINE</h2>
      </div>

      <button id="gameMuteBtn" class="p-2 rounded-lg bg-cyber-card border border-cyber-border hover:bg-slate-900 text-gray-400 hover:text-white transition">
        <svg id="gUnmuted" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" /></svg>
        <svg id="gMuted" class="w-4 h-4 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" /></svg>
      </button>
    </header>

    <!-- Main Live Simulation Grid Area -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start flex-1 justify-center">
      
      <!-- Hold & Stats Left Panel -->
      <div class="lg:col-span-3 flex flex-col gap-4">
        <!-- Stats details -->
        <div class="bg-cyber-card border border-cyber-border p-5 rounded-2xl flex flex-col gap-4 shadow-xl relative overflow-hidden">
          <div class="absolute top-0 left-0 w-1 bg-cyan-500 h-full"></div>
          <h3 class="text-xs uppercase font-cyber font-bold text-gray-400 tracking-wider">Metrics Panel</h3>
          
          <div class="grid grid-cols-3 lg:grid-cols-1 gap-3">
            <div>
              <div class="text-[10px] uppercase text-slate-400">Grid score</div>
              <div id="gameScore" class="text-2xl font-cyber font-black text-cyan-400 text-glow-cyan">000000</div>
            </div>
            <div>
              <div class="text-[10px] uppercase text-slate-400">Swept lines</div>
              <div id="gameLines" class="text-2xl font-cyber font-black text-indigo-400">0</div>
            </div>
            <div>
              <div class="text-[10px] uppercase text-slate-400">Engine level</div>
              <div id="gameLevel" class="text-2xl font-cyber font-black text-purple-400">1</div>
            </div>
          </div>
        </div>

        <!-- Touch / Click hold container -->
        <div class="bg-cyber-card border border-cyber-border p-5 rounded-2xl flex flex-col items-center justify-center shadow-xl relative cursor-pointer hover:border-cyan-500/50 transition" id="holdBoxBtn">
          <h3 class="text-xs uppercase font-cyber font-bold text-gray-400 tracking-wider w-full text-left border-b border-cyber-border pb-2 mb-3">Hold Module</h3>
          <div class="w-24 h-24 bg-slate-950 border border-cyber-border rounded-xl flex items-center justify-center relative">
            <canvas id="holdCanvas" width="100" height="100"></canvas>
            <span class="absolute bottom-1 text-[8px] text-slate-600 font-mono">TAP TO HOLD</span>
          </div>
        </div>
      </div>

      <!-- MAIN HIGH QUALITY VOLUMETRIC CANVAS -->
      <div class="lg:col-span-6 flex flex-col items-center justify-center bg-slate-950/40 border border-cyber-border rounded-2xl p-4 shadow-2xl relative overflow-hidden">
        
        <!-- Live Theme Pulsing overlay designs -->
        <div id="plasmaGlowBackground" class="absolute inset-0 bg-cyan-950/5 pointer-events-none live-grid-anim hidden"></div>
        <div id="volcanoGlowBackground" class="absolute inset-0 bg-red-950/10 pointer-events-none live-grid-anim hidden"></div>

        <!-- Over-play/Game Over Menu overlays -->
        <div id="simOverlay" class="absolute inset-0 bg-cyber-bg/95 z-20 rounded-2xl flex flex-col items-center justify-center p-6 text-center transition-all duration-300 hidden">
          <div class="w-16 h-16 rounded-full bg-gradient-to-tr from-pink-500 to-indigo-600 flex items-center justify-center shadow-[0_0_20px_#ec4899] mb-4 animate-bounce">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
            </svg>
          </div>
          <h2 class="text-3xl font-cyber font-black text-transparent bg-clip-text bg-gradient-to-r from-pink-400 to-purple-500 mb-2">GRID LOCKED</h2>
          <p id="overlayScoreDetails" class="text-sm text-slate-400 max-w-sm mb-6">Simulation limits exceeded.</p>
          
          <button id="simRestartBtn" class="bg-gradient-to-r from-pink-500 to-indigo-500 text-white font-cyber font-bold px-8 py-3.5 rounded-xl text-sm transition transform active:scale-95 shadow-lg w-full max-w-xs">
            RE-ENGAGE MODULE
          </button>
        </div>

        <!-- 600x600 responsive dynamic game Canvas (Strict requirements) -->
        <div class="relative w-full max-w-[600px] aspect-square rounded-xl border-2 border-cyber-border shadow-[inset_0_0_30px_rgba(0,0,0,0.9)] overflow-hidden touch-none">
          <canvas id="gameCanvas" width="600" height="600" class="w-full h-full block"></canvas>
        </div>

      </div>

      <!-- Queue Preview & Quick Actions -->
      <div class="lg:col-span-3 flex flex-col gap-4">
        <!-- Next Queue piece -->
        <div class="bg-cyber-card border border-cyber-border p-5 rounded-2xl flex flex-col items-center justify-center shadow-xl">
          <h3 class="text-xs uppercase font-cyber font-bold text-gray-400 tracking-wider w-full text-left border-b border-cyber-border pb-2 mb-3">Next In Queue</h3>
          <div class="w-24 h-24 bg-slate-950 border border-cyber-border rounded-xl flex items-center justify-center">
            <canvas id="nextCanvas" width="100" height="100"></canvas>
          </div>
        </div>

        <!-- Compact responsive game controls dashboard -->
        <div class="bg-cyber-card border border-cyber-border p-4 rounded-2xl shadow-xl space-y-2">
          <h3 class="text-xs uppercase font-cyber font-bold text-gray-400 border-b border-cyber-border pb-2 mb-2">Action Binds</h3>
          
          <button id="gamePlayPauseBtn" class="w-full py-2.5 px-4 rounded-xl border border-cyan-500/40 hover:border-cyan-500/80 bg-cyan-950/10 hover:bg-cyan-950/20 text-cyan-400 font-cyber text-xs font-bold transition">
            PAUSE PROCESS
          </button>
          
          <button id="gameAbandonBtn" class="w-full py-2.5 px-4 rounded-xl border border-red-900/40 hover:border-red-950 bg-red-950/10 hover:bg-red-950/20 text-rose-400 font-cyber text-xs font-bold transition">
            ABANDON MATRIX
          </button>
        </div>
      </div>

    </main>

    <!-- Touch Fallback Overlays for Mobile Devices -->
    <section class="lg:hidden w-full max-w-md mx-auto bg-cyber-card/90 border border-cyber-border p-3 rounded-2xl mt-4 grid grid-cols-5 gap-1.5 touch-none">
      <button id="mobileLeft" class="bg-slate-900 active:bg-cyan-950/30 border border-slate-800 p-3.5 rounded-xl flex items-center justify-center">
        <svg class="w-5 h-5 text-slate-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" /></svg>
      </button>
      <button id="mobileRotate" class="bg-slate-900 active:bg-cyan-950/30 border border-slate-800 p-3.5 rounded-xl flex items-center justify-center">
        <svg class="w-5 h-5 text-slate-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 1121.21 8H17" /></svg>
      </button>
      <button id="mobileRight" class="bg-slate-900 active:bg-cyan-950/30 border border-slate-800 p-3.5 rounded-xl flex items-center justify-center">
        <svg class="w-5 h-5 text-slate-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" /></svg>
      </button>
      <button id="mobileHold" class="bg-slate-900 active:bg-cyan-950/30 border border-slate-800 p-3.5 rounded-xl text-[10px] font-cyber text-slate-300 font-bold">
        HOLD
      </button>
      <button id="mobileDrop" class="bg-gradient-to-r from-pink-600 to-indigo-600 p-3.5 rounded-xl text-white font-cyber font-extrabold text-[10px] tracking-wider">
        DROP
      </button>
    </section>

    <!-- Active game page copyright -->
    <footer class="text-[9px] text-slate-600 text-center mt-4">
      POWERED BY DIVINE WISDOM (DW) • ADAPTIVE 3D RENDER MATRIX 2026
    </footer>
  </div>

  
  <!-- ==================== CORE SCRIPT LOGIC ==================== -->
  <script>
    // --- AUDIO SYSTEM SYNTHESIS ---
    let soundMuted = false;
    const playSound = (type) => {
      if (soundMuted) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);
        const now = ctx.currentTime;

        if (type === 'rotate') {
          osc.frequency.setValueAtTime(400, now);
          osc.frequency.exponentialRampToValueAtTime(800, now + 0.08);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.linearRampToValueAtTime(0.01, now + 0.08);
          osc.start(now);
          osc.stop(now + 0.08);
        } else if (type === 'move') {
          osc.frequency.setValueAtTime(140, now);
          osc.frequency.setValueAtTime(200, now + 0.04);
          gain.gain.setValueAtTime(0.04, now);
          gain.gain.linearRampToValueAtTime(0.01, now + 0.05);
          osc.start(now);
          osc.stop(now + 0.05);
        } else if (type === 'clear') {
          // Clear scale chords
          const chord = [523.25, 587.33, 659.25, 783.99]; // Uplifting notes
          chord.forEach((freq, i) => {
            const o = ctx.createOscillator();
            const g = ctx.createGain();
            o.connect(g);
            g.connect(ctx.destination);
            o.frequency.setValueAtTime(freq, now + i * 0.06);
            g.gain.setValueAtTime(0.08, now + i * 0.06);
            g.gain.linearRampToValueAtTime(0.01, now + i * 0.06 + 0.25);
            o.start(now + i * 0.06);
            o.stop(now + i * 0.06 + 0.25);
          });
        } else if (type === 'gameover') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(280, now);
          osc.frequency.linearRampToValueAtTime(60, now + 0.4);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.linearRampToValueAtTime(0.01, now + 0.4);
          osc.start(now);
          osc.stop(now + 0.4);
        } else if (type === 'drop') {
          osc.frequency.setValueAtTime(110, now);
          osc.frequency.exponentialRampToValueAtTime(35, now + 0.1);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.linearRampToValueAtTime(0.01, now + 0.1);
          osc.start(now);
          osc.stop(now + 0.1);
        } else if (type === 'tick') {
          // Subtle click sound for UI
          osc.frequency.setValueAtTime(600, now);
          gain.gain.setValueAtTime(0.03, now);
          gain.gain.linearRampToValueAtTime(0.01, now + 0.02);
          osc.start(now);
          osc.stop(now + 0.02);
        }
      } catch (err) {
        console.warn("Synth Audio context initialization error:", err);
      }
    };

    // --- GAME CONSTANTS ---
    const ROWS = 20;
    const COLS = 20;
    const CANVAS_SIZE = 600;
    const BLOCK_SIZE = CANVAS_SIZE / COLS;

    // Preset Speed configurations for Level/Difficulty modes
    let difficulty = 'normal';
    const SPEED_PRESETS = {
      easy: 1500,
      normal: 900,
      hard: 450,
      harder: 220
    };

    // Active Theme Mode
    let activeTheme = 'plasma';

    // Volumetric 3D Theme Colors Configuration
    const THEMES = {
      plasma: {
        I: { base: '#06B6D4', light: '#67E8F9', dark: '#0891B2', glow: 'rgba(6, 182, 212, 0.4)' },
        O: { base: '#EC4899', light: '#F472B6', dark: '#DB2777', glow: 'rgba(236, 72, 153, 0.4)' },
        T: { base: '#8B5CF6', light: '#A78BFA', dark: '#7C3AED', glow: 'rgba(139, 92, 246, 0.4)' },
        S: { base: '#10B981', light: '#34D399', dark: '#059669', glow: 'rgba(16, 185, 129, 0.4)' },
        Z: { base: '#EF4444', light: '#F87171', dark: '#DC2626', glow: 'rgba(239, 68, 68, 0.4)' },
        J: { base: '#3B82F6', light: '#60A5FA', dark: '#2563EB', glow: 'rgba(59, 130, 246, 0.4)' },
        L: { base: '#F59E0B', light: '#FBBF24', dark: '#D97706', glow: 'rgba(245, 158, 11, 0.4)' },
        gridLine: '#1B2535',
        background: '#090D16'
      },
      grid: {
        I: { base: '#00FFCC', light: '#66FFE0', dark: '#00B38F', glow: 'rgba(0, 255, 204, 0.3)' },
        O: { base: '#39FF14', light: '#85FF6E', dark: '#24B30D', glow: 'rgba(57, 255, 20, 0.3)' },
        T: { base: '#FF073A', light: '#FF6685', dark: '#B30528', glow: 'rgba(255, 7, 58, 0.3)' },
        S: { base: '#1F51FF', light: '#7091FF', dark: '#0026B3', glow: 'rgba(31, 81, 255, 0.3)' },
        Z: { base: '#E0115F', light: '#FF6B9E', dark: '#9E0B42', glow: 'rgba(224, 17, 95, 0.3)' },
        J: { base: '#FFFF00', light: '#FFFF99', dark: '#B3B300', glow: 'rgba(255, 255, 0, 0.3)' },
        L: { base: '#9400D3', light: '#D870F3', dark: '#5B0082', glow: 'rgba(148, 0, 211, 0.3)' },
        gridLine: '#0B3B30',
        background: '#020D0A'
      },
      volcano: {
        I: { base: '#FF5722', light: '#FF8A65', dark: '#D84315', glow: 'rgba(255, 87, 34, 0.4)' },
        O: { base: '#FF9800', light: '#FFB74D', dark: '#EF6C00', glow: 'rgba(255, 152, 0, 0.4)' },
        T: { base: '#795548', light: '#A1887F', dark: '#4E342E', glow: 'rgba(121, 85, 72, 0.4)' },
        S: { base: '#FFC107', light: '#FFE082', dark: '#FF8F00', glow: 'rgba(255, 193, 7, 0.4)' },
        Z: { base: '#E91E63', light: '#F06292', dark: '#C2185B', glow: 'rgba(233, 30, 99, 0.4)' },
        J: { base: '#FF3333', light: '#FF6666', dark: '#990000', glow: 'rgba(255, 51, 51, 0.4)' },
        L: { base: '#FF7700', light: '#FFAA44', dark: '#BB4400', glow: 'rgba(255, 119, 0, 0.4)' },
        gridLine: '#331100',
        background: '#0F0400'
      },
      classic: {
        I: { base: '#00F0F0', light: '#80FFFF', dark: '#00A0A0', glow: 'rgba(0,0,0,0)' },
        O: { base: '#F0F000', light: '#FFFF80', dark: '#A0A000', glow: 'rgba(0,0,0,0)' },
        T: { base: '#A000F0', light: '#E080FF', dark: '#6000A0', glow: 'rgba(0,0,0,0)' },
        S: { base: '#00F000', light: '#80FF80', dark: '#00A000', glow: 'rgba(0,0,0,0)' },
        Z: { base: '#F00000', light: '#FF8080', dark: '#A00000', glow: 'rgba(0,0,0,0)' },
        J: { base: '#0000F0', light: '#8080FF', dark: '#0000A0', glow: 'rgba(0,0,0,0)' },
        L: { base: '#F0A000', light: '#FFD080', dark: '#A06000', glow: 'rgba(0,0,0,0)' },
        gridLine: '#222222',
        background: '#111111'
      },
      mono: {
        I: { base: '#FFFFFF', light: '#FFFFFF', dark: '#CCCCCC', glow: 'rgba(255,255,255,0.1)' },
        O: { base: '#E0E0E0', light: '#FFFFFF', dark: '#A0A000', glow: 'rgba(255,255,255,0.1)' },
        T: { base: '#CCCCCC', light: '#FFFFFF', dark: '#999999', glow: 'rgba(255,255,255,0.1)' },
        S: { base: '#B8B8B8', light: '#CCCCCC', dark: '#808080', glow: 'rgba(255,255,255,0.1)' },
        Z: { base: '#999999', light: '#CCCCCC', dark: '#666666', glow: 'rgba(255,255,255,0.1)' },
        J: { base: '#808080', light: '#999999', dark: '#4D4D4D', glow: 'rgba(255,255,255,0.1)' },
        L: { base: '#555555', light: '#808080', dark: '#222222', glow: 'rgba(255,255,255,0.1)' },
        gridLine: '#333333',
        background: '#080808'
      },
      royal: {
        I: { base: '#DA70D6', light: '#EE82EE', dark: '#BA55D3', glow: 'rgba(218,112,214,0.3)' },
        O: { base: '#BA55D3', light: '#DA70D6', dark: '#8A2BE2', glow: 'rgba(186,85,211,0.3)' },
        T: { base: '#8A2BE2', light: '#9370DB', dark: '#4B0082', glow: 'rgba(138,43,226,0.3)' },
        S: { base: '#7B68EE', light: '#8F7EFF', dark: '#483D8B', glow: 'rgba(123,104,238,0.3)' },
        Z: { base: '#483D8B', light: '#7B68EE', dark: '#191970', glow: 'rgba(72,61,139,0.3)' },
        J: { base: '#9370DB', light: '#BA55D3', dark: '#5B0082', glow: 'rgba(147,112,219,0.3)' },
        L: { base: '#4169E1', light: '#6495ED', dark: '#00008B', glow: 'rgba(65,105,225,0.3)' },
        gridLine: '#26143A',
        background: '#0D0516'
      }
    };

    const TETROMINO_SHAPES = {
      I: [[0,0,0,0],[1,1,1,1],[0,0,0,0],[0,0,0,0]],
      O: [[1,1],[1,1]],
      T: [[0,1,0],[1,1,1],[0,0,0]],
      S: [[0,1,1],[1,1,0],[0,0,0]],
      Z: [[1,1,0],[0,1,1],[0,0,0]],
      J: [[1,0,0],[1,1,1],[0,0,0]],
      L: [[0,0,1],[1,1,1],[0,0,0]]
    };

    // --- GAME PROCESS STATE VARIABLES ---
    let arena = Array.from({ length: ROWS }, () => Array(COLS).fill(0));
    let currentPiece = null;
    let nextPiece = null;
    let holdPiece = null;
    let canHold = true;

    let score = 0;
    let lines = 0;
    let level = 1;
    let dropCounter = 0;
    let dropInterval = 900;
    let lastTime = 0;
    let isPlaying = false;
    let highScore = 0;

    // --- DOM ELEMENTS REFERENCE ---
    const loadingPage = document.getElementById('loadingPage');
    const hubPage = document.getElementById('hubPage');
    const gamePage = document.getElementById('gamePage');

    const gameCanvas = document.getElementById('gameCanvas');
    const gctx = gameCanvas.getContext('2d');
    const nextCanvas = document.getElementById('nextCanvas');
    const nctx = nextCanvas.getContext('2d');
    const holdCanvas = document.getElementById('holdCanvas');
    const hctx = holdCanvas.getContext('2d');

    // --- BOOT LOADER PAGE SEQUENCING (9 SECONDS BOOT) ---
    const loadingProgressBar = document.getElementById('loadingProgressBar');
    const loadingStatusText = document.getElementById('loadingStatusText');
    const startBootProcess = () => {
      let currentProgress = 0;
      const progressSteps = [
        { threshold: 15, text: "INITIALIZING MATRIX CORE..." },
        { threshold: 30, text: "LINKING GEOMETRIC ENGRAVINGS..." },
        { threshold: 50, text: "POWERING BY DIVINE WISDOM (DW)..." },
        { threshold: 70, text: "ESTABLISHING INTERACTIVE CANVAS RECOGNITION..." },
        { threshold: 85, text: "RENDERING 3D VOLUMETRIC GRADIENTS..." },
        { threshold: 100, text: "MATRIX COGNITION SYNCHRONIZED!" }
      ];

      const intervalSpeed = 90; // Approx 100 steps * 90ms = 9 seconds
      const loadingInterval = setInterval(() => {
        currentProgress += 1;
        loadingProgressBar.style.width = `${currentProgress}%`;

        // Update tech messages
        const step = progressSteps.find(s => currentProgress <= s.threshold);
        if (step) {
          loadingStatusText.innerText = step.text;
        }

        if (currentProgress >= 100) {
          clearInterval(loadingInterval);
          setTimeout(() => {
            // Fade Loading, Display Hub page
            loadingPage.classList.add('opacity-0');
            setTimeout(() => {
              loadingPage.classList.add('hidden');
              hubPage.classList.remove('hidden');
              hubPage.classList.add('opacity-100');
              playSound('clear');
            }, 1000);
          }, 300);
        }
      }, intervalSpeed);
    };


    // --- DYNAMIC INTERACTIVE SWIPE ENGINE DIRECT ON BOARD ---
    let touchStartX = 0;
    let touchStartY = 0;
    let touchLastX = 0;
    let touchLastY = 0;
    let lastTapTime = 0;
    const SWIPE_X_THRESHOLD = 22; // Movement threshold for sliding
    const SWIPE_Y_THRESHOLD = 25; // Drag down threshold for dropping

    gameCanvas.addEventListener('touchstart', (e) => {
      if (!isPlaying) return;
      const touch = e.touches[0];
      touchStartX = touch.clientX;
      touchStartY = touch.clientY;
      touchLastX = touch.clientX;
      touchLastY = touch.clientY;

      // Handle Double Tap rotation trigger
      const now = Date.now();
      if (now - lastTapTime < 280) {
        playerRotate();
      }
      lastTapTime = now;
      e.preventDefault();
    }, { passive: false });

    gameCanvas.addEventListener('touchmove', (e) => {
      if (!isPlaying || !currentPiece) return;
      const touch = e.touches[0];
      const deltaX = touch.clientX - touchLastX;
      const deltaY = touch.clientY - touchLastY;

      // Horizontal swipe to shift positions
      if (Math.abs(deltaX) >= SWIPE_X_THRESHOLD) {
        const direction = deltaX > 0 ? 1 : -1;
        playerMove(direction);
        touchLastX = touch.clientX;
      }

      // Vertical drag down to soft drop
      if (deltaY >= SWIPE_Y_THRESHOLD) {
        playerDrop();
        touchLastY = touch.clientY;
      }
      e.preventDefault();
    }, { passive: false });


    // --- THEME SELECTOR ENGINE ---
    window.selectTheme = (themeName) => {
      activeTheme = themeName;
      playSound('tick');

      // Reset selection classes across buttons
      const buttons = ["themePlasma", "themeGrid", "themeVolcano", "themeClassic", "themeMono", "themeRoyal"];
      buttons.forEach(bId => {
        const btn = document.getElementById(bId);
        btn.className = "py-2 rounded-lg text-[10px] font-bold border border-cyber-border bg-slate-900 text-gray-400";
      });

      // Highlight active button
      const activeBtnId = "theme" + themeName.charAt(0).toUpperCase() + themeName.slice(1);
      const activeBtn = document.getElementById(activeBtnId);
      if (activeBtn) {
        activeBtn.className = "py-2 rounded-lg text-[10px] font-bold border border-cyan-500 bg-cyan-950/20 text-cyan-400 shadow-[0_0_8px_rgba(6,182,212,0.3)]";
      }

      // Live animated background adjustments
      document.getElementById('plasmaGlowBackground').classList.add('hidden');
      document.getElementById('volcanoGlowBackground').classList.add('hidden');

      if (themeName === 'plasma') {
        document.getElementById('plasmaGlowBackground').classList.remove('hidden');
      } else if (themeName === 'volcano') {
        document.getElementById('volcanoGlowBackground').classList.remove('hidden');
      }

      // Redraw graphics on canvas immediately
      draw();
    };


    // --- DIFFICULTY SELECTOR SETTING ---
    window.selectDifficulty = (mode) => {
      difficulty = mode;
      playSound('tick');

      const levelButtons = ["levelEasy", "levelNormal", "levelHard", "levelHarder"];
      levelButtons.forEach(btnId => {
        const btn = document.getElementById(btnId);
        btn.className = "py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyber-border bg-transparent text-gray-400 hover:text-white";
      });

      const activeId = "level" + mode.charAt(0).toUpperCase() + mode.slice(1);
      const activeBtn = document.getElementById(activeId);
      if (activeBtn) {
        activeBtn.className = "py-2.5 px-2 rounded-xl text-xs font-cyber font-bold transition border border-cyan-500/50 bg-cyan-500/10 text-cyan-400 shadow-[0_0_8px_rgba(6,182,212,0.2)]";
      }
    };


    // --- HIGHLY PRECISE VOLUMETRIC 3D BEVEL SHADER ---
    function drawVolumetricBlock(ctx, x, y, size, type, isShadow = false) {
      const activeColors = THEMES[activeTheme];
      const colorSet = activeColors[type];
      if (!colorSet) return;

      if (isShadow) {
        // Transparent outline shadow style
        ctx.strokeStyle = colorSet.base;
        ctx.lineWidth = 1.5;
        ctx.strokeRect(x + 2, y + 2, size - 4, size - 4);
        ctx.fillStyle = 'rgba(0,0,0,0.4)';
        ctx.fillRect(x + 2, y + 2, size - 4, size - 4);
        return;
      }

      ctx.save();
      
      // Draw outer glowing shadows if supported by current theme
      if (activeColors.glow !== 'rgba(0,0,0,0)') {
        ctx.shadowColor = colorSet.glow;
        ctx.shadowBlur = 8;
      }

      // Base Face gradient filling
      const baseGrad = ctx.createLinearGradient(x, y, x + size, y + size);
      baseGrad.addColorStop(0, colorSet.light);
      baseGrad.addColorStop(0.5, colorSet.base);
      baseGrad.addColorStop(1, colorSet.dark);
      ctx.fillStyle = baseGrad;
      ctx.fillRect(x, y, size, size);

      ctx.shadowBlur = 0;

      // TOP BRIGHT BEVEL
      ctx.fillStyle = 'rgba(255, 255, 255, 0.45)';
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x + size, y);
      ctx.lineTo(x + size - 4, y + 4);
      ctx.lineTo(x + 4, y + 4);
      ctx.closePath();
      ctx.fill();

      // LEFT MEDIUM BEVEL
      ctx.fillStyle = 'rgba(255, 255, 255, 0.2)';
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(x + 4, y + 4);
      ctx.lineTo(x + 4, y + size - 4);
      ctx.lineTo(x, y + size);
      ctx.closePath();
      ctx.fill();

      // BOTTOM DARK SHADOW BEVEL
      ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
      ctx.beginPath();
      ctx.moveTo(x, y + size);
      ctx.lineTo(x + 4, y + size - 4);
      ctx.lineTo(x + size - 4, y + size - 4);
      ctx.lineTo(x + size, y + size);
      ctx.closePath();
      ctx.fill();

      // RIGHT SOFT SHADOW BEVEL
      ctx.fillStyle = 'rgba(0, 0, 0, 0.2)';
      ctx.beginPath();
      ctx.moveTo(x + size, y);
      ctx.lineTo(x + size - 4, y + 4);
      ctx.lineTo(x + size - 4, y + size - 4);
      ctx.lineTo(x + size, y + size);
      ctx.closePath();
      ctx.fill();

      // Inner architectural outline frame
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.15)';
      ctx.lineWidth = 1;
      ctx.strokeRect(x + 4, y + 4, size - 8, size - 8);

      ctx.restore();
    }


    // --- GAME ENGINE ARCHITECTURE RENDERERS ---
    function getRandomPiece() {
      const keys = Object.keys(TETROMINO_SHAPES);
      const key = keys[Math.floor(Math.random() * keys.length)];
      return {
        matrix: TETROMINO_SHAPES[key],
        type: key,
        x: Math.floor(COLS / 2) - Math.floor(TETROMINO_SHAPES[key][0].length / 2),
        y: 0
      };
    }

    function drawGridLines() {
      const activeColors = THEMES[activeTheme];
      gctx.strokeStyle = activeColors.gridLine;
      gctx.lineWidth = 1;

      for (let r = 0; r <= ROWS; r++) {
        gctx.beginPath();
        gctx.moveTo(0, r * BLOCK_SIZE);
        gctx.lineTo(CANVAS_SIZE, r * BLOCK_SIZE);
        gctx.stroke();
      }
      for (let c = 0; c <= COLS; c++) {
        gctx.beginPath();
        gctx.moveTo(c * BLOCK_SIZE, 0);
        gctx.lineTo(c * BLOCK_SIZE, CANVAS_SIZE);
        gctx.stroke();
      }
    }

    function getGhostY() {
      if (!currentPiece) return 0;
      let ghost = { ...currentPiece };
      while (!collide(arena, ghost)) {
        ghost.y++;
      }
      return ghost.y - 1;
    }

    function draw() {
      const activeColors = THEMES[activeTheme];
      gctx.fillStyle = activeColors.background;
      gctx.fillRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);

      drawGridLines();

      // Draw active locks inside the Arena
      for (let r = 0; r < ROWS; r++) {
        for (let c = 0; c < COLS; c++) {
          if (arena[r][c] !== 0) {
            drawVolumetricBlock(gctx, c * BLOCK_SIZE, r * BLOCK_SIZE, BLOCK_SIZE, arena[r][c]);
          }
        }
      }

      // Draw Shadow placement tracker
      if (currentPiece) {
        const ghostY = getGhostY();
        currentPiece.matrix.forEach((row, r) => {
          row.forEach((value, c) => {
            if (value !== 0) {
              drawVolumetricBlock(gctx, (c + currentPiece.x) * BLOCK_SIZE, (r + ghostY) * BLOCK_SIZE, BLOCK_SIZE, currentPiece.type, true);
            }
          });
        });
      }

      // Draw active falling node
      if (currentPiece) {
        currentPiece.matrix.forEach((row, r) => {
          row.forEach((value, c) => {
            if (value !== 0) {
              drawVolumetricBlock(gctx, (c + currentPiece.x) * BLOCK_SIZE, (r + currentPiece.y) * BLOCK_SIZE, BLOCK_SIZE, currentPiece.type);
            }
          });
        });
      }
    }

    function drawPreviewCanvas(canvas, ctx, pieceType) {
      ctx.fillStyle = THEMES[activeTheme].background;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      if (!pieceType) return;

      const matrix = TETROMINO_SHAPES[pieceType];
      const cellSize = 16;
      const xOffset = (canvas.width - matrix[0].length * cellSize) / 2;
      const yOffset = (canvas.height - matrix.length * cellSize) / 2;

      matrix.forEach((row, r) => {
        row.forEach((value, c) => {
          if (value !== 0) {
            drawVolumetricBlock(ctx, xOffset + c * cellSize, yOffset + r * cellSize, cellSize, pieceType);
          }
        });
      });
    }

    function updatePreviews() {
      drawPreviewCanvas(nextCanvas, nctx, nextPiece ? nextPiece.type : null);
      drawPreviewCanvas(holdCanvas, hctx, holdPiece ? holdPiece : null);
    }


    // --- MATRIX INTERACTION CONTROLLERS ---
    function collide(arena, piece) {
      const [m, o] = [piece.matrix, { x: piece.x, y: piece.y }];
      for (let r = 0; r < m.length; ++r) {
        for (let c = 0; c < m[r].length; ++c) {
          if (m[r][c] !== 0 && (arena[r + o.y] && arena[r + o.y][c + o.x]) !== 0) {
            return true;
          }
        }
      }
      return false;
    }

    function rotate(matrix, dir) {
      for (let y = 0; y < matrix.length; ++y) {
        for (let x = 0; x < y; ++x) {
          [
            matrix[x][y],
            matrix[y][x]
          ] = [
            matrix[y][x],
            matrix[x][y]
          ];
        }
      }
      if (dir > 0) {
        matrix.forEach(row => row.reverse());
      } else {
        matrix.reverse();
      }
    }

    function playerRotate() {
      if (!isPlaying) return;
      const pos = currentPiece.x;
      let offset = 1;
      rotate(currentPiece.matrix, 1);
      while (collide(arena, currentPiece)) {
        currentPiece.x += offset;
        offset = -(offset + (offset > 0 ? 1 : -1));
        if (offset > currentPiece.matrix[0].length) {
          rotate(currentPiece.matrix, -1);
          currentPiece.x = pos;
          return;
        }
      }
      playSound('rotate');
    }

    function playerMove(dir) {
      if (!isPlaying) return;
      currentPiece.x += dir;
      if (collide(arena, currentPiece)) {
        currentPiece.x -= dir;
      } else {
        playSound('move');
      }
    }

    function playerDrop() {
      if (!isPlaying) return;
      currentPiece.y++;
      if (collide(arena, currentPiece)) {
        currentPiece.y--;
        merge(arena, currentPiece);
        playerReset();
        arenaSweep();
      }
      dropCounter = 0;
    }

    function playerHardDrop() {
      if (!isPlaying) return;
      const prevY = currentPiece.y;
      while (!collide(arena, currentPiece)) {
        currentPiece.y++;
      }
      currentPiece.y--;
      if (currentPiece.y !== prevY) {
        playSound('drop');
      }
      merge(arena, currentPiece);
      playerReset();
      arenaSweep();
      dropCounter = 0;
    }

    function playerHold() {
      if (!isPlaying || !canHold) return;
      if (holdPiece === null) {
        holdPiece = currentPiece.type;
        currentPiece = nextPiece;
        nextPiece = getRandomPiece();
      } else {
        const temp = holdPiece;
        holdPiece = currentPiece.type;
        currentPiece = {
          matrix: TETROMINO_SHAPES[temp],
          type: temp,
          x: Math.floor(COLS / 2) - Math.floor(TETROMINO_SHAPES[temp][0].length / 2),
          y: 0
        };
      }
      canHold = false;
      playSound('rotate');
      updatePreviews();
    }

    function playerReset() {
      currentPiece = nextPiece;
      nextPiece = getRandomPiece();
      canHold = true;
      if (collide(arena, currentPiece)) {
        gameOver();
      }
      updatePreviews();
    }

    function merge(arena, piece) {
      piece.matrix.forEach((row, r) => {
        row.forEach((value, c) => {
          if (value !== 0) {
            arena[r + piece.y][c + piece.x] = piece.type;
          }
        });
      });
    }

    function arenaSweep() {
      let scoreMultiplier = 1;
      let linesLocal = 0;

      outer: for (let r = arena.length - 1; r >= 0; --r) {
        for (let c = 0; c < arena[r].length; ++c) {
          if (arena[r][c] === 0) {
            continue outer;
          }
        }
        const row = arena.splice(r, 1)[0].fill(0);
        arena.unshift(row);
        ++r;

        linesLocal++;
        score += scoreMultiplier * 100;
        scoreMultiplier *= 2;
      }

      if (linesLocal > 0) {
        lines += linesLocal;
        level = Math.floor(lines / 10) + 1;
        
        // Dynamic speed configuration depending on level and base difficulties
        const basePreset = SPEED_PRESETS[difficulty];
        dropInterval = Math.max(70, basePreset - (level - 1) * 80);
        
        playSound('clear');
        updateScoreDisplays();
      }
    }

    function updateScoreDisplays() {
      document.getElementById('gameScore').innerText = String(score).padStart(6, '0');
      document.getElementById('gameLines').innerText = lines;
      document.getElementById('gameLevel').innerText = level;
    }


    // --- GAME STATE ACTIONS ---
    function gameOver() {
      isPlaying = false;
      playSound('gameover');

      // Update High Scores persisted details
      if (score > highScore) {
        highScore = score;
        localStorage.setItem('dw_tetris_highscore', highScore);
        document.getElementById('hubHighScore').innerText = String(highScore).padStart(6, '0');
      }

      document.getElementById('overlayScoreDetails').innerHTML = `Matrix lock. Score achieved: <span class="text-cyan-400 font-bold font-cyber">${score}</span>`;
      document.getElementById('simOverlay').classList.remove('hidden');
    }

    function startActiveSimulation() {
      hubPage.classList.add('hidden');
      gamePage.classList.remove('hidden');
      document.getElementById('simOverlay').classList.add('hidden');

      arena.forEach(row => row.fill(0));
      score = 0;
      lines = 0;
      level = 1;
      dropInterval = SPEED_PRESETS[difficulty];
      holdPiece = null;
      canHold = true;
      isPlaying = true;

      updateScoreDisplays();
      currentPiece = getRandomPiece();
      nextPiece = getRandomPiece();
      updatePreviews();

      lastTime = 0;
      requestAnimationFrame(gameLoop);
    }

    function gameLoop(time = 0) {
      if (!isPlaying) return;

      const deltaTime = time - lastTime;
      lastTime = time;

      dropCounter += deltaTime;
      if (dropCounter > dropInterval) {
        playerDrop();
      }

      draw();
      requestAnimationFrame(gameLoop);
    }


    // --- GLOBAL ACTIONS REGISTER ---
    // Load local records on launch
    const savedHighScore = localStorage.getItem('dw_tetris_highscore');
    if (savedHighScore) {
      highScore = parseInt(savedHighScore, 10);
      document.getElementById('hubHighScore').innerText = String(highScore).padStart(6, '0');
    }

    // Toggle Manual expander
    document.getElementById('howToPlayBtn').addEventListener('click', () => {
      const manual = document.getElementById('manualContent');
      manual.classList.toggle('hidden');
      playSound('tick');
    });

    // Toggle Mute bindings
    const handleMuteToggle = () => {
      soundMuted = !soundMuted;
      const unmutedG = document.getElementById('gUnmuted');
      const mutedG = document.getElementById('gMuted');
      if (soundMuted) {
        unmutedG.classList.add('hidden');
        mutedG.classList.remove('hidden');
      } else {
        unmutedG.classList.remove('hidden');
        mutedG.classList.add('hidden');
      }
    };
    document.getElementById('gameMuteBtn').addEventListener('click', handleMuteToggle);

    // Navigation binds
    document.getElementById('playBtn').addEventListener('click', startActiveSimulation);
    document.getElementById('simRestartBtn').addEventListener('click', startActiveSimulation);
    
    document.getElementById('backToHubBtn').addEventListener('click', () => {
      isPlaying = false;
      gamePage.classList.add('hidden');
      hubPage.classList.remove('hidden');
      playSound('tick');
    });

    document.getElementById('gameAbandonBtn').addEventListener('click', () => {
      isPlaying = false;
      gamePage.classList.add('hidden');
      hubPage.classList.remove('hidden');
      playSound('tick');
    });

    let isPaused = false;
    document.getElementById('gamePlayPauseBtn').addEventListener('click', () => {
      isPaused = !isPaused;
      const btn = document.getElementById('gamePlayPauseBtn');
      if (isPaused) {
        isPlaying = false;
        btn.innerText = "RESUME PROCESS";
        btn.className = "w-full py-2.5 px-4 rounded-xl border border-pink-500/40 hover:border-pink-500 bg-pink-950/10 text-pink-400 font-cyber text-xs font-bold transition";
      } else {
        isPlaying = true;
        btn.innerText = "PAUSE PROCESS";
        btn.className = "w-full py-2.5 px-4 rounded-xl border border-cyan-500/40 hover:border-cyan-500 bg-cyan-950/10 text-cyan-400 font-cyber text-xs font-bold transition";
        lastTime = performance.now();
        requestAnimationFrame(gameLoop);
      }
      playSound('tick');
    });

    // --- KEY LISTENERS BINDINGS ---
    document.addEventListener('keydown', event => {
      if (!isPlaying) return;

      switch(event.keyCode) {
        case 37: // LEFT
          playerMove(-1);
          break;
        case 39: // RIGHT
          playerMove(1);
          break;
        case 40: // DOWN (soft drop)
          playerDrop();
          break;
        case 38: // UP (rotate)
          playerRotate();
          break;
        case 32: // SPACE (hard drop)
          playerHardDrop();
          break;
        case 67: // C
        case 16: // Shift
          playerHold();
          break;
      }
    });

    // --- BUTTON BINDING HOOKS ---
    document.getElementById('mobileLeft').addEventListener('pointerdown', (e) => { e.preventDefault(); playerMove(-1); });
    document.getElementById('mobileRight').addEventListener('pointerdown', (e) => { e.preventDefault(); playerMove(1); });
    document.getElementById('mobileRotate').addEventListener('pointerdown', (e) => { e.preventDefault(); playerRotate(); });
    document.getElementById('mobileHold').addEventListener('pointerdown', (e) => { e.preventDefault(); playerHold(); });
    document.getElementById('mobileDrop').addEventListener('pointerdown', (e) => { e.preventDefault(); playerHardDrop(); });
    document.getElementById('holdBoxBtn').addEventListener('pointerdown', (e) => { e.preventDefault(); playerHold(); });

    // Trigger loading cycle animation right on start
    window.onload = () => {
      startBootProcess();
    };
  </script>
</body>
</html>

```
