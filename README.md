<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KOTOKTANO | BRUTAL MODE</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">

<style>
:root{ --neon:#00ffee; }

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Orbitron',sans-serif;
}

body{
    background:#050505;
    color:white;
    overflow-x:hidden;
    transition:0.3s;
}

/* RGB */
@keyframes rgb{
    0%{filter:hue-rotate(0deg);}
    100%{filter:hue-rotate(360deg);}
}
.rgb{ animation:rgb 6s linear infinite; }

/* SHAKE */
@keyframes shake{
    0%{transform:translateX(0)}
    25%{transform:translateX(-6px)}
    50%{transform:translateX(6px)}
    75%{transform:translateX(-6px)}
    100%{transform:translateX(0)}
}
.shake{ animation:shake 0.3s; }

/* GLOW */
.glow{
    box-shadow:
    0 0 10px var(--neon),
    0 0 30px var(--neon),
    inset 0 0 15px var(--neon);
}

/* SOUND BTN */
.sound-btn{
    position:fixed;
    top:15px;
    right:15px;
    padding:8px 12px;
    background:black;
    border:1px solid var(--neon);
    color:var(--neon);
    cursor:pointer;
    z-index:999;
}

/* LOGIN */
.center{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}
.card{
    background:#0b0b0b;
    border:2px solid var(--neon);
    padding:25px;
    border-radius:15px;
    max-width:380px;
    width:100%;
}
.card h1{text-align:center;margin-bottom:10px}

input,button{
    width:100%;
    padding:10px;
    margin-top:10px;
    background:black;
    border:1px solid var(--neon);
    color:var(--neon);
}

button{
    font-weight:bold;
    cursor:pointer;
    transition:0.2s;
}
button:hover{
    transform:scale(1.05);
    box-shadow:0 0 20px var(--neon);
}

.hidden{display:none}

/* MAIN UI */
.container{display:flex;min-height:100vh}
.sidebar{
    width:220px;
    background:#080808;
    border-right:2px solid var(--neon);
    padding:15px;
}
.sidebar button{margin-bottom:10px}
.main{flex:1;padding:20px}

/* ADMIN */
.admin{
    border:2px dashed red;
    padding:15px;
    margin-top:15px;
}

/* MOBILE */
@media(max-width:768px){
    .container{flex-direction:column}
    .sidebar{
        width:100%;
        display:flex;
        overflow-x:auto;
    }
    .sidebar button{min-width:150px}
}
</style>
</head>

<body>

<button class="sound-btn rgb" onclick="toggleSound()">🔊 SOUND</button>
<audio id="bgm" loop>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_5c0b6c.mp3">
</audio>

<!-- LOGIN -->
<div class="center" id="loginScreen">
<div class="card rgb glow" id="loginCard">
<h1>KOTOKTANO</h1>
<p>Masukkan Key</p>
<input id="keyInput" placeholder="Key">
<button onclick="checkKey()">VERIFY</button>
<button onclick="generateKey()">GENERATE KEY</button>
<button onclick="discordLogin()">DISCORD LOGIN</button>
<p id="status"></p>
</div>
</div>

<!-- MAIN -->
<div class="container hidden" id="mainUI">
<div class="sidebar rgb">
<button onclick="menu('home')">🏠 HOME</button>
<button onclick="menu('features')">⚡ FEATURES</button>
<button onclick="menu('admin')">👑 ADMIN</button>
</div>

<div class="main">
<div id="home" class="card rgb glow">
<h1 id="welcomeText"></h1>
<p>LEVEL BRUTAL MAX 🔥</p>
</div>

<div id="features" class="card hidden rgb glow">
<p>✔ RGB Brutal</p>
<p>✔ Hacker Typing</p>
<p>✔ Auto Sound</p>
<p>✔ Shake Error</p>
<p>✔ Admin Mode</p>
</div>

<div id="admin" class="card hidden rgb glow">
<h2>ADMIN PANEL</h2>
<input id="adminPass" placeholder="Admin Password">
<button onclick="adminLogin()">LOGIN ADMIN</button>

<div id="adminPanel" class="admin hidden">
<p>⚠ ADMIN MODE ACTIVE</p>
<p>Current Key:</p>
<p id="currentKey"></p>
</div>
</div>
</div>
</div>

<script>
let CURRENT_KEY="KOTOKTANO-DEWA";
let sound=false;

/* TYPE EFFECT */
function typeText(el,text){
    el.innerText="";
    let i=0;
    let int=setInterval(()=>{
        el.innerText+=text[i];
        i++;
        if(i>=text.length)clearInterval(int);
    },40);
}

window.onload=()=>{
    typeText(document.getElementById("welcomeText"),"WELCOME USER");
}

/* FLASH */
function brutalFlash(){
    document.body.style.background="#00ffee";
    setTimeout(()=>document.body.style.background="#050505",80);
}

function status(msg,color){
    let s=document.getElementById("status");
    s.innerText=msg;
    s.style.color=color;
}

function checkKey(){
    let k=document.getElementById("keyInput").value;
    let card=document.getElementById("loginCard");

    if(k===CURRENT_KEY){
        loginSuccess();
    }else{
        status("ACCESS DENIED ❌","red");
        card.classList.add("shake");
        setTimeout(()=>card.classList.remove("shake"),300);
    }
}

function generateKey(){
    CURRENT_KEY="KOTO-"+Math.random().toString(36).substr(2,8).toUpperCase();
    status("NEW KEY: "+CURRENT_KEY,"lime");
}

function discordLogin(){
    status("DISCORD LOGIN SUCCESS (DEMO)","cyan");
    loginSuccess();
}

function loginSuccess(){
    toggleSound();
    brutalFlash();
    document.getElementById("loginScreen").classList.add("hidden");
    document.getElementById("mainUI").classList.remove("hidden");
}

function toggleSound(){
    let bgm=document.getElementById("bgm");
    sound=!sound;
    sound?bgm.play():bgm.pause();
}

function menu(id){
    document.querySelectorAll('.main .card').forEach(c=>c.classList.add("hidden"));
    document.getElementById(id).classList.remove("hidden");
}

function adminLogin(){
    if(document.getElementById("adminPass").value==="ADMIN-DEWA"){
        document.documentElement.style.setProperty('--neon','red');
        document.getElementById("adminPanel").classList.remove("hidden");
        document.getElementById("currentKey").innerText=CURRENT_KEY;
    }else{
        alert("ADMIN DENIED");
    }
}
</script>

</body>
</html>
