<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MiniCraft - Textured Edition</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #87ceeb;
      font-family: monospace;
    }
    canvas {
      display: block;
      background: url('https://i.imgur.com/QINm8jP.png'); /* Sky texture */
      background-size: cover;
    }
    #hud {
      position: absolute;
      top: 10px;
      left: 10px;
      background: rgba(0, 0, 0, 0.6);
      color: #fff;
      padding: 10px 14px;
      border-radius: 6px;
      font-size: 16px;
      letter-spacing: 1px;
    }
    #tool {
      position: absolute;
      bottom: 20px;
      right: 20px;
      width: 80px;
      image-rendering: pixelated;
    }
  </style>
</head>
<body>
  <div id="hud">⛏️ MINEFREAK — Tools never break | Fall Damage: OFF | Lobby: 25 Players</div>
  <canvas id="gameCanvas"></canvas>
  <img id="tool" src="https://i.imgur.com/Xe2zDn5.png" alt="Diamond Pickaxe" />

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    // Load block textures
    const grassImg = new Image();
    grassImg.src = 'https://i.imgur.com/1F1qT7a.png'; // Grass texture
    const dirtImg = new Image();
    dirtImg.src = 'https://i.imgur.com/EEYF2z8.png'; // Dirt texture

    // Player setup
    const player = {
      x: 200, y: 200,
      width: 40, height: 40,
      color: '#00aa00',
      yVel: 0,
      grounded: false
    };

    const gravity = 0.5;
    const blocks = [];

    // Generate ground
    const groundHeight = 60;
    for (let i = 0; i < 100; i++) {
      const y = canvas.height - groundHeight;
      blocks.push({
        x: i * 60,
        y: y,
        width: 60,
        height: groundHeight,
        texture: grassImg
      });
      // Add a layer of dirt under each grass block
      blocks.push({
        x: i * 60,
        y: y + 60,
        width: 60,
        height: groundHeight,
        texture: dirtImg
      });
    }

    // Keyboard input
    const keys = {};
    window.addEventListener('keydown', e => keys[e.key.toLowerCase()] = true);
    window.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);

    function drawBlock(b) {
      if (b.texture.complete) {
        ctx.drawImage(b.texture, b.x, b.y, b.width, b.height);
      } else {
        ctx.fillStyle = '#654321';
        ctx.fillRect(b.x, b.y, b.width, b.height);
      }
    }

    function gameLoop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Draw all blocks
      for (let b of blocks) drawBlock(b);

      // Movement
      if (keys['a'] || keys['arrowleft']) player.x -= 5;
      if (keys['d'] || keys['arrowright']) player.x += 5;
      if ((keys['w'] || keys['arrowup']) && player.grounded) {
        player.yVel = -10;
        player.grounded = false;
      }

      // Gravity (fall damage off)
      player.yVel += gravity;
      player.y += player.yVel;
      player.grounded = false;

      // Collision detection
      for (let b of blocks) {
        if (
          player.x < b.x + b.width &&
          player.x + player.width > b.x &&
          player.y < b.y + b.height &&
          player.y + player.height > b.y
        ) {
          if (player.yVel >= 0) {
            player.y = b.y - player.height;
            player.yVel = 0;
            player.grounded = true;
          }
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
