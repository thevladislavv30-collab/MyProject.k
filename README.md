
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Random Site</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: linear-gradient(135deg, #667eea, #764ba2);
        font-family: Arial, sans-serif;
        color: white;
    }

    .box {
        text-align: center;
        background: rgba(255,255,255,0.15);
        padding: 40px;
        border-radius: 20px;
        width: 300px;
        backdrop-filter: blur(10px);
    }

    h1 {
        font-size: 30px;
    }

    #fact {
        font-size: 20px;
        min-height: 60px;
    }

    button {
        background: white;
        color: #764ba2;
        border: none;
        padding: 12px 25px;
        border-radius: 10px;
        font-size: 16px;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        transform: scale(1.1);
        background: #eee;
    }
</style>
</head>
<body>

<div class="box">
    <h1>🎲 Random Site</h1>
    <p id="fact">Нажми кнопку!</p>
    <button onclick="randomFact()">Генерировать</button>
</div>

<script>
const facts = [
    "🐱 Коты спят большую часть жизни",
    "🌍 Земля не идеально круглая",
    "🍕 Пицца — это искусство",
    "🚀 Космос невероятно огромный",
    "🐧 Пингвины умеют плавать",
    "💻 Ты сейчас смотришь на сайт!",
    "🔥 JavaScript — магия",
    "🌙 На Луне есть следы астронавтов"
];

function randomFact() {
    const random = Math.floor(Math.random() * facts.length);
    document.getElementById("fact").textContent = facts[random];
}
</script>

</body>
</html>
