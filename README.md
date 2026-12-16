# porfolio
My Personal Design Portfolio


<!DOCTYPE html>

<html lang="zh-CN">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>PORTFOLIO — Graphic Designer</title>

<style>

*{box-sizing:border-box;margin:0;padding:0}

html{scroll-behavior:smooth}

body{background:#f5f4f0;color:#171717;font-family:Arial,"PingFang SC",sans-serif}

a{color:inherit;text-decoration:none}

header{height:76px;padding:0 7%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ddd}

.logo{font-size:23px;font-weight:900;letter-spacing:-1.5px}

nav{display:flex;gap:30px;font-size:12px;letter-spacing:1px}

nav a:hover{opacity:.5}

.hero{padding:105px 7% 65px}

.eyebrow{font-size:11px;letter-spacing:3px;color:#777}

.hero h1{font-size:clamp(52px,10vw,125px);line-height:.92;letter-spacing:-7px;margin:35px 0}

.hero h1 span{color:#aaa}

.hero-bottom{display:flex;justify-content:space-between;align-items:end;gap:20px}

.hero-bottom p{font-size:15px;line-height:1.8;color:#666}

.hero-bottom a{font-size:12px;border-bottom:1px solid;padding-bottom:7px}

.intro{margin:0 7% 100px;background:#deded8;padding:55px;display:flex;justify-content:space-between;align-items:center;gap:30px}

.intro h2{font-size:clamp(30px,5vw,55px);letter-spacing:-2px}

.intro p{max-width:350px;font-size:14px;line-height:2;color:#555}

.works{padding:0 7% 100px}

.section-head{display:flex;justify-content:space-between;align-items:end;margin-bottom:30px}

.section-head h2{font-size:42px;letter-spacing:-2px}

.filters{display:flex;flex-wrap:wrap;gap:9px;margin-bottom:30px}

.filters button{border:1px solid #ccc;background:transparent;padding:10px 17px;border-radius:30px;font-size:12px;cursor:pointer}

.filters button.active,.filters button:hover{background:#171717;color:white;border-color:#171717}

.grid{display:grid;grid-template-columns:1fr 1fr;gap:48px 22px}

.project{cursor:pointer}

.art{height:clamp(180px,35vw,390px);display:flex;align-items:center;justify-content:center;overflow:hidden;position:relative}

.art strong{font-size:clamp(35px,7vw,85px);letter-spacing:-5px}

.art small{position:absolute;bottom:20px;left:20px;font-size:11px;letter-spacing:2px}

.art.one{background:#d9b4a3;color:#552d25}

.art.two{background:#252b43;color:#f1e6d5}

.art.three{background:#e8cf65;color:#24251e}

.art.four{background:#d0d4cf;color:#283b35}

.art.five{background:#c8b8d8;color:#392b48}

.art.six{background:#d8b9a0;color:#633b2b}

.project h3{font-size:17px;margin-top:17px}

.project p{font-size:11px;color:#888;margin-top:7px;letter-spacing:1px}

.project[hidden]{display:none}

.about{background:#191919;color:white;padding:85px 7%;display:grid;grid-template-columns:1fr 1fr;gap:40px}

.about h2{font-size:clamp(40px,7vw,75px);letter-spacing:-4px}

.about p{font-size:14px;color:#bbb;line-height:2;max-width:450px}

.contact{padding:90px 7%;text-align:center}

.contact h2{font-size:clamp(38px,8vw,85px);letter-spacing:-4px;margin:20px 0}

.contact a{display:inline-block;border:1px solid #171717;padding:14px 25px;border-radius:30px;font-size:12px;margin-top:20px}

footer{padding:25px 7%;display:flex;justify-content:space-between;border-top:1px solid #ddd;font-size:11px;color:#888}

@media(max-width:650px){

header{height:65px;padding:0 5%}

nav{gap:13px;font-size:10px}

.hero{padding:85px 5% 55px}

.hero h1{letter-spacing:-4px}

.intro{margin:0 5% 75px;padding:30px;display:block}

.intro p{margin-top:20px}

.works{padding:0 5% 75px}

.section-head h2{font-size:34px}

.grid{gap:30px 12px}

.art{height:190px}

.art strong{font-size:38px;letter-spacing:-3px}

.about{padding:65px 5%;grid-template-columns:1fr}

footer{padding:22px 5%;gap:15px;flex-wrap:wrap}

}

</style>

</head>

<body>

<header>

<div class="logo">PORTFOLIO.</div>

<nav>

<a href="#works">WORKS</a>

<a href="#about">ABOUT</a>

<a href="#contact">CONTACT</a>

</nav>

</header>

<section class="hero">

<div class="eyebrow">GRAPHIC DESIGNER / CREATIVE PORTFOLIO 2026</div>

<h1>IDEAS INTO<br><span>VISUAL</span> STORIES.</h1>

<div class="hero-bottom">

<p>用设计表达想法。<br>探索视觉、品牌与创意的更多可能。</p>

<a href="#works">EXPLORE MY WORKS ↓</a>

</div>

</section>

<section class="intro">

<h2>DESIGN<br>WITH PURPOSE.</h2>

<p>专注平面设计与视觉表达，探索品牌、图形、色彩与排版之间的关系。让每一个创意，都拥有独特的视觉语言。</p>

</section>

<section class="works" id="works">

<div class="section-head">

<h2>SELECTED WORKS.</h2>

<div class="eyebrow">2024 — 2026</div>

</div>

<div class="filters">

<button class="active" data-filter="all">ALL</button>

<button data-filter="brand">BRANDING</button>

<button data-filter="poster">POSTER</button>

<button data-filter="package">PACKAGING</button>

<button data-filter="illustration">ART</button>

</div>

<div class="grid">

<div class="project" data-type="brand">

<div class="art one"><strong>BRAND.</strong><small>01 / IDENTITY</small></div>

<h3>品牌视觉识别设计</h3><p>BRANDING · VISUAL IDENTITY</p>

</div>

<div class="project" data-type="poster">

<div class="art two"><strong>POSTER</strong><small>02 / GRAPHIC</small></div>

<h3>创意主题海报设计</h3><p>POSTER · GRAPHIC DESIGN</p>

</div>

<div class="project" data-type="package">

<div class="art three"><strong>OBJECT.</strong><small>03 / PACKAGE</small></div>

<h3>产品包装与文创设计</h3><p>PACKAGING · CREATIVE</p>

</div>

<div class="project" data-type="illustration">

<div class="art four"><strong>ARTWORK</strong><small>04 / ILLUSTRATION</small></div>

<h3>原创插画设计</h3><p>ILLUSTRATION · ART</p>

</div>

<div class="project" data-type="brand">

<div class="art five"><strong>VISUAL.</strong><small>05 / BRANDING</small></div>

<h3>品牌延展视觉设计</h3><p>BRAND · VISUAL SYSTEM</p>

</div>

<div class="project" data-type="poster">

<div class="art six"><strong>CREATE.</strong><small>06 / DESIGN</small></div>

<h3>商业创意视觉设计</h3><p>CREATIVE · DESIGN</p>

</div>

</div>

</section>

<section class="about" id="about">

<h2>ABOUT<br>THE DESIGNER.</h2>

<p>你好，我是一名平面设计师。<br><br>我相信好的设计不仅是视觉上的呈现，更是想法与信息的有效传达。持续探索不同的设计形式，用创意连接品牌与生活。<br><br>DESIGN · BRANDING · VISUAL · ART</p>

</section>

<section class="contact" id="contact">

<div class="eyebrow">HAVE A PROJECT IN MIND?</div>

<h2>LET'S CREATE<br>SOMETHING.</h2>

<p>期待与你一起探索更多创意可能。</p>

<a href="mailto:your@email.com">GET IN TOUCH ↗</a>

</section>

<footer>

<span>© 2026 PORTFOLIO.</span>

<span>GRAPHIC DESIGNER</span>

<span>DESIGNED WITH IDEAS.</span>

</footer>

<script>

const buttons=document.querySelectorAll('.filters button');

const projects=document.querySelectorAll('.project');

buttons.forEach(button=>{

button.addEventListener('click',()=>{

buttons.forEach(b=>b.classList.remove('active'));

button.classList.add('active');

const filter=button.dataset.filter;

projects.forEach(project=>{

project.hidden=filter!=='all'&&project.dataset.type!==filter;

});

});

});

</script>

</body>

</html>
