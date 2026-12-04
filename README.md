<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SIAM AQUATICS | Curated Betta Fish • Domestic & Export</title>
<meta name="description" content="คัดสรรปลากัดคุณภาพ พร้อมส่งในไทยและต่างประเทศ ตรวจสอบรูปและคลิปจริงก่อนตัดสินใจ">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#071628;
  --navy:#0b223d;
  --navy2:#102f52;
  --gold:#e6c27a;
  --gold-dim:rgba(230,194,122,.42);
  --sand:#f8f9fb;
  --card:#ffffff;
  --line:#e2e8f0;
  --dim:#5a6b7c;
  --ok:#12a36b;
  --warn:#f59e0b;
  --bad:#94a3b8;
  --r:18px;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:"Prompt",system-ui,"Noto Sans Thai",sans-serif;color:var(--ink);background:var(--sand);line-height:1.6}
a{color:inherit;text-decoration:none}
.wrap{max-width:1140px;margin:auto;padding:0 22px}

/* Top Nav */
nav{position:sticky;top:0;z-index:30;background:rgba(7,22,40,.94);backdrop-filter:blur(10px);border-bottom:1px solid rgba(230,194,122,.18);color:#fff}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:68px}
.logo{font-weight:700;font-size:20px;display:flex;gap:10px;align-items:center;letter-spacing:.04em}
.logo-icon{width:34px;height:34px;border-radius:10px;border:1.5px solid var(--gold);display:grid;place-items:center;color:var(--gold);font-size:16px}
.logo span small{display:block;font-size:10px;font-weight:500;color:var(--gold);letter-spacing:.18em;line-height:1}
nav ul{display:flex;gap:28px;list-style:none;margin:0;padding:0;font-size:14.5px;color:#cbd5e1}
nav ul a:hover{color:var(--gold)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:12px 26px;border-radius:999px;font-weight:600;font-size:14.5px;border:0;cursor:pointer;font-family:inherit;transition:transform .15s,box-shadow .15s}
.btn:hover{transform:translateY(-2px)}
.btn.gold{background:linear-gradient(135deg,#f3d99b 0%,#cfa349 100%);color:#071628;box-shadow:0 8px 24px rgba(230,194,122,.28);letter-spacing:.03em}
.btn.line{background:#06c755;color:#fff;box-shadow:0 8px 20px rgba(6,199,85,.25)}

/* Hero Banner (Deep Navy & Champagne Gold) */
.hero{
  position:relative;
  overflow:hidden;
  color:#fff;
  background:
    radial-gradient(600px 420px at 78% 45%, rgba(36,120,185,.28) 0%, transparent 70%),
    radial-gradient(900px 500px at 15% 10%, rgba(230,194,122,.08) 0%, transparent 60%),
    linear-gradient(145deg, #051120 0%, #091d36 55%, #0d2b4d 100%);
}
.hero .wrap{display:grid;grid-template-columns:1.18fr .82fr;gap:40px;align-items:center;padding-top:64px;padding-bottom:84px}
.hero h1{font-size:clamp(30px,4.1vw,46px);line-height:1.22;margin:0 0 14px;font-weight:700;color:var(--gold)}
.hero-sub{font-size:clamp(16px,2vw,21px);color:#f8fafc;font-weight:500;line-height:1.45;margin:0 0 26px}
.hero-badges{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;max-width:520px;margin-bottom:28px}
.hbadge{
  display:flex;align-items:center;gap:10px;
  padding:11px 14px;
  border-radius:14px;
  background:rgba(255,255,255,.03);
  border:1.5px solid var(--gold-dim);
}
.hbadge svg{width:24px;height:24px;stroke:var(--gold);fill:none;stroke-width:1.7;flex-shrink:0}
.hbadge span{font-size:12.5px;font-weight:600;color:#f1f5f9;line-height:1.25}
.hero .cta{display:flex;gap:14px;flex-wrap:wrap;align-items:center}

/* Right Showcase Frame */
.showcase{
  position:relative;
  border:1.5px solid var(--gold-dim);
  border-radius:22px;
  padding:22px 22px 20px;
  background:linear-gradient(180deg,rgba(16,47,82,.55),rgba(5,17,32,.85));
  box-shadow:0 24px 60px rgba(0,0,0,.45), inset 0 0 24px rgba(230,194,122,.08);
  text-align:center;
}
.showcase-img-wrap{
  position:relative;
  aspect-ratio:1/1;
  max-height:310px;
  margin:0 auto;
  border-radius:14px;
  overflow:hidden;
  border:1px solid rgba(255,255,255,.15);
  background:#0a2239;
}
.showcase-img-wrap img{width:100%;height:100%;object-fit:cover;display:block}
.live-pill{
  position:absolute;
  right:12px;
  bottom:12px;
  padding:4px 13px;
  border-radius:999px;
  background:linear-gradient(135deg,#f3d99b,#cfa349);
  color:#071628;
  font-size:11px;
  font-weight:700;
  letter-spacing:.06em;
  box-shadow:0 4px 12px rgba(0,0,0,.35);
}
.showcase-title{margin:16px 0 2px;font-size:16px;font-weight:700;color:var(--gold);letter-spacing:.05em}
.showcase-id{font-size:13.5px;color:#e2e8f0;font-weight:600}
.gold-curve{position:absolute;bottom:0;left:0;width:100%;height:36px;pointer-events:none}

/* Sections */
section{padding:68px 0}
.eyebrow{color:#9a7428;font-weight:700;font-size:13px;letter-spacing:.12em}
h2{font-size:clamp(25px,3.2vw,34px);margin:6px 0 8px;color:var(--ink)}
.sub{color:var(--dim);margin:0 0 26px}

/* Filters */
.filters{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:26px}
.pill{padding:8px 18px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);cursor:pointer;font-family:inherit;font-size:14px;color:var(--ink)}
.pill.on{background:var(--ink);color:var(--gold);border-color:var(--ink)}
select{padding:9px 14px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);font-family:inherit;font-size:14px;color:var(--ink)}
.count{margin-left:auto;color:var(--dim);font-size:14px}

/* Cards */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(255px,1fr));gap:22px}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);overflow:hidden;transition:transform .2s,box-shadow .2s}
.card:hover{transform:translateY(-4px);box-shadow:0 18px 36px rgba(7,22,40,.12)}
.art{position:relative;aspect-ratio:4/3;background:linear-gradient(180deg,#0c2b4a,#071628)}
.art svg,.art img{width:100%;height:100%;object-fit:cover;display:block}
.tag{position:absolute;top:12px;padding:3px 12px;border-radius:999px;font-size:12px;font-weight:600}
.tag.code{left:12px;background:rgba(7,22,40,.88);color:var(--gold);border:1px solid var(--gold-dim)}
.tag.st{right:12px;color:#fff}
.st.ว่าง{background:var(--ok)}.st.จอง{background:var(--warn)}.st.ขายแล้ว{background:var(--bad)}
.body{padding:16px 18px 18px}
.body h3{margin:0 0 2px;font-size:18px}
.meta{color:var(--dim);font-size:13.5px;margin-bottom:12px}
.row{display:flex;align-items:center;justify-content:space-between}
.price{font-size:21px;font-weight:700;color:var(--ink)}
.ask{padding:8px 16px;border-radius:999px;background:#06c755;color:#fff;font-weight:600;font-size:13.5px}
.ask.off{background:#e2e8f0;color:#94a3b8;pointer-events:none}
.sold .art{filter:grayscale(.85) brightness(.85)}
.empty{grid-column:1/-1;text-align:center;color:var(--dim);padding:40px 0}

/* Steps & Policy */
.alt{background:#eef2f6}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.step{background:#fff;border-radius:var(--r);padding:22px;border:1px solid var(--line)}
.step b{display:grid;place-items:center;width:36px;height:36px;border-radius:50%;background:var(--ink);color:var(--gold);margin-bottom:12px}
.step h3{margin:0 0 4px;font-size:17px}.step p{margin:0;color:var(--dim);font-size:14.5px}
.policy{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.pol{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:22px}
.pol h3{margin:0 0 8px;font-size:17px}.pol p{margin:0;color:var(--dim);font-size:14.5px}
.contact{background:linear-gradient(155deg,#071628,#102f52);color:#fff;text-align:center;border-radius:26px;padding:48px 24px;border:1px solid var(--gold-dim)}
.contact p{color:#cbd5e1;max-width:520px;margin:0 auto 24px}
footer{padding:30px 0 40px;color:var(--dim);font-size:13.5px;text-align:center}

@media(max-width:860px){
  .hero .wrap{grid-template-columns:1fr;padding-top:42px;text-align:center}
  .hero-badges{margin:0 auto 26px}
  .hero .cta{justify-content:center}
  .showcase{max-width:380px;margin:auto;width:100%}
  .steps,.policy{grid-template-columns:1fr 1fr}
  nav ul{display:none}
}
@media(max-width:540px){
  .steps,.policy,.hero-badges{grid-template-columns:1fr}
  section{padding:50px 0}
}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <a class="logo" href="#top">
      <div class="logo-icon">✦</div>
      <span><strong id="shopName">SIAM AQUATICS</strong><small>BETTA EXPORT &amp; FARM</small></span>
    </a>
    <ul>
      <li><a href="#fish">ปลาทั้งหมด</a></li>
      <li><a href="#order">วิธีสั่งซื้อ</a></li>
      <li><a href="#policy">นโยบายร้าน</a></li>
      <li><a href="#contact">ติดต่อ</a></li>
    </ul>
    <a class="btn gold" id="navLine" href="#" target="_blank" rel="noopener">ทัก LINE / Inquiry</a>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap">
    <div>
      <h1>คัดสรรปลากัดคุณภาพ<br>พร้อมส่งในไทยและต่างประเทศ</h1>
      <div class="hero-sub">Individually Selected Betta Fish<br>• Real Media Before Purchase</div>

      <div class="hero-badges">
        <div class="hbadge">
          <svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
          <span>100%<br>Actual Fish</span>
        </div>
        <div class="hbadge">
          <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3a14 14 0 0 1 0 18M12 3a14 14 0 0 0 0 18"/></svg>
          <span>Domestic<br>&amp; Export</span>
        </div>
        <div class="hbadge">
          <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
          <span>Direct<br>Inquiry</span>
        </div>
      </div>

      <div class="cta">
        <a class="btn gold" href="#fish">SHOP BETTA FISH</a>
        <a class="btn line" id="heroLine" href="#" target="_blank" rel="noopener">ติดต่อผ่าน LINE</a>
      </div>
    </div>

    <!-- กรอบโชว์ปลากัดไฮไลต์ด้านขวา -->
    <div class="showcase">
      <div class="showcase-img-wrap">
        <img id="heroFishImg" src="https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=800&q=85" alt="Premium Halfmoon Betta">
        <span class="live-pill">LIVE INVENTORY</span>
      </div>
      <div class="showcase-title" id="heroFishTitle">PREMIUM HALFMOON BETTA</div>
      <div class="showcase-id" id="heroFishId">ID: HM-042</div>
    </div>
  </div>
  <svg class="gold-curve" viewBox="0 0 1440 36" preserveAspectRatio="none">
    <path d="M0 10 Q720 40 1440 8" fill="none" stroke="rgba(230,194,122,0.55)" stroke-width="2"/>
  </svg>
</header>

<main>
  <section id="fish">
    <div class="wrap">
      <div class="eyebrow">COLLECTION</div>
      <h2>ปลาทั้งหมด (Available Betta)</h2>
      <p class="sub">ปลาแต่ละตัวมีเพียงตัวเดียว ถ่ายจากตัวจริง เมื่อมีผู้จองหรือสั่งซื้อแล้วสถานะจะอัปเดตทันที</p>
      <div class="filters" id="filters"></div>
      <div class="grid" id="grid"></div>
    </div>
  </section>

  <section class="alt" id="order">
    <div class="wrap">
      <div class="eyebrow">HOW TO ORDER</div>
      <h2>วิธีสั่งซื้อ (ในไทยและต่างประเทศ)</h2>
      <p class="sub">ขั้นตอนง่าย ๆ 4 ขั้น สอบถามและยืนยันตัวปลาได้โดยตรงผ่าน LINE</p>
      <div class="steps">
        <div class="step"><b>1</b><h3>เลือกปลา</h3><p>เลือกตัวที่ถูกใจ จดรหัสปลา เช่น B-001</p></div>
        <div class="step"><b>2</b><h3>ทัก LINE</h3><p>กดปุ่มสอบถามใต้ตัวปลา ข้อความรหัสจะถูกใส่ให้อัตโนมัติ</p></div>
        <div class="step"><b>3</b><h3>ยืนยันและชำระเงิน</h3><p>แจ้งประเทศ/จังหวัดปลายทางเพื่อคำนวณค่าส่ง และโอนชำระเพื่อล็อกปลา</p></div>
        <div class="step"><b>4</b><h3>แพ็กและจัดส่ง</h3><p>แพ็กตามมาตรฐานส่งออก/ในประเทศ พร้อมแจ้งเลขพัสดุให้ติดตาม</p></div>
      </div>
    </div>
  </section>

  <section id="policy">
    <div class="wrap">
      <div class="eyebrow">POLICY</div>
      <h2>นโยบายร้าน</h2>
      <p class="sub">เงื่อนไขการจอง การจัดส่งในประเทศ/ต่างประเทศ และการรับประกัน</p>
      <div class="policy">
        <div class="pol"><h3>การจอง</h3><p>จองปลาได้ 24 ชั่วโมง หากไม่ชำระตามเวลา ปลาจะกลับเป็นสถานะว่าง</p></div>
        <div class="pol"><h3>การจัดส่ง (Domestic &amp; Export)</h3><p>ในประเทศส่งด่วน EMS/เอกชน • ต่างประเทศจัดส่งผ่าน Transhipper ตามรอบประเทศปลายทาง</p></div>
        <div class="pol"><h3>การเคลมสินค้า (DOA)</h3><p>หากเกิดความเสียหายระหว่างขนส่ง แจ้งภายใน 1 ชั่วโมงพร้อมคลิปตอนเปิดกล่องโดยไม่ตัดต่อ</p></div>
      </div>
    </div>
  </section>

  <section style="padding-top:0" id="contact">
    <div class="wrap">
      <div class="contact">
        <h2 style="margin-top:0;color:var(--gold)">สนใจตัวไหน ทักสอบถามได้เลย</h2>
        <p>สอบถามราคา ขอดูคลิปวิดีโอเพิ่มเติม หรือแจ้งประเทศปลายทางเพื่อเช็กค่าขนส่ง</p>
        <a class="btn gold" id="ctaLine" href="#" target="_blank" rel="noopener">แอด LINE ร้าน / Direct Inquiry</a>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">© <span id="yr"></span> <span id="shopName2">SIAM AQUATICS</span> • Curated Ornamental Betta Fish</div>
</footer>

<script>
/* ===== แก้ข้อมูลร้านและรายการปลาตรงนี้ ===== */
const SHOP = {
  name: "SIAM AQUATICS",
  line: "@yourshop", // ใส่ LINE OA ID ของร้าน (ขึ้นต้นด้วย @)
  heroTitle: "PREMIUM HALFMOON BETTA",
  heroId: "ID: HM-042",
  heroImg: "https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=800&q=85"
};

const FISH = [
  { id:"B-001", name:"น้ำเงินหมึก",   tail:"ฮาล์ฟมูน",  color:"น้ำเงิน",    sex:"ผู้",  size:"2.5 นิ้ว", price:450, status:"ว่าง",    c1:"#1e40af", c2:"#60a5fa", img:"https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=700&q=80" },
  { id:"B-002", name:"แดงสด",         tail:"คราวน์เทล", color:"แดง",       sex:"ผู้",  size:"2.4 นิ้ว", price:380, status:"ว่าง",    c1:"#b91c1c", c2:"#f87171", img:"https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?auto=format&fit=crop&w=700&q=80" },
  { id:"B-003", name:"ลายหินอ่อน",    tail:"ดับเบิลเทล",color:"ลายหินอ่อน",sex:"ผู้",  size:"2.6 นิ้ว", price:650, status:"จอง",     c1:"#f1f5f9", c2:"#ef4444", img:"https://images.unsplash.com/photo-1544551763-77ef2d0cfc6c?auto=format&fit=crop&w=700&q=80" },
  { id:"B-004", name:"ม่วงนิล",       tail:"ฮาล์ฟมูน",  color:"ม่วง",      sex:"ผู้",  size:"2.5 นิ้ว", price:520, status:"ว่าง",    c1:"#6d28d9", c2:"#c084fc", img:"https://images.unsplash.com/photo-1535591273668-578e31182c4f?auto=format&fit=crop&w=700&q=80" },
  { id:"B-005", name:"ทองเหลือง",     tail:"พลาคัด",    color:"เหลือง",    sex:"เมีย", size:"2.2 นิ้ว", price:250, status:"ว่าง",    c1:"#ca8a04", c2:"#fde047", img:"" },
  { id:"B-006", name:"ฟ้าเมทัลลิก",   tail:"พลาคัด",    color:"ฟ้า",       sex:"ผู้",  size:"2.3 นิ้ว", price:300, status:"ว่าง",    c1:"#0e7490", c2:"#67e8f9", img:"" },
  { id:"B-007", name:"ส้มไฟ",         tail:"คราวน์เทล", color:"ส้ม",       sex:"ผู้",  size:"2.4 นิ้ว", price:420, status:"ขายแล้ว", c1:"#c2410c", c2:"#fdba74", img:"" },
  { id:"B-008", name:"ขาวหิมะ",       tail:"ดับเบิลเทล",color:"ขาว",       sex:"ผู้",  size:"2.5 นิ้ว", price:700, status:"ว่าง",    c1:"#e2e8f0", c2:"#bae6fd", img:"" }
];
/* ========================================== */

const $ = s => document.querySelector(s);
const lineUrl = t => "https://line.me/R/oaMessage/" + encodeURIComponent(SHOP.line) + "/?" + encodeURIComponent(t || "Hello, I am interested in your Betta fish.");
const TAILS = {
  "ฮาล์ฟมูน":   "M112 75 C150 8,196 22,198 75 C196 128,150 142,112 75Z",
  "คราวน์เทล":  "M112 75 L192 18 L172 48 L198 40 L174 68 L200 75 L174 82 L198 110 L172 102 L192 132Z",
  "ดับเบิลเทล": "M112 75 C140 18,185 6,192 44 C172 56,150 66,112 75 C150 84,172 94,192 106 C185 144,140 132,112 75Z",
  "พลาคัด":     "M112 75 C135 48,166 54,170 75 C166 96,135 102,112 75Z"
};
function fishSVG(f){
  const g = "g" + f.id.replace(/\W/g,"");
  return `<svg viewBox="0 0 220 150" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ปลากัด ${f.name}">
  <defs><linearGradient id="${g}" x1="0" x2="1"><stop offset="0" stop-color="${f.c1}"/><stop offset="1" stop-color="${f.c2}"/></linearGradient></defs>
  <path d="${TAILS[f.tail] || TAILS["ฮาล์ฟมูน"]}" fill="url(#${g})" opacity=".92"/>
  <path d="M68 58 C72 26,102 28,108 60Z" fill="${f.c2}" opacity=".9"/>
  <path d="M72 92 C58 128,96 130,102 94Z" fill="${f.c2}" opacity=".85"/>
  <ellipse cx="82" cy="75" rx="40" ry="21" fill="url(#${g})"/>
  <circle cx="58" cy="70" r="5" fill="#fff"/><circle cx="57" cy="70" r="2.6" fill="#071628"/></svg>`;
}

let tail = "ทั้งหมด", color = "ทั้งหมด", status = "ทั้งหมด";
function renderFilters(){
  const tails = ["ทั้งหมด", ...new Set(FISH.map(f => f.tail))];
  const colors = ["ทั้งหมด", ...new Set(FISH.map(f => f.color))];
  $("#filters").innerHTML = tails.map(t => `<button class="pill ${t===tail?"on":""}" data-t="${t}">${t}</button>`).join("") +
    `<select id="selColor" aria-label="สี">${colors.map(c => `<option ${c===color?"selected":""}>${c==="ทั้งหมด"?"ทุกสี":c}</option>`).join("")}</select>` +
    `<select id="selStatus" aria-label="สถานะ">${["ทั้งหมด","ว่าง","จอง","ขายแล้ว"].map(s => `<option value="${s}" ${s===status?"selected":""}>${s==="ทั้งหมด"?"ทุกสถานะ":s}</option>`).join("")}</select><span class="count" id="count"></span>`;
  document.querySelectorAll(".pill").forEach(b => b.onclick = () => { tail = b.dataset.t; render(); });
  $("#selColor").onchange = e => { color = e.target.value === "ทุกสี" ? "ทั้งหมด" : e.target.value; render(); };
  $("#selStatus").onchange = e => { status = e.target.value; render(); };
}
function render(){
  renderFilters();
  const order = { "ว่าง":0, "จอง":1, "ขายแล้ว":2 };
  const list = FISH.filter(f => (tail==="ทั้งหมด"||f.tail===tail) && (color==="ทั้งหมด"||f.color===color) && (status==="ทั้งหมด"||f.status===status))
    .sort((a,b) => order[a.status] - order[b.status]);
  $("#count").textContent = list.length + " ตัว";
  $("#grid").innerHTML = list.length ? list.map(f => `
    <article class="card ${f.status==="ขายแล้ว"?"sold":""}">
      <div class="art">${f.img ? `<img src="${f.img}" alt="${f.name}" loading="lazy">` : fishSVG(f)}
        <span class="tag code">${f.id}</span><span class="tag st ${f.status}">${f.status}</span></div>
      <div class="body"><h3>${f.name}</h3>
        <div class="meta">${f.tail} • ${f.color} • ${f.sex} • ${f.size}</div>
        <div class="row"><div class="price">฿${f.price.toLocaleString("th-TH")}</div>
        ${f.status==="ขายแล้ว" ? `<span class="ask off">ขายแล้ว</span>` : `<a class="ask" target="_blank" rel="noopener" href="${lineUrl("สนใจปลากัดรหัส "+f.id+" ("+f.name+") / Interested in "+f.id)}">${f.status==="จอง"?"ถามคิว":"สอบถาม"}</a>`}</div></div>
    </article>`).join("") : `<div class="empty">ไม่พบปลาตามตัวกรองที่เลือก ลองเปลี่ยนตัวกรอง หรือทัก LINE ฝากสเปคปลาที่อยากได้</div>`;
}

document.title = SHOP.name + " | Curated Betta Fish • Domestic & Export";
$("#shopName").textContent = $("#shopName2").textContent = SHOP.name;
$("#heroFishTitle").textContent = SHOP.heroTitle;
$("#heroFishId").textContent = SHOP.heroId;
$("#heroFishImg").src = SHOP.heroImg;
["#navLine","#heroLine","#ctaLine"].forEach(s => $(s).href = lineUrl());
$("#yr").textContent = new Date().getFullYear();
render();
</script>
</body>
</html>
