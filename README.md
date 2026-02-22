<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Painel de Análise - 2 Gols Exatos</title>
<style>
body {
    font-family: Arial;
    background: #111;
    color: white;
    text-align: center;
}
input {
    padding: 10px;
    margin: 5px;
    width: 80px;
}
button {
    padding: 10px 20px;
    background: #00ff88;
    border: none;
    cursor: pointer;
}
.zona-verde { color: #00ff88; font-size: 22px; }
.zona-amarela { color: yellow; font-size: 22px; }
.zona-vermelha { color: red; font-size: 22px; }
table {
    margin: auto;
    margin-top: 20px;
}
</style>
</head>
<body>

<h1>Painel Profissional - Ciclo 2 Gols</h1>

<input type="number" id="gols" placeholder="Total Gols">
<button onclick="adicionar()">Adicionar</button>

<h2>Indicadores</h2>
<p>Últimos 20 Jogos: <span id="freq20">0</span></p>
<p>Últimos 40 Jogos: <span id="freq40">0</span></p>
<p>Status: <span id="status"></span></p>

<table border="1" cellpadding="5">
<tr><th>Jogo</th><th>Total Gols</th></tr>
<tbody id="tabela"></tbody>
</table>

<script>
let resultados = [];

function adicionar() {
    let gols = parseInt(document.getElementById("gols").value);
    if (isNaN(gols)) return;
    resultados.push(gols);
    atualizar();
}

function atualizar() {
    let tabela = document.getElementById("tabela");
    tabela.innerHTML = "";
    resultados.forEach((g, i) => {
        tabela.innerHTML += `<tr><td>${i+1}</td><td>${g}</td></tr>`;
    });

    let ultimos20 = resultados.slice(-20);
    let ultimos40 = resultados.slice(-40);

    let freq20 = ultimos20.filter(g => g === 2).length;
    let freq40 = ultimos40.filter(g => g === 2).length;

    document.getElementById("freq20").innerText = freq20;
    document.getElementById("freq40").innerText = freq40;

    let status = document.getElementById("status");

    if (freq20 < 4) {
        status.innerHTML = "🟢 ZONA VERDE";
        status.className = "zona-verde";
    } else if (freq20 <= 6) {
        status.innerHTML = "🟡 NEUTRO";
        status.className = "zona-amarela";
    } else {
        status.innerHTML = "🔴 SATURADO";
        status.className = "zona-vermelha";
    }
}
</script>

</body>
</html>
