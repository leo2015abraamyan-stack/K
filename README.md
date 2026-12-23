<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#0f172a">
    <title>Зацепер: Сверхскорость</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;800;900&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            overscroll-behavior: none;
            background-color: #0f172a;
            font-family: 'Montserrat', sans-serif;
            touch-action: none;
        }
        #gameCanvas {
            display: block;
            width: 100vw;
            height: 100dvh;
            touch-action: none;
        }
        .safe-top {
            padding-top: max(14px, env(safe-area-inset-top));
        }
        .safe-bottom {
            padding-bottom: max(18px, env(safe-area-inset-bottom));
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #0f172a;
            font-family: 'Montserrat', sans-serif;
            touch-action: none;
        }
        #gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
        }
        .safe-top {
            padding-top: max(12px, env(safe-area-inset-top));
        }
        .safe-bottom {
            padding-bottom: max(14px, env(safe-area-inset-bottom));
        }
        .glass {
            background: rgba(15, 23, 42, 0.55);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.16);
        }
        .ctrl-btn {
            background: rgba(255, 255, 255, 0.14);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.25);
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.25);
            transition: transform 0.08s ease, background 0.08s ease;
        }
        .ctrl-btn:active {
            transform: scale(0.9);
            background: rgba(56, 189, 248, 0.45);
        }
        .train-card.selected {
            border-color: #38bdf8;
            background: rgba(56, 189, 248, 0.22);
            box-shadow: 0 0 18px rgba(56, 189, 248, 0.35);
        }
        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 20px rgba(56, 189, 248, 0.55); }
            50% { box-shadow: 0 0 34px rgba(56, 189, 248, 0.9); }
        }
        .play-btn {
            animation: pulseGlow 2s infinite;
        }
        .badge-pop {
            animation: popIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        @keyframes popIn {
            from { transform: scale(0.6); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }
        /* Шейдеры и оверлеи */
        #shaderOverlay {
            pointer-events: none;
            position: fixed;
            inset: 0;
            z-index: 12;
            transition: opacity 0.3s ease;
        }
        .shader-neon {
            filter: contrast(1.18) saturate(1.45) brightness(1.05);
        }
        .shader-golden {
            filter: sepia(0.28) saturate(1.32) contrast(1.08) hue-rotate(-10deg);
        }
        .shader-vhs {
            filter: contrast(1.15) saturate(0.92) brightness(0.98);
        }
        .vhs-scanlines {
            background: repeating-linear-gradient(
                0deg,
                rgba(0, 0, 0, 0.14),
                rgba(0, 0, 0, 0.14) 1px,
                transparent 1px,
                transparent 3px
            );
            mix-blend-mode: multiply;
        }
        .climb-pulse {
            animation: climbPulse 0.85s infinite;
            border-color: #38bdf8 !important;
            background: rgba(56, 189, 248, 0.42) !important;
            box-shadow: 0 0 22px rgba(56, 189, 248, 0.85) !important;
        }
        @keyframes climbPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.07); }
        }
        .punch-btn {
            background: linear-gradient(135deg, rgba(239, 68, 68, 0.85), rgba(249, 115, 22, 0.85));
            border: 1px solid rgba(255, 255, 255, 0.45);
            box-shadow: 0 4px 16px rgba(239, 68, 68, 0.45);
        }
        .punch-btn:active {
            transform: scale(0.88);
        }
        .punch-btn.cooldown {
            opacity: 0.55;
            filter: grayscale(0.45);
        }
    </style>
