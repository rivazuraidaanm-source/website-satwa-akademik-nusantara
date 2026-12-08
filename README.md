<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Petualangan Satwa Endemik Nusantara — 38 Provinsi Indonesia</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Fraunces (Judul Editorial) & Plus Jakarta Sans (Teks Utama) -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <!-- Font Awesome Icons -->
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
    />
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js"></script>

    <style>
      :root {
        --forest-950: #06291f;
        --forest-900: #093b2c;
        --forest-800: #0d523d;
        --amber-400: #fbbf24;
        --amber-500: #f59e0b;
        --paper-50: #fcfbf7;
        --paper-100: #f6f3ea;
        --ink-900: #0f172a;
        --ink-600: #475569;
        --font-display: "Fraunces", Georgia, serif;
        --font-body:
          "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, sans-serif;
      }

      * {
        box-sizing: border-box;
        -webkit-tap-highlight-color: transparent;
      }

      body {
        font-family: var(--font-body);
        background:
          radial-gradient(
            circle at 15% 10%,
            rgba(251, 191, 36, 0.14) 0%,
            transparent 42%
          ),
          radial-gradient(
            circle at 88% 15%,
            rgba(52, 211, 153, 0.14) 0%,
            transparent 45%
          ),
          linear-gradient(160deg, #06291f 0%, #093b2c 52%, #052219 100%);
        color: var(--ink-900);
        min-height: 100dvh;
        overflow-x: hidden;
        user-select: none;
      }

      .font-display {
        font-family: var(--font-display);
      }

      @media (min-width: 1024px) {
        .fit-stage-desktop {
          min-height: calc(100dvh - 64px);
          max-height: calc(100dvh - 64px);
          overflow-y: auto;
        }
      }

      @keyframes popScale {
        0% {
          transform: scale(0.95);
          opacity: 0;
        }
        100% {
          transform: scale(1);
          opacity: 1;
        }
      }

      @keyframes shakeGentle {
        0%,
        100% {
          transform: translateX(0);
        }
        25% {
          transform: translateX(-6px);
        }
        75% {
          transform: translateX(6px);
        }
      }

      .anim-pop {
        animation: popScale 0.24s ease-out forwards;
      }
      .anim-shake {
        animation: shakeGentle 0.35s ease-in-out;
      }

      .btn-tactile {
        transition:
          transform 0.12s ease,
          box-shadow 0.12s ease,
          background-color 0.15s ease;
        box-shadow: 0 3px 0 rgba(4, 28, 20, 0.35);
      }
      .btn-tactile:hover:not(:disabled) {
        transform: translateY(-1px);
        box-shadow: 0 4px 0 rgba(4, 28, 20, 0.4);
      }
      .btn-tactile:active:not(:disabled) {
        transform: translateY(2px);
        box-shadow: 0 1px 0 rgba(4, 28, 20, 0.35);
      }

      .glass-panel {
        background: rgba(9, 59, 44, 0.78);
        backdrop-filter: blur(12px);
        border: 1px solid rgba(251, 191, 36, 0.32);
        box-shadow: 0 16px 36px rgba(0, 0, 0, 0.28);
      }

      .surface-card {
        background: var(--paper-50);
        border: 1px solid #e6dec8;
        box-shadow: 0 10px 24px rgba(4, 28, 20, 0.16);
        transition:
          transform 0.18s ease,
          box-shadow 0.18s ease,
          border-color 0.18s ease;
      }
      .surface-card:hover {
        transform: translateY(-2px);
        border-color: var(--amber-400);
        box-shadow: 0 14px 28px rgba(4, 28, 20, 0.22);
      }

      .photo-frame {
        position: relative;
        overflow: hidden;
        background: #102a22;
      }
      .photo-frame img.real-animal-photo {
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: center;
        display: block;
        transition: transform 0.35s ease;
      }
      .surface-card:hover .photo-frame img.real-animal-photo {
        transform: scale(1.04);
      }

      .perspective-1000 {
        perspective: 1000px;
      }
      .transform-style-3d {
        transform-style: preserve-3d;
      }
      .backface-hidden {
        backface-visibility: hidden;
      }
      .rotate-y-180 {
        transform: rotateY(180deg);
      }

      .letter-tile {
        background: linear-gradient(180deg, #fffbeb 0%, #fef3c7 100%);
        border: 1.5px solid #d97706;
        color: #451a03;
        box-shadow: 0 3px 0 #b45309;
        transition: transform 0.1s ease;
      }
      .letter-tile:hover:not(:disabled) {
        transform: translateY(-1px);
      }
      .letter-tile:active:not(:disabled) {
        transform: translateY(2px);
        box-shadow: 0 1px 0 #b45309;
      }

      ::-webkit-scrollbar {
        width: 8px;
        height: 8px;
      }
      ::-webkit-scrollbar-track {
        background: #06291f;
      }
      ::-webkit-scrollbar-thumb {
        background: rgba(251, 191, 36, 0.65);
        border-radius: 999px;
      }

      /* ===== BERANDA PREMIUM / MENU AWAL ===== */
      .home-redesign {
        isolation: isolate;
      }
      .home-hero {
        background: linear-gradient(
          118deg,
          #05291f 0%,
          #0a4935 55%,
          #0d5a40 100%
        );
        border: 1px solid rgba(245, 190, 75, 0.35);
        box-shadow:
          0 24px 60px rgba(0, 20, 13, 0.32),
          inset 0 1px 0 rgba(255, 255, 255, 0.08);
      }
      .home-hero:before {
        content: "";
        position: absolute;
        inset: 0;
        opacity: 0.13;
        background-image: radial-gradient(
          rgba(255, 255, 255, 0.7) 0.7px,
          transparent 0.7px
        );
        background-size: 18px 18px;
        mask-image: linear-gradient(90deg, black, transparent 85%);
        pointer-events: none;
      }
      .home-hero-glow {
        position: absolute;
        border-radius: 50%;
        filter: blur(2px);
        pointer-events: none;
      }
      .home-glow-one {
        width: 330px;
        height: 330px;
        right: -100px;
        top: -170px;
        background: rgba(244, 180, 54, 0.17);
      }
      .home-glow-two {
        width: 280px;
        height: 280px;
        left: 30%;
        bottom: -230px;
        background: rgba(49, 176, 116, 0.18);
      }
      .home-eyebrow {
        display: flex;
        align-items: center;
        gap: 9px;
        width: max-content;
        max-width: 100%;
        padding: 8px 13px;
        border: 1px solid rgba(252, 211, 77, 0.35);
        border-radius: 999px;
        background: rgba(255, 255, 255, 0.07);
        color: #fde68a;
        font-size: 10px;
        font-weight: 900;
        letter-spacing: 0.13em;
      }
      .home-live-dot {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: #86efac;
        box-shadow: 0 0 0 4px rgba(134, 239, 172, 0.13);
      }
      .home-kicker {
        color: #fcd477;
        font-size: 10px;
        font-weight: 900;
        letter-spacing: 0.24em;
      }
      .home-main-title {
        color: #fff;
        font-family: var(--font-display);
        font-size: clamp(2.45rem, 5vw, 4.35rem);
        font-weight: 700;
        line-height: 1.02;
        letter-spacing: -0.045em;
      }
      .home-main-title span {
        color: #f8c75d;
        text-shadow: 0 5px 25px rgba(248, 199, 93, 0.15);
      }
      .home-description {
        color: rgba(236, 253, 245, 0.82);
        font-size: 13px;
        line-height: 1.85;
      }
      .home-primary-btn,
      .home-secondary-btn {
        min-height: 46px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
        padding: 0 18px;
        border-radius: 14px;
        font-size: 12px;
        font-weight: 900;
        transition:
          transform 0.18s,
          box-shadow 0.18s,
          background 0.18s;
      }
      .home-primary-btn {
        color: #123326;
        background: linear-gradient(135deg, #ffdf82, #f4b83f);
        box-shadow:
          0 8px 20px rgba(244, 184, 63, 0.2),
          inset 0 1px rgba(255, 255, 255, 0.7);
      }
      .home-primary-btn:hover,
      .home-secondary-btn:hover {
        transform: translateY(-2px);
      }
      .home-primary-btn:hover {
        box-shadow: 0 12px 25px rgba(244, 184, 63, 0.28);
      }
      .home-secondary-btn {
        color: #f5f5e9;
        background: rgba(255, 255, 255, 0.08);
        border: 1px solid rgba(236, 253, 245, 0.25);
      }
      .home-secondary-btn:hover {
        background: rgba(255, 255, 255, 0.14);
      }
      .home-stats {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 18px;
        max-width: 390px;
        padding-top: 17px;
        border-top: 1px solid rgba(236, 253, 245, 0.16);
      }
      .home-stats div:not(.home-stat-divider) {
        display: flex;
        flex-direction: column;
        gap: 2px;
      }
      .home-stats strong {
        color: #ffdc83;
        font-size: 21px;
        line-height: 1;
        font-weight: 900;
      }
      .home-stats span {
        color: rgba(236, 253, 245, 0.67);
        font-size: 9px;
        font-weight: 700;
        white-space: nowrap;
      }
      .home-stat-divider {
        height: 29px;
        width: 1px;
        background: rgba(236, 253, 245, 0.2);
      }
      .home-gallery-count {
        color: #f8d982;
        border: 1px solid rgba(248, 217, 130, 0.3);
        background: rgba(255, 255, 255, 0.06);
        padding: 7px 10px;
        border-radius: 999px;
        font-size: 9px;
        font-weight: 900;
        letter-spacing: 0.1em;
        white-space: nowrap;
      }
      #homeShowcaseGrid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 11px;
      }
      #homeShowcaseGrid .surface-card {
        border: 1px solid rgba(255, 255, 255, 0.18);
        background: rgba(255, 255, 255, 0.1);
        padding: 7px;
        border-radius: 17px;
        box-shadow: 0 10px 24px rgba(0, 0, 0, 0.16);
      }
      #homeShowcaseGrid .surface-card:hover {
        border-color: #f7ca65;
        background: rgba(255, 255, 255, 0.16);
      }
      #homeShowcaseGrid .photo-frame {
        height: clamp(100px, 13vw, 145px);
        border-radius: 12px;
      }
      #homeShowcaseGrid .font-bold {
        color: #fff !important;
      }
      #homeShowcaseGrid .text-amber-700 {
        color: #f8d982 !important;
      }
      .home-gallery-note {
        color: rgba(236, 253, 245, 0.62);
        font-size: 10px;
      }
      .home-hero-bottomline {
        position: absolute;
        bottom: 0;
        left: 8%;
        right: 8%;
        height: 1px;
        background: linear-gradient(
          90deg,
          transparent,
          rgba(255, 218, 130, 0.55),
          transparent
        );
      }
      .home-level-section {
        background: linear-gradient(135deg, #fffdf7, #f5f1e5);
        border: 1px solid #e7dec8;
        box-shadow: 0 14px 35px rgba(0, 20, 13, 0.15);
      }
      .home-section-kicker {
        color: #b7791f;
        font-size: 9px;
        font-weight: 900;
        letter-spacing: 0.22em;
      }
      .home-level-tip {
        display: inline-flex;
        align-items: center;
        gap: 7px;
        color: #64756a;
        background: #eaf2e8;
        border: 1px solid #d7e5d4;
        padding: 8px 11px;
        border-radius: 999px;
        font-size: 10px;
        font-weight: 700;
      }
      .home-level-tip i {
        color: #c28a26;
      }
      .home-level-card {
        position: relative;
        display: block;
        min-height: 180px;
        padding: 15px;
        border: 1.5px solid #e5e7eb;
        border-radius: 17px;
        background: #fff;
        box-shadow: 0 5px 14px rgba(15, 23, 42, 0.04);
        transition:
          transform 0.18s,
          border-color 0.18s,
          box-shadow 0.18s;
      }
      .home-level-card:hover {
        transform: translateY(-3px);
        border-color: #c5a04e;
        box-shadow: 0 12px 24px rgba(15, 23, 42, 0.09);
      }
      .home-level-card.home-level-active {
        border-color: #c18b27;
        background: linear-gradient(145deg, #fffdf6, #fff8e5);
        box-shadow:
          0 0 0 3px rgba(193, 139, 39, 0.12),
          0 10px 22px rgba(15, 23, 42, 0.06);
      }
      .home-level-icon {
        width: 38px;
        height: 38px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 12px;
        font-size: 16px;
      }
      .home-level-yellow {
        color: #9a6412;
        background: #fff0c2;
      }
      .home-level-green {
        color: #176345;
        background: #dff3e8;
      }
      .home-level-orange {
        color: #a34c19;
        background: #ffeadb;
      }
      .home-level-footer {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-top: 13px;
        padding-top: 10px;
        border-top: 1px solid #eee9df;
        color: #78847a;
        font-size: 10px;
        font-weight: 800;
      }
      .home-level-footer i {
        color: #b7791f;
      }
      .home-discover-section {
        background: linear-gradient(120deg, #073426, #0b4936);
        border: 1px solid rgba(245, 190, 75, 0.25);
        box-shadow: 0 14px 35px rgba(0, 20, 13, 0.2);
      }
      .home-discover-section .surface-card {
        background: #fffdf7;
        border-color: #e7dec8;
      }
      .home-view-all {
        color: #f8d982;
        font-size: 11px;
        font-weight: 800;
        white-space: nowrap;
      }
      .home-view-all:hover {
        color: #fff;
      }
      #homeIconicStrip .photo-frame {
        height: 76px;
      }
      #homeIconicStrip .surface-card {
        padding: 6px;
        border-radius: 13px;
      }
      #homeIconicStrip .surface-card p {
        font-size: 10px;
      }
      @media (max-width: 640px) {
        .home-hero {
          border-radius: 24px;
          padding: 22px 17px;
        }
        .home-main-title {
          font-size: 2.65rem;
        }
        .home-description {
          font-size: 12px;
        }
        .home-stats {
          gap: 13px;
        }
        .home-stats strong {
          font-size: 18px;
        }
        .home-stats span {
          font-size: 8px;
        }
        .home-level-card {
          min-height: 0;
          padding: 13px;
        }
        #homeIconicStrip .photo-frame {
          height: 82px;
        }
      }
    </style>
  </head>
  <body class="text-slate-800">
    <!-- HEADER NAVIGASI -->
    <header
      class="sticky top-0 z-40 h-16 bg-emerald-950/90 backdrop-blur-md border-b border-amber-400/40 shadow-lg flex items-center"
    >
      <div
        class="w-full max-w-7xl mx-auto px-3 sm:px-6 flex items-center justify-between gap-2"
      >
        <button
          onclick="navigateTo('home')"
          class="flex items-center gap-2.5 text-left shrink-0 group"
        >
          <div
            class="w-9 h-9 rounded-xl bg-amber-400/15 border border-amber-400/60 flex items-center justify-center text-amber-300 text-base group-hover:bg-amber-400 group-hover:text-emerald-950 transition-colors"
          >
            <i class="fa-solid fa-earth-asia"></i>
          </div>
          <div class="leading-tight">
            <h1
              class="text-sm sm:text-base lg:text-lg font-bold text-amber-300"
            >
              Satwa Endemik Nusantara
            </h1>
            <p
              class="hidden sm:block text-[11px] text-emerald-200/80 font-medium"
            >
              38 Provinsi Indonesia
            </p>
          </div>
        </button>

        <nav
          class="flex items-center gap-1 sm:gap-1.5 bg-emerald-900/70 p-1 rounded-xl border border-emerald-700/80"
        >
          <button
            id="nav-home"
            onclick="navigateTo('home')"
            class="px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm bg-amber-400 text-emerald-950 transition"
          >
            Beranda
          </button>
          <button
            id="nav-arena"
            onclick="navigateTo('arena')"
            class="px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm text-emerald-100 hover:bg-emerald-800 transition"
          >
            Arena Kuis
          </button>
          <button
            id="nav-encyclopedia"
            onclick="navigateTo('encyclopedia')"
            class="px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm text-emerald-100 hover:bg-emerald-800 transition"
          >
            <span class="hidden md:inline">Ensiklopedia </span>38 Prov.
          </button>
          <button
            id="nav-badges"
            onclick="navigateTo('badges')"
            class="px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm text-emerald-100 hover:bg-emerald-800 transition"
          >
            Lencana (<span id="headerBadgeCount">0</span>/6)
          </button>
        </nav>

        <div class="flex items-center gap-1.5 shrink-0">
          <div
            class="bg-emerald-900/90 px-2.5 py-1.5 rounded-xl border border-amber-400/50 flex items-center gap-1 text-amber-300 font-bold text-xs sm:text-sm"
          >
            <i class="fa-solid fa-star text-amber-400"></i>
            <span id="globalStars">0</span>
          </div>

          <button
            id="btnMusic"
            onclick="toggleMusic()"
            title="Musik Latar Nusantara"
            class="btn-tactile bg-emerald-900 hover:bg-emerald-800 text-emerald-200 px-2.5 py-1.5 rounded-xl border border-emerald-600/70 text-xs font-bold flex items-center gap-1"
          >
            <i class="fa-solid fa-music text-amber-300"></i>
            <span class="hidden xl:inline" id="labelMusic">Musik OFF</span>
          </button>

          <button
            id="btnSfx"
            onclick="toggleSfx()"
            title="Efek Suara"
            class="btn-tactile bg-emerald-900 hover:bg-emerald-800 text-emerald-200 px-2.5 py-1.5 rounded-xl border border-emerald-600/70 text-xs font-bold flex items-center gap-1"
          >
            <i
              id="iconSfx"
              class="fa-solid fa-volume-high text-emerald-300"
            ></i>
            <span class="hidden xl:inline">SFX</span>
          </button>

          <button
            id="btnVoice"
            onclick="toggleVoice()"
            title="Narator Suara Bahasa Indonesia"
            class="btn-tactile bg-amber-400 hover:bg-amber-300 text-emerald-950 px-2.5 py-1.5 rounded-xl border border-amber-200 text-xs font-bold flex items-center gap-1"
          >
            <i class="fa-solid fa-comment-dots"></i>
            <span class="hidden sm:inline" id="labelVoice">Narator ON</span>
          </button>
        </div>
      </div>
    </header>

    <!-- VIEW 1: BERANDA UTAMA -->
    <main
      id="view-home"
      class="home-redesign relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 py-5 lg:py-8 flex flex-col gap-5 lg:gap-6"
    >
      <section
        class="home-hero relative overflow-hidden rounded-[2rem] p-5 sm:p-7 lg:p-9"
      >
        <div class="home-hero-glow home-glow-one"></div>
        <div class="home-hero-glow home-glow-two"></div>
        <div
          class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center"
        >
          <div class="lg:col-span-6 text-center lg:text-left">
            <div class="home-eyebrow mx-auto lg:mx-0">
              <span class="home-live-dot"></span>
              <i class="fa-solid fa-leaf"></i> PETUALANGAN BELAJAR NUSANTARA
            </div>
            <p class="home-kicker mt-5">JELAJAHI KEKAYAAN ALAM INDONESIA</p>
            <h2 class="home-main-title mt-2">
              Kenali Satwa <span>Endemik</span><br class="hidden sm:block" />
              Nusantara!
            </h2>
            <p class="home-description mt-4 max-w-xl mx-auto lg:mx-0">
              Temukan hewan unik dari berbagai daerah Indonesia lewat foto
              satwa, cerita menarik, dan permainan seru yang bikin belajar jadi
              petualangan.
            </p>
            <div
              class="flex flex-wrap items-center justify-center lg:justify-start gap-3 mt-6"
            >
              <button onclick="navigateTo('arena')" class="home-primary-btn">
                <i class="fa-solid fa-play"></i> Mulai Petualangan
                <i class="fa-solid fa-arrow-right text-xs"></i>
              </button>
              <button
                onclick="navigateTo('encyclopedia')"
                class="home-secondary-btn"
              >
                <i class="fa-solid fa-book-open"></i> Jelajahi Ensiklopedia
              </button>
            </div>
            <div class="home-stats mt-7">
              <div><strong>38</strong><span>Provinsi</span></div>
              <div class="home-stat-divider"></div>
              <div><strong>4</strong><span>Mode Permainan</span></div>
              <div class="home-stat-divider"></div>
              <div><strong>100%</strong><span>Seru Belajar</span></div>
            </div>
          </div>

          <div class="lg:col-span-6">
            <div
              class="home-gallery-heading flex items-center justify-between mb-3"
            >
              <div>
                <p
                  class="text-amber-300 text-[10px] sm:text-xs font-extrabold tracking-[.22em]"
                >
                  KENALI MEREKA
                </p>
                <h3 class="text-white text-lg sm:text-xl font-extrabold">
                  Satwa Ikonik Indonesia
                </h3>
              </div>
              <span class="home-gallery-count"
                ><i class="fa-solid fa-camera mr-1.5"></i> FOTO SATWA</span
              >
            </div>
            <div class="home-gallery-grid" id="homeShowcaseGrid"></div>
            <p class="home-gallery-note mt-3">
              <i class="fa-solid fa-circle-info mr-1"></i> Pilih foto untuk
              mengenal satwa lebih dekat.
            </p>
          </div>
        </div>
        <div class="home-hero-bottomline"></div>
      </section>

      <section class="home-level-section rounded-[1.75rem] p-4 sm:p-5 lg:p-6">
        <div
          class="flex flex-col lg:flex-row lg:items-end justify-between gap-3 mb-4"
        >
          <div>
            <p class="home-section-kicker">MULAI DARI SINI</p>
            <h3
              class="text-xl sm:text-2xl font-extrabold text-emerald-950 mt-1"
            >
              Pilih level petualanganmu
            </h3>
            <p class="text-slate-500 text-xs sm:text-sm mt-1">
              Tingkat kuis akan disesuaikan dengan usia dan kelasmu.
            </p>
          </div>
          <span class="home-level-tip"
            ><i class="fa-solid fa-lightbulb"></i> Kamu bisa mengganti level
            kapan saja</span
          >
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <button
            onclick="selectDifficulty('tk', true)"
            id="profile-tk"
            class="home-level-card profile-btn home-level-active text-left"
          >
            <span class="home-level-icon home-level-yellow"
              ><i class="fa-solid fa-seedling"></i
            ></span>
            <span
              class="block text-[10px] font-extrabold tracking-widest uppercase text-amber-700 mt-3"
              >Level 01 · Pemula</span
            >
            <span class="block text-base font-extrabold text-emerald-950 mt-1"
              >Usia 5–6 Tahun</span
            >
            <span class="block text-xs text-slate-500 mt-1"
              >TK · 2 pilihan jawaban</span
            >
            <span class="home-level-footer"
              ><span>Mudah & menyenangkan</span
              ><i class="fa-solid fa-arrow-right"></i
            ></span>
          </button>
          <button
            onclick="selectDifficulty('sd13', true)"
            id="profile-sd13"
            class="home-level-card profile-btn text-left"
          >
            <span class="home-level-icon home-level-green"
              ><i class="fa-solid fa-compass"></i
            ></span>
            <span
              class="block text-[10px] font-extrabold tracking-widest uppercase text-emerald-700 mt-3"
              >Level 02 · Penjelajah</span
            >
            <span class="block text-base font-extrabold text-emerald-950 mt-1"
              >Kelas 1–3 SD</span
            >
            <span class="block text-xs text-slate-500 mt-1"
              >3 pilihan jawaban</span
            >
            <span class="home-level-footer"
              ><span>Tantangan menengah</span
              ><i class="fa-solid fa-arrow-right"></i
            ></span>
          </button>
          <button
            onclick="selectDifficulty('sd46', true)"
            id="profile-sd46"
            class="home-level-card profile-btn text-left"
          >
            <span class="home-level-icon home-level-orange"
              ><i class="fa-solid fa-mountain-sun"></i
            ></span>
            <span
              class="block text-[10px] font-extrabold tracking-widest uppercase text-orange-700 mt-3"
              >Level 03 · Ahli Satwa</span
            >
            <span class="block text-base font-extrabold text-emerald-950 mt-1"
              >Kelas 4–6 SD</span
            >
            <span class="block text-xs text-slate-500 mt-1"
              >4 pilihan jawaban</span
            >
            <span class="home-level-footer"
              ><span>Tantangan lebih seru</span
              ><i class="fa-solid fa-arrow-right"></i
            ></span>
          </button>
        </div>
      </section>

      <section
        class="home-discover-section rounded-[1.75rem] p-4 sm:p-5 lg:p-6"
      >
        <div class="flex items-center justify-between gap-3 mb-4">
          <div>
            <p class="home-section-kicker">GALERI PILIHAN</p>
            <h3 class="text-lg sm:text-xl font-extrabold text-white mt-1">
              Kenalan dengan satwa Nusantara
            </h3>
          </div>
          <button onclick="navigateTo('encyclopedia')" class="home-view-all">
            Lihat semua <i class="fa-solid fa-arrow-right ml-1"></i>
          </button>
        </div>
        <div
          id="homeIconicStrip"
          class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-2.5 sm:gap-3"
        ></div>
      </section>
    </main>

    <!-- VIEW 2: ARENA BERMAIN KUIS -->
    <section
      id="view-arena"
      class="fit-stage-desktop hidden relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-col justify-between gap-2.5"
    >
      <div
        class="glass-panel rounded-2xl px-3.5 py-2.5 text-white flex flex-wrap items-center justify-between gap-2"
      >
        <div class="flex items-center gap-2.5">
          <button
            onclick="navigateTo('home')"
            class="btn-tactile bg-amber-400 hover:bg-amber-300 text-emerald-950 w-8 h-8 rounded-lg flex items-center justify-center font-bold text-xs"
          >
            <i class="fa-solid fa-arrow-left"></i>
          </button>
          <div>
            <span
              class="text-[10px] uppercase tracking-wider text-amber-300 font-bold block leading-none"
              >Arena Kuis</span
            >
            <h2
              class="text-sm sm:text-base font-bold leading-tight"
              id="arenaLevelTitle"
            >
              5–6 Tahun (TK)
            </h2>
          </div>
        </div>

        <div
          class="flex flex-wrap items-center gap-1 bg-emerald-950/70 p-1 rounded-xl border border-emerald-700/70"
        >
          <button
            onclick="switchGameMode('quiz')"
            id="modeBtn-quiz"
            class="px-2.5 py-1 rounded-lg text-xs font-bold bg-amber-400 text-emerald-950 transition"
          >
            Tebak Provinsi
          </button>
          <button
            onclick="switchGameMode('spell')"
            id="modeBtn-spell"
            class="px-2.5 py-1 rounded-lg text-xs font-bold text-emerald-100 hover:bg-emerald-800 transition"
          >
            Susun Nama
          </button>
          <button
            onclick="switchGameMode('memory')"
            id="modeBtn-memory"
            class="px-2.5 py-1 rounded-lg text-xs font-bold text-emerald-100 hover:bg-emerald-800 transition"
          >
            Cocokkan Kartu
          </button>
          <button
            onclick="switchGameMode('detective')"
            id="modeBtn-detective"
            class="px-2.5 py-1 rounded-lg text-xs font-bold text-emerald-100 hover:bg-emerald-800 transition"
          >
            Detektif Kilat
          </button>
        </div>

        <div class="flex items-center gap-2 sm:gap-3 text-xs font-bold">
          <span id="arenaHearts" class="tracking-tight text-sm" title="Nyawa"
            >❤️❤️❤️❤️❤️</span
          >
          <span
            class="bg-black/30 px-2.5 py-1 rounded-lg border border-amber-400/30 text-amber-200"
            >🔥 <b id="arenaStreak" class="text-white">0</b></span
          >
          <span
            id="expeditionProgressText"
            class="hidden sm:inline bg-black/30 px-2.5 py-1 rounded-lg border border-emerald-600/50 text-emerald-200"
            >1/10</span
          >
          <select
            id="arenaDiffSelect"
            onchange="selectDifficulty(this.value, true)"
            class="bg-emerald-900 text-amber-200 border border-amber-400/60 rounded-lg px-2 py-1 text-xs font-bold focus:outline-none cursor-pointer"
          >
            <option value="tk">5–6 Thn (TK)</option>
            <option value="sd13">Kelas 1–3</option>
            <option value="sd46">Kelas 4–6</option>
          </select>
        </div>
      </div>

      <div
        class="surface-card rounded-3xl p-4 sm:p-5 flex-1 flex flex-col justify-center overflow-y-auto"
      >
        <!-- MODE 1: TEBAK ASAL PROVINSI -->
        <div id="gamePanel-quiz" class="space-y-3.5 max-w-4xl w-full mx-auto">
          <div class="flex items-center justify-between gap-2">
            <span
              id="quizRegionHintBadge"
              class="bg-emerald-100 text-emerald-900 px-3 py-1 rounded-full text-xs font-extrabold"
              >Wilayah: Bali & Nusa Tenggara</span
            >
            <button
              onclick="speakQuizPrompt()"
              class="btn-tactile bg-amber-400 hover:bg-amber-300 text-emerald-950 px-3 py-1.5 rounded-xl font-bold text-xs flex items-center gap-1.5"
            >
              <i class="fa-solid fa-volume-high"></i> Dengarkan Soal
            </button>
          </div>

          <div
            class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center bg-emerald-50/70 p-3.5 sm:p-4 rounded-2xl border border-emerald-200/80"
          >
            <div class="md:col-span-5">
              <div
                class="photo-frame w-full h-44 sm:h-48 rounded-xl border-2 border-amber-400 shadow"
                id="quizPhotoContainer"
              ></div>
            </div>
            <div class="md:col-span-7 space-y-2 text-center md:text-left">
              <p
                class="text-[11px] font-bold text-emerald-700"
                id="quizHabitatLabel"
              >
                Habitat: Taman Nasional Komodo
              </p>
              <h3
                id="quizQuestionHeading"
                class="text-xl sm:text-2xl font-bold text-emerald-950 leading-snug"
              >
                Dari provinsi manakah Komodo berasal?
              </h3>
              <p
                id="quizAnimalClue"
                class="text-slate-600 text-xs sm:text-sm leading-relaxed bg-white/90 p-2.5 rounded-xl border border-amber-200/80"
              ></p>
            </div>
          </div>

          <div
            id="quizOptionsContainer"
            class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"
          ></div>
          <div
            id="quizResultBanner"
            class="hidden rounded-xl p-3 text-center text-xs sm:text-sm anim-pop"
          ></div>
        </div>

        <!-- MODE 2: SUSUN NAMA HEWAN -->
        <div
          id="gamePanel-spell"
          class="hidden space-y-3.5 max-w-4xl w-full mx-auto"
        >
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span
              id="spellOriginTag"
              class="bg-emerald-100 text-emerald-900 text-xs font-extrabold px-3 py-1 rounded-full"
              >Asal: Provinsi Nusa Tenggara Timur</span
            >
            <div class="flex items-center gap-2">
              <button
                onclick="speakSpellPrompt()"
                class="btn-tactile bg-amber-400 hover:bg-amber-300 text-emerald-950 px-3 py-1.5 rounded-xl font-bold text-xs flex items-center gap-1.5"
              >
                <i class="fa-solid fa-volume-high"></i> Suara Petunjuk
              </button>
              <button
                onclick="initSpellMode()"
                class="btn-tactile bg-slate-200 hover:bg-slate-300 text-slate-800 px-3 py-1.5 rounded-xl font-bold text-xs"
              >
                Soal Baru
              </button>
            </div>
          </div>

          <div
            class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center bg-amber-50/70 p-3.5 rounded-2xl border border-amber-200/80"
          >
            <div class="md:col-span-4">
              <div
                class="photo-frame w-full h-36 sm:h-40 rounded-xl border-2 border-amber-400 shadow"
                id="spellPhotoContainer"
              ></div>
            </div>
            <div class="md:col-span-8 space-y-1.5 text-center md:text-left">
              <h3 class="text-lg sm:text-xl font-bold text-emerald-950">
                Susun huruf nama satwa pada foto:
              </h3>
              <p
                id="spellHabitatClue"
                class="text-slate-600 text-xs sm:text-sm bg-white/90 p-2.5 rounded-xl border border-amber-200/70"
              ></p>
            </div>
          </div>

          <div
            id="spellAnswerSlots"
            class="flex flex-wrap justify-center gap-2 min-h-[48px]"
          ></div>
          <div
            id="spellLetterBank"
            class="flex flex-wrap justify-center gap-2"
          ></div>

          <div class="flex justify-center gap-2.5">
            <button
              onclick="clearSpellAnswer()"
              class="btn-tactile bg-rose-100 hover:bg-rose-200 text-rose-800 px-4 py-1.5 rounded-xl font-bold text-xs border border-rose-300"
            >
              Hapus Huruf
            </button>
            <button
              onclick="hintOneSpellLetter()"
              class="btn-tactile bg-emerald-100 hover:bg-emerald-200 text-emerald-900 px-4 py-1.5 rounded-xl font-bold text-xs border border-emerald-300"
            >
              Bantu 1 Huruf
            </button>
          </div>
        </div>

        <!-- MODE 3: COCOKKAN KARTU PASANGAN -->
        <div
          id="gamePanel-memory"
          class="hidden space-y-3 max-w-4xl w-full mx-auto"
        >
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs font-extrabold">
              <span
                class="bg-emerald-100 text-emerald-900 px-3 py-1 rounded-full"
                >Cocok: <b id="memMatched">0</b> / <b id="memTotal">3</b></span
              >
              <span class="bg-amber-100 text-amber-900 px-3 py-1 rounded-full"
                >Langkah: <b id="memMoves">0</b></span
              >
            </div>
            <button
              onclick="initMemoryMode()"
              class="btn-tactile bg-emerald-700 hover:bg-emerald-600 text-white px-3 py-1.5 rounded-xl font-bold text-xs"
            >
              Acak Ulang
            </button>
          </div>
          <div
            id="memoryCardsGrid"
            class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5 sm:gap-3"
          ></div>
        </div>

        <!-- MODE 4: DETEKTIF KILAT -->
        <div
          id="gamePanel-detective"
          class="hidden space-y-3.5 max-w-4xl w-full mx-auto"
        >
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs font-extrabold">
              <span
                id="detectiveOriginBadge"
                class="bg-emerald-100 text-emerald-900 px-3 py-1 rounded-full"
                >Wilayah: Kalimantan Selatan</span
              >
              <span class="bg-amber-100 text-amber-900 px-2.5 py-1 rounded-full"
                >Skor: <b id="detectiveScore">0</b></span
              >
            </div>

            <div class="flex items-center gap-2 flex-1 max-w-[210px]">
              <i class="fa-solid fa-stopwatch text-rose-500 text-sm"></i>
              <div
                class="flex-1 h-2.5 bg-slate-200 rounded-full overflow-hidden"
              >
                <div
                  id="detectiveTimerBar"
                  class="h-full bg-gradient-to-r from-emerald-500 via-amber-400 to-rose-500 transition-all duration-200"
                  style="width: 100%"
                ></div>
              </div>
              <span
                id="detectiveTimeText"
                class="text-xs font-extrabold text-slate-700 w-7"
                >20d</span
              >
            </div>
          </div>

          <div
            class="bg-emerald-50/75 p-3.5 sm:p-4 rounded-2xl border border-emerald-200 text-center space-y-1.5"
          >
            <h3
              id="detectiveClueHeading"
              class="text-sm sm:text-base font-bold text-slate-800 leading-snug"
            ></h3>
            <button
              onclick="speakDetectiveClue()"
              class="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-800 hover:text-emerald-950 bg-white px-3 py-1 rounded-lg border border-emerald-200"
            >
              <i class="fa-solid fa-volume-high"></i> Bacakan Petunjuk
            </button>
          </div>

          <div
            id="detectiveOptionsGrid"
            class="grid grid-cols-1 sm:grid-cols-3 gap-3"
          ></div>
        </div>
      </div>
    </section>

    <!-- VIEW 3: ENSIKLOPEDIA 38 PROVINSI INDONESIA -->
    <section
      id="view-encyclopedia"
      class="hidden relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 py-4 space-y-4"
    >
      <div class="surface-card rounded-3xl p-4 sm:p-5 space-y-3.5">
        <div
          class="flex flex-col sm:flex-row sm:items-center justify-between gap-3"
        >
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-emerald-950">
              Ensiklopedia Foto Satwa 38 Provinsi
            </h2>
            <p class="text-xs sm:text-sm text-slate-600">
              Klik foto satwa untuk melihat profil lengkap, habitat, dan suara
              narator.
            </p>
          </div>
          <button
            onclick="openRandomEncyclopediaAnimal()"
            class="btn-tactile bg-amber-400 hover:bg-amber-300 text-emerald-950 px-4 py-2 rounded-xl font-bold text-xs sm:text-sm shrink-0"
          >
            <i class="fa-solid fa-shuffle mr-1"></i> Satwa Acak
          </button>
        </div>

        <div
          class="grid grid-cols-1 lg:grid-cols-12 gap-2.5 items-center pt-2 border-t border-amber-200/70"
        >
          <div class="lg:col-span-4 relative">
            <i
              class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-emerald-700 text-xs"
            ></i>
            <input
              type="text"
              id="encySearchInput"
              oninput="applyEncyclopediaFilter()"
              placeholder="Cari satwa atau provinsi..."
              class="w-full pl-9 pr-8 py-2 rounded-xl border border-emerald-300 bg-white text-xs sm:text-sm font-semibold focus:outline-none focus:border-amber-500"
            />
            <button
              id="encyClearBtn"
              onclick="clearEncySearch()"
              class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-rose-500"
            >
              <i class="fa-solid fa-circle-xmark"></i>
            </button>
          </div>

          <div
            class="lg:col-span-8 flex flex-wrap gap-1.5 justify-start lg:justify-end"
            id="encyIslandTabs"
          >
            <button
              onclick="setEncyIsland('Semua')"
              data-island="Semua"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-800 text-white"
            >
              Semua (38)
            </button>
            <button
              onclick="setEncyIsland('Sumatra')"
              data-island="Sumatra"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Sumatra (10)
            </button>
            <button
              onclick="setEncyIsland('Jawa')"
              data-island="Jawa"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Jawa (6)
            </button>
            <button
              onclick="setEncyIsland('Bali & Nusa Tenggara')"
              data-island="Bali & Nusa Tenggara"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Bali & Nusra (3)
            </button>
            <button
              onclick="setEncyIsland('Kalimantan')"
              data-island="Kalimantan"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Kalimantan (5)
            </button>
            <button
              onclick="setEncyIsland('Sulawesi')"
              data-island="Sulawesi"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Sulawesi (6)
            </button>
            <button
              onclick="setEncyIsland('Maluku & Papua')"
              data-island="Maluku & Papua"
              class="ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200"
            >
              Maluku & Papua (8)
            </button>
          </div>
        </div>
      </div>

      <div
        id="encyGrid"
        class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4"
      ></div>

      <div
        id="encyEmpty"
        class="hidden surface-card rounded-3xl p-8 text-center"
      >
        <p class="font-bold text-slate-800 mb-3">
          Satwa atau provinsi tidak ditemukan.
        </p>
        <button
          onclick="
            clearEncySearch();
            setEncyIsland('Semua');
          "
          class="btn-tactile bg-emerald-700 text-white px-4 py-2 rounded-xl text-xs font-bold"
        >
          Reset Filter
        </button>
      </div>
    </section>

    <!-- VIEW 4: KOLEKSI LENCANA & STATISTIK -->
    <section
      id="view-badges"
      class="hidden relative z-10 w-full max-w-6xl mx-auto px-4 sm:px-6 py-4 space-y-4"
    >
      <div class="surface-card rounded-3xl p-5 sm:p-6 space-y-5">
        <div
          class="flex flex-wrap items-center justify-between gap-3 border-b border-amber-200/80 pb-4"
        >
          <div>
            <h2 class="text-xl sm:text-2xl font-bold text-emerald-950">
              Koleksi Lencana Petualang
            </h2>
            <p class="text-xs sm:text-sm text-slate-600">
              Kumpulkan bintang dan selesaikan kuis untuk membuka lencana.
            </p>
          </div>
          <div
            class="bg-emerald-950 text-amber-300 px-4 py-2 rounded-2xl border border-amber-400/60 font-bold text-sm"
          >
            <i class="fa-solid fa-star text-amber-400 mr-1"></i>
            <span id="badgeViewStars">0</span> Bintang
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div
            class="bg-emerald-50 p-3.5 rounded-2xl border border-emerald-200 text-center"
          >
            <span
              class="text-xl font-bold text-emerald-900 block"
              id="statCorrectCount"
              >0</span
            >
            <span class="text-xs font-semibold text-emerald-700"
              >Jawaban Benar</span
            >
          </div>
          <div
            class="bg-amber-50 p-3.5 rounded-2xl border border-amber-200 text-center"
          >
            <span
              class="text-xl font-bold text-amber-900 block"
              id="statBestStreak"
              >0</span
            >
            <span class="text-xs font-semibold text-amber-700"
              >Combo Terbaik</span
            >
          </div>
          <div
            class="bg-sky-50 p-3.5 rounded-2xl border border-sky-200 text-center"
          >
            <span
              class="text-xl font-bold text-sky-900 block"
              id="statExploredCount"
              >0 / 38</span
            >
            <span class="text-xs font-semibold text-sky-700"
              >Satwa Dilihat</span
            >
          </div>
          <div
            class="bg-purple-50 p-3.5 rounded-2xl border border-purple-200 text-center"
          >
            <span
              class="text-xl font-bold text-purple-900 block"
              id="statUnlockedBadges"
              >0 / 6</span
            >
            <span class="text-xs font-semibold text-purple-700"
              >Lencana Terbuka</span
            >
          </div>
        </div>

        <div
          id="badgesGrid"
          class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5"
        ></div>
      </div>
    </section>

    <!-- MODAL DETAIL FOTO ASLI SATWA & PENJELASAN NARATOR -->
    <div
      id="animalDetailModal"
      class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/75 backdrop-blur-sm"
    >
      <div
        class="surface-card rounded-3xl max-w-lg w-full overflow-hidden border-2 border-amber-400 anim-pop"
      >
        <div
          class="photo-frame h-56 sm:h-64 w-full relative"
          id="modalPhotoBox"
        ></div>
        <div class="p-5 space-y-3">
          <div class="flex items-start justify-between gap-2">
            <div>
              <span
                id="modalProvTag"
                class="inline-block bg-amber-100 text-amber-900 text-xs font-extrabold px-2.5 py-0.5 rounded-lg mb-1"
              ></span>
              <h3
                id="modalTitle"
                class="text-xl sm:text-2xl font-bold text-emerald-950"
              ></h3>
              <p id="modalLatin" class="text-xs italic text-slate-500"></p>
            </div>
            <span
              id="modalConservation"
              class="bg-emerald-100 text-emerald-800 text-xs font-bold px-2.5 py-1 rounded-lg border border-emerald-200"
            ></span>
          </div>

          <div
            class="bg-emerald-50/80 p-3 rounded-xl border border-emerald-200/80 text-xs sm:text-sm"
          >
            <span class="font-bold text-emerald-900">Habitat:</span>
            <span id="modalHabitat" class="text-slate-700"></span>
          </div>

          <p
            id="modalFactText"
            class="text-slate-700 text-xs sm:text-sm leading-relaxed bg-amber-50/70 p-3 rounded-xl border border-amber-200/70"
          ></p>
          <p id="modalPhotoCredit" class="text-[11px] text-slate-400"></p>

          <div class="flex gap-2.5 pt-1">
            <button
              onclick="speakActiveModalAnimal()"
              class="btn-tactile flex-1 bg-amber-400 hover:bg-amber-300 text-emerald-950 py-2.5 rounded-xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5"
            >
              <i class="fa-solid fa-volume-high"></i> Dengarkan Narator
            </button>
            <button
              onclick="closeDetailModal()"
              class="btn-tactile bg-slate-200 hover:bg-slate-300 text-slate-800 px-5 py-2.5 rounded-xl font-bold text-xs sm:text-sm"
            >
              Tutup
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- TOAST NOTIFIKASI -->
    <div
      id="toastNotification"
      class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-200 opacity-0 translate-y-3"
    >
      <div
        class="bg-emerald-950 text-white px-4 py-2.5 rounded-xl shadow-xl border border-amber-400/70 font-semibold text-xs sm:text-sm flex items-center gap-2"
      >
        <span id="toastEmoji"
          ><i class="fa-solid fa-circle-info text-amber-300"></i
        ></span>
        <span id="toastMessage"></span>
      </div>
    </div>

    <script>
      // =========================================================================
      // 1. SISTEM FOTO HEWAN ASLI (WIKIPEDIA + WIKIMEDIA COMMONS)
      // =========================================================================
      const resolvedPhotoCache = Object.create(null);
      const photoRequestCache = Object.create(null);
      const PHOTO_CACHE_KEY = "satwaRealPhotos_v3";

      try {
        const cachedPhotos = sessionStorage.getItem(PHOTO_CACHE_KEY);
        if (cachedPhotos)
          Object.assign(resolvedPhotoCache, JSON.parse(cachedPhotos));
      } catch (e) {}

      function savePhotoCache() {
        try {
          sessionStorage.setItem(
            PHOTO_CACHE_KEY,
            JSON.stringify(resolvedPhotoCache),
          );
        } catch (e) {}
      }

      function updateLiveAnimalImages(animalId, newUrl) {
        document
          .querySelectorAll(`img[data-animal-id="${animalId}"]`)
          .forEach((img) => {
            if (img.src !== newUrl) img.src = newUrl;
          });
      }

      function showPhotoUnavailable(img, animal) {
        const frame = img.closest(".photo-frame");
        if (!frame) return;
        img.remove();
        const message = document.createElement("div");
        message.className =
          "w-full h-full min-h-[120px] flex flex-col items-center justify-center gap-2 text-center text-amber-100 p-3";
        message.innerHTML = `<i class="fa-solid fa-paw text-2xl text-amber-300"></i><span class="text-xs font-semibold">${animal.name}</span>`;
        frame.appendChild(message);
      }

      async function getWikipediaPhoto(animal, lang = "en") {
        if (!animal.wikiTitle) return "";
        const title = animal.wikiTitle.replace(/_/g, " ");
        const url = `https://${lang}.wikipedia.org/w/api.php?action=query&format=json&origin=*&redirects=1&prop=pageimages&piprop=thumbnail&pithumbsize=800&titles=${encodeURIComponent(title)}`;
        const response = await fetch(url);
        if (!response.ok) throw new Error(`Wikipedia HTTP ${response.status}`);
        const data = await response.json();
        const pages = Object.values(data.query?.pages || {});
        const page = pages.find(
          (item) => item && !item.missing && item.thumbnail?.source,
        );
        return page?.thumbnail?.source || "";
      }

      async function getCommonsPhoto(animal) {
        const query = `"${animal.scientific}"`;
        const url = `https://commons.wikimedia.org/w/api.php?action=query&format=json&origin=*&generator=search&gsrsearch=${encodeURIComponent(query)}&gsrnamespace=6&gsrlimit=8&prop=imageinfo&iiprop=url&iiurlwidth=800`;
        const response = await fetch(url);
        if (!response.ok) throw new Error(`Commons HTTP ${response.status}`);
        const data = await response.json();
        const pages = Object.values(data.query?.pages || {});
        const scientificWords = animal.scientific
          .toLowerCase()
          .split(/\s+/)
          .filter(Boolean);
        const matching = pages.filter((page) => {
          const title = (page.title || "").toLowerCase();
          return (
            !title.endsWith(".svg") &&
            scientificWords.some(
              (word) => word.length > 3 && title.includes(word),
            )
          );
        });
        const candidate = matching.find(
          (page) => page.imageinfo?.[0]?.thumburl || page.imageinfo?.[0]?.url,
        );
        return (
          candidate?.imageinfo?.[0]?.thumburl ||
          candidate?.imageinfo?.[0]?.url ||
          ""
        );
      }

      async function fetchAccurateSpeciesPhoto(animal) {
        if (resolvedPhotoCache[animal.id]) return resolvedPhotoCache[animal.id];
        if (photoRequestCache[animal.id]) return photoRequestCache[animal.id];

        photoRequestCache[animal.id] = (async () => {
          let photoUrl = "";
          try {
            photoUrl = await getWikipediaPhoto(animal, "en");
          } catch (e) {}
          if (!photoUrl) {
            try {
              photoUrl = await getCommonsPhoto(animal);
            } catch (e) {}
          }
          if (!photoUrl && animal.image) photoUrl = animal.image;

          if (photoUrl) {
            resolvedPhotoCache[animal.id] = photoUrl;
            savePhotoCache();
            updateLiveAnimalImages(animal.id, photoUrl);
          }
          return photoUrl;
        })();

        try {
          return await photoRequestCache[animal.id];
        } finally {
          delete photoRequestCache[animal.id];
        }
      }

      function handleAnimalPhotoError(img, animalId) {
        const animal = satwaNusantara.find(
          (item) => item.id === Number(animalId),
        );
        if (!animal) {
          img.remove();
          return;
        }

        if (!img.dataset.retried) {
          img.dataset.retried = "1";
          delete resolvedPhotoCache[animal.id];
          savePhotoCache();
          fetchAccurateSpeciesPhoto(animal).then((url) => {
            if (url && img.isConnected && img.src !== url) img.src = url;
            else if (img.isConnected) showPhotoUnavailable(img, animal);
          });
          return;
        }
        showPhotoUnavailable(img, animal);
      }

      function prefetchAllSpeciesPhotos() {
        let nextIndex = 0;
        const workerCount = 4;
        const worker = async () => {
          while (nextIndex < satwaNusantara.length) {
            const animal = satwaNusantara[nextIndex++];
            if (!resolvedPhotoCache[animal.id])
              await fetchAccurateSpeciesPhoto(animal);
          }
        };
        for (let i = 0; i < workerCount; i++) worker();
      }

      function renderAnimalPhotoHTML(
        animal,
        showBadge = true,
        extraImgClass = "",
      ) {
        const activeSrc = resolvedPhotoCache[animal.id] || animal.image || "";
        const safeName = String(animal.name)
          .replace(/&/g, "&amp;")
          .replace(/"/g, "&quot;")
          .replace(/</g, "&lt;");
        const safeScientific = String(animal.scientific)
          .replace(/&/g, "&amp;")
          .replace(/"/g, "&quot;")
          .replace(/</g, "&lt;");
        if (!resolvedPhotoCache[animal.id]) fetchAccurateSpeciesPhoto(animal);

        return `
                ${
                  activeSrc
                    ? `<img src="${activeSrc}" data-animal-id="${animal.id}"
                     alt="Foto ${safeName} (${safeScientific}) dari ${animal.province}"
                     loading="lazy" decoding="async"
                     class="real-animal-photo ${extraImgClass}"
                     onerror="handleAnimalPhotoError(this, ${animal.id})" />`
                    : `
                    <div class="w-full h-full min-h-[120px] flex items-center justify-center text-amber-100 text-xs font-semibold">Memuat foto asli...</div>
                `
                }
                ${
                  showBadge
                    ? `
                    <span class="absolute top-2 left-2 bg-black/70 text-amber-200 text-[10px] font-bold px-2 py-0.5 rounded-md border border-white/15 pointer-events-none">
                        Foto Satwa • ${safeScientific.split(" ")[0]}
                    </span>
                `
                    : ""
                }
            `;
      }

      // =========================================================================
      // 2. DATABASE LENGKAP 38 PROVINSI INDONESIA (ACEH – PAPUA BARAT DAYA)
      // =========================================================================
      const satwaNusantara = [
        // --- SUMATRA (10 PROVINSI) ---
        {
          id: 1,
          name: "Gajah Sumatra",
          simpleName: "GAJAH SUMATRA",
          province: "Aceh",
          island: "Sumatra",
          iconic: false,
          scientific: "Elephas maximus sumatranus",
          wikiTitle: "Sumatran_elephant",
          status: "Dilindungi",
          habitat: "Hutan hujan Leuser & dataran rendah Aceh",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Sumatran_elephant_in_Way_Kambas.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Elephas maximus sumatranus",
          fact: "Subspesies gajah Asia asli Sumatra yang hidup berkelompok di hutan hujan tropis Aceh dan Sumatra.",
        },
        {
          id: 2,
          name: "Orangutan Tapanuli",
          simpleName: "ORANGUTAN",
          province: "Sumatra Utara",
          island: "Sumatra",
          iconic: true,
          scientific: "Pongo tapanuliensis",
          wikiTitle: "Tapanuli_orangutan",
          status: "Sangat Langka",
          habitat: "Ekosistem Batang Toru, Sumatra Utara",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Pongo_tapanuliensis.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Pongo tapanuliensis",
          fact: "Spesies kera besar endemik yang hanya ditemukan di hutan Batang Toru, Sumatra Utara.",
        },
        {
          id: 3,
          name: "Kuau Raja",
          simpleName: "KUAU RAJA",
          province: "Sumatra Barat",
          island: "Sumatra",
          iconic: false,
          scientific: "Argusianus argus",
          wikiTitle: "Great_argus",
          status: "Dilindungi",
          habitat: "Hutan pegunungan Bukit Barisan, Sumatra Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Argusianus_argus_01.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Argusianus argus",
          fact: "Burung hutan berukuran besar dengan bulu sayap panjang bermotif bulatan menyerupai mata di Sumatra Barat.",
        },
        {
          id: 4,
          name: "Serindit Melayu",
          simpleName: "SERINDIT",
          province: "Riau",
          island: "Sumatra",
          iconic: false,
          scientific: "Loriculus galgulus",
          wikiTitle: "Blue-crowned_hanging_parrot",
          status: "Dilindungi",
          habitat: "Hutan dataran rendah & pepohonan Riau",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Blue-crowned_Hanging_Parrot_(Loriculus_galgulus)_-_male.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Loriculus galgulus",
          fact: "Burung paruh bengkok kecil berwarna hijau dengan mahkota biru yang sering beristirahat menggantung terbalik.",
        },
        {
          id: 5,
          name: "Ikan Kakap Merah",
          simpleName: "KAKAP MERAH",
          province: "Kepulauan Riau",
          island: "Sumatra",
          iconic: false,
          scientific: "Lutjanus erythropterus",
          wikiTitle: "Crimson_snapper",
          status: "Fauna Identitas",
          habitat: "Perairan karang & laut Kepulauan Riau",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Lutjanus_erythropterus_Malaysia.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Lutjanus erythropterus",
          fact: "Ikan laut berwarna merah cerah yang menjadi fauna identitas wilayah bahari Kepulauan Riau.",
        },
        {
          id: 6,
          name: "Harimau Sumatra",
          simpleName: "HARIMAU",
          province: "Jambi",
          island: "Sumatra",
          iconic: true,
          scientific: "Panthera tigris sumatrae",
          wikiTitle: "Sumatran_tiger",
          status: "Kritis & Dilindungi",
          habitat: "Taman Nasional Kerinci Seblat & hutan Jambi",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Sumatran_Tiger_Berlin_Tierpark.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Panthera tigris sumatrae",
          fact: "Subspesies harimau terkecil dengan loreng rapat dan selaput di sela jari kaki yang membantunya berenang.",
        },
        {
          id: 7,
          name: "Ikan Belida",
          simpleName: "IKAN BELIDA",
          province: "Sumatra Selatan",
          island: "Sumatra",
          iconic: false,
          scientific: "Chitala lopis",
          wikiTitle: "Chitala_lopis",
          status: "Dilindungi",
          habitat: "Sungai Musi & perairan tawar Sumatra Selatan",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Chitala_ornata.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Chitala lopis",
          fact: "Ikan sungai bertubuh pipih memanjang yang menjadi ikon perairan Sungai Musi, Sumatra Selatan.",
        },
        {
          id: 8,
          name: "Tarsius Bangka",
          simpleName: "TARSIUS BANGKA",
          province: "Kepulauan Bangka Belitung",
          island: "Sumatra",
          iconic: false,
          scientific: "Cephalopachus bancanus",
          wikiTitle: "Horsfield's_tarsier",
          status: "Dilindungi",
          habitat: "Hutan sekunder Kepulauan Bangka Belitung",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Tarsius_bancanus.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Cephalopachus bancanus",
          fact: "Primata kecil bermata besar yang aktif di malam hari dan dikenal sebagai Mentilin di Bangka Belitung.",
        },
        {
          id: 9,
          name: "Beruang Madu",
          simpleName: "BERUANG MADU",
          province: "Bengkulu",
          island: "Sumatra",
          iconic: false,
          scientific: "Helarctos malayanus",
          wikiTitle: "Sun_bear",
          status: "Dilindungi",
          habitat: "Hutan tropis Bukit Barisan Selatan, Bengkulu",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Helarctos_malayanus_01.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Helarctos malayanus",
          fact: "Jenis beruang terkecil di dunia dengan corak bulan sabit keemasan di dada dan cakar kuat pemanjat pohon.",
        },
        {
          id: 10,
          name: "Badak Sumatra",
          simpleName: "BADAK SUMATRA",
          province: "Lampung",
          island: "Sumatra",
          iconic: false,
          scientific: "Dicerorhinus sumatrensis",
          wikiTitle: "Sumatran_rhinoceros",
          status: "Kritis & Dilindungi",
          habitat: "Taman Nasional Way Kambas, Lampung",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Sumatran_Rhinoceros_at_Cincinnati_Zoo.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Dicerorhinus sumatrensis",
          fact: "Satu-satunya badak Asia bercula dua dengan rambut halus yang dilestarikan di Taman Nasional Way Kambas, Lampung.",
        },

        // --- JAWA (6 PROVINSI) ---
        {
          id: 11,
          name: "Elang Bondol",
          simpleName: "ELANG BONDOL",
          province: "DKI Jakarta",
          island: "Jawa",
          iconic: false,
          scientific: "Haliastur indus",
          wikiTitle: "Brahminy_kite",
          status: "Dilindungi",
          habitat: "Pesisir & Kepulauan Seribu, DKI Jakarta",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Brahminy_Kite_-_Haliastur_indus.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Haliastur indus",
          fact: "Burung pemangsa berbulu kepala putih dan sayap cokelat kemerahan yang menjadi maskot fauna DKI Jakarta.",
        },
        {
          id: 12,
          name: "Macan Tutul Jawa",
          simpleName: "MACAN TUTUL",
          province: "Jawa Barat",
          island: "Jawa",
          iconic: false,
          scientific: "Panthera pardus melas",
          wikiTitle: "Javan_leopard",
          status: "Dilindungi",
          habitat: "Hutan pegunungan Jawa Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Javan_leopard_-_Tierpark_Berlin.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Panthera pardus melas",
          fact: "Kucing liar endemik Pulau Jawa yang lincah memanjat pohon dan hidup di hutan pegunungan Jawa Barat.",
        },
        {
          id: 13,
          name: "Badak Jawa",
          simpleName: "BADAK JAWA",
          province: "Banten",
          island: "Jawa",
          iconic: true,
          scientific: "Rhinoceros sondaicus",
          wikiTitle: "Javan_rhinoceros",
          status: "Sangat Langka",
          habitat: "Taman Nasional Ujung Kulon, Banten",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Rhinoceros_sondaicus_in_London_Zoo.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Rhinoceros sondaicus",
          fact: "Badak bercula satu yang dilindungi ketat di Taman Nasional Ujung Kulon, ujung barat Pulau Jawa, Banten.",
        },
        {
          id: 14,
          name: "Kepodang Emas",
          simpleName: "KEPODANG",
          province: "Jawa Tengah",
          island: "Jawa",
          iconic: false,
          scientific: "Oriolus chinensis",
          wikiTitle: "Black-naped_oriole",
          status: "Fauna Identitas",
          habitat: "Hutan terbuka & pepohonan Jawa Tengah",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Black-naped_Oriole_(Oriolus_chinensis)_at_Kolkata_I_IMG_5144.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Oriolus chinensis",
          fact: "Burung berbulu kuning cerah dengan garis hitam di sekitar mata yang menjadi fauna identitas Jawa Tengah.",
        },
        {
          id: 15,
          name: "Perkutut Jawa",
          simpleName: "PERKUTUT",
          province: "DI Yogyakarta",
          island: "Jawa",
          iconic: false,
          scientific: "Geopelia striata",
          wikiTitle: "Zebra_dove",
          status: "Fauna Identitas",
          habitat: "Kawasan terbuka & taman DI Yogyakarta",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Zebra_Dove_(Geopelia_striata)_2.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Geopelia striata",
          fact: "Burung bersuara anggun yang lekat dengan budaya tradisi masyarakat di Daerah Istimewa Yogyakarta.",
        },
        {
          id: 16,
          name: "Ayam Bekisar",
          simpleName: "BEKISAR",
          province: "Jawa Timur",
          island: "Jawa",
          iconic: false,
          scientific: "Gallus varius",
          wikiTitle: "Green_junglefowl",
          status: "Fauna Identitas",
          habitat: "Kepulauan Kangean & pesisir Jawa Timur",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Green_Junglefowl_(Gallus_varius)_-_male.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Gallus varius",
          fact: "Satwa identitas Jawa Timur keturunan ayam hutan hijau dengan bulu mengilap dan kokok khas.",
        },

        // --- BALI & NUSA TENGGARA (3 PROVINSI) ---
        {
          id: 17,
          name: "Jalak Bali",
          simpleName: "JALAK BALI",
          province: "Bali",
          island: "Bali & Nusa Tenggara",
          iconic: true,
          scientific: "Leucopsar rothschildi",
          wikiTitle: "Bali_myna",
          status: "Sangat Langka",
          habitat: "Taman Nasional Bali Barat, Bali",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Leucopsar_rothschildi_-Disney's_Animal_Kingdom-8a.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Leucopsar rothschildi",
          fact: "Burung endemik Bali berbulu putih bersih dengan jambul dan kulit biru cerah di sekitar mata.",
        },
        {
          id: 18,
          name: "Rusa Timor",
          simpleName: "RUSA TIMOR",
          province: "Nusa Tenggara Barat",
          island: "Bali & Nusa Tenggara",
          iconic: false,
          scientific: "Rusa timorensis",
          wikiTitle: "Javan_rusa",
          status: "Dilindungi",
          habitat: "Sabana & hutan terbuka Nusa Tenggara Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Rusa_timorensis_2.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Rusa timorensis",
          fact: "Rusa yang hidup di padang rumput dan hutan kering wilayah Nusa Tenggara Barat.",
        },
        {
          id: 19,
          name: "Komodo",
          simpleName: "KOMODO",
          province: "Nusa Tenggara Timur",
          island: "Bali & Nusa Tenggara",
          iconic: true,
          scientific: "Varanus komodoensis",
          wikiTitle: "Komodo_dragon",
          status: "Dilindungi Dunia",
          habitat: "Taman Nasional Komodo, Nusa Tenggara Timur",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Komodo_dragon_with_tongue.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Varanus komodoensis",
          fact: "Kadal terbesar di dunia yang hanya hidup alami di pulau-pulau Taman Nasional Komodo, Nusa Tenggara Timur.",
        },

        // --- KALIMANTAN (5 PROVINSI) ---
        {
          id: 20,
          name: "Enggang Gading",
          simpleName: "ENGGANG GADING",
          province: "Kalimantan Barat",
          island: "Kalimantan",
          iconic: false,
          scientific: "Rhinoplax vigil",
          wikiTitle: "Helmeted_hornbill",
          status: "Dilindungi",
          habitat: "Hutan hujan tropis Kalimantan Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Helmeted_Hornbill_(Rhinoplax_vigil).jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Rhinoplax vigil",
          fact: "Burung rangkong besar asal hutan Kalimantan Barat dengan balung kepala padat dan suara panggilan keras.",
        },
        {
          id: 21,
          name: "Kuau Kerdil Kalimantan",
          simpleName: "KUAU KERDIL",
          province: "Kalimantan Tengah",
          island: "Kalimantan",
          iconic: false,
          scientific: "Polyplectron schleiermacheri",
          wikiTitle: "Bornean_peacock-pheasant",
          status: "Dilindungi",
          habitat: "Hutan dataran rendah Kalimantan Tengah",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Bornean_Peacock-Pheasant.jpg?width=800",
          credit:
            "Wikipedia / Wikimedia Commons • Polyplectron schleiermacheri",
          fact: "Burung kuau endemik Kalimantan yang hidup di hutan hujan dataran rendah Kalimantan Tengah.",
        },
        {
          id: 22,
          name: "Bekantan",
          simpleName: "BEKANTAN",
          province: "Kalimantan Selatan",
          island: "Kalimantan",
          iconic: true,
          scientific: "Nasalis larvatus",
          wikiTitle: "Proboscis_monkey",
          status: "Dilindungi",
          habitat: "Hutan bakau & tepi sungai Kalimantan Selatan",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Proboscis_monkey_(Nasalis_larvatus)_male_head.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Nasalis larvatus",
          fact: "Monyet berhidung panjang asal Kalimantan Selatan yang hidup di hutan bakau dan pandai berenang.",
        },
        {
          id: 23,
          name: "Pesut Mahakam",
          simpleName: "PESUT MAHAKAM",
          province: "Kalimantan Timur",
          island: "Kalimantan",
          iconic: false,
          scientific: "Orcaella brevirostris",
          wikiTitle: "Irrawaddy_dolphin",
          status: "Sangat Langka",
          habitat: "Sungai Mahakam, Kalimantan Timur",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Irrawaddy_dolphin_1.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Orcaella brevirostris",
          fact: "Mamalia air tawar mirip lumba-lumba berkepala membulat yang hidup di Sungai Mahakam, Kalimantan Timur.",
        },
        {
          id: 24,
          name: "Gajah Kalimantan",
          simpleName: "GAJAH BORNEO",
          province: "Kalimantan Utara",
          island: "Kalimantan",
          iconic: false,
          scientific: "Elephas maximus borneensis",
          wikiTitle: "Borneo_elephant",
          status: "Dilindungi",
          habitat: "Hutan hujan Kalimantan Utara",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Borneo_Pygmy_Elephant.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Elephas maximus borneensis",
          fact: "Populasi gajah asli Pulau Kalimantan bertubuh lebih ringkas yang menghuni kawasan hutan Kalimantan Utara.",
        },

        // --- SULAWESI (6 PROVINSI) ---
        {
          id: 25,
          name: "Tangkasi",
          simpleName: "TANGKASI",
          province: "Sulawesi Utara",
          island: "Sulawesi",
          iconic: false,
          scientific: "Tarsius tarsier",
          wikiTitle: "Spectral_tarsier",
          status: "Dilindungi",
          habitat: "Hutan tropis Tangkoko, Sulawesi Utara",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Tarsius_tarsier_in_Tangkoko.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Tarsius tarsier",
          fact: "Primata kecil bermata bulat besar yang hidup di pepohonan hutan Cagar Alam Tangkoko, Sulawesi Utara.",
        },
        {
          id: 26,
          name: "Ikan Bulalao",
          simpleName: "BULALAO",
          province: "Gorontalo",
          island: "Sulawesi",
          iconic: false,
          scientific: "Sicyopterus",
          wikiTitle: "Sicyopterus",
          status: "Fauna Identitas",
          habitat: "Muara sungai & perairan tawar Gorontalo",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Sicyopterus_lagocephalus.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Sicyopterus",
          fact: "Ikan perairan muara dan sungai berbatu yang menjadi fauna identitas Provinsi Gorontalo.",
        },
        {
          id: 27,
          name: "Maleo",
          simpleName: "MALEO",
          province: "Sulawesi Tengah",
          island: "Sulawesi",
          iconic: false,
          scientific: "Macrocephalon maleo",
          wikiTitle: "Maleo",
          status: "Dilindungi",
          habitat: "Hutan & pantai pasir hangat Sulawesi Tengah",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Maleo_(Macrocephalon_maleo).jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Macrocephalon maleo",
          fact: "Burung endemik Sulawesi dengan tonjolan di kepala yang mengubur telurnya di pasir hangat atau tanah geotermal.",
        },
        {
          id: 28,
          name: "Mandar Dengkur",
          simpleName: "MANDAR DENGKUR",
          province: "Sulawesi Barat",
          island: "Sulawesi",
          iconic: false,
          scientific: "Aramidopsis plateni",
          wikiTitle: "Snoring_rail",
          status: "Dilindungi",
          habitat: "Hutan lebat Sulawesi Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Snoring_Rail_(Aramidopsis_plateni).jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Aramidopsis plateni",
          fact: "Burung endemik Sulawesi yang pemalu dan dikenal bersuara seperti dengkur di dalam hutan.",
        },
        {
          id: 29,
          name: "Julang Sulawesi",
          simpleName: "JULANG",
          province: "Sulawesi Selatan",
          island: "Sulawesi",
          iconic: false,
          scientific: "Rhyticeros cassidix",
          wikiTitle: "Knobbed_hornbill",
          status: "Dilindungi",
          habitat: "Hutan tropis Sulawesi Selatan",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Knobbed_Hornbill_-_Sulawesi.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Rhyticeros cassidix",
          fact: "Burung rangkong khas Sulawesi Selatan berparuh besar kekuningan dengan tanduk merah di bagian atas paruh.",
        },
        {
          id: 30,
          name: "Anoa Dataran Rendah",
          simpleName: "ANOA",
          province: "Sulawesi Tenggara",
          island: "Sulawesi",
          iconic: false,
          scientific: "Bubalus depressicornis",
          wikiTitle: "Lowland_anoa",
          status: "Dilindungi",
          habitat: "Hutan & rawa Sulawesi Tenggara",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Anoa_lowland.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Bubalus depressicornis",
          fact: "Satwa menyerupai kerbau berukuran kecil yang menjadi fauna endemik khas Sulawesi Tenggara.",
        },

        // --- MALUKU & PAPUA (8 PROVINSI) ---
        {
          id: 31,
          name: "Nuri Raja Ambon",
          simpleName: "NURI AMBON",
          province: "Maluku",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Alisterus amboinensis",
          wikiTitle: "Moluccan_king_parrot",
          status: "Dilindungi",
          habitat: "Hutan hujan Pulau Ambon & Seram, Maluku",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Alisterus_amboinensis_-bird_park-8a.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Alisterus amboinensis",
          fact: "Burung paruh bengkok berbulu merah pada kepala dan dada serta sayap hijau khas Maluku.",
        },
        {
          id: 32,
          name: "Bidadari Halmahera",
          simpleName: "BIDADARI",
          province: "Maluku Utara",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Semioptera wallacii",
          wikiTitle: "Standardwing_bird-of-paradise",
          status: "Dilindungi",
          habitat: "Hutan Halmahera, Maluku Utara",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Semioptera_wallacii_Keulemans.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Semioptera wallacii",
          fact: "Jenis burung cenderawasih dari Kepulauan Maluku Utara dengan hiasan bulu putih memanjang di sayap.",
        },
        {
          id: 33,
          name: "Cenderawasih Kuning Kecil",
          simpleName: "CENDERAWASIH",
          province: "Papua",
          island: "Maluku & Papua",
          iconic: true,
          scientific: "Paradisaea minor",
          wikiTitle: "Lesser_bird-of-paradise",
          status: "Dilindungi",
          habitat: "Hutan hujan dataran rendah & perbukitan Papua",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Paradisaea_minor_-Singapore_Zoo-8a.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Paradisaea minor",
          fact: "Burung cenderawasih asal Papua dengan bulu hias kuning keemasan yang indah saat memamerkan tarian.",
        },
        {
          id: 34,
          name: "Kasuari Gelambir Ganda",
          simpleName: "KASUARI",
          province: "Papua Barat",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Casuarius casuarius",
          wikiTitle: "Southern_cassowary",
          status: "Dilindungi",
          habitat: "Hutan tropis Papua Barat",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Southern_Cassowary_in_rainforest.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Casuarius casuarius",
          fact: "Burung besar tidak terbang berleher biru dan bertanduk di kepala yang hidup di hutan Papua Barat.",
        },
        {
          id: 35,
          name: "Walabi Saham",
          simpleName: "WALABI SAHAM",
          province: "Papua Selatan",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Notamacropus agilis",
          wikiTitle: "Agile_wallaby",
          status: "Dilindungi",
          habitat: "Sabana & padang rumput Papua Selatan",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Agile_Wallaby_(Macropus_agilis).jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Notamacropus agilis",
          fact: "Mamalia berkantung berukuran sedang yang melompat gesit di padang savana Papua Selatan.",
        },
        {
          id: 36,
          name: "Kanguru Pohon Dingiso",
          simpleName: "DINGISO",
          province: "Papua Tengah",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Dendrolagus mbaiso",
          wikiTitle: "Dingiso",
          status: "Sangat Langka",
          habitat: "Hutan pegunungan Sudirman, Papua Tengah",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Goodfellow's_tree_kangaroo.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Dendrolagus mbaiso",
          fact: "Kanguru pohon unik berbulu hitam dengan corak putih di wajah dan dada yang menghuni pegunungan Papua Tengah.",
        },
        {
          id: 37,
          name: "Cenderawasih Raja",
          simpleName: "CENDERAWASIH RAJA",
          province: "Papua Pegunungan",
          island: "Maluku & Papua",
          iconic: false,
          scientific: "Cicinnurus regius",
          wikiTitle: "King_bird-of-paradise",
          status: "Dilindungi",
          habitat: "Hutan dataran rendah & kaki pegunungan Papua",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Cicinnurus_regius_-_King_Bird-of-paradise.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Cicinnurus regius",
          fact: "Cenderawasih berukuran mungil berwarna merah menyala dengan dua helai ekor kawat berujung cakram hijau.",
        },
        {
          id: 38,
          name: "Cenderawasih Botak",
          simpleName: "CENDERAWASIH BOTAK",
          province: "Papua Barat Daya",
          island: "Maluku & Papua",
          iconic: true,
          scientific: "Diphyllodes respublica",
          wikiTitle: "Wilson's_bird-of-paradise",
          status: "Dilindungi",
          habitat: "Kepulauan Raja Ampat, Papua Barat Daya",
          image:
            "https://commons.wikimedia.org/wiki/Special:FilePath/Wilson's_Bird_of_Paradise.jpg?width=800",
          credit: "Wikipedia / Wikimedia Commons • Diphyllodes respublica",
          fact: "Burung cenderawasih endemik Kepulauan Raja Ampat, Papua Barat Daya, dengan kepala biru dan ekor melingkar.",
        },
      ];

      // =========================================================================
      // 3. DAFTAR 6 LENCANA PETUALANG
      // =========================================================================
      const badgesCatalog = [
        {
          id: "pemula",
          title: "Penjelajah Pemula",
          desc: "Raih 5 bintang di Arena Kuis.",
          icon: "fa-compass",
          check: (s) => s.stars >= 5,
        },
        {
          id: "komodo",
          title: "Jejak Komodo",
          desc: "Jawab benar 3 soal berturut-turut.",
          icon: "fa-dragon",
          check: (s) => s.bestStreak >= 3,
        },
        {
          id: "sumatra",
          title: "Rimba Sumatra",
          desc: "Kumpulkan 15 bintang.",
          icon: "fa-paw",
          check: (s) => s.stars >= 15,
        },
        {
          id: "surga",
          title: "Pengamat Satwa",
          desc: "Buka 10 foto satwa di Ensiklopedia.",
          icon: "fa-camera-retro",
          check: (s) => s.explored.length >= 10,
        },
        {
          id: "master38",
          title: "Jelajah Nusantara",
          desc: "Buka 25 foto satwa dari berbagai provinsi.",
          icon: "fa-map-location-dot",
          check: (s) => s.explored.length >= 25,
        },
        {
          id: "juara",
          title: "Juara 38 Provinsi",
          desc: "Raih 35 bintang & 5 combo beruntun.",
          icon: "fa-crown",
          check: (s) => s.stars >= 35 && s.bestStreak >= 5,
        },
      ];

      // =========================================================================
      // 4. STATE & PENYIMPANAN LOKAL
      // =========================================================================
      let gameState = {
        stars: 0,
        correctCount: 0,
        bestStreak: 0,
        explored: [],
        difficulty: "tk",
      };

      try {
        const saved = localStorage.getItem("satwaNusantaraSave_v3");
        if (saved) gameState = { ...gameState, ...JSON.parse(saved) };
      } catch (e) {}

      function saveProgress() {
        try {
          localStorage.setItem(
            "satwaNusantaraSave_v3",
            JSON.stringify(gameState),
          );
        } catch (e) {}
        updateGlobalStatsUI();
      }

      function markAnimalExplored(id) {
        if (!gameState.explored.includes(id)) {
          gameState.explored.push(id);
          saveProgress();
        }
      }

      function awardStars(amount, isCorrectAnswer = false) {
        gameState.stars += amount;
        if (isCorrectAnswer) gameState.correctCount += 1;
        saveProgress();
      }

      function updateGlobalStatsUI() {
        document.getElementById("globalStars").textContent = gameState.stars;
        document.getElementById("badgeViewStars").textContent = gameState.stars;
        document.getElementById("statCorrectCount").textContent =
          gameState.correctCount;
        document.getElementById("statBestStreak").textContent =
          gameState.bestStreak;
        document.getElementById("statExploredCount").textContent =
          `${gameState.explored.length} / 38`;

        const unlockedCount = badgesCatalog.filter((b) =>
          b.check(gameState),
        ).length;
        document.getElementById("headerBadgeCount").textContent = unlockedCount;
        document.getElementById("statUnlockedBadges").textContent =
          `${unlockedCount} / 6`;
      }

      // =========================================================================
      // 5. SISTEM AUDIO (SFX WEB AUDIO + MUSIK LATAR + NARATOR BAHASA INDONESIA)
      // =========================================================================
      let sfxEnabled = true;
      let voiceEnabled = true;
      let musicEnabled = false;
      let audioCtx = null;
      let musicInterval = null;

      function ensureAudioCtx() {
        if (!audioCtx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) audioCtx = new AC();
        }
        if (audioCtx && audioCtx.state === "suspended") {
          audioCtx.resume();
        }
      }

      function playSfx(type) {
        if (!sfxEnabled) return;
        try {
          ensureAudioCtx();
          if (!audioCtx) return;
          const now = audioCtx.currentTime;

          if (type === "click") {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "sine";
            osc.frequency.setValueAtTime(520, now);
            osc.frequency.exponentialRampToValueAtTime(820, now + 0.06);
            gain.gain.setValueAtTime(0.12, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.07);
          } else if (type === "pop") {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "triangle";
            osc.frequency.setValueAtTime(400, now);
            osc.frequency.exponentialRampToValueAtTime(680, now + 0.06);
            gain.gain.setValueAtTime(0.12, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.07);
          } else if (type === "correct") {
            const notes = [523.25, 659.25, 783.99, 1046.5];
            notes.forEach((freq, i) => {
              const o = audioCtx.createOscillator();
              const g = audioCtx.createGain();
              o.type = "triangle";
              o.frequency.setValueAtTime(freq, now + i * 0.08);
              g.gain.setValueAtTime(0.16, now + i * 0.08);
              g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.22);
              o.connect(g);
              g.connect(audioCtx.destination);
              o.start(now + i * 0.08);
              o.stop(now + i * 0.08 + 0.23);
            });
          } else if (type === "wrong") {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "sawtooth";
            osc.frequency.setValueAtTime(220, now);
            osc.frequency.linearRampToValueAtTime(160, now + 0.2);
            gain.gain.setValueAtTime(0.1, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.22);
          }
        } catch (e) {}
      }

      function toggleMusic() {
        musicEnabled = !musicEnabled;
        const btn = document.getElementById("btnMusic");
        const label = document.getElementById("labelMusic");
        playSfx("click");

        if (musicEnabled) {
          ensureAudioCtx();
          if (label) label.textContent = "Musik ON";
          btn.classList.remove("bg-emerald-900", "text-emerald-200");
          btn.classList.add("bg-amber-400", "text-emerald-950");
          showToast("Musik latar dinyalakan.");

          const scale = [523.25, 587.33, 659.25, 783.99, 880.0, 1046.5];
          const pattern = [0, 2, 3, 4, 3, 2, 1, 2, 4, 5, 4, 3, 2, 1, 0, 2];
          let step = 0;

          musicInterval = setInterval(() => {
            if (!musicEnabled || !audioCtx) return;
            const now = audioCtx.currentTime;
            const freq = scale[pattern[step % pattern.length]];
            step++;

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "sine";
            osc.frequency.setValueAtTime(freq, now);
            gain.gain.setValueAtTime(0.035, now);
            gain.gain.exponentialRampToValueAtTime(0.0008, now + 0.35);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.36);
          }, 440);
        } else {
          clearInterval(musicInterval);
          if (label) label.textContent = "Musik OFF";
          btn.classList.add("bg-emerald-900", "text-emerald-200");
          btn.classList.remove("bg-amber-400", "text-emerald-950");
          showToast("Musik latar dimatikan.");
        }
      }

      function toggleSfx() {
        sfxEnabled = !sfxEnabled;
        const icon = document.getElementById("iconSfx");
        if (sfxEnabled) {
          icon.className = "fa-solid fa-volume-high text-emerald-300";
          playSfx("click");
          showToast("Efek suara aktif.");
        } else {
          icon.className = "fa-solid fa-volume-xmark text-rose-400";
          showToast("Efek suara dimatikan.");
        }
      }

      function toggleVoice() {
        voiceEnabled = !voiceEnabled;
        const btn = document.getElementById("btnVoice");
        const label = document.getElementById("labelVoice");
        playSfx("click");

        if (voiceEnabled) {
          if (label) label.textContent = "Narator ON";
          btn.classList.remove("bg-emerald-900", "text-emerald-200");
          btn.classList.add("bg-amber-400", "text-emerald-950");
          speakText("Narator suara Bahasa Indonesia aktif.");
        } else {
          if ("speechSynthesis" in window) window.speechSynthesis.cancel();
          if (label) label.textContent = "Narator OFF";
          btn.classList.remove("bg-amber-400", "text-emerald-950");
          btn.classList.add("bg-emerald-900", "text-emerald-200");
          showToast("Narator suara dimatikan.");
        }
      }

      function speakText(text) {
        if (!voiceEnabled) return;
        try {
          if ("speechSynthesis" in window) {
            window.speechSynthesis.cancel();
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = "id-ID";
            utter.rate = 0.96;
            utter.pitch = 1.05;
            const voices = window.speechSynthesis.getVoices();
            const idVoice = voices.find((v) =>
              v.lang.toLowerCase().includes("id"),
            );
            if (idVoice) utter.voice = idVoice;
            window.speechSynthesis.speak(utter);
          }
        } catch (e) {}
      }

      if ("speechSynthesis" in window) {
        window.speechSynthesis.onvoiceschanged = () =>
          window.speechSynthesis.getVoices();
      }

      function showToast(msg) {
        const box = document.getElementById("toastNotification");
        document.getElementById("toastMessage").textContent = msg;
        box.classList.remove("opacity-0", "translate-y-3");
        clearTimeout(window._toastTimer);
        window._toastTimer = setTimeout(() => {
          box.classList.add("opacity-0", "translate-y-3");
        }, 2100);
      }

      function celebrateConfetti() {
        if (typeof confetti === "function") {
          confetti({ particleCount: 55, spread: 70, origin: { y: 0.65 } });
        }
      }

      // =========================================================================
      // 6. NAVIGASI & PILIHAN TINGKAT USIA
      // =========================================================================
      let currentView = "home";

      function navigateTo(viewName) {
        playSfx("click");
        currentView = viewName;

        if (viewName !== "arena") {
          clearInterval(detectiveTimerInterval);
        }

        ["home", "arena", "encyclopedia", "badges"].forEach((v) => {
          const sec = document.getElementById(`view-${v}`);
          const navBtn = document.getElementById(`nav-${v}`);

          if (v === viewName) {
            sec.classList.remove("hidden");
            if (navBtn)
              navBtn.className =
                "px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm bg-amber-400 text-emerald-950 transition";
          } else {
            sec.classList.add("hidden");
            if (navBtn)
              navBtn.className =
                "px-2.5 sm:px-3.5 py-1.5 rounded-lg font-semibold text-xs sm:text-sm text-emerald-100 hover:bg-emerald-800 transition";
          }
        });

        window.scrollTo({ top: 0, behavior: "smooth" });

        if (viewName === "arena") {
          startActiveGameMode();
        } else if (viewName === "badges") {
          renderBadgesView();
        }
      }

      function selectDifficulty(diff, announce = false) {
        playSfx("click");
        gameState.difficulty = diff;
        saveProgress();

        ["tk", "sd13", "sd46"].forEach((d) => {
          const btn = document.getElementById(`profile-${d}`);
          if (!btn) return;
          btn.classList.toggle("home-level-active", d === diff);
          btn.classList.add("home-level-card");
          btn.classList.remove("btn-tactile");
        });

        const labels = {
          tk: "5–6 Tahun (TK)",
          sd13: "Kelas 1–3 SD",
          sd46: "Kelas 4–6 SD",
        };
        document.getElementById("arenaLevelTitle").textContent = labels[diff];
        document.getElementById("arenaDiffSelect").value = diff;

        if (announce) {
          showToast(`Tingkat dipilih: ${labels[diff]}`);
          speakText(`Tingkat ${labels[diff]} dipilih.`);
        }

        if (currentView === "arena") {
          startActiveGameMode();
        }
      }

      // =========================================================================
      // 7. RENDER BERANDA DENGAN FOTO ASLI SATWA ENDEMIK
      // =========================================================================
      function initHomeVisuals() {
        const iconicAnimals = satwaNusantara.filter((a) => a.iconic);
        const showcaseGrid = document.getElementById("homeShowcaseGrid");
        const iconicStrip = document.getElementById("homeIconicStrip");

        const heroFour = iconicAnimals.slice(0, 4);
        showcaseGrid.innerHTML = "";
        heroFour.forEach((animal) => {
          const card = document.createElement("div");
          card.onclick = () => openAnimalDetailModal(animal);
          card.className =
            "surface-card cursor-pointer rounded-2xl p-2 flex flex-col justify-between";
          card.innerHTML = `
                    <div class="photo-frame h-24 sm:h-28 lg:h-32 w-full rounded-xl">
                        ${renderAnimalPhotoHTML(animal, true)}
                    </div>
                    <div class="pt-1.5 px-0.5 flex items-center justify-between gap-1">
                        <span class="font-bold text-xs text-emerald-950 truncate">${animal.name}</span>
                        <span class="text-[10px] font-bold text-amber-700 truncate">${animal.province}</span>
                    </div>
                `;
          showcaseGrid.appendChild(card);
        });

        iconicStrip.innerHTML = "";
        iconicAnimals.slice(0, 8).forEach((animal) => {
          const item = document.createElement("div");
          item.onclick = () => openAnimalDetailModal(animal);
          item.className =
            "surface-card rounded-xl p-1.5 cursor-pointer text-center";
          item.innerHTML = `
                    <div class="photo-frame h-14 sm:h-16 w-full rounded-lg mb-1">
                        ${renderAnimalPhotoHTML(animal, false)}
                    </div>
                    <p class="font-bold text-[11px] text-emerald-950 truncate">${animal.name}</p>
                    <span class="text-[10px] text-slate-500 font-semibold block truncate">${animal.province}</span>
                `;
          iconicStrip.appendChild(item);
        });
      }

      // =========================================================================
      // 8. ARENA KUIS — 4 MODE PERMAINAN
      // =========================================================================
      let activeGameMode = "quiz";
      let arenaStreak = 0;
      let arenaHearts = 5;
      let expeditionStep = 1;

      function updateExpeditionHUD() {
        document.getElementById("arenaHearts").textContent =
          "❤️".repeat(Math.max(0, arenaHearts)) +
          "🤍".repeat(Math.max(0, 5 - arenaHearts));
        document.getElementById("arenaStreak").textContent = arenaStreak;
        document.getElementById("expeditionProgressText").textContent =
          `${((expeditionStep - 1) % 10) + 1}/10`;
      }

      function switchGameMode(mode) {
        playSfx("click");
        activeGameMode = mode;
        clearInterval(detectiveTimerInterval);

        ["quiz", "spell", "memory", "detective"].forEach((m) => {
          const btn = document.getElementById(`modeBtn-${m}`);
          const panel = document.getElementById(`gamePanel-${m}`);

          if (m === mode) {
            btn.className =
              "px-2.5 py-1 rounded-lg text-xs font-bold bg-amber-400 text-emerald-950 transition";
            panel.classList.remove("hidden");
          } else {
            btn.className =
              "px-2.5 py-1 rounded-lg text-xs font-bold text-emerald-100 hover:bg-emerald-800 transition";
            panel.classList.add("hidden");
          }
        });

        startActiveGameMode();
      }

      function startActiveGameMode() {
        updateExpeditionHUD();
        if (activeGameMode === "quiz") initQuizMode();
        else if (activeGameMode === "spell") initSpellMode();
        else if (activeGameMode === "memory") initMemoryMode();
        else if (activeGameMode === "detective") initDetectiveMode();
      }

      // --- MODE 1: TEBAK PROVINSI ---
      let currentQuizAnimal = null;
      let quizLocked = false;

      function initQuizMode() {
        quizLocked = false;
        document.getElementById("quizResultBanner").classList.add("hidden");

        currentQuizAnimal =
          satwaNusantara[Math.floor(Math.random() * satwaNusantara.length)];

        document.getElementById("quizPhotoContainer").innerHTML =
          renderAnimalPhotoHTML(currentQuizAnimal, true);
        document.getElementById("quizHabitatLabel").textContent =
          `Habitat: ${currentQuizAnimal.habitat}`;
        document.getElementById("quizQuestionHeading").textContent =
          `Dari provinsi manakah ${currentQuizAnimal.name} berasal?`;
        document.getElementById("quizAnimalClue").textContent =
          currentQuizAnimal.fact;

        const hintBadge = document.getElementById("quizRegionHintBadge");
        if (gameState.difficulty === "sd46") {
          hintBadge.textContent = "Mode Tantangan: Tanpa Petunjuk Pulau";
          hintBadge.className =
            "bg-purple-100 text-purple-900 px-3 py-1 rounded-full text-xs font-extrabold";
        } else {
          hintBadge.textContent = `Kepulauan: ${currentQuizAnimal.island}`;
          hintBadge.className =
            "bg-emerald-100 text-emerald-900 px-3 py-1 rounded-full text-xs font-extrabold";
        }

        const numOptions =
          gameState.difficulty === "tk"
            ? 2
            : gameState.difficulty === "sd13"
              ? 3
              : 4;
        const distractors = satwaNusantara
          .filter((a) => a.province !== currentQuizAnimal.province)
          .sort(() => Math.random() - 0.5)
          .slice(0, numOptions - 1)
          .map((a) => a.province);

        const choices = [currentQuizAnimal.province, ...distractors].sort(
          () => Math.random() - 0.5,
        );
        const container = document.getElementById("quizOptionsContainer");
        container.innerHTML = "";

        const letters = ["A", "B", "C", "D"];
        choices.forEach((prov, idx) => {
          const btn = document.createElement("button");
          btn.className =
            "quiz-choice-btn btn-tactile bg-white hover:bg-emerald-50 text-slate-800 p-3 rounded-xl border-2 border-emerald-200 font-bold text-sm flex items-center gap-2.5 text-left";
          btn.innerHTML = `
                    <span class="w-7 h-7 rounded-lg bg-emerald-100 text-emerald-900 flex items-center justify-center font-extrabold text-xs shrink-0">${letters[idx]}</span>
                    <span>${prov}</span>
                `;
          btn.onclick = () => submitQuizChoice(btn, prov);
          container.appendChild(btn);
        });

        if (currentView === "arena" && activeGameMode === "quiz") {
          speakQuizPrompt();
        }
      }

      function speakQuizPrompt() {
        if (!currentQuizAnimal) return;
        speakText(
          `Dari provinsi manakah ${currentQuizAnimal.name} berasal? ${currentQuizAnimal.fact}`,
        );
      }

      function submitQuizChoice(clickedBtn, selectedProvince) {
        if (quizLocked) return;
        quizLocked = true;

        const isCorrect = selectedProvince === currentQuizAnimal.province;
        const resBanner = document.getElementById("quizResultBanner");

        document.querySelectorAll(".quiz-choice-btn").forEach((btn) => {
          if (btn.textContent.includes(currentQuizAnimal.province)) {
            btn.className =
              "quiz-choice-btn btn-tactile bg-emerald-600 text-white p-3 rounded-xl border-2 border-emerald-800 font-bold text-sm flex items-center gap-2.5 text-left";
          } else if (btn === clickedBtn && !isCorrect) {
            btn.className =
              "quiz-choice-btn btn-tactile bg-rose-500 text-white p-3 rounded-xl border-2 border-rose-700 font-bold text-sm flex items-center gap-2.5 text-left anim-shake";
          } else {
            btn.classList.add("opacity-50");
          }
        });

        if (isCorrect) {
          playSfx("correct");
          celebrateConfetti();
          arenaStreak += 1;
          if (arenaStreak > gameState.bestStreak)
            gameState.bestStreak = arenaStreak;
          const starsGained =
            gameState.difficulty === "sd46"
              ? 3
              : gameState.difficulty === "sd13"
                ? 2
                : 1;
          awardStars(starsGained, true);
          markAnimalExplored(currentQuizAnimal.id);

          resBanner.className =
            "rounded-xl p-3 text-center bg-emerald-100 text-emerald-950 border border-emerald-400 anim-pop";
          resBanner.innerHTML = `<b>Benar! (+${starsGained} bintang)</b> — ${currentQuizAnimal.name} berasal dari Provinsi ${currentQuizAnimal.province}.`;
          speakText(
            `Benar! ${currentQuizAnimal.name} berasal dari Provinsi ${currentQuizAnimal.province}.`,
          );
        } else {
          playSfx("wrong");
          arenaStreak = 0;
          arenaHearts = arenaHearts > 1 ? arenaHearts - 1 : 5;

          resBanner.className =
            "rounded-xl p-3 text-center bg-rose-100 text-rose-950 border border-rose-400 anim-pop";
          resBanner.innerHTML = `<b>Belum tepat.</b> ${currentQuizAnimal.name} berasal dari Provinsi ${currentQuizAnimal.province}.`;
          speakText(
            `Belum tepat. ${currentQuizAnimal.name} berasal dari Provinsi ${currentQuizAnimal.province}.`,
          );
        }

        resBanner.classList.remove("hidden");
        updateExpeditionHUD();

        setTimeout(() => {
          expeditionStep += 1;
          initQuizMode();
        }, 2200);
      }

      // --- MODE 2: SUSUN NAMA ---
      let currentSpellAnimal = null;
      let spellTarget = "";
      let spellSlots = [];
      let spellPool = [];

      function initSpellMode() {
        let candidates = satwaNusantara;
        if (gameState.difficulty === "tk") {
          candidates = satwaNusantara.filter(
            (a) => a.simpleName.replace(/\s/g, "").length <= 7,
          );
        } else if (gameState.difficulty === "sd13") {
          candidates = satwaNusantara.filter(
            (a) => a.simpleName.replace(/\s/g, "").length <= 10,
          );
        }

        currentSpellAnimal =
          candidates[Math.floor(Math.random() * candidates.length)];
        spellTarget = currentSpellAnimal.simpleName.replace(/\s/g, "");

        document.getElementById("spellPhotoContainer").innerHTML =
          renderAnimalPhotoHTML(currentSpellAnimal, true);
        document.getElementById("spellOriginTag").textContent =
          `Asal: Provinsi ${currentSpellAnimal.province}`;
        document.getElementById("spellHabitatClue").textContent =
          currentSpellAnimal.fact;

        spellSlots = new Array(spellTarget.length).fill(null);

        let letters = spellTarget.split("");
        if (gameState.difficulty !== "tk") {
          const distractors = "AIUEOKLMNPRSTG";
          const extra = gameState.difficulty === "sd13" ? 2 : 4;
          for (let i = 0; i < extra; i++) {
            letters.push(
              distractors[Math.floor(Math.random() * distractors.length)],
            );
          }
        }

        spellPool = letters
          .map((char, idx) => ({ id: idx, char, used: false }))
          .sort(() => Math.random() - 0.5);

        renderSpellBoard();
        if (currentView === "arena" && activeGameMode === "spell") {
          speakSpellPrompt();
        }
      }

      function speakSpellPrompt() {
        if (!currentSpellAnimal) return;
        speakText(
          `Susun nama satwa dari ${currentSpellAnimal.province}. Namanya adalah ${currentSpellAnimal.simpleName}.`,
        );
      }

      function renderSpellBoard() {
        const ansEl = document.getElementById("spellAnswerSlots");
        const bankEl = document.getElementById("spellLetterBank");
        ansEl.innerHTML = "";
        bankEl.innerHTML = "";

        spellSlots.forEach((tile, idx) => {
          const btn = document.createElement("button");
          if (tile) {
            btn.className =
              "btn-tactile w-10 h-11 sm:w-11 sm:h-12 bg-emerald-700 text-white rounded-xl font-bold text-lg border border-emerald-900";
            btn.textContent = tile.char;
            btn.onclick = () => {
              playSfx("click");
              tile.used = false;
              spellSlots[idx] = null;
              renderSpellBoard();
            };
          } else {
            btn.className =
              "w-10 h-11 sm:w-11 sm:h-12 bg-amber-50 border-2 border-dashed border-amber-400 rounded-xl font-bold text-base text-amber-400";
            btn.textContent = "_";
          }
          ansEl.appendChild(btn);
        });

        spellPool.forEach((item) => {
          const btn = document.createElement("button");
          if (item.used) {
            btn.className =
              "w-10 h-11 sm:w-11 sm:h-12 bg-slate-100 text-slate-300 rounded-xl font-bold text-base border border-slate-200 cursor-not-allowed";
            btn.textContent = item.char;
            btn.disabled = true;
          } else {
            btn.className =
              "letter-tile w-10 h-11 sm:w-11 sm:h-12 rounded-xl font-bold text-lg";
            btn.textContent = item.char;
            btn.onclick = () => selectSpellLetter(item.id);
          }
          bankEl.appendChild(btn);
        });
      }

      function selectSpellLetter(tileId) {
        const emptyIdx = spellSlots.findIndex((x) => x === null);
        if (emptyIdx === -1) return;
        const tile = spellPool.find((t) => t.id === tileId);
        if (!tile || tile.used) return;

        playSfx("pop");
        tile.used = true;
        spellSlots[emptyIdx] = tile;
        renderSpellBoard();

        if (!spellSlots.includes(null)) {
          const word = spellSlots.map((t) => t.char).join("");
          if (word === spellTarget) {
            playSfx("correct");
            celebrateConfetti();
            arenaStreak += 1;
            if (arenaStreak > gameState.bestStreak)
              gameState.bestStreak = arenaStreak;
            awardStars(2, true);
            markAnimalExplored(currentSpellAnimal.id);
            updateExpeditionHUD();

            showToast(`Tepat! ${currentSpellAnimal.name} (+2 bintang)`);
            speakText(
              `Tepat! ${currentSpellAnimal.name} dari Provinsi ${currentSpellAnimal.province}.`,
            );

            setTimeout(() => {
              expeditionStep += 1;
              initSpellMode();
            }, 1900);
          } else {
            playSfx("wrong");
            const ansEl = document.getElementById("spellAnswerSlots");
            ansEl.classList.add("anim-shake");
            setTimeout(() => ansEl.classList.remove("anim-shake"), 400);
            showToast("Susunan huruf belum tepat, coba lagi.");
          }
        }
      }

      function clearSpellAnswer() {
        playSfx("click");
        spellSlots = new Array(spellTarget.length).fill(null);
        spellPool.forEach((t) => (t.used = false));
        renderSpellBoard();
      }

      function hintOneSpellLetter() {
        const emptyIdx = spellSlots.findIndex((x) => x === null);
        if (emptyIdx === -1) return;
        const needed = spellTarget[emptyIdx];
        const found = spellPool.find((t) => !t.used && t.char === needed);
        if (found) selectSpellLetter(found.id);
      }

      // --- MODE 3: COCOKKAN KARTU ---
      let memDeck = [];
      let memFlipped = [];
      let memMatchedPairs = 0;
      let memTotalPairs = 3;
      let memMoveCount = 0;
      let memLock = false;

      function initMemoryMode() {
        memTotalPairs =
          gameState.difficulty === "tk"
            ? 3
            : gameState.difficulty === "sd13"
              ? 4
              : 6;
        memMatchedPairs = 0;
        memMoveCount = 0;
        memFlipped = [];
        memLock = false;

        document.getElementById("memMatched").textContent = "0";
        document.getElementById("memTotal").textContent = memTotalPairs;
        document.getElementById("memMoves").textContent = "0";

        const chosen = [...satwaNusantara]
          .sort(() => Math.random() - 0.5)
          .slice(0, memTotalPairs);
        const rawCards = [];
        chosen.forEach((animal) => {
          rawCards.push({ pairId: animal.id, kind: "animal", animal });
          rawCards.push({ pairId: animal.id, kind: "province", animal });
        });

        memDeck = rawCards.sort(() => Math.random() - 0.5);
        const grid = document.getElementById("memoryCardsGrid");
        grid.innerHTML = "";

        memDeck.forEach((card, idx) => {
          const wrapper = document.createElement("div");
          wrapper.className = "perspective-1000 h-32 sm:h-36 cursor-pointer";
          wrapper.innerHTML = `
                    <div id="mcard-${idx}" class="relative w-full h-full transition-transform duration-400 transform-style-3d">
                        <div class="absolute inset-0 backface-hidden bg-emerald-900 hover:bg-emerald-800 text-amber-300 rounded-2xl border-2 border-amber-400/60 flex flex-col items-center justify-center p-2">
                            <i class="fa-solid fa-leaf text-xl mb-1"></i>
                            <span class="font-bold text-xs tracking-wide text-white">Kartu Satwa</span>
                        </div>
                        <div class="absolute inset-0 backface-hidden rotate-y-180 bg-white rounded-2xl border-2 ${card.kind === "animal" ? "border-amber-400" : "border-emerald-600"} shadow overflow-hidden flex flex-col justify-between">
                            ${
                              card.kind === "animal"
                                ? `
                                <div class="photo-frame h-22 sm:h-24 w-full">
                                    ${renderAnimalPhotoHTML(card.animal, false)}
                                </div>
                                <div class="p-1.5 text-center bg-amber-50">
                                    <span class="font-bold text-[11px] text-emerald-950 block truncate">${card.animal.name}</span>
                                </div>
                            `
                                : `
                                <div class="flex-1 flex flex-col items-center justify-center p-2 text-center bg-emerald-50">
                                    <span class="text-[10px] font-extrabold uppercase text-emerald-700 mb-0.5">Provinsi</span>
                                    <span class="font-bold text-xs sm:text-sm text-emerald-950 leading-tight">${card.animal.province}</span>
                                </div>
                            `
                            }
                        </div>
                    </div>
                `;
          wrapper.onclick = () => handleMemoryFlip(idx);
          grid.appendChild(wrapper);
        });
      }

      function handleMemoryFlip(idx) {
        if (memLock) return;
        const inner = document.getElementById(`mcard-${idx}`);
        if (!inner || inner.classList.contains("rotate-y-180")) return;

        playSfx("pop");
        inner.classList.add("rotate-y-180");
        memFlipped.push({ idx, card: memDeck[idx], inner });

        if (memFlipped.length === 2) {
          memLock = true;
          memMoveCount += 1;
          document.getElementById("memMoves").textContent = memMoveCount;

          const [a, b] = memFlipped;
          if (a.card.pairId === b.card.pairId) {
            playSfx("correct");
            memMatchedPairs += 1;
            document.getElementById("memMatched").textContent = memMatchedPairs;
            awardStars(1, true);
            markAnimalExplored(a.card.animal.id);
            speakText(
              `Cocok! ${a.card.animal.name} dari ${a.card.animal.province}.`,
            );
            memFlipped = [];
            memLock = false;

            if (memMatchedPairs === memTotalPairs) {
              setTimeout(() => {
                celebrateConfetti();
                awardStars(3, false);
                arenaStreak += 1;
                if (arenaStreak > gameState.bestStreak)
                  gameState.bestStreak = arenaStreak;
                updateExpeditionHUD();
                showToast("Semua pasangan cocok! Bonus +3 bintang.");
              }, 400);
            }
          } else {
            setTimeout(() => {
              playSfx("wrong");
              a.inner.classList.remove("rotate-y-180");
              b.inner.classList.remove("rotate-y-180");
              memFlipped = [];
              memLock = false;
            }, 950);
          }
        }
      }

      // --- MODE 4: DETEKTIF KILAT ---
      let detectiveTarget = null;
      let detectiveTimerInterval = null;
      let detectiveTimeLeft = 20;
      let detectivePoints = 0;
      let detectiveLocked = false;

      function initDetectiveMode() {
        clearInterval(detectiveTimerInterval);
        detectiveLocked = false;
        detectiveTimeLeft =
          gameState.difficulty === "tk"
            ? 30
            : gameState.difficulty === "sd13"
              ? 22
              : 16;
        const maxTime = detectiveTimeLeft;

        detectiveTarget =
          satwaNusantara[Math.floor(Math.random() * satwaNusantara.length)];
        document.getElementById("detectiveOriginBadge").textContent =
          `Wilayah: ${detectiveTarget.province} (${detectiveTarget.island})`;
        document.getElementById("detectiveClueHeading").textContent =
          `"${detectiveTarget.fact}"`;

        const distractors = satwaNusantara
          .filter((a) => a.id !== detectiveTarget.id)
          .sort(() => Math.random() - 0.5)
          .slice(0, 2);

        const candidates = [detectiveTarget, ...distractors].sort(
          () => Math.random() - 0.5,
        );
        const grid = document.getElementById("detectiveOptionsGrid");
        grid.innerHTML = "";

        candidates.forEach((animal) => {
          const btn = document.createElement("button");
          btn.className =
            "det-opt-btn surface-card rounded-2xl p-2.5 text-center cursor-pointer flex flex-col items-center";
          btn.innerHTML = `
                    <div class="photo-frame w-full h-28 sm:h-32 rounded-xl mb-2">
                        ${renderAnimalPhotoHTML(animal, false)}
                    </div>
                    <span class="font-bold text-sm text-emerald-950">${animal.name}</span>
                `;
          btn.onclick = () => submitDetectiveChoice(btn, animal);
          grid.appendChild(btn);
        });

        if (currentView === "arena" && activeGameMode === "detective") {
          speakDetectiveClue();
        }

        detectiveTimerInterval = setInterval(() => {
          detectiveTimeLeft -= 0.25;
          const pct = Math.max(0, (detectiveTimeLeft / maxTime) * 100);
          document.getElementById("detectiveTimerBar").style.width = `${pct}%`;
          document.getElementById("detectiveTimeText").textContent =
            `${Math.ceil(detectiveTimeLeft)}d`;

          if (detectiveTimeLeft <= 0) {
            clearInterval(detectiveTimerInterval);
            if (!detectiveLocked) {
              detectiveLocked = true;
              playSfx("wrong");
              showToast(`Waktu habis. Jawabannya: ${detectiveTarget.name}.`);
              setTimeout(() => initDetectiveMode(), 1800);
            }
          }
        }, 250);
      }

      function speakDetectiveClue() {
        if (!detectiveTarget) return;
        speakText(`${detectiveTarget.fact} Satwa apakah ini?`);
      }

      function submitDetectiveChoice(btnEl, chosenAnimal) {
        if (detectiveLocked) return;
        detectiveLocked = true;
        clearInterval(detectiveTimerInterval);

        const isCorrect = chosenAnimal.id === detectiveTarget.id;
        document.querySelectorAll(".det-opt-btn").forEach((b) => {
          if (b.textContent.includes(detectiveTarget.name)) {
            b.classList.add("border-emerald-600", "bg-emerald-50");
          } else if (b === btnEl && !isCorrect) {
            b.classList.add("border-rose-500", "bg-rose-50", "anim-shake");
          } else {
            b.classList.add("opacity-50");
          }
        });

        if (isCorrect) {
          playSfx("correct");
          celebrateConfetti();
          detectivePoints += 10;
          document.getElementById("detectiveScore").textContent =
            detectivePoints;
          arenaStreak += 1;
          if (arenaStreak > gameState.bestStreak)
            gameState.bestStreak = arenaStreak;
          awardStars(2, true);
          markAnimalExplored(detectiveTarget.id);
          updateExpeditionHUD();

          showToast(`Tepat! ${detectiveTarget.name} (+2 bintang)`);
          speakText(
            `Benar! Ini adalah ${detectiveTarget.name} dari Provinsi ${detectiveTarget.province}.`,
          );
        } else {
          playSfx("wrong");
          arenaStreak = 0;
          updateExpeditionHUD();
          showToast(`Kurang tepat. Jawabannya: ${detectiveTarget.name}.`);
        }

        setTimeout(() => {
          expeditionStep += 1;
          initDetectiveMode();
        }, 2000);
      }

      // =========================================================================
      // 9. ENSIKLOPEDIA 38 PROVINSI & MODAL PROFIL FOTO ASLI
      // =========================================================================
      let encySelectedIsland = "Semua";
      let activeModalAnimal = null;

      function renderEncyclopedia(list) {
        const grid = document.getElementById("encyGrid");
        const empty = document.getElementById("encyEmpty");
        grid.innerHTML = "";

        if (list.length === 0) {
          empty.classList.remove("hidden");
          return;
        }
        empty.classList.add("hidden");

        list.forEach((animal) => {
          const isExplored = gameState.explored.includes(animal.id);
          const card = document.createElement("div");
          card.onclick = () => openAnimalDetailModal(animal);
          card.className =
            "surface-card rounded-2xl overflow-hidden flex flex-col justify-between cursor-pointer";

          card.innerHTML = `
                    <div>
                        <div class="photo-frame h-40 w-full relative">
                            ${renderAnimalPhotoHTML(animal, true)}
                            ${
                              isExplored
                                ? `
                                <span class="absolute top-2 right-2 bg-emerald-600 text-white text-[10px] font-bold px-2 py-0.5 rounded-md">
                                    Dilihat
                                </span>
                            `
                                : ""
                            }
                        </div>
                        <div class="p-3.5 space-y-1">
                            <span class="inline-block bg-amber-100 text-amber-900 text-[11px] font-extrabold px-2 py-0.5 rounded">
                                ${animal.province}
                            </span>
                            <h3 class="text-base font-bold text-emerald-950 leading-snug">${animal.name}</h3>
                            <p class="text-xs text-slate-600 line-clamp-2 leading-relaxed">${animal.fact}</p>
                        </div>
                    </div>
                    <div class="px-3.5 pb-3.5">
                        <button type="button" onclick="event.stopPropagation(); openAnimalDetailModalById(${animal.id})"
                            class="btn-tactile w-full bg-emerald-50 hover:bg-emerald-700 text-emerald-900 hover:text-white py-2 rounded-xl font-bold text-xs border border-emerald-200 transition-colors">
                            <i class="fa-solid fa-volume-high mr-1"></i> Profil & Suara
                        </button>
                    </div>
                `;
          grid.appendChild(card);
        });
      }

      function setEncyIsland(island) {
        playSfx("click");
        encySelectedIsland = island;

        document.querySelectorAll(".ency-tab").forEach((btn) => {
          if (btn.dataset.island === island) {
            btn.className =
              "ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-800 text-white";
          } else {
            btn.className =
              "ency-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-50 text-emerald-900 border border-emerald-200";
          }
        });

        applyEncyclopediaFilter();
      }

      function applyEncyclopediaFilter() {
        const q = document
          .getElementById("encySearchInput")
          .value.trim()
          .toLowerCase();
        const clearBtn = document.getElementById("encyClearBtn");
        if (q.length > 0) clearBtn.classList.remove("hidden");
        else clearBtn.classList.add("hidden");

        const filtered = satwaNusantara.filter((a) => {
          const okIsland =
            encySelectedIsland === "Semua" || a.island === encySelectedIsland;
          const okQuery =
            a.name.toLowerCase().includes(q) ||
            a.province.toLowerCase().includes(q) ||
            a.habitat.toLowerCase().includes(q);
          return okIsland && okQuery;
        });

        renderEncyclopedia(filtered);
      }

      function clearEncySearch() {
        playSfx("click");
        document.getElementById("encySearchInput").value = "";
        applyEncyclopediaFilter();
      }

      function openRandomEncyclopediaAnimal() {
        playSfx("click");
        const rnd =
          satwaNusantara[Math.floor(Math.random() * satwaNusantara.length)];
        openAnimalDetailModal(rnd);
      }

      function openAnimalDetailModalById(id) {
        const found = satwaNusantara.find((a) => a.id === id);
        if (found) openAnimalDetailModal(found);
      }

      function openAnimalDetailModal(animal) {
        playSfx("pop");
        activeModalAnimal = animal;
        markAnimalExplored(animal.id);
        if (currentView === "encyclopedia") applyEncyclopediaFilter();

        const modal = document.getElementById("animalDetailModal");
        document.getElementById("modalPhotoBox").innerHTML = `
                ${renderAnimalPhotoHTML(animal, true)}
                <button onclick="closeDetailModal()" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-black/70 hover:bg-rose-600 text-white text-sm flex items-center justify-center transition">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <span class="absolute bottom-2.5 left-3 bg-black/70 text-amber-200 text-[11px] font-bold px-2.5 py-0.5 rounded-md">
                    Kepulauan ${animal.island}
                </span>
            `;

        document.getElementById("modalProvTag").textContent =
          `Provinsi ${animal.province}`;
        document.getElementById("modalTitle").textContent = animal.name;
        document.getElementById("modalLatin").textContent = animal.scientific;
        document.getElementById("modalConservation").textContent =
          animal.status;
        document.getElementById("modalHabitat").textContent =
          ` ${animal.habitat}`;
        document.getElementById("modalFactText").textContent = animal.fact;
        document.getElementById("modalPhotoCredit").textContent =
          `Sumber foto: ${animal.credit}`;

        modal.classList.remove("hidden");
        modal.classList.add("flex");

        speakActiveModalAnimal();
      }

      function speakActiveModalAnimal() {
        if (!activeModalAnimal) return;
        const a = activeModalAnimal;
        speakText(
          `${a.name}, berasal dari Provinsi ${a.province}. Habitatnya di ${a.habitat}. ${a.fact}`,
        );
      }

      function closeDetailModal() {
        playSfx("click");
        const modal = document.getElementById("animalDetailModal");
        modal.classList.add("hidden");
        modal.classList.remove("flex");
        if ("speechSynthesis" in window) window.speechSynthesis.cancel();
      }

      // =========================================================================
      // 10. RENDER KOLEKSI LENCANA
      // =========================================================================
      function renderBadgesView() {
        updateGlobalStatsUI();
        const grid = document.getElementById("badgesGrid");
        grid.innerHTML = "";

        badgesCatalog.forEach((badge) => {
          const unlocked = badge.check(gameState);
          const card = document.createElement("div");
          card.className = `rounded-2xl p-4 border-2 flex items-center gap-3.5 ${
            unlocked
              ? "bg-amber-50/70 border-amber-400"
              : "bg-slate-100 border-slate-200 opacity-65"
          }`;

          card.innerHTML = `
                    <div class="w-12 h-12 rounded-xl ${unlocked ? "bg-amber-400 text-emerald-950" : "bg-slate-300 text-slate-500"} flex items-center justify-center text-xl shrink-0">
                        <i class="fa-solid ${unlocked ? badge.icon : "fa-lock"}"></i>
                    </div>
                    <div>
                        <span class="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded ${unlocked ? "bg-emerald-100 text-emerald-900" : "bg-slate-200 text-slate-600"}">
                            ${unlocked ? "Terbuka" : "Terkunci"}
                        </span>
                        <h4 class="font-bold text-sm sm:text-base text-slate-900 mt-0.5">${badge.title}</h4>
                        <p class="text-xs text-slate-600">${badge.desc}</p>
                    </div>
                `;
          grid.appendChild(card);
        });
      }

      // =========================================================================
      // 11. INISIALISASI
      // =========================================================================
      window.addEventListener("DOMContentLoaded", () => {
        updateGlobalStatsUI();
        selectDifficulty(gameState.difficulty || "tk", false);
        initHomeVisuals();
        renderEncyclopedia(satwaNusantara);
        renderBadgesView();
        prefetchAllSpeciesPhotos();
      });
    </script>
  </body>
</html>
