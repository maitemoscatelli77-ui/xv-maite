# xv-maite
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mis XV Años - Maite</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital@1&family=Great+Vibes&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">

<style>
body{
    margin:0;
    font-family:'Montserrat', sans-serif;
    background:linear-gradient(#ffffff,#fdecef);
    color:#555;
    text-align:center;
}
.container{
    max-width:430px;
    margin:auto;
    padding:30px 20px 50px;
}
h1{
    font-family:'Playfair Display', serif;
    font-style:italic;
    font-size:32px;
    margin-bottom:5px;
}
.name{
    font-family:'Great Vibes', cursive;
    font-size:48px;
    color:#c9a24d;
    margin:10px 0 20px;
}
.divider{
    width:60px;
    height:2px;
    background:#c9a24d;
    margin:20px auto;
}
.section{
    margin:25px 0;
}
.button{
    display:block;
    background:#c9a24d;
    color:#fff;
    text-decoration:none;
    padding:14px;
    border-radius:30px;
    margin:12px 0;
    font-size:16px;
}
.small{
    font-size:14px;
    color:#777;
}
.flower{
    font-size:22px;
    opacity:0.5;
}
.countdown{
    font-size:18px;
    margin-top:10px;
}
</style>
</head>

<body>

<audio autoplay loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/10/30/audio_4c6e4e64e2.mp3" type="audio/mpeg">
</audio>

<div class="container">

<div class="flower">✿</div>

<h1>Mis XV Años</h1>
<div class="name">Maite</div>

<p>
Hay momentos inolvidables que se atesoran en el corazón para siempre,<br>
por esa razón, quiero que compartas conmigo este día tan especial.
</p>

<div class="divider"></div>

<div class="section">
<p><strong>📅 Fecha</strong><br>28 de febrero de 2026</p>
<p><strong>🕤 Hora</strong><br>21:30</p>
<p><strong>📍 Lugar</strong><br>Av. Uruguay 1837 – Cordón</p>

<a class="button" href="https://www.google.com/maps/search/?api=1&query=Av.+Uruguay+1837+Cordón" target="_blank">
Ver ubicación
</a>
</div>

<div class="divider"></div>

<div class="section">
<p><strong>⏳ Falta</strong></p>
<div id="countdown" class="countdown"></div>
</div>

<div class="divider"></div>

<div class="section">
<p><strong>👗 Vestimenta</strong><br>Formal</p>
<p class="small">Por favor, no asistir de blanco ni tonalidades rosadas.</p>
</div>

<div class="divider"></div>

<div class="section">
<a class="button" href="https://calendar.google.com/calendar/render?action=TEMPLATE&text=Mis+XV+Años+Maite&dates=20260228T213000/20260301T030000&details=Mis+XV+Años&location=Av.+Uruguay+1837+Cordón" target="_blank">
Agregar al calendario
</a>

<a class="button" href="https://wa.me/59899986829?text=Hola%20Maite%2C%20confirmo%20mi%20asistencia%20a%20tus%20XV%20%F0%9F%92%95" target="_blank">
Confirmar asistencia
</a>
</div>

</div>

<script>
const eventDate = new Date("2026-02-28T21:30:00").getTime();
const countdown = document.getElementById("countdown");

setInterval(()=>{
    const now = new Date().getTime();
    const distance = eventDate - now;

    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance % (1000*60*60*24)) / (1000*60*60));
    const minutes = Math.floor((distance % (1000*60*60)) / (1000*60));

    countdown.innerHTML = days + " días • " + hours + " hs • " + minutes + " min";
},1000);
</script>

</body>
</html>
