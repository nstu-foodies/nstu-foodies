
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NSTU Foodies | Campus Food Discovery</title>
<meta name="description" content="Discover food shops, menus and student favourites at NSTU.">

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --pink:#e83e75;
  --pink-light:#fff0f5;
  --orange:#ff8a35;
  --purple:#7046c7;
  --green:#219b68;
  --dark:#29243b;
  --muted:#858195;
  --bg:#fffaf7;
  --white:#fff;
  --shadow:0 8px 28px rgba(40,30,50,.07);
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:'Hind Siliguri',sans-serif;
  background:var(--bg);color:var(--dark);
}
button,input{font:inherit}
button{cursor:pointer}
header{
  background:white;padding:13px 5%;
  display:flex;justify-content:space-between;
  align-items:center;position:sticky;top:0;z-index:20;
  box-shadow:0 3px 18px #0000000b;
}
.logo{display:flex;align-items:center;gap:11px}
.logo-icon{
  width:48px;height:48px;border-radius:15px;
  background:linear-gradient(135deg,var(--pink),var(--orange));
  display:grid;place-items:center;color:white;
  font-size:26px;font-weight:800;
}
.logo h2{font-size:23px;color:var(--pink);line-height:1.1}
.logo small{font-size:10px;color:var(--muted);letter-spacing:.4px}
.header-right{display:flex;align-items:center;gap:10px}
.header-pill{
  padding:9px 15px;border-radius:25px;
  background:var(--pink-light);color:var(--pink);
  font-size:13px;font-weight:700;
}
.hero{
  width:90%;max-width:1250px;margin:26px auto;
  padding:48px 7%;border-radius:28px;
  color:white;position:relative;overflow:hidden;
  background:linear-gradient(110deg,#7046c7,#e83e75 60%,#ff8a35);
}
.hero:after{
  content:"🍔";position:absolute;right:9%;top:25px;
  font-size:145px;opacity:.2;transform:rotate(-14deg);
}
.hero-content{position:relative;z-index:1;max-width:650px}
.hero-tag{
  display:inline-block;padding:7px 14px;
  border-radius:30px;background:#ffffff2c;
  font-size:12px;font-weight:600;
}
.hero h1{font-size:clamp(34px,5vw,55px);line-height:1.2;margin:18px 0 12px}
.hero p{font-size:16px;line-height:1.8;max-width:540px}
.search-box{
  display:flex;background:white;border-radius:13px;
  padding:6px;margin-top:24px;max-width:560px;
}
.search-box input{
  flex:1;min-width:0;border:0;outline:0;
  padding:11px 13px;color:var(--dark);
}
.search-box button{
  border:0;border-radius:9px;padding:0 19px;
  background:var(--pink);color:white;font-weight:700;
}
main{width:90%;max-width:1250px;margin:auto}
.section{margin:42px 0}
.section-head{
  display:flex;justify-content:space-between;
  align-items:end;gap:12px;margin-bottom:20px;
}
.section-head h2{font-size:27px;line-height:1.4}
.section-head p{font-size:13px;color:var(--muted)}
.view-all{border:0;background:none;color:var(--pink);font-weight:700}

/* TOP THREE */
.top-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:19px}
.top-card{
  background:white;border-radius:20px;overflow:hidden;
  box-shadow:var(--shadow);border:1px solid #f3e9ed;
}
.top-image{
  width:100%;height:165px;object-fit:cover;
  display:block;background:#f6e9ed;
}
.top-info{padding:15px 17px}
.top-rank{
  display:inline-block;background:#fff1e4;color:#e77b20;
  padding:4px 10px;border-radius:20px;font-size:11px;font-weight:700;
}
.top-info h3{font-size:19px;margin:9px 0 3px}
.top-info p{font-size:12px;color:var(--muted)}

/* CATEGORIES */
.category-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:15px;
}
.category{
  border:1px solid #f1e7eb;border-radius:17px;
  background:white;padding:18px 8px;text-align:center;
  transition:.2s;
}
.category:hover{transform:translateY(-4px);box-shadow:var(--shadow)}
.category span{font-size:33px;display:block;margin-bottom:7px}
.category strong{font-size:14px}

