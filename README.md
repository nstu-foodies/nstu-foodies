
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NSTU Foodies | Discover Your Campus Food</title>
<meta name="description" content="Discover food, shops and student favourites at Noakhali Science and Technology University.">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
:root{
  --pink:#e83e75;--orange:#ff8a35;--yellow:#ffc83d;
  --purple:#7046c7;--green:#219b68;--blue:#27a9d6;
  --dark:#242333;--muted:#777789;--bg:#fff9f7;--white:#fff;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,"Noto Sans Bengali",sans-serif;background:var(--bg);color:var(--dark)}
button,input{font:inherit}button{cursor:pointer}
.container{width:min(1180px,92%);margin:auto}
header{background:white;position:sticky;top:0;z-index:20;box-shadow:0 3px 18px #28233310}
.topbar{display:flex;align-items:center;justify-content:space-between;gap:15px;padding:14px 0}
.brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:inherit}
.brand-icon{width:48px;height:48px;border-radius:15px;background:linear-gradient(135deg,var(--pink),var(--orange));color:white;display:grid;place-items:center;font-size:25px;font-weight:900}
.brand h1{font-size:22px;color:var(--pink)}
.brand small{display:block;font-size:10px;color:var(--muted);margin-top:4px}
.nav{display:flex;gap:20px;font-size:14px;font-weight:bold}
.nav a{text-decoration:none;color:var(--dark)}
.nav a:hover{color:var(--pink)}
.hero{padding:27px 0 15px}
.hero-box{background:linear-gradient(115deg,#ffe4ec,#fff0d9 60%,#eee7ff);border-radius:25px;padding:30px;display:flex;align-items:center;justify-content:space-between;gap:20px}
.hero h2{font-size:clamp(26px,4vw,39px);line-height:1.25;margin-bottom:10px}
.hero h2 span{color:var(--pink)}
.hero p{color:#666;line-height:1.7}
.hero-art{font-size:85px}
.searchbox{margin-top:19px;background:white;border-radius:14px;padding:6px;display:flex;max-width:560px}
.searchbox input{border:0;outline:0;flex:1;min-width:0;padding:12px}
.searchbox button{border:0;border-radius:10px;background:var(--pink);color:white;padding:0 20px;font-weight:bold}
section{padding:27px 0}
.section-heading{display:flex;justify-content:space-between;align-items:end;gap:12px;margin-bottom:17px}
.section-heading h2{font-size:25px}
.section-heading p{font-size:13px;color:var(--muted);margin-top:5px}
.pill{display:inline-block;padding:7px 12px;border-radius:30px;background:#ffe7ef;color:var(--pink);font-size:12px;font-weight:bold}
.food-grid,.shop-grid,.menu-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px}
.food-card,.shop-card,.menu-card{background:white;border-radius:18px;overflow:hidden;border:1px solid #f0e9e8;box-shadow:0 5px 20px #35222a08;transition:.2s}
.food-card:hover,.shop-card:hover{transform:translateY(-4px);box-shadow:0 10px 25px #35222a15}
.food-image,.shop-image{height:175px;background:#f5e9e9;position:relative}
.food-image img,.shop-image img{width:100%;height:100%;object-fit:cover}
.rank{position:absolute;top:12px;left:12px;background:var(--yellow);color:#503500;border-radius:30px;padding:7px 12px;font-size:12px;font-weight:900}
.food-info,.shop-info{padding:15px}
.food-info h3,.shop-info h3{font-size:17px;margin-bottom:7px}
.food-info p,.shop-info p{font-size:13px;color:var(--muted);line-height:1.5}
.price{color:var(--green);font-weight:900;font-size:17px;margin-top:10px}
.category-grid{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:13px}
.category{background:white;border:1px solid #f0e9e8;border-radius:16px;padding:18px 8px;text-align:center;cursor:pointer}
.category:hover{border-color:var(--pink);transform:translateY(-3px)}
.category .emoji{font-size:30px;margin-bottom:8px}
.category h3{font-size:13px}
.shop-card{cursor:pointer;text-align:left;width:100%;padding:0}
.shop-link{display:inline-block;color:var(--pink);font-size:13px;font-weight:bold;margin-top:12px}
.empty{grid-column:1/-1;text-align:center;padding:28px;background:white;border-radius:15px;color:var(--muted);border:1px dashed #e8d9dd;line-height:1.8}
footer{background:#292638;color:white;margin-top:35px;padding:35px 0}
.footer-inner{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
footer p{color:#c8c4d0;font-size:13px;line-height:1.8;margin-top:8px}
footer small{display:block;color:#aaa5b5;margin-top:20px}
#shopPage{display:none;padding:25px 0 50px}
.back-btn{border:0;background:#ffe7ef;color:var(--pink);padding:10px 16px;border-radius:10px;font-weight:bold;margin-bottom:18px}
.shop-banner{background:white;border-radius:20px;overflow:hidden;border:1px solid #eee;margin-bottom:22px}
.shop-banner img{width:100%;height:230px;object-fit:cover;background:#f3e9e8}
.shop-banner-info{padding:20px}
.shop-banner-info h2{font-size:27px;margin-bottom:8px}
.shop-banner-info p{color:var(--muted);line-height:1.7;font-size:14px}
.menu-tabs{display:flex;gap:9px;flex-wrap:wrap;margin:20px 0}
.menu-tabs button{border:1px solid #eee;background:white;padding:10px 17px;border-radius:25px;font-weight:bold;color:#555}
.menu-tabs button.active{background:var(--pink);color:white;border-color:var(--pink)}
.menu-card img{width:100%;height:155px;object-fit:cover;background:#f3e9e8}
.menu-card-info{padding:14px}
.menu-card-info h3{font-size:16px;margin-bottom:7px}
.menu-card-info p{font-size:13px;color:var(--muted);line-height:1.5}
.status{font-size:12px;color:var(--green);font-weight:bold;margin-top:8px}
@media(max-width:760px){
 .nav{display:none}.hero-box{padding:23px}.hero-art{font-size:60px}
 .food-grid,.shop-grid,.menu-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
 .food-image,.shop-image{height:135px}.category-grid{grid-template-columns:repeat(3,minmax(0,1fr))}
 .section-heading h2{font-size:21px}
}
@media(max-width:440px){
 .brand h1{font-size:19px}.brand-icon{width:42px;height:42px}
 .hero-art{font-size:43px}.hero-box{padding:19px}
 .food-image,.shop-image{height:120px}.food-info,.shop-info{padding:11px}
 .food-info h3,.shop-info h3{font-size:15px}
 .food-info p,.shop-info p{font-size:12px}
 .shop-banner img{height:175px}
}
</style>
</head>

<body>
<header>
 <div class="container topbar">
  <a href="#" class="brand" id="brandHome">
   <div class="brand-icon">N</div>
   <div><h1>NSTU Foodies</h1><small>DISCOVER YOUR CAMPUS FOOD</small></div>
  </a>
  <nav class="nav">
   <a href="#topFoods">Top Foods</a>
   <a href="#categories">Categories</a>
   <a href="#shops">Food Shops</a>
  </nav>
 </div>
</header>

<main id="homePage">
 <div class="container">
  <div class="hero">
   <div class="hero-box">
    <div>
     <h2>Discover Your <span>Campus Food!</span></h2>
     <p>ক্যাম্পাসের পছন্দের খাবার ও দোকান খুঁজে নাও এক জায়গায়।</p>
     <div class="searchbox">
      <input id="searchInput" type="search" placeholder="খাবার বা দোকানের নাম লিখুন...">
      <button id="searchButton">খুঁজুন</button>
     </div>
    </div>
    <div class="hero-art">🍔🍕</div>
   </div>
  </div>

  <!-- TOP 3 FOODS -->
  <section id="topFoods">
   <div class="section-heading">
    <div><h2>🏆 Top 3 Foods</h2><p>ক্যাম্পাসের পছন্দের খাবার</p></div>
    <span class="pill">STUDENT FAVOURITES</span>
   </div>
   <div class="food-grid" id="topFoodGrid"><div class="empty">খাবারের তথ্য লোড হচ্ছে...</div></div>
  </section>

  <section id="categories">
   <div class="section-heading"><div><h2>🍽️ Explore Categories</h2><p>আপনার পছন্দের খাবার বেছে নিন</p></div></div>
   <div class="category-grid" id="categoryGrid"></div>
  </section>

  <section id="shops">
   <div class="section-heading">
    <div><h2>🏪 Explore Food Shops</h2><p>দোকান নির্বাচন করে মেন্যু দেখুন</p></div>
    <span class="pill">CAMPUS FOOD</span>
   </div>
   <div class="shop-grid" id="shopGrid"><div class="empty">দোকানের তথ্য লোড হচ্ছে...</div></div>
  </section>

  <section id="allFoods">
   <div class="section-heading"><div><h2>🍟 Explore Foods</h2><p>দোকানগুলোর খাবার একসঙ্গে দেখুন</p></div></div>
   <div class="food-grid" id="allFoodGrid"></div>
  </section>
 </div>
</main>

<main id="shopPage">
 <div class="container">
  <button class="back-btn" id="backHome">← হোমপেজে ফিরে যান</button>
  <div class="shop-banner">
   <img id="selectedShopImage" src="" alt="Shop image">
   <div class="shop-banner-info">
    <h2 id="selectedShopName"></h2>
    <p id="selectedShopDescription"></p>
    <p id="selectedShopLocation"></p>
    <p id="selectedShopHours"></p>
   </div>
  </div>
  <div class="section-heading"><div><h2>📋 Shop Menu</h2><p>আপনার পছন্দের খাবার বেছে নিন</p></div></div>
  <div class="menu-tabs" id="menuTabs">
   <button class="active" data-meal="all">All Menu</button>
   <button data-meal="Breakfast">Breakfast</button>
   <button data-meal="Lunch">Lunch</button>
   <button data-meal="Dinner">Dinner</button>
  </div>
  <div class="menu-grid" id="shopMenuGrid"></div>
 </div>
</main>

<footer>
 <div class="container footer-inner">
  <div><h2>NSTU Foodies 🍔</h2><p>Discover Your Campus Food.</p><p>শিক্ষার্থীদের জন্য ক্যাম্পাসের খাবার খোঁজার একটি প্ল্যাটফর্ম।</p></div>
  <div><h3>About</h3><p>Noakhali Science and Technology University</p><p>Independent student-oriented platform.<br>Not an official university service.</p></div>
 </div>
 <div class="container"><small>© 2026 NSTU Foodies. All rights reserved.</small></div>
</footer>

<script>
const SUPABASE_URL="https://bmwoezmiacwrooeetgvk.supabase.co";
const SUPABASE_KEY="sb_publishable_Yiz5a4r6QjG8EvfS4LIJBQ_ichoEWWS";
const db=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);

let shops=[],foods=[],categories=[],currentShop=null,currentMeal="all";
const $=id=>document.getElementById(id);

function safe(v){
 return String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[c]));
}
function imageUrl(url){
 return url ? safe(url) : "https://placehold.co/600x400/fff0e8/e83e75?text=NSTU+Foodies";
}
function money(v){
 return v===null||v===undefined||v===""?"দাম দেওয়া হয়নি":"৳ "+Number(v).toLocaleString("en-US");
}
function shopName(id){
 const s=shops.find(x=>x.id===id);
 return s?s.name:"NSTU Food Shop";
}

async function loadData(){
 const [sr,fr,cr]=await Promise.all([
  db.from("shops").select("id,name,location,description,image_url,opening_hours,is_active").eq("is_active",true).order("created_at",{ascending:true}),
  db.from("foods").select("id,shop_id,category_id,name,description,price,image_url,meal_times,is_available,created_at").eq("is_available",true).order("created_at",{ascending:false}),
  db.from("categories").select("id,name,image_url").order("name")
 ]);
 if(sr.error)console.error("Shops:",sr.error);
 if(fr.error)console.error("Foods:",fr.error);
 if(cr.error)console.error("Categories:",cr.error);
 shops=sr.data||[];foods=fr.data||[];categories=cr.data||[];
 renderTopFoods();renderCategories();renderShops();renderAllFoods();
}

function renderTopFoods(){
 const list=foods.slice(0,3);
 $("topFoodGrid").innerHTML=list.length?list.map((f,i)=>`
  <article class="food-card">
   <div class="food-image"><img src="${imageUrl(f.image_url)}" alt="${safe(f.name)}" loading="lazy"><span class="rank">#${i+1} TOP FOOD</span></div>
   <div class="food-info"><h3>${safe(f.name)}</h3><p>${safe(shopName(f.shop_id))}</p><div class="price">${money(f.price)}</div></div>
  </article>`).join(""):'<div class="empty">এখনো খাবারের তথ্য যোগ করা হয়নি। খাবার যোগ হলে এখানে Top 3 Foods দেখা যাবে।</div>';
}

function renderCategories(){
 const defaults=[["Fast Food","🍔"],["Rice & Meals","🍚"],["Snacks","🍟"],["Drinks","🥤"],["Desserts","🍰"],["Other Foods","🍜"]];
 const list=categories.length?categories.map((c,i)=>({name:c.name,emoji:defaults[i%defaults.length][1]})):defaults.map(x=>({name:x[0],emoji:x[1]}));
 $("categoryGrid").innerHTML=list.map(c=>`<div class="category" data-category="${safe(c.name)}"><div class="emoji">${c.emoji}</div><h3>${safe(c.name)}</h3></div>`).join("");
 document.querySelectorAll(".category").forEach(el=>el.addEventListener("click",()=>{
  const name=el.dataset.category;
  const matched=foods.filter(f=>categories.find(c=>c.id===f.category_id)?.name===name);
  showFilteredFoods(matched,name);
 }));
}

function renderShops(){
 $("shopGrid").innerHTML=shops.length?shops.map(s=>`
  <button class="shop-card" type="button" data-shop-id="${safe(s.id)}">
   <div class="shop-image"><img src="${imageUrl(s.image_url)}" alt="${safe(s.name)}" loading="lazy"></div>
   <div class="shop-info"><h3>${safe(s.name)}</h3><p>${safe(s.location||"ক্যাম্পাস ফুড শপ")}</p><span class="shop-link">মেন্যু দেখুন →</span></div>
  </button>`).join(""):'<div class="empty">এখনো কোনো দোকান যোগ করা হয়নি।</div>';
 document.querySelectorAll("[data-shop-id]").forEach(b=>b.addEventListener("click",()=>openShop(b.dataset.shopId)));
}

function foodCard(f){
 return `<article class="food-card"><div class="food-image"><img src="${imageUrl(f.image_url)}" alt="${safe(f.name)}" loading="lazy"></div><div class="food-info"><h3>${safe(f.name)}</h3><p>${safe(shopName(f.shop_id))}</p><div class="price">${money(f.price)}</div></div></article>`;
}
function renderAllFoods(){
 $("allFoodGrid").innerHTML=foods.length?foods.slice(0,12).map(foodCard).join(""):'<div class="empty">এখনো কোনো খাবার যোগ করা হয়নি।</div>';
}
function showFilteredFoods(list,title){
 $("allFoods").scrollIntoView({behavior:"smooth"});
 $("allFoodGrid").innerHTML=`<div class="empty"><strong>${safe(title)}</strong> বিভাগে ${list.length}টি খাবার পাওয়া গেছে।</div>`+list.map(foodCard).join("");
}

function openShop(id){
 currentShop=shops.find(s=>s.id===id);
 if(!currentShop)return;
 $("homePage").style.display="none";$("shopPage").style.display="block";
 window.scrollTo({top:0,behavior:"smooth"});
 $("selectedShopName").textContent=currentShop.name;
 $("selectedShopImage").src=imageUrl(currentShop.image_url);
 $("selectedShopDescription").textContent=currentShop.description||"এই দোকানের খাবারের মেন্যু দেখুন।";
 $("selectedShopLocation").textContent=currentShop.location?"📍 "+currentShop.location:"";
 $("selectedShopHours").textContent=currentShop.opening_hours?"🕒 "+currentShop.opening_hours:"";
 currentMeal="all";
 document.querySelectorAll("#menuTabs button").forEach(b=>b.classList.toggle("active",b.dataset.meal==="all"));
 renderShopMenu();
}

function renderShopMenu(){
 if(!currentShop)return;
 const list=foods.filter(f=>f.shop_id===currentShop.id);
 const filtered=currentMeal==="all"?list:list.filter(f=>(f.meal_times||[]).some(t=>t.toLowerCase()===currentMeal.toLowerCase()));
 $("shopMenuGrid").innerHTML=filtered.length?filtered.map(f=>`
  <article class="menu-card">
   <img src="${imageUrl(f.image_url)}" alt="${safe(f.name)}" loading="lazy">
   <div class="menu-card-info"><h3>${safe(f.name)}</h3><p>${safe(f.description||"সুস্বাদু খাবার")}</p><div class="price">${money(f.price)}</div><div class="status">● Available</div></div>
  </article>`).join(""):'<div class="empty">এই সময়ের জন্য কোনো খাবার পাওয়া যায়নি।</div>';
}

document.querySelectorAll("#menuTabs button").forEach(b=>b.addEventListener("click",()=>{
 currentMeal=b.dataset.meal;
 document.querySelectorAll("#menuTabs button").forEach(x=>x.classList.toggle("active",x===b));
 renderShopMenu();
}));

function goHome(){
 $("shopPage").style.display="none";$("homePage").style.display="block";
 window.scrollTo({top:0,behavior:"smooth"});
}
$("backHome").addEventListener("click",goHome);
$("brandHome").addEventListener("click",e=>{e.preventDefault();goHome();});

function searchFoods(){
 const term=$("searchInput").value.trim().toLowerCase();
 if(!term){renderAllFoods();$("allFoods").scrollIntoView({behavior:"smooth"});return;}
 const matched=foods.filter(f=>(f.name||"").toLowerCase().includes(term)||shopName(f.shop_id).toLowerCase().includes(term));
 const matchedShops=shops.filter(s=>(s.name||"").toLowerCase().includes(term));
 let html=matched.map(foodCard).join("");
 html+=matchedShops.map(s=>`<button class="shop-card" type="button" data-search-shop="${safe(s.id)}"><div class="shop-info"><h3>🏪 ${safe(s.name)}</h3><span class="shop-link">মেন্যু দেখুন →</span></div></button>`).join("");
 $("allFoodGrid").innerHTML=html||'<div class="empty">কোনো ফলাফল পাওয়া যায়নি।</div>';
 document.querySelectorAll("[data-search-shop]").forEach(b=>b.addEventListener("click",()=>openShop(b.dataset.searchShop)));
 $("allFoods").scrollIntoView({behavior:"smooth"});
}
$("searchButton").addEventListener("click",searchFoods);
$("searchInput").addEventListener("keydown",e=>{if(e.key==="Enter")searchFoods();});

loadData();
</script>
</body>
</html>
