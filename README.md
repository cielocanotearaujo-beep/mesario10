<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Mesario #10 ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
overflow:hidden;
font-family:'Poppins',sans-serif;
background:linear-gradient(180deg,#fdf3e7,#f6e2c5);
height:100vh;
}

/* Fondo */

#bg{
position:fixed;
width:100%;
height:100%;
overflow:hidden;
}

.star{
position:absolute;
width:4px;
height:4px;
background:white;
border-radius:50%;
animation:twinkle 2s infinite;
opacity:.8;
}

@keyframes twinkle{
50%{
opacity:.2;
transform:scale(.5);
}
}

/* Pantalla principal */

#home{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
}

h2{
font-family:'Great Vibes',cursive;
font-size:42px;
color:#8d001c;
margin-bottom:20px;
}

#text{
margin-top:25px;
font-size:18px;
color:#7a2d2d;
animation:float 2s infinite;
}

@keyframes float{
50%{
transform:translateY(-6px);
}
}

/* SOBRE */

#envelope{
width:320px;
height:220px;
position:relative;
cursor:pointer;
transition:.5s;
}

#envelope:hover{
transform:scale(1.04);
}

.base{
position:absolute;
bottom:0;
width:100%;
height:160px;
background:#99192d;
border-radius:0 0 12px 12px;
box-shadow:0 15px 40px rgba(0,0,0,.25);
}

.left{
position:absolute;
border-top:80px solid transparent;
border-bottom:80px solid transparent;
border-left:160px solid #b32138;
bottom:0;
}

.right{
position:absolute;
right:0;
border-top:80px solid transparent;
border-bottom:80px solid transparent;
border-right:160px solid #7e0d20;
bottom:0;
}

.top{
position:absolute;
width:0;
height:0;
border-left:160px solid transparent;
border-right:160px solid transparent;
border-top:110px solid #d7b16d;
transform-origin:top;
transition:1s;
z-index:10;
}

#seal{
position:absolute;
left:50%;
bottom:58px;
transform:translateX(-50%);
width:48px;
height:48px;
border-radius:50%;
background:#8d001c;
display:flex;
justify-content:center;
align-items:center;
color:white;
font-size:22px;
animation:beat 1s infinite;
z-index:15;
}

@keyframes beat{
50%{
transform:translateX(-50%) scale(1.15);
}
}

/* Carta */

#paper{
position:absolute;
left:50%;
bottom:18px;
transform:translateX(-50%);
width:270px;
height:170px;
background:#fffdf7;
border-radius:8px;
transition:1.2s;
z-index:5;
box-shadow:0 5px 15px rgba(0,0,0,.15);
display:flex;
justify-content:center;
align-items:center;
font-family:'Great Vibes';
font-size:30px;
color:#8d001c;
}

/* Página */
#letterPage{
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100vh;
background:#fffaf2;
padding:20px;

overflow-y:auto;
overflow-x:hidden;

justify-content:center;
align-items:flex-start;
}

#card{
max-width:650px;
background:white;
padding:35px;
border-radius:18px;
box-shadow:0 15px 40px rgba(0,0,0,.2);
animation:show .8s;
}

@keyframes show{
from{
opacity:0;
transform:scale(.8);
}
to{
opacity:1;
transform:scale(1);
}
}

#typing{
white-space:pre-line;
line-height:1.8;
font-size:18px;
margin-top:20px;
}

button{
margin-top:25px;
padding:12px 24px;
border:none;
background:#8d001c;
color:white;
border-radius:25px;
font-size:16px;
cursor:pointer;
transition:.3s;
}

button:hover{
transform:scale(1.08);
}

</style>
</head>

<body>

<div id="bg"></div>

<section id="home">

<h2>Sorpresa ❤️</h2>

<div id="envelope">

<div class="top" id="flap"></div>

<div class="left"></div>

<div class="right"></div>

<div class="base"></div>

<div id="paper">

</div>

<div id="seal">
❤
</div>

</div>

<p id="text">
Presiona el corazón para abrir mi carta...
</p>

</section>

<section id="letterPage">

<div id="card">

<h1 style="font-family:'Great Vibes';font-size:48px;color:#8d001c;text-align:center;">
Para Mi Chulo 💗
</h1>

<p style="text-align:center;color:#666;">
De: Tu Cielito ❤️
</p>

<div id="typing"></div>

<div style="text-align:right;margin-top:35px;font-family:'Great Vibes';font-size:34px;color:#8d001c;">
Con todo mi amor ❤️
<br>
Feliz 10 mesesitos
</div>

<div style="text-align:center;">

<button id="restart">
Volver al inicio ❤️
</button>

</div>

</div>

</section>

<script>

const mensaje=`Mi amor...
Hoy celebramos nuestro mes número 10. ❤️
Quién diría que dos personas que un día hicieron click, comenzaron a conocerse y terminarían construyendo algo tan bonito.
Gracias por cada abrazo, por cada sonrisa, por cada momento en el que me haces sentir segura,feliz y amada.
Eres mi lugar favorito.
Mi paz.
Mi felicidad.
No importa cuánto pase el tiempo
Siempre volvería a elegirte.
Feliz mes mi amor
Te amo infinitamente. ❤️`;

const envelope=document.getElementById("envelope");
const flap=document.getElementById("flap");
const paper=document.getElementById("paper");
const home=document.getElementById("home");
const page=document.getElementById("letterPage");
const typing=document.getElementById("typing");
const restart=document.getElementById("restart");

let abierto=false;

envelope.onclick=()=>{

if(abierto)return;

abierto=true;

flap.style.transform="rotateX(180deg)";

paper.style.bottom="130px";

paper.style.height="260px";

paper.innerHTML="✨";

setTimeout(()=>{

home.style.opacity="0";

setTimeout(()=>{

home.style.display="none";

page.style.display="flex";

escribir();

lluvia();

},700);

},1800);

};

function escribir(){

typing.innerHTML="";

let i=0;

function maquina(){

if(i<mensaje.length){

typing.innerHTML+=mensaje.charAt(i);

i++;

setTimeout(maquina,35);

}

}

maquina();

}
function lluvia(){

// ⭐ Estrellas
for(let i=0;i<40;i++){

const s=document.createElement("div");
s.className="star";
s.style.left=Math.random()*100+"vw";
s.style.top=Math.random()*100+"vh";
s.style.animationDelay=Math.random()*2+"s";

document.getElementById("bg").appendChild(s);

}

// ❤️ Corazones
setInterval(()=>{

const h=document.createElement("div");

h.innerHTML=["❤️","💖","💕","💗"][Math.floor(Math.random()*4)];

h.style.position="fixed";
h.style.left=Math.random()*100+"vw";
h.style.top="-30px";
h.style.fontSize=(20+Math.random()*18)+"px";
h.style.pointerEvents="none";
h.style.transition="transform 6s linear, opacity 6s linear";
h.style.zIndex="999";

document.body.appendChild(h);

setTimeout(()=>{
h.style.transform="translateY(110vh) rotate(360deg)";
h.style.opacity="0";
},50);

setTimeout(()=>{
h.remove();
},6000);

},250);

}

// 🔁 Eres mi todo

restart.onclick=()=>{

location.reload();

}

</script>

</body>
</html>
