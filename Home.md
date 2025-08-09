[text](url)<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IC Estofados</title>
  <style>
    body {
      margin: 0;
      font-family: 'Times New Roman', serif;
      background-color: #ffffff;
      color: #000000;
    }

    header {
      background-color: #add8e6;
      padding: 20px;
      text-align: center;
    }

    header img {
      width: 120px;
      margin-bottom: 10px;
    }

    header h1 {
      margin: 0;
      font-size: 2.5em;
    }

    nav {
      background-color: #e0f0fa;
      padding: 10px;
      text-align: center;
    }

    nav a {
      color: #000000;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }

    section {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }

    ul {
      list-style: square;
      padding-left: 20px;
    }

    .btn-contato {
      background-color: #add8e6;
      color: #000;
      padding: 10px 20px;
      border: none;
      cursor: pointer;
      font-size: 1em;
      margin-top: 15px;
    }

    footer {
      background-color: #add8e6;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    .redes a {
      margin: 0 10px;
      text-decoration: none;
      color: #000000;
    }

    iframe {
      width: 100%;
      height: 400px;
      border: none;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <header>
    <h1>IC Estofados</h1>
    <p>Conforto, elegância e qualidade sob medida para você.</p>
  </header>

  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#servicos">Serviços</a>
    <a href="#mapa">Região Atendida</a>
    <a href="#contato">Contato</a>
  </nav>

  <section id="sobre">
    <h2>Sobre Nós</h2>
    <p>
      A <strong>IC Estofados</strong> atua no mercado de estofados com excelência,
      oferecendo sofás sob medida, reformas de estofados, poltronas, cabeceiras
      e muito mais. Com materiais de alta qualidade e um acabamento impecável,
      garantimos conforto e durabilidade para o seu lar ou empresa.
    </p>
  </section>

  <section id="servicos">
    <h2>Nossos Serviços</h2>
    <ul>
      <li>Estofados sob medida</li>
      <li>Reformas e restaurações</li>
      <li>Encapamento de cadeiras e poltronas</li>
      <li>Confecção de cabeceiras personalizadas</li>
      <li>Atendimento residencial e comercial</li>
    </ul>
  </section>5

<section id="mapa">
  <h2>E aonde atuamos?</h2>
  <p>
    Em toda região ABC e Diadema, proporcionando Conforto, elegância e qualidade sob medida para você.
  </p>
</section>

  <section id="contato">
    <h2>Fale Conosco</h2>
    <p>Entre em contato conosco para orçamentos ou dúvidas. Teremos prazer em atendê-lo!</p>
    <button class="btn-contato" onclick="mostrarContato()">Ver Contato</button>
    <div id="info-contato" style="display: none; margin-top: 10px;"></div>
  </section>

  <footer>
    <p>&copy;  IC Estofados. Todos os direitos reservados.</p>
    <div class="redes" id="redes-sociais">
      <a href="https://www.instagram.com/ichigienizacaodeestofados?igsh=eHFsYTBjemtpYzJ2" target="_blank">Instagram</a> |
      <a href="https://wa.me/5511981395725" target="_blank">WhatsApp</a> |
      <a href="tel:11941993912">Telefone: (11) 94199-3912</a>
    </div>
  </footer>

  <script>
    function mostrarContato() {
      const contatoDiv = document.getElementById("info-contato");
      contatoDiv.innerHTML = `
        <p><strong>Telefone 1 (WhatsApp):</strong> <a href="https://wa.me/5511941993912" target="_blank">(11) 94199-3912</a></p>
        <p><strong>Telefone 2 (WhatsApp):</strong> <a href="https://wa.me/5511981395725" target="_blank">(11) 98139-5725</a></p>
        <p><strong>Instagram:</strong> <a href="https://www.instagram.com/ichigienizacaodeestofados?igsh=eHFsYTBjemtpYzJ2" target="_blank">@ichigienizacaodeestofados</a></p>
      `;
      contatoDiv.style.display = "block";
    }
  </script>

</body>
</html>
