<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Onboarding — Grand Café Wâld</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Dancing+Script:wght@600;700&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --green:      #1a3c1a;
  --green-mid:  #2a5c2a;
  --green-lite: #3d7a3d;
  --gold:       #c9942a;
  --gold-lite:  #e0aa42;
  --gold-bg:    #fdf6e8;
  --white:      #ffffff;
  --off-white:  #f8f8f6;
  --text:       #1a1a1a;
  --text-mid:   #444;
  --text-light: #777;
  --border:     rgba(26,60,26,.13);
  --shadow:     0 4px 24px rgba(26,60,26,.09);
}
*, *::before, *::after { box-sizing:border-box; margin:0; padding:0; }
html { scroll-behavior:smooth; font-size:16px; }
body { font-family:'Outfit',sans-serif; color:var(--text); background:var(--white); overflow-x:hidden; }

/* ═══════════════ NAV ═══════════════ */
nav {
  position:fixed; top:0; left:0; width:100%; z-index:200;
  background:var(--white); border-bottom:1px solid var(--border);
  display:flex; align-items:center; justify-content:space-between;
  padding:0 2.5rem; height:64px;
  box-shadow:0 2px 12px rgba(0,0,0,.06);
}
.nav-logo {
  display:flex; flex-direction:column; align-items:flex-start; gap:0; text-decoration:none;
}
.nav-logo-small { font-family:'Outfit',sans-serif; font-size:.55rem; font-weight:300; letter-spacing:.3em; text-transform:uppercase; color:var(--text-light); line-height:1; }
.nav-logo-main {
  font-family:'Outfit',sans-serif; font-size:1.55rem; font-weight:700; letter-spacing:.04em;
  text-transform:uppercase; color:var(--green); line-height:1;
}
.nav-logo-main span { color:var(--gold); }
.nav-links { display:flex; align-items:center; gap:.2rem; }
.nav-links a {
  font-size:.7rem; font-weight:500; letter-spacing:.12em; text-transform:uppercase;
  color:var(--text-mid); text-decoration:none; padding:.45rem .9rem;
  border-bottom:2px solid transparent; transition:all .2s;
}
.nav-links a:hover, .nav-links a.active { color:var(--green); border-bottom-color:var(--gold); }
.nav-progress {
  font-size:.65rem; font-weight:600; letter-spacing:.1em; text-transform:uppercase;
  color:var(--white); background:var(--gold); padding:.45rem 1.1rem; border-radius:2px;
  margin-left:.8rem; white-space:nowrap;
}

/* ═══════════════ HERO ═══════════════ */
#hero {
  padding-top:64px; height:100vh; min-height:540px;
  background: linear-gradient(rgba(10,25,10,.55), rgba(10,25,10,.45)),
              url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=1600&q=80') center/cover no-repeat;
  display:flex; flex-direction:column; align-items:flex-start; justify-content:center;
  padding-left:clamp(1.5rem,8vw,9rem); padding-right:2rem;
  position:relative;
}
.hero-tag {
  font-size:.65rem; font-weight:500; letter-spacing:.28em; text-transform:uppercase;
  color:var(--gold-lite); margin-bottom:1.4rem;
  opacity:0; animation:slideUp .7s .2s forwards;
}
.hero-script {
  font-family:'Dancing Script',cursive; font-size:clamp(2.6rem,6vw,4.6rem);
  line-height:1.15; color:var(--white); max-width:680px;
  opacity:0; animation:slideUp .8s .35s forwards;
}
.hero-sub {
  margin-top:1.3rem; font-size:1rem; font-weight:300; line-height:1.7;
  color:rgba(255,255,255,.8); max-width:460px;
  opacity:0; animation:slideUp .7s .55s forwards;
}
.hero-cta {
  margin-top:2rem; display:flex; gap:1rem; flex-wrap:wrap;
  opacity:0; animation:slideUp .7s .7s forwards;
}
.btn {
  font-size:.72rem; font-weight:600; letter-spacing:.14em; text-transform:uppercase;
  padding:.82rem 2rem; border:none; cursor:pointer; border-radius:2px; text-decoration:none;
  display:inline-flex; align-items:center; gap:.5rem; transition:all .22s;
}
.btn-gold { background:var(--gold); color:var(--white); }
.btn-gold:hover { background:var(--gold-lite); transform:translateY(-1px); box-shadow:0 6px 20px rgba(201,148,42,.35); }
.btn-outline { background:transparent; color:var(--white); border:1.5px solid rgba(255,255,255,.55); }
.btn-outline:hover { border-color:var(--white); background:rgba(255,255,255,.1); }

/* ═══════════════ SECTIONS ═══════════════ */
.section { padding:5.5rem 2rem; }
.section.bg-off { background:var(--off-white); }
.section.bg-green { background:var(--green); }
.section.bg-gold  { background:var(--gold-bg); }
.container { max-width:1080px; margin:0 auto; }
.section-tag {
  font-size:.62rem; font-weight:600; letter-spacing:.26em; text-transform:uppercase;
  color:var(--gold); margin-bottom:.8rem; display:flex; align-items:center; gap:.7rem;
}
.section-tag::after { content:''; flex:1; max-width:48px; height:1px; background:var(--gold); }
.section-title {
  font-family:'Playfair Display',serif; font-size:clamp(1.9rem,3.5vw,2.7rem);
  font-weight:700; line-height:1.1; color:var(--green); margin-bottom:1rem;
}
.section-title em { font-style:italic; color:var(--gold); }
.section.bg-green .section-title { color:var(--white); }
.section.bg-green .section-tag { color:var(--gold-lite); }
.section.bg-green .section-tag::after { background:var(--gold-lite); }
.section-lead { font-size:1rem; line-height:1.8; color:var(--text-mid); max-width:580px; margin-bottom:2.5rem; }
.section.bg-green .section-lead { color:rgba(255,255,255,.72); }

/* ═══════════════ TOPIC TABS ═══════════════ */
.topic-tabs { display:flex; gap:.5rem; flex-wrap:wrap; margin-bottom:2.5rem; }
.tab-btn {
  font-size:.68rem; font-weight:600; letter-spacing:.1em; text-transform:uppercase;
  padding:.55rem 1.25rem; border-radius:2px; border:1.5px solid var(--border);
  background:var(--white); color:var(--text-mid); cursor:pointer; transition:all .2s;
}
.tab-btn:hover { border-color:var(--gold); color:var(--gold); }
.tab-btn.active { background:var(--green); color:var(--white); border-color:var(--green); }
.tab-panel { display:none; animation:fadeSlide .35s ease; }
.tab-panel.active { display:block; }

/* ═══════════════ CARDS ═══════════════ */
.grid-3 { display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:1.4rem; }
.grid-2 { display:grid; grid-template-columns:repeat(auto-fill,minmax(340px,1fr)); gap:1.4rem; }
.card {
  background:var(--white); border:1px solid var(--border); border-radius:3px;
  padding:1.8rem; box-shadow:var(--shadow); transition:all .22s;
}
.card:hover { transform:translateY(-3px); box-shadow:0 10px 36px rgba(26,60,26,.13); }
.card-icon { font-size:1.8rem; margin-bottom:1rem; }
.card-title { font-family:'Playfair Display',serif; font-size:1.15rem; font-weight:600; color:var(--green); margin-bottom:.5rem; }
.card-body { font-size:.88rem; line-height:1.8; color:var(--text-mid); }

