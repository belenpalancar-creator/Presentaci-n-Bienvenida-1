<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Presentación: IA y GitHub en Periodismo</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Montserrat:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #d4af37;
            --black: #1a1a1a;
            --white: #ffffff;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--black);
            color: var(--white);
            scroll-snap-type: y mandatory;
            overflow-y: scroll;
            height: 100vh;
        }

        section {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 40px;
            scroll-snap-align: start;
            position: relative;
            border-bottom: 1px solid #333;
        }

        .content {
            max-width: 900px;
            text-align: center;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            color: var(--gold);
            margin-bottom: 20px;
        }

        h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        p {
            font-size: 1.2rem;
            line-height: 1.6;
            margin-bottom: 20px;
            color: #ccc;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            text-align: left;
            margin-top: 30px;
        }

        .card {
            background: #252525;
            padding: 25px;
            border-radius: 10px;
            border-left: 5px solid var(--gold);
        }

        .badge {
            background: var(--gold);
            color: black;
            padding: 5px 12px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 0.8rem;
            display: inline-block;
            margin-bottom: 10px;
        }

        ul { list-style: none; }
        li { margin-bottom: 10px; padding-left: 20px; position: relative; }
        li::before { content: "→"; position: absolute; left: 0; color: var(--gold); }

        .footer-note {
            position: absolute;
            bottom: 20px;
            font-size: 0.8rem;
            opacity: 0.5;
        }

    </style>
</head>
<body>

    <section>
        <div class="content">
            <span class="badge">PERIODISMO 2.0</span>
            <h1>IA y Diseño Web</h1>
            <p>Saliendo de la caja rígida de Google Sites con Gemini y GitHub.</p>
            <p style="font-style: italic; color: var(--gold);">Desliza hacia abajo para empezar ↓</p>
        </div>
    </section>

    <section>
        <div class="content">
            <h2>El Dilema del CMS</h2>
            <div class="grid">
                <div class="card">
                    <strong>Google Sites es...</strong>
                    <p>Fácil, gratis y rápido. Pero visualmente limitado y "clónico".</p>
                </div>
                <div class="card">
                    <strong>La IA + GitHub son...</strong>
                    <p>Tu arquitecto y tu servidor propio. Libertad total de diseño.</p>
                </div>
            </div>
        </div>
    </section>

    <section>
        <div class="content">
            <h2>Opción A: Gemini (Código Directo)</h2>
            <p>Insertar bloques de HTML/CSS directo en Google Sites.</p>
            <ul style="text-align: left; display: inline-block;">
                <li>Ideal para detalles: botones, tarjetas, citas.</li>
                <li>Rápido: copiar y pegar.</li>
                <li>Riesgo: el diseño puede verse cortado en móviles.</li>
            </ul>
        </div>
    </section>

    <section>
        <div class="content">
            <h2>Opción B: GitHub (Insertar URL)</h2>
            <p>Alojamiento profesional externo.</p>
            <ul style="text-align: left; display: inline-block;">
                <li>Control total: Banners "Hero", infografías.</li>
                <li>Actualización remota: Editas en GitHub, cambia en tu web.</li>
                <li>Sin límites: El navegador lee tu código sin restricciones.</li>
            </ul>
        </div>
    </section>

    <section>
        <div class="content">
            <h2>¿Qué es un Repositorio?</h2>
            <div class="card" style="text-align: center;">
                <p>"Es una <strong>carpeta inteligente</strong> en la nube que guarda tu reportaje, tiene memoria para no perder cambios y le da una dirección web a tus ideas."</p>
            </div>
            <div class="grid" style="font-size: 0.9rem;">
                <div><strong>Commit:</strong> Guardar cambios con una nota.</div>
                <div><strong>Pages:</strong> El interruptor que vuelve web tu carpeta.</div>
            </div>
        </div>
    </section>

    <section>
        <div class="content">
            <h2>Chatbots en Periodismo</h2>
            <p>Transforma tu reportaje en una conversación.</p>
            <div class="card">
                <ol style="text-align: left; margin-left: 20px;">
                    <li>Subes tus datos o PDF a una IA (Chatbase/Zapier).</li>
                    <li>Entrenas al bot: "Responde solo con esta info".</li>
                    <li>Insertas el código en tu Google Site.</li>
                </ol>
            </div>
        </div>
    </section>

    <section>
        <div class="content">
            <h1>¡A crear!</h1>
            <p>La IA te da las piezas, tú eliges cómo encajarlas.</p>
            <div class="footer-note">Presentación creada con Gemini para Periodistas Digitales.</div>
        </div>
    </section>

</body>
</html>
