<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>فيفا مصغرة - 3 ضد 3</title>
<style>
  body { margin: 0; background: #121212; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Tahoma, sans-serif; }
  .scoreboard { display: flex; gap: 30px; font-size: 24px; font-weight: bold; margin-bottom: 10px; background: #222; padding: 10px 25px; border-radius: 10px; border: 2px solid #444; }
  canvas { background: #277a4b; border: 4px solid white; border-radius: 6px; box-shadow: 0 0 20px rgba(0,0,0,0.8); }
  .controls { margin-top: 10px; color: #bbb; font-size: 14px; }
  button { padding: 10px 20px; font-size: 16px; cursor: pointer; background: #28a745; color: white; border: none; border-radius: 5px; display: none; margin-top: 10px; }
</style>
</head>
<body>

<div class="scoreboard">
  <span style="color:#4da6ff">أنت: <span id="pScore">0</span></span>
  <span id="timer">01:30</span>
  <span style="color:#ff4d4d">الخصم: <span id="aiScore">0</span></span>
</div>

<canvas id="pitch" width="850" height="500"></canvas>
<button id="restartBtn" onclick="location.reload()">لعب مباراة جديدة</button>
<div class="controls">الأسهم: حركة | Space: تسديد قوي | Shift: تغيير اللاعب</div>

<script>
const canvas = document.getElementById('pitch');
const ctx = canvas.getContext('2d');
let pScore = 0, aiScore = 0, timeLeft = 90, gameOver = false;
let activeIdx = 1; // اللاعب المتحكم به حالياً

const teamA = [
  { x: 40, y: 250, homeX: 40, homeY: 250, r: 14, speed: 3.5, isGK: true },
  { x: 250, y: 150, homeX: 250, homeY: 150, r: 14, speed: 4.2, isGK: false },
  { x: 250, y: 350, homeX: 250, homeY: 350, r: 14, speed: 4.2, isGK: false }
];

const teamB = [
  { x: 810, y: 250, homeX: 810, homeY: 250, r: 14, speed: 3.5, isGK: true },
  { x: 600, y: 150, homeX: 600, homeY: 150, r: 14, speed: 3.4, isGK: false },
  { x: 600, y: 350, homeX: 600, homeY: 350, r: 14, speed: 3.4, isGK: false }
];

const ball = { x: 425, y: 250, r: 9, vx: 0, vy: 0 };
const keys = {};

window.addEventListener('keydown', e => {
  if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
    activeIdx = activeIdx === 1 ? 2 : 1;
  }
  keys[e.code] = true;
});
window.addEventListener('keyup', e => keys[e.code] = false);

setInterval(() => {
  if (!gameOver && timeLeft > 0) {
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
  if (gameOver) return;

  // حركة اللاعب النشط
  let p = teamA[activeIdx];
  if (keys['ArrowUp'] && p.y > p.r) p.y -= p.speed;
  if (keys['ArrowDown'] && p.y < canvas.height - p.r) p.y += p.speed;
  if (keys['ArrowLeft'] && p.x > p.r) p.x -= p.speed;
  if (keys['ArrowRight'] && p.x < canvas.width - p.r) p.x += p.speed;

  // حركة باقي فريقك تلقائياً
  teamA.forEach((player, idx) => {
    if (idx === activeIdx) return;
    if (player.isGK) {
      let targetY = Math.max(185, Math.min(315, ball.y));
      moveTowards(player, player.homeX, targetY, player.speed);
    } else {
      moveTowards(player, ball.x - 100, player.homeY, 2.5);
    }
  });

  // ذكاء اصطناعي للخصم
  teamB.forEach((ai, idx) => {
    if (ai.isGK) {
      let targetY = Math.max(185, Math.min(315, ball.y));
      moveTowards(ai, ai.homeX, targetY, ai.speed);
    } else {
      let chase = (idx === 1 && ball.y < 250) || (idx === 2 && ball.y >= 250);
      if (chase) moveTowards(ai, ball.x, ball.y, ai.speed);
      else moveTowards(ai, ai.homeX, ai.homeY, 2.5);
    }
  });

  // اصطدام اللاعبين بالكرة
  [...teamA, ...teamB].forEach((pl, idx) => {
    let dx = ball.x - pl.x, dy = ball.y - pl.y, dist = Math.hypot(dx, dy);
    if (dist < pl.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let isUser = teamA.includes(pl) && teamA.indexOf(pl) === activeIdx;
      let power = (isUser && keys['Space']) ? 11 : 5.5;
      ball.vx = Math.cos(angle) * power;
      ball.vy = Math.sin(angle) * power;
    }
  });

  // حركة الكرة والاحتكاك
  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.985; ball.vy *= 0.985;

  // حدود الملعب والأهداف
  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 180 && ball.y < 320) { aiScore++; resetPositions(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 180 && ball.y < 320) { pScore++; resetPositions(); } else ball.vx *= -1;
  }

  document.getElementById('pScore').innerText = pScore;
  document.getElementById('aiScore').innerText = aiScore;
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  // خطوط الملعب
  ctx.strokeStyle = 'rgba(255,255,255,0.4)'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.moveTo(425, 0); ctx.lineTo(425, 500); ctx.stroke();
  ctx.beginPath(); ctx.arc(425, 250, 65, 0, Math.PI * 2); ctx.stroke();
  ctx.strokeRect(0, 140, 90, 220); ctx.strokeRect(760, 140, 90, 220);

  // المرمى
  ctx.fillStyle = 'white';
  ctx.fillRect(0, 180, 6, 140); ctx.fillRect(844, 180, 6, 140);

  // رسم اللاعبين
  teamA.forEach((p, idx) => {
    if (idx === activeIdx) {
      ctx.strokeStyle = 'yellow'; ctx.lineWidth = 3;
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r + 5, 0, Math.PI * 2); ctx.stroke();
    }
    ctx.fillStyle = p.isGK ? '#004085' : '#007bff';
    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
  });

  teamB.forEach(ai => {
    ctx.fillStyle = ai.isGK ? '#721c24' : '#dc3545';
    ctx.beginPath(); ctx.arc(ai.x, ai.y, ai.r, 0, Math.PI * 2); ctx.fill();
  });

  // رسم الكرة
  ctx.fillStyle = '#fff';
  ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
  ctx.strokeStyle = '#000'; ctx.lineWidth = 1.5; ctx.stroke();

  if (gameOver) {
    ctx.fillStyle = 'rgba(0,0,0,0.75)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = 'white'; ctx.font = 'bold 40px Tahoma'; ctx.textAlign = 'center';
    let msg = pScore > aiScore ? 'مبروك الفوز! 🏆' : (pScore < aiScore ? 'هاردلك، فاز الخصم!' : 'تعادل! 🤝');
    ctx.fillText(msg, 425, 250);
  }
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
