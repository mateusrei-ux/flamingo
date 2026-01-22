<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <title>Noir Kicks – Sapatilhas de Luxo</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    /* ---------- BASE ---------- */
    :root {
      --bg-main: #050509;
      --bg-alt: #0b0b11;
      --card: #111119;
      --card-soft: #171722;
      --accent: #c59d5f;   /* dourado */
      --accent-soft: rgba(197,157,95,0.22);
      --text-main: #f5f5f5;
      --text-muted: #9b9bb3;
      --border-subtle: rgba(255,255,255,0.06);
      --danger: #ff4d4d;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #151522 0, #050509 55%, #000 100%);
      color: var(--text-main);
      min-height: 100vh;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* ---------- HEADER ---------- */
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(22px);
      background: linear-gradient(to bottom, rgba(5,5,9,0.92), rgba(5,5,9,0.7), transparent);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 0;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      font-size: 13px;
    }

    .logo-mark {
      width: 28px;
      height: 28px;
      border-radius: 999px;
      border: 1px solid var(--accent-soft);
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at 30% 0, #2c2c40, #06060a);
      box-shadow: 0 0 18px rgba(197,157,95,0.26);
      font-size: 14px;
      color: var(--accent);
    }

    .nav-links {
      display: flex;
      gap: 26px;
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      color: var(--text-muted);
    }

    .nav-links a:hover {
      color: var(--text-main);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 13px;
    }

    .nav-mini-text {
      color: var(--text-muted);
    }

    .btn-outline {
      padding: 9px 16px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      background: rgba(11,11,17,0.9);
      color: var(--text-main);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
    }

    .btn-outline span.icon {
      font-size: 14px;
    }

    /* ---------- HERO ---------- */
    .hero {
      padding: 48px 0 32px;
    }

    .hero-inner {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2.6fr);
      gap: 40px;
      align-items: center;
    }

    .hero-kicker {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 4px 10px 4px 4px;
      border-radius: 999px;
      border: 1px solid var(--accent-soft);
      background: rgba(10,10,16,0.86);
      margin-bottom: 18px;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      color: var(--text-muted);
    }

    .hero-kicker-badge {
      padding: 4px 10px;
      border-radius: 999px;
      background: linear-gradient(135deg, #c59d5f, #7a5b30);
      color: #050509;
      font-weight: 600;
    }

    .hero-title {
      font-size: 44px;
      line-height: 1.08;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      margin-bottom: 16px;
    }

    .hero-title span.highlight {
      color: var(--accent);
    }

    .hero-subtitle {
      max-width: 430px;
      color: var(--text-muted);
      font-size: 14px;
      line-height: 1.6;
      margin-bottom: 26px;
    }

    .hero-cta-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 16px;
      margin-bottom: 22px;
    }

    .btn-primary {
      padding: 14px 26px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      font-size: 12px;
      background: linear-gradient(135deg, #f7e5c3, #c59d5f);
      color: #151515;
      box-shadow:
        0 12px 30px rgba(0, 0, 0, 0.85),
        0 0 26px rgba(197,157,95,0.55);
    }

    .hero-secondary {
      font-size: 12px;
      color: var(--text-muted);
    }

    .hero-secondary span {
      color: var(--accent);
    }

    .hero-meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      color: var(--text-muted);
    }

    .hero-meta-label {
      color: var(--accent);
    }

    /* ---------- HERO VISUAL ---------- */
    .hero-visual-card {
      position: relative;
      border-radius: 26px;
      padding: 20px 20px 18px;
      background: radial-gradient(circle at top, #262635, #050509 58%);
      border: 1px solid rgba(255,255,255,0.04);
      box-shadow:
        0 30px 60px rgba(0,0,0,0.9),
        inset 0 0 0 1px rgba(255,255,255,0.03);
      overflow: hidden;
    }

    .hero-tag {
      font-size: 10px;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .hero-shoe-wrapper {
      position: relative;
      margin: 10px 0 16px;
    }

    .hero-shoe-circle {
      position: absolute;
      inset: 8% 4%;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 0, #ffffff15, #000000);
      filter: blur(6px);
      opacity: 0.72;
    }

    .hero-shoe {
      position: relative;
      z-index: 1;
      aspect-ratio: 4 / 3;
      border-radius: 20px;
      border: 1px solid rgba(255,255,255,0.02);
      background:
        radial-gradient(circle at 10% 0, rgba(255,255,255,0.1), transparent 40%),
        radial-gradient(circle at 80% 0, rgba(197,157,95,0.7), transparent 60%),
        linear-gradient(135deg, #050509, #111119);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 18px;
      overflow: hidden;
    }

    .hero-shoe-visual {
      width: 120%;
      transform: rotate(-18deg) translateY(4px);
      filter: drop-shadow(0 28px 40px rgba(0,0,0,0.9));
      /* Placeholder gradient block for the shoe */
      background: linear-gradient(135deg, #f5f5f5, #444);
      border-radius: 40px;
    }

    .hero-stats {
      display: flex;
      justify-content: space-between;
      gap: 8px;
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .hero-stat-pill {
      padding: 7px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.05);
      background: rgba(7,7,11,0.7);
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .hero-stat-pill span.dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: var(--accent);
    }

    .hero-price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
      padding-top: 8px;
      border-top: 1px solid rgba(255,255,255,0.04);
      margin-top: 8px;
    }

    .hero-price-main {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .hero-price-main strong {
      font-size: 17px;
    }

    .hero-price-main span {
      font-size: 11px;
      color: var(--text-muted);
    }

    .btn-ghost {
      padding: 9px 16px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.12);
      background: rgba(5,5,9,0.9);
      font-size: 11px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      cursor: pointer;
    }

    /* ---------- GRID PRODUTOS ---------- */
    .section {
      padding: 8px 0 40px;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .section-title {
      font-size: 16px;
      text-transform: uppercase;
      letter-spacing: 0.22em;
    }

    .section-sub {
      font-size: 12px;
      color: var(--text-muted);
      max-width: 360px;
    }

    .filter-row {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .filter-pill {
      padding: 6px 11px;
      border-radius: 999px;
      border: 1px solid var(--border-subtle);
      cursor: pointer;
    }

    .filter-pill.active {
      border-color: var(--accent);
      background: rgba(197,157,95,0.08);
      color: var(--accent);
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0,1fr));
      gap: 18px;
    }

    .product-card {
      background: radial-gradient(circle at top, #191927, #050509 80%);
      border-radius: 18px;
      border: 1px solid rgba(255,255,255,0.06);
      padding: 10px 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 9px;
      position: relative;
      overflow: hidden;
    }

    .product-badge {
      position: absolute;
      top: 10px;
      left: 10px;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(5,5,5,0.85);
      font-size: 10px;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--accent);
      border: 1px solid rgba(197,157,95,0.4);
    }

    .product-favorite {
      position: absolute;
      top: 10px;
      right: 10px;
      width: 26px;
      height: 26px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.16);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 13px;
      background: rgba(8,8,12,0.9);
      color: var(--text-muted);
      cursor: pointer;
    }

    .product-media {
      border-radius: 14px;
      background: linear-gradient(135deg, #f5f5f5, #999);
      aspect-ratio: 4 / 3;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .product-media-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 0 0, rgba(197,157,95,0.18), transparent 55%);
      mix-blend-mode: screen;
    }

    .product-content {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .product-title-row {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      align-items: center;
    }

    .product-name {
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }

    .product-price {
      font-size: 13px;
    }

    .product-price span.old {
      font-size: 11px;
      text-decoration: line-through;
      color: var(--text-muted);
      margin-right: 4px;
    }

    .product-meta {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: var(--text-muted);
    }

    .product-sizes {
      display: flex;
      gap: 4px;
    }

    .size-pill {
      padding: 3px 7px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.16);
    }

    .size-pill.unavailable {
      opacity: 0.35;
      text-decoration: line-through;
    }

    .product-cta-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 6px;
      gap: 8px;
    }

    .btn-add {
      flex: 1;
      padding: 8px 12px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      background: linear-gradient(135deg, #c59d5f, #7a5b30);
      color: #050509;
    }

    .stock-pill {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--danger);
    }

    /* ---------- FOOTER ---------- */
    footer {
      border-top: 1px solid var(--border-subtle);
      padding: 18px 0 28px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .footer-inner {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }

    .footer-links {
      display: flex;
      gap: 14px;
    }

    /* ---------- RESPONSIVO ---------- */
    @media (max-width: 900px) {
      .hero-inner {
        grid-template-columns: minmax(0,1fr);
      }
      .hero {
        padding-top: 26px;
      }
    }

    @media (max-width: 800px) {
      .nav-links {
        display: none;
      }
      .product-grid {
        grid-template-columns: repeat(2,minmax(0,1fr));
      }
    }

    @media (max-width: 560px) {
      .hero-title {
        font-size: 32px;
      }
      .product-grid {
        grid-template-columns: minmax(0,1fr);
      }
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header>
    <div class="container">
      <nav class="nav">
        <div class="logo">
          <div class="logo-mark">N</div>
          <span>Noir Kicks</span>
        </div>
        <div class="nav-links">
          <a href="#colecao">Coleção</a>
          <a href="#novos">Novos</a>
          <a href="#exclusivos">Exclusivos</a>
        </div>
        <div class="nav-actions">
          <span class="nav-mini-text">Envios 24h · Edição limitada</span>
          <button class="btn-outline">
            <span class="icon">🛒</span>
            <span>Carrinho (0)</span>
          </button>
        </div>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <main>
    <section class="hero">
      <div class="container hero-inner">
        <div>
          <div class="hero-kicker">
            <span class="hero-kicker-badge">Drop Noir 01</span>
            <span>Luxury sneaker boutique</span>
          </div>

          <h1 class="hero-title">
            Sapatilhas <span class="highlight">nocturnas</span> para noites que não acabam.
          </h1>

          <p class="hero-subtitle">
            Uma curadoria de modelos premium, paletas profundas e detalhes metálicos para quem trata cada passo como uma entrada em palco.
          </p>

          <div class="hero-cta-row">
            <button class="btn-primary">Ver coleção exclusiva</button>
            <p class="hero-secondary">
              Pagamento em 3x sem juros · Envio grátis a partir de 150€.
            </p>
          </div>

          <div class="hero-meta-row">
            <span><span class="hero-meta-label">42</span> pares em stock</span>
            <span>Entrega express em Portugal em 24/48h</span>
          </div>
        </div>

        <div class="hero-visual-card">
          <div class="hero-tag">
            <span>Noir Eclipse · Edição Limitada</span>
            <span>1 / 50</span>
          </div>

          <div class="hero-shoe-wrapper">
            <div class="hero-shoe-circle"></div>
            <div class="hero-shoe">
              <div class="hero-shoe-visual"></div>
            </div>
          </div>

          <div class="hero-stats">
            <div class="hero-stat-pill">
              <span class="dot"></span>
              <span>Couro italiano · Palmilha memória</span>
            </div>
            <div class="hero-stat-pill">
              <span class="dot"></span>
              <span>Glow subtil na entressola</span>
            </div>
          </div>

          <div class="hero-price-row">
            <div class="hero-price-main">
              <strong>€289</strong>
              <span>Pré-venda · entrega a partir de 15 Fev</span>
            </div>
            <button class="btn-ghost">Pré-reservar</button>
          </div>
        </div>
      </div>
    </section>

    <!-- COLEÇÃO -->
    <section id="colecao" class="section">
      <div class="container">
        <div class="section-header">
          <div>
            <h2 class="section-title">Coleção principal</h2>
            <p class="section-sub">
              Silhuetas minimalistas, detalhes metálicos e contrastes de luz pensados para ambientes noturnos, rooftops e salas privadas.
            </p>
          </div>
          <div class="filter-row">
            <span>Filtrar:</span>
            <button class="filter-pill active">Todos</button>
            <button class="filter-pill">High-top</button>
            <button class="filter-pill">Low-top</button>
            <button class="filter-pill">Edição limitada</button>
          </div>
        </div>

        <div class="product-grid">
          <!-- PRODUTO 1 -->
          <article class="product-card">
            <div class="product-badge">Mais vendido</div>
            <button class="product-favorite">♡</button>
            <div class="product-media">
              <div class="product-media-overlay"></div>
            </div>
            <div class="product-content">
              <div class="product-title-row">
                <h3 class="product-name">Noir Eclipse</h3>
                <div class="product-price">
                  <span class="old">€310</span>
                  <span>€289</span>
                </div>
              </div>
              <div class="product-meta">
                <span>Couro preto escovado · Detalhes dourados</span>
                <span>4.9 ★</span>
              </div>
              <div class="product-meta">
                <div class="product-sizes">
                  <span class="size-pill">40</span>
                  <span class="size-pill">41</span>
                  <span class="size-pill">42</span>
                  <span class="size-pill">43</span>
                  <span class="size-pill unavailable">44</span>
                </div>
                <span class="stock-pill">Últimos pares</span>
              </div>
              <div class="product-cta-row">
                <button class="btn-add">Adicionar ao carrinho</button>
                <span style="font-size:10px;color:var(--text-muted);">Envio em 24h</span>
              </div>
            </div>
          </article>

          <!-- PRODUTO 2 -->
          <article class="product-card">
            <div class="product-badge">Novidade</div>
            <button class="product-favorite">♡</button>
            <div class="product-media">
              <div class="product-media-overlay"></div>
            </div>
            <div class="product-content">
              <div class="product-title-row">
                <h3 class="product-name">Velvet Midnight</h3>
                <div class="product-price">
                  <span>€259</span>
                </div>
              </div>
              <div class="product-meta">
                <span>Camurça premium · Entressola fumé</span>
                <span>4.8 ★</span>
              </div>
              <div class="product-meta">
                <div class="product-sizes">
                  <span class="size-pill">39</span>
                  <span class="size-pill">40</span>
                  <span class="size-pill">41</span>
                  <span class="size-pill">42</span>
                </div>
                <span class="stock-pill" style="color:var(--accent);">Em stock</span>
              </div>
              <div class="product-cta-row">
                <button class="btn-add">Adicionar ao carrinho</button>
                <span style="font-size:10px;color:var(--text-muted);">Devolução gratuita 30 dias</span>
              </div>
            </div>
          </article>

          <!-- PRODUTO 3 -->
          <article class="product-card">
            <div class="product-badge">Drop limitado</div>
            <button class="product-favorite">♡</button>
            <div class="product-media">
              <div class="product-media-overlay"></div>
            </div>
            <div class="product-content">
              <div class="product-title-row">
                <h3 class="product-name">Carbon Halo</h3>
                <div class="product-price">
                  <span>€320</span>
                </div>
              </div>
              <div class="product-meta">
                <span>Mesh técnico preto · Halo luminoso</span>
                <span>4.9 ★</span>
              </div>
              <div class="product-meta">
                <div class="product-sizes">
                  <span class="size-pill">40</span>
                  <span class="size-pill">41</span>
                  <span class="size-pill">42</span>
                  <span class="size-pill">43</span>
                </div>
                <span class="stock-pill">Só 12 pares</span>
              </div>
              <div class="product-cta-row">
                <button class="btn-add">Adicionar ao carrinho</button>
                <span style="font-size:10px;color:var(--text-muted);">Entrega segura com seguro</span>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>

  <!-- FOOTER -->
  <footer>
    <div class="container footer-inner">
      <span>© 2026 Noir Kicks · Sapatilhas de luxo em edição limitada.</span>
      <div class="footer-links">
        <a href="#">FAQ</a>
        <a href="#">Envios & Devoluções</a>
        <a href="#">Termos & Privacidade</a>
      </div>
    </div>
  </footer>
</body>
</html>
