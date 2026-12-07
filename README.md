
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BTS | THE LEGACY</title>

<style>
:root {
  --black:#080808;
  --red:#ff1238;
  --white:#ffffff;
  --gray:#b7b7b7;
  --panel:#151515;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
}

body {
  font-family:Arial,Helvetica,sans-serif;
  background:var(--black);
  color:var(--white);
  line-height:1.6;
}

a {
  text-decoration:none;
  color:inherit;
}

.container {
  width:90%;
  max-width:1200px;
  margin:auto;
}

/* NAVEGACIÓN */

header {
  background:rgba(8,8,8,.96);
  border-bottom:1px solid #333;
  position:sticky;
  top:0;
  z-index:100;
}

nav {
  min-height:75px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
}

.logo {
  font-size:30px;
  font-weight:900;
  letter-spacing:4px;
}

.logo span {
  color:var(--red);
}

.nav-links {
  display:flex;
  gap:22px;
  list-style:none;
}

.nav-links a {
  font-size:13px;
  font-weight:bold;
  transition:.3s;
}

.nav-links a:hover {
  color:var(--red);
}

.menu-btn {
  display:none;
  background:none;
  border:1px solid #555;
  color:white;
  padding:8px 12px;
  font-size:20px;
}

/* PORTADA */

.hero {
  min-height:650px;
  display:flex;
  align-items:center;
  background:
  linear-gradient(90deg,#000 5%,rgba(0,0,0,.75),rgba(0,0,0,.5)),
  linear-gradient(135deg,#400010,#080808 60%,#26000a);
  position:relative;
  overflow:hidden;
}

.hero:after {
  content:"BTS";
  position:absolute;
  right:-20px;
  bottom:-100px;
  font-size:300px;
  font-weight:1000;
  color:rgba(255,18,56,.08);
}

.hero-content {
  position:relative;
  z-index:2;
  max-width:750px;
  padding:90px 0;
}

.subtitle {
  color:var(--red);
  font-weight:bold;
  letter-spacing:5px;
}

.hero h1 {
  font-size:clamp(55px,10vw,110px);
  line-height:1;
  margin:20px 0;
}

.hero h1 span {
  color:var(--red);
}

.hero p {
  color:#ddd;
  font-size:18px;
  max-width:600px;
}

.btn {
  display:inline-block;
  background:var(--red);
  padding:14px 25px;
  margin-top:25px;
  font-weight:bold;
  transition:.3s;
}

.btn:hover {
  background:white;
  color:black;
  transform:translateY(-3px);
}

/* SECCIONES */

section {
  padding:90px 0;
}

.dark {
  background:#101010;
}

.section-title {
  margin-bottom:40px;
}

.section-title small {
  color:var(--red);
  letter-spacing:4px;
  font-weight:bold;
}

.section-title h2 {
  font-size:clamp(32px,5vw,55px);
  line-height:1.1;
  margin:12px 0;
}

.section-title h2 span {
  color:var(--red);
}

.section-title p {
  color:var(--gray);
  max-width:750px;
}

/* ESTADÍSTICAS */

.stats {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:15px;
  margin-top:-35px;
  position:relative;
  z-index:3;
}

.stat {
  background:var(--panel);
  padding:25px;
  border-top:3px solid var(--red);
}

.stat strong {
  display:block;
  font-size:32px;
  color:var(--red);
}

.stat small {
  color:var(--gray);
  text-transform:uppercase;
}

/* INTEGRANTES */

.members-grid {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
}

.member {
  background:var(--panel);
  border:1px solid #292929;
  transition:.3s;
  overflow:hidden;
}

.member:hover {
  transform:translateY(-8px);
  border-color:var(--red);
  box-shadow:0 0 25px rgba(255,18,56,.2);
}

.member-photo {
  height:300px;
  background:linear-gradient(135deg,#480013,#151515);
  overflow:hidden;
}

.member-photo img {
  width:100%;
  height:100%;
  object-fit:cover;
  transition:.4s;
}

.member:hover img {
  transform:scale(1.06);
}

.member-info {
  padding:20px;
}

.member-info h3 {
  font-size:23px;
}

.member-info p {
  color:var(--gray);
  font-size:14px;
}

.member-info span {
  display:inline-block;
  margin-top:10px;
  color:var(--red);
  font-size:11px;
  font-weight:bold;
  letter-spacing:2px;
}

/* HISTORIA */

.timeline {
  border-left:3px solid var(--red);
  padding-left:30px;
  margin-left:10px;
}

.event {
  position:relative;
  padding-bottom:35px;
}

.event:before {
  content:"";
  position:absolute;
  left:-39px;
  top:7px;
  width:15px;
  height:15px;
  background:var(--red);
  border-radius:50%;
  box-shadow:0 0 15px var(--red);
}

.event time {
  color:var(--red);
  font-weight:bold;
  font-size:20px;
}

.event h3 {
  font-size:21px;
  margin:5px 0;
}

.event p {
  color:var(--gray);
  max-width:800px;
}

/* IMPACTO MUNDIAL */

.impact-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.impact-card {
  background:linear-gradient(145deg,#202020,#101010);
  border:1px solid #333;
  padding:28px;
  min-height:210px;
  transition:.3s;
}

.impact-card:hover {
  border-color:var(--red);
  transform:translateY(-5px);
}

.number {
  font-size:35px;
  font-weight:900;
  color:var(--red);
}

.impact-card h3 {
  margin:10px 0;
}

.impact-card p {
  color:var(--gray);
  font-size:14px;
}

/* PAVED THE WAY */

.quote {
  background:#171717;
  border-left:5px solid var(--red);
  padding:25px;
  font-size:19px;
  font-weight:bold;
  margin:25px 0;
}

/* DISCOGRAFÍA */

.albums {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:18px;
}

.album {
  background:var(--panel);
  padding:20px;
  border:1px solid #333;
  transition:.3s;
}

.album:hover {
  border-color:var(--red);
}

.cover {
  aspect-ratio:1;
  background:linear-gradient(135deg,#650019,#111);
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:22px;
  font-weight:900;
  text-align:center;
  margin-bottom:15px;
  padding:10px;
}

.album p {
  color:var(--gray);
  font-size:14px;
}

/* FUENTES Y PIE */

.sources {
  color:var(--gray);
  font-size:14px;
}

.sources a {
  color:white;
  text-decoration:underline;
  text-decoration-color:var(--red);
}

footer {
  background:#050505;
  border-top:1px solid #333;
  padding:35px 0;
  text-align:center;
  color:var(--gray);
}

/* RESPONSIVE */

@media(max-width:900px) {
  .members-grid,.albums {
    grid-template-columns:repeat(2,1fr);
  }

  .impact-grid {
    grid-template-columns:repeat(2,1fr);
  }

  .stats {
    grid-template-columns:repeat(2,1fr);
  }
}

@media(max-width:650px) {
  nav {
    padding:12px 0;
  }

  .menu-btn {
    display:block;
  }

  .nav-links {
    display:none;
    position:absolute;
    top:65px;
    left:0;
    width:100%;
    padding:25px;
    background:#090909;
    flex-direction:column;
  }

  .nav-links.open {
    display:flex;
  }

  .impact-grid {
    grid-template-columns:1fr;
  }

  .hero {
    min-height:550px;
  }

  .hero p {
    font-size:16px;
  }

  section {
    padding:65px 0;
  }

  .member-photo {
    height:230px;
  }
}

@media(max-width:390px) {
  .members-grid,.albums {
    grid-template-columns:1fr;
  }

  .member-photo {
    height:300px;
  }
}
</style>
</head>

<body>

<header>
  <nav class="container">
    <a href="#inicio" class="logo">BTS<span>.</span></a>

    <button class="menu-btn" id="menuBtn">☰</button>

    <ul class="nav-links" id="navLinks">
      <li><a href="#integrantes">INTEGRANTES</a></li>
      <li><a href="#historia">HISTORIA</a></li>
      <li><a href="#impacto">IMPACTO MUNDIAL</a></li>
      <li><a href="#paved">PAVED THE WAY</a></li>
      <li><a href="#musica">MÚSICA</a></li>
    </ul>
  </nav>
</header>

<main>

<!-- PORTADA -->

<section class="hero" id="inicio">
  <div class="container hero-content">
    <div class="subtitle">BEYOND THE SCENE · SINCE 2013</div>

    <h1>THE <span>BTS</span><br>LEGACY.</h1>

    <p>
      Siete artistas, una historia que cruzó fronteras.
      Conoce la trayectoria de BTS, sus logros,
      su música y su impacto en el mundo.
    </p>

    <a href="#historia" class="btn">DESCUBRIR SU HISTORIA</a>
  </div>
</section>

<!-- ESTADÍSTICAS -->

<div class="container stats">
  <div class="stat">
    <strong>7</strong>
    <small>Integrantes</small>
  </div>

  <div class="stat">
    <strong>2013</strong>
    <small>Año de debut</small>
  </div>

  <div class="stat">
    <strong>GLOBAL</strong>
    <small>Alcance internacional</small>
  </div>

  <div class="stat">
    <strong>ARMY</strong>
    <small>Fandom mundial</small>
  </div>
</div>

<!-- INTEGRANTES -->

<section class="dark" id="integrantes">
  <div class="container">

    <div class="section-title">
      <small>THE SEVEN</small>
      <h2>SIETE IDENTIDADES.<br><span>UNA SOLA HISTORIA.</span></h2>
      <p>Conoce a los siete integrantes de BTS.</p>
    </div>

    <div class="members-grid">

      <article class="member">
        <div class="member-photo">
          <img src="images/rm.jpg" alt="RM">
        </div>
        <div class="member-info">
          <h3>RM</h3>
          <p>Kim Namjoon · Líder, rapero y compositor.</p>
          <span>LEADER</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/jin.jpg" alt="Jin">
        </div>
        <div class="member-info">
          <h3>JIN</h3>
          <p>Kim Seokjin · Vocalista.</p>
          <span>VOCAL</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/suga.jpg" alt="SUGA">
        </div>
        <div class="member-info">
          <h3>SUGA</h3>
          <p>Min Yoongi · Rapero, productor y compositor.</p>
          <span>RAPPER / PRODUCER</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/jhope.jpg" alt="J-Hope">
        </div>
        <div class="member-info">
          <h3>J-HOPE</h3>
          <p>Jung Hoseok · Rapero y bailarín.</p>
          <span>DANCE / RAP</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/jimin.jpg" alt="Jimin">
        </div>
        <div class="member-info">
          <h3>JIMIN</h3>
          <p>Park Jimin · Vocalista y bailarín.</p>
          <span>VOCAL / DANCE</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/v.jpg" alt="V">
        </div>
        <div class="member-info">
          <h3>V</h3>
          <p>Kim Taehyung · Vocalista.</p>
          <span>VOCAL</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/jungkook.jpg" alt="Jungkook">
        </div>
        <div class="member-info">
          <h3>JUNGKOOK</h3>
          <p>Jeon Jungkook · Vocalista y bailarín.</p>
          <span>MAIN VOCAL</span>
        </div>
      </article>

      <article class="member">
        <div class="member-photo">
          <img src="images/bts-grupo.jpg" alt="BTS completo">
        </div>
        <div class="member-info">
          <h3>BTS</h3>
          <p>RM, Jin, SUGA, j-hope, Jimin, V y Jungkook.</p>
          <span>SEVEN TOGETHER</span>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- HISTORIA -->

<section id="historia">
  <div class="container">

    <div class="section-title">
      <small>A JOURNEY THROUGH TIME</small>
      <h2>LA HISTORIA DE <span>BTS.</span></h2>
      <p>Los momentos más importantes de su trayectoria.</p>
    </div>

    <div class="timeline">

      <article class="event">
        <time>2013</time>
        <h3>El debut</h3>
        <p>
          BTS debutó el 13 de junio bajo Big Hit Entertainment
          con el álbum 2 Cool 4 Skool y la canción
          No More Dream.
        </p>
      </article>

      <article class="event">
        <time>2015–2016</time>
        <h3>El crecimiento internacional</h3>
        <p>
          The Most Beautiful Moment in Life ayudó a consolidar
          su identidad musical y a ampliar su audiencia.
        </p>
      </article>

      <article class="event">
        <time>2017</time>
        <h3>Billboard Music Awards</h3>
        <p>
          Ganaron el premio Top Social Artist,
          convirtiéndose en el primer grupo de K-pop
          en obtener este reconocimiento.
        </p>
      </article>

      <article class="event">
        <time>2018</time>
        <h3>Love Yourself: Tear</h3>
        <p>
          El álbum llegó al primer puesto del Billboard 200,
          marcando un momento histórico para la música surcoreana.
        </p>
      </article>

      <article class="event">
        <time>2020</time>
        <h3>Dynamite conquista el mundo</h3>
        <p>
          Dynamite debutó en el número uno del Billboard Hot 100.
          BTS también recibió una nominación al Grammy por esta canción.
        </p>
      </article>

      <article class="event">
        <time>2021</time>
        <h3>El fenómeno Butter</h3>
        <p>
          Butter debutó en el número uno del Billboard Hot 100
          y se convirtió en uno de sus mayores éxitos internacionales.
        </p>
      </article>

      <article class="event">
        <time>2022</time>
        <h3>Una nueva etapa</h3>
        <p>
          El grupo anunció una etapa enfocada también en proyectos
          individuales para desarrollar sus carreras como solistas.
        </p>
      </article>

      <article class="event">
        <time>2023–2025</time>
        <h3>Proyectos individuales y servicio militar</h3>
        <p>
          Los integrantes desarrollaron sus proyectos musicales
          individuales y cumplieron sus obligaciones militares
          en Corea del Sur.
        </p>
      </article>

      <article class="event">
        <time>2026</time>
        <h3>Una nueva etapa</h3>
        <p>
          Una nueva fase en la historia de BTS.
          Consulta sus canales oficiales para conocer
          los anuncios y actividades confirmadas.
        </p>
      </article>

    </div>
  </div>
</section>

<!-- IMPACTO MUNDIAL -->

<section class="dark" id="impacto">
  <div class="container">

    <div class="section-title">
      <small>BEYOND MUSIC</small>
      <h2>EL IMPACTO <span>MUNDIAL.</span></h2>
      <p>
        BTS no solamente transformó la música:
        también dejó una huella cultural y social.
      </p>
    </div>

    <div class="impact-grid">

      <article class="impact-card">
        <div class="number">01</div>
        <h3>Industria musical</h3>
        <p>
          Consiguieron primeros puestos en listas internacionales
          y demostraron el alcance mundial de la música en coreano.
        </p>
      </article>

      <article class="impact-card">
        <div class="number">02</div>
        <h3>Representación cultural</h3>
        <p>
          Acercaron el idioma y la cultura surcoreana
          a millones de personas.
        </p>
      </article>

      <article class="impact-card">
        <div class="number">03</div>
        <h3>ARMY</h3>
        <p>
          Construyeron una comunidad internacional
          que comparte música, proyectos y campañas solidarias.
        </p>
      </article>

      <article class="impact-card">
        <div class="number">04</div>
        <h3>Mensajes sociales</h3>
        <p>
          Sus canciones hablan de identidad, juventud,
          autoestima y superación.
        </p>
      </article>

      <article class="impact-card">
        <div class="number">05</div>
        <h3>Presencia internacional</h3>
        <p>
          Participaron en escenarios y espacios globales,
          incluyendo intervenciones en las Naciones Unidas.
        </p>
      </article>

      <article class="impact-card">
        <div class="number">06</div>
        <h3>Inspiración artística</h3>
        <p>
          Su trayectoria ayudó a aumentar el interés mundial
          por el K-pop y los artistas surcoreanos.
        </p>
      </article>

    </div>
  </div>
</section>

<!-- BTS PAVED THE WAY -->

<section id="paved">
  <div class="container">

    <div class="section-title">
      <small>THE MEANING BEHIND THE PHRASE</small>
      <h2>WHY BTS <span>PAVED THE WAY?</span></h2>
      <p>
        BTS Paved The Way significa
        BTS abrió el camino.
      </p>
    </div>

    <div class="quote">
      BTS ayudó a abrir puertas para el K-pop
      en la industria musical internacional.
      Su éxito demostró que un grupo surcoreano
      podía llegar a escenarios mundiales.
    </div>

    <div class="impact-grid">

      <article class="impact-card">
        <h3>Rompieron barreras</h3>
        <p>
          Alcanzaron audiencias internacionales
          y llevaron canciones en coreano a públicos masivos.
        </p>
      </article>

      <article class="impact-card">
        <h3>Crearon nuevos referentes</h3>
        <p>
          Sus logros en listas y premiaciones demostraron
          el alcance mundial de un grupo surcoreano.
        </p>
      </article>

      <article class="impact-card">
        <h3>Abrieron oportunidades</h3>
        <p>
          Su éxito aumentó la atención internacional
          hacia el K-pop y otros artistas coreanos.
        </p>
      </article>

    </div>
  </div>
</section>

<!-- MÚSICA -->

<section class="dark" id="musica">
  <div class="container">

    <div class="section-title">
      <small>THE SOUND OF A GENERATION</small>
      <h2>ÁLBUMES Y <span>ETAPAS.</span></h2>
      <p>Algunos de los lanzamientos más representativos de BTS.</p>
    </div>

    <div class="albums">

      <article class="album">
        <div class="cover">2 COOL 4 SKOOL</div>
        <h3>2 Cool 4 Skool</h3>
        <p>2013 · El debut de BTS.</p>
      </article>

      <article class="album">
        <div class="cover">HYYH</div>
        <h3>The Most Beautiful Moment in Life</h3>
        <p>2015–2016 · Una etapa decisiva.</p>
      </article>

      <article class="album">
        <div class="cover">WINGS</div>
        <h3>WINGS</h3>
        <p>2016 · Exploración artística.</p>
      </article>

      <article class="album">
        <div class="cover">LY: TEAR</div>
        <h3>Love Yourself: Tear</h3>
        <p>2018 · Éxito internacional.</p>
      </article>

      <article class="album">
        <div class="cover">MOTS: 7</div>
        <h3>Map of the Soul: 7</h3>
        <p>2020 · Un álbum fundamental.</p>
      </article>

      <article class="album">
        <div class="cover">BE</div>
        <h3>BE</h3>
        <p>2020 · Incluye Life Goes On.</p>
      </article>

      <article class="album">
        <div class="cover">PROOF</div>
        <h3>Proof</h3>
        <p>2022 · Álbum antológico.</p>
      </article>

      <article class="album">
        <div class="cover">SOLO</div>
        <h3>Proyectos individuales</h3>
        <p>2022–2025 · Nuevos caminos musicales.</p>
      </article>

    </div>
  </div>
</section>

<!-- FUENTES -->

<section>
  <div class="container sources">

    <h3>FUENTES OFICIALES Y DE CONSULTA</h3>

    <p>
      <a href="https://ibighit.com/bts/eng/" target="_blank">
        BTS Official
      </a>
      ·
      <a href="https://www.billboard.com/artist/bts/" target="_blank">
        Billboard
      </a>
      ·
      <a href="https://www.grammy.com/artists/bts/287749" target="_blank">
        GRAMMY
      </a>
      ·
      <a href="https://www.unicef.org/" target="_blank">
        UNICEF
      </a>
    </p>

  </div>
</section>

</main>

<footer>
  <div class="container">
    <p>
      © <span id="year"></span> BTS THE LEGACY.
      Fan-made educational website.
    </p>
    <p>7 MEMBERS · 1 FAMILY · 1 LEGACY</p>
  </div>
</footer>

<script>
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
  navLinks.classList.toggle("open");
});

navLinks.querySelectorAll("a").forEach(link => {
  link.addEventListener("click", () => {
    navLinks.classList.remove("open");
  });
});

document.getElementById("year").textContent =
  new Date().getFullYear();
</script>

</body>
</html>