</head>
<body class="relative w-full h-full overflow-hidden text-white">

    <!-- Игровой холст -->
    <canvas id="gameCanvas"></canvas>

    <!-- Оверлей для шейдеров (сканлайны, виньетка, свечение) -->
    <div id="shaderOverlay"></div>

    <!-- HUD (во время игры) -->
    <div id="hud" class="pointer-events-none fixed inset-x-0 top-0 z-20 hidden flex-col safe-top px-3">
        <div class="flex items-start justify-between gap-2">
            <!-- Счет и дистанция -->
            <div class="glass rounded-2xl px-3.5 py-2 flex flex-col min-w-[125px]">
                <div class="text-[10px] uppercase tracking-wider text-sky-300 font-bold" id="hudLocation">Вокзал</div>
                <div class="text-xl font-black leading-tight tabular-nums" id="hudScore">0</div>
                <div class="flex items-center gap-2 text-[11px] font-bold text-slate-300">
                    <span id="hudSpeed">120 км/ч</span>
                    <span class="text-amber-400">x<span id="hudMult">1</span></span>
                </div>
            </div>

            <!-- Правая панель: монеты, настройки и звук -->
            <div class="flex items-center gap-2">
                <div class="glass rounded-2xl px-3 py-2 flex items-center gap-1.5">
                    <span class="inline-block w-4 h-4 rounded-full bg-amber-400 border-2 border-amber-200 shadow"></span>
                    <span class="font-extrabold text-sm tabular-nums" id="hudCoins">0</span>
                </div>
                <button id="hudSettingsBtn" class="pointer-events-auto glass rounded-2xl w-10 h-10 flex items-center justify-center text-lg active:scale-90 transition" title="Настройки">
                    ⚙️
                </button>
                <button id="muteBtn" class="pointer-events-auto glass rounded-2xl w-10 h-10 flex items-center justify-center text-lg active:scale-90 transition" title="Звук">
                    🔊
                </button>
            </div>
        </div>

        <!-- Активные бонусы и статус погони -->
        <div class="flex items-center justify-between mt-2">
            <div class="flex items-center gap-2" id="hudPowerups"></div>
            <div id="guardAlert" class="hidden glass border-red-400/60 bg-red-600/40 rounded-xl px-2.5 py-1 text-[11px] font-extrabold text-red-100 badge-pop">
                🚨 ОХРАНА РЯДОМ!
            </div>
        </div>
    </div>

    <!-- Интерфейс фазы лазанья по поезду -->
    <div id="climbUI" class="fixed inset-0 z-25 hidden flex-col justify-between safe-top safe-bottom px-4 py-4 pointer-events-none">
        <div class="flex flex-col items-center mt-14">
            <div class="glass rounded-2xl px-4 py-2 text-center border-sky-400/40">
                <div id="climbTitle" class="text-sm font-black uppercase tracking-wider text-sky-300">ЗАЛЕЗАЙ НА КРЫШУ!</div>
                <div id="climbHint" class="text-[11px] font-bold text-slate-200 mt-0.5">Поочередно нажимай L и R</div>
                <div class="w-52 h-3 bg-slate-900/80 rounded-full mt-2 overflow-hidden border border-white/20">
                    <div id="climbProgressBar" class="h-full bg-gradient-to-r from-sky-400 to-emerald-400 transition-all duration-150" style="width: 0%;"></div>
                </div>
                <div class="text-[10px] font-extrabold text-slate-300 mt-1 tabular-nums"><span id="climbPct">0</span>%</div>
            </div>
        </div>

        <div class="flex items-end justify-between max-w-md mx-auto w-full pb-4 pointer-events-auto gap-4">
            <button id="climbLeftBtn" class="ctrl-btn flex-1 h-24 rounded-3xl flex flex-col items-center justify-center gap-1 text-white border-2">
                <span class="text-3xl font-black">🤚</span>
                <span id="climbLeftLabel" class="text-xs font-black uppercase tracking-wider">ЛЕВАЯ (L)</span>
            </button>
            <button id="climbRightBtn" class="ctrl-btn flex-1 h-24 rounded-3xl flex flex-col items-center justify-center gap-1 text-white border-2">
                <span class="text-3xl font-black">✋</span>
                <span id="climbRightLabel" class="text-xs font-black uppercase tracking-wider">ПРАВАЯ (R)</span>
            </button>
        </div>
    </div>

    <!-- Экранное сенсорное управление (iPhone) -->
    <div id="touchControls" class="fixed inset-x-0 bottom-0 z-20 hidden safe-bottom px-4 pb-2 pointer-events-none">
        <div class="flex items-end justify-between max-w-md mx-auto w-full">
            <!-- Влево / Вправо -->
            <div class="flex items-center gap-2.5 pointer-events-auto">
                <button id="btnLeft" class="ctrl-btn w-15 h-15 w-[60px] h-[60px] rounded-2xl flex items-center justify-center text-2xl font-black text-white">◀</button>
                <button id="btnRight" class="ctrl-btn w-[60px] h-[60px] rounded-2xl flex items-center justify-center text-2xl font-black text-white">▶</button>
            </div>

            <!-- Центр: Удар / Залезть -->
            <div class="flex flex-col items-center gap-2 pointer-events-auto">
                <button id="btnClimbSide" class="ctrl-btn px-3 py-1.5 rounded-xl text-[10px] font-black uppercase tracking-wider text-sky-200 border-sky-400/40">
                    🧗 <span id="btnClimbSideText">ЛАЗАТЬ</span>
                </button>
                <button id="btnPunch" class="punch-btn relative w-[64px] h-[64px] rounded-full flex flex-col items-center justify-center text-white overflow-hidden">
                    <span class="text-2xl leading-none">👊</span>
                    <span id="btnPunchText" class="text-[9px] font-black uppercase tracking-wide mt-0.5">УДАР</span>
                    <div id="punchCooldownOverlay" class="absolute inset-x-0 bottom-0 bg-slate-950/75 transition-all duration-75" style="height: 0%;"></div>
                </button>
            </div>

            <!-- Вниз / Вверх -->
            <div class="flex flex-col gap-2.5 pointer-events-auto">
                <button id="btnUp" class="ctrl-btn w-[60px] h-[60px] rounded-2xl flex items-center justify-center text-2xl font-black text-white">▲</button>
                <button id="btnDown" class="ctrl-btn w-[60px] h-[54px] rounded-2xl flex items-center justify-center text-xl font-black text-white">▼</button>
            </div>
        </div>
    </div>

    <!-- Главное меню -->
    <div id="mainMenu" class="fixed inset-0 z-30 flex flex-col justify-between p-4 safe-top safe-bottom bg-slate-950/65 backdrop-blur-sm overflow-y-auto">
        <div class="flex items-center justify-between gap-2">
            <div class="glass rounded-full px-3.5 py-1.5 text-xs font-extrabold text-amber-300 flex items-center gap-1.5">
                🏆 <span id="menuBestLabel">Рекорд</span>: <span id="menuBest" class="tabular-nums">0</span>
            </div>
            <div class="flex items-center gap-2">
                <div class="glass rounded-full px-3.5 py-1.5 text-xs font-extrabold text-amber-200 flex items-center gap-1.5">
                    <span class="w-3.5 h-3.5 rounded-full bg-amber-400 inline-block"></span>
                    <span id="menuCoins" class="tabular-nums">0</span>
                </div>
                <button id="menuSettingsBtn" class="glass rounded-full w-9 h-9 flex items-center justify-center text-base active:scale-90 transition" title="Настройки">
                    ⚙️
                </button>
            </div>
        </div>

        <div class="my-auto py-3 max-w-md mx-auto w-full flex flex-col gap-4">
            <div class="text-center">
                <div class="inline-block px-3 py-1 rounded-full bg-sky-500/20 border border-sky-400/40 text-sky-300 text-[11px] font-extrabold uppercase tracking-widest mb-2">
                    Train Surfing 2.5D
                </div>
                <h1 id="gameMainTitle" class="text-4xl sm:text-5xl font-black tracking-tight leading-none bg-gradient-to-b from-white via-sky-100 to-sky-400 bg-clip-text text-transparent drop-shadow">
                    ЗАЦЕПЕР
                </h1>
                <p id="gameSubtitle" class="text-sm font-bold text-slate-300 mt-1">Сапсан • TGV • Shinkansen • Маглев</p>
            </div>

            <!-- Выбор поезда -->
            <div>
                <div id="chooseTrainLabel" class="text-[11px] uppercase tracking-wider font-extrabold text-slate-400 mb-2 px-1">Выбор поезда</div>
                <div class="grid grid-cols-2 gap-2.5" id="trainSelector"></div>
            </div>

            <!-- Выбор скина -->
            <div>
                <div id="chooseSkinLabel" class="text-[11px] uppercase tracking-wider font-extrabold text-slate-400 mb-2 px-1">Цвет худи персонажа</div>
                <div class="flex items-center justify-between gap-2 glass rounded-2xl p-2" id="skinSelector"></div>
            </div>

            <!-- Кнопка старта -->
            <button id="startBtn" class="play-btn w-full py-4 rounded-2xl bg-gradient-to-r from-sky-500 via-blue-500 to-indigo-500 text-white font-black text-xl tracking-wide uppercase active:scale-95 transition border border-white/25">
                ПОГНАЛИ!
            </button>

            <div id="menuControlsHint" class="text-center text-[11px] text-slate-400 font-semibold leading-snug">
                Свайпы или кнопки внизу • ПК: стрелки / WASD / F (Удар)<br>
                Лезь на крышу по очереди L/R, бей охрану, гоняй на сверхскорости!
            </div>
        </div>
    </div>

    <!-- Модальное окно настроек (iOS стиль) -->
    <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/75 backdrop-blur-md">
        <div class="glass rounded-3xl p-5 max-w-sm w-full border-white/25 shadow-2xl max-h-[88vh] overflow-y-auto badge-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 id="settingsTitle" class="text-xl font-black uppercase tracking-wide flex items-center gap-2">⚙️ Настройки</h3>
                <button id="closeSettingsBtn" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center font-bold active:scale-90 transition">✕</button>
            </div>

            <div class="flex flex-col gap-4 text-sm">
                <!-- Язык -->
                <div>
                    <div id="setLangLabel" class="text-[11px] uppercase font-extrabold text-slate-400 mb-1.5">Язык / Language</div>
                    <div class="grid grid-cols-3 gap-2">
                        <button data-lang="ru" class="lang-btn glass rounded-xl py-2 font-bold text-xs active:scale-95 transition">🇷🇺 RU</button>
                        <button data-lang="uk" class="lang-btn glass rounded-xl py-2 font-bold text-xs active:scale-95 transition">🇺🇦 UK</button>
                        <button data-lang="en" class="lang-btn glass rounded-xl py-2 font-bold text-xs active:scale-95 transition">🇺🇸 EN</button>
                    </div>
                </div>

                <!-- Шейдеры -->
                <div>
                    <div id="setShaderLabel" class="text-[11px] uppercase font-extrabold text-slate-400 mb-1.5">Шейдер / Освещение</div>
                    <div class="grid grid-cols-2 gap-2">
                        <button data-shader="standard" class="shader-btn glass rounded-xl py-2 px-2 font-bold text-xs active:scale-95 transition" id="shBtnStandard">Стандарт</button>
                        <button data-shader="neon" class="shader-btn glass rounded-xl py-2 px-2 font-bold text-xs active:scale-95 transition" id="shBtnNeon">Неон / Киберпанк</button>
                        <button data-shader="golden" class="shader-btn glass rounded-xl py-2 px-2 font-bold text-xs active:scale-95 transition" id="shBtnGolden">Золотой закат</button>
                        <button data-shader="vhs" class="shader-btn glass rounded-xl py-2 px-2 font-bold text-xs active:scale-95 transition" id="shBtnVhs">Ретро VHS</button>
                    </div>
                </div>

                <!-- Тип управления -->
                <div>
                    <div id="setControlLabel" class="text-[11px] uppercase font-extrabold text-slate-400 mb-1.5">Управление</div>
                    <div class="grid grid-cols-3 gap-1.5">
                        <button data-ctrl="both" class="ctrl-mode-btn glass rounded-xl py-2 font-bold text-[11px] active:scale-95 transition" id="ctrlBoth">Оба</button>
                        <button data-ctrl="buttons" class="ctrl-mode-btn glass rounded-xl py-2 font-bold text-[11px] active:scale-95 transition" id="ctrlButtons">Кнопки</button>
                        <button data-ctrl="swipes" class="ctrl-mode-btn glass rounded-xl py-2 font-bold text-[11px] active:scale-95 transition" id="ctrlSwipes">Свайпы</button>
                    </div>
                </div>

                <!-- Чувствительность свайпов -->
                <div>
                    <div class="flex justify-between items-center mb-1">
                        <span id="setSwipeSensLabel" class="text-[11px] uppercase font-extrabold text-slate-400">Чувствительность свайпов</span>
                        <span id="swipeSensVal" class="text-xs font-extrabold text-sky-300 tabular-nums">26px</span>
                    </div>
                    <input id="swipeSensRange" type="range" min="14" max="50" value="26" class="w-full accent-sky-400">
                </div>

                <!-- Переключатели -->
                <div class="flex flex-col gap-2.5 bg-slate-900/50 p-3 rounded-2xl border border-white/10">
                    <label class="flex items-center justify-between cursor-pointer">
                        <span id="setSoundLabel" class="font-bold text-xs">Звук (Web Audio)</span>
                        <input id="toggleSound" type="checkbox" class="w-5 h-5 accent-sky-400">
                    </label>
                    <label class="flex items-center justify-between cursor-pointer">
                        <span id="setEffectsLabel" class="font-bold text-xs">Эффекты (тряска, блюр, виньетка)</span>
                        <input id="toggleEffects" type="checkbox" class="w-5 h-5 accent-sky-400">
                    </label>
                </div>
            </div>

            <button id="saveSettingsBtn" class="mt-5 w-full py-3 rounded-2xl bg-gradient-to-r from-sky-500 to-blue-600 font-black uppercase text-sm active:scale-95 transition">
                ГОТОВО
            </button>
        </div>
    </div>

    <!-- Экран Game Over -->
    <div id="gameOverMenu" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-slate-950/75 backdrop-blur-md">
        <div class="glass rounded-3xl p-6 max-w-sm w-full text-center border-red-500/40 shadow-2xl badge-pop">
            <div class="text-5xl mb-2" id="overEmoji">👮‍♂️</div>
            <h2 class="text-2xl font-black text-red-400 uppercase tracking-wide" id="overTitle">ПОЙМАН ОХРАНОЙ!</h2>
            <p class="text-xs font-semibold text-slate-300 mt-1 mb-4" id="overSubtitle">Охранник догнал тебя на путях</p>

            <div class="grid grid-cols-2 gap-2.5 mb-5">
                <div class="bg-slate-900/60 rounded-2xl p-3 border border-white/10">
                    <div id="overScoreLabel" class="text-[10px] text-slate-400 font-bold uppercase">Счёт</div>
                    <div class="text-2xl font-black text-white tabular-nums" id="overScore">0</div>
                </div>
                <div class="bg-slate-900/60 rounded-2xl p-3 border border-white/10">
                    <div id="overBestLabel" class="text-[10px] text-amber-400 font-bold uppercase">Рекорд</div>
                    <div class="text-2xl font-black text-amber-300 tabular-nums" id="overBest">0</div>
                </div>
                <div class="bg-slate-900/60 rounded-2xl p-3 border border-white/10">
                    <div id="overCoinsLabel" class="text-[10px] text-slate-400 font-bold uppercase">Жетоны</div>
                    <div class="text-xl font-black text-amber-400 tabular-nums" id="overCoins">+0</div>
                </div>
                <div class="bg-slate-900/60 rounded-2xl p-3 border border-white/10">
                    <div id="overSpeedLabel" class="text-[10px] text-slate-400 font-bold uppercase">Макс. скорость</div>
                    <div class="text-xl font-black text-sky-300 tabular-nums" id="overSpeed">0 км/ч</div>
                </div>
            </div>

            <div class="flex flex-col gap-2.5">
                <button id="retryBtn" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-sky-500 to-blue-600 font-black text-lg uppercase tracking-wide active:scale-95 transition border border-white/20">
                    ЕЩЁ РАЗ
                </button>
                <button id="toMenuBtn" class="w-full py-3 rounded-2xl bg-white/10 font-bold text-sm uppercase tracking-wide active:scale-95 transition border border-white/15">
                    В МЕНЮ
                </button>
            </div>
        </div>
    </div>

    <script>
    (() => {
        'use strict';

        // ============================================================
        // 0. ЛОКАЛИЗАЦИЯ (RU / UK / EN)
        // ============================================================
        const I18N = {
            ru: {
                title: 'ЗАЦЕПЕР',
                subtitle: 'Сапсан • TGV • Shinkansen • Маглев',
                best: 'Рекорд',
                chooseTrain: 'Выбор поезда',
                chooseSkin: 'Цвет худи персонажа',
                play: 'ПОГНАЛИ!',
                controlsHint: 'Свайпы или кнопки внизу • ПК: стрелки / WASD / F (Удар)<br>Лезь на крышу по очереди L/R, бей охрану, гоняй на сверхскорости!',
                guardAlert: '🚨 ОХРАНА РЯДОМ!',
                punch: 'УДАР',
                climbSide: 'ЛАЗАТЬ',
                climbTitle: 'ЗАЛЕЗАЙ НА КРЫШУ!',
                climbHint: 'Поочередно нажимай L и R',
                climbLeft: 'ЛЕВАЯ (L)',
                climbRight: 'ПРАВАЯ (R)',
                settings: '⚙️ Настройки',
                lang: 'Язык / Language',
                shader: 'Шейдер / Освещение',
                shStandard: 'Стандарт',
                shNeon: 'Неон / Киберпанк',
                shGolden: 'Золотой закат',
                shVhs: 'Ретро VHS',
                controlMode: 'Управление',
                ctrlBoth: 'Оба',
                ctrlButtons: 'Кнопки',
                ctrlSwipes: 'Свайпы',
                swipeSens: 'Чувствительность свайпов',
                sound: 'Звук (Web Audio)',
                effects: 'Эффекты (тряска, блюр, виньетка)',
                done: 'ГОТОВО',
                overTitle: 'ПОЙМАН ОХРАНОЙ!',
                overScore: 'Счёт',
                overBest: 'Рекорд',
                overCoins: 'Жетоны',
                overSpeed: 'Макс. скорость',
                retry: 'ЕЩЁ РАЗ',
                toMenu: 'В МЕНЮ',
                turbo: 'ТУРБО',
                kmh: 'км/ч',
                reasonPatrol: 'Охранник перехватил тебя!',
                reasonStumble: 'Ты споткнулся, и охрана догнала!',
                reasonOncoming: 'Лобовое со встречным поездом!',
                reasonRoof: 'Не успел запрыгнуть на крышу!',
                locations: ['Вокзал', 'Городские перегоны', 'Мост над рекой', 'Ночной тоннель']
            },
            uk: {
                title: 'ЗАЧЕПЕР',
                subtitle: 'Сапсан • TGV • Shinkansen • Маглев',
                best: 'Рекорд',
                chooseTrain: 'Вибір поїзда',
                chooseSkin: 'Колір худі персонажа',
                play: 'ПОГНАЛИ!',
                controlsHint: 'Свайпи або кнопки внизу • ПК: стрілки / WASD / F (Удар)<br>Лізь на дах по черзі L/R, бий охорону, ганяй на надшвидкості!',
                guardAlert: '🚨 ОХОРОНА ПОРУЧ!',
                punch: 'УДАР',
                climbSide: 'ЛАЗИТИ',
                climbTitle: 'ЗАЛІЗАЙ НА ДАХ!',
                climbHint: 'По черзі натискай L і R',
                climbLeft: 'ЛІВА (L)',
                climbRight: 'ПРАВА (R)',
                settings: '⚙️ Налаштування',
                lang: 'Мова / Language',
                shader: 'Шейдер / Освітлення',
                shStandard: 'Стандарт',
                shNeon: 'Неон / Кіберпанк',
                shGolden: 'Золотий захід',
                shVhs: 'Ретро VHS',
                controlMode: 'Керування',
                ctrlBoth: 'Обидва',
                ctrlButtons: 'Кнопки',
                ctrlSwipes: 'Свайпи',
                swipeSens: 'Чутливість свайпів',
                sound: 'Звук (Web Audio)',
                effects: 'Ефекти (тряска, блюр, віньєтка)',
                done: 'ГОТОВО',
                overTitle: 'СПІЙМАНО ОХОРОНОЮ!',
                overScore: 'Рахунок',
                overBest: 'Рекорд',
                overCoins: 'Жетони',
                overSpeed: 'Макс. швидкість',
                retry: 'ЩЕ РАЗ',
                toMenu: 'В МЕНЮ',
                turbo: 'ТУРБО',
                kmh: 'км/год',
                reasonPatrol: 'Охоронець перехопив тебе!',
                reasonStumble: 'Ти спіткнувся, і охорона наздогнала!',
                reasonOncoming: 'Лобове із зустрічним поїздом!',
                reasonRoof: 'Не встиг застрибнути на дах!',
                locations: ['Вокзал', 'Міські перегони', 'Міст над річкою', 'Нічний тунель']
            },
            en: {
                title: 'TRAIN SURFER',
                subtitle: 'Sapsan • TGV • Shinkansen • Maglev',
                best: 'Best',
                chooseTrain: 'Select Train',
                chooseSkin: 'Hoodie Color',
                play: "LET'S GO!",
                controlsHint: 'Swipes or on-screen buttons • PC: Arrows / WASD / F (Punch)<br>Climb the roof L/R, punch guards, hit hyper speed!',
                guardAlert: '🚨 GUARD NEARBY!',
                punch: 'PUNCH',
                climbSide: 'CLIMB',
                climbTitle: 'CLIMB TO THE ROOF!',
                climbHint: 'Tap L and R alternately',
                climbLeft: 'LEFT (L)',
                climbRight: 'RIGHT (R)',
                settings: '⚙️ Settings',
                lang: 'Language',
                shader: 'Shader / Lighting',
                shStandard: 'Standard',
                shNeon: 'Neon Cyberpunk',
                shGolden: 'Golden Hour',
                shVhs: 'Retro VHS',
                controlMode: 'Controls',
                ctrlBoth: 'Both',
                ctrlButtons: 'Buttons',
                ctrlSwipes: 'Swipes',
                swipeSens: 'Swipe Sensitivity',
                sound: 'Sound (Web Audio)',
                effects: 'FX (Shake, Blur, Vignette)',
                done: 'DONE',
                overTitle: 'BUSTED BY GUARD!',
                overScore: 'Score',
                overBest: 'Best',
                overCoins: 'Tokens',
                overSpeed: 'Top Speed',
                retry: 'PLAY AGAIN',
                toMenu: 'MENU',
                turbo: 'TURBO',
                kmh: 'km/h',
                reasonPatrol: 'A patrol guard intercepted you!',
                reasonStumble: 'You stumbled and got caught!',
                reasonOncoming: 'Hit an oncoming train!',
                reasonRoof: 'Missed the jump to the roof!',
                locations: ['Central Station', 'City Tracks', 'River Bridge', 'Night Tunnel']
            }
        };

        // ============================================================
        // 1. КОНФИГУРАЦИЯ ПОЕЗДОВ, СКИНОВ И ЛОКАЦИЙ
        // ============================================================
        const TRAINS = {
            sapsan: {
                id: 'sapsan',
                name: 'Сапсан',
                badge: '250 км/ч',
                desc: 'Аэродинамический экспресс',
                baseSpeed: 28,
                maxSpeedKmh: 250,
                body: '#f8fafc',
                stripe1: '#0284c7',
                stripe2: '#ef4444',
                roof: '#cbd5e1',
                window: '#0f172a',
                unlockCoins: 0
            },
            tgv: {
                id: 'tgv',
                name: 'TGV',
                badge: '320 км/ч',
                desc: 'Французская ракета',
                baseSpeed: 31,
                maxSpeedKmh: 320,
                body: '#e2e8f0',
                stripe1: '#f97316',
                stripe2: '#1e293b',
                roof: '#94a3b8',
                window: '#0f172a',
                unlockCoins: 0
            },
            shinkansen: {
                id: 'shinkansen',
                name: 'Shinkansen',
                badge: '360 км/ч',
                desc: 'Японская пуля',
                baseSpeed: 34,
                maxSpeedKmh: 360,
                body: '#ffffff',
                stripe1: '#1d4ed8',
                stripe2: '#38bdf8',
                roof: '#e2e8f0',
                window: '#0f172a',
                unlockCoins: 0
            },
            maglev: {
                id: 'maglev',
                name: 'Маглев',
                badge: '500 км/ч',
                desc: 'Магнитная подушка',
                baseSpeed: 39,
                maxSpeedKmh: 500,
                body: '#0f172a',
                stripe1: '#06b6d4',
                stripe2: '#a855f7',
                roof: '#1e293b',
                window: '#38bdf8',
                unlockCoins: 0
            }
        };

        const SKINS = [
            { id: 'sky', name: 'Неон', hoodie: '#38bdf8', pants: '#1e293b', cap: '#0f172a' },
            { id: 'red', name: 'Рубин', hoodie: '#f43f5e', pants: '#0f172a', cap: '#e2e8f0' },
            { id: 'lime', name: 'Лайм', hoodie: '#84cc16', pants: '#1e293b', cap: '#14532d' },
            { id: 'amber', name: 'Огонь', hoodie: '#f59e0b', pants: '#1e293b', cap: '#451a03' },
            { id: 'violet', name: 'Кибер', hoodie: '#a855f7', pants: '#0f172a', cap: '#38bdf8' }
        ];

        const LOCATIONS = [
            { name: 'Вокзал', skyTop: '#0284c7', skyBot: '#7dd3fc', fog: 'rgba(125,211,252,0.22)', ground: '#334155', ballasts: '#475569', bldg: '#1e293b', lights: '#fef08a', night: false },
            { name: 'Городские перегоны', skyTop: '#f97316', skyBot: '#fde68a', fog: 'rgba(253,230,138,0.2)', ground: '#3f3f46', ballasts: '#52525b', bldg: '#27272a', lights: '#fed7aa', night: false },
            { name: 'Мост над рекой', skyTop: '#0ea5e9', skyBot: '#bae6fd', fog: 'rgba(186,230,253,0.25)', ground: '#1e3a5f', ballasts: '#334155', bldg: '#0f172a', lights: '#e0f2fe', night: false },
            { name: 'Ночной тоннель', skyTop: '#020617', skyBot: '#0f172a', fog: 'rgba(15,23,42,0.35)', ground: '#0f172a', ballasts: '#1e293b', bldg: '#020617', lights: '#38bdf8', night: true }
        ];

        // ============================================================
        // 2. ЗВУКОВОЙ ДВИЖОК (Web Audio API)
        // ============================================================
        class SoundEngine {
            constructor() {
                this.ctx = null;
                this.muted = false;
                this.clackTimer = 0;
            }
            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume().catch(() => {});
                }
            }
            toggle() {
                this.muted = !this.muted;
                return this.muted;
            }
            playTone(freq, endFreq, dur, type = 'sine', vol = 0.12) {
                if (this.muted || !this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, now);
                if (endFreq !== freq) osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + dur);
                gain.gain.setValueAtTime(vol, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + dur);
            }
            playJump() { this.playTone(220, 560, 0.16, 'triangle', 0.14); }
            playSlide() { this.playTone(300, 90, 0.18, 'sawtooth', 0.08); }
            playLane() { this.playTone(180, 260, 0.07, 'sine', 0.06); }
            playCoin() { this.playTone(980, 1420, 0.1, 'sine', 0.11); }
            playPowerup() {
                this.playTone(440, 880, 0.18, 'triangle', 0.14);
                setTimeout(() => this.playTone(660, 1320, 0.24, 'triangle', 0.12), 100);
            }
            playWhistle() {
                this.playTone(2400, 2800, 0.12, 'sine', 0.1);
                setTimeout(() => this.playTone(2600, 2100, 0.18, 'sine', 0.09), 120);
            }
            playHorn() {
                this.playTone(195, 190, 0.45, 'sawtooth', 0.08);
                this.playTone(245, 240, 0.45, 'triangle', 0.06);
            }
            playHit() { this.playTone(140, 42, 0.25, 'square', 0.16); }
            playPunch() {
                this.playTone(260, 75, 0.14, 'sawtooth', 0.18);
                setTimeout(() => this.playTone(120, 40, 0.1, 'square', 0.14), 40);
            }
            playClimb() {
                this.playTone(180, 310, 0.08, 'triangle', 0.12);
            }
            playClack(speed) {
                if (this.muted || !this.ctx) return;
                this.clackTimer += speed;
                if (this.clackTimer > 220) {
                    this.clackTimer = 0;
                    this.playTone(95, 45, 0.04, 'square', 0.025);
                }
            }
        }
        const sfx = new SoundEngine();

        // ============================================================
        // 3. СОСТОЯНИЕ ИГРЫ И ПЕРЕМЕННЫЕ
        // ============================================================
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        let W = 0, H = 0, DPR = Math.min(window.devicePixelRatio || 1, 2);
        function resize() {
            W = window.innerWidth;
            H = window.innerHeight;
            canvas.width = W * DPR;
            canvas.height = H * DPR;
            ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
        }
        window.addEventListener('resize', resize);
        resize();

        // Локальное сохранение
        const saveKey = 'zaceper_save_v1';
        let saveData = {
            best: 0,
            coins: 0,
            train: 'sapsan',
            skin: 'sky',
            lang: 'ru',
            shader: 'standard',
            ctrlMode: 'both',
            swipeSens: 26,
            effects: true,
            muted: false
        };
        try {
            const raw = localStorage.getItem(saveKey);
            if (raw) saveData = { ...saveData, ...JSON.parse(raw) };
        } catch (e) {}
        function persist() {
            try { localStorage.setItem(saveKey, JSON.stringify(saveData)); } catch (e) {}
        }

        function tr(key) {
            return (I18N[saveData.lang] && I18N[saveData.lang][key]) || I18N.ru[key] || key;
        }

        // Основные параметры
        let state = 'menu'; // menu | climb | play | gameover
        let lastTime = 0;
        let worldTime = 0;
        let distance = 0;
        let score = 0;
        let runCoins = 0;
        let speed = 28;
        let maxSpeedKmh = 120;
        let locIndex = 0;
        let spawnTimer = 0;
        let shakeTime = 0;
        let shakeMag = 0;

        // Игрок
        const player = {
            lane: 1, // 0, 1, 2
            laneX: 1,
            y: 0, // высота над землей
            vy: 0,
            onTrain: false,
            sliding: false,
            slideTimer: 0,
            stumbles: 0,
            invuln: 0,
            runCycle: 0,
            // Удар
            punchTimer: 0,
            punchCooldown: 0,
            // Бонусы
            turbo: 0,
            magnet: 0,
            superJump: 0
        };

        // Состояние лазанья
        const climbState = {
            progress: 0, // 0..100
            nextHand: 'left', // 'left' | 'right'
            leftArmY: 0,
            rightArmY: 0,
            bob: 0,
            returnToPlay: false
        };

        // Охранник позади
        const guard = {
            active: true,
            dist: 0.7, // чем меньше, тем ближе
            laneX: 1,
            runCycle: 0,
            whistleCooldown: 3
        };

        // Объекты мира
        let entities = []; // поезда, препятствия, монеты, бонусы, патрульные
        let particles = [];
        let windLines = [];

        // ============================================================
        // 4. УПРАВЛЕНИЕ (Свайпы, Кнопки, Клавиатура)
        // ============================================================
        function moveLeft() {
            if (state !== 'play') return;
            if (player.lane > 0) {
                player.lane--;
                sfx.playLane();
            }
        }
        function moveRight() {
            if (state !== 'play') return;
            if (player.lane < 2) {
                player.lane++;
                sfx.playLane();
            }
        }
        function jump() {
            if (state !== 'play') return;
            const groundY = getSurfaceHeight(player.laneX, 0);
            if (player.y <= groundY + 4) {
                const power = player.superJump > 0 ? 19.5 : 14.5;
                player.vy = power;
                player.sliding = false;
                player.slideTimer = 0;
                sfx.playJump();
                spawnDust(getScreenX(player.laneX, 0), getGroundY(0) - player.y * 1.4, '#e2e8f0', 8);
            }
        }
        function slide() {
            if (state !== 'play') return;
            if (player.y > getSurfaceHeight(player.laneX, 0) + 10) {
                // Быстрое падение
                player.vy = -22;
            }
            player.sliding = true;
            player.slideTimer = 0.65;
            sfx.playSlide();
        }

        function punch() {
            if (state !== 'play' || player.punchCooldown > 0) return;
            sfx.init();
            player.punchTimer = 0.28;
            player.punchCooldown = 1.15;
            sfx.playPunch();
            triggerShake(7, 0.16);

            const px = getScreenX(player.laneX, 0);
            const py = getGroundY(0) - player.y * 1.15 - 32;
            spawnDust(px, py - 10, '#f97316', 10);

            // Откидываем охранника позади
            if (guard.dist < 0.72) {
                guard.dist = 1.05;
                player.stumbles = 0;
                score += 50;
                spawnDust(px, getGroundY(0) + 30, '#facc15', 14);
            }

            // Сбиваем ближайшего патрульного или шлагбаум
            for (let i = entities.length - 1; i >= 0; i--) {
                const ent = entities[i];
                if ((ent.type === 'patrol' || ent.type === 'barrier') && ent.z > -0.08 && ent.z < 0.24) {
                    const dl = Math.abs(ent.lane - player.laneX);
                    if (dl < 0.7) {
                        const ex = getScreenX(ent.lane, ent.z);
                        const ey = getGroundY(ent.z) - 24;
                        spawnDust(ex, ey, '#ef4444', 16);
                        score += 100;
                        entities.splice(i, 1);
                    }
                }
            }
        }

        function startClimb(isReturn = false) {
            state = 'climb';
            climbState.progress = 0;
            climbState.nextHand = Math.random() < 0.5 ? 'left' : 'right';
            climbState.leftArmY = 0;
            climbState.rightArmY = 0;
            climbState.bob = 0;
            climbState.returnToPlay = isReturn;

            document.getElementById('mainMenu').classList.add('hidden');
            document.getElementById('gameOverMenu').classList.add('hidden');
            document.getElementById('gameOverMenu').classList.remove('flex');
            document.getElementById('touchControls').classList.add('hidden');
            document.getElementById('hud').classList.remove('hidden');
            document.getElementById('hud').classList.add('flex');
            document.getElementById('climbUI').classList.remove('hidden');
            document.getElementById('climbUI').classList.add('flex');
            updateClimbUI();
        }

        function doClimbHand(hand) {
            if (state !== 'climb') return;
            sfx.init();
            const isCorrect = hand === climbState.nextHand;
            const gain = isCorrect ? 17 : 6;
            climbState.progress = Math.min(100, climbState.progress + gain);
            if (hand === 'left') {
                climbState.leftArmY = 1;
                climbState.rightArmY = 0;
            } else {
                climbState.rightArmY = 1;
                climbState.leftArmY = 0;
            }
            climbState.nextHand = hand === 'left' ? 'right' : 'left';
            climbState.bob = 1;
            sfx.playClimb();
            triggerShake(3, 0.08);
            updateClimbUI();

            if (climbState.progress >= 100) {
                sfx.playPowerup();
                document.getElementById('climbUI').classList.add('hidden');
                document.getElementById('climbUI').classList.remove('flex');
                state = 'play';
                applyControlMode();
            }
        }

        function updateClimbUI() {
            const pct = Math.round(climbState.progress);
            document.getElementById('climbProgressBar').style.width = pct + '%';
            document.getElementById('climbPct').textContent = pct;
            const lBtn = document.getElementById('climbLeftBtn');
            const rBtn = document.getElementById('climbRightBtn');
            lBtn.classList.toggle('climb-pulse', climbState.nextHand === 'left');
            rBtn.classList.toggle('climb-pulse', climbState.nextHand === 'right');
        }

        // Клавиатура
        window.addEventListener('keydown', (e) => {
            if (state === 'climb') {
                if (e.code === 'ArrowLeft' || e.code === 'KeyA' || e.code === 'KeyL') doClimbHand('left');
                if (e.code === 'ArrowRight' || e.code === 'KeyD' || e.code === 'KeyR') doClimbHand('right');
                return;
            }
            if (state !== 'play') return;
            if (e.code === 'ArrowLeft' || e.code === 'KeyA') moveLeft();
            if (e.code === 'ArrowRight' || e.code === 'KeyD') moveRight();
            if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') { e.preventDefault(); jump(); }
            if (e.code === 'ArrowDown' || e.code === 'KeyS') { e.preventDefault(); slide(); }
            if (e.code === 'KeyF' || e.code === 'KeyE') punch();
        });

        // Свайпы
        let touchStartX = 0, touchStartY = 0, touchMoved = false;
        canvas.addEventListener('touchstart', (e) => {
            sfx.init();
            if (state !== 'play' || saveData.ctrlMode === 'buttons') return;
            const t = e.touches[0];
            touchStartX = t.clientX;
            touchStartY = t.clientY;
            touchMoved = false;
        }, { passive: true });
        canvas.addEventListener('touchmove', (e) => {
            if (state !== 'play' || touchMoved || saveData.ctrlMode === 'buttons') return;
            const t = e.touches[0];
            const dx = t.clientX - touchStartX;
            const dy = t.clientY - touchStartY;
            if (Math.hypot(dx, dy) > saveData.swipeSens) {
                touchMoved = true;
                if (Math.abs(dx) > Math.abs(dy)) {
                    if (dx < 0) moveLeft(); else moveRight();
                } else {
                    if (dy < 0) jump(); else slide();
                }
            }
        }, { passive: true });

        // Экранные кнопки
        document.getElementById('btnLeft').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); moveLeft(); });
        document.getElementById('btnRight').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); moveRight(); });
        document.getElementById('btnUp').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); jump(); });
        document.getElementById('btnDown').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); slide(); });
        document.getElementById('btnPunch').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); punch(); });
        document.getElementById('btnClimbSide').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); if (state === 'play') startClimb(true); });
        document.getElementById('climbLeftBtn').addEventListener('pointerdown', (e) => { e.preventDefault(); doClimbHand('left'); });
        document.getElementById('climbRightBtn').addEventListener('pointerdown', (e) => { e.preventDefault(); doClimbHand('right'); });

        document.getElementById('muteBtn').addEventListener('click', () => {
            sfx.init();
            const m = sfx.toggle();
            saveData.muted = m;
            persist();
            document.getElementById('muteBtn').textContent = m ? '🔇' : '🔊';
            document.getElementById('toggleSound').checked = !m;
        });

        // Свайпы
        let touchStartX = 0, touchStartY = 0, touchMoved = false;
        canvas.addEventListener('touchstart', (e) => {
            sfx.init();
            if (state !== 'play') return;
            const t = e.touches[0];
            touchStartX = t.clientX;
            touchStartY = t.clientY;
            touchMoved = false;
        }, { passive: true });
        canvas.addEventListener('touchmove', (e) => {
            if (state !== 'play' || touchMoved) return;
            const t = e.touches[0];
            const dx = t.clientX - touchStartX;
            const dy = t.clientY - touchStartY;
            if (Math.hypot(dx, dy) > 26) {
                touchMoved = true;
                if (Math.abs(dx) > Math.abs(dy)) {
                    if (dx < 0) moveLeft(); else moveRight();
                } else {
                    if (dy < 0) jump(); else slide();
                }
            }
        }, { passive: true });

        // Экранные кнопки
        document.getElementById('btnLeft').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); moveLeft(); });
        document.getElementById('btnRight').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); moveRight(); });
        document.getElementById('btnUp').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); jump(); });
        document.getElementById('btnDown').addEventListener('pointerdown', (e) => { e.preventDefault(); sfx.init(); slide(); });

        document.getElementById('muteBtn').addEventListener('click', () => {
            sfx.init();
            const m = sfx.toggle();
            document.getElementById('muteBtn').textContent = m ? '🔇' : '🔊';
        });

        // ============================================================
        // 5. ПЕРСПЕКТИВА 2.5D (ПРОЕКЦИЯ)
        // ============================================================
        function getHorizonY() { return H * 0.30; }
        function getPlayerScreenY() { return H * 0.78; }

        // z = 0 у игрока, z = 1 на горизонте
        function project(laneFloat, z) {
            const p = Math.pow(1 - z, 1.85);
            const hy = getHorizonY();
            const py = getPlayerScreenY();
            const y = hy + (py - hy) * p;
            const roadW = W * 0.88 * p + W * 0.10 * (1 - p);
            const laneW = roadW / 3;
            const x = W * 0.5 + (laneFloat - 1) * laneW;
            const scale = 0.22 + 0.95 * p;
            return { x, y, scale, laneW, roadW };
        }
        function getScreenX(laneFloat, z) { return project(laneFloat, z).x; }
        function getGroundY(z) { return project(1, z).y; }

        function getSurfaceHeight(laneFloat, zCheck) {
            let maxH = 0;
            for (const ent of entities) {
                if (ent.type === 'train' || ent.type === 'cargo') {
                    const dl = Math.abs(ent.lane - laneFloat);
                    if (dl < 0.42 && zCheck >= ent.z - ent.len && zCheck <= ent.z + 0.04) {
                        maxH = Math.max(maxH, ent.height);
                    }
                }
            }
            return maxH;
        }

        // ============================================================
        // 6. ГЕНЕРАЦИЯ ПРЕПЯТСТВИЙ, ПОЕЗДОВ И БОНУСОВ
        // ============================================================
        function spawnWave() {
            const chosenTrain = TRAINS[saveData.train];
            const r = Math.random();

            if (r < 0.38) {
                // Поезд на 1 или 2 путях (по которому можно бежать по крыше!)
                const lane = Math.floor(Math.random() * 3);
                const trainKeys = ['sapsan', 'tgv', 'shinkansen', 'maglev'];
                const tKey = Math.random() < 0.5 ? chosenTrain.id : trainKeys[Math.floor(Math.random() * trainKeys.length)];
                const isCargo = Math.random() < 0.3;
                const oncoming = !isCargo && Math.random() < 0.32;
                const len = isCargo ? 0.24 : 0.28;
                const height = isCargo ? 58 : 72;

                entities.push({
                    type: isCargo ? 'cargo' : 'train',
                    trainId: tKey,
                    lane,
                    z: 1.05,
                    len,
                    height,
                    oncoming,
                    extraSpeed: oncoming ? 0.28 : 0.0
                });

                if (oncoming) sfx.playHorn();

                // Цепочка монет на крыше поезда
                for (let i = 0; i < 4; i++) {
                    entities.push({
                        type: 'coin',
                        lane,
                        z: 1.05 - i * 0.06,
                        yOffset: height + 18,
                        collected: false
                    });
                }
            } else if (r < 0.60) {
                // Арка контактной сети (нужно присесть)
                const lane = Math.floor(Math.random() * 3);
                entities.push({
                    type: 'arch',
                    lane,
                    z: 1.02,
                    len: 0.04,
                    height: 44
                });
                // Монета под аркой
                entities.push({
                    type: 'coin',
                    lane,
                    z: 1.02,
                    yOffset: 10,
                    collected: false
                });
            } else if (r < 0.78) {
                // Шлагбаум или ремонтная бригада
                const lane = Math.floor(Math.random() * 3);
                entities.push({
                    type: 'barrier',
                    lane,
                    z: 1.02,
                    len: 0.03,
                    height: 36
                });
                // Монеты по соседнему пути
                const altLane = (lane + (Math.random() < 0.5 ? 1 : 2)) % 3;
                for (let i = 0; i < 3; i++) {
                    entities.push({
                        type: 'coin',
                        lane: altLane,
                        z: 1.02 - i * 0.05,
                        yOffset: 16,
                        collected: false
                    });
                }
            } else if (r < 0.90) {
                // Патрульный охранник на пути
                const lane = Math.floor(Math.random() * 3);
                entities.push({
                    type: 'patrol',
                    lane,
                    z: 1.02,
                    len: 0.03,
                    height: 55
                });
            } else {
                // Бонус!
                const lane = Math.floor(Math.random() * 3);
                const kinds = ['turbo', 'magnet', 'jump'];
                const kind = kinds[Math.floor(Math.random() * kinds.length)];
                entities.push({
                    type: 'powerup',
                    kind,
                    lane,
                    z: 1.02,
                    yOffset: 24,
                    collected: false
                });
            }
        }

        function spawnDust(x, y, color, count = 6) {
            for (let i = 0; i < count; i++) {
                particles.push({
                    x, y,
                    vx: (Math.random() - 0.5) * 140,
                    vy: -Math.random() * 110 - 20,
                    life: 0.35 + Math.random() * 0.25,
                    maxLife: 0.6,
                    size: 3 + Math.random() * 4,
                    color
                });
            }
        }

        function triggerShake(mag, dur) {
            if (!saveData.effects) return;
            shakeMag = mag;
            shakeTime = dur;
        }

        // ============================================================
        // 7. ОБНОВЛЕНИЕ ЛОГИКИ (60 FPS)
        // ============================================================
        function update(dt) {
            if (state === 'climb') {
                worldTime += dt;
                climbState.bob = Math.max(0, climbState.bob - dt * 5);
                if (shakeTime > 0) shakeTime = Math.max(0, shakeTime - dt);
                return;
            }
            if (state !== 'play') return;
            worldTime += dt;

            const chosen = TRAINS[saveData.train];
            // Плавный рост скорости
            const targetSpeed = chosen.baseSpeed + Math.min(22, distance * 0.008);
            const turboBoost = player.turbo > 0 ? 18 : 0;
            speed += (targetSpeed + turboBoost - speed) * Math.min(1, dt * 3);

            const zSpeed = (speed / 65) * dt;
            distance += speed * dt * 0.9;
            score = Math.floor(distance * (player.turbo > 0 ? 2 : 1) + runCoins * 10);

            const speedKmh = Math.min(chosen.maxSpeedKmh + (player.turbo > 0 ? 120 : 0), Math.round(110 + speed * 7.2));
            if (speedKmh > maxSpeedKmh) maxSpeedKmh = speedKmh;

            // Смена локаций каждые 450м
            locIndex = Math.floor(distance / 450) % LOCATIONS.length;

            // Звук стука колес
            sfx.playClack(speed * dt * 8);

            // Тряска камеры
            if (shakeTime > 0) shakeTime = Math.max(0, shakeTime - dt);

            // Таймеры бонусов
            if (player.turbo > 0) player.turbo = Math.max(0, player.turbo - dt);
            if (player.magnet > 0) player.magnet = Math.max(0, player.magnet - dt);
            if (player.superJump > 0) player.superJump = Math.max(0, player.superJump - dt);
            if (player.invuln > 0) player.invuln = Math.max(0, player.invuln - dt);

            // Таймеры удара и индикатор перезарядки
            if (player.punchTimer > 0) player.punchTimer = Math.max(0, player.punchTimer - dt);
            if (player.punchCooldown > 0) {
                player.punchCooldown = Math.max(0, player.punchCooldown - dt);
                const pct = Math.min(100, (player.punchCooldown / 1.15) * 100);
                document.getElementById('punchCooldownOverlay').style.height = pct + '%';
                document.getElementById('btnPunch').classList.add('cooldown');
            } else {
                document.getElementById('punchCooldownOverlay').style.height = '0%';
                document.getElementById('btnPunch').classList.remove('cooldown');
            }

            // Плавная смена пути
            player.laneX += (player.lane - player.laneX) * Math.min(1, dt * 15);
            player.runCycle += dt * (10 + speed * 0.25);

            // Подкат
            if (player.sliding) {
                player.slideTimer -= dt;
                if (player.slideTimer <= 0) player.sliding = false;
            }

            // Физика прыжка и приземления на крыши поездов
            const prevY = player.y;
            const groundY = getSurfaceHeight(player.laneX, 0);
            player.vy -= 42 * dt;
            player.y += player.vy * dt * 5.2;

            if (player.y <= groundY) {
                if (prevY > groundY + 12) {
                    spawnDust(getScreenX(player.laneX, 0), getGroundY(0) - groundY * 1.4, '#cbd5e1', 7);
                }
                player.y = groundY;
                player.vy = 0;
                player.onTrain = groundY > 0;
            } else {
                player.onTrain = false;
            }

            // Охранник позади
            guard.laneX += (player.laneX - guard.laneX) * Math.min(1, dt * 7);
            guard.runCycle += dt * 14;
            if (player.stumbles > 0) {
                guard.dist += (0.28 - guard.dist) * dt * 3;
                guard.whistleCooldown -= dt;
                if (guard.whistleCooldown <= 0) {
                    sfx.playWhistle();
                    guard.whistleCooldown = 3.5;
                }
            } else {
                guard.dist += (0.95 - guard.dist) * dt * 0.5;
            }

            // Спавн объектов
            spawnTimer -= dt;
            if (spawnTimer <= 0) {
                spawnWave();
                spawnTimer = Math.max(0.45, 1.05 - speed * 0.011);
            }

            // Обновление объектов и коллизии
            for (let i = entities.length - 1; i >= 0; i--) {
                const ent = entities[i];
                const extra = ent.extraSpeed ? ent.extraSpeed * dt : 0;
                ent.z -= zSpeed + extra;

                // Магнит для монет
                if (ent.type === 'coin' && !ent.collected && (player.magnet > 0 || player.turbo > 0) && ent.z < 0.35 && ent.z > -0.05) {
                    ent.lane += (player.laneX - ent.lane) * Math.min(1, dt * 12);
                }

                // Проверка столкновений в зоне игрока
                if (ent.z < 0.05 && ent.z > -0.06) {
                    const dl = Math.abs(ent.lane - player.laneX);
                    if (ent.type === 'coin' && !ent.collected && dl < 0.52) {
                        const dy = Math.abs((ent.yOffset || 15) - player.y);
                        if (dy < 45 || player.magnet > 0 || player.turbo > 0) {
                            ent.collected = true;
                            runCoins++;
                            sfx.playCoin();
                            spawnDust(getScreenX(ent.lane, ent.z), getGroundY(ent.z) - (ent.yOffset || 15), '#facc15', 5);
                        }
                    } else if (ent.type === 'powerup' && !ent.collected && dl < 0.5) {
                        ent.collected = true;
                        sfx.playPowerup();
                        if (ent.kind === 'turbo') { player.turbo = 6; player.invuln = 6; }
                        if (ent.kind === 'magnet') player.magnet = 8;
                        if (ent.kind === 'jump') player.superJump = 8;
                        triggerShake(6, 0.25);
                        spawnDust(getScreenX(ent.lane, ent.z), getGroundY(ent.z) - 24, '#38bdf8', 12);
                    } else if ((ent.type === 'arch' || ent.type === 'barrier' || ent.type === 'patrol') && dl < 0.38 && player.invuln <= 0) {
                        let hit = false;
                        if (ent.type === 'arch' && !player.sliding && player.y < 38) hit = true;
                        if (ent.type === 'barrier' && player.y < 26) hit = true;
                        if (ent.type === 'patrol' && player.y < 42) hit = true;

                        if (hit) {
                            handleStumble(ent.type === 'patrol' ? tr('reasonPatrol') : tr('reasonStumble'));
                            entities.splice(i, 1);
                            continue;
                        }
                    } else if ((ent.type === 'train' || ent.type === 'cargo') && dl < 0.36 && player.invuln <= 0) {
                        // Врезался в лоб встречного или зад поезда, если не запрыгнул на крышу
                        if (player.y < ent.height - 20 && ent.z > -0.02) {
                            handleStumble(ent.oncoming ? tr('reasonOncoming') : tr('reasonRoof'));
                            entities.splice(i, 1);
                            continue;
                        }
                    }
                }

                if (ent.z < -0.35 || ent.collected) {
                    entities.splice(i, 1);
                }
            }

            // Искры от пантографа и частицы
            if (Math.random() < 0.22 && (player.turbo > 0 || speed > 36)) {
                windLines.push({
                    x: Math.random() * W,
                    y: Math.random() * H * 0.7,
                    len: 30 + Math.random() * 60,
                    speed: 550 + Math.random() * 350,
                    alpha: 0.25 + Math.random() * 0.35
                });
            }
            for (let i = windLines.length - 1; i >= 0; i--) {
                const wl = windLines[i];
                wl.y += wl.speed * dt;
                if (wl.y > H) windLines.splice(i, 1);
            }
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx * dt;
                p.y += p.vy * dt;
                p.vy += 320 * dt;
                p.life -= dt;
                if (p.life <= 0) particles.splice(i, 1);
            }

            // Обновление HUD
            updateHUD(speedKmh);
        }

        function handleStumble(reason) {
            sfx.playHit();
            sfx.playWhistle();
            triggerShake(12, 0.35);
            player.stumbles++;
            player.invuln = 1.2;
            spawnDust(getScreenX(player.laneX, 0), getGroundY(0) - 20, '#ef4444', 14);

            if (player.stumbles >= 2) {
                endGame(reason);
            } else {
                guard.dist = 0.25;
                guard.whistleCooldown = 2.0;
            }
        }

        function endGame(reason) {
            state = 'gameover';
            saveData.coins += runCoins;
            if (score > saveData.best) saveData.best = score;
            persist();

            document.getElementById('hud').classList.add('hidden');
            document.getElementById('touchControls').classList.add('hidden');
            document.getElementById('climbUI').classList.add('hidden');
            document.getElementById('climbUI').classList.remove('flex');
            document.getElementById('overScore').textContent = score;
            document.getElementById('overBest').textContent = saveData.best;
            document.getElementById('overCoins').textContent = '+' + runCoins;
            document.getElementById('overSpeed').textContent = maxSpeedKmh + ' ' + tr('kmh');
            document.getElementById('overSubtitle').textContent = reason;
            document.getElementById('gameOverMenu').classList.remove('hidden');
            document.getElementById('gameOverMenu').classList.add('flex');
        }

        function updateHUD(speedKmh) {
            document.getElementById('hudLocation').textContent = tr('locations')[locIndex] || LOCATIONS[locIndex].name;
            document.getElementById('hudScore').textContent = score;
            document.getElementById('hudSpeed').textContent = speedKmh + ' ' + tr('kmh');
            document.getElementById('hudMult').textContent = player.turbo > 0 ? '2' : '1';
            document.getElementById('hudCoins').textContent = runCoins;

            const guardEl = document.getElementById('guardAlert');
            if (player.stumbles > 0) guardEl.classList.remove('hidden');
            else guardEl.classList.add('hidden');

            const pBox = document.getElementById('hudPowerups');
            let html = '';
            if (player.turbo > 0) html += `<div class="glass rounded-xl px-2.5 py-1 text-[11px] font-extrabold text-cyan-300 border-cyan-400/50">⚡ ${tr('turbo')} ${Math.ceil(player.turbo)}с</div>`;
            if (player.magnet > 0) html += `<div class="glass rounded-xl px-2.5 py-1 text-[11px] font-extrabold text-amber-300 border-amber-400/50">🧲 ${Math.ceil(player.magnet)}с</div>`;
            if (player.superJump > 0) html += `<div class="glass rounded-xl px-2.5 py-1 text-[11px] font-extrabold text-lime-300 border-lime-400/50">🦘 ${Math.ceil(player.superJump)}с</div>`;
            pBox.innerHTML = html;
        }

        // ============================================================
        // 8. ОТРИСОВКА 2.5D МИРА
        // ============================================================
        function render() {
            if (state === 'climb') {
                renderClimbScene();
                return;
            }
            const loc = LOCATIONS[locIndex];
            const hy = getHorizonY();

            ctx.save();
            if (shakeTime > 0) {
                ctx.translate((Math.random() - 0.5) * shakeMag, (Math.random() - 0.5) * shakeMag);
            }

            // Небо
            const skyGrad = ctx.createLinearGradient(0, 0, 0, hy + 20);
            skyGrad.addColorStop(0, loc.skyTop);
            skyGrad.addColorStop(1, loc.skyBot);
            ctx.fillStyle = skyGrad;
            ctx.fillRect(0, 0, W, hy + 40);

            // Солнце / Луна
            ctx.fillStyle = loc.night ? '#e2e8f0' : '#fef08a';
            ctx.beginPath();
            ctx.arc(W * 0.76, hy * 0.45, loc.night ? 18 : 26, 0, Math.PI * 2);
            ctx.fill();

            // Параллакс здания / фон
            ctx.fillStyle = loc.bldg;
            const bCount = 12;
            const scrollX = (distance * 0.15) % 80;
            for (let i = 0; i < bCount; i++) {
                const bw = W / bCount + 12;
                const bx = i * (W / bCount) - (scrollX % bw) * 0.25;
                const bh = 30 + ((i * 37) % 55);
                ctx.fillRect(bx, hy - bh + 6, bw - 4, bh);
                // Окна
                ctx.fillStyle = loc.lights;
                for (let r = 0; r < 3; r++) {
                    if ((i + r) % 2 === 0) ctx.fillRect(bx + 6, hy - bh + 16 + r * 14, 5, 7);
                }
                ctx.fillStyle = loc.bldg;
            }

            // Земля
            ctx.fillStyle = loc.ground;
            ctx.fillRect(0, hy, W, H - hy);

            // Насыпь (трапеция путей)
            const topP = project(1, 0.99);
            const botP = project(1, -0.2);
            ctx.fillStyle = loc.ballasts;
            ctx.beginPath();
            ctx.moveTo(topP.x - topP.roadW * 0.56, hy);
            ctx.lineTo(topP.x + topP.roadW * 0.56, hy);
            ctx.lineTo(botP.x + botP.roadW * 0.62, H);
            ctx.lineTo(botP.x - botP.roadW * 0.62, H);
            ctx.closePath();
            ctx.fill();

            // Шпалы
            const tieOffset = (distance * 0.08) % 0.08;
            ctx.strokeStyle = 'rgba(15, 23, 42, 0.45)';
            for (let z = tieOffset; z < 1; z += 0.08) {
                const pr = project(1, z);
                ctx.lineWidth = Math.max(1, 4.5 * pr.scale);
                ctx.beginPath();
                ctx.moveTo(pr.x - pr.roadW * 0.52, pr.y);
                ctx.lineTo(pr.x + pr.roadW * 0.52, pr.y);
                ctx.stroke();
            }

            // 3 пары рельс
            ctx.strokeStyle = loc.night ? '#64748b' : '#cbd5e1';
            for (let lane = 0; lane < 3; lane++) {
                for (const offset of [-0.28, 0.28]) {
                    const p1 = project(lane + offset, 0.99);
                    const p2 = project(lane + offset, -0.18);
                    ctx.lineWidth = 2.6;
                    ctx.beginPath();
                    ctx.moveTo(p1.x, p1.y);
                    ctx.lineTo(p2.x, p2.y);
                    ctx.stroke();
                }
            }

            // Столбы ЛЭП
            const poleOffset = (distance * 0.04) % 0.25;
            for (let z = poleOffset; z < 0.98; z += 0.25) {
                const pr = project(1, z);
                const ph = 150 * pr.scale;
                const pw = Math.max(2, 6 * pr.scale);
                ctx.fillStyle = '#0f172a';
                ctx.fillRect(pr.x - pr.roadW * 0.58, pr.y - ph, pw, ph);
                ctx.fillRect(pr.x + pr.roadW * 0.58 - pw, pr.y - ph, pw, ph);
                // Поперечина
                ctx.fillRect(pr.x - pr.roadW * 0.58, pr.y - ph, pr.roadW * 1.16, Math.max(1.5, 3 * pr.scale));
                // Фонарь в тоннеле
                if (loc.night) {
                    ctx.fillStyle = '#38bdf8';
                    ctx.beginPath();
                    ctx.arc(pr.x - pr.roadW * 0.56, pr.y - ph + 6, 4 * pr.scale, 0, Math.PI * 2);
                    ctx.arc(pr.x + pr.roadW * 0.56, pr.y - ph + 6, 4 * pr.scale, 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            // Сортировка объектов по глубине (от дальних к ближним)
            const sorted = [...entities].sort((a, b) => b.z - a.z);
            for (const ent of sorted) {
                if (ent.z > 1.05 || ent.z < -0.25) continue;
                drawEntity(ent);
            }

            // Отрисовка игрока
            drawRunner(player.laneX, 0, player.y, player.sliding, player.runCycle, SKINS.find(s => s.id === saveData.skin) || SKINS[0], player.turbo > 0);

            // Отрисовка охранника позади
            if (guard.dist < 0.85) {
                const gScale = 0.72 + (1 - guard.dist) * 0.22;
                const gx = getScreenX(guard.laneX, -0.05) + (player.laneX - guard.laneX) * 10;
                const gy = getGroundY(0) + 46 + guard.dist * 32;
                drawGuardAt(gx, gy, gScale, guard.runCycle);
            }

            // Линии ветра (скорость)
            ctx.strokeStyle = 'rgba(255,255,255,0.28)';
            for (const wl of windLines) {
                ctx.lineWidth = 1.5;
                ctx.beginPath();
                ctx.moveTo(wl.x, wl.y);
                ctx.lineTo(wl.x, wl.y + wl.len);
                ctx.stroke();
            }

            // Частицы
            for (const p of particles) {
                ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;

            // Динамическая виньетка (если включены эффекты)
            if (saveData.effects) {
                const vg = ctx.createRadialGradient(W / 2, H / 2, Math.min(W, H) * 0.35, W / 2, H / 2, Math.max(W, H) * 0.72);
                vg.addColorStop(0, 'rgba(0,0,0,0)');
                vg.addColorStop(1, saveData.shader === 'neon' ? 'rgba(6,182,212,0.28)' : saveData.shader === 'golden' ? 'rgba(234,88,12,0.25)' : 'rgba(0,0,0,0.42)');
                ctx.fillStyle = vg;
                ctx.fillRect(0, 0, W, H);
            }

            ctx.restore();
        }

        function renderClimbScene() {
            const tInfo = TRAINS[saveData.train] || TRAINS.sapsan;
            const skin = SKINS.find(s => s.id === saveData.skin) || SKINS[0];

            ctx.save();
            if (shakeTime > 0) {
                ctx.translate((Math.random() - 0.5) * shakeMag, (Math.random() - 0.5) * shakeMag);
            }

            // Фон неба и движущийся состав
            const bg = ctx.createLinearGradient(0, 0, 0, H);
            bg.addColorStop(0, '#0f172a');
            bg.addColorStop(1, '#1e293b');
            ctx.fillStyle = bg;
            ctx.fillRect(0, 0, W, H);

            const roofOffset = (climbState.progress / 100) * (H * 0.25);
            const wallTop = H * 0.12 + roofOffset;

            // Стена вагона поезда
            ctx.fillStyle = tInfo.body;
            ctx.fillRect(W * 0.08, wallTop, W * 0.84, H - wallTop);
            ctx.fillStyle = tInfo.roof;
            ctx.fillRect(W * 0.06, wallTop - 22, W * 0.88, 28);

            // Фирменные полосы
            ctx.fillStyle = tInfo.stripe1;
            ctx.fillRect(W * 0.08, wallTop + 120, W * 0.84, 34);
            ctx.fillStyle = tInfo.stripe2;
            ctx.fillRect(W * 0.08, wallTop + 154, W * 0.84, 14);

            // Поручни для лазанья (слева и справа)
            ctx.strokeStyle = '#94a3b8';
            ctx.lineWidth = 8;
            ctx.lineCap = 'round';
            const leftRailX = W * 0.34;
            const rightRailX = W * 0.66;
            for (let y = wallTop + 30; y < H; y += 70) {
                ctx.beginPath();
                ctx.moveTo(leftRailX - 18, y);
                ctx.lineTo(leftRailX + 18, y);
                ctx.moveTo(rightRailX - 18, y);
                ctx.lineTo(rightRailX + 18, y);
                ctx.stroke();
            }

            // Персонаж (вид со спины, лезет вверх)
            const charY = H * 0.72 - (climbState.progress / 100) * (H * 0.42) - climbState.bob * 10;
            const cx = W * 0.5;
            const lArmLift = climbState.leftArmY * 45;
            const rArmLift = climbState.rightArmY * 45;

            // Левая и правая руки
            ctx.strokeStyle = skin.hoodie;
            ctx.lineWidth = 18;
            ctx.beginPath();
            ctx.moveTo(cx - 28, charY - 22);
            ctx.lineTo(leftRailX, charY - 68 - lArmLift);
            ctx.moveTo(cx + 28, charY - 22);
            ctx.lineTo(rightRailX, charY - 68 - rArmLift);
            ctx.stroke();

            // Ладони
            ctx.fillStyle = '#fde68a';
            ctx.beginPath();
            ctx.arc(leftRailX, charY - 68 - lArmLift, 11, 0, Math.PI * 2);
            ctx.arc(rightRailX, charY - 68 - rArmLift, 11, 0, Math.PI * 2);
            ctx.fill();

            // Корпус (худи)
            ctx.fillStyle = skin.hoodie;
            ctx.beginPath();
            ctx.roundRect(cx - 34, charY - 38, 68, 76, 18);
            ctx.fill();

            // Ноги
            ctx.strokeStyle = skin.pants;
            ctx.lineWidth = 20;
            ctx.beginPath();
            ctx.moveTo(cx - 18, charY + 34);
            ctx.lineTo(cx - 24, charY + 86);
            ctx.moveTo(cx + 18, charY + 34);
            ctx.lineTo(cx + 24, charY + 86);
            ctx.stroke();

            // Голова и кепка
            ctx.fillStyle = '#fde68a';
            ctx.beginPath();
            ctx.arc(cx, charY - 56, 20, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = skin.cap;
            ctx.beginPath();
            ctx.arc(cx, charY - 62, 20, Math.PI, 0);
            ctx.fill();

            ctx.restore();
        }

        function drawGuardAt(x, y, s, cycle) {
            ctx.save();
            ctx.translate(x, y);
            ctx.scale(s, s);
            const swing = Math.sin(cycle) * 8;
            // Ноги
                // Голова и кепка
                ctx.fillStyle = '#fde68a';
                ctx.beginPath();
                ctx.arc(0, -54, 10, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = skin.cap;
                ctx.beginPath();
                ctx.arc(0, -56, 10, Math.PI, 0);
                ctx.fill();

                // Эффект удара (вспышка)
                if (player.punchTimer > 0) {
                    ctx.fillStyle = 'rgba(249, 115, 22, 0.8)';
                    ctx.beginPath();
                    ctx.arc(0, -40, 28 * (player.punchTimer / 0.28 + 0.4), 0, Math.PI * 2);
                    ctx.fill();
                    ctx.fillStyle = '#fef08a';
                    ctx.beginPath();
                    ctx.arc(0, -40, 14, 0, Math.PI * 2);
                    ctx.fill();
                }
            }
            ctx.restore();
        }

        // ============================================================
        // 9. ИНТЕРФЕЙС МЕНЮ, НАСТРОЙКИ, ШЕЙДЕРЫ И ЗАПУСК
        // ============================================================
        function applyShader() {
            canvas.classList.remove('shader-neon', 'shader-golden', 'shader-vhs');
            const ov = document.getElementById('shaderOverlay');
            ov.className = '';
            if (saveData.shader === 'neon') {
                canvas.classList.add('shader-neon');
                ov.style.background = 'radial-gradient(circle, rgba(56,189,248,0.06) 0%, rgba(168,85,247,0.18) 100%)';
            } else if (saveData.shader === 'golden') {
                canvas.classList.add('shader-golden');
                ov.style.background = 'linear-gradient(180deg, rgba(249,115,22,0.18) 0%, rgba(168,85,247,0.12) 100%)';
            } else if (saveData.shader === 'vhs') {
                canvas.classList.add('shader-vhs');
                ov.classList.add('vhs-scanlines');
                ov.style.background = '';
            } else {
                ov.style.background = '';
            }
        }

        function applyControlMode() {
            const tc = document.getElementById('touchControls');
            if (state !== 'play') {
                tc.classList.add('hidden');
                return;
            }
            if (saveData.ctrlMode === 'swipes') {
                tc.classList.add('hidden');
            } else {
                tc.classList.remove('hidden');
            }
        }

        function applyLanguage() {
            document.getElementById('gameMainTitle').textContent = tr('title');
            document.getElementById('gameSubtitle').textContent = tr('subtitle');
            document.getElementById('menuBestLabel').textContent = tr('best');
            document.getElementById('chooseTrainLabel').textContent = tr('chooseTrain');
            document.getElementById('chooseSkinLabel').textContent = tr('chooseSkin');
            document.getElementById('startBtn').textContent = tr('play');
            document.getElementById('menuControlsHint').innerHTML = tr('controlsHint');
            document.getElementById('guardAlert').textContent = tr('guardAlert');
            document.getElementById('btnPunchText').textContent = tr('punch');
            document.getElementById('btnClimbSideText').textContent = tr('climbSide');
            document.getElementById('climbTitle').textContent = tr('climbTitle');
            document.getElementById('climbHint').textContent = tr('climbHint');
            document.getElementById('climbLeftLabel').textContent = tr('climbLeft');
            document.getElementById('climbRightLabel').textContent = tr('climbRight');
            document.getElementById('settingsTitle').textContent = tr('settings');
            document.getElementById('setLangLabel').textContent = tr('lang');
            document.getElementById('setShaderLabel').textContent = tr('shader');
            document.getElementById('shBtnStandard').textContent = tr('shStandard');
            document.getElementById('shBtnNeon').textContent = tr('shNeon');
            document.getElementById('shBtnGolden').textContent = tr('shGolden');
            document.getElementById('shBtnVhs').textContent = tr('shVhs');
            document.getElementById('setControlLabel').textContent = tr('controlMode');
            document.getElementById('ctrlBoth').textContent = tr('ctrlBoth');
            document.getElementById('ctrlButtons').textContent = tr('ctrlButtons');
            document.getElementById('ctrlSwipes').textContent = tr('ctrlSwipes');
            document.getElementById('setSwipeSensLabel').textContent = tr('swipeSens');
            document.getElementById('setSoundLabel').textContent = tr('sound');
            document.getElementById('setEffectsLabel').textContent = tr('effects');
            document.getElementById('saveSettingsBtn').textContent = tr('done');
            document.getElementById('overTitle').textContent = tr('overTitle');
            document.getElementById('overScoreLabel').textContent = tr('overScore');
            document.getElementById('overBestLabel').textContent = tr('overBest');
            document.getElementById('overCoinsLabel').textContent = tr('overCoins');
            document.getElementById('overSpeedLabel').textContent = tr('overSpeed');
            document.getElementById('retryBtn').textContent = tr('retry');
            document.getElementById('toMenuBtn').textContent = tr('toMenu');
        }

        function updateSettingsUI() {
            document.querySelectorAll('.lang-btn').forEach(b => {
                b.classList.toggle('ring-2', b.dataset.lang === saveData.lang);
                b.classList.toggle('ring-sky-400', b.dataset.lang === saveData.lang);
                b.classList.toggle('bg-sky-500/30', b.dataset.lang === saveData.lang);
            });
            document.querySelectorAll('.shader-btn').forEach(b => {
                b.classList.toggle('ring-2', b.dataset.shader === saveData.shader);
                b.classList.toggle('ring-sky-400', b.dataset.shader === saveData.shader);
                b.classList.toggle('bg-sky-500/30', b.dataset.shader === saveData.shader);
            });
            document.querySelectorAll('.ctrl-mode-btn').forEach(b => {
                b.classList.toggle('ring-2', b.dataset.ctrl === saveData.ctrlMode);
                b.classList.toggle('ring-sky-400', b.dataset.ctrl === saveData.ctrlMode);
                b.classList.toggle('bg-sky-500/30', b.dataset.ctrl === saveData.ctrlMode);
            });
            document.getElementById('swipeSensRange').value = saveData.swipeSens;
            document.getElementById('swipeSensVal').textContent = saveData.swipeSens + 'px';
            document.getElementById('toggleSound').checked = !saveData.muted;
            document.getElementById('toggleEffects').checked = saveData.effects;
        }

        function openSettings() {
            updateSettingsUI();
            document.getElementById('settingsModal').classList.remove('hidden');
            document.getElementById('settingsModal').classList.add('flex');
        }
        function closeSettings() {
            document.getElementById('settingsModal').classList.add('hidden');
            document.getElementById('settingsModal').classList.remove('flex');
        }

        document.getElementById('menuSettingsBtn').addEventListener('click', openSettings);
        document.getElementById('hudSettingsBtn').addEventListener('click', openSettings);
        document.getElementById('closeSettingsBtn').addEventListener('click', closeSettings);
        document.getElementById('saveSettingsBtn').addEventListener('click', closeSettings);

        document.querySelectorAll('.lang-btn').forEach(b => {
            b.addEventListener('click', () => {
                saveData.lang = b.dataset.lang;
                persist();
                applyLanguage();
                updateSettingsUI();
            });
        });
        document.querySelectorAll('.shader-btn').forEach(b => {
            b.addEventListener('click', () => {
                saveData.shader = b.dataset.shader;
                persist();
                applyShader();
                updateSettingsUI();
            });
        });
        document.querySelectorAll('.ctrl-mode-btn').forEach(b => {
            b.addEventListener('click', () => {
                saveData.ctrlMode = b.dataset.ctrl;
                persist();
                applyControlMode();
                updateSettingsUI();
            });
        });
        document.getElementById('swipeSensRange').addEventListener('input', (e) => {
            saveData.swipeSens = Number(e.target.value);
            document.getElementById('swipeSensVal').textContent = saveData.swipeSens + 'px';
            persist();
        });
        document.getElementById('toggleSound').addEventListener('change', (e) => {
            saveData.muted = !e.target.checked;
            sfx.muted = saveData.muted;
            document.getElementById('muteBtn').textContent = saveData.muted ? '🔇' : '🔊';
            persist();
        });
        document.getElementById('toggleEffects').addEventListener('change', (e) => {
            saveData.effects = e.target.checked;
            persist();
        });

        function renderMenus() {
            document.getElementById('menuBest').textContent = saveData.best;
            document.getElementById('menuCoins').textContent = saveData.coins;

            const tGrid = document.getElementById('trainSelector');
            tGrid.innerHTML = Object.values(TRAINS).map(t => `
                <button data-train="${t.id}" class="train-card glass rounded-2xl p-3 text-left transition active:scale-95 ${saveData.train === t.id ? 'selected' : ''}">
                    <div class="flex items-center justify-between">
                        <span class="font-black text-sm text-white">${t.name}</span>
                        <span class="text-[10px] font-extrabold px-1.5 py-0.5 rounded bg-sky-500/30 text-sky-200">${t.badge}</span>
                    </div>
                    <div class="text-[11px] text-slate-300 mt-1">${t.desc}</div>
                    <div class="h-1.5 w-full rounded-full mt-2 overflow-hidden flex">
                        <div class="h-full w-1/2" style="background:${t.body}"></div>
                        <div class="h-full w-1/3" style="background:${t.stripe1}"></div>
                        <div class="h-full w-1/6" style="background:${t.stripe2}"></div>
                    </div>
                </button>
            `).join('');
            tGrid.querySelectorAll('button').forEach(btn => {
                btn.addEventListener('click', () => {
                    saveData.train = btn.dataset.train;
                    persist();
                    renderMenus();
                });
            });

            const sBox = document.getElementById('skinSelector');
            sBox.innerHTML = SKINS.map(sk => `
                <button data-skin="${sk.id}" class="flex-1 py-2 rounded-xl flex flex-col items-center gap-1 transition ${saveData.skin === sk.id ? 'bg-white/20 ring-2 ring-sky-400' : 'opacity-75'}">
                    <span class="w-6 h-6 rounded-full border border-white/50 shadow" style="background:${sk.hoodie}"></span>
                    <span class="text-[10px] font-bold">${sk.name}</span>
                </button>
            `).join('');
            sBox.querySelectorAll('button').forEach(btn => {
                btn.addEventListener('click', () => {
                    saveData.skin = btn.dataset.skin;
                    persist();
                    renderMenus();
                });
            });
        }

        function startGame() {
            sfx.init();
            sfx.playHorn();
            distance = 0;
            score = 0;
            runCoins = 0;
            speed = TRAINS[saveData.train].baseSpeed;
            maxSpeedKmh = 120;
            locIndex = 0;
            spawnTimer = 0.6;
            entities = [];
            particles = [];
            windLines = [];

            player.lane = 1;
            player.laneX = 1;
            player.y = 0;
            player.vy = 0;
            player.sliding = false;
            player.slideTimer = 0;
            player.stumbles = 0;
            player.invuln = 0;
            player.punchTimer = 0;
            player.punchCooldown = 0;
            player.turbo = 0;
            player.magnet = 0;
            player.superJump = 0;

            guard.dist = 0.65;
            guard.laneX = 1;

            // В начале забега — фаза лазанья на крышу поезда (L/R)
            startClimb(false);
        }

        document.getElementById('startBtn').addEventListener('click', startGame);
        document.getElementById('retryBtn').addEventListener('click', startGame);
        document.getElementById('toMenuBtn').addEventListener('click', () => {
            state = 'menu';
            document.getElementById('gameOverMenu').classList.add('hidden');
            document.getElementById('gameOverMenu').classList.remove('flex');
            document.getElementById('climbUI').classList.add('hidden');
            document.getElementById('climbUI').classList.remove('flex');
            document.getElementById('hud').classList.add('hidden');
            document.getElementById('touchControls').classList.add('hidden');
            document.getElementById('mainMenu').classList.remove('hidden');
            renderMenus();
        });

        // Игровой цикл
        function loop(ts) {
            if (!lastTime) lastTime = ts;
            const dt = Math.min(0.05, (ts - lastTime) / 1000);
            lastTime = ts;
            update(dt);
            render();
            requestAnimationFrame(loop);
        }

        window.onload = () => {
            sfx.muted = saveData.muted;
            document.getElementById('muteBtn').textContent = saveData.muted ? '🔇' : '🔊';
            applyLanguage();
            applyShader();
            renderMenus();
            requestAnimationFrame(loop);
        };
    })();
    </script>
</body>
</html>
