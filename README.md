[index.html](https://github.com/user-attachments/files/37031068/index.html)
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Diego's closet</title>
<meta name="description" content="Catálogo personal de outfits sobre un maniquí con las medidas del dueño. Se desliza look por look, se filtra por ocasión y se cambia entre dos paletas de color. Estética vintage, parecido a un lookbook o contact sheet de ropa.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600&family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;1,9..144,400&display=swap">
<style>
/* Concepto: catálogo de ropa tipo contact sheet. Papel cálido con grano de película,
   el modelo es Diego (1.69 m, con regla de estatura), colores apagados que cambian entre dos paletas. */
:root{
  --paper:#E8E3D9; --ink:#1F1B17; --ink-2:#5F584E; --line:rgba(31,27,23,.18);
  --chip:#F2EEE5; --accent:#6B4B34; --stamp:#9A402B; --tint:100%; --grain:.09;
  --display:"Fraunces",Georgia,"Times New Roman",serif;
  --body:"DM Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
  --mono:"DM Mono",ui-monospace,Menlo,Consolas,monospace;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --paper:#1A1815; --ink:#EEE7D9; --ink-2:#A99F8F; --line:rgba(238,231,217,.2);
    --chip:#25221E; --accent:#C9A56A; --stamp:#DD8A70; --tint:30%; --grain:.05; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --paper:#1A1815; --ink:#EEE7D9; --ink-2:#A99F8F; --line:rgba(238,231,217,.2);
  --chip:#25221E; --accent:#C9A56A; --stamp:#DD8A70; --tint:30%; --grain:.05; color-scheme:dark;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0; background:var(--paper); color:var(--ink); font:400 15px/1.55 var(--body);
  padding-left:max(16px, env(safe-area-inset-left, 0px));
  padding-right:max(16px, env(safe-area-inset-right, 0px));
  padding-block:0 64px; min-height:100vh;
}
body::after{
  content:""; position:fixed; inset:0; pointer-events:none; z-index:40; opacity:var(--grain);
  background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 .4  0 0 0 0 .35  0 0 0 0 .3  0 0 0 1.2 -.2'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
}
a{color:inherit}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:2px solid var(--accent); outline-offset:3px; border-radius:4px}
.mono{font:400 11px/1.3 var(--mono); letter-spacing:.08em; text-transform:uppercase; color:var(--ink-2)}

/* encabezado */
.top{display:flex; align-items:center; justify-content:space-between; gap:12px 20px; flex-wrap:wrap; padding-block:20px 0}
.brand{font:500 19px/1 var(--display); text-decoration:none; letter-spacing:-.01em}
.top-r{display:flex; align-items:center; gap:14px; flex-wrap:wrap}
.seg{display:inline-flex; border:1px solid var(--line); border-radius:999px; padding:3px; background:var(--chip)}
.seg button{border:0; background:none; padding:6px 12px; border-radius:999px; font:500 12px/1 var(--body); color:var(--ink-2)}
.seg button[aria-pressed="true"]{background:var(--ink); color:var(--paper)}
.seg-l{font:400 11px/1 var(--mono); letter-spacing:.08em; text-transform:uppercase; color:var(--ink-2)}

/* inicio */
.hero h1{font:400 clamp(54px,11.5vw,128px)/.94 var(--display); letter-spacing:-.035em; margin:34px 0 16px; text-wrap:balance}
.hero h1 em{font-style:italic; color:var(--ink-2)}
.lede{max-width:46ch; color:var(--ink-2); margin:0 0 22px}
.chips{display:flex; flex-wrap:wrap; gap:8px; margin-bottom:26px}
.chip{border:1px solid var(--line); background:var(--chip); border-radius:999px; padding:8px 15px; font-size:13px}
.chip[aria-pressed="true"]{background:var(--ink); color:var(--paper); border-color:var(--ink)}
.strip{
  display:flex; gap:12px; overflow-x:auto; scroll-snap-type:x proximity; scrollbar-width:none;
  margin-left:calc(-1 * max(16px, env(safe-area-inset-left, 0px)));
  margin-right:calc(-1 * max(16px, env(safe-area-inset-right, 0px)));
  padding:6px max(16px, env(safe-area-inset-right, 0px)) 8px max(16px, env(safe-area-inset-left, 0px));
  scroll-padding-left:max(16px, env(safe-area-inset-left, 0px));
}
.strip::-webkit-scrollbar{display:none}
.card{flex:0 0 clamp(142px,19vw,196px); scroll-snap-align:start; text-decoration:none; color:inherit; min-width:0}
.tile{
  aspect-ratio:3/4.2; border-radius:6px; overflow:hidden; display:flex; align-items:flex-end; justify-content:center;
  padding:12px 6px 0; background:var(--bgc);
  background:color-mix(in srgb, var(--bgc) var(--tint), var(--paper));
  transition:transform .25s ease;
}
.card:hover .tile{transform:translateY(-4px)}
.tile svg{height:100%; width:auto; max-width:100%; display:block}
.meta{display:flex; justify-content:space-between; gap:8px; margin-top:9px}
.cta{display:flex; align-items:center; gap:14px; flex-wrap:wrap; margin-top:18px}
.btn{border:1px solid var(--ink); background:var(--ink); color:var(--paper); border-radius:999px; padding:13px 24px; font-weight:500; text-decoration:none; display:inline-block}
.btn.alt{background:var(--chip); color:var(--ink); border-color:var(--line)}

/* paletas */
.pal{margin-top:76px; border-top:1px solid var(--line); padding-top:30px; scroll-margin-top:16px}
.pal h2{font:400 clamp(34px,6vw,54px)/1 var(--display); letter-spacing:-.02em; margin:0 0 8px}
.pal > p{max-width:52ch; color:var(--ink-2); margin:0 0 30px}
.pgrid{display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,330px),1fr)); gap:36px 32px}
.pbox h3{font:500 22px/1.1 var(--display); margin:0 0 4px}
.pbox .note{color:var(--ink-2); font-size:14px; margin:0 0 14px; max-width:44ch}
.swatches{display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:8px}
.sw{border:0; background:none; padding:0; text-align:left; min-width:0}
.sw i{display:block; aspect-ratio:1/.78; border-radius:6px; border:1px solid var(--line)}
.sw b{display:block; font:500 13px/1.2 var(--body); margin-top:7px}
.sw span{display:block; font:400 11px/1.3 var(--mono); color:var(--ink-2); letter-spacing:.04em}
.pbox .btn{margin-top:18px; padding:10px 18px; font-size:13px}

/* vista de look */
.viewer{padding-top:16px}
.back{display:inline-block; text-decoration:none; margin:10px 0 14px; font:400 12px/1 var(--mono); letter-spacing:.08em; text-transform:uppercase; color:var(--ink-2)}
.vgrid{display:grid; grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr); gap:28px 44px; align-items:start}
.stage{
  position:relative; height:min(80vh,680px); border-radius:8px; overflow:hidden; color:var(--ink);
  background:var(--bgc); background:color-mix(in srgb, var(--bgc) var(--tint), var(--paper));
  display:flex; align-items:flex-end; justify-content:center; padding:18px 10px 0; touch-action:pan-y;
}
.stage .fig{height:100%; width:100%; display:flex; justify-content:center; animation:swap .38s ease both}
.stage svg{height:100%; width:auto; max-width:100%}
@keyframes swap{from{opacity:0; transform:translateX(calc(var(--dir,1) * 26px))}to{opacity:1; transform:none}}
.arrow{
  position:absolute; top:50%; translate:0 -50%; width:44px; height:44px; border-radius:50%; border:1px solid var(--line);
  background:var(--chip); display:grid; place-items:center; font-size:18px; line-height:1; z-index:2;
}
.arrow.l{left:12px} .arrow.r{right:12px}
.info{padding-top:6px; min-width:0}
.info h2{font:400 clamp(46px,7vw,84px)/.95 var(--display); letter-spacing:-.03em; margin:10px 0 16px}
.info .desc{max-width:44ch; margin:0 0 24px; font-size:16px}
.info h3{margin:0 0 10px; font:400 11px/1 var(--mono); letter-spacing:.1em; text-transform:uppercase; color:var(--ink-2)}
.pieces{list-style:none; padding:0; margin:0 0 24px; border-top:1px solid var(--line)}
.pieces li{display:flex; align-items:center; gap:12px; padding:10px 0; border-bottom:1px solid var(--line)}
.pieces i{width:18px; height:18px; border-radius:50%; border:1px solid var(--line); flex:none}
.tags{display:flex; flex-wrap:wrap; align-items:center; gap:10px 14px; margin-bottom:26px}
.stamp{display:inline-block; border:1.5px solid var(--stamp); color:var(--stamp); border-radius:3px; padding:4px 9px; rotate:-3deg; font:500 11px/1 var(--mono); letter-spacing:.1em; text-transform:uppercase}
.dots{display:flex; gap:6px; flex-wrap:wrap}
.dots button{width:22px; height:5px; border:0; padding:0; border-radius:3px; background:var(--line)}
.dots button[aria-current="true"]{width:38px; background:var(--ink)}
.dots{padding-block:8px}

