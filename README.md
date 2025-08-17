<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Catálogo de Filmes</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>🎬 Meus Filmes Favoritos</h1>

  <div class="videos">
    <div class="video">
      <iframe width="300" height="169" src="https://www.youtube.com/embed/6ZfuNTqbHE8" 
        title="Vingadores Guerra Infinita" frameborder="0" allowfullscreen></iframe>
      <p>Vingadores: Guerra Infinita</p>
    </div>

    <div class="video">
      <iframe width="300" height="169" src="https://www.youtube.com/embed/EXeTwQWrcwY" 
        title="Batman Cavaleiro das Trevas" frameborder="0" allowfullscreen></iframe>
      <p>Batman: O Cavaleiro das Trevas</p>
    </div>

    <div class="video">
      <iframe width="300" height="169" src="https://www.youtube.com/embed/8ugaeA-nMTc" 
        title="Interestelar" frameborder="0" allowfullscreen></iframe>
      <p>Interestelar</p>
    </div>
  </div>
</body>
</html>body {
  background-color: #000;
  color: #fff;
  font-family: Arial, sans-serif;
  text-align: center;
  margin: 0;
  padding: 20px;
}

h1 {
  color: #e50914;
}

.videos {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}

.video {
  background-color: #111;
  padding: 10px;
  border-radius: 8px;
  width: 320px;
}

.video p {
  margin-top: 10px;
  font-size: 16px;
  color: #ccc;
}# recomenda-filme
