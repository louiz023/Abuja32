# Abuja32
Abuja32 Football Tournament website


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#08130f">
  <meta name="description" content="Abuja32 — Abuja's 32-team, 11-a-side knockout football tournament. Register your team.">
  <title>ABUJA32 — The City. The Game.</title>
  <style>
    :root {
      --bg: #08130f;
      --panel: #101f18;
      --green: #b8ff45;
      --white: #f5f7f2;
      --muted: #a5b2a9;
      --line: rgba(255,255,255,.12);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--white);
      font-family: Arial, Helvetica, sans-serif;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1120px, 90%); margin: auto; }
    header {
      border-bottom: 1px solid var(--line);
      padding: 20px 0;
    }
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }
    .logo { font-size: 25px; font-weight: 950; letter-spacing: -1px; }
    .logo span { color: var(--green); }
    .navlinks { display: flex; gap: 25px; color: var(--muted); font-size: 14px; }
    .navlinks a:hover { color: var(--green); }
    .button {
      display: inline-block;
      background: var(--green);
      color: #10180c;
      font-weight: 800;
      padding: 14px 20px;
      border-radius: 6px;
      border: 0;
      cursor: pointer;
    }
    .hero {
      padding: 95px 0 85px;
      background:
        radial-gradient(ellipse at 85% 15%, rgba(184,255,69,.14), transparent 35%),
        linear-gradient(135deg, #08130f 40%, #10251a);
    }
    .eyebrow {
      color: var(--green);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 3px;
      text-transform: uppercase;
    }
    h1 {
      font-size: clamp(54px, 10vw, 105px);
      line-height: .91;
      letter-spacing: -6px;
      margin: 22px 0;
      max-width: 850px;
    }
    h1 span { color: var(--green); }
    .hero p {
      max-width: 550px;
      color: var(--muted);
      font-size: 18px;
      line-height: 1.7;
    }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 30px; }
    .secondary {
      border: 1px solid var(--line);
      padding: 14px 20px;
      border-radius: 6px;
      font-weight: 700;
    }
    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      border: 1px solid var(--line);
      border-radius: 10px;
      margin-top: 65px;
      background: rgba(255,255,255,.025);
    }
    .stat { padding: 25px; border-right: 1px solid var(--line); }
    .stat:last-child { border: 0; }
    .stat strong { display: block; font-size: 35px; color: var(--green); }
    .stat small { color: var(--muted); text-transform: uppercase; letter-spacing: 1px; }
    section { padding: 75px 0; }
    .section-title { font-size: clamp(32px, 5vw, 48px); margin: 12px 0; letter-spacing: -2px; }
    .section-intro { color: var(--muted); line-height: 1.7; max-width: 600px; }
    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 16px;
      margin-top: 35px;
    }
    .card {
      padding: 26px;
      border: 1px solid var(--line);
      border-radius: 9px;
      background: var(--panel);
    }
    .card .number { color: var(--green); font-size: 13px; font-weight: 800; }
    .card h3 { font-size: 21px; }
    .card p { color: var(--muted); line-height: 1.6; }
    .register {
      background: #101f18;
      border-top: 1px solid var(--line);
      border-bottom: 1px solid var(--line);
    }
    form {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 17px;
      margin-top: 30px;
      max-width: 750px;
    }
    label { display: block; font-size: 13px; color: var(--muted); }
    input, select {
      display: block;
      width: 100%;
      margin-top: 8px;
      padding: 14px;
      border-radius: 5px;
      border: 1px solid var(--line);
      background: #09140f;
      color: white;
      font-size: 15px;
    }
    .full { grid-column: 1 / -1; }
    .notice {
      padding: 15px;
      border-left: 3px solid var(--green);
      background: rgba(184,255,69,.07);
      color: var(--muted);
      line-height: 1.6;
      font-size: 13px;
      max-width: 750px;
      margin-top: 25px;
    }
    footer { padding: 30px 0; color: var(--muted); font-size: 13px; }
    footer .wrap { display: flex; justify-content: space-between; gap: 15px; flex-wrap: wrap; }
    @media (max-width: 700px) {
      .navlinks { display: none; }
      .hero { padding: 70px 0 55px; }
      h1 { letter-spacing: -3px; }
      .stats { grid-template-columns: 1fr; }
      .stat { border-right: 0; border-bottom: 1px solid var(--line); }
      .cards { grid-template-columns: 1fr; }
      form { grid-template-columns: 1fr; }
      .full { grid-column: auto; }
    }
  </style>
