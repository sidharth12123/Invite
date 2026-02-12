<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine's Day Invite - Hugguland 💕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            padding: 20px;
        }

        .falling-hearts {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            width: 30px;
            height: 30px;
            opacity: 0.6;
            animation: fall linear infinite;
            font-size: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        .container {
            background: white;
            border-radius: 20px;
            padding: 60px 40px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 600px;
            position: relative;
            z-index: 2;
            animation: slideIn 0.8s ease-out;
            max-height: 80vh;
            overflow-y: auto;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .main-heart {
            font-size: 80px;
            text-align: center;
            margin-bottom: 20px;
            animation: heartbeat 1.2s ease-in-out infinite;
        }

        @keyframes heartbeat {
            0%, 100% {
                transform: scale(1);
            }
            25% {
                transform: scale(1.1);
            }
            50% {
                transform: scale(1.2);
            }
            75% {
                transform: scale(1.1);
            }
        }

        h1 {
            color: #ff1744;
            font-size: 2.5em;
            margin-bottom: 10px;
            text-align: center;
            animation: fadeInDown 0.8s ease-out;
        }

        .subtitle {
            color: #666;
            font-size: 1.1em;
            text-align: center;
            margin-bottom: 30px;
            animation: fadeInUp 0.8s ease-out 0.2s both;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .content-section {
            display: none;
            animation: fadeIn 0.8s ease-out;
            position: relative;
        }

        .content-section.active {
            display: block;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .content-text {
            color: #333;
            font-size: 1.05em;
            line-height: 1.8;
            margin: 20px 0;
            text-align: center;
            white-space: pre-line;
        }

        /* Creative First Page Styles */
        .welcome-wrapper {
            text-align: center;
        }

        .message-text {
            font-size: 1.1em;
            color: #666;
            margin: 15px 0;
            line-height: 1.6;
            animation: fadeInUp 0.8s ease-out 0.4s both;
        }

        .photo-collage {
            position: relative;
            width: 100%;
            height: 320px;
            margin: 30px 0;
            animation: fadeInUp 0.8s ease-out 0.6s both;
            border-radius: 15px;
            border: 5px solid white;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
            background-color: #f0f0f0;
        }

        .photo-collage img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Heart decorations */
        .heart-deco {
            position: absolute;
            font-size: 2em;
            animation: heart-float 3s ease-in-out infinite;
            z-index: 10;
        }

        .heart-deco-1 {
            top: 20px;
            right: 20px;
            animation-delay: 0s;
        }

        .heart-deco-2 {
            bottom: 40px;
            left: 15px;
            animation-delay: 0.3s;
        }

        .heart-deco-3 {
            top: 50%;
            right: -20px;
            animation-delay: 0.6s;
        }

        @keyframes heart-float {
            0%, 100% {
                transform: translateY(0px) scale(1);
                opacity: 0.7;
            }
            50% {
                transform: translateY(-20px) scale(1.1);
                opacity: 1;
            }
        }

        .creative-subtitle {
            font-size: 1.1em;
            color: #666;
            font-weight: 500;
            margin: 20px 0 10px 0;
            animation: fadeInUp 0.8s ease-out 0.7s both;
            line-height: 1.6;
        }

        .buttons {
            margin-top: 30px;
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            position: relative;
        }

        .proposal-buttons {
            margin-top: 30px;
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            position: relative;
        }

        button {
            padding: 12px 30px;
            font-size: 1em;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .primary-btn {
            background: linear-gradient(135deg, #ff1744, #ff5252);
            color: white;
            box-shadow: 0 5px 15px rgba(255, 23, 68, 0.4);
        }

        .primary-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(255, 23, 68, 0.6);
        }

        .secondary-btn {
            background: #f0f0f0;
            color: #333;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            position: static;
            z-index: 10;
        }

        .secondary-btn:hover {
            background: #e0e0e0;
        }

        .no-btn {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
            position: fixed;
            z-index: 10;
        }

        .no-btn:hover {
            background: linear-gradient(135deg, #764ba2, #667eea);
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.6);
        }

        .next-btn {
            background: linear-gradient(135deg, #ff1744, #ff5252);
            color: white;
            animation: fadeInUp 0.8s ease-out 0.8s both;
        }

        .next-btn:hover {
            transform: scale(1.05);
        }

        .response {
            display: none;
            margin-top: 30px;
            font-size: 1.3em;
            font-weight: bold;
            text-align: center;
            animation: pop 0.5s ease-out;
        }

        @keyframes pop {
            0% {
                transform: scale(0);
                opacity: 0;
            }
            50% {
                transform: scale(1.1);
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        .yes-response {
            color: #ff1744;
        }

        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            pointer-events: none;
            z-index: 3;
        }

        @keyframes confetti-fall {
            to {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }

        .section-title {
            color: #ff1744;
            font-size: 1.5em;
            margin-bottom: 20px;
            text-align: center;
        }

        .info-box {
            background: #f9f9f9;
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            border-left: 4px solid #ff1744;
        }

        .info-box p {
            color: #666;
            margin: 8px 0;
            font-size: 1em;
        }

        .emoji {
            margin-right: 8px;
            font-size: 1.3em;
        }

        .heart-jump {
            position: fixed;
            font-size: 60px;
            pointer-events: none;
            z-index: 9;
            display: none;
        }

        @keyframes heart-bounce {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            25% {
                transform: translateY(-40px) rotate(-10deg);
            }
            50% {
                transform: translateY(-80px) rotate(5deg);
            }
            75% {
                transform: translateY(-40px) rotate(-10deg);
            }
        }

        .heart-jump.active {
            display: block;
            animation: heart-bounce 0.8s ease-in-out;
        }

        /* Page Heart Decorations */
        .page-heart {
            position: absolute;
            font-size: 45px;
            pointer-events: none;
            z-index: 5;
        }

        @keyframes heart-float-deco {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            50% {
                transform: translateY(-15px) rotate(5deg);
            }
        }

        @keyframes heart-wiggle {
            0%, 100% {
                transform: translateX(0) rotate(0deg);
            }
            25% {
                transform: translateX(-5px) rotate(-2deg);
            }
            75% {
                transform: translateX(5px) rotate(2deg);
            }
        }

        @keyframes heart-dance {
            0%, 100% {
                transform: rotate(0deg) scale(1);
            }
            25% {
                transform: rotate(-5deg) scale(1.05);
            }
            50% {
                transform: rotate(5deg) scale(1.1);
            }
            75% {
                transform: rotate(-5deg) scale(1.05);
            }
        }

        .heart-top-left {
            top: 10px;
            left: 10px;
            animation: heart-float-deco 3s ease-in-out infinite;
        }

        .heart-top-right {
            top: 10px;
            right: 10px;
            animation: heart-float-deco 3.5s ease-in-out infinite reverse;
        }

        .heart-bottom-left {
            bottom: 10px;
            left: 10px;
            animation: heart-dance 2.5s ease-in-out infinite;
        }

        .heart-bottom-right {
            bottom: 10px;
            right: 10px;
            animation: heart-wiggle 2.5s ease-in-out infinite reverse;
        }

        @media (max-width: 600px) {
            .container {
                padding: 40px 25px;
            }

            h1 {
                font-size: 2em;
            }

            .main-heart {
                font-size: 60px;
            }

            button {
                padding: 10px 20px;
                font-size: 0.9em;
            }

            .heart-jump {
                font-size: 50px;
            }

            .photo-collage {
                height: 240px;
            }

            .page-heart {
                font-size: 35px;
            }
        }
    </style>
</head>
<body>
    <div class="falling-hearts" id="fallingHearts"></div>
    <div class="heart-jump" id="heart">💖</div>
    <audio id="boinkSound" preload="auto">
        <source src="https://assets.mixkit.co/active_storage/sfx/2869/2869-preview.mp3" type="audio/mpeg">
    </audio>

    <div class="container">
        <!-- SCREEN 1: CREATIVE GREETING WITH PHOTO COLLAGE -->
        <div id="screen1" class="content-section active">
            <div class="page-heart heart-top-left">💕</div>
            <div class="page-heart heart-top-right">💖</div>
            <div class="welcome-wrapper">
                <h1 style="animation: fadeInDown 0.8s ease-out;">Hi Chotiiiii</h1>
                
                <p class="message-text">
                    Sorry for being away for the last 3 weeks 💔
                </p>

                <!-- Photo Collage with Decorations -->
                <div class="photo-collage">
                    <img src="https://i.ibb.co/nNwyz1dp/image.jpg" alt="">
                    <!-- Heart Decorations -->
                    <div class="heart-deco heart-deco-1">💕</div>
                    <div class="heart-deco heart-deco-2">💖</div>
                    <div class="heart-deco heart-deco-3">💗</div>
                </div>

                <p class="creative-subtitle">But trying to make it up with a little something</p>

                <div class="buttons">
                    <button class="next-btn" onclick="showSection('screen2')">Continue →</button>
                </div>
            </div>
            <div class="page-heart heart-bottom-left">💗</div>
            <div class="page-heart heart-bottom-right">💓</div>
        </div>

        <!-- SCREEN 2: MESSAGE -->
        <div id="screen2" class="content-section">
            <div class="page-heart heart-top-left">💕</div>
            <div class="page-heart heart-bottom-right">💖</div>
            <div class="main-heart">💕</div>
            <h2 class="section-title">A Message For You</h2>
            <p class="content-text">
Chotu mera baccha hai, baccha bada shaitan hai, shaitani iski door bhagao, isko apna valentine banao
            </p>
            <div class="buttons">
                <button class="next-btn" onclick="showSection('screen3')">Next →</button>
            </div>
            <div class="page-heart heart-bottom-left">💗</div>
        </div>

        <!-- SCREEN 3: PROPOSAL -->
        <div id="screen3" class="content-section">
            <div class="page-heart heart-top-left">💓</div>
            <div class="page-heart heart-top-right">💕</div>
            <div class="main-heart">💕</div>
            <h2 class="section-title">Will You Be My Valentine?</h2>
            <div class="proposal-buttons">
                <button class="primary-btn" onclick="handleYes()">Yes! 💖</button>
                <button class="no-btn" id="noBtn" onmouseover="moveButtonAndShowHeart()" onmouseout="" ontouchstart="moveButtonAndShowHeart()" onmousemove="moveButtonAndShowHeart()" onclick="moveButtonAndShowHeart(event)">No 💔</button>
            </div>
            <div id="response" class="response"></div>
            <div class="page-heart heart-bottom-left">💖</div>
            <div class="page-heart heart-bottom-right">💗</div>
        </div>

        <!-- SCREEN 4: DETAILS (Shows after Yes) -->
        <div id="screen4" class="content-section">
            <div class="page-heart heart-top-left">💕</div>
            <div class="page-heart heart-top-right">💓</div>
            <div class="main-heart">💕</div>
            <h2 class="section-title">Event Details 🏰</h2>
            
            <div class="info-box">
                <p><span class="emoji">📅</span><strong>Date:</strong> 14th Feb 2026</p>
            </div>

            <div class="info-box">
                <p><span class="emoji">⏰</span><strong>Time:</strong> Full day for princess treatment</p>
            </div>

            <div class="info-box">
                <p><span class="emoji">📍</span><strong>Location:</strong> Hugguland</p>
            </div>

            <div class="info-box">
                <p><span class="emoji">💝</span><strong>What to Expect:</strong> Lots of hugus, kissus, puuchi and less pitti</p>
            </div>
            <div class="page-heart heart-bottom-left">💖</div>
            <div class="page-heart heart-bottom-right">💗</div>
        </div>
    </div>

    <script>
        // Create falling hearts
        function createFallingHearts() {
            const container = document.getElementById('fallingHearts');
            const hearts = ['❤️', '💕', '💖', '💗', '💓', '💞'];
            
            setInterval(() => {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
                heart.style.left = Math.random() * 100 + '%';
                heart.style.animationDuration = (Math.random() * 3 + 5) + 's';
                heart.style.fontSize = (Math.random() * 20 + 20) + 'px';
                container.appendChild(heart);
                
                setTimeout(() => heart.remove(), 8000);
            }, 300);
        }

        // Create confetti
        function createConfetti() {
            const colors = ['#ff1744', '#ff5252', '#ff6e40', '#ffb74d', '#ffd54f', '#ff69b4'];
            for (let i = 0; i < 50; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = Math.random() * 100 + '%';
                confetti.style.top = '0';
                confetti.style.background = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animation = `confetti-fall ${Math.random() * 3 + 3}s ease-out forwards`;
                document.body.appendChild(confetti);
                
                setTimeout(() => confetti.remove(), 5000);
            }
        }

        // Play boink sound
        function playBoinkSound() {
            const sound = document.getElementById('boinkSound');
            sound.currentTime = 0;
            sound.play().catch(err => {
                console.log('Audio playback failed:', err);
            });
        }

        // Move the No button and show heart
        function moveButtonAndShowHeart(event) {
            if (event && event.preventDefault) {
                event.preventDefault();
            }
            
            // Play boink sound
            playBoinkSound();
            
            const noBtn = document.getElementById('noBtn');
            const heart = document.getElementById('heart');
            
            // Move the button to random position
            const randomX = (Math.random() - 0.5) * 200;
            const randomY = (Math.random() - 0.5) * 200;
            noBtn.style.transform = `translate(${randomX}px, ${randomY}px)`;
            
            // Position heart near the button
            const btnRect = noBtn.getBoundingClientRect();
            heart.style.left = (btnRect.left + btnRect.width / 2 - 30) + 'px';
            heart.style.top = (btnRect.top - 80) + 'px';
            
            // Remove active class and re-add it to trigger animation
            heart.classList.remove('active');
            void heart.offsetWidth; // Trigger reflow
            heart.classList.add('active');
            
            // Remove active class after animation
            setTimeout(() => {
                heart.classList.remove('active');
            }, 800);
        }

        // Show section
        function showSection(sectionId) {
            const sections = document.querySelectorAll('.content-section');
            sections.forEach(section => section.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
            
            // Reset No button position when changing sections
            const noBtn = document.getElementById('noBtn');
            if (noBtn) {
                noBtn.style.transform = 'translate(0, 0)';
            }
            
            // Hide heart when changing sections
            const heart = document.getElementById('heart');
            heart.classList.remove('active');
            
            // Clear response message when navigating away
            const response = document.getElementById('response');
            response.style.display = 'none';
            
            // Scroll to top of container
            document.querySelector('.container').scrollIntoView({ behavior: 'smooth' });
        }

        // Handle Yes response
        function handleYes() {
            createConfetti();
            const response = document.getElementById('response');
            response.textContent = '🎉 Yayyyyy, welcome to Huggulanddddd 🎉';
            response.className = 'response yes-response';
            response.style.display = 'block';
            
            // Trigger additional hearts
            for (let i = 0; i < 10; i++) {
                setTimeout(createConfetti, i * 100);
            }
            
            // Show details after 2 seconds
            setTimeout(() => {
                showSection('screen4');
            }, 2000);
        }

        // Initialize
        window.addEventListener('load', createFallingHearts);
    </script>
</body>
</html>
