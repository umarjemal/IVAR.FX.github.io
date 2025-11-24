<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UMER Copy Trading</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <nav>
        <a href="index.html">Home</a>
        <a href="socials.html">Socials</a>
        <a href="about.html">About</a>
    </nav>
</header>

<h1>UMER Copy Trading</h1>

<a class="button" href="https://social-trading.club/strategy/227986328/a/ibj1hygk1q?sharer=trader" target="_blank">
    Copy My Trades on Exness
</a>

<div class="stats-box">
    <div class="stat">
        <p>Followers</p>
        <p class="stat-value" id="followers">0</p>
    </div>
    <div class="stat">
        <p>Total Trades</p>
        <p class="stat-value" id="trades">0</p>
    </div>
    <div class="stat">
        <p>Profit (USD)</p>
        <p class="stat-value" id="profit">0</p>
    </div>
</div>

<a class="telegram-button" href="https://t.me/AK4G8301U" target="_blank">
    Join My Telegram Channel
</a>

<script>
    let followers = 120;
    let trades = 340;
    let profit = 5600;

    function animateStat(id, value, duration=2000) {
        const element = document.getElementById(id);
        let start = 0;
        let increment = value / (duration / 50);
        let interval = setInterval(() => {
            start += increment;
            if (start >= value) {
                start = value;
                clearInterval(interval);
            }
            element.innerText = Math.floor(start);
        }, 50);
    }

    animateStat('followers', followers);
    animateStat('trades', trades);
    animateStat('profit', profit);
</script>

</body>
</html>
