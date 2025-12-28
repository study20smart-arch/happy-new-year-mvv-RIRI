<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Bonne année, [NOM] 🎉</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main class="wrap">
    <div class="card">
      <h1>Bonne année, <span id="crush-name">[NOM]</span> !</h1>
      <p class="lead">Une petite surprise pour toi — que 2026 t'apporte joie, rires et beaucoup de beaux moments 💫</p>
      <button id="revealBtn" class="btn">Voir la surprise</button>

      <div id="surprise" class="surprise hidden">
        <p class="big">Tu es géniale ✨</p>
        <p class="note">— De la part de quelqu'un qui t'apprécie beaucoup</p>
      </div>
    </div>
  </main>

  <div id="confetti-wrap" aria-hidden="true"></div>

  <script src="script.js"></script>
</body>
</html>
