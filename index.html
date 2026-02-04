// Your JavaScript code here
const player = document.getElementById("player");
const game = document.getElementById("game");

let isJumping = false;
let playerBottom = 50;
let gameOver = false;

function jump() {
    if (isJumping || gameOver) return;
    isJumping = true;

    let upInterval = setInterval(() => {
        if (playerBottom >= 250) {
            clearInterval(upInterval);
            let downInterval = setInterval(() => {
                if (playerBottom <= 50) {
                    clearInterval(downInterval);
                    isJumping = false;
                }
                playerBottom -= 10;
                player.style.bottom = playerBottom + "px";
            }, 20);
        }
        playerBottom += 10;
        player.style.bottom = playerBottom + "px";
    }, 20);
}

// Saut avec espace ou clic
document.addEventListener("keydown", (e) => { if (e.code === "Space") jump(); });
document.addEventListener("click", jump);

// Création des obstacles
function createObstacle() {
    if (gameOver) return;

    const obstacle = document.createElement("img");
    obstacle.classList.add("obstacle");

    // Obstacles aléatoires : barrière ou ballon
    if (Math.random() > 0.5) {
        obstacle.src = "data:image/jpeg;base64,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";
        obstacle.style.height = "50px";
    } else {
        obstacle.src = "https://upload.wikimedia.org/wikipedia/commons/7/7a/Basketball.png";
        obstacle.style.height = "50px";
    }

    obstacle.style.right = "-60px";
    game.appendChild(obstacle);

    let obstaclePos = -60;
    let moveInterval = setInterval(() => {
        if (gameOver) { clearInterval(moveInterval); obstacle.remove(); return; }

        obstaclePos += 10;
        obstacle.style.right = obstaclePos + "px";

        // Collision
        if (
            obstaclePos > window.innerWidth - 150 &&
            obstaclePos < window.innerWidth - 50 &&
            playerBottom < 100
        ) {
            gameOver = true;
            showGameOver();
        }

        if (obstaclePos > window.innerWidth + 60) {
            clearInterval(moveInterval);
            obstacle.remove();
        }
    }, 20);

    setTimeout(createObstacle, Math.random() * 2000 + 1500);
}

// Game Over et bouton Rejouer
function showGameOver() {
    const msg = document.createElement("div");
    msg.innerText = "GAME OVER";
    msg.style.position = "absolute";
    msg.style.top = "40%";
    msg.style.left = "50%";
    msg.style.transform = "translate(-50%, -50%)";
    msg.style.fontSize = "50px";
    msg.style.color = "red";
    msg.style.fontWeight = "bold";
    game.appendChild(msg);

    const btn = document.createElement("button");
    btn.innerText = "Rejouer";
    btn.style.position = "absolute";
    btn.style.top = "55%";
    btn.style.left = "50%";
    btn.style.transform = "translate(-50%, -50%)";
    btn.style.fontSize = "30px";
    btn.style.padding = "10px 20px";
    btn.style.cursor = "pointer";
    game.appendChild(btn);

    btn.addEventListener("click", () => { window.location.reload(); });
}

// Démarrer le jeu
createObstacle();
