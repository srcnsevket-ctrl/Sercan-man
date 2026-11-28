# Sercan-man
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SERCAN-MAN: UNLIMITED 2D - Sercan Tarafından Yapıldı</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Chakra+Petch:ital,wght@0,600;0,700;1,700&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: manipulation;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #0b132b;
            font-family: 'Chakra Petch', sans-serif;
        }
        .pixel-font {
            font-family: 'Press Start 2P', monospace;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
            image-rendering: pixelated;
        }
        /* Arcade Buton Efektleri (Mobil Modu) */
        .arcade-btn {
            background: linear-gradient(180deg, rgba(30, 41, 59, 0.88) 0%, rgba(15, 23, 42, 0.96) 100%);
            border: 3px solid rgba(255, 255, 255, 0.35);
            box-shadow: 0 6px 0 rgba(0, 0, 0, 0.6), inset 0 2px 4px rgba(255, 255, 255, 0.25);
            transition: transform 0.06s ease, box-shadow 0.06s ease, border-color 0.15s;
        }
        .arcade-btn:active, .arcade-btn.pressed {
            transform: translateY(4px);
            box-shadow: 0 2px 0 rgba(0, 0, 0, 0.7), inset 0 1px 2px rgba(255, 255, 255, 0.2);
            border-color: #fbbf24;
        }
        .baklava-btn {
            background: linear-gradient(180deg, #d97706 0%, #92400e 100%);
            border: 3px solid #fde68a;
            box-shadow: 0 6px 0 #451a03, 0 0 15px rgba(245, 158, 11, 0.5);
        }
        .baklava-btn:active, .baklava-btn.pressed {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #451a03;
        }
        .web-btn {
            background: linear-gradient(180deg, #dc2626 0%, #991b1b 100%);
            border: 3px solid #fca5a5;
            box-shadow: 0 6px 0 #450a0a, 0 0 15px rgba(239, 68, 68, 0.45);
        }
        .web-btn:active, .web-btn.pressed {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #450a0a;
        }
        /* PC Klavye Tuş Göstergesi (Keycap HUD) */
        .pc-keycap {
            background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
            border: 2px solid #64748b;
            border-bottom-width: 5px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.65);
            transition: all 0.08s ease;
        }
        .pc-keycap.active-key {
            transform: translateY(3px);
            border-bottom-width: 2px;
            border-color: #fbbf24;
            background: linear-gradient(180deg, #92400e 0%, #451a03 100%);
            box-shadow: 0 0 16px rgba(251, 191, 36, 0.75);
        }
        .platform-card {
            transition: all 0.16s ease;
        }
        .platform-card.selected {
            border-color: #fbbf24;
            background: linear-gradient(180deg, rgba(180, 83, 9, 0.45) 0%, rgba(15, 23, 42, 0.95) 100%);
            box-shadow: 0 0 24px rgba(251, 191, 36, 0.55), 0 6px 0 #78350f;
            transform: translateY(-2px);
        }
        @keyframes pulseGlow {
            0%, 100% { text-shadow: 0 0 8px #fbbf24, 0 0 18px #dc2626, 2px 2px 0 #000; transform: scale(1); }
            50% { text-shadow: 0 0 16px #fde047, 0 0 28px #ef4444, 2px 2px 0 #000; transform: scale(1.03); }
        }
        .sercan-glow {
            animation: pulseGlow 2s infinite ease-in-out;
        }
        .scanlines {
            background: linear-gradient(
                rgba(18, 16, 16, 0) 50%, 
                rgba(0, 0, 0, 0.14) 50%
            );
            background-size: 100% 4px;
            pointer-events: none;
        }
    </style>
</head>
<body class="relative w-screen h-screen overflow-hidden select-none">

    <!-- Ana Oyun Kanvası -->
    <canvas id="gameCanvas"></canvas>

    <!-- Hafif Retro CRT Tarama Çizgisi Katmanı -->
    <div class="scanlines fixed inset-0 z-10 pointer-events-none"></div>

    <!-- ÜST HUD (Oyun Sırasında Görünür) -->
    <div id="hudLayer" class="fixed top-0 left-0 right-0 z-20 p-2 sm:p-4 flex flex-wrap items-start justify-between gap-2 pointer-events-none hidden">
        
        <!-- Sol Üst: Sercan Canı, Skor & Ağ Bekleme Süresi -->
        <div class="flex flex-col gap-1.5 bg-slate-900/85 border-2 border-red-500/80 rounded-xl px-3 py-2 shadow-lg backdrop-blur-sm">
            <div class="flex items-center gap-2">
                <span class="bg-red-600 text-white pixel-font text-[9px] sm:text-[10px] px-1.5 py-0.5 rounded shadow">SERCAN</span>
                <span class="text-amber-300 font-bold text-xs sm:text-sm tracking-wider">CANI:</span>
                <div id="healthHearts" class="flex items-center gap-1 text-base sm:text-lg">❤️❤️❤️</div>
            </div>
            <div class="flex items-center justify-between gap-4">
                <span class="text-sky-300 font-bold text-xs sm:text-sm">SERCAN SKORU:</span>
                <span id="scoreDisplay" class="pixel-font text-white text-xs sm:text-sm">000000</span>
            </div>
            <div class="flex items-center justify-between gap-4 text-[10px] sm:text-xs text-slate-300">
                <span>MESAFE: <strong id="distDisplay" class="text-amber-300">0m</strong></span>
                <span id="comboDisplay" class="text-emerald-400 font-bold hidden">x1 KOMBO!</span>
            </div>
            <!-- 1 Saniyelik Ağ Bekleme Süresi Çubuğu -->
            <div class="flex items-center gap-2 mt-0.5">
                <span class="text-[10px] font-bold text-sky-300">🕸️ AĞ:</span>
                <div class="w-24 sm:w-28 h-2.5 bg-slate-800 rounded-full overflow-hidden border border-slate-600">
                    <div id="webCooldownBar" class="h-full bg-emerald-400 transition-all duration-75" style="width: 100%;"></div>
                </div>
                <span id="webStatusText" class="text-[9px] font-bold text-emerald-400">HAZIR</span>
            </div>
        </div>

        <!-- Orta Üst: Sercan İmza Rozeti -->
        <div class="hidden md:flex flex-col items-center bg-slate-900/75 border border-amber-400/50 rounded-xl px-4 py-1.5 shadow-md">
            <span class="pixel-font text-[10px] text-amber-300 tracking-widest">SERCAN-MAN UNLIMITED 2D</span>
            <span class="text-[11px] text-red-400 font-bold tracking-wider mt-0.5">★ SERCAN TARAFINDAN YAPILDI ★</span>
            <span id="hudModeBadge" class="text-[10px] text-sky-300 font-bold mt-0.5">MOD: 💻 PC</span>
        </div>

        <!-- Sağ Üst: SERCAN ENVANTERİ (Baklava Slotu) & Ses/Duraklat -->
        <div class="flex items-center gap-2 pointer-events-auto">
            <!-- Sercan Envanteri Kutusu -->
            <div id="inventoryBox" class="flex items-center gap-2.5 bg-gradient-to-br from-amber-950/90 to-slate-900/90 border-2 border-amber-400 rounded-xl px-3 py-1.5 shadow-lg">
                <div class="relative flex items-center justify-center w-9 h-9 sm:w-11 sm:h-11 bg-amber-500/20 rounded-lg border border-amber-300/60">
                    <!-- Özel Çizilmiş Antep Fıstıklı Baklava SVG İkonu -->
                    <svg viewBox="0 0 64 64" class="w-8 h-8 sm:w-9 sm:h-9 drop-shadow">
                        <polygon points="8,42 32,54 56,42 56,48 32,60 8,48" fill="#78350f"/>
                        <polygon points="8,35 32,47 56,35 56,43 32,55 8,43" fill="#4d7c0f"/>
                        <circle cx="20" cy="43" r="2.2" fill="#84cc16"/>
                        <circle cx="28" cy="47" r="2.5" fill="#a3e635"/>
                        <circle cx="36" cy="46" r="2.3" fill="#65a30d"/>
                        <circle cx="44" cy="42" r="2.1" fill="#84cc16"/>
                        <circle cx="32" cy="42" r="2" fill="#bef264"/>
                        <polygon points="8,26 32,38 56,26 56,36 32,48 8,36" fill="#d97706"/>
                        <line x1="10" y1="30" x2="32" y2="41" stroke="#fef3c7" stroke-width="1.2" opacity="0.7"/>
                        <line x1="32" y1="41" x2="54" y2="30" stroke="#fef3c7" stroke-width="1.2" opacity="0.7"/>
                        <line x1="10" y1="33" x2="32" y2="44" stroke="#92400e" stroke-width="1.2"/>
                        <line x1="32" y1="44" x2="54" y2="33" stroke="#92400e" stroke-width="1.2"/>
                        <polygon points="32,12 56,26 32,38 8,26" fill="#f59e0b"/>
                        <polygon points="32,14 51,25 32,35 13,25" fill="#fbbf24"/>
                        <polygon points="24,20 35,17 41,22 29,25" fill="#fef9c3" opacity="0.75"/>
                    </svg>
                    <span id="baklavaCountBadge" class="absolute -bottom-1.5 -right-1.5 bg-emerald-500 text-slate-950 font-extrabold pixel-font text-[9px] sm:text-[10px] px-1.5 py-0.5 rounded-md border border-white shadow">x2</span>
                </div>
                <div class="flex flex-col">
                    <span class="text-[9px] sm:text-[10px] text-amber-300 font-bold tracking-wider uppercase">SERCAN ENVANTERİ</span>
                    <span class="text-white font-bold text-xs sm:text-sm">ANTEP BAKLAVASI</span>
                    <span id="invHintText" class="text-[10px] text-amber-200/90 hidden sm:inline">[F / E] Düşmana Fırlat!</span>
                </div>
            </div>

            <!-- Ses Aç/Kapa Butonu -->
            <button id="muteBtn" class="arcade-btn rounded-xl p-2.5 text-white text-sm sm:text-base font-bold cursor-pointer" title="Sesi Aç/Kapat">
                🔊
            </button>
            <!-- Duraklat Butonu -->
            <button id="pauseBtn" class="arcade-btn rounded-xl p-2.5 text-white text-xs sm:text-sm font-bold cursor-pointer" title="Duraklat">
                ⏸️
            </button>
        </div>
    </div>

    <!-- BAŞLANGIÇ EKRANI (Platform Seçimi: MOBİL vs PC + Sercan İmzası) -->
    <div id="startScreen" class="fixed inset-0 z-30 flex flex-col items-center justify-between py-4 sm:py-6 px-4 bg-gradient-to-b from-sky-900/45 via-slate-950/55 to-slate-950/85 backdrop-blur-[2px] overflow-y-auto">
        
        <!-- Üst Kırmızı SERCAN Rozeti -->
        <div class="flex flex-col items-center mt-1">
            <div class="bg-red-600 border-4 border-white px-5 py-1.5 shadow-[0_6px_0_#7f1d1d] mb-2.5 transform -rotate-1">
                <span class="pixel-font text-white text-xs sm:text-base tracking-widest">SERCAN</span>
            </div>
            
            <!-- Ana Başlık: SERCAN-MAN UNLIMITED 2D -->
            <h1 class="pixel-font text-center text-white text-xl sm:text-4xl md:text-5xl leading-tight drop-shadow-[0_6px_0_#1e3a8a]" style="text-shadow: 4px 4px 0 #dc2626, -2px -2px 0 #1d4ed8, 0 8px 20px rgba(0,0,0,0.85);">
                SERCAN-MAN<br>
                <span class="text-sky-200 text-lg sm:text-3xl md:text-4xl">UNLIMITED</span>
                <span class="text-amber-400 text-base sm:text-2xl align-top ml-1">2D</span>
            </h1>

            <!-- Zorunlu İmza: SERCAN TARAFINDAN YAPILDI -->
            <div class="mt-3 bg-slate-950/90 border-2 border-amber-400 rounded-2xl px-4 py-2 shadow-[0_0_25px_rgba(251,191,36,0.5)]">
                <p class="pixel-font text-amber-300 text-[10px] sm:text-sm md:text-base text-center sercan-glow tracking-wider">
                    ★ SERCAN TARAFINDAN YAPILDI ★
                </p>
            </div>
        </div>

        <!-- PLATFORM SEÇİMİ: MOBİL Mİ PC Mİ? -->
        <div class="w-full max-w-2xl bg-slate-900/92 border-2 border-amber-400/80 rounded-2xl p-3.5 sm:p-4 shadow-2xl text-white my-2">
            <div class="text-center mb-3">
                <span class="pixel-font text-[10px] sm:text-xs text-amber-300 tracking-wider">1. ADIM: CİHAZINI SEÇ (SERCAN KONTROL MODU)</span>
            </div>
            <div class="grid grid-cols-2 gap-3 mb-3">
                <button id="selectMobileBtn" type="button" class="platform-card flex flex-col items-center justify-center p-3 rounded-xl border-2 border-slate-600 bg-slate-800/80 hover:border-amber-300 cursor-pointer">
                    <span class="text-2xl sm:text-3xl mb-1">📱</span>
                    <span class="pixel-font text-xs sm:text-sm text-white">MOBİL</span>
                    <span class="text-[10px] sm:text-xs text-sky-300 mt-1 text-center">Dokunmatik Butonlar + Ekrana Dokunarak Ağ At</span>
                </button>
                <button id="selectPcBtn" type="button" class="platform-card selected flex flex-col items-center justify-center p-3 rounded-xl border-2 border-slate-600 bg-slate-800/80 hover:border-amber-300 cursor-pointer">
                    <span class="text-2xl sm:text-3xl mb-1">💻</span>
                    <span class="pixel-font text-xs sm:text-sm text-white">PC</span>
                    <span class="text-[10px] sm:text-xs text-amber-300 mt-1 text-center">Klavye Tuşları + Altta Canlı Tuş Göstergesi</span>
                </button>
            </div>

            <!-- Seçilen Platforma Göre Dinamik Kontrol Özeti -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
                <div id="platformControlsSummary" class="bg-slate-800/90 rounded-xl p-2.5 border border-slate-700">
                    <!-- JS ile doldurulur -->
                </div>
                <div class="bg-amber-950/55 rounded-xl p-2.5 border border-amber-500/50">
                    <div class="text-amber-300 font-bold mb-1 flex items-center gap-1.5">
                        <span>🥮</span> SERCAN ANTEP BAKLAVASI
                    </div>
                    <p class="text-[11px] text-amber-100 leading-relaxed">
                        Çatılardaki <strong>Antep Fıstıklı Baklavaları</strong> topla, <strong>SERCAN ENVANTERİ</strong>'nde biriktir ve düşmanları tek vuruşta yok et! Düşmanlar mesafe ilerledikçe kademeli gelir.
                    </p>
                </div>
            </div>
        </div>

        <!-- Alt Başlat Butonu -->
        <div class="flex flex-col items-center gap-1.5 mb-1">
            <button id="startBtn" class="pixel-font bg-gradient-to-b from-red-500 to-red-700 hover:from-red-400 hover:to-red-600 text-white text-xs sm:text-base px-7 py-3.5 rounded-2xl border-4 border-white shadow-[0_8px_0_#450a0a,0_0_30px_rgba(239,68,68,0.8)] active:translate-y-1 transition cursor-pointer">
                OYUNU BAŞLAT (SPACE / DOKUN)
            </button>
            <span class="text-[11px] text-slate-300 font-semibold tracking-wider">Tasarım, Kod & Baklava Gücü: SERCAN</span>
        </div>
    </div>

    <!-- DURAKLATMA EKRANI (Mod Değiştirme Seçeneğiyle) -->
    <div id="pauseScreen" class="fixed inset-0 z-30 flex flex-col items-center justify-center bg-slate-950/80 backdrop-blur-sm hidden px-4">
        <div class="bg-slate-900 border-4 border-amber-400 rounded-3xl p-6 sm:p-8 max-w-md w-full text-center shadow-2xl">
            <span class="bg-red-600 text-white pixel-font text-[10px] px-2.5 py-1 rounded">SERCAN-MAN</span>
            <h2 class="pixel-font text-xl sm:text-2xl text-white mt-3 mb-2">OYUN DURAKLATILDI</h2>
            <p class="text-amber-300 font-bold text-sm mb-5">★ SERCAN TARAFINDAN YAPILDI ★</p>
            
            <!-- Oyun İçi Mod Değiştirici -->
            <div class="flex items-center justify-center gap-2 mb-5">
                <button id="pauseMobileBtn" class="flex-1 py-2 px-3 rounded-xl border-2 border-slate-600 bg-slate-800 text-white font-bold text-xs cursor-pointer">📱 MOBİL MODU</button>
                <button id="pausePcBtn" class="flex-1 py-2 px-3 rounded-xl border-2 border-slate-600 bg-slate-800 text-white font-bold text-xs cursor-pointer">💻 PC MODU</button>
            </div>

            <div class="flex flex-col gap-3">
                <button id="resumeBtn" class="pixel-font bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm py-3.5 px-6 rounded-xl border-2 border-white shadow-lg cursor-pointer">
                    DEVAM ET
                </button>
                <button id="restartFromPauseBtn" class="pixel-font bg-red-600 hover:bg-red-500 text-white text-xs sm:text-sm py-3.5 px-6 rounded-xl border-2 border-white shadow-lg cursor-pointer">
                    YENİDEN BAŞLAT
                </button>
            </div>
        </div>
    </div>

    <!-- OYUN BİTTİ (GAME OVER) EKRANI -->
    <div id="gameOverScreen" class="fixed inset-0 z-30 flex flex-col items-center justify-center bg-slate-950/85 backdrop-blur-md hidden px-4">
        <div class="bg-slate-900 border-4 border-red-500 rounded-3xl p-6 sm:p-8 max-w-md w-full text-center shadow-[0_0_50px_rgba(220,38,38,0.5)]">
            <div class="inline-block bg-red-600 text-white pixel-font text-[10px] px-3 py-1 rounded mb-2">SERCAN EVRENİ</div>
            <h2 class="pixel-font text-2xl sm:text-3xl text-red-400 mb-2">GÖREV SONA ERDİ</h2>
            <p class="text-amber-300 font-bold text-xs sm:text-sm mb-5">★ SERCAN TARAFINDAN YAPILDI ★</p>
            
            <div class="bg-slate-800/90 rounded-2xl p-4 mb-6 border border-slate-700 space-y-2 text-sm">
                <div class="flex justify-between text-slate-300">
                    <span>SERCAN SKORU:</span>
                    <span id="finalScore" class="pixel-font text-amber-400">0</span>
                </div>
                <div class="flex justify-between text-slate-300">
                    <span>EN YÜKSEK SERCAN SKORU:</span>
                    <span id="bestScore" class="pixel-font text-emerald-400">0</span>
                </div>
                <div class="flex justify-between text-slate-300">
                    <span>BAKLAVA İLE YOK EDİLEN DÜŞMAN:</span>
                    <span id="baklavaKills" class="font-bold text-amber-300">0</span>
                </div>
            </div>

            <button id="restartBtn" class="w-full pixel-font bg-gradient-to-b from-amber-400 to-amber-600 hover:from-amber-300 hover:to-amber-500 text-slate-950 text-xs sm:text-sm py-4 px-6 rounded-2xl border-2 border-white shadow-[0_6px_0_#78350f] active:translate-y-1 transition cursor-pointer">
                TEKRAR OYNA (SPACE)
            </button>
        </div>
    </div>

    <!-- 1) MOBİL DOKUNMATİK KONTROLLER (Sadece MOBİL seçilince görünür) -->
    <div id="touchControls" class="fixed bottom-3 left-3 right-3 z-20 flex items-end justify-between pointer-events-none hidden">
        <!-- Sol Kontroller: Sadece Zıpla & Eğil (Ağ atma ayrı!) -->
        <div class="flex gap-2.5 pointer-events-auto">
            <button id="btnJump" class="arcade-btn rounded-2xl w-16 h-16 sm:w-20 sm:h-20 flex flex-col items-center justify-center text-white">
                <span class="text-xl sm:text-2xl">⬆️</span>
                <span class="text-[10px] sm:text-xs font-bold tracking-tight mt-0.5">ZIPLA</span>
            </button>
            <button id="btnCrouch" class="arcade-btn rounded-2xl w-16 h-16 sm:w-20 sm:h-20 flex flex-col items-center justify-center text-white">
                <span class="text-xl sm:text-2xl">⬇️</span>
                <span class="text-[10px] sm:text-xs font-bold tracking-tight mt-0.5">EĞİL</span>
            </button>
        </div>

        <!-- Sağ Kontroller: Ağ At/Sık (1sn Bekleme) & Baklava At -->
        <div class="flex gap-2.5 pointer-events-auto">
            <button id="btnWebShot" class="web-btn rounded-2xl w-20 h-16 sm:w-24 sm:h-20 flex flex-col items-center justify-center text-white relative overflow-hidden">
                <div id="mobileWebCdOverlay" class="absolute inset-0 bg-slate-950/75 pointer-events-none transition-all duration-75" style="height: 0%;"></div>
                <span class="text-xl sm:text-2xl relative z-10">🕸️</span>
                <span class="text-[9px] sm:text-[11px] font-bold tracking-tight mt-0.5 relative z-10">AĞ AT (1s)</span>
            </button>
            <button id="btnThrowBaklava" class="baklava-btn rounded-2xl w-20 h-16 sm:w-24 sm:h-20 flex flex-col items-center justify-center text-white relative">
                <span id="touchBaklavaBadge" class="absolute -top-2 -right-2 bg-emerald-500 text-slate-950 pixel-font text-[9px] px-1.5 py-0.5 rounded-md border border-white">x2</span>
                <span class="text-xl sm:text-2xl">🥮</span>
                <span class="text-[9px] sm:text-[11px] font-extrabold tracking-tight mt-0.5">BAKLAVA AT</span>
            </button>
        </div>
    </div>

    <!-- 2) PC KLAVYE TUŞ GÖSTERGESİ (Sadece PC seçilince görünür, dokunmatik değildir; klavye tuş adlarını gösterir) -->
    <div id="pcKeyHud" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-20 flex flex-wrap items-center justify-center gap-2 sm:gap-3 pointer-events-none hidden">
        <!-- Zıpla Tuşu -->
        <div id="keycapJump" class="pc-keycap rounded-xl px-3 py-2 flex flex-col items-center min-w-[82px]">
            <span class="pixel-font text-[10px] sm:text-xs text-amber-300">SPACE / W</span>
            <span class="text-[11px] text-slate-200 font-bold mt-1">⬆️ ZIPLA</span>
        </div>
        <!-- Eğil Tuşu -->
        <div id="keycapCrouch" class="pc-keycap rounded-xl px-3 py-2 flex flex-col items-center min-w-[78px]">
            <span class="pixel-font text-[10px] sm:text-xs text-sky-300">C / S / ↓</span>
            <span class="text-[11px] text-slate-200 font-bold mt-1">⬇️ EĞİL</span>
        </div>
        <!-- Ağ At & Sallan (1sn Bekleme) -->
        <div id="keycapWebSwing" class="pc-keycap rounded-xl px-3 py-2 flex flex-col items-center min-w-[115px] relative overflow-hidden">
            <span class="pixel-font text-[10px] sm:text-xs text-red-300">SOL TIK / Z</span>
            <span id="pcWebKeyLabel" class="text-[11px] text-slate-200 font-bold mt-1">🕸️ AĞ SALLAN (1s)</span>
        </div>
        <!-- Ağ Mermisi Sık -->
        <div id="keycapWebShot" class="pc-keycap rounded-xl px-3 py-2 flex flex-col items-center min-w-[82px]">
            <span class="pixel-font text-[10px] sm:text-xs text-cyan-300">X / Q</span>
            <span class="text-[11px] text-slate-200 font-bold mt-1">💥 AĞ SIK</span>
        </div>
        <!-- Baklava At -->
        <div id="keycapBaklava" class="pc-keycap rounded-xl px-3 py-2 flex flex-col items-center min-w-[92px] border-amber-500/70">
            <span class="pixel-font text-[10px] sm:text-xs text-amber-400">F / E</span>
            <span class="text-[11px] text-amber-200 font-bold mt-1">🥮 BAKLAVA AT</span>
        </div>
    </div>

<script>
/**
 * SERCAN-MAN: UNLIMITED 2D
 * Yapımcı: SERCAN (SERCAN TARAFINDAN YAPILDI)
 * Özellikler: Mobil/PC Platform Seçimi, Yavaşlatılmış Akıcı Tempo, Zıplamadan Ayrılmış
 * 1sn Beklemeli Ağ Mekaniği, Kademeli Düşman Girişi ve Antep Baklavası Envanter Sistemi.
 */

window.addEventListener('load', () => {
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // UI Elementleri
    const startScreen = document.getElementById('startScreen');
    const hudLayer = document.getElementById('hudLayer');
    const touchControls = document.getElementById('touchControls');
    const pcKeyHud = document.getElementById('pcKeyHud');
    const pauseScreen = document.getElementById('pauseScreen');
    const gameOverScreen = document.getElementById('gameOverScreen');

    const scoreDisplay = document.getElementById('scoreDisplay');
    const distDisplay = document.getElementById('distDisplay');
    const comboDisplay = document.getElementById('comboDisplay');
    const healthHearts = document.getElementById('healthHearts');
    const baklavaCountBadge = document.getElementById('baklavaCountBadge');
    const touchBaklavaBadge = document.getElementById('touchBaklavaBadge');
    const webCooldownBar = document.getElementById('webCooldownBar');
    const webStatusText = document.getElementById('webStatusText');
    const mobileWebCdOverlay = document.getElementById('mobileWebCdOverlay');
    const pcWebKeyLabel = document.getElementById('pcWebKeyLabel');
    const hudModeBadge = document.getElementById('hudModeBadge');

    // Platform Modu ('PC' veya 'MOBILE')
    const isLikelyMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent) || window.innerWidth < 768;
    let platformMode = isLikelyMobile ? 'MOBILE' : 'PC';

    function setPlatformMode(mode) {
        platformMode = mode;
        const mobileBtn = document.getElementById('selectMobileBtn');
        const pcBtn = document.getElementById('selectPcBtn');
        const pauseMobileBtn = document.getElementById('pauseMobileBtn');
        const pausePcBtn = document.getElementById('pausePcBtn');
        const summaryBox = document.getElementById('platformControlsSummary');

        if (mode === 'MOBILE') {
            mobileBtn.classList.add('selected');
            pcBtn.classList.remove('selected');
            pauseMobileBtn.classList.add('border-amber-400', 'bg-amber-900/50');
            pausePcBtn.classList.remove('border-amber-400', 'bg-amber-900/50');
            hudModeBadge.textContent = 'MOD: 📱 MOBİL';
            summaryBox.innerHTML = `
                <div class="text-sky-300 font-bold mb-1 flex items-center gap-1.5">
                    <span>📱</span> MOBİL DOKUNMATİK KONTROLLER
                </div>
                <ul class="space-y-1 text-slate-200 text-[11px]">
                    <li><strong class="text-amber-300">ZIPLA Butonu:</strong> Sadece Zıplar</li>
                    <li><strong class="text-amber-300">Ekrana Dokun / AĞ AT:</strong> Havada Ağ At & Sallan (1sn bekleme)</li>
                    <li><strong class="text-amber-300">EĞİL Butonu:</strong> Lazerlerin altından kay</li>
                    <li><strong class="text-amber-300">BAKLAVA AT:</strong> Envanterden baklava fırlat</li>
                </ul>
            `;
        } else {
            pcBtn.classList.add('selected');
            mobileBtn.classList.remove('selected');
            pausePcBtn.classList.add('border-amber-400', 'bg-amber-900/50');
            pauseMobileBtn.classList.remove('border-amber-400', 'bg-amber-900/50');
            hudModeBadge.textContent = 'MOD: 💻 PC';
            summaryBox.innerHTML = `
                <div class="text-amber-300 font-bold mb-1 flex items-center gap-1.5">
                    <span>💻</span> PC KLAVYE TUŞLARI (ALTTA GÖSTERİLİR)
                </div>
                <ul class="space-y-1 text-slate-200 text-[11px]">
                    <li><strong class="text-amber-300">SPACE / W / ↑:</strong> Sadece Zıplar</li>
                    <li><strong class="text-amber-300">SOL TIK / Z / SHIFT:</strong> Ağ At & Sallan (1sn bekleme)</li>
                    <li><strong class="text-amber-300">C / S / ↓:</strong> Eğil & Kay • <strong class="text-cyan-300">X / Q:</strong> Ağ Sık</li>
                    <li><strong class="text-emerald-300">F / E:</strong> Antep Baklavası Fırlat!</li>
                </ul>
            `;
        }

        // Oyun aktifse kontrol çubuklarını anında güncelle
        if (gameState === 'PLAYING' || gameState === 'PAUSED') {
            applyControlVisibility();
        }
    }

    function applyControlVisibility() {
        if (platformMode === 'MOBILE') {
            touchControls.classList.remove('hidden');
            pcKeyHud.classList.add('hidden');
        } else {
            touchControls.classList.add('hidden');
            pcKeyHud.classList.remove('hidden');
        }
    }

    // =========================================================================
    // 1. SES MOTORU (Web Audio API - Harici Dosya Gerektirmeyen Retro Synth)
    // =========================================================================
    class SoundEngine {
        constructor() {
            this.ctx = null;
            this.muted = false;
            this.bgmTimer = null;
            this.step = 0;
        }

        init() {
            if (!this.ctx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                this.ctx = new AudioCtx();
            }
            if (this.ctx.state === 'suspended') {
                this.ctx.resume();
            }
        }

        playTone(freq, type, duration, vol = 0.12, slideFreq = null) {
            if (this.muted || !this.ctx) return;
            try {
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
                if (slideFreq) {
                    osc.frequency.exponentialRampToValueAtTime(slideFreq, this.ctx.currentTime + duration);
                }
                gain.gain.setValueAtTime(vol, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + duration);
            } catch (e) {}
        }

        jump() { this.playTone(260, 'square', 0.16, 0.1, 560); }
        webSwing() { this.playTone(720, 'sawtooth', 0.18, 0.09, 280); }
        webShoot() { this.playTone(900, 'triangle', 0.1, 0.1, 320); }
        slide() { this.playTone(150, 'sawtooth', 0.14, 0.06, 90); }
        
        pickupBaklava() {
            this.playTone(587.33, 'sine', 0.1, 0.14);
            setTimeout(() => this.playTone(880, 'triangle', 0.18, 0.15), 75);
        }

        throwBaklava() {
            this.playTone(420, 'triangle', 0.16, 0.14, 780);
        }

        baklavaHit() {
            this.playTone(180, 'sawtooth', 0.25, 0.18, 45);
            this.playTone(520, 'square', 0.15, 0.12, 120);
        }

        enemyHit() {
            this.playTone(220, 'square', 0.15, 0.13, 85);
        }

        playerHurt() {
            this.playTone(190, 'sawtooth', 0.32, 0.2, 55);
        }

        startMusic() {
            this.stopMusic();
            const bassNotes = [110, 110, 130.81, 146.83, 110, 110, 164.81, 146.83];
            this.bgmTimer = setInterval(() => {
                if (this.muted || gameState !== 'PLAYING') return;
                const note = bassNotes[this.step % bassNotes.length];
                this.playTone(note, 'triangle', 0.16, 0.042);
                if (this.step % 4 === 2) {
                    this.playTone(note * 2, 'square', 0.08, 0.022);
                }
                this.step++;
            }, 250);
        }

        stopMusic() {
            if (this.bgmTimer) clearInterval(this.bgmTimer);
        }
    }

    const sfx = new SoundEngine();

    // =========================================================================
    // 2. PROSEDÜREL YÜKSEK DETAYLI DOKU (TEXTURE) ÜRETİCİ
    // =========================================================================
    const textures = {};

    function createProceduralTextures() {
        // A) Çatı Beton & Asfalt Dokusu
        const roofCan = document.createElement('canvas');
        roofCan.width = 128;
        roofCan.height = 128;
        const rCtx = roofCan.getContext('2d');
        rCtx.fillStyle = '#334155';
        rCtx.fillRect(0, 0, 128, 128);
        for (let i = 0; i < 650; i++) {
            const x = Math.random() * 128;
            const y = Math.random() * 128;
            rCtx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,0.06)' : 'rgba(0,0,0,0.16)';
            rCtx.fillRect(x, y, 2, 2);
        }
        rCtx.fillStyle = '#64748b';
        rCtx.fillRect(0, 0, 128, 10);
        rCtx.fillStyle = '#94a3b8';
        rCtx.fillRect(0, 0, 128, 3);
        rCtx.fillStyle = '#1e293b';
        rCtx.fillRect(0, 10, 128, 4);
        textures.rooftop = ctx.createPattern(roofCan, 'repeat');

        // B) Gökdelen Cam & Çelik Cephe Dokusu
        const bldCan = document.createElement('canvas');
        bldCan.width = 64;
        bldCan.height = 64;
        const bCtx = bldCan.getContext('2d');
        bCtx.fillStyle = '#1e293b';
        bCtx.fillRect(0, 0, 64, 64);
        for (let y = 6; y < 60; y += 16) {
            for (let x = 6; x < 60; x += 16) {
                const lit = Math.random() > 0.42;
                bCtx.fillStyle = lit ? '#fef08a' : '#0f172a';
                bCtx.fillRect(x, y, 10, 11);
                if (lit) {
                    bCtx.fillStyle = 'rgba(255,255,255,0.4)';
                    bCtx.fillRect(x, y, 4, 4);
                }
            }
        }
        textures.buildingFacade = ctx.createPattern(bldCan, 'repeat');

        // C) Yüksek Detaylı Antep Fıstıklı Baklava Sprite'ı
        const bakCan = document.createElement('canvas');
        bakCan.width = 64;
        bakCan.height = 64;
        const bk = bakCan.getContext('2d');
        bk.fillStyle = 'rgba(120, 53, 15, 0.85)';
        bk.beginPath();
        bk.moveTo(6, 40); bk.lineTo(32, 54); bk.lineTo(58, 40); bk.lineTo(58, 46); bk.lineTo(32, 60); bk.lineTo(6, 46);
        bk.closePath(); bk.fill();

        bk.fillStyle = '#3f6212';
        bk.beginPath();
        bk.moveTo(6, 33); bk.lineTo(32, 47); bk.lineTo(58, 33); bk.lineTo(58, 42); bk.lineTo(32, 56); bk.lineTo(6, 42);
        bk.closePath(); bk.fill();

        const pistachioColors = ['#65a30d', '#84cc16', '#a3e635', '#bef264', '#365314'];
        for (let i = 0; i < 42; i++) {
            const px = 11 + Math.random() * 42;
            const py = 36 + Math.random() * 14;
            bk.fillStyle = pistachioColors[i % pistachioColors.length];
            bk.fillRect(px, py, 3, 2.5);
        }

        bk.fillStyle = '#d97706';
        bk.beginPath();
        bk.moveTo(6, 23); bk.lineTo(32, 37); bk.lineTo(58, 23); bk.lineTo(58, 34); bk.lineTo(32, 48); bk.lineTo(6, 34);
        bk.closePath(); bk.fill();

        for (let layer = 0; layer < 4; layer++) {
            const offset = layer * 2.6;
            bk.strokeStyle = layer % 2 === 0 ? '#fde68a' : '#92400e';
            bk.lineWidth = 1.2;
            bk.beginPath();
            bk.moveTo(7, 25 + offset);
            bk.lineTo(32, 39 + offset);
            bk.lineTo(57, 25 + offset);
            bk.stroke();
        }

        const topGrad = bk.createLinearGradient(8, 10, 56, 36);
        topGrad.addColorStop(0, '#f59e0b');
        topGrad.addColorStop(0.5, '#fbbf24');
        topGrad.addColorStop(1, '#b45309');
        bk.fillStyle = topGrad;
        bk.beginPath();
        bk.moveTo(32, 9); bk.lineTo(58, 23); bk.lineTo(32, 37); bk.lineTo(6, 23);
        bk.closePath(); bk.fill();

        bk.fillStyle = 'rgba(254, 249, 195, 0.7)';
        bk.beginPath();
        bk.ellipse(28, 20, 10, 4, -0.2, 0, Math.PI * 2);
        bk.fill();
        bk.strokeStyle = '#78350f';
        bk.lineWidth = 1.5;
        bk.stroke();

        textures.baklavaCanvas = bakCan;
    }

    // =========================================================================
    // 3. OYUN DURUMU & SABİTLER (Yavaşlatılmış Dengeli Tempo)
    // =========================================================================
    let width = window.innerWidth;
    let height = window.innerHeight;
    let gameState = 'START'; // START, PLAYING, PAUSED, GAMEOVER
    let score = 0;
    let bestScore = parseInt(localStorage.getItem('sercanManBestScore') || '0', 10);
    let distanceMeters = 0;
    let baklavaKills = 0;
    let combo = 1;
    let comboTimer = 0;
    let screenShake = 0;
    let frameCount = 0;
    let gameSpeed = 4.2; // Önceki 6.5 yerine daha akıcı ve kontrollü 4.2 başlangıç hızı

    // Girdi Kontrolleri
    const keys = {
        right: false,
        left: false,
        up: false,
        down: false
    };

    // =========================================================================
    // 4. PARALLAX ŞEHİR ARKA PLANI (SERCAN MARKALI GÖKDELENLER & TABELALAR)
    // =========================================================================
    const clouds = [];
    const farBuildings = [];
    const midBuildings = [];
    const sercanSigns = [
        "SERCAN TOWER",
        "SERCAN BAKLAVA",
        "SERCAN STUDIOS",
        "SERCAN TECH",
        "MADE BY SERCAN",
        "SERCAN ANTEP"
    ];

    function initBackground() {
        clouds.length = 0;
        farBuildings.length = 0;
        midBuildings.length = 0;

        for (let i = 0; i < 8; i++) {
            clouds.push({
                x: Math.random() * width * 1.5,
                y: 40 + Math.random() * (height * 0.35),
                w: 90 + Math.random() * 110,
                speed: 0.25 + Math.random() * 0.35
            });
        }

        let fx = 0;
        for (let i = 0; i < 14; i++) {
            const bw = 90 + Math.random() * 80;
            const bh = 180 + Math.random() * 220;
            farBuildings.push({
                x: fx,
                w: bw,
                h: bh,
                color: i % 2 === 0 ? '#3b6998' : '#4a7bb0',
                hasAntenna: Math.random() > 0.5
            });
            fx += bw + 12;
        }

        let mx = 0;
        for (let i = 0; i < 10; i++) {
            const bw = 130 + Math.random() * 90;
            const bh = 140 + Math.random() * 180;
            midBuildings.push({
                x: mx,
                w: bw,
                h: bh,
                sign: sercanSigns[i % sercanSigns.length],
                signColor: i % 2 === 0 ? '#ef4444' : '#f59e0b'
            });
            mx += bw + 35;
        }
    }

    // =========================================================================
    // 5. OYUNCU: SERCAN-MAN (SPIDER-MAN) KARAKTERİ & 1 SN AĞ BEKLEME SÜRESİ
    // =========================================================================
    const WEB_COOLDOWN_MAX = 60; // 60 kare = 1.0 saniye bekleme süresi

    const player = {
        x: 140,
        y: 200,
        w: 44,
        h: 58,
        vy: 0,
        vx: 0,
        grounded: false,
        crouching: false,
        swinging: false,
        swingAnchor: null,
        hp: 3,
        maxHp: 3,
        invulnTimer: 0,
        baklavaCount: 2,
        flipAngle: 0,
        webCooldown: 0,    // 1 saniyelik ağ bekleme sayacı
        shootCooldown: 0,
        throwCooldown: 0,

        reset() {
            this.x = Math.min(180, width * 0.22);
            this.y = height * 0.45;
            this.vy = 0;
            this.vx = 0;
            this.grounded = false;
            this.crouching = false;
            this.swinging = false;
            this.swingAnchor = null;
            this.hp = 3;
            this.invulnTimer = 0;
            this.baklavaCount = 2;
            this.flipAngle = 0;
            this.webCooldown = 0;
            this.shootCooldown = 0;
            this.throwCooldown = 0;
            updateHUD();
        }
    };

    // =========================================================================
    // 6. DÜNYA NESNELERİ: ÇATILAR, ENGELLER, BAKLAVALAR, KADEMELİ DÜŞMANLAR
    // =========================================================================
    let platforms = [];
    let obstacles = [];
    let baklavas = [];
    let enemies = [];
    let projectiles = [];
    let particles = [];
    let floatingTexts = [];
    let generatedDistance = 0;

    function spawnFloatingText(x, y, text, color = '#fbbf24', size = 14) {
        floatingTexts.push({
            x, y, text, color, size,
            vy: -1.5,
            life: 65,
            maxLife: 65
        });
    }

    function spawnParticles(x, y, colors, count = 14, speed = 5) {
        for (let i = 0; i < count; i++) {
            const angle = Math.random() * Math.PI * 2;
            const spd = 1 + Math.random() * speed;
            particles.push({
                x, y,
                vx: Math.cos(angle) * spd,
                vy: Math.sin(angle) * spd - 1.5,
                size: 3 + Math.random() * 4,
                color: colors[Math.floor(Math.random() * colors.length)],
                life: 25 + Math.random() * 20,
                maxLife: 45
            });
        }
    }

    function initWorld() {
        platforms = [];
        obstacles = [];
        baklavas = [];
        enemies = [];
        projectiles = [];
        particles = [];
        floatingTexts = [];
        generatedDistance = 0;

        const baseFloorY = height * 0.74;
        // Başlangıç Helipad Çatısı (Güvenli Isınma Alanı)
        platforms.push({
            x: -50,
            y: baseFloorY,
            w: Math.max(920, width * 1.05),
            h: height - baseFloorY + 50,
            isHelipad: true,
            label: "SERCAN HELIPAD"
        });

        // Başlangıç çatısında 2 adet toplanabilir Sercan Baklavası
        baklavas.push({
            x: 420,
            y: baseFloorY - 58,
            w: 44,
            h: 44,
            bobOffset: 0,
            collected: false
        });
        baklavas.push({
            x: 680,
            y: baseFloorY - 58,
            w: 44,
            h: 44,
            bobOffset: 1.5,
            collected: false
        });

        let currentX = platforms[0].x + platforms[0].w;
        for (let i = 0; i < 6; i++) {
            currentX = generateNextRooftop(currentX);
        }
    }

    function generateNextRooftop(prevEndX) {
        const gap = 105 + Math.random() * 115;
        const startX = prevEndX + gap;
        const platW = 520 + Math.random() * 420;
        const minY = height * 0.58;
        const maxY = height * 0.78;
        const platY = Math.max(minY, Math.min(maxY, height * 0.69 + (Math.random() - 0.5) * 95));

        generatedDistance += (gap + platW) * 0.04;

        const buildingNames = ["SERCAN PLAZA", "SERCAN BAKLAVA", "SERCAN CORP", "SERCAN LABS"];
        platforms.push({
            x: startX,
            y: platY,
            w: platW,
            h: height - platY + 60,
            isHelipad: false,
            label: buildingNames[Math.floor(Math.random() * buildingNames.length)]
        });

        // Boşluk üzerine bonus baklava
        if (Math.random() > 0.35) {
            baklavas.push({
                x: prevEndX + gap * 0.5 - 20,
                y: platY - 115,
                w: 44,
                h: 44,
                bobOffset: Math.random() * 6,
                collected: false
            });
        }

        // Çatı üzerine Engel ekle (İlk 45m sonrası hafif engeller başlar)
        if (generatedDistance > 45) {
            const obsRoll = Math.random();
            if (obsRoll < 0.45) {
                obstacles.push({
                    type: 'LASER_GATE',
                    x: startX + platW * 0.36,
                    y: platY - 96,
                    w: 36,
                    h: 62,
                    anim: 0
                });
            } else if (obsRoll < 0.85) {
                obstacles.push({
                    type: 'AC_SPIKES',
                    x: startX + platW * 0.38,
                    y: platY - 44,
                    w: 54,
                    h: 44,
                    anim: 0
                });
            }
        }

        // Çatıya toplanabilir Antep Baklavası koy
        if (Math.random() > 0.25) {
            baklavas.push({
                x: startX + platW * 0.52,
                y: platY - 56,
                w: 44,
                h: 44,
                bobOffset: Math.random() * Math.PI,
                collected: false
            });
        }

        // KADEMELİ DÜŞMAN ÇIKIŞI:
        // 0m - 120m arası: Düşman yok! Oyuncu mekaniklere alışır ve baklava toplar.
        // 120m sonrası: Güvenlik Robotu (SECURITY_MECH) ortaya çıkar.
        // 240m sonrası: Symbiote Canavar (SYMBIOTE_BRUTE) eklenir.
        // 360m sonrası: Planörlü Goblin (GOBLIN_GLIDER) eklenir.
        if (generatedDistance >= 120) {
            const enemyX = startX + platW * 0.76;
            const availableTypes = ['SECURITY_MECH'];
            if (generatedDistance >= 240) availableTypes.push('SYMBIOTE_BRUTE');
            if (generatedDistance >= 360) availableTypes.push('GOBLIN_GLIDER');

            const chosenType = availableTypes[Math.floor(Math.random() * availableTypes.length)];

            if (chosenType === 'GOBLIN_GLIDER') {
                enemies.push({
                    type: 'GOBLIN_GLIDER',
                    x: enemyX,
                    y: platY - 95,
                    baseY: platY - 95,
                    w: 52,
                    h: 54,
                    vx: -1.0,
                    hp: 2,
                    anim: 0,
                    shootTimer: 120
                });
            } else if (chosenType === 'SYMBIOTE_BRUTE') {
                enemies.push({
                    type: 'SYMBIOTE_BRUTE',
                    x: enemyX,
                    y: platY - 64,
                    w: 54,
                    h: 64,
                    vx: -1.2,
                    hp: 3,
                    anim: 0,
                    minX: startX + 40,
                    maxX: startX + platW - 60
                });
            } else {
                enemies.push({
                    type: 'SECURITY_MECH',
                    x: enemyX,
                    y: platY - 60,
                    w: 48,
                    h: 60,
                    vx: -0.85,
                    hp: 2,
                    anim: 0,
                    shootTimer: 145,
                    minX: startX + 40,
                    maxX: startX + platW - 60
                });
            }
        }

        return startX + platW;
    }

    // =========================================================================
    // 7. OYUNCU AKSİYONLARI (ZIPLAMA VE AĞ ATMA ARTIK TAMAMEN AYRI!)
    // =========================================================================
    
    // Sadece Zıplama (Space / W / Yukarı Ok / Mobil Zıpla Butonu)
    function triggerJump() {
        if (gameState !== 'PLAYING') return;

        if (player.grounded) {
            player.vy = -13.2; // Dengeli zıplama yüksekliği
            player.grounded = false;
            player.crouching = false;
            player.flipAngle = 0.1;
            sfx.jump();
            spawnParticles(player.x + player.w / 2, player.y + player.h, ['#e2e8f0', '#94a3b8'], 8, 3);
        }
    }

    // Sadece Ağ Atma & Sallanma (Ekrana Dokunma / Sol Tık / Z / Shift / AĞ AT Butonu - 1sn Bekleme Süreli)
    function triggerWebSwing() {
        if (gameState !== 'PLAYING') return;

        if (player.webCooldown > 0) {
            const secLeft = (player.webCooldown / 60).toFixed(1);
            spawnFloatingText(player.x + 10, player.y - 18, `AĞ BEKLEME: ${secLeft}s`, "#94a3b8", 11);
            return;
        }

        if (!player.swinging) {
            player.swinging = true;
            player.crouching = false;
            player.grounded = false;
            player.webCooldown = WEB_COOLDOWN_MAX; // 1 saniye (60 kare) bekleme süresi başlar
            player.swingAnchor = {
                x: player.x + 195,
                y: Math.max(30, player.y - 205)
            };
            player.vy = -7.2;
            sfx.webSwing();
            spawnParticles(player.x + player.w, player.y + 15, ['#ffffff', '#e0f2fe'], 10, 4);
        }
    }

    function releaseSwing() {
        if (player.swinging) {
            player.swinging = false;
            player.swingAnchor = null;
            player.vy = Math.min(player.vy, -5.5);
        }
    }

    function shootWebBolt() {
        if (gameState !== 'PLAYING' || player.shootCooldown > 0) return;
        player.shootCooldown = 22;
        sfx.webShoot();
        projectiles.push({
            type: 'WEB_BOLT',
            owner: 'PLAYER',
            x: player.x + player.w + 4,
            y: player.y + (player.crouching ? 16 : 24),
            w: 24,
            h: 10,
            vx: 13.5,
            vy: 0,
            rotation: 0
        });
    }

    function throwBaklava() {
        if (gameState !== 'PLAYING' || player.throwCooldown > 0) return;
        if (player.baklavaCount <= 0) {
            spawnFloatingText(player.x, player.y - 20, "ENVANTERDE BAKLAVA YOK!", "#f87171", 12);
            return;
        }

        player.baklavaCount--;
        player.throwCooldown = 20;
        updateHUD();
        sfx.throwBaklava();

        projectiles.push({
            type: 'BAKLAVA_BOMB',
            owner: 'PLAYER',
            x: player.x + player.w + 6,
            y: player.y + (player.crouching ? 12 : 20),
            w: 36,
            h: 36,
            vx: 13.0,
            vy: -1.6,
            rotation: 0
        });

        spawnFloatingText(player.x + 10, player.y - 25, "SERCAN BAKLAVASI FIRLATILDI!", "#fbbf24", 12);
    }

    function damagePlayer() {
        if (player.invulnTimer > 0) return;
        player.hp--;
        player.invulnTimer = 95;
        combo = 1;
        screenShake = 14;
        sfx.playerHurt();
        spawnParticles(player.x + player.w / 2, player.y + player.h / 2, ['#ef4444', '#3b82f6', '#ffffff'], 20, 6);
        spawnFloatingText(player.x, player.y - 25, "-1 SERCAN CANI!", "#ef4444", 14);
        updateHUD();

        if (player.hp <= 0) {
            endGame();
        }
    }

    function updateHUD() {
        scoreDisplay.textContent = String(Math.floor(score)).padStart(6, '0');
        distDisplay.textContent = `${Math.floor(distanceMeters)}m`;
        baklavaCountBadge.textContent = `x${player.baklavaCount}`;
        touchBaklavaBadge.textContent = `x${player.baklavaCount}`;

        // 1 Saniyelik Ağ Bekleme Süresi Görsel Göstergesi
        const readyRatio = Math.max(0, 1 - player.webCooldown / WEB_COOLDOWN_MAX);
        webCooldownBar.style.width = `${readyRatio * 100}%`;
        if (player.webCooldown <= 0) {
            webCooldownBar.className = 'h-full bg-emerald-400 transition-all duration-75';
            webStatusText.textContent = 'HAZIR';
            webStatusText.className = 'text-[9px] font-bold text-emerald-400';
            mobileWebCdOverlay.style.height = '0%';
            pcWebKeyLabel.textContent = '🕸️ AĞ SALLAN (HAZIR)';
        } else {
            const sec = (player.webCooldown / 60).toFixed(1);
            webCooldownBar.className = 'h-full bg-amber-400 transition-all duration-75';
            webStatusText.textContent = `${sec}s`;
            webStatusText.className = 'text-[9px] font-bold text-amber-300';
            mobileWebCdOverlay.style.height = `${(1 - readyRatio) * 100}%`;
            pcWebKeyLabel.textContent = `⏳ AĞ (${sec}s)`;
        }

        let heartsStr = '';
        for (let i = 0; i < player.maxHp; i++) {
            heartsStr += i < player.hp ? '❤️' : '🖤';
        }
        healthHearts.textContent = heartsStr;

        if (combo > 1) {
            comboDisplay.classList.remove('hidden');
            comboDisplay.textContent = `x${combo} SERCAN KOMBOSU!`;
        } else {
            comboDisplay.classList.add('hidden');
        }
    }

    // =========================================================================
    // 8. FİZİK VE GÜNCELLEME DÖNGÜSÜ (60 FPS - Yavaşlatılmış Dengeli Akış)
    // =========================================================================
    function update() {
        if (gameState !== 'PLAYING') return;
        frameCount++;

        // Yavaş ve kontrollü hız artışı (4.2 başlangıç -> en fazla 7.6)
        const targetBaseSpeed = Math.min(7.6, 4.2 + distanceMeters * 0.0018);
        let speedModifier = 0;
        if (keys.right) speedModifier = 1.6;
        if (keys.left) speedModifier = -1.4;
        gameSpeed = Math.max(3.0, targetBaseSpeed + speedModifier);

        distanceMeters += gameSpeed * 0.04;
        score += gameSpeed * 0.12 * combo;

        if (comboTimer > 0) {
            comboTimer--;
            if (comboTimer === 0) combo = 1;
        }

        if (screenShake > 0) screenShake *= 0.85;
        if (player.invulnTimer > 0) player.invulnTimer--;
        if (player.webCooldown > 0) player.webCooldown--;
        if (player.shootCooldown > 0) player.shootCooldown--;
        if (player.throwCooldown > 0) player.throwCooldown--;

        // Arka Plan Bulutları & Gökdelenler
        clouds.forEach(c => {
            c.x -= c.speed + gameSpeed * 0.05;
            if (c.x + c.w < -50) c.x = width + 60;
        });
        farBuildings.forEach(b => {
            b.x -= gameSpeed * 0.18;
            if (b.x + b.w < -40) {
                const maxX = Math.max(...farBuildings.map(fb => fb.x + fb.w));
                b.x = maxX + 12;
            }
        });
        midBuildings.forEach(b => {
            b.x -= gameSpeed * 0.42;
            if (b.x + b.w < -60) {
                const maxX = Math.max(...midBuildings.map(mb => mb.x + mb.w));
                b.x = maxX + 35;
            }
        });

        // Oyuncu Eğilme Durumu
        player.crouching = keys.down && player.grounded && !player.swinging;
        const activeHeight = player.crouching ? 32 : 58;

        // Oyuncu Yerçekimi & Ağ Sallanma Fiziği
        if (player.swinging && player.swingAnchor) {
            player.swingAnchor.x -= gameSpeed * 0.72;
            player.vy += 0.18;
            if (player.vy > 2.8) player.vy = 2.8;
            player.y += player.vy;
            player.flipAngle = 0;

            if (player.swingAnchor.x < player.x - 40 || player.y < 60) {
                releaseSwing();
            }
        } else {
            player.vy += 0.54; // Daha akıcı yerçekimi
            player.y += player.vy;
            if (!player.grounded && player.flipAngle > 0) {
                player.flipAngle += 0.2;
                if (player.flipAngle >= Math.PI * 2) player.flipAngle = 0;
            }
        }

        // Çatı (Platform) Çarpışma Kontrolü
        const prevBottom = player.y - player.vy + activeHeight;
        player.grounded = false;

        platforms.forEach(plat => {
            plat.x -= gameSpeed;
            const currBottom = player.y + activeHeight;
            if (
                player.x + player.w - 10 > plat.x &&
                player.x + 10 < plat.x + plat.w &&
                player.vy >= 0 &&
                prevBottom <= plat.y + 16 &&
                currBottom >= plat.y
            ) {
                player.y = plat.y - activeHeight;
                player.vy = 0;
                player.grounded = true;
                player.swinging = false;
                player.swingAnchor = null;
                player.flipAngle = 0;
            }
        });

        if (player.crouching && frameCount % 4 === 0) {
            particles.push({
                x: player.x + 6,
                y: player.y + activeHeight - 2,
                vx: -2 - Math.random() * 2,
                vy: -Math.random() * 1.5,
                size: 3,
                color: '#cbd5e1',
                life: 16,
                maxLife: 16
            });
        }

        // Yeni Çatılar Üret & Eskileri Temizle
        platforms = platforms.filter(p => p.x + p.w > -200);
        const rightmostPlat = platforms[platforms.length - 1];
        if (rightmostPlat && rightmostPlat.x + rightmostPlat.w < width + 600) {
            generateNextRooftop(rightmostPlat.x + rightmostPlat.w);
        }

        // Çatıdan Aşağı Düşme Kontrolü
        if (player.y > height + 40) {
            damagePlayer();
            if (player.hp > 0) {
                const safePlat = platforms.find(p => p.x + p.w > player.x + 50) || platforms[0];
                if (safePlat) {
                    player.x = Math.max(120, safePlat.x + 40);
                    player.y = safePlat.y - 140;
                    player.vy = 0;
                    spawnFloatingText(player.x, player.y, "AĞ İLE KURTULDU!", "#38bdf8", 13);
                }
            }
        }

        // Toplanabilir Antep Baklavaları Güncelleme
        baklavas.forEach(b => {
            b.x -= gameSpeed;
            b.bobOffset += 0.08;
            if (!b.collected) {
                const hit =
                    player.x < b.x + b.w &&
                    player.x + player.w > b.x &&
                    player.y < b.y + b.h &&
                    player.y + activeHeight > b.y;

                if (hit) {
                    b.collected = true;
                    player.baklavaCount++;
                    score += 100 * combo;
                    combo = Math.min(5, combo + 1);
                    comboTimer = 240;
                    sfx.pickupBaklava();
                    spawnParticles(b.x + 22, b.y + 22, ['#fbbf24', '#84cc16', '#fef08a'], 16, 4.5);
                    spawnFloatingText(b.x - 20, b.y - 10, "+1 SERCAN BAKLAVASI!", "#a3e635", 13);
                    updateHUD();
                }
            }
        });
        baklavas = baklavas.filter(b => !b.collected && b.x + b.w > -100);

        // Engeller Güncelleme & Çarpışma
        obstacles.forEach(obs => {
            obs.x -= gameSpeed;
            obs.anim += 0.15;

            const pTop = player.y + 4;
            const pBottom = player.y + activeHeight - 2;
            const pLeft = player.x + 8;
            const pRight = player.x + player.w - 8;

            if (
                pRight > obs.x + 4 &&
                pLeft < obs.x + obs.w - 4 &&
                pBottom > obs.y + 4 &&
                pTop < obs.y + obs.h - 4
            ) {
                damagePlayer();
            }
        });
        obstacles = obstacles.filter(o => o.x + o.w > -120);

        // Düşmanlar Güncelleme
        enemies.forEach(en => {
            en.x -= gameSpeed;
            en.anim += 0.12;

            if (en.type === 'GOBLIN_GLIDER') {
                en.x += en.vx;
                en.y = en.baseY + Math.sin(en.anim * 0.8) * 16;
                en.shootTimer--;
                if (en.shootTimer <= 0 && en.x < width - 40 && en.x > player.x) {
                    en.shootTimer = 155;
                    projectiles.push({
                        type: 'PUMPKIN_BOMB',
                        owner: 'ENEMY',
                        x: en.x,
                        y: en.y + 30,
                        w: 22,
                        h: 22,
                        vx: -5.2,
                        vy: 1.2,
                        rotation: 0
                    });
                }
            } else if (en.type === 'SYMBIOTE_BRUTE') {
                en.minX -= gameSpeed;
                en.maxX -= gameSpeed;
                en.x += en.vx;
                if (en.x < en.minX || en.x + en.w > en.maxX) en.vx *= -1;
            } else if (en.type === 'SECURITY_MECH') {
                en.minX -= gameSpeed;
                en.maxX -= gameSpeed;
                en.x += en.vx;
                if (en.x < en.minX || en.x + en.w > en.maxX) en.vx *= -1;
                en.shootTimer--;
                if (en.shootTimer <= 0 && en.x < width - 30 && en.x > player.x + 80) {
                    en.shootTimer = 165;
                    projectiles.push({
                        type: 'LASER_BOLT',
                        owner: 'ENEMY',
                        x: en.x - 10,
                        y: en.y + 22,
                        w: 24,
                        h: 8,
                        vx: -6.8,
                        vy: 0,
                        rotation: 0
                    });
                }
            }

            // Oyuncu ile Düşman Teması
            const pTop = player.y + 4;
            const pBottom = player.y + activeHeight;
            if (
                player.x + player.w - 8 > en.x + 6 &&
                player.x + 8 < en.x + en.w - 6 &&
                pBottom > en.y + 6 &&
                pTop < en.y + en.h - 4
            ) {
                if (player.vy > 1.8 && pBottom - player.vy <= en.y + 22) {
                    en.hp -= 2;
                    player.vy = -11;
                    sfx.enemyHit();
                    spawnParticles(en.x + en.w / 2, en.y, ['#ffffff', '#38bdf8'], 12, 4);
                    if (en.hp <= 0) {
                        score += 150 * combo;
                        spawnFloatingText(en.x, en.y - 15, "+150 SERCAN DARBESİ!", "#38bdf8", 13);
                    }
                } else {
                    damagePlayer();
                }
            }
        });

        // Mermiler
        projectiles.forEach(proj => {
            proj.x += proj.vx;
            proj.y += proj.vy;
            if (proj.type === 'BAKLAVA_BOMB') {
                proj.vy += 0.12;
                proj.rotation += 0.25;
                if (frameCount % 2 === 0) {
                    particles.push({
                        x: proj.x + 16,
                        y: proj.y + 16,
                        vx: -1,
                        vy: (Math.random() - 0.5) * 1.5,
                        size: 3.5,
                        color: Math.random() > 0.4 ? '#84cc16' : '#fbbf24',
                        life: 16,
                        maxLife: 16
                    });
                }
            } else if (proj.type === 'PUMPKIN_BOMB') {
                proj.rotation -= 0.15;
            }

            if (proj.owner === 'PLAYER') {
                enemies.forEach(en => {
                    if (
                        en.hp > 0 &&
                        proj.x < en.x + en.w &&
                        proj.x + proj.w > en.x &&
                        proj.y < en.y + en.h &&
                        proj.y + proj.h > en.y
                    ) {
                        proj.dead = true;
                        if (proj.type === 'BAKLAVA_BOMB') {
                            en.hp = 0;
                            baklavaKills++;
                            score += 250 * combo;
                            combo = Math.min(5, combo + 1);
                            comboTimer = 260;
                            screenShake = 12;
                            sfx.baklavaHit();
                            spawnParticles(
                                en.x + en.w / 2,
                                en.y + en.h / 2,
                                ['#84cc16', '#a3e635', '#fbbf24', '#d97706', '#ffffff'],
                                28,
                                7
                            );
                            spawnFloatingText(en.x - 20, en.y - 20, "+250 SERCAN BAKLAVA BİTİRİŞİ!", "#a3e635", 14);
                        } else {
                            en.hp -= 1;
                            sfx.enemyHit();
                            spawnParticles(proj.x, proj.y, ['#ffffff', '#e0f2fe'], 10, 4);
                            if (en.hp <= 0) {
                                score += 120 * combo;
                                spawnFloatingText(en.x, en.y - 15, "+120 SERCAN SKORU!", "#38bdf8", 12);
                            }
                        }
                    }
                });
            } else if (proj.owner === 'ENEMY') {
                if (
                    proj.x < player.x + player.w - 8 &&
                    proj.x + proj.w > player.x + 8 &&
                    proj.y < player.y + activeHeight &&
                    proj.y + proj.h > player.y + 4
                ) {
                    proj.dead = true;
                    damagePlayer();
                }
            }
        });

        enemies = enemies.filter(en => en.hp > 0 && en.x + en.w > -120);
        projectiles = projectiles.filter(p => !p.dead && p.x > -100 && p.x < width + 150 && p.y < height + 100);

        particles.forEach(pt => {
            pt.x += pt.vx;
            pt.y += pt.vy;
            pt.vy += 0.15;
            pt.life--;
        });
        particles = particles.filter(pt => pt.life > 0);

        floatingTexts.forEach(ft => {
            ft.y += ft.vy;
            ft.life--;
        });
        floatingTexts = floatingTexts.filter(ft => ft.life > 0);

        if (frameCount % 2 === 0) updateHUD();
    }

    // =========================================================================
    // 9. YÜKSEK KALİTELİ 2D ÇİZİM MOTORU
    // =========================================================================
    function drawBackground() {
        const skyGrad = ctx.createLinearGradient(0, 0, 0, height);
        skyGrad.addColorStop(0, '#3b82f6');
        skyGrad.addColorStop(0.55, '#60a5fa');
        skyGrad.addColorStop(1, '#bae6fd');
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, width, height);

        const sunX = width * 0.82;
        const sunY = height * 0.18;
        const sunGlow = ctx.createRadialGradient(sunX, sunY, 10, sunX, sunY, 140);
        sunGlow.addColorStop(0, 'rgba(254, 249, 195, 0.95)');
        sunGlow.addColorStop(0.4, 'rgba(253, 224, 71, 0.35)');
        sunGlow.addColorStop(1, 'rgba(253, 224, 71, 0)');
        ctx.fillStyle = sunGlow;
        ctx.fillRect(0, 0, width, height);

        ctx.fillStyle = 'rgba(255, 255, 255, 0.82)';
        clouds.forEach(c => {
            ctx.fillRect(c.x, c.y, c.w, 16);
            ctx.fillRect(c.x + 14, c.y - 10, c.w - 28, 12);
        });

        farBuildings.forEach(b => {
            const by = height - b.h;
            ctx.fillStyle = b.color;
            ctx.fillRect(b.x, by, b.w, b.h);
            ctx.fillStyle = 'rgba(255, 255, 255, 0.15)';
            ctx.fillRect(b.x, by, 6, b.h);
            if (b.hasAntenna) {
                ctx.fillStyle = '#1e3a8a';
                ctx.fillRect(b.x + b.w * 0.5 - 2, by - 32, 4, 32);
                ctx.fillStyle = '#ef4444';
                ctx.fillRect(b.x + b.w * 0.5 - 3, by - 36, 6, 6);
            }
        });

        midBuildings.forEach(b => {
            const by = height - b.h;
            ctx.fillStyle = textures.buildingFacade || '#1e293b';
            ctx.fillRect(b.x, by, b.w, b.h);

            ctx.strokeStyle = '#0f172a';
            ctx.lineWidth = 3;
            ctx.strokeRect(b.x, by, b.w, b.h);

            const signW = b.w - 16;
            const signH = 24;
            const signX = b.x + 8;
            const signY = by + 16;
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(signX, signY, signW, signH);
            ctx.strokeStyle = b.signColor;
            ctx.lineWidth = 2;
            ctx.strokeRect(signX, signY, signW, signH);

            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 10px "Chakra Petch", sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(b.sign, signX + signW / 2, signY + 16);
        });
    }

    function drawPlatforms() {
        platforms.forEach(plat => {
            ctx.fillStyle = textures.rooftop || '#334155';
            ctx.fillRect(plat.x, plat.y, plat.w, plat.h);

            ctx.fillStyle = '#1e293b';
            ctx.fillRect(plat.x, plat.y + 18, plat.w, plat.h - 18);
            for (let wx = plat.x + 24; wx < plat.x + plat.w - 30; wx += 48) {
                for (let wy = plat.y + 34; wy < height - 10; wy += 38) {
                    ctx.fillStyle = (Math.floor(wx + wy) % 3 === 0) ? '#fde047' : '#0f172a';
                    ctx.fillRect(wx, wy, 22, 24);
                    ctx.strokeStyle = '#475569';
                    ctx.lineWidth = 1.5;
                    ctx.strokeRect(wx, wy, 22, 24);
                }
            }

            ctx.fillStyle = '#94a3b8';
            ctx.fillRect(plat.x, plat.y, plat.w, 16);
            ctx.fillStyle = '#e2e8f0';
            ctx.fillRect(plat.x, plat.y, plat.w, 4);
            ctx.fillStyle = '#475569';
            ctx.fillRect(plat.x, plat.y + 14, plat.w, 4);

            if (plat.isHelipad) {
                const cx = plat.x + 280;
                const cy = plat.y + 8;
                ctx.strokeStyle = '#1e293b';
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.ellipse(cx, cy, 130, 6, 0, 0, Math.PI * 2);
                ctx.stroke();

                ctx.fillStyle = '#dc2626';
                ctx.font = 'bold 11px "Press Start 2P", monospace';
                ctx.textAlign = 'left';
                ctx.fillText("★ SERCAN HELIPAD ★", plat.x + 40, plat.y + 34);
            } else {
                ctx.fillStyle = '#fbbf24';
                ctx.font = 'bold 11px "Chakra Petch", sans-serif';
                ctx.textAlign = 'left';
                ctx.fillText(`🏢 ${plat.label}`, plat.x + 14, plat.y + 32);
            }
        });
    }

    function drawObstacles() {
        obstacles.forEach(obs => {
            if (obs.type === 'LASER_GATE') {
                ctx.fillStyle = '#1e293b';
                ctx.fillRect(obs.x - 4, obs.y - 14, obs.w + 8, 18);
                ctx.fillStyle = '#ef4444';
                ctx.fillRect(obs.x + 6, obs.y - 10, obs.w - 12, 8);

                const pulse = Math.sin(obs.anim * 2) * 0.25 + 0.75;
                ctx.fillStyle = `rgba(56, 189, 248, ${0.35 * pulse})`;
                ctx.fillRect(obs.x, obs.y, obs.w, obs.h);

                ctx.strokeStyle = '#e0f2fe';
                ctx.lineWidth = 2.5;
                ctx.beginPath();
                ctx.moveTo(obs.x + 4, obs.y + 6);
                for (let ly = obs.y + 12; ly < obs.y + obs.h; ly += 10) {
                    const lx = obs.x + (Math.random() * obs.w);
                    ctx.lineTo(lx, ly);
                }
                ctx.stroke();

                ctx.fillStyle = '#fde047';
                ctx.font = 'bold 9px "Chakra Petch", sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText("EĞİL!", obs.x + obs.w / 2, obs.y - 18);

            } else if (obs.type === 'AC_SPIKES') {
                ctx.fillStyle = '#475569';
                ctx.fillRect(obs.x, obs.y + 12, obs.w, obs.h - 12);
                ctx.strokeStyle = '#0f172a';
                ctx.lineWidth = 2;
                ctx.strokeRect(obs.x, obs.y + 12, obs.w, obs.h - 12);

                ctx.fillStyle = '#1e293b';
                ctx.beginPath();
                ctx.arc(obs.x + 18, obs.y + 28, 10, 0, Math.PI * 2);
                ctx.fill();

                for (let sx = obs.x + 4; sx < obs.x + obs.w - 6; sx += 12) {
                    ctx.fillStyle = '#dc2626';
                    ctx.beginPath();
                    ctx.moveTo(sx, obs.y + 12);
                    ctx.lineTo(sx + 5, obs.y);
                    ctx.lineTo(sx + 10, obs.y + 12);
                    ctx.closePath();
                    ctx.fill();
                }
            }
        });
    }

    function drawBaklavas() {
        baklavas.forEach(b => {
            const floatY = b.y + Math.sin(b.bobOffset) * 6;
            const glow = ctx.createRadialGradient(b.x + 22, floatY + 22, 4, b.x + 22, floatY + 22, 34);
            glow.addColorStop(0, 'rgba(253, 224, 71, 0.7)');
            glow.addColorStop(1, 'rgba(253, 224, 71, 0)');
            ctx.fillStyle = glow;
            ctx.beginPath();
            ctx.arc(b.x + 22, floatY + 22, 34, 0, Math.PI * 2);
            ctx.fill();

            if (textures.baklavaCanvas) {
                ctx.drawImage(textures.baklavaCanvas, b.x, floatY, b.w, b.h);
            }
        });
    }

    function drawEnemies() {
        enemies.forEach(en => {
            ctx.save();
            ctx.fillStyle = 'rgba(0,0,0,0.35)';
            ctx.beginPath();
            ctx.ellipse(en.x + en.w / 2, en.y + en.h, en.w * 0.45, 5, 0, 0, Math.PI * 2);
            ctx.fill();

            if (en.type === 'GOBLIN_GLIDER') {
                const gx = en.x;
                const gy = en.y;
                ctx.fillStyle = '#4c1d95';
                ctx.beginPath();
                ctx.moveTo(gx - 6, gy + 44);
                ctx.lineTo(gx + 26, gy + 36);
                ctx.lineTo(gx + 58, gy + 44);
                ctx.lineTo(gx + 44, gy + 52);
                ctx.lineTo(gx + 8, gy + 52);
                ctx.closePath();
                ctx.fill();
                ctx.strokeStyle = '#a855f7';
                ctx.lineWidth = 2;
                ctx.stroke();

                ctx.fillStyle = frameCount % 4 < 2 ? '#f97316' : '#fde047';
                ctx.beginPath();
                ctx.arc(gx + 54, gy + 48, 6 + Math.random() * 4, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#15803d';
                ctx.fillRect(gx + 16, gy + 16, 20, 22);
                ctx.fillStyle = '#6b21a8';
                ctx.fillRect(gx + 18, gy + 18, 16, 14);

                ctx.fillStyle = '#22c55e';
                ctx.fillRect(gx + 16, gy + 4, 18, 14);
                ctx.fillStyle = '#7e22ce';
                ctx.beginPath();
                ctx.moveTo(gx + 15, gy + 6);
                ctx.lineTo(gx + 38, gy - 4);
                ctx.lineTo(gx + 34, gy + 9);
                ctx.closePath();
                ctx.fill();

                ctx.fillStyle = '#fef08a';
                ctx.fillRect(gx + 18, gy + 8, 5, 4);

            } else if (en.type === 'SYMBIOTE_BRUTE') {
                const sx = en.x;
                const sy = en.y;
                const walkBob = Math.sin(en.anim * 1.5) * 3;

                ctx.fillStyle = '#09090b';
                ctx.beginPath();
                ctx.roundRect(sx + 6, sy + 10 + walkBob, 42, 38, 10);
                ctx.fill();
                ctx.strokeStyle = '#3f3f46';
                ctx.lineWidth = 2;
                ctx.stroke();

                ctx.fillStyle = '#f8fafc';
                ctx.beginPath();
                ctx.moveTo(sx + 22, sy + 20 + walkBob);
                ctx.lineTo(sx + 32, sy + 20 + walkBob);
                ctx.lineTo(sx + 27, sy + 34 + walkBob);
                ctx.closePath();
                ctx.fill();

                ctx.fillStyle = '#18181b';
                ctx.fillRect(sx - 2, sy + 16 - walkBob, 12, 28);
                ctx.fillRect(sx + 44, sy + 16 + walkBob, 12, 28);

                ctx.fillStyle = '#ffffff';
                ctx.beginPath();
                ctx.moveTo(sx + 10, sy + 12 + walkBob);
                ctx.lineTo(sx + 20, sy + 18 + walkBob);
                ctx.lineTo(sx + 12, sy + 20 + walkBob);
                ctx.closePath();
                ctx.fill();

                ctx.fillStyle = '#ef4444';
                ctx.fillRect(sx + 10, sy + 24 + walkBob, 16, 6);
                ctx.fillStyle = '#ffffff';
                for (let tx = sx + 11; tx < sx + 25; tx += 4) {
                    ctx.fillRect(tx, sy + 24 + walkBob, 2, 3);
                }

                ctx.fillStyle = '#09090b';
                ctx.fillRect(sx + 10, sy + 46, 12, 18);
                ctx.fillRect(sx + 32, sy + 46, 12, 18);

            } else if (en.type === 'SECURITY_MECH') {
                const mx = en.x;
                const my = en.y;
                const step = Math.sin(en.anim * 1.4) * 3;

                ctx.fillStyle = '#475569';
                ctx.fillRect(mx + 8, my + 12 + step, 32, 30);
                ctx.fillStyle = '#b91c1c';
                ctx.fillRect(mx + 6, my + 10 + step, 36, 10);

                ctx.fillStyle = '#0f172a';
                ctx.fillRect(mx + 10, my + 2, 26, 12);
                ctx.fillStyle = '#ef4444';
                ctx.fillRect(mx + 11, my + 5, 16, 4);

                ctx.fillStyle = '#1e293b';
                ctx.fillRect(mx - 6, my + 20 + step, 18, 9);
                ctx.fillStyle = '#38bdf8';
                ctx.fillRect(mx - 8, my + 22 + step, 4, 5);

                ctx.fillStyle = '#334155';
                ctx.fillRect(mx + 12, my + 42, 9, 18);
                ctx.fillRect(mx + 27, my + 42, 9, 18);
            }
            ctx.restore();
        });
    }

    function drawPlayer() {
        if (player.invulnTimer > 0 && Math.floor(player.invulnTimer / 4) % 2 === 0) return;

        if (player.swinging && player.swingAnchor) {
            ctx.save();
            ctx.strokeStyle = '#ffffff';
            ctx.lineWidth = 3.5;
            ctx.beginPath();
            ctx.moveTo(player.x + player.w - 6, player.y + 14);
            ctx.lineTo(player.swingAnchor.x, player.swingAnchor.y);
            ctx.stroke();

            ctx.fillStyle = '#e0f2fe';
            ctx.beginPath();
            ctx.arc(player.swingAnchor.x, player.swingAnchor.y, 6, 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();
        }

        ctx.save();
        const activeH = player.crouching ? 32 : 58;
        const cx = player.x + player.w / 2;
        const cy = player.y + activeH / 2;

        ctx.translate(cx, cy);
        if (!player.grounded && player.flipAngle > 0) {
            ctx.rotate(player.flipAngle);
        } else if (player.swinging) {
            ctx.rotate(-0.28);
        }

        const runCycle = player.grounded ? Math.sin(frameCount * 0.28) : 0;

        if (player.grounded) {
            ctx.fillStyle = 'rgba(0,0,0,0.4)';
            ctx.beginPath();
            ctx.ellipse(0, activeH / 2, 20, 5, 0, 0, Math.PI * 2);
            ctx.fill();
        }

        if (player.crouching) {
            ctx.fillStyle = '#1d4ed8';
            ctx.fillRect(-18, 2, 36, 12);
            ctx.fillStyle = '#dc2626';
            ctx.fillRect(-14, -12, 28, 16);
            ctx.fillStyle = '#dc2626';
            ctx.fillRect(-2, -16, 20, 16);
            ctx.strokeStyle = '#09090b';
            ctx.lineWidth = 2;
            ctx.strokeRect(-14, -14, 32, 28);

            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.moveTo(6, -12);
            ctx.lineTo(16, -10);
            ctx.lineTo(14, -4);
            ctx.lineTo(6, -6);
            ctx.closePath();
            ctx.fill();
            ctx.strokeStyle = '#000000';
            ctx.lineWidth = 1.5;
            ctx.stroke();
        } else {
            ctx.fillStyle = '#b91c1c';
            ctx.fillRect(-16 - runCycle * 4, -8, 8, 16);

            ctx.fillStyle = '#1d4ed8';
            ctx.fillRect(-12 + runCycle * 5, 10, 10, 10);
            ctx.fillRect(2 - runCycle * 5, 10, 10, 10);
            ctx.fillStyle = '#dc2626';
            ctx.fillRect(-13 + runCycle * 5, 20, 11, 9);
            ctx.fillRect(2 - runCycle * 5, 20, 11, 9);

            ctx.fillStyle = '#1d4ed8';
            ctx.fillRect(-13, -8, 26, 18);
            ctx.fillStyle = '#dc2626';
            ctx.fillRect(-8, -8, 16, 18);

            ctx.fillStyle = '#09090b';
            ctx.fillRect(-3, -3, 6, 7);
            ctx.fillRect(-6, -1, 12, 2);

            ctx.fillStyle = '#dc2626';
            ctx.beginPath();
            ctx.roundRect(-12, -28, 24, 21, 7);
            ctx.fill();

            ctx.strokeStyle = '#09090b';
            ctx.lineWidth = 2.2;
            ctx.beginPath();
            ctx.roundRect(-12, -28, 24, 21, 7);
            ctx.stroke();

            ctx.strokeStyle = 'rgba(0,0,0,0.35)';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.moveTo(0, -28); ctx.lineTo(0, -7);
            ctx.moveTo(-12, -18); ctx.lineTo(12, -18);
            ctx.stroke();

            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.moveTo(-8, -22);
            ctx.lineTo(-1, -18);
            ctx.lineTo(-3, -13);
            ctx.lineTo(-9, -15);
            ctx.closePath();
            ctx.fill();
            ctx.strokeStyle = '#000000';
            ctx.lineWidth = 1.6;
            ctx.stroke();

            ctx.beginPath();
            ctx.moveTo(10, -22);
            ctx.lineTo(2, -18);
            ctx.lineTo(4, -13);
            ctx.lineTo(10, -15);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = '#dc2626';
            if (player.swinging || player.shootCooldown > 8 || player.throwCooldown > 8) {
                ctx.fillRect(10, -12, 16, 8);
            } else {
                ctx.fillRect(10 + runCycle * 4, -6, 8, 16);
            }
        }

        ctx.restore();
    }

    function drawProjectiles() {
        projectiles.forEach(proj => {
            ctx.save();
            if (proj.type === 'BAKLAVA_BOMB') {
                ctx.translate(proj.x + proj.w / 2, proj.y + proj.h / 2);
                ctx.rotate(proj.rotation);
                if (textures.baklavaCanvas) {
                    ctx.drawImage(textures.baklavaCanvas, -proj.w / 2, -proj.h / 2, proj.w, proj.h);
                }
            } else if (proj.type === 'WEB_BOLT') {
                ctx.fillStyle = '#ffffff';
                ctx.beginPath();
                ctx.ellipse(proj.x + 12, proj.y + 5, 13, 6, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.strokeStyle = '#38bdf8';
                ctx.lineWidth = 2;
                ctx.stroke();
            } else if (proj.type === 'PUMPKIN_BOMB') {
                ctx.translate(proj.x + 11, proj.y + 11);
                ctx.rotate(proj.rotation);
                ctx.fillStyle = '#f97316';
                ctx.beginPath();
                ctx.arc(0, 0, 11, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = '#fef08a';
                ctx.fillRect(-5, -3, 3, 3);
                ctx.fillRect(2, -3, 3, 3);
            } else if (proj.type === 'LASER_BOLT') {
                ctx.fillStyle = '#ef4444';
                ctx.fillRect(proj.x, proj.y, proj.w, proj.h);
                ctx.fillStyle = '#fecaca';
                ctx.fillRect(proj.x + 2, proj.y + 2, proj.w - 4, proj.h - 4);
            }
            ctx.restore();
        });
    }

    function drawParticlesAndTexts() {
        particles.forEach(pt => {
            ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
            ctx.fillStyle = pt.color;
            ctx.fillRect(pt.x, pt.y, pt.size, pt.size);
        });
        ctx.globalAlpha = 1;

        floatingTexts.forEach(ft => {
            ctx.save();
            ctx.globalAlpha = Math.min(1, ft.life / 20);
            ctx.font = `bold ${ft.size}px "Chakra Petch", sans-serif`;
            ctx.textAlign = 'center';
            ctx.fillStyle = '#000000';
            ctx.fillText(ft.text, ft.x + 2, ft.y + 2);
            ctx.fillStyle = ft.color;
            ctx.fillText(ft.text, ft.x, ft.y);
            ctx.restore();
        });
    }

    function draw() {
        ctx.save();
        if (screenShake > 0.5) {
            const sx = (Math.random() - 0.5) * screenShake;
            const sy = (Math.random() - 0.5) * screenShake;
            ctx.translate(sx, sy);
        }

        drawBackground();
        drawPlatforms();
        drawObstacles();
        drawBaklavas();
        drawEnemies();
        drawPlayer();
        drawProjectiles();
        drawParticlesAndTexts();

        if (gameState === 'PLAYING' && platformMode === 'MOBILE') {
            ctx.fillStyle = 'rgba(255, 255, 255, 0.55)';
            ctx.font = 'bold 11px "Chakra Petch", sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('SERCAN-MAN UNLIMITED 2D • SERCAN TARAFINDAN YAPILDI', width / 2, height - 10);
        }

        ctx.restore();
    }

    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    // =========================================================================
    // 10. OYUN AKIŞI & KONTROL BAĞLANTILARI (PC TUŞ IŞIKLANDIRMA + MOBİL DOKUNMA)
    // =========================================================================
    function setKeycapHighlight(id, active) {
        const el = document.getElementById(id);
        if (!el) return;
        if (active) el.classList.add('active-key');
        else el.classList.remove('active-key');
    }

    function startGame() {
        sfx.init();
        sfx.startMusic();
        score = 0;
        distanceMeters = 0;
        baklavaKills = 0;
        combo = 1;
        comboTimer = 0;

        player.reset();
        initWorld();

        gameState = 'PLAYING';
        startScreen.classList.add('hidden');
        gameOverScreen.classList.add('hidden');
        pauseScreen.classList.add('hidden');
        hudLayer.classList.remove('hidden');
        applyControlVisibility();
        updateHUD();
    }

    function togglePause() {
        if (gameState === 'PLAYING') {
            gameState = 'PAUSED';
            pauseScreen.classList.remove('hidden');
        } else if (gameState === 'PAUSED') {
            gameState = 'PLAYING';
            pauseScreen.classList.add('hidden');
        }
    }

    function endGame() {
        gameState = 'GAMEOVER';
        sfx.stopMusic();
        const finalInt = Math.floor(score);
        if (finalInt > bestScore) {
            bestScore = finalInt;
            localStorage.setItem('sercanManBestScore', String(bestScore));
        }

        document.getElementById('finalScore').textContent = finalInt;
        document.getElementById('bestScore').textContent = bestScore;
        document.getElementById('baklavaKills').textContent = baklavaKills;

        touchControls.classList.add('hidden');
        pcKeyHud.classList.add('hidden');
        gameOverScreen.classList.remove('hidden');
    }

    function handleResize() {
        width = window.innerWidth;
        height = window.innerHeight;
        canvas.width = width;
        canvas.height = height;
        if (gameState === 'START') {
            initBackground();
            initWorld();
            player.reset();
        }
    }
    window.addEventListener('resize', handleResize);

    // Platform Seçim Butonları
    document.getElementById('selectMobileBtn').addEventListener('click', () => setPlatformMode('MOBILE'));
    document.getElementById('selectPcBtn').addEventListener('click', () => setPlatformMode('PC'));
    document.getElementById('pauseMobileBtn').addEventListener('click', () => setPlatformMode('MOBILE'));
    document.getElementById('pausePcBtn').addEventListener('click', () => setPlatformMode('PC'));

    // Klavye Kontrolleri (Zıplama ve Ağ Atma Tamamen Ayrı + Canlı PC Tuş Göstergesi)
    window.addEventListener('keydown', (e) => {
        if (['Space', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.code)) {
            e.preventDefault();
        }

        if (gameState === 'START' && (e.code === 'Space' || e.code === 'Enter')) {
            startGame();
            return;
        }
        if (gameState === 'GAMEOVER' && (e.code === 'Space' || e.code === 'Enter')) {
            startGame();
            return;
        }
        if (e.code === 'Escape' || e.code === 'KeyP') {
            if (gameState === 'PLAYING' || gameState === 'PAUSED') togglePause();
            return;
        }

        if (gameState !== 'PLAYING') return;

        if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = true;
        if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = true;
        
        // Eğilme: C, S veya Aşağı Ok
        if (e.code === 'ArrowDown' || e.code === 'KeyS' || e.code === 'KeyC') {
            keys.down = true;
            setKeycapHighlight('keycapCrouch', true);
        }

        // Sadece Zıplama: Space, W veya Yukarı Ok
        if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') {
            setKeycapHighlight('keycapJump', true);
            if (!keys.up) {
                keys.up = true;
                triggerJump();
            }
        }

        // Ağ At & Sallan (1sn bekleme): Z veya Shift
        if (e.code === 'KeyZ' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
            setKeycapHighlight('keycapWebSwing', true);
            triggerWebSwing();
        }

        // Baklava Fırlat: F veya E
        if (e.code === 'KeyF' || e.code === 'KeyE') {
            setKeycapHighlight('keycapBaklava', true);
            throwBaklava();
        }

        // Ağ Mermisi Sık: X veya Q
        if (e.code === 'KeyX' || e.code === 'KeyQ') {
            setKeycapHighlight('keycapWebShot', true);
            shootWebBolt();
        }
    });

    window.addEventListener('keyup', (e) => {
        if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
        if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
        
        if (e.code === 'ArrowDown' || e.code === 'KeyS' || e.code === 'KeyC') {
            keys.down = false;
            setKeycapHighlight('keycapCrouch', false);
        }
        if (e.code === 'ArrowUp' || e.code === 'KeyW' || e.code === 'Space') {
            keys.up = false;
            setKeycapHighlight('keycapJump', false);
        }
        if (e.code === 'KeyZ' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') {
            setKeycapHighlight('keycapWebSwing', false);
            releaseSwing();
        }
        if (e.code === 'KeyF' || e.code === 'KeyE') {
            setKeycapHighlight('keycapBaklava', false);
        }
        if (e.code === 'KeyX' || e.code === 'KeyQ') {
            setKeycapHighlight('keycapWebShot', false);
        }
    });

    // Ekrana Dokununca veya Sol Tıklayınca Sadece Ağ At & Sallan (1sn Beklemeli)
    canvas.addEventListener('mousedown', (e) => {
        if (gameState === 'PLAYING' && e.button === 0) {
            setKeycapHighlight('keycapWebSwing', true);
            triggerWebSwing();
        }
    });
    window.addEventListener('mouseup', (e) => {
        if (e.button === 0) {
            setKeycapHighlight('keycapWebSwing', false);
            releaseSwing();
        }
    });
    canvas.addEventListener('touchstart', (e) => {
        if (gameState === 'PLAYING') {
            e.preventDefault();
            triggerWebSwing();
        }
    }, { passive: false });
    canvas.addEventListener('touchend', () => {
        releaseSwing();
    });

    // UI Buton Olayları
    document.getElementById('startBtn').addEventListener('click', startGame);
    document.getElementById('restartBtn').addEventListener('click', startGame);
    document.getElementById('resumeBtn').addEventListener('click', togglePause);
    document.getElementById('restartFromPauseBtn').addEventListener('click', startGame);
    document.getElementById('pauseBtn').addEventListener('click', togglePause);

    document.getElementById('muteBtn').addEventListener('click', (e) => {
        sfx.init();
        sfx.muted = !sfx.muted;
        e.currentTarget.textContent = sfx.muted ? '🔇' : '🔊';
    });

    // Mobil Dokunmatik Buton Bağlantıları
    function bindHoldButton(btnId, onDown, onUp) {
        const btn = document.getElementById(btnId);
        const start = (e) => {
            e.preventDefault();
            e.stopPropagation();
            btn.classList.add('pressed');
            onDown();
        };
        const end = (e) => {
            e.preventDefault();
            e.stopPropagation();
            btn.classList.remove('pressed');
            if (onUp) onUp();
        };
        btn.addEventListener('touchstart', start, { passive: false });
        btn.addEventListener('touchend', end, { passive: false });
        btn.addEventListener('touchcancel', end, { passive: false });
        btn.addEventListener('mousedown', start);
        btn.addEventListener('mouseup', end);
        btn.addEventListener('mouseleave', end);
    }

    // Mobil Zıpla Butonu -> Sadece Zıplar
    bindHoldButton('btnJump', () => {
        keys.up = true;
        triggerJump();
    }, () => {
        keys.up = false;
    });

    // Mobil Eğil Butonu
    bindHoldButton('btnCrouch', () => {
        keys.down = true;
    }, () => {
        keys.down = false;
    });

    // Mobil Ağ At Butonu -> Ağ Atar & Sallanır (1sn Bekleme) + Ağ Mermisi Sıkar
    bindHoldButton('btnWebShot', () => {
        triggerWebSwing();
        shootWebBolt();
    }, () => {
        releaseSwing();
    });

    // Mobil Baklava At Butonu
    bindHoldButton('btnThrowBaklava', () => {
        throwBaklava();
    });

    // Başlangıç Ayarları
    setPlatformMode(platformMode);
    createProceduralTextures();
    handleResize();
    gameLoop();
});
</script>
</body>
</html>