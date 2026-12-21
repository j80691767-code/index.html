# <!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>لعبة كرة قدم</title>
<style>
  body { margin: 0; background: #1a1a1a; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Arial, sans-serif; }
  canvas { background: #2e8b57; border: 4px solid white; border-radius: 8px; }
  h2 { margin-bottom: 10px; }
</style>
</head>
<body>
<h2>النتيجة: <span id="score">0 - 0</span></h2>
<canvas id="pitch" width="800" height="500"></canvas>
<p>التحكم: الأسهم للحركة | مسافة (Space) لتسديد الكرة</p>
<script>
const canvas = document.getElementById('pitch');
const ctx = canvas.getContext('2d');
let pScore = 0, aiScore = 0;
const player = { x: 150, y: 250, r: 15, speed: 4, color: '#007bff' };
const ai = { x: 650, y: 250, r: 15, speed: 3, color: '#dc3545' };
const ball = { x: 400, y: 250, r: 10, vx: 0, vy: 0 };
const keys = {};

window.addEventListener('keydown', e => keys[e.code] = true);
window.addEventListener('keyup', e => keys[e.code] = false);

function resetBall() { ball.x = 400; ball.y = 250; ball.vx = 0; ball.vy = 0; }

function update() {
  if (keys['ArrowUp'] && player.y > player.r) player.y -= player.speed;
  if (keys['ArrowDown'] && player.y < canvas.height - player.r) player.y += player.speed;
  if (keys['ArrowLeft'] && player.x > player.r) player.x -= player.speed;
  if (keys['ArrowRight'] && player.x < canvas.width - player.r) player.x += player.speed;

  if (ai.y < ball.y) ai.y += ai.speed;
  if (ai.y > ball.y) ai.y -= ai.speed;
  if (ai.x > ball.x + 30) ai.x -= ai.speed * 0.7;
  else if (ai.x < 700) ai.x += ai.speed * 0.7;

  [player, ai].forEach(p => {
    let dx = ball.x - p.x, dy = ball.y - p.y, dist = Math.hypot(dx, dy);
    if (dist < p.r + ball.r) {
      let angle = Math.atan2(dy, dx);
      let power = (p === player && keys['Space']) ? 10 : 5;
      ball.vx = Math.cos(angle) * power;
      ball.vy = Math.sin(angle) * power;
    }
  });

  ball.x += ball.vx; ball.y += ball.vy;
  ball.vx *= 0.98; ball.vy *= 0.98;

  if (ball.y < ball.r || ball.y > canvas.height - ball.r) ball.vy *= -1;
  if (ball.x < ball.r) {
    if (ball.y > 180 && ball.y < 320) { aiScore++; resetBall(); } else ball.vx *= -1;
  }
  if (ball.x > canvas.width - ball.r) {
    if (ball.y > 180 && ball.y < 320) { pScore++; resetBall(); } else ball.vx *= -1;
  }
  document.getElementById('score').innerText = `${pScore} - ${aiScore}`;
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.strokeStyle = 'rgba(255,255,255,0.5)'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.moveTo(400, 0); ctx.lineTo(400, 500); ctx.stroke();
  ctx.beginPath(); ctx.arc(400, 250, 60, 0, Math.PI * 2); ctx.stroke();
  ctx.fillStyle = 'white';
  ctx.fillRect(0, 180, 8, 140); ctx.fillRect(792, 180, 8, 140);

  [player, ai, { ...ball, color: 'white' }].forEach(obj => {
    ctx.fillStyle = obj.color;
    ctx.beginPath(); ctx.arc(obj.x, obj.y, obj.r, 0, Math.PI * 2); ctx.fill();
  });
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
