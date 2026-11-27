import os

os.makedirs("assets", exist_ok=True)

# 1. ANIMATED HERO HUD
hero_svg = r'''<svg width="1000" height="330" viewBox="0 0 1000 330" fill="none" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bgGrad" x1="0" y1="0" x2="1000" y2="330" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#050811"/>
      <stop offset="50%" stop-color="#0a1124"/>
      <stop offset="100%" stop-color="#060913"/>
    </linearGradient>
    <linearGradient id="neonCyan" x1="0" y1="0" x2="1000" y2="0" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#00f2fe"/>
      <stop offset="50%" stop-color="#4facfe"/>
      <stop offset="100%" stop-color="#a855f7"/>
    </linearGradient>
    <linearGradient id="btnGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#00f2fe" stop-opacity="0.22"/>
      <stop offset="100%" stop-color="#8a2be2" stop-opacity="0.22"/>
    </linearGradient>
    <filter id="glow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#00f2fe" stroke-opacity="0.06" stroke-width="1"/>
    </pattern>
  </defs>
  <style>
    @keyframes pulse { 0%, 100% { opacity: 0.35; } 50% { opacity: 1; } }
    @keyframes scan { 0% { transform: translateY(0px); } 100% { transform: translateY(320px); } }
    @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    .pulse { animation: pulse 2.2s infinite ease-in-out; }
    .scanline { animation: scan 4s infinite linear; }
    .spin { transform-origin: 500px 102px; animation: spin 18s infinite linear; }
    .mono { font-family: 'Courier New', monospace; }
    .sans { font-family: 'Segoe UI', system-ui, sans-serif; }
  </style>

  <rect width="1000" height="330" rx="14" fill="url(#bgGrad)"/>
  <rect width="1000" height="330" rx="14" fill="url(#grid)"/>
  <rect class="scanline" x="0" y="0" width="1000" height="2.5" fill="#00f2fe" opacity="0.3"/>

  <!-- Outer Frame & Glowing Corners -->
  <rect x="8" y="8" width="984" height="314" rx="10" stroke="#00f2fe" stroke-opacity="0.25" stroke-width="1"/>
  <path d="M8 38 V8 H38" stroke="#00f2fe" stroke-width="2.5" filter="url(#glow)"/>
  <path d="M962 8 H992 V38" stroke="#a855f7" stroke-width="2.5" filter="url(#glow)"/>
  <path d="M8 292 V322 H38" stroke="#a855f7" stroke-width="2.5" filter="url(#glow)"/>
  <path d="M962 322 H992 V292" stroke="#00f2fe" stroke-width="2.5" filter="url(#glow)"/>

  <!-- Top HUD Bar -->
  <circle cx="32" cy="28" r="4" fill="#00ff88" class="pulse"/>
  <text x="46" y="32" fill="#00f2fe" font-size="11" class="mono" letter-spacing="2">SYS.NODE // KYNETIC_AURA_LABS_CORE</text>
  <text x="800" y="32" fill="#8b949e" font-size="11" class="mono" letter-spacing="1.5">STATUS: <tspan fill="#00ff88">ONLINE // 24H</tspan></text>

  <!-- Left Telemetry Panel -->
  <rect x="28" y="68" width="215" height="120" rx="8" fill="#0d1526" fill-opacity="0.85" stroke="#00f2fe" stroke-opacity="0.35"/>
  <text x="42" y="90" fill="#00f2fe" font-size="10" class="mono" letter-spacing="1.5">// NODE_TELEMETRY</text>
  <line x1="42" y1="98" x2="228" y2="98" stroke="#00f2fe" stroke-opacity="0.2"/>
  <text x="42" y="120" fill="#8b949e" font-size="11" class="mono">ARCH   : <tspan fill="#ffffff">LOCAL-FIRST AI</tspan></text>
  <text x="42" y="142" fill="#8b949e" font-size="11" class="mono">MODE   : <tspan fill="#00ff88">AUTONOMOUS</tspan></text>
  <text x="42" y="164" fill="#8b949e" font-size="11" class="mono">ACCESS : <tspan fill="#a855f7">GLOBAL_LABS</tspan></text>

  <!-- Right Telemetry Panel -->
  <rect x="757" y="68" width="215" height="120" rx="8" fill="#0d1526" fill-opacity="0.85" stroke="#a855f7" stroke-opacity="0.4"/>
  <text x="771" y="90" fill="#a855f7" font-size="10" class="mono" letter-spacing="1.5">// ACTIVE_ENGINES</text>
  <line x1="771" y1="98" x2="957" y2="98" stroke="#a855f7" stroke-opacity="0.25"/>
  <text x="771" y="120" fill="#8b949e" font-size="11" class="mono">AI CORE: <tspan fill="#00f2fe">SHOPNO AI v3</tspan></text>
  <text x="771" y="142" fill="#8b949e" font-size="11" class="mono">SUITE  : <tspan fill="#ffffff">SILVER SERIES</tspan></text>
  <text x="771" y="164" fill="#8b949e" font-size="11" class="mono">BUILD  : <tspan fill="#00ff88">OPEN_SOURCE</tspan></text>

  <!-- Rotating Cyber Ring + Center Hex Emblem -->
  <circle cx="500" cy="102" r="56" stroke="#00f2fe" stroke-opacity="0.35" stroke-width="1.5" stroke-dasharray="10 8" class="spin"/>
  <polygon points="500,52 544,77 544,127 500,152 456,127 456,77" fill="#0b1326" stroke="url(#neonCyan)" stroke-width="2.5" filter="url(#glow)"/>
  <text x="500" y="112" text-anchor="middle" fill="#ffffff" font-size="28" font-weight="800" class="sans" letter-spacing="2" filter="url(#glow)">KA</text>

  <!-- Main Title -->
  <text x="500" y="210" text-anchor="middle" fill="url(#neonCyan)" font-size="42" font-weight="900" class="sans" letter-spacing="6" filter="url(#glow)">KYNETICAURALABS</text>
  <text x="500" y="236" text-anchor="middle" fill="#94a3b8" font-size="13" class="mono" letter-spacing="3.5">AUTONOMOUS AI AGENTS  •  DESKTOP UTILITIES  •  OPEN-SOURCE LAB</text>

  <!-- Cyber Action Pills -->
  <rect x="255" y="260" width="225" height="36" rx="6" fill="url(#btnGrad)" stroke="#00f2fe" stroke-width="1.2"/>
  <text x="367" y="282" text-anchor="middle" fill="#00f2fe" font-size="12" font-weight="700" class="mono" letter-spacing="2">[ EXPLORE ECOSYSTEM ]</text>

  <rect x="520" y="260" width="225" height="36" rx="6" fill="url(#btnGrad)" stroke="#a855f7" stroke-width="1.2"/>
  <text x="632" y="282" text-anchor="middle" fill="#d8b4fe" font-size="12" font-weight="700" class="mono" letter-spacing="2">[ LOCAL-FIRST FUTURE ]</text>
</svg>'''