/* ═══════════════ WINE CARDS ═══════════════ */
.wine-card {
  background:var(--white); border:1px solid var(--border); border-radius:3px;
  padding:1.5rem 1.7rem; display:flex; gap:1.2rem; align-items:flex-start;
  transition:box-shadow .2s;
}
.wine-card:hover { box-shadow:0 6px 24px rgba(26,60,26,.1); }
.wine-dot { width:10px; height:10px; min-width:10px; border-radius:50%; margin-top:.35rem; }
.wine-dot.white { background:#e8d87a; border:1px solid #c9b830; }
.wine-dot.red   { background:#8b1a1a; }
.wine-dot.rose  { background:#e07b8a; }
.wine-name { font-weight:600; font-size:.95rem; color:var(--green); margin-bottom:.2rem; }
.wine-region { font-size:.75rem; font-weight:500; letter-spacing:.08em; text-transform:uppercase; color:var(--gold); margin-bottom:.35rem; }
.wine-desc { font-size:.82rem; line-height:1.65; color:var(--text-mid); }
.wine-price { font-size:.8rem; font-weight:600; color:var(--green-lite); margin-top:.4rem; }

/* ═══════════════ BEER TABLE ═══════════════ */
.beer-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(220px,1fr)); gap:1rem; margin-top:1rem; }
.beer-card {
  background:var(--white); border:1px solid var(--border); border-radius:3px;
  padding:1.2rem; text-align:center; transition:all .2s;
}
.beer-card:hover { border-color:var(--gold); }
.beer-emoji { font-size:1.8rem; margin-bottom:.4rem; }
.beer-name { font-weight:600; font-size:.92rem; color:var(--green); }
.beer-sub { font-size:.76rem; color:var(--text-light); margin-top:.2rem; line-height:1.45; }
.beer-price { font-size:.78rem; font-weight:600; color:var(--gold); margin-top:.35rem; }

/* ═══════════════ DISH BLOCK ═══════════════ */
.dish-block {
  background:var(--white); border:1px solid var(--border); border-radius:3px;
  padding:2rem; box-shadow:var(--shadow); margin-bottom:1.2rem;
}
.dish-header { display:flex; align-items:flex-start; justify-content:space-between; gap:1rem; margin-bottom:1rem; }
.dish-name { font-family:'Playfair Display',serif; font-size:1.3rem; font-weight:700; color:var(--green); }
.dish-price-tag {
  background:var(--gold-bg); color:var(--gold); font-size:.78rem; font-weight:700;
  padding:.3rem .7rem; border-radius:2px; white-space:nowrap; border:1px solid rgba(201,148,42,.25);
}
.dish-ingredients { font-size:.85rem; line-height:1.75; color:var(--text-mid); margin-bottom:.9rem; }
.dish-tips { list-style:none; }
.dish-tips li {
  font-size:.82rem; padding:.4rem 0; border-bottom:1px dotted var(--border);
  display:flex; gap:.6rem; color:var(--text-mid); align-items:flex-start;
}
.dish-tips li:last-child { border:none; }
.dish-tips li::before { content:'→'; color:var(--gold); font-weight:700; flex-shrink:0; }

/* ═══════════════ TIMELINE ═══════════════ */
.timeline { position:relative; padding-left:2.2rem; }
.timeline::before { content:''; position:absolute; left:.6rem; top:0; bottom:0; width:2px; background:linear-gradient(to bottom,var(--gold),rgba(201,148,42,.1)); }
.tl-item { position:relative; margin-bottom:2.4rem; }
.tl-dot { position:absolute; left:-2.2rem; top:.3rem; width:14px; height:14px; border-radius:50%; background:var(--white); border:3px solid var(--gold); }
.tl-year { font-size:.62rem; font-weight:700; letter-spacing:.2em; text-transform:uppercase; color:var(--gold); margin-bottom:.25rem; }
.tl-title { font-family:'Playfair Display',serif; font-size:1.15rem; font-weight:600; color:var(--green); margin-bottom:.3rem; }
.tl-text { font-size:.88rem; line-height:1.75; color:var(--text-mid); }

/* ═══════════════ PROTOCOL LIST ═══════════════ */
.protocol-list { list-style:none; }
.protocol-list li {
  display:flex; gap:1rem; padding:1rem 0;
  border-bottom:1px solid var(--border); font-size:.9rem; line-height:1.7; color:var(--text-mid);
  align-items:flex-start;
}
.protocol-list li:last-child { border:none; }
.proto-num {
  width:28px; height:28px; min-width:28px; border-radius:50%;
  background:var(--green); color:var(--white); font-size:.7rem; font-weight:700;
  display:flex; align-items:center; justify-content:center; margin-top:.1rem;
}
.proto-title { font-weight:600; color:var(--green); display:block; margin-bottom:.1rem; }

/* ═══════════════ HIGHLIGHT BOX ═══════════════ */
.highlight-box {
  background:var(--green); color:var(--white); padding:2rem 2.5rem; border-radius:3px; margin:1.5rem 0;
  border-left:4px solid var(--gold);
}
.highlight-box strong { color:var(--gold-lite); }
.highlight-box p { font-size:.9rem; line-height:1.8; color:rgba(255,255,255,.82); }
.highlight-title { font-family:'Playfair Display',serif; font-size:1.15rem; font-weight:600; color:var(--gold-lite); margin-bottom:.5rem; }

.info-box {
  background:var(--gold-bg); border:1px solid rgba(201,148,42,.3); border-left:4px solid var(--gold);
  padding:1.2rem 1.5rem; border-radius:0 3px 3px 0; margin:1rem 0;
}
.info-box p { font-size:.87rem; line-height:1.75; color:var(--text-mid); }

/* ═══════════════ QUIZ ═══════════════ */
#quiz-section { padding:5.5rem 2rem; background:var(--off-white); }
.quiz-progress-bar-wrap { background:rgba(26,60,26,.1); border-radius:10px; height:6px; margin-bottom:2rem; }
.quiz-progress-bar { height:100%; border-radius:10px; background:linear-gradient(to right,var(--green),var(--gold)); transition:width .4s; }
.question-block { display:none; background:var(--white); border:1px solid var(--border); border-radius:3px; padding:2rem 2.2rem; box-shadow:var(--shadow); animation:fadeSlide .3s ease; }
.question-block.active { display:block; }
.q-meta { font-size:.62rem; font-weight:600; letter-spacing:.2em; text-transform:uppercase; color:var(--gold); margin-bottom:.8rem; }
.q-text { font-family:'Playfair Display',serif; font-size:1.15rem; font-weight:600; color:var(--green); margin-bottom:1.4rem; line-height:1.4; }
.q-options { list-style:none; display:flex; flex-direction:column; gap:.6rem; }
.q-opt {
  padding:.9rem 1.2rem; border:1.5px solid var(--border); border-radius:3px;
  cursor:pointer; font-size:.9rem; transition:all .2s; display:flex; align-items:center; gap:.8rem;
}
.q-opt:hover { border-color:var(--gold); background:var(--gold-bg); }
.q-opt.selected { border-color:var(--green); background:rgba(26,60,26,.04); color:var(--green); font-weight:500; }
.q-opt.correct { border-color:#2a8a2a; background:#f0faf0; color:#1a5c1a; }
.q-opt.wrong   { border-color:#c0392b; background:#fff0f0; color:#a0231a; }
.q-opt-letter {
  width:24px; height:24px; min-width:24px; border-radius:50%; border:1.5px solid currentColor;
  display:flex; align-items:center; justify-content:center; font-size:.7rem; font-weight:700;
}
.q-feedback { margin-top:1rem; padding:.9rem 1.2rem; border-radius:3px; font-size:.87rem; line-height:1.7; display:none; }
.q-feedback.show { display:block; }
.q-feedback.correct { background:#f0faf0; border:1px solid #2a8a2a; color:#1a5c1a; }
.q-feedback.wrong   { background:#fff0f0; border:1px solid #c0392b; color:#a0231a; }
.quiz-nav { display:flex; justify-content:space-between; align-items:center; margin-top:1.5rem; }
.quiz-nav button {
  font-size:.7rem; font-weight:600; letter-spacing:.12em; text-transform:uppercase;
  padding:.7rem 1.5rem; border-radius:2px; border:none; cursor:pointer; transition:all .2s;
}
#btn-prev { background:var(--off-white); color:var(--text-mid); }
#btn-prev:hover { background:var(--border); }
#btn-next { background:var(--green); color:var(--white); }
#btn-next:hover { background:var(--green-lite); }
#btn-next:disabled { background:rgba(26,60,26,.25); cursor:not-allowed; }

/* RESULT */
#quiz-result { display:none; text-align:center; padding:3rem 2rem; background:var(--white); border:1px solid var(--border); border-radius:3px; box-shadow:var(--shadow); }
.result-score { font-family:'Dancing Script',cursive; font-size:5rem; line-height:1; margin-bottom:.5rem; }
.result-score.pass { color:var(--green); }
.result-score.fail { color:#c0392b; }
.result-label { font-size:.75rem; font-weight:600; letter-spacing:.2em; text-transform:uppercase; color:var(--text-light); margin-bottom:1.2rem; }
.result-msg { font-family:'Playfair Display',serif; font-size:1.4rem; color:var(--green); margin-bottom:1rem; }
.result-sub { font-size:.9rem; color:var(--text-mid); line-height:1.7; max-width:420px; margin:0 auto 1.8rem; }
.result-bar-wrap { max-width:360px; margin:0 auto 1.5rem; }
.result-breakdown { display:flex; gap:.8rem; justify-content:center; flex-wrap:wrap; margin-bottom:1.5rem; }
.res-chip { padding:.35rem .85rem; border-radius:20px; font-size:.72rem; font-weight:600; }
.res-chip.good { background:#e8f5e8; color:#1a5c1a; }
.res-chip.bad  { background:#fde8e8; color:#8b1a1a; }

/* ═══════════════ FOOTER ═══════════════ */
footer { background:var(--green); color:rgba(255,255,255,.55); text-align:center; padding:2.5rem 1rem; font-size:.8rem; }
.footer-logo { font-family:'Outfit',sans-serif; font-size:1.6rem; font-weight:700; letter-spacing:.06em; text-transform:uppercase; color:var(--white); margin-bottom:.4rem; }
.footer-logo span { color:var(--gold); }

/* ═══════════════ UTIL ═══════════════ */
.divider { border:none; border-top:1px solid var(--border); margin:2rem 0; }
.tag { display:inline-block; font-size:.6rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; padding:.2rem .6rem; border-radius:2px; margin-left:.4rem; vertical-align:middle; }
.tag-green { background:var(--green); color:var(--white); }
.tag-gold  { background:var(--gold);  color:var(--white); }
.tag-red   { background:#8b1a1a; color:var(--white); }

@keyframes slideUp  { from{opacity:0;transform:translateY(18px)} to{opacity:1;transform:none} }
@keyframes fadeSlide{ from{opacity:0;transform:translateY(6px)}  to{opacity:1;transform:none} }

@media(max-width:768px) {
  nav { padding:0 1rem; }
  .nav-links { display:none; }
  .section { padding:4rem 1.2rem; }
  #hero { padding-left:1.5rem; }
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#hero">
    <span class="nav-logo-small">Grand Café</span>
    <span class="nav-logo-main">W<span>A</span>LD</span>
  </a>
  <div class="nav-links">
    <a href="#wijn">Wijn</a>
    <a href="#bier">Bier</a>
    <a href="#gerechten">Gerechten</a>
    <a href="#geschiedenis">Geschiedenis</a>
    <a href="#protocol">Protocol</a>
    <a href="#pauzes">Pauzes</a>
    <a href="#quiz-section">Kennistoets</a>
  </div>
  <span class="nav-progress" id="nav-score">Toets: nog te doen</span>
</nav>

<!-- HERO -->
<section id="hero">
  <p class="hero-tag">Welkom bij het team — Jouw onboarding</p>
  <h1 class="hero-script">Jouw eerste stap<br>naar de perfecte dienst</h1>
  <p class="hero-sub">Alles wat je moet weten vóór je eerste werkdag bij Grand Café Wâld — van wijnen en bieren tot serviceprotocol en onze geschiedenis.</p>
  <div class="hero-cta">
    <a href="#wijn" class="btn btn-gold">Begin de onboarding</a>
    <a href="#quiz-section" class="btn btn-outline">Direct naar kennistoets</a>
  </div>
</section>

<!-- ───────────── WIJN ───────────── -->
<section id="wijn" class="section">
  <div class="container">
    <p class="section-tag">01 — Productkennis</p>
    <h2 class="section-title">Wijn — <em>wit & rood</em></h2>
    <p class="section-lead">Ken onze wijnen, waar ze vandaan komen en wat ze smaken. Gasten vragen je om advies — wees er klaar voor.</p>

    <div class="topic-tabs">
      <button class="tab-btn active" onclick="switchTab('wijn','wit',this)">🍾 Witte Wijnen</button>
      <button class="tab-btn" onclick="switchTab('wijn','rood',this)">🍷 Rode Wijnen</button>
      <button class="tab-btn" onclick="switchTab('wijn','rose',this)">🌸 Rosé</button>
      <button class="tab-btn" onclick="switchTab('wijn','tips',this)">💡 Advies tips</button>
    </div>

    <!-- WITTE WIJNEN -->
    <div id="wijn-wit" class="tab-panel active">
      <div style="display:flex;flex-direction:column;gap:.9rem;">
        <div class="wine-card"><div class="wine-dot white"></div><div><div class="wine-name">Sauvignon Blanc <span class="tag tag-gold">Populair</span></div><div class="wine-region">Loire, Frankrijk</div><div class="wine-desc">Fris en kruidig met aroma's van citrus, grapefruit en een vleugje gras. Droog, levendig zuur. Perfect bij vis, salades en lichte voorgerechten.</div><div class="wine-price">Glas: ~€5,50 · Fles: ~€22</div></div></div>
        <div class="wine-card"><div class="wine-dot white"></div><div><div class="wine-name">Chardonnay</div><div class="wine-region">Bourgogne, Frankrijk</div><div class="wine-desc">Vol en romig met noten van appel, peer en zachte vanille door eikhouding. Rijper en voller dan de Sauvignon. Mooi bij kip, zalm en romige sauzen.</div><div class="wine-price">Glas: ~€6 · Fles: ~€24</div></div></div>
        <div class="wine-card"><div class="wine-dot white"></div><div><div class="wine-name">Pinot Grigio</div><div class="wine-region">Alto Adige, Italië</div><div class="wine-desc">Licht, droog en elegant. Delicate aroma's van witte bloemen, limoen en een minerale afdronk. Ideaal als aperitief of bij vis en zeevruchten.</div><div class="wine-price">Glas: ~€5,50 · Fles: ~€21</div></div></div>
        <div class="wine-card"><div class="wine-dot white"></div><div><div class="wine-name">Riesling</div><div class="wine-region">Moezel, Duitsland</div><div class="wine-desc">Aromatisch met veel perzik, abrikoos en een kenmerkend mineraal karakter. Licht zoetig, met fris zuur. Uitstekend bij Aziatische gerechten en kaas.</div><div class="wine-price">Glas: ~€5,75 · Fles: ~€22</div></div></div>
      </div>
    </div>

    <!-- RODE WIJNEN -->
    <div id="wijn-rood" class="tab-panel">
      <div style="display:flex;flex-direction:column;gap:.9rem;">
        <div class="wine-card"><div class="wine-dot red"></div><div><div class="wine-name">Merlot <span class="tag tag-gold">Populair</span></div><div class="wine-region">Saint-Émilion, Bordeaux</div><div class="wine-desc">Zacht en toegankelijk met rijpe kersen, pruim en een vleugje chocolade. Ronde tannines, aangenaam droog. Perfect bij vlees, pasta en kaas.</div><div class="wine-price">Glas: ~€5,50 · Fles: ~€22</div></div></div>
        <div class="wine-card"><div class="wine-dot red"></div><div><div class="wine-name">Cabernet Sauvignon</div><div class="wine-region">Maipo Valley, Chili</div><div class="wine-desc">Krachtig en vol met zwarte bes, cederhout en kruiden. Stevige tannines met een lange afdronk. Ideaal bij rood vlees, eendenborst en wild.</div><div class="wine-price">Glas: ~€6 · Fles: ~€24</div></div></div>
        <div class="wine-card"><div class="wine-dot red"></div><div><div class="wine-name">Pinot Noir</div><div class="wine-region">Bourgogne, Frankrijk</div><div class="wine-desc">Elegant en subtiel met aroma's van aardbei, kers en aarde. Licht in kleur, zachte tannines. Mooi bij zalm, eend en risotto.</div><div class="wine-price">Glas: ~€6,50 · Fles: ~€26</div></div></div>
        <div class="wine-card"><div class="wine-dot red"></div><div><div class="wine-name">Rioja Crianza</div><div class="wine-region">Rioja, Spanje</div><div class="wine-desc">Warm en fruitig met kersen, vanille en een zachte eikhouttoets door minimaal 12 maanden vatlagering. Heerlijk bij tapas, vlees en pittige gerechten.</div><div class="wine-price">Glas: ~€6 · Fles: ~€24</div></div></div>
      </div>
    </div>

    <!-- ROSÉ -->
    <div id="wijn-rose" class="tab-panel">
      <div style="display:flex;flex-direction:column;gap:.9rem;">
        <div class="wine-card"><div class="wine-dot rose"></div><div><div class="wine-name">Provence Rosé <span class="tag tag-gold">Zomerhit</span></div><div class="wine-region">Provence, Frankrijk</div><div class="wine-desc">De klassieker. Lichtroze, droog en verfijnd met aroma's van aardbei, framboos en een frisse, droge afdronk. Populair op het terras in de zomer.</div><div class="wine-price">Glas: ~€5,75 · Fles: ~€23</div></div></div>
        <div class="wine-card"><div class="wine-dot rose"></div><div><div class="wine-name">Whispering Angel</div><div class="wine-region">Côtes de Provence</div><div class="wine-desc">Prestige rosé. Elegant en zijdezacht met bloemen, perzik en een lange, droge afdronk. Ideaal voor gasten die iets bijzonders zoeken.</div><div class="wine-price">Fles: ~€38</div></div></div>
      </div>
    </div>

    <!-- TIPS -->
    <div id="wijn-tips" class="tab-panel">
      <div class="grid-2">
        <div class="card"><div class="card-icon">🍽️</div><div class="card-title">Spijs & wijn combinaties</div><div class="card-body"><strong>Wit:</strong> vis, gevogelte, salades, lichte kazen<br><strong>Rood:</strong> rood vlees, wild, pasta, belegen kaas<br><strong>Rosé:</strong> alles! Zeker zomer & terras<br><strong>Vuistregel:</strong> lichte gerechten = lichte wijn</div></div>
        <div class="card"><div class="card-icon">🌡️</div><div class="card-title">Serveertemperatuur</div><div class="card-body"><strong>Wit & Rosé:</strong> 8–12°C (gekoeld)<br><strong>Rood licht:</strong> 14–16°C (koele kamer)<br><strong>Rood vol:</strong> 17–19°C (kamertemperatuur)<br>Nooit rode wijn koud serveren!</div></div>
        <div class="card"><div class="card-icon">💬</div><div class="card-title">Hoe adviseer je?</div><div class="card-body">Vraag altijd: <em>"Wat voor smaak heeft u voorkeur — fris en licht, of vol en rijp?"</em> Bied vervolgens concreet 2 opties aan. Forceer nooit, adviseer vriendelijk.</div></div>
        <div class="card"><div class="card-icon">🔼</div><div class="card-title">Upsell naar fles</div><div class="card-body">Als twee gasten allebei wijn bestellen: <em>"Een fles is voordeliger dan twee glazen — mag ik u een fles aanbevelen?"</em> Dit werkt bij groepen van 2+.</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ───────────── BIER ───────────── -->
<section id="bier" class="section bg-off">
  <div class="container">
    <p class="section-tag">02 — Productkennis</p>
    <h2 class="section-title">Bier & <em>Dranken</em></h2>
    <p class="section-lead">Van tapbieren tot flesjes — ken ons drankaanbod en serveer altijd met kennis van zaken.</p>

    <div class="beer-grid">
      <div class="beer-card"><div class="beer-emoji">🍺</div><div class="beer-name">Heineken</div><div class="beer-sub">Lager — 5% alc.<br>Fris, mild, licht bitter<br>Ons standaard tapbier</div><div class="beer-price">€3,50 (33cl)</div></div>
      <div class="beer-card"><div class="beer-emoji">🍺</div><div class="beer-name">Amstel</div><div class="beer-sub">Lager — 5% alc.<br>Toegankelijk, lichte mout<br>Tap variant</div><div class="beer-price">€3,25 (33cl)</div></div>
      <div class="beer-card"><div class="beer-emoji">🍺</div><div class="beer-name">Grolsch</div><div class="beer-sub">Premium lager — 5% alc.<br>Iets voller, hopbitter<br>Populaire keuze</div><div class="beer-price">€3,50 (33cl)</div></div>
      <div class="beer-card"><div class="beer-emoji">🍺</div><div class="beer-name">Hertog Jan</div><div class="beer-sub">Amber — 5,1% alc.<br>Voller, licht karamel<br>Fles</div><div class="beer-price">€3,75 (33cl)</div></div>
      <div class="beer-card"><div class="beer-emoji">🍺</div><div class="beer-name">La Trappe</div><div class="beer-sub">Trappist — 6,5% alc.<br>Rijk, fruitig, vol<br>Specialiteitsbier</div><div class="beer-price">€4,50 (33cl)</div></div>
      <div class="beer-card"><div class="beer-emoji">🥤</div><div class="beer-name">0.0% Bier</div><div class="beer-sub">Alcoholvrij<br>Heineken 0.0<br>Altijd aanbieden!</div><div class="beer-price">€3,00 (33cl)</div></div>
    </div>

    <div class="info-box" style="margin-top:1.8rem;">
      <p>⚖️ <strong>Leeftijdscontrole:</strong> Controleer altijd legitimatie bij gasten die jonger dan 25 lijken. Je bent wettelijk verplicht. Twijfel je? Vraag je leidinggevende. Verkoop aan minderjarigen wordt niet getolereerd.</p>
    </div>
    <div class="info-box">
      <p>🔄 <strong>Upsell tip:</strong> Bij bestellingen van meerdere bieren op het terras: <em>"Zal ik een bierfles-emmer klaarzetten? Dan staat het lekker koud voor de hele tafel."</em></p>
    </div>
  </div>
</section>

<!-- ───────────── GERECHTEN ───────────── -->
<section id="gerechten" class="section">
  <div class="container">
    <p class="section-tag">03 — Standaard Gerechten</p>
    <h2 class="section-title">Basis<em>gerechten</em></h2>
    <p class="section-lead">Deze gerechten staan standaard op de kaart. Ken ze door en door — gasten vragen om uitleg, aanbevelingen en aanpassingen.</p>

    <!-- CARPACCIO -->
    <div class="dish-block">
      <div class="dish-header">
        <div>
          <div class="dish-name">Carpaccio <span class="tag tag-green">Voorgerecht</span></div>
          <div style="font-size:.8rem;color:var(--text-light);margin-top:.2rem;font-style:italic;">Lunch: €14,75 · Diner: €14,75</div>
        </div>
        <div class="dish-price-tag">Bestseller</div>
      </div>
      <div class="dish-ingredients">
        <strong>Ingrediënten:</strong> dun gesneden rauw rundvlees · parmezaan · pittenmix · pesto · rucola · oventomaat · truffelmayonaise
      </div>
      <div style="font-size:.82rem;color:var(--text-mid);margin-bottom:.8rem;"><strong>Bereiding:</strong> Rauw rundvlees, ultradun gesneden, geserveerd op kamertemperatuur. Italiaans klassiek gerecht.</div>
      <ul class="dish-tips">
        <li>Vraag altijd: <em>"Heeft u eerder carpaccio gegeten?"</em> — uitleg bij nieuwe gasten gewaardeerd</li>
        <li>Allergiewaarschuwing: bevat tarwe (pesto), noten (pittenmix) en zuivel (parmezaan)</li>
        <li>Glutenvrije optie mogelijk — overleg met keuken</li>
        <li>Populaire combinatie: carpaccio + een glas Pinot Grigio of Sauvignon Blanc</li>
      </ul>
    </div>

    <!-- STEAK VAN DE WEEK -->
    <div class="dish-block">
      <div class="dish-header">
        <div>
          <div class="dish-name">Steak van de Week <span class="tag tag-gold">Wisselend</span></div>
          <div style="font-size:.8rem;color:var(--text-light);margin-top:.2rem;font-style:italic;">Dinerkaart · Prijs wisselend ±€29,50</div>
        </div>
        <div class="dish-price-tag">Vraag keuken!</div>
      </div>
      <div class="dish-ingredients">
        <strong>Wisselend:</strong> het snit, de garnituren en sausjes variëren per week. Elke dienst informeer je bij de keuken welke steak er is en hoe deze bereid wordt.
      </div>
      <div style="font-size:.82rem;color:var(--text-mid);margin-bottom:.8rem;"><strong>Geserveerd met:</strong> friet · compote van het seizoen · frisse salade</div>
      <ul class="dish-tips">
        <li><strong>Altijd vragen:</strong> <em>"Hoe mag ik de steak voor u bereiden?"</em> — rare / medium-rare / medium / well done</li>
        <li>Vraag de keuken vóór elke dienst: welke steak, snit, herkomst en garnituur</li>
        <li>Perfect combineren met een volle rode wijn: Cabernet Sauvignon of Rioja</li>
        <li>Klanten die naar "vlees" vragen worden altijd naar de steak geleid</li>
        <li>Allergenen: controleer bij keuken — steak zelf is allergeenvrij, garnituren kunnen variëren</li>
      </ul>
    </div>

    <!-- VANGST VAN DE DAG -->
    <div class="dish-block">
      <div class="dish-header">
        <div>
          <div class="dish-name">Vangst van de Dag <span class="tag tag-gold">Wisselend</span></div>
          <div style="font-size:.8rem;color:var(--text-light);margin-top:.2rem;font-style:italic;">Dinerkaart · Prijs wisselend ±€29,50</div>
        </div>
        <div class="dish-price-tag">Vraag keuken!</div>
      </div>
      <div class="dish-ingredients">
        <strong>Wisselend:</strong> de vissoort varieert dagelijks op basis van beschikbaarheid. Vers, lokaal en seizoensgebonden — dit is onze duurzaamheidskeuze.
      </div>
      <div style="font-size:.82rem;color:var(--text-mid);margin-bottom:.8rem;"><strong>Geserveerd met:</strong> bijpassende garnituren die de keuken kiest passend bij het vissoort</div>
      <ul class="dish-tips">
        <li><strong>Altijd vragen:</strong> welke vis is het vandaag en hoe wordt hij bereid?</li>
        <li>Vertel gasten trots: <em>"Dit is vers en lokaal — onze duurzame keuze van de dag"</em></li>
        <li>Perfect combineren met een witte wijn: Sauvignon Blanc, Pinot Grigio of Chablis</li>
        <li>Allergie: vis is een groot allergeen — altijd expliciet noemen bij tafel</li>
        <li>Vraag bij gasten met visallergie direct de keuken om alternatieven</li>
      </ul>
    </div>

    <div class="highlight-box">
      <div class="highlight-title">💡 Vóór elke dienst</div>
      <p>Loop altijd even langs de keuken vóór opening: <strong>Welke steak is het? Welke vangst? Wat zijn de dagsuggesties?</strong> Een goed geïnformeerde bediening verkoopt meer en geeft gasten meer vertrouwen.</p>
    </div>
  </div>
</section>

<!-- ───────────── GESCHIEDENIS ───────────── -->
<section id="geschiedenis" class="section bg-green">
  <div class="container">
    <p class="section-tag">04 — Ons Verhaal</p>
    <h2 class="section-title">De <em>geschiedenis</em> van Wâld</h2>
    <p class="section-lead">Weten waar je werkt geeft je een voorsprong. Gasten komen hier soms vanwege persoonlijke herinneringen — verras ze met je kennis.</p>

    <div class="timeline">
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1809</div>
        <div class="tl-title" style="color:#e8f5e8;">Huize Sytzama gebouwd</div>
        <div class="tl-text" style="color:rgba(255,255,255,.72);">Het monumentale pand aan Voorstraat 46 werd gebouwd als stadhuis van Kollum. De naam "Huize Sytzama" verwijst naar de adellijke familie die het pand financierde. Officiële bijeenkomsten, huwelijksvoltrekkingen en dorpszaken speelden zich hier af.</div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">Decennia later</div>
        <div class="tl-title" style="color:#e8f5e8;">Monument & trouwlocatie</div>
        <div class="tl-text" style="color:rgba(255,255,255,.72);">Het pand krijgt officiële monumentenstatus. De trouwzaal werd de meest gebruikte ruimte — tientallen koppels trouwden hier. Vandaag keren sommigen nog altijd terug naar het café uit nostalgische verbondenheid.</div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">Post-Plaza jaren</div>
        <div class="tl-title" style="color:#e8f5e8;">Wierd Visser & Willem Thies</div>
        <div class="tl-text" style="color:rgba(255,255,255,.72);">De twee oprichters ontmoeten elkaar bij Post-Plaza in Leeuwarden. Beiden ontdekken een gedeelde passie voor gastvrijheid en beginnen samen te dromen over een eigen zaak.</div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">2020–2021</div>
        <div class="tl-title" style="color:#e8f5e8;">Renovatie tijdens COVID-19</div>
        <div class="tl-text" style="color:rgba(255,255,255,.72);">Het voormalige stadhuis komt vrij. Wierd en Willem pakken de kans — ondanks de pandemie. De voormalige trouwzaal wordt omgebouwd tot de karakteristieke barruimte. Originele vloer, bakstenen muren en plafondornamenten blijven bewaard.</div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">21 mei 2022</div>
        <div class="tl-title" style="color:#e8f5e8;">Opening Grand Café Wâld</div>
        <div class="tl-text" style="color:rgba(255,255,255,.72);">Wâld opent officieel de deuren. "Wâld" betekent "woud" in het Fries — een verwijzing naar de groene omgeving van Kollum. Vandaag de dag is Wâld uitgegroeid tot dé ontmoetingsplek van het dorp.</div>
      </div>
    </div>

    <div style="background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.15);border-left:4px solid var(--gold);padding:1.5rem 1.8rem;border-radius:0 3px 3px 0;margin-top:2rem;">
      <div class="highlight-title">Weet je dit?</div>
      <p style="font-size:.9rem;line-height:1.8;color:rgba(255,255,255,.75);">Het pand heeft monumentenstatus — structurele aanpassingen zijn niet toegestaan. Daardoor is het gebouw niet volledig rolstoeltoegankelijk. Gasten vragen hier soms naar — leg dit vriendelijk uit en wijs ze op onze gelijkvloerse ruimte.</p>
    </div>
  </div>
</section>

<!-- ───────────── PROTOCOL ───────────── -->
<section id="protocol" class="section">
  <div class="container">
    <p class="section-tag">05 — Serviceprotocol</p>
    <h2 class="section-title">Protocol & <em>servicestijl</em></h2>
    <p class="section-lead">Consistente service begint bij heldere afspraken. Dit zijn onze standaarden — elke dienst, elke medewerker.</p>

    <div class="topic-tabs">
      <button class="tab-btn active" onclick="switchTab('prot','opening',this)">🌅 Opening</button>
      <button class="tab-btn" onclick="switchTab('prot','service',this)">🍽️ Tijdens service</button>
      <button class="tab-btn" onclick="switchTab('prot','sluiting',this)">🌙 Sluiting</button>
      <button class="tab-btn" onclick="switchTab('prot','klachten',this)">💬 Klachten</button>
    </div>

    <div id="prot-opening" class="tab-panel active">
      <ol class="protocol-list">
        <li><div class="proto-num">1</div><div><span class="proto-title">Aankomst 10 min. vóór dienst</span>Kom omgekleed, fris en op tijd. Controleer het rooster en de reserveringenlijst van de dag.</div></li>
        <li><div class="proto-num">2</div><div><span class="proto-title">Briefing leidinggevende</span>Luister naar de dagbriefing: steak van de week, vangst van de dag, bijzondere reserveringen, eventuele aanpassingen.</div></li>
        <li><div class="proto-num">3</div><div><span class="proto-title">Mise en place controleren</span>Controleer tafels: bestek, glazen, menukaarten, zout & peper, servetjes. Alles schoon en compleet.</div></li>
        <li><div class="proto-num">4</div><div><span class="proto-title">Sideboard aanvullen</span>Extra bestek, glazen, servetjes, sauzen — zorg dat het sideboard volledig gevuld is vóór opening.</div></li>
        <li><div class="proto-num">5</div><div><span class="proto-title">Tafelnummers kennen</span>Ken de tafelnummers en de indeling van de zaal én het terras. Vraag een rondleiding bij je eerste dienst.</div></li>
      </ol>
    </div>

    <div id="prot-service" class="tab-panel">
      <ol class="protocol-list">
        <li><div class="proto-num">1</div><div><span class="proto-title">Begroeting bij binnenkomst</span>Oogcontact, glimlach: <em>"Goedemiddag, welkom bij Wâld! Heeft u gereserveerd?"</em> Begeleid gasten persoonlijk naar hun tafel.</div></li>
        <li><div class="proto-num">2</div><div><span class="proto-title">Drankbestelling binnen 3 min.</span>Bied direct een drankje aan. Noem altijd de dagspecials en vraag naar allergieën bij de eerste bestelling.</div></li>
        <li><div class="proto-num">3</div><div><span class="proto-title">Bestelling altijd opschrijven</span>Schrijf nooit op goed geluk op — ook al denk je het te onthouden. Herhaal de bestelling ter bevestiging.</div></li>
        <li><div class="proto-num">4</div><div><span class="proto-title">Zaal actief scannen</span>Loop regelmatig de zaal rond. Lege glazen, klaar voor de rekening, iemand die helpt nodig heeft — reageer proactief. Wacht niet tot ze je roepen.</div></li>
        <li><div class="proto-num">5</div><div><span class="proto-title">Gerechten uitlopen</span>Breng gerechten snel vanuit de keuken. Noem altijd het gerecht bij het neerzetten. Bij groepen: <em>"Wie had de ...?"</em></div></li>
        <li><div class="proto-num">6</div><div><span class="proto-title">Afscheid nemen</span><em>"Heeft u het naar uw zin gehad? Fijn! Tot ziens en bedankt!"</em> Sluit elke tafel positief af — dit bepaalt de terugkomst.</div></li>
      </ol>
    </div>

    <div id="prot-sluiting" class="tab-panel">
      <ol class="protocol-list">
        <li><div class="proto-num">1</div><div><span class="proto-title">Tafels afruimen & schoonmaken</span>Volledig leeg, afgeveegd, recht gezet. Geen kruimels, geen vlekken op tafels of stoelen.</div></li>
        <li><div class="proto-num">2</div><div><span class="proto-title">Sideboard leegmaken & aanvullen</span>Laat het sideboard schoon en aangevuld achter voor de volgende dienst.</div></li>
        <li><div class="proto-num">3</div><div><span class="proto-title">Kassa afsluiten</span>Volg de kassaprocedure zoals uitgelegd door je leidinggevende. Sluit nooit af zonder toestemming.</div></li>
        <li><div class="proto-num">4</div><div><span class="proto-title">Terras naar binnen</span>Parasolls in, terrasstoelen gestapeld, geen items buiten laten staan.</div></li>
        <li><div class="proto-num">5</div><div><span class="proto-title">Eindcontrole</span>Lichten, muziek, ramen — leidinggevende doet de officiële eindcheck. Vraag altijd of je klaar bent om te vertrekken.</div></li>
      </ol>
    </div>

    <div id="prot-klachten" class="tab-panel">
      <div class="grid-2">
        <div class="card"><div class="card-icon">👂</div><div class="card-title">Stap 1 — Luisteren</div><div class="card-body">Laat de gast uitspreken zonder te onderbreken. Toon oprechte aandacht. Knik, maak oogcontact. Ga nooit in discussie.</div></div>
        <div class="card"><div class="card-icon">🙏</div><div class="card-title">Stap 2 — Excuses</div><div class="card-body">Bied altijd excuses aan, ongeacht wie schuld heeft: <em>"Het spijt me dat u dit heeft ervaren."</em> Geen verklaring, gewoon excuses.</div></div>
        <div class="card"><div class="card-icon">⚡</div><div class="card-title">Stap 3 — Oplossing</div><div class="card-body">Bied direct een oplossing aan: gerecht opnieuw maken, iets anders aanbieden, korting. Overleg met leidinggevende bij twijfel.</div></div>
        <div class="card"><div class="card-icon">📢</div><div class="card-title">Stap 4 — Escaleren</div><div class="card-body">Kan jij het niet oplossen? Haal altijd direct de leidinggevende erbij. Laat de gast nooit lang wachten zonder actie.</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ───────────── PAUZES & ETEN ───────────── -->
<section id="pauzes" class="section bg-gold">
  <div class="container">
    <p class="section-tag">06 — Praktische info</p>
    <h2 class="section-title">Pauzes, <em>eten & praktisch</em></h2>
    <p class="section-lead">Alles wat je als nieuwe medewerker moet weten voor een soepele start.</p>

    <div class="grid-3">
      <div class="card">
        <div class="card-icon">⏸️</div>
        <div class="card-title">Pauzes</div>
        <div class="card-body">
          Pauzetijden worden ingepland door de leidinggevende op basis van drukte. <strong>Ga nooit zelf op pauze</strong> zonder overleg. Bij een lange dienst (6+ uur) heb je recht op minimaal 30 minuten pauze.
        </div>
      </div>
      <div class="card">
        <div class="card-icon">🍽️</div>
        <div class="card-title">Personeelseten</div>
        <div class="card-body">
          Na je dienst mag je gebruikmaken van het personeelsmaal. Vraag altijd aan de leidinggevende wat er beschikbaar is. Eet nooit zonder toestemming van de kaart of uit de keuken.
        </div>
      </div>
      <div class="card">
        <div class="card-icon">👕</div>
        <div class="card-title">Werkkleding</div>
        <div class="card-body">
          <strong>Service:</strong> zwart Wâld T-shirt + schort + nette broek + schone sneakers<br>
          <strong>Keuken:</strong> kokspak<br>
          <strong>Afwas:</strong> lang schort + Wâld T-shirt<br>
          Kom altijd verzorgd aan.
        </div>
      </div>
      <div class="card">
        <div class="card-icon">📅</div>
        <div class="card-title">Rooster & Ziek</div>
        <div class="card-body">
          Het rooster wordt vooraf gedeeld. Ziek melden: vóór <strong>09:00</strong> via de leidinggevende — niet via een collega. Ruilen altijd in overleg.
        </div>
      </div>
      <div class="card">
        <div class="card-icon">📱</div>
        <div class="card-title">Telefoon</div>
        <div class="card-body">
          Privégebruik van je telefoon is <strong>niet toegestaan tijdens de dienst</strong>. Alleen werkgerelateerde communicatie via de teamapp. In pauze mag je telefoon gebruiken.
        </div>
      </div>
      <div class="card">
        <div class="card-icon">🕐</div>
        <div class="card-title">Openingstijden</div>
        <div class="card-body">
          <strong>Open:</strong> dinsdag t/m zondag<br>
          <strong>11:00 – 22:00</strong><br>
          <strong>Gesloten:</strong> maandag<br>
          Zomerterras open op mooie dagen.
        </div>
      </div>
    </div>

    <div class="info-box" style="margin-top:2rem;">
      <p>☕ <strong>Koffie & drinken voor personeel:</strong> Tijdens pauze mag je vrij koffie, thee of water drinken. Andere dranken alleen met toestemming van de leidinggevende. Nooit alcoholische dranken tijdens of vóór de dienst.</p>
    </div>
  </div>
</section>

<!-- ═══════════════════════ QUIZ ═══════════════════════ -->
<section id="quiz-section">
  <div class="container">
    <p class="section-tag">07 — Kennistoets</p>
    <h2 class="section-title">Test je <em>kennis</em></h2>
    <p class="section-lead">Beantwoord alle vragen. Je moet minimaal <strong>65%</strong> scoren om te slagen. Je kunt de toets herhalen.</p>

    <div id="quiz-wrap">
      <div class="quiz-progress-bar-wrap">
        <div class="quiz-progress-bar" id="q-prog" style="width:0%"></div>
      </div>

      <!-- QUESTIONS -->
      <!-- Q1 -->
      <div class="question-block active" data-q="0">
        <div class="q-meta">Vraag 1 van 20 · Geschiedenis</div>
        <div class="q-text">In welk jaar werd het pand van Grand Café Wâld (Huize Sytzama) gebouwd?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,0,0)"><div class="q-opt-letter">A</div>1782</li>
          <li class="q-opt" onclick="selectOpt(this,0,1)"><div class="q-opt-letter">B</div>1809</li>
          <li class="q-opt" onclick="selectOpt(this,0,2)"><div class="q-opt-letter">C</div>1865</li>
          <li class="q-opt" onclick="selectOpt(this,0,3)"><div class="q-opt-letter">D</div>1920</li>
        </ul>
        <div class="q-feedback" id="fb-0"></div>
      </div>
      <!-- Q2 -->
      <div class="question-block" data-q="1">
        <div class="q-meta">Vraag 2 van 20 · Geschiedenis</div>
        <div class="q-text">Wanneer heeft Grand Café Wâld officieel zijn deuren geopend?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,1,0)"><div class="q-opt-letter">A</div>14 februari 2020</li>
          <li class="q-opt" onclick="selectOpt(this,1,1)"><div class="q-opt-letter">B</div>1 januari 2022</li>
          <li class="q-opt" onclick="selectOpt(this,1,2)"><div class="q-opt-letter">C</div>21 mei 2022</li>
          <li class="q-opt" onclick="selectOpt(this,1,3)"><div class="q-opt-letter">D</div>3 september 2023</li>
        </ul>
        <div class="q-feedback" id="fb-1"></div>
      </div>
      <!-- Q3 -->
      <div class="question-block" data-q="2">
        <div class="q-meta">Vraag 3 van 20 · Wijn</div>
        <div class="q-text">Welke witte wijn heeft aroma's van citrus, grapefruit en gras en is droog en levendig?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,2,0)"><div class="q-opt-letter">A</div>Chardonnay</li>
          <li class="q-opt" onclick="selectOpt(this,2,1)"><div class="q-opt-letter">B</div>Riesling</li>
          <li class="q-opt" onclick="selectOpt(this,2,2)"><div class="q-opt-letter">C</div>Sauvignon Blanc</li>
          <li class="q-opt" onclick="selectOpt(this,2,3)"><div class="q-opt-letter">D</div>Pinot Grigio</li>
        </ul>
        <div class="q-feedback" id="fb-2"></div>
      </div>
      <!-- Q4 -->
      <div class="question-block" data-q="3">
        <div class="q-meta">Vraag 4 van 20 · Wijn</div>
        <div class="q-text">Op welke temperatuur serveer je rode wijn (vol)?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,3,0)"><div class="q-opt-letter">A</div>6–8°C (ijskoud)</li>
          <li class="q-opt" onclick="selectOpt(this,3,1)"><div class="q-opt-letter">B</div>10–12°C (gekoeld)</li>
          <li class="q-opt" onclick="selectOpt(this,3,2)"><div class="q-opt-letter">C</div>17–19°C (kamertemperatuur)</li>
          <li class="q-opt" onclick="selectOpt(this,3,3)"><div class="q-opt-letter">D</div>25–28°C (warm)</li>
        </ul>
        <div class="q-feedback" id="fb-3"></div>
      </div>
      <!-- Q5 -->
      <div class="question-block" data-q="4">
        <div class="q-meta">Vraag 5 van 20 · Gerechten</div>
        <div class="q-text">Welke ingrediënten zitten in de Carpaccio op de Wâld menukaart?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,4,0)"><div class="q-opt-letter">A</div>Tonijn, kappertjes, augurk, rode ui</li>
          <li class="q-opt" onclick="selectOpt(this,4,1)"><div class="q-opt-letter">B</div>Rundvlees, parmezaan, pittenmix, pesto, rucola, oventomaat, truffelmayo</li>
          <li class="q-opt" onclick="selectOpt(this,4,2)"><div class="q-opt-letter">C</div>Halloumi, hot honey, zoetzure komkommer</li>
          <li class="q-opt" onclick="selectOpt(this,4,3)"><div class="q-opt-letter">D</div>Zalm, sinaasappel, kappertjes, dillecreme</li>
        </ul>
        <div class="q-feedback" id="fb-4"></div>
      </div>
      <!-- Q6 -->
      <div class="question-block" data-q="5">
        <div class="q-meta">Vraag 6 van 20 · Gerechten</div>
        <div class="q-text">Wat moet je altijd vragen aan gasten die de Steak van de Week bestellen?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,5,0)"><div class="q-opt-letter">A</div>Of ze een borrelplank willen</li>
          <li class="q-opt" onclick="selectOpt(this,5,1)"><div class="q-opt-letter">B</div>Hoe de steak bereid mag worden (rare / medium / well done)</li>
          <li class="q-opt" onclick="selectOpt(this,5,2)"><div class="q-opt-letter">C</div>Of ze een dessert willen reserveren</li>
          <li class="q-opt" onclick="selectOpt(this,5,3)"><div class="q-opt-letter">D</div>Of ze voor- of naaf eten</li>
        </ul>
        <div class="q-feedback" id="fb-5"></div>
      </div>
      <!-- Q7 -->
      <div class="question-block" data-q="6">
        <div class="q-meta">Vraag 7 van 20 · Koffie</div>
        <div class="q-text">Wat is het verschil tussen een Latte Macchiato en een Café Latte?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,6,0)"><div class="q-opt-letter">A</div>Geen verschil, het is hetzelfde</li>
          <li class="q-opt" onclick="selectOpt(this,6,1)"><div class="q-opt-letter">B</div>Latte Macchiato = melk met espresso erdoorheen in laagjes; Café Latte = espresso met veel melk en weinig schuim</li>
          <li class="q-opt" onclick="selectOpt(this,6,2)"><div class="q-opt-letter">C</div>Café Latte is alcoholisch, Latte Macchiato niet</li>
          <li class="q-opt" onclick="selectOpt(this,6,3)"><div class="q-opt-letter">D</div>Latte Macchiato bevat geen cafeïne</li>
        </ul>
        <div class="q-feedback" id="fb-6"></div>
      </div>
      <!-- Q8 -->
      <div class="question-block" data-q="7">
        <div class="q-meta">Vraag 8 van 20 · Protocol</div>
        <div class="q-text">Hoe laat moet je ziek melden en via wie?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,7,0)"><div class="q-opt-letter">A</div>Voor 09:00 via een collega die je dienst kan overnemen</li>
          <li class="q-opt" onclick="selectOpt(this,7,1)"><div class="q-opt-letter">B</div>Voor 09:00 via de leidinggevende, niet via een collega</li>
          <li class="q-opt" onclick="selectOpt(this,7,2)"><div class="q-opt-letter">C</div>Voor 12:00 via een WhatsApp-bericht</li>
          <li class="q-opt" onclick="selectOpt(this,7,3)"><div class="q-opt-letter">D</div>De dag erna, wanneer je je beter voelt</li>
        </ul>
        <div class="q-feedback" id="fb-7"></div>
      </div>
      <!-- Q9 -->
      <div class="question-block" data-q="8">
        <div class="q-meta">Vraag 9 van 20 · Protocol</div>
        <div class="q-text">Wat doe je als een gast een klacht heeft over zijn eten?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,8,0)"><div class="q-opt-letter">A</div>Uitleggen dat het niet jouw fout is</li>
          <li class="q-opt" onclick="selectOpt(this,8,1)"><div class="q-opt-letter">B</div>Luisteren, excuses aanbieden en direct een oplossing zoeken — bij twijfel leidinggevende erbij halen</li>
          <li class="q-opt" onclick="selectOpt(this,8,2)"><div class="q-opt-letter">C</div>De gast vragen het op TripAdvisor te zetten</li>
          <li class="q-opt" onclick="selectOpt(this,8,3)"><div class="q-opt-letter">D</div>Wachten tot de leidinggevende het zelf ziet</li>
        </ul>
        <div class="q-feedback" id="fb-8"></div>
      </div>
      <!-- Q10 -->
      <div class="question-block" data-q="9">
        <div class="q-meta">Vraag 10 van 20 · Bier</div>
        <div class="q-text">Welk bier is het trappistenbier op de kaart van Wâld?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,9,0)"><div class="q-opt-letter">A</div>Heineken</li>
          <li class="q-opt" onclick="selectOpt(this,9,1)"><div class="q-opt-letter">B</div>Grolsch</li>
          <li class="q-opt" onclick="selectOpt(this,9,2)"><div class="q-opt-letter">C</div>La Trappe</li>
          <li class="q-opt" onclick="selectOpt(this,9,3)"><div class="q-opt-letter">D</div>Amstel</li>
        </ul>
        <div class="q-feedback" id="fb-9"></div>
      </div>
      <!-- Q11 -->
      <div class="question-block" data-q="10">
        <div class="q-meta">Vraag 11 van 20 · Wijn</div>
        <div class="q-text">Welke wijn combineer je bij voorkeur bij de Vangst van de Dag (vis)?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,10,0)"><div class="q-opt-letter">A</div>Rioja Crianza (rood)</li>
          <li class="q-opt" onclick="selectOpt(this,10,1)"><div class="q-opt-letter">B</div>Cabernet Sauvignon (rood)</li>
          <li class="q-opt" onclick="selectOpt(this,10,2)"><div class="q-opt-letter">C</div>Sauvignon Blanc of Pinot Grigio (wit)</li>
          <li class="q-opt" onclick="selectOpt(this,10,3)"><div class="q-opt-letter">D</div>Merlot (rood)</li>
        </ul>
        <div class="q-feedback" id="fb-10"></div>
      </div>
      <!-- Q12 -->
      <div class="question-block" data-q="11">
        <div class="q-meta">Vraag 12 van 20 · Praktisch</div>
        <div class="q-text">Hoeveel minuten vóór aanvang van je dienst moet je aanwezig zijn?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,11,0)"><div class="q-opt-letter">A</div>Op de minuut stipt</li>
          <li class="q-opt" onclick="selectOpt(this,11,1)"><div class="q-opt-letter">B</div>10 minuten van tevoren, omgekleed en klaar</li>
          <li class="q-opt" onclick="selectOpt(this,11,2)"><div class="q-opt-letter">C</div>30 minuten van tevoren</li>
          <li class="q-opt" onclick="selectOpt(this,11,3)"><div class="q-opt-letter">D</div>Zodra je klaar bent</li>
        </ul>
        <div class="q-feedback" id="fb-11"></div>
      </div>
      <!-- Q13 -->
      <div class="question-block" data-q="12">
        <div class="q-meta">Vraag 13 van 20 · Koffie</div>
        <div class="q-text">Wat is de Dokkumer Koffie?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,12,0)"><div class="q-opt-letter">A</div>Een alcoholvrije koffie-specialiteit</li>
          <li class="q-opt" onclick="selectOpt(this,12,1)"><div class="q-opt-letter">B</div>Koffie met Beerenburg, een lokale alcoholische specialiteit</li>
          <li class="q-opt" onclick="selectOpt(this,12,2)"><div class="q-opt-letter">C</div>Een dubbele espresso met slagroom</li>
          <li class="q-opt" onclick="selectOpt(this,12,3)"><div class="q-opt-letter">D</div>Een koffie met hazelnoopsiroop</li>
        </ul>
        <div class="q-feedback" id="fb-12"></div>
      </div>
      <!-- Q14 -->
      <div class="question-block" data-q="13">
        <div class="q-meta">Vraag 14 van 20 · Geschiedenis</div>
        <div class="q-text">Wat betekent "Wâld" in het Fries?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,13,0)"><div class="q-opt-letter">A</div>Zee</li>
          <li class="q-opt" onclick="selectOpt(this,13,1)"><div class="q-opt-letter">B</div>Woud / bos</li>
          <li class="q-opt" onclick="selectOpt(this,13,2)"><div class="q-opt-letter">C</div>Veld</li>
          <li class="q-opt" onclick="selectOpt(this,13,3)"><div class="q-opt-letter">D</div>Stad</li>
        </ul>
        <div class="q-feedback" id="fb-13"></div>
      </div>
      <!-- Q15 -->
      <div class="question-block" data-q="14">
        <div class="q-meta">Vraag 15 van 20 · Protocol</div>
        <div class="q-text">Wanneer controleer je de leeftijd van een gast die alcohol bestelt?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,14,0)"><div class="q-opt-letter">A</div>Alleen bij jongeren die er heel jong uitzien</li>
          <li class="q-opt" onclick="selectOpt(this,14,1)"><div class="q-opt-letter">B</div>Altijd bij gasten die jonger dan 25 lijken</li>
          <li class="q-opt" onclick="selectOpt(this,14,2)"><div class="q-opt-letter">C</div>Alleen als de leidinggevende het vraagt</li>
          <li class="q-opt" onclick="selectOpt(this,14,3)"><div class="q-opt-letter">D</div>Nooit, gasten zijn verantwoordelijk voor zichzelf</li>
        </ul>
        <div class="q-feedback" id="fb-14"></div>
      </div>
      <!-- Q16 -->
      <div class="question-block" data-q="15">
        <div class="q-meta">Vraag 16 van 20 · Gerechten</div>
        <div class="q-text">Wat vertel je gasten over de Vangst van de Dag?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,15,0)"><div class="q-opt-letter">A</div>"Dat is altijd dezelfde vis, heel lekker"</li>
          <li class="q-opt" onclick="selectOpt(this,15,1)"><div class="q-opt-letter">B</div>"Het is vers en lokaal — onze duurzame keuze van de dag" — en noem welke vis het is</li>
          <li class="q-opt" onclick="selectOpt(this,15,2)"><div class="q-opt-letter">C</div>"Ik weet het niet precies, ik informeer u later"</li>
          <li class="q-opt" onclick="selectOpt(this,15,3)"><div class="q-opt-letter">D</div>"Dat staat op de kaart beschreven"</li>
        </ul>
        <div class="q-feedback" id="fb-15"></div>
      </div>
      <!-- Q17 -->
      <div class="question-block" data-q="16">
        <div class="q-meta">Vraag 17 van 20 · Wijn</div>
        <div class="q-text">Een gast wil een wijn bij zijn eendenborst. Welke combineer je?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,16,0)"><div class="q-opt-letter">A</div>Riesling (wit)</li>
          <li class="q-opt" onclick="selectOpt(this,16,1)"><div class="q-opt-letter">B</div>Pinot Grigio (wit)</li>
          <li class="q-opt" onclick="selectOpt(this,16,2)"><div class="q-opt-letter">C</div>Pinot Noir of Cabernet Sauvignon (rood)</li>
          <li class="q-opt" onclick="selectOpt(this,16,3)"><div class="q-opt-letter">D</div>Provence Rosé</li>
        </ul>
        <div class="q-feedback" id="fb-16"></div>
      </div>
      <!-- Q18 -->
      <div class="question-block" data-q="17">
        <div class="q-meta">Vraag 18 van 20 · Praktisch</div>
        <div class="q-text">Op welke dag is Grand Café Wâld gesloten?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,17,0)"><div class="q-opt-letter">A</div>Zondag</li>
          <li class="q-opt" onclick="selectOpt(this,17,1)"><div class="q-opt-letter">B</div>Zaterdag</li>
          <li class="q-opt" onclick="selectOpt(this,17,2)"><div class="q-opt-letter">C</div>Maandag</li>
          <li class="q-opt" onclick="selectOpt(this,17,3)"><div class="q-opt-letter">D</div>Vrijdag</li>
        </ul>
        <div class="q-feedback" id="fb-17"></div>
      </div>
      <!-- Q19 -->
      <div class="question-block" data-q="18">
        <div class="q-meta">Vraag 19 van 20 · Protocol</div>
        <div class="q-text">Wat is "mise en place"?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,18,0)"><div class="q-opt-letter">A</div>Een Frans driegangen menu</li>
          <li class="q-opt" onclick="selectOpt(this,18,1)"><div class="q-opt-letter">B</div>Alles klaarzetten vóór de dienst begint (bestek, glazen, zout & peper etc.)</li>
          <li class="q-opt" onclick="selectOpt(this,18,2)"><div class="q-opt-letter">C</div>De dagelijkse specials op het krijtbord schrijven</li>
          <li class="q-opt" onclick="selectOpt(this,18,3)"><div class="q-opt-letter">D</div>De rekening aan een gast presenteren</li>
        </ul>
        <div class="q-feedback" id="fb-18"></div>
      </div>
      <!-- Q20 -->
      <div class="question-block" data-q="19">
        <div class="q-meta">Vraag 20 van 20 · Gerechten</div>
        <div class="q-text">Welk gebakje is de signature specialiteit van Wâld waarvoor gasten speciaal terugkomen?</div>
        <ul class="q-options">
          <li class="q-opt" onclick="selectOpt(this,19,0)"><div class="q-opt-letter">A</div>Friesche Oranjekoek</li>
          <li class="q-opt" onclick="selectOpt(this,19,1)"><div class="q-opt-letter">B</div>Appelgebak</li>
          <li class="q-opt" onclick="selectOpt(this,19,2)"><div class="q-opt-letter">C</div>Wâld's Monchou</li>
          <li class="q-opt" onclick="selectOpt(this,19,3)"><div class="q-opt-letter">D</div>Lemon Cheesecake</li>
        </ul>
        <div class="q-feedback" id="fb-19"></div>
      </div>

      <!-- QUIZ NAV -->
      <div class="quiz-nav">
        <button id="btn-prev" onclick="prevQ()" style="display:none">← Vorige</button>
        <span id="q-counter" style="font-size:.72rem;color:var(--text-light);font-weight:500;">Vraag 1 / 20</span>
        <button id="btn-next" onclick="nextQ()" disabled>Volgende →</button>
      </div>
    </div>

    <!-- RESULT -->
    <div id="quiz-result">
      <div class="result-score" id="res-score"></div>
      <div class="result-label" id="res-pct-label"></div>
      <div class="result-msg" id="res-msg"></div>
      <div class="result-sub" id="res-sub"></div>
      <div class="result-bar-wrap">
        <div style="display:flex;justify-content:space-between;font-size:.7rem;color:var(--text-light);margin-bottom:.4rem;"><span>0%</span><span style="color:var(--gold);font-weight:700;">65% norm</span><span>100%</span></div>
        <div class="quiz-progress-bar-wrap"><div id="res-bar" class="quiz-progress-bar" style="width:0%"></div></div>
      </div>
      <div class="result-breakdown" id="res-breakdown"></div>
      <button class="btn btn-gold" onclick="resetQuiz()" style="margin:0 auto;display:block;">Opnieuw proberen</button>
    </div>
  </div>
