<!DOCTYPE html>
<html lang="tg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>INSHOOT SHAHR</title>
<style>
body{font-family:Arial,sans-serif;background:#f1f4f8;margin:0;color:#172033}
header{background:#173b67;color:white;padding:22px;text-align:center}
main{padding:16px;max-width:850px;margin:auto}
.card{background:white;padding:18px;margin:12px 0;border-radius:12px}
input,button{padding:12px;margin:5px 0;width:100%;box-sizing:border-box;border-radius:7px;border:1px solid #ccc}
button{background:#173b67;color:white;border:0;font-weight:bold}
.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:7px}
.unit{padding:12px 2px;background:#d9e8f8;text-align:center;border-radius:7px;font-size:13px}
small{color:#526078}
</style>
</head>
<body>
<header>
<h2>INSHOOT SHAHR</h2>
<p>Системаи идоракунии бино ва фурӯши хонаҳо</p>
</header>
<main>
<div class="card">
<h3>Маълумоти бино</h3>
<p>Бинои 1 · 36 ошёна · 180 хона</p>
<p>2 хонаи якҳуҷрагӣ, 2 хонаи дуҳуҷрагӣ ва 1 хонаи сеҳуҷрагӣ дар ҳар ошёна.</p>
</div>
<div class="card">
<h3>Ҷустуҷӯи хона</h3>
<input id="search" placeholder="Рақами хонаро нависед">
<button onclick="searchHome()">Ҷустуҷӯ</button>
<p id="result"></p>
</div>
<div class="card">
<h3>Рӯйхати хонаҳо</h3>
<div id="homes" class="grid"></div>
</div>
<div class="card">
<h3>Нархи ибтидоӣ барои 1 м²</h3>
<p>1 ҳуҷра — 8 000 сомонӣ</p>
<p>2 ҳуҷра — 7 500 сомонӣ</p>
<p>3 ҳуҷра — 7 000 сомонӣ</p>
<small>Ин намоиши ибтидоӣ аст; ба базаи онлайн ҳанӯз пайваст нашудааст.</small>
</div>
</main>
<script>
const homes=document.getElementById('homes');
for(let f=1;f<=36;f++){
 for(let n=1;n<=5;n++){
  let num=f*100+n;
  let el=document.createElement('div');
  el.className='unit';
  el.textContent=num;
  homes.appendChild(el);
 }
}
function searchHome(){
 let n=document.getElementById('search').value.trim();
 let exists=/^(?:[1-9]|[12][0-9]|3[0-6])0[1-5]$/.test(n);
 document.getElementById('result').textContent=exists?'Хонаи '+n+' дар рӯйхат ҳаст.':'Рақами хона нодуруст аст.';
}
</script>
</body>
</html>
