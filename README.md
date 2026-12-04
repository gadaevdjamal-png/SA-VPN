<!DOCTYPE html>

<html lang="ru">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<meta name="theme-color" content="#080d19">

<title>SA VPN</title>

<style>

* {

  box-sizing: border-box;

}

body {

  margin: 0;

  padding: 30px 20px;

  min-height: 100vh;

  background: #080d19;

  color: white;

  font-family: Arial, sans-serif;

}

main {

  max-width: 430px;

  margin: auto;

  text-align: center;

}

.logo {

  width: 75px;

  height: 75px;

  margin: 35px auto 15px;

  display: flex;

  align-items: center;

  justify-content: center;

  background: #1264ed;

  border-radius: 22px;

  font-size: 25px;

  font-weight: bold;

  box-shadow: 0 0 30px #1264ed66;

}

h1 {

  font-size: 32px;

  margin-bottom: 8px;

}

.subtitle {

  color: #8c9bb5;

  margin-bottom: 45px;

}

.status {

  color: #ff6262;

  margin-bottom: 20px;

}

.circle {

  width: 180px;

  height: 180px;

  margin: 0 auto 30px;

  border: 3px solid #1264ed;

  border-radius: 50%;

  display: flex;

  align-items: center;

  justify-content: center;

  box-shadow: 0 0 35px #1264ed33;

}

.circle span {

  font-size: 55px;

}

button {

  width: 100%;

  padding: 18px;

  border: none;

  border-radius: 15px;

  background: #1264ed;

  color: white;

  font-size: 18px;

  font-weight: bold;

  margin-bottom: 15px;

}

button:active {

  transform: scale(0.98);

}

.info {

  margin-top: 30px;

  padding: 18px;

  background: #111d32;

  border-radius: 15px;

  color: #9eacc4;

  font-size: 14px;

  line-height: 1.6;

}

footer {

  margin-top: 35px;

  color: #53627a;

  font-size: 12px;

}

</style>

</head>

<body>

<main>

<div class="logo">SA</div>

<h1>SA VPN</h1>

<div class="subtitle">Безопасное подключение</div>

<div class="status" id="status">● VPN отключён</div>

<div class="circle">

  <span>🔒</span>

</div>

<button onclick="showMessage()">Подключиться</button>

<div class="info">

  Добро пожаловать в SA VPN!<br>

  Ваше приватное пространство в интернете.

</div>

<footer>SA VPN © 2026</footer>

</main>

<script>

function showMessage() {

  alert("Для настоящего VPN-подключения необходимо добавить VPN-сервер и конфигурацию WireGuard.");

}

</script>

</body>

</html>
