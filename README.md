<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="description" content="NaLargada — A plataforma definitiva para fãs, equipes e entusiastas da Fórmula 1.">
  <title>NaLargada — Onde a Corrida Começa</title>
  <link rel="icon" href="data:," />

  <style>
    /* ======================= RESET (mobile-first) ======================= */
    *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
    :root{
      --bg:#0b0b0b;--card:#111;--accent:#ff1e00;--light:#e6e6e6;
      --glass:rgba(255,255,255,0.06);--radius:14px;--gap:16px;--speed:.22s;
      --header-height: 70px; /* Altura aproximada do header */
    }
    
    html{
      scroll-behavior:smooth;
      /* CORREÇÃO: Garante que o link âncora não fique escondido atrás do header fixo */
      scroll-padding-top: calc(var(--header-height) + 20px);
    }
    
    body{
      font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      background:var(--bg); color:var(--light); line-height:1.5;
      -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
      padding-bottom:40px;
    }
    img{max-width:100%;height:auto;display:block}

    /* ======================= HEADER ======================= */
    header{
      position:sticky; top:0; z-index:60;
      background:linear-gradient(180deg, rgba(0,0,0,0.8), rgba(0,0,0,0.6));
      border-bottom:1px solid rgba(255,255,255,0.03); backdrop-filter: blur(10px);
      height: var(--header-height);
      display: flex; align-items: center;
    }
    .container{width:92%;max-width:1200px;margin:0 auto;padding:12px 0}
    .nav{display:flex;align-items:center;justify-content:space-between;gap:12px; width: 100%;}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{
      width:40px;height:40px;border-radius:10px;background:var(--accent);display:grid;place-items:center;
      color:#fff;font-weight:700;font-size:1rem;
    }
    .brand h1{font-size:1.05rem;margin:0;color:#fff}
    nav a{color:var(--light);text-decoration:none;margin-left:12px;padding:6px;border-radius:8px; font-size: 0.95rem;}
    nav a:focus, nav a:hover{outline:none;color:var(--accent);background:rgba(255,30,0,0.06)}

    /* favorites counter */
    .meta{display:flex;gap:12px;align-items:center;color:var(--light)}
    .fav-count{background:rgba(255,255,255,0.03);padding:6px 10px;border-radius:8px;font-weight:600; font-size: 0.9rem;}

    /* ======================= HERO ======================= */
    .hero{
      padding:60px 0 70px;background:
      linear-gradient(0deg, rgba(0,0,0,0.6), rgba(0,0,0,0.4)),
      url('https://images.unsplash.com/photo-1568605117036-5fe5e7bab0b7?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
      text-align:center;position:relative;
      border-bottom: 1px solid rgba(255,255,255,0.05);
    }
    .hero-content{max-width:820px;margin:0 auto;padding:0 12px;position:relative;z-index:2}
    .hero h2{font-size:2.5rem;color:#fff;margin-bottom:8px; text-shadow: 0 2px 10px rgba(0,0,0,0.5);}
    .hero p{color:#e0e0e0;margin-bottom:24px;font-size:1.1rem; text-shadow: 0 1px 4px rgba(0,0,0,0.5);}
    .btn-main{background:var(--accent);color:#fff;padding:12px 24px;border-radius:12px;text-decoration:none;display:inline-block; font-weight: 600; transition: background 0.2s;}
    .btn-main:hover{background:#cc1800;}

    /* ======================= CONTROLES: BUSCA / FILTROS ======================= */
    .controls{display:flex;flex-direction:column;gap:8px;padding:22px 0}
    .controls .row{display:flex;gap:8px;flex-wrap:wrap}
    .search{
      flex:1;min-width:180px;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.06);
      background:rgba(255,255,255,0.02);color:var(--light); font-size: 1rem;
    }
    .search:focus{outline:none; border-color: var(--accent);}
    .clear-btn{background:none;border:1px solid rgba(255,255,255,0.06);padding:8px 16px;border-radius:8px;color:var(--light);cursor:pointer}
    .clear-btn:hover{background:rgba(255,255,255,0.05);}

    /* ======================= SECTIONS / CARDS (GRID) ======================= */
    section{padding:40px 0}
    h3.section-title{font-size:1.6rem;color:#fff; border-left: 4px solid var(--accent); padding-left: 12px; margin-bottom:24px}
    
    .grid{
      display:grid;gap:20px;
      grid-template-columns:1fr;
    }
    @media(min-width:700px){ .grid{grid-template-columns:repeat(2,1fr)} }
    @media(min-width:1000px){ .grid{grid-template-columns:repeat(3,1fr)} }

    .card{
      background:var(--card);padding:16px;border-radius:var(--radius);
      border:1px solid rgba(255,255,255,0.04);display:flex;flex-direction:column;gap:12px;
      transition:transform var(--speed), box-shadow var(--speed);
      position: relative; overflow: hidden;
    }
    .card:focus{outline:3px solid rgba(255,30,0,0.3)}
    .card:hover{transform:translateY(-4px);box-shadow:0 10px 20px rgba(0,0,0,0.4); border-color: rgba(255,255,255,0.1);}
    
    .card .thumb{
      height:180px; border-radius:10px; overflow:hidden; background:#000; position: relative;
    }
    .card .thumb img {transition: transform 0.4s ease;}
    .card:hover .thumb img {transform: scale(1.05);}

    .card h4{color:#fff;font-size:1.1rem;margin-top:4px; line-height: 1.3;}
    .card p{color:#aaa;font-size:.95rem;flex:1; line-height: 1.4;}

    .card .row{display:flex;align-items:center;justify-content:space-between;gap:8px; margin-top: auto;}

    .fav-btn{
      background:transparent;border:1px solid rgba(255,255,255,0.1);color:var(--light);
      padding:8px 12px;border-radius:8px;cursor:pointer; font-size: 0.85rem;
      transition: all 0.2s;
    }
    .fav-btn:hover{background:rgba(255,255,255,0.05);}
    .fav-btn.active{background:rgba(255,30,0,0.15);color:var(--accent);border-color:var(--accent)}

    .details{font-size:.9rem;color:#cfcfcf; background: rgba(255,255,255,0.03); padding: 10px; border-radius: 8px;}

    /* ======================= FORMULÁRIO (ACESSÍVEL) ======================= */
    .form-card{max-width:720px;margin:0 auto}
    form{display:flex;flex-direction:column;gap:16px;background:#111;padding:24px;border-radius:14px;border:1px solid rgba(255,255,255,0.03)}
    label{font-size:.9rem;color:#ddd; margin-bottom: 4px; display: block;}
    input,textarea,select{
      width: 100%;
      padding:12px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);
      background:#0a0a0a;color:var(--light); font-family: inherit;
    }
    input:focus, textarea:focus, select:focus{
      outline: none; border-color: var(--accent);
    }
    
    /* MELHORIA: Feedback visual para campos inválidos ao focar */
    input:focus:invalid, textarea:focus:invalid {
      border-color: #ff4444;
    }

    button[type="submit"]{background:var(--accent);color:#fff;border:none;padding:14px;border-radius:10px;cursor:pointer; font-weight: bold; font-size: 1rem;}
    button[type="submit"]:hover{background:#d41900;}

    /* ======================= RODAPÉ ======================= */
    footer{padding:40px 0;text-align:center;color:#666;border-top:1px solid rgba(255,255,255,0.03);margin-top:40px; font-size: 0.9rem;}

    /* small utilities */
    .muted{color:#888;font-size:.9rem}
    .sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
    .hidden {display: none;}
  </style>
</head>
<body>

  <header>
    <div class="container nav" role="navigation" aria-label="Navegação principal">
      <div class="brand" aria-hidden="false">
        <div class="logo" aria-hidden="true">NL</div>
        <div>
          <h1 style="font-size:1rem;margin:0">NaLargada</h1>
          <div class="muted" style="font-size:.75rem; color:#888">F1 • Notícias e Dados</div>
        </div>
      </div>

      <div style="display:flex;align-items:center;gap:12px">
        <nav aria-label="Links do site" class="hide-mobile">
          <a href="#noticias">Notícias</a>
          <a href="#app">App</a>
          <a href="#contato">Contato</a>
        </nav>

        <div class="meta" aria-hidden="false">
          <div class="fav-count" id="favCount" aria-live="polite">Favoritos: 0</div>
        </div>
      </div>
    </div>
  </header>

  <section class="hero" aria-labelledby="heroTitle">
    <div class="hero-content container">
      <h2 id="heroTitle">Onde a corrida começa</h2>
      <p>Análises, dados, bastidores e tudo que acontece antes da luz apagar.</p>
      <a class="btn-main" href="#noticias">Ver Últimas Notícias</a>
    </div>
  </section>

  <section class="container" aria-label="Controles de busca e filtros">
    <div class="controls" role="search" aria-labelledby="searchLabel">
      <label id="searchLabel" class="sr-only" for="searchInput">Buscar notícias</label>
      <div class="row">
        <input id="searchInput" class="search" type="search" placeholder="Buscar por título, piloto ou equipe..." aria-label="Buscar notícias" />
        <button id="clearSearch" class="clear-btn" aria-label="Limpar busca">Limpar</button>
      </div>
    </div>
  </section>

  <section id="noticias" class="container" aria-labelledby="noticiasTitle">
    <h3 id="noticiasTitle" class="section-title">Últimas do Paddock</h3>
    <div id="newsGrid" class="grid" role="list" aria-live="polite">
      </div>
  </section>

  <section id="app" class="container" aria-labelledby="appTitle">
    <h3 id="appTitle" class="section-title">Aplicativo NaLargada</h3>
    <div class="grid">
      <div class="card" tabindex="0">
        <h4>Acompanhamento ao vivo</h4>
        <p class="muted">Tempos, posições, setores, DRS e dados telemétricos no celular.</p>
      </div>
      <div class="card" tabindex="0">
        <h4>Modo Fan Zone</h4>
        <p class="muted">Enquetes, votações e feed de fotos para interagir durante os GPs.</p>
      </div>
      <div class="card" tabindex="0">
        <h4>Alertas instantâneos</h4>
        <p class="muted">Notificações sobre bandeiras, Safety Car e incidentes.</p>
      </div>
    </div>
  </section>

  <section id="contato" class="container" aria-labelledby="contatoTitle">
    <h3 id="contatoTitle" class="section-title">Fale Conosco</h3>
    <div class="form-card">
      <form id="contactForm" novalidate aria-describedby="formNote">
        <div>
          <label for="name">Nome</label>
          <input id="name" name="name" type="text" required aria-required="true" placeholder="Seu nome completo" />
        </div>

        <div>
          <label for="email">Email</label>
          <input id="email" name="email" type="email" required aria-required="true" placeholder="seu@exemplo.com" />
        </div>

        <div>
          <label for="subject">Assunto</label>
          <select id="subject" name="subject" required>
            <option value="">Escolha um assunto</option>
            <option value="parceria">Parceria</option>
            <option value="bug">Relatar bug</option>
            <option value="outros">Outros</option>
          </select>
        </div>

        <div>
          <label for="message">Mensagem</label>
          <textarea id="message" name="message" rows="5" required placeholder="Escreva sua mensagem"></textarea>
        </div>

        <div id="formNote" class="muted">Todos os campos são obrigatórios.</div>
        <div aria-live="polite" id="formFeedback" class="muted" style="min-height:1.2em; font-weight:bold;"></div>

        <button type="submit" aria-label="Enviar mensagem">Enviar Mensagem</button>
      </form>
    </div>
  </section>

  <footer>
    NaLargada © 2025 — A velocidade te espera na próxima curva.
  </footer>

  <script>
    /********* Dados Simulados (JSON) com Links de Imagem Corrigidos *********/
    const NEWS_JSON = [
      {
        "id": 101,
        "title": "Treinos livres: Mercedes domina manhã de sexta",
        "excerpt": "Mercedes apresenta ritmo forte nos setores 1 e 3 com nova configuração aerodinâmica.",
        "content": "A equipe trouxe um novo assoalho que parece ter resolvido os problemas de 'porpoising'. Hamilton liderou a sessão seguido de perto por Russell.",
        // CORREÇÃO: URL direta do Unsplash
        "image":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT0mSdplxFCkPxXKkPNZ2z5vicVFPeVKHT2gA&s",
        "tags":["Mercedes","Treino"]
      },
      {
        "id": 102,
        "title": "Verstappen tem problemas no Q2",
        "excerpt": "Problemas de freio atrasam volta rápida e deixam a classificação em dúvida.",
        "content": "A equipe Red Bull trabalhou furiosamente nos boxes. Max reclamou de falta de sensibilidade no pedal.",
        "image":"https://media.gettyimages.com/id/1816311899/pt/foto/abu-dhabi-united-arab-emirates-race-winner-max-verstappen-of-the-netherlands-driving-the.jpg?s=612x612&w=gi&k=20&c=kwZbFdf5XLSiQdtOdFSXPC5lx5mp9_DGQpVOla39tzc=",
        "tags":["Red Bull","Qualifying"]
      },
      {
        "id": 103,
        "title": "Leclerc: ‘Foco na corrida, não nos tempos’",
        "excerpt": "Piloto fala com confiança sobre a corrida e preparação da Ferrari.",
        "content": "Em entrevista, Leclerc afirmou que o desgaste de pneus está sob controle para o domingo.",
        "image":"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR65UA3vdYJJT77YkC05mddBWFM3QBJA7bgEA&s",
        "tags":["Ferrari","Entrevista"]
      }
    ];

    /********* Configuração e Estado *********/
    const LS_KEY = 'nalargada:favorites';
    let favorites = JSON.parse(localStorage.getItem(LS_KEY) || '[]');
    
    // Elementos do DOM
    const newsGrid = document.getElementById('newsGrid');
    const favCountEl = document.getElementById('favCount');
    const searchInput = document.getElementById('searchInput');
    const clearSearchBtn = document.getElementById('clearSearch');
    const form = document.getElementById('contactForm');
    const formFeedback = document.getElementById('formFeedback');

    // Atualiza contador visual
    function updateFavCount(){
      favCountEl.textContent = 'Favoritos: ' + (favorites.length || 0);
    }

    // Toggle Favorito (Salva no LocalStorage)
    function toggleFavorite(id){
      id = Number(id);
      const idx = favorites.indexOf(id);
      if(idx === -1) favorites.push(id);
      else favorites.splice(idx,1);
      
      localStorage.setItem(LS_KEY, JSON.stringify(favorites));
      // Re-renderiza para atualizar os ícones
      renderNews(searchInput.value); 
      updateFavCount();
    }

    // Helper para escapar HTML (Segurança básica)
    function escapeHtml(text){
      return String(text).replace(/[&<>"']/g, function(m){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]; });
    }

    // Cria o Card da Notícia
    function createNewsCard(item){
      const li = document.createElement('article');
      li.className = 'card';
      li.setAttribute('role','listitem');
      li.setAttribute('tabindex','0'); // Focável via teclado

      // CORREÇÃO: Placeholder para caso a imagem falhe
      const imgPlaceholder = 'https://placehold.co/600x400/1a1a1a/ff1e00?text=Sem+Imagem&font=roboto';

      li.innerHTML = `
        <div class="thumb" aria-hidden="false">
          <img 
            src="${item.image}" 
            alt="Notícia: ${escapeHtml(item.title)}" 
            onerror="this.onerror=null;this.src='${imgPlaceholder}';"
            style="width:100%;height:100%;object-fit:cover;" 
          />
        </div>
        <h4>${escapeHtml(item.title)}</h4>
        <p>${escapeHtml(item.excerpt)}</p>
        
        <div class="details hidden" id="d-${item.id}" style="display:none; margin-bottom:12px;">
            <strong>Detalhes:</strong> ${escapeHtml(item.content)}
        </div>

        <div class="row">
          <button class="fav-btn" data-id="${item.id}" aria-label="${favorites.includes(item.id) ? 'Remover dos favoritos' : 'Adicionar aos favoritos'}" aria-pressed="${favorites.includes(item.id)}">
            ${favorites.includes(item.id) ? '★ Favorito' : '☆ Favoritar'}
          </button>
          <span class="muted" style="font-size:0.8rem">Ler mais &darr;</span>
        </div>
      `;

      // Evento de Teclado no Card (Enter abre detalhes)
      li.addEventListener('keydown', (e) => {
        if(e.key === 'Enter' || e.key === ' '){
          e.preventDefault();
          toggleDetails(item.id, li);
        }
      });

      return li;
    }

    // Mostra/Esconde Detalhes
    function toggleDetails(id, liEl){
      const details = liEl.querySelector(`#d-${id}`);
      if(!details) return;
      const isHidden = details.style.display === 'none';
      details.style.display = isHidden ? 'block' : 'none';
      details.classList.toggle('hidden', !isHidden);
    }

    // Renderiza as notícias (com filtro opcional)
    function renderNews(filter=''){
      newsGrid.innerHTML = '';
      const normalized = (filter || '').trim().toLowerCase();

      // Filtra os dados
      const filtered = NEWS_JSON.filter(item=>{
        if(!normalized) return true;
        const hay = (item.title + ' ' + item.excerpt + ' ' + (item.tags||[]).join(' ')).toLowerCase();
        return hay.includes(normalized);
      });

      if(filtered.length === 0){
        const empty = document.createElement('div');
        empty.className = 'muted';
        empty.style.gridColumn = '1 / -1';
        empty.style.textAlign = 'center';
        empty.textContent = 'Nenhuma notícia encontrada com este termo.';
        newsGrid.appendChild(empty);
        return;
      }

      filtered.forEach(item=>{
        const card = createNewsCard(item);
        
        // Clique no botão de favorito
        const favBtn = card.querySelector('.fav-btn');
        favBtn.addEventListener('click', (e)=>{
          e.stopPropagation(); // Evita abrir o card ao clicar no botão
          toggleFavorite(item.id);
        });

        // Clique no card para expandir
        card.addEventListener('click', (e)=>{
          if(e.target.closest('.fav-btn') || e.target.tagName === 'A') return;
          toggleDetails(item.id, card);
        });

        // Estiliza estado ativo
        if(favorites.includes(item.id)){
          favBtn.classList.add('active');
        }

        newsGrid.appendChild(card);
      });
    }

    // Limpar busca
    clearSearchBtn.addEventListener('click', ()=>{
      searchInput.value = '';
      renderNews('');
      searchInput.focus();
    });

    // Input com Debounce (melhora performance na digitação)
    function debounce(fn, wait=250){
      let t;
      return function(...args){
        clearTimeout(t);
        t = setTimeout(()=>fn.apply(this,args), wait);
      }
    }

    searchInput.addEventListener('input', debounce((e)=>{
      renderNews(e.target.value);
    }, 200));

    // Inicialização
    updateFavCount();
    renderNews('');

    // Smooth Scroll Fallback
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', function(e){
        const href = this.getAttribute('href');
        if(href.length > 1){
          e.preventDefault();
          const el = document.querySelector(href);
          if(el) {
            el.scrollIntoView({behavior:'smooth', block:'start'});
            history.pushState(null, '', href);
          }
        }
      });
    });

    // Validação do Formulário
    form.addEventListener('submit', function(e){
      e.preventDefault();
      formFeedback.textContent = '';
      
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const subject = form.subject.value;
      const message = form.message.value.trim();

      // Validação básica
      if(!name || !email || !subject || !message){
        formFeedback.textContent = 'Por favor, preencha todos os campos obrigatórios.';
        formFeedback.style.color = '#ff6b6b';
        return;
      }
      
      const emailRe = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if(!emailRe.test(email)){
        formFeedback.textContent = 'Digite um e-mail válido.';
        formFeedback.style.color = '#ff6b6b';
        return;
      }

      // Sucesso simulado
      formFeedback.textContent = 'Mensagem enviada com sucesso! Obrigado.';
      formFeedback.style.color = '#4ade80'; // Verde
      form.reset();
      
      setTimeout(()=>{ formFeedback.textContent=''; }, 5000);
    });

    // Atalho de teclado: 'F' para favoritar o card focado
    document.addEventListener('keydown', function(e){
      if(e.key === 'f' || e.key === 'F'){
        const active = document.activeElement;
        if(active && active.classList.contains('card')){
          const btn = active.querySelector('.fav-btn');
          if(btn) btn.click();
        }
      }
    });

    // Debug Global
    window.NaLargada = { renderNews, toggleFavorite, favorites };
  </script>
</body>
</html>
trabalho de desenvolvimento front-end (trabalho final)
