
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="NexVagas: encontre oportunidades de emprego, estágio, jovem aprendiz e vagas PCD.">
<title>NexVagas | Seu futuro começa aqui</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;color:#34303a;background:#fff8fb}
header{background:#fff;padding:18px 6%;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 12px #00000010}
.logo{display:flex;align-items:center;gap:10px;font-size:25px;font-weight:800;color:#d94d89}
.logo-icon{background:#d94d89;color:white;border-radius:12px;padding:9px 12px;font-size:25px}
.logo span{color:#555}
nav a{color:#555;text-decoration:none;margin-left:18px;font-size:14px;font-weight:bold}
.hero{background:linear-gradient(135deg,#f5b3d0,#d94d89);padding:70px 20px;text-align:center;color:white}
.hero h1{font-size:36px;margin-bottom:14px}
.hero p{font-size:17px;margin-bottom:28px}
.search{max-width:680px;margin:auto;display:flex;background:white;padding:7px;border-radius:12px;gap:8px}
.search input{flex:1;min-width:0;border:0;padding:14px;font-size:15px;outline:none}
.search button{background:#c83c7b;color:white;border:0;border-radius:8px;padding:14px 22px;font-weight:bold;cursor:pointer}
main{max-width:1050px;margin:45px auto;padding:0 20px}
.intro{text-align:center;margin-bottom:40px}
h2{color:#51434c;margin-bottom:12px}
.intro p,.description{color:#777;line-height:1.6}
.categories{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:14px;margin:25px 0 45px}
.category{background:white;border:1px solid #f0d3e1;border-radius:13px;padding:24px 10px;text-align:center;color:#bd3f79;font-weight:bold}
.category a{color:inherit;text-decoration:none;display:block}
.category .emoji{font-size:27px;display:block;margin-bottom:10px}
.jobs{background:white;border:1px solid #f0dce5;border-radius:15px;padding:28px;text-align:center}
.jobs p{color:#777;line-height:1.7}
.pcd{background:#fff0f6;border-radius:15px;padding:28px;margin-top:35px}
.pcd h2{color:#bd3f79}
.pcd p{line-height:1.7;color:#665661}
.cta{display:inline-block;margin-top:18px;background:#d94d89;color:white;padding:13px 22px;border-radius:9px;text-decoration:none;font-weight:bold}
footer{text-align:center;background:#fff;padding:30px 15px;color:#777;margin-top:55px;font-size:13px;line-height:1.8}
.footer-logo{font-size:22px;font-weight:bold;color:#d94d89}
@media(max-width:600px){
header{flex-direction:column;gap:16px}
nav{display:flex;gap:13px;flex-wrap:wrap;justify-content:center}
nav a{margin:0;font-size:13px}
.hero h1{font-size:28px}
.search{flex-direction:column}
.search button{width:100%}
}
</style>
</head>

<body>

<header>
<div class="logo">
<div class="logo-icon">➜➜</div>
<div>Nex<span>Vagas</span></div>
</div>
<nav>
<a href="#inicio">Início</a>
<a href="#categorias">Áreas</a>
<a href="#pcd">Vagas PCD</a>
</nav>
</header>

<section class="hero" id="inicio">
<h1>Seu próximo emprego começa aqui!</h1>
<p>Mais oportunidades para conectar você ao seu futuro.</p>
<div class="search">
<input id="busca" type="text" placeholder="Digite o cargo ou área desejada">
<button onclick="pesquisar()">Buscar oportunidades</button>
</div>
</section>

<main>

<section class="intro">
<h2>Encontre novas oportunidades</h2>
<p>Seu espaço para descobrir empregos, estágios e caminhos para crescer profissionalmente.</p>
</section>

<section id="categorias">
<h2>Explore por área profissional</h2>
<div class="categories">
<div class="category"><a href="#resultados"><span class="emoji">💼</span>Administrativo</a></div>
<div class="category"><a href="#resultados"><span class="emoji">👥</span>Recursos Humanos</a></div>
<div class="category"><a href="#resultados"><span class="emoji">📦</span>Logística</a></div>
<div class="category"><a href="#resultados"><span class="emoji">💻</span>Tecnologia</a></div>
<div class="category"><a href="#resultados"><span class="emoji">🎓</span>Estágios</a></div>
<div class="category"><a href="#resultados"><span class="emoji">📊</span>Financeiro</a></div>
<div class="category"><a href="#resultados"><span class="emoji">🛍️</span>Comercial</a></div>
<div class="category"><a href="#resultados"><span class="emoji">🏥</span>Saúde</a></div>
</div>
</section>

<section id="resultados" class="jobs">
<h2>Oportunidades de emprego</h2>
<p id="mensagem">Estamos preparando nossa seleção de oportunidades. Em breve, você encontrará vagas reais com links para candidatura diretamente nos sites oficiais das empresas.</p>
</section>

<section class="pcd" id="pcd">
<h2>💗 Oportunidades para PCD</h2>
<p>Acreditamos na inclusão e na igualdade de oportunidades. Nosso portal também terá uma área dedicada a vagas para pessoas com deficiência.</p>
<a class="cta" href="#resultados">Conhecer oportunidades</a>
</section>

<section class="pcd" id="empresas">
<h2>É uma empresa?</h2>
<p>Quer divulgar oportunidades e encontrar novos talentos? Em breve teremos um espaço para empresas anunciarem suas vagas.</p>
</section>

</main>

<footer>
<div class="footer-logo">➜➜ NexVagas</div>
Conectando talentos a oportunidades.<br>
Empregos • Estágios • Jovem Aprendiz • PCD<br><br>
© 2026 NexVagas. Todos os direitos reservados.
</footer>

<script>
function pesquisar(){
const termo=document.getElementById('busca').value.trim();
const mensagem=document.getElementById('mensagem');
if(!termo){
mensagem.textContent='Digite um cargo ou uma área profissional para pesquisar.';
}else{
mensagem.textContent='Você pesquisou por: '+termo+'. Estamos preparando as oportunidades correspondentes.';
}
document.getElementById('resultados').scrollIntoView({behavior:'smooth'});
}
</script>

</body>
</html>

