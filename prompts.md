
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Animation Pack</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0a0a0a;
      --surface: #141414;
      --border: #262626;
      --text: #f5f5f5;
      --text-muted: #a3a3a3;
      --text-soft: #737373;
      --accent: #f9a8d4;
      --accent-hover: #fbcfe8;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 48px 20px 80px;
      line-height: 1.5;
    }

    .container {
      width: 100%;
      max-width: 520px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
    }

    .profile {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 4px;
    }

    .avatar {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: linear-gradient(135deg, #f9a8d4, #c084fc);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 14px;
      color: #0a0a0a;
    }

    .avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .profile-name { font-size: 15px; font-weight: 500; }
    .profile-handle a {
      font-size: 13px;
      color: var(--text-muted);
      text-decoration: none;
    }
    .profile-handle a:hover { color: var(--accent); }

    .title-block { text-align: center; }

    .title {
      font-family: 'Instrument Serif', Georgia, serif;
      font-size: 34px;
      font-weight: 400;
      line-height: 1.25;
      letter-spacing: -0.02em;
    }

    .title em {
      font-style: italic;
      color: #d4d4d4;
    }

    .subtitle {
      margin-top: 10px;
      font-size: 15px;
      color: var(--text-muted);
    }

    .form-row {
      width: 100%;
      display: flex;
      gap: 10px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 6px;
      transition: border-color 0.2s;
    }

    .form-row:focus-within { border-color: #404040; }

    .input {
      flex: 1;
      background: transparent;
      border: none;
      outline: none;
      padding: 12px 14px;
      font-size: 14px;
      color: var(--text);
      font-family: inherit;
    }

    .input::placeholder { color: #525252; }

    .btn {
      background: var(--accent);
      color: #0a0a0a;
      border: none;
      border-radius: 10px;
      padding: 12px 20px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
      transition: background 0.15s, transform 0.1s;
      font-family: inherit;
    }

    .btn:hover { background: var(--accent-hover); }
    .btn:active { transform: scale(0.98); }

    .hint {
      font-size: 13px;
      color: var(--text-soft);
      text-align: center;
    }

    .hint strong {
      color: var(--text-muted);
      font-weight: 500;
    }

    .error-msg {
      font-size: 13px;
      color: #f87171;
      text-align: center;
      display: none;
    }

    .error-msg.visible { display: block; }

    .result {
      width: 100%;
      display: none;
      flex-direction: column;
      gap: 20px;
      margin-top: 12px;
      animation: fadeIn 0.4s ease;
    }

    .result.visible { display: flex; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .download-all {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: 100%;
      background: var(--accent);
      color: #0a0a0a;
      border: none;
      border-radius: 14px;
      padding: 16px 24px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      text-decoration: none;
      transition: background 0.15s, transform 0.1s;
      font-family: inherit;
    }

    .download-all:hover { background: var(--accent-hover); }
    .download-all:active { transform: scale(0.98); }

    .files-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 8px;
      overflow: hidden;
    }

    .files-header {
      font-size: 11px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-soft);
      padding: 12px 14px 8px;
      font-weight: 500;
    }

    .file-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 10px;
      transition: background 0.15s;
    }

    .file-item:hover { background: #1a1a1a; }

    .file-info {
      display: flex;
      flex-direction: column;
      gap: 2px;
      min-width: 0;
    }

    .file-name {
      font-size: 14px;
      font-weight: 500;
      color: var(--text);
    }

    .file-desc {
      font-size: 12.5px;
      color: var(--text-muted);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .file-dl {
      flex-shrink: 0;
      width: 34px;
      height: 34px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.15s;
      text-decoration: none;
    }

    .file-dl:hover {
      border-color: #525252;
      color: var(--text);
      background: #1f1f1f;
    }

    .note {
      font-size: 13px;
      color: var(--text-soft);
      text-align: center;
      line-height: 1.5;
    }

    .note strong { color: var(--text-muted); }

    .how-section {
      margin-top: 56px;
      width: 100%;
      max-width: 520px;
    }

    .how-title {
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-soft);
      margin-bottom: 20px;
      text-align: center;
      font-weight: 500;
    }

    .steps {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .step {
      display: flex;
      gap: 14px;
      align-items: flex-start;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
    }

    .step-num {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: #262626;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .step-text {
      font-size: 14px;
      color: var(--text-muted);
    }

    .step-text strong {
      color: var(--text);
      font-weight: 500;
    }

    .footer {
      margin-top: 48px;
      font-size: 13px;
      color: var(--text-soft);
      text-align: center;
    }

    .footer a {
      color: var(--accent);
      text-decoration: none;
    }

    .footer a:hover { text-decoration: underline; }

    @media (max-width: 480px) {
      .title { font-size: 28px; }
      .form-row { flex-direction: column; }
      .btn { width: 100%; }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="profile">
      <div class="avatar">
        <img src="https://pbs.twimg.com/profile_images/2129962423310258176/bs3J6lrF.jpg" alt="MKZ" onerror="this.style.display='none'; this.parentElement.textContent='MK'">
      </div>
      <div class="profile-info">
        <div class="profile-name">MKZ</div>
        <div class="profile-handle">
          <a href="https://x.com/MKZshft" target="_blank" rel="noopener">@MKZshft</a>
        </div>
      </div>
    </div>

    <div class="title-block">
      <h1 class="title">
        Colle le lien de la vidéo<br>
        <em>pour obtenir le pack</em>
      </h1>
      <p class="subtitle">Crée des vidéos d’animation 3D juste avec un sujet + des personnages</p>
    </div>

    <div class="form-row">
      <input
        type="url"
        class="input"
        id="linkInput"
        placeholder="https://x.com/.../status/... ou lien vidéo"
        autocomplete="off"
        spellcheck="false"
      />
      <button class="btn" id="getBtn">Get pack</button>
    </div>

    <p class="hint">Sur le post, appuie sur l’icône de partage, puis <strong>Copy link</strong>.</p>
    <p class="error-msg" id="errorMsg">Colle un lien valide (X / Twitter / vidéo).</p>

    <div class="result" id="result">
      <a class="download-all" href="pack-3d-animation.zip" download>
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
          <polyline points="7 10 12 15 17 10"/>
          <line x1="12" y1="15" x2="12" y2="3"/>
        </svg>
        Download all (.zip)
      </a>

      <div class="files-card">
        <div class="files-header">What’s inside</div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">SKILL.md</div>
            <div class="file-desc">Méthode pour diriger Claude sur des vidéos 3D</div>
          </div>
          <a class="file-dl" href="SKILL.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">prompts.md</div>
            <div class="file-desc">Prompts prêts à coller dans Claude</div>
          </div>
          <a class="file-dl" href="prompts.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">characters.md</div>
            <div class="file-desc">Comment bien définir tes personnages</div>
          </div>
          <a class="file-dl" href="characters.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">shots.md</div>
            <div class="file-desc">Structure narrative + shot list</div>
          </div>
          <a class="file-dl" href="shots.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">prompts-image.md</div>
            <div class="file-desc">Prompts pour générer les personnages & décors</div>
          </div>
          <a class="file-dl" href="prompts-image.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">prompts-video.md</div>
            <div class="file-desc">Prompts pour animer les plans</div>
          </div>
          <a class="file-dl" href="prompts-video.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>

        <div class="file-item">
          <div class="file-info">
            <div class="file-name">workflow.md</div>
            <div class="file-desc">Du sujet jusqu’à la vidéo finale</div>
          </div>
          <a class="file-dl" href="workflow.md" download>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          </a>
        </div>
      </div>

      <p class="note">
        Tu donnes juste le <strong>sujet</strong> + les <strong>personnages</strong>.<br>
        Claude s’occupe du reste (structure, prompts, direction).
      </p>
    </div>
  </div>

  <div class="how-section">
    <div class="how-title">How it works</div>
    <div class="steps">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-text"><strong>Copie le lien</strong> de la vidéo ou du post X d’où tu viens.</div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-text">Colle-le ici et clique sur <strong>Get pack</strong>.</div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-text">Télécharge le pack et donne juste un sujet + des personnages à Claude.</div>
      </div>
    </div>
  </div>

  <div class="footer">
    Créé par <a href="https://x.com/MKZshft" target="_blank" rel="noopener">@MKZshft</a>
  </div>

  <script>
    const input = document.getElementById('linkInput');
    const btn = document.getElementById('getBtn');
    const result = document.getElementById('result');
    const errorMsg = document.getElementById('errorMsg');

    function isValidLink(url) {
      if (!url || url.trim().length < 8) return false;
      try {
        const u = new URL(url);
        return ['http:', 'https:'].includes(u.protocol);
      } catch {
        return false;
      }
    }

    function handleGet() {
      const link = input.value.trim();
      if (!isValidLink(link)) {
        errorMsg.textContent = t[6];
        errorMsg.classList.add('visible');
        result.classList.remove('visible');
        return;
      }
      errorMsg.classList.remove('visible');
      result.classList.add('visible');
      setTimeout(() => {
        result.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }, 80);
    }

    btn.addEventListener('click', handleGet);
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') handleGet();
    });

    // Langue selon le navigateur (anglais US par défaut)
    const T = {"en": ["Paste the video link", "to get the pack", "Make 3D animation videos with just a topic + characters", "https://x.com/.../status/... or video link", "Get pack", "On the post, tap the share icon, then <strong>Copy link</strong>.", "Paste a valid link (X / Twitter / video).", "Download all (.zip)", "What’s inside", "How to direct Claude on 3D videos", "Ready-to-paste prompts for Claude", "How to define your characters well", "Story structure + shot list", "Prompts to create characters & sets", "Prompts to animate the shots", "From topic to final video", "You just give the <strong>topic</strong> + the <strong>characters</strong>.<br>Claude handles the rest (structure, prompts, direction).", "How it works", "<strong>Copy the link</strong> of the video or X post you came from.", "Paste it here and click <strong>Get pack</strong>.", "Download the pack and just give Claude a topic + characters.", "Made by", "This file can’t be found on the site. Please try again later."], "fr": ["Colle le lien de la vidéo", "pour obtenir le pack", "Crée des vidéos d’animation 3D juste avec un sujet + des personnages", "https://x.com/.../status/... ou lien vidéo", "Obtenir le pack", "Sur le post, appuie sur l’icône de partage, puis <strong>Copier le lien</strong>.", "Colle un lien valide (X / Twitter / vidéo).", "Tout télécharger (.zip)", "Contenu du pack", "Méthode pour diriger Claude sur des vidéos 3D", "Prompts prêts à coller dans Claude", "Comment bien définir tes personnages", "Structure narrative + liste des plans", "Prompts pour générer les personnages & décors", "Prompts pour animer les plans", "Du sujet jusqu’à la vidéo finale", "Tu donnes juste le <strong>sujet</strong> + les <strong>personnages</strong>.<br>Claude s’occupe du reste (structure, prompts, direction).", "Comment ça marche", "<strong>Copie le lien</strong> de la vidéo ou du post X d’où tu viens.", "Colle-le ici et clique sur <strong>Obtenir le pack</strong>.", "Télécharge le pack et donne juste un sujet + des personnages à Claude.", "Créé par", "Ce fichier est introuvable sur le site. Réessaie plus tard."], "es": ["Pega el enlace del vídeo", "para conseguir el pack", "Crea vídeos de animación 3D solo con un tema + personajes", "https://x.com/.../status/... o enlace de vídeo", "Obtener pack", "En el post, toca el icono de compartir y luego <strong>Copiar enlace</strong>.", "Pega un enlace válido (X / Twitter / vídeo).", "Descargar todo (.zip)", "Qué incluye", "Método para dirigir a Claude en vídeos 3D", "Prompts listos para pegar en Claude", "Cómo definir bien tus personajes", "Estructura narrativa + lista de planos", "Prompts para crear personajes y escenarios", "Prompts para animar los planos", "Del tema al vídeo final", "Tú solo das el <strong>tema</strong> + los <strong>personajes</strong>.<br>Claude se encarga del resto (estructura, prompts, dirección).", "Cómo funciona", "<strong>Copia el enlace</strong> del vídeo o del post de X del que vienes.", "Pégalo aquí y haz clic en <strong>Obtener pack</strong>.", "Descarga el pack y dale a Claude un tema + personajes.", "Creado por", "No se encuentra este archivo en el sitio. Inténtalo más tarde."], "de": ["Füge den Videolink ein", "um das Pack zu erhalten", "Erstelle 3D-Animationsvideos nur mit Thema + Figuren", "https://x.com/.../status/... oder Videolink", "Pack holen", "Tippe beim Post auf Teilen und dann auf <strong>Link kopieren</strong>.", "Füge einen gültigen Link ein (X / Twitter / Video).", "Alles herunterladen (.zip)", "Das ist drin", "So leitest du Claude bei 3D-Videos an", "Fertige Prompts für Claude", "So definierst du deine Figuren", "Erzählstruktur + Shotlist", "Prompts für Figuren & Kulissen", "Prompts zum Animieren der Szenen", "Vom Thema zum fertigen Video", "Du gibst nur <strong>Thema</strong> + <strong>Figuren</strong> an.<br>Claude übernimmt den Rest (Struktur, Prompts, Regie).", "So funktioniert’s", "<strong>Kopiere den Link</strong> des Videos oder X-Posts, von dem du kommst.", "Füge ihn hier ein und klicke auf <strong>Pack holen</strong>.", "Lade das Pack herunter und gib Claude Thema + Figuren.", "Erstellt von", "Diese Datei wurde auf der Seite nicht gefunden. Versuch es später erneut."], "it": ["Incolla il link del video", "per ottenere il pacchetto", "Crea video di animazione 3D con solo un tema + personaggi", "https://x.com/.../status/... o link video", "Ottieni il pacchetto", "Sul post, tocca l’icona di condivisione, poi <strong>Copia link</strong>.", "Incolla un link valido (X / Twitter / video).", "Scarica tutto (.zip)", "Cosa contiene", "Come guidare Claude nei video 3D", "Prompt pronti da incollare in Claude", "Come definire bene i personaggi", "Struttura narrativa + lista inquadrature", "Prompt per creare personaggi e scenari", "Prompt per animare le inquadrature", "Dal tema al video finale", "Tu dai solo il <strong>tema</strong> + i <strong>personaggi</strong>.<br>Claude fa il resto (struttura, prompt, regia).", "Come funziona", "<strong>Copia il link</strong> del video o del post X da cui arrivi.", "Incollalo qui e clicca su <strong>Ottieni il pacchetto</strong>.", "Scarica il pacchetto e dai a Claude un tema + personaggi.", "Creato da", "File non trovato sul sito. Riprova più tardi."], "pt": ["Cole o link do vídeo", "para pegar o pacote", "Crie vídeos de animação 3D só com um tema + personagens", "https://x.com/.../status/... ou link do vídeo", "Pegar pacote", "No post, toque no ícone de compartilhar e depois em <strong>Copiar link</strong>.", "Cole um link válido (X / Twitter / vídeo).", "Baixar tudo (.zip)", "O que vem dentro", "Como dirigir o Claude em vídeos 3D", "Prompts prontos para colar no Claude", "Como definir bem seus personagens", "Estrutura narrativa + lista de planos", "Prompts para criar personagens e cenários", "Prompts para animar os planos", "Do tema ao vídeo final", "Você só dá o <strong>tema</strong> + os <strong>personagens</strong>.<br>O Claude cuida do resto (estrutura, prompts, direção).", "Como funciona", "<strong>Copie o link</strong> do vídeo ou post do X de onde você veio.", "Cole aqui e clique em <strong>Pegar pacote</strong>.", "Baixe o pacote e dê ao Claude um tema + personagens.", "Criado por", "Arquivo não encontrado no site. Tente mais tarde."], "ru": ["Вставьте ссылку на видео", "чтобы получить набор", "Создавайте 3D-анимацию: нужны только тема и персонажи", "https://x.com/.../status/... или ссылка на видео", "Получить набор", "В посте нажмите значок «Поделиться», затем <strong>Копировать ссылку</strong>.", "Вставьте правильную ссылку (X / Twitter / видео).", "Скачать всё (.zip)", "Что внутри", "Как направлять Claude при создании 3D-видео", "Готовые промпты для Claude", "Как описать персонажей", "Структура сюжета + список кадров", "Промпты для персонажей и декораций", "Промпты для анимации кадров", "От темы до готового видео", "Вы задаёте <strong>тему</strong> и <strong>персонажей</strong>.<br>Остальное делает Claude (структура, промпты, режиссура).", "Как это работает", "<strong>Скопируйте ссылку</strong> на видео или пост в X, откуда вы пришли.", "Вставьте её сюда и нажмите <strong>Получить набор</strong>.", "Скачайте набор и дайте Claude тему и персонажей.", "Автор:", "Файл не найден на сайте. Попробуйте позже."], "zh": ["粘贴视频链接", "即可获取素材包", "只需主题和角色，就能制作3D动画视频", "https://x.com/.../status/... 或视频链接", "获取素材包", "在帖子上点击分享图标，然后选择<strong>复制链接</strong>。", "请粘贴有效链接（X / Twitter / 视频）。", "全部下载 (.zip)", "包含内容", "指导 Claude 制作3D视频的方法", "可直接粘贴到 Claude 的提示词", "如何设定好角色", "叙事结构 + 分镜表", "生成角色和场景的提示词", "让镜头动起来的提示词", "从主题到成片", "你只需提供<strong>主题</strong>和<strong>角色</strong>。<br>其余交给 Claude（结构、提示词、导演）。", "使用方法", "<strong>复制链接</strong>：你看到的视频或 X 帖子。", "粘贴到这里，然后点击<strong>获取素材包</strong>。", "下载素材包，把主题和角色交给 Claude。", "制作者", "网站上找不到该文件，请稍后再试。"], "ja": ["動画のリンクを貼って", "パックを入手", "テーマとキャラクターだけで3Dアニメ動画を作成", "https://x.com/.../status/... または動画リンク", "パックを入手", "投稿の共有アイコンを押して、<strong>リンクをコピー</strong>を選んでください。", "正しいリンクを貼ってください（X / Twitter / 動画）。", "すべてダウンロード (.zip)", "内容", "3D動画でClaudeに指示する方法", "Claudeに貼るだけのプロンプト", "キャラクター設定のコツ", "ストーリー構成 + ショットリスト", "キャラと背景を生成するプロンプト", "カットを動かすプロンプト", "テーマから完成動画まで", "<strong>テーマ</strong>と<strong>キャラクター</strong>を伝えるだけ。<br>あとはClaudeにおまかせ（構成、プロンプト、演出）。", "使い方", "元の動画やXの投稿の<strong>リンクをコピー</strong>します。", "ここに貼って<strong>パックを入手</strong>を押します。", "パックをダウンロードして、テーマとキャラをClaudeに伝えます。", "作成者", "ファイルが見つかりません。後でもう一度お試しください。"], "ko": ["영상 링크를 붙여넣고", "팩을 받으세요", "주제와 캐릭터만으로 3D 애니메이션 영상 만들기", "https://x.com/.../status/... 또는 영상 링크", "팩 받기", "게시물에서 공유 아이콘을 누른 뒤 <strong>링크 복사</strong>를 선택하세요.", "올바른 링크를 붙여넣으세요 (X / Twitter / 영상).", "모두 다운로드 (.zip)", "구성", "3D 영상에서 Claude를 지휘하는 방법", "Claude에 바로 붙여넣는 프롬프트", "캐릭터를 잘 정의하는 법", "스토리 구조 + 샷 리스트", "캐릭터와 배경 생성 프롬프트", "장면 애니메이션 프롬프트", "주제부터 완성 영상까지", "<strong>주제</strong>와 <strong>캐릭터</strong>만 알려주세요.<br>나머지는 Claude가 처리합니다 (구성, 프롬프트, 연출).", "이용 방법", "보고 온 영상이나 X 게시물의 <strong>링크를 복사</strong>하세요.", "여기에 붙여넣고 <strong>팩 받기</strong>를 누르세요.", "팩을 다운로드하고 Claude에 주제와 캐릭터를 알려주세요.", "제작", "사이트에서 파일을 찾을 수 없습니다. 나중에 다시 시도하세요."], "ar": ["الصق رابط الفيديو", "للحصول على الحزمة", "أنشئ فيديوهات رسوم ثلاثية الأبعاد بموضوع وشخصيات فقط", "https://x.com/.../status/...", "احصل على الحزمة", "في المنشور، اضغط أيقونة المشاركة ثم <strong>نسخ الرابط</strong>.", "الصق رابطًا صالحًا (X / Twitter / فيديو).", "تنزيل الكل (.zip)", "محتويات الحزمة", "طريقة توجيه Claude في الفيديوهات ثلاثية الأبعاد", "أوامر جاهزة للصق في Claude", "كيف تحدد شخصياتك جيدًا", "بنية القصة + قائمة اللقطات", "أوامر لإنشاء الشخصيات والخلفيات", "أوامر لتحريك اللقطات", "من الموضوع إلى الفيديو النهائي", "أنت تقدم <strong>الموضوع</strong> و<strong>الشخصيات</strong> فقط.<br>ويتولى Claude الباقي (البنية والأوامر والإخراج).", "كيف يعمل", "<strong>انسخ رابط</strong> الفيديو أو منشور X الذي جئت منه.", "الصقه هنا واضغط <strong>احصل على الحزمة</strong>.", "نزّل الحزمة وأعط Claude موضوعًا وشخصيات.", "من إعداد", "الملف غير موجود على الموقع. حاول لاحقًا."]};
    const lang = (navigator.languages || [navigator.language || 'en'])
      .map(l => l.slice(0, 2).toLowerCase()).find(l => T[l]) || 'en';
    const t = T[lang];
    document.documentElement.lang = { en: 'en-US', pt: 'pt-BR', zh: 'zh-CN' }[lang] || lang;
    if (lang === 'ar') { document.documentElement.dir = 'rtl'; document.getElementById('linkInput').dir = 'ltr'; }

    const $ = s => document.querySelector(s);
    const all = s => document.querySelectorAll(s);
    $('.title').innerHTML = t[0] + '<br><em>' + t[1] + '</em>';
    $('.subtitle').textContent = t[2];
    $('#linkInput').placeholder = t[3];
    $('#getBtn').textContent = t[4];
    $('.hint').innerHTML = t[5];
    $('#errorMsg').textContent = t[6];
    $('.download-all').lastChild.textContent = ' ' + t[7];
    $('.files-header').textContent = t[8];
    all('.file-desc').forEach((el, i) => { el.textContent = t[9 + i]; el.title = t[9 + i]; });
    $('.note').innerHTML = t[16];
    $('.how-title').textContent = t[17];
    all('.step-text').forEach((el, i) => el.innerHTML = t[18 + i]);
    $('.footer').firstChild.textContent = t[21] + ' ';

    // Téléchargements : affiche un message si le fichier manque
    all('.download-all, .file-dl').forEach(a => a.addEventListener('click', async e => {
      if (location.protocol === 'file:') return;
      e.preventDefault();
      let missing = a.getAttribute('href');
      try {
        const get = async link => {
          const name = link.getAttribute('href');
          const r = await fetch(link.href);
          if (!r.ok) { missing = name; throw new Error(r.status); }
          return { name, data: new Uint8Array(await r.arrayBuffer()) };
        };
        // Le zip est fabriqué dans le navigateur à partir des fichiers .md
        const zipAll = a.classList.contains('download-all');
        const blob = zipAll
          ? makeZip(await Promise.all([...all('.file-dl')].map(get)))
          : new Blob([(await get(a)).data]);
        const url = URL.createObjectURL(blob);
        const tmp = document.createElement('a');
        tmp.href = url;
        tmp.download = a.getAttribute('href').split('/').pop();
        document.body.appendChild(tmp);
        tmp.click();
        tmp.remove();
        setTimeout(() => URL.revokeObjectURL(url), 10000);
        errorMsg.classList.remove('visible');
      } catch {
        errorMsg.textContent = t[22] + ' (' + missing + ')';
        errorMsg.classList.add('visible');
        errorMsg.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
    }));

    // Zip sans compression (aucune librairie nécessaire)
    function crc32(d) {
      let c = -1;
      for (const x of d) { c ^= x; for (let k = 0; k < 8; k++) c = (c >>> 1) ^ (0xEDB88320 & -(c & 1)); }
      return (c ^ -1) >>> 0;
    }
    function makeZip(files) {
      const n16 = v => [v & 255, (v >> 8) & 255];
      const n32 = v => [...n16(v), ...n16(v >>> 16)];
      const parts = [], dir = [];
      let off = 0;
      for (const f of files) {
        const name = new TextEncoder().encode(f.name);
        const info = [...n16(20), ...n16(0x800), ...n16(0), ...n16(0), ...n16(33), ...n32(crc32(f.data)),
          ...n32(f.data.length), ...n32(f.data.length), ...n16(name.length), ...n16(0)];
        parts.push(new Uint8Array([...n32(0x04034b50), ...info]), name, f.data);
        dir.push(new Uint8Array([...n32(0x02014b50), ...n16(20), ...info, ...n16(0), ...n16(0), ...n16(0), ...n32(0), ...n32(off)]), name);
        off += 30 + name.length + f.data.length;
      }
      const size = dir.reduce((t, x) => t + x.length, 0);
      const end = new Uint8Array([...n32(0x06054b50), ...n32(0), ...n16(files.length), ...n16(files.length), ...n32(size), ...n32(off), ...n16(0)]);
      return new Blob([...parts, ...dir, end], { type: 'application/zip' });
    }
  </script>
</body>
</html>