</head>
<body>
  <header>
    <nav class="wrap">
      <a class="logo" href="#">ABUJA<span>32</span></a>
      <div class="navlinks">
        <a href="#about">About</a>
        <a href="#format">Tournament</a>
        <a href="#register">Registration</a>
      </div>
      <a class="button" href="#register">Enter your team ↗</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="wrap">
        <div class="eyebrow">Abuja football. One champion.</div>
        <h1>THE CITY.<br>THE GAME.<br><span>32 TEAMS.</span></h1>
        <p>
          A knockout football competition bringing Abuja's teams,
          communities and football lovers together. Earn your place.
          Fight for the title. Make your city proud.
        </p>
        <div class="hero-actions">
          <a class="button" href="#register">Register your team ↗</a>
          <a class="secondary" href="#about">Discover Abuja32</a>
        </div>
        <div class="stats">
          <div class="stat"><strong>32</strong><small>Team places</small></div>
          <div class="stat"><strong>11v11</strong><small>Full-sided football</small></div>
          <div class="stat"><strong>1</strong><small>Champion</small></div>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="wrap">
        <div class="eyebrow">More than a tournament</div>
        <h2 class="section-title">Abuja, it's your time.</h2>
        <p class="section-intro">
          Abuja32 is built for local football teams who want competitive
          football, community pride and the chance to become champions.
          Thirty-two teams. One knockout journey. One winner.
        </p>
      </div>
    </section>

    <section id="format">
      <div class="wrap">
        <div class="eyebrow">Know the competition</div>
        <h2 class="section-title">Simple rules. Big moments.</h2>
        <div class="cards">
          <article class="card">
            <div class="number">01 / FORMAT</div>
            <h3>Knockout football</h3>
            <p>Win and advance. Lose and your tournament journey ends.</p>
          </article>
          <article class="card">
            <div class="number">02 / TEAMS</div>
            <h3>32 teams</h3>
            <p>A full competition bracket, from the opening round to the final.</p>
          </article>
          <article class="card">
            <div class="number">03 / MATCHDAY</div>
            <h3>11-a-side</h3>
            <p>Traditional full-sided football. Bring your squad and compete.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="register" id="register">
      <div class="wrap">
        <div class="eyebrow">Registration information</div>
        <h2 class="section-title">Bring your team.</h2>
        <p class="section-intro">
          Team registration is open. Get your team's details ready for
          submission through the official registration portal.
        </p>

        <form id="teamForm">
          <label>Team name
            <input name="team" required placeholder="Your team name">
          </label>
          <label>Team captain
            <input name="captain" required placeholder="Captain's full name">
          </label>
          <label>Contact phone
            <input name="phone" type="tel" required placeholder="Phone number">
          </label>
          <label>Email address
            <input name="email" type="email" required placeholder="Email address">
          </label>
          <label class="full">Team base / area in Abuja
            <input name="area" required placeholder="e.g. Gwarinpa, Wuse, Kubwa">
          </label>
          <button class="button full" type="submit">Preview registration</button>
        </form>

        <div class="notice">
          Development preview: this form is not connected to the registration
          database yet. Do not submit real team or personal information here.
          The official submission system will be enabled after backend setup.
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">
      <strong>ABUJA32 — THE CITY. THE GAME.</strong>
      <span>Built for the love of football in Abuja.</span>
      <span>© 2026 Abuja32</span>
    </div>
  </footer>

  <script>
    document.getElementById("teamForm").addEventListener("submit", function(event) {
      event.preventDefault();
      alert("This is a website preview. Online team submissions will be enabled when the registration database is connected.");
    });
  </script>
</body>
</html>