.toast{position:fixed; left:50%; bottom:max(24px, env(safe-area-inset-bottom, 0px)); translate:-50% 0; background:var(--ink); color:var(--paper); padding:10px 16px; border-radius:999px; font-size:13px; z-index:60}

@media (max-width:820px){
  .vgrid{grid-template-columns:minmax(0,1fr)}
  .stage{height:min(66vh,560px)}
  .seg-l{display:none}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .stage .fig{animation:none}
  .tile{transition:none}
}
</style>
<style>
/* calidad: luz de estudio y color más profundo */
:root{--glow:.38}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--glow:.1}}
:root[data-theme="dark"]{--glow:.1}
.tile,.stage{
  background:
    radial-gradient(ellipse 70% 55% at 50% 28%, rgba(255,255,255,var(--glow)), rgba(255,255,255,0) 70%),
    linear-gradient(to top, rgba(0,0,0,.16), rgba(0,0,0,0) 22%),
    color-mix(in srgb, var(--bgc) var(--tint), var(--paper));
}
.tile svg,.stage svg{filter:saturate(1.14) contrast(1.06); shape-rendering:geometricPrecision}
/* luz RGB: contraluz magenta y cian alrededor del modelo */
:root[data-light="rgb"] .tile,:root[data-light="rgb"] .stage{
  background:
    radial-gradient(ellipse 55% 70% at 6% 60%, rgba(255,0,153,.45), rgba(255,0,153,0) 70%),
    radial-gradient(ellipse 55% 70% at 94% 60%, rgba(0,190,255,.45), rgba(0,190,255,0) 70%),
    radial-gradient(ellipse 70% 55% at 50% 28%, rgba(255,255,255,calc(var(--glow) * .6)), rgba(255,255,255,0) 70%),
    linear-gradient(to top, rgba(0,0,0,.26), rgba(0,0,0,0) 24%),
    color-mix(in srgb, var(--bgc) var(--tint), var(--paper));
}
:root[data-light="rgb"] .tile svg,:root[data-light="rgb"] .stage svg{
  filter:saturate(1.22) contrast(1.1) drop-shadow(-5px 0 7px rgba(255,0,153,.6)) drop-shadow(5px 0 7px rgba(0,190,255,.6));
}
</style>

</head>
<body>
<header class="top">
  <a class="brand" href="#entrada">Closet</a>
  <div class="top-r">
    <span class="mono" id="count">12 looks</span>
    <span class="seg-l">Paleta</span>
    <div class="seg" role="group" aria-label="Paleta de colores" id="palseg">
      <button type="button" data-pal="vintage" aria-pressed="true">Vintage</button>
      <button type="button" data-pal="sugerida" aria-pressed="false">Sugerida</button>
    </div>
    <span class="seg-l">Luz</span>
    <div class="seg" role="group" aria-label="Luz del modelo" id="lightseg">
      <button type="button" data-light="estudio" aria-pressed="true">Estudio</button>
      <button type="button" data-light="rgb" aria-pressed="false">RGB</button>
    </div>
  </div>
</header>

<main>
  <section id="home" class="hero">
    <h1>Diego's <em>closet</em></h1>
    <p class="lede">12 looks, todos sobre un maniquí con mis medidas. Desliza para ver cada uno y cambia de paleta arriba para verlos en otros colores.</p>
    <div class="chips" id="chips" role="group" aria-label="Filtrar looks"></div>
    <div class="strip" id="strip"></div>
    <div class="cta">
      <a class="btn" href="#look-1">Entrar →</a>
      <a class="btn alt" href="#paletas">Paletas</a>
      <span class="mono">o desliza</span>
    </div>

    <section class="pal" id="paletas">
      <h2>Paletas</h2>
      <p>Cada look se pinta con una de estas dos. Toca una para probarla en todo el closet.</p>
      <div class="pgrid" id="pgrid"></div>
    </section>
  </section>

  <section id="viewer" class="viewer" hidden>
    <a class="back" href="#entrada">← Todos los looks</a>
    <div class="vgrid">
      <div class="stage" id="stage">
        <button class="arrow l" type="button" id="prev" aria-label="Look anterior">←</button>
        <div class="fig" id="fig"></div>
        <button class="arrow r" type="button" id="next" aria-label="Look siguiente">→</button>
      </div>
      <div class="info" id="info"></div>
    </div>
  </section>
</main>
<div class="toast" id="toast" hidden></div>

