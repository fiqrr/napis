<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kumpulan Komponen HTML Lengkap</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f6f9;
      color: #333;
      line-height: 1.6;
    }

    /* 1. LANDING PAGE (Navbar & Hero) */
    nav {
      background-color: #1e293b;
      color: white;
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav .logo {
      font-size: 1.4rem;
      font-weight: bold;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.5rem;
    }

    nav a {
      color: #e2e8f0;
      text-decoration: none;
      transition: color 0.2s;
    }

    nav a:hover {
      color: #38bdf8;
    }

    .hero {
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      color: white;
      text-align: center;
      padding: 4rem 2rem;
    }

    .hero h1 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
    }

    .hero p {
      font-size: 1.1rem;
      margin-bottom: 1.5rem;
      opacity: 0.9;
    }

    .btn {
      display: inline-block;
      background-color: #38bdf8;
      color: #0f172a;
      padding: 0.75rem 1.5rem;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
      border: none;
      cursor: pointer;
    }

    .btn:hover {
      background-color: #0ea5e9;
      color: white;
    }

    /* Layout Kontainer Utama */
    .container {
      max-width: 1100px;
      margin: 2.5rem auto;
      padding: 0 1.5rem;
    }

    section {
      margin-bottom: 4rem;
    }

    section h2 {
      margin-bottom: 1.5rem;
      border-left: 5px solid #2563eb;
      padding-left: 0.75rem;
      color: #1e293b;
    }

    /* 2. KARTU PRODUK */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: white;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
      transition: transform 0.2s;
    }

    .card:hover {
      transform: translateY(-4px);
    }

    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      background-color: #cbd5e1;
    }

    .card-body {
      padding: 1.25rem;
    }

    .card-title {
      font-size: 1.2rem;
      margin-bottom: 0.5rem;
    }

    .card-price {
      color: #2563eb;
      font-weight: bold;
      font-size: 1.1rem;
      margin-bottom: 1rem;
    }

    /* 3. TABEL DATA */
    .table-wrapper {
      overflow-x: auto;
      background: white;
      border-radius: 8px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    th, td {
      padding: 1rem;
      text-align: left;
      border-bottom: 1px solid #e2e8f0;
    }

    th {
      background-color: #1e293b;
      color: white;
    }

    tr:hover {
      background-color: #f8fafc;
    }

    .badge {
      padding: 0.25rem 0.6rem;
      border-radius: 20px;
      font-size: 0.85rem;
      font-weight: bold;
    }

    .badge-success {
      background-color: #dcfce7;
      color: #166534;
    }

    .badge-pending {
      background-color: #fef9c3;
      color: #854d0e;
    }

    /* 4. FORM LOGIN */
    .login-box {
      max-width: 400px;
      margin: 0 auto;
      background: white;
      padding: 2rem;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    .form-group {
      margin-bottom: 1.25rem;
    }

    .form-group label {
      display: block;
      margin-bottom: 0.4rem;
      font-weight: 600;
    }

    .form-group input {
      width: 100%;
      padding: 0.7rem;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font-size: 1rem;
    }

    .form-group input:focus {
      outline: none;
      border-color: #2563eb;
    }

    .btn-full {
      width: 100%;
    }

    footer {
      text-align: center;
      padding: 1.5rem;
      background-color: #1e293b;
      color: #cbd5e1;
      margin-top: 2rem;
    }
  </style>
</head>
<body>

  <!-- 1. LANDING PAGE -->
  <nav>
    <div class="logo">WebContoh</div>
    <ul>
      <li><a href="#produk">Produk</a></li>
      <li><a href="#tabel">Data Pesanan</a></li>
      <li><a href="#login">Login</a></li>
    </ul>
  </nav>

  <header class="hero">
    <h1>Selamat Datang di WebContoh</h1>
    <p>Ini adalah contoh halaman landing page sederhana yang dilengkapi kartu produk, tabel, dan form login.</p>
    <a href="#produk" class="btn">Lihat Produk</a>
  </header>

  <div class="container">

    <!-- 2. KARTU PRODUK -->
    <section id="produk">
      <h2>Kartu Produk</h2>
      <div class="product-grid">
        <div class="card">
          <img src="https://via.placeholder.com/400x250/2563eb/ffffff?text=Produk+1" alt="Produk 1">
          <div class="card-body">
            <h3 class="card-title">Headphone Wireless</h3>
            <p class="card-price">Rp 350.000</p>
            <button class="btn">Beli Sekarang</button>
          </div>
        </div>

        <div class="card">
          <img src="https://via.placeholder.com/400x250/1e293b/ffffff?text=Produk+2" alt="Produk 2">
          <div class="card-body">
            <h3 class="card-title">Keyboard Mekanikal</h3>
            <p class="card-price">Rp 550.000</p>
            <button class="btn">Beli Sekarang</button>
          </div>
        </div>

        <div class="card">
          <img src="https://via.placeholder.com/400x250/0ea5e9/ffffff?text=Produk+3" alt="Produk 3">
          <div class="card-body">
            <h3 class="card-title">Mouse Gaming</h3>
            <p class="card-price">Rp 220.000</p>
            <button class="btn">Beli Sekarang</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. TABEL -->
    <section id="tabel">
      <h2>Tabel Data Pesanan</h2>
      <div class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Nama Pelanggan</th>
              <th>Produk</th>
              <th>Total</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1</td>
              <td>Budi Santoso</td>
              <td>Headphone Wireless</td>
              <td>Rp 350.000</td>
              <td><span class="badge badge-success">Selesai</span></td>
            </tr>
            <tr>
              <td>2</td>
              <td>Siti Aminah</td>
              <td>Keyboard Mekanikal</td>
              <td>Rp 550.000</td>
              <td><span class="badge badge-pending">Diproses</span></td>
            </tr>
            <tr>
              <td>3</td>
              <td>Andi Wijaya</td>
              <td>Mouse Gaming</td>
              <td>Rp 220.000</td>
              <td><span class="badge badge-success">Selesai</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- 4. FORM LOGIN -->
    <section id="login">
      <h2>Form Login</h2>
      <div class="login-box">
        <form action="#" method="POST">
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" name="email" placeholder="Masukkan email Anda" required>
          </div>
          <div class="form-group">
            <label for="password">Password</label>
            <input type="password" id="password" name="password" placeholder="Masukkan password Anda" required>
          </div>
          <button type="submit" class="btn btn-full">Masuk</button>
        </form>
      </div>
    </section>

  </div>

  <footer>
    <p>&copy; 2026 WebContoh. Dibuat dengan HTML &amp; CSS.</p>
  </footer>

</body>
</html>
