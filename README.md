<<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Pink White - Design elegante, moderno e sustentável para a web.">
  <title>Pink White</title>

  <style>
    /* Variáveis de cores (Tom Rosa e Branco) */
    :root {
      --bg-color: #ffffff;
      --text-color: #4a3e3e;
      --primary-pink: #ff6b8b;
      --light-pink: #fff0f3;
      --accent-pink: #d81b60;
      --border-color: #f8bbd0;
    }

    /* Suporte ao modo escuro otimizado para economizar bateria */
    @media (prefers-color-scheme: dark) {
      :root {
        --bg-color: #1a0f12;
        --text-color: #fce4ec;
        --primary-pink: #ff8da1;
        --light-pink: #2a151b;
        --accent-pink: #ff4081;
        --border-color: #880e4f;
      }
    }

    /* Reset básico para código limpo */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      line-height: 1.6;
      padding: 1.5rem;
      max-width: 900px;
      margin: 0 auto;
    }

    /* Cabeçalho e Navegação */
    header {
      text-align: center;
      padding: 2rem 0;
      border-bottom: 2px solid var(--primary-pink);
    }

    h1 {
      color: var(--primary-pink);
      font-size: 2.8rem;
      margin-bottom: 0.2rem;
    }

    .tagline {
      font-size: 1.1rem;
      opacity: 0.9;
      margin-bottom: 1.5rem;
    }

    nav ul {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      list-style: none;
    }

    nav a {
      color: var(--accent-pink);
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    /* Layout do Conteúdo Principal */
    main {
      margin-top: 2rem;
      display: grid;
      gap: 2rem;
    }

    .card {
      background-color: var(--light-pink);
      padding: 1.5rem;
      border-radius: 12px;
      border-left: 5px solid var(--primary-pink);
    }

    /* Grid para os Serviços */
    .grid-services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
    }

    .service-item {
      background: var(--bg-color);
      padding: 1rem;
      border-radius: 8px;
      border: 1px solid var(--border-color);
    }

    h2 {
      color: var(--accent-pink);
      margin-bottom: 0.8rem;
    }

    h3 {
      color: var(--primary-pink);
      margin-bottom: 0.4rem;
    }

    ul.features-list {
      padding-left: 1.2rem;
      margin-top: 0.5rem;
    }

    /* Formulário Sustentável (Sem JS) */
    form {
      display: grid;
      gap: 1rem;
    }

    input, textarea {
      width: 100%;
      padding: 0.8rem;
      border: 1px solid var(--border-color);
      border-radius: 6px;
      background-color: var(--bg-color);
      color: var(--text-color);
    }

    button {
      background-color: var(--primary-pink);
      color: white;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
      width: fit-content;
    }

    button:hover {
      background-color: var(--accent-pink);
    }

    /* Rodapé */
    footer {
      margin-top: 3rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border-color);
      text-align: center;
      font-size: 0.875rem;
      opacity: 0.8;
    }
  </style>
</head>
<body>

  <header>
    <h1>Pink White</h1>
    <p class="tagline">Estética minimalista com foco em alta eficiência e sustentabilidade.</p>
    <nav>
      <ul>
        <li><a href="#sobre">Sobre</a></li>
        <li><a href="#servicos">Diferenciais</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="sobre" class="card">
      <h2>Sobre o Projeto Pink White</h2>
      <p>O <strong>Pink White</strong> foi planejado para provar que é possível ter um site bonito, moderno e funcional sem sobrecarregar a internet. Reduzimos drasticamente a transferência de dados e o uso de processamento no seu navegador.</p>
      
      <ul class="features-list">
        <li><strong>Consumo Reduzido:</strong> Gera menos emissões de CO₂ por visualização.</li>
        <li><strong>Velocidade Máxima:</strong> Carregamento quase instantâneo mesmo em redes lentas.</li>
        <li><strong>Acessibilidade:</strong> Estrutura limpa adaptada para leitores de tela.</li>
      </ul>
    </section>

    <section id="servicos" class="card">
      <h2>O que torna este site sustentável?</h2>
      <div class="grid-services">
        <div class="service-item">
          <h3>Sem Scripts Pesados</h3>
          <p>Não utilizamos dependências nem bibliotecas pesadas de JavaScript, economizando a bateria do seu aparelho.</p>
        </div>
        <div class="service-item">
          <h3>Fontes do Sistema</h3>
          <p>Utilizamos as fontes já existentes no seu dispositivo para evitar downloads desnecessários no servidor.</p>
        </div>
        <div class="service-item">
          <h3>Design Inteligente</h3>
          <p>Cores e layout estilizados inteiramente via CSS puro, garantindo um visual leve em rosa e branco.</p>
        </div>
      </div>
    </section>

    <section id="contato" class="card">
      <h2>Entre em Contato</h2>
      <p>Envie sua mensagem diretamente para nossa equipe:</p>
      <br>
      <form action="#" method="post">
        <div>
          <label for="nome">Nome:</label>
          <input type="text" id="nome" name="nome" placeholder="Seu nome completo" required>
        </div>
        <div>
          <label for="email">E-mail:</label>
          <input type="email" id="email" name="email" placeholder="seuemail@exemplo.com" required>
        </div>
        <div>
          <label for="mensagem">Mensagem:</label>
          <textarea id="mensagem" name="mensagem" rows="4" placeholder="Escreva sua mensagem..." required></textarea>
        </div>
        <button type="submit">Enviar Mensagem</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Pink White. Desenvolvido com foco em ecologia digital.</p>
  </footer>

</body>
</html>