# 2. SYSTEM METRICS & SKILL TELEMETRY
metrics_svg = r'''<svg width="1000" height="360" viewBox="0 0 1000 360" fill="none" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="barCyan" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#00f2fe"/><stop offset="100%" stop-color="#4facfe"/></linearGradient>
    <linearGradient id="barPurple" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#8a2be2"/><stop offset="100%" stop-color="#ec4899"/></linearGradient>
    <linearGradient id="barGreen" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#00ff88"/><stop offset="100%" stop-color="#00d4ff"/></linearGradient>
    <linearGradient id="barOrange" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#f59e0b"/><stop offset="100%" stop-color="#ef4444"/></linearGradient>
  </defs>
  <style>
    .mono { font-family: 'Courier New', monospace; }
    .sans { font-family: 'Segoe UI', system-ui, sans-serif; }
  </style>
  <rect width="1000" height="360" rx="14" fill="#060a14" stroke="#1e293b" stroke-width="1.5"/>
  <text x="28" y="34" fill="#00f2fe" font-size="13" font-weight="700" class="mono" letter-spacing="2">&gt;_ SYSTEM METRICS</text>
  <line x1="28" y1="44" x2="972" y2="44" stroke="#00f2fe" stroke-opacity="0.2"/>

  <g transform="translate(135, 108)">
    <circle r="38" stroke="#1e293b" stroke-width="7"/>
    <circle r="38" stroke="#00f2fe" stroke-width="7" stroke-dasharray="224 240" stroke-linecap="round" transform="rotate(-90)"/>
    <text y="5" text-anchor="middle" fill="#ffffff" font-size="16" font-weight="800" class="mono">95%</text>
    <text y="58" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">AI &amp; AGENTS</text>
  </g>
  <g transform="translate(380, 108)">
    <circle r="38" stroke="#1e293b" stroke-width="7"/>
    <circle r="38" stroke="#f59e0b" stroke-width="7" stroke-dasharray="212 240" stroke-linecap="round" transform="rotate(-90)"/>
    <text y="5" text-anchor="middle" fill="#ffffff" font-size="16" font-weight="800" class="mono">90%</text>
    <text y="58" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">DESKTOP APPS</text>
  </g>
  <g transform="translate(620, 108)">
    <circle r="38" stroke="#1e293b" stroke-width="7"/>
    <circle r="38" stroke="#00ff88" stroke-width="7" stroke-dasharray="218 240" stroke-linecap="round" transform="rotate(-90)"/>
    <text y="5" text-anchor="middle" fill="#ffffff" font-size="16" font-weight="800" class="mono">92%</text>
    <text y="58" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">FULL-STACK</text>
  </g>
  <g transform="translate(865, 108)">
    <circle r="38" stroke="#1e293b" stroke-width="7"/>
    <circle r="38" stroke="#ec4899" stroke-width="7" stroke-dasharray="205 240" stroke-linecap="round" transform="rotate(-90)"/>
    <text y="5" text-anchor="middle" fill="#ffffff" font-size="16" font-weight="800" class="mono">88%</text>
    <text y="58" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">LOCAL LLMs</text>
  </g>

  <text x="28" y="205" fill="#a855f7" font-size="13" font-weight="700" class="mono" letter-spacing="2">&gt;_ SKILL TELEMETRY</text>
  <line x1="28" y1="215" x2="972" y2="215" stroke="#a855f7" stroke-opacity="0.25"/>

  <text x="28" y="242" fill="#e2e8f0" font-size="12" class="mono">Python / AI / llama.cpp</text>
  <text x="455" y="242" text-anchor="end" fill="#00f2fe" font-size="12" class="mono">95%</text>
  <rect x="28" y="250" width="427" height="8" rx="4" fill="#1e293b"/>
  <rect x="28" y="250" width="405" height="8" rx="4" fill="url(#barCyan)"/>

  <text x="28" y="284" fill="#e2e8f0" font-size="12" class="mono">Rust / Tauri / Cross-Platform</text>
  <text x="455" y="284" text-anchor="end" fill="#ec4899" font-size="12" class="mono">88%</text>
  <rect x="28" y="292" width="427" height="8" rx="4" fill="#1e293b"/>
  <rect x="28" y="292" width="375" height="8" rx="4" fill="url(#barPurple)"/>

  <text x="28" y="326" fill="#e2e8f0" font-size="12" class="mono">Node.js / TypeScript / Web</text>
  <text x="455" y="326" text-anchor="end" fill="#00ff88" font-size="12" class="mono">92%</text>
  <rect x="28" y="334" width="427" height="8" rx="4" fill="#1e293b"/>
  <rect x="28" y="334" width="392" height="8" rx="4" fill="url(#barGreen)"/>

  <text x="530" y="242" fill="#e2e8f0" font-size="12" class="mono">PHP / MySQL / Backend APIs</text>
  <text x="972" y="242" text-anchor="end" fill="#f59e0b" font-size="12" class="mono">94%</text>
  <rect x="530" y="250" width="442" height="8" rx="4" fill="#1e293b"/>
  <rect x="530" y="250" width="415" height="8" rx="4" fill="url(#barOrange)"/>

  <text x="530" y="284" fill="#e2e8f0" font-size="12" class="mono">CLI / TUI / Automation</text>
  <text x="972" y="284" text-anchor="end" fill="#00f2fe" font-size="12" class="mono">96%</text>
  <rect x="530" y="292" width="442" height="8" rx="4" fill="#1e293b"/>
  <rect x="530" y="292" width="424" height="8" rx="4" fill="url(#barCyan)"/>

  <text x="530" y="326" fill="#e2e8f0" font-size="12" class="mono">Linux / macOS / Termux Cluster</text>
  <text x="972" y="326" text-anchor="end" fill="#a855f7" font-size="12" class="mono">90%</text>
  <rect x="530" y="334" width="442" height="8" rx="4" fill="#1e293b"/>
  <rect x="530" y="334" width="398" height="8" rx="4" fill="url(#barPurple)"/>
</svg>'''

