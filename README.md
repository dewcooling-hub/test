<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Betta Studio | Curated Ornamental Betta Fish</title>
<meta name="description" content="คัดสรรปลากัดคุณภาพ ตรวจสอบรูปและคลิปก่อนตัดสินใจ สั่งซื้อง่ายผ่าน LINE และ WhatsApp">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#091928;
  --navy:#102942;
  --sea:#8c6219;
  --sea2:#d4a24c;
  --mint:#f2ede2;
  --sand:#f7f5f0;
  --card:#ffffff;
  --line:#e2e8ec;
  --dim:#566b78;
  --ok:#0f9d68;
  --warn:#d98a08;
  --bad:#8b97a0;
  --r:18px;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:"Prompt",system-ui,"Noto Sans Thai",sans-serif;color:var(--ink);background:var(--sand);line-height:1.65}
a{color:inherit;text-decoration:none}
.wrap{max-width:1140px;margin:auto;padding:0 22px}

/* nav */
nav{position:sticky;top:0;z-index:25;background:rgba(247,245,240,.92);backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:64px;gap:12px}
.logo{font-weight:700;font-size:19px;display:flex;gap:10px;align-items:center;letter-spacing:.02em}
.logo i{width:11px;height:11px;border-radius:50%;background:var(--sea2);display:inline-block}
nav ul{display:flex;gap:22px;list-style:none;margin:0;padding:0;font-size:14.5px;color:var(--dim)}
nav ul a:hover{color:var(--ink)}
.nav-right{display:flex;align-items:center;gap:10px}
.lang-switch{display:inline-flex;background:#e8ecee;padding:3px;border-radius:999px;border:1px solid #d5dde2}
.lang-btn{border:0;background:transparent;padding:5px 11px;border-radius:999px;font-family:inherit;font-size:12.5px;font-weight:600;color:var(--dim);cursor:pointer;transition:background .15s,color .15s}
.lang-btn.on{background:var(--ink);color:#fff}

.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:11px 22px;border-radius:999px;font-weight:600;font-size:14.5px;border:0;cursor:pointer;font-family:inherit;transition:transform .15s,box-shadow .15s}
.btn:hover{transform:translateY(-2px)}
.btn.line{background:#06c755;color:#fff;box-shadow:0 8px 20px rgba(6,199,85,.24)}
.btn.ghost{background:transparent;color:#fff;border:1.5px solid rgba(255,255,255,.45)}

/* hero */
.hero{position:relative;overflow:hidden;color:#fff;background:radial-gradient(900px 480px at 85% 15%,rgba(212,162,76,.18) 0%,transparent 60%),linear-gradient(160deg,#071422 0%,#0e253b 58%,#143552 100%)}
.hero .wrap{display:grid;grid-template-columns:1.12fr .88fr;gap:34px;align-items:center;padding-top:66px;padding-bottom:98px}
.chip{display:inline-block;padding:5px 15px;border-radius:999px;background:rgba(230,194,122,.14);border:1px solid rgba(230,194,122,.35);color:#f0d295;font-size:12.5px;font-weight:600;letter-spacing:.1em}
.hero h1{font-size:clamp(30px,4.2vw,46px);line-height:1.18;margin:16px 0 10px;font-weight:700}
.hero h1 em{font-style:normal;color:#e6c27a}
.en-lead{font-size:17px;color:#e6c27a;font-weight:500;margin:0 0 14px}
.hero p{font-size:16px;color:#c9d6df;max-width:540px;margin:0 0 26px}
.hero p span.sub-en{display:block;font-size:14.5px;color:#9eb3c2;margin-top:6px}
.hero .cta{display:flex;gap:12px;flex-wrap:wrap}
.trust{list-style:none;margin:26px 0 0;padding:0;display:grid;gap:8px;font-size:14.5px;color:#e2ebf0}
.trust li::before{content:"";display:inline-block;width:7px;height:7px;border-radius:50%;background:#d4a24c;margin-right:10px}
.trust li span{color:#9eb3c2;font-size:13px;margin-left:6px}
.wave{position:absolute;bottom:-1px;left:0;width:100%;height:60px}

/* tank */
.hero-art{position:relative}
.tank{position:relative;border-radius:26px;overflow:hidden;border:1px solid rgba(230,194,122,.35);box-shadow:0 28px 60px rgba(0,0,0,.45);cursor:pointer;touch-action:manipulation;user-select:none;-webkit-user-select:none}
.tank>svg{width:100%;height:auto;display:block}
.bob{animation:bob 6s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-9px)}}
.bub2{animation:rise2 8s linear infinite}
@keyframes rise2{from{transform:translateY(0);opacity:.8}to{transform:translateY(-300px);opacity:0}}
.tl{transform-box:fill-box;transform-origin:0% 50%;animation:wag .45s ease-in-out infinite alternate}
@keyframes wag{from{transform:rotate(-7deg)}to{transform:rotate(7deg)}}
.card .tl{animation-play-state:paused}.card:hover .tl{animation-play-state:running}
.fz{position:absolute;left:0;top:0;will-change:transform;pointer-events:none}.fi{width:100%;height:100%}.fz svg{width:100%;height:100%;display:block;overflow:visible}
.pel{position:absolute;left:0;top:0;width:9px;height:9px;margin:-4px 0 0 -4px;border-radius:50%;background:#e6c27a;box-shadow:0 0 8px #e6c27a;pointer-events:none}
.pop{position:absolute;width:14px;height:14px;margin:-7px;border-radius:50%;border:2px solid rgba(255,255,255,.75);animation:pop .6s ease-out forwards;pointer-events:none}
@keyframes pop{to{transform:scale(2.8);opacity:0}}
.hint{position:absolute;left:14px;bottom:12px;background:rgba(0,0,0,.55);color:#fff;font-size:12px;padding:5px 12px;border-radius:999px;backdrop-filter:blur(4px);transition:opacity .5s;pointer-events:none}

/* sections */
section{padding:72px 0}
.eyebrow{color:var(--sea);font-weight:700;font-size:12.5px;letter-spacing:.12em;text-transform:uppercase}
h2{font-size:clamp(25px,3.2vw,34px);margin:6px 0 8px;font-weight:700}
.sub{color:var(--dim);margin:0 0 28px;font-size:15px}

/* filters */
.filters{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:26px}
.pill{padding:8px 18px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);cursor:pointer;font-family:inherit;font-size:13.5px;font-weight:500;color:var(--ink)}
.pill.on{background:var(--ink);color:#fff;border-color:var(--ink)}
select{padding:9px 14px;border-radius:999px;border:1.5px solid var(--line);background:var(--card);font-family:inherit;font-size:13.5px;color:var(--ink)}
.count{margin-left:auto;color:var(--dim);font-size:13.5px;font-weight:500}

/* cards */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(255px,1fr));gap:22px}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);overflow:hidden;cursor:pointer;transform:perspective(800px) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .12s ease-out,box-shadow .2s}
.card:hover{box-shadow:0 20px 38px rgba(9,25,40,.14)}
.art{position:relative;aspect-ratio:4/3;background:linear-gradient(180deg,#0f4763,#09283d)}
.art svg,.art img{width:100%;height:100%;object-fit:cover;display:block}
.tag{position:absolute;top:12px;padding:3px 12px;border-radius:999px;font-size:12px;font-weight:600}
.tag.code{left:12px;background:rgba(255,255,255,.94);color:var(--ink)}
.tag.st{right:12px;color:#fff}
.st.ว่าง{background:var(--ok)}.st.จอง{background:var(--warn)}.st.ขายแล้ว{background:var(--bad)}
.body{padding:16px 18px 18px}
.body h3{margin:0 0 2px;font-size:18px;font-weight:600}
.meta{color:var(--dim);font-size:13px;margin-bottom:14px}
.row{display:flex;align-items:center;justify-content:space-between;gap:8px}
.price{font-size:21px;font-weight:700;color:var(--sea)}
.ask{padding:8px 16px;border-radius:999px;background:#06c755;color:#fff;font-weight:600;font-size:13.5px}
.ask.off{background:#e4e9ec;color:#8c98a1;pointer-events:none}
.sold .art{filter:grayscale(.85) brightness(.85)}
.empty{grid-column:1/-1;text-align:center;color:var(--dim);padding:40px 0}

/* steps & policy */
.alt{background:var(--mint)}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.step{background:#fff;border-radius:var(--r);padding:22px;border:1px solid #e3dac7}
.step b{display:grid;place-items:center;width:36px;height:36px;border-radius:50%;background:var(--ink);color:#e6c27a;margin-bottom:12px;font-size:14px}
.step h3{margin:0 0 4px;font-size:16.5px;font-weight:600}
.step p{margin:0;color:var(--dim);font-size:14px}

.policy{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.pol{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:22px}
.pol h3{margin:0 0 8px;font-size:16.5px;font-weight:600}
.pol p{margin:0;color:var(--dim);font-size:14px}

.contact{background:linear-gradient(160deg,#071422,#143552);color:#fff;text-align:center;border-radius:26px;padding:50px 24px}
.contact p{color:#c9d6df;max-width:540px;margin:0 auto 24px}
.chan{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-bottom:18px}
.chbtn{padding:11px 22px;border-radius:999px;color:#fff;font-weight:600;font-size:14.5px;transition:transform .15s}
.chbtn:hover{transform:translateY(-2px)}
.info{color:#c9d6df;font-size:14px;display:grid;gap:4px}
.float{position:fixed;right:16px;bottom:16px;z-index:30;display:none}

/* reveal & modal */
.rv{opacity:0;transform:translateY(24px);transition:opacity .6s ease,transform .6s ease}.rv.in{opacity:1;transform:none}
.modal{position:fixed;inset:0;background:rgba(6,14,20,.72);backdrop-filter:blur(6px);display:none;align-items:center;justify-content:center;padding:20px;z-index:50}
.modal.open{display:flex}
.mbox{position:relative;background:var(--card);border-radius:24px;max-width:860px;width:100%;display:grid;grid-template-columns:1.1fr .9fr;overflow:hidden;animation:mpop .25s ease}
@keyframes mpop{from{opacity:0;transform:scale(.94)}}
.mart{background:linear-gradient(180deg,#0f4763,#09283d)}
.mart svg,.mart img{width:100%;height:100%;object-fit:cover;display:block;min-height:340px}
.mbody{padding:30px 28px}
.mbody h3{font-size:25px;margin:10px 0 14px;font-weight:700}
.mcode{color:var(--dim);font-weight:600;margin-left:8px}
.mbody dl{display:grid;grid-template-columns:auto 1fr;gap:6px 18px;margin:0 0 18px;font-size:14.5px}
.mbody dt{color:var(--dim)}.mbody dd{margin:0;font-weight:500}
.mprice{font-size:30px;font-weight:700;color:var(--sea);margin-bottom:16px}
.macts{display:flex;gap:10px;flex-wrap:wrap}
.macts .btn{padding:10px 18px;font-size:14px}
.btn.wa{background:#25d366;color:#fff}
.btn.off{background:#e4e9ec;color:#8c98a1;pointer-events:none}
.mx,.mn{position:absolute;z-index:3;width:42px;height:42px;border-radius:50%;border:0;background:rgba(255,255,255,.92);font-size:24px;cursor:pointer;line-height:1}
.mx{top:12px;right:12px}.mn{top:170px}.mn.l{left:12px}.mn.r{left:calc(55% - 54px)}

@media(max-width:700px){
  .mbox{grid-template-columns:1fr;max-height:92vh;overflow:auto}
  .mart svg,.mart img{min-height:220px;max-height:260px}
  .mn{top:110px}.mn.r{left:auto;right:12px}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}}
footer{padding:30px 0 40px;color:var(--dim);font-size:13.5px;text-align:center}
@media(max-width:880px){
  .hero .wrap{grid-template-columns:1fr;padding-top:44px}
  .hero-art{max-width:420px;margin:auto}
  .steps,.policy{grid-template-columns:1fr 1fr}
  nav ul{display:none}
  .float{display:inline-flex}
}
@media(max-width:540px){
  .steps,.policy{grid-template-columns:1fr}
  section{padding:52px 0}
}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <a class="logo" href="#top"><i></i><span id="shopName">Betta Studio</span></a>
    <ul>
      <li><a href="#fish" data-i18n="navFish">ปลาทั้งหมด</a></li>
      <li><a href="#order" data-i18n="navOrder">วิธีสั่งซื้อ</a></li>
      <li><a href="#policy" data-i18n="navPolicy">นโยบายร้าน</a></li>
      <li><a href="#contact" data-i18n="navContact">ติดต่อ</a></li>
    </ul>
    <div class="nav-right">
      <div class="lang-switch" role="group" aria-label="Language switcher">
        <button type="button" class="lang-btn on" id="btnTH" onclick="setLang('th')">TH</button>
        <button type="button" class="lang-btn" id="btnEN" onclick="setLang('en')">EN</button>
      </div>
      <a class="btn line" id="navLine" href="#" target="_blank" rel="noopener" data-i18n="lineCta">ทัก LINE</a>
    </div>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap">
    <div>
      <span class="chip" data-i18n="heroChip">CURATED ORNAMENTAL BETTA • DOMESTIC &amp; EXPORT</span>
      <h1 id="heroH1">คัดสรรปลากัดคุณภาพ<br><em>ตรวจสอบก่อนตัดสินใจ</em></h1>
      <div class="en-lead" id="heroSubLead">Individually Selected Betta Fish • Real Photos &amp; Videos</div>
      <p id="heroDesc">
        คัดเลือกปลาทีละตัวพร้อมรูปและคลิปชัดเจน สอบถามรายละเอียดและเช็กการจัดส่งได้โดยตรง
        <span class="sub-en" id="heroDescSub">Each fish is individually selected with clear photos and videos. Domestic and international shipping inquiries welcome.</span>
      </p>
      <div class="cta">
        <a class="btn line" href="#fish" data-i18n="browseCta">เลือกดูปลา · Browse Fish</a>
        <a class="btn ghost" href="#contact" data-i18n="contactCta">ติดต่อ · Contact</a>
      </div>
      <ul class="trust">
        <li><span id="tr1">ตรวจสอบรูปและคลิปก่อนสั่งซื้อ</span> <span>Photo &amp; video before purchase</span></li>
        <li><span id="tr2">คัดเกรดและดูแลทีละตัว</span> <span>Individually selected &amp; conditioned</span></li>
        <li><span id="tr3">ติดต่อผ่าน LINE / WhatsApp โดยตรง</span> <span>Direct inquiry via LINE &amp; WhatsApp</span></li>
      </ul>
    </div>
    <div class="hero-art" id="heroArt"></div>
  </div>
  <svg class="wave" viewBox="0 0 1440 60" preserveAspectRatio="none"><path d="M0 30 C240 70 480 0 720 30 C960 60 1200 10 1440 35 L1440 60 L0 60Z" fill="#f7f5f0"/></svg>
</header>

<main>
  <section id="fish">
    <div class="wrap">
      <div class="eyebrow">COLLECTION</div>
      <h2 data-i18n="fishTitle">รายการปลากัดทั้งหมด</h2>
      <p class="sub" data-i18n="fishSub">ปลาแต่ละตัวมีรหัสเฉพาะตัวเดียว เมื่อมีการจองหรือจำหน่ายแล้วสถานะจะอัปเดตทันที</p>
      <div class="filters" id="filters"></div>
      <div class="grid" id="grid"></div>
    </div>
  </section>

  <section class="alt" id="order">
    <div class="wrap">
      <div class="eyebrow">ORDERING PROCESS</div>
      <h2 data-i18n="orderTitle">ขั้นตอนการสั่งซื้อ</h2>
      <p class="sub" data-i18n="orderSub">ขั้นตอนการสั่งซื้อและยืนยันตัวปลากับทางร้าน</p>
      <div class="steps" id="stepsGrid"></div>
    </div>
  </section>

  <section id="policy">
    <div class="wrap">
      <div class="eyebrow">STORE POLICY</div>
      <h2 data-i18n="policyTitle">นโยบายการจอง การจัดส่ง และการเคลม</h2>
      <p class="sub" data-i18n="policySub">กรุณาปรับรายละเอียดในวงเล็บ [...] ให้ตรงกับเงื่อนไขจริงของทางร้านก่อนเผยแพร่</p>
      <div class="policy" id="policyGrid"></div>
    </div>
  </section>

  <section style="padding-top:0" id="contact">
    <div class="wrap">
      <div class="contact">
        <h2 style="margin-top:0" data-i18n="contactTitle">ติดต่อสอบถามและสั่งซื้อ</h2>
        <p data-i18n="contactSub">สอบถามราคา ขอดูคลิปเพิ่มเติม หรือแจ้งประเทศและพื้นที่ปลายทางเพื่อตรวจสอบการจัดส่ง</p>
        <div class="chan" id="chan"></div>
        <div class="info" id="info"></div>
      </div>
    </div>
  </section>
</main>

<a class="btn line float" id="floatLine" href="#" target="_blank" rel="noopener" data-i18n="lineCta">ทัก LINE</a>
<footer>
  <div class="wrap">© <span id="yr"></span> <span id="shopName2">Betta Studio</span> • <span id="footerNote">ข้อมูลปลาและราคาในหน้านี้เป็นตัวอย่าง กรุณาแก้ไขก่อนใช้งานจริง</span></div>
</footer>

<script>
/* ===== แก้ข้อมูลร้านและรายการปลาตรงนี้ ===== */
const SHOP = {
  name: "Betta Studio",
  line: "@yourshop",                              // LINE OA ID (ขึ้นต้นด้วย @)
  phone: "0800000000",                            // เบอร์โทร (เว้นว่าง "" ถ้าไม่ใช้)
  facebook: "https://facebook.com/yourpage",      // ลิงก์เพจ Facebook
  instagram: "https://instagram.com/yourshop",    // ลิงก์ Instagram
  whatsapp: "66800000000",                        // WhatsApp รหัสประเทศ+เบอร์ ไม่ใส่ + หรือ 0 นำหน้า
  tiktok: "",                                     // ลิงก์ TikTok
  hoursTh: "ตอบแชททุกวัน 09:00 - 20:00",
  hoursEn: "Daily Support: 09:00 - 20:00 (ICT / GMT+7)",
  addressTh: "",                                  // ที่อยู่หรือพื้นที่ (ถ้ามี)
  addressEn: ""
};

const FISH = [
  // status: "ว่าง" | "จอง" | "ขายแล้ว"   img: ใส่ path รูปจริงได้ เช่น "img/B-001.jpg"
  { id:"B-001", name:"น้ำเงินหมึก", nameEn:"Deep Indigo", tail:"ฮาล์ฟมูน", tailEn:"Halfmoon", color:"น้ำเงิน", colorEn:"Blue", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:450, status:"ว่าง", c1:"#1e40af", c2:"#60a5fa", img:"" },
  { id:"B-002", name:"แดงสด", nameEn:"Crimson Red", tail:"คราวน์เทล", tailEn:"Crowntail", color:"แดง", colorEn:"Red", sex:"ผู้", sexEn:"Male", size:"2.4 นิ้ว", sizeEn:"2.4 in", price:380, status:"ว่าง", c1:"#b91c1c", c2:"#f87171", img:"" },
  { id:"B-003", name:"ลายหินอ่อน", nameEn:"Red Marble", tail:"ดับเบิลเทล", tailEn:"Doubletail", color:"ลายหินอ่อน", colorEn:"Marble", sex:"ผู้", sexEn:"Male", size:"2.6 นิ้ว", sizeEn:"2.6 in", price:650, status:"จอง", c1:"#f1f5f9", c2:"#ef4444", img:"" },
  { id:"B-004", name:"ม่วงนิล", nameEn:"Royal Violet", tail:"ฮาล์ฟมูน", tailEn:"Halfmoon", color:"ม่วง", colorEn:"Purple", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:520, status:"ว่าง", c1:"#6d28d9", c2:"#c084fc", img:"" },
  { id:"B-005", name:"ทองเหลือง", nameEn:"Golden Mustard", tail:"พลาคัด", tailEn:"Plakat", color:"เหลือง", colorEn:"Yellow", sex:"เมีย", sexEn:"Female", size:"2.2 นิ้ว", sizeEn:"2.2 in", price:250, status:"ว่าง", c1:"#ca8a04", c2:"#fde047", img:"" },
  { id:"B-006", name:"ฟ้าเมทัลลิก", nameEn:"Metallic Sky", tail:"พลาคัด", tailEn:"Plakat", color:"ฟ้า", colorEn:"Sky Blue", sex:"ผู้", sexEn:"Male", size:"2.3 นิ้ว", sizeEn:"2.3 in", price:300, status:"ว่าง", c1:"#0e7490", c2:"#67e8f9", img:"" },
  { id:"B-007", name:"ส้มไฟ", nameEn:"Flame Orange", tail:"คราวน์เทล", tailEn:"Crowntail", color:"ส้ม", colorEn:"Orange", sex:"ผู้", sexEn:"Male", size:"2.4 นิ้ว", sizeEn:"2.4 in", price:420, status:"ขายแล้ว", c1:"#c2410c", c2:"#fdba74", img:"" },
  { id:"B-008", name:"ขาวหิมะ", nameEn:"Snow White", tail:"ดับเบิลเทล", tailEn:"Doubletail", color:"ขาว", colorEn:"White", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:700, status:"ว่าง", c1:"#e2e8f0", c2:"#bae6fd", img:"" }
];
/* ========================================== */

const I18N = {
  th: {
    navFish: "ปลาทั้งหมด",
    navOrder: "วิธีสั่งซื้อ",
    navPolicy: "นโยบายร้าน",
    navContact: "ติดต่อ",
    lineCta: "ทัก LINE",
    heroChip: "CURATED ORNAMENTAL BETTA • DOMESTIC & EXPORT",
    heroH1: "คัดสรรปลากัดคุณภาพ<br><em>ตรวจสอบก่อนตัดสินใจ</em>",
    heroSubLead: "Individually Selected Betta Fish • Real Photos & Videos",
    heroDesc: "คัดเลือกปลาทีละตัวพร้อมรูปและคลิปชัดเจน สอบถามรายละเอียดและเช็กการจัดส่งได้โดยตรง",
    heroDescSub: "Each fish is individually selected with clear photos and videos. Domestic and international shipping inquiries welcome.",
    browseCta: "เลือกดูปลา",
    contactCta: "ติดต่อสอบถาม",
    tr1: "ตรวจสอบรูปและคลิปก่อนสั่งซื้อ",
    tr2: "คัดเกรดและดูแลทีละตัว",
    tr3: "ติดต่อผ่าน LINE / WhatsApp โดยตรง",
    hint: "แตะเพื่อให้อาหารปลา",
    fishTitle: "รายการปลากัดทั้งหมด",
    fishSub: "ปลาแต่ละตัวมีรหัสเฉพาะตัวเดียว เมื่อมีการจองหรือจำหน่ายแล้วสถานะจะอัปเดตทันที",
    allLabel: "ทั้งหมด",
    allColor: "ทุกสี",
    allStatus: "ทุกสถานะ",
    unitCount: "ตัว",
    empty: "ไม่พบรายการปลาตามตัวกรองที่เลือก ลองเปลี่ยนตัวกรองหรือทัก LINE สอบถามเพิ่มเติม",
    askBtn: "สอบถาม",
    queueBtn: "ถามคิว",
    soldBtn: "ขายแล้ว",
    orderTitle: "ขั้นตอนการสั่งซื้อ",
    orderSub: "ขั้นตอนการสั่งซื้อและยืนยันตัวปลากับทางร้าน",
    steps: [
      { n:"1", t:"เลือกรหัสปลา", d:"เลือกตัวที่ต้องการและจดรหัสปลา เช่น B-001" },
      { n:"2", t:"ส่งข้อความสอบถาม", d:"กดปุ่มสอบถามใต้ตัวปลา ข้อความรหัสจะถูกเตรียมไว้ให้อัตโนมัติ" },
      { n:"3", t:"ยืนยันยอดและชำระเงิน", d:"ตรวจสอบยอดรวมและค่าจัดส่ง แล้วชำระเงินเพื่อล็อกตัวปลา" },
      { n:"4", t:"แพ็กและแจ้งเลขติดตาม", d:"แพ็กอย่างเหมาะสมตามรอบจัดส่ง พร้อมแจ้งเลขพัสดุให้ติดตาม" }
    ],
    policyTitle: "นโยบายการจอง การจัดส่ง และการเคลม",
    policySub: "กรุณาปรับรายละเอียดในวงเล็บ [...] ให้ตรงกับเงื่อนไขจริงของทางร้านก่อนเผยแพร่",
    policies: [
      { t:"การจองสินค้า", d:"สำรองสิทธิ์ได้ [X] ชั่วโมง หากไม่ชำระเงินตามกำหนด สถานะจะกลับเป็นว่าง" },
      { t:"การจัดส่ง", d:"ในประเทศจัดส่งผ่าน [ชื่อขนส่ง] • ต่างประเทศจัดส่งตามรอบและเงื่อนไข [Transhipper / ปลายทาง]" },
      { t:"การรับประกันและการเคลม", d:"หากเกิดความเสียหายระหว่างขนส่ง กรุณาแจ้งภายใน [X] ชั่วโมงพร้อมคลิปวิดีโอต่อเนื่องขณะเปิดกล่อง" }
    ],
    contactTitle: "ติดต่อสอบถามและสั่งซื้อ",
    contactSub: "สอบถามราคา ขอดูคลิปเพิ่มเติม หรือแจ้งประเทศและพื้นที่ปลายทางเพื่อตรวจสอบการจัดส่ง",
    hoursPrefix: "เวลาทำการ: ",
    addrPrefix: "ที่ตั้ง / พื้นที่: ",
    footerNote: "ข้อมูลปลาและราคาในหน้านี้เป็นตัวอย่าง กรุณาแก้ไขก่อนใช้งานจริง",
    statusMap: { "ว่าง":"ว่าง", "จอง":"จองแล้ว", "ขายแล้ว":"ขายแล้ว" },
    dtTail: "สายพันธุ์หาง", dtColor: "สี", dtSex: "เพศ", dtSize: "ขนาด",
    lineMsg: f => `สวัสดีครับ สนใจสอบถามปลากัดรหัส ${f.id} (${f.name}) ราคา ฿${f.price.toLocaleString("th-TH")} ครับ`
  },
  en: {
    navFish: "Collection",
    navOrder: "How to Order",
    navPolicy: "Policies",
    navContact: "Contact",
    lineCta: "Chat on LINE",
    heroChip: "CURATED ORNAMENTAL BETTA • DOMESTIC & EXPORT",
    heroH1: "Curated Betta Fish<br><em>Verified Before Inquiry</em>",
    heroSubLead: "คัดสรรปลากัดคุณภาพ • ตรวจสอบรูปและคลิปก่อนตัดสินใจ",
    heroDesc: "Every fish is individually selected with clear photos and videos prior to purchase.",
    heroDescSub: "Direct inquiries welcome for both domestic delivery and international export orders.",
    browseCta: "Browse Collection",
    contactCta: "Contact Us",
    tr1: "Photo & video verification before purchase",
    tr2: "Individually selected & conditioned",
    tr3: "Direct support via LINE & WhatsApp",
    hint: "Tap to feed",
    fishTitle: "Available Collection",
    fishSub: "Each betta is a one-of-a-kind specimen. Status is updated once reserved or sold.",
    allLabel: "All",
    allColor: "All Colors",
    allStatus: "All Statuses",
    unitCount: "fish",
    empty: "No fish match the selected filter. Reset filters or message us with your preferred traits.",
    askBtn: "Inquire",
    queueBtn: "Waitlist",
    soldBtn: "Sold",
    orderTitle: "Ordering Process",
    orderSub: "Simple steps to confirm availability, shipping, and payment",
    steps: [
      { n:"1", t:"Select Betta Code", d:"Browse the collection and note the fish ID, e.g. B-001." },
      { n:"2", t:"Send Inquiry", d:"Click Inquire on the listing to open chat with the fish ID pre-filled." },
      { n:"3", t:"Confirm & Pay", d:"Confirm shipping destination and total amount to lock your reservation." },
      { n:"4", t:"Packing & Dispatch", d:"Packed securely for transit with tracking details provided upon dispatch." }
    ],
    policyTitle: "Reservation, Shipping & DOA Policy",
    policySub: "Update bracketed details [...] to match your farm's official terms before publishing.",
    policies: [
      { t:"Reservation", d:"Reservations are held for [X] hours. Unpaid items return to available status." },
      { t:"Shipping", d:"Domestic courier: [Courier Name] • International export via [Transhipper / Destination schedule]." },
      { t:"DOA & Claims", d:"For transit issues, report within [X] hours with an unedited unboxing video showing the sealed bag." }
    ],
    contactTitle: "Contact & Direct Inquiry",
    contactSub: "Request additional photos/videos or share your destination country/province for shipping details.",
    hoursPrefix: "Hours: ",
    addrPrefix: "Location: ",
    footerNote: "Sample fish listings and prices shown for demonstration. Please update before live use.",
    statusMap: { "ว่าง":"Available", "จอง":"Reserved", "ขายแล้ว":"Sold" },
    dtTail: "Tail Type", dtColor: "Color", dtSex: "Sex", dtSize: "Size",
    lineMsg: f => `Hello, I would like to inquire about Betta ID ${f.id} (${f.nameEn || f.name}) - THB ${f.price.toLocaleString("en-US")}.`
  }
};

let LANG = "th";
const $ = s => document.querySelector(s);
const T = () => I18N[LANG];
const lineUrl = t => "https://line.me/R/oaMessage/" + encodeURIComponent(SHOP.line) + "/?" + encodeURIComponent(t || (LANG === "en" ? "Hello, I would like to inquire about your betta fish." : "สวัสดีครับ สอบถามข้อมูลปลากัดครับ"));

const TAILS = {
  "ฮาล์ฟมูน":   "M112 75 C150 8,196 22,198 75 C196 128,150 142,112 75Z",
  "คราวน์เทล":  "M112 75 L192 18 L172 48 L198 40 L174 68 L200 75 L174 82 L198 110 L172 102 L192 132Z",
  "ดับเบิลเทล": "M112 75 C140 18,185 6,192 44 C172 56,150 66,112 75 C150 84,172 94,192 106 C185 144,140 132,112 75Z",
  "พลาคัด":     "M112 75 C135 48,166 54,170 75 C166 96,135 102,112 75Z"
};

function fishTitle(f){ return LANG === "en" ? (f.nameEn || f.name) : f.name; }
function fishTail(f){ return LANG === "en" ? (f.tailEn || f.tail) : f.tail; }
function fishColor(f){ return LANG === "en" ? (f.colorEn || f.color) : f.color; }
function fishSex(f){ return LANG === "en" ? (f.sexEn || f.sex) : f.sex; }
function fishSize(f){ return LANG === "en" ? (f.sizeEn || f.size) : f.size; }
function statusText(st){ return T().statusMap[st] || st; }

function fishSVG(f, big){
  const g = "g" + f.id.replace(/\W/g,"") + (big ? "h" : "");
  return `<svg viewBox="0 0 220 150" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="${fishTitle(f)}">
  <defs><linearGradient id="${g}" x1="0" x2="1"><stop offset="0" stop-color="${f.c1}"/><stop offset="1" stop-color="${f.c2}"/></linearGradient>
  <radialGradient id="${g}w" cx=".5" cy="0" r="1"><stop offset="0" stop-color="#1b7da0" stop-opacity=".55"/><stop offset="1" stop-color="#0a2f45" stop-opacity="0"/></radialGradient></defs>
  ${big ? "" : `<rect width="220" height="150" fill="url(#${g}w)"/>
  <g opacity=".5" fill="#fff"><circle cx="30" cy="30" r="3"/><circle cx="42" cy="52" r="2"/><circle cx="190" cy="120" r="3"/></g>`}
  <path class="tl" d="${TAILS[f.tail] || TAILS["ฮาล์ฟมูน"]}" fill="url(#${g})" opacity=".92"/>
  <path d="M68 58 C72 26,102 28,108 60Z" fill="${f.c2}" opacity=".9"/>
  <path d="M72 92 C58 128,96 130,102 94Z" fill="${f.c2}" opacity=".85"/>
  <ellipse cx="82" cy="75" rx="40" ry="21" fill="url(#${g})"/>
  <path d="M44 74 Q60 64 74 70" stroke="#fff" stroke-opacity=".35" fill="none" stroke-width="2" stroke-linecap="round"/>
  <circle cx="58" cy="70" r="5" fill="#fff"/><circle cx="57" cy="70" r="2.6" fill="#0b2a3c"/></svg>`;
}

function heroScene(){
  const P = (f, x, y, w, flip, d) => {
    const h = w * 150 / 220, svg = fishSVG(f, true).replace("<svg ", `<svg width="${w}" height="${h}" style="overflow:visible" `);
    return `<g class="bob" style="animation-delay:${d}s"><g transform="translate(${flip ? x + w : x} ${y}) ${flip ? "scale(-1 1)" : ""}">${svg}</g></g>`;
  };
  const rays = [[70,.08],[200,.05],[340,.09],[470,.05]].map(([x,o]) => `<polygon points="${x},0 ${x+55},0 ${x+170},440 ${x-70},440" fill="#fff" opacity="${o}"/>`).join("");
  const bub = [[60,400,6,0],[130,420,4,2],[520,410,7,3],[560,430,4,5],[300,425,5,1]].map(([x,y,r,d]) => `<circle class="bub2" cx="${x}" cy="${y}" r="${r}" fill="none" stroke="#fff" stroke-opacity=".5" stroke-width="1.5" style="animation-delay:${d}s"/>`).join("");
  return `<svg viewBox="0 0 600 440" role="img" aria-label="Betta tank">
  <defs><linearGradient id="hw" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#1d5f7c"/><stop offset=".6" stop-color="#0b2a3c"/><stop offset="1" stop-color="#06121a"/></linearGradient></defs>
  <rect width="600" height="440" fill="url(#hw)"/>${rays}
  <path d="M40 440 C28 380,56 345,42 300 C78 350,74 400,92 440Z" fill="#0f4a3c" opacity=".9"/>
  <path d="M70 440 C70 395,100 370,96 330 C124 375,112 410,120 440Z" fill="#14604b" opacity=".85"/>
  <path d="M520 440 C512 390,540 360,530 320 C562 365,556 405,570 440Z" fill="#0f4a3c" opacity=".9"/>
  <path d="M0 412 C150 392,300 428,450 406 C520 396,570 412,600 406 L600 440 L0 440Z" fill="#2a2a22"/>
  ${P({id:"H2",tail:"คราวน์เทล",c1:"#1e40af",c2:"#7dd3fc",name:"Crowntail"},14,250,190,true,1.5)}
  ${bub}</svg>`;
}

function initTank(){
  const box = $("#heroArt");
  box.innerHTML = `<div class="tank" id="tank">${heroScene()}<div class="hint" id="hint">${T().hint}</div></div>`;
  const tank = $("#tank"), still = matchMedia("(prefers-reduced-motion: reduce)").matches;
  const FS = [
    {id:"H1",name:"Crimson",tail:"ฮาล์ฟมูน",c1:"#b3121f",c2:"#f4c06b",k:.32,cur:1},
    {id:"H2",name:"Indigo",tail:"คราวน์เทล",c1:"#1e40af",c2:"#7dd3fc",k:.22,cur:1},
    {id:"H3",name:"Violet",tail:"ดับเบิลเทล",c1:"#6d28d9",c2:"#f0abfc",k:.19,cur:0},
    {id:"H4",name:"Gold",tail:"พลาคัด",c1:"#ca8a04",c2:"#fde047",k:.15,cur:1}
  ];
  let W = 0, H = 0, run = false, last = 0, ptr = null;
  const pellets = [];
  const fish = FS.map(f => {
    const el = document.createElement("div"); el.className = "fz"; el.innerHTML = `<div class="fi">${fishSVG(f, true)}</div>`; tank.appendChild(el);
    return { f, el, fi: el.firstChild, x: 0, y: 0, vx: 0, vy: 0, tx: 0, ty: 0, w: 0, h: 0, sp: 0, dir: 1 };
  });
  const pick = o => { o.tx = Math.random() * (W - o.w); o.ty = H * .08 + Math.random() * (H * .62 - o.h); };
  function size(){
    const r = tank.getBoundingClientRect(); W = r.width; H = r.height;
    fish.forEach((o, i) => {
      o.w = W * o.f.k; o.h = o.w * 150 / 220; o.el.style.width = o.w + "px"; o.el.style.height = o.h + "px";
      o.ox = Math.cos(i * 2.1) * W * (.13 + .03 * i); o.oy = Math.sin(i * 2.1) * H * (.15 + .03 * i);
      if (!o.sp) { o.x = W * (.1 + .2 * i); o.y = H * (.12 + .15 * i); o.sp = W * (.09 + .025 * i); pick(o); }
    });
  }
  const pop = (x, y) => { const e = document.createElement("i"); e.className = "pop"; e.style.left = x + "px"; e.style.top = y + "px"; tank.appendChild(e); setTimeout(() => e.remove(), 650); };
  function tick(t){
    if (!run) return; const dt = Math.min(.05, (t - last) / 1000 || 0); last = t;
    pellets.forEach(p => p.y += 38 * dt);
    fish.forEach(o => {
      let tx = o.tx, ty = o.ty, food = null, best = 1e9;
      pellets.forEach(p => { const d = Math.hypot(p.x - o.x - o.w / 2, p.y - o.y - o.h / 2); if (d < best) { best = d; food = p; } });
      if (food) { tx = food.x - o.w / 2; ty = food.y - o.h / 2; if (best < o.w * .38) { food.dead = 1; pop(food.x, food.y); } }
      else if (ptr && o.f.cur) { tx = ptr.x + o.ox - o.w / 2; ty = ptr.y + o.oy - o.h / 2; }
      else if (Math.hypot(tx - o.x, ty - o.y) < 30) pick(o);
      const dx = tx - o.x, dy = ty - o.y, d = Math.hypot(dx, dy) || 1, s = (food ? 2.4 : 1) * o.sp * (d < 50 ? d / 50 : 1);
      o.vx += (dx / d * s - o.vx) * .06; o.vy += (dy / d * s - o.vy) * .06;
      o.x = Math.max(0, Math.min(W - o.w, o.x + o.vx * dt)); o.y = Math.max(0, Math.min(H * .8 - o.h, o.y + o.vy * dt));
      if (o.vx > 3) o.dir = -1; else if (o.vx < -3) o.dir = 1;
      const tilt = Math.atan2(o.vy, Math.abs(o.vx) + 1) * 57.3 * .5;
      o.el.style.transform = `translate(${o.x}px,${o.y}px)`; o.fi.style.transform = `scaleX(${o.dir}) rotate(${-tilt}deg)`;
    });
    for (let i = pellets.length - 1; i >= 0; i--) {
      const p = pellets[i]; p.el.style.transform = `translate(${p.x}px,${p.y}px)`;
      if (p.dead || p.y > H * .92) { p.el.remove(); pellets.splice(i, 1); }
    }
    requestAnimationFrame(tick);
  }
  const rel = e => { const r = tank.getBoundingClientRect(); return { x: e.clientX - r.left, y: e.clientY - r.top }; };
  tank.addEventListener("pointermove", e => { if (e.pointerType !== "touch") ptr = rel(e); });
  tank.addEventListener("pointerleave", () => ptr = null);
  tank.addEventListener("pointerdown", e => {
    if (pellets.length > 14) return;
    const q = rel(e), el = document.createElement("i"); el.className = "pel"; tank.appendChild(el);
    pellets.push({ x: q.x, y: q.y, el });
    const h = $("#hint"); if (h) h.style.opacity = 0;
    if (!run && !still) { run = true; last = performance.now(); requestAnimationFrame(tick); }
  });
  size(); addEventListener("resize", size);
  if (still) { run = true; tick(0); run = false; return; }
  new IntersectionObserver(es => {
    const v = es[0].isIntersecting;
    if (v && !run) { run = true; last = performance.now(); requestAnimationFrame(tick); }
    else if (!v) run = false;
  }).observe(tank);
}

let LIST = [], cur = 0;
function reveal(){
  const io = window._io || (window._io = new IntersectionObserver(es => es.forEach(e => {
    if (!e.isIntersecting) return;
    const el = e.target; io.unobserve(el);
    setTimeout(() => { el.classList.add("in"); setTimeout(() => el.classList.remove("rv", "in"), 900); }, el._d || 0);
  }), { threshold: .12 }));
  document.querySelectorAll(".card:not(.seen),.step:not(.seen),.pol:not(.seen),.contact:not(.seen),.sub:not(.seen),h2:not(.seen)").forEach((el, i) => {
    el.classList.add("seen", "rv"); el._d = (i % 4) * 70; io.observe(el);
  });
}

function openFish(i){
  cur = i;
  const f = LIST[i];
  const digits = (SHOP.whatsapp || "").replace(/\D/g, "");
  const msg = T().lineMsg(f);
  const title = fishTitle(f);
  let m = $("#modal");
  if (!m) {
    m = document.createElement("div"); m.id = "modal"; m.className = "modal"; document.body.appendChild(m);
    m.addEventListener("click", e => {
      const n = e.target.closest("[data-n]");
      if (e.target === m || e.target.closest("[data-x]")) closeFish();
      else if (n) openFish((cur + +n.dataset.n + LIST.length) % LIST.length);
    });
  }
  m.innerHTML = `<div class="mbox" role="dialog" aria-label="${title}">
    <button class="mx" data-x aria-label="Close">×</button>
    <button class="mn l" data-n="-1" aria-label="Previous">‹</button>
    <button class="mn r" data-n="1" aria-label="Next">›</button>
    <div class="mart">${f.img ? `<img src="${f.img}" alt="${title}">` : fishSVG(f)}</div>
    <div class="mbody">
      <span class="tag st ${f.status}" style="position:static">${statusText(f.status)}</span>
      <span class="mcode">${f.id}</span>
      <h3>${title}</h3>
      <dl>
        <dt>${T().dtTail}</dt><dd>${fishTail(f)}</dd>
        <dt>${T().dtColor}</dt><dd>${fishColor(f)}</dd>
        <dt>${T().dtSex}</dt><dd>${fishSex(f)}</dd>
        <dt>${T().dtSize}</dt><dd>${fishSize(f)}</dd>
      </dl>
      <div class="mprice">฿${f.price.toLocaleString("th-TH")}</div>
      <div class="macts">${f.status === "ขายแล้ว"
        ? `<span class="btn off">${T().soldBtn}</span>`
        : `<a class="btn line" target="_blank" rel="noopener" href="${lineUrl(msg)}">${T().lineCta}</a>` + (digits ? `<a class="btn wa" target="_blank" rel="noopener" href="https://wa.me/${digits}?text=${encodeURIComponent(msg)}">WhatsApp</a>` : "")}</div>
    </div>
  </div>`;
  m.classList.add("open");
  document.body.style.overflow = "hidden";
}
function closeFish(){ const m = $("#modal"); if (m) { m.classList.remove("open"); document.body.style.overflow = ""; } }

document.addEventListener("keydown", e => {
  const m = $("#modal"); if (!m || !m.classList.contains("open")) return;
  if (e.key === "Escape") closeFish();
  if (e.key === "ArrowRight") openFish((cur + 1) % LIST.length);
  if (e.key === "ArrowLeft") openFish((cur - 1 + LIST.length) % LIST.length);
});

$("#grid").addEventListener("click", e => { if (e.target.closest("a")) return; const c = e.target.closest(".card"); if (c) openFish(+c.dataset.i); });
$("#grid").addEventListener("pointermove", e => {
  const c = e.target.closest(".card"); if (!c || e.pointerType === "touch") return;
  const r = c.getBoundingClientRect();
  c.style.setProperty("--ry", ((e.clientX - r.left) / r.width - .5) * 10 + "deg");
  c.style.setProperty("--rx", -((e.clientY - r.top) / r.height - .5) * 10 + "deg");
});
$("#grid").addEventListener("pointerout", e => {
  const c = e.target.closest(".card");
  if (c && !c.contains(e.relatedTarget)) { c.style.setProperty("--rx", "0deg"); c.style.setProperty("--ry", "0deg"); }
});

let tail = "ทั้งหมด", color = "ทั้งหมด", status = "ทั้งหมด";

function renderFilters(){
  const rawTails = [...new Set(FISH.map(f => f.tail))];
  const rawColors = [...new Set(FISH.map(f => f.color))];
  const tailLabel = t => {
    if (t === "ทั้งหมด") return T().allLabel;
    const sample = FISH.find(f => f.tail === t);
    return sample ? fishTail(sample) : t;
  };
  const colorLabel = c => {
    if (c === "ทั้งหมด") return T().allColor;
    const sample = FISH.find(f => f.color === c);
    return sample ? fishColor(sample) : c;
  };
  $("#filters").innerHTML =
    ["ทั้งหมด", ...rawTails].map(t => `<button class="pill ${t===tail?"on":""}" data-t="${t}">${tailLabel(t)}</button>`).join("") +
    `<select id="selColor" aria-label="Color filter">${["ทั้งหมด", ...rawColors].map(c => `<option value="${c}" ${c===color?"selected":""}>${colorLabel(c)}</option>`).join("")}</select>` +
    `<select id="selStatus" aria-label="Status filter">${["ทั้งหมด","ว่าง","จอง","ขายแล้ว"].map(s => `<option value="${s}" ${s===status?"selected":""}>${s==="ทั้งหมด"?T().allStatus:statusText(s)}</option>`).join("")}</select>` +
    `<span class="count" id="count"></span>`;
  document.querySelectorAll(".pill").forEach(b => b.onclick = () => { tail = b.dataset.t; render(); });
  $("#selColor").onchange = e => { color = e.target.value; render(); };
  $("#selStatus").onchange = e => { status = e.target.value; render(); };
}

function renderStepsAndPolicy(){
  $("#stepsGrid").innerHTML = T().steps.map(s => `<div class="step"><b>${s.n}</b><h3>${s.t}</h3><p>${s.d}</p></div>`).join("");
  $("#policyGrid").innerHTML = T().policies.map(p => `<div class="pol"><h3>${p.t}</h3><p>${p.d}</p></div>`).join("");
}

function renderContacts(){
  const C = [
    ["#06c755", lineUrl(), "LINE " + SHOP.line],
    ["#0e1b26", SHOP.phone && "tel:" + SHOP.phone.replace(/\D/g,""), (LANG === "en" ? "Tel " : "โทร ") + SHOP.phone],
    ["#25d366", SHOP.whatsapp && "https://wa.me/" + SHOP.whatsapp.replace(/\D/g,""), "WhatsApp"],
    ["#1877f2", SHOP.facebook, "Facebook"],
    ["#c13584", SHOP.instagram, "Instagram"],
    ["#111", SHOP.tiktok, "TikTok"]
  ];
  $("#chan").innerHTML = C.filter(c => c[1]).map(c => `<a class="chbtn" style="background:${c[0]}" href="${c[1]}" target="_blank" rel="noopener">${c[2]}</a>`).join("");
  const hours = LANG === "en" ? SHOP.hoursEn : SHOP.hoursTh;
  const addr = LANG === "en" ? SHOP.addressEn : SHOP.addressTh;
  $("#info").innerHTML = [hours && T().hoursPrefix + hours, addr && T().addrPrefix + addr].filter(Boolean).map(t => `<div>${t}</div>`).join("");
}

function applyStaticLang(){
  document.documentElement.lang = LANG;
  $("#btnTH").classList.toggle("on", LANG === "th");
  $("#btnEN").classList.toggle("on", LANG === "en");
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const k = el.dataset.i18n;
    if (T()[k]) el.textContent = T()[k];
  });
  $("#heroH1").innerHTML = T().heroH1;
  $("#heroSubLead").textContent = T().heroSubLead;
  $("#heroDesc").innerHTML = `${T().heroDesc}<span class="sub-en">${T().heroDescSub}</span>`;
  $("#tr1").textContent = T().tr1;
  $("#tr2").textContent = T().tr2;
  $("#tr3").textContent = T().tr3;
  $("#footerNote").textContent = T().footerNote;
  const hint = $("#hint");
  if (hint) hint.textContent = T().hint;
  $("#navLine").href = $("#floatLine").href = lineUrl();
  renderStepsAndPolicy();
  renderContacts();
}

function render(){
  renderFilters();
  setTimeout(reveal, 0);
  const order = { "ว่าง":0, "จอง":1, "ขายแล้ว":2 };
  const list = FISH.filter(f => (tail==="ทั้งหมด"||f.tail===tail) && (color==="ทั้งหมด"||f.color===color) && (status==="ทั้งหมด"||f.status===status))
    .sort((a,b) => order[a.status] - order[b.status]);
  $("#count").textContent = `${list.length} ${T().unitCount}`;
  LIST = list;
  $("#grid").innerHTML = list.length ? list.map((f, i) => {
    const title = fishTitle(f);
    const meta = `${fishTail(f)} • ${fishColor(f)} • ${fishSex(f)} • ${fishSize(f)}`;
    const ctaLabel = f.status === "จอง" ? T().queueBtn : T().askBtn;
    return `
      <article class="card ${f.status==="ขายแล้ว"?"sold":""}" data-i="${i}">
        <div class="art">${f.img ? `<img src="${f.img}" alt="${title}" loading="lazy">` : fishSVG(f)}
          <span class="tag code">${f.id}</span><span class="tag st ${f.status}">${statusText(f.status)}</span></div>
        <div class="body">
          <h3>${title}</h3>
          <div class="meta">${meta}</div>
          <div class="row">
            <div class="price">฿${f.price.toLocaleString("th-TH")}</div>
            ${f.status==="ขายแล้ว"
              ? `<span class="ask off">${T().soldBtn}</span>`
              : `<a class="ask" target="_blank" rel="noopener" href="${lineUrl(T().lineMsg(f))}">${ctaLabel}</a>`}
          </div>
        </div>
      </article>`;
  }).join("") : `<div class="empty">${T().empty}</div>`;
}

function setLang(l){
  LANG = l;
  applyStaticLang();
  render();
}

$("#shopName").textContent = $("#shopName2").textContent = SHOP.name;
$("#yr").textContent = new Date().getFullYear();
initTank();
applyStaticLang();
render();
</script>
</body>
</html>
