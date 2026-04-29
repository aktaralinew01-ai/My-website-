<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AKYF Naturals \u2013 Pure From Nature</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@200;300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream:   #f7f2eb;
      --sand:    #e8dece;
      --moss:    #3d4a30;
      --earth:   #7a5c3a;
      --clay:    #c4855a;
      --gold:    #b89a5e;
      --dark:    #1e1c18;
      --muted:   #8a8070;
      --white:   #ffffff;
      --radius:  2px;
      --ease:    cubic-bezier(0.25, 0.46, 0.45, 0.94);
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Jost', sans-serif;
      background: var(--cream);
      color: var(--dark);
      font-weight: 300;
      letter-spacing: 0.02em;
      overflow-x: hidden;
    }

    /* \u2500\u2500 NOISE OVERLAY \u2500\u2500 */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");
      opacity: 0.025;
      pointer-events: none;
      z-index: 9999;
    }

    /* \u2500\u2500 HEADER \u2500\u2500 */
    header {
      position: fixed; top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.4rem 4rem;
      background: rgba(247,242,235,0.88);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(184,154,94,0.18);
      transition: padding 0.4s var(--ease);
    }

    .logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.55rem;
      font-weight: 600;
      letter-spacing: 0.22em;
      color: var(--moss);
      text-transform: uppercase;
      text-decoration: none;
    }

    .logo span {
      color: var(--gold);
    }

    nav { display: flex; gap: 2.5rem; align-items: center; }
    nav a {
      font-size: 0.72rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--muted);
      text-decoration: none;
      transition: color 0.25s;
    }
    nav a:hover { color: var(--moss); }

    .nav-cta {
      background: var(--moss);
      color: var(--cream) !important;
      padding: 0.6rem 1.4rem;
      border-radius: var(--radius);
      transition: background 0.25s, transform 0.2s !important;
    }
    .nav-cta:hover { background: var(--earth) !important; transform: translateY(-1px); }

    /* \u2500\u2500 HERO \u2500\u2500 */
    .hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      padding-top: 80px;
      overflow: hidden;
    }

    .hero-left {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 6rem 4rem 4rem 4rem;
      position: relative;
    }

    .hero-eyebrow {
      font-size: 0.68rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--clay);
      margin-bottom: 1.5rem;
      display: flex;
      align-items: center;
      gap: 0.8rem;
      opacity: 0;
      animation: fadeUp 0.9s var(--ease) 0.2s forwards;
    }
    .hero-eyebrow::before {
      content: '';
      display: block;
      width: 32px; height: 1px;
      background: var(--clay);
    }

    .hero-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3.2rem, 6vw, 5.5rem);
      font-weight: 300;
      line-height: 1.05;
      color: var(--moss);
      margin-bottom: 1.8rem;
      opacity: 0;
      animation: fadeUp 1s var(--ease) 0.4s forwards;
    }
    .hero-title em {
      font-style: italic;
      color: var(--earth);
    }

    .hero-desc {
      font-size: 0.95rem;
      line-height: 1.85;
      color: var(--muted);
      max-width: 420px;
      margin-bottom: 2.8rem;
      opacity: 0;
      animation: fadeUp 1s var(--ease) 0.6s forwards;
    }

    .hero-actions {
      display: flex; gap: 1.2rem; align-items: center;
      opacity: 0;
      animation: fadeUp 1s var(--ease) 0.8s forwards;
    }

    .btn-primary {
      background: var(--moss);
      color: var(--cream);
      padding: 0.95rem 2.5rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.72rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      border: none; cursor: pointer;
      border-radius: var(--radius);
      transition: background 0.3s, transform 0.2s;
      text-decoration: none;
      display: inline-block;
    }
    .btn-primary:hover { background: var(--earth); transform: translateY(-2px); }

    .btn-ghost {
      background: transparent;
      color: var(--moss);
      padding: 0.95rem 2.5rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.72rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      border: 1px solid var(--moss); cursor: pointer;
      border-radius: var(--radius);
      transition: all 0.3s;
      text-decoration: none;
      display: inline-block;
    }
    .btn-ghost:hover { background: var(--moss); color: var(--cream); }

    .hero-right {
      position: relative;
      overflow: hidden;
    }

    .hero-mosaic {
      display: grid;
      grid-template-columns: 1fr 1fr;
      grid-template-rows: 1fr 1fr;
      height: 100%;
      gap: 3px;
    }

    .mosaic-cell {
      overflow: hidden;
      position: relative;
    }

    .mosaic-cell img {
      width: 100%; height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.8s var(--ease);
      filter: saturate(0.9) brightness(0.95);
    }
    .mosaic-cell:hover img { transform: scale(1.06); filter: saturate(1.1) brightness(1); }

    .mosaic-label {
      position: absolute; bottom: 1rem; left: 1rem;
      font-size: 0.6rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      background: rgba(247,242,235,0.85);
      backdrop-filter: blur(6px);
      color: var(--moss);
      padding: 0.3rem 0.7rem;
      border-radius: var(--radius);
    }

    /* \u2500\u2500 MARQUEE \u2500\u2500 */
    .marquee-wrap {
      background: var(--moss);
      padding: 1rem 0;
      overflow: hidden;
    }
    .marquee-track {
      display: flex;
      white-space: nowrap;
      animation: marquee 20s linear infinite;
      gap: 0;
    }
    .marquee-item {
      font-size: 0.65rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: rgba(247,242,235,0.7);
      padding: 0 2.5rem;
      display: inline-flex;
      align-items: center;
      gap: 2.5rem;
    }
    .marquee-item::after {
      content: '\u2726';
      color: var(--gold);
      font-size: 0.5rem;
    }

    /* \u2500\u2500 TRUST BAR \u2500\u2500 */
    .trust-bar {
      display: flex;
      justify-content: center;
      gap: 4rem;
      padding: 3rem 4rem;
      border-bottom: 1px solid var(--sand);
    }
    .trust-item {
      display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
      opacity: 0;
      animation: fadeIn 0.8s var(--ease) forwards;
    }
    .trust-item:nth-child(1) { animation-delay: 0.1s; }
    .trust-item:nth-child(2) { animation-delay: 0.2s; }
    .trust-item:nth-child(3) { animation-delay: 0.3s; }
    .trust-item:nth-child(4) { animation-delay: 0.4s; }

    .trust-icon {
      width: 40px; height: 40px;
      display: flex; align-items: center; justify-content: center;
      color: var(--gold);
      font-size: 1.4rem;
    }
    .trust-label {
      font-size: 0.7rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
      text-align: center;
    }

    /* \u2500\u2500 SECTION HEADERS \u2500\u2500 */
    .section-header {
      text-align: center;
      padding: 5rem 2rem 3rem;
    }
    .section-eyebrow {
      font-size: 0.65rem;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--clay);
      margin-bottom: 1rem;
      display: flex; align-items: center; justify-content: center; gap: 1rem;
    }
    .section-eyebrow::before, .section-eyebrow::after {
      content: '';
      display: block; width: 40px; height: 1px;
      background: var(--clay); opacity: 0.5;
    }
    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.2rem, 4vw, 3.5rem);
      font-weight: 300;
      color: var(--moss);
      line-height: 1.15;
    }
    .section-title em { font-style: italic; color: var(--earth); }

    /* \u2500\u2500 PRODUCTS GRID \u2500\u2500 */
    .products {
      padding: 1rem 4rem 6rem;
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.5px;
      background: var(--sand);
    }

    /* \u2500\u2500 PRODUCT CARD \u2500\u2500 */
    .card {
      background: var(--cream);
      position: relative;
      overflow: hidden;
      cursor: pointer;
      transition: background 0.3s;
    }
    .card:hover { background: var(--white); }

    .card-image-wrap {
      position: relative;
      aspect-ratio: 4/5;
      overflow: hidden;
    }

    .card-image-wrap img {
      width: 100%; height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.9s var(--ease), filter 0.6s;
      filter: saturate(0.85);
    }
    .card:hover .card-image-wrap img {
      transform: scale(1.07);
      filter: saturate(1.05);
    }

    .card-badge {
      position: absolute; top: 1rem; left: 1rem;
      background: var(--moss);
      color: var(--cream);
      font-size: 0.56rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      padding: 0.35rem 0.75rem;
      border-radius: var(--radius);
      z-index: 2;
    }

    .card-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(30,28,24,0.5) 0%, transparent 55%);
      opacity: 0;
      transition: opacity 0.5s var(--ease);
      z-index: 1;
      display: flex; align-items: flex-end; justify-content: center;
      padding-bottom: 1.5rem;
    }
    .card:hover .card-overlay { opacity: 1; }

    .card-overlay-btn {
      background: var(--cream);
      color: var(--moss);
      font-family: 'Jost', sans-serif;
      font-size: 0.65rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      padding: 0.65rem 1.6rem;
      border: none; cursor: pointer;
      border-radius: var(--radius);
      transform: translateY(12px);
      transition: transform 0.4s var(--ease), background 0.3s;
    }
    .card:hover .card-overlay-btn { transform: translateY(0); }
    .card-overlay-btn:hover { background: var(--gold); color: var(--white); }

    .card-body {
      padding: 1.5rem 1.5rem 2rem;
    }

    .card-category {
      font-size: 0.6rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--clay);
      margin-bottom: 0.5rem;
    }

    .card-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.55rem;
      font-weight: 400;
      color: var(--moss);
      line-height: 1.2;
      margin-bottom: 0.75rem;
    }

    .card-desc {
      font-size: 0.8rem;
      line-height: 1.75;
      color: var(--muted);
      margin-bottom: 1.2rem;
    }

    .card-features {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-bottom: 1.4rem;
    }
    .feature-tag {
      font-size: 0.58rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--earth);
      border: 1px solid rgba(196,133,90,0.3);
      padding: 0.28rem 0.65rem;
      border-radius: 50px;
    }

    .card-footer {
      display: flex; align-items: center; justify-content: space-between;
      border-top: 1px solid var(--sand);
      padding-top: 1.2rem;
    }

    .card-weight {
      font-size: 0.65rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
    }

    .card-price {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.6rem;
      font-weight: 600;
      color: var(--earth);
    }
    .card-price span {
      font-family: 'Jost', sans-serif;
      font-size: 0.75rem;
      font-weight: 300;
      color: var(--muted);
      letter-spacing: 0.08em;
    }

    /* \u2500\u2500 PHILOSOPHY STRIP \u2500\u2500 */
    .philosophy {
      display: grid;
      grid-template-columns: 1fr 1fr;
      min-height: 60vh;
      margin: 0 4rem;
      border: 1px solid var(--sand);
      border-radius: 4px;
      overflow: hidden;
    }

    .philosophy-image {
      position: relative;
      overflow: hidden;
    }

    .philosophy-image img {
      width: 100%; height: 100%;
      object-fit: cover;
      filter: saturate(0.7) sepia(0.15);
      transition: filter 0.5s, transform 0.8s;
      display: block;
    }
    .philosophy:hover .philosophy-image img {
      filter: saturate(0.9) sepia(0.05);
      transform: scale(1.03);
    }

    .philosophy-content {
      padding: 4rem;
      display: flex; flex-direction: column; justify-content: center;
      background: var(--moss);
      color: var(--cream);
    }

    .philosophy-eyebrow {
      font-size: 0.62rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.5rem;
    }

    .philosophy-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.8rem, 3vw, 2.8rem);
      font-weight: 300;
      line-height: 1.15;
      margin-bottom: 1.5rem;
      color: var(--cream);
    }
    .philosophy-title em { font-style: italic; color: var(--gold); opacity: 0.85; }

    .philosophy-text {
      font-size: 0.88rem;
      line-height: 1.95;
      color: rgba(247,242,235,0.65);
      max-width: 400px;
    }

    .philosophy-divider {
      width: 40px; height: 1px;
      background: var(--gold);
      opacity: 0.5;
      margin: 2rem 0;
    }

    .philosophy-stats {
      display: flex; gap: 3rem;
    }
    .stat-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.2rem;
      font-weight: 300;
      color: var(--gold);
      display: block;
    }
    .stat-label {
      font-size: 0.65rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: rgba(247,242,235,0.5);
    }

    /* \u2500\u2500 MODAL \u2500\u2500 */
    .modal-backdrop {
      position: fixed; inset: 0;
      background: rgba(30,28,24,0.7);
      backdrop-filter: blur(8px);
      z-index: 200;
      opacity: 0; pointer-events: none;
      transition: opacity 0.4s var(--ease);
      display: flex; align-items: center; justify-content: center;
      padding: 2rem;
    }
    .modal-backdrop.open { opacity: 1; pointer-events: all; }

    .modal {
      background: var(--cream);
      max-width: 860px; width: 100%;
      display: grid; grid-template-columns: 1fr 1fr;
      border-radius: 4px;
      overflow: hidden;
      transform: translateY(30px) scale(0.97);
      transition: transform 0.4s var(--ease);
      max-height: 90vh;
    }
    .modal-backdrop.open .modal { transform: none; }

    .modal-image { overflow: hidden; }
    .modal-image img {
      width: 100%; height: 100%;
      object-fit: cover;
      display: block;
    }

    .modal-body {
      padding: 3rem;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
    }

    .modal-close {
      align-self: flex-end;
      background: none; border: none;
      font-size: 1.3rem; cursor: pointer;
      color: var(--muted);
      margin-bottom: 1.5rem;
      transition: color 0.2s;
      line-height: 1;
    }
    .modal-close:hover { color: var(--dark); }

    .modal-category {
      font-size: 0.62rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--clay);
      margin-bottom: 0.5rem;
    }

    .modal-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.2rem;
      font-weight: 400;
      color: var(--moss);
      line-height: 1.15;
      margin-bottom: 1rem;
    }

    .modal-desc {
      font-size: 0.87rem;
      line-height: 1.85;
      color: var(--muted);
      margin-bottom: 1.5rem;
    }

    .modal-features {
      display: flex; flex-wrap: wrap; gap: 0.4rem;
      margin-bottom: 1.5rem;
    }

    .modal-price-row {
      display: flex; align-items: center;
      justify-content: space-between;
      border-top: 1px solid var(--sand);
      padding-top: 1.5rem;
      margin-top: auto;
    }

    .modal-price {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      color: var(--earth);
    }

    .modal-add-btn {
      background: var(--moss);
      color: var(--cream);
      padding: 0.85rem 2rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.7rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      border: none; cursor: pointer;
      border-radius: var(--radius);
      transition: background 0.3s, transform 0.2s;
    }
    .modal-add-btn:hover { background: var(--earth); transform: translateY(-1px); }

    /* \u2500\u2500 FOOTER \u2500\u2500 */
    footer {
      background: var(--dark);
      color: rgba(247,242,235,0.55);
      padding: 4rem 4rem 2rem;
      margin-top: 6rem;
    }

    .footer-top {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 3rem;
      padding-bottom: 3rem;
      border-bottom: 1px solid rgba(184,154,94,0.12);
    }

    .footer-brand .logo { color: var(--cream); margin-bottom: 1rem; display: block; }
    .footer-brand p { font-size: 0.8rem; line-height: 1.8; max-width: 260px; }

    .footer-col h4 {
      font-size: 0.65rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.2rem;
    }
    .footer-col ul { list-style: none; }
    .footer-col ul li { margin-bottom: 0.6rem; }
    .footer-col ul li a {
      font-size: 0.8rem;
      color: rgba(247,242,235,0.45);
      text-decoration: none;
      transition: color 0.25s;
    }
    .footer-col ul li a:hover { color: var(--cream); }

    .footer-bottom {
      display: flex; justify-content: space-between; align-items: center;
      padding-top: 2rem;
      font-size: 0.7rem;
    }

    /* \u2500\u2500 CART TOAST \u2500\u2500 */
    .toast {
      position: fixed; bottom: 2rem; right: 2rem;
      background: var(--moss);
      color: var(--cream);
      padding: 1rem 1.8rem;
      border-radius: var(--radius);
      font-size: 0.8rem;
      letter-spacing: 0.05em;
      z-index: 300;
      transform: translateY(20px);
      opacity: 0;
      transition: all 0.4s var(--ease);
      pointer-events: none;
    }
    .toast.show { transform: translateY(0); opacity: 1; }

    /* \u2500\u2500 ANIMATIONS \u2500\u2500 */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(22px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to   { opacity: 1; }
    }
    @keyframes marquee {
      from { transform: translateX(0); }
      to   { transform: translateX(-50%); }
    }

    /* Scroll reveal */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.8s var(--ease), transform 0.8s var(--ease);
    }
    .reveal.visible {
      opacity: 1; transform: none;
    }
    .reveal-delay-1 { transition-delay: 0.1s; }
    .reveal-delay-2 { transition-delay: 0.2s; }
    .reveal-delay-3 { transition-delay: 0.3s; }
    .reveal-delay-4 { transition-delay: 0.4s; }

    /* \u2500\u2500 RESPONSIVE \u2500\u2500 */
    @media (max-width: 1100px) {
      .products-grid { grid-template-columns: repeat(2, 1fr); }
      header { padding: 1.2rem 2rem; }
      .products { padding: 1rem 2rem 5rem; }
    }

    @media (max-width: 768px) {
      .hero { grid-template-columns: 1fr; min-height: auto; }
      .hero-left { padding: 8rem 2rem 3rem; }
      .hero-right { height: 55vh; }
      .philosophy { grid-template-columns: 1fr; margin: 0 2rem; }
      .philosophy-image { height: 280px; }
      .philosophy-content { padding: 2.5rem; }
      .footer-top { grid-template-columns: 1fr 1fr; gap: 2rem; }
      .modal { grid-template-columns: 1fr; }
      .modal-image { height: 280px; }
      nav { display: none; }
      .trust-bar { gap: 2rem; flex-wrap: wrap; padding: 2rem; }
      .footer-top { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- \u2500\u2500 HEADER \u2500\u2500 -->
<header>
  <a class="logo" href="#">AKYF <span>Naturals</span></a>
  <nav>
    <a href="#">Shop</a>
    <a href="#">Our Story</a>
    <a href="#">Ingredients</a>
    <a href="#">Journal</a>
    <a href="#" class="nav-cta">Order Now</a>
  </nav>
</header>

<!-- \u2500\u2500 HERO \u2500\u2500 -->
<section class="hero">
  <div class="hero-left">
    <p class="hero-eyebrow">Pure from nature \u00b7 Est. 2024</p>
    <h1 class="hero-title">Nature's Finest,<br><em>Delivered</em><br>to Your Door</h1>
    <p class="hero-desc">Handpicked, sun-dried, and stone-ground with
