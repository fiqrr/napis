<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website Saya</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f6f9;
      color: #222;
      line-height: 1.6;
    }

    header {
      background-color: #1e293b;
      color: #fff;
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    header h1 {
      font-size: 1.3rem;
    }

    nav a {
      color: #e2e8f0;
      text-decoration: none;
      margin-left: 1.2rem;
      font-size: 0.95rem;
    }

    nav a:hover {
      color: #38bdf8;
    }

    .hero {
      text-align: center;
      padding: 4rem 1.5rem;
      background: linear-gradient(135deg, #2563eb, #38bdf8);
      color: #fff;
    }

    .hero h2 {
      font-size: 2rem;
      margin-bottom: 0.75rem;
    }

    .hero p {
      max-width: 600px;
      margin: 0 auto 1.5rem;
      font-size: 1.05rem;
    }

    .btn {
      background-color: #fff;
      color: #1d4ed8;
      border: none;
      padding: 0.75rem 1.5rem;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
      font-size: 0.95rem;
    }

    .btn:hover {
      background-color: #e0f2fe;
    }

    main {
      max-width: 1000px;
      margin: 2.5rem auto;
      padding: 0 1.5rem;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
      margin-top: 1.5rem;
    }

    .card {
      background: #fff;
      padding: 1.5rem;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
    }

    .card h3 {
      margin-bottom: 0.5rem;
      color: #1e293b;
    }

    footer {
      text-align: center;
      padding: 1.5rem;
      background-color: #1e293b;
      color: #cbd5e1;
      margin-top: 3rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>NamaWebsite</h1>
    <nav>
      <a href="#beranda">Beranda</a>
      <a href="#tentang">Tentang</a>
      <a href="#kontak">Kontak</a>
    </nav>
  </header>

  <section class="hero" id="beranda">
    <h2>Selamat Datang di Website Saya</h2>
    <p>Ini adalah halaman utama sederhana yang sudah responsif dan bisa langsung kamu ubah sesuai kebutuhan proyekmu.</p>
    <button class="btn" id="tombolAksi">Klik di Sini</button>
  </section>

  <main id="tentang">
    <h2>Bagian Utama</h2>
    <div class="cards">
      <div class="card">
        <h3>Fitur 1</h3>
        <p>Tulis deskripsi singkat tentang layanan, materi, atau proyek kamu di bagian ini.</p>
      </div>
      <div class="card">
        <h3>Fitur 2</h3>
        <p>Tampilannya otomatis menyesuaikan ukuran layar HP, tablet, maupun laptop.</p>
      </div>
      <div class="card">
        <h3>Fitur 3</h3>
        <p>Tambahkan gambar, tautan, atau bagian baru dengan mudah langsung di file ini.</p>
      </div>
    </div>
  </main>

  <footer id="kontak">
    <p>&copy; 2026 NamaWebsite. Dibuat dengan HTML, CSS, & JavaScript.</p>
  </footer>

  <script>
    const tombol = document.getElementById('tombolAksi');
    tombol.addEventListener('click', () => {
      alert('Halo! File index.html kamu sudah berjalan dengan baik.');
    });
  </script>

</body>
</html>
