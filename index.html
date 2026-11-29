<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARCADE HUB</title>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Exo+2:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #07080f;
  --bg2: #0d1120;
  --bg3: #121828;
  --cyan: #00f5ff;
  --green: #39ff14;
  --purple: #bf5fff;
  --red: #ff3d3d;
  --yellow: #ffe135;
  --text: #e8eaf0;
  --dim: #6b7390;
  --card-bg: #111827;
  --card-border: #1e2a40;
  --glow-cyan: 0 0 10px #00f5ff88, 0 0 30px #00f5ff33;
  --glow-green: 0 0 10px #39ff1488, 0 0 30px #39ff1433;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Exo 2', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── HEADER ── */
header {
  background: linear-gradient(180deg, #07080f 0%, #0d1120 100%);
  border-bottom: 1px solid #1e2a40;
  padding: 20px 24px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  font-family: 'Press Start 2P', monospace;
  font-size: clamp(14px, 2.5vw, 20px);
  color: var(--cyan);
  text-shadow: var(--glow-cyan);
  letter-spacing: 2px;
}

.logo span { color: var(--green); }

nav { display: flex; gap: 8px; flex-wrap: wrap; }
nav button {
  background: transparent;
  border: 1px solid var(--card-border);
  color: var(--dim);
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-family: 'Exo 2', sans-serif;
  font-size: 13px;
  font-weight: 600;
  transition: all .15s;
}
nav button:hover, nav button.active {
  border-color: var(--cyan);
  color: var(--cyan);
  background: #00f5ff11;
}

/* ── MAIN HUB ── */
#hub { padding: 32px 24px; max-width: 1300px; margin: 0 auto; }

.hub-title {
  font-family: 'Press Start 2P', monospace;
  font-size: clamp(10px, 1.8vw, 14px);
  color: var(--dim);
  letter-spacing: 3px;
  margin-bottom: 28px;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 18px;
}

.game-card {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 12px;
  padding: 22px 20px;
  cursor: pointer;
  transition: transform .15s, border-color .15s, box-shadow .15s;
  position: relative;
  overflow: hidden;
}

.game-card::before {
  content: '';
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity .15s;
}

.game-card:hover { transform: translateY(-3px); }
.game-card:hover::before { opacity: 1; }

.game-card[data-color="cyan"] { --c: var(--cyan); }
.game-card[data-color="green"] { --c: var(--green); }
.game-card[data-color="purple"] { --c: var(--purple); }
.game-card[data-color="red"] { --c: var(--red); }
.game-card[data-color="yellow"] { --c: var(--yellow); }

.game-card:hover { border-color: var(--c); box-shadow: 0 0 20px color-mix(in srgb, var(--c) 20%, transparent); }

.card-icon { font-size: 36px; margin-bottom: 14px; display: block; }
.card-title {
  font-family: 'Press Start 2P', monospace;
  font-size: 11px;
  color: var(--c);
  margin-bottom: 10px;
  line-height: 1.6;
}
.card-desc {
  font-size: 13px;
  color: var(--dim);
  line-height: 1.6;
}
.card-badge {
  display: inline-block;
  margin-top: 12px;
  font-size: 10px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 4px;
  background: color-mix(in srgb, var(--c) 15%, transparent);
  color: var(--c);
  border: 1px solid color-mix(in srgb, var(--c) 40%, transparent);
}

/* ── GAME SCREENS ── */
.screen {
  display: none;
  position: fixed;
  inset: 0;
  background: var(--bg);
  z-index: 200;
  flex-direction: column;
}
.screen.active { display: flex; }

.screen-header {
  background: var(--bg2);
  border-bottom: 1px solid var(--card-border);
  padding: 12px 20px;
  display: flex;
  align-items: center;
  gap: 16px;
}

.back-btn {
  background: transparent;
  border: 1px solid var(--card-border);
  color: var(--cyan);
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-family: 'Press Start 2P', monospace;
  font-size: 9px;
  transition: all .15s;
}
.back-btn:hover { background: #00f5ff11; }

.screen-title {
  font-family: 'Press Start 2P', monospace;
  font-size: 12px;
  color: var(--cyan);
}

.screen-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 20px;
  overflow: hidden;
  position: relative;
}

canvas { display: block; }

/* ── UI ELEMENTS ── */
.score-bar {
  display: flex;
  gap: 24px;
  font-family: 'Press Start 2P', monospace;
  font-size: 11px;
  margin-bottom: 10px;
}
.score-item { color: var(--dim); }
.score-item span { color: var(--cyan); }

.btn {
  font-family: 'Press Start 2P', monospace;
  font-size: 11px;
  padding: 12px 24px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: all .15s;
}
.btn-cyan {
  background: var(--cyan);
  color: #000;
}
.btn-cyan:hover { box-shadow: var(--glow-cyan); transform: scale(1.03); }
.btn-green {
  background: var(--green);
  color: #000;
}
.btn-green:hover { box-shadow: var(--glow-green); transform: scale(1.03); }

.overlay {
  position: absolute;
  inset: 0;
  background: #07080fcc;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 20px;
  z-index: 10;
}
.overlay h2 {
  font-family: 'Press Start 2P', monospace;
  font-size: clamp(14px, 3vw, 22px);
  color: var(--cyan);
  text-align: center;
  line-height: 1.6;
}
.overlay p {
  color: var(--dim);
  font-size: 14px;
  text-align: center;
  max-width: 400px;
  line-height: 1.6;
}

/* CPS specific */
#cps-display {
  font-family: 'Press Start 2P', monospace;
  font-size: clamp(40px, 10vw, 80px);
  color: var(--cyan);
  text-shadow: var(--glow-cyan);
  user-select: none;
}
#cps-btn-area {
  width: min(500px, 90vw);
  height: 180px;
  border: 2px solid var(--cyan);
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background .05s;
  font-family: 'Press Start 2P', monospace;
  font-size: 13px;
  color: var(--cyan);
  user-select: none;
  box-shadow: var(--glow-cyan);
}
#cps-btn-area:active { background: #00f5ff22; }
#cps-timer-bar {
  width: min(500px, 90vw);
  height: 8px;
  background: var(--bg3);
  border-radius: 4px;
  overflow: hidden;
  margin-top: 10px;
}
#cps-timer-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--cyan), var(--green));
  transition: width .1s linear;
  border-radius: 4px;
}
.cps-duration-select {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}
.cps-dur-btn {
  font-family: 'Press Start 2P', monospace;
  font-size: 10px;
  padding: 8px 16px;
  background: var(--bg3);
  border: 1px solid var(--card-border);
  color: var(--dim);
  border-radius: 6px;
  cursor: pointer;
}
.cps-dur-btn.active, .cps-dur-btn:hover {
  border-color: var(--cyan);
  color: var(--cyan);
  background: #00f5ff11;
}

/* Tetris */
#tetris-wrap { display: flex; gap: 24px; align-items: flex-start; }
#tetris-canvas { border: 2px solid var(--cyan); border-radius: 4px; }
#tetris-side {
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 100px;
}
.tetris-info-box {
  background: var(--bg3);
  border: 1px solid var(--card-border);
  border-radius: 8px;
  padding: 12px;
}
.tetris-info-box label {
  font-family: 'Press Start 2P', monospace;
  font-size: 8px;
  color: var(--dim);
  display: block;
  margin-bottom: 8px;
}
.tetris-info-box span {
  font-family: 'Press Start 2P', monospace;
  font-size: 14px;
  color: var(--cyan);
}

/* Dino */
#dino-canvas { border: 2px solid var(--green); border-radius: 4px; }

/* Zombie */
#zombie-canvas { border: 2px solid var(--red); border-radius: 4px; cursor: crosshair; }

/* Car */
#car-canvas { border: 2px solid var(--yellow); border-radius: 4px; }

/* Shooter */
#shooter-canvas { border: 2px solid var(--purple); border-radius: 4px; cursor: crosshair; }

/* Guess number */
#guess-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 20px;
  width: min(500px, 95vw);
}
.guess-box {
  background: var(--bg3);
  border: 1px solid var(--card-border);
  border-radius: 12px;
  padding: 20px;
  width: 100%;
}
.guess-box h3 {
  font-family: 'Press Start 2P', monospace;
  font-size: 11px;
  color: var(--purple);
  margin-bottom: 14px;
}
.guess-log {
  height: 150px;
  overflow-y: auto;
  font-size: 13px;
  line-height: 1.8;
  color: var(--dim);
  background: var(--bg);
  border-radius: 6px;
  padding: 10px;
}
.guess-log .entry-correct { color: var(--green); font-weight: 700; }
.guess-log .entry-high { color: var(--red); }
.guess-log .entry-low { color: var(--cyan); }
.guess-log .entry-sys { color: var(--yellow); }
input[type=number], input[type=text] {
  background: var(--bg);
  border: 1px solid var(--card-border);
  color: var(--text);
  padding: 10px 14px;
  border-radius: 6px;
  font-family: 'Exo 2', sans-serif;
  font-size: 15px;
  width: 100%;
  outline: none;
}
input[type=number]:focus, input[type=text]:focus { border-color: var(--cyan); }
.guess-row { display: flex; gap: 10px; width: 100%; }

/* Flappy */
#flappy-canvas { border: 2px solid var(--yellow); border-radius: 4px; cursor: pointer; }

/* Match memory */
#memory-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 10px;
  max-width: 380px;
}
.mem-card {
  width: 80px;
  height: 80px;
  background: var(--bg3);
  border: 2px solid var(--card-border);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  cursor: pointer;
  transition: transform .15s, border-color .15s;
  user-select: none;
}
.mem-card.flipped {
  background: #00f5ff11;
  border-color: var(--cyan);
  transform: scale(1.05);
}
.mem-card.matched {
  background: #39ff1411;
  border-color: var(--green);
  cursor: default;
}

/* Pong */
#pong-canvas { border: 2px solid var(--cyan); border-radius: 4px; }

/* Snake */
#snake-canvas { border: 2px solid var(--green); border-radius: 4px; }
</style>
</head>
<body>

<header>
  <div class="logo">ARCADE<span>HUB</span></div>
  <nav>
    <button class="active" onclick="showHub()">🏠 All Games</button>
  </nav>