# 3. CORE MODULES & ECOSYSTEM CARDS
ecosystem_svg = r'''<svg width="1000" height="310" viewBox="0 0 1000 310" fill="none" xmlns="http://www.w3.org/2000/svg">
  <style>
    .mono { font-family: 'Courier New', monospace; }
    .sans { font-family: 'Segoe UI', system-ui, sans-serif; }
  </style>
  <rect width="1000" height="310" rx="14" fill="#060a14" stroke="#1e293b" stroke-width="1.5"/>
  <text x="28" y="34" fill="#00f2fe" font-size="13" font-weight="700" class="mono" letter-spacing="2">&gt;_ CORE MODULES &amp; FLAGSHIP ECOSYSTEM</text>
  <line x1="28" y1="44" x2="972" y2="44" stroke="#00f2fe" stroke-opacity="0.2"/>

  <rect x="28" y="62" width="300" height="105" rx="10" fill="#0d1526" stroke="#00f2fe" stroke-opacity="0.45"/>
  <text x="44" y="88" fill="#00f2fe" font-size="15" font-weight="800" class="sans">⚡ SHOPNO AI ECOSYSTEM</text>
  <text x="44" y="110" fill="#94a3b8" font-size="11.5" class="sans">Autonomous AI Agent platform across</text>
  <text x="44" y="126" fill="#94a3b8" font-size="11.5" class="sans">Desktop, CLI, Browser &amp; Android.</text>
  <text x="44" y="152" fill="#00ff88" font-size="10" class="mono">● ACTIVE // v3.0 MULTI-AGENT</text>

  <rect x="350" y="62" width="300" height="105" rx="10" fill="#0d1526" stroke="#a855f7" stroke-opacity="0.45"/>
  <text x="366" y="88" fill="#d8b4fe" font-size="15" font-weight="800" class="sans">🎨 SILVER CREATIVE SUITE</text>
  <text x="366" y="110" fill="#94a3b8" font-size="11.5" class="sans">Free local-first alternatives: SilverArt,</text>
  <text x="366" y="126" fill="#94a3b8" font-size="11.5" class="sans">SilverCad, SilverFilm &amp; SilverFig.</text>
  <text x="366" y="152" fill="#a855f7" font-size="10" class="mono">● BUILDING // ZERO SUBSCRIPTION</text>

  <rect x="672" y="62" width="300" height="105" rx="10" fill="#0d1526" stroke="#f59e0b" stroke-opacity="0.45"/>
  <text x="688" y="88" fill="#fbbf24" font-size="15" font-weight="800" class="sans">🚀 CYBERDM &amp; UTILITIES</text>
  <text x="688" y="110" fill="#94a3b8" font-size="11.5" class="sans">High-speed desktop download manager</text>
  <text x="688" y="126" fill="#94a3b8" font-size="11.5" class="sans">&amp; native productivity power tools.</text>
  <text x="688" y="152" fill="#fbbf24" font-size="10" class="mono">● RELEASED // DESKTOP NATIVE</text>

  <rect x="28" y="185" width="300" height="105" rx="10" fill="#0d1526" stroke="#00ff88" stroke-opacity="0.45"/>
  <text x="44" y="211" fill="#34d399" font-size="15" font-weight="800" class="sans">⌨️ SILVERKEY ENGINE</text>
  <text x="44" y="233" fill="#94a3b8" font-size="11.5" class="sans">Lightweight phonetic-to-ANSI Bangla</text>
  <text x="44" y="249" fill="#94a3b8" font-size="11.5" class="sans">typing utility built for Windows.</text>
  <text x="44" y="275" fill="#00ff88" font-size="10" class="mono">● LIVE // FREE UTILITY</text>

  <rect x="350" y="185" width="300" height="105" rx="10" fill="#0d1526" stroke="#ec4899" stroke-opacity="0.45"/>
  <text x="366" y="211" fill="#f472b6" font-size="15" font-weight="800" class="sans">🧠 DISTRIBUTED LOCAL AI</text>
  <text x="366" y="233" fill="#94a3b8" font-size="11.5" class="sans">Custom GGUF models, TufanAI CLI &amp;</text>
  <text x="366" y="249" fill="#94a3b8" font-size="11.5" class="sans">multi-device RPC inference clusters.</text>
  <text x="366" y="275" fill="#f472b6" font-size="10" class="mono">● RESEARCH // LLAMA.CPP + EXO</text>

  <rect x="672" y="185" width="300" height="105" rx="10" fill="#0d1526" stroke="#38bdf8" stroke-opacity="0.45"/>
  <text x="688" y="211" fill="#38bdf8" font-size="15" font-weight="800" class="sans">🛡️ OPEN-SOURCE LABS</text>
  <text x="688" y="233" fill="#94a3b8" font-size="11.5" class="sans">Automation frameworks, browser agents</text>
  <text x="688" y="249" fill="#94a3b8" font-size="11.5" class="sans">&amp; community-driven engineering.</text>
  <text x="688" y="275" fill="#38bdf8" font-size="10" class="mono">● OPEN // GLOBAL COMMUNITY</text>
</svg>'''

