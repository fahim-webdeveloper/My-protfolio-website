<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Fahim Munayer | Web Developer</title>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    :root {
      --bg: #05070d;
      --card: #0b101a;
      --border: #1b2638;
      --text: #f8fafc;
      --muted: #94a3b8;
      --cyan: #00e5ff;
      --purple: #8b5cf6;
    }

    body {
      font-family: "Inter", sans-serif;
      background: var(--bg);
      color: var(--text);
      overflow-x: hidden;
    }

    body::before {
      content: "";
      position: fixed;
      width: 500px;
      height: 500px;
      background: var(--purple);
      filter: blur(180px);
      opacity: .12;
      top: -200px;
      right: -150px;
      pointer-events: none;
    }

    body::after {
      content: "";
      position: fixed;
      width: 450px;
      height: 450px;
      background: var(--cyan);
      filter: blur(180px);
      opacity: .08;
      bottom: -200px;
      left: -150px;
      pointer-events: none;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      width: 90%;
      max-width: 1200px;
      margin: auto;
    }

    /* ================= NAVBAR ================= */

    nav {
      display: fixed;
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 999;
      backdrop-filter: blur(18px);
      background: rgba(5, 7, 13, .75);
      border-bottom: 1px solid rgba(255,255,255,.05);
    }

    .nav {
      height: 75px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-size: 25px;
      font-weight: 800;
    }

    .logo span {
      color: var(--cyan);
    }

    .nav-links {
      display: flex;
      gap: 30px;
      list-style: none;
    }

    .nav-links a {
      color: var(--muted);
      font-size: 14px;
      transition: .3s;
    }

    .nav-links a:hover {
      color: var(--cyan);
    }

    .menu {
      display: none;
      font-size: 28px;
      cursor: pointer;
    }

    /* ================= HERO ================= */

    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding-top: 80px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr .85fr;
      gap: 60px;
      align-items: center;
    }

    .available {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 9px 15px;
      border: 1px solid #1f3448;
      background: rgba(0,229,255,.04);
      border-radius: 50px;
      color: #9eefff;
      font-size: 13px;
      margin-bottom: 22px;
    }

    .available i {
      width: 8px;
      height: 8px;
      background: #22c55e;
      border-radius: 50%;
      box-shadow: 0 0 12px #22c55e;
    }

    .hero h1 {
      font-size: clamp(45px, 7vw, 80px);
      line-height: 1.02;
      letter-spacing: -3px;
    }

    .gradient {
      background: linear-gradient(
        90deg,
        var(--cyan),
        var(--purple)
      );
      -webkit-background-clip: text;
      color: transparent;
    }

    .hero p {
      color: var(--muted);
      max-width: 650px;
      font-size: 17px;
      line-height: 1.8;
      margin: 25px 0;
    }

    .buttons {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }

    .btn {
      padding: 14px 23px;
      border-radius: 9px;
      font-weight: 700;
      display: inline-block;
      transition: .3s;
    }

    .primary {
      background: var(--cyan);
      color: #031017;
    }

    .primary:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 35px rgba(0,229,255,.2);
    }

    .outline {
      border: 1px solid var(--border);
    }

    .outline:hover {
      border-color: var(--cyan);
      color: var(--cyan);
      transform: translateY(-4px);
    }

    /* ================= PROFILE ================= */

    .profile-wrapper {
      position: relative;
      width: 350px;
      height: 350px;
      margin: auto;
    }

    .profile-ring {
      position: absolute;
      inset: 0;
      border-radius: 50%;
      border: 2px solid rgba(0,229,255,.4);
      animation: spin 10s linear infinite;
    }

    .profile-ring::before {
      content: "";
      position: absolute;
      width: 14px;
      height: 14px;
      background: var(--cyan);
      border-radius: 50%;
      top: -7px;
      left: 50%;
      box-shadow: 0 0 25px var(--cyan);
    }

    .profile {
      position: absolute;
      inset: 25px;
      border-radius: 50%;
      background:
        radial-gradient(circle at 50% 30%, #24364f, #0a0f18 65%);
      border: 1px solid #25344a;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 100px;
      box-shadow:
        0 0 80px rgba(0,229,255,.12),
        inset 0 0 50px rgba(255,255,255,.03);
    }

    .profile-text {
      position: absolute;
      bottom: 5px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(10,15,24,.9);
      border: 1px solid var(--border);
      padding: 12px 20px;
      border-radius: 12px;
      white-space: nowrap;
      backdrop-filter: blur(10px);
    }

    .profile-text strong {
      display: block;
      text-align: center;
    }

    .profile-text small {
      color: var(--cyan);
    }

    @keyframes spin {
      from { transform: rotate(0); }
      to { transform: rotate(360deg); }
    }

    /* ================= STATS ================= */

    .stats {
      display: grid;
      grid-template-columns: repeat(4,1fr);
      gap: 15px;
      margin-top: 30px;
    }

    .stat {
      padding: 22px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      text-align: center;
    }

    .stat h3 {
      color: var(--cyan);
      font-size: 28px;
    }

    .stat p {
      color: var(--muted);
      font-size: 12px;
      margin: 0;
    }

    /* ================= SECTIONS ================= */

    section {
      padding: 110px 0;
    }

    .section-title {
      text-align: center;
      margin-bottom: 55px;
    }

    .section-title h2 {
      font-size: 43px;
      margin-bottom: 12px;
    }

    .section-title span {
      color: var(--cyan);
    }

    .section-title p {
      color: var(--muted);
    }

    /* ================= SERVICES ================= */

    .services {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 20px;
    }

    .card {
      padding: 32px;
      background: rgba(11,16,26,.8);
      border: 1px solid var(--border);
      border-radius: 16px;
      transition: .35s;
    }

    .card:hover {
      transform: translateY(-8px);
      border-color: var(--cyan);
      box-shadow: 0 15px 50px rgba(0,229,255,.06);
    }

    .icon {
      font-size: 38px;
      margin-bottom: 18px;
    }

    .card h3 {
      margin-bottom: 10px;
    }

    .card p {
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    /* ================= ABOUT ================= */

    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 70px;
      align-items: center;
    }

    .about h2 {
      font-size: 42px;
      margin-bottom: 20px;
    }

    .about p {
      color: var(--muted);
      line-height: 1.8;
      margin-bottom: 15px;
    }

    .skills {
      display: grid;
      gap: 20px;
    }

    .skill-top {
      display: flex;
      justify-content: space-between;
      margin-bottom: 8px;
      font-size: 14px;
    }

    .skill-top span:last-child {
      color: var(--cyan);
    }

    .bar {
      height: 8px;
      background: #172033;
      border-radius: 10px;
      overflow: hidden;
    }

    .progress {
      height: 100%;
      background: linear-gradient(
        90deg,
        var(--cyan),
        var(--purple)
      );
      border-radius: 10px;
    }

    /* ================= PROJECTS ================= */

    .projects {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 22px;
    }

    .project {
      overflow: hidden;
      border: 1px solid var(--border);
      background: var(--card);
      border-radius: 16px;
      transition: .3s;
    }

    .project:hover {
      transform: translateY(-7px);
      border-color: var(--cyan);
    }

    .project-img {
      height: 210px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 65px;
      background:
        radial-gradient(circle at center,
        #172b42,
        #090d15);
    }

    .project-content {
      padding: 25px;
    }

    .project-content p {
      color: var(--muted);
      font-size: 14px;
      margin: 8px 0 15px;
    }

    .tags {
      display: flex;
      gap: 7px;
      flex-wrap: wrap;
    }

    .tag {
      padding: 5px 9px;
      border-radius: 5px;
      background: #131d2c;
      color: #67e8f9;
      font-size: 11px;
    }

    /* ================= PRICING ================= */

    .pricing {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 20px;
    }

    .price-card {
      padding: 35px;
      border: 1px solid var(--border);
      background: var(--card);
      border-radius: 17px;
      position: relative;
    }

    .price-card.featured {
      border-color: var(--cyan);
      transform: scale(1.03);
    }

    .popular {
      position: absolute;
      top: 15px;
      right: 15px;
      font-size: 10px;
      background: var(--cyan);
      color: #001018;
      padding: 6px 9px;
      border-radius: 5px;
      font-weight: 800;
    }

    .price {
      font-size: 40px;
      margin: 18px 0;
    }

    .price span {
      font-size: 13px;
      color: var(--muted);
    }

    .features {
      list-style: none;
      margin-bottom: 25px;
    }

    .features li {
      color: var(--muted);
      margin: 12px 0;
      font-size: 14px;
    }

    .features li::before {
      content: "✓";
      color: var(--cyan);
      margin-right: 10px;
    }

    /* ================= TESTIMONIALS ================= */

    .testimonials {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 20px;
    }

    .testimonial {
      padding: 30px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 15px;
    }

    .stars {
      color: #facc15;
      margin-bottom: 15px;
    }

    .testimonial p {
      color: var(--muted);
      font-size: 14px;
      line-height: 1.8;
    }

    .client {
      margin-top: 20px;
      font-weight: 700;
    }

    .client small {
      display: block;
      color: var(--cyan);
      font-weight: 400;
      margin-top: 3px;
    }

    /* ================= CONTACT ================= */

    .contact-grid {
      display: grid;
      grid-template-columns: .8fr 1.2fr;
      gap: 30px;
    }

    .contact-info,
    .contact-form {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 35px;
      border-radius: 17px;
    }

    .contact-info h3 {
      font-size: 25px;
      margin-bottom: 15px;
    }

    .contact-info p {
      color: var(--muted);
      margin-bottom: 25px;
    }

    .contact-item {
      padding: 15px 0;
      border-bottom: 1px solid #172033;
    }

    .contact-item span {
      display: block;
      color: var(--muted);
      font-size: 12px;
      margin-bottom: 3px;
    }

    .contact-form {
      display: grid;
      gap: 15px;
    }

    input,
    textarea,
    select {
      width: 100%;
      padding: 15px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #070b12;
      color: white;
      outline: none;
      font-family: inherit;
    }

    textarea {
      min-height: 140px;
      resize: vertical;
    }

    input:focus,
    textarea:focus,
    select:focus {
      border-color: var(--cyan);
    }

    /* ================= SOCIAL ================= */

    .socials {
      display: flex;
      gap: 10px;
      margin-top: 25px;
    }

    .social {
      width: 42px;
      height: 42px;
      border: 1px solid var(--border);
      border-radius: 9px;
      display: flex;
      justify-content: center;
      align-items: center;
      transition: .3s;
      font-size: 14px;
    }

    .social:hover {
      color: var(--cyan);
      border-color: var(--cyan);
      transform: translateY(-3px);
    }

    /* ================= WHATSAPP ================= */

    .whatsapp {
      position: fixed;
      right: 22px;
      bottom: 22px;
      width: 58px;
      height: 58px;
      background: #25d366;
      color: white;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 27px;
      z-index: 1000;
      box-shadow: 0 8px 30px rgba(37,211,102,.3);
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%,100% {
        box-shadow: 0 0 0 0 rgba(37,211,102,.4);
      }

      50% {
        box-shadow: 0 0 0 12px rgba(37,211,102,0);
      }
    }

    /* ================= FOOTER ================= */

    footer {
      border-top: 1px solid var(--border);
      padding: 30px 0;
      text-align: center;
      color: var(--muted);
      font-size: 13px;
    }

    /* ================= MOBILE ================= */

    @media(max-width: 850px) {

      .nav-links {
        position: absolute;
        top: 75px;
        left: 0;
        width: 100%;
        background: #05070d;
        flex-direction: column;
        align-items: center;
        padding: 25px;
        display: none;
      }

      .nav-links.active {
        display: flex;
      }

      .menu {
        display: block;
      }

      .hero-grid,
      .about-grid,
      .contact-grid {
        grid-template-columns: 1fr;
      }

      .profile-wrapper {
        width: 280px;
        height: 280px;
      }

      .services,
      .projects,
      .pricing,
      .testimonials {
        grid-template-columns: 1fr;
      }

      .price-card.featured {
        transform: none;
      }

      .stats {
        grid-template-columns: repeat(2,1fr);
      }

      section {
        padding: 80px 0;
      }

      .section-title h2 {
        font-size: 35px;
      }
    }
  </style>
</head>

<body>

<!-- ================= NAVBAR ================= -->

<nav>
  <div class="container nav">

    <a href="#home" class="logo">
      Fahim<span> Munayer </span> 
    </a>

    <ul class="nav-links" id="navLinks">
      <li><a href="#home">Home</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>

    <div class="menu" onclick="toggleMenu()">☰</div>

  </div>
</nav>


<!-- ================= HERO ================= -->

<section class="hero" id="home">

  <div class="container hero-grid">

    <div>

      <div class="available">
        <i></i>
        Available for freelance projects
      </div>

      <h1>
        I Build
        <span class="gradient">Modern</span><br>
        Digital Experiences.
      </h1>

      <p>
        I'm Fahim Munayer, a web developer helping businesses,
        startups and personal brands build fast, beautiful and
        high-converting websites.
      </p>

      <div class="buttons">

        <a href="#projects" class="btn primary">
          View My Work →
        </a>

        <a href="#contact" class="btn outline">
          Start a Project
        </a>

      </div>

      <div class="stats">

        <div class="stat">
          <h3>50+</h3>
          <p>Projects</p>
        </div>

        <div class="stat">
          <h3>30+</h3>
          <p>Happy Clients</p>
        </div>

        <div class="stat">
          <h3>15+</h3>
          <p>Years Experience</p>
        </div>

        <div class="stat">
          <h3>24/7</h3>
          <p>Support</p>
        </div>

      </div>

    </div>


    <!-- PROFILE -->

    <div class="profile-wrapper">

      <div class="profile-ring"></div>

      <div class="profile">
        👨‍💻
      </div>

      <div class="profile-text">
        <strong>Fahim Munayer</strong>
        <small>Web Developer</small>
      </div>

    </div>

  </div>

</section>


<!-- ================= SERVICES ================= -->

<section id="services">

  <div class="container">

    <div class="section-title">
      <h2>My <span>Services</span></h2>
      <p>Professional solutions for your digital business.</p>
    </div>

    <div class="services">

      <div class="card">
        <div class="icon">💻</div>
        <h3>Web Development</h3>
        <p>
          Modern, scalable and responsive websites
          developed with clean code.
        </p>
      </div>

      <div class="card">
        <div class="icon">🎨</div>
        <h3>UI/UX Design</h3>
        <p>
          Clean interfaces designed around your
          customers and business goals.
        </p>
      </div>

      <div class="card">
        <div class="icon">🛒</div>
        <h3>E-Commerce</h3>
        <p>
          Professional online stores designed to
          help businesses sell online.
        </p>
      </div>

      <div class="card">
        <div class="icon">⚡</div>
        <h3>Speed Optimization</h3>
        <p>
          Improve loading speed, performance and
          overall user experience.
        </p>
      </div>

      <div class="card">
        <div class="icon">📱</div>
        <h3>Mobile Responsive</h3>
        <p>
          Your website will look great on phones,
          tablets and desktops.
        </p>
      </div>

      <div class="card">
        <div class="icon">🔧</div>
        <h3>Maintenance</h3>
        <p>
          Continuous updates, improvements and
          technical support.
        </p>
      </div>

    </div>

  </div>

</section>


<!-- ================= ABOUT ================= -->

<section id="about">

  <div class="container about-grid">

    <div class="about">

      <h2>
        Let's Turn Your
        <span class="gradient">Idea</span>
        Into Reality.
      </h2>

      <p>
        I specialize in building modern websites that
        combine beautiful design with strong performance.
      </p>

      <p>
        Whether you need a personal portfolio, business
        website, online store or custom web application,
        I can help bring your idea to life.
      </p>

      <a href="#contact" class="btn primary">
        Work With Me
      </a>

    </div>


    <div class="skills">

      <div>
        <div class="skill-top">
          <span>HTML / CSS</span>
          <span>95%</span>
        </div>
        <div class="bar">
          <div class="progress" style="width:95%"></div>
        </div>
      </div>

      <div>
        <div class="skill-top">
          <span>JavaScript</span>
          <span>90%</span>
        </div>
        <div class="bar">
          <div class="progress" style="width:90%"></div>
        </div>
      </div>

      <div>
        <div class="skill-top">
          <span>React.js</span>
          <span>85%</span>
        </div>
        <div class="bar">
          <div class="progress" style="width:85%"></div>
        </div>
      </div>

      <div>
        <div class="skill-top">
          <span>Node.js</span>
          <span>80%</span>
        </div>
        <div class="bar">
          <div class="progress" style="width:80%"></div>
        </div>
      </div>

    </div>

  </div>

</section>


<!-- ================= PROJECTS ================= -->

<section id="projects">

  <div class="container">

    <div class="section-title">
      <h2>Featured <span>Projects</span></h2>
      <p>A selection of my recent work.</p>
    </div>

    <div class="projects">

      <div class="project">
        <div class="project-img">🛍️</div>

        <div class="project-content">
          <h3>E-Commerce Store</h3>
          <p>
            Modern online shopping experience for
            a growing business.
          </p>

          <div class="tags">
            <span class="tag">React</span>
            <span class="tag">Node.js</span>
            <span class="tag">MongoDB</span>
          </div>
        </div>
      </div>


      <div class="project">
        <div class="project-img">🏢</div>

        <div class="project-content">
          <h3>Business Website</h3>
          <p>
            Professional corporate website focused
            on generating leads.
          </p>

          <div class="tags">
            <span class="tag">HTML</span>
            <span class="tag">CSS</span>
            <span class="tag">JavaScript</span>
          </div>
        </div>
      </div>


      <div class="project">
        <div class="project-img">📊</div>

        <div class="project-content">
          <h3>Admin Dashboard</h3>
          <p>
            Powerful dashboard interface for
            managing business information.
          </p>

          <div class="tags">
            <span class="tag">React</span>
            <span class="tag">API</span>
            <span class="tag">Node.js</span>
          </div>
        </div>
      </div>

    </div>

  </div>

</section>


<!-- ================= PRICING ================= -->

<section id="pricing">

  <div class="container">

    <div class="section-title">
      <h2>Simple <span>Pricing</span></h2>
      <p>Choose the package that fits your project.</p>
    </div>

    <div class="pricing">

      <div class="price-card">

        <h3>Starter</h3>

        <div class="price">
          $99
          <span>/ project</span>
        </div>

        <ul class="features">
          <li>1-3 Page Website</li>
          <li>Responsive Design</li>
          <li>Basic SEO</li>
          <li>Contact Section</li>
          <li>Fast Delivery</li>
        </ul>

        <a href="#contact" class="btn outline">
          Choose Plan
        </a>

      </div>


      <div class="price-card featured">

        <div class="popular">POPULAR</div>

        <h3>Professional</h3>

        <div class="price">
          $249
          <span>/ project</span>
        </div>

        <ul class="features">
          <li>5-8 Page Website</li>
          <li>Premium UI/UX</li>
          <li>SEO Optimization</li>
          <li>Animations</li>
          <li>Contact Form</li>
          <li>30 Days Support</li>
        </ul>

        <a href="#contact" class="btn primary">
          Choose Plan
        </a>

      </div>


      <div class="price-card">

        <h3>Business</h3>

        <div class="price">
          $499+
          <span>/ project</span>
        </div>

        <ul class="features">
          <li>Custom Web Application</li>
          <li>E-Commerce</li>
          <li>Backend Integration</li>
          <li>Database</li>
          <li>Advanced SEO</li>
          <li>90 Days Support</li>
        </ul>

        <a href="#contact" class="btn outline">
          Choose Plan
        </a>

      </div>

    </div>

  </div>

</section>


<!-- ================= TESTIMONIALS ================= -->

<section>

  <div class="container">

    <div class="section-title">
      <h2>Client <span>Reviews</span></h2>
      <p>What clients say about working with me.</p>
    </div>

    <div class="testimonials">

      <div class="testimonial">
        <div class="stars">★★★★★</div>
        <p>
          "Amazing work! The website looks modern,
          professional and works perfectly on mobile."
        </p>

        <div class="client">
          Alex Rahman
          <small>Business Owner</small>
        </div>
      </div>


      <div class="testimonial">
        <div class="stars">★★★★★</div>
        <p>
          "Very professional developer. Communication
          was excellent and the project was delivered
          smoothly."
        </p>

        <div class="client">
          Sarah Ahmed
          <small>Entrepreneur</small>
        </div>
      </div>


      <div class="testimonial">
        <div class="stars">★★★★★</div>
        <p>
          "Exactly what I wanted. The design is clean,
          fast and looks amazing."
        </p>

        <div class="client">
          Daniel Khan
          <small>Startup Founder</small>
        </div>
      </div>

    </div>

  </div>

</section>


<!-- ================= CONTACT ================= -->

<section id="contact">

  <div class="container">

    <div class="section-title">
      <h2>Let's Work <span>Together</span></h2>
      <p>Have a project? Tell me about it.</p>
    </div>

    <div class="contact-grid">

      <div class="contact-info">

        <h3>Let's build something great.</h3>

        <p>
          Send me a message and I'll get back to you
          as soon as possible.
        </p>

        <div class="contact-item">
          <span>Email</span>
          fahim.alwaysit@email.com
        </div>

        <div class="contact-item">
          <span>WhatsApp</span>
          +880 1622515378
        </div>

        <div class="contact-item">
          <span>Location</span>
          Dhaka, Bangladesh
        </div>

        <div class="socials">

          <a class="social"
             href="https://facebook.com/"
             target="_blank">
            f
          </a>

          <a class="social"
             href="https://instagram.com/"
             target="_blank">
            ◎
          </a>

          <a class="social"
             href="https://github.com/"
             target="_blank">
            Git
          </a>

          <a class="social"
             href="https://linkedin.com/"
             target="_blank">
            in
          </a>

        </div>

      </div>


      <form
        class="contact-form"
        onsubmit="sendMessage(event)"
      >

        <input
          type="text"
          id="name"
          placeholder="Your Name"
          required
        >

        <input
          type="email"
          id="email"
          placeholder="Your Email"
          required
        >

        <select id="service">
          <option value="">Select Service</option>
          <option>Web Development</option>
          <option>Business Website</option>
          <option>E-Commerce</option>
          <option>UI/UX Design</option>
          <option>Website Maintenance</option>
        </select>

        <textarea
          id="message"
          placeholder="Tell me about your project..."
          required
        ></textarea>

        <button class="btn primary" type="submit">
          Send Message →
        </button>

      </form>

    </div>

  </div>

</section>


<!-- ================= WHATSAPP ================= -->



<!-- ================= FOOTER ================= -->

<footer>
  <div class="container">
    © 2026 Fahim Munayer — Web Developer.
    All Rights Reserved.
  </div>
</footer>


<script>

  /* MOBILE MENU */

  function toggleMenu() {
    document
      .getElementById("navLinks")
      .classList.toggle("active");
  }

  document
    .querySelectorAll(".nav-links a")
    .forEach(link => {

      link.addEventListener("click", () => {

        document
          .getElementById("navLinks")
          .classList.remove("active");

      });

    });


  /* CONTACT FORM */

  function sendMessage(event) {

    event.preventDefault();

    const name =
      document.getElementById("name").value;

    const service =
      document.getElementById("service").value;

    const message =
      document.getElementById("message").value;

    const phone = "8801622515378";

    const text =
      Hello Fahim!%0A%0A +
      Name: ${name}%0A +
      Service: ${service}%0A +
      Project: ${message};

    window.open(
      https://wa.me/${phone}?text=${text},
      "_blank"
    );
  }

</script>

</body>
</html>
