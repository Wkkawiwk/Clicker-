<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>O$ Clicker</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      font-family: Arial, sans-serif;
    }

    body {
      background-color: #121212;
      color: #ffffff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }

    .top-bar {
      position: absolute;
      top: 20px;
      left: 20px;
      right: 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .stats {
      background: #1e1e1e;
      padding: 10px 16px;
      border-radius: 12px;
      font-size: 18px;
      font-weight: bold;
      border: 1px solid #333;
    }

    .stats span {
      color: #00e676;
    }

    .settings-btn {
      background: #1e1e1e;
      border: 1px solid #333;
      color: white;
      font-size: 26px;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.2s;
    }

    .settings-btn:active {
      transform: scale(0.9);
    }

    .game-area {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 25px;
    }

    .clicks-display {
      font-size: 28px;
      font-weight: bold;
      color: #cccccc;
    }

    .click-circle {
      width: 190px;
      height: 190px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #ff9800, #e65100);
      border: 6px solid #ffb74d;
      box-shadow: 0 0 30px rgba(255, 152, 0, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      font-weight: bold;
      color: white;
      cursor: pointer;
      transition: transform 0.08s;
    }

    .click-circle:active {
      transform: scale(0.92);
      box-shadow: 0 0 15px rgba(255, 152, 0, 0.6);
    }

    .modal-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.75);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 10;
    }

    .modal-overlay.active {
      display: flex;
    }

    .modal-box {
      background: #1e1e1e;
      border: 1px solid #444;
      border-radius: 16px;
      padding: 25px;
      width: 85%;
      max-width: 340px;
      text-align: center;
      position: relative;
    }

    .modal-title {
      font-size: 22px;
      margin-bottom: 15px;
      color: #ffb74d;
    }

    .rate-info {
      font-size: 18px;
      background: #2a2a2a;
      padding: 12px;
      border-radius: 10px;
      margin-bottom: 20px;
    }

    .withdraw-btn {
      width: 100%;
      padding: 14px;
      background: #00c853;
      color: #000;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      margin-bottom: 10px;
    }

    .withdraw-btn:active {
      background: #00e676;
    }

    .close-btn {
      width: 100%;
      padding: 10px;
      background: #333;
      color: #fff;
      font-size: 15px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }

    .message {
      margin-top: 12px;
      font-size: 14px;
      min-height: 18px;
      color: #ff5252;
    }
  </style>
</head>
<body>

  <div class="top-bar">
    <div class="stats">&#1041;&#1072;&#1083;&#1072;&#1085;&#1089;: <span id="balance">0</span> O$</div>
    <button class="settings-btn" onclick="openMenu()">&#9881;</button>
  </div>

  <div class="game-area">
    <div class="clicks-display">&#1050;&#1083;&#1080;&#1082;&#1086;&#1074;: <span id="clicks">0</span></div>
    <div class="click-circle" onclick="handleClick()">&#1050;&#1051;&#1048;&#1050;</div>
  </div>

  <div class="modal-overlay" id="menuModal">
    <div class="modal-box">
      <div class="modal-title">&#1054;&#1073;&#1084;&#1077;&#1085; &#1080; &#1074;&#1099;&#1074;&#1086;&#1076;</div>
      <div class="rate-info">
        &#1050;&#1091;&#1088;&#1089;: <b>10 &#1082;&#1083;&#1080;&#1082;&#1086;&#1074; = 1 O$</b><br>
        <small style="color: #aaa;">&#1044;&#1086;&#1089;&#1090;&#1091;&#1087;&#1085;&#1086;: <span id="availableOS">0</span> O$</small>
      </div>
      <button class="withdraw-btn" onclick="exchangeClicks()">&#1042;&#1099;&#1074;&#1077;&#1089;&#1090;&#1080; &#1074; O$</button>
      <button class="close-btn" onclick="closeMenu()">&#1047;&#1072;&#1082;&#1088;&#1099;&#1090;&#1100;</button>
      <div class="message" id="msg"></div>
    </div>
  </div>

  <script>
    let clicks = 0;
    let balanceOS = 0;

    const clicksEl = document.getElementById('clicks');
    const balanceEl = document.getElementById('balance');
    const availableOSEl = document.getElementById('availableOS');
    const menuModal = document.getElementById('menuModal');
    const msgEl = document.getElementById('msg');

    function handleClick() {
      clicks++;
      updateUI();
    }

    function openMenu() {
      msgEl.textContent = '';
      updateUI();
      menuModal.classList.add('active');
    }

    function closeMenu() {
      menuModal.classList.remove('active');
    }

    function exchangeClicks() {
      if (clicks >= 10) {
        let earnedOS = Math.floor(clicks / 10);
        let remainderClicks = clicks % 10;

        balanceOS += earnedOS;
        clicks = remainderClicks;

        msgEl.style.color = '#00e676';
        msgEl.textContent = '\u0423\u0441\u043f\u0435\u0448\u043d\u043e: +' + earnedOS + ' O$!';
        updateUI();
      } else {
        msgEl.style.color = '#ff5252';
        msgEl.textContent = '\u041d\u0443\u0436\u043d\u043e \u043c\u0438\u043d\u0438\u043c\u0443\u043c 10 \u043a\u043b\u0438\u043a\u043e\u0432!';
      }
    }

    function updateUI() {
      clicksEl.textContent = clicks;
      balanceEl.textContent = balanceOS;
      availableOSEl.textContent = Math.floor(clicks / 10);
    }
  </script>

</body>
</html>