# 4. ANIMATED DATA MATRIX (FLOWING DATA PACKETS)
matrix_svg = r'''<svg width="1000" height="230" viewBox="0 0 1000 230" fill="none" xmlns="http://www.w3.org/2000/svg">
  <style>
    @keyframes flow { from { stroke-dashoffset: 40; } to { stroke-dashoffset: 0; } }
    .flow { stroke-dasharray: 8 12; animation: flow 1.2s linear infinite; }
    .mono { font-family: 'Courier New', monospace; }
    .sans { font-family: 'Segoe UI', system-ui, sans-serif; }
  </style>
  <rect width="1000" height="230" rx="14" fill="#060a14" stroke="#1e293b" stroke-width="1.5"/>
  <text x="28" y="34" fill="#00f2fe" font-size="13" font-weight="700" class="mono" letter-spacing="2">&gt;_ DATA MATRIX // NEURAL ARCHITECTURE FLOW</text>
  <line x1="28" y1="44" x2="972" y2="44" stroke="#00f2fe" stroke-opacity="0.2"/>

  <!-- Animated Connecting Paths -->
  <path d="M235 135 C300 135, 310 135, 385 135" stroke="#00f2fe" stroke-width="2" class="flow"/>
  <path d="M615 135 C680 135, 680 85, 755 85" stroke="#00ff88" stroke-width="2" class="flow"/>
  <path d="M615 135 C680 135, 680 135, 755 135" stroke="#a855f7" stroke-width="2" class="flow"/>
  <path d="M615 135 C680 135, 680 185, 755 185" stroke="#f59e0b" stroke-width="2" class="flow"/>

  <!-- Node 1: Local Cluster -->
  <rect x="35" y="95" width="200" height="80" rx="10" fill="#0d1526" stroke="#00f2fe" stroke-width="1.5"/>
  <text x="135" y="128" text-anchor="middle" fill="#00f2fe" font-size="13" font-weight="800" class="mono">LOCAL CLUSTER</text>
  <text x="135" y="150" text-anchor="middle" fill="#94a3b8" font-size="10.5" class="mono">MAC + LINUX + TERMUX</text>

  <!-- Node 2: Core Engine -->
  <rect x="385" y="90" width="230" height="90" rx="12" fill="#111a30" stroke="#a855f7" stroke-width="2"/>
  <text x="500" y="126" text-anchor="middle" fill="#ffffff" font-size="15" font-weight="800" class="sans">KYNETIC AURA CORE</text>
  <text x="500" y="150" text-anchor="middle" fill="#00ff88" font-size="10.5" class="mono">800+ TOOLS // MULTI-AGENT</text>

  <!-- Output Nodes -->
  <rect x="755" y="62" width="210" height="44" rx="8" fill="#0d1526" stroke="#00ff88" stroke-width="1.2"/>
  <text x="860" y="89" text-anchor="middle" fill="#00ff88" font-size="12" font-weight="700" class="mono">SHOPNO AI AGENTS</text>

  <rect x="755" y="113" width="210" height="44" rx="8" fill="#0d1526" stroke="#a855f7" stroke-width="1.2"/>
  <text x="860" y="140" text-anchor="middle" fill="#d8b4fe" font-size="12" font-weight="700" class="mono">SILVER CREATIVE SUITE</text>

  <rect x="755" y="164" width="210" height="44" rx="8" fill="#0d1526" stroke="#f59e0b" stroke-width="1.2"/>
  <text x="860" y="191" text-anchor="middle" fill="#fbbf24" font-size="12" font-weight="700" class="mono">GLOBAL OPEN SOURCE</text>
</svg>'''

