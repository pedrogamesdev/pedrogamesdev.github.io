<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pedro Henrique | Engenharia de Software & Desenvolvimento de Jogos</title>
  <style>
    :root {
      --bg-color: #0f172a;
      --card-bg: #1e293b;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --accent-secondary: #818cf8;
      --border: #334155;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      background-color: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2.5rem;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
    }

    header {
      border-bottom: 1px solid var(--border);
      padding-bottom: 1.5rem;
      margin-bottom: 2rem;
    }

    header h1 {
      font-size: 2.2rem;
      letter-spacing: -0.5px;
      color: var(--text-main);
    }

    .subtitle {
      color: var(--accent);
      font-size: 1.05rem;
      font-weight: 600;
      margin-top: 0.25rem;
    }

    .contact-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-top: 1rem;
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .contact-bar a {
      color: var(--accent-secondary);
      text-decoration: none;
    }

    .contact-bar a:hover {
      text-decoration: underline;
    }

    section {
      margin-bottom: 2rem;
    }

    section:last-child {
      margin-bottom: 0;
    }

    h2 {
      font-size: 1.15rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--accent);
      border-left: 4px solid var(--accent);
      padding-left: 0.75rem;
      margin-bottom: 1rem;
    }

    .summary {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    .item {
      margin-bottom: 1.25rem;
    }

    .item:last-child {
      margin-bottom: 0;
    }

    .item-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .item-title {
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--text-main);
    }

    .item-org {
      color: var(--accent-secondary);
      font-weight: 500;
    }

    .item-date {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .item p, .item ul {
      margin-top: 0.4rem;
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .item ul {
      padding-left: 1.2rem;
    }

    .item li {
      margin-bottom: 0.25rem;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
    }

    .skill-box {
      background-color: rgba(15, 23, 42, 0.6);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1rem;
    }

    .skill-box h3 {
      font-size: 0.95rem;
      color: var(--text-main);
      margin-bottom: 0.5rem;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .tag {
      background-color: rgba(56, 189, 248, 0.12);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.3);
      padding: 0.2rem 0.6rem;
      border-radius: 6px;
      font-size: 0.82rem;
      font-weight: 500;
    }

    @media print {
      body {
        background: #ffffff;
        color: #111827;
        padding: 0;
      }
      .container {
        box-shadow: none;
        border: none;
        background: #ffffff;
        padding: 1rem;
        max-width: 100%;
      }
      header h1, .item-title, .skill-box h3 {
        color: #0f172a;
      }
      .subtitle, h2 {
        color: #0369a1;
        border-color: #0369a1;
      }
      .item-org, .contact-bar a {
        color: #4338ca;
      }
      .summary, .item p, .item ul, .item-date, .contact-bar {
        color: #374151;
      }
      .skill-box {
        background: #f8fafc;
        border-color: #cbd5e1;
      }
      .tag {
        background: #e0f2fe;
        color: #0369a1;
        border-color: #bae6fd;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Pedro Henrique</h1>
      <div class="subtitle">Engenheiro de Software • Desenvolvedor de Jogos • Product Owner (Scrum)</div>
      <div class="contact-bar">
        <span>Lavras, MG — Brasil</span>
        <span>•</span>
        <span>[seu.email@exemplo.com]</span>
        <span>•</span>
        <a href="https://github.com/pedrogamesdev" target="_blank">github.com/pedrogamesdev</a>
        <span>•</span>
        <a href="[https://linkedin.com/in/seu-perfil]" target="_blank">LinkedIn</a>
      </div>
    </header>

    <section>
      <h2>Resumo Profissional</h2>
      <p class="summary">
        Bacharel em Engenharia de Software e graduando em Jogos Digitais pela Universidade Federal de Lavras (UFLA). 
        Experiência no desenvolvimento de sistemas, jogos e protótipos interativos em C#, C, Java e Python, além de atuação 
        como Product Owner em equipes ágeis (Scrum), conduzindo levantamento de requisitos, priorização de backlog, 
        prototipação de interfaces e arquitetura de software.
      </p>
    </section>

    <section>
      <h2>Formação Acadêmica</h2>
      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Graduação em Jogos Digitais</span> — 
            <span class="item-org">Universidade Federal de Lavras (UFLA)</span>
          </div>
          <span class="item-date">2026 — Em andamento</span>
        </div>
      </div>

      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Bacharelado em Engenharia de Software</span> — 
            <span class="item-org">Universidade Cesumar (UniCesumar)</span>
          </div>
          <span class="item-date">Concluído em 2026</span>
        </div>
      </div>
    </section>

    <section>
      <h2>Experiência em Produto & Liderança</h2>
      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Product Owner (Scrum) — Projeto Web Zeus</span>
          </div>
          <span class="item-date">2026</span>
        </div>
        <ul>
          <li>Liderança na elicitação de requisitos, escrita de histórias de usuário, critérios de aceite e priorização do backlog do produto.</li>
          <li>Elaboração de wireframes de baixa e média fidelidade no Figma e roadmaps no Miro, alinhando entregas entre front-end e back-end.</li>
          <li>Condução de cerimônias ágeis (Sprint Planning, Daily, Review e Retrospective) com gestão de tarefas via GitHub Projects.</li>
        </ul>
      </div>

      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Cofundador e Diretor — Centro Acadêmico de Jogos Digitais (CAJD / UFLA)</span>
          </div>
          <span class="item-date">2026</span>
        </div>
        <ul>
          <li>Representação estudantil, articulação institucional e fomento à comunidade de desenvolvimento de jogos na universidade.</li>
          <li>Organização de palestras técnicas para a Semana de Tecnologia da UFLA e gestão do torneio universitário de League of Legends.</li>
        </ul>
      </div>
    </section>

    <section>
      <h2>Projetos Técnicos & Desenvolvimento de Jogos</h2>
      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">O Despertar do Caçador Rank E (RPG Console em C#)</span>
          </div>
          <span class="item-date">C# • POO • Arquitetura de Jogos</span>
        </div>
        <p>
          RPG de console orientado a objetos com 6 classes jogáveis, exploração de masmorra em matriz 4x5, 
          sistema de combate por turnos, progressão de níveis (XP) e persistência de logs de eventos em arquivo.
        </p>
      </div>

      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Uflamon — Ecossistema de Jogos & Sistemas Embarcados</span>
          </div>
          <span class="item-date">C/C++ • Arduino • ESP32 • MQTT</span>
        </div>
        <p>
          Protótipo integrado combinando minigame em Arduino Uno R3 ("Hiro Quest"), dispositivo estilo Tamagotchi 
          no Seeed Studio XIAO ESP32C3 via Wi-Fi e comunicação em tempo real com broker MQTT em Raspberry Pi.
        </p>
      </div>

      <div class="item">
        <div class="item-header">
          <div>
            <span class="item-title">Jogos Clássicos e Algoritmos de Baixo Nível em C</span>
          </div>
          <span class="item-date">Linguagem C • Lógica Algorítmica</span>
        </div>
        <p>
          Implementação de jogos de console ("Jogo da Velha" e "Caça-palavras" em matriz 6x5) com foco em manipulação 
          manual de memória, lógica pura, tabela ASCII e arquitetura sem dependência de bibliotecas externas.
        </p>
      </div>
    </section>

    <section>
      <h2>Competências & Ferramentas</h2>
      <div class="skills-grid">
        <div class="skill-box">
          <h3>Linguagens & Back-end</h3>
          <div class="tags">
            <span class="tag">C#</span>
            <span class="tag">C / C++</span>
            <span class="tag">Java</span>
            <span class="tag">Python</span>
            <span class="tag">PostgreSQL</span>
            <span class="tag">POO & Arquitetura</span>
          </div>
        </div>

        <div class="skill-box">
          <h3>Game Dev & Sistemas Embarcados</h3>
          <div class="tags">
            <span class="tag">Game Design</span>
            <span class="tag">IA para Jogos (FSM / BT)</span>
            <span class="tag">Arduino & ESP32</span>
            <span class="tag">MQTT</span>
            <span class="tag">Tinkercad</span>
          </div>
        </div>

        <div class="skill-box">
          <h3>Produto, Design & DevOps</h3>
          <div class="tags">
            <span class="tag">Scrum / Agile</span>
            <span class="tag">Product Ownership</span>
            <span class="tag">Git & GitHub Projects</span>
            <span class="tag">Figma</span>
            <span class="tag">Miro</span>
            <span class="tag">VS Code</span>
          </div>
        </div>
      </div>
    </section>

    <section>
      <h2>Idiomas & Conhecimentos Adicionais</h2>
      <div class="item">
        <ul>
          <li><strong>Português:</strong> Nativo</li>
          <li><strong>Inglês:</strong> Em aprimoramento contínuo (leitura técnica e conversação)</li>
          <li><strong>Infraestrutura & Hardware:</strong> Montagem, diagnóstico e manutenção de estações de trabalho e redes.</li>
        </ul>
      </div>
    </section>
  </div>
</body>
</html>
