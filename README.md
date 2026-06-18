<html lang="es">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Invitación Floral</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{

min-height:100vh;

padding:25px;

display:flex;

justify-content:center;

align-items:flex-start;

overflow-y:auto;

font-family:Arial;

background:
linear-gradient(
180deg,
#fff7fa,
#ffe8f2
);

position:relative;

}

.card{

width:min(100%,420px);

background:white;

margin:30px 0;

padding:32px;

border-radius:32px;

text-align:center;

box-shadow:
0 20px 60px rgba(0,0,0,.10);

position:relative;

z-index:2;

}

.flores{

font-size:28px;

margin-bottom:10px;

}

h1{

font-size:38px;

color:#d56d9b;

margin-bottom:12px;

}

.sub{

color:#777;

line-height:1.6;

margin-bottom:22px;

}

.info{

font-size:18px;

line-height:2;

color:#555;

}

.pisto{

margin-top:18px;

padding:18px;

border-radius:18px;

background:#fff6ef;

color:#865d49;

line-height:1.8;

}

#contador{

margin-top:20px;

padding:20px;

border-radius:22px;

background:#fff3f9;

color:#d56d9b;

font-size:22px;

font-weight:bold;

line-height:1.6;

}

.btn{

display:block;

width:100%;

margin-top:14px;

padding:16px;

border-radius:30px;

text-decoration:none;

font-weight:bold;

font-size:16px;

transition:.3s;

}

.maps{

border:2px solid #d56d9b;

color:#d56d9b;

}

.whatsapp{

background:#d56d9b;

color:white;

}

.btn:hover{

transform:translateY(-2px);

}

.frase{

margin-top:24px;

color:#999;

font-style:italic;

line-height:1.7;

}

.flor{

position:fixed;

font-size:22px;

pointer-events:none;

animation:caer linear infinite;

}

@keyframes caer{

from{

transform:
translateY(-100px);

}

to{

transform:
translateY(110vh);

}

}

</style>

</head>

<body>

<div class="card">

<div class="flores">

🌷 🌸 🌷

</div>

<h1>

Mi Cumpleaños

</h1>

<p class="sub">

Te invito a celebrar conmigo este día especial ✨

</p>

<div class="info">

📅 <b>27 de junio de 2026</b>

<br>

🕑 <b>2:00 PM</b>

<br>

📍 Te espero 💗

</div>

<div class="pisto">

🥂 <b>Importante</b>

<br>

Cada invitado trae su bebida favorita para compartir 🍾✨

</div>

<div id="contador">

⏳ Cargando...

</div>

<a
class="btn maps"
href="https://maps.app.goo.gl/PmHPGYareohfQJ9HA?g_st=aw"
target="_blank">

Ver ubicación 📍

</a>

<a
class="btn whatsapp"
href="https://wa.me/524493839685?text=Hola%20✨%20confirmo%20mi%20asistencia"
target="_blank">

Confirmar asistencia 💌

</a>

<div class="frase">

“Tu presencia hará este día aún más especial 🌷”

</div>

</div>

<script>

function cuenta(){

const evento=
new Date(
"2026-06-27T14:00:00"
);

const ahora=
new Date();

const dif=
evento-ahora;

if(dif<=0){

contador.innerHTML=
"🎉 ¡Ya comenzó la fiesta!";

return;

}

let d=
Math.floor(
dif/86400000
);

let h=
Math.floor(
(dif%86400000)
/3600000
);

let m=
Math.floor(
(dif%3600000)
/60000
);

let s=
Math.floor(
(dif%60000)
/1000
);

contador.innerHTML=

`
⏳ Faltan

<br><br>

${d} días

<br>

${h} horas

<br>

${m} minutos

<br>

${s} segundos

`;

}

setInterval(
cuenta,
1000
);

cuenta();

function flor(){

const f=
document.createElement(
"div"
);

f.className=
"flor";

f.innerHTML=
["🌷","🌸","🌼","💮"]
[Math.floor(Math.random()*4)];

f.style.left=
Math.random()*100+"vw";

f.style.animationDuration=
(4+Math.random()*5)
+"s";

document.body.appendChild(f);

setTimeout(()=>{

f.remove();

},9000);

}

setInterval(
flor,
450
);

</script>

</body>
</html>
