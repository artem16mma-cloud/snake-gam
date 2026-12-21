<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Змейка</title>
<style>
  body { font-family: system-ui, sans-serif; background: #1e1e2e; color: #fff; display: flex; flex-direction: column; align-items: center; justify-content: center; min-height: 100vh; margin: 0; }
  h1 { margin: 0 0 0.5rem; font-size: 1.4rem; }
  .score { margin-bottom: 0.5rem; font-size: 1rem; color: #cdd6f4; }
  canvas { background: #181825; border: 2px solid #45475a; border-radius: 8px; }
  .hint { margin-top: 0.7rem; font-size: 0.85rem; color: #8888a0; }
</style>
</head>
<body>
  <h1>Змейка</h1>
  <div class="score">Счёт: <span id="score">0</span></div>
  <canvas id="game" width="400" height="400"></canvas>
  <div class="hint">Управление: стрелки или WASD. Пробел — пауза.</div>
<script>
(function () {
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  const scoreEl = document.getElementById('score');
  const grid = 20;
  const size = canvas.width / grid; // 20 клеток по 20px

  let snake, dir, nextDir, food, score, paused, gameOver, loop;

  function reset() {
    snake = [{x: 10, y: 10}];
    dir = {x: 1, y: 0};
    nextDir = dir;
    score = 0;
    paused = false;
    gameOver = false;
    scoreEl.textContent = score;
    placeFood();
  }

  function placeFood() {
    let ok;
    do {
      food = {x: Math.floor(Math.random() * grid), y: Math.floor(Math.random() * grid)};
      ok = !snake.some(s => s.x === food.x && s.y === food.y);
    } while (!ok);
  }

  function draw() {
    ctx.fillStyle = '#181825';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    // еда
    ctx.fillStyle = '#f38ba8';
    ctx.fillRect(food.x * size + 1, food.y * size + 1, size - 2, size - 2);

    // змейка
    ctx.fillStyle = '#89b4fa';
    for (const s of snake) {
      ctx.fillRect(s.x * size + 1, s.y * size + 1, size - 2, size - 2);
    }
    // голова чуть другого оттенка
    const h = snake[0];
    ctx.fillStyle = '#74c7ec';
    ctx.fillRect(h.x * size + 1, h.y * size + 1, size - 2, size - 2);
  }

  function step() {
    if (paused || gameOver) return;

    dir = nextDir;
    const head = {x: snake[0].x + dir.x, y: snake[0].y + dir.y};

    // стены
    if (head.x < 0 || head.y < 0 || head.x >= grid || head.y >= grid) return endGame();

    // хвост
    if (snake.some(s => s.x === head.x && s.y === head.y)) return endGame();

    snake.unshift(head);

    if (head.x === food.x && head.y === food.y) {
      score += 1;
      scoreEl.textContent = score;
      placeFood();
    } else {
      snake.pop();
    }

    draw();
  }

  function endGame() {
    gameOver = true;
    clearInterval(loop);
    ctx.fillStyle = 'rgba(0,0,0,0.55)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 32px system-ui';
    ctx.textAlign = 'center';
    ctx.fillText('Конец', canvas.width / 2, canvas.height / 2 - 10);
    ctx.font = '16px system-ui';
    ctx.fillText('Нажми Enter, чтобы начать заново', canvas.width / 2, canvas.height / 2 + 24);
  }

  function startLoop() {
    if (loop) clearInterval(loop);
    loop = setInterval(step, 110);
  }

  document.addEventListener('keydown', (e) => {
    const key = e.key.toLowerCase();
    const map = {
      'arrowup': {x: 0, y: -1},
      'arrowdown': {x: 0, y: 1},
      'arrowleft': {x: -1, y: 0},
      'arrowright': {x: 1, y: 0},
      'w': {x: 0, y: -1},
      's': {x: 0, y: 1},
      'a': {x: -1, y: 0},
      'd': {x: 1, y: 0}
    };
    if (map[key]) {
      e.preventDefault();
      const nd = map[key];
      // нельзя развернуться на 180°
      if (nd.x !== -dir.x || nd.y !== -dir.y) nextDir = nd;
      return;
    }
    if (key === ' ') {
      e.preventDefault();
      paused = !paused;
      return;
    }
    if (key === 'enter' && gameOver) {
      reset();
      draw();
      startLoop();
    }
  });

  reset();
  draw();
  startLoop();
})();
</script>
</body>
</html>
