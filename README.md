<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090a0c">
<title>AVERON. — Development</title>
<meta name="description" content="Averon Development. Verfijnde digitale ervaringen creëren door webontwikkeling en ontwerp.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #090a0c;
  --panel: #111214;
  --panel2: #17181b;
  --white: #f3f3f0;
  --muted: #85868a;
  --line: rgba(255,255,255,.11);
  --silver: #b8b9bb;
  --accent: #dedede;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'DM Sans', sans-serif;
  overflow-x: hidden;
}

a { color: inherit; text-decoration: none; }

button { font: inherit; }

.container {
  width: min(1320px, 90%);
  margin: auto;
}

/* HEADER */

header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 82px;
  z-index: 100;
  background: rgba(9,10,12,.85);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--line);
}

.nav {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  font-family: 'Manrope', sans-serif;
  font-size: 25px;
  font-weight: 800;
  letter-spacing: -1.8px;
}

.brand span { color: #999; }

.brand small {
  display: block;
  font-size: 8px;
  font-weight: 600;
  letter-spacing: 4px;
  color: #929292;
  margin-top: -3px;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 36px;
}

.nav-links a {
  font-size: 11px;
  color: #a5a5a5;
  transition: .2s;
}

.nav-links a:hover { color: white; }

.nav-cta {
  border: 1px solid #555;
  padding: 12px 18px;
  font-size: 11px;
  transition: .25s;
}

.nav-cta:hover {
  background: white;
  color: black;
  border-color: white;
}

.menu-btn {
  display: none;
  color: white;
  border: 0;
  background: transparent;
  font-size: 23px;
  cursor: pointer;
}

/* HERO */

.hero {
  min-height: 850px;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  border-bottom: 1px solid var(--line);
}

.hero::before {
  content: "";
  position: absolute;
  width: 850px;
  height: 850px;
  right: -250px;
  top: 20px;
  background: radial-gradient(
    circle,
    rgba(160,160,160,.11),
    transparent 65%
  );
  pointer-events: none;
}

.hero::after {
  content: "";
  position: absolute;
  inset: 0;
  opacity: .13;
  pointer-events: none;
  background-image: linear-gradient(
    rgba(255,255,255,.04) 1px,
    transparent 1px
  );
  background-size: 100% 80px;
  mask-image: linear-gradient(to bottom, black, transparent);
}

.hero-content {
  position: relative;
  z-index: 2;
  padding-top: 100px;
}

.overline {
  color: #aaa;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  display: flex;
  align-items: center;
  gap: 12px;
}

.overline::before {
  content: "";
  width: 25px;
  height: 1px;
  background: #aaa;
}

.hero h1 {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(58px, 10vw, 130px);
  font-weight: 700;
  letter-spacing: -9px;
  line-height: .91;
  margin-top: 40px;
}

.hero h1 .outline {
  color: transparent;
  -webkit-text-stroke: 1px #aaa;
}

.hero-bottom {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 30px;
  margin-top: 55px;
}

.hero-description {
  max-width: 440px;
  color: #999;
  font-size: 14px;
  line-height: 1.9;
}

.hero-buttons {
  display: flex;
  gap: 12px;
}

.btn-light {
  padding: 15px 22px;
  background: #e9e9e7;
  color: #090a0c;
  font-size: 11px;
  font-weight: 700;
  transition: .25s;
}

.btn-light:hover {
  background: #aaa;
}

.btn-dark {
  padding: 15px 22px;
  border: 1px solid #555;
  color: white;
  font-size: 11px;
  transition: .25s;
}

.btn-dark:hover {
  border-color: white;
}

.hero-meta {
  position: absolute;
  right: 5%;
  bottom: 38px;
  color: #777;
  font-size: 9px;
  letter-spacing: 2px;
}

/* MARQUEE */

.marquee {
  overflow: hidden;
  border-bottom: 1px solid var(--line);
  padding: 24px 0;
}

.marquee-track {
  display: flex;
  width: max-content;
  animation: move 35s linear infinite;
}

.marquee-track span {
  font-family: 'Manrope', sans-serif;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 3px;
  color: #777;
  padding: 0 42px;
  white-space: nowrap;
}

.marquee-track span::after {
  content: "✳";
  margin-left: 75px;
  color: #aaa;
}

@keyframes move {
  to { transform: translateX(-50%); }
}

/* SECTION */

section.content {
  padding: 125px 0;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 35px;
  margin-bottom: 55px;
}

.section-label {
  font-size: 9px;
  color: #999;
  letter-spacing: 3px;
  font-weight: 600;
  margin-bottom: 20px;
}

.section-title {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(38px, 6vw, 70px);
  letter-spacing: -4px;
  line-height: 1.05;
  font-weight: 600;
}

.section-text {
  max-width: 390px;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.9;
}

/* WORK */

.work-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 55px 24px;
}

