<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>فيفا الأندية - 3 ضد 3</title>
<style>
  body { margin: 0; background: #121212; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Tahoma, sans-serif; }
  .menu { background: #1e1e1e; padding: 30px; border-radius: 12px; border: 2px solid #333; text-align: center; box-shadow: 0 0 25px rgba(0,0,0,0.9); }
  .menu select, .menu button { padding: 10px 15px; font-size: 16px; margin: 10px; border-radius: 6px; border: none; font-family: Tahoma; }
  .menu button { background: #28a745; color: white; cursor: pointer; font-weight: bold; width: 200px; }
  .menu button:hover { background: #218838; }
  .game-area { display: none; flex-direction: column; align-items: center; }
  .scoreboard { display: flex; gap: 30px; font-size: 22px; font-weight: bold; margin-bottom: 10px; background: #222; padding: 10px 25px; border-radius: 10px; border: 2px solid #444; }
  canvas { background: #277a4b; border: 4px solid white; border-radius: 6px; box-shadow: 0 0 20px rgba(0,0,0,0.8); }
  .controls { margin-top: 10px; color: #bbb; font-size: 14px; }
  #restartBtn { padding: 10px 20px; font-size: 16px; cursor: pointer; background: #007bff; color: white; border: none; border-radius: 5px; display: none; margin-top: 10px; }
</style>
</head>
<body>

<div class="menu" id="menuScreen">
  <h2>🏆 اختر الأندية لبدء المباراة</h2>
  <div>
    <label>فريقك: </label>
    <select id="myTeamSelect">
      <option value="hilal">الهلال (أزرق)</option>
      <option value="nassr">النصر (أصفر)</option>
      <option value="ittihad">الاتحاد (أسود وأصفر)</option>
      <option value="ahli">الأهلي (أخضر)</option>
      <option value="real">ريال مدريد (أبيض)</option>
      <option value="barca">برشلونة (أحمر وأزرق)</option>
    </select>
  </div>
  <div>
    <label>الخصم: </label>
    <select id="aiTeamSelect">
      <option value="nassr">النصر (أصفر)</option>
      <option value="hilal">الهلال (أزرق)</option>
      <option value="ittihad">الاتحاد (أسود وأصفر)</option>
      <option value="ahli">الأهلي (أخضر)</option>
      <option value="real">ريال مدريد (أبيض)</option>
      <option value="barca" selected>برشلونة (أحمر وأزرق)</option>
    </select>
  </div>
  <button onclick="startGame()">ابدأ المباراة ⚽</button>
</div>

<div class="game-area" id="gameScreen">
  <div class="scoreboard">
    <span id="pLabel">فريقك: 0</span>
    <span id="timer">01:30</span>
    <span id="aiLabel">الخصم: 0</span>
  </div>
  <canvas id="pitch" width="850" height="500"></canvas>
  <button id="restartBtn" onclick="location.reload()">العودة لاختيار الأندية</button>
  <div class="controls">الأسهم: حركة | Space: تسديد قوي | Shift: تغيير اللاعب | Z: سرعة إضافية</div>
</div>

<script>
const teamsData = {
  hilal: { name: 'الهلال', color: '#0055ff', gk: '#002266', text: '#4da6ff' },
  nassr: { name: 'النصر', color: '#ffcc00', gk: '#003399', text: '#ffdb4d' },
  ittihad: { name: 'الاتحاد', color: '#222222', gk: '#ffcc00', text: '#ffcc00' },
  ahli: { name: 'الأهلي', color: '#009933', gk: '#004d1a', text: '#33cc66' },
  real: { name: 'ريال مدريد', color: '#f2f2f2', gk: '#6600cc', text: '#ffffff' },
  barca: { name: 'برشلونة', color: '#a50044', gk: '#004d98', text: '#ff4d88' }
};

let myTeam, aiTeam;
const canvas = document.getElementById('pitch');
const ctx = canvas.getContext('2d');
let pScore = 0, aiScore = 0, timeLeft = 90, gameOver = false, started = false;
let activeIdx = 1;

const teamA = [
  { x: 40, y: 250, homeX: 40, homeY: 250, r: 14, speed: 3.5, isGK: true },
  { x: 250, y: 150, homeX: 250, homeY: 150, r: 14, speed: 4.2, isGK: false },
  { x: 250, y: 350, homeX: 250, homeY: 350, r: 14, speed: 4.2, isGK: false }
];

const teamB = [
  { x: 810, y: 250, homeX: 810, homeY: 250, r: 14, speed: 3.5, isGK: true },
  { x: 600, y: 150, homeX: 600, homeY: 150, r: 14, speed: 3.5, isGK: false },
  { x: 600, y: 350, homeX: 600, homeY: 350, r: 14, speed: 3.5, isGK: false }
];

const ball = { x: 425, y: 250, r: 9, vx: 0, vy: 0 };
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

window.addEventListener('keydown', e => {
  if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') activeIdx = activeIdx === 1 ? 2 : 1;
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
  ball.x = 425; ball.y = 250; ball.vx = 0; ball.vy = 0;
  [...teamA, ...teamB].forEach(p => { p.x = p.homeX; p.y = p.homeY; });
}

function moveTowards(entity, tx, ty, speed) {
  let dx = tx - entity.x, dy = ty - entity.y, dist = Math.hypot(dx, dy);
  if (dist > 5) { entity.x += (dx / dist) * speed; entity.y += (dy / dist) * speed; }
}

function update() {
  if (!started || gameOver) return;

  let p = teamA[activeIdx];
  let currentSpeed = keys['KeyZ'] ? p.speed * 1.45 : p.speed;
  if (keys['ArrowUp'] && p.y > p.r) p.y -= currentSpeed;
  if (keys['ArrowDown'] && p.y < canvas.height - p.r) p.y += currentSpeed;
  if (keys['ArrowLeft'] && p.x > p.r) p.x -= currentSpeed;
  if (keys['ArrowRight'] && p.x < canvas.width - p.r) p.x += currentSpeed;

  teamA.forEach((player, idx) => {
    if (idx === activeIdx) return;
    if (player.isGK) moveTowards(player, player.homeX, Math.max(185, Math.min(315, ball.y)), player.speed);
    else moveTowards(player, ball.x - 100, player.homeY, 2.5);
  });

  teamB.forEach((ai, idx) => {
    if (ai.isGK) moveTowards(ai, ai.homeX, Math.max(185, Math.min(315, ball.y)), ai.speed);
    else {
      let chase = (idx === 1 && ball.y < 250) || (idx === 2 && ball.y >= 250);
      if (chase) moveTowards(ai, ball.x, ball.y, ai.speed);
      else moveTowards(ai, ai.homeX, ai.homeY, 2.5);
    }
  });

  [...teamA, ...teamB].forEach(pl => {
    let dx = ball.x - pl.x, dy = ball.y - pl.y, dist = Math.hypot(dx, dy);
    if (dist < pl.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let isUser = teamA.includes(pl) && teamA.indexOf(pl) === activeIdx;
      let power = (isUser && keys['Space']) ? 11.5 : 5.5;
      ball.vx = Math.cos(angle) * power;
      ball.vy = Math.sin(angle) * power;
    }
  });

  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.985; ball.vy *= 0.985;

  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 180 && ball.y < 320) { aiScore++; resetPositions(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 180 && ball.y < 320) { pScore++; resetPositions(); } else ball.vx *= -1;
  }

  document.getElementById('pLabel').innerText = `${myTeam.name}: ${pScore}`;
  document.getElementById('aiLabel').innerText = `${aiTeam.name}: ${aiScore}`;
}

function draw() {
  if (!started) return;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  ctx.strokeStyle = 'rgba(255,255,255,0.4)'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.moveTo(425, 0); ctx.lineTo(425, 500); ctx.stroke();
  ctx.beginPath(); ctx.arc(425, 250, 65, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeRect(0, 140, 90, 220); ctx.strokeRect(760, 140, 90, 220);

  ctx.fillStyle = 'white';
  ctx.fillRect(0, 180, 6, 140); ctx.fillRect(844, 180, 6, 140);

  teamA.forEach((p, idx) => {
    if (idx === activeIdx) {
      ctx.strokeStyle = '#00ffff'; ctx.lineWidth = 3;
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r + 5, 0, Math.PI * 2); ctx.stroke();
    }
    ctx.fillStyle = p.isGK ? myTeam.gk : myTeam.color;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#fff'; ctx.lineWidth = 1.5; ctx.stroke();
  });

  teamB.forEach(ai => {
    ctx.fillStyle = ai.isGK ? aiTeam.gk : aiTeam.color;
    ctx.beginPath(); ctx.arc(ai.x, ai.y, ai.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = '#000'; ctx.lineWidth = 1.5; ctx.stroke();
  });

  ctx.fillStyle = '#fff';
  ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
  ctx.strokeStyle = '#000'; ctx.lineWidth = 1.5; ctx.stroke();

  if (gameOver) {
    ctx.fillStyle = 'rgba(0,0,0,0.8)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = 'white'; ctx.font = 'bold 38px Tahoma'; ctx.textAlign = 'center';
    let msg = pScore > aiScore ? `مبروك فوز ${myTeam.name}! 🏆` : (pScore < aiScore ? `فاز ${aiTeam.name}! هاردلك` : 'تعادل الفريقين! 🤝');
    ctx.fillText(msg, 425, 250);
  }
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
