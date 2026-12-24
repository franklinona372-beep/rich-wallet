<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<title>Rich Wallet</title>
<style>
  body { background: #0a0a0f; color: #fff; font-family: system-ui; padding: 20px; }
  h1 { font-size: 28px; margin-bottom: 8px; }
  p { color: #888; }
  button { background: #3b82f6; color: #fff; border: 0; padding: 14px 24px; border-radius: 10px; font-size: 16px; width: 100%; margin-top: 20px; }
</style>
</head>
<body>
  <h1>Rich Wallet</h1>
  <p>Управление Telegram-подарками</p>
  <button onclick="document.getElementById('out').innerText='Подключение...'">
    Подключить кошелёк
  </button>
  <div id="out" style="margin-top:20px;color:#4ade80;"></div>
  <script>
    if (window.Telegram) Telegram.WebApp.ready();
  </script>
</body>
</html>

