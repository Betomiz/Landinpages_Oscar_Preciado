<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Oscar Preciado | Estilista Profesional</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600&family=Playfair+Display:ital@1&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- Reset y Variables --- */
        :root {
            --bg-color: #121212;
            --card-bg: #1e1e1e;
            --text-main: #ffffff;
            --text-secondary: #aaaaaa;
            --accent: #d4af37; /* Dorado */
            --hover-bg: #ffffff;
            --hover-text: #000000;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-image: radial-gradient(circle at center, #1f1f1f 0%, #121212 100%);
        }

        /* --- Contenedor Principal --- */
        .container {
            width: 100%;
            max-width: 480px;
            padding: 40px 20px;
            text-align: center;
            animation: fadeIn 1s ease-in-out;
            display: flex;
            flex-direction: column;
            justify-content: center; /* Centra el contenido verticalmente si sobra espacio */
        }

        h1 {
            font-weight: 600;
            font-size: 2.2rem; /* Ligeramente más grande ahora que no está el logo */
            margin-bottom: 5px;
            letter-spacing: 1px;
        }

        p.subtitle {
            color: var(--text-secondary);
            font-weight: 300;
            font-size: 1rem;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Nueva clase para la leyenda */
        p.tagline {
            font-family: 'Playfair Display', serif; /* Fuente elegante */
            font-style: italic;
            font-size: 1.3rem;
            color: var(--text-main);
            margin-bottom: 40px;
        }

        /* --- Botones --- */
        .links {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            padding: 16px 20px;
            background-color: transparent;
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 50px;
            color: var(--text-main);
            text-decoration: none;
            font-size: 1rem;
            transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            overflow: hidden;
        }

        .btn i {
            font-size: 1.4rem;
            position: absolute;
            left: 20px;
        }

        /* Efectos Hover */
        .btn:hover {
            background-color: var(--hover-bg);
            color: var(--hover-text);
            transform: translateY(-3px);
            border-color: var(--hover-bg);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        /* --- Animación --- */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* --- Responsivo --- */
        @media (max-width: 400px) {
            h1 { font-size: 1.8rem; }
            .btn { font-size: 0.9rem; }
            p.tagline { font-size: 1.1rem; }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Oscar Preciado</h1>
        <p class="subtitle">Estilista Profesional</p>

        <p class="tagline">Conoce el siguiente nivel del estilismo</p>

        <div class="links">
            <a href="https://www.instagram.com/ophaireducation?igsh=amIybHMydWx4bXRw" target="_blank" class="btn instagram">
                <i class="fab fa-instagram"></i>
                Instagram
            </a>

            <a href="https://www.facebook.com/share/17Zue95MAa/?mibextid=wwXIfr" target="_blank" class="btn facebook">
                <i class="fab fa-facebook-f"></i>
                Facebook
            </a>

            <a href="https://www.tiktok.com/@preciadoscar?_r=1&_t=ZS-93FF4u8XBai" target="_blank" class="btn tiktok">
                <i class="fab fa-tiktok"></i>
                TikTok
            </a>
        </div>

        </div>

</body>
</html>
