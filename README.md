<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Loja Gamer</title>
<style>
body{
font-family: Arial;
background:#111;
color:white;
text-align:center;
}

header{
background:#ff0000;
padding:20px;
font-size:30px;
}

.produtos{
display:flex;
flex-wrap:wrap;
justify-content:center;
}

.card{
background:#222;
margin:15px;
padding:20px;
border-radius:10px;
width:250px;
}

button{
background:#00ff88;
border:none;
padding:10px;
cursor:pointer;
border-radius:5px;
}

button:hover{
background:#00cc66;
}
</style>
</head>

<body>

<header>
🔥 Loja Gamer 🔥
</header>

<h2>Contas e Serviços</h2>

<div class="produtos">

<div class="card">
<h3>Conta Roblox</h3>
<p>Conta com itens raros</p>
<p>Preço: R$20</p>
<button onclick="comprar()">Comprar</button>
</div>

<div class="card">
<h3>Conta Free Fire</h3>
<p>Conta com skins raras</p>
<p>Preço: R$30</p>
<button onclick="comprar()">Comprar</button>
</div>

<div class="card">
<h3>Up Blox Fruits</h3>
<p>Upamos sua conta rápido</p>
<p>Preço: R$15</p>
<button onclick="comprar()">Comprar</button>
</div>

</div>

<script>
function comprar(){
alert("Chame no WhatsApp para comprar!");
}
</script>

</body>
</html>
