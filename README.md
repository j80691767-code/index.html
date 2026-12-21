<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>فيفا الأندية - 11 ضد 11</title>
<style>
  body { margin: 0; background: #0f0f0f; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Tahoma, sans-serif; }
  .menu { background: #1c1c1c; padding: 30px; border-radius: 12px; border: 2px solid #333; text-align: center; box-shadow: 0 0 25px rgba(0,0,0,0.9); }
  .menu select, .menu button { padding: 10px 15px; font-size: 16px; margin: 10px; border-radius: 6px; border: none; font-family: Tahoma; }
  .menu button { background: #28a745; color: white; cursor: pointer; font-weight: bold; width: 220px; }
  .menu button:hover { background: #218838; }
  .game-area { display: none; flex-direction: column; align-items: center; }
  .scoreboard { display: flex; gap: 40px; font-size: 22px; font-weight: bold; margin-bottom: 8px; background: #1e1e1e; padding: 8px 30px; border-radius: 10px; border: 2px solid #444; }
  canvas { background: #237043; border: 4px solid white; border-radius: 6px; box-shadow: 0 0 25px rgba(0,0,0,0.9); }
  .controls { margin-top: 8px; color: #ccc; font-size: 13px; background: #1a1a1a; padding: 6px 15px; border-radius: 6px; }
  #restartBtn { padding: 10px 20px; font-size: 16px; cursor: pointer; background: #007bff; color: white; border: none; border-radius: 5px; display: none; margin-top: 8px; }
</style>
</head>
<body>

<div class="menu" id="menuScreen">
  <h2>🏆 دوري فيفا 11 ضد 11</h2>
  <div>
    <label>فريقك: </label>
    <select id="myTeamSelect">
      <option value="hilal">الهلال</option>
      <option value="nassr">النصر</option>
      <option value="ittihad">الاتحاد</option>
      <option value="ahli">الأهلي</option>
      <option value="real">ريال مدريد</option>
      <option value="barca">برشلونة</option>
    </select>
  </div>
  <div>
    <label>الخصم: </label>
    <select id="aiTeamSelect">
      <option value="nassr">النصر</option>
      <option value="hilal">الهلال</option>
      <option value="ittihad">الاتحاد</option>
      <option value="ahli">الأهلي</option>
      <option value="real">ريال مدريد</option>
      <option value="barca" selected>برشلونة</option>
    </select>
  </div>
  <button onclick="startGame()">ابدأ المباراة ⚽</button>
</div>

<div class="game-area" id="gameScreen">
  <div class="scoreboard">
    <span id="pLabel">فريقك: 0</span>
    <span id="timer">02:00</span>
    <span id="aiLabel">الخصم: 0</span>
  </div>
  <canvas id="pitch" width="1050" height="620"></canvas>
  <button id="restartBtn" onclick="location.reload()">العودة للقائمة الرئيسية</button>
  <div class="controls">الأسهم: حركة | <b>X</b>: تمرير لزميل | <b>Space</b>: تسديد قوي | <b>Shift</b>: تبديل لأقرب لاعب | <b>Z</b>: سرعة إضافية</div>
</div>

<script>
const teamsData = {
  hilal: { name: 'الهلال', color: '#0055ff', gk: '#002266', text: '#4da6ff' },
  nassr: { name: 'النصر', color: '#ffcc00', gk: '#003399', text: '#ffdb4d' },
  ittihad: { name: 'الاتحاد', color: '#1a1a1a', gk: '#ffcc00', text: '#ffcc00' },
  ahli: { name: 'الأهلي', color: '#009933', gk: '#004d1a', text: '#33cc66' },
  real: { name: 'ريال مدريد', color: '#f5f5f5', gk: '#6600cc', text: '#ffffff' },
  barca: { name: 'برشلونة', color: '#a50044', gk: '#004d98', text: '#ff4d88' }
};

let myTeam, aiTeam;
const canvas = document.getElementById('pitch');
const ctx = canvas.getContext('2d');
let pScore = 0, aiScore = 0, timeLeft = 120, gameOver = false, started = false;
let activeIdx = 9; // المهاجم الأوسط

// تشكيلة 4-3-3 لكل فريق
const formationA = [
  { x: 35, y: 310, role: 'GK' },
  { x: 180, y: 100, role: 'DF' }, { x: 160, y: 240, role: 'DF' }, { x: 160, y: 380, role: 'DF' }, { x: 180, y: 520, role: 'DF' },
  { x: 330, y: 150, role: 'MF' }, { x: 310, y: 310, role: 'MF' }, { x: 330, y: 470, role: 'MF' },
  { x: 460, y: 120, role: 'FW' }, { x: 480, y: 310, role: 'FW' }, { x: 460, y: 500, role: 'FW' }
];

const formationB = [
  { x: 1015, y: 310, role: 'GK' },
  { x: 870, y: 100, role: 'DF' }, { x: 890, y: 240, role: 'DF' }, { x: 890, y: 380, role: 'DF' }, { x: 870, y: 520, role: 'DF' },
  { x: 720, y: 150, role: 'MF' }, { x: 740, y: 310, role: 'MF' }, { x: 720, y: 470, role: 'MF' },
  { x: 590, y: 120, role: 'FW' }, { x: 570, y: 310, role: 'FW' }, { x: 590, y: 500, role: 'FW' }
];

const teamA = formationA.map(p => ({ ...p, homeX: p.x, homeY: p.y, r: 12, speed: p.role === 'GK' ? 3.2 : 3.8 }));
const teamB = formationB.map(p => ({ ...p, homeX: p.x, homeY: p.y, r: 12, speed: p.role === 'GK' ? 3.2 : 3.2 }));

const ball = { x: 525, y: 310, r: 8, vx: 0, vy: 0 };
const keys = {};

function startGame() {
  myTeam = teamsData[document.getElementById('myTeamSelect').value];
  aiTeam = teamsData[document.getElementById('aiTeamSelect').value];
  document.getElementById('menuScreen').style.display = 'none';
  document.getElementById('gameScreen').style.display = 'flex';
  document.getElementById('pLabel').style.color = myTeam.text;
  document.getElementById('aiLabel').style.color = aiTeam.text;
  started = true;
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
  if (Math.hypot(ball.x - p.x, ball.y - p.y) > p.r + ball.r + 12) return;
  let target = null, bestScore = Infinity;
  teamA.forEach((mate, idx) => {
    if (idx === activeIdx || mate.role === 'GK') return;
    let d = Math.hypot(mate.x - p.x, mate.y - p.y);
    if (d < bestScore && d > 40) { bestScore = d; target = mate; }
  });
  if (target) {
    let angle = Math.atan2(target.y - ball.y, target.x - ball.x);
    ball.vx = Math.cos(angle) * 9.5;
    ball.vy = Math.sin(angle) * 9.5;
    activeIdx = teamA.indexOf(target);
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
      document.getElementById('restartBtn').style.display = 'block';
    }
  }
}, 1000);

function resetPositions() {
  ball.x = 525; ball.y = 310; ball.vx = 0; ball.vy = 0;
  [...teamA, ...teamB].forEach(p => { p.x = p.homeX; p.y = p.homeY; });
  activeIdx = 9;
}

function moveTowards(entity, tx, ty, speed) {
  let dx = tx - entity.x, dy = ty - entity.y, dist = Math.hypot(dx, dy);
  if (dist > 6) { entity.x += (dx / dist) * speed; entity.y += (dy / dist) * speed; }
}

function update() {
  if (!started || gameOver) return;

  // حركة اللاعب النشط
  let p = teamA[activeIdx];
  let currentSpeed = keys['KeyZ'] ? p.speed * 1.4 : p.speed;
  if (keys['ArrowUp'] && p.y > p.r) p.y -= currentSpeed;
  if (keys['ArrowDown'] && p.y < canvas.height - p.r) p.y += currentSpeed;
  if (keys['ArrowLeft'] && p.x > p.r) p.x -= currentSpeed;
  if (keys['ArrowRight'] && p.x < canvas.width - p.r) p.x += currentSpeed;

  // تمركز باقي لاعبي فريقك حسب الخطوط
  let ballShiftX = (ball.x - 525) * 0.45;
  teamA.forEach((player, idx) => {
    if (idx === activeIdx) return;
    if (player.role === 'GK') {
      moveTowards(player, player.homeX, Math.max(245, Math.min(375, ball.y)), player.speed);
    } else {
      let targetX = Math.max(80, Math.min(960, player.homeX + ballShiftX));
      let targetY = player.homeY + (ball.y - 310) * 0.25;
      moveTowards(player, targetX, targetY, 2.3);
    }
  });

  // ذكاء اصطناعي لفريق الخصم (أقرب لاعب يطارد الكرة والباقي يغطون)
  let closestAI = -1, minAIDist = Infinity;
  teamB.forEach((ai, idx) => {
    if (ai.role === 'GK') return;
    let d = Math.hypot(ball.x - ai.x, ball.y - ai.y);
    if (d < minAIDist) { minAIDist = d; closestAI = idx; }
  });

  teamB.forEach((ai, idx) => {
    if (ai.role === 'GK') {
      moveTowards(ai, ai.homeX, Math.max(245, Math.min(375, ball.y)), ai.speed);
    } else if (idx === closestAI && minAIDist < 320) {
      moveTowards(ai, ball.x, ball.y, ai.speed);
    } else {
      let targetX = Math.max(90, Math.min(970, ai.homeX + ballShiftX));
      let targetY = ai.homeY + (ball.y - 310) * 0.25;
      moveTowards(ai, targetX, targetY, 2.2);
    }
  });

  // لمس الكرة والتسديد
  [...teamA, ...teamB].forEach(pl => {
    let dx = ball.x - pl.x, dy = ball.y - pl.y, dist = Math.hypot(dx, dy);
    if (dist < pl.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let isUser = teamA.includes(pl) && teamA.indexOf(pl) === activeIdx;
      let power = 5.2;
      if (isUser && keys['Space']) power = 12;
      else if (teamB.includes(pl) && pl.x < 320) {
        // تسديد الخصم نحو مرماك
        angle = Math.atan2(310 - ball.y, 0 - ball.x);
        power = 10.5;
      }
      ball.vx = Math.cos(angle) * power;
      ball.vy = Math.sin(angle) * power;
    }
  });

  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.985; ball.vy *= 0.985;

  // الحدود والأهداف
  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 240 && ball.y < 380) { aiScore++; resetPositions(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 240 && ball.y < 380) { pScore++; resetPositions(); } else ball.vx *= -1;
  }

  document.getElementById('pLabel').innerText = `${myTeam.name}: ${pScore}`;
  document.getElementById('aiLabel').innerText = `${aiTeam.name}: ${aiScore}`;
}

function draw() {
  if (!started) return;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // خطوط الملعب
  ctx.strokeStyle = 'rgba(255,255,255,0.45)'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.moveTo(525, 0); ctx.lineTo(525, 620); ctx.stroke();
  ctx.beginPath(); ctx.arc(525, 310, 75, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeRect(0, 170, 120, 280); ctx.strokeRect(930, 170, 120, 280);

  // المرمى
  ctx.fillStyle = 'white';
  ctx.fillRect(0, 240, 7, 140); ctx.fillRect(1043, 240, 7, 140);

  // فريقك
  teamA.forEach((p, idx) => {
    if (idx === activeIdx) {
      ctx.strokeStyle = '#00ffff'; ctx.lineWidth = 3;
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r + 5, 0, Math.PI * 2); ctx.stroke();
    }
    ctx.fillStyle = p.role === 'GK' ? myTeam.gk : myTeam.color;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#fff'; ctx.lineWidth = 1.5; ctx.stroke();
  });

  // الخصم
  teamB.forEach(ai => {
    ctx.fillStyle = ai.role === 'GK' ? aiTeam.gk : aiTeam.color;
    ctx.beginPath(); ctx.arc(ai.x, ai.y, ai.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#000'; ctx.lineWidth = 1.5; ctx.stroke();
  });

  // الكرة
  ctx.fillStyle = '#fff';
  ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
  ctx.strokeStyle = '#000'; ctx.lineWidth = 1.5; ctx.stroke();

  if (gameOver) {
    ctx.fillStyle = 'rgba(0,0,0,0.82)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = 'white'; ctx.font = 'bold 42px Tahoma'; ctx.textAlign = 'center';
    let msg = pScore > aiScore ? `مبروك فوز ${myTeam.name}! 🏆` : (pScore < aiScore ? `فاز ${aiTeam.name}! هاردلك` : 'نهاية المباراة بالتعادل! 🤝');
    ctx.fillText(msg, 525, 310);
  }
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
