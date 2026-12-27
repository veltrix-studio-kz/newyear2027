<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>С Новым 2027 годом! Письмо от Тайного Санты</title>
<meta name="claude:search" content="Новогоднее поздравление в стиле Secret Santa: зимняя ночь, пролёт саней Санты с оленями, снег и гирлянды. Посетитель пишет пожелание и получает праздничную открытку.">
<link href="https://fonts.googleapis.com/css2?family=Balsamiq+Sans:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--night:#071027;--wine:#64112b;--gold:#dcb56a;--light:#fbe9b7;--snow:#f7f1e8;--ink:#2b1620;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{background:var(--night);color:var(--snow);font:400 16px/1.7 "Balsamiq Sans",system-ui,sans-serif;overflow-x:hidden}
.sky{position:fixed;inset:0;overflow:hidden;background:radial-gradient(90% 60% at 50% 108%,#7a1b3acc,transparent 70%),radial-gradient(70% 60% at 80% 10%,#1d3b78aa,transparent),linear-gradient(#030718,#0b1738 60%,#1a1b45)}
.layer{position:absolute;inset:-20px;transition:transform .8s cubic-bezier(.2,.7,.2,1);pointer-events:none}
.layer svg{display:block;width:100%;height:100%}
.moon{position:absolute;right:11%;top:13%;width:clamp(90px,15vw,210px);aspect-ratio:1;border-radius:50%;background:radial-gradient(circle at 62% 38%,#d8c8a455 0 9%,transparent 10%),radial-gradient(circle at 38% 64%,#d8c8a444 0 14%,transparent 15%),radial-gradient(circle at 40% 36%,#fffaf0,#eddcb4 75%);box-shadow:0 0 50px #fbe9b788,0 0 160px #fbe9b744}
.aurora{position:absolute;inset:-10% -30% 40%;background:linear-gradient(100deg,transparent 25%,#4a7fd033 45%,#dcb56a1c 56%,transparent 70%);filter:blur(40px);animation:aur 14s ease-in-out infinite alternate}
@keyframes aur{to{transform:translateX(14%) skewX(-12deg)}}
canvas{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:3}
#sleigh{position:fixed;left:0;top:0;width:min(760px,92vw);z-index:2;opacity:0;pointer-events:none;will-change:transform;filter:drop-shadow(0 0 14px #fbe9b7aa)}
.leg{animation:run .7s ease-in-out infinite alternate;transform-box:fill-box;transform-origin:50% 0}
.leg.b{animation-delay:-.7s}
@keyframes run{from{transform:rotate(30deg)}to{transform:rotate(-30deg)}}
.garland{position:fixed;left:0;top:0;width:100%;height:110px;z-index:4;pointer-events:none;opacity:0;transform:translateY(-40px);transition:1.6s}
.bulb{animation:tw 2.8s ease-in-out infinite}
@keyframes tw{50%{opacity:.4}}
main{position:relative;z-index:5;min-height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:100px 20px 90px}
.r{opacity:0;transform:translateY(34px);filter:blur(12px);visibility:hidden;transition:opacity 1.4s,transform 1.4s cubic-bezier(.16,1,.3,1),filter 1.4s,visibility 0s}
.ready .r{opacity:1;transform:none;filter:none;visibility:visible;transition-delay:var(--d,0s)}
.ready .garland{opacity:1;transform:none}
h1{font-family:"Balsamiq Sans",cursive;font-weight:700;line-height:.95;filter:drop-shadow(0 8px 30px #000a)}
h1 span{display:block}
h1 .a{font:700 clamp(2.6rem,7vw,6rem)/1 "Balsamiq Sans",cursive;color:var(--snow)}
h1 .g{font-size:clamp(3.6rem,13.5vw,11.5rem);white-space:nowrap;padding:0 .08em .08em;background:linear-gradient(105deg,#a9782f 10%,#f8e3a6 30%,#c99a4a 45%,#fffbe8 52%,#c99a4a 62%,#f1d593 90%) 0 0/250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 7s ease-in-out infinite alternate}
@keyframes shine{to{background-position:100% 0}}
h1.r{filter:drop-shadow(0 8px 30px #0000) blur(12px)}
.ready h1.r{filter:drop-shadow(0 8px 30px #000a) blur(0)}
.lead{max-width:600px;margin:22px auto 34px;font-size:clamp(.98rem,1.6vw,1.12rem);text-shadow:0 2px 12px #030718,0 0 24px #030718}
.sign{display:block;margin-top:10px;font:700 1.5rem "Balsamiq Sans",cursive;color:var(--light)}
button{font:600 1rem "Balsamiq Sans",system-ui,sans-serif;cursor:pointer;color:var(--snow);background:none;border:0}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
.cta{position:relative;isolation:isolate;overflow:hidden;padding:19px 46px;border-radius:60px;background:linear-gradient(#8a1d3c,#4c0a1f);box-shadow:0 0 0 1px var(--gold),0 0 0 6px #dcb56a22,0 18px 45px #64112baa;transition:transform .4s cubic-bezier(.2,1.6,.4,1),box-shadow .4s}
.cta::before{content:"";position:absolute;z-index:-1;top:0;bottom:0;left:-60%;width:40%;background:linear-gradient(90deg,transparent,#fbe9b788,transparent);transform:skewX(-20deg);transition:left .8s}
.cta:hover{transform:translateY(-4px) scale(1.03);box-shadow:0 0 0 1px var(--light),0 0 0 10px #dcb56a1c,0 0 55px #dcb56a88}
.cta:hover::before{left:130%}
.link{display:block;margin:20px auto 0;padding:9px 22px;font-size:.9rem;border-radius:30px;background:#ffffff0d;border:1px solid #fbe9b733;backdrop-filter:blur(10px);transition:.3s}
.link:hover{background:#dcb56a26;border-color:var(--gold)}
#skip{position:fixed;z-index:6;right:20px;bottom:calc(20px + env(safe-area-inset-bottom,0px))}
.ready #skip{display:none}
dialog{margin:auto;border:0;background:none;color:var(--ink);width:min(820px,94vw);max-height:92dvh;overflow:auto;padding:14px;perspective:1400px}
dialog::backdrop{background:#030718cc;backdrop-filter:blur(9px)}
.card{position:relative;background:radial-gradient(circle at 20% 0,#fffdf8,#f1e4cc);border-radius:8px;padding:clamp(24px,5vw,44px);box-shadow:0 35px 90px #000b,0 0 60px #dcb56a44;animation:in .9s cubic-bezier(.16,1,.3,1)}
.card::before{content:"";position:absolute;inset:10px;border:1px solid var(--gold);outline:3px double #dcb56a88;outline-offset:-7px;pointer-events:none}
@keyframes in{from{opacity:0;transform:rotateY(-80deg) translateY(60px) scale(.8)}}
h2{font:700 clamp(2rem,5vw,2.8rem)/1.05 "Balsamiq Sans",cursive;color:var(--wine)}
.x{position:absolute;z-index:2;right:18px;top:16px;color:var(--wine);font-size:1.8rem;width:40px;height:40px;border-radius:50%;transition:.4s}
.x:hover{transform:rotate(90deg);background:#64112b14}
form{position:relative;display:grid;grid-template-columns:1.35fr 1fr;gap:36px}
.side{border-left:1px solid #dcb56a;padding-left:30px;display:flex;flex-direction:column;justify-content:space-between;align-items:flex-start;gap:20px}
.stamp{align-self:flex-end;margin-top:18px;width:92px;padding:6px;border:3px dotted var(--gold);background:var(--wine);transform:rotate(5deg)}
label{display:block;margin-top:18px;font-size:.85rem;color:#76515c}
input,textarea{width:100%;background:transparent;border:0;border-bottom:1px solid #a9834f;color:var(--ink);font:500 1.45rem/36px "Balsamiq Sans",cursive;padding:2px 0}
textarea{height:146px;resize:none;border:0;background:repeating-linear-gradient(transparent 0 35px,#a9834f88 35px 36px);background-attachment:local}
.side .cta{width:100%;padding:16px 12px}
#result{text-align:center;overflow:hidden}
#result p{font:700 clamp(1.4rem,3.5vw,2rem)/1.45 "Balsamiq Sans",cursive;margin:22px auto;max-width:560px;white-space:pre-wrap;overflow-wrap:anywhere}
.seal{display:grid;place-items:center;width:86px;height:86px;margin:0 auto 18px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#a9284b,#4c0a1f);box-shadow:0 0 0 5px #7b1833,0 8px 18px #0005;color:var(--light);font:700 1.7rem "Balsamiq Sans",serif;animation:stamp .7s .65s both cubic-bezier(.2,1.5,.4,1)}
@keyframes stamp{from{opacity:0;transform:scale(2.6) rotate(-30deg)}}
.spark{position:absolute;left:50%;top:80px;width:8px;height:8px;background:var(--gold);clip-path:polygon(50% 0,62% 38%,100% 50%,62% 62%,50% 100%,38% 62%,0 50%,38% 38%);animation:pop 1.6s .7s both ease-out;pointer-events:none}
@keyframes pop{0%{opacity:0;transform:none}15%{opacity:1}to{opacity:0;transform:translate(var(--x),var(--y)) rotate(200deg) scale(2)}}
#list article{position:relative;border-top:1px solid #dcb56a;padding:16px 0;margin-top:16px;overflow-wrap:anywhere;white-space:pre-wrap}
#list b{display:block;font:700 1.4rem "Balsamiq Sans",serif;color:var(--wine)}
#list button{color:var(--wine);text-decoration:underline;font-size:.8rem;margin-top:6px}
[hidden]{display:none!important}
@media(max-width:640px){form{grid-template-columns:1fr;gap:8px}.side{border:0;padding:0}.stamp{display:none}.moon{top:12%;right:6%}.cta{padding:17px 34px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition-duration:.01s!important;transition-delay:0s!important}}
/* мультяшный стиль */
.sky{background:radial-gradient(80% 50% at 50% 105%,#ff8fb1aa,transparent),linear-gradient(#1b1464,#3349c4 60%,#6fa8ff)}
.moon{background:#ffe27a;border:6px solid #241640;box-shadow:0 0 0 18px #ffe27a33,0 0 0 40px #ffe27a1a}
.moon svg{position:absolute;inset:0}
h1{font-weight:700}
h1 .a{color:#fff;-webkit-text-stroke:10px #241640;paint-order:stroke fill}
h1 .g{background:none;animation:boing 3s ease-in-out infinite;color:#ffd33d;-webkit-text-fill-color:#ffd33d;-webkit-text-stroke:14px #241640;paint-order:stroke fill;line-height:1.1;font-size:clamp(3rem,11vw,9.5rem)}
h1.r,.ready h1.r{filter:none}
@keyframes boing{50%{transform:translateY(-10px) rotate(-1.5deg)}}
.lead{background:#fff;color:#241640;border:4px solid #241640;border-radius:30px;padding:18px 26px;box-shadow:0 8px 0 #241640;text-shadow:none}
.sign{color:#d62950}
.cta{background:#ff4668;border:4px solid #241640;box-shadow:0 8px 0 #241640;font-size:1.15rem;font-weight:700}
.cta:hover{transform:translateY(-4px) rotate(-2deg);box-shadow:0 12px 0 #241640}
.cta:active{transform:translateY(6px);box-shadow:0 2px 0 #241640}
.link{background:#fff;color:#241640;border:3px solid #241640;box-shadow:0 4px 0 #241640}
.link:hover{background:#ffd33d;border-color:#241640}
.card{border:5px solid #241640;border-radius:32px;background:#fffaf0;box-shadow:0 12px 0 #241640}
.card::before{inset:9px;border:3px dashed #ff4668;border-radius:22px;outline:0}
#sleigh{filter:drop-shadow(0 0 10px #fff8)}
#sleigh [fill]:not([fill=none]){stroke:#241640;stroke-width:4;stroke-linejoin:round;paint-order:stroke fill}
main{padding:80px 16px 16px}
.lead{margin:12px auto 22px;line-height:1.5}
.link{margin-top:16px}
h1 .g{font-size:clamp(2.8rem,min(11vw,17vh),9.5rem)}
h1 .a{font-size:clamp(2.2rem,min(7vw,10vh),6rem)}
#bubble{margin:10px auto 0;max-width:520px;min-height:3.4em;font-size:1rem;background:#241640e6;border-radius:22px;padding:8px 18px;line-height:1.4}
.link{display:inline-block;margin:16px 6px 0}
#open{display:block;margin:0 auto}
#page{white-space:nowrap;font-size:.85rem}
#skip{margin:0}
#news{background:#ffd33d}
#story{text-align:center}
#face{width:112px;height:112px;animation:boing 2.5s ease-in-out infinite}
#story h2{margin:8px 0 14px;font-size:clamp(1.5rem,4vw,2.2rem)}
#tale{min-height:10.5em;background:#fff;border:4px solid #241640;border-radius:26px;padding:16px 20px;text-align:left;cursor:pointer}
.nav{position:relative;display:flex;justify-content:space-between;align-items:center;margin-top:20px;gap:8px}
.nav .cta{padding:8px 14px;font-size:1rem}
.cta:disabled{opacity:.35;pointer-events:none}
html,body{height:auto;min-height:100%}
html{scroll-behavior:smooth}
body{overflow-x:clip}
.garland{position:absolute}
main{min-height:100vh;min-height:100svh;padding-bottom:64px}
#down{position:absolute;bottom:12px;left:50%;translate:-50% 0;color:#241640;background:#fff;border:3px solid #241640;border-radius:30px;padding:4px 16px;font-size:.85rem;text-decoration:none;white-space:nowrap}
.more{position:relative;z-index:5;max-width:860px;margin:0 auto;padding:56px 18px;opacity:0;visibility:hidden;transition:opacity 1s}
.ready .more{opacity:1;visibility:visible}
.more h2{text-align:center;color:#ffd33d;-webkit-text-stroke:8px #241640;paint-order:stroke fill;margin-bottom:28px;font-size:clamp(2rem,6vw,3.2rem)}
.tile{background:#fffaf0;color:#241640;border:4px solid #241640;border-radius:28px;box-shadow:0 8px 0 #241640;padding:18px 22px;margin-bottom:26px;width:min(620px,100%);overflow-wrap:anywhere;white-space:pre-wrap;transition:transform .7s cubic-bezier(.2,1.4,.4,1),opacity .6s}
.tile:nth-child(even){margin-left:auto}
.tile b{display:block;font-size:1.3rem;color:#d62950}
.tile.off{opacity:0;transform:translateY(50px) rotate(2deg)}
#wall{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:24px;margin-bottom:28px}
#wall .tile{margin:0;width:auto}
.center{text-align:center}
.center .link{margin-top:24px}
@media(max-height:820px){#bubble{display:none}main{padding-top:64px}}
.box{margin:0 auto;white-space:normal;color-scheme:light}
.box:nth-child(even){margin:0 auto}
#planForm{display:flex;flex-wrap:wrap;gap:14px;align-items:center}
#planForm input{flex:1 1 180px;min-width:0;width:100%}
#planForm .cta{padding:10px 24px;font-size:1rem}
#left{margin:18px 0 8px;font-weight:700}
#bar{width:100%;height:16px;accent-color:#22a06b}
#todo{list-style:none}
#todo li{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:2px dashed #dcb56a}
#todo label{display:flex;flex:1;min-width:0;align-items:center;gap:12px;margin:0;font-size:1rem;color:#241640;cursor:pointer}
#todo input{width:22px;height:22px;flex:none;accent-color:#22a06b}
#todo input:checked+span{text-decoration:line-through;opacity:.55}
#todo button{color:#d62950;font-size:1.6rem;width:36px;height:36px;flex:none}
#letter{padding-bottom:80px}
#letter .box{font-size:clamp(1.15rem,3vw,1.4rem);line-height:1.6;padding:28px 24px}
#letter p+p{margin-top:14px}
</style>
</head>
<body>
<div class="sky" aria-hidden="true">
  <div class="aurora"></div>
  <div class="layer" data-p="8"><div class="moon"><svg viewBox="0 0 100 100" fill="none" stroke="#241640" stroke-width="3.5" stroke-linecap="round"><path d="M24 46q8 7 16 0M60 46q8 7 16 0M38 66q12 11 24 0"/><g fill="#ff8fa8" stroke="none"><circle cx="24" cy="62" r="7"/><circle cx="76" cy="62" r="7"/></g></svg></div></div>
  <div class="layer" data-p="14"><svg id="far"></svg></div>
  <div class="layer" data-p="26"><svg id="mid"></svg></div>
  <div class="layer" data-p="42"><svg id="near"></svg></div>
</div>

<svg id="sleigh" viewBox="0 0 660 200" aria-hidden="true">
  <defs>
    <g id="deer">
      <g stroke="#6d432c" stroke-width="7" stroke-linecap="round" fill="none">
        <path class="leg" d="M22 112l-8 24 5 24"/><path class="leg b" d="M36 114l5 24-6 23"/>
        <path class="leg b" d="M78 112l-6 24 8 22"/><path class="leg" d="M92 108l13 21 2 25"/>
      </g>
      <path fill="#9a6440" d="M8 95q8-24 40-16l36 2 16-36q5-14 20-9l20 14q6 10-6 11l-18-3-11 37q-7 24-35 23l-42-2Q8 114 8 95Z"/>
      <path fill="#f1dfc4" d="M8 92l-10-9 18 1zM99 58q-7 28-18 36 20 2 24-36z"/>
      <path fill="none" stroke="#e8c98a" stroke-width="4" stroke-linecap="round" d="M112 37Q98 22 103 2m0 18L90 10m24 26q8-20 26-25m-18 12l-1-18"/>
      <path fill="none" stroke="#dcb56a" stroke-width="6" d="M95 66q8 10 19 8"/>
      <circle cx="119" cy="42" r="8" fill="#fff"/><circle cx="121" cy="43" r="4" style="fill:#241640"/><circle cx="123" cy="41" r="1.5" style="fill:#fff;stroke:none"/>
    </g>
  </defs>
  <path fill="none" stroke="#dcb56a" stroke-width="2" d="M150 108Q270 150 322 111T440 108T556 108"/>
  <use href="#deer" x="270" y="22"/><use href="#deer" x="388" y="10"/><use href="#deer" x="506" y="20"/>
  <circle cx="640" cy="68" r="6" fill="#ff4d4d"/>
  <path fill="#4f3420" d="M38 108q-24-52 18-62 30-4 34 36l-6 30z"/>
  <path stroke="#dcb56a" stroke-width="5" fill="none" d="M55 49l12-16m-12 16l-13-12"/>
  <path fill="#b51f3f" d="M92 118q-6-58 28-60t34 58z"/>
  <path stroke="#b51f3f" stroke-width="15" stroke-linecap="round" d="M128 80l30 22"/>
  <circle cx="126" cy="50" r="17" fill="#f0bd9c"/>
  <path fill="#fff" d="M111 53q16 9 34-1-1 34-22 34-15-8-12-33z"/>
  <path fill="#b51f3f" d="M108 42q10-35 45-20l-30-1 22 22z"/>
  <path stroke="#fff" stroke-width="9" stroke-linecap="round" d="M110 40q17-9 34 0"/>
  <circle cx="153" cy="23" r="7" fill="#fff"/><circle cx="133" cy="46" r="4" style="fill:#241640"/><circle cx="121" cy="55" r="5" style="fill:#ff7b8f;stroke:none"/>
  <path fill="#7b1431" stroke="#dcb56a" stroke-width="4" d="M20 88q28 26 66 8 30-6 68 8 22 4 30-24 16 60-26 78H58Q24 148 20 88Z"/>
  <path fill="none" stroke="#dcb56a" stroke-width="3" d="M52 126q26 24 52 2t46-2"/>
  <path fill="none" stroke="#f3d992" stroke-width="7" stroke-linecap="round" d="M18 180h160q38-2 32-34-20-6-20 13M64 158v22m88-22v22"/>
</svg>

<canvas id="fx" aria-hidden="true"></canvas>
<svg class="garland" id="garland" aria-hidden="true"></svg>

<main>
  <h1 class="r"><span class="a">С Новым</span> <span class="g">2027 годом!</span></h1>
  <p class="lead r" style="--d:.35s">Пусть в эту ночь всё задуманное станет чуточку ближе. Пусть дома будет тепло, за столом шумно, а рядом окажутся те, с кем хорошо даже молчать. И пусть новый год удивляет вас только по-доброму.<span class="sign">Ваш Тайный Санта</span></p>
  <div class="r" style="--d:.7s">
    <button class="cta" id="open">Оставить пожелание</button>
    <button class="link" id="news">Санта расскажет об итогах года</button>
    <button class="link" id="saved"></button>
    <p id="bubble"></p>
  </div>
  <a class="r" id="down" href="#past" style="--d:1s">Листайте вниз ↓</a>
</main>
<section class="more" id="past"><h2>Итоги 2026 года</h2><div id="old"></div></section>
<section class="more" id="future"><h2>Что ждёт в 2027</h2><div id="new"></div></section>
<section class="more" id="plans"><h2>Мои планы на 2027</h2>
  <div class="tile box">
    <form id="planForm"><input id="plan" required maxlength="120" aria-label="Новый план" placeholder="Что хочу сделать…"><button class="cta">Записать</button></form>
    <p id="left" role="status"></p>
    <progress id="bar" max="1" value="0" aria-label="Выполнено"></progress>
    <ul id="todo"></ul>
  </div>
</section>
<section class="more center" id="wishes"><h2>Пожелания под ёлкой</h2><div id="wall"></div>
  <button class="cta" id="open2">Оставить пожелание</button></section>
<section class="more center" id="letter">
  <div class="tile box">
    <p>Главное — быть лучше, чем вчера.</p>
    <p>Не спеши и не сравнивай себя с другими. Один маленький шаг сегодня — это уже победа.</p>
    <p>Если что-то не получится с первого раза, попробуй ещё. У тебя всё впереди.</p>
    <p>Терпения и одних успехов в 2027 году!</p>
  </div>
  <a class="link" href="#" id="up">Наверх</a>
</section>
<button class="link" id="skip">Пропустить полёт</button>

<dialog id="dlg" aria-label="Праздничная открытка">
  <div class="card" id="write">
    <button class="x" data-close aria-label="Закрыть">×</button>
    <form id="form">
      <div>
        <h2>Открытка под ёлку</h2>
        <label for="name">От кого</label>
        <input id="name" required maxlength="40" autocomplete="name" placeholder="Ваше имя">
        <label for="wish">Новогоднее пожелание</label>
        <textarea id="wish" required maxlength="280" placeholder="Пусть в новом году…"></textarea>
      </div>
      <div class="side">
        <svg class="stamp" viewBox="0 0 60 70" fill="#f3d992"><path d="M30 8l13 19h-6l12 17h-7l12 16H6l12-16h-7l12-17h-6z"/><path d="M27 60h6v8h-6z"/></svg>
        <span style="font:700 1.35rem/1.4 'Balsamiq Sans',serif">Кому: всем, кто верит в чудеса.<br>Куда: прямо в новый 2027 год.</span>
        <button class="cta">Отправить пожелание</button>
      </div>
    </form>
  </div>
  <div class="card" id="result" hidden>
    <button class="x" data-close aria-label="Закрыть">×</button>
    <div class="seal">27</div>
    <h2>Пожелание под ёлкой</h2>
    <p id="rText"></p>
    <b id="rName" style="display:block;color:var(--wine);margin-bottom:22px;overflow-wrap:anywhere"></b>
    <small id="note" style="display:block;margin-bottom:16px"></small>
    <button class="cta" id="again">Написать ещё одно</button>
  </div>
  <div class="card" id="story" hidden>
    <button class="x" data-close aria-label="Закрыть">×</button>
    <svg id="face" viewBox="0 0 100 100" stroke="#241640" stroke-width="3" stroke-linejoin="round" aria-hidden="true"></svg>
    <h2 id="topic"></h2>
    <p id="tale" aria-live="polite"></p>
    <div class="nav"><button class="cta" id="prev">Назад</button><span id="page"></span><button class="cta" id="nextBtn">Дальше</button></div>
  </div>
  <div class="card" id="list" hidden>
    <button class="x" data-close aria-label="Закрыть">×</button>
    <h2>Пожелания под ёлкой</h2>
    <div id="items"></div>
  </div>
</dialog>

<script>
const $=id=>document.getElementById(id), calm=matchMedia('(prefers-reduced-motion: reduce)').matches;
let W,H,seed;
const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;

/* Пейзаж и гирлянда */
function fir(x,y,h,color){
  let l=[],r=[];
  for(let i=1;i<=6;i++){const w=h*.04*i+h*.02,yy=y-h+h*i/6.4;
    l.push(`${x-w},${yy}`,`${x-w*.4},${yy-h*.035}`);r.unshift(`${x+w*.4},${yy-h*.035}`,`${x+w},${yy}`)}
  const balls=h>110?[[-.08,.55,'#ff4668'],[.1,.35,'#ffd33d'],[-.13,.2,'#6fe0ff']].map(([dx,dy,k])=>`<circle cx="${x+h*dx}" cy="${y-h*dy}" r="${h*.035}" fill="${k}" stroke="#241640" stroke-width="3"/>`).join(''):'';
  return `<polygon stroke="#241640" stroke-width="3" stroke-linejoin="round" fill="${color}" points="${x},${y-h} ${l.join(' ')} ${x},${y} ${r.join(' ')}"/>`+balls;
}
function scene(){
  seed=2027;const w=W+40,h=H+40;
  [['far','#2f6f8f','#9db8f5',.8,.10],['mid','#1f8a62','#c9dcff',.88,.17],['near','#22a06b','#ffffff',.96,.30]].forEach(([id,tree,snow,base,size],n)=>{
    const y=h*base, hill=`M0 ${y}Q${w*.25} ${y-h*.07} ${w*.5} ${y}T${w} ${y-h*.02}V${h}H0Z`;
    let s='';
    for(let x=0;x<w+40;x+=22+rnd()*(n==2?50:30)){
      if(n==2&&x>w*.2&&x<w*.8)continue;
      s+=fir(x,y+18,h*size*(.45+rnd()*.65),tree);
    }
    if(n==1){const cx=w*(W<640?.72:.8),cy=y-h*.035;
      s+=`<g transform="translate(${cx} ${cy})"><circle r="60" fill="#ffb95522"/><path fill="#2a1024" d="M-30 30V-4L0-28 30-4V30z"/><path fill="#e8edf8" d="M-38-1L0-34 38-1 33 4 0-24-33 4z"/><path fill="#ffd276" d="M-18 4h13v13h-13zM7 4h13v13H7z"/></g>`}
    if(n==2){const man=(mx,k)=>`<g transform="translate(${mx} ${h*.95}) scale(${k})" stroke="#241640" stroke-width="4" fill="#fff"><circle cy="-30" r="36"/><circle cy="-83" r="25"/><path fill="#ff4668" d="M-24-68q24 12 48 0v11q-24 12-48 0zM-18-102h36l-5-30h-26z"/><g stroke="none" fill="#241640"><circle cx="-8" cy="-88" r="3.5"/><circle cx="9" cy="-88" r="3.5"/><circle cy="-38" r="4"/><circle cy="-22" r="4"/></g><path fill="#ff9f2e" d="M0-82l24 5-24 5z"/></g>`;
      s+=`<path d="${hill}" fill="${snow}"/>`+man(w*.11,W<640?.6:1)+man(w*.91,W<640?.45:.75)}
    else s+=`<path d="${hill}" fill="${snow}" opacity="${n==2?.95:1}"/>`;
    $(id).setAttribute('viewBox',`0 0 ${w} ${h}`);$(id).innerHTML=s;
  });
  const span=W/Math.max(2,Math.round(W/360));let g='';
  for(let x=0;x<W;x+=span){
    g+=`<path d="M${x} 4Q${x+span/2} 86 ${x+span} 4" fill="none" stroke="#1d4a3a" stroke-width="3"/>`;
    for(let i=1;i<8;i++){const t=i/8,bx=x+span*t,by=4+164*t*(1-t),c=['#ffd77a','#e8486a','#fff4d6'][i%3];
      g+=`<g class="bulb" style="animation-delay:${-i*.37}s"><circle cx="${bx}" cy="${by+10}" r="13" fill="${c}" opacity=".18"/><ellipse cx="${bx}" cy="${by+9}" rx="4" ry="7" fill="${c}"/></g>`}
  }
  $('garland').innerHTML=g;
}

/* Снег, звёзды и золотой след */
const cv=$('fx'),c=cv.getContext('2d');
let flakes=[],stars=[],trail=[];
const dot=document.createElement('canvas');dot.width=dot.height=32;
{const d=dot.getContext('2d'),g=d.createRadialGradient(16,16,0,16,16,16);g.addColorStop(0,'#fff');g.addColorStop(1,'#fff0');d.fillStyle=g;d.fillRect(0,0,32,32)}
/* 4 формы кристаллов: [расстояние по лучу, длина веточки] */
const shapes=[[[14,10],[23,7]],[[18,12]],[[10,6],[18,9],[25,5]],[[25,8]]].map((br,n)=>{
  const k=document.createElement('canvas');k.width=k.height=64;const d=k.getContext('2d');
  d.translate(32,32);d.strokeStyle='#fff';d.lineWidth=3.5;d.lineCap='round';
  for(let i=0;i<6;i++){d.beginPath();d.moveTo(0,0);d.lineTo(0,-29);
    for(const [y,l] of br){d.moveTo(-l*.8,-y-l*.6);d.lineTo(0,-y);d.lineTo(l*.8,-y-l*.6)}
    d.stroke();d.rotate(Math.PI/3)}
  if(n%2){d.beginPath();for(let i=0;i<6;i++)d.lineTo(9*Math.cos(i*Math.PI/3),9*Math.sin(i*Math.PI/3));d.closePath();d.stroke()}
  return k;
});
function resize(){
  const width=innerWidth,changed=width!==W;
  W=width;H=innerHeight;const k=Math.min(devicePixelRatio,2);
  cv.width=W*k;cv.height=H*k;c.setTransform(k,0,0,k,0,0);
  scene();
  if(changed){
    flakes=Array.from({length:Math.min(110,W/12+35)},()=>{const z=Math.random()**2;return{x:Math.random()*W,y:Math.random()*H,z,s:8+z*24,p:Math.random()*6,k:Math.random()*4|0,v:(Math.random()-.5)*.02}});
    stars=Array.from({length:110},()=>({x:Math.random()*W,y:Math.random()*H*.6,s:Math.random()*1.5+.3,p:Math.random()*6}));
  }
}

/* Полёт саней */
const santa=$('sleigh'),DUR=6500;
let start=null,small=false,next=0;
const bez=(t,a,b,d,e)=>{const u=1-t;return u*u*u*a+3*u*u*t*b+3*u*t*t*d+t*t*t*e};
function reveal(){document.body.classList.add('ready')}
function fly(now){
  if(start===null)return;
  let t=(now-start)/(small?11000:DUR);
  if(t>=1){start=null;santa.style.opacity=0;next=now+14000;reveal();return}
  const e=small?t:t*t*(3-2*t)*.5+t*.5;
  const pos=q=>small?[bez(q,-.3,.25,.65,1.3)*W,bez(q,.3,.12,.3,.14)*H]:[bez(q,.06,.3,.6,1.55)*W,bez(q,.5,.12,.8,.18)*H];
  const [x,y]=pos(e),[x2,y2]=pos(e+.01);
  const s=small?.28:.08+1.15*e*e+.15*e, a=Math.atan2(y2-y,x2-x)*.55;
  const w=parseFloat(getComputedStyle(santa).width), h=w*200/660;
  santa.style.opacity=Math.min(1,t*7)*(small?.75:1);
  santa.style.transform=`translate(${x-w/2}px,${y-h/2}px) rotate(${a}rad) scale(${s})`;
  for(let i=0;i<(small?1:6);i++){
    const back=-w*s*(.32+Math.random()*.1),down=h*s*.35;
    trail.push({x:x+back*Math.cos(a)-down*Math.sin(a),y:y+back*Math.sin(a)+down*Math.cos(a),vx:(Math.random()-.5)*.8,vy:Math.random()*.7-.2,l:1,s:(3+Math.random()*9)*Math.min(1,s+.25)});
  }
  if(!small&&t>.78)reveal();
}
function frame(now){
  c.clearRect(0,0,W,H);
  c.fillStyle='#fff6de';
  for(const s of stars){c.globalAlpha=.35+.35*Math.sin(now/900+s.p);c.fillRect(s.x,s.y,s.s,s.s)}
  fly(now);
  if(start===null&&next&&now>next){small=true;start=now}
  c.globalCompositeOperation='lighter';c.fillStyle='#ffd477';
  trail=trail.filter(p=>p.l>0);
  for(const p of trail){p.x+=p.vx;p.y+=p.vy;p.l-=.011;if(p.l<=0)continue;c.globalAlpha=p.l;
    c.beginPath();c.arc(p.x,p.y,p.s*p.l*.28,0,7);c.fill();
    c.globalAlpha*=.25;c.drawImage(dot,p.x-p.s,p.y-p.s,p.s*2,p.s*2)}
  c.globalCompositeOperation='source-over';
  for(const f of flakes){
    f.y+=.25+f.z*1.4;f.x+=Math.sin(now/1400+f.p)*(.15+f.z*.5);
    if(f.y>H+12){f.y=-12;f.x=Math.random()*W}
    c.globalAlpha=.95-f.z*.3;c.save();c.translate(f.x,f.y);c.rotate(f.p+now*f.v*.05);c.drawImage(shapes[f.k],-f.s/2,-f.s/2,f.s,f.s);c.restore();
  }
  c.globalAlpha=1;
  if(!calm)requestAnimationFrame(frame);
}
addEventListener('resize',()=>{resize();if(calm)frame(0)});
addEventListener('pointermove',e=>{if(calm||e.pointerType==='touch')return;
  document.querySelectorAll('.layer').forEach(l=>l.style.transform=`translate(${(.5-e.clientX/W)*l.dataset.p}px,${(.5-e.clientY/H)*l.dataset.p*.4}px)`)});
resize();
$('skip').onclick=()=>{start=null;santa.style.opacity=0;next=performance.now()+9000;reveal()};
setTimeout(reveal,DUR+1500);
if(calm){reveal();frame(0)}else{start=performance.now()+300;requestAnimationFrame(t=>{start=t;frame(t)})}

/* Пожелания */
const KEY='wishes2027',dlg=$('dlg');
const ready=[
  {name:'Дед Мороз',text:'Пусть в новом году сбудется то, о чём вы даже стеснялись мечтать!'},
  {name:'Снеговик',text:'Тепла в доме, а если мороза, то только весёлого и с румяными щеками.'},
  {name:'Олень Рудольф',text:'Пусть всегда найдётся огонёк, который покажет дорогу домой.'},
  {name:'Ёлочка',text:'Здоровья близким, удачи в делах и побольше поводов смеяться.'}];
let turn=0;
const tell=()=>{const w=ready[turn++%ready.length];$('bubble').textContent=`«${w.text}» ${w.name}`};
tell();setInterval(tell,5000);
let wishes=[];
try{const v=JSON.parse(localStorage.getItem(KEY));if(Array.isArray(v))wishes=v}catch(e){}
function save(){
  try{localStorage.setItem(KEY,JSON.stringify(wishes));return true}catch(e){return false}
}
function count(){$('saved').textContent=`Все пожелания: ${wishes.length+ready.length}`}
function show(id){
  for(const k of ['write','result','list','story'])$(k).hidden=k!==id;
  if(!dlg.open)dlg.showModal();
}
function render(){
  $('items').replaceChildren(...wishes.map((w,i)=>{
    const a=document.createElement('article'),b=document.createElement('b'),d=document.createElement('button');
    b.textContent=w.name;d.textContent='Удалить';
    d.onclick=()=>{wishes.splice(i,1);save();count();render()};
    a.append(b,document.createTextNode(w.text+'\n'),d);return a;
  }).reverse(),...ready.map(w=>{const a=document.createElement('article'),b=document.createElement('b');b.textContent=w.name;a.append(b,w.text);return a}));
  }
$('open').onclick=()=>show('write');
$('again').onclick=()=>{show('write');$('name').focus()};
$('saved').onclick=()=>{render();show('list')};
document.querySelectorAll('[data-close]').forEach(b=>b.onclick=()=>dlg.close());
$('form').onsubmit=e=>{
  e.preventDefault();
  const name=$('name').value.trim(),text=$('wish').value.trim();
  if(!name){$('name').value='';$('name').reportValidity();return}
  if(!text){$('wish').value='';$('wish').reportValidity();return}
  wishes.push({name,text});
  $('note').textContent=save()?'':'Браузер не разрешил сохранение: после перезагрузки открытка исчезнет.';
  $('rText').textContent=`«${text}»`;$('rName').textContent=`С теплом, ${name}`;
  count();e.target.reset();show('result');
  for(let i=0;i<32;i++){
    const s=document.createElement('i'),a=i/32*6.283,r=90+Math.random()*230;
    s.className='spark';s.style.setProperty('--x',Math.cos(a)*r+'px');s.style.setProperty('--y',Math.sin(a)*r*.7+'px');
    $('result').append(s);setTimeout(()=>s.remove(),2400);
  }
};
count();

/* Санта рассказывает (факты на 27 декабря 2026) */
const tales=[
 ['Новая Конституция','Хо-хо-хо! Садись поближе. 15 марта казахстанцы на референдуме приняли новую Конституцию, а 1 июля она вступила в силу. Вот это перемены!'],
 ['Первый Курултай','Вместо двухпалатного Парламента теперь однопалатный Курултай. Его первые выборы прошли 23 августа. Даже мои эльфы выучили новое слово!'],
 ['Олимпийское золото','В феврале фигурист Михаил Шайдоров выиграл Олимпиаду в Милане с пятью четверными прыжками. Зимнего золота страна ждала 32 года. Я аплодировал стоя!'],
 ['Королева тенниса','Елена Рыбакина взяла Australian Open и US Open, а 14 сентября стала первой ракеткой мира. Первой из Казахстана в истории!'],
 ['Фехтование и тигры','Мужская сборная по шпаге впервые возглавила мировой рейтинг. А ещё в Казахстан начали возвращаться тигры. Оленям я пока не говорил.'],
 ['Цифровой год и ЛРТ','2026-й был Годом цифровизации и искусственного интеллекта. А в Астане запустили ЛРТ. Мои сани немного завидуют.'],
 ['Было и непросто','Заработал новый Налоговый кодекс, НДС вырос с 12 до 16%, и многих тревожили цены. Поэтому в новом году желаю кошелькам тоже хорошего настроения.'],
 ['2027: год Козы','По восточному календарю 6 февраля начнётся год Огненной Козы (Овцы). Её символы: доброта, творчество и уют. Только не оставляйте открытки без присмотра, пожуёт!'],
 ['Большая стройка','В Казахстане 2027-й объявлен Годом масштабного строительства: дороги, аэропорты, больницы, спорткомплексы, библиотеки и жильё.'],
 ['Что ещё впереди','С 1 января минимальная зарплата составит 110 000 тенге. В 2027 году может начаться строительство Балхашской АЭС, а аналитики ждут роста экономики примерно на 5%. Прогноз не обещание, но верить в хорошее я разрешаю!']
];
const santaFace='<circle cx="50" cy="48" r="28" fill="#ffd2b3"/><path fill="#fff" d="M21 55q14 14 29 2 15 12 29-2 2 40-29 42-31-2-29-42z"/><path fill="#ff4668" d="M20 34Q34-4 70 12q20 10 18 34L72 30z"/><rect x="18" y="27" width="62" height="13" rx="6" fill="#fff"/><circle cx="88" cy="49" r="8" fill="#fff"/><g fill="#241640"><circle cx="39" cy="48" r="3.5"/><circle cx="61" cy="48" r="3.5"/></g><circle cx="50" cy="57" r="6" fill="#ff8f8f"/><path fill="none" d="M42 70q8 7 16 0"/>';
const goatFace='<path fill="#dcb56a" d="M36 30Q6 24 12 2q6 16 32 16zM64 30q30-6 24-28-6 16-32 16z"/><path fill="#fff" d="M24 42L4 52l24 6zM76 42l20 10-24 6z"/><path fill="#fff" d="M50 20q30 0 28 28L66 80q-16 14-32 0L22 48q-2-28 28-28z"/><path fill="#ddd" d="M42 88l8 12 8-12z"/><g fill="#241640"><circle cx="37" cy="48" r="4"/><circle cx="63" cy="48" r="4"/></g><ellipse cx="50" cy="72" rx="15" ry="10" fill="#ffb3c1"/><path fill="none" d="M44 75q6 5 12 0"/>';
let page=0,typer;
function tell2(i){
  page=i;clearInterval(typer);
  const [title,text]=tales[i];
  $('topic').textContent=title;$('page').textContent=`${i+1} из ${tales.length}`;
  $('face').innerHTML=i===7?goatFace:santaFace;
  $('prev').disabled=!i;$('nextBtn').textContent=i===tales.length-1?'Сначала':'Дальше';
  let n=calm?text.length:0;
  $('tale').textContent=text.slice(0,n);
  typer=setInterval(()=>{n+=2;$('tale').textContent=text.slice(0,n);if(n>=text.length)clearInterval(typer)},30);
}
$('tale').onclick=()=>{clearInterval(typer);$('tale').textContent=tales[page][1]};
$('news').onclick=()=>{show('story');tell2(0)};
$('prev').onclick=()=>tell2(page-1);
$('nextBtn').onclick=()=>tell2((page+1)%tales.length);

/* Прокручиваемые разделы */
function tile(title,text){
  const a=document.createElement('article'),b=document.createElement('b');
  a.className='tile';b.textContent=title;a.append(b,text);return a;
}
tales.forEach(([t,x],i)=>$(i<7?'old':'new').append(tile(t,x)));
function wall(){$('wall').replaceChildren(...wishes.slice().reverse().map(w=>tile(w.name,w.text)),...ready.map(w=>tile(w.name,w.text)))}
wall();
new MutationObserver(wall).observe($('saved'),{childList:true});
if(!calm&&'IntersectionObserver'in window){
  const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.remove('off');io.unobserve(e.target)}}));
  document.querySelectorAll('#old .tile,#new .tile').forEach(a=>{a.classList.add('off');io.observe(a)});
}
/* Планы на 2027 */
const PKEY='plans2027';
let plans=[],stored=true;
try{const v=JSON.parse(localStorage.getItem(PKEY));if(Array.isArray(v))plans=v}catch(e){}
function keep(){try{localStorage.setItem(PKEY,JSON.stringify(plans));stored=true}catch(e){stored=false}drawPlans()}
function drawPlans(){
  $('todo').replaceChildren(...plans.map((p,i)=>{
    const li=document.createElement('li'),l=document.createElement('label'),c=document.createElement('input'),t=document.createElement('span'),d=document.createElement('button');
    c.type='checkbox';c.checked=p.done;t.textContent=p.text;
    c.onchange=()=>{p.done=c.checked;keep();$('todo').querySelectorAll('input')[i].focus()};
    d.textContent='×';d.setAttribute('aria-label','Удалить: '+p.text);
    d.onclick=()=>{plans.splice(i,1);keep();$('plan').focus({preventScroll:true})};
    l.append(c,t);li.append(l,d);return li;
  }));
  const done=plans.filter(p=>p.done).length;
  $('bar').value=plans.length?done/plans.length:0;
  $('left').textContent=(!plans.length?'Пока пусто. Запишите первый план на новый год.':done===plans.length?'Всё выполнено. Санта гордится вами!':`Предстоит сделать: ${plans.length-done}. Выполнено: ${done}.`)+(stored?'':' Браузер не разрешил сохранить список.');
}
$('planForm').onsubmit=e=>{
  e.preventDefault();
  const text=$('plan').value.trim();$('plan').value='';
  if(!text){$('plan').reportValidity();return}
  plans.push({text,done:false});keep();
};
drawPlans();
$('open2').onclick=()=>show('write');
$('up').onclick=e=>{e.preventDefault();scrollTo({top:0,behavior:'smooth'})};
</script>
</body>
</html>
