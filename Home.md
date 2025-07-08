<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ADETAM | Asociación Deportiva Estudiantil de Tamaulipas</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: #0d0d0d;
      color: white;
    }
    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 40px;
      background: #000;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: 500;
      position: relative;
    }
    nav a:hover, nav a.active {
      color: #FFD700;
    }
    nav a.active::after {
      content: '';
      position: absolute;
      width: 100%;
      height: 2px;
      background: #FFD700;
      bottom: -4px;
      left: 0;
    }
    .hero {
      text-align: center;
      padding: 60px 20px;
    }
    .hero img {
      max-width: 150px;
      margin-bottom: 20px;
    }
    .hero h1 {
      font-size: 28px;
      margin-bottom: 10px;
    }
    .hero p {
      color: #ccc;
      margin-bottom: 30px;
    }
    .buttons {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }
    .btn-yellow {
      background: #f1b708;
      border: none;
      color: black;
      padding: 12px 24px;
      font-weight: bold;
      cursor: pointer;
    }
    .btn-outline {
      border: 1px solid white;
      background: transparent;
      color: white;
      padding: 12px 24px;
      font-weight: bold;
      cursor: pointer;
    }
    @media (max-width: 600px) {
      nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
      }
      nav a {
        margin: 10px;
      }
    }
  </style>
</head>
<body>

<header>
  <img src="logo.png" alt="Logo ADETAM" width="60" />
  <nav>
    <a href="#" class="active">Inicio</a>
    <a href="#">Quiénes Somos</a>
    <a href="#">Convocatorias</a>
    <a href="#">Ligas</a>
    <a href="#">Resultados</a>
    <a href="#">Noticias</a>
    <a href="#">Galería</a>
    <a href="#">Contacto</a>
  </nav>
</header>

<section class="hero">
  <img src="logo.png" alt="Logo ADETAM" />
  <h1>Asociación Deportiva Estudiantil de Tamaulipas</h1>
  <p>Fomentando el talento y la disciplina a través del baloncesto escolar.</p>
  <div class="buttons">
    <button class="btn-yellow">Ver Convocatorias</button>
    <button class="btn-outline">Nuestra Liga</button>
  </div>
</section>

</body>
</html>
