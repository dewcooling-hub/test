<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>SIAM ROYAL BETTA - ฟาร์มปลากัดสวยงามคัดเกรด</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Prompt', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #EEF4FB;
            background-image:
                radial-gradient(circle at 12% 8%, rgba(37, 99, 235, 0.14), transparent 36%),
                radial-gradient(circle at 88% 12%, rgba(245, 158, 11, 0.15), transparent 34%),
                radial-gradient(circle at 50% 95%, rgba(16, 185, 129, 0.10), transparent 40%);
        }
        .betta-card {
            transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
        }
        .betta-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 18px 32px -12px rgba(15, 23, 42, 0.18);
            border-color: #3B82F6;
        }
        .shine-btn {
            position: relative;
            overflow: hidden;
        }
        .shine-btn::after {
            content: "";
            position: absolute;
            top: 0;
            left: -120%;
            width: 60%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.35), transparent);
            transform: skewX(-20deg);
            transition: left 0.55s ease;
        }
        .shine-btn:hover::after {
            left: 140%;
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

<!-- =====================================================================
     ⚙️ 1. ตั้งค่าร้านค้า ลิงก์ LINE และรายการปลากัดตรงนี้ (แก้แค่ส่วนนี้พอครับ!)
     ===================================================================== -->
<script>
    const SHOP_CONFIG = {
        shopName: "SIAM ROYAL BETTA",
        tagline: {
            th: "ฟาร์มปลากัดสวยงามคัดเกรด • ถ่ายจากตัวจริง 100%",
            en: "Curated Show-Grade Betta Farm • 100% Real Fish Photos"
        },
        
        // 👉 ใส่ลิงก์ LINE OA หรือ LINE ส่วนตัวของคุณตรงนี้
        lineUrl: "https://line.me/ti/p/nQpKqBILm3", 
        
        // 👉 ใส่ LINE ID เพื่อโชว์ให้ลูกค้าเห็นและกดคัดลอกได้
        lineIdDisplay: "dewcooling",

        // 👉 ข้อมูลติดต่อเพิ่มเติมในหน้า "ติดต่อและการเคลม"
        facebookName: "Siam Royal Betta Farm",
        openHours: {
            th: "เปิดตอบแชททุกวัน เวลา 09.00 - 22.00 น.",
            en: "Daily 09:00 - 22:00 (GMT+7)"
        },
        farmLocation: {
            th: "อ.ปากเกร็ด จ.นนทบุรี (จัดส่งทั่วประเทศไทย)",
            en: "Pak Kret, Nonthaburi, Thailand (Domestic & Export)"
        },
        shippingFeeText: {
            th: "ค่าจัดส่งเหมาจ่าย 60 บาททั่วประเทศ (แพ็กอัดออกซิเจนอย่างดี)",
            en: "Flat-rate 60 THB Domestic Shipping (Export via Transhipper)"
        },

        // 👉 รายการปลากัดทั้งหมด (4 ตัวแรกจะแสดงเป็น "ตัวอย่างปลากัด" ในหน้าหลักด้วยครับ)
        fishList: [
            {
                id: "BT-01",
                name: "Halfmoon Mustard Gas",
                thaiName: "ฮาฟมูน มัสตาร์ดแก๊ส",
                category: "Halfmoon",
                price: 890,
                status: "เกรดประกวด", // "พร้อมส่ง" | "เกรดประกวด" | "จองแล้ว"
                age: "4.5 เดือน",
                ageEn: "4.5 mos",
                size: "2.2 นิ้ว",
                sizeEn: "2.2 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=900&q=85",
                desc: "ลำตัวสีน้ำเงินเข้มตัดครีบเหลืองทองมัสตาร์ดคมชัด หางกางเต็ม 180 องศา ก้านครีบแข็งแรง คึกคักพองสู้มือดีมาก",
                descEn: "Deep royal blue body contrasted with sharp mustard-gold finnage. Full 180-degree spread, strong fin rays, and very active flaring."
            },
            {
                id: "BT-02",
                name: "HMPK Nemo Galaxy Koi",
                thaiName: "ปลากัดหม้อ นีโม่กาแล็กซี่",
                category: "Koi / Galaxy",
                price: 650,
                status: "พร้อมส่ง",
                age: "4 เดือน",
                ageEn: "4 mos",
                size: "1.8 นิ้ว",
                sizeEn: "1.8 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1544551763-77ef2d0cfc6c?auto=format&fit=crop&w=900&q=85",
                desc: "ลวดลายหินอ่อนสลับเกล็ดมุกกาแล็กซี่แวววาวทั่วลำตัว ฟอร์มสั้นกระชับ เครื่องใหญ่ เหมาะทั้งเลี้ยงโชว์และทำพ่อพันธุ์",
                descEn: "Vibrant marble pattern layered with shimmering galaxy scales across the body. Compact form and strong fins, great for display or breeding."
            },
            {
                id: "BT-03",
                name: "Super Red Crowntail",
                thaiName: "คราวน์เทล ซูเปอร์เรด",
                category: "Crowntail",
                price: 950,
                status: "เกรดประกวด",
                age: "5 เดือน",
                ageEn: "5 mos",
                size: "2.1 นิ้ว",
                sizeEn: "2.1 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?auto=format&fit=crop&w=900&q=85",
                desc: "สีแดงสดเข้มทั้งตัวตั้งแต่หัวจรดปลายหนาม หนามเรียงเส้นสวยสมมาตร แตกปลายสวยสง่างามเวลาพองสู้กระจก",
                descEn: "Solid deep crimson red from head to ray tips. Symmetrical webbing reduction with clean, well-balanced fin extensions when flaring."
            },
            {
                id: "BT-04",
                name: "Royal Blue HMPK Plakat",
                thaiName: "ปลากัดหม้อ รอยัลบลู",
                category: "Plakat / HMPK",
                price: 590,
                status: "พร้อมส่ง",
                age: "4 เดือน",
                ageEn: "4 mos",
                size: "1.9 นิ้ว",
                sizeEn: "1.9 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1535591273668-578e31182c4f?auto=format&fit=crop&w=900&q=85",
                desc: "เกล็ดสีน้ำเงินครามเงางามไร้ตำหนิ ฟอร์มสมส่วน กระโดงตั้งตรง ชายน้ำยาวสวย เลี้ยงง่าย แข็งแรงปราดเปรียว",
                descEn: "Clean, iridescent royal blue scaling with balanced proportions, upright dorsal fin, and hardy, energetic temperament."
            },
            {
                id: "BT-05",
                name: "Copper Gold Halfmoon",
                thaiName: "ฮาฟมูน คอปเปอร์โกลด์",
                category: "Halfmoon",
                price: 1190,
                status: "จองแล้ว",
                age: "4.5 เดือน",
                ageEn: "4.5 mos",
                size: "2.2 นิ้ว",
                sizeEn: "2.2 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1516683037151-9a17603a8dc7?auto=format&fit=crop&w=900&q=85",
                desc: "ประกายทองแดงเมทัลลิกสะท้อนไฟตู้ปลาโดดเด่นมาก เครื่องใหญ่กางเต็มวง ขอบหางขาวบางสวยงาม",
                descEn: "Brilliant metallic copper-gold sheen under aquarium lighting, featuring full caudal spread and delicate white fin trim."
            },
            {
                id: "BT-06",
                name: "Hellboy Red HMPK",
                thaiName: "ปลากัดหม้อ เฮลล์บอย",
                category: "Plakat / HMPK",
                price: 750,
                status: "พร้อมส่ง",
                age: "4 เดือน",
                ageEn: "4 mos",
                size: "1.85 นิ้ว",
                sizeEn: "1.85 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1524704796725-9fc3044a58b2?auto=format&fit=crop&w=900&q=85",
                desc: "สายเลือดเฮลล์บอยแท้ สีแดงเพลิงตัดหน้ากากเข้ม ดุดัน คึกคักตลอดเวลา ฟอร์มสวยพร้อมขึ้นตู้โชว์",
                descEn: "Authentic Hellboy bloodline with fiery red coloration, bold dark mask, and aggressive flaring posture ready for show tanks."
            },
            {
                id: "BT-07",
                name: "Avatar Copper Galaxy",
                thaiName: "อวตาร คอปเปอร์ กาแล็กซี่",
                category: "Koi / Galaxy",
                price: 1090,
                status: "เกรดประกวด",
                age: "4.5 เดือน",
                ageEn: "4.5 mos",
                size: "1.9 นิ้ว",
                sizeEn: "1.9 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1571752726703-5e7d1f6a986d?auto=format&fit=crop&w=900&q=85",
                desc: "พื้นลำตัวสีดำสนิทตัดเกล็ดมุกฟ้าอมเขียวและทองแดงระยิบระยับ สวยสะกดตาเมื่อเปิดไฟตู้ปลา",
                descEn: "Jet-black base body accented with shimmering turquoise and copper galaxy scales that pop brilliantly under tank lights."
            },
            {
                id: "BT-08",
                name: "Black Orchid Crowntail",
                thaiName: "คราวน์เทล แบล็กออร์คิด",
                category: "Crowntail",
                price: 690,
                status: "พร้อมส่ง",
                age: "4 เดือน",
                ageEn: "4 mos",
                size: "2.0 นิ้ว",
                sizeEn: "2.0 in",
                gender: "ผู้ (Male)",
                genderEn: "Male",
                image: "https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=900&q=80",
                desc: "โทนสีดำเหลือบน้ำเงินกล้วยไม้สุดคลาสสิก หนามยาวเรียงเป็นระเบียบ คึกคักพองเก่ง เลี้ยงง่าย",
                descEn: "Classic obsidian black with metallic blue-orchid highlights, neat fin rays, lively flaring, and easy care."
            }
        ]
    };
</script>
<!-- ===================================================================== -->

<!-- ==================== 2. TOP NAVIGATION BAR (สลับ 3 หน้าหลัก + สลับภาษา) ==================== -->
<header class="sticky top-0 z-40 bg-gradient-to-r from-slate-950 via-blue-950 to-indigo-950 text-white border-b-2 border-amber-400/70 shadow-lg">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
        <div class="flex items-center justify-between h-16 sm:h-20 gap-2">
            <!-- Brand Logo -->
            <button onclick="switchPage('home')" class="flex items-center gap-2.5 sm:gap-3 text-left group cursor-pointer min-w-0">
                <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-amber-300 via-amber-400 to-orange-500 text-slate-950 flex items-center justify-center shadow-md group-hover:scale-105 transition-transform shrink-0">
                    <i class="fa-solid fa-fish-fins text-base sm:text-lg"></i>
                </div>
                <div class="truncate">
                    <span id="nav-shop-name" class="font-bold text-sm sm:text-xl tracking-tight text-white block leading-none truncate">
                        SIAM ROYAL BETTA
                    </span>
                    <span id="nav-tagline" class="text-[10px] sm:text-xs text-amber-300 block mt-1 truncate">
                        ฟาร์มปลากัดสวยงามคัดเกรด
                    </span>
                </div>
            </button>

            <!-- Desktop Navigation Tabs (3 หน้าหลัก) -->
            <nav class="hidden md:flex items-center gap-1.5 bg-slate-900/80 p-1.5 rounded-2xl border border-blue-700/60">
                <button onclick="switchPage('home')" id="tab-home" class="nav-tab px-5 py-2 rounded-xl text-sm font-bold transition-all bg-gradient-to-r from-amber-300 to-amber-500 text-slate-950 shadow-sm">
                    <i class="fa-solid fa-house mr-1.5"></i><span data-i18n="navHome">หน้าหลัก</span>
                </button>
                <button onclick="switchPage('strains')" id="tab-strains" class="nav-tab px-5 py-2 rounded-xl text-sm font-medium transition-all text-blue-100 hover:text-white hover:bg-blue-800/60 cursor-pointer">
                    <i class="fa-solid fa-fish mr-1.5"></i><span data-i18n="navStrains">สายพันธุ์ปลากัด</span>
                </button>
                <button onclick="switchPage('contact')" id="tab-contact" class="nav-tab px-5 py-2 rounded-xl text-sm font-medium transition-all text-blue-100 hover:text-white hover:bg-blue-800/60 cursor-pointer">
                    <i class="fa-solid fa-shield-heart mr-1.5"></i><span data-i18n="navContact">ติดต่อและการเคลม</span>
                </button>
            </nav>

            <!-- Language Switcher + Quick LINE Button -->
            <div class="flex items-center gap-2 shrink-0">
                <!-- ปุ่มสลับภาษา TH / EN -->
                <div class="flex items-center bg-slate-900/90 p-1 rounded-xl border border-blue-700/60 text-xs font-bold">
                    <button onclick="setLanguage('th')" id="lang-btn-th" class="px-2.5 py-1.5 rounded-lg bg-amber-400 text-slate-950 transition-all cursor-pointer">
                        TH
                    </button>
                    <button onclick="setLanguage('en')" id="lang-btn-en" class="px-2.5 py-1.5 rounded-lg text-blue-200 hover:text-white transition-all cursor-pointer">
                        EN
                    </button>
                </div>

                <!-- Quick LINE Button -->
                <a id="nav-line-btn" href="#" target="_blank" rel="noopener noreferrer" class="shine-btn flex items-center gap-2 bg-[#06C755] hover:bg-[#05b34c] text-white font-bold px-3 sm:px-4 py-2 sm:py-2.5 rounded-xl text-xs sm:text-sm shadow-md transition-all active:scale-95">
                    <i class="fa-brands fa-line text-base sm:text-xl"></i>
                    <span class="hidden sm:inline" data-i18n="navLine">แอดไลน์ร้าน</span>
                    <span class="sm:hidden">LINE</span>
                </a>
            </div>
        </div>

        <!-- Mobile Navigation Tabs -->
        <nav class="grid grid-cols-3 gap-1.5 pb-3 md:hidden">
            <button onclick="switchPage('home')" id="mob-tab-home" class="mob-nav-tab py-2.5 px-2 rounded-xl text-xs font-bold text-center transition-all bg-amber-400 text-slate-950">
                <span data-i18n="navHome">หน้าหลัก</span>
            </button>
            <button onclick="switchPage('strains')" id="mob-tab-strains" class="mob-nav-tab py-2.5 px-2 rounded-xl text-xs font-medium text-center transition-all bg-blue-900/70 text-blue-100">
                <span data-i18n="navStrains">สายพันธุ์ปลากัด</span>
            </button>
            <button onclick="switchPage('contact')" id="mob-tab-contact" class="mob-nav-tab py-2.5 px-2 rounded-xl text-xs font-medium text-center transition-all bg-blue-900/70 text-blue-100">
                <span data-i18n="navContact">ติดต่อและการเคลม</span>
            </button>
        </nav>
    </div>
</header>

<!-- ==================== MAIN CONTENT CONTAINER ==================== -->
<main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-10">

    <!-- =================================================================
         PAGE 1: หน้าหลัก (แบนเนอร์ + ตัวอย่างปลา + วิธีจัดส่ง)
         ================================================================= -->
    <section id="page-home" class="page-section space-y-12 sm:space-y-16">
        
        <!-- 1.1 แบนเนอร์ต้อนรับ -->
        <div class="bg-gradient-to-br from-slate-950 via-blue-950 to-sky-950 text-white rounded-3xl border border-blue-700/60 overflow-hidden shadow-xl">
            <div class="grid grid-cols-1 lg:grid-cols-12 items-center">
                <div class="lg:col-span-6 p-6 sm:p-10 space-y-5">
                    <span class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-amber-400/20 border border-amber-300/50 text-amber-300 text-xs font-bold">
                        <span class="w-2 h-2 rounded-full bg-amber-300 animate-ping"></span>
                        <span data-i18n="heroBadge">พร้อมส่งทั่วประเทศ • รับประกันระหว่างขนส่ง 100%</span>
                    </span>
                    <h1 class="text-2xl sm:text-4xl font-bold text-white leading-tight">
                        <span data-i18n="heroTitle1">ปลากัดสวยงามคัดเกรด</span> <br>
                        <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-yellow-200 to-amber-400" data-i18n="heroTitle2">ภาพถ่ายจากตัวจริงทุกตัว</span>
                    </h1>
                    <p class="text-sm sm:text-base text-blue-100/90 leading-relaxed" data-i18n="heroDesc">
                        เลือกชมรูปภาพขนาดใหญ่ชัดเจน มีรหัสกำกับทุกตัว ถูกใจตัวไหนกดปุ่มสั่งซื้อผ่าน LINE ได้ทันที ไม่ต้องสมัครสมาชิก
                    </p>
                    <div class="flex flex-wrap gap-3 pt-1">
                        <button onclick="switchPage('strains')" class="shine-btn px-6 py-3 rounded-xl bg-gradient-to-r from-amber-300 to-amber-500 hover:from-amber-200 hover:to-amber-400 text-slate-950 font-bold text-sm shadow-lg transition-all flex items-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-images"></i>
                            <span data-i18n="heroBtnStrains">ดูสายพันธุ์ปลากัดทั้งหมด</span>
                        </button>
                        <a href="#home-shipping" class="px-5 py-3 rounded-xl bg-blue-900/70 hover:bg-blue-800 text-white border border-blue-500/40 font-semibold text-sm transition-all flex items-center gap-2">
                            <i class="fa-solid fa-truck-fast text-amber-300"></i>
                            <span data-i18n="heroBtnShipping">ดูวิธีจัดส่ง</span>
                        </a>
                    </div>
                </div>

                <!-- รูปภาพไฮไลต์ขนาดใหญ่ -->
                <div class="lg:col-span-6 relative h-64 sm:h-80 lg:h-96 bg-slate-950">
                    <img 
                        src="https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=1000&q=85" 
                        alt="ปลากัดสวยงามเกรดคัด" 
                        onerror="this.src='https://placehold.co/900x600/0f172a/fbbf24?text=SIAM+ROYAL+BETTA'"
                        class="w-full h-full object-cover"
                    >
                    <div class="absolute bottom-4 right-4 bg-slate-950/90 text-amber-300 text-xs font-semibold px-3.5 py-2 rounded-xl border border-amber-400/40 shadow-md" data-i18n="heroPhotoTag">
                        📸 ถ่ายจากปลาจริงในฟาร์ม 100%
                    </div>
                </div>
            </div>
        </div>

        <!-- 1.2 ส่วน "ตัวอย่างปลา" -->
        <div class="space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b-2 border-blue-200/80 pb-4">
                <div>
                    <span class="text-xs font-bold text-blue-800 bg-blue-100 border border-blue-300 px-2.5 py-0.5 rounded-md uppercase tracking-wider">FEATURED BETTA</span>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 mt-1.5" data-i18n="featuredTitle">ตัวอย่างปลากัดพร้อมส่ง</h2>
                    <p class="text-sm text-slate-600 mt-1" data-i18n="featuredDesc">คลิกที่รูปภาพเพื่อขยายดูรายละเอียด หรือกดสั่งซื้อผ่าน LINE ได้เลยครับ</p>
                </div>
                <button onclick="switchPage('strains')" class="shine-btn self-start sm:self-auto px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-900 to-indigo-900 hover:from-blue-800 hover:to-indigo-800 text-white text-sm font-bold shadow-md transition-all flex items-center gap-2 cursor-pointer">
                    <span><span data-i18n="viewAllPrefix">ดูปลาทั้งหมด</span> (<span id="total-fish-count">8</span> <span data-i18n="fishUnit">ตัว</span>)</span>
                    <i class="fa-solid fa-arrow-right text-amber-300"></i>
                </button>
            </div>

            <div id="home-sample-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-8"></div>

            <div class="text-center pt-2">
                <button onclick="switchPage('strains')" class="shine-btn w-full sm:w-auto px-8 py-4 rounded-2xl bg-gradient-to-r from-slate-950 via-blue-950 to-indigo-950 hover:from-blue-900 hover:to-indigo-900 text-white border border-amber-400/40 shadow-lg font-bold text-base transition-all cursor-pointer">
                    <span data-i18n="exploreMoreBtn">ดูปลากัดทุกสายพันธุ์เพิ่มเติม</span> <i class="fa-solid fa-arrow-right ml-2 text-amber-300"></i>
                </button>
            </div>
        </div>

        <!-- 1.3 ส่วน "วิธีจัดส่ง" -->
        <div id="home-shipping" class="bg-white rounded-3xl border border-blue-200/90 p-6 sm:p-10 shadow-md space-y-8">
            <div class="text-center max-w-2xl mx-auto space-y-2">
                <span class="inline-block px-3.5 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-900 text-xs font-bold uppercase tracking-wider">
                    SHIPPING & PACKING
                </span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900" data-i18n="shipTitle">วิธีจัดส่งและขั้นตอนการแพ็กปลา</h2>
                <p class="text-sm sm:text-base text-slate-600" data-i18n="shipSubtitle">มั่นใจได้ว่าปลากัดถึงมือคุณอย่างปลอดภัย แข็งแรง และสดชื่นทุกตัว</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <div class="p-5 rounded-2xl bg-gradient-to-b from-blue-50 to-white border border-blue-200/80 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-blue-900 text-amber-300 flex items-center justify-center font-bold text-lg shadow-xs">
                        1
                    </div>
                    <h3 class="font-bold text-slate-900 text-base" data-i18n="step1Title">พักปลาและงดอาหาร</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="step1Desc">
                        งดอาหารล่วงหน้า 1 วันก่อนส่ง เพื่อป้องกันน้ำเสียจากของเสียระหว่างเดินทาง ทำให้ปลาปลอดภัย 100%
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-gradient-to-b from-emerald-50 to-white border border-emerald-200/80 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-emerald-600 text-white flex items-center justify-center font-bold text-lg shadow-xs">
                        2
                    </div>
                    <h3 class="font-bold text-slate-900 text-base" data-i18n="step2Title">แพ็กอัดออกซิเจน 2 ชั้น</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="step2Desc">
                        ใช้น้ำหมักใบหูกวางลดความเครียด ใส่ถุงแพ็กปลาหนา 2 ชั้น อัดออกซิเจนบริสุทธิ์เต็มถุง
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-gradient-to-b from-amber-50 to-white border border-amber-200/80 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold text-lg shadow-xs">
                        3
                    </div>
                    <h3 class="font-bold text-slate-900 text-base" data-i18n="step3Title">กล่องกันกระแทกอย่างดี</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="step3Desc">
                        หุ้มกันกระแทกและบรรจุลงกล่องพัสดุแข็งแรง ป้องกันความร้อนและการกระแทกระหว่างขนส่ง
                    </p>
                </div>

                <div class="p-5 rounded-2xl bg-gradient-to-b from-sky-50 to-white border border-sky-200/80 space-y-3">
                    <div class="w-11 h-11 rounded-xl bg-sky-600 text-white flex items-center justify-center font-bold text-lg shadow-xs">
                        4
                    </div>
                    <h3 class="font-bold text-slate-900 text-base" data-i18n="step4Title">ส่งด่วน 1-2 วันถึงหน้าบ้าน</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="step4Desc">
                        จัดส่งผ่านไปรษณีย์ EMS / ขนส่งเอกชน รอบส่งวันจันทร์ - พฤหัสบดี (ไม่ติดค้างวันอาทิตย์) แจ้งเลขพัสดุทาง LINE
                    </p>
                </div>
            </div>

            <div class="p-4 sm:p-5 rounded-2xl bg-gradient-to-r from-emerald-50 via-teal-50 to-blue-50 border border-emerald-300 flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-3 text-center sm:text-left">
                    <div class="w-11 h-11 rounded-xl bg-emerald-600 text-white flex items-center justify-center text-xl shrink-0 hidden sm:flex shadow-xs">
                        <i class="fa-solid fa-box-open"></i>
                    </div>
                    <div>
                        <h4 class="font-bold text-slate-900 text-sm sm:text-base" id="shipping-fee-display">ค่าจัดส่งเหมาจ่าย 60 บาททั่วประเทศ</h4>
                        <p class="text-xs sm:text-sm text-slate-600" data-i18n="shipNote">สั่งกี่ตัวก็ค่าส่งราคาเดียว พร้อมรับประกันการเคลม 100% หากปลาเสียหายระหว่างจัดส่ง</p>
                    </div>
                </div>
                <button onclick="switchPage('contact')" class="shrink-0 px-4 py-2.5 rounded-xl bg-blue-950 hover:bg-blue-800 text-white text-xs sm:text-sm font-semibold transition-colors cursor-pointer">
                    <span data-i18n="readClaimBtn">อ่านเงื่อนไขการเคลม</span> <i class="fa-solid fa-chevron-right ml-1 text-amber-300"></i>
                </button>
            </div>
        </div>
    </section>

    <!-- =================================================================
         PAGE 2: สายพันธุ์ปลากัด
         ================================================================= -->
    <section id="page-strains" class="page-section hidden space-y-8">
        <div class="bg-white rounded-3xl border border-blue-200/90 p-6 sm:p-8 shadow-md space-y-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                <div>
                    <span class="text-xs font-bold text-blue-800 bg-blue-100 border border-blue-300 px-2.5 py-0.5 rounded-md uppercase tracking-wider">ALL STRAINS CATALOG</span>
                    <h1 class="text-2xl sm:text-3xl font-bold text-slate-900 mt-1.5" data-i18n="catalogTitle">สายพันธุ์ปลากัดทั้งหมด</h1>
                    <p class="text-sm text-slate-600 mt-1" data-i18n="catalogDesc">เลือกกดกรองตามสายพันธุ์ที่ต้องการ กดที่รูปภาพเพื่อขยายดูรายละเอียดเต็มๆ</p>
                </div>
                <div class="text-xs text-slate-700 bg-amber-50 px-4 py-2.5 rounded-xl border border-amber-300" data-i18n="catalogHint">
                    💡 สถานะ <strong class="text-emerald-700">พร้อมส่ง</strong> / <strong class="text-amber-700">เกรดประกวด</strong> สามารถกดสั่งซื้อทาง LINE ได้ทันที
                </div>
            </div>

            <div id="strain-filter-bar" class="flex flex-wrap items-center gap-2 pt-3 border-t border-slate-100"></div>
        </div>

        <div id="all-strains-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-8"></div>
    </section>

    <!-- =================================================================
         PAGE 3: ติดต่อและการเคลม
         ================================================================= -->
    <section id="page-contact" class="page-section hidden space-y-8">
        
        <div class="bg-white rounded-3xl border border-blue-200/90 p-6 sm:p-10 shadow-md">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-7 space-y-5">
                    <span class="inline-block px-3 py-1 rounded-full bg-blue-100 border border-blue-300 text-blue-900 text-xs font-bold" data-i18n="contactBadge">
                        CONTACT US • ติดต่อฟาร์มโดยตรง
                    </span>
                    <h1 class="text-2xl sm:text-4xl font-bold text-slate-900" data-i18n="contactTitle">ช่องทางสั่งซื้อและสอบถาม</h1>
                    <p class="text-sm sm:text-base text-slate-600 leading-relaxed" data-i18n="contactDesc">
                        สามารถทักแชท LINE เพื่อแจ้งรหัสปลา ขอดูคลิปวิดีโอเพิ่มเติม หรือปรึกษาวิธีการเลี้ยงได้เลยครับ แอดมินฟาร์มตอบเองทุกแชท
                    </p>

                    <div class="space-y-3 pt-2 text-sm sm:text-base">
                        <div class="flex items-center gap-3.5 p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200">
                            <div class="w-10 h-10 rounded-xl bg-[#06C755] text-white flex items-center justify-center text-xl shrink-0">
                                <i class="fa-brands fa-line"></i>
                            </div>
                            <div class="flex-1">
                                <span class="text-xs text-slate-500 block" data-i18n="lineIdLabel">LINE ID ร้าน</span>
                                <strong id="contact-line-id" class="text-slate-900 font-bold text-base sm:text-lg">dewcooling</strong>
                            </div>
                            <button onclick="copyLineId()" class="px-3.5 py-2 rounded-xl bg-white hover:bg-blue-950 text-slate-800 hover:text-white border border-slate-300 text-xs font-semibold transition-colors cursor-pointer">
                                <i class="fa-regular fa-copy mr-1"></i><span data-i18n="copyIdBtn">คัดลอก ID</span>
                            </button>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div class="p-3.5 rounded-2xl bg-blue-50/80 border border-blue-200 flex items-center gap-3">
                                <i class="fa-solid fa-clock text-blue-800 text-lg"></i>
                                <div>
                                    <span class="text-xs text-slate-500 block" data-i18n="hoursLabel">เวลาทำการ</span>
                                    <span id="contact-hours" class="text-sm font-semibold text-slate-900">09.00 - 22.00 น. ทุกวัน</span>
                                </div>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-amber-50/80 border border-amber-200 flex items-center gap-3">
                                <i class="fa-solid fa-location-dot text-amber-600 text-lg"></i>
                                <div>
                                    <span class="text-xs text-slate-500 block" data-i18n="locationLabel">ที่ตั้งฟาร์ม</span>
                                    <span id="contact-location" class="text-sm font-semibold text-slate-900">อ.ปากเกร็ด จ.นนทบุรี</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5 bg-gradient-to-br from-slate-950 via-blue-950 to-indigo-950 text-white rounded-3xl p-6 sm:p-8 text-center space-y-5 border border-amber-400/30 shadow-lg">
                    <div class="w-16 h-16 rounded-2xl bg-[#06C755] text-white flex items-center justify-center text-4xl mx-auto shadow-lg">
                        <i class="fa-brands fa-line"></i>
                    </div>
                    <div class="space-y-1.5">
                        <h2 class="text-xl font-bold" data-i18n="lineBoxTitle">แชทสั่งซื้อผ่าน LINE ทันที</h2>
                        <p class="text-xs sm:text-sm text-blue-100/85" data-i18n="lineBoxDesc">กดปุ่มด้านล่างเพื่อเปิดแอป LINE และเริ่มพูดคุยกับทางฟาร์มได้เลย</p>
                    </div>
                    <a id="contact-big-line-btn" href="#" target="_blank" rel="noopener noreferrer" class="shine-btn w-full py-4 px-6 rounded-2xl bg-[#06C755] hover:bg-[#05b34c] text-white font-bold text-base sm:text-lg shadow-lg flex items-center justify-center gap-2.5 transition-all hover:scale-[1.02]">
                        <i class="fa-brands fa-line text-2xl"></i>
                        <span data-i18n="lineBoxBtn">เปิดแชท LINE ร้าน</span>
                    </a>
                    <p class="text-xs text-amber-300">
                        Facebook: <span id="contact-fb-name" class="text-white">Siam Royal Betta Farm</span>
                    </p>
                </div>
            </div>
        </div>

        <div class="bg-white rounded-3xl border-2 border-blue-950 p-6 sm:p-10 shadow-md space-y-6">
            <div class="flex items-start gap-4 border-b border-slate-200 pb-5">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 text-white flex items-center justify-center text-2xl shrink-0 shadow-sm">
                    <i class="fa-solid fa-shield-check"></i>
                </div>
                <div>
                    <span class="text-xs font-bold text-emerald-700 uppercase tracking-wider">100% DOA GUARANTEE</span>
                    <h2 class="text-xl sm:text-2xl font-bold text-slate-900" data-i18n="doaTitle">เงื่อนไขการรับประกันและการเคลมปลากัด</h2>
                    <p class="text-sm text-slate-600 mt-1" data-i18n="doaSubtitle">ทางฟาร์มรับประกันปลาแข็งแรงถึงมือลูกค้า 100% หากเกิดความเสียหายระหว่างจัดส่ง เคลมตัวใหม่ฟรีหรือคืนเงินเต็มจำนวน</p>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="space-y-4">
                    <h3 class="font-bold text-slate-900 text-base flex items-center gap-2">
                        <span class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center text-xs font-bold">✓</span>
                        <span data-i18n="doaRulesTitle">กติกาการแจ้งเคลม (สำคัญมาก)</span>
                    </h3>
                    <ul class="space-y-3 text-sm text-slate-700 leading-relaxed">
                        <li class="flex items-start gap-2.5">
                            <i class="fa-solid fa-video text-emerald-600 mt-1 shrink-0"></i>
                            <span data-i18n="doaRule1"><strong>ต้องถ่ายคลิปวิดีโอตอนแกะกล่องพัสดุต่อเนื่องโดยไม่ตัดต่อ</strong> เริ่มถ่ายตั้งแต่ก่อนกรีดเทปกาวกล่อง จนถึงตอนหยิบถุงปลาออกมาให้เห็นสภาพปลาในถุงชัดเจน</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <i class="fa-solid fa-clock text-emerald-600 mt-1 shrink-0"></i>
                            <span data-i18n="doaRule2"><strong>แจ้งเคลมภายใน 1 ชั่วโมง</strong> นับจากเวลาที่ระบบขนส่งแจ้งสถานะ "เซ็นรับพัสดุเรียบร้อยแล้ว"</span>
                        </li>
                        <li class="flex items-start gap-2.5">
                            <i class="fa-solid fa-bag-shopping text-emerald-600 mt-1 shrink-0"></i>
                            <span data-i18n="doaRule3"><strong>ห้ามแกะถุงปลาออกก่อนถ่ายคลิป</strong> หากปลาเสียชีวิตในถุง ทางฟาร์มยินดีส่งปลาตัวใหม่ในเกรดและราคาใกล้เคียงกันให้ฟรี (ไม่มีค่าส่งเพิ่ม) หรือโอนเงินคืนเต็มจำนวน</span>
                        </li>
                    </ul>
                </div>

                <div class="space-y-4 bg-blue-50/50 p-5 rounded-2xl border border-blue-200/70">
                    <h3 class="font-bold text-slate-900 text-base flex items-center gap-2">
                        <span class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center text-xs font-bold">!</span>
                        <span data-i18n="doaExTitle">กรณีที่อยู่นอกเหนือการรับประกัน</span>
                    </h3>
                    <ul class="space-y-2.5 text-sm text-slate-600 leading-relaxed">
                        <li data-i18n="doaEx1">• ไม่มีคลิปวิดีโอตอนเปิดกล่องพัสดุยืนยัน (ส่งมาเฉพาะภาพนิ่งหลังจากแกะกล่องไปแล้ว)</li>
                        <li data-i18n="doaEx2">• แจ้งเรื่องหลังจากเซ็นรับพัสดุเกิน 1 ชั่วโมง หรือนำปลาลงตู้/โหลเลี้ยงของลูกค้าไปแล้ว</li>
                        <li data-i18n="doaEx3">• กรณีเลื่อนรับพัสดุกับทางขนส่ง ทำให้พัสดุตกค้างเกินกำหนดจัดส่งปกติ</li>
                    </ul>
                    <div class="pt-2 border-t border-blue-200/70 text-xs text-slate-600" data-i18n="doaTip">
                        💡 <strong>คำแนะนำเมื่อได้รับปลา:</strong> นำถุงปลาลอยในน้ำพักไว้ประมาณ 15-20 นาที เพื่อปรับอุณหภูมิให้เท่ากันก่อนปล่อยปลาลงโหลเลี้ยงครับ
                    </div>
                </div>
            </div>
        </div>
    </section>

</main>

<!-- ==================== FOOTER ==================== -->
<footer class="bg-gradient-to-r from-slate-950 via-blue-950 to-slate-950 text-blue-200/80 border-t border-amber-400/30 py-8 mt-12">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs sm:text-sm">
        <div>
            <strong id="footer-shop-name" class="text-white">SIAM ROYAL BETTA</strong> — <span data-i18n="footerTag">ฟาร์มปลากัดสวยงามคัดเกรด</span>
        </div>
        <div class="flex items-center gap-4">
            <button onclick="switchPage('home')" class="hover:text-amber-300 cursor-pointer" data-i18n="navHome">หน้าหลัก</button>
            <button onclick="switchPage('strains')" class="hover:text-amber-300 cursor-pointer" data-i18n="navStrains">สายพันธุ์ปลากัด</button>
            <button onclick="switchPage('contact')" class="hover:text-amber-300 cursor-pointer" data-i18n="navContact">ติดต่อและการเคลม</button>
        </div>
    </div>
</footer>

<!-- ==================== MODAL: ดูรูปใหญ่ & สั่งซื้อผ่าน LINE ==================== -->
<div id="fish-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-slate-950/80 backdrop-blur-xs">
    <div class="bg-white rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl border border-blue-200 max-h-[92vh] flex flex-col">
        <div class="px-5 py-3.5 bg-gradient-to-r from-slate-950 to-blue-950 text-white flex items-center justify-between shrink-0">
            <div class="flex items-center gap-2.5">
                <span id="modal-id-badge" class="px-2.5 py-1 rounded-lg bg-amber-400 text-slate-950 font-bold text-xs">#BT-01</span>
                <h3 id="modal-title" class="font-bold text-sm sm:text-base truncate">Halfmoon Mustard Gas</h3>
            </div>
            <button onclick="closeFishModal()" aria-label="Close" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div class="overflow-y-auto p-5 sm:p-6 grid grid-cols-1 md:grid-cols-12 gap-6">
            <div class="md:col-span-7 space-y-2.5">
                <div class="relative aspect-[4/3] rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 shadow-inner">
                    <img id="modal-img" src="" alt="Betta Fish Detail" class="w-full h-full object-cover">
                    <span id="modal-status-badge" class="absolute top-3 right-3 px-3 py-1 rounded-full text-xs font-bold shadow-sm"></span>
                </div>
                <p class="text-xs text-slate-500 text-center" data-i18n="modalPhotoNote">📸 ภาพถ่ายจากปลาตัวจริง รหัสตรงปก 100%</p>
            </div>

            <div class="md:col-span-5 flex flex-col justify-between space-y-4">
                <div class="space-y-3.5">
                    <div>
                        <span id="modal-category" class="text-xs font-bold text-blue-800 bg-blue-100 px-2.5 py-0.5 rounded-md border border-blue-200">Halfmoon</span>
                        <h4 id="modal-thai-name" class="text-lg font-bold text-slate-900 mt-1.5">ฮาฟมูน มัสตาร์ดแก๊ส</h4>
                        <div id="modal-price" class="text-2xl sm:text-3xl font-bold text-blue-950 mt-1">฿890</div>
                    </div>

                    <div class="grid grid-cols-3 gap-2 bg-blue-50/60 p-2.5 rounded-xl border border-blue-100 text-center text-xs">
                        <div>
                            <span class="text-slate-400 block" data-i18n="specGender">เพศ</span>
                            <strong id="modal-gender" class="text-slate-800">ผู้</strong>
                        </div>
                        <div class="border-x border-blue-200/70">
                            <span class="text-slate-400 block" data-i18n="specAge">อายุ</span>
                            <strong id="modal-age" class="text-slate-800">4.5 เดือน</strong>
                        </div>
                        <div>
                            <span class="text-slate-400 block" data-i18n="specSize">ขนาด</span>
                            <strong id="modal-size" class="text-slate-800">2.2 นิ้ว</strong>
                        </div>
                    </div>

                    <p id="modal-desc" class="text-xs sm:text-sm text-slate-600 leading-relaxed"></p>

                    <div id="modal-order-box" class="space-y-1.5 pt-1">
                        <div class="flex items-center justify-between text-xs">
                            <span class="text-slate-500 font-medium" data-i18n="orderMsgLabel">ข้อความสั่งซื้อ (คัดลอกให้อัตโนมัติ):</span>
                            <button onclick="copyOrderText()" class="text-blue-700 hover:underline font-semibold cursor-pointer" data-i18n="copyBtn">คัดลอก</button>
                        </div>
                        <textarea id="modal-message-textarea" rows="3" readonly class="w-full text-xs bg-slate-100 border border-slate-200 rounded-xl p-2.5 text-slate-800 focus:outline-none resize-none"></textarea>
                    </div>
                </div>

                <div id="modal-cta-container" class="pt-2"></div>
            </div>
        </div>
    </div>
</div>

<!-- Toast Notification -->
<div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-950 text-white text-xs sm:text-sm px-5 py-3 rounded-full shadow-xl opacity-0 pointer-events-none transition-opacity duration-300 z-50 flex items-center gap-2 border border-amber-400/50">
    <i class="fa-solid fa-circle-check text-amber-300"></i>
    <span id="toast-text">คัดลอกข้อความสั่งซื้อแล้ว! กดวางในแชท LINE ได้เลย</span>
</div>

<!-- ==================== JAVASCRIPT LOGIC ==================== -->
<script>
    const I18N = {
        th: {
            navHome: "หน้าหลัก",
            navStrains: "สายพันธุ์ปลากัด",
            navContact: "ติดต่อและการเคลม",
            navLine: "แอดไลน์ร้าน",
            heroBadge: "พร้อมส่งทั่วประเทศ • รับประกันระหว่างขนส่ง 100%",
            heroTitle1: "ปลากัดสวยงามคัดเกรด",
            heroTitle2: "ภาพถ่ายจากตัวจริงทุกตัว",
            heroDesc: "เลือกชมรูปภาพขนาดใหญ่ชัดเจน มีรหัสกำกับทุกตัว ถูกใจตัวไหนกดปุ่มสั่งซื้อผ่าน LINE ได้ทันที ไม่ต้องสมัครสมาชิก",
            heroBtnStrains: "ดูสายพันธุ์ปลากัดทั้งหมด",
            heroBtnShipping: "ดูวิธีจัดส่ง",
            heroPhotoTag: "📸 ถ่ายจากปลาจริงในฟาร์ม 100%",
            featuredTitle: "ตัวอย่างปลากัดพร้อมส่ง",
            featuredDesc: "คลิกที่รูปภาพเพื่อขยายดูรายละเอียด หรือกดสั่งซื้อผ่าน LINE ได้เลยครับ",
            viewAllPrefix: "ดูปลาทั้งหมด",
            fishUnit: "ตัว",
            exploreMoreBtn: "ดูปลากัดทุกสายพันธุ์เพิ่มเติม",
            shipTitle: "วิธีจัดส่งและขั้นตอนการแพ็กปลา",
            shipSubtitle: "มั่นใจได้ว่าปลากัดถึงมือคุณอย่างปลอดภัย แข็งแรง และสดชื่นทุกตัว",
            step1Title: "พักปลาและงดอาหาร",
            step1Desc: "งดอาหารล่วงหน้า 1 วันก่อนส่ง เพื่อป้องกันน้ำเสียจากของเสียระหว่างเดินทาง ทำให้ปลาปลอดภัย 100%",
            step2Title: "แพ็กอัดออกซิเจน 2 ชั้น",
            step2Desc: "ใช้น้ำหมักใบหูกวางลดความเครียด ใส่ถุงแพ็กปลาหนา 2 ชั้น อัดออกซิเจนบริสุทธิ์เต็มถุง",
            step3Title: "กล่องกันกระแทกอย่างดี",
            step3Desc: "หุ้มกันกระแทกและบรรจุลงกล่องพัสดุแข็งแรง ป้องกันความร้อนและการกระแทกระหว่างขนส่ง",
            step4Title: "ส่งด่วน 1-2 วันถึงหน้าบ้าน",
            step4Desc: "จัดส่งผ่านไปรษณีย์ EMS / ขนส่งเอกชน รอบส่งวันจันทร์ - พฤหัสบดี (ไม่ติดค้างวันอาทิตย์) แจ้งเลขพัสดุทาง LINE",
            shipNote: "สั่งกี่ตัวก็ค่าส่งราคาเดียว พร้อมรับประกันการเคลม 100% หากปลาเสียหายระหว่างจัดส่ง",
            readClaimBtn: "อ่านเงื่อนไขการเคลม",
            catalogTitle: "สายพันธุ์ปลากัดทั้งหมด",
            catalogDesc: "เลือกกดกรองตามสายพันธุ์ที่ต้องการ กดที่รูปภาพเพื่อขยายดูรายละเอียดเต็มๆ",
            catalogHint: '💡 สถานะ <strong class="text-emerald-700">พร้อมส่ง</strong> / <strong class="text-amber-700">เกรดประกวด</strong> สามารถกดสั่งซื้อทาง LINE ได้ทันที',
            contactBadge: "CONTACT US • ติดต่อฟาร์มโดยตรง",
            contactTitle: "ช่องทางสั่งซื้อและสอบถาม",
            contactDesc: "สามารถทักแชท LINE เพื่อแจ้งรหัสปลา ขอดูคลิปวิดีโอเพิ่มเติม หรือปรึกษาวิธีการเลี้ยงได้เลยครับ แอดมินฟาร์มตอบเองทุกแชท",
            lineIdLabel: "LINE ID ร้าน",
            copyIdBtn: "คัดลอก ID",
            hoursLabel: "เวลาทำการ",
            locationLabel: "ที่ตั้งฟาร์ม",
            lineBoxTitle: "แชทสั่งซื้อผ่าน LINE ทันที",
            lineBoxDesc: "กดปุ่มด้านล่างเพื่อเปิดแอป LINE และเริ่มพูดคุยกับทางฟาร์มได้เลย",
            lineBoxBtn: "เปิดแชท LINE ร้าน",
            doaTitle: "เงื่อนไขการรับประกันและการเคลมปลากัด",
            doaSubtitle: "ทางฟาร์มรับประกันปลาแข็งแรงถึงมือลูกค้า 100% หากเกิดความเสียหายระหว่างจัดส่ง เคลมตัวใหม่ฟรีหรือคืนเงินเต็มจำนวน",
            doaRulesTitle: "กติกาการแจ้งเคลม (สำคัญมาก)",
            doaRule1: "<strong>ต้องถ่ายคลิปวิดีโอตอนแกะกล่องพัสดุต่อเนื่องโดยไม่ตัดต่อ</strong> เริ่มถ่ายตั้งแต่ก่อนกรีดเทปกาวกล่อง จนถึงตอนหยิบถุงปลาออกมาให้เห็นสภาพปลาในถุงชัดเจน",
            doaRule2: '<strong>แจ้งเคลมภายใน 1 ชั่วโมง</strong> นับจากเวลาที่ระบบขนส่งแจ้งสถานะ "เซ็นรับพัสดุเรียบร้อยแล้ว"',
            doaRule3: "<strong>ห้ามแกะถุงปลาออกก่อนถ่ายคลิป</strong> หากปลาเสียชีวิตในถุง ทางฟาร์มยินดีส่งปลาตัวใหม่ในเกรดและราคาใกล้เคียงกันให้ฟรี (ไม่มีค่าส่งเพิ่ม) หรือโอนเงินคืนเต็มจำนวน",
            doaExTitle: "กรณีที่อยู่นอกเหนือการรับประกัน",
            doaEx1: "• ไม่มีคลิปวิดีโอตอนเปิดกล่องพัสดุยืนยัน (ส่งมาเฉพาะภาพนิ่งหลังจากแกะกล่องไปแล้ว)",
            doaEx2: "• แจ้งเรื่องหลังจากเซ็นรับพัสดุเกิน 1 ชั่วโมง หรือนำปลาลงตู้/โหลเลี้ยงของลูกค้าไปแล้ว",
            doaEx3: "• กรณีเลื่อนรับพัสดุกับทางขนส่ง ทำให้พัสดุตกค้างเกินกำหนดจัดส่งปกติ",
            doaTip: "💡 <strong>คำแนะนำเมื่อได้รับปลา:</strong> นำถุงปลาลอยในน้ำพักไว้ประมาณ 15-20 นาที เพื่อปรับอุณหภูมิให้เท่ากันก่อนปล่อยปลาลงโหลเลี้ยงครับ",
            footerTag: "ฟาร์มปลากัดสวยงามคัดเกรด",
            modalPhotoNote: "📸 ภาพถ่ายจากปลาตัวจริง รหัสตรงปก 100%",
            specGender: "เพศ",
            specAge: "อายุ",
            specSize: "ขนาด",
            orderMsgLabel: "ข้อความสั่งซื้อ (คัดลอกให้อัตโนมัติ):",
            copyBtn: "คัดลอก",
            zoomLabel: "ดูรูปใหญ่",
            priceLabel: "ราคา",
            reservedBtn: "ติดจองแล้ว",
            orderLineBtn: "สั่งซื้อผ่าน LINE",
            filterAll: "ทั้งหมด",
            askSimilarBtn: "สอบถามตัวใกล้เคียงทาง LINE",
            copyAndOpenLineBtn: "คัดลอกข้อความ & เปิดแชท LINE",
            toastOrderCopied: "คัดลอกรหัสปลาแล้ว! กดวางในแชท LINE ได้เลย",
            toastLineCopied: "คัดลอก LINE ID ({id}) แล้ว!",
            statusMap: { "พร้อมส่ง": "พร้อมส่ง", "เกรดประกวด": "เกรดประกวด", "จองแล้ว": "จองแล้ว" }
        },
        en: {
            navHome: "Home",
            navStrains: "Betta Strains",
            navContact: "Contact & DOA",
            navLine: "Add LINE",
            heroBadge: "Domestic & Export Ready • 100% Live Arrival Guarantee",
            heroTitle1: "Curated Show-Grade Betta",
            heroTitle2: "100% Real Fish Photos",
            heroDesc: "Browse high-resolution photos with individual ID codes. Click to inquire or order directly via LINE—no account registration required.",
            heroBtnStrains: "View All Betta Strains",
            heroBtnShipping: "Shipping Process",
            heroPhotoTag: "📸 100% Actual Farm Fish Photo",
            featuredTitle: "Featured Betta Fish",
            featuredDesc: "Click on any photo to enlarge details or place an order directly via LINE.",
            viewAllPrefix: "View All",
            fishUnit: "Fish",
            exploreMoreBtn: "Explore All Betta Strains",
            shipTitle: "Shipping & Oxygen Packing Process",
            shipSubtitle: "Every fish is carefully conditioned and packed to arrive healthy, vibrant, and stress-free.",
            step1Title: "Fasting & Conditioning",
            step1Desc: "Fish are fasted 24 hours prior to shipping to keep bag water clean and ammonia-free during transit.",
            step2Title: "Double-Bagged Pure Oxygen",
            step2Desc: "Packed in Indian almond leaf extract to reduce stress, double-bagged, and filled with pure oxygen.",
            step3Title: "Insulated Shockproof Box",
            step3Desc: "Cushioned with protective padding inside sturdy boxes to insulate against heat and transit impacts.",
            step4Title: "Express Delivery / Transhipper",
            step4Desc: "1–2 day domestic express (Mon–Thu) or international export via trusted Transhippers with tracking updates.",
            shipNote: "Combined shipping available with 100% DOA live arrival guarantee on every order.",
            readClaimBtn: "Read DOA Policy",
            catalogTitle: "All Betta Strains Catalog",
            catalogDesc: "Filter by your favorite tail or color variety. Click any fish card to view full details.",
            catalogHint: '💡 Fish marked <strong class="text-emerald-700">Ready</strong> / <strong class="text-amber-700">Show Grade</strong> are available for immediate order via LINE.',
            contactBadge: "CONTACT US • DIRECT FARM INQUIRY",
            contactTitle: "Order & Farm Contact",
            contactDesc: "Message us on LINE with the fish ID to request flare videos, export transhipper quotes, or care advice.",
            lineIdLabel: "Shop LINE ID",
            copyIdBtn: "Copy ID",
            hoursLabel: "Business Hours",
            locationLabel: "Farm Location",
            lineBoxTitle: "Chat & Order on LINE Now",
            lineBoxDesc: "Click below to open LINE and message our farm team directly.",
            lineBoxBtn: "Open Shop LINE Chat",
            doaTitle: "Live Arrival & DOA Claim Policy",
            doaSubtitle: "We guarantee 100% live arrival. In the rare event of transit loss, we provide a free replacement or full refund.",
            doaRulesTitle: "Claim Requirements (Important)",
            doaRule1: "<strong>Record a continuous, unedited unboxing video</strong> starting before cutting the box tape until the sealed fish bag is clearly shown on camera.",
            doaRule2: '<strong>Report within 1 hour</strong> of the official courier delivery timestamp.',
            doaRule3: "<strong>Do not open the fish bag before recording.</strong> If DOA occurs inside the sealed bag, we will replace with a comparable fish or refund 100%.",
            doaExTitle: "Cases Not Covered Under Warranty",
            doaEx1: "• No continuous unboxing video provided (photos taken after opening the bag are not accepted).",
            doaEx2: "• Claims reported more than 1 hour after delivery or after releasing the fish into customer tanks.",
            doaEx3: "• Delivery delays caused by recipient rescheduling or missed courier attempts.",
            doaTip: "💡 <strong>Acclimation Tip:</strong> Float the sealed bag in your tank for 15–20 minutes to equalize water temperature before releasing.",
            footerTag: "Curated Show-Grade Betta Farm",
            modalPhotoNote: "📸 100% Actual Fish Photo • Exact ID Match",
            specGender: "Gender",
            specAge: "Age",
            specSize: "Size",
            orderMsgLabel: "Order Message (Auto-copied):",
            copyBtn: "Copy",
            zoomLabel: "Enlarge",
            priceLabel: "Price",
            reservedBtn: "Reserved",
            orderLineBtn: "Order via LINE",
            filterAll: "All",
            askSimilarBtn: "Ask for Similar Fish on LINE",
            copyAndOpenLineBtn: "Copy Message & Open LINE",
            toastOrderCopied: "Fish details copied! Paste directly into LINE chat.",
            toastLineCopied: "LINE ID ({id}) copied!",
            statusMap: { "พร้อมส่ง": "Ready", "เกรดประกวด": "Show Grade", "จองแล้ว": "Reserved" }
        }
    };

    let currentLang = 'th';
    let selectedCategory = 'ALL';

    function setLanguage(lang) {
        currentLang = lang;
        const t = I18N[lang];
        document.documentElement.lang = lang;

        // สลับสีปุ่ม TH / EN
        const btnTh = document.getElementById('lang-btn-th');
        const btnEn = document.getElementById('lang-btn-en');
        if (lang === 'th') {
            btnTh.className = 'px-2.5 py-1.5 rounded-lg bg-amber-400 text-slate-950 transition-all cursor-pointer';
            btnEn.className = 'px-2.5 py-1.5 rounded-lg text-blue-200 hover:text-white transition-all cursor-pointer';
        } else {
            btnEn.className = 'px-2.5 py-1.5 rounded-lg bg-amber-400 text-slate-950 transition-all cursor-pointer';
            btnTh.className = 'px-2.5 py-1.5 rounded-lg text-blue-200 hover:text-white transition-all cursor-pointer';
        }

        // อัปเดตข้อความที่มี data-i18n
        document.querySelectorAll('[data-i18n]').forEach(el => {
            const key = el.getAttribute('data-i18n');
            if (t[key]) el.innerHTML = t[key];
        });

        // อัปเดตค่าจาก SHOP_CONFIG ตามภาษา
        document.getElementById('nav-tagline').textContent = SHOP_CONFIG.tagline[lang];
        document.getElementById('shipping-fee-display').textContent = SHOP_CONFIG.shippingFeeText[lang];
        document.getElementById('contact-hours').textContent = SHOP_CONFIG.openHours[lang];
        document.getElementById('contact-location').textContent = SHOP_CONFIG.farmLocation[lang];

        // วาดการ์ดปลาและปุ่มกรองใหม่ตามภาษา
        renderHomeSamples();
        renderStrainFilters();
        renderAllStrains();
    }

    // โหลดค่าเริ่มต้น
    document.getElementById('nav-shop-name').textContent = SHOP_CONFIG.shopName;
    document.getElementById('nav-line-btn').href = SHOP_CONFIG.lineUrl;
    document.getElementById('footer-shop-name').textContent = SHOP_CONFIG.shopName;
    document.getElementById('total-fish-count').textContent = SHOP_CONFIG.fishList.length;
    document.getElementById('contact-line-id').textContent = SHOP_CONFIG.lineIdDisplay;
    document.getElementById('contact-big-line-btn').href = SHOP_CONFIG.lineUrl;
    document.getElementById('contact-fb-name').textContent = SHOP_CONFIG.facebookName;

    function switchPage(pageName) {
        document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
        const target = document.getElementById(`page-${pageName}`);
        if (target) target.classList.remove('hidden');

        document.querySelectorAll('.nav-tab').forEach(btn => {
            if (btn.id === `tab-${pageName}`) {
                btn.className = 'nav-tab px-5 py-2 rounded-xl text-sm font-bold transition-all bg-gradient-to-r from-amber-300 to-amber-500 text-slate-950 shadow-sm';
            } else {
                btn.className = 'nav-tab px-5 py-2 rounded-xl text-sm font-medium transition-all text-blue-100 hover:text-white hover:bg-blue-800/60 cursor-pointer';
            }
        });

        document.querySelectorAll('.mob-nav-tab').forEach(btn => {
            if (btn.id === `mob-tab-${pageName}`) {
                btn.className = 'mob-nav-tab py-2.5 px-2 rounded-xl text-xs font-bold text-center transition-all bg-amber-400 text-slate-950';
            } else {
                btn.className = 'mob-nav-tab py-2.5 px-2 rounded-xl text-xs font-medium text-center transition-all bg-blue-900/70 text-blue-100';
            }
        });

        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function getStatusStyle(status) {
        if (status === 'จองแล้ว') return 'bg-slate-200 text-slate-600';
        if (status === 'เกรดประกวด') return 'bg-gradient-to-r from-amber-300 to-yellow-300 text-slate-950';
        return 'bg-emerald-500 text-white';
    }

    function createFishCardHTML(fish) {
        const t = I18N[currentLang];
        const isSold = fish.status === 'จองแล้ว';
        const statusLabel = t.statusMap[fish.status] || fish.status;
        const ageText = currentLang === 'th' ? `อายุ ${fish.age}` : `Age ${fish.ageEn || fish.age}`;
        const sizeText = currentLang === 'th' ? `ขนาด ${fish.size}` : `Size ${fish.sizeEn || fish.size}`;
        const subName = currentLang === 'th' ? fish.thaiName : `${fish.category} • ${fish.genderEn || 'Male'}`;

        return `
            <article class="betta-card bg-white rounded-3xl border border-blue-200/80 overflow-hidden shadow-sm flex flex-col group">
                <div onclick="openFishModal('${fish.id}')" class="relative aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer">
                    <img 
                        src="${fish.image}" 
                        alt="${fish.name}" 
                        onerror="this.src='https://placehold.co/800x600/e2e8f0/1e3a8a?text=${fish.id}'"
                        class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500 ${isSold ? 'opacity-60 grayscale-[35%]' : ''}"
                    >
                    <span class="absolute top-3.5 left-3.5 bg-slate-950/90 text-amber-300 border border-amber-400/40 text-xs sm:text-sm font-bold px-3 py-1 rounded-xl shadow-sm">
                        #${fish.id}
                    </span>
                    <span class="absolute top-3.5 right-3.5 text-xs font-bold px-3 py-1 rounded-full shadow-sm ${getStatusStyle(fish.status)}">
                        ${statusLabel}
                    </span>
                    <span class="absolute bottom-3 right-3 bg-blue-950/85 text-white text-xs font-medium px-2.5 py-1 rounded-lg opacity-90 group-hover:opacity-100 shadow-xs">
                        <i class="fa-solid fa-magnifying-glass-plus mr-1 text-amber-300"></i>${t.zoomLabel}
                    </span>
                </div>

                <div class="p-5 sm:p-6 flex-1 flex flex-col justify-between space-y-4">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-1">
                            <span class="text-xs font-bold text-blue-800 bg-blue-100 px-2.5 py-0.5 rounded-md">${fish.category}</span>
                            <span class="text-xs text-slate-500">${ageText} • ${sizeText}</span>
                        </div>
                        <h3 onclick="openFishModal('${fish.id}')" class="text-lg sm:text-xl font-bold text-slate-900 hover:text-blue-700 transition-colors cursor-pointer mt-1.5">
                            ${fish.name}
                        </h3>
                        <p class="text-xs sm:text-sm text-slate-500 mt-0.5">${subName}</p>
                    </div>

                    <div class="pt-4 border-t border-slate-100 flex items-center justify-between gap-3">
                        <div>
                            <span class="text-xs text-slate-400 block">${t.priceLabel}</span>
                            <span class="text-2xl font-bold text-blue-950">฿${fish.price.toLocaleString()}</span>
                        </div>

                        ${isSold ? `
                            <button disabled class="px-5 py-3 rounded-xl bg-slate-100 text-slate-400 text-sm font-semibold cursor-not-allowed">
                                ${t.reservedBtn}
                            </button>
                        ` : `
                            <button onclick="openFishModal('${fish.id}')" class="shine-btn px-5 py-3 rounded-xl bg-[#06C755] hover:bg-[#05b34c] text-white text-sm font-bold shadow-sm flex items-center gap-2 transition-all active:scale-95 cursor-pointer">
                                <i class="fa-brands fa-line text-lg"></i>
                                <span>${t.orderLineBtn}</span>
                            </button>
                        `}
                    </div>
                </div>
            </article>
        `;
    }

    function renderHomeSamples() {
        const container = document.getElementById('home-sample-grid');
        const samples = SHOP_CONFIG.fishList.slice(0, 4);
        container.innerHTML = samples.map(fish => createFishCardHTML(fish)).join('');
    }

    function renderStrainFilters() {
        const t = I18N[currentLang];
        const categories = ['ALL', ...new Set(SHOP_CONFIG.fishList.map(f => f.category))];
        const bar = document.getElementById('strain-filter-bar');
        bar.innerHTML = categories.map(cat => {
            const count = cat === 'ALL' 
                ? SHOP_CONFIG.fishList.length 
                : SHOP_CONFIG.fishList.filter(f => f.category === cat).length;
            const active = selectedCategory === cat;
            const label = cat === 'ALL' ? t.filterAll : cat;
            return `
                <button onclick="filterStrains('${cat}')" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all cursor-pointer ${
                    active 
                        ? 'bg-gradient-to-r from-blue-900 to-indigo-900 text-white shadow-sm' 
                        : 'bg-blue-50 text-slate-700 hover:bg-blue-100 hover:text-blue-950'
                }">
                    ${label} (${count})
                </button>
            `;
        }).join('');
    }

    function filterStrains(cat) {
        selectedCategory = cat;
        renderStrainFilters();
        renderAllStrains();
    }

    function renderAllStrains() {
        const grid = document.getElementById('all-strains-grid');
        const list = selectedCategory === 'ALL'
            ? SHOP_CONFIG.fishList
            : SHOP_CONFIG.fishList.filter(f => f.category === selectedCategory);
        grid.innerHTML = list.map(fish => createFishCardHTML(fish)).join('');
    }

    function openFishModal(id) {
        const fish = SHOP_CONFIG.fishList.find(f => f.id === id);
        if (!fish) return;
        const t = I18N[currentLang];

        document.getElementById('modal-id-badge').textContent = `#${fish.id}`;
        document.getElementById('modal-title').textContent = fish.name;
        document.getElementById('modal-img').src = fish.image;
        document.getElementById('modal-category').textContent = fish.category;
        document.getElementById('modal-thai-name').textContent = currentLang === 'th' ? fish.thaiName : `${fish.name} (${fish.thaiName})`;
        document.getElementById('modal-price').textContent = `฿${fish.price.toLocaleString()}`;
        document.getElementById('modal-gender').textContent = currentLang === 'th' ? fish.gender : (fish.genderEn || fish.gender);
        document.getElementById('modal-age').textContent = currentLang === 'th' ? fish.age : (fish.ageEn || fish.age);
        document.getElementById('modal-size').textContent = currentLang === 'th' ? fish.size : (fish.sizeEn || fish.size);
        document.getElementById('modal-desc').textContent = currentLang === 'th' ? fish.desc : (fish.descEn || fish.desc);

        const statusBadge = document.getElementById('modal-status-badge');
        statusBadge.textContent = t.statusMap[fish.status] || fish.status;
        statusBadge.className = `absolute top-3 right-3 px-3 py-1 rounded-full text-xs font-bold shadow-sm ${getStatusStyle(fish.status)}`;

        const isSold = fish.status === 'จองแล้ว';
        const orderBox = document.getElementById('modal-order-box');
        const ctaContainer = document.getElementById('modal-cta-container');

        if (isSold) {
            orderBox.classList.add('hidden');
            ctaContainer.innerHTML = `
                <a href="${SHOP_CONFIG.lineUrl}" target="_blank" rel="noopener noreferrer" class="w-full py-3.5 px-4 rounded-xl bg-blue-950 hover:bg-blue-900 text-white font-semibold text-sm flex items-center justify-center gap-2">
                    <i class="fa-brands fa-line text-[#06C755] text-xl"></i>
                    <span>${t.askSimilarBtn}</span>
                </a>
            `;
        } else {
            orderBox.classList.remove('hidden');
            const msg = currentLang === 'th'
                ? `สวัสดีครับ สนใจสั่งซื้อปลากัด\n• รหัส: #${fish.id}\n• สายพันธุ์: ${fish.name}\n• ราคา: ${fish.price.toLocaleString()} บาท\nยังว่างอยู่ไหมครับ?`
                : `Hello! I would like to inquire/order this Betta:\n• ID: #${fish.id}\n• Strain: ${fish.name}\n• Price: ${fish.price.toLocaleString()} THB\nIs this fish still available?`;
            document.getElementById('modal-message-textarea').value = msg;

            ctaContainer.innerHTML = `
                <a href="${SHOP_CONFIG.lineUrl}" target="_blank" rel="noopener noreferrer" onclick="copyOrderText()" class="shine-btn w-full py-3.5 px-4 rounded-xl bg-[#06C755] hover:bg-[#05b34c] text-white font-bold text-sm sm:text-base shadow-md flex items-center justify-center gap-2 transition-all">
                    <i class="fa-brands fa-line text-xl"></i>
                    <span>${t.copyAndOpenLineBtn}</span>
                </a>
            `;
        }

        const modal = document.getElementById('fish-modal');
        modal.classList.remove('hidden');
        modal.classList.add('flex');
    }

    function closeFishModal() {
        const modal = document.getElementById('fish-modal');
        modal.classList.add('hidden');
        modal.classList.remove('flex');
    }

    function copyTextToClipboard(text, toastMessage) {
        const tempInput = document.createElement('textarea');
        tempInput.value = text;
        document.body.appendChild(tempInput);
        tempInput.select();
        tempInput.setSelectionRange(0, 99999);
        try {
            document.execCommand('copy');
            showToast(toastMessage);
        } catch (err) {
            console.error('Copy failed', err);
        }
        document.body.removeChild(tempInput);
    }

    function copyOrderText() {
        const text = document.getElementById('modal-message-textarea').value;
        copyTextToClipboard(text, I18N[currentLang].toastOrderCopied);
    }

    function copyLineId() {
        const msg = I18N[currentLang].toastLineCopied.replace('{id}', SHOP_CONFIG.lineIdDisplay);
        copyTextToClipboard(SHOP_CONFIG.lineIdDisplay, msg);
    }

    function showToast(message) {
        const toast = document.getElementById('toast');
        document.getElementById('toast-text').textContent = message;
        toast.classList.remove('opacity-0');
        setTimeout(() => toast.classList.add('opacity-0'), 3000);
    }

    document.getElementById('fish-modal').addEventListener('click', function(e) {
        if (e.target === this) closeFishModal();
    });

    window.addEventListener('DOMContentLoaded', () => {
        setLanguage('th');
    });
</script>
</body>
</html>
