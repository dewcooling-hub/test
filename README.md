<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Betta Studio | Curated Betta Fish • Domestic & Worldwide Export</title>
<meta name="description" content="Curated ornamental betta fish with real photos and videos. Direct inquiry via LINE for domestic and international buyers.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{--ink:#0b2a3c;--sea:#0e6f8f;--sea2:#14a3b8;--mint:#d9f3ef;--sand:#fbf8f2;--card:#fff;--line:#e5ece9;--dim:#5a7280;--coral:#ff6b4a;--gold:#e6b85c;--ok:#12a36b;--warn:#f59e0b;--bad:#98a4ad;--r:18px}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;font-family:"Prompt",system-ui,"Noto Sans Thai",sans-serif;color:var(--ink);background:var(--sand);line-height:1.6}
a{color:inherit;text-decoration:none}
.wrap{max-width:1120px;margin:auto;padding:0 20px}
/* nav */
nav{position:sticky;top:0;z-index:20;background:rgba(251,248,242,.92);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:60px}
.logo{font-weight:700;font-size:20px;display:flex;gap:8px;align-items:center}
.logo i{width:12px;height:12px;border-radius:50%;background:var(--coral);display:inline-block}
nav ul{display:flex;gap:22px;list-style:none;margin:0;padding:0;font-size:15px;color:var(--dim)}
nav ul a:hover{color:var(--ink)}
.btn{display:inline-flex;align-items:center;gap:8px;padding:11px 22px;border-radius:999px;font-weight:600;font-size:15px;border:0;cursor:pointer;font-family:inherit;transition:transform .15s,box-shadow .15s}
.btn:hover{transform:translateY(-2px)}
.btn.line{background:#06c755;color:#fff;box-shadow:0 8px 20px rgba(6,199,85,.28)}
.btn.ghost{background:rgba(255,255,255,.06);color:#fff;border:1.5px solid rgba(255,255,255,.45)}
/* formal hero */
.hero{position:relative;overflow:hidden;color:#fff;background:radial-gradient(1100px 520px at 82% 15%,rgba(230,184,92,.16) 0%,transparent 55%),radial-gradient(1200px 500px at 85% 10%,#1fb6c9 0%,transparent 60%),linear-gradient(155deg,#061d2b 0%,#093a50 55%,#0c5b78 100%)}
.hero .wrap{display:grid;grid-template-columns:1.15fr .85fr;gap:34px;align-items:center;padding-top:64px;padding-bottom:92px}
.chip{display:inline-flex;align-items:center;gap:8px;padding:5px 15px;border-radius:999px;background:rgba(255,255,255,.1);border:1px solid rgba(230,184,92,.45);color:#f9e2ac;font-size:12.5px;font-weight:600;letter-spacing:.09em;text-transform:uppercase}
.hero h1{font-size:clamp(30px,4.2vw,48px);line-height:1.16;margin:16px 0 14px;font-weight:700}
.hero h1 em{font-style:normal;color:var(--gold)}
.hero-sub-en{font-size:14px;color:#9fd4e3;letter-spacing:.04em;margin:-4px 0 14px;font-weight:500}
.hero p{font-size:16.5px;color:#d6ecf3;max-width:520px;margin:0 0 26px}
.hero .cta{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:26px}
.hero-badges{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;max-width:540px}
.hbadge{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.18);border-radius:14px;padding:10px 12px}
.hbadge strong{display:block;font-size:13.5px;color:#fff}
.hbadge span{display:block;font-size:12px;color:#bce0ec}
.hero-card{position:relative;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.22);border-radius:24px;padding:18px;backdrop-filter:blur(8px);box-shadow:0 24px 48px rgba(0,0,0,.32)}
.hero-art{position:relative;border-radius:16px;overflow:hidden;background:linear-gradient(180deg,rgba(14,111,143,.35),rgba(6,29,43,.75))}
.hero-art svg{width:100%;height:auto;display:block;filter:drop-shadow(0 16px 28px rgba(0,0,0,.35));animation:float 5s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-8px) rotate(-1deg)}}
.hero-meta{display:flex;align-items:center;justify-content:space-between;gap:10px;padding-top:14px;font-size:13px;color:#d6ecf3}
.hero-meta b{color:var(--gold);font-weight:600}
.bub{position:absolute;border-radius:50%;border:2px solid rgba(255,255,255,.3);animation:rise 7s linear infinite}
@keyframes rise{from{transform:translateY(0);opacity:.85}to{transform:translateY(-240px);opacity:0}}
.wave{position:absolute;bottom:-1px;left:0;width:100%;height:60px}
/* sections */
section{padding:70px 0}
.eyebrow{color:var(--sea);font-weight:600;font-size:14px;letter-spacing:.1em}
h2{font-size:clamp(26px,3.4vw,36px);margin:6px 0 10px}
.sub{color:var(--dim);margin:0 0 28px}
/* filters */
.filters{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:26px}
.pill{padding:8px 18px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);cursor:pointer;font-family:inherit;font-size:14px;color:var(--ink)}
.pill.on{background:var(--ink);color:#fff;border-color:var(--ink)}
select{padding:9px 14px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);font-family:inherit;font-size:14px;color:var(--ink)}
.count{margin-left:auto;color:var(--dim);font-size:14px}
/* cards */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:22px}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);overflow:hidden;transition:transform .2s,box-shadow .2s}
.card:hover{transform:translateY(-4px);box-shadow:0 18px 36px rgba(11,42,60,.12)}
.art{position:relative;aspect-ratio:4/3;background:linear-gradient(180deg,#0c4a66,#0a2f45)}
.art svg,.art img{width:100%;height:100%;object-fit:cover;display:block}
.tag{position:absolute;top:12px;padding:3px 12px;border-radius:999px;font-size:12px;font-weight:600}
.tag.code{left:12px;background:rgba(255,255,255,.92);color:var(--ink)}
.tag.st{right:12px;color:#fff}
.st.ว่าง{background:var(--ok)}.st.จอง{background:var(--warn)}.st.ขายแล้ว{background:var(--bad)}
.body{padding:16px 18px 18px}
.body h3{margin:0 0 2px;font-size:18px}
.meta{color:var(--dim);font-size:13.5px;margin-bottom:12px}
.row{display:flex;align-items:center;justify-content:space-between}
.price{font-size:22px;font-weight:700;color:var(--sea)}
.price small{font-size:13px;font-weight:500;color:var(--dim)}
.ask{padding:8px 16px;border-radius:999px;background:#06c755;color:#fff;font-weight:600;font-size:14px}
.ask.off{background:#e3e8ea;color:#8a979f;pointer-events:none}
.sold .art{filter:grayscale(.85) brightness(.85)}
.empty{grid-column:1/-1;text-align:center;color:var(--dim);padding:40px 0}
/* steps */
.alt{background:var(--mint)}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.step{background:#fff;border-radius:var(--r);padding:22px;position:relative;border:1px solid #cfe9e4}
.step b{display:grid;place-items:center;width:38px;height:38px;border-radius:50%;background:var(--sea);color:#fff;margin-bottom:12px}
.step h3{margin:0 0 4px;font-size:17px}.step p{margin:0;color:var(--dim);font-size:14.5px}
.policy{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.pol{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:22px}
.pol h3{margin:0 0 8px;font-size:17px}.pol p{margin:0;color:var(--dim);font-size:14.5px}
.contact{background:linear-gradient(160deg,#08283a,#0e6f8f);color:#fff;text-align:center;border-radius:28px;padding:50px 24px}
.contact p{color:#cfe6ee;max-width:520px;margin:0 auto 24px}
footer{padding:30px 0 40px;color:var(--dim);font-size:13.5px;text-align:center}
@media(max-width:860px){.hero .wrap{grid-template-columns:1fr;padding-top:44px}.hero-card{max-width:440px;margin:auto;width:100%}.steps,.policy{grid-template-columns:1fr 1fr}nav ul{display:none}}
@media(max-width:540px){.steps,.policy,.hero-badges{grid-template-columns:1fr}section{padding:50px 0}}
</style>
</head>
<body>

<nav><div class="wrap">
  <a class="logo" href="#top"><i></i><span id="shopName">Betta Studio</span></a>
  <ul><li><a href="#fish">ปลาทั้งหมด</a></li><li><a href="#order">วิธีสั่งซื้อ</a></li><li><a href="#policy">นโยบายร้าน</a></li><li><a href="#contact">ติดต่อ</a></li></ul>
  <a class="btn line" id="navLine" href="#" target="_blank" rel="noopener">ทัก LINE</a>
</div></nav>

<header class="hero" id="top">
  <div class="wrap">
    <div>
      <span class="chip">ORNAMENTAL BETTA • DOMESTIC &amp; EXPORT</span>
      <h1>คัดสรรปลากัดคุณภาพ<br><em>พร้อมส่งในไทยและต่างประเทศ</em></h1>
      <div class="hero-sub-en">Individually Selected Betta Fish • Real Media Before Purchase</div>
      <p>ตรวจสอบรูปถ่ายและคลิปวิดีโอของปลาแต่ละตัวได้ก่อนตัดสินใจ พร้อมรองรับการจัดส่งภายในประเทศและส่งออกต่างประเทศตามเงื่อนไขที่ตกลงกัน</p>
      <div class="cta">
        <a class="btn line" href="#fish">เลือกชมปลากัด</a>
        <a class="btn ghost" href="#policy">เงื่อนไขการจัดส่งและการเคลม</a>
      </div>
      <div class="hero-badges">
        <div class="hbadge"><strong>100% Actual Fish</strong><span>รูปและคลิปตรงรหัสตัวจริง</span></div>
        <div class="hbadge"><strong>Domestic &amp; Export</strong><span>รองรับผู้ซื้อในไทยและต่างชาติ</span></div>
        <div class="hbadge"><strong>Direct Inquiry</strong><span>สอบถามราคาและค่าส่งทาง LINE</span></div>
      </div>
    </div>
    <div class="hero-card">
      <div class="hero-art" id="heroArt">
        <span class="bub" style="width:18px;height:18px;left:8%;bottom:8%"></span>
        <span class="bub" style="width:12px;height:12px;left:22%;bottom:2%;animation-delay:2s"></span>
        <span class="bub" style="width:22px;height:22px;right:10%;bottom:12%;animation-delay:4s"></span>
      </div>
      <div class="hero-meta">
        <span>ONE FISH • ONE CODE</span>
        <b>READY FOR INQUIRY</b>
      </div>
    </div>
  </div>
  <svg class="wave" viewBox="0 0 1440 60" preserveAspectRatio="none"><path d="M0 30 C240 70 480 0 720 30 C960 60 1200 10 1440 35 L1440 60 L0 60Z" fill="#fbf8f2"/></svg>
</header>

<main>
<section id="fish"><div class="wrap">
  <div class="eyebrow">COLLECTION</div>
  <h2>ปลาทั้งหมด</h2>
  <p class="sub">ปลาแต่ละตัวมีเพียงตัวเดียว เมื่อมีคนจองหรือซื้อแล้วสถานะจะเปลี่ยนทันที</p>
  <div class="filters" id="filters"></div>
  <div class="grid" id="grid"></div>
</div></section>

<section class="alt" id="order"><div class="wrap">
  <div class="eyebrow">HOW TO ORDER</div>
  <h2>วิธีสั่งซื้อ</h2>
  <p class="sub">ขั้นตอนง่าย ๆ 4 ขั้น ทุกอย่างคุยกันผ่าน LINE</p>
  <div class="steps">
    <div class="step"><b>1</b><h3>เลือกปลา</h3><p>เลือกตัวที่ถูกใจ จดรหัสปลา เช่น B-001</p></div>
    <div class="step"><b>2</b><h3>ทัก LINE</h3><p>กดปุ่มสอบถามใต้ตัวปลา ข้อความรหัสจะถูกใส่ให้อัตโนมัติ</p></div>
    <div class="step"><b>3</b><h3>โอนเงิน</h3><p>ยืนยันยอดค่าปลาและค่าส่ง (ในไทย/ต่างประเทศ) แล้วส่งสลิปเพื่อล็อกตัว</p></div>
    <div class="step"><b>4</b><h3>แพ็กและจัดส่ง</h3><p>แพ็กตามมาตรฐานพร้อมแจ้งเลขพัสดุหรือรายละเอียดการจัดส่งให้ติดตาม</p></div>
  </div>
</div></section>

<section id="policy"><div class="wrap">
  <div class="eyebrow">POLICY</div>
  <h2>นโยบายร้าน</h2>
  <p class="sub">แก้ข้อความในส่วนนี้ให้ตรงกับเงื่อนไขจริงของร้านก่อนเผยแพร่</p>
  <div class="policy">
    <div class="pol"><h3>การจอง</h3><p>จองปลาได้ [X] ชั่วโมง หากไม่โอนตามเวลา ปลาจะกลับเป็นสถานะว่าง</p></div>
    <div class="pol"><h3>การจัดส่ง (ในไทย &amp; ต่างประเทศ)</h3><p>ในประเทศส่งผ่าน [ชื่อขนส่ง] ค่าส่ง [XX] บาท / ต่างประเทศจัดส่งผ่าน [Transhipper / ช่องทางส่งออก] ตามประเทศปลายทาง</p></div>
    <div class="pol"><h3>การเคลมสินค้า</h3><p>หากมีปัญหาจากการขนส่ง แจ้งภายใน [X] ชั่วโมงพร้อมคลิปตอนเปิดกล่องโดยไม่ตัดต่อ ตามเงื่อนไขของร้าน</p></div>
  </div>
</div></section>

<section style="padding-top:0" id="contact"><div class="wrap">
  <div class="contact">
    <h2 style="margin-top:0">สนใจตัวไหน ทักมาได้เลย</h2>
    <p>ตอบแชททุกวัน [เวลาทำการของร้าน] สอบถามราคา ขอดูคลิปเพิ่ม หรือแจ้งประเทศปลายทางเพื่อเช็กค่าส่ง</p>
    <a class="btn line" id="ctaLine" href="#" target="_blank" rel="noopener">แอด LINE ร้าน</a>
  </div>
</div></section>
</main>

<footer><div class="wrap">© <span id="yr"></span> <span id="shopName2">Betta Studio</span> • ข้อมูลปลาและราคาในหน้านี้เป็นตัวอย่าง กรุณาแก้ไขในไฟล์ก่อนใช้งานจริง</div></footer>

<script>
/* ===== แก้ตรงนี้ ===== */
const SHOP = { name: "Betta Studio", line: "@yourshop" };   // ใส่ LINE OA ID ของร้าน (ขึ้นต้นด้วย @)
const FISH = [  // status: "ว่าง" | "จอง" | "ขายแล้ว"   img: ใส่ path รูปจริงได้ เช่น "img/B-001.jpg"
  { id:"B-001", name:"น้ำเงินหมึก",   tail:"ฮาล์ฟมูน",  color:"น้ำเงิน", sex:"ผู้",  size:"2.5 นิ้ว", price:450, status:"ว่าง",    c1:"#1e40af", c2:"#60a5fa", img:"" },
  { id:"B-002", name:"แดงสด",         tail:"คราวน์เทล", color:"แดง",    sex:"ผู้",  size:"2.4 นิ้ว", price:380, status:"ว่าง",    c1:"#b91c1c", c2:"#f87171", img:"" },
  { id:"B-003", name:"ลายหินอ่อน",    tail:"ดับเบิลเทล",color:"ลายหินอ่อน",sex:"ผู้",size:"2.6 นิ้ว",price:650, status:"จอง",     c1:"#f1f5f9", c2:"#ef4444", img:"" },
  { id:"B-004", name:"ม่วงนิล",       tail:"ฮาล์ฟมูน",  color:"ม่วง",   sex:"ผู้",  size:"2.5 นิ้ว", price:520, status:"ว่าง",    c1:"#6d28d9", c2:"#c084fc", img:"" },
  { id:"B-005", name:"ทองเหลือง",     tail:"พลาคัด",    color:"เหลือง", sex:"เมีย", size:"2.2 นิ้ว", price:250, status:"ว่าง",    c1:"#ca8a04", c2:"#fde047", img:"" },
  { id:"B-006", name:"ฟ้าเมทัลลิก",   tail:"พลาคัด",    color:"ฟ้า",    sex:"ผู้",  size:"2.3 นิ้ว", price:300, status:"ว่าง",    c1:"#0e7490", c2:"#67e8f9", img:"" },
  { id:"B-007", name:"ส้มไฟ",         tail:"คราวน์เทล", color:"ส้ม",    sex:"ผู้",  size:"2.4 นิ้ว", price:420, status:"ขายแล้ว", c1:"#c2410c", c2:"#fdba74", img:"" },
  { id:"B-008", name:"ขาวหิมะ",       tail:"ดับเบิลเทล",color:"ขาว",    sex:"ผู้",  size:"2.5 นิ้ว", price:700, status:"ว่าง",    c1:"#e2e8f0", c2:"#bae6fd", img:"" }
];
/* ===================== */

const $ = s => document.querySelector(s);
const lineUrl = t => "https://line.me/R/oaMessage/" + encodeURIComponent(SHOP.line) + "/?" + encodeURIComponent(t || "สอบถามร้านปลากัดครับ");
const TAILS = {
  "ฮาล์ฟมูน":   "M112 75 C150 8,196 22,198 75 C196 128,150 142,112 75Z",
  "คราวน์เทล":  "M112 75 L192 18 L172 48 L198 40 L174 68 L200 75 L174 82 L198 110 L172 102 L192 132Z",
  "ดับเบิลเทล": "M112 75 C140 18,185 6,192 44 C172 56,150 66,112 75 C150 84,172 94,192 106 C185 144,140 132,112 75Z",
  "พลาคัด":     "M112 75 C135 48,166 54,170 75 C166 96,135 102,112 75Z"
};
function fishSVG(f, big){
  const g = "g" + f.id.replace(/\W/g,"") + (big ? "h" : "");
  return `<svg viewBox="0 0 220 150" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ปลากัด ${f.name}">
  <defs><linearGradient id="${g}" x1="0" x2="1"><stop offset="0" stop-color="${f.c1}"/><stop offset="1" stop-color="${f.c2}"/></linearGradient>
  <radialGradient id="${g}w" cx=".5" cy="0" r="1"><stop offset="0" stop-color="#1b7da0" stop-opacity=".55"/><stop offset="1" stop-color="#0a2f45" stop-opacity="0"/></radialGradient></defs>
  ${big ? "" : `<rect width="220" height="150" fill="url(#${g}w)"/>
  <g opacity=".5" fill="#fff"><circle cx="30" cy="30" r="3"/><circle cx="42" cy="52" r="2"/><circle cx="190" cy="120" r="3"/></g>`}
  <path d="${TAILS[f.tail] || TAILS["ฮาล์ฟมูน"]}" fill="url(#${g})" opacity=".92"/>
  <path d="M68 58 C72 26,102 28,108 60Z" fill="${f.c2}" opacity=".9"/>
  <path d="M72 92 C58 128,96 130,102 94Z" fill="${f.c2}" opacity=".85"/>
  <ellipse cx="82" cy="75" rx="40" ry="21" fill="url(#${g})"/>
  <path d="M44 74 Q60 64 74 70" stroke="#fff" stroke-opacity=".35" fill="none" stroke-width="2" stroke-linecap="round"/>
  <circle cx="58" cy="70" r="5" fill="#fff"/><circle cx="57" cy="70" r="2.6" fill="#0b2a3c"/></svg>`;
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
        ${f.status==="ขายแล้ว" ? `<span class="ask off">ขายแล้ว</span>` : `<a class="ask" target="_blank" rel="noopener" href="${lineUrl("สนใจปลากัดรหัส "+f.id+" ("+f.name+") ครับ")}">${f.status==="จอง"?"ถามคิว":"สอบถาม"}</a>`}</div></div>
    </article>`).join("") : `<div class="empty">ไม่พบปลาตามตัวกรองที่เลือก ลองเปลี่ยนตัวกรอง หรือทัก LINE ฝากสเปคปลาที่อยากได้</div>`;
}
document.title = SHOP.name + " | Curated Betta Fish • Domestic & Export";
$("#shopName").textContent = $("#shopName2").textContent = SHOP.name;
["#navLine","#ctaLine"].forEach(s => $(s).href = lineUrl());
$("#yr").textContent = new Date().getFullYear();
$("#heroArt").insertAdjacentHTML("afterbegin", fishSVG({ id:"HERO", tail:"ฮาล์ฟมูน", c1:"#ff5a3c", c2:"#ffd0a8", name:"hero" }, true));
render();
</script>
</body>
</html>