# 5. ACHIEVEMENTS / TROPHY CARDS
achievements_svg = r'''<svg width="1000" height="220" viewBox="0 0 1000 220" fill="none" xmlns="http://www.w3.org/2000/svg">
  <style>
    .mono { font-family: 'Courier New', monospace; }
    .sans { font-family: 'Segoe UI', system-ui, sans-serif; }
  </style>
  <rect width="1000" height="220" rx="14" fill="#060a14" stroke="#1e293b" stroke-width="1.5"/>
  <text x="28" y="34" fill="#fbbf24" font-size="13" font-weight="700" class="mono" letter-spacing="2">&gt;_ ACHIEVEMENTS &amp; MILESTONES</text>
  <line x1="28" y1="44" x2="972" y2="44" stroke="#fbbf24" stroke-opacity="0.25"/>

  <rect x="28" y="62" width="300" height="135" rx="12" fill="#0d1526" stroke="#fbbf24" stroke-opacity="0.5"/>
  <text x="178" y="102" text-anchor="middle" fill="#fbbf24" font-size="30">🏆</text>
  <text x="178" y="136" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="800" class="sans">SHOPNO AI LAUNCH</text>
  <text x="178" y="158" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">DESKTOP + CLI + ANDROID + WEB</text>
  <text x="178" y="180" text-anchor="middle" fill="#fbbf24" font-size="10" class="mono">RANK: S-TIER ARCHITECT</text>

  <rect x="350" y="62" width="300" height="135" rx="12" fill="#0d1526" stroke="#00f2fe" stroke-opacity="0.5"/>
  <text x="500" y="102" text-anchor="middle" fill="#00f2fe" font-size="30">⚡</text>
  <text x="500" y="136" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="800" class="sans">LOCAL-FIRST PIONEER</text>
  <text x="500" y="158" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">CUSTOM GGUF &amp; RPC CLUSTERS</text>
  <text x="500" y="180" text-anchor="middle" fill="#00f2fe" font-size="10" class="mono">STATUS: ZERO CLOUD DEPENDENCY</text>

  <rect x="672" y="62" width="300" height="135" rx="12" fill="#0d1526" stroke="#a855f7" stroke-opacity="0.5"/>
  <text x="822" y="102" text-anchor="middle" fill="#a855f7" font-size="30">🚀</text>
  <text x="822" y="136" text-anchor="middle" fill="#ffffff" font-size="14" font-weight="800" class="sans">OPEN-SOURCE BUILDER</text>
  <text x="822" y="158" text-anchor="middle" fill="#94a3b8" font-size="11" class="mono">SILVER SUITE • CYBERDM • SILVERKEY</text>
  <text x="822" y="180" text-anchor="middle" fill="#a855f7" font-size="10" class="mono">MISSION: FREE POWERFUL TOOLS</text>
</svg>'''

