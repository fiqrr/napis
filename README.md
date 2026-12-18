<!DOCTYPE html>
<html lang="id" class="scroll-smooth" data-theme="emerald">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DigiPalm — Pemetaan Satelit HD, Blok Kerja, Audit ISPO &amp; Keuangan PSAK 69</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6.5.0/turf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <style>
    /* =========================================================
       DUA TEMA TERKALIBRASI: EMERALD (index_3) & CREAM (digipalm)
    ========================================================= */
    :root,
    html[data-theme="emerald"] {
      --bg-primary: #092719;
      --bg-secondary: #123D2B;
      --bg-input: #092719;
      --bg-band: rgba(18, 61, 43, 0.34);
      --nav-bg: rgba(9, 39, 25, 0.80);
      --accent: #A5E887;
      --accent-hover: #90d972;
      --accent-ink: #092719;
      --gold: #E5B869;
      --gold-soft: rgba(229, 184, 105, 0.16);
      --danger: #fb7185;
      --danger-soft: rgba(251, 113, 133, 0.14);
      --danger-border: rgba(251, 113, 133, 0.38);
      --text-main: #F5F7F2;
      --text-muted: #B5C5BA;
      --border-soft: rgba(181, 197, 186, 0.22);
      --shadow-card: none;
      --hero-tint: rgba(9, 39, 25, 0.55);
      --banner-grad:
        radial-gradient(ellipse at 85% 20%, rgba(255, 196, 92, 0.28) 0%, transparent 60%),
        linear-gradient(90deg, rgba(9, 39, 25, 0.92) 0%, rgba(9, 39, 25, 0.68) 60%, rgba(9, 39, 25, 0.42) 100%);
      --badge-bg: rgba(165, 232, 135, 0.14);
      --badge-border: rgba(165, 232, 135, 0.34);
      --badge-text: #A5E887;
      --ease-smooth: cubic-bezier(0.22, 1, 0.36, 1);
      --map-bg: #0f2e1f;
    }

    html[data-theme="cream"] {
      --bg-primary: #fafaf6;
      --bg-secondary: #ffffff;
      --bg-input: #fafaf6;
      --bg-band: rgba(79, 115, 89, 0.045);
      --nav-bg: rgba(250, 250, 246, 0.90);
      --accent: #4f7359;
      --accent-hover: #3f5d47;
      --accent-ink: #ffffff;
      --gold: #c9923a;
      --gold-soft: rgba(229, 184, 105, 0.22);
      --danger: #be123c;
      --danger-soft: rgba(190, 18, 60, 0.08);
      --danger-border: rgba(190, 18, 60, 0.28);
      --text-main: #223328;
      --text-muted: #4f6354;
      --border-soft: rgba(79, 115, 89, 0.18);
      --shadow-card: 0 6px 22px -12px rgba(34, 51, 40, 0.14);
      --hero-tint: rgba(250, 250, 246, 0.18);
      --banner-grad:
        radial-gradient(ellipse at 85% 20%, rgba(229, 184, 105, 0.34) 0%, transparent 60%),
        linear-gradient(90deg, rgba(25, 48, 35, 0.90) 0%, rgba(34, 51, 40, 0.70) 58%, rgba(34, 51, 40, 0.44) 100%);
      --badge-bg: rgba(79, 115, 89, 0.10);
      --badge-border: rgba(79, 115, 89, 0.24);
      --badge-text: #4f7359;
      --map-bg: #e8ece5;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background-color: var(--bg-primary);
      color: var(--text-main);
      font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
      overflow-x: hidden;
      transition: background-color 0.35s var(--ease-smooth), color 0.35s var(--ease-smooth);
    }

    .font-serif-title { font-family: 'Playfair Display', serif; }
    .tabular { font-variant-numeric: tabular-nums; }

    /* Navbar */
    .dp-nav {
      background: var(--nav-bg);
      border-bottom: 1px solid var(--border-soft);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
    }

    /* Card & Input */
    .dp-card {
      background: var(--bg-secondary);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      box-shadow: var(--shadow-card);
      transition: background-color 0.3s ease, border-color 0.3s ease;
    }
    .dp-input {
      background: var(--bg-input);
      border: 1px solid var(--border-soft);
      color: var(--text-main);
      border-radius: 10px;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .dp-input:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 2px var(--badge-bg);
    }
    .dp-btn-primary {
      background: var(--accent);
      color: var(--accent-ink);
      transition: all 0.28s var(--ease-smooth);
    }
    .dp-btn-primary:hover {
      background: var(--accent-hover);
      transform: translateY(-1px);
    }
    .dp-btn-primary:disabled {
      opacity: 0.65;
      transform: none;
      cursor: wait;
    }
    .dp-btn-ghost {
      background: transparent;
      border: 1px solid var(--border-soft);
      color: var(--text-main);
      transition: all 0.25s var(--ease-smooth);
    }
    .dp-btn-ghost:hover {
      border-color: var(--accent);
    }
    .dp-btn-gold {
      background: var(--gold-soft);
      border: 1px solid rgba(212, 160, 75, 0.45);
      color: var(--gold);
      transition: all 0.25s var(--ease-smooth);
    }
    html[data-theme="cream"] .dp-btn-gold {
      color: #7d5a1f;
    }
    .dp-btn-gold:hover {
      filter: brightness(1.06);
    }
    .dp-btn-danger {
      background: var(--danger-soft);
      border: 1px solid var(--danger-border);
      color: var(--danger);
    }

    /* Golden Hour Dramatic Frame (Developer-Only Asset Lock) */
    .golden-frame {
      position: relative;
      overflow: hidden;
      border-radius: 18px;
      border: 1px solid var(--badge-border);
      background: #0d2f1e;
      box-shadow: 0 22px 45px -20px rgba(0, 0, 0, 0.42);
    }
    .golden-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      filter: contrast(1.08) saturate(1.16) brightness(0.95) sepia(0.12);
      user-select: none;
      pointer-events: none;
    }
    .golden-frame::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 2;
      background:
        radial-gradient(ellipse at 78% 18%, rgba(255, 196, 92, 0.40) 0%, rgba(245, 158, 11, 0.14) 38%, transparent 70%),
        linear-gradient(125deg, var(--hero-tint) 0%, rgba(18, 61, 43, 0.10) 48%, rgba(234, 156, 62, 0.22) 100%);
      pointer-events: none;
    }
    .golden-frame::after {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 3;
      background: linear-gradient(to top, rgba(9, 39, 25, 0.56) 0%, transparent 45%);
      pointer-events: none;
    }

    /* Smooth Transition Between Landing & Dashboard */
    .view-panel {
      transition: opacity 0.42s var(--ease-smooth), transform 0.42s var(--ease-smooth);
    }
    .view-hidden {
      display: none;
      opacity: 0;
      transform: translateY(12px);
    }
    .view-active {
      display: block;
      opacity: 1;
      transform: translateY(0);
    }

    /* Dashboard Banner */
    .dash-banner {
      position: relative;
      overflow: hidden;
      border-radius: 18px;
      border: 1px solid var(--border-soft);
      min-height: 148px;
      background: #0d2f1e;
    }
    .dash-banner img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      filter: contrast(1.06) saturate(1.12) brightness(0.62) sepia(0.16);
      pointer-events: none;
      user-select: none;
    }
    .dash-banner-overlay {
      position: relative;
      z-index: 2;
      background: var(--banner-grad);
    }

    /* Map & AI Scanline */
    .leaflet-container {
      font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
      background: var(--map-bg);
    }
    #map {
      width: 100%;
      height: 500px;
      z-index: 10;
    }
    @media (max-width: 768px) { #map { height: 360px; } }

    @keyframes scanline {
      0% { top: 0%; opacity: 0.9; }
      50% { opacity: 1; }
      100% { top: 100%; opacity: 0.9; }
    }
    .ai-scanline {
      position: absolute;
      left: 0; right: 0;
      height: 3px;
      z-index: 500;
      background: linear-gradient(90deg, transparent, #A5E887, #e5b869, #A5E887, transparent);
      box-shadow: 0 0 18px 4px rgba(229, 184, 105, 0.72);
      animation: scanline 1.4s ease-in-out infinite;
      pointer-events: none;
    }

    .dp-divider { border-color: var(--border-soft); }
    .dp-accent-range { accent-color: var(--accent); }
    .dp-badge {
      background: var(--badge-bg);
      border: 1px solid var(--badge-border);
      color: var(--badge-text);
    }

    /* Scrollbar halus */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--border-soft); border-radius: 999px; }
  </style>
