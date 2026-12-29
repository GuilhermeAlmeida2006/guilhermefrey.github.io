<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Guilherme Almeida Frey | Portfólio & Currículo</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg: #0a0a0c; --card: #141418; --card2: #1c1c21;
      --border: #27272a; --primary: #00ff88; --secondary: #00bfff;
      --text: #f4f4f5; --muted: #a1a1aa;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
    html { scroll-behavior: smooth; scroll-padding-top: 75px; }
    body {
      background: var(--bg);
      background-image: radial-gradient(circle at 50% 0%, #00ff8818 0%, transparent 55%), radial-gradient(circle at 90% 20%, #00bfff12 0%, transparent 40%);
      color: var(--text); line-height: 1.6;
    }
    .navbar {
      position: sticky; top: 0; z-index: 90;
      background: rgba(10, 10, 12, 0.85); backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border); padding: 14px 20px;
    }
    .nav-inner { max-width: 760px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; }
    .logo { font-weight: 800; color: var(--text); text-decoration: none; font-size: 1.05rem; }
    .logo span { color: var(--primary); }
    .nav-links { display: flex; gap: 18px; }
    .nav-links a { color: var(--muted); text-decoration: none; font-size: 0.88rem; font-weight: 600; transition: 0.2s; }
    .nav-links a:hover { color: var(--primary); }
    header { max-width: 760px; margin: 0 auto; padding: 55px 20px 30px; text-align: center; }
    .foto {
      width: 165px; height: 165px; border-radius: 50%; object-fit: cover;
      border: 3px solid var(--primary); box-shadow: 0 0 35px #00ff8855;
      animation: flutuar 4s ease-in-out infinite;
    }
    @keyframes flutuar { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
    h1 { margin-top: 22px; font-size: 2.3rem; letter-spacing: -0.5px; line-height: 1.1; }
    h1 span { background: linear-gradient(90deg, var(--primary), var(--secondary)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    p.sub { color: var(--muted); margin-top: 10px; font-size: 1.05rem; }
    .badge { display: inline-block; margin-top: 16px; padding: 7px 16px; background: #00ff8815; border: 1px solid #00ff8844; color: var(--primary); border-radius: 50px; font-size: 0.88rem; font-weight: 600; }
    .botoes { margin-top: 28px; display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      padding: 13px 22px; border-radius: 50px; border: none; font-size: 0.92rem;
      font-weight: 700; text-decoration: none; cursor: pointer; color: #000;
      background: linear-gradient(135deg, var(--primary), var(--secondary)); transition: 0.25s;
    }
    .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 25px #00ff8844; }
    .btn-whats { background: #25D366; color: #fff; }
    .btn-insta { background: linear-gradient(45deg, #f09433, #dc2743, #bc1888); color: #fff; }
    .btn-outline { background: var(--card); color: var(--text); border: 1px solid var(--border); }
    .btn-outline:hover { border-color: var(--primary); }
    main { max-width: 760px; margin: 0 auto; padding: 0 20px 20px; display: flex; flex-direction: column; gap: 24px; }
    .card { background: var(--card); border: 1px solid var(--border); padding: 30px; border-radius: 20px; }
    .card h2 { font-size: 1.38rem; margin-bottom: 16px; }
    .sobre p + p { margin-top: 12px; color: #d4d4d8; }
    .sobre strong { color: var(--primary); }
    .disponibilidade-box { margin-top: 18px; padding: 12px 16px; background: #00ff8810; border-left: 3px solid var(--primary); border-radius: 8px; font-size: 0.92rem; }
    .timeline { border-left: 2px solid var(--border); padding-left: 20px; display: flex; flex-direction: column; gap: 22px; margin-top: 6px; }
    .timeline b { color: var(--primary); font-size: 0.9rem; }
    .timeline span { color: var(--muted); font-size: 0.9rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; margin-top: 12px; }
    .item { background: var(--card2); border: 1px solid var(--border); padding: 20px; border-radius: 14px; transition: 0.25s; }
    .item:hover { border-color: var(--primary); transform: translateY(-4px); }
    .item h3 { font-size: 1.05rem; margin-bottom: 6px; }
    .item p { font-size: 0.88rem; color: var(--muted); margin-bottom: 10px; }
    .tags { display: flex; gap: 8px; flex-wrap: wrap; }
    .tag { font-size: 0.75rem; background: #27272a; color: var(--primary); padding: 4px 10px; border-radius: 20px; font-weight: 600; }
    .link-projeto { display: inline-block; margin-top: 10px; color: var(--primary); font-weight: 700; font-size: 0.9rem; text-decoration: none; }
    .skill { margin-bottom: 16px; }
    .skill-top { display: flex; justify-content: space-between; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
    .bar { height: 8px; background: #27272a; border-radius: 20px; overflow: hidden; }
    .bar i { display: block; height: 100%; background: linear-gradient(90deg, var(--primary), var(--secondary)); border-radius: 20px; }
    .form-group { margin-bottom: 14px; }
    input, textarea { width: 100%; padding: 14px; border-radius: 12px; border: 1px solid var(--border); background: var(--card2); color: var(--text); font-size: 0.95rem; outline: none; }
    input:focus, textarea:focus { border-color: var(--primary); }
    .btn-enviar { width: 100%; margin-top: 6px; }
    .feedback { margin-top: 16px; padding: 12px; border-radius: 10px; background: #00ff8815; border: 1px solid var(--primary); color: var(--primary); font-size: 0.9rem; text-align: center; display: none; }
    footer { text-align: center; padding: 35px 20px 45px; color: var(--muted); font-size: 0.88rem; line-height: 1.8; border-top: 1px solid var(--border); margin-top: 20px; }
    footer a { color: var(--primary); text-decoration: none; font-weight: 600; }
    .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.85); backdrop-filter: blur(6px); z-index: 200; display: none; align-items: center; justify-content: center; padding: 20px; }
    .modal-overlay.open { display: flex; }
    .cv-paper { background: #fff; color: #111; max-width: 720px; width: 100%; max-height: 90vh; overflow-y: auto; border-radius: 12px; padding: 36px; }
    .cv-paper h2 { font-size: 1.6rem; text-align: center; margin-bottom: 6px; color: #000; }
    .cv-contact { text-align: center; font-size: 0.88rem; color: #333; border-bottom: 1.5px solid #222; padding-bottom: 14px; margin-bottom: 18px; }
    .cv-section { margin-bottom: 18px; }
    .cv-section h3 { font-size: 0.98rem; text-transform: uppercase; border-bottom: 1px solid #ddd; padding-bottom: 4px; margin-bottom: 8px; color: #000; }
    .cv-section p, .cv-section li { font-size: 0.9rem; color: #222; line-height: 1.5; }
    .cv-section ul { padding-left: 18px; }
    .cv-actions { display: flex; gap: 10px; justify-content: flex-end; margin-bottom: 16px; }
    .btn-cv-print { background: #111; color: #fff; padding: 8px 16px; border-radius: 6px; border: none; cursor: pointer; font-weight: 600; }
    .btn-cv-close { background: #e4e4e7; color: #111; padding: 8px 14px; border-radius: 6px; border: none; cursor: pointer; font-weight: 600; }
    @media print {
      body * { visibility: hidden; }
      #cvModal, #cvModal * { visibility: visible; }
      #cvModal { position: absolute; inset: 0; background: #fff; padding: 0; }
      .cv-paper { box-shadow: none; max-height: none; overflow: visible; padding: 10px; }
      .cv-actions { display: none; }
    }
    @media (max-width: 540px) {
      h1 { font-size: 1.8rem; } .nav-links { display: none; }
      .card { padding: 24px 20px; } .botoes { flex-direction: column; } .btn { width: 100%; }
    }
  </style>
</head>
<body>

  <nav class="navbar">
    <div class="nav-inner">
      <a href="#" class="logo">Guilherme<span>Frey</span></a>
      <div class="nav-links">
        <a href="#sobre">Sobre</a>
        <a href="#experiencia">Experiência</a>
        <a href="#formacao">Formação</a>
        <a href="#projetos">Projetos</a>
        <a href="#contato">Contato</a>
      </div>
    </div>
  </nav>

  <header>
    <img src="minha-foto.jpg" alt="Foto de Guilherme Almeida Frey" class="foto">
    <h1>Guilherme <span>Almeida Frey</span></h1>
    <p class="sub">20 anos • Baiano • Bairro Industrial, Aracaju - SE<br>Ciência da Computação — Universidade Estácio de Sá</p>
    <span class="badge">💻 Em busca de Estágio ou Posição Inicial em TI</span>
    <div class="botoes">
      <button type="button" class="btn" onclick="abrirCurriculo()">📄 Ver Currículo Completo</button>
      <a href="#projetos" class="btn btn-outline">🚀 Projetos</a>
      <a href="https://wa.me" target="_blank" rel="noopener noreferrer" class="btn btn-whats">WhatsApp</a>
      <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="btn btn-insta">Instagram</a>
    </div>
  </header>

  <main>
    <section class="card sobre" id="sobre">
      <h2>Objetivo Profissional 🎯</h2>
      <p>Olá! Meu nome é <strong>Guilherme Almeida Frey</strong>, tenho <strong>20 anos</strong>, sou <strong>Baiano</strong> e resido em <strong>Aracaju - SE</strong>.</p>
      <p>Busco uma oportunidade de <strong>estágio ou posição inicial na área de Tecnologia da Informação</strong>, onde possa aplicar meus conhecimentos em Ciência da Computação e contribuir para o desenvolvimento de soluções da empresa.</p>
      <div class="disponibilidade-box">
        <strong>Diferenciais & Disponibilidade:</strong> Comunicação clara e objetiva, facilidade para trabalhar em equipe e disponibilidade nos turnos <strong>matutino e vespertino</strong>.
      </div>
    </section>

    <section class="card" id="experiencia">
      <h2>Experiência Profissional 💼</h2>
      <div class="timeline">
        <div>
          <b>28/04/2025 — 04/12/2026</b><br>
          <strong>Aprendiz — Auto Viação Modelo LTDA</strong><br>
          <span>Atuação como Jovem Aprendiz, desenvolvendo responsabilidade, organização, comunicação interpessoal, trabalho em equipe e vivência na rotina corporativa.</span>
        </div>
      </div>
    </section>

    <section class="card" id="formacao">
      <h2>Formação Acadêmica 🎓</h2>
      <div class="timeline">
        <div>
          <b>2025 — Cursando</b><br>
          <strong>Universidade Estácio de Sá</strong><br>
          <span>Ensino Superior — Ciência da Computação</span>
        </div>
        <div>
          <b>2026 — Cursando</b><br>
          <strong>SEST/SENAT</strong><br>
          <span>Técnico em Segurança do Trabalho</span>
        </div>
      </div>

      <h3 style="margin-top: 24px; font-size: 1.05rem;">Formação Complementar — SEST/SENAT (2026) 📚</h3>
      <div class="grid">
        <div class="item"><h3>🤖 Robótica em Ação</h3><p>2026 • SEST/SENAT</p></div>
        <div class="item"><h3>🛠️ Montagem e Manutenção de Microcomputadores</h3><p>2026 • SEST/SENAT</p></div>
        <div class="item"><h3>📋 Assistente Administrativo</h3><p>2026 • SEST/SENAT</p></div>
        <div class="item"><h3>🚁 Formação em Cinematografia Aérea com Drone</h3><p>2026 • SEST/SENAT</p></div>
      </div>
    </section>

    <section class="card">
      <h2>Habilidades & Competências 🧑‍💻</h2>
      <div class="skill"><div class="skill-top"><span>HTML5 / CSS3</span><span>80%</span></div><div class="bar"><i style="width:80%"></i></div></div>
      <div class="skill"><div class="skill-top"><span>Lógica de Programação</span><span>75%</span></div><div class="bar"><i style="width:75%"></i></div></div>
      <div class="skill"><div class="skill-top"><span>Montagem e Manutenção de Micros</span><span>75%</span></div><div class="bar"><i style="width:75%"></i></div></div>
      <div class="skill"><div class="skill-top"><span>JavaScript</span><span>60%</span></div><div class="bar"><i style="width:60%"></i></div></div>
      <div class="skill"><div class="skill-top"><span>Git / GitHub</span><span>55%</span></div><div class="bar"><i style="width:55%"></i></div></div>
      <div class="tags" style="margin-top: 18px;">
        <span class="tag">Comunicação Clara</span>
        <span class="tag">Trabalho em Equipe</span>
        <span class="tag">Turnos Matutino e Vespertino</span>
        <span class="tag">Robótica</span>
        <span class="tag">Hardware & Manutenção</span>
      </div>
    </section>

    <section class="card" id="projetos">
      <h2>Meus Projetos 🚀</h2>
      <div class="grid">
        <article class="item">
          <h3>💻 Portfólio & Currículo Web</h3>
          <p>Site pessoal responsivo desenvolvido para apresentar minha trajetória acadêmica, cursos técnicos, habilidades e currículo interativo.</p>
          <div class="tags"><span class="tag">HTML5</span><span class="tag">CSS3</span><span class="tag">JavaScript</span></div>
          <a class="link-projeto" href="#contato">Você está nele agora →</a>
        </article>
        <article class="item">
          <h3>🏪 Sites para Micro Empresas</h3>
          <p>Criação de páginas modernas, rápidas e responsivas para pequenos negócios — com integração direta para WhatsApp, Instagram e localização.</p>
          <div class="tags"><span class="tag">Landing Page</span><span class="tag">Responsivo</span><span class="tag">WhatsApp</span></div>
          <a class="link-projeto" href="https://wa.me." target="_blank" rel="noopener noreferrer">Quero um site assim →</a>
        </article>
      </div>
      <p style="margin-top: 18px; color: var(--muted); font-size: 0.92rem;">Precisa de um site para sua empresa, loja ou serviço? Me chama no WhatsApp! 👇</p>
      <a href="https://wa.me." target="_blank" rel="noopener noreferrer" class="btn btn-whats" style="margin-top: 12px;">Pedir Orçamento</a>
    </section>

    <section class="card" id="contato">
      <h2>Fale Comigo ✉️</h2>
      <form onsubmit="enviar(event)">
        <div class="form-group"><input type="text" id="nome" placeholder="Seu nome" required></div>
        <div class="form-group"><input type="email" id="email" placeholder="Seu e-mail" required></div>
        <div class="form-group"><textarea id="mensagem" rows="4" placeholder="Sua mensagem..." required></textarea></div>
        <button class="btn btn-enviar" type="submit">Enviar Mensagem no WhatsApp</button>
      </form>
      <div id="msg" class="feedback">Redirecionando para o WhatsApp... Obrigado pelo contato! 🙏</div>
    </section>
  </main>

  <footer>
    <p>© 2026 - Guilherme Almeida Frey<br>
    Bairro Industrial, Aracaju - SE<br>
    (79) 99961-8582 | <a href="https://instagram.com" target="_blank" rel="noopener noreferrer">@_gui_0fc</a> | <a href="mailto:guilhermealmeidafreyy@gmail.com">guilhermealmeidafreyy@gmail.com</a></p>
  </footer>
  <!-- Modal do Currículo Completo -->
  <div class="modal-overlay" id="cvModal" onclick="fecharFora(event)">
    <div class="cv-paper">
      <div class="cv-actions">
        <button type="button" class="btn-cv-print" onclick="window.print()">🖨️ Imprimir / Salvar PDF</button>
        <button type="button" class="btn-cv-close" onclick="fecharCurriculo()">✕ Fechar</button>
      </div>

      <h2>GUILHERME ALMEIDA FREY</h2>
      <div class="cv-contact">
        Rua A, Res. Prof. Marcelo Bezerra, nº 77 – 49066-213, Bairro Industrial, Aracaju - SE. Brasil<br>
        <strong>Tel/WhatsApp:</strong> (79) 99961-8582 &nbsp;|&nbsp; <strong>E-mail:</strong> guilhermealmeidafreyy@gmail.com
      </div>

      <div class="cv-section">
        <h3>Objetivo Profissional</h3>
        <p>Busco uma oportunidade de estágio ou posição inicial na área de Tecnologia da Informação, onde possa aplicar meus conhecimentos em Ciência da Computação e contribuir para o desenvolvimento de soluções da empresa.</p>
      </div>

      <div class="cv-section">
        <h3>Formação Acadêmica</h3>
        <p><strong>2025 | UNIVERSIDADE ESTÁCIO DE SÁ — CURSANDO</strong><br>Ensino Superior - Ciência da Computação</p>
      </div>

      <div class="cv-section">
        <h3>Experiência Profissional</h3>
        <p><strong>28/04/2025 - 04/12/2026 | AUTO VIAÇÃO MODELO LTDA</strong><br>Aprendiz</p>
      </div>

      <div class="cv-section">
        <h3>Formação Complementar</h3>
        <ul>
          <li><strong>2026 |</strong> Robótica em Ação - SEST/SENAT</li>
          <li><strong>2026 |</strong> Montagem e Manutenção de Microcomputadores - SEST/SENAT</li>
          <li><strong>2026 |</strong> Assistente Administrativo - SEST/SENAT</li>
          <li><strong>2026 |</strong> Formação em Cinematografia Aérea com Drone - SEST/SENAT</li>
          <li><strong>2026 |</strong> Técnico em Segurança do Trabalho (Cursando) - SEST/SENAT</li>
        </ul>
      </div>

      <div class="cv-section">
        <h3>Habilidades</h3>
        <ul>
          <li>Possuo comunicação clara e objetiva.</li>
          <li>Trabalho bem em equipe.</li>
          <li>Disponibilidade no turno matutino e vespertino.</li>
        </ul>
      </div>
    </div>
  </div>

  <script>
    function enviar(e) {
      e.preventDefault();
      const nome = document.getElementById('nome').value;
      const email = document.getElementById('email').value;
      const mensagem = document.getElementById('mensagem').value;
      const texto = `Olá Guilherme! Sou ${nome} (${email}). ${mensagem}`;
      window.open('https://wa.me' + encodeURIComponent(texto), '_blank');

      const msg = document.getElementById('msg');
      msg.style.display = 'block';
      e.target.reset();
      setTimeout(() => { msg.style.display = 'none'; }, 5000);
    }

    function abrirCurriculo() {
      document.getElementById('cvModal').classList.add('open');
      document.body.style.overflow = 'hidden';
    }

    function fecharCurriculo() {
      document.getElementById('cvModal').classList.remove('open');
      document.body.style.overflow = '';
    }

    function fecharFora(e) {
      if (e.target.id === 'cvModal') {
        fecharCurriculo();
      }
    }
  </script>

</body>
</html>

esse cod
