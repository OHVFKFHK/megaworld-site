[index2.html](https://github.com/user-attachments/files/36283299/index2.html)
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
        <section class="pt-12 pb-16 sm:pt-20 sm:pb-24 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto text-center">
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
                Поддержи сервер <strong class="text-white font-semibold">MEGAWORLD</strong> и получи уникальные возможности.
                Все привилегии действуют до конца новогоднего вайпа — <span class="font-mono text-amber-200 bg-amber-400/10 px-2.5 py-0.5 rounded-md border border-amber-300/35 font-semibold">01.03.2027</span>.
            </p>

            <!-- Кнопки действий -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-12">
                <a href="#privileges" class="w-full sm:w-auto px-8 py-4 rounded-full font-display font-bold text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 shadow-xl shadow-amber-500/30 hover:shadow-amber-400/50 hover:-translate-y-0.5 transition-all flex items-center justify-center gap-2">
                    <i data-lucide="crown" class="w-5 h-5 text-slate-900"></i>
                    <span>Выбрать привилегию</span>
                </a>
                <button onclick="copyIP()" class="w-full sm:w-auto px-7 py-4 rounded-full font-semibold text-sm text-sky-100 glass-panel hover:bg-white/10 border border-sky-300/30 hover:border-amber-300/50 transition-all flex items-center justify-center gap-2.5 cursor-pointer">
                    <i data-lucide="gamepad-2" class="w-5 h-5 text-amber-300"></i>
                    <span>Скопировать IP для входа</span>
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
                <div id="modal-icon-box" class="w-12 h-12 rounded-2xl bg-gradient-to-br from-amber-400/20 to-purple-500/20 border border-amber-300/35 flex items-center justify-center text-2xl">
                    👑
                </div>
                <div>
                    <span id="modal-badge" class="text-[11px] font-bold uppercase tracking-wider text-amber-300">Привилегия до 01.03.2027</span>
                    <h3 id="modal-title" class="font-display font-extrabold text-xl text-white">Владыка</h3>
                </div>
            </div>

            <div class="bg-[#080716] border border-white/10 rounded-2xl p-4 mb-5">
                <div class="flex items-baseline justify-between mb-2">
                    <span class="text-xs text-sky-200/70">Стоимость (до 01.03.2027):</span>
                    <span id="modal-price" class="font-display font-black text-2xl text-amber-300">500₽</span>
                </div>
                <p id="modal-desc" class="text-xs sm:text-sm text-sky-100/85 leading-relaxed">
                    Доступ к Fly, God, /repair. Действует до 01.03.2027.
                </p>
            </div>

            <!-- Поле ввода никнейма -->
            <div class="mb-5">
                <label for="player-nickname" class="block text-xs font-semibold uppercase tracking-wider text-sky-200 mb-2">
                    Ваш игровой ник в Minecraft
                </label>
                <div class="relative">
                    <input type="text" id="player-nickname" placeholder="Например: Steve_2027" maxlength="24"
                        class="w-full bg-[#080716] border border-white/15 focus:border-amber-400 rounded-xl px-4 py-3 text-sm text-white placeholder-sky-200/35 outline-none transition font-mono">
                    <i data-lucide="user" class="w-4 h-4 text-sky-200/45 absolute right-3.5 top-3.5"></i>
                </div>
                <p id="modal-instruction-text" class="text-[11px] text-sky-200/75 mt-2 leading-relaxed">
                    Ник автоматически скопируется в буфер обмена — укажите его в комментарии при оплате на CloudTips или отправьте в чат MAX.
                </p>
            </div>

            <!-- Кнопка перехода -->
            <a id="modal-pay-link" href="#" target="_blank" rel="noopener noreferrer" onclick="handleProceedPayment()"
               class="w-full py-3.5 px-6 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 shadow-lg shadow-amber-500/30 flex items-center justify-center gap-2 transition-all">
                <span id="modal-btn-text">Перейти к оплате</span>
                <i data-lucide="external-link" class="w-4 h-4"></i>
            </a>
        </div>
    </div>

    <!-- Информационное модальное окно (Правила / Политика / Контакты) -->
    <div id="info-modal" class="modal-backdrop fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md" onclick="closeModalOnBackdrop(event, 'info-modal')">
        <div class="modal-content w-full max-w-lg glass-panel border border-white/20 rounded-3xl p-6 sm:p-8 shadow-2xl relative">
            <button onclick="closeModal('info-modal')" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-white/5 hover:bg-white/15 flex items-center justify-center text-sky-200 hover:text-white transition cursor-pointer">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <h3 id="info-modal-title" class="font-display font-bold text-xl text-amber-300 mb-4">Правила сервера</h3>
            <div id="info-modal-body" class="text-sm text-sky-100/85 space-y-3 leading-relaxed max-h-[65vh] overflow-y-auto pr-1">
                <!-- Контент подставляется динамически -->
            </div>
        </div>
    </div>

    <script>
        // Инициализация иконок Lucide
        lucide.createIcons();

        // Данные всех 9 привилегий с точными названиями, ценами, описаниями и ссылками
        const privilegesData = [
            {
                id: 'dragon',
                name: 'Дракон',
                price: '10₽',
                numericPrice: 10,
                icon: '🐉',
                badge: 'Старт сезона',
                badgeStyle: 'bg-rose-500/20 text-rose-300 border-rose-400/30',
                cardHighlight: 'card-highlight-red',
                descBold: 'До 01.03.2027.',
                descText: 'Базовый стартовый статус на весь новогодний вайп.',
                perks: ['Базовый стартовый статус Дракона', 'Срок действия: до 01.03.2027', 'Оформление через чат MAX'],
                btnText: 'Оплатить в MAX',
                btnType: 'red',
                url: 'https://max.ru/join/guPraf_ktXg7cztVwUau78iPFCg2IHDrGJbY6Lq7tSQ',
                categories: ['all', 'budget']
            },
            {
                id: 'infinity',
                name: 'Инфинити',
                price: '50₽',
                numericPrice: 50,
                icon: '♾️',
                badge: 'Комфорт',
                badgeStyle: 'bg-sky-500/20 text-sky-300 border-sky-400/30',
                cardHighlight: '',
                descBold: 'До 01.03.2027.',
                descText: 'Расширенные команды комфорта и выделенный префикс.',
                perks: ['Расширенные команды комфорта', 'Выделенный префикс Инфинити', 'Действует до 01.03.2027'],
                btnText: 'Купить',
                btnType: 'purple',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'budget']
            },
            {
                id: 'krutak',
                name: 'Крутак',
                price: '100₽',
                numericPrice: 100,
                icon: '⚡',
                badge: 'Выбор игроков',
                badgeStyle: 'bg-emerald-500/20 text-emerald-300 border-emerald-400/30',
                cardHighlight: '',
                descBold: 'До 01.03.2027.',
                descText: 'Повышенные лимиты приватов, точек дома и кит-наборы.',
                perks: ['Повышенные лимиты приватов и точек дома', 'Специальные кит-наборы сезона', 'Действует до 01.03.2027'],
                btnText: 'Купить',
                btnType: 'purple',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'budget']
            },
            {
                id: 'megakrutak',
                name: 'Мега крутак',
                price: '200₽',
                numericPrice: 200,
                icon: '🔥',
                badge: 'Выгодно',
                badgeStyle: 'bg-purple-500/20 text-purple-300 border-purple-400/30',
                cardHighlight: 'card-highlight-purple',
                descBold: 'До 01.03.2027.',
                descText: 'Продвинутый набор возможностей и приоритет входа на сервер.',
                perks: ['Продвинутый набор возможностей', 'Приоритет входа на заполненный сервер', 'Действует до 01.03.2027'],
                btnText: 'Купить',
                btnType: 'purple',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'budget']
            },
            {
                id: 'vladyka',
                name: 'Владыка',
                price: '500₽',
                numericPrice: 500,
                icon: '👑',
                badge: 'ХИТ СЕЗОНА',
                badgeStyle: 'bg-amber-400/20 text-amber-200 border-amber-300/50',
                cardHighlight: 'card-highlight-gold',
                descBold: 'Доступ к Fly, God, /repair.',
                descText: 'Действует до 01.03.2027.',
                perks: ['Полный доступ к /fly (полёт)', 'Режим бессмертия /god', 'Мгновенная починка /repair (до 01.03.27)'],
                btnText: 'Купить',
                btnType: 'gold',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'popular']
            },
            {
                id: 'secret',
                name: 'Секретный донат',
                price: '550₽',
                numericPrice: 550,
                icon: '🎁',
                badge: 'СЕКРЕТ 2026',
                badgeStyle: 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-400/45',
                cardHighlight: 'card-highlight-purple',
                descBold: 'Эксклюзивная привилегия до 01.03.2027.',
                descText: 'Точный набор бонусов раскрывается после оплаты.',
                perks: ['Уникальные скрытые возможности', 'Точный набор раскрывается после оплаты', 'Действует до 01.03.2027'],
                btnText: 'Купить',
                btnType: 'purple',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'popular']
            },
            {
                id: 'talisman',
                name: 'Талисмано сфершик',
                price: '600₽',
                numericPrice: 600,
                icon: '🔮',
                badge: 'МАКСИМУМ',
                badgeStyle: 'bg-amber-400/25 text-amber-200 border-amber-300/60',
                cardHighlight: 'card-highlight-gold',
                descBold: 'Максимальный статус до 01.03.2027.',
                descText: 'Уникальные талисманы, сферы и полный доступ.',
                perks: ['Уникальные талисманы и сферы', 'Полный доступ ко всем функциям', 'Максимальный статус до 01.03.2027'],
                btnText: 'Купить',
                btnType: 'gold',
                url: 'https://pay.cloudtips.ru/p/acf3274b',
                categories: ['all', 'popular']
            },
            {
                id: 'youtuber',
                name: 'Ютубер',
                price: '—',
                numericPrice: 9999,
                icon: '▶️',
                badge: 'Бесплатно / Медиа',
                badgeStyle: 'bg-rose-500/20 text-rose-300 border-rose-400/30',
                cardHighlight: 'card-highlight-red',
                descBold: 'Только если записываешь видео на YouTube',
                descText: 'и кидаешь их в MAX чат. Особые привилегии по согласованию.',
                perks: ['Запись видеороликов на YouTube', 'Отправка ссылок в официальный MAX чат', 'Особые привилегии по согласованию'],
                btnText: 'Получить в MAX',
                btnType: 'red',
                url: 'https://max.ru/join/guPraf_ktXg7cztVwUau78iPFCg2IHDrGJbY6Lq7tSQ',
                categories: ['all', 'media']
            },
            {
                id: 'multiblogger',
                name: 'Мульти блогер',
                price: '—',
                numericPrice: 10000,
                icon: '🎬',
                badge: 'Бесплатно / Медиа Pro',
                badgeStyle: 'bg-rose-500/20 text-rose-300 border-rose-400/30',
                cardHighlight: 'card-highlight-red',
                descBold: 'Только если записываешь видео на разные платформы',
                descText: 'и кидаешь их в MAX чат. Особые условия и бонусы по согласованию.',
                perks: ['YouTube, TikTok, Shorts, Reels и др.', 'Отправка роликов в официальный MAX чат', 'Особые условия и бонусы по согласованию'],
                btnText: 'Получить в MAX',
                btnType: 'red',
                url: 'https://max.ru/join/guPraf_ktXg7cztVwUau78iPFCg2IHDrGJbY6Lq7tSQ',
                categories: ['all', 'media']
            }
        ];

        // Рендер карточек привилегий + 3D tilt-эффект
        function renderPrivileges(filter = 'all') {
            const grid = document.getElementById('privileges-grid');
            grid.innerHTML = '';

            const filtered = privilegesData.filter(item => item.categories.includes(filter));

            filtered.forEach(item => {
                const isRed = item.btnType === 'red';
                const isGold = item.btnType === 'gold';

                let btnClasses = 'bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-500 hover:to-indigo-500 text-white shadow-lg shadow-purple-600/30 hover:shadow-purple-500/50';
                if (isRed) {
                    btnClasses = 'bg-gradient-to-r from-rose-500 to-red-500 hover:from-rose-400 hover:to-red-400 text-white shadow-lg shadow-rose-500/30 hover:shadow-rose-500/50';
                } else if (isGold) {
                    btnClasses = 'bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 text-slate-950 shadow-lg shadow-amber-500/30 hover:shadow-amber-400/50';
                }

                const cardHTML = `
                    <div class="privilege-card tilt-card ${item.cardHighlight} rounded-3xl p-6 sm:p-7 flex flex-col justify-between overflow-hidden">
                        <div class="card-shine"></div>
                        <div>
                            <!-- Верхняя строка: иконка и бейдж -->
                            <div class="flex items-center justify-between gap-2 mb-5">
                                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-white/10 to-white/[0.02] border border-white/15 flex items-center justify-center text-2xl shadow-inner">
                                    ${item.icon}
                                </div>
                                <span class="px-3 py-1 rounded-full text-[11px] font-bold uppercase tracking-wider border ${item.badgeStyle}">
                                    ${item.badge}
                                </span>
                            </div>

                            <!-- Название и цена -->
                            <h3 class="font-display font-extrabold text-xl text-amber-300 uppercase tracking-wide mb-2">
                                ${item.name}
                            </h3>
                            <div class="flex items-baseline gap-2 mb-5">
                                <span class="font-display font-black text-3xl sm:text-4xl text-white">${item.price}</span>
                                ${item.price !== '—' ? '<span class="text-xs text-sky-200/65 font-medium">/ до 01.03.2027</span>' : '<span class="text-xs text-emerald-300/80 font-medium">/ бесплатно за контент</span>'}
                            </div>

                            <!-- Основное описание -->
                            <div class="bg-[#070614]/80 border border-white/10 rounded-2xl p-4 mb-5 text-sm text-sky-100/85 leading-relaxed">
                                <strong class="text-white font-semibold">${item.descBold}</strong> ${item.descText}
                            </div>

                            <!-- Список преимуществ -->
                            <ul class="space-y-2.5 mb-7 text-xs sm:text-sm text-sky-100/80">
                                ${item.perks.map(perk => `
                                    <li class="flex items-start gap-2.5">
                                        <i data-lucide="check-circle-2" class="w-4 h-4 ${isRed ? 'text-rose-400' : isGold ? 'text-amber-300' : 'text-emerald-400'} shrink-0 mt-0.5"></i>
                                        <span>${perk}</span>
                                    </li>
                                `).join('')}
                            </ul>
                        </div>

                        <!-- Кнопка покупки -->
                        <button onclick="openPurchaseModal('${item.id}')"
                            class="w-full py-3.5 px-5 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider ${btnClasses} transition-all transform active:scale-95 flex items-center justify-center gap-2 cursor-pointer">
                            <span>${item.btnText}</span>
                            <i data-lucide="${isRed ? 'message-circle' : 'shopping-bag'}" class="w-4 h-4"></i>
                        </button>
                    </div>
                `;
                grid.insertAdjacentHTML('beforeend', cardHTML);
            });

            lucide.createIcons();
            attachTiltEffect();
        }

        // 3D-эффект наклона карточек при наведении курсора
        function attachTiltEffect() {
            const cards = document.querySelectorAll('.tilt-card');
            cards.forEach(card => {
                card.addEventListener('mousemove', (e) => {
                    const rect = card.getBoundingClientRect();
                    const x = e.clientX - rect.left;
                    const y = e.clientY - rect.top;
                    const centerX = rect.width / 2;
                    const centerY = rect.height / 2;
                    const rotateX = ((y - centerY) / centerY) * -5;
                    const rotateY = ((x - centerX) / centerX) * 5;
                    card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) translateY(-6px)`;
                });
                card.addEventListener('mouseleave', () => {
                    card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateY(0px)';
                });
            });
        }

        // Логика переключения вкладок фильтрации
        document.querySelectorAll('.filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.filter-btn').forEach(b => {
                    b.classList.remove('bg-gradient-to-r', 'from-purple-600', 'to-indigo-600', 'text-white', 'shadow-lg', 'shadow-purple-600/30');
                    b.classList.add('text-sky-200', 'hover:text-white', 'hover:bg-white/5');
                });
                btn.classList.add('bg-gradient-to-r', 'from-purple-600', 'to-indigo-600', 'text-white', 'shadow-lg', 'shadow-purple-600/30');
                btn.classList.remove('text-sky-200', 'hover:text-white', 'hover:bg-white/5');

                renderPrivileges(btn.dataset.filter);
            });
        });

        // Открытие модального окна оформления привилегии
        let currentSelectedPrivilege = null;

        function openPurchaseModal(id) {
            const item = privilegesData.find(p => p.id === id);
            if (!item) return;
            currentSelectedPrivilege = item;

            document.getElementById('modal-icon-box').textContent = item.icon;
            document.getElementById('modal-badge').textContent = `${item.badge} • До 01.03.2027`;
            document.getElementById('modal-title').textContent = item.name;
            document.getElementById('modal-price').textContent = item.price;
            document.getElementById('modal-desc').innerHTML = `<strong class="text-white">${item.descBold}</strong> ${item.descText}`;
            document.getElementById('modal-btn-text').textContent = item.btnText;
            document.getElementById('modal-pay-link').href = item.url;

            const isMax = item.btnType === 'red';
            const payLink = document.getElementById('modal-pay-link');
            const instructionText = document.getElementById('modal-instruction-text');

            if (isMax) {
                payLink.className = 'w-full py-3.5 px-6 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-white bg-gradient-to-r from-rose-500 to-red-500 hover:from-rose-400 hover:to-red-400 shadow-lg shadow-rose-500/30 flex items-center justify-center gap-2 transition-all';
                instructionText.textContent = 'Ваш ник будет скопирован в буфер обмена. Перейдите в официальный MAX чат сервера и отправьте свой никнейм вместе со ссылкой на видео (или чеком для Дракона).';
            } else {
                payLink.className = 'w-full py-3.5 px-6 rounded-full font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-slate-950 bg-gradient-to-r from-amber-300 via-yellow-400 to-amber-400 hover:from-amber-200 hover:to-yellow-300 shadow-lg shadow-amber-500/30 flex items-center justify-center gap-2 transition-all';
                instructionText.textContent = `Ваш ник автоматически скопируется в буфер обмена — обязательно вставьте его в комментарий при оплате на CloudTips за «${item.name}» (${item.price}).`;
            }

            const savedNick = localStorage.getItem('megaworld_nick') || '';
            document.getElementById('player-nickname').value = savedNick;

            document.getElementById('purchase-modal').classList.add('active');
        }

        function handleProceedPayment() {
            const nickInput = document.getElementById('player-nickname');
            const nick = nickInput.value.trim();
            if (nick) {
                localStorage.setItem('megaworld_nick', nick);
                copyTextToClipboard(nick);
                showToast('Ник скопирован для оплаты!', `Укажите «${nick}» в комментарии`);
            } else {
                showToast('Переход к оформлению', 'Не забудьте указать ваш Minecraft-ник!');
            }
        }

        // Информационные модальные окна в футере
        function openInfoModal(type) {
            const titleEl = document.getElementById('info-modal-title');
            const bodyEl = document.getElementById('info-modal-body');

            if (type === 'rules') {
                titleEl.textContent = 'Правила сервера MEGAWORLD';
                bodyEl.innerHTML = `
                    <p><strong class="text-white">1. Честная игра:</strong> Запрещено использование любых читов, X-Ray текстур-паков, автокликеров и стороннего ПО, дающего преимущество.</p>
                    <p><strong class="text-white">2. Уважение в чате:</strong> Запрещены оскорбления игроков и администрации, спам, флуд и реклама сторонних ресурсов.</p>
                    <p><strong class="text-white">3. Использование привилегий:</strong> Команды <span class="font-mono text-sky-300">/fly</span>, <span class="font-mono text-sky-300">/god</span> и <span class="font-mono text-sky-300">/repair</span> запрещено использовать для гриферства или помехи честным игрокам в PvP-зонах.</p>
                    <p><strong class="text-white">4. Срок вайпа:</strong> Текущий новогодний сезон завершается <strong class="text-amber-300">01.03.2027</strong>. Все приобретённые привилегии действуют ровно до этого вайпа.</p>
                `;
            } else if (type === 'policy') {
                titleEl.textContent = 'Политика и условия доната';
                bodyEl.innerHTML = `
                    <p>Все платежи являются добровольной поддержкой развития проекта <strong class="text-white">MEGAWORLD</strong> (Новогодний сезон 2026).</p>
                    <p>После совершения перевода через <strong class="text-purple-300">CloudTips</strong> или согласования в <strong class="text-rose-300">MAX</strong> привилегия активируется на указанный вами игровой никнейм.</p>
                    <p>Срок действия всех привилегий — <strong class="text-amber-300">до следующего вайпа (01.03.2027)</strong>. Возврат средств после выдачи внутриигровых прав не производится.</p>
                `;
            } else if (type === 'contacts') {
                titleEl.textContent = 'Контакты и связь с администрацией';
                bodyEl.innerHTML = `
                    <p>Официальный чат сообщества и выдачи медиа-привилегий в мессенджере <strong class="text-white">MAX</strong>:</p>
                    <a href="https://max.ru/join/guPraf_ktXg7cztVwUau78iPFCg2IHDrGJbY6Lq7tSQ" target="_blank" rel="noopener noreferrer"
                       class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-rose-500/20 border border-rose-400/40 text-rose-200 hover:bg-rose-500/30 font-semibold transition my-2">
                        <i data-lucide="message-circle" class="w-4 h-4"></i>
                        <span>Открыть MAX чат MEGAWORLD</span>
                    </a>
                    <p class="pt-2">IP адрес сервера (Minecraft Java 1.21.11): <span class="font-mono text-sky-300">MEGAWORLDMEGA.aternos.me</span></p>
                `;
            }

            document.getElementById('info-modal').classList.add('active');
            lucide.createIcons();
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('active');
        }

        function closeModalOnBackdrop(event, modalId) {
            if (event.target.id === modalId) {
                closeModal(modalId);
            }
        }

        // Закрытие по клавише Escape
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeModal('purchase-modal');
                closeModal('info-modal');
            }
        });

        // Копирование текста (с надёжным fallback через execCommand для iframe)
        function copyTextToClipboard(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.left = '-9999px';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
            } catch (err) {
                if (navigator.clipboard) {
                    navigator.clipboard.writeText(text).catch(() => {});
                }
            }
            document.body.removeChild(textarea);
        }

        function copyIP() {
            const ip = 'MEGAWORLDMEGA.aternos.me';
            copyTextToClipboard(ip);
            showToast('IP сервера скопирован!', `${ip} — вставьте в Minecraft 1.21.11`);
        }

        // Всплывающее уведомление
        let toastTimeout;
        function showToast(title, desc) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-title').textContent = title;
            document.getElementById('toast-desc').textContent = desc;

            toast.classList.remove('translate-y-24', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3400);
        }

        // Живой таймер обратного отсчёта до 01.03.2027 00:00:00 + прогресс-бар сезона
        function initCountdown() {
            const seasonStart = new Date('2026-12-01T00:00:00').getTime();
            const targetTime = new Date('2027-03-01T00:00:00').getTime();

            function update() {
                const now = Date.now();
                const diff = Math.max(0, targetTime - now);

                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
                const mins = Math.floor((diff / 1000 / 60) % 60);
                const secs = Math.floor((diff / 1000) % 60);

                document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
                document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
                document.getElementById('cd-mins').textContent = String(mins).padStart(2, '0');
                document.getElementById('cd-secs').textContent = String(secs).padStart(2, '0');

                // Расчёт прогресса сезона от 01.12.2026 до 01.03.2027
                const totalDuration = targetTime - seasonStart;
                const elapsed = Math.min(Math.max(0, now - seasonStart), totalDuration);
                const percent = Math.min(100, Math.max(5, Math.round((elapsed / totalDuration) * 100)));

                const barEl = document.getElementById('season-progress-bar');
                const labelEl = document.getElementById('season-progress-label');
                if (barEl && labelEl) {
                    barEl.style.width = `${percent}%`;
                    labelEl.textContent = diff === 0 ? 'Сезон завершён!' : `Прошло ${percent}% сезона`;
                }
            }
            update();
            setInterval(update, 1000);
        }

        // Генерация неоновой новогодней гирлянды в шапке
        function initGarland() {
            const bar = document.getElementById('garland-bar');
            if (!bar) return;
            const colors = [
                { bg: '#ffd700', shadow: '0 0 10px #ffd700' },
                { bg: '#a855f7', shadow: '0 0 10px #a855f7' },
                { bg: '#34d399', shadow: '0 0 10px #34d399' },
                { bg: '#38bdf8', shadow: '0 0 10px #38bdf8' },
                { bg: '#fb7185', shadow: '0 0 10px #fb7185' }
            ];
            const count = Math.max(18, Math.floor(window.innerWidth / 55));
            bar.innerHTML = '';
            for (let i = 0; i < count; i++) {
                const c = colors[i % colors.length];
                const bulb = document.createElement('span');
                bulb.className = 'bulb';
                bulb.style.backgroundColor = c.bg;
                bulb.style.boxShadow = c.shadow;
                bulb.style.animationDelay = `${(i % 5) * 0.45}s`;
                bar.appendChild(bulb);
            }
        }

        // Интерактивный снегопад, звёздная пыль и золотые искры на HTML5 Canvas
        function initSnowCanvas() {
            const canvas = document.getElementById('snow-canvas');
            const ctx = canvas.getContext('2d');
            let width, height;
            let flakes = [];
            let stars = [];
            let mouse = { x: -9999, y: -9999 };

            window.addEventListener('mousemove', (e) => {
                mouse.x = e.clientX;
                mouse.y = e.clientY;
            });
            window.addEventListener('mouseleave', () => {
                mouse.x = -9999;
                mouse.y = -9999;
            });

            function resize() {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
            }
            window.addEventListener('resize', () => {
                resize();
                initGarland();
            });
            resize();

            // Мерцающая звёздная пыль на фоне
            const starCount = Math.min(70, Math.floor(width / 18));
            for (let i = 0; i < starCount; i++) {
                stars.push({
                    x: Math.random() * width,
                    y: Math.random() * height * 0.75,
                    r: Math.random() * 1.3 + 0.3,
                    phase: Math.random() * Math.PI * 2,
                    speed: Math.random() * 0.03 + 0.01
                });
            }

            // Снежинки и золотые искры
            const flakeCount = Math.min(115, Math.floor(width / 12));
            for (let i = 0; i < flakeCount; i++) {
                const isGold = Math.random() > 0.8;
                flakes.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    r: isGold ? Math.random() * 2.2 + 1.1 : Math.random() * 2.6 + 0.8,
                    speedY: isGold ? Math.random() * 0.55 + 0.2 : Math.random() * 0.95 + 0.35,
                    speedX: (Math.random() - 0.5) * 0.45,
                    opacity: Math.random() * 0.65 + 0.2,
                    isGold,
                    phase: Math.random() * Math.PI * 2
                });
            }

            function draw() {
                ctx.clearRect(0, 0, width, height);

                // Отрисовка звёздной пыли
                for (let s of stars) {
                    s.phase += s.speed;
                    const alpha = 0.2 + 0.5 * Math.abs(Math.sin(s.phase));
                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(255, 250, 230, ${alpha})`;
                    ctx.fill();
                }

                // Отрисовка снежинок и золотых искр
                for (let f of flakes) {
                    f.phase += 0.02;
                    const dx = f.x - mouse.x;
                    const dy = f.y - mouse.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    if (dist < 115 && dist > 0) {
                        const force = (115 - dist) / 115;
                        f.x += (dx / dist) * force * 2.2;
                        f.y += (dy / dist) * force * 1.4;
                    }

                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    if (f.isGold) {
                        const pulseOpacity = f.opacity * (0.7 + 0.3 * Math.sin(f.phase * 2));
                        ctx.fillStyle = `rgba(255, 215, 0, ${pulseOpacity})`;
                        ctx.shadowColor = 'rgba(255, 215, 0, 0.75)';
                        ctx.shadowBlur = 8;
                    } else {
                        ctx.fillStyle = `rgba(186, 230, 253, ${f.opacity})`;
                        ctx.shadowBlur = 0;
                    }
                    ctx.fill();
                    ctx.shadowBlur = 0;

                    f.y += f.speedY;
                    f.x += f.speedX + Math.sin(f.phase) * 0.28;

                    if (f.y > height + 8) {
                        f.y = -8;
                        f.x = Math.random() * width;
                    }
                    if (f.x > width + 8) f.x = -8;
                    if (f.x < -8) f.x = width + 8;
                }
                requestAnimationFrame(draw);
            }
            draw();
        }

        // Запуск всех модулей после загрузки страницы
        window.addEventListener('DOMContentLoaded', () => {
            initGarland();
            renderPrivileges('all');
            initCountdown();
            initSnowCanvas();
        });
    </script>
</body>
</html>
