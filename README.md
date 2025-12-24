<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Удержи Шарик | Мобильная и ПК игра</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            touch-action: manipulation;
            -webkit-tap-highlight-color: transparent;
            -webkit-touch-callout: none;
            -webkit-user-select: none;
            user-select: none;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 15px;
            color: white;
            overflow: hidden;
            position: fixed;
            width: 100%;
            height: 100%;
        }
        
        .game-wrapper {
            width: 100%;
            max-width: 800px;
            height: 100%;
            max-height: 900px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .game-container {
            background: rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(20px);
            border-radius: 25px;
            padding: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
            width: 100%;
            height: 100%;
            border: 1px solid rgba(255, 255, 255, 0.18);
            display: flex;
            flex-direction: column;
            position: relative;
        }
        
        .header {
            text-align: center;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 2px solid rgba(255, 255, 255, 0.15);
        }
        
        h1 {
            font-size: clamp(24px, 5vw, 36px);
            margin-bottom: 12px;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.3);
            background: linear-gradient(45deg, #ff9a9e, #fad0c4, #a18cd1, #fbc2eb);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            background-size: 300% 300%;
            animation: gradient 4s ease infinite;
        }
        
        @keyframes gradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        .stats-row {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-bottom: 20px;
        }
        
        .stat-card {
            background: rgba(0, 0, 0, 0.25);
            padding: 15px;
            border-radius: 18px;
            text-align: center;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: transform 0.3s;
        }
        
        .stat-card:hover {
            transform: translateY(-3px);
        }
        
        .stat-label {
            font-size: clamp(12px, 3vw, 14px);
            opacity: 0.85;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }
        
        .stat-value {
            font-size: clamp(24px, 6vw, 32px);
            font-weight: bold;
            color: #ffd166;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .game-area {
            flex: 1;
            position: relative;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 20px;
            overflow: hidden;
            margin-bottom: 20px;
            border: 2px solid rgba(255, 255, 255, 0.1);
        }
        
        #gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.15);
        }
        
        .controls-row {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin-bottom: 20px;
        }
        
        .control-btn {
            padding: 18px 10px;
            border: none;
            border-radius: 16px;
            font-size: clamp(14px, 3vw, 16px);
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            color: white;
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.2);
            position: relative;
            overflow: hidden;
        }
        
        .control-btn::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 5px;
            height: 5px;
            background: rgba(255, 255, 255, 0.4);
            opacity: 0;
            border-radius: 100%;
            transform: scale(1, 1) translate(-50%);
            transform-origin: 50% 50%;
        }
        
        .control-btn:active::after {
            animation: ripple 0.6s ease-out;
        }
        
        @keyframes ripple {
            0% {
                transform: scale(0, 0);
                opacity: 0.5;
            }
            100% {
                transform: scale(40, 40);
                opacity: 0;
            }
        }
        
        .control-btn:hover, .control-btn:active {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }
        
        #restartBtn {
            background: linear-gradient(135deg, #ff416c, #ff4b2b);
        }
        
        #pauseBtn {
            background: linear-gradient(135deg, #11998e, #38ef7d);
        }
        
        #boostBtn {
            background: linear-gradient(135deg, #f7971e, #ffd200);
        }
        
        .difficulty-selector {
            display: flex;
            background: rgba(0, 0, 0, 0.2);
            padding: 12px;
            border-radius: 18px;
            gap: 10px;
            margin-bottom: 20px;
        }
        
        .diff-btn {
            flex: 1;
            padding: 14px 5px;
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 255, 0.2);
            border-radius: 14px;
            color: white;
            font-size: clamp(12px, 3vw, 14px);
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .diff-btn.active {
            background: #6a11cb;
            border-color: #6a11cb;
            box-shadow: 0 5px 15px rgba(106, 17, 203, 0.4);
        }
        
        /* Мобильные элементы управления */
        .mobile-controls {
            display: none;
            position: absolute;
            bottom: 20px;
            left: 20px;
            right: 20px;
            z-index: 100;
        }
        
        .joystick-area {
            position: relative;
            width: 120px;
            height: 120px;
        }
        
        .joystick-base {
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 50%;
            border: 3px solid rgba(255, 255, 255, 0.3);
            position: absolute;
        }
        
        .joystick-handle {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 50%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            border: 3px solid white;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            transition: transform 0.1s;
        }
        
        .mobile-buttons {
            position: absolute;
            right: 0;
            bottom: 0;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .mobile-action-btn {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ff416c, #ff4b2b);
            border: none;
            color: white;
            font-size: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 10px 20px rgba(255, 65, 108, 0.3);
            transition: all 0.2s;
        }
        
        .mobile-action-btn:active {
            transform: scale(0.95);
            box-shadow: 0 5px 10px rgba(255, 65, 108, 0.3);
        }
        
        .touch-area {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            z-index: 50;
            display: none;
        }
        
        /* Состояния игры */
        .game-over {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.92);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            border-radius: 20px;
            padding: 30px;
            text-align: center;
        }
        
        .game-over h2 {
            font-size: clamp(32px, 8vw, 48px);
            color: #ff416c;
            margin-bottom: 20px;
            text-shadow: 0 5px 15px rgba(255, 65, 108, 0.5);
        }
        
        .final-score {
            font-size: clamp(48px, 10vw, 64px);
            color: #ffd166;
            margin-bottom: 30px;
            font-weight: bold;
            text-shadow: 0 5px 15px rgba(255, 209, 102, 0.5);
        }
        
        .new-record {
            color: #38ef7d;
            font-size: clamp(20px, 5vw, 24px);
            margin-bottom: 30px;
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0% { opacity: 0.6; }
            50% { opacity: 1; }
            100% { opacity: 0.6; }
        }
        
        .pause-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 900;
            border-radius: 20px;
        }
        
        .instructions {
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 20px;
            font-size: clamp(12px, 3vw, 14px);
            line-height: 1.6;
            margin-top: 10px;
        }
        
        .instructions h3 {
            margin-bottom: 15px;
            color: #ffd166;
            font-size: clamp(16px, 4vw, 18px);
        }
        
        .instructions-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        
        .instruction-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .instruction-icon {
            width: 30px;
            height: 30px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
            flex-shrink: 0;
        }
        
        /* Адаптивность */
        @media (max-width: 768px) {
            .game-wrapper {
                max-height: none;
                height: 100%;
                padding: 10px;
            }
            
            .game-container {
                padding: 15px;
            }
            
            .controls-row {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .instructions-grid {
                grid-template-columns: 1fr;
            }
            
            .mobile-controls {
                display: block;
            }
            
            .touch-area {
                display: block;
            }
            
            .joystick-area {
                width: 100px;
                height: 100px;
            }
            
            .mobile-action-btn {
                width: 60px;
                height: 60px;
            }
        }
        
        @media (min-width: 769px) {
            .control-btn {
                padding: 20px 15px;
            }
            
            .stat-card {
                padding: 20px;
            }
        }
        
        /* Эффекты частиц */
        .particle {
            position: absolute;
            border-radius: 50%;
            pointer-events: none;
            z-index: 10;
        }
        
        /* Индикатор управления */
        .control-hint {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px 15px;
            border-radius: 10px;
            font-size: 12px;
            display: none;
        }
        
        .shake {
            animation: shake 0.5s;
        }
        
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            10%, 30%, 50%, 70%, 90% { transform: translateX(-5px); }
            20%, 40%, 60%, 80% { transform: translateX(5px); }
        }
        
        .vibration {
            animation: vibration 0.3s;
        }
        
        @keyframes vibration {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(1deg); }
            50% { transform: rotate(-1deg); }
            75% { transform: rotate(1deg); }
        }
    </style>