/* SHOPS */
.shop-grid{
  display:grid;grid-template-columns:repeat(3,1fr);gap:21px;
}
.shop-card{
  background:white;border:1px solid #f0e8eb;
  border-radius:20px;overflow:hidden;
  box-shadow:0 4px 15px #00000005;
  transition:.22s;cursor:pointer;
}
.shop-card:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
.shop-image{
  width:100%;height:205px;object-fit:cover;
  display:block;background:#f5e9ed;
}
.shop-info{padding:16px 18px}
.shop-info h3{font-size:20px;margin-bottom:4px}
.shop-info p{font-size:13px;color:var(--muted)}
.shop-bottom{
  display:flex;justify-content:space-between;
  align-items:center;margin-top:13px;
}
.active-label{
  background:#e9f8ef;color:var(--green);
  border-radius:20px;padding:5px 10px;font-size:11px;font-weight:700;
}
.menu-link{color:var(--pink);font-size:13px;font-weight:700}
.empty{
  grid-column:1/-1;text-align:center;padding:35px 15px;
  border:1px dashed #e8cbd5;border-radius:18px;
  background:white;color:var(--muted);line-height:1.9;
}
.loading{opacity:.7}

/* SHOP MENU MODAL */
.modal{
  position:fixed;inset:0;background:#191526aa;
  z-index:50;display:none;overflow-y:auto;padding:25px 12px;
}
.modal.show{display:block}
.modal-content{
  background:var(--bg);max-width:850px;
  margin:auto;border-radius:22px;overflow:hidden;
  min-height:300px;
}
.modal-header{
  background:white;padding:16px 20px;
  display:flex;justify-content:space-between;
  align-items:center;position:sticky;top:0;z-index:2;
  border-bottom:1px solid #eee;
}
.modal-header h2{font-size:21px}
.close-btn{
  width:38px;height:38px;border:0;border-radius:50%;
  background:var(--pink-light);color:var(--pink);
  font-size:22px;
}
.shop-cover{
  width:100%;height:220px;object-fit:cover;
  background:#f3e9ed;display:block;
}
.modal-body{padding:22px}
.meal-tabs{
  display:flex;gap:9px;flex-wrap:wrap;margin:17px 0 22px;
}
.meal-tab{
  border:1px solid #eee;background:white;
  padding:8px 17px;border-radius:22px;
  color:var(--dark);font-weight:600;
}
.meal-tab.active{background:var(--pink);color:white;border-color:var(--pink)}
.menu-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
.menu-item{
  background:white;border:1px solid #f0e8eb;
  border-radius:16px;overflow:hidden;
}
.menu-item img{
  width:100%;height:145px;object-fit:cover;
  display:block;background:#f4e9ec;
}
.menu-item-info{padding:12px}
.menu-item-info h4{font-size:16px}
.menu-item-info p{font-size:12px;color:var(--muted);margin-top:3px}
.price{color:var(--pink);font-weight:700;font-size:16px;margin-top:6px}

