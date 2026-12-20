
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Virendra Gurjar — Premium Clothing and Modern Style">
<title>VIRENDRA GURJAR | Premium Fashion</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --black:#10100f;
  --cream:#f3f0e9;
  --gold:#b89a62;
  --muted:#a8a49b;
  --line:rgba(255,255,255,.15);
}

* {
  box-sizing:border-box;
  margin:0;
  padding:0;
}

html { scroll-behavior:smooth; }

body {
  background:var(--black);
  color:var(--cream);
  font-family:"DM Sans",Arial,sans-serif;
}

a {
  color:inherit;
  text-decoration:none;
}

.topline {
  height:3px;
  background:var(--gold);
}

header {
  height:82px;
  padding:0 7%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  border-bottom:1px solid var(--line);
  background:#10100f;
  position:sticky;
  top:0;
  z-index:10;
}

.logo {
  font-size:15px;
  letter-spacing:3px;
  font-weight:700;
}

.logo span { color:var(--gold); }

nav {
  display:flex;
  gap:32px;
}

nav a {
  font-size:10px;
  letter-spacing:1.8px;
  text-transform:uppercase;
  color:#d4d0c8;
}

nav a:hover { color:var(--gold); }

.hero {
  display:grid;
  grid-template-columns:1fr 1fr;
  min-height:650px;
}

