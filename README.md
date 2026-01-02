# davidstudio.github.io
pagina de prueba proyecto para mi mismo
[index.html](https://github.com/user-attachments/files/24409933/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>David Studio | Desarrollo Web Profesional</title>
    <style>
        /* Variables y Reset */
        :root {
            --primary: #2563eb;       /* Azul vibrante */
            --secondary: #0f172a;     /* Azul oscuro/negro */
            --accent: #38bdf8;        /* Azul cielo */
            --bg-light: #f8fafc;      /* Fondo muy claro */
            --text-main: #334155;     /* Gris oscuro para texto */
            --text-light: #64748b;    /* Gris medio */
            --white: #ffffff;
            --shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.05);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            line-height: 1.6;
            color: var(--text-main);
            background-color: var(--bg-light);
        }

        /* Utilidades */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        a { text-decoration: none; }
        ul { list-style: none; }

        .btn {
            display: inline-block;
            padding: 0.75rem 1.5rem;
            border-radius: 2rem;
            font-weight: 600;
            transition: var(--transition);
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background-color: var(--primary);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: #1d4ed8;
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(37, 99, 235, 0.3);
        }

        /* Header */
        header {
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 1px 2px rgba(0,0,0,0.03);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--secondary);
            letter-spacing: -0.5px;
        }

        .logo span { color: var(--primary); }

        .nav-links { display: flex; gap: 2.5rem; }

        .nav-links a {
            color: var(--text-main);
            font-weight: 500;
            font-size: 0.95rem;
            transition: var(--transition);
        }

        .nav-links a:hover { color: var(--primary); }

        /* Hero Section */
        .hero {
            padding: 180px 0 100px;
            text-align: center;
            background: linear-gradient(180deg, #f0f9ff 0%, var(--bg-light) 100%);
        }

        .hero h1 {
            font-size: 3.5rem;
            line-height: 1.2;
            color: var(--secondary);
            margin-bottom: 1.5rem;
            font-weight: 800;
        }

        .hero p {
            font-size: 1.25rem;
            color: var(--text-light);
            max-width: 700px;
            margin: 0 auto 2.5rem;
        }

        /* Secciones Generales */
        section { padding: 100px 0; }
        
        .section-title {
            text-align: center;
            font-size: 2.25rem;
            color: var(--secondary);
            margin-bottom: 1rem;
        }

        .section-subtitle {
            text-align: center;
            color: var(--text-light);
            margin-bottom: 4rem;
        }

        /* Servicios Grid */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .card {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 1rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
            border: 1px solid transparent;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
        }

        .card h3 {
            margin-bottom: 1rem;
            color: var(--secondary);
            font-size: 1.25rem;
        }

        /* Portafolio / Proyectos */
        .project-card {
            background: var(--white);
            border-radius: 1rem;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
        }

        .project-image {
            height: 240px;
            overflow: hidden;
            position: relative;
        }

        .project-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        .project-card:hover .project-image img {
            transform: scale(1.1);
        }

        .project-content {
            padding: 1.5rem;
        }

        /* Contacto */
        .contact-wrapper {
            background: var(--white);
            padding: 3rem;
            border-radius: 1rem;
            box-shadow: var(--shadow);
            max-width: 600px;
            margin: 0 auto;
        }

        .form-group { margin-bottom: 1.5rem; }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            font-size: 0.9rem;
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #cbd5e1;
            border-radius: 0.5rem;
            font-family: inherit;
            transition: var(--transition);
        }

        .form-group input:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }

        /* Footer */
        footer {
            background-color: var(--secondary);
            color: var(--white);
            padding: 4rem 0 2rem;
            text-align: center;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-links a { color: #94a3b8; transition: var(--transition); }
        .footer-links a:hover { color: var(--white); }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .nav-links { display: none; }
        }

        /* Animaciones */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 1s cubic-bezier(0.5, 0, 0, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">David<span>Studio</span></a>
                <ul class="nav-links">
                    <li><a href="#servicios">Servicios</a></li>
                    <li><a href="#nosotros">Nosotros</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
                <a href="#contacto" class="btn btn-primary">Empezar Proyecto</a>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1 class="reveal">Diseño y Desarrollo Web<br>de Alto Impacto</h1>
            <p class="reveal">Creamos páginas web modernas, rápidas y optimizadas para posicionar tu marca y aumentar tus ventas.</p>
            <div class="reveal"><a href="#servicios" class="btn btn-primary">Descubre Más</a></div>
        </div>
    </section>

    <section id="servicios">
        <div class="container">
            <h2 class="section-title reveal">Nuestros Servicios</h2>
            <p class="section-subtitle reveal">Todo lo que necesitas para tu presencia online</p>
            <div class="grid">
                <div class="card reveal">
                    <h3>Diseño Web Corporativo</h3>
                    <p>Páginas web profesionales que transmiten confianza y autoridad, adaptadas a todos los dispositivos.</p>
                </div>
                <div class="card reveal">
                    <h3>Tiendas Online</h3>
                    <p>Desarrollo de E-commerce intuitivos y seguros para que vendas tus productos o servicios sin límites.</p>
                </div>
                <div class="card reveal">
                    <h3>Mantenimiento y SEO</h3>
                    <p>Optimizamos tu sitio para buscadores y garantizamos su seguridad y rendimiento constante.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="portafolio" style="background-color: #f1f5f9;">
        <div class="container">
            <h2 class="section-title reveal">Proyectos Destacados</h2>
            <p class="section-subtitle reveal">Una muestra de nuestro trabajo reciente</p>
            <div class="grid">
                <div class="project-card reveal">
                    <div class="project-image">
                        <img src="https://placehold.co/600x400/1e293b/ffffff?text=Fintech+Dashboard" alt="Fintech">
                    </div>
                    <div class="project-content">
                        <h3 style="margin-bottom: 0.5rem; color: var(--secondary);">Nova Finance</h3>
                        <p style="color: var(--text-light); font-size: 0.95rem;">Plataforma de gestión financiera con dashboard en tiempo real y diseño minimalista.</p>
                    </div>
                </div>
                <div class="project-card reveal">
                    <div class="project-image">
                        <img src="https://placehold.co/600x400/2563eb/ffffff?text=E-Commerce+Moda" alt="E-commerce">
                    </div>
                    <div class="project-content">
                        <h3 style="margin-bottom: 0.5rem; color: var(--secondary);">Aura Fashion</h3>
                        <p style="color: var(--text-light); font-size: 0.95rem;">Tienda online de ropa urbana con experiencia de compra fluida y optimización móvil.</p>
                    </div>
                </div>
                <div class="project-card reveal">
                    <div class="project-image">
                        <img src="https://placehold.co/600x400/0f766e/ffffff?text=App+Delivery" alt="Delivery">
                    </div>
                    <div class="project-content">
                        <h3 style="margin-bottom: 0.5rem; color: var(--secondary);">Green Eats</h3>
                        <p style="color: var(--text-light); font-size: 0.95rem;">Landing page para aplicación de comida saludable con animaciones interactivas.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="nosotros" style="background-color: var(--white);">
        <div class="container">
            <h2 class="section-title reveal">Sobre David Studio</h2>
            <p class="section-subtitle reveal" style="max-width: 800px; margin-left: auto; margin-right: auto;">
                Somos expertos en desarrollo web dedicados a construir presencias digitales sólidas.
                Nos enfocamos en código limpio, diseño atractivo y resultados medibles para tu empresa.
            </p>
        </div>
    </section>

    <section id="contacto">
        <div class="container">
            <h2 class="section-title reveal">Hablemos</h2>
            <div class="contact-wrapper reveal">
                <div style="text-align: center; margin-bottom: 2rem; padding-bottom: 2rem; border-bottom: 1px solid #f1f5f9;">
                    <h3 style="font-size: 1.1rem; color: var(--secondary); margin-bottom: 0.5rem;">Contacto Directo CEO</h3>
                    <p style="color: var(--text-light); margin-bottom: 0.25rem;">+52 55 8192 3049</p>
                    <a href="mailto:leinerchavez39@gmail.com" style="color: var(--primary); font-weight: 500;">leinerchavez39@gmail.com</a>
                </div>
                <form>
                    <div class="form-group">
                        <label>Nombre Completo</label>
                        <input type="text" placeholder="Tu nombre">
                    </div>
                    <div class="form-group">
                        <label>Correo Electrónico</label>
                        <input type="email" placeholder="tu@email.com">
                    </div>
                    <div class="form-group">
                        <label>Mensaje</label>
                        <textarea rows="4" placeholder="Cuéntanos sobre tu proyecto..."></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%">Enviar Mensaje</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-links">
                <a href="#">LinkedIn</a>
                <a href="#">Twitter</a>
                <a href="#">Instagram</a>
                <a href="#">GitHub</a>
            </div>
            <p style="color: #64748b; font-size: 0.9rem;">&copy; 2025 David Studio. Todos los derechos reservados.</p>
        </div>
    </footer>

    <script>
        const observer = new IntersectionObserver((entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                } else {
                    entry.target.classList.remove('active');
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
    </script>
</body>
</html>
