# Valeapp
Plataforma de vendas que conecte clientes e comerciantes de todo Brasil 

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>VALE APP</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #101010;
      color: white;
    }

    header {
      background: #000;
      padding: 25px 15px;
      text-align: center;
      border-bottom: 2px solid #d4af37;
    }

    header h1 {
      color: #d4af37;
      font-size: 32px;
      margin: 0;
      letter-spacing: 3px;
    }

    header p {
      color: #ddd;
    }

    .busca {
      padding: 25px 15px;
      text-align: center;
    }

    .busca input {
      width: 100%;
      max-width: 450px;
      padding: 15px;
      border-radius: 8px;
      border: 1px solid #d4af37;
      font-size: 16px;
    }

    h2 {
      color: #d4af37;
      text-align: center;
    }

    .categorias {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 15px;
      padding: 20px;
      max-width: 700px;
      margin: auto;
    }

    .categoria {
      background: #202020;
      border: 1px solid #d4af37;
      border-radius: 12px;
      padding: 25px 10px;
      text-align: center;
      font-size: 17px;
    }

    footer {
      text-align: center;
      padding: 25px;
      color: #d4af37;
      border-top: 1px solid #d4af37;
      margin-top: 30px;
    }
  </style>
</head>

<body>

  <header>
    <h1>VALE APP</h1>
    <p>Um só lugar para encontrar tudo!</p>
  </header>

  <section class="busca">
    <input type="text" placeholder="O que você está procurando?">
  </section>

  <h2>Explore nossas categorias</h2>

  <section class="categorias">
    <div class="categoria">Moda</div>
    <div class="categoria">Eletrônicos</div>
    <div class="categoria">Alimentação</div>
    <div class="categoria">Casa</div>
    <div class="categoria">Beleza</div>
    <div class="categoria">Livros</div>
  </section>

  <footer>
    VALE APP © 2026
    <p>Conectando clientes e comerciantes.</p>
  </footer>

</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VALE APP</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #101010;
  color: white;
}

header {
  background: #000;
  text-align: center;
  padding: 25px;
  border-bottom: 2px solid #d4af37;
}

header h1 {
  color: #d4af37;
  letter-spacing: 4px;
  font-size: 32px;
}

header p { color: #ddd; }

.busca {
  padding: 25px 15px;
  text-align: center;
}

input, select {
  width: 100%;
  padding: 13px;
  margin: 8px 0;
  border: 1px solid #d4af37;
  border-radius: 7px;
  font-size: 15px;
}

h2 {
  color: #d4af37;
  text-align: center;
}

.categorias {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  padding: 20px;
  max-width: 700px;
  margin: auto;
}

.categoria {
  background: #202020;
  border: 1px solid #d4af37;
  border-radius: 10px;
  padding: 25px 10px;
  text-align: center;
}

.cadastro {
  background: #1c1c1c;
  margin: 20px;
  padding: 20px;
  border: 1px solid #d4af37;
  border-radius: 12px;
}

button {
  width: 100%;
  padding: 14px;
  background: #d4af37;
  color: #000;
  border: none;
  border-radius: 7px;
  font-weight: bold;
  font-size: 16px;
  cursor: pointer;
}

footer {
  text-align: center;
  padding: 25px;
  color: #d4af37;
}
</style>
</head>

<body>

<header>
  <h1>VALE APP</h1>
  <p>Um só lugar para encontrar tudo!</p>
</header>

<section class="busca">
  <input type="search" placeholder="O que você está procurando?">
</section>

<h2>Explore nossas categorias</h2>

<section class="categorias">
  <div class="categoria">Moda</div>
  <div class="categoria">Eletrônicos</div>
  <div class="categoria">Alimentação</div>
  <div class="categoria">Casa</div>
  <div class="categoria">Beleza</div>
  <div class="categoria">Livros</div>
</section>

<h2>Seja um parceiro VALE APP</h2>

<section class="cadastro">
  <p>Cadastre sua loja e faça parte da nossa plataforma!</p>

  <form id="formulario">
    <input type="text" placeholder="Nome da loja" required>
    <input type="text" placeholder="Nome do responsável" required>
    <input type="text" placeholder="Cidade" required>

    <select required>
      <option value="">Escolha a categoria</option>
      <option>Moda</option>
      <option>Eletrônicos</option>
      <option>Alimentação</option>
      <option>Casa</option>
      <option>Beleza</option>
      <option>Livros</option>
      <option>Outros</option>
    </select>

    <input type="tel" placeholder="WhatsApp comercial" required>

    <button type="submit">Cadastrar minha loja</button>
  </form>

  <p id="mensagem"></p>
</section>

<footer>
  VALE APP © 2026
  <p>Conectando clientes e comerciantes.</p>
</footer>

<script>
document.getElementById("formulario").addEventListener("submit", function(event) {
  event.preventDefault();
  document.getElementById("mensagem").textContent =
    "Formulário demonstrativo! O cadastro ainda não é enviado nem salvo.";
});
</script>

</body>
</html>

