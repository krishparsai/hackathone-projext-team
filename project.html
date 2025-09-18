<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>GreenSafai — Home</title>
  <style>
    :root {
      --bg:#0f1724; --card:#0b1220; --muted:#9aa6b2; --accent:#7ad29f; --glass:rgba(255,255,255,0.04);
      --ff-sans: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    * { box-sizing:border-box }
    body {
      margin:0; font-family:var(--ff-sans);
      background:linear-gradient(180deg,#071025 0%, #071827 60%);
      color:#e6eef3;
    }
    a { text-decoration:none; color:inherit }
    .container { max-width:1100px; margin:0 auto; padding:0 1.25rem }

    /* Navbar */
    header { position:sticky; top:0; z-index:50;
      background:rgba(8,14,20,.6); backdrop-filter:blur(6px);
      border-bottom:1px solid rgba(255,255,255,.05)
    }
    .nav-wrap { display:flex; align-items:center; justify-content:space-between; padding:.8rem 0 }
    .brand { display:flex; align-items:center; gap:.7rem; font-weight:700 }
    .logo { background:#7ad29f; color:#022; width:40px; height:40px; border-radius:50%; display:grid; place-items:center; font-weight:800 }
    nav { display:flex; gap:1rem; align-items:center }
    .nav-links { display:flex; gap:.7rem }
    .nav-links a { padding:.5rem .7rem; border-radius:8px; font-size:.95rem; color:var(--muted) }
    .nav-links a.active, .nav-links a:hover { background:var(--glass); color:#fff }
    .cta { background:linear-gradient(90deg,var(--accent),#3fd1b7);
      padding:.4rem .8rem; border-radius:10px; color:#022; font-weight:700; cursor:pointer }

    /* Hero Section */
    .hero { display:flex; flex-wrap:wrap; gap:2rem; margin:2rem 0 }
    .hero-card { flex:2; background:linear-gradient(135deg,#093,#0c7); padding:1.8rem; border-radius:14px }
    .hero-card h1 { margin:0 0 1rem }
    .hero-card p { color:#e7fff2; margin-bottom:1rem }
    .hero-actions { display:flex; gap:1rem; flex-wrap:wrap }
    .btn { padding:.6rem 1rem; border-radius:8px; font-weight:600; cursor:pointer }
    .btn-primary { background:var(--accent); color:#022 }
    .btn-outline { background:transparent; border:1px solid var(--accent); color:var(--accent) }
    .btn:hover { opacity:.9 }

    /* Stats */
    aside { flex:1; display:flex; flex-direction:column; gap:1rem }
    .stat { background:var(--card); padding:1rem; border-radius:12px; text-align:center }
    .stat strong { display:block; font-size:1.2rem; margin-top:.3rem }

    /* Gallery */
    .section-head { margin:2rem 0 1rem }
    .gallery-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1rem }
    .gallery-item { background:var(--card); padding:2rem; border-radius:12px; display:flex; align-items:center; justify-content:center }
    .gallery-item:hover { background:rgba(25,39,31,0.1) }

    footer { margin-top:2rem; padding:1rem 0; border-top:1px solid rgba(255,255,255,.05); font-size:.9rem; color:var(--muted) }
    .footer-grid { display:flex; justify-content:space-between; align-items:center }
  </style>
</head>
<body>
<header>
  <div class="container nav-wrap">
    <div class="brand">
      <div class="logo">GS</div>
      <div>
        <div>GreenSafai</div>
        <div style="font-size:.8rem;color:var(--muted)">Waste ko Resource banao</div>
      </div>
    </div>
    <nav>
      <div class="nav-links">
        <a href="home.html" class="active">Home</a>
        <a href="pickup.html">Pickups</a>
        <a href="training.html">Training</a>
        <a href="shop.html">Shop</a>
        <a href="profile.html">Profile</a>
      </div>
      <button class="cta" onclick="logout()">Logout</button>
    </nav>
  </div>
</header>

<main class="container">
  <!-- Hero -->
  <section id="home" class="hero">
    <div class="hero-card">
      <div class="eyebrow">City Waste Dashboard</div>
      <h1>Be a Green Champion — Ghar se Shuru Hota Hai Badlav</h1>
      <p>Segregate, compost, recycle. Schedule pickups, report issues and learn with training modules — sab ek jagah.</p>
      <div class="hero-actions">
        <a href="pickup.html" class="btn btn-primary">Schedule Pickup</a>
        <a href="training.html" class="btn btn-outline">Take Training</a>
      </div>
    </div>
    <aside>
      <div class="stat">
        <div>♻ Total Pickups</div>
        <strong id="stat-pickups">0</strong>
      </div>
      <div class="stat">
        <div>🏆 Rewards</div>
        <strong id="stat-rewards">0 pts</strong>
      </div>
      <div class="stat">
        <div>✅ Segregation Score</div>
        <strong id="stat-score">0%</strong>
      </div>
    </aside>
  </section>

  <!-- Gallery -->
  <section id="gallery">
    <div class="section-head">
      <h2>Gallery</h2>
      <div class="muted-sm">Community drives and cleanups</div>
    </div>
    <div class="gallery-grid">
      <div class="gallery-item">Composting Drive</div>
      <div class="gallery-item">Segregation Workshop</div>
      <div class="gallery-item">Volunteer Meetup</div>
    </div>
  </section>
</main>

<footer>
  <div class="container footer-grid">
    <div>
      <div style="font-weight:700">GreenSafai</div>
      <div class="muted-sm">Making waste management simple and fair.</div>
    </div>
    <div>
      © <span id="year"></span> GreenSafai
    </div>
  </div>
</footer>

<script>
  // Auth check
  const token = localStorage.getItem("token");
  const username = localStorage.getItem("user");
  if (!token) {
    window.location.href = "login.html";
  }

  document.getElementById("year").textContent = new Date().getFullYear();

  function logout() {
    localStorage.removeItem("token");
    localStorage.removeItem("user");
    window.location.href = "login.html";
  }
</script>
</body>
</html>