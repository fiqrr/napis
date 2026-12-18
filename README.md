<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DigiPalm — Pemetaan Satelit, Deteksi Tajuk & Neraca Lahan</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <!-- Leaflet CSS & JS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #fafaf6;
      color: #2c4032;
      overflow-x: hidden;
    }

    /* Fading halus agar foto sawit golden hour menyatu mulus ke background krem */
    .hero-img-fade {
      -webkit-mask-image: linear-gradient(90deg, rgba(0,0,0,0) 0%, rgba(0,0,0,0.45) 26%, rgba(0,0,0,1) 60%, rgba(0,0,0,1) 100%);
      mask-image: linear-gradient(90deg, rgba(0,0,0,0) 0%, rgba(0,0,0,0.45) 26%, rgba(0,0,0,1) 60%, rgba(0,0,0,1) 100%);
    }
    .hero-golden-overlay {
      background:
        linear-gradient(90deg, #fafaf6 0%, rgba(250,250,246,0.92) 32%, rgba(250,250,246,0.16) 64%, rgba(250,250,246,0.06) 100%),
        linear-gradient(180deg, rgba(250,250,246,0.32) 0%, rgba(250,250,246,0) 20%, rgba(250,250,246,0) 76%, #fafaf6 100%);
    }

    /* Transisi halus tombol Pelajari Lebih Lanjut */
    .btn-smooth {
      transition: all 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .btn-smooth:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 24px -10px rgba(79, 115, 89, 0.28);
    }
    .btn-smooth .arrow-icon {
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .btn-smooth:hover .arrow-icon {
      transform: translateX(5px);
    }

    .leaflet-container { font-family: 'Inter', sans-serif; background: #e8ece5; }
    .leaflet-control-zoom a {
      background-color: #ffffff !important;
      color: #4f7359 !important;
      border-color: #dce2d8 !important;
    }

    @keyframes scanline {
      0% { top: 0%; opacity: 0.9; }
      50% { opacity: 1; }
      100% { top: 100%; opacity: 0.9; }
    }
    .ai-scanline {
      position: absolute; left: 0; right: 0; height: 3px; z-index: 500;
      background: linear-gradient(90deg, transparent, #4f7359, #e5b869, #4f7359, transparent);
      box-shadow: 0 0 16px 4px rgba(212, 160, 75, 0.6);
      animation: scanline 1.4s ease-in-out infinite;
      pointer-events: none;
    }
  </style>
</head>
<body class="antialiased selection:bg-[#e5b869]/40 selection:text-[#2c4032]">

  <!-- NAVBAR (Dengan Logo DigiPalm Embedded SVG — Pasti Muncul!) -->
  <header class="fixed top-0 inset-x-0 z-50 backdrop-blur-md bg-[#fafaf6]/92 border-b border-[#5c8266]/15">
    <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
      <a href="#" class="flex items-center gap-2.5">
        <svg class="h-10 w-10 shrink-0" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo DigiPalm">
          <!-- Huruf D (Hijau Sage) -->
          <path d="M22 18 H54 C74 18 86 31 86 50 C86 69 74 82 54 82 H38 V69 H54 C66 69 73 61 73 50 C73 39 66 31 54 31 H22 V18 Z" fill="#5c8266"/>
          <!-- Aksen Dalam D (Hijau Sage Tua) -->
          <path d="M22 31 H52 C62 31 69 38 69 50 C69 62 62 69 52 69 H38 V57 H50 C55 57 57 54 57 50 C57 46 55 43 50 43 H22 V31 Z" fill="#4f7359"/>
          <!-- Huruf P / Pelepah (Emas Lembut) -->
          <path d="M20 84 V56 C20 45 27 38 38 38 H56 C61 38 64 41 64 45 C64 49 61 52 56 52 H40 C35 52 33 55 33 60 V73 C33 79 27 84 20 84 Z" fill="#e5b869"/>
          <path d="M36 82 C36 69 44 60 58 60 C52 72 45 79 36 82 Z" fill="#d4a04b"/>
        </svg>
        <span class="font-bold tracking-tight text-xl text-[#4f7359]">Digi<span class="text-[#d4a04b]">Palm</span></span>
      </a>
      <nav class="hidden md:flex items-center gap-8 text-sm text-[#4f7359]/80 font-medium">
        <a href="#platform" class="hover:text-[#d4a04b] transition-colors">Platform</a>
        <a href="#peta-satelit" class="hover:text-[#d4a04b] transition-colors">Peta & Deteksi AI</a>
        <a href="#blok-kerja" class="hover:text-[#d4a04b] transition-colors">Blok Kerja</a>
        <a href="#neraca-pemodelan" class="hover:text-[#d4a04b] transition-colors">Neraca & Ringkasan</a>
      </nav>
      <a href="#peta-satelit" class="px-5 py-2 rounded-full text-xs font-semibold bg-[#4f7359] hover:bg-[#3f5d47] text-white transition-all shadow-sm">
        Buka Peta
      </a>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section class="relative min-h-[88vh] flex items-center pt-16 overflow-hidden">
    <div class="absolute inset-0 z-0">
      <img
        src="https://images.pexels.com/photos/32444117/pexels-photo-32444117.jpeg?auto=compress&cs=tinysrgb&w=1920"
        alt="Perkebunan Kelapa Sawit Aerial Golden Hour"
        class="w-full h-full object-cover object-center hero-img-fade brightness-[1.06] contrast-[1.08] saturate-[1.16] sepia-[0.14]"
      />
      <div class="absolute inset-0 bg-gradient-to-tr from-transparent via-[#e5b869]/18 to-[#d4a04b]/26 pointer-events-none"></div>
      <div class="absolute inset-0 hero-golden-overlay pointer-events-none"></div>
    </div>

    <div class="relative z-10 max-w-7xl mx-auto px-6 py-20 w-full">
      <div class="max-w-xl">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/85 border border-[#4f7359]/20 text-[#4f7359] text-xs font-semibold mb-6 shadow-sm backdrop-blur-sm">
          <span class="w-2 h-2 rounded-full bg-[#d4a04b]"></span>
          DigiPalm • Satelit HD & Analisis Lahan
        </div>
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-[1.08] text-[#2c4032] mb-6">
          Manajemen Kebun Sawit <span class="text-[#4f7359]">Presisi & Terukur</span>
        </h1>
        <p class="text-base sm:text-lg text-[#3e5244] leading-relaxed mb-9">
          Cari lokasi kebun langsung dari citra satelit HD, gambar batas lahan secara presisi, hitung seluruh populasi tajuk, dan dapatkan ringkasan neraca lahan otomatis dari hasil pemindaian.
        </p>
        <div class="flex flex-wrap items-center gap-4">
          <a href="#peta-satelit" class="px-7 py-3.5 rounded-full bg-[#4f7359] hover:bg-[#3f5d47] text-white font-semibold text-sm transition-all shadow-md hover:-translate-y-0.5">
            Mulai Analisis Peta
          </a>
          <a href="#platform" class="btn-smooth inline-flex items-center gap-2.5 px-7 py-3.5 rounded-full bg-white/90 border border-[#4f7359]/20 text-[#2c4032] font-semibold text-sm shadow-sm">
            <span>Pelajari Lebih Lanjut</span>
            <svg class="arrow-icon w-4 h-4 text-[#d4a04b]" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
            </svg>
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- RINGKASAN PLATFORM -->
  <section id="platform" class="max-w-7xl mx-auto px-6 py-20 border-t border-[#4f7359]/10">
    <div class="grid md:grid-cols-3 gap-6">
      <div class="p-7 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm hover:shadow-md transition-all">
        <div class="w-11 h-11 rounded-xl bg-[#4f7359]/10 text-[#4f7359] flex items-center justify-center mb-4">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/></svg>
        </div>
        <h3 class="text-lg font-bold text-[#2c4032] mb-2">Citra Satelit HD & Pencarian</h3>
        <p class="text-sm text-[#4f6354] leading-relaxed">Akses langsung citra satelit beresolusi tinggi dengan dukungan zoom mendalam hingga level tajuk serta pencarian lokasi atau koordinat instan.</p>
      </div>
      <div class="p-7 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm hover:shadow-md transition-all">
        <div class="w-11 h-11 rounded-xl bg-[#e5b869]/20 text-[#b88635] flex items-center justify-center mb-4">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 5a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1H5a1 1 0 01-1-1V5zm10 0a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1h-4a1 1 0 01-1-1V5zM4 15a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1H5a1 1 0 01-1-1v-4zm10 0a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1h-4a1 1 0 01-1-1v-4z"/></svg>
        </div>
        <h3 class="text-lg font-bold text-[#2c4032] mb-2">Deteksi Menyeluruh Dalam Poligon</h3>
        <p class="text-sm text-[#4f6354] leading-relaxed">Pemindaian mencakup 100% seluruh area batas poligon yang Anda gambar untuk menghitung tajuk eksisting dan titik sisip sehat.</p>
      </div>
      <div class="p-7 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm hover:shadow-md transition-all">
        <div class="w-11 h-11 rounded-xl bg-[#4f7359]/10 text-[#4f7359] flex items-center justify-center mb-4">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
        </div>
        <h3 class="text-lg font-bold text-[#2c4032] mb-2">Integrasi Otomatis ke Neraca</h3>
        <p class="text-sm text-[#4f6354] leading-relaxed">Setiap hasil pemindaian langsung diteruskan ke ringkasan lahan dan tabel neraca untuk kalkulasi kebutuhan bibit sisip, TBS, dan laba bersih.</p>
      </div>
    </div>
  </section>

  <!-- PETA SATELIT HD, SEARCH LOKASI, GAMBAR POLIGON & AI DETEKSI -->
  <section id="peta-satelit" class="max-w-7xl mx-auto px-6 py-16 border-t border-[#4f7359]/10">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
      <div>
        <h2 class="text-2xl sm:text-3xl font-bold text-[#2c4032]">Peta Satelit HD & Deteksi Tajuk AI</h2>
        <p class="text-sm text-[#4f6354] mt-1">Cari lokasi kebun, gambar batas lahan di peta, lalu aktifkan AI untuk memindai seluruh poligon.</p>
      </div>
      <div class="flex items-center gap-4 text-xs font-medium text-[#2c4032]">
        <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#4f7359]"></span> Tajuk Terdeteksi</span>
        <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#d4a04b]"></span> Rekomendasi Sisip</span>
      </div>
    </div>

    <div class="grid lg:grid-cols-12 gap-6 items-start">
      <div class="lg:col-span-8">
        <div class="rounded-2xl overflow-hidden border border-[#4f7359]/20 bg-white shadow-md">
          <div class="p-3 bg-white border-b border-[#4f7359]/10 flex flex-wrap items-center gap-2">
            <form id="searchForm" class="flex-1 min-w-[220px] flex gap-2">
              <input
                id="searchInput"
                type="text"
                placeholder="Cari lokasi / kebun (cth: Dumai, Riau atau 0.5071, 101.4478)..."
                class="flex-1 px-3.5 py-2 rounded-xl bg-[#fafaf6] border border-[#4f7359]/20 text-sm text-[#2c4032] focus:outline-none focus:border-[#4f7359]"
              />
              <button type="submit" class="px-4 py-2 rounded-xl bg-[#4f7359] hover:bg-[#3f5d47] text-white text-xs font-semibold transition">
                Cari Lokasi
              </button>
            </form>
            <button id="btnToggleDraw" class="px-3.5 py-2 rounded-xl bg-[#e5b869]/20 hover:bg-[#e5b869]/35 border border-[#d4a04b]/50 text-[#7d5a1f] text-xs font-semibold transition">
              Mode Gambar Titik: MATI
            </button>
          </div>

          <div class="relative w-full h-[500px]">
            <div id="satMap" class="w-full h-full z-10"></div>
            <div id="scanOverlay" class="hidden absolute inset-0 bg-[#4f7359]/15 z-[450] pointer-events-none">
              <div class="ai-scanline"></div>
            </div>
          </div>

          <div class="px-4 py-2.5 bg-[#fafaf6] border-t border-[#4f7359]/10 flex flex-wrap justify-between gap-2 text-xs text-[#4f6354]">
            <span id="drawHint">Aktifkan "Mode Gambar Titik" lalu klik di peta untuk membuat batas lahan.</span>
            <span id="coordInfo" class="font-medium text-[#4f7359]">Zoom HD • 0.5071°, 101.4478°</span>
          </div>
        </div>
      </div>

      <div class="lg:col-span-4 space-y-4">
        <div class="p-5 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm space-y-4">
          <h3 class="text-sm font-bold text-[#2c4032]">Kontrol Lahan & AI</h3>
          <div class="p-3 rounded-xl bg-[#fafaf6] border border-[#4f7359]/12 flex justify-between items-center">
            <span class="text-xs text-[#4f6354]">Luas Poligon Digambar</span>
            <span id="polyAreaDisplay" class="text-sm font-bold text-[#4f7359]">0.00 ha</span>
          </div>
          <div>
            <div class="flex justify-between items-center mb-1.5">
              <label class="text-xs font-semibold text-[#2c4032]">Jarak Tanam Sehat</label>
              <span id="spacingVal" class="text-xs font-bold text-[#b88635]">9.0 m</span>
            </div>
            <input id="spacingSlider" type="range" min="7" max="12" step="0.5" value="9" class="w-full accent-[#4f7359] cursor-pointer" />
          </div>
          <button id="btnRunAI" class="w-full py-3 rounded-xl bg-[#4f7359] hover:bg-[#3f5d47] text-white font-semibold text-sm transition shadow-sm">
            Aktifkan AI Deteksi Tajuk
          </button>
          <div class="grid grid-cols-2 gap-2">
            <button id="btnSavePolyToBlock" class="py-2 rounded-xl bg-[#e5b869]/20 hover:bg-[#e5b869]/35 border border-[#d4a04b]/50 text-[#7d5a1f] text-xs font-semibold transition">
              Impor ke Blok
            </button>
            <button id="btnResetDraw" class="py-2 rounded-xl bg-[#f1f3ee] hover:bg-[#e4e8df] text-[#4f6354] text-xs font-semibold transition">
              Hapus Poligon
            </button>
          </div>
        </div>

        <div class="p-5 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-[#2c4032]">Hasil Deteksi Area</h3>
            <span id="syncBadge" class="hidden text-[10px] font-semibold px-2 py-0.5 rounded-full bg-[#4f7359]/12 text-[#4f7359]">Terkirim ke Neraca ✓</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-[#4f7359]/10">
            <span class="text-xs text-[#4f6354]">Tajuk Terdeteksi</span>
            <span id="resTrees" class="text-lg font-bold text-[#4f7359]">0 Pohon</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-[#4f7359]/10">
            <span class="text-xs text-[#4f6354]">Rekomendasi Titik Sisip</span>
            <span id="resSisip" class="text-lg font-bold text-[#b88635]">0 Titik</span>
          </div>
          <div class="flex justify-between items-center py-1">
            <span class="text-xs text-[#4f6354]">Kepadatan Kanopi</span>
            <span id="resDensity" class="text-xs font-semibold text-[#4f7359]">Menunggu Scan</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- BLOK KERJA DINAMIS -->
  <section id="blok-kerja" class="max-w-7xl mx-auto px-6 py-16 border-t border-[#4f7359]/10">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
      <div>
        <h2 class="text-2xl sm:text-3xl font-bold text-[#2c4032]">Manajemen Blok Kerja</h2>
        <p class="text-sm text-[#4f6354] mt-1">Saat hasil deteksi AI diimpor, data otomatis di-reset dan dimulai dari Blok 1.</p>
      </div>
      <div class="flex items-center gap-2">
        <button id="btnResetBlocks" class="px-4 py-2.5 rounded-xl bg-[#f1f3ee] hover:bg-[#e4e8df] text-[#4f6354] font-semibold text-xs transition">
          Reset Blok
        </button>
        <button id="btnAddBlock" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-[#4f7359] hover:bg-[#3f5d47] text-white font-semibold text-sm transition shadow-sm">
          + Tambah Blok
        </button>
      </div>
    </div>
    <div id="blocksContainer" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
  </section>

  <!-- NERACA & RINGKASAN LAHAN -->
  <section id="neraca-pemodelan" class="max-w-7xl mx-auto px-6 py-16 border-t border-[#4f7359]/10">
    <div class="mb-8">
      <h2 class="text-2xl sm:text-3xl font-bold text-[#2c4032]">Ringkasan Lahan & Neraca Pengembangan</h2>
      <p class="text-sm text-[#4f6354] mt-1">Otomatis terisi dari hasil pemindaian AI terbaru dan akumulasi blok kerja aktif.</p>
    </div>

    <div id="scanSummaryCard" class="mb-6 p-5 rounded-2xl bg-[#4f7359]/8 border border-[#4f7359]/20 text-sm text-[#2c4032]">
      <div class="font-bold mb-1 text-[#4f7359]">Ringkasan Hasil Deteksi Terakhir</div>
      <p id="scanSummaryText" class="text-[#3e5244]">
        Belum ada pemindaian baru. Gambar poligon di peta dan tekan <strong>Aktifkan AI Deteksi Tajuk</strong> untuk mengirim ringkasan lahan otomatis ke neraca ini.
      </p>
    </div>

    <div class="grid lg:grid-cols-12 gap-6">
      <div class="lg:col-span-4 p-6 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm space-y-4">
        <h3 class="text-sm font-bold text-[#2c4032]">Parameter Asumsi</h3>
        <div>
          <label class="text-xs font-medium text-[#4f6354] block mb-1">Harga TBS (Rp / kg)</label>
          <input id="inpPrice" type="number" value="2850" step="50" class="w-full px-3 py-2 rounded-xl bg-[#fafaf6] border border-[#4f7359]/20 text-[#2c4032] text-sm focus:outline-none focus:border-[#4f7359]" />
        </div>
        <div>
          <label class="text-xs font-medium text-[#4f6354] block mb-1">Target Produktivitas (Ton TBS / ha / thn)</label>
          <input id="inpYield" type="number" value="22" step="0.5" class="w-full px-3 py-2 rounded-xl bg-[#fafaf6] border border-[#4f7359]/20 text-[#2c4032] text-sm focus:outline-none focus:border-[#4f7359]" />
        </div>
        <div>
          <label class="text-xs font-medium text-[#4f6354] block mb-1">Biaya Pemeliharaan (Rp Juta / ha / thn)</label>
          <input id="inpCostHa" type="number" value="18.5" step="0.5" class="w-full px-3 py-2 rounded-xl bg-[#fafaf6] border border-[#4f7359]/20 text-[#2c4032] text-sm focus:outline-none focus:border-[#4f7359]" />
        </div>
        <div>
          <label class="text-xs font-medium text-[#4f6354] block mb-1">Biaya Bibit & Tanam Sisip (Rp / pohon)</label>
          <input id="inpSeedCost" type="number" value="125000" step="5000" class="w-full px-3 py-2 rounded-xl bg-[#fafaf6] border border-[#4f7359]/20 text-[#2c4032] text-sm focus:outline-none focus:border-[#4f7359]" />
        </div>
      </div>

      <div class="lg:col-span-8 space-y-4">
        <div class="grid sm:grid-cols-3 gap-4">
          <div class="p-5 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm">
            <div class="text-xs text-[#607566] mb-1">Total Luas Aktif</div>
            <div id="kpiArea" class="text-2xl font-bold text-[#2c4032]">0 ha</div>
          </div>
          <div class="p-5 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm">
            <div class="text-xs text-[#607566] mb-1">Proyeksi Pendapatan / Thn</div>
            <div id="kpiRevenue" class="text-2xl font-bold text-[#4f7359]">Rp 0</div>
          </div>
          <div class="p-5 rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm">
            <div class="text-xs text-[#607566] mb-1">Estimasi Laba Bersih / Thn</div>
            <div id="kpiProfit" class="text-2xl font-bold text-[#b88635]">Rp 0</div>
          </div>
        </div>

        <div class="rounded-2xl bg-white border border-[#4f7359]/12 shadow-sm overflow-hidden">
          <table class="w-full text-sm text-left">
            <thead class="bg-[#4f7359]/10 text-[#2c4032] text-xs uppercase font-semibold">
              <tr>
                <th class="px-5 py-3">Komponen Neraca Lahan</th>
                <th class="px-5 py-3 text-right">Estimasi Nilai</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-[#4f7359]/10 text-[#3e5244]">
              <tr>
                <td class="px-5 py-3">Total Tajuk Terdeteksi (Akumulasi Blok & Scan AI)</td>
                <td id="rowDetected" class="px-5 py-3 text-right font-semibold text-[#4f7359]">0 Pokok</td>
              </tr>
              <tr>
                <td class="px-5 py-3">Total Rekomendasi Tanam Sisip</td>
                <td id="rowSisipCount" class="px-5 py-3 text-right font-semibold text-[#b88635]">0 Titik</td>
              </tr>
              <tr>
                <td class="px-5 py-3">Target Populasi Optimal (Standar 136 pokok/ha)</td>
                <td id="rowPopulasi" class="px-5 py-3 text-right font-semibold text-[#2c4032]">0 Pokok</td>
              </tr>
              <tr>
                <td class="px-5 py-3">Proyeksi Produksi TBS Tahunan</td>
                <td id="rowProduksi" class="px-5 py-3 text-right font-semibold text-[#2c4032]">0 Ton</td>
              </tr>
              <tr>
                <td class="px-5 py-3">Total Biaya Pemeliharaan Tahunan</td>
                <td id="rowBiayaRawat" class="px-5 py-3 text-right font-semibold text-[#b88635]">Rp 0</td>
              </tr>
              <tr>
                <td class="px-5 py-3">Investasi Sisip (Otomatis dari Hasil Scan AI)</td>
                <td id="rowBiayaSisip" class="px-5 py-3 text-right font-semibold text-[#b88635]">Rp 0</td>
              </tr>
              <tr class="bg-[#4f7359]/8">
                <td class="px-5 py-3.5 font-bold text-[#2c4032]">Surplus / Neraca Bersih Tahunan</td>
                <td id="rowNet" class="px-5 py-3.5 text-right font-bold text-[#4f7359]">Rp 0</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="border-t border-[#4f7359]/12 py-10 bg-white/60">
    <div class="max-w-7xl mx-auto px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-[#607566]">
      <div class="flex items-center gap-2">
        <svg class="h-7 w-7" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M22 18 H54 C74 18 86 31 86 50 C86 69 74 82 54 82 H38 V69 H54 C66 69 73 61 73 50 C73 39 66 31 54 31 H22 V18 Z" fill="#5c8266"/>
          <path d="M22 31 H52 C62 31 69 38 69 50 C69 62 62 69 52 69 H38 V57 H50 C55 57 57 54 57 50 C57 46 55 43 50 43 H22 V31 Z" fill="#4f7359"/>
          <path d="M20 84 V56 C20 45 27 38 38 38 H56 C61 38 64 41 64 45 C64 49 61 52 56 52 H40 C35 52 33 55 33 60 V73 C33 79 27 84 20 84 Z" fill="#e5b869"/>
          <path d="M36 82 C36 69 44 60 58 60 C52 72 45 79 36 82 Z" fill="#d4a04b"/>
        </svg>
        <span class="font-bold text-sm text-[#4f7359]">Digi<span class="text-[#d4a04b]">Palm</span></span>
      </div>
      <span>DigiPalm — Sistem Pemetaan Satelit HD, Deteksi Tajuk & Neraca Pengembangan Lahan</span>
    </div>
  </footer>

  <script>
    /* 1. PETA SATELIT HD (Google Satellite Tiles - Zoom hingga level 21) */
    const satMap = L.map('satMap', { center: [0.5071, 101.4478], zoom: 17, maxZoom: 21 });
    L.tileLayer('https://mt1.google.com/vt/lyrs=s&x={x}&y={y}&z={z}', {
      maxZoom: 21,
      maxNativeZoom: 20,
      attribution: '&copy; Google Satellite'
    }).addTo(satMap);

    satMap.on('moveend', () => {
      const c = satMap.getCenter();
      document.getElementById('coordInfo').textContent = `Zoom ${satMap.getZoom()} HD • ${c.lat.toFixed(4)}°, ${c.lng.toFixed(4)}°`;
    });

    document.getElementById('searchForm').addEventListener('submit', async e => {
      e.preventDefault();
      const q = document.getElementById('searchInput').value.trim();
      if (!q) return;
      const coordMatch = q.match(/^(-?\d+(\.\d+)?)\s*,\s*(-?\d+(\.\d+)?)$/);
      if (coordMatch) {
        satMap.setView([parseFloat(coordMatch[1]), parseFloat(coordMatch[3])], 18);
        return;
      }
      try {
        const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(q)}&limit=1`);
        const data = await res.json();
        if (data && data.length > 0) {
          satMap.setView([parseFloat(data[0].lat), parseFloat(data[0].lon)], 17);
        } else {
          alert('Lokasi tidak ditemukan. Coba nama daerah atau format koordinat (lat, lng).');
        }
      } catch (err) {
        alert('Gagal terhubung ke layanan pencarian lokasi.');
      }
    });

    /* 2. GAMBAR POLIGON / TITIK LAHAN & HITUNG LUAS */
    let drawMode = false;
    let polyPoints = [];
    let drawPolygon = null;
    const vertexLayer = L.layerGroup().addTo(satMap);
    const aiMarkerLayer = L.layerGroup().addTo(satMap);
    let lastPolyHa = 0;
    let lastTreeCount = 0;
    let lastSisipCount = 0;

    function calcPolygonAreaHa(latlngs) {
      if (latlngs.length < 3) return 0;
      const R = 6378137;
      let area = 0;
      for (let i = 0; i < latlngs.length; i++) {
        const p1 = latlngs[i];
        const p2 = latlngs[(i + 1) % latlngs.length];
        area += ((p2.lng - p1.lng) * Math.PI / 180) * (2 + Math.sin(p1.lat * Math.PI / 180) + Math.sin(p2.lat * Math.PI / 180));
      }
      return Math.abs(area * R * R / 2) / 10000;
    }

    function point
