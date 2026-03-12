<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Brawl Stars - Brawler Card</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bungee&family=Bungee+Shade&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at 30% 20%, #1a0033 0%, #000411 70%);
      font-family: 'Bungee', cursive;
      color: white;
      overflow-x: hidden;
    }

    .container {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: url('https://images.alphacoders.com/135/1352650.png') center/cover no-repeat;
      background-attachment: fixed;
      position: relative;
    }

    .container::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, rgba(0,0,0,0.4) 0%, rgba(10,0,40,0.7) 100%);
      pointer-events: none;
    }

    h1 {
      font-family: 'Bungee Shade', cursive;
      font-size: clamp(3.5rem, 9vw, 9rem);
      color: #ffdd00;
      text-shadow: 
        0 0 10px #ff00aa,
        0 0 30px #ff00aa,
        -4px -4px 0 #000,
         4px -4px 0 #000,
        -4px  4px 0 #000,
         4px  4px 0 #000;
      margin: 20px 0 40px;
      z-index: 2;
      animation: glow 2s ease-in-out infinite alternate;
    }

    .card {
      width: 320px;
      height: 480px;
      background: linear-gradient(135deg, #2a004d, #0d001a);
      border-radius: 24px;
      overflow: hidden;
      position: relative;
      box-shadow: 
        0 20px 40px rgba(0,0,0,0.8),
        inset 0 0 60px rgba(255, 100, 200, 0.15);
      border: 5px solid #ff00cc;
      border-top-color: #ffdd00;
      border-left-color: #ffdd00;
      transition: all 0.4s ease;
      cursor: pointer;
      transform: perspective(1000px) rotateY(8deg) rotateX(5deg);
    }

    .card:hover {
      transform: perspective(1000px) rotateY(0deg) rotateX(0deg) scale(1.08);
      box-shadow: 
        0 30px 70px rgba(255,0,200,0.4),
        0 0 80px rgba(255,220,0,0.3);
    }

    .brawler-img {
      width: 100%;
      height: 58%;
      object-fit: cover;
      image-rendering: crisp-edges;
      border-bottom: 6px solid #ffdd00;
    }

    .info {
      padding: 20px;
      text-align: center;
      position: relative;
    }

    .name {
      font-size: 2.6rem;
      color: #ffdd00;
      text-shadow: 3px 3px 0 #ff0088, -2px -2px 0 #000;
      margin-bottom: 8px;
      line-height: 0.9;
    }

    .rarity {
      font-size: 1.4rem;
      color: #ff00ff;
      text-shadow: 2px 2px 4px #000;
      margin-bottom: 12px;
    }

    .trophies {
      font-size: 1.8rem;
      color: #00ffea;
      margin: 16px 0;
      text-shadow: 0 0 10px #00ffea;
    }

    .power-level {
      font-size: 2.2rem;
      font-weight: bold;
      color: #ffd700;
      text-shadow: 0 0 15px #ffaa00;
      margin: 20px 0 10px;
    }

    .glow-btn {
      padding: 14px 40px;
      font-size: 1.3rem;
      font-family: 'Bungee', cursive;
      background: linear-gradient(45deg, #ff0066, #ffaa00);
      color: white;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(255,0,100,0.5);
      transition: all 0.3s;
      margin-top: 20px;
    }

    .glow-btn:hover {
      transform: translateY(-4px) scale(1.08);
      box-shadow: 0 15px 30px rgba(255,80,180,0.7);
    }

    @keyframes glow {
      from { text-shadow: 0 0 10px #ff00aa, 0 0 30px #ff00aa; }
      to   { text-shadow: 0 0 20px #ff00aa, 0 0 60px #ff00aa, 0 0 100px #ff0088; }
    }

    @media (max-width: 500px) {
      .card { width: 90%; height: auto; aspect-ratio: 2 / 3; }
      h1 { font-size: 4.5rem; }
    }
  </style>
</head>
<body>

<div class="container">
  <h1>BRAWL STARS</h1>

  <div class="card" id="brawlerCard">
    <img 
      class="brawler-img" 
      src="https://cdn.brawlify.com/brawlers/borders/16000000.png" 
      alt="Brawler"
      id="brawlerImage"
    >
    
    <div class="info">
      <div class="name" id="brawlerName">SPIKE</div>
      <div class="rarity">LENDÁRIO</div>
      <div class="trophies">Troféus: <span id="trophies">1250</span></div>
      
      <div class="power-level">Power <span id="power">11</span></div>
      
      <button class="glow-btn" onclick="changeBrawler()">Trocar Brawler</button>
    </div>
  </div>
</div>

<script>
  const brawlers = [
    { name: "SPIKE", img: "https://cdn.brawlify.com/brawlers/borders/16000000.png", rarity: "LENDÁRIO", color: "#ffdd00" },
    { name: "CROW",   img: "https://cdn.brawlify.com/brawlers/borders/16000001.png", rarity: "LENDÁRIO", color: "#00ffea" },
    { name: "LEON",   img: "https://cdn.brawlify.com/brawlers/borders/16000025.png", rarity: "LENDÁRIO", color: "#b300ff" },
    { name: "MORTIS", img: "https://cdn.brawlify.com/brawlers/borders/16000003.png", rarity: "MÍTICO",   color: "#aa00ff" },
    { name: "SHELly", img: "https://cdn.brawlify.com/brawlers/borders/16000008.png", rarity: "RARO",     color: "#00ccff" },
  ];

  let current = 0;

  function changeBrawler() {
    current = (current + 1) % brawlers.length;
    const b = brawlers[current];

    document.getElementById("brawlerName").textContent = b.name;
    document.getElementById("brawlerImage").src = b.img;
    document.querySelector(".rarity").textContent = b.rarity;
    document.querySelector(".rarity").style.color = b.color;
    
    // troféus e power aleatórios só pra dar movimento
    document.getElementById("trophies").textContent = Math.floor(Math.random() * 800 + 600);
    document.getElementById("power").textContent = Math.floor(Math.random() * 4 + 9);
  }

  // inicia com animação
  setTimeout(() => {
    document.querySelector(".card").style.transform = "perspective(1000px) rotateY(0deg) rotateX(0deg)";
  }, 300);
</script>

</body>
</html>
