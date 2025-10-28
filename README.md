<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MiniCraft - Custom World</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #87ceeb;
      font-family: sans-serif;
    }
    canvas {
      display: block;
      background: url('https://i.imgur.com/QINm8jP.png'); /* Sky background */
      background-size: cover;
    }
    #hud {
      position: absolute;
      top: 10px;
      left: 10px;
      background: rgba(0,0,0,0.5);
      color: white;
      padding: 8px;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <div id="hud">MiniCraft — Tools never break | Fall damage: OFF | Lobby: 25 players</div>
  <canvas id="gameCanvas"></canvas>
  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    // Game world setup
    const player = {
      x: 100, y: 100,
      width: 40, height: 40,
      color: 'green',
      yVel: 0,
      grounded: false
    };

    const gravity = 0.5;
    const blocks = [];

    // Generate some ground
    for (let i = 0; i < 50; i++) {
      blocks.push({x: i * 50, y: canvas.height - 50, width: 50, height: 50, color: '#654321'});
    }

    const keys = {};
    window.addEventListener('keydown', e => keys[e.key] = true);
    window.addEventListener('keyup', e => keys[e.key] = false);

    function gameLoop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Draw blocks
      for (let b of blocks) {
        ctx.fillStyle = b.color;
        ctx.fillRect(b.x, b.y, b.width, b.height);
      }

      // Movement
      if (keys['a']) player.x -= 5;
      if (keys['d']) player.x += 5;
      if (keys['w'] && player.grounded) {
        player.yVel = -10; // jump
        player.grounded = false;
      }

      // Gravity (fall damage disabled)
      player.yVel += gravity;
      player.y += player.yVel;

      // Collision with ground
      player.grounded = false;
      for (let b of blocks) {
        if (player.x < b.x + b.width &&
            player.x + player.width > b.x &&
            player.y < b.y + b.height &&
            player.y + player.height > b.y) {
          player.y = b.y - player.height;
          player.yVel = 0;
          player.grounded = true;
        }
      }

      // Draw player
      ctx.fillStyle = player.color;
      ctx.fillRect(player.x, player.y, player.width, player.height);

      requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
