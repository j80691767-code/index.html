<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>EA FC 26 PRO - 11v11</title>
<style>
  body { margin: 0; background: #090a0d; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Tahoma, sans-serif; overflow: hidden; }
  .menu { background: linear-gradient(145deg, #161821, #0d0e12); padding: 30px 45px; border-radius: 16px; border: 2px solid #2a2e3d; text-align: center; box-shadow: 0 15px 40px rgba(0,0,0,0.95); }
  .menu h2 { color: #00ff88; margin-bottom: 20px; font-size: 26px; text-shadow: 0 0 10px rgba(0,255,136,0.3); }
  .menu select, .menu button { padding: 12px 18px; font-size: 16px; margin: 10px; border-radius: 8px; border: 1px solid #444; background: #1f222b; color: white; font-family: Tahoma; }
  .menu button { background: #00cc66; color: #000; cursor: pointer; font-weight: bold; width: 250px; border: none; transition: 0.2s; }
  .menu button:hover { background: #00ff88; transform: scale(1.03); }
  .game-area { display: none; flex-direction: column; align-items: center; }
  .hud-top { display: flex; justify-content: space-between; align-items: center; width: 1050px; background: rgba(15, 17, 22, 0.98); padding: 10px 25px; border-radius: 12px 12px 0 0; border: 2px solid #333; box-sizing: border-box; font-size: 20px; font-weight: bold; }
  canvas#pitch { background: #1b6336; border-left: 4px solid white; border-right: 4px solid white; box-shadow: 0 0 35px rgba(0,0,0,0.9); }
  .hud-bottom { display: flex; justify-content: space-between; align-items: center; width: 1050px; background: #12141a; padding: 8px 25px; border-radius: 0 0 12px 12px; border: 2px solid #333; box-sizing: border-box; }
  .player-card { display: flex; align-items: center; gap: 12px; font-weight: bold; font-size: 16px; color: #00ffcc; width: 320px; }
  .stamina-bar { width: 120px; height: 10px; background: #333; border-radius: 5px; overflow: hidden; border: 1px solid #666; }
  .stamina-fill { width: 100%; height: 100%; background: #00ff88; }
  canvas#radar { background: rgba(20, 80, 40, 0.8); border: 1px solid rgba(255,255,255,0.5); border-radius: 4px; }
  .controls { color: #aaa; font-size: 12px; width: 340px; text-align: left; }
  #restartBtn { position: absolute; top: 62%; padding: 12px 28px; font-size: 18px; cursor: pointer; background: #00cc66; color: #000; font-weight: bold; border: none; border-radius: 8px; display: none; z-index: 10; }
</style>
</head>
<body>

<div class="menu" id="menuScreen">
  <h2>⚽ EA FC 26 PRO - دوري النجوم</h2>
  <div>
    <label>فريقك: </label>
    <select id="myTeamSelect">
      <option value="hilal">الهلال (سالم، ميتروفيتش، نيفيز)</option>
      <option value="nassr">النصر (رونالدو، ماني، تاليسكا)</option>
      <option value="ittihad">الاتحاد (بنزيما، كانتي، ديابي)</option>
      <option value="real">ريال مدريد (مبابي، فينيسيوس، بيلينجهام)</option>
      <option value="barca">برشلونة (يامال، ليفاندوفسكي، رافينيا)</option>
    </select>
  </div>
  <div>
    <label>الخصم (AI): </label>
    <select id="aiTeamSelect">
      <option value="nassr">النصر (رونالدو، ماني، تاليسكا)</option>
      <option value="hilal">الهلال (سالم، ميتروفيتش، نيفيز)</option>
      <option value="ittihad">الاتحاد (بنزيما، كانتي، ديابي)</option>
      <option value="real" selected>ريال مدريد (مبابي، فينيسيوس، بيلينجهام)</option>
      <option value="barca">برشلونة (يامال، ليفاندوفسكي، رافينيا)</option>
    </select>
  </div>
  <div>
    <label>صعوبة الدفاع والـ AI: </label>
    <select id="aiLevel">
      <option value="hard">محترف (دفاع منظم)</option>
      <option value="legend" selected>أسطوري Ultimate (ضغط شرس وافتكاك 🔥)</option>
    </select>
  </div>
  <button onclick="startGame()">بدء المباراة 🏟️</button>
</div>

<div class="game-area" id="gameScreen">
  <div class="hud-top">
    <span id="pLabel">فريقك: 0</span>
    <span id="timer" style="background:#222; padding:4px 16px; border-radius:6px; border:1px solid #555;">02:30</span>
    <span id="aiLabel">الخصم: 0</span>
  </div>
  <canvas id="pitch" width="1050" height="580"></canvas>
  <button id="restartBtn" onclick="location.reload()">لعب مباراة جديدة 🔄</button>
  <div class="hud-bottom">
    <div class="player-card">
      <span id="activePlayerName">اللاعب: سالم</span>
      <div class="stamina-bar"><div class="stamina-fill" id="staminaFill"></div></div>
    </div>
    <canvas id="radar" width="140" height="78"></canvas>
    <div class="controls">الأسهم: حركة | <b>X</b>: تمرير | <b>Space</b>: تسديد | <b>Shift</b>: تبديل | <b>Z</b>: سرعة</div>
  </div>
</div>

<script>
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
function playSound(type) {
  if (audioCtx.state === 'suspended') audioCtx.resume();
  const osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
  osc.connect(gain); gain.connect(audioCtx.destination);
  const now = audioCtx.currentTime;
  if (type === 'kick') {
    osc.type = 'triangle'; osc.frequency.setValueAtTime(150, now); osc.frequency.exponentialRampToValueAtTime(40, now + 0.12);
    gain.gain.setValueAtTime(0.4, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.12);
    osc.start(now); osc.stop(now + 0.12);
  } else if (type === 'tackle') {
    osc.type = 'square'; osc.frequency.setValueAtTime(90, now); osc.frequency.exponentialRampToValueAtTime(30, now + 0.15);
    gain.gain.setValueAtTime(0.35, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.15);
    osc.start(now); osc.stop(now + 0.15);
  } else if (type === 'whistle') {
    osc.type = 'sine'; osc.frequency.setValueAtTime(2800, now); osc.frequency.setValueAtTime(2600, now + 0.15);
    gain.gain.setValueAtTime(0.25, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.45);
    osc.start(now); osc.stop(now + 0.45);
  } else if (type === 'goal') {
    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(300, now); osc.frequency.linearRampToValueAtTime(650, now + 0.6);
    gain.gain.setValueAtTime(0.3, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.85);
    osc.start(now); osc.stop(now + 0.85);
  }
}

// تحميل صورة حقيقية من مجلد images/ أو توليد صورة مرسومة احترافية تلقائياً
function loadPlayerAvatar(imgFile, num, bgColor, skinColor, hairColor, beard) {
  const c = document.createElement('canvas'); c.width = 44; c.height = 44;
  const x = c.getContext('2d');

  function drawFallback() {
    x.clearRect(0, 0, 44, 44);
    x.fillStyle = bgColor; x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.fill();
    x.strokeStyle = '#fff'; x.lineWidth = 2; x.stroke();
    // الرأس
    x.fillStyle = skinColor; x.beginPath(); x.arc(22, 18, 9, 0, Math.PI*2); x.fill();
    // الشعر
    x.fillStyle = hairColor; x.beginPath(); x.arc(22, 14, 9, Math.PI, 0); x.fill();
    if (beard) { x.fillStyle = hairColor; x.beginPath(); x.arc(22, 20, 8, 0.15*Math.PI, 0.85*Math.PI); x.fill(); }
    // رقم القميص
    x.fillStyle = '#000'; x.fillRect(14, 29, 16, 11);
    x.fillStyle = '#fff'; x.font = 'bold 10px Arial'; x.textAlign = 'center';
    x.fillText(num, 22, 38);
  }

  drawFallback();

  if (imgFile) {
    const img = new Image();
    img.src = 'images/' + imgFile;
    img.onload = () => {
      x.clearRect(0, 0, 44, 44);
      x.save();
      x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.clip();
      x.drawImage(img, 2, 2, 40, 40);
      x.restore();
      x.strokeStyle = bgColor; x.lineWidth = 3;
      x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.stroke();
    };
  }
  return c;
}

const teamsData = {
  hilal: {
    name: 'الهلال', color: '#0055ff', gk: '#002266', text: '#4da6ff',
    players: [
      { n: 'بونو', f: 'bono.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'كانسيلو', f: 'cancelo.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'كوليبالي', f: 'koulibaly.png', s: '#5c3818', h: '#111', b: true },
      { n: 'البليهي', f: 'bulayhi.png', s: '#d99b66', h: '#111', b: true },
      { n: 'لودي', f: 'lodi.png', s: '#f1c27d', h: '#332211', b: false },
      { n: 'نيفيز', f: 'neves.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'سافيتش', f: 'savic.png', s: '#ffdbac', h: '#332211', b: true },
      { n: 'مالكوم', f: 'malcom.png', s: '#c68642', h: '#111', b: false },
      { n: 'ليوناردو', f: 'leonardo.png', s: '#e0ac69', h: '#111', b: false },
      { n: 'ميتروفيتش', f: 'mitrovic.png', s: '#ffdbac', h: '#111', b: true },
      { n: 'سالم', f: 'salem.png', s: '#d99b66', h: '#111', b: true }
    ]
  },
  nassr: {
    name: 'النصر', color: '#ffcc00', gk: '#003399', text: '#ffdb4d',
    players: [
      { n: 'بينتو', f: 'bento.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'الغنام', f: 'ghannam.png', s: '#d99b66', h: '#111', b: true },
      { n: 'سيماكان', f: 'simakan.png', s: '#6f4421', h: '#111', b: true },
      { n: 'لابورت', f: 'laporte.png', s: '#ffdbac', h: '#6b4423', b: true },
      { n: 'بوشل', f: 'boushal.png', s: '#d99b66', h: '#111', b: true },
      { n: 'بروزوفيتش', f: 'brozovic.png', s: '#ffdbac', h: '#4a3018', b: true },
      { n: 'أوتافيو', f: 'otavio.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'تاليسكا', f: 'talisca.png', s: '#8d5524', h: '#d4af37', b: true },
      { n: 'أنجيلو', f: 'angelo.png', s: '#c68642', h: '#111', b: false },
      { n: 'رونالدو', f: 'ronaldo.png', s: '#e0ac69', h: '#111', b: false },
      { n: 'ماني', f: 'mane.png', s: '#5c3818', h: '#111', b: false }
    ]
  },
  ittihad: {
    name: 'الاتحاد', color: '#1a1a1a', gk: '#ffcc00', text: '#ffcc00',
    players: [
      { n: 'رايكوفيتش', f: 'rajkovic.png', s: '#ffdbac', h: '#222', b: true },
      { n: 'الشنقيطي', f: 'shanqeeti.png', s: '#8d5524', h: '#111', b: true },
      { n: 'العمري', f: 'amri.png', s: '#d99b66', h: '#111', b: true },
      { n: 'بيريرا', f: 'danilo.png', s: '#5c3818', h: '#111', b: true },
      { n: 'كادش', f: 'kadesh.png', s: '#d99b66', h: '#111', b: true },
      { n: 'كانتي', f: 'kante.png', s: '#5c3818', h: '#111', b: false },
      { n: 'فابينيو', f: 'fabinho.png', s: '#c68642', h: '#111', b: false },
      { n: 'عوار', f: 'aouar.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'ديابي', f: 'diaby.png', s: '#5c3818', h: '#111', b: false },
      { n: 'بنزيما', f: 'benzema.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'بيرجوين', f: 'bergwijn.png', s: '#8d5524', h: '#111', b: true }
    ]
  },
  real: {
    name: 'ريال مدريد', color: '#f2f2f2', gk: '#5500aa', text: '#ffffff',
    players: [
      { n: 'كورتوا', f: 'courtois.png', s: '#ffdbac', h: '#4a3018', b: true },
      { n: 'كارفاخال', f: 'carvajal.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'ميليتاو', f: 'militao.png', s: '#8d5524', h: '#111', b: true },
      { n: 'روديجر', f: 'rudiger.png', s: '#5c3818', h: '#111', b: true },
      { n: 'ميندي', f: 'mendy.png', s: '#5c3818', h: '#111', b: true },
      { n: 'فالفيردي', f: 'valverde.png', s: '#f1c27d', h: '#332211', b: false },
      { n: 'تشواميني', f: 'tchouameni.png', s: '#5c3818', h: '#111', b: true },
      { n: 'بيلينجهام', f: 'bellingham.png', s: '#c68642', h: '#111', b: false },
      { n: 'رودريجو', f: 'rodrygo.png', s: '#c68642', h: '#111', b: false },
      { n: 'مبابي', f: 'mbappe.png', s: '#8d5524', h: '#111', b: false },
      { n: 'فينيسيوس', f: 'vinicius.png', s: '#6f4421', h: '#111', b: false }
    ]
  },
  barca: {
    name: 'برشلونة', color: '#a50044', gk: '#004d98', text: '#ff4d88',
    players: [
      { n: 'شتيغن', f: 'stegen.png', s: '#ffdbac', h: '#d4af37', b: true },
      { n: 'كوندي', f: 'kounde.png', s: '#6f4421', h: '#111', b: true },
      { n: 'كوبارسي', f: 'cubarsi.png', s: '#ffdbac', h: '#332211', b: false },
      { n: 'مارتينيز', f: 'inigo.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'بالدي', f: 'balde.png', s: '#5c3818', h: '#111', b: false },
      { n: 'بيدري', f: 'pedri.png', s: '#f1c27d', h: '#222', b: false },
      { n: 'دي يونغ', f: 'dejong.png', s: '#ffdbac', h: '#d4af37', b: false },
      { n: 'أولمو', f: 'olmo.png', s: '#ffdbac', h: '#332211', b: false },
      { n: 'يامال', f: 'yamal.png', s: '#c68642', h: '#111', b: false },
      { n: 'ليفاندوفسكي', f: 'lewandowski.png', s: '#ffdbac', h: '#222', b: false },
      { n: 'رافينيا', f: 'raphinha.png', s: '#c68642', h: '#111', b: true }
    ]
  }
};

let myTeam, aiTeam, isUltimateAI = true;
const canvas = document.getElementById('pitch'), ctx = canvas.getContext('2d');
const rCanvas = document.getElementById('radar'), rCtx = rCanvas.getContext('2d');
let pScore = 0, aiScore = 0, timeLeft = 150, gameOver = false, started = false;
let activeIdx = 9, stamina = 100, aiPassCooldown = 0, tackleCooldown = 0;

const formationA = [
  { x: 35, y: 290, role: 'GK' },
  { x: 180, y: 85, role: 'DF' }, { x: 160, y: 220, role: 'DF' }, { x: 160, y: 360, role: 'DF' }, { x: 180, y: 495, role: 'DF' },
  { x: 330, y: 135, role: 'MF' }, { x: 310, y: 290, role: 'MF' }, { x: 330, y: 445, role: 'MF' },
  { x: 460, y: 105, role: 'FW' }, { x: 485, y: 290, role: 'FW' }, { x: 460, y: 475, role: 'FW' }
];

const formationB = [
  { x: 1015, y: 290, role: 'GK' },
  { x: 870, y: 85, role: 'DF' }, { x: 890, y: 220, role: 'DF' }, { x: 890, y: 360, role: 'DF' }, { x: 870, y: 495, role: 'DF' },
  { x: 720, y: 135, role: 'MF' }, { x: 740, y: 290, role: 'MF' }, { x: 720, y: 445, role: 'MF' },
  { x: 590, y: 105, role: 'FW' }, { x: 565, y: 290, role: 'FW' }, { x: 590, y: 475, role: 'FW' }
];

let teamA = [], teamB = [];
const ball = { x: 525, y: 290, r: 8, vx: 0, vy: 0 };
const keys = {};

function startGame() {
  myTeam = teamsData[document.getElementById('myTeamSelect').value];
  aiTeam = teamsData[document.getElementById('aiTeamSelect').value];
  isUltimateAI = document.getElementById('aiLevel').value === 'legend';

  teamA = formationA.map((p, i) => {
    const info = myTeam.players[i];
    return {
      ...p, homeX: p.x, homeY: p.y, r: 16, name: info.n,
      speed: p.role === 'GK' ? 3.6 : 4.1,
      avatar: loadPlayerAvatar(info.f, i + 1, p.role === 'GK' ? myTeam.gk : myTeam.color, info.s, info.h, info.b)
    };
  });

  teamB = formationB.map((p, i) => {
    const info = aiTeam.players[i];
    return {
      ...p, homeX: p.x, homeY: p.y, r: 16, name: info.n,
      speed: p.role === 'GK' ? (isUltimateAI ? 4.5 : 3.6) : (isUltimateAI ? 4.05 : 3.4),
      avatar: loadPlayerAvatar(info.f, i + 1, p.role === 'GK' ? aiTeam.gk : aiTeam.color, info.s, info.h, info.b)
    };
  });

  document.getElementById('menuScreen').style.display = 'none';
  document.getElementById('gameScreen').style.display = 'flex';
  document.getElementById('pLabel').style.color = myTeam.text;
  document.getElementById('aiLabel').style.color = aiTeam.text;
  started = true;
  playSound('whistle');
}

function switchNearestPlayer() {
  let minDist = Infinity, bestIdx = activeIdx;
  teamA.forEach((p, idx) => {
    if (p.role === 'GK') return;
    let d = Math.hypot(ball.x - p.x, ball.y - p.y);
    if (d < minDist) { minDist = d; bestIdx = idx; }
  });
  activeIdx = bestIdx;
}

function passToTeammate() {
  let p = teamA[activeIdx];
  if (Math.hypot(ball.x - p.x, ball.y - p.y) > p.r + ball.r + 18) return;
  let target = null, bestScore = Infinity;
  teamA.forEach((mate, idx) => {
    if (idx === activeIdx || mate.role === 'GK') return;
    let d = Math.hypot(mate.x - p.x, mate.y - p.y);
    if (d < bestScore && d > 50) { bestScore = d; target = mate; }
  });
  if (target) {
    let angle = Math.atan2(target.y - ball.y, target.x - ball.x);
    ball.vx = Math.cos(angle) * 11;
    ball.vy = Math.sin(angle) * 11;
    activeIdx = teamA.indexOf(target);
    playSound('kick');
  }
}

window.addEventListener('keydown', e => {
  if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') switchNearestPlayer();
  if (e.code === 'KeyX') passToTeammate();
  keys[e.code] = true;
});
window.addEventListener('keyup', e => keys[e.code] = false);

setInterval(() => {
  if (started && !gameOver && timeLeft > 0) {
    timeLeft--;
    let mins = String(Math.floor(timeLeft / 60)).padStart(2, '0');
    let secs = String(timeLeft % 60).padStart(2, '0');
    document.getElementById('timer').innerText = `${mins}:${secs}`;
    if (timeLeft === 0) {
      gameOver = true;
      playSound('whistle');
      document.getElementById('restartBtn').style.display = 'block';
    }
  }
}, 1000);

function resetPositions() {
  ball.x = 525; ball.y = 290; ball.vx = 0; ball.vy = 0;
  [...teamA, ...teamB].forEach(p => { p.x = p.homeX; p.y = p.homeY; });
  activeIdx = 9;
}

function moveTowards(entity, tx, ty, speed) {
  let dx = tx - entity.x, dy = ty - entity.y, dist = Math.hypot(dx, dy);
  if (dist > 4) { entity.x += (dx / dist) * speed; entity.y += (dy / dist) * speed; }
}

function update() {
  if (!started || gameOver) return;
  if (aiPassCooldown > 0) aiPassCooldown--;
  if (tackleCooldown > 0) tackleCooldown--;

  let p = teamA[activeIdx];
  document.getElementById('activePlayerName').innerText = `اللاعب: ${p.name}`;
  let sprinting = keys['KeyZ'] && stamina > 5;
  stamina = sprinting ? Math.max(0, stamina - 0.55) : Math.min(100, stamina + 0.35);
  document.getElementById('staminaFill').style.width = stamina + '%';

  let currentSpeed = sprinting ? p.speed * 1.45 : p.speed;
  if (keys['ArrowUp'] && p.y > p.r) p.y -= currentSpeed;
  if (keys['ArrowDown'] && p.y < canvas.height - p.r) p.y += currentSpeed;
  if (keys['ArrowLeft'] && p.x > p.r) p.x -= currentSpeed;
  if (keys['ArrowRight'] && p.x < canvas.width - p.r) p.x += currentSpeed;

  // تحرك فريقك
  let ballShiftX = (ball.x - 525) * 0.45;
  teamA.forEach((player, idx) => {
    if (idx === activeIdx) return;
    if (player.role === 'GK') moveTowards(player, player.homeX, Math.max(225, Math.min(355, ball.y)), player.speed);
    else moveTowards(player, Math.max(70, Math.min(970, player.homeX + ballShiftX)), player.homeY + (ball.y - 290) * 0.25, 2.6);
  });

  // ذكاء اصطناعي دفاعي وهجومي (AI Ultimate)
  let aiDists = teamB.map((ai, idx) => ({ idx, d: ai.role === 'GK' ? Infinity : Math.hypot(ball.x - ai.x, ball.y - ai.y) }))
                     .sort((a, b) => a.d - b.d);
  let chaser1 = aiDists[0].idx;
  let chaser2 = aiDists[1].idx;

  teamB.forEach((ai, idx) => {
    if (ai.role === 'GK') {
      moveTowards(ai, ai.homeX, Math.max(220, Math.min(360, ball.y)), ai.speed);
    } else if (idx === chaser1) {
      // انقضاض مباشر مع استباق حركة الكرة
      moveTowards(ai, ball.x + ball.vx * 3, ball.y + ball.vy * 3, ai.speed * 1.12);
    } else if (idx === chaser2 && aiDists[1].d < 340) {
      // تغطية مزدوجة وإغلاق زوايا التمرير والتسديد
      let blockX = (ball.x + 1015) / 2;
      let blockY = (ball.y + 290) / 2 + (ai.homeY > 290 ? 45 : -45);
      moveTowards(ai, isUltimateAI ? blockX : ball.x + 40, blockY, ai.speed);
    } else {
      // تكتل دفاعي متماسك (خط دفاع متأخر عند هجومك)
      let defShift = ball.x > 525 ? (ball.x - 525) * 0.55 : (ball.x - 525) * 0.45;
      let targetX = Math.max(140, Math.min(965, ai.homeX + defShift));
      let targetY = ai.homeY + (ball.y - 290) * 0.32;
      moveTowards(ai, targetX, targetY, 3.0);
    }
  });

  // التفاعل مع الكرة + افتكاك الدفاع
  [...teamA, ...teamB].forEach(pl => {
    let dx = ball.x - pl.x, dy = ball.y - pl.y, dist = Math.hypot(dx, dy);
    if (dist < pl.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let isUser = teamA.includes(pl) && teamA.indexOf(pl) === activeIdx;
      let power = 5.5;

      if (isUser && keys['Space']) {
        power = 14;
        playSound('kick');
      } else if (teamB.includes(pl)) {
        // افتكاك دفاعي قوي وتشتيت أو بناء هجمة مرتدة
        if (pl.x > 720 && pl.role === 'DF') {
          // المدافع يشتت الكرة أو يمررها للوسط
          let midMate = teamB.find(m => m.role === 'MF' || m.role === 'FW');
          angle = midMate ? Math.atan2(midMate.y - ball.y, midMate.x - ball.x) : Math.PI;
          power = 11.5;
          if (tackleCooldown === 0) { playSound('tackle'); tackleCooldown = 25; }
        } else if (pl.x < 340) {
          // تسديد ذكي في الزاوية البعيدة عن حارسك
          let aimY = teamA[0].y > 290 ? 240 : 340;
          angle = Math.atan2(aimY - ball.y, 0 - ball.x);
          power = 13;
          playSound('kick');
        } else if (aiPassCooldown === 0 && pl.role !== 'GK') {
          let forwardMate = teamB.find(m => m !== pl && m.x < pl.x - 90 && Math.abs(m.y - pl.y) < 230);
          if (forwardMate) {
            angle = Math.atan2(forwardMate.y - ball.y, forwardMate.x - ball.x);
            power = 10.5;
            aiPassCooldown = 40;
            playSound('kick');
          }
        }
      }
      ball.vx = Math.cos(angle) * power;
      ball.vy = Math.sin(angle) * power;
    }
  });

  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.985; ball.vy *= 0.985;

  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 220 && ball.y < 360) { aiScore++; playSound('goal'); resetPositions(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 220 && ball.y < 360) { pScore++; playSound('goal'); resetPositions(); } else ball.vx *= -1;
  }

  document.getElementById('pLabel').innerText = `${myTeam.name}: ${pScore}`;
  document.getElementById('aiLabel').innerText = `${aiTeam.name}: ${aiScore}`;
}

function draw() {
  if (!started) return;
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  for (let i = 0; i < 14; i++) {
    ctx.fillStyle = i % 2 === 0 ? '#1b6336' : '#20703e';
    ctx.fillRect(i * 75, 0, 75, 580);
  }

  ctx.strokeStyle = 'rgba(255,255,255,0.65)'; ctx.lineWidth = 2.5;
  ctx.beginPath(); ctx.moveTo(525, 0); ctx.lineTo(525, 580); ctx.stroke();
  ctx.beginPath(); ctx.arc(525, 290, 75, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeRect(0, 150, 125, 280); ctx.strokeRect(925, 150, 125, 280);

  ctx.fillStyle = 'white';
  ctx.fillRect(0, 220, 8, 140); ctx.fillRect(1042, 220, 8, 140);

  teamA.forEach((p, idx) => {
    if (idx === activeIdx) {
      ctx.strokeStyle = '#00ffff'; ctx.lineWidth = 3;
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r + 5, 0, Math.PI * 2); ctx.stroke();
    }
    ctx.drawImage(p.avatar, p.x - 22, p.y - 22);
    ctx.fillStyle = 'white'; ctx.font = 'bold 11px Tahoma'; ctx.textAlign = 'center';
    ctx.fillText(p.name, p.x, p.y + 31);
  });

  teamB.forEach(ai => {
    ctx.drawImage(ai.avatar, ai.x - 22, ai.y - 22);
    ctx.fillStyle = '#ffdddd'; ctx.font = 'bold 11px Tahoma'; ctx.textAlign = 'center';
    ctx.fillText(ai.name, ai.x, ai.y + 31);
  });

  ctx.fillStyle = '#fff';
  ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
  ctx.strokeStyle = '#000'; ctx.lineWidth = 2; ctx.stroke();

  // رسم الرادار المصغر في الأسفل
  rCtx.clearRect(0, 0, 140, 78);
  rCtx.strokeStyle = 'rgba(255,255,255,0.4)';
  rCtx.strokeRect(0, 0, 140, 78);
  rCtx.beginPath(); rCtx.moveTo(70, 0); rCtx.lineTo(70, 78); rCtx.stroke();
  teamA.forEach(p => { rCtx.fillStyle = '#00ffff'; rCtx.fillRect(p.x * (140/1050) - 2, p.y * (78/580) - 2, 4, 4); });
  teamB.forEach(ai => { rCtx.fillStyle = '#ff4444'; rCtx.fillRect(ai.x * (140/1050) - 2, ai.y * (78/580) - 2, 4, 4); });
  rCtx.fillStyle = '#fff'; rCtx.fillRect(ball.x * (140/1050) - 2, ball.y * (78/580) - 2, 4, 4);

  if (gameOver) {
    ctx.fillStyle = 'rgba(0,0,0,0.85)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#00ff88'; ctx.font = 'bold 44px Tahoma'; ctx.textAlign = 'center';
    let msg = pScore > aiScore ? `مبروك فوز ${myTeam.name} بالبطولة! 🏆` : (pScore < aiScore ? `فاز ${aiTeam.name}! حاول مجدداً` : 'نهاية المباراة بالتعادل! 🤝');
    ctx.fillText(msg, 525, 280);
  }
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
