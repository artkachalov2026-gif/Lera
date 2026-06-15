<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Для Леры ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: Arial, sans-serif;
    background:#fff5f7;
    overflow:hidden;
}

.screen{
    display:none;
    height:100vh;
    width:100%;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    padding:20px;
}

.active{
    display:flex;
}

h1{
    color:#ff4d88;
    margin-bottom:15px;
}

h2{
    margin-bottom:20px;
}

button{
    border:none;
    border-radius:15px;
    padding:12px 25px;
    cursor:pointer;
    font-size:16px;
    margin:10px;
}

.next{
    background:#ff7aa8;
    color:white;
}

.timer{
    margin:25px 0;
    font-size:22px;
    line-height:1.8;
}

.envelopes{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:15px;
    max-width:600px;
}

.envelope{
    width:120px;
    height:100px;
    background:white;
    border-radius:15px;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:40px;
    cursor:pointer;
    box-shadow:0 4px 10px rgba(0,0,0,.1);
}

.popup{
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.5);
    display:none;
    justify-content:center;
    align-items:center;
}

.card{
    background:white;
    padding:25px;
    border-radius:20px;
    width:90%;
    max-width:400px;
}

.card button{
    margin-top:15px;
}

#yes{
    background:#ff6f91;
    color:white;
}

#no{
    background:#ddd;
}

.heart{
    position:absolute;
    color:pink;
    animation:float 5s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-100px);
        opacity:0;
    }
}
</style>
</head>

<body>

<!-- Экран 1 -->
<div class="screen active" id="screen1">
    <h1>Лера ❤️</h1>
    <p>У меня к тебе есть кое-что важное...</p>
    <button class="next" onclick="showScreen(2)">Далее</button>
</div>

<!-- Экран 2 -->
<div class="screen" id="screen2">
    <h1>Мы вместе уже</h1>

    <div class="timer" id="timer"></div>

    <button class="next" onclick="showScreen(3)">Далее</button>
</div>

<!-- Экран 3 -->
<div class="screen" id="screen3">
    <h2>Несколько причин, почему ты особенная для меня ❤️</h2>

    <div class="envelopes">
        <div class="envelope" onclick="openCard(0)">💌</div>
        <div class="envelope" onclick="openCard(1)">💌</div>
        <div class="envelope" onclick="openCard(2)">💌</div>
        <div class="envelope" onclick="openCard(3)">💌</div>
        <div class="envelope" onclick="openCard(4)">💌</div>
    </div>

    <button class="next" onclick="showScreen(4)">Далее</button>
</div>

<!-- Экран 4 -->
<div class="screen" id="screen4">
    <div style="font-size:80px;">🐻</div>

    <h2>Лера, пойдёшь со мной на свидание?</h2>

    <div>
        <button id="yes" onclick="showScreen(5)">Ага ❤️</button>
        <button id="no">Нет</button>
    </div>
</div>

<!-- Экран 5 -->
<div class="screen" id="screen5">
    <div style="font-size:90px;">🎉</div>

    <h1>Ура!!</h1>

    <p style="margin-bottom:25px;">
        Очень рад твоему решению ❤️
    </p>

    <h2>Приглашение на свидание</h2>

    <p><strong>19 августа, 12:00</strong></p>
    <p>📍 ТЦ «Европа»</p>

    <br>

    <p>Буду ждать тебя 😊</p>

    <br>

    <p><strong>Твой Артём ❤️</strong></p>
</div>

<!-- Окно с причинами -->
<div class="popup" id="popup">
    <div class="card">
        <p id="cardText"></p>
        <button onclick="closeCard()">Закрыть</button>
    </div>
</div>

<script>

const reasons = [
"Ты умеешь поднимать мне настроение даже тогда, когда я сам не понимаю, что меня беспокоит.",
"С тобой комфортно и молчать, и болтать часами обо всём подряд.",
"Мне нравится узнавать тебя всё больше и больше.",
"Мне нравится, что рядом с тобой можно быть собой и не пытаться казаться лучше, чем есть.",
"Даже самый обычный день становится лучше, если в нём есть ты."
];

function showScreen(num){
    document.querySelectorAll('.screen')
        .forEach(el => el.classList.remove('active'));

    document
        .getElementById('screen'+num)
        .classList.add('active');
}

function openCard(index){
    document.getElementById('cardText').innerText =
        reasons[index];

    document.getElementById('popup').style.display='flex';
}

function closeCard(){
    document.getElementById('popup').style.display='none';
}

const startDate = new Date("2026-03-09T00:00:00");

function updateTimer(){

    const now = new Date();
    const diff = now - startDate;

    const days = Math.floor(diff / (1000*60*60*24));
    const hours = Math.floor(diff/(1000*60*60)) % 24;
    const minutes = Math.floor(diff/(1000*60)) % 60;
    const seconds = Math.floor(diff/1000) % 60;

    document.getElementById("timer").innerHTML =
        `${days} дней<br>${hours} часов<br>${minutes} минут<br>${seconds} секунд`;
}

updateTimer();
setInterval(updateTimer,1000);

const noBtn = document.getElementById("no");

noBtn.addEventListener("mouseover", () => {

    const x = Math.random() * (window.innerWidth - 120);
    const y = Math.random() * (window.innerHeight - 60);

    noBtn.style.position = "absolute";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

function createHeart(){

    const heart = document.createElement("div");

    heart.classList.add("heart");
    heart.innerHTML = "❤️";

    heart.style.left = Math.random()*100 + "vw";
    heart.style.fontSize = (15 + Math.random()*20)+"px";

    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },5000);
}

setInterval(createHeart,500);

</script>

</body>
</html>
