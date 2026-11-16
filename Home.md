from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#f5f0ff">
  <title>Seelenraum – Du kannst reden</title>
  <style>
    :root {
      --ink: #302b3d; --muted: #706a7d; --purple: #8064a8;
      --purple-dark: #674b91; --lavender: #eee7f8; --paper: #fff;
      --line: #e8e0f0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0; color: var(--ink);
      font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: linear-gradient(160deg, #f7f3fc 0%, #fbf9fd 48%, #f2edf8 100%);
      min-height: 100vh;
    }
    header { padding: 25px 7vw; display: flex; justify-content: space-between; align-items: center; }
    .brand { font-weight: 750; letter-spacing: .2px; color: var(--purple-dark); font-size: 1.15rem; }
    .brand span { display: inline-grid; place-items: center; width: 35px; height: 35px; margin-right: 8px; border-radius: 12px; background: white; }
    nav a { color: var(--muted); text-decoration: none; margin-left: 22px; font-size: .92rem; }
    main { width: min(1080px, 88vw); margin: 42px auto 75px; }
    .hero { display: grid; grid-template-columns: 1.1fr .9fr; gap: 50px; align-items: center; }
    .eyebrow { color: var(--purple); text-transform: uppercase; letter-spacing: 2px; font-size: .75rem; font-weight: 750; }
    h1 { font-size: clamp(2.6rem, 6vw, 4.6rem); line-height: 1.04; letter-spacing: -2px; margin: 15px 0 20px; }
    h1 em { color: var(--purple); font-style: normal; }
    .intro { max-width: 510px; color: var(--muted); font-size: 1.08rem; line-height: 1.75; }
    .bubble-art { min-height: 300px; border-radius: 42% 58% 53% 47% / 48% 43% 57% 52%; background: radial-gradient(circle at 35% 30%, #fff 0 8%, transparent 9%), linear-gradient(145deg, #e6daf4, #c9b4e2); display: grid; place-items: center; position: relative; }
    .bubble-art:before, .bubble-art:after { content: ""; position: absolute; border-radius: 50%; background: #fff9; }
    .bubble-art:before { width: 78px; height: 78px; top: 12%; right: 13%; }
    .bubble-art:after { width: 34px; height: 34px; bottom: 16%; left: 13%; }
    .heart { font-size: 6rem; color: white; text-shadow: 0 8px 25px #8165a655; }
    .panel { margin: 55px auto 0; max-width: 760px; background: var(--paper); border: 1px solid var(--line); border-radius: 25px; padding: clamp(24px, 5vw, 42px); box-shadow: 0 18px 55px #59427612; }
    h2 { margin: 0 0 10px; font-size: 1.8rem; letter-spacing: -.5px; }
    .sub { color: var(--muted); line-height: 1.65; margin: 0 0 25px; }
    label { display: block; font-weight: 650; margin: 0 0 9px; }
    textarea { width: 100%; min-height: 190px; resize: vertical; border: 1px solid #dcd2e8; border-radius: 15px; padding: 16px; font: inherit; color: var(--ink); outline: none; background: #fdfcff; }
    textarea:focus { border-color: var(--purple); box-shadow: 0 0 0 3px #8064a81c; }
    .hint { color: var(--muted); font-size: .85rem; line-height: 1.55; margin: 10px 0 20px; }
    button { border: 0; border-radius: 999px; padding: 14px 24px; background: var(--purple); color: white; font: inherit; font-weight: 700; cursor: pointer; transition: .2s; }
    button:hover { background: var(--purple-dark); transform: translateY(-1px); }
    .notice { margin-top: 18px; background: #f5f0fb; border-radius: 14px; padding: 14px 16px; color: #625574; font-size: .88rem; line-height: 1.6; }
    .about { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 28px; }
    .tile { background: #ffffffb8; border: 1px solid var(--line); padding: 20px; border-radius: 18px; }
    .tile b { display: block; margin: 8px 0 5px; }
    .tile p { color: var(--muted); font-size: .9rem; line-height: 1.55; margin: 0; }
    footer { text-align: center; padding: 25px; color: var(--muted); font-size: .82rem; }
    @media (max-width: 720px) {
      header { padding: 18px 6vw; } nav { display: none; }
      main { margin-top: 25px; } .hero { grid-template-columns: 1fr; gap: 25px; }
      .bubble-art { min-height: 190px; max-width: 340px; width: 100%; margin: auto; }
      .heart { font-size: 4.5rem; } .about { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand"><span>☁</span> Seelenraum</div>
    <nav><a href="#schreiben">Nachricht schreiben</a><a href="#info">Über diese Seite</a></nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <div class="eyebrow">Ein Ort zum Durchatmen</div>
        <h1>Du musst nicht alles <em>allein</em> tragen.</h1>
        <p class="intro">Manchmal hilft es schon, die eigenen Gedanken aufzuschreiben. Hier kannst du teilen, was dich beschäftigt – in deinem Tempo und ohne deinen Namen in das Formular einzutragen.</p>
      </div>
      <div class="bubble-art" aria-hidden="true"><div class="heart">♡</div></div>
    </section>

    <section class="panel" id="schreiben">
      <h2>Was liegt dir auf dem Herzen?</h2>
      <p class="sub">Schreib so viel oder so wenig, wie du möchtest. Du musst keine persönlichen Angaben machen.</p>
      <form id="messageForm">
        <label for="message">Deine Nachricht</label>
        <textarea id="message" required maxlength="5000" placeholder="Du kannst hier alles aufschreiben, was dich gerade beschäftigt …"></textarea>
        <p class="hint">Bitte schreibe keine Adresse, Telefonnummer oder andere Informationen hinein, mit denen du dich identifizieren lässt.</p>
        <button type="submit">Nachricht vorbereiten&nbsp; →</button>
      </form>
      <div class="notice"><strong>Wichtig zum Datenschutz:</strong> Diese Demo öffnet dein E-Mail-Programm. Dabei kann deine E-Mail-Adresse als Absender sichtbar sein. Das ist also nicht vollständig anonym. Für einen wirklich anonymen Versand braucht es einen datenschutzgerecht eingerichteten Server; auch dort müssen technische Protokolle geprüft werden.</div>
    </section>

    <section class="about" id="info">
      <div class="tile"><div>🌿</div><b>Ohne Namensfeld</b><p>Du musst auf dieser Seite keinen Namen oder keine E-Mail-Adresse in ein Formular eintragen.</p></div>
      <div class="tile"><div>💜</div><b>In deinem Tempo</b><p>Du entscheidest selbst, was du teilen möchtest. Teile nur, womit du dich wohlfühlst.</p></div>
      <div class="tile"><div>🫶</div><b>Ein wichtiger Hinweis</b><p>Diese Webseite ist kein Therapieangebot und ersetzt keine professionelle Hilfe oder Beratung.</p></div>
    </section>
  </main>

  <footer>Seelenraum · Ein freundlicher Ort zum Schreiben</footer>

  <script>
    const form = document.getElementById('messageForm');
    form.addEventListener('submit', (event) => {
      event.preventDefault();
      const message = document.getElementById('message').value.trim();
      if (!message) return;
      const subject = encodeURIComponent('Nachricht über Seelenraum');
      const body = encodeURIComponent(message);
      window.location.href = `mailto:lenyap1212@gmail.com?subject=${subject}&body=${body}`;
    });
  </script>
</body>
</html>'''

path = Path("/mnt/data/seelenraum_website.html")
path.write_text(html, encoding="utf-8")
print(f"Website-Datei erstellt: {path}")