</section>

<footer>
  <div class="footer-logo">W<span>A</span>LD</div>
  <div>Voorstraat 46 · Kollum · <a href="https://www.grandcafewald.nl" style="color:var(--gold-lite);text-decoration:none;">www.grandcafewald.nl</a></div>
  <div style="margin-top:.6rem;font-size:.68rem;opacity:.4;">Onboarding document — intern gebruik · Grand Café Wâld 2025/2026</div>
</footer>

<script>
// ── TABS ──
function switchTab(group, id, btn) {
  document.querySelectorAll(`[id^="${group}-"]`).forEach(p => p.classList.remove('active'));
  btn.closest('.section, #quiz-section, section').querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(group+'-'+id).classList.add('active');
  btn.classList.add('active');
}

// ── QUIZ ──
const CORRECT = [1,2,2,2,1,1,1,1,1,2,2,1,1,1,1,1,2,2,1,2]; // 0-indexed answers
const FEEDBACK = [
  "Huize Sytzama werd gebouwd in 1809 en diende als stadhuis van Kollum.",
  "Grand Café Wâld opende officieel op 21 mei 2022.",
  "Sauvignon Blanc is droog, fris en kruidig met citrus en gras. Ideaal bij vis en salades.",
  "Volle rode wijnen serveer je op 17–19°C (kamertemperatuur). Nooit koud!",
  "Carpaccio bestaat uit dun gesneden rundvlees, parmezaan, pittenmix, pesto, rucola, oventomaat en truffelmayonaise.",
  "De bereidingsgraad (rare/medium/well done) is de allereerste vraag bij de steak. Altijd vragen!",
  "Latte Macchiato = melk met espresso erdoorheen in laagjes (glas). Café Latte = espresso met veel gestoomde melk en weinig schuim.",
  "Ziek melden: altijd vóór 09:00 via de leidinggevende, nooit via een collega.",
  "Bij een klacht: luisteren, excuses, oplossing zoeken. Bij twijfel de leidinggevende erbij halen.",
  "La Trappe is ons trappistenbier — vol, fruitig, 6,5% alcohol.",
  "Witte wijn (Sauvignon Blanc, Pinot Grigio) combineert het beste bij vis.",
  "10 minuten vóór aanvang, omgekleed en klaar.",
  "Dokkumer Koffie = koffie met Beerenburg, een Fries alcoholisch kruidendrankje. Onze lokale specialiteit!",
  "Wâld betekent 'woud' of 'bos' in het Fries.",
  "Altijd legitimatie controleren bij gasten die jonger dan 25 jaar lijken.",
  "Altijd vertellen dat de vis vers, lokaal en duurzaam is — en welke vis het vandaag is.",
  "Eendenborst is rood vlees — combineer met Pinot Noir of Cabernet Sauvignon.",
  "Wâld is gesloten op maandag. Open dinsdag t/m zondag, 11:00–22:00.",
  "Mise en place = alles klaarzetten vóór de dienst: bestek, glazen, zout & peper, servetjes.",
  "Wâld's Monchou is de huisgemaakte signature specialiteit. Gasten komen er speciaal voor terug!"
];
const CATEGORIES = ["Geschiedenis","Geschiedenis","Wijn","Wijn","Gerechten","Gerechten","Koffie","Protocol","Protocol","Bier","Wijn","Praktisch","Koffie","Geschiedenis","Protocol","Gerechten","Wijn","Praktisch","Protocol","Gerechten"];

