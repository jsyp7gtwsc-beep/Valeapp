
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VALE APP | Marketplace</title>
<style>
:root {
  --gold:#d4af37;
  --black:#090909;
  --panel:#191919;
  --white:#fff;
}
* {box-sizing:border-box}
body {
  margin:0;
  background:var(--black);
  color:var(--white);
  font-family:Arial,sans-serif;
}
header {
  background:#000;
  padding:20px;
  border-bottom:2px solid var(--gold);
  text-align:center;
}
.logo {
  color:var(--gold);
  font-size:32px;
  font-weight:bold;
  letter-spacing:4px;
}
header p {color:#ccc;margin:8px 0}
nav {
  display:flex;
  gap:8px;
  justify-content:center;
  flex-wrap:wrap;
  padding:12px;
  background:#151515;
}
button {
cursor:pointer;
border:1px solid #d4af37;
border-radius:10px;
padding:13px 20px;
font-weight:bold;
transition:0.3s ease;
box-shadow:0 3px 10px rgba(212,175,55,0.15);
nav button {
  background:#292929;
  color:white;
}
nav button:hover,.active {
  background:var(--gold)!important;
  color:black!important;
}
main {
  max-width:1050px;
  margin:auto;
  padding:20px;
}
section {margin-bottom:30px}
h2,h3 {color:var(--gold)}
.hero {
  background:linear-gradient(130deg,#24200f,#111);
  border:1px solid var(--gold);
  border-radius:14px;
  padding:35px 20px;
  text-align:center;
}
.hero h1 {font-size:30px}
input,select,textarea {
  width:100%;
  padding:13px;
  margin:7px 0 13px;
  border:1px solid #555;
  border-radius:7px;
  background:#242424;
  color:white;
}
.primary {
  background:var(--gold);
  color:#000;
  width:100%;
}
.secondary {
  background:#333;
  color:white;
}
.search {margin-top:20px}
.grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(145px,1fr));
  gap:13px;
}
.card {
  background:var(--panel);
  border:1px solid #444;
  border-radius:10px;
  padding:16px;
}
.category {
  text-align:center;
color:var(--gold);
cursor:pointer;
font-weight:bold;
padding:18px 12px;
border:1px solid rgba(212,175,55,0.35);
border-radius:12px;
background:linear-gradient(145deg,#191919,#101010);
transition:0.3s ease;
  
.category:hover {border-color:var(--gold)}
.product {
  display:flex;
  flex-direction:column;
  gap:8px;
}
.product .photo {
  height:110px;
  display:grid;
  place-items:center;
  background:#292929;
  border-radius:8px;
  font-size:42px;
}
.price {
  color:var(--gold);
  font-size:19px;
  font-weight:bold;
}
.form-box {
  background:var(--panel);
  border:1px solid var(--gold);
  padding:20px;
  border-radius:12px;
  max-width:600px;
  margin:20px auto;
}
.hidden {display:none!important}
.muted {color:#aaa;font-size:13px}
.item {
  padding:12px 0;
  border-bottom:1px solid #444;
}
footer {
  text-align:center;
  padding:25px;
  border-top:1px solid var(--gold);
  color:var(--gold);
}
</style>
</head>

<body>

<header>
  <div class="logo">VALE APP</div>
  <p>Um só lugar para encontrar tudo!</p>
</header>

<nav>
  <button onclick="showPage('home')">Início</button>
  <button onclick="showPage('stores')">Lojas</button>
  <button onclick="showPage('merchant')">Seja parceiro</button>
  <button onclick="showPage('cart')">Carrinho (<span id="cartCount">0</span>)</button>
  <button onclick="showPage('admin')">Administração</button>
</nav>

<main>

<!-- INÍCIO -->
<section id="home">
  <div class="hero">
    <h1>Bem-vindo à VALE APP</h1>
    <p>Descubra lojas, produtos e oportunidades perto de você.</p>
    <button class="primary" onclick="showPage('stores')">
      Explorar lojas
    </button>
  </div>

  <div class="search">
    <input id="searchInput" type="search"
    placeholder="Buscar produtos ou lojas..."
    oninput="renderProducts()">
  </div>

  <h2>Categorias</h2>
  <div class="grid" id="categories"></div>

  <h2>Produtos disponíveis</h2>
  <div class="grid" id="products"></div>
</section>

<!-- LOJAS -->
<section id="stores" class="hidden">
  <h2>Nossas lojas</h2>
  <div class="grid" id="storeList"></div>
</section>

<!-- CADASTRO DE COMERCIANTE -->
<section id="merchant" class="hidden">
  <h2>Seja um parceiro VALE APP</h2>
  <div class="form-box">
    <p>Cadastre sua loja na nossa plataforma.</p>
    <form id="merchantForm">
      <label>Nome da loja</label>
      <input name="store" required>
      <label>Nome do responsável</label>
      <input name="owner" required>
      <label>Cidade</label>
      <input name="city" required>
      <label>WhatsApp comercial</label>
      <input name="phone" type="tel" required>
      <label>Categoria</label>
      <select name="category" required>
        <option value="">Escolha uma categoria</option>
        <option>Moda</option>
        <option>Eletrônicos</option>
        <option>Alimentação</option>
        <option>Casa</option>
        <option>Beleza</option>
        <option>Livros</option>
        <option>Outros</option>
      </select>
      <button class="primary" type="submit">Cadastrar loja</button>
    </form>
    <p class="muted">Demonstração: os dados ficam salvos apenas neste navegador.</p>
    <p id="merchantMessage"></p>
  </div>
</section>

<!-- CARRINHO -->
<section id="cart" class="hidden">
  <h2>Meu carrinho</h2>
  <div class="card" id="cartItems"></div>
  <h3 id="total"></h3>
  <button class="primary" onclick="checkout()">Finalizar pedido</button>
  <p class="muted">Finalização demonstrativa, sem pagamento real.</p>
</section>

<!-- ADMINISTRAÇÃO -->
<section id="admin" class="hidden">
  <h2>Painel administrativo</h2>
  <div class="card">
    <h3>Resumo</h3>
    <p>Lojas cadastradas: <strong id="storeTotal">0</strong></p>
    <p>Produtos cadastrados: <strong id="productTotal">0</strong></p>
    <p>Itens no carrinho: <strong id="cartTotal">0</strong></p>
  </div>

  <h3>Comerciantes cadastrados</h3>
  <div id="adminStores"></div>

  <h3>Adicionar produto de demonstração</h3>
  <div class="form-box">
    <form id="productForm">
      <label>Nome do produto</label>
      <input name="name" required>
      <label>Preço em reais</label>
      <input name="price" type="number" min="0.01"
      step="0.01" required>
      <label>Categoria</label>
      <select name="category" required>
        <option>Moda</option>
        <option>Eletrônicos</option>
        <option>Alimentação</option>
        <option>Casa</option>
        <option>Beleza</option>
        <option>Livros</option>
        <option>Outros</option>
      </select>
      <button class="primary" type="submit">Adicionar produto</button>
    </form>
  </div>

  <p class="muted">
    Este painel é apenas uma demonstração local.
    Não possui autenticação nem controle seguro de acesso.
  </p>
</section>

</main>

<footer>
  <strong>VALE APP © 2026</strong>
  <p>Conectando clientes e comerciantes.</p>
</footer>

<script>
const categories = [
  "Moda","Eletrônicos","Alimentação",
  "Casa","Beleza","Livros","Outros"
];

function load(key, fallback) {
  try {
    return JSON.parse(localStorage.getItem(key)) ?? fallback;
  } catch {
    return fallback;
  }
}

let stores = load("vale_stores", []);
let products = load("vale_products", [
  {id:1,name:"Produto de exemplo",price:29.90,
  category:"Moda",store:"Loja demonstrativa"}
]);
let cart = load("vale_cart", []);

function save() {
  localStorage.setItem("vale_stores",JSON.stringify(stores));
  localStorage.setItem("vale_products",JSON.stringify(products));
  localStorage.setItem("vale_cart",JSON.stringify(cart));
}

function showPage(page) {
  document.querySelectorAll("main section").forEach(s =>
    s.classList.add("hidden")
  );
  document.getElementById(page).classList.remove("hidden");
  renderAll();
  window.scrollTo(0,0);
}

function renderCategories() {
  document.getElementById("categories").innerHTML =
    categories.map(c => `
      <div class="card category"
      onclick="filterCategory('${c}')">${c}</div>
    `).join("");
}

let selectedCategory = "";

function filterCategory(category) {
  selectedCategory = category;
  showPage("home");
  renderProducts();
}

function renderProducts() {
  const term = document.getElementById("searchInput").value
    .toLowerCase();

  const filtered = products.filter(p =>
    (p.name.toLowerCase().includes(term) ||
    (p.store || "").toLowerCase().includes(term)) &&
    (!selectedCategory || p.category === selectedCategory)
  );

  document.getElementById("products").innerHTML =
    filtered.length ? filtered.map(p => `
      <div class="card product">
        <div class="photo">🛍️</div>
        <strong>${escapeHTML(p.name)}</strong>
        <span class="muted">${escapeHTML(p.category)}</span>
        <span class="price">${money(p.price)}</span>
        <button class="primary" onclick="addCart(${p.id})">
          Adicionar ao carrinho
        </button>
      </div>
    `).join("") : "<p>Nenhum produto encontrado.</p>";
}

function renderStores() {
  document.getElementById("storeList").innerHTML =
    stores.length ? stores.map((s,i) => `
      <div class="card">
        <h3>${escapeHTML(s.store)}</h3>
        <p>${escapeHTML(s.category)}</p>
        <p class="muted">${escapeHTML(s.city)}</p>
      </div>
    `).join("") : "<p>Ainda não existem lojas cadastradas.</p>";
}

document.getElementById("merchantForm")
.addEventListener("submit",function(e) {
  e.preventDefault();
  const data = Object.fromEntries(new FormData(this));
  stores.push(data);
  save();
  this.reset();
  document.getElementById("merchantMessage").textContent =
    "Cadastro demonstrativo registrado neste navegador!";
  renderAll();
});

document.getElementById("productForm")
.addEventListener("submit",function(e) {
  e.preventDefault();
  const data = Object.fromEntries(new FormData(this));
  products.push({
    id:Date.now(),
    name:data.name,
    price:Number(data.price),
    category:data.category,
    store:"Loja demonstrativa"
  });
  save();
  this.reset();
  renderAll();
  alert("Produto adicionado!");
});

function addCart(id) {
  const p = products.find(x => x.id === id);
  if (!p) return;
  cart.push(p);
  save();
  renderAll();
  alert("Produto adicionado ao carrinho!");
}

function renderCart() {
  const box = document.getElementById("cartItems");
  box.innerHTML = cart.length ? cart.map((p,i) => `
    <div class="item">
      ${escapeHTML(p.name)} — ${money(p.price)}
      <button class="secondary" onclick="removeCart(${i})">
        Remover
      </button>
    </div>
  `).join("") : "<p>Seu carrinho está vazio.</p>";

  const total = cart.reduce((sum,p) => sum + p.price,0);
  document.getElementById("total").textContent =
    "Total: " + money(total);
  document.getElementById("cartCount").textContent = cart.length;
}

function removeCart(index) {
  cart.splice(index,1);
  save();
  renderAll();
}

function checkout() {
  if (!cart.length) {
    alert("Seu carrinho está vazio.");
    return;
  }
  alert("Pedido demonstrativo! Nenhum pagamento foi realizado.");
}

function renderAdmin() {
  document.getElementById("storeTotal").textContent = stores.length;
  document.getElementById("productTotal").textContent = products.length;
  document.getElementById("cartTotal").textContent = cart.length;

  document.getElementById("adminStores").innerHTML =
    stores.length ? stores.map(s => `
      <div class="card item">
        <strong>${escapeHTML(s.store)}</strong>
        <p>${escapeHTML(s.owner)} — ${escapeHTML(s.city)}</p>
        <p>${escapeHTML(s.phone)}</p>
      </div>
    `).join("") : "<p>Nenhum comerciante cadastrado.</p>";
}

function money(value) {
  return Number(value).toLocaleString("pt-BR",{
    style:"currency",currency:"BRL"
  });
}

function escapeHTML(value) {
  return String(value).replace(/[&<>"']/g, c => ({
    "&":"&amp;","<":"&lt;",">":"&gt;",
    '"':"&quot;","'":"&#39;"
  })[c]);
}

function renderAll() {
  renderCategories();
  renderProducts();
  renderStores();
  renderCart();
  renderAdmin();
}

renderAll();
</script>
</body>
</html>
