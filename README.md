# KurwaLabs.github.io <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KurwaLabs</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #050505;
  color: white;
  scroll-behavior: smooth;
}

/* NAVBAR */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  position: sticky;
  top: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255,255,255,0.1);
  z-index: 1000;
}

.logo {
  font-weight: bold;
  font-size: 18px;
  color: #00ffcc;
}

.links a {
  margin-left: 20px;
  text-decoration: none;
  color: white;
  opacity: 0.8;
}

.links a:hover {
  opacity: 1;
}

.cta {
  background: linear-gradient(90deg,#00f5ff,#00ff85);
  color: black !important;
  padding: 8px 14px;
  border-radius: 8px;
  font-weight: bold;
}

/* HERO */
.container {
  max-width: 1100px;
  margin: auto;
  padding: 60px 20px;
  text-align: center;
}

h1 {
  font-size: 64px;
  line-height: 1.1;
}

.gradient {
  background: linear-gradient(90deg,#00f5ff,#00ff85);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle {
  opacity: 0.7;
  margin: 20px 0 30px;
}

.btn {
  display: inline-block;
  padding: 16px 32px;
  margin: 10px;
  border-radius: 12px;
  text-decoration: none;
  background: linear-gradient(90deg,#00f5ff,#00ff85);
  color: black;
  font-weight: bold;
}

.btn:hover {
  transform: scale(1.05);
}

/* SECTIONS */
.section {
  margin-top: 100px;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.card {
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(10px);
  padding: 30px;
  margin: 10px;
  border-radius: 15px;
  width: 280px;
}

.highlight {
  border: 2px solid #00ffcc;
}

.price {
  font-size: 32px;
  margin: 10px 0;
}

.limit {
  margin-top: 20px;
  color: #00ffcc;
}

footer {
  margin-top: 100px;
  opacity: 0.5;
  text-align: center;
  padding-bottom: 40px;
}
</style>
</head>

<body>

<!-- NAVBAR -->
<nav class="navbar">
  <div class="logo">KurwaLabs</div>
  <div class="links">
    <a href="#services">Services</a>
    <a href="#pricing">Pricing</a>
    <a href="#how">How it works</a>
    <a href="https://t.me/KurwaLabs" class="cta">Contact</a>
  </div>
</nav>

<!-- HERO -->
<div class="container">
  <h1>We turn <span class="gradient">attention</span><br>into <span class="gradient">growth</span></h1>

  <p class="subtitle">
    KurwaLabs builds viral memes, content & narratives for crypto projects.
  </p>

  <a href="https://t.me/KurwaLabs" class="btn">Start a Project</a>
  <a href="https://x.com" class="btn">See Our Work</a>

  <div class="limit">Only 3 client slots available this week</div>
</div>

<!-- SERVICES -->
<div class="section container" id="services">
  <h2>What You Get</h2>

  <div class="cards">
    <div class="card">
      <h3>🔥 Viral Memes</h3>
      <p>Content designed to spread across X & Telegram.</p>
    </div>

    <div class="card">
      <h3>📈 Growth Strategy</h3>
      <p>Clear direction on what to post & how to grow.</p>
    </div>

    <div class="card">
      <h3>🎯 Narrative Building</h3>
      <p>We shape how your project is perceived online.</p>
    </div>
  </div>
</div>

<!-- PRICING -->
<div class="section container" id="pricing">
  <h2>Pricing</h2>

  <div class="cards">

    <div class="card">
      <h3>Starter</h3>
      <div class="price">0.05 SOL</div>
      <p>2 memes</p>
      <p>1 X post</p>
      <p>Basic tone match</p>
    </div>

    <div class="card highlight">
      <h3>Growth</h3>
      <div class="price">0.15 SOL</div>
      <p>5 memes</p>
      <p>3 X posts</p>
      <p>Content strategy</p>
      <p>Engagement focus</p>
    </div>

    <div class="card">
      <h3>Scale</h3>
      <div class="price">0.3 SOL</div>
      <p>10 memes</p>
      <p>5 X posts</p>
      <p>Full narrative</p>
      <p>Growth direction</p>
    </div>

  </div>
</div>

<!-- HOW -->
<div class="section container" id="how">
  <h2>How It Works</h2>
  <p>1. You contact us on Telegram</p>
  <p>2. We understand your project</p>
  <p>3. We deliver content ready to post</p>
  <p>4. You grow your presence</p>
</div>

<!-- CTA -->
<div class="section container">
  <h2>Ready to grow?</h2>
  <a href="https://t.me/KurwaLabs" class="btn">Message on Telegram</a>
</div>

<!-- FOOTER -->
<footer>
  © 2026 KurwaLabs — Growth & content for crypto projects
</footer>

</body>
</html>
