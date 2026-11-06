<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dhanteras 🪔</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  html,body{height:100%;overflow:hidden;background:radial-gradient(ellipse at 50% 70%,#3a1a05 0%,#150a02 55%,#080301 100%);font-family:'Segoe UI',system-ui,sans-serif;color:#fff}
  canvas{position:fixed;inset:0}
  .glow{position:fixed;left:50%;top:48%;width:700px;height:700px;margin:-350px 0 0 -350px;border-radius:50%;background:radial-gradient(circle,rgba(255,170,40,.35),transparent 65%);opacity:0;transition:opacity 2s;pointer-events:none}
  body.lit .glow{opacity:1;animation:pulse 3s ease-in-out infinite}
  @keyframes pulse{50%{transform:scale(1.12);opacity:.8}}
  .wrap{position:relative;z-index:2;height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px}
  h1{font-size:clamp(28px,7vw,48px);font-weight:700;letter-spacing:1px;background:linear-gradient(90deg,#ffd76a,#fff3b0,#ffb300,#fff3b0,#ffd76a);background-size:250% 100%;-webkit-background-clip:text;color:transparent;animation:shine 4s linear infinite;margin-bottom:18px}
  @keyframes shine{to{background-position:-250% 0}}
  .diya{width:190px;cursor:pointer;filter:drop-shadow(0 0 10px rgba(255,150,30,.3));transition:filter .8s;animation:float 4s ease-in-out infinite}
  body.lit .diya{filter:drop-shadow(0 0 25px #ff9d1c) drop-shadow(0 0 60px #ff7a00)}
  @keyframes float{50%{transform:translateY(-8px)}}
  .flame{transform-origin:50% 100%;opacity:0;transform:scale(0);transition:opacity .8s,transform .8s}
  body.lit .flame{opacity:1;transform:scale(1);animation:flick .15s infinite alternate}
  @keyframes flick{from{transform:scale(1,1) rotate(-1.5deg)}to{transform:scale(.94,1.08) rotate(1.5deg)}}
  .hint{margin-top:14px;font-size:15px;color:#ffd9a0;opacity:.8;animation:fade 2s infinite}
  @keyframes fade{50%{opacity:.25}}
  #msg{margin-top:22px;max-width:540px;min-height:110px;font-size:clamp(16px,4vw,21px);line-height:1.75;color:#fff0d0;white-space:pre-wrap}
  .cursor{display:inline-block;width:2px;height:1em;background:#ffb300;margin-left:2px;vertical-align:-2px;animation:blink 1s infinite}
  @keyframes blink{50%{opacity:0}}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div class="glow"></div>
<div class="wrap">
  <h1 id="title"></h1>
  <svg class="diya" id="diya" viewBox="0 0 200 150">
    <defs>
      <linearGradient id="bowl" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#e8a33d"/><stop offset="1" stop-color="#8a4b0f"/></linearGradient>
      <radialGradient id="fl" cx=".5" cy=".75" r=".6"><stop offset="0" stop-color="#fffbe0"/><stop offset=".5" stop-color="#ffc233"/><stop offset="1" stop-color="#ff6a00"/></radialGradient>
    </defs>
    <g class="flame"><path d="M100 8C112 30 122 42 120 62C118 78 110 84 100 84C90 84 82 78 80 62C78 42 90 30 100 8Z" fill="url(#fl)"/></g>
    <path d="M20 85H180C180 125 145 145 100 145C55 145 20 125 20 85Z" fill="url(#bowl)"/>
    <path d="M20 85C20 78 40 74 100 74C160 74 180 78 180 85C180 92 160 96 100 96C40 96 20 92 20 85Z" fill="#f5c05a"/>
    <path d="M60 112Q100 128 140 112" stroke="#ffe08a" stroke-width="3" fill="none" stroke-linecap="round" opacity=".7"/>
  </svg>
  <div class="hint" id="hint">Diya pe tap karke jalao 🪔</div>
  <div id="msg"></div>
</div>

<script>
// ====== YAHAN APNA TITLE AUR MESSAGE LIKHO ======
const TITLE = "happy Dhanteras madam jii 🪔";

const MESSAGE = `ladoooo😚 Happy dhanteras 🌞aap ke jivan me hamesa mata Lakshmi ki kripiya ho 

Aap hamesa khush raho 🫶🏻 

Or kabhi bhi aap ko kisi chij ko lene ya kharid ke ko soch n na pade 🥺🤟🏻

Aap ke pass khub paise aaye 💝 
                 HAPPY DHANTERASH NAJJO RANI 😘🫶🏻 
I LOVE YOU 🫶🏻💓.

Har nayi line ke liye Enter dabao.
Emoji bhi daal sakte ho. ✨`;
// ================================================

document.getElementById('title').textContent=TITLE;

const cv=document.getElementById('c'),ctx=cv.getContext('2d');
let W,H,dpr=Math.min(devicePixelRatio||1,2);
function resize(){W=innerWidth;H=innerHeight;cv.width=W*dpr;cv.height=H*dpr;cv.style.width=W+'px';cv.style.height=H+'px';ctx.setTransform(dpr,0,0,dpr,0,0)}
resize();addEventListener('resize',resize);

let lit=false,typing=false;
const sparks=[],coins=[];

function addSpark(x,y,burst){
  sparks.push({x,y,vx:burst?(Math.random()-.5)*7:(Math.random()-.5)*.8,vy:burst?-(Math.random()*5+1):-(Math.random()*1.2+.3),
    r:Math.random()*2.2+.8,a:1,c:['#ffd76a','#fff3b0','#ffb300','#ff8c1a'][Math.floor(Math.random()*4)],burst});
}
function addCoin(){
  coins.push({x:Math.random()*W,y:-20,r:Math.random()*9+7,vy:Math.random()*1.5+1.2,vx:(Math.random()-.5)*.6,ph:Math.random()*6,sp:Math.random()*.08+.04});
}
function drawCoin(c){
  const sx=Math.abs(Math.cos(c.ph));
  ctx.save();ctx.translate(c.x,c.y);ctx.scale(sx*.9+.1,1);
  const g=ctx.createRadialGradient(-c.r*.3,-c.r*.3,1,0,0,c.r);
  g.addColorStop(0,'#fff3b0');g.addColorStop(.6,'#ffc933');g.addColorStop(1,'#b8790a');
  ctx.shadowColor='#ffb300';ctx.shadowBlur=10;ctx.fillStyle=g;
  ctx.beginPath();ctx.arc(0,0,c.r,0,6.283);ctx.fill();
  ctx.shadowBlur=0;ctx.strokeStyle='#a86a08';ctx.lineWidth=1.2;
  ctx.beginPath();ctx.arc(0,0,c.r*.65,0,6.283);ctx.stroke();
  ctx.restore();
}

let f=0;
function loop(){
  ctx.clearRect(0,0,W,H);f++;
  if(f%(lit?7:60)===0)addCoin();
  if(f%(lit?3:12)===0)addSpark(Math.random()*W,H+10,false);
  for(let i=coins.length-1;i>=0;i--){
    const c=coins[i];c.y+=c.vy;c.x+=c.vx;c.ph+=c.sp;
    if(c.y>H+30){coins.splice(i,1);continue}
    ctx.globalAlpha=lit?1:.45;drawCoin(c);
  }
  ctx.globalAlpha=1;
  for(let i=sparks.length-1;i>=0;i--){
    const s=sparks[i];s.x+=s.vx;s.y+=s.vy;
    if(s.burst){s.vy+=.12;s.a-=.018}else{s.a-=.004}
    if(s.a<=0){sparks.splice(i,1);continue}
    ctx.globalAlpha=s.a;ctx.fillStyle=s.c;ctx.shadowColor=s.c;ctx.shadowBlur=10;
    ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,6.283);ctx.fill();
  }
  ctx.shadowBlur=0;ctx.globalAlpha=1;
  requestAnimationFrame(loop);
}
loop();

function burst(x,y,n){for(let i=0;i<(n||30);i++)addSpark(x,y,true)}

function type(){
  const el=document.getElementById('msg');let i=0;
  const cur='<span class="cursor"></span>';
  (function step(){
    el.innerHTML=MESSAGE.slice(0,i).replace(/</g,'&lt;')+cur;
    if(i++<MESSAGE.length){
      const ch=MESSAGE[i-1];
      setTimeout(step,ch==='\n'?350:(ch==='.'||ch===',')?220:45);
    }
  })();
}

document.getElementById('diya').addEventListener('click',e=>{
  burst(e.clientX,e.clientY,40);
  if(!lit){
    lit=true;document.body.classList.add('lit');
    document.getElementById('hint').style.display='none';
    for(let i=0;i<25;i++)setTimeout(addCoin,i*60);
    setTimeout(()=>{if(!typing){typing=true;type()}},900);
  }
});
addEventListener('pointerdown',e=>{if(lit)burst(e.clientX,e.clientY,22)});
</script>
</body>
</html>