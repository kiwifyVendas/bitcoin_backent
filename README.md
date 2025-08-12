<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Encurtador - Aura Scripts</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap');

  body {
    margin: 0; background: linear-gradient(135deg, #7f00ff, #e100ff);
    font-family: 'Poppins', sans-serif;
    color: #fff;
    display: flex; flex-direction: column; min-height: 100vh;
    align-items: center;
    padding: 40px 20px;
  }
  header {
    font-size: 2rem;
    font-weight: 700;
    margin-bottom: 30px;
    text-shadow: 0 0 10px #ff00ff;
  }
  input[type=text] {
    width: 100%;
    max-width: 480px;
    padding: 15px 18px;
    font-size: 1.1rem;
    border-radius: 25px;
    border: none;
    outline: none;
    margin-bottom: 15px;
  }
  button {
    padding: 14px 30px;
    font-size: 1.1rem;
    font-weight: 700;
    border: none;
    border-radius: 25px;
    background: #ff00ff;
    color: white;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  button:hover {
    background: #e100ff;
  }
  .resultado {
    margin-top: 30px;
    background: rgba(255, 255, 255, 0.15);
    padding: 20px;
    border-radius: 20px;
    max-width: 480px;
    word-break: break-word;
    font-weight: 700;
  }
  a.resultado-link {
    color: #ffbbff;
    text-decoration: underline;
  }
</style>
</head>
<body>
<header>Encurtador de Links Aura Scripts</header>
<input type="text" id="linkOriginal" placeholder="Cole o link aqui..." />
<button onclick="gerarEncurtador()">Encurtar</button>

<div class="resultado" id="resultado" style="display:none;"></div>

<script>
  // Simples gerador de id aleatório para o link curto
  function gerarId(tamanho = 6) {
    const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
    let resultado = '';
    for(let i=0; i<tamanho; i++) {
      resultado += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return resultado;
  }

  // Banco local no navegador para armazenar links
  const bancoLinks = JSON.parse(localStorage.getItem('linksCurtos') || '{}');

  function salvarBanco() {
    localStorage.setItem('linksCurtos', JSON.stringify(bancoLinks));
  }

  function gerarEncurtador() {
    const linkOriginal = document.getElementById('linkOriginal').value.trim();
    if(!linkOriginal) {
      alert('Por favor, cole um link válido.');
      return;
    }

    const id = gerarId();
    bancoLinks[id] = linkOriginal;
    salvarBanco();

    const urlCurta = window.location.origin + window.location.pathname.replace('encurtador.html', '') + 'r/' + id;
    mostrarResultado(urlCurta);
  }

  function mostrarResultado(url) {
    const res = document.getElementById('resultado');
    res.style.display = 'block';
    res.innerHTML = `Link curto gerado: <a href="${url}" target="_blank" class="resultado-link">${url}</a>`;
  }

  // Redirecionar se abrir url r/ID
  (function() {
    const path = window.location.pathname;
    const match = path.match(/\/r\/([a-zA-Z0-9]{6})$/);
    if(match) {
      const id = match[1];
      const destino = bancoLinks[id];
      if(destino) {
        window.location.href = destino;
      } else {
        alert('Link curto não encontrado!');
      }
    }
  })();
</script>
</body>
</html>
