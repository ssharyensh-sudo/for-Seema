[index.html](https://github.com/user-attachments/files/25135919/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Seema ❤️</title>

<style>
    body {
        margin: 0;
        height: 100vh;
        overflow: hidden;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #ff758c, #ff7eb3);
        display: flex;
        justify-content: center;
        align-items: center;
    }

    .container {
        background: rgba(255, 255, 255, 0.92);
        padding: 25px;
        width: 90%;
        max-width: 350px;
        border-radius: 25px;
        text-align: center;
        box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        z-index: 2;
    }

    h1 {
        color: #e91e63;
        font-size: 22px;
    }

    /* OUR PHOTO */
    .photo {
        width: 100%;
        height: 260px;
        object-fit: cover;
        border-radius: 18px;
        margin: 15px 0;
        box-shadow: 0 8px 20px rgba(0,0,0,0.2);
    }

    .buttons {
        position: relative;
        height: 120px;
        margin-top: 20px;
    }

    button {
        padding: 12px 28px;
        font-size: 18px;
        border: none;
        border-radius: 30px;
        cursor: pointer;
    }

    #yes {
        background-color: #e91e63;
        color: white;
    }

    #no {
        background-color: #9e9e9e;
        color: white;
        position: absolute;
        left: 120px;
        top: 60px;
    }

    .message {
        display: none;
        margin-top: 20px;
        font-size: 20px;
        color: #e91e63;
    }

    /* Floating hearts */
    .heart {
        position: absolute;
        bottom: -20px;
        color: rgba(255,255,255,0.8);
        font-size: 20px;
        animation: floatUp 6s linear infinite;
    }

    @keyframes floatUp {
        0% { transform: translateY(0); opacity: 1; }
        100% { transform: translateY(-110vh); opacity: 0; }
    }
</style>
</head>

<body>

<!-- Romantic music -->
<audio autoplay loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<div class="container">
    <h1>Seema Kumari 💖  
    Will you be my girlfriend forever? 🥰</h1>

    <!-- YOUR PHOTO HERE -->
    <img class="photo" src="C:\Users\SHERYANSH SWAPNIL\OneDrive\Pictures\WhatsApp Image 2026-02-06 at 23.57.57.jpeg" alt="Our Photo">![our-photo](https://github.com/user-attachments/assets/03ca471d-4790-4ee5-aaaa-12ad315c88f3)


    <div class="buttons">
        <button id="yes" onclick="sayYes()">Yes 💕</button>
        <button id="no" onmouseover="moveNo()" ontouchstart="moveNo()">No 🙈</button>
    </div>

    <div class="message" id="message">
        Yayyyy!! 🥹💖  
        I promise to love you forever, Seema ❤️  
        💍🌹💞
    </div>
</div>

<script>
    function moveNo() {
        const noBtn = document.getElementById("no");
        const container = document.querySelector(".buttons");

        const maxX = container.offsetWidth - noBtn.offsetWidth;
        const maxY = container.offsetHeight - noBtn.offsetHeight;

        noBtn.style.left = Math.random() * maxX + "px";
        noBtn.style.top = Math.random() * maxY + "px";
    }

    function sayYes() {
        document.getElementById("message").style.display = "block";
    }

    function createHeart() {
        const heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.fontSize = (Math.random() * 20 + 15) + "px";
        heart.style.animationDuration = (Math.random() * 3 + 4) + "s";
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 7000);
    }

    setInterval(createHeart, 400);
</script>

</body>
</html>