.hero-copy {
  padding:100px 9% 90px 14%;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.overline {
  font-size:10px;
  letter-spacing:4px;
  text-transform:uppercase;
  color:var(--gold);
  margin-bottom:25px;
}

h1,h2,.serif {
  font-family:"Playfair Display",Georgia,serif;
  font-weight:500;
}

h1 {
  font-size:clamp(52px,6.2vw,88px);
  line-height:1.02;
  letter-spacing:-2px;
  margin-bottom:25px;
}

h1 em {
  color:var(--gold);
  font-style:normal;
}

.hero-copy p {
  max-width:420px;
  color:#b7b3ab;
  font-size:14px;
  line-height:1.9;
  margin-bottom:35px;
}

.btn {
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:16px;
  padding:16px 24px;
  border:1px solid var(--gold);
  color:var(--cream);
  font-size:10px;
  letter-spacing:2px;
  text-transform:uppercase;
  transition:.25s;
  width:max-content;
}

.btn:hover {
  background:var(--gold);
  color:#111;
}

.hero-photo {
  min-height:650px;
  position:relative;
  overflow:hidden;
  background:#292824;
}

.hero-photo img {
  width:100%;
  height:100%;
  position:absolute;
  inset:0;
  object-fit:cover;
  object-position:center 32%;
  filter:saturate(.78);
}

.hero-caption {
  position:absolute;
  right:30px;
  bottom:28px;
  font-size:9px;
  letter-spacing:3px;
  text-transform:uppercase;
  color:white;
}

.intro {
  padding:105px 9%;
  text-align:center;
  background:var(--cream);
  color:var(--black);
}

.intro .overline { color:#887044; }

.intro h2 {
  font-size:clamp(36px,5vw,62px);
  max-width:800px;
  margin:0 auto 22px;
  line-height:1.13;
}

.intro p {
  max-width:570px;
  margin:auto;
  color:#69665f;
  font-size:13px;
  line-height:1.9;
}

section.collection { padding:100px 8%; }

.section-top {
  display:flex;
  justify-content:space-between;
  align-items:end;
  margin-bottom:42px;
  gap:20px;
}

.section-top h2 {
  font-size:clamp(36px,4vw,52px);
}

.section-top p {
  color:var(--muted);
  font-size:11px;
  letter-spacing:1px;
}

.items {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
}

.item {
  background:#1b1b19;
  border:1px solid #2c2b27;
}

.item-art {
  height:280px;
  display:flex;
  align-items:center;
  justify-content:center;
  position:relative;
  overflow:hidden;
}

.item-art:before {
  content:"";
  position:absolute;
  width:180px;
  height:180px;
  border:1px solid rgba(184,154,98,.45);
  border-radius:50%;
}

.item-art span {
  font-family:"Playfair Display",serif;
  font-size:62px;
  color:var(--gold);
  z-index:1;
}

.item:nth-child(2) .item-art { background:#22231f; }
.item:nth-child(3) .item-art { background:#25221d; }

.item-info { padding:23px; }

.item-info small {
  font-size:9px;
  letter-spacing:2px;
  color:var(--gold);
  text-transform:uppercase;
}

.item-info h3 {
  font-family:"Playfair Display",serif;
  font-size:23px;
  font-weight:500;
  margin:8px 0;
}

.item-info p {
  font-size:12px;
  color:#aaa69e;
  line-height:1.7;
  margin-bottom:19px;
}

.text-link {
  font-size:9px;
  letter-spacing:1.8px;
  text-transform:uppercase;
  border-bottom:1px solid var(--gold);
  padding-bottom:6px;
}

.story {
  display:grid;
  grid-template-columns:1fr 1fr;
  background:#e9e5dc;
  color:#171715;
}

.story-image {
  height:620px;
  overflow:hidden;
}

.story-image img {
  width:100%;
  height:100%;
  object-fit:cover;
  object-position:center 28%;
  filter:saturate(.8);
}

.story-copy {
  padding:90px 13%;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.story-copy .overline { color:#8a7046; }

.story-copy h2 {
  font-size:clamp(38px,4.4vw,58px);
  line-height:1.12;
  margin-bottom:25px;
}

.story-copy p {
  color:#666158;
  font-size:13px;
  line-height:1.9;
  margin-bottom:30px;
}

.story-copy .btn { color:#171715; }

.lookbook { padding:100px 8%; }

.lookbook-grid {
  display:grid;
  grid-template-columns:1.1fr .9fr;
  gap:18px;
  margin-top:40px;
}

.lookbook-grid img {
  width:100%;
  height:520px;
  object-fit:cover;
  filter:saturate(.78);
}

.lookbook-grid img:nth-child(2) {
  margin-top:65px;
  height:455px;
}

.contact {
  padding:100px 8%;
  text-align:center;
  background:#1a1916;
  border-top:1px solid var(--line);
}

.contact h2 {
  font-size:clamp(40px,5vw,64px);
  margin-bottom:15px;
}

.contact p {
  max-width:510px;
  margin:0 auto 30px;
  color:#b4b0a8;
  font-size:13px;
  line-height:1.9;
}

footer {
  padding:32px 8%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
  border-top:1px solid var(--line);
}

footer p {
  font-size:10px;
  letter-spacing:1px;
  color:#858178;
}

.whatsapp {
  position:fixed;
  right:20px;
  bottom:20px;
  z-index:20;
  background:#c5a66b;
  color:#111;
  padding:14px 18px;
  font-size:10px;
  font-weight:700;
  letter-spacing:1.5px;
  text-transform:uppercase;
}

@media(max-width:760px) {
  header {
    height:auto;
    min-height:72px;
    padding:18px 5%;
    align-items:flex-start;
    gap:14px;
    flex-direction:column;
  }

  nav {
    width:100%;
    justify-content:space-between;
    gap:8px;
  }

  nav a {
    font-size:9px;
    letter-spacing:1px;
  }

  .hero { grid-template-columns:1fr; }

  .hero-copy { padding:75px 8% 65px; }

  .hero-photo {
    min-height:500px;
    height:500px;
  }

  .intro { padding:75px 7%; }

  section.collection { padding:75px 6%; }

  .section-top { display:block; }

  .section-top p { margin-top:12px; }

  .items { grid-template-columns:1fr; }

  .item-art { height:250px; }

  .story { grid-template-columns:1fr; }

  .story-image { height:480px; }

  .story-copy { padding:70px 8%; }

  .lookbook { padding:75px 6%; }

  .lookbook-grid { grid-template-columns:1fr; }

  .lookbook-grid img,
  .lookbook-grid img:nth-child(2) {
    height:430px;
    margin:0;
  }

  .contact { padding:75px 7%; }

  footer {
    flex-direction:column;
    text-align:center;
  }
}
</style>
</head>

<body>

<div class="topline"></div>

<header>
  <a class="logo" href="#">
    VIRENDRA <span>GURJAR</span>
  </a>

  <nav>
    <a href="#collection">Collection</a>
    <a href="#story">The Story</a>
    <a href="#lookbook">Lookbook</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<main>

<section class="hero">

  <div class="hero-copy">

    <div class="overline">
      A Modern Point Of View
    </div>

    <h1>
      Quiet style.<br>
      <em>Strong</em> identity.
    </h1>

    <p>
      Discover a considered approach to everyday dressing.
      Clean silhouettes, versatile essentials and a personal
      sense of style — by Virendra Gurjar.
    </p>

    <a class="btn" href="#collection">
      Discover The Collection <span>↗</span>
    </a>

  </div>

  <div class="hero-photo">
    <img src="images/virendra-hoodie.jpeg"
    alt="Virendra wearing a colour-block hoodie">

    <div class="hero-caption">
      Virendra Gurjar · Personal Style
    </div>
  </div>

</section>

<section class="intro">

  <div class="overline">The Brand Philosophy</div>

  <h2>Less noise. More character.</h2>

  <p>
    A refined wardrobe begins with pieces that feel right.
    Explore our style direction and get in touch for product
    availability, sizing and ordering.
  </p>

</section>

<section class="collection" id="collection">

  <div class="section-top">

    <div>
      <div class="overline">Curated Categories</div>
      <h2>The Collection</h2>
    </div>

    <p>EVERYDAY PIECES · DISTINCTIVE STYLE</p>

  </div>

  <div class="items">

    <article class="item">

      <div class="item-art"><span>01</span></div>

      <div class="item-info">
        <small>Essential Layers</small>
        <h3>Hoodies</h3>
        <p>
          Comfort-led layers with a clean,
          confident look.
        </p>

        <a class="text-link"
        href="https://wa.me/917878667292?text=Hello%20Virendra%20Gurjar%2C%20please%20share%20your%20hoodie%20collection.">
          Enquire On WhatsApp ↗
        </a>
      </div>

    </article>

    <article class="item">

      <div class="item-art"><span>02</span></div>

      <div class="item-info">
        <small>Off-Duty Classics</small>
        <h3>Casual Shirts</h3>
        <p>
          Easy pieces for relaxed plans
          and everyday wear.
        </p>

        <a class="text-link"
        href="https://wa.me/917878667292?text=Hello%20Virendra%20Gurjar%2C%20please%20share%20your%20casual%20shirt%20collection.">
          Enquire On WhatsApp ↗
        </a>
      </div>

    </article>

    <article class="item">

      <div class="item-art"><span>03</span></div>

      <div class="item-info">
        <small>Modern Essentials</small>
        <h3>Streetwear</h3>
        <p>
          Versatile wardrobe staples with
          an individual edge.
        </p>

        <a class="text-link"
        href="https://wa.me/917878667292?text=Hello%20Virendra%20Gurjar%2C%20please%20share%20your%20streetwear%20collection.">
          Enquire On WhatsApp ↗
        </a>
      </div>

    </article>

  </div>
</section>

<section class="story" id="story">

  <div class="story-image">
    <img src="images/virendra-outdoor.webp"
    alt="Virendra in a checked shirt outdoors">
  </div>

  <div class="story-copy">

    <div class="overline">Behind The Name</div>

    <h2>
      Personal style is the best signature.
    </h2>

    <p>
      Virendra Gurjar is a personal clothing-store identity
      built on individuality and understated style.
      This is the beginning of a space for everyday fashion
      and considered looks.
    </p>

    <a class="btn" href="#contact">
      Connect With Us <span>↗</span>
    </a>

  </div>

</section>

<section class="lookbook" id="lookbook">

  <div class="overline">A Closer Look</div>

  <h2 class="serif" style="font-size:clamp(38px,5vw,60px)">
    The Lookbook
  </h2>

  <div class="lookbook-grid">

    <img src="images/virendra-hoodie.jpeg"
    alt="Virendra hoodie outfit">

    <img src="images/virendra-outdoor.webp"
    alt="Virendra casual outdoor outfit">

  </div>

</section>

<section class="contact" id="contact">

  <div class="overline">Your Next Favourite Piece</div>

  <h2>Make it yours.</h2>

  <p>
    For collection details, sizes, pricing and orders,
    reach out directly. We'll help you find the right piece.
  </p>

  <a class="btn"
  href="https://wa.me/917878667292?text=Hello%20Virendra%20Gurjar%2C%20I%27d%20like%20to%20enquire%20about%20your%20clothing%20collection.">
    Enquire On WhatsApp <span>↗</span>
  </a>

</section>

</main>

<footer>

  <a class="logo" href="#">
    VIRENDRA <span>GURJAR</span>
  </a>

  <p>
    © 2026 VIRENDRA GURJAR. ALL RIGHTS RESERVED.
  </p>

</footer>

<a class="whatsapp"
href="https://wa.me/917878667292"
target="_blank"
rel="noopener">
WhatsApp ↗
</a>

</body>
</html>

