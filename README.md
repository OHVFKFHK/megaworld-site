<!DOCTYPE html>
<html lang="ru" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MEGAWORLD — Новогодний сезон 2026</title>

    <!-- Google Fonts: Unbounded & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Unbounded:wght@600;700;800;900&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Unbounded', 'sans-serif'],
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'aurora': 'aurora 20s ease-in-out infinite',
                        'shimmer': 'shimmer 4s linear infinite',
                        'twinkle': 'twinkle 2.4s ease-in-out infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-8px)' },
                        },
                        aurora: {
                            '0%, 100%': { transform: 'translate(0%, 0%) rotate(0deg) scale(1)' },
                            '33%': { transform: 'translate(4%, -3%) rotate(3deg) scale(1.06)' },
                            '66%': { transform: 'translate(-3%, 4%) rotate(-2deg) scale(0.96)' },
                        },
                        shimmer: {
                            '0%': { backgroundPosition: '-200% 0' },
                            '100%': { backgroundPosition: '200% 0' },
                        },
                        twinkle: {
                            '0%, 100%': { opacity: '0.35', transform: 'scale(0.85)' },
                            '50%': { opacity: '1', transform: 'scale(1.22)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #040410;
            color: #ffffff;
            overflow-x: hidden;
        }

        /* Кастомный скроллбар */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #040410;
        }
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, #ffd700, #9b5cf0, #10b981);
            border-radius: 999px;
        }

        /* Северное сияние (Aurora Borealis) + королевское золото */
        .aurora-wrapper {
            position: fixed;
            inset: 0;
            overflow: hidden;
            pointer-events: none;
            z-index: 0;
        }
        .aurora-beam-1 {
            position: absolute;
            top: -25%;
            left: -15%;
            width: 85vw;
            height: 68vh;
            background: radial-gradient(ellipse at center, rgba(16, 185, 129, 0.18) 0%, rgba(155, 92, 240, 0.14) 42%, rgba(4, 4, 16, 0) 74%);
            filter: blur(55px);
            animation: aurora 18s ease-in-out infinite;
        }
        .aurora-beam-2 {
            position: absolute;
            top: -10%;
            right: -20%;
            width: 78vw;
            height: 70vh;
            background: radial-gradient(ellipse at center, rgba(139, 92, 246, 0.22) 0%, rgba(56, 189, 248, 0.14) 45%, rgba(4, 4, 16, 0) 75%);
            filter: blur(60px);
            animation: aurora 22s ease-in-out infinite reverse;
        }
        .aurora-beam-3 {
            position: absolute;
            bottom: -20%;
            left: 15%;
            width: 72vw;
            height: 55vh;
            background: radial-gradient(ellipse at center, rgba(255, 215, 0, 0.12) 0%, rgba(16, 185, 129, 0.1) 45%, rgba(4, 4, 16, 0) 75%);
            filter: blur(65px);
            animation: aurora 25s ease-in-out infinite;
        }

        /* Новогодняя неоновая гирлянда */
        .garland-bar {
            display: flex;
            justify-content: space-around;
            align-items: center;
            height: 14px;
            width: 100%;
            overflow: hidden;
            pointer-events: none;
            border-bottom: 1px solid rgba(255, 215, 0, 0.14);
            background: linear-gradient(90deg, rgba(255,215,0,0.04), rgba(155,92,240,0.07), rgba(16,185,129,0.05), rgba(255,215,0,0.04));
        }
        .bulb {
            width: 7px;
            height: 7px;
            border-radius: 999px;
            animation: twinkle 2.4s ease-in-out infinite;
        }

        /* Стекломорфизм и премиум-карточки */
        .glass-panel {
            background: linear-gradient(160deg, rgba(18, 15, 38, 0.74) 0%, rgba(9, 8, 22, 0.85) 100%);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.09);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }

        .privilege-card {
            background: linear-gradient(155deg, rgba(22, 18, 46, 0.92) 0%, rgba(9, 8, 21, 0.96) 100%);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.09);
            transition: transform 0.18s ease-out, box-shadow 0.35s ease, border-color 0.35s ease;
            transform-style: preserve-3d;
            will-change: transform;
            position: relative;
        }

        .privilege-card::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: inherit;
            padding: 1.5px;
            background: linear-gradient(135deg, rgba(255, 215, 0, 0.45), rgba(16, 185, 129, 0.25), rgba(155, 92, 240, 0.45));
            -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
            -webkit-mask-composite: xor;
            mask-composite: exclude;
            pointer-events: none;
            opacity: 0.45;
            transition: opacity 0.35s ease;
        }

        .privilege-card:hover {
            box-shadow: 0 25px 55px -12px rgba(155, 92, 240, 0.38), 0 0 25px rgba(255, 215, 0, 0.14);
        }

        .privilege-card:hover::before {
            opacity: 1;
        }

        /* Переливающийся блик (Shimmer) */
        .card-shine {
            position: absolute;
            top: 0;
            left: -120%;
            width: 75%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 235, 170, 0.1), rgba(165, 216, 255, 0.1), transparent);
            transform: skewX(-25deg);
            transition: left 0.8s cubic-bezier(0.22, 1, 0.36, 1);
            pointer-events: none;
        }
        .privilege-card:hover .card-shine {
            left: 160%;
        }

        /* Королевское выделение топовых карточек */
        .card-highlight-gold {
            background: linear-gradient(155deg, rgba(38, 28, 54, 0.94) 0%, rgba(12, 10, 24, 0.98) 100%);
            border-color: rgba(255, 215, 0, 0.48);
            box-shadow: 0 15px 40px -10px rgba(255, 215, 0, 0.24);
        }
        .card-highlight-purple {
            border-color: rgba(168, 85, 247, 0.48);
            box-shadow: 0 15px 40px -10px rgba(155, 92, 240, 0.25);
        }
        .card-highlight-red {
            border-color: rgba(255, 92, 92, 0.38);
        }

        /* Анимированный прогресс-бар сезона */
        .season-progress-fill {
            background: linear-gradient(90deg, #10b981, #9b5cf0, #ffd700, #10b981);
            background-size: 200% 100%;
            animation: shimmer 4s linear infinite;
        }

        /* Модальные окна */
        .modal-backdrop {
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.25s ease;
        }
        .modal-backdrop.active {
            opacity: 1;
            pointer-events: auto;
        }
        .modal-content {
            transform: scale(0.95) translateY(10px);
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .modal-backdrop.active .modal-content {
            transform: scale(1) translateY(0);
        }
    </style>
</head>
<body class="antialiased selection:bg-amber-400 selection:text-slate-950">

    <!-- Северное сияние и интерактивный Canvas со снегопадом, звёздной пылью и золотыми искрами -->
    <div class="aurora-wrapper">
        <div class="aurora-beam-1"></div>
        <div class="aurora-beam-2"></div>
        <div class="aurora-beam-3"></div>
    </div>
    <canvas id="snow-canvas" class="fixed inset-0 pointer-events-none z-0"></canvas>

    <!-- Всплывающее уведомление (Toast) -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="glass-panel border border-amber-400/40 shadow-2xl shadow-purple-500/25 rounded-2xl px-5 py-3.5 flex items-center gap-3">
            <div class="w-8 h-8 rounded-full bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-emerald-400 shrink-0">
                <i data-lucide="check" class="w-4 h-4"></i>
            </div>
            <div>
                <p id="toast-title" class="text-sm font-bold text-white">IP скопирован!</p>
                <p id="toast-desc" class="text-xs text-sky-200/80 font-mono">MEGAWORLDMEGA.aternos.me</p>
            </div>
        </div>
    </div>

    <!-- Навигация с новогодней гирляндой -->
    <header class="sticky top-0 z-40 border-b border-amber-400/15 bg-[#040410]/85 backdrop-blur-xl shadow-lg shadow-black/40">
        <!-- Новогодняя неоновая гирлянда -->
        <div class="garland-bar" id="garland-bar" aria-hidden="true"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
            <!-- Логотип -->
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-amber-300 via-yellow-500 to-purple-600 p-[1.5px] shadow-lg shadow-amber-500/25 group-hover:scale-105 transition-transform">
                    <div class="w-full h-full bg-[#090818] rounded-[10.5px] flex items-center justify-center text-xl">
                        🎄
                    </div>
                </div>
                <div>
                    <span class="font-display font-black text-lg sm:text-xl tracking-wider bg-gradient-to-r from-amber-200 via-yellow-300 to-amber-400 bg-clip-text text-transparent drop-shadow-[0_0_12px_rgba(255,215,0,0.3)]">
                        MEGAWORLD 🎄
                    </span>
                    <span class="block text-[10px] font-bold uppercase tracking-[0.22em] text-emerald-300/85 -mt-0.5">
                        Winter Aurora • 01.03.2027
                    </span>
                </div>
            </a>

            <!-- Навигационные ссылки (Desktop) -->
            <nav class="hidden md:flex items-center gap-1.5 bg-white/[0.04] p-1.5 rounded-full border border-white/10">
                <a href="#launcher" class="px-4 py-2 rounded-full text-sm font-medium text-amber-200 hover:bg-white/10 transition">
                    Лаунчер
                </a>
                <a href="#privileges" class="px-4 py-2 rounded-full text-sm font-medium text-sky-100 hover:text-amber-200 hover:bg-white/10 transition">
                    Привилегии
                </a>
                <a href="#features" class="px-4 py-2 rounded-full text-sm font-medium text-sky-100 hover:text-amber-200 hover:bg-white/10 transition">
                    Характеристики
                </a>
                <a href="#connect" class="px-4 py-2 rounded-full text-sm font-medium text-sky-100 hover:text-amber-200 hover:bg-white/10 transition">
                    Подключиться
                </a>
            </nav>

            <!-- Кнопка быстрого копирования IP в шапке -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="copyIP()" class="group flex items-center gap-2.5 bg-gradient-to-r from-emerald-400/10 via-sky-400/10 to-purple-500/10 hover:from-emerald-400/20 hover:to-purple-500/20 border border-sky-300/30 hover:border-amber-300/60 text-sky-100 px-3.5 sm:px-4 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all cursor-pointer shadow-md">
                    <span class="relative flex h-2.5 w-2.5">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-400"></span>
                    </span>
                    <span class="font-mono hidden sm:inline">MEGAWORLDMEGA.aternos.me</span>
                    <span class="sm:hidden">IP Сервера</span>
                    <i data-lucide="copy" class="w-3.5 h-3.5 text-amber-300 group-hover:scale-110 transition-transform"></i>
                </button>
            </div>
        </div>
    </header>

    <main class="relative z-10">
        <!-- Hero-секция -->
        <section class="pt-12 pb-14 sm:pt-20 sm:pb-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto text-center">
            <!-- Бейдж сезона -->
            <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-gradient-to-r from-amber-500/15 via-purple-500/15 to-emerald-500/15 border border-amber-300/35 text-amber-100 text-xs sm:text-sm font-semibold mb-6 animate-float shadow-lg shadow-amber-500/10">
                <i data-lucide="sparkles" class="w-4 h-4 text-amber-300"></i>
                <span>Зимнее обновление • Версия 1.21.11 • Вайп 01.03.2027</span>
            </div>

            <!-- Главный заголовок -->
            <h1 class="font-display font-black text-3xl sm:text-5xl lg:text-6xl uppercase tracking-tight leading-tight mb-6 drop-shadow-[0_4px_24px_rgba(155,92,240,0.3)]">
                <span class="bg-gradient-to-r from-white via-amber-100 to-emerald-200 bg-clip-text text-transparent">
                    Новогодний сезон 2026
                </span>
            </h1>

            <p class="max-w-2xl mx-auto text-sky-100/85 text-base sm:text-lg leading-relaxed mb-10">
                Скачай фирменный лаунчер со сборкой или поддержи сервер <strong class="text-white font-semibold">MEGAWORLD</strong>.
                Все привилегии действуют до конца новогоднего вайпа — <span class="font-mono text-amber-200 bg-amber-400/10 px-2.5 py-0.5 rounded-md border border-amber-300/35 font-semibold">01.03.2027</span>.
            </p>

            <!-- Кнопки действий -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-12">
                <a href="#launcher" class="w-full sm:w-auto px-8 py-4 rounded-full font-display font-bold text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-emerald-300 via-teal-300 to-amber-300 hover:from-emerald-200 hover:to-amber-200 shadow-xl shadow-emerald-500/25 hover:shadow-emerald-400/40 hover:-translate-y-0.5 transition-all flex items-center justify-center gap-2">
                    <i data-lucide="download" class="w-5 h-5 text-slate-900"></i>
                    <span>Скачать лаунчер</span>
                </a>
                <a href="#privileges" class="w-full sm:w-auto px-8 py-4 rounded-full font-display font-bold text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 shadow-xl shadow-amber-500/30 hover:shadow-amber-400/50 hover:-translate-y-0.5 transition-all flex items-center justify-center gap-2">
                    <i data-lucide="crown" class="w-5 h-5 text-slate-900"></i>
                    <span>Привилегии</span>
                </a>
                <button onclick="copyIP()" class="w-full sm:w-auto px-7 py-4 rounded-full font-semibold text-sm text-sky-100 glass-panel hover:bg-white/10 border border-sky-300/30 hover:border-amber-300/50 transition-all flex items-center justify-center gap-2.5 cursor-pointer">
                    <i data-lucide="gamepad-2" class="w-5 h-5 text-amber-300"></i>
                    <span>Скопировать IP</span>
                </button>
            </div>

            <!-- Живой таймер обратного отсчёта до 01.03.2027 00:00:00 + прогресс-бар сезона -->
            <div class="max-w-2xl mx-auto glass-panel rounded-3xl p-5 sm:p-6 border border-amber-300/25 shadow-2xl shadow-purple-950/50 relative overflow-hidden">
                <div class="absolute top-0 inset-x-0 h-[1px] bg-gradient-to-r from-transparent via-amber-300/70 to-transparent"></div>
                <div class="flex flex-col sm:flex-row items-center justify-between gap-2 text-xs font-semibold uppercase tracking-wider text-sky-200 mb-4">
                    <div class="flex items-center gap-2">
                        <i data-lucide="hourglass" class="w-4 h-4 text-amber-300 animate-pulse"></i>
                        <span>До окончания новогоднего вайпа</span>
                    </div>
                    <span class="px-2.5 py-1 rounded-full bg-amber-400/15 border border-amber-300/30 text-amber-200 font-mono text-[11px]">
                        01.03.2027 • 00:00
                    </span>
                </div>

                <div class="grid grid-cols-4 gap-2.5 sm:gap-4 mb-5" id="countdown-timer">
                    <div class="bg-[#070614]/90 border border-white/10 rounded-2xl py-3 px-2 shadow-inner">
                        <div id="cd-days" class="font-display font-black text-2xl sm:text-3xl text-white">00</div>
                        <div class="text-[11px] text-sky-200/65 uppercase tracking-wider mt-0.5">Дней</div>
                    </div>
                    <div class="bg-[#070614]/90 border border-white/10 rounded-2xl py-3 px-2 shadow-inner">
                        <div id="cd-hours" class="font-display font-black text-2xl sm:text-3xl text-emerald-300">00</div>
                        <div class="text-[11px] text-sky-200/65 uppercase tracking-wider mt-0.5">Часов</div>
                    </div>
                    <div class="bg-[#070614]/90 border border-white/10 rounded-2xl py-3 px-2 shadow-inner">
                        <div id="cd-mins" class="font-display font-black text-2xl sm:text-3xl text-purple-300">00</div>
                        <div class="text-[11px] text-sky-200/65 uppercase tracking-wider mt-0.5">Минут</div>
                    </div>
                    <div class="bg-[#070614]/90 border border-amber-400/25 rounded-2xl py-3 px-2 shadow-inner">
                        <div id="cd-secs" class="font-display font-black text-2xl sm:text-3xl text-amber-300">00</div>
                        <div class="text-[11px] text-amber-200/75 uppercase tracking-wider mt-0.5">Секунд</div>
                    </div>
                </div>

                <!-- Прогресс-бар зимнего сезона -->
                <div>
                    <div class="flex items-center justify-between text-[11px] text-sky-200/75 mb-1.5">
                        <span>Прогресс зимнего сезона</span>
                        <span id="season-progress-label" class="font-mono font-bold text-amber-300">Идёт новогодний сезон</span>
                    </div>
                    <div class="w-full h-2.5 bg-[#070614] rounded-full overflow-hidden border border-white/10 p-[1px]">
                        <div id="season-progress-bar" class="h-full rounded-full season-progress-fill transition-all duration-1000" style="width: 15%;"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Секция скачивания MegaWorldLauncher -->
        <section id="launcher" class="py-12 sm:py-16 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
            <div class="glass-panel rounded-3xl p-6 sm:p-10 border border-emerald-400/25 relative overflow-hidden shadow-2xl shadow-purple-950/40">
                <div class="absolute -right-24 -top-24 w-80 h-80 bg-emerald-500/12 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -left-24 -bottom-24 w-80 h-80 bg-purple-600/12 rounded-full blur-3xl pointer-events-none"></div>

                <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 text-left">
                        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs font-bold uppercase tracking-wider mb-4">
                            <i data-lucide="package-check" class="w-4 h-4"></i>
                            <span>Windows 10 / 11 • Автоустановка сборки</span>
                        </div>
                        <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-white mb-3">
                            Лаунчер <span class="bg-gradient-to-r from-emerald-300 via-amber-200 to-purple-300 bg-clip-text text-transparent">MegaWorldLauncher</span>
                        </h2>
                        <p class="text-sky-100/80 text-sm sm:text-base leading-relaxed mb-6">
                            Скачай архив, распакуй в любую удобную папку и запусти <code class="font-mono text-amber-200 bg-white/10 px-1.5 py-0.5 rounded">MegaWorldLauncher.exe</code>. Сборка установится автоматически при первом запуске.
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
                            <div class="bg-[#070614]/85 border border-white/10 rounded-2xl p-3.5">
                                <span class="font-display font-bold text-emerald-300 block mb-1">01. Скачай и распакуй</span>
                                <p class="text-sky-200/75 leading-relaxed">Загрузи архив по кнопке и извлеки файлы в отдельную папку.</p>
                            </div>
                            <div class="bg-[#070614]/85 border border-white/10 rounded-2xl p-3.5">
                                <span class="font-display font-bold text-purple-300 block mb-1">02. Запусти .exe</span>
                                <p class="text-sky-200/75 leading-relaxed">Открой лаунчер — сборка и нужные файлы подтянутся сами.</p>
                            </div>
                            <div class="bg-[#070614]/85 border border-white/10 rounded-2xl p-3.5">
                                <span class="font-display font-bold text-amber-300 block mb-1">03. Введи ник и играй</span>
                                <p class="text-sky-200/75 leading-relaxed">Укажи свой никнейм, жми «Играть» и заходи на сервер.</p>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5 flex flex-col gap-3.5 bg-[#070614]/80 border border-white/10 rounded-2xl p-5 sm:p-6">
                        <div class="text-xs font-semibold uppercase tracking-wider text-amber-200/80 flex items-center justify-between">
                            <span>Прямая загрузка</span>
                            <span class="text-emerald-300 font-mono">ZIP / EXE</span>
                        </div>

                        <a href="https://drive.google.com/uc?export=download&id=194NLwc18ZZZy_2AJcHy_ZKwHonRWj_1P"
                           target="_blank"
                           rel="noopener"
                           onclick="notifyDownload('Google Диск')"
                           class="w-full py-4 px-5 rounded-2xl font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-emerald-300 via-emerald-400 to-teal-300 hover:from-emerald-200 hover:to-teal-200 shadow-lg shadow-emerald-500/25 hover:-translate-y-0.5 transition-all flex items-center justify-center gap-2.5">
                            <i data-lucide="download-cloud" class="w-5 h-5 text-slate-950 shrink-0"></i>
                            <span>Скачать (Google Диск)</span>
                        </a>

                        <a href="https://disk.yandex.by/d/2aezZpDJwDN4bg"
                           target="_blank"
                           rel="noopener"
                           onclick="notifyDownload('Яндекс Диск')"
                           class="w-full py-3.5 px-5 rounded-2xl font-semibold text-xs sm:text-sm text-sky-100 bg-white/[0.06] hover:bg-white/[0.12] border border-white/15 hover:border-amber-300/50 transition-all flex items-center justify-center gap-2.5">
                            <i data-lucide="hard-drive-download" class="w-4 h-4 text-amber-300 shrink-0"></i>
                            <span>Зеркало (Яндекс Диск)</span>
                        </a>

                        <p class="text-[11px] text-sky-200/60 leading-relaxed pt-1">
                            Если браузер или Windows SmartScreen предупредит о файле — нажми «Сохранить» или «Подробнее» → «Всё равно выполнить».
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Секция Привилегий -->
        <section id="privileges" class="py-12 sm:py-16 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10">
                <div>
                    <div class="inline-flex items-center gap-2 text-amber-300 text-xs font-bold uppercase tracking-widest mb-2">
                        <i data-lucide="gem" class="w-4 h-4"></i>
                        <span>Королевский донат-магазин</span>
                    </div>
                    <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-white">
                        Привилегии сезона
                    </h2>
                </div>

                <!-- Вкладки фильтрации привилегий -->
                <div class="flex flex-wrap items-center gap-2 bg-white/[0.04] p-1.5 rounded-2xl border border-white/10" id="filter-buttons">
                    <button data-filter="all" class="filter-btn active px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-gradient-to-r from-purple-600 to-indigo-600 text-white shadow-lg shadow-purple-600/30 transition cursor-pointer">
                        Все (9)
                    </button>
                    <button data-filter="popular" class="filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-sky-200 hover:text-white hover:bg-white/5 transition cursor-pointer">
                        👑 Топовые
                    </button>
                    <button data-filter="budget" class="filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-sky-200 hover:text-white hover:bg-white/5 transition cursor-pointer">
                        ❄️ До 200₽
                    </button>
                    <button data-filter="media" class="filter-btn px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-sky-200 hover:text-white hover:bg-white/5 transition cursor-pointer">
                        🎬 Медиа / Блогерам
                    </button>
                </div>
            </div>

            <!-- Сетка карточек привилегий -->
            <div id="privileges-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-7">
                <!-- Карточки рендерятся динамически из JS -->
            </div>
        </section>

        <!-- Технические характеристики сервера -->
        <section id="features" class="py-12 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
            <div class="glass-panel rounded-3xl p-6 sm:p-10 border border-amber-300/15 relative overflow-hidden">
                <div class="absolute -right-20 -top-20 w-72 h-72 bg-amber-400/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -left-20 -bottom-20 w-72 h-72 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <h2 class="font-display font-bold text-xl sm:text-2xl text-white mb-2">Стабильность и мощь MEGAWORLD</h2>
                    <p class="text-sm text-sky-200/75">Максимальный комфорт во время новогодних ивентов и сражений</p>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-4">
                    <div class="bg-[#080716]/85 border border-white/5 rounded-2xl p-5 text-center hover:border-emerald-400/40 hover:-translate-y-1 transition-all">
                        <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-emerald-500/15 border border-emerald-400/25 text-emerald-400 flex items-center justify-center">
                            <i data-lucide="activity" class="w-5 h-5"></i>
                        </div>
                        <strong class="block font-display text-xl sm:text-2xl text-white mb-1">99.98%</strong>
                        <span class="text-xs font-medium uppercase tracking-wider text-sky-200/70">Uptime</span>
                    </div>

                    <div class="bg-[#080716]/85 border border-white/5 rounded-2xl p-5 text-center hover:border-sky-400/40 hover:-translate-y-1 transition-all">
                        <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-sky-500/15 border border-sky-400/25 text-sky-400 flex items-center justify-center">
                            <i data-lucide="zap" class="w-5 h-5"></i>
                        </div>
                        <strong class="block font-display text-xl sm:text-2xl text-white mb-1">20.0</strong>
                        <span class="text-xs font-medium uppercase tracking-wider text-sky-200/70">TPS</span>
                    </div>

                    <div class="bg-[#080716]/85 border border-white/5 rounded-2xl p-5 text-center hover:border-purple-400/40 hover:-translate-y-1 transition-all">
                        <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-purple-500/15 border border-purple-400/25 text-purple-400 flex items-center justify-center">
                            <i data-lucide="boxes" class="w-5 h-5"></i>
                        </div>
                        <strong class="block font-display text-xl sm:text-2xl text-white mb-1">1.21.11</strong>
                        <span class="text-xs font-medium uppercase tracking-wider text-sky-200/70">Версия</span>
                    </div>

                    <div class="bg-[#080716]/85 border border-white/5 rounded-2xl p-5 text-center hover:border-amber-400/40 hover:-translate-y-1 transition-all">
                        <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-amber-500/15 border border-amber-400/25 text-amber-300 flex items-center justify-center">
                            <i data-lucide="shield-check" class="w-5 h-5"></i>
                        </div>
                        <strong class="block font-display text-xl sm:text-2xl text-white mb-1">Anti-DDoS</strong>
                        <span class="text-xs font-medium uppercase tracking-wider text-sky-200/70">Защита</span>
                    </div>

                    <div class="col-span-2 sm:col-span-1 bg-[#080716]/85 border border-white/5 rounded-2xl p-5 text-center hover:border-rose-400/40 hover:-translate-y-1 transition-all">
                        <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-rose-500/15 border border-rose-400/25 text-rose-400 flex items-center justify-center">
                            <i data-lucide="users" class="w-5 h-5"></i>
                        </div>
                        <strong class="block font-display text-xl sm:text-2xl text-white mb-1">5000+</strong>
                        <span class="text-xs font-medium uppercase tracking-wider text-sky-200/70">Слоты</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Секция подключения к серверу -->
        <section id="connect" class="py-14 sm:py-20 px-4 sm:px-6 lg:px-8 max-w-4xl mx-auto text-center">
            <div class="glass-panel rounded-3xl p-8 sm:p-12 border border-amber-300/25 shadow-2xl shadow-purple-900/25 relative overflow-hidden">
                <div class="absolute top-0 inset-x-0 h-[1px] bg-gradient-to-r from-transparent via-amber-300/60 to-transparent"></div>
                <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-xs font-semibold mb-4">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span>Сервер онлайн • Версия 1.21.11</span>
                </div>

                <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-white mb-3">
                    Подключиться к серверу
                </h2>
                <p class="text-sky-100/80 text-sm sm:text-base max-w-lg mx-auto mb-8">
                    Лучший мультиформатный сервер Minecraft 2026–2027 года. Нажми на адрес ниже, чтобы скопировать его в буфер обмена.
                </p>

                <!-- Интерактивный блок IP -->
                <div onclick="copyIP()" class="group max-w-lg mx-auto bg-[#070614] hover:bg-[#0c0a20] border-2 border-dashed border-amber-300/40 hover:border-amber-300 rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row items-center justify-between gap-4 cursor-pointer transition-all mb-8 shadow-lg">
                    <div class="flex items-center gap-3">
                        <div class="w-11 h-11 rounded-xl bg-amber-400/15 border border-amber-300/30 text-amber-300 flex items-center justify-center shrink-0">
                            <i data-lucide="server" class="w-5 h-5"></i>
                        </div>
                        <div class="text-left">
                            <span class="block text-[11px] uppercase tracking-wider text-amber-200/75 font-semibold">Адрес сервера (Java)</span>
                            <span id="server-ip-text" class="font-mono text-base sm:text-lg font-bold text-white tracking-wide break-all">
                                MEGAWORLDMEGA.aternos.me
                            </span>
                        </div>
                    </div>
                    <span class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-amber-400/20 group-hover:bg-amber-400 text-amber-200 group-hover:text-slate-950 font-bold text-xs uppercase tracking-wider transition-colors flex items-center justify-center gap-1.5 shrink-0">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        <span>Копировать</span>
                    </span>
                </div>

                <!-- Мини-инструкция входа -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 text-left text-xs sm:text-sm">
                    <div class="bg-white/[0.04] rounded-2xl p-4 border border-white/10">
                        <span class="font-display font-bold text-emerald-300 block mb-1">01. Запусти игру</span>
                        <p class="text-sky-100/75">Открой Minecraft версии <strong class="text-white">1.21.11</strong> и перейди в «Сетевая игра».</p>
                    </div>
                    <div class="bg-white/[0.04] rounded-2xl p-4 border border-white/10">
                        <span class="font-display font-bold text-purple-300 block mb-1">02. Добавь сервер</span>
                        <p class="text-sky-100/75">Вставь скопированный IP <span class="font-mono text-sky-200">MEGAWORLDMEGA.aternos.me</span>.</p>
                    </div>
                    <div class="bg-white/[0.04] rounded-2xl p-4 border border-white/10">
                        <span class="font-display font-bold text-amber-300 block mb-1">03. Играй до 01.03.27</span>
                        <p class="text-sky-100/75">Заходи в игру, забирай новогодние подарки и активируй донат!</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Футер -->
    <footer class="relative z-10 border-t border-white/10 bg-[#03030c]/90 backdrop-blur-md py-10 px-4 sm:px-6 lg:px-8">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-6">
            <div class="text-center sm:text-left">
                <div class="font-display font-bold text-base text-amber-300 mb-1">MEGAWORLD 🎄</div>
                <p class="text-xs text-sky-200/60">© 2026–2027 MEGAWORLD. Все права защищены.</p>
            </div>

            <div class="flex flex-wrap items-center justify-center gap-6 text-sm font-medium text-sky-200/80">
                <button onclick="openInfoModal('rules')" class="hover:text-amber-300 transition cursor-pointer">Правила</button>
                <button onclick="openInfoModal('policy')" class="hover:text-amber-300 transition cursor-pointer">Политика</button>
                <button onclick="openInfoModal('contacts')" class="hover:text-amber-300 transition cursor-pointer">Контакты</button>
            </div>
        </div>
    </footer>

    <!-- Модальное окно оформления привилегии -->
    <div id="purchase-modal" class="modal-backdrop fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md" onclick="closeModalOnBackdrop(event, 'purchase-modal')">
        <div class="modal-content w-full max-w-md glass-panel border border-amber-300/35 rounded-3xl p-6 sm:p-7 shadow-2xl relative">
            <button onclick="closeModal('purchase-modal')" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-white/5 hover:bg-white/15 flex items-center justify-center text-sky-200 hover:text-white transition cursor-pointer">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <div class="flex items-center gap-3 mb-4">
                <div id="modal-priv-icon" class="w-12 h-12 rounded-2xl bg-amber-400/15 border border-amber-300/30 flex items-center justify-center text-2xl">
                    👑
                </div>
                <div>
                    <span id="modal-priv-eyebrow" class="text-[11px] uppercase tracking-wider text-amber-300 font-bold">Оформление доната</span>
                    <h3 id="modal-priv-title" class="font-display font-bold text-xl text-white">Привилегия</h3>
                </div>
            </div>

            <p id="modal-priv-desc" class="text-xs sm:text-sm text-sky-100/80 mb-5 leading-relaxed"></p>

            <div class="bg-[#070614] border border-white/10 rounded-2xl p-4 mb-5 flex items-center justify-between">
                <span class="text-xs text-sky-200/70">Срок действия: до <strong class="text-amber-200">01.03.2027</strong></span>
                <span id="modal-priv-price" class="font-display font-extrabold text-lg sm:text-xl text-amber-300">0₽</span>
            </div>

            <form id="purchase-form" onsubmit="submitPurchase(event)" class="space-y-4">
                <div>
                    <label for="player-nickname" class="block text-xs font-semibold uppercase tracking-wider text-sky-200 mb-1.5">
                        Ваш игровой никнейм или контакт в MAX
                    </label>
                    <input type="text" id="player-nickname" required minlength="2" maxlength="40" placeholder="Например: Steve_2026"
                           class="w-full px-4 py-3 rounded-xl bg-[#070614] border border-white/15 focus:border-amber-300 focus:outline-none text-sm text-white placeholder-sky-200/35 transition">
                </div>

                <label class="flex items-start gap-2.5 text-xs text-sky-200/75 cursor-pointer select-none">
                    <input type="checkbox" required class="mt-0.5 rounded accent-amber-400">
                    <span>Я согласен с правилами сервера и понимаю условия активации до <strong>01.03.2027</strong>.</span>
                </label>

                <button id="modal-submit-btn" type="submit" class="w-full py-3.5 px-5 rounded-xl font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 shadow-lg shadow-amber-500/25 transition cursor-pointer">
                    Подтвердить заявку
                </button>
            </form>
        </div>
    </div>

    <!-- Информационное модальное окно (Правила / Политика / Контакты) -->
    <div id="info-modal" class="modal-backdrop fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md" onclick="closeModalOnBackdrop(event, 'info-modal')">
        <div class="modal-content w-full max-w-lg glass-panel border border-white/15 rounded-3xl p-6 sm:p-7 shadow-2xl relative">
            <button onclick="closeModal('info-modal')" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-white/5 hover:bg-white/15 flex items-center justify-center text-sky-200 hover:text-white transition cursor-pointer">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <h3 id="info-modal-title" class="font-display font-bold text-xl text-amber-300 mb-3">Информация</h3>
            <div id="info-modal-body" class="text-sm text-sky-100/85 space-y-3 leading-relaxed"></div>
        </div>
    </div>

    <script>
        const SERVER_IP = 'MEGAWORLDMEGA.aternos.me';
        const WIPE_DATE = new Date('2027-03-01T00:00:00').getTime();
        const SEASON_START = new Date('2026-12-01T00:00:00').getTime();

        const PRIVILEGES = [
            {
                id: 'dragon',
                name: 'ДРАКОН',
                emoji: '🐉',
                priceLabel: '10₽',
                periodLabel: '/ до 01.03.2027',
                category: ['budget'],
                highlight: 'card-highlight-red',
                badge: 'СТАРТ СЕЗОНА',
                ctaLabel: 'ОПЛАТИТЬ В MAX',
                desc: 'До 01.03.2027. Базовый стартовый статус на весь новогодний вайп.',
                features: [
                    'Базовый стартовый статус Дракона',
                    'Срок действия: до 01.03.2027',
                    'Оформление через чат MAX'
                ]
            },
            {
                id: 'infinity',
                name: 'ИНФИНИТИ',
                emoji: '♾️',
                priceLabel: '50₽',
                periodLabel: '/ до 01.03.2027',
                category: ['budget'],
                highlight: 'card-highlight-purple',
                badge: 'КОМФОРТ',
                ctaLabel: 'КУПИТЬ',
                desc: 'До 01.03.2027. Расширенные команды комфорта и выделенный префикс.',
                features: [
                    'Расширенные команды комфорта',
                    'Выделенный префикс Инфинити',
                    'Действует до 01.03.2027'
                ]
            },
            {
                id: 'krutak',
                name: 'КРУТАК',
                emoji: '⚡',
                priceLabel: '100₽',
                periodLabel: '/ до 01.03.2027',
                category: ['budget', 'popular'],
                highlight: 'card-highlight-purple',
                badge: 'ВЫБОР ИГРОКОВ',
                ctaLabel: 'КУПИТЬ',
                desc: 'До 01.03.2027. Повышенные лимиты приватов, точек дома и кит-наборы.',
                features: [
                    'Повышенные лимиты приватов и точек дома',
                    'Специальные кит-наборы сезона',
                    'Действует до 01.03.2027'
                ]
            },
            {
                id: 'mega-krutak',
                name: 'МЕГА КРУТАК',
                emoji: '🔥',
                priceLabel: '200₽',
                periodLabel: '/ до 01.03.2027',
                category: ['budget', 'popular'],
                highlight: 'card-highlight-purple',
                badge: 'ВЫГОДНО',
                ctaLabel: 'КУПИТЬ',
                desc: 'До 01.03.2027. Продвинутый набор возможностей и приоритет входа на сервер.',
                features: [
                    'Продвинутый набор возможностей',
                    'Приоритет входа на заполненный сервер',
                    'Действует до 01.03.2027'
                ]
            },
            {
                id: 'vladyka',
                name: 'ВЛАДЫКА',
                emoji: '👑',
                priceLabel: '500₽',
                periodLabel: '/ до 01.03.2027',
                category: ['popular'],
                highlight: 'card-highlight-gold',
                badge: 'ХИТ СЕЗОНА',
                ctaLabel: 'КУПИТЬ',
                desc: 'Доступ к Fly, God, /repair. Действует до 01.03.2027.',
                features: [
                    'Полный доступ к /fly (полёт)',
                    'Режим бессмертия /god',
                    'Мгновенная починка /repair (до 01.03.27)'
                ]
            },
            {
                id: 'secret-donate',
                name: 'СЕКРЕТНЫЙ ДОНАТ',
                emoji: '🎁',
                priceLabel: '550₽',
                periodLabel: '/ до 01.03.2027',
                category: ['popular'],
                highlight: 'card-highlight-purple',
                badge: 'СЕКРЕТ 2026',
                ctaLabel: 'КУПИТЬ',
                desc: 'Эксклюзивная привилегия до 01.03.2027. Точный набор бонусов раскрывается после оплаты.',
                features: [
                    'Уникальные скрытые возможности',
                    'Точный набор раскрывается после оплаты',
                    'Действует до 01.03.2027'
                ]
            },
            {
                id: 'talisman-spheric',
                name: 'ТАЛИСМАНО СФЕРШИК',
                emoji: '🔮',
                priceLabel: '600₽',
                periodLabel: '/ до 01.03.2027',
                category: ['popular'],
                highlight: 'card-highlight-gold',
                badge: 'МАКСИМУМ',
                ctaLabel: 'КУПИТЬ',
                desc: 'Максимальный статус до 01.03.2027. Уникальные талисманы, сферы и полный доступ.',
                features: [
                    'Уникальные талисманы и сферы',
                    'Полный доступ ко всем функциям',
                    'Максимальный статус до 01.03.2027'
                ]
            },
            {
                id: 'youtuber',
                name: 'ЮТУБЕР',
                emoji: '▶️',
                priceLabel: 'БЕСПЛАТНО / МЕДИА',
                periodLabel: '/ бесплатно за контент',
                category: ['media'],
                highlight: 'card-highlight-red',
                badge: 'БЕСПЛАТНО / МЕДИА',
                ctaLabel: 'ПОЛУЧИТЬ В MAX',
                desc: 'Только если записываешь видео на YouTube и кидаешь их в MAX чат. Особые привилегии по согласованию.',
                features: [
                    'Запись видеороликов на YouTube',
                    'Отправка ссылок в официальный MAX чат',
                    'Особые привилегии по согласованию'
                ]
            },
            {
                id: 'multi-blogger',
                name: 'МУЛЬТИ БЛОГЕР',
                emoji: '🎬',
                priceLabel: 'БЕСПЛАТНО / МЕДИА PRO',
                periodLabel: '/ бесплатно за контент',
                category: ['media'],
                highlight: 'card-highlight-red',
                badge: 'БЕСПЛАТНО / МЕДИА PRO',
                ctaLabel: 'ПОЛУЧИТЬ В MAX',
                desc: 'Только если записываешь видео на разные платформы и кидаешь их в MAX чат. Особые условия и бонусы по согласованию.',
                features: [
                    'YouTube, TikTok, Shorts, Reels и др.',
                    'Отправка роликов в официальный MAX чат',
                    'Особые условия и бонусы по согласованию'
                ]
            }
        ];

        const INFO_CONTENT = {
            rules: {
                title: 'Правила сервера MEGAWORLD',
                body: `
                    <p>1. Запрещено использование читов, X-Ray, дюпов и стороннего ПО, дающего нечестное преимущество.</p>
                    <p>2. Уважайте других игроков и администрацию: без токсичности, спама и оскорблений в чате.</p>
                    <p>3. Привилегии действуют до планового новогоднего вайпа <strong>01.03.2027</strong>.</p>
                `
            },
            policy: {
                title: 'Политика сезона и покупок',
                body: `
                    <p>Все сезонные привилегии активируются в рамках новогоднего сезона 2026–2027 и действуют до <strong>01.03.2027 00:00</strong>.</p>
                    <p>Медиа-статусы выдаются бесплатно за публикацию контента и отправку ссылок/роликов в официальный MAX чат.</p>
                `
            },
            contacts: {
                title: 'Контакты проекта MEGAWORLD',
                body: `
                    <p>Адрес сервера (Java 1.21.11): <strong class="font-mono text-amber-200">${SERVER_IP}</strong></p>
                    <p>Оформление донатов и отправка видео по медиа-программам проходят через официальный чат MAX и администрацию MEGAWORLD.</p>
                `
            }
        };

        let toastTimeout = null;

        function showToast(title, desc) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-title').textContent = title;
            document.getElementById('toast-desc').textContent = desc;
            toast.classList.remove('translate-y-24', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 2800);
        }

        function copyIP() {
            navigator.clipboard.writeText(SERVER_IP).then(() => {
                showToast('IP скопирован!', SERVER_IP);
            }).catch(() => {
                showToast('Адрес сервера', SERVER_IP);
            });
        }

        function notifyDownload(sourceName) {
            showToast('Открыта загрузка лаунчера', `Источник: ${sourceName}`);
        }

        function getCtaClasses(ctaLabel) {
            if (ctaLabel.includes('MAX')) {
                return 'bg-gradient-to-r from-rose-500 to-red-500 hover:from-rose-400 hover:to-red-400 text-white shadow-lg shadow-rose-600/30';
            }
            if (ctaLabel === 'КУПИТЬ') {
                return 'bg-gradient-to-r from-purple-600 via-violet-600 to-indigo-600 hover:from-purple-500 hover:to-indigo-500 text-white shadow-lg shadow-purple-600/30';
            }
            return 'bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 text-slate-950 shadow-lg shadow-amber-500/25';
        }

        function renderPrivileges(filter = 'all') {
            const grid = document.getElementById('privileges-grid');
            const filtered = filter === 'all'
                ? PRIVILEGES
                : PRIVILEGES.filter(p => p.category.includes(filter));

            grid.innerHTML = filtered.map(item => `
                <article class="privilege-card ${item.highlight} rounded-3xl p-6 flex flex-col justify-between overflow-hidden" data-tilt>
                    <div class="card-shine"></div>
                    <div>
                        <div class="flex items-start justify-between gap-3 mb-4">
                            <div class="w-11 h-11 rounded-2xl bg-white/[0.06] border border-white/10 flex items-center justify-center text-xl shadow-inner shrink-0">
                                ${item.emoji}
                            </div>
                            <span class="px-3 py-1 rounded-full text-[10px] sm:text-[11px] font-bold uppercase tracking-wider bg-white/[0.05] border border-white/15 text-sky-100 text-right">
                                ${item.badge}
                            </span>
                        </div>

                        <h3 class="font-display font-extrabold text-xl sm:text-2xl text-white uppercase tracking-tight mb-2">
                            ${item.name}
                        </h3>

                        <div class="flex flex-wrap items-baseline gap-2 mb-5">
                            <span class="font-display font-black text-2xl sm:text-3xl text-white">
                                ${item.priceLabel}
                            </span>
                            <span class="text-xs text-sky-200/65 font-medium">
                                ${item.periodLabel}
                            </span>
                        </div>

                        <div class="bg-[#070614]/85 border border-white/10 rounded-2xl p-4 mb-5">
                            <p class="text-xs sm:text-sm text-sky-100/85 leading-relaxed">${item.desc}</p>
                        </div>

                        <ul class="space-y-2.5 text-xs sm:text-sm text-sky-100/80 mb-6">
                            ${item.features.map(feat => `
                                <li class="flex items-start gap-2.5">
                                    <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400 shrink-0 mt-0.5"></i>
                                    <span>${feat}</span>
                                </li>
                            `).join('')}
                        </ul>
                    </div>

                    <button onclick="openPurchaseModal('${item.id}')"
                            class="w-full py-3.5 px-5 rounded-2xl font-display font-bold text-xs sm:text-sm uppercase tracking-wider transition-all cursor-pointer flex items-center justify-center gap-2 ${getCtaClasses(item.ctaLabel)}">
                        <span>${item.ctaLabel}</span>
                    </button>
                </article>
            `).join('');

            lucide.createIcons();
            attachTiltEffects();
        }

        function attachTiltEffects() {
            document.querySelectorAll('[data-tilt]').forEach(card => {
                card.addEventListener('mousemove', e => {
                    const rect = card.getBoundingClientRect();
                    const x = (e.clientX - rect.left) / rect.width - 0.5;
                    const y = (e.clientY - rect.top) / rect.height - 0.5;
                    card.style.transform = `perspective(900px) rotateX(${(-y * 7).toFixed(2)}deg) rotateY(${(x * 7).toFixed(2)}deg) translateY(-3px)`;
                });
                card.addEventListener('mouseleave', () => {
                    card.style.transform = '';
                });
            });
        }

        function openPurchaseModal(id) {
            const priv = PRIVILEGES.find(p => p.id === id);
            if (!priv) return;
            document.getElementById('modal-priv-icon').textContent = priv.emoji;
            document.getElementById('modal-priv-eyebrow').textContent = priv.ctaLabel.includes('MAX') ? 'Заявка через MAX' : 'Оформление доната';
            document.getElementById('modal-priv-title').textContent = priv.name;
            document.getElementById('modal-priv-desc').textContent = priv.desc;
            document.getElementById('modal-priv-price').textContent = priv.priceLabel;
            document.getElementById('modal-submit-btn').textContent = priv.ctaLabel;
            document.getElementById('purchase-modal').classList.add('active');
        }

        function openInfoModal(key) {
            const info = INFO_CONTENT[key];
            if (!info) return;
            document.getElementById('info-modal-title').textContent = info.title;
            document.getElementById('info-modal-body').innerHTML = info.body;
            document.getElementById('info-modal').classList.add('active');
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('active');
        }

        function closeModalOnBackdrop(event, id) {
            if (event.target.id === id) closeModal(id);
        }

        function submitPurchase(event) {
            event.preventDefault();
            const nick = document.getElementById('player-nickname').value.trim();
            const privName = document.getElementById('modal-priv-title').textContent;
            closeModal('purchase-modal');
            document.getElementById('purchase-form').reset();
            showToast(`Заявка: ${privName}`, `Указано: ${nick}`);
        }

        function updateCountdown() {
            const now = Date.now();
            const diff = Math.max(0, WIPE_DATE - now);

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const mins = Math.floor((diff / (1000 * 60)) % 60);
            const secs = Math.floor((diff / 1000) % 60);

            document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
            document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('cd-mins').textContent = String(mins).padStart(2, '0');
            document.getElementById('cd-secs').textContent = String(secs).padStart(2, '0');

            const totalSeason = Math.max(1, WIPE_DATE - SEASON_START);
            const elapsed = Math.min(totalSeason, Math.max(0, now - SEASON_START));
            const pct = Math.round((elapsed / totalSeason) * 100);
            document.getElementById('season-progress-bar').style.width = `${pct}%`;
            document.getElementById('season-progress-label').textContent = `${pct}% сезона пройдено`;
        }

        function initGarland() {
            const bar = document.getElementById('garland-bar');
            const colors = ['#ffd700', '#10b981', '#a855f7', '#38bdf8', '#fb7185'];
            const count = 28;
            bar.innerHTML = Array.from({ length: count }, (_, i) => {
                const color = colors[i % colors.length];
                const delay = (i * 0.17).toFixed(2);
                return `<span class="bulb" style="background:${color}; box-shadow: 0 0 8px ${color}; animation-delay:${delay}s;"></span>`;
            }).join('');
        }

        function initSnow() {
            const canvas = document.getElementById('snow-canvas');
            const ctx = canvas.getContext('2d');
            let width = (canvas.width = window.innerWidth);
            let height = (canvas.height = window.innerHeight);

            window.addEventListener('resize', () => {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
            });

            const flakes = Array.from({ length: 65 }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                r: Math.random() * 2.4 + 0.8,
                vy: Math.random() * 0.9 + 0.4,
                vx: (Math.random() - 0.5) * 0.4,
                alpha: Math.random() * 0.6 + 0.25,
                gold: Math.random() > 0.82
            }));

            function draw() {
                ctx.clearRect(0, 0, width, height);
                for (const f of flakes) {
                    f.y += f.vy;
                    f.x += f.vx;
                    if (f.y > height) {
                        f.y = -6;
                        f.x = Math.random() * width;
                    }
                    if (f.x < 0) f.x = width;
                    if (f.x > width) f.x = 0;

                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    ctx.fillStyle = f.gold
                        ? `rgba(255, 215, 0, ${f.alpha})`
                        : `rgba(226, 240, 255, ${f.alpha})`;
                    ctx.fill();
                }
                requestAnimationFrame(draw);
            }
            draw();
        }

        document.querySelectorAll('.filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.filter-btn').forEach(b => {
                    b.classList.remove('active', 'bg-gradient-to-r', 'from-purple-600', 'to-indigo-600', 'text-white', 'shadow-lg', 'shadow-purple-600/30');
                    b.classList.add('text-sky-200');
                });
                btn.classList.add('active', 'bg-gradient-to-r', 'from-purple-600', 'to-indigo-600', 'text-white', 'shadow-lg', 'shadow-purple-600/30');
                btn.classList.remove('text-sky-200');
                renderPrivileges(btn.dataset.filter);
            });
        });

        document.addEventListener('keydown', e => {
            if (e.key === 'Escape') {
                closeModal('purchase-modal');
                closeModal('info-modal');
            }
        });

        initGarland();
        initSnow();
        renderPrivileges('all');
        updateCountdown();
        setInterval(updateCountdown, 1000);
        lucide.createIcons();
    </script>
</body>
</html>