let current = 0;
let answers = new Array(20).fill(null);
let answered = new Array(20).fill(false);

function selectOpt(el, qIdx, aIdx) {
  if (answered[qIdx]) return;
  answered[qIdx] = true;
  answers[qIdx] = aIdx;
  const opts = el.parentElement.querySelectorAll('.q-opt');
  opts.forEach((o,i) => {
    if (i === CORRECT[qIdx]) o.classList.add('correct');
    else if (i === aIdx && aIdx !== CORRECT[qIdx]) o.classList.add('wrong');
    o.style.pointerEvents = 'none';
  });
  const fb = document.getElementById('fb-'+qIdx);
  fb.textContent = (aIdx === CORRECT[qIdx] ? '✅ Correct! ' : '❌ Niet juist. ') + FEEDBACK[qIdx];
  fb.className = 'q-feedback show ' + (aIdx === CORRECT[qIdx] ? 'correct' : 'wrong');
  document.getElementById('btn-next').disabled = false;
}

function nextQ() {
  if (current < 19) {
    showQ(current + 1);
  } else {
    showResult();
  }
}
function prevQ() { if (current > 0) showQ(current - 1); }

function showQ(n) {
  document.querySelectorAll('.question-block').forEach(b => b.classList.remove('active'));
  document.querySelector(`[data-q="${n}"]`).classList.add('active');
  current = n;
  document.getElementById('q-counter').textContent = `Vraag ${n+1} / 20`;
  document.getElementById('q-prog').style.width = ((n)/20*100)+'%';
  document.getElementById('btn-prev').style.display = n > 0 ? 'block' : 'none';
  const isLast = n === 19;
  const btn = document.getElementById('btn-next');
  btn.textContent = isLast ? 'Bekijk resultaat →' : 'Volgende →';
  btn.disabled = !answered[n];
}

