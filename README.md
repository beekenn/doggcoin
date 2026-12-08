# doggcoin
public
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DoggCoin</title>
    <script src="https://telegram.org"></script>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            margin: 0;
            padding: 0;
            background: radial-gradient(circle at center, #2b2d42 0%, #12131c 100%);
            color: #ffffff;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            height: 100vh;
            overflow: hidden;
        }
        .header {
            margin-top: 30px;
            text-align: center;
        }
        .title {
            font-size: 16px;
            color: #8d99ae;
            letter-spacing: 2px;
            text-transform: uppercase;
        }
        .score-container {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            margin-top: 10px;
        }
        .score {
            font-size: 48px;
            font-weight: 800;
            color: #ffd166;
            text-shadow: 0 4px 15px rgba(255, 209, 102, 0.3);
        }
        .coin-wrapper {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .coin-btn {
            width: 240px;
            height: 240px;
            border-radius: 50%;
            background: linear-gradient(145deg, #ffbe0b, #fb5607);
            border: 8px solid #ffd166;
            box-shadow: 0 15px 35px rgba(251, 86, 7, 0.4), inset 0 0 20px rgba(255, 255, 255, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 110px;
            cursor: pointer;
            transition: transform 0.08s ease;
        }
        .coin-btn:active {
            transform: scale(0.93);
        }
        .floating-text {
            position: absolute;
            font-size: 28px;
            font-weight: bold;
            color: #ffffff;
            pointer-events: none;
            animation: floatUp 0.8s ease-out forwards;
            text-shadow: 0 2px 5px rgba(0,0,0,0.5);
        }
        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0) scale(1); }
            100% { opacity: 0; transform: translateY(-90px) scale(1.2); }
        }
        .footer {
            width: 85%;
            max-width: 400px;
            margin-bottom: 40px;
        }
        .energy-info {
            display: flex;
            justify-content: space-between;
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 8px;
        }
        .progress-bar {
            width: 100%;
            height: 14px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            width: 100%;
            background: linear-gradient(90deg, #ffbe0b, #fb5607);
            transition: width 0.2s ease;
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="title">DoggCoin Balance</div>
        <div class="score-container">
            <span style="font-size: 36px;">🪙</span>
            <span class="score" id="score">0</span>
        </div>
    </div>

    <div class="coin-wrapper" id="coinWrapper">
        <div class="coin-btn" id="coinBtn">🐶</div>
    </div>

    <div class="footer">
        <div class="energy-info">
            <span>⚡ Энергия</span>
            <span id="energyText">1000 / 1000</span>
        </div>
        <div class="progress-bar">
            <div class="progress-fill" id="energyBar"></div>
        </div>
    </div>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand(); // Разворачивает игру на весь экран в Telegram

        let score = parseInt(localStorage.getItem('dogg_score')) || 0;
        let energy = parseInt(localStorage.getItem('dogg_energy')) || 1000;
        const maxEnergy = 1000;
        const tapPower = 1;

        const scoreEl = document.getElementById('score');
        const energyTextEl = document.getElementById('energyText');
        const energyBarEl = document.getElementById('energyBar');
        const coinBtn = document.getElementById('coinBtn');
        const coinWrapper = document.getElementById('coinWrapper');

        function updateUI() {
            scoreEl.textContent = score.toLocaleString('ru-RU');
            energyTextEl.textContent = `${energy} / ${maxEnergy}`;
            energyBarEl.style.width = `${(energy / maxEnergy) * 100}%`;
        }

        function saveProgress() {
            localStorage.setItem('dogg_score', score);
            localStorage.setItem('dogg_energy', energy);
        }

        coinBtn.addEventListener('pointerdown', (e) => {
            if (energy >= tapPower) {
                score += tapPower;
                energy -= tapPower;
                updateUI();
                saveProgress();

                // Вибрация при нажатии в Telegram
                if (tg.HapticFeedback) {
                    tg.HapticFeedback.impactOccurred('light');
                }

                // Всплывающая цифра +1
                const floatEl = document.createElement('div');
                floatEl.className = 'floating-text';
                floatEl.textContent = `+${tapPower}`;
                
                const rect = coinWrapper.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                
                floatEl.style.left = `${x - 15}px`;
                floatEl.style.top = `${y - 20}px`;
                
                coinWrapper.appendChild(floatEl);
                setTimeout(() => floatEl.remove(), 800);
            }
        });

        // Восстановление 1 единицы энергии каждую секунду
        setInterval(() => {
            if (energy < maxEnergy) {
                energy = Math.min(maxEnergy, energy + 1);
                updateUI();
                saveProgress();
            }
        }, 1000);

        updateUI();
    </script>
</body>
</html>