</header>

<!-- HUB -->
<section id="hub">
  <div class="hub-title">— CHOOSE YOUR GAME —</div>
  <div class="games-grid">
    <div class="game-card" data-color="cyan" onclick="openGame('cps')">
      <span class="card-icon">🖱️</span>
      <div class="card-title">CPS TEST</div>
      <div class="card-desc">Click as fast as you can. Test your clicks per second over 1–10 seconds.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="purple" onclick="openGame('tetris')">
      <span class="card-icon">🧱</span>
      <div class="card-title">TETRIS</div>
      <div class="card-desc">Classic falling blocks. Clear lines, survive as long as you can.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="green" onclick="openGame('dino')">
      <span class="card-icon">🦕</span>
      <div class="card-title">DINO RUN</div>
      <div class="card-desc">Jump over cacti and duck under pterodactyls. Endless runner.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="red" onclick="openGame('zombie')">
      <span class="card-icon">🧟</span>
      <div class="card-title">ZOMBIE SHOOTER</div>
      <div class="card-desc">Survive waves of zombies. Click to aim and shoot before they reach you.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="yellow" onclick="openGame('car')">
      <span class="card-icon">🚗</span>
      <div class="card-title">CAR SIMULATOR</div>
      <div class="card-desc">Drive on an endless road, dodge traffic, survive as long as possible.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="purple" onclick="openGame('shooter')">
      <span class="card-icon">🔫</span>
      <div class="card-title">3D SHOOTER</div>
      <div class="card-desc">First-person arena shooter vs smart AI bots. WASD + mouse to play.</div>
      <span class="card-badge">VS BOTS</span>
    </div>
    <div class="game-card" data-color="green" onclick="openGame('guess')">
      <span class="card-icon">🔢</span>
      <div class="card-title">GUESS THE NUMBER</div>
      <div class="card-desc">One player picks a number, others guess. Higher/lower hints guide the game.</div>
      <span class="card-badge">MULTIPLAYER</span>
    </div>
    <div class="game-card" data-color="yellow" onclick="openGame('flappy')">
      <span class="card-icon">🐦</span>
      <div class="card-title">FLAPPY BIRD</div>
      <div class="card-desc">Tap to flap through the pipes. How far can you go?</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="cyan" onclick="openGame('memory')">
      <span class="card-icon">🃏</span>
      <div class="card-title">MEMORY MATCH</div>
      <div class="card-desc">Flip cards and find matching emoji pairs. Test your memory.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="green" onclick="openGame('snake')">
      <span class="card-icon">🐍</span>
      <div class="card-title">SNAKE</div>
      <div class="card-desc">Classic snake. Eat apples, grow longer, don't hit the walls or yourself.</div>
      <span class="card-badge">SOLO</span>
    </div>
    <div class="game-card" data-color="cyan" onclick="openGame('pong')">
      <span class="card-icon">🏓</span>
      <div class="card-title">PONG</div>
      <div class="card-desc">Classic pong vs AI. First to 7 points wins.</div>
      <span class="card-badge">VS AI</span>
    </div>
  </div>
</section>

<!-- ═══════════ CPS TEST ═══════════ -->
<div class="screen" id="screen-cps">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('cps')">◀ BACK</button>
    <span class="screen-title">CPS TEST</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:20px;">
    <div class="cps-duration-select" id="cps-dur-select">
      <button class="cps-dur-btn active" onclick="setCpsDur(1,this)">1s</button>
      <button class="cps-dur-btn" onclick="setCpsDur(2,this)">2s</button>
      <button class="cps-dur-btn" onclick="setCpsDur(5,this)">5s</button>
      <button class="cps-dur-btn" onclick="setCpsDur(10,this)">10s</button>
    </div>
    <div id="cps-display">0.0</div>
    <div id="cps-btn-area" onclick="cpsClick()">CLICK HERE!</div>
    <div id="cps-timer-bar"><div id="cps-timer-fill" style="width:100%"></div></div>
    <div style="font-size:13px;color:var(--dim);">Best: <span id="cps-best" style="color:var(--cyan)">0.0</span> CPS</div>
  </div>
</div>

<!-- ═══════════ TETRIS ═══════════ -->
<div class="screen" id="screen-tetris">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('tetris')">◀ BACK</button>
    <span class="screen-title">TETRIS</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">← → move &nbsp; ↑ rotate &nbsp; ↓ soft drop &nbsp; SPACE hard drop</span>
  </div>
  <div class="screen-body" style="flex-direction:row;justify-content:center;align-items:flex-start;gap:24px;padding-top:20px;overflow:auto;">
    <canvas id="tetris-canvas" width="240" height="480"></canvas>
    <div id="tetris-side">
      <div class="tetris-info-box"><label>SCORE</label><span id="tet-score">0</span></div>
      <div class="tetris-info-box"><label>LEVEL</label><span id="tet-level">1</span></div>
      <div class="tetris-info-box"><label>LINES</label><span id="tet-lines">0</span></div>
      <div class="tetris-info-box"><label>NEXT</label><canvas id="tetris-next" width="80" height="80"></canvas></div>
    </div>
  </div>
</div>

<!-- ═══════════ DINO ═══════════ -->
<div class="screen" id="screen-dino">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('dino')">◀ BACK</button>
    <span class="screen-title">DINO RUN</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">SPACE / Click to jump &nbsp; ↓ to duck</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <div class="score-bar">
      <div class="score-item">SCORE <span id="dino-score">0</span></div>
      <div class="score-item">BEST <span id="dino-best">0</span></div>
    </div>
    <canvas id="dino-canvas" width="800" height="250" style="max-width:95vw;"></canvas>
  </div>
</div>

<!-- ═══════════ ZOMBIE ═══════════ -->
<div class="screen" id="screen-zombie">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('zombie')">◀ BACK</button>
    <span class="screen-title">ZOMBIE SHOOTER</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">Click to shoot</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <div class="score-bar">
      <div class="score-item">WAVE <span id="zom-wave">1</span></div>
      <div class="score-item">KILLS <span id="zom-kills">0</span></div>
      <div class="score-item">HP <span id="zom-hp" style="color:var(--red)">100</span></div>
      <div class="score-item">AMMO <span id="zom-ammo">30</span></div>
    </div>
    <canvas id="zombie-canvas" width="700" height="400" style="max-width:95vw;"></canvas>
  </div>
</div>

<!-- ═══════════ CAR ═══════════ -->
<div class="screen" id="screen-car">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('car')">◀ BACK</button>
    <span class="screen-title">CAR SIMULATOR</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">← → or A D to steer</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <div class="score-bar">
      <div class="score-item">DIST <span id="car-dist">0</span>m</div>
      <div class="score-item">SPEED <span id="car-speed">0</span></div>
      <div class="score-item">BEST <span id="car-best">0</span>m</div>
    </div>
    <canvas id="car-canvas" width="420" height="560" style="max-width:95vw;max-height:calc(100vh - 160px);"></canvas>
  </div>
</div>

<!-- ═══════════ SHOOTER ═══════════ -->
<div class="screen" id="screen-shooter">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('shooter')">◀ BACK</button>
    <span class="screen-title">3D SHOOTER</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">WASD move · Mouse aim · Click shoot · Click canvas to lock cursor</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:0;padding:0;">
    <canvas id="shooter-canvas" style="width:100%;height:calc(100vh - 60px);display:block;"></canvas>
  </div>
</div>

<!-- ═══════════ GUESS ═══════════ -->
<div class="screen" id="screen-guess">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('guess')">◀ BACK</button>
    <span class="screen-title">GUESS THE NUMBER</span>
  </div>
  <div class="screen-body" style="justify-content:flex-start;overflow-y:auto;">
    <div id="guess-wrap">
      <div id="guess-setup-box" class="guess-box">
        <h3>SETUP GAME</h3>
        <p style="color:var(--dim);font-size:13px;margin-bottom:14px;">Play locally — one player sets the number, others take turns guessing.</p>
        <div style="display:flex;flex-direction:column;gap:10px;">
          <div>
            <label style="font-size:12px;color:var(--dim);display:block;margin-bottom:6px;">Secret number (1–1000)</label>
            <input type="number" id="guess-secret" min="1" max="1000" placeholder="e.g. 437">
          </div>
          <div>
            <label style="font-size:12px;color:var(--dim);display:block;margin-bottom:6px;">Number of guessers</label>
            <input type="number" id="guess-players" min="1" max="8" value="2">
          </div>
          <div id="guess-player-names"></div>
          <button class="btn btn-cyan" style="margin-top:8px;" onclick="startGuess()">START GAME</button>
        </div>
      </div>
      <div id="guess-game-box" class="guess-box" style="display:none;">
        <h3>GUESSING — <span id="guess-current-player" style="color:var(--cyan)">P1</span></h3>
        <div class="guess-log" id="guess-log"></div>
        <div style="margin-top:12px;display:flex;flex-direction:column;gap:10px;">
          <div class="guess-row">
            <input type="number" id="guess-input" min="1" max="1000" placeholder="Your guess (1-1000)" onkeydown="if(event.key==='Enter')submitGuess()">
            <button class="btn btn-cyan" onclick="submitGuess()" style="white-space:nowrap;padding:10px 18px;">GUESS</button>
          </div>
        </div>
        <div id="guess-range" style="color:var(--dim);font-size:13px;margin-top:10px;">Range: 1 – 1000</div>
        <button class="btn btn-green" style="margin-top:14px;font-size:9px;" onclick="resetGuess()">NEW GAME</button>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════ FLAPPY ═══════════ -->
<div class="screen" id="screen-flappy">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('flappy')">◀ BACK</button>
    <span class="screen-title">FLAPPY BIRD</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">Space / Click to flap</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <div class="score-bar">
      <div class="score-item">SCORE <span id="flap-score">0</span></div>
      <div class="score-item">BEST <span id="flap-best">0</span></div>
    </div>
    <canvas id="flappy-canvas" width="380" height="520" style="max-width:95vw;max-height:calc(100vh - 160px);"></canvas>
  </div>
</div>

