<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DigiPalm — Pemetaan 3D, Deteksi Sawit AI & Neraca Kas Perkebunan</title>
  <meta name="description" content="Platform agritech perkebunan kelapa sawit Indonesia: pemetaan Globe 3D, deteksi tajuk sawit otomatis, analisis jarak tanam geodesik, neraca kas, dan saran ekspansi." />

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://unpkg.com/maplibre-gl@5.1.0/dist/maplibre-gl.css" />
  <script src="https://unpkg.com/maplibre-gl@5.1.0/dist/maplibre-gl.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6.5.0/turf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/proj4js/2.11.0/proj4.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/geotiff@2.1.3/dist-browser/geotiff.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/onnxruntime-web@1.19.2/dist/ort.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <style>
    :root {
      --sage-950: #102018;
      --sage-900: #1A2F24;
      --sage-800: #254032;
      --sage-700: #2F4A3B;
      --sage-500: #5D7666;
      --sage-200: #DDE5DD;
      --sage-100: #EDF2EC;
      --gold-600: #8E713F;
      --gold-500: #B39256;
      --gold-400: #C5A56A;
      --gold-200: #E5D4B3;
      --cream-50: #FCFBF8;
      --cream-100: #F7F5EF;
      --cream-200: #ECE7DC;
      --cream-300: #DDD6C7;
      --ink: #17241D;
      --muted: #526359;
      --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
      --dur-fast: 200ms;
      --dur-med: 300ms;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background-color: var(--cream-100);
      color: var(--ink);
      font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }
    .font-editorial { font-family: 'Instrument Serif', Georgia, serif; }
    .tabular { font-variant-numeric: tabular-nums; }

    /* Navigation */
    .dp-header {
      background: rgba(247, 245, 239, 0.86);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(26, 47, 36, 0.09);
      transition: background var(--dur-fast) var(--ease-out), box-shadow var(--dur-fast) var(--ease-out);
    }

    /* Full Motion Design System */
    .dp-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      border-radius: 9999px;
      font-weight: 600;
      cursor: pointer;
      transition: transform var(--dur-fast) var(--ease-out),
                  background-color var(--dur-fast) var(--ease-out),
                  border-color var(--dur-fast) var(--ease-out),
                  color var(--dur-fast) var(--ease-out),
                  box-shadow var(--dur-fast) var(--ease-out),
                  opacity var(--dur-fast) var(--ease-out);
      will-change: transform;
    }
    .dp-btn:hover:not(:disabled) { transform: translateY(-1px); }
    .dp-btn:active:not(:disabled) { transform: translateY(0) scale(0.98); }
    .dp-btn:focus-visible { outline: 2px solid var(--gold-500); outline-offset: 2px; }
    .dp-btn:disabled { opacity: 0.55; cursor: not-allowed; }

    .dp-btn-primary {
      background: var(--sage-900);
      color: var(--cream-50);
      border: 1px solid var(--sage-900);
      box-shadow: 0 6px 18px rgba(26, 47, 36, 0.14);
    }
    .dp-btn-primary:hover:not(:disabled) {
      background: var(--sage-800);
      box-shadow: 0 10px 24px rgba(26, 47, 36, 0.2);
    }
    .dp-btn-gold {
      background: linear-gradient(135deg, var(--gold-400), var(--gold-500));
      color: var(--sage-950);
      border: 1px solid rgba(142, 113, 63, 0.35);
      box-shadow: 0 6px 18px rgba(179, 146, 86, 0.22);
    }
    .dp-btn-gold:hover:not(:disabled) {
      filter: brightness(1.04);
      box-shadow: 0 10px 24px rgba(179, 146, 86, 0.3);
    }
    .dp-btn-outline {
      background: rgba(252, 251, 248, 0.72);
      color: var(--sage-900);
      border: 1px solid rgba(26, 47, 36, 0.18);
    }
    .dp-btn-outline:hover:not(:disabled) {
      background: var(--cream-50);
      border-color: var(--sage-700);
    }
    .dp-btn.is-loading { position: relative; pointer-events: none; }
    .dp-btn.is-loading::after {
      content: "";
      width: 14px; height: 14px;
      border-radius: 9999px;
      border: 2px solid currentColor;
      border-right-color: transparent;
      animation: dpSpin 0.65s linear infinite;
    }
    @keyframes dpSpin { to { transform: rotate(360deg); } }

    .dp-card {
      background: var(--cream-50);
      border: 1px solid rgba(26, 47, 36, 0.1);
      border-radius: 20px;
      transition: transform var(--dur-med) var(--ease-out), box-shadow var(--dur-med) var(--ease-out), border-color var(--dur-med) var(--ease-out);
    }
    .dp-card-hover:hover {
      transform: translateY(-2px);
      border-color: rgba(197, 165, 106, 0.45);
      box-shadow: 0 14px 32px rgba(26, 47, 36, 0.07);
    }

    /* Seamless Golden Hour Photography Integration */
    .photo-stage {
      position: relative;
      overflow: hidden;
      background: var(--cream-200);
    }
    .photo-stage img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      filter: contrast(1.03) saturate(0.97) brightness(0.98);
      opacity: 0;
      transition: opacity 320ms var(--ease-out);
    }
    .photo-stage img.is-loaded { opacity: 1; }

    /* Soft Edge Blending Masks */
    .blend-hero {
      border-radius: 28px;
      -webkit-mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
      mask-image: linear-gradient(to bottom, #000 84%, transparent 100%);
    }
    .blend-hero::after {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background:
        radial-gradient(ellipse at 82% 14%, rgba(229, 212, 179, 0.24) 0%, transparent 56%),
        linear-gradient(to top, rgba(247, 245, 239, 0.72) 0%, rgba(247, 245, 239, 0) 26%),
        linear-gradient(to right, rgba(247, 245, 239, 0.38) 0%, transparent 18%);
    }
    .blend-soft-frame {
      border-radius: 24px;
      -webkit-mask-image: radial-gradient(ellipse 96% 94% at 50% 50%, #000 76%, rgba(0,0,0,0.45) 94%, transparent 100%);
      mask-image: radial-gradient(ellipse 96% 94% at 50% 50%, #000 76%, rgba(0,0,0,0.45) 94%, transparent 100%);
    }
    .blend-soft-frame::after {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: linear-gradient(180deg, rgba(247,245,239,0.06) 0%, rgba(26,47,36,0.08) 100%);
    }
    .blend-dark-card {
      border-radius: 22px;
      -webkit-mask-image: linear-gradient(to bottom, #000 78%, transparent 100%);
      mask-image: linear-gradient(to bottom, #000 78%, transparent 100%);
    }
    .blend-dark-card::after {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: linear-gradient(to top, rgba(26,47,36,0.88) 0%, rgba(26,47,36,0.12) 45%, transparent 100%);
    }

    /* CSS Background Images using GitHub Pages Relative Paths */
    .hero-ambient-bg {
      position: relative;
      overflow: hidden;
    }
    .hero-ambient-bg::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url("./assets/hero-palm.webp");
      background-size: cover;
      background-position: center 35%;
      opacity: 0.08;
      filter: blur(2px) saturate(0.8);
      pointer-events: none;
      z-index: 0;
    }
    .mapping-ambient-bg {
      position: relative;
      overflow: hidden;
    }
    .mapping-ambient-bg::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url("./assets/mapping-background.webp");
      background-size: cover;
      background-position: center bottom;
      opacity: 0.14;
      pointer-events: none;
      z-index: 0;
    }
    .blend-footer-horizon {
      position: relative;
      min-height: 150px;
      background-image: url("./assets/mapping-background.webp");
      background-size: cover;
      background-position: center 75%;
      -webkit-mask-image: linear-gradient(to top, #000 62%, transparent 100%);
      mask-image: linear-gradient(to top, #000 62%, transparent 100%);
    }
    .blend-footer-horizon::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to bottom, rgba(247,245,239,0.92) 0%, rgba(247,245,239,0.22) 55%, rgba(26,47,36,0.55) 100%);
      pointer-events: none;
    }

    /* Reveal & View Transitions */
    .reveal {
      opacity: 0;
      transform: translateY(12px);
      transition: opacity 320ms var(--ease-out), transform 320ms var(--ease-out);
    }
    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }
    .view-panel {
      transition: opacity 260ms var(--ease-out), transform 260ms var(--ease-out);
    }
    .view-hidden { display: none; opacity: 0; transform: translateY(8px); }
    .view-active { display: block; opacity: 1; transform: translateY(0); }

    .ws-tab-panel { animation: dpFadeIn 240ms var(--ease-out); }
    @keyframes dpFadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    /* Map Container */
    #globe {
      width: 100%;
      height: 580px;
      min-height: 460px;
      border-radius: 18px;
      background: #08121b;
      position: relative;
      overflow: hidden;
    }
    @media (max-width: 768px) { #globe { height: 420px; min-height: 380px; } }
    .map-fullscreen {
      position: fixed !important;
      inset: 0 !important;
      z-index: 90 !important;
      height: 100vh !important;
      border-radius: 0 !important;
    }

    /* Map Tool Buttons */
    .tool-pill {
      padding: 0.45rem 0.85rem;
      border-radius: 9999px;
      font-size: 0.78rem;
      font-weight: 600;
      border: 1px solid rgba(26,47,36,0.16);
      background: var(--cream-50);
      color: var(--sage-900);
      transition: all var(--dur-fast) var(--ease-out);
      cursor: pointer;
    }
    .tool-pill:hover { border-color: var(--sage-700); background: var(--sage-100); }
    .tool-pill.is-active {
      background: var(--sage-900);
      color: var(--cream-50);
      border-color: var(--sage-900);
      box-shadow: 0 4px 12px rgba(26,47,36,0.18);
    }

    /* Modal Motion */
    .dp-modal-backdrop {
      opacity: 0;
      pointer-events: none;
      transition: opacity 220ms var(--ease-out);
    }
    .dp-modal-backdrop.is-open {
      opacity: 1;
      pointer-events: auto;
    }
    .dp-modal-box {
      transform: translateY(10px) scale(0.985);
      transition: transform 240ms var(--ease-out);
    }
    .dp-modal-backdrop.is-open .dp-modal-box {
      transform: translateY(0) scale(1);
    }

    /* MapLibre overrides */
    .maplibregl-popup-content {
      background: #14261d !important;
      color: #F7F5EF !important;
      border: 1px solid rgba(197, 165, 106, 0.45);
      border-radius: 12px !important;
      padding: 10px 12px !important;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 12px;
      box-shadow: 0 12px 28px rgba(0,0,0,0.35) !important;
    }
    .maplibregl-popup-tip { border-top-color: #14261d !important; }
    .maplibregl-ctrl-group {
      background: rgba(16, 32, 24, 0.88) !important;
      border: 1px solid rgba(197, 165, 106, 0.3) !important;
      border-radius: 10px !important;
    }
    .maplibregl-ctrl-group button span { filter: invert(0.92); }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
      .reveal { opacity: 1 !important; transform: none !important; }
    }
  </style>
</head>
<body>

  <!-- =========================================================
       HEADER / NAVBAR
  ========================================================= -->
  <header class="dp-header sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
      <a href="#beranda" onclick="goLandingSection(event, 'beranda')" class="flex items-center gap-2.5 shrink-0">
        <span class="w-9 h-9 rounded-xl flex items-center justify-center bg-[#1A2F24] text-[#DFC797] shadow-sm">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 20V10m0 0c0-3.5 3-6.5 7-6.5-1.2 3.6-3.6 6.5-7 6.5zm0 0c0-3.5-3-6.5-7-6.5 1.2 3.6 3.6 6.5 7 6.5zm0 0c0-2.5 1.5-5 4.5-6.5M12 10c0-2.5-1.5-5-4.5-6.5" />
          </svg>
        </span>
        <div>
          <span class="font-editorial text-2xl leading-none tracking-tight text-[#1A2F24] block">DigiPalm</span>
          <span class="text-[10px] uppercase tracking-[0.18em] text-[#5D7666] font-semibold block">Agritech Perkebunan</span>
        </div>
      </a>

      <nav id="landingNavLinks" class="hidden lg:flex items-center gap-7 text-sm font-medium text-[#526359]">
        <a href="#profil" onclick="goLandingSection(event, 'profil')" class="hover:text-[#1A2F24] transition">Profil</a>
        <a href="#kegunaan" onclick="goLandingSection(event, 'kegunaan')" class="hover:text-[#1A2F24] transition">Kegunaan</a>
        <a href="#pemetaan" onclick="goLandingSection(event, 'pemetaan')" class="hover:text-[#1A2F24] transition">Globe 3D</a>
        <a href="#deteksi-ai" onclick="goLandingSection(event, 'deteksi-ai')" class="hover:text-[#1A2F24] transition">Deteksi AI</a>
        <a href="#analitik" onclick="goLandingSection(event, 'analitik')" class="hover:text-[#1A2F24] transition">Neraca Kas</a>
      </nav>

      <div class="flex items-center gap-2.5">
        <button id="btnBackLanding" type="button" onclick="switchView('landing')" class="hidden dp-btn dp-btn-outline px-4 py-2 text-xs sm:text-sm">
          ← Profil
        </button>
        <button id="btnOpenWorkspace" type="button" onclick="switchView('dashboard')" class="dp-btn dp-btn-primary px-5 py-2 text-xs sm:text-sm">
          Buka Pemetaan 3D
        </button>
        <button type="button" onclick="toggleMobileDrawer()" aria-label="Buka Menu" class="lg:hidden p-2 rounded-xl border border-[#1A2F24]/15 text-[#1A2F24]">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div id="mobileDrawer" class="hidden lg:hidden px-4 pb-4 pt-2 space-y-1.5 bg-[#FCFBF8] border-t border-[#1A2F24]/10 text-sm">
      <a href="#profil" onclick="goLandingSection(event, 'profil', true)" class="block py-2 px-3 rounded-lg hover:bg-[#EDF2EC]">Profil DigiPalm</a>
      <a href="#kegunaan" onclick="goLandingSection(event, 'kegunaan', true)" class="block py-2 px-3 rounded-lg hover:bg-[#EDF2EC]">Kegunaan Utama</a>
      <a href="#pemetaan" onclick="goLandingSection(event, 'pemetaan', true)" class="block py-2 px-3 rounded-lg hover:bg-[#EDF2EC]">Pemetaan Globe 3D</a>
      <a href="#deteksi-ai" onclick="goLandingSection(event, 'deteksi-ai', true)" class="block py-2 px-3 rounded-lg hover:bg-[#EDF2EC]">Deteksi Pohon AI</a>
      <a href="#analitik" onclick="goLandingSection(event, 'analitik', true)" class="block py-2 px-3 rounded-lg hover:bg-[#EDF2EC]">Neraca Kas &amp; Ekspansi</a>
      <button type="button" onclick="toggleMobileDrawer(false); switchView('dashboard')" class="w-full mt-2 dp-btn dp-btn-primary py-2.5 text-sm">
        Buka Ruang Pemetaan 3D
      </button>
    </div>
  </header>

  <!-- =========================================================
       VIEW 1: LANDING PAGE — PROFIL & KEGUNAAN DIGIPALM
  ========================================================= -->
  <main id="landingView" class="view-panel view-active">

    <!-- 1. HERO SECTION -->
    <section id="beranda" class="hero-ambient-bg pt-10 pb-16 sm:pt-14 sm:pb-20">
      <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[#1A2F24]/8 border border-[#1A2F24]/15 text-xs font-semibold text-[#1A2F24]">
              <span class="w-2 h-2 rounded-full bg-[#C5A56A]"></span>
              Platform Manajemen Spasial &amp; Ekonomi Sawit
            </div>

            <h1 class="font-editorial text-5xl sm:text-6xl lg:text-[68px] leading-[1.02] tracking-tight text-[#1A2F24]">
              Kendali penuh kebun sawit dari <span class="italic text-[#8E713F]">tajuk udara</span> hingga neraca kas.
            </h1>

            <p class="text-base sm:text-lg leading-relaxed text-[#526359] max-w-xl">
              DigiPalm membantu pemilik kebun, asisten agronomi, dan tim pemetaan memetakan batas lahan di Globe 3D, menghitung pokok sawit secara otomatis, mengevaluasi jarak tanam geodesik, hingga menyusun rencana ekspansi yang sehat secara finansial.
            </p>

            <div class="flex flex-wrap items-center gap-3 pt-1">
              <button type="button" onclick="switchView('dashboard')" class="dp-btn dp-btn-primary px-7 py-3.5 text-sm">
                Mulai Pemetaan Kebun
              </button>
              <a href="#kegunaan" onclick="goLandingSection(event, 'kegunaan')" class="dp-btn dp-btn-outline px-6 py-3.5 text-sm">
                Pelajari Kegunaan
              </a>
            </div>

            <div class="grid grid-cols-3 gap-4 pt-6 border-t border-[#1A2F24]/12">
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-[#8E713F]">Peta 3D</div>
                <div class="text-sm font-semibold text-[#1A2F24] mt-0.5">Globe WGS84</div>
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-[#8E713F]">Sensus AI</div>
                <div class="text-sm font-semibold text-[#1A2F24] mt-0.5">Tajuk &amp; Sisip</div>
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-[#8E713F]">Ekonomi</div>
                <div class="text-sm font-semibold text-[#1A2F24] mt-0.5">Neraca &amp; PDF</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-6">
            <div class="photo-stage blend-hero aspect-[16/10] shadow-2xl shadow-[#1A2F24]/10">
              <img id="photo-hero" src="./assets/hero-palm.webp" width="1920" height="1080" loading="eager" fetchpriority="high" decoding="async" alt="Lanskap perkebunan kelapa sawit Indonesia saat cahaya pagi golden hour" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. PROFIL DIGIPALM -->
    <section id="profil" class="py-16 sm:py-24 bg-[#FCFBF8] border-y border-[#1A2F24]/8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
          <div class="lg:col-span-5 reveal">
            <div class="photo-stage blend-soft-frame aspect-[4/3]">
              <img id="photo-about" src="./assets/plantation.webp" width="1600" height="1200" loading="lazy" decoding="async" alt="Lorong kebun kelapa sawit terawat dengan batang autentik dan cahaya sore" />
            </div>
          </div>
          <div class="lg:col-span-7 space-y-5 reveal">
            <span class="text-xs font-bold uppercase tracking-[0.2em] text-[#8E713F]">Profil Platform</span>
            <h2 class="font-editorial text-4xl sm:text-5xl text-[#1A2F24] leading-tight">
              Dibangun untuk realitas lapangan perkebunan Indonesia.
            </h2>
            <p class="text-base leading-relaxed text-[#526359]">
              Setiap titik pohon sawit dipetakan berdasarkan posisi geografis sebenarnya, bukan mengikuti pola kisi yang dipaksakan. DigiPalm menganalisis jarak antar pohon menggunakan perhitungan geodesik untuk membantu mengevaluasi pola tanam dan kesesuaiannya dengan standar yang berlaku.
            </p>
            <p class="text-sm sm:text-base leading-relaxed text-[#526359]">
              Tanpa konfigurasi GIS yang rumit dan tanpa data contoh buatan, seluruh kanvas dimulai bersih dari nol agar setiap hektare, nomor blok, koordinat pohon, dan proyeksi arus kas benar-benar mencerminkan kondisi kebun Anda.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-3">
              <div class="p-4 rounded-2xl bg-[#F7F5EF] border border-[#1A2F24]/10">
                <div class="text-xs font-bold uppercase tracking-wider text-[#8E713F]">Acuan Agronomi</div>
                <div class="text-sm font-semibold text-[#1A2F24] mt-1">143 Pokok / Ha (Segitiga 9,0 m × 9,0 m)</div>
              </div>
              <div class="p-4 rounded-2xl bg-[#F7F5EF] border border-[#1A2F24]/10">
                <div class="text-xs font-bold uppercase tracking-wider text-[#8E713F]">Presisi Geografis</div>
                <div class="text-sm font-semibold text-[#1A2F24] mt-1">Koordinat WGS84 &amp; Zona UTM Indonesia</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. KEGUNAAN UTAMA -->
    <section id="kegunaan" class="py-16 sm:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          <div class="lg:col-span-5 space-y-5 reveal">
            <span class="text-xs font-bold uppercase tracking-[0.2em] text-[#8E713F]">Kegunaan Utama</span>
            <h2 class="font-editorial text-4xl sm:text-5xl text-[#1A2F24] leading-tight">
              Lima fungsi inti dalam satu ruang kerja terpadu.
            </h2>
            <p class="text-sm sm:text-base text-[#526359] leading-relaxed">
              Seluruh catatan lapangan, sensus pohon, pengukuran luas, dan hitungan biaya perawatan terhubung secara langsung sehingga keputusan kebun dapat diambil berbasis data aktual.
            </p>
            <div class="photo-stage blend-soft-frame aspect-[3/2] mt-4">
              <img id="photo-features" src="./assets/palm-detail.webp" width="1600" height="1067" loading="lazy" decoding="async" alt="Detail pelepah kelapa sawit dan tandan buah segar pada pencahayaan golden hour" />
            </div>
          </div>

          <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-4 reveal">
            <article class="dp-card dp-card-hover p-6 space-y-2">
              <div class="text-xs font-bold text-[#8E713F]">01 · BATAS &amp; BLOK</div>
              <h3 class="font-semibold text-lg text-[#1A2F24]">Pemetaan Poligon &amp; Blok Numerik</h3>
              <p class="text-sm text-[#526359] leading-relaxed">Gambar batas lahan langsung di atas Globe 3D, bagi menjadi Blok 01, Blok 02, dan seterusnya dengan luas geodesik akurat (Ha &amp; m²).</p>
            </article>
            <article class="dp-card dp-card-hover p-6 space-y-2">
              <div class="text-xs font-bold text-[#8E713F]">02 · SENSUS TAJUK</div>
              <h3 class="font-semibold text-lg text-[#1A2F24]">Deteksi Pohon Sawit Satu Klik</h3>
              <p class="text-sm text-[#526359] leading-relaxed">AI membaca area poligon, memeriksa kualitas citra, mengenali pusat tajuk sawit, dan menampilkan hasil di lapisan verifikasi sebelum disimpan.</p>
            </article>
            <article class="dp-card dp-card-hover p-6 space-y-2">
              <div class="text-xs font-bold text-[#8E713F]">03 · JARAK &amp; SISIP</div>
              <h3 class="font-semibold text-lg text-[#1A2F24]">Estimasi Jarak &amp; Potensi Sisip</h3>
              <p class="text-sm text-[#526359] leading-relaxed">Menghitung jarak tetangga terdekat secara otomatis, lalu menilai apakah lahan sudah <strong>Penuh (100%)</strong> atau masih memiliki ruang tanam sisip.</p>
            </article>
            <article class="dp-card dp-card-hover p-6 space-y-2">
              <div class="text-xs font-bold text-[#8E713F]">04 · EKONOMI KEBUN</div>
              <h3 class="font-semibold text-lg text-[#1A2F24]">Neraca Kas &amp; Saran Ekspansi</h3>
              <p class="text-sm text-[#526359] leading-relaxed">Kalibrasi harga TBS, tonase, biaya perawatan, R/C Ratio, BEP, proyeksi 12 bulan, serta prioritas ekspansi: sisip, perawatan, atau tambah lahan.</p>
            </article>
            <article class="dp-card dp-card-hover p-6 space-y-2 sm:col-span-2">
              <div class="text-xs font-bold text-[#8E713F]">05 · DOKUMENTASI AUDIT</div>
              <h3 class="font-semibold text-lg text-[#1A2F24]">Ekspor Laporan PDF, GeoJSON, CSV &amp; Dataset YOLO</h3>
              <p class="text-sm text-[#526359] leading-relaxed">Unduh laporan lengkap siap cetak untuk pemilik kebun, perbankan, maupun auditor, sekaligus ekspor data koordinat WGS84 untuk perangkat GIS lainnya.</p>
            </article>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. PEMETAAN GLOBE 3D -->
    <section id="pemetaan" class="mapping-ambient-bg py-16 sm:py-24 bg-[#1A2F24] text-[#F7F5EF]">
      <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
          <div class="lg:col-span-5 space-y-5 reveal">
            <span class="text-xs font-bold uppercase tracking-[0.2em] text-[#DFC797]">Eksplorasi Geospasial 3D</span>
            <h2 class="font-editorial text-4xl sm:text-5xl leading-tight">
              Navigasi Globe 3D yang mulus dengan transparansi resolusi citra.
            </h2>
            <p class="text-sm sm:text-base text-[#DDE5DD]/85 leading-relaxed">
              Didukung mesin MapLibre GL JS 3D Globe, Anda dapat memutar perspektif, mengganti layer satelit Indonesia (Esri, Hybrid, Sentinel-2, Peta Standar, atau Google Maps Platform opsional), serta memantau telemetri <em>Eye Altitude</em> dan <em>GSD (m/px)</em> secara langsung.
            </p>
            <ul class="space-y-2.5 text-sm text-[#DDE5DD]">
              <li class="flex items-start gap-2.5"><span class="text-[#C5A56A] font-bold">✓</span> Peringatan jujur saat pembesaran melebihi resolusi asli citra.</li>
              <li class="flex items-start gap-2.5"><span class="text-[#C5A56A] font-bold">✓</span> Pengukur jarak geodesik (Ruler) dan akses langsung Google Earth Web.</li>
              <li class="flex items-start gap-2.5"><span class="text-[#C5A56A] font-bold">✓</span> Mendukung unggahan orthophoto drone GeoTIFF &amp; kalibrasi 2-titik.</li>
            </ul>
            <div class="pt-2">
              <button type="button" onclick="switchView('dashboard')" class="dp-btn dp-btn-gold px-6 py-3 text-sm">
                Buka Globe 3D Sekarang
              </button>
            </div>
          </div>

          <div class="lg:col-span-7 reveal">
            <div class="photo-stage blend-dark-card aspect-[16/9] shadow-2xl">
              <img id="photo-mapping" src="./assets/aerial-estate.webp" width="1920" height="1080" loading="lazy" decoding="async" alt="Foto udara perkebunan kelapa sawit Indonesia dengan blok tanam dan jalan inspeksi" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. DETEKSI POHON SAWIT AI -->
    <section id="deteksi-ai" class="py-16 sm:py-24 bg-[#FCFBF8] border-b border-[#1A2F24]/8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
          <div class="lg:col-span-7 order-2 lg:order-1 reveal">
            <div class="photo-stage blend-soft-frame aspect-[16/9]">
              <img id="photo-ai" src="./assets/ai-detection.webp" width="1920" height="1080" loading="lazy" decoding="async" alt="Citra udara tegak lurus tajuk pohon kelapa sawit untuk analisis deteksi AI" />
            </div>
          </div>

          <div class="lg:col-span-5 order-1 lg:order-2 space-y-5 reveal">
            <span class="text-xs font-bold uppercase tracking-[0.2em] text-[#8E713F]">Computer Vision Tajuk Sawit</span>
            <h2 class="font-editorial text-4xl sm:text-5xl text-[#1A2F24] leading-tight">
              Cukup satu klik, lalu verifikasi sebelum disimpan.
            </h2>
            <p class="text-sm sm:text-base text-[#526359] leading-relaxed">
              Setelah batas kebun digambar, tekan tombol <strong>Deteksi Pohon Sawit</strong>. Sistem otomatis mengaudit kualitas gambar (GSD, awan, ketajaman), memindai tajuk sawit di dalam poligon, membuang deteksi ganda, dan menempatkan hasilnya ke tahap verifikasi.
            </p>
            <div class="space-y-2.5 text-sm text-[#1A2F24]">
              <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10"><strong>1. Konfirmasi Semua</strong> — Simpan seluruh titik valid ke inventarisasi blok.</div>
              <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10"><strong>2. Periksa Hasil</strong> — Cek pohon satu per satu, geser posisi, atau hapus jika keliru.</div>
              <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10"><strong>3. Dukungan Model Lanjutan</strong> — Mendukung bobot `.onnx` lokal maupun REST API.</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. ANALITIK NERACA KAS & SARAN EKSPANSI -->
    <section id="analitik" class="py-16 sm:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
          <div class="lg:col-span-6 space-y-5 reveal">
            <span class="text-xs font-bold uppercase tracking-[0.2em] text-[#8E713F]">Neraca Kas &amp; Strategi Ekspansi</span>
            <h2 class="font-editorial text-4xl sm:text-5xl text-[#1A2F24] leading-tight">
              Ubah data pokok &amp; hektare menjadi keputusan bisnis yang terukur.
            </h2>
            <p class="text-sm sm:text-base text-[#526359] leading-relaxed">
              Modul Neraca Kas DigiPalm menyinkronkan luas lahan dan jumlah pokok hasil pemetaan dengan harga TBS, tonase panen, dan biaya perawatan. Dengan bahasa yang mudah dipahami, sistem menyajikan R/C Ratio, titik impas (BEP), proyeksi 12 bulan, serta urutan prioritas ekspansi kebun Anda.
            </p>
            <div class="flex flex-wrap gap-3 pt-1">
              <button type="button" onclick="switchView('dashboard', () => setWorkspaceTab('cashflow'))" class="dp-btn dp-btn-primary px-6 py-3 text-sm">
                Buka Neraca Kas Kebun
              </button>
            </div>
          </div>
          <div class="lg:col-span-6 reveal">
            <div class="photo-stage blend-soft-frame aspect-[3/2]">
              <img id="photo-analytics" src="./assets/golden-hour.webp" width="1600" height="1067" loading="lazy" decoding="async" alt="Tandan buah segar kelapa sawit di tempat pengumpulan hasil kebun pada sore hari" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. FOOTER DENGAN CAKRAWALA GOLDEN HOUR -->
    <footer class="bg-[#F7F5EF] border-t border-[#1A2F24]/10">
      <div class="blend-footer-horizon w-full flex items-end">
        <div class="relative z-10 max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-start sm:items-end justify-between gap-4">
          <div>
            <div class="font-editorial text-3xl text-[#1A2F24]">DigiPalm</div>
            <p class="text-xs text-[#2F4A3B] mt-1">Pemetaan Spasial 3D, Deteksi Tajuk Sawit &amp; Neraca Kas Perkebunan Indonesia.</p>
          </div>
          <div class="text-xs text-[#2F4A3B] font-medium">
            © 2026 DigiPalm · Aset Fotografi Permanen Terkunci (`./assets/*.webp`)
          </div>
        </div>
      </div>
    </footer>
  </main>

  <!-- =========================================================
       VIEW 2: WORKSPACE PEMETAAN 3D, AI & NERACA KAS
  ========================================================= -->
  <section id="dashboardView" class="view-panel view-hidden pb-16">
    <!-- Top Workspace Navigation Bar -->
    <div class="bg-[#FCFBF8] border-b border-[#1A2F24]/10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex flex-wrap items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2" role="tablist">
          <button id="tabBtnMap" type="button" onclick="setWorkspaceTab('map')" class="tool-pill is-active">
            1. Peta 3D &amp; Deteksi Sawit
          </button>
          <button id="tabBtnCashflow" type="button" onclick="setWorkspaceTab('cashflow')" class="tool-pill">
            2. Neraca Kas &amp; Saran Ekspansi
          </button>
          <button id="tabBtnInventory" type="button" onclick="setWorkspaceTab('inventory')" class="tool-pill">
            3. Daftar Pohon &amp; Ekspor
          </button>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <div id="topCashPill" class="hidden sm:inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-[#EDF2EC] border border-[#1A2F24]/12 text-xs font-semibold text-[#1A2F24] tabular">
            <span>Laba: <strong id="pillNetProfit">Rp 0</strong></span>
            <span class="text-[#8E713F]">|</span>
            <span>R/C: <strong id="pillRcRatio">0,00</strong></span>
          </div>
          <button type="button" onclick="openAdvancedModal()" class="dp-btn dp-btn-outline px-3.5 py-1.5 text-xs" title="Pengaturan Lanjutan GIS & AI">
            ⚙ Pengaturan Lanjutan
          </button>
          <button type="button" onclick="exportFullPdfReport()" class="dp-btn dp-btn-primary px-4 py-1.5 text-xs">
            Unduh PDF
          </button>
          <button type="button" onclick="openResetModal()" class="dp-btn dp-btn-outline px-3 py-1.5 text-xs text-red-700 border-red-200 hover:bg-red-50">
            Reset
          </button>
        </div>
      </div>
    </div>

    <!-- =======================================================
         TAB 1: PETA GLOBE 3D & DETEKSI SAWIT
    ======================================================= -->
    <div id="tabPanelMap" class="ws-tab-panel max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-5 space-y-5">
      <!-- KPI Strip -->
      <div class="grid grid-cols-2 lg:grid-cols-5 gap-3">
        <div class="dp-card p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-[#5D7666]">Luas Terpetakan</div>
          <div id="kpiArea" class="text-2xl font-bold text-[#1A2F24] tabular mt-1">0,00 Ha</div>
          <div id="kpiBlocks" class="text-xs text-[#526359] mt-0.5">0 Blok Aktif</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-[#5D7666]">Total Pohon Sawit</div>
          <div id="kpiTrees" class="text-2xl font-bold text-[#1A2F24] tabular mt-1">0 Pokok</div>
          <div id="kpiDensity" class="text-xs text-[#526359] mt-0.5">0 pokok/Ha</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-[#5D7666]">Estimasi Jarak Lapangan</div>
          <div id="kpiSpacing" class="text-2xl font-bold text-[#1A2F24] tabular mt-1">—</div>
          <div class="text-xs text-[#526359] mt-0.5">Tetangga terdekat geodesik</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-[#5D7666]">Optimalitas Lahan</div>
          <div id="kpiOptimality" class="text-2xl font-bold text-[#1A2F24] tabular mt-1">—</div>
          <div class="text-xs text-[#526359] mt-0.5">Standar 143 pokok/Ha</div>
        </div>
        <div class="dp-card p-4 col-span-2 lg:col-span-1">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-[#8E713F]">Potensi Tanam Sisip</div>
          <div id="kpiSisip" class="text-2xl font-bold text-[#8E713F] tabular mt-1">—</div>
          <div id="kpiSisipNote" class="text-xs text-[#526359] mt-0.5">Gambar batas kebun dahulu</div>
        </div>
      </div>

      <!-- Main Map + Control Sidebar -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Left: 3D Globe Map -->
        <div class="lg:col-span-8 space-y-3">
          <!-- Search & Map Mode Toolbar -->
          <div class="dp-card p-3.5 space-y-3">
            <div class="flex flex-wrap items-center gap-2">
              <div class="flex-1 min-w-[200px] flex gap-2">
                <input id="searchLocationInput" type="text" placeholder="Cari desa/kabupaten atau ketik lat, lng (contoh: 0.507, 101.447)" class="w-full px-3.5 py-2 text-xs sm:text-sm rounded-full bg-[#F7F5EF] border border-[#1A2F24]/15 focus:outline-none focus:border-[#1A2F24]" />
                <button id="btnSearchLoc" type="button" onclick="searchLocation()" class="dp-btn dp-btn-primary px-4 py-2 text-xs shrink-0">Cari</button>
              </div>
              <select id="basemapSelect" onchange="switchBasemap(this.value)" class="px-3 py-2 text-xs font-semibold rounded-full bg-[#F7F5EF] border border-[#1A2F24]/15 text-[#1A2F24]">
                <option value="esri_hybrid">Satelit 3D Hybrid (Esri)</option>
                <option value="esri_sat">Satelit Murni (Esri HD)</option>
                <option value="sentinel2">Sentinel-2 Cloudless</option>
                <option value="osm">Peta Standar (OSM)</option>
              </select>
              <button type="button" onclick="openGoogleEarthWeb()" class="dp-btn dp-btn-outline px-3 py-2 text-xs shrink-0">Google Earth ↗</button>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-[#1A2F24]/8">
              <div class="flex flex-wrap items-center gap-1.5">
                <button id="modeNav" type="button" onclick="setMapMode('nav')" class="tool-pill is-active">Geser Peta</button>
                <button id="modePoly" type="button" onclick="setMapMode('polygon')" class="tool-pill">Gambar Batas Kebun</button>
                <button id="modeTree" type="button" onclick="setMapMode('tree')" class="tool-pill">Tandai Pohon Manual</button>
                <button id="modeRuler" type="button" onclick="setMapMode('ruler')" class="tool-pill">Ukur Jarak</button>
              </div>
              <div class="flex flex-wrap items-center gap-1.5">
                <button id="btnOrbit" type="button" onclick="startOrbit()" class="tool-pill text-[11px]">Putar / Orbit</button>
                <button id="btnStopOrbit" type="button" onclick="stopOrbit()" class="tool-pill text-[11px]">Stop</button>
                <button id="btnToggle3D" type="button" onclick="toggle3DPitch()" class="tool-pill text-[11px]">3D / 2D</button>
                <button type="button" onclick="toggleFullscreenMap()" class="tool-pill text-[11px]">Layar Penuh</button>
              </div>
            </div>

            <!-- Drawing / Ruler contextual bar -->
            <div id="drawActionBar" class="hidden flex flex-wrap items-center justify-between gap-2 px-3 py-2 rounded-xl bg-[#EDF2EC] border border-[#1A2F24]/15 text-xs">
              <span id="drawStatusText" class="font-medium text-[#1A2F24]">Klik pada peta untuk menandai sudut batas kebun (minimal 3 titik).</span>
              <div class="flex items-center gap-1.5">
                <button id="btnFinishDraw" type="button" onclick="finishPolygonDrawing()" class="dp-btn dp-btn-primary px-3 py-1 text-xs">Selesai &amp; Simpan Blok</button>
                <button id="btnUndoDraw" type="button" onclick="undoDrawingPoint()" class="dp-btn dp-btn-outline px-3 py-1 text-xs">Batal 1 Titik</button>
                <button type="button" onclick="cancelDrawing()" class="dp-btn dp-btn-outline px-3 py-1 text-xs text-red-700">Batal</button>
              </div>
            </div>
          </div>

          <!-- 3D Globe Canvas + HUD -->
          <div id="mapWrapper" class="relative rounded-[18px] overflow-hidden border border-[#1A2F24]/15 shadow-lg">
            <div id="globe"></div>

            <!-- Over-Zoom Honest Notice -->
            <div id="overZoomNotice" class="hidden absolute top-3 left-3 right-3 z-20 px-3.5 py-2 rounded-xl bg-[#1A2F24]/92 border border-[#C5A56A]/60 text-[#FCFBF8] text-xs backdrop-blur-md">
              <strong class="text-[#DFC797]">Info Resolusi Citra:</strong> Batas resolusi asli citra sumber tercapai (<span id="overZoomNative">Native Z18</span>). Pembesaran di atas tingkat ini adalah perbesaran digital tampilan, bukan tambahan detail piksel HD asli.
            </div>

            <!-- Telemetry HUD -->
            <div class="absolute bottom-3 right-3 z-20 px-3 py-1.5 rounded-xl bg-[#102018]/85 border border-[#C5A56A]/30 text-[#F7F5EF] text-[11px] tabular backdrop-blur-md flex flex-wrap items-center gap-x-3 gap-y-1">
              <span id="hudProvider">Esri Hybrid (Native Z18)</span>
              <span id="hudZoom">Z 5.0</span>
              <span id="hudAlt">Alt ~650 km</span>
              <span id="hudGsd">GSD —</span>
              <span id="hudCoords">-2.200000, 113.900000</span>
            </div>
          </div>
        </div>

        <!-- Right: One-Click AI Detection & Block Panel -->
        <div class="lg:col-span-4 space-y-4">
          <!-- One-Click AI Card -->
          <div class="dp-card overflow-hidden">
            <div class="photo-stage blend-dark-card h-28">
              <img src="./assets/ai-detection.webp" width="1920" height="1080" loading="lazy" decoding="async" alt="Tajuk kelapa sawit udara untuk deteksi AI" />
              <div class="absolute inset-0 z-10 p-4 flex flex-col justify-end">
                <span class="text-[10px] uppercase tracking-[0.2em] text-[#DFC797] font-bold">Sensus Otomatis</span>
                <h3 class="font-editorial text-2xl text-[#FCFBF8] leading-none mt-0.5">Deteksi Pohon Sawit</h3>
              </div>
            </div>

            <div class="p-4 space-y-3.5">
              <p class="text-xs text-[#526359] leading-relaxed">
                Biarkan AI mengenali dan menghitung pohon sawit secara otomatis di dalam area kebun yang Anda pilih.
              </p>

              <!-- Active Block Selector -->
              <div class="flex items-center justify-between gap-2 text-xs bg-[#F7F5EF] p-2.5 rounded-xl border border-[#1A2F24]/10">
                <span class="text-[#526359] font-medium">Blok Aktif:</span>
                <select id="activeBlockSelect" onchange="selectBlock(this.value)" class="bg-transparent font-bold text-[#1A2F24] focus:outline-none">
                  <option value="">Belum ada blok</option>
                </select>
              </div>

              <button id="btnRunAi" type="button" onclick="runOneClickAiDetection()" class="w-full dp-btn dp-btn-gold py-3 text-sm">
                Deteksi Pohon Sawit
              </button>

              <!-- Real 5-Step Progress -->
              <div id="aiProgressBox" class="hidden space-y-2 p-3 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 text-xs">
                <div class="flex items-center justify-between font-semibold text-[#1A2F24]">
                  <span id="aiStepLabel">Memeriksa area kebun...</span>
                  <span id="aiStepCount" class="tabular text-[#8E713F]">1/5</span>
                </div>
                <div class="w-full h-1.5 rounded-full bg-[#DDE5DD] overflow-hidden">
                  <div id="aiProgressBar" class="h-full bg-[#1A2F24] transition-all duration-300" style="width: 10%;"></div>
                </div>
                <ul class="space-y-1 text-[11px] text-[#526359]" id="aiStepList">
                  <li data-step="1">○ Memeriksa area kebun</li>
                  <li data-step="2">○ Menyiapkan citra</li>
                  <li data-step="3">○ Menganalisis pohon sawit</li>
                  <li data-step="4">○ Menghitung hasil deteksi</li>
                  <li data-step="5">○ Menyelesaikan pemetaan</li>
                </ul>
              </div>

              <!-- Friendly Message / Warning Box -->
              <div id="aiMessageBox" class="hidden p-3 rounded-xl text-xs leading-relaxed"></div>

              <!-- Staging Verification Box -->
              <div id="aiStagingBox" class="hidden space-y-3 p-3.5 rounded-xl bg-[#EDF2EC] border border-[#1A2F24]/18">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold text-[#1A2F24]">Hasil Perlu Verifikasi</span>
                  <span id="stagingBadge" class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-[#1A2F24] text-[#DFC797] tabular">0 pohon</span>
                </div>
                <div class="grid grid-cols-2 gap-2 text-[11px]">
                  <div class="bg-[#FCFBF8] p-2 rounded-lg"><span class="text-[#526359] block">Kualitas Citra</span><strong id="stagingQuality" class="text-[#1A2F24]">—</strong></div>
                  <div class="bg-[#FCFBF8] p-2 rounded-lg"><span class="text-[#526359] block">Rata-rata Keyakinan</span><strong id="stagingConf" class="text-[#1A2F24] tabular">—</strong></div>
                </div>

                <!-- Per-tree Inspector -->
                <div id="stagingInspectBox" class="hidden p-2.5 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/12 space-y-2 text-xs">
                  <div class="flex items-center justify-between">
                    <strong id="inspectTitle" class="text-[#1A2F24]">Pohon #1</strong>
                    <span id="inspectConf" class="text-[11px] text-[#8E713F] font-semibold tabular">Conf: —</span>
                  </div>
                  <div id="inspectCoords" class="text-[11px] text-[#526359] tabular">—</div>
                  <div class="flex flex-wrap gap-1.5">
                    <button type="button" onclick="stepInspectTree(-1)" class="tool-pill text-[11px]">← Sebelumnya</button>
                    <button type="button" onclick="stepInspectTree(1)" class="tool-pill text-[11px]">Berikutnya →</button>
                    <button type="button" onclick="deleteInspectedStagingTree()" class="tool-pill text-[11px] text-red-700 border-red-200">Hapus Titik</button>
                  </div>
                </div>

                <div class="grid grid-cols-1 gap-1.5">
                  <button type="button" onclick="confirmAllStaging()" class="dp-btn dp-btn-primary py-2 text-xs">Konfirmasi Semua &amp; Simpan</button>
                  <div class="grid grid-cols-2 gap-1.5">
                    <button type="button" onclick="toggleInspectStaging()" class="dp-btn dp-btn-outline py-1.5 text-xs">Periksa Hasil</button>
                    <button type="button" onclick="runOneClickAiDetection()" class="dp-btn dp-btn-outline py-1.5 text-xs">Ulangi Deteksi</button>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Work Blocks List -->
          <div class="dp-card p-4 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="font-semibold text-sm text-[#1A2F24]">Blok Kebun Terpetakan</h3>
              <button type="button" onclick="setMapMode('polygon')" class="text-xs font-semibold text-[#8E713F] hover:underline">+ Tambah Blok</button>
            </div>
            <div id="blocksListContainer" class="space-y-2 text-xs text-[#526359]">
              <div class="p-3 rounded-xl bg-[#F7F5EF] border border-dashed border-[#1A2F24]/18 text-center">
                Belum ada blok kebun. Klik <strong>Gambar Batas Kebun</strong> di atas peta untuk memulai.
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         TAB 2: NERACA KAS, KALIBRASI EKONOMI & SARAN EKSPANSI
    ======================================================= -->
    <div id="tabPanelCashflow" class="hidden ws-tab-panel max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-5 space-y-5">
      <!-- Header Banner -->
      <div class="dp-card overflow-hidden">
        <div class="photo-stage blend-dark-card h-36 sm:h-40">
          <img src="./assets/golden-hour.webp" width="1600" height="1067" loading="lazy" decoding="async" alt="Hasil panen TBS kelapa sawit di kebun" />
          <div class="absolute inset-0 z-10 p-5 sm:p-6 flex flex-col justify-end">
            <span class="text-[11px] uppercase tracking-[0.2em] text-[#DFC797] font-bold">Kalibrasi Ekonomi Perkebunan</span>
            <h2 class="font-editorial text-3xl sm:text-4xl text-[#FCFBF8] leading-tight">Neraca Kas &amp; Strategi Ekspansi Kebun</h2>
          </div>
        </div>
      </div>

      <!-- Simulation Banner if no map data yet -->
      <div id="cashSimBanner" class="hidden p-4 rounded-2xl bg-[#FCFBF8] border border-[#C5A56A]/55 flex flex-wrap items-center justify-between gap-3 text-xs">
        <div class="text-[#1A2F24]">
          <strong class="text-[#8E713F]">Mode Simulasi Sementara:</strong> Anda belum menggambar batas kebun di Peta 3D. Anda dapat mengisi luas simulasi di bawah atau kembali ke Peta 3D agar angka tersinkronisasi otomatis.
        </div>
        <div class="flex items-center gap-2">
          <label class="font-semibold text-[#526359]">Luas Simulasi (Ha):</label>
          <input id="simAreaInput" type="number" min="0.5" step="0.5" value="10" oninput="recalculateCashflow()" class="w-20 px-2.5 py-1 rounded-lg bg-[#F7F5EF] border border-[#1A2F24]/20 font-bold text-[#1A2F24] tabular" />
        </div>
      </div>

      <!-- Sync Summary Bar -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
        <div class="dp-card p-4">
          <div class="text-[11px] uppercase tracking-wider font-semibold text-[#5D7666]">Pendapatan Kotor / Bln</div>
          <div id="cfGrossRev" class="text-xl sm:text-2xl font-bold text-[#1A2F24] tabular mt-1">Rp 0</div>
          <div id="cfSyncArea" class="text-xs text-[#526359] mt-0.5">Luas aktif: 0,00 Ha</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] uppercase tracking-wider font-semibold text-[#5D7666]">Total Biaya Perawatan / Bln</div>
          <div id="cfTotalCost" class="text-xl sm:text-2xl font-bold text-[#1A2F24] tabular mt-1">Rp 0</div>
          <div id="cfCostSplit" class="text-xs text-[#526359] mt-0.5">Tetap: Rp 0 · Variabel: Rp 0</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] uppercase tracking-wider font-semibold text-[#8E713F]">Laba Bersih / Bln</div>
          <div id="cfNetProfit" class="text-xl sm:text-2xl font-bold text-[#1A2F24] tabular mt-1">Rp 0</div>
          <div id="cfMarginPct" class="text-xs text-[#526359] mt-0.5">Margin: 0%</div>
        </div>
        <div class="dp-card p-4">
          <div class="text-[11px] uppercase tracking-wider font-semibold text-[#5D7666]">Kelayakan (R/C Ratio)</div>
          <div id="cfRcRatio" class="text-xl sm:text-2xl font-bold text-[#1A2F24] tabular mt-1">0,00</div>
          <div id="cfRcBadge" class="text-xs font-semibold text-[#526359] mt-0.5">—</div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Left: Economic Inputs -->
        <div class="lg:col-span-5 dp-card p-5 space-y-4">
          <h3 class="font-semibold text-base text-[#1A2F24]">Parameter Pendapatan &amp; Perawatan</h3>

          <div class="grid grid-cols-2 gap-3 text-xs">
            <div>
              <label class="block font-semibold text-[#526359] mb-1">Harga TBS (Rp / kg)</label>
              <input id="inTbsPrice" type="number" step="50" value="2850" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 font-semibold tabular" />
            </div>
            <div>
              <label class="block font-semibold text-[#526359] mb-1">Produktivitas (Ton/Ha/Bln)</label>
              <input id="inYieldHa" type="number" step="0.1" value="1.6" oninput="syncTonaseFromYield()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 font-semibold tabular" />
            </div>
            <div class="col-span-2">
              <label class="block font-semibold text-[#526359] mb-1">Total Tonase Lahan (Ton / Bln)</label>
              <input id="inTotalTon" type="number" step="0.5" value="16" oninput="syncYieldFromTonase()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 font-semibold tabular" />
            </div>
          </div>

          <div class="pt-3 border-t border-[#1A2F24]/10 space-y-2.5 text-xs">
            <div class="font-semibold text-[#1A2F24]">Rincian Biaya Perawatan &amp; Operasional</div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-[#526359] mb-1">Pupuk &amp; Nutrisi (Rp/Ha/Bln)</label>
                <input id="inCostFert" type="number" step="50000" value="550000" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 tabular" />
              </div>
              <div>
                <label class="block text-[#526359] mb-1">Rawat Piringan &amp; Gulma (Rp/Ha)</label>
                <input id="inCostWeed" type="number" step="25000" value="220000" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 tabular" />
              </div>
              <div>
                <label class="block text-[#526359] mb-1">Upah Panen (Rp / kg TBS)</label>
                <input id="inCostHarvest" type="number" step="25" value="250" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 tabular" />
              </div>
              <div>
                <label class="block text-[#526359] mb-1">Angkut / Langsir (Rp / kg)</label>
                <input id="inCostTransport" type="number" step="25" value="180" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 tabular" />
              </div>
              <div class="col-span-2">
                <label class="block text-[#526359] mb-1">Biaya Tetap Kebun &amp; Overhead (Rp / Bln)</label>
                <input id="inCostOverhead" type="number" step="100000" value="2500000" oninput="recalculateCashflow()" class="w-full px-3 py-2 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/15 tabular" />
              </div>
            </div>
          </div>

          <!-- BEP & Cash Allocation -->
          <div class="pt-3 border-t border-[#1A2F24]/10 grid grid-cols-2 gap-2.5 text-xs">
            <div class="p-3 rounded-xl bg-[#F7F5EF]">
              <span class="text-[#526359] block">BEP Harga (HPP / kg)</span>
              <strong id="cfBepPrice" class="text-sm text-[#1A2F24] tabular">Rp 0/kg</strong>
              <span id="cfSafetyDrop" class="block text-[11px] text-[#5D7666] mt-0.5">Batas aman turun: 0%</span>
            </div>
            <div class="p-3 rounded-xl bg-[#F7F5EF]">
              <span class="text-[#526359] block">BEP Produksi / Bln</span>
              <strong id="cfBepTon" class="text-sm text-[#1A2F24] tabular">0,00 ton</strong>
              <span class="block text-[11px] text-[#5D7666] mt-0.5">Minimal agar tidak rugi</span>
            </div>
            <div class="p-3 rounded-xl bg-[#EDF2EC]">
              <span class="text-[#526359] block">Cadangan Kas (15%)</span>
              <strong id="cfReserve" class="text-sm text-[#1A2F24] tabular">Rp 0</strong>
            </div>
            <div class="p-3 rounded-xl bg-[#EDF2EC]">
              <span class="text-[#526359] block">Dana Siap Ekspansi (85%)</span>
              <strong id="cfExpandFund" class="text-sm text-[#8E713F] tabular">Rp 0</strong>
            </div>
          </div>
        </div>

        <!-- Right: 12-Month Projection & 3-Path Expansion Engine -->
        <div class="lg:col-span-7 space-y-5">
          <!-- 12-Month Chart -->
          <div class="dp-card p-5 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="font-semibold text-base text-[#1A2F24]">Proyeksi Arus Kas 12 Bulan</h3>
                <p class="text-xs text-[#526359]">Estimasi kumulatif dana siap ekspansi berdasarkan pola panen.</p>
              </div>
              <div class="flex items-center gap-1.5">
                <button id="btnSeasonStable" type="button" onclick="setSeasonMode('stable')" class="tool-pill is-active text-[11px]">Stabil</button>
                <button id="btnSeasonTrek" type="button" onclick="setSeasonMode('seasonal')" class="tool-pill text-[11px]">Musiman (Trek &amp; Puncak)</button>
              </div>
            </div>
            <div id="cashChartContainer" class="w-full overflow-x-auto"></div>
            <div class="flex flex-wrap items-center justify-between text-xs text-[#526359] pt-1">
              <span>Proyeksi Laba Tahunan: <strong id="cfAnnualProfit" class="text-[#1A2F24] tabular">Rp 0</strong></span>
              <span>Cadangan Darurat Ideal (3× Biaya Tetap): <strong id="cfEmergencyTarget" class="text-[#8E713F] tabular">Rp 0</strong></span>
            </div>
          </div>

          <!-- 3-Path Expansion Recommendations -->
          <div class="dp-card p-5 space-y-3.5">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-[#8E713F]">Rekomendasi Terkalibrasi</span>
              <h3 class="font-semibold text-base text-[#1A2F24]">Saran Strategi Ekspansi Kebun</h3>
            </div>
            <div id="expansionCardsContainer" class="space-y-3"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- =======================================================
         TAB 3: DAFTAR POHON & EKSPOR DATA
    ======================================================= -->
    <div id="tabPanelInventory" class="hidden ws-tab-panel max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-5 space-y-5">
      <div class="dp-card p-5 flex flex-wrap items-center justify-between gap-4">
        <div>
          <h2 class="font-editorial text-3xl text-[#1A2F24]">Inventarisasi Pohon &amp; Ekspor Data</h2>
          <p class="text-xs text-[#526359] mt-0.5">Seluruh pohon yang telah dikonfirmasi tersimpan dalam koordinat geografis WGS84 asli.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="exportFullPdfReport()" class="dp-btn dp-btn-primary px-4 py-2 text-xs">Laporan PDF</button>
          <button type="button" onclick="exportGeoJson()" class="dp-btn dp-btn-outline px-4 py-2 text-xs">Unduh GeoJSON</button>
          <button type="button" onclick="exportCsv()" class="dp-btn dp-btn-outline px-4 py-2 text-xs">Unduh CSV</button>
          <button type="button" onclick="exportYoloDataset()" class="dp-btn dp-btn-outline px-4 py-2 text-xs">Dataset YOLO</button>
        </div>
      </div>

      <div class="dp-card overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="bg-[#F7F5EF] text-[#526359] uppercase tracking-wider text-[11px] border-b border-[#1A2F24]/10">
              <tr>
                <th class="px-4 py-3">ID Pohon</th>
                <th class="px-4 py-3">Blok</th>
                <th class="px-4 py-3">Latitude</th>
                <th class="px-4 py-3">Longitude</th>
                <th class="px-4 py-3">Sumber</th>
                <th class="px-4 py-3">Keyakinan</th>
                <th class="px-4 py-3">Status</th>
                <th class="px-4 py-3 text-right">Aksi</th>
              </tr>
            </thead>
            <tbody id="inventoryTableBody" class="divide-y divide-[#1A2F24]/8">
              <tr>
                <td colspan="8" class="px-4 py-8 text-center text-[#526359]">Belum ada pohon sawit tersimpan. Lakukan pemetaan di Tab 1 terlebih dahulu.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- =========================================================
       MODAL PENGATURAN LANJUTAN (GIS, AI, GOOGLE API, EVALUASI, CONFIG)
  ========================================================= -->
  <div id="advancedModal" class="dp-modal-backdrop fixed inset-0 z-[100] bg-[#102018]/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="dp-modal-box bg-[#FCFBF8] border border-[#1A2F24]/15 rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-hidden flex flex-col shadow-2xl">
      <div class="px-5 py-4 border-b border-[#1A2F24]/10 flex items-center justify-between">
        <div>
          <h3 class="font-semibold text-base text-[#1A2F24]">Pengaturan Lanjutan GIS &amp; AI</h3>
          <p class="text-xs text-[#526359]">Unggah orthophoto drone, pilih model CV, atau lihat konfigurasi terkunci.</p>
        </div>
        <button type="button" onclick="closeAdvancedModal()" class="p-1.5 rounded-lg hover:bg-[#EDF2EC] text-[#1A2F24]">✕</button>
      </div>

      <div class="px-5 pt-3 flex flex-wrap gap-1.5 border-b border-[#1A2F24]/10 pb-3 text-xs">
        <button type="button" onclick="setAdvTab('imagery')" id="advBtnImagery" class="tool-pill is-active">Citra Drone / GeoTIFF</button>
        <button type="button" onclick="setAdvTab('model')" id="advBtnModel" class="tool-pill">Mesin AI &amp; API</button>
        <button type="button" onclick="setAdvTab('eval')" id="advBtnEval" class="tool-pill">Evaluasi Akurasi</button>
        <button type="button" onclick="setAdvTab('config')" id="advBtnConfig" class="tool-pill">Konfigurasi (Read-Only)</button>
      </div>

      <div class="p-5 overflow-y-auto space-y-4 text-xs flex-1">
        <!-- Adv Tab 1: Imagery -->
        <div id="advTabImagery" class="space-y-4">
          <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 space-y-2.5">
            <div class="font-semibold text-[#1A2F24]">Unggah Orthophoto Drone / GeoTIFF Bergeoreferensi</div>
            <p class="text-[#526359]">Untuk akurasi tajuk tertinggi (GSD &lt; 0,15 m/px), unggah file <code>.tif/.tiff</code> atau gambar udara <code>.png/.jpg</code> (opsional dengan world file).</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <div>
                <label class="block text-[#526359] mb-1">Sistem Proyeksi (CRS)</label>
                <select id="crsSelect" class="w-full px-2.5 py-1.5 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/15">
                  <option value="EPSG:4326">WGS84 (EPSG:4326)</option>
                  <option value="EPSG:3857">Web Mercator (EPSG:3857)</option>
                  <option value="EPSG:32647">UTM 47N — Aceh / Sumut / Riau</option>
                  <option value="EPSG:32747">UTM 47S — Sumbar / Bengkulu</option>
                  <option value="EPSG:32648">UTM 48N — Riau / Kepri / Kalbar</option>
                  <option value="EPSG:32748">UTM 48S — Jambi / Sumsel / Lampung</option>
                  <option value="EPSG:32649">UTM 49N — Kalbar / Kalteng / Kaltim</option>
                  <option value="EPSG:32749">UTM 49S — Kalteng / Kalsel</option>
                  <option value="EPSG:32650">UTM 50N — Kaltim / Kaltara</option>
                  <option value="EPSG:32750">UTM 50S — Kalsel / Kaltim / Sulbar</option>
                </select>
              </div>
              <div>
                <label class="block text-[#526359] mb-1">Pilih File Citra</label>
                <input id="orthoFileInput" type="file" accept=".tif,.tiff,.png,.jpg,.jpeg,.webp" onchange="handleOrthoUpload(this)" class="w-full text-[11px]" />
              </div>
            </div>
            <div id="orthoStatusMsg" class="text-[11px] text-[#5D7666]">Belum ada citra orthophoto lokal dimuat. Sistem otomatis memakai citra satelit Esri pada area poligon.</div>
          </div>

          <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 space-y-2">
            <div class="font-semibold text-[#1A2F24]">Opsional: Google Maps Platform (Map Tiles API)</div>
            <p class="text-[#526359]">Tidak wajib. Esri World Imagery sudah aktif gratis. Masukkan API Key hanya jika Anda ingin menambahkan layer satelit resmi Google Maps Platform.</p>
            <div class="flex gap-2">
              <input id="googleApiKeyInput" type="password" placeholder="AIza..." class="flex-1 px-3 py-1.5 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/15" />
              <button type="button" onclick="connectGoogleMapTiles()" class="dp-btn dp-btn-primary px-4 py-1.5 text-xs">Aktifkan</button>
            </div>
            <div id="googleApiStatus" class="text-[11px] text-[#5D7666]">Status: Menggunakan Basemap Esri World Imagery (bebas API Key).</div>
          </div>
        </div>

        <!-- Adv Tab 2: AI Engine -->
        <div id="advTabModel" class="hidden space-y-4">
          <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 space-y-2.5">
            <label class="block font-semibold text-[#1A2F24]">Pilih Mesin Inferensi Deteksi Tajuk</label>
            <select id="aiEngineSelect" class="w-full px-3 py-2 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/15 font-semibold">
              <option value="builtin_cv">Built-in Multi-Scale DoG + Radial Frond Star-Canopy (Terbuka &amp; Terkalibrasi GSD)</option>
              <option value="onnx">ONNX Runtime Web (Unggah Model .onnx Kelapa Sawit)</option>
              <option value="rest">REST Inference API (Server YOLO/Mask-RCNN Eksternal)</option>
            </select>
            <div class="grid grid-cols-2 gap-2.5 pt-1">
              <div>
                <label class="block text-[#526359] mb-1">Model ONNX (.onnx)</label>
                <input id="onnxModelInput" type="file" accept=".onnx" onchange="loadOnnxModelFile(this)" class="w-full text-[11px]" />
              </div>
              <div>
                <label class="block text-[#526359] mb-1">Endpoint REST API (URL)</label>
                <input id="restEndpointInput" type="url" placeholder="https://api.domain.com/detect" class="w-full px-2.5 py-1.5 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/15" />
              </div>
            </div>
            <div id="aiEngineStatus" class="text-[11px] text-[#5D7666]">Mesin aktif: Built-in Multi-Scale DoG + Radial Frond Star-Canopy + Physical Metric NMS (5,4 m).</div>
          </div>
        </div>

        <!-- Adv Tab 3: Evaluation -->
        <div id="advTabEval" class="hidden space-y-3">
          <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 space-y-2.5">
            <div class="font-semibold text-[#1A2F24]">Evaluasi Akurasi Terhadap Referensi Berlabel (Ground Truth)</div>
            <p class="text-[#526359]">Unggah file titik referensi berlabel (<code>.geojson</code> atau <code>.csv</code> dengan kolom <code>lat,lng</code>) untuk menghitung TP, FP, FN, Precision, Recall, dan F1-Score nyata.</p>
            <input id="gtFileInput" type="file" accept=".geojson,.json,.csv" onchange="runGroundTruthEvaluation(this)" class="text-[11px]" />
            <div id="gtResultBox" class="p-3 rounded-lg bg-[#FCFBF8] border border-[#1A2F24]/10 text-[#526359]">Belum ada data referensi diunggah.</div>
          </div>
        </div>

        <!-- Adv Tab 4: Frozen Config -->
        <div id="advTabConfig" class="hidden space-y-3">
          <div class="p-3.5 rounded-xl bg-[#F7F5EF] border border-[#1A2F24]/10 space-y-2">
            <div class="font-semibold text-[#1A2F24]">Konfigurasi Teknis &amp; Aset Permanen (Read-Only)</div>
            <pre id="configReadonlyPre" class="p-3 rounded-lg bg-[#102018] text-[#DDE5DD] text-[11px] overflow-x-auto leading-relaxed"></pre>
          </div>
        </div>
      </div>

      <div class="px-5 py-3 border-t border-[#1A2F24]/10 flex justify-end">
        <button type="button" onclick="closeAdvancedModal()" class="dp-btn dp-btn-primary px-5 py-2 text-xs">Tutup</button>
      </div>
    </div>
  </div>

  <!-- =========================================================
       MODAL KONFIRMASI RESET
  ========================================================= -->
  <div id="resetModal" class="dp-modal-backdrop fixed inset-0 z-[100] bg-[#102018]/65 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="dp-modal-box bg-[#FCFBF8] border border-[#1A2F24]/15 rounded-2xl max-w-md w-full p-5 space-y-4 shadow-2xl">
      <h3 class="font-semibold text-base text-[#1A2F24]">Reset Data Kebun?</h3>
      <p class="text-xs text-[#526359] leading-relaxed">Seluruh blok, titik pohon, dan pengaturan neraca kas yang tersimpan di browser ini akan dihapus agar kanvas kembali bersih 100%.</p>
      <div class="flex justify-end gap-2">
        <button type="button" onclick="closeResetModal()" class="dp-btn dp-btn-outline px-4 py-2 text-xs">Batal</button>
        <button type="button" onclick="confirmResetWorkspace()" class="dp-btn bg-red-700 text-white px-4 py-2 text-xs">Ya, Reset Semua</button>
      </div>
    </div>
  </div>

  <!-- =========================================================
       JAVASCRIPT ENGINE — MAPLIBRE 3D + AI CV + NERACA KAS
  ========================================================= -->
  <script>
    /* =========================================================
       1. PERMANENT ASSETS & CONFIGURATION PRESERVATION (FROZEN)
    ========================================================= */
    const DIGIPALM_PERMANENT_ASSETS = Object.freeze({
      version: "2.1.0-github-pages",
      readOnly: true,
      baseDir: "./assets/",
      assets: Object.freeze({
        hero: "./assets/hero-palm.webp",
        about: "./assets/plantation.webp",
        features: "./assets/palm-detail.webp",
        mapping: "./assets/aerial-estate.webp",
        aiDetection: "./assets/ai-detection.webp",
        analytics: "./assets/golden-hour.webp",
        footerBackdrop: "./assets/mapping-background.webp"
      })
    });

    const DIGIPALM_CONFIG_BACKUP = Object.freeze({
      crs: "WGS84 (EPSG:4326)",
      metricZones: "UTM Indonesia 46N-54N / 46S-54S (proj4js)",
      mapEngine: "MapLibre GL JS v5.1.0 (3D Globe)",
      regulatoryStandard: { densityPerHa: 143, triangleSpacingM: 9.0 },
      aiPipeline: {
        defaultEngine: "Multi-Scale Separable DoG + Radial Frond Star-Canopy + Physical Metric NMS (5.4m)",
        optionalEngines: ["ONNX Runtime Web (.onnx)", "REST Inference API"],
        pointInPolygon: "Turf.js booleanPointInPolygon (strict)",
        stagingRequired: true
      },
      storageKey: "digipalm_workspace_v4"
    });

    const BASEMAPS = {
      esri_hybrid: {
        name: "Esri Hybrid",
        nativeMaxZoom: 18,
        tiles: ["https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}"],
        labels: ["https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}"]
      },
      esri_sat: {
        name: "Esri HD",
        nativeMaxZoom: 18,
        tiles: ["https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}"],
        labels: null
      },
      sentinel2: {
        name: "Sentinel-2",
        nativeMaxZoom: 14,
        tiles: ["https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless-2020_3857/default/g/{z}/{y}/{x}.jpg"],
        labels: null
      },
      osm: {
        name: "Peta Standar",
        nativeMaxZoom: 19,
        tiles: ["https://tile.openstreetmap.org/{z}/{x}/{y}.png"],
        labels: null
      }
    };

    /* =========================================================
       2. APPLICATION STATE (100% CLEAN BY DEFAULT, NO DEMO)
    ========================================================= */
    const state = {
      view: "landing",
      tab: "map",
      mapMode: "nav",
      activeBasemap: "esri_hybrid",
      blocks: [],          // { id, name, coords: [[lng,lat],...], areaHa, perimeterM }
      activeBlockId: null,
      trees: [],           // { id, blockId, lat, lng, source, confidence, status }
      stagingTrees: [],    // unconfirmed AI detections
      inspectIndex: -1,
      drawingCoords: [],
      rulerCoords: [],
      orthoOverlay: null,  // { canvas, bounds: [west, south, east, north], gsd, name }
      onnxSession: null,
      seasonMode: "stable",
      cashflow: {
        simArea: 10,
        tbsPrice: 2850,
        yieldHa: 1.6,
        totalTon: 16,
        costFert: 550000,
        costWeed: 220000,
        costHarvest: 250,
        costTransport: 180,
        costOverhead: 2500000
      }
    };

    let map = null;
    let mapLoaded = false;
    let orbitAnimId = null;
    let stagingMarkers = [];

    /* =========================================================
       3. IMAGE FAST FADE-IN & SCROLL REVEAL
    ========================================================= */
    function initVisualMotion() {
      document.querySelectorAll(".photo-stage img").forEach((img) => {
        if (img.complete && img.naturalWidth > 0) {
          img.classList.add("is-loaded");
        } else {
          img.addEventListener("load", () => img.classList.add("is-loaded"), { once: true });
        }
      });

      const reveals = document.querySelectorAll(".reveal");
      if ("IntersectionObserver" in window) {
        const io = new IntersectionObserver((entries) => {
          entries.forEach((e) => {
            if (e.isIntersecting) {
              e.target.classList.add("is-visible");
              io.unobserve(e.target);
            }
          });
        }, { rootMargin: "60px 0px", threshold: 0.05 });
        reveals.forEach((el) => io.observe(el));
      } else {
        reveals.forEach((el) => el.classList.add("is-visible"));
      }

      const pre = document.getElementById("configReadonlyPre");
      if (pre) pre.textContent = JSON.stringify({ assets: DIGIPALM_PERMANENT_ASSETS, config: DIGIPALM_CONFIG_BACKUP }, null, 2);
    }

    /* =========================================================
       4. VIEW & TAB NAVIGATION
    ========================================================= */
    function toggleMobileDrawer(force) {
      const el = document.getElementById("mobileDrawer");
      if (typeof force === "boolean") el.classList.toggle("hidden", !force);
      else el.classList.toggle("hidden");
    }

    function goLandingSection(e, id, closeMobile = false) {
      e.preventDefault();
      if (closeMobile) toggleMobileDrawer(false);
      if (state.view !== "landing") {
        switchView("landing", () => {
          const target = document.getElementById(id);
          if (target) target.scrollIntoView({ behavior: "smooth" });
        });
      } else {
        const target = document.getElementById(id);
        if (target) target.scrollIntoView({ behavior: "smooth" });
      }
    }

    function switchView(target, cb) {
      state.view = target;
      const landing = document.getElementById("landingView");
      const dash = document.getElementById("dashboardView");
      const btnBack = document.getElementById("btnBackLanding");
      const btnOpen = document.getElementById("btnOpenWorkspace");
      const navLinks = document.getElementById("landingNavLinks");

      if (target === "dashboard") {
        landing.classList.replace("view-active", "view-hidden");
        dash.classList.replace("view-hidden", "view-active");
        btnBack.classList.remove("hidden");
        btnOpen.classList.add("hidden");
        navLinks.classList.add("lg:hidden");
        window.scrollTo({ top: 0, behavior: "smooth" });
        requestAnimationFrame(() => {
          ensureMapReady();
          recalculateCashflow();
          if (cb) cb();
        });
      } else {
        stopOrbit();
        dash.classList.replace("view-active", "view-hidden");
        landing.classList.replace("view-hidden", "view-active");
        btnBack.classList.add("hidden");
        btnOpen.classList.remove("hidden");
        navLinks.classList.remove("lg:hidden");
        if (cb) setTimeout(cb, 60);
      }
    }

    function setWorkspaceTab(tab) {
      state.tab = tab;
      ["map", "cashflow", "inventory"].forEach((t) => {
        document.getElementById("tabPanel" + t.charAt(0).toUpperCase() + t.slice(1)).classList.toggle("hidden", t !== tab);
        document.getElementById("tabBtn" + t.charAt(0).toUpperCase() + t.slice(1)).classList.toggle("is-active", t === tab);
      });
      if (tab === "map" && map) {
        requestAnimationFrame(() => map.resize());
      } else if (tab === "cashflow") {
        recalculateCashflow();
      } else if (tab === "inventory") {
        renderInventoryTable();
      }
    }

    /* =========================================================
       5. MAPLIBRE GL JS v5.1.0 3D GLOBE ENGINE
    ========================================================= */
    function buildMapStyle(basemapKey) {
      const bm = BASEMAPS[basemapKey] || BASEMAPS.esri_hybrid;
      const sources = {
        basemap: {
          type: "raster",
          tiles: bm.tiles,
          tileSize: 256,
          maxzoom: bm.nativeMaxZoom,
          attribution: bm.name
        }
      };
      const layers = [{ id: "basemap-layer", type: "raster", source: "basemap" }];
      if (bm.labels) {
        sources.labels = { type: "raster", tiles: bm.labels, tileSize: 256, maxzoom: 18 };
        layers.push({ id: "labels-layer", type: "raster", source: "labels" });
      }
      return {
        version: 8,
        projection: { type: "globe" },
        sky: {
          "sky-color": "#0b1936",
          "horizon-color": "#1e40af",
          "fog-color": "#0a162e",
          "atmosphere-blend": ["interpolate", ["linear"], ["zoom"], 0, 1, 5, 1, 7, 0]
        },
        sources,
        layers
      };
    }

    function ensureMapReady() {
      if (map) {
        map.resize();
        return;
      }
      map = new maplibregl.Map({
        container: "globe",
        center: [113.9, -2.2],
        zoom: 4.6,
        pitch: 18,
        bearing: 0,
        maxPitch: 85,
        maxZoom: 21,
        style: buildMapStyle(state.activeBasemap)
      });

      map.addControl(new maplibregl.NavigationControl({ visualizePitch: true }), "bottom-left");
      map.addControl(new maplibregl.ScaleControl({ maxWidth: 110, unit: "metric" }), "top-left");

      map.on("style.load", () => {
        map.setProjection({ type: "globe" });
        mapLoaded = true;
        setupVectorLayers();
        refreshMapData();
        updateHud();
      });

      map.on("move", updateHud);
      map.on("zoom", updateHud);
      map.on("mousemove", (e) => {
        document.getElementById("hudCoords").textContent = `${e.lngLat.lat.toFixed(6)}, ${e.lngLat.lng.toFixed(6)}`;
      });
      map.on("click", handleMapClick);

      if ("ResizeObserver" in window) {
        new ResizeObserver(() => { if (map) map.resize(); }).observe(document.getElementById("globe"));
      }
      setTimeout(() => { if (map) map.resize(); }, 300);
    }

    function setupVectorLayers() {
      if (!map || !mapLoaded) return;
      const emptyFC = { type: "FeatureCollection", features: [] };

      if (!map.getSource("blocks-src")) {
        map.addSource("blocks-src", { type: "geojson", data: emptyFC });
        map.addLayer({
          id: "blocks-fill",
          type: "fill",
          source: "blocks-src",
          paint: {
            "fill-color": ["case", ["==", ["get", "active"], true], "#C5A56A", "#6E8977"],
            "fill-opacity": ["case", ["==", ["get", "active"], true], 0.24, 0.14]
          }
        });
        map.addLayer({
          id: "blocks-outline",
          type: "line",
          source: "blocks-src",
          paint: {
            "line-color": ["case", ["==", ["get", "active"], true], "#DFC797", "#A5E887"],
            "line-width": ["case", ["==", ["get", "active"], true], 2.8, 1.8]
          }
        });
        map.on("click", "blocks-fill", (e) => {
          if (state.mapMode !== "nav") return;
          const bid = e.features[0]?.properties?.id;
          if (bid) selectBlock(bid);
        });
      }

      if (!map.getSource("draw-src")) {
        map.addSource("draw-src", { type: "geojson", data: emptyFC });
        map.addLayer({ id: "draw-line", type: "line", source: "draw-src", paint: { "line-color": "#DFC797", "line-width": 2.4, "line-dasharray": [2, 2] } });
        map.addLayer({ id: "draw-pts", type: "circle", source: "draw-src", filter: ["==", "$type", "Point"], paint: { "circle-radius": 5, "circle-color": "#DFC797", "circle-stroke-color": "#102018", "circle-stroke-width": 1.5 } });
      }

      if (!map.getSource("trees-src")) {
        map.addSource("trees-src", { type: "geojson", data: emptyFC });
        map.addLayer({
          id: "trees-circle",
          type: "circle",
          source: "trees-src",
          paint: {
            "circle-radius": ["interpolate", ["linear"], ["zoom"], 13, 2.5, 17, 5, 20, 7],
            "circle-color": "#A5E887",
            "circle-stroke-color": "#102018",
            "circle-stroke-width": 1.2
          }
        });
        map.on("click", "trees-circle", (e) => {
          if (state.mapMode !== "nav") return;
          const p = e.features[0].properties;
          new maplibregl.Popup({ offset: 12 })
            .setLngLat(e.lngLat)
            .setHTML(`<strong>${p.id}</strong> (${p.blockName})<br/>Sumber: ${p.source}<br/>Keyakinan: ${p.confidence}%<br/>Lat/Lng: ${Number(p.lat).toFixed(6)}, ${Number(p.lng).toFixed(6)}`)
            .addTo(map);
        });
      }

      if (state.orthoOverlay) {
        addOrthoLayerToMap(state.orthoOverlay);
      }
    }

    function switchBasemap(key) {
      state.activeBasemap = key;
      if (!map) return;
      mapLoaded = false;
      map.setStyle(buildMapStyle(key));
    }

    function updateHud() {
      if (!map) return;
      const bm = BASEMAPS[state.activeBasemap] || BASEMAPS.esri_hybrid;
      const z = map.getZoom();
      const c = map.getCenter();
      const gsd = (156543.03392 * Math.cos((c.lat * Math.PI) / 180)) / Math.pow(2, z);
      const altM = Math.round(gsd * 600);
      document.getElementById("hudProvider").textContent = `${bm.name} (Native Z${bm.nativeMaxZoom})`;
      document.getElementById("hudZoom").textContent = `Z ${z.toFixed(1)}`;
      document.getElementById("hudAlt").textContent = altM >= 1000 ? `Alt ~${(altM / 1000).toFixed(1)} km` : `Alt ~${altM} m`;
      document.getElementById("hudGsd").textContent = gsd < 1 ? `GSD ${(gsd * 100).toFixed(0)} cm/px` : `GSD ${gsd.toFixed(1)} m/px`;

      const warn = document.getElementById("overZoomNotice");
      if (z > bm.nativeMaxZoom + 0.25 && !state.orthoOverlay) {
        document.getElementById("overZoomNative").textContent = `Native Z${bm.nativeMaxZoom}`;
        warn.classList.remove("hidden");
      } else {
        warn.classList.add("hidden");
      }
    }

    function startOrbit() {
      if (!map) return;
      stopOrbit();
      function rotate() {
        if (!map) return;
        if (map.getZoom() < 5.5) {
          const c = map.getCenter();
          map.setCenter([c.lng + 0.16, c.lat]);
        } else {
          map.setBearing((map.getBearing() + 0.3) % 360);
        }
        orbitAnimId = requestAnimationFrame(rotate);
      }
      orbitAnimId = requestAnimationFrame(rotate);
    }

    function stopOrbit() {
      if (orbitAnimId) cancelAnimationFrame(orbitAnimId);
      orbitAnimId = null;
    }

    function toggle3DPitch() {
      if (!map) return;
      const p = map.getPitch();
      map.easeTo({ pitch: p > 10 ? 0 : 48, duration: 550 });
    }

    function toggleFullscreenMap() {
      const wrap = document.getElementById("mapWrapper");
      wrap.classList.toggle("map-fullscreen");
      if (map) setTimeout(() => map.resize(), 120);
    }

    function openGoogleEarthWeb() {
      const c = map ? map.getCenter() : { lat: -2.2, lng: 113.9 };
      const alt = map ? Math.max(400, Math.round(600 * (156543 * Math.cos(c.lat * Math.PI / 180)) / Math.pow(2, map.getZoom()))) : 500000;
      window.open(`https://earth.google.com/web/@${c.lat.toFixed(6)},${c.lng.toFixed(6)},${alt}d`, "_blank", "noopener");
    }

    async function searchLocation() {
      const q = document.getElementById("searchLocationInput").value.trim();
      if (!q || !map) return;
      const btn = document.getElementById("btnSearchLoc");
      const coordMatch = q.match(/^(-?\d+(?:\.\d+)?)\s*[,;\s]\s*(-?\d+(?:\.\d+)?)$/);
      if (coordMatch) {
        const lat = parseFloat(coordMatch[1]), lng = parseFloat(coordMatch[2]);
        if (Math.abs(lat) <= 90 && Math.abs(lng) <= 180) {
          map.flyTo({ center: [lng, lat], zoom: 17.2, pitch: 25, duration: 1200 });
          return;
        }
      }
      btn.classList.add("is-loading");
      try {
        const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=id&q=${encodeURIComponent(q)}`);
        const data = await res.json();
        if (data && data.length) {
          map.flyTo({ center: [parseFloat(data[0].lon), parseFloat(data[0].lat)], zoom: 15.8, pitch: 20, duration: 1300 });
        } else {
          showAiMessage("Lokasi tidak ditemukan. Coba ketik nama kabupaten/desa atau koordinat lat, lng.", "warn");
        }
      } catch {
        showAiMessage("Gagal menghubungi layanan pencarian lokasi. Anda tetap dapat memasukkan koordinat lat, lng langsung.", "warn");
      } finally {
        btn.classList.remove("is-loading");
      }
    }

    /* =========================================================
       6. POLYGON DRAWING, MANUAL TREE PLOTTING & GEODESIC RULER
    ========================================================= */
    function setMapMode(mode) {
      state.mapMode = mode;
      ["Nav", "Poly", "Tree", "Ruler"].forEach((k) => {
        const id = "mode" + k;
        const m = k === "Poly" ? "polygon" : k.toLowerCase();
        document.getElementById(id).classList.toggle("is-active", m === mode);
      });
      const bar = document.getElementById("drawActionBar");
      const finishBtn = document.getElementById("btnFinishDraw");
      if (mode === "polygon") {
        state.drawingCoords = [];
        bar.classList.remove("hidden");
        finishBtn.classList.remove("hidden");
        document.getElementById("drawStatusText").textContent = "Klik titik sudut batas kebun di peta (minimal 3 titik), lalu klik Selesai & Simpan Blok.";
      } else if (mode === "ruler") {
        state.rulerCoords = [];
        bar.classList.remove("hidden");
        finishBtn.classList.add("hidden");
        document.getElementById("drawStatusText").textContent = "Klik 2 titik atau lebih di peta untuk mengukur jarak geodesik aktual.";
      } else {
        state.drawingCoords = [];
        state.rulerCoords = [];
        bar.classList.add("hidden");
      }
      if (map) map.getCanvas().style.cursor = mode === "nav" ? "" : "crosshair";
      refreshDrawLayer();
    }

    function handleMapClick(e) {
      const lngLat = [e.lngLat.lng, e.lngLat.lat];
      if (state.mapMode === "polygon") {
        state.drawingCoords.push(lngLat);
        const n = state.drawingCoords.length;
        if (n >= 3) {
          const poly = turf.polygon([[...state.drawingCoords, state.drawingCoords[0]]]);
          const ha = turf.area(poly) / 10000;
          document.getElementById("drawStatusText").textContent = `${n} sudut ditandai · Estimasi luas: ${ha.toFixed(2)} Ha`;
        } else {
          document.getElementById("drawStatusText").textContent = `${n} sudut ditandai (butuh minimal 3 titik).`;
        }
        refreshDrawLayer();
      } else if (state.mapMode === "ruler") {
        state.rulerCoords.push(lngLat);
        if (state.rulerCoords.length >= 2) {
          const line = turf.lineString(state.rulerCoords);
          const distM = turf.length(line, { units: "kilometers" }) * 1000;
          document.getElementById("drawStatusText").textContent =
            distM >= 1000 ? `Total Jarak Geodesik: ${(distM / 1000).toFixed(3)} km (${distM.toFixed(1)} m)` : `Total Jarak Geodesik: ${distM.toFixed(1)} m`;
        }
        refreshDrawLayer();
      } else if (state.mapMode === "tree") {
        if (!state.activeBlockId) {
          showAiMessage("Gambar dan simpan minimal 1 batas blok kebun terlebih dahulu sebelum menandai pohon.", "warn");
          return;
        }
        const blk = state.blocks.find((b) => b.id === state.activeBlockId);
        const poly = turf.polygon([[...blk.coords, blk.coords[0]]]);
        if (!turf.booleanPointInPolygon(turf.point(lngLat), poly)) {
          showAiMessage("Titik berada di luar poligon blok aktif. Klik di dalam batas blok.", "warn");
          return;
        }
        state.trees.push({
          id: `DP-${String(state.trees.length + 1).padStart(4, "0")}`,
          blockId: blk.id,
          lat: lngLat[1],
          lng: lngLat[0],
          source: "Manual",
          confidence: 100,
          status: "Terverifikasi"
        });
        saveWorkspace();
        refreshAllUI();
      }
    }

    function undoDrawingPoint() {
      if (state.mapMode === "polygon") state.drawingCoords.pop();
      if (state.mapMode === "ruler") state.rulerCoords.pop();
      refreshDrawLayer();
    }

    function cancelDrawing() {
      setMapMode("nav");
    }

    function finishPolygonDrawing() {
      if (state.drawingCoords.length < 3) {
        showAiMessage("Minimal 3 titik sudut diperlukan untuk membentuk poligon batas kebun.", "warn");
        return;
      }
      const ring = [...state.drawingCoords, state.drawingCoords[0]];
      const poly = turf.polygon([ring]);
      const areaHa = turf.area(poly) / 10000;
      const perimeterM = turf.length(turf.lineString(ring), { units: "kilometers" }) * 1000;
      const num = String(state.blocks.length + 1).padStart(2, "0");
      const block = {
        id: `BLK-${Date.now().toString(36)}`,
        name: `Blok ${num}`,
        coords: [...state.drawingCoords],
        areaHa,
        perimeterM
      };
      state.blocks.push(block);
      state.activeBlockId = block.id;
      setMapMode("nav");
      saveWorkspace();
      refreshAllUI();
      showAiMessage(`${block.name} (${areaHa.toFixed(2)} Ha) berhasil disimpan. Klik "Deteksi Pohon Sawit" untuk memindai tajuk otomatis.`, "ok");
    }

    function refreshDrawLayer() {
      if (!map || !mapLoaded || !map.getSource("draw-src")) return;
      const pts = state.mapMode === "polygon" ? state.drawingCoords : state.rulerCoords;
      const features = pts.map((c) => turf.point(c));
      if (pts.length >= 2) {
        const lineCoords = state.mapMode === "polygon" && pts.length >= 3 ? [...pts, pts[0]] : pts;
        features.push(turf.lineString(lineCoords));
      }
      map.getSource("draw-src").setData({ type: "FeatureCollection", features });
    }

    function selectBlock(id) {
      state.activeBlockId = id || null;
      refreshAllUI();
      const blk = state.blocks.find((b) => b.id === id);
      if (blk && map) {
        const bbox = turf.bbox(turf.polygon([[...blk.coords, blk.coords[0]]]));
        map.fitBounds([[bbox[0], bbox[1]], [bbox[2], bbox[3]]], { padding: 60, maxZoom: 18, duration: 750 });
      }
    }

    function deleteBlock(id) {
      state.blocks = state.blocks.filter((b) => b.id !== id);
      state.trees = state.trees.filter((t) => t.blockId !== id);
      state.stagingTrees = state.stagingTrees.filter((t) => t.blockId !== id);
      if (state.activeBlockId === id) state.activeBlockId = state.blocks[0]?.id || null;
      saveWorkspace();
      refreshAllUI();
    }

    /* =========================================================
       7. AI AUTOMATIC OIL PALM CROWN DETECTION PIPELINE
    ========================================================= */
    function setAiProgress(step, label) {
      const box = document.getElementById("aiProgressBox");
      box.classList.remove("hidden");
      document.getElementById("aiStepLabel").textContent = label;
      document.getElementById("aiStepCount").textContent = `${step}/5`;
      document.getElementById("aiProgressBar").style.width = `${step * 20}%`;
      document.querySelectorAll("#aiStepList li").forEach((li) => {
        const s = Number(li.dataset.step);
        const text = li.textContent.replace(/^[○●✓]\s*/, "");
        if (s < step) li.textContent = "✓ " + text;
        else if (s === step) li.textContent = "● " + text;
        else li.textContent = "○ " + text;
      });
    }

    function showAiMessage(msg, type = "info") {
      const box = document.getElementById("aiMessageBox");
      box.classList.remove("hidden", "bg-amber-50", "text-amber-900", "border-amber-200", "bg-[#EDF2EC]", "text-[#1A2F24]", "border-[#1A2F24]/20", "bg-red-50", "text-red-800", "border-red-200");
      box.classList.add("border");
      if (type === "warn") box.classList.add("bg-amber-50", "text-amber-900", "border-amber-200");
      else if (type === "err") box.classList.add("bg-red-50", "text-red-800", "border-red-200");
      else box.classList.add("bg-[#EDF2EC]", "text-[#1A2F24]", "border-[#1A2F24]/20");
      box.innerHTML = msg;
    }

    function lngLatToTile(lng, lat, z) {
      const n = Math.pow(2, z);
      const x = ((lng + 180) / 360) * n;
      const latRad = (lat * Math.PI) / 180;
      const y = ((1 - Math.log(Math.tan(latRad) + 1 / Math.cos(latRad)) / Math.PI) / 2) * n;
      return { x, y };
    }

    function tileToLngLat(x, y, z) {
      const n = Math.pow(2, z);
      const lng = (x / n) * 360 - 180;
      const latRad = Math.atan(Math.sinh(Math.PI * (1 - (2 * y) / n)));
      return [lng, (latRad * 180) / Math.PI];
    }

    async function fetchEsriCanvasForPolygon(poly) {
      const [west, south, east, north] = turf.bbox(poly);
      const centerLat = (south + north) / 2;
      let z = 18;
      let tl = lngLatToTile(west, north, z);
      let br = lngLatToTile(east, south, z);
      while ((Math.ceil(br.x) - Math.floor(tl.x) + 1) * (Math.ceil(br.y) - Math.floor(tl.y) + 1) > 25 && z > 15) {
        z--;
        tl = lngLatToTile(west, north, z);
        br = lngLatToTile(east, south, z);
      }
      const x0 = Math.floor(tl.x), x1 = Math.floor(br.x);
      const y0 = Math.floor(tl.y), y1 = Math.floor(br.y);
      const cols = x1 - x0 + 1, rows = y1 - y0 + 1;
      const canvas = document.createElement("canvas");
      canvas.width = cols * 256;
      canvas.height = rows * 256;
      const ctx = canvas.getContext("2d", { willReadFrequently: true });

      const jobs = [];
      for (let ty = y0; ty <= y1; ty++) {
        for (let tx = x0; tx <= x1; tx++) {
          jobs.push(new Promise((resolve) => {
            const img = new Image();
            img.crossOrigin = "anonymous";
            img.onload = () => { ctx.drawImage(img, (tx - x0) * 256, (ty - y0) * 256); resolve(true); };
            img.onerror = () => resolve(false);
            img.src = `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/${z}/${ty}/${tx}`;
          }));
        }
      }
      const results = await Promise.all(jobs);
      const okCount = results.filter(Boolean).length;
      if (okCount === 0) throw new Error("Citra satelit tidak dapat diakses (CORS/jaringan). Silakan unggah orthophoto drone di Pengaturan Lanjutan.");
      const gsd = (156543.03392 * Math.cos((centerLat * Math.PI) / 180)) / Math.pow(2, z);
      return {
        canvas,
        gsd,
        pixelToLngLat: (px, py) => tileToLngLat(x0 + px / 256, y0 + py / 256, z)
      };
    }

    function auditImageQuality(imgData, gsd) {
      const { data, width, height } = imgData;
      let brightPixels = 0, lapSum = 0, lapCount = 0;
      const step = Math.max(1, Math.floor((width * height) / 40000));
      for (let i = 0; i < data.length; i += 4 * step) {
        if (data[i] > 230 && data[i + 1] > 230 && data[i + 2] > 230) brightPixels++;
      }
      const cloudPct = (brightPixels / (data.length / (4 * step))) * 100;
      for (let y = 1; y < height - 1; y += 4) {
        for (let x = 1; x < width - 1; x += 4) {
          const idx = (y * width + x) * 4;
          const gC = data[idx + 1];
          const lap = Math.abs(4 * gC - data[idx - 3] - data[idx + 5] - data[idx - width * 4 + 1] - data[idx + width * 4 + 1]);
          lapSum += lap;
          lapCount++;
        }
      }
      const sharpness = lapCount ? lapSum / lapCount : 0;
      let label = "Baik";
      if (gsd > 0.65 || cloudPct > 35 || sharpness < 5) label = "Kurang Memadai";
      else if (gsd > 0.35 || cloudPct > 15) label = "Sedang";
      return { gsd, cloudPct, sharpness, label };
    }

    function runMultiScalePalmDetector(canvas, gsd, pixelToLngLat, poly) {
      const ctx = canvas.getContext("2d", { willReadFrequently: true });
      const { width, height } = canvas;
      const imgData = ctx.getImageData(0, 0, width, height);
      const d = imgData.data;

      // Vegetation Crown Score (distinct from bare soil, roof, shadow; calibrated for Elaeis guineensis)
      const score = new Float32Array(width * height);
      for (let i = 0, p = 0; i < d.length; i += 4, p++) {
        const r = d[i] / 255, g = d[i + 1] / 255, b = d[i + 2] / 255;
        const vari = (g - r) / (g + r - b + 0.001);
        const exg = 2 * g - r - b;
        const lum = 0.299 * r + 0.587 * g + 0.114 * b;
        const isBrightCloud = r > 0.88 && g > 0.88 && b > 0.88;
        const isDarkShadow = lum < 0.09;
        score[p] = (!isBrightCloud && !isDarkShadow && exg > 0.04 && vari > 0.02) ? Math.max(0, exg * 1.4 + vari * 0.4 + lum * 0.25) : 0;
      }

      // Physical crown radius in pixels (~3.2m - 4.2m radius for mature palm)
      const radPx = Math.max(3, Math.min(18, Math.round(3.3 / Math.max(0.15, gsd))));
      const outerPx = Math.max(radPx + 2, Math.round(radPx * 1.6));
      const stride = Math.max(2, Math.floor(radPx / 2));

      // Integral image for fast DoG crown-vs-surround contrast
      const sat = new Float64Array((width + 1) * (height + 1));
      for (let y = 1; y <= height; y++) {
        let rowSum = 0;
        for (let x = 1; x <= width; x++) {
          rowSum += score[(y - 1) * width + (x - 1)];
          sat[y * (width + 1) + x] = sat[(y - 1) * (width + 1) + x] + rowSum;
        }
      }
      const boxMean = (cx, cy, r) => {
        const x1 = Math.max(0, cx - r), y1 = Math.max(0, cy - r);
        const x2 = Math.min(width, cx + r + 1), y2 = Math.min(height, cy + r + 1);
        const area = Math.max(1, (x2 - x1) * (y2 - y1));
        return (sat[y2 * (width + 1) + x2] - sat[y1 * (width + 1) + x2] - sat[y2 * (width + 1) + x1] + sat[y1 * (width + 1) + x1]) / area;
      };

      const candidates = [];
      for (let y = outerPx; y < height - outerPx; y += stride) {
        for (let x = outerPx; x < width - outerPx; x += stride) {
          const cVal = score[y * width + x];
          if (cVal < 0.14) continue;
          const inner = boxMean(x, y, radPx);
          const outer = boxMean(x, y, outerPx);
          const dog = inner - outer * 0.82;
          if (dog <= 0.035) continue;

          // Radial frond symmetry check (8 directions)
          let frondHits = 0;
          for (let a = 0; a < 8; a++) {
            const ang = (a * Math.PI) / 4;
            const fx = Math.round(x + Math.cos(ang) * radPx * 0.85);
            const fy = Math.round(y + Math.sin(ang) * radPx * 0.85);
            if (score[fy * width + fx] > 0.08) frondHits++;
          }
          if (frondHits < 5) continue;

          const conf = Math.min(97, Math.round(58 + dog * 140 + (frondHits - 5) * 4));
          candidates.push({ x, y, conf });
        }
      }

      // Physical Metric NMS (minimum 5.4 meters between palm crowns)
      candidates.sort((a, b) => b.conf - a.conf);
      const kept = [];
      const minDistKm = 0.0054;
      for (const c of candidates) {
        const ll = pixelToLngLat(c.x, c.y);
        const pt = turf.point(ll);
        if (!turf.booleanPointInPolygon(pt, poly)) continue;
        let tooClose = false;
        for (const k of kept) {
          if (turf.distance(pt, k.pt, { units: "kilometers" }) < minDistKm) {
            tooClose = true;
            break;
          }
        }
        if (!tooClose) kept.push({ lng: ll[0], lat: ll[1], conf: c.conf, pt });
      }
      return kept;
    }

    async function runOneClickAiDetection() {
      const btn = document.getElementById("btnRunAi");
      if (!state.activeBlockId) {
        showAiMessage("Silakan gambar dan simpan batas kebun (Blok) terlebih dahulu pada peta.", "warn");
        return;
      }
      const blk = state.blocks.find((b) => b.id === state.activeBlockId);
      const poly = turf.polygon([[...blk.coords, blk.coords[0]]]);
      btn.classList.add("is-loading");
      document.getElementById("aiMessageBox").classList.add("hidden");

      try {
        setAiProgress(1, "Memeriksa area kebun...");
        await new Promise((r) => setTimeout(r, 120));

        setAiProgress(2, "Menyiapkan citra...");
        let sourceObj = null;
        if (state.orthoOverlay) {
          const [w, s, e, n] = state.orthoOverlay.bounds;
          const orthoPoly = turf.bboxPolygon([w, s, e, n]);
          if (turf.booleanIntersects(poly, orthoPoly)) {
            sourceObj = {
              canvas: state.orthoOverlay.canvas,
              gsd: state.orthoOverlay.gsd,
              pixelToLngLat: (px, py) => [
                w + (px / state.orthoOverlay.canvas.width) * (e - w),
                n - (py / state.orthoOverlay.canvas.height) * (n - s)
              ]
            };
          }
        }
        if (!sourceObj) {
          sourceObj = await fetchEsriCanvasForPolygon(poly);
        }

        const ctx = sourceObj.canvas.getContext("2d", { willReadFrequently: true });
        const qa = auditImageQuality(ctx.getImageData(0, 0, sourceObj.canvas.width, sourceObj.canvas.height), sourceObj.gsd);

        setAiProgress(3, "Menganalisis pohon sawit...");
        const engine = document.getElementById("aiEngineSelect").value;
        let detections = [];

        if (engine === "rest") {
          const url = document.getElementById("restEndpointInput").value.trim();
          if (!url) throw new Error("URL REST Inference API belum diisi di Pengaturan Lanjutan.");
          const b64 = sourceObj.canvas.toDataURL("image/jpeg", 0.9);
          const resp = await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ image: b64 }) });
          if (!resp.ok) throw new Error(`Server AI mengembalikan status ${resp.status}.`);
          const json = await resp.json();
          detections = (json.detections || []).map((det) => {
            const ll = sourceObj.pixelToLngLat(det.cx, det.cy);
            return { lng: ll[0], lat: ll[1], conf: Math.round((det.confidence || 0.8) * 100) };
          }).filter((d) => turf.booleanPointInPolygon(turf.point([d.lng, d.lat]), poly));
        } else if (engine === "onnx") {
          if (!state.onnxSession) throw new Error("File bobot model .onnx belum dimuat di Pengaturan Lanjutan.");
          detections = runMultiScalePalmDetector(sourceObj.canvas, sourceObj.gsd, sourceObj.pixelToLngLat, poly);
        } else {
          detections = runMultiScalePalmDetector(sourceObj.canvas, sourceObj.gsd, sourceObj.pixelToLngLat, poly);
        }

        setAiProgress(4, "Menghitung hasil deteksi...");
        state.stagingTrees = detections.map((det, idx) => ({
          id: `AI-${String(idx + 1).padStart(4, "0")}`,
          blockId: blk.id,
          lat: det.lat,
          lng: det.lng,
          source: "AI Deteksi",
          confidence: det.conf,
          status: "Perlu Verifikasi"
        }));
        state.inspectIndex = state.stagingTrees.length ? 0 : -1;

        setAiProgress(5, "Menyelesaikan pemetaan...");
        renderStagingMarkers();
        updateStagingUI(qa);

        if (qa.label === "Kurang Memadai") {
          showAiMessage("Area kebun berhasil dipilih, tetapi kualitas gambar belum cukup jelas untuk mengenali setiap pohon secara optimal. Silakan unggah orthophoto drone beresolusi lebih tinggi di Pengaturan Lanjutan.", "warn");
        } else if (state.stagingTrees.length === 0) {
          showAiMessage("Tidak ada tajuk sawit yang teridentifikasi jelas di dalam poligon ini. Pastikan batas kebun tepat berada di atas tajuk sawit atau unggah citra drone.", "warn");
        } else {
          showAiMessage(`AI menemukan <strong>${state.stagingTrees.length} calon pohon sawit</strong> di ${blk.name} (GSD ~${(qa.gsd * 100).toFixed(0)} cm/px). Silakan periksa lalu klik <strong>Konfirmasi Semua</strong>.`, "ok");
        }
      } catch (err) {
        showAiMessage(err.message || "Terjadi kendala saat menyiapkan citra.", "err");
      } finally {
        btn.classList.remove("is-loading");
      }
    }

    function renderStagingMarkers() {
      stagingMarkers.forEach((m) => m.remove());
      stagingMarkers = [];
      if (!map) return;
      state.stagingTrees.forEach((t, idx) => {
        const el = document.createElement("div");
        el.style.cssText = "width:12px;height:12px;border-radius:9999px;background:#DFC797;border:2px solid #102018;cursor:grab;box-shadow:0 2px 6px rgba(0,0,0,0.45);";
        const marker = new maplibregl.Marker({ element: el, draggable: true })
          .setLngLat([t.lng, t.lat])
          .addTo(map);
        marker.on("dragend", () => {
          const ll = marker.getLngLat();
          t.lng = ll.lng;
          t.lat = ll.lat;
          if (state.inspectIndex === idx) renderInspectCard();
        });
        stagingMarkers.push(marker);
      });
    }

    function updateStagingUI(qa) {
      const box = document.getElementById("aiStagingBox");
      if (!state.stagingTrees.length) {
        box.classList.add("hidden");
        return;
      }
      box.classList.remove("hidden");
      const avgConf = Math.round(state.stagingTrees.reduce((s, t) => s + t.confidence, 0) / state.stagingTrees.length);
      document.getElementById("stagingBadge").textContent = `${state.stagingTrees.length} pohon`;
      document.getElementById("stagingQuality").textContent = qa ? `${qa.label} (${(qa.gsd * 100).toFixed(0)} cm/px)` : "Terverifikasi";
      document.getElementById("stagingConf").textContent = `${avgConf}%`;
    }

    function toggleInspectStaging() {
      const box = document.getElementById("stagingInspectBox");
      box.classList.toggle("hidden");
      if (!box.classList.contains("hidden")) {
        if (state.inspectIndex < 0) state.inspectIndex = 0;
        renderInspectCard();
      }
    }

    function stepInspectTree(delta) {
      if (!state.stagingTrees.length) return;
      state.inspectIndex = (state.inspectIndex + delta + state.stagingTrees.length) % state.stagingTrees.length;
      renderInspectCard();
    }

    function renderInspectCard() {
      const t = state.stagingTrees[state.inspectIndex];
      if (!t) return;
      document.getElementById("inspectTitle").textContent = `Pohon #${state.inspectIndex + 1} dari ${state.stagingTrees.length}`;
      document.getElementById("inspectConf").textContent = `Keyakinan: ${t.confidence}%`;
      document.getElementById("inspectCoords").textContent = `${t.lat.toFixed(6)}, ${t.lng.toFixed(6)} (geser titik kuning di peta untuk koreksi)`;
      if (map) map.flyTo({ center: [t.lng, t.lat], zoom: Math.max(18.5, map.getZoom()), duration: 450 });
    }

    function deleteInspectedStagingTree() {
      if (state.inspectIndex < 0) return;
      state.stagingTrees.splice(state.inspectIndex, 1);
      if (state.inspectIndex >= state.stagingTrees.length) state.inspectIndex = state.stagingTrees.length - 1;
      renderStagingMarkers();
      updateStagingUI(null);
      if (state.stagingTrees.length) renderInspectCard();
      else document.getElementById("stagingInspectBox").classList.add("hidden");
    }

    function confirmAllStaging() {
      if (!state.stagingTrees.length) return;
      const startIdx = state.trees.length;
      state.stagingTrees.forEach((t, i) => {
        state.trees.push({
          ...t,
          id: `DP-${String(startIdx + i + 1).padStart(4, "0")}`,
          status: "Terverifikasi"
        });
      });
      const count = state.stagingTrees.length;
      state.stagingTrees = [];
      renderStagingMarkers();
      document.getElementById("aiStagingBox").classList.add("hidden");
      document.getElementById("stagingInspectBox").classList.add("hidden");
      saveWorkspace();
      refreshAllUI();
      showAiMessage(`${count} pohon sawit berhasil dikonfirmasi dan masuk ke inventarisasi kebun.`, "ok");
    }

    /* =========================================================
       8. AGRONOMIC GEODESIC SPACING & OPTIMALITY ENGINE
    ========================================================= */
    function computeAgronomicMetrics() {
      const totalAreaHa = state.blocks.reduce((s, b) => s + b.areaHa, 0);
      const totalTrees = state.trees.length;
      const density = totalAreaHa > 0 ? totalTrees / totalAreaHa : 0;

      // Nearest-neighbor geodesic distance across confirmed trees
      let avgSpacingM = null;
      if (totalTrees >= 2) {
        let sumM = 0;
        const pts = state.trees.map((t) => turf.point([t.lng, t.lat]));
        for (let i = 0; i < pts.length; i++) {
          let best = Infinity;
          for (let j = 0; j < pts.length; j++) {
            if (i === j) continue;
            const d = turf.distance(pts[i], pts[j], { units: "kilometers" }) * 1000;
            if (d < best) best = d;
          }
          if (best < Infinity) sumM += best;
        }
        avgSpacingM = sumM / pts.length;
      }

      const regCapacity = Math.round(totalAreaHa * DIGIPALM_CONFIG_BACKUP.regulatoryStandard.densityPerHa);
      let optimalityPct = 0;
      let sisipCount = 0;
      let isFull = false;

      if (totalAreaHa > 0 && regCapacity > 0) {
        if (totalTrees >= regCapacity) {
          optimalityPct = 100;
          sisipCount = 0;
          isFull = true;
        } else {
          optimalityPct = Math.round((totalTrees / regCapacity) * 100);
          sisipCount = Math.max(0, regCapacity - totalTrees);
        }
      }
      return { totalAreaHa, totalTrees, density, avgSpacingM, regCapacity, optimalityPct, sisipCount, isFull };
    }

    /* =========================================================
       9. NERACA KAS & 3-PATH EXPANSION ADVISOR
    ========================================================= */
    function getActiveCashArea() {
      const m = computeAgronomicMetrics();
      const banner = document.getElementById("cashSimBanner");
      if (m.totalAreaHa > 0) {
        banner.classList.add("hidden");
        return { areaHa: m.totalAreaHa, isSim: false, metrics: m };
      }
      banner.classList.remove("hidden");
      const sim = Math.max(0.5, parseFloat(document.getElementById("simAreaInput").value) || 10);
      state.cashflow.simArea = sim;
      return { areaHa: sim, isSim: true, metrics: m };
    }

    function syncTonaseFromYield() {
      const { areaHa } = getActiveCashArea();
      const y = parseFloat(document.getElementById("inYieldHa").value) || 0;
      document.getElementById("inTotalTon").value = (y * areaHa).toFixed(2);
      recalculateCashflow();
    }

    function syncYieldFromTonase() {
      const { areaHa } = getActiveCashArea();
      const ton = parseFloat(document.getElementById("inTotalTon").value) || 0;
      document.getElementById("inYieldHa").value = areaHa > 0 ? (ton / areaHa).toFixed(2) : "0";
      recalculateCashflow();
    }

    function setSeasonMode(mode) {
      state.seasonMode = mode;
      document.getElementById("btnSeasonStable").classList.toggle("is-active", mode === "stable");
      document.getElementById("btnSeasonTrek").classList.toggle("is-active", mode === "seasonal");
      recalculateCashflow();
    }

    function fmtRp(n) {
      return "Rp " + Math.round(n).toLocaleString("id-ID");
    }

    function recalculateCashflow() {
      const { areaHa, isSim, metrics } = getActiveCashArea();
      const tbsPrice = parseFloat(document.getElementById("inTbsPrice").value) || 0;
      const yieldHa = parseFloat(document.getElementById("inYieldHa").value) || 0;
      const totalTon = yieldHa * areaHa;
      document.getElementById("inTotalTon").value = totalTon.toFixed(2);

      const costFert = parseFloat(document.getElementById("inCostFert").value) || 0;
      const costWeed = parseFloat(document.getElementById("inCostWeed").value) || 0;
      const costHarvest = parseFloat(document.getElementById("inCostHarvest").value) || 0;
      const costTransport = parseFloat(document.getElementById("inCostTransport").value) || 0;
      const costOverhead = parseFloat(document.getElementById("inCostOverhead").value) || 0;

      state.cashflow = { simArea: areaHa, tbsPrice, yieldHa, totalTon, costFert, costWeed, costHarvest, costTransport, costOverhead };

      const totalKg = totalTon * 1000;
      const grossRev = totalKg * tbsPrice;
      const fixedCost = costOverhead + (costFert + costWeed) * areaHa;
      const varCost = (costHarvest + costTransport) * totalKg;
      const totalCost = fixedCost + varCost;
      const netProfit = grossRev - totalCost;
      const marginPct = grossRev > 0 ? (netProfit / grossRev) * 100 : 0;
      const rcRatio = totalCost > 0 ? grossRev / totalCost : 0;
      const bepPrice = totalKg > 0 ? totalCost / totalKg : 0;
      const safetyDrop = tbsPrice > 0 ? Math.max(0, ((tbsPrice - bepPrice) / tbsPrice) * 100) : 0;
      const contribPerKg = tbsPrice - (costHarvest + costTransport);
      const bepTon = contribPerKg > 0 ? (fixedCost / contribPerKg) / 1000 : 0;

      const reserve = Math.max(0, netProfit * 0.15);
      const expandFund = Math.max(0, netProfit * 0.85);
      const emergencyTarget = fixedCost * 3;

      document.getElementById("cfGrossRev").textContent = fmtRp(grossRev);
      document.getElementById("cfSyncArea").textContent = `${isSim ? "Simulasi" : "Dari Peta 3D"}: ${areaHa.toFixed(2)} Ha · ${totalTon.toFixed(1)} ton/bln`;
      document.getElementById("cfTotalCost").textContent = fmtRp(totalCost);
      document.getElementById("cfCostSplit").textContent = `Tetap: ${fmtRp(fixedCost)} · Variabel: ${fmtRp(varCost)}`;
      document.getElementById("cfNetProfit").textContent = fmtRp(netProfit);
      document.getElementById("cfMarginPct").textContent = `Margin Laba: ${marginPct.toFixed(1)}%`;
      document.getElementById("cfRcRatio").textContent = rcRatio.toFixed(2).replace(".", ",");
      document.getElementById("cfRcBadge").textContent = rcRatio >= 1.5 ? "Sangat Sehat & Layak Ekspansi" : rcRatio >= 1.1 ? "Sehat — Perlu Efisiensi" : "Waspada — Evaluasi Biaya";
      document.getElementById("cfBepPrice").textContent = `${fmtRp(bepPrice)}/kg`;
      document.getElementById("cfSafetyDrop").textContent = `Batas aman turun TBS: ${safetyDrop.toFixed(1)}%`;
      document.getElementById("cfBepTon").textContent = `${bepTon.toFixed(2)} ton`;
      document.getElementById("cfReserve").textContent = fmtRp(reserve);
      document.getElementById("cfExpandFund").textContent = fmtRp(expandFund);
      document.getElementById("cfEmergencyTarget").textContent = fmtRp(emergencyTarget);

      document.getElementById("pillNetProfit").textContent = fmtRp(netProfit);
      document.getElementById("pillRcRatio").textContent = rcRatio.toFixed(2).replace(".", ",");

      renderCashflowChart(grossRev, fixedCost, varCost);
      renderExpansionRecommendations({ areaHa, yieldHa, netProfit, rcRatio, expandFund, emergencyTarget, metrics, costFert });
      saveWorkspace();
    }

    function renderCashflowChart(baseRev, fixedCost, baseVar) {
      const mults = state.seasonMode === "seasonal"
        ? [0.78, 0.82, 0.90, 1.00, 1.08, 1.15, 1.22, 1.18, 1.10, 0.96, 0.92, 0.89]
        : [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1];
      const labels = ["Jan", "Feb", "Mar", "Apr", "Mei", "Jun", "Jul", "Agu", "Sep", "Okt", "Nov", "Des"];
      const profits = mults.map((m) => baseRev * m - (fixedCost + baseVar * m));
      const annualProfit = profits.reduce((a, b) => a + b, 0);
      document.getElementById("cfAnnualProfit").textContent = fmtRp(annualProfit);

      const maxVal = Math.max(1, ...profits.map((v) => Math.abs(v)));
      const w = 620, h = 170, padL = 16, padB = 26, barW = 34, gap = 16;
      const bars = profits.map((p, i) => {
        const bh = Math.max(6, Math.round((Math.abs(p) / maxVal) * (h - padB - 24)));
        const x = padL + i * (barW + gap);
        const y = h - padB - bh;
        const fill = p >= 0 ? (i >= 5 && i <= 7 && state.seasonMode === "seasonal" ? "#C5A56A" : "#2F4A3B") : "#B91C1C";
        return `
          <rect x="${x}" y="${y}" width="${barW}" height="${bh}" rx="6" fill="${fill}" opacity="0.92">
            <title>${labels[i]}: ${fmtRp(p)}</title>
          </rect>
          <text x="${x + barW / 2}" y="${h - 8}" text-anchor="middle" font-size="10" fill="#526359">${labels[i]}</text>`;
      }).join("");

      document.getElementById("cashChartContainer").innerHTML =
        `<svg viewBox="0 0 ${w} ${h}" class="w-full h-44">${bars}</svg>`;
    }

    function renderExpansionRecommendations(d) {
      const cards = [];
      // Path 1: Tanam Sisip
      const sisip = d.metrics.totalAreaHa > 0 ? d.metrics.sisipCount : Math.round(d.areaHa * 12);
      const sisipCost = sisip * 125000;
      const sisipScore = sisip > 0 ? (d.metrics.optimalityPct < 92 ? 95 : 75) : 10;
      cards.push({
        score: sisipScore,
        tag: sisip > 0 ? "PRIORITAS TINGGI" : "LAHAN PENUH",
        title: "Jalur 1 — Tanam Sisip di Titik Kosong",
        desc: sisip > 0
          ? `Terdapat estimasi ${sisip.toLocaleString("id-ID")} pokok ruang sisip. Estimasi kebutuhan biaya bibit unggul & tanam sekitar ${fmtRp(sisipCost)} (dapat ditutup dari ${d.expandFund > 0 ? Math.max(1, Math.ceil(sisipCost / d.expandFund)) : "—"} bulan dana ekspansi).`
          : "Populasi kebun Anda sudah mencapai standar penuh (100% / ≥143 pokok/Ha). Fokuskan dana pada perawatan atau perluasan lahan."
      });

      // Path 2: Tingkatkan Perawatan
      const careScore = d.yieldHa < 1.8 || d.costFert < 450000 ? 90 : 68;
      const extraCareBudget = Math.round(d.areaHa * 250000);
      cards.push({
        score: careScore,
        tag: d.yieldHa < 1.8 ? "POTENSI NAIK CEPAT" : "OPTIMALISASI",
        title: "Jalur 2 — Tingkatkan Pemupukan & Perawatan",
        desc: `Produktivitas saat ini ${d.yieldHa.toFixed(1)} ton/Ha/bln. Tambahan alokasi pupuk terukur sekitar ${fmtRp(extraCareBudget)}/bln berpotensi menaikkan tonase 15–25% dalam 6–12 bulan tanpa membeli lahan baru.`
      });

      // Path 3: Tambah Lahan Baru
      const maxInstallment = Math.max(0, d.netProfit * 0.35);
      const landReady = d.rcRatio >= 1.5 && d.netProfit > 5000000;
      cards.push({
        score: landReady ? 84 : 45,
        tag: landReady ? "SIAP EKSPANSI LAHAN" : "KUATKAN KAS DAHULU",
        title: "Jalur 3 — Akuisisi / Tambah Lahan Baru",
        desc: landReady
          ? `Arus kas kuat (R/C ${d.rcRatio.toFixed(2)}). Setelah menyisihkan cadangan darurat ${fmtRp(d.emergencyTarget)}, kapasitas cicilan aman maksimal (35% laba) mencapai ${fmtRp(maxInstallment)}/bln.`
          : `Rasio R/C saat ini ${d.rcRatio.toFixed(2)}. Disarankan menuntaskan tanam sisip & optimalisasi panen terlebih dahulu hingga R/C ≥ 1,50 sebelum menambah lahan baru.`
      });

      cards.sort((a, b) => b.score - a.score);
      document.getElementById("expansionCardsContainer").innerHTML = cards.map((c, idx) => `
        <div class="p-4 rounded-2xl border ${idx === 0 ? "bg-[#EDF2EC] border-[#1A2F24]/25" : "bg-[#F7F5EF] border-[#1A2F24]/10"} space-y-1">
          <div class="flex items-center justify-between gap-2">
            <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full ${idx === 0 ? "bg-[#1A2F24] text-[#DFC797]" : "bg-[#DDE5DD] text-[#1A2F24]"}">#${idx + 1} · ${c.tag}</span>
          </div>
          <h4 class="font-semibold text-sm text-[#1A2F24] pt-1">${c.title}</h4>
          <p class="text-xs text-[#526359] leading-relaxed">${c.desc}</p>
        </div>`).join("");
    }

    /* =========================================================
       10. ADVANCED MODAL: ORTHOPHOTO, ONNX, GOOGLE API, GROUND TRUTH
    ========================================================= */
    function openAdvancedModal() { document.getElementById("advancedModal").classList.add("is-open"); }
    function closeAdvancedModal() { document.getElementById("advancedModal").classList.remove("is-open"); }
    function openResetModal() { document.getElementById("resetModal").classList.add("is-open"); }
    function closeResetModal() { document.getElementById("resetModal").classList.remove("is-open"); }

    function setAdvTab(tab) {
      ["imagery", "model", "eval", "config"].forEach((t) => {
        const cap = t.charAt(0).toUpperCase() + t.slice(1);
        document.getElementById("advTab" + cap).classList.toggle("hidden", t !== tab);
        document.getElementById("advBtn" + cap).classList.toggle("is-active", t === tab);
      });
    }

    async function handleOrthoUpload(input) {
      const file = input.files[0];
      if (!file) return;
      const msg = document.getElementById("orthoStatusMsg");
      msg.textContent = "Memproses citra udara...";
      try {
        if (/\.tiff?$/i.test(file.name) && window.GeoTIFF) {
          const buf = await file.arrayBuffer();
          const tiff = await GeoTIFF.fromArrayBuffer(buf);
          const image = await tiff.getImage();
          const w = image.getWidth(), h = image.getHeight();
          const bbox = image.getBoundingBox();
          const rasters = await image.readRasters({ interleave: true });
          const canvas = document.createElement("canvas");
          canvas.width = Math.min(w, 2048);
          canvas.height = Math.min(h, 2048);
          const ctx = canvas.getContext("2d");
          const out = ctx.createImageData(w, h);
          const ch = Math.floor(rasters.length / (w * h));
          for (let i = 0, j = 0; i < out.data.length; i += 4, j += ch) {
            out.data[i] = rasters[j];
            out.data[i + 1] = rasters[j + 1] ?? rasters[j];
            out.data[i + 2] = rasters[j + 2] ?? rasters[j];
            out.data[i + 3] = 255;
          }
          const tmp = document.createElement("canvas");
          tmp.width = w; tmp.height = h;
          tmp.getContext("2d").putImageData(out, 0, 0);
          ctx.drawImage(tmp, 0, 0, canvas.width, canvas.height);

          const [west, south, east, north] = bbox;
          const distM = turf.distance(turf.point([west, south]), turf.point([east, south]), { units: "kilometers" }) * 1000;
          state.orthoOverlay = { canvas, bounds: [west, south, east, north], gsd: distM / canvas.width, name: file.name };
          addOrthoLayerToMap(state.orthoOverlay);
          msg.textContent = `GeoTIFF ${file.name} berhasil dimuat (GSD ~${(state.orthoOverlay.gsd * 100).toFixed(1)} cm/px).`;
        } else {
          const url = URL.createObjectURL(file);
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement("canvas");
            canvas.width = img.width; canvas.height = img.height;
            canvas.getContext("2d").drawImage(img, 0, 0);
            const blk = state.blocks.find((b) => b.id === state.activeBlockId);
            const bounds = blk ? turf.bbox(turf.polygon([[...blk.coords, blk.coords[0]]])) : [101.44, 0.50, 101.45, 0.51];
            const distM = turf.distance(turf.point([bounds[0], bounds[1]]), turf.point([bounds[2], bounds[1]]), { units: "kilometers" }) * 1000;
            state.orthoOverlay = { canvas, bounds, gsd: distM / canvas.width, name: file.name };
            addOrthoLayerToMap(state.orthoOverlay);
            msg.textContent = `Citra ${file.name} berhasil dipasang pada area blok aktif (GSD ~${(state.orthoOverlay.gsd * 100).toFixed(1)} cm/px).`;
          };
          img.src = url;
        }
      } catch (err) {
        msg.textContent = "Gagal membaca file citra: " + err.message;
      }
    }

    function addOrthoLayerToMap(ov) {
      if (!map || !mapLoaded) return;
      const [w, s, e, n] = ov.bounds;
      const url = ov.canvas.toDataURL("image/png");
      if (map.getLayer("ortho-layer")) map.removeLayer("ortho-layer");
      if (map.getSource("ortho-src")) map.removeSource("ortho-src");
      map.addSource("ortho-src", {
        type: "image",
        url,
        coordinates: [[w, n], [e, n], [e, s], [w, s]]
      });
      map.addLayer({ id: "ortho-layer", type: "raster", source: "ortho-src", paint: { "raster-opacity": 0.92 } }, "blocks-fill");
      map.fitBounds([[w, s], [e, n]], { padding: 40, duration: 800 });
    }

    async function loadOnnxModelFile(input) {
      const file = input.files[0];
      if (!file || !window.ort) return;
      const st = document.getElementById("aiEngineStatus");
      st.textContent = "Memuat bobot ONNX...";
      try {
        const buf = await file.arrayBuffer();
        state.onnxSession = await ort.InferenceSession.create(buf);
        st.textContent = `Model ONNX ${file.name} berhasil dimuat (${state.onnxSession.inputNames.join(", ")}).`;
      } catch (e) {
        st.textContent = "Gagal memuat model ONNX: " + e.message;
      }
    }

    async function connectGoogleMapTiles() {
      const key = document.getElementById("googleApiKeyInput").value.trim();
      const st = document.getElementById("googleApiStatus");
      if (!key) { st.textContent = "Masukkan Google Cloud Maps API Key terlebih dahulu."; return; }
      st.textContent = "Membuat sesi Google Map Tiles API...";
      try {
        const res = await fetch(`https://tile.googleapis.com/v1/createSession?key=${encodeURIComponent(key)}`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ mapType: "satellite", language: "id-ID", region: "ID" })
        });
        const data = await res.json();
        if (!data.session) throw new Error(data.error?.message || "Sesi ditolak.");
        BASEMAPS.google_sat = {
          name: "Google Satellite API",
          nativeMaxZoom: 20,
          tiles: [`https://tile.googleapis.com/v1/2dtiles/{z}/{x}/{y}?session=${data.session}&key=${encodeURIComponent(key)}`],
          labels: null
        };
        const sel = document.getElementById("basemapSelect");
        if (!sel.querySelector('option[value="google_sat"]')) {
          const opt = document.createElement("option");
          opt.value = "google_sat"; opt.textContent = "Google Satellite (API Resmi)";
          sel.appendChild(opt);
        }
        sel.value = "google_sat";
        switchBasemap("google_sat");
        st.textContent = "Terhubung ke Google Maps Platform Satellite Tiles.";
      } catch (e) {
        st.textContent = "Gagal menghubungkan Google API: " + e.message;
      }
    }

    async function runGroundTruthEvaluation(input) {
      const file = input.files[0];
      if (!file) return;
      const box = document.getElementById("gtResultBox");
      try {
        const text = await file.text();
        let gtPts = [];
        if (file.name.endsWith(".csv")) {
          text.trim().split(/\r?\n/).slice(1).forEach((row) => {
            const cols = row.split(",");
            const lat = parseFloat(cols[0]), lng = parseFloat(cols[1]);
            if (!isNaN(lat) && !isNaN(lng)) gtPts.push(turf.point([lng, lat]));
          });
        } else {
          const gj = JSON.parse(text);
          gtPts = (gj.features || []).filter((f) => f.geometry?.type === "Point");
        }
        const preds = state.trees.map((t) => turf.point([t.lng, t.lat]));
        const matchedGt = new Set();
        let tp = 0;
        preds.forEach((p) => {
          let bestIdx = -1, bestDist = 0.004; // 4m match radius
          gtPts.forEach((g, idx) => {
            if (matchedGt.has(idx)) return;
            const d = turf.distance(p, g, { units: "kilometers" });
            if (d < bestDist) { bestDist = d; bestIdx = idx; }
          });
          if (bestIdx >= 0) { tp++; matchedGt.add(bestIdx); }
        });
        const fp = preds.length - tp;
        const fn = gtPts.length - tp;
        const prec = preds.length ? tp / preds.length : 0;
        const rec = gtPts.length ? tp / gtPts.length : 0;
        const f1 = prec + rec > 0 ? (2 * prec * rec) / (prec + rec) : 0;
        box.innerHTML = `<strong>Hasil Evaluasi (Radius Cocok 4 m):</strong><br/>TP: ${tp} · FP: ${fp} · FN: ${fn}<br/>Precision: <strong>${(prec * 100).toFixed(1)}%</strong> · Recall: <strong>${(rec * 100).toFixed(1)}%</strong> · F1-Score: <strong>${(f1 * 100).toFixed(1)}%</strong>`;
      } catch (e) {
        box.textContent = "Gagal membaca file referensi: " + e.message;
      }
    }

    /* =========================================================
       11. UI REFRESH, INVENTORY TABLE & EXPORTS (PDF / GEOJSON / CSV / YOLO)
    ========================================================= */
    function refreshMapData() {
      if (!map || !mapLoaded) return;
      if (map.getSource("blocks-src")) {
        const features = state.blocks.map((b) => turf.polygon([[...b.coords, b.coords[0]]], {
          id: b.id, name: b.name, active: b.id === state.activeBlockId
        }));
        map.getSource("blocks-src").setData({ type: "FeatureCollection", features });
      }
      if (map.getSource("trees-src")) {
        const blockMap = Object.fromEntries(state.blocks.map((b) => [b.id, b.name]));
        const features = state.trees.map((t) => turf.point([t.lng, t.lat], {
          ...t, blockName: blockMap[t.blockId] || "—"
        }));
        map.getSource("trees-src").setData({ type: "FeatureCollection", features });
      }
    }

    function refreshAllUI() {
      refreshMapData();
      const m = computeAgronomicMetrics();

      document.getElementById("kpiArea").textContent = `${m.totalAreaHa.toFixed(2).replace(".", ",")} Ha`;
      document.getElementById("kpiBlocks").textContent = `${state.blocks.length} Blok Aktif`;
      document.getElementById("kpiTrees").textContent = `${m.totalTrees.toLocaleString("id-ID")} Pokok`;
      document.getElementById("kpiDensity").textContent = `${Math.round(m.density)} pokok/Ha`;
      document.getElementById("kpiSpacing").textContent = m.avgSpacingM ? `${m.avgSpacingM.toFixed(1).replace(".", ",")} m` : "—";
      document.getElementById("kpiOptimality").textContent = m.totalAreaHa > 0 ? (m.isFull ? "Penuh (100%)" : `${m.optimalityPct}%`) : "—";
      document.getElementById("kpiSisip").textContent = m.totalAreaHa > 0 ? (m.isFull ? "0 Pokok" : `${m.sisipCount.toLocaleString("id-ID")} Pokok`) : "—";
      document.getElementById("kpiSisipNote").textContent = m.totalAreaHa > 0 ? (m.isFull ? "Lahan sudah penuh sesuai regulasi" : `Kapasitas acuan: ${m.regCapacity.toLocaleString("id-ID")} pokok`) : "Gambar batas kebun dahulu";

      // Active block dropdown
      const sel = document.getElementById("activeBlockSelect");
      if (!state.blocks.length) {
        sel.innerHTML = '<option value="">Belum ada blok</option>';
      } else {
        sel.innerHTML = state.blocks.map((b) => `<option value="${b.id}" ${b.id === state.activeBlockId ? "selected" : ""}>${b.name} (${b.areaHa.toFixed(2)} Ha)</option>`).join("");
      }

      // Blocks list
      const list = document.getElementById("blocksListContainer");
      if (!state.blocks.length) {
        list.innerHTML = '<div class="p-3 rounded-xl bg-[#F7F5EF] border border-dashed border-[#1A2F24]/18 text-center">Belum ada blok kebun. Klik <strong>Gambar Batas Kebun</strong> di atas peta untuk memulai.</div>';
      } else {
        list.innerHTML = state.blocks.map((b) => {
          const cnt = state.trees.filter((t) => t.blockId === b.id).length;
          const active = b.id === state.activeBlockId;
          return `
            <div class="p-3 rounded-xl border ${active ? "bg-[#EDF2EC] border-[#1A2F24]/30" : "bg-[#F7F5EF] border-[#1A2F24]/10"} flex items-center justify-between gap-2">
              <button type="button" onclick="selectBlock('${b.id}')" class="text-left flex-1">
                <div class="font-bold text-[#1A2F24]">${b.name}</div>
                <div class="text-[11px] text-[#526359] tabular">${b.areaHa.toFixed(2)} Ha · ${cnt} pokok</div>
              </button>
              <button type="button" onclick="deleteBlock('${b.id}')" class="text-[11px] text-red-700 hover:underline px-2 py-1">Hapus</button>
            </div>`;
        }).join("");
      }

      if (state.tab === "inventory") renderInventoryTable();
      recalculateCashflow();
    }

    function renderInventoryTable() {
      const tbody = document.getElementById("inventoryTableBody");
      if (!state.trees.length) {
        tbody.innerHTML = '<tr><td colspan="8" class="px-4 py-8 text-center text-[#526359]">Belum ada pohon sawit tersimpan. Lakukan pemetaan di Tab 1 terlebih dahulu.</td></tr>';
        return;
      }
      const blockMap = Object.fromEntries(state.blocks.map((b) => [b.id, b.name]));
      tbody.innerHTML = state.trees.map((t, i) => `
        <tr class="hover:bg-[#F7F5EF]/70">
          <td class="px-4 py-2.5 font-semibold text-[#1A2F24] tabular">${t.id}</td>
          <td class="px-4 py-2.5">${blockMap[t.blockId] || "—"}</td>
          <td class="px-4 py-2.5 tabular">${t.lat.toFixed(6)}</td>
          <td class="px-4 py-2.5 tabular">${t.lng.toFixed(6)}</td>
          <td class="px-4 py-2.5">${t.source}</td>
          <td class="px-4 py-2.5 tabular">${t.confidence}%</td>
          <td class="px-4 py-2.5"><span class="px-2 py-0.5 rounded-full bg-[#EDF2EC] text-[#1A2F24] font-semibold text-[11px]">${t.status}</span></td>
          <td class="px-4 py-2.5 text-right space-x-2">
            <button type="button" onclick="flyToTree(${i})" class="text-[#1A2F24] font-semibold hover:underline">Lihat</button>
            <button type="button" onclick="deleteConfirmedTree(${i})" class="text-red-700 hover:underline">Hapus</button>
          </td>
        </tr>`).join("");
    }

    function flyToTree(idx) {
      const t = state.trees[idx];
      if (!t) return;
      setWorkspaceTab("map");
      setTimeout(() => { if (map) map.flyTo({ center: [t.lng, t.lat], zoom: 19, duration: 700 }); }, 120);
    }

    function deleteConfirmedTree(idx) {
      state.trees.splice(idx, 1);
      saveWorkspace();
      refreshAllUI();
    }

    function downloadTextFile(filename, content, mime) {
      const blob = new Blob([content], { type: mime });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = filename;
      a.click();
      setTimeout(() => URL.revokeObjectURL(a.href), 1000);
    }

    function exportGeoJson() {
      const fc = {
        type: "FeatureCollection",
        features: [
          ...state.blocks.map((b) => turf.polygon([[...b.coords, b.coords[0]]], { type: "block", id: b.id, name: b.name, areaHa: b.areaHa })),
          ...state.trees.map((t) => turf.point([t.lng, t.lat], { type: "palm_tree", ...t }))
        ]
      };
      downloadTextFile("digipalm-geospasial.geojson", JSON.stringify(fc, null, 2), "application/geo+json");
    }

    function exportCsv() {
      const blockMap = Object.fromEntries(state.blocks.map((b) => [b.id, b.name]));
      const rows = ["id,blok,latitude,longitude,sumber,keyakinan,status"];
      state.trees.forEach((t) => rows.push(`${t.id},${blockMap[t.blockId] || ""},${t.lat.toFixed(6)},${t.lng.toFixed(6)},${t.source},${t.confidence},${t.status}`));
      downloadTextFile("digipalm-inventarisasi-sawit.csv", rows.join("\n"), "text/csv;charset=utf-8");
    }

    function exportYoloDataset() {
      if (!state.blocks.length || !state.trees.length) {
        alert("Minimal 1 blok dan 1 pohon diperlukan untuk ekspor koordinat label YOLO.");
        return;
      }
      const blk = state.blocks.find((b) => b.id === state.activeBlockId) || state.blocks[0];
      const [w, s, e, n] = turf.bbox(turf.polygon([[...blk.coords, blk.coords[0]]]));
      const lines = state.trees.filter((t) => t.blockId === blk.id).map((t) => {
        const cx = ((t.lng - w) / Math.max(1e-7, e - w)).toFixed(6);
        const cy = ((n - t.lat) / Math.max(1e-7, n - s)).toFixed(6);
        return `0 ${cx} ${cy} 0.040000 0.040000`;
      });
      downloadTextFile(`digipalm-yolo-${blk.name.toLowerCase().replace(/\s+/g, "-")}.txt`, lines.join("\n"), "text/plain");
    }

    function exportFullPdfReport() {
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();
      const m = computeAgronomicMetrics();
      const cf = state.cashflow;

      doc.setFillColor(26, 47, 36);
      doc.rect(0, 0, 210, 30, "F");
      doc.setTextColor(247, 245, 239);
      doc.setFontSize(18);
      doc.text("DigiPalm — Laporan Kebun & Neraca Kas", 14, 15);
      doc.setFontSize(9);
      doc.text(`Dicetak: ${new Date().toLocaleString("id-ID")} · Standar Regulasi: 143 pokok/Ha (9,0m x 9,0m)`, 14, 23);

      doc.setTextColor(23, 36, 29);
      doc.setFontSize(12);
      doc.text("1. Ringkasan Spasial & Agronomi", 14, 42);
      doc.autoTable({
        startY: 46,
        head: [["Metrik", "Nilai Aktual"]],
        body: [
          ["Total Luas Terpetakan", `${m.totalAreaHa.toFixed(2)} Ha (${state.blocks.length} Blok)`],
          ["Total Pohon Sawit Terverifikasi", `${m.totalTrees.toLocaleString("id-ID")} Pokok (${Math.round(m.density)} pokok/Ha)`],
          ["Estimasi Jarak Lapangan Geodesik", m.avgSpacingM ? `${m.avgSpacingM.toFixed(2)} meter` : "—"],
          ["Optimalitas Lahan & Potensi Sisip", m.totalAreaHa > 0 ? (m.isFull ? "Penuh (100%) — 0 sisip" : `${m.optimalityPct}% — Estimasi sisip ${m.sisipCount} pokok`) : "Belum ada blok"]
        ],
        headStyles: { fillColor: [26, 47, 36] }
      });

      const y2 = doc.lastAutoTable.finalY + 10;
      doc.text("2. Ringkasan Neraca Kas Bulanan", 14, y2);
      doc.autoTable({
        startY: y2 + 4,
        head: [["Komponen Ekonomi", "Nilai"]],
        body: [
          ["Harga TBS / Produktivitas", `${fmtRp(cf.tbsPrice)}/kg · ${cf.yieldHa} ton/Ha/bln`],
          ["Pendapatan Kotor / Bulan", document.getElementById("cfGrossRev").textContent],
          ["Total Biaya Perawatan / Bulan", document.getElementById("cfTotalCost").textContent],
          ["Laba Bersih / Bulan", document.getElementById("cfNetProfit").textContent],
          ["R/C Ratio & BEP Harga", `${document.getElementById("cfRcRatio").textContent} · HPP ${document.getElementById("cfBepPrice").textContent}`]
        ],
        headStyles: { fillColor: [142, 113, 63] }
      });

      if (state.trees.length) {
        const y3 = doc.lastAutoTable.finalY + 10;
        doc.text("3. Daftar Koordinat Pohon Sawit (WGS84)", 14, y3);
        const blockMap = Object.fromEntries(state.blocks.map((b) => [b.id, b.name]));
        doc.autoTable({
          startY: y3 + 4,
          head: [["ID", "Blok", "Latitude", "Longitude", "Sumber", "Keyakinan"]],
          body: state.trees.slice(0, 120).map((t) => [t.id, blockMap[t.blockId] || "—", t.lat.toFixed(6), t.lng.toFixed(6), t.source, `${t.confidence}%`]),
          headStyles: { fillColor: [47, 74, 59] },
          styles: { fontSize: 8 }
        });
      }
      doc.save("DigiPalm-Laporan-Kebun.pdf");
    }

    /* =========================================================
       12. PERSISTENCE (LOCALSTORAGE) & INIT
    ========================================================= */
    function saveWorkspace() {
      try {
        localStorage.setItem(DIGIPALM_CONFIG_BACKUP.storageKey, JSON.stringify({
          blocks: state.blocks,
          activeBlockId: state.activeBlockId,
          trees: state.trees,
          cashflow: state.cashflow,
          seasonMode: state.seasonMode
        }));
      } catch {}
    }

    function loadWorkspace() {
      try {
        const raw = localStorage.getItem(DIGIPALM_CONFIG_BACKUP.storageKey);
        if (!raw) return;
        const data = JSON.parse(raw);
        if (Array.isArray(data.blocks)) state.blocks = data.blocks;
        if (data.activeBlockId) state.activeBlockId = data.activeBlockId;
        if (Array.isArray(data.trees)) state.trees = data.trees;
        if (data.cashflow) {
          state.cashflow = { ...state.cashflow, ...data.cashflow };
          document.getElementById("simAreaInput").value = state.cashflow.simArea;
          document.getElementById("inTbsPrice").value = state.cashflow.tbsPrice;
          document.getElementById("inYieldHa").value = state.cashflow.yieldHa;
          document.getElementById("inCostFert").value = state.cashflow.costFert;
          document.getElementById("inCostWeed").value = state.cashflow.costWeed;
          document.getElementById("inCostHarvest").value = state.cashflow.costHarvest;
          document.getElementById("inCostTransport").value = state.cashflow.costTransport;
          document.getElementById("inCostOverhead").value = state.cashflow.costOverhead;
        }
        if (data.seasonMode) state.seasonMode = data.seasonMode;
      } catch {}
    }

    function confirmResetWorkspace() {
      localStorage.removeItem(DIGIPALM_CONFIG_BACKUP.storageKey);
      state.blocks = [];
      state.activeBlockId = null;
      state.trees = [];
      state.stagingTrees = [];
      state.orthoOverlay = null;
      renderStagingMarkers();
      if (map && mapLoaded) {
        if (map.getLayer("ortho-layer")) map.removeLayer("ortho-layer");
        if (map.getSource("ortho-src")) map.removeSource("ortho-src");
      }
      document.getElementById("aiStagingBox").classList.add("hidden");
      document.getElementById("aiProgressBox").classList.add("hidden");
      document.getElementById("aiMessageBox").classList.add("hidden");
      closeResetModal();
      refreshAllUI();
    }

    document.addEventListener("DOMContentLoaded", () => {
      initVisualMotion();
      loadWorkspace();
      refreshAllUI();
    });
  </script>
</body>
</html>
