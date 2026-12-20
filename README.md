<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Chandan Yadav | Computer Engineering Student</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#FFF8FB; --card:rgba(255,255,255,.78); --ink:#4A1942; --muted:#9A4F86;
  --cyan:#E11D74; --violet:#A855F7; --pink:#FF4D94;
  --grad:linear-gradient(120deg,var(--cyan),var(--violet),var(--pink));
  --head:"Space Grotesk",system-ui,sans-serif;
  --body:"Inter",system-ui,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;overflow-x:hidden}
body{position:relative;background:var(--bg);color:var(--ink);font:400 1.05rem/1.65 var(--body);overflow-x:hidden}
a{color:inherit;text-decoration:none}
:focus-visible{outline:3px solid var(--cyan);outline-offset:3px}
.wrap{max-width:1050px;margin:0 auto;padding:0 1.25rem}
section{padding:6rem 0 1rem}
h2{font:700 clamp(2rem,5vw,3rem)/1.1 var(--head);margin-bottom:2rem;color:var(--ink)}
h2 span,.grad{background:var(--grad);background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 5s linear infinite}
h2 span{filter:drop-shadow(0 0 14px rgba(255,77,148,.3))}
@keyframes shine{to{background-position:200% center}}

/* glowing background */
.aurora{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.aurora i{position:absolute;border-radius:50%;filter:blur(90px);opacity:.5;animation:drift 14s ease-in-out infinite}
.aurora i:nth-child(1){width:520px;height:520px;background:var(--violet);top:-10%;left:-8%}
.aurora i:nth-child(2){width:460px;height:460px;background:var(--cyan);bottom:-12%;right:-6%;animation-delay:-5s;opacity:.35}
.aurora i:nth-child(3){width:380px;height:380px;background:var(--pink);top:40%;left:45%;animation-delay:-9s;opacity:.3}
@keyframes drift{50%{transform:translate(70px,-60px) scale(1.15)}}
.grid-bg{position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.5;
  background-image:linear-gradient(rgba(255,77,148,.1) 1px,transparent 1px),linear-gradient(90deg,rgba(255,77,148,.1) 1px,transparent 1px);
  background-size:56px 56px;-webkit-mask-image:radial-gradient(ellipse at center,#000 20%,transparent 75%);mask-image:radial-gradient(ellipse at center,#000 20%,transparent 75%)}
#glow{position:fixed;width:420px;height:420px;border-radius:50%;pointer-events:none;z-index:0;
  background:radial-gradient(circle,rgba(255,77,148,.18),transparent 65%);transform:translate(-50%,-50%);left:50%;top:30%}

/* snake */
#snake{position:absolute;top:0;left:0;z-index:0;pointer-events:none;overflow:visible}
#snake path{fill:none;stroke-linecap:round;stroke-linejoin:round}
#snakeGlow{filter:blur(9px);opacity:.9}
main,header,footer{position:relative;z-index:1}

/* nav */
nav{position:fixed;top:0;left:0;right:0;z-index:10;backdrop-filter:blur(14px);background:rgba(255,248,251,.8);border-bottom:1px solid rgba(255,77,148,.2)}
nav .wrap{display:flex;justify-content:space-between;align-items:center;height:64px}
.logo{font:700 1.3rem var(--head)}
nav ul{display:flex;gap:1.5rem;list-style:none;font-weight:600;align-items:center}
nav ul a{color:var(--ink);transition:color .2s}
nav ul a:hover{color:var(--cyan)}
nav .ig{width:28px;height:28px;display:block}

/* instagram icon */
.ig svg{width:100%;height:100%;display:block;transition:transform .3s,filter .3s}
.ig:hover svg{transform:scale(1.18) rotate(-6deg);filter:drop-shadow(0 0 10px #d62976) drop-shadow(0 0 22px #962fbf)}

/* hero */
.hero{min-height:100vh;display:flex;align-items:center;padding-top:5rem}
.hi{color:var(--cyan);font-weight:700;font-size:1.25rem;letter-spacing:.02em;margin-bottom:1rem;text-shadow:0 0 12px rgba(255,77,148,.25)}
.hero h1{font:700 clamp(3rem,10vw,6.5rem)/1 var(--head);letter-spacing:-.03em;filter:drop-shadow(0 0 26px rgba(255,77,148,.35))}
.role{font:500 clamp(1.3rem,3.5vw,2rem) var(--head);margin:1.2rem 0 1.5rem;min-height:2.4rem;}
#typed{font-weight:700;background:var(--grad);background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 4s linear infinite}
.cursor{display:inline-block;width:3px;height:1.2em;background:var(--pink);box-shadow:0 0 10px var(--pink);margin-left:4px;vertical-align:-.15em;animation:blink 1s steps(2) infinite}
@keyframes blink{50%{opacity:0}}
.hero p.lead{max-width:34rem;color:var(--muted);font-size:1.15rem;font-weight:500;margin-bottom:2rem}
.btn{display:inline-block;padding:.9rem 1.6rem;border-radius:999px;font-weight:600;transition:transform .25s,box-shadow .25s,background .25s}
.btn-main{background:var(--grad);color:#fff;box-shadow:0 0 22px rgba(255,77,148,.4)}
.btn-main:hover{transform:translateY(-3px);box-shadow:0 0 34px rgba(255,77,148,.6)}
.btn-alt{border:2px solid var(--pink);margin-left:.6rem;box-shadow:0 0 16px rgba(255,77,148,.15) inset}
.btn-alt:hover{background:var(--pink);color:#fff;transform:translateY(-3px);box-shadow:0 0 26px rgba(255,77,148,.5)}

/* cards */
.card{background:var(--card);backdrop-filter:blur(8px);border:1px solid rgba(255,77,148,.3);border-radius:1.25rem;padding:1.75rem;box-shadow:0 0 28px rgba(255,77,148,.15);transition:transform .15s,border-color .3s,box-shadow .3s;transform-style:preserve-3d}
.card:hover{border-color:var(--cyan);box-shadow:0 0 36px rgba(255,77,148,.3)}
.about{display:grid;grid-template-columns:1.2fr 1fr;gap:3rem;align-items:center}
.about p{color:var(--muted);margin-bottom:1rem}
.card dt{color:var(--cyan);font-weight:700;font-size:.9rem;letter-spacing:.03em}
.card dd{margin-bottom:1rem;font:500 1.15rem var(--head)}
.card dd:last-child{margin:0}

/* projects */
.projects{display:grid;grid-template-columns:repeat(3,1fr);gap:1.25rem}
.proj{min-height:200px;display:flex;flex-direction:column;justify-content:flex-end}
.proj .tag{align-self:flex-start;font-size:.8rem;font-weight:600;padding:.2rem .7rem;border-radius:99px;background:rgba(255,77,148,.12);color:var(--cyan);margin-bottom:.8rem}
.proj h3{font:700 1.4rem var(--head);margin-bottom:.3rem}
.proj p{color:var(--muted);font-size:.95rem}

/* 3D motherboard */
.stage{position:relative;height:min(68vh,520px);border-radius:1.5rem;cursor:grab;overflow:hidden;border:1px solid rgba(255,77,148,.3);box-shadow:0 0 40px rgba(255,77,148,.12) inset,0 0 30px rgba(255,77,148,.18);background:linear-gradient(160deg,#fff,#FFE3EE)}
.stage.grab{cursor:grabbing}
.stage canvas{display:block;width:100%;height:100%;touch-action:pan-y}
.hint{position:absolute;bottom:.8rem;left:0;right:0;text-align:center;color:var(--muted);font-size:.85rem;pointer-events:none}

/* contact */
.contact{text-align:center;padding-bottom:5rem}
.contact p{color:var(--muted);max-width:30rem;margin:0 auto 2rem}
.mail{display:inline-block;font:700 clamp(1.2rem,4.5vw,2.4rem) var(--head);word-break:break-all;margin-bottom:2rem}
.social{display:flex;justify-content:center;align-items:center;gap:1.5rem;flex-wrap:wrap}
.social .ig{width:64px;height:64px;padding:12px;border-radius:50%;background:var(--card);border:1px solid rgba(214,41,118,.5);box-shadow:0 0 24px rgba(214,41,118,.35);animation:pulse 2.6s ease-in-out infinite}
@keyframes pulse{50%{box-shadow:0 0 38px rgba(150,47,191,.7)}}
footer{text-align:center;padding:1.5rem;color:var(--muted);font-size:.9rem;border-top:1px solid rgba(255,77,148,.2)}

/* scroll reveal */
.reveal{opacity:0;transform:translateY(40px);transition:opacity .8s,transform .8s}
.reveal.show{opacity:1;transform:none}

@media(max-width:760px){
  nav ul{gap:.9rem;font-size:.9rem}
  .about,.projects{grid-template-columns:1fr}
  .btn-alt{margin:.6rem 0 0}
}
@media(prefers-reduced-motion:reduce){
  .aurora i,.cursor,h2 span,.grad,.social .ig{animation:none!important}
  .reveal{opacity:1;transform:none;transition:none}
}
</style>
</head>
<body>

<!-- Instagram logo (reused wherever you see class="ig") -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <linearGradient id="igGrad" x1="0" y1="1" x2="1" y2="0">
      <stop offset="0" stop-color="#feda75"/><stop offset=".3" stop-color="#fa7e1e"/>
      <stop offset=".55" stop-color="#d62976"/><stop offset=".8" stop-color="#962fbf"/><stop offset="1" stop-color="#4f5bd5"/>
    </linearGradient>
    <symbol id="igIcon" viewBox="0 0 24 24">
      <rect x="3" y="3" width="18" height="18" rx="5" fill="none" stroke="url(#igGrad)" stroke-width="1.9"/>
      <circle cx="12" cy="12" r="4.2" fill="none" stroke="url(#igGrad)" stroke-width="1.9"/>
      <circle cx="17.3" cy="6.7" r="1.15" fill="url(#igGrad)"/>
    </symbol>
  </defs>
</svg>

<div class="aurora"><i></i><i></i><i></i></div>
<div class="grid-bg"></div>
<div id="glow"></div>

<!-- Snake that slithers down the page as you scroll -->
<svg id="snake" aria-hidden="true">
  <defs><linearGradient id="snakeGrad" gradientUnits="userSpaceOnUse">
    <stop offset="0" stop-color="#FF9CC5"/><stop offset=".5" stop-color="#B565E8"/><stop offset="1" stop-color="#FF4D94"/>
  </linearGradient></defs>
  <path id="snakeTrack" stroke="rgba(255,77,148,.1)" stroke-width="3" stroke-dasharray="2 10"/>
  <path id="snakeGlow" stroke="url(#snakeGrad)" stroke-width="26"/>
  <path id="snakeBody" stroke="url(#snakeGrad)" stroke-width="14"/>
  <g id="snakeHead">
    <path d="M10 0 L22 0 M22 0 L28 -5 M22 0 L28 5" stroke="#FF3D9A" stroke-width="2" fill="none" stroke-linecap="round"/>
    <ellipse cx="0" cy="0" rx="15" ry="12" fill="#FF3D9A"/>
    <circle cx="5" cy="-5.5" r="3.4" fill="#fff"/><circle cx="5" cy="5.5" r="3.4" fill="#fff"/>
    <circle cx="6.2" cy="-5.5" r="1.6" fill="#07061A"/><circle cx="6.2" cy="5.5" r="1.6" fill="#07061A"/>
  </g>
</svg>

<nav>
  <div class="wrap">
    <a class="logo grad" href="#top">CY</a>
    <ul>
      <li><a href="#about">About</a></li>
      <li><a href="#hardware">Setup</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
      <li><a class="ig" href="https://www.instagram.com/ckyadav._.69?knvt=MW82YTV2azloNXRzYg==" target="_blank" rel="noopener" aria-label="Chandan on Instagram"><svg><use href="#igIcon"/></svg></a></li>
    </ul>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap">
    <p class="hi">Hello, I’m</p>
    <h1 class="grad">Chandan Yadav</h1>
    <p class="role"><span id="typed"></span><span class="cursor"></span></p>
    <p class="lead">I’m a first-semester computer engineering student at Kantipur City College. I love turning ideas into code.</p>
    <a class="btn btn-main" href="#projects">See my projects</a>
    <a class="btn btn-alt" href="#contact">Contact me</a>
  </div>
</header>

<main class="wrap">
  <section id="about">
    <h2 class="reveal">About <span>me</span></h2>
    <div class="about reveal">
      <div>
        <p>I’m Chandan, a computer engineering student who loves figuring out how software works. I’m in my first semester and building small projects to practice.</p>
        <p>My goal is to grow into a strong developer, one project at a time.</p>
      </div>
      <dl class="card tilt">
        <dt>Name</dt><dd>Chandan Yadav</dd>
        <dt>Studying</dt><dd>Computer Engineering</dd>
        <dt>College</dt><dd>Kantipur City College</dd>
        <dt>Semester</dt><dd>1st</dd>
      </dl>
    </div>
  </section>

  <section id="hardware">
    <div class="stage reveal" id="mbStage"><div class="hint">Drag to rotate in any direction</div></div>
  </section>

  <section id="projects">
    <h2 class="reveal">My <span>projects</span></h2>
    <!-- Replace these with your real projects as you build them -->
    <div class="projects">
      <article class="card tilt proj reveal"><span class="tag">Live</span><h3>This portfolio</h3><p>Built with HTML, CSS and JavaScript.</p></article>
      <article class="card tilt proj reveal"><span class="tag">Coming soon</span><h3>Project 2</h3><p>Add what you build next here.</p></article>
      <article class="card tilt proj reveal"><span class="tag">Coming soon</span><h3>Project 3</h3><p>Add what you build next here.</p></article>
    </div>
  </section>

  <section id="contact" class="contact">
    <h2 class="reveal">Let’s <span>connect</span></h2>
    <p class="reveal">Want to talk about code, college or a project? Send me a message.</p>
    <a class="mail grad reveal" href="mailto:chandanyadav.me1@gmail.com">chandanyadav.me1@gmail.com</a>
    <div class="social reveal">
      <a class="btn btn-main" href="mailto:chandanyadav.me1@gmail.com">Email me</a>
      <a class="ig" href="https://www.instagram.com/ckyadav._.69?knvt=MW82YTV2azloNXRzYg==" target="_blank" rel="noopener" aria-label="Chandan on Instagram"><svg><use href="#igIcon"/></svg></a>
    </div>
  </section>
</main>

<footer>© <span id="year"></span> Chandan Yadav</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
// Typing effect: edit the roles list
const roles=["Computer Engineering Student","Future Software Developer","Always Learning"];
const el=document.getElementById("typed");
let r=0,c=0,del=false;
function type(){
  const word=roles[r];
  el.textContent=word.slice(0,c);
  if(!del&&c<word.length){c++;setTimeout(type,90)}
  else if(!del){del=true;setTimeout(type,1400)}
  else if(c>0){c--;setTimeout(type,45)}
  else{del=false;r=(r+1)%roles.length;setTimeout(type,300)}
}
type();

// Cursor glow
const glow=document.getElementById("glow");
addEventListener("pointermove",e=>{glow.style.left=e.clientX+"px";glow.style.top=e.clientY+"px"});

// Snake: a winding path down the page; the snake slithers along it as you scroll
const svg=document.getElementById("snake"),
      track=document.getElementById("snakeTrack"),
      body=document.getElementById("snakeBody"),
      sglow=document.getElementById("snakeGlow"),
      head=document.getElementById("snakeHead"),
      grad=document.getElementById("snakeGrad");
let total=1;
const SNAKE_LEN=480;

function buildSnake(){
  const W=document.documentElement.clientWidth,
        H=Math.max(document.documentElement.scrollHeight,innerHeight);
  svg.setAttribute("width",W);svg.setAttribute("height",H);
  grad.setAttribute("x1",0);grad.setAttribute("y1",0);grad.setAttribute("x2",0);grad.setAttribute("y2",H);
  const step=280,xs=[.12*W,.88*W];
  let d=`M ${W*.5} 0`,px=W*.5,py=0,i=0;
  for(let y=step;y<H+step;y+=step,i++){
    const x=xs[i%2],k=step*.6;
    d+=` C ${px} ${py+k} ${x} ${y-k} ${x} ${y}`;
    px=x;py=y;
  }
  [track,body,sglow].forEach(p=>p.setAttribute("d",d));
  total=body.getTotalLength();
  [body,sglow].forEach(p=>p.style.strokeDasharray=`${SNAKE_LEN} ${total}`);
  moveSnake();
}

function moveSnake(){
  const max=document.documentElement.scrollHeight-innerHeight;
  const progress=max>0?scrollY/max:0;
  const pos=Math.max(90,progress*total);
  [body,sglow].forEach(p=>p.style.strokeDashoffset=SNAKE_LEN-pos);
  const p1=body.getPointAtLength(pos),p2=body.getPointAtLength(Math.min(total,pos+4));
  const ang=Math.atan2(p2.y-p1.y,p2.x-p1.x)*180/Math.PI;
  head.setAttribute("transform",`translate(${p1.x} ${p1.y}) rotate(${ang})`);
}
addEventListener("scroll",()=>requestAnimationFrame(moveSnake),{passive:true});
addEventListener("resize",buildSnake);
addEventListener("load",buildSnake);
new ResizeObserver(buildSnake).observe(document.body);
buildSnake();

// Scroll reveal
const io=new IntersectionObserver(entries=>{
  entries.forEach(en=>{
    if(!en.isIntersecting)return;
    en.target.classList.add("show");
    io.unobserve(en.target);
  });
},{threshold:.2});
document.querySelectorAll(".reveal").forEach(n=>io.observe(n));

// 3D tilt on cards
document.querySelectorAll(".tilt").forEach(card=>{
  card.addEventListener("pointermove",e=>{
    const b=card.getBoundingClientRect();
    const x=(e.clientX-b.left)/b.width-.5,y=(e.clientY-b.top)/b.height-.5;
    card.style.transform=`perspective(700px) rotateY(${x*10}deg) rotateX(${-y*10}deg)`;
  });
  card.addEventListener("pointerleave",()=>card.style.transform="");
});

// 360° desk setup (Three.js). Drag to rotate; it also spins slowly by itself.
(function(){
  const box=document.getElementById("mbStage");
  if(!window.THREE){box.insertAdjacentHTML("afterbegin",'<p style="padding:2rem;color:#B0AEDD">The 3D view needs an internet connection to load.</p>');return}
  const scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(40,1,.1,120),
        renderer=new THREE.WebGLRenderer({antialias:true,alpha:true});
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));
  box.insertBefore(renderer.domElement,box.firstChild);
  scene.add(new THREE.AmbientLight(0xffffff,.85));
  [[0xFFFFFF,-9,9,7],[0xFF4D94,9,7,-7],[0xB565E8,0,5,10]].forEach(l=>{const p=new THREE.PointLight(l[0],1.3,60);p.position.set(l[1],l[2],l[3]);scene.add(p)});
  const rig=new THREE.Group();scene.add(rig);
  const M=(c,o)=>new THREE.MeshStandardMaterial(Object.assign({color:c,metalness:.3,roughness:.5},o));
  const add=(w,h,d,m,x,y,z)=>{const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);rig.add(o);return o};
  const rgb=[],glow=()=>{const m=new THREE.MeshBasicMaterial();rgb.push(m);return m};
  const cable=(pts,c)=>rig.add(new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts.map(p=>new THREE.Vector3(...p))),48,.035,6,false),M(c,{emissive:c,emissiveIntensity:.35})));

  // floor, desk and legs
  const floor=new THREE.Mesh(new THREE.CylinderGeometry(7.6,7.6,.05,64),M(0xFFE3EE));floor.position.y=-2.8;rig.add(floor);
  const ring=new THREE.Mesh(new THREE.TorusGeometry(7.6,.05,8,96),glow());ring.rotation.x=Math.PI/2;ring.position.y=-2.78;rig.add(ring);
  add(10,.3,5,M(0xFFFFFF,{roughness:.7}),0,0,0);
  add(10,.04,.04,glow(),0,-.1,2.5);
  [[-4.7,-2.2],[4.7,-2.2],[-4.7,2.2],[4.7,2.2]].forEach(p=>add(.3,2.6,.3,M(0xE8A0BF,{metalness:.8}),p[0],-1.45,p[1]));

  // monitor with screen
  add(1.6,.08,1,M(0xF4EEF6),0,.19,-1.2);add(.2,1.1,.15,M(0xF4EEF6),0,.75,-1.45);
  add(4.4,2.5,.12,M(0xFFFFFF),0,2.2,-1.4);add(.3,.12,.1,M(0xCFC3D6),0,3.5,-1.38);
  const sc=document.createElement("canvas");sc.width=512;sc.height=288;
  const s=sc.getContext("2d"),tex=new THREE.CanvasTexture(sc);
  const code=[["function greet() {","#FF8FB8"],["  const name = 'Chandan Yadav';","#FFFFFF"],["  const goal = 'Software Developer';","#FFD1E3"],["  for (let day = 1; day <= 365; day++) {","#C9A0FF"],["    learn(); build(); repeat();","#FFFFFF"],["  }","#C9A0FF"],["  return 'Never stop coding!';","#FFD1E3"],["}","#FF8FB8"],["greet();","#7CF2C4"]];
  const total=code.reduce((n,l)=>n+l[0].length,0);let typed=0,hold=0;
  function drawScreen(t){
    const gr=s.createLinearGradient(0,0,512,288);gr.addColorStop(0,"#2a1030");gr.addColorStop(1,"#4a1a5a");
    s.fillStyle=gr;s.fillRect(0,0,512,288);
    s.fillStyle="#ff6fa5";for(let i=0;i<3;i++){s.beginPath();s.arc(18+i*16,16,5,0,7);s.fill()}
    s.font="17px monospace";
    let left=Math.floor(typed),y=52,placed=false;
    for(const l of code){
      const n=Math.max(0,Math.min(left,l[0].length));
      s.fillStyle=l[1];s.fillText(l[0].slice(0,n),16,y);
      if(!placed&&left<=l[0].length){placed=true;if(Math.floor(t*2.5)%2===0){s.fillStyle="#fff";s.fillRect(18+s.measureText(l[0].slice(0,n)).width,y-14,9,18)}}
      left-=l[0].length;y+=24;
    }
    if(typed<total)typed+=.45;else if(++hold>140){typed=0;hold=0}
    tex.needsUpdate=true;
  }
  drawScreen(0);
  const screen=new THREE.Mesh(new THREE.PlaneGeometry(4.1,2.2),new THREE.MeshBasicMaterial({map:tex}));
  screen.position.set(0,2.2,-1.33);rig.add(screen);

  // keyboard with glowing base and keys
  add(2.9,.05,1,glow(),0,.17,.9);add(2.8,.12,.9,M(0xF4EEF6),0,.21,.9);
  const keys=new THREE.InstancedMesh(new THREE.BoxGeometry(.17,.07,.15),M(0xFFB3D1),70),d=new THREE.Object3D();
  for(let r=0;r<5;r++)for(let c=0;c<14;c++){d.position.set(-1.2+c*.185,.3,.62+r*.16);d.updateMatrix();keys.setMatrixAt(r*14+c,d.matrix)}
  rig.add(keys);

  // mouse and mouse pad
  add(2.2,.03,1.6,M(0xFF8FB8),3.3,.165,.95);
  const mouse=new THREE.Mesh(new THREE.SphereGeometry(.22,16,12),M(0xF4EEF6));mouse.scale.set(1,.5,1.6);mouse.position.set(3.3,.3,.95);rig.add(mouse);
  add(.03,.02,.3,glow(),3.3,.42,.8);

  // PC tower with glass panel, fans and front lights
  add(1.5,3.2,2.6,M(0xFAF5FB),-3.9,1.75,-1);
  for(let i=0;i<3;i++)add(1.1,.04,.02,M(0xFF8FB8,{emissive:0xFF8FB8}),-3.9,1.2+i*.35,.31);
  const pb=new THREE.Mesh(new THREE.CylinderGeometry(.1,.1,.04,16),M(0xFF3D9A,{emissive:0xFF3D9A}));pb.rotation.x=Math.PI/2;pb.position.set(-3.9,2.9,.31);rig.add(pb);
  const glass=new THREE.Mesh(new THREE.PlaneGeometry(2.4,3),new THREE.MeshBasicMaterial({color:0xFF8FB8,transparent:true,opacity:.08}));
  glass.rotation.y=Math.PI/2;glass.position.set(-3.08,1.75,-1);rig.add(glass);
  const fans=[];
  [1.3,2.5].forEach(y=>{
    const f=new THREE.Group();f.position.set(-3.12,y,-.7);
    const rg=new THREE.Mesh(new THREE.TorusGeometry(.5,.035,8,32),glow());rg.rotation.y=Math.PI/2;rg.position.copy(f.position);rig.add(rg);
    for(let i=0;i<5;i++){const p=new THREE.Group();p.rotation.x=i*Math.PI*2/5;const b=new THREE.Mesh(new THREE.BoxGeometry(.02,.42,.12),M(0xc4c8e0));b.position.y=.26;p.add(b);f.add(p)}
    rig.add(f);fans.push(f);
  });

  // speakers, webcam already above, power strip
  [-2.7,3.1].forEach(x=>{
    add(.7,1.3,.7,M(0xF4EEF6),x,.8,-1.3);
    const cone=new THREE.Mesh(new THREE.CylinderGeometry(.22,.22,.04,20),M(0xFF3D9A,{emissive:0x7a1a48}));cone.rotation.x=Math.PI/2;cone.position.set(x,.75,-.93);rig.add(cone);
  });
  add(1.8,.18,.4,M(0xE8DDEB),-3.4,-2.65,-2.3);add(.1,.04,.04,M(0x7CF2C4,{emissive:0x7CF2C4}),-2.7,-2.55,-2.1);

  // chair
  add(2,.3,2,M(0xFF8FB8),0,-1.1,3.8);add(2,1.8,.25,M(0xFF8FB8),0,-.1,4.8);add(1.7,.3,.08,M(0xFF3D9A,{emissive:0x7a1a48}),0,.4,4.67);
  const post=new THREE.Mesh(new THREE.CylinderGeometry(.12,.12,1.6,12),M(0xE8A0BF,{metalness:.8}));post.position.set(0,-1.95,3.8);rig.add(post);
  const base=new THREE.Mesh(new THREE.CylinderGeometry(1,1,.1,5),M(0xE8A0BF,{metalness:.8}));base.position.set(0,-2.7,3.8);rig.add(base);

  // cables, all running to the tower and power strip
  cable([[0,.95,-1.5],[0,.2,-1.75],[-2,.19,-1.85],[-3.5,.55,-2.3]],0xFF8FB8);
  cable([[-.8,.22,.45],[-1.6,.19,-.2],[-2.1,.19,-1.95],[-3.5,.7,-2.3]],0xB565E8);
  cable([[3.3,.22,.7],[3.7,.19,-.4],[3.6,.19,-2.15],[0,.19,-2.2],[-3.5,.45,-2.3]],0xFF3D9A);
  cable([[-2.7,.4,-1.65],[-3,.19,-2],[-3.5,.85,-2.3]],0xccccff);
  cable([[3.1,.4,-1.65],[2.6,.19,-2],[-3.5,1,-2.3]],0xccccff);
  cable([[-4.2,.5,-2.3],[-4.3,.2,-2.65],[-4.3,-1.5,-2.7],[-3.6,-2.6,-2.3]],0x7a7ab0);
  cable([[.4,.95,-1.5],[.4,.2,-1.9],[.4,.18,-2.65],[.3,-1.4,-2.7],[-3.2,-2.6,-2.3]],0x7a7ab0);

  // rotation: drag + inertia + gentle auto-spin
  let rx=.35,ry=-.6,vx=0,vy=0,drag=false,lx=0,ly=0,visible=true;
  const el=renderer.domElement,clamp=v=>Math.max(-1.5,Math.min(1.5,v));
  el.addEventListener("pointerdown",e=>{drag=true;lx=e.clientX;ly=e.clientY;el.setPointerCapture(e.pointerId);box.classList.add("grab")});
  el.addEventListener("pointermove",e=>{if(!drag)return;vy=(e.clientX-lx)*.008;vx=(e.clientY-ly)*.008;lx=e.clientX;ly=e.clientY;ry+=vy;rx=clamp(rx+vx)});
  const end=()=>{drag=false;box.classList.remove("grab")};
  el.addEventListener("pointerup",end);el.addEventListener("pointercancel",end);
  function resize(){
    const w=box.clientWidth,h=box.clientHeight;
    renderer.setSize(w,h,false);camera.aspect=w/h;
    camera.position.set(0,6,w/h<1?32:19);camera.lookAt(0,-.2,0);camera.updateProjectionMatrix();
  }
  addEventListener("resize",resize);resize();
  new IntersectionObserver(e=>visible=e[0].isIntersecting).observe(box);
  const clock=new THREE.Clock();
  (function loop(){
    requestAnimationFrame(loop);if(!visible)return;
    const t=clock.getElapsedTime();
    if(!drag){vy*=.95;vx*=.95;ry+=vy+.004;rx=clamp(rx+vx)}
    rig.rotation.set(rx,ry,0);
    rgb.forEach((m,i)=>m.color.setHSL((.9+.07*Math.sin(t*.8+i))%1,1,.65));
    drawScreen(t);
    fans.forEach(f=>f.rotation.x+=.14);
    renderer.render(scene,camera);
  })();
})();

document.getElementById("year").textContent=new Date().getFullYear();
</script>
</body>
</html>