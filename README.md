<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>VIONNA – Mahalaxmi Nagar 50 | 93-Acre Bali-Inspired Township, Nagpur</title>
<meta name="description" content="VIONNA – Mahalaxmi Nagar 50 by Mahalaxmi Infra. NMRDA Approved (NMRDA-26-72188) 93-acre township beside Samruddhi Circle, Mouza Shivmadka, Nagpur. 1,200–5,000 sq.ft. plots starting ₹4,025/sq.ft." />
<meta name="theme-color" content="#0a3527" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
<style>
/* ============================================================
   VIONNA – Mahalaxmi Nagar 50  (single-file build v2)
   WhatsApp integrated • professional polish
   ============================================================ */
:root{
  --ivory:#fbf8f2; --sand:#f3ecdf; --sand-2:#e7dbc4;
  --emerald-900:#0a3527; --emerald-800:#0f4c3a; --emerald-700:#15634b;
  --emerald-100:#e4f0ea;
  --gold:#c8a24a; --gold-dark:#a8843a;
  --ink:#17251f; --muted:#5f6f67; --line:rgba(15,76,58,.14); --white:#fff;
  --wa:#25D366; --wa-dark:#1eb958; --wa-ink:#0b2b1c;
  --radius:16px; --radius-lg:26px;
  --shadow:0 10px 30px -14px rgba(10,53,39,.24);
  --shadow-lg:0 28px 64px -28px rgba(10,53,39,.40);
  --font-display:'Playfair Display', Georgia, 'Times New Roman', serif;
  --font-body:'Plus Jakarta Sans', system-ui, -apple-system, 'Segoe UI', sans-serif;
  --header-h:70px;
}
*,*::before,*::after{ box-sizing:border-box; }
html{ scroll-behavior:smooth; scroll-padding-top:calc(var(--header-h) + 12px); }
body{
  margin:0; font-family:var(--font-body); font-size:16px; line-height:1.65;
  color:var(--ink); background:var(--ivory); -webkit-font-smoothing:antialiased;
}
img{ max-width:100%; display:block; }
h1,h2,h3{ font-family:var(--font-display); line-height:1.18; margin:0 0 .5em; letter-spacing:-.01em; }
h1{ font-size:clamp(2.4rem,6vw,4rem); }
h2{ font-size:clamp(1.7rem,3.4vw,2.5rem); }
h3{ font-size:clamp(1.1rem,1.8vw,1.3rem); }
p{ margin:0 0 1rem; }
a{ color:var(--emerald-700); text-decoration:none; }
a:hover{ text-decoration:underline; }
:focus-visible{ outline:3px solid var(--gold); outline-offset:3px; border-radius:6px; }
.container{ width:100%; max-width:1180px; margin-inline:auto; padding-inline:20px; }
.sr-only{ position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0 0 0 0); white-space:nowrap; border:0; }

