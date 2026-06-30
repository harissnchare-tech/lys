<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jeu de Ping-Pong</title>
    <style>
        body {
            margin: 0;
            background-color: #222;
            color: white;
            font-family: 'Arial', sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            overflow: hidden;
        }

        h1 {
            margin: 5px;
            font-size: 24px;
        }

        p {
            margin: 5px 0 15px 0;
            color: #aaa;
        }

        canvas {
            background-color: #000;
            border: 4px solid #fff;
            box-shadow: 0px 0px 20px rgba(255, 255, 255, 0.2);
        }
    </style>
</head>
<body>

    <h1>PING - PONG</h1>
    <p>Utilisez votre <b>Souris</b> pour déplacer la raquette de gauche.</p>
    <canvas id="pongCanvas" width="800" height="500"></canvas>

    <script>
        const canvas = document.getElementById("pongCanvas");
        const ctx = canvas.getContext("2d");

        // --- Configuration du jeu ---
        const paddleWidth = 10;
        const paddleHeight = 100;
        const ballRadius = 8;

        // Raquette Joueur (Gauche)
        const player = {
            x: 10,
            y: canvas.height / 2 - paddleHeight / 2,
            score: 0
        };

        // Raquette IA (Droite)
        const ai = {
            x: canvas.width - paddleWidth - 10,
            y: canvas.height / 2 - paddleHeight / 2,
            score: 0,
            speed: 4.5 // Vitesse de l'IA (ajuster pour la difficulté)
        };

        // La Balle
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            speedX: 5,
            speedY: 5,
            speedIncrement: 0.2
        };

        // --- Événements ---
        // Contrôle de la raquette avec la souris
        canvas.addEventListener("mousemove", (e) => {
            const rect = canvas.getBoundingClientRect();
            player.y = e.clientY - rect.top - paddleHeight / 2;
            
            // Empêcher la raquette de sortir du canvas
            if (player.y < 0) player.y = 0;
            if (player.y > canvas.height - paddleHeight) player.y = canvas.height - paddleHeight;
        });

        // --- Logique du jeu ---
        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            // Aléatoire de la direction initiale
            ball.speedX = (Math.random() > 0.5 ? 5 : -5);
            ball.speedY = (Math.random() > 0.5 ? 4 : -4);
        }

        function update() {
            // Mouvement de la balle
            ball.x += ball.speedX;
            ball.y += ball.speedY;

            // IA : suit doucement la position verticale de la balle
            const aiTarget = ball.y - paddleHeight / 2;
            ai.y += (aiTarget - ai.y) * 0.08; // 0.08 détermine la fluidité/réactivité

            // Rebond en haut et en bas
            if (ball.y - ballRadius < 0 || ball.y + ballRadius > canvas.height) {
                ball.speedY = -ball.speedY;
            }

            // Vérification des collisions avec les raquettes
            // Raquette Gauche (Joueur)
            if (ball.x - ballRadius < player.x + paddleWidth && ball.y > player.y && ball.y < player.y + paddleHeight) {
                if (ball.speedX < 0) { // Pour éviter les bugs de multi-rebonds
                    ball.speedX = -ball.speedX + ball.speedIncrement;
                    // Effet de rebond selon l'endroit où la balle touche la raquette
                    let hitPoint = ball.y - (player.y + paddleHeight / 2);
                    ball.speedY = hitPoint * 0.15;
                }
            }

            // Raquette Droite (IA)
            if (ball.x + ballRadius > ai.x && ball.y > ai.y && ball.y < ai.y + paddleHeight) {
                if (ball.speedX > 0) {
                    ball.speedX = -(ball.speedX + ball.speedIncrement);
                    let hitPoint = ball.y - (ai.y + paddleHeight / 2);
                    ball.speedY = hitPoint * 0.15;
                }
            }

            // Marquer des points
            if (ball.x - ballRadius < 0) {
                ai.score++;
                resetBall();
            } else if (ball.x + ballRadius > canvas.width) {
                player.score++;
                resetBall();
            }
        }

        // --- Dessin des éléments ---
        function draw() {
            // Nettoyer le canvas (Fond noir)
            ctx.fillStyle = "#000";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Filet central (Ligne pointillée)
            ctx.strokeStyle = "rgba(255, 255, 255, 0.3)";
            ctx.lineWidth = 2;
            ctx.setLineDash([10, 10]);
            ctx.beginPath();
            ctx.moveTo(canvas.width / 2, 0);
            ctx.lineTo(canvas.width / 2, canvas.height);
            ctx.stroke();
            ctx.setLineDash([]); // Reset ligne continue

            // Raquette Joueur (Blanc)
            ctx.fillStyle = "#fff";
            ctx.fillRect(player.x, player.y, paddleWidth, paddleHeight);

            // Raquette IA (Blanc)
            ctx.fillRect(ai.x, ai.y, paddleWidth, paddleHeight);

            // La Balle (Ronde)
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ballRadius, 0, Math.PI * 2);
            ctx.fillStyle = "#00FF66"; // Vert néon pour le style !
            ctx.fill();
            ctx.closePath();

            // Affichage des scores
            ctx.fillStyle = "#fff";
            ctx.font = "40px Arial";
            ctx.fillText(player.score, canvas.width / 4, 60);
            ctx.fillText(ai.score, (canvas.width / 4) * 3, 60);
        }

        // --- Boucle de jeu principale ---
        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // Lancement du jeu
        gameLoop();
    </script>
</body>
</html>
