 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HAMZA GUJJAR'S ARENA — Mobile Portrait</title>
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  <style>
    :root {
      --bg:#0b1220; --ui:#121a2b; --neon:#00e0ff; --pink:#ff3b81; --blue:#008bff;
      --text:#e8f0ff; --good:#3cff92; --bad:#ff5a5a;
    }
    html, body {
      margin:0; padding:0; width:100%; height:100%;
      background:var(--bg); color:var(--text);
      font-family:Impact, Arial Black, sans-serif;
      overflow:hidden;
    }
    /* Pin stage to viewport (prevents half-screen) */
    #stage {
      position:fixed; top:0; left:0;
      width:100%; height:100%;
      background:var(--bg); touch-action:none;
    }
    canvas { display:block; width:100%; height:100%; }

    /* HUD corners */
    .hud-left { position:absolute; top:10px; left:10px; display:flex; flex-direction:column; gap:6px; z-index:10; }
    .hud-right { position:absolute; top:10px; right:10px; display:flex; flex-direction:column; align-items:flex-end; gap:6px; z-index:10; }
    .badge { background:var(--ui); padding:8px 12px; border-radius:10px; font-weight:800; box-shadow:0 6px 14px rgba(0,0,0,0.25); }
    .bar { width:140px; height:12px; background:#333; border-radius:8px; overflow:hidden; margin-top:6px; }
    .bar span { display:block; height:100%; background:var(--good); width:100%; transition:width .2s; }
    #musicToggle { background:linear-gradient(180deg,var(--neon),var(--blue)); color:#06101f; border:none; border-radius:10px; padding:8px 12px; font-weight:800; cursor:pointer; }

    /* Crosshair */
    .crosshair { position:absolute; width:22px; height:22px; border:2px solid var(--neon); border-radius:50%; transform:translate(-50%,-50%); pointer-events:none; z-index:5; }

    /* Mobile controls */
    .stick, .fire {
      position:absolute; background:rgba(0,0,0,0.28); border:1px solid #555; border-radius:50%;
      display:flex; align-items:center; justify-content:center; color:#fff; font-weight:900; user-select:none; z-index:9;
    }
    .stick { width:130px; height:130px; bottom:20px; left:20px; }
    .fire  { width:94px; height:94px;  bottom:30px; right:20px; }

    /* Start overlay */
    .overlay {
      position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
      background:rgba(0,0,0,0.55); color:#fff; font-weight:900; font-size:22px; z-index:20;
      text-align:center; padding:0 24px;
    }

    /* Optional landscape hint */
    @media screen and (orientation:landscape) {
      #stage::after {
        content:"Rotate your device";
        position:absolute; inset:0;
        display:flex; align-items:center; justify-content:center;
        background:rgba(0,0,0,0.7); color:#fff; font-size:24px;
      }
    }
  </style>
</head>
<body>
  <!-- Background music: royalty-free electronic beat -->
  <audio id="bgMusic" preload="auto" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_7a2f3f6b9b.mp3?filename=epic-electronic-beat-11254.mp3" type="audio/mpeg">
  </audio>

  <div id="stage">
    <canvas id="game"></canvas>
    <div class="crosshair" id="crosshair"></div>

    <!-- HUD left -->
    <div class="hud-left">
      <div class="badge">Score <span id="score">0</span></div>
      <div class="badge">Level <span id="level">1</span></div>
    </div>

    <!-- HUD right -->
    <div class="hud-right">
      <div class="badge">
        <div>Health <span id="hpLabel">100</span></div>
        <div class="bar"><span id="hpBar"></span></div>
      </div>
      <button id="musicToggle" type="button">Mute</button>
    </div>

    <!-- Controls -->
    <div class="stick" id="stick">Move</div>
    <div class="fire" id="fireBtn">Shoot</div>

    <!-- Start overlay -->
    <div class="overlay" id="startOverlay">
      Tap anywhere to start — Aim by dragging, Shoot to fire, Move to shift. Pause: P
    </div>
  </div>