function showResult() {
  document.getElementById('quiz-wrap').style.display = 'none';
  const res = document.getElementById('quiz-result');
  res.style.display = 'block';
  const correct = answers.filter((a,i) => a === CORRECT[i]).length;
  const pct = Math.round(correct/20*100);
  const pass = pct >= 65;
  document.getElementById('res-score').textContent = pct + '%';
  document.getElementById('res-score').className = 'result-score ' + (pass ? 'pass' : 'fail');
  document.getElementById('res-pct-label').textContent = correct + ' van 20 vragen correct';
  document.getElementById('res-msg').textContent = pass ? '🎉 Gefeliciteerd, je bent geslaagd!' : '📚 Helaas, je bent niet geslaagd';
  document.getElementById('res-sub').textContent = pass
    ? 'Je hebt de norm van 65% gehaald. Je bent klaar voor je eerste dienst bij Wâld!'
    : 'Je hebt minimaal 65% nodig (13/20). Herlees de onboarding goed en probeer het opnieuw.';
  document.getElementById('res-bar').style.width = pct + '%';
  document.getElementById('nav-score').textContent = (pass ? '✓ Geslaagd: ' : '✗ Niet geslaagd: ') + pct + '%';
  document.getElementById('nav-score').style.background = pass ? '#2a8a2a' : '#c0392b';

  // Breakdown
  const cats = {};
  CATEGORIES.forEach((c,i) => {
    if (!cats[c]) cats[c] = {total:0,correct:0};
    cats[c].total++;
    if (answers[i] === CORRECT[i]) cats[c].correct++;
  });
  const bd = document.getElementById('res-breakdown');
  bd.innerHTML = Object.entries(cats).map(([c,v]) => {
    const ok = v.correct === v.total;
    return `<span class="res-chip ${ok?'good':'bad'}">${c}: ${v.correct}/${v.total}</span>`;
  }).join('');
  res.scrollIntoView({behavior:'smooth'});
}

