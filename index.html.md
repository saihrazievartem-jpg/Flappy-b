<!DOCTYPE html>  
<html lang="ru">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Flappy Bird — Улучшенная версия</title>  
    <style>  
        body {  
            margin: 0;  
            overflow: hidden;  
            background: #70c5ce;  
        }  
        canvas {  
            display: block;  
        }  
    </style>  
</head>  
<body>  
    <canvas id="game"></canvas>  
    <script>  
        const canvas = document.getElementById("game");  
        const ctx = canvas.getContext("2d");  
  
        function resize() {  
            canvas.width = window.innerWidth;  
            canvas.height = window.visualViewport ?  
                window.visualViewport.height :  
                window.innerHeight;  
        }  
        resize();  
        window.addEventListener("resize", resize);  
  
        // ===== AUDIO CONTEXT =====  
        let audioCtx = null;  
        function initAudio() {  
            if (!audioCtx) {  
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
            }  
            if (audioCtx.state === 'suspended') {  
                audioCtx.resume();  
            }  
        }  
  
        function playJump() {  
            if (!audioCtx) return;  
            const osc = audioCtx.createOscillator();  
            const gain = audioCtx.createGain();  
            osc.type = 'sine';  
            osc.frequency.setValueAtTime(400, audioCtx.currentTime);  
            osc.frequency.exponentialRampToValueAtTime(800, audioCtx.currentTime + 0.1);  
            gain.gain.setValueAtTime(0.3, audioCtx.currentTime);  
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.15);  
            osc.connect(gain);  
            gain.connect(audioCtx.destination);  
            osc.start(audioCtx.currentTime);  
            osc.stop(audioCtx.currentTime + 0.15);  
        }  
  
        function playScore() {  
            if (!audioCtx) return;  
            const osc = audioCtx.createOscillator();  
            const gain = audioCtx.createGain();  
            osc.type = 'triangle';  
            osc.frequency.setValueAtTime(600, audioCtx.currentTime);  
            osc.frequency.exponentialRampToValueAtTime(1200, audioCtx.currentTime + 0.1);  
            gain.gain.setValueAtTime(0.25, audioCtx.currentTime);  
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.2);  
            osc.connect(gain);  
            gain.connect(audioCtx.destination);  
            osc.start(audioCtx.currentTime);  
            osc.stop(audioCtx.currentTime + 0.2);  
        }  
  
        function playDeath() {  
            if (!audioCtx) return;  
            const osc = audioCtx.createOscillator();  
            const gain = audioCtx.createGain();  
            osc.type = 'sawtooth';  
            osc.frequency.setValueAtTime(300, audioCtx.currentTime);  
            osc.frequency.exponentialRampToValueAtTime(100, audioCtx.currentTime + 0.8);  
            gain.gain.setValueAtTime(0.3, audioCtx.currentTime);  
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.8);  
            osc.connect(gain);  
            gain.connect(audioCtx.destination);  
            osc.start(audioCtx.currentTime);  
            osc.stop(audioCtx.currentTime + 0.8);  
        }  
  
        // ===== ФИЗИКА =====  
        const GRAVITY = 0.25;  
        const JUMP = -4.6;  
  
        // Увеличенная птица  
        const bird = {  
            x: 80,  
            y: 0,  
            v: 0,  
            w: 68,   // была 48, стала больше  
            h: 48    // была 34, стала больше  
        };  
  
        let state = "start";   // start | play | dying | over  
        let score = 0;  
        let bestScore = 0;  
        let frames = 0;  
        let groundOffset = 0;  
        const GROUND_SEGMENT = 200;  
        let speed = 2;                // базовая скорость (будет расти)  
        const BASE_SPEED = 2;  
        const PIPE_SPAWN_INTERVAL = 100;  // расстояние между трубами по горизонтали (было 85, стало больше)  
  
        try {  
            const saved = localStorage.getItem("flappyBestScore");  
            if (saved) bestScore = parseInt(saved);  
        } catch(e) {}  
  
        const pipes = [];  
        const PIPE_WIDTH = 64;  
        const GAP = 260;                // увеличенный вертикальный зазор (было 200, стало 260)  
  
        function spawnPipe() {  
            const min = 50;  
            const max = canvas.height - 150 - GAP;  
            const top = Math.random() * (max - min) + min;  
            pipes.push({  
                x: canvas.width,  
                top: top,  
                passed: false  
            });  
        }  
  
        // Анимация крыльев  
        let wingTimer = 0;  
        let wingFrame = 0;  
  
        // ===== INPUT =====  
        window.addEventListener("mousedown", tap);  
        window.addEventListener("touchstart", tap);  
        window.addEventListener("keydown", function(e) {  
            if (e.code === "Space" || e.code === "ArrowUp") {  
                e.preventDefault();  
                tap();  
            }  
        });  
  
        function tap() {  
            initAudio();  
            if (state === "start") {  
                state = "play";  
                bird.v = JUMP;  
                playJump();  
            } else if (state === "play") {  
                bird.v = JUMP;  
                playJump();  
            } else if (state === "over") {  
                // Перезапуск  
                pipes.length = 0;  
                score = 0;  
                speed = BASE_SPEED;  
                bird.y = canvas.height / 2;  
                bird.v = JUMP;  
                groundOffset = 0;  
                frames = 0;  
                state = "play";  
                playJump();  
            }  
            // в состоянии "dying" клики игнорируются  
        }  
  
        function reset() {  
            pipes.length = 0;  
            score = 0;  
            speed = BASE_SPEED;  
            bird.y = canvas.height / 2;  
            bird.v = 0;  
            groundOffset = 0;  
            frames = 0;  
            state = "start";  
        }  
  
        function update() {  
            // анимация крыльев всегда (даже после смерти)  
            wingTimer++;  
            if (wingTimer > 6) {  
                wingTimer = 0;  
                wingFrame = (wingFrame + 1) % 3;  
            }  
  
            if (state === "play") {  
                frames++;  
                bird.v += GRAVITY;  
                bird.y += bird.v;  
  
                // прокрутка земли  
                groundOffset = (groundOffset + speed) % GROUND_SEGMENT;  
  
                // спавн труб с увеличенным интервалом  
                if (frames % PIPE_SPAWN_INTERVAL === 0) {  
                    spawnPipe();  
                }  
  
                // Движение труб и проверка столкновений  
                for (let i = pipes.length - 1; i >= 0; i--) {  
                    const p = pipes[i];  
                    p.x -= speed;  
                    if (!p.passed && p.x + PIPE_WIDTH < bird.x) {  
                        p.passed = true;  
                        score++;  
                        playScore();  
  
                        // Увеличение сложности каждые 5 очков  
                        if (score % 5 === 0) {  
                            speed = Math.min(BASE_SPEED + Math.floor(score / 5) * 0.15, 4.5);  
                        }  
                    }  
                    if (p.x + PIPE_WIDTH < 0) {  
                        pipes.splice(i, 1);  
                    }  
  
                    // Столкновение с трубой  
                    if (  
                        bird.x < p.x + PIPE_WIDTH &&  
                        bird.x + bird.w > p.x &&  
                        (  
                            bird.y < p.top ||  
                            bird.y + bird.h > p.top + GAP  
                        )  
                    ) {  
                        die();  
                    }  
                }  
  
                // Столкновение с землёй  
                if (bird.y + bird.h >= canvas.height - 100) {  
                    die();  
                }  
                // Потолок  
                if (bird.y < 0) {  
                    bird.y = 0;  
                    bird.v = 0;  
                }  
            }  
            else if (state === "dying") {  
                // Птица падает, всё остальное замирает  
                bird.v += GRAVITY;  
                bird.y += bird.v;  
                // Когда птица полностью ушла за экран, показываем Game Over  
                if (bird.y > canvas.height + bird.h) {  
                    state = "over";  
                    if (score > bestScore) {  
                        bestScore = score;  
                        try {  
                            localStorage.setItem("flappyBestScore", bestScore);  
                        } catch(e) {}  
                    }  
                }  
            }  
        }  
  
        function die() {  
            if (state !== "play") return;  
            state = "dying";  
            playDeath();  
            // даём небольшой начальный импульс вниз  
            bird.v = 2;  
            // рекорд сохраним только после падения за экран (в update)  
        }  
  
        // ===== ОТРИСОВКА =====  
  
        function drawSky() {  
            const grad = ctx.createLinearGradient(0, 0, 0, canvas.height);  
            grad.addColorStop(0, "#87CEEB");  
            grad.addColorStop(1, "#E0F7FA");  
            ctx.fillStyle = grad;  
            ctx.fillRect(0, 0, canvas.width, canvas.height);  
  
            ctx.fillStyle = "rgba(255, 255, 255, 0.9)";  
            drawCloud(120, 60, 0.8);  
            drawCloud(400, 130, 0.6);  
            drawCloud(650, 40, 0.7);  
            drawCloud(850, 110, 0.5);  
        }  
  
        function drawCloud(x, y, scale) {  
            ctx.save();  
            ctx.translate(x, y);  
            ctx.scale(scale, scale);  
            ctx.beginPath();  
            ctx.ellipse(0, 0, 45, 30, 0, 0, Math.PI * 2);  
            ctx.ellipse(35, -10, 35, 25, 0, 0, Math.PI * 2);  
            ctx.ellipse(-35, -5, 35, 25, 0, 0, Math.PI * 2);  
            ctx.ellipse(20, 15, 40, 25, 0, 0, Math.PI * 2);  
            ctx.ellipse(-20, 15, 40, 25, 0, 0, Math.PI * 2);  
            ctx.fill();  
            ctx.restore();  
        }  
  
        // Трубы теперь меняют цвет в зависимости от счёта  
        function getPipeColors() {  
            if (score < 5) {  
                return { main: ['#81C784', '#4CAF50', '#2E7D32', '#1B5E20'], rim: '#388E3C', highlight: '#81C784' };  
            } else if (score < 10) {  
                return { main: ['#64B5F6', '#42A5F5', '#1E88E5', '#1565C0'], rim: '#0D47A1', highlight: '#90CAF9' };  
            } else if (score < 15) {  
                return { main: ['#CE93D8', '#AB47BC', '#8E24AA', '#6A1B9A'], rim: '#4A148C', highlight: '#E1BEE7' };  
            } else {  
                return { main: ['#FFB74D', '#FF9800', '#F57C00', '#E65100'], rim: '#BF360C', highlight: '#FFE0B2' };  
            }  
        }  
  
        function drawMarioPipe(pipeX, pipeTop, isTop) {  
            const pipeW = PIPE_WIDTH;  
            const rimHeight = 10;  
            const rimExtra = 8;  
            const colors = getPipeColors();  
  
            ctx.save();  
            let pipeY, pipeH;  
            if (isTop) {  
                pipeY = 0;  
                pipeH = pipeTop;  
            } else {  
                pipeY = pipeTop + GAP;  
                pipeH = canvas.height - pipeY;  
            }  
  
            const grad = ctx.createLinearGradient(pipeX, 0, pipeX + pipeW, 0);  
            grad.addColorStop(0, colors.main[0]);  
            grad.addColorStop(0.2, colors.main[1]);  
            grad.addColorStop(0.8, colors.main[2]);  
            grad.addColorStop(1, colors.main[3]);  
            ctx.fillStyle = grad;  
  
            if (isTop) {  
                ctx.fillRect(pipeX, 0, pipeW, pipeH - rimHeight);  
                ctx.fillStyle = colors.rim;  
                ctx.fillRect(pipeX - rimExtra, pipeTop - rimHeight, pipeW + rimExtra * 2, rimHeight);  
                ctx.fillStyle = colors.highlight;  
                ctx.fillRect(pipeX - rimExtra, pipeTop - rimHeight, pipeW + rimExtra * 2, 3);  
            } else {  
                ctx.fillRect(pipeX, pipeY + rimHeight, pipeW, pipeH - rimHeight);  
                ctx.fillStyle = colors.rim;  
                ctx.fillRect(pipeX - rimExtra, pipeY, pipeW + rimExtra * 2, rimHeight);  
                ctx.fillStyle = colors.highlight;  
                ctx.fillRect(pipeX - rimExtra, pipeY, pipeW + rimExtra * 2, 3);  
            }  
  
            ctx.restore();  
        }  
  
        function drawGround() {  
            const groundY = canvas.height - 100;  
            ctx.save();  
            ctx.translate(-groundOffset, 0);  
  
            for (let x = -GROUND_SEGMENT; x < canvas.width + GROUND_SEGMENT * 2; x += GROUND_SEGMENT) {  
                ctx.fillStyle = "#4CAF50";  
                ctx.fillRect(x, groundY, GROUND_SEGMENT, 15);  
                ctx.fillStyle = "#2E7D32";  
                for (let j = 0; j < GROUND_SEGMENT; j += 20) {  
                    ctx.beginPath();  
                    ctx.moveTo(x + j, groundY);  
                    ctx.lineTo(x + j + 10, groundY - 8);  
                    ctx.lineTo(x + j + 20, groundY);  
                    ctx.fill();  
                }  
                ctx.fillStyle = "#8B5A2B";  
                ctx.fillRect(x, groundY + 15, GROUND_SEGMENT, 85);  
                ctx.fillStyle = "#6B4226";  
                for (let j = 0; j < GROUND_SEGMENT; j += 50) {  
                    ctx.beginPath();  
                    ctx.arc(x + j + 25, groundY + 40, 8, 0, Math.PI * 2);  
                    ctx.fill();  
                }  
            }  
            ctx.restore();  
        }  
  
        // ===== ПИКСЕЛЬНАЯ ПТИЦА (увеличенная) =====  
        function drawPixelBird() {  
            ctx.save();  
            ctx.translate(bird.x + bird.w / 2, bird.y + bird.h / 2);  
  
            let angle;  
            if (state === "dying") {  
                angle = Math.PI / 2;   // клювом вниз при падении  
            } else {  
                angle = Math.max(-0.5, Math.min(1.0, bird.v * 0.25));  
            }  
            ctx.rotate(angle);  
  
            const s = bird.w / 16; // масштаб одного пикселя (птица стала крупнее)  
  
            function px(x, y, color) {  
                ctx.fillStyle = color;  
                ctx.fillRect(x * s - bird.w / 2, y * s - bird.h / 2, s, s);  
            }  
  
            const B = "#000000";  
            const Y = "#F4D03F";  
            const LY = "#F9E79F";  
            const O = "#E67E22";  
            const R = "#E74C3C";  
            const W = "#FFFFFF";  
  
            // тело  
            px(4,4,Y); px(5,4,Y); px(6,4,Y); px(7,4,Y);  
            px(3,5,Y); px(4,5,Y); px(5,5,Y); px(6,5,Y); px(7,5,Y);  
            px(3,6,Y); px(4,6,Y); px(5,6,Y); px(6,6,Y); px(7,6,Y);  
            px(4,7,Y); px(5,7,Y); px(6,7,Y);  
  
            // брюхо  
            px(4,7,LY); px(5,7,LY); px(6,7,LY);  
  
            // глаз  
            px(7,3,W);  
            px(7,4,W);  
  
            // клюв  
            px(8,5,O);  
            px(9,5,O);  
            px(8,6,R);  
            px(9,6,R);  
  
            // хвост  
            px(2,5,Y);  
            px(2,6,Y);  
  
            // контур  
            px(4,3,B); px(5,3,B); px(6,3,B);  
            px(3,4,B); px(7,4,B);  
            px(2,5,B); px(8,5,B);  
            px(2,6,B); px(8,6,B);  
            px(3,7,B); px(7,7,B);  
  
            // крыло (анимация)  
            if (wingFrame === 0) {  
                px(3,3,Y); px(4,3,Y); px(5,3,Y);  
                px(3,4,Y);  
                px(2,3,B); px(6,3,B);  
                px(2,4,B);  
            } else if (wingFrame === 1) {  
                px(3,5,Y); px(4,5,Y); px(5,5,Y); px(6,5,Y);  
                px(3,6,Y); px(4,6,Y); px(5,6,Y); px(6,6,Y);  
                px(2,5,B); px(7,5,B);  
                px(2,6,B); px(7,6,B);  
                px(3,7,B); px(6,7,B);  
            } else {  
                px(3,7,Y); px(4,7,Y); px(5,7,Y);  
                px(3,8,Y); px(4,8,Y); px(5,8,Y);  
                px(2,7,B); px(6,7,B);  
                px(2,8,B); px(6,8,B);  
                px(3,9,B); px(5,9,B);  
            }  
  
            ctx.restore();  
        }  
  
        function drawUI() {  
            if (state === "play" || state === "dying" || state === "over") {  
                ctx.font = 'bold 26px "Courier New", monospace';  
                ctx.textAlign = 'right';  
                ctx.strokeStyle = 'white';  
                ctx.lineWidth = 3;  
                ctx.strokeText(score.toString(), canvas.width - 20, 50);  
                ctx.fillStyle = '#535353';  
                ctx.fillText(score.toString(), canvas.width - 20, 50);  
                ctx.textAlign = 'start';  
            }  
  
            if (state === "start") {  
                ctx.fillStyle = "rgba(0, 0, 0, 0.5)";  
                ctx.fillRect(0, 0, canvas.width, canvas.height);  
  
                ctx.fillStyle = "white";  
                ctx.font = "bold 52px Arial";  
                ctx.textAlign = "center";  
                ctx.fillText("Flappy Bird", canvas.width / 2, canvas.height / 2 - 80);  
  
                ctx.font = "24px Arial";  
                ctx.fillText("Рекорд: " + bestScore, canvas.width / 2, canvas.height / 2 - 30);  
  
                ctx.fillStyle = "#4CAF50";  
                ctx.fillRect(canvas.width / 2 - 80, canvas.height / 2 + 10, 160, 60);  
                ctx.fillStyle = "white";  
                ctx.font = "bold 30px Arial";  
                ctx.fillText("ИГРАТЬ", canvas.width / 2, canvas.height / 2 + 48);  
                ctx.textAlign = "start";  
            }  
  
            if (state === "over") {  
                ctx.fillStyle = "rgba(0, 0, 0, 0.6)";  
                ctx.fillRect(0, 0, canvas.width, canvas.height);  
  
                ctx.fillStyle = "white";  
                ctx.font = "bold 48px Arial";  
                ctx.textAlign = "center";  
                ctx.fillText("ИГРА ОКОНЧЕНА", canvas.width / 2, canvas.height / 2 - 60);  
  
                ctx.font = "32px Arial";  
                ctx.fillText("Счёт: " + score, canvas.width / 2, canvas.height / 2 - 10);  
                ctx.fillText("Лучший: " + bestScore, canvas.width / 2, canvas.height / 2 + 30);  
  
                ctx.fillStyle = "#E85D3A";  
                ctx.fillRect(canvas.width / 2 - 80, canvas.height / 2 + 60, 160, 60);  
                ctx.fillStyle = "white";  
                ctx.font = "bold 28px Arial";  
                ctx.fillText("ЗАНОВО", canvas.width / 2, canvas.height / 2 + 98);  
                ctx.textAlign = "start";  
            }  
        }  
  
        function draw() {  
            ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
            drawSky();  
  
            pipes.forEach(p => {  
                drawMarioPipe(p.x, p.top, true);  
                drawMarioPipe(p.x, p.top, false);  
            });  
  
            drawGround();  
            drawPixelBird();  
            drawUI();  
        }  
  
        function loop() {  
            update();  
            draw();  
            requestAnimationFrame(loop);  
        }  
  
        reset();  
        loop();  
    </script>  
</body>  
</html>  
