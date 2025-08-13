<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eres Perfecta</title>
    <style>
        body {
            background-color: black;
            overflow: hidden;
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .falling-text {
            position: absolute;
            font-size: 3em;
            font-family: Arial, sans-serif;
            color: #ff66cc;
            animation: fall 5s linear infinite;
            white-space: nowrap;
            pointer-events: none;
            user-select: none;
        }
        .audio-container {
            position: absolute;
            top: 15px;
            left: 15px;
            z-index: 10;
        }
        @keyframes fall {
            0% { transform: translateY(-100%); opacity: 1; }
            80% { opacity: 1; }
            100% { transform: translateY(110vh); opacity: 0; }
        }
    </style>
</head>
<body>
    <div class="audio-container">
        <!-- Puedes cambiar el src a otro audio si tienes el mp3 descargado -->
        <audio id="bg-music" controls autoplay loop muted>
            <source src="https://www.youtube.com/embed/NW0gZrJvIg8?autoplay=1&loop=1" type="audio/mp3">
            Tu navegador no soporta audio HTML5.
        </audio>
        <div style="color:#fff; font-size:0.8em; margin-top:2px;">Activa el audio 🎶</div>
    </div>
    <script>
        // Desmutear el audio al primer click/tap del usuario (para móviles)
        document.addEventListener('click', function() {
            const audio = document.getElementById('bg-music');
            if (audio && audio.muted) {
                audio.muted = false;
                audio.play();
            }
        }, { once: true });

        const mensajes = ["Eres perfecta", "Eres perfecta 💖", "✨ Eres perfecta ✨"];
        function crearTexto() {
            const texto = document.createElement('div');
            texto.classList.add('falling-text');
            texto.innerText = mensajes[Math.floor(Math.random() * mensajes.length)];
            texto.style.left = Math.random() * window.innerWidth + 'px';
            texto.style.animationDuration = (3 + Math.random() * 3) + 's';
            document.body.appendChild(texto);
            setTimeout(() => {
                texto.remove();
            }, 5000);
        }
        setInterval(crearTexto, 500);
    </script>
</body>
</html>