<!-- ═══════════ MEMORY ═══════════ -->
<div class="screen" id="screen-memory">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('memory')">◀ BACK</button>
    <span class="screen-title">MEMORY MATCH</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:20px;">
    <div class="score-bar">
      <div class="score-item">MOVES <span id="mem-moves">0</span></div>
      <div class="score-item">PAIRS <span id="mem-pairs">0</span>/8</div>
    </div>
    <div id="memory-grid"></div>
    <button class="btn btn-cyan" onclick="initMemory()" style="font-size:9px;">SHUFFLE & RESTART</button>
  </div>
</div>

<!-- ═══════════ PONG ═══════════ -->
<div class="screen" id="screen-pong">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('pong')">◀ BACK</button>
    <span class="screen-title">PONG</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">W/S or ↑/↓ to move your paddle</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <canvas id="pong-canvas" width="600" height="400" style="max-width:95vw;"></canvas>
  </div>
</div>

<!-- ═══════════ SNAKE ═══════════ -->
<div class="screen" id="screen-snake">
  <div class="screen-header">
    <button class="back-btn" onclick="closeGame('snake')">◀ BACK</button>
    <span class="screen-title">SNAKE</span>
    <span style="color:var(--dim);font-size:12px;margin-left:auto;">Arrow keys to move</span>
  </div>
  <div class="screen-body" style="justify-content:center;gap:14px;">
    <div class="score-bar">
      <div class="score-item">SCORE <span id="snake-score">0</span></div>
      <div class="score-item">BEST <span id="snake-best">0</span></div>
    </div>
    <canvas id="snake-canvas" width="400" height="400" style="max-width:95vw;"></canvas>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════════════
//  NAVIGATION
// ══════════════════════════════════════════════════════════
let currentGame = null;
const gameCleanups = {};

function openGame(id) {
  document.getElementById('hub').style.display = 'none';
  document.getElementById('screen-' + id).classList.add('active');
  currentGame = id;
  if (gameInits[id]) gameInits[id]();
}
function closeGame(id) {
  document.getElementById('screen-' + id).classList.remove('active');
  document.getElementById('hub').style.display = 'block';
  if (gameCleanups[id]) gameCleanups[id]();
  currentGame = null;
}
function showHub() {
  if (currentGame) closeGame(currentGame);
}

const gameInits = {};

// ══════════════════════════════════════════════════════════
//  CPS TEST
// ══════════════════════════════════════════════════════════
let cpsClicks=0, cpsDuration=1, cpsTimer=null, cpsRunning=false, cpsBest=0, cpsRemain=0;

