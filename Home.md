<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Arte Express Studio | Street Premium</title>

  <!-- ====== GOOGLE FONT STREET ====== -->
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;900&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      font-family: 'Montserrat', sans-serif;
      background-color: #0b0b0b;
      color: #ffffff;
    }

    header {
      background: linear-gradient(90deg, #000000, #111111);
      padding: 30px;
      text-align: center;
      border-bottom: 2px solid #00ffcc;
    }

    header h1 {
      margin: 0;
      font-size: 34px;
      font-weight: 900;
      letter-spacing: 4px;
    }

    nav {
      margin-top: 15px;
    }

    nav a {
      color: #ffffff;
      text-decoration: none;
      margin: 0 15px;
      font-weight: 700;
      transition: 0.3s;
    }

    nav a:hover {
      color: #00ffcc;
    }

    .hero {
      text-align: center;
      padding: 80px 20px;
      background: #111;
    }

    .hero h2 {
      font-size: 32px;
      margin-bottom: 20px;
    }

    .hero p {
      max-width: 700px;
      margin: auto;
      color: #ccc;
    }

    section {
      padding: 60px 20px;
      max-width: 1100px;
      margin: auto;
    }

    h2 {
      border-left: 5px solid #00ffcc;
      padding-left: 15px;
      margin-bottom: 30px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .card {
      background: #1a1a1a;
      padding: 30px;
      border-radius: 12px;
      transition: 0.3s;
      border: 1px solid #222;
    }

    .card:hover {
      transform: translateY(-5px);
      border: 1px solid #00ffcc;
    }

    .price {
      font-size: 22px;
      font-weight: 700;
      margin: 15px 0;
    }

    .btn {
      display: inline-block;
      background: #00ffcc;
      color: #000;
      padding: 12px 25px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: 700;
      transition: 0.3s;
    }

    .btn:hover {
      background: #00ccaa;
    }

    footer {
      background: #000;
      text-align: center;
      padding: 30px;
      font-size: 14px;
      color: #888;
      border-top: 1px solid #111;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 24px;
      }
      .hero h2 {
        font-size: 24px;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>ARTE EXPRESS STUDIO</h1>
  <nav>
    <a href="#servicos">Serviços</a>
    <a href="#packs">Packs</a>
    <a href="#contato">Contato</a>
  </nav>
</header>

<section class="hero">
  <h2>Vetorização & Artes Street Premium</h2>
  <p>Arquivos profissionais prontos para gráfica e sublimação. Entrega rápida, qualidade premium e padrão profissional.</p>
</section>

<section id="servicos">
  <h2>Serviços de Vetorização</h2>
  <div class="grid">

    <div class="card">
      <h3>Logo Simples</h3>
      <p>Ideal para logos básicas com poucas cores.</p>
      <div class="price">R$25</div>
      <!-- COLOQUE SEU LINK PIX AQUI -->
      <a href="SEU_LINK_PIX_AQUI" class="btn" target="_blank">Pagar via Pix</a>
    </div>

    <div class="card">
      <h3>Logo Média</h3>
      <p>Mais detalhes e ajustes profissionais.</p>
      <div class="price">R$40</div>
      <a href="SEU_LINK_PIX_AQUI" class="btn" target="_blank">Pagar via Pix</a>
    </div>

    <div class="card">
      <h3>Logo Complexa</h3>
      <p>Alto nível de detalhe e acabamento premium.</p>
      <div class="price">R$70</div>
      <a href="SEU_LINK_PIX_AQUI" class="btn" target="_blank">Pagar via Pix</a>
    </div>

  </div>
</section>

<section id="packs">
  <h2>Packs Digitais</h2>
  <div class="grid">

    <div class="card">
      <h3>Pack 20 Artes Street</h3>
      <p>300dpi pronto para sublimação.</p>
      <div class="price">R$39</div>
      <a href="SEU_LINK_PIX_AQUI" class="btn" target="_blank">Comprar Agora</a>
    </div>

    <div class="card">
      <h3>Pack 50 Artes Premium</h3>
      <p>Estampas exclusivas estilo street premium.</p>
      <div class="price">R$79</div>
      <a href="SEU_LINK_PIX_AQUI" class="btn" target="_blank">Comprar Agora</a>
    </div>

  </div>
</section>

<section id="contato">
  <h2>Contato</h2>
  <p>Email: seuemail@email.com</p>
  <p>WhatsApp: (00) 00000-0000</p>
  <p>Instagram: @seuperfil</p>
</section>

<footer>
  © 2026 Arte Express Studio - Todos os direitos reservados.
</footer>

</body>
</html>

