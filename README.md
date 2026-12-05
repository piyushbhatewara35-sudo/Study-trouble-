<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Hyper Blitz, Udaan Chaos, Code Yoddha &amp; Live AI Arcade</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&family=JetBrains+Mono:wght@500;700&display=swap');
html, body {
margin: 0;
padding: 0;
width: 100%;
height: 100%;
overflow: hidden;
font-family: 'Inter', system-ui, -apple-system, sans-serif;
background: #0f172a;
user-select: none;
-webkit-user-select: none;
touch-action: manipulation;
}
.font-mono-code {
font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
}
#game-container {
position: relative;
width: 100%;
height: 100%;
display: flex;
flex-direction: column;
}
#canvas-wrap {
position: relative;
flex: 1 1 auto;
min-height: 165px;
width: 100%;
overflow: hidden;
}
canvas {
display: block;
width: 100%;
height: 100%;
}
.glass-panel {
background: rgba(15, 23, 42, 0.86);
backdrop-filter: blur(10px);
-webkit-backdrop-filter: blur(10px);
border: 1px solid rgba(255, 255, 255, 0.14);
}
@keyframes pulseBanner {
0%, 100% { transform: translate(-50%, 0) scale(1); }
50% { transform: translate(-50%, 0) scale(1.06); }
}
.chaos-pulse {
animation: pulseBanner 0.6s ease-in-out infinite;
}
</style>
</head>
<body class="text-white">
<div id="game-container">
<!-- Top HUD -->
<div id="hud" class="pointer-events-none absolute top-0 left-0 right-0 z-20 flex flex-wrap items-center justify-between gap-2 p-3 sm:p-4">
<div class="pointer-events-auto flex items-center gap-2 sm:gap-3">
<div class="glass-panel rounded-xl px-3 py-1.5 flex items-center gap-3 shadow-lg">
<div>
<div class="text-[10px] uppercase tracking-wider text-sky-300 font-semibold">Score</div>
<div id="score-val" class="text-lg sm:text-xl font-black tabular-nums leading-tight">0</div>
</div>
<div class="h-6 w-px bg-white/15"></div>
<div>
<div class="text-[10px] uppercase tracking-wider text-amber-300 font-semibold">Best</div>
<div id="best-val" class="text-sm sm:text-base font-bold tabular-nums leading-tight text-amber-200">0</div>
</div>
<div id="combo-badge" class="hidden rounded-lg bg-gradient-to-r from-fuchsia-500 to-amber-500 px-2 py-0.5 text-xs font-black shadow">
x2
</div>
</div>
<div id="hp-wrap" class="glass-panel rounded-xl px-3 py-1.5 flex items-center gap-2 shadow-lg">
<span class="text-xs font-semibold text-rose-300">HP</span>
<div id="hp-hearts" class="flex items-center gap-1 text-sm sm:text-base">❤️❤️❤️</div>
</div>
<div id="wave-pill" class="hidden glass-panel rounded-xl px-3 py-1.5 text-xs sm:text-sm font-black text-amber-300 shadow-lg">
⚔️ Wave 1/6
</div>
</div>
<div class="pointer-events-auto flex items-center gap-2">
<div id="nitro-wrap" class="glass-panel rounded-xl px-3 py-1.5 flex items-center gap-2 shadow-lg">
<span class="text-[10px] uppercase tracking-wider text-cyan-300 font-bold">Nitro</span>
<div class="w-16 sm:w-24 h-2.5 bg-slate-800 rounded-full overflow-hidden border border-white/10">
<div id="nitro-bar" class="h-full bg-gradient-to-r from-cyan-400 to-blue-500 transition-all duration-75" style="width: 100%"></div>
</div>
</div>
<button id="live-ai-fab" type="button" title="Live AI Chat, Translator & Hint"
class="rounded-xl bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:brightness-110 active:scale-95 transition px-3 py-2 text-xs sm:text-sm font-black shadow-lg border border-white/25">
🤖 Live AI
</button>
<button id="mute-btn" type="button" title="Toggle Sound"
class="glass-panel hover:bg-white/15 active:scale-95 transition rounded-xl px-3 py-2 text-xs sm:text-sm font-semibold shadow-lg">
🔊 Sound
</button>
<button id="pause-btn" type="button" title="Pause Game"
class="glass-panel hover:bg-white/15 active:scale-95 transition rounded-xl px-3 py-2 text-xs sm:text-sm font-semibold shadow-lg hidden">
⏸ Pause
</button>
</div>
</div>
<!-- Chaos Event Banner -->
<div id="chaos-banner" class="hidden pointer-events-none absolute top-16 sm:top-20 left-1/2 z-20 chaos-pulse">
<div class="rounded-full bg-gradient-to-r from-rose-600 via-amber-500 to-fuchsia-600 px-5 py-1.5 text-xs sm:text-sm font-black uppercase tracking-widest shadow-2xl border-2 border-white/40 whitespace-nowrap">
⚡ CHAOS MODE: <span id="chaos-name">GRAVITY FLIP!</span>
</div>
</div>
<!-- Canvas Area -->
<div id="canvas-wrap">
<canvas id="game-canvas"></canvas>
<!-- On-Screen Touch / Mouse Action Controls (Udaan Chaos) -->
<div id="touch-controls" class="hidden pointer-events-none absolute bottom-4 left-4 right-4 z-20 flex items-end justify-between">
<div class="pointer-events-auto flex flex-col gap-2">
<button id="btn-up" type="button"
class="glass-panel active:bg-sky-500/40 rounded-2xl w-12 h-12 sm:w-14 sm:h-14 flex items-center justify-center text-xl font-black shadow-xl border border-white/25">
▲
</button>
<button id="btn-down" type="button"
class="glass-panel active:bg-sky-500/40 rounded-2xl w-12 h-12 sm:w-14 sm:h-14 flex items-center justify-center text-xl font-black shadow-xl border border-white/25">
▼
</button>
</div>
<div class="pointer-events-auto flex items-center gap-2 sm:gap-3">
<button id="btn-fire" type="button"
class="rounded-2xl bg-gradient-to-br from-orange-500 to-red-600 active:scale-95 transition px-3.5 py-2.5 sm:px-4 sm:py-3 text-xs sm:text-sm font-black shadow-xl border border-white/30">
🌶️ FIRE
</button>
<button id="btn-nitro" type="button"
class="rounded-2xl bg-gradient-to-br from-cyan-500 to-blue-600 active:scale-95 transition px-3.5 py-2.5 sm:px-4 sm:py-3 text-xs sm:text-sm font-black shadow-xl border border-white/30">
🔥 NITRO
</button>
</div>
</div>
</div>
<!-- Live AI Chat, Translator & Hint Floating Drawer -->
<div id="live-ai-drawer" class="hidden absolute top-16 right-3 sm:right-4 z-40 w-[92vw] max-w-sm glass-panel rounded-2xl p-3.5 shadow-2xl border border-violet-400/40 flex flex-col gap-2.5">
<div class="flex items-center justify-between gap-2">
<div class="flex items-center gap-1.5">
<span class="text-base">🤖</span>
<span class="text-xs sm:text-sm font-black text-violet-300">Live AI Buddy (Help & Translate)</span>
</div>
<button id="close-live-ai-btn" type="button" class="rounded-lg bg-slate-800 hover:bg-slate-700 px-2 py-1 text-xs font-bold">✕</button>
</div>
<div id="live-ai-messages" class="max-h-40 overflow-y-auto rounded-xl bg-slate-950/90 border border-white/10 p-2.5 text-xs space-y-1.5 text-slate-200">
<div><span class="font-bold text-violet-300">AI:</span> Namaste! Game ke beech kabhi bhi madad maangein, Hindi ko English mein translate karein, ya 💡 Hint lein!</div>
</div>
<div class="flex flex-wrap gap-1.5">
<button id="live-ai-hint-btn" type="button"
class="rounded-lg bg-amber-500/20 hover:bg-amber-500/35 border border-amber-400/40 px-2.5 py-1 text-[11px] font-bold text-amber-200 transition">
💡 Live Hint
</button>
<button id="live-ai-trans-btn" type="button"
class="rounded-lg bg-sky-500/20 hover:bg-sky-500/35 border border-sky-400/40 px-2.5 py-1 text-[11px] font-bold text-sky-200 transition">
🌐 Translate to English
</button>
</div>
<div class="flex gap-1.5">
<input id="live-ai-input" type="text" autocomplete="off" spellcheck="false"
placeholder="Hindi/Hinglish likhein ya sawaal poochein..."
class="flex-1 rounded-xl bg-slate-900 border border-violet-500/40 focus:border-violet-400 focus:outline-none px-3 py-1.5 text-xs text-white placeholder-slate-400" />
<button id="live-ai-send-btn" type="button"
class="rounded-xl bg-gradient-to-r from-violet-600 to-fuchsia-600 px-3 py-1.5 text-xs font-black">
Send
</button>
</div>
</div>
<!-- Plane Vocabulary Firing Bar -->
<div id="plane-vocab-bar" class="hidden z-20 bg-slate-950/95 border-t border-white/15 px-3 py-2 sm:px-4 sm:py-2.5">
<div class="max-w-4xl mx-auto flex flex-wrap items-center gap-2 sm:gap-3">
<div class="flex items-center gap-2 bg-sky-500/15 border border-sky-400/30 rounded-xl px-3 py-1.5">
<span class="text-[11px] uppercase font-bold text-sky-300">Vocab Shot:</span>
<span id="plane-vocab-word" class="font-mono-code text-sm sm:text-base font-black text-amber-300 tracking-wider">SOAR</span>
<span id="plane-vocab-meaning" class="text-xs text-slate-300">(ऊँचा उड़ना)</span>
</div>
<input id="plane-vocab-input" type="text" autocomplete="off" spellcheck="false"
placeholder="Word type karein -> Triple Super Shot chalega!"
class="font-mono-code flex-1 min-w-[180px] rounded-xl bg-slate-900 border border-sky-500/40 focus:border-sky-400 focus:outline-none px-3 py-1.5 text-sm text-emerald-300 placeholder-slate-500" />
<button id="plane-vocab-btn" type="button"
class="rounded-xl bg-gradient-to-r from-amber-500 to-orange-600 hover:brightness-110 active:scale-95 transition px-4 py-1.5 text-xs sm:text-sm font-black shadow border border-white/20">
🚀 FIRE WORD
</button>
</div>
</div>
<!-- Code Yoddha & PDF Quiz Console -->
<div id="code-console" class="hidden z-20 bg-slate-950 border-t border-white/15 p-3 sm:p-4 max-h-[52vh] overflow-y-auto">
<div class="max-w-4xl mx-auto flex flex-col gap-2">
<div class="flex flex-wrap items-center justify-between gap-2">
<div class="flex items-center gap-2">
<span id="console-badge" class="rounded-md bg-amber-500/20 border border-amber-400/40 px-2 py-0.5 text-[11px] font-bold text-amber-300 uppercase">Mission</span>
<span id="code-prompt" class="text-xs sm:text-sm font-semibold text-slate-100">Activate your shield!</span>
</div>
<div class="flex items-center gap-1.5">
<button id="ai-guide-btn" type="button"
class="rounded-lg bg-violet-600/30 hover:bg-violet-600/50 border border-violet-400/40 px-2.5 py-1 text-xs font-bold text-violet-200 transition">
🤖 AI Guru
</button>
<button id="hint-btn" type="button"
class="rounded-lg bg-slate-800 hover:bg-slate-700 border border-white/15 px-2.5 py-1 text-xs font-semibold text-sky-300 transition">
💡 Hint
</button>
<span id="timer-badge" class="rounded-lg bg-rose-500/20 border border-rose-400/30 px-2.5 py-1 text-xs font-bold text-rose-300 tabular-nums">
⏱ 24s
</span>
</div>
</div>
<div id="ai-assistant-box" class="hidden rounded-xl bg-violet-950/60 border border-violet-400/35 px-3 py-2 text-xs text-violet-100 space-y-1.5">
<div class="flex items-center justify-between gap-2">
<span class="font-bold text-violet-300">🤖 AI Assistant:</span>
<button id="learn-more-btn" type="button"
class="rounded-lg bg-emerald-500/25 hover:bg-emerald-500/40 border border-emerald-400/40 px-2.5 py-0.5 text-[11px] font-bold text-emerald-200 transition">
📚 Learn More (+30 Pts & +1 ❤️)
</button>
</div>
<div id="ai-assistant-text" class="leading-relaxed text-slate-200"></div>
<div id="ai-deep-dive" class="hidden rounded-lg bg-slate-900/80 border border-emerald-400/30 px-2.5 py-1.5 text-emerald-200"></div>
</div>
<div id="hint-box" class="hidden rounded-lg bg-sky-950/60 border border-sky-400/30 px-3 py-1.5 text-xs text-sky-200 font-mono-code">Hint: ...</div>
<div class="flex flex-col sm:flex-row gap-2">
<input id="code-input" type="text" autocomplete="off" spellcheck="false"
placeholder="Yahan answer / code likhein aur Enter dabaiye..."
class="font-mono-code flex-1 rounded-xl bg-slate-900 border border-cyan-500/40 focus:border-cyan-400 focus:outline-none px-3.5 py-2 text-sm text-emerald-300 placeholder-slate-500 shadow-inner" />
<button id="run-code-btn" type="button"
class="rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-600 hover:brightness-110 active:scale-95 transition px-5 py-2 text-sm font-black shadow-lg border border-white/20 whitespace-nowrap">
⚡ RUN CODE
</button>
</div>
<div id="code-feedback" class="text-xs font-medium text-slate-400 min-h-[18px]">
Sahi jawab/code likhne par Yoddha dushman ko maarkar aage badhega!
</div>
</div>
</div>
<!-- Fighter Runner Typing Bar -->
<div id="runner-console" class="hidden z-20 bg-slate-950 border-t border-white/15 p-3 sm:p-4">
<div class="max-w-4xl mx-auto flex flex-col gap-2">
<div class="flex flex-wrap items-center justify-between gap-2 text-xs">
<span class="font-bold text-amber-300">🏃‍♂️ Dushman yoddhaon ke upar likha WORD type karke unhe harayein!</span>
<span id="runner-defeated" class="font-bold text-emerald-300">Defeated: 0</span>
</div>
<div class="flex gap-2">
<input id="runner-input" type="text" autocomplete="off" spellcheck="false"
placeholder="Yoddha ke upar likha word type karein (e.g. STRIKE)..."
class="font-mono-code flex-1 rounded-xl bg-slate-900 border border-amber-500/40 focus:border-amber-400 focus:outline-none px-3.5 py-2.5 text-sm text-amber-300 placeholder-slate-500 uppercase" />
<button id="runner-jump-btn" type="button"
class="rounded-xl bg-gradient-to-r from-sky-500 to-indigo-600 hover:brightness-110 active:scale-95 transition px-4 py-2.5 text-xs sm:text-sm font-black shadow-lg border border-white/20">
⬆️ JUMP
</button>
</div>
</div>
</div>
<!-- Electro Lab Top Bar + Side Controls -->
<div id="electro-console" class="hidden pointer-events-none absolute inset-0 z-20 flex flex-col justify-between p-2 sm:p-3">
<!-- Top Bar (under HUD) -->
<div class="pointer-events-auto mt-14 sm:mt-16 glass-panel rounded-2xl px-3 py-2 flex flex-wrap items-center justify-between gap-2 shadow-xl">
<div class="flex flex-wrap items-center gap-1.5">
<span id="electro-level-badge" class="rounded-lg bg-amber-500/20 border border-amber-400/40 px-2.5 py-1 text-xs font-black text-amber-300">
🏆 Level 1: Beginner
</span>
<button type="button" data-cat="COMPUTER" class="electro-cat rounded-lg bg-sky-600 text-white px-2.5 py-1 text-xs font-bold transition">💻 Computer</button>
<button type="button" data-cat="MOBILE" class="electro-cat rounded-lg bg-slate-800 text-slate-300 hover:text-white px-2.5 py-1 text-xs font-bold transition">📱 Mobile</button>
<button type="button" data-cat="SOFTWARE" class="electro-cat rounded-lg bg-slate-800 text-slate-300 hover:text-white px-2.5 py-1 text-xs font-bold transition">💿 Software/BIOS</button>
</div>
<div class="flex items-center gap-1.5">
<span id="electro-status-badge" class="rounded-lg bg-slate-900 border border-white/15 px-2.5 py-1 text-xs font-bold text-amber-300">0/5 Connected</span>
<button id="open-fab-btn" type="button"
class="rounded-lg bg-gradient-to-r from-fuchsia-600 to-purple-600 hover:brightness-110 px-2.5 py-1 text-xs font-black shadow border border-white/20">
🔬 Sand-to-Chip & Material Guide
</button>
<button id="electro-next-lvl-btn" type="button"
class="hidden rounded-lg bg-gradient-to-r from-emerald-500 to-teal-600 hover:brightness-110 px-2.5 py-1 text-xs font-black shadow border border-white/20">
⏭️ Next AI Level
</button>
</div>
</div>
<!-- Bottom/Side Docked Controls -->
<div class="flex flex-col sm:flex-row items-stretch sm:items-end justify-between gap-2">
<!-- AI Hardware Mentor Pill -->
<div id="electro-ai-box" class="pointer-events-auto glass-panel rounded-2xl px-3 py-2 text-xs max-w-md shadow-xl border border-indigo-400/40">
<span class="font-black text-indigo-300">🤖 AI Hardware Mentor:</span>
<span id="electro-ai-msg" class="text-slate-100 ml-1">Level 1 Mission: Sabhi 5 parts ko 3D Motherboard par lagayein aur Power ON karein!</span>
</div>
<!-- Right Side Control Bar -->
<div class="pointer-events-auto glass-panel rounded-2xl p-2.5 w-full sm:w-72 flex flex-col gap-2 shadow-2xl border border-white/20 max-h-[48vh] overflow-y-auto">
<div>
<div class="text-[10px] font-bold uppercase tracking-wider text-sky-300 mb-1">🔌 3D Parts (Select -> Click Board)</div>
<div class="flex flex-wrap gap-1" id="electro-parts-tray"></div>
</div>
<div>
<div class="text-[10px] font-bold uppercase tracking-wider text-emerald-300 mb-1">🛠️ Reality Tools</div>
<div class="grid grid-cols-2 gap-1" id="electro-tools-tray">
<button type="button" data-tool="MULTIMETER" class="electro-tool rounded-lg bg-slate-800 hover:bg-emerald-700/60 border border-white/15 px-2 py-1 text-[11px] font-bold transition">🔍 Multimeter</button>
<button type="button" data-tool="SCREWDRIVER" class="electro-tool rounded-lg bg-slate-800 hover:bg-emerald-700/60 border border-white/15 px-2 py-1 text-[11px] font-bold transition">🪛 Screwdriver</button>
<button type="button" data-tool="SOLDER" class="electro-tool rounded-lg bg-slate-800 hover:bg-emerald-700/60 border border-white/15 px-2 py-1 text-[11px] font-bold transition">🔥 Soldering Iron</button>
<button type="button" data-tool="THERMAL" class="electro-tool rounded-lg bg-slate-800 hover:bg-emerald-700/60 border border-white/15 px-2 py-1 text-[11px] font-bold transition">🔬 Thermal Check</button>
</div>
</div>
<div class="rounded-xl bg-slate-900/90 border border-amber-500/30 p-2 space-y-1.5 text-[11px]">
<label class="flex items-center justify-between gap-2 font-bold text-amber-300">
<span>⚡ Volt: <span id="volt-val" class="font-mono-code text-white">12V</span></span>
<input id="volt-slider" type="range" min="0" max="24" step="1" value="12" class="w-28 accent-amber-400" />
</label>
<label class="flex items-center justify-between gap-2 font-bold text-cyan-300">
<span>🔌 Amp: <span id="amp-val" class="font-mono-code text-white">2.5A</span></span>
<input id="amp-slider" type="range" min="0.5" max="10" step="0.5" value="2.5" class="w-28 accent-cyan-400" />
</label>
<div class="flex gap-1.5 pt-0.5">
<button id="electro-power-btn" type="button"
class="flex-1 rounded-lg bg-gradient-to-r from-emerald-500 to-teal-600 hover:brightness-110 active:scale-95 transition py-1.5 text-[11px] font-black shadow border border-white/20">
⚡ SUPPLY POWER (ON)
</button>
<button id="electro-reset-btn" type="button"
class="rounded-lg bg-slate-800 hover:bg-slate-700 border border-white/15 px-2.5 py-1.5 text-[11px] font-bold">
🔄 Reset Board
</button>
</div>
</div>
</div>
</div>
</div>
<!-- Photo + PDF Q&A Puzzle Console -->
<div id="puzzle-console" class="hidden z-20 bg-slate-950 border-t border-white/15 p-3 sm:p-4 max-h-[56vh] overflow-y-auto">
<div class="max-w-5xl mx-auto flex flex-col gap-2.5">
<div class="flex flex-wrap items-center justify-between gap-2">
<div class="flex items-center gap-2">
<span id="puzzle-lvl-badge" class="rounded-lg bg-pink-500/20 border border-pink-400/40 px-2.5 py-1 text-xs font-black text-pink-300">🧩 Level 1</span>
<span id="puzzle-q-text" class="text-xs sm:text-sm font-bold text-white">Q: What is the capital of India?</span>
</div>
<div class="flex items-center gap-1.5">
<label class="cursor-pointer rounded-lg bg-slate-800 hover:bg-slate-700 border border-white/15 px-2.5 py-1 text-xs font-bold text-sky-300">
🖼️ Custom Photo
<input id="puzzle-photo-input" type="file" accept="image/*" class="hidden" />
</label>
<button id="puzzle-next-btn" type="button" class="hidden rounded-lg bg-gradient-to-r from-emerald-500 to-teal-600 px-3 py-1 text-xs font-black shadow">
⏭️ Next Level
</button>
</div>
</div>
<div class="rounded-xl bg-slate-900/90 border border-white/10 p-2.5 space-y-2">
<div class="flex flex-wrap items-center justify-between gap-2 text-xs">
<span class="font-bold text-amber-300">1) Tukdon ko sahi kram mein jodkar Answer / English Word banayein:</span>
<button id="puzzle-clear-btn" type="button" class="text-[11px] font-bold text-rose-300 hover:underline">🔄 Clear Answer</button>
</div>
<div id="puzzle-built-answer" class="min-h-[34px] rounded-lg bg-slate-950 border border-cyan-500/40 px-3 py-1.5 font-mono-code text-sm font-black text-emerald-300 flex items-center flex-wrap gap-1.5">
<span class="text-slate-500 text-xs font-normal">Niche diye tukdon par click karke jodein...</span>
</div>
<div id="puzzle-pieces-tray" class="flex flex-wrap gap-1.5"></div>
</div>
<div id="puzzle-feedback" class="text-xs font-semibold text-sky-300">
2) Upar Photo Puzzle ke 2 tiles par click karke unhe swap karein aur sahi tasveer banayein!
</div>
</div>
</div>
<!-- English World Console -->
<div id="world-console" class="hidden z-20 bg-slate-950 border-t border-white/15 p-3 sm:p-4 max-h-[58vh] overflow-y-auto">
<div cl
