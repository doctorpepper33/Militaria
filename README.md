<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jordan Chiasson | Militaria Collector & Traveling Museum</title>
  <style>
    :root {
      --bg: #111217;
      --panel: #1b1d25;
      --text: #f3f3f0;
      --muted: #c9c9c2;
      --accent: #d71920;
      --line: rgba(255,255,255,0.14);
      --radius: 22px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: #111217;
      color: var(--text);
      line-height: 1.6;
    }

    .container {
      width: min(1120px, calc(100% - 32px));
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      background: rgba(17,18,23,0.9);
      border-bottom: 1px solid var(--line);
    }

    nav {
      display: flex;
      justify-content: space-between;
      padding: 16px 0;
    }

    .nav-links a {
      color: var(--muted);
      margin-left: 18px;
      text-decoration: none;
    }

    section {
      padding: 56px 0;
      border-top: 1px solid var(--line);
    }

    h1 {
      font-size: clamp(2.7rem, 8vw, 5.8rem);
      line-height: 0.95;
      margin: 0 0 22px;
    }

    h2 {
      font-size: clamp(2rem, 5vw, 3.2rem);
    }

    .hero-grid, .contact-panel {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 32px;
      align-items: center;
    }

    .button {
      display: inline-block;
      background: var(--accent);
      color: white;
      padding: 13px 18px;
      border-radius: 999px;
      text-decoration: none;
      font-weight: bold;
      margin-right: 10px;
    }

    .card, .contact-box, .timeline-item {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 24px;
      margin-bottom: 18px;
    }

    .portrait-card img {
      width: 100%;
      border-radius: var(--radius);
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    footer {
      text-align: center;
      padding: 36px 0;
      color: var(--muted);
    }

    @media (max-width: 820px) {
      .hero-grid, .contact-panel, .cards {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="container">
      <nav>
        <strong>Jordan Chiasson</strong>
        <div class="nav-links">
          <a href="#about">About</a>
          <a href="#museum">Traveling Museum</a>
          <a href="#story">Helmet Story</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <p>Militaria Collector • Traveling Museum • Presentations</p>
          <h1>Jordan Chiasson</h1>
          <p>
            Jordan collects militaria and shares Canadian military history
            through hands-on presentations for schools, universities, and
            community groups.
          </p>
          <a class="button" href="mailto:chiasson.jordan@gmail.com">Email Jordan</a>
          <a class="button" href="tel:+15063780449">Call 1 (506) 378-0449</a>
        </div>

        <div class="portrait-card">
          <img src="https://static.wixstatic.com/media/7be6df_0cfc391b66d045aba1fd65ec265706ad~mv2.jpg/v1/fill/w_600,h_600,al_c,q_85/42349574_10160916733465711_4369420300673.jpg" alt="Jordan Chiasson" />
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <h2>About Jordan</h2>
        <p>
         
