<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>EA FC 26 ULTIMATE - 11v11</title>
<style>
  body { margin: 0; background: #07080a; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Tahoma, sans-serif; overflow: hidden; user-select: none; }
  .menu { background: linear-gradient(145deg, #161922, #0c0d12); padding: 30px 45px; border-radius: 18px; border: 2px solid #2d3242; text-align: center; box-shadow: 0 20px 50px rgba(0,0,0,0.95); max-width: 480px; }
  .menu h2 { color: #00ff88; margin-bottom: 5px; font-size: 28px; text-shadow: 0 0 15px rgba(0,255,136,0.4); }
  .menu p { color: #8892b0; font-size: 13px; margin-bottom: 20px; }
  .row { margin: 12px 0; display: flex; justify-content: space-between; align-items: center; gap: 15px; }
  .menu select { padding: 10px 14px; font-size: 15px; border-radius: 8px; border: 1px solid #444; background: #1e222d; color: white; font-family: Tahoma; width: 250px; }
  .menu button { margin-top: 20px; padding: 14px 25px; font-size: 18px; background: linear-gradient(90deg, #00cc66, #00ff88); color: #000; cursor: pointer; font-weight: bold; width: 100%; border: none; border-radius: 10px; transition: 0.2s; }
  .menu button:hover { transform: scale(1.03); box-shadow: 0 0 20px rgba(0,255,136,0.5); }
  .game-area { display: none; flex-direction: column; align-items: center; position: relative; }
  .hud-top { display: flex; justify-content: space-between; align-items: center; width: 1050px; background: rgba(12, 14, 19, 0.98); padding: 10px 25px; border-radius: 12px 12px 0 0; border: 2px solid #2e3340; box-sizing: border-box; font-size: 19px; font-weight: bold; }
  .badge { background: #222632; padding: 4px 14px; border-radius: 6px; border: 1px solid #444; font-size: 15px; color: #00ff88; }
  canvas#pitch { background: #1a5e33; border-left: 4px solid white; border-right: 4px solid white; box-shadow: 0 0 40px rgba(0,0,0,0.95); }
  .hud-bottom { display: flex; justify-content: space-between; align-items: center; width: 1050px; background: #111319; padding: 8px 25px; border-radius: 0 0 12px 12px; border: 2px solid #2e3340; box-sizing: border-box; }
  .player-card { display: flex; align-items: center; gap: 12px; font-weight: bold; font-size: 16px; color: #00ffcc; width: 320px; }
  .stamina-bar { width: 110px; height: 10px; background: #2a2e39; border-radius: 5px; overflow: hidden; border: 1px solid #555; }
  .stamina-fill { width: 100%; height: 100%; background: #00ff88; }
  canvas#radar { background: rgba(18, 72, 36, 0.85); border: 1px solid rgba(255,255,255,0.5); border-radius: 4px; }
  .controls { color: #9aa5b1; font-size: 12px; width: 350px; text-align: left; }
  #banner { position: absolute; top: 42%; background: rgba(0,0,0,0.85); padding: 15px 40px; border-radius: 12px; border: 2px solid #00ff88; font-size: 30px; font-weight: bold; color: #fff; display: none; pointer-events: none; z-index: 20; text-align: center; }
  #restartBtn { position: absolute; top: 62%; padding: 12px 30px; font-size: 18px; cursor: pointer; background: #00ff88; color: #000; font-weight: bold; border: none; border-radius: 8px; display: none; z-index: 25; }
</style>
</head>
<body>

<div class="menu" id="menuScreen">
  <h2>🏆 EA FC 26 ULTIMATE</h2>
  <p>11 ضد 11 • شوطين • بطاقات تحكيمية • ركلات ترجيح</p>
  <div class="row">
    <label>فريقك:</label>
    <select id="myTeamSelect">
      <option value="hilal">الهلال (سالم، ميتروفيتش، نيفيز)</option>
      <option value="nassr">النصر (رونالدو، ماني، تاليسكا)</option>
      <option value="ittihad">الاتحاد (بنزيما، كانتي، ديابي)</option>
      <option value="ahli">الأهلي (محرز، فيرمينو، توني)</option>
      <option value="real">ريال مدريد (مبابي، فينيسيوس، بيلينجهام)</option>
      <option value="barca">برشلونة (يامال، ليفاندوفسكي، رافينيا)</option>
      <option value="city">مانشستر سيتي (هالاند، دي بروين، فودين)</option>
    </select>
  </div>
  <div class="row">
    <label>الخصم (AI):</label>
    <select id="aiTeamSelect">
      <option value="nassr">النصر (رونالدو، ماني، تاليسكا)</option>
      <option value="hilal">الهلال (سالم، ميتروفيتش، نيفيز)</option>
      <option value="ittihad">الاتحاد (بنزيما، كانتي، ديابي)</option>
      <option value="ahli">الأهلي (محرز، فيرمينو، توني)</option>
      <option value="real" selected>ريال مدريد (مبابي، فينيسيوس، بيلينجهام)</option>
      <option value="barca">برشلونة (يامال، ليفاندوفسكي، رافينيا)</option>
      <option value="city">مانشستر سيتي (هالاند، دي بروين، فودين)</option>
    </select>
  </div>
  <div class="row">
    <label>مستوى الذكاء الاصطناعي:</label>
    <select id="aiLevel">
      <option value="hard">محترف (تكتيك متوازن)</option>
      <option value="legend" selected>أسطوري Ultimate (دفاع وهجوم خارق 🔥)</option>
    </select>
  </div>
  <button onclick="startGame()">انطلاق المباراة 🏟️</button>
</div>

<div class="game-area" id="gameScreen">
  <div class="hud-top">
    <span id="pLabel">فريقك: 0</span>
    <div style="display:flex; gap:12px; align-items:center;">
      <span class="badge" id="halfLabel">الشوط 1</span>
      <span id="timer" style="background:#222; padding:4px 16px; border-radius:6px; border:1px solid #555;">01:30</span>
    </div>
    <span id="aiLabel">الخصم: 0</span>
  </div>
  <canvas id="pitch" width="1050" height="580"></canvas>
  <div id="banner">هدف! ⚽</div>
  <button id="restartBtn" onclick="location.reload()">لعب بطولة جديدة 🔄</button>
  <div class="hud-bottom">
    <div class="player-card">
      <span id="activePlayerName">اللاعب: سالم</span>
      <div class="stamina-bar"><div class="stamina-fill" id="staminaFill"></div></div>
    </div>
    <canvas id="radar" width="140" height="78"></canvas>
    <div class="controls">الأسهم: حركة | <b>X</b>: تمرير | <b>Space</b>: تسديد | <b>Shift</b>: تبديل | <b>Z</b>: سرعة | <b>C</b>: تزحلق</div>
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
    osc.type = 'square'; osc.frequency.setValueAtTime(85, now); osc.frequency.exponentialRampToValueAtTime(25, now + 0.16);
    gain.gain.setValueAtTime(0.35, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.16);
    osc.start(now); osc.stop(now + 0.16);
  } else if (type === 'whistle') {
    osc.type = 'sine'; osc.frequency.setValueAtTime(2850, now); osc.frequency.setValueAtTime(2650, now + 0.15);
    gain.gain.setValueAtTime(0.25, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.45);
    osc.start(now); osc.stop(now + 0.45);
  } else if (type === 'goal') {
    osc.type = 'sawtooth'; osc.frequency.setValueAtTime(300, now); osc.frequency.linearRampToValueAtTime(680, now + 0.65);
    gain.gain.setValueAtTime(0.3, now); gain.gain.exponentialRampToValueAtTime(0.01, now + 0.9);
    osc.start(now); osc.stop(now + 0.9);
  }
}

function showBanner(text, duration = 1600, color = '#00ff88') {
  const b = document.getElementById('banner');
  b.innerHTML = text;
  b.style.borderColor = color;
  b.style.display = 'block';
  if (duration > 0) setTimeout(() => { b.style.display = 'none'; }, duration);
}

function loadPlayerAvatar(imgFile, num, bgColor, skinColor, hairColor, beard) {
  const c = document.createElement('canvas'); c.width = 44; c.height = 44;
  const x = c.getContext('2d');
  function drawFallback() {
    x.clearRect(0, 0, 44, 44);
    x.fillStyle = bgColor; x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.fill();
    x.strokeStyle = '#fff'; x.lineWidth = 2; x.stroke();
    x.fillStyle = skinColor; x.beginPath(); x.arc(22, 18, 9, 0, Math.PI*2); x.fill();
    x.fillStyle = hairColor; x.beginPath(); x.arc(22, 14, 9, Math.PI, 0); x.fill();
    if (beard) { x.fillStyle = hairColor; x.beginPath(); x.arc(22, 20, 8, 0.15*Math.PI, 0.85*Math.PI); x.fill(); }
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
      x.save(); x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.clip();
      x.drawImage(img, 2, 2, 40, 40); x.restore();
      x.strokeStyle = bgColor; x.lineWidth = 3; x.beginPath(); x.arc(22, 22, 20, 0, Math.PI*2); x.stroke();
    };
  }
  return c;
}

const teamsData = {
  hilal: {
    name: 'الهلال', color: '#0055ff', gk: '#002266', text: '#4da6ff',
    players: [
      { n: 'بونو', f: 'bono.png', s: '#e0ac69', h: '#111', b: true }, { n: 'كانسيلو', f: 'cancelo.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'كوليبالي', f: 'koulibaly.png', s: '#5c3818', h: '#111', b: true }, { n: 'البليهي', f: 'bulayhi.png', s: '#d99b66', h: '#111', b: true },
      { n: 'لودي', f: 'lodi.png', s: '#f1c27d', h: '#332211', b: false }, { n: 'نيفيز', f: 'neves.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'سافيتش', f: 'savic.png', s: '#ffdbac', h: '#332211', b: true }, { n: 'مالكوم', f: 'malcom.png', s: '#c68642', h: '#111', b: false },
      { n: 'ليوناردو', f: 'leonardo.png', s: '#e0ac69', h: '#111', b: false }, { n: 'ميتروفيتش', f: 'mitrovic.png', s: '#ffdbac', h: '#111', b: true },
      { n: 'سالم', f: 'salem.png', s: '#d99b66', h: '#111', b: true }
    ]
  },
  nassr: {
    name: 'النصر', color: '#ffcc00', gk: '#003399', text: '#ffdb4d',
    players: [
      { n: 'بينتو', f: 'bento.png', s: '#f1c27d', h: '#222', b: true }, { n: 'الغنام', f: 'ghannam.png', s: '#d99b66', h: '#111', b: true },
      { n: 'سيماكان', f: 'simakan.png', s: '#6f4421', h: '#111', b: true }, { n: 'لابورت', f: 'laporte.png', s: '#ffdbac', h: '#6b4423', b: true },
      { n: 'بوشل', f: 'boushal.png', s: '#d99b66', h: '#111', b: true }, { n: 'بروزوفيتش', f: 'brozovic.png', s: '#ffdbac', h: '#4a3018', b: true },
      { n: 'أوتافيو', f: 'otavio.png', s: '#e0ac69', h: '#111', b: true }, { n: 'تاليسكا', f: 'talisca.png', s: '#8d5524', h: '#d4af37', b: true },
      { n: 'أنجيلو', f: 'angelo.png', s: '#c68642', h: '#111', b: false }, { n: 'رونالدو', f: 'ronaldo.png', s: '#e0ac69', h: '#111', b: false },
      { n: 'ماني', f: 'mane.png', s: '#5c3818', h: '#111', b: false }
    ]
  },
  ittihad: {
    name: 'الاتحاد', color: '#1a1a1a', gk: '#ffcc00', text: '#ffcc00',
    players: [
      { n: 'رايكوفيتش', f: 'rajkovic.png', s: '#ffdbac', h: '#222', b: true }, { n: 'الشنقيطي', f: 'shanqeeti.png', s: '#8d5524', h: '#111', b: true },
      { n: 'العمري', f: 'amri.png', s: '#d99b66', h: '#111', b: true }, { n: 'بيريرا', f: 'danilo.png', s: '#5c3818', h: '#111', b: true },
      { n: 'كادش', f: 'kadesh.png', s: '#d99b66', h: '#111', b: true }, { n: 'كانتي', f: 'kante.png', s: '#5c3818', h: '#111', b: false },
      { n: 'فابينيو', f: 'fabinho.png', s: '#c68642', h: '#111', b: false }, { n: 'عوار', f: 'aouar.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'ديابي', f: 'diaby.png', s: '#5c3818', h: '#111', b: false }, { n: 'بنزيما', f: 'benzema.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'بيرجوين', f: 'bergwijn.png', s: '#8d5524', h: '#111', b: true }
    ]
  },
  ahli: {
    name: 'الأهلي', color: '#009933', gk: '#004d1a', text: '#33cc66',
    players: [
      { n: 'ميندي', f: 'emendy.png', s: '#5c3818', h: '#111', b: true }, { n: 'مجرشي', f: 'majrashi.png', s: '#d99b66', h: '#111', b: true },
      { n: 'إيبانيز', f: 'ibanez.png', s: '#e0ac69', h: '#111', b: true }, { n: 'ديميرال', f: 'demiral.png', s: '#f1c27d', h: '#111', b: true },
      { n: 'العمار', f: 'ammar.png', s: '#d99b66', h: '#111', b: true }, { n: 'كيسيه', f: 'kessie.png', s: '#5c3818', h: '#111', b: true },
      { n: 'فيغا', f: 'veiga.png', s: '#ffdbac', h: '#332211', b: false }, { n: 'محرز', f: 'mahrez.png', s: '#e0ac69', h: '#111', b: true },
      { n: 'فيرمينو', f: 'firmino.png', s: '#c68642', h: '#111', b: false }, { n: 'توني', f: 'toney.png', s: '#6f4421', h: '#111', b: true },
      { n: 'البريكان', f: 'buraikan.png', s: '#d99b66', h: '#111', b: true }
    ]
  },
  real: {
    name: 'ريال مدريد', color: '#f2f2f2', gk: '#5500aa', text: '#ffffff',
    players: [
      { n: 'كورتوا', f: 'courtois.png', s: '#ffdbac', h: '#4a3018', b: true }, { n: 'كارفاخال', f: 'carvajal.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'ميليتاو', f: 'militao.png', s: '#8d5524', h: '#111', b: true }, { n: 'روديجر', f: 'rudiger.png', s: '#5c3818', h: '#111', b: true },
      { n: 'ميندي', f: 'mendy.png', s: '#5c3818', h: '#111', b: true }, { n: 'فالفيردي', f: 'valverde.png', s: '#f1c27d', h: '#332211', b: false },
      { n: 'تشواميني', f: 'tchouameni.png', s: '#5c3818', h: '#111', b: true }, { n: 'بيلينجهام', f: 'bellingham.png', s: '#c68642', h: '#111', b: false },
      { n: 'رودريجو', f: 'rodrygo.png', s: '#c68642', h: '#111', b: false }, { n: 'مبابي', f: 'mbappe.png', s: '#8d5524', h: '#111', b: false },
      { n: 'فينيسيوس', f: 'vinicius.png', s: '#6f4421', h: '#111', b: false }
    ]
  },
  barca: {
    name: 'برشلونة', color: '#a50044', gk: '#004d98', text: '#ff4d88',
    players: [
      { n: 'شتيغن', f: 'stegen.png', s: '#ffdbac', h: '#d4af37', b: true }, { n: 'كوندي', f: 'kounde.png', s: '#6f4421', h: '#111', b: true },
      { n: 'كوبارسي', f: 'cubarsi.png', s: '#ffdbac', h: '#332211', b: false }, { n: 'مارتينيز', f: 'inigo.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'بالدي', f: 'balde.png', s: '#5c3818', h: '#111', b: false }, { n: 'بيدري', f: 'pedri.png', s: '#f1c27d', h: '#222', b: false },
      { n: 'دي يونغ', f: 'dejong.png', s: '#ffdbac', h: '#d4af37', b: false }, { n: 'أولمو', f: 'olmo.png', s: '#ffdbac', h: '#332211', b: false },
      { n: 'يامال', f: 'yamal.png', s: '#c68642', h: '#111', b: false }, { n: 'ليفاندوفسكي', f: 'lewandowski.png', s: '#ffdbac', h: '#222', b: false },
      { n: 'رافينيا', f: 'raphinha.png', s: '#c68642', h: '#111', b: true }
    ]
  },
  city: {
    name: 'مانشستر سيتي', color: '#6cabdd', gk: '#222222', text: '#87cefa',
    players: [
      { n: 'إيدرسون', f: 'ederson.png', s: '#e0ac69', h: '#111', b: true }, { n: 'ووكر', f: 'walker.png', s: '#6f4421', h: '#111', b: true },
      { n: 'دياز', f: 'dias.png', s: '#f1c27d', h: '#222', b: true }, { n: 'جفارديول', f: 'gvardiol.png', s: '#ffdbac', h: '#332211', b: true },
      { n: 'آكي', f: 'ake.png', s: '#5c3818', h: '#111', b: true }, { n: 'رودري', f: 'rodri.png', s: '#f1c27d', h: '#222', b: false },
      { n: 'دي بروين', f: 'kdb.png', s: '#ffdbac', h: '#d4af37', b: false }, { n: 'سيلفا', f: 'silva.png', s: '#f1c27d', h: '#222', b: true },
      { n: 'فودين', f: 'foden.png', s: '#ffdbac', h: '#332211', b: false }, { n: 'هالاند', f: 'haaland.png', s: '#ffdbac', h: '#f5deb3', b: false },
      { n: 'دوكو', f: 'doku.png', s: '#5c3818', h: '#111', b: false }
    ]
  }
};

let myTeam, aiTeam, isUltimateAI = true;
const canvas = document.getElementById('pitch'), ctx = canvas.getContext('2d');
const rCanvas = document.getElementById('radar'), rCtx = rCanvas.getContext('2d');
let pScore = 0, aiScore = 0, half = 1, timeLeft = 90, mode = 'match', started = false;
let activeIdx = 9, stamina = 100, aiPassCooldown = 0, foulCooldown = 0, slideTimer = 0;

// متغيرات ركلات الترجيح
let penRound = 1, penPScore = 0, penAiScore = 0, penTurn = 'player', penShotActive = false, penAimY = 290;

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
    return { ...p, homeX: p.x, homeY: p.y, r: 16, name: info.n, yellow: 0, red: false,
      speed: p.role === 'GK' ? 3.6 : 4.1,
      avatar: loadPlayerAvatar(info.f, i + 1, p.role === 'GK' ? myTeam.gk : myTeam.color, info.s, info.h, info.b)
    };
  });

  teamB = formationB.map((p, i) => {
    const info = aiTeam.players[i];
    return { ...p, homeX: p.x, homeY: p.y, r: 16, name: info.n, yellow: 0, red: false,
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
  showBanner('بداية الشوط الأول! ⚽');
}

function switchNearestPlayer() {
  let minDist = Infinity, bestIdx = activeIdx;
  teamA.forEach((p, idx) => {
    if (p.role === 'GK' || p.red) return;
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
    if (idx === activeIdx || mate.role === 'GK' || mate.red) return;
    let d = Math.hypot(mate.x - p.x, mate.y - p.y);
    if (d < bestScore && d > 50) { bestScore = d; target = mate; }
  });
  if (target) {
    let angle = Math.atan2(target.y - ball.y, target.x - ball.x);
    ball.vx = Math.cos(angle) * 11.5; ball.vy = Math.sin(angle) * 11.5;
    activeIdx = teamA.indexOf(target);
    playSound('kick');
  }
}

window.addEventListener('keydown', e => {
  if (mode === 'match') {
    if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') switchNearestPlayer();
    if (e.code === 'KeyX') passToTeammate();
    if (e.code === 'KeyC' && slideTimer === 0) slideTimer = 15;
  } else if (mode === 'penalties' && penTurn === 'player' && !penShotActive) {
    if (e.code === 'Space') shootPenaltyPlayer();
  }
  keys[e.code] = true;
});
window.addEventListener('keyup', e => keys[e.code] = false);

setInterval(() => {
  if (started && mode === 'match' && timeLeft > 0) {
    timeLeft--;
    let mins = String(Math.floor(timeLeft / 60)).padStart(2, '0');
    let secs = String(timeLeft % 60).padStart(2, '0');
    document.getElementById('timer').innerText = `${mins}:${secs}`;
    if (timeLeft === 0) {
      playSound('whistle');
      if (half === 1) {
        half = 2; timeLeft = 90;
        document.getElementById('halfLabel').innerText = 'الشوط 2';
        resetPositions();
        showBanner('بداية الشوط الثاني! 🔥');
      } else {
        if (pScore !== aiScore) {
          mode = 'gameover';
          document.getElementById('restartBtn').style.display = 'block';
        } else {
          startPenalties();
        }
      }
    }
  }
}, 1000);

function startPenalties() {
  mode = 'penalties';
  document.getElementById('halfLabel').innerText = 'ركلات الترجيح 🎯';
  document.getElementById('timer').innerText = '0 - 0';
  setupPenaltyTurn();
  showBanner('ركلات الترجيح الحاسمة! 🎯<br><small>الأسهم لتوجيه التسديدة أو الحارس • Space للتسديد</small>', 2800);
}

function setupPenaltyTurn() {
  penShotActive = false;
  ball.x = 890; ball.y = 290; ball.vx = 0; ball.vy = 0;
  teamA[9].x = 865; teamA[9].y = 290;
  teamB[0].x = 1025; teamB[0].y = 290;
  teamB[9].x = 865; teamB[9].y = 290;
  teamA[0].x = 1025; teamA[0].y = 290;
}

function shootPenaltyPlayer() {
  penShotActive = true;
  playSound('kick');
  let angle = Math.atan2(penAimY - ball.y, 1040 - ball.x);
  ball.vx = Math.cos(angle) * 14;
  ball.vy = Math.sin(angle) * 14;
  // حارس الخصم يقفز لزاوية عشوائية
  let diveY = [235, 290, 345][Math.floor(Math.random() * 3)];
  teamB[0].targetDiveY = diveY;
}

function resetPositions() {
  ball.x = 525; ball.y = 290; ball.vx = 0; ball.vy = 0;
  [...teamA, ...teamB].forEach(p => { if (!p.red) { p.x = p.homeX; p.y = p.homeY; } });
  if (!teamA[9].red) activeIdx = 9; else switchNearestPlayer();
}

function moveTowards(entity, tx, ty, speed) {
  let dx = tx - entity.x, dy = ty - entity.y, dist = Math.hypot(dx, dy);
  if (dist > 4) { entity.x += (dx / dist) * speed; entity.y += (dy / dist) * speed; }
}

function update() {
  if (!started || mode === 'gameover') return;

  if (mode === 'penalties') {
    if (penTurn === 'player') {
      if (!penShotActive) {
        if (keys['ArrowUp'] && penAimY > 225) penAimY -= 3.5;
        if (keys['ArrowDown'] && penAimY < 355) penAimY += 3.5;
      } else {
        ball.x += ball.vx; ball.y += ball.vy;
        moveTowards(teamB[0], 1025, teamB[0].targetDiveY, 5.5);
        if (Math.hypot(ball.x - teamB[0].x, ball.y - teamB[0].y) < 24) {
          playSound('tackle'); showBanner('تصدى لها الحارس! 🧤', 1400, '#ff4444');
          nextPenaltyTurn();
        } else if (ball.x > 1038) {
          penPScore++; playSound('goal'); showBanner('هدف من ركلة ترجيح! ⚽', 1400);
          nextPenaltyTurn();
        }
      }
    } else {
      // دور الخصم في ركلات الترجيح (أنت تتحكم بالحارس بالأسهم)
      if (keys['ArrowUp'] && teamA[0].y > 225) teamA[0].y -= 5;
      if (keys['ArrowDown'] && teamA[0].y < 355) teamA[0].y += 5;
      if (!penShotActive) {
        penShotActive = true;
        setTimeout(() => {
          if (mode !== 'penalties') return;
          playSound('kick');
          let targetY = [235, 290, 345][Math.floor(Math.random() * 3)];
          let angle = Math.atan2(targetY - ball.y, 1040 - ball.x);
          ball.vx = Math.cos(angle) * 13.5; ball.vy = Math.sin(angle) * 13.5;
        }, 900);
      } else {
        ball.x += ball.vx; ball.y += ball.vy;
        if (Math.hypot(ball.x - teamA[0].x, ball.y - teamA[0].y) < 24) {
          playSound('tackle'); showBanner('تصدّي رائع من حارسك! 🧤', 1400);
          nextPenaltyTurn();
        } else if (ball.x > 1038) {
          penAiScore++; playSound('goal'); showBanner('سجل الخصم! ⚽', 1400, '#ff4444');
          nextPenaltyTurn();
        }
      }
    }
    document.getElementById('timer').innerText = `${penPScore} - ${penAiScore}`;
    return;
  }

  // وضع المباراة العادية
  if (aiPassCooldown > 0) aiPassCooldown--;
  if (foulCooldown > 0) foulCooldown--;
  if (slideTimer > 0) slideTimer--;

  let p = teamA[activeIdx];
  if (p.red) switchNearestPlayer();
  document.getElementById('activePlayerName').innerText = `اللاعب: ${p.name}`;
  let sprinting = keys['KeyZ'] && stamina > 5;
  stamina = sprinting ? Math.max(0, stamina - 0.55) : Math.min(100, stamina + 0.35);
  document.getElementById('staminaFill').style.width = stamina + '%';

  let currentSpeed = slideTimer > 0 ? p.speed * 1.65 : (sprinting ? p.speed * 1.45 : p.speed);
  if (keys['ArrowUp'] && p.y > p.r) p.y -= currentSpeed;
  if (keys['ArrowDown'] && p.y < canvas.height - p.r) p.y += currentSpeed;
  if (keys['ArrowLeft'] && p.x > p.r) p.x -= currentSpeed;
  if (keys['ArrowRight'] && p.x < canvas.width - p.r) p.x += currentSpeed;

  // فحص التزحلق والبطاقات التحكيمية
  if (slideTimer > 0 && foulCooldown === 0) {
    teamB.forEach(ai => {
      if (!ai.red && Math.hypot(p.x - ai.x, p.y - ai.y) < 26 && Math.hypot(ball.x - ai.x, ball.y - ai.y) > 25) {
        foulCooldown = 120;
        p.yellow++;
        playSound('whistle');
        if (p.yellow >= 2) {
          p.red = true; p.x = -100;
          showBanner(`بطاقة حمراء وطرد لـ ${p.name}! 🟥`, 2000, '#ff3333');
          switchNearestPlayer();
        } else {
          showBanner(`خطأ وبطاقة صفراء على ${p.name}! 🟨`, 1800, '#ffcc00');
        }
        ball.x = ai.x; ball.y = ai.y; ball.vx = 0; ball.vy = 0;
      }
    });
  }

  let ballShiftX = (ball.x - 525) * 0.45;
  teamA.forEach((player, idx) => {
    if (idx === activeIdx || player.red) return;
    if (player.role === 'GK') moveTowards(player, player.homeX, Math.max(225, Math.min(355, ball.y)), player.speed);
    else moveTowards(player, Math.max(70, Math.min(970, player.homeX + ballShiftX)), player.homeY + (ball.y - 290) * 0.25, 2.6);
  });

  // ذكاء اصطناعي دفاعي وهجومي (AI Ultimate)
  let aiDists = teamB.map((ai, idx) => ({ idx, d: (ai.role === 'GK' || ai.red) ? Infinity : Math.hypot(ball.x - ai.x, ball.y - ai.y) }))
                     .sort((a, b) => a.d - b.d);
  let chaser1 = aiDists[0].idx;
  let chaser2 = aiDists[1].idx;

  teamB.forEach((ai, idx) => {
    if (ai.red) return;
    if (ai.role === 'GK') {
      moveTowards(ai, ai.homeX, Math.max(220, Math.min(360, ball.y)), ai.speed);
    } else if (idx === chaser1) {
      moveTowards(ai, ball.x + ball.vx * 3, ball.y + ball.vy * 3, ai.speed * 1.12);
    } else if (idx === chaser2 && aiDists[1].d < 340) {
      let blockX = (ball.x + 1015) / 2;
      let blockY = (ball.y + 290) / 2 + (ai.homeY > 290 ? 45 : -45);
      moveTowards(ai, isUltimateAI ? blockX : ball.x + 40, blockY, ai.speed);
    } else {
      let defShift = ball.x > 525 ? (ball.x - 525) * 0.55 : (ball.x - 525) * 0.45;
      moveTowards(ai, Math.max(140, Math.min(965, ai.homeX + defShift)), ai.homeY + (ball.y - 290) * 0.32, 3.0);
    }
  });

  [...teamA, ...teamB].forEach(pl => {
    if (pl.red) return;
    let dx = ball.x - pl.x, dy = ball.y - pl.y, dist = Math.hypot(dx, dy);
    if (dist < pl.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let isUser = teamA.includes(pl) && teamA.indexOf(pl) === activeIdx;
      let power = 5.5;

      if (isUser && keys['Space']) {
        power = 14.5; playSound('kick');
      } else if (teamB.includes(pl)) {
        if (pl.x > 720 && pl.role === 'DF') {
          let midMate = teamB.find(m => !m.red && (m.role === 'MF' || m.role === 'FW'));
          angle = midMate ? Math.atan2(midMate.y - ball.y, midMate.x - ball.x) : Math.PI;
          power = 11.5; playSound('tackle');
        } else if (pl.x < 340) {
          let aimY = teamA[0].y > 290 ? 240 : 340;
          angle = Math.atan2(aimY - ball.y, 0 - ball.x);
          power = 13; playSound('kick');
        } else if (aiPassCooldown === 0 && pl.role !== 'GK') {
          let forwardMate = teamB.find(m => !m.red && m !== pl && m.x < pl.x - 90 && Math.abs(m.y - pl.y) < 230);
          if (forwardMate) {
            angle = Math.atan2(forwardMate.y - ball.y, forwardMate.x - ball.x);
            power = 10.5; aiPassCooldown = 40; playSound('kick');
          }
        }
      }
      ball.vx = Math.cos(angle) * power; ball.vy = Math.sin(angle) * power;
    }
  });

  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.985; ball.vy *= 0.985;

  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 220 && ball.y < 360) { aiScore++; playSound('goal'); showBanner(`هدف لـ ${aiTeam.name}! ⚽`, 1500, '#ff4444'); resetPositions(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 220 && ball.y < 360) { pScore++; playSound('goal'); showBanner(`قووووول لـ ${myTeam.name}! ⚽🔥`, 1500); resetPositions(); } else ball.vx *= -1;
  }

  document.getElementById('pLabel').innerText = `${myTeam.name}: ${pScore}`;
  document.getElementById('aiLabel').innerText = `${aiTeam.name}: ${aiScore}`;
}

function nextPenaltyTurn() {
  penShotActive = false;
  if (penTurn === 'player') {
    penTurn = 'ai';
    setupPenaltyTurn();
  } else {
    penRound++;
    if (penRound > 5 && penPScore !== penAiScore) {
      mode = 'gameover';
      document.getElementById('restartBtn').style.display = 'block';
    } else {
      penTurn = 'player';
      setupPenaltyTurn();
    }
  }
}

function draw() {
  if (!started) return;
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  for (let i = 0; i < 14; i++) {
    ctx.fillStyle = i % 2 === 0 ? '#1a5e33' : '#1f6b3b';
    ctx.fillRect(i * 75, 0, 75, 580);
  }

  ctx.strokeStyle = 'rgba(255,255,255,0.65)'; ctx.lineWidth = 2.5;
  ctx.beginPath(); ctx.moveTo(525, 0); ctx.lineTo(525, 580); ctx.stroke();
  ctx.beginPath(); ctx.arc(525, 290, 75, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeRect(0, 150, 125, 280); ctx.strokeRect(925, 150, 125, 280);

  ctx.fillStyle = 'white';
  ctx.fillRect(0, 220, 8, 140); ctx.fillRect(1042, 220, 8, 140);

  if (mode === 'penalties') {
    // رسم مشهد ركلات الترجيح
    if (penTurn === 'player') {
      ctx.drawImage(teamA[9].avatar, teamA[9].x - 22, teamA[9].y - 22);
      ctx.drawImage(teamB[0].avatar, teamB[0].x - 22, teamB[0].y - 22);
      if (!penShotActive) {
        ctx.strokeStyle = '#00ff88'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.arc(1035, penAimY, 10, 0, Math.PI*2); ctx.stroke();
      }
    } else {
      ctx.drawImage(teamB[9].avatar, teamB[9].x - 22, teamB[9].y - 22);
      ctx.drawImage(teamA[0].avatar, teamA[0].x - 22, teamA[0].y - 22);
    }
    ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#000'; ctx.lineWidth = 2; ctx.stroke();
  } else {
    teamA.forEach((p, idx) => {
      if (p.red) return;
      if (idx === activeIdx) {
        ctx.strokeStyle = slideTimer > 0 ? '#ffcc00' : '#00ffff'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.arc(p.x, p.y, p.r + 5, 0, Math.PI * 2); ctx.stroke();
      }
      ctx.drawImage(p.avatar, p.x - 22, p.y - 22);
      ctx.fillStyle = 'white'; ctx.font = 'bold 11px Tahoma'; ctx.textAlign = 'center';
      ctx.fillText(p.name, p.x, p.y + 31);
    });

    teamB.forEach(ai => {
      if (ai.red) return;
      ctx.drawImage(ai.avatar, ai.x - 22, ai.y - 22);
      ctx.fillStyle = '#ffdddd'; ctx.font = 'bold 11px Tahoma'; ctx.textAlign = 'center';
      ctx.fillText(ai.name, ai.x, ai.y + 31);
    });

    ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#000'; ctx.lineWidth = 2; ctx.stroke();
  }

  // الرادار المصغر
  rCtx.clearRect(0, 0, 140, 78);
  rCtx.strokeStyle = 'rgba(255,255,255,0.4)'; rCtx.strokeRect(0, 0, 140, 78);
  rCtx.beginPath(); rCtx.moveTo(70, 0); rCtx.lineTo(70, 78); rCtx.stroke();
  teamA.forEach(p => { if (!p.red) { rCtx.fillStyle = '#00ffff'; rCtx.fillRect(p.x * (140/1050) - 2, p.y * (78/580) - 2, 4, 4); } });
  teamB.forEach(ai => { if (!ai.red) { rCtx.fillStyle = '#ff4444'; rCtx.fillRect(ai.x * (140/1050) - 2, ai.y * (78/580) - 2, 4, 4); } });
  rCtx.fillStyle = '#fff'; rCtx.fillRect(ball.x * (140/1050) - 2, ball.y * (78/580) - 2, 4, 4);

  if (mode === 'gameover') {
    ctx.fillStyle = 'rgba(0,0,0,0.88)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#00ff88'; ctx.font = 'bold 42px Tahoma'; ctx.textAlign = 'center';
    let userWon = (pScore > aiScore) || (pScore === aiScore && penPScore > penAiScore);
    let msg = userWon ? `🏆 مبروك! ${myTeam.name} بطل الكأس!` : `فاز ${aiTeam.name} بالمباراة!`;
    ctx.fillText(msg, 525, 275);
  }
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
