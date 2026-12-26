<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="MS GLOBAL GROUP - Official project showcase">
<meta name="theme-color" content="#050505">
<title>MS GLOBAL GROUP</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#050505;color:#fff;font-family:Arial,"Noto Sans Bengali",sans-serif}
:root{--gold:#ffd54a;--darkgold:#a97800;--panel:#101010}
header{border:1px solid var(--darkgold);background:#080808;box-shadow:0 0 18px #c18b0033}
.top{max-width:1200px;margin:auto;padding:13px 20px;display:flex;align-items:center;justify-content:space-between;gap:14px}
.brand{display:flex;align-items:center;gap:13px;font-size:clamp(19px,4vw,34px);font-weight:900;color:var(--gold);text-shadow:0 0 12px #d49b00}
.brand span{color:#fff}.logo{width:58px;height:58px;border:2px solid var(--gold);border-radius:50%;display:grid;place-items:center;color:var(--gold);font-size:27px;box-shadow:0 0 14px #d49b00}
.auth{display:flex;gap:9px}.btn{display:inline-block;border:1px solid var(--gold);border-radius:24px;padding:10px 17px;text-decoration:none;font-weight:800;background:linear-gradient(90deg,#ffe985,#d49a00);color:#111;cursor:pointer}
.btn.outline{background:#080808;color:var(--gold)}
nav{border-top:1px solid #5c4300;display:flex;justify-content:center;gap:8px;flex-wrap:wrap;padding:9px}
nav a{color:#eee;text-decoration:none;padding:10px 15px;border-radius:10px;font-weight:bold}nav a:first-child,nav a:hover{background:linear-gradient(90deg,#ffe985,#d49a00);color:#111}
main{max-width:1200px;margin:auto;padding:18px}
.hero{min-height:300px;border:2px solid var(--gold);border-radius:24px;background:radial-gradient(circle at 20% 55%,#493000 0,#171000 22%,transparent 50%),linear-gradient(110deg,#080808,#211700,#050505);box-shadow:0 0 24px #b67c0044;display:flex;align-items:center;justify-content:space-around;gap:20px;padding:30px;overflow:hidden}
.hero-logo{width:210px;height:210px;border:5px double var(--gold);border-radius:50%;display:grid;place-items:center;color:var(--gold);font-size:85px;font-weight:900;text-shadow:0 0 18px #ffbf00;box-shadow:0 0 25px #e5a900,inset 0 0 25px #e5a900}
.hero-copy{text-align:center}.hero-copy h1{font-size:clamp(28px,5vw,55px);margin:8px 0;color:var(--gold);text-shadow:0 0 14px #d69c00}.hero-copy h2{font-size:clamp(21px,3vw,32px);margin:0}.hero-copy p{color:#eee;font-size:17px}.tag{display:inline-block;background:linear-gradient(90deg,#ffe985,#d49a00);color:#111;padding:10px 20px;border-radius:25px;font-weight:900;margin:8px}
.searchbar{display:flex;max-width:900px;margin:20px auto 27px;border:2px solid var(--gold);border-radius:40px;overflow:hidden;box-shadow:0 0 14px #d49a0044}
.searchbar input{flex:1;min-width:0;background:#101010;border:0;padding:15px 20px;color:#fff;font-size:16px;outline:none}.searchbar button{border:0;background:linear-gradient(90deg,#ffe985,#d49a00);padding:0 25px;font-weight:900;font-size:16px}
.heading{display:flex;justify-content:space-between;align-items:center;gap:10px;margin:10px 0 15px}.heading h2{margin:0;font-size:27px}.heading h2:before{content:"★ ";color:var(--gold)}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}
.project{border:2px solid var(--darkgold);border-radius:17px;overflow:hidden;background:linear-gradient(145deg,#191919,#070707);box-shadow:0 0 13px #b17a0033;display:flex;flex-direction:column}
.preview{height:145px;display:grid;place-items:center;background:radial-gradient(circle,#3c2a00,#101010);color:var(--gold);font-size:34px;font-weight:900}
.preview img{width:100%;height:100%;object-fit:cover}
.project-info{text-align:center;padding:12px;display:flex;flex-direction:column;flex:1}.project-info h3{margin:2px 0 8px;font-size:18px}.price{color:var(--gold);font-weight:900;font-size:18px;margin:3px}.project-info .btn{margin-top:10px;padding:9px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:13px;margin:25px 0}
.stat{border:1px solid var(--darkgold);border-radius:14px;padding:14px;text-align:center;background:#0d0d0d}.stat strong{display:block;color:var(--gold);font-size:25px}.stat span{color:#ddd;font-size:14px}
footer{border-top:2px solid var(--darkgold);margin-top:30px;padding:22px;text-align:center;color:#aaa;background:#080808}.footbrand{font-size:22px;color:var(--gold);font-weight:900;margin-bottom:8px}
.empty{grid-column:1/-1;text-align:center;color:#bbb;padding:24px;border:1px dashed var(--darkgold);border-radius:12px}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.hero-logo{width:150px;height:150px;font-size:60px}.stats{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.top{flex-wrap:wrap}.brand{font-size:20px}.logo{width:45px;height:45px}.hero{flex-direction:column;padding:22px 14px}.hero-logo{width:115px;height:115px;font-size:47px}.grid{grid-template-columns:1fr 1fr}.preview{height:115px}.project-info h3{font-size:15px}.auth .btn{padding:8px 11px;font-size:13px}nav a{padding:8px;font-size:13px}}
@media(max-width:360px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
 <div class="top">
  <div class="brand"><div class="logo">MS</div><div>MS <span>GLOBAL GROUP</span><small style="display:block;font-size:12px;color:#ffe17b;letter-spacing:2px">Work • Earn • Grow Together</small></div></div>
  <div class="auth"><a class="btn outline" href="#login">Login</a><a class="btn" href="#register">Register</a></div>
 </div>
 <nav><a href="#">⌂ Home</a><a href="#projects">▦ All Projects</a><a href="#about">ⓘ About</a><a href="#contact">✉ Contact</a><a href="#support">♧ Support</a></nav>
</header>
<main>
 <section class="hero" id="about">
  <div class="hero-logo">MS</div>
  <div class="hero-copy"><h2>Welcome to</h2><h1>MS GLOBAL GROUP</h1><div class="tag">Your Trusted Project Platform</div><p>Discover Projects • Explore Designs • Learn New Skills</p><a class="btn" href="#projects">🚀 Explore Projects →</a></div>
 </section>
 <div class="searchbar"><input id="search" type="search" placeholder="Search projects..." aria-label="Search projects"><button id="searchBtn">⌕ Search</button></div>
 <section id="projects">
  <div class="heading"><h2>Our Projects</h2><a class="btn outline" href="#projects">View All →</a></div>
  <div class="grid" id="grid">
   <article class="project" data-search="logo design logo editing"><div class="preview">LOGO</div><div class="project-info"><h3>Logo Design</h3><div class="price">✦ Design Project</div><a class="btn" href="#contact">View Project →</a></div></article>
   <article class="project" data-search="video editing video"><div class="preview">▶ VIDEO</div><div class="project-info"><h3>Video Editing</h3><div class="price">✦ Creative Project</div><a class="btn" href="#contact">View Project →</a></div></article>
   <article class="project" data-search="photo editing photography"><div class="preview">PHOTO</div><div class="project-info"><h3>Photo Editing</h3><div class="price">✦ Editing Project</div><a class="btn" href="#contact">View Project →</a></div></article>
   <article class="project" data-search="t shirt design tshirt"><div class="preview">MS T-SHIRT</div><div class="project-info"><h3>T-Shirt Design</h3><div class="price">✦ Design Project</div><a class="btn" href="#contact">View Project →</a></div></article>
   <div class="empty" id="empty" hidden>No matching projects found.</div>
  </div>
 </section>
 <section class="stats"><div class="stat"><strong>Projects</strong><span>Explore our work</span></div><div class="stat"><strong>Creative</strong><span>Design collection</span></div><div class="stat"><strong>Updates</strong><span>New items coming</span></div><div class="stat"><strong>MS</strong><span>Global Group</span></div></section>
</main>
<footer id="contact"><div class="footbrand">♛ MS GLOBAL GROUP</div><div>Work Smart • Create More • Grow Together</div><p>© <span id="year"></span> MS GLOBAL GROUP. All rights reserved.</p></footer>
<script>
const input=document.getElementById('search'),cards=[...document.querySelectorAll('.project')],empty=document.getElementById('empty');
function filter(){const q=input.value.trim().toLowerCase();let shown=0;cards.forEach(card=>{const ok=(card.dataset.search+' '+card.innerText).toLowerCase().includes(q);card.hidden=!ok;if(ok)shown++});empty.hidden=shown>0}
input.addEventListener('input',filter);document.getElementById('searchBtn').addEventListener('click',filter);document.getElementById('year').textContent=new Date().getFullYear();
</script>
</body>
</html>
