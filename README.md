<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>💘 Walentynka?</title>
<style>
    body {
        height: 100vh;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        font-family: Arial, sans-serif;
        overflow: hidden;
        text-align: center;
    }

    h1 {
        font-size: 2.5em;
        color: #b30059;
    }

    button {
        font-size: 1.2em;
        padding: 15px 30px;
        border: none;
        border-radius: 30px;
        cursor: pointer;
        margin: 15px;
    }

    #yes {
        background-color: #ff3366;
        color: white;
    }

    #no {
        background-color: #999;
        color: white;
        position: absolute;
    }
</style>
</head>
<body>

<h1>Czy zostaniesz moją Walentynką? 💖</h1>

<button id="yes" onclick="yesClick()">TAK 💘</button>
<button id="no" onmouseover="moveNo()">NIE 😅</button>

<script>
function moveNo() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    const no = document.getElementById("no");
    no.style.left = x + "px";
    no.style.top = y + "px";
}

function yesClick() {
    document.body.innerHTML = `
        <h1>💖 Wiedziałem!!! 💖</h1>
        <h2>Najlepsza Walentynka na świecie 😍</h2>
        <p>Do zobaczenia 14 lutego 💐</p>
    `;
}
</script>

</body>
</html>
