# <!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>فايف بوكس | FIVE BOX</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cairo (Arabic) & Poppins (English) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Poppins:wght@500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            DEFAULT: '#C8102E',
                            dark: '#9E0C24',
                            light: '#E32645',
                        },
                        surface: {
                            base: '#0A0A0C',
                            card: '#141418',
                            elevated: '#1E1E24',
                            border: '#2A2A32'
                        }
                    },
                    fontFamily: {
                        arabic: ['Cairo', 'sans-serif'],
                        english: ['Poppins', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        html {
            scroll-behavior: smooth;
        }
        body {
            font-family: 'Cairo', 'Poppins', sans-serif;
            background-color: #0A0A0C;
            color: #F3F4F6;
            padding-bottom: 84px;
        }
        @media (min-width: 768px) {
            body {
                padding-bottom: 0;
            }
        }
        .lang-en body {
            font-family: 'Poppins', 'Cairo', sans-serif;
        }
        /* Custom dark scrollbar with brand red thumb */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0A0A0C;
        }
        ::-webkit-scrollbar-thumb {
            background: #C8102E;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #9E0C24;
        }
    </style>
</head>
<body class="bg-surface-base text-gray-100 antialiased selection:bg-brand selection:text-white overflow-x-hidden">

    <!-- 1. Dark Sticky Header (No Cart) -->
    <header class="sticky top-0 z-40 bg-surface-base/90 backdrop-blur-lg border-b border-surface-border">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- FIVE BOX Brand SVG Logo -->
                <a href="#home" class="flex items-center gap-3 group" aria-label="FIVE BOX Home">
                    <div class="h-12 px-3 bg-brand rounded-2xl flex items-center justify-center shadow-lg shadow-brand/25 group-hover:scale-[1.03] transition-transform">
                        <svg viewBox="0 0 260 110" class="h-8 w-auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="FIVE BOX Logo">
                            <g fill="#FFFFFF">
                                <g transform="rotate(32 55 55)">
                                    <ellipse cx="55" cy="24" rx="13" ry="19" />
                                    <rect x="50" y="38" width="10" height="58" rx="5" />
                                </g>
                                <g transform="rotate(-32 55 55)">
                                    <rect x="50" y="42" width="10" height="54" rx="5" />
                                    <path d="M43 32 C43 44 67 44 67 32 L67 24 L43 24 Z" />
                                    <rect x="43" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="49.7" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="56.4" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="63.1" y="8" width="3.8" height="20" rx="1.9" />
                                </g>
                            </g>
                            <text x="112" y="52" fill="#FFFFFF" font-family="Poppins, sans-serif" font-weight="900" font-size="46" letter-spacing="1.5">FIVE</text>
                            <text x="112" y="96" fill="#FFFFFF" font-family="Poppins, sans-serif" font-weight="900" font-size="46" letter-spacing="1.5">BOX</text>
                        </svg>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-bold text-gray-300">
                    <a href="#home" class="hover:text-white transition-colors" data-i18n="navHome">الرئيسية</a>
                    <a href="#menu" class="hover:text-white transition-colors" data-i18n="navMenu">المنيو</a>
                    <a href="#why" class="hover:text-white transition-colors" data-i18n="navWhy">لماذا نحن</a>
                    <a href="#contact" class="hover:text-white transition-colors" data-i18n="navContact">الموقع والتواصل</a>
                </nav>

                <!-- Language Toggle -->
                <div class="flex items-center gap-3">
                    <button id="lang-toggle" onclick="toggleLanguage()" class="px-4 py-2 rounded-xl bg-surface-card hover:bg-brand border border-surface-border hover:border-brand text-white text-sm font-bold transition-all flex items-center gap-2 cursor-pointer">
                        <i data-lucide="globe" class="w-4 h-4"></i>
                        <span id="lang-label">EN</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- 2. Hero Section -->
    <section id="home" class="relative overflow-hidden py-12 sm:py-20">
        <!-- Subtle red radial glow -->
        <div class="absolute top-0 inset-x-0 h-[500px] bg-[radial-gradient(ellipse_at_top,_rgba(200,16,46,0.22),_transparent_70%)] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid lg:grid-cols-2 gap-10 lg:gap-14 items-center">
                <!-- Text Column -->
                <div class="text-center lg:text-start space-y-6">
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-2.5">
                        <span class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-brand/15 text-brand-light border border-brand/30 text-sm font-bold">
                            <i data-lucide="flame" class="w-4 h-4"></i>
                            <span data-i18n="heroBadge">نكهات آسيوية وهندية أصيلة</span>
                        </span>
                        <span id="hero-status-badge" class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 text-sm font-bold">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            <span id="hero-status-text">مفتوح الآن</span>
                        </span>
                    </div>

                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black leading-tight text-white">
                        <span data-i18n="heroTitle1">تجربة البوكس الفاخرة في</span>
                        <span class="text-brand block mt-1" data-i18n="heroTitle2">فايف بوكس</span>
                    </h1>

                    <p class="text-gray-400 text-base sm:text-lg max-w-xl mx-auto lg:mx-0 leading-relaxed" data-i18n="heroDesc">
                        استمتع بأشهى وجبات الدجاج والسمك المحضرة يومياً بتتبيلاتنا الخاصة، مقدمة مع الأرز الفاخر في عبوات تحفظ الحرارة والطعم الطازج في جدة.
                    </p>

                    <div class="inline-flex items-center gap-2 text-sm font-semibold text-gray-300 bg-surface-card px-4 py-2 rounded-2xl border border-surface-border">
                        <i data-lucide="clock" class="w-4 h-4 text-brand"></i>
                        <span data-i18n="hoursText">يومياً: 1:00 ظهراً – 4:00 فجراً</span>
                    </div>

                    <div class="pt-2 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5">
                        <a href="#menu" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-brand hover:bg-brand-dark text-white font-bold text-base shadow-lg shadow-brand/30 transition-all flex items-center justify-center gap-2">
                            <span data-i18n="heroCTA">تصفح المنيو</span>
                            <i data-lucide="arrow-down" class="w-5 h-5"></i>
                        </a>
                        <a href="https://wa.me/966503350532" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-base shadow-lg shadow-emerald-600/20 transition-all flex items-center justify-center gap-2">
                            <i data-lucide="message-circle" class="w-5 h-5"></i>
                            <span data-i18n="heroWhatsapp">اطلب عبر واتساب</span>
                        </a>
                    </div>
                </div>

                <!-- Featured Hero Card -->
                <div class="relative mx-auto w-full max-w-md lg:max-w-lg">
                    <div class="absolute -inset-3 bg-brand/20 rounded-[2.5rem] blur-2xl pointer-events-none"></div>
                    <div class="relative rounded-[2rem] overflow-hidden border-2 border-brand bg-surface-card shadow-2xl aspect-square">
                        <img src="butter-chicken.jpg"
                             onerror="handleImageError(this, 'Butter Chicken')"
                             alt="Butter Chicken - Five Box"
                             class="w-full h-full object-cover">
                        <div class="absolute top-4 start-4 bg-brand text-white text-xs font-extrabold px-3.5 py-1.5 rounded-full shadow-lg flex items-center gap-1.5">
                            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                            <span data-i18n="featuredBadge">الأكثر مبيعاً</span>
                        </div>
                        <div class="absolute bottom-4 inset-x-4 bg-surface-base/90 backdrop-blur-md border border-white/10 p-4 rounded-2xl flex items-center justify-between gap-3">
                            <div>
                                <p class="text-xs font-bold text-brand font-english uppercase tracking-wider">FIVE BOX SPECIAL</p>
                                <p class="font-bold text-white text-base sm:text-lg" data-i18n="heroCardTitle">دجاج بالزبدة مع الأرز</p>
                            </div>
                            <span class="bg-brand text-white font-black px-3.5 py-2 rounded-xl text-sm whitespace-nowrap">26.50 <span data-i18n="currency">ر.س</span></span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. Menu Section -->
    <section id="menu" class="py-14 sm:py-20 border-t border-surface-border">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Section Header Banner -->
            <div class="bg-gradient-to-r from-brand to-brand-dark rounded-3xl p-6 sm:p-8 shadow-xl shadow-brand/20 mb-10 flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="text-center sm:text-start">
                    <h2 class="font-english text-2xl sm:text-3xl font-black tracking-wide uppercase text-white">OUR MENU</h2>
                    <p class="text-red-100 text-sm sm:text-base font-semibold mt-1" data-i18n="menuSub">اطلب وجبتك مباشرة عبر واتساب بدون سلة تسوق</p>
                </div>
                <div class="inline-flex items-center gap-2 bg-black/25 backdrop-blur-sm px-4 py-2 rounded-2xl text-sm font-bold text-white border border-white/15">
                    <i data-lucide="zap" class="w-4 h-4 text-yellow-300"></i>
                    <span data-i18n="menuFast">طلب فوري ومباشر</span>
                </div>
            </div>

            <!-- Menu Cards Grid (Populated via JS) -->
            <div id="menu-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>
        </div>
    </section>

    <!-- 4. Why Choose Five Box -->
    <section id="why" class="py-16 bg-surface-card/50 border-t border-surface-border">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-brand font-bold text-sm uppercase tracking-wider" data-i18n="whyBadge">لماذا فايف بوكس؟</span>
                <h2 class="text-3xl sm:text-4xl font-black text-white mt-2" data-i18n="whyTitle">الجودة والطعم في كل بوكس</h2>
            </div>

            <div class="grid md:grid-cols-3 gap-6">
                <div class="bg-surface-card rounded-3xl p-7 border border-surface-border hover:border-brand/50 transition-colors group">
                    <div class="w-14 h-14 rounded-2xl bg-brand/15 text-brand flex items-center justify-center mb-5 group-hover:bg-brand group-hover:text-white transition-colors">
                        <i data-lucide="leaf" class="w-7 h-7"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2" data-i18n="feat1Title">مكونات طازجة يومياً</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat1Desc">نختار أجود أنواع الدجاج والأسماك الطازجة يومياً لنضمن لك أعلى معايير الجودة في كل وجبة.</p>
                </div>

                <div class="bg-surface-card rounded-3xl p-7 border border-surface-border hover:border-brand/50 transition-colors group">
                    <div class="w-14 h-14 rounded-2xl bg-brand/15 text-brand flex items-center justify-center mb-5 group-hover:bg-brand group-hover:text-white transition-colors">
                        <i data-lucide="chef-hat" class="w-7 h-7"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2" data-i18n="feat2Title">وصفات آسيوية وهندية أصيلة</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat2Desc">تتبيلاتنا الخاصة وبهاراتنا المختارة تمنحك التوازن المثالي بين النكهة الغنية والطعم الأصيل.</p>
                </div>

                <div class="bg-surface-card rounded-3xl p-7 border border-surface-border hover:border-brand/50 transition-colors group">
                    <div class="w-14 h-14 rounded-2xl bg-brand/15 text-brand flex items-center justify-center mb-5 group-hover:bg-brand group-hover:text-white transition-colors">
                        <i data-lucide="package-check" class="w-7 h-7"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-2" data-i18n="feat3Title">تغليف حافظ للحرارة</h3>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="feat3Desc">عبواتنا المصممة خصيصاً تحفظ حرارة البوكس وطزاجته ليصلك وكأنه خرج للتو من المطبخ.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Dark Footer -->
    <footer id="contact" class="bg-surface-base border-t border-surface-border pt-16 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-3 gap-10 pb-12 border-b border-surface-border">
                <div class="space-y-4">
                    <div class="inline-block bg-brand rounded-2xl px-3.5 py-2.5 shadow-lg shadow-brand/20">
                        <svg viewBox="0 0 260 110" class="h-9 w-auto" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="FIVE BOX Logo">
                            <g fill="#FFFFFF">
                                <g transform="rotate(32 55 55)">
                                    <ellipse cx="55" cy="24" rx="13" ry="19" />
                                    <rect x="50" y="38" width="10" height="58" rx="5" />
                                </g>
                                <g transform="rotate(-32 55 55)">
                                    <rect x="50" y="42" width="10" height="54" rx="5" />
                                    <path d="M43 32 C43 44 67 44 67 32 L67 24 L43 24 Z" />
                                    <rect x="43" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="49.7" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="56.4" y="8" width="3.8" height="20" rx="1.9" />
                                    <rect x="63.1" y="8" width="3.8" height="20" rx="1.9" />
                                </g>
                            </g>
                            <text x="112" y="52" fill="#FFFFFF" font-family="Poppins, sans-serif" font-weight="900" font-size="46" letter-spacing="1.5">FIVE</text>
                            <text x="112" y="96" fill="#FFFFFF" font-family="Poppins, sans-serif" font-weight="900" font-size="46" letter-spacing="1.5">BOX</text>
                        </svg>
                    </div>
                    <p class="text-gray-400 text-sm leading-relaxed" data-i18n="footerAbout">
                        وجهتك الأولى لوجبات البوكس الآسيوية والهندية الشهية في جدة. طعم لا يُنسى في كل طلب.
                    </p>
                </div>

                <div class="space-y-4">
                    <h4 class="text-lg font-bold text-white" data-i18n="footerInfo">الموقع وساعات العمل</h4>
                    <div class="space-y-3 text-sm text-gray-300">
                        <div class="flex items-center gap-3">
                            <i data-lucide="map-pin" class="w-5 h-5 text-brand shrink-0"></i>
                            <span data-i18n="footerLocation">جدة، المملكة العربية السعودية</span>
                        </div>
                        <div class="flex items-center gap-3">
                            <i data-lucide="clock" class="w-5 h-5 text-brand shrink-0"></i>
                            <span data-i18n="hoursText">يومياً: 1:00 ظهراً – 4:00 فجراً</span>
                        </div>
                    </div>
                </div>

                <div class="space-y-4">
                    <h4 class="text-lg font-bold text-white" data-i18n="footerContact">اطلب أو تواصل معنا</h4>
                    <div class="flex flex-col sm:flex-row flex-wrap gap-3">
                        <a href="https://wa.me/966503350532" target="_blank" rel="noopener noreferrer" class="px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm transition-colors flex items-center justify-center gap-2">
                            <i data-lucide="message-circle" class="w-4 h-4"></i>
                            <span data-i18n="whatsappBtn">تواصل واتساب</span>
                        </a>
                        <a href="tel:0503350532" class="px-5 py-3 rounded-xl bg-surface-card hover:bg-brand border border-surface-border hover:border-brand text-white font-bold text-sm transition-colors flex items-center justify-center gap-2">
                            <i data-lucide="phone-call" class="w-4 h-4"></i>
                            <span dir="ltr">0503350532</span>
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-6 text-center text-xs text-gray-500">
                <p>&copy; <span id="year">2026</span> <span class="font-english font-bold text-gray-300">FIVE BOX</span> — <span data-i18n="rights">جميع الحقوق محفوظة.</span></p>
            </div>
        </div>
    </footer>

    <!-- 6. Mobile Sticky Bottom Navigation (Call + WhatsApp Order) -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-surface-base/95 backdrop-blur-lg border-t border-surface-border px-4 py-3 shadow-[0_-4px_24px_rgba(0,0,0,0.5)] flex items-center gap-3">
        <a href="tel:0503350532" class="px-5 py-3 rounded-xl bg-surface-card border border-surface-border text-white font-bold text-sm flex items-center justify-center gap-2 active:scale-95 transition-transform">
            <i data-lucide="phone" class="w-4 h-4 text-brand"></i>
            <span data-i18n="callShort">اتصال</span>
        </a>
        <a href="https://wa.me/966503350532" target="_blank" rel="noopener noreferrer" class="flex-1 py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 active:scale-[0.98] transition-transform">
            <i data-lucide="message-circle" class="w-4 h-4"></i>
            <span data-i18n="heroWhatsapp">اطلب عبر واتساب</span>
        </a>
    </div>

    <script>
        const WHATSAPP_NUMBER = '966503350532';

        /*
         * =========================================================================
         * LOCAL IMAGES SETUP (إعداد الصور المحلية):
         * Place your saved JPG/PNG image files in the EXACT SAME folder as index.html
         * using these exact filenames:
         *   1) chicken-masala.jpg   -> Chicken Masala / دجاج تكا ماسالا
         *   2) butter-chicken.jpg   -> Butter Chicken / دجاج بالزبدة
         *   3) asian-chicken.jpg    -> Asian Chicken / 65 / دجاج 65 آسيوي
         *   4) asian-fish.jpg       -> Asian Fish / سمك آسيوي
         *
         * In preview mode (before local files exist alongside index.html), the
         * onerror handler automatically renders a crisp branded placeholder card.
         * =========================================================================
         */
        const menuItems = [
            {
                id: 'chicken-masala',
                nameEn: 'Chicken Masala',
                nameAr: 'دجاج تكا ماسالا',
                price: 26.50,
                featured: false,
                image: 'chicken-masala.jpg' // Save your Chicken Tikka Masala photo here as chicken-masala.jpg
            },
            {
                id: 'butter-chicken',
                nameEn: 'Butter Chicken',
                nameAr: 'دجاج بالزبدة',
                price: 26.50,
                featured: true, // Highlighted featured/updated card with brand red border
                image: 'butter-chicken.jpg' // Save your Butter Chicken photo here as butter-chicken.jpg
            },
            {
                id: 'asian-chicken',
                nameEn: 'Asian Chicken / 65',
                nameAr: 'دجاج 65 آسيوي',
                price: 26.50,
                featured: false,
                image: 'asian-chicken.jpg' // Save your 65 Chicken photo here as asian-chicken.jpg
            },
            {
                id: 'asian-fish',
                nameEn: 'Asian Fish',
                nameAr: 'سمك آسيوي',
                price: 31.99,
                featured: false,
                image: 'asian-fish.jpg' // Save your Asian Fish photo here as asian-fish.jpg
            }
        ];

        // Clean onerror fallback so cards stay sharp before local files are added
        function handleImageError(imgEl, label) {
            imgEl.onerror = null;
            imgEl.src = `https://placehold.co/600x600/C8102E/FFFFFF?text=${encodeURIComponent(label)}`;
        }

        const i18n = {
            ar: {
                navHome: 'الرئيسية',
                navMenu: 'المنيو',
                navWhy: 'لماذا نحن',
                navContact: 'الموقع والتواصل',
                heroBadge: 'نكهات آسيوية وهندية أصيلة',
                heroTitle1: 'تجربة البوكس الفاخرة في',
                heroTitle2: 'فايف بوكس',
                heroDesc: 'استمتع بأشهى وجبات الدجاج والسمك المحضرة يومياً بتتبيلاتنا الخاصة، مقدمة مع الأرز الفاخر في عبوات تحفظ الحرارة والطعم الطازج في جدة.',
                heroCTA: 'تصفح المنيو',
                heroWhatsapp: 'اطلب عبر واتساب',
                heroCardTitle: 'دجاج بالزبدة مع الأرز',
                featuredBadge: 'جديد • محدّث',
                menuSub: 'اطلب وجبتك مباشرة عبر واتساب بدون سلة تسوق',
                menuFast: 'طلب فوري ومباشر',
                orderNow: 'اطلب الآن',
                currency: 'ر.س',
                whyBadge: 'لماذا فايف بوكس؟',
                whyTitle: 'الجودة والطعم في كل بوكس',
                feat1Title: 'مكونات طازجة يومياً',
                feat1Desc: 'نختار أجود أنواع الدجاج والأسماك الطازجة يومياً لنضمن لك أعلى معايير الجودة في كل وجبة.',
                feat2Title: 'وصفات آسيوية وهندية أصيلة',
                feat2Desc: 'تتبيلاتنا الخاصة وبهاراتنا المختارة تمنحك التوازن المثالي بين النكهة الغنية والطعم الأصيل.',
                feat3Title: 'تغليف حافظ للحرارة',
                feat3Desc: 'عبواتنا المصممة خصيصاً تحفظ حرارة البوكس وطزاجته ليصلك وكأنه خرج للتو من المطبخ.',
                footerAbout: 'وجهتك الأولى لوجبات البوكس الآسيوية والهندية الشهية في جدة. طعم لا يُنسى في كل طلب.',
                footerInfo: 'الموقع وساعات العمل',
                footerLocation: 'جدة، المملكة العربية السعودية',
                hoursText: 'يومياً: 1:00 ظهراً – 4:00 فجراً',
                statusOpen: 'مفتوح الآن',
                statusClosed: 'مغلق الآن',
                footerContact: 'اطلب أو تواصل معنا',
                whatsappBtn: 'تواصل واتساب',
                rights: 'جميع الحقوق محفوظة.',
                callShort: 'اتصال'
            },
            en: {
                navHome: 'Home',
                navMenu: 'Menu',
                navWhy: 'Why Us',
                navContact: 'Contact',
                heroBadge: 'Bold Asian & Indian Flavors',
                heroTitle1: 'The Ultimate Box Experience at',
                heroTitle2: 'FIVE BOX',
                heroDesc: 'Enjoy delicious chicken and fish meals crafted daily with our signature spices, served over fluffy rice in heat-retaining boxes in Jeddah.',
                heroCTA: 'Explore Menu',
                heroWhatsapp: 'Order on WhatsApp',
                heroCardTitle: 'Butter Chicken with Rice',
                featuredBadge: 'Featured • Updated',
                menuSub: 'Order your meal directly via WhatsApp — no cart required',
                menuFast: 'Instant Direct Order',
                orderNow: 'Order Now',
                currency: 'SAR',
                whyBadge: 'Why Five Box?',
                whyTitle: 'Quality & Flavor in Every Box',
                feat1Title: 'Fresh Daily Ingredients',
                feat1Desc: 'We source the finest chicken and fish daily to guarantee top quality in every single bite.',
                feat2Title: 'Authentic Asian & Indian Recipes',
                feat2Desc: 'Our house-made marinades and curated spices deliver the perfect balance of rich, bold flavor.',
                feat3Title: 'Heat-Lock Packaging',
                feat3Desc: 'Custom-designed boxes lock in heat and freshness so your meal arrives hot and crisp.',
                footerAbout: 'Your go-to destination for bold Asian & Indian box meals in Jeddah. Unforgettable taste in every order.',
                footerInfo: 'Location & Hours',
                footerLocation: 'Jeddah, Saudi Arabia',
                hoursText: 'Daily: 1:00 PM – 4:00 AM',
                statusOpen: 'Open Now',
                statusClosed: 'Closed Now',
                footerContact: 'Order or Contact Us',
                whatsappBtn: 'WhatsApp Chat',
                rights: 'All rights reserved.',
                callShort: 'Call'
            }
        };

        let currentLang = 'ar';

        document.addEventListener('DOMContentLoaded', () => {
            renderMenu();
            updateOpenStatus();
            setInterval(updateOpenStatus, 60000);
            lucide.createIcons();
            document.getElementById('year').textContent = new Date().getFullYear();
        });

        function updateOpenStatus() {
            const hour = new Date().getHours();
            const isOpen = (hour >= 13 || hour < 4);
            const t = i18n[currentLang];
            const badge = document.getElementById('hero-status-badge');
            if (!badge) return;

            if (isOpen) {
                badge.className = 'inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 text-sm font-bold';
                badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span><span>${t.statusOpen}</span>`;
            } else {
                badge.className = 'inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-red-500/15 text-red-400 border border-red-500/30 text-sm font-bold';
                badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-red-400"></span><span>${t.statusClosed}</span>`;
            }
        }

        function renderMenu() {
            const grid = document.getElementById('menu-grid');
            const t = i18n[currentLang];

            grid.innerHTML = menuItems.map(item => {
                const dishName = currentLang === 'ar' ? item.nameAr : item.nameEn;
                const priceText = `${item.price.toFixed(2)} ${t.currency}`;
                const waMessage = currentLang === 'ar'
                    ? `مرحباً، أرغب بطلب: ${dishName} (${priceText})`
                    : `Hello, I would like to order: ${dishName} (${priceText})`;
                const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(waMessage)}`;

                // Highlight Butter Chicken with brand red border and subtle glow
                const cardClasses = item.featured
                    ? 'border-2 border-brand ring-4 ring-brand/20 shadow-xl shadow-brand/15'
                    : 'border border-surface-border hover:border-brand/50';

                return `
                <article class="bg-surface-card rounded-3xl overflow-hidden ${cardClasses} transition-all duration-300 flex flex-col group">
                    <div class="relative aspect-square overflow-hidden bg-brand">
                        ${item.featured ? `<span class="absolute top-3 start-3 z-10 bg-brand text-white text-xs font-extrabold px-3 py-1 rounded-full shadow-lg border border-white/20 flex items-center gap-1"><i data-lucide="sparkles" class="w-3.5 h-3.5"></i> ${t.featuredBadge}</span>` : ''}
                        <img src="${item.image}"
                             onerror="handleImageError(this, '${item.nameEn}')"
                             alt="${item.nameEn}"
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>

                    <div class="p-5 flex-1 flex flex-col text-center">
                        <h3 class="font-english font-bold text-white text-base sm:text-lg leading-snug">${item.nameEn}</h3>
                        <p class="text-gray-400 text-sm mt-1 mb-4 flex-1">${item.nameAr}</p>

                        <div class="text-brand-light font-black text-xl mb-4">
                            ${item.price.toFixed(2)} <span class="text-sm font-bold">${t.currency}</span>
                        </div>

                        <a href="${waUrl}" target="_blank" rel="noopener noreferrer" class="w-full py-3.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm transition-all active:scale-95 flex items-center justify-center gap-2 shadow-lg shadow-emerald-600/20">
                            <i data-lucide="message-circle" class="w-4 h-4"></i>
                            <span>${t.orderNow}</span>
                        </a>
                    </div>
                </article>
                `;
            }).join('');

            lucide.createIcons();
        }

        function toggleLanguage() {
            currentLang = currentLang === 'ar' ? 'en' : 'ar';
            const html = document.documentElement;

            if (currentLang === 'en') {
                html.setAttribute('lang', 'en');
                html.setAttribute('dir', 'ltr');
                html.classList.add('lang-en');
                document.getElementById('lang-label').textContent = 'العربية';
            } else {
                html.setAttribute('lang', 'ar');
                html.setAttribute('dir', 'rtl');
                html.classList.remove('lang-en');
                document.getElementById('lang-label').textContent = 'EN';
            }

            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                if (i18n[currentLang][key]) {
                    el.textContent = i18n[currentLang][key];
                }
            });

            renderMenu();
            updateOpenStatus();
        }
    </script>
</body>
</html>