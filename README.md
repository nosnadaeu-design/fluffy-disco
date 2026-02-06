<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>SensiAI Pro FF</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Arial, sans-serif;
  background: radial-gradient(circle at top, #1a0000, #000);
  color: #fff;
  text-align: center;
}

header {
  padding: 25px;
  background: linear-gradient(90deg, #ff0000, #7a0000);
}

.logo {
  font-size: 28px;
  font-weight: 900;
  letter-spacing: 1px;
}

.logo span {
  color: #000;
  background: #fff;
  padding: 2px 6px;
  border-radius: 6px;
}

section {
  max-width: 520px;
  margin: auto;
  padding: 25px;
}

h2 {
  color: #ff4d4d;
}

select, button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  border-radius: 10px;
  border: none;
  font-size: 16px;
}

select {
  background: #111;
  color: #fff;
}

button {
  background: #ff0000;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #cc0000;
}

.box {
  background: #0e0e0e;
  margin-top: 20px;
  padding: 15px;
  border-radius: 12px;
  line-height: 1.8;
}

small {
  color: #aaa;
}

footer {
  margin: 30px 0;
  font-size: 12px;
  color: #777;
}
</style>
</head>

<body>

<header>
  <div class="logo">Sensi<span>AI</span> PRO</div>
  <small>IA de Sensibilidade • Free Fire</small>
</header>

<section>
  <h2>🧠 IA de Sensibilidade</h2>

  <select id="celular">
    <option value="fraco">📱 Celular fraco</option>
    <option value="medio">📱 Celular médio</option>
    <option value="forte">📱 Celular forte</option>
  </select>

  <select id="estilo">
    <option value="rush">🔥 Rush</option>
    <option value="equilibrado">⚖️ Equilibrado</option>
    <option value="capa">🎯 Foco em capa</option>
  </select>

  <select id="erro">
    <option value="subir">⬆️ Tiro sobe demais</option>
    <option value="descer">⬇️ Tiro desce demais</option>
    <option value="ok">✅ Mira ok</option>
  </select>

  <select id="arma">
    <option value="mp40">🔫 MP40 / Rush</option>
    <option value="desert">🔫 Desert Eagle</option>
    <option value="smg">🔫 SMGs</option>
    <option value="sniper">🎯 Sniper / AWM</option>
  </select>

  <button onclick="gerarSensi()">GERAR SENSI COM IA</button>

  <div class="box" id="resultado"></div>

  <div class="box">
    <h3>📊 Feedback (IA aprende)</h3>
    <button onclick="feedback(true)">✅ Acertei mais capas</button>
    <button onclick="feedback(false)">❌ Não melhorou</button>
  </div>
</section>

<footer>
⚠️ Apenas recomendações. Não usa xit/hack.<br>
© 2026 SensiAI Pro FF
</footer>

<script>
let ajusteIA = 0;

function gerarSensi() {
  let geral = 180 + ajusteIA;
  let red = 160 + ajusteIA;
  let m2 = 140;
  let m4 = 120;
  let awm = 95;

  const celular = celularEl().value;
  const estilo = estiloEl().value;
  const erro = erroEl().value;
  const arma = armaEl().value;

  if (celular === "fraco") { geral -= 10; red -= 10; }
  if (celular === "forte") { geral += 10; red += 10; }

  if (estilo === "rush") { geral += 10; red += 5; }
  if (estilo === "capa") { m2 += 5; m4 += 5; }

  if (erro === "subir") red -= 10;
  if (erro === "descer") red += 10;

  // sensi por arma
  if (arma === "mp40") geral += 10;
  if (arma === "desert") red += 5;
  if (arma === "sniper") awm -= 5;

  resultado.innerHTML = `
  🔥 <b>SENSI GERADA PELA IA:</b><br>
  Geral: <b>${geral}</b><br>
  Red Dot: <b>${red}</b><br>
  Mira 2x: <b>${m2}</b><br>
  Mira 4x: <b>${m4}</b><br>
  AWM: <b>${awm}</b><br><br>
  🧠 <i>Ajuste inteligente ativo</i>
  `;
}

function feedback(bom) {
  if (bom) {
    ajusteIA += 2;
    alert("IA ajustou a sensi pra cima 📈");
  } else {
    ajusteIA -= 2;
    alert("IA reduziu a sensi 📉");
  }
}

const celularEl = () => document.getElementById("celular");
const estiloEl = () => document.getElementById("estilo");
const erroEl = () => document.getElementById("erro");
const armaEl = () => document.getElementById("arma");
</script>

</body>
</html>
