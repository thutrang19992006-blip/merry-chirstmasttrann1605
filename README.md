# merry-chirstmasttrann1605
index.html
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Merry Christmas 🎄</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <canvas id="c"></canvas>

  <!-- UI góc phải trên (giống ảnh) -->
  <div class="hud">
    <button id="toggle" class="icon-btn" aria-label="Toggle music">
      <span id="icon">🔇</span>
    </button>

    <input id="vol" type="range" min="0" max="1" step="0.01" value="0.7" />
    <span id="label">Music OFF</span>
  </div>

  <!-- Nhạc: đặt file music.mp3 cùng thư mục -->
  <audio id="bgm" src="music.mp3" preload="auto" loop></audio>

  <script src="script.js"></script>
</body>
</html>
