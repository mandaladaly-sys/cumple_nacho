<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Nacho!</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        body { 
            margin: 0; 
            background-color: #000; 
            color: #ffce00; 
            font-family: 'Orbitron', sans-serif; 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            min-height: 100vh; /* Cambiado a min-height para mejor scroll */
            overflow: hidden; 
            text-align: center; 
        }

        .stars-container { 
            position: absolute; 
            width: 100%; 
            height: 100%; 
            top: 0;
            left: 0;
            background-image: 
                radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px),
                radial-gradient(white, rgba(255,255,255,.15) 1px, transparent 2px),
                radial-gradient(white, rgba(255,255,255,.1) 2px, transparent 3px);
            background-size: 550px 550px, 350px 350px, 250px 250px;
            z-index: -1;
            animation: twinkling 5s infinite linear;
        }

        @keyframes twinkling {
            from { background-position: 0 0, 40px 60px, 130px 270px; }
            to { background-position: -550px 0, -310px 60px, -420px 270px; }
        }

        .card { 
            padding: 40px; 
            border: 2px solid #ffce00; 
            background: rgba(10, 10, 10, 0.9); 
            border-radius: 15px; 
            box-shadow: 0 0 20px rgba(255, 206, 0, 0.5); 
            /* AJUSTE MÓVIL: Esto hace que se adapte al ancho del celular */
            width: 90%; 
            max-width: 350px; 
            z-index: 1;
            box-sizing: border-box; /* Importante para que el padding no rompa el ancho */
        }

        h1 { font-size: 1.5rem; margin: 0 0 10px; text-transform: uppercase; letter-spacing: 1px; }
        
        .quote { font-style: italic; color: #eee; margin-bottom: 25px; font-size: 0.8rem; letter-spacing: 0.5px; }

        .lightsaber-container { display: flex; justify-content: center; align-items: center; margin: 30px 0; height: 60px; cursor: pointer; }
        
        .hilt {
            width: 150px; height: 30px;
            background: linear-gradient(to bottom, #333, #aaa, #333);
            border-radius: 5px;
            position: relative;
            border: 1px solid #000;
            box-shadow: 0 5px 10px rgba(0,0,0,0.5);
            display: flex; align-items: center;
        }

        .button { width: 10px; height: 15px; background: #c00; margin-left: 20px; border-radius: 2px; border: 1px solid #000; }

        .blade {
            width: 0px; height: 12px;
            background: white; 
            position: absolute; left: 150px;
            border-radius: 0 5px 5px 0;
            box-shadow: 0 0 10px #00bfff, 0 0 20px #00bfff, 0 0 40px #00bfff;
            transition: width 0.3s ease-out;
            z-index: -1;
        }

        .active .blade { width: 180px; } /* Ajuste leve para no salirse de pantalla en móviles muy estrechos */
        .active .hilt { animation: shake 0.2s; }

        @keyframes shake {
            0% { transform: translate(1px, 1px); }
            50% { transform: translate(-1px, -1px); }
            100% { transform: translate(0, 0); }
        }

        #mensaje { margin-top: 20px; color: white; min-height: 60px; opacity: 0; transition: opacity 0.5s; font-size: 0.9rem; }
        .visible { opacity: 1 !important; }
    </style>
</head>
<body>

    <div class="stars-container"></div>

    <div class="card">
        <h1>Happy 22nd, Nacho!</h1>
        <p class="quote">"Do or do not. There is no try." — Yoda</p>
        
        <div class="lightsaber-container" onclick="ignite()">
            <div class="hilt" id="hilt">
                <div class="button"></div>
                <div class="blade" id="blade"></div>
            </div>
        </div>

        <div id="mensaje"></div>
    </div>

    <script>
        let isOn = false;
        const mensajes = [
            "The Force is strong with you this year, Nacho!",
            "Your coding skills are reaching Jedi levels.",
            "May your 22nd year be epic and legendary.",
            "Adventure awaits! Use the Force to find it.",
            "A new year. A new mission. May the Force be with you."
        ];

        function ignite() {
            const hilt = document.getElementById('hilt');
            const msg = document.getElementById('mensaje');
            isOn = !isOn;

            if (isOn) {
                hilt.classList.add('active');
                msg.innerText = mensajes[Math.floor(Math.random() * mensajes.length)];
                msg.classList.add('visible');
            } else {
                hilt.classList.remove('active');
                msg.classList.remove('visible');
            }
        }
    </script>
</body>
</html>
