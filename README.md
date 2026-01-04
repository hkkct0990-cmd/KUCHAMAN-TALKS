<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kuchaman Talks</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: 'Segoe UI', sans-serif;
    }

    body {
        min-height: 100vh;
        color: #ffffff;
        overflow-x: hidden;
    }

    /* Background Image with Blur */
    body::before {
        content: "";
        position: fixed;
        inset: 0;
        background: url("https://scontent.fixc1-1.fna.fbcdn.net/") center/cover no-repeat;
        filter: blur(8px);
        transform: scale(1.1);
        z-index: -2;
    }

    /* Dark Overlay */
    body::after {
        content: "";
        position: fixed;
        inset: 0;
        background: rgba(10, 30, 55, 0.75);
        z-index: -1;
    }

    /* Coming Soon Overlay */
    .coming-soon {
        position: fixed;
        inset: 0;
        background: linear-gradient(135deg, #0f2a44, #1c4e80);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 1000;
    }

    .coming-box {
        background: rgba(255,255,255,0.12);
        padding: 40px;
        border-radius: 20px;
        text-align: center;
        position: relative;
        max-width: 400px;
        backdrop-filter: blur(10px);
    }

    .coming-box h1 {
        color: #ff8c32;
        font-size: 2.5rem;
        margin-bottom: 10px;
    }

    .coming-box p {
        opacity: 0.9;
        font-size: 1.1rem;
    }

    .close-btn {
        position: absolute;
        top: 12px;
        right: 15px;
        font-size: 20px;
        cursor: pointer;
        color: #ffcc70;
    }

    /* Main Content */
    .container {
        max-width: 1100px;
        margin: auto;
        padding: 60px 20px;
        display: none;
        text-align: center;
    }

    /* Text Logo */
    .logo-text {
        font-size: 3.2rem;
        font-weight: bold;
        letter-spacing: 3px;
        color: #ff8c32;
        margin-bottom: 10px;
    }

    .tagline {
        font-size: 1.2rem;
        margin-bottom: 40px;
        opacity: 0.9;
    }

    .stats {
        display: flex;
        justify-content: center;
        gap: 30px;
        flex-wrap: wrap;
        margin-bottom: 40px;
    }

    .stat {
        background: rgba(255,255,255,0.12);
        padding: 20px 30px;
        border-radius: 14px;
        min-width: 140px;
    }

    .stat h2 {
        color: #ffcc70;
        font-size: 2rem;
    }

    .card {
        background: rgba(255,255,255,0.12);
        padding: 30px;
        border-radius: 18px;
        margin-bottom: 25px;
        text-align: left;
    }

    .card h3 {
        color: #ffcc70;
        margin-bottom: 10px;
    }

    .cta a {
        display: inline-block;
        margin: 10px;
        padding: 14px 30px;
        border-radius: 30px;
        background: #ff8c32;
        color: #0f2a44;
        font-weight: bold;
        text-decoration: none;
        transition: 0.3s;
    }

    .cta a:hover {
        transform: translateY(-4px);
        box-shadow: 0 10px 20px rgba(0,0,0,0.4);
    }

    footer {
        margin-top: 40px;
        padding: 15px;
        background: rgba(0,0,0,0.35);
        font-size: 0.85rem;
    }

    @media (max-width: 600px) {
        .logo-text {
            font-size: 2.3rem;
        }
    }
</style>
</head>

<body>

<!-- COMING SOON -->
<div class="coming-soon" id="comingSoon">
    <div class="coming-box">
        <div class="close-btn" onclick="closeComing()">✖</div>
        <h1>Coming Soon</h1>
        <p>Kuchaman City ki har update<br>ek hi jagah ✨</p>
    </div>
</div>

<!-- MAIN CONTENT -->
<div class="container" id="mainContent">

    <div class="logo-text">KUCHAMAN TALKS</div>
    <p class="tagline">Let’s Explore the Kuchaman City</p>

    <div class="stats">
        <div class="stat"><h2>257</h2><p>Posts</p></div>
        <div class="stat"><h2>20.4K</h2><p>Followers</p></div>
        <div class="stat"><h2>Daily</h2><p>Reels</p></div>
    </div>

    <div class="card">
        <h3>About Us</h3>
        <p>
            Kuchaman Talks is a digital platform sharing local news,
            places, food, tourism and daily updates of Kuchaman City.
        </p>
    </div>

    <div class="card">
        <h3>Content We Share</h3>
        <ul>
            <li>📰 News & Updates</li>
            <li>📍 Places & City Life</li>
            <li>🍲 Food & Culture</li>
            <li>🏰 Tourism</li>
        </ul>
    </div>

    <div class="card">
        <h3>Contact for Promotion</h3>
        <p>Email: <strong>kuchamantalks@gmail.com</strong></p>
        <p>YouTube: <strong>@KUCHAMANTALKS</strong></p>
    </div>

    <div class="cta">
        <a href="https://www.instagram.com/kuchamantalks" target="_blank">Follow on Instagram</a>
        <a href="https://www.youtube.com/@KUCHAMANTALKS" target="_blank">Subscribe on YouTube</a>
    </div>

</div>

<footer>
    © 2026 Kuchaman Talks
</footer>

<script>
    function closeComing() {
        document.getElementById("comingSoon").style.display = "none";
        document.getElementById("mainContent").style.display = "block";
    }
</script>

</body>
</html>
