<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chandan Yadav | Personal Website</title>
  <style>
    :root {
      --bg: #0b0f19;
      --card: #111827;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --accent: #38bdf8;
      --accent-hover: #0ea5e9;
      --border: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .container {
      width: 100%;
      max-width: 900px;
      margin: 0 auto;
      padding: 24px 20px;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 0;
      border-bottom: 1px solid var(--border);
    }

    .logo {
      font-weight: 700;
      font-size: 1.15rem;
      letter-spacing: -0.5px;
      color: var(--text);
      text-decoration: none;
    }

    .logo span {
      color: var(--accent);
    }

    nav a {
      color: var(--muted);
      text-decoration: none;
      margin-left: 20px;
      font-size: 0.95rem;
      transition: color 0.2s;
    }

    nav a:hover {
      color: var(--text);
    }

    .hero {
      padding: 72px 0 48px;
      text-align: left;
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.12);
      color: var(--accent);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      margin-bottom: 20px;
      border: 1px solid rgba(56, 189, 248, 0.25);
    }

    h1 {
      font-size: clamp(2.2rem, 5vw, 3.4rem);
      font-weight: 800;
      line-height: 1.15;
      letter-spacing: -1px;
      margin-bottom: 18px;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.1rem;
      max-width: 600px;
      margin-bottom: 32px;
    }

    .buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .btn {
      display: inline-block;
      padding: 12px 24px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: all 0.2s;
    }

    .btn-primary {
      background: var(--accent);
      color: #0b0f19;
    }

    .btn-primary:hover {
      background: var(--accent-hover);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      border-color: var(--muted);
    }

    .section-title {
      font-size: 1.4rem;
      margin: 48px 0 20px;
      font-weight: 700;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
      transition: transform 0.2s, border-color 0.2s;
    }

    .card:hover {
      transform: translateY(-3px);
      border-color: rgba(56, 189, 248, 0.4);
    }

    .card h3 {
      font-size: 1.1rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    footer {
      margin-top: auto;
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <a href="#" class="logo">Chandan<span>.</span></a>
      <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero" id="about">
        <div class="badge">Welcome to my corner of the web</div>
        <h1>Hi, I'm Chandan Yadav.</h1>
        <p>
          Welcome to <strong>yadavchandan.com.np</strong>. I build digital projects, explore modern web technologies, and share my work online.
        </p>
        <div class="buttons">
          <a href="#projects" class="btn btn-primary">Explore My Work</a>
          <a href="https://github.com" target="_blank" class="btn btn-secondary">GitHub Profile</a>
        </div>
      </section>

      <section id="projects">
        <h2 class="section-title">Featured Highlights</h2>
        <div class="grid">
          <div class="card">
            <h3>Personal Portfolio</h3>
            <p>Custom domain hosted on GitHub Pages with Cloudflare DNS and full HTTPS security.</p>
          </div>
          <div class="card">
            <h3>Web Development</h3>
            <p>Building clean, responsive, and fast websites designed for both mobile and desktop screens.</p>
          </div>
          <div class="card">
            <h3>Future Projects</h3>
            <p>More tools, experiments, and creative ideas coming soon. Stay tuned for updates!</p>
          </div>
        </div>
      </section>

      <section id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="card">
          <h3>Let's Connect</h3>
          <p style="margin-bottom: 16px;">
            Want to collaborate or say hello? Reach out via email or check out my repositories on GitHub.
          </p>
          <a href="mailto:hello@yadavchandan.com.np" class="btn btn-secondary">Send an Email</a>
        </div>
      </section>
    </main>

    <footer>
      <p>&copy; 2026 Chandan Yadav &bull; yadavchandan.com.np</p>
    </footer>
  </div>
</body>
</html>
