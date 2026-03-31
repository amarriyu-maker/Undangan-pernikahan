# Undangan-pernikahan
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Undangan Pernikahan</title>

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Poppins&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: #140d08;
    color: #fff;
    overflow-x: hidden;
}

/* ENVELOPE */
.envelope {
    height: 100vh;
    background: #1b120b;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
}

.open-btn {
    padding: 15px 30px;
    background: #D4AF37;
    border: none;
    border-radius: 30px;
    font-weight: bold;
    cursor: pointer;
}

/* HEADER */
.header {
    height: 100vh;
    background: url('https://i.ibb.co/6yJz9R0/batik.jpg') center/cover;
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    animation: fadeIn 2s;
}

h1 {
    font-family: 'Cinzel', serif;
    color: #D4AF37;
}

.section {
    padding: 80px 20px;
    text-align: center;
    opacity: 0;
    transform: translateY(40px);
    transition: 1s;
}

.section.show {
    opacity: 1;
    transform: translateY(0);
}

/* CARD */
.card {
    background: rgba(255,255,255,0.08);
    padding: 20px;
    border-radius: 20px;
    max-width: 400px;
    margin: auto;
}

/* SLIDESHOW */
.slider img {
    width: 100%;
    border-radius: 15px;
    margin-top: 15px;
}

/* MUSIC BTN */
.music-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #D4AF37;
    padding: 10px;
    border-radius: 50%;
    cursor: pointer;
}

/* ANIM */
@keyframes fadeIn {
    from {opacity:0;}
    to {opacity:1;}
}
</style>
</head>

<body>

<audio id="music" loop>
    <source src="gamelan.mp3" type="audio/mpeg">
</audio>

<!-- ENVELOPE -->
<div class="envelope" id="envelope">
    <h2>Kepada Yth.</h2>
    <h3 id="guest">Tamu Undangan</h3>
    <button class="open-btn" onclick="openInvite()">Buka Undangan</button>
</div>

<!-- MAIN -->
<div class="header" id="main">

<h1>Idoy & Mita</h1>

<div class="section">
    <h2>Countdown</h2>
    <div class="card">
        <p id="countdown"></p>
    </div>
</div>

<div class="section">
    <h2>Galeri</h2>
    <div class="slider">
        <img src="https://i.ibb.co/6yJz9R0/batik.jpg">
    </div>
</div>

<div class="section">
    <h2>Akad</h2>
    <div class="card">20 Des 2026 - 09:00</div>
</div>

<div class="section">
    <h2>Resepsi</h2>
    <div class="card">20 Des 2026 - 11:00</div>
</div>

</div>

<!-- MUSIC BUTTON -->
<div class="music-btn" onclick="toggleMusic()">🎵</div>

<script>
// buka undangan
function openInvite(){
    document.getElementById('envelope').style.display = 'none';
    document.getElementById('main').style.display = 'flex';

    document.getElementById('music').play();
}

// toggle musik
function toggleMusic(){
    const m = document.getElementById('music');
    m.paused ? m.play() : m.pause();
}

// nama tamu
const params = new URLSearchParams(window.location.search);
const name = params.get('to');
if(name){
    document.getElementById('guest').innerText = name;
}

// countdown
const target = new Date("2026-12-20 09:00:00").getTime();

setInterval(()=>{
    const now = new Date().getTime();
    const gap = target - now;

    const d = Math.floor(gap/(1000*60*60*24));
    const h = Math.floor((gap/(1000*60*60))%24);
    const m = Math.floor((gap/(1000*60))%60);

    document.getElementById("countdown").innerHTML =
        d+" Hari "+h+" Jam "+m+" Menit";
},1000);

// scroll anim
const sections = document.querySelectorAll('.section');
window.addEventListener('scroll', ()=>{
    sections.forEach(sec=>{
        if(sec.getBoundingClientRect().top < window.innerHeight-100){
            sec.classList.add('show');
        }
    });
});
</script>

</body>
</html>