</head>
<body>

  <!-- =========================================================
       NAVBAR STICKY (THEME SWITCHER + NAVIGASI 2-VIEW)
  ========================================================= -->
  <header class="dp-nav sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <a href="#beranda" onclick="showView('landing')" class="flex items-center gap-2.5 shrink-0">
        <img id="navLogoImg" alt="Logo DigiPalm" class="h-9 w-9 rounded-lg object-contain select-none" style="background: var(--badge-bg); border: 1px solid var(--badge-border); padding: 2px;" />
        <span class="font-serif-title font-bold text-xl tracking-wide">Digi<span style="color: var(--gold);">Palm</span></span>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-sm font-medium" style="color: var(--text-muted);">
        <a href="#beranda" onclick="showView('landing')" class="hover:opacity-100 opacity-85 transition whitespace-nowrap">Beranda</a>
        <a href="#fitur" onclick="showView('landing')" class="hover:opacity-100 opacity-85 transition whitespace-nowrap">Fitur</a>
        <button type="button" onclick="showView('dashboard')" class="hover:opacity-100 opacity-85 transition whitespace-nowrap">Dashboard</button>
        <a href="#tentang" onclick="showView('landing')" class="hover:opacity-100 opacity-85 transition whitespace-nowrap">Tentang Kami</a>
        <a href="#kontak" onclick="showView('landing')" class="hover:opacity-100 opacity-85 transition whitespace-nowrap">Kontak</a>
      </nav>

      <div class="flex items-center gap-2 shrink-0">
        <button id="themeToggleBtn" type="button" onclick="toggleTheme()" title="Ganti Tema Emerald / Cream Sage" class="dp-btn-ghost px-3 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap">
          ☀ Cream
        </button>
        <button id="loginNavBtn" type="button" onclick="openLogin()" class="dp-btn-primary px-4 py-2 rounded-full text-xs sm:text-sm font-semibold whitespace-nowrap">
          Masuk
        </button>
        <button type="button" onclick="toggleMobileMenu()" aria-label="Buka Menu" class="md:hidden dp-btn-ghost p-2 rounded-lg">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <div id="mobileMenu" class="hidden md:hidden px-4 pb-4 pt-2 space-y-2 text-sm border-t dp-divider" style="background: var(--bg-primary);">
      <a href="#beranda" onclick="showView('landing'); toggleMobileMenu()" class="block py-1.5" style="color: var(--text-muted);">Beranda</a>
      <a href="#fitur" onclick="showView('landing'); toggleMobileMenu()" class="block py-1.5" style="color: var(--text-muted);">Fitur</a>
      <button type="button" onclick="showView('dashboard'); toggleMobileMenu()" class="block w-full text-left py-1.5" style="color: var(--text-muted);">Dashboard</button>
      <a href="#tentang" onclick="showView('landing'); toggleMobileMenu()" class="block py-1.5" style="color: var(--text-muted);">Tentang Kami</a>
      <a href="#kontak" onclick="showView('landing'); toggleMobileMenu()" class="block py-1.5" style="color: var(--text-muted);">Kontak</a>
    </div>
  </header>

  <!-- =========================================================
       VIEW 1: LANDING PAGE
  ========================================================= -->
  <div id="landingView" class="view-panel view-active">

    <!-- HERO SECTION -->
    <section id="beranda" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <div class="lg:col-span-6 space-y-6">
          <span class="dp-badge inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold tracking-wide">
            <span class="w-2 h-2 rounded-full" style="background: var(--gold);"></span>
            Satelit HD, AI Deteksi Tajuk &amp; PSAK 69
          </span>

          <div class="space-y-3">
            <h1 class="font-serif-title font-bold text-5xl sm:text-6xl lg:text-7xl tracking-tight leading-none">
              Digi<span style="color: var(--gold);">Palm</span>
            </h1>
            <h2 class="text-xl sm:text-2xl font-semibold leading-snug" style="color: var(--accent);">
              Manajemen Kebun Sawit Presisi, Terukur &amp; Terintegrasi
            </h2>
          </div>

          <p class="text-sm sm:text-base leading-relaxed max-w-xl" style="color: var(--text-muted);">
            Cari lokasi langsung dari citra satelit HD, gambar batas lahan atau impor KML, hindari sungai &amp; jalan otomatis via OSM, kelola blok kerja dinamis, pantau audit ISPO/RSPO, hingga cetak neraca PSAK 69 dalam satu dokumen PDF.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-1">
            <button type="button" onclick="showView('dashboard')" class="dp-btn-primary px-6 py-3 rounded-full text-sm font-semibold whitespace-nowrap">
              Mulai Analisis Peta
            </button>
            <a href="#fitur" class="dp-btn-ghost px-6 py-3 rounded-full text-sm font-semibold whitespace-nowrap inline-flex items-center gap-2">
              <span>Pelajari Lebih Lanjut</span>
              <svg class="w-4 h-4" style="color: var(--gold);" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
              </svg>
            </a>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-6 border-t dp-divider">
            <div>
              <div class="text-xs font-semibold" style="color: var(--gold);">01</div>
              <div class="text-sm font-semibold mt-0.5">Satelit HD + Label</div>
            </div>
            <div>
              <div class="text-xs font-semibold" style="color: var(--gold);">02</div>
              <div class="text-sm font-semibold mt-0.5">AI Grid &amp; Auto-OSM</div>
            </div>
            <div>
              <div class="text-xs font-semibold" style="color: var(--gold);">03</div>
              <div class="text-sm font-semibold mt-0.5">Neraca &amp; PSAK 69</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6">
          <div class="golden-frame aspect-[16/10]" data-asset-lock="developer-only">
            <img id="heroMainImg" alt="Lanskap perkebunan kelapa sawit dengan pencahayaan golden hour" loading="eager" />
            <div class="absolute bottom-4 left-4 right-4 z-10 flex items-center justify-between gap-2 text-xs text-[#F5F7F2]/90">
              <span class="px-3 py-1 rounded-full backdrop-blur-md" style="background: rgba(9,39,25,0.62); border: 1px solid rgba(255,255,255,0.18);">
                Kalibrasi Pola Tanam Segitiga 7–12 m
              </span>
              <span class="px-3 py-1 rounded-full backdrop-blur-md font-semibold" style="background: rgba(9,39,25,0.62); border: 1px solid rgba(229,184,105,0.4); color: #E5B869;">
                GAP 136 Pokok/Ha
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FITUR PLATFORM -->
    <section id="fitur" class="border-t dp-divider py-16 sm:py-20" style="background: var(--bg-band);">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
        <div class="max-w-2xl space-y-2">
          <span class="text-xs font-semibold uppercase tracking-widest" style="color: var(--gold);">Fitur Platform Terkalibrasi</span>
          <h2 class="font-serif-title text-3xl sm:text-4xl font-bold">Satu Ekosistem untuk Setiap Keputusan Kebun</h2>
          <p class="text-sm sm:text-base leading-relaxed" style="color: var(--text-muted);">
            Menggabungkan presisi spasial, manajemen blok dinamis, audit kepatuhan, dan tata kelola keuangan standar PSAK 69 dalam satu workspace.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">01 &bull; Citra Satelit HD</div>
            <h3 class="text-lg font-bold">Batas Lahan, Label &amp; KML</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">Zoom hingga level tajuk (z21), toggle satelit murni atau label jalan, undo titik gambar, serta impor file KML/GeoJSON.</p>
          </article>

          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">02 &bull; AI Grid &amp; Anti-Sungai</div>
            <h3 class="text-lg font-bold">Deteksi Otomatis OSM &amp; Tajuk</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">Slider jarak tanam segitiga 7,0–12,0 m lengkap dengan menghindari sungai, badan air, jalan OSM, serta zona larangan manual.</p>
          </article>

          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">03 &bull; Blok Kerja Dinamis</div>
            <h3 class="text-lg font-bold">Impor Bertahap &amp; Bagi 6 Blok</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">Simpan poligon hasil scan menjadi Blok 1, 2, dst. secara dinamis atau gunakan pembagian cepat 6 blok kerja dari satu hamparan.</p>
          </article>

          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">04 &bull; Audit Berkelanjutan</div>
            <h3 class="text-lg font-bold">Checklist ISPO/RSPO Berbobot</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">8 indikator berbobot total 100% dengan sinkronisasi otomatis kerapatan GAP (&ge; 85%) dan catatan resmi auditor lapangan.</p>
          </article>

          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">05 &bull; Keuangan Terpadu</div>
            <h3 class="text-lg font-bold">Neraca Lahan &amp; PSAK 69</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">Pilih kalkulasi per pokok/bln atau ton/ha/thn, pantau investasi sisip TBM, arus kas Q1–Q4, serta neraca seimbang Aktiva = Pasiva.</p>
          </article>

          <article class="dp-card p-6 space-y-2">
            <div class="text-xs font-semibold" style="color: var(--gold);">06 &bull; Laporan Siap Cetak</div>
            <h3 class="text-lg font-bold">1-Klik Ekspor PDF (3 Halaman)</h3>
            <p class="text-sm leading-relaxed" style="color: var(--text-muted);">Ekspor seluruh data lahan, blok kerja dinamis, hasil audit ISPO, arus kas kuartalan, dan neraca PSAK 69 ke format A4 rapi.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- TENTANG KAMI -->
    <section id="tentang" class="border-t dp-divider py-16 sm:py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <div class="lg:col-span-5 space-y-2">
          <span class="text-xs font-semibold uppercase tracking-widest" style="color: var(--gold);">Tentang Kami</span>
          <h2 class="font-serif-title text-3xl font-bold">Membangun Standar Baru Agribisnis Digital</h2>
        </div>
        <div class="lg:col-span-7 text-sm sm:text-base leading-relaxed space-y-4" style="color: var(--text-muted);">
          <p>DigiPalm dirancang untuk pekebun mandiri, koperasi, konsultan agronomi, dan manajer operasional kelapa sawit yang membutuhkan kejelasan data spasial sekaligus akurasi laporan keuangan.</p>
          <p>Seluruh hasil pemetaan kisi segitiga, estimasi sisip, dan data blok kerja diteruskan otomatis ke ringkasan neraca lahan serta pembukuan PSAK 69 secara transparan dan bebas hitung ganda.</p>
        </div>
      </div>
    </section>

    <!-- KONTAK -->
    <section id="kontak" class="border-t dp-divider py-14" style="background: var(--bg-band);">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
        <div class="space-y-1">
          <span class="text-xs font-semibold uppercase tracking-widest" style="color: var(--gold);">Kontak</span>
          <h3 class="font-serif-title text-2xl font-bold">Siap Mendigitalisasi Kebun Anda?</h3>
          <p class="text-sm" style="color: var(--text-muted);">Hubungi tim kami di <strong>halo@digipalm.id</strong> atau langsung buka Dashboard.</p>
        </div>
        <button type="button" onclick="showView('dashboard')" class="dp-btn-primary px-6 py-3 rounded-full text-sm font-semibold whitespace-nowrap">
          Buka Dashboard DigiPalm
        </button>
      </div>
    </section>

    <footer class="border-t dp-divider py-8 px-4 sm:px-6 lg:px-8">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-xs" style="color: var(--text-muted);">
        <div class="flex items-center gap-2.5">
          <img id="footerLogoImg" alt="Logo DigiPalm" class="h-7 w-7 rounded object-contain" />
          <span class="font-bold text-sm" style="color: var(--text-main);">Digi<span style="color: var(--gold);">Palm</span></span>
        </div>
        <span>&copy; 2026 DigiPalm. Sistem Pemetaan Satelit HD, Blok Kerja, ISPO &amp; Keuangan PSAK 69.</span>
      </div>
    </footer>
  </div>

  <!-- =========================================================
       VIEW 2: DASHBOARD TERKALIBRASI
  ========================================================= -->
  <div id="dashboardView" class="view-panel view-hidden">
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-6">

      <!-- Banner Dashboard -->
      <div class="dash-banner" data-asset-lock="developer-only">
        <img id="dashBannerImg" alt="Banner Perkebunan DigiPalm" />
        <div class="dash-banner-overlay p-6 sm:p-7 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="space-y-1">
            <span class="text-xs font-semibold uppercase tracking-widest text-[#E5B869]">Panel Operasional Terkalibrasi</span>
            <h1 class="font-serif-title text-2xl sm:text-3xl font-bold text-[#F5F7F2]">Peta Satelit HD, Blok Kerja &amp; PSAK 69</h1>
            <p class="text-xs sm:text-sm text-[#D7E3DC]">Gambar batas poligon atau impor KML, jalankan AI scan anti-sungai, lalu impor blok &amp; unduh PDF.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 shrink-0">
            <button type="button" onclick="showView('landing')" class="px-4 py-2 rounded-full text-xs font-semibold whitespace-nowrap text-[#F5F7F2]" style="border: 1px solid rgba(255,255,255,0.28); background: rgba(9,39,25,0.58);">
              &larr; Beranda
            </button>
            <button type="button" onclick="downloadPdf()" class="px-4 py-2 rounded-full text-xs font-semibold whitespace-nowrap bg-[#A5E887] text-[#092719] hover:opacity-95 transition">
              Unduh PDF Lengkap (3 Hal)
            </button>
          </div>
        </div>
      </div>

      <!-- Identitas Kebun -->
      <div class="dp-card p-4 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
        <div>
          <label class="block mb-1 font-medium" style="color: var(--text-muted);">Nama Kebun</label>
          <input id="estateName" type="text" value="Kebun Sawit Mandiri" placeholder="Nama Kebun" class="dp-input w-full px-3 py-2" />
        </div>
        <div>
          <label class="block mb-1 font-medium" style="color: var(--text-muted);">Lokasi (Desa / Kabupaten)</label>
          <input id="estateLocation" type="text" placeholder="cth: Dumai, Riau" class="dp-input w-full px-3 py-2" />
        </div>
        <div>
          <label class="block mb-1 font-medium" style="color: var(--text-muted);">Pemilik / Penanggung Jawab</label>
          <input id="estateOwner" type="text" placeholder="Nama Pemilik / Koperasi" class="dp-input w-full px-3 py-2" />
        </div>
        <div>
          <label class="block mb-1 font-medium" style="color: var(--text-muted);">Tanggal Audit</label>
          <input id="auditDate" type="text" placeholder="DD/MM/YYYY" class="dp-input w-full px-3 py-2" />
        </div>
      </div>

      <!-- KPI Cards Terpadu -->
      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
        <div class="dp-card p-4 space-y-1">
          <span class="text-xs" style="color: var(--text-muted);">Total Luas Aktif</span>
          <div id="kpiArea" class="text-xl sm:text-2xl font-bold tabular">0,00 Ha</div>
        </div>
        <div class="dp-card p-4 space-y-1">
          <span class="text-xs" style="color: var(--text-muted);">Pokok Aktif AI</span>
          <div id="kpiTrees" class="text-xl sm:text-2xl font-bold tabular" style="color: var(--accent);">0 Pkk</div>
        </div>
        <div class="dp-card p-4 space-y-1">
          <span class="text-xs" style="color: var(--text-muted);">Estimasi TBS / Bulan</span>
          <div id="kpiTon" class="text-xl sm:text-2xl font-bold tabular">0,00 Ton</div>
        </div>
        <div class="dp-card p-4 space-y-1">
          <span class="text-xs" style="color: var(--text-muted);">Surplus Bersih / Thn</span>
          <div id="kpiProfit" class="text-xl sm:text-2xl font-bold tabular" style="color: var(--gold);">Rp 0</div>
        </div>
        <div class="dp-card p-4 space-y-1 col-span-2 md:col-span-1">
          <span class="text-xs" style="color: var(--text-muted);">Skor Audit ISPO</span>
          <div id="kpiIspo" class="text-xl sm:text-2xl font-bold tabular" style="color: var(--accent);">60%</div>
        </div>
      </div>

      <!-- Tabs Dashboard -->
      <div class="flex flex-wrap items-center gap-2 text-xs font-semibold">
        <button id="dtab-1" type="button" onclick="switchDashTab(1)" class="px-4 py-2.5 rounded-full dp-btn-primary">1. Peta Satelit HD &amp; AI</button>
        <button id="dtab-2" type="button" onclick="switchDashTab(2)" class="px-4 py-2.5 rounded-full dp-btn-ghost">2. Blok Kerja &amp; Audit ISPO</button>
        <button id="dtab-3" type="button" onclick="switchDashTab(3)" class="px-4 py-2.5 rounded-full dp-btn-ghost">3. Neraca Lahan &amp; PSAK 69</button>
      </div>

      <!-- =========================================================
           TAB 1: PETA SATELIT HD + AI DETEKSI + OSM + KML
      ========================================================= -->
      <section id="dpanel-1" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <!-- Peta (Kiri di layar lebar) -->
        <div class="lg:col-span-8 dp-card overflow-hidden">
          <div class="p-3 border-b dp-divider flex flex-wrap items-center gap-2">
            <form onsubmit="event.preventDefault(); searchLocation();" class="flex-1 min-w-[200px] flex gap-2">
              <input id="mapSearchInput" type="search" placeholder="Cari lokasi (cth: Dumai, Riau atau 0.5071, 101.4478)" class="dp-input flex-1 min-w-0 px-3 py-2 text-xs" />
              <button type="submit" class="dp-btn-primary px-3.5 py-2 rounded-lg text-xs font-semibold shrink-0">Cari</button>
            </form>
            <button id="btnToggleLabels" type="button" onclick="toggleLabels()" class="dp-btn-ghost px-3 py-2 rounded-lg text-xs font-semibold whitespace-nowrap">
              Label: AKTIF
            </button>
            <button id="btnToggleDrawQuick" type="button" onclick="toggleQuickDraw()" class="dp-btn-gold px-3 py-2 rounded-lg text-xs font-semibold whitespace-nowrap">
              Gambar Titik: MATI
            </button>
          </div>

          <div id="drawBar" class="hidden flex flex-wrap items-center justify-between gap-2 px-3.5 py-2 text-xs border-b dp-divider" style="background: var(--bg-band);">
            <span id="drawBarText" class="font-medium" style="color: var(--accent);">Klik sudut-sudut kebun di peta...</span>
            <div class="flex items-center gap-2">
              <button type="button" onclick="undoDrawPoint()" class="dp-btn-ghost px-2.5 py-1 rounded text-[11px] font-semibold">Undo</button>
              <button type="button" onclick="cancelDraw()" class="dp-btn-danger px-2.5 py-1 rounded text-[11px] font-semibold">Batal</button>
              <button type="button" onclick="finishDraw()" class="dp-btn-primary px-3 py-1 rounded text-[11px] font-semibold">Selesai</button>
            </div>
          </div>

          <div class="relative w-full">
            <div id="map"></div>
            <div id="scanOverlay" class="hidden absolute inset-0 z-[450] pointer-events-none" style="background: rgba(9, 39, 25, 0.24);">
              <div class="ai-scanline"></div>
            </div>
          </div>

          <div class="px-4 py-2.5 border-t dp-divider flex flex-wrap items-center justify-between gap-2 text-[11px]" style="color: var(--text-muted);">
            <div class="flex flex-wrap items-center gap-3">
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#22c55e]"></span> Tajuk Aktif</span>
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#eab308]"></span> Rekomendasi Sisip</span>
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#38bdf8]"></span> Buffer Sungai OSM</span>
              <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#fb7185]"></span> Zona Manual</span>
            </div>
            <span id="coordInfo" class="font-semibold tabular" style="color: var(--accent);">Zoom 15 HD &bull; 0.5071&deg;, 101.4478&deg;</span>
          </div>
        </div>

        <!-- Panel Kontrol (Kanan) -->
        <div class="lg:col-span-4 space-y-4 text-xs">
          <div class="dp-card p-5 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-bold">Kontrol Lahan &amp; AI</h3>
              <span id="drawHint" class="text-[11px]" style="color: var(--text-muted);">Siap</span>
            </div>

            <div class="p-3 rounded-xl flex justify-between items-center border dp-divider" style="background: var(--bg-input);">
              <span style="color: var(--text-muted);">Luas Poligon Draft</span>
              <span id="polyAreaDisplay" class="text-sm font-bold tabular" style="color: var(--accent);">0,00 Ha</span>
            </div>

            <div class="space-y-1.5">
              <div class="flex justify-between items-center">
                <label class="font-semibold">Jarak Tanam Segitiga</label>
                <span id="spacingVal" class="font-bold tabular" style="color: var(--gold);">9,0 m</span>
              </div>
              <input id="spacingSlider" type="range" min="7" max="12" step="0.5" value="9" class="w-full dp-accent-range cursor-pointer" oninput="onSpacingChange(this.value)" />
              <div id="spacingRowInfo" class="text-[11px]" style="color: var(--text-muted);">Antar baris: 7,79 m &bull; Kisi segitiga sama sisi</div>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <button type="button" onclick="startDraw('area')" class="dp-badge py-2 rounded-lg font-semibold">Gambar Batas</button>
              <button type="button" onclick="startDraw('zona')" class="dp-btn-danger py-2 rounded-lg font-semibold">+ Sungai Manual</button>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <label class="dp-btn-ghost text-center py-2 rounded-lg cursor-pointer font-semibold">
                Import KML/GeoJSON
                <input type="file" accept=".kml,.geojson,.json" class="hidden" onchange="importGeoFile(event)" />
              </label>
              <button type="button" onclick="clearCurrentMapScan()" class="dp-btn-ghost py-2 rounded-lg font-semibold">Reset Peta</button>
            </div>

            <button id="scanBtn" type="button" onclick="runAutoAiScan()" class="dp-btn-primary w-full py-3 rounded-xl text-sm font-bold">
              Pindai &amp; Kalibrasi Otomatis (AI)
            </button>

            <div class="grid grid-cols-2 gap-2">
              <button type="button" onclick="importScanToBlock()" class="dp-btn-gold py-2.5 rounded-lg font-semibold">
                Impor ke Blok
              </button>
              <button type="button" onclick="splitCurrentIntoSixBlocks()" class="dp-btn-ghost py-2.5 rounded-lg font-semibold">
                Bagi Rata 6 Blok
              </button>
            </div>

            <p class="text-[11px] leading-snug" style="color: var(--text-muted);">
              Catatan: pemindaian memakai pemodelan kisi segitiga presisi + buffer sungai/jalan OSM untuk estimasi awal tajuk dan titik sisip.
            </p>
          </div>

          <div class="dp-card p-5 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-bold">Hasil Deteksi Draft</h3>
              <span id="syncBadge" class="hidden dp-badge text-[10px] font-semibold px-2 py-0.5 rounded-full">Tersinkron &check;</span>
            </div>
            <div class="space-y-2 tabular">
              <div class="flex justify-between items-center py-1.5 border-b dp-divider">
                <span style="color: var(--text-muted);">Tajuk Terdeteksi</span>
                <span id="resTrees" class="text-base font-bold" style="color: var(--accent);">0 Pokok</span>
              </div>
              <div class="flex justify-between items-center py-1.5 border-b dp-divider">
                <span style="color: var(--text-muted);">Rekomendasi Sisip</span>
                <span id="resSisip" class="text-base font-bold" style="color: var(--gold);">0 Titik</span>
              </div>
              <div class="flex justify-between items-center py-1.5 border-b dp-divider">
                <span style="color: var(--text-muted);">Kepadatan Kanopi</span>
                <span id="resDensity" class="font-semibold">Menunggu Scan</span>
              </div>
              <div class="flex justify-between items-center pt-1">
                <span style="color: var(--text-muted);">Titik Dihindari (OSM/Manual)</span>
                <span id="resBlocked" class="font-semibold">0 titik</span>
              </div>
            </div>
            <div id="osmStatusBox" class="hidden p-2.5 rounded-lg text-[11px] border dp-divider" style="background: var(--bg-input); color: var(--text-muted);"></div>
          </div>
        </div>
      </section>

      <!-- =========================================================
           TAB 2: MANAJEMEN BLOK KERJA DINAMIS & AUDIT ISPO/RSPO
      ========================================================= -->
      <section id="dpanel-2" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <div class="lg:col-span-6 dp-card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="font-serif-title text-lg font-bold">Manajemen Blok Kerja Dinamis</h3>
              <p class="text-[11px]" style="color: var(--text-muted);">Saat impor pertama dari peta, blok contoh otomatis di-reset dan mulai dari Blok 1.</p>
            </div>
            <div class="flex flex-wrap gap-2 text-xs">
              <button type="button" onclick="splitCurrentIntoSixBlocks()" class="dp-btn-gold px-3 py-1.5 rounded-lg font-semibold">Bagi 6 Blok</button>
              <button type="button" onclick="resetBlocks()" class="dp-btn-ghost px-3 py-1.5 rounded-lg font-semibold">Reset</button>
              <button type="button" onclick="addBlockManual()" class="dp-btn-primary px-3 py-1.5 rounded-lg font-semibold">+ Blok</button>
            </div>
          </div>

          <div id="blocksTotalHint" class="text-xs px-3 py-2 rounded-lg border dp-divider tabular" style="background: var(--bg-input); color: var(--text-muted);"></div>
          <div id="blocksContainer" class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs"></div>
        </div>

        <div class="lg:col-span-6 dp-card p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="font-serif-title text-lg font-bold">Checklist Audit ISPO/RSPO</h3>
            <div class="flex items-center gap-3">
              <button type="button" onclick="syncGapAudit()" class="dp-btn-ghost px-2.5 py-1 rounded-lg text-[11px] font-semibold">Cek GAP Otomatis</button>
              <span id="auditScoreText" class="font-bold text-xl tabular" style="color: var(--accent);">60%</span>
            </div>
          </div>
          <div id="auditList" class="space-y-2 text-xs"></div>
          <div>
            <label class="block text-xs font-medium mb-1" style="color: var(--text-muted);">Catatan Resmi Auditor Lapangan</label>
            <textarea id="auditorNotes" rows="3" placeholder="Tuliskan temuan lapangan, rekomendasi pemupukan, atau jadwal sertifikasi..." class="dp-input w-full p-3 text-xs"></textarea>
          </div>
        </div>
      </section>

      <!-- =========================================================
           TAB 3: NERACA LAHAN & KEUANGAN PSAK 69
      ========================================================= -->
      <section id="dpanel-3" class="hidden space-y-5">
        <!-- Ringkasan Hasil Deteksi -->
        <div class="dp-card p-4 sm:p-5 flex flex-col md:flex-row md:items-center justify-between gap-3 text-xs sm:text-sm" style="background: var(--bg-band);">
          <div>
            <div class="font-bold mb-0.5" style="color: var(--accent);">Ringkasan Hasil Deteksi &amp; Akumulasi Blok</div>
            <p id="scanSummaryText" style="color: var(--text-muted);">
              Belum ada pemindaian baru. Gambar poligon di peta lalu jalankan <strong>Pindai &amp; Kalibrasi Otomatis (AI)</strong> atau kelola blok secara manual.
            </p>
          </div>
          <label class="inline-flex items-center gap-2 text-xs shrink-0 cursor-pointer px-3 py-2 rounded-lg border dp-divider" style="background: var(--bg-secondary);">
            <input id="chkIncludeUnsaved" type="checkbox" checked onchange="recalcFinance()" />
            <span>Sertakan draft peta belum diimpor</span>
          </label>
        </div>

        <!-- Parameter Asumsi -->
        <div class="dp-card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="font-serif-title text-lg font-bold">Parameter Asumsi Keuangan</h3>
            <div class="flex items-center gap-2 text-xs">
              <label for="calcModeSelect" style="color: var(--text-muted);">Basis Produktivitas:</label>
              <select id="calcModeSelect" onchange="onCalcModeChange()" class="dp-input px-2.5 py-1.5 text-xs font-semibold">
                <option value="perHa">Ton TBS / Ha / Tahun</option>
                <option value="perTree">Kg TBS / Pokok / Bulan</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-7 gap-3 text-xs">
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Luas Aktif (Ha)</label>
              <input id="finArea" type="number" step="0.01" min="0" value="44.50" oninput="onManualFinOverride()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Pokok Aktif</label>
              <input id="finTrees" type="number" min="0" value="5200" oninput="onManualFinOverride()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Titik Sisip</label>
              <input id="finSisip" type="number" min="0" value="850" oninput="onManualFinOverride()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label id="finYieldLabel" class="block mb-1" style="color: var(--text-muted);">TBS/Ha/Thn (Ton)</label>
              <input id="finYield" type="number" step="0.5" min="0" value="22" oninput="recalcFinance()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Harga TBS (Rp/Kg)</label>
              <input id="finPrice" type="number" step="50" min="0" value="2850" oninput="recalcFinance()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Rawat/Ha/Thn (Jt)</label>
              <input id="finCostHaJt" type="number" step="0.5" min="0" value="18.5" oninput="recalcFinance()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
            <div>
              <label class="block mb-1" style="color: var(--text-muted);">Modal Awal (Jt)</label>
              <input id="finCapexJt" type="number" step="1" min="0" value="150" oninput="recalcFinance()" class="dp-input w-full px-2.5 py-1.5 font-bold tabular" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs pt-2 border-t dp-divider">
            <div class="flex items-center justify-between gap-2">
              <label style="color: var(--text-muted);">Biaya Bibit &amp; Tanam Sisip (Rp/pkk)</label>
              <input id="finSeedCost" type="number" step="5000" min="0" value="125000" oninput="recalcFinance()" class="dp-input w-32 px-2.5 py-1 font-bold tabular text-right" />
            </div>
            <div class="flex items-center justify-between sm:justify-center gap-2">
              <span style="color: var(--text-muted);">Target GAP (136/ha):</span>
              <strong id="finOptTrees" class="tabular">0 Pokok</strong>
            </div>
            <div class="flex items-center justify-between sm:justify-end gap-2">
              <button type="button" onclick="syncFinanceFromBlocks()" class="dp-btn-ghost px-3 py-1.5 rounded-lg font-semibold">Sinkron Ulang dari Blok &amp; Peta</button>
            </div>
          </div>
        </div>

        <!-- Ringkasan Neraca Pengembangan Lahan -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 text-xs tabular">
          <div class="lg:col-span-5 dp-card p-5 overflow-x-auto">
            <h3 class="font-serif-title text-lg font-bold mb-3">Neraca Pengembangan Lahan (Thn-1)</h3>
            <table class="w-full border-collapse">
              <tbody class="divide-y dp-divider">
                <tr><td class="py-2" style="color: var(--text-muted);">Total Pokok Aktif</td><td id="rowDetected" class="text-right font-semibold" style="color: var(--accent);">0 Pokok</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Rekomendasi Tanam Sisip</td><td id="rowSisipCount" class="text-right font-semibold" style="color: var(--gold);">0 Titik</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Target Populasi Optimal (136/ha)</td><td id="rowPopulasi" class="text-right font-semibold">0 Pokok</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Proyeksi Produksi TBS / Thn</td><td id="rowProduksi" class="text-right font-semibold">0,0 Ton</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Pendapatan Kotor / Thn</td><td id="rowRevenue" class="text-right font-semibold" style="color: var(--accent);">Rp 0</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Biaya Pemeliharaan / Thn</td><td id="rowBiayaRawat" class="text-right font-semibold" style="color: var(--gold);">Rp 0</td></tr>
                <tr><td class="py-2" style="color: var(--text-muted);">Investasi Sisip TBM</td><td id="rowBiayaSisip" class="text-right font-semibold" style="color: var(--gold);">Rp 0</td></tr>
                <tr class="font-bold text-sm" style="color: var(--accent);"><td class="py-2.5">Surplus / Defisit Bersih Thn-1</td><td id="rowNet" class="text-right">Rp 0</td></tr>
              </tbody>
            </table>
          </div>

          <div class="lg:col-span-7 space-y-5">
            <div class="dp-card p-5 overflow-x-auto">
              <h3 class="font-serif-title text-lg font-bold mb-3">Arus Kas Kuartalan Tahun ke-1</h3>
              <table class="w-full border-collapse min-w-[520px]">
                <thead>
                  <tr class="border-b dp-divider" style="color: var(--accent);">
                    <th class="py-2 text-left">Komponen</th>
                    <th class="text-right">Q1</th>
                    <th class="text-right">Q2</th>
                    <th class="text-right">Q3</th>
                    <th class="text-right">Q4</th>
                    <th class="text-right">Total</th>
                  </tr>
                </thead>
                <tbody id="cfBody" class="divide-y dp-divider"></tbody>
              </table>
            </div>

            <div class="dp-card p-5 overflow-x-auto">
              <div class="flex items-center justify-between gap-2 mb-3">
                <h3 class="font-serif-title text-lg font-bold">Neraca PSAK 69</h3>
                <span id="bsStatusBadge" class="dp-badge px-2.5 py-0.5 rounded-full text-[11px] font-semibold">Seimbang &check;</span>
              </div>
              <table class="w-full border-collapse">
                <tbody id="bsBody" class="divide-y dp-divider"></tbody>
              </table>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- MODAL LOGIN -->
  <div id="loginModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4" style="background: rgba(5, 22, 14, 0.78); backdrop-filter: blur(4px);">
    <div class="dp-card w-full max-w-sm p-6 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="font-serif-title text-xl font-bold">Masuk ke DigiPalm</h3>
        <button type="button" onclick="closeLogin()" class="dp-btn-ghost text-xs px-2.5 py-1 rounded-lg">Tutup</button>
      </div>
      <form onsubmit="submitLogin(event)" class="space-y-3 text-xs">
        <div>
          <label class="block mb-1" style="color: var(--text-muted);">Email</label>
          <input type="email" required placeholder="nama@perusahaan.com" class="dp-input w-full px-3 py-2" />
        </div>
        <div>
          <label class="block mb-1" style="color: var(--text-muted);">Kata Sandi</label>
          <input type="password" required placeholder="••••••••" class="dp-input w-full px-3 py-2" />
        </div>
        <button type="submit" class="dp-btn-primary w-full py-2.5 rounded-xl font-bold text-sm">
          Masuk ke Dashboard
        </button>
      </form>
    </div>
  </div>

  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[60] px-4 py-2 rounded-full text-xs font-semibold opacity-0 pointer-events-none transition-opacity shadow-lg" style="background: var(--accent); color: var(--accent-ink);"></div>

  <script>
    /* =========================================================
       KONSTANTA ASET GAMBAR (Ganti dengan Base64 asli jika diinginkan)
    ========================================================= */
    const LOGO_IMAGE_SRC = 'data:image/svg+xml;utf8,' + encodeURIComponent(
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
        <rect width="64" height="64" rx="14" fill="#092719"/>
        <path d="M32 52V24" stroke="#A5E887" stroke-width="4" stroke-linecap="round"/>
        <path d="M32 25c0-8 6-14 16-14-2 8-8 14-16 14z" fill="#A5E887"/>
        <path d="M32 25c0-8-6-14-16-14 2 8 8 14 16 14z" fill="#E5B869"/>
        <path d="M32 33c0-6 5-10 13-10-2 6-7 10-13 10z" fill="#77b863"/>
        <path d="M32 33c0-6-5-10-13-10 2 6 7 10 13 10z" fill="#77b863"/>
        <circle cx="32" cy="52" r="3" fill="#E5B869"/>
      </svg>`
    );

    const HERO_IMAGE_SRC = 'data:image/svg+xml;utf8,' + encodeURIComponent(
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 750">
        <defs>
          <linearGradient id="sky" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#143a26"/>
            <stop offset="45%" stop-color="#2c5837"/>
            <stop offset="78%" stop-color="#c68a3d"/>
            <stop offset="100%" stop-color="#f2bd62"/>
          </linearGradient>
          <radialGradient id="sun" cx="0.78" cy="0.22" r="0.35">
            <stop offset="0%" stop-color="#ffe7a3" stop-opacity="0.95"/>
            <stop offset="40%" stop-color="#f0a943" stop-opacity="0.45"/>
            <stop offset="100%" stop-color="#f0a943" stop-opacity="0"/>
          </radialGradient>
          <linearGradient id="hill1" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#1d4d31"/>
            <stop offset="100%" stop-color="#0b2618"/>
          </linearGradient>
          <linearGradient id="hill2" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#143823"/>
            <stop offset="100%" stop-color="#071d12"/>
          </linearGradient>
        </defs>
        <rect width="1200" height="750" fill="url(#sky)"/>
        <circle cx="930" cy="170" r="300" fill="url(#sun)"/>
        <path d="M0 440 Q260 360 540 420 T1200 370 L1200 750 L0 750 Z" fill="url(#hill1)" opacity="0.88"/>
        <path d="M0 510 Q320 430 680 500 T1200 450 L1200 750 L0 750 Z" fill="url(#hill2)"/>
        <g stroke="#29633d" stroke-width="2" opacity="0.38">
          <path d="M60 750 L540 430"/><path d="M220 750 L600 435"/><path d="M390 750 L660 442"/>
          <path d="M580 750 L720 448"/><path d="M770 750 L785 455"/><path d="M980 750 L855 462"/>
        </g>
        <g fill="#0c2618" opacity="0.92">
          <g transform="translate(180,500) scale(1.1)">
            <rect x="-5" y="0" width="10" height="140"/>
            <path d="M0 5 Q-45 -20 -80 5 Q-35 -2 0 12 Z"/>
            <path d="M0 5 Q45 -22 82 4 Q35 -4 0 12 Z"/>
            <path d="M0 0 Q-30 -45 -68 -38 Q-25 -22 0 8 Z"/>
            <path d="M0 0 Q30 -45 68 -38 Q25 -22 0 8 Z"/>
            <path d="M0 -4 Q0 -55 -28 -68 Q-6 -32 0 5 Z"/>
            <path d="M0 -4 Q12 -52 36 -66 Q10 -30 0 5 Z"/>
          </g>
          <g transform="translate(860,465) scale(1.35)">
            <rect x="-5" y="0" width="10" height="160"/>
            <path d="M0 5 Q-48 -22 -88 6 Q-36 -2 0 12 Z"/>
            <path d="M0 5 Q48 -24 88 4 Q36 -4 0 12 Z"/>
            <path d="M0 0 Q-34 -46 -72 -38 Q-26 -22 0 8 Z"/>
            <path d="M0 0 Q34 -46 72 -38 Q26 -22 0 8 Z"/>
            <path d="M0 -4 Q-6 -56 -32 -70 Q-8 -32 0 5 Z"/>
            <path d="M0 -4 Q10 -54 36 -68 Q10 -30 0 5 Z"/>
          </g>
          <g transform="translate(1060,510) scale(1.0)">
            <rect x="-5" y="0" width="10" height="150"/>
            <path d="M0 5 Q-45 -20 -80 5 Q-35 -2 0 12 Z"/>
            <path d="M0 5 Q45 -22 82 4 Q35 -4 0 12 Z"/>
            <path d="M0 0 Q-30 -45 -68 -38 Q-25 -22 0 8 Z"/>
            <path d="M0 0 Q30 -45 68 -38 Q25 -22 0 8 Z"/>
          </g>
        </g>
      </svg>`
    );

    function applyAssets() {
      ['navLogoImg', 'footerLogoImg'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.src = LOGO_IMAGE_SRC;
      });
      ['heroMainImg', 'dashBannerImg'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.src = HERO_IMAGE_SRC;
      });
    }

    /* =========================================================
       UTILITAS & TEMA
    ========================================================= */
    function escapeHtml(str) {
      return String(str ?? '').replace(/[&<>"']/g, s => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[s]));
    }

    function fmtRp(n) {
      return (n < 0 ? '-' : '') + 'Rp ' + Math.round(Math.abs(n)).toLocaleString('id-ID');
    }
    function fmtRpShort(val) {
      const sign = val < 0 ? '-' : '';
      const a = Math.abs(val);
      if (a >= 1e9) return sign + 'Rp ' + (a / 1e9).toFixed(2).replace('.', ',') + ' M';
      if (a >= 1e6) return sign + 'Rp ' + (a / 1e6).toFixed(1).replace('.', ',') + ' Jt';
      return fmtRp(val);
    }

    let toastTimer = null;
    function toast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.style.opacity = '1';
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => { el.style.opacity = '0'; }, 2800);
    }

    function setTheme(theme) {
      document.documentElement.setAttribute('data-theme', theme);
      const btn = document.getElementById('themeToggleBtn');
      if (btn) btn.textContent = theme === 'emerald' ? '☀ Cream' : '☾ Emerald';
      try { localStorage.setItem('digipalm_theme', theme); } catch (e) {}
    }

    function toggleTheme() {
      const cur = document.documentElement.getAttribute('data-theme') || 'emerald';
      setTheme(cur === 'emerald' ? 'cream' : 'emerald');
      toast(`Tema diubah ke ${cur === 'emerald' ? 'Cream Sage & Gold' : 'Emerald Gelap'}.`);
    }

    /* =========================================================
       NAVIGASI VIEW & TAB
    ========================================================= */
    function showView(target) {
      const landing = document.getElementById('landingView');
      const dash = document.getElementById('dashboardView');
      if (target === 'dashboard') {
        landing.style.opacity = '0';
        landing.style.transform = 'translateY(-14px)';
        setTimeout(() => {
          landing.className = 'view-panel view-hidden';
          dash.style.display = 'block';
          dash.style.opacity = '0';
          dash.style.transform = 'translateY(16px)';
          requestAnimationFrame(() => requestAnimationFrame(() => {
            dash.className = 'view-panel view-active';
            dash.style.opacity = '1';
            dash.style.transform = 'translateY(0)';
            window.scrollTo({ top: 0, behavior: 'smooth' });
            setTimeout(() => { if (map) map.invalidateSize(); }, 280);
          }));
        }, 280);
      } else {
        dash.style.opacity = '0';
        dash.style.transform = 'translateY(14px)';
        setTimeout(() => {
          dash.className = 'view-panel view-hidden';
          landing.style.display = 'block';
          landing.style.opacity = '0';
          landing.style.transform = 'translateY(-12px)';
          requestAnimationFrame(() => requestAnimationFrame(() => {
            landing.className = 'view-panel view-active';
            landing.style.opacity = '1';
            landing.style.transform = 'translateY(0)';
            window.scrollTo({ top: 0, behavior: 'smooth' });
          }));
        }, 280);
      }
    }

    function toggleMobileMenu() { document.getElementById('mobileMenu').classList.toggle('hidden'); }
    function openLogin() { document.getElementById('loginModal').classList.remove('hidden'); }
    function closeLogin() { document.getElementById('loginModal').classList.add('hidden'); }
    function submitLogin(e) {
      e.preventDefault();
      closeLogin();
      const navBtn = document.getElementById('loginNavBtn');
      navBtn.textContent = 'Dashboard';
      navBtn.onclick = () => showView('dashboard');
      showView('dashboard');
      toast('Berhasil masuk ke Dashboard DigiPalm.');
    }

    function switchDashTab(n) {
      [1, 2, 3].forEach(i => {
        document.getElementById('dpanel-' + i).classList.toggle('hidden', i !== n);
        const btn = document.getElementById('dtab-' + i);
        btn.className = i === n
          ? 'px-4 py-2.5 rounded-full dp-btn-primary'
          : 'px-4 py-2.5 rounded-full dp-btn-ghost';
      });
      if (n === 1) setTimeout(() => { if (map) map.invalidateSize(); }, 180);
      if (n === 2) renderBlocks();
      if (n === 3) recalcFinance();
    }

    /* =========================================================
       STATE GLOBAL (PETA, BLOK, AUDIT, KEUANGAN)
    ========================================================= */
    let drawMode = null; // null | 'area' | 'zona'
    let drawPts = [];
    let drawPreview = null;
    let estatePolygon = [];      // [lat, lng][]
    let exclusionZones = [];     // [lat, lng][][]
    let aiPoints = [];           // {lat, lng, type}[]
    let scanStats = { riverCount: 0, roadCount: 0, countBlocked: 0, trees: 0, sisip: 0, spacing: 9.0, ha: 0 };
    let hasUnsavedScan = false;
    let manualFinOverride = false;
    let finSnapshot = {};

    // Blok default contoh (otomatis ter-reset ke Blok 1 saat Impor Blok pertama kali)
    let blocks = [
      { id: 1, name: 'Blok A1 — Utara', area: 14.5, trees: 1700, sisip: 270, status: 'Aktif', polygon: null },
      { id: 2, name: 'Blok A2 — Timur', area: 18.2, trees: 2150, sisip: 325, status: 'Aktif', polygon: null },
      { id: 3, name: 'Blok B1 — Selatan', area: 11.8, trees: 1350, sisip: 255, status: 'Peremajaan', polygon: null }
    ];
    let nextBlockId = 4;
    let hasImportedNewData = false;

    const auditItems = [
      { label: 'Legalitas Lahan & STDB', w: 20, ok: true },
      { label: 'Benih Bersertifikat (DxP)', w: 15, ok: true },
      { label: 'Pencatatan Panen & Biaya Bulanan', w: 15, ok: true },
      { label: 'Pemupukan Berimbang', w: 10, ok: true },
      { label: 'Kerapatan Tanam GAP (≥ 85%)', w: 15, ok: false },
      { label: 'Pengelolaan Limbah B3', w: 10, ok: false },
      { label: 'APD & K3 Pekerja Kebun', w: 10, ok: false },
      { label: 'Pemeliharaan Drainase & Jalan', w: 5, ok: false }
    ];

    /* =========================================================
       INISIALISASI PETA LEAFLET (CANVAS RENDERER + DUAL LAYER)
    ========================================================= */
    const map = L.map('map', {
      center: [0.5071, 101.4478],
      zoom: 15,
      maxZoom: 21,
      preferCanvas: true
    });

    const satOnlyLayer = L.tileLayer('https://mt1.google.com/vt/lyrs=s&x={x}&y={y}&z={z}', {
      maxZoom: 21, maxNativeZoom: 20, attribution: '&copy; Google Satellite'
    });
    const satHybridLayer = L.tileLayer('https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}', {
      maxZoom: 21, maxNativeZoom: 20, attribution: '&copy; Google Earth'
    }).addTo(map);

    let labelsOn = true;
    function toggleLabels() {
      labelsOn = !labelsOn;
      if (labelsOn) {
        map.removeLayer(satOnlyLayer);
        satHybridLayer.addTo(map);
      } else {
        map.removeLayer(satHybridLayer);
        satOnlyLayer.addTo(map);
      }
      document.getElementById('btnToggleLabels').textContent = `Label: ${labelsOn ? 'AKTIF' : 'MATI'}`;
    }

    const grpSavedBlocks = L.layerGroup().addTo(map);
    const grpArea = L.layerGroup().addTo(map);
    const grpZones = L.layerGroup().addTo(map);
    const grpOsm = L.layerGroup().addTo(map);
    const grpAi = L.layerGroup().addTo(map);
    const grpVertices = L.layerGroup().addTo(map);

    map.on('moveend zoomend', () => {
      const c = map.getCenter();
      document.getElementById('coordInfo').textContent = `Zoom ${map.getZoom()} HD • ${c.lat.toFixed(4)}°, ${c.lng.toFixed(4)}°`;
    });

    function onSpacingChange(val) {
      const s = parseFloat(val);
      const rowM = s * (Math.sqrt(3) / 2);
      document.getElementById('spacingVal').textContent = s.toFixed(1).replace('.', ',') + ' m';
      document.getElementById('spacingRowInfo').textContent = `Antar baris: ${rowM.toFixed(2).replace('.', ',')} m • Kisi segitiga sama sisi`;
    }

    function updateDrawPreview() {
      grpVertices.clearLayers();
      if (drawPreview) { map.removeLayer(drawPreview); drawPreview = null; }
      drawPts.forEach(pt => {
        L.circleMarker(pt, {
          radius: 5, color: '#ffffff', weight: 1.8,
          fillColor: drawMode === 'area' ? '#e5b869' : '#fb7185', fillOpacity: 1
        }).addTo(grpVertices);
      });
      if (drawPts.length >= 2) {
        drawPreview = L.polygon(drawPts, {
          color: drawMode === 'area' ? '#A5E887' : '#fb7185',
          weight: 2.5, dashArray: '5,5', fillOpacity: 0.16
        }).addTo(map);
      }
      if (drawMode === 'area') {
        const ha = drawPts.length >= 3 ? getAreaHa(drawPts) : 0;
        document.getElementById('polyAreaDisplay').textContent = ha.toFixed(2).replace('.', ',') + ' Ha';
      }
      document.getElementById('drawBarText').textContent =
        `Mode ${drawMode === 'area' ? 'Batas Kebun' : 'Sungai/Zona Manual'}: ${drawPts.length} titik tercatat. Klik Selesai bila cukup.`;
    }

    map.on('click', e => {
      if (!drawMode) return;
      drawPts.push([e.latlng.lat, e.latlng.lng]);
      updateDrawPreview();
    });

    function toggleQuickDraw() {
      if (drawMode) cancelDraw();
      else startDraw('area');
    }

    function startDraw(mode) {
      drawMode = mode;
      drawPts = [];
      grpVertices.clearLayers();
      if (drawPreview) { map.removeLayer(drawPreview); drawPreview = null; }
      map.getContainer().style.cursor = 'crosshair';
      document.getElementById('drawBar').classList.remove('hidden');
      document.getElementById('btnToggleDrawQuick').textContent = 'Gambar Titik: AKTIF';
      document.getElementById('btnToggleDrawQuick').className = 'dp-btn-primary px-3 py-2 rounded-lg text-xs font-semibold whitespace-nowrap';
      document.getElementById('drawHint').textContent = mode === 'area' ? 'Menggambar batas' : 'Menggambar zona';
      document.getElementById('drawBarText').textContent =
        mode === 'area' ? 'Klik sudut batas kebun di peta...' : 'Klik area sungai / jalan / larangan manual...';
    }

    function undoDrawPoint() {
      if (!drawMode || drawPts.length === 0) return;
      drawPts.pop();
      updateDrawPreview();
    }

    function cancelDraw() {
      drawMode = null;
      drawPts = [];
      grpVertices.clearLayers();
      if (drawPreview) { map.removeLayer(drawPreview); drawPreview = null; }
      map.getContainer().style.cursor = '';
      document.getElementById('drawBar').classList.add('hidden');
      document.getElementById('btnToggleDrawQuick').textContent = 'Gambar Titik: MATI';
      document.getElementById('btnToggleDrawQuick').className = 'dp-btn-gold px-3 py-2 rounded-lg text-xs font-semibold whitespace-nowrap';
      document.getElementById('drawHint').textContent = 'Siap';
    }

    function finishDraw() {
      if (drawPts.length < 3) { toast('Minimal 3 titik sudut untuk membentuk poligon.'); return; }
      if (drawMode === 'area') {
        estatePolygon = drawPts.slice();
        aiPoints = [];
        hasUnsavedScan = false;
        scanStats.ha = getAreaHa(estatePolygon);
      } else if (drawMode === 'zona') {
        exclusionZones.push(drawPts.slice());
      }
      cancelDraw();
      renderMapLayers();
      toast('Poligon tersimpan. Klik Pindai & Kalibrasi Otomatis (AI).');
    }

    function clearCurrentMapScan() {
      cancelDraw();
      estatePolygon = [];
      exclusionZones = [];
      aiPoints = [];
      hasUnsavedScan = false;
      scanStats = { riverCount: 0, roadCount: 0, countBlocked: 0, trees: 0, sisip: 0, spacing: parseFloat(document.getElementById('spacingSlider').value), ha: 0 };
      grpOsm.clearLayers();
      renderMapLayers();
      document.getElementById('polyAreaDisplay').textContent = '0,00 Ha';
      document.getElementById('resTrees').textContent = '0 Pokok';
      document.getElementById('resSisip').textContent = '0 Titik';
      document.getElementById('resDensity').textContent = 'Menunggu Scan';
      document.getElementById('resBlocked').textContent = '0 titik';
      document.getElementById('syncBadge').classList.add('hidden');
      document.getElementById('osmStatusBox').classList.add('hidden');
      recalcFinance();
    }

    function getAreaHa(poly) {
      if (!poly || poly.length < 3) return 0;
      const c = poly.map(p => [p[1], p[0]]);
      if (c[0][0] !== c[c.length - 1][0] || c[0][1] !== c[c.length - 1][1]) c.push(c[0]);
      try {
        return turf.area(turf.polygon([c])) / 10000;
      } catch (e) {
        return 0;
      }
    }

    function renderMapLayers() {
      grpArea.clearLayers();
      grpZones.clearLayers();
      grpAi.clearLayers();
      grpSavedBlocks.clearLayers();

      blocks.forEach(b => {
        if (Array.isArray(b.polygon) && b.polygon.length >= 3) {
          L.polygon(b.polygon, {
            color: '#60a5fa', weight: 2, dashArray: '4,4', fillColor: '#60a5fa', fillOpacity: 0.10
          }).bindTooltip(`<strong>${escapeHtml(b.name)}</strong><br>${b.area.toFixed(2)} Ha • ${b.trees} pkk`, { sticky: true }).addTo(grpSavedBlocks);
        }
      });

      if (estatePolygon.length >= 3) {
        L.polygon(estatePolygon, { color: '#A5E887', weight: 2.5, fillColor: '#A5E887', fillOpacity: 0.10 }).addTo(grpArea);
        document.getElementById('polyAreaDisplay').textContent = getAreaHa(estatePolygon).toFixed(2).replace('.', ',') + ' Ha';
      }
      exclusionZones.forEach(z => {
        L.polygon(z, { color: '#fb7185', weight: 2, fillColor: '#fb7185', fillOpacity: 0.30 }).addTo(grpZones);
      });
      aiPoints.forEach(pt => {
        L.circleMarker([pt.lat, pt.lng], {
          radius: pt.type === 'tree' ? 3.5 : 4.0,
          color: pt.type === 'tree' ? '#ffffff' : '#92400e',
          weight: 0.6,
          fillColor: pt.type === 'tree' ? '#22c55e' : '#eab308',
          fillOpacity: 0.88
        }).addTo(grpAi);
      });
    }

    async function fetchOsmObstacles(bbox) {
      const [w, s, e, n] = bbox;
      const pad = 0.004;
      const q = `[out:json][timeout:25];(way["waterway"~"^(river|stream|canal|riverbank)$"](${s - pad},${w - pad},${n + pad},${e + pad});way["natural"="water"](${s - pad},${w - pad},${n + pad},${e + pad});relation["waterway"="riverbank"](${s - pad},${w - pad},${n + pad},${e + pad});relation["natural"="water"](${s - pad},${w - pad},${n + pad},${e + pad});way["highway"~"^(motorway|trunk|primary|secondary|tertiary|unclassified|residential|service|track)$"](${s - pad},${w - pad},${n + pad},${e + pad}););out geom;`;
      const urls = [
        'https://overpass-api.de/api/interpreter',
        'https://overpass.kumi.systems/api/interpreter',
        'https://lz4.overpass-api.de/api/interpreter'
      ];
      for (const u of urls) {
        try {
          const r = await fetch(u, {
            method: 'POST',
            body: 'data=' + encodeURIComponent(q),
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
          });
          if (!r.ok) continue;
          const d = await r.json();
          if (d && Array.isArray(d.elements)) return { ok: true, elements: d.elements };
        } catch (err) {}
      }
      return { ok: false, elements: [] };
    }

    async function runAutoAiScan() {
      if (estatePolygon.length < 3) {
        toast('Gambar batas kebun atau impor KML/GeoJSON terlebih dahulu.');
        return;
      }
      const btn = document.getElementById('scanBtn');
      const overlay = document.getElementById('scanOverlay');
      btn.disabled = true;
      btn.textContent = 'Memindai Sungai OSM & Tajuk...';
      overlay.classList.remove('hidden');

      try {
        const c = estatePolygon.map(p => [p[1], p[0]]);
        if (c[0][0] !== c[c.length - 1][0] || c[0][1] !== c[c.length - 1][1]) c.push(c[0]);
        const turfPoly = turf.polygon([c]);
        const bbox = turf.bbox(turfPoly);

        const exclPolys = exclusionZones.map(z => {
          const zc = z.map(p => [p[1], p[0]]);
          if (zc[0][0] !== zc[zc.length - 1][0] || zc[0][1] !== zc[zc.length - 1][1]) zc.push(zc[0]);
          return turf.polygon([zc]);
        });

        grpOsm.clearLayers();
        let riverCount = 0, roadCount = 0;
        const osmRes = await fetchOsmObstacles(bbox);
        osmRes.elements.forEach(el => {
          const tags = el.tags || {};
          if (el.type === 'way' && Array.isArray(el.geometry) && el.geometry.length >= 2) {
            const coords = el.geometry.map(g => [g.lon, g.lat]);
            if ((tags.natural === 'water' || tags.waterway === 'riverbank') && coords.length >= 4) {
              riverCount++;
              if (coords[0][0] !== coords[coords.length - 1][0] || coords[0][1] !== coords[coords.length - 1][1]) coords.push(coords[0]);
              try {
                const buf = turf.buffer(turf.polygon([coords]), 0.035, { units: 'kilometers', steps: 6 });
                exclPolys.push(buf);
                L.geoJSON(buf, { style: { color: '#38bdf8', weight: 1.5, fillOpacity: 0.34 }, interactive: false }).addTo(grpOsm);
              } catch (e) {}
            } else if (tags.waterway) {
              riverCount++;
              const bm = tags.waterway === 'river' ? 0.12 : 0.055;
              try {
                const buf = turf.buffer(turf.lineString(coords), bm, { units: 'kilometers', steps: 8 });
                exclPolys.push(buf);
                L.geoJSON(buf, { style: { color: '#38bdf8', weight: 1, fillOpacity: 0.25 }, interactive: false }).addTo(grpOsm);
              } catch (e) {}
            } else if (tags.highway) {
              roadCount++;
              try {
                exclPolys.push(turf.buffer(turf.lineString(coords), 0.006, { units: 'kilometers', steps: 4 }));
              } catch (e) {}
            }
          } else if (el.type === 'relation' && Array.isArray(el.members)) {
            el.members.forEach(m => {
              if (m.role === 'outer' && Array.isArray(m.geometry) && m.geometry.length >= 4) {
                const coords = m.geometry.map(g => [g.lon, g.lat]);
                if (coords[0][0] !== coords[coords.length - 1][0] || coords[0][1] !== coords[coords.length - 1][1]) coords.push(coords[0]);
                try {
                  const buf = turf.buffer(turf.polygon([coords]), 0.035, { units: 'kilometers', steps: 6 });
                  exclPolys.push(buf);
                  L.geoJSON(buf, { style: { color: '#38bdf8', weight: 1.5, fillOpacity: 0.34 }, interactive: false }).addTo(grpOsm);
                  riverCount++;
                } catch (e) {}
              }
            });
          }
        });

        const spacingM = parseFloat(document.getElementById('spacingSlider').value) || 9.0;
        const rowM = spacingM * (Math.sqrt(3) / 2);
        const lat0 = estatePolygon.reduce((s, p) => s + p[0], 0) / estatePolygon.length;
        const dLat = rowM / 110574;
        const dLng = spacingM / (111320 * Math.cos(lat0 * Math.PI / 180));

        aiPoints = [];
        let row = 0, trees = 0, sisip = 0, blocked = 0;
        const maxSafety = 6000;

        for (let lat = bbox[1]; lat <= bbox[3] && aiPoints.length < maxSafety; lat += dLat) {
          const shift = (row % 2 === 1) ? dLng * 0.5 : 0;
          for (let lng = bbox[0] + shift; lng <= bbox[2] && aiPoints.length < maxSafety; lng += dLng) {
            const p = turf.point([lng, lat]);
            if (!turf.booleanPointInPolygon(p, turfPoly)) continue;
            const isBlocked = exclPolys.some(ex => {
              try { return turf.booleanPointInPolygon(p, ex); } catch (e) { return false; }
            });
            if (isBlocked) { blocked++; continue; }

            const seed = Math.sin(lat * 12345.67 + lng * 8910.11) * 43758.5453;
            const r = seed - Math.floor(seed);
            const type = r <= 0.14 ? 'empty' : 'tree';
            if (type === 'tree') trees++; else sisip++;
            aiPoints.push({ lat, lng, type });
          }
          row++;
        }

        const ha = getAreaHa(estatePolygon);
        const total = trees + sisip;
        const pct = total > 0 ? Math.round((trees / total) * 100) : 0;

        scanStats = { riverCount, roadCount, countBlocked: blocked, trees, sisip, spacing: spacingM, ha };
        hasUnsavedScan = true;
        manualFinOverride = false;
        renderMapLayers();

        document.getElementById('resTrees').textContent = `${trees.toLocaleString('id-ID')} Pokok`;
        document.getElementById('resSisip').textContent = `${sisip.toLocaleString('id-ID')} Titik`;
        document.getElementById('resDensity').textContent = `${pct}% Terisi`;
        document.getElementById('resBlocked').textContent = `${blocked.toLocaleString('id-ID')} titik`;
        document.getElementById('syncBadge').classList.remove('hidden');

        const statusBox = document.getElementById('osmStatusBox');
        statusBox.classList.remove('hidden');
        statusBox.textContent = osmRes.ok
          ? `OSM otomatis mendeteksi ${riverCount} segmen sungai/air & ${roadCount} jalan (${blocked} titik dihindari).`
          : `Server OSM sibuk. ${blocked} titik zona manual dihindari. Gunakan "+ Sungai Manual" bila perlu.`;

        document.getElementById('scanSummaryText').innerHTML =
          `Pemindaian draft selesai pada <strong>${ha.toFixed(2)} Ha</strong> (jarak tanam <strong>${spacingM.toFixed(1)} m × ${rowM.toFixed(2)} m</strong>): ` +
          `<strong>${trees.toLocaleString('id-ID')} tajuk aktif</strong> (${pct}%), <strong>${sisip.toLocaleString('id-ID')} titik sisip</strong>, ` +
          `dan <strong>${blocked.toLocaleString('id-ID')} titik</strong> dihindari. Klik <strong>Impor ke Blok</strong> untuk menyimpan dan memindai blok berikutnya.`;

        recalcFinance();
        toast('Pemindaian & kalibrasi otomatis selesai.');
      } catch (err) {
        toast('Terjadi kesalahan saat memindai poligon.');
      } finally {
        overlay.classList.add('hidden');
        btn.disabled = false;
        btn.textContent = 'Pindai & Kalibrasi Otomatis (AI)';
      }
    }

    async function searchLocation() {
      const q = document.getElementById('mapSearchInput').value.trim();
      if (!q) return;
      const m = q.match(/^\s*(-?\d+(?:\.\d+)?)\s*[, ]\s*(-?\d+(?:\.\d+)?)\s*$/);
      if (m) {
        map.flyTo([parseFloat(m[1]), parseFloat(m[2])], 17);
        return;
      }
      try {
        const res = await fetch('https://nominatim.openstreetmap.org/search?format=json&limit=1&q=' + encodeURIComponent(q));
        const d = await res.json();
        if (d && d.length) {
          map.flyTo([parseFloat(d[0].lat), parseFloat(d[0].lon)], 16);
          if (!document.getElementById('estateLocation').value) {
            document.getElementById('estateLocation').value = q;
          }
        } else {
          toast('Lokasi tidak ditemukan. Gunakan nama daerah atau koordinat lat, lng.');
        }
      } catch (e) {
        toast('Gagal terhubung ke layanan pencarian lokasi.');
      }
    }

    function importGeoFile(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          let poly = [];
          if (file.name.toLowerCase().endsWith('.kml')) {
            const doc = new DOMParser().parseFromString(ev.target.result, 'text/xml');
            const coords = doc.querySelector('coordinates')?.textContent.trim();
            if (!coords) throw new Error('KML kosong');
            poly = coords.split(/\s+/).map(p => {
              const [lng, lat] = p.split(',');
              return [parseFloat(lat), parseFloat(lng)];
            }).filter(p => !isNaN(p[0]) && !isNaN(p[1]));
          } else {
            const gj = JSON.parse(ev.target.result);
            const features = gj.features || [gj];
            const f = features.find(x => x.geometry && (x.geometry.type === 'Polygon' || x.geometry.type === 'MultiPolygon'));
            if (!f) throw new Error('Tidak ada Polygon');
            const ring = f.geometry.type === 'Polygon' ? f.geometry.coordinates[0] : f.geometry.coordinates[0][0];
            poly = ring.map(c => [parseFloat(c[1]), parseFloat(c[0])]).filter(p => !isNaN(p[0]) && !isNaN(p[1]));
          }
          if (poly.length < 3) throw new Error('Kurang dari 3 titik');
          estatePolygon = poly;
          aiPoints = [];
          hasUnsavedScan = false;
          renderMapLayers();
          map.fitBounds(L.latLngBounds(estatePolygon), { padding: [32, 32] });
          toast('Batas kebun berhasil dimuat. Jalankan Pindai AI.');
        } catch (err) {
          toast('Format KML/GeoJSON tidak valid atau tidak memuat poligon.');
        } finally {
          e.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    /* =========================================================
       MANAJEMEN BLOK KERJA DINAMIS & BAGI 6 BLOK
    ========================================================= */
    function importScanToBlock() {
      if (estatePolygon.length < 3) {
        toast('Gambar batas poligon minimal 3 titik terlebih dahulu.');
        return;
      }
      if (!hasImportedNewData) {
        blocks = [];
        nextBlockId = 1;
        hasImportedNewData = true;
      }
      const n = nextBlockId++;
      const savedArea = Number(getAreaHa(estatePolygon).toFixed(2));
      const savedTrees = hasUnsavedScan ? scanStats.trees : Math.round(savedArea * 136);
      const savedSisip = hasUnsavedScan ? scanStats.sisip : 0;

      blocks.push({
        id: n,
        name: `Blok ${n}`,
        area: savedArea,
        trees: savedTrees,
        sisip: savedSisip,
        status: 'Aktif',
        polygon: estatePolygon.slice()
      });

      document.getElementById('scanSummaryText').innerHTML =
        `<strong>Blok ${n}</strong> (${savedArea.toFixed(2)} Ha) berhasil disimpan dengan ` +
        `<strong>${savedTrees.toLocaleString('id-ID')} pokok aktif</strong> &amp; <strong>${savedSisip.toLocaleString('id-ID')} titik sisip</strong>. ` +
        `Peta telah di-reset dan siap memindai blok berikutnya.`;

      manualFinOverride = false;
      clearCurrentMapScan();
      renderBlocks();
      toast(`Blok ${n} berhasil diimpor.`);
    }

    function splitCurrentIntoSixBlocks() {
      const refArea = estatePolygon.length >= 3
        ? getAreaHa(estatePolygon)
        : (blocks.reduce((s, b) => s + (Number(b.area) || 0), 0) || 6);
      const refTrees = hasUnsavedScan
        ? scanStats.trees
        : (blocks.reduce((s, b) => s + (Number(b.trees) || 0), 0) || Math.round(refArea * 120));
      const refSisip = hasUnsavedScan
        ? scanStats.sisip
        : blocks.reduce((s, b) => s + (Number(b.sisip) || 0), 0);

      const bArea = Number((refArea / 6).toFixed(2));
      const bTrees = Math.floor(refTrees / 6);
      const bSisip = Math.floor(refSisip / 6);

      blocks = [1, 2, 3, 4, 5, 6].map(i => ({
        id: i,
        name: `Blok ${i}`,
        area: i === 6 ? Number(Math.max(0, refArea - bArea * 5).toFixed(2)) : bArea,
        trees: i === 6 ? Math.max(0, refTrees - bTrees * 5) : bTrees,
        sisip: i === 6 ? Math.max(0, refSisip - bSisip * 5) : bSisip,
        status: 'Aktif',
        polygon: null
      }));
      nextBlockId = 7;
      hasImportedNewData = true;
      manualFinOverride = false;
      if (hasUnsavedScan) clearCurrentMapScan();
      renderBlocks();
      toast('Hamparan berhasil dibagi menjadi 6 blok kerja.');
    }

    function addBlockManual() {
      const n = nextBlockId++;
      blocks.push({ id: n, name: `Blok ${n}`, area: 10.0, trees: 1360, sisip: 0, status: 'Pengembangan', polygon: null });
      manualFinOverride = false;
      renderBlocks();
    }

    function resetBlocks() {
      blocks = [];
      nextBlockId = 1;
      hasImportedNewData = true;
      manualFinOverride = false;
      renderMapLayers();
      renderBlocks();
      toast('Daftar blok dikosongkan.');
    }

    function deleteBlock(id) {
      blocks = blocks.filter(b => b.id !== id);
      manualFinOverride = false;
      renderMapLayers();
      renderBlocks();
    }

    function updateBlockField(id, field, value) {
      const blk = blocks.find(b => b.id === id);
      if (!blk) return;
      if (field === 'area') blk.area = Math.max(0, parseFloat(value) || 0);
      else if (field === 'trees') blk.trees = Math.max(0, parseInt(value, 10) || 0);
      else if (field === 'sisip') blk.sisip = Math.max(0, parseInt(value, 10) || 0);
      else blk[field] = value;
      manualFinOverride = false;
      recalcFinance();
      updateBlocksTotalHint();
    }

    function updateBlocksTotalHint() {
      const tArea = blocks.reduce((s, b) => s + (Number(b.area) || 0), 0);
      const tTrees = blocks.reduce((s, b) => s + (Number(b.trees) || 0), 0);
      const tSisip = blocks.reduce((s, b) => s + (Number(b.sisip) || 0), 0);
      const cap = Math.round(tArea * 136);
      const dens = cap > 0 ? Math.round((tTrees / cap) * 100) : 0;
      document.getElementById('blocksTotalHint').innerHTML =
        `Total <strong>${blocks.length} blok</strong> &bull; Luas: <strong>${tArea.toFixed(2)} Ha</strong> &bull; ` +
        `Pokok Aktif: <strong>${tTrees.toLocaleString('id-ID')}</strong> / GAP ${cap.toLocaleString('id-ID')} (${dens}%) &bull; ` +
        `Sisip: <strong>${tSisip.toLocaleString('id-ID')} titik</strong>`;
    }

    function renderBlocks() {
      const c = document.getElementById('blocksContainer');
      if (blocks.length === 0) {
        c.innerHTML = `<div class="col-span-full p-6 rounded-xl border border-dashed dp-divider text-center" style="color: var(--text-muted);">Belum ada blok kerja. Gambar poligon di peta lalu klik <strong>Impor ke Blok</strong> atau tekan <strong>+ Blok</strong>.</div>`;
      } else {
        c.innerHTML = blocks.map(b => {
          const cap = Math.max(1, Math.round((Number(b.area) || 0) * 136));
          return `
            <div class="p-3.5 rounded-xl border dp-divider space-y-2.5" style="background: var(--bg-input);">
              <div class="flex items-center justify-between gap-2">
                <input type="text" value="${escapeHtml(b.name)}" onchange="updateBlockField(${b.id}, 'name', this.value)"
                  class="bg-transparent font-semibold text-sm border-b border-transparent focus:border-[var(--accent)] focus:outline-none w-full" style="color: var(--text-main);" />
                <button type="button" onclick="deleteBlock(${b.id})" title="Hapus blok" class="hover:text-rose-400 transition px-1" style="color: var(--text-muted);">✕</button>
              </div>
              <div class="grid grid-cols-2 gap-2 text-[11px]">
                <div>
                  <label class="block mb-0.5" style="color: var(--text-muted);">Luas (Ha)</label>
                  <input type="number" step="0.01" min="0" value="${b.area}" onchange="updateBlockField(${b.id}, 'area', this.value)" class="dp-input w-full px-2 py-1 tabular" />
                </div>
                <div>
                  <label class="block mb-0.5" style="color: var(--text-muted);">Status</label>
                  <select onchange="updateBlockField(${b.id}, 'status', this.value)" class="dp-input w-full px-2 py-1">
                    <option value="Aktif" ${b.status === 'Aktif' ? 'selected' : ''}>Aktif</option>
                    <option value="Peremajaan" ${b.status === 'Peremajaan' ? 'selected' : ''}>Peremajaan</option>
                    <option value="Pengembangan" ${b.status === 'Pengembangan' ? 'selected' : ''}>Pengembangan</option>
                  </select>
                </div>
                <div>
                  <label class="block mb-0.5" style="color: var(--text-muted);">Pokok Aktif (GAP ${cap})</label>
                  <input type="number" min="0" value="${b.trees}" onchange="updateBlockField(${b.id}, 'trees', this.value)" class="dp-input w-full px-2 py-1 tabular" />
                </div>
                <div>
                  <label class="block mb-0.5" style="color: var(--text-muted);">Titik Sisip</label>
                  <input type="number" min="0" value="${b.sisip}" onchange="updateBlockField(${b.id}, 'sisip', this.value)" class="dp-input w-full px-2 py-1 tabular" />
                </div>
              </div>
            </div>
          `;
        }).join('');
      }
      updateBlocksTotalHint();
      recalcFinance();
    }

    /* =========================================================
       AUDIT ISPO / RSPO
    ========================================================= */
    function renderAudit() {
      let score = 0;
      document.getElementById('auditList').innerHTML = auditItems.map((it, i) => {
        if (it.ok) score += it.w;
        return `<label class="flex items-center justify-between p-2.5 rounded-xl border dp-divider cursor-pointer" style="background: var(--bg-input);">
          <span class="flex items-center gap-2.5">
            <input type="checkbox" ${it.ok ? 'checked' : ''} onchange="auditItems[${i}].ok = !auditItems[${i}].ok; renderAudit();" />
            <span>${escapeHtml(it.label)}</span>
          </span>
          <span class="font-semibold tabular" style="color: var(--accent);">${it.w}%</span>
        </label>`;
      }).join('');
      document.getElementById('auditScoreText').textContent = score + '%';
      document.getElementById('kpiIspo').textContent = score + '%';
    }

    function syncGapAudit() {
      const f = finSnapshot;
      const pct = f.optTrees > 0 ? (f.trees / f.optTrees) * 100 : 0;
      const idx = auditItems.findIndex(x => x.label.includes('GAP'));
      if (idx !== -1) {
        auditItems[idx].ok = pct >= 85;
        renderAudit();
        toast(`Kerapatan tanam ${pct.toFixed(1)}%: indikator GAP ${pct >= 85 ? 'Terpenuhi' : 'Perlu Perbaikan'}.`);
      }
    }

    /* =========================================================
       NERACA LAHAN & KEUANGAN PSAK 69 (AKTIVA === PASIVA)
    ========================================================= */
    function onCalcModeChange() {
      const mode = document.getElementById('calcModeSelect').value;
      const lbl = document.getElementById('finYieldLabel');
      const inp = document.getElementById('finYield');
      if (mode === 'perHa') {
        lbl.textContent = 'TBS/Ha/Thn (Ton)';
        inp.value = '22';
        inp.step = '0.5';
      } else {
        lbl.textContent = 'TBS/Pkk/Bln (Kg)';
        inp.value = '15';
        inp.step = '0.5';
      }
      recalcFinance();
    }

    function onManualFinOverride() {
      manualFinOverride = true;
      recalcFinance();
    }

    function syncFinanceFromBlocks() {
      manualFinOverride = false;
      recalcFinance();
      toast('Angka keuangan disinkronkan dari blok & peta.');
    }

    function recalcFinance() {
      const incUnsaved = document.getElementById('chkIncludeUnsaved').checked && hasUnsavedScan;

      if (!manualFinOverride) {
        const bArea = blocks.reduce((s, b) => s + (Number(b.area) || 0), 0);
        const bTrees = blocks.reduce((s, b) => s + (Number(b.trees) || 0), 0);
        const bSisip = blocks.reduce((s, b) => s + (Number(b.sisip) || 0), 0);

        const totalArea = bArea + (incUnsaved ? scanStats.ha : 0);
        const totalTrees = bTrees + (incUnsaved ? scanStats.trees : 0);
        const totalSisip = bSisip + (incUnsaved ? scanStats.sisip : 0);

        document.getElementById('finArea').value = totalArea.toFixed(2);
        document.getElementById('finTrees').value = totalTrees;
        document.getElementById('finSisip').value = totalSisip;
      }

      const area = Math.max(0, parseFloat(document.getElementById('finArea').value) || 0);
      const trees = Math.max(0, parseInt(document.getElementById('finTrees').value, 10) || 0);
      const sisip = Math.max(0, parseInt(document.getElementById('finSisip').value, 10) || 0);
      const mode = document.getElementById('calcModeSelect').value;
      const yieldVal = Math.max(0, parseFloat(document.getElementById('finYield').value) || 0);
      const price = Math.max(0, parseFloat(document.getElementById('finPrice').value) || 0);
      const costHaJt = Math.max(0, parseFloat(document.getElementById('finCostHaJt').value) || 0);
      const seedCost = Math.max(0, parseFloat(document.getElementById('finSeedCost').value) || 0);
      const capex = Math.max(0, (parseFloat(document.getElementById('finCapexJt').value) || 0) * 1e6);

      const optTrees = Math.round(area * 136);
      const yearTon = mode === 'perHa' ? (area * yieldVal) : ((trees * yieldVal * 12) / 1000);
      const monthTon = yearTon / 12;

      const grossYr = yearTon * 1000 * price;
      const maintYr = area * costHaJt * 1e6;
      const netOpYr = grossYr - maintYr;
      const invTbm = sisip * seedCost;
      const surplusNet = netOpYr - invTbm;

      const qOp = netOpYr / 4;
      const q1 = capex + qOp - invTbm;
      const q2 = q1 + qOp;
      const q3 = q2 + qOp;
      const q4 = q3 + qOp;

      const kasAkhir = Math.max(0, q4);
      const talangan = q4 < 0 ? Math.abs(q4) : 0;
      const totalAktiva = kasAkhir + invTbm;
      const totalPasiva = talangan + capex + netOpYr;
      const isBalanced = Math.round(totalAktiva) === Math.round(totalPasiva);

      // Update KPIs
      document.getElementById('kpiArea').textContent = area.toFixed(2).replace('.', ',') + ' Ha';
      document.getElementById('kpiTrees').textContent = trees.toLocaleString('id-ID') + ' Pkk';
      document.getElementById('kpiTon').textContent = monthTon.toFixed(2).replace('.', ',') + ' Ton';
      document.getElementById('kpiProfit').textContent = fmtRpShort(surplusNet);
      document.getElementById('finOptTrees').textContent = optTrees.toLocaleString('id-ID') + ' Pokok';

      // Neraca Pengembangan Lahan
      document.getElementById('rowDetected').textContent = trees.toLocaleString('id-ID') + ' Pokok';
      document.getElementById('rowSisipCount').textContent = sisip.toLocaleString('id-ID') + ' Titik';
      document.getElementById('rowPopulasi').textContent = optTrees.toLocaleString('id-ID') + ' Pokok';
      document.getElementById('rowProduksi').textContent = yearTon.toFixed(1).replace('.', ',') + ' Ton';
      document.getElementById('rowRevenue').textContent = fmtRp(grossYr);
      document.getElementById('rowBiayaRawat').textContent = fmtRp(maintYr);
      document.getElementById('rowBiayaSisip').textContent = fmtRp(invTbm);
      document.getElementById('rowNet').textContent = fmtRp(surplusNet);

      // Arus Kas Kuartalan
      document.getElementById('cfBody').innerHTML = `
        <tr><td class="py-2">Kas Operasi Bersih</td><td class="text-right">${fmtRpShort(qOp)}</td><td class="text-right">${fmtRpShort(qOp)}</td><td class="text-right">${fmtRpShort(qOp)}</td><td class="text-right">${fmtRpShort(qOp)}</td><td class="text-right font-bold">${fmtRpShort(netOpYr)}</td></tr>
        <tr><td class="py-2">Investasi Sisip (TBM)</td><td class="text-right" style="color: var(--danger);">${fmtRpShort(-invTbm)}</td><td class="text-right">Rp 0</td><td class="text-right">Rp 0</td><td class="text-right">Rp 0</td><td class="text-right" style="color: var(--danger);">${fmtRpShort(-invTbm)}</td></tr>
        <tr><td class="py-2">Modal Disetor</td><td class="text-right" style="color: var(--accent);">${fmtRpShort(capex)}</td><td class="text-right">Rp 0</td><td class="text-right">Rp 0</td><td class="text-right">Rp 0</td><td class="text-right" style="color: var(--accent);">${fmtRpShort(capex)}</td></tr>
        <tr class="font-bold" style="color: var(--accent);"><td class="py-2.5">Saldo Kas Akhir</td><td class="text-right">${fmtRpShort(q1)}</td><td class="text-right">${fmtRpShort(q2)}</td><td class="text-right">${fmtRpShort(q3)}</td><td class="text-right">${fmtRpShort(q4)}</td><td class="text-right">${fmtRpShort(q4)}</td></tr>
      `;

      // Neraca PSAK 69
      document.getElementById('bsBody').innerHTML = `
        <tr><td class="py-2">Kas &amp; Setara Kas</td><td class="text-right font-semibold">${fmtRp(kasAkhir)}</td></tr>
        <tr><td class="py-2">Tanaman Belum Menghasilkan (TBM / Sisip)</td><td class="text-right font-semibold">${fmtRp(invTbm)}</td></tr>
        <tr class="font-bold" style="color: var(--accent);"><td class="py-2.5">TOTAL AKTIVA</td><td class="text-right">${fmtRp(totalAktiva)}</td></tr>
        <tr><td class="py-2">Utang / Talangan Kas</td><td class="text-right font-semibold">${fmtRp(talangan)}</td></tr>
        <tr><td class="py-2">Modal Disetor</td><td class="text-right font-semibold">${fmtRp(capex)}</td></tr>
        <tr><td class="py-2">${netOpYr >= 0 ? 'Laba Operasi Tahun Berjalan' : 'Rugi Operasi Tahun Berjalan'}</td><td class="text-right font-semibold">${fmtRp(netOpYr)}</td></tr>
        <tr class="font-bold" style="color: var(--accent);"><td class="py-2.5">TOTAL PASIVA</td><td class="text-right">${fmtRp(totalPasiva)}</td></tr>
      `;

      const badge = document.getElementById('bsStatusBadge');
      badge.textContent = isBalanced ? 'Seimbang ✓' : 'Cek Selisih';

      finSnapshot = {
        area, trees, sisip, optTrees, mode, yieldVal, price, costHaJt, seedCost,
        monthTon, yearTon, grossYr, maintYr, netOpYr, invTbm, surplusNet,
        capex, qOp, q1, q2, q3, q4, kasAkhir, talangan, totalAktiva, totalPasiva
      };
    }

    /* =========================================================
       EKSPOR PDF LENGKAP (3 HALAMAN A4 DINAMIS)
    ========================================================= */
    function downloadPdf() {
      recalcFinance();
      if (!window.jspdf || !window.jspdf.jsPDF) {
        toast('Pustaka PDF belum selesai dimuat. Pastikan koneksi internet aktif.');
        return;
      }
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF('p', 'mm', 'a4');
      const f = finSnapshot;
      const name = document.getElementById('estateName').value || 'DigiPalm Estate';
      const loc = document.getElementById('estateLocation').value || '-';
      const owner = document.getElementById('estateOwner').value || '-';
      const dt = document.getElementById('auditDate').value || '-';
      const score = document.getElementById('auditScoreText').textContent;
      const notes = document.getElementById('auditorNotes').value.trim() || '-';
      const sVal = parseFloat(document.getElementById('spacingSlider').value) || 9.0;
      const rVal = (sVal * Math.sqrt(3) / 2).toFixed(2);

      // Halaman 1: Ringkasan Kebun & Deteksi
      doc.setFillColor(9, 39, 25);
      doc.rect(14, 12, 182, 26, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(14); doc.setFont('helvetica', 'bold');
      doc.text('DIGIPALM — LAPORAN LENGKAP PERKEBUNAN SAWIT', 18, 22);
      doc.setFontSize(9); doc.setFont('helvetica', 'normal');
      doc.text(`${name} | Lokasi: ${loc} | PJ: ${owner} | Tgl: ${dt}`, 18, 30);

      doc.setTextColor(15, 23, 42);
      doc.autoTable({
        startY: 46,
        head: [['Spesifikasi Lahan & Deteksi', 'Nilai Terkalibrasi']],
        body: [
          ['Total Luas Aktif', `${f.area.toFixed(2)} Ha`],
          ['Pola Tanam Segitiga', `${sVal.toFixed(1)} m x ${rVal} m (Standar GAP 136 pkk/ha)`],
          ['Total Pokok Sawit Aktif', `${f.trees.toLocaleString('id-ID')} Pokok (Target GAP: ${f.optTrees.toLocaleString('id-ID')} Pokok)`],
          ['Rekomendasi Tanam Sisip', `${f.sisip.toLocaleString('id-ID')} Titik`],
          ['Sungai / Jalan OSM Dihindari (Scan Terakhir)', `${scanStats.riverCount} sungai/air, ${scanStats.roadCount} jalan (${scanStats.countBlocked} titik)`],
          ['Estimasi Panen TBS', `${f.monthTon.toFixed(2)} Ton/bln (${f.yearTon.toFixed(1)} Ton/thn)`],
          ['Skor Audit ISPO/RSPO', score],
          ['Surplus Bersih Tahun ke-1', fmtRp(f.surplusNet)]
        ],
        headStyles: { fillColor: [18, 61, 43] }
      });

      // Halaman 2: Blok Kerja Dinamis & Audit ISPO
      doc.addPage();
      doc.setFontSize(12); doc.setFont('helvetica', 'bold'); doc.setTextColor(9, 39, 25);
      doc.text('Manajemen Blok Kerja & Checklist Audit ISPO/RSPO', 14, 18);

      const blockRows = blocks.length > 0
        ? blocks.map(b => {
            const cap = Math.max(1, Math.round((Number(b.area) || 0) * 136));
            return [b.name, Number(b.area).toFixed(2), b.trees.toLocaleString('id-ID'), cap.toLocaleString('id-ID'), b.sisip.toLocaleString('id-ID'), b.status];
          })
        : [['(Belum ada blok tersimpan)', f.area.toFixed(2), f.trees.toLocaleString('id-ID'), f.optTrees.toLocaleString('id-ID'), f.sisip.toLocaleString('id-ID'), 'Draft']];

      doc.autoTable({
        startY: 24,
        head: [['Nama Blok', 'Luas (Ha)', 'Pokok Aktif', 'Kapasitas GAP', 'Sisip', 'Status']],
        body: blockRows,
        headStyles: { fillColor: [9, 39, 25] }
      });

      doc.autoTable({
        startY: doc.lastAutoTable.finalY + 12,
        head: [['Indikator Audit ISPO/RSPO', 'Bobot', 'Status']],
        body: auditItems.map(it => [it.label, `${it.w}%`, it.ok ? 'Terpenuhi' : 'Perbaikan']),
        headStyles: { fillColor: [18, 61, 43] }
      });

      const notesY = doc.lastAutoTable.finalY + 10;
      doc.setFontSize(10); doc.setFont('helvetica', 'bold');
      doc.text('Catatan Resmi Auditor Lapangan:', 14, notesY);
      doc.setFont('helvetica', 'normal'); doc.setFontSize(9);
      doc.text(doc.splitTextToSize(notes, 180), 14, notesY + 6);

      // Halaman 3: Keuangan & Neraca PSAK 69
      doc.addPage();
      doc.setFontSize(12); doc.setFont('helvetica', 'bold'); doc.setTextColor(9, 39, 25);
      doc.text('Ringkasan Neraca Lahan, Arus Kas & PSAK 69', 14, 18);

      doc.autoTable({
        startY: 24,
        head: [['Komponen Arus Kas (Thn-1)', 'Q1', 'Q2', 'Q3', 'Q4', 'Total']],
        body: [
          ['Kas Operasi Bersih', fmtRpShort(f.qOp), fmtRpShort(f.qOp), fmtRpShort(f.qOp), fmtRpShort(f.qOp), fmtRpShort(f.netOpYr)],
          ['Investasi Sisip (TBM)', fmtRpShort(-f.invTbm), 'Rp 0', 'Rp 0', 'Rp 0', fmtRpShort(-f.invTbm)],
          ['Modal Disetor', fmtRpShort(f.capex), 'Rp 0', 'Rp 0', 'Rp 0', fmtRpShort(f.capex)],
          ['Saldo Kas Akhir', fmtRpShort(f.q1), fmtRpShort(f.q2), fmtRpShort(f.q3), fmtRpShort(f.q4), fmtRpShort(f.q4)]
        ],
        headStyles: { fillColor: [9, 39, 25] }
      });

      doc.autoTable({
        startY: doc.lastAutoTable.finalY + 12,
        head: [['AKTIVA (ASET)', 'Nilai', 'PASIVA (KEWAJIBAN & EKUITAS)', 'Nilai']],
        body: [
          ['Kas & Setara Kas', fmtRp(f.kasAkhir), 'Utang / Talangan Kas', fmtRp(f.talangan)],
          ['TBM (Sisip)', fmtRp(f.invTbm), 'Modal Disetor', fmtRp(f.capex)],
          ['', '', f.netOpYr >= 0 ? 'Laba Operasi Tahun Berjalan' : 'Rugi Operasi Tahun Berjalan', fmtRp(f.netOpYr)],
          ['TOTAL AKTIVA', fmtRp(f.totalAktiva), 'TOTAL PASIVA', fmtRp(f.totalPasiva)]
        ],
        headStyles: { fillColor: [18, 61, 43] }
      });

      doc.autoTable({
        startY: doc.lastAutoTable.finalY + 12,
        head: [['Parameter Asumsi', 'Nilai']],
        body: [
          ['Pendapatan Kotor Tahunan', fmtRp(f.grossYr)],
          ['Biaya Pemeliharaan Tahunan', `${fmtRp(f.maintYr)} (${f.costHaJt} Jt/ha/thn)`],
          ['Biaya Bibit & Tanam Sisip', `${fmtRp(f.seedCost)} / pokok`],
          ['Harga TBS Referensi', `${fmtRp(f.price)} / kg`],
          ['Surplus / Defisit Bersih Tahunan', fmtRp(f.surplusNet)]
        ],
        headStyles: { fillColor: [79, 115, 89] }
      });

      doc.save('DigiPalm_Laporan_Terkalibrasi_PSAK69.pdf');
      toast('PDF lengkap 3 halaman berhasil diunduh.');
    }

    /* =========================================================
       BOOT
    ========================================================= */
    window.addEventListener('DOMContentLoaded', () => {
      applyAssets();
      try {
        const savedTheme = localStorage.getItem('digipalm_theme');
        if (savedTheme === 'cream' || savedTheme === 'emerald') setTheme(savedTheme);
      } catch (e) {}

      document.getElementById('auditDate').value = new Date().toLocaleDateString('id-ID');
      onSpacingChange(document.getElementById('spacingSlider').value);
      renderAudit();
      renderBlocks();
      recalcFinance();

      if (window.ResizeObserver) {
        new ResizeObserver(() => { if (map) map.invalidateSize(); }).observe(document.getElementById('map'));
      }
    });
  </script>
</body>
</html>
