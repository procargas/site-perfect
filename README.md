<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Planejador de Compras Inteligente</title>

<style>
    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        font-family: Arial, sans-serif;
    }

    body {
        background: #0f172a;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        padding: 15px;
    }

    .container {
        background: #1e293b;
        padding: 20px;
        border-radius: 15px;
        width: 100%;
        max-width: 400px;
        box-shadow: 0 0 20px rgba(0,0,0,0.5);
    }

    h1 {
        text-align: center;
        color: #38bdf8;
        margin-bottom: 20px;
        font-size: 22px;
    }

    label {
        font-size: 14px;
        display: block;
        margin-top: 10px;
    }

    input {
        width: 100%;
        padding: 12px;
        margin-top: 5px;
        border-radius: 8px;
        border: none;
        font-size: 16px;
    }

    button {
        width: 100%;
        padding: 14px;
        margin-top: 15px;
        border-radius: 10px;
        border: none;
        background: #38bdf8;
        color: black;
        font-weight: bold;
        font-size: 16px;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        background: #0ea5e9;
    }

    h2 {
        margin-top: 20px;
        font-size: 18px;
        text-align: center;
    }

    ul {
        margin-top: 15px;
        list-style: none;
    }

    li {
        background: #334155;
        margin-bottom: 8px;
        padding: 10px;
        border-radius: 8px;
        font-size: 14px;
    }

    /* Ajustes para telas maiores */
    @media (min-width: 768px) {
        h1 {
            font-size: 26px;
        }

        li {
            font-size: 16px;
        }
    }
</style>
</head>

<body>

<div class="container">
    <h1>🛒 Planejador de Compras</h1>

    <label>Orçamento (R$):</label>
    <input type="number" id="orcamento" placeholder="Ex: 300">

    <label>Quantidade de pessoas:</label>
    <input type="number" id="pessoas" placeholder="Ex: 1">

    <button onclick="gerarLista()">Gerar Lista</button>

    <h2 id="total"></h2>
    <ul id="lista"></ul>
</div>

<script>
function gerarLista() {
    let orcamento = parseFloat(document.getElementById("orcamento").value);
    let pessoas = parseInt(document.getElementById("pessoas").value);

    if (!orcamento || !pessoas) {
        alert("Preencha todos os campos!");
        return;
    }

    let produtos = [
        { nome: "Arroz (5kg)", preco: 25 },
        { nome: "Feijão (1kg)", preco: 8 },
        { nome: "Macarrão", preco: 5 },
        { nome: "Ovos (30)", preco: 18 },
        { nome: "Frango (1kg)", preco: 15 },
        { nome: "Carne moída (1kg)", preco: 25 },
        { nome: "Leite (1L)", preco: 5 },
        { nome: "Pão", preco: 10 },
        { nome: "Óleo", preco: 7 },
        { nome: "Açúcar", preco: 4 },
        { nome: "Café", preco: 12 },
        { nome: "Legumes variados", preco: 20 },
        { nome: "Frutas", preco: 20 }
    ];

    let lista = document.getElementById("lista");
    let totalTexto = document.getElementById("total");

    lista.innerHTML = "";
    let total = 0;

    for (let i = 0; i < produtos.length; i++) {
        let produto = produtos[i];

        if (total + produto.preco <= orcamento) {
            total += produto.preco;

            let li = document.createElement("li");
            li.textContent = produto.nome + " - R$" + produto.preco;
            lista.appendChild(li);
        }
    }

    totalTexto.innerText = "Total: R$ " + total.toFixed(2);
}
</script>

</body>
</html>
