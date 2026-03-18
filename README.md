<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VANZS STORE | Official Bio</title>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #050505;
            --accent-red: #ff0000;
            --box-bg: rgba(13, 17, 23, 0.9);
            --border-color: #30363d;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Courier New', Courier, monospace;
        }

        body {
            background-color: var(--bg-dark);
            color: white;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            overflow-x: hidden;
            padding: 50px 20px;
        }

        /* --- BACKGROUND ANIMASI --- */
        #bg-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        /* --- HEADER --- */
        .header-box {
            text-align: center;
            margin-bottom: 30px;
            width: 100%;
            max-width: 450px;
            border-top: 2px solid white;
            border-bottom: 2px solid white;
            padding: 15px 0;
            background: rgba(0,0,0,0.5);
        }

        .header-box h1 {
            font-size: 2.5rem;
            letter-spacing: 8px;
            text-shadow: 0 0 10px var(--accent-red), 0 0 20px var(--accent-red);
        }

        /* --- CONTAINER UTAMA --- */
        .main-card {
            background: var(--box-bg);
            width: 100%;
            max-width: 450px;
            border-radius: 40px;
            padding: 35px 25px;
            border: 1px solid var(--border-color);
            box-shadow: 0 0 40px rgba(255, 0, 0, 0.1);
            backdrop-filter: blur(10px);
            z-index: 1;
        }

        .label {
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            color: #8b949e;
            letter-spacing: 3px;
            margin: 25px 0 15px 0;
        }

        .label::before, .label::after {
            content: "";
            height: 1px;
            width: 40px;
            background: var(--border-color);
            margin: 0 15px;
        }

        /* --- BUTTONS --- */
        .link-item {
            display: block;
            width: 100%;
            padding: 16px;
            margin-bottom: 12px;
            text-align: center;
            background: transparent;
            border: 1px solid var(--border-color);
            border-radius: 12px;
            color: white;
            text-decoration: none;
            font-weight: bold;
            font-size: 0.9rem;
            text-transform: uppercase;
            transition: 0.4s;
        }

        .link-item:hover {
            border-color: var(--accent-red);
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.6);
            transform: translateY(-3px);
            color: var(--accent-red);
            background: rgba(255, 0, 0, 0.05);
        }

        .donate-btn {
            border: 1px solid var(--accent-red);
            background: rgba(255, 0, 0, 0.1);
        }

        /* --- QUOTE BOX --- */
        .quote-container {
            margin-top: 30px;
            padding: 20px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            text-align: center;
            font-size: 0.8rem;
            color: #8b949e;
            line-height: 1.6;
            border-left: 3px solid var(--accent-red);
        }

        /* --- MUSIC PLAYER --- */
        #music-player {
            position: fixed;
            bottom: 25px;
            right: 25px;
            width: 50px;
            height: 50px;
            background: black;
            border: 2px solid var(--accent-red);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            z-index: 100;
            box-shadow: 0 0 10px var(--accent-red);
        }

        .rotate { animation: spin 4s linear infinite; }
        @keyframes spin { 100% { transform: rotate(360deg); } }

    </style>
</head>
<body>

    <canvas id="bg-canvas"></canvas>

    <audio id="mySong" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    </audio>
    <div id="music-player" onclick="togglePlay()">🎵</div>

    <div class="header-box" data-aos="zoom-in">
        <h1>VANZS STORE</h1>
    </div>

    <div class="main-card" data-aos="fade-up" data-aos-delay="200">
        
        <div class="label">ALL SOSMED</div>
        <a href="#" class="link-item">SALURAN</a>
        <a href="https://whatsapp.com/channel/0029VbAwr3I8F2p7kLAQ6D46" class="link-item">NOMOR1</a>
        <a href="https://wa.me//6285722900742" class="link-item">WA 1</a>
        <a href="#" class="link-item">WA 2</a>
        <a href="#" class="link-item">TELEGRAM</a>
        <a href="#" class="link-item">TIKTOK</a>
        <a href="#" class="link-item">GRUP</a>

        <div class="label">SUPPORT</div>
        <a href="#" class="link-item donate-btn">DONATE</a>

        <div class="quote-container">
            "Barang siapa yang mempersulit urusan orang lain, maka Allah akan mempersulitnya di hari kiamat"
            <br><br>
            <span style="font-size: 0.7rem; color: #555;">(HR. Muslim, HR. Bukhari no. 7152)</span>
        </div>

    </div>

    <footer style="margin-top: 40px; color: #333; font-size: 0.7rem;">
        &copy; 2026 VANZS STORE OFFICIAL
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        // Inisialisasi Animasi Scroll
        AOS.init();

        // Musik Logic
        var song = document.getElementById("mySong");
        var player = document.getElementById("music-player");
        function togglePlay() {
            if (song.paused) {
                song.play();
                player.classList.add("rotate");
            } else {
                song.pause();
                player.classList.remove("rotate");
            }
        }

        // --- ANIMASI BACKGROUND (PARTIKEL GERAK) ---
        const canvas = document.getElementById('bg-canvas');
        const ctx = canvas.getContext('2d');
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let particlesArray;

        class Particle {
            constructor(x, y, directionX, directionY, size, color) {
                this.x = x;
                this.y = y;
                this.directionX = directionX;
                this.directionY = directionY;
                this.size = size;
                this.color = color;
            }
            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2, false);
                ctx.fillStyle = '#ff0000'; // Warna partikel merah
                ctx.fill();
            }
            update() {
                if (this.x > canvas.width || this.x < 0) this.directionX = -this.directionX;
                if (this.y > canvas.height || this.y < 0) this.directionY = -this.directionY;
                this.x += this.directionX;
                this.y += this.directionY;
                this.draw();
            }
        }

        function init() {
            particlesArray = [];
            let numberOfParticles = (canvas.height * canvas.width) / 9000;
            for (let i = 0; i < numberOfParticles; i++) {
                let size = (Math.random() * 2) + 1;
                let x = (Math.random() * ((innerWidth - size * 2) - (size * 2)) + size * 2);
                let y = (Math.random() * ((innerHeight - size * 2) - (size * 2)) + size * 2);
                let directionX = (Math.random() * 2) - 1;
                let directionY = (Math.random() * 2) - 1;
                let color = '#ff0000';
                particlesArray.push(new Particle(x, y, directionX, directionY, size, color));
            }
        }

        function animate() {
            requestAnimationFrame(animate);
            ctx.clearRect(0, 0, innerWidth, innerHeight);
            for (let i = 0; i < particlesArray.length; i++) {
                particlesArray[i].update();
            }
        }

        init();
        animate();

        window.addEventListener('resize', function(){
            canvas.width = innerWidth;
            canvas.height = innerHeight;
            init();
        });
    </script>
</body>
</html>
