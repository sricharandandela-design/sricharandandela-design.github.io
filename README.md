```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <title>Sricharan Dandela — Product & Industrial Designer</title>
  <meta
    name="description"
    content="Portfolio of Sricharan Dandela, a product and industrial designer creating thoughtful, functional and user-focused products."
  />

  <style>
    :root {
      --bg: #f4f3ef;
      --text: #111111;
      --muted: #6d6d68;
      --line: #d8d7d1;
      --card: #e8e7e1;
      --accent: #ff4d00;
      --white: #ffffff;
      --max: 1400px;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.4;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img {
      width: 100%;
      display: block;
    }

    /* ---------- NAVIGATION ---------- */

    nav {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 100;
      padding: 22px 4vw;
      display: flex;
      justify-content: space-between;
      align-items: center;
      mix-blend-mode: multiply;
    }

    .logo {
      font-size: 17px;
      font-weight: 700;
      letter-spacing: -0.04em;
    }

    .nav-links {
      display: flex;
      gap: 28px;
      font-size: 13px;
    }

    .nav-links a {
      position: relative;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 0;
      height: 1px;
      background: var(--text);
      transition: width 0.3s ease;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    /* ---------- HERO ---------- */

    .hero {
      min-height: 100vh;
      padding: 150px 4vw 60px;
      max-width: var(--max);
      margin: auto;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .hero-label {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--muted);
    }

    .hero-title {
      max-width: 1250px;
      font-size: clamp(58px, 10vw, 150px);
      line-height: 0.88;
      letter-spacing: -0.075em;
      font-weight: 600;
      margin: 80px 0;
    }

    .hero-title span {
      color: var(--accent);
    }

    .hero-bottom {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 40px;
    }

    .hero-description {
      max-width: 480px;
      font-size: 18px;
      letter-spacing: -0.02em;
    }

    .scroll-note {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--muted);
    }

    /* ---------- SECTIONS ---------- */

    section {
      max-width: var(--max);
      margin: auto;
      padding: 130px 4vw;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-top: 1px solid var(--line);
      padding-top: 18px;
      margin-bottom: 60px;
    }

    .section-number {
      font-size: 12px;
      color: var(--muted);
    }

    .section-title {
      font-size: clamp(36px, 5vw, 72px);
      line-height: 0.95;
      letter-spacing: -0.06em;
      font-weight: 500;
    }

    /* ---------- PROJECT GRID ---------- */

    .projects {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 80px 24px;
    }

    .project {
      cursor: pointer;
    }

    .project:nth-child(even) {
      margin-top: 160px;
    }

    .project-image {
      aspect-ratio: 4 / 3;
      overflow: hidden;
      background: var(--card);
    }

    .project-image img {
      height: 100%;
      object-fit: cover;
      transition: transform 0.7s cubic-bezier(.2,.7,.2,1);
    }

    .project:hover .project-image img {
      transform: scale(1.04);
    }

    .project-info {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      padding-top: 16px;
      border-bottom: 1px solid var(--line);
      padding-bottom: 18px;
    }

    .project-name {
      font-size: 23px;
      letter-spacing: -0.04em;
    }

    .project-type {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
      text-align: right;
    }

    /* ---------- ABOUT ---------- */

    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
    }

    .about-large {
      font-size: clamp(32px, 4vw, 58px);
      line-height: 1;
      letter-spacing: -0.055em;
    }

    .about-text {
      max-width: 520px;
      color: #44443f;
      font-size: 17px;
    }

    .skills {
      margin-top: 50px;
      border-top: 1px solid var(--line);
    }

    .skill {
      display: flex;
      justify-content: space-between;
      padding: 18px 0;
      border-bottom: 1px solid var(--line);
      font-size: 14px;
    }

    .skill span:last-child {
      color: var(--muted);
    }

    /* ---------- CONTACT ---------- */

    .contact {
      min-height: 80vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .contact-title {
      font-size: clamp(60px, 11vw, 160px);
      line-height: 0.82;
      letter-spacing: -0.08em;
      max-width: 1200px;
    }

    .contact-title span {
      color: var(--accent);
    }

    .contact-bottom {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 40px;
    }

    .email {
      font-size: clamp(24px, 3vw, 42px);
      letter-spacing: -0.04em;
      border-bottom: 2px solid var(--text);
      padding-bottom: 4px;
    }

    .socials {
      display: flex;
      gap: 20px;
      font-size: 13px;
    }

    /* ---------- FOOTER ---------- */

    footer {
      border-top: 1px solid var(--line);
      max-width: var(--max);
      margin: auto;
      padding: 25px 4vw;
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--muted);
    }

    /* ---------- MOBILE ---------- */

    @media (max-width: 700px) {

      nav {
        padding: 18px 5vw;
      }

      .nav-links {
        gap: 14px;
      }

      .hero {
        padding: 120px 5vw 40px;
      }

      .hero-title {
        margin: 60px 0;
        font-size: clamp(54px, 17vw, 100px);
      }

      .hero-bottom {
        flex-direction: column;
        align-items: flex-start;
      }

      section {
        padding: 90px 5vw;
      }

      .section-header {
        margin-bottom: 40px;
      }

      .projects {
        grid-template-columns: 1fr;
        gap: 60px;
      }

      .project:nth-child(even) {
        margin-top: 0;
      }

      .about-grid {
        grid-template-columns: 1fr;
        gap: 50px;
      }

      .contact {
        min-height: 75vh;
      }

      .contact-bottom {
        flex-direction: column;
        align-items: flex-start;
      }

      footer {
        padding: 20px 5vw;
      }
    }
  </style>
</head>

<body>

  <!-- NAVIGATION -->
  <nav>
    <a href="#" class="logo">SRICHARAN DANDELA</a>

    <div class="nav-links">
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>


  <!-- HERO -->
  <header class="hero">

    <div class="hero-label">
      Product / Industrial Design
    </div>

    <h1 class="hero-title">
      Designing<br>
      objects with<br>
      <span>purpose.</span>
    </h1>

    <div class="hero-bottom">

      <p class="hero-description">
        I’m Sricharan Dandela, a product and industrial designer
        creating thoughtful products that balance function,
        usability and form.
      </p>

      <div class="scroll-note">
        ↓ Scroll to explore
      </div>

    </div>

  </header>


  <!-- WORK -->
  <section id="work">

    <div class="section-header">
      <h2 class="section-title">Selected Work</h2>
      <span class="section-number">01 — 03</span>
    </div>

    <div class="projects">

      <!-- PROJECT 01 -->
      <article class="project">

        <div class="project-image">
          <img
            src="https://images.unsplash.com/photo-1586023492125-27b2c045efd7?auto=format&fit=crop&w=1600&q=85"
            alt="Product design project"
          />
        </div>

        <div class="project-info">
          <div class="project-name">
            Project One
          </div>

          <div class="project-type">
            Product Design<br>
            2026
          </div>
        </div>

      </article>


      <!-- PROJECT 02 -->
      <article class="project">

        <div class="project-image">
          <img
            src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?auto=format&fit=crop&w=1600&q=85"
            alt="Industrial design project"
          />
        </div>

        <div class="project-info">
          <div class="project-name">
            Project Two
          </div>

          <div class="project-type">
            Industrial Design<br>
            2026
          </div>
        </div>

      </article>


      <!-- PROJECT 03 -->
      <article class="project">

        <div class="project-image">
          <img
            src="https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?auto=format&fit=crop&w=1600&q=85"
            alt="Contemporary product design"
          />
        </div>

        <div class="project-info">
          <div class="project-name">
            Project Three
          </div>

          <div class="project-type">
            Concept Development<br>
            2026
          </div>
        </div>

      </article>


      <!-- PROJECT 04 -->
      <article class="project">

        <div class="project-image">
          <img
            src="https://images.unsplash.com/photo-1493663284031-b7e3aefcae8e?auto=format&fit=crop&w=1600&q=85"
            alt="Furniture and product design"
          />
        </div>

        <div class="project-info">
          <div class="project-name">
            Project Four
          </div>

          <div class="project-type">
            Product Development<br>
            2026
          </div>
        </div>

      </article>

    </div>

  </section>


  <!-- ABOUT -->
  <section id="about">

    <div class="section-header">
      <h2 class="section-title">About</h2>
      <span class="section-number">02</span>
    </div>

    <div class="about-grid">

      <div class="about-large">
        I create products that are
        useful, considered and built
        around people.
      </div>

      <div class="about-text">

        <p>
          I’m Sricharan Dandela, a product and industrial designer
          interested in the relationship between people, objects
          and the environments around them.
        </p>

        <br>

        <p>
          My approach combines research, creative exploration,
          visual thinking and practical problem solving to develop
          products that are both meaningful and functional.
        </p>

        <div class="skills">

          <div class="skill">
            <span>01</span>
            <span>Product Design</span>
          </div>

          <div class="skill">
            <span>02</span>
            <span>Industrial Design</span>
          </div>

          <div class="skill">
            <span>03</span>
            <span>Concept Development</span>
          </div>

          <div class="skill">
            <span>04</span>
            <span>3D / CAD</span>
          </div>

          <div class="skill">
            <span>05</span>
            <span>Prototyping</span>
          </div>

        </div>

      </div>

    </div>

  </section>


  <!-- CONTACT -->
  <section id="contact" class="contact">

    <div class="section-header">
      <h2 class="section-title">Contact</h2>
      <span class="section-number">03</span>
    </div>

    <h2 class="contact-title">
      Have a product<br>
      <span>in mind?</span>
    </h2>

    <div class="contact-bottom">

      <!-- Replace with your real email -->
      <a class="email" href="mailto:your@email.com">
        your@email.com
      </a>

      <div class="socials">
        <a href="#" target="_blank">LinkedIn ↗</a>
        <a href="#" target="_blank">Instagram ↗</a>
        <a href="#" target="_blank">Behance ↗</a>
      </div>

    </div>

  </section>


  <!-- FOOTER -->
  <footer>
    <span>© 2026 Sricharan Dandela</span>
    <span>Product / Industrial Design</span>
  </footer>


  <!-- SMALL INTERACTION -->
  <script>
    // Smooth reveal animation
    const elements = document.querySelectorAll(
      ".project, .about-large, .about-text, .contact-title"
    );

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.style.opacity = "1";
            entry.target.style.transform = "translateY(0)";
          }
        });
      },
      { threshold: 0.12 }
    );

    elements.forEach((el) => {
      el.style.opacity = "0";
      el.style.transform = "translateY(30px)";
      el.style.transition =
        "opacity 0.8s ease, transform 0.8s cubic-bezier(.2,.7,.2,1)";

      observer.observe(el);
    });
  </script>

</body>
</html>
```
