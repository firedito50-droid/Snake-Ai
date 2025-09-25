<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Snake Game - Kontrol Geser (Kecepatan Dapat Diatur)</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }
        
        .game-container {
            position: relative;
            width: 90vw;
            max-width: 500px;
            text-align: center;
        }
        
        .header {
            margin-bottom: 20px;
            color: #fff;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            background: linear-gradient(to right, #00ff00, #00cc00, #009900);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            margin-bottom: 10px;
        }
        
        .score-container {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 20px;
            padding: 12px 25px;
            display: inline-block;
            margin-bottom: 15px;
            backdrop-filter: blur(5px);
        }
        
        .score {
            font-size: 2rem;
            color: #00ff00;
            font-weight: bold;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
        }
        
        canvas {
            background: #0a0a0a;
            border: 3px solid #00cc00;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7),
                        inset 0 0 20px rgba(0, 255, 0, 0.2);
            display: block;
            margin: 0 auto;
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }
        
        .control-btn {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: rgba(0, 0, 0, 0.4);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.8rem;
            color: #00ff00;
            border: 2px solid #00cc00;
            cursor: pointer;
            transition: all 0.2s;
            backdrop-filter: blur(5px);
        }
        
        .control-btn:hover, .control-btn:active {
            transform: scale(1.1);
            background: rgba(0, 0, 0, 0.6);
        }
        
        .start-button {
            padding: 15px 40px;
            font-size: 1.5rem;
            background: linear-gradient(to right, #00cc00, #009900);
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            margin-top: 25px;
            transition: all 0.3s;
            font-weight: bold;
            letter-spacing: 1px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.4);
        }
        
        .start-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.5);
            background: linear-gradient(to right, #00ff00, #00cc00);
        }
        
        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.8);
            color: #ff0000;
            font-size: 3rem;
            padding: 20px 40px;
            border-radius: 20px;
            display: none;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.7);
            z-index: 10;
            border: 2px solid #ff0000;
        }
        
        .instructions {
            margin-top: 25px;
            color: rgba(255, 255, 255, 0.7);
            font-size: 1.1rem;
            line-height: 1.5;
        }
        
        .speed-control {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin-top: 10px;
            color: white;
        }
        
        .speed-label {
            font-size: 1.1rem;
        }
        
        .speed-slider {
            width: 150px;
            height: 8px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 4px;
            overflow: hidden;
        }
        
        .speed-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #00cc00;
            cursor: pointer;
        }
        
        @media (max-width: 400px) {
            h1 {
                font-size: 2.2rem;
            }
            
            .score {
                font-size: 1.6rem;
            }
            
            .control-btn {
                width: 60px;
                height: 60px;
                font-size: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <div class="header">
            <h1>SNAKE GAME</h1>
            <p class="subtitle">Geser layar atau gunakan tombol arah untuk menggerakkan ular</p>
        </div>
        
        <div class="score-container">
            <div class="score">Skor: 0</div>
        </div>
        
        <canvas id="gameCanvas" width="400" height="400"></canvas>
        
        <div class="speed-control">
            <span class="speed-label">Kecepatan:</span>
            <input type="range" min="50" max="200" value="200" class="speed-slider" id="speedSlider">
            <span id="speedValue">200 ms</span>
        </div>
        
        <div class="controls">
            <div class="control-btn" data-dir="up">↑</div>
            <div class="control-btn" data-dir="left">←</div>
            <div class="control-btn" data-dir="right">→</div>
            <div class="control-btn" data-dir="down">↓</div>
        </div>
        
        <button class="start-button">Mulai Permainan</button>
        <div class="game-over">GAME OVER!</div>
        
        <div class="instructions">
            <p>• Gesek layar untuk menggerakkan ular</p>
            <p>• Makan makanan untuk mendapatkan poin</p>
            <p>• Hindari menabrak dinding atau tubuh ular sendiri</p>
        </div>
    </div>

    <script>
        // Inisialisasi elemen DOM
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.querySelector('.score');
        const startButton = document.querySelector('.start-button');
        const gameOverElement = document.querySelector('.game-over');
        const controlButtons = document.querySelectorAll('.control-btn');
        const speedSlider = document.getElementById('speedSlider');
        const speedValue = document.getElementById('speedValue');

        // Variabel permainan
        let snake = [];
        let food = {};
        let direction = { dx: 0, dy: 0 };
        let score = 0;
        let gameRunning = false;
        let gameLoop;
        let touchStartX = 0;
        let touchStartY = 0;
        let gameSpeed = 200; // Default kecepatan (200ms)
        const SWIPE_THRESHOLD = 30;
        const gridSize = 20;
        const tileCount = canvas.width / gridSize;

        // Fungsi untuk menginisialisasi permainan
        function initGame() {
            // Reset ular ke posisi awal
            snake = [
                { x: 10, y: 10 }
            ];
            
            // Mulai bergerak ke kanan
            direction = { dx: 1, dy: 0 };
            
            // Reset skor
            score = 0;
            scoreElement.textContent = `Skor: ${score}`;
            
            // Generate makanan pertama
            generateFood();
            
            // Mulai permainan
            gameRunning = true;
            gameOverElement.style.display = 'none';
            
            // Hentikan loop lama jika ada
            if (gameLoop) clearInterval(gameLoop);
            
            // Mulai loop permainan dengan kecepatan yang dipilih
            gameLoop = setInterval(main, gameSpeed);
        }

        // Fungsi untuk menghasilkan makanan di posisi acak
        function generateFood() {
            food = {
                x: Math.floor(Math.random() * tileCount),
                y: Math.floor(Math.random() * tileCount)
            };
            
            // Pastikan makanan tidak tumpang tindih dengan ular
            for (let i = 0; i < snake.length; i++) {
                if (snake[i].x === food.x && snake[i].y === food.y) {
                    generateFood(); // Rekursi jika posisi tumpang tindih
                    return;
                }
            }
        }

        // Fungsi untuk menggambar permainan
        function drawGame() {
            // Clear canvas dengan efek gradient
            const gradient = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
            gradient.addColorStop(0, "#0a0a0a");
            gradient.addColorStop(1, "#000a0a");
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Gambar grid halus
            ctx.strokeStyle = 'rgba(0, 255, 0, 0.1)';
            for (let i = 0; i < tileCount; i++) {
                ctx.beginPath();
                ctx.moveTo(i * gridSize, 0);
                ctx.lineTo(i * gridSize, canvas.height);
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(0, i * gridSize);
                ctx.lineTo(canvas.width, i * gridSize);
                ctx.stroke();
            }
            
            // Gambar ular dengan efek
            snake.forEach((segment, index) => {
                // Warna kepala lebih terang
                const segmentColor = index === 0 ? 
                    '#00ff00' : 
                    `hsl(120, 100%, ${70 - (index * 2)}%)`;
                
                // Gambar badan ular
                ctx.fillStyle = segmentColor;
                ctx.fillRect(
                    segment.x * gridSize + 1, 
                    segment.y * gridSize + 1, 
                    gridSize - 2, 
                    gridSize - 2
                );
                
                // Efek glow pada kepala
                if (index === 0) {
                    ctx.shadowColor = 'rgba(0, 255, 0, 0.7)';
                    ctx.shadowBlur = 15;
                    ctx.fillRect(
                        segment.x * gridSize + 1, 
                        segment.y * gridSize + 1, 
                        gridSize - 2, 
                        gridSize - 2
                    );
                    ctx.shadowBlur = 0;
                }
                
                // Mata ular
                if (index === 0) {
                    ctx.fillStyle = '#000';
                    ctx.beginPath();
                    ctx.arc(
                        segment.x * gridSize + gridSize * 0.35,
                        segment.y * gridSize + gridSize * 0.35,
                        gridSize * 0.1,
                        0,
                        Math.PI * 2
                    );
                    ctx.fill();
                    
                    ctx.beginPath();
                    ctx.arc(
                        segment.x * gridSize + gridSize * 0.65,
                        segment.y * gridSize + gridSize * 0.35,
                        gridSize * 0.1,
                        0,
                        Math.PI * 2
                    );
                    ctx.fill();
                }
            });
            
            // Gambar makanan dengan efek 3D
            ctx.fillStyle = '#ff0000';
            ctx.beginPath();
            ctx.arc(
                food.x * gridSize + gridSize / 2,
                food.y * gridSize + gridSize / 2,
                gridSize / 2 - 2,
                0,
                Math.PI * 2
            );
            ctx.fill();
            
            // Efek highlight pada makanan
            ctx.fillStyle = 'rgba(255, 255, 255, 0.5)';
            ctx.beginPath();
            ctx.arc(
                food.x * gridSize + gridSize / 2 - 3,
                food.y * gridSize + gridSize / 2 - 3,
                gridSize / 4,
                0,
                Math.PI * 2
            );
            ctx.fill();
            
            // Bayangan makanan
            ctx.fillStyle = 'rgba(0, 0, 0, 0.2)';
            ctx.beginPath();
            ctx.arc(
                food.x * gridSize + gridSize / 2 + 2,
                food.y * gridSize + gridSize / 2 + 2,
                gridSize / 4,
                0,
                Math.PI * 2
            );
            ctx.fill();
        }

        // Fungsi untuk menggerakkan ular
        function moveSnake() {
            // Membuat kepala baru
            const head = {
                x: snake[0].x + direction.dx,
                y: snake[0].y + direction.dy
            };
            
            // Periksa tabrakan dengan dinding
            if (head.x < 0 || head.x >= tileCount || head.y < 0 || head.y >= tileCount) {
                gameOver();
                return;
            }
            
            // Periksa tabrakan dengan tubuh sendiri
            for (let i = 0; i < snake.length; i++) {
                if (snake[i].x === head.x && snake[i].y === head.y) {
                    gameOver();
                    return;
                }
            }
            
            // Tambahkan kepala baru
            snake.unshift(head);
            
            // Periksa apakah makanan dimakan
            if (head.x === food.x && head.y === food.y) {
                score += 10;
                scoreElement.textContent = `Skor: ${score}`;
                generateFood();
            } else {
                // Jika tidak makan, hapus ekor
                snake.pop();
            }
        }

        // Fungsi untuk akhir permainan
        function gameOver() {
            gameRunning = false;
            clearInterval(gameLoop);
            gameOverElement.style.display = 'block';
            
            // Efek getar
            let count = 0;
            const interval = setInterval(() => {
                gameOverElement.style.transform = count % 2 === 0 ? 
                    'translate(-50%, -50%) scale(1.05)' : 
                    'translate(-50%, -50%)';
                count++;
                if (count > 4) clearInterval(interval);
            }, 100);
        }

        // Loop utama permainan
        function main() {
            if (!gameRunning) return;
            moveSnake();
            drawGame();
        }

        // Tangani input keyboard
        function handleKeydown(e) {
            if (!gameRunning) return;
            
            e.preventDefault();
            
            switch (e.key) {
                case 'ArrowUp':
                    if (direction.dy !== 1) {
                        direction = { dx: 0, dy: -1 };
                    }
                    break;
                case 'ArrowDown':
                    if (direction.dy !== -1) {
                        direction = { dx: 0, dy: 1 };
                    }
                    break;
                case 'ArrowLeft':
                    if (direction.dx !== 1) {
                        direction = { dx: -1, dy: 0 };
                    }
                    break;
                case 'ArrowRight':
                    if (direction.dx !== -1) {
                        direction = { dx: 1, dy: 0 };
                    }
                    break;
            }
        }

        // Tangani gesekan layar
        function handleTouchStart(e) {
            touchStartX = e.touches[0].clientX;
            touchStartY = e.touches[0].clientY;
            e.preventDefault();
        }

        function handleTouchEnd(e) {
            if (!gameRunning) return;
            
            const touchEndX = e.changedTouches[0].clientX;
            const touchEndY = e.changedTouches[0].clientY;
            
            const diffX = touchEndX - touchStartX;
            const diffY = touchEndY - touchStartY;
            
            // Tentukan arah gesekan
            let newDx = 0;
            let newDy = 0;
            
            if (Math.abs(diffX) > Math.abs(diffY) && Math.abs(diffX) > SWIPE_THRESHOLD) {
                newDx = diffX > 0 ? 1 : -1;
            } else if (Math.abs(diffY) > SWIPE_THRESHOLD) {
                newDy = diffY > 0 ? 1 : -1;
            }
            
            // Periksa apakah arah baru valid (bukan berlawanan)
            if (newDx !== 0 && newDx !== -direction.dx) {
                direction = { dx: newDx, dy: 0 };
            } else if (newDy !== 0 && newDy !== -direction.dy) {
                direction = { dx: 0, dy: newDy };
            }
            
            e.preventDefault();
        }

        // Tangani tombol kontrol
        controlButtons.forEach(button => {
            button.addEventListener('click', function() {
                if (!gameRunning) return;
                
                const dir = this.getAttribute('data-dir');
                switch (dir) {
                    case 'up':
                        if (direction.dy !== 1) direction = { dx: 0, dy: -1 };
                        break;
                    case 'down':
                        if (direction.dy !== -1) direction = { dx: 0, dy: 1 };
                        break;
                    case 'left':
                        if (direction.dx !== 1) direction = { dx: -1, dy: 0 };
                        break;
                    case 'right':
                        if (direction.dx !== -1) direction = { dx: 1, dy: 0 };
                        break;
                }
            });
        });

        // Update kecepatan saat slider digeser
        speedSlider.addEventListener('input', function() {
            gameSpeed = parseInt(this.value);
            speedValue.textContent = `${gameSpeed} ms`;
            
            // Perbarui kecepatan game jika sedang berjalan
            if (gameRunning) {
                clearInterval(gameLoop);
                gameLoop = setInterval(main, gameSpeed);
            }
        });

        // Event listeners
        startButton.addEventListener('click', initGame);
        document.addEventListener('keydown', handleKeydown);
        canvas.addEventListener('touchstart', handleTouchStart, { passive: false });
        canvas.addEventListener('touchend', handleTouchEnd, { passive: false });

        // Inisialisasi nilai slider
        speedValue.textContent = `${gameSpeed} ms`;

        // Gambar awal
        drawGame();
    </script>
</body>
</html>