/* Buttons */
.btn{
  display:inline-flex; align-items:center; justify-content:center; gap:.55rem;
  padding:.85rem 1.5rem; font-family:var(--font-body); font-size:.95rem; font-weight:600;
  border:1px solid transparent; border-radius:999px; cursor:pointer; text-decoration:none;
  transition:transform .18s ease, box-shadow .18s ease, background .18s ease, color .18s ease;
  line-height:1.2;
}
.btn:hover{ text-decoration:none; transform:translateY(-1px); }
.btn:active{ transform:translateY(0); }
.btn svg{ width:1.15em; height:1.15em; flex-shrink:0; }
.btn-primary{ background:linear-gradient(140deg, var(--emerald-700), var(--emerald-900)); color:#fff; box-shadow:var(--shadow); }
.btn-primary:hover{ box-shadow:var(--shadow-lg); color:#fff; }
.btn-ghost{ background:rgba(255,255,255,.10); border-color:rgba(255,255,255,.45); color:#fff; backdrop-filter:blur(6px); }
.btn-ghost:hover{ background:rgba(255,255,255,.2); color:#fff; }
.btn-outline{ background:transparent; border-color:var(--line); color:var(--emerald-800); }
.btn-outline:hover{ background:var(--emerald-100); }
.btn-whatsapp{ background:var(--wa); color:var(--wa-ink); font-weight:700; }
.btn-whatsapp:hover{ background:var(--wa-dark); color:var(--wa-ink); box-shadow:0 12px 28px -12px rgba(37,211,102,.7); }
.btn-whatsapp svg{ color:#fff; }
.btn-sm{ padding:.6rem 1.1rem; font-size:.85rem; }
.btn-block{ width:100%; }

/* Header */
.site-header{
  position:sticky; top:0; z-index:60;
  background:rgba(251,248,242,.92); backdrop-filter:blur(14px) saturate(140%);
  border-bottom:1px solid var(--line);
}
.header-inner{ min-height:var(--header-h); display:flex; align-items:center; justify-content:space-between; gap:1rem; }
.brand{ display:flex; align-items:center; gap:.7rem; color:var(--ink); }
.brand:hover{ text-decoration:none; }
.brand-mark{
  display:grid; place-items:center; width:40px; height:40px; flex:0 0 40px;
  border-radius:12px; background:linear-gradient(145deg, var(--emerald-700), var(--emerald-900));
  color:var(--gold); font-family:var(--font-display); font-size:1.3rem; font-weight:700;
  box-shadow:var(--shadow);
}
.brand-text{ display:flex; flex-direction:column; line-height:1.1; }
.brand-text strong{ font-family:var(--font-display); font-size:1.15rem; letter-spacing:.08em; color:var(--emerald-900); }
.brand-text small{ font-size:.66rem; color:var(--muted); letter-spacing:.03em; }

.site-nav{ display:flex; align-items:center; gap:1.3rem; }
.site-nav a{ font-size:.9rem; font-weight:500; color:var(--ink); white-space:nowrap; }
.site-nav a:not(.btn):not(.nav-wa):hover{ color:var(--emerald-700); text-decoration:none; }
.nav-phone{ font-weight:700 !important; color:var(--emerald-800) !important; display:inline-flex; align-items:center; gap:.35rem; }
.nav-phone svg{ width:14px; height:14px; }

/* Nav WhatsApp icon button */
.nav-wa{
  display:inline-flex; align-items:center; justify-content:center; gap:.4rem;
  width:38px; height:38px; border-radius:50%;
  background:var(--wa); color:#fff !important; font-weight:700;
  flex-shrink:0; transition:background .18s ease, transform .18s ease, width .2s ease;
  padding:0; text-decoration:none;
}
.nav-wa svg{ width:20px; height:20px; }
.nav-wa:hover{ background:var(--wa-dark); transform:scale(1.05); text-decoration:none; }
.nav-wa-text{ display:none; }

.nav-toggle{
  display:none; width:44px; height:44px; border:1px solid var(--line); border-radius:12px;
  background:var(--white); cursor:pointer; padding:0;
  flex-direction:column; align-items:center; justify-content:center; gap:5px;
}
.nav-toggle span{ display:block; width:20px; height:2px; border-radius:2px; background:var(--emerald-800); transition:transform .25s ease, opacity .25s ease; }
body.nav-open .nav-toggle span:nth-child(1){ transform:translateY(7px) rotate(45deg); }
body.nav-open .nav-toggle span:nth-child(2){ opacity:0; }
body.nav-open .nav-toggle span:nth-child(3){ transform:translateY(-7px) rotate(-45deg); }

/* Hero */
.hero{
  position:relative; overflow:hidden;
  padding:clamp(3rem,7vw,5.5rem) 0 clamp(3rem,6vw,4.5rem);
  color:#fff;
  background:
    radial-gradient(1200px 600px at 85% -10%, rgba(200,162,74,.30), transparent 60%),
    radial-gradient(900px 500px at 0% 110%, rgba(21,99,75,.85), transparent 65%),
    linear-gradient(155deg, var(--emerald-900) 0%, var(--emerald-800) 55%, #0c4433 100%);
}
.hero::after{
  content:""; position:absolute; inset:0;
  background-image:repeating-linear-gradient(45deg, rgba(255,255,255,.035) 0 2px, transparent 2px 14px);
  pointer-events:none;
}
.hero-grid{
  position:relative; z-index:1; display:grid;
  grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr);
  gap:clamp(2rem,5vw,4rem); align-items:center;
}
.eyebrow{
  display:inline-flex; align-items:center; gap:.55rem;
  margin:0 0 1.1rem; padding:.4rem .95rem; border-radius:999px;
  font-size:.74rem; font-weight:700; letter-spacing:.12em; text-transform:uppercase;
  color:var(--gold); background:rgba(200,162,74,.12); border:1px solid rgba(200,162,74,.38);
}
.eyebrow-dark{ color:var(--emerald-700); background:var(--emerald-100); border-color:rgba(15,76,58,.20); }
.pulse{ width:8px; height:8px; border-radius:50%; background:var(--gold); box-shadow:0 0 0 0 rgba(200,162,74,.7); animation:pulse 2s infinite; }
@keyframes pulse{ 70%{ box-shadow:0 0 0 10px rgba(200,162,74,0); } 100%{ box-shadow:0 0 0 0 rgba(200,162,74,0); } }
.hero h1{ margin:0 0 .35rem; color:#fff; letter-spacing:.02em; }
.h1-sub{
  display:block; margin-top:.35rem; font-family:var(--font-body);
  font-size:clamp(.95rem,1.6vw,1.15rem); font-weight:600; letter-spacing:.16em;
  text-transform:uppercase; color:var(--gold);
}
.hero-lead{ max-width:52ch; font-size:clamp(1rem,1.5vw,1.12rem); color:rgba(255,255,255,.88); margin-bottom:1.4rem; }
.hero-lead strong{ color:#fff; }
.hero-price{ font-size:1.05rem; color:rgba(255,255,255,.8); margin-bottom:1.6rem; }
.hero-price strong{ font-family:var(--font-display); font-size:clamp(1.9rem,3.6vw,2.6rem); color:var(--gold); margin-right:.3rem; }
.hero-price span{ font-size:.9rem; }
.hero-actions{ display:flex; flex-wrap:wrap; gap:.75rem; margin-bottom:1rem; }
.hero-sub-link{ display:inline-flex; align-items:center; gap:.35rem; font-size:.88rem; font-weight:600; color:var(--gold) !important; margin-bottom:1.6rem; }
.hero-sub-link:hover{ color:#e5bd63 !important; text-decoration:none; }
.hero-badges{ display:flex; flex-wrap:wrap; gap:.5rem; list-style:none; margin:0 0 1rem; padding:0; }
.hero-badges li{
  font-size:.76rem; font-weight:600; letter-spacing:.04em; padding:.35rem .8rem; border-radius:999px;
  color:rgba(255,255,255,.92); border:1px solid rgba(255,255,255,.24); background:rgba(255,255,255,.07);
}
.fineprint{ font-size:.76rem; color:var(--muted); line-height:1.5; margin:0; }
.hero .fineprint{ color:rgba(255,255,255,.6); }

.hero-card{
  border-radius:var(--radius-lg); overflow:hidden; background:rgba(255,255,255,.07);
  border:1px solid rgba(255,255,255,.20); backdrop-filter:blur(14px); box-shadow:var(--shadow-lg);
}
.hero-card-art{
  height:180px; position:relative;
  background:
    radial-gradient(circle at 22% 78%, rgba(200,162,74,.9) 0 6%, transparent 6.5%),
    radial-gradient(circle at 70% 30%, rgba(255,255,255,.28) 0 12%, transparent 12.5%),
    linear-gradient(160deg, #1c7a5c 0%, #0f4c3a 45%, #08301f 100%);
}
.hero-card-art::after{
  content:""; position:absolute; inset:auto 0 0 0; height:44%;
  background:
    repeating-linear-gradient(90deg, rgba(255,255,255,.16) 0 1px, transparent 1px 34px),
    linear-gradient(180deg, transparent, rgba(4,32,22,.65));
}
.hero-card-body{ padding:1.25rem 1.35rem 1.4rem; }
.stat-row{
  display:grid; grid-template-columns:repeat(3,1fr); gap:.75rem; padding-bottom:1rem;
  border-bottom:1px solid rgba(255,255,255,.16); margin-bottom:1rem;
}
.stat{ display:flex; flex-direction:column; }
.stat-num{ font-family:var(--font-display); font-size:1.5rem; color:var(--gold); line-height:1; }
.stat-label{ font-size:.7rem; color:rgba(255,255,255,.72); margin-top:.3rem; }
.kv{ margin:0; display:grid; gap:.45rem; }
.kv > div{ display:flex; justify-content:space-between; gap:1rem; font-size:.83rem; }
.kv dt{ color:rgba(255,255,255,.62); margin:0; }
.kv dd{ margin:0; font-weight:600; color:#fff; }

/* Trust strip */
.trust-strip{
  background:var(--emerald-900);
  border-top:1px solid rgba(255,255,255,.08);
  padding:.9rem 0;
}
.trust-strip-inner{
  display:flex; flex-wrap:wrap; align-items:center; justify-content:center;
  gap:1rem 2rem; font-size:.78rem; color:rgba(255,255,255,.72);
}
.trust-item{ display:inline-flex; align-items:center; gap:.45rem; }
.trust-item svg{ width:14px; height:14px; color:var(--gold); flex-shrink:0; }

/* Sections */
.section{ padding:clamp(3rem,6vw,5rem) 0; }
.section-alt{ background:linear-gradient(180deg, var(--sand) 0%, #f7f1e6 100%); border-block:1px solid rgba(200,162,74,.18); }
.section-head{ max-width:70ch; margin-bottom:clamp(1.8rem,3.5vw,2.8rem); }
.section-sub{ color:var(--muted); font-size:1.02rem; margin:0; }
.note{ font-size:.8rem; color:var(--muted); line-height:1.6; }
.note-inline{ margin-top:1.6rem; padding:.9rem 1.1rem; border-left:3px solid var(--gold); background:rgba(200,162,74,.09); border-radius:0 10px 10px 0; }

/* Location */
.loc-grid{ display:grid; grid-template-columns:repeat(auto-fit, minmax(215px,1fr)); gap:1rem; }
.loc-card{
  padding:1.35rem 1.25rem; border-radius:var(--radius); background:var(--white);
  border:1px solid var(--line); box-shadow:var(--shadow); transition:transform .2s ease, box-shadow .2s ease;
}
.loc-card:hover{ transform:translateY(-3px); box-shadow:var(--shadow-lg); }
.loc-card--star{ background:linear-gradient(160deg, var(--emerald-800), var(--emerald-900)); border-color:transparent; color:#fff; }
.loc-card--star h3{ color:#fff; }
.loc-card--star .loc-dist{ color:var(--gold); }
.loc-card--star .loc-note{ color:rgba(255,255,255,.72); }
.loc-icon{ font-size:1.5rem; display:block; margin-bottom:.5rem; }
.loc-card h3{ font-size:1.02rem; margin-bottom:.3rem; }
.loc-dist{ margin:0 0 .25rem; font-family:var(--font-display); font-size:1.25rem; color:var(--emerald-700); }
.loc-note{ margin:0; font-size:.82rem; color:var(--muted); }

/* Features */
.feature-grid{ display:grid; grid-template-columns:repeat(auto-fit, minmax(260px,1fr)); gap:1.1rem; }
.feature{ padding:1.5rem 1.35rem; border-radius:var(--radius); background:var(--white); border:1px solid var(--line); box-shadow:var(--shadow); }
.feature-icon{
  display:grid; place-items:center; width:46px; height:46px; margin-bottom:.9rem;
  border-radius:14px; font-size:1.25rem; background:var(--emerald-100); border:1px solid rgba(15,76,58,.12);
}
.feature h3{ font-size:1.05rem; margin-bottom:.4rem; }
.feature p{ margin:0; font-size:.9rem; color:var(--muted); line-height:1.6; }
.amenities{ margin-top:2.2rem; }
.amenities-title{
  font-family:var(--font-body); font-size:.8rem; font-weight:700; letter-spacing:.14em;
  text-transform:uppercase; color:var(--emerald-700); margin-bottom:.9rem;
}
.chip-list{ display:flex; flex-wrap:wrap; gap:.55rem; list-style:none; margin:0; padding:0; }
.chip-list li{
  padding:.5rem 1rem; font-size:.85rem; font-weight:500; background:var(--white);
  border:1px solid var(--line); border-radius:999px; box-shadow:0 2px 8px -4px rgba(10,53,39,.2);
}

/* Layout callout */
.layout-callout{
  display:grid; grid-template-columns:minmax(0,.85fr) minmax(0,1.15fr);
  gap:clamp(1.5rem,4vw,3rem); align-items:center; margin-top:2.6rem;
  padding:clamp(1.4rem,3vw,2rem); border-radius:var(--radius-lg);
  background:var(--white); border:1px solid var(--line); box-shadow:var(--shadow-lg);
}
.layout-callout-map{
  position:relative; aspect-ratio:4/3; border-radius:var(--radius); overflow:hidden;
  background:linear-gradient(160deg,#e9f2ee,#d7e8e0); border:1px solid rgba(15,76,58,.18);
  display:grid; place-items:center; padding:14px;
}
.map-blocks{ display:grid; grid-template-columns:repeat(5,1fr); gap:7px; width:100%; height:100%; }
.map-blocks span{ border-radius:4px; background:linear-gradient(150deg,#bfe0d2,#a3d0bd); border:1px solid rgba(15,76,58,.18); }
.map-blocks span:nth-child(3n){ background:linear-gradient(150deg,#f0dfb8,#e4c98a); }
.map-blocks span:nth-child(7n){ background:linear-gradient(150deg,#cfe6da,#b6d8c8); }
.map-tag{
  position:absolute; left:12px; bottom:12px; padding:.3rem .7rem;
  font-size:.72rem; font-weight:700; letter-spacing:.06em; color:#fff;
  background:var(--emerald-800); border-radius:999px;
}
.layout-callout-body h3{ margin-bottom:.9rem; }
.tick-list{ list-style:none; margin:0 0 1.2rem; padding:0; display:grid; gap:.5rem; }
.tick-list li{ position:relative; padding-left:1.6rem; font-size:.92rem; color:var(--muted); }
.tick-list li::before{
  content:"✓"; position:absolute; left:0; top:0; width:1.15rem; height:1.15rem;
  display:grid; place-items:center; font-size:.7rem; font-weight:700;
  color:var(--emerald-800); background:var(--emerald-100); border-radius:50%;
}
.tick-list--lg li{ font-size:.95rem; }
.tick-list--lg strong{ color:var(--ink); }
.layout-callout-actions{ display:flex; flex-wrap:wrap; gap:.6rem; margin-bottom:.8rem; }

/* Rates */
.rates-grid{ display:grid; grid-template-columns:minmax(0,1.25fr) minmax(0,.95fr); gap:clamp(1.5rem,4vw,2.5rem); align-items:start; }
.table-wrap{ overflow-x:auto; border-radius:var(--radius); border:1px solid var(--line); background:var(--white); box-shadow:var(--shadow); }
.rate-table{ width:100%; border-collapse:collapse; font-size:.92rem; min-width:420px; }
.rate-table thead th{
  text-align:left; padding:.85rem 1.1rem; font-family:var(--font-body);
  font-size:.72rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
  color:#fff; background:var(--emerald-800); white-space:nowrap;
}
.rate-table tbody th, .rate-table tbody td{ padding:.85rem 1.1rem; border-top:1px solid var(--line); text-align:left; }
.rate-table tbody th{ font-weight:600; color:var(--ink); }
.rate-table tbody td{ color:var(--emerald-800); font-weight:700; white-space:nowrap; }
.rate-table tbody tr:nth-child(even){ background:rgba(243,236,223,.45); }
.rate-table tbody tr:first-child th, .rate-table tbody tr:first-child td{ color:var(--emerald-900); }
.table-wrap .note{ padding:1rem 1.1rem 1.2rem; margin:0; border-top:1px solid var(--line); }

/* Calculator */
.calculator{
  padding:clamp(1.4rem,3vw,1.9rem); border-radius:var(--radius-lg);
  background:linear-gradient(165deg, var(--emerald-800), var(--emerald-900));
  color:#fff; box-shadow:var(--shadow-lg);
}
.calculator h3{ color:#fff; margin-bottom:.3rem; }
.calc-lead{ font-size:.88rem; color:rgba(255,255,255,.7); margin-bottom:1.4rem; }
.field-label{
  display:block; font-size:.78rem; font-weight:700; letter-spacing:.06em;
  text-transform:uppercase; color:var(--gold); margin:0 0 .55rem;
}
.calculator input[type="range"]{
  width:100%; -webkit-appearance:none; appearance:none; height:6px;
  border-radius:999px; background:rgba(255,255,255,.22); outline:none;
}
.calculator input[type="range"]::-webkit-slider-thumb{
  -webkit-appearance:none; appearance:none; width:22px; height:22px; border-radius:50%;
  background:var(--gold); border:3px solid var(--emerald-900); cursor:pointer; box-shadow:0 2px 8px rgba(0,0,0,.35);
}
.calculator input[type="range"]::-moz-range-thumb{
  width:20px; height:20px; border-radius:50%; background:var(--gold);
  border:3px solid var(--emerald-900); cursor:pointer;
}
.range-row{ display:flex; align-items:center; gap:.7rem; margin:.7rem 0 1.3rem; font-size:.76rem; color:rgba(255,255,255,.6); }
.range-row input{
  flex:1; min-width:0; padding:.6rem .8rem; font-family:var(--font-body);
  font-size:1rem; font-weight:700; text-align:center; color:#fff;
  background:rgba(255,255,255,.10); border:1px solid rgba(255,255,255,.28); border-radius:10px;
}
.range-row input:focus{ outline:2px solid var(--gold); outline-offset:2px; }
.calculator select{
  width:100%; padding:.8rem .9rem; margin-bottom:1.3rem; font-family:var(--font-body);
  font-size:.92rem; color:#fff; background:rgba(255,255,255,.10);
  border:1px solid rgba(255,255,255,.28); border-radius:10px;
}
.calculator select option{ color:var(--ink); background:#fff; }
.calc-out{
  margin:0 0 1.3rem; padding:1rem 1.1rem; border-radius:14px;
  background:rgba(255,255,255,.07); border:1px solid rgba(255,255,255,.16); display:grid; gap:.55rem;
}
.calc-out > div{ display:flex; justify-content:space-between; gap:1rem; font-size:.88rem; }
.calc-out dt{ color:rgba(255,255,255,.7); margin:0; }
.calc-out dd{ margin:0; font-weight:700; }
.calc-total{ padding-top:.65rem; border-top:1px dashed rgba(255,255,255,.28); font-size:1rem !important; }
.calc-total dd{ color:var(--gold); font-size:1.2rem; font-family:var(--font-display); }
.calc-actions{ display:grid; gap:.6rem; }
.calculator .btn-whatsapp{ background:var(--wa); color:var(--wa-ink); font-weight:700; }
.calculator .btn-whatsapp:hover{ background:var(--wa-dark); color:var(--wa-ink); }
.calculator .btn-outline{ background:rgba(255,255,255,.06); border-color:rgba(255,255,255,.28); color:#fff; }
.calculator .btn-outline:hover{ background:rgba(255,255,255,.14); color:#fff; }
.calculator .fineprint{ color:rgba(255,255,255,.55); margin-top:.8rem; }

/* Projects */
.filters{ display:flex; flex-wrap:wrap; gap:.5rem; margin-bottom:1.5rem; }
.filter{
  padding:.55rem 1.1rem; font-family:var(--font-body); font-size:.84rem; font-weight:600;
  color:var(--emerald-800); background:var(--white); border:1px solid var(--line);
  border-radius:999px; cursor:pointer; transition:all .18s ease;
}
.filter:hover{ background:var(--emerald-100); }
.filter.is-active{ background:var(--emerald-800); border-color:var(--emerald-800); color:#fff; }
.project-grid{ display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:1rem; }
.project-card{
  display:flex; flex-direction:column; padding:1.35rem 1.25rem; border-radius:var(--radius);
  background:var(--white); border:1px solid var(--line); box-shadow:var(--shadow);
  transition:transform .2s ease, box-shadow .2s ease;
}
.project-card:hover{ transform:translateY(-3px); box-shadow:var(--shadow-lg); }
.project-card[hidden]{ display:none; }
.project-card h3{ font-size:1.02rem; margin-bottom:.4rem; }
.project-loc{ font-size:.8rem; color:var(--muted); margin-bottom:.7rem; }
.project-rate{ font-size:.9rem; margin-bottom:.2rem; color:var(--emerald-800); }
.project-rate strong{ font-family:var(--font-display); font-size:1.2rem; }
.project-extra{ font-size:.76rem; color:var(--muted); margin-bottom:1rem; flex:1; }
.project-actions{ display:flex; gap:.4rem; flex-wrap:wrap; }
.project-actions .btn{ flex:1; min-width:100px; }

/* Lead / Form */
.lead-grid{ display:grid; grid-template-columns:minmax(0,1fr) minmax(0,1fr); gap:clamp(2rem,5vw,4rem); align-items:start; }
.advisor{
  display:flex; align-items:center; gap:1rem; margin:1.4rem 0 1.6rem;
  padding:1rem 1.1rem; border-radius:var(--radius); background:var(--white);
  border:1px solid var(--line); box-shadow:var(--shadow);
}
.advisor-avatar{
  display:grid; place-items:center; width:56px; height:56px; flex:0 0 56px; border-radius:50%;
  font-family:var(--font-display); font-size:1.3rem; font-weight:700; color:var(--gold);
  background:linear-gradient(145deg, var(--emerald-700), var(--emerald-900));
}
.advisor-name{ font-weight:700; margin:0; color:var(--ink); }
.advisor-role{ font-size:.8rem; color:var(--muted); margin:0; line-height:1.5; }
.project-by{ font-size:.85rem; color:var(--muted); margin-top:1.4rem; }
.advisor-contacts{ display:flex; flex-wrap:wrap; gap:.6rem; margin-top:.6rem; }
.advisor-contacts a{
  display:inline-flex; align-items:center; gap:.4rem;
  padding:.55rem 1rem; border-radius:999px; font-size:.88rem; font-weight:600;
}
.advisor-contacts .contact-tel{ background:var(--emerald-100); color:var(--emerald-800); }
.advisor-contacts .contact-tel:hover{ background:#d0e6db; text-decoration:none; }
.advisor-contacts .contact-wa{ background:var(--wa); color:var(--wa-ink); }
.advisor-contacts .contact-wa:hover{ background:var(--wa-dark); text-decoration:none; }
.advisor-contacts svg{ width:16px; height:16px; }

.lead-card{
  padding:clamp(1.4rem,3vw,2rem); border-radius:var(--radius-lg);
  background:var(--white); border:1px solid var(--line); box-shadow:var(--shadow-lg);
}
.lead-card h3{ margin-bottom:.2rem; }
.lead-card .tick-list{ margin-bottom:1.4rem; }
.wa-quick{
  display:flex; align-items:center; gap:.7rem;
  margin-bottom:1.2rem; padding:.85rem 1rem; border-radius:14px;
  background:#e6f9ee; border:1px solid rgba(37,211,102,.35);
}
.wa-quick-icon{
  display:grid; place-items:center; width:38px; height:38px; flex:0 0 38px;
  border-radius:50%; background:var(--wa); color:#fff;
}
.wa-quick-icon svg{ width:20px; height:20px; }
.wa-quick-text{ font-size:.82rem; color:#0b5136; line-height:1.4; }
.wa-quick-text strong{ display:block; color:#083d29; font-size:.9rem; }
.wa-quick a{ font-weight:700; color:#0b5136; text-decoration:underline; }

.field{ margin-bottom:1rem; }
.field-row{ display:grid; grid-template-columns:1fr 1fr; gap:.9rem; }
.field label{ display:block; font-size:.8rem; font-weight:600; margin-bottom:.4rem; color:var(--ink); }
.field label span{ color:#c0392b; }
.field input, .field select, .field textarea{
  width:100%; padding:.75rem .9rem; font-family:var(--font-body); font-size:.92rem;
  color:var(--ink); background:var(--ivory); border:1px solid var(--line); border-radius:10px;
  transition:border-color .18s ease, box-shadow .18s ease;
}
.field input:focus, .field select:focus, .field textarea:focus{
  outline:none; border-color:var(--emerald-700); box-shadow:0 0 0 3px rgba(21,99,75,.14);
}
.field textarea{ resize:vertical; min-height:80px; }
.phone-field{ display:flex; }
.phone-prefix{
  display:grid; place-items:center; padding:0 .8rem; font-size:.9rem; font-weight:600;
  color:var(--muted); background:var(--sand); border:1px solid var(--line);
  border-right:none; border-radius:10px 0 0 10px;
}
.phone-field input{ border-radius:0 10px 10px 0; }
.error{ margin:.35rem 0 0; font-size:.78rem; font-weight:600; color:#c0392b; min-height:0; }
.error:empty{ display:none; }
.field.has-error input, .field.has-error select{ border-color:#c0392b; }
.privacy{ margin-top:.7rem; text-align:center; }
.form-success{ text-align:center; padding:.5rem 0; }
.success-title{ font-family:var(--font-display); font-size:1.4rem; color:var(--emerald-800); margin-bottom:.4rem; }
.form-success .btn{ margin-top:.6rem; }
.form-success .btn+.btn{ margin-top:.5rem; }

/* FAQ */
.faq-list{ display:grid; gap:.7rem; max-width:860px; }
.faq{
  border-radius:14px; background:var(--white); border:1px solid var(--line);
  box-shadow:0 4px 14px -8px rgba(10,53,39,.24); overflow:hidden;
}
.faq summary{
  padding:1rem 1.2rem; font-size:.95rem; font-weight:600; color:var(--ink);
  cursor:pointer; list-style:none; display:flex; align-items:center; justify-content:space-between; gap:1rem;
}
.faq summary::-webkit-details-marker{ display:none; }
.faq summary::after{ content:"+"; font-size:1.25rem; font-weight:400; line-height:1; color:var(--emerald-700); transition:transform .22s ease; }
.faq[open] summary::after{ transform:rotate(45deg); }
.faq[open] summary{ color:var(--emerald-800); }
.faq p{ margin:0; padding:0 1.2rem 1.15rem; font-size:.9rem; color:var(--muted); line-height:1.7; }

/* Footer */
.site-footer{ padding:clamp(2.5rem,5vw,3.5rem) 0 1.5rem; color:rgba(255,255,255,.72); background:linear-gradient(160deg, var(--emerald-900), #06251a); }
.footer-grid{ display:grid; grid-template-columns:minmax(0,1.4fr) minmax(0,.6fr); gap:2rem; padding-bottom:2rem; border-bottom:1px solid rgba(255,255,255,.14); }
.footer-brand{ font-family:var(--font-display); font-size:1.5rem; letter-spacing:.14em; color:#fff; margin:0; }
.footer-sub{ font-size:.78rem; color:var(--gold); margin:.1rem 0 1rem; letter-spacing:.05em; }
.footer-addr{ font-size:.85rem; line-height:1.8; margin:0 0 1rem; }
.footer-addr a{ color:var(--gold); }
.footer-wa{ display:inline-flex; align-items:center; gap:.5rem; padding:.6rem 1.1rem; border-radius:999px; background:var(--wa); color:var(--wa-ink); font-weight:700; font-size:.85rem; }
.footer-wa:hover{ background:var(--wa-dark); text-decoration:none; color:var(--wa-ink); }
.footer-wa svg{ width:16px; height:16px; }
.footer-nav{ display:grid; gap:.5rem; align-content:start; }
.footer-nav a{ font-size:.87rem; color:rgba(255,255,255,.78); }
.footer-nav a:hover{ color:var(--gold); text-decoration:none; }
.footer-legal{ padding-top:1.4rem; font-size:.74rem; line-height:1.7; color:rgba(255,255,255,.5); }
.footer-legal p{ margin:0 0 .6rem; }

/* ============================================================
   WhatsApp Floating Action Button
   ============================================================ */
.wa-fab{
  position:fixed; right:22px; bottom:22px; z-index:80;
  width:62px; height:62px; border-radius:50%;
  background:linear-gradient(150deg, #31e07a, var(--wa) 55%, #1aa64e);
  display:grid; place-items:center; color:#fff;
  box-shadow:0 14px 32px -10px rgba(37,211,102,.6), 0 4px 14px -6px rgba(10,53,39,.4);
  text-decoration:none;
  transition:transform .2s ease;
  animation:wa-pulse 2.6s infinite;
}
.wa-fab:hover{ transform:scale(1.07); text-decoration:none; color:#fff; }
.wa-fab:active{ transform:scale(.97); }
.wa-fab svg{ width:34px; height:34px; filter:drop-shadow(0 1px 1px rgba(0,0,0,.15)); }

@keyframes wa-pulse{
  0%   { box-shadow:0 14px 32px -10px rgba(37,211,102,.6), 0 0 0 0 rgba(37,211,102,.55); }
  70%  { box-shadow:0 14px 32px -10px rgba(37,211,102,.6), 0 0 0 20px rgba(37,211,102,0); }
  100% { box-shadow:0 14px 32px -10px rgba(37,211,102,.6), 0 0 0 0 rgba(37,211,102,0); }
}

.wa-fab-tip{
  position:absolute; right:74px; top:50%;
  transform:translateY(-50%) translateX(8px);
  padding:.5rem .9rem; border-radius:10px;
  background:var(--ink); color:#fff;
  font-size:.78rem; font-weight:600; white-space:nowrap;
  opacity:0; pointer-events:none;
  transition:opacity .22s ease, transform .22s ease;
}
.wa-fab-tip::after{
  content:""; position:absolute; left:100%; top:50%; transform:translateY(-50%);
  border:6px solid transparent; border-left-color:var(--ink);
}
.wa-fab:hover .wa-fab-tip,
.wa-fab:focus-visible .wa-fab-tip{
  opacity:1; transform:translateY(-50%) translateX(0);
}
.wa-fab-badge{
  position:absolute; top:-2px; right:-2px;
  min-width:20px; height:20px; padding:0 5px;
  display:grid; place-items:center;
  border-radius:10px; background:#ef4444; color:#fff;
  font-size:.66rem; font-weight:800; letter-spacing:.02em;
  border:2px solid var(--ivory);
}

/* Mobile CTA */
.mobile-cta{
  display:none; position:fixed; left:0; right:0; bottom:0; z-index:70; gap:.6rem;
  padding:.7rem .9rem calc(.7rem + env(safe-area-inset-bottom));
  background:rgba(251,248,242,.96); backdrop-filter:blur(12px);
  border-top:1px solid var(--line); box-shadow:0 -8px 24px -16px rgba(10,53,39,.4);
}
.mobile-cta .btn{ flex:1; padding:.8rem 1rem; font-size:.88rem; }
.mobile-cta .btn-ghost{ background:var(--white); border-color:var(--line); color:var(--emerald-800); }

/* ============================================================
   Promo Modal Banner (Newly Added)
   ============================================================ */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.65);
  backdrop-filter: blur(4px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
}
.modal-overlay.active {
  opacity: 1;
  pointer-events: auto;
}
.modal-content {
  background: #fff;
  width: 100%;
  max-width: 900px;
  border-radius: 20px;
  overflow: hidden;
  position: relative;
  display: flex;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  transform: translateY(20px);
  transition: transform 0.3s ease;
}
.modal-overlay.active .modal-content {
  transform: translateY(0);
}
.modal-close {
  position: absolute;
  top: 15px;
  right: 15px;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: rgba(10, 53, 39, 0.9);
  color: #fff;
  border: none;
  cursor: pointer;
  display: grid;
  place-items: center;
  z-index: 10;
  font-size: 1.2rem;
  transition: background 0.2s;
}
.modal-close:hover {
  background: var(--emerald-900);
}

/* Left Side */
.modal-left {
  width: 50%;
  background: linear-gradient(rgba(0,0,0,0.2), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80') center/cover;
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 40px 30px;
  color: #fff;
}
.modal-left-text h2 {
  font-family: var(--font-display);
  font-size: 2.5rem;
  margin: 0;
  letter-spacing: 0.1em;
  color: #fff;
}
.modal-left-text p {
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.15em;
  margin: 5px 0 15px;
  color: var(--gold);
}
.modal-left-text h3 {
  font-family: var(--font-display);
  font-size: 1.3rem;
  font-style: italic;
  margin: 0;
  color: #fff;
}
.modal-left-badges {
  background: rgba(10, 53, 39, 0.9);
  border-radius: 12px;
  padding: 15px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-size: 0.8rem;
  backdrop-filter: blur(4px);
}
.modal-left-badge-item {
  display: flex;
  align-items: center;
  gap: 10px;
}
.modal-left-badge-item svg {
  width: 18px;
  height: 18px;
  color: var(--gold);
  flex-shrink: 0;
}

/* Right Side */
.modal-right {
  width: 50%;
  padding: 40px;
  background: #fdfcf8;
  display: flex;
  flex-direction: column;
}
.offer-ribbon {
  background: #ffc107;
  color: #000;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 700;
  font-size: 0.9rem;
  align-self: flex-start;
  margin-bottom: 20px;
}
.offer-ribbon svg {
  width: 18px;
  height: 18px;
}
.modal-right h2 {
  font-family: var(--font-display);
  font-size: 2rem;
  color: var(--emerald-900);
  margin: 0 0 5px;
}
.modal-right p.subtitle {
  font-size: 0.95rem;
  color: var(--muted);
  margin: 0 0 25px;
}
.modal-form-group {
  position: relative;
  margin-bottom: 15px;
}
.modal-form-group svg {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  width: 18px;
  height: 18px;
  color: #888;
}
.modal-form-group input {
  width: 100%;
  padding: 14px 15px 14px 45px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-family: var(--font-body);
  font-size: 0.95rem;
  background: #fff;
  transition: border-color 0.2s;
}
.modal-form-group input:focus {
  outline: none;
  border-color: var(--emerald-700);
}
.modal-btn-wa {
  background: #0a7d40;
  color: #fff;
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
  transition: background 0.2s;
}
.modal-btn-wa:hover {
  background: #086533;
}
.modal-btn-wa .wa-icon-text {
  display: flex;
  align-items: center;
  gap: 10px;
}
.modal-divider {
  display: flex;
  align-items: center;
  text-align: center;
  margin: 20px 0;
  color: #888;
  font-size: 0.85rem;
  font-weight: 600;
}
.modal-divider::before,
.modal-divider::after {
  content: '';
  flex: 1;
  border-bottom: 1px solid #ddd;
}
.modal-divider::before { margin-right: 10px; }
.modal-divider::after { margin-left: 10px; }
.modal-btn-visit {
  background: #fff;
  color: var(--emerald-900);
  width: 100%;
  padding: 15px;
  border: 2px solid var(--emerald-900);
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  transition: background 0.2s, color 0.2s;
}
.modal-btn-visit:hover {
  background: var(--emerald-900);
  color: #fff;
}
.modal-trust {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 25px;
  font-size: 0.8rem;
  color: var(--muted);
  font-weight: 600;
}
.modal-trust span {
  display: flex;
  align-items: center;
  gap: 5px;
}
.modal-trust svg {
  width: 16px;
  height: 16px;
  color: var(--emerald-700);
}

/* Responsive */
@media (max-width: 1100px){
  .site-nav{ gap:1rem; }
  .site-nav a{ font-size:.85rem; }
}
@media (max-width: 900px){
  .nav-toggle{ display:flex; }
  .site-nav{
    position:fixed; inset:var(--header-h) 0 auto 0; flex-direction:column; align-items:stretch;
    gap:.2rem; padding:1rem 20px 1.5rem; background:var(--ivory);
    border-bottom:1px solid var(--line); box-shadow:var(--shadow-lg);
    transform:translateY(-12px); opacity:0; visibility:hidden; pointer-events:none;
    transition:opacity .22s ease, transform .22s ease, visibility .22s;
    max-height:calc(100vh - var(--header-h)); overflow-y:auto;
  }
  body.nav-open .site-nav{ transform:translateY(0); opacity:1; visibility:visible; pointer-events:auto; }
  .site-nav a{ padding:.8rem .5rem; font-size:.95rem; border-bottom:1px solid var(--line); }
  .site-nav a.btn{ margin-top:.8rem; border-bottom:none; justify-content:center; }
  .nav-phone{ border-bottom:1px solid var(--line) !important; }

  .nav-wa{
    width:100%; height:auto; justify-content:center; gap:.55rem;
    padding:.85rem 1rem; border-radius:10px;
    font-size:.95rem; margin-top:.4rem;
  }
  .nav-wa svg{ width:20px; height:20px; }
  .nav-wa-text{ display:inline; }

  .mobile-cta{ display:flex; }
  body{ padding-bottom:76px; }

  .wa-fab{ bottom:92px; right:16px; width:56px; height:56px; }
  .wa-fab svg{ width:30px; height:30px; }
  .wa-fab-tip{ display:none; }

  /* Modal Responsive */
  .modal-content {
    flex-direction: column;
    max-height: 90vh;
    overflow-y: auto;
  }
  .modal-left, .modal-right {
    width: 100%;
  }
  .modal-left {
    padding: 30px 20px;
    min-height: 250px;
  }
  .modal-right {
    padding: 30px 20px;
  }
}
@media (max-width: 1000px){
  .hero-grid{ grid-template-columns:1fr; }
  .hero-card{ max-width:520px; }
  .rates-grid, .lead-grid, .layout-callout{ grid-template-columns:1fr; }
  .layout-callout-map{ max-width:520px; }
}
@media (max-width:600px){
  .field-row{ grid-template-columns:1fr; }
  .footer-grid{ grid-template-columns:1fr; }
  .hero-actions .btn{ width:100%; }
  .stat-row{ gap:.5rem; }
  .stat-num{ font-size:1.25rem; }
  .rate-table{ font-size:.84rem; }
  .rate-table thead th, .rate-table tbody th, .rate-table tbody td{ padding:.7rem .8rem; }
  .project-actions .btn{ min-width:100%; }
  .modal-left-text h2 { font-size: 2rem; }
  .modal-right h2 { font-size: 1.5rem; }
}
@media (prefers-reduced-motion:reduce){
  *{ animation-duration:.001ms !important; transition-duration:.001ms !important; }
  html{ scroll-behavior:auto; }
  .wa-fab{ animation:none; }
}
</style>
</head>
<body>

<!-- SVG sprite (hidden) — WhatsApp logo reused everywhere -->
<svg xmlns="http://www.w3.org/2000/svg" style="position:absolute;width:0;height:0;overflow:hidden" aria-hidden="true">
  <symbol id="i-wa" viewBox="0 0 24 24">
    <path fill="currentColor" d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </symbol>
  <symbol id="i-phone" viewBox="0 0 24 24">
    <path fill="currentColor" d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.02-.24 11.36 11.36 0 003.56.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1 11.36 11.36 0 00.57 3.56 1 1 0 01-.25 1.02z"/>
  </symbol>
</svg>

<header class="site-header" id="top">
  <div class="container header-inner">
    <a href="#top" class="brand" aria-label="VIONNA by Mahalaxmi Infra">
      <span class="brand-mark">V</span>
      <span class="brand-text">
        <strong>VIONNA</strong>
        <small>Mahalaxmi Nagar 50 • by Mahalaxmi Infra</small>
      </span>
    </a>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle navigation" aria-expanded="false" aria-controls="siteNav">
      <span></span><span></span><span></span>
    </button>
    <nav class="site-nav" id="siteNav">
      <a href="#location">Location</a>
      <a href="#why-vionna">Amenities</a>
      <a href="#rates">Rates &amp; Calculator</a>
      <a href="#projects">Other Projects</a>
      <a href="#faq">FAQ</a>
      <a href="tel:+919370453127" class="nav-phone">
        <svg aria-hidden="true"><use href="#i-phone"/></svg>
        +91 9370453127
      </a>
      <a href="#" class="nav-wa" data-wa data-wa-text="Hi Akash, I'm interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list." target="_blank" rel="noopener" aria-label="Chat on WhatsApp">
        <svg aria-hidden="true"><use href="#i-wa"/></svg>
        <span class="nav-wa-text">Chat on WhatsApp</span>
      </a>
      <a href="#lead" class="btn btn-primary btn-sm js-enquire" data-project="VIONNA – Mahalaxmi Nagar 50">Send Enquiry</a>
    </nav>
  </div>
</header>

<main>
  <!-- HERO -->
  <section class="hero">
    <div class="container hero-grid">
      <div class="hero-copy">
        <p class="eyebrow"><span class="pulse"></span> Pre-Launch • Priority Allotment</p>
        <h1>VIONNA<span class="h1-sub">Mahalaxmi Nagar 50</span></h1>
        <p class="hero-lead">
          Samruddhi Circle के बगल में <strong>93 एकड़ का Bali-inspired township</strong> —
          NMRDA approved layout, 1,200–5,000 sq.ft. residential &amp; commercial plots.
        </p>
        <p class="hero-price">Starts from <strong>₹4,025</strong><span>/sq.ft*</span></p>
        <div class="hero-actions">
          <a href="#lead" class="btn btn-primary js-enquire" data-project="VIONNA – Mahalaxmi Nagar 50">📩 Send Enquiry</a>
          <a href="#" class="btn btn-whatsapp" data-wa data-wa-text="Hi Akash, I'm interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list." target="_blank" rel="noopener">
            <svg aria-hidden="true"><use href="#i-wa"/></svg>
            Chat on WhatsApp
          </a>
        </div>
        <a href="#rates" class="hero-sub-link">View rates &amp; budget calculator →</a>
        <ul class="hero-badges">
          <li>NMRDA Approved</li><li>907 Plots</li><li>24 m Roads</li><li>50+ Amenities</li>
        </ul>
        <p class="fineprint">*Indicative pre-launch rate as per Mahalaxmi Infra rate list dated 30 Nov 2026. Charges extra.</p>
      </div>

      <aside class="hero-card" aria-label="Project at a glance">
        <div class="hero-card-art" role="img" aria-label="Illustrative Bali-inspired township render"></div>
        <div class="hero-card-body">
          <div class="stat-row">
            <div class="stat"><span class="stat-num">93</span><span class="stat-label">Acres township*</span></div>
            <div class="stat"><span class="stat-num">907</span><span class="stat-label">Plots</span></div>
            <div class="stat"><span class="stat-num">~30k</span><span class="stat-label">m² open space</span></div>
          </div>
          <dl class="kv">
            <div><dt>Layout No.</dt><dd>NMRDA-26-72188</dd></div>
            <div><dt>Zone</dt><dd>Residential (R1)</dd></div>
            <div><dt>Location</dt><dd>Mouza Shivmadka</dd></div>
          </dl>
        </div>
      </aside>
    </div>
  </section>

  <!-- TRUST STRIP -->
  <div class="trust-strip">
    <div class="container trust-strip-inner">
      <span class="trust-item">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>
        NMRDA Approved Layout
      </span>
      <span class="trust-item">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>
        MahaRERA-ready documentation
      </span>
      <span class="trust-item">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>
        Home loan assistance
      </span>
      <span class="trust-item">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>
        A Tradition of Trust — Mahalaxmi Infra
      </span>
    </div>
  </div>

  <!-- LOCATION -->
  <section class="section" id="location">
    <div class="container">
      <header class="section-head">
        <p class="eyebrow eyebrow-dark">Location Advantage</p>
        <h2>Nagpur के Growth Corridor के बीचों-बीच</h2>
        <p class="section-sub">Mouza Shivmadka में, Samruddhi Mahamarg (ME-2) से सीधा जुड़ा हुआ और Orange City Logistics Park के ठीक सामने।</p>
      </header>
      <div class="loc-grid">
        <article class="loc-card loc-card--star">
          <span class="loc-icon">⭕</span><h3>Samruddhi Circle</h3>
          <p class="loc-dist">~0.6 km</p><p class="loc-note">Project के बिल्कुल बगल में</p>
        </article>
        <article class="loc-card loc-card--star">
          <span class="loc-icon">🏭</span><h3>Orange City Logistics Park</h3>
          <p class="loc-dist">ठीक सामने</p><p class="loc-note">ME-2 के उस पार</p>
        </article>
        <article class="loc-card">
          <span class="loc-icon">🏥</span><h3>AIIMS Nagpur</h3>
          <p class="loc-dist">~4 km</p><p class="loc-note">Healthcare hub</p>
        </article>
        <article class="loc-card">
          <span class="loc-icon">💼</span><h3>MIHAN SEZ</h3>
          <p class="loc-dist">~5 km</p><p class="loc-note">IT, aviation &amp; jobs hub</p>
        </article>
        <article class="loc-card">
          <span class="loc-icon">🚇</span><h3>Khapri Metro Station</h3>
          <p class="loc-dist">~6.5 km</p><p class="loc-note">Orange Line</p>
        </article>
        <article class="loc-card">
          <span class="loc-icon">✈️</span><h3>Nagpur Airport</h3>
          <p class="loc-dist">~10 km</p><p class="loc-note">Dr. Babasaheb Ambedkar Intl.</p>
        </article>
      </div>
      <p class="note note-inline">Distances approx., straight-line (aerial) from project centre, computed from OpenStreetMap coordinates. Road distance will be more.</p>
    </div>
  </section>

  <!-- WHY VIONNA -->
  <section class="section section-alt" id="why-vionna">
    <div class="container">
      <header class="section-head">
        <p class="eyebrow eyebrow-dark">Why VIONNA</p>
        <h2>सिर्फ plot नहीं, Bali-inspired lifestyle</h2>
        <p class="section-sub">Resort-style township with 50+ lifestyle amenities, approved layout and expressway connectivity.</p>
      </header>

      <div class="feature-grid">
        <article class="feature">
          <span class="feature-icon">🏊</span><h3>Club Savana</h3>
          <p>Covered swimming pool, gymnasium, restaurant, pavilion और waterfront boardwalk वाला flagship clubhouse.</p>
        </article>
        <article class="feature">
          <span class="feature-icon">🌴</span><h3>Hello Nagpur – from Bali</h3>
          <p>Resort-style, Bali-inspired theme township – 50+ lifestyle amenities के साथ.</p>
        </article>
        <article class="feature">
          <span class="feature-icon">📐</span><h3>NMRDA Approved Layout</h3>
          <p>Layout No. NMRDA-26-72188 • Mouza Shivmadka • Residential Zone (R1). Official layout map enquiry पर मिलेगा.</p>
        </article>
        <article class="feature">
          <span class="feature-icon">🛣️</span><h3>ME-2 Expressway Touch</h3>
          <p>Samruddhi Mahamarg के साथ-साथ; layout में entry/exit ramp और service road lanes planned.</p>
        </article>
        <article class="feature">
          <span class="feature-icon">🚗</span><h3>24 m चौड़ी सड़कें</h3>
          <p>24 m spine road और 24 m D.P. road, साथ में 15 m, 12 m और 9 m internal roads.</p>
        </article>
        <article class="feature">
          <span class="feature-icon">🌳</span><h3>~30,000 m² Open Spaces</h3>
          <p>NMRDA area statement के अनुसार 8 open spaces (OS-1 से OS-8) – कुल 29,992 m² proposed.</p>
        </article>
      </div>

      <div class="amenities">
        <h3 class="amenities-title">Club Savana &amp; Township Amenities</h3>
        <ul class="chip-list">
          <li>🏊 Swimming Pool</li><li>🏋️ Gym</li><li>🎉 Club &amp; Banquet</li>
          <li>🏓 Pickleball / Sports Courts</li><li>🏃 Jogging Track</li><li>🧘 Yoga &amp; Meditation</li>
          <li>☕ Café</li><li>🎭 Amphitheatre</li><li>🌳 Party Lawn</li>
          <li>🧒 Kids Play Zone</li><li>🌊 Waterfront</li>
        </ul>
      </div>

      <div class="layout-callout">
        <div class="layout-callout-map" role="img" aria-label="Illustrative NMRDA layout plan graphic">
          <div class="map-blocks" aria-hidden="true">
            <span></span><span></span><span></span><span></span><span></span>
            <span></span><span></span><span></span><span></span><span></span>
            <span></span><span></span><span></span><span></span><span></span>
            <span></span><span></span><span></span><span></span><span></span>
          </div>
          <span class="map-tag">NMRDA-26-72188</span>
        </div>
        <div class="layout-callout-body">
          <h3>Official NMRDA Layout — पूरा Layout खुद देखिए</h3>
          <ul class="tick-list">
            <li>NMRDA-26-72188</li>
            <li>Residential Zone R1</li>
            <li>KH.NO.42 enclave excluded</li>
          </ul>
          <div class="layout-callout-actions">
            <a href="#lead" class="btn btn-primary js-enquire" data-project="VIONNA – Mahalaxmi Nagar 50" data-comment="HD layout map भेजिए (NMRDA-26-72188)">📩 Enquiry भेजें</a>
            <a href="#" class="btn btn-whatsapp" data-wa data-wa-text="Hi Akash, please share the HD layout map (NMRDA-26-72188) and rate list for VIONNA – Mahalaxmi Nagar 50." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg>
              WhatsApp पर माँगें
            </a>
          </div>
          <p class="fineprint">Layout map is shared on enquiry. Not an offer or contract.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- RATES -->
  <section class="section" id="rates">
    <div class="container">
      <header class="section-head">
        <p class="eyebrow eyebrow-dark">Pre-Launch Rate List</p>
        <h2>Starts from ₹4,025/sq.ft*</h2>
        <p class="section-sub">*Indicative pre-launch rates, Mahalaxmi Infra rate list dated 30 Nov 2026. Rates and availability can change; confirm before booking.</p>
      </header>

      <div class="rates-grid">
        <div class="table-wrap">
          <table class="rate-table">
            <caption class="sr-only">VIONNA pre-launch plot rates by category</caption>
            <thead>
              <tr><th scope="col">Plot category</th><th scope="col">Rate / sq.ft.</th><th scope="col">1,200 sq.ft. base</th></tr>
            </thead>
            <tbody>
              <tr><th scope="row">Residential — Lowest</th><td>₹4,025</td><td>₹48,30,000</td></tr>
              <tr><th scope="row">Residential — Corner</th><td>₹4,075</td><td>₹48,90,000</td></tr>
              <tr><th scope="row">15 m Road</th><td>₹4,125</td><td>₹49,50,000</td></tr>
              <tr><th scope="row">15 m Road — Corner</th><td>₹4,175</td><td>₹50,10,000</td></tr>
              <tr><th scope="row">24 m Road</th><td>₹4,275</td><td>₹51,30,000</td></tr>
            </tbody>
          </table>
          <p class="note">
            Legal charges ₹14,400 • Corpus fund ₹65,000 (as per rate list).
            Stamp duty, registration &amp; other statutory charges as applicable.<br />
            <strong>Commercial plot rates available on enquiry.</strong>
          </p>
        </div>

        <div class="calculator" id="calculator">
          <h3>Plot Budget Calculator</h3>
          <p class="calc-lead">अपनी plot size चुनिए और estimate देखिए.</p>

          <label for="sizeRange" class="field-label">Plot size — <span id="calcSizeLabel">1,200 sq.ft.</span></label>
          <input type="range" id="sizeRange" min="1200" max="5000" step="50" value="1200" />
          <div class="range-row">
            <span>1,200</span>
            <input type="number" id="sizeInput" min="1200" max="5000" step="50" value="1200" inputmode="numeric" aria-label="Plot size in square feet" />
            <span>5,000</span>
          </div>

          <label for="category" class="field-label">Plot category</label>
          <select id="category">
            <option value="4025">Residential — Lowest (₹4,025)</option>
            <option value="4075">Residential — Corner (₹4,075)</option>
            <option value="4125">15 m Road (₹4,125)</option>
            <option value="4175">15 m Road — Corner (₹4,175)</option>
            <option value="4275">24 m Road (₹4,275)</option>
          </select>

          <dl class="calc-out">
            <div><dt>Applied rate</dt><dd id="outRate">₹4,025 / sq.ft.</dd></div>
            <div><dt>Plot value</dt><dd id="outBase">₹48,30,000</dd></div>
            <div><dt>Legal charges</dt><dd id="outLegal">₹14,400</dd></div>
            <div><dt>Corpus fund</dt><dd id="outCorpus">₹65,000</dd></div>
            <div class="calc-total"><dt>Estimated total</dt><dd id="outTotal">₹49,09,400</dd></div>
          </dl>

          <div class="calc-actions">
            <button type="button" class="btn btn-outline btn-block" id="calcUse">Use this estimate in enquiry →</button>
            <a href="#" class="btn btn-whatsapp btn-block" id="calcWa" data-wa target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg>
              WhatsApp पर estimate भेजें
            </a>
          </div>
          <p class="fineprint">Excludes stamp duty, registration &amp; other statutory charges. Indicative only.</p>
        </div>
      </div>

      <p class="note note-inline">⏳ अभी pre-launch phase चल रहा है. Corner और road-facing plots सबसे पहले book होते हैं — अपनी पसंद का plot पहले lock करें.</p>
    </div>
  </section>

  <!-- OTHER PROJECTS -->
  <section class="section section-alt" id="projects">
    <div class="container">
      <header class="section-head">
        <p class="eyebrow eyebrow-dark">Mahalaxmi Infra के और Projects</p>
        <h2>Budget या location अलग चाहिए?</h2>
        <p class="section-sub">Akash Jambhulkar से इन projects की भी पूरी जानकारी लें.</p>
      </header>

      <div class="filters" role="group" aria-label="Filter projects by starting rate">
        <button type="button" class="filter is-active" data-filter="all">All projects</button>
        <button type="button" class="filter" data-filter="under3000">Under ₹3,000</button>
        <button type="button" class="filter" data-filter="3000to4000">₹3,000 – ₹4,000</button>
        <button type="button" class="filter" data-filter="above4000">₹4,000 &amp; above</button>
      </div>

      <div class="project-grid" id="projectGrid">
        <article class="project-card" data-rate="2025">
          <h3>Mahalaxmi Nagar 52</h3>
          <p class="project-loc">📍 Mouja Dhamna, Hudkeshwar Road, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹2,025/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹12,900 (as per rate list)</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 52 – Mouja Dhamna">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 52 – Mouja Dhamna (Hudkeshwar Road)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="2125">
          <h3>Mahalaxmi Nagar 46 — Ganesh Nagari</h3>
          <p class="project-loc">📍 Highway touch, Umred Road · Mouja Pandurna, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹2,125/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹12,600 (as per rate list)</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 46 – Ganesh Nagari">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 46 – Ganesh Nagari (Umred Road)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="2375">
          <h3>Mahalaxmi Nagar 47</h3>
          <p class="project-loc">📍 Mouja Nanda, Koradi Road, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹2,375/sq.ft*</strong></p>
          <p class="project-extra">Corner ₹2,425 • Legal ₹14,000</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 47 – Mouja Nanda">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 47 – Mouja Nanda (Koradi Road)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="2500">
          <h3>Mahalaxmi Nagar 44 — Gowardhan Nagari</h3>
          <p class="project-loc">📍 Highway touch, Umred Road · Mouja Tarodi, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹2,500/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹12,600 (as per rate list)</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 44 – Gowardhan Nagari">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 44 – Gowardhan Nagari (Umred Road)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="3250">
          <h3>Mahalaxmi Nagar 54</h3>
          <p class="project-loc">📍 Mouja Bhilgaon, Kamptee Road, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹3,250/sq.ft*</strong></p>
          <p class="project-extra">Corner ₹3,300 • Legal ₹14,400</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 54 – Mouja Bhilgaon">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 54 – Mouja Bhilgaon (Kamptee Road)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="3475">
          <h3>Mahalaxmi Nagar 43</h3>
          <p class="project-loc">📍 Mouja Shankarpur, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹3,475/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹12,900 (as per rate list)</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 43 – Mouja Shankarpur">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 43 – Mouja Shankarpur." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="3585">
          <h3>Mahalaxmi Nagar 51 — Ayana</h3>
          <p class="project-loc">📍 Mouja Sumthana, Nr. D-Mart, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹3,585/sq.ft*</strong></p>
          <p class="project-extra">Corner ₹3,635 • Commercial ₹3,685 • Legal ₹14,400 • Corpus ₹65,000</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 51 – Ayana">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 51 – Ayana (Nr. D-Mart, Sumthana)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="4025">
          <h3>VIONNA — Mahalaxmi Nagar 50</h3>
          <p class="project-loc">📍 Mouza Shivmadka, beside Samruddhi Circle, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹4,025/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹14,400 • Corpus ₹65,000</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="VIONNA – Mahalaxmi Nagar 50">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, I'm interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="4200">
          <h3>Mahalaxmi Nagar 49</h3>
          <p class="project-loc">📍 Mouja Sondapar, Nr. NCI, Nagpur</p>
          <p class="project-rate">Starts from <strong>₹4,200/sq.ft*</strong></p>
          <p class="project-extra">Legal ₹14,400 • Corpus ₹30,000</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Mahalaxmi Nagar 49 – Mouja Sondapar">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Mahalaxmi Nagar 49 – Mouja Sondapar (Nr. NCI)." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
        <article class="project-card" data-rate="4500">
          <h3>Tattva Apas Flats</h3>
          <p class="project-loc">📍 Beltarodi, New Manish Nagar, Nagpur · 2 BHK &amp; 3 BHK</p>
          <p class="project-rate">Starts from <strong>₹4,500/sq.ft*</strong></p>
          <p class="project-extra">Apartment units</p>
          <div class="project-actions">
            <a href="#lead" class="btn btn-outline btn-sm js-enquire" data-project="Tattva Apas Flats (2BHK, 3BHK)">Enquiry</a>
            <a href="#" class="btn btn-whatsapp btn-sm" data-wa data-wa-text="Hi Akash, please share details for Tattva Apas Flats (2BHK / 3BHK), Beltarodi." target="_blank" rel="noopener">
              <svg aria-hidden="true"><use href="#i-wa"/></svg> WA
            </a>
          </div>
        </article>
      </div>

      <p class="note note-inline">*Indicative rates as per Mahalaxmi Infra rate list dated 30 Nov 2026 (lowest category shown). Rates and availability can change; confirm before booking. Stamp duty, registration &amp; other charges as applicable.</p>
    </div>
  </section>

  <!-- LEAD -->
  <section class="section" id="lead">
    <div class="container lead-grid">
      <div class="lead-intro">
        <p class="eyebrow eyebrow-dark">Your Advisor</p>
        <h2>Plot भी, Home Loan भी — एक ही जगह</h2>
        <div class="advisor">
          <span class="advisor-avatar" aria-hidden="true">AJ</span>
          <div>
            <p class="advisor-name">Akash Jambhulkar</p>
            <p class="advisor-role">Financial Advisor &amp; Real Estate Consultant, Mahalaxmi Infra, Nagpur</p>
          </div>
        </div>
        <ul class="tick-list tick-list--lg">
          <li><strong>NMRDA Approved</strong> layout NMRDA-26-72188</li>
          <li><strong>Home Loan</strong> — loan process में पूरी assistance</li>
          <li><strong>Site Visit</strong> — आपके time पर arrange करेंगे</li>
          <li><strong>Transparent</strong> — official rate list &amp; layout map</li>
        </ul>
        <p class="project-by">Project by Mahalaxmi Infra — A Tradition of Trust</p>
        <div class="advisor-contacts">
          <a href="tel:+919370453127" class="contact-tel">
            <svg aria-hidden="true"><use href="#i-phone"/></svg>
            +91 9370453127
          </a>
          <a href="#" class="contact-wa" data-wa data-wa-text="Hi Akash, I'd like to discuss VIONNA – Mahalaxmi Nagar 50." target="_blank" rel="noopener">
            <svg aria-hidden="true"><use href="#i-wa"/></svg>
            WhatsApp
          </a>
        </div>
      </div>

      <div class="lead-card">
        <h3>Free Layout Map + Rate List पाएं</h3>
        <p class="fineprint">100% Free • No Spam</p>

        <div class="wa-quick">
          <span class="wa-quick-icon" aria-hidden="true">
            <svg><use href="#i-wa"/></svg>
          </span>
          <div class="wa-quick-text">
            <strong>Jaldi chahiye? WhatsApp करें</strong>
            Direct Akash se baat karein — turant reply.
            <br /><a href="#" data-wa data-wa-text="Hi Akash, please share VIONNA layout map & rate list on WhatsApp." target="_blank" rel="noopener">Chat on WhatsApp →</a>
          </div>
        </div>

        <ul class="tick-list">
          <li>Official NMRDA layout map (HD)</li>
          <li>Available plot sizes &amp; pre-launch rate</li>
          <li>Site visit हम arrange करेंगे</li>
        </ul>

        <form id="enquiryForm" novalidate>
          <div class="field">
            <label for="name">आपका नाम <span aria-hidden="true">*</span></label>
            <input type="text" id="name" name="name" autocomplete="name" required />
            <p class="error" id="nameError" role="alert"></p>
          </div>
          <div class="field">
            <label for="mobile">Mobile Number <span aria-hidden="true">*</span></label>
            <div class="phone-field">
              <span class="phone-prefix">+91</span>
              <input type="tel" id="mobile" name="mobile" inputmode="numeric" maxlength="10" autocomplete="tel-national" placeholder="10-digit number" required />
            </div>
            <p class="error" id="mobileError" role="alert"></p>
          </div>
          <div class="field-row">
            <div class="field">
              <label for="purpose">Plot किसके लिए?</label>
              <select id="purpose" name="purpose">
                <option value="घर बनाने के लिए">🏡 घर बनाने के लिए</option>
                <option value="Investment">📈 Investment</option>
              </select>
            </div>
            <div class="field">
              <label for="plotSize">Plot size</label>
              <select id="plotSize" name="plotSize">
                <option value="अभी तय नहीं">अभी तय नहीं</option>
                <option value="1,200 – 1,500 sq.ft.">1,200 – 1,500 sq.ft.</option>
                <option value="1,500 – 2,500 sq.ft.">1,500 – 2,500 sq.ft.</option>
                <option value="2,500 – 5,000 sq.ft.">2,500 – 5,000 sq.ft.</option>
                <option value="Commercial plot">Commercial plot</option>
              </select>
            </div>
          </div>
          <div class="field">
            <label for="project">Interested Project</label>
            <select id="project" name="project">
              <option>VIONNA – Mahalaxmi Nagar 50</option>
              <option>Mahalaxmi Nagar 43 – Mouja Shankarpur</option>
              <option>Mahalaxmi Nagar 44 – Gowardhan Nagari</option>
              <option>Mahalaxmi Nagar 46 – Ganesh Nagari</option>
              <option>Mahalaxmi Nagar 47 – Mouja Nanda</option>
              <option>Mahalaxmi Nagar 49 – Mouja Sondapar</option>
              <option>Mahalaxmi Nagar 51 – Ayana</option>
              <option>Mahalaxmi Nagar 52 – Mouja Dhamna</option>
              <option>Mahalaxmi Nagar 54 – Mouja Bhilgaon</option>
              <option>Tattva Apas Flats (2BHK, 3BHK)</option>
              <option>अभी तय नहीं – आप suggest करें</option>
            </select>
          </div>
          <div class="field">
            <label for="comments">Comments / आपका सवाल</label>
            <textarea id="comments" name="comments" rows="3"></textarea>
          </div>
          <button type="submit" class="btn btn-primary btn-block">Send Enquiry →</button>
          <p class="fineprint privacy">🔒 आपका number सिर्फ Akash Jambhulkar (Mahalaxmi Infra) के पास रहेगा.</p>
        </form>

        <div class="form-success" id="formSuccess" hidden>
          <p class="success-title">✅ धन्यवाद, <span id="successName">जी</span>!</p>
          <p>आपकी enquiry note हो गई है. Akash Jambhulkar जल्दी ही आपसे contact करेंगे.</p>
          <a class="btn btn-whatsapp btn-block" id="whatsappLink" href="#" target="_blank" rel="noopener">
            <svg aria-hidden="true"><use href="#i-wa"/></svg>
            WhatsApp पर भी भेजें (recommended)
          </a>
          <button type="button" class="btn btn-outline btn-block" id="resetForm">नई enquiry भेजें</button>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section class="section section-alt" id="faq">
    <div class="container">
      <header class="section-head">
        <p class="eyebrow eyebrow-dark">FAQ</p>
        <h2>VIONNA — अक्सर पूछे जाने वाले सवाल</h2>
      </header>
      <div class="faq-list">
        <details class="faq" open>
          <summary>VIONNA (Mahalaxmi Nagar 50) कहाँ है?</summary>
          <p>VIONNA – Mahalaxmi Nagar 50 by Mahalaxmi Infra, Mouza Shivmadka, Nagpur में Samruddhi Circle के बिल्कुल बगल में है. यह Samruddhi Mahamarg (ME-2) से जुड़ा है और Orange City Logistics Park के ठीक सामने है.</p>
        </details>
        <details class="faq">
          <summary>क्या VIONNA का layout NMRDA approved है?</summary>
          <p>हाँ. Layout No. <strong>NMRDA-26-72188</strong>, Mouza Shivmadka, Residential Zone (R1). Layout में KH.NO.42 enclave excluded है. Official layout map enquiry पर share किया जाता है.</p>
        </details>
        <details class="faq">
          <summary>VIONNA में plot का rate क्या है? Starts from कितना है?</summary>
          <p>Pre-launch indicative rate <strong>₹4,025/sq.ft.</strong> से शुरू होता है (Residential — Lowest). Corner और road-facing categories ₹4,075 से ₹4,275/sq.ft. तक हैं. इसके अलावा legal charges ₹14,400, corpus fund ₹65,000, तथा stamp duty व registration अलग से लागू हैं.</p>
        </details>
        <details class="faq">
          <summary>Plot sizes कितने हैं और कितने plots हैं?</summary>
          <p>Plots <strong>1,200 से 5,000 sq.ft.</strong> तक — residential और commercial दोनों. कुल <strong>907 plots</strong> planned हैं.</p>
        </details>
        <details class="faq">
          <summary>VIONNA township कितना बड़ा है?</summary>
          <p>Approx. <strong>93 acres</strong> (as per project brochure), जिसमें 8 open spaces (OS-1 से OS-8) — कुल <strong>29,992 m²</strong> proposed open space शामिल है.</p>
        </details>
        <details class="faq">
          <summary>VIONNA में कौन-कौन सी amenities हैं?</summary>
          <p>Club Savana (covered swimming pool, gymnasium, restaurant, pavilion, waterfront boardwalk) सहित 50+ amenities — pickleball व sports courts, jogging track, yoga &amp; meditation, café, amphitheatre, party lawn, kids play zone और waterfront. साथ में 24 m spine road, 24 m D.P. road तथा 15 m / 12 m / 9 m internal roads.</p>
        </details>
        <details class="faq">
          <summary>MIHAN, AIIMS, Metro और Airport से VIONNA कितनी दूर है?</summary>
          <p>Approx. straight-line (aerial) distances: AIIMS Nagpur ~4 km, MIHAN SEZ ~5 km, Khapri Metro Station ~6.5 km, Nagpur Airport ~10 km. Road distance इनसे ज़्यादा होगी.</p>
        </details>
        <details class="faq">
          <summary>क्या VIONNA plot के लिए home loan मिलेगा?</summary>
          <p>Home loan process में पूरी assistance दी जाती है. बैंक approval, eligibility और documents की जानकारी के लिए Akash Jambhulkar (+91 9370453127) से संपर्क करें.</p>
        </details>
        <details class="faq">
          <summary>Site visit और booking कैसे करें?</summary>
          <p>ऊपर दिया enquiry form भरें या +91 9370453127 पर call/WhatsApp करें. आपके convenient time पर site visit arrange की जाएगी और official rate list व layout map share किया जाएगा.</p>
        </details>
        <details class="faq">
          <summary>VIONNA के लिए किससे contact करें?</summary>
          <p><strong>Akash Jambhulkar</strong> — Financial Advisor &amp; Real Estate Consultant, Mahalaxmi Infra, Nagpur. Mobile: <a href="tel:+919370453127">+91 9370453127</a>. Project site: Mouza Shivmadka, beside Samruddhi Circle, Nagpur.</p>
        </details>
      </div>
    </div>
  </section>
</main>

<footer class="site-footer">
  <div class="container footer-grid">
    <div>
      <p class="footer-brand">VIONNA</p>
      <p class="footer-sub">Mahalaxmi Nagar 50 • by Mahalaxmi Infra</p>
      <p class="footer-addr">
        Akash Jambhulkar — Financial Advisor &amp; Real Estate Consultant<br />
        Mahalaxmi Infra, Nagpur, Maharashtra<br />
        Mobile: <a href="tel:+919370453127">+91 9370453127</a><br />
        Project site: Mouza Shivmadka, beside Samruddhi Circle, Nagpur
      </p>
      <a href="#" class="footer-wa" data-wa data-wa-text="Hi Akash, I'm interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list." target="_blank" rel="noopener">
        <svg aria-hidden="true"><use href="#i-wa"/></svg>
        Chat on WhatsApp
      </a>
    </div>
    <nav class="footer-nav" aria-label="Footer">
      <a href="#location">Location</a>
      <a href="#why-vionna">Amenities</a>
      <a href="#rates">Rates</a>
      <a href="#projects">Other Projects</a>
      <a href="#faq">FAQ</a>
      <a href="#lead">Send Enquiry</a>
    </nav>
  </div>
  <div class="container footer-legal">
    <p>*Rates are indicative pre-launch rates from the Mahalaxmi Infra rate list (30 Nov 2026) and are subject to change and availability. Township area of approx. 93 acres is as per project brochure. Images are artistic/3D representations; amenities as per developer plan. Distances are approximate straight-line distances. This page is for information only and is not an offer or contract.</p>
    <p>Map data © OpenStreetMap contributors. Imagery © Esri World Imagery.</p>
    <p>© 2026 Mahalaxmi Infra • VIONNA</p>
  </div>
</footer>

<!-- ==========================================
     PROMO MODAL BANNER (NEWLY ADDED)
     ========================================== -->
<div class="modal-overlay" id="promoModal">
  <div class="modal-content">
    <button class="modal-close" id="closeModal" aria-label="Close popup">&times;</button>
    
    <!-- Left Side (Image & Info) -->
    <div class="modal-left">
      <div class="modal-left-text">
        <h2>VIONNA</h2>
        <p>MAHALAXMI NAGAR 50</p>
        <h3>Live the Bali-Inspired Lifestyle</h3>
      </div>
      <div class="modal-left-badges">
        <div class="modal-left-badge-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
          <span>Samruddhi Circle, Nagpur</span>
        </div>
        <div class="modal-left-badge-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path></svg>
          <span>NMRDA Approved</span>
        </div>
        <div class="modal-left-badge-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><line x1="3" y1="9" x2="21" y2="9"></line><line x1="9" y1="21" x2="9" y2="9"></line></svg>
          <span>93-Acre Township</span>
        </div>
      </div>
    </div>

    <!-- Right Side (Form) -->
    <div class="modal-right">
      <div class="offer-ribbon">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M19 9h-4V3H9v6H5l7 7 7-7zm-14 9v2h18v-2H5z"/></svg>
        Limited Time Offer!
      </div>
      <h2>Get Exclusive Details</h2>
      <p class="subtitle">on VIONNA – Mahalaxmi Nagar 50</p>
      
      <form id="modalForm">
        <div class="modal-form-group">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
          <input type="text" id="modalName" placeholder="Your Name" required />
        </div>
        <div class="modal-form-group">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
          <input type="tel" id="modalPhone" placeholder="Mobile Number" required />
        </div>
        <div class="modal-form-group">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
          <input type="email" id="modalEmail" placeholder="Your Email (Optional)" />
        </div>
        
        <button type="submit" class="modal-btn-wa">
          <span class="wa-icon-text">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
            Send Enquiry on WhatsApp
          </span>
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"></polyline></svg>
        </button>
      </form>
      
      <div class="modal-divider">OR</div>
      
      <button type="button" class="modal-btn-visit" id="modalVisitBtn">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
        Book a Site Visit
      </button>
      
      <div class="modal-trust">
        <span>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path><polyline points="9 12 11 14 15 10"></polyline></svg>
          100% Trusted Project
        </span>
        <span>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
          Expert Assistance
        </span>
      </div>
    </div>
  </div>
</div>

<!-- Floating WhatsApp FAB -->
<a href="#" class="wa-fab" data-wa data-wa-text="Hi Akash, I'm interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list." target="_blank" rel="noopener" aria-label="Chat on WhatsApp">
  <svg aria-hidden="true"><use href="#i-wa"/></svg>
  <span class="wa-fab-tip">Chat on WhatsApp</span>
  <span class="wa-fab-badge" aria-hidden="true">1</span>
</a>

<!-- Mobile CTA -->
<div class="mobile-cta">
  <a href="tel:+919370453127" class="btn btn-ghost">📞 Call</a>
  <a href="#lead" class="btn btn-primary">📩 Send Enquiry</a>
</div>

<script>
(function () {
  'use strict';

  var LEGAL = 14400;
  var CORPUS = 65000;
  var WHATSAPP_NUMBER = '919370453127';
  var DEFAULT_WA_TEXT = 'Hi Akash, I am interested in VIONNA – Mahalaxmi Nagar 50. Please share the layout map and rate list.';

  var inr = new Intl.NumberFormat('en-IN', { maximumFractionDigits: 0 });
  function money(n) { return '\u20B9' + inr.format(Math.round(n)); }

  function waLink(text) {
    return 'https://wa.me/' + WHATSAPP_NUMBER + '?text=' + encodeURIComponent(text || DEFAULT_WA_TEXT);
  }

  /* Apply all data-wa links */
  document.querySelectorAll('[data-wa]').forEach(function (el) {
    var txt = el.getAttribute('data-wa-text');
    el.setAttribute('href', waLink(txt));
    el.setAttribute('target', '_blank');
    el.setAttribute('rel', 'noopener');
  });

  /* Mobile nav */
  var navToggle = document.getElementById('navToggle');
  var siteNav = document.getElementById('siteNav');
  function closeNav() {
    document.body.classList.remove('nav-open');
    navToggle.setAttribute('aria-expanded', 'false');
  }
  navToggle.addEventListener('click', function () {
    var open = document.body.classList.toggle('nav-open');
    navToggle.setAttribute('aria-expanded', String(open));
  });
  siteNav.addEventListener('click', function (e) {
    if (e.target.closest('a')) closeNav();
  });
  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape') {
      closeNav();
      closeModal(); // Close modal on ESC
    }
  });
  window.addEventListener('resize', function () {
    if (window.innerWidth > 900) closeNav();
  });

  /* Calculator */
  var MIN_SIZE = 1200, MAX_SIZE = 5000, STEP = 50;
  var sizeRange = document.getElementById('sizeRange');
  var sizeInput = document.getElementById('sizeInput');
  var category = document.getElementById('category');
  var calcSizeLabel = document.getElementById('calcSizeLabel');
  var outRate = document.getElementById('outRate');
  var outBase = document.getElementById('outBase');
  var outLegal = document.getElementById('outLegal');
  var outCorpus = document.getElementById('outCorpus');
  var outTotal = document.getElementById('outTotal');
  var calcUse = document.getElementById('calcUse');
  var calcWa = document.getElementById('calcWa');
  var currentEstimate = { size: MIN_SIZE, rate: 4025, total: 0 };

  function clampSize(value) {
    var n = Number(value);
    if (!isFinite(n)) n = MIN_SIZE;
    n = Math.round(n / STEP) * STEP;
    return Math.min(MAX_SIZE, Math.max(MIN_SIZE, n));
  }

  function calcWaText() {
    return 'Hi Akash, my VIONNA estimate:\n' +
      '• Plot size: ' + inr.format(currentEstimate.size) + ' sq.ft.\n' +
      '• Rate: ' + money(currentEstimate.rate) + ' / sq.ft.\n' +
      '• Plot value: ' + money(currentEstimate.size * currentEstimate.rate) + '\n' +
      '• Legal: ' + money(LEGAL) + ' | Corpus: ' + money(CORPUS) + '\n' +
      '• Estimated total: ' + money(currentEstimate.total) + '\n\n' +
      'Please confirm availability and next steps.';
  }

  function renderCalculator() {
    var size = clampSize(sizeInput.value);
    var rate = Number(category.value) || 4025;
    var base = size * rate;
    var total = base + LEGAL + CORPUS;

    sizeRange.value = size;
    sizeInput.value = size;
    calcSizeLabel.textContent = inr.format(size) + ' sq.ft.';
    outRate.textContent = money(rate) + ' / sq.ft.';
    outBase.textContent = money(base);
    outLegal.textContent = money(LEGAL);
    outCorpus.textContent = money(CORPUS);
    outTotal.textContent = money(total);

    currentEstimate = { size: size, rate: rate, total: total };
    calcWa.setAttribute('href', waLink(calcWaText()));
  }

  sizeRange.addEventListener('input', function () {
    sizeInput.value = sizeRange.value;
    renderCalculator();
  });
  sizeInput.addEventListener('input', renderCalculator);
  sizeInput.addEventListener('blur', function () {
    sizeInput.value = clampSize(sizeInput.value);
    renderCalculator();
  });
  category.addEventListener('change', renderCalculator);
  renderCalculator();

  /* Form */
  var form = document.getElementById('enquiryForm');
  var formSuccess = document.getElementById('formSuccess');
  var nameInput = document.getElementById('name');
  var mobileInput = document.getElementById('mobile');
  var projectSelect = document.getElementById('project');
  var plotSizeSelect = document.getElementById('plotSize');
  var purposeSelect = document.getElementById('purpose');
  var commentsInput = document.getElementById('comments');
  var whatsappLink = document.getElementById('whatsappLink');
  var successName = document.getElementById('successName');
  var resetBtn = document.getElementById('resetForm');
  var leadSection = document.getElementById('lead');

  function setProject(name) {
    if (!name) return;
    var options = projectSelect.options;
    for (var i = 0; i < options.length; i++) {
      if (options[i].value === name || options[i].text === name) {
        projectSelect.selectedIndex = i;
        return;
      }
    }
    var key = name.split(/\s+/).slice(0, 3).join(' ');
    for (var j = 0; j < options.length; j++) {
      if (options[j].text.indexOf(key) === 0) {
        projectSelect.selectedIndex = j;
        return;
      }
    }
  }

  function goToForm() {
    leadSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
    window.setTimeout(function () { nameInput.focus({ preventScroll: true }); }, 500);
  }

  document.querySelectorAll('.js-enquire').forEach(function (el) {
    el.addEventListener('click', function () {
      setProject(el.getAttribute('data-project'));
      var note = el.getAttribute('data-comment');
      if (note) commentsInput.value = note;
      if (formSuccess.hidden === false) resetFormView();
      goToForm();
    });
  });

  calcUse.addEventListener('click', function () {
    setProject('VIONNA – Mahalaxmi Nagar 50');
    var size = currentEstimate.size;
    var bucket =
      size <= 1500 ? '1,200 – 1,500 sq.ft.' :
      size <= 2500 ? '1,500 – 2,500 sq.ft.' :
                     '2,500 – 5,000 sq.ft.';
    for (var i = 0; i < plotSizeSelect.options.length; i++) {
      if (plotSizeSelect.options[i].value === bucket) {
        plotSizeSelect.selectedIndex = i;
        break;
      }
    }
    commentsInput.value =
      'Calculator estimate: ' + inr.format(size) + ' sq.ft. @ ' +
      money(currentEstimate.rate) + '/sq.ft. = ' + money(currentEstimate.total) +
      ' (incl. legal ' + money(LEGAL) + ' + corpus ' + money(CORPUS) + '). Please confirm availability.';
    goToForm();
  });

  function setError(field, message) {
    var wrap = field.closest('.field');
    var errorEl = wrap.querySelector('.error');
    if (message) {
      wrap.classList.add('has-error');
      field.setAttribute('aria-invalid', 'true');
      if (errorEl) errorEl.textContent = message;
      return false;
    }
    wrap.classList.remove('has-error');
    field.removeAttribute('aria-invalid');
    if (errorEl) errorEl.textContent = '';
    return true;
  }

  function validateName() {
    var v = nameInput.value.trim();
    if (v.length < 2) return setError(nameInput, 'कृपया अपना नाम लिखें (कम से कम 2 अक्षर).');
    return setError(nameInput, '');
  }
  function validateMobile() {
    var v = mobileInput.value.replace(/\D/g, '');
    if (v.length !== 10) return setError(mobileInput, '10 अंकों का mobile number डालें.');
    if (!/^[6-9]/.test(v)) return setError(mobileInput, 'Number 6, 7, 8 या 9 से शुरू होना चाहिए.');
    return setError(mobileInput, '');
  }

  nameInput.addEventListener('blur', validateName);
  mobileInput.addEventListener('blur', validateMobile);
  mobileInput.addEventListener('input', function () {
    mobileInput.value = mobileInput.value.replace(/\D/g, '').slice(0, 10);
    if (mobileInput.getAttribute('aria-invalid') === 'true') validateMobile();
  });

  function buildWhatsAppMessage(data) {
    var lines = [
      'Hello Akash,', '',
      'Name: ' + data.name,
      'Mobile: +91 ' + data.mobile,
      'Purpose: ' + data.purpose,
      'Project: ' + data.project,
      'Plot size: ' + data.plotSize
    ];
    if (data.comments) lines.push('Notes: ' + data.comments);
    lines.push('', '(Sent from the VIONNA landing page)');
    return lines.join('\n');
  }

  form.addEventListener('submit', function (e) {
    e.preventDefault();
    var okName = validateName();
    var okMobile = validateMobile();
    if (!okName || !okMobile) {
      (!okName ? nameInput : mobileInput).focus();
      return;
    }
    var data = {
      name: nameInput.value.trim(),
      mobile: mobileInput.value.replace(/\D/g, ''),
      purpose: purposeSelect.value,
      project: projectSelect.value,
      plotSize: plotSizeSelect.value,
      comments: commentsInput.value.trim()
    };
    console.log('Enquiry captured:', data); // Replace with backend POST when ready

    successName.textContent = data.name;
    whatsappLink.href = waLink(buildWhatsAppMessage(data));
    form.hidden = true;
    formSuccess.hidden = false;
    formSuccess.scrollIntoView({ behavior: 'smooth', block: 'center' });
  });

  function resetFormView() {
    form.reset();
    form.hidden = false;
    formSuccess.hidden = true;
    setError(nameInput, '');
    setError(mobileInput, '');
    nameInput.focus();
  }
  resetBtn.addEventListener('click', resetFormView);

  /* Project filter */
  var filterButtons = document.querySelectorAll('.filter');
  var projectCards = document.querySelectorAll('.project-card');
  function applyFilter(key) {
    projectCards.forEach(function (card) {
      var rate = Number(card.getAttribute('data-rate'));
      var show =
        key === 'all' ||
        (key === 'under3000' && rate < 3000) ||
        (key === '3000to4000' && rate >= 3000 && rate < 4000) ||
        (key === 'above4000' && rate >= 4000);
      card.hidden = !show;
    });
  }
  filterButtons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      filterButtons.forEach(function (b) { b.classList.remove('is-active'); });
      btn.classList.add('is-active');
      applyFilter(btn.getAttribute('data-filter'));
    });
  });

  /* FAQ – one open at a time */
  var faqs = document.querySelectorAll('.faq');
  faqs.forEach(function (d) {
    d.addEventListener('toggle', function () {
      if (!d.open) return;
      faqs.forEach(function (other) { if (other !== d) other.open = false; });
    });
  });

  /* ==========================================
     MODAL BANNER LOGIC
     ========================================== */
  const modalOverlay = document.getElementById('promoModal');
  const closeModalBtn = document.getElementById('closeModal');
  const modalForm = document.getElementById('modalForm');
  const modalVisitBtn = document.getElementById('modalVisitBtn');
  let modalShown = false;

  function openModal() {
    if (!modalShown) {
      modalOverlay.classList.add('active');
      modalShown = true;
    }
  }

  function closeModal() {
    modalOverlay.classList.remove('active');
  }

  // Show modal after 2 seconds
  setTimeout(openModal, 2000);

  // Close on button click
  closeModalBtn.addEventListener('click', closeModal);

  // Close on overlay click (outside content)
  modalOverlay.addEventListener('click', function(e) {
    if (e.target === modalOverlay) {
      closeModal();
    }
  });

  // Handle Modal Form Submit (WhatsApp Redirect)
  modalForm.addEventListener('submit', function(e) {
    e.preventDefault();
    const name = document.getElementById('modalName').value.trim();
    const phone = document.getElementById('modalPhone').value.trim();
    const email = document.getElementById('modalEmail').value.trim();

    if (!name || !phone) {
      alert('Please enter your name and mobile number.');
      return;
    }

    const text = `Hi Akash, I want exclusive details for VIONNA – Mahalaxmi Nagar 50.\n\nName: ${name}\nMobile: ${phone}\nEmail: ${email || 'N/A'}`;
    window.open(waLink(text), '_blank');
    closeModal();
  });

  // Handle "Book Site Visit" button
  modalVisitBtn.addEventListener('click', function() {
    const text = `Hi Akash, I would like to book a site visit for VIONNA – Mahalaxmi Nagar 50. Please let me know the available slots.`;
    window.open(waLink(text), '_blank');
    closeModal();
  });

})();
</script>
</body>
</html>
