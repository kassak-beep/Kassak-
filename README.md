<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
  <meta charset="utf-8"/>
  <meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" name="viewport"/>
  <meta content="mobile_tab" name="shell-type"/>
  <link href="https://fonts.googleapis.com" rel="preconnect"/>
  <link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&amp;family=Tajawal:wght@400;500;700&amp;display=swap" rel="stylesheet"/>
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" rel="stylesheet"/>
  <style>
    @layer base {
      html, body { width: 100%; margin: 0; padding: 0; background-color: #f8f9ff; }
      body { overscroll-behavior-y: none; -webkit-tap-highlight-color: transparent; font-family: 'Tajawal', sans-serif; min-height: max(884px, 100dvh); }
      .pb-safe { padding-bottom: env(safe-area-inset-bottom, 0px); }
      .pt-safe { padding-top: env(safe-area-inset-top, 0px); }
      main > :first-child { margin-top: 0 !important; }
      main > :last-child { margin-bottom: 0 !important; }
    }
    ::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
  <script src="https://cdn.tailwindcss.com"></script>
  <script id="tailwind-config">
    tailwind.config = {
      darkMode: "class",
      theme: {
        extend: {
          "colors": {
            "surface-container-low": "#eff4ff",
            "surface-container-high": "#dce9ff",
            "secondary-fixed": "#ffdcc3",
            "error": "#ba1a1a",
            "on-tertiary-container": "#069669",
            "outline-variant": "#c6c6cd",
            "on-primary-fixed-variant": "#3f465c",
            "on-primary": "#ffffff",
            "tertiary-fixed": "#85f8c4",
            "on-background": "#0b1c30",
            "primary-container": "#131b2e",
            "surface-variant": "#d3e4fe",
            "tertiary": "#000000",
            "surface": "#f8f9ff",
            "on-secondary-container": "#663500",
            "on-tertiary": "#ffffff",
            "primary-fixed-dim": "#bec6e0",
            "secondary-container": "#fe932c",
            "error-container": "#ffdad6",
            "surface-bright": "#f8f9ff",
            "inverse-surface": "#213145",
            "on-surface-variant": "#45464d",
            "on-secondary-fixed-variant": "#6e3900",
            "on-primary-container": "#7c839b",
            "on-error-container": "#93000a",
            "secondary": "#904d00",
            "background": "#f8f9ff",
            "surface-container": "#e5eeff",
            "on-error": "#ffffff",
            "tertiary-container": "#002114",
            "primary": "#000000",
            "on-tertiary-fixed": "#002114",
            "inverse-primary": "#bec6e0",
            "on-tertiary-fixed-variant": "#005137",
            "surface-dim": "#cbdbf5",
            "surface-container-lowest": "#ffffff",
            "on-secondary-fixed": "#2f1500",
            "inverse-on-surface": "#eaf1ff",
            "primary-fixed": "#dae2fd",
            "secondary-fixed-dim": "#ffb77d",
            "outline": "#76777d",
            "on-surface": "#0b1c30",
            "tertiary-fixed-dim": "#68dba9",
            "on-secondary": "#ffffff",
            "on-primary-fixed": "#131b2e",
            "surface-container-highest": "#d3e4fe",
            "surface-tint": "#565e74"
          },
          "borderRadius": { "DEFAULT": "0.25rem", "lg": "0.5rem", "xl": "0.75rem", "full": "9999px" },
          "spacing": {
            "margin-mobile": "1rem", "gutter": "1.5rem", "space-lg": "1.5rem", "space-xl": "2.5rem",
            "space-sm": "0.5rem", "space-2xl": "4rem", "margin": "3rem", "space-xs": "0.25rem",
            "gutter-mobile": "1rem", "space-md": "1rem"
          },
          "fontFamily": {
            "body-md": ["Tajawal"], "display-hero-mobile": ["Cairo"], "display-hero": ["Cairo"],
            "body-lg": ["Tajawal"], "headline-lg": ["Cairo"], "label-md": ["Cairo"],
            "price-hero": ["Cairo"], "headline-sm": ["Cairo"], "headline-md": ["Cairo"],
            "price-card": ["Cairo"], "headline-lg-mobile": ["Cairo"], "body-sm": ["Tajawal"], "label-sm": ["Cairo"]
          },
          "fontSize": {
            "body-md": ["16px", { "lineHeight": "26px", "fontWeight": "400" }],
            "display-hero-mobile": ["32px", { "lineHeight": "42px", "letterSpacing": "-0.01em", "fontWeight": "800" }],
            "display-hero": ["48px", { "lineHeight": "60px", "letterSpacing": "-0.02em", "fontWeight": "800" }],
            "body-lg": ["18px", { "lineHeight": "30px", "fontWeight": "500" }],
            "headline-lg": ["36px", { "lineHeight": "48px", "fontWeight": "700" }],
            "label-md": ["13px", { "lineHeight": "18px", "letterSpacing": "0.01em", "fontWeight": "600" }],
            "price-hero": ["28px", { "lineHeight": "34px", "fontWeight": "700" }],
            "headline-sm": ["20px", { "lineHeight": "30px", "fontWeight": "600" }],
            "headline-md": ["24px", { "lineHeight": "34px", "fontWeight": "700" }],
            "price-card": ["20px", { "lineHeight": "28px", "fontWeight": "700" }],
            "headline-lg-mobile": ["26px", { "lineHeight": "36px", "fontWeight": "700" }],
            "body-sm": ["14px", { "lineHeight": "22px", "fontWeight": "400" }],
            "label-sm": ["11px", { "lineHeight": "16px", "fontWeight": "600" }]
          }
        }
      }
    };
  </script>
</head>
<body class="bg-surface text-on-surface antialiased flex flex-col min-h-screen">

  <!-- Fixed Header -->
  <header class="fixed top-0 w-full z-50 pt-safe bg-surface-container-lowest/90 backdrop-blur-xl shadow-[0_1px_8px_rgba(11,28,48,0.05)]">
    <div class="h-28 px-gutter-mobile flex flex-col justify-between py-space-xs">
      <div class="flex items-center justify-between w-full">
        <div class="flex items-center gap-space-xs">
          <img alt="Kassak Store Logo" class="h-8 w-auto object-contain" src="https://lh3.googleusercontent.com/aida/ALJJyrCto05QJQ80lMA9-pOXaItj9f_18er-WuJulF1OkHDiW4scY9yy8mu1_GBQ-5imsrMTOZNycpo6gaK4-7cH6x5aJK-mrB5SXm0g8aPNeWGDNukyOsEItq3IS4SyvotM-ZvdrXYC2BQCLWcq0o_8SoeunoixBWYapKCmfCMfXU7T1l1WLXxyBCp26VRHOqg_bL8A9EDX-BCBqR9bKSdEHjeG2E-2SFFelH3spYa8FS4"/>
          <div class="flex flex-col">
            <div class="flex items-center gap-1.5">
              <span class="font-headline-sm text-headline-sm text-on-surface font-bold leading-none">كساك</span>
              <span class="text-[11px] font-label-sm font-bold text-secondary tracking-widest uppercase">KASSAK</span>
            </div>
            <span class="font-label-sm text-label-sm text-on-surface-variant font-medium leading-none">Store Catalog</span>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <div class="hidden sm:flex items-center gap-1.5 bg-surface-container-low px-2.5 py-1 rounded-full shadow-[0_1px_3px_rgba(0,0,0,0.02)]">
            <span class="w-2 h-2 rounded-full bg-on-tertiary-container animate-pulse"></span>
            <span class="font-label-sm text-label-sm text-on-surface-variant">مفتوح للطلبات</span>
          </div>
          <button aria-label="الإشعارات" class="relative w-11 h-11 rounded-full flex items-center justify-center text-on-surface hover:bg-surface-container-high transition-colors" onclick="showToast('لا توجد إشعارات جديدة حالياً')" type="button">
            <span class="material-symbols-outlined text-[22px]">notifications</span>
            <span class="absolute top-2 left-2 w-2 h-2 rounded-full bg-secondary-container ring-2 ring-surface-container-lowest"></span>
          </button>
          <div class="w-8 h-8 rounded-full bg-primary flex items-center justify-center">
            <span class="material-symbols-outlined text-on-primary text-[18px]">person</span>
          </div>
        </div>
      </div>

      <!-- Top Role Switcher -->
      <div class="w-full flex items-center justify-between bg-surface-container-high/60 p-1 rounded-full">
        <button class="flex-1 flex items-center justify-center gap-1 py-1 rounded-full bg-surface-container-lowest shadow-[0_1px_4px_rgba(11,28,48,0.08)] text-on-surface font-label-sm text-label-sm transition-all" type="button">
          <span class="material-symbols-outlined text-[15px] text-secondary">storefront</span>
          <span>متجر الزبون</span>
        </button>
        <button class="flex-1 flex items-center justify-center gap-1 py-1 rounded-full text-on-surface-variant hover:text-on-surface font-label-sm text-label-sm transition-all" onclick="showToast('تم الانتقال إلى واجهة المحادثات')" type="button">
          <span class="material-symbols-outlined text-[15px]">chat</span>
          <span>المحادثات</span>
        </button>
        <button class="flex-1 flex items-center justify-center gap-1 py-1 rounded-full text-on-surface-variant hover:text-on-surface font-label-sm text-label-sm transition-all" onclick="showToast('تم الانتقال إلى واجهة المندوب')" type="button">
          <span class="material-symbols-outlined text-[15px]">local_shipping</span>
          <span>المندوب</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 flex flex-col w-full pt-28 pb-24 bg-surface min-h-screen">
    <div class="flex flex-col w-full pb-20">

      <!-- Role Context Bar -->
      <section class="px-gutter-mobile pt-space-xs pb-space-sm">
        <div class="bg-surface-container p-1 rounded-full flex items-center justify-between shadow-sm">
          <button class="flex-1 py-1.5 px-2 rounded-full bg-surface-container-lowest text-on-surface shadow-sm font-label-sm text-label-sm flex items-center justify-center gap-1 transition-all" type="button">
            <span>الزبون</span>
            <span class="text-xs">🛍️</span>
          </button>
          <button class="flex-1 py-1.5 px-2 rounded-full text-on-surface-variant font-label-sm text-label-sm flex items-center justify-center gap-1 transition-all opacity-80 hover:opacity-100" type="button">
            <span>المبيعات</span>
            <span class="text-xs">💬</span>
          </button>
          <button class="flex-1 py-1.5 px-2 rounded-full text-on-surface-variant font-label-sm text-label-sm flex items-center justify-center gap-1 transition-all opacity-80 hover:opacity-100" type="button">
            <span>المندوب</span>
            <span class="text-xs">🚚</span>
          </button>
        </div>
      </section>

      <!-- Search & Quick Share Bar -->
      <section class="px-gutter-mobile space-y-space-sm mb-space-sm">
        <div class="relative w-full">
          <input id="search-input" class="w-full h-12 pr-11 pl-12 rounded-xl bg-surface-container-lowest text-on-surface placeholder:text-on-surface-variant font-body-sm text-body-sm shadow-sm focus:outline-none focus:ring-0 focus:shadow-md transition-shadow" placeholder="ابحث عن أطقم سفرة، ترامس، جرانيت..." type="text"/>
          <span class="material-symbols-outlined absolute right-3.5 top-1/2 -translate-y-1/2 text-on-surface-variant text-[20px]">search</span>
          <button aria-label="تصفية النتائج" class="absolute left-3 top-1/2 -translate-y-1/2 w-7 h-7 rounded-lg bg-surface-container-low flex items-center justify-center text-on-surface-variant" type="button">
            <span class="material-symbols-outlined text-[17px]">tune</span>
          </button>
        </div>

        <!-- Quick Social Share Capsule -->
        <div class="w-full bg-surface-container-low px-3.5 py-2 rounded-xl flex items-center justify-between shadow-sm">
          <div class="flex items-center gap-2">
            <div class="w-7 h-7 rounded-full bg-secondary-container/20 flex items-center justify-center text-secondary">
              <span class="material-symbols-outlined text-[16px]">share</span>
            </div>
            <span class="font-label-sm text-label-sm text-on-surface font-semibold">مشاركة كتالوج كساك عبر واتساب أو إنستغرام</span>
          </div>
          <button class="h-7 px-3 rounded-full bg-surface-container-lowest text-secondary font-label-sm text-[11px] font-bold shadow-sm active:scale-95 transition-transform flex items-center gap-1" onclick="copyCatalogLink()" type="button">
            <span>نسخ</span>
            <span class="material-symbols-outlined text-[13px]">content_copy</span>
          </button>
        </div>
      </section>

      <!-- Horizontal Category Filters -->
      <section class="mb-space-md">
        <div id="category-filters" class="flex items-center gap-2 overflow-x-auto px-gutter-mobile no-scrollbar py-0.5">
          <button data-category="all" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-primary text-on-primary font-label-md text-label-md shadow-sm transition-colors" type="button">
            الكل (64)
          </button>
          <button data-category="أطقم السفرة" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-surface-container-lowest text-on-surface-variant hover:text-on-surface font-label-md text-label-md shadow-sm transition-colors" type="button">
            أطقم السفرة الفاخرة
          </button>
          <button data-category="أواني الطهي" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-surface-container-lowest text-on-surface-variant hover:text-on-surface font-label-md text-label-md shadow-sm transition-colors" type="button">
            أواني الطهي والجرانيت
          </button>
          <button data-category="ترامس الضيافة" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-surface-container-lowest text-on-surface-variant hover:text-on-surface font-label-md text-label-md shadow-sm transition-colors" type="button">
            ترامس القهوة والشاي
          </button>
          <button data-category="ديكورات ومفارش" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-surface-container-lowest text-on-surface-variant hover:text-on-surface font-label-md text-label-md shadow-sm transition-colors" type="button">
            ديكورات ومفارش
          </button>
          <button data-category="discount" class="cat-btn shrink-0 px-4 py-2 rounded-full bg-secondary-container/20 text-secondary font-label-md text-label-md shadow-sm flex items-center gap-1 font-bold transition-colors" type="button">
            <span>عروض التخفيض</span>
            <span class="text-xs">🏷️</span>
          </button>
        </div>
      </section>

      <!-- Featured Luxury Hero Card -->
      <section class="px-gutter-mobile mb-space-lg">
        <div class="relative overflow-hidden rounded-2xl bg-gradient-to-bl from-primary-container via-inverse-surface to-primary text-on-primary p-space-md shadow-md">
          <div class="relative z-10 flex flex-col items-start gap-space-xs max-w-[78%]">
            <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-secondary-container text-on-secondary font-label-sm text-[11px] font-bold">
              <span class="material-symbols-outlined text-[13px]">auto_awesome</span>
              <span>إصدار ملكي حصري</span>
            </span>
            <h2 class="font-headline-sm text-headline-sm font-bold text-surface-container-lowest leading-tight">
              تشكيلة البورسلين الملكي الجديدة
            </h2>
            <p class="font-body-sm text-body-sm text-surface-dim leading-snug">
              توصيل فوري داخل بنغازي وضواحيها مع الدفع الآمن عند الاستلام (د.ل) 🇱🇾
            </p>
            <button class="mt-1 px-4 py-2 rounded-full bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-md active:scale-95 transition-transform flex items-center gap-1.5" onclick="document.getElementById('catalog-grid').scrollIntoView({behavior:'smooth'})" type="button">
              <span>تصفح المجموعة</span>
              <span class="material-symbols-outlined text-[15px]">arrow_back</span>
            </button>
          </div>
          <!-- Decorative Backdrop Graphic Pattern -->
          <div class="absolute -left-6 -bottom-6 w-36 h-36 rounded-full bg-secondary-container/25 blur-xl pointer-events-none"></div>
          <div class="absolute left-2 -bottom-2 w-28 h-28 opacity-40 pointer-events-none">
            <svg class="w-full h-full text-surface-container-lowest" fill="currentColor" viewBox="0 0 100 100">
              <circle cx="50" cy="50" fill="none" r="40" stroke="currentColor" stroke-dasharray="4 3" stroke-width="2"></circle>
              <circle cx="50" cy="50" fill="none" r="30" stroke="currentColor" stroke-width="1.5"></circle>
              <circle cx="50" cy="50" fill="none" r="18" stroke="currentColor" stroke-width="1"></circle>
            </svg>
          </div>
        </div>
      </section>

      <!-- Product Catalog Grid (2 columns on mobile) -->
      <section id="catalog-grid" class="px-gutter-mobile mb-space-lg">
        <div class="flex items-center justify-between mb-space-sm">
          <div class="flex items-center gap-1.5">
            <span class="font-headline-sm text-headline-sm text-on-surface font-bold">المنتجات المختارة</span>
            <span id="products-count" class="font-label-sm text-label-sm text-on-surface-variant font-medium">(6 منتجات)</span>
          </div>
          <div class="flex items-center gap-1 text-secondary font-label-sm text-label-sm font-bold">
            <span>الأحدث أولاً</span>
            <span class="material-symbols-outlined text-[16px]">expand_more</span>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">

          <!-- Product Card 1 -->
          <article data-cat="أطقم السفرة" data-discount="true" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden">
                <img alt="طقم سفرة بورسلين ملكي مذهب 64 قطعة" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDRwMoN0gfqXTYUfr6bTs4r8YmsLGB2XNocpsoRMMqezfo9Syjv4vRCOe5C6nf8o_CwJC6TJy--OBRKLluWxC32dw317TpS10tO21YrXBTwdmdi5fJLWYMpUqiHJjrJffZv2Vi-f4Q1vZbibkohw738iGMFlH3tJSl2mfhwqqTHGKMRQf1ihJgyK-dLmlc4VuLUNbgq5_wXfW86rGjZJBVTVrTlx0nfUdP54P1R-Q8"/>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-secondary-container text-on-secondary font-label-sm text-[10px] font-bold shadow-sm">
                  الأكثر طلباً 🔥
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">أطقم السفرة</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  طقم سفرة بورسلين ملكي مذهب 64 قطعة
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-error animate-pulse"></span>
                  <span class="font-label-sm text-[10px] text-error font-semibold">متوفر 4 أطقم فقط</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline justify-between">
                <div class="flex items-baseline gap-1">
                  <span class="font-price-card text-price-card font-bold text-on-surface">480</span>
                  <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
                </div>
                <span class="font-label-sm text-[11px] text-on-surface-variant line-through opacity-70">560 د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

          <!-- Product Card 2 -->
          <article data-cat="أواني الطهي" data-discount="false" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden">
                <img alt="طقم قدور جرانيت تركي غير لاصق 9 قطع" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDNhojSHFY-dwLI4C-M8IBaVXY-o4gsQk8OnJXydxtBbbDjyGFctBf37p-7af1qgg9KdPVZfCJ-LhqyeD4iT6eCSU8spgRiOBAuLB22h0WrhguCvwpBjtVQ6mZuvu14fMoUxu4zMdzxA3FhhS99sTiUD6wrFR4eykaj_NJcb0UZ12dPBvlriUVpEm4WuZi4o8v98cajUVboaA08qYQYiaUUqCFYSJWnYd4LHetiubQ"/>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-surface-container-high text-on-surface font-label-sm text-[10px] font-bold shadow-sm">
                  جودة أصلية 💯
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">أواني الطهي</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  طقم قدور جرانيت تركي غير لاصق 9 قطع
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-on-tertiary-container"></span>
                  <span class="font-label-sm text-[10px] text-on-tertiary-container font-semibold">متوفر بالمخزن</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline gap-1">
                <span class="font-price-card text-price-card font-bold text-on-surface">320</span>
                <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

          <!-- Product Card 3 (مستكمل) -->
          <article data-cat="ترامس الضيافة" data-discount="true" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden flex items-center justify-center">
                <span class="material-symbols-outlined text-[64px] text-secondary/70 group-hover:scale-110 transition-transform duration-300">coffee_maker</span>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-secondary-container text-on-secondary font-label-sm text-[10px] font-bold shadow-sm">
                  عرض خاص ✨
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">ترامس الضيافة</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  طقم ترامس قهوة وشاي حراري مذهب قطعتين
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-on-tertiary-container"></span>
                  <span class="font-label-sm text-[10px] text-on-tertiary-container font-semibold">حفظ حرارة 24 ساعة</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline justify-between">
                <div class="flex items-baseline gap-1">
                  <span class="font-price-card text-price-card font-bold text-on-surface">185</span>
                  <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
                </div>
                <span class="font-label-sm text-[11px] text-on-surface-variant line-through opacity-70">220 د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

          <!-- Product Card 4 -->
          <article data-cat="ديكورات ومفارش" data-discount="false" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden flex items-center justify-center">
                <span class="material-symbols-outlined text-[64px] text-primary-container/60 group-hover:scale-110 transition-transform duration-300">room_service</span>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-surface-container-high text-on-surface font-label-sm text-[10px] font-bold shadow-sm">
                  وصل حديثاً 🆕
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">ديكورات ومفارش</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  طقم صواني تقديم مرايا كريستال إيطالي 3 قطع
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-on-tertiary-container"></span>
                  <span class="font-label-sm text-[10px] text-on-tertiary-container font-semibold">متوفر بالمخزن</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline gap-1">
                <span class="font-price-card text-price-card font-bold text-on-surface">210</span>
                <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

          <!-- Product Card 5 -->
          <article data-cat="ترامس الضيافة" data-discount="true" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden flex items-center justify-center">
                <span class="material-symbols-outlined text-[64px] text-secondary/70 group-hover:scale-110 transition-transform duration-300">local_cafe</span>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-error-container text-on-error-container font-label-sm text-[10px] font-bold shadow-sm">
                  خصم 15%
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">ترامس الضيافة</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  طقم فناجين قهوة عربية فاخرة مع مبخرة 12 قطعة
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-error animate-pulse"></span>
                  <span class="font-label-sm text-[10px] text-error font-semibold">كمية محدودة</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline justify-between">
                <div class="flex items-baseline gap-1">
                  <span class="font-price-card text-price-card font-bold text-on-surface">145</span>
                  <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
                </div>
                <span class="font-label-sm text-[11px] text-on-surface-variant line-through opacity-70">170 د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

          <!-- Product Card 6 -->
          <article data-cat="أطقم السفرة" data-discount="false" class="product-card bg-surface-container-lowest rounded-xl overflow-hidden shadow-sm flex flex-col justify-between group">
            <div>
              <div class="relative w-full aspect-square bg-surface-container-low overflow-hidden flex items-center justify-center">
                <span class="material-symbols-outlined text-[64px] text-primary-container/60 group-hover:scale-110 transition-transform duration-300">restaurant</span>
                <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full bg-surface-container-high text-on-surface font-label-sm text-[10px] font-bold shadow-sm">
                  ستانلس 304
                </span>
                <button aria-label="أضف للمفضلة" class="fav-btn absolute top-2 left-2 w-7 h-7 rounded-full bg-surface-container-lowest/80 backdrop-blur-sm flex items-center justify-center text-on-surface-variant hover:text-error transition-colors" type="button">
                  <span class="material-symbols-outlined text-[16px]">favorite</span>
                </button>
              </div>
              <div class="p-2.5 flex flex-col gap-1">
                <span class="font-label-sm text-[11px] text-on-surface-variant">أطقم السفرة</span>
                <h3 class="font-label-md text-label-md text-on-surface font-bold line-clamp-2 leading-tight">
                  شنطة ملاعق وشوك ملكية مذهبة 30 قطعة
                </h3>
                <div class="flex items-center gap-1 mt-0.5">
                  <span class="w-1.5 h-1.5 rounded-full bg-on-tertiary-container"></span>
                  <span class="font-label-sm text-[10px] text-on-tertiary-container font-semibold">ضمان ضد الصدأ</span>
                </div>
              </div>
            </div>
            <div class="p-2.5 pt-0 flex flex-col gap-2">
              <div class="flex items-baseline gap-1">
                <span class="font-price-card text-price-card font-bold text-on-surface">160</span>
                <span class="font-label-sm text-[11px] font-bold text-secondary">د.ل</span>
              </div>
              <button class="w-full py-2 px-2 rounded-lg bg-gradient-to-r from-secondary-container to-secondary text-on-secondary font-label-md text-label-md font-bold shadow-sm active:scale-95 transition-all flex items-center justify-center gap-1" onclick="addToCartAnimation(this)" type="button">
                <span class="material-symbols-outlined text-[16px]">add_shopping_cart</span>
                <span>أضف للسلة</span>
              </button>
            </div>
          </article>

        </div>
      </section>

    </div>
  </main>

  <!-- Fixed Bottom Mobile Tab Navigation -->
  <nav class="fixed bottom-0 w-full z-50 pb-safe bg-surface-container-lowest/95 backdrop-blur-xl shadow-[0_-2px_12px_rgba(11,28,48,0.06)]">
    <div class="h-16 px-4 flex items-center justify-around">
      <button class="flex flex-col items-center justify-center gap-0.5 text-secondary font-label-sm text-[11px] font-bold" type="button">
        <span class="material-symbols-outlined text-[24px]">home</span>
        <span>الرئيسية</span>
      </button>
      <button class="flex flex-col items-center justify-center gap-0.5 text-on-surface-variant hover:text-on-surface font-label-sm text-[11px]" type="button">
        <span class="material-symbols-outlined text-[24px]">grid_view</span>
        <span>الأقسام</span>
      </button>
      <button class="relative flex flex-col items-center justify-center gap-0.5 text-on-surface-variant hover:text-on-surface font-label-sm text-[11px]" onclick="showToast('محتويات السلة: ' + cartCount + ' منتجات')" type="button">
        <span class="material-symbols-outlined text-[24px]">shopping_bag</span>
        <span>السلة</span>
        <span id="cart-badge" class="hidden absolute -top-1 right-0 min-w-[18px] h-[18px] px-1 rounded-full bg-secondary-container text-on-secondary text-[10px] font-bold flex items-center justify-center">0</span>
      </button>
      <button class="flex flex-col items-center justify-center gap-0.5 text-on-surface-variant hover:text-on-surface font-label-sm text-[11px]" type="button">
        <span class="material-symbols-outlined text-[24px]">favorite</span>
        <span>المفضلة</span>
      </button>
      <button class="flex flex-col items-center justify-center gap-0.5 text-on-surface-variant hover:text-on-surface font-label-sm text-[11px]" type="button">
        <span class="material-symbols-outlined text-[24px]">receipt_long</span>
        <span>طلباتي</span>
      </button>
    </div>
  </nav>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-full bg-inverse-surface text-inverse-on-surface font-label-sm text-label-sm shadow-lg opacity-0 pointer-events-none transition-all duration-300 whitespace-nowrap"></div>

  <script>
    let cartCount = 0;

    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-2');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-2');
      }, 2200);
    }

    function addToCartAnimation(btn) {
      cartCount++;
      const badge = document.getElementById('cart-badge');
      badge.textContent = cartCount;
      badge.classList.remove('hidden');

      const originalHTML = btn.innerHTML;
      btn.innerHTML = '<span class="material-symbols-outlined text-[16px]">check</span><span>تمت الإضافة</span>';
      btn.classList.add('opacity-90');
      showToast('تمت إضافة المنتج إلى السلة بنجاح 🛍️');

      setTimeout(() => {
        btn.innerHTML = originalHTML;
        btn.classList.remove('opacity-90');
      }, 1100);
    }

    function copyCatalogLink() {
      navigator.clipboard?.writeText(window.location.href).catch(() => {});
      showToast('تم نسخ رابط كتالوج كساك بنجاح ✅');
    }

    // Favorite toggle
    document.querySelectorAll('.fav-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const isFav = btn.classList.toggle('text-error');
        btn.classList.toggle('text-on-surface-variant', !isFav);
        showToast(isFav ? 'تمت الإضافة للمفضلة ❤️' : 'تمت الإزالة من المفضلة');
      });
    });

    // Category filter & Search
    const cards = document.querySelectorAll('.product-card');
    const countLabel = document.getElementById('products-count');
    let activeCategory = 'all';

    function filterProducts() {
      const query = document.getElementById('search-input').value.trim().toLowerCase();
      let visible = 0;
      cards.forEach(card => {
        const cat = card.dataset.cat;
        const isDiscount = card.dataset.discount === 'true';
        const text = card.innerText.toLowerCase();
        const matchCat = activeCategory === 'all' || (activeCategory === 'discount' ? isDiscount : cat === activeCategory);
        const matchQuery = !query || text.includes(query);
        const show = matchCat && matchQuery;
        card.classList.toggle('hidden', !show);
        if (show) visible++;
      });
      countLabel.textContent = `(${visible} ${visible === 1 ? 'منتج' : 'منتجات'})`;
    }

    document.querySelectorAll('.cat-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        activeCategory = btn.dataset.category;
        document.querySelectorAll('.cat-btn').forEach(b => {
          b.classList.remove('bg-primary', 'text-on-primary');
          if (b.dataset.category !== 'discount') {
            b.classList.add('bg-surface-container-lowest', 'text-on-surface-variant');
          }
        });
        btn.classList.remove('bg-surface-container-lowest', 'text-on-surface-variant');
        btn.classList.add('bg-primary', 'text-on-primary');
        filterProducts();
      });
    });

    document.getElementById('search-input').addEventListener('input', filterProducts);
  </script>
</body>
</html>