<script>
(function(){
  "use strict";

  /* Elements */
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
  const stage = document.getElementById("stage");
  const crosshair = document.getElementById("crosshair");
  const scoreEl = document.getElementById("score");
  const levelEl = document.getElementById("level");
  const hpLabel = document.getElementById("hpLabel");
  const hpBar = document.getElementById("hpBar");
  const stick = document.getElementById("stick");
  const fireBtn = document.getElementById("fireBtn");
  const startOverlay = document.getElementById("startOverlay");
  const bgMusic = document.getElementById("bgMusic");
  const musicToggle = document.getElementById("musicToggle");

  /* Music */
  bgMusic.volume = 1.0;
  musicToggle.addEventListener("click", () => {
    bgMusic.muted = !bgMusic.muted;
    musicToggle.textContent = bgMusic.muted ? "Unmute" : "Mute";
  });

  /* Prevent page scroll while interacting */
  function preventDefault(e){ e.preventDefault(); }
  stage.addEventListener("touchstart", preventDefault, { passive: false });
  stage.addEventListener("touchmove", preventDefault, { passive: false });
  stage.addEventListener("touchend", preventDefault, { passive: false });

  /* Fullscreen sizing */
  let W = 0, H = 0;
  function resize(){
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = W;
    canvas.height = H;
  }
  resize();
  window.addEventListener("resize", resize);

  /* Game state */
  const state = {
    running: false,
    paused: false,
    score: 0,
    level: 1,
    hp: 100,
    maxHp: 100,
    targets: [],
    bullets: [],
    particles: [],
    pistol: { x: W/2, y: H-80, angle: -Math.PI/2, recoil: 0 },
    time: 0
  };
  const keys = {};
  let fireCD = 0;

  /* Target image (replace with your file if you want) */
  const targetImg = new Image();
  targetImg.src = "hamza.png"; // ensure this file exists next to your HTML
  let imageReady = false;
  targetImg.onload = () => { imageReady = true; };

  /* Start/reset */
  function startGame(){
    Object.assign(state, {
      running:true, paused:false, score:0, level:1, hp:100,
      targets:[], bullets:[], particles:[],
      pistol:{ x:W/2, y:H-80, angle:-Math.PI/2, recoil:0 }
    });
    spawnLevel(1);
    updateHUD();
    startOverlay.style.display = "none";
    bgMusic.play().catch(() => {});
    loop();
  }
  stage.addEventListener("click", () => { if(!state.running) startGame(); });

  /* Levels */
  function spawnLevel(level){
    state.targets.length = 0;
    const capped = Math.min(level, 100);
    const count = 6 + capped * 2;
    const speed = 1 + capped * 0.05;
    const hp = 1 + Math.floor(capped / 10);

    if(capped >= 100){
      state.targets.push({ x:W/2, y:-100, w:96, h:96, speed:speed*0.8, hp:30, boss:true });
    }
    for(let i=0;i<count;i++){
      state.targets.push({
        x: Math.random()*W,
        y: -40 - Math.random()*140,
        w: 72, h: 72,
        speed: speed, hp: hp, boss: false
      });
    }
  }

  /* Keyboard (desktop fallback) */
  window.addEventListener("keydown", (e) => {
    keys[e.code] = true;
    if(e.code === "KeyP"){ togglePause(); }
    if(e.code === "Space"){ dash(); }
  });
  window.addEventListener("keyup", (e) => { keys[e.code] = false; });

  /* Aim control */
  function setAim(clientX, clientY){
    const r = stage.getBoundingClientRect();
    const x = clientX - r.left;
    const y = clientY - r.top;
    crosshair.style.left = x + "px";
    crosshair.style.top = y + "px";
    state.pistol.angle = Math.atan2(y - state.pistol.y, x - state.pistol.x);
  }
  stage.addEventListener("mousemove", (e) => setAim(e.clientX, e.clientY));
  stage.addEventListener("touchstart", (e) => { const t = e.touches[0]; setAim(t.clientX, t.clientY); }, { passive:false });
  stage.addEventListener("touchmove", (e) => { const t = e.touches[0]; setAim(t.clientX, t.clientY); }, { passive:false });

  /* Move joystick */
  let stickActive = false;
  let stickCenterX = 0;
  stick.addEventListener("touchstart", () => {
    const r = stick.getBoundingClientRect();
    stickCenterX = r.left + (r.width / 2);
    stickActive = true;
  }, { passive:false });
  stick.addEventListener("touchmove", (e) => {
    if(!stickActive) return;
    const x = e.touches[0].clientX;
    const dx = x - stickCenterX;
    keys.KeyA = dx < -20;
    keys.KeyD = dx > 20;
  }, { passive:false });
  stick.addEventListener("touchend", () => {
    stickActive = false;
    keys.KeyA = false;
    keys.KeyD = false;
  }, { passive:false });

  /* Fire button + mouse click */
  fireBtn.addEventListener("touchstart", (e) => { e.preventDefault(); shoot(true); }, { passive:false });
  stage.addEventListener("mousedown", () => { shoot(true); });

  /* Actions */
  function shoot(burst){
    if(!state.running || state.paused) return;
    if(!burst && fireCD > 0) return;
    fireCD = 2;
    const ang = state.pistol.angle;
    const s = 9;
    state.bullets.push({
      x: state.pistol.x + Math.cos(ang)*14,
      y: state.pistol.y + Math.sin(ang)*14,
      vx: Math.cos(ang)*s,
      vy: Math.sin(ang)*s,
      life: 90
    });
    state.pistol.recoil = 6;
    for(let i=0;i<8;i++){
      state.particles.push({
        x: state.pistol.x, y: state.pistol.y,
        vx: Math.cos(ang)*(Math.random()*2+1),
        vy: Math.sin(ang)*(Math.random()*2+1),
        life: 12, color: "#00e0ff"
      });
    }
  }

  function dash(){
    if(!state.running || state.paused) return;
    const dx = Math.cos(state.pistol.angle);
    state.pistol.x = clamp(state.pistol.x + dx * 26, 24, W - 24);
  }

  function togglePause(){
    if(!state.running) return;
    state.paused = !state.paused;
    if(!state.paused) loop();
    drawOverlay(state.paused ? "Paused (Press P)" : "");
  }

  /* HUD */
  function updateHUD(){
    scoreEl.textContent = String(state.score);
    levelEl.textContent = String(state.level);
    hpLabel.textContent = String(Math.max(0, Math.floor(state.hp)));
    const pct = Math.max(0, (state.hp / state.maxHp) * 100);
    hpBar.style.width = pct + "%";
    hpBar.style.background = state.hp > 40 ? "linear-gradient(90deg,#3cff92,#00ffa7)" : "linear-gradient(90deg,#ff9c5a,#ff5a5a)";
  }

  /* Loop */
  function loop(){
    if(!state.running){ draw(); return; }
    if(!state.paused){
      update();
      draw();
      requestAnimationFrame(loop);
    } else {
      draw();
    }
  }

  /* Update */
  function update(){
    state.time++;
    if(fireCD > 0) fireCD--;
    if(state.pistol.recoil > 0) state.pistol.recoil--;

    /* Movement */
    let ax = 0;
    if(keys.KeyA) ax -= 1;
    if(keys.KeyD) ax += 1;
    state.pistol.x = clamp(state.pistol.x + ax * 3.2, 24, W - 24);

    /* Targets fall + sway */
    for(let i = state.targets.length - 1; i >= 0; i--){
      const f = state.targets[i];
      const sway = Math.sin((state.time + i * 23) * 0.02) * (f.boss ? 1.1 : 1.8);
      f.x = clamp(f.x + sway, 20, W - 20);
      f.y += f.speed;
      if(f.y > H + Math.max(f.h, 40)){
        state.hp -= f.boss ? 12 : 5;
        state.targets.splice(i, 1);
      }
    }

    /* Bullets */
    for(let i = state.bullets.length - 1; i >= 0; i--){
      const b = state.bullets[i];
      b.x += b.vx;
      b.y += b.vy;
      b.life--;
      if(b.life <= 0 || b.x < -10 || b.x > W + 10 || b.y < -10 || b.y > H + 10){
        state.bullets.splice(i, 1);
      }
    }

    /* Collisions */
    for(let i = state.targets.length - 1; i >= 0; i--){
      const f = state.targets[i];
      const cx = f.x, cy = f.y, rad = Math.max(f.w, f.h) * 0.4;
      for(let j = state.bullets.length - 1; j >= 0; j--){
        const b = state.bullets[j];
        if(Math.hypot(b.x - cx, b.y - cy) < (rad + 6)){
          f.hp -= 1;
          state.bullets.splice(j, 1);
          state.score += f.boss ? 20 : 10;

          const count = f.boss ? 10 : 7;
          for(let k=0;k<count;k++){
            state.particles.push({
              x: cx, y: cy,
              vx: (Math.random() - 0.5) * (f.boss ? 5 : 3),
              vy: (Math.random() - 0.5) * (f.boss ? 5 : 3),
              life: f.boss ? 24 : 16,
              color: f.boss ? "#ff6ca8" : "#6cc3ff"
            });
          }
          if(f.hp <= 0){
            state.targets.splice(i, 1);
            break;
          }
        }
      }
    }

    /* Particles */
    for(let i = state.particles.length - 1; i >= 0; i--){
      const p = state.particles[i];
      p.x += p.vx;
      p.y += p.vy;
      p.life--;
      if(p.life <= 0){
        state.particles.splice(i, 1);
      }
    }

    /* Level progression */
    if(state.targets.length === 0){
      if(state.level < 100){
        state.level++;
        state.hp = Math.min(state.maxHp, state.hp + 10);
        spawnLevel(state.level);
      } else {
        state.running = false; /* victory */
      }
    }

    /* Game over */
    if(state.hp <= 0){
      state.hp = 0;
      state.running = false;
    }

    updateHUD();
  }

  /* Draw */
  function draw(){
    ctx.clearRect(0, 0, W, H);

    /* Background grid */
    ctx.save(); ctx.globalAlpha = 0.08;
    for(let x = 0; x < W; x += 40){
      ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H);
      ctx.strokeStyle = "#6cc3ff"; ctx.stroke();
    }
    for(let y = 0; y < H; y += 40){
      ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y);
      ctx.strokeStyle = "#ff6ca8"; ctx.stroke();
    }
    ctx.restore();

    /* Pistol */
    const ang = state.pistol.angle, px = state.pistol.x, py = state.pistol.y;
    const recoilOffset = state.pistol.recoil * 0.6;
    ctx.save(); ctx.translate(px, py); ctx.rotate(ang);
    ctx.fillStyle = "#00e0ff"; ctx.strokeStyle = "#008bff"; ctx.lineWidth = 2;
    ctx.fillRect(-8, -6, 16, 12);
    ctx.fillRect(8 - recoilOffset, -3, 18, 6);
    ctx.strokeRect(8 - recoilOffset, -3, 18, 6);
    ctx.restore();

    /* Targets */
    for(const f of state.targets){
      const w = f.w, h = f.h, x = f.x - w/2, y = f.y - h/2;
      if(imageReady){ ctx.drawImage(targetImg, x, y, w, h); }
      else { ctx.fillStyle = "#1e2a44"; ctx.fillRect(x, y, w, h); }
      ctx.beginPath(); ctx.arc(f.x, f.y, Math.max(w, h)*0.5, 0, Math.PI*2);
      ctx.strokeStyle = f.boss ? "#ff6ca8" : "#6cc3ff"; ctx.lineWidth = f.boss ? 3 : 2; ctx.stroke();
    }

    /* Bullets */
    for(const b of state.bullets){
      ctx.beginPath();
      ctx.arc(b.x, b.y, 3, 0, Math.PI * 2);
      ctx.fillStyle = "#e8f0ff";
      ctx.fill();
    }

    /* Particles */
    for(const p of state.particles){
      ctx.beginPath();
      ctx.arc(p.x, p.y, 2, 0, Math.PI * 2);
      ctx.fillStyle = p.color;
      ctx.fill();
    }

    if(state.paused) drawOverlay("Paused (Press P)");
    else if(!state.running && state.hp <= 0) drawOverlay("Game Over — Tap to Restart");
    else if(!state.running && state.level >= 100) drawOverlay("Champion of HAMZA GUJJAR'S ARENA!");
  }

  function drawOverlay(text){
    ctx.save();
    ctx.fillStyle = "rgba(0,0,0,0.45)";
    ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "#ffffff";
    ctx.textAlign = "center";
    ctx.font = "bold 26px Arial";
    ctx.fillText(text, W / 2, H / 2);
    ctx.restore();
  }

  function clamp(v, min, max){
    if(v < min) return min;
    if(v > max) return max;
    return v;
  }
}());
</script>
</body>
</html>