# 6. COMPLETE README.MD
readme_md = r'''<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="KyneticAuraLabs Hero HUD" />
</div>

<br/>

<div align="center">
  <img src="./assets/metrics.svg" width="100%" alt="System Metrics & Skill Telemetry" />
</div>

<br/>

<div align="center">
  <img src="./assets/ecosystem.svg" width="100%" alt="Core Modules & Flagship Ecosystem" />
</div>

<br/>

<div align="center">
  <img src="./assets/matrix.svg" width="100%" alt="Animated Data Matrix" />
</div>

<br/>

<div align="center">
  <img src="./assets/achievements.svg" width="100%" alt="Achievements & Milestones" />
</div>

<br/>

<!-- LIVE GITHUB TELEMETRY -->
<div align="center">
  <img height="175em" src="https://github-readme-stats.vercel.app/api?username=KyneticAuraLabs&show_icons=true&theme=tokyonight&hide_border=true&bg_color=060a14&title_color=00f2fe&icon_color=a855f7&text_color=c9d1d9" />
  <img height="175em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KyneticAuraLabs&layout=compact&theme=tokyonight&hide_border=true&bg_color=060a14&title_color=00f2fe&text_color=c9d1d9" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=KyneticAuraLabs&theme=tokyonight&hide_border=true&background=060A14&ring=00F2FE&fire=A855F7&currStreakLabel=00F2FE" alt="GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=KyneticAuraLabs&bg_color=060a14&color=00f2fe&line=a855f7&point=ffffff&area=true&hide_border=true" width="100%" />
</div>
'''

files = {
    "assets/hero.svg": hero_svg,
    "assets/metrics.svg": metrics_svg,
    "assets/ecosystem.svg": ecosystem_svg,
    "assets/matrix.svg": matrix_svg,
    "assets/achievements.svg": achievements_svg,
    "README.md": readme_md,
}

for path, content in files.items():
    with open(path, "w", encoding="utf-8") as f:
        f.write(content)

print("✅ All 5 Animated Cyberpunk HUD SVGs + README.md generated successfully!")
