<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Malak 💖</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;700&display=swap" rel="stylesheet">

<style>
body{
margin:0;
font-family:'Cairo',sans-serif;
background:black;
overflow:hidden;
color:white;
text-align:center;
}

/* Video Background */
video{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
z-index:-1;
}

/* Overlay */
.overlay{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.5);
}

/* Card */
.card{
position:relative;
top:50%;
transform:translateY(-50%);
margin:auto;
width:90%;
max-width:400px;
padding:20px;
border-radius:20px;
background:rgba(255,255,255,0.1);
backdrop-filter:blur(20px);
box-shadow:0 0 40px rgba(255,0,100,0.5);
}

/* Image */
img{
width:180px;
height:180px;
border-radius:50%;
object-fit:cover;
border:4px solid white;
box-shadow:0 0 30px pink;
}

/* Glow */
.glow{
text-shadow:0 0 10px pink,0 0 20px red;
}

/* Button */
button{
margin-top:20px;
padding:12px 30px;
border:none;
border-radius:30px;
background:linear-gradient(45deg,#ff4d6d,#ff99ac);
color:white;
font-size:18px;
cursor:pointer;
transition:0.3s;
}

button:hover{
transform:scale(1.1);
box-shadow:0 0 20px pink;
}

/* Message */
#message{
margin-top:20px;
font-size:18px;
white-space:pre-line;
}

/* Hearts */
.heart{
position:fixed;
bottom:-10px;
animation:float 6s linear infinite;
}

@keyframes float{
0%{transform:translateY(0) scale(1);}
100%{transform:translateY(-100vh) scale(1.5);}
}

/* Fade */
.fade{
animation:fadeIn 2s;
}

@keyframes fadeIn{
from{opacity:0;}
to{opacity:1;}
}

</style>
</head>

<body>

<video autoplay muted loop>
<source src="https://cdn.coverr.co/videos/coverr-love-rose-1584/1080p.mp4">
</video>

<div class="overlay"></div>

<div class="card fade">

<h1 class="glow">🎂 Malak 🎂</h1>

<img src="malak.jpg">

<h3 id="countdown"></h3>

<button onclick="unlock()">افتحي المفاجأة 💖</button>

<div id="content" style="display:none;">

<div id="message"></div>

<div style="margin-top:20px;">
<p>🎶 أغاني ليكي</p>

<iframe src="https://www.tiktok.com/embed/ZSHaq5JEL/" width="300"></iframe>
<iframe src="https://www.tiktok.com/embed/ZSHaqPb88/" width="300"></iframe>
<iframe src="https://www.tiktok.com/embed/ZSHaqHb3b/" width="300"></iframe>

</div>

<h3>✨ Happy birthday baby 💖❤️ ✨</h3>

</div>

<button onclick="playMusic()">🎧 شغلي الموسيقى</button>

</div>

<audio id="music" loop>
<source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3">
</audio>

<script>

/* Countdown */
let birthday=new Date("April 12, 2026 00:00:00").getTime();

setInterval(()=>{
let now=new Date().getTime();
let diff=birthday-now;
let d=Math.floor(diff/(1000*60*60*24));
document.getElementById("countdown").innerHTML="🎉 باقي "+d+" يوم 🎉";
},1000);

/* Unlock */
function unlock(){
let pass=prompt("كلمة السر 💖");
if(pass==="Malak"){
document.getElementById("content").style.display="block";
startMessage();
}else{
alert("غلط 😢");
}
}

/* Message typing */
let text=`كل سنة وانتي طيبة يا أجمل وألطف ملوكه وإنسانة في حياتي 🎂❤️
بجد يوم ميلادك يوم مميز جدًا… لأنه اليوم اللي الدنيا كسبت فيه شخص زيك 💖

أنا محظوظ إني أعرفك يا Malak ❤️
Happy birthday ya baby 😍❤️`;

function startMessage(){
let i=0;
let msg=document.getElementById("message");

function type(){
if(i<text.length){
msg.innerHTML+=text.charAt(i);
i++;
setTimeout(type,30);
}
}
type();
}

/* Music */
function playMusic(){
document.getElementById("music").play();
}

/* Hearts */
setInterval(()=>{
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(Math.random()*20+10)+"px";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),6000);
},200);

</script>

</body>
</html>
