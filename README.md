<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Loja Online</title>

<style>

body {
  font-family: Arial;
  background: #111;
  color: white;
  text-align: center;
}

.produto {
  border: 1px solid white;
  margin: 20px;
  padding: 10px;
}

button {
  padding: 10px;
  background: lime;
  border: none;
  font-size: 16px;
}

#carrinho {
  margin-top: 30px;
  border-top: 2px solid white;
  padding-top: 20px;
}

</style>
</head>

<body>

<h1>MINHA LOJA</h1>

<div class="produto">
  <h2>Produto 1</h2>
  <p>R$ 50</p>
  <button onclick="add(50)">Comprar</button>
</div>

<div class="produto">
  <h2>Produto 2</h2>
  <p>R$ 30</p>
  <button onclick="add(30)">Comprar</button>
</div>

<div id="carrinho">
  <h2>Carrinho</h2>
  <p id="total">Total: 0</p>

  <button onclick="pagar()">Pagar</button>
</div>

<script>

let total = 0;

function add(valor){
  total += valor;
  document.getElementById("total").innerText =
    "Total: R$ " + total;
}

function pagar(){

  if(total == 0){
    alert("Carrinho vazio");
    return;
  }

  // LINK DE PAGAMENTO MERCADO PAGO
  // TROQUE PELO SEU

  let link =
  "https://mpago.la/SEU_LINK_AQUI";

  window.location.href = link;

}

</script>

</body>
</html>