function setCpsDur(d, btn){
  cpsDuration=d;
  document.querySelectorAll('.cps-dur-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  if(!cpsRunning){ document.getElementById('cps-display').textContent='0.0'; document.getElementById('cps-timer-fill').style.width='100%'; }
}

function cpsClick(){
  if(!cpsRunning){
    cpsRunning=true; cpsClicks=1; cpsRemain=cpsDuration;
    document.getElementById('cps-btn-area').textContent='KEEP CLICKING!';
    const start=Date.now();
    cpsTimer=setInterval(()=>{
      const elapsed=(Date.now()-start)/1000;
      const remain=cpsDuration-elapsed;
      cpsRemain=remain;
      document.getElementById('cps-timer-fill').style.width=(remain/cpsDuration*100)+'%';
      if(remain<=0){
        clearInterval(cpsTimer); cpsRunning=false;
        const result=(cpsClicks/cpsDuration).toFixed(1);
        document.getElementById('cps-display').textContent=result;
        if(parseFloat(result)>cpsBest){ cpsBest=parseFloat(result); document.getElementById('cps-best').textContent=result; }
        document.getElementById('cps-btn-area').textContent='CLICK TO TRY AGAIN!';
        document.getElementById('cps-timer-fill').style.width='100%';
      } else {
        document.getElementById('cps-display').textContent=(cpsClicks/elapsed).toFixed(1);
      }
    },50);
  } else { cpsClicks++; }
}

gameCleanups['cps']=()=>{ clearInterval(cpsTimer); cpsRunning=false; };

// ══════════════════════════════════════════════════════════
//  TETRIS
// ══════════════════════════════════════════════════════════
gameInits['tetris']=()=>{ initTetris(); };
gameCleanups['tetris']=()=>{ if(tetRaf) cancelAnimationFrame(tetRaf); };

const TW=24, TH=24, TCOLS=10, TROWS=20;
let tetCtx, tetNextCtx, tetBoard, tetPiece, tetNext, tetScore=0, tetLevel=1, tetLines=0, tetRaf, tetLastTime=0, tetDropCounter=0, tetRunning=false;

const TCOLORS=['#00f5ff','#bf5fff','#39ff14','#ff3d3d','#ffe135','#ff8c00','#ff69b4'];
const TPIECES=[
  [[1,1,1,1]],
  [[1,1],[1,1]],
  [[0,1,0],[1,1,1]],
  [[1,0,0],[1,1,1]],
  [[0,0,1],[1,1,1]],
  [[0,1,1],[1,1,0]],
  [[1,1,0],[0,1,1]],
];

function initTetris(){
  const canvas=document.getElementById('tetris-canvas');
  tetCtx=canvas.getContext('2d');
  tetNextCtx=document.getElementById('tetris-next').getContext('2d');
  tetBoard=Array.from({length:TROWS},()=>Array(TCOLS).fill(0));
  tetScore=0; tetLevel=1; tetLines=0;
  document.getElementById('tet-score').textContent=0;
  document.getElementById('tet-level').textContent=1;
  document.getElementById('tet-lines').textContent=0;
  tetPiece=newTetPiece(); tetNext=newTetPiece();
  tetRunning=true;
  if(tetRaf) cancelAnimationFrame(tetRaf);
  tetLastTime=0; tetDropCounter=0;
  tetRaf=requestAnimationFrame(tetLoop);
}

function newTetPiece(){
  const idx=Math.floor(Math.random()*TPIECES.length);
  return { shape:TPIECES[idx].map(r=>[...r]), color:TCOLORS[idx], x:Math.floor(TCOLS/2)-1, y:0 };
}

function tetLoop(ts){
  if(!tetRunning){return;}
  const delta=ts-tetLastTime; tetLastTime=ts;
  tetDropCounter+=delta;
  const dropInterval=Math.max(100, 800-tetLevel*70);
  if(tetDropCounter>dropInterval){ tetDropCounter=0; tetMoveDown(); }
  drawTetris();
  tetRaf=requestAnimationFrame(tetLoop);
}

function tetMoveDown(){
  tetPiece.y++;
  if(tetCollide()){ tetPiece.y--; tetLock(); }
}

function tetCollide(p=tetPiece){
  for(let r=0;r<p.shape.length;r++) for(let c=0;c<p.shape[r].length;c++){
    if(p.shape[r][c]&&(p.y+r>=TROWS||p.x+c<0||p.x+c>=TCOLS||tetBoard[p.y+r]?.[p.x+c])) return true;
  }
  return false;
}

function tetLock(){
  tetPiece.shape.forEach((row,r)=>row.forEach((v,c)=>{ if(v) tetBoard[tetPiece.y+r][tetPiece.x+c]=tetPiece.color; }));
  let cleared=0;
  for(let r=TROWS-1;r>=0;r--){
    if(tetBoard[r].every(v=>v)){ tetBoard.splice(r,1); tetBoard.unshift(Array(TCOLS).fill(0)); cleared++; r++; }
  }
  if(cleared){ tetLines+=cleared; tetScore+=cleared*100*tetLevel; tetLevel=Math.floor(tetLines/10)+1; document.getElementById('tet-score').textContent=tetScore; document.getElementById('tet-level').textContent=tetLevel; document.getElementById('tet-lines').textContent=tetLines; }
  tetPiece=tetNext; tetNext=newTetPiece();
  if(tetCollide()){ tetBoard=Array.from({length:TROWS},()=>Array(TCOLS).fill(0)); tetScore=0; tetLevel=1; tetLines=0; document.getElementById('tet-score').textContent=0; document.getElementById('tet-level').textContent=1; document.getElementById('tet-lines').textContent=0; }
}

function drawTetris(){
  tetCtx.fillStyle='#07080f'; tetCtx.fillRect(0,0,TCOLS*TW,TROWS*TH);
  // grid
  tetCtx.strokeStyle='#1e2a40'; tetCtx.lineWidth=0.5;
  for(let r=0;r<TROWS;r++) for(let c=0;c<TCOLS;c++){ tetCtx.strokeRect(c*TW,r*TH,TW,TH); }
  // board
  tetBoard.forEach((row,r)=>row.forEach((v,c)=>{ if(v){ tetCtx.fillStyle=v; tetCtx.fillRect(c*TW+1,r*TH+1,TW-2,TH-2); } }));
  // ghost
  const ghost={...tetPiece,shape:tetPiece.shape.map(r=>[...r])};
  while(!tetCollide(ghost)) ghost.y++;
  ghost.y--;
  ghost.shape.forEach((row,r)=>row.forEach((v,c)=>{ if(v){ tetCtx.fillStyle='#ffffff22'; tetCtx.fillRect((ghost.x+c)*TW+1,(ghost.y+r)*TH+1,TW-2,TH-2); } }));
  // piece
  tetPiece.shape.forEach((row,r)=>row.forEach((v,c)=>{ if(v){ tetCtx.fillStyle=tetPiece.color; tetCtx.fillRect((tetPiece.x+c)*TW+1,(tetPiece.y+r)*TH+1,TW-2,TH-2); } }));
  // next
  tetNextCtx.fillStyle='#121828'; tetNextCtx.fillRect(0,0,80,80);
  const off=[40-(tetNext.shape[0].length*12/2),40-(tetNext.shape.length*12/2)];
  tetNext.shape.forEach((row,r)=>row.forEach((v,c)=>{ if(v){ tetNextCtx.fillStyle=tetNext.color; tetNextCtx.fillRect(off[0]+c*12,off[1]+r*12,10,10); } }));
}

function tetRotate(){ const orig=tetPiece.shape; tetPiece.shape=tetPiece.shape[0].map((_,i)=>tetPiece.shape.map(r=>r[i]).reverse()); if(tetCollide()) tetPiece.shape=orig; }
function tetHardDrop(){ while(!tetCollide()) tetPiece.y++; tetPiece.y--; tetLock(); }

document.addEventListener('keydown',e=>{
  if(currentGame!=='tetris'||!tetRunning) return;
  if(e.key==='ArrowLeft'){ tetPiece.x--; if(tetCollide()) tetPiece.x++; }
  else if(e.key==='ArrowRight'){ tetPiece.x++; if(tetCollide()) tetPiece.x--; }
  else if(e.key==='ArrowDown'){ tetMoveDown(); }
  else if(e.key==='ArrowUp'){ tetRotate(); }
  else if(e.key===' '){ e.preventDefault(); tetHardDrop(); }
});

// ══════════════════════════════════════════════════════════
//  DINO RUN
// ══════════════════════════════════════════════════════════
gameInits['dino']=()=>initDino();
gameCleanups['dino']=()=>{ if(dinoRaf) cancelAnimationFrame(dinoRaf); dinoRunning=false; };

let dinoCtx, dinoRaf, dinoRunning=false;
let dino={x:80,y:0,vy:0,w:40,h:50,ducking:false,duckH:28};
let dinoObstacles=[], dinoScore=0, dinoBest=0, dinoSpeed=0, dinoFrame=0, dinoAlive=false;
let dinoPterodactyls=[];

function initDino(){
  dinoCtx=document.getElementById('dino-canvas').getContext('2d');
  resetDino();
  if(dinoRaf) cancelAnimationFrame(dinoRaf);
  dinoRaf=requestAnimationFrame(dinoFrame2);
}

function resetDino(){
  dino.y=0; dino.vy=0; dino.ducking=false;
  dinoObstacles=[]; dinoPterodactyls=[]; dinoScore=0; dinoSpeed=5; dinoFrame=0; dinoAlive=false;
  document.getElementById('dino-score').textContent=0;
}

let dinoPrevTime=0;
function dinoFrame2(ts){
  if(!dinoRunning&&currentGame==='dino'){} 
  const dt=Math.min((ts-dinoPrevTime)/16.7,3); dinoPrevTime=ts;
  updateDino(dt);
  drawDino();
  dinoRaf=requestAnimationFrame(dinoFrame2);
}

const DINO_GROUND=185;
function updateDino(dt){
  if(!dinoAlive) return;
  dinoFrame++;
  dino.vy+=0.6*dt;
  dino.y+=dino.vy*dt;
  if(dino.y>=0){ dino.y=0; dino.vy=0; }
  dinoSpeed=5+dinoFrame/800;
  dinoScore=Math.floor(dinoFrame/5);
  document.getElementById('dino-score').textContent=dinoScore;
  // obstacles
  if(Math.random()<0.012&&(dinoObstacles.length===0||dinoObstacles[dinoObstacles.length-1].x<580)){
    const h=30+Math.random()*40; dinoObstacles.push({x:800,w:20+Math.random()*20,h,y:0});
  }
  dinoObstacles.forEach(o=>{ o.x-=dinoSpeed*dt; });
  dinoObstacles=dinoObstacles.filter(o=>o.x>-50);
  // pterodactyls
  if(dinoFrame>500&&Math.random()<0.004&&(dinoPterodactyls.length===0||dinoPterodactyls[dinoPterodactyls.length-1].x<600)){
    const flyY=[-60,-30,-80][Math.floor(Math.random()*3)];
    dinoPterodactyls.push({x:800,y:flyY,w:40,h:20,flap:0});
  }
  dinoPterodactyls.forEach(p=>{ p.x-=dinoSpeed*dt*1.1; p.flap++; });
  dinoPterodactyls=dinoPterodactyls.filter(p=>p.x>-60);
  // collision
  const dh=dino.ducking?dino.duckH:dino.h;
  const dy_top=DINO_GROUND+dino.y+(dino.ducking?dino.h-dino.duckH:0);
  for(let o of dinoObstacles){
    if(dino.x+30>o.x&&dino.x+10<o.x+o.w&&dy_top+dh-10>DINO_GROUND-o.h){ dinoAlive=false; if(dinoScore>dinoBest){dinoBest=dinoScore;document.getElementById('dino-best').textContent=dinoBest;} return; }
  }
  for(let p of dinoPterodactyls){
    const py=DINO_GROUND+p.y;
    if(dino.x+30>p.x&&dino.x+10<p.x+p.w&&dy_top<py+p.h&&dy_top+dh-5>py){ dinoAlive=false; if(dinoScore>dinoBest){dinoBest=dinoScore;document.getElementById('dino-best').textContent=dinoBest;} return; }
  }
}

function drawDino(){
  const c=dinoCtx; const W=800,H=250;
  c.fillStyle='#07080f'; c.fillRect(0,0,W,H);
  // ground
  c.strokeStyle='#39ff14'; c.lineWidth=2; c.beginPath(); c.moveTo(0,DINO_GROUND+2); c.lineTo(W,DINO_GROUND+2); c.stroke();
  // score
  c.fillStyle='#39ff14'; c.font='14px "Press Start 2P"'; c.fillText('SCORE '+dinoScore,600,30);
  if(!dinoAlive){
    c.fillStyle='#ffffff88'; c.font='20px "Press Start 2P"'; c.fillText(dinoAlive===false&&dinoFrame>0?'GAME OVER':'',290,100);
    c.font='13px "Press Start 2P"'; c.fillText('SPACE to start',300,135);
    return;
  }
  // dino body
  const dh=dino.ducking?dino.duckH:dino.h;
  const dx=dino.x, dy=DINO_GROUND-dh+dino.y;
  c.fillStyle='#39ff14';
  c.fillRect(dx,dy,dino.w,dh);
  // eye
  c.fillStyle='#07080f'; c.fillRect(dx+28,dy+6,6,6);
  // legs (animated)
  if(!dino.ducking){ const leg=Math.floor(dinoFrame/5)%2; c.fillRect(dx+8+leg*14,DINO_GROUND,8,10); c.fillRect(dx+22-leg*14,DINO_GROUND,8,10); }
  // obstacles
  c.fillStyle='#ff3d3d';
  dinoObstacles.forEach(o=>{ c.fillRect(o.x,DINO_GROUND-o.h,o.w,o.h); });
  // pterodactyls
  c.fillStyle='#bf5fff';
  dinoPterodactyls.forEach(p=>{
    const py=DINO_GROUND+p.y;
    c.fillRect(p.x,py,p.w,p.h);
    const flap=Math.floor(p.flap/8)%2;
    c.fillRect(p.x+8,py-(flap?10:0),24,8);
  });
  // clouds
  c.fillStyle='#1e2a40';
  for(let i=0;i<3;i++){ const cx=(200+i*250-(dinoFrame*0.5)%800+800)%800; c.fillRect(cx,30+i*20,70,20); }
}

document.addEventListener('keydown',e=>{
  if(currentGame!=='dino') return;
  if(e.code==='Space'||e.code==='ArrowUp'){ e.preventDefault(); dinoPressJump(); }
  if(e.code==='ArrowDown'){ dino.ducking=true; }
});
document.addEventListener('keyup',e=>{ if(e.code==='ArrowDown') dino.ducking=false; });
document.getElementById('dino-canvas').addEventListener('click',dinoPressJump);

function dinoPressJump(){
  if(!dinoAlive){ dinoAlive=true; dinoFrame=0; return; }
  if(dino.y===0) dino.vy=-12;
}

// ══════════════════════════════════════════════════════════
//  ZOMBIE SHOOTER
// ══════════════════════════════════════════════════════════
gameInits['zombie']=initZombie;
gameCleanups['zombie']=()=>{ if(zombieRaf) cancelAnimationFrame(zombieRaf); zombieRunning=false; };

let zombieCtx, zombieRaf, zombieRunning=false;
let zombies=[], bullets=[], particles=[];
let zomScore=0, zomHP=100, zomAmmo=30, zomWave=1, zomKills=0;
let playerX=350, playerY=350;
let mouseX=350, mouseY=200;
let zomAlive=false;

function initZombie(){
  zombieCtx=document.getElementById('zombie-canvas').getContext('2d');
  const c=document.getElementById('zombie-canvas');
  c.addEventListener('mousemove',e=>{ const r=c.getBoundingClientRect(); mouseX=(e.clientX-r.left)*(700/r.width); mouseY=(e.clientY-r.top)*(400/r.height); });
  c.addEventListener('click',zomShoot);
  resetZombie();
  if(zombieRaf) cancelAnimationFrame(zombieRaf);
  zombieRunning=true;
  zombieRaf=requestAnimationFrame(zombieLoop);
}

function resetZombie(){
  zombies=[]; bullets=[]; particles=[];
  zomHP=100; zomAmmo=30; zomWave=1; zomKills=0;
  playerX=350; playerY=350;
  spawnZombies(); zomAlive=true;
  document.getElementById('zom-wave').textContent=zomWave;
  document.getElementById('zom-kills').textContent=0;
  document.getElementById('zom-hp').textContent=100;
  document.getElementById('zom-ammo').textContent=30;
}

function spawnZombies(){
  const count=zomWave*5;
  for(let i=0;i<count;i++){
    const side=Math.floor(Math.random()*4);
    let x,y;
    if(side===0){x=Math.random()*700;y=-30;}
    else if(side===1){x=730;y=Math.random()*400;}
    else if(side===2){x=Math.random()*700;y=430;}
    else{x=-30;y=Math.random()*400;}
    zombies.push({x,y,hp:2+zomWave,maxHp:2+zomWave,speed:0.8+zomWave*0.15,w:30,h:40});
  }
}

function zomShoot(e){
  if(!zomAlive) return;
  if(zomAmmo<=0) return;
  zomAmmo--;
  document.getElementById('zom-ammo').textContent=zomAmmo;
  const c=document.getElementById('zombie-canvas'); const r=c.getBoundingClientRect();
  const mx=(e.clientX-r.left)*(700/r.width), my=(e.clientY-r.top)*(400/r.height);
  const dx=mx-playerX, dy=my-playerY;
  const len=Math.sqrt(dx*dx+dy*dy)||1;
  bullets.push({x:playerX,y:playerY,vx:dx/len*12,vy:dy/len*12,life:60});
  if(zomAmmo===0) setTimeout(()=>{ zomAmmo=30; document.getElementById('zom-ammo').textContent=30; },2000);
}

let zomPrevT=0;
function zombieLoop(ts){
  if(!zombieRunning||currentGame!=='zombie') return;
  const dt=Math.min((ts-zomPrevT)/16.7,3); zomPrevT=ts;
  updateZombie(dt);
  drawZombie();
  zombieRaf=requestAnimationFrame(zombieLoop);
}

function updateZombie(dt){
  if(!zomAlive) return;
  bullets.forEach(b=>{ b.x+=b.vx*dt; b.y+=b.vy*dt; b.life-=dt; });
  bullets=bullets.filter(b=>b.life>0&&b.x>-10&&b.x<710&&b.y>-10&&b.y<410);
  zombies.forEach(z=>{
    const dx=playerX-z.x, dy=playerY-z.y, len=Math.sqrt(dx*dx+dy*dy)||1;
    z.x+=dx/len*z.speed*dt; z.y+=dy/len*z.speed*dt;
    if(Math.abs(dx)<20&&Math.abs(dy)<25){ zomHP-=0.3*dt; document.getElementById('zom-hp').textContent=Math.max(0,Math.floor(zomHP)); }
  });
  // bullet-zombie
  bullets=bullets.filter(b=>{
    for(let i=zombies.length-1;i>=0;i--){
      const z=zombies[i];
      if(b.x>z.x-15&&b.x<z.x+15&&b.y>z.y-20&&b.y<z.y+20){
        z.hp--; for(let p=0;p<5;p++) particles.push({x:z.x,y:z.y,vx:(Math.random()-0.5)*4,vy:(Math.random()-0.5)*4,life:20,c:'#ff3d3d'});
        if(z.hp<=0){ zombies.splice(i,1); zomKills++; document.getElementById('zom-kills').textContent=zomKills; }
        return false;
      }
    }
    return true;
  });
  particles.forEach(p=>{ p.x+=p.vx*dt; p.y+=p.vy*dt; p.life-=dt; });
  particles=particles.filter(p=>p.life>0);
  if(zombies.length===0){ zomWave++; document.getElementById('zom-wave').textContent=zomWave; spawnZombies(); }
  if(zomHP<=0){ zomAlive=false; }
}

function drawZombie(){
  const c=zombieCtx;
  c.fillStyle='#07080f'; c.fillRect(0,0,700,400);
  // grass
  c.fillStyle='#0d2010'; c.fillRect(0,0,700,400);
  for(let gx=0;gx<700;gx+=40) for(let gy=0;gy<400;gy+=40){ if((gx/40+gy/40)%2===0) c.fillStyle='#0d1f10'; else c.fillStyle='#0a1b0d'; c.fillRect(gx,gy,40,40); }
  // bullets
  bullets.forEach(b=>{ c.fillStyle='#ffe135'; c.beginPath(); c.arc(b.x,b.y,4,0,Math.PI*2); c.fill(); });
  // zombies
  zombies.forEach(z=>{
    const pct=z.hp/z.maxHp;
    c.fillStyle='#2d6b30'; c.fillRect(z.x-15,z.y-20,30,40);
    c.fillStyle='#5daa60'; c.fillRect(z.x-10,z.y-30,20,18);
    // HP bar
    c.fillStyle='#333'; c.fillRect(z.x-15,z.y-38,30,4);
    c.fillStyle=pct>0.5?'#39ff14':'#ff3d3d'; c.fillRect(z.x-15,z.y-38,30*pct,4);
  });
  // particles
  particles.forEach(p=>{ c.globalAlpha=p.life/20; c.fillStyle=p.c; c.fillRect(p.x-2,p.y-2,4,4); });
  c.globalAlpha=1;
  // player
  c.fillStyle='#00f5ff'; c.fillRect(playerX-15,playerY-20,30,40);
  c.fillStyle='#ffffff'; c.fillRect(playerX-6,playerY-28,12,14);
  // aim line
  const dx=mouseX-playerX, dy=mouseY-playerY, len=Math.sqrt(dx*dx+dy*dy)||1;
  c.strokeStyle='#ffffff33'; c.lineWidth=1; c.setLineDash([4,4]);
  c.beginPath(); c.moveTo(playerX,playerY); c.lineTo(playerX+dx/len*50,playerY+dy/len*50); c.stroke();
  c.setLineDash([]);
  // HP bar player
  const hpW=160; c.fillStyle='#333'; c.fillRect(10,10,hpW,10); c.fillStyle='#ff3d3d'; c.fillRect(10,10,hpW*(zomHP/100),10);
  if(!zomAlive){
    c.fillStyle='#07080fcc'; c.fillRect(0,0,700,400);
    c.fillStyle='#ff3d3d'; c.font='28px "Press Start 2P"'; c.fillText('GAME OVER',200,180);
    c.fillStyle='#aaa'; c.font='14px "Press Start 2P"'; c.fillText('Kills: '+zomKills,290,230); c.fillText('Click to restart',230,270);
  }
}
document.getElementById('zombie-canvas').addEventListener('click',e=>{ if(!zomAlive) resetZombie(); });

// ══════════════════════════════════════════════════════════
//  CAR SIMULATOR
// ══════════════════════════════════════════════════════════
gameInits['car']=initCar;
gameCleanups['car']=()=>{ if(carRaf) cancelAnimationFrame(carRaf); carRunning=false; };

let carCtx, carRaf, carRunning=false;
let carX=210, carVX=0, carSpeed=3, carDist=0, carBest=0, carAlive=false;
let carTraffic=[], carLanes=[70,140,210,280,350], carFrame2=0;
const CAR_W=35,CAR_H=70;

function initCar(){
  carCtx=document.getElementById('car-canvas').getContext('2d');
  resetCar();
  if(carRaf) cancelAnimationFrame(carRaf);
  carRunning=true;
  carRaf=requestAnimationFrame(carLoop);
}

function resetCar(){
  carX=210; carVX=0; carSpeed=3; carDist=0; carTraffic=[]; carFrame2=0; carAlive=true;
  document.getElementById('car-dist').textContent=0;
  document.getElementById('car-speed').textContent=0;
}

const carKeys={};
document.addEventListener('keydown',e=>{ carKeys[e.key]=true; });
document.addEventListener('keyup',e=>{ carKeys[e.key]=false; });

let carPrevT=0, carRoadY=0;
function carLoop(ts){
  if(!carRunning||currentGame!=='car') return;
  const dt=Math.min((ts-carPrevT)/16.7,3); carPrevT=ts;
  updateCar(dt);
  drawCar();
  carRaf=requestAnimationFrame(carLoop);
}

function updateCar(dt){
  if(!carAlive) return;
  carFrame2++;
  if(carKeys['ArrowLeft']||carKeys['a']||carKeys['A']) carVX-=0.4*dt;
  if(carKeys['ArrowRight']||carKeys['d']||carKeys['D']) carVX+=0.4*dt;
  carVX*=0.88;
  carX+=carVX*dt;
  carX=Math.max(35,Math.min(385,carX));
  carSpeed=3+carFrame2/500;
  carDist=Math.floor(carFrame2/3);
  document.getElementById('car-dist').textContent=carDist;
  document.getElementById('car-speed').textContent=Math.floor(carSpeed*20));
  carRoadY=(carRoadY+carSpeed*dt)%80;
  // spawn traffic
  if(carFrame2%80===0){
    const lane=carLanes[Math.floor(Math.random()*5)];
    const color=['#ff3d3d','#ffe135','#bf5fff','#39ff14','#00f5ff'][Math.floor(Math.random()*5)];
    carTraffic.push({x:lane,y:-80,color});
  }
  carTraffic.forEach(t=>t.y+=carSpeed*dt*2.5);
  carTraffic=carTraffic.filter(t=>t.y<640);
  // collision
  for(let t of carTraffic){
    if(Math.abs(t.x-carX)<CAR_W-5&&t.y+CAR_H>440&&t.y<560){ carAlive=false; if(carDist>carBest){carBest=carDist;document.getElementById('car-best').textContent=carBest;} return; }
  }
}

