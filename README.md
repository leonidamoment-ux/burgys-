<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Burgys Libreville | Smash Burgers, Mascotte &amp; Soirées DJ (@burgys.gabon)</title>
  <meta name="description" content="Burgys à Libreville (Louis, Glass, Akanda) : smash burgers saisis à la flamme, brioche au sésame dorée, mascotte officielle, soirées DJ et commande en ligne." />
  <meta property="og:title" content="Burgys Libreville | Smash Burgers &amp; Soirées DJ" />
  <meta property="og:description" content="Commandez vos smash burgers frais à Libreville avec livraison par quartier, Airtel Money, Moov Money et suivi en direct." />
  <meta property="og:type" content="restaurant" />
  <meta name="theme-color" content="#E32219" />

  <!-- Custom Burgys Red Circle Favicon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='48' fill='%23E32219'/%3E%3Ctext x='50' y='62' text-anchor='middle' fill='%23FFFFFF' font-family='Georgia, serif' font-weight='900' font-style='italic' font-size='32'%3EBurgys%3C/text%3E%3C/svg%3E" />

  <!-- Structured Restaurant JSON-LD Schema for Local Libreville SEO -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Restaurant",
    "name": "Burgys Libreville",
    "servesCuisine": ["Burgers", "Smash Burgers", "Fast Casual"],
    "priceRange": "FCFA",
    "telephone": "+241074001122",
    "email": "contact@burgysgabon.ga",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Carrefour Louis, Boulevard Triomphal",
      "addressLocality": "Libreville",
      "addressCountry": "GA"
    },
    "openingHours": "Mo-Su 11:30-23:30"
  }
  </script>

  <!-- Editorial & Geometric Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,600;0,9..144,700;0,9..144,800;1,9..144,700;1,9..144,800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            burgys: {
              red: '#E32219',
              redDark: '#B81810',
              cream: '#FAF6F0',
              sand: '#F2E9DC',
              ink: '#141210',
              obsidian: '#0C0A09',
              amber: '#D97706',
              cheddar: '#F59E0B',
              lettuce: '#16A34A'
            }
          },
          fontFamily: {
            display: ['Fraunces', 'Georgia', 'serif'],
            sans: ['Plus Jakarta Sans', 'system-ui', 'sans-serif']
          }
        }
      }
    };
  </script>

  <style>
    :root {
      --burgys-red: #E32219;
      --burgys-cream: #FAF6F0;
      --burgys-ink: #141210;
      --burgys-obsidian: #0C0A09;
      --burgys-amber: #D97706;
    }

    html, body {
      max-width: 100%;
      overflow-x: hidden;
      background-color: var(--burgys-cream);
      color: var(--burgys-ink);
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* Architectural 6px Rectangular Buttons (Strictly no pill shapes) */
    .btn-arch {
      border-radius: 6px;
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .btn-arch:active {
      transform: scale(0.97);
    }

    /* 1. 3D Perspective Card Tilt + Specular Sheen */
    .tilt-card {
      transform-style: preserve-3d;
      transition: transform 0.26s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.26s ease;
      will-change: transform;
      position: relative;
      overflow: hidden;
    }
    .tilt-sheen {
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(255, 255, 255, 0.28), transparent 60%);
      opacity: 0;
      transition: opacity 0.22s ease;
      z-index: 10;
    }
    .tilt-card:hover .tilt-sheen {
      opacity: 1;
    }

    /* 2. Number Pop-In Spring */
    @keyframes numberPop {
      0% { transform: scale(0.6) translateY(5px); opacity: 0.25; }
      65% { transform: scale(1.18) translateY(-2px); opacity: 1; }
      100% { transform: scale(1) translateY(0); opacity: 1; }
    }
    .num-pop {
      display: inline-block;
      animation: numberPop 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* 3. Button Text State Swaps */
    .swap-label-wrap {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }
    .swap-text-primary, .swap-text-secondary {
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;
    }
    .swap-text-secondary {
      position: absolute;
      transform: translateY(125%);
      opacity: 0;
    }
    .is-swapped .swap-text-primary {
      transform: translateY(-125%);
      opacity: 0;
    }
    .is-swapped .swap-text-secondary {
      transform: translateY(0);
      opacity: 1;
    }

    /* 5. Gooey Filter Bar */
    .gooey-bar {
      filter: url('#burgys-gooey-filter');
    }

    /* 6. Icon Swap */
    .icon-swap {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .icon-swap svg {
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
    }
    .icon-swap .icon-b {
      position: absolute;
      opacity: 0;
      transform: rotate(-75deg) scale(0.55);
    }
    .icon-swap.active .icon-a {
      opacity: 0;
      transform: rotate(75deg) scale(0.55);
    }
    .icon-swap.active .icon-b {
      opacity: 1;
      transform: rotate(0deg) scale(1);
    }

    /* 7 & 20. Self-Drawing Checkmark & Notify Checkbox */
    .draw-check-path {
      stroke-dasharray: 28;
      stroke-dashoffset: 28;
      transition: stroke-dashoffset 0.42s cubic-bezier(0.22, 1, 0.36, 1) 0.05s;
    }
    .checked-state .draw-check-path,
    input:checked + .custom-check-box .draw-check-path {
      stroke-dashoffset: 0;
    }
    .custom-check-box {
      transition: background-color 0.2s ease, border-color 0.2s ease, transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    input:checked + .custom-check-box {
      background-color: #E32219;
      border-color: #E32219;
      transform: scale(1.06);
    }

    /* 8. Kitchen Crew Avatar Group Hover */
    .crew-avatar {
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), margin-left 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .crew-group:hover .crew-avatar + .crew-avatar {
      margin-left: 0.45rem;
    }
    .crew-avatar:hover {
      transform: translateY(-6px) scale(1.08);
      z-index: 20;
    }

    /* 9. Card Stack Hover Lift */
    .stack-deck {
      position: relative;
      min-height: 230px;
    }
    .stack-layer {
      transition: transform 0.36s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.32s ease;
    }
    .stack-back-2 {
      transform: translateY(14px) scale(0.93) rotate(-2deg);
    }
    .stack-back-1 {
      transform: translateY(7px) scale(0.965) rotate(1.5deg);
    }
    .stack-deck:hover .stack-back-2 {
      transform: translate(-12px, 24px) scale(0.94) rotate(-4.5deg);
    }
    .stack-deck:hover .stack-back-1 {
      transform: translate(12px, 14px) scale(0.97) rotate(3.5deg);
    }
    .stack-deck:hover .stack-front {
      transform: translateY(-6px);
    }

    /* 10. Error State Horizontal Shake */
    @keyframes fieldShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-7px); }
      40% { transform: translateX(7px); }
      60% { transform: translateX(-4px); }
      80% { transform: translateX(4px); }
    }
    .shake-invalid {
      animation: fieldShake 0.36s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
      border-color: #E32219 !important;
    }

    /* 11. Search Input Dissolve */
    .input-dissolve {
      transition: opacity 0.2s ease, filter 0.2s ease;
    }
    .input-dissolving {
      opacity: 0;
      filter: blur(4px);
    }

    /* 12. Shimmering Skeleton Loader */
    @keyframes skeletonSweep {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }
    .skeleton-bone {
      background: linear-gradient(90deg, #EDE3D5 25%, #F9F3EA 50%, #EDE3D5 75%);
      background-size: 200% 100%;
      animation: skeletonSweep 1.25s ease-in-out infinite;
    }

    /* 13. Masked Upward Hero Headline Reveal */
    .mask-line {
      overflow: hidden;
      display: block;
    }
    .mask-line-inner {
      display: block;
      transform: translateY(108%);
      opacity: 0;
      transition: transform 0.72s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.55s ease;
    }
    .hero-revealed .mask-line-inner {
      transform: translateY(0);
      opacity: 1;
    }

    /* 14. Metallic Shimmer Text Sweep */
    @keyframes badgeShimmer {
      0% { background-position: 0% 50%; }
      100% { background-position: 200% 50%; }
    }
    .shimmer-badge-text {
      background: linear-gradient(90deg, #141210 0%, #E32219 42%, #D97706 54%, #141210 100%);
      background-size: 200% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: badgeShimmer 4.2s linear infinite;
    }

    /* 15. Organic Breathing Aura behind Studio Burger Stage */
    @keyframes studioAuraPulse {
      0%, 100% { transform: scale(1) rotate(0deg); opacity: 0.68; }
      50% { transform: scale(1.06) rotate(4deg); opacity: 0.95; }
    }
    .studio-burger-aura {
      background: radial-gradient(circle at 50% 48%, rgba(217, 119, 6, 0.32), rgba(227, 34, 25, 0.16) 48%, transparent 72%);
      animation: studioAuraPulse 6s ease-in-out infinite;
    }

    /* 16. Dropdown Menu Morph */
    .morph-dropdown {
      transform-origin: top right;
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.18s ease, visibility 0.18s;
      transform: scale(0.9) translateY(-6px);
      opacity: 0;
      visibility: hidden;
    }
    .morph-dropdown.open {
      transform: scale(1) translateY(0);
      opacity: 1;
      visibility: visible;
    }

    /* 17. Slide-In Toast */
    .toast-slide {
      transition: transform 0.32s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.24s ease;
      transform: translateY(20px) scale(0.96);
      opacity: 0;
      pointer-events: none;
    }
    .toast-slide.visible {
      transform: translateY(0) scale(1);
      opacity: 1;
      pointer-events: auto;
    }

    /* 18. Spring Heart Animation */
    @keyframes heartSpring {
      0% { transform: scale(1); }
      35% { transform: scale(1.38); }
      70% { transform: scale(0.88); }
      100% { transform: scale(1); }
    }
    .heart-spring {
      animation: heartSpring 0.36s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* 19. Learn More Arrow Glide */
    .arrow-glide-link .glide-arrow {
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .arrow-glide-link:hover .glide-arrow {
      transform: translateX(5px);
    }

    /* Mascot Gentle Groove */
    @keyframes mascotGroove {
      0%, 100% { transform: translateY(0) rotate(-1.2deg); }
      50% { transform: translateY(-6px) rotate(1.8deg); }
    }
    .mascot-dance {
      animation: mascotGroove 3.2s ease-in-out infinite;
    }

    /* Custom Range Slider for Exploded Burger Scrub */
    input[type="range"].burger-scrub {
      -webkit-appearance: none;
      appearance: none;
      background: rgba(255,255,255,0.16);
      height: 5px;
      border-radius: 3px;
    }
    input[type="range"].burger-scrub::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 4px;
      background: #F59E0B;
      cursor: pointer;
      border: 2px solid #0C0A09;
    }

    /* 80mm Receipt Print Styles */
    @media print {
      body * { visibility: hidden !important; }
      #receipt-print-zone, #receipt-print-zone * { visibility: visible !important; }
      #receipt-print-zone {
        position: fixed !important;
        left: 0 !important;
        top: 0 !important;
        width: 80mm !important;
        background: #FFFFFF !important;
        color: #000000 !important;
        padding: 8px !important;
      }
    }
  </style>
</head>
<body class="bg-burgys-cream text-burgys-ink selection:bg-burgys-red selection:text-white">

  <!-- Hidden SVG Gooey Filter (#5) -->
  <svg class="hidden" aria-hidden="true">
    <defs>
      <filter id="burgys-gooey-filter">
        <feGaussianBlur in="SourceGraphic" stdDeviation="4" result="blur" />
        <feColorMatrix in="blur" mode="matrix" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 18 -7" result="goo" />
        <feComposite in="SourceGraphic" in2="goo" operator="atop" />
      </filter>
    </defs>
  </svg>

  <!-- #4 Confetti Celebration Canvas -->
  <canvas id="confetti-canvas" class="fixed inset-0 pointer-events-none z-50 w-full h-full"></canvas>

  <!-- Kitchen Pause Alert Banner (Toggled by Manager in Admin) -->
  <div id="kitchen-paused-banner" class="hidden bg-burgys-ink text-amber-300 text-xs sm:text-sm font-bold text-center py-2.5 px-4 border-b border-amber-500/30">
    <span data-i18n="kitchen_paused_msg">Affluence exceptionnelle au grill : les commandes en ligne sont momentanément en pause.</span>
  </div>

  <!-- ==================== STICKY EDITORIAL HEADER ==================== -->
  <header class="sticky top-0 z-40 bg-burgys-cream/95 backdrop-blur-md border-b border-stone-200/90">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-2 sm:gap-4">

      <!-- Authentic Red Circle Logo (#E32219) -->
      <a href="#top" id="brand-logo-link" class="flex items-center gap-2.5 sm:gap-3 group focus:outline-none shrink-0" aria-label="Burgys Libreville Accueil">
        <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-burgys-red flex items-center justify-center shadow-sm transition-transform duration-300 group-hover:scale-105">
          <svg viewBox="0 0 140 52" class="w-10 sm:w-11 h-auto" aria-hidden="true">
            <text x="70" y="36" text-anchor="middle" fill="#FFFFFF" font-family="Fraunces, Georgia, serif" font-weight="800" font-style="italic" font-size="33" letter-spacing="-0.8">Burgys</text>
          </svg>
        </div>
        <div class="leading-tight">
          <span class="font-display font-extrabold italic text-xl sm:text-2xl tracking-tight text-burgys-ink block">Burgys</span>
          <span class="text-[10px] sm:text-[11px] font-bold uppercase tracking-widest text-stone-600 block">Libreville · @burgys.gabon</span>
        </div>
      </a>

      <!-- Desktop Navigation -->
      <nav class="hidden lg:flex items-center gap-6 text-sm font-bold text-stone-800" aria-label="Navigation Principale">
        <a href="#menu-section" class="hover:text-burgys-red transition-colors py-1" data-i18n="nav_menu">La Carte</a>
        <a href="#mascot-section" class="hover:text-burgys-red transition-colors py-1" data-i18n="nav_mascot">Mascotte &amp; DJ</a>
        <a href="#locations-section" class="hover:text-burgys-red transition-colors py-1" data-i18n="nav_locations">Comptoirs</a>
        <a href="#catering-section" class="hover:text-burgys-red transition-colors py-1" data-i18n="nav_catering">Traiteur</a>
      </nav>

      <!-- Header Right Controls -->
      <div class="flex items-center gap-1.5 sm:gap-2.5">

        <!-- #16 Dropdown Menu Morph: Trilingual Switcher (FR / EN / FANG) -->
        <div class="relative" id="lang-dropdown-root">
          <button
            type="button"
            id="lang-trigger-btn"
            aria-expanded="false"
            aria-haspopup="listbox"
            class="btn-arch inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 text-xs font-extrabold uppercase tracking-wider border border-stone-300 bg-white hover:border-burgys-ink text-burgys-ink cursor-pointer"
          >
            <svg class="w-3.5 h-3.5 text-burgys-red shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
            </svg>
            <span id="current-lang-badge">FR</span>
            <svg class="w-3 h-3 text-stone-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path d="M6 9l6 6 6-6"/>
            </svg>
          </button>

          <div
            id="lang-morph-menu"
            role="listbox"
            class="morph-dropdown absolute right-0 mt-2 w-44 bg-white border border-stone-200 rounded-md shadow-xl p-1.5 z-50"
          >
            <button type="button" data-lang="fr" class="lang-option w-full flex items-center justify-between px-3 py-2 text-left text-xs font-bold rounded bg-burgys-sand text-burgys-red cursor-pointer">
              <span>Français</span>
              <span class="text-[10px]">FR</span>
            </button>
            <button type="button" data-lang="en" class="lang-option w-full flex items-center justify-between px-3 py-2 text-left text-xs font-bold rounded hover:bg-burgys-sand text-burgys-ink cursor-pointer mt-0.5">
              <span>English</span>
              <span class="text-[10px]">EN</span>
            </button>
            <button type="button" data-lang="fang" class="lang-option w-full flex items-center justify-between px-3 py-2 text-left text-xs font-bold rounded hover:bg-burgys-sand text-burgys-ink cursor-pointer mt-0.5">
              <span>Fang (Gabon)</span>
              <span class="text-[10px]">FANG</span>
            </button>
          </div>
        </div>

        <!-- Customer Account & Loyalty Button -->
        <button
          type="button"
          id="open-account-btn"
          class="btn-arch inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 text-xs font-bold border border-stone-300 bg-white hover:border-burgys-ink text-burgys-ink cursor-pointer"
        >
          <svg class="w-3.5 h-3.5 text-burgys-red shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
            <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/>
          </svg>
          <span id="header-account-label" class="hidden sm:inline" data-i18n="btn_account">Mon Compte</span>
        </button>

        <!-- Manager Admin Portal Button -->
        <button
          type="button"
          id="open-admin-btn"
          class="btn-arch hidden md:inline-flex items-center gap-1.5 px-3 py-2 text-xs font-bold border border-stone-300 bg-burgys-sand hover:border-burgys-ink text-burgys-ink cursor-pointer"
        >
          <svg class="w-3.5 h-3.5 text-burgys-amber shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
            <rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/>
          </svg>
          <span data-i18n="btn_manager">Gérant</span>
        </button>

        <!-- Order Bag Button (#2 Number Pop-In) -->
        <button
          type="button"
          id="open-cart-btn"
          class="btn-arch inline-flex items-center gap-2 px-3 sm:px-4 py-2 text-xs sm:text-sm font-extrabold bg-burgys-ink hover:bg-burgys-red text-white shadow-sm cursor-pointer"
          aria-label="Ouvrir le panier"
        >
          <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
            <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/>
          </svg>
          <span class="hidden sm:inline" data-i18n="btn_bag">Panier</span>
          <span id="header-cart-count" class="bg-amber-400 text-burgys-ink font-extrabold text-xs px-1.5 py-0.5 rounded">0</span>
        </button>

        <!-- Mobile Menu Button (#6 Icon Swap) -->
        <button
          type="button"
          id="mobile-menu-btn"
          aria-expanded="false"
          aria-label="Menu mobile"
          class="lg:hidden btn-arch p-2 border border-stone-300 bg-white text-burgys-ink cursor-pointer"
        >
          <span id="mobile-menu-icon" class="icon-swap w-5 h-5">
            <svg class="icon-a w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
              <line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/>
            </svg>
            <svg class="icon-b w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
              <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </span>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-nav-drawer" class="hidden lg:hidden bg-white border-t border-stone-200 px-4 py-4 space-y-1.5">
      <a href="#menu-section" class="mobile-nav-link block py-2.5 px-3 rounded font-bold text-sm hover:bg-burgys-sand" data-i18n="nav_menu">La Carte</a>
      <a href="#mascot-section" class="mobile-nav-link block py-2.5 px-3 rounded font-bold text-sm hover:bg-burgys-sand" data-i18n="nav_mascot">Mascotte &amp; DJ</a>
      <a href="#locations-section" class="mobile-nav-link block py-2.5 px-3 rounded font-bold text-sm hover:bg-burgys-sand" data-i18n="nav_locations">Comptoirs</a>
      <a href="#catering-section" class="mobile-nav-link block py-2.5 px-3 rounded font-bold text-sm hover:bg-burgys-sand" data-i18n="nav_catering">Traiteur</a>
      <div class="pt-2 border-t border-stone-100 grid grid-cols-2 gap-2">
        <button type="button" id="mobile-account-trigger" class="btn-arch py-2.5 px-3 bg-burgys-sand font-bold text-xs text-burgys-ink text-center cursor-pointer" data-i18n="btn_account">Mon Compte</button>
        <button type="button" id="mobile-admin-trigger" class="btn-arch py-2.5 px-3 bg-burgys-ink font-bold text-xs text-white text-center cursor-pointer" data-i18n="btn_manager">Gérant</button>
      </div>
    </div>
  </header>

  <!-- ==================== HERO + STUDIO PHOTOREALISTIC EXPLODED BURGER STAGE ==================== -->
  <main id="top">
    <section class="relative pt-8 pb-14 sm:pt-12 sm:pb-20 border-b border-stone-200/90 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">

          <!-- Left Editorial Typography (#13 Masked Headline Reveal + #14 Shimmer Text) -->
          <div id="hero-copy-block" class="lg:col-span-5 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded bg-burgys-sand border border-stone-300/80">
              <span class="w-2 h-2 rounded-full bg-burgys-red"></span>
              <span class="text-xs font-extrabold uppercase tracking-wider shimmer-badge-text" data-i18n="hero_eyebrow">
                Libreville · @burgys.gabon
              </span>
            </div>

            <h1 class="font-display font-extrabold text-4xl sm:text-5xl xl:text-[54px] tracking-tight text-burgys-ink leading-[1.06]">
              <span class="mask-line"><span class="mask-line-inner" data-i18n="hero_title_1">Le vrai smash burger,</span></span>
              <span class="mask-line"><span class="mask-line-inner text-burgys-red italic" data-i18n="hero_title_2">saisi à la flamme.</span></span>
            </h1>

            <p class="text-base sm:text-lg text-stone-700 leading-relaxed" data-i18n="hero_subtitle">
              Brioche au sésame dorée au beurre, double steak de bœuf caramélisé, cheddar affiné fondant, oignon rouge croquant et sauce secrète Burgys.
            </p>

            <!-- Primary CTA + #19 Learn More Arrow Glide -->
            <div class="flex flex-wrap items-center gap-3.5 pt-1">
              <a href="#menu-section" class="btn-arch inline-flex items-center gap-2.5 px-6 py-3.5 bg-burgys-red hover:bg-burgys-redDark text-white font-extrabold text-sm sm:text-base shadow-md">
                <span data-i18n="hero_cta_order">Commander maintenant</span>
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <path d="M5 12h14M13 6l6 6-6 6"/>
                </svg>
              </a>

              <button type="button" id="hero-track-shortcut" class="arrow-glide-link inline-flex items-center gap-1.5 px-3 py-3 text-sm font-bold text-burgys-ink hover:text-burgys-red transition-colors cursor-pointer">
                <span data-i18n="hero_cta_track">Suivre ma commande</span>
                <svg class="glide-arrow w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
                  <path d="M5 12h14M13 6l6 6-6 6"/>
                </svg>
              </button>
            </div>

            <!-- Craft Specs Bar -->
            <div class="pt-4 border-t border-stone-200 grid grid-cols-3 gap-4 text-xs sm:text-sm">
              <div>
                <span class="block font-display font-extrabold text-base sm:text-lg text-burgys-ink">9 Couches</span>
                <span class="text-stone-600" data-i18n="spec_1">Ingrédients frais du jour</span>
              </div>
              <div>
                <span class="block font-display font-extrabold text-base sm:text-lg text-burgys-ink">Airtel / Moov</span>
                <span class="text-stone-600" data-i18n="spec_2">Mobile Money &amp; Cash</span>
              </div>
              <div>
                <span class="block font-display font-extrabold text-base sm:text-lg text-burgys-ink">8 Quartiers</span>
                <span class="text-stone-600" data-i18n="spec_3">Livraison rapide Libreville</span>
              </div>
            </div>
          </div>

          <!-- Right Studio-Lit Photorealistic 9-Layer Exploded Burger Stage (From video_1.mov) -->
          <div class="lg:col-span-7">
            <div class="relative rounded-xl bg-burgys-obsidian border border-stone-800 shadow-2xl overflow-hidden">
              <!-- #15 Organic Ambient Studio Spotlight Aura -->
              <div class="studio-burger-aura absolute inset-0 pointer-events-none"></div>

              <!-- Studio Top Control Bar -->
              <div class="relative z-20 flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-white/10 bg-black/50 backdrop-blur-sm">
                <div class="flex items-center gap-2.5">
                  <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                  <span class="text-[11px] sm:text-xs font-bold text-stone-200" data-i18n="stage_hint">Glissez verticalement ou cliquez pour éclater</span>
                </div>

                <div class="flex items-center gap-2">
                  <!-- Exploded View Toggle -->
                  <button
                    type="button"
                    id="toggle-explode-btn"
                    aria-pressed="false"
                    class="btn-arch inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-extrabold bg-amber-400 hover:bg-amber-300 text-burgys-ink cursor-pointer"
                  >
                    <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                      <path d="M12 2v6M12 16v6M4.93 4.93l4.24 4.24M14.83 14.83l4.24 4.24M2 12h6M16 12h6"/>
                    </svg>
                    <span id="explode-btn-label" data-i18n="btn_explode">Vue Éclatée</span>
                  </button>

                  <!-- Quick Order Signature Burger -->
                  <button
                    type="button"
                    id="hero-quick-add-btn"
                    class="btn-arch px-3 py-1.5 text-xs font-extrabold bg-burgys-red hover:bg-burgys-redDark text-white cursor-pointer"
                    data-i18n="btn_add_signature"
                  >
                    + Double Burgys (5 500 FCFA)
                  </button>
                </div>
              </div>

              <!-- 60fps High-DPI Studio Food Photography Canvas + Architectural SVG Leader Lines -->
              <div id="studio-burger-container" class="relative w-full h-[430px] sm:h-[510px] select-none cursor-ns-resize">
                <canvas id="studio-burger-canvas" class="w-full h-full block"></canvas>

                <!-- Selected Ingredient Micro-Card -->
                <div id="ingredient-detail-pill" class="hidden absolute bottom-14 left-1/2 -translate-x-1/2 z-20 bg-black/85 backdrop-blur-md border border-amber-400/50 rounded-md px-4 py-2 text-center max-w-xs shadow-xl">
                  <span id="ing-detail-title" class="block text-xs font-extrabold text-amber-300"></span>
                  <span id="ing-detail-desc" class="block text-[11px] text-stone-200 mt-0.5"></span>
                </div>

                <!-- Bottom Scrub Bar -->
                <div class="absolute bottom-3 left-4 right-4 z-20 flex items-center gap-3 bg-black/60 backdrop-blur-sm border border-white/10 rounded-md px-3 py-1.5">
                  <span class="text-[10px] font-extrabold uppercase tracking-wider text-stone-400" data-i18n="scrub_closed">Assemblé</span>
                  <input type="range" id="burger-explode-slider" min="0" max="100" value="0" aria-label="Contrôle vue éclatée" class="burger-scrub flex-1" />
                  <span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-400" data-i18n="scrub_open">Éclaté</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== MENU STOREFRONT SECTION ==================== -->
    <section id="menu-section" class="py-16 sm:py-24 border-b border-stone-200/90">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-8">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-widest text-burgys-red block mb-2" data-i18n="menu_eyebrow">
              La Carte du Grill · Libreville
            </span>
            <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-burgys-ink" data-i18n="menu_title">
              Smash Burgers, Poulet Croustillant &amp; Menus
            </h2>
          </div>

          <!-- Search Input with #11 Smooth Dissolve Clear -->
          <div class="relative w-full sm:w-72">
            <input
              type="text"
              id="menu-search-input"
              data-i18n-placeholder="search_placeholder"
              placeholder="Rechercher un burger, sauce..."
              class="input-dissolve w-full pl-3.5 pr-9 py-2.5 text-sm bg-white border border-stone-300 rounded-md focus:outline-none focus:border-burgys-ink"
            />
            <button
              type="button"
              id="clear-search-btn"
              aria-label="Effacer"
              class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-stone-400 hover:text-burgys-red p-1 cursor-pointer"
            >
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>
        </div>

        <!-- #5 Gooey Filter Category Tabs -->
        <div class="gooey-bar flex flex-wrap gap-2 mb-8" role="tablist">
          <button type="button" data-cat="all" class="cat-tab btn-arch px-4 py-2 text-xs sm:text-sm font-extrabold bg-burgys-ink text-white cursor-pointer" data-i18n="cat_all">Tous</button>
          <button type="button" data-cat="signature" class="cat-tab btn-arch px-4 py-2 text-xs sm:text-sm font-bold bg-white border border-stone-300 text-burgys-ink hover:border-burgys-ink cursor-pointer" data-i18n="cat_signature">Signature</button>
          <button type="button" data-cat="double" class="cat-tab btn-arch px-4 py-2 text-xs sm:text-sm font-bold bg-white border border-stone-300 text-burgys-ink hover:border-burgys-ink cursor-pointer" data-i18n="cat_double">Double Smash</button>
          <button type="button" data-cat="chicken" class="cat-tab btn-arch px-4 py-2 text-xs sm:text-sm font-bold bg-white border border-stone-300 text-burgys-ink hover:border-burgys-ink cursor-pointer" data-i18n="cat_chicken">Poulet</button>
          <button type="button" data-cat="menus" class="cat-tab btn-arch px-4 py-2 text-xs sm:text-sm font-bold bg-white border border-stone-300 text-burgys-ink hover:border-burgys-ink cursor-pointer" data-i18n="cat_menus">Menus &amp; Frites</button>
        </div>

        <!-- #12 Shimmering Skeleton Loaders -->
        <div id="menu-skeleton-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div class="bg-white border border-stone-200 rounded-lg p-5 space-y-4">
            <div class="h-44 rounded skeleton-bone"></div>
            <div class="h-5 w-2/3 rounded skeleton-bone"></div>
            <div class="h-4 w-full rounded skeleton-bone"></div>
            <div class="h-10 w-full rounded skeleton-bone"></div>
          </div>
          <div class="bg-white border border-stone-200 rounded-lg p-5 space-y-4">
            <div class="h-44 rounded skeleton-bone"></div>
            <div class="h-5 w-2/3 rounded skeleton-bone"></div>
            <div class="h-4 w-full rounded skeleton-bone"></div>
            <div class="h-10 w-full rounded skeleton-bone"></div>
          </div>
          <div class="bg-white border border-stone-200 rounded-lg p-5 space-y-4">
            <div class="h-44 rounded skeleton-bone"></div>
            <div class="h-5 w-2/3 rounded skeleton-bone"></div>
            <div class="h-4 w-full rounded skeleton-bone"></div>
            <div class="h-10 w-full rounded skeleton-bone"></div>
          </div>
        </div>

        <!-- Live Menu Grid (#1 3D Tilt Cards + #3 Text State Swap + #18 Spring Heart) -->
        <div id="menu-cards-grid" class="hidden grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
      </div>
    </section>

    <!-- ==================== OFFICIAL BURGYS MASCOT & SATURDAY DJ NIGHT ==================== -->
    <section id="mascot-section" class="py-16 sm:py-24 bg-burgys-red text-white relative overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">

          <!-- Left: Studio Illustration of the Official Burgys Smiling Burger Mascot -->
          <div class="lg:col-span-5 flex flex-col items-center">
            <div class="relative w-full max-w-sm bg-burgys-redDark/70 border border-white/20 rounded-xl p-6 shadow-2xl flex flex-col items-center">
              <div class="w-full flex items-center justify-between text-xs font-extrabold uppercase tracking-wider text-amber-300 mb-2">
                <span>@burgys.gabon</span>
                <span class="px-2.5 py-0.5 rounded bg-amber-400 text-burgys-ink">De 18h à 21h</span>
              </div>

              <!-- Bespoke Studio SVG matching uploaded Burgys Burger Mascot -->
              <svg viewBox="0 0 320 340" class="w-64 sm:w-72 h-auto mascot-dance drop-shadow-2xl" role="img" aria-label="La Mascotte officielle Burgys souriante">
                <!-- Left Waving Arm & 4-finger Glove -->
                <g>
                  <path d="M68 158 C38 144, 24 126, 28 108" stroke="#E5A95C" stroke-width="22" stroke-linecap="round" fill="none"/>
                  <circle cx="26" cy="102" r="16" fill="#E5A95C"/>
                  <ellipse cx="14" cy="94" rx="6" ry="11" transform="rotate(-35 14 94)" fill="#E5A95C"/>
                  <ellipse cx="22" cy="86" rx="6" ry="12" transform="rotate(-10 22 86)" fill="#E5A95C"/>
                  <ellipse cx="32" cy="87" rx="6" ry="11" transform="rotate(15 32 87)" fill="#E5A95C"/>
                  <ellipse cx="39" cy="96" rx="6" ry="10" transform="rotate(40 39 96)" fill="#E5A95C"/>
                </g>

                <!-- Right Waving Arm & Hand -->
                <g>
                  <path d="M252 172 C278 164, 290 150, 292 135" stroke="#E5A95C" stroke-width="22" stroke-linecap="round" fill="none"/>
                  <circle cx="294" cy="130" r="15" fill="#E5A95C"/>
                  <ellipse cx="286" cy="116" rx="5.5" ry="11" transform="rotate(-15 286 116)" fill="#E5A95C"/>
                  <ellipse cx="295" cy="114" rx="5.5" ry="11" transform="rotate(10 295 114)" fill="#E5A95C"/>
                  <ellipse cx="304" cy="120" rx="5.5" ry="10" transform="rotate(35 304 120)" fill="#E5A95C"/>
                </g>

                <!-- Plush Legs & Shoes -->
                <rect x="108" y="255" width="26" height="52" rx="10" fill="#D99B4E"/>
                <ellipse cx="114" cy="312" rx="24" ry="13" fill="#E5A95C"/>
                <rect x="182" y="255" width="26" height="52" rx="10" fill="#D99B4E"/>
                <ellipse cx="198" cy="312" rx="24" ry="13" fill="#E5A95C"/>

                <!-- Bottom Bun Base -->
                <path d="M62 232 C62 268, 258 268, 258 232 Z" fill="#E5A95C"/>

                <!-- Green Ruffled Lettuce Skirt -->
                <path d="M52 214 Q72 232 92 218 Q114 235 138 218 Q162 235 186 218 Q210 235 234 218 Q254 232 268 214 L262 234 Q236 248 210 236 Q184 248 160 236 Q134 248 110 236 Q84 248 58 234 Z" fill="#16A34A"/>

                <!-- Red Tomato Belt Layer -->
                <path d="M54 196 C54 216, 266 216, 266 196 L262 215 C242 228, 78 228, 58 215 Z" fill="#DC2626"/>

                <!-- Textured Brown Grilled Patty Body -->
                <path d="M58 158 C54 185, 56 198, 60 202 C105 212, 215 212, 260 202 C264 198, 266 185, 262 158 Z" fill="#5C2E16"/>

                <!-- Zigzag Melted Yellow Cheddar Collar -->
                <path d="M58 148 L262 148 L266 172 L244 156 L220 182 L192 156 L160 184 L128 156 L100 180 L76 156 L54 170 Z" fill="#FACC15"/>

                <!-- Big Golden Domed Top Bun Head -->
                <path d="M56 150 C56 64, 264 64, 264 150 Z" fill="#E5A95C"/>

                <!-- Expressive Joyful Eyes -->
                <ellipse cx="136" cy="96" rx="13" ry="15" fill="#FFFFFF"/>
                <circle cx="138" cy="97" r="7.5" fill="#141210"/>
                <circle cx="135" cy="93" r="2.5" fill="#FFFFFF"/>

                <ellipse cx="174" cy="96" rx="13" ry="15" fill="#FFFFFF"/>
                <circle cx="172" cy="97" r="7.5" fill="#141210"/>
                <circle cx="169" cy="93" r="2.5" fill="#FFFFFF"/>

                <!-- Wide Happy Smile with Two Front Teeth -->
                <path d="M114 114 Q158 164 202 114 Z" fill="#141210"/>
                <rect x="148" y="123" width="10" height="12" rx="1.5" fill="#FFFFFF"/>
                <rect x="160" y="123" width="10" height="12" rx="1.5" fill="#FFFFFF"/>
              </svg>

              <p class="mt-2 text-center font-display font-extrabold italic text-xl text-white" data-i18n="mascot_caption">
                Le Mascot est là ce samedi !
              </p>
            </div>
          </div>

          <!-- Right: Event Story + #8 Crew Avatar Group Hover + #9 Card Stack Hover + #20 Self-Drawing Checkbox -->
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded bg-white text-burgys-red text-xs font-extrabold uppercase tracking-wider">
              <span data-i18n="mascot_badge">Soirée Libreville · Avec un DJ</span>
            </div>

            <h2 class="font-display font-extrabold text-3xl sm:text-5xl leading-tight" data-i18n="mascot_title">
              Rejoignez-nous pour un moment de joie et de musique.
            </h2>

            <p class="text-base sm:text-lg text-red-50 leading-relaxed max-w-2xl" data-i18n="mascot_desc">
              Chaque samedi de 18h à 21h, notre mascotte officielle et notre DJ résident animent le comptoir Burgys à Libreville. Photos, sets afrobeat et édition limitée du week-end.
            </p>

            <!-- #8 Kitchen & DJ Crew Avatar Group Hover -->
            <div class="flex flex-wrap items-center gap-4 pt-1">
              <div class="crew-group flex items-center">
                <div class="crew-avatar w-11 h-11 rounded-full bg-amber-400 text-burgys-ink font-display font-extrabold text-sm flex items-center justify-center border-2 border-burgys-red shadow">DJ</div>
                <div class="crew-avatar -ml-3 w-11 h-11 rounded-full bg-burgys-ink text-white font-display font-extrabold text-sm flex items-center justify-center border-2 border-burgys-red shadow">BG</div>
                <div class="crew-avatar -ml-3 w-11 h-11 rounded-full bg-white text-burgys-red font-display font-extrabold text-sm flex items-center justify-center border-2 border-burgys-red shadow">LB</div>
              </div>
              <span class="text-xs sm:text-sm font-bold text-amber-200" data-i18n="crew_caption">
                Équipe Grill &amp; DJ Résident · En live de 18h à 21h
              </span>
            </div>

            <!-- #9 Layered Card Stack Hover -->
            <div class="stack-deck max-w-lg pt-2">
              <div class="stack-layer stack-back-2 absolute inset-0 rounded-lg bg-burgys-ink/50 border border-white/15 p-5"></div>
              <div class="stack-layer stack-back-1 absolute inset-0 rounded-lg bg-burgys-ink/80 border border-white/20 p-5"></div>
              <div class="stack-layer stack-front relative rounded-lg bg-burgys-ink text-white border border-white/25 p-6 shadow-xl">
                <div class="flex items-center justify-between gap-2 mb-3">
                  <span class="px-2.5 py-1 rounded bg-amber-400 text-burgys-ink text-xs font-extrabold uppercase" data-i18n="stack_tag">Code Promo Samedi</span>
                  <span class="text-xs font-extrabold text-amber-300">SAMEDIDJ (-15%)</span>
                </div>
                <h3 class="font-display font-bold text-xl text-white" data-i18n="stack_title">DJ Set Live + Photo avec la Mascotte</h3>
                <p class="text-sm text-stone-300 mt-1.5" data-i18n="stack_body">
                  Utilisez le code SAMEDIDJ dans votre panier pour profiter de 15% de réduction pendant la soirée.
                </p>
              </div>
            </div>

            <!-- #20 Self-Drawing Notify Me Checkbox (Saved to Firestore) -->
            <div class="pt-2">
              <label for="notify-mascot-checkbox" class="inline-flex items-center gap-3.5 bg-white text-burgys-ink px-4 py-3.5 rounded-lg shadow-md cursor-pointer select-none">
                <input type="checkbox" id="notify-mascot-checkbox" class="sr-only" />
                <span class="custom-check-box w-6 h-6 rounded border-2 border-stone-400 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round">
                    <path class="draw-check-path" d="M5 13l4 4L19 7" />
                  </svg>
                </span>
                <div>
                  <span class="block text-sm font-extrabold text-burgys-ink" data-i18n="notify_label">Me prévenir pour la prochaine soirée Mascotte &amp; DJ</span>
                  <span class="block text-xs text-stone-600" data-i18n="notify_sub">Alerte enregistrée directement dans votre compte Burgys</span>
                </div>
              </label>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== LIBREVILLE COUNTERS & HOURS ==================== -->
    <section id="locations-section" class="py-16 sm:py-24 border-b border-stone-200/90">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl mb-12">
          <span class="text-xs font-extrabold uppercase tracking-widest text-burgys-red block mb-2" data-i18n="loc_eyebrow">
            Nos Comptoirs à Libreville
          </span>
          <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-burgys-ink" data-i18n="loc_title">
            Trois Adresses, La Même Flamme
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <article class="bg-white border border-stone-200 rounded-lg p-6 shadow-sm flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded bg-burgys-sand text-burgys-red text-xs font-extrabold uppercase mb-3">Louis</span>
              <h3 class="font-display font-bold text-xl text-burgys-ink">Burgys Quartier Louis</h3>
              <p class="text-sm text-stone-600 mt-2" data-i18n="loc_1_addr">Rue des Écoles, Face au Carrefour Louis, Libreville</p>
              <p class="text-xs font-bold text-stone-800 mt-4 pt-4 border-t border-stone-100" data-i18n="loc_hours_daily">Lun - Dim : 11h30 - 23h30</p>
            </div>
            <div class="mt-4 flex items-center justify-between">
              <a href="tel:+241074001122" class="text-sm font-extrabold text-burgys-red hover:underline">+241 074 00 11 22</a>
              <a href="https://maps.google.com/?q=Carrefour+Louis+Libreville+Gabon" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-stone-700 hover:text-burgys-ink underline">Google Maps</a>
            </div>
          </article>

          <article class="bg-white border border-stone-200 rounded-lg p-6 shadow-sm flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded bg-burgys-sand text-burgys-red text-xs font-extrabold uppercase mb-3">Glass</span>
              <h3 class="font-display font-bold text-xl text-burgys-ink">Burgys Bord de Mer (Glass)</h3>
              <p class="text-sm text-stone-600 mt-2" data-i18n="loc_2_addr">Boulevard de l'Indépendance, Quartier Glass, Libreville</p>
              <p class="text-xs font-bold text-stone-800 mt-4 pt-4 border-t border-stone-100" data-i18n="loc_hours_daily">Lun - Dim : 11h30 - 23h30</p>
            </div>
            <div class="mt-4 flex items-center justify-between">
              <a href="tel:+241074001123" class="text-sm font-extrabold text-burgys-red hover:underline">+241 074 00 11 23</a>
              <a href="https://maps.google.com/?q=Quartier+Glass+Libreville+Gabon" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-stone-700 hover:text-burgys-ink underline">Google Maps</a>
            </div>
          </article>

          <article class="bg-white border border-stone-200 rounded-lg p-6 shadow-sm flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded bg-burgys-sand text-burgys-red text-xs font-extrabold uppercase mb-3">Akanda</span>
              <h3 class="font-display font-bold text-xl text-burgys-ink">Burgys Angondjé / Akanda</h3>
              <p class="text-sm text-stone-600 mt-2" data-i18n="loc_3_addr">Carrefour Gigi, Route du Cap Estérias, Akanda</p>
              <p class="text-xs font-bold text-stone-800 mt-4 pt-4 border-t border-stone-100" data-i18n="loc_hours_weekend">Mar - Dim : 12h00 - 23h00</p>
            </div>
            <div class="mt-4 flex items-center justify-between">
              <a href="tel:+241074001124" class="text-sm font-extrabold text-burgys-red hover:underline">+241 074 00 11 24</a>
              <a href="https://maps.google.com/?q=Angondje+Akanda+Gabon" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-stone-700 hover:text-burgys-ink underline">Google Maps</a>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ==================== CATERING & PRIVATE EVENTS FORM ==================== -->
    <section id="catering-section" class="py-16 sm:py-24">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="bg-white border border-stone-200 rounded-xl p-6 sm:p-10 shadow-sm">
          <div class="max-w-xl mb-8">
            <span class="text-xs font-extrabold uppercase tracking-widest text-burgys-red block mb-2" data-i18n="cat_eyebrow">
              Traiteur &amp; Privatisation
            </span>
            <h2 class="font-display font-extrabold text-3xl text-burgys-ink" data-i18n="cat_title">
              Commandez Burgys pour votre Événement
            </h2>
            <p class="text-sm sm:text-base text-stone-600 mt-2" data-i18n="cat_subtitle">
              Anniversaire avec la mascotte, déjeuner d'entreprise ou soirée privée à Libreville. Réponse directe de notre équipe.
            </p>
          </div>

          <form id="catering-form" novalidate class="space-y-5">
            <input type="text" name="website_hp" id="website_hp" class="hidden" tabindex="-1" autocomplete="off" />

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="inq-name" class="block text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-1.5" data-i18n="form_name">Nom complet *</label>
                <input type="text" id="inq-name" required maxlength="80" class="w-full px-3.5 py-2.5 text-sm border border-stone-300 rounded-md focus:outline-none focus:border-burgys-ink" />
                <p id="err-inq-name" class="hidden text-xs font-bold text-burgys-red mt-1"></p>
              </div>
              <div>
                <label for="inq-phone" class="block text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-1.5" data-i18n="form_phone">Téléphone Gabon (+241) *</label>
                <input type="tel" id="inq-phone" required maxlength="25" placeholder="+241 074 00 11 22" class="w-full px-3.5 py-2.5 text-sm border border-stone-300 rounded-md focus:outline-none focus:border-burgys-ink" />
                <p id="err-inq-phone" class="hidden text-xs font-bold text-burgys-red mt-1"></p>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="inq-email" class="block text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-1.5" data-i18n="form_email">Adresse e-mail *</label>
                <input type="email" id="inq-email" required maxlength="100" class="w-full px-3.5 py-2.5 text-sm border border-stone-300 rounded-md focus:outline-none focus:border-burgys-ink" />
                <p id="err-inq-email" class="hidden text-xs font-bold text-burgys-red mt-1"></p>
              </div>
              <div>
                <label for="inq-guests" class="block text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-1.5" data-i18n="form_guests">Nombre d'invités</label>
                <select id="inq-guests" class="w-full px-3.5 py-2.5 text-sm border border-stone-300 rounded-md bg-white focus:outline-none focus:border-burgys-ink">
                  <option value="15-30">15 - 30 personnes</option>
                  <option value="30-60">30 - 60 personnes</option>
                  <option value="60+">60+ personnes + Mascotte</option>
                </select>
              </div>
            </div>

            <div>
              <label for="inq-message" class="block text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-1.5" data-i18n="form_message">Détails de votre événement *</label>
              <textarea id="inq-message" rows="3" required maxlength="600" class="w-full px-3.5 py-2.5 text-sm border border-stone-300 rounded-md focus:outline-none focus:border-burgys-ink"></textarea>
              <p id="err-inq-message" class="hidden text-xs font-bold text-burgys-red mt-1"></p>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-4 pt-2">
              <button type="submit" id="inq-submit-btn" class="btn-arch px-6 py-3 bg-burgys-red hover:bg-burgys-redDark text-white font-extrabold text-sm cursor-pointer">
                <span class="swap-label-wrap">
                  <span class="swap-text-primary" data-i18n="form_submit">Envoyer la demande</span>
                  <span class="swap-text-secondary">Envoyé ✓</span>
                </span>
              </button>

              <div class="text-xs text-stone-600 space-x-4">
                <a href="tel:+241074001122" class="font-extrabold text-burgys-ink hover:text-burgys-red">+241 074 00 11 22</a>
                <a href="mailto:contact@burgysgabon.ga" class="font-extrabold text-burgys-ink hover:text-burgys-red">contact@burgysgabon.ga</a>
              </div>
            </div>

            <!-- #7 Self-Drawing Check Success Box -->
            <div id="inq-success-box" class="hidden p-4 rounded-lg bg-green-50 border border-green-300 text-green-900 text-sm font-bold flex items-center gap-3">
              <svg class="w-5 h-5 text-burgys-lettuce shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
                <path class="draw-check-path" d="M5 13l4 4L19 7" />
              </svg>
              <span id="inq-success-text"></span>
            </div>
          </form>
        </div>
      </div>
    </section>

    <!-- ==================== LEGAL & CUSTOM 404 VIEWS ==================== -->
    <section id="legal-view-container" class="hidden py-12 bg-burgys-sand border-t border-stone-200">
      <div class="max-w-3xl mx-auto px-4 sm:px-6">
        <div class="bg-white border border-stone-200 rounded-xl p-6 sm:p-8 shadow-sm">
          <div class="flex items-center justify-between pb-4 mb-4 border-b border-stone-200">
            <h2 id="legal-view-title" class="font-display font-bold text-2xl text-burgys-ink"></h2>
            <button type="button" id="close-legal-view" class="btn-arch px-3 py-1.5 text-xs font-extrabold border border-stone-300 hover:bg-burgys-sand cursor-pointer">Fermer</button>
          </div>
          <div id="legal-view-body" class="text-sm text-stone-700 space-y-3 leading-relaxed"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="bg-burgys-ink text-stone-300 pt-12 pb-8 border-t border-stone-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-10 border-b border-stone-800">
        <div class="space-y-3">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-burgys-red flex items-center justify-center">
              <svg viewBox="0 0 140 52" class="w-9 h-auto">
                <text x="70" y="36" text-anchor="middle" fill="#FFFFFF" font-family="Fraunces, Georgia, serif" font-weight="800" font-style="italic" font-size="33">Burgys</text>
              </svg>
            </div>
            <span class="font-display font-extrabold italic text-xl text-white">Burgys</span>
          </div>
          <p class="text-xs text-stone-400 leading-relaxed" data-i18n="footer_tagline">
            Smash burgers frais, mascotte officielle et soirées DJ à Libreville, Gabon. Suivez @burgys.gabon.
          </p>
        </div>

        <div>
          <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3" data-i18n="footer_col_nav">Navigation</h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#menu-section" class="hover:text-amber-300" data-i18n="nav_menu">La Carte</a></li>
            <li><a href="#mascot-section" class="hover:text-amber-300" data-i18n="nav_mascot">Mascotte &amp; DJ</a></li>
            <li><a href="#locations-section" class="hover:text-amber-300" data-i18n="nav_locations">Comptoirs</a></li>
            <li><a href="#catering-section" class="hover:text-amber-300" data-i18n="nav_catering">Traiteur</a></li>
          </ul>
        </div>

        <div>
          <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3" data-i18n="footer_col_contact">Contact Direct</h3>
          <ul class="space-y-2 text-xs">
            <li><a href="tel:+241074001122" class="hover:text-amber-300">+241 074 00 11 22</a></li>
            <li><a href="mailto:contact@burgysgabon.ga" class="hover:text-amber-300">contact@burgysgabon.ga</a></li>
            <li class="text-stone-400">Louis · Glass · Akanda, Libreville</li>
          </ul>
        </div>

        <div>
          <h3 class="text-xs font-extrabold uppercase tracking-wider text-white mb-3" data-i18n="footer_col_legal">Informations</h3>
          <ul class="space-y-2 text-xs">
            <li><button type="button" data-legal="privacy" class="legal-trigger hover:text-amber-300 cursor-pointer" data-i18n="legal_privacy">Politique de confidentialité</button></li>
            <li><button type="button" data-legal="terms" class="legal-trigger hover:text-amber-300 cursor-pointer" data-i18n="legal_terms">Conditions générales</button></li>
            <li><button type="button" data-legal="404" class="legal-trigger hover:text-amber-300 cursor-pointer">Page 404</button></li>
          </ul>
        </div>
      </div>

      <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-stone-400">
        <p>© 2026 Burgys Gabon (@burgys.gabon). <span data-i18n="footer_rights">Tous droits réservés.</span></p>
        <p>Libreville, Gabon</p>
      </div>
    </div>
  </footer>

  <!-- ==================== BURGER CUSTOMIZER MODAL ==================== -->
  <div id="customizer-modal" class="hidden fixed inset-0 bg-black/65 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-xl max-w-md w-full border border-stone-200 shadow-2xl overflow-hidden">
      <div class="px-5 py-4 bg-burgys-ink text-white flex items-center justify-between">
        <h3 id="cust-modal-title" class="font-display font-bold text-lg">Personnaliser votre Burger</h3>
        <button type="button" id="close-customizer-btn" class="text-stone-300 hover:text-white cursor-pointer" aria-label="Fermer">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div class="p-5 space-y-4 text-sm">
        <div>
          <span class="block text-xs font-extrabold uppercase tracking-wider text-stone-600 mb-2" data-i18n="cust_cooking">Cuisson du bœuf</span>
          <div class="grid grid-cols-2 gap-2">
            <label class="border border-stone-300 rounded-md p-2.5 flex items-center gap-2 cursor-pointer font-bold text-xs">
              <input type="radio" name="cust-cook" value="À point" checked class="accent-burgys-red" />
              <span data-i18n="cust_medium">À point (Juteux)</span>
            </label>
            <label class="border border-stone-300 rounded-md p-2.5 flex items-center gap-2 cursor-pointer font-bold text-xs">
              <input type="radio" name="cust-cook" value="Bien cuit" class="accent-burgys-red" />
              <span data-i18n="cust_welldone">Bien cuit</span>
            </label>
          </div>
        </div>

        <div>
          <span class="block text-xs font-extrabold uppercase tracking-wider text-stone-600 mb-2" data-i18n="cust_extras">Suppléments &amp; Formule</span>
          <div class="space-y-2">
            <label class="border border-stone-200 rounded-md p-2.5 flex items-center justify-between cursor-pointer text-xs font-bold">
              <span class="flex items-center gap-2">
                <input type="checkbox" class="cust-extra-cb accent-burgys-red" data-extra-name="Double Cheddar" data-extra-price="500" />
                <span>Double Cheddar Affiné</span>
              </span>
              <span class="text-burgys-red">+500 FCFA</span>
            </label>
            <label class="border border-stone-200 rounded-md p-2.5 flex items-center justify-between cursor-pointer text-xs font-bold">
              <span class="flex items-center gap-2">
                <input type="checkbox" class="cust-extra-cb accent-burgys-red" data-extra-name="Bacon de Bœuf" data-extra-price="1000" />
                <span>Bacon de Bœuf Croustillant</span>
              </span>
              <span class="text-burgys-red">+1 000 FCFA</span>
            </label>
            <label class="border border-stone-200 rounded-md p-2.5 flex items-center justify-between cursor-pointer text-xs font-bold bg-burgys-sand/60">
              <span class="flex items-center gap-2">
                <input type="checkbox" class="cust-extra-cb accent-burgys-red" data-extra-name="Menu Complet (Frites + Boisson)" data-extra-price="1500" />
                <span>Menu Complet (Frites + Boisson)</span>
              </span>
              <span class="text-burgys-red">+1 500 FCFA</span>
            </label>
          </div>
        </div>

        <button type="button" id="confirm-customizer-btn" class="btn-arch w-full py-3 bg-burgys-red hover:bg-burgys-redDark text-white font-extrabold text-sm cursor-pointer">
          Ajouter au panier · <span id="cust-live-price">5 500 FCFA</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== SLIDE-OVER ORDER BAG & GABON CHECKOUT DRAWER ==================== -->
  <div id="cart-backdrop" class="hidden fixed inset-0 bg-black/60 z-50"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-burgys-cream border-l border-stone-200 z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl" aria-label="Votre Panier">
    <div class="px-5 py-4 bg-burgys-ink text-white flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <span class="w-3 h-3 rounded-full bg-burgys-red"></span>
        <h2 class="font-display font-bold text-lg" data-i18n="cart_title">Votre Panier Burgys</h2>
      </div>
      <button type="button" id="close-cart-btn" class="p-1.5 text-stone-300 hover:text-white cursor-pointer" aria-label="Fermer">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
          <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </button>
    </div>

    <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-2.5"></div>

    <!-- Gabon Checkout Form -->
    <div class="p-4 bg-white border-t border-stone-200 space-y-3 max-h-[62vh] overflow-y-auto">
      <!-- Promo Code Input -->
      <div class="flex gap-2">
        <input type="text" id="promo-code-input" placeholder="Code promo (ex: SAMEDIDJ)" class="flex-1 px-3 py-2 text-xs font-bold uppercase border border-stone-300 rounded-md" />
        <button type="button" id="apply-promo-btn" class="btn-arch px-3.5 py-2 bg-burgys-sand hover:bg-stone-200 text-burgys-ink text-xs font-extrabold cursor-pointer">OK</button>
      </div>

      <!-- Libreville Quartier & Delivery Fee -->
      <form id="checkout-form" class="space-y-2.5" novalidate>
        <div>
          <label for="delivery-zone" class="block text-[11px] font-extrabold uppercase tracking-wider text-stone-600 mb-1" data-i18n="checkout_zone">Mode &amp; Quartier Libreville</label>
          <select id="delivery-zone" class="w-full px-3 py-2 text-xs font-bold border border-stone-300 rounded-md bg-burgys-cream">
            <option value="Retrait Comptoir Louis" data-fee="0">Retrait Comptoir Louis — Gratuit</option>
            <option value="Retrait Comptoir Glass" data-fee="0">Retrait Comptoir Glass — Gratuit</option>
            <option value="Retrait Comptoir Akanda" data-fee="0">Retrait Comptoir Akanda — Gratuit</option>
            <option value="Livraison Louis / Batterie IV" data-fee="1000">Livraison Louis / Batterie IV — 1 000 FCFA</option>
            <option value="Livraison Glass / Centre-Ville" data-fee="1000">Livraison Glass / Centre-Ville — 1 000 FCFA</option>
            <option value="Livraison Sablière / Okala" data-fee="1500">Livraison Sablière / Okala — 1 500 FCFA</option>
            <option value="Livraison Akanda / Angondjé" data-fee="2000">Livraison Akanda / Angondjé — 2 000 FCFA</option>
            <option value="Livraison Nzeng-Ayong / PK" data-fee="1500">Livraison Nzeng-Ayong / PK — 1 500 FCFA</option>
            <option value="Livraison Owendo" data-fee="2500">Livraison Owendo — 2 500 FCFA</option>
          </select>
        </div>

        <input type="text" id="checkout-landmark" data-i18n-placeholder="checkout_landmark_ph" placeholder="Point de repère (ex: Face pharmacie, portail bleu)" class="w-full px-3 py-2 text-xs border border-stone-300 rounded-md" />

        <!-- Payment Method: Airtel Money, Moov Money, Cash -->
        <div>
          <span class="block text-[11px] font-extrabold uppercase tracking-wider text-stone-600 mb-1" data-i18n="checkout_payment">Moyen de paiement</span>
          <div class="grid grid-cols-3 gap-1.5 text-[11px] font-extrabold">
            <label class="border border-stone-300 rounded-md p-2 text-center cursor-pointer has-[:checked]:border-burgys-red has-[:checked]:bg-red-50">
              <input type="radio" name="pay-method" value="Airtel Money" checked class="sr-only" />
              <span>Airtel Money</span>
            </label>
            <label class="border border-stone-300 rounded-md p-2 text-center cursor-pointer has-[:checked]:border-burgys-red has-[:checked]:bg-red-50">
              <input type="radio" name="pay-method" value="Moov Money" class="sr-only" />
              <span>Moov Money</span>
            </label>
            <label class="border border-stone-300 rounded-md p-2 text-center cursor-pointer has-[:checked]:border-burgys-red has-[:checked]:bg-red-50">
              <input type="radio" name="pay-method" value="Cash FCFA" class="sr-only" />
              <span>Espèces</span>
            </label>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2">
          <input type="text" id="checkout-name" data-i18n-placeholder="checkout_name_ph" placeholder="Votre nom *" required class="px-3 py-2 text-xs border border-stone-300 rounded-md" />
          <input type="tel" id="checkout-phone" data-i18n-placeholder="checkout_phone_ph" placeholder="Téléphone +241 *" required class="px-3 py-2 text-xs border border-stone-300 rounded-md" />
        </div>

        <!-- Totals Breakdown -->
        <div class="pt-2 border-t border-stone-200 space-y-1 text-xs">
          <div class="flex justify-between text-stone-600">
            <span>Sous-total</span>
            <span id="cart-subtotal-amount">0 FCFA</span>
          </div>
          <div class="flex justify-between text-stone-600">
            <span>Livraison</span>
            <span id="cart-delivery-amount">0 FCFA</span>
          </div>
          <div id="cart-discount-row" class="hidden flex justify-between text-burgys-lettuce font-bold">
            <span>Remise Promo</span>
            <span id="cart-discount-amount">-0 FCFA</span>
          </div>
          <div class="flex items-center justify-between text-base font-extrabold text-burgys-ink pt-1">
            <span data-i18n="cart_total">Total</span>
            <span id="cart-total-amount" class="text-burgys-red">0 FCFA</span>
          </div>
        </div>

        <button type="submit" id="place-order-btn" class="btn-arch w-full py-3 bg-burgys-red hover:bg-burgys-redDark text-white font-extrabold text-sm shadow-md cursor-pointer" data-i18n="checkout_submit">
          Valider la commande
        </button>
      </form>
    </div>
  </aside>

  <!-- ==================== LIVE ORDER TRACKER & VERIFIED RATING MODAL ==================== -->
  <div id="tracker-modal" class="hidden fixed inset-0 bg-black/65 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-xl max-w-lg w-full border border-stone-200 shadow-2xl overflow-hidden">
      <div class="px-5 py-4 bg-burgys-ink text-white flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-burgys-lettuce"></span>
          <h3 class="font-display font-bold text-lg" data-i18n="tracker_title">Suivi de Commande en Direct</h3>
        </div>
        <button type="button" id="close-tracker-modal" class="text-stone-300 hover:text-white cursor-pointer">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>
      <div id="tracker-modal-body" class="p-5 max-h-[75vh] overflow-y-auto space-y-4 text-sm"></div>
    </div>
  </div>

  <!-- ==================== CUSTOMER ACCOUNT & 10-STAMP LOYALTY PORTAL MODAL ==================== -->
  <div id="account-modal" class="hidden fixed inset-0 bg-black/65 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-xl max-w-lg w-full border border-stone-200 shadow-2xl overflow-hidden">
      <div class="px-5 py-4 bg-burgys-ink text-white flex items-center justify-between">
        <h3 class="font-display font-bold text-lg" data-i18n="acc_modal_title">Mon Compte &amp; Carte Fidélité Burgys</h3>
        <button type="button" id="close-account-modal" class="text-stone-300 hover:text-white cursor-pointer">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>
      <div id="account-modal-body" class="p-5 max-h-[78vh] overflow-y-auto space-y-4 text-sm"></div>
    </div>
  </div>

  <!-- ==================== MANAGER ADMIN DASHBOARD MODAL (ESPACE GÉRANT) ==================== -->
  <div id="admin-modal" class="hidden fixed inset-0 bg-black/75 z-50 flex items-center justify-center p-2 sm:p-4">
    <div class="bg-burgys-cream rounded-xl max-w-5xl w-full border border-stone-300 shadow-2xl overflow-hidden flex flex-col max-h-[92vh]">
      <div class="px-5 py-4 bg-burgys-ink text-white flex items-center justify-between shrink-0">
        <div class="flex items-center gap-3">
          <span class="px-2 py-0.5 rounded bg-burgys-red text-[11px] font-extrabold uppercase">Admin</span>
          <h3 class="font-display font-bold text-lg sm:text-xl">Espace Gérant — Burgys Libreville</h3>
        </div>
        <button type="button" id="close-admin-modal" class="text-stone-300 hover:text-white cursor-pointer">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
            <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div id="admin-modal-body" class="p-4 sm:p-6 overflow-y-auto space-y-6 text-sm flex-1"></div>
    </div>
  </div>

  <!-- Hidden 80mm Receipt Print Zone -->
  <div id="receipt-print-zone" class="hidden"></div>

  <!-- ==================== COOKIE CONSENT BANNER ==================== -->
  <div id="cookie-banner" class="fixed bottom-4 left-4 right-4 sm:left-auto sm:right-6 sm:max-w-md z-40 bg-burgys-ink text-white border border-stone-700 rounded-lg p-4 shadow-2xl">
    <p class="text-xs text-stone-300 leading-relaxed" data-i18n="cookie_text">
      Burgys utilise le stockage local sécurisé pour mémoriser votre panier, votre langue (FR/EN/Fang) et vos points fidélité.
    </p>
    <div class="mt-3 flex items-center justify-end">
      <button type="button" id="cookie-accept-btn" class="btn-arch px-4 py-1.5 bg-amber-400 text-burgys-ink text-xs font-extrabold cursor-pointer" data-i18n="cookie_accept">
        Accepter
      </button>
    </div>
  </div>

  <!-- ==================== #17 TOAST NOTIFICATION ==================== -->
  <div id="burgys-toast" class="toast-slide fixed bottom-5 left-5 z-50 bg-burgys-ink text-white border border-stone-700 rounded-lg px-4 py-3 shadow-2xl flex items-center gap-3 max-w-sm">
    <span class="w-2.5 h-2.5 rounded-full bg-amber-400 shrink-0"></span>
    <span id="toast-msg" class="text-xs sm:text-sm font-bold"></span>
  </div>

  <!-- ==================== FULL APPLICATION SCRIPT & 60FPS STUDIO BURGER ENGINE ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
      getAuth,
      signInAnonymously,
      signInWithCustomToken,
      createUserWithEmailAndPassword,
      signInWithEmailAndPassword,
      signOut,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      collection,
      addDoc,
      setDoc,
      updateDoc,
      doc,
      onSnapshot
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // =========================================================================
    // 1. TRILINGUAL DICTIONARY (FRANÇAIS DEFAULT, ENGLISH, GABONESE FANG)
    // =========================================================================
    const I18N = {
      fr: {
        nav_menu: "La Carte",
        nav_mascot: "Mascotte & DJ",
        nav_locations: "Comptoirs",
        nav_catering: "Traiteur",
        btn_account: "Mon Compte",
        btn_manager: "Gérant",
        btn_bag: "Panier",
        kitchen_paused_msg: "Affluence exceptionnelle au grill : les commandes en ligne sont momentanément en pause.",
        hero_eyebrow: "Libreville · @burgys.gabon",
        hero_title_1: "Le vrai smash burger,",
        hero_title_2: "saisi à la flamme.",
        hero_subtitle: "Brioche au sésame dorée au beurre, double steak de bœuf caramélisé, cheddar affiné fondant, oignon rouge croquant et sauce secrète Burgys.",
        hero_cta_order: "Commander maintenant",
        hero_cta_track: "Suivre ma commande",
        spec_1: "Ingrédients frais du jour",
        spec_2: "Mobile Money & Cash",
        spec_3: "Livraison rapide Libreville",
        stage_hint: "Glissez verticalement ou cliquez pour éclater",
        btn_explode: "Vue Éclatée",
        btn_assemble: "Assembler",
        btn_add_signature: "+ Double Burgys (5 500 FCFA)",
        scrub_closed: "Assemblé",
        scrub_open: "Éclaté",
        menu_eyebrow: "La Carte du Grill · Libreville",
        menu_title: "Smash Burgers, Poulet Croustillant & Menus",
        search_placeholder: "Rechercher un burger, sauce...",
        cat_all: "Tous",
        cat_signature: "Signature",
        cat_double: "Double Smash",
        cat_chicken: "Poulet",
        cat_menus: "Menus & Frites",
        btn_add: "Ajouter",
        btn_added: "Ajouté ✓",
        btn_customize: "Personnaliser",
        mascot_caption: "Le Mascot est là ce samedi !",
        mascot_badge: "Soirée Libreville · Avec un DJ",
        mascot_title: "Rejoignez-nous pour un moment de joie et de musique.",
        mascot_desc: "Chaque samedi de 18h à 21h, notre mascotte officielle et notre DJ résident animent le comptoir Burgys à Libreville. Photos, sets afrobeat et édition limitée du week-end.",
        crew_caption: "Équipe Grill & DJ Résident · En live de 18h à 21h",
        stack_tag: "Code Promo Samedi",
        stack_title: "DJ Set Live + Photo avec la Mascotte",
        stack_body: "Utilisez le code SAMEDIDJ dans votre panier pour profiter de 15% de réduction pendant la soirée.",
        notify_label: "Me prévenir pour la prochaine soirée Mascotte & DJ",
        notify_sub: "Alerte enregistrée directement dans votre compte Burgys",
        loc_eyebrow: "Nos Comptoirs à Libreville",
        loc_title: "Trois Adresses, La Même Flamme",
        loc_1_addr: "Rue des Écoles, Face au Carrefour Louis, Libreville",
        loc_2_addr: "Boulevard de l'Indépendance, Quartier Glass, Libreville",
        loc_3_addr: "Carrefour Gigi, Route du Cap Estérias, Akanda",
        loc_hours_daily: "Lun - Dim : 11h30 - 23h30",
        loc_hours_weekend: "Mar - Dim : 12h00 - 23h00",
        cat_eyebrow: "Traiteur & Privatisation",
        cat_title: "Commandez Burgys pour votre Événement",
        cat_subtitle: "Anniversaire avec la mascotte, déjeuner d'entreprise ou soirée privée à Libreville. Réponse directe de notre équipe.",
        form_name: "Nom complet *",
        form_phone: "Téléphone Gabon (+241) *",
        form_email: "Adresse e-mail *",
        form_guests: "Nombre d'invités",
        form_message: "Détails de votre événement *",
        form_submit: "Envoyer la demande",
        footer_tagline: "Smash burgers frais, mascotte officielle et soirées DJ à Libreville, Gabon. Suivez @burgys.gabon.",
        footer_col_nav: "Navigation",
        footer_col_contact: "Contact Direct",
        footer_col_legal: "Informations",
        legal_privacy: "Politique de confidentialité",
        legal_terms: "Conditions générales",
        footer_rights: "Tous droits réservés.",
        cart_title: "Votre Panier Burgys",
        checkout_zone: "Mode & Quartier Libreville",
        checkout_landmark_ph: "Point de repère (ex: Face pharmacie, portail bleu)",
        checkout_payment: "Moyen de paiement",
        checkout_name_ph: "Votre nom *",
        checkout_phone_ph: "Téléphone +241 *",
        cart_total: "Total",
        checkout_submit: "Valider la commande",
        tracker_title: "Suivi de Commande en Direct",
        acc_modal_title: "Mon Compte & Carte Fidélité Burgys",
        cookie_text: "Burgys utilise le stockage local sécurisé pour mémoriser votre panier, votre langue (FR/EN/Fang) et vos points fidélité.",
        cookie_accept: "Accepter"
      },
      en: {
        nav_menu: "Menu",
        nav_mascot: "Mascot & DJ",
        nav_locations: "Locations",
        nav_catering: "Catering",
        btn_account: "My Account",
        btn_manager: "Manager",
        btn_bag: "Order Bag",
        kitchen_paused_msg: "High grill demand right now: online ordering is briefly paused.",
        hero_eyebrow: "Libreville · @burgys.gabon",
        hero_title_1: "Real smash burgers,",
        hero_title_2: "seared over open flame.",
        hero_subtitle: "Golden butter-toasted sesame brioche, double caramelized beef patties, melted aged cheddar, crisp red onion, and Burgys house sauce.",
        hero_cta_order: "Order Now",
        hero_cta_track: "Track My Order",
        spec_1: "Fresh daily ingredients",
        spec_2: "Airtel, Moov & Cash",
        spec_3: "Fast Libreville delivery",
        stage_hint: "Drag vertically or click to explode",
        btn_explode: "Exploded View",
        btn_assemble: "Assemble",
        btn_add_signature: "+ Double Burgys (5,500 FCFA)",
        scrub_closed: "Assembled",
        scrub_open: "Exploded",
        menu_eyebrow: "From The Griddle · Libreville",
        menu_title: "Smash Burgers, Crispy Chicken & Combos",
        search_placeholder: "Search burgers, sauces...",
        cat_all: "All",
        cat_signature: "Signature",
        cat_double: "Double Smash",
        cat_chicken: "Chicken",
        cat_menus: "Combos & Fries",
        btn_add: "Add",
        btn_added: "Added ✓",
        btn_customize: "Customize",
        mascot_caption: "The Mascot is here this Saturday!",
        mascot_badge: "Libreville Party · Live DJ Set",
        mascot_title: "Join us for joy, live music, and hot burgers.",
        mascot_desc: "Every Saturday from 6 PM to 9 PM, our official Burgys Mascot and resident DJ bring the energy to Libreville with photos, Afrobeat sets, and weekend specials.",
        crew_caption: "Grill Crew & Resident DJ · Live 6 PM to 9 PM",
        stack_tag: "Saturday Promo Code",
        stack_title: "Live DJ Set + Photo with the Mascot",
        stack_body: "Apply promo code SAMEDIDJ in your bag for 15% off during the Saturday session.",
        notify_label: "Notify me for the next Mascot & DJ night",
        notify_sub: "Alert saved directly to your Burgys account",
        loc_eyebrow: "Our Libreville Counters",
        loc_title: "Three Locations, Same Flame",
        loc_1_addr: "Rue des Écoles, Opposite Carrefour Louis, Libreville",
        loc_2_addr: "Boulevard de l'Indépendance, Glass District, Libreville",
        loc_3_addr: "Carrefour Gigi, Cap Estérias Road, Akanda",
        loc_hours_daily: "Mon - Sun: 11:30 AM - 11:30 PM",
        loc_hours_weekend: "Tue - Sun: 12:00 PM - 11:00 PM",
        cat_eyebrow: "Catering & Private Events",
        cat_title: "Book Burgys for Your Event",
        cat_subtitle: "Birthday party with the Mascot, office lunch, or private event in Libreville. Direct reply from our kitchen team.",
        form_name: "Full Name *",
        form_phone: "Gabon Phone (+241) *",
        form_email: "Email Address *",
        form_guests: "Guest Count",
        form_message: "Event Details *",
        form_submit: "Send Inquiry",
        footer_tagline: "Fresh smash burgers, official mascot, and DJ nights in Libreville, Gabon. Follow @burgys.gabon.",
        footer_col_nav: "Navigation",
        footer_col_contact: "Direct Contact",
        footer_col_legal: "Information",
        legal_privacy: "Privacy Policy",
        legal_terms: "Terms & Conditions",
        footer_rights: "All rights reserved.",
        cart_title: "Your Burgys Bag",
        checkout_zone: "Pickup or Libreville Zone",
        checkout_landmark_ph: "Landmark (e.g. Opposite pharmacy, blue gate)",
        checkout_payment: "Payment Method",
        checkout_name_ph: "Your name *",
        checkout_phone_ph: "Phone +241 *",
        cart_total: "Total",
        checkout_submit: "Place Order",
        tracker_title: "Live Order Tracking",
        acc_modal_title: "My Account & Burgys Loyalty Card",
        cookie_text: "Burgys uses secure local storage to keep your bag, language preference (FR/EN/Fang), and loyalty stamps synced.",
        cookie_accept: "Accept"
      },
      fang: {
        nav_menu: "Bidzi bi Burgys",
        nav_mascot: "Mascotte & DJ",
        nav_locations: "Mebô'ô mañ",
        nav_catering: "Nsamba",
        btn_account: "Ndap Jam",
        btn_manager: "Nti Ésaé",
        btn_bag: "Nkuk bidzi",
        kitchen_paused_msg: "Bôt be ne abui éyoñ dzi : bi tele mekômô me internet éyoñ dzi.",
        hero_eyebrow: "Libreville · @burgys.gabon",
        hero_title_1: "Mba smash burger,",
        hero_title_2: "a yam a ndôan.",
        hero_subtitle: "Mbaŋa bese ya beurre, tsit nyat biba'a, fromage cheddar, anyɔŋ evele a mekôa me Burgys.",
        hero_cta_order: "Kômô éyoñ dzi",
        hero_cta_track: "Yén nkômô wam",
        spec_1: "Bidzi bi mfefé môs ase",
        spec_2: "Airtel, Moov & Moni",
        spec_3: "Bi kele mebô'ô mese",
        stage_hint: "Tindi asu na ô yén bidzi bise",
        btn_explode: "Ndzam Yén",
        btn_assemble: "Tôkan",
        btn_add_signature: "+ Double Burgys (5 500 FCFA)",
        scrub_closed: "É tôkan",
        scrub_open: "É ndzam",
        menu_eyebrow: "Bidzi bi Ndôan · Libreville",
        menu_title: "Smash Burgers, Kup & Menus",
        search_placeholder: "Jeñ burger nge mekôa...",
        cat_all: "Bise",
        cat_signature: "Signature",
        cat_double: "Double Smash",
        cat_chicken: "Kup",
        cat_menus: "Menus & Mban",
        btn_add: "Futi",
        btn_added: "É ne été ✓",
        btn_customize: "Kômô",
        mascot_caption: "Le Mascot a ne va môs samedi !",
        mascot_badge: "Alu Libreville · DJ a ne va",
        mascot_title: "Za'a ne bi bo mevak a besik.",
        mascot_desc: "Môs samedi ase, 18h akekui 21h, Mascotte Burgys a DJ ba bo mevak Libreville. Bifôtô, besik afrobeat a bidzi bi mbamba.",
        crew_caption: "Bekômô bidzi & DJ · 18h akekui 21h",
        stack_tag: "Code Promo Samedi",
        stack_title: "DJ Live + Bifôtô a Mascotte",
        stack_body: "Futi code SAMEDIDJ asu na ô kômô a tañ é ne tyôtyoé (-15%).",
        notify_label: "Liti ma éyoñ Mascotte & DJ ba zu",
        notify_sub: "Bi ba'ale nkôbô wôé ndap jôé",
        loc_eyebrow: "Mebô'ô mañ Libreville",
        loc_title: "Mebô'ô Melal, Ndôan Da",
        loc_1_addr: "Rue des Écoles, Carrefour Louis, Libreville",
        loc_2_addr: "Boulevard de l'Indépendance, Glass, Libreville",
        loc_3_addr: "Carrefour Gigi, Akanda",
        loc_hours_daily: "Môs Ôsu - Sonde : 11h30 - 23h30",
        loc_hours_weekend: "Môs Biba'a - Sonde : 12h00 - 23h00",
        cat_eyebrow: "Nsamba & Abôk",
        cat_title: "Kômô Burgys asu Abôk dôé",
        cat_subtitle: "Abôk a Mascotte, bidzi bi ésaé nge alu mevak Libreville.",
        form_name: "Eyôl dôé *",
        form_phone: "Nsinga Gabon (+241) *",
        form_email: "Kalate éfas (Email) *",
        form_guests: "Tañ bôt",
        form_message: "Mam me abôk dôé *",
        form_submit: "Lôm nkôbô",
        footer_tagline: "Smash burgers mfefé, Mascotte a alu DJ Libreville, Gabon. @burgys.gabon.",
        footer_col_nav: "Mezen",
        footer_col_contact: "Nkôbô",
        footer_col_legal: "Mefônan",
        legal_privacy: "Mba'alan meyôl",
        legal_terms: "Metyi ma'a",
        footer_rights: "Metyi mese me ne mba'alan.",
        cart_title: "Nkuk Bidzi Wôé",
        checkout_zone: "Vôme wa zu nyoñ",
        checkout_landmark_ph: "Vôme bôt ba yeme (ex: Face pharmacie)",
        checkout_payment: "Aval wa ya'an",
        checkout_name_ph: "Eyôl dôé *",
        checkout_phone_ph: "Nsinga +241 *",
        cart_total: "Tañ ése",
        checkout_submit: "Kômô bidzi",
        tracker_title: "Yén Nkômô Wôé",
        acc_modal_title: "Ndap Jam & Carte Fidélité Burgys",
        cookie_text: "Burgys a ba'ale nkuk bidzi wôé a nkôbô wôé (FR/EN/Fang).",
        cookie_accept: "Ka'ale"
      }
    };

    // =========================================================================
    // 2. MENU ITEMS (WITH REAL LIBREVILLE FCFA PRICING & LIVE STOCK STATUS)
    // =========================================================================
    let MENU_ITEMS = [
      {
        id: 'double-burgys',
        category: 'double',
        price: 5500,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Le Double Smash Burgys', en: 'The Double Smash Burgys', fang: 'Double Smash Burgys' },
        desc: {
          fr: 'Double steak de bœuf frais smashé, double cheddar affiné, laitue croquante, tomate fraîche, oignon rouge et sauce crémeuse Burgys.',
          en: 'Double fresh smashed beef patties, double aged cheddar, crisp lettuce, fresh tomato, red onion, and creamy Burgys sauce.',
          fang: 'Tsit nyat biba’a, cheddar biba’a, efie, tomate, anyɔŋ evele a nnam mbaŋa Burgys.'
        }
      },
      {
        id: 'signature-penja',
        category: 'signature',
        price: 6200,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1594212699903-ec8a3eca50f5?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Signature Poivre de Penja', en: 'Penja Pepper Signature', fang: 'Signature Ndôan Penja' },
        desc: {
          fr: 'Bœuf caramélisé à la flamme, bacon de bœuf fumé, oignons rouges confits et crème au poivre noir de Penja.',
          en: 'Flame-caramelized beef, smoked beef bacon, confit red onions, and Penja black pepper cream.',
          fang: 'Tsit nyat a ndôan, bacon nyat, anyɔŋ evele a mekôa me ndôan Penja.'
        }
      },
      {
        id: 'classic-comptoir',
        category: 'signature',
        price: 4200,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1550547660-d9450f859349?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Le Classique Comptoir', en: 'The Counter Classic', fang: 'Smash Burger ya Ndap' },
        desc: {
          fr: 'Steak smashé de 125g, cheddar fondant, laitue croquante, rondelles d’oignon rouge et brioche au sésame toastée.',
          en: '125g smashed beef patty, melted cheddar, crisp lettuce, red onion rings, and toasted sesame brioche.',
          fang: 'Tsit nyat 125g, cheddar, efie, anyɔŋ evele a mbaŋa bese.'
        }
      },
      {
        id: 'crispy-chicken',
        category: 'chicken',
        price: 4800,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1606755962773-d324e0a13086?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Le Poulet Croustillant DJ', en: 'DJ Crispy Chicken Burger', fang: 'Burger Kup DJ' },
        desc: {
          fr: 'Filet de poulet mariné 24h et pané minute, coleslaw croquant, cheddar fondant et sauce miel-piment doux.',
          en: '24-hour marinated crispy chicken breast, crunchy slaw, melted cheddar, and sweet chili honey glaze.',
          fang: 'Kup a yam mbamba, cheddar, bikôa a mekôa me wôé a ndôan.'
        }
      },
      {
        id: 'menu-duo-mascot',
        category: 'menus',
        price: 9500,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1561758033-d89a9ad46330?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Menu Duo Mascotte & DJ', en: 'Mascot & DJ Duo Feast', fang: 'Menu Biba’a Mascotte & DJ' },
        desc: {
          fr: '2 Smash Burgers au choix + 2 portions de frites au romarin + 2 boissons bissap gingembre fraîches.',
          en: '2 Smash Burgers of choice + 2 rosemary hand-cut fries + 2 fresh hibiscus ginger coolers.',
          fang: 'Smash Burgers biba’a + Mban biba’a + Foléré a djindja biba’a.'
        }
      },
      {
        id: 'frites-cheddar',
        category: 'menus',
        price: 2500,
        inStock: true,
        image: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?auto=format&fit=crop&w=800&q=80',
        name: { fr: 'Frites Maison & Cheddar Chaud', en: 'House Fries & Warm Cheddar', fang: 'Mban & Cheddar Ayôñ' },
        desc: {
          fr: 'Pommes de terre coupées au couteau, double cuisson croustillante, fleur de sel et sauce cheddar.',
          en: 'Hand-cut potatoes double-cooked crisp with sea salt and warm aged cheddar sauce.',
          fang: 'Mban mi ntyi’an biyoñ biba’a a nku a fromage cheddar.'
        }
      }
    ];

    // =========================================================================
    // 3. APPLICATION STATE & FIREBASE AUTH / FIRESTORE INITIALIZATION
    // =========================================================================
    let currentLang = localStorage.getItem('burgys_lang') || 'fr';
    if (!I18N[currentLang]) currentLang = 'fr';
    let currentCat = 'all';
    let searchQuery = '';
    let cart = JSON.parse(localStorage.getItem('burgys_cart') || '[]');
    let favorites = new Set(JSON.parse(localStorage.getItem('burgys_favs') || '[]'));
    let activePromo = null;
    let kitchenPaused = false;
    let soundChimeEnabled = true;

    // Customer & Admin State
    let currentUser = null;
    let userProfile = JSON.parse(localStorage.getItem('burgys_profile') || 'null');
    let isAdminLoggedIn = localStorage.getItem('burgys_admin') === '1';
    let allOrders = JSON.parse(localStorage.getItem('burgys_orders_local') || '[]');
    let promoCodes = {
      SAMEDIDJ: { type: 'percent', value: 15 },
      BIENVENUE: { type: 'fixed', value: 1000 }
    };

    let db = null;
    let auth = null;
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'burgys-libreville-prod';

    // Web Audio Chime for Manager New Order Alert
    function playOrderChime() {
      if (!soundChimeEnabled) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(587.33, ctx.currentTime);
        osc.frequency.setValueAtTime(880, ctx.currentTime + 0.14);
        gain.gain.setValueAtTime(0.18, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.45);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.45);
      } catch (e) {}
    }

    // Initialize Firebase Auth & Cloud Firestore
    try {
      if (typeof __firebase_config !== 'undefined' && __firebase_config) {
        const app = initializeApp(JSON.parse(__firebase_config));
        auth = getAuth(app);
        db = getFirestore(app);

        (async () => {
          try {
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
              await signInWithCustomToken(auth, __initial_auth_token);
            } else if (!auth.currentUser) {
              await signInAnonymously(auth);
            }
          } catch (e) {}
        })();

        onAuthStateChanged(auth, (user) => {
          currentUser = user;
          if (!user || !db) return;

          // Listen to public orders stream
          const ordersRef = collection(db, 'artifacts', appId, 'public', 'data', 'orders');
          let firstLoad = true;
          onSnapshot(
            ordersRef,
            (snap) => {
              const incoming = [];
              snap.forEach((d) => incoming.push({ docId: d.id, ...d.data() }));
              incoming.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
              if (!firstLoad && incoming.length > allOrders.length && isAdminLoggedIn) {
                playOrderChime();
                showToast('Nouvelle commande reçue en cuisine !');
              }
              firstLoad = false;
              allOrders = incoming;
              localStorage.setItem('burgys_orders_local', JSON.stringify(allOrders));
              renderTrackerModal();
              renderAdminModal();
              renderAccountModal();
            },
            () => {}
          );

          // Listen to store config (kitchen pause, promos, stock)
          const cfgRef = doc(db, 'artifacts', appId, 'public', 'data', 'config', 'store');
          onSnapshot(
            cfgRef,
            (snap) => {
              if (!snap.exists()) return;
              const data = snap.data();
              kitchenPaused = Boolean(data.kitchenPaused);
              document.getElementById('kitchen-paused-banner').classList.toggle('hidden', !kitchenPaused);
              if (data.promoCodes) promoCodes = { ...promoCodes, ...data.promoCodes };
              if (data.stockMap) {
                MENU_ITEMS.forEach((m) => {
                  if (typeof data.stockMap[m.id] === 'boolean') m.inStock = data.stockMap[m.id];
                });
                renderMenuCards();
              }
              renderAdminModal();
            },
            () => {}
          );
        });
      }
    } catch (e) {}

    // =========================================================================
    // 4. STUDIO-QUALITY 9-LAYER PHOTOREALISTIC EXPLODED BURGER (FROM video_1.mov)
    // =========================================================================
    function initStudioExplodedBurger() {
      const container = document.getElementById('studio-burger-container');
      const canvas = document.getElementById('studio-burger-canvas');
      const slider = document.getElementById('burger-explode-slider');
      const toggleBtn = document.getElementById('toggle-explode-btn');
      const toggleLabel = document.getElementById('explode-btn-label');
      const detailPill = document.getElementById('ingredient-detail-pill');
      const detailTitle = document.getElementById('ing-detail-title');
      const detailDesc = document.getElementById('ing-detail-desc');
      if (!container || !canvas) return;

      const ctx = canvas.getContext('2d');

      // 9 Exact Layers from video_1.mov with Trilingual Labels & Culinary Notes
      const LAYERS = [
        {
          id: 'bun_top',
          side: 'right',
          assembledY: -94,
          explodedY: -188,
          label: { fr: 'Pain au sésame doré', en: 'Toasted sesame bun', fang: 'Mbaŋa bese ya beurre' },
          note: { fr: 'Brioche pétrie chaque nuit et dorée au beurre frais', en: 'Nightly baked brioche glazed with fresh butter', fang: 'Mbaŋa ba kômô alu ése a beurre' }
        },
        {
          id: 'sauce',
          side: 'right',
          assembledY: -54,
          explodedY: -140,
          label: { fr: 'Sauce crémeuse maison', en: 'Creamy signature sauce', fang: 'Nnam mbaŋa Burgys' },
          note: { fr: 'Émulsion onctueuse aux herbes et épices douces', en: 'Velvety house herb and mild spice emulsion', fang: 'Mekôa me Burgys me ne mbamba' }
        },
        {
          id: 'lettuce_top',
          side: 'left',
          assembledY: -34,
          explodedY: -98,
          label: { fr: 'Laitue croquante supérieure', en: 'Upper crisp lettuce', fang: 'Efie yôp' },
          note: { fr: 'Feuilles de laitue frisée fraîchement lavées', en: 'Chilled, crisp curly butter lettuce leaves', fang: 'Bikôa bi mfefé' }
        },
        {
          id: 'onion',
          side: 'right',
          assembledY: -16,
          explodedY: -54,
          label: { fr: "Rondelles d'oignon rouge", en: 'Red onion rings', fang: 'Anyɔŋ evele' },
          note: { fr: 'Tranches fines d’oignon rouge croquant', en: 'Crisp concentric purple-red onion slices', fang: 'Anyɔŋ evele ya ntyi’an' }
        },
        {
          id: 'tomato',
          side: 'right',
          assembledY: 2,
          explodedY: -10,
          label: { fr: 'Tranches de tomate fraîche', en: 'Fresh tomato slices', fang: 'Tomate efie' },
          note: { fr: 'Tomates mûries au soleil coupées épais', en: 'Thick-sliced vine-ripened red tomatoes', fang: 'Tomate evele ya mfefé' }
        },
        {
          id: 'cheese',
          side: 'left',
          assembledY: 20,
          explodedY: 36,
          label: { fr: 'Cheddar affiné fondant', en: 'Melted aged cheddar', fang: 'Fromage enyɔŋ' },
          note: { fr: 'Cheddar doré fondu directement sur la plaque', en: 'Rich golden cheddar melted over the sear', fang: 'Fromage cheddar a nyɔŋ a ndôan' }
        },
        {
          id: 'patty',
          side: 'right',
          assembledY: 42,
          explodedY: 86,
          label: { fr: 'Steak de bœuf grillé', en: 'Flame-grilled beef patty', fang: 'Tsit nyat' },
          note: { fr: '100% bœuf frais saisi à 230°C pour une croûte juteuse', en: '100% fresh beef seared at 230°C for a juicy crust', fang: 'Tsit nyat mfefé ba yam a ndôan' }
        },
        {
          id: 'lettuce_bottom',
          side: 'left',
          assembledY: 66,
          explodedY: 136,
          label: { fr: 'Laitue croquante inférieure', en: 'Lower crisp lettuce', fang: 'Efie si' },
          note: { fr: 'Lit de laitue protégeant le pain inférieur', en: 'Crisp lettuce bed keeping the base bun toasted', fang: 'Bikôa bi si bi ba’ale mbaŋa' }
        },
        {
          id: 'bun_bottom',
          side: 'right',
          assembledY: 86,
          explodedY: 182,
          label: { fr: 'Pain inférieur grillé', en: 'Toasted base bun', fang: 'Mbaŋa si' },
          note: { fr: 'Talon de brioche toasté doré au beurre', en: 'Butter-toasted brioche heel bun', fang: 'Mbaŋa si ya beurre' }
        }
      ];

      // Pre-render High-DPI Photorealistic Food Sprites once for zero-lag 60fps compositing
      function bakeSprite(w, h, drawFn) {
        const off = document.createElement('canvas');
        off.width = w * 2;
        off.height = h * 2;
        const octx = off.getContext('2d');
        octx.scale(2, 2);
        drawFn(octx, w, h);
        return off;
      }

      const sprites = {
        bun_top: bakeSprite(320, 130, (c, w, h) => {
          const cx = w / 2;
          // Soft drop shadow
          c.save();
          c.beginPath();
          c.moveTo(32, 96);
          c.bezierCurveTo(32, 16, w - 32, 16, w - 32, 96);
          c.quadraticCurveTo(cx, 114, 32, 96);
          c.closePath();

          const grad = c.createRadialGradient(cx - 28, 34, 14, cx, 66, 155);
          grad.addColorStop(0, '#F5B056');
          grad.addColorStop(0.45, '#D47624');
          grad.addColorStop(0.85, '#9C4611');
          grad.addColorStop(1, '#682A08');
          c.fillStyle = grad;
          c.fill();

          // Glossy studio top rim highlight
          c.strokeStyle = 'rgba(255, 232, 190, 0.45)';
          c.lineWidth = 2;
          c.stroke();

          // Subtle baked crust grain
          for (let i = 0; i < 650; i++) {
            c.fillStyle = i % 2 === 0 ? 'rgba(90, 35, 8, 0.08)' : 'rgba(255, 224, 175, 0.08)';
            c.fillRect(42 + Math.random() * (w - 84), 24 + Math.random() * 72, 1.8, 1.8);
          }

          // Teardrop toasted sesame seeds
          const seeds = [
            [115, 34, -0.3], [150, 28, 0.1], [186, 30, 0.4], [218, 40, 0.6],
            [92, 48, -0.5], [132, 46, -0.15], [168, 44, 0.2], [204, 49, 0.45],
            [74, 64, -0.6], [112, 62, -0.25], [148, 60, 0.05], [184, 61, 0.3], [224, 64, 0.55],
            [95, 77, -0.4], [134, 76, -0.1], [170, 75, 0.18], [208, 77, 0.4]
          ];
          seeds.forEach(([sx, sy, rot]) => {
            c.save();
            c.translate(sx, sy);
            c.rotate(rot);
            c.fillStyle = 'rgba(70, 28, 5, 0.45)';
            c.beginPath();
            c.ellipse(0, 1.5, 5.2, 2.7, 0, 0, Math.PI * 2);
            c.fill();
            const sg = c.createLinearGradient(-4, -2, 4, 2);
            sg.addColorStop(0, '#FFFBEB');
            sg.addColorStop(1, '#FDE68A');
            c.fillStyle = sg;
            c.beginPath();
            c.ellipse(0, 0, 5, 2.5, 0, 0, Math.PI * 2);
            c.fill();
            c.restore();
          });
          c.restore();
        }),

        sauce: bakeSprite(300, 48, (c, w, h) => {
          const cx = w / 2;
          c.beginPath();
          c.moveTo(34, 20);
          for (let x = 34; x <= w - 34; x += 14) {
            const wave = Math.sin(x * 0.11) * 4.5;
            c.quadraticCurveTo(x + 7, 10 + wave, x + 14, 18 - wave * 0.5);
          }
          c.quadraticCurveTo(w - 22, 28, w - 36, 33);
          for (let x = w - 36; x >= 34; x -= 16) {
            const drip = Math.cos(x * 0.13) * 5;
            c.quadraticCurveTo(x - 8, 39 + drip, x - 16, 32);
          }
          c.closePath();

          const grad = c.createLinearGradient(0, 10, 0, 38);
          grad.addColorStop(0, '#FFFDF7');
          grad.addColorStop(0.55, '#F5EBD6');
          grad.addColorStop(1, '#D8C7A8');
          c.fillStyle = grad;
          c.fill();

          // Glossy specular highlight
          c.strokeStyle = 'rgba(255, 255, 255, 0.85)';
          c.lineWidth = 1.6;
          c.stroke();
        }),

        lettuce: bakeSprite(336, 56, (c, w, h) => {
          c.beginPath();
          c.moveTo(20, 28);
          for (let x = 20; x <= w - 20; x += 12) {
            const r = Math.sin(x * 0.18) * 8 + Math.cos(x * 0.31) * 4;
            c.quadraticCurveTo(x + 6, 12 + r, x + 12, 24 - r * 0.4);
          }
          for (let x = w - 20; x >= 20; x -= 12) {
            const r = Math.cos(x * 0.19) * 8 + Math.sin(x * 0.29) * 4;
            c.quadraticCurveTo(x - 6, 44 + r, x - 12, 33);
          }
          c.closePath();

          const grad = c.createLinearGradient(0, 10, 0, 46);
          grad.addColorStop(0, '#86EFAC');
          grad.addColorStop(0.45, '#22C55E');
          grad.addColorStop(1, '#14532D');
          c.fillStyle = grad;
          c.fill();

          c.strokeStyle = 'rgba(187, 247, 208, 0.65)';
          c.lineWidth = 1.4;
          c.stroke();
        }),

        onion: bakeSprite(300, 48, (c, w, h) => {
          // Two overlapping crisp purple-red onion rings
          [
            [116, 24, 62, 15],
            [184, 25, 62, 15]
          ].forEach(([ox, oy, rx, ry]) => {
            c.save();
            c.beginPath();
            c.ellipse(ox, oy, rx, ry, 0, 0, Math.PI * 2);
            c.fillStyle = '#F3E8FF';
            c.fill();
            c.lineWidth = 4.5;
            c.strokeStyle = '#7E22CE';
            c.stroke();

            c.beginPath();
            c.ellipse(ox, oy, rx - 11, ry - 3, 0, 0, Math.PI * 2);
            c.lineWidth = 2.5;
            c.strokeStyle = '#A855F7';
            c.stroke();
            c.restore();
          });
        }),

        tomato: bakeSprite(304, 46, (c, w, h) => {
          [
            [112, 23, 66, 14],
            [192, 24, 66, 14]
          ].forEach(([tx, ty, rx, ry]) => {
            c.save();
            c.beginPath();
            c.ellipse(tx, ty, rx, ry, 0, 0, Math.PI * 2);
            const tg = c.createRadialGradient(tx, ty - 2, 6, tx, ty, rx);
            tg.addColorStop(0, '#FCA5A5');
            tg.addColorStop(0.55, '#EF4444');
            tg.addColorStop(0.9, '#B91C1C');
            tg.addColorStop(1, '#7F1D1D');
            c.fillStyle = tg;
            c.fill();
            c.lineWidth = 1.5;
            c.strokeStyle = 'rgba(254, 202, 202, 0.5)';
            c.stroke();
            c.restore();
          });
        }),

        cheese: bakeSprite(316, 62, (c, w, h) => {
          const cx = w / 2;
          c.beginPath();
          c.moveTo(34, 16);
          c.lineTo(w - 34, 16);
          c.quadraticCurveTo(w - 28, 28, w - 38, 32);
          // Classic melted front cheddar corner triangle
          c.lineTo(cx + 38, 30);
          c.quadraticCurveTo(cx + 6, 56, cx, 56);
          c.quadraticCurveTo(cx - 6, 56, cx - 38, 30);
          c.lineTo(38, 32);
          c.quadraticCurveTo(28, 28, 34, 16);
          c.closePath();

          const cg = c.createLinearGradient(0, 14, 0, 56);
          cg.addColorStop(0, '#FDE047');
          cg.addColorStop(0.45, '#F59E0B');
          cg.addColorStop(1, '#B45309');
          c.fillStyle = cg;
          c.fill();

          c.strokeStyle = 'rgba(254, 249, 195, 0.65)';
          c.lineWidth = 1.4;
          c.stroke();
        }),

        patty: bakeSprite(324, 68, (c, w, h) => {
          const cx = w / 2;
          c.beginPath();
          c.roundRect(26, 14, w - 52, 40, 20);
          const pg = c.createLinearGradient(0, 12, 0, 56);
          pg.addColorStop(0, '#6E351B');
          pg.addColorStop(0.45, '#4A2110');
          pg.addColorStop(1, '#260F06');
          c.fillStyle = pg;
          c.fill();

          // Char-grill sear marks & caramelized crust pockets
          c.save();
          c.clip();
          for (let i = 0; i < 420; i++) {
            c.fillStyle = i % 3 === 0 ? 'rgba(20, 7, 2, 0.35)' : 'rgba(168, 92, 50, 0.22)';
            c.beginPath();
            c.arc(28 + Math.random() * (w - 56), 14 + Math.random() * 40, 1.5 + Math.random() * 3.2, 0, Math.PI * 2);
            c.fill();
          }
          // Diagonal flame grill marks
          c.strokeStyle = 'rgba(18, 6, 2, 0.55)';
          c.lineWidth = 4;
          for (let gx = 48; gx < w - 48; gx += 32) {
            c.beginPath();
            c.moveTo(gx, 14);
            c.lineTo(gx - 12, 54);
            c.stroke();
          }
          c.restore();
        }),

        bun_bottom: bakeSprite(308, 62, (c, w, h) => {
          const cx = w / 2;
          c.beginPath();
          c.moveTo(34, 16);
          c.quadraticCurveTo(cx, 24, w - 34, 16);
          c.lineTo(w - 42, 42);
          c.quadraticCurveTo(cx, 54, 42, 42);
          c.closePath();

          const bg = c.createLinearGradient(0, 16, 0, 50);
          bg.addColorStop(0, '#F3C683');
          bg.addColorStop(0.45, '#D47B2A');
          bg.addColorStop(1, '#8C3F10');
          c.fillStyle = bg;
          c.fill();
        })
      };

      const spriteMap = {
        bun_top: sprites.bun_top,
        sauce: sprites.sauce,
        lettuce_top: sprites.lettuce,
        onion: sprites.onion,
        tomato: sprites.tomato,
        cheese: sprites.cheese,
        patty: sprites.patty,
        lettuce_bottom: sprites.lettuce,
        bun_bottom: sprites.bun_bottom
      };

      // Interactive State
      let targetExplosion = 0;
      let currentExplosion = 0;
      let pointerOffsetX = 0;
      let pointerOffsetY = 0;
      let dragging = false;
      let dragStartY = 0;
      let dragStartVal = 0;
      let selectedLayerId = null;
      let labelHitboxes = [];

      function setExplosionTarget(val) {
        targetExplosion = Math.max(0, Math.min(1, val));
        slider.value = Math.round(targetExplosion * 100);
        const isOpen = targetExplosion > 0.5;
        toggleBtn.setAttribute('aria-pressed', String(isOpen));
        toggleLabel.textContent = isOpen ? I18N[currentLang].btn_assemble : I18N[currentLang].btn_explode;
        if (!isOpen) {
          selectedLayerId = null;
          detailPill.classList.add('hidden');
        }
      }

      toggleBtn.addEventListener('click', () => {
        setExplosionTarget(targetExplosion > 0.5 ? 0 : 1);
      });

      slider.addEventListener('input', () => {
        setExplosionTarget(Number(slider.value) / 100);
      });

      // Pointer / Touch Drag Vertical Scrub + Parallax + Label Click
      function handlePointerDown(clientX, clientY) {
        const rect = canvas.getBoundingClientRect();
        const x = clientX - rect.left;
        const y = clientY - rect.top;

        // Check if user clicked an architectural callout label
        for (const hb of labelHitboxes) {
          if (x >= hb.x && x <= hb.x + hb.w && y >= hb.y && y <= hb.y + hb.h) {
            selectedLayerId = hb.id;
            const layer = LAYERS.find((l) => l.id === hb.id);
            if (layer) {
              detailTitle.textContent = layer.label[currentLang];
              detailDesc.textContent = layer.note[currentLang];
              detailPill.classList.remove('hidden');
            }
            return;
          }
        }

        dragging = true;
        dragStartY = clientY;
        dragStartVal = targetExplosion;
      }

      function handlePointerMove(clientX, clientY) {
        const rect = canvas.getBoundingClientRect();
        const nx = ((clientX - rect.left) / rect.width - 0.5) * 2;
        const ny = ((clientY - rect.top) / rect.height - 0.5) * 2;
        pointerOffsetX = nx * 10;
        pointerOffsetY = ny * 6;

        if (dragging) {
          const dy = clientY - dragStartY;
          setExplosionTarget(dragStartVal + dy / 170);
        }
      }

      function handlePointerUp(clientX, clientY) {
        if (dragging && Math.abs(clientY - dragStartY) < 5) {
          // Quick tap toggles explosion smoothly
          setExplosionTarget(targetExplosion > 0.5 ? 0 : 1);
        }
        dragging = false;
      }

      canvas.addEventListener('mousedown', (e) => handlePointerDown(e.clientX, e.clientY));
      window.addEventListener('mousemove', (e) => handlePointerMove(e.clientX, e.clientY));
      window.addEventListener('mouseup', (e) => {
        if (dragging) handlePointerUp(e.clientX, e.clientY);
      });

      canvas.addEventListener('touchstart', (e) => {
        if (e.touches.length === 1) handlePointerDown(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      canvas.addEventListener('touchmove', (e) => {
        if (e.touches.length === 1) handlePointerMove(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      canvas.addEventListener('touchend', (e) => {
        if (dragging) {
          const t = e.changedTouches[0];
          handlePointerUp(t.clientX, t.clientY);
        }
      });

      function resizeCanvas() {
        const rect = container.getBoundingClientRect();
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = rect.width * dpr;
        canvas.height = rect.height * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }
      resizeCanvas();
      window.addEventListener('resize', resizeCanvas);

      // 60fps Studio Compositor Loop
      let startTime = performance.now();
      function drawFrame(now) {
        requestAnimationFrame(drawFrame);
        const elapsed = (now - startTime) * 0.001;
        const w = container.clientWidth;
        const h = container.clientHeight;
        if (!w || !h) return;

        // Smooth spring easing toward targetExplosion
        currentExplosion += (targetExplosion - currentExplosion) * 0.11;

        ctx.clearRect(0, 0, w, h);

        const isMobile = w < 540;
        const scale = isMobile ? 0.68 : 0.94;
        const centerX = w * 0.5 + pointerOffsetX * 0.6;
        const centerY = h * 0.48 + Math.sin(elapsed * 2.1) * 4 + pointerOffsetY * 0.5;

        // Warm golden studio floor contact shadow beneath bottom bun
        const floorY = centerY + (86 + (182 - 86) * currentExplosion) * scale + 28 * scale;
        const floorGrad = ctx.createRadialGradient(centerX, floorY, 8, centerX, floorY, 155 * scale);
        floorGrad.addColorStop(0, 'rgba(245, 158, 11, 0.34)');
        floorGrad.addColorStop(0.55, 'rgba(180, 83, 9, 0.14)');
        floorGrad.addColorStop(1, 'rgba(0, 0, 0, 0)');
        ctx.fillStyle = floorGrad;
        ctx.beginPath();
        ctx.ellipse(centerX, floorY, 155 * scale, 22 * scale, 0, 0, Math.PI * 2);
        ctx.fill();

        // Draw layers from bottom to top for realistic overlapping depth
        labelHitboxes = [];
        for (let i = LAYERS.length - 1; i >= 0; i--) {
          const layer = LAYERS[i];
          const sprite = spriteMap[layer.id];
          const sw = (sprite.width / 2) * scale;
          const sh = (sprite.height / 2) * scale;
          const depthFactor = (4 - i) * 0.35;
          const lx = centerX + pointerOffsetX * depthFactor * 0.25;
          const ly = centerY + (layer.assembledY + (layer.explodedY - layer.assembledY) * currentExplosion) * scale;

          ctx.save();
          if (selectedLayerId === layer.id) {
            ctx.shadowColor = 'rgba(250, 204, 21, 0.85)';
            ctx.shadowBlur = 22;
          } else {
            ctx.shadowColor = 'rgba(0, 0, 0, 0.62)';
            ctx.shadowBlur = 14;
            ctx.shadowOffsetY = 8 * scale;
          }
          ctx.drawImage(sprite, lx - sw / 2, ly - sh / 2, sw, sh);
          ctx.restore();

          // Architectural White Leader Lines & Callouts (Draws smoothly past 55% explosion, matching video_1.mov)
          const calloutAlpha = Math.max(0, Math.min(1, (currentExplosion - 0.52) / 0.38));
          if (calloutAlpha > 0.02) {
            const isRight = layer.side === 'right';
            const anchorX = lx + (isRight ? 74 * scale : -74 * scale);
            const elbowX = lx + (isRight ? (isMobile ? 105 : 155) : (isMobile ? -105 : -155));
            const labelText = layer.label[currentLang];

            ctx.save();
            ctx.globalAlpha = calloutAlpha;

            // Glowing anchor dot on ingredient
            ctx.fillStyle = selectedLayerId === layer.id ? '#FACC15' : '#FFFFFF';
            ctx.beginPath();
            ctx.arc(anchorX, ly, 3.2, 0, Math.PI * 2);
            ctx.fill();

            // Crisp 1.5px white leader line
            ctx.strokeStyle = selectedLayerId === layer.id ? '#FACC15' : 'rgba(255, 255, 255, 0.82)';
            ctx.lineWidth = 1.4;
            ctx.beginPath();
            ctx.moveTo(anchorX, ly);
            ctx.lineTo(anchorX + (elbowX - anchorX) * calloutAlpha, ly);
            ctx.stroke();

            // Editorial label typography
            const fontSize = isMobile ? 10 : 12.5;
            ctx.font = `700 ${fontSize}px "Plus Jakarta Sans", sans-serif`;
            ctx.fillStyle = selectedLayerId === layer.id ? '#FDE047' : '#FAF6F0';
            ctx.textAlign = isRight ? 'left' : 'right';
            ctx.textBaseline = 'middle';
            const textX = elbowX + (isRight ? 8 : -8);
            ctx.fillText(labelText, textX, ly);

            // Store clickable hitbox for ingredient inspection
            const textMetrics = ctx.measureText(labelText);
            const boxW = textMetrics.width + 16;
            const boxX = isRight ? textX - 4 : textX - boxW + 4;
            labelHitboxes.push({ id: layer.id, x: boxX, y: ly - 13, w: boxW, h: 26 });

            ctx.restore();
          }
        }
      }

      requestAnimationFrame(drawFrame);
    }

    // =========================================================================
    // 5. #4 CONFETTI BURST ENGINE
    // =========================================================================
    function triggerConfetti() {
      const canvas = document.getElementById('confetti-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const palette = ['#E32219', '#F59E0B', '#16A34A', '#FFFFFF', '#141210'];
      const particles = Array.from({ length: 68 }, () => ({
        x: canvas.width * 0.5 + (Math.random() - 0.5) * 180,
        y: canvas.height * 0.45,
        vx: (Math.random() - 0.5) * 12,
        vy: -Math.random() * 11 - 4,
        size: 5 + Math.random() * 6,
        color: palette[Math.floor(Math.random() * palette.length)],
        rot: Math.random() * Math.PI * 2,
        vRot: (Math.random() - 0.5) * 0.24,
        alpha: 1
      }));

      function step() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        let active = 0;
        for (const p of particles) {
          p.x += p.vx;
          p.y += p.vy;
          p.vy += 0.36;
          p.rot += p.vRot;
          p.alpha -= 0.015;
          if (p.alpha > 0) {
            active++;
            ctx.save();
            ctx.globalAlpha = p.alpha;
            ctx.translate(p.x, p.y);
            ctx.rotate(p.rot);
            ctx.fillStyle = p.color;
            ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.65);
            ctx.restore();
          }
        }
        if (active > 0) requestAnimationFrame(step);
        else ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
      requestAnimationFrame(step);
    }

    // =========================================================================
    // 6. #17 TOAST NOTIFICATION
    // =========================================================================
    let toastTimer = null;
    function showToast(text) {
      const toast = document.getElementById('burgys-toast');
      document.getElementById('toast-msg').textContent = text;
      toast.classList.add('visible');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove('visible'), 3200);
    }

    function formatFCFA(amount) {
      return Math.round(amount).toString().replace(/\B(?=(\d{3})+(?!\d))/g, ' ') + ' FCFA';
    }

    // =========================================================================
    // 7. MENU STOREFRONT & BURGER CUSTOMIZER
    // =========================================================================
    let customizerTargetItem = null;

    function openCustomizer(item) {
      customizerTargetItem = item;
      const modal = document.getElementById('customizer-modal');
      document.getElementById('cust-modal-title').textContent = item.name[currentLang];
      document.querySelectorAll('.cust-extra-cb').forEach((cb) => (cb.checked = false));
      updateCustomizerPrice();
      modal.classList.remove('hidden');
    }

    function updateCustomizerPrice() {
      if (!customizerTargetItem) return;
      let extraTotal = 0;
      document.querySelectorAll('.cust-extra-cb:checked').forEach((cb) => {
        extraTotal += Number(cb.getAttribute('data-extra-price') || 0);
      });
      document.getElementById('cust-live-price').textContent = formatFCFA(customizerTargetItem.price + extraTotal);
    }

    function renderMenuCards() {
      const grid = document.getElementById('menu-cards-grid');
      const dict = I18N[currentLang];

      const filtered = MENU_ITEMS.filter((item) => {
        if (currentCat !== 'all' && item.category !== currentCat) return false;
        if (searchQuery) {
          const hay = (item.name[currentLang] + ' ' + item.desc[currentLang]).toLowerCase();
          if (!hay.includes(searchQuery.toLowerCase())) return false;
        }
        return true;
      });

      grid.innerHTML = filtered
        .map((item) => {
          const isFav = favorites.has(item.id);
          const soldOut = !item.inStock;
          return `
            <article class="tilt-card bg-white border border-stone-200 rounded-xl shadow-sm flex flex-col justify-between ${soldOut ? 'opacity-70' : ''}" data-tilt-card>
              <div class="tilt-sheen"></div>
              <div>
                <div class="relative h-48 overflow-hidden bg-burgys-sand">
                  <img
                    src="${item.image}"
                    alt="${item.name[currentLang]}"
                    loading="lazy"
                    onerror="this.onerror=null;this.src='https://placehold.co/600x400/F2E9DC/141210?text=Burgys';"
                    class="w-full h-full object-cover transition-transform duration-500 hover:scale-105"
                  />
                  ${soldOut ? `<span class="absolute top-3 left-3 px-2.5 py-1 rounded bg-burgys-ink text-white text-[11px] font-extrabold uppercase">Épuisé</span>` : ''}
                  <button
                    type="button"
                    data-fav-id="${item.id}"
                    aria-label="Favori"
                    class="fav-btn absolute top-3 right-3 w-9 h-9 rounded-md bg-white/95 text-burgys-ink flex items-center justify-center shadow cursor-pointer"
                  >
                    <svg class="w-4 h-4 ${isFav ? 'text-burgys-red' : 'text-stone-600'}" viewBox="0 0 24 24" fill="${isFav ? '#E32219' : 'none'}" stroke="currentColor" stroke-width="2.3">
                      <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
                    </svg>
                  </button>
                </div>
                <div class="p-5">
                  <div class="flex items-start justify-between gap-2">
                    <h3 class="font-display font-bold text-lg text-burgys-ink leading-snug">${item.name[currentLang]}</h3>
                    <span class="font-extrabold text-sm text-burgys-red whitespace-nowrap">${formatFCFA(item.price)}</span>
                  </div>
                  <p class="text-xs sm:text-sm text-stone-600 mt-2 leading-relaxed">${item.desc[currentLang]}</p>
                </div>
              </div>
              <div class="px-5 pb-5 flex gap-2">
                ${
                  item.category !== 'menus'
                    ? `<button type="button" data-cust-id="${item.id}" ${soldOut ? 'disabled' : ''} class="cust-open-btn btn-arch px-3 py-2.5 border border-stone-300 hover:border-burgys-ink text-xs font-extrabold text-burgys-ink cursor-pointer">${dict.btn_customize}</button>`
                    : ''
                }
                <button
                  type="button"
                  data-add-id="${item.id}"
                  ${soldOut ? 'disabled' : ''}
                  class="add-cart-btn btn-arch flex-1 py-2.5 px-4 bg-burgys-ink hover:bg-burgys-red disabled:bg-stone-400 text-white text-xs sm:text-sm font-extrabold cursor-pointer"
                >
                  <span class="swap-label-wrap">
                    <span class="swap-text-primary">${dict.btn_add} · ${formatFCFA(item.price)}</span>
                    <span class="swap-text-secondary">${dict.btn_added}</span>
                  </span>
                </button>
              </div>
            </article>
          `;
        })
        .join('');

      // #1 3D Perspective Tilt
      grid.querySelectorAll('[data-tilt-card]').forEach((card) => {
        const sheen = card.querySelector('.tilt-sheen');
        card.addEventListener('mousemove', (e) => {
          const rect = card.getBoundingClientRect();
          const x = e.clientX - rect.left;
          const y = e.clientY - rect.top;
          const rx = (y / rect.height - 0.5) * -7;
          const ry = (x / rect.width - 0.5) * 7;
          card.style.transform = `perspective(900px) rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg)`;
          if (sheen) {
            sheen.style.setProperty('--mx', `${(x / rect.width) * 100}%`);
            sheen.style.setProperty('--my', `${(y / rect.height) * 100}%`);
          }
        });
        card.addEventListener('mouseleave', () => {
          card.style.transform = 'perspective(900px) rotateX(0deg) rotateY(0deg)';
        });
      });

      grid.querySelectorAll('.add-cart-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-add-id');
          addToCart(id, 0, '');
          btn.classList.add('is-swapped', 'bg-burgys-lettuce');
          setTimeout(() => btn.classList.remove('is-swapped', 'bg-burgys-lettuce'), 900);
        });
      });

      grid.querySelectorAll('.cust-open-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const item = MENU_ITEMS.find((m) => m.id === btn.getAttribute('data-cust-id'));
          if (item) openCustomizer(item);
        });
      });

      grid.querySelectorAll('.fav-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-fav-id');
          const svg = btn.querySelector('svg');
          svg.classList.remove('heart-spring');
          void svg.offsetWidth;
          svg.classList.add('heart-spring');
          if (favorites.has(id)) favorites.delete(id);
          else favorites.add(id);
          localStorage.setItem('burgys_favs', JSON.stringify([...favorites]));
          renderMenuCards();
        });
      });
    }

    // =========================================================================
    // 8. CART, GABON CHECKOUT, LIVE ORDER TRACKER & VERIFIED RATING
    // =========================================================================
    function addToCart(itemId, extraCost = 0, customNote = '') {
      if (kitchenPaused) {
        showToast(I18N[currentLang].kitchen_paused_msg);
        return;
      }
      const item = MENU_ITEMS.find((m) => m.id === itemId);
      if (!item || !item.inStock) return;
      const key = `${itemId}::${customNote}`;
      const existing = cart.find((c) => c.key === key);
      if (existing) existing.qty += 1;
      else cart.push({ key, id: itemId, extraCost, customNote, qty: 1 });
      localStorage.setItem('burgys_cart', JSON.stringify(cart));
      updateCartUI(true);
      showToast(`${item.name[currentLang]} — ${I18N[currentLang].btn_added}`);
    }

    function computeTotals() {
      const subtotal = cart.reduce((acc, entry) => {
        const item = MENU_ITEMS.find((m) => m.id === entry.id);
        return acc + (item ? (item.price + (entry.extraCost || 0)) * entry.qty : 0);
      }, 0);

      const zoneSelect = document.getElementById('delivery-zone');
      const selectedOpt = zoneSelect ? zoneSelect.options[zoneSelect.selectedIndex] : null;
      const deliveryFee = subtotal > 0 && selectedOpt ? Number(selectedOpt.getAttribute('data-fee') || 0) : 0;

      let discount = 0;
      if (activePromo && subtotal > 0) {
        discount = activePromo.type === 'percent' ? Math.round((subtotal * activePromo.value) / 100) : Math.min(subtotal, activePromo.value);
      }

      // Free burger loyalty redemption if user has >= 10 stamps
      if (userProfile && userProfile.useFreeReward && subtotal >= 4200) {
        discount += 4200;
      }

      const total = Math.max(0, subtotal - discount + deliveryFee);
      return { subtotal, deliveryFee, discount, total };
    }

    function updateCartUI(popBadge = false) {
      const countEl = document.getElementById('header-cart-count');
      const listEl = document.getElementById('cart-items-list');
      const totalQty = cart.reduce((acc, c) => acc + c.qty, 0);
      countEl.textContent = String(totalQty);

      if (popBadge) {
        countEl.classList.remove('num-pop');
        void countEl.offsetWidth;
        countEl.classList.add('num-pop');
      }

      if (cart.length === 0) {
        listEl.innerHTML = `<p class="text-sm text-stone-500 text-center py-10">Votre panier est vide.</p>`;
      } else {
        listEl.innerHTML = cart
          .map((entry, idx) => {
            const item = MENU_ITEMS.find((m) => m.id === entry.id);
            if (!item) return '';
            const unitPrice = item.price + (entry.extraCost || 0);
            return `
              <div class="bg-white border border-stone-200 rounded-lg p-3 flex items-center justify-between gap-2">
                <div>
                  <h4 class="font-bold text-xs sm:text-sm text-burgys-ink">${item.name[currentLang]}</h4>
                  ${entry.customNote ? `<span class="block text-[11px] text-stone-500">${entry.customNote}</span>` : ''}
                  <span class="text-xs font-extrabold text-burgys-red">${formatFCFA(unitPrice * entry.qty)}</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <button type="button" data-cart-idx="${idx}" data-delta="-1" class="w-7 h-7 rounded bg-burgys-sand font-extrabold text-sm cursor-pointer">-</button>
                  <span class="text-xs font-extrabold w-5 text-center">${entry.qty}</span>
                  <button type="button" data-cart-idx="${idx}" data-delta="1" class="w-7 h-7 rounded bg-burgys-sand font-extrabold text-sm cursor-pointer">+</button>
                </div>
              </div>
            `;
          })
          .join('');
      }

      const { subtotal, deliveryFee, discount, total } = computeTotals();
      document.getElementById('cart-subtotal-amount').textContent = formatFCFA(subtotal);
      document.getElementById('cart-delivery-amount').textContent = formatFCFA(deliveryFee);
      const discRow = document.getElementById('cart-discount-row');
      if (discount > 0) {
        discRow.classList.remove('hidden');
        document.getElementById('cart-discount-amount').textContent = `-${formatFCFA(discount)}`;
      } else {
        discRow.classList.add('hidden');
      }

      const totalEl = document.getElementById('cart-total-amount');
      totalEl.textContent = formatFCFA(total);
      if (popBadge) {
        totalEl.classList.remove('num-pop');
        void totalEl.offsetWidth;
        totalEl.classList.add('num-pop');
      }

      listEl.querySelectorAll('[data-cart-idx]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const idx = Number(btn.getAttribute('data-cart-idx'));
          const delta = Number(btn.getAttribute('data-delta'));
          if (!cart[idx]) return;
          cart[idx].qty += delta;
          if (cart[idx].qty <= 0) cart.splice(idx, 1);
          localStorage.setItem('burgys_cart', JSON.stringify(cart));
          updateCartUI(true);
        });
      });
    }

    function getMyOrders() {
      const myUid = currentUser ? currentUser.uid : 'guest-local';
      const myEmail = userProfile ? userProfile.email : null;
      return allOrders.filter((o) => o.userId === myUid || (myEmail && o.customerEmail === myEmail));
    }

    function renderTrackerModal() {
      const body = document.getElementById('tracker-modal-body');
      if (!body) return;
      const myOrders = getMyOrders();
      if (myOrders.length === 0) {
        body.innerHTML = `<p class="text-stone-600 text-center py-6">Aucune commande en cours sur cette session. Commandez un smash burger pour suivre sa cuisson en direct !</p>`;
        return;
      }

      const steps = ['Reçu', 'En cuisine', 'Prêt / En route', 'Livré'];

      body.innerHTML = myOrders
        .slice(0, 5)
        .map((ord) => {
          const stepIdx = Math.max(0, steps.indexOf(ord.status || 'Reçu'));
          const pct = ((stepIdx + 1) / steps.length) * 100;
          const waText = encodeURIComponent(
            `Bonjour Burgys Libreville ! Commande #${ord.code} (${ord.itemsSummary}) · Total: ${formatFCFA(ord.total)} · ${ord.zone} · Paiement: ${ord.paymentMethod}`
          );
          return `
            <div class="border border-stone-200 rounded-xl p-4 bg-burgys-cream space-y-3">
              <div class="flex items-center justify-between">
                <div>
                  <span class="text-xs font-extrabold uppercase text-burgys-red">#${ord.code}</span>
                  <h4 class="font-display font-bold text-base text-burgys-ink">${ord.zone}</h4>
                </div>
                <span class="font-extrabold text-sm text-burgys-ink">${formatFCFA(ord.total)}</span>
              </div>

              <p class="text-xs text-stone-600">${ord.itemsSummary || ''}</p>

              <!-- Real-Time Step Progress Bar -->
              <div>
                <div class="w-full h-2 bg-stone-200 rounded overflow-hidden">
                  <div class="h-full bg-burgys-lettuce transition-all duration-500" style="width:${pct}%"></div>
                </div>
                <div class="grid grid-cols-4 gap-1 text-[10px] font-bold mt-1.5 text-center">
                  ${steps
                    .map(
                      (s, idx) =>
                        `<span class="${idx <= stepIdx ? 'text-burgys-ink font-extrabold' : 'text-stone-400'}">${s}</span>`
                    )
                    .join('')}
                </div>
              </div>

              <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-stone-200">
                <a
                  href="https://wa.me/241074001122?text=${waText}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="btn-arch inline-flex items-center gap-1.5 px-3 py-1.5 bg-burgys-lettuce text-white text-xs font-extrabold"
                >
                  <span>Envoyer reçu WhatsApp</span>
                </a>

                ${
                  ord.status === 'Livré' && !ord.rating
                    ? `<div class="flex items-center gap-1">
                        <span class="text-[11px] font-bold text-stone-600 mr-1">Noter :</span>
                        ${[1, 2, 3, 4, 5]
                          .map(
                            (star) =>
                              `<button type="button" data-rate-code="${ord.code}" data-rate-val="${star}" class="rate-order-btn px-2 py-1 rounded bg-amber-400 text-burgys-ink text-xs font-extrabold cursor-pointer">${star}★</button>`
                          )
                          .join('')}
                      </div>`
                    : ord.rating
                    ? `<span class="text-xs font-extrabold text-amber-600">Note vérifiée : ${ord.rating}/5 ★</span>`
                    : `<span class="text-[11px] font-semibold text-stone-500">${ord.paymentMethod}</span>`
                }
              </div>
            </div>
          `;
        })
        .join('');

      body.querySelectorAll('.rate-order-btn').forEach((btn) => {
        btn.addEventListener('click', async () => {
          const code = btn.getAttribute('data-rate-code');
          const rating = Number(btn.getAttribute('data-rate-val'));
          const target = allOrders.find((o) => o.code === code);
          if (!target) return;
          target.rating = rating;
          localStorage.setItem('burgys_orders_local', JSON.stringify(allOrders));
          if (db && target.docId) {
            try {
              await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'orders', target.docId), { rating });
            } catch (e) {}
          }
          renderTrackerModal();
          renderAdminModal();
          showToast(`Merci ! Votre avis vérifié (${rating}/5) a été transmis.`);
        });
      });
    }

    // =========================================================================
    // 9. CUSTOMER ACCOUNT PORTAL & 10-STAMP LOYALTY CARD
    // =========================================================================
    function updateHeaderAccountBadge() {
      const label = document.getElementById('header-account-label');
      if (userProfile && userProfile.name) {
        label.textContent = userProfile.name.split(' ')[0];
      } else {
        label.textContent = I18N[currentLang].btn_account;
      }
    }

    function renderAccountModal() {
      const body = document.getElementById('account-modal-body');
      if (!body) return;
      updateHeaderAccountBadge();

      if (!userProfile) {
        body.innerHTML = `
          <div class="space-y-4">
            <p class="text-xs sm:text-sm text-stone-600 leading-relaxed">
              Créez votre compte client régulier Burgys Libreville pour cumuler <strong>1 tampon par commande</strong> (10e burger offert) et sauvegarder votre quartier de livraison.
            </p>

            <button type="button" id="demo-customer-login-btn" class="btn-arch w-full py-2.5 px-4 bg-amber-400 hover:bg-amber-300 text-burgys-ink font-extrabold text-xs uppercase tracking-wider cursor-pointer">
              Connexion Instantanée Client Régulier (Démo)
            </button>

            <form id="customer-auth-form" class="space-y-3 pt-2 border-t border-stone-200" novalidate>
              <div>
                <label class="block text-xs font-extrabold uppercase text-stone-700 mb-1">Nom complet</label>
                <input type="text" id="cust-acc-name" placeholder="Ex: Marc Ondo" required class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <div>
                  <label class="block text-xs font-extrabold uppercase text-stone-700 mb-1">Email *</label>
                  <input type="email" id="cust-acc-email" placeholder="marc@exemple.ga" required class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
                </div>
                <div>
                  <label class="block text-xs font-extrabold uppercase text-stone-700 mb-1">Mot de passe *</label>
                  <input type="password" id="cust-acc-pass" placeholder="Min. 6 caractères" required class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
                </div>
              </div>
              <div>
                <label class="block text-xs font-extrabold uppercase text-stone-700 mb-1">Quartier habituel Libreville</label>
                <input type="text" id="cust-acc-zone" placeholder="Ex: Quartier Louis, face pharmacie" class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
              </div>
              <button type="submit" class="btn-arch w-full py-3 bg-burgys-red hover:bg-burgys-redDark text-white font-extrabold text-sm cursor-pointer">
                Créer mon compte / Me connecter
              </button>
            </form>
          </div>
        `;

        document.getElementById('demo-customer-login-btn').addEventListener('click', () => {
          userProfile = {
            name: 'Marc Ondo',
            email: 'marc.ondo@libreville.ga',
            zone: 'Livraison Louis / Batterie IV',
            landmark: 'Face Carrefour Louis, portail blanc',
            stamps: 7
          };
          localStorage.setItem('burgys_profile', JSON.stringify(userProfile));
          document.getElementById('checkout-name').value = userProfile.name;
          document.getElementById('checkout-landmark').value = userProfile.landmark;
          triggerConfetti();
          renderAccountModal();
          showToast('Bienvenue Marc Ondo ! 7/10 tampons fidélité chargés.');
        });

        document.getElementById('customer-auth-form').addEventListener('submit', async (e) => {
          e.preventDefault();
          const name = document.getElementById('cust-acc-name').value.trim() || 'Client Burgys';
          const email = document.getElementById('cust-acc-email').value.trim();
          const pass = document.getElementById('cust-acc-pass').value;
          const landmark = document.getElementById('cust-acc-zone').value.trim();
          if (!email || pass.length < 6) {
            showToast('Entrez un email valide et un mot de passe de 6 caractères minimum.');
            return;
          }

          if (auth) {
            try {
              await createUserWithEmailAndPassword(auth, email, pass);
            } catch (err) {
              try {
                await signInWithEmailAndPassword(auth, email, pass);
              } catch (e2) {}
            }
          }

          userProfile = { name, email, landmark, stamps: 1 };
          localStorage.setItem('burgys_profile', JSON.stringify(userProfile));
          document.getElementById('checkout-name').value = name;
          if (landmark) document.getElementById('checkout-landmark').value = landmark;
          triggerConfetti();
          renderAccountModal();
          showToast(`Compte activé pour ${name} !`);
        });
        return;
      }

      // Logged-in Regular Customer View with 10-Stamp Loyalty Card + Reorder
      const stamps = Math.min(10, userProfile.stamps || 0);
      const myOrders = getMyOrders();

      body.innerHTML = `
        <div class="space-y-5">
          <div class="flex items-center justify-between bg-burgys-sand p-4 rounded-lg border border-stone-200">
            <div>
              <span class="text-xs font-extrabold uppercase text-burgys-red">Client Régulier Burgys</span>
              <h4 class="font-display font-bold text-lg text-burgys-ink">${userProfile.name}</h4>
              <span class="text-xs text-stone-600">${userProfile.email}</span>
            </div>
            <button type="button" id="customer-logout-btn" class="btn-arch px-3 py-1.5 border border-stone-300 bg-white text-xs font-bold cursor-pointer">Déconnexion</button>
          </div>

          <!-- 10-Stamp Digital Loyalty Card -->
          <div class="bg-burgys-ink text-white rounded-xl p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold uppercase tracking-wider text-amber-400">Carte Fidélité Burgys</span>
              <span class="text-xs font-extrabold">${stamps} / 10 Tampons</span>
            </div>
            <div class="grid grid-cols-5 gap-2">
              ${Array.from({ length: 10 }, (_, idx) => {
                const filled = idx < stamps;
                return `
                  <div class="h-10 rounded-md flex items-center justify-center font-display font-extrabold text-xs border ${
                    filled ? 'bg-burgys-red border-burgys-red text-white' : 'bg-white/10 border-white/20 text-stone-400'
                  }">
                    ${idx === 9 ? 'FREE' : idx + 1}
                  </div>
                `;
              }).join('')}
            </div>
            <p class="text-xs text-stone-300">
              ${
                stamps >= 10
                  ? 'Félicitations ! Votre 10e burger est offert sur votre prochaine commande.'
                  : `Plus que ${10 - stamps} commande(s) avant votre smash burger gratuit.`
              }
            </p>
          </div>

          <!-- Past Orders & 1-Click Reorder -->
          <div>
            <h5 class="text-xs font-extrabold uppercase tracking-wider text-stone-700 mb-2">Historique &amp; Recommande rapide</h5>
            ${
              myOrders.length === 0
                ? `<p class="text-xs text-stone-500">Aucune commande passée pour l'instant.</p>`
                : myOrders
                    .slice(0, 4)
                    .map(
                      (o) => `
                  <div class="p-3 rounded-lg border border-stone-200 mb-2 flex items-center justify-between gap-2">
                    <div>
                      <span class="font-bold text-xs text-burgys-ink block">#${o.code} · ${formatFCFA(o.total)}</span>
                      <span class="text-[11px] text-stone-600">${o.itemsSummary || ''}</span>
                    </div>
                    <button type="button" data-reorder-code="${o.code}" class="reorder-btn btn-arch px-3 py-1.5 bg-burgys-red text-white text-xs font-extrabold cursor-pointer">Recommander</button>
                  </div>
                `
                    )
                    .join('')
            }
          </div>
        </div>
      `;

      document.getElementById('customer-logout-btn').addEventListener('click', async () => {
        userProfile = null;
        localStorage.removeItem('burgys_profile');
        if (auth) {
          try {
            await signOut(auth);
            await signInAnonymously(auth);
          } catch (e) {}
        }
        renderAccountModal();
      });

      body.querySelectorAll('.reorder-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          addToCart('double-burgys', 0, '');
          document.getElementById('account-modal').classList.add('hidden');
          openCartDrawer();
        });
      });
    }

    // =========================================================================
    // 10. MANAGER ADMIN DASHBOARD (LIVE KITCHEN, SALES ANALYTICS, MENU, CSV)
    // =========================================================================
    function renderAdminModal() {
      const body = document.getElementById('admin-modal-body');
      if (!body) return;

      if (!isAdminLoggedIn) {
        body.innerHTML = `
          <div class="max-w-md mx-auto bg-white border border-stone-200 rounded-xl p-6 space-y-4">
            <span class="inline-block px-2.5 py-1 rounded bg-burgys-sand text-burgys-red text-xs font-extrabold uppercase">Accès Réservé Direction</span>
            <h4 class="font-display font-bold text-2xl text-burgys-ink">Connexion Gérant Burgys</h4>
            <p class="text-xs text-stone-600">Pilotez les commandes en direct, le chiffre d'affaires FCFA, les stocks et les codes promo.</p>

            <button type="button" id="demo-manager-login-btn" class="btn-arch w-full py-3 bg-amber-400 hover:bg-amber-300 text-burgys-ink font-extrabold text-xs uppercase tracking-wider cursor-pointer">
              Accès Démo Gérant (1 Clic)
            </button>

            <form id="manager-login-form" class="space-y-3 pt-3 border-t border-stone-200">
              <input type="email" id="admin-email-input" value="gerant@burgysgabon.ga" required class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
              <input type="password" id="admin-pass-input" placeholder="Code PIN / Mot de passe (ex: burgys2026)" required class="w-full px-3 py-2 text-sm border border-stone-300 rounded-md" />
              <button type="submit" class="btn-arch w-full py-2.5 bg-burgys-ink text-white font-extrabold text-sm cursor-pointer">Ouvrir le Tableau de Bord</button>
            </form>
          </div>
        `;

        document.getElementById('demo-manager-login-btn').addEventListener('click', () => {
          isAdminLoggedIn = true;
          localStorage.setItem('burgys_admin', '1');
          playOrderChime();
          renderAdminModal();
        });

        document.getElementById('manager-login-form').addEventListener('submit', (e) => {
          e.preventDefault();
          const pass = document.getElementById('admin-pass-input').value.trim();
          if (pass.length >= 4) {
            isAdminLoggedIn = true;
            localStorage.setItem('burgys_admin', '1');
            renderAdminModal();
          } else {
            showToast('Code gérant invalide.');
          }
        });
        return;
      }

      // Compute Real-Time Sales Analytics
      const totalRevenue = allOrders.reduce((acc, o) => acc + (Number(o.total) || 0), 0);
      const orderCount = allOrders.length;
      const avgBasket = orderCount > 0 ? Math.round(totalRevenue / orderCount) : 0;
      const ratedOrders = allOrders.filter((o) => o.rating);
      const avgRating =
        ratedOrders.length > 0
          ? (ratedOrders.reduce((acc, o) => acc + o.rating, 0) / ratedOrders.length).toFixed(1)
          : '4.9';

      const airtelTotal = allOrders
        .filter((o) => o.paymentMethod === 'Airtel Money')
        .reduce((a, b) => a + (b.total || 0), 0);
      const moovTotal = allOrders
        .filter((o) => o.paymentMethod === 'Moov Money')
        .reduce((a, b) => a + (b.total || 0), 0);
      const cashTotal = allOrders
        .filter((o) => o.paymentMethod === 'Cash FCFA')
        .reduce((a, b) => a + (b.total || 0), 0);

      const statusFlow = ['Reçu', 'En cuisine', 'Prêt / En route', 'Livré'];

      body.innerHTML = `
        <!-- Top Operational Controls Bar -->
        <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-4 rounded-xl border border-stone-200">
          <div class="flex flex-wrap items-center gap-3">
            <button type="button" id="admin-toggle-pause-btn" class="btn-arch px-3.5 py-2 text-xs font-extrabold cursor-pointer ${
              kitchenPaused ? 'bg-burgys-red text-white' : 'bg-burgys-lettuce text-white'
            }">
              ${kitchenPaused ? 'Cuisine en PAUSE (Réactiver)' : 'Commandes en Ligne : ACTIVES'}
            </button>

            <button type="button" id="admin-chime-toggle-btn" class="btn-arch px-3 py-2 border border-stone-300 text-xs font-bold cursor-pointer">
              Sonnerie : ${soundChimeEnabled ? 'ON' : 'OFF'}
            </button>
          </div>

          <div class="flex items-center gap-2">
            <button type="button" id="admin-export-csv-btn" class="btn-arch px-3.5 py-2 bg-burgys-ink text-white text-xs font-extrabold cursor-pointer">
              Exporter Bilan CSV
            </button>
            <button type="button" id="admin-logout-btn" class="btn-arch px-3 py-2 border border-stone-300 text-xs font-bold cursor-pointer">
              Quitter
            </button>
          </div>
        </div>

        <!-- KPI Analytics Cards -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
          <div class="bg-white p-4 rounded-xl border border-stone-200">
            <span class="text-[11px] font-extrabold uppercase text-stone-500">Chiffre d'Affaires</span>
            <span class="block font-display font-extrabold text-xl sm:text-2xl text-burgys-red mt-1">${formatFCFA(totalRevenue)}</span>
          </div>
          <div class="bg-white p-4 rounded-xl border border-stone-200">
            <span class="text-[11px] font-extrabold uppercase text-stone-500">Commandes</span>
            <span class="block font-display font-extrabold text-xl sm:text-2xl text-burgys-ink mt-1">${orderCount}</span>
          </div>
          <div class="bg-white p-4 rounded-xl border border-stone-200">
            <span class="text-[11px] font-extrabold uppercase text-stone-500">Panier Moyen</span>
            <span class="block font-display font-extrabold text-xl sm:text-2xl text-burgys-ink mt-1">${formatFCFA(avgBasket)}</span>
          </div>
          <div class="bg-white p-4 rounded-xl border border-stone-200">
            <span class="text-[11px] font-extrabold uppercase text-stone-500">Note Vérifiée</span>
            <span class="block font-display font-extrabold text-xl sm:text-2xl text-amber-600 mt-1">${avgRating} / 5 ★</span>
          </div>
        </div>

        <!-- Payment Breakdown Bar (Airtel Money / Moov Money / Cash) -->
        <div class="bg-white p-4 rounded-xl border border-stone-200 grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
          <div class="p-3 rounded-lg bg-red-50 border border-red-200">
            <span class="font-bold text-stone-600 block">Airtel Money</span>
            <span class="font-extrabold text-base text-burgys-red">${formatFCFA(airtelTotal)}</span>
          </div>
          <div class="p-3 rounded-lg bg-amber-50 border border-amber-200">
            <span class="font-bold text-stone-600 block">Moov Money</span>
            <span class="font-extrabold text-base text-amber-700">${formatFCFA(moovTotal)}</span>
          </div>
          <div class="p-3 rounded-lg bg-stone-100 border border-stone-200">
            <span class="font-bold text-stone-600 block">Espèces (Cash FCFA)</span>
            <span class="font-extrabold text-base text-burgys-ink">${formatFCFA(cashTotal)}</span>
          </div>
        </div>

        <!-- Live Kitchen Order Queue + Stock & Promo Controls -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <!-- Live Kitchen Queue -->
          <div class="lg:col-span-7 bg-white p-4 rounded-xl border border-stone-200 space-y-3">
            <h4 class="font-display font-bold text-lg text-burgys-ink">File Cuisine en Direct (${allOrders.length})</h4>
            ${
              allOrders.length === 0
                ? `<p class="text-xs text-stone-500 py-6 text-center">En attente des prochaines commandes clients...</p>`
                : allOrders
                    .map((ord, idx) => {
                      const curIdx = Math.max(0, statusFlow.indexOf(ord.status || 'Reçu'));
                      const nextStatus = statusFlow[Math.min(statusFlow.length - 1, curIdx + 1)];
                      return `
                        <div class="p-3.5 rounded-lg border border-stone-200 bg-burgys-cream space-y-2">
                          <div class="flex items-start justify-between gap-2">
                            <div>
                              <span class="text-xs font-extrabold text-burgys-red">#${ord.code}</span>
                              <span class="font-bold text-sm text-burgys-ink ml-1.5">${ord.customerName} (${ord.customerPhone})</span>
                              <span class="block text-xs text-stone-600">${ord.zone} ${ord.landmark ? '· ' + ord.landmark : ''}</span>
                            </div>
                            <span class="font-extrabold text-sm text-burgys-ink">${formatFCFA(ord.total)}</span>
                          </div>
                          <p class="text-xs font-semibold text-stone-800">${ord.itemsSummary || ''}</p>
                          <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-stone-200">
                            <span class="px-2.5 py-1 rounded bg-burgys-ink text-white text-[11px] font-extrabold">${ord.status || 'Reçu'} · ${ord.paymentMethod}</span>
                            <div class="flex items-center gap-2">
                              <button type="button" data-print-idx="${idx}" class="admin-print-btn btn-arch px-2.5 py-1.5 border border-stone-300 bg-white text-xs font-bold cursor-pointer">Ticket 80mm</button>
                              ${
                                ord.status !== 'Livré'
                                  ? `<button type="button" data-advance-idx="${idx}" data-next-status="${nextStatus}" class="admin-advance-btn btn-arch px-3 py-1.5 bg-burgys-lettuce text-white text-xs font-extrabold cursor-pointer">Passer à : ${nextStatus}</button>`
                                  : `<span class="text-xs font-extrabold text-burgys-lettuce">Terminé ✓</span>`
                              }
                            </div>
                          </div>
                        </div>
                      `;
                    })
                    .join('')
            }
          </div>

          <!-- Menu Stock Toggle & Promo Generator -->
          <div class="lg:col-span-5 space-y-4">
            <div class="bg-white p-4 rounded-xl border border-stone-200 space-y-2.5">
              <h4 class="font-display font-bold text-base text-burgys-ink">Disponibilité Carte (En Stock)</h4>
              ${MENU_ITEMS.map(
                (m) => `
                  <div class="flex items-center justify-between text-xs py-1.5 border-b border-stone-100 last:border-0">
                    <span class="font-bold text-burgys-ink">${m.name.fr} (${formatFCFA(m.price)})</span>
                    <button type="button" data-stock-id="${m.id}" class="admin-stock-btn btn-arch px-2.5 py-1 font-extrabold cursor-pointer ${
                      m.inStock ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'
                    }">
                      ${m.inStock ? 'En stock' : 'Épuisé'}
                    </button>
                  </div>
                `
              ).join('')}
            </div>

            <div class="bg-white p-4 rounded-xl border border-stone-200 space-y-2.5">
              <h4 class="font-display font-bold text-base text-burgys-ink">Créer un Code Promo</h4>
              <div class="flex gap-2">
                <input type="text" id="admin-new-promo-code" placeholder="Ex: LIBREVILLE20" class="flex-1 px-2.5 py-1.5 text-xs font-bold uppercase border border-stone-300 rounded-md" />
                <input type="number" id="admin-new-promo-pct" value="10" min="5" max="50" class="w-16 px-2 py-1.5 text-xs font-bold border border-stone-300 rounded-md" />
                <button type="button" id="admin-add-promo-btn" class="btn-arch px-3 py-1.5 bg-burgys-red text-white text-xs font-extrabold cursor-pointer">+ %</button>
              </div>
              <p class="text-[11px] text-stone-500">Codes actifs : ${Object.keys(promoCodes).join(', ')}</p>
            </div>
          </div>
        </div>
      `;

      // Bind Admin Actions
      document.getElementById('admin-toggle-pause-btn').addEventListener('click', async () => {
        kitchenPaused = !kitchenPaused;
        document.getElementById('kitchen-paused-banner').classList.toggle('hidden', !kitchenPaused);
        if (db) {
          try {
            await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'config', 'store'), { kitchenPaused }, { merge: true });
          } catch (e) {}
        }
        renderAdminModal();
      });

      document.getElementById('admin-chime-toggle-btn').addEventListener('click', () => {
        soundChimeEnabled = !soundChimeEnabled;
        if (soundChimeEnabled) playOrderChime();
        renderAdminModal();
      });

      document.getElementById('admin-logout-btn').addEventListener('click', () => {
        isAdminLoggedIn = false;
        localStorage.removeItem('burgys_admin');
        renderAdminModal();
      });

      // 1-Click CSV Accounting Export
      document.getElementById('admin-export-csv-btn').addEventListener('click', () => {
        const headers = ['Code', 'Client', 'Telephone', 'Zone', 'Paiement', 'Statut', 'Total_FCFA', 'Articles'];
        const rows = allOrders.map((o) => [
          o.code,
          `"${(o.customerName || '').replace(/"/g, '""')}"`,
          o.customerPhone,
          `"${(o.zone || '').replace(/"/g, '""')}"`,
          o.paymentMethod,
          o.status,
          o.total,
          `"${(o.itemsSummary || '').replace(/"/g, '""')}"`
        ]);
        const csv = [headers.join(','), ...rows.map((r) => r.join(','))].join('\n');
        const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `burgys-bilan-${new Date().toISOString().slice(0, 10)}.csv`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Bilan comptable CSV téléchargé !');
      });

      // Advance Kitchen Order Status
      body.querySelectorAll('.admin-advance-btn').forEach((btn) => {
        btn.addEventListener('click', async () => {
          const idx = Number(btn.getAttribute('data-advance-idx'));
          const nextStatus = btn.getAttribute('data-next-status');
          const ord = allOrders[idx];
          if (!ord) return;
          ord.status = nextStatus;
          localStorage.setItem('burgys_orders_local', JSON.stringify(allOrders));
          if (db && ord.docId) {
            try {
              await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'orders', ord.docId), { status: nextStatus });
            } catch (e) {}
          }
          renderAdminModal();
          renderTrackerModal();
          showToast(`Commande #${ord.code} → ${nextStatus}`);
        });
      });

      // 80mm Thermal Receipt Print
      body.querySelectorAll('.admin-print-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const ord = allOrders[Number(btn.getAttribute('data-print-idx'))];
          if (!ord) return;
          const zone = document.getElementById('receipt-print-zone');
          zone.innerHTML = `
            <div style="font-family:monospace;font-size:12px;line-height:1.4;">
              <h2 style="margin:0;text-align:center;">BURGYS LIBREVILLE</h2>
              <p style="margin:2px 0;text-align:center;">@burgys.gabon · +241 074 00 11 22</p>
              <hr/>
              <p><strong>TICKET #${ord.code}</strong><br/>Client: ${ord.customerName}<br/>Tel: ${ord.customerPhone}<br/>Zone: ${ord.zone}<br/>Repere: ${ord.landmark || '-'}</p>
              <hr/>
              <p>${ord.itemsSummary}</p>
              <hr/>
              <p><strong>TOTAL: ${formatFCFA(ord.total)}</strong><br/>Paiement: ${ord.paymentMethod}</p>
            </div>
          `;
          zone.classList.remove('hidden');
          window.print();
          zone.classList.add('hidden');
        });
      });

      // Stock Toggle
      body.querySelectorAll('.admin-stock-btn').forEach((btn) => {
        btn.addEventListener('click', async () => {
          const id = btn.getAttribute('data-stock-id');
          const item = MENU_ITEMS.find((m) => m.id === id);
          if (!item) return;
          item.inStock = !item.inStock;
          renderMenuCards();
          renderAdminModal();
          if (db) {
            const stockMap = {};
            MENU_ITEMS.forEach((m) => (stockMap[m.id] = m.inStock));
            try {
              await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'config', 'store'), { stockMap }, { merge: true });
            } catch (e) {}
          }
        });
      });

      // Add Promo Code
      document.getElementById('admin-add-promo-btn').addEventListener('click', async () => {
        const code = document.getElementById('admin-new-promo-code').value.trim().toUpperCase();
        const pct = Number(document.getElementById('admin-new-promo-pct').value || 10);
        if (!code) return;
        promoCodes[code] = { type: 'percent', value: pct };
        if (db) {
          try {
            await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'config', 'store'), { promoCodes }, { merge: true });
          } catch (e) {}
        }
        renderAdminModal();
        showToast(`Code promo ${code} (-${pct}%) créé !`);
      });
    }

    // =========================================================================
    // 11. LANGUAGE APPLICATION & DOM INITIALIZATION
    // =========================================================================
    function applyLanguage(lang) {
      if (!I18N[lang]) return;
      currentLang = lang;
      localStorage.setItem('burgys_lang', lang);
      document.documentElement.lang = lang === 'fang' ? 'fan' : lang;
      document.getElementById('current-lang-badge').textContent = lang.toUpperCase();

      const dict = I18N[lang];
      document.querySelectorAll('[data-i18n]').forEach((el) => {
        const key = el.getAttribute('data-i18n');
        if (dict[key]) el.textContent = dict[key];
      });
      document.querySelectorAll('[data-i18n-placeholder]').forEach((el) => {
        const key = el.getAttribute('data-i18n-placeholder');
        if (dict[key]) el.setAttribute('placeholder', dict[key]);
      });

      document.querySelectorAll('.lang-option').forEach((opt) => {
        const active = opt.getAttribute('data-lang') === lang;
        opt.classList.toggle('bg-burgys-sand', active);
        opt.classList.toggle('text-burgys-red', active);
      });

      updateHeaderAccountBadge();
      renderMenuCards();
      updateCartUI(false);
    }

    const cartDrawer = document.getElementById('cart-drawer');
    const cartBackdrop = document.getElementById('cart-backdrop');
    function openCartDrawer() {
      cartBackdrop.classList.remove('hidden');
      cartDrawer.classList.remove('translate-x-full');
    }
    function closeCartDrawer() {
      cartBackdrop.classList.add('hidden');
      cartDrawer.classList.add('translate-x-full');
    }

    window.addEventListener('DOMContentLoaded', () => {
      // #13 Masked Hero Headline Reveal
      setTimeout(() => {
        document.getElementById('hero-copy-block').classList.add('hero-revealed');
      }, 80);

      // Start 60fps Studio Photorealistic Exploded Burger Engine
      initStudioExplodedBurger();

      // #12 Skeleton Shimmer Reveal into Menu
      setTimeout(() => {
        document.getElementById('menu-skeleton-grid').classList.add('hidden');
        document.getElementById('menu-cards-grid').classList.remove('hidden');
        applyLanguage(currentLang);
      }, 380);

      // Seed realistic sample orders if completely empty so Manager Dashboard demo shines immediately
      if (allOrders.length === 0) {
        allOrders = [
          {
            code: 'BRG-408',
            customerName: 'Stéphane Nkoghe',
            customerPhone: '+241 074 82 19 04',
            zone: 'Livraison Louis / Batterie IV',
            landmark: 'Immeuble Orca, 2e étage',
            paymentMethod: 'Airtel Money',
            status: 'En cuisine',
            total: 12000,
            itemsSummary: '2x Le Double Smash Burgys (5 500 FCFA)',
            rating: 5,
            createdAt: Date.now() - 420000
          },
          {
            code: 'BRG-407',
            customerName: 'Aïcha Mba',
            customerPhone: '+241 066 41 09 88',
            zone: 'Retrait Comptoir Glass',
            landmark: '',
            paymentMethod: 'Moov Money',
            status: 'Livré',
            total: 9500,
            itemsSummary: '1x Menu Duo Mascotte & DJ',
            rating: 5,
            createdAt: Date.now() - 1800000
          }
        ];
        localStorage.setItem('burgys_orders_local', JSON.stringify(allOrders));
      }

      // #16 Dropdown Menu Morph (Language Switcher)
      const langTrigger = document.getElementById('lang-trigger-btn');
      const langMenu = document.getElementById('lang-morph-menu');
      langTrigger.addEventListener('click', (e) => {
        e.stopPropagation();
        const open = langMenu.classList.toggle('open');
        langTrigger.setAttribute('aria-expanded', String(open));
      });
      document.addEventListener('click', () => {
        langMenu.classList.remove('open');
        langTrigger.setAttribute('aria-expanded', 'false');
      });
      document.querySelectorAll('.lang-option').forEach((btn) => {
        btn.addEventListener('click', () => {
          applyLanguage(btn.getAttribute('data-lang'));
          langMenu.classList.remove('open');
        });
      });

      // Mobile Navigation Drawer (#6 Icon Swap)
      const mobileBtn = document.getElementById('mobile-menu-btn');
      const mobileIcon = document.getElementById('mobile-menu-icon');
      const mobileDrawer = document.getElementById('mobile-nav-drawer');
      mobileBtn.addEventListener('click', () => {
        const open = !mobileDrawer.classList.contains('hidden');
        mobileDrawer.classList.toggle('hidden', open);
        mobileIcon.classList.toggle('active', !open);
        mobileBtn.setAttribute('aria-expanded', String(!open));
      });
      document.querySelectorAll('.mobile-nav-link').forEach((l) =>
        l.addEventListener('click', () => {
          mobileDrawer.classList.add('hidden');
          mobileIcon.classList.remove('active');
        })
      );

      // Category Filter Tabs
      document.querySelectorAll('.cat-tab').forEach((tab) => {
        tab.addEventListener('click', () => {
          currentCat = tab.getAttribute('data-cat');
          document.querySelectorAll('.cat-tab').forEach((t) => {
            const active = t === tab;
            t.classList.toggle('bg-burgys-ink', active);
            t.classList.toggle('text-white', active);
            t.classList.toggle('bg-white', !active);
            t.classList.toggle('border', !active);
            t.classList.toggle('border-stone-300', !active);
            t.classList.toggle('text-burgys-ink', !active);
          });
          renderMenuCards();
        });
      });

      // #11 Search Input Clear With Dissolve
      const searchInput = document.getElementById('menu-search-input');
      const clearBtn = document.getElementById('clear-search-btn');
      searchInput.addEventListener('input', () => {
        searchQuery = searchInput.value.trim();
        clearBtn.classList.toggle('hidden', searchQuery.length === 0);
        renderMenuCards();
      });
      clearBtn.addEventListener('click', () => {
        searchInput.classList.add('input-dissolving');
        setTimeout(() => {
          searchInput.value = '';
          searchQuery = '';
          clearBtn.classList.add('hidden');
          searchInput.classList.remove('input-dissolving');
          renderMenuCards();
        }, 200);
      });

      // Customizer Modal Controls
      document.querySelectorAll('.cust-extra-cb').forEach((cb) => cb.addEventListener('change', updateCustomizerPrice));
      document.getElementById('close-customizer-btn').addEventListener('click', () => {
        document.getElementById('customizer-modal').classList.add('hidden');
      });
      document.getElementById('confirm-customizer-btn').addEventListener('click', () => {
        if (!customizerTargetItem) return;
        const cook = document.querySelector('input[name="cust-cook"]:checked')?.value || 'À point';
        const extras = [];
        let extraCost = 0;
        document.querySelectorAll('.cust-extra-cb:checked').forEach((cb) => {
          extras.push(cb.getAttribute('data-extra-name'));
          extraCost += Number(cb.getAttribute('data-extra-price') || 0);
        });
        const note = [cook, ...extras].join(' · ');
        addToCart(customizerTargetItem.id, extraCost, note);
        document.getElementById('customizer-modal').classList.add('hidden');
      });

      // Hero Quick Add
      document.getElementById('hero-quick-add-btn').addEventListener('click', () => addToCart('double-burgys', 0, ''));

      // Cart Drawer & Gabon Checkout
      document.getElementById('open-cart-btn').addEventListener('click', openCartDrawer);
      document.getElementById('close-cart-btn').addEventListener('click', closeCartDrawer);
      cartBackdrop.addEventListener('click', closeCartDrawer);
      document.getElementById('delivery-zone').addEventListener('change', () => updateCartUI(false));

      // Promo Code Application
      document.getElementById('apply-promo-btn').addEventListener('click', () => {
        const code = document.getElementById('promo-code-input').value.trim().toUpperCase();
        if (promoCodes[code]) {
          activePromo = { code, ...promoCodes[code] };
          updateCartUI(true);
          showToast(`Code ${code} appliqué !`);
        } else {
          showToast('Code promo invalide (essayez SAMEDIDJ)');
        }
      });

      // Checkout Submission -> Firestore + Live Tracker + Loyalty Stamp
      document.getElementById('checkout-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (kitchenPaused) {
          showToast(I18N[currentLang].kitchen_paused_msg);
          return;
        }
        const nameEl = document.getElementById('checkout-name');
        const phoneEl = document.getElementById('checkout-phone');
        let ok = true;
        if (!nameEl.value.trim()) {
          nameEl.classList.remove('shake-invalid');
          void nameEl.offsetWidth;
          nameEl.classList.add('shake-invalid');
          ok = false;
        }
        if (!phoneEl.value.trim()) {
          phoneEl.classList.remove('shake-invalid');
          void phoneEl.offsetWidth;
          phoneEl.classList.add('shake-invalid');
          ok = false;
        }
        if (!ok || cart.length === 0) return;

        const { total } = computeTotals();
        const zone = document.getElementById('delivery-zone').value;
        const landmark = document.getElementById('checkout-landmark').value.trim();
        const paymentMethod = document.querySelector('input[name="pay-method"]:checked')?.value || 'Airtel Money';
        const itemsSummary = cart
          .map((c) => {
            const m = MENU_ITEMS.find((x) => x.id === c.id);
            return `${c.qty}x ${m ? m.name.fr : c.id}${c.customNote ? ' (' + c.customNote + ')' : ''}`;
          })
          .join(', ');

        const orderCode = 'BRG-' + Math.floor(100 + Math.random() * 900);
        const orderObj = {
          code: orderCode,
          customerName: nameEl.value.trim(),
          customerPhone: phoneEl.value.trim(),
          customerEmail: userProfile ? userProfile.email : '',
          userId: currentUser ? currentUser.uid : 'guest-local',
          zone,
          landmark,
          paymentMethod,
          itemsSummary,
          total,
          status: 'Reçu',
          createdAt: Date.now()
        };

        if (db) {
          try {
            await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'orders'), orderObj);
          } catch (err) {
            allOrders.unshift(orderObj);
          }
        } else {
          allOrders.unshift(orderObj);
        }
        localStorage.setItem('burgys_orders_local', JSON.stringify(allOrders));

        // Increment customer loyalty stamp if signed in
        if (userProfile) {
          userProfile.stamps = Math.min(10, (userProfile.stamps || 0) + 1);
          localStorage.setItem('burgys_profile', JSON.stringify(userProfile));
        }

        cart = [];
        activePromo = null;
        localStorage.setItem('burgys_cart', '[]');
        updateCartUI(true);
        closeCartDrawer();
        triggerConfetti();
        renderTrackerModal();
        document.getElementById('tracker-modal').classList.remove('hidden');
        showToast(`Commande #${orderCode} envoyée en cuisine !`);
      });

      // Live Tracker Modal Triggers
      document.getElementById('hero-track-shortcut').addEventListener('click', () => {
        renderTrackerModal();
        document.getElementById('tracker-modal').classList.remove('hidden');
      });
      document.getElementById('close-tracker-modal').addEventListener('click', () => {
        document.getElementById('tracker-modal').classList.add('hidden');
      });

      // Customer Account Modal Triggers
      const openAccount = () => {
        mobileDrawer.classList.add('hidden');
        renderAccountModal();
        document.getElementById('account-modal').classList.remove('hidden');
      };
      document.getElementById('open-account-btn').addEventListener('click', openAccount);
      document.getElementById('mobile-account-trigger').addEventListener('click', openAccount);
      document.getElementById('close-account-modal').addEventListener('click', () => {
        document.getElementById('account-modal').classList.add('hidden');
      });

      // Manager Admin Modal Triggers
      const openAdmin = () => {
        mobileDrawer.classList.add('hidden');
        renderAdminModal();
        document.getElementById('admin-modal').classList.remove('hidden');
      };
      document.getElementById('open-admin-btn').addEventListener('click', openAdmin);
      document.getElementById('mobile-admin-trigger').addEventListener('click', openAdmin);
      document.getElementById('close-admin-modal').addEventListener('click', () => {
        document.getElementById('admin-modal').classList.add('hidden');
      });

      // #20 Mascot & DJ Self-Drawing Checkbox
      const notifyCb = document.getElementById('notify-mascot-checkbox');
      notifyCb.addEventListener('change', async () => {
        if (notifyCb.checked) {
          triggerConfetti();
          showToast('Alerte enregistrée pour la soirée Mascotte & DJ @burgys.gabon !');
          if (db && currentUser) {
            try {
              await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'alerts', 'mascot_dj'), {
                subscribed: true,
                lang: currentLang,
                updatedAt: Date.now()
              });
            } catch (e) {}
          }
        }
      });

      // Catering Form Validation + #10 Error Shake + #7 Self-Drawing Check
      let lastInquiryTs = 0;
      document.getElementById('catering-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (document.getElementById('website_hp').value) return;
        if (Date.now() - lastInquiryTs < 5000) return;

        const nameEl = document.getElementById('inq-name');
        const phoneEl = document.getElementById('inq-phone');
        const emailEl = document.getElementById('inq-email');
        const msgEl = document.getElementById('inq-message');

        let ok = true;
        [
          { el: nameEl, errId: 'err-inq-name', valid: nameEl.value.trim().length >= 2, msg: 'Nom complet requis' },
          { el: phoneEl, errId: 'err-inq-phone', valid: phoneEl.value.trim().length >= 6, msg: 'Numéro Gabon requis' },
          { el: emailEl, errId: 'err-inq-email', valid: /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailEl.value.trim()), msg: 'Adresse e-mail invalide' },
          { el: msgEl, errId: 'err-inq-message', valid: msgEl.value.trim().length >= 8, msg: 'Précisez votre événement' }
        ].forEach((f) => {
          const errNode = document.getElementById(f.errId);
          if (!f.valid) {
            ok = false;
            errNode.textContent = f.msg;
            errNode.classList.remove('hidden');
            f.el.classList.remove('shake-invalid');
            void f.el.offsetWidth;
            f.el.classList.add('shake-invalid');
          } else {
            errNode.classList.add('hidden');
            f.el.classList.remove('shake-invalid');
          }
        });

        if (!ok) return;
        lastInquiryTs = Date.now();

        if (db) {
          try {
            await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'inquiries'), {
              name: nameEl.value.trim(),
              phone: phoneEl.value.trim(),
              email: emailEl.value.trim(),
              guests: document.getElementById('inq-guests').value,
              message: msgEl.value.trim(),
              lang: currentLang,
              createdAt: Date.now()
            });
          } catch (err) {}
        }

        const subBtn = document.getElementById('inq-submit-btn');
        subBtn.classList.add('is-swapped');
        setTimeout(() => subBtn.classList.remove('is-swapped'), 1400);

        const successBox = document.getElementById('inq-success-box');
        document.getElementById('inq-success-text').textContent = `Merci ${nameEl.value.trim()}, votre demande traiteur Burgys a bien été enregistrée.`;
        successBox.classList.remove('hidden');
        successBox.classList.add('checked-state');
        triggerConfetti();
        e.target.reset();
      });

      // Legal & Custom 404 Views
      const legalContainer = document.getElementById('legal-view-container');
      const legalTitle = document.getElementById('legal-view-title');
      const legalBody = document.getElementById('legal-view-body');
      document.querySelectorAll('.legal-trigger').forEach((btn) => {
        btn.addEventListener('click', () => {
          const type = btn.getAttribute('data-legal');
          legalContainer.classList.remove('hidden');
          if (type === 'privacy') {
            legalTitle.textContent = 'Politique de Confidentialité — Burgys Gabon';
            legalBody.innerHTML = `<p>Burgys collecte uniquement les données strictement nécessaires à la préparation et à la livraison de vos commandes à Libreville (nom, téléphone +241, quartier de livraison). Vos données ne sont jamais cédées à des tiers.</p>`;
          } else if (type === 'terms') {
            legalTitle.textContent = 'Conditions Générales de Vente';
            legalBody.innerHTML = `<p>Tous les smash burgers Burgys sont préparés à la commande dans nos comptoirs de Louis, Glass et Akanda. Les prix sont indiqués en Francs CFA (FCFA) TTC.</p>`;
          } else {
            legalTitle.textContent = 'Erreur 404 — Page introuvable';
            legalBody.innerHTML = `<p>Cette page n'existe pas sur le menu Burgys. Revenez à la carte pour commander votre smash burger chaud.</p>`;
          }
          legalContainer.scrollIntoView({ behavior: 'smooth' });
        });
      });
      document.getElementById('close-legal-view').addEventListener('click', () => legalContainer.classList.add('hidden'));

      // Cookie Banner
      const cookieBanner = document.getElementById('cookie-banner');
      if (localStorage.getItem('burgys_cookies_ok') === '1') {
        cookieBanner.classList.add('hidden');
      }
      document.getElementById('cookie-accept-btn').addEventListener('click', () => {
        localStorage.setItem('burgys_cookies_ok', '1');
        cookieBanner.classList.add('hidden');
      });
    });
  </script>
</body>
</html>