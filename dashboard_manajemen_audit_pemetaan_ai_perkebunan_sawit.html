<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DigiPalm — Pemetaan Geospasial 3D &amp; Sensus Pohon Kelapa Sawit</title>

  <!-- Fonts: Instrument Serif (Editorial) & Plus Jakarta Sans (UI & Tabular Numbers) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: '#F7F5EF',
            creamCard: '#FCFBF8',
            creamLine: '#E6E1D6',
            sageDeep: '#1A2F24',
            sageMid: '#2F4A3B',
            sageMuted: '#5D7666',
            sageTint: '#E2E8E1',
            gold: '#C5A56A',
            goldLight: '#DFC797',
            goldDeep: '#8E713F'
          },
          fontFamily: {
            serif: ['"Instrument Serif"', 'Georgia', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif']
          }
        }
      }
    };
  </script>

  <!-- MapLibre GL JS v5.1.0 (3D Globe), Turf.js, Proj4, GeoTIFF, ONNX Runtime Web & jsPDF -->
  <link rel="stylesheet" href="https://unpkg.com/maplibre-gl@5.1.0/dist/maplibre-gl.css" />
  <script src="https://unpkg.com/maplibre-gl@5.1.0/dist/maplibre-gl.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6.5.0/turf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/proj4js/2.11.0/proj4.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/geotiff@2.1.3/dist-browser/geotiff.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/onnxruntime-web@1.19.2/dist/ort.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <style>
    :root {
      --cream: #F7F5EF;
      --cream-card: #FCFBF8;
      --cream-line: #E6E1D6;
      --sage-deep: #1A2F24;
      --sage-mid: #2F4A3B;
      --sage-muted: #5D7666;
      --sage-tint: #E2E8E1;
      --gold: #C5A56A;
      --gold-light: #DFC797;
      --gold-deep: #8E713F;
      /* Motion Design System Tokens */
      --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-standard: cubic-bezier(0.22, 1, 0.36, 1);
      --dur-fast: 180ms;
      --dur-base: 260ms;
      --dur-panel: 320ms;
      --dur-image: 300ms;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background-color: var(--cream);
      color: var(--sage-deep);
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .tabular { font-variant-numeric: tabular-nums; }

    /* View & Tab Panel Transitions (GPU-Accelerated) */
    .view-panel {
      transition: opacity var(--dur-panel) var(--ease-out-expo), transform var(--dur-panel) var(--ease-out-expo);
      will-change: opacity, transform;
    }
    .view-hidden {
      display: none;
      opacity: 0;
      transform: translateY(10px);
    }
    .view-active {
      display: block;
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes dpPanelIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .tab-panel-enter {
      animation: dpPanelIn var(--dur-base) var(--ease-out-expo) both;
    }

    /* Universal Button & Interactive Control Motion */
    button, a[href], label.cursor-pointer {
      transition:
        transform var(--dur-fast) var(--ease-standard),
        background-color var(--dur-fast) var(--ease-standard),
        border-color var(--dur-fast) var(--ease-standard),
        color var(--dur-fast) var(--ease-standard),
        box-shadow var(--dur-base) var(--ease-standard),
        opacity var(--dur-fast) var(--ease-standard);
    }
    button:not(:disabled):active,
    label.cursor-pointer:active {
      transform: scale(0.98);
    }
    button:focus-visible,
    a:focus-visible,
    input:focus-visible,
    select:focus-visible {
      outline: 2px solid var(--gold);
      outline-offset: 2px;
    }

    /* Authentic Loading Spinner State for Async Actions */
    @keyframes dpSpin {
      to { transform: rotate(360deg); }
    }
    .is-loading {
      position: relative;
      pointer-events: none;
      opacity: 0.88;
    }
    .is-loading::before {
      content: "";
      width: 14px;
      height: 14px;
      border-radius: 999px;
      border: 2px solid currentColor;
      border-top-color: transparent;
      display: inline-block;
      margin-right: 6px;
      vertical-align: -2px;
      animation: dpSpin 650ms linear infinite;
    }

    /* Subtle Card Hover Elevation */
    .dp-card-hover {
      transition: transform var(--dur-base) var(--ease-out-expo), box-shadow var(--dur-base) var(--ease-out-expo), border-color var(--dur-fast) var(--ease-standard);
    }
    .dp-card-hover:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 24px -12px rgba(26, 47, 36, 0.14);
      border-color: rgba(197, 165, 106, 0.55);
    }

    /* Smooth Modal Entrance & Exit */
    .dp-modal-backdrop {
      opacity: 0;
      transition: opacity var(--dur-fast) var(--ease-standard);
    }
    .dp-modal-backdrop.is-open {
      opacity: 1;
    }
    .dp-modal-panel {
      opacity: 0;
      transform: scale(0.97) translateY(6px);
      transition: opacity var(--dur-base) var(--ease-out-expo), transform var(--dur-base) var(--ease-out-expo);
    }
    .dp-modal-backdrop.is-open .dp-modal-panel {
      opacity: 1;
      transform: scale(1) translateY(0);
    }

    /* Mobile Navigation Drawer */
    .dp-mobile-drawer {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows var(--dur-base) var(--ease-out-expo);
    }
    .dp-mobile-drawer.is-open {
      grid-template-rows: 1fr;
    }
    .dp-mobile-drawer > div {
      overflow: hidden;
    }

    /* Fast & Crisp Scroll Reveal (280-320ms, 0ms delay) */
    .reveal {
      opacity: 0;
      transform: translateY(10px);
      transition: opacity var(--dur-panel) var(--ease-out-expo), transform var(--dur-panel) var(--ease-out-expo);
    }
    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Seamless Golden Hour Image Blending (Soft Edge Feathering, No Hard Box) */
    .blend-hero {
      position: relative;
      overflow: hidden;
      -webkit-mask-image: radial-gradient(ellipse 92% 90% at 54% 50%, #000 66%, transparent 100%);
      mask-image: radial-gradient(ellipse 92% 90% at 54% 50%, #000 66%, transparent 100%);
    }
    .blend-hero::after {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background:
        linear-gradient(90deg, #F7F5EF 0%, rgba(247, 245, 239, 0.32) 14%, transparent 32%),
        linear-gradient(180deg, transparent 74%, #F7F5EF 100%);
    }

    .blend-soft-left {
      position: relative;
      overflow: hidden;
      -webkit-mask-image: linear-gradient(90deg, transparent 0%, #000 10%, #000 92%, transparent 100%), linear-gradient(180deg, transparent 0%, #000 8%, #000 90%, transparent 100%);
      -webkit-mask-composite: source-in;
      mask-image: linear-gradient(90deg, transparent 0%, #000 10%, #000 92%, transparent 100%), linear-gradient(180deg, transparent 0%, #000 8%, #000 90%, transparent 100%);
      mask-composite: intersect;
    }

    .blend-soft-panel {
      position: relative;
      overflow: hidden;
      -webkit-mask-image: radial-gradient(ellipse 95% 92% at 50% 50%, #000 70%, transparent 100%);
      mask-image: radial-gradient(ellipse 95% 92% at 50% 50%, #000 70%, transparent 100%);
    }

    .blend-banner-strip {
      position: relative;
      overflow: hidden;
      -webkit-mask-image: linear-gradient(180deg, #000 58%, transparent 100%);
      mask-image: linear-gradient(180deg, #000 58%, transparent 100%);
    }

    .blend-footer-horizon {
      position: relative;
      overflow: hidden;
      background-image: url("./assets/mapping-background.webp");
      background-size: cover;
      background-position: center;
      -webkit-mask-image: linear-gradient(180deg, transparent 0%, #000 32%, #000 82%, transparent 100%);
      mask-image: linear-gradient(180deg, transparent 0%, #000 32%, #000 82%, transparent 100%);
    }

    /* Ambient GitHub Pages-Compatible CSS Background Layers (Relative Paths) */
    .hero-ambient-bg {
      position: relative;
    }
    .hero-ambient-bg::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: -1;
      background-image: linear-gradient(180deg, rgba(247, 245, 239, 0.94) 0%, rgba(247, 245, 239, 0.90) 65%, #F7F5EF 100%), url("./assets/hero-palm.webp");
      background-size: cover;
      background-position: center;
      pointer-events: none;
    }

    .mapping-ambient-bg {
      position: relative;
    }
    .mapping-ambient-bg::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 0;
      background-image: linear-gradient(180deg, rgba(252, 251, 248, 0.93) 0%, rgba(247, 245, 239, 0.95) 100%), url("./assets/mapping-background.webp");
      background-size: cover;
      background-position: center;
      pointer-events: none;
    }
    .mapping-ambient-bg > * {
      position: relative;
      z-index: 1;
    }

    .golden-photo {
      filter: contrast(1.03) saturate(0.97) brightness(0.99);
      opacity: 0;
      transition: opacity 300ms cubic-bezier(0.22, 1, 0.36, 1);
      will-change: opacity;
    }
    .golden-photo.is-loaded,
    .golden-photo--hero {
      opacity: 1;
    }

    /* Smooth Chart & Allocation Bar Transitions */
    .dp-alloc-bar {
      transition: width var(--dur-panel) var(--ease-out-expo);
    }
    .dp-svg-bar {
      transition: opacity var(--dur-fast) var(--ease-standard);
    }
    .dp-svg-bar:hover {
      opacity: 0.85;
    }

    /* MapLibre 3D Globe Container */
    #globe {
      width: 100%;
      height: 590px;
      min-height: 590px;
      background: #050811;
    }
    @media (max-width: 768px) {
      #globe { height: 430px; min-height: 430px; }
    }
    .map-fullscreen {
      position: fixed !important;
      inset: 0 !important;
      z-index: 60 !important;
      border-radius: 0 !important;
      display: flex;
      flex-direction: column;
    }
    .map-fullscreen #globe {
      flex: 1 1 auto !important;
      height: calc(100vh - 38px) !important;
      min-height: calc(100vh - 38px) !important;
    }

    /* MapLibre Popup & Controls Theme */
    .maplibregl-popup-content {
      background: #13241B !important;
      color: #F7F5EF !important;
      border: 1px solid rgba(197, 165, 106, 0.45);
      border-radius: 12px !important;
      padding: 10px 12px !important;
      font-family: 'Plus Jakarta Sans', sans-serif;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.5) !important;
    }
    .maplibregl-popup-close-button {
      color: #DFC797 !important;
      font-size: 16px !important;
      padding: 2px 6px !important;
    }
    .maplibregl-popup-anchor-bottom .maplibregl-popup-tip { border-top-color: #13241B !important; }
    .maplibregl-popup-anchor-top .maplibregl-popup-tip { border-bottom-color: #13241B !important; }
    .maplibregl-popup-anchor-left .maplibregl-popup-tip { border-right-color: #13241B !important; }
    .maplibregl-popup-anchor-right .maplibregl-popup-tip { border-left-color: #13241B !important; }

    .maplibregl-ctrl-group {
      background: rgba(19, 36, 27, 0.9) !important;
      border: 1px solid rgba(197, 165, 106, 0.35) !important;
      border-radius: 10px !important;
      overflow: hidden;
    }
    .maplibregl-ctrl-group button {
      background: transparent !important;
    }
    .maplibregl-ctrl-group button + button {
      border-top-color: rgba(247, 245, 239, 0.14) !important;
    }
    .maplibregl-ctrl-icon {
      filter: invert(93%) sepia(12%) saturate(220%) hue-rotate(340deg) brightness(102%) contrast(92%);
    }
    .maplibregl-ctrl-scale {
      background: rgba(19, 36, 27, 0.85) !important;
      color: #F7F5EF !important;
      border-color: rgba(197, 165, 106, 0.7) !important;
      font-size: 10px !important;
      border-radius: 4px;
    }

    .thin-scroll::-webkit-scrollbar { width: 6px; height: 6px; }
    .thin-scroll::-webkit-scrollbar-track { background: rgba(26, 47, 36, 0.12); }
    .thin-scroll::-webkit-scrollbar-thumb { background: rgba(197, 165, 106, 0.45); border-radius: 999px; }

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
<body class="bg-cream text-sageDeep selection:bg-gold/30 selection:text-sageDeep">

  <!-- =========================================================
       TOP NAVIGATION HEADER
  ========================================================= -->
  <header class="sticky top-0 z-40 border-b border-creamLine/80 bg-cream/90 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
      <a href="#beranda" onclick="navigateLandingSection(event, 'beranda')" class="flex items-center gap-2.5 shrink-0">
        <span class="w-8 h-8 rounded-xl bg-sageDeep flex items-center justify-center shadow-sm border border-gold/40">
          <svg class="w-4 h-4 text-goldLight" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 21V9m0 0c0-3.5 2.5-6 6-6-1 3.5-3.5 6-6 6zm0 0c0-3.5-2.5-6-6-6 1 3.5 3.5 6 6 6z" />
          </svg>
        </span>
        <span class="font-serif text-2xl tracking-tight text-sageDeep leading-none">DigiPalm</span>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-xs font-medium text-sageMuted">
        <a href="#profil" onclick="navigateLandingSection(event, 'profil')" class="hover:text-sageDeep transition">Profil</a>
        <a href="#kegunaan" onclick="navigateLandingSection(event, 'kegunaan')" class="hover:text-sageDeep transition">Kegunaan</a>
        <a href="#pemetaan" onclick="navigateLandingSection(event, 'pemetaan')" class="hover:text-sageDeep transition">Globe 3D</a>
        <a href="#deteksi-ai" onclick="navigateLandingSection(event, 'deteksi-ai')" class="hover:text-sageDeep transition">Deteksi AI</a>
        <a href="#analitik" onclick="navigateLandingSection(event, 'analitik')" class="hover:text-sageDeep transition">Neraca Kas</a>
        <a href="#alur" onclick="navigateLandingSection(event, 'alur')" class="hover:text-sageDeep transition">Alur Kerja</a>
      </nav>

      <div class="flex items-center gap-2 shrink-0">
        <button id="mobileMenuBtn" type="button" onclick="toggleMobileDrawer()" aria-label="Buka Menu Navigasi" class="md:hidden p-2 rounded-full border border-creamLine text-sageDeep hover:border-gold">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
        <button id="navSwitchBtn" type="button" onclick="toggleMainView()" class="px-4 py-2 rounded-full bg-sageDeep text-cream text-xs font-semibold hover:bg-sageMid transition shadow-sm">
          Buka Ruang Pemetaan 3D
        </button>
      </div>
    </div>

    <!-- Smooth Mobile Drawer -->
    <div id="mobileNavDrawer" class="dp-mobile-drawer md:hidden border-t border-creamLine/70 bg-creamCard/95 backdrop-blur-md">
      <div class="px-5 py-3 flex flex-col gap-2 text-xs font-medium text-sageMuted">
        <a href="#profil" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'profil')" class="py-1.5 hover:text-sageDeep">Profil &amp; Filosofi</a>
        <a href="#kegunaan" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'kegunaan')" class="py-1.5 hover:text-sageDeep">Kegunaan Utama</a>
        <a href="#pemetaan" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'pemetaan')" class="py-1.5 hover:text-sageDeep">Eksplorasi Globe 3D</a>
        <a href="#deteksi-ai" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'deteksi-ai')" class="py-1.5 hover:text-sageDeep">Deteksi Tajuk AI</a>
        <a href="#analitik" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'analitik')" class="py-1.5 hover:text-sageDeep">Neraca Kas &amp; Ekspansi</a>
        <a href="#alur" onclick="toggleMobileDrawer(false); navigateLandingSection(event, 'alur')" class="py-1.5 hover:text-sageDeep">Alur Kerja</a>
      </div>
    </div>
  </header>

  <!-- =========================================================
       VIEW 1: LANDING PAGE — PROFIL & KEGUNAAN DIGIPALM
  ========================================================= -->
  <div id="landingView" class="view-panel view-active">

    <!-- HERO SECTION -->
    <section id="beranda" class="hero-ambient-bg max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-10 pb-16 lg:pt-16 lg:pb-24">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
        <div class="lg:col-span-6 space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-creamCard border border-creamLine text-[11px] font-medium text-goldDeep">
            <span class="w-1.5 h-1.5 rounded-full bg-gold"></span>
            Sistem Informasi Geospasial 3D &amp; Agronomi Kelapa Sawit
          </div>

          <h1 class="font-serif text-4xl sm:text-5xl lg:text-[3.5rem] leading-[1.08] tracking-tight text-sageDeep">
            DigiPalm — Pemetaan Geospasial 3D &amp; Sensus Pohon Kelapa Sawit
          </h1>

          <p class="text-sm sm:text-base text-sageMuted leading-relaxed max-w-xl">
            Platform pemetaan perkebunan kelapa sawit yang menggabungkan eksplorasi <strong>Globe Bumi 3D</strong> interaktif, sensus koordinat pohon WGS84, analisis jarak tanam geodesik, serta mesin <em>AI Computer Vision</em> terkalibrasi untuk deteksi tajuk sawit.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-1">
            <button type="button" onclick="switchMainView('dashboard')" class="px-6 py-3 rounded-full bg-sageDeep text-cream text-xs sm:text-sm font-semibold hover:bg-sageMid transition shadow-sm">
              Buka Ruang Pemetaan 3D
            </button>
            <a href="#kegunaan" onclick="navigateLandingSection(event, 'kegunaan')" class="px-6 py-3 rounded-full bg-creamCard border border-creamLine text-sageDeep text-xs sm:text-sm font-semibold hover:border-gold transition">
              Pelajari Kegunaan
            </a>
          </div>

          <!-- 3 Real Capability Pillars -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-6 border-t border-creamLine">
            <div>
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">01 · Globe 3D</div>
              <div class="text-xs font-semibold text-sageDeep mt-1">MapLibre 3D &amp; Blok Numerik</div>
              <p class="text-[11px] text-sageMuted mt-0.5">Eksplorasi bola bumi 3D dengan citra satelit Esri tanpa API Key.</p>
            </div>
            <div>
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">02 · Computer Vision</div>
              <div class="text-xs font-semibold text-sageDeep mt-1">Deteksi Tajuk Sawit AI</div>
              <p class="text-[11px] text-sageMuted mt-0.5">Kalibrasi Multi-Skala DoG + Star-Canopy &amp; opsi ONNX/REST API.</p>
            </div>
            <div>
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">03 · Agronomi</div>
              <div class="text-xs font-semibold text-sageDeep mt-1">Jarak Lapangan &amp; Sisip</div>
              <p class="text-[11px] text-sageMuted mt-0.5">Evaluasi kerapatan aktual terhadap standar 143 pokok/Ha.</p>
            </div>
          </div>
        </div>

        <!-- Hero Golden Hour Photography (Soft Feathered Blending, Permanent Locked Asset) -->
        <div class="lg:col-span-6">
          <div class="blend-hero aspect-[16/11] w-full">
            <img
              id="photo-hero"
              data-asset-id="hero-plantation"
              src="./assets/hero-palm.webp"
              width="1920"
              height="1080"
              alt="Lanskap perkebunan kelapa sawit Indonesia saat golden hour pagi berkabut"
              loading="eager"
              fetchpriority="high"
              class="w-full h-full object-cover golden-photo golden-photo--hero is-loaded"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- PROFIL & FILOSOFI KERJA (#profil) -->
    <section id="profil" class="border-t border-creamLine py-16 lg:py-24 bg-creamCard/60">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <div class="lg:col-span-5 reveal">
          <div class="blend-soft-left aspect-[4/3] w-full">
            <img
              id="photo-profil"
              data-asset-id="about-avenue"
              src="./assets/plantation.webp"
              width="1600"
              height="1200"
              alt="Lorong barisan pohon kelapa sawit terawat dengan cahaya matahari pagi"
              loading="lazy"
              class="w-full h-full object-cover golden-photo"
            />
          </div>
        </div>

        <div class="lg:col-span-7 space-y-5 reveal">
          <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Profil &amp; Filosofi Kerja</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep leading-tight">
            Akurasi Koordinat Nyata untuk Keputusan Agronomi yang Terukur
          </h2>
          <p class="text-sm sm:text-base text-sageMuted leading-relaxed">
            Di lapangan perkebunan kelapa sawit, kondisi kontur, jalan koleksi, parit, dan sejarah tanam membuat posisi pohon jarang sekali identik dengan pola geometris di atas kertas. Pendekatan yang menyamaratakan populasi per hektare sering kali mengaburkan titik kosong yang sebenarnya membutuhkan penyisipan.
          </p>
          <blockquote class="pl-4 border-l-2 border-gold text-sm sm:text-base text-sageDeep leading-relaxed font-medium">
            Setiap titik pohon sawit dipetakan berdasarkan posisi geografis sebenarnya, bukan mengikuti pola kisi yang dipaksakan. DigiPalm menganalisis jarak antar pohon menggunakan perhitungan geodesik untuk membantu mengevaluasi pola tanam dan kesesuaiannya dengan standar yang berlaku.
          </blockquote>
        </div>
      </div>
    </section>

    <!-- 5 KEGUNAAN UTAMA (#kegunaan) -->
    <section id="kegunaan" class="border-t border-creamLine py-16 lg:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-end reveal">
          <div class="lg:col-span-7 space-y-3">
            <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Kegunaan Utama</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep leading-tight">
              Lima Kapabilitas Inti Pengelolaan Kebun Sawit
            </h2>
          </div>
          <div class="lg:col-span-5">
            <p class="text-sm text-sageMuted leading-relaxed">
              Setiap modul dirancang untuk bekerja langsung di peramban secara transparan—tanpa data simulasi, tanpa penjarakan manual yang dipaksakan, dan siap diaudit.
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
          <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-4 reveal">
            <article class="dp-card-hover p-5 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold text-goldDeep">01 · Batas &amp; Blok 3D</div>
              <h3 class="font-serif text-2xl text-sageDeep">Pemetaan Batas Lahan &amp; Blok Numerik</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Digitasi poligon batas kebun langsung di atas Globe 3D dan pembagian blok kerja numerik (Blok 01, Blok 02, dst.) dengan perhitungan luas (Ha &amp; m&sup2;) serta keliling geodesik aktual.</p>
            </article>

            <article class="dp-card-hover p-5 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold text-goldDeep">02 · Sensus &amp; AI CV</div>
              <h3 class="font-serif text-2xl text-sageDeep">Deteksi Tajuk Sawit Otomatis &amp; WGS84</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Jalankan deteksi tajuk sawit terkalibrasi langsung dari citra satelit/orthophoto drone menggunakan Multi-Skala DoG + tekstur pelepah bintang, atau hubungkan model ONNX/REST API.</p>
            </article>

            <article class="dp-card-hover p-5 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold text-goldDeep">03 · Analisis Jarak</div>
              <h3 class="font-serif text-2xl text-sageDeep">Jarak Lapangan &amp; Estimasi Sisip</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Menghitung jarak tetangga terdekat secara geodesik dari titik aktual, lalu mengevaluasi optimalitas lahan dan estimasi pohon sisip terhadap acuan 9,0 m &times; 9,0 m (143 pokok/Ha).</p>
            </article>

            <article class="dp-card-hover p-5 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold text-goldDeep">04 · Geodesi &amp; Neraca</div>
              <h3 class="font-serif text-2xl text-sageDeep">Pengukur Jarak &amp; Neraca Lahan</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Alat ukur jarak geodesik (Ruler) untuk jalan/parit serta pencatatan neraca lahan operasional (infrastruktur, konservasi/HCV, dan luas efektif tanam).</p>
            </article>

            <article class="dp-card-hover sm:col-span-2 p-5 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold text-goldDeep">05 · Validasi &amp; Pelaporan</div>
              <h3 class="font-serif text-2xl text-sageDeep">Audit Kualitas Citra, Staging &amp; Ekspor Lengkap</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Pemeriksaan GSD, tutupan awan, dan ketajaman citra sebelum deteksi, verifikasi manusia pada lapisan Staging, evaluasi akurasi Ground Truth (Precision/Recall/F1), serta ekspor PDF, GeoJSON, CSV, dan anotasi dataset YOLO.</p>
            </article>
          </div>

          <div class="lg:col-span-5 reveal">
            <div class="blend-soft-panel aspect-[4/5] w-full">
              <img
                id="photo-kegunaan"
                data-asset-id="features-fronds"
                src="./assets/palm-detail.webp"
                width="1600"
                height="1067"
                alt="Detail pelepah dan tandan buah segar kelapa sawit pada cahaya golden hour"
                loading="lazy"
                class="w-full h-full object-cover golden-photo"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ARSITEKTUR GLOBE 3D (#pemetaan) -->
    <section id="pemetaan" class="mapping-ambient-bg border-t border-creamLine py-16 lg:py-24 bg-creamCard/60">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-6 space-y-5 reveal">
          <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Eksplorasi Globe Bumi 3D</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep leading-tight">
            Navigasi Globe 3D Halus, Pemetaan Batas Presisi
          </h2>
          <p class="text-sm text-sageMuted leading-relaxed">
            Didukung oleh <strong>MapLibre GL JS 3D Globe</strong>, Anda dapat memutar bola bumi, mengatur kemiringan kamera 3D, lalu beralih otomatis ke sudut tegak lurus (2D nadir) saat menggambar batas kebun dan mengukur jarak jalan koleksi.
          </p>

          <div class="space-y-3">
            <div class="dp-card-hover p-4 rounded-2xl bg-cream border border-creamLine">
              <div class="text-xs font-semibold text-sageDeep">Globe 3D Langsung Aktif (Tanpa Kunci API)</div>
              <p class="text-xs text-sageMuted mt-1 leading-relaxed">Dilengkapi kontrol Orbit/Stop, peralihan 3D/2D, lapisan Satelit Esri, Sentinel-2, Peta Standar, serta indikator GSD dan batas resolusi citra yang transparan.</p>
            </div>
            <div class="dp-card-hover p-4 rounded-2xl bg-cream border border-creamLine">
              <div class="text-xs font-semibold text-sageDeep">Kanvas Bersih &amp; Akurasi Geodesik</div>
              <p class="text-xs text-sageMuted mt-1 leading-relaxed">Tanpa data demo dan tanpa penjarakan manual—setiap batas blok dan titik pohon langsung tercatat dalam koordinat WGS84 asli.</p>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6 reveal">
          <div class="blend-soft-panel aspect-[16/10] w-full">
            <img
              id="photo-pemetaan"
              data-asset-id="mapping-aerial"
              src="./assets/aerial-estate.webp"
              width="1920"
              height="1080"
              alt="Foto udara blok perkebunan kelapa sawit dan jalan koleksi saat golden hour"
              loading="lazy"
              class="w-full h-full object-cover golden-photo"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- DETEKSI TAJUK AI (#deteksi-ai) — ASET PERMANEN #5 -->
    <section id="deteksi-ai" class="border-t border-creamLine py-16 lg:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <div class="lg:col-span-6 reveal order-2 lg:order-1">
          <div class="blend-soft-panel aspect-[16/11] w-full">
            <img
              id="photo-ai"
              data-asset-id="ai-nadir-crowns"
              src="./assets/ai-detection.webp"
              width="1920"
              height="1080"
              alt="Citra udara tegak lurus 90 derajat tajuk bintang pohon kelapa sawit untuk deteksi AI"
              loading="lazy"
              class="w-full h-full object-cover golden-photo"
            />
          </div>
        </div>

        <div class="lg:col-span-6 space-y-5 reveal order-1 lg:order-2">
          <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">AI Computer Vision Terkalibrasi</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep leading-tight">
            Identifikasi Pusat Tajuk Sawit dari Perspektif Udara
          </h2>
          <p class="text-sm text-sageMuted leading-relaxed">
            Dirancang khusus untuk struktur tajuk bintang <em>Elaeis guineensis</em>. Dengan satu klik <strong>Deteksi Pohon Sawit</strong>, sistem memeriksa kejelasan citra (GSD, awan, ketajaman), menjalankan deteksi Multi-Skala DoG + tekstur pelepah radial, dan memverifikasi setiap titik sebelum masuk inventarisasi.
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
            <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
              <div class="font-semibold text-sageDeep">Verifikasi Staging</div>
              <p class="text-[11px] text-sageMuted mt-1">Tinjau pohon satu per satu, geser posisi di Globe 3D, atau hapus sebelum disimpan.</p>
            </div>
            <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
              <div class="font-semibold text-sageDeep">Siap Drone &amp; ONNX</div>
              <p class="text-[11px] text-sageMuted mt-1">Mendukung GeoTIFF drone, kalibrasi 2-titik, bobot model <code>.onnx</code>, dan REST API.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ANALITIK & NERACA KAS (#analitik) — ASET PERMANEN #6 -->
    <section id="analitik" class="border-t border-creamLine py-16 lg:py-24 bg-creamCard/60">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <div class="lg:col-span-6 space-y-5 reveal">
          <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Neraca Kas &amp; Strategi Ekspansi</span>
          <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep leading-tight">
            Dari Data Pohon Lapangan ke Keputusan Ekonomi yang Sehat
          </h2>
          <p class="text-sm text-sageMuted leading-relaxed">
            Luas blok, jumlah pohon terverifikasi, dan kebutuhan sisip langsung terhubung ke kalkulator <strong>Neraca Kas</strong>. Hitung omzet TBS, biaya perawatan tetap &amp; variabel, R/C Ratio, Titik Impas (BEP), hingga prioritas ekspansi antara tanam sisip, intensifikasi perawatan, atau tambah lahan baru.
          </p>
          <div class="pt-1">
            <button type="button" onclick="switchMainView('dashboard'); switchWorkspaceTab('cash');" class="px-5 py-2.5 rounded-full bg-sageDeep text-cream text-xs font-semibold hover:bg-sageMid shadow-sm">
              Buka Neraca Kas &amp; Saran Ekspansi &rarr;
            </button>
          </div>
        </div>

        <div class="lg:col-span-6 reveal">
          <div class="blend-soft-left aspect-[16/10] w-full">
            <img
              id="photo-analitik"
              data-asset-id="analytics-harvest-tph"
              src="./assets/golden-hour.webp"
              width="1600"
              height="1067"
              alt="Tempat Pengumpulan Hasil panen tandan buah segar kelapa sawit pada cahaya golden hour"
              loading="lazy"
              class="w-full h-full object-cover golden-photo"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- ALUR PENGGUNAAN 4 LANGKAH (#alur) & PROFIL PENGGUNA (#pengguna) -->
    <section id="alur" class="border-t border-creamLine py-16 lg:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-16">
        <div class="space-y-8 reveal">
          <div class="max-w-2xl space-y-2">
            <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Alur Operasional</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep">Empat Langkah dari Batas Lahan ke Laporan Audit</h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="p-5 rounded-2xl bg-creamCard border border-creamLine space-y-1.5">
              <div class="font-serif text-3xl text-gold">01</div>
              <h3 class="text-sm font-semibold text-sageDeep">Gambar Poligon Blok</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Buka Globe 3D bersih, cari lokasi kebun, lalu gambar batas blok numerik untuk menghitung luas geodesik.</p>
            </div>
            <div class="p-5 rounded-2xl bg-creamCard border border-creamLine space-y-1.5">
              <div class="font-serif text-3xl text-gold">02</div>
              <h3 class="text-sm font-semibold text-sageDeep">Klik Deteksi Pohon Sawit</h3>
              <p class="text-xs text-sageMuted leading-relaxed">AI memeriksa kejelasan citra dan langsung mendeteksi pusat tajuk sawit di dalam batas kebun Anda.</p>
            </div>
            <div class="p-5 rounded-2xl bg-creamCard border border-creamLine space-y-1.5">
              <div class="font-serif text-3xl text-gold">03</div>
              <h3 class="text-sm font-semibold text-sageDeep">Periksa &amp; Konfirmasi</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Tinjau titik hasil AI pada peta, geser atau hapus jika ada yang keliru, lalu tekan Konfirmasi Semua.</p>
            </div>
            <div class="p-5 rounded-2xl bg-creamCard border border-creamLine space-y-1.5">
              <div class="font-serif text-3xl text-gold">04</div>
              <h3 class="text-sm font-semibold text-sageDeep">Analisis &amp; Ekspor</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Lihat estimasi jarak lapangan, optimalitas lahan, kebutuhan sisip, lalu unduh laporan PDF, GeoJSON, atau CSV.</p>
            </div>
          </div>
        </div>

        <div id="pengguna" class="space-y-8 pt-8 border-t border-creamLine reveal">
          <div class="max-w-2xl space-y-2">
            <span class="text-[11px] font-semibold uppercase tracking-[0.2em] text-goldDeep">Profil Pengguna</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-sageDeep">Dirancang untuk Setiap Peran di Perkebunan</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            <div class="p-6 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">Pemilik &amp; Manajemen</div>
              <h3 class="font-serif text-2xl text-sageDeep">Visibilitas Aset &amp; Neraca Lahan</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Memantau luas efektif tanam, tingkat optimalitas populasi, serta kebutuhan bibit sisip per blok secara transparan dalam satu laporan PDF ringkas.</p>
            </div>
            <div class="p-6 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">Asisten &amp; Tim Agronomi</div>
              <h3 class="font-serif text-2xl text-sageDeep">Evaluasi Pola Tanam Aktual</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Menganalisis jarak antar pokok di lapangan secara geodesik dan mencatat status produktivitas pohon berdasarkan verifikasi lapangan.</p>
            </div>
            <div class="p-6 rounded-2xl bg-creamCard border border-creamLine space-y-2">
              <div class="text-[11px] font-semibold uppercase tracking-wider text-goldDeep">Tim Pemetaan &amp; Auditor</div>
              <h3 class="font-serif text-2xl text-sageDeep">Validasi Citra &amp; Data GIS</h3>
              <p class="text-xs text-sageMuted leading-relaxed">Mengelola orthophoto GeoTIFF, memeriksa GSD &amp; metrik akurasi model terhadap Ground Truth, serta mengekspor GeoJSON, CSV, dan dataset YOLO.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FOOTER WITH MINIMAL PANORAMIC GOLDEN HOUR HORIZON -->
    <footer class="border-t border-creamLine pt-10 pb-10 bg-creamCard">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
    <!-- FOOTER WITH MINIMAL PANORAMIC GOLDEN HOUR HORIZON (PERMANENT LOCKED ASSET) -->
    <footer class="border-t border-creamLine pt-10 pb-10 bg-creamCard">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
        <div class="blend-footer-horizon h-24 sm:h-28 w-full rounded-xl">
          <img
            id="photo-footer"
            data-asset-id="footer-horizon"
            src="./assets/mapping-background.webp"
            width="2100"
            height="900"
            alt="Cakrawala perkebunan kelapa sawit saat senja golden hour"
            loading="lazy"
            class="w-full h-full object-cover object-center golden-photo"
          />
        </div>

        <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 text-xs text-sageMuted">
          <div>
            <span class="font-serif text-xl text-sageDeep">DigiPalm</span>
            <span class="mx-2 text-creamLine">|</span>
            <span>Pemetaan Geospasial 3D &amp; Sensus Pohon Kelapa Sawit</span>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <button type="button" onclick="switchMainView('dashboard')" class="px-4 py-1.5 rounded-full bg-sageDeep text-cream hover:bg-sageMid transition font-semibold">
              Masuk Ruang Pemetaan 3D &rarr;
            </button>
          </div>
        </div>
      </div>
    </footer>
  </div>

  <!-- =========================================================
       VIEW 2: MAPLIBRE 3D GLOBE MAPPING WORKSPACE (#dashboardView)
  ========================================================= -->
  <div id="dashboardView" class="view-panel view-hidden bg-cream text-sageDeep min-h-[calc(100vh-4rem)]">
    <!-- Clean Top Workspace Bar -->
    <div class="border-b border-creamLine bg-creamCard px-4 sm:px-6 lg:px-8 py-3">
      <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-3">
        <!-- Left: Back + Estate Name -->
        <div class="flex items-center gap-2.5">
          <button type="button" onclick="switchMainView('landing')" class="px-3 py-1.5 rounded-full border border-creamLine text-xs text-sageMuted hover:text-sageDeep hover:border-gold transition whitespace-nowrap">
            &larr; Profil
          </button>
          <input id="estateNameInput" type="text" value="Kebun Kelapa Sawit" oninput="saveWorkspace()" aria-label="Nama Kebun" class="bg-cream border border-creamLine rounded-full px-3.5 py-1.5 text-xs text-sageDeep font-semibold focus:outline-none focus:border-gold w-44 sm:w-52" />
        </div>

        <!-- Center: Search Location or Coordinates -->
        <div class="flex flex-1 min-w-[220px] max-w-md gap-1.5">
          <input id="mapSearchInput" type="search" placeholder="Cari lokasi kebun (mis. Rokan Hulu, Riau atau lat, lng)..." onkeydown="if(event.key==='Enter') searchMapLocation()" class="flex-1 min-w-0 px-3.5 py-1.5 rounded-full bg-cream border border-creamLine text-xs text-sageDeep placeholder:text-sageMuted/60 focus:outline-none focus:border-gold" />
          <button type="button" onclick="searchMapLocation()" class="px-4 py-1.5 rounded-full bg-sageDeep text-cream text-xs font-semibold hover:bg-sageMid transition shrink-0">Cari</button>
        </div>

        <!-- Right: Pengaturan Lanjutan + PDF Report -->
        <div class="flex items-center gap-2 text-xs shrink-0">
          <button type="button" onclick="openAdvancedModal('model')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-creamLine text-sageMuted hover:text-sageDeep hover:border-gold transition" title="Pengaturan Lanjutan (Model ONNX/API, Orthophoto, Proyeksi UTM, Ekspor GIS)">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
              <circle cx="12" cy="12" r="3" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c0 .66.39 1.26 1 1.51H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1Z" />
            </svg>
            <span class="hidden sm:inline">Pengaturan Lanjutan</span>
          </button>
          <button type="button" onclick="exportPdfReport()" class="px-4 py-1.5 rounded-full bg-sageDeep text-cream font-semibold hover:bg-sageMid transition shadow-sm">
            Unduh Laporan PDF
          </button>
        </div>
      </div>

      <!-- 3 Clean Workspace Tabs -->
      <div class="max-w-[1600px] mx-auto mt-3 pt-2.5 border-t border-creamLine/70 flex flex-wrap items-center justify-between gap-2">
        <div class="inline-flex flex-wrap items-center gap-1.5 p-1 rounded-2xl bg-cream border border-creamLine text-xs font-semibold">
          <button id="wsTab-map" type="button" onclick="switchWorkspaceTab('map')" class="px-4 py-1.5 rounded-xl bg-sageDeep text-cream transition shadow-sm">
            1. Peta 3D &amp; Deteksi Sawit
          </button>
          <button id="wsTab-cash" type="button" onclick="switchWorkspaceTab('cash')" class="px-4 py-1.5 rounded-xl text-sageMuted hover:text-sageDeep transition">
            2. Neraca Kas &amp; Saran Ekspansi
          </button>
          <button id="wsTab-inv" type="button" onclick="switchWorkspaceTab('inv')" class="px-4 py-1.5 rounded-xl text-sageMuted hover:text-sageDeep transition">
            3. Daftar Pohon &amp; Ekspor
          </button>
        </div>

        <!-- Live Mini-Summary Pill Linking Directly to Neraca Kas -->
        <button type="button" onclick="switchWorkspaceTab('cash')" class="hidden md:inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-cream border border-gold/45 text-[11px] text-sageDeep hover:border-gold transition tabular">
          <span class="w-2 h-2 rounded-full bg-emerald-600"></span>
          <span>Est. Laba Bersih: <strong id="miniCashNet" class="text-sageDeep">Rp 0/bln</strong></span>
          <span class="text-creamLine">|</span>
          <span>R/C: <strong id="miniCashRc" class="text-goldDeep">—</strong></span>
          <span class="text-goldDeep font-semibold">Buka Neraca &rarr;</span>
        </button>
      </div>
    </div>

    <!-- =========================================================
         TAB 1: PETA 3D & DETEKSI SAWIT (#wsPanel-map)
    ========================================================= -->
    <main id="wsPanel-map" class="max-w-[1600px] mx-auto px-4 sm:px-6 py-4 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <!-- LEFT COLUMN: 3D GLOBE + 4 PLAIN-LANGUAGE TOOLS -->
      <section class="lg:col-span-7 xl:col-span-8 space-y-3">
        <!-- 4 Plain-Language Map Tools -->
        <div class="rounded-2xl bg-creamCard border border-creamLine p-2.5 flex flex-wrap items-center justify-between gap-2 text-xs shadow-sm">
          <div class="flex flex-wrap items-center gap-1.5">
            <button id="toolBtn-explore" type="button" onclick="setTool('explore')" class="px-3.5 py-2 rounded-xl bg-sageDeep text-cream font-semibold transition">Geser Peta</button>
            <button id="toolBtn-polygon" type="button" onclick="setTool('polygon')" class="px-3.5 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep hover:border-gold font-medium transition">Gambar Batas Kebun</button>
            <button id="toolBtn-tree" type="button" onclick="setTool('tree')" class="px-3.5 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep hover:border-gold font-medium transition">Tandai Pohon Manual</button>
            <button id="toolBtn-ruler" type="button" onclick="setTool('ruler')" class="px-3.5 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep hover:border-gold font-medium transition">Ukur Jarak</button>
          </div>
          <div class="flex items-center gap-1.5 text-[11px]">
            <button id="btn-3d2d" type="button" onclick="toggle3D2D()" class="px-3 py-2 rounded-xl border border-creamLine text-sageDeep font-semibold hover:border-gold transition">3D / 2D</button>
            <button type="button" onclick="toggleMapFullscreen()" class="px-3 py-2 rounded-xl border border-creamLine text-sageMuted hover:text-sageDeep font-medium transition">Layar Penuh</button>
          </div>
        </div>

        <!-- Contextual Action Strip -->
        <div id="toolContextBar" class="hidden flex flex-wrap items-center justify-between gap-2 px-4 py-2.5 rounded-2xl bg-sageDeep text-cream border border-gold/40 text-xs shadow-sm">
          <span id="toolContextText" class="text-goldLight font-medium"></span>
          <div id="toolContextActions" class="flex flex-wrap items-center gap-2"></div>
        </div>

        <!-- Tree-by-Tree Guided Verification Bar ("Periksa Hasil") -->
        <div id="reviewBar" class="hidden flex flex-wrap items-center justify-between gap-2 px-4 py-2.5 rounded-2xl bg-sageDeep text-cream border border-gold/50 text-xs shadow-md">
          <div class="flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-gold animate-pulse"></span>
            <span id="reviewBarText" class="font-semibold text-goldLight">Pohon 1 dari 0</span>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 text-[11px]">
            <button type="button" onclick="stepReview(-1)" class="px-2.5 py-1 rounded-full border border-cream/25 text-cream hover:border-gold">Sebelumnya</button>
            <button type="button" onclick="stepReview(1)" class="px-2.5 py-1 rounded-full border border-cream/25 text-cream hover:border-gold">Berikutnya</button>
            <button type="button" onclick="markReviewItemOk()" class="px-3 py-1 rounded-full bg-emerald-500 text-sageDeep font-bold">Benar</button>
            <button type="button" onclick="deleteCurrentReviewItem()" class="px-3 py-1 rounded-full bg-rose-500/85 text-white font-semibold">Hapus</button>
            <button type="button" onclick="closeReviewMode()" class="px-2.5 py-1 rounded-full border border-cream/20 text-sageTint">Tutup</button>
          </div>
        </div>

        <!-- Orthophoto Opacity Strip -->
        <div id="orthoControlBar" class="hidden flex flex-wrap items-center justify-between gap-2 px-4 py-2 rounded-2xl bg-creamCard border border-creamLine text-xs">
          <div class="flex items-center gap-2.5">
            <span class="font-semibold text-sageDeep">Transparansi Gambar Udara:</span>
            <input id="orthoOpacitySlider" type="range" min="0" max="1" step="0.05" value="0.90" oninput="setOrthoOpacity(this.value)" class="w-24 accent-sageDeep" />
            <span id="orthoOpacityVal" class="tabular text-sageMuted font-medium">90%</span>
          </div>
          <button type="button" onclick="zoomToOrtho()" class="text-goldDeep hover:underline font-semibold">Fokus ke Gambar Udara</button>
        </div>

        <!-- 3D Globe Frame -->
        <div id="mapFrame" class="relative rounded-2xl overflow-hidden border border-creamLine shadow-lg bg-[#050811]">
          <!-- Compact Glassmorphic 3D Globe Toolbar (Top-Left) -->
          <div class="absolute top-3 left-3 z-20 flex flex-wrap items-center gap-1.5 max-w-[92%]">
            <button id="btn-orbit" type="button" onclick="startGlobeOrbit()" class="px-3 py-1.5 rounded-lg bg-[#13241B]/85 backdrop-blur-md border border-gold/40 text-cream text-[11px] font-semibold hover:bg-gold hover:text-sageDeep transition">
              Putar / Orbit
            </button>
            <button id="btn-stop" type="button" onclick="stopGlobeOrbit()" class="px-3 py-1.5 rounded-lg bg-[#13241B]/85 backdrop-blur-md border border-cream/20 text-sageTint text-[11px] font-medium hover:border-gold hover:text-cream transition">
              Stop
            </button>
            <select id="basemapSelect" onchange="switchBasemap(this.value)" aria-label="Pilih Layer Citra" class="px-2.5 py-1.5 rounded-lg bg-[#13241B]/90 backdrop-blur-md border border-cream/25 text-cream text-[11px] font-medium focus:outline-none focus:border-gold">
              <option value="hybrid">Satelit 3D Hybrid</option>
              <option value="satellite">Satelit Murni</option>
              <option value="sentinel">Sentinel-2 Cloudless</option>
              <option value="osm">Peta Standar (OSM)</option>
            </select>
          </div>

          <!-- Honest Over-Zoom Resolution Banner -->
          <div id="overZoomBanner" class="hidden absolute top-14 left-1/2 -translate-x-1/2 z-20 max-w-[92%] px-4 py-1.5 rounded-full bg-sageDeep/95 border border-gold/60 text-goldLight text-[11px] text-center shadow-lg pointer-events-none">
            Perbesaran melebihi resolusi asli sumber citra — zoom lebih jauh hanya perbesaran digital, bukan detail HD baru.
          </div>

          <!-- MapLibre 3D Globe Container -->
          <div id="globe"></div>

          <!-- Live Telemetry HUD Bar -->
          <div class="bg-sageDeep text-sageTint px-4 py-2 flex flex-wrap items-center justify-between gap-2 text-[11px] tabular">
            <div class="flex flex-wrap items-center gap-x-3 gap-y-1">
              <span>Layer: <strong id="hudProvider" class="text-cream">Satelit 3D Hybrid</strong></span>
              <span class="text-cream/20">|</span>
              <span>Z: <strong id="hudZoom" class="text-cream">4,5 / 18</strong></span>
              <span class="hidden sm:inline text-cream/20">|</span>
              <span class="hidden sm:inline">Pitch: <strong id="hudPitch" class="text-cream">18&deg;</strong></span>
              <span class="hidden md:inline text-cream/20">|</span>
              <span class="hidden md:inline">Alt: <strong id="hudAlt" class="text-cream">—</strong></span>
              <span class="hidden md:inline text-cream/20">|</span>
              <span class="hidden md:inline">GSD: <strong id="hudGsd" class="text-goldLight">—</strong></span>
              <span class="hidden sm:inline text-cream/20">|</span>
              <span class="hidden sm:inline">WGS84: <strong id="hudCursor" class="text-cream">-0.789300, 113.921300</strong></span>
            </div>
            <button type="button" onclick="openGoogleEarthExternal()" class="text-goldLight hover:underline text-[11px] shrink-0">
              Google Earth Web &#8599;
            </button>
          </div>
        </div>

        <!-- Quick Bridge Card to Neraca Kas & Saran Ekspansi -->
        <div class="rounded-2xl bg-creamCard border border-creamLine p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 shadow-sm">
          <div class="space-y-0.5">
            <div class="text-[10px] uppercase tracking-[0.16em] text-goldDeep font-semibold">Integrasi Ekonomi Kebun</div>
            <div class="text-xs sm:text-sm font-semibold text-sageDeep">Hitung Neraca Kas, Titik Impas (BEP), &amp; Saran Ekspansi dari Data Kebun Ini</div>
            <p class="text-[11px] text-sageMuted">Luas lahan, jumlah pokok terverifikasi, dan kebutuhan sisip otomatis tersambung ke kalkulator ekonomi.</p>
          </div>
          <button type="button" onclick="switchWorkspaceTab('cash')" class="px-4 py-2 rounded-full bg-sageDeep text-cream text-xs font-semibold hover:bg-sageMid transition shrink-0">
            Buka Neraca Kas &rarr;
          </button>
        </div>
      </section>

      <!-- RIGHT COLUMN: ONE-CLICK AI DETECTION & ESTATE SUMMARY -->
      <aside class="lg:col-span-5 xl:col-span-4 space-y-4">

        <!-- PRIMARY ONE-CLICK AI CARD -->
        <div class="rounded-2xl bg-creamCard border border-creamLine overflow-hidden shadow-sm">
          <!-- Subtle Blended Nadir Canopy Strip (Permanent Asset #5) -->
          <div class="blend-banner-strip h-20 w-full">
            <img
              data-asset-id="ai-nadir-crowns"
              src="./assets/ai-detection.webp"
              width="1920"
              height="1080"
              alt="Perspektif udara tajuk kelapa sawit untuk analisis AI"
              loading="lazy"
              class="w-full h-full object-cover object-center golden-photo"
            />
          </div>
          <div class="p-5 pt-2 space-y-4">
          <!-- Guided 3-Step Strip -->
          <div class="grid grid-cols-3 gap-1.5 text-[10px] font-semibold text-center">
            <div id="guideStep-1" class="py-1.5 px-2 rounded-xl bg-sageTint text-sageDeep">1. Gambar Batas</div>
            <div id="guideStep-2" class="py-1.5 px-2 rounded-xl bg-cream text-sageMuted border border-creamLine">2. Deteksi Pohon</div>
            <div id="guideStep-3" class="py-1.5 px-2 rounded-xl bg-cream text-sageMuted border border-creamLine">3. Periksa &amp; Simpan</div>
          </div>

          <!-- Primary CTA: Deteksi Pohon Sawit -->
          <div class="space-y-2 text-center pt-1">
            <button id="btnRunAi" type="button" onclick="runAiDetectionPipeline()" class="w-full py-3.5 px-5 rounded-2xl bg-sageDeep text-cream text-sm font-semibold hover:bg-sageMid transition shadow-md border border-gold/40 flex items-center justify-center gap-2">
              <svg class="w-4 h-4 text-goldLight" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <circle cx="11" cy="11" r="7" /><path stroke-linecap="round" d="m20 20-3.5-3.5" />
              </svg>
              <span>Deteksi Pohon Sawit</span>
            </button>
            <p class="text-xs text-sageMuted leading-relaxed">
              Biarkan AI mengenali dan menghitung pohon sawit secara otomatis di dalam area yang Anda pilih.
            </p>
          </div>

          <!-- Sensitivity Selector + Optional Drone Orthophoto Upload -->
          <div class="pt-2 border-t border-creamLine space-y-2.5 text-xs">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[11px] font-semibold text-sageDeep">Kalibrasi Sensitivitas Tajuk</span>
              <select id="aiSensitivitySelect" class="px-2.5 py-1 rounded-full bg-cream border border-creamLine text-[11px] font-medium text-sageDeep focus:outline-none focus:border-gold">
                <option value="conservative">Konservatif (Sangat Ketat)</option>
                <option value="balanced" selected>Seimbang (Rekomendasi)</option>
                <option value="sensitive">Sensitif (Tajuk Muda/Rapat)</option>
              </select>
            </div>
            <div class="flex items-center justify-between gap-2">
              <div class="min-w-0">
                <div class="text-[11px] font-semibold text-sageDeep">Sumber Citra AI</div>
                <div id="simpleImageStatus" class="text-[11px] text-sageMuted truncate">Otomatis dari Satelit Globe 3D</div>
              </div>
              <label class="px-3 py-1.5 rounded-full bg-cream border border-gold/60 text-sageDeep font-semibold text-[11px] cursor-pointer hover:bg-gold/15 transition shrink-0">
                Unggah Drone / GeoTIFF
                <input id="simpleOrthoInput" type="file" accept=".tif,.tiff,image/tiff,image/png,image/jpeg" class="hidden" onchange="handleOrthoUpload(event)" />
              </label>
            </div>
          </div>

          <!-- Real 5-Step Progress Indicator -->
          <div id="aiProgressCard" class="hidden rounded-xl bg-cream border border-creamLine p-3.5 space-y-2 text-xs">
            <div class="text-[11px] font-semibold text-sageDeep">Status Pemrosesan</div>
            <ul class="space-y-1.5 text-[11px]">
              <li id="prog-1" class="flex items-center gap-2 text-sageMuted"><span class="w-2 h-2 rounded-full bg-creamLine"></span> Memeriksa area kebun</li>
              <li id="prog-2" class="flex items-center gap-2 text-sageMuted"><span class="w-2 h-2 rounded-full bg-creamLine"></span> Menyiapkan citra</li>
              <li id="prog-3" class="flex items-center gap-2 text-sageMuted"><span class="w-2 h-2 rounded-full bg-creamLine"></span> Menganalisis pohon sawit</li>
              <li id="prog-4" class="flex items-center gap-2 text-sageMuted"><span class="w-2 h-2 rounded-full bg-creamLine"></span> Menghitung hasil deteksi</li>
              <li id="prog-5" class="flex items-center gap-2 text-sageMuted"><span class="w-2 h-2 rounded-full bg-creamLine"></span> Menyelesaikan pemetaan</li>
            </ul>
          </div>

          <!-- Friendly Plain-Language Guidance Card -->
          <div id="aiNoticeCard" class="hidden rounded-xl bg-[#FDF9F0] border border-gold/50 p-4 space-y-2.5 text-xs">
            <p id="aiNoticeMessage" class="text-sageDeep font-medium leading-relaxed"></p>
            <div id="aiNoticeHint" class="text-[11px] text-sageMuted leading-relaxed"></div>
            <div id="aiNoticeActions" class="flex flex-wrap gap-2 pt-1"></div>
          </div>

          <!-- Staging Results Summary & 3 Verification Actions -->
          <div id="aiResultsCard" class="hidden rounded-xl bg-sageDeep text-cream p-4 space-y-3.5 border border-gold/40">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[11px] uppercase tracking-wider text-goldLight font-semibold">Ringkasan Hasil Deteksi</span>
              <span id="resStatusBadge" class="text-[10px] px-2.5 py-0.5 rounded-full bg-gold/20 text-goldLight">Menunggu Verifikasi</span>
            </div>

            <div class="grid grid-cols-2 gap-2.5 text-xs tabular">
              <div class="p-2.5 rounded-xl bg-[#13241B] border border-cream/10">
                <div class="text-[10px] text-sageTint/75">Total Pohon Terdeteksi</div>
                <div id="resTotalDetected" class="font-serif text-2xl text-goldLight">0 pohon</div>
              </div>
              <div class="p-2.5 rounded-xl bg-[#13241B] border border-cream/10">
                <div class="text-[10px] text-sageTint/75">Luas Area Dianalisis</div>
                <div id="resAreaAnalyzed" class="font-serif text-2xl text-cream">0,00 Ha</div>
              </div>
              <div class="p-2.5 rounded-xl bg-[#13241B] border border-cream/10">
                <div class="text-[10px] text-sageTint/75">Perlu Diperiksa (&lt;70%)</div>
                <div id="resNeedCheck" class="text-sm font-bold text-amber-300 mt-0.5">0 pohon</div>
              </div>
              <div class="p-2.5 rounded-xl bg-[#13241B] border border-cream/10">
                <div class="text-[10px] text-sageTint/75">Kualitas Citra</div>
                <div id="resImageQuality" class="text-sm font-bold text-emerald-300 mt-0.5">—</div>
              </div>
            </div>

            <div id="resEngineNote" class="text-[10px] text-sageTint/80 leading-relaxed"></div>

            <div class="space-y-2 pt-1">
              <button type="button" onclick="confirmStagingToInventory()" class="w-full py-2.5 rounded-xl bg-gold text-sageDeep text-xs font-bold hover:bg-goldLight transition">
                Konfirmasi Semua (Simpan Hasil Deteksi)
              </button>
              <div class="grid grid-cols-2 gap-2 text-[11px]">
                <button type="button" onclick="startReviewMode()" class="py-2 rounded-xl border border-gold/50 text-goldLight font-semibold hover:bg-gold/10 transition">
                  Periksa Hasil
                </button>
                <button type="button" onclick="runAiDetectionPipeline()" class="py-2 rounded-xl border border-cream/20 text-cream hover:border-gold transition">
                  Ulangi Deteksi
                </button>
              </div>
            </div>
          </div>
          </div>
        </div>

        <!-- AUTOMATIC ESTATE SUMMARY & NUMERIC BLOCKS -->
        <div class="rounded-2xl bg-creamCard border border-creamLine p-5 space-y-4 shadow-sm">
          <div class="flex items-center justify-between">
            <h2 class="font-serif text-2xl text-sageDeep">Ringkasan Kebun</h2>
            <button type="button" onclick="addNewBlock()" class="px-3 py-1 rounded-full border border-creamLine text-[11px] font-semibold text-sageDeep hover:border-gold transition">
              + Tambah Blok
            </button>
          </div>

          <div id="blockChips" class="flex flex-wrap gap-1.5"></div>

          <div class="grid grid-cols-2 gap-2.5 tabular">
            <div class="p-3 rounded-xl bg-cream border border-creamLine">
              <div class="text-[10px] uppercase tracking-wider text-sageMuted">Pohon Tersimpan</div>
              <div id="kpiTotalTrees" class="font-serif text-2xl text-sageDeep mt-0.5">0 Pokok</div>
              <div id="kpiDensityHa" class="text-[10px] text-sageMuted">Kepadatan: 0 pokok/Ha</div>
            </div>
            <div class="p-3 rounded-xl bg-cream border border-creamLine">
              <div class="text-[10px] uppercase tracking-wider text-sageMuted">Luas Lahan</div>
              <div id="kpiAreaHa" class="font-serif text-2xl text-sageDeep mt-0.5">0,00 Ha</div>
              <div id="kpiAreaM2" class="text-[10px] text-sageMuted">Keliling: 0 m</div>
            </div>
            <div class="p-3 rounded-xl bg-cream border border-creamLine">
              <div class="text-[10px] uppercase tracking-wider text-sageMuted">Estimasi Jarak Lapangan</div>
              <div id="kpiFieldSpacing" class="font-serif text-2xl text-sageDeep mt-0.5">—</div>
              <div id="kpiMedianSpacing" class="text-[10px] text-sageMuted">Dihitung otomatis dari posisi nyata</div>
            </div>
            <div class="p-3 rounded-xl bg-cream border border-creamLine">
              <div class="text-[10px] uppercase tracking-wider text-sageMuted">Optimalitas Lahan</div>
              <div id="kpiOptimality" class="font-serif text-2xl text-sageMid mt-0.5">—</div>
              <div id="kpiSisipEstimate" class="text-[10px] text-sageMuted">Acuan standar: 143 pokok/Ha</div>
            </div>
          </div>

          <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-cream border border-creamLine text-[11px] tabular">
            <span class="text-sageMuted">Verifikasi Produktivitas:</span>
            <span class="font-semibold text-sageDeep">
              <span id="kpiProdCount" class="text-emerald-700">0 Produktif</span>
              <span class="mx-1.5 text-creamLine">|</span>
              <span id="kpiNonProdCount" class="text-amber-700">0 Blm Produktif</span>
            </span>
          </div>

          <!-- Collapsible Neraca Lahan -->
          <details class="rounded-xl bg-cream border border-creamLine p-3 text-xs">
            <summary class="cursor-pointer font-semibold text-sageDeep flex items-center justify-between">
              <span>Neraca Lahan Operasional</span>
              <span id="balEffectiveBadge" class="text-[11px] font-normal text-sageMuted">Efektif: 0,00 Ha</span>
            </summary>
            <div class="pt-3 space-y-2.5 tabular">
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label class="block text-[10px] text-sageMuted mb-1">Jalan / Infrastruktur (Ha)</label>
                  <input id="balInfraHa" type="number" min="0" step="0.05" value="0" oninput="renderLandBalance(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine text-sageDeep" />
                </div>
                <div>
                  <label class="block text-[10px] text-sageMuted mb-1">Konservasi / HCV (Ha)</label>
                  <input id="balHcvHa" type="number" min="0" step="0.05" value="0" oninput="renderLandBalance(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine text-sageDeep" />
                </div>
              </div>
              <div class="flex justify-between text-[11px]">
                <span class="text-sageMuted">Luas Efektif Tanam</span>
                <strong id="balEffectiveHa" class="text-sageDeep">0,00 Ha (0%)</strong>
              </div>
            </div>
          </details>

          <div class="flex items-center justify-between pt-1 text-[11px]">
            <span id="saveStateBadge" class="text-sageMuted">Tersimpan otomatis di perangkat</span>
            <button type="button" onclick="openResetModal()" class="text-rose-700 hover:underline font-medium">Mulai Kebun Baru (Bersihkan Peta)</button>
          </div>
        </div>
      </aside>
    </main>

    <!-- =========================================================
         TAB 2: NERACA KAS, KALIBRASI EKONOMI & SARAN EKSPANSI
    ========================================================= -->
    <section id="wsPanel-cash" class="hidden max-w-[1600px] mx-auto px-4 sm:px-6 py-6 space-y-6">
      <!-- Scope Header & Sync Status with Blended Golden Hour Harvest Banner (Permanent Asset #6) -->
      <div class="rounded-2xl bg-creamCard border border-creamLine overflow-hidden shadow-sm">
        <div class="blend-banner-strip h-24 sm:h-28 w-full">
          <img
            data-asset-id="analytics-harvest-tph"
            src="./assets/golden-hour.webp"
            width="1600"
            height="1067"
            alt="Hasil panen tandan buah segar kelapa sawit di TPH"
            loading="lazy"
            class="w-full h-full object-cover object-center golden-photo"
          />
        </div>
        <div class="p-5 pt-2 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="space-y-1">
            <div class="text-[10px] uppercase tracking-[0.2em] text-goldDeep font-semibold">Ilmu Ekonomi Usaha Tani Kelapa Sawit</div>
            <h2 class="font-serif text-3xl text-sageDeep leading-tight">Neraca Kas, Efisiensi Biaya &amp; Saran Ekspansi</h2>
            <p class="text-xs text-sageMuted">Seluruh perhitungan pendapatan TBS, pengeluaran perawatan, titik impas (BEP), dan rekomendasi ekspansi dikalibrasi otomatis dari data kebun Anda.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 text-xs shrink-0">
            <label for="cashScopeSelect" class="text-sageMuted font-medium">Cakupan Analisis:</label>
            <select id="cashScopeSelect" onchange="recalcCashflow()" class="px-3.5 py-2 rounded-full bg-cream border border-creamLine text-sageDeep font-semibold focus:outline-none focus:border-gold">
              <option value="all">Seluruh Kebun Terpetakan</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Fallback Simulation Strip when no polygon is drawn yet -->
      <div id="cashSimBanner" class="hidden rounded-2xl bg-[#FDF9F0] border border-gold/55 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs">
        <div class="space-y-0.5">
          <div class="font-semibold text-sageDeep">Mode Simulasi Sementara (Belum Ada Poligon di Peta 3D)</div>
          <p class="text-[11px] text-sageMuted">Anda tetap dapat menghitung neraca kas dengan luas &amp; populasi sementara di kanan, atau gambar batas kebun di Tab 1 agar tersinkron otomatis.</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 tabular shrink-0">
          <label class="flex items-center gap-1.5 bg-creamCard border border-creamLine rounded-xl px-2.5 py-1.5">
            <span class="text-[10px] text-sageMuted">Luas (Ha)</span>
            <input id="simAreaHa" type="number" min="0.5" step="0.5" value="5" oninput="recalcCashflow(); saveWorkspace();" class="w-14 bg-transparent font-bold text-sageDeep focus:outline-none text-right" />
          </label>
          <label class="flex items-center gap-1.5 bg-creamCard border border-creamLine rounded-xl px-2.5 py-1.5">
            <span class="text-[10px] text-sageMuted">Pokok</span>
            <input id="simTreeCount" type="number" min="10" step="10" value="620" oninput="recalcCashflow(); saveWorkspace();" class="w-16 bg-transparent font-bold text-sageDeep focus:outline-none text-right" />
          </label>
        </div>
      </div>

      <!-- Synced Estate Data Strip -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 text-xs tabular">
        <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
          <div class="text-[10px] uppercase tracking-wider text-sageMuted">Luas Lahan Analisis</div>
          <div id="cfSyncArea" class="font-serif text-2xl text-sageDeep mt-0.5">0,00 Ha</div>
          <div id="cfSyncSource" class="text-[10px] text-sageMuted">Sinkron dari Peta 3D</div>
        </div>
        <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
          <div class="text-[10px] uppercase tracking-wider text-sageMuted">Populasi Pohon</div>
          <div id="cfSyncTrees" class="font-serif text-2xl text-sageDeep mt-0.5">0 Pokok</div>
          <div id="cfSyncDensity" class="text-[10px] text-sageMuted">Kepadatan: 0 pokok/Ha</div>
        </div>
        <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
          <div class="text-[10px] uppercase tracking-wider text-sageMuted">Optimalitas &amp; Sisip</div>
          <div id="cfSyncOpt" class="font-serif text-2xl text-sageMid mt-0.5">—</div>
          <div id="cfSyncSisip" class="text-[10px] text-sageMuted">Potensi sisip: 0 pokok</div>
        </div>
        <div class="p-3.5 rounded-2xl bg-creamCard border border-creamLine">
          <div class="text-[10px] uppercase tracking-wider text-sageMuted">Jarak Lapangan Rata-rata</div>
          <div id="cfSyncSpacing" class="font-serif text-2xl text-sageDeep mt-0.5">—</div>
          <div class="text-[10px] text-sageMuted">Acuan standar: 143 pokok/Ha</div>
        </div>
      </div>

      <!-- INPUT CONFIGURATION: PENDAPATAN (LEFT) & PENGELUARAN PERAWATAN (RIGHT) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- B. Konfigurasi Pendapatan -->
        <div class="lg:col-span-5 rounded-2xl bg-creamCard border border-creamLine p-5 space-y-4 shadow-sm">
          <div class="flex items-center justify-between">
            <div>
              <span class="text-[10px] uppercase tracking-wider text-goldDeep font-semibold">Bagian A · Pemasukan</span>
              <h3 class="font-serif text-2xl text-sageDeep">Pendapatan Panen TBS</h3>
            </div>
            <span id="cfYieldBenchBadge" class="px-2.5 py-1 rounded-full bg-sageTint text-sageDeep text-[10px] font-semibold">Rata-rata Kebun Rakyat</span>
          </div>

          <!-- Harga TBS -->
          <div class="space-y-1.5 text-xs">
            <div class="flex items-center justify-between">
              <label for="cfHargaTbs" class="font-semibold text-sageDeep">Harga TBS Saat Ini (Rp / kg)</label>
              <div class="flex items-center gap-1 text-[10px]">
                <button type="button" onclick="setHargaTbs(2500)" class="px-2 py-0.5 rounded-full bg-cream border border-creamLine hover:border-gold">Rp 2.500</button>
                <button type="button" onclick="setHargaTbs(2850)" class="px-2 py-0.5 rounded-full bg-cream border border-creamLine hover:border-gold">Rp 2.850</button>
                <button type="button" onclick="setHargaTbs(3200)" class="px-2 py-0.5 rounded-full bg-cream border border-creamLine hover:border-gold">Rp 3.200</button>
              </div>
            </div>
            <input id="cfHargaTbs" type="number" min="100" step="50" value="2850" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-3.5 py-2 rounded-xl bg-cream border border-creamLine text-sm font-bold text-sageDeep tabular focus:outline-none focus:border-gold" />
          </div>

          <!-- Dual Synchronized Tonase Inputs -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs tabular">
            <div>
              <label for="cfTonaseBulan" class="block font-semibold text-sageDeep mb-1">Total Panen / Bulan (Ton)</label>
              <input id="cfTonaseBulan" type="number" min="0" step="0.1" value="7.5" oninput="syncProdFromTonase(); saveWorkspace();" class="w-full px-3 py-2 rounded-xl bg-cream border border-creamLine text-sm font-bold text-sageDeep focus:outline-none focus:border-gold" />
            </div>
            <div>
              <label for="cfProdHaThn" class="block font-semibold text-sageDeep mb-1">Produktivitas (Ton/Ha/Thn)</label>
              <input id="cfProdHaThn" type="number" min="0" step="0.5" value="18.0" oninput="syncTonaseFromProd(); saveWorkspace();" class="w-full px-3 py-2 rounded-xl bg-cream border border-creamLine text-sm font-bold text-sageDeep focus:outline-none focus:border-gold" />
            </div>
          </div>

          <div class="p-3 rounded-xl bg-cream border border-creamLine flex items-center justify-between text-xs tabular">
            <span class="text-sageMuted">Rata-rata Hasil per Pohon</span>
            <strong id="cfKgPerTreeMonth" class="text-sageDeep">0,0 kg TBS / pokok / bln</strong>
          </div>

          <!-- Pola Musim Panen -->
          <div class="space-y-1.5 text-xs pt-1">
            <div class="font-semibold text-sageDeep">Pola Musim Panen (Proyeksi 12 Bulan)</div>
            <div class="grid grid-cols-2 gap-1.5 p-1 rounded-xl bg-cream border border-creamLine text-[11px] font-semibold">
              <button id="seasonBtn-stable" type="button" onclick="setSeasonMode('stable')" class="py-1.5 rounded-lg bg-sageDeep text-cream transition">Rata-rata Stabil</button>
              <button id="seasonBtn-seasonal" type="button" onclick="setSeasonMode('seasonal')" class="py-1.5 rounded-lg text-sageMuted hover:text-sageDeep transition">Musiman (Trek &amp; Puncak)</button>
            </div>
          </div>
        </div>

        <!-- C. Konfigurasi Pengeluaran Perawatan -->
        <div class="lg:col-span-7 rounded-2xl bg-creamCard border border-creamLine p-5 space-y-4 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <span class="text-[10px] uppercase tracking-wider text-goldDeep font-semibold">Bagian B · Pengeluaran Perawatan</span>
              <h3 class="font-serif text-2xl text-sageDeep">Rincian Biaya Tetap &amp; Variabel</h3>
            </div>
            <div class="text-right text-[11px] tabular">
              <span class="text-sageMuted">Tetap: <strong id="cfFixedSub" class="text-sageDeep">Rp 0</strong></span>
              <span class="mx-1.5 text-creamLine">|</span>
              <span class="text-sageMuted">Variabel: <strong id="cfVarSub" class="text-sageDeep">Rp 0</strong></span>
            </div>
          </div>

          <div class="space-y-2.5 text-xs tabular">
            <!-- 1. Pemupukan -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center p-2.5 rounded-xl bg-cream border border-creamLine">
              <div class="sm:col-span-6">
                <div class="font-semibold text-sageDeep">1. Biaya Pemupukan (Tetap)</div>
                <div class="text-[10px] text-sageMuted">Rp / pokok / tahun (&times; jumlah pohon &divide; 12 bln)</div>
              </div>
              <div class="sm:col-span-3">
                <input id="cfCostPupuk" type="number" min="0" step="5000" value="85000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
              </div>
              <div id="cfOutPupuk" class="sm:col-span-3 text-right font-semibold text-sageDeep">Rp 0/bln</div>
            </div>

            <!-- 2. Penyiangan & Tunas -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center p-2.5 rounded-xl bg-cream border border-creamLine">
              <div class="sm:col-span-6">
                <div class="font-semibold text-sageDeep">2. Penyiangan Gulma, Herbisida &amp; Tunas (Tetap)</div>
                <div class="text-[10px] text-sageMuted">Rp / Ha / bulan</div>
              </div>
              <div class="sm:col-span-3">
                <input id="cfCostGulma" type="number" min="0" step="10000" value="220000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
              </div>
              <div id="cfOutGulma" class="sm:col-span-3 text-right font-semibold text-sageDeep">Rp 0/bln</div>
            </div>

            <!-- 3. Upah Panen & Angkut -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center p-2.5 rounded-xl bg-[#FDF9F0] border border-gold/40">
              <div class="sm:col-span-6">
                <div class="font-semibold text-sageDeep">3. Upah Panen, Langsir &amp; Angkut ke PKS (Variabel)</div>
                <div class="text-[10px] text-sageMuted">Rp / kg TBS (mengikuti tonase panen aktual)</div>
              </div>
              <div class="sm:col-span-3">
                <input id="cfCostPanen" type="number" min="0" step="20" value="420" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
              </div>
              <div id="cfOutPanen" class="sm:col-span-3 text-right font-semibold text-goldDeep">Rp 0/bln</div>
            </div>

            <!-- 4. Jalan & Parit -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center p-2.5 rounded-xl bg-cream border border-creamLine">
              <div class="sm:col-span-6">
                <div class="font-semibold text-sageDeep">4. Perawatan Jalan, Parit &amp; Sarana Kebun (Tetap)</div>
                <div class="text-[10px] text-sageMuted">Rp / Ha / bulan</div>
              </div>
              <div class="sm:col-span-3">
                <input id="cfCostJalan" type="number" min="0" step="10000" value="120000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
              </div>
              <div id="cfOutJalan" class="sm:col-span-3 text-right font-semibold text-sageDeep">Rp 0/bln</div>
            </div>

            <!-- 5. Pengawasan & Cadangan -->
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center p-2.5 rounded-xl bg-cream border border-creamLine">
              <div class="sm:col-span-6">
                <div class="font-semibold text-sageDeep">5. Pengawasan, Administrasi &amp; Cadangan (Tetap)</div>
                <div class="text-[10px] text-sageMuted">Rp / Ha / bulan</div>
              </div>
              <div class="sm:col-span-3">
                <input id="cfCostAdmin" type="number" min="0" step="10000" value="100000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
              </div>
              <div id="cfOutAdmin" class="sm:col-span-3 text-right font-semibold text-sageDeep">Rp 0/bln</div>
            </div>
          </div>
        </div>
      </div>

      <!-- D. 4 KARTU RINGKASAN NERACA KAS UTAMA -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 tabular">
        <div class="rounded-2xl bg-creamCard border border-creamLine p-5 space-y-1 shadow-sm">
          <div class="text-[11px] font-semibold text-sageMuted">Pendapatan Kotor (Omzet TBS)</div>
          <div id="kpiRevMonth" class="font-serif text-3xl text-sageDeep">Rp 0</div>
          <div id="kpiRevYear" class="text-[11px] text-sageMuted">Rp 0 / tahun</div>
        </div>
        <div class="rounded-2xl bg-creamCard border border-creamLine p-5 space-y-1 shadow-sm">
          <div class="text-[11px] font-semibold text-sageMuted">Total Pengeluaran Perawatan</div>
          <div id="kpiCostMonth" class="font-serif text-3xl text-sageDeep">Rp 0</div>
          <div id="kpiCostYear" class="text-[11px] text-sageMuted">Rp 0 / tahun (0% dari omzet)</div>
        </div>
        <div id="kpiNetCard" class="rounded-2xl bg-sageDeep text-cream border border-gold/40 p-5 space-y-1 shadow-md">
          <div class="text-[11px] font-semibold text-goldLight">Arus Kas Bersih (Laba Bersih)</div>
          <div id="kpiNetMonth" class="font-serif text-3xl text-cream">Rp 0</div>
          <div id="kpiNetYear" class="text-[11px] text-sageTint">Rp 0 / tahun</div>
        </div>
        <div class="rounded-2xl bg-creamCard border border-creamLine p-5 space-y-1.5 shadow-sm">
          <div class="flex items-center justify-between gap-2">
            <span class="text-[11px] font-semibold text-sageMuted">Rasio Kesehatan (R/C Ratio)</span>
            <span id="kpiRcBadge" class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-emerald-800">Sehat</span>
          </div>
          <div id="kpiRcValue" class="font-serif text-3xl text-sageDeep">0,00x</div>
          <div id="kpiRcExplain" class="text-[10px] text-sageMuted leading-snug">Setiap Rp 1.000 biaya perawatan menghasilkan Rp 0 pendapatan TBS.</div>
        </div>
      </div>

      <!-- ANALISIS TITIK IMPAS (BEP), ALOKASI KAS & GRAFIK 12 BULAN -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Tabel BEP & Porsi Alokasi Kas Sehat -->
        <div class="lg:col-span-5 rounded-2xl bg-creamCard border border-creamLine p-5 space-y-4 shadow-sm text-xs tabular">
          <div>
            <span class="text-[10px] uppercase tracking-wider text-goldDeep font-semibold">Titik Impas &amp; Efisiensi</span>
            <h3 class="font-serif text-2xl text-sageDeep">Analisis Keamanan Usaha Kebun</h3>
          </div>

          <div class="divide-y divide-creamLine">
            <div class="py-2.5 flex items-center justify-between gap-2">
              <div>
                <div class="font-semibold text-sageDeep">Biaya Produksi / HPP (BEP Harga)</div>
                <div id="bepPriceSafe" class="text-[10px] text-emerald-700">Batas aman penurunan harga TBS: —</div>
              </div>
              <strong id="bepPriceVal" class="text-sm text-sageDeep">Rp 0 / kg</strong>
            </div>
            <div class="py-2.5 flex items-center justify-between gap-2">
              <div>
                <div class="font-semibold text-sageDeep">Target Panen Minimal (BEP Produksi)</div>
                <div class="text-[10px] text-sageMuted">Minimal tonase/bulan agar seluruh biaya tertutup</div>
              </div>
              <strong id="bepProdVal" class="text-sm text-sageDeep">0,00 Ton/bln</strong>
            </div>
            <div class="py-2.5 flex items-center justify-between gap-2">
              <span class="text-sageMuted">Margin Keuntungan Bersih</span>
              <strong id="cfMarginPct" class="text-sageDeep">0,0%</strong>
            </div>
            <div class="py-2.5 flex items-center justify-between gap-2">
              <span class="text-sageMuted">Laba Bersih per Hektare / bulan</span>
              <strong id="cfNetPerHa" class="text-sageDeep">Rp 0</strong>
            </div>
            <div class="py-2.5 flex items-center justify-between gap-2">
              <span class="text-sageMuted">Laba Bersih per Pokok / bulan</span>
              <strong id="cfNetPerTree" class="text-sageDeep">Rp 0</strong>
            </div>
          </div>

          <!-- Porsi Alokasi Kas Sehat -->
          <div class="pt-2 space-y-2">
            <div class="flex items-center justify-between text-[11px]">
              <span class="font-semibold text-sageDeep">Porsi Alokasi Kas Sehat (dari Omzet)</span>
              <span id="cfReserveTarget" class="text-[10px] text-sageMuted">Target dana darurat: Rp 0</span>
            </div>
            <div class="w-full h-3 rounded-full bg-cream border border-creamLine overflow-hidden flex">
              <div id="barAllocCost" class="dp-alloc-bar h-full bg-[#B66E59]" style="width: 45%" title="Biaya Perawatan & Panen"></div>
              <div id="barAllocReserve" class="dp-alloc-bar h-full bg-gold" style="width: 10%" title="Cadangan Perawatan & Replanting (15% Laba)"></div>
              <div id="barAllocExpand" class="dp-alloc-bar h-full bg-sageDeep" style="width: 45%" title="Sisa Kas Siap Ekspansi / Laba Pemilik (85% Laba)"></div>
            </div>
            <div class="grid grid-cols-3 gap-2 text-[10px] text-sageMuted">
              <div><span class="inline-block w-2 h-2 rounded-full bg-[#B66E59] mr-1"></span>Biaya: <strong id="allocCostPct" class="text-sageDeep">0%</strong></div>
              <div><span class="inline-block w-2 h-2 rounded-full bg-gold mr-1"></span>Cadangan: <strong id="allocResVal" class="text-sageDeep">Rp 0</strong></div>
              <div><span class="inline-block w-2 h-2 rounded-full bg-sageDeep mr-1"></span>Siap Ekspansi: <strong id="allocExpVal" class="text-sageDeep">Rp 0</strong></div>
            </div>
          </div>
        </div>

        <!-- Grafik Proyeksi Arus Kas 12 Bulan (Responsive SVG) -->
        <div class="lg:col-span-7 rounded-2xl bg-creamCard border border-creamLine p-5 space-y-3 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <span class="text-[10px] uppercase tracking-wider text-goldDeep font-semibold">Proyeksi 12 Bulan</span>
              <h3 class="font-serif text-2xl text-sageDeep">Grafik Arus Kas &amp; Akumulasi Dana Ekspansi</h3>
            </div>
            <div class="flex flex-wrap items-center gap-3 text-[11px] text-sageMuted">
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm bg-sageDeep"></span>Pendapatan</span>
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm bg-[#B66E59]"></span>Pengeluaran</span>
              <span class="inline-flex items-center gap-1.5"><span class="w-3 h-0.5 bg-gold"></span>Akumulasi Dana Ekspansi</span>
            </div>
          </div>
          <div id="cashflowSvgWrap" class="w-full overflow-x-auto"></div>
          <div id="cashflowChartNote" class="text-[11px] text-sageMuted">Arahkan kursor pada batang bulan untuk melihat rincian pendapatan, biaya, dan tabungan ekspansi.</div>
        </div>
      </div>

      <!-- E. MESIN SARAN EKSPANSI OTOMATIS (3 JALUR STRATEGIS) -->
      <div class="rounded-2xl bg-creamCard border border-creamLine p-5 sm:p-6 space-y-5 shadow-sm">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
          <div class="space-y-1">
            <span class="text-[10px] uppercase tracking-[0.2em] text-goldDeep font-semibold">Mesin Saran Ekspansi Berbasis Data</span>
            <h3 class="font-serif text-3xl text-sageDeep">Rekomendasi Pengembangan Kebun Anda</h3>
            <p class="text-xs text-sageMuted">Membandingkan 3 jalur ekspansi (Tanam Sisip, Peningkatan Perawatan, dan Penambahan Lahan Baru) berdasarkan kondisi aktual peta &amp; neraca kas.</p>
          </div>

          <!-- Compact Parameter Rencana Ekspansi Strip -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 text-xs tabular bg-cream p-3 rounded-2xl border border-creamLine">
            <div>
              <label for="expKasTersedia" class="block text-[10px] text-sageMuted mb-0.5">Dana Kas Tersedia (Rp)</label>
              <input id="expKasTersedia" type="number" min="0" step="5000000" value="0" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
            </div>
            <div>
              <label for="expBiayaSisip" class="block text-[10px] text-sageMuted mb-0.5">Biaya Sisip / Pokok (Rp)</label>
              <input id="expBiayaSisip" type="number" min="10000" step="5000" value="175000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
            </div>
            <div>
              <label for="expHargaLahan" class="block text-[10px] text-sageMuted mb-0.5">Harga Lahan Baru / Ha (Rp)</label>
              <input id="expHargaLahan" type="number" min="10000000" step="5000000" value="120000000" oninput="recalcCashflow(); saveWorkspace();" class="w-full px-2.5 py-1.5 rounded-lg bg-creamCard border border-creamLine font-bold text-sageDeep" />
            </div>
          </div>
        </div>

        <!-- Banner Rekomendasi Prioritas Utama (#1) -->
        <div id="expPriorityBanner" class="rounded-2xl bg-sageDeep text-cream p-5 border border-gold/50 space-y-2 shadow-md">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="px-3 py-0.5 rounded-full bg-gold text-sageDeep text-[10px] font-bold uppercase tracking-wider">Rekomendasi Prioritas Utama (#1)</span>
            <span id="expPriorityImpact" class="text-xs font-semibold text-goldLight tabular"></span>
          </div>
          <h4 id="expPriorityTitle" class="font-serif text-2xl sm:text-3xl text-cream">Menganalisis strategi terbaik...</h4>
          <p id="expPriorityDesc" class="text-xs sm:text-sm text-sageTint leading-relaxed"></p>
        </div>

        <!-- 3 Kartu Analisis Jalur Ekspansi (Diurutkan Berdasarkan Skor Prioritas) -->
        <div id="expCardsGrid" class="grid grid-cols-1 lg:grid-cols-3 gap-4"></div>
      </div>
    </section>

    <!-- =========================================================
         TAB 3: DAFTAR POHON TERVERIFIKASI & EKSPOR (#wsPanel-inv)
    ========================================================= -->
    <section id="wsPanel-inv" class="hidden max-w-[1600px] mx-auto px-4 sm:px-6 py-6 space-y-5">
      <div class="rounded-2xl bg-creamCard border border-creamLine p-5 flex flex-col md:flex-row md:items-center justify-between gap-4 shadow-sm">
        <div>
          <span class="text-[10px] uppercase tracking-[0.2em] text-goldDeep font-semibold">Inventarisasi Geospasial</span>
          <h2 class="font-serif text-3xl text-sageDeep">Daftar Pohon Terverifikasi &amp; Ekspor Data</h2>
          <p class="text-xs text-sageMuted">Klik ID pohon untuk terbang ke koordinat tajuk di Globe 3D. Status produktivitas hanya diisi berdasarkan verifikasi lapangan.</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 text-xs">
          <button type="button" onclick="exportPdfReport()" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold hover:bg-sageMid transition">Unduh PDF Lengkap</button>
          <button type="button" onclick="exportGeoJson()" class="px-3.5 py-2 rounded-full bg-cream border border-creamLine font-semibold hover:border-gold transition">GeoJSON</button>
          <button type="button" onclick="exportCsv()" class="px-3.5 py-2 rounded-full bg-cream border border-creamLine font-semibold hover:border-gold transition">CSV</button>
          <button type="button" onclick="exportYoloDataset()" class="px-3.5 py-2 rounded-full bg-cream border border-gold/60 text-goldDeep font-semibold hover:bg-gold/10 transition">Dataset YOLO</button>
        </div>
      </div>

      <!-- Block Breakdown Summary Cards -->
      <div id="invBlockCards" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 text-xs tabular"></div>

      <!-- Interactive Confirmed Tree Inventory Table -->
      <div class="rounded-2xl bg-creamCard border border-creamLine p-5 space-y-3 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="font-serif text-2xl text-sageDeep">Tabel Koordinat Pohon (WGS84)</h3>
          <div class="flex flex-wrap items-center gap-2 text-[11px]">
            <select id="invFilterBlock" onchange="renderInventoryTable()" class="px-3 py-1.5 rounded-full bg-cream border border-creamLine text-sageDeep">
              <option value="all">Semua Blok</option>
            </select>
            <select id="invFilterStatus" onchange="renderInventoryTable()" class="px-3 py-1.5 rounded-full bg-cream border border-creamLine text-sageDeep">
              <option value="all">Semua Status</option>
              <option value="unverified">Belum Diverifikasi</option>
              <option value="productive">Produktif</option>
              <option value="non_productive">Belum Produktif</option>
            </select>
          </div>
        </div>
        <div class="max-h-[460px] overflow-y-auto thin-scroll rounded-xl border border-creamLine bg-cream">
          <table class="w-full text-left text-[11px] tabular">
            <thead class="sticky top-0 bg-sageDeep text-cream text-[10px] uppercase tracking-wider">
              <tr>
                <th class="py-2.5 px-3">ID Pohon</th>
                <th class="py-2.5 px-3">Blok</th>
                <th class="py-2.5 px-3">Koordinat WGS84</th>
                <th class="py-2.5 px-3">Sumber / Conf.</th>
                <th class="py-2.5 px-3">Produktivitas</th>
                <th class="py-2.5 px-3 text-right">Aksi</th>
              </tr>
            </thead>
            <tbody id="inventoryBody" class="divide-y divide-creamLine"></tbody>
          </table>
        </div>
      </div>
    </section>
  </div>

  <!-- =========================================================
       MODAL 1: PENGATURAN LANJUTAN (DEEP LEARNING, CRS & EKSPOR)
  ========================================================= -->
  <div id="advancedModal" class="dp-modal-backdrop hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm" onclick="if(event.target===this) closeAdvancedModal()">
    <div class="dp-modal-panel w-full max-w-xl rounded-2xl bg-creamCard border border-creamLine p-6 space-y-4 text-xs text-sageDeep shadow-2xl max-h-[90vh] overflow-y-auto thin-scroll">
      <div class="flex items-center justify-between">
        <div>
          <div class="text-[10px] uppercase tracking-[0.18em] text-goldDeep font-semibold">Khusus Tim Teknis / GIS</div>
          <h3 class="font-serif text-2xl text-sageDeep">Pengaturan Lanjutan</h3>
        </div>
        <button type="button" onclick="closeAdvancedModal()" class="px-3 py-1 rounded-full border border-creamLine text-sageMuted hover:text-sageDeep">Tutup</button>
      </div>

      <div class="grid grid-cols-3 gap-1.5 bg-cream p-1 rounded-full border border-creamLine text-[11px] font-semibold">
        <button id="advTab-model" type="button" onclick="switchAdvancedTab('model')" class="py-1.5 rounded-full bg-sageDeep text-cream">Mesin AI &amp; Citra</button>
        <button id="advTab-eval" type="button" onclick="switchAdvancedTab('eval')" class="py-1.5 rounded-full text-sageMuted">Evaluasi Akurasi</button>
        <button id="advTab-export" type="button" onclick="switchAdvancedTab('export')" class="py-1.5 rounded-full text-sageMuted">Ekspor &amp; YOLO</button>
      </div>

      <!-- ADV TAB 1: CV ENGINE, CRS & GOOGLE MAPS OPTIONAL -->
      <div id="advBody-model" class="space-y-3">
        <div class="grid grid-cols-3 gap-1 bg-cream p-1 rounded-full border border-creamLine text-[11px]">
          <button id="cvBtn-dog" type="button" onclick="setCvEngine('dog')" class="py-1.5 rounded-full bg-sageDeep text-cream font-semibold">Kalibrasi CV (Bawaan)</button>
          <button id="cvBtn-onnx" type="button" onclick="setCvEngine('onnx')" class="py-1.5 rounded-full text-sageMuted">ONNX (.onnx)</button>
          <button id="cvBtn-api" type="button" onclick="setCvEngine('api')" class="py-1.5 rounded-full text-sageMuted">REST API</button>
        </div>

        <div id="cvPanel-dog" class="p-3 rounded-xl bg-cream border border-creamLine text-[11px] text-sageMuted leading-relaxed">
          <strong class="text-sageDeep">Kalibrasi Tajuk Sawit CV (Aktif):</strong> Menggunakan filter Multi-Skala <em>Difference-of-Gaussians (DoG)</em> terkalibrasi GSD, skor radiometrik vegetasi (ExG+VARI), verifikasi tekstur pelepah bintang 12-arah, dan NMS fisik 5,4 m. Bekerja langsung pada citra satelit Globe 3D maupun orthophoto drone.
        </div>

        <div id="cvPanel-onnx" class="hidden space-y-2">
          <label class="block py-2.5 px-3 rounded-xl bg-cream border border-gold text-sageDeep font-semibold text-center cursor-pointer hover:bg-gold/10">
            Pasang Bobot Model Sawit Terlatih (.onnx)
            <input id="onnxFileInput" type="file" accept=".onnx" class="hidden" onchange="handleOnnxUpload(event)" />
          </label>
          <div id="onnxMetaBox" class="p-2.5 rounded-xl bg-cream border border-creamLine text-[11px] text-sageMuted">
            Belum ada file model <code>.onnx</code> dimuat (mendukung YOLO/RT-DETR 640&times;640).
          </div>
        </div>

        <div id="cvPanel-api" class="hidden space-y-2">
          <input id="restApiUrlInput" type="url" placeholder="https://api-anda.com/v1/detect-palm" class="w-full px-3 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep" />
          <div class="grid grid-cols-2 gap-2">
            <input id="restApiTokenInput" type="password" placeholder="Bearer Token (opsional)" class="px-3 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep" />
            <select id="restApiFormatSelect" class="px-2.5 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep">
              <option value="json">JSON (Base64)</option>
              <option value="multipart">Multipart Form</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2 tabular">
          <div>
            <label class="block text-[10px] text-sageMuted mb-1">Min. Confidence (ONNX / API)</label>
            <input id="aiConfInput" type="number" min="0.05" max="0.95" step="0.05" value="0.35" class="w-full px-2.5 py-1.5 rounded-xl bg-cream border border-creamLine text-sageDeep" />
          </div>
          <div>
            <label class="block text-[10px] text-sageMuted mb-1">NMS IoU Threshold</label>
            <input id="aiIouInput" type="number" min="0.1" max="0.9" step="0.05" value="0.45" class="w-full px-2.5 py-1.5 rounded-xl bg-cream border border-creamLine text-sageDeep" />
          </div>
        </div>

        <div class="pt-2 border-t border-creamLine space-y-2">
          <div class="font-semibold text-sageDeep text-[11px]">Georeferencing Orthophoto &amp; Proyeksi (CRS)</div>
          <div class="grid grid-cols-2 gap-2">
            <label class="py-2 px-3 rounded-xl bg-cream border border-creamLine text-sageDeep font-medium text-center cursor-pointer hover:border-gold">
              Unggah World File (.pgw/.jgw)
              <input id="worldFileInput" type="file" accept=".pgw,.jgw,.tfw,.wld,.txt" class="hidden" onchange="handleWorldFileUpload(event)" />
            </label>
            <button type="button" onclick="beginTwoPointCalibration()" class="py-2 px-3 rounded-xl bg-sageDeep text-cream font-semibold hover:bg-sageMid">
              Kalibrasi 2-Titik di Globe
            </button>
          </div>
          <select id="crsSelect" onchange="reapplyWorldCrs()" class="w-full px-3 py-1.5 rounded-xl bg-cream border border-creamLine text-sageDeep">
            <option value="EPSG:4326">WGS84 Geografis (EPSG:4326)</option>
            <option value="EPSG:3857">Web Mercator (EPSG:3857)</option>
            <option value="EPSG:32646">UTM 46N (Aceh Barat)</option>
            <option value="EPSG:32647">UTM 47N (Sumut, Riau Utara)</option>
            <option value="EPSG:32747">UTM 47S (Sumbar, Riau Selatan)</option>
            <option value="EPSG:32648">UTM 48N (Kepri, Riau Timur)</option>
            <option value="EPSG:32748">UTM 48S (Jambi, Sumsel, Lampung)</option>
            <option value="EPSG:32649">UTM 49N (Kalbar Utara)</option>
            <option value="EPSG:32749">UTM 49S (Kalbar, Kalteng)</option>
            <option value="EPSG:32650">UTM 50N (Kaltim, Kaltara)</option>
            <option value="EPSG:32750">UTM 50S (Kalsel, Kaltim Selatan)</option>
            <option value="EPSG:32651">UTM 51N (Sulut, Gorontalo)</option>
            <option value="EPSG:32751">UTM 51S (Sulsel, Sulbar, Sulteng)</option>
            <option value="EPSG:32752">UTM 52S (Sultra, Maluku)</option>
            <option value="EPSG:32753">UTM 53S (Papua Barat)</option>
            <option value="EPSG:32754">UTM 54S (Papua)</option>
          </select>
        </div>

        <details class="p-3 rounded-xl bg-cream border border-creamLine space-y-2">
          <summary class="cursor-pointer font-semibold text-sageDeep text-[11px]">Opsional: Google Maps Platform 2D Satellite API</summary>
          <div class="pt-2 space-y-1.5">
            <div class="text-[10px] text-sageMuted">Google Maps Platform bersifat opsional. Globe 3D bawaan Esri sudah aktif penuh tanpa API Key.</div>
            <div class="flex gap-1.5">
              <input id="googleApiKeyInput" type="password" placeholder="AIzaSy... (Opsional)" class="flex-1 px-3 py-1.5 rounded-lg bg-creamCard border border-creamLine text-sageDeep" />
              <button type="button" onclick="activateGoogleBasemap()" class="px-3 py-1.5 rounded-lg bg-sageDeep text-cream font-semibold">Aktifkan</button>
            </div>
          </div>
        </details>
      </div>

      <!-- ADV TAB 2: EVALUASI AKURASI GROUND TRUTH -->
      <div id="advBody-eval" class="hidden space-y-3">
        <p class="text-[11px] text-sageMuted leading-relaxed">Unggah titik referensi lapangan berlabel (GeoJSON Point atau CSV Lat/Lng) untuk menghitung Precision, Recall, dan F1-Score nyata terhadap hasil deteksi.</p>
        <div class="flex items-center gap-2">
          <div class="flex-1">
            <label class="block text-[10px] text-sageMuted mb-1">Radius Pencocokan (meter)</label>
            <input id="evalRadiusInput" type="number" min="1" max="15" step="0.5" value="3.5" class="w-full px-3 py-1.5 rounded-xl bg-cream border border-creamLine text-sageDeep" />
          </div>
          <label class="mt-4 px-4 py-2 rounded-full bg-sageDeep text-cream text-[11px] font-semibold cursor-pointer hover:bg-sageMid">
            Unggah Ground Truth
            <input type="file" accept=".geojson,.json,.csv" class="hidden" onchange="handleGroundTruthEval(event)" />
          </label>
        </div>
        <div class="grid grid-cols-3 gap-2 text-center tabular text-xs">
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">TP<br><strong id="evTp" class="text-base">—</strong></div>
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">FP<br><strong id="evFp" class="text-base">—</strong></div>
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">FN<br><strong id="evFn" class="text-base">—</strong></div>
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">Precision<br><strong id="evPrec" class="text-base">—</strong></div>
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">Recall<br><strong id="evRec" class="text-base">—</strong></div>
          <div class="p-2.5 rounded-xl bg-cream border border-creamLine">F1-Score<br><strong id="evF1" class="text-base text-sageMid">—</strong></div>
        </div>
      </div>

      <!-- ADV TAB 3: EKSPOR DATA SPASIAL & PELATIHAN YOLO -->
      <div id="advBody-export" class="hidden space-y-3">
        <p class="text-[11px] text-sageMuted">Ekspor batas blok dan titik pohon terkonfirmasi ke format standar GIS atau format anotasi YOLO untuk melatih bobot model <code>.onnx</code> khusus kebun Anda.</p>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <button type="button" onclick="exportGeoJson()" class="py-2.5 rounded-xl bg-cream border border-creamLine font-semibold hover:border-gold">Ekspor GeoJSON</button>
          <button type="button" onclick="exportCsv()" class="py-2.5 rounded-xl bg-cream border border-creamLine font-semibold hover:border-gold">Ekspor CSV</button>
          <button type="button" onclick="exportYoloDataset()" class="py-2.5 rounded-xl bg-sageDeep text-cream font-semibold hover:bg-sageMid">Dataset YOLO</button>
        </div>
      </div>

      <!-- ADV TAB 4: RINGKASAN KONFIGURASI TERKUNCI (READ-ONLY) -->
      <div id="advBody-audit" class="hidden space-y-3 text-[11px]">
        <div class="p-3.5 rounded-xl bg-cream border border-creamLine space-y-1.5 text-sageMuted">
          <div class="font-semibold text-sageDeep">Status Konfigurasi Terkunci (Read-Only)</div>
          <div>&bull; <strong>Sistem GIS:</strong> WGS84 (EPSG:4326) + proj4js UTM Indonesia (46N–54N / 46S–54S)</div>
          <div>&bull; <strong>Globe 3D:</strong> MapLibre GL JS v5.1.0 (Proyeksi Globe + Turf.js Geodesik)</div>
          <div>&bull; <strong>Acuan Regulasi:</strong> 9,0 m &times; 9,0 m (143 pokok/Ha) — tanpa penjarakan manual</div>
          <div>&bull; <strong>Mesin CV:</strong> Multi-Skala DoG + Star-Canopy + Metric NMS 5,4 m (opsional ONNX / REST API)</div>
          <div>&bull; <strong>Aset Visual:</strong> 7 Fotografi Golden Hour Permanen (Read-Only)</div>
        </div>
        <div class="flex justify-end">
          <button type="button" onclick="closeAdvancedModal(); openResetModal();" class="px-4 py-2 rounded-full border border-rose-300 text-rose-700 font-semibold hover:bg-rose-50">
            Reset Data Kebun
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[70] px-4 py-2.5 rounded-full bg-sageDeep text-cream border border-gold/50 text-xs font-semibold shadow-xl opacity-0 pointer-events-none transition-opacity duration-200"></div>

  <script>
    // =========================================================
    //  0. CONFIGURATION PRESERVATION SNAPSHOT & PERMANENT ASSET LOCK
    //     (Read-only audit record — all GIS, AI, MapLibre & Neraca Kas
    //      calibrations preserved intact without reset)
    // =========================================================
    const DIGIPALM_CONFIG_BACKUP = Object.freeze({
      version: '7.1.0-visual-lock',
      storageKey: 'digipalm_globe3d_v7',
      gis: Object.freeze({
        crsDefault: 'EPSG:4326',
        webMercator: 'EPSG:3857',
        indonesiaUtmZones: 'EPSG:32646-32654 / EPSG:32746-32754 (proj4js)',
        geodesicEngine: 'Turf.js v6.5.0',
        regulatoryCapPerHa: 143,
        regulatorySpacingM: '9.0 x 9.0'
      }),
      mapEngine: Object.freeze({
        library: 'MapLibre GL JS v5.1.0',
        projection: 'globe',
        basemaps: ['hybrid', 'satellite', 'sentinel', 'osm', 'google-optional'],
        cleanFirstLoad: true
      }),
      aiVision: Object.freeze({
        defaultEngine: 'Multi-Scale Separable DoG + Radial Frond Star-Canopy + Physical Metric NMS (5.4m)',
        optionalEngines: ['ONNX Runtime Web (.onnx)', 'REST Inference API'],
        stagingRequired: true
      }),
      economics: Object.freeze({
        module: 'Neraca Kas + BEP + R/C Ratio + 12-Month Cash Flow + 3-Path Expansion Advisor',
        reserveShare: 0.15,
        expandShare: 0.85,
        emergencyMultiplier: 3,
        safeInstallmentCap: 0.35
      })
    });

    const DIGIPALM_PERMANENT_ASSETS = Object.freeze({
      version: '2.1.0-gh-pages-locked',
      readOnly: true,
      assetDirectory: './assets/',
      items: Object.freeze({
        'hero-plantation': './assets/hero-palm.webp',
        'about-avenue': './assets/plantation.webp',
        'features-fronds': './assets/palm-detail.webp',
        'mapping-aerial': './assets/aerial-estate.webp',
        'ai-nadir-crowns': './assets/ai-detection.webp',
        'analytics-harvest-tph': './assets/golden-hour.webp',
        'footer-horizon': './assets/mapping-background.webp'
      })
    });

    // =========================================================
    //  1. CONSTANTS, STATE & PROJ4 INDONESIA CRS
    // =========================================================
    const STORAGE_KEY = DIGIPALM_CONFIG_BACKUP.storageKey;
    const REG_CAP_PER_HA = DIGIPALM_CONFIG_BACKUP.gis.regulatoryCapPerHa;
    const BASEMAPS = {
      hybrid: { label: 'Satelit 3D Hybrid', maxNativeZoom: 18 },
      satellite: { label: 'Satelit Murni', maxNativeZoom: 18 },
      sentinel: { label: 'Sentinel-2 Cloudless', maxNativeZoom: 14 },
      osm: { label: 'Peta Standar (OSM)', maxNativeZoom: 19 },
      google: { label: 'Google Satelit', maxNativeZoom: 20 }
    };

    let currentMainView = 'landing';
    let map = null;
    let mapLoaded = false;
    let mapResizeObserver = null;
    let activeBasemapKey = 'hybrid';
    let orbitAnimId = null;
    let activePopup = null;
    let reviewDraggableMarker = null;
    let googleApiKey = '';

    // Clean First-Load State (ZERO Demo, ZERO Preloaded Markers/Polygons)
    let blocks = [{ id: 1, code: 'Blok 01', polygon: [], trees: [] }];
    let activeBlockId = 1;
    let currentTool = 'explore'; // explore | polygon | tree | ruler | calib
    let drawVertices = [];
    let rulerPoints = [];

    // System B — Imagery & Calibrated Computer Vision State
    let acquiredRaster = null; // { canvas, width, height, crs, boundsWGS84, gsdM, source, date, quality, isAutoSatellite }
    let pendingWorldParams = null;
    let pendingCalibCanvas = null;
    let pendingCalibName = '';
    let calibClicks = [];
    let cvEngine = 'dog'; // dog (default calibrated) | onnx | api
    let onnxSession = null;
    let onnxMeta = null;
    let aiStaging = [];
    let reviewMode = false;
    let reviewIndex = 0;

    // Neraca Kas & Ekspansi State
    let currentWorkspaceTab = 'map'; // map | cash | inv
    let seasonMode = 'stable'; // stable | seasonal
    let lastCashAnalysis = null;

    function fmtRp(n) {
      const val = Math.round(Number(n) || 0);
      return (val < 0 ? '-Rp ' : 'Rp ') + Math.abs(val).toLocaleString('id-ID');
    }

    function fmtRpCompact(n) {
      const v = Math.abs(Number(n) || 0);
      const sign = n < 0 ? '-' : '';
      if (v >= 1e9) return `${sign}Rp ${fmtNum(v / 1e9, 2)} M`;
      if (v >= 1e6) return `${sign}Rp ${fmtNum(v / 1e6, 1)} Jt`;
      if (v >= 1e3) return `${sign}Rp ${Math.round(v / 1e3)} Rb`;
      return `${sign}Rp ${Math.round(v)}`;
    }

    function switchWorkspaceTab(tab) {
      currentWorkspaceTab = tab;
      ['map', 'cash', 'inv'].forEach(k => {
        const panel = document.getElementById('wsPanel-' + k);
        if (panel) {
          panel.classList.toggle('hidden', k !== tab);
          if (k === tab) {
            panel.classList.remove('tab-panel-enter');
            void panel.offsetWidth;
            panel.classList.add('tab-panel-enter');
          }
        }
        const btn = document.getElementById('wsTab-' + k);
        if (btn) {
          btn.className = k === tab
            ? 'px-4 py-1.5 rounded-xl bg-sageDeep text-cream transition shadow-sm'
            : 'px-4 py-1.5 rounded-xl text-sageMuted hover:text-sageDeep transition';
        }
      });
      if (tab === 'map') {
        requestAnimationFrame(() => {
          ensureMapReady();
          if (map) map.resize();
        });
      } else if (tab === 'cash') {
        recalcCashflow(true);
      } else if (tab === 'inv') {
        renderInventoryTable();
      }
    }

    function initProj4Indonesia() {
      if (typeof proj4 === 'undefined') return;
      for (let z = 46; z <= 54; z++) {
        proj4.defs(`EPSG:${32600 + z}`, `+proj=utm +zone=${z} +datum=WGS84 +units=m +no_defs`);
        proj4.defs(`EPSG:${32700 + z}`, `+proj=utm +zone=${z} +south +datum=WGS84 +units=m +no_defs`);
      }
    }

    function reprojectToWGS84(x, y, crs) {
      if (!crs || crs === 'EPSG:4326') return [x, y];
      if (crs === 'EPSG:3857') {
        const lng = (x / 20037508.34) * 180;
        let lat = (y / 20037508.34) * 180;
        lat = (180 / Math.PI) * (2 * Math.atan(Math.exp((lat * Math.PI) / 180)) - Math.PI / 2);
        return [lng, lat];
      }
      if (typeof proj4 !== 'undefined' && proj4.defs(crs)) {
        return proj4(crs, 'EPSG:4326', [x, y]);
      }
      return [x, y];
    }

    // =========================================================
    //  2. UI HELPERS, MOTION SYSTEM, NAVIGATION & MODALS
    // =========================================================
    const prefersReducedMotion = () => window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    function setButtonLoading(btnEl, isLoading, loadingLabel) {
      if (!btnEl) return;
      if (isLoading) {
        if (!btnEl.dataset.origHtml) btnEl.dataset.origHtml = btnEl.innerHTML;
        btnEl.disabled = true;
        btnEl.classList.add('is-loading');
        if (loadingLabel) btnEl.textContent = loadingLabel;
      } else {
        btnEl.disabled = false;
        btnEl.classList.remove('is-loading');
        if (btnEl.dataset.origHtml) {
          btnEl.innerHTML = btnEl.dataset.origHtml;
          delete btnEl.dataset.origHtml;
        }
      }
    }

    function animateNumericText(el, targetValue, formatter, duration = 300) {
      if (!el) return;
      const numTarget = Number(targetValue) || 0;
      if (prefersReducedMotion()) {
        el.textContent = formatter(numTarget);
        el.dataset.lastVal = String(numTarget);
        return;
      }
      const startVal = el.dataset.lastVal !== undefined ? Number(el.dataset.lastVal) : 0;
      el.dataset.lastVal = String(numTarget);
      if (Math.abs(numTarget - startVal) < 0.0001) {
        el.textContent = formatter(numTarget);
        return;
      }
      const t0 = performance.now();
      function step(now) {
        const p = Math.min(1, (now - t0) / duration);
        const eased = 1 - Math.pow(1 - p, 3);
        el.textContent = formatter(startVal + (numTarget - startVal) * eased);
        if (p < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
    }

    function initPermanentAssetsAndImageFade() {
      const imgs = document.querySelectorAll('img[data-asset-id]');
      imgs.forEach(img => {
        const key = img.getAttribute('data-asset-id');
        const lockedSrc = DIGIPALM_PERMANENT_ASSETS.items[key];
        if (lockedSrc && img.getAttribute('src') !== lockedSrc) {
          img.setAttribute('src', lockedSrc);
        }
        const revealImg = () => img.classList.add('is-loaded');
        if (img.id === 'photo-hero' || prefersReducedMotion() || (img.complete && img.naturalWidth > 0)) {
          revealImg();
        } else {
          img.addEventListener('load', revealImg, { once: true });
          img.addEventListener('error', revealImg, { once: true });
        }
      });
    }

    function toggleMobileDrawer(forceState) {
      const drawer = document.getElementById('mobileNavDrawer');
      if (!drawer) return;
      const open = typeof forceState === 'boolean' ? forceState : !drawer.classList.contains('is-open');
      drawer.classList.toggle('is-open', open);
    }

    function openModalAnimated(id) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.remove('hidden');
      requestAnimationFrame(() => el.classList.add('is-open'));
    }

    function closeModalAnimated(id) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.remove('is-open');
      setTimeout(() => { if (!el.classList.contains('is-open')) el.classList.add('hidden'); }, 220);
    }

    let toastTimer = null;
    function toast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.style.opacity = '1';
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => { el.style.opacity = '0'; }, 3100);
    }

    function fmtNum(n, dec = 2) {
      return Number(n || 0).toLocaleString('id-ID', { minimumFractionDigits: dec, maximumFractionDigits: dec });
    }

    function initScrollReveal() {
      const els = document.querySelectorAll('.reveal');
      if (!('IntersectionObserver' in window) || prefersReducedMotion()) {
        els.forEach(el => el.classList.add('is-visible'));
        return;
      }
      const io = new IntersectionObserver(entries => {
        entries.forEach(en => {
          if (en.isIntersecting) {
            en.target.classList.add('is-visible');
            io.unobserve(en.target);
          }
        });
      }, { threshold: 0.08, rootMargin: '0px 0px -24px 0px' });
      els.forEach(el => io.observe(el));
    }

    function toggleMainView() {
      switchMainView(currentMainView === 'landing' ? 'dashboard' : 'landing');
    }

    function switchMainView(target) {
      if (target === currentMainView) {
        if (target === 'dashboard') ensureMapReady();
        return;
      }
      const landing = document.getElementById('landingView');
      const dash = document.getElementById('dashboardView');
      const navBtn = document.getElementById('navSwitchBtn');
      currentMainView = target;

      if (target === 'dashboard') {
        landing.className = 'view-panel view-hidden';
        dash.className = 'view-panel view-active bg-cream text-sageDeep min-h-[calc(100vh-4rem)]';
        navBtn.textContent = 'Kembali ke Profil';
        window.scrollTo({ top: 0, behavior: 'smooth' });
        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            ensureMapReady();
            setTimeout(() => { if (map) map.resize(); }, 350);
          });
        });
      } else {
        stopGlobeOrbit();
        dash.className = 'view-panel view-hidden';
        landing.className = 'view-panel view-active';
        navBtn.textContent = 'Buka Ruang Pemetaan 3D';
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
    }

    function navigateLandingSection(ev, id) {
      if (ev) ev.preventDefault();
      const scrollFn = () => {
        const el = document.getElementById(id);
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      };
      if (currentMainView === 'landing') scrollFn();
      else {
        switchMainView('landing');
        setTimeout(scrollFn, 120);
      }
    }

    function openAdvancedModal(tab = 'model') {
      document.getElementById('googleApiKeyInput').value = googleApiKey;
      switchAdvancedTab(tab);
      openModalAnimated('advancedModal');
    }
    function closeAdvancedModal() { closeModalAnimated('advancedModal'); }
    function switchAdvancedTab(tab) {
      ['model', 'eval', 'export', 'audit'].forEach(k => {
        document.getElementById('advBody-' + k).classList.toggle('hidden', k !== tab);
        document.getElementById('advTab-' + k).className = k === tab
          ? 'py-1.5 rounded-full bg-sageDeep text-cream'
          : 'py-1.5 rounded-full text-sageMuted';
      });
    }

    // =========================================================
    //  3. MAPLIBRE GL JS v5.1.0 3D GLOBE ENGINE (ZERO MARKERS)
    // =========================================================
    function emptyFC() { return { type: 'FeatureCollection', features: [] }; }

    function ensureMapReady() {
      if (map) {
        map.resize();
        return;
      }
      const el = document.getElementById('globe');
      if (!el || el.offsetHeight === 0) return;

      map = new maplibregl.Map({
        container: 'globe',
        center: [113.9213, -0.7893], // Clean Indonesia 3D Globe view
        zoom: 4.5,
        pitch: 18,
        bearing: 0,
        maxPitch: 85,
        maxZoom: 21,
        preserveDrawingBuffer: true,
        style: {
          version: 8,
          projection: { type: 'globe' },
          sky: {
            'sky-color': '#0b1936',
            'horizon-color': '#1e40af',
            'fog-color': '#0a162e',
            'atmosphere-blend': ['interpolate', ['linear'], ['zoom'], 0, 1, 5, 1, 7, 0]
          },
          sources: {
            satellite: {
              type: 'raster',
              tiles: ['https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}'],
              tileSize: 256,
              maxzoom: 18,
              attribution: 'Citra Satelit &copy; Esri, Maxar, Earthstar Geographics'
            },
            labels: {
              type: 'raster',
              tiles: ['https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/{z}/{y}/{x}'],
              tileSize: 256,
              maxzoom: 18
            },
            sentinel: {
              type: 'raster',
              tiles: ['https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless-2021_3857/default/g/{z}/{y}/{x}.jpg'],
              tileSize: 256,
              maxzoom: 14,
              attribution: 'Sentinel-2 Cloudless &copy; EOX'
            },
            osm: {
              type: 'raster',
              tiles: ['https://tile.openstreetmap.org/{z}/{x}/{y}.png'],
              tileSize: 256,
              maxzoom: 19,
              attribution: '&copy; OpenStreetMap'
            }
          },
          layers: [
            { id: 'satellite-layer', type: 'raster', source: 'satellite', layout: { visibility: 'visible' } },
            { id: 'sentinel-layer', type: 'raster', source: 'sentinel', layout: { visibility: 'none' } },
            { id: 'osm-layer', type: 'raster', source: 'osm', layout: { visibility: 'none' } },
            { id: 'labels-layer', type: 'raster', source: 'labels', layout: { visibility: 'visible' } }
          ]
        }
      });

      map.addControl(new maplibregl.NavigationControl({ visualizePitch: true }), 'bottom-left');
      map.addControl(new maplibregl.ScaleControl({ unit: 'metric' }), 'bottom-right');

      map.on('style.load', () => {
        map.setProjection({ type: 'globe' });
        setupVectorLayers();
        mapLoaded = true;
        renderMapVectors();
        if (acquiredRaster && !acquiredRaster.isAutoSatellite) mountOrthoOverlay();
        updateTelemetryHud();
      });

      map.on('click', onMapClick);
      map.on('dblclick', e => {
        if (currentTool === 'polygon' && drawVertices.length >= 3) {
          e.preventDefault();
          finishPolygon();
        }
      });
      map.on('mousemove', e => {
        document.getElementById('hudCursor').textContent = `${e.lngLat.lat.toFixed(6)}, ${e.lngLat.lng.toFixed(6)}`;
      });
      map.on('move', updateTelemetryHud);
      map.on('zoom', updateTelemetryHud);
      map.on('pitch', updateTelemetryHud);

      if ('ResizeObserver' in window) {
        mapResizeObserver = new ResizeObserver(() => {
          if (map) map.resize();
        });
        mapResizeObserver.observe(el);
      }
    }

    function setupVectorLayers() {
      // Blocks Polygons
      map.addSource('blocks-src', { type: 'geojson', data: emptyFC() });
      map.addLayer({
        id: 'blocks-fill',
        type: 'fill',
        source: 'blocks-src',
        paint: {
          'fill-color': ['case', ['get', 'active'], '#C5A56A', '#8EB69B'],
          'fill-opacity': ['case', ['get', 'active'], 0.16, 0.08]
        }
      });
      map.addLayer({
        id: 'blocks-line',
        type: 'line',
        source: 'blocks-src',
        paint: {
          'line-color': ['case', ['get', 'active'], '#DFC797', '#8EB69B'],
          'line-width': ['case', ['get', 'active'], 2.6, 1.6]
        }
      });

      // Drawing Preview
      map.addSource('draw-src', { type: 'geojson', data: emptyFC() });
      map.addLayer({
        id: 'draw-fill',
        type: 'fill',
        source: 'draw-src',
        filter: ['==', '$type', 'Polygon'],
        paint: { 'fill-color': '#C5A56A', 'fill-opacity': 0.18 }
      });
      map.addLayer({
        id: 'draw-line',
        type: 'line',
        source: 'draw-src',
        paint: { 'line-color': '#DFC797', 'line-width': 2.2, 'line-dasharray': [3, 2] }
      });
      map.addLayer({
        id: 'draw-pts',
        type: 'circle',
        source: 'draw-src',
        filter: ['==', '$type', 'Point'],
        paint: { 'circle-radius': 4.5, 'circle-color': '#DFC797', 'circle-stroke-color': '#1A2F24', 'circle-stroke-width': 1.5 }
      });

      // Geodesic Ruler
      map.addSource('ruler-src', { type: 'geojson', data: emptyFC() });
      map.addLayer({
        id: 'ruler-line',
        type: 'line',
        source: 'ruler-src',
        filter: ['==', '$type', 'LineString'],
        paint: { 'line-color': '#38bdf8', 'line-width': 2.6, 'line-dasharray': [3, 2] }
      });
      map.addLayer({
        id: 'ruler-pts',
        type: 'circle',
        source: 'ruler-src',
        filter: ['==', '$type', 'Point'],
        paint: { 'circle-radius': 4.5, 'circle-color': '#38bdf8', 'circle-stroke-color': '#0b1936', 'circle-stroke-width': 1.5 }
      });

      // Confirmed Trees
      map.addSource('trees-src', { type: 'geojson', data: emptyFC() });
      map.addLayer({
        id: 'trees-circle',
        type: 'circle',
        source: 'trees-src',
        paint: {
          'circle-radius': ['interpolate', ['linear'], ['zoom'], 14, 3, 18, 5.2, 20, 7],
          'circle-color': [
            'match', ['get', 'productivity'],
            'productive', '#22c55e',
            'non_productive', '#f59e0b',
            '#DFC797'
          ],
          'circle-stroke-color': '#0E1B14',
          'circle-stroke-width': 1.2
        }
      });

      // AI Staging Candidates
      map.addSource('staging-src', { type: 'geojson', data: emptyFC() });
      map.addLayer({
        id: 'staging-circle',
        type: 'circle',
        source: 'staging-src',
        paint: {
          'circle-radius': ['interpolate', ['linear'], ['zoom'], 14, 3.5, 18, 5.8, 20, 7.5],
          'circle-color': ['case', ['<', ['get', 'confidence'], 0.7], '#f59e0b', '#34d399'],
          'circle-stroke-color': '#DFC797',
          'circle-stroke-width': 1.8,
          'circle-opacity': 0.92
        }
      });

      // Interactive Clicks in Explore Mode
      map.on('click', 'trees-circle', e => {
        if (currentTool !== 'explore' || !e.features?.length) return;
        e.originalEvent._handledLayer = true;
        const f = e.features[0];
        const p = f.properties;
        const [lng, lat] = f.geometry.coordinates;
        if (activePopup) activePopup.remove();
        activePopup = new maplibregl.Popup({ offset: 14 })
          .setLngLat([lng, lat])
          .setHTML(`<div class="text-xs space-y-1.5 min-w-[185px]">
            <div class="font-bold text-[#DFC797]">${p.id} (${p.blockCode})</div>
            <div class="text-[10px] text-[#E2E8E1] tabular">${lat.toFixed(6)}, ${lng.toFixed(6)}</div>
            <div class="text-[10px] text-[#E2E8E1]">Sumber: ${p.source}${p.confidence ? ` (${Math.round(p.confidence * 100)}%)` : ''}</div>
            <select onchange="updateTreeProductivity(${p.blockId},'${p.id}', this.value)" class="w-full px-2 py-1 rounded bg-[#1A2F24] border border-[#F7F5EF]/25 text-[11px] text-[#F7F5EF]">
              <option value="unverified" ${p.productivity === 'unverified' ? 'selected' : ''}>Belum Diverifikasi</option>
              <option value="productive" ${p.productivity === 'productive' ? 'selected' : ''}>Produktif (Terverifikasi)</option>
              <option value="non_productive" ${p.productivity === 'non_productive' ? 'selected' : ''}>Belum Produktif</option>
            </select>
            <button type="button" onclick="deleteConfirmedTree(${p.blockId},'${p.id}')" class="w-full py-1 rounded bg-rose-500/25 border border-rose-400/40 text-rose-200 text-[10px] font-semibold">Hapus Titik</button>
          </div>`)
          .addTo(map);
      });

      map.on('click', 'staging-circle', e => {
        if (currentTool !== 'explore' || !e.features?.length) return;
        e.originalEvent._handledLayer = true;
        const f = e.features[0];
        const p = f.properties;
        const [lng, lat] = f.geometry.coordinates;
        if (activePopup) activePopup.remove();
        activePopup = new maplibregl.Popup({ offset: 14 })
          .setLngLat([lng, lat])
          .setHTML(`<div class="text-xs space-y-1.5 min-w-[180px]">
            <div class="font-bold text-[#DFC797]">${p.id} (${p.blockCode})</div>
            <div>Keyakinan AI: <strong>${Math.round(p.confidence * 100)}%</strong></div>
            <div class="text-[10px] text-[#E2E8E1] tabular">${lat.toFixed(6)}, ${lng.toFixed(6)}</div>
            <div class="flex gap-1.5 pt-1">
              <button type="button" onclick="focusReviewAt(${p.idx})" class="flex-1 py-1 rounded bg-[#C5A56A]/25 border border-[#C5A56A]/60 text-[#DFC797] text-[10px] font-semibold">Geser Posisi</button>
              <button type="button" onclick="deleteStagingItem('${p.id}')" class="flex-1 py-1 rounded bg-rose-500/30 text-rose-200 text-[10px] font-semibold">Hapus</button>
            </div>
          </div>`)
          .addTo(map);
      });

      map.on('click', 'blocks-fill', e => {
        if (currentTool !== 'explore' || e.originalEvent._handledLayer || !e.features?.length) return;
        selectBlock(Number(e.features[0].properties.blockId));
      });
    }

    function startGlobeOrbit() {
      if (!map) return;
      stopGlobeOrbit();
      function rotate() {
        if (map.getZoom() < 5.5) {
          const c = map.getCenter();
          map.setCenter([c.lng + 0.18, c.lat]);
        } else {
          map.setBearing((map.getBearing() + 0.35) % 360);
        }
        orbitAnimId = requestAnimationFrame(rotate);
      }
      orbitAnimId = requestAnimationFrame(rotate);
      toast('Orbit 3D aktif.');
    }

    function stopGlobeOrbit() {
      if (orbitAnimId) cancelAnimationFrame(orbitAnimId);
      orbitAnimId = null;
    }

    function toggle3D2D() {
      if (!map) return;
      const is3D = map.getPitch() > 10;
      map.easeTo({ pitch: is3D ? 0 : 45, bearing: is3D ? 0 : map.getBearing(), duration: 650 });
    }

    function switchBasemap(key) {
      if (!map || !mapLoaded) return;
      activeBasemapKey = key;
      const vis = (id, show) => { if (map.getLayer(id)) map.setLayoutProperty(id, 'visibility', show ? 'visible' : 'none'); };
      vis('satellite-layer', key === 'hybrid' || key === 'satellite');
      vis('labels-layer', key === 'hybrid');
      vis('sentinel-layer', key === 'sentinel');
      vis('osm-layer', key === 'osm');
      vis('google-layer', key === 'google');
      updateTelemetryHud();
      toast(`Layer citra: ${BASEMAPS[key]?.label || key}`);
    }

    async function activateGoogleBasemap() {
      const key = document.getElementById('googleApiKeyInput').value.trim();
      if (!key) { toast('Masukkan Google Maps Platform API Key.'); return; }
      try {
        const res = await fetch(`https://tile.googleapis.com/v1/createSession?key=${encodeURIComponent(key)}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ mapType: 'satellite', language: 'id-ID', region: 'ID' })
        });
        if (!res.ok) throw new Error('API Key ditolak atau Map Tiles API belum aktif.');
        const data = await res.json();
        if (!data.session) throw new Error('Session token tidak diterima.');
        googleApiKey = key;
        if (map.getLayer('google-layer')) map.removeLayer('google-layer');
        if (map.getSource('google')) map.removeSource('google');
        map.addSource('google', {
          type: 'raster',
          tiles: [`https://tile.googleapis.com/v1/2dtiles/{z}/{x}/{y}?session=${data.session}&key=${encodeURIComponent(key)}`],
          tileSize: 256,
          maxzoom: 20,
          attribution: '&copy; Google Maps Platform'
        });
        map.addLayer({ id: 'google-layer', type: 'raster', source: 'google' }, 'blocks-fill');
        switchBasemap('google');
        closeAdvancedModal();
      } catch (err) {
        toast(`Gagal Google Tiles: ${err.message}`);
      }
    }

    function updateTelemetryHud() {
      if (!map) return;
      const z = map.getZoom();
      const c = map.getCenter();
      const pitch = Math.round(map.getPitch());
      const cfg = BASEMAPS[activeBasemapKey] || BASEMAPS.hybrid;
      const gsd = (156543.03392 * Math.cos((c.lat * Math.PI) / 180)) / Math.pow(2, z);
      const eyeAlt = Math.max(80, gsd * 900);

      document.getElementById('hudProvider').textContent = cfg.label;
      document.getElementById('hudZoom').textContent = `${fmtNum(z, 1)} / ${cfg.maxNativeZoom}`;
      document.getElementById('hudPitch').textContent = `${pitch}°`;
      document.getElementById('hudAlt').textContent = eyeAlt >= 1000 ? `${fmtNum(eyeAlt / 1000, 2)} km` : `${Math.round(eyeAlt)} m`;
      document.getElementById('hudGsd').textContent = gsd < 1 ? `${fmtNum(gsd, 2)} m/px` : `${fmtNum(gsd, 1)} m/px`;
      document.getElementById('overZoomBanner').classList.toggle('hidden', z <= cfg.maxNativeZoom);
    }

    async function searchMapLocation() {
      const q = document.getElementById('mapSearchInput').value.trim();
      if (!q || !map) return;
      stopGlobeOrbit();
      const coord = q.match(/^\s*(-?\d+(?:\.\d+)?)\s*[, ]\s*(-?\d+(?:\.\d+)?)\s*$/);
      if (coord) {
        map.flyTo({ center: [parseFloat(coord[2]), parseFloat(coord[1])], zoom: 17.5, pitch: 25, duration: 1500 });
        return;
      }
      const searchBtn = document.querySelector('button[onclick="searchMapLocation()"]');
      setButtonLoading(searchBtn, true, 'Mencari...');
      try {
        const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&limit=1&q=${encodeURIComponent(q)}`);
        const d = await res.json();
        if (d && d.length) {
          map.flyTo({ center: [parseFloat(d[0].lon), parseFloat(d[0].lat)], zoom: 16, pitch: 25, duration: 1600 });
          toast(`Menuju: ${d[0].display_name.split(',').slice(0, 2).join(',')}`);
        } else {
          toast('Lokasi tidak ditemukan.');
        }
      } catch (e) {
        toast('Gagal menghubungi layanan pencarian lokasi.');
      } finally {
        setButtonLoading(searchBtn, false);
      }
    }

    function openGoogleEarthExternal() {
      if (!map) return;
      const c = map.getCenter();
      const gsd = (156543.03392 * Math.cos((c.lat * Math.PI) / 180)) / Math.pow(2, map.getZoom());
      const alt = Math.max(250, Math.round(gsd * 900));
      window.open(`https://earth.google.com/web/@${c.lat.toFixed(6)},${c.lng.toFixed(6)},0a,${alt}d,35y,0h,0t,0r`, '_blank', 'noopener,noreferrer');
    }

    function toggleMapFullscreen() {
      document.getElementById('mapFrame').classList.toggle('map-fullscreen');
      setTimeout(() => { if (map) map.resize(); }, 120);
    }

    // =========================================================
    //  4. BLOCKS, POLYGON DRAWING, DIRECT PLOTTING & RULER
    // =========================================================
    function getActiveBlock() {
      return blocks.find(b => b.id === activeBlockId) || blocks[0];
    }

    function toTurfRing(poly) {
      const ring = poly.map(p => [p[1], p[0]]); // [lng, lat]
      if (ring.length && (ring[0][0] !== ring[ring.length - 1][0] || ring[0][1] !== ring[ring.length - 1][1])) {
        ring.push([ring[0][0], ring[0][1]]);
      }
      return ring;
    }

    function getPolygonMetrics(poly) {
      if (!poly || poly.length < 3) return { ha: 0, m2: 0, perimM: 0 };
      try {
        const feat = turf.polygon([toTurfRing(poly)]);
        const m2 = turf.area(feat);
        const perimM = turf.length(turf.lineString(toTurfRing(poly)), { units: 'kilometers' }) * 1000;
        return { ha: m2 / 10000, m2, perimM };
      } catch (e) {
        return { ha: 0, m2: 0, perimM: 0 };
      }
    }

    function addNewBlock() {
      const nextId = blocks.length ? Math.max(...blocks.map(b => b.id)) + 1 : 1;
      blocks.push({ id: nextId, code: `Blok ${String(nextId).padStart(2, '0')}`, polygon: [], trees: [] });
      activeBlockId = nextId;
      renderAllWorkspace();
      saveWorkspace();
      toast(`Blok ${String(nextId).padStart(2, '0')} ditambahkan.`);
    }

    function selectBlock(id) {
      activeBlockId = id;
      const blk = getActiveBlock();
      renderAllWorkspace();
      if (map && blk.polygon.length >= 3) {
        const [w, s, e, n] = turf.bbox(turf.polygon([toTurfRing(blk.polygon)]));
        map.fitBounds([[w, s], [e, n]], { padding: 48, maxZoom: 18, duration: 800 });
      }
    }

    function setTool(tool) {
      currentTool = tool;
      if (tool !== 'polygon') drawVertices = [];
      if (tool !== 'ruler') rulerPoints = [];
      if (tool === 'polygon' && map) {
        stopGlobeOrbit();
        map.easeTo({ pitch: 0, duration: 450 }); // Top-down nadir for geometric precision
      }
      ['explore', 'polygon', 'tree', 'ruler'].forEach(k => {
        const b = document.getElementById('toolBtn-' + k);
        if (!b) return;
        b.className = k === tool
          ? 'px-3.5 py-2 rounded-xl bg-sageDeep text-cream font-semibold transition'
          : 'px-3.5 py-2 rounded-xl bg-cream border border-creamLine text-sageDeep hover:border-gold font-medium transition';
      });
      if (map) map.getCanvas().style.cursor = tool === 'explore' ? '' : 'crosshair';
      renderDrawAndRuler();
      updateToolContextBar();
    }

    function updateToolContextBar() {
      const bar = document.getElementById('toolContextBar');
      const txt = document.getElementById('toolContextText');
      const act = document.getElementById('toolContextActions');
      const blk = getActiveBlock();

      if (currentTool === 'explore') {
        bar.classList.add('hidden');
        return;
      }
      bar.classList.remove('hidden');

      if (currentTool === 'polygon') {
        const m = getPolygonMetrics(drawVertices);
        txt.textContent = drawVertices.length < 3
          ? `Gambar Batas Kebun (${blk.code}): klik sudut-sudut kebun di peta (${drawVertices.length} titik).`
          : `Luas sementara ${blk.code}: ${fmtNum(m.ha)} Ha · Keliling ${Math.round(m.perimM)} m (${drawVertices.length} titik).`;
        act.innerHTML = `
          <button type="button" onclick="undoDrawVertex()" class="px-3 py-1 rounded-full border border-cream/25 text-cream">Undo</button>
          <button type="button" onclick="setTool('explore')" class="px-3 py-1 rounded-full border border-rose-400/40 text-rose-200">Batal</button>
          <button type="button" onclick="finishPolygon()" class="px-3.5 py-1 rounded-full bg-gold text-sageDeep font-bold">Selesai Blok</button>
        `;
      } else if (currentTool === 'tree') {
        txt.textContent = `Tandai Pohon Manual (${blk.code}): klik langsung pada tajuk pohon sawit di peta.`;
        act.innerHTML = `<button type="button" onclick="setTool('explore')" class="px-3.5 py-1 rounded-full bg-gold text-sageDeep font-bold">Selesai</button>`;
      } else if (currentTool === 'ruler') {
        let totalM = 0;
        for (let i = 1; i < rulerPoints.length; i++) {
          totalM += turf.distance(turf.point([rulerPoints[i - 1][1], rulerPoints[i - 1][0]]), turf.point([rulerPoints[i][1], rulerPoints[i][0]]), { units: 'kilometers' }) * 1000;
        }
        txt.textContent = `Ukur Jarak Geodesik: ${totalM >= 1000 ? fmtNum(totalM / 1000) + ' km' : fmtNum(totalM, 1) + ' m'}`;
        act.innerHTML = `
          <button type="button" onclick="rulerPoints=[]; renderDrawAndRuler(); updateToolContextBar();" class="px-3 py-1 rounded-full border border-cream/25 text-cream">Ulang</button>
          <button type="button" onclick="setTool('explore')" class="px-3.5 py-1 rounded-full bg-gold text-sageDeep font-bold">Tutup</button>
        `;
      } else if (currentTool === 'calib') {
        txt.textContent = calibClicks.length === 0
          ? 'Kalibrasi Gambar Udara (1/2): klik sudut kiri-atas (Barat-Laut) pada peta.'
          : 'Kalibrasi Gambar Udara (2/2): klik sudut kanan-bawah (Tenggara) pada peta.';
        act.innerHTML = `<button type="button" onclick="calibClicks=[]; setTool('explore');" class="px-3 py-1 rounded-full border border-rose-400/40 text-rose-200">Batal</button>`;
      }
    }

    function onMapClick(e) {
      if (e.originalEvent._handledLayer) return;
      const lat = e.lngLat.lat, lng = e.lngLat.lng;

      if (currentTool === 'polygon') {
        drawVertices.push([lat, lng]);
        renderDrawAndRuler();
        updateToolContextBar();
      } else if (currentTool === 'tree') {
        const blk = getActiveBlock();
        if (blk.polygon.length >= 3) {
          const inside = turf.booleanPointInPolygon(turf.point([lng, lat]), turf.polygon([toTurfRing(blk.polygon)]));
          if (!inside) { toast(`Titik berada di luar batas ${blk.code}.`); return; }
        }
        const id = `DP-B${String(blk.id).padStart(2, '0')}-${String(blk.trees.length + 1).padStart(3, '0')}`;
        blk.trees.push({ id, lat, lng, confidence: null, productivity: 'unverified', source: 'Plot Manual', date: new Date().toISOString().slice(0, 10) });
        renderAllWorkspace();
        saveWorkspace();
      } else if (currentTool === 'ruler') {
        rulerPoints.push([lat, lng]);
        renderDrawAndRuler();
        updateToolContextBar();
      } else if (currentTool === 'calib') {
        calibClicks.push([lat, lng]);
        if (calibClicks.length === 1) {
          updateToolContextBar();
          toast('Titik 1 (Barat-Laut) tercatat. Klik sudut Tenggara citra.');
        } else if (calibClicks.length === 2) {
          const [[lat1, lng1], [lat2, lng2]] = calibClicks;
          const boundsWGS84 = [[Math.min(lat1, lat2), Math.min(lng1, lng2)], [Math.max(lat1, lat2), Math.max(lng1, lng2)]];
          if (pendingCalibCanvas) {
            acquiredRaster = {
              canvas: pendingCalibCanvas,
              width: pendingCalibCanvas.width,
              height: pendingCalibCanvas.height,
              crs: 'EPSG:4326',
              boundsWGS84,
              gsdM: 0,
              source: pendingCalibName || 'Gambar Udara Kebun',
              date: new Date().toISOString().slice(0, 10),
              quality: null,
              isAutoSatellite: false
            };
            mountOrthoOverlay();
            auditAcquiredImagery();
            hideAiNotice();
            toast('Gambar udara berhasil dipasang di Globe 3D.');
          }
          calibClicks = [];
          setTool('explore');
        }
      }
    }

    function undoDrawVertex() {
      drawVertices.pop();
      renderDrawAndRuler();
      updateToolContextBar();
    }

    function finishPolygon() {
      if (drawVertices.length < 3) { toast('Minimal 3 titik sudut diperlukan.'); return; }
      const blk = getActiveBlock();
      blk.polygon = drawVertices.slice();
      drawVertices = [];
      setTool('explore');
      renderAllWorkspace();
      saveWorkspace();
      toast(`Batas ${blk.code} tersimpan (${fmtNum(getPolygonMetrics(blk.polygon).ha)} Ha).`);
    }

    function renderDrawAndRuler() {
      if (!map || !mapLoaded) return;
      const drawFeats = [];
      if (drawVertices.length >= 3) {
        drawFeats.push({ type: 'Feature', geometry: { type: 'Polygon', coordinates: [toTurfRing(drawVertices)] } });
      } else if (drawVertices.length === 2) {
        drawFeats.push({ type: 'Feature', geometry: { type: 'LineString', coordinates: drawVertices.map(p => [p[1], p[0]]) } });
      }
      drawVertices.forEach(p => drawFeats.push({ type: 'Feature', geometry: { type: 'Point', coordinates: [p[1], p[0]] } }));
      map.getSource('draw-src')?.setData({ type: 'FeatureCollection', features: drawFeats });

      const rulerFeats = [];
      if (rulerPoints.length >= 2) {
        rulerFeats.push({ type: 'Feature', geometry: { type: 'LineString', coordinates: rulerPoints.map(p => [p[1], p[0]]) } });
      }
      rulerPoints.forEach(p => rulerFeats.push({ type: 'Feature', geometry: { type: 'Point', coordinates: [p[1], p[0]] } }));
      map.getSource('ruler-src')?.setData({ type: 'FeatureCollection', features: rulerFeats });
    }

    // =========================================================
    //  5. AGRONOMY METRICS, VECTOR SYNC & INVENTORY TABLE
    // =========================================================
    function computeBlockAgronomy(blk) {
      const m = getPolygonMetrics(blk.polygon);
      const count = blk.trees.length;
      const cap = m.ha > 0 ? Math.round(m.ha * REG_CAP_PER_HA) : 0;
      const density = m.ha > 0 ? count / m.ha : 0;

      let avgDist = null, medDist = null;
      if (count >= 2) {
        const dists = [];
        const pts = blk.trees.map(t => turf.point([t.lng, t.lat]));
        for (let i = 0; i < pts.length; i++) {
          let minD = Infinity;
          for (let j = 0; j < pts.length; j++) {
            if (i === j) continue;
            const d = turf.distance(pts[i], pts[j], { units: 'kilometers' }) * 1000;
            if (d < minD) minD = d;
          }
          if (isFinite(minD)) dists.push(minD);
        }
        if (dists.length) {
          dists.sort((a, b) => a - b);
          avgDist = dists.reduce((a, b) => a + b, 0) / dists.length;
          const mid = Math.floor(dists.length / 2);
          medDist = dists.length % 2 === 0 ? (dists[mid - 1] + dists[mid]) / 2 : dists[mid];
        }
      }

      let optLabel = '—', sisip = 0, isFull = false;
      if (cap > 0) {
        if (count >= cap) {
          isFull = true;
          optLabel = 'Penuh (100%)';
          sisip = 0;
        } else {
          const pct = Math.min(99, Math.round((count / cap) * 100));
          optLabel = `${pct}% Optimal`;
          sisip = Math.max(0, cap - count);
        }
      }
      return { ...m, count, cap, density, avgDist, medDist, optLabel, sisip, isFull };
    }

    function renderMapVectors() {
      if (!map || !mapLoaded) return;

      const blkFeats = [];
      const treeFeats = [];
      blocks.forEach(blk => {
        if (blk.polygon.length >= 3) {
          blkFeats.push({
            type: 'Feature',
            properties: { blockId: blk.id, code: blk.code, active: blk.id === activeBlockId },
            geometry: { type: 'Polygon', coordinates: [toTurfRing(blk.polygon)] }
          });
        }
        blk.trees.forEach(t => {
          treeFeats.push({
            type: 'Feature',
            properties: { id: t.id, blockId: blk.id, blockCode: blk.code, productivity: t.productivity, confidence: t.confidence, source: t.source },
            geometry: { type: 'Point', coordinates: [t.lng, t.lat] }
          });
        });
      });

      map.getSource('blocks-src')?.setData({ type: 'FeatureCollection', features: blkFeats });
      map.getSource('trees-src')?.setData({ type: 'FeatureCollection', features: treeFeats });

      const stgFeats = aiStaging.map((d, idx) => ({
        type: 'Feature',
        properties: { idx, id: d.id, blockCode: d.blockCode, confidence: d.confidence },
        geometry: { type: 'Point', coordinates: [d.lng, d.lat] }
      }));
      map.getSource('staging-src')?.setData({ type: 'FeatureCollection', features: stgFeats });
    }

    function updateTreeProductivity(blockId, treeId, val) {
      const blk = blocks.find(b => b.id === Number(blockId));
      const t = blk?.trees.find(x => x.id === treeId);
      if (!t) return;
      t.productivity = val;
      renderAllWorkspace();
      saveWorkspace();
    }

    function deleteConfirmedTree(blockId, treeId) {
      const blk = blocks.find(b => b.id === Number(blockId));
      if (!blk) return;
      blk.trees = blk.trees.filter(x => x.id !== treeId);
      if (activePopup) activePopup.remove();
      renderAllWorkspace();
      saveWorkspace();
    }

    function flyToCoord(lat, lng) {
      switchWorkspaceTab('map');
      setTimeout(() => {
        if (map) {
          stopGlobeOrbit();
          map.flyTo({ center: [lng, lat], zoom: 19, pitch: 25, duration: 850 });
        }
      }, 120);
    }

    function renderInventoryTable() {
      const selBlk = document.getElementById('invFilterBlock');
      const curVal = selBlk.value;
      selBlk.innerHTML = `<option value="all">Semua Blok</option>` + blocks.map(b => `<option value="${b.id}" ${String(b.id) === curVal ? 'selected' : ''}>${b.code}</option>`).join('');

      // Render block breakdown cards on Tab 3
      const cardsEl = document.getElementById('invBlockCards');
      if (cardsEl) {
        cardsEl.innerHTML = blocks.map(b => {
          const ag = computeBlockAgronomy(b);
          return `<div class="p-4 rounded-2xl bg-creamCard border border-creamLine space-y-1">
            <div class="flex items-center justify-between">
              <strong class="text-sm text-sageDeep">${b.code}</strong>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-semibold bg-sageTint text-sageDeep">${ag.optLabel}</span>
            </div>
            <div class="text-sageMuted">Luas: <strong class="text-sageDeep">${fmtNum(ag.ha)} Ha</strong> · Pokok: <strong class="text-sageDeep">${ag.count}</strong></div>
            <div class="text-[10px] text-sageMuted">Jarak: ${ag.avgDist ? fmtNum(ag.avgDist, 2) + ' m' : '—'} · Sisip: ${ag.sisip} pkk</div>
          </div>`;
        }).join('');
      }

      const fBlk = selBlk.value;
      const fSt = document.getElementById('invFilterStatus').value;
      const rows = [];
      blocks.forEach(b => {
        if (fBlk !== 'all' && String(b.id) !== fBlk) return;
        b.trees.forEach(t => {
          if (fSt !== 'all' && t.productivity !== fSt) return;
          rows.push({ blk: b, t });
        });
      });

      const body = document.getElementById('inventoryBody');
      body.innerHTML = rows.length === 0
        ? `<tr><td colspan="6" class="py-6 text-center text-sageMuted">Belum ada pohon tersimpan pada filter ini.</td></tr>`
        : rows.map(({ blk, t }) => `
          <tr class="hover:bg-sageTint/35">
            <td class="py-1.5 px-3 font-semibold"><button type="button" onclick="flyToCoord(${t.lat},${t.lng})" class="text-sageDeep hover:text-goldDeep underline underline-offset-2">${t.id}</button></td>
            <td class="py-1.5 px-3 text-sageMuted">${blk.code}</td>
            <td class="py-1.5 px-3 text-sageMuted">${t.lat.toFixed(6)}, ${t.lng.toFixed(6)}</td>
            <td class="py-1.5 px-3 text-sageMuted">${t.source}${t.confidence ? ` (${Math.round(t.confidence * 100)}%)` : ''}</td>
            <td class="py-1.5 px-3">
              <select onchange="updateTreeProductivity(${blk.id},'${t.id}', this.value)" class="bg-creamCard border border-creamLine rounded px-1.5 py-0.5 text-[10px] text-sageDeep">
                <option value="unverified" ${t.productivity === 'unverified' ? 'selected' : ''}>Belum Diverifikasi</option>
                <option value="productive" ${t.productivity === 'productive' ? 'selected' : ''}>Produktif</option>
                <option value="non_productive" ${t.productivity === 'non_productive' ? 'selected' : ''}>Belum Produktif</option>
              </select>
            </td>
            <td class="py-1.5 px-3 text-right"><button type="button" onclick="deleteConfirmedTree(${blk.id},'${t.id}')" class="text-rose-700 hover:underline font-semibold">Hapus</button></td>
          </tr>`).join('');
    }

    function renderAllWorkspace() {
      document.getElementById('blockChips').innerHTML = blocks.map(b => {
        const act = b.id === activeBlockId;
        return `<button type="button" onclick="selectBlock(${b.id})" class="px-3 py-1.5 rounded-full text-[11px] font-semibold transition ${act ? 'bg-sageDeep text-cream' : 'bg-cream border border-creamLine text-sageDeep hover:border-gold'}">${b.code} (${b.trees.length})</button>`;
      }).join('');

      const blk = getActiveBlock();
      const ag = computeBlockAgronomy(blk);

      const hasPoly = blk.polygon.length >= 3;
      const hasStg = aiStaging.length > 0;
      document.getElementById('guideStep-1').className = hasPoly ? 'py-1.5 px-2 rounded-xl bg-emerald-100 text-sageDeep border border-emerald-300' : 'py-1.5 px-2 rounded-xl bg-sageTint text-sageDeep';
      document.getElementById('guideStep-2').className = hasPoly && !hasStg ? 'py-1.5 px-2 rounded-xl bg-sageDeep text-cream' : (hasStg ? 'py-1.5 px-2 rounded-xl bg-emerald-100 text-sageDeep border border-emerald-300' : 'py-1.5 px-2 rounded-xl bg-cream text-sageMuted border border-creamLine');
      document.getElementById('guideStep-3').className = hasStg ? 'py-1.5 px-2 rounded-xl bg-sageDeep text-cream' : 'py-1.5 px-2 rounded-xl bg-cream text-sageMuted border border-creamLine';

      let totHa = 0, totPerim = 0, totTrees = 0, totCap = 0, totSisip = 0, prodCnt = 0, nonProdCnt = 0;
      blocks.forEach(b => {
        const m = computeBlockAgronomy(b);
        totHa += m.ha; totPerim += m.perimM;
        totTrees += m.count; totCap += m.cap; totSisip += m.sisip;
        b.trees.forEach(t => {
          if (t.productivity === 'productive') prodCnt++;
          else if (t.productivity === 'non_productive') nonProdCnt++;
        });
      });

      document.getElementById('kpiAreaHa').textContent = `${fmtNum(totHa)} Ha`;
      document.getElementById('kpiAreaM2').textContent = `Keliling: ${Math.round(totPerim).toLocaleString('id-ID')} m`;
      document.getElementById('kpiTotalTrees').textContent = `${totTrees.toLocaleString('id-ID')} Pokok`;
      document.getElementById('kpiDensityHa').textContent = `Kepadatan: ${totHa > 0 ? Math.round(totTrees / totHa) : 0} pokok/Ha`;
      document.getElementById('kpiFieldSpacing').textContent = ag.avgDist ? `${fmtNum(ag.avgDist, 2)} m` : '—';
      document.getElementById('kpiMedianSpacing').textContent = ag.medDist ? `Median: ${fmtNum(ag.medDist, 2)} m (${blk.code})` : 'Dihitung otomatis dari posisi nyata';
      document.getElementById('kpiOptimality').textContent = totCap > 0 ? (totTrees >= totCap ? 'Penuh (100%)' : `${Math.min(99, Math.round((totTrees / totCap) * 100))}% Optimal`) : '—';
      document.getElementById('kpiSisipEstimate').textContent = totCap > 0 ? (totSisip === 0 ? 'Penuh · 0 pohon sisip' : `Perkiraan sisip: ${totSisip.toLocaleString('id-ID')} pohon`) : 'Acuan standar: 143 pokok/Ha';
      document.getElementById('kpiProdCount').textContent = `${prodCnt} Produktif`;
      document.getElementById('kpiNonProdCount').textContent = `${nonProdCnt} Blm Produktif`;

      renderMapVectors();
      renderInventoryTable();
      renderLandBalance();
      recalcCashflow();
    }

    // =========================================================
    //  5B. NERACA KAS, KALIBRASI EKONOMI & MESIN SARAN EKSPANSI
    // =========================================================
    function setHargaTbs(val) {
      document.getElementById('cfHargaTbs').value = val;
      recalcCashflow();
      saveWorkspace();
    }

    function setSeasonMode(mode) {
      seasonMode = mode;
      document.getElementById('seasonBtn-stable').className = mode === 'stable'
        ? 'py-1.5 rounded-lg bg-sageDeep text-cream transition'
        : 'py-1.5 rounded-lg text-sageMuted hover:text-sageDeep transition';
      document.getElementById('seasonBtn-seasonal').className = mode === 'seasonal'
        ? 'py-1.5 rounded-lg bg-sageDeep text-cream transition'
        : 'py-1.5 rounded-lg text-sageMuted hover:text-sageDeep transition';
      recalcCashflow();
      saveWorkspace();
    }

    function getCashScopeData() {
      const sel = document.getElementById('cashScopeSelect');
      if (sel) {
        const cur = sel.value || 'all';
        sel.innerHTML = `<option value="all">Seluruh Kebun Terpetakan</option>` + blocks.map(b => `<option value="${b.id}" ${String(b.id) === cur ? 'selected' : ''}>${b.code} (${fmtNum(getPolygonMetrics(b.polygon).ha)} Ha)</option>`).join('');
      }
      const scope = sel ? sel.value : 'all';
      const targetBlocks = scope === 'all' ? blocks : blocks.filter(b => String(b.id) === scope);

      let mappedHa = 0, mappedTrees = 0, mappedCap = 0, mappedSisip = 0, spacingVals = [];
      targetBlocks.forEach(b => {
        const ag = computeBlockAgronomy(b);
        mappedHa += ag.ha;
        mappedTrees += ag.count;
        mappedCap += ag.cap;
        mappedSisip += ag.sisip;
        if (ag.avgDist) spacingVals.push(ag.avgDist);
      });

      const isSimulated = mappedHa <= 0.001;
      const areaHa = isSimulated ? Math.max(0.1, parseFloat(document.getElementById('simAreaHa')?.value) || 5) : mappedHa;
      const trees = isSimulated ? Math.max(1, parseInt(document.getElementById('simTreeCount')?.value, 10) || 620) : mappedTrees;
      const cap = Math.max(1, Math.round(areaHa * REG_CAP_PER_HA));
      const sisip = isSimulated ? Math.max(0, cap - trees) : mappedSisip;
      const optPct = Math.min(100, Math.round((trees / cap) * 100));
      const avgSpacing = spacingVals.length ? (spacingVals.reduce((a, b) => a + b, 0) / spacingVals.length) : null;

      return { scope, isSimulated, areaHa, trees, cap, sisip, optPct, avgSpacing };
    }

    function syncTonaseFromProd() {
      const sc = getCashScopeData();
      const prodHaThn = Math.max(0, parseFloat(document.getElementById('cfProdHaThn').value) || 0);
      const tonBln = (prodHaThn * sc.areaHa) / 12;
      document.getElementById('cfTonaseBulan').value = tonBln.toFixed(2);
      recalcCashflow();
    }

    function syncProdFromTonase() {
      const sc = getCashScopeData();
      const tonBln = Math.max(0, parseFloat(document.getElementById('cfTonaseBulan').value) || 0);
      const prodHaThn = sc.areaHa > 0 ? (tonBln * 12) / sc.areaHa : 0;
      document.getElementById('cfProdHaThn').value = prodHaThn.toFixed(1);
      recalcCashflow();
    }

    function recalcCashflow(animateKpis = false) {
      const sc = getCashScopeData();
      document.getElementById('cashSimBanner').classList.toggle('hidden', !sc.isSimulated);

      // Keep Tonase/bulan synced to Produktivitas when area changes
      const prodHaThn = Math.max(0, parseFloat(document.getElementById('cfProdHaThn').value) || 0);
      const tonBln = (prodHaThn * sc.areaHa) / 12;
      if (document.activeElement?.id !== 'cfTonaseBulan') {
        document.getElementById('cfTonaseBulan').value = tonBln.toFixed(2);
      }
      const actualTonBln = Math.max(0, parseFloat(document.getElementById('cfTonaseBulan').value) || 0);
      const kgBln = actualTonBln * 1000;
      const kgPerTreeMonth = sc.trees > 0 ? kgBln / sc.trees : 0;

      // Update synced strip
      document.getElementById('cfSyncArea').textContent = `${fmtNum(sc.areaHa)} Ha`;
      document.getElementById('cfSyncSource').textContent = sc.isSimulated ? 'Mode Simulasi Sementara' : 'Sinkron dari Peta 3D';
      document.getElementById('cfSyncTrees').textContent = `${sc.trees.toLocaleString('id-ID')} Pokok`;
      document.getElementById('cfSyncDensity').textContent = `Kepadatan: ${Math.round(sc.trees / sc.areaHa)} pokok/Ha`;
      document.getElementById('cfSyncOpt').textContent = sc.sisip === 0 ? 'Penuh (100%)' : `${sc.optPct}% Optimal`;
      document.getElementById('cfSyncSisip').textContent = sc.sisip === 0 ? 'Lahan penuh · 0 sisip' : `Potensi sisip: ${sc.sisip.toLocaleString('id-ID')} pokok`;
      document.getElementById('cfSyncSpacing').textContent = sc.avgSpacing ? `${fmtNum(sc.avgSpacing, 2)} m` : '—';
      document.getElementById('cfKgPerTreeMonth').textContent = `${fmtNum(kgPerTreeMonth, 1)} kg TBS / pokok / bln`;

      // Yield Benchmark Badge
      const benchEl = document.getElementById('cfYieldBenchBadge');
      if (prodHaThn < 14) { benchEl.textContent = 'Rendah (<14 Ton/Ha/Thn)'; benchEl.className = 'px-2.5 py-1 rounded-full bg-rose-100 text-rose-800 text-[10px] font-semibold'; }
      else if (prodHaThn < 20) { benchEl.textContent = 'Rata-rata Kebun Rakyat (14–19)'; benchEl.className = 'px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 text-[10px] font-semibold'; }
      else if (prodHaThn <= 24) { benchEl.textContent = 'Baik (20–24 Ton/Ha/Thn)'; benchEl.className = 'px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 text-[10px] font-semibold'; }
      else { benchEl.textContent = 'Prima (>24 Ton/Ha/Thn)'; benchEl.className = 'px-2.5 py-1 rounded-full bg-sageDeep text-goldLight text-[10px] font-semibold'; }

      // Revenue & Costs
      const hargaTbs = Math.max(100, parseFloat(document.getElementById('cfHargaTbs').value) || 2850);
      const cPupukPkkThn = Math.max(0, parseFloat(document.getElementById('cfCostPupuk').value) || 0);
      const cGulmaHaBln = Math.max(0, parseFloat(document.getElementById('cfCostGulma').value) || 0);
      const cPanenKg = Math.max(0, parseFloat(document.getElementById('cfCostPanen').value) || 0);
      const cJalanHaBln = Math.max(0, parseFloat(document.getElementById('cfCostJalan').value) || 0);
      const cAdminHaBln = Math.max(0, parseFloat(document.getElementById('cfCostAdmin').value) || 0);

      const outPupuk = (cPupukPkkThn * sc.trees) / 12;
      const outGulma = cGulmaHaBln * sc.areaHa;
      const outPanen = cPanenKg * kgBln;
      const outJalan = cJalanHaBln * sc.areaHa;
      const outAdmin = cAdminHaBln * sc.areaHa;

      const fixedCostBln = outPupuk + outGulma + outJalan + outAdmin;
      const varCostBln = outPanen;
      const totalCostBln = fixedCostBln + varCostBln;
      const revBln = kgBln * hargaTbs;
      const netBln = revBln - totalCostBln;
      const rcRatio = totalCostBln > 0 ? revBln / totalCostBln : 0;

      document.getElementById('cfOutPupuk').textContent = `${fmtRp(outPupuk)}/bln`;
      document.getElementById('cfOutGulma').textContent = `${fmtRp(outGulma)}/bln`;
      document.getElementById('cfOutPanen').textContent = `${fmtRp(outPanen)}/bln`;
      document.getElementById('cfOutJalan').textContent = `${fmtRp(outJalan)}/bln`;
      document.getElementById('cfOutAdmin').textContent = `${fmtRp(outAdmin)}/bln`;
      document.getElementById('cfFixedSub').textContent = fmtRpCompact(fixedCostBln);
      document.getElementById('cfVarSub').textContent = fmtRpCompact(varCostBln);

      // 4 Summary KPI Cards
      const costPctRev = revBln > 0 ? (totalCostBln / revBln) * 100 : 0;
      if (animateKpis) {
        animateNumericText(document.getElementById('kpiRevMonth'), revBln, fmtRp);
        animateNumericText(document.getElementById('kpiCostMonth'), totalCostBln, fmtRp);
        animateNumericText(document.getElementById('kpiNetMonth'), netBln, fmtRp);
        animateNumericText(document.getElementById('kpiRcValue'), rcRatio, v => `${fmtNum(v, 2)}x`);
      } else {
        document.getElementById('kpiRevMonth').textContent = fmtRp(revBln);
        document.getElementById('kpiCostMonth').textContent = fmtRp(totalCostBln);
        document.getElementById('kpiNetMonth').textContent = fmtRp(netBln);
        document.getElementById('kpiRcValue').textContent = `${fmtNum(rcRatio, 2)}x`;
      }
      document.getElementById('kpiRevYear').textContent = `${fmtRp(revBln * 12)} / tahun`;
      document.getElementById('kpiCostYear').textContent = `${fmtRp(totalCostBln * 12)} / tahun (${fmtNum(costPctRev, 1)}% dari omzet)`;
      document.getElementById('kpiNetYear').textContent = `${fmtRp(netBln * 12)} / tahun`;

      const netCard = document.getElementById('kpiNetCard');
      netCard.className = netBln >= 0
        ? 'rounded-2xl bg-sageDeep text-cream border border-gold/40 p-5 space-y-1 shadow-md'
        : 'rounded-2xl bg-[#6B2D24] text-cream border border-rose-400/50 p-5 space-y-1 shadow-md';

      document.getElementById('kpiRcValue').textContent = `${fmtNum(rcRatio, 2)}x`;
      document.getElementById('kpiRcExplain').textContent = `Setiap Rp 1.000 biaya perawatan menghasilkan ${fmtRp(rcRatio * 1000)} pendapatan TBS.`;
      const rcBadge = document.getElementById('kpiRcBadge');
      if (rcRatio >= 2.0) { rcBadge.textContent = 'Sangat Sehat'; rcBadge.className = 'px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-emerald-800'; }
      else if (rcRatio >= 1.4) { rcBadge.textContent = 'Sehat'; rcBadge.className = 'px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-sageTint text-sageDeep'; }
      else if (rcRatio >= 1.0) { rcBadge.textContent = 'Tipis'; rcBadge.className = 'px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-amber-100 text-amber-800'; }
      else { rcBadge.textContent = 'Rugi'; rcBadge.className = 'px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-rose-100 text-rose-800'; }

      // Update Mini-Summary Pill on Top Bar
      document.getElementById('miniCashNet').textContent = `${fmtRpCompact(netBln)}/bln`;
      document.getElementById('miniCashRc').textContent = `${fmtNum(rcRatio, 2)}x`;

      // BEP & Efficiency Calculations (Strict Agricultural Economics)
      const hppPerKg = kgBln > 0 ? totalCostBln / kgBln : 0;
      const safeDropRp = hargaTbs - hppPerKg;
      const safeDropPct = hargaTbs > 0 ? (safeDropRp / hargaTbs) * 100 : 0;
      const contribPerKg = hargaTbs - cPanenKg;
      const bepTonBln = contribPerKg > 0 ? (fixedCostBln / contribPerKg) / 1000 : 0;
      const marginPct = revBln > 0 ? (netBln / revBln) * 100 : 0;

      document.getElementById('bepPriceVal').textContent = `${fmtRp(hppPerKg)} / kg`;
      const bepSafeEl = document.getElementById('bepPriceSafe');
      bepSafeEl.textContent = safeDropRp >= 0
        ? `Batas aman penurunan harga TBS: -${fmtRp(safeDropRp)}/kg (-${fmtNum(safeDropPct, 1)}%)`
        : `Peringatan: Harga TBS di bawah HPP sebesar ${fmtRp(Math.abs(safeDropRp))}/kg`;
      bepSafeEl.className = safeDropRp >= 0 ? 'text-[10px] text-emerald-700' : 'text-[10px] text-rose-700 font-semibold';

      document.getElementById('bepProdVal').textContent = `${fmtNum(bepTonBln, 2)} Ton/bln`;
      document.getElementById('cfMarginPct').textContent = `${fmtNum(marginPct, 1)}%`;
      document.getElementById('cfNetPerHa').textContent = fmtRp(netBln / sc.areaHa);
      document.getElementById('cfNetPerTree').textContent = fmtRp(netBln / sc.trees);

      // Healthy Cash Allocation Bar
      const reserveBln = Math.max(0, netBln * 0.15);
      const expandBln = Math.max(0, netBln * 0.85);
      const targetEmergency = fixedCostBln * 3;
      const pCost = revBln > 0 ? Math.min(100, (totalCostBln / revBln) * 100) : 100;
      const pRes = revBln > 0 ? Math.max(0, (reserveBln / revBln) * 100) : 0;
      const pExp = Math.max(0, 100 - pCost - pRes);

      document.getElementById('cfReserveTarget').textContent = `Target dana darurat (3x biaya tetap): ${fmtRpCompact(targetEmergency)}`;
      document.getElementById('barAllocCost').style.width = `${pCost.toFixed(1)}%`;
      document.getElementById('barAllocReserve').style.width = `${pRes.toFixed(1)}%`;
      document.getElementById('barAllocExpand').style.width = `${pExp.toFixed(1)}%`;
      document.getElementById('allocCostPct').textContent = `${fmtNum(pCost, 0)}%`;
      document.getElementById('allocResVal').textContent = fmtRpCompact(reserveBln);
      document.getElementById('allocExpVal').textContent = fmtRpCompact(expandBln);

      lastCashAnalysis = {
        ...sc, hargaTbs, prodHaThn, actualTonBln, kgBln, cPupukPkkThn, cPanenKg,
        fixedCostBln, varCostBln, totalCostBln, revBln, netBln, rcRatio,
        hppPerKg, bepTonBln, marginPct, reserveBln, expandBln, targetEmergency,
        priorityTitle: '', priorityDesc: '', cards: []
      };

      renderCashflowSvgChart(lastCashAnalysis);
      renderExpansionAdvisor(lastCashAnalysis);
    }

    function renderCashflowSvgChart(a) {
      const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
      // Seasonal oil palm index (Trek Q1, Normal Q2, Puncak Q3-Q4)
      const factors = seasonMode === 'seasonal'
        ? [0.76, 0.78, 0.84, 0.92, 1.00, 1.06, 1.14, 1.20, 1.24, 1.16, 1.00, 0.90]
        : Array(12).fill(1.0);

      let cumExpand = Math.max(0, parseFloat(document.getElementById('expKasTersedia').value) || 0);
      const pts = months.map((m, i) => {
        const rev = a.revBln * factors[i];
        const cost = a.fixedCostBln + a.varCostBln * factors[i];
        const net = rev - cost;
        cumExpand += Math.max(0, net * 0.85);
        return { m, rev, cost, net, cumExpand };
      });

      const W = 680, H = 225, padL = 54, padR = 16, padT = 18, padB = 30;
      const plotW = W - padL - padR, plotH = H - padT - padB;
      const maxBar = Math.max(1e6, ...pts.map(p => Math.max(p.rev, p.cost)));
      const maxLine = Math.max(1e6, ...pts.map(p => p.cumExpand));
      const stepX = plotW / 12;

      let gridSvg = '';
      for (let g = 0; g <= 3; g++) {
        const y = padT + (plotH * g) / 3;
        const val = maxBar * (1 - g / 3);
        gridSvg += `<line x1="${padL}" y1="${y}" x2="${W - padR}" y2="${y}" stroke="#E6E1D6" stroke-dasharray="3,3" />`;
        gridSvg += `<text x="${padL - 6}" y="${y + 3}" text-anchor="end" fill="#5D7666" font-size="9">${fmtRpCompact(val).replace('Rp ', '')}</text>`;
      }

      let barsSvg = '';
      const lineCoords = [];
      pts.forEach((p, i) => {
        const x0 = padL + i * stepX + stepX * 0.14;
        const bw = stepX * 0.32;
        const hRev = (p.rev / maxBar) * plotH;
        const hCost = (p.cost / maxBar) * plotH;
        const cx = padL + i * stepX + stepX * 0.5;
        const cy = padT + plotH - (p.cumExpand / maxLine) * plotH;
        lineCoords.push(`${cx.toFixed(1)},${cy.toFixed(1)}`);

        barsSvg += `
          <rect class="dp-svg-bar" x="${x0.toFixed(1)}" y="${(padT + plotH - hRev).toFixed(1)}" width="${bw.toFixed(1)}" height="${Math.max(2, hRev).toFixed(1)}" rx="3" fill="#1A2F24">
            <title>${p.m} · Pendapatan: ${fmtRp(p.rev)} | Pengeluaran: ${fmtRp(p.cost)} | Laba: ${fmtRp(p.net)}</title>
          </rect>
          <rect class="dp-svg-bar" x="${(x0 + bw + 2).toFixed(1)}" y="${(padT + plotH - hCost).toFixed(1)}" width="${bw.toFixed(1)}" height="${Math.max(2, hCost).toFixed(1)}" rx="3" fill="#B66E59">
            <title>${p.m} · Pengeluaran: ${fmtRp(p.cost)}</title>
          </rect>
          <text x="${cx.toFixed(1)}" y="${H - 10}" text-anchor="middle" fill="#5D7666" font-size="9.5" font-weight="600">${p.m}</text>
        `;
      });

      const lineSvg = `<polyline fill="none" stroke="#C5A56A" stroke-width="2.2" points="${lineCoords.join(' ')}" />` +
        pts.map((p, i) => {
          const [cx, cy] = lineCoords[i].split(',');
          return `<circle cx="${cx}" cy="${cy}" r="3.2" fill="#C5A56A" stroke="#FCFBF8" stroke-width="1.2"><title>${p.m} · Akumulasi Dana Ekspansi: ${fmtRp(p.cumExpand)}</title></circle>`;
        }).join('');

      document.getElementById('cashflowSvgWrap').innerHTML = `
        <svg viewBox="0 0 ${W} ${H}" class="w-full h-auto min-w-[520px]" role="img" aria-label="Grafik Proyeksi Arus Kas 12 Bulan">
          ${gridSvg}${barsSvg}${lineSvg}
        </svg>
      `;
    }

    function renderExpansionAdvisor(a) {
      const kasTersedia = Math.max(0, parseFloat(document.getElementById('expKasTersedia').value) || 0);
      const biayaSisipPkk = Math.max(10000, parseFloat(document.getElementById('expBiayaSisip').value) || 175000);
      const hargaLahanHa = Math.max(10000000, parseFloat(document.getElementById('expHargaLahan').value) || 120000000);

      // JALUR 1: TANAM SISIP (OPTIMALISASI LAHAN EKSISTING)
      const modalSisip = a.sisip * biayaSisipPkk;
      const kgPerTreeYear = a.trees > 0 ? (a.kgBln * 12) / a.trees : 120;
      const extraNetSisipYr = a.sisip * kgPerTreeYear * Math.max(0, a.hargaTbs - a.cPanenKg) - (a.sisip * a.cPupukPkkThn);
      const monthsSaveSisip = a.expandBln > 0 ? Math.max(0, Math.ceil((modalSisip - kasTersedia) / a.expandBln)) : 999;
      let scoreSisip = 0;
      if (a.sisip === 0) scoreSisip = 15;
      else if (a.optPct < 88) scoreSisip = 95;
      else scoreSisip = 78;

      const cardSisip = {
        key: 'sisip',
        score: scoreSisip,
        tag: a.sisip === 0 ? 'Lahan Sudah Penuh (100%)' : (a.optPct < 88 ? 'Prioritas Tinggi' : 'Layak Dilakukan'),
        tagClass: a.sisip === 0 ? 'bg-sageTint text-sageDeep' : 'bg-gold/25 text-goldDeep',
        title: '1. Tanam Sisip pada Titik Kosong',
        summary: a.sisip === 0
          ? 'Populasi kebun Anda sudah mencapai kapasitas optimal (143 pokok/Ha). Jangan menambah pohon sisip agar tajuk tidak saling menaungi.'
          : `Terdapat ${a.sisip.toLocaleString('id-ID')} titik kosong yang sudah memiliki jalan & parit. Menanam sisip memaksimalkan potensi lahan tanpa membeli tanah baru.`,
        metrics: a.sisip === 0
          ? [['Status Lahan', 'Penuh (100%)'], ['Kebutuhan Sisip', '0 pokok'], ['Saran', 'Fokus ke perawatan atau tambah lahan']]
          : [
              ['Modal Tanam Sisip', fmtRp(modalSisip)],
              ['Potensi Tambahan Laba (saat TM)', `+${fmtRp(Math.max(0, extraNetSisipYr))}/thn`],
              ['Kesiapan Dana', kasTersedia >= modalSisip ? 'Cukup dari Kas Saat Ini' : (monthsSaveSisip < 120 ? `Menabung ${monthsSaveSisip} bln dari laba` : 'Sehatkan arus kas dulu')],
              ['Estimasi Balik Modal', '±3,5–4,5 thn (termasuk masa TBM 3 thn)']
            ]
      };

      // JALUR 2: TINGKATKAN PERAWATAN & PEMUPUKAN (INTENSIFIKASI)
      const isPrimeYield = a.prodHaThn >= 23;
      const targetProd = Math.min(24, Math.max(a.prodHaThn + 2.5, a.prodHaThn * 1.18));
      const gainProd = isPrimeYield ? 0 : Math.max(0, targetProd - a.prodHaThn);
      const targetPupuk = Math.max(a.cPupukPkkThn, 115000);
      const extraPupukBln = isPrimeYield ? 0 : ((targetPupuk - a.cPupukPkkThn) * a.trees) / 12 + (a.areaHa * 75000);
      const extraTonYr = gainProd * a.areaHa;
      const extraNetCareYr = isPrimeYield ? 0 : (extraTonYr * 1000 * Math.max(0, a.hargaTbs - a.cPanenKg)) - (extraPupukBln * 12);
      let scoreCare = isPrimeYield ? 40 : (a.prodHaThn < 18 || a.cPupukPkkThn < 75000 ? 92 : 76);

      const cardCare = {
        key: 'care',
        score: scoreCare,
        tag: isPrimeYield ? 'Produktivitas Prima' : (a.prodHaThn < 18 ? 'Dampak Tercepat' : 'Optimalisasi Hasil'),
        tagClass: isPrimeYield ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800',
        title: '2. Tingkatkan Perawatan & Pemupukan',
        summary: isPrimeYield
          ? `Produktivitas Anda (${fmtNum(a.prodHaThn, 1)} Ton/Ha/thn) sudah prima. Fokuskan pada efisiensi biaya panen dan menekan brondolan tertinggal.`
          : `Meningkatkan dosis pemupukan berimbang dan sanitasi piringan dapat mendongkrak hasil dari ${fmtNum(a.prodHaThn, 1)} ke ~${fmtNum(targetProd, 1)} Ton/Ha/thn tanpa beli lahan baru.`,
        metrics: isPrimeYield
          ? [['Produktivitas Saat Ini', `${fmtNum(a.prodHaThn, 1)} Ton/Ha/thn`], ['Fokus', 'Efisiensi Biaya & Losses Panen']]
          : [
              ['Tambahan Biaya Rawat', `+${fmtRp(extraPupukBln)}/bln`],
              ['Proyeksi Kenaikan Panen', `+${fmtNum(extraTonYr, 1)} Ton TBS/thn`],
              ['Tambahan Laba Bersih', `+${fmtRp(Math.max(0, extraNetCareYr))}/thn`],
              ['Estimasi Balik Modal', '6–12 bulan (respon pemupukan)']
            ]
      };

      // JALUR 3: TAMBAH LAHAN BARU (EKSTENSIFIKASI)
      const kasBebas = Math.max(0, kasTersedia - a.targetEmergency);
      const dana12Bln = kasBebas + Math.max(0, a.netBln * 0.75 * 12);
      const mampuTambahHa12 = dana12Bln / hargaLahanHa;
      const bulanNabung1Ha = (a.netBln * 0.75) > 0 ? Math.max(0, Math.ceil((hargaLahanHa - kasBebas) / (a.netBln * 0.75))) : 999;
      const batasCicilanAman = Math.max(0, a.netBln * 0.35);
      const extraNet1HaYr = a.areaHa > 0 ? Math.max(0, (a.netBln / a.areaHa) * 12) : 0;
      const canExpandLand = a.rcRatio >= 1.25 && a.netBln > 0;
      let scoreLand = !canExpandLand ? 10 : (a.sisip === 0 && a.prodHaThn >= 19 ? 90 : (mampuTambahHa12 >= 1 ? 80 : 62));

      const cardLand = {
        key: 'land',
        score: scoreLand,
        tag: !canExpandLand ? 'Tunda Sementara' : (mampuTambahHa12 >= 1 ? 'Siap Ekspansi Tunai' : 'Rencana Menabung'),
        tagClass: !canExpandLand ? 'bg-rose-100 text-rose-800' : 'bg-emerald-100 text-emerald-800',
        title: '3. Tambah Lahan Baru (Ekstensifikasi)',
        summary: !canExpandLand
          ? 'Tunda Sementara — Sehatkan Arus Kas Utama Dulu. R/C Ratio di bawah 1,25x atau laba negatif berisiko mengganggu operasional kebun utama.'
          : `Setelah menyisihkan dana darurat 3x biaya tetap (${fmtRpCompact(a.targetEmergency)}), Anda dapat memperluas aset kebun secara aman baik tunai maupun pembiayaan terukur.`,
        metrics: [
          ['Daya Beli Tunai (12 Bln)', canExpandLand ? `${fmtNum(mampuTambahHa12, 2)} Ha` : '0,00 Ha (Tunda)'],
          ['Waktu Menabung +1 Ha', canExpandLand && bulanNabung1Ha < 180 ? `${bulanNabung1Ha} bulan` : 'Perlu perbaikan laba'],
          ['Batas Aman Cicilan (35%)', `${fmtRp(batasCicilanAman)}/bln`],
          ['Proyeksi Laba +1 Ha Baru', `+${fmtRp(extraNet1HaYr)}/thn`]
        ]
      };

      const sorted = [cardSisip, cardCare, cardLand].sort((x, y) => y.score - x.score);
      const top = sorted[0];

      // Priority #1 Banner
      let pTitle = top.title.replace(/^\d+\.\s*/, '');
      let pDesc = top.summary;
      let pImpact = top.metrics[1] ? `${top.metrics[1][0]}: ${top.metrics[1][1]}` : '';
      if (a.netBln <= 0) {
        pTitle = 'Prioritas #1: Perbaiki Efisiensi Biaya & Tingkatkan Produktivitas';
        pDesc = `Arus kas bulanan masih defisit (${fmtRp(a.netBln)}/bln) dengan HPP ${fmtRp(a.hppPerKg)}/kg. Tunda pembelian lahan baru dan fokus menekan biaya panen serta meningkatkan tonase panen.`;
        pImpact = `R/C Ratio: ${fmtNum(a.rcRatio, 2)}x`;
      }

      document.getElementById('expPriorityTitle').textContent = pTitle;
      document.getElementById('expPriorityDesc').textContent = pDesc;
      document.getElementById('expPriorityImpact').textContent = pImpact;

      a.priorityTitle = pTitle;
      a.priorityDesc = pDesc;
      a.cards = sorted;

      document.getElementById('expCardsGrid').innerHTML = sorted.map((c, idx) => `
        <article class="rounded-2xl p-5 border flex flex-col justify-between space-y-4 ${idx === 0 ? 'bg-[#FDF9F0] border-gold shadow-sm' : 'bg-cream border-creamLine'}">
          <div class="space-y-2">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[10px] font-bold uppercase tracking-wider text-sageMuted">Peringkat #${idx + 1}</span>
              <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold ${c.tagClass}">${c.tag}</span>
            </div>
            <h4 class="font-serif text-2xl text-sageDeep leading-snug">${c.title}</h4>
            <p class="text-xs text-sageMuted leading-relaxed">${c.summary}</p>
          </div>
          <div class="pt-3 border-t border-creamLine/80 space-y-1.5 text-[11px] tabular">
            ${c.metrics.map(([k, v]) => `<div class="flex items-center justify-between gap-2"><span class="text-sageMuted">${k}</span><strong class="text-sageDeep text-right">${v}</strong></div>`).join('')}
          </div>
        </article>
      `).join('');
    }

    function renderLandBalance() {
      const totHa = blocks.reduce((s, b) => s + getPolygonMetrics(b.polygon).ha, 0);
      const infra = Math.max(0, parseFloat(document.getElementById('balInfraHa').value) || 0);
      const hcv = Math.max(0, parseFloat(document.getElementById('balHcvHa').value) || 0);
      const eff = Math.max(0, totHa - infra - hcv);
      const pctEff = totHa > 0 ? (eff / totHa) * 100 : 0;
      document.getElementById('balEffectiveBadge').textContent = `Efektif: ${fmtNum(eff)} Ha`;
      document.getElementById('balEffectiveHa').textContent = `${fmtNum(eff)} Ha (${fmtNum(pctEff, 1)}%)`;
    }

    // =========================================================
    //  6. IMAGERY ACQUISITION (ORTHOPHOTO + AUTO SATELLITE STITCH)
    // =========================================================
    function setSimpleProgress(stepNum, state) {
      document.getElementById('aiProgressCard').classList.remove('hidden');
      const el = document.getElementById('prog-' + stepNum);
      if (!el) return;
      const dot = el.querySelector('span');
      if (state === 'done') {
        el.className = 'flex items-center gap-2 text-sageDeep font-medium';
        dot.className = 'w-2 h-2 rounded-full bg-emerald-500';
      } else if (state === 'active') {
        el.className = 'flex items-center gap-2 text-sageDeep font-semibold';
        dot.className = 'w-2 h-2 rounded-full bg-gold animate-pulse';
      } else if (state === 'error') {
        el.className = 'flex items-center gap-2 text-rose-700 font-semibold';
        dot.className = 'w-2 h-2 rounded-full bg-rose-500';
      } else {
        el.className = 'flex items-center gap-2 text-sageMuted';
        dot.className = 'w-2 h-2 rounded-full bg-creamLine';
      }
    }

    function showAiNotice(message, hint, actionsHtml) {
      document.getElementById('aiNoticeMessage').textContent = message;
      document.getElementById('aiNoticeHint').textContent = hint || '';
      document.getElementById('aiNoticeActions').innerHTML = actionsHtml || '';
      document.getElementById('aiNoticeCard').classList.remove('hidden');
    }
    function hideAiNotice() { document.getElementById('aiNoticeCard').classList.add('hidden'); }

    function mountOrthoOverlay() {
      if (!acquiredRaster || !map || !mapLoaded) return;
      const [[sLat, wLng], [nLat, eLng]] = acquiredRaster.boundsWGS84;
      const coords = [[wLng, nLat], [eLng, nLat], [eLng, sLat], [wLng, sLat]];
      const url = acquiredRaster.canvas.toDataURL('image/jpeg', 0.88);
      if (map.getLayer('ortho-layer')) map.removeLayer('ortho-layer');
      if (map.getSource('ortho-src')) map.removeSource('ortho-src');
      map.addSource('ortho-src', { type: 'image', url, coordinates: coords });
      map.addLayer({
        id: 'ortho-layer',
        type: 'raster',
        source: 'ortho-src',
        paint: { 'raster-opacity': parseFloat(document.getElementById('orthoOpacitySlider').value || '0.9') }
      }, 'blocks-fill');
      document.getElementById('orthoControlBar').classList.remove('hidden');
    }

    function setOrthoOpacity(v) {
      document.getElementById('orthoOpacityVal').textContent = `${Math.round(parseFloat(v) * 100)}%`;
      if (map && map.getLayer('ortho-layer')) map.setPaintProperty('ortho-layer', 'raster-opacity', parseFloat(v));
    }

    function zoomToOrtho() {
      if (map && acquiredRaster) {
        const [[s, w], [n, e]] = acquiredRaster.boundsWGS84;
        map.fitBounds([[w, s], [e, n]], { padding: 36, duration: 800 });
      }
    }

    function handleWorldFileUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const r = new FileReader();
      r.onload = ev => {
        const nums = ev.target.result.trim().split(/\s+/).map(Number);
        if (nums.length >= 6 && nums.every(n => !isNaN(n))) {
          pendingWorldParams = nums.slice(0, 6);
          reapplyWorldCrs();
          toast('World File berhasil dibaca.');
        } else {
          toast('Format World File tidak valid.');
        }
        e.target.value = '';
      };
      r.readAsText(file);
    }

    function reapplyWorldCrs() {
      if (!acquiredRaster || !pendingWorldParams) return;
      const crs = document.getElementById('crsSelect').value || 'EPSG:4326';
      const [A, , , E, C, F] = pendingWorldParams;
      const [wLng, nLat] = reprojectToWGS84(C, F, crs);
      const [eLng, sLat] = reprojectToWGS84(C + A * acquiredRaster.width, F + E * acquiredRaster.height, crs);
      acquiredRaster.crs = crs;
      acquiredRaster.boundsWGS84 = [[Math.min(sLat, nLat), Math.min(wLng, eLng)], [Math.max(sLat, nLat), Math.max(wLng, eLng)]];
      mountOrthoOverlay();
      auditAcquiredImagery(acquiredRaster);
    }

    function beginTwoPointCalibration() {
      if (!pendingCalibCanvas && acquiredRaster) {
        pendingCalibCanvas = acquiredRaster.canvas;
        pendingCalibName = acquiredRaster.source;
      }
      if (!pendingCalibCanvas) { toast('Unggah gambar udara PNG/JPEG terlebih dahulu.'); return; }
      calibClicks = [];
      closeAdvancedModal();
      setTool('calib');
      toast('Klik sudut kiri-atas (Barat-Laut) area gambar udara pada peta.');
    }

    async function handleOrthoUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      try {
        const canvas = document.createElement('canvas');
        let boundsWGS84 = null;
        let detectedCrs = document.getElementById('crsSelect').value || 'EPSG:4326';

        if (/\.tiff?$/i.test(file.name)) {
          if (typeof GeoTIFF === 'undefined') throw new Error('Pustaka GeoTIFF belum termuat.');
          const tiff = await GeoTIFF.fromArrayBuffer(await file.arrayBuffer());
          const image = await tiff.getImage();
          const w = image.getWidth(), h = image.getHeight();
          const rasters = await image.readRasters({ interleave: true });
          const spp = image.getSamplesPerPixel();
          canvas.width = w; canvas.height = h;
          const ctx = canvas.getContext('2d');
          const imgData = ctx.createImageData(w, h);
          for (let i = 0, p = 0; i < w * h; i++, p += 4) {
            imgData.data[p] = rasters[i * spp] ?? 0;
            imgData.data[p + 1] = rasters[i * spp + (spp > 1 ? 1 : 0)] ?? 0;
            imgData.data[p + 2] = rasters[i * spp + (spp > 2 ? 2 : 0)] ?? 0;
            imgData.data[p + 3] = 255;
          }
          ctx.putImageData(imgData, 0, 0);
          const gk = image.getGeoKeys ? image.getGeoKeys() : {};
          if (gk.ProjectedCSTypeGeoKey) detectedCrs = `EPSG:${gk.ProjectedCSTypeGeoKey}`;
          else if (gk.GeographicTypeGeoKey) detectedCrs = `EPSG:${gk.GeographicTypeGeoKey}`;
          const bbox = image.getBoundingBox();
          if (bbox && bbox.length === 4) {
            if (Math.abs(bbox[0]) <= 180 && Math.abs(bbox[1]) <= 90) {
              detectedCrs = 'EPSG:4326';
              boundsWGS84 = [[bbox[1], bbox[0]], [bbox[3], bbox[2]]];
            } else {
              const sw = reprojectToWGS84(bbox[0], bbox[1], detectedCrs);
              const ne = reprojectToWGS84(bbox[2], bbox[3], detectedCrs);
              boundsWGS84 = [[sw[1], sw[0]], [ne[1], ne[0]]];
            }
          }
        } else {
          const img = await new Promise((res, rej) => {
            const im = new Image(); im.onload = () => res(im); im.onerror = rej; im.src = URL.createObjectURL(file);
          });
          const sc = Math.min(1, 3072 / Math.max(img.width, img.height));
          canvas.width = Math.round(img.width * sc);
          canvas.height = Math.round(img.height * sc);
          canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
          pendingCalibCanvas = canvas;
          pendingCalibName = file.name;
        }

        if (!boundsWGS84 && pendingWorldParams) {
          const [A, , , E, C, F] = pendingWorldParams;
          const [wLng, nLat] = reprojectToWGS84(C, F, detectedCrs);
          const [eLng, sLat] = reprojectToWGS84(C + A * canvas.width, F + E * canvas.height, detectedCrs);
          boundsWGS84 = [[Math.min(sLat, nLat), Math.min(wLng, eLng)], [Math.max(sLat, nLat), Math.max(wLng, eLng)]];
        }

        if (!boundsWGS84) {
          beginTwoPointCalibration();
          return;
        }

        acquiredRaster = {
          canvas, width: canvas.width, height: canvas.height, crs: detectedCrs, boundsWGS84,
          gsdM: 0, source: file.name, date: new Date().toISOString().slice(0, 10), quality: null, isAutoSatellite: false
        };
        mountOrthoOverlay();
        auditAcquiredImagery(acquiredRaster);
        hideAiNotice();
        zoomToOrtho();
        toast('Orthophoto / Drone siap untuk deteksi AI.');
      } catch (err) {
        toast('Gambar udara belum dapat dibaca. Gunakan GeoTIFF, PNG, atau JPG.');
      } finally { e.target.value = ''; }
    }

    // Automatic Esri Satellite Tile Stitching for Active Block Polygon
    async function stitchEsriSatelliteForPolygon(poly) {
      const [w, s, e, n] = turf.bbox(turf.polygon([toTurfRing(poly)]));
      const lng2x = (lon, zm) => Math.floor(((lon + 180) / 360) * Math.pow(2, zm));
      const lat2y = (la, zm) => Math.floor(((1 - Math.log(Math.tan((la * Math.PI) / 180) + 1 / Math.cos((la * Math.PI) / 180)) / Math.PI) / 2) * Math.pow(2, zm));
      const x2lng = (x, zm) => (x / Math.pow(2, zm)) * 360 - 180;
      const y2lat = (y, zm) => (Math.atan(Math.sinh(Math.PI * (1 - (2 * y) / Math.pow(2, zm)))) * 180) / Math.PI;

      // Pick highest native zoom (Z18 or Z17) keeping stitched canvas <= 2048px
      let z = 18;
      let minX = lng2x(w, z), maxX = lng2x(e, z), minY = lat2y(n, z), maxY = lat2y(s, z);
      while (z > 15 && ((maxX - minX + 1) * 256 > 2048 || (maxY - minY + 1) * 256 > 2048)) {
        z--;
        minX = lng2x(w, z); maxX = lng2x(e, z); minY = lat2y(n, z); maxY = lat2y(s, z);
      }

      const cols = maxX - minX + 1;
      const rows = maxY - minY + 1;
      const canvas = document.createElement('canvas');
      canvas.width = cols * 256;
      canvas.height = rows * 256;
      const ctx = canvas.getContext('2d', { willReadFrequently: true });
      let loaded = 0;

      await Promise.all(Array.from({ length: rows * cols }, (_, idx) => new Promise(resolve => {
        const tx = minX + (idx % cols), ty = minY + Math.floor(idx / cols);
        const im = new Image();
        im.crossOrigin = 'anonymous';
        im.onload = () => { ctx.drawImage(im, (tx - minX) * 256, (ty - minY) * 256); loaded++; resolve(); };
        im.onerror = () => resolve();
        im.src = `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/${z}/${ty}/${tx}`;
      })));

      if (loaded === 0) return null;

      // Verify canvas is not CORS-tainted
      try { ctx.getImageData(0, 0, 1, 1); } catch (err) { return null; }

      const boundsWGS84 = [[y2lat(maxY + 1, z), x2lng(minX, z)], [y2lat(minY, z), x2lng(maxX + 1, z)]];
      return {
        canvas, width: canvas.width, height: canvas.height, crs: 'EPSG:3857', boundsWGS84,
        gsdM: 0, source: `Citra Satelit Esri (Z${z})`, date: new Date().toISOString().slice(0, 10),
        quality: null, isAutoSatellite: true, zoom: z, minX, minY, maxX, maxY
      };
    }

    function auditAcquiredImagery(raster) {
      if (!raster) return null;
      const [[s, w], [n, e]] = raster.boundsWGS84;
      const midLat = (s + n) / 2;
      const widthM = turf.distance(turf.point([w, midLat]), turf.point([e, midLat]), { units: 'kilometers' }) * 1000;
      const gsdM = widthM / Math.max(1, raster.width);
      raster.gsdM = gsdM;

      const sw = Math.min(256, raster.width), sh = Math.min(256, raster.height);
      const sc = document.createElement('canvas'); sc.width = sw; sc.height = sh;
      const sctx = sc.getContext('2d', { willReadFrequently: true });
      sctx.drawImage(raster.canvas, 0, 0, sw, sh);
      const d = sctx.getImageData(0, 0, sw, sh).data;
      let cloudPx = 0; const total = sw * sh; const gray = new Float32Array(total);
      for (let i = 0, p = 0; i < total; i++, p += 4) {
        const r = d[p], g = d[p + 1], b = d[p + 2];
        const lum = 0.299 * r + 0.587 * g + 0.114 * b;
        gray[i] = lum;
        const mx = Math.max(r, g, b), mn = Math.min(r, g, b);
        if (lum > 218 && (mx === 0 ? 0 : (mx - mn) / mx) < 0.17) cloudPx++;
      }
      const cloudPct = (cloudPx / total) * 100;
      let lSum = 0, lSq = 0, lCnt = 0;
      for (let y = 1; y < sh - 1; y++) {
        for (let x = 1; x < sw - 1; x++) {
          const k = y * sw + x;
          const lap = 4 * gray[k] - gray[k - 1] - gray[k + 1] - gray[k - sw] - gray[k + sw];
          lSum += lap; lSq += lap * lap; lCnt++;
        }
      }
      const lapVar = (lSq / Math.max(1, lCnt)) - Math.pow(lSum / Math.max(1, lCnt), 2);
      const plainQuality = (gsdM <= 0.20 && cloudPct < 20 && lapVar >= 14)
        ? 'Sangat Baik'
        : (gsdM <= 0.70 && cloudPct < 38 && lapVar >= 8 ? 'Baik / Memadai' : 'Kurang Jelas');

      raster.quality = { gsdM, cloudPct, lapVar, plainQuality };
      if (!raster.isAutoSatellite) {
        document.getElementById('simpleImageStatus').textContent = `${raster.source} · ${plainQuality} (${fmtNum(gsdM, 2)} m/px)`;
      }
      return raster.quality;
    }

    // =========================================================
    //  7. HIGH-ACCURACY CALIBRATED PALM CROWN CV ENGINE
    //     (Multi-Scale Separable DoG + Star-Canopy + Metric NMS)
    // =========================================================
    function setCvEngine(eng) {
      cvEngine = eng;
      ['dog', 'onnx', 'api'].forEach(k => {
        document.getElementById('cvPanel-' + k).classList.toggle('hidden', k !== eng);
        document.getElementById('cvBtn-' + k).className = k === eng
          ? 'py-1.5 rounded-full bg-sageDeep text-cream font-semibold'
          : 'py-1.5 rounded-full text-sageMuted';
      });
    }

    async function handleOnnxUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      if (typeof ort === 'undefined') { toast('ONNX Runtime Web belum termuat.'); return; }
      try {
        document.getElementById('onnxMetaBox').textContent = `Memuat bobot ${file.name}...`;
        onnxSession = await ort.InferenceSession.create(await file.arrayBuffer(), { executionProviders: ['wasm'] });
        onnxMeta = {
          name: file.name,
          sizeMb: (file.size / 1048576).toFixed(2),
          inName: onnxSession.inputNames[0] || 'images',
          outName: onnxSession.outputNames[0] || 'output0'
        };
        document.getElementById('onnxMetaBox').innerHTML = `<span class="text-emerald-700 font-semibold">Valid: ${onnxMeta.name} (${onnxMeta.sizeMb} MB)</span>`;
        setCvEngine('onnx');
        toast(`Model ONNX "${onnxMeta.name}" aktif.`);
      } catch (err) {
        onnxSession = null; onnxMeta = null;
        document.getElementById('onnxMetaBox').innerHTML = `<span class="text-rose-700">Gagal memuat ONNX: ${err.message}</span>`;
      } finally { e.target.value = ''; }
    }

    function gaussianBlurSeparable(src, w, h, sigma) {
      const radius = Math.max(1, Math.min(28, Math.ceil(sigma * 2.5)));
      const kernel = new Float32Array(radius * 2 + 1);
      let sum = 0;
      for (let i = -radius; i <= radius; i++) {
        const val = Math.exp(-(i * i) / (2 * sigma * sigma));
        kernel[i + radius] = val;
        sum += val;
      }
      for (let i = 0; i < kernel.length; i++) kernel[i] /= sum;

      const tmp = new Float32Array(w * h);
      const dst = new Float32Array(w * h);

      // Horizontal pass
      for (let y = 0; y < h; y++) {
        const row = y * w;
        for (let x = 0; x < w; x++) {
          let acc = 0;
          for (let k = -radius; k <= radius; k++) {
            const xx = Math.min(w - 1, Math.max(0, x + k));
            acc += src[row + xx] * kernel[k + radius];
          }
          tmp[row + x] = acc;
        }
      }
      // Vertical pass
      for (let y = 0; y < h; y++) {
        for (let x = 0; x < w; x++) {
          let acc = 0;
          for (let k = -radius; k <= radius; k++) {
            const yy = Math.min(h - 1, Math.max(0, y + k));
            acc += tmp[yy * w + x] * kernel[k + radius];
          }
          dst[y * w + x] = acc;
        }
      }
      return dst;
    }

    function runCalibratedDogCrownDetector(raster, poly, sensitivity) {
      const W = raster.width, H = raster.height;
      const gsd = Math.max(0.05, raster.gsdM || 0.55);
      const [[sLat, wLng], [nLat, eLng]] = raster.boundsWGS84;

      // Exact Polygon Raster Mask
      const maskCanvas = document.createElement('canvas');
      maskCanvas.width = W; maskCanvas.height = H;
      const mctx = maskCanvas.getContext('2d', { willReadFrequently: true });
      mctx.fillStyle = '#000'; mctx.fillRect(0, 0, W, H);
      mctx.fillStyle = '#fff';
      mctx.beginPath();
      poly.forEach(([la, ln], idx) => {
        const px = ((ln - wLng) / (eLng - wLng)) * W;
        const py = ((nLat - la) / (nLat - sLat)) * H;
        if (idx === 0) mctx.moveTo(px, py); else mctx.lineTo(px, py);
      });
      mctx.closePath();
      mctx.fill();
      const maskData = mctx.getImageData(0, 0, W, H).data;

      const ctx = raster.canvas.getContext('2d', { willReadFrequently: true });
      const rgba = ctx.getImageData(0, 0, W, H).data;

      // 1. Radiometric Palm Canopy Map (ExG + VARI + Luminance, rejecting clouds/bare soil/water)
      const veg = new Float32Array(W * H);
      const lumMap = new Float32Array(W * H);
      for (let i = 0, p = 0; i < W * H; i++, p += 4) {
        if (maskData[p] < 128) continue;
        const r = rgba[p] / 255, g = rgba[p + 1] / 255, b = rgba[p + 2] / 255;
        const lum = 0.299 * r + 0.587 * g + 0.114 * b;
        lumMap[i] = lum;
        const mx = Math.max(r, g, b), mn = Math.min(r, g, b);
        const sat = mx === 0 ? 0 : (mx - mn) / mx;
        // Reject clouds/roofs, bare soil/roads, and deep dark water
        if ((lum > 0.86 && sat < 0.18) || lum < 0.07 || r > g + 0.03) continue;

        const exg = Math.max(0, 2 * g - r - b);
        const vari = Math.max(0, (g - r) / (g + r - b + 0.02));
        veg[i] = (exg * 0.65 + Math.min(0.6, vari) * 0.35) * (0.45 + 0.55 * lum);
      }

      // 2. Multi-Scale Separable DoG calibrated to real oil palm crown diameter (~7-9m)
      const sigma1 = Math.min(12, Math.max(1.2, 1.85 / gsd));
      const sigma2 = Math.min(24, Math.max(2.5, 3.9 / gsd));
      const g1 = gaussianBlurSeparable(veg, W, H, sigma1);
      const g2 = gaussianBlurSeparable(veg, W, H, sigma2);

      const dog = new Float32Array(W * H);
      let dogMax = 0.0001;
      for (let i = 0; i < W * H; i++) {
        if (maskData[i * 4] < 128) continue;
        const val = g1[i] - g2[i];
        if (val > 0) {
          dog[i] = val;
          if (val > dogMax) dogMax = val;
        }
      }

      const sensCfg = {
        conservative: { dogRel: 0.22, minVeg: 0.048, minConf: 0.60 },
        balanced:     { dogRel: 0.15, minVeg: 0.036, minConf: 0.52 },
        sensitive:    { dogRel: 0.10, minVeg: 0.026, minConf: 0.45 }
      }[sensitivity || 'balanced'];

      const rShadow = Math.max(3, Math.round(4.1 / gsd));
      const rSpoke = Math.max(2, Math.round(2.3 / gsd));
      const peaks = [];

      // 3. Local Maximum Search + Radial Frond Star-Texture & Shadow-Ring Contrast Verification
      const margin = Math.max(2, Math.min(rShadow, 12));
      for (let y = margin; y < H - margin; y++) {
        for (let x = margin; x < W - margin; x++) {
          const idx = y * W + x;
          const v = dog[idx];
          if (v < dogMax * sensCfg.dogRel || veg[idx] < sensCfg.minVeg) continue;

          // 3x3 local maximum check
          if (
            v < dog[idx - 1] || v < dog[idx + 1] ||
            v < dog[idx - W] || v < dog[idx + W] ||
            v < dog[idx - W - 1] || v < dog[idx - W + 1] ||
            v < dog[idx + W - 1] || v < dog[idx + W + 1]
          ) continue;

          // Perimeter shadow-ring contrast at r ≈ 4.1m
          let ringSum = 0, ringCnt = 0;
          for (let a = 0; a < 8; a++) {
            const ang = (a * Math.PI) / 4;
            const rx = Math.round(x + Math.cos(ang) * rShadow);
            const ry = Math.round(y + Math.sin(ang) * rShadow);
            if (rx >= 0 && rx < W && ry >= 0 && ry < H) {
              ringSum += g1[ry * W + rx];
              ringCnt++;
            }
          }
          const ringMean = ringCnt ? ringSum / ringCnt : 0;
          const contrast = Math.max(0, (g1[idx] - ringMean) / Math.max(0.02, g1[idx]));

          // 12-spoke radial frond star-texture variance at r ≈ 2.3m
          const spokeVals = [];
          for (let s = 0; s < 12; s++) {
            const ang = (s * Math.PI) / 6;
            const sx = Math.round(x + Math.cos(ang) * rSpoke);
            const sy = Math.round(y + Math.sin(ang) * rSpoke);
            if (sx >= 0 && sx < W && sy >= 0 && sy < H) {
              spokeVals.push(lumMap[sy * W + sx]);
            }
          }
          const sMean = spokeVals.reduce((a, b) => a + b, 0) / Math.max(1, spokeVals.length);
          const sVar = spokeVals.reduce((a, b) => a + (b - sMean) * (b - sMean), 0) / Math.max(1, spokeVals.length);
          const starScore = Math.min(1, Math.sqrt(sVar) * 5.2);

          const normDog = Math.min(1, v / (dogMax * 0.65));
          const conf = Math.min(0.98, Math.max(0.40, 0.36 + normDog * 0.32 + contrast * 0.22 + starScore * 0.14));
          if (conf >= sensCfg.minConf) {
            peaks.push({ x, y, score: conf, confidence: conf });
          }
        }
      }

      // 4. Physical Metric NMS (r = 5.4 m / gsd) — prevents double counting without forcing a grid
      peaks.sort((a, b) => b.score - a.score);
      const nmsDistPx = Math.max(3, 5.4 / gsd);
      const nmsSq = nmsDistPx * nmsDistPx;
      const kept = [];
      for (const pk of peaks) {
        let dup = false;
        for (const k of kept) {
          const dx = pk.x - k.x, dy = pk.y - k.y;
          if (dx * dx + dy * dy < nmsSq) { dup = true; break; }
        }
        if (!dup) kept.push(pk);
      }
      return kept;
    }

    function applyBoxNms(boxes, iouThr) {
      boxes.sort((a, b) => b.confidence - a.confidence);
      const keep = [];
      const iou = (a, b) => {
        const ix1 = Math.max(a.x1, b.x1), iy1 = Math.max(a.y1, b.y1);
        const ix2 = Math.min(a.x2, b.x2), iy2 = Math.min(a.y2, b.y2);
        const inter = Math.max(0, ix2 - ix1) * Math.max(0, iy2 - iy1);
        const areaA = Math.max(1, (a.x2 - a.x1) * (a.y2 - a.y1));
        const areaB = Math.max(1, (b.x2 - b.x1) * (b.y2 - b.y1));
        return inter / (areaA + areaB - inter);
      };
      for (const b of boxes) {
        if (!keep.some(k => iou(k, b) > iouThr)) keep.push(b);
      }
      return keep;
    }

    function parseYoloTensor(output, confThr, offsetX, offsetY) {
      const dims = output.dims, data = output.data, out = [];
      if (dims.length === 3 && dims[1] < dims[2]) {
        const ch = dims[1], n = dims[2];
        for (let i = 0; i < n; i++) {
          let bestC = 0;
          for (let c = 4; c < ch; c++) bestC = Math.max(bestC, data[c * n + i]);
          if (bestC < confThr) continue;
          const cx = data[0 * n + i], cy = data[1 * n + i], w = data[2 * n + i], h = data[3 * n + i];
          out.push({ x1: offsetX + cx - w / 2, y1: offsetY + cy - h / 2, x2: offsetX + cx + w / 2, y2: offsetY + cy + h / 2, confidence: bestC });
        }
      } else if (dims.length === 3) {
        const n = dims[1], ch = dims[2];
        for (let i = 0; i < n; i++) {
          const base = i * ch;
          const conf = ch === 6 ? data[base + 4] : data[base + 4] * (data[base + 5] ?? 1);
          if (conf < confThr) continue;
          if (ch === 6) {
            out.push({ x1: offsetX + data[base], y1: offsetY + data[base + 1], x2: offsetX + data[base + 2], y2: offsetY + data[base + 3], confidence: conf });
          } else {
            const cx = data[base], cy = data[base + 1], w = data[base + 2], h = data[base + 3];
            out.push({ x1: offsetX + cx - w / 2, y1: offsetY + cy - h / 2, x2: offsetX + cx + w / 2, y2: offsetY + cy + h / 2, confidence: conf });
          }
        }
      }
      return out;
    }

    async function runAiDetectionPipeline() {
      [1, 2, 3, 4, 5].forEach(i => setSimpleProgress(i, 'idle'));
      hideAiNotice();
      document.getElementById('aiResultsCard').classList.add('hidden');
      const blk = getActiveBlock();

      // STEP 1: Memeriksa area kebun
      setSimpleProgress(1, 'active');
      if (blk.polygon.length < 3) {
        setSimpleProgress(1, 'error');
        showAiNotice(
          'Gambar batas kebun Anda di Globe 3D terlebih dahulu sebelum memulai deteksi.',
          'Klik tombol di bawah, lalu tandai sudut-sudut batas kebun Anda pada peta.',
          `<button type="button" onclick="hideAiNotice(); setTool('polygon');" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold">Mulai Gambar Batas Kebun</button>`
        );
        return;
      }
      setSimpleProgress(1, 'done');

      // STEP 2: Menyiapkan citra (Priority 1: Uploaded Orthophoto intersecting block; Priority 2: Auto Esri Satellite Stitch)
      setSimpleProgress(2, 'active');
      const btn = document.getElementById('btnRunAi');
      setButtonLoading(btn, true, 'Menganalisis Tajuk Sawit...');

      let workRaster = null;
      const polyFeat = turf.polygon([toTurfRing(blk.polygon)]);
      if (acquiredRaster && !acquiredRaster.isAutoSatellite) {
        const [[s, w], [n, e]] = acquiredRaster.boundsWGS84;
        if (turf.booleanIntersects(turf.bboxPolygon([w, s, e, n]), polyFeat)) {
          workRaster = acquiredRaster;
        }
      }
      if (!workRaster) {
        workRaster = await stitchEsriSatelliteForPolygon(blk.polygon);
      }
      if (!workRaster) {
        setButtonLoading(btn, false);
        setSimpleProgress(2, 'error');
        showAiNotice(
          'Citra satelit tidak dapat diambil saat ini. Silakan unggah gambar udara / orthophoto drone kebun Anda.',
          'Pastikan koneksi internet aktif atau unggah file GeoTIFF/PNG drone melalui tombol di atas.',
          `<button type="button" onclick="document.getElementById('simpleOrthoInput').click()" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold">Unggah Gambar Udara</button>`
        );
        return;
      }

      const q = auditAcquiredImagery(workRaster);
      if (q.plainQuality === 'Kurang Jelas') {
        setButtonLoading(btn, false);
        setSimpleProgress(2, 'error');
        showAiNotice(
          'Area kebun berhasil dipilih, tetapi kualitas gambar belum cukup jelas untuk mengenali setiap pohon. Silakan gunakan area lebih kecil atau unggah orthophoto drone.',
          `GSD terukur: ${fmtNum(q.gsdM, 2)} m/px · Tutupan awan: ${fmtNum(q.cloudPct, 0)}%.`,
          `<button type="button" onclick="document.getElementById('simpleOrthoInput').click()" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold">Unggah Orthophoto Drone</button>`
        );
        return;
      }
      setSimpleProgress(2, 'done');

      // STEP 3: Menganalisis pohon sawit
      setSimpleProgress(3, 'active');
      await new Promise(r => setTimeout(r, 30)); // allow UI repaint before compute
      let rawCentroids = [];
      let engineUsedLabel = 'Kalibrasi Tajuk Sawit CV (Multi-Skala DoG + Star-Canopy)';

      try {
        if (cvEngine === 'onnx' && onnxSession) {
          engineUsedLabel = `Deep Learning ONNX (${onnxMeta.name})`;
          const confThr = parseFloat(document.getElementById('aiConfInput').value) || 0.35;
          const iouThr = parseFloat(document.getElementById('aiIouInput').value) || 0.45;
          const TILE = 640, STRIDE = 512, W = workRaster.width, H = workRaster.height;
          const tiles = [];
          for (let y = 0; y < H; y += STRIDE) {
            for (let x = 0; x < W; x += STRIDE) {
              const tx = Math.min(x, Math.max(0, W - TILE)), ty = Math.min(y, Math.max(0, H - TILE));
              if (!tiles.some(t => t.x === tx && t.y === ty)) tiles.push({ x: tx, y: ty, w: Math.min(TILE, W - tx), h: Math.min(TILE, H - ty) });
            }
          }
          const tc = document.createElement('canvas'); tc.width = TILE; tc.height = TILE;
          const tctx = tc.getContext('2d', { willReadFrequently: true });
          const chw = new Float32Array(3 * TILE * TILE);
          const allBoxes = [];
          for (const t of tiles) {
            tctx.fillStyle = '#000'; tctx.fillRect(0, 0, TILE, TILE);
            tctx.drawImage(workRaster.canvas, t.x, t.y, t.w, t.h, 0, 0, t.w, t.h);
            const rgba = tctx.getImageData(0, 0, TILE, TILE).data;
            for (let p = 0; p < TILE * TILE; p++) {
              chw[p] = rgba[p * 4] / 255;
              chw[TILE * TILE + p] = rgba[p * 4 + 1] / 255;
              chw[2 * TILE * TILE + p] = rgba[p * 4 + 2] / 255;
            }
            const res = await onnxSession.run({ [onnxMeta.inName]: new ort.Tensor('float32', chw, [1, 3, TILE, TILE]) });
            const outT = res[onnxMeta.outName] || Object.values(res)[0];
            allBoxes.push(...parseYoloTensor(outT, confThr, t.x, t.y));
          }
          rawCentroids = applyBoxNms(allBoxes, iouThr).map(b => ({
            x: (b.x1 + b.x2) / 2, y: (b.y1 + b.y2) / 2, confidence: b.confidence
          }));
        } else if (cvEngine === 'api' && document.getElementById('restApiUrlInput').value.trim()) {
          engineUsedLabel = 'REST Inference API';
          const apiUrl = document.getElementById('restApiUrlInput').value.trim();
          const token = document.getElementById('restApiTokenInput').value.trim();
          const confThr = parseFloat(document.getElementById('aiConfInput').value) || 0.35;
          const headers = { 'Content-Type': 'application/json', ...(token ? { Authorization: `Bearer ${token}` } : {}) };
          const resp = await fetch(apiUrl, {
            method: 'POST', headers,
            body: JSON.stringify({ image_base64: workRaster.canvas.toDataURL('image/jpeg', 0.9), bounds_wgs84: workRaster.boundsWGS84, confidence_threshold: confThr })
          });
          if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
          const json = await resp.json();
          rawCentroids = (json.detections || json.predictions || []).map(d => ({
            x: Array.isArray(d.bbox) ? (d.bbox[0] + d.bbox[2]) / 2 : d.x,
            y: Array.isArray(d.bbox) ? (d.bbox[1] + d.bbox[3]) / 2 : d.y,
            confidence: d.confidence ?? d.score ?? 0.75
          })).filter(d => d.confidence >= confThr);
        } else {
          const sens = document.getElementById('aiSensitivitySelect').value || 'balanced';
          rawCentroids = runCalibratedDogCrownDetector(workRaster, blk.polygon, sens);
        }
        setSimpleProgress(3, 'done');

        // STEP 4: Menghitung hasil deteksi & konversi koordinat WGS84 presisi
        setSimpleProgress(4, 'active');
        const [[sLat, wLng], [nLat, eLng]] = workRaster.boundsWGS84;
        const cands = [];
        for (const pt of rawCentroids) {
          let lng, lat;
          if (workRaster.isAutoSatellite && workRaster.zoom != null) {
            // Exact Inverse Web Mercator from stitched tile pixel
            const txFloat = workRaster.minX + pt.x / 256;
            const tyFloat = workRaster.minY + pt.y / 256;
            const nPow = Math.pow(2, workRaster.zoom);
            lng = (txFloat / nPow) * 360 - 180;
            lat = (Math.atan(Math.sinh(Math.PI * (1 - (2 * tyFloat) / nPow))) * 180) / Math.PI;
          } else {
            lng = wLng + (pt.x / workRaster.width) * (eLng - wLng);
            lat = nLat - (pt.y / workRaster.height) * (nLat - sLat);
          }
          if (!turf.booleanPointInPolygon(turf.point([lng, lat]), polyFeat)) continue;
          cands.push({
            id: `AI-B${String(blk.id).padStart(2, '0')}-${String(cands.length + 1).padStart(3, '0')}`,
            blockId: blk.id, blockCode: blk.code, lat, lng, confidence: pt.confidence,
            productivity: 'unverified', source: workRaster.source, date: workRaster.date
          });
        }
        aiStaging = cands;
        setSimpleProgress(4, 'done');

        // STEP 5: Menyelesaikan pemetaan
        setSimpleProgress(5, 'active');
        renderSimpleResultsCard(workRaster, engineUsedLabel);
        renderAllWorkspace();
        setSimpleProgress(5, 'done');
        toast(`Deteksi selesai: ${cands.length} tajuk sawit teridentifikasi. Silakan periksa sebelum menyimpan.`);
      } catch (err) {
        setSimpleProgress(3, 'error');
        showAiNotice(
          'Proses deteksi tidak dapat diselesaikan.',
          `Detail: ${err.message}. Anda dapat mencoba ulang atau menandai pohon secara manual.`,
          `<button type="button" onclick="runAiDetectionPipeline()" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold">Ulangi Deteksi</button>`
        );
      } finally {
        setButtonLoading(btn, false);
      }
    }

    // =========================================================
    //  8. VERIFICATION WORKFLOW ("PERIKSA HASIL") & GROUND TRUTH
    // =========================================================
    function renderSimpleResultsCard(workRaster, engineLabel) {
      const card = document.getElementById('aiResultsCard');
      if (!aiStaging.length) {
        card.classList.add('hidden');
        showAiNotice(
          'Tidak ada tajuk pohon sawit yang terdeteksi di dalam area poligon.',
          'Coba ubah sensitivitas ke "Sensitif", periksa apakah batas kebun benar-benar berada di atas tajuk sawit, atau unggah orthophoto drone.',
          `<button type="button" onclick="document.getElementById('aiSensitivitySelect').value='sensitive'; runAiDetectionPipeline();" class="px-4 py-2 rounded-full bg-sageDeep text-cream font-semibold">Coba Mode Sensitif</button>`
        );
        return;
      }
      card.classList.remove('hidden');
      const blk = getActiveBlock();
      const ha = getPolygonMetrics(blk.polygon).ha;
      const needCheck = aiStaging.filter(d => d.confidence < 0.70).length;
      document.getElementById('resTotalDetected').textContent = `${aiStaging.length} pohon`;
      document.getElementById('resAreaAnalyzed').textContent = `${fmtNum(ha)} Ha`;
      document.getElementById('resNeedCheck').textContent = `${needCheck} pohon`;
      document.getElementById('resImageQuality').textContent = `${workRaster?.quality?.plainQuality || 'Memadai'} (${fmtNum(workRaster?.gsdM || 0, 2)} m/px)`;
      document.getElementById('resEngineNote').textContent = `Mesin: ${engineLabel} · Sumber: ${workRaster?.source || 'Satelit'}`;
    }

    function clearReviewMarker() {
      if (reviewDraggableMarker) { reviewDraggableMarker.remove(); reviewDraggableMarker = null; }
    }

    function startReviewMode() {
      if (!aiStaging.length) return;
      reviewMode = true;
      reviewIndex = 0;
      updateReviewBar();
    }
    function focusReviewAt(idx) {
      reviewMode = true;
      reviewIndex = Number(idx);
      if (activePopup) activePopup.remove();
      updateReviewBar();
    }
    function stepReview(delta) {
      if (!aiStaging.length) return;
      reviewIndex = (reviewIndex + delta + aiStaging.length) % aiStaging.length;
      updateReviewBar();
    }
    function markReviewItemOk() {
      if (!aiStaging[reviewIndex]) return;
      aiStaging[reviewIndex].confidence = Math.max(aiStaging[reviewIndex].confidence, 0.95);
      stepReview(1);
    }
    function deleteCurrentReviewItem() {
      if (!aiStaging[reviewIndex]) return;
      aiStaging.splice(reviewIndex, 1);
      if (!aiStaging.length) {
        closeReviewMode();
        document.getElementById('aiResultsCard').classList.add('hidden');
        renderAllWorkspace();
        return;
      }
      reviewIndex = Math.min(reviewIndex, aiStaging.length - 1);
      document.getElementById('resTotalDetected').textContent = `${aiStaging.length} pohon`;
      updateReviewBar();
    }
    function deleteStagingItem(id) {
      aiStaging = aiStaging.filter(x => x.id !== id);
      if (activePopup) activePopup.remove();
      if (!aiStaging.length) document.getElementById('aiResultsCard').classList.add('hidden');
      else document.getElementById('resTotalDetected').textContent = `${aiStaging.length} pohon`;
      renderAllWorkspace();
    }
    function closeReviewMode() {
      reviewMode = false;
      clearReviewMarker();
      document.getElementById('reviewBar').classList.add('hidden');
      renderMapVectors();
    }
    function updateReviewBar() {
      const bar = document.getElementById('reviewBar');
      const d = aiStaging[reviewIndex];
      if (!d) { closeReviewMode(); return; }
      bar.classList.remove('hidden');
      document.getElementById('reviewBarText').textContent = `Pohon ${reviewIndex + 1} dari ${aiStaging.length} · Keyakinan AI ${Math.round(d.confidence * 100)}% (geser penanda untuk koreksi)`;
      clearReviewMarker();
      if (map) {
        stopGlobeOrbit();
        map.flyTo({ center: [d.lng, d.lat], zoom: Math.max(map.getZoom(), 19), pitch: 15, duration: 650 });
        reviewDraggableMarker = new maplibregl.Marker({ color: '#C5A56A', draggable: true })
          .setLngLat([d.lng, d.lat])
          .addTo(map);
        reviewDraggableMarker.on('dragend', () => {
          const p = reviewDraggableMarker.getLngLat();
          d.lat = p.lat; d.lng = p.lng;
          renderMapVectors();
        });
      }
      renderMapVectors();
    }

    function confirmStagingToInventory() {
      if (!aiStaging.length) return;
      const blk = getActiveBlock();
      const count = aiStaging.length;
      aiStaging.forEach(d => {
        const permId = `DP-B${String(blk.id).padStart(2, '0')}-${String(blk.trees.length + 1).padStart(3, '0')}`;
        blk.trees.push({
          id: permId, lat: d.lat, lng: d.lng, confidence: d.confidence,
          productivity: 'unverified', source: d.source, date: d.date
        });
      });
      aiStaging = [];
      closeReviewMode();
      document.getElementById('aiResultsCard').classList.add('hidden');
      document.getElementById('aiProgressCard').classList.add('hidden');
      renderAllWorkspace();
      saveWorkspace();
      toast(`${count} pohon sawit berhasil disimpan ke ${blk.code}.`);
    }

    function handleGroundTruthEval(e) {
      const file = e.target.files[0];
      if (!file) return;
      const r = new FileReader();
      r.onload = ev => {
        try {
          const text = ev.target.result;
          const gt = [];
          if (/\.csv$/i.test(file.name)) {
            text.trim().split(/\r?\n/).slice(1).forEach(line => {
              const nums = line.split(',').map(c => Number(c.replace(/"/g, '').trim())).filter(n => !isNaN(n));
              const lat = nums.find(n => Math.abs(n) <= 90);
              const lng = nums.find(n => Math.abs(n) > 90 && Math.abs(n) <= 180) ?? nums[1];
              if (lat != null && lng != null) gt.push({ lat, lng });
            });
          } else {
            const gj = JSON.parse(text);
            (gj.features || []).forEach(f => {
              if (f.geometry?.type === 'Point') gt.push({ lat: f.geometry.coordinates[1], lng: f.geometry.coordinates[0] });
            });
          }
          if (!gt.length) throw new Error('Tidak ditemukan koordinat referensi.');
          const preds = aiStaging.length ? aiStaging : getActiveBlock().trees;
          if (!preds.length) throw new Error('Belum ada hasil deteksi atau titik pohon.');

          const radiusM = parseFloat(document.getElementById('evalRadiusInput').value) || 3.5;
          const used = new Set();
          let tp = 0;
          preds.forEach(pr => {
            const p1 = turf.point([pr.lng, pr.lat]);
            let bestIdx = -1, bestD = radiusM;
            gt.forEach((g, gi) => {
              if (used.has(gi)) return;
              const d = turf.distance(p1, turf.point([g.lng, g.lat]), { units: 'kilometers' }) * 1000;
              if (d <= bestD) { bestD = d; bestIdx = gi; }
            });
            if (bestIdx >= 0) { used.add(bestIdx); tp++; }
          });
          const fp = preds.length - tp, fn = gt.length - tp;
          const prec = preds.length ? (tp / preds.length) * 100 : 0;
          const rec = gt.length ? (tp / gt.length) * 100 : 0;
          const f1 = (prec + rec) > 0 ? (2 * prec * rec) / (prec + rec) : 0;

          document.getElementById('evTp').textContent = tp;
          document.getElementById('evFp').textContent = fp;
          document.getElementById('evFn').textContent = fn;
          document.getElementById('evPrec').textContent = `${fmtNum(prec, 1)}%`;
          document.getElementById('evRec').textContent = `${fmtNum(rec, 1)}%`;
          document.getElementById('evF1').textContent = `${fmtNum(f1, 1)}%`;
          toast(`Evaluasi selesai (F1: ${fmtNum(f1, 1)}%).`);
        } catch (err) {
          toast(`Gagal evaluasi: ${err.message}`);
        } finally { e.target.value = ''; }
      };
      r.readAsText(file);
    }

    // =========================================================
    //  9. PERSISTENCE, RESET & EXPORTS (PDF, GEOJSON, CSV, YOLO)
    // =========================================================
    function saveWorkspace() {
      try {
        const payload = {
          estateName: document.getElementById('estateNameInput').value,
          blocks, activeBlockId,
          balInfraHa: document.getElementById('balInfraHa').value,
          balHcvHa: document.getElementById('balHcvHa').value,
          cashCfg: {
            simAreaHa: document.getElementById('simAreaHa')?.value,
            simTreeCount: document.getElementById('simTreeCount')?.value,
            cfHargaTbs: document.getElementById('cfHargaTbs')?.value,
            cfProdHaThn: document.getElementById('cfProdHaThn')?.value,
            cfCostPupuk: document.getElementById('cfCostPupuk')?.value,
            cfCostGulma: document.getElementById('cfCostGulma')?.value,
            cfCostPanen: document.getElementById('cfCostPanen')?.value,
            cfCostJalan: document.getElementById('cfCostJalan')?.value,
            cfCostAdmin: document.getElementById('cfCostAdmin')?.value,
            expKasTersedia: document.getElementById('expKasTersedia')?.value,
            expBiayaSisip: document.getElementById('expBiayaSisip')?.value,
            expHargaLahan: document.getElementById('expHargaLahan')?.value,
            seasonMode
          }
        };
        localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
        document.getElementById('saveStateBadge').textContent = 'Tersimpan otomatis di perangkat';
      } catch (e) {}
    }

    function loadWorkspace() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const d = JSON.parse(raw);
        if (d.estateName) document.getElementById('estateNameInput').value = d.estateName;
        if (Array.isArray(d.blocks) && d.blocks.length) blocks = d.blocks;
        if (d.activeBlockId) activeBlockId = d.activeBlockId;
        if (d.balInfraHa != null) document.getElementById('balInfraHa').value = d.balInfraHa;
        if (d.balHcvHa != null) document.getElementById('balHcvHa').value = d.balHcvHa;
        if (d.cashCfg) {
          Object.entries(d.cashCfg).forEach(([k, v]) => {
            if (k === 'seasonMode') { seasonMode = v || 'stable'; return; }
            const el = document.getElementById(k);
            if (el && v != null) el.value = v;
          });
        }
      } catch (e) {}
    }

    function openResetModal() { openModalAnimated('resetModal'); }
    function closeResetModal() { closeModalAnimated('resetModal'); }
    function confirmResetWorkspace() {
      localStorage.removeItem(STORAGE_KEY);
      blocks = [{ id: 1, code: 'Blok 01', polygon: [], trees: [] }];
      activeBlockId = 1;
      aiStaging = [];
      acquiredRaster = null;
      closeReviewMode();
      if (map && map.getLayer('ortho-layer')) map.removeLayer('ortho-layer');
      if (map && map.getSource('ortho-src')) map.removeSource('ortho-src');
      document.getElementById('orthoControlBar').classList.add('hidden');
      document.getElementById('aiResultsCard').classList.add('hidden');
      document.getElementById('aiProgressCard').classList.add('hidden');
      hideAiNotice();
      document.getElementById('simpleImageStatus').textContent = 'Otomatis dari Satelit Globe 3D';
      document.getElementById('balInfraHa').value = 0;
      document.getElementById('balHcvHa').value = 0;
      closeResetModal();
      renderAllWorkspace();
      toast('Globe 3D dibersihkan. Siap memulai kebun baru.');
    }

    function downloadFile(content, filename, mime) {
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([content], { type: mime }));
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
    }

    function exportGeoJson() {
      const features = [];
      blocks.forEach(b => {
        if (b.polygon.length >= 3) {
          features.push({
            type: 'Feature',
            properties: { role: 'block', code: b.code, area_ha: Number(getPolygonMetrics(b.polygon).ha.toFixed(3)), trees: b.trees.length },
            geometry: { type: 'Polygon', coordinates: [toTurfRing(b.polygon)] }
          });
        }
        b.trees.forEach(t => {
          features.push({
            type: 'Feature',
            properties: { role: 'oil_palm', id: t.id, block: b.code, productivity: t.productivity, confidence: t.confidence, source: t.source },
            geometry: { type: 'Point', coordinates: [t.lng, t.lat] }
          });
        });
      });
      downloadFile(JSON.stringify({ type: 'FeatureCollection', features }, null, 2), 'DigiPalm_Export.geojson', 'application/geo+json');
      toast('GeoJSON berhasil diunduh.');
    }

    function exportCsv() {
      const lines = ['id_pohon,blok,latitude,longitude,status_produktivitas,confidence,sumber,tanggal'];
      blocks.forEach(b => b.trees.forEach(t => {
        lines.push(`"${t.id}","${b.code}",${t.lat.toFixed(6)},${t.lng.toFixed(6)},"${t.productivity}",${t.confidence ?? ''},"${t.source}","${t.date || ''}"`);
      }));
      downloadFile(lines.join('\n'), 'DigiPalm_Inventarisasi.csv', 'text/csv;charset=utf-8');
      toast('CSV inventarisasi berhasil diunduh.');
    }

    function exportYoloDataset() {
      if (!acquiredRaster) { toast('Unggah gambar udara terlebih dahulu untuk mengekspor anotasi YOLO.'); return; }
      const [[sLat, wLng], [nLat, eLng]] = acquiredRaster.boundsWGS84;
      const boxW = Math.min(0.2, (8.5 / Math.max(0.05, acquiredRaster.gsdM || 0.15)) / acquiredRaster.width);
      const boxH = Math.min(0.2, (8.5 / Math.max(0.05, acquiredRaster.gsdM || 0.15)) / acquiredRaster.height);
      const lines = [];
      blocks.forEach(b => b.trees.forEach(t => {
        const cx = (t.lng - wLng) / (eLng - wLng);
        const cy = (nLat - t.lat) / (nLat - sLat);
        if (cx >= 0 && cx <= 1 && cy >= 0 && cy <= 1) {
          lines.push(`0 ${cx.toFixed(6)} ${cy.toFixed(6)} ${boxW.toFixed(6)} ${boxH.toFixed(6)}`);
        }
      }));
      downloadFile(lines.join('\n'), 'DigiPalm_YOLO_Labels.txt', 'text/plain');
      downloadFile('oil_palm\n', 'classes.txt', 'text/plain');
      toast(`${lines.length} anotasi YOLO & classes.txt berhasil diekspor.`);
    }

    function exportPdfReport() {
      recalcCashflow();
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF('p', 'mm', 'a4');
      const estate = document.getElementById('estateNameInput').value || 'Kebun Kelapa Sawit';
      const a = lastCashAnalysis;

      doc.setFillColor(26, 47, 36);
      doc.rect(14, 12, 182, 24, 'F');
      doc.setTextColor(197, 165, 106);
      doc.setFontSize(8.5); doc.setFont('helvetica', 'bold');
      doc.text('DIGIPALM · LAPORAN PEMETAAN 3D, NERACA KAS & SARAN EKSPANSI', 18, 19);
      doc.setTextColor(247, 245, 239);
      doc.setFontSize(13);
      doc.text(estate, 18, 27);
      doc.setFontSize(8); doc.setFont('helvetica', 'normal');
      doc.text(`Dicetak: ${new Date().toLocaleString('id-ID')}  |  Acuan Regulasi: 143 pokok/Ha (9,0 m x 9,0 m)`, 18, 33);

      // 1. Ringkasan Geospasial & Blok
      doc.autoTable({
        startY: 42,
        head: [['Blok', 'Luas (Ha)', 'Populasi', 'Kapasitas', 'Jarak Rata-rata', 'Optimalitas', 'Est. Sisip']],
        body: blocks.map(b => {
          const ag = computeBlockAgronomy(b);
          return [b.code, fmtNum(ag.ha), ag.count, ag.cap, ag.avgDist ? `${fmtNum(ag.avgDist)} m` : '—', ag.optLabel, ag.sisip];
        }),
        headStyles: { fillColor: [26, 47, 36] },
        styles: { fontSize: 8.5 }
      });

      // 2. Ringkasan Neraca Kas & Analisis Ekonomi
      if (a) {
        doc.autoTable({
          startY: doc.lastAutoTable.finalY + 7,
          head: [['Ringkasan Neraca Kas & Efisiensi Ekonomi', 'Nilai / Bulan', 'Nilai / Tahun']],
          body: [
            ['Pendapatan Kotor (Omzet TBS)', fmtRp(a.revBln), fmtRp(a.revBln * 12)],
            ['Biaya Tetap Perawatan (Pupuk, Gulma, Jalan, Admin)', fmtRp(a.fixedCostBln), fmtRp(a.fixedCostBln * 12)],
            ['Biaya Variabel Panen & Angkut TBS', fmtRp(a.varCostBln), fmtRp(a.varCostBln * 12)],
            ['Arus Kas Bersih (Laba Bersih)', fmtRp(a.netBln), fmtRp(a.netBln * 12)],
            ['R/C Ratio & Margin Keuntungan', `${fmtNum(a.rcRatio, 2)}x`, `${fmtNum(a.marginPct, 1)}%`],
            ['Biaya Produksi (HPP / BEP Harga) & BEP Produksi', `${fmtRp(a.hppPerKg)}/kg`, `${fmtNum(a.bepTonBln, 2)} Ton/bln`]
          ],
          headStyles: { fillColor: [47, 74, 59] },
          styles: { fontSize: 8.2 }
        });

        // 3. Rekomendasi Strategi Ekspansi Prioritas
        doc.autoTable({
          startY: doc.lastAutoTable.finalY + 7,
          head: [['Peringkat & Jalur Ekspansi', 'Status', 'Ringkasan & Dampak Utama']],
          body: a.cards.map((c, idx) => [
            `#${idx + 1} ${c.title}`,
            c.tag,
            `${c.summary} (${c.metrics.map(([k, v]) => `${k}: ${v}`).join(' · ')})`
          ]),
          headStyles: { fillColor: [142, 113, 63] },
          styles: { fontSize: 7.8 }
        });
      }

      // 4. Daftar Koordinat Pohon Terverifikasi
      const allTrees = [];
      blocks.forEach(b => b.trees.forEach(t => allTrees.push([t.id, b.code, t.lat.toFixed(6), t.lng.toFixed(6), t.productivity, t.source])));
      if (allTrees.length) {
        doc.autoTable({
          startY: doc.lastAutoTable.finalY + 7,
          head: [['ID Pohon', 'Blok', 'Latitude', 'Longitude', 'Produktivitas', 'Sumber']],
          body: allTrees.slice(0, 120),
          headStyles: { fillColor: [26, 47, 36] },
          styles: { fontSize: 7.5 }
        });
      }

      doc.save(`DigiPalm_Laporan_${estate.replace(/[^a-zA-Z0-9]+/g, '_')}.pdf`);
      toast('Laporan PDF lengkap (Peta, Neraca Kas & Ekspansi) berhasil diunduh.');
    }

    // Boot
    window.addEventListener('DOMContentLoaded', () => {
      initProj4Indonesia();
      loadWorkspace();
      initPermanentAssetsAndImageFade();
      initScrollReveal();
      renderAllWorkspace();
    });
  </script>
</body>
</html>
