<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Rose Day, Zeel 🌹</title>

  <!-- Elegant calligraphic font -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@1,600&family=Great+Vibes&display=swap" rel="stylesheet">

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Georgia, serif;
      background: radial-gradient(circle at top, #3a0a1f, #12030a 70%);
      color: #fff;
      overflow: hidden;
    }

    /* ---------- FIRST PAGE ---------- */
    .container {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 26px;
      position: relative;
      z-index: 2;
    }

    h1 {
      font-size: 3.2rem; /* increased slightly */
      margin-bottom: 12px;
    }

    h1 span { color: #ff4d6d; }

    .subtitle {
      font-size: 1.2rem;
      opacity: 0.9;
      margin-bottom: 28px;
    }

    .card {
      background: rgba(255,255,255,0.08);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      padding: 28px;
      max-width: 560px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.4);
    }

    .message {
      font-size: 1.15rem; /* slightly bigger */
      line-height: 1.75;
    }

    .btn {
      margin-top: 28px;
      padding: 13px 24px;
      border-radius: 30px;
      border: none;
      background: linear-gradient(135deg, #ff4d6d, #ff758f);
      color: #fff;
      font-size: 1.05rem;
      cursor: pointer;
      box-shadow: 0 10px 25px rgba(255,77,109,0.4);
    }

    /* ---------- ROSE SHOWER (BIGGER + BOTH PAGES) ---------- */
.rose {
  position: fixed;
  top: -60px;
  font-size: 34px;
  animation: fall linear infinite;
  pointer-events: none;
  z-index: 5;        /* 👈 IMPORTANT */
  opacity: 0.8;
}

    @keyframes fall {
      to {
        transform: translateY(120vh) rotate(360deg);
        opacity: 0.15;
      }
    }

    /* ---------- SECOND PAGE ---------- */
    .fullscreen {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #2a0715, #000);
      z-index: 999;
      flex-direction: column;
      padding: 30px;
      overflow: hidden;
    }

    .fullscreen img {
      width: min(520px, 88vw); /* bigger kitten */
      border-radius: 26px;
      box-shadow: 0 22px 55px rgba(0,0,0,0.65);
      margin-bottom: 34px;
      z-index: 10;
    }

    .secret-text {
      font-family: 'Great Vibes', cursive; /* more elegant */
      font-size: 2.6rem; /* bigger + graceful */
      color: #ffd6e0;
      text-align: center;
      opacity: 0;
      animation: softBounce 1.8s ease forwards;
      animation-delay: 0.8s;
      line-height: 1.4;
      z-index: 10;
      text-shadow: 0 4px 18px rgba(255,182,193,0.4);
    }

    @keyframes softBounce {
      0% { transform: translateY(90px); opacity: 0; }
      60% { transform: translateY(-12px); opacity: 1; }
      80% { transform: translateY(6px); }
      100% { transform: translateY(0); opacity: 1; }
    }

    @media (max-width:480px) {
      h1 { font-size: 2.4rem; }
      .message { font-size: 1.05rem; }
      .secret-text { font-size: 1.9rem; }
      .fullscreen img { width: 90vw; }
    }
  </style>
</head>

<body>

  <!-- FIRST PAGE -->
  <div class="container" id="page1">
    <h1>Happy <span>Rose Day</span>, Zeel 🌹</h1>

    <div class="subtitle">A small corner of the internet, made just for you</div>

    <div class="card">
      <div class="message">
        Zeel,<br><br>
        If love had a color, it would blush when it saw you.
        Today I give you a rose — not because it’s tradition,
        but because even roses try to learn how to be soft,
        strong, and breathtaking… like you.<br><br>

        Every petal is a reason I admire you.
        Every thorn is a promise that I’ll protect what we have.
        And even when this rose fades,
        what I feel for you never will.<br><br>

        This page exists for one reason only — <b>you</b>.
      </div>
    </div>

    <button class="btn" onclick="goNext()">Tap for a secret 🌹</button>
  </div>

  <!-- SECOND PAGE -->
  <div class="fullscreen" id="page2">
    <img src="kitten-rose.jpg" alt="Kitten giving rose">
    <div class="secret-text">
      I asked this kitten to give you a rose…<br>
      it refused — so I came instead ❤️
    </div>
  </div>


<script>
  // Roses for first page
  function createRoseBody() {
    const rose = document.createElement('div');
    rose.className = 'rose';
    rose.innerText = '🌹';
    rose.style.left = Math.random() * 100 + 'vw';
    rose.style.animationDuration = 4 + Math.random() * 5 + 's';
    document.body.appendChild(rose);
    setTimeout(() => rose.remove(), 12000);
  }

  let bodyRoseInterval = setInterval(createRoseBody, 450);

  // Roses for second page
  function createRosePage2() {
    const rose = document.createElement('div');
    rose.className = 'rose';
    rose.innerText = '🌹';
    rose.style.left = Math.random() * 100 + 'vw';
    rose.style.animationDuration = 4 + Math.random() * 5 + 's';
    document.getElementById('page2').appendChild(rose);
    setTimeout(() => rose.remove(), 12000);
  }

  let page2RoseInterval;

  function goNext() {
    // Switch pages
    document.getElementById('page1').style.display = 'none';
    document.getElementById('page2').style.display = 'flex';

    // Stop page 1 roses
    clearInterval(bodyRoseInterval);

    // Start page 2 roses
    page2RoseInterval = setInterval(createRosePage2, 450);


  const music = document.getElementById('bgm');
  music.volume = 0.5;
  music.play();
  }
</script>

<audio id="bgm" src="bgm.mp3" loop></audio>

</body>
</html>
