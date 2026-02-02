[index.html](https://github.com/user-attachments/files/25018764/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Meu Financeiro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0f172a">
  <link rel="manifest" href="manifest.json">

  <style>
    body {
      <style>
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto;
    background: linear-gradient(180deg, #0f172a, #020617);
    margin: 0;
    padding: 20px;
    color: #e5e7eb;
  }

  h1 {
    text-align: center;
    margin-bottom: 20px;
    font-size: 22px;
    color: #f8fafc;
  }

  .card {
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(10px);
    border-radius: 20px;
    padding: 18px;
    margin-bottom: 14px;
    box-shadow: 0 10px 25px rgba(0,0,0,.35);
  }

  .card div:first-child {
    font-size: 14px;
    opacity: 0.8;
    margin-bottom: 6px;
  }

  .valor {
    font-size: 28px;
    font-weight: 700;
  }

  .positivo {
    color: #22c55e;
  }

  .negativo {
    color: #ef4444;
  }
</style>

  </style>
</head>

<body>

<h1>Resumo Financeiro</h1>

<div class="card">
  <div>💰 Renda Total</div>
  <div id="renda" class="valor">R$ 0,00</div>
</div>

<div class="card">
  <div>💳 Total Cartões</div>
  <div id="cartoes" class="valor negativo">R$ 0,00</div>
</div>

<div class="card">
  <div>📅 Contas Futuras</div>
  <div id="contas" class="valor negativo">R$ 0,00</div>
</div>

<div class="card">
  <div>📊 Saldo Final</div>
  <div id="saldo" class="valor">R$ 0,00</div>
</div>

<script>
const links = {
  renda: "https://docs.google.com/spreadsheets/d/e/2PACX-1vSFI3cMKkbeiDBIb-vD1xC-ZbBMWVZW0J-C0vqRpp4hZeF3LelXD7RNwTBfFYDkQj9NpRKBhMkP-51y/pub?output=csv&gid=0",
  cartoes: "https://docs.google.com/spreadsheets/d/e/2PACX-1vSFI3cMKkbeiDBIb-vD1xC-ZbBMWVZW0J-C0vqRpp4hZeF3LelXD7RNwTBfFYDkQj9NpRKBhMkP-51y/pub?output=csv&gid=814381393",
  contas: "https://docs.google.com/spreadsheets/d/e/2PACX-1vSFI3cMKkbeiDBIb-vD1xC-ZbBMWVZW0J-C0vqRpp4hZeF3LelXD7RNwTBfFYDkQj9NpRKBhMkP-51y/pub?output=csv&gid=863588279"
};

function somaCSV(url, colunaValor) {
  return fetch(url)
    .then(res => res.text())
    .then(text => {
      const linhas = text.split("\n").slice(1);
      let total = 0;
      linhas.forEach(l => {
        const cols = l.split(",");
        const valor = parseFloat(cols[colunaValor]?.replace(",", "."));
        if (!isNaN(valor)) total += valor;
      });
      return total;
    });
}

Promise.all([
  somaCSV(links.renda, 2),
  somaCSV(links.cartoes, 2),
  somaCSV(links.contas, 2)
]).then(([renda, cartoes, contas]) => {
  const saldo = renda - cartoes - contas;

  document.getElementById("renda").innerText = renda.toLocaleString("pt-BR", { style:"currency", currency:"BRL" });
  document.getElementById("cartoes").innerText = cartoes.toLocaleString("pt-BR", { style:"currency", currency:"BRL" });
  document.getElementById("contas").innerText = contas.toLocaleString("pt-BR", { style:"currency", currency:"BRL" });

  const saldoEl = document.getElementById("saldo");
  saldoEl.innerText = saldo.toLocaleString("pt-BR", { style:"currency", currency:"BRL" });
  saldoEl.className = saldo >= 0 ? "valor positivo" : "valor negativo";
});
</script>

</body>
</html>

