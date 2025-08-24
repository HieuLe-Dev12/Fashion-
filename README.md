# Fashion-<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>LUMIÈRE – Fashion House</title>
  <meta name="description" content="LUMIÈRE – Thời trang cao cấp. Tối giản, tinh xảo, sang trọng." />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#0f0f10;            /* deep black */
      --bg-soft:#151517;
      --text:#eceae3;          /* ivory */
      --muted:#bcb8ab;         /* soft beige */
      --gold:#c9a227;          /* accent gold */
      --line:rgba(255,255,255,.08);
      --card:rgba(255,255,255,.035);
      --radius:18px;
      --shadow:0 10px 30px rgba(0,0,0,.35);
      --blur:10px;
      --focus:0 0 0 3px rgba(201,162,39,.35);
      --max:1180px;
      --speed:.6s;
    }
    @media (prefers-color-scheme: light){
      :root{ --bg:#fbfaf7; --bg-soft:#f3f0ea; --text:#141414; --muted:#5a574f; --line:rgba(0,0,0,.08); --card:rgba(0,0,0,.035); --shadow:0 10px 30px rgba(0,0,0,.08); --focus:0 0 0 3px rgba(201,162,39,.25); }
      header.navbar{backdrop-filter:none;}
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,"Noto Sans",sans-serif;
      color:var(--text);
      background:
        radial-gradient(1200px 600px at 80% -10%, rgba(201,162,39,.12), transparent 60%),
        radial-gradient(900px 500px at 0% 20%, rgba(255,255,255,.06), transparent 55%),
        var(--bg);
      letter-spacing:.2px;
      -webkit-font-smoothing:antialiased; text-rendering:optimizeLegibility;
    }
    a{color:inherit; text-decoration:none}
    img{max-width:100%; display:block}

    /* Navbar */
    header.navbar{
      position:sticky; top:0; z-index:40;
      backdrop-filter:saturate(140%) blur(8px);
      background:linear-gradient(to bottom, rgba(15,15,16,.8), rgba(15,15,16,.35));
      border-bottom:1px solid var(--line);
    }
    .nav-wrap{max-width:var(--max); margin:0 auto; display:flex; align-items:center; gap:16px; padding:14px 20px;}
    .brand{
      font-family:"Playfair Display",serif; font-weight:700; letter-spacing:1.6px; font-size:20px;
      display:flex; align-items:center; gap:10px;
    }
    .brand .dot{width:10px; height:10px; border-radius:50%; background:var(--gold); box-shadow:0 0 0 4px rgba(201,162,39,.18)}
    nav.menu{margin-left:auto; display:flex; gap:22px; align-items:center; flex-wrap:wrap}
    nav.menu a{opacity:.85}
    nav.menu a:hover{opacity:1}
    .btn{
      padding:10px 16px; border-radius:999px; border:1px solid var(--line); background:linear-gradient(to bottom, rgba(255,255,255,.06), rgba(255,255,255,.02));
      box-shadow:inset 0 1px rgba(255,255,255,.06);
      transition:transform .18s ease, background .2s ease, box-shadow .2s ease;
      display:inline-flex; align-items:center; gap:10px;
    }
    .btn:hover{transform:translateY(-1px)}
    .btn.gold{border:0; background:linear-gradient(180deg, #f5d67a, #caa227); color:#1a1a1a; font-weight:600; box-shadow:0 10px 20px rgba(201,162,39,.28)}
    .btn.gold:hover{box-shadow:0 14px 28px rgba(201,162,39,.35)}

    /* Hero */
    .hero{
      position:relative; isolation:isolate; overflow:hidden;
      border-bottom:1px solid var(--line);
      background:
        radial-gradient(800px 500px at 85% 10%, rgba(201,162,39,.18), transparent 60%),
        linear-gradient(180deg, rgba(0,0,0,.15), transparent 35%),
        var(--bg);
    }
    .hero-inner{max-width:var(--max); margin:0 auto; padding:86px 20px 72px; display:grid; grid-template-columns:1.05fr .95fr; gap:40px; align-items:end}
    .kicker{letter-spacing:3px; text-transform:uppercase; color:var(--muted); font-size:12px; margin-bottom:12px}
    h1.title{
      font-family:"Playfair Display",serif; font-weight:600; line-height:1.02; font-size:clamp(40px, 5vw, 72px); margin:0 0 18px;
    }
    .lead{color:var(--muted); font-size:18px; line-height:1.65; max-width:60ch; margin-bottom:26px}
    .hero-cta{display:flex; gap:12px; flex-wrap:wrap}
    .hero-media{
      position:relative; border-radius:var(--radius); padding:8px; background:linear-gradient(135deg, rgba(201,162,39,.15), rgba(255,255,255,.03)); border:1px solid var(--line);
      box-shadow:var(--shadow);
    }
    .media-frame{
      border-radius:calc(var(--radius) - 6px);
      overflow:hidden; position:relative; aspect-ratio:4/5;
      background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
    }
    .media-frame img{width:100%; height:100%; object-fit:cover; filter:contrast(1.04) saturate(1.02)}
    .chip{
      position:absolute; left:14px; bottom:14px;
      background:rgba(0,0,0,.45); border:1px solid var(--line); padding:10px 14px; border-radius:14px; backdrop-filter:blur(10px);
      display:flex; align-items:center; gap:10px; font-size:14px;
    }
    .chip .dot{width:8px; height:8px; border-radius:50%; background:var(--gold)}

    /* Collections */
    section{scroll-margin-top:90px}
    .section{max-width:var(--max); margin:0 auto; padding:70px 20px}
    .section-head{display:flex; align-items:end; justify-content:space-between; gap:20px; margin-bottom:26px}
    .section h2{
      font-family:"Playfair Display",serif; font-weight:600; font-size:clamp(28px,3vw,44px); margin:0
    }
    .section p.sub{color:var(--muted); margin:6px 0 0}
    .grid{
      display:grid; gap:18px;
      grid-template-columns:repeat(12,1fr);
    }
    .collection-card{
      grid-column:span 6;
      background:linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));
      border:1px solid var(--line); border-radius:var(--radius); overflow:hidden; position:relative; isolation:isolate;
      transition:transform .25s ease, box-shadow .25s ease;
    }
    .collection-card:hover{transform:translateY(-4px); box-shadow:0 20px 50px rgba(0,0,0,.35)}
    .collection-card .img{aspect-ratio:5/4; background:var(--bg-soft)}
    .collection-card .img img{width:100%; height:100%; object-fit:cover}
    .collection-card .meta{
      display:flex; align-items:center; justify-content:space-between; padding:16px 18px; border-top:1px solid var(--line)
    }
    .badge{padding:6px 10px; border-radius:999px; border:1px solid var(--line); color:var(--muted); font-size:12px}

    /* Carousel */
    .carousel{
      position:relative; border:1px solid var(--line); border-radius:var(--radius); overflow:hidden; background:var(--card)
    }
    .track{display:flex; transition:transform var(--speed) cubic-bezier(.2,.7,.2,1)}
    .product{min-width:280px; max-width:320px; flex:0 0 auto; padding:18px; border-right:1px solid var(--line)}
    .product:last-child{border-right:0}
    .ph{border-radius:12px; overflow:hidden; background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02)); aspect-ratio:4/5}
    .ph img{width:100%; height:100%; object-fit:cover}
    .price{margin-top:12px; font-weight:600}
    .muted{color:var(--muted)}
    .car-ctrl{
      position:absolute; inset:auto 10px 10px auto; display:flex; gap:8px;
    }
    .iconbtn{
      width:42px; height:42px; border-radius:12px; border:1px solid var(--line); background:rgba(0,0,0,.35);
      display:grid; place-items:center; cursor:pointer; backdrop-filter:blur(6px);
      transition:transform .15s ease, background .2s ease;
    }
    .iconbtn:hover{transform:translateY(-1px); background:rgba(0,0,0,.5)}
    .iconbtn:focus-visible{outline:none; box-shadow:var(--focus)}

    /* Lookbook */
    .lookbook{
      display:grid; gap:18px; grid-template-columns:2fr 1fr; align-items:stretch;
    }
    .lb-big,.lb-small{
      border:1px solid var(--line); border-radius:var(--radius); overflow:hidden; background:var(--card); position:relative;
    }
    .lb-big .img{aspect-ratio:16/9}
    .lb-small .img{aspect-ratio:1/1}
    .tag{
      position:absolute; top:12px; left:12px; background:rgba(0,0,0,.45); border:1px solid var(--line);
      padding:8px 12px; border-radius:999px; font-size:12px; backdrop-filter:blur(8px)
    }

    /* Newsletter */
    .newsletter{
      border:1px solid var(--line); border-radius:calc(var(--radius) + 4px);
      padding:28px; background:
        radial-gradient(600px 300px at 0% 0%, rgba(201,162,39,.12), transparent 60%),
        linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
    }
    .form{display:flex; gap:10px; flex-wrap:wrap}
    .input{
      flex:1 1 260px; padding:14px 16px; border-radius:12px; border:1px solid var(--line);
      background:rgba(0,0,0,.25); color:var(--text)
    }
    .input::placeholder{color:var(--muted)}
    .btn[disabled]{opacity:.6; cursor:not-allowed}

    /* Footer */
    footer{
      border-top:1px solid var(--line); margin-top:60px;
      background:linear-gradient(to top, rgba(0,0,0,.35), transparent);
    }
    .foot{max-width:var(--max); margin:0 auto; padding:36px 20px; display:grid; gap:24px; grid-template-columns:1.5fr repeat(3,1fr)}
    .foot h4{margin:0 0 10px; font-weight:600}
    .foot a{display:block; color:var(--muted); margin:6px 0}
    .copy{max-width:var(--max); margin:0 auto; padding:14px 20px; color:var(--muted); border-top:1px solid var(--line); display:flex; justify-content:space-between; gap:12px; flex-wrap:wrap}
    .sr-only{position:absolute!important; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); border:0}

    /* Responsive */
    @media (max-width:980px){ .hero-inner{grid-template-columns:1fr; padding-top:64px} .collection-card{grid-column:span 12} .lookbook{grid-template-columns:1fr} .foot{grid-template-columns:1fr 1fr} }
    @media (max-width:640px){ nav.menu{display:none} .foot{grid-template-columns:1fr} }
    @media (prefers-reduced-motion: reduce){
      .track{transition:none}
      .collection-card,.btn{transition:none}
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <header class="navbar" role="navigation" aria-label="Điều hướng chính">
    <div class="nav-wrap">
      <div class="brand" aria-label="LUMIÈRE">
        <span class="dot" aria-hidden="true"></span> LUMIÈRE
      </div>
      <nav class="menu" aria-label="Menu">
        <a href="#collections">Bộ sưu tập</a>
        <a href="#products">Sản phẩm</a>
        <a href="#lookbook">Lookbook</a>
        <a href="#about">Về chúng tôi</a>
      </nav>
      <button class="btn gold" onclick="document.getElementById('newsletter').scrollIntoView({behavior:'smooth'})" aria-label="Đăng ký nhận tin">
        <!-- cart icon -->
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M6 6h15l-1.5 9h-12z" stroke="#1a1a1a" stroke-width="1.5"/><circle cx="9" cy="20" r="1.4" fill="#1a1a1a"/><circle cx="18" cy="20" r="1.4" fill="#1a1a1a"/></svg>
        Mua sắm
      </button>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-inner">
      <div>
        <div class="kicker">NEW SEASON • FW/25</div>
        <h1 class="title">Tinh giản <em>đến</em> tinh xảo.</h1>
        <p class="lead">
          Tôn vinh đường cắt tối giản, chất liệu cao cấp & phom dáng chuẩn xác. LUMIÈRE mang đến trải nghiệm thời trang sang trọng cho thế hệ hiện đại.
        </p>
        <div class="hero-cta">
          <a class="btn gold" href="#collections" aria-label="Xem bộ sưu tập">Xem bộ sưu tập</a>
          <a class="btn" href="#products" aria-label="Khám phá sản phẩm">Khám phá</a>
        </div>
      </div>

      <div class="hero-media" aria-hidden="true">
        <div class="media-frame">
          <img alt="" src="https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=1200&auto=format&fit=crop" />
          <div class="chip"><span class="dot"></span> Atelier Crafted • Limited</div>
        </div>
      </div>
    </div>
  </section>

  <!-- COLLECTIONS -->
  <section class="section" id="collections">
    <div class="section-head">
      <div>
        <h2>Bộ sưu tập</h2>
        <p class="sub">Các capsule được tuyển chọn cho mùa Thu – Đông.</p>
      </div>
      <a class="btn" href="#products" aria-label="Xem tất cả sản phẩm">Xem tất cả</a>
    </div>

    <div class="grid">
      <article class="collection-card">
        <div class="img">
          <img alt="Tailored Essentials" src="https://images.unsplash.com/photo-1520975922284-21e9a6c9d6c7?q=80&w=1400&auto=format&fit=crop">
        </div>
        <div class="meta">
          <div>
            <div style="font-weight:600">Tailored Essentials</div>
            <div class="muted">Suit • Blazer • Trousers</div>
          </div>
          <span class="badge">FW/25</span>
        </div>
      </article>

      <article class="collection-card">
        <div class="img">
          <img alt="Noir Monochrome" src="https://images.unsplash.com/photo-1519741497680-dfc2b8b6e566?q=80&w=1400&auto=format&fit=crop">
        </div>
        <div class="meta">
          <div>
            <div style="font-weight:600">Noir Monochrome</div>
            <div class="muted">All Black • Minimal</div>
          </div>
          <span class="badge">Signature</span>
        </div>
      </article>
    </div>
  </section>

  <!-- PRODUCTS CAROUSEL -->
  <section class="section" id="products" aria-label="Sản phẩm nổi bật">
    <div class="section-head">
      <div>
        <h2>Sản phẩm nổi bật</h2>
        <p class="sub">Thiết kế chủ lực, giới hạn số lượng.</p>
      </div>
      <div class="kicker">Free shipping • 7-day return</div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track" role="list">
        <!-- Item -->
        <div class="product" role="listitem">
          <div class="ph"><img alt="Blazer dáng suông" src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?q=80&w=1000&auto=format&fit=crop"></div>
          <div style="margin-top:12px; font-weight:600">Blazer dáng suông <span class="badge">New</span></div>
          <div class="muted">Wool blend • Noir</div>
          <div class="price">3.290.000₫</div>
          <button class="btn" style="margin-top:10px">Thêm vào giỏ</button>
        </div>
        <div class="product" role="listitem">
          <div class="ph"><img alt="Áo sơ mi lụa" src="https://images.unsplash.com/photo-1503342296413-28a6ec3768d9?q=80&w=1000&auto=format&fit=crop"></div>
          <div style="margin-top:12px; font-weight:600">Áo sơ mi lụa</div>
          <div class="muted">Mulberry silk • Ivory</div>
          <div class="price">1.690.000₫</div>
          <button class="btn">Thêm vào giỏ</button>
        </div>
        <div class="product" role="listitem">
          <div class="ph"><img alt="Quần tây ly" src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?q=80&w=1000&auto=format&fit=crop"></div>
          <div style="margin-top:12px; font-weight:600">Quần tây ly</div>
          <div class="muted">Crease fit • Charcoal</div>
          <div class="price">1.290.000₫</div>
          <button class="btn">Thêm vào giỏ</button>
        </div>
        <div class="product" role="listitem">
          <div class="ph"><img alt="Đầm midi satin" src="https://images.unsplash.com/photo-1520975922284-21e9a6c9d6c7?q=80&w=1000&auto=format&fit=crop"></div>
          <div style="margin-top:12px; font-weight:600">Đầm midi satin</div>
          <div class="muted">Bias cut • Champagne</div>
          <div class="price">2.450.000₫</div>
          <button class="btn">Thêm vào giỏ</button>
        </div>
        <div class="product" role="listitem">
          <div class="ph"><img alt="Áo khoác trench" src="https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=1000&auto=format&fit=crop"></div>
          <div style="margin-top:12px; font-weight:600">Áo khoác trench</div>
          <div class="muted">Water-repellent • Camel</div>
          <div class="price">3.990.000₫</div>
          <button class="btn">Thêm vào giỏ</button>
        </div>
      </div>

      <div class="car-ctrl" aria-hidden="false">
        <button class="iconbtn" data-prev aria-label="Sản phẩm trước">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M15 6l-6 6 6 6" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button>
        <button class="iconbtn" data-next aria-label="Sản phẩm sau">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M9 6l6 6-6 6" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button>
      </div>
    </div>
  </section>

  <!-- LOOKBOOK -->
  <section class="section" id="lookbook">
    <div class="section-head">
      <div>
        <h2>Lookbook</h2>
        <p class="sub">Khoảnh khắc hậu trường & street style.</p>
      </div>
      <a class="btn" href="#newsletter">Nhận ưu đãi</a>
    </div>

    <div class="lookbook">
      <article class="lb-big">
        <div class="img">
          <img alt="Lookbook 1" src="https://images.unsplash.com/photo-1550246140-29d4309f8d52?q=80&w=1600&auto=format&fit=crop">
        </div>
        <span class="tag">Editorial</span>
      </article>
      <article class="lb-small">
        <div class="img">
          <img alt="Lookbook 2" src="https://images.unsplash.com/photo-1544441893-675973e3197a?q=80&w=1600&auto=format&fit=crop">
        </div>
        <span class="tag">Backstage</span>
      </article>
    </div>
  </section>

  <!-- ABOUT + NEWSLETTER -->
  <section class="section" id="about">
    <div class="grid" style="grid-template-columns:repeat(12,1fr); gap:24px">
      <div style="grid-column:span 7">
        <h2>Về LUMIÈRE</h2>
        <p class="sub" style="margin-bottom:16px">Thành lập 2025 • Made in Vietnam</p>
        <p style="color:var(--muted); line-height:1.8">
          Chúng tôi theo đuổi chủ nghĩa tối giản có chiều sâu – nơi từng đường may đều có lý do để tồn tại.
          Chất liệu cao cấp, thiết kế tinh tế, trải nghiệm mua sắm chỉn chu.
        </p>
        <ul style="color:var(--muted); line-height:1.9; padding-left:18px">
          <li>Chất liệu chọn lọc: wool, silk, linen blend.</li>
          <li>Phom dáng định hình bởi thợ may bậc thầy.</li>
          <li>Đóng gói tối giản, thân thiện môi trường.</li>
        </ul>
      </div>

      <aside id="newsletter" class="newsletter" style="grid-column:span 5">
        <h3 style="margin:0 0 10px; font-size:22px; font-weight:600">Nhận tin mới & ưu đãi</h3>
        <p style="margin:0 0 16px; color:var(--muted)">Giảm 10% cho đơn đầu tiên – chỉ cần email của bạn.</p>
        <form class="form" onsubmit="subscribe(event)" aria-label="Form nhận bản tin">
          <label class="sr-only" for="email">Email</label>
          <input class="input" id="email" name="email" type="email" placeholder="you@example.com" required autocomplete="email" />
          <button class="btn gold" id="subBtn" type="submit">Đăng ký</button>
        </form>
        <p id="subMsg" class="muted" style="margin-top:10px"></p>
      </aside>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="foot">
      <div>
        <div class="brand"><span class="dot"></span> LUMIÈRE</div>
        <p class="muted" style="margin:10px 0 0">Thời trang tối giản – sang trọng, bền vững.</p>
      </div>
      <div>
        <h4>Danh mục</h4>
        <a href="#collections">Bộ sưu tập</a>
        <a href="#products">Sản phẩm</a>
        <a href="#lookbook">Lookbook</a>
      </div>
      <div>
        <h4>Hỗ trợ</h4>
        <a href="#">Chính sách đổi trả</a>
        <a href="#">Vận chuyển</a>
        <a href="#">Liên hệ</a>
      </div>
      <div>
        <h4>Kết nối</h4>
        <a href="#" aria-label="Instagram">Instagram</a>
        <a href="#" aria-label="Facebook">Facebook</a>
        <a href="#" aria-label="TikTok">TikTok</a>
      </div>
    </div>
    <div class="copy">
      <span>© 2025 LUMIÈRE. All rights reserved.</span>
      <span>VAT • Privacy • Terms</span>
    </div>
  </footer>

  <script>
    // --- Simple product carousel ---
    const carousel = document.querySelector('[data-carousel]');
    const track = carousel.querySelector('.track');
    const items = Array.from(track.children);
    const prevBtn = carousel.querySelector('[data-prev]');
    const nextBtn = carousel.querySelector('[data-next]');
    let index = 0;

    function clamp(i){ return Math.max(0, Math.min(i, items.length - 1)); }
    function update(){
      const cardW = items[0].getBoundingClientRect().width;
      const gap = 0; // we used border as separator, not gap
      track.style.transform = `translateX(${-index * (cardW + gap)}px)`;
      prevBtn.disabled = index === 0;
      nextBtn.disabled = index >= items.length - Math.floor(carousel.getBoundingClientRect().width / (cardW)) ;
    }
    function next(){ index = clamp(index + 1); update(); }
    function prev(){ index = clamp(index - 1); update(); }

    nextBtn.addEventListener('click', next);
    prevBtn.addEventListener('click', prev);
    window.addEventListener('resize', update, {passive:true});
    window.addEventListener('load', update);

    // --- Newsletter fake subscribe (demo only) ---
    function subscribe(e){
      e.preventDefault();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('subMsg');
      const btn = document.getElementById('subBtn');
      if(!email){ return; }
      btn.disabled = true; msg.textContent = 'Đang xử lý…';
      setTimeout(()=>{
        msg.textContent = 'Đăng ký thành công! Kiểm tra hộp thư của bạn nhé.';
        btn.disabled = false;
        e.target.reset();
      }, 600);
    }
    window.subscribe = subscribe;

    // --- Smooth anchor focus for a11y
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', (ev)=>{
        const id = a.getAttribute('href').slice(1);
        const el = document.getElementById(id);
        if(el){
          ev.preventDefault();
          el.scrollIntoView({behavior:'smooth', block:'start'});
          el.setAttribute('tabindex','-1'); el.focus({preventScroll:true});
        }
      });
    });
  </script>
</body>
</html>