<script>
(function(){
/* ---------- utilidades de color ---------- */
function hex2(h){h=h.replace('#','');return [0,2,4].map(function(i){return parseInt(h.substr(i,2),16);});}
function mix(a,b,t){var A=hex2(a),B=hex2(b);return '#'+A.map(function(v,i){return Math.round(v+(B[i]-v)*t).toString(16).padStart(2,'0');}).join('');}
function dk(h,t){return mix(h,'#000000',t==null?.2:t);}
function lt(h,t){return mix(h,'#ffffff',t==null?.2:t);}
function lum(h){var c=hex2(h);return .299*c[0]+.587*c[1]+.114*c[2];}

/* ---------- datos ---------- */
var PALS={
  vintage:{name:'Vintage',note:'Tonos apagados de película vieja: tierra, crema y azules de mezclilla.',
    colors:[['Café','#6B4B34'],['Crema','#EDE5D0'],['Olivo','#6F7A3E'],['Marino','#2F405E'],['Ocre','#C7A163'],['Mezclilla','#8EA5BE']]},
  sugerida:{name:'Sugerida',note:'Pensada para tu tono moreno claro y tu pelo oscuro: verdes apagados y vino que dan contraste sin brillar de más.',
    colors:[['Salvia','#6F8F82'],['Petróleo','#1F3B3A'],['Vino','#6C2F3B'],['Pizarra','#3E4854'],['Bosque','#34503F'],['Hueso','#E4DDCB']]}
};
var FILTERS=['Todos','Diario','Escuela','Salida','Playa','Noche','Calle'];
var W='#EEE9DF',BK='#24221F';
var LOOKS=[
 {name:'Neblina',tags:['Diario','Playa'],own:true,mk:'ring',chest:false,
  parts:{top:'crew',bottom:'jeans',shoes:'sneaker',acc:'cap'},
  pieces:[['Suéter de cuello redondo','top'],['Jeans anchos','bottom'],['Gorra','acc'],['Tenis','shoes']],
  desc:{vintage:'Suéter beige de cuello redondo, jeans azul claro anchos, gorra negra y tenis blancos. Para caminar frente al mar cuando hay neblina.',
        sugerida:'Suéter verde salvia, jeans azul medio, gorra negra y tenis blancos. El mismo look de playa con un verde que resalta tu piel.'},
  c:{vintage:{top:'#B89C74',bottom:'#8EA5BE',shoes:W,acc:'#1D1A19',bg:'#D7D5DC'},
     sugerida:{top:'#6F8F82',bottom:'#5F7C9A',shoes:W,acc:'#1D1A19',bg:'#CFD9D3'}}},
 {name:'Lienzo',tags:['Diario','Escuela'],own:true,mk:'peak',chest:true,
  parts:{top:'tee',bottom:'jeans',shoes:'sneaker',acc:null},
  pieces:[['Playera blanca','top'],['Jeans lavados','bottom'],['Tenis blancos','shoes']],
  desc:{vintage:'Playera blanca de corte recto, jeans azul lavado y tenis blancos. La base de todo el closet.',
        sugerida:'Playera hueso, jeans azul medio y tenis blancos. La misma base, un tono más cálido.'},
  c:{vintage:{top:'#EFEBE2',bottom:'#9DB3C9',shoes:W,bg:'#D9D6CF'},
     sugerida:{top:'#E4DDCB',bottom:'#6F8AA6',shoes:W,bg:'#D3DBD4'}}},
 {name:'Check-in',tags:['Escuela'],own:false,mk:'sq',chest:false,
  parts:{top:'shirt',bottom:'trouser',shoes:'sneaker',acc:null},
  pieces:[['Camisa abotonada holgada','top'],['Pantalón ancho','bottom'],['Gafete de prácticas',null],['Tenis','shoes']],
  desc:{vintage:'Camisa azul marino holgada, pantalón caqui ancho, gafete de prácticas y tenis blancos. Formal, pero cómodo todo el día.',
        sugerida:'Camisa hueso holgada, pantalón pizarra ancho, gafete de prácticas y tenis blancos. Más limpio para recepción o tours.'},
  c:{vintage:{top:'#2F405E',bottom:'#C9B58E',shoes:W,bg:'#CBD0D8'},
     sugerida:{top:'#E4DDCB',bottom:'#3E4854',shoes:W,bg:'#D8D2C2'}}},
 {name:'Cancha',tags:['Diario','Noche'],own:true,mk:'ring',chest:false,
  parts:{top:'jersey',bottom:'jeans',shoes:'sneaker',acc:null},
  pieces:[['Jersey deportivo a rayas','top'],['Jeans anchos con costura clara','bottom'],['Tenis','shoes']],
  desc:{vintage:'Jersey gris oscuro a rayas, jeans negros con costura clara y tenis blancos. Todo en tonos carbón.',
        sugerida:'Jersey verde petróleo a rayas, jeans pizarra y tenis blancos. Oscuro, pero con un toque de color.'},
  c:{vintage:{top:'#2A2B30',alt:'#42444C',bottom:'#1E1F23',shoes:W,bg:'#CFCDC8'},
     sugerida:{top:'#1F3B3A',alt:'#31504E',bottom:'#2B2E35',shoes:W,bg:'#C9D3CF'}}},
 {name:'Tapatío',tags:['Salida'],own:false,mk:'sq',chest:false,
  parts:{top:'camp',bottom:'trouser',shoes:'loafer',acc:null},
  pieces:[['Camisa de cuello abierto','top'],['Pantalón amplio','bottom'],['Mocasines','shoes']],
  desc:{vintage:'Camisa ocre de cuello abierto, pantalón crema amplio y mocasines café. Para una comida larga en Guadalajara.',
        sugerida:'Camisa verde azulado de cuello abierto, pantalón crema amplio y mocasines café. El crema la hace destacar.'},
  c:{vintage:{top:'#C7A163',bottom:'#E7DFCA',shoes:'#5A3A28',bg:'#E2D5BD'},
     sugerida:{top:'#3F6B6B',bottom:'#E7DFCA',shoes:'#5A3A28',bg:'#C8D5D0'}}},
 {name:'Pinza',tags:['Salida','Noche'],own:false,mk:'peak',chest:false,
  parts:{top:'camp',bottom:'trouser',shoes:'sneaker',acc:null},
  pieces:[['Camisa negra de cuello abierto','top'],['Pantalón blanco con pinzas','bottom'],['Tenis negros','shoes']],
  desc:{vintage:'Camisa negra de cuello abierto, pantalón blanco con pinzas y tenis negros. El contraste lo hace todo.',
        sugerida:'Camisa petróleo de cuello abierto, pantalón hueso con pinzas y tenis negros. Contraste más suave.'},
  c:{vintage:{top:'#1E1D1F',bottom:'#ECE8DE',shoes:BK,bg:'#D5D2CB'},
     sugerida:{top:'#1F3B3A',bottom:'#E4DDCB',shoes:BK,bg:'#CBD6D1'}}},
 {name:'Sombra',tags:['Diario'],own:true,mk:'ring',chest:false,
  parts:{top:'tee',bottom:'jeans',shoes:'sneaker',acc:'band'},
  pieces:[['Playera grande','top'],['Diadema','acc'],['Jeans anchos','bottom'],['Tenis','shoes']],
  desc:{vintage:'Playera negra grande con diadema, jeans azul claro y tenis blancos. Para sentarte bajo un árbol sin prisa.',
        sugerida:'Playera vino grande con diadema hueso, jeans azul claro y tenis blancos. Para sentarte bajo un árbol sin prisa.'},
  c:{vintage:{top:'#2B2724',bottom:'#A9C0D6',shoes:W,acc:'#2B2724',acc2:'#B4533F',bg:'#D8DDD0'},
     sugerida:{top:'#6C2F3B',bottom:'#A9C0D6',shoes:W,acc:'#E4DDCB',acc2:'#6C2F3B',bg:'#E0D3D0'}}},
 {name:'Sobremesa',tags:['Salida','Noche'],own:false,mk:'peak',chest:false,
  parts:{top:'jacket',bottom:'trouser',shoes:'boot',acc:null},
  pieces:[['Chamarra de pana','top'],['Playera','under'],['Pantalón ancho','bottom'],['Botas','shoes']],
  desc:{vintage:'Chamarra de pana café abierta sobre playera crema, pantalón gris carbón y botas. Para la sobremesa que se alarga.',
        sugerida:'Chamarra de pana verde bosque sobre playera crema, pantalón pizarra y botas oscuras. Para la sobremesa que se alarga.'},
  c:{vintage:{top:'#6B4B34',under:'#EEE5D0',bottom:'#4A4A48',shoes:'#4A2F20',bg:'#DACBB5'},
     sugerida:{top:'#34503F',under:'#EEE5D0',bottom:'#383D48',shoes:'#2B2220',bg:'#CBD3C6'}}},
 {name:'Pista',tags:['Calle','Diario'],own:false,mk:'sq',chest:true,
  parts:{top:'hoodie',bottom:'cargo',shoes:'sneaker',acc:'beanie'},
  pieces:[['Sudadera con capucha','top'],['Pantalón cargo','bottom'],['Gorro','acc'],['Tenis blancos','shoes']],
  desc:{vintage:'Sudadera gris con capucha, pantalón cargo oliva, gorro negro y tenis blancos. Calle de invierno, cómodo y con volumen.',
        sugerida:'Sudadera pizarra con capucha, cargo bosque, gorro hueso y tenis blancos. El mismo look en tonos fríos.'},
  c:{vintage:{top:'#7A7B7E',bottom:'#6F7A3E',shoes:W,acc:'#1D1A19',bg:'#D3D2CC'},
     sugerida:{top:'#3E4854',bottom:'#34503F',shoes:W,acc:'#E4DDCB',bg:'#CBD3CE'}}},
 {name:'Madrugada',tags:['Calle','Noche'],own:false,mk:'ring',chest:true,
  parts:{top:'hoodie',bottom:'jeans',shoes:'sneaker',acc:'cap'},
  pieces:[['Sudadera negra con capucha','top'],['Jeans anchos oscuros','bottom'],['Gorra','acc'],['Tenis','shoes']],
  desc:{vintage:'Sudadera negra con capucha, jeans anchos oscuros, gorra gris y tenis blancos. Para salir tarde y volver más tarde.',
        sugerida:'Sudadera vino con capucha, jeans oscuros, gorra negra y tenis blancos. Un toque de color de noche.'},
  c:{vintage:{top:'#252427',bottom:'#2E3440',shoes:W,acc:'#6A6B6E',acc2:'#E8E3D9',bg:'#CFCDCB'},
     sugerida:{top:'#6C2F3B',bottom:'#2E3440',shoes:W,acc:'#1D1A19',acc2:'#E8E3D9',bg:'#DACDCB'}}},
 {name:'Terraza',tags:['Salida','Playa'],own:false,mk:'peak',chest:true,
  parts:{top:'polo',bottom:'shorts',shoes:'loafer',acc:null},
  pieces:[['Polo de piqué','top'],['Bermuda de lino','bottom'],['Mocasines','shoes']],
  desc:{vintage:'Polo crema, bermuda caqui y mocasines café. Para una comida al aire libre cuando hace calor.',
        sugerida:'Polo salvia, bermuda hueso y mocasines café. Fresco y limpio para la tarde.'},
  c:{vintage:{top:'#E9DFC6',bottom:'#BFA982',shoes:'#5A3A28',bg:'#E4D9C2'},
     sugerida:{top:'#6F8F82',bottom:'#E4DDCB',shoes:'#5A3A28',bg:'#D2DBD3'}}},
 {name:'Marea',tags:['Playa','Diario'],own:false,mk:'ring',chest:true,
  parts:{top:'tee',bottom:'shorts',shoes:'sneaker',acc:'cap'},
  pieces:[['Playera blanca','top'],['Bermuda de mezclilla','bottom'],['Gorra','acc'],['Tenis','shoes']],
  desc:{vintage:'Playera blanca, bermuda de mezclilla azul, gorra marino y tenis blancos. Para el malecón a media tarde.',
        sugerida:'Playera hueso, bermuda azul medio, gorra petróleo y tenis blancos. Más fresco con el verde azulado.'},
  c:{vintage:{top:'#EFEBE2',bottom:'#7F9AB6',shoes:W,acc:'#2F405E',acc2:'#EDE5D0',bg:'#D5DCE0'},
     sugerida:{top:'#E4DDCB',bottom:'#5F7C9A',shoes:W,acc:'#1F3B3A',acc2:'#E4DDCB',bg:'#CFDAD6'}}}
];

/* ---------- ilustración del modelo ---------- */
var SKIN='#C69069',SKIND='#AB7650',HAIR='#1A1310';
/* ---------- marcas propias (inventadas, sin parecido a ninguna marca real) ---------- */
var MK='ring';
function mark(col,x,y,sc,kind){
  var g='';
  if(MK==='ring') g='<circle r="5" fill="none" stroke="'+col+'" stroke-width="1.8"/><circle r="1.6" fill="'+col+'"/>';
  else if(MK==='peak') g='<path d="M -6 3 L 0 -4 L 6 3" fill="none" stroke="'+col+'" stroke-width="1.8" stroke-linejoin="round"/><path d="M -3 6 L 0 2 L 3 6" fill="none" stroke="'+col+'" stroke-width="1.5" stroke-linejoin="round"/>';
  else g='<rect x="-5" y="-5" width="10" height="10" fill="none" stroke="'+col+'" stroke-width="1.8"/><path d="M -5 1 L 1 1 L 1 5" fill="none" stroke="'+col+'" stroke-width="1.5"/>';
  return '<g transform="translate('+x+' '+y+') scale('+(sc||1)+')" opacity=".92">'+g+'</g>';
}
function wordmark(col,x,y){
  return '<text x="'+x+'" y="'+y+'" text-anchor="middle" font-size="5.5" font-family="DM Mono, monospace" letter-spacing="1.4" fill="'+col+'" fill-opacity=".85">NORTE</text>';
}
function markCol(t){return lum(t)>150?dk(t,.55):lt(t,.7);}

/* ---------- prendas nuevas ---------- */
function topHoodie(L,c,id,t,SH,sleeves,cuffs){
  var d=dk(t,.22),cf=dk(t,.14),s='';
  var BODY='M 56 118 Q 110 104 164 118 L 168 246 Q 110 254 52 246 Z';
  /* capucha: queda detrás del cuello, como un bulto que asoma a los lados */
  s+='<path d="M 74 124 C 70 104 88 94 110 94 C 132 94 150 104 146 124 Z" fill="'+dk(t,.2)+'"/>';
  s+='<path d="M 74 124 C 70 104 88 94 110 94 C 132 94 150 104 146 124 Z" fill="'+SH+'"/>';
  s+='<path d="M 88 106 Q 110 98 132 106 L 130 124 L 90 124 Z" fill="'+dk(t,.45)+'"/>';
  s+='<path d="M 82 116 q 4 -10 14 -14 M 138 116 q -4 -10 -14 -14" stroke="#000" stroke-opacity=".22" stroke-width="1.4" fill="none" stroke-linecap="round"/>';
  s+='<path d="M 97 88 L 123 88 L 125 122 Q 110 132 95 122 Z" fill="'+SKIN+'"/><path d="M 97 88 L 123 88 L 123 100 Q 110 106 97 100 Z" fill="'+SKIND+'" opacity=".55"/>';
  s+='<path d="'+BODY+'" fill="'+t+'"/><path d="'+BODY+'" fill="'+SH+'"/>';
  s+='<path d="M 80 186 q 10 22 5 50 M 140 196 q -8 20 -4 40 M 100 150 q 3 14 -1 28" stroke="#000" stroke-opacity=".1" stroke-width="2" fill="none" stroke-linecap="round"/>';
  s+='<path d="M 53 236 L 167 236 L 168 246 Q 110 254 52 246 Z" fill="'+cf+'"/>';
  for(var x=58;x<166;x+=6) s+='<path d="M '+x+' 237 l 0 9" stroke="#000" stroke-opacity=".13" stroke-width="1"/>';
  s+=sleeves(t)+cuffs(cf);
  /* cuello normal, sin escote en V */
  s+='<path d="M 94 111 Q 110 130 126 111 Z" fill="'+SKIN+'"/>';
  s+='<path d="M 94 111 Q 110 130 126 111 Z" fill="'+SKIND+'" opacity=".35"/>';
  s+='<path d="M 90 108 Q 110 134 130 108 L 132 114 Q 110 142 88 114 Z" fill="'+dk(t,.1)+'"/>';
  s+='<path d="M 90 108 Q 110 134 130 108" stroke="#000" stroke-opacity=".22" fill="none"/>';
  s+='<path d="M 102 131 L 101 156 M 118 131 L 119 156" stroke="'+lt(t,.55)+'" stroke-width="1.8" stroke-linecap="round"/>';
  s+='<path d="M 70 196 L 150 196 L 158 238 L 62 238 Z" fill="'+dk(t,.1)+'" stroke="'+dk(t,.3)+'" stroke-opacity=".55"/>';
  s+='<path d="M 72 200 l 8 30 M 148 200 l -8 30" stroke="'+dk(t,.35)+'" stroke-opacity=".45" fill="none"/>';
  return s;
}
function topPolo(L,c,id,t,SH,sleeves){
  var s='',d=dk(t,.2);
  s+='<path d="'+T+'" fill="'+t+'"/><path d="'+T+'" fill="'+SH+'"/>';
  s+='<path d="M 80 186 q 10 22 5 50 M 140 196 q -8 20 -4 40" stroke="#000" stroke-opacity=".1" stroke-width="2" fill="none" stroke-linecap="round"/>';
  s+=sleeves(t);
  s+='<path d="M 54 236 Q 110 243 166 236" stroke="'+d+'" stroke-opacity=".6" fill="none"/>';
  s+='<path d="M 98 112 L 110 146 L 122 112 Z" fill="'+SKIND+'"/>';
  s+='<path d="M 90 108 L 108 112 L 109 146 L 86 126 Z M 130 108 L 112 112 L 111 146 L 134 126 Z" fill="'+lt(t,.1)+'" stroke="'+dk(t,.35)+'" stroke-opacity=".6"/>';
  s+='<path d="M 110 112 L 110 148" stroke="'+dk(t,.35)+'" stroke-opacity=".7"/>';
  [124,136].forEach(function(y){s+='<circle cx="110" cy="'+y+'" r="1.7" fill="'+lt(t,.5)+'"/>';});
  for(var y=156;y<232;y+=5) s+='<path d="M 62 '+y+' L 158 '+y+'" stroke="#000" stroke-opacity=".035" stroke-width="1.2"/>';
  return s;
}
function shortsSvg(col,id,cargo){
  var SHORT='M 64 226 L 156 226 L 164 346 L 113 346 L 110 298 L 107 346 L 56 346 Z';
  var s='<path d="M 62 346 L 104 346 L 101 462 L 66 462 Z M 116 346 L 158 346 L 154 462 L 119 462 Z" fill="'+SKIN+'"/>';
  s+='<path d="M 62 346 L 104 346 L 101 462 L 66 462 Z M 116 346 L 158 346 L 154 462 L 119 462 Z" fill="url(#'+id('sh')+')"/>';
  s+='<path d="M 70 404 Q 84 408 98 404 M 122 404 Q 136 408 150 404" stroke="'+SKIND+'" stroke-opacity=".5" fill="none"/>';
  s+='<path d="'+SHORT+'" fill="'+col+'"/><path d="'+SHORT+'" fill="url(#'+id('sh')+')"/>';
  s+='<path d="'+SHORT+'" fill="url(#'+id('dn')+')" opacity=".4"/>';
  s+='<path d="M 110 298 L 107 346 M 110 298 L 113 346" stroke="#000" stroke-opacity=".18" stroke-width="2" fill="none"/>';
  s+='<path d="M 64 226 L 156 226 L 156 236 L 64 236 Z" fill="'+dk(col,.14)+'"/>';
  s+='<path d="M 58 336 L 106 336 M 114 336 L 162 336" stroke="'+dk(col,.3)+'" stroke-width="1.3" stroke-dasharray="3 2"/>';
  s+='<path d="M 70 246 Q 80 262 78 290 M 150 246 Q 140 262 142 290" stroke="'+dk(col,.3)+'" stroke-width="1.3" stroke-dasharray="3 2" fill="none"/>';
  return s;
}

var T='M 58 118 Q 110 104 162 118 L 167 240 Q 110 248 53 240 Z';
var SLL='M 56 118 C 44 124 36 150 34 190 L 33 254 L 56 256 L 59 190 C 61 160 68 140 74 128 Z';
var SLR='M 164 118 C 176 124 184 150 186 190 L 187 254 L 164 256 L 161 190 C 159 160 152 140 146 128 Z';
var SSL='M 56 118 C 44 122 38 140 35 178 L 63 184 C 62 160 68 140 74 128 Z';
var SSR='M 164 118 C 176 122 182 140 185 178 L 157 184 C 158 160 152 140 146 128 Z';
var FAL='M 36 172 C 32 205 31 235 33 254 L 57 256 C 57 235 60 210 63 180 Z';
var FAR='M 184 172 C 188 205 189 235 187 254 L 163 256 C 163 235 160 210 157 180 Z';
var HL='M 33 254 C 28 264 28 276 34 286 C 38 292 46 292 49 284 C 53 274 54 264 56 256 Z';
var HR='M 187 254 C 192 264 192 276 186 286 C 182 292 174 292 171 284 C 167 274 166 264 164 256 Z';
var PANTS='M 64 226 L 156 226 L 168 470 L 117 470 L 110 298 L 103 470 L 52 470 Z';
var SHORTP='M 64 226 L 156 226 L 164 346 L 113 346 L 110 298 L 107 346 L 56 346 Z';
var HOODB='M 56 118 Q 110 104 164 118 L 168 246 Q 110 254 52 246 Z';

function shoeLeft(kind,col,id){
  var top=kind==='boot'?450:462;
  var sole=kind==='sneaker'?'#CFC8BA':(kind==='loafer'?'#2A1D15':'#2A1F19');
  var s='<path d="M 54 '+top+' L 104 '+top+' L 108 484 C 109 492 101 497 90 497 L 57 497 C 47 497 43 490 46 483 Z" fill="'+col+'"/>';
  s+='<path d="M 54 '+top+' L 104 '+top+' L 108 484 C 109 492 101 497 90 497 L 57 497 C 47 497 43 490 46 483 Z" fill="url(#'+id('sh')+')" opacity=".7"/>';
  s+='<path d="M 45.5 486 L 108.4 486 C 109 493 101 497 90 497 L 57 497 C 47 497 43 493 45.5 486 Z" fill="'+sole+'"/>';
  if(kind==='sneaker'){
    s+='<path d="M 48 482 C 52 472 66 468 82 470 C 94 472 104 476 107 484 Z" fill="#000" opacity=".06"/>';
    s+='<path d="M 67 468 l 24 3 M 66 473 l 25 3" stroke="#8D867A" stroke-width="1.4" stroke-linecap="round" fill="none"/>';
    s+=mark(lum(col)>150?'#8D867A':'#C9C3B7',82,481,.5);
  } else if(kind==='loafer'){
    s+='<path d="M 56 476 Q 80 470 102 476" stroke="'+lt(col,.25)+'" stroke-width="3" fill="none" stroke-linecap="round"/>';
    s+='<ellipse cx="80" cy="476" rx="5" ry="2.2" fill="'+dk(col,.35)+'"/>';
  } else {
    s+='<path d="M 60 460 l 36 4 M 60 468 l 36 4 M 58 476 l 38 4" stroke="'+lt(col,.3)+'" stroke-width="1.5" stroke-linecap="round" fill="none"/>';
    s+='<path d="M 46 470 C 44 478 44 483 46 486" stroke="'+dk(col,.3)+'" stroke-width="1.5" fill="none"/>';
  }
  return s;
}
function shoes(L,c,id){
  var k=L.parts.shoes,l=shoeLeft(k,c.shoes,id);
  return l+'<g transform="translate(220 0) scale(-1 1)">'+l+'</g>';
}
function pants(L,c,id){
  var k=L.parts.bottom,col=c.bottom,st=lum(col)<80?'#D8D2C2':dk(col,.28);
  if(k==='shorts') return shortsSvg(col,id);
  var s='<path d="'+PANTS+'" fill="'+col+'"/>';
  s+='<path d="'+PANTS+'" fill="url(#'+id('sh')+')"/>';
  s+='<path d="M 110 298 L 117 470 M 110 298 L 103 470" stroke="#000" stroke-opacity=".16" stroke-width="2" fill="none"/>';
  s+='<path d="M 64 392 q 14 6 36 -2 M 120 400 q 16 6 38 -2 M 66 428 q 14 5 34 -1 M 120 432 q 14 5 36 -1" stroke="#000" stroke-opacity=".13" stroke-width="2" fill="none" stroke-linecap="round"/>';
  s+='<path d="M 53 454 L 103.4 454 L 103 470 L 52 470 Z M 117 454 L 167 454 L 168 470 L 116.6 470 Z" fill="#000" opacity=".1"/>';
  if(k==='jeans'||k==='cargo') s+='<path d="'+PANTS+'" fill="url(#'+id('dn')+')" opacity=".45"/>';
  if(k==='cargo'){
    s+='<path d="M 60 330 h 28 v 44 h -28 z M 132 330 h 28 v 44 h -28 z" fill="'+dk(col,.1)+'" stroke="'+dk(col,.38)+'" stroke-opacity=".7"/>';
    s+='<path d="M 60 338 h 28 M 132 338 h 28" stroke="'+dk(col,.38)+'" stroke-opacity=".6"/>';
    s+='<circle cx="74" cy="338" r="1.8" fill="'+lt(col,.45)+'"/><circle cx="146" cy="338" r="1.8" fill="'+lt(col,.45)+'"/>';
    s+='<path d="M 64 232 Q 84 250 82 276 M 156 232 Q 136 250 138 276 M 110 246 L 110 270" stroke="'+st+'" stroke-width="1.4" stroke-dasharray="3 2" fill="none"/>';
  }
  if(k==='jeans'){
    s+='<path d="M 68 232 Q 84 250 82 276 M 152 232 Q 136 250 138 276 M 110 246 L 110 270" stroke="'+st+'" stroke-width="1.4" stroke-dasharray="3 2" fill="none"/>';
    s+='<ellipse cx="84" cy="330" rx="13" ry="42" fill="#fff" opacity=".08"/><ellipse cx="136" cy="330" rx="13" ry="42" fill="#fff" opacity=".08"/>';
    s+='<path d="M 54 464 L 103 464 M 117 464 L 166 464" stroke="'+st+'" stroke-width="1.4" stroke-dasharray="3 2"/>';
  } else {
    s+='<path d="M 80 246 L 79 466 M 140 246 L 141 466" stroke="#000" stroke-opacity=".15" stroke-width="1.6"/>';
    s+='<path d="M 82 246 L 81 466 M 142 246 L 143 466" stroke="#fff" stroke-opacity=".12" stroke-width="1.6"/>';
    s+='<path d="M 88 240 q 2 18 -2 34 M 132 240 q -2 18 2 34" stroke="#000" stroke-opacity=".2" stroke-width="1.5" fill="none"/>';
  }
  return s;
}
function hands(){
  return '<path d="'+HL+'" fill="'+SKIN+'"/><path d="'+HR+'" fill="'+SKIN+'"/>'
   +'<path d="M 46 268 q 2 9 -1 15 M 174 268 q -2 9 1 15" stroke="'+SKIND+'" stroke-width="1.4" fill="none" stroke-linecap="round"/>';
}
function top(L,c,id){
  var k=L.parts.top,t=c.top,d=dk(t,.22),cf=dk(t,.16),SH='url(#'+id('sh')+')',s='';
  var long=(k==='crew'||k==='shirt'||k==='jacket'||k==='hoodie');
  var SL=long?[SLL,SLR]:[SSL,SSR];
  if(!long) s+='<path d="'+FAL+'" fill="'+SKIN+'"/><path d="'+FAR+'" fill="'+SKIN+'"/>';
  function sleeves(fill,extra){
    var o='<path d="'+SL[0]+'" fill="'+fill+'"/><path d="'+SL[1]+'" fill="'+fill+'"/>';
    if(extra) o+='<path d="'+SL[0]+'" fill="'+extra+'"/><path d="'+SL[1]+'" fill="'+extra+'"/>';
    o+='<path d="'+SL[0]+'" fill="'+SH+'"/><path d="'+SL[1]+'" fill="'+SH+'"/>';
    o+='<path d="M 74 128 C 68 140 61 160 59 190 M 146 128 C 152 140 159 160 161 190" stroke="'+dk(fill,.25)+'" stroke-opacity=".55" fill="none" stroke-width="1.2"/>';
    return o;
  }
  function cuffs(col){
    return '<path d="M 33 242 L 56 244 L 56 256 L 33 254 Z M 187 242 L 164 244 L 164 256 L 187 254 Z" fill="'+col+'"/>';
  }
  var folds='<path d="M 80 186 q 10 22 5 50 M 140 196 q -8 20 -4 40 M 100 150 q 3 14 -1 28" stroke="#000" stroke-opacity=".1" stroke-width="2" fill="none" stroke-linecap="round"/>';
  if(k==='crew'){
    s+='<path d="'+T+'" fill="'+t+'"/><path d="'+T+'" fill="'+SH+'"/>'+folds;
    s+='<path d="M 54 230 L 166 230 L 167 240 Q 110 248 53 240 Z" fill="'+cf+'"/>';
    s+='<path d="M 62 233 l 0 8 M 72 234 l 0 9 M 82 235 l 0 9 M 92 236 l 0 9 M 102 237 l 0 9 M 112 237 l 0 9 M 122 237 l 0 9 M 132 236 l 0 9 M 142 235 l 0 9 M 152 234 l 0 8" stroke="#000" stroke-opacity=".14" stroke-width="1"/>';
    s+=sleeves(t)+cuffs(cf);
    s+='<path d="M 92 111 Q 110 131 128 111 Z" fill="'+SKIND+'"/>';
    s+='<path d="M 89 108 Q 110 130 131 108 L 132 116 Q 110 142 88 116 Z" fill="'+d+'"/>';
  } else if(k==='tee'){
    s+='<path d="'+T+'" fill="'+t+'"/><path d="'+T+'" fill="'+SH+'"/>'+folds;
    s+='<path d="M 54 236 Q 110 243 166 236" stroke="'+d+'" stroke-opacity=".6" fill="none"/>';
    s+=sleeves(t);
    s+='<path d="M 124 142 h 12" stroke="'+lt(t,.45)+'" stroke-width="2" stroke-linecap="round"/>';
    s+='<path d="M 93 110 Q 110 128 127 110 Z" fill="'+SKIND+'"/>';
    s+='<path d="M 92 109 Q 110 127 128 109 L 128 114 Q 110 133 92 114 Z" fill="'+d+'"/>';
  } else if(k==='shirt'){
    s+='<path d="'+T+'" fill="'+t+'"/><path d="'+T+'" fill="'+SH+'"/>'+folds;
    s+=sleeves(t)+cuffs(dk(t,.1));
    s+='<path d="M 33 249 L 56 250" stroke="'+dk(t,.35)+'" stroke-width="1.2"/><path d="M 187 249 L 164 250" stroke="'+dk(t,.35)+'" stroke-width="1.2"/>';
    s+='<path d="M 98 112 L 110 140 L 122 112 Z" fill="'+SKIND+'"/>';
    s+='<path d="M 92 108 Q 110 100 128 108 L 128 114 Q 110 107 92 114 Z" fill="'+d+'"/>';
    s+='<path d="M 90 108 L 109 114 L 108 140 L 88 124 Z M 130 108 L 111 114 L 112 140 L 132 124 Z" fill="'+lt(t,.08)+'" stroke="'+dk(t,.3)+'" stroke-opacity=".5" stroke-width="1"/>';
    s+='<path d="M 110 140 L 110 240" stroke="'+dk(t,.3)+'" stroke-opacity=".6"/>';
    [152,176,200,224].forEach(function(y){s+='<circle cx="110" cy="'+y+'" r="1.9" fill="'+lt(t,.5)+'"/>';});
    s+='<path d="M 128 152 h 22 v 24 h -22 z" fill="none" stroke="'+dk(t,.3)+'" stroke-opacity=".6"/>';
    /* gafete de prácticas */
    s+='<path d="M 97 116 L 103 178 M 123 116 L 117 178" stroke="#C9A56A" stroke-width="2.6" fill="none"/>';
    s+='<rect x="100" y="178" width="20" height="26" rx="2.5" fill="#F1ECDD" stroke="#8D867A" stroke-width="1"/>';
    s+='<rect x="104" y="183" width="12" height="9" rx="1" fill="#9FB3A8"/><path d="M 104 196 h 12 M 104 200 h 8" stroke="#8D867A" stroke-width="1.2"/>';
  } else if(k==='jersey'){
    s+='<path d="'+T+'" fill="'+t+'"/>';
    s+='<g clip-path="url(#'+id('tc')+')">';
    for(var x=46;x<178;x+=16) s+='<rect x="'+x+'" y="100" width="8.5" height="170" fill="'+c.alt+'"/>';
    s+='</g>';
    s+='<path d="'+T+'" fill="'+SH+'"/>'+folds;
    s+='<path d="'+SL[0]+'" fill="'+SH+'"/><path d="'+SL[1]+'" fill="'+SH+'"/>';
    s+='<path d="M 74 128 C 68 140 63 160 63 184 M 146 128 C 152 140 157 160 157 184" stroke="#000" stroke-opacity=".28" fill="none" stroke-width="1.2"/>';
    s+='<path d="M 80 178 L 140 178 L 147 212 L 73 212 Z" fill="none" stroke="#fff" stroke-opacity=".28" stroke-width="1.4"/>';
    s+='<path d="M 98 112 L 110 138 L 122 112 Z" fill="'+SKIND+'"/>';
    s+='<path d="M 92 108 Q 110 100 128 108 L 128 113 Q 110 106 92 113 Z" fill="'+dk(t,.3)+'"/>';
    s+='<path d="M 90 109 L 108 112 L 107 136 L 88 120 Z M 130 109 L 112 112 L 113 136 L 132 120 Z" fill="'+lt(c.alt,.1)+'"/>';
    s+='<path d="M 54 236 Q 110 243 166 236" stroke="#000" stroke-opacity=".25" fill="none"/>';
  } else if(k==='camp'){
    s+='<path d="'+T+'" fill="'+t+'"/><path d="'+T+'" fill="'+SH+'"/>'+folds;
    s+=sleeves(t);
    s+='<path d="M 54 236 Q 110 243 166 236" stroke="'+d+'" stroke-opacity=".6" fill="none"/>';
    s+='<path d="M 96 112 L 110 148 L 124 112 Z" fill="'+SKIND+'"/>';
    s+='<path d="M 88 110 L 108 112 L 109 148 L 83 127 Z M 132 110 L 112 112 L 111 148 L 137 127 Z" fill="'+lt(t,.1)+'" stroke="'+dk(t,.3)+'" stroke-opacity=".5" stroke-width="1"/>';
    s+='<path d="M 110 148 L 110 240" stroke="'+dk(t,.3)+'" stroke-opacity=".6"/>';
    [162,186,210].forEach(function(y){s+='<circle cx="110" cy="'+y+'" r="1.9" fill="'+lt(t,.45)+'"/>';});
    s+='<path d="M 126 160 h 22 v 22 h -22 z" fill="none" stroke="'+dk(t,.3)+'" stroke-opacity=".6"/>';
  } else if(k==='jacket'){
    var u=c.under,cd='url(#'+id('cd')+')';
    var PL='M 58 118 Q 82 108 94 110 L 102 144 L 100 246 L 54 240 Z';
    var PR='M 162 118 Q 138 108 126 110 L 118 144 L 120 246 L 166 240 Z';
    s+='<path d="'+T+'" fill="'+u+'"/><path d="'+T+'" fill="'+SH+'" opacity=".6"/>';
    s+='<path d="M 96 109 Q 110 127 124 109 Z" fill="'+SKIND+'"/><path d="M 95 108 Q 110 125 125 108 L 125 113 Q 110 130 95 113 Z" fill="'+dk(u,.12)+'"/>';
    s+='<path d="'+PL+'" fill="'+t+'"/><path d="'+PR+'" fill="'+t+'"/>';
    s+='<path d="'+PL+'" fill="'+cd+'"/><path d="'+PR+'" fill="'+cd+'"/>';
    s+='<path d="'+PL+'" fill="'+SH+'"/><path d="'+PR+'" fill="'+SH+'"/>';
    s+=sleeves(t,cd)+cuffs(dk(t,.18));
    s+='<path d="M 64 158 h 26 v 24 h -26 z M 130 158 h 26 v 24 h -26 z" fill="none" stroke="'+dk(t,.4)+'" stroke-opacity=".7" stroke-width="1.2"/>';
    s+='<path d="M 64 164 h 26 M 130 164 h 26" stroke="'+dk(t,.4)+'" stroke-opacity=".5"/>';
    s+='<path d="M 90 106 Q 110 98 130 106 L 130 112 Q 110 104 90 112 Z" fill="'+dk(t,.15)+'"/>';
    s+='<path d="M 86 108 L 100 110 L 102 142 L 84 126 Z M 134 108 L 120 110 L 118 142 L 136 126 Z" fill="'+dk(t,.08)+'"/>';
    s+='<path d="M 86 108 L 100 110 L 102 142 L 84 126 Z M 134 108 L 120 110 L 118 142 L 136 126 Z" fill="'+cd+'"/>';
  } else if(k==='hoodie'){
    s+=topHoodie(L,c,id,t,SH,sleeves,cuffs);
  } else if(k==='polo'){
    s+=topPolo(L,c,id,t,SH,sleeves);
  }
  if(k==='crew'||k==='hoodie') s+='<path d="'+T+' M 95 114 Q 110 128 125 114 Z" fill-rule="evenodd" fill="url(#'+id('kn')+')" opacity=".55"/>';
  if(L.chest && k!=='jacket'){
    var mc=markCol(t);
    s+= k==='polo' ? mark(mc,134,150,.8) : mark(mc,136,150,.85);
    if(k==='hoodie') s+=wordmark(mc,110,222);
  }
  return s;
}
function head(L,c,id){
  var acc=L.parts.acc,s='',HD='url(#'+id('hd')+')',SH='url(#'+id('sh')+')';
  s+='<ellipse cx="110" cy="100" rx="17" ry="7" fill="#000" opacity=".12"/>';
  s+='<ellipse cx="82" cy="67" rx="6" ry="8" fill="'+SKIN+'"/><ellipse cx="138" cy="67" rx="6" ry="8" fill="'+SKIN+'"/>';
  s+='<circle cx="82" cy="75.5" r="1.7" fill="#D9D4C8" stroke="#8D867A" stroke-width=".6"/>';
  s+='<ellipse cx="110" cy="64" rx="28" ry="33" fill="'+SKIN+'"/>';
  s+='<ellipse cx="110" cy="64" rx="28" ry="33" fill="'+HD+'" opacity=".55"/>';
  s+='<path d="M 84 74 Q 90 96 110 97 Q 130 96 136 74 Q 130 90 110 91 Q 90 90 84 74 Z" fill="'+SKIND+'" opacity=".3"/>';
  s+='<ellipse cx="95" cy="77" rx="7" ry="4" fill="#C0705A" opacity=".16"/><ellipse cx="125" cy="77" rx="7" ry="4" fill="#C0705A" opacity=".16"/>';
  s+='<path d="M 91 59 Q 99 55 107 59 M 113 59 Q 121 55 129 59" stroke="'+HAIR+'" stroke-width="2.6" stroke-opacity=".8" fill="none" stroke-linecap="round"/>';
  s+='<ellipse cx="99" cy="66" rx="3.2" ry="2.7" fill="#2A1B14"/><ellipse cx="121" cy="66" rx="3.2" ry="2.7" fill="#2A1B14"/>';
  s+='<circle cx="100" cy="65" r=".9" fill="#fff" opacity=".8"/><circle cx="122" cy="65" r=".9" fill="#fff" opacity=".8"/>';
  s+='<path d="M 110 65 Q 106 75 108 77 Q 110 79 112 77 Q 114 75 110 65" fill="none" stroke="'+SKIND+'" stroke-width="1.5" opacity=".75"/>';
  s+='<path d="M 101 83 Q 110 89 119 83" stroke="#7A3E30" stroke-width="1.9" fill="none" stroke-linecap="round"/>';
  /* pelo ondulado de antes; con gorra o gorro solo asoma a los lados */
  var curls=[[80,62,8],[140,62,8],[82,52,10],[138,52,10],[88,40,12],[100,31,13],[113,28,14],[126,31,13],[137,40,12],[96,43,11],[110,39,12],[124,43,11],[90,49,8],[130,49,8],[104,47,8],[118,47,8]];
  if(acc==='cap') curls=[[81,62,7],[139,62,7],[83,55,7],[137,55,7]];
  if(acc==='beanie') curls=[[80,62,8],[140,62,8],[82,55,8],[138,55,8]];
  curls.forEach(function(q){s+='<circle cx="'+q[0]+'" cy="'+q[1]+'" r="'+q[2]+'" fill="'+HAIR+'"/>';});
  if(!acc||acc==='band'){
    s+='<path d="M 92 36 q 6 -6 12 -1 M 110 30 q 7 -6 13 0 M 124 40 q 6 -5 11 0 M 84 48 q 4 -6 10 -3" stroke="#4A3A32" stroke-width="1.6" fill="none" stroke-linecap="round" opacity=".7"/>';
  }
  if(acc==='cap'){
    var cc=c.acc,cd=dk(cc,.3);
    /* el domo envuelve la cabeza sin cambiar su forma; la visera queda sobre las cejas */
    var DOME='M 82 49 C 79 8 141 8 138 49 Q 110 45 82 49 Z';
    s+='<path d="'+DOME+'" fill="'+cc+'"/>';
    s+='<path d="'+DOME+'" fill="'+SH+'"/>';
    s+='<path d="M 110 12 Q 101 28 99 46 M 110 12 Q 119 28 121 46" stroke="'+cd+'" stroke-opacity=".55" stroke-width="1" fill="none"/>';
    s+='<circle cx="110" cy="12" r="2.4" fill="'+cd+'"/>';
    s+='<circle cx="100" cy="26" r="1.1" fill="'+cd+'"/><circle cx="120" cy="26" r="1.1" fill="'+cd+'"/>';
    s+=mark(c.acc2||lt(cc,.55),110,32,.8,'cap');
    s+='<path d="M 82 46 Q 110 42 138 46 L 138 50 Q 110 46 82 50 Z" fill="'+cd+'"/>';
    s+='<path d="M 79 50 Q 110 64 141 50 Q 110 53 79 50 Z" fill="'+lt(cc,.05)+'"/>';
    s+='<path d="M 79 50 Q 110 64 141 50 Q 110 56 79 50 Z" fill="#000" opacity=".3"/>';
  } else if(acc==='band'){
    s+='<path d="M 81 52 Q 110 41 139 52 L 139 59 Q 110 49 81 59 Z" fill="'+c.acc+'"/>';
    s+='<path d="M 81 52 Q 110 41 139 52 L 139 59 Q 110 49 81 59 Z" fill="'+SH+'"/>';
    s+='<path d="M 104 46 L 116 46 L 116 53 L 104 53 Z" fill="'+c.acc2+'" opacity=".9"/>';
  } else if(acc==='beanie'){
    var bc=c.acc,bd=dk(bc,.3);
    s+='<path d="M 82 48 C 79 6 141 6 138 48 Z" fill="'+bc+'"/>';
    s+='<path d="M 82 48 C 79 6 141 6 138 48 Z" fill="'+SH+'"/>';
    for(var x=94;x<128;x+=5) s+='<path d="M '+x+' 26 L '+x+' 46" stroke="'+bd+'" stroke-opacity=".28" stroke-width="1"/>';
    s+='<path d="M 80 44 Q 110 38 140 44 L 141 55 Q 110 49 79 55 Z" fill="'+dk(bc,.12)+'"/>';
    s+='<path d="M 80 44 Q 110 38 140 44 L 141 55 Q 110 49 79 55 Z" fill="'+SH+'"/>';
    for(var y=0;y<8;y++) s+='<path d="M '+(86+y*8)+' 43 L '+(86+y*8)+' 53" stroke="'+bd+'" stroke-opacity=".35" stroke-width="1.2"/>';
  }
  return s;
}
function rulerSvg(){
  function y(cm){return 496-cm*2.85;}
  var s='<g stroke="currentColor" stroke-opacity=".55" fill="none" stroke-width="1"><path d="M 4 '+y(0)+' L 4 '+y(169)+'"/>';
  for(var cm=0;cm<=160;cm+=10){var major=cm%50===0; s+='<path d="M '+(major?-4:0)+' '+y(cm)+' L 4 '+y(cm)+'"/>';}
  s+='<path d="M -6 '+y(169)+' L 4 '+y(169)+'" stroke-opacity=".9"/></g>';
  [50,100,150].forEach(function(cm){s+='<text x="-8" y="'+(y(cm)+2.5)+'" text-anchor="end" font-size="7" font-family="DM Mono, monospace" fill="currentColor" fill-opacity=".65">'+cm+'</text>';});
  s+='<text x="-10" y="'+(y(169)+3)+'" text-anchor="end" font-size="7.5" font-family="DM Mono, monospace" fill="currentColor" fill-opacity=".9">1.69 m</text>';
  return s;
}
function finish(L,c,id){
  var k=L.parts.top,bt=L.parts.bottom;
  var long=(k==='crew'||k==='shirt'||k==='jacket'||k==='hoodie');
  var body='<path d="'+T+'"/>'+(k==='hoodie'?'<path d="'+HOODB+'"/>':'')+'<path d="'+(long?SLL:SSL)+'"/><path d="'+(long?SLR:SSR)+'"/>';
  var bot='<path d="'+(bt==='shorts'?SHORTP:PANTS)+'"/>';
  var s='<defs><clipPath id="'+id('bd')+'">'+body+bot+'</clipPath>'
    +'<clipPath id="'+id('to')+'"><path d="'+T+'"/>'+(k==='hoodie'?'<path d="'+HOODB+'"/>':'')+'</clipPath>'
    +'<clipPath id="'+id('bp')+'">'+bot+'</clipPath></defs>';
  /* grano de tela y luz suave sobre hombros y pecho */
  s+='<g clip-path="url(#'+id('bd')+')">';
  s+='<rect x="20" y="90" width="180" height="400"  filter="url(#'+id('fb')+')" opacity=".2" style="mix-blend-mode:multiply"/>';
  s+='<ellipse cx="92" cy="146" rx="52" ry="40" fill="url(#'+id('hl')+')"/>';
  s+='<ellipse cx="86" cy="350" rx="20" ry="90" fill="url(#'+id('hl')+')" opacity=".5"/>';
  s+='</g>';
  /* sombra de los brazos sobre el torso */
  s+='<g clip-path="url(#'+id('to')+')" filter="url(#'+id('bl')+')">';
  s+='<path d="M 79 132 C 72 148 67 170 65 238" stroke="#000" stroke-opacity=".24" stroke-width="7" fill="none"/>';
  s+='<path d="M 141 132 C 148 148 153 170 155 238" stroke="#000" stroke-opacity=".24" stroke-width="7" fill="none"/>';
  s+='</g>';
  /* sombra del borde inferior de la prenda sobre el pantalón */
  s+='<g clip-path="url(#'+id('bp')+')" filter="url(#'+id('bl')+')">';
  s+='<path d="M 56 248 Q 110 258 164 248 L 162 262 Q 110 273 58 262 Z" fill="#000" opacity=".26"/>';
  s+='</g>';
  /* sombra del mentón sobre el cuello */
  s+='<path d="M 93 99 Q 110 114 127 99 L 127 111 Q 110 124 93 111 Z" fill="#000" opacity=".2" filter="url(#'+id('bl')+')"/>';
  return s;
}
function figure(L,key,uid,withRuler){
  var c=L.c[key]; MK=L.mk||'ring';
  var id=function(n){return n+'-'+uid;};
  var s='<svg xmlns="http://www.w3.org/2000/svg" viewBox="'+(withRuler?'-40 0 260 510':'0 0 220 510')+'" role="img" aria-label="Look '+L.name+'">';
  s+='<defs>'
   +'<linearGradient id="'+id('sh')+'" x1="0" x2="1" y1="0" y2="0"><stop offset="0" stop-color="#000" stop-opacity=".28"/><stop offset=".24" stop-color="#000" stop-opacity="0"/><stop offset=".7" stop-color="#fff" stop-opacity=".05"/><stop offset="1" stop-color="#000" stop-opacity=".26"/></linearGradient>'
   +'<radialGradient id="'+id('hd')+'" cx=".36" cy=".3" r=".85"><stop offset="0" stop-color="#fff" stop-opacity=".32"/><stop offset=".55" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#000" stop-opacity=".3"/></radialGradient>'
   +'<pattern id="'+id('dn')+'" width="4" height="4" patternUnits="userSpaceOnUse" patternTransform="rotate(28)"><rect width="1" height="4" fill="#fff" opacity=".16"/><rect x="2.4" width=".8" height="4" fill="#000" opacity=".14"/></pattern>'
   +'<pattern id="'+id('kn')+'" width="3.2" height="3.2" patternUnits="userSpaceOnUse"><path d="M 0 0 L 1.6 3.2 L 3.2 0" fill="none" stroke="#000" stroke-opacity=".18" stroke-width=".7"/></pattern>'
   +'<radialGradient id="'+id('gs')+'"><stop offset="0" stop-color="#000" stop-opacity=".34"/><stop offset="1" stop-color="#000" stop-opacity="0"/></radialGradient>'
   +'<pattern id="'+id('cd')+'" width="5" height="5" patternUnits="userSpaceOnUse"><rect width="1.8" height="5" fill="#000" opacity=".26"/></pattern>'
   +'<clipPath id="'+id('tc')+'"><path d="'+T+'"/><path d="'+SSL+'"/><path d="'+SSR+'"/></clipPath>'
   +'<filter id="'+id('fb')+'" x="0" y="0" width="1" height="1"><feTurbulence type="fractalNoise" baseFrequency="1.3" numOctaves="2" seed="4" result="n"/><feColorMatrix in="n" type="matrix" values="0 0 0 0 .08  0 0 0 0 .07  0 0 0 0 .06  1.9 0 0 0 -.65"/></filter>'
   +'<filter id="'+id('bl')+'" x="-20%" y="-20%" width="140%" height="140%"><feGaussianBlur stdDeviation="3"/></filter>'
   +'<radialGradient id="'+id('hl')+'"><stop offset="0" stop-color="#fff" stop-opacity=".26"/><stop offset="1" stop-color="#fff" stop-opacity="0"/></radialGradient>'
   +'</defs>';
  if(withRuler) s+=rulerSvg();
  s+='<ellipse cx="110" cy="498" rx="80" ry="8" fill="url(#'+id('gs')+')"/>';
  s+='<ellipse cx="110" cy="496.5" rx="58" ry="3.6" fill="#000" opacity=".4" filter="url(#'+id('bl')+')"/>';
  s+=shoes(L,c,id)+pants(L,c,id)+hands();
  s+='<path d="M 97 88 L 123 88 L 125 122 Q 110 132 95 122 Z" fill="'+SKIN+'"/><path d="M 97 88 L 123 88 L 123 100 Q 110 106 97 100 Z" fill="'+SKIND+'" opacity=".55"/>';
  s+=top(L,c,id)+finish(L,c,id)+head(L,c,id)+'</svg>';
  return s;
}

/* ---------- estado y vistas ---------- */
var pal='vintage',filter='Todos',cur=0,light='estudio';
try{var sl=localStorage.getItem('dc-light'); if(sl==='rgb'||sl==='estudio') light=sl;}catch(e){}
document.documentElement.setAttribute('data-light',light);
try{var sv=localStorage.getItem('dc-pal'); if(sv && PALS[sv]) pal=sv;}catch(e){}
function $(s){return document.querySelector(s);}
function two(n){return (n<10?'0':'')+n;}
function bgVar(L){return '--bgc:'+L.c[pal].bg;}

function renderChips(){
  var el=$('#chips'); el.innerHTML='';
  FILTERS.forEach(function(f){
    var b=document.createElement('button'); b.type='button'; b.className='chip'; b.textContent=f;
    b.setAttribute('aria-pressed',f===filter?'true':'false');
    b.addEventListener('click',function(){filter=f; renderChips(); renderStrip();});
    el.appendChild(b);
  });
}
function renderStrip(){
  var el=$('#strip'); el.innerHTML=''; var n=0;
  LOOKS.forEach(function(L,i){
    if(filter!=='Todos' && L.tags.indexOf(filter)<0) return;
    n++;
    var a=document.createElement('a'); a.className='card'; a.href='#look-'+(i+1);
    a.innerHTML='<div class="tile" style="'+bgVar(L)+'">'+figure(L,pal,'t'+i,false)+'</div>'
      +'<div class="meta mono"><span>'+two(i+1)+'</span><span>'+L.name+'</span></div>';
    el.appendChild(a);
  });
  $('#count').textContent=n+(n===1?' look':' looks');
}
function renderPalettes(){
  var g=$('#pgrid'); g.innerHTML='';
  Object.keys(PALS).forEach(function(k){
    var P=PALS[k],d=document.createElement('div'); d.className='pbox';
    var sw=P.colors.map(function(c){return '<button type="button" class="sw" data-hex="'+c[1]+'" aria-label="Copiar '+c[0]+' '+c[1]+'"><i style="background:'+c[1]+'"></i><b>'+c[0]+'</b><span>'+c[1]+'</span></button>';}).join('');
    d.innerHTML='<h3>'+P.name+'</h3><p class="note">'+P.note+'</p><div class="swatches">'+sw+'</div>'
      +'<button type="button" class="btn alt" data-use="'+k+'">'+(k===pal?'Paleta en uso':'Probar en los looks')+'</button>';
    g.appendChild(d);
  });
}
var tt;
function toast(msg){var t=$('#toast'); t.textContent=msg; t.hidden=false; clearTimeout(tt); tt=setTimeout(function(){t.hidden=true;},1600);}
$('#pgrid').addEventListener('click',function(e){
  var u=e.target.closest('[data-use]'); if(u){setPal(u.getAttribute('data-use')); return;}
  var s=e.target.closest('.sw'); if(s){
    var hex=s.getAttribute('data-hex');
    try{ navigator.clipboard.writeText(hex).then(function(){toast('Copiado '+hex);},function(){toast(hex);}); }catch(err){toast(hex);}
  }
});
function renderViewer(i,dir){
  cur=i; var L=LOOKS[i], c=L.c[pal];
  var st=$('#stage'); st.setAttribute('style',bgVar(L));
  var f=$('#fig'); f.style.setProperty('--dir',dir||1);
  f.innerHTML=''; void f.offsetWidth; f.innerHTML=figure(L,pal,'v',true);
  var pcs=L.pieces.map(function(p){
    var col=p[1]?c[p[1]]:'#F1ECDD';
    return '<li><i style="background:'+col+'"></i>'+p[0]+'</li>';
  }).join('');
  var dots=LOOKS.map(function(x,j){return '<button type="button" data-go="'+j+'" aria-label="Ir al look '+(j+1)+'"'+(j===i?' aria-current="true"':'')+'></button>';}).join('');
  $('#info').innerHTML='<p class="mono">Look '+two(i+1)+' · '+L.tags.join(' · ')+'</p>'
    +'<h2>'+L.name+'</h2><p class="desc">'+L.desc[pal]+'</p>'
    +'<h3>Piezas</h3><ul class="pieces">'+pcs+'</ul>'
    +'<div class="tags"><span class="stamp">'+(L.own?'En mi closet':'Deseo')+'</span><span class="mono">Modelo: Diego · 1.69 m</span></div>'
    +'<nav class="dots" aria-label="Looks">'+dots+'</nav>';
}
$('#info').addEventListener('click',function(e){var b=e.target.closest('[data-go]'); if(b) go(+b.getAttribute('data-go'));});
function go(j){
  var n=LOOKS.length; j=(j+n)%n;
  var dir=j>cur?1:-1; if(cur===n-1&&j===0)dir=1; if(cur===0&&j===n-1)dir=-1;
  window.__dir=dir; location.hash='look-'+(j+1);
}
$('#prev').addEventListener('click',function(){go(cur-1);});
$('#next').addEventListener('click',function(){go(cur+1);});
var sx=null;
$('#stage').addEventListener('touchstart',function(e){sx=e.touches[0].clientX;},{passive:true});
$('#stage').addEventListener('touchend',function(e){
  if(sx==null) return; var dx=e.changedTouches[0].clientX-sx; sx=null;
  if(Math.abs(dx)>45) go(dx<0?cur+1:cur-1);
},{passive:true});
document.addEventListener('keydown',function(e){
  if($('#viewer').hidden) return;
  if(e.key==='ArrowRight') go(cur+1);
  else if(e.key==='ArrowLeft') go(cur-1);
  else if(e.key==='Escape') location.hash='entrada';
});

function syncSeg(){
  document.querySelectorAll('#palseg button').forEach(function(b){b.setAttribute('aria-pressed',b.getAttribute('data-pal')===pal?'true':'false');});
}
function setPal(k){
  pal=k; try{localStorage.setItem('dc-pal',k);}catch(e){}
  syncSeg(); renderStrip(); renderPalettes();
  if(!$('#viewer').hidden) renderViewer(cur,1);
}
document.querySelectorAll('#palseg button').forEach(function(b){
  b.addEventListener('click',function(){setPal(b.getAttribute('data-pal'));});
});
function syncLight(){
  document.querySelectorAll('#lightseg button').forEach(function(b){b.setAttribute('aria-pressed',b.getAttribute('data-light')===light?'true':'false');});
}
function setLight(k){
  light=k; try{localStorage.setItem('dc-light',k);}catch(e){}
  document.documentElement.setAttribute('data-light',k); syncLight();
}
document.querySelectorAll('#lightseg button').forEach(function(b){
  b.addEventListener('click',function(){setLight(b.getAttribute('data-light'));});
});
syncLight();

function route(){
  var h=location.hash.slice(1), m=/^look-(\d+)$/.exec(h);
  if(m && LOOKS[+m[1]-1]){
    $('#home').hidden=true; $('#viewer').hidden=false;
    renderViewer(+m[1]-1, window.__dir||1); window.__dir=1;
    window.scrollTo(0,0);
    $('#count').textContent=(+m[1])+' / '+LOOKS.length;
  } else {
    $('#viewer').hidden=true; $('#home').hidden=false;
    renderStrip();
    if(h==='paletas'){var p=document.getElementById('paletas'); if(p) p.scrollIntoView();}
    else window.scrollTo(0,0);
  }
}
window.addEventListener('hashchange',route);
renderChips(); renderPalettes(); syncSeg(); route();
})();
</script>
</body>
</html>
