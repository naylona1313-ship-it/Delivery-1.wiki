Welcome to the Delivery-1 wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Empire Delivery Express | Servicio Rápido y Confiable</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #0052cc;
            --accent-blue: #0066ff;
            --dark-bg: #0d0f12;
            --card-bg: #161920;
            --text-light: #f4f5f7;
            --text-gray: #a0a5b1;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--text-light);
            line-height: 1.6;
        }

        /* Header / Navbar */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 8%;
            background: rgba(13, 15, 18, 0.95);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-light);
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--accent-blue);
        }

        .phone-btn-header {
            background-color: var(--primary-blue);
            color: #fff;
            padding: 8px 18px;
            border-radius: 20px;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 600;
            transition: background 0.3s;
        }

        .phone-btn-header:hover {
            background-color: var(--accent-blue);
        }

        /* Hero Section */
        .hero {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 140px 8% 60px 8%;
            min-height: 100vh;
            flex-wrap: wrap;
        }

        .hero-text {
            flex: 1;
            min-width: 300px;
            max-width: 550px;
        }

        .badge {
            background: rgba(0, 102, 255, 0.15);
            color: var(--accent-blue);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 15px;
            border: 1px solid rgba(0, 102, 255, 0.3);
        }

        .hero-text h1 {
            font-size: 3rem;
            line-height: 1.2;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .hero-text p {
            color: var(--text-gray);
            margin-bottom: 30px;
            font-size: 1.05rem;
        }

        .cta-box {
            background: var(--card-bg);
            padding: 25px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        .cta-box h3 {
            font-size: 0.9rem;
            color: var(--text-gray);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 8px;
        }

        .phone-number {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--text-light);
            display: block;
            margin-bottom: 15px;
        }

        .btn-whatsapp {
            display: inline-block;
            width: 100%;
            text-align: center;
            background: #25D366;
            color: #fff;
            padding: 14px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: transform 0.2s, background 0.2s;
        }

        .btn-whatsapp:hover {
            background: #20ba5a;
            transform: translateY(-2px);
        }

        .hero-image {
            flex: 1;
            min-width: 320px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .hero-image img {
            width: 100%;
            max-width: 520px;
            height: auto;
            filter: drop-shadow(0px 15px 25px rgba(0, 102, 255, 0.2));
        }

        /* Services Section */
        .services {
            padding: 80px 8%;
            background: #111317;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-title h2 {
            font-size: 2rem;
            font-weight: 600;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .service-card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.03);
            transition: border 0.3s;
        }

        .service-card:hover {
            border-color: var(--accent-blue);
        }

        .service-card h3 {
            color: var(--accent-blue);
            margin-bottom: 12px;
            font-size: 1.2rem;
        }

        .service-card p {
            color: var(--text-gray);
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            color: var(--text-gray);
            font-size: 0.85rem;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero-text h1 {
                font-size: 2.2rem;
            }
            .hero {
                padding-top: 100px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">EMPIRE <span>DELIVERY</span></div>
        <a href="https://wa.me/584143111353" class="phone-btn-header">Pedir servicio</a>
    </header>

    <section class="hero">
        <div class="hero-text">
            <span class="badge">Servicio Urbano Express</span>
            <h1>Entregas Rápidas, Seguras y a Tiempo.</h1>
            <p>Trasladamos tus paquetes y encomiendas con la mayor responsabilidad y eficiencia en la ciudad.</p>
            
            <div class="cta-box">
                <h3>Línea Directa de Atención</h3>
                <span class="phone-number">0414-3111353</span>
                <a href="https://wa.me/584143111353?text=Hola,%20necesito%20un%20servicio%20de%20delivery" target="_blank" class="btn-whatsapp">
                    Pedir por WhatsApp
                </a>
            </div>
        </div>

        <div class="hero-image">
            <img src="moto.jpg" alt="Empire Express 150 Delivery">
        </div>
    </section>

    <section class="services">
        <div class="section-title">
            <h2>Nuestros Servicios</h2>
        </div>

        <div class="services-grid">
            <div class="service-card">
                <h3>Mensajería Express</h3>
                <p>Envío de documentos, trámites y pequeñas encomiendas con prioridad alta.</p>
            </div>
            <div class="service-card">
                <h3>Paquettería Ligera</h3>
                <p>Transporte seguro para tus compras, repuestos o productos comerciales.</p>
            </div>
            <div class="service-card">
                <h3>Delivery Comercial</h3>
                <p>Aliado logístico para tiendas locales y emprendimientos con entregas el mismo día.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Empire Delivery. Contacto: 04143111353. Todos los derechos reservados.</p>
    </footer>

</body>
</html>