function resetQuiz() {
  current = 0; answers.fill(null); answered.fill(false);
  document.querySelectorAll('.q-opt').forEach(o => { o.className = 'q-opt'; o.style.pointerEvents = ''; });
  document.querySelectorAll('.q-feedback').forEach(f => { f.className = 'q-feedback'; f.textContent = ''; });
  document.getElementById('btn-next').disabled = true;
  document.getElementById('btn-prev').style.display = 'none';
  document.getElementById('btn-next').textContent = 'Volgende →';
  document.getElementById('q-counter').textContent = 'Vraag 1 / 20';
  document.getElementById('q-prog').style.width = '0%';
  document.querySelectorAll('.question-block').forEach(b => b.classList.remove('active'));
  document.querySelector('[data-q="0"]').classList.add('active');
  document.getElementById('quiz-result').style.display = 'none';
  document.getElementById('quiz-wrap').style.display = 'block';
  document.getElementById('nav-score').textContent = 'Toets: nog te doen';
  document.getElementById('nav-score').style.background = 'var(--gold)';
  document.getElementById('quiz-section').scrollIntoView({behavior:'smooth'});
}

// Nav active on scroll
const secs = document.querySelectorAll('section[id]');
window.addEventListener('scroll', () => {
  let cur = '';
  secs.forEach(s => { if (window.scrollY >= s.offsetTop - 80) cur = s.id; });
  document.querySelectorAll('.nav-links a').forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#'+cur));
});
</script>
</body>
</html>