</head>
<body>
    <div class="game-wrapper">
        <div class="game-container">
            <div class="header">
                <h1>⚡ Удержи Шарик ⚡</h1>
                <div class="difficulty-selector">
                    <button class="diff-btn active" data-diff="easy">👶 Легко</button>
                    <button class="diff-btn" data-diff="medium">💪 Средне</button>
                    <button class="diff-btn" data-diff="hard">🔥 Сложно</button>
                </div>
            </div>
            
            <div class="stats-row">
                <div class="stat-card">
                    <div class="stat-label"><span>🏆</span> СЧЕТ</div>
                    <div id="score" class="stat-value">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label"><span>⏱️</span> ВРЕМЯ</div>
                    <div id="time" class="stat-value">0с</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label"><span>⭐</span> РЕКОРД</div>
                    <div id="highScore" class="stat-value">0</div>
                </div>
            </div>
            
            <div class="game-area">
                <canvas id="gameCanvas"></canvas>
                
                <div class="touch-area" id="touchArea"></div>
                
                <div class="mobile-controls">
                    <div class="joystick-area">
                        <div class="joystick-base"></div>
                        <div class="joystick-handle" id="joystickHandle"></div>
                    </div>
                    <div class="mobile-buttons">
                        <button class="mobile-action-btn" id="mobileJumpBtn">↑</button>
                        <button class="mobile-action-btn" id="mobileBoostBtn">⚡</button>
                    </div>
                </div>
                
                <div class="game-over" id="gameOverScreen">
                    <h2>ИГРА ОКОНЧЕНА!</h2>
                    <div class="final-score" id="finalScore">0</div>
                    <div class="new-record" id="newRecord" style="display: none;">✨ НОВЫЙ РЕКОРД! ✨</div>
                    <button class="control-btn" id="restartGameBtn" style="width: 200px;">
                        <span>🔄</span> Играть снова
                    </button>
                </div>
                
                <div class="pause-screen" id="pauseScreen">
                    <h2 style="color: #38ef7d; margin-bottom: 30px;">⏸️ ПАУЗА</h2>
                    <button class="control-btn" id="resumeBtn" style="width: 200px; margin-bottom: 15px;">
                        <span>▶️</span> Продолжить
                    </button>
                    <button class="control-btn" id="restartFromPause" style="width: 200px;">
                        <span>🔄</span> Начать заново
                    </button>
                </div>
            </div>
            
            <div class="controls-row">
                <button class="control-btn" id="restartBtn">
                    <span>🔄</span> Новая игра
                </button>
                <button class="control-btn" id="pauseBtn">
                    <span>⏸️</span> Пауза
                </button>
                <button class="control-btn" id="boostBtn">
                    <span>⚡</span> Буст
                </button>
                <button class="control-btn" id="helpBtn">
                    <span>❓</span> Помощь
                </button>
            </div>
            
            <div class="instructions" id="instructionsPanel">
                <h3>🎮 Управление игрой:</h3>
                <div class="instructions-grid">
                    <div class="instruction-item">
                        <div class="instruction-icon">🖱️</div>
                        <div><strong>ПК:</strong> Стрелки ← → или A/D</div>
                    </div>
                    <div class="instruction-item">
                        <div class="instruction-icon">📱</div>
                        <div><strong>Телефон:</strong> Джойстик или наклоны</div>
                    </div>
                    <div class="instruction-item">
                        <div class="instruction-icon">🔄</div>
                        <div><strong>Буст:</strong> Космос (ПК) или ⚡ кнопка</div>
                    </div>
                    <div class="instruction-item">
                        <div class="instruction-icon">⭐</div>
                        <div>Собирайте звезды для очков</div>
                    </div>
                    <div class="instruction-item">
                        <div class="instruction-icon">⬆️</div>
                        <div>Стрелки увеличивают платформу</div>
                    </div>
                    <div class="instruction-item">
                        <div class="instruction-icon">☠️</div>
                        <div>Избегайте черепов!</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="control-hint" id="controlHint"></div>

    <script>
        // Инициализация игры
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.getElementById('score');
        const timeElement = document.getElementById('time');
        const highScoreElement = document.getElementById('highScore');
        const finalScoreElement = document.getElementById('finalScore');
        const newRecordElement = document.getElementById('newRecord');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const pauseScreen = document.getElementById('pauseScreen');
        const instructionsPanel = document.getElementById('instructionsPanel');
        const touchArea = document.getElement
