<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi Página Web Completa</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
    }
    header {
      background-color: #333;
      padding: 10px 0;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 20px;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .flash-text {
      font-size: 24px;
      color: red;
      animation: flash 1s infinite alternate;
      text-align: center;
      margin: 20px 0;
    }
    @keyframes flash {
      from { opacity: 1; }
      to { opacity: 0; }
    }
    .content {
      padding: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }
    table, th, td {
      border: 1px solid black;
    }
    th, td {
      padding: 10px;
      text-align: center;
    }
    ul, ol {
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    <nav>
      <a href="#listas">Listas</a>
      <a href="#tabla">Tabla</a>
      <a href="#imagen">Imagen</a>
      <a href="https://www.google.com" target="_blank">Google</a>
    </nav>
  </header>

  <div class="content">
    <h1>Bienvenido a mi página web</h1>

    <div class="flash-text">¡Texto tipo flash animado!</div>

    <section id="listas">
      <h2>Listas</h2>
           <ol>
        <li>Marcela</li>
        <li>Monserrat</li>
        <li>Alejandro</li>
        <li>Jose Luis</li>
        <li>Graciela</li>
        <li>Nadia</li>
        <li>Carlota</li>
        <li>Pedro</li>
        <li>Dimitrio</li>
        <li>Monica</li>
      </ol>

       </section>

    <section id="tabla">
      <h2>Tabla de ejemplo</h2>
      <table>
        <tr>
          <th>Nombre</th>
          <th>Edad</th>
          <th>Ciudad</th>
        </tr>
        <tr>
          <td>Monserrat</td>
          <td>28</td>
          <td>Durango</td>
        </tr>
        <tr>
          <td>Pedro</td>
          <td>58</td>
          <td>Gómez Palacio</td>
        </tr>
        <tr>
          <td>Nadia</td>
          <td>19</td>
          <td>Lerdo</td>
        </tr>
        <tr>
          <td>Alejandro</td>
          <td>23</td>
          <td>Guadalajara</td>
        </tr>
        <tr>
          <td>Carlota</td>
          <td>39</td>
          <td>Lerdo</td>
        </tr>

      </table>
    </section>

    <section id="imagen">
      <h2>Imagen tipo GIF</h2>
      <video autoplay loop muted playsinline width="300">
<source src="abejita_gif.mp4" type="video/mp4">
    </section>

    <section>
      <h2>Hipervínculos</h2>
      <p>Visita nuestra <a href="https://es.wikipedia.org/wiki/HTML" target="_blank">página sobre HTML en Wikipedia</a>.</p>

<h2>Haz clic en esta imagen para ir a YouTube</h2>
  <a href="https://www.youtube.com" target="_blank">
    <img src="YouTube1.png" alt="YouTube1" width="150">
  </a>

    </section>
  </div>

</body>
</html>