/* FOOTER */
footer{
  background:#29243b;color:white;text-align:center;
  padding:38px 15px;margin-top:60px;
}
footer h2{color:#ff80a7}
footer p{color:#c9c5d5;font-size:13px;margin-top:7px}

@media(max-width:750px){
  header{padding:11px 5%}
  .logo h2{font-size:19px}
  .logo small{font-size:8px}
  .header-pill{font-size:10px;padding:8px}
  .hero{padding:37px 7%;min-height:280px}
  .hero:after{font-size:90px;right:2%;top:5px}
  .hero p{font-size:14px}
  .section-head h2{font-size:22px}
  .top-grid{grid-template-columns:repeat(3,minmax(0,1fr));gap:9px}
  .top-image{height:105px}
  .top-info{padding:10px}
  .top-info h3{font-size:14px}
  .top-info p{font-size:10px}
  .top-rank{font-size:9px;padding:3px 6px}
  .shop-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
  .shop-image{height:145px}
  .shop-info{padding:12px}
  .shop-info h3{font-size:16px}
  .shop-info p{font-size:11px}
  .category-grid{grid-template-columns:repeat(2,1fr)}
  .menu-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
  .shop-cover{height:165px}
}
@media(max-width:420px){
  .shop-grid{grid-template-columns:1fr}
  .shop-image{height:190px}
  .hero:after{font-size:70px}
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <div class="logo-icon">N</div>
    <div>
      <h2>NSTU Foodies</h2>
      <small>NOAKHALI SCIENCE AND TECHNOLOGY UNIVERSITY</small>
    </div>
  </div>
  <div class="header-right">
    <span class="header-pill">🍽 Campus Food Guide</span>
  </div>
</header>

<section class="hero">
  <div class="hero-content">
    <span class="hero-tag">WELCOME TO NSTU FOODIES</span>
    <h1>Discover Your<br>Campus Food.</h1>
    <p>ক্যাম্পাসের পছন্দের খাবার, পরিচিত দোকান আর নতুন স্বাদ খুঁজে নাও এক জায়গায়।</p>
    <div class="search-box">
      <input id="searchInput" type="search" placeholder="দোকানের নাম লিখে খুঁজুন...">
      <button type="button" onclick="searchShops()">খুঁজুন 🔍</button>
    </div>
  </div>
</section>

<main>

<!-- TOP 3 FOODS: HOMEPAGE FIRST SECTION -->
<section class="section">
  <div class="section-head">
    <div>
      <h2>🏆 Top 3 Foods</h2>
      <p>ক্যাম্পাসের সেরা ৩টি খাবার</p>
    </div>
  </div>
  <div class="top-grid" id="topFoods">
    <div class="empty">জনপ্রিয় খাবারের তালিকা প্রস্তুত করা হচ্ছে...</div>
  </div>
</section>

<!-- ALL SHOPS -->
<section class="section">
  <div class="section-head">
    <div>
      <h2>🏪 Explore All Shops</h2>
      <p>দোকান নির্বাচন করে তাদের সম্পূর্ণ মেনু দেখুন</p>
    </div>
  </div>
  <div class="shop-grid" id="shopGrid">
    <div class="empty">দোকানের তথ্য লোড হচ্ছে...</div>
  </div>
</section>

<!-- CATEGORIES -->
<section class="section">
  <div class="section-head">
    <div>
      <h2>🍴 Food Categories</h2>
      <p>খাবারের ধরন অনুযায়ী খুঁজে নিন</p>
    </div>
  </div>
  <div class="category-grid">
    <div class="category"><span>🍛</span><strong>ভাত ও বিরিয়ানি</strong></div>
    <div class="category"><span>🍔</span><strong>ফাস্ট ফুড</strong></div>
    <div class="category"><span>🥤</span><strong>পানীয়</strong></div>
    <div class="category"><span>🍰</span><strong>স্ন্যাকস ও মিষ্টি</strong></div>
  </div>
</section>

</main>

<footer>
  <h2>NSTU Foodies</h2>
  <p>Discover Your Campus Food.</p>
  <p>An independent student-oriented food discovery platform.</p>
  <p>Made for NSTU Students ❤️</p>
</footer>

<!-- SHOP MENU POPUP -->
<div class="modal" id="shopModal" onclick="closeModalOutside(event)">
  <div class="modal-content">
    <div class="modal-header">
      <h2 id="modalShopName">Shop Menu</h2>
      <button class="close-btn" onclick="closeShop()">×</button>
    </div>
    <img id="modalShopImage" class="shop-cover" src="" alt="Shop cover">
    <div class="modal-body">
      <p id="modalShopDescription" style="color:var(--muted)"></p>
      <div class="meal-tabs">
        <button class="meal-tab active" onclick="filterMeal('all',this)">All Menu</button>
        <button class="meal-tab" onclick="filterMeal('Breakfast',this)">🌅 Breakfast</button>
        <button class="meal-tab" onclick="filterMeal('Lunch',this)">☀️ Lunch</button>
        <button class="meal-tab" onclick="filterMeal('Dinner',this)">🌙 Dinner</button>
      </div>
      <div class="menu-grid" id="menuGrid">
        <div class="empty">মেনু লোড হচ্ছে...</div>
      </div>
    </div>
  </div>
</div>

<script>
const SUPABASE_URL = "https://bmwoezmiacwrooeetgvk.supabase.co";
const SUPABASE_KEY = "sb_publishable_Yiz5a4r6QjG8EvfS4LIJBQ_ichoEWWS";

const db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);

let allShops = [];
let currentFoods = [];

function safe(value){
  return String(value ?? "").replace(/[&<>"']/g,c=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",
    '"':"&quot;","'":"&#39;"
  })[c]);
}

function money(value){
  return "৳ "+Number(value || 0).toLocaleString("en-BD");
}

async function loadShops(){
  const grid=document.getElementById("shopGrid");

  const {data,error}=await db
    .from("shops")
    .select("id,name,description,image_url,is_active")
    .eq("is_active",true)
    .order("created_at",{ascending:false});

  if(error){
    console.error("Shop error:",error);
    grid.innerHTML='<div class="empty">দোকানের তথ্য লোড করা যায়নি। Supabase Public Read Policy পরীক্ষা করতে হবে।</div>';
    return;
  }

  allShops=data || [];
  renderShops(allShops);
}

function renderShops(shops){
  const grid=document.getElementById("shopGrid");

  if(!shops.length){
    grid.innerHTML='<div class="empty">এখনো কোনো দোকান যোগ করা হয়নি।</div>';
    return;
  }

  grid.innerHTML=shops.map(shop=>`
    <article class="shop-card" onclick="openShop('${safe(shop.id)}')">
      ${shop.image_url
        ? `<img class="shop-image" src="${safe(shop.image_url)}" alt="${safe(shop.name)}" onerror="this.style.display='none'">`
        : `<div class="shop-image" style="display:grid;place-items:center;font-size:55px">🍽️</div>`
      }
      <div class="shop-info">
        <h3>${safe(shop.name)}</h3>
        <p>${safe(shop.description || "Explore our food menu")}</p>
        <div class="shop-bottom">
          <span class="active-label">● Active</span>
          <span class="menu-link">মেনু দেখুন →</span>
        </div>
      </div>
    </article>
  `).join("");
}

function searchShops(){
  const term=document.getElementById("searchInput").value.trim().toLowerCase();
  renderShops(allShops.filter(s=>(s.name || "").toLowerCase().includes(term)));
}

async function openShop(shopId){
  const shop=allShops.find(s=>s.id===shopId);
  if(!shop)return;

  document.getElementById("modalShopName").textContent=shop.name;
  document.getElementById("modalShopDescription").textContent=shop.description || "";
  document.getElementById("modalShopImage").src=shop.image_url || "";
  document.getElementById("shopModal").classList.add("show");
  document.body.style.overflow="hidden";

  document.getElementById("menuGrid").innerHTML='<div class="empty">মেনু লোড হচ্ছে...</div>';

  document.querySelectorAll(".meal-tab").forEach((b,i)=>b.classList.toggle("active",i===0));

  const {data,error}=await db
    .from("foods")
    .select("id,name,description,price,image_url,meal_times,is_available")
    .eq("shop_id",shopId)
    .eq("is_available",true)
    .order("created_at",{ascending:false});

  if(error){
    console.error("Food menu error:",error);
    document.getElementById("menuGrid").innerHTML=
      '<div class="empty">মেনু লোড করা যাচ্ছে না। Foods টেবিলের Public Read Policy পরীক্ষা করতে হবে।</div>';
    return;
  }

  currentFoods=data || [];
  renderMenu(currentFoods);
}

function renderMenu(foods){
  const grid=document.getElementById("menuGrid");

  if(!foods.length){
    grid.innerHTML='<div class="empty">এই দোকানে এখনো খাবারের মেনু যোগ করা হয়নি।</div>';
    return;
  }

  grid.innerHTML=foods.map(food=>`
    <article class="menu-item">
      ${food.image_url
        ? `<img src="${safe(food.image_url)}" alt="${safe(food.name)}" onerror="this.style.display='none'">`
        : `<div style="height:145px;display:grid;place-items:center;font-size:48px;background:#f5e9ed">🍽️</div>`
      }
      <div class="menu-item-info">
        <h4>${safe(food.name)}</h4>
        <p>${safe(food.description || "")}</p>
        <div class="price">${money(food.price)}</div>
      </div>
    </article>
  `).join("");
}

function filterMeal(meal,button){
  document.querySelectorAll(".meal-tab").forEach(b=>b.classList.remove("active"));
  button.classList.add("active");

  if(meal==="all"){
    renderMenu(currentFoods);
    return;
  }

  const filtered=currentFoods.filter(food=>
    (food.meal_times || []).some(t=>
      String(t).toLowerCase()===meal.toLowerCase()
    )
  );

  renderMenu(filtered);
}

function closeShop(){
  document.getElementById("shopModal").classList.remove("show");
  document.body.style.overflow="";
}

function closeModalOutside(event){
  if(event.target.id==="shopModal")closeShop();
}

document.getElementById("searchInput").addEventListener("input",searchShops);

loadShops();
</script>

</body>
</html>
