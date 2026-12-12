<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hussein Msami | Front-End Developer</title>
  <meta name="description" content="Hussein Msami - Front-End Developer specializing in HTML, CSS, JavaScript and React." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #070b14;
      --bg-soft: #0d1424;
      --card: rgba(255, 255, 255, 0.04);
      --border: rgba(255, 255, 255, 0.09);
      --text: #e6edf7;
      --muted: #8b98b0;
      --accent: #38bdf8;
      --accent-2: #a78bfa;
      --grad: linear-gradient(135deg, var(--accent), var(--accent-2));
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Inter", system-ui, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      overflow-x: hidden;
    }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1100px, 92%); margin: 0 auto; }

    /* animated background blobs */
    .blob {
      position: fixed; z-index: -1; border-radius: 50%;
      filter: blur(90px); opacity: .35; pointer-events: none;
    }
    .blob.one { width: 420px; height: 420px; background: #38bdf8; top: -120px; left: -100px; animation: float 14s ease-in-out infinite; }
    .blob.two { width: 380px; height: 380px; background: #a78bfa; bottom: -100px; right: -80px; animation: float 18s ease-in-out infinite reverse; }
    @keyframes float {
      0%, 100% { transform: translate(0, 0) scale(1); }
      50% { transform: translate(60px, 40px) scale(1.15); }
    }

    /* scroll progress */
    #progress { position: fixed; top: 0; left: 0; height: 3px; width: 0; background: var(--grad); z-index: 100; }

    /* nav */
    header {
      position: fixed; top: 0; width: 100%; z-index: 50;
      backdrop-filter: blur(14px);
      background: rgba(7, 11, 20, .65);
      border-bottom: 1px solid var(--border);
    }
    nav { display: flex; justify-content: space-between; align-items: center; height: 68px; }
    .logo { font-weight: 800; font-size: 1.25rem; }
    .logo span { background: var(--grad); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .nav-links { display: flex; gap: 28px; list-style: none; }
    .nav-links a { color: var(--muted); font-weight: 500; font-size: .95rem; transition: color .25s; }
    .nav-links a:hover { color: var(--text); }

    /* hero */
    .hero { min-height: 100vh; display: flex; align-items: center; padding-top: 80px; }
    .hero-grid { display: grid; grid-template-columns: 1.2fr .8fr; gap: 50px; align-items: center; }
    .tag {
      display: inline-block; padding: 6px 14px; border: 1px solid var(--border);
      border-radius: 999px; background: var(--card); color: var(--accent);
      font-family: "Fira Code", monospace; font-size: .82rem; margin-bottom: 20px;
    }
    .hero h1 { font-size: clamp(2.4rem, 6vw, 4.2rem); line-height: 1.1; font-weight: 800; }
    .hero h1 .grad { background: var(--grad); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .typing { font-family: "Fira Code", monospace; font-size: clamp(1.05rem, 2.4vw, 1.4rem); color: var(--accent); margin: 18px 0; min-height: 2rem; }
    .typing::after { content: "|"; margin-left: 2px; animation: blink 1s steps(1) infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    .hero p { color: var(--muted); max-width: 540px; margin-bottom: 30px; }
    .btns { display: flex; gap: 14px; flex-wrap: wrap; }
    .btn {
      padding: 13px 26px; border-radius: 12px; font-weight: 600; font-size: .95rem;
      transition: transform .25s, box-shadow .25s; display: inline-block;
    }
    .btn.primary { background: var(--grad); color: #07101f; box-shadow: 0 10px 30px -10px rgba(56, 189, 248, .6); }
    .btn.ghost { border: 1px solid var(--border); background: var(--card); }
    .btn:hover { transform: translateY(-3px); }

    /* code card */
    .code-card {
      background: var(--bg-soft); border: 1px solid var(--border); border-radius: 18px;
      padding: 22px; font-family: "Fira Code", monospace; font-size: .85rem;
      box-shadow: 0 30px 60px -25px rgba(0, 0, 0, .7);
      animation: bob 6s ease-in-out infinite;
    }
    @keyframes bob { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-14px); } }
    .dots { display: flex; gap: 7px; margin-bottom: 16px; }
    .dots i { width: 11px; height: 11px; border-radius: 50%; display: block; }
    .dots i:nth-child(1) { background: #ff5f57; }
    .dots i:nth-child(2) { background: #febc2e; }
    .dots i:nth-child(3) { background: #28c840; }
    .k { color: #c792ea; } .s { color: #c3e88d; } .f { color: #82aaff; } .c { color: #5c6b8a; }

    /* sections */
    section { padding: 100px 0; }
    .title { font-size: clamp(1.8rem, 4vw, 2.5rem); font-weight: 800; margin-bottom: 12px; }
    .title span { background: var(--grad); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .sub { color: var(--muted); margin-bottom: 48px; max-width: 560px; }

    /* skills */
    .skills { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 18px; }
    .skill {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      padding: 24px 16px; text-align: center; transition: transform .3s, border-color .3s;
    }
    .skill:hover { transform: translateY(-8px); border-color: var(--accent); }
    .skill .ico { font-size: 2rem; margin-bottom: 8px; }
    .skill h4 { font-weight: 600; font-size: 1rem; }
    .bar { height: 5px; background: rgba(255, 255, 255, .08); border-radius: 99px; margin-top: 14px; overflow: hidden; }
    .bar b { display: block; height: 100%; width: 0; background: var(--grad); border-radius: 99px; transition: width 1.4s cubic-bezier(.2, .8, .2, 1); }

    /* projects */
    .projects { display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 24px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 20px;
      padding: 28px; transition: transform .25s ease, border-color .3s; transform-style: preserve-3d;
      position: relative; overflow: hidden;
    }
    .card::before {
      content: ""; position: absolute; inset: 0; opacity: 0; transition: opacity .3s;
      background: radial-gradient(400px circle at var(--mx, 50%) var(--my, 50%), rgba(56, 189, 248, .14), transparent 60%);
    }
    .card:hover::before { opacity: 1; }
    .card:hover { border-color: rgba(56, 189, 248, .5); }
    .card h3 { margin-bottom: 8px; font-size: 1.2rem; position: relative; }
    .card p { color: var(--muted); font-size: .95rem; margin-bottom: 18px; position: relative; }
    .chips { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 18px; position: relative; }
    .chips span { font-family: "Fira Code", monospace; font-size: .75rem; padding: 4px 10px; border-radius: 8px; background: rgba(56, 189, 248, .1); color: var(--accent); }
    .card a.link { color: var(--accent); font-weight: 600; font-size: .92rem; position: relative; }

    /* contact */
    .contact { text-align: center; }
    .contact .sub { margin-left: auto; margin-right: auto; }
    .socials { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; }

    footer { text-align: center; padding: 30px 0; color: var(--muted); border-top: 1px solid var(--border); font-size: .9rem; }

    /* reveal animation */
    .reveal { opacity: 0; transform: translateY(40px); transition: opacity .9s ease, transform .9s ease; }
    .reveal.show { opacity: 1; transform: none; }

    @media (max-width: 820px) {
      .hero-grid { grid-template-columns: 1fr; }
      .code-card { display: none; }
      .nav-links { gap: 16px; }
      .nav-links li:nth-child(n+4) { display: none; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation: none !important; transition: none !important; }
      .reveal { opacity: 1; transform: none; }
    }
  </style>
</head>
<body>
  <div id="progress"></div>
  <div class="blob one"></div>
  <div class="blob two"></div>

  <header>
    <nav class="container">
      <a href="#home" class="logo">Hussein<span>.dev</span></a>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div>
          <span class="tag reveal">&lt;Hello World /&gt;</span>
          <h1 class="reveal">Hi, my name is <span class="grad">Hussein</span> 👋</h1>
          <div class="typing reveal" id="typing"></div>
          <p class="reveal">
            I'm a Front-End Developer with strong knowledge of core web languages including HTML, CSS, and JavaScript.
            I specialize in using libraries like React to build fast, user-friendly web applications while keeping my
            workflow productive and aligned with modern web standards.
          </p>
          <div class="btns reveal">
            <a href="#projects" class="btn primary">View My Work</a>
            <a href="https://github.com/Hussein-Msami" target="_blank" rel="noopener" class="btn ghost">GitHub Profile</a>
          </div>
        </div>
        <div class="code-card reveal">
          <div class="dots"><i></i><i></i><i></i></div>
<pre><span class="k">const</span> <span class="f">hussein</span> = {
  role: <span class="s">"Front-End Developer"</span>,
  stack: [<span class="s">"HTML"</span>, <span class="s">"CSS"</span>,
          <span class="s">"JavaScript"</span>, <span class="s">"React"</span>],
  focus: <span class="s">"Fast &amp; user-friendly"</span>,
  available: <span class="k">true</span>
};

<span class="c">// Let's build something great</span></pre>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container reveal">
        <h2 class="title">About <span>Me</span></h2>
        <p class="sub">Clean code, modern standards and interfaces people enjoy using.</p>
        <p style="color: var(--muted); max-width: 720px;">
          I build responsive, accessible and fast interfaces. I enjoy turning designs into smooth, interactive
          experiences with HTML, CSS, JavaScript and React, and I keep learning new tools to stay aligned with the
          modern web ecosystem.
        </p>
      </div>
    </section>

    <section id="skills">
      <div class="container">
        <h2 class="title reveal">My <span>Skills</span></h2>
        <p class="sub reveal">Technologies I work with every day.</p>
        <div class="skills">
          <div class="skill reveal"><div class="ico">🌐</div><h4>HTML5</h4><div class="bar"><b data-w="95"></b></div></div>
          <div class="skill reveal"><div class="ico">🎨</div><h4>CSS3</h4><div class="bar"><b data-w="90"></b></div></div>
          <div class="skill reveal"><div class="ico">⚡</div><h4>JavaScript</h4><div class="bar"><b data-w="85"></b></div></div>
          <div class="skill reveal"><div class="ico">⚛️</div><h4>React</h4><div class="bar"><b data-w="80"></b></div></div>
          <div class="skill reveal"><div class="ico">🔧</div><h4>Git &amp; GitHub</h4><div class="bar"><b data-w="80"></b></div></div>
        </div>
      </div>
    </section>

    <section id="projects">
      <div class="container">
        <h2 class="title reveal">Featured <span>Projects</span></h2>
        <p class="sub reveal">A few things I've built. Replace these with your own projects.</p>
        <div class="projects">
          <article class="card reveal">
            <h3>Project One</h3>
            <p>Short description of what this project does and the problem it solves.</p>
            <div class="chips"><span>React</span><span>CSS</span></div>
            <a class="link" href="https://github.com/Hussein-Msami" target="_blank" rel="noopener">View on GitHub →</a>
          </article>
          <article class="card reveal">
            <h3>Project Two</h3>
            <p>Short description of what this project does and the problem it solves.</p>
            <div class="chips"><span>JavaScript</span><span>API</span></div>
            <a class="link" href="https://github.com/Hussein-Msami" target="_blank" rel="noopener">View on GitHub →</a>
          </article>
          <article class="card reveal">
            <h3>Project Three</h3>
            <p>Short description of what this project does and the problem it solves.</p>
            <div class="chips"><span>HTML</span><span>CSS</span></div>
            <a class="link" href="https://github.com/Hussein-Msami" target="_blank" rel="noopener">View on GitHub →</a>
          </article>
        </div>
      </div>
    </section>

    <section class="contact" id="contact">
      <div class="container reveal">
        <h2 class="title">Let's <span>Work Together</span></h2>
        <p class="sub">Have a project in mind or just want to say hi? My inbox is always open.</p>
        <div class="socials">
          <a class="btn primary" href="mailto:your-email@example.com">Email Me</a>
          <a class="btn ghost" href="https://github.com/Hussein-Msami" target="_blank" rel="noopener">GitHub</a>
          <a class="btn ghost" href="https://linkedin.com/in/your-profile" target="_blank" rel="noopener">LinkedIn</a>
        </div>
      </div>
    </section>
  </main>

  <footer>© <span id="year"></span> Hussein Msami. Built with HTML, CSS &amp; JavaScript.</footer>

  <script>
    // year
    document.getElementById("year").textContent = new Date().getFullYear();

    // scroll progress bar
    const progress = document.getElementById("progress");
    window.addEventListener("scroll", () => {
      const h = document.documentElement;
      progress.style.width = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100 + "%";
    });

    // typing effect
    const words = ["Front-End Developer", "React Enthusiast", "UI Builder", "Lifelong Learner"];
    const el = document.getElementById("typing");
    let w = 0, i = 0, deleting = false;
    function type() {
      const word = words[w];
      el.textContent = word.slice(0, i);
      if (!deleting && i < word.length) { i++; setTimeout(type, 90); }
      else if (!deleting) { deleting = true; setTimeout(type, 1400); }
      else if (i > 0) { i--; setTimeout(type, 45); }
      else { deleting = false; w = (w + 1) % words.length; setTimeout(type, 300); }
    }
    type();

    // reveal on scroll + skill bars
    const io = new IntersectionObserver((entries) => {
      entries.forEach((e) => {
        if (!e.isIntersecting) return;
        e.target.classList.add("show");
        const bar = e.target.querySelector(".bar b");
        if (bar) bar.style.width = bar.dataset.w + "%";
        io.unobserve(e.target);
      });
    }, { threshold: 0.15 });
    document.querySelectorAll(".reveal").forEach((n, idx) => {
      n.style.transitionDelay = (idx % 5) * 80 + "ms";
      io.observe(n);
    });

    // card glow + tilt
    document.querySelectorAll(".card").forEach((card) => {
      card.addEventListener("mousemove", (e) => {
        const r = card.getBoundingClientRect();
        const x = e.clientX - r.left, y = e.clientY - r.top;
        card.style.setProperty("--mx", x + "px");
        card.style.setProperty("--my", y + "px");
        const rx = ((y / r.height) - 0.5) * -8;
        const ry = ((x / r.width) - 0.5) * 8;
        card.style.transform = `perspective(700px) rotateX(${rx}deg) rotateY(${ry}deg) translateY(-4px)`;
      });
      card.addEventListener("mouseleave", () => { card.style.transform = ""; });
    });
  </script>
</body>
</html>
