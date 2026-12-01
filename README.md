
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NSTU Foodies | Discover Your Campus Food</title>
  <meta name="description" content="Discover your campus food at NSTU. Explore shops, menus and student favourites.">

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --pink: #e83e75;
      --orange: #ff8a35;
      --purple: #7046c7;
      --green: #219b68;
      --dark: #252238;
      --muted: #77758a;
      --bg: #fffaf7;
    }

    body {
      font-family: Arial, "Noto Sans Bengali", sans-serif;
      background: var(--bg);
      color: var(--dark);
    }

    header {
      background: white;
      padding: 15px 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 3px 18px #0000000b;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-icon {
      width: 45px; height: 45px; border-radius: 14px;
      background: linear-gradient(135deg,var(--pink),var(--orange));
      color: white; display: grid; place-items: center;
      font-size: 23px; font-weight: bold;
    }
    .brand h2 { font-size: 21px; color: var(--pink); }
    .brand small { font-size: 10px; color: var(--muted); letter-spacing: 1px; }

    .header-tag {
      background: #fff0f4; color: var(--pink);
      padding: 9px 15px; border-radius: 30px;
      font-size: 12px; font-weight: bold;
    }

    .hero {
      margin: 25px auto;
      width: 90%;
      max-width: 1200px;
      border-radius: 25px;
      padding: 55px 7%;
      background: linear-gradient(115deg,#7046c7,#e83e75 65%,#ff8a35);
      color: white;
      position: relative;
      overflow: hidden;
    }

    .hero h1 { font-size: clamp(30px,5vw,48px); margin-bottom: 12px; }
    .hero p { font-size: 16px; line-height: 1.7; max-width: 550px; opacity: .95; }

    .search-box {
      display: flex; max-width: 570px; margin-top: 25px;
      background: white; border-radius: 13px; padding: 6px;
    }
    .search-box input {
      flex: 1; min-width: 0; border: none; outline: none;
      padding: 12px; font-size: 15px;
    }
    .search-box span { padding: 12px; color: var(--pink); }

    main { width: 90%; max-width: 1200px; margin: auto; }

    .section { margin: 42px 0; }
    .section-heading {
      display: flex; justify-content: space-between;
      align-items: center; margin-bottom: 20px; gap: 10px;
    }
    .section-heading h2 { font-size: 25px; }
    .section-heading p { color: var(--muted); font-size: 13px; margin-top: 5px; }

    .top-foods {
      display: grid; grid-template-columns: repeat(3,1fr); gap: 18px;
    }
    .food-card {
      background: white; border-radius: 18px; padding: 20px;
      border: 1px solid #f1e8e9;
      min-height: 120px;
    }
    .food-rank { color: var(--orange); font-weight: bold; font-size: 13px; }
    .food-card h3 { margin: 12px 0 6px; }
    .food-card p { color: var(--muted); font-size: 13px; }

    .shop-grid {
      display: grid; grid-template-columns: repeat(3,1fr); gap: 20px;
    }
    .shop-card {
      background: white; border-radius: 19px; overflow: hidden;
      border: 1px solid #f0e9e9;
      transition: .2s;
    }
    .shop-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 12px 28px #00000012;
    }
    .shop-image {
      width: 100%; height: 190px; object-fit: cover;
      background: #f5e9ed; display: block;
    }
    .shop-info { padding: 17px; }
    .shop-info h3 { font-size: 19px; margin-bottom: 7px; }
    .shop-info p { font-size: 13px; color: var(--muted); }
    .shop-status {
      display: inline-block; margin-top: 13px;
      background: #e9f8ef; color: var(--green);
      padding: 6px 11px; border-radius: 20px;
      font-size: 11px; font-weight: bold;
    }

    .empty-state {
      background: white; border: 1px dashed #e8cbd5;
      border-radius: 18px; padding: 35px 15px;
      text-align: center; color: var(--muted);
      grid-column: 1/-1; line-height: 1.8;
    }

    .categories {
      display: grid; grid-template-columns: repeat(4,1fr); gap: 14px;
    }
    .category {
      padding: 20px 10px; text-align: center;
      background: white; border-radius: 15px;
      border: 1px solid #f1e8e9; font-weight: bold;
    }
    .category span { display: block; font-size: 28px; margin-bottom: 8px; }

    footer {
      background: #252238; color: white; text-align: center;
      padding: 30px 15px; margin-top: 55px;
    }
    footer p { color: #c9c5d5; font-size: 12px; margin-top: 8px; }

    @media(max-width:750px) {
      .shop-grid { grid-template-columns: repeat(2,1fr); gap: 12px; }
      .shop-image { height: 145px; }
      .top-foods { grid-template-columns: 1fr; }
      .categories { grid-template-columns: repeat(2,1fr); }
      .hero { padding: 38px 7%; }
      .section-heading h2 { font-size: 21px; }
      .brand h2 { font-size: 18px; }
    }

    @media(max-width:420px) {
      .shop-grid { grid-template-columns: 1fr; }
      .shop-image { height: 190px; }
      .header-tag { font-size: 10px; padding: 8px; }
    }
  </style>
</head>

<body>

<header>
  <div class="brand">
    <div class="brand-icon">N</div>
    <div>
      <h2>NSTU Foodies</h2>
      <small>NOAKHALI SCIENCE AND TECHNOLOGY UNIVERSITY</small>
    </div>
  </div>
  <div class="header-tag">🍽️ Campus Food Guide</div>
</header>

<section class="hero">
  <h1>Discover Your Campus Food.</h1>
  <p>ক্যাম্পাসের পছন্দের খাবার, দোকান ও নতুন স্বাদ খুঁজে নাও এক জায়গায়।</p>
  <div class="search-box">
    <input id="searchInput" type="text" placeholder="দোকান বা খাবারের নাম লিখে খুঁজুন...">
    <span>🔍</span>
  </div>
</section>

<main>
  <section class="section">
    <div class="section-heading">
      <div>
        <h2>🏆 Top 3 Foods</h2>
        <p>ক্যাম্পাসের জনপ্রিয় খাবারগুলো</p>
      </div>
    </div>
    <div class="top-foods">
      <div class="food-card">
        <div class="food-rank"># 01</div>
        <h3>জনপ্রিয় খাবার</h3>
        <p>শিক্ষার্থীদের পছন্দের খাবার শিগগিরই এখানে আসছে।</p>
      </div>
      <div class="food-card">
        <div class="food-rank"># 02</div>
        <h3>জনপ্রিয় খাবার</h3>
        <p>শিক্ষার্থীদের পছন্দের খাবার শিগগিরই এখানে আসছে।</p>
      </div>
      <div class="food-card">
        <div class="food-rank"># 03</div>
        <h3>জনপ্রিয় খাবার</h3>
        <p>শিক্ষার্থীদের পছন্দের খাবার শিগগিরই এখানে আসছে।</p>
      </div>
    </div>
  </section>

  <section class="section">
    <div class="section-heading">
      <div>
        <h2>🍴 Explore Categories</h2>
        <p>তোমার পছন্দের খাবার খুঁজে নাও</p>
      </div>
    </div>
    <div class="categories">
      <div class="category"><span>🍛</span>ভাত ও বিরিয়ানি</div>
      <div class="category"><span>🍔</span>ফাস্ট ফুড</div>
      <div class="category"><span>🥤</span>পানীয়</div>
      <div class="category"><span>🍰</span>স্ন্যাকস ও মিষ্টি</div>
    </div>
  </section>

  <section class="section">
    <div class="section-heading">
      <div>
        <h2>🏪 Explore All Shops</h2>
        <p>ক্যাম্পাসের সব খাবারের দোকান এক জায়গায়</p>
      </div>
    </div>
    <div class="shop-grid" id="shopGrid">
      <div class="empty-state">দোকানের তথ্য লোড হচ্ছে...</div>
    </div>
  </section>
</main>

<footer>
  <h3>NSTU Foodies</h3>
  <p>Discover Your Campus Food.</p>
  <p>An independent student-oriented food discovery platform.</p>
</footer>

<script>
  const SUPABASE_URL = "https://bmwoezmiacwrooeetgvk.supabase.co";
  const SUPABASE_KEY = "sb_publishable_Yiz5a4r6QjG8EvfS4LIJBQ_ichoEWWS";

  const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
  let allShops = [];

  async function loadShops() {
    const grid = document.getElementById("shopGrid");

    const { data, error } = await db
      .from("shops")
      .select("id,name,image_url,is_active")
      .eq("is_active", true)
      .order("created_at", { ascending: false });

    if (error) {
      grid.innerHTML = '<div class="empty-state">দোকানের তথ্য লোড করা যাচ্ছে না। Supabase-এর Public Read Policy পরীক্ষা করতে হবে।</div>';
      console.error(error);
      return;
    }

    allShops = data || [];
    renderShops(allShops);
  }

  function renderShops(shops) {
    const grid = document.getElementById("shopGrid");

    if (!shops.length) {
      grid.innerHTML = '<div class="empty-state">এখনো কোনো দোকান যোগ করা হয়নি।</div>';
      return;
    }

    grid.innerHTML = shops.map(shop => `
      <article class="shop-card">
        <img class="shop-image"
          src="${escapeHTML(shop.image_url || '')}"
          alt="${escapeHTML(shop.name)}"
          onerror="this.style.display='none'">
        <div class="shop-info">
          <h3>${escapeHTML(shop.name)}</h3>
          <p>Explore menu and discover your favourite food.</p>
          <span class="shop-status">● Active Shop</span>
        </div>
      </article>
    `).join("");
  }

  function escapeHTML(value) {
    return String(value ?? "").replace(/[&<>"']/g, char => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;",
      '"': "&quot;", "'": "&#039;"
    })[char]);
  }

  document.getElementById("searchInput").addEventListener("input", event => {
    const term = event.target.value.trim().toLowerCase();
    renderShops(allShops.filter(shop =>
      shop.name.toLowerCase().includes(term)
    ));
  });

  loadShops();
</script>

</body>
</html>