function drawCar(){
  const c=carCtx; c.fillStyle='#07080f'; c.fillRect(0,0,420,560);
  // road
  c.fillStyle='#1a1f2e'; c.fillRect(30,0,360,560);
  // lane markings
  c.strokeStyle='#ffe13544'; c.lineWidth=3; c.setLineDash([40,40]);
  for(let lx of [100,170,250,320]){ c.beginPath(); c.moveTo(lx,-carRoadY+80); for(let y=0;y<640;y+=80) c.lineTo(lx,y-carRoadY); c.stroke(); }
  c.setLineDash([]);
  // road edges
  c.strokeStyle='#ffffff66'; c.lineWidth=4; c.setLineDash([]);
  c.beginPath(); c.moveTo(30,0); c.lineTo(30,560); c.stroke();
  c.beginPath(); c.moveTo(390,0); c.lineTo(390,560); c.stroke();
  // traffic
  carTraffic.forEach(t=>{ drawCarShape(c,t.x,t.y,t.color,false); });
  // player
  drawCarShape(c,carX,490,'#00f5ff',true);
  if(!carAlive){
    c.fillStyle='#07080fcc'; c.fillRect(0,0,420,560);
    c.fillStyle='#ff3d3d'; c.font='18px "Press Start 2P"'; c.fillText('CRASH!',140,250);
    c.fillStyle='#aaa'; c.font='11px "Press Start 2P"'; c.fillText('Dist: '+carDist+'m',145,290);
    c.fillText('← → to play',130,330);
  }
}

function drawCarShape(c,x,y,color,isPlayer){
  c.fillStyle=color;
  c.fillRect(x-CAR_W/2,y,CAR_W,CAR_H);
  c.fillStyle='#00000055';
  c.fillRect(x-CAR_W/2+4,y+8,CAR_W-8,20);
  c.fillStyle='#ffff00';
  if(isPlayer){ c.fillRect(x-CAR_W/2+2,y-6,10,8); c.fillRect(x+CAR_W/2-12,y-6,10,8); }
  else{ c.fillRect(x-CAR_W/2+2,y+CAR_H,10,8); c.fillRect(x+CAR_W/2-12,y+CAR_H,10,8); }
}

document.getElementById('car-canvas').addEventListener('click',e=>{ if(!carAlive) resetCar(); });

// ══════════════════════════════════════════════════════════
//  3D SHOOTER (Raycaster)
// ══════════════════════════════════════════════════════════
gameInits['shooter']=initShooter;
gameCleanups['shooter']=()=>{ if(shooterRaf) cancelAnimationFrame(shooterRaf); shooterRunning=false; document.exitPointerLock&&document.exitPointerLock(); };

let shooterCtx, shooterRaf, shooterRunning=false;
let sPlayer={x:5.5,y:5.5,angle:0,hp:100,score:0,ammo:30};
let sBots=[], sFlashes=[], sReloading=false;
const SMAP=[
  [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
  [1,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1],
  [1,0,1,1,0,0,0,0,0,1,1,0,0,1,0,1],
  [1,0,1,0,0,0,0,0,0,0,1,0,0,0,0,1],
  [1,0,0,0,1,1,0,1,0,0,0,0,1,0,0,1],
  [1,0,0,0,1,0,0,0,0,0,0,0,1,0,0,1],
  [1,0,0,0,0,0,1,0,0,1,0,0,0,0,0,1],
  [1,0,1,0,0,0,0,0,0,0,0,0,0,1,0,1],
  [1,0,1,1,0,0,1,0,1,0,0,0,0,1,0,1],
  [1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
  [1,0,0,0,0,1,0,0,0,1,1,0,0,0,0,1],
  [1,0,1,0,0,0,0,0,0,0,0,0,0,1,0,1],
  [1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,1],
  [1,0,0,0,1,0,0,0,0,0,1,0,0,0,0,1],
  [1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
  [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
];

function initShooter(){
  const canvas=document.getElementById('shooter-canvas');
  canvas.width=canvas.offsetWidth||800;
  canvas.height=canvas.offsetHeight||600;
  shooterCtx=canvas.getContext('2d');
  sPlayer={x:5.5,y:5.5,angle:0,hp:100,score:0,ammo:30};
  sBots=[];
  for(let i=0;i<6;i++) spawnBot();
  shooterRunning=true;
  if(shooterRaf) cancelAnimationFrame(shooterRaf);
  shooterRaf=requestAnimationFrame(shooterLoop);
  canvas.addEventListener('click',()=>canvas.requestPointerLock?.());
  canvas.addEventListener('mousedown',sShoot);
  document.addEventListener('pointerlockchange',()=>{});
}

function spawnBot(){
  const freeSpots=[];
  for(let r=1;r<15;r++) for(let c=1;c<15;c++) if(!SMAP[r][c]) freeSpots.push([c+0.5,r+0.5]);
  const sp=freeSpots[Math.floor(Math.random()*freeSpots.length)];
  sBots.push({x:sp[0],y:sp[1],angle:Math.random()*Math.PI*2,hp:3,moveTimer:0});
}

const sKeys={};
let sMouseDX=0;
document.addEventListener('keydown',e=>{ sKeys[e.key]=true; });
document.addEventListener('keyup',e=>{ sKeys[e.key]=false; });
document.addEventListener('mousemove',e=>{
  if(document.pointerLockElement===document.getElementById('shooter-canvas')){
    sMouseDX+=e.movementX*0.003;
  }
});

function sShoot(){
  if(currentGame!=='shooter'||!shooterRunning) return;
  if(sPlayer.ammo<=0||sReloading) return;
  sPlayer.ammo--;
  sFlashes.push({life:5});
  // raycast for bot hit
  for(let b of sBots){
    const dx=b.x-sPlayer.x, dy=b.y-sPlayer.y;
    const dist=Math.sqrt(dx*dx+dy*dy);
    if(dist>15) continue;
    let bAngle=Math.atan2(dy,dx);
    let diff=bAngle-sPlayer.angle;
    while(diff>Math.PI) diff-=Math.PI*2; while(diff<-Math.PI) diff+=Math.PI*2;
    if(Math.abs(diff)<0.15&&!sRayHitsWall(sPlayer.x,sPlayer.y,b.x,b.y)){
      b.hp--; if(b.hp<=0){ sPlayer.score+=100; sBots=sBots.filter(x=>x!==b); spawnBot(); }
    }
  }
  if(sPlayer.ammo===0){ sReloading=true; setTimeout(()=>{ sPlayer.ammo=30; sReloading=false; },2000); }
}

function sRayHitsWall(x1,y1,x2,y2){
  const steps=20; for(let i=0;i<steps;i++){
    const t=i/steps; const wx=x1+(x2-x1)*t, wy=y1+(y2-y1)*t;
    if(SMAP[Math.floor(wy)]?.[Math.floor(wx)]) return true;
  }
  return false;
}

let sPrevT=0;
function shooterLoop(ts){
  if(!shooterRunning||currentGame!=='shooter') return;
  const dt=Math.min((ts-sPrevT)/16.7,3); sPrevT=ts;
  updateShooter(dt);
  drawShooter();
  shooterRaf=requestAnimationFrame(shooterLoop);
}

function updateShooter(dt){
  sPlayer.angle+=sMouseDX; sMouseDX=0;
  const sp=0.05*dt;
  if(sKeys['w']||sKeys['W']){ const nx=sPlayer.x+Math.cos(sPlayer.angle)*sp, ny=sPlayer.y+Math.sin(sPlayer.angle)*sp; if(!SMAP[Math.floor(ny)]?.[Math.floor(nx)]) { sPlayer.x=nx; sPlayer.y=ny; } }
  if(sKeys['s']||sKeys['S']){ const nx=sPlayer.x-Math.cos(sPlayer.angle)*sp, ny=sPlayer.y-Math.sin(sPlayer.angle)*sp; if(!SMAP[Math.floor(ny)]?.[Math.floor(nx)]) { sPlayer.x=nx; sPlayer.y=ny; } }
  if(sKeys['a']||sKeys['A']){ const nx=sPlayer.x+Math.cos(sPlayer.angle-Math.PI/2)*sp, ny=sPlayer.y+Math.sin(sPlayer.angle-Math.PI/2)*sp; if(!SMAP[Math.floor(ny)]?.[Math.floor(nx)]) { sPlayer.x=nx; sPlayer.y=ny; } }
  if(sKeys['d']||sKeys['D']){ const nx=sPlayer.x+Math.cos(sPlayer.angle+Math.PI/2)*sp, ny=sPlayer.y+Math.sin(sPlayer.angle+Math.PI/2)*sp; if(!SMAP[Math.floor(ny)]?.[Math.floor(nx)]) { sPlayer.x=nx; sPlayer.y=ny; } }
  // bots AI
  sBots.forEach(b=>{
    b.moveTimer-=dt;
    if(b.moveTimer<=0){ b.angle+=((Math.random()-0.5)*1); b.moveTimer=30+Math.random()*60; }
    const bs=0.025*dt; const nx=b.x+Math.cos(b.angle)*bs, ny=b.y+Math.sin(b.angle)*bs;
    if(!SMAP[Math.floor(ny)]?.[Math.floor(nx)]){ b.x=nx; b.y=ny; } else { b.angle+=Math.PI+Math.random()-0.5; }
    const dx=sPlayer.x-b.x, dy=sPlayer.y-b.y;
    if(Math.sqrt(dx*dx+dy*dy)<1) sPlayer.hp=Math.max(0,sPlayer.hp-0.3*dt);
  });
  sFlashes=sFlashes.filter(f=>{ f.life-=dt; return f.life>0; });
}

function drawShooter(){
  const c=shooterCtx, W=c.canvas.width, H=c.canvas.height;
  // sky + floor
  c.fillStyle='#0d1120'; c.fillRect(0,0,W,H/2);
  c.fillStyle='#0a0f1a'; c.fillRect(0,H/2,W,H/2);
  // raycaster
  const FOV=Math.PI/3, RAYS=W/2;
  for(let i=0;i<RAYS;i++){
    const rayAngle=sPlayer.angle-FOV/2+FOV*(i/RAYS);
    let rx=sPlayer.x, ry=sPlayer.y;
    const cosA=Math.cos(rayAngle), sinA=Math.sin(rayAngle);
    let dist=0;
    while(dist<20){
      dist+=0.05; rx=sPlayer.x+cosA*dist; ry=sPlayer.y+sinA*dist;
      if(SMAP[Math.floor(ry)]?.[Math.floor(rx)]) break;
    }
    const corrDist=dist*Math.cos(rayAngle-sPlayer.angle);
    const wallH=Math.min(H,(H/corrDist)*0.8);
    const brightness=Math.max(0,1-dist/15);
    const shade=Math.floor(brightness*180);
    c.fillStyle=`rgb(${shade/3},${shade/2},${shade})`;
    c.fillRect(i*2,H/2-wallH/2,2,wallH);
  }
  // bots (sprite)
  sBots.forEach(b=>{
    const dx=b.x-sPlayer.x, dy=b.y-sPlayer.y;
    const dist=Math.sqrt(dx*dx+dy*dy);
    let sprAngle=Math.atan2(dy,dx)-sPlayer.angle;
    while(sprAngle>Math.PI) sprAngle-=Math.PI*2; while(sprAngle<-Math.PI) sprAngle+=Math.PI*2;
    if(Math.abs(sprAngle)>FOV/2+0.2) return;
    const screenX=W/2+Math.tan(sprAngle)*(W/2)/(Math.tan(FOV/2));
    const sprH=Math.min(H,(H/dist)*0.7);
    c.fillStyle=`rgba(255,80,80,${0.9-dist*0.04})`;
    c.fillRect(screenX-sprH/4,H/2-sprH/2,sprH/2,sprH);
    c.fillStyle='#ff8'; c.fillRect(screenX-sprH/8,H/2-sprH/2,sprH/4,sprH/4);
  });
  // HUD
  c.fillStyle='#00000088'; c.fillRect(0,H-70,W,70);
  c.fillStyle='#ff3d3d'; c.font='14px "Press Start 2P"'; c.fillText('HP:'+sPlayer.hp,20,H-42);
  c.fillStyle='#ffe135'; c.fillText('SCORE:'+sPlayer.score,160,H-42);
  c.fillStyle='#00f5ff'; c.fillText('AMMO:'+(sReloading?'RELOAD':sPlayer.ammo),400,H-42);
  // crosshair
  c.strokeStyle='#ffffff88'; c.lineWidth=2;
  c.beginPath(); c.moveTo(W/2-12,H/2); c.lineTo(W/2+12,H/2); c.stroke();
  c.beginPath(); c.moveTo(W/2,H/2-12); c.lineTo(W/2,H/2+12); c.stroke();
  // muzzle flash
  if(sFlashes.length>0){ c.fillStyle='#ffff0088'; c.beginPath(); c.arc(W/2,H*0.65,30,0,Math.PI*2); c.fill(); }
  // minimap
  const ms=8, mo=10;
  for(let r=0;r<16;r++) for(let cc=0;cc<16;cc++){
    c.fillStyle=SMAP[r][cc]?'#334':'#111';
    c.fillRect(mo+cc*ms,mo+r*ms,ms-1,ms-1);
  }
  c.fillStyle='#00f5ff'; c.beginPath(); c.arc(mo+sPlayer.x*ms,mo+sPlayer.y*ms,3,0,Math.PI*2); c.fill();
  sBots.forEach(b=>{ c.fillStyle='#ff3d3d'; c.beginPath(); c.arc(mo+b.x*ms,mo+b.y*ms,2,0,Math.PI*2); c.fill(); });
  // controls hint if not locked
  if(!document.pointerLockElement){
    c.fillStyle='#ffffff66'; c.font='13px Exo 2'; c.fillText('Click canvas to lock mouse for aiming',W/2-160,H-15);
  }
}

// ══════════════════════════════════════════════════════════
//  GUESS THE NUMBER (Local Multiplayer)
// ══════════════════════════════════════════════════════════
let guessSecret=0, guessPlayers=[], guessCurrentIdx=0, guessRangeLow=1, guessRangeHigh=1000;

document.getElementById('guess-players').addEventListener('input',updateGuessNames);
function updateGuessNames(){
  const n=Math.min(8,Math.max(1,parseInt(document.getElementById('guess-players').value)||2));
  const wrap=document.getElementById('guess-player-names');
  wrap.innerHTML='';
  for(let i=0;i<n;i++){
    const inp=document.createElement('input'); inp.type='text'; inp.placeholder=`Player ${i+1} name`; inp.value=`Player ${i+1}`;
    inp.style.marginBottom='6px'; wrap.appendChild(inp);
  }
}
updateGuessNames();

function startGuess(){
  const secret=parseInt(document.getElementById('guess-secret').value);
  if(!secret||secret<1||secret>1000){ alert('Enter a secret number 1–1000'); return; }
  guessSecret=secret;
  const names=[...document.getElementById('guess-player-names').querySelectorAll('input')].map(i=>i.value||`Player ${i+1}`);
  guessPlayers=names.map(n=>({name:n,guesses:0}));
  guessCurrentIdx=0; guessRangeLow=1; guessRangeHigh=1000;
  document.getElementById('guess-setup-box').style.display='none';
  document.getElementById('guess-game-box').style.display='block';
  document.getElementById('guess-current-player').textContent=guessPlayers[0].name;
  document.getElementById('guess-log').innerHTML='<div class="entry-sys">Game started! Pass the device to '+guessPlayers[0].name+'</div>';
  document.getElementById('guess-range').textContent='Range: 1 – 1000';
}

function submitGuess(){
  const val=parseInt(document.getElementById('guess-input').value);
  if(!val||val<1||val>1000) return;
  document.getElementById('guess-input').value='';
  const p=guessPlayers[guessCurrentIdx];
  p.guesses++;
  const log=document.getElementById('guess-log');
  if(val===guessSecret){
    log.innerHTML+=`<div class="entry-correct">🎉 ${p.name} guessed it! The number was ${guessSecret}! (${p.guesses} guesses)</div>`;
    setTimeout(()=>{ alert(`${p.name} wins in ${p.guesses} guesses!`); },100);
  } else if(val<guessSecret){
    guessRangeLow=Math.max(guessRangeLow,val+1);
    log.innerHTML+=`<div class="entry-low">${p.name} guessed ${val} — TOO LOW ↑</div>`;
  } else {
    guessRangeHigh=Math.min(guessRangeHigh,val-1);
    log.innerHTML+=`<div class="entry-high">${p.name} guessed ${val} — TOO HIGH ↓</div>`;
  }
  document.getElementById('guess-range').textContent=`Range: ${guessRangeLow} – ${guessRangeHigh}`;
  log.scrollTop=log.scrollHeight;
  guessCurrentIdx=(guessCurrentIdx+1)%guessPlayers.length;
  document.getElementById('guess-current-player').textContent=guessPlayers[guessCurrentIdx].name;
  log.innerHTML+=`<div class="entry-sys">Pass to ${guessPlayers[guessCurrentIdx].name}</div>`;
  log.scrollTop=log.scrollHeight;
}

function resetGuess(){
  document.getElementById('guess-setup-box').style.display='block';
  document.getElementById('guess-game-box').style.display='none';
  document.getElementById('guess-secret').value='';
}

// ══════════════════════════════════════════════════════════
//  FLAPPY BIRD
// ══════════════════════════════════════════════════════════
gameInits['flappy']=initFlappy;
gameCleanups['flappy']=()=>{ if(flappyRaf) cancelAnimationFrame(flappyRaf); };

let flappyCtx, flappyRaf;
let fBird={x:80,y:260,vy:0};
let fPipes=[], fScore=0, fBest=0, fAlive=false, fFrame=0;

function initFlappy(){
  flappyCtx=document.getElementById('flappy-canvas').getContext('2d');
  resetFlappy();
  if(flappyRaf) cancelAnimationFrame(flappyRaf);
  flappyRaf=requestAnimationFrame(flappyLoop);
  document.getElementById('flappy-canvas').addEventListener('click',fFlap);
}

function resetFlappy(){
  fBird={x:80,y:260,vy:0}; fPipes=[]; fScore=0; fAlive=false; fFrame=0;
}

let fPrevT=0;
function flappyLoop(ts){
  if(currentGame!=='flappy') return;
  const dt=Math.min((ts-fPrevT)/16.7,3); fPrevT=ts;
  updateFlappy(dt); drawFlappy();
  flappyRaf=requestAnimationFrame(flappyLoop);
}

function updateFlappy(dt){
  if(!fAlive) return;
  fFrame++; fBird.vy+=0.35*dt; fBird.y+=fBird.vy*dt;
  if(fBird.y<0||fBird.y>500){ fAlive=false; if(fScore>fBest){fBest=fScore;document.getElementById('flap-best').textContent=fBest;} return; }
  if(fFrame%90===0){ const gap=130, top=60+Math.random()*200; fPipes.push({x:390,top,bot:top+gap}); }
  fPipes.forEach(p=>p.x-=2.5*dt);
  fPipes=fPipes.filter(p=>p.x>-60);
  for(let p of fPipes){
    if(fBird.x+14>p.x&&fBird.x-14<p.x+50&&(fBird.y-14<p.top||fBird.y+14>p.bot)){ fAlive=false; if(fScore>fBest){fBest=fScore;document.getElementById('flap-best').textContent=fBest;} return; }
    if(!p.scored&&p.x+50<fBird.x){ p.scored=true; fScore++; document.getElementById('flap-score').textContent=fScore; }
  }
}

function drawFlappy(){
  const c=flappyCtx;
  c.fillStyle='#0d1a2a'; c.fillRect(0,0,380,520);
  // bg
  for(let i=0;i<3;i++){ c.fillStyle='#ffffff08'; c.fillRect(50+i*120-(fFrame*0.3)%380,40+i*30,80,30); }
  // pipes
  fPipes.forEach(p=>{
    c.fillStyle='#39ff14'; c.fillRect(p.x,0,50,p.top); c.fillRect(p.x,p.bot,50,520-p.bot);
    c.fillStyle='#2acc0d'; c.fillRect(p.x-5,p.top-20,60,20); c.fillRect(p.x-5,p.bot,60,20);
  });
  // ground
  c.fillStyle='#1a2b0a'; c.fillRect(0,500,380,20);
  // bird
  c.save(); c.translate(fBird.x,fBird.y); c.rotate(Math.min(Math.max(fBird.vy*0.08,-0.5),1.2));
  c.fillStyle='#ffe135'; c.beginPath(); c.arc(0,0,14,0,Math.PI*2); c.fill();
  c.fillStyle='#ff8c00'; c.fillRect(-6,-4,16,8);
  c.fillStyle='#333'; c.beginPath(); c.arc(6,-4,3,0,Math.PI*2); c.fill();
  c.fillStyle='#ff3d3d'; c.fillRect(12,-3,10,5);
  c.restore();
  if(!fAlive){
    c.fillStyle='#07080faa'; c.fillRect(0,0,380,520);
    c.fillStyle='#ffe135'; c.font=fFrame<5?'16px "Press Start 2P"':'18px "Press Start 2P"'; c.fillText(fScore>0?'GAME OVER':'FLAPPY BIRD',80,220);
    c.fillStyle='#aaa'; c.font='11px "Press Start 2P"'; c.fillText('TAP / CLICK to '+(fScore>0?'retry':'start'),95,260);
  }
}

function fFlap(){ if(!fAlive){ fAlive=true; fBird.y=260; fBird.vy=0; return; } fBird.vy=-7; }
document.addEventListener('keydown',e=>{ if(currentGame==='flappy'&&e.code==='Space'){ e.preventDefault(); fFlap(); } });

// ══════════════════════════════════════════════════════════
//  MEMORY MATCH
// ══════════════════════════════════════════════════════════
gameInits['memory']=initMemory;

let memCards=[], memFlipped=[], memMoves=0, memPairs=0, memLocked=false;
const memEmojis=['🌟','🎮','🚀','🔥','💎','🌊','⚡','🎯'];

function initMemory(){
  const all=[...memEmojis,...memEmojis].sort(()=>Math.random()-0.5);
  memCards=all; memFlipped=[]; memMoves=0; memPairs=0; memLocked=false;
  document.getElementById('mem-moves').textContent=0;
  document.getElementById('mem-pairs').textContent=0;
  const grid=document.getElementById('memory-grid');
  grid.innerHTML='';
  all.forEach((emoji,i)=>{
    const card=document.createElement('div');
    card.className='mem-card'; card.dataset.idx=i; card.dataset.emoji=emoji;
    card.textContent=''; card.addEventListener('click',memFlip);
    grid.appendChild(card);
  });
}

function memFlip(){
  if(memLocked||this.classList.contains('matched')||this.classList.contains('flipped')) return;
  this.classList.add('flipped'); this.textContent=this.dataset.emoji;
  memFlipped.push(this);
  if(memFlipped.length===2){
    memMoves++; document.getElementById('mem-moves').textContent=memMoves;
    memLocked=true;
    const [a,b]=memFlipped;
    if(a.dataset.emoji===b.dataset.emoji){ a.classList.add('matched'); b.classList.add('matched'); memPairs++; document.getElementById('mem-pairs').textContent=memPairs; memFlipped=[]; memLocked=false; if(memPairs===8) setTimeout(()=>alert('🎉 You won in '+memMoves+' moves!'),200); }
    else { setTimeout(()=>{ a.classList.remove('flipped'); b.classList.remove('flipped'); a.textContent=''; b.textContent=''; memFlipped=[]; memLocked=false; },800); }
  }
}

// ══════════════════════════════════════════════════════════
//  PONG
// ══════════════════════════════════════════════════════════
gameInits['pong']=initPong;
gameCleanups['pong']=()=>{ if(pongRaf) cancelAnimationFrame(pongRaf); };

let pongCtx, pongRaf;
let pong={ball:{x:300,y:200,vx:4,vy:3},p1:{y:170,score:0},ai:{y:170,score:0}};
const PH=80,PW=12;

function initPong(){
  pongCtx=document.getElementById('pong-canvas').getContext('2d');
  pong={ball:{x:300,y:200,vx:4,vy:3},p1:{y:170,score:0},ai:{y:170,score:0}};
  if(pongRaf) cancelAnimationFrame(pongRaf);
  pongRaf=requestAnimationFrame(pongLoop);
}

const pongKeys={};
document.addEventListener('keydown',e=>{ pongKeys[e.key]=true; });
document.addEventListener('keyup',e=>{ pongKeys[e.key]=false; });

let pongPrevT=0;
function pongLoop(ts){
  if(currentGame!=='pong') return;
  const dt=Math.min((ts-pongPrevT)/16.7,3); pongPrevT=ts;
  updatePong(dt); drawPong();
  pongRaf=requestAnimationFrame(pongLoop);
}

function updatePong(dt){
  const sp=5*dt;
  if(pongKeys['ArrowUp']||pongKeys['w']||pongKeys['W']) pong.p1.y=Math.max(0,pong.p1.y-sp);
  if(pongKeys['ArrowDown']||pongKeys['s']||pongKeys['S']) pong.p1.y=Math.min(400-PH,pong.p1.y+sp);
  // AI
  const aiCenter=pong.ai.y+PH/2;
  if(aiCenter<pong.ball.y-10) pong.ai.y=Math.min(400-PH,pong.ai.y+3.5*dt);
  else if(aiCenter>pong.ball.y+10) pong.ai.y=Math.max(0,pong.ai.y-3.5*dt);
  pong.ball.x+=pong.ball.vx*dt; pong.ball.y+=pong.ball.vy*dt;
  if(pong.ball.y<5||pong.ball.y>395){ pong.ball.vy*=-1; }
  // paddles
  if(pong.ball.x<30+PW&&pong.ball.vx<0&&pong.ball.y>pong.p1.y-5&&pong.ball.y<pong.p1.y+PH+5){ pong.ball.vx=Math.abs(pong.ball.vx)*1.05; pong.ball.vy+=(pong.ball.y-(pong.p1.y+PH/2))*0.1; }
  if(pong.ball.x>570-PW&&pong.ball.vx>0&&pong.ball.y>pong.ai.y-5&&pong.ball.y<pong.ai.y+PH+5){ pong.ball.vx=-Math.abs(pong.ball.vx)*1.05; pong.ball.vy+=(pong.ball.y-(pong.ai.y+PH/2))*0.1; }
  pong.ball.vx=Math.max(-12,Math.min(12,pong.ball.vx)); pong.ball.vy=Math.max(-10,Math.min(10,pong.ball.vy));
  if(pong.ball.x<0){ pong.ai.score++; resetPongBall(-1); }
  if(pong.ball.x>600){ pong.p1.score++; resetPongBall(1); }
}

function resetPongBall(dir){ pong.ball={x:300,y:200,vx:4*dir,vy:(Math.random()-0.5)*5}; }

function drawPong(){
  const c=pongCtx;
  c.fillStyle='#07080f'; c.fillRect(0,0,600,400);
  c.setLineDash([10,10]); c.strokeStyle='#1e2a40'; c.lineWidth=2;
  c.beginPath(); c.moveTo(300,0); c.lineTo(300,400); c.stroke(); c.setLineDash([]);
  c.fillStyle='#00f5ff'; c.fillRect(20,pong.p1.y,PW,PH);
  c.fillStyle='#ff3d3d'; c.fillRect(568,pong.ai.y,PW,PH);
  c.fillStyle='#ffffff'; c.beginPath(); c.arc(pong.ball.x,pong.ball.y,8,0,Math.PI*2); c.fill();
  c.fillStyle='#00f5ff'; c.font='28px "Press Start 2P"'; c.fillText(pong.p1.score,220,50);
  c.fillStyle='#ff3d3d'; c.fillText(pong.ai.score,340,50);
  if(pong.p1.score>=7||pong.ai.score>=7){
    c.fillStyle='#07080fcc'; c.fillRect(0,0,600,400);
    c.fillStyle=pong.p1.score>=7?'#00f5ff':'#ff3d3d';
    c.font='20px "Press Start 2P"'; c.fillText(pong.p1.score>=7?'YOU WIN!':'AI WINS!',200,180);
    c.fillStyle='#aaa'; c.font='11px "Press Start 2P"'; c.fillText('Press any key to restart',165,230);
    document.addEventListener('keydown',function rst(){ if(currentGame==='pong'){pong.p1.score=0;pong.ai.score=0;resetPongBall(1);} document.removeEventListener('keydown',rst); });
  }
}

// ══════════════════════════════════════════════════════════
//  SNAKE
// ══════════════════════════════════════════════════════════
gameInits['snake']=initSnake;
gameCleanups['snake']=()=>{ clearInterval(snakeInterval); };

let snakeCtx, snakeInterval;
let snake=[], snakeDir={x:1,y:0}, snakeNextDir={x:1,y:0}, snakeFood={x:10,y:10};
let snakeScore=0, snakeBest=0, snakeAlive=false;
const SN=20, SCOLS=20, SROWS=20;

function initSnake(){
  snakeCtx=document.getElementById('snake-canvas').getContext('2d');
  resetSnake();
  clearInterval(snakeInterval);
  snakeInterval=setInterval(snakeTick,120);
}

function resetSnake(){
  snake=[{x:10,y:10},{x:9,y:10},{x:8,y:10}];
  snakeDir={x:1,y:0}; snakeNextDir={x:1,y:0};
  placeSnakeFood(); snakeScore=0; snakeAlive=false;
  document.getElementById('snake-score').textContent=0;
}

function placeSnakeFood(){ snakeFood={x:Math.floor(Math.random()*SCOLS),y:Math.floor(Math.random()*SROWS)}; }

function snakeTick(){
  if(currentGame!=='snake') return;
  if(!snakeAlive){ drawSnake(); return; }
  snakeDir=snakeNextDir;
  const head={x:snake[0].x+snakeDir.x, y:snake[0].y+snakeDir.y};
  if(head.x<0||head.x>=SCOLS||head.y<0||head.y>=SROWS||snake.some(s=>s.x===head.x&&s.y===head.y)){ snakeAlive=false; if(snakeScore>snakeBest){snakeBest=snakeScore;document.getElementById('snake-best').textContent=snakeBest;} drawSnake(); return; }
  snake.unshift(head);
  if(head.x===snakeFood.x&&head.y===snakeFood.y){ snakeScore+=10; document.getElementById('snake-score').textContent=snakeScore; placeSnakeFood(); } else snake.pop();
  drawSnake();
}

function drawSnake(){
  const c=snakeCtx;
  c.fillStyle='#07080f'; c.fillRect(0,0,400,400);
  // grid
  c.strokeStyle='#0d1120'; c.lineWidth=0.5;
  for(let r=0;r<SROWS;r++) for(let cc=0;cc<SCOLS;cc++) c.strokeRect(cc*SN,r*SN,SN,SN);
  // food
  c.fillStyle='#ff3d3d'; c.beginPath(); c.arc(snakeFood.x*SN+SN/2,snakeFood.y*SN+SN/2,SN/2-2,0,Math.PI*2); c.fill();
  // snake
  snake.forEach((s,i)=>{ c.fillStyle=i===0?'#39ff14':'#2acc0d'; c.fillRect(s.x*SN+1,s.y*SN+1,SN-2,SN-2); });
  if(!snakeAlive){
    c.fillStyle='#07080fcc'; c.fillRect(0,0,400,400);
    c.fillStyle='#39ff14'; c.font=snakeScore>0?'16px "Press Start 2P"':'14px "Press Start 2P"'; c.fillText(snakeScore>0?'GAME OVER':'SNAKE',snakeScore>0?130:155,180);
    c.fillStyle='#aaa'; c.font='11px "Press Start 2P"'; c.fillText('Arrow keys to start',110,220);
  }
}

document.addEventListener('keydown',e=>{
  if(currentGame==='snake'){
    if(!snakeAlive){ snakeAlive=true; return; }
    if(e.key==='ArrowUp'&&snakeDir.y===0) snakeNextDir={x:0,y:-1};
    else if(e.key==='ArrowDown'&&snakeDir.y===0) snakeNextDir={x:0,y:1};
    else if(e.key==='ArrowLeft'&&snakeDir.x===0) snakeNextDir={x:-1,y:0};
    else if(e.key==='ArrowRight'&&snakeDir.x===0) snakeNextDir={x:1,y:0};
  }
});

// ══════════════════════════════════════════════════════════
//  INIT
// ══════════════════════════════════════════════════════════
updateGuessNames();
</script>
</body>
</html>