.work-card { cursor: default; }

.work-visual {
  height: 365px;
  position: relative;
  overflow: hidden;
  background: #18191c;
  display: flex;
  align-items: center;
  justify-content: center;
}

.work-visual.v2 { background: #242424; }
.work-visual.v3 { background: #171b1c; }
.work-visual.v4 { background: #202022; }

.work-card:hover .mock-window {
  transform: translateY(-10px) scale(1.015);
}

.mock-window {
  width: 77%;
  height: 240px;
  background: #f0f0ee;
  color: #111;
  padding: 13px;
  box-shadow: 0 25px 70px rgba(0,0,0,.4);
  transition: .5s;
  overflow: hidden;
}

.mock-top {
  height: 19px;
  display: flex;
  gap: 5px;
  border-bottom: 1px solid #ddd;
}

.mock-top i {
  width: 6px;
  height: 6px;
  background: #777;
  border-radius: 50%;
}

.mock-content {
  padding: 18px;
}

.mock-brand {
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 2px;
}

.mock-heading {
  font-family: 'Manrope', sans-serif;
  font-size: 28px;
  font-weight: 800;
  letter-spacing: -2px;
  line-height: 1;
  margin-top: 25px;
}

.mock-line {
  width: 65%;
  height: 4px;
  background: #ccc;
  margin-top: 13px;
}

.mock-line.small { width: 38%; }

.mock-block {
  width: 65px;
  height: 20px;
  background: #17191d;
  margin-top: 19px;
}

.work-info {
  display: flex;
  justify-content: space-between;
  align-items: start;
  padding-top: 20px;
  gap: 15px;
}

.work-info h3 {
  font-family: 'Manrope', sans-serif;
  font-size: 19px;
  font-weight: 600;
}

.work-info p {
  color: #777;
  font-size: 11px;
  margin-top: 8px;
}

.work-info .arrow {
  color: #aaa;
  font-size: 20px;
}

/* SERVICES */

.services {
  background: #111214;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
}

.services-list {
  border-top: 1px solid var(--line);
}

.service {
  display: grid;
  grid-template-columns: 65px 1fr 1fr 30px;
  gap: 20px;
  align-items: center;
  padding: 31px 0;
  border-bottom: 1px solid var(--line);
  transition: .3s;
}

.service:hover { padding-left: 12px; }

.service-index {
  font-size: 10px;
  color: #777;
}

.service h3 {
  font-family: 'Manrope', sans-serif;
  font-size: 22px;
  font-weight: 600;
}

.service p {
  color: #888;
  font-size: 12px;
  line-height: 1.8;
}

.service-arrow {
  color: #aaa;
  font-size: 19px;
}

/* ABOUT */

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 90px;
  align-items: center;
}

.about-image {
  min-height: 490px;
  background: linear-gradient(145deg,#292a2d,#101113);
  border: 1px solid var(--line);
  padding: 35px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;
}

.about-image::after {
  content: "A.";
  position: absolute;
  font-family: 'Manrope', sans-serif;
  font-size: 270px;
  font-weight: 800;
  letter-spacing: -25px;
  color: rgba(255,255,255,.035);
  right: 0;
  bottom: -55px;
}

.about-image span {
  font-size: 9px;
  color: #aaa;
  letter-spacing: 3px;
}

.about-image strong {
  font-family: 'Manrope', sans-serif;
  font-size: 50px;
  letter-spacing: -4px;
  z-index: 2;
}

.about-copy p {
  color: #929292;
  font-size: 13px;
  line-height: 2;
  margin-top: 25px;
}

.about-facts {
  margin-top: 35px;
  border-top: 1px solid var(--line);
}

.fact {
  display: flex;
  justify-content: space-between;
  padding: 17px 0;
  border-bottom: 1px solid var(--line);
  font-size: 11px;
}

.fact span:last-child { color: #888; }

/* PROCESS */

.process-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  border-top: 1px solid var(--line);
}

.process-item {
  padding: 27px 20px 0 0;
}

.process-item span {
  color: #888;
  font-size: 10px;
  letter-spacing: 2px;
}

.process-item h3 {
  font-family: 'Manrope', sans-serif;
  font-size: 19px;
  margin-top: 25px;
}

.process-item p {
  font-size: 12px;
  color: #888;
  line-height: 1.8;
  margin-top: 12px;
}

/* CONTACT */

.contact {
  background: #dededb;
  color: #111;
  padding: 110px 0;
}

.contact-inner {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 35px;
}

.contact .section-label { color: #666; }

.contact h2 {
  font-family: 'Manrope', sans-serif;
  font-size: clamp(40px, 7vw, 82px);
  line-height: 1;
  letter-spacing: -6px;
  max-width: 850px;
}

.contact p {
  color: #666;
  font-size: 13px;
  margin-top: 24px;
}

.contact-button {
  display: inline-flex;
  padding: 17px 23px;
  background: #111;
  color: white;
  font-size: 11px;
  white-space: nowrap;
  transition: .2s;
}

.contact-button:hover { background: #444; }

/* FOOTER */

footer {
  padding: 45px 0 25px;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  padding-bottom: 35px;
  border-bottom: 1px solid var(--line);
}

.footer-tagline {
  font-size: 10px;
  color: #777;
  letter-spacing: 1px;
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 15px;
  padding-top: 22px;
}

.footer-bottom p,
.footer-bottom a {
  font-size: 10px;
  color: #777;
}

/* ANIMATIONS */

.reveal {
  opacity: 0;
  transform: translateY(25px);
  transition: opacity .8s ease, transform .8s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* RESPONSIVE */

@media(max-width: 850px) {
  .nav-links { gap: 17px; }

  .hero h1 { letter-spacing: -5px; }

  .about-grid { gap: 40px; }

  .service {
    grid-template-columns: 40px 1fr 25px;
  }

  .service p { display: none; }
}

@media(max-width: 650px) {
  header { height: 72px; }

  .menu-btn { display: block; }

  .nav-cta { display: none; }

  .nav-links {
    display: none;
    position: absolute;
    top: 71px;
    left: 0;
    width: 100%;
    background: #111214;
    padding: 25px 5%;
    flex-direction: column;
    border-bottom: 1px solid var(--line);
  }

  .nav-links.open { display: flex; }

  .hero { min-height: 720px; }

  .hero h1 {
    font-size: clamp(54px, 13vw, 75px);
    letter-spacing: -4px;
  }

  .hero-bottom {
    flex-direction: column;
    align-items: start;
  }

  .hero-buttons { flex-wrap: wrap; }

  section.content { padding: 80px 0; }

  .section-header {
    flex-direction: column;
    align-items: start;
  }

  .work-grid { grid-template-columns: 1fr; }

  .work-visual { height: 300px; }

  .about-grid { grid-template-columns: 1fr; }

  .about-image { min-height: 350px; }

  .process-grid { grid-template-columns: 1fr 1fr; row-gap: 35px; }

  .contact-inner {
    flex-direction: column;
    align-items: start;
  }

  .contact h2 { letter-spacing: -3px; }

  .footer-top {
    flex-direction: column;
    align-items: start;
  }
}

@media(prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation: none !important;
    transition: none !important;
  }
}
</style>
</head>

<body>

<header>
  <div class="container nav">
    <a href="#home" class="brand">
      AVERON<span>.</span>
      <small>DEVELOPMENT</small>
    </a>

    <button class="menu-btn" id="menuBtn" aria-label="Menu openen">☰</button>

    <ul class="nav-links" id="navLinks">
      <li><a href="#home">Home</a></li>
      <li><a href="#work">Bekijk ons werk</a></li>
      <li><a href="#services">Diensten</a></li>
      <li><a href="#about">Over</a></li>
      <li><a href="Page 404.html">Bestellen</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</header>

<main>

<!-- HERO -->
<section class="hero" id="home">
  <div class="container hero-content">
    <div class="overline">Onafhankelijke webontwikkeling</div>

    <h1>
      WIJ BOUWEN<br>
      <span class="outline">DIGITALE</span><br>
      ERVARINGEN.
    </h1>

    <div class="hero-bottom">
      <p class="hero-description">
        Wij maken zorgvuldig vormgegeven websites en digitale
        oplossingen. Met doordacht ontwerp, moderne
        technologie en oog voor detail.
      </p>

      <div class="hero-buttons">
        <a href="#work" class="btn-light">Bekijk ons werk ↗</a>
        <a href="#contact" class="btn-dark">Neem contact op</a>
      </div>
    </div>
  </div>

  <div class="hero-meta">01 — DIGITALE ONTWIKKELING / 2026</div>
</section>

<!-- MARQUEE -->
<div class="marquee">
  <div class="marquee-track">
    <span>WEBONTWIKKELING</span>
    <span>DIGITAAL ONTWERP</span>
    <span>MAATWERKOPLOSSINGEN</span>
    <span>CREATIEVE TECHNOLOGIE</span>
    <span>WEBONTWIKKELING</span>
    <span>DIGITAAL ONTWERP</span>
    <span>MAATWERKOPLOSSINGEN</span>
    <span>CREATIEVE TECHNOLOGIE</span>
  </div>
</div>

<!-- WORK -->
<section class="content" id="work">
  <div class="container">
    <div class="section-header">
      <div>
        <div class="section-label">01 / UITGELICHT WERK</div>
        <h2 class="section-title">Een blik op<br>ons werk.</h2>
      </div>
      <p class="section-text">
        Een selectie van digitale concepten en projecten.
        Elk project is ontwikkeld met een eigen identiteit
        en doel.
      </p>
    </div>

    <div class="work-grid">

      <article class="work-card">
        <div class="work-visual">
          <div class="mock-window">
            <div class="mock-top"><i></i><i></i><i></i></div>
            <div class="mock-content">
              <div class="mock-brand">MERK / 01</div>
              <div class="mock-heading">Gebouwd voor een betere ervaring.</div>
              <div class="mock-line"></div>
              <div class="mock-line small"></div>
              <div class="mock-block"></div>
            </div>
          </div>
        </div>
        <div class="work-info">
          <div>
            <h3>Traffic supply avond vierdaagse Hattem</h3>
            <p>Webontwikkeling — 2026</p>
          </div>
          <a href="https://avond4daagsehattem.nl" class="arrow" target="_blank">↗</a>
        </div>
      </article>

      <article class="work-card">
        <div class="work-visual v2">
          <div class="mock-window">
            <div class="mock-top"><i></i><i></i><i></i></div>
            <div class="mock-content">
              <div class="mock-brand">MERK / 02</div>
              <div class="mock-heading">Een nieuw digitaal perspectief.</div>
              <div class="mock-line"></div>
              <div class="mock-line small"></div>
              <div class="mock-block"></div>
            </div>
          </div>
        </div>
        <div class="work-info">
          <div>
            <h3>Project twee</h3>
            <p>Webdesign — 2026</p>
          </div>
          <span class="arrow">↗</span>
        </div>
      </article>

      <article class="work-card">
        <div class="work-visual v3">
          <div class="mock-window">
            <div class="mock-top"><i></i><i></i><i></i></div>
            <div class="mock-content">
              <div class="mock-brand">MERK / 03</div>
              <div class="mock-heading">Gemaakt met precisie.</div>
              <div class="mock-line"></div>
              <div class="mock-line small"></div>
              <div class="mock-block"></div>
            </div>
          </div>
        </div>
        <div class="work-info">
          <div>
            <h3>Project drie</h3>
            <p>Maatwerkontwikkeling — 2026</p>
          </div>
          <span class="arrow">↗</span>
        </div>
      </article>

      <article class="work-card">
        <div class="work-visual v4">
          <div class="mock-window">
            <div class="mock-top"><i></i><i></i><i></i></div>
            <div class="mock-content">
              <div class="mock-brand">MERK / 04</div>
              <div class="mock-heading">Het volgende niveau van digitaal.</div>
              <div class="mock-line"></div>
              <div class="mock-line small"></div>
              <div class="mock-block"></div>
            </div>
          </div>
        </div>
        <div class="work-info">
          <div>
            <h3>Project vier</h3>
            <p>Webontwikkeling — 2026</p>
          </div>
          <span class="arrow">↗</span>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="content services" id="services">
  <div class="container">
    <div class="section-header">
      <div>
        <div class="section-label">02 / WAT WIJ DOEN</div>
        <h2 class="section-title">Onze expertise.</h2>
      </div>
      <p class="section-text">
        Van eerste concept tot oplevering.
        Digitale oplossingen rond jouw doelen.
      </p>
    </div>

    <div class="services-list">
      <div class="service">
        <span class="service-index">01</span>
        <h3>Webontwikkeling</h3>
        <p>Moderne, responsieve en functionele websites.</p>
        <span class="service-arrow">↗</span>
      </div>

      <div class="service">
        <span class="service-index">02</span>
        <h3>Webdesign</h3>
        <p>Onderscheidende interfaces en doordachte ervaringen.</p>
        <span class="service-arrow">↗</span>
      </div>

      <div class="service">
        <span class="service-index">03</span>
        <h3>Maatwerkoplossingen</h3>
        <p>Op maat gemaakte digitale tools en functionaliteit.</p>
        <span class="service-arrow">↗</span>
      </div>

      <div class="service">
        <span class="service-index">04</span>
        <h3>Onderhoud</h3>
        <p>Doorlopende verbeteringen en ondersteuning van websites.</p>
        <span class="service-arrow">↗</span>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="content" id="about">
  <div class="container about-grid">
    <div class="about-image">
      <span>AVERON DEVELOPMENT / SINDS 2026</span>
      <strong>AVERON.</strong>
    </div>

    <div class="about-copy">
      <div class="section-label">03 / OVER ONS</div>
      <h2 class="section-title">Gebouwd op detail.<br>Gedreven door ideeën.</h2>

      <p>
        Averon Development richt zich op het maken van moderne
        websites en digitale ervaringen. Wij geloven dat
        kwaliteit voortkomt uit details: een heldere structuur,
        doordacht ontwerp en betrouwbare functionaliteit.
      </p>

      <p>
        Elk project verdient een eigen aanpak.
        Ons doel is om ideeën om te zetten in digitale producten
        die zowel nuttig als visueel verfijnd zijn.
      </p>

      <div class="about-facts">
        <div class="fact">
          <span>Specialisatie</span>
          <span>Webontwikkeling</span>
        </div>
        <div class="fact">
          <span>Aanpak</span>
          <span>Ontwerp & technologie</span>
        </div>
        <div class="fact">
          <span>Focus</span>
          <span>Kwaliteit & detail</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROCESS -->
<section class="content">
  <div class="container">
    <div class="section-header">
      <div>
        <div class="section-label">04 / HOE WIJ WERKEN</div>
        <h2 class="section-title">Het proces.</h2>
      </div>
      <p class="section-text">
        Een duidelijke en weloverwogen aanpak voor elk project.
      </p>
    </div>

    <div class="process-grid">
      <article class="process-item">
        <span>01 / ONTDEKKEN</span>
        <h3>Begrijpen</h3>
        <p>We bepalen het project, de doelen en de vereisten.</p>
      </article>

      <article class="process-item">
        <span>02 / ONTWERPEN</span>
        <h3>Creëren</h3>
        <p>We stellen de visuele richting en structuur vast.</p>
      </article>

      <article class="process-item">
        <span>03 / ONTWIKKELEN</span>
        <h3>Bouwen</h3>
        <p>We ontwikkelen de oplossing met zorg en precisie.</p>
      </article>

      <article class="process-item">
        <span>04 / OPLEVEREN</span>
        <h3>Lanceren</h3>
        <p>We testen en maken het eindproject gereed.</p>
      </article>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="container contact-inner">
    <div>
      <div class="section-label">05 / START EEN GESPREK</div>
      <h2>Iets in gedachten?</h2>
      <p>Laten we jouw volgende idee omzetten in iets betekenisvols.</p>
    </div>

    <a href="mailto:info@averondevelopment.nl" class="contact-button">
      Neem contact op ↗
    </a>
  </div>
</section>

</main>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-top">
      <a href="#home" class="brand">
        AVERON<span>.</span>
        <small>DEVELOPMENT</small>
      </a>

      <p class="footer-tagline">Digitale ideeën. Met precisie ontwikkeld.</p>
    </div>

    <div class="footer-bottom">
      <p>© <span id="year"></span> Averon Development. Alle rechten voorbehouden.</p>
      <a href="#home">Terug naar boven ↑</a>
    </div>
  </div>
</footer>

<script>
  // Mobiele navigatie
  const menuBtn = document.getElementById('menuBtn');
  const navLinks = document.getElementById('navLinks');

  menuBtn.addEventListener('click', () => {
    navLinks.classList.toggle('open');
    menuBtn.textContent = navLinks.classList.contains('open')
      ? '×' : '☰';
  });

  document.querySelectorAll('.nav-links a').forEach(link => {
    link.addEventListener('click', () => {
      navLinks.classList.remove('open');
      menuBtn.textContent = '☰';
    });
  });

  // Huidig jaar
  document.getElementById('year').textContent =
    new Date().getFullYear();

  // Reveal-animaties
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll(
    '.hero-content, .section-header, .work-card, .service, .about-image, .about-copy, .process-item, .contact-inner'
  ).forEach(element => {
    element.classList.add('reveal');
    observer.observe(element);
  });
</script>

</body>
</html>
