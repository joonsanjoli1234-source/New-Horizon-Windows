# New-Horizon-Windows
New Horizon Windows Business 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="New Horizon Windows provides window installation, replacement, repair and custom window services in Brooklyn, NY.">
<title>New Horizon Windows | Brooklyn NY</title>

<style>
:root {
  --navy: #092b59;
  --blue: #0877d9;
  --light: #eaf5ff;
  --text: #17263c;
  --gray: #5d6b7d;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: var(--text);
  line-height: 1.6;
}
a { text-decoration: none; color: inherit; }
.container {
  width: min(1160px, 92%);
  margin: auto;
}
.topbar {
  background: var(--navy);
  color: white;
  padding: 9px 0;
  font-size: 14px;
}
.topbar .container {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
}
header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: white;
  border-bottom: 1px solid #e3eaf2;
}
.nav {
  min-height: 78px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}
.brand {
  color: var(--navy);
  font-size: 22px;
  font-weight: 800;
  line-height: 1.1;
}
.brand small {
  display: block;
  color: var(--blue);
  font-size: 11px;
  letter-spacing: 3px;
}
nav {
  display: flex;
  gap: 23px;
  font-size: 14px;
  font-weight: bold;
}
nav a:hover { color: var(--blue); }
.btn {
  display: inline-block;
  padding: 13px 22px;
  border-radius: 30px;
  background: var(--blue);
  color: white;
  font-weight: bold;
}
.btn:hover { background: #0564b8; }
.btn.light {
  background: white;
  color: var(--navy);
  border: 1px solid #cbd8e7;
}
.menu-toggle {
  display: none;
  background: white;
  border: 1px solid #ddd;
  padding: 8px 12px;
  font-size: 20px;
  border-radius: 8px;
}
.hero {
  background: linear-gradient(110deg,#f0f7ff,#fff,#e5f2ff);
}
.hero-grid {
  min-height: 550px;
  display: grid;
  grid-template-columns: 1fr 1.05fr;
  align-items: center;
  gap: 35px;
  padding: 55px 0;
}
.eyebrow {
  color: var(--blue);
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 2px;
  text-transform: uppercase;
}
h1 {
  color: var(--navy);
  font-size: clamp(42px,5vw,65px);
  line-height: 1.05;
  margin: 18px 0;
}
.hero p {
  color: var(--gray);
  font-size: 18px;
}
.hero-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 25px;
}
.hero-image img {
  width: 100%;
  height: 420px;
  object-fit: cover;
  border-radius: 22px;
}
.section { padding: 80px 0; }
.section-heading {
  text-align: center;
  max-width: 680px;
  margin: 0 auto 40px;
}
.section-heading h2 {
  color: var(--navy);
  font-size: 38px;
  line-height: 1.2;
}
.section-heading p { color: var(--gray); }
.services {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}
.service-card {
  padding: 28px;
  border: 1px solid #e3eaf2;
  border-radius: 17px;
  background: white;
  transition: .2s;
}
.service-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px #092b5918;
}
.service-icon {
  width: 52px;
  height: 52px;
  background: var(--light);
  color: var(--blue);
  display: grid;
  place-items: center;
  border-radius: 14px;
  font-size: 27px;
  margin-bottom: 15px;
}
.service-card h3 {
  color: var(--navy);
  margin: 0 0 8px;
}
.service-card p {
  color: var(--gray);
  font-size: 14px;
}
.about {
  background: #f5f9ff;
}
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  align-items: center;
}
.about-grid img {
  width: 100%;
  height: 390px;
  object-fit: cover;
  border-radius: 20px;
}
.about-grid h2 {
  color: var(--navy);
  font-size: 38px;
  line-height: 1.2;
}
.about-grid p { color: var(--gray); }
.check-list {
  padding-left: 20px;
  line-height: 2.1;
}
.gallery {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 15px;
}
.gallery img {
  width: 100%;
  height: 230px;
  object-fit: cover;
  border-radius: 14px;
}
.call-band {
  background: var(--navy);
  color: white;
  padding: 55px 0;
}
.call-band .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}
.call-band h2 { margin: 0 0 8px; }
.call-band p { color: #d6e6f8; margin: 0; }
.contact { background: #f5f9ff; }
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
}
.contact-card {
  background: white;
  padding: 28px;
  border: 1px solid #e3eaf2;
  border-radius: 17px;
}
.contact-card h3 { color: var(--navy); }
.contact-card p { color: var(--gray); }
footer {
  background: #061e3f;
  color: white;
  padding: 25px 0;
  font-size: 14px;
}
footer .container {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 15px;
}

@media(max-width:850px) {
  .hero-grid,.about-grid,.contact-grid {
    grid-template-columns: 1fr;
  }
  .services { grid-template-columns: repeat(2,1fr); }
}
@media(max-width:650px) {
  .menu-toggle { display: block; }
  nav {
    display: none;
    position: absolute;
    top: 70px;
    left: 0;
    right: 0;
    background: white;
    padding: 20px;
    flex-direction: column;
  }
  nav.open { display: flex; }
  .nav .btn { display: none; }
  .hero-grid { padding: 40px 0; }
  .hero-image img { height: 280px; }
  .services,.gallery { grid-template-columns: 1fr; }
  .section { padding: 60px 0; }
  .section-heading h2,.about-grid h2 { font-size: 30px; }
}
</style>
</head>

<body>

<div class="topbar">
  <div class="container">
    <span>Window Services in Brooklyn, NY</span>
    <span>Call: <a href="tel:18446093419">18446093419</a></span>
  </div>
</div>

<header>
  <div class="container nav">
    <a href="#home" class="brand">
      🏠 New Horizon
      <small>WINDOWS</small>
    </a>

    <button class="menu-toggle"
      onclick="document.querySelector('nav').classList.toggle('open')">
      ☰
    </button>

    <nav>
      <a href="#home">Home</a>
      <a href="#about">About Us</a>
      <a href="#services">Services</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </nav>

    <a class="btn" href="tel:18446093419">☎ Call Now</a>
  </div>
</header>

<main>

<section class="hero" id="home">
  <div class="container hero-grid">
    <div>
      <span class="eyebrow">Clear Views. Better Spaces.</span>
      <h1>Bring More Light Into Your World.</h1>
      <p>
        Discover professional window solutions for your home
        and business with New Horizon Windows in Brooklyn, NY.
      </p>
      <div class="hero-actions">
        <a class="btn" href="tel:18446093419">☎ Call Now</a>
        <a class="btn light" href="#contact">Get In Touch</a>
      </div>
      <p>Installation · Replacement · Repair · Custom Windows</p>
    </div>

    <div class="hero-image">
      <img
        src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=1200&q=85"
        alt="Modern home with beautiful windows">
    </div>
  </div>
</section>

<section class="section" id="services">
  <div class="container">
    <div class="section-heading">
      <span class="eyebrow">What We Do</span>
      <h2>Our Window Services</h2>
      <p>Window solutions for residential and commercial properties.</p>
    </div>

    <div class="services">

      <div class="service-card">
        <div class="service-icon">🏠</div>
        <h3>Window Installation</h3>
        <p>Window installation options for new projects and property upgrades.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🔄</div>
        <h3>Window Replacement</h3>
        <p>Replace existing windows to refresh the look and function of your property.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🔧</div>
        <h3>Window Repair</h3>
        <p>Window repair services to help address common window issues.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🏡</div>
        <h3>Residential Windows</h3>
        <p>Window services for houses, apartments, and residential properties.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🏢</div>
        <h3>Commercial Windows</h3>
        <p>Window solutions for offices, storefronts, and commercial spaces.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">🪟</div>
        <h3>Custom Windows</h3>
        <p>Ask us about custom window options for your property's needs.</p>
      </div>

    </div>
  </div>
</section>

<section class="section about" id="about">
  <div class="container about-grid">

    <img
      src="https://images.unsplash.com/photo-1600566753086-00f18fb6b3ea?auto=format&fit=crop&w=1100&q=85"
      alt="Modern home interior with large windows">

    <div>
      <span class="eyebrow">About Our Business</span>
      <h2>A Clearer View Starts Here.</h2>
      <p>
        New Horizon Windows is a window installation service
        based in Brooklyn, New York. We provide window
        installation, replacement, repair, residential,
        commercial, and custom window services.
      </p>
      <p>
        Contact us to discuss your project and find the
        right window solution for your property.
      </p>

      <ul class="check-list">
        <li>Residential Window Services</li>
        <li>Commercial Window Services</li>
        <li>Window Installation & Replacement</li>
        <li>Window Repair & Custom Options</li>
      </ul>

      <a class="btn" href="#contact">Contact Us</a>
    </div>

  </div>
</section>

<section class="section" id="gallery">
  <div class="container">
    <div class="section-heading">
      <span class="eyebrow">Our Inspiration</span>
      <h2>Window & Property Gallery</h2>
      <p>Explore examples of modern windows and beautiful properties.</p>
    </div>

    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1600607687920-4e2a09cf159d?auto=format&fit=crop&w=900&q=85" alt="Bright room with windows">
      <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=900&q=85" alt="Modern house">
      <img src="https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?auto=format&fit=crop&w=900&q=85" alt="Modern interior">
      <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=900&q=85" alt="Beautiful living room">
      <img src="https://images.unsplash.com/photo-1600607687644-c7171b42498f?auto=format&fit=crop&w=900&q=85" alt="Residential property">
      <img src="https://images.unsplash.com/photo-1600607687920-4e2a09cf159d?auto=format&fit=crop&w=900&q=85" alt="Interior window view">
    </div>
  </div>
</section>

<section class="call-band">
  <div class="container">
    <div>
      <h2>Planning a Window Project?</h2>
      <p>Call New Horizon Windows to discuss your needs.</p>
    </div>
    <a class="btn light" href="tel:18446093419">☎ 18446093419</a>
  </div>
</section>

<section class="section contact" id="contact">
  <div class="container">

    <div class="section-heading">
      <span class="eyebrow">Get In Touch</span>
      <h2>Contact New Horizon Windows</h2>
      <p>We are located in Brooklyn, New York.</p>
    </div>

    <div class="contact-grid">

      <div class="contact-card">
        <h3>Business Information</h3>
        <p><strong>Phone:</strong><br>
          <a href="tel:18446093419">18446093419</a>
        </p>
        <p><strong>Address:</strong><br>
          20 Bleecker St, Brooklyn, NY 11221
        </p>
        <p><strong>Business Hours:</strong><br>
          Open 24 Hours (as listed on your Google profile)
        </p>
      </div>

      <div class="contact-card">
        <h3>Find Our Location</h3>
        <p>20 Bleecker St, Brooklyn, NY 11221</p>
        <a class="btn"
          target="_blank"
          rel="noopener"
          href="https://www.google.com/maps/search/?api=1&query=20+Bleecker+St%2C+Brooklyn%2C+NY+11221">
          View Google Maps
        </a>
        <p>For service information and project questions, please call us.</p>
      </div>

    </div>
  </div>
</section>

</main>

<footer>
  <div class="container">
    <span>© <span id="year"></span> New Horizon Windows. All Rights Reserved.</span>
    <span>Brooklyn, New York | 18446093419</span>
  </div>
</footer>

<script>
document.getElementById("year").textContent =
  new Date().getFullYear();

document.querySelectorAll("nav a").forEach(function(link) {
  link.addEventListener("click", function() {
    document.querySelector("nav").classList.remove("open");
  });
});
</script>

</body>
</html>
