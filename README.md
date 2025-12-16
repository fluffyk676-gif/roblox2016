# roblox2016
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROBLOX 2016</title>

<style>
body {
    margin:0;
    font-family: Arial;
    background:#e1e1e1;
    overflow:hidden;
}

/* ===== ОБЩЕЕ ===== */
button {
    padding:15px;
    font-size:18px;
    border:none;
    background:#0074bd;
    color:white;
    border-radius:6px;
}

/* ===== МЕНЮ ===== */
.screen {
    display:none;
    width:100vw;
    height:100vh;
}

#menu {
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    background:linear-gradient(#2b2b2b,#1b1b1b);
    color:white;
}

#menu h1 { font-size:48px; }
.menu-btn { width:260px; margin:10px; }

/* ===== АВАТАР ===== */
#avatar {
    background:#cfcfcf;
    padding-top:40px;
    text-align:center;
}

#avatarBox {
    width:100px;
    height:150px;
    background:red;
    margin:20px auto;
}

.color-btn {
    width:40px;
    height:40px;
    margin:5px;
    border-radius:5px;
    display:inline-block;
}

/* ===== ИГРА ОББИ ===== */
#obby {
    background:skyblue;
    position:relative;
}

.player {
    width:30px;
    height:30px;
    position:absolute;
    bottom:80px;
    left:40px;
}

.platform {
    width:100px;
    height:20px;
    background:#777;
    position:absolute;
}

#ground {
    position:absolute;
    bottom:0;
    width:100%;
    height:80px;
    background:#4caf50;
}

/* ===== DOMAIN ===== */
#domain {
    background:black;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    flex-direction:column;
}

#circle {
    width:50px;
    height:50px;
    border:4px solid purple;
    border-radius:50%;
    animation: expand 2s forwards;
}

@keyframes expand {
    to {
        width:500px;
        height:500px;
    }
}

/* ===== ТАЧ КНОПКИ ===== */
.controls {
    position:absolute;
    bottom:20px;
    left:20px;
}

.ctrl {
    width:60px;
    height:60px;
    background:#333;
    color:white;
    border-radius:50%;
    display:inline-flex;
    align-items:center;
    justify-content:center;
    font-size:24px;
    margin:5px;
}
</style>
</head>

<body>

<!-- ===== МЕНЮ ===== -->
<div id="menu" class="screen" style="display:flex">
    <h1>ROBLOX</h1>
    <p>2016 Prototype</p>
    <button class="menu-btn" onclick="openScreen('avatar')">Avatar</button>
    <button class="menu-btn" onclick="openObby()">Play Obby</button>
    <button class="menu-btn" onclick="openDomain()">Domain Expansion</button>
</div>

<!-- ===== АВАТАР ===== -->
<div id="avatar" class="screen">
    <h2>Avatar Editor</h2>
    <div id="avatarBox"></div>
    <div>
        <div class="color-btn" style="background:red" onclick="setColor('red')"></div>
        <div class="color-btn" style="background:blue" onclick="setColor('blue')"></div>
        <div class="color-btn" style="background:green" onclick="setColor('green')"></div>
        <div class="color-btn" style="background:black" onclick="setColor('black')"></div>
    </div>
    <br>
    <button onclick="openScreen('menu')">Back</button>
</div>

<!-- ===== ОББИ ===== -->
<div id="obby" class="screen">
    <div id="ground"></div>
    <div id="player" class="player"></div>

    <div class="platform" style="left:150px; bottom:150px"></div>
    <div class="platform" style="left:300px; bottom:220px"></div>

    <div class="controls">
        <div class="ctrl" ontouchstart="move(-10)">◀</div>
        <div class="ctrl" ontouchstart="jump()">⬆</div>
        <div class="ctrl" ontouchstart="move(10)">▶</div>
    </div>
</div>

<!-- ===== DOMAIN ===== -->
<div id="domain" class="screen">
    <h2>Domain Expansion</h2>
    <div id="circle"></div>
    <br>
    <button onclick="openScreen('menu')">Exit</button>
</div>

<script>
let avatarColor = "red";
let player = document.getElementById("player");
let x = 40, y = 80, vy = 0;

function openScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.style.display="none");
    document.getElementById(id).style.display="block";
}

function setColor(c) {
    avatarColor = c;
    document.getElementById("avatarBox").style.background = c;
}

function openObby() {
    openScreen("obby");
    player.style.background = avatarColor;
}

function move(dx) {
    x += dx;
}

function jump() {
    if (y <= 80) vy = 15;
}

function openDomain() {
    openScreen("domain");
    let c = document.getElementById("circle");
    c.style.animation = "none";
    void c.offsetWidth;
    c.style.animation = "expand 2s forwards";
}

function loop() {
    vy -= 1;
    y += vy;
    if (y < 80) { y = 80; vy = 0; }
    player.style.left = x + "px";
    player.style.bottom = y + "px";
    requestAnimationFrame(loop);
}
loop();
</script>

</body>
</html>
