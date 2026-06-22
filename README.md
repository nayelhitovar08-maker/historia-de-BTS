# historia-de-BTS<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BTS History: The Rise of Legends</title>
    <style>
        /* --- ESTILOS GENERALES Y UX --- */
        :root {
            --bg-dark: #0a001a;
            --primary-neon: #a020f0; /* Púrpura eléctrico */
            --secondary-neon: #ff1493; /* Rosa neón */
            --accent-blue: #00e5ff; /* Azul cian */
            --text-main: #ffffff;
            --text-muted: #b0b0b0;
            --font-main: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            font-family: var(--font-main);
            background-color: var(--bg-dark);
            background-image: radial-gradient(circle at center, #1a0033 0%, #0a001a 100%);
            color: var(--text-main);
            margin: 0;
            padding: 0;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Tipografía estilizada */
        h1, h2, h3 {
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 0.5rem;
        }

        .neon-text {
            color: var(--text-main);
            text-shadow: 0 0 5px var(--primary-neon), 0 0 10px var(--primary-neon), 0 0 20px var(--primary-neon);
        }

        /* --- LAYOUT Y CONTENEDORES --- */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        section {
            padding: 4rem 0;
        }

        /* --- HEADER Y HERO --- */
        header {
            background: rgba(10, 0, 26, 0.8);
            padding: 1rem 2rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(160, 32, 240, 0.3);
            backdrop-filter: blur(5px);
        }

        header .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--accent-blue);
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 0;
            display: flex;
            gap: 2rem;
        }

        nav a {
            text-decoration: none;
            color: var(--text-main);
            font-weight: 500;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: var(--secondary-neon);
        }

        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: url('path_to_your_bts_group_image.jpg') no-repeat center center/cover; /* Reemplazar con imagen real */
            position: relative;
        }

        .hero::after {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(to bottom, rgba(10,0,26,0.2), rgba(10,0,26,1));
        }

        .hero-content {
            z-index: 10;
            position: relative;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
        }

        /* --- SECCIÓN TIMELINE (HISTORIA) --- */
        .timeline {
            position: relative;
            padding-left: 2rem;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            width: 4px;
            background: linear-gradient(to bottom, var(--primary-neon), var(--secondary-neon));
            box-shadow: 0 0 10px var(--primary-neon);
        }

        .timeline-event {
            position: relative;
            margin-bottom: 3rem;
            padding-left: 2rem;
        }

        .timeline-event::before {
            content: '';
            position: absolute;
            left: -10px;
            top: 5px;
            width: 20px;
            height: 20px;
            background-color: var(--bg-dark);
            border: 4px solid var(--accent-blue);
            border-radius: 50%;
            box-shadow: 0 0 10px var(--accent-blue);
        }

        .event-date {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--secondary-neon);
            margin-bottom: 0.5rem;
        }

        .event-card {
            background: rgba(255, 255, 255, 0.05);
            padding: 1.5rem;
            border-radius: 8px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: transform 0.3s ease, border-color 0.3s ease;
        }

        .event-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary-neon);
            box-shadow: 0 5px 15px rgba(160, 32, 240, 0.2);
        }

        /* --- SECCIÓN MIEMBROS --- */
        .members-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .member-card {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 12px;
            overflow: hidden;
            border: 2px solid transparent;
            transition: border-color 0.3s ease, box-shadow 0.3s ease;
            text-align: center;
            padding-bottom: 1.5rem;
        }

        .member-card:hover {
            border-color: var(--secondary-neon);
            box-shadow: 0 0 20px rgba(255, 20, 147, 0.3);
        }

        .member-photo {
            width: 100%;
            height: 300px;
            background-color: #333; /* Placeholder */
            background-size: cover;
            background-position: center;
        }

        .member-card h3 {
            margin-top: 1rem;
            color: var(--text-main);
        }

        .member-role {
            color: var(--text-muted);
            font-size: 0.9rem;
            text-transform: uppercase;
        }

        /* --- FOOTER --- */
        footer {
            text-align: center;
            padding: 3rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: var(--text-muted);
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">BTS HISTORY</div>
        <nav>
            <ul>
                <li><a href="#hero">Inicio</a></li>
                <li><a href="#timeline">Historia</a></li>
                <li><a href="#members">Miembros</a></li>
                <li><a href="#achievements">Logros</a></li>
            </ul>
        </nav>
    </header>

    <section id="hero" class="hero">
        <div class="hero-content">
            <p class="event-date">DESDE 2013</p>
            <h1 class="neon-text">The Rise of Legends</h1>
            <h2 style="color: var(--accent-blue);">방탄소년단의 역사</h2>
        </div>
    </section>

    <div class="container">
        <section id="timeline">
            <h2 class="neon-text">Línea del Tiempo</h2>
            <div class="timeline">
                
                <div class="timeline-event">
                    <div class="event-date">2013</div>
                    <div class="event-card">
                        <h3>El Debut: No More Dream</h3>
                        <p>BTS debuta oficialmente el 13 de junio con el álbum single '2 Cool 4 Skool', marcando el inicio de su viaje.</p>
                    </div>
                </div>

                <div class="timeline-event">
                    <div class="event-date">2015</div>
                    <div class="event-card">
                        <h3>The Most Beautiful Moment in Life</h3>
                        <p>Con 'I Need U', obtienen su primera victoria en un programa de música, consolidando su base de fans.</p>
                    </div>
                </div>

                <div class="timeline-event">
                    <div class="event-date">2017</div>
                    <div class="event-card">
                        <h3>Expansión Global</h3>
                        <p>Lanzamiento de 'Love Yourself: Her' y su histórica presentación en los American Music Awards.</p>
                    </div>
                </div>

                <div class="timeline-event">
                    <div class="event-date">2020</div>
                    <div class="event-card">
                        <h3>Dynamite y el #1 en Billboard</h3>
                        <p>Lanzan su primer sencillo completamente en inglés, alcanzando el número 1 en el Billboard Hot 100.</p>
                    </div>
                </div>

            </div>
        </section>

        <section id="members">
            <h2 class="neon-text">Conoce a los Miembros</h2>
            <div class="members-grid">
                
                <!-- Miembro 1 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_rm.jpg');"></div>
                    <h3>RM</h3>
                    <p class="member-role">Líder, Rapero</p>
                </div>

                <!-- Miembro 2 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_jin.jpg');"></div>
                    <h3>Jin</h3>
                    <p class="member-role">Vocalista</p>
                </div>

                <!-- Miembro 3 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_suga.jpg');"></div>
                    <h3>Suga</h3>
                    <p class="member-role">Rapero</p>
                </div>

                <!-- Miembro 4 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_jhope.jpg');"></div>
                    <h3>j-hope</h3>
                    <p class="member-role">Rapero, Bailarín Principal</p>
                </div>

                <!-- Miembro 5 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_jimin.jpg');"></div>
                    <h3>Jimin</h3>
                    <p class="member-role">Vocalista, Bailarín</p>
                </div>

                <!-- Miembro 6 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_v.jpg');"></div>
                    <h3>V</h3>
                    <p class="member-role">Vocalista, Bailarín</p>
                </div>

                <!-- Miembro 7 -->
                <div class="member-card">
                    <div class="member-photo" style="background-image: url('path_to_jungkook.jpg');"></div>
                    <h3>Jungkook</h3>
                    <p class="member-role">Vocalista Principal, Centro</p>
                </div>

            </div>
        </section>
    </div>

    <footer>
        <p>&copy; 2023 BTS ARMY Fan Project. Hecho con pasión por la música y el desarrollo.</p>
        <p>Este sitio es solo para fines educativos y de entretenimiento.</p>
    </footer>

</body>
</html>
