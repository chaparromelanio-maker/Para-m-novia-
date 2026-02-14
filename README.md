<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para Evelyn Elizabeth ❤️</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');

        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('nuestra_foto.jpg');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            font-family: 'Poppins', sans-serif;
            overflow-x: hidden;
            color: white;
            text-align: center;
        }

        .container {
            z-index: 10;
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            padding: 30px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.3);
            border: 1px solid rgba(255, 255, 255, 0.3);
            max-width: 500px;
            width: 90%;
            max-height: 85vh;
            overflow-y: auto;
            animation: fadeIn 2.5s ease-out;
            position: relative;
        }

        h1 { 
            font-family: 'Dancing Script', cursive;
            color: #ff4d6d; 
            font-size: 2.8rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .counter-box {
            background: rgba(255, 77, 109, 0.8);
            color: white;
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 20px;
            font-weight: 600;
            font-size: 1.1rem;
        }

        .dedicatoria {
            font-family: 'Poppins', sans-serif;
            font-size: 1.05rem;
            line-height: 1.6;
            text-align: center;
            white-space: pre-line;
            margin-bottom: 20px;
        }

        .nombre {
            font-family: 'Dancing Script', cursive;
            font-size: 2rem;
            color: #ffb3c1;
        }

        .heart {
            position: absolute;
            color: #ff4d6d;
            pointer-events: none;
            z-index: 1;
            font-size: 20px;
            animation: float linear infinite;
        }

        @keyframes float {
            0% { transform: translateY(110vh) scale(0); opacity: 0; }
            50% { opacity: 0.8; }
            100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .container::-webkit-scrollbar { width: 5px; }
        .container::-webkit-scrollbar-thumb { background: #ff4d6d; border-radius: 10px; }
    </style>
</head>
<body>

    <div class="container">
        <h1>Evelyn Elizabeth...</h1>
        
        <div class="counter-box" id="contador">
            Calculando nuestro tiempo...
        </div>

        <div class="dedicatoria">
Desde que llegaste a mi vida hace un año y nueve meses, todo cambió sin que yo me diera cuenta. Tu sonrisa se convirtió en mi lugar favorito, y tu forma de ser en la razón por la que cada día quiero ser mejor.

No eres solo mi novia… eres mi paz cuando estoy cansado, mi alegría cuando estoy triste, y mi fuerza cuando siento que no puedo más. Casi dos años juntos… y todavía me sigues emocionando como el primer día.

Si el amor tiene un nombre, para mí se llama <span class="nombre">Evelyn Elizabeth</span>.
        </div>
    </div>

    <script>
        // Contador de tiempo juntos
        const inicioRelacion = new Date("2024-05-01T00:00:00"); 

        function actualizarContador() {
            const ahora = new Date();
            const diff = ahora - inicioRelacion;

            const dias = Math.floor(diff / (1000 * 60 * 60 * 24));
            const horas = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const minutos = Math.floor((diff / (1000 * 60)) % 60);
            const segundos = Math.floor((diff / 1000) % 60);

            document.getElementById("contador").textContent =
                `Llevamos juntos ${dias} días, ${horas} horas, ${minutos} minutos y ${segundos} segundos 💖`;
        }

        setInterval(actualizarContador, 1000);
        actualizarContador();

        // Función para crear corazones flotantes
        function crearCorazon() {
            const heart = document.createElement("div");
            heart.classList.add("heart");
            heart.textContent = "❤️";

            // Posición horizontal aleatoria
            heart.style.left = Math.random() * window.innerWidth + "px";
            // Duración y tamaño aleatorios
            const duracion = 4 + Math.random() * 4; // 4 a 8 segundos
            const tamanio = 10 + Math.random() * 20; // 10 a 30 px
            heart.style.fontSize = tamanio + "px";
            heart.style.animationDuration = duracion + "s";

            document.body.appendChild(heart);

            // Eliminar el corazón después de la animación
            setTimeout(() => {
                heart.remove();
            }, duracion * 1000);
        }

        // Crear múltiples corazones cada 300ms
        setInterval(crearCorazon, 300);
    </script>

</body>
</html># Para-m-novia-
