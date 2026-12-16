<!DOCTYPE html>  
<html lang="ru">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">  
<title>Goldushka 3D NY 2027</title>  
<style>  
*{box-sizing:border-box;user-select:none;-webkit-user-select:none;font-family:sans-serif}  
body{margin:0;overflow:hidden;background:#111;color:#fff}  
canvas{display:block;width:100vw;height:100vh;touch-action:none}  
.hide{display:none!important}  
#lob{position:fixed;inset:0;background:linear-gradient(135deg,#14171d,#263238);display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:50;padding:12px}  
#lob h1{margin:0 0 6px;font-size:25px;color:#00f2fe;letter-spacing:1px;text-shadow:0 0 10px #0984e3}  
#stat{background:rgba(0,0,0,.55);border:1px solid #555;padding:6px 14px;border-radius:12px;margin-bottom:8px;font-size:13px;text-align:center}  
.gld{color:#f1c40f;font-weight:900}  
.lbtn{width:265px;padding:10px;margin:4px;border:none;border-radius:11px;font-size:13px;font-weight:700;color:#fff;text-transform:uppercase;cursor:pointer}  
.lbtn:active{transform:scale(.96)}  
#b-go{background:#27ae60;font-size:16px;padding:12px}  
#b-sh{background:linear-gradient(45deg,#f39c12,#e67e22);color:#111}  
#b-eq{background:linear-gradient(45deg,#8e44ad,#e84393)}  
#b-st{background:linear-gradient(45deg,#2980b9,#3498db)}  
#b-md{background:linear-gradient(45deg,#c0392b,#e74c3c)}  
#b-mp{background:linear-gradient(45deg,#16a085,#1abc9c)}  
.mod{position:fixed;inset:0;background:rgba(15,18,24,.96);z-index:70;display:flex;flex-direction:column;align-items:center;padding:12px;overflow-y:auto}  
.mbox{width:100%;max-width:440px;display:flex;flex-direction:column;align-items:center}  
.mhead{width:100%;display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}  
.b-bk{background:#c0392b;border:none;color:#fff;padding:7px 12px;border-radius:9px;font-weight:700;font-size:12px;cursor:pointer}  
.cbtn{width:100%;padding:9px;margin:3px 0;border:none;border-radius:10px;font-weight:700;font-size:13px;cursor:pointer;color:#fff}  
.grid{display:grid;grid-template-columns:1fr 1fr;gap:6px;width:100%;margin:6px 0}  
.card{background:#1e272e;border:2px solid #485460;border-radius:10px;padding:8px;text-align:center;font-size:12px;cursor:pointer}  
.card.act{border-color:#2ecc71;background:#182c25}  
.card.lck{opacity:.55}  
.r0{border-color:#7f8c8d}.r1{border-color:#3498db}.r2{border-color:#e84393}.r3{border-color:#ff3f34}.r4{border-color:#f1c40f}  
.swch{height:12px;border-radius:6px;margin:4px 0;border:1px solid #000}  
#roulette{position:relative;width:100%;height:72px;background:#11151c;border:2px solid #f1c40f;border-radius:10px;overflow:hidden;margin-bottom:6px}  
#r-strip{display:flex;position:absolute;top:6px;left:0;height:56px;will-change:transform}  
.r-item{width:84px;height:56px;margin-right:6px;background:#1e272e;border-radius:8px;border-bottom:4px solid #7f8c8d;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:10px;font-weight:700;padding:3px;text-align:center;flex-shrink:0}  
#r-pin{position:absolute;top:0;bottom:0;left:50%;width:3px;background:#f1c40f;box-shadow:0 0 8px #f1c40f;transform:translateX(-50%);z-index:5}  
#c-bar{position:fixed;top:0;left:0;right:0;background:rgba(0,0,0,.92);padding:8px 12px;display:flex;justify-content:space-between;align-items:center;z-index:80;border-bottom:2px solid #2ecc71}  
#hud{position:fixed;top:10px;left:12px;right:12px;display:flex;justify-content:space-between;align-items:center;z-index:10;pointer-events:none}  
.hbox{background:rgba(0,0,0,.65);padding:6px 10px;border-radius:10px;font-size:13px;font-weight:700;border:1px solid #555}  
#ex{pointer-events:auto;background:#c0392b;border:1px solid #fff;color:#fff;padding:6px 11px;border-radius:10px;font-weight:700;font-size:12px;cursor:pointer}  
#joy{position:fixed;bottom:20px;left:24px;width:112px;height:112px;background:rgba(255,255,255,.15);border:2px solid #888;border-radius:50%;z-index:20;touch-action:none}  
#stk{position:absolute;top:32px;left:32px;width:44px;height:44px;background:#ddd;border-radius:50%;pointer-events:none}  
#look{position:fixed;top:0;right:0;width:65%;height:100%;z-index:5;touch-action:none}  
.btn{position:fixed;border-radius:50%;color:#fff;font-weight:700;display:flex;justify-content:center;align-items:center;z-index:20;border:2px solid #fff;touch-action:none}  
#fire{bottom:20px;right:24px;width:80px;height:80px;background:rgba(231,76,60,.85);font-size:15px}  
#jmp{bottom:30px;right:114px;width:56px;height:56px;background:rgba(46,204,113,.85);font-size:11px}  
#rel{bottom:112px;right:36px;width:52px;height:52px;background:rgba(243,156,18,.85);font-size:17px}  
#scp{bottom:112px;right:36px;width:54px;height:54px;background:rgba(52,152,219,.88);font-size:11px;display:none}  
#atk2{bottom:112px;right:32px;width:58px;height:58px;background:rgba(192,57,43,.9);font-size:11px;display:none}  
#insp{bottom:112px;right:98px;width:56px;height:56px;background:rgba(155,89,182,.85);font-size:10px}  
#wb{position:fixed;bottom:14px;left:50%;transform:translateX(-50%);display:flex;gap:8px;z-index:20}  
.ws{padding:9px 14px;background:rgba(0,0,0,.75);border:2px solid #7f8c8d;border-radius:10px;font-weight:700;font-size:13px;color:#ccc;cursor:pointer}  
.ws.act{border-color:#f1c40f;color:#fff;background:rgba(241,196,15,.3)}  
#hs-msg{position:fixed;top:24%;left:50%;transform:translateX(-50%);color:#ff3f34;font-size:22px;font-weight:900;letter-spacing:2px;text-shadow:0 2px 6px #000;pointer-events:none;z-index:15;opacity:0;transition:opacity .15s}  
#rnd-msg{position:fixed;top:38%;left:50%;transform:translate(-50%,-50%);color:#f1c40f;font-size:24px;font-weight:900;letter-spacing:1px;text-shadow:0 2px 8px #000;pointer-events:none;z-index:18;text-align:center}  
</style>  
</head>  
<body>  
<div id="lob">  
 <h1>❄️ GOLDUSHKA NY 2027 ❄️</h1>  
 <div id="stat">  
  💰 Голда: <span class="gld" id="gld">100</span> G | 🏆 Рекорд: <b id="best">0</b>  
  <div id="lres" style="color:#2ecc71;margin-top:4px;font-size:12px"></div>  
 </div>  
 <button class="lbtn" id="b-go">▶️ ИГРАТЬ</button>  
 <button class="lbtn" id="b-sh">📦 МАГАЗИН И СКИНЫ</button>  
 <button class="lbtn" id="b-eq">🔫 СНАРЯЖЕНИЕ</button>  
 <button class="lbtn" id="b-st">⚙️ НАСТРОЙКИ</button>  
 <button class="lbtn" id="b-md">⚔️ РЕЖИМ: <span id="md-n">8 Раундов</span></button>  
 <button class="lbtn" id="b-mp">🗺️ КАРТА: <span id="mp-n">Dust</span></button>  
</div>  
<div id="m-sh" class="mod hide">  
 <div class="mbox">  
  <div class="mhead">  
   <span>💰 <b class="gld" id="sgld">100</b> G</span>  
   <b style="color:#f1c40f">МАГАЗИН</b>  
   <button class="b-bk" id="bk-sh">⬅️ НАЗАД</button>  
  </div>  
  <div id="roulette" class="hide"><div id="r-pin"></div><div id="r-strip"></div></div>  
  <div id="cdrop" style="width:100%;min-height:42px;padding:8px;background:#1e272e;border-radius:10px;margin-bottom:6px;font-size:12px;text-align:center;color:#00ffcc;border:1px solid #485460">Открывай кейсы! Редкие скины падают реже!</div>  
  <button class="cbtn" id="b-opn" style="background:#27ae60">📦 ОТКРЫТЬ КЕЙС (50 G)</button>  
  <button class="cbtn" id="b-prm" style="background:#8e44ad">🎁 ПРОМОКОД GOLD (+150 G)</button>  
  <button class="cbtn" id="b-ghd" style="background:#2980b9">🧤 ПЕРЧАТКИ: <span id="ghd-n">Ледяные</span></button>  
  <div style="font-size:12px;color:#bbb;margin-top:8px">🎨 КОЛЛЕКЦИЯ СКИНОВ (24):</div>  
  <div class="grid" id="sk-list"></div>  
  <button class="b-bk" id="bk-sh2" style="width:100%;padding:10px;margin-top:6px">⬅️ НАЗАД В ЛОББИ</button>  
 </div>  
</div>  
<div id="m-eq" class="mod hide">  
 <div class="mbox">  
  <div class="mhead">  
   <span>СНАРЯЖЕНИЕ</span>  
   <button class="b-bk" id="bk-eq">⬅️ НАЗАД</button>  
  </div>  
  <div style="font-size:12px;color:#bbb">🔫 ОСНОВНОЕ ОРУЖИЕ:</div>  
  <div class="grid" id="wp-list"></div>  
  <div style="font-size:12px;color:#bbb;margin-top:8px">🔪 НОЖ (ОТКРЫВАЮТСЯ В КЕЙСАХ):</div>  
  <div class="grid" id="kn-list"></div>  
  <button class="b-bk" id="bk-eq2" style="width:100%;padding:10px;margin-top:6px">⬅️ НАЗАД В ЛОББИ</button>  
 </div>  
</div>  
<div id="m-st" class="mod hide">  
 <div class="mbox">  
  <div class="mhead">  
   <span>⚙️ НАСТРОЙКИ</span>  
   <button class="b-bk" id="bk-st">⬅️ НАЗАД</button>  
  </div>  
  <button class="cbtn" id="b-hnd" style="background:#2980b9">🖐️ РУКА: <span id="hnd-n">Правая</span></button>  
  <button class="cbtn" id="b-cst" style="background:#16a085">🎛️ КАСТОМИЗАЦИЯ КНОПОК</button>  
  <button class="cbtn" id="b-rst" style="background:#7f8c8d">🔄 СБРОС ПОЗИЦИЙ КНОПОК</button>  
  <button class="cbtn" id="b-mus" style="background:#e67e22">🎵 МУЗЫКА В ЛОББИ: <span id="mus-n">ВКЛ</span></button>  
 </div>  
</div>  
<div id="gam" class="hide">  
 <div id="c-bar" class="hide">  
  <span style="font-size:12px;color:#2ecc71;font-weight:700">Перетащи кнопки!</span>  
  <button class="b-bk" id="c-sv" style="background:#27ae60">ГОТОВО</button>  
 </div>  
 <div id="hud">  
  <div class="hbox">  
   ❤️<span id="hp">100</span> 🔫<span id="am">30</span> 💀<span id="kl">0</span> 💰<span id="hg" class="gld">100</span>  
   <span id="rbox">🚩<span id="rn">1/8</span> ⭐<span id="sc">0:0</span></span>  
  </div>  
  <button id="ex">В ЛОББИ</button>  
 </div>  
 <div id="hs-msg">HEADSHOT! +10G</div>  
 <div id="rnd-msg"></div>  
 <div id="joy" class="drg"><div id="stk"></div></div>  
 <div id="look"></div>  
 <div id="wb" class="drg">  
  <div class="ws act" id="w1">1. АКР</div>  
  <div class="ws" id="w2">2. Керамбит</div>  
 </div>  
 <div id="fire" class="btn drg">ОГОНЬ</div>  
 <div id="jmp" class="btn drg">ПРЫГ</div>  
 <div id="rel" class="btn drg">R</div>  
 <div id="scp" class="btn drg">ЗУМ</div>  
 <div id="atk2" class="btn drg">УДАР 2</div>  
 <div id="insp" class="btn drg">ОСМОТР</div>  
 <canvas id="cv"></canvas>  
</div>  
<script>  
const $=id=>document.getElementById(id);  
const cv=$('cv'),ctx=cv.getContext('2d',{alpha:false});  
const joy=$('joy'),stk=$('stk'),lk=$('look'),fb=$('fire');  
const hsEl=$('hs-msg'),rnEl=$('rnd-msg');  
let W=800,H=400,skyG=null,flrG=null;  
const snow=[];  
for(let i=0;i<70;i++)snow.push({x:Math.random()*1100,y:Math.random()*620,r:1+Math.random()*2.2,s:22+Math.random()*35,d:Math.random()*6.28});  
  
function rsz(){  
 W=cv.width=Math.min(1100,innerWidth);H=cv.height=Math.min(620,innerHeight);  
 skyG=ctx.createLinearGradient(0,0,0,H*.6);skyG.addColorStop(0,'#1e6091');skyG.addColorStop(1,'#90e0ef');  
 flrG=ctx.createLinearGradient(0,H*.4,0,H);flrG.addColorStop(0,'#6c757d');flrG.addColorStop(1,'#212529');  
}  
addEventListener('resize',rsz);rsz();  
let best=0,gold=100,promoUsed=false,ownSk=[0],ownKn=[0];  
let leftHand=false,btnPos={},editMode=false,spinLock=false;  
try{  
 best=Number(localStorage.getItem('gd_b')||0);  
 const sg=localStorage.getItem('gd_g');if(sg!==null)gold=Number(sg);  
 promoUsed=localStorage.getItem('gd_p')==='1';  
 const os=JSON.parse(localStorage.getItem('gd_sk')||'[0]');if(os.length)ownSk=os;  
 const ok=JSON.parse(localStorage.getItem('gd_kn')||'[0]');if(ok.length)ownKn=ok;  
 leftHand=localStorage.getItem('gd_lh')==='1';  
 btnPos=JSON.parse(localStorage.getItem('gd_bp')||'{}');  
}catch(e){}  
  
function save(){  
 $('best').innerText=best;$('gld').innerText=gold;$('sgld').innerText=gold;$('hg').innerText=gold;  
 $('hnd-n').innerText=leftHand?'Левая':'Правая';  
 try{  
  localStorage.setItem('gd_b',best);localStorage.setItem('gd_g',gold);localStorage.setItem('gd_p',promoUsed?'1':'0');  
  localStorage.setItem('gd_sk',JSON.stringify(ownSk));localStorage.setItem('gd_kn',JSON.stringify(ownKn));  
  localStorage.setItem('gd_lh',leftHand?'1':'0');localStorage.setItem('gd_bp',JSON.stringify(btnPos));  
 }catch(e){}  
}  
function applyBtns(){  
 document.querySelectorAll('.drg').forEach(el=>{  
  const p=btnPos[el.id];  
  if(p){el.style.left=p.x+'px';el.style.top=p.y+'px';el.style.right='auto';el.style.bottom='auto';el.style.transform='none';}  
  else{el.style.left='';el.style.top='';el.style.right='';el.style.bottom='';el.style.transform='';}  
 });  
}  
  
let ac=null,nbuf=null;  
function initAudio(){  
 if(!ac){const C=window.AudioContext||window.webkitAudioContext;ac=new C();const sr=ac.sampleRate;nbuf=ac.createBuffer(1,sr*.3,sr);const d=nbuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;}  
 if(ac.state==='suspended')ac.resume();  
}  
function snd(a,b,d,t,v,dl){  
 try{  
  initAudio();const o=ac.createOscillator(),g=ac.createGain(),now=ac.currentTime+(dl||0);  
  o.type=t||'sawtooth';o.frequency.setValueAtTime(a,now);o.frequency.exponentialRampToValueAtTime(b,now+d);  
  g.gain.setValueAtTime(v||.2,now);g.gain.exponentialRampToValueAtTime(.01,now+d);  
  o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+d);  
 }catch(e){}  
}  
function sndShot(vol,awp){  
 try{  
  initAudio();const now=ac.currentTime,v=vol||.32,ns=ac.createBufferSource();ns.buffer=nbuf;  
  const flt=ac.createBiquadFilter();flt.type='bandpass';flt.frequency.setValueAtTime(awp?520:950,now);flt.frequency.exponentialRampToValueAtTime(awp?90:220,now+.12);  
  const ng=ac.createGain();ng.gain.setValueAtTime(v*1.3,now);ng.gain.exponentialRampToValueAtTime(.01,now+.13);  
  ns.connect(flt);flt.connect(ng);ng.connect(ac.destination);ns.start(now);ns.stop(now+.13);  
  snd(awp?120:190,32,.1,'sawtooth',v,0);snd(520,90,.04,'square',v*.45,0);  
 }catch(e){}  
}  
const sndStep=()=>snd(125,52,.06,'triangle',.11,0);  
function sndMag(out){if(out){snd(480,220,.07,'square',.18,0);snd(310,160,.09,'triangle',.15,.06);}else{snd(260,640,.06,'square',.2,0);snd(820,420,.08,'triangle',.22,.05);}}  
function sndStart(){snd(440,554,.1,'triangle',.18,0);snd(554,659,.1,'triangle',.18,.11);snd(659,880,.18,'triangle',.22,.22);}  
function sndKill(){snd(587,880,.12,'sine',.24,0);snd(880,1174,.22,'triangle',.26,.09);}  
function sndHS(){snd(1200,1800,.08,'sine',.28,0);snd(1600,2200,.14,'triangle',.25,.05);}  
function sndLose(){snd(330,220,.25,'sawtooth',.24,0);snd(220,146,.28,'sawtooth',.24,.22);snd(146,73,.45,'sawtooth',.26,.45);}  
  
let bgmOn=true,bgmT=null,bgmStep=0;  
const LC_NOTES=[  
 [659,2],[659,1],[587,2],[440,1],[659,1],[659,1],[740,1],[587,3],  
 [587,1],[587,1],[659,1],[740,1],[587,2],[494,1],[554,1],[587,1],[554,1],[494,2],  
 [740,2],[659,3],[494,1],[659,1],[740,1],[740,1],[659,1],[587,3],  
 [587,1],[659,1],[740,1],[659,1],[587,1],[659,1],[587,1],[554,1],[587,3]  
];  
function stopBgm(){if(bgmT){clearTimeout(bgmT);bgmT=null;}}  
function playBgmStep(){  
 if(!bgmOn||play){stopBgm();return;}  
 try{  
  initAudio();  
  const [freq,len]=LC_NOTES[bgmStep%LC_NOTES.length];  
  bgmStep++;  
  const o=ac.createOscillator(),g=ac.createGain(),now=ac.currentTime,dur=len*.26;  
  o.type='triangle';o.frequency.setValueAtTime(freq,now);  
  g.gain.setValueAtTime(.08,now);g.gain.exponentialRampToValueAtTime(.005,now+dur);  
  o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+dur);  
  bgmT=setTimeout(playBgmStep,dur*1000+30);  
 }catch(e){}  
}  
function startBgm(){if(bgmOn&&!play&&!bgmT)playBgmStep();}  
function sndRndStart(){  
 snd(330,440,.08,'sawtooth',.2,0);  
 snd(440,554,.08,'sawtooth',.2,.09);  
 snd(659,880,.18,'triangle',.25,.18);  
}  
  
const SK=[  
 {n:'Standard',r:0,a1:'#576574',a2:'#2f3640',a3:'#8395a7',kTop:'#f1f2f6',kMid:'#a4b0be',kBot:'#2f3542',ring:'#7f8fa6'},  
 {n:'Камуфляж',r:0,a1:'#556b2f',a2:'#3b4d23',a3:'#8b7355',kTop:'#a3b86c',kMid:'#556b2f',kBot:'#2e3b18',ring:'#8b7355'},  
 {n:'Песчаный',r:0,a1:'#d2b48c',a2:'#a0825a',a3:'#6e573b',kTop:'#f5deb3',kMid:'#d2b48c',kBot:'#8b7355',ring:'#d2b48c'},  
 {n:'Графит',r:0,a1:'#353b48',a2:'#1e272e',a3:'#718093',kTop:'#dcdde1',kMid:'#718093',kBot:'#1e272e',ring:'#718093'},  
 {n:'Арктика',r:0,a1:'#dcdde1',a2:'#7f8fa6',a3:'#353b48',kTop:'#ffffff',kMid:'#dcdde1',kBot:'#718093',ring:'#dcdde1'},  
 {n:'Уголь',r:0,a1:'#2f3640',a2:'#191c22',a3:'#e67e22',kTop:'#7f8fa6',kMid:'#2f3640',kBot:'#111111',ring:'#e67e22'},  
 {n:'Гипнотик',r:1,a1:'#ecf0f1',a2:'#111111',a3:'#576574',kTop:'#ffffff',kMid:'#7f8fa6',kBot:'#111111',ring:'#ffffff'},  
 {n:'Snowflake',r:1,a1:'#dff9fb',a2:'#7ed6df',a3:'#22a6b3',kTop:'#ffffff',kMid:'#c7ecee',kBot:'#4834d4',ring:'#00f2fe'},  
 {n:'Candy Cane',r:1,a1:'#ff4757',a2:'#f1f2f6',a3:'#2ed573',kTop:'#ffffff',kMid:'#ff4757',kBot:'#2ed573',ring:'#ff4757'},  
 {n:'Синий глянец',r:1,a1:'#0984e3',a2:'#00cec9',a3:'#192a56',kTop:'#74b9ff',kMid:'#0984e3',kBot:'#192a56',ring:'#00cec9'},  
 {n:'Изумруд',r:1,a1:'#00b894',a2:'#006266',a3:'#1e272e',kTop:'#55efc4',kMid:'#00b894',kBot:'#004d40',ring:'#55efc4'},  
 {n:'Поверхн. закалка',r:1,a1:'#3498db',a2:'#f1c40f',a3:'#8e44ad',kTop:'#70ffff',kMid:'#f1c40f',kBot:'#2980b9',ring:'#f1c40f'},  
 {n:'Азимов',r:2,a1:'#ecf0f1',a2:'#ff6b00',a3:'#1e272e',kTop:'#ffffff',kMid:'#ff6b00',kBot:'#2f3640',ring:'#ff6b00'},  
 {n:'Градиент',r:2,a1:'#ff0080',a2:'#ff8c00',a3:'#7928ca',kTop:'#fff200',kMid:'#ff0080',kBot:'#7928ca',ring:'#ff8c00'},  
 {n:'Santa Claus',r:2,a1:'#d63031',a2:'#ffffff',a3:'#2d3436',kTop:'#ffffff',kMid:'#ff4757',kBot:'#b33939',ring:'#f1c40f'},  
 {n:'Neon Rider',r:2,a1:'#ff2a85',a2:'#00f2fe',a3:'#3b185f',kTop:'#70ffff',kMid:'#ff2a85',kBot:'#240b36',ring:'#00f2fe'},  
 {n:'Wild Lotus',r:2,a1:'#27ae60',a2:'#ff4757',a3:'#d35400',kTop:'#ff6b81',kMid:'#2ed573',kBot:'#1e3799',ring:'#ff4757'},  
 {n:'Bloodsport',r:2,a1:'#e74c3c',a2:'#ecf0f1',a3:'#1e272e',kTop:'#fff',kMid:'#ff3f34',kBot:'#1e272e',ring:'#f1c40f'},  
 {n:'Кровавая паутина',r:3,wb:true,a1:'#b30000',a2:'#4d0000',a3:'#111111',kTop:'#ff3f34',kMid:'#a30000',kBot:'#1f0000',ring:'#ff1e1e'},  
 {n:'Nebula NY',r:3,nb:true,a1:'#8e44ad',a2:'#ff00aa',a3:'#19002e',kTop:'#ff79c6',kMid:'#be2edd',kBot:'#2c003e',ring:'#00f2fe'},  
 {n:'Frostbite 2027',r:3,a1:'#00f2fe',a2:'#4facfe',a3:'#0a3d62',kTop:'#ffffff',kMid:'#00f2fe',kBot:'#0984e3',ring:'#70ffff'},  
 {n:'Gold NY 2027',r:3,a1:'#f9ca24',a2:'#f0932b',a3:'#130f40',kTop:'#fff200',kMid:'#f9ca24',kBot:'#eb4d4b',ring:'#fff200'},  
 {n:'The Empress',r:3,a1:'#f1c40f',a2:'#192a56',a3:'#c0392b',kTop:'#fff200',kMid:'#e1b12c',kBot:'#192a56',ring:'#c0392b'},  
 {n:'Радужный',r:3,rb:true,a1:'#ff0055',a2:'#00ffcc',a3:'#7000ff',kTop:'#fff',kMid:'#ff00aa',kBot:'#00ccff',ring:'#00ffcc'}  
];  
const RCOL=['#95a5a6','#3498db','#e84393','#ff3f34','#f1c40f'];  
const RNAM=['Обычный','Редкий','Мифический','Легендарный','НОЖ'];  
const KLIST=[{id:'kn',name:'Керамбит'},{id:'bf',name:'Бабочка'},{id:'m9',name:'M9 Bayonet'},{id:'sd',name:'Тычки'}];  
const GUNS=[{id:'ak',name:'АКР',max:30,cd:125,bd:35,hd:100},{id:'dg',name:'Deagle',max:7,cd:280,bd:55,hd:140},{id:'awp',name:'AWP',max:5,cd:950,bd:110,hd:250}];  
let si=0,ki=0,gi=0,selK='kn',iceGlove=true,mode=0,sdH=0,scoped=false;save();  
const MAPS=[  
 {name:'Dust',px:2.5,py:2.5,d:"1111111111111111100000033000000110022000000440011002200000044001100000000000000110000033300000011000030000002001130000300044000113000000004400011000000000000001100440000002200110044000000220011000000330000001100200000000000110000000000000011111111111111111"},  
 {name:'Arena',px:2.5,py:2.5,d:"4444444444444444400000000000000440022000000220044002000000002004400000033000000440000000000000044000300220030004400030022003000440000000000000044000000330000004400200000000200440022000000220044000000000000004400000444400000440000000000000044444444444444444"},  
 {name:'Mirage',px:2.5,py:13.5,d:"55555555555555555000066000000005502000000000002550000055000000055505555005550555500000000000000550020000000006655000000550000005500000055000002555505500000550555500000020000000550066000000000055000005555000005500000000000002550000000006600055555555555555555"}  
];  
let mi=0;  
function cell(x,y){if(x<0||x>=16||y<0||y>=16)return 1;return Number(MAPS[mi].d.charAt(y*16+x));}  
const wall=(x,y)=>cell(Math.floor(x),Math.floor(y))>0;  
const WTEX={};  
function mkTex(){  
 const sz=128;  
 for(let t=1;t<=6;t++){  
  const c=document.createElement('canvas');c.width=sz;c.height=sz;const g=c.getContext('2d');  
  if(t===1){g.fillStyle='#7f8c8d';g.fillRect(0,0,sz,sz);g.fillStyle='rgba(0,0,0,.18)';for(let i=0;i<300;i++)g.fillRect(Math.random()*sz,Math.random()*sz,2,2);g.fillStyle='#5d6d7e';g.fillRect(0,0,sz,8);g.fillRect(0,sz-8,sz,8);}  
  else if(t===2){g.fillStyle='#a06935';g.fillRect(0,0,sz,sz);g.strokeStyle='#5c3a1a';g.lineWidth=10;g.strokeRect(5,5,sz-10,sz-10);g.beginPath();g.moveTo(8,8);g.lineTo(sz-8,sz-8);g.stroke();}  
  else if(t===3){g.fillStyle='#7b241c';g.fillRect(0,0,sz,sz);for(let r=0;r<8;r++){const off=(r%2)*16;for(let col=-1;col<4;col++){g.fillStyle=(r+col)%2?'#a93226':'#922b21';g.fillRect(col*32+off+1,r*16+1,30,14);}}}  
  else if(t===4){g.fillStyle='#2471a3';g.fillRect(0,0,sz,sz);g.fillStyle='rgba(255,255,255,.12)';for(let x=0;x<sz;x+=16)g.fillRect(x,0,6,sz);}  
  else if(t===5){const gr=g.createLinearGradient(0,0,0,sz);gr.addColorStop(0,'#f9e79f');gr.addColorStop(1,'#d4ac0d');g.fillStyle=gr;g.fillRect(0,0,sz,sz);}  
  else{g.fillStyle='#1e8449';g.fillRect(0,0,sz,sz);g.fillStyle='#27ae60';for(let i=0;i<180;i++){g.beginPath();g.arc(Math.random()*sz,Math.random()*sz,6,0,6.28);g.fill();}}  
  WTEX[t]=c;  
 }  
}  
mkTex();  
  
let play=false,px=2.5,py=2.5,pz=0,vz=0,ang=.75,pt=0,hp=100,am=30,kl=0;  
let wp='ak',rec=0,fls=0,rel=0,fir=false,ls=0,bob=0,dmg=0,stepT=0,hsT=0,mvSpd=0,hitM=0;  
let swg1=0,swg2=0,spn=0,spnType=0,spnDur=1,drawT=0,lastKnife=-1,rnd=1,pW=0,bW=0,rndWait=0;  
let bots=[],dmgNums=[],jv={x:0,y:0},jid=null,lid=null,fid=null;  
const shells=[],sparks=[],keys={};  
  
function renderShop(){  
 const gh=$('ghd-n');if(gh)gh.innerText=iceGlove?'Ледяные':'Обычные';  
 const box=$('sk-list');box.innerHTML='';  
 SK.forEach((s,i)=>{  
  const has=ownSk.includes(i),d=document.createElement('div');  
  d.className=`card r${s.r}`+(si===i?' act':'')+(has?'':' lck');  
  const bg=s.rb?'linear-gradient(90deg,#f05,#0fc,#70f)':`linear-gradient(90deg,${s.a1},${s.a2})`;  
  d.innerHTML=`<b style="color:${RCOL[s.r]}">${s.n}</b><div class="swch" style="background:${bg}"></div><div style="font-size:10px">${si===i?'✅ ВЫБРАНО':(has?'НАДЕТЬ':'🔒 '+RNAM[s.r])}</div>`;  
  d.onclick=()=>{if(!has||spinLock){$('cdrop').innerText='Выбей в кейсе!';return;}si=i;snd(600,900,.08,'triangle',.15);renderShop();};  
  box.appendChild(d);  
 });  
}  
function rollDrop(){  
 const roll=Math.random()*100;  
 if(roll<3)return{t:'kn',idx:Math.floor(Math.random()*KLIST.length),r:4};  
 const rar=roll<45?0:(roll<75?1:(roll<92?2:3));  
 const pool=SK.map((s,i)=>s.r===rar?i:-1).filter(i=>i>=0);  
 return{t:'sk',idx:pool[Math.floor(Math.random()*pool.length)],r:rar};  
}  
function renderEquip(){  
 const wb=$('wp-list');wb.innerHTML='';  
 GUNS.forEach((g,i)=>{  
  const d=document.createElement('div');d.className='card'+(gi===i?' act':'');  
  d.innerHTML=`<b>🔫 ${g.name}</b><div style="font-size:10px;color:#aaa">Урон: ${g.bd}/${g.hd} | Патр: ${g.max}</div><div style="font-size:10px;margin-top:3px">${gi===i?'✅ ВЫБРАНО':'ВЫБРАТЬ'}</div>`;  
  d.onclick=()=>{gi=i;snd(520,820,.08,'triangle',.15);renderEquip();};  
  wb.appendChild(d);  
 });  
 const kb=$('kn-list');kb.innerHTML='';  
 KLIST.forEach((k,i)=>{  
  const has=ownKn.includes(i),d=document.createElement('div');  
  d.className='card r4'+(ki===i?' act':'')+(has?'':' lck');  
  d.innerHTML=`<b>🔪 ${k.name}</b><div style="font-size:10px;margin-top:4px">${ki===i?'✅ ВЫБРАНО':(has?'НАДЕТЬ':'🔒 В КЕЙСЕ')}</div>`;  
  d.onclick=()=>{if(!has)return;ki=i;selK=k.id;snd(700,1100,.09,'sine',.16);renderEquip();};  
  kb.appendChild(d);  
 });  
}  
function showRnd(txt){rnEl.innerText=txt;rnEl.style.opacity=1;setTimeout(()=>{rnEl.style.opacity=0},1600);}  
function mkBot(){  
 let bx=10.5,by=10.5;  
 for(let k=0;k<90;k++){  
  let tx=1.5+Math.random()*13,ty=1.5+Math.random()*13,d=Math.hypot(tx-px,ty-py),ok=!wall(tx,ty)&&d>4.5;  
  for(let o of bots)if(o.hp>0&&Math.hypot(tx-o.x,ty-o.y)<2.2)ok=false;  
  if(ok){bx=tx;by=ty;break;}  
 }  
 return{x:bx,y:by,hp:100,cd:.9+Math.random()*.8,hit:0,bm:0,wk:Math.random()*6,pa:Math.random()*6.28,pt:1+Math.random()*2};  
}  
function spwBots(){bots=[];const cnt=mode===1?1:3;for(let n=0;n<cnt;n++)bots.push(mkBot());}  
function startRnd(num){  
 rnd=num;scoped=false;px=MAPS[mi].px;py=MAPS[mi].py;pz=0;vz=0;  
 ang=MAPS[mi].name==='Mirage'?-.75:.75;pt=0;hp=100;am=GUNS[gi].max;rel=0;fir=false;dmg=0;  
 shells.length=0;sparks.length=0;dmgNums.length=0;spwBots();  
 $('hp').innerText=hp;$('am').innerText=am;$('rbox').style.display=mode===1?'none':'inline';  
 if(mode===0){$('rn').innerText=rnd+'/8';$('sc').innerText=pW+':'+bW;showRnd('РАУНД '+rnd);}else showRnd('ДУЭЛЬ 1V1');  
 sndRndStart();  
}  
function goGame(){  
 stopBgm();initAudio();kl=0;pW=0;bW=0;hsT=0;rndWait=0;$('kl').innerText=kl;  
 $('w1').innerText='1. '+GUNS[gi].name;$('w2').innerText='2. '+KLIST[ki].name;  
 swp(GUNS[gi].id);$('lob').classList.add('hide');$('gam').classList.remove('hide');  
 applyBtns();rsz();startRnd(1);play=true;  
}  
function toLob(msg){  
 play=false;fir=false;scoped=false;editMode=false;$('c-bar').classList.add('hide');  
 jid=null;lid=null;fid=null;jv={x:0,y:0};stk.style.transform='translate(0,0)';  
 if(document.pointerLockElement)document.exitPointerLock();  
 if(kl>best)best=kl;save();$('lres').innerText=msg||'';$('gam').classList.add('hide');$('lob').classList.remove('hide');  
 startBgm();  
}  
function endRnd(win){  
 if(rndWait>0)return;  
 if(win){pW++;gold+=25;save();sndStart();}else{bW++;sndLose();}  
 $('sc').innerText=pW+':'+bW;  
 if(rnd>=8){const res=pW>bW?'ПОБЕДА В МАТЧЕ!':(pW<bW?'ПОРАЖЕНИЕ В МАТЧЕ':'НИЧЬЯ!');showRnd(res+' '+pW+':'+bW);rndWait=2.2;}  
 else{showRnd(win?'РАУНД ЗА НАМИ! +25G':'РАУНД ПРОИГРАН');rndWait=1.8;}  
}  
function doJump(){if(pz<=0&&play&&rndWait<=0&&!editMode){vz=5.2;snd(180,340,.12,'sine',.18);}}  
function pickAnim(){let n=Math.floor(Math.random()*3);if(n===lastKnife)n=(n+1)%3;lastKnife=n;return n;}  
function swp(w){  
 wp=w;drawT=1;rel=0;swg1=0;swg2=0;scoped=false;  
 const isGun=(w==='ak'||w==='dg'||w==='awp');  
 $('w1').classList.toggle('act',isGun);$('w2').classList.toggle('act',!isGun);  
 $('rel').style.display=isGun?'flex':'none';$('scp').style.display=w==='awp'?'flex':'none';$('atk2').style.display=!isGun?'flex':'none';  
 if(!isGun){spn=1;spnType=pickAnim();spnDur=spnType===1?1.35:1.15;snd(900,1500,.14,'sine',.18);}else{spn=0;snd(300,500,.1,'triangle',.15);}  
}  
function doInsp(){  
 if(rel>0)return;spn=1;  
 if(wp==='ak'||wp==='dg'||wp==='awp'){spnType=0;spnDur=2.15;snd(450,750,.14,'triangle',.16);}  
 else{spnType=pickAnim();spnDur=spnType===1?1.45:(spnType===2?1.3:1.15);snd(spnType===1?700:950,spnType===1?1650:1550,.18,'sine',.2);}  
}  
function doAtk2(){  
 if(wp==='ak'||wp==='dg'||wp==='awp'||rndWait>0||editMode)return;  
 const now=performance.now();if(now-ls<550)return;  
 ls=now;swg2=1;swg1=0;spn=0;snd(280,110,.18,'sawtooth',.25);hit(150,150,2.5);  
}  
function bindTap(id,fn){  
 const el=$(id);if(!el)return;  
 el.addEventListener('touchstart',e=>{if(editMode&&el.classList.contains('drg'))return;e.preventDefault();e.stopPropagation();fn();},{passive:false});  
 el.addEventListener('click',e=>{if(editMode&&el.classList.contains('drg'))return;e.preventDefault();fn();});  
}  
bindTap('b-go',goGame);  
bindTap('b-sh',()=>{renderShop();$('m-sh').classList.remove('hide');});  
bindTap('bk-sh',()=>{if(!spinLock)$('m-sh').classList.add('hide');});bindTap('bk-sh2',()=>{if(!spinLock)$('m-sh').classList.add('hide');});  
bindTap('b-eq',()=>{renderEquip();$('m-eq').classList.remove('hide');});  
bindTap('bk-eq',()=>$('m-eq').classList.add('hide'));bindTap('bk-eq2',()=>$('m-eq').classList.add('hide'));  
bindTap('b-st',()=>{save();$('m-st').classList.remove('hide');});  
bindTap('bk-st',()=>$('m-st').classList.add('hide'));  
bindTap('b-hnd',()=>{leftHand=!leftHand;save();snd(550,850,.08,'triangle',.15);});  
bindTap('b-cst',()=>{$('m-st').classList.add('hide');goGame();editMode=true;$('c-bar').classList.remove('hide');});  
bindTap('b-rst',()=>{btnPos={};save();applyBtns();snd(400,600,.1,'sine',.18);});  
bindTap('b-mus',()=>{  
 bgmOn=!bgmOn;$('mus-n').innerText=bgmOn?'ВКЛ':'ВЫКЛ';  
 if(bgmOn)startBgm();else stopBgm();  
});  
document.addEventListener('pointerdown',()=>{if(!play&&bgmOn&&!bgmT)startBgm();},{once:false});  
bindTap('c-sv',()=>{editMode=false;save();$('c-bar').classList.add('hide');toLob('Позиции кнопок сохранены!');});  
bindTap('b-ghd',()=>{iceGlove=!iceGlove;renderShop();snd(450,650,.08,'triangle',.15);});  
bindTap('b-opn',()=>{  
 if(spinLock)return;  
 if(gold<50){$('cdrop').innerText='❌ Не хватает голды!';return;}  
 gold-=50;save();spinLock=true;  
 const win=rollDrop(),strip=$('r-strip'),rl=$('roulette');  
 rl.classList.remove('hide');strip.innerHTML='';  
 const winPos=34,total=42;  
 for(let i=0;i<total;i++){  
  const it=i===winPos?win:rollDrop(),el=document.createElement('div');  
  el.className='r-item';el.style.borderBottomColor=RCOL[it.r];  
  if(it.t==='kn'){  
   el.innerHTML=`<span style="color:#f1c40f">🔪 ${KLIST[it.idx].name}</span><span style="font-size:8px;color:#f1c40f">НОЖ</span>`;  
  }else{  
   const s=SK[it.idx],bg=s.rb?'linear-gradient(90deg,#f05,#0fc,#70f)':`linear-gradient(90deg,${s.a1},${s.a2})`;  
   el.innerHTML=`<span style="color:${RCOL[s.r]}">${s.n}</span><div style="width:64px;height:8px;border-radius:4px;margin-top:4px;background:${bg}"></div>`;  
  }  
  strip.appendChild(el);  
 }  
 $('cdrop').innerText='🎰 Открываем кейс...';  
 const stepW=90,targetX=winPos*stepW-(rl.offsetWidth/2)+42+(Math.random()-.5)*44;  
 const t0=performance.now(),dur=3200;let lastTick=-1;  
 function animCase(now){  
  const p=Math.min(1,(now-t0)/dur),ease=1-Math.pow(1-p,3.5),curX=targetX*ease;  
  strip.style.transform=`translateX(${-curX}px)`;  
  const tick=Math.floor((curX+rl.offsetWidth/2)/stepW);  
  if(tick!==lastTick){lastTick=tick;snd(620+p*220,320,.03,'triangle',.12);}  
  if(p<1)requestAnimationFrame(animCase);  
  else{  
   spinLock=false;  
   if(win.t==='kn'){  
    const dup=ownKn.includes(win.idx);if(!dup)ownKn.push(win.idx);else gold+=40;  
    ki=win.idx;selK=KLIST[ki].id;  
    $('cdrop').innerHTML=`<b style="color:#f1c40f">🔪 ВЫПАЛ НОЖ: ${KLIST[win.idx].name}${dup?' (дубль +40G)':''}!</b>`;sndStart();  
   }else{  
    const dup=ownSk.includes(win.idx),s=SK[win.idx];if(!dup)ownSk.push(win.idx);else gold+=25;  
    si=win.idx;  
    $('cdrop').innerHTML=`<b style="color:${RCOL[s.r]}">🎨 ${RNAM[s.r]}: ${s.n}${dup?' (дубль +25G)':''}!</b>`;  
    s.r>=2?sndStart():sndKill();  
   }  
   save();renderShop();  
  }  
 }  
 requestAnimationFrame(animCase);  
});  
bindTap('b-prm',()=>{if(promoUsed){$('cdrop').innerText='Промокод уже введен!';return;}promoUsed=true;gold+=150;save();sndStart();$('cdrop').innerText='🎁 Промокод GOLD: +150G!';});  
bindTap('b-md',()=>{mode=(mode+1)%2;$('md-n').innerText=mode===0?'8 Раундов':'Дуэль 1v1';snd(550,850,.08,'triangle',.15);});  
bindTap('b-mp',()=>{mi=(mi+1)%MAPS.length;$('mp-n').innerText=MAPS[mi].name;snd(500,800,.08,'triangle',.15);});  
document.querySelectorAll('.drg').forEach(el=>{  
 let ox=0,oy=0,dr=false;  
 const st=(cx,cy)=>{if(!editMode)return;dr=true;const r=el.getBoundingClientRect();ox=cx-r.left;oy=cy-r.top;};  
 const mv=(cx,cy)=>{  
  if(!dr||!editMode)return;  
  const x=Math.max(0,Math.min(innerWidth-el.offsetWidth,cx-ox));  
  const y=Math.max(45,Math.min(innerHeight-el.offsetHeight,cy-oy));  
  el.style.left=x+'px';el.style.top=y+'px';el.style.right='auto';el.style.bottom='auto';el.style.transform='none';  
  btnPos[el.id]={x:Math.round(x),y:Math.round(y)};  
 };  
 el.addEventListener('touchstart',e=>{if(!editMode)return;e.preventDefault();e.stopPropagation();const t=e.changedTouches[0];st(t.clientX,t.clientY);},{passive:false});  
 el.addEventListener('touchmove',e=>{if(!dr)return;e.preventDefault();const t=e.changedTouches[0];mv(t.clientX,t.clientY);},{passive:false});  
 el.addEventListener('touchend',()=>{dr=false;});  
 el.addEventListener('mousedown',e=>{if(editMode)st(e.clientX,e.clientY);});  
 addEventListener('mousemove',e=>{if(dr)mv(e.clientX,e.clientY);});  
 addEventListener('mouseup',()=>{dr=false;});  
});  
bindTap('ex',()=>toLob(''));bindTap('w1',()=>swp(GUNS[gi].id));bindTap('w2',()=>swp(selK));  
bindTap('jmp',doJump);bindTap('rel',rld);bindTap('scp',()=>{if(wp==='awp')scoped=!scoped;});  
bindTap('atk2',doAtk2);bindTap('insp',doInsp);  
  
addEventListener('keydown',e=>{  
 keys[e.code]=true;if(!play||editMode)return;  
 if(e.code==='Space')doJump();if(e.code==='Digit1')swp(GUNS[gi].id);if(e.code==='Digit2')swp(selK);  
 if(e.code==='KeyR')rld();if(e.code==='KeyF')doInsp();if(e.code==='KeyE'&&wp==='awp')scoped=!scoped;  
});  
addEventListener('keyup',e=>{keys[e.code]=false;});  
function lockPtr(){if(document.pointerLockElement!==cv&&!editMode)if(cv.requestPointerLock)cv.requestPointerLock();}  
cv.addEventListener('mousedown',e=>{if(!play||editMode)return;lockPtr();if(e.button===0)fir=true;if(e.button===2){if(wp==='awp')scoped=!scoped;else doAtk2();}});  
lk.addEventListener('mousedown',e=>{if(!play||editMode)return;lockPtr();if(e.button===0)fir=true;if(e.button===2){if(wp==='awp')scoped=!scoped;else doAtk2();}});  
addEventListener('contextmenu',e=>{if(play)e.preventDefault();});  
addEventListener('mousemove',e=>{if(!play||editMode)return;if(document.pointerLockElement===cv){ang+=e.movementX*(scoped?.001:.0025);pt=Math.max(-95,Math.min(95,pt-e.movementY*(scoped?.1:.25)));}});  
fb.addEventListener('touchstart',e=>{if(editMode)return;e.preventDefault();e.stopPropagation();fid=e.changedTouches.item(0).identifier;fir=true;},{passive:false});  
fb.addEventListener('mousedown',e=>{if(!editMode){e.preventDefault();fir=true;}});  
addEventListener('mouseup',()=>{fir=false});  
function endFire(e){for(let t of e.changedTouches)if(t.identifier===fid){fid=null;fir=false;}}  
fb.addEventListener('touchend',endFire,{passive:false});fb.addEventListener('touchcancel',endFire,{passive:false});  
  
function ujoy(t){const r=joy.getBoundingClientRect();let dx=t.clientX-(r.left+r.width/2),dy=t.clientY-(r.top+r.height/2);const d=Math.hypot(dx,dy),m=34;if(d>m){dx=(dx/d)*m;dy=(dy/d)*m;}stk.style.transform=`translate(${dx}px,${dy}px)`;jv.x=dx/m;jv.y=dy/m;}  
joy.addEventListener('touchstart',e=>{if(editMode)return;e.preventDefault();if(jid===null){const t=e.changedTouches.item(0);jid=t.identifier;ujoy(t);}},{passive:false});  
joy.addEventListener('touchmove',e=>{if(editMode)return;e.preventDefault();for(let t of e.changedTouches)if(t.identifier===jid)ujoy(t);},{passive:false});  
function ejoy(e){for(let t of e.changedTouches)if(t.identifier===jid){jid=null;jv={x:0,y:0};stk.style.transform='translate(0,0)';}}  
joy.addEventListener('touchend',ejoy);joy.addEventListener('touchcancel',ejoy);  
let lx=0,ly=0;  
lk.addEventListener('touchstart',e=>{if(editMode)return;if(lid===null){const t=e.changedTouches.item(0);lid=t.identifier;lx=t.clientX;ly=t.clientY;}},{passive:false});  
lk.addEventListener('touchmove',e=>{if(editMode)return;for(let t of e.changedTouches)if(t.identifier===lid){ang+=(t.clientX-lx)*(scoped?.0018:.0045);pt=Math.max(-95,Math.min(95,pt-(t.clientY-ly)*(scoped?.2:.5)));lx=t.clientX;ly=t.clientY;}},{passive:false});  
function elook(e){for(let t of e.changedTouches)if(t.identifier===lid)lid=null;}  
lk.addEventListener('touchend',elook);lk.addEventListener('touchcancel',elook);  
function rld(){const g=GUNS[gi];if(wp!==g.id||rel>0||am===g.max)return;rel=1;spn=0;scoped=false;sndMag(true);}  
function los(x1,y1,x2,y2){const d=Math.hypot(x2-x1,y2-y1),s=Math.floor(d*8);for(let i=1;i<s;i++)if(wall(x1+(x2-x1)*(i/s),y1+(y2-y1)*(i/s)))return false;return true;}  
function addSparks(col){for(let i=0;i<7;i++)sparks.push({x:W/2+(Math.random()-.5)*14,y:H/2+(Math.random()-.5)*14,vx:(Math.random()-.5)*9,vy:(Math.random()-.5)*9-2,life:1,c:col});}  
  
function atk(){  
 if(rndWait>0||editMode)return;  
 const now=performance.now(),g=GUNS[gi];  
 if(wp===g.id){  
  if(rel>0)return;if(am<=0){rld();return;}if(now-ls<g.cd)return;  
  ls=now;am--;spn=0;$('am').innerText=am;rec=1;fls=1;if(wp==='awp')scoped=false;  
  shells.push({x:leftHand?W*.32:W*.68,y:H-115,vx:(leftHand?-1:1)*(3+Math.random()*2),vy:-6-Math.random()*2,r:0});  
  sndShot(.3,wp==='awp');if(!hit(g.hd,g.bd,32))addSparks('#f1c40f');  
 }else{  
  if(now-ls<320)return;ls=now;swg1=1;swg2=0;spn=0;sdH=1-sdH;  
  snd(650,250,.11,'sine',.2);hit(100,55,2.7);  
 }  
}  
function hit(hd,bd,rng){  
 const fov=scoped?.45:1.25,proj=scoped?W*1.65:W*.62,hor=H/2+pt;  
 let tgt=null,isHead=false,isLeg=false;  
 const sorted=[...bots].sort((a,b)=>Math.hypot(a.x-px,a.y-py)-Math.hypot(b.x-px,b.y-py));  
 for(let b of sorted){  
  if(b.hp<=0)continue;  
  const dx=b.x-px,dy=b.y-py,d=Math.hypot(dx,dy);if(d>rng||!los(px,py,b.x,b.y))continue;  
  let ad=Math.atan2(dy,dx)-ang;while(ad>Math.PI)ad-=Math.PI*2;while(ad<-Math.PI)ad+=Math.PI*2;  
  if(Math.abs(ad)>=.85)continue;  
  const perp=Math.max(.15,d*Math.cos(ad)),sx=W/2+(ad/fov)*W,wh=proj/perp,bh=wh*.92,bw=bh*.52;  
  const byP=hor+wh*(.5+pz)-bh*.02,headY=byP-bh*.96,headR=Math.max(12,bw*.34);  
  if(Math.hypot(W/2-sx,H/2-headY)<=headR){tgt=b;isHead=true;break;}  
  const topB=byP-bh*.88,botB=byP+4,halfW=Math.max(16,bw*.56);  
  if(Math.abs(W/2-sx)<=halfW&&H/2>=topB&&H/2<=botB){tgt=b;isLeg=(H/2>byP-bh*.42);break;}  
 }  
 if(!tgt)return false;  
 const dealt=isHead?hd:(isLeg?Math.round(bd*.75):bd);  
 tgt.hp-=dealt;tgt.hit=6;hitM=1;addSparks(isHead?'#ff3f34':'#ffa502');  
 dmgNums.push({x:W/2+(Math.random()-.5)*24,y:H/2-18,v:'-'+dealt+(isHead?' HS!':''),c:isHead?'#ff3f34':'#f1c40f',l:1});  
 if(isHead){hsT=.75;sndHS();}else snd(550,850,.06,'sine',.18);  
 if(tgt.hp<=0){kl++;$('kl').innerText=kl;gold+=isHead?10:5;save();sndKill();if(mode===1)bots=[mkBot()];else if(!bots.some(b=>b.hp>0))endRnd(true);}  
 return true;  
}  
if(!ctx.roundRect)ctx.roundRect=function(x,y,w,h){this.rect(x,y,w,h);};  
function drawSpikes(x,y){  
 if(!iceGlove)return;  
 ctx.fillStyle='#70ffff';ctx.strokeStyle='#0984e3';ctx.lineWidth=1.5;  
 const pts=[[0,0,18,-16],[14,14,34,-2],[28,28,48,14]];  
 for(let p of pts){ctx.beginPath();ctx.moveTo(x+p[0]-5,y+p[1]+5);ctx.lineTo(x+p[2],y+p[3]);ctx.lineTo(x+p[0]+7,y+p[1]-4);ctx.closePath();ctx.fill();ctx.stroke();}  
}  
function drawWeb(cx,cy,r){  
 ctx.save();  
 const g=ctx.createRadialGradient(cx,cy,2,cx,cy,r);  
 g.addColorStop(0,'rgba(255,40,40,.28)');g.addColorStop(1,'rgba(0,0,0,0)');  
 ctx.fillStyle=g;ctx.beginPath();ctx.arc(cx,cy,r,0,6.28);ctx.fill();  
 ctx.strokeStyle='rgba(10,0,0,.85)';ctx.lineWidth=1.4;  
 const spokes=10;  
 for(let k=0;k<spokes;k++){  
  const a=k*(Math.PI*2/spokes);  
  ctx.beginPath();ctx.moveTo(cx,cy);ctx.lineTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r);ctx.stroke();  
 }  
 for(let rad=r*.24;rad<=r*.96;rad+=r*.24){  
  ctx.beginPath();  
  for(let k=0;k<=spokes;k++){  
   const a1=k*(Math.PI*2/spokes),a2=(k+1)*(Math.PI*2/spokes),am=(a1+a2)/2;  
   const x1=cx+Math.cos(a1)*rad,y1=cy+Math.sin(a1)*rad;  
   const x2=cx+Math.cos(a2)*rad,y2=cy+Math.sin(a2)*rad;  
   const xm=cx+Math.cos(am)*(rad*.82),ym=cy+Math.sin(am)*(rad*.82);  
   if(k===0)ctx.moveTo(x1,y1);  
   ctx.quadraticCurveTo(xm,ym,x2,y2);  
  }  
  ctx.stroke();  
 }  
 ctx.fillStyle='#111';ctx.beginPath();ctx.arc(cx,cy,2.5,0,6.28);ctx.fill();  
 ctx.restore();  
}  
  
const rays=320,zb=new Float32Array(rays+4);  
function draw(){  
 const hor=H/2+pt,isMir=MAPS[mi].name==='Mirage';  
 ctx.fillStyle=skyG||'#90e0ef';ctx.fillRect(0,0,W,Math.max(0,hor));  
 ctx.fillStyle=isMir?'#f3d078':(flrG||'#6c757d');ctx.fillRect(0,Math.max(0,hor),W,H-Math.max(0,hor));  
 const sw=W/rays,fov=scoped?.45:1.25,proj=scoped?W*1.65:W*.62;  
 ctx.imageSmoothingEnabled=true;  
 for(let i=0;i<rays;i++){  
  let ra=ang-fov/2+(i/rays)*fov,cos=Math.cos(ra),sin=Math.sin(ra),ht=0,side=0;  
  let mx=Math.floor(px),my=Math.floor(py),ddx=Math.abs(1/(cos||1e-4)),ddy=Math.abs(1/(sin||1e-4));  
  let sx=cos<0?-1:1,sdx=cos<0?(px-mx)*ddx:(mx+1-px)*ddx,sy=sin<0?-1:1,sdy=sin<0?(py-my)*ddy:(my+1-py)*ddy;  
  while(ht===0){if(sdx<sdy){sdx+=ddx;mx+=sx;side=0;}else{sdy+=ddy;my+=sy;side=1;}ht=cell(mx,my);}  
  let pd=side===0?(sdx-ddx):(sdy-ddy),hitX=side===0?py+pd*sin:px+pd*cos;hitX-=Math.floor(hitX);  
  pd*=Math.cos(ra-ang);zb[i]=pd;let wh=proj/Math.max(.12,pd),top=hor-wh*(.5-pz);  
  const tex=WTEX[ht];if(tex){const tx=Math.min(126,Math.floor(hitX*128));ctx.drawImage(tex,tx,0,2,128,i*sw,top,sw+.8,wh);}  
  const shd=Math.min(.55,(side?.22:0)+pd*.025);if(shd>.02){ctx.fillStyle=`rgba(0,0,0,${shd})`;ctx.fillRect(i*sw,top,sw+.8,wh);}  
 }  
 const trees=[[5.5,5.5],[10.5,5.5],[5.5,10.5],[10.5,10.5]];  
 for(let tr of trees){  
  const tdx=tr[0]-px,tdy=tr[1]-py,td=Math.hypot(tdx,tdy);let ta=Math.atan2(tdy,tdx)-ang;  
  while(ta>Math.PI)ta-=Math.PI*2;while(ta<-Math.PI)ta+=Math.PI*2;  
  if(Math.abs(ta)<.95&&td>.5){  
   const pp=Math.max(.15,td*Math.cos(ta)),tsx=W/2+(ta/fov)*W,ri=Math.floor((tsx/W)*rays);  
   if(ri>=0&&ri<rays&&zb[ri]>pp-.1){  
    const wh=proj/pp,th=wh*1.45,tby=hor+wh*(.5+pz)-th*.12,tw=th*.55;  
    ctx.fillStyle='#5d4037';ctx.fillRect(tsx-tw*.1,tby-th*.2,tw*.2,th*.2);  
    for(let lv=0;lv<3;lv++){const ly=tby-th*(.18+lv*.24),lw=tw*(1-lv*.22);ctx.fillStyle=lv%2?'#1e8449':'#27ae60';ctx.beginPath();ctx.moveTo(tsx,ly-th*.32);ctx.lineTo(tsx-lw/2,ly);ctx.lineTo(tsx+lw/2,ly);ctx.closePath();ctx.fill();}  
    ctx.fillStyle='#f1c40f';ctx.font=`bold ${Math.max(9,th*.1)}px sans-serif`;ctx.textAlign='center';ctx.fillText('2027',tsx,tby-th*.98);  
   }  
  }  
 }  
 const srt=[...bots].sort((a,b)=>Math.hypot(b.x-px,b.y-py)-Math.hypot(a.x-px,a.y-py));  
 for(let b of srt){  
  if(b.hp<=0)continue;  
  const dx=b.x-px,dy=b.y-py,d=Math.hypot(dx,dy);let a=Math.atan2(dy,dx)-ang;while(a>Math.PI)a-=Math.PI*2;while(a<-Math.PI)a+=Math.PI*2;  
  if(Math.abs(a)<(scoped?.45:.95)&&d>.35){  
   const perp=Math.max(.12,d*Math.cos(a)),sx=W/2+(a/fov)*W,wh=proj/perp,bh=wh*.92,bw=bh*.50;  
   const rL=Math.max(0,Math.floor(((sx-bw*.45)/W)*rays)),rR=Math.min(rays-1,Math.floor(((sx+bw*.45)/W)*rays));  
   let vis=false;for(let r=rL;r<=rR;r++)if(zb[r]>perp-.15){vis=true;break;}  
   if(vis){  
    const byP=hor+wh*(.5+pz)-bh*.02,stp=Math.sin(b.wk)*bh*.05,turn=Math.sin(a)*bw*.18,fl=b.hit>0;  
    ctx.fillStyle='rgba(0,0,0,.45)';ctx.beginPath();ctx.ellipse(sx,byP,bw*.55,bh*.08,0,0,6.28);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#17202a';ctx.beginPath();ctx.roundRect(sx-bw*.54-turn,byP-bh*.84,bw*1.08,bh*.42,bw*.12);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#1c2833';ctx.beginPath();ctx.roundRect(sx-bw*.42,byP-bh*.46+stp,bw*.34,bh*.46,bw*.08);ctx.roundRect(sx+bw*.08,byP-bh*.46-stp,bw*.34,bh*.46,bw*.08);ctx.fill();  
    const trG=ctx.createLinearGradient(sx-bw*.5,0,sx+bw*.5,0);trG.addColorStop(0,'#1b2631');trG.addColorStop(.5,'#34495e');trG.addColorStop(1,'#1b2631');  
    ctx.fillStyle=fl?'#fff':trG;ctx.beginPath();ctx.roundRect(sx-bw*.50+turn*.4,byP-bh*.87,bw,bh*.45,bw*.14);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#212f3d';ctx.beginPath();ctx.roundRect(sx-bw*.38+turn*.5,byP-bh*.82,bw*.76,bh*.32,bw*.08);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#2e4053';ctx.beginPath();ctx.roundRect(sx-bw*.66+turn*.2,byP-bh*.85,bw*.20,bh*.36,bw*.09);ctx.roundRect(sx+bw*.46+turn*.2,byP-bh*.85,bw*.20,bh*.36,bw*.09);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#f5cba7';ctx.beginPath();ctx.arc(sx+turn*.4,byP-bh*.96,bw*.27,0,6.28);ctx.fill();  
    ctx.fillStyle=fl?'#fff':'#17202a';ctx.beginPath();ctx.arc(sx+turn*.4,byP-bh*.99,bw*.32,Math.PI*.85,Math.PI*.15);ctx.fill();  
    ctx.fillStyle='#5dade2';ctx.beginPath();ctx.roundRect(sx-bw*.21+turn*.6,byP-bh*.99,bw*.42,bh*.07,3);ctx.fill();  
    ctx.fillStyle='#111';ctx.fillRect(sx-bw*.18+turn*.5,byP-bh*.71,bw*.84,bh*.07);  
    ctx.fillStyle='rgba(0,0,0,.75)';ctx.fillRect(sx-bw*.42,byP-bh*1.22,bw*.84,6);  
    ctx.fillStyle=b.hp>40?'#2ecc71':'#e74c3c';ctx.fillRect(sx-bw*.4,byP-bh*1.21,bw*.8*(b.hp/100),4);  
    if(b.hit>0)b.hit--;  
   }  
  }  
 }  
 for(let sp of sparks){ctx.fillStyle=sp.c;ctx.globalAlpha=Math.max(0,sp.life);ctx.fillRect(sp.x-2,sp.y-2,4,4);}  
 ctx.globalAlpha=1;  
 for(let sh of shells){ctx.save();ctx.translate(sh.x,sh.y);ctx.rotate(sh.r);ctx.fillStyle='#f1c40f';ctx.fillRect(-5,-2,10,4);ctx.restore();}  
 const baseS=SK[si]||SK[0],h=(performance.now()*.14)%360;  
 const s=baseS.rb?{a1:`hsl(${h},95%,55%)`,a2:`hsl(${(h+120)%360},95%,58%)`,a3:`hsl(${(h+240)%360},90%,48%)`,kTop:`hsl(${(h+60)%360},100%,72%)`,kMid:`hsl(${h},95%,55%)`,kBot:`hsl(${(h+200)%360},95%,42%)`,ring:`hsl(${(h+90)%360},100%,60%)`}:baseS;  
 if(scoped){  
  ctx.fillStyle='#000';ctx.beginPath();ctx.rect(0,0,W,H);ctx.arc(W/2,H/2,H*.43,0,6.28);ctx.fill('evenodd');  
  ctx.strokeStyle='#111';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(0,H/2);ctx.lineTo(W,H/2);ctx.moveTo(W/2,0);ctx.lineTo(W/2,H);ctx.stroke();  
  ctx.strokeStyle='#222';ctx.lineWidth=4;ctx.beginPath();ctx.arc(W/2,H/2,H*.43,0,6.28);ctx.stroke();  
  ctx.fillStyle='#ff3f34';ctx.beginPath();ctx.arc(W/2,H/2,3,0,6.28);ctx.fill();  
 }else{  
  const wbx=Math.cos(bob)*4,wby=Math.abs(Math.sin(bob))*4+pz*18;  
  ctx.save();  
  if(leftHand){ctx.translate(W,0);ctx.scale(-1,1);}  
  if(wp==='ak'||wp==='awp'){  
   const isA=wp==='awp',baseSc=.86;  
   let gx=W*.64+wbx+rec*12,gy=H-44+wby+rec*8+drawT*65,tilt=rec*.14-drawT*.35,sX=baseSc,sY=baseSc,rSide=false,boltPull=rec*24,lHandX=-52,lHandY=-22;  
   if(drawT>0){const rack=Math.sin((1-drawT)*Math.PI);boltPull=rack*26;lHandX=-52+rack*58;lHandY=-22-rack*10;}  
   else if(rel>0){const mPhase=Math.sin((1-rel)*Math.PI);tilt=-mPhase*.42;lHandX=-52+mPhase*36;lHandY=-22+mPhase*58;}  
   else if(spn>0){  
    const prog=1-spn,lift=Math.sin(prog*Math.PI);gx-=lift*W*.22;gy-=lift*58;  
    if(prog<.38){const p1=Math.sin((prog/.38)*Math.PI);tilt=-.48*p1;sX=baseSc*(1+p1*.18);sY=baseSc*(1-p1*.08);}  
    else if(prog<.84){const p2=(prog-.38)/.46,fCos=Math.cos(p2*Math.PI*2);rSide=fCos<0;sX=Math.max(.14,Math.abs(fCos))*(baseSc*1.12);tilt=Math.sin(p2*Math.PI)*.28;}  
    else tilt=(1-(prog-.84)/.16)*.1;  
   }  
   ctx.save();ctx.translate(gx,gy);ctx.rotate(tilt);ctx.scale(sX,sY);  
   if(fls>.1){ctx.fillStyle=`rgba(255,220,60,${fls})`;ctx.beginPath();ctx.arc(isA?-178:-142,-46,28,0,6.28);ctx.fill();}  
   ctx.fillStyle='#191c22';ctx.fillRect(35,10,95,48);  
   ctx.fillStyle=s.a1;ctx.beginPath();ctx.moveTo(36,-22);ctx.lineTo(142,-10);ctx.lineTo(142,34);ctx.lineTo(36,12);ctx.closePath();ctx.fill();  
   ctx.strokeStyle='#111';ctx.lineWidth=2;ctx.stroke();ctx.fillStyle=s.a3;ctx.fillRect(62,-6,38,14);  
   ctx.fillStyle='#191c22';ctx.beginPath();ctx.moveTo(12,-14);ctx.lineTo(32,-14);ctx.lineTo(44,32);ctx.lineTo(22,34);ctx.closePath();ctx.fill();  
   ctx.fillStyle=s.a2;ctx.fillRect(-26,-44,66,32);ctx.fillStyle=s.a1;ctx.fillRect(-26,-44,66,9);ctx.strokeRect(-26,-44,66,32);  
   ctx.fillStyle=s.a1;ctx.fillRect(-84,-43,58,22);ctx.fillStyle=s.a2;ctx.fillRect(-84,-49,58,7);ctx.strokeRect(-84,-49,58,28);  
   if(s.wb){  
    ctx.save();ctx.beginPath();  
    ctx.moveTo(36,-22);ctx.lineTo(142,-10);ctx.lineTo(142,34);ctx.lineTo(36,12);  
    ctx.rect(-26,-44,66,32);ctx.rect(-84,-49,58,28);ctx.clip();  
    drawWeb(-54,-34,26);drawWeb(8,-28,28);drawWeb(86,4,32);  
    ctx.restore();  
   }  
   ctx.fillStyle='#1e272e';ctx.fillRect(isA?-172:-135,-43,isA?88:51,7);ctx.fillStyle='#2f3640';ctx.fillRect(-108,-49,25,6);ctx.fillStyle='#111';  
   if(isA){ctx.fillRect(-178,-46,12,11);ctx.fillRect(-35,-67,76,17);ctx.fillStyle=s.a1;ctx.fillRect(-25,-63,56,9);ctx.fillStyle='#3498db';ctx.fillRect(-39,-69,6,21);ctx.fillRect(40,-69,6,21);}  
   else{ctx.fillRect(-120,-56,6,14);ctx.fillRect(-141,-45,10,10);}  
   const magY=rel>0?Math.sin((1-rel)*Math.PI)*92:0;  
   ctx.save();ctx.translate(0,magY);ctx.fillStyle=s.a3;ctx.beginPath();  
   if(isA)ctx.rect(-15,-12,26,34);else{ctx.moveTo(-14,-12);ctx.quadraticCurveTo(-22,18,-32,44);ctx.lineTo(-10,48);ctx.quadraticCurveTo(0,20,8,-12);ctx.closePath();}  
   ctx.fill();ctx.stroke();ctx.restore();  
   if(!rSide){ctx.fillStyle='#111';ctx.fillRect(-10,-35,34,10);ctx.fillStyle='#dcdde1';ctx.fillRect(-8+boltPull,-34,26,8);}  
   ctx.fillStyle=iceGlove?'#0984e3':'#191c22';ctx.beginPath();ctx.ellipse(lHandX,lHandY,18,13,-.2,0,6.28);ctx.fill();  
   ctx.beginPath();ctx.ellipse(24,4,15,13,.3,0,6.28);ctx.fill();ctx.restore();  
  }else if(wp==='dg'){  
   let gx=W*.65+wbx+rec*14,gy=H-46+wby-rec*10+drawT*65,tilt=rec*.38-drawT*.35;  
   if(rel>0)tilt=-Math.sin((1-rel)*Math.PI)*.48;if(spn>0)tilt=(1-spn)*Math.PI*2;  
   ctx.save();ctx.translate(gx,gy);ctx.rotate(tilt);  
   if(fls>.1){ctx.fillStyle=`rgba(255,220,60,${fls})`;ctx.beginPath();ctx.arc(-112,-46,24,0,6.28);ctx.fill();}  
   ctx.fillStyle=iceGlove?'#0984e3':'#191c22';ctx.beginPath();ctx.moveTo(14,16);ctx.lineTo(118,96);ctx.lineTo(84,126);ctx.lineTo(-8,36);ctx.fill();drawSpikes(24,26);  
   ctx.save();ctx.translate(0,rel>0?Math.sin((1-rel)*Math.PI)*55:0);ctx.fillStyle='#1e272e';ctx.beginPath();ctx.moveTo(-12,-28);ctx.lineTo(16,-28);ctx.lineTo(28,32);ctx.lineTo(-4,32);ctx.closePath();ctx.fill();ctx.fillStyle=s.a3;ctx.fillRect(-4,-20,16,44);ctx.restore();  
   ctx.strokeStyle='#111';ctx.lineWidth=3.5;ctx.beginPath();ctx.arc(-22,-20,11,0,3.14);ctx.stroke();ctx.fillStyle=s.a2;ctx.fillRect(-98,-36,112,11);ctx.fillStyle='#111';ctx.fillRect(-102,-35,8,9);  
   ctx.save();ctx.translate(rec*18,0);ctx.fillStyle=s.a1;ctx.beginPath();ctx.moveTo(-102,-46);ctx.lineTo(-88,-58);ctx.lineTo(18,-58);ctx.lineTo(22,-36);ctx.lineTo(-102,-36);ctx.closePath();ctx.fill();ctx.strokeStyle='#111';ctx.lineWidth=2;ctx.stroke();  
   if(s.wb){ctx.save();ctx.clip();drawWeb(-65,-46,22);drawWeb(-15,-46,22);ctx.restore();}  
   ctx.fillStyle='#111';ctx.fillRect(-45,-56,28,9);ctx.fillRect(-94,-64,6,6);ctx.fillRect(10,-63,7,5);ctx.fillStyle='#2f3640';ctx.fillRect(20,-52,9,10);ctx.restore();  
   ctx.fillStyle=iceGlove?'#00f2fe':'#2f3640';ctx.beginPath();ctx.ellipse(8,-6,23,18,.35,0,6.28);ctx.fill();ctx.fillStyle='#7f8fa6';ctx.fillRect(-10,-16,20,6);ctx.restore();  
  }  
  else if(wp==='kn'){  
   const s1=Math.sin(swg1*Math.PI),s2=Math.sin(swg2*Math.PI);  
   const prog=spn>0?(1-spn):0,inspP=spn>0?Math.sin(prog*Math.PI):0;  
   const dp=drawT>0?(1-drawT):1;  
   const kx0=W*.65+wbx-inspP*95-s1*130+s2*20;  
   const ky0=H-66+wby-inspP*42+s1*15-s2*75+drawT*70;  
   if(s1>.2||s2>.2){  
    ctx.strokeStyle=`rgba(255,255,255,${Math.max(s1,s2)*.55})`;  
    ctx.lineWidth=s2>0?14:8;ctx.beginPath();  
    if(s1>0)ctx.arc(W*.52,H*.56,115,.4,-.8,true);  
    else ctx.arc(W*.56,H*.55,95,.8,-.9,true);  
    ctx.stroke();  
   }  
   ctx.save();ctx.translate(kx0,ky0);  
   ctx.fillStyle=iceGlove?'#0984e3':'#14171c';ctx.beginPath();  
   ctx.moveTo(16,16);ctx.lineTo(140,108);ctx.lineTo(104,138);ctx.lineTo(-4,38);  
   ctx.fill();drawSpikes(24,26);  
   ctx.fillStyle=iceGlove?'#00f2fe':'#2c3e50';ctx.beginPath();  
   ctx.ellipse(6,10,25,19,.5,0,6.28);ctx.fill();  
   ctx.fillStyle='#7f8fa6';ctx.fillRect(-10,-2,22,7);ctx.translate(-14,-8);  
   if(drawT>0)ctx.rotate((1-dp)*Math.PI*2.2);  
   else if(spn>0){  
    if(spnType===0)ctx.rotate(prog*Math.PI*4);  
    else if(spnType===1)ctx.rotate(prog*Math.PI*10);  
    else{const air=Math.sin(prog*Math.PI);ctx.translate(-air*30,-air*120);ctx.rotate(prog*Math.PI*6);}  
   }else if(swg1>0)ctx.rotate(s1*1.45);  
   else if(swg2>0)ctx.rotate(-.3+s2*1.85);  
   ctx.strokeStyle='#0d0f12';ctx.lineWidth=8;ctx.beginPath();ctx.arc(2,2,15,0,6.28);ctx.stroke();  
   ctx.strokeStyle=s.ring;ctx.lineWidth=5.5;ctx.beginPath();ctx.arc(0,0,15,0,6.28);ctx.stroke();  
   ctx.fillStyle='#0d0f12';ctx.beginPath();  
   ctx.moveTo(-10,-6);ctx.quadraticCurveTo(-30,-36,-58,-52);ctx.lineTo(-68,-34);ctx.lineTo(-8,10);ctx.closePath();ctx.fill();  
   ctx.fillStyle='#232830';ctx.beginPath();  
   ctx.moveTo(-12,-8);ctx.quadraticCurveTo(-32,-38,-60,-54);ctx.lineTo(-70,-36);  
   ctx.quadraticCurveTo(-58,-30,-50,-36);ctx.quadraticCurveTo(-41,-22,-34,-29);  
   ctx.quadraticCurveTo(-25,-14,-18,-20);ctx.lineTo(-10,8);ctx.closePath();ctx.fill();  
   ctx.fillStyle='#3d4654';ctx.beginPath();  
   ctx.moveTo(-53,-56);ctx.lineTo(-72,-34);ctx.lineTo(-63,-27);ctx.lineTo(-46,-49);ctx.fill();  
   ctx.fillStyle='#111';ctx.beginPath();  
   ctx.moveTo(-56,-49);ctx.quadraticCurveTo(-122,-26,-132,48);ctx.quadraticCurveTo(-100,-12,-62,-34);ctx.closePath();ctx.fill();  
   const kg=ctx.createLinearGradient(-55,-50,-130,45);  
   kg.addColorStop(0,s.kBot);kg.addColorStop(.5,s.kMid);kg.addColorStop(1,s.kTop);  
   ctx.fillStyle=kg;ctx.beginPath();  
   ctx.moveTo(-58,-51);ctx.quadraticCurveTo(-124,-28,-134,46);ctx.quadraticCurveTo(-102,-14,-64,-36);ctx.closePath();ctx.fill();  
   if(s.wb){ctx.save();ctx.clip();drawWeb(-96,-14,38);ctx.restore();}  
   ctx.fillStyle='rgba(0,0,0,.32)';ctx.beginPath();  
   ctx.moveTo(-58,-51);ctx.quadraticCurveTo(-98,-36,-116,-4);ctx.quadraticCurveTo(-92,-24,-61,-43);ctx.closePath();ctx.fill();  
   ctx.strokeStyle='rgba(255,255,255,.85)';ctx.lineWidth=2.2;ctx.beginPath();  
   ctx.moveTo(-64,-36);ctx.quadraticCurveTo(-102,-14,-134,46);ctx.stroke();  
   ctx.fillStyle='#2f3640';ctx.beginPath();ctx.arc(0,0,8,0,6.28);ctx.fill();ctx.restore();  
  }  
  else if(wp==='bf'){  
   const s1=Math.sin(swg1*Math.PI),s2=Math.sin(swg2*Math.PI);  
   const prog=spn>0?(1-spn):0,inspP=spn>0?Math.sin(prog*Math.PI):0;  
   const dp=drawT>0?(1-drawT):1;  
   const bx0=W*.66+wbx-inspP*95-s1*125-s2*95;  
   const by0=H-68+wby-inspP*45-s1*20-s2*55+drawT*65;  
   if(s1>.2||s2>.2){  
    ctx.strokeStyle=`rgba(255,255,255,${Math.max(s1,s2)*.55})`;  
    ctx.lineWidth=s2>0?13:8;ctx.beginPath();  
    if(s1>0)ctx.arc(W*.53,H*.54,110,-.7,.5);  
    else{ctx.moveTo(W*.62,H*.62);ctx.lineTo(W*.45,H*.42);}  
    ctx.stroke();  
   }  
   ctx.save();ctx.translate(bx0,by0);  
   ctx.fillStyle=iceGlove?'#0984e3':'#14171c';ctx.beginPath();  
   ctx.moveTo(16,16);ctx.lineTo(140,108);ctx.lineTo(104,138);ctx.lineTo(-4,38);  
   ctx.fill();drawSpikes(24,26);  
   ctx.fillStyle=iceGlove?'#00f2fe':'#2c3e50';ctx.beginPath();  
   ctx.ellipse(6,10,25,19,.5,0,6.28);ctx.fill();  
   ctx.fillStyle='#7f8fa6';ctx.fillRect(-10,-2,22,7);ctx.translate(-14,-8);  
   let fan=0;  
   if(drawT>0){fan=Math.sin(dp*Math.PI*2)*1.9;ctx.rotate((1-dp)*Math.PI*2);}  
   else if(spn>0){  
    if(spnType===0){fan=Math.sin(prog*Math.PI*3)*1.75;ctx.rotate(prog*Math.PI*6);}  
    else if(spnType===1){const air=Math.sin(prog*Math.PI);ctx.translate(-air*35,-air*135);fan=Math.abs(Math.sin(prog*Math.PI*3))*2.3;ctx.rotate(prog*Math.PI*4);}  
    else{fan=Math.sin(prog*Math.PI*4)*1.45;ctx.rotate(Math.sin(prog*Math.PI*2)*1.1);}  
   }else if(swg1>0)ctx.rotate(-s1*1.35);  
   else if(swg2>0)ctx.rotate(.45-s2*1.65);  
   ctx.rotate(.55);  
   ctx.fillStyle='#111';ctx.beginPath();  
   ctx.moveTo(-8,-7);ctx.lineTo(-110,-8);ctx.lineTo(-140,2);ctx.lineTo(-110,12);ctx.lineTo(-8,11);ctx.closePath();ctx.fill();  
   const bg=ctx.createLinearGradient(-10,0,-142,0);  
   bg.addColorStop(0,s.kBot);bg.addColorStop(.55,s.kMid);bg.addColorStop(1,s.kTop);  
   ctx.fillStyle=bg;ctx.beginPath();  
   ctx.moveTo(-10,-9);ctx.lineTo(-112,-10);ctx.lineTo(-142,0);ctx.lineTo(-112,10);ctx.lineTo(-10,9);ctx.closePath();ctx.fill();  
   if(s.wb){ctx.save();ctx.clip();drawWeb(-45,0,22);drawWeb(-95,0,22);ctx.restore();}  
   ctx.fillStyle='rgba(0,0,0,.28)';ctx.beginPath();  
   ctx.moveTo(-10,-9);ctx.lineTo(-112,-10);ctx.lineTo(-142,0);ctx.lineTo(-10,0);ctx.closePath();ctx.fill();  
   ctx.fillStyle='rgba(0,0,0,.45)';ctx.fillRect(-98,-2,72,4);  
   ctx.strokeStyle='rgba(255,255,255,.8)';ctx.lineWidth=1.8;ctx.beginPath();  
   ctx.moveTo(-112,-10);ctx.lineTo(-142,0);ctx.lineTo(-112,10);ctx.stroke();  
   ctx.save();ctx.rotate(fan);  
   ctx.fillStyle='#0d0f12';ctx.fillRect(-5,-14,76,12);ctx.fillStyle='#232830';ctx.fillRect(-6,-15,76,10);  
   ctx.fillStyle=s.ring;ctx.fillRect(8,-12,50,4);  
   ctx.fillStyle='#111';for(let h=14;h<=50;h+=12){ctx.beginPath();ctx.arc(h,-10,2.2,0,6.28);ctx.fill();}  
   ctx.restore();  
   ctx.save();ctx.rotate(-fan*.9);  
   ctx.fillStyle='#161a20';ctx.fillRect(-5,6,76,12);ctx.fillStyle='#2f3640';ctx.fillRect(-6,5,76,10);  
   ctx.fillStyle=s.kMid;ctx.fillRect(8,8,50,4);  
   ctx.fillStyle='#111';for(let h=14;h<=50;h+=12){ctx.beginPath();ctx.arc(h,10,2.2,0,6.28);ctx.fill();}  
   ctx.restore();  
   ctx.fillStyle='#dcdde1';ctx.beginPath();ctx.arc(-4,-9,5,0,6.28);ctx.arc(-4,9,5,0,6.28);ctx.fill();  
   ctx.fillStyle='#2f3640';ctx.beginPath();ctx.ellipse(26,0,16,12,0,0,6.28);ctx.fill();ctx.restore();  
  }  
  else if(wp==='m9'){  
   const s1=Math.sin(swg1*Math.PI),s2=Math.sin(swg2*Math.PI);  
   const prog=spn>0?(1-spn):0,inspP=spn>0?Math.sin(prog*Math.PI):0;  
   const dp=drawT>0?(1-drawT):1;  
   const mx0=W*.65+wbx-inspP*95-s1*135-s2*125;  
   const my0=H-64+wby-inspP*45-s1*25-s2*75+drawT*70;  
   if(s1>.2||s2>.2){  
    ctx.strokeStyle=`rgba(255,255,255,${Math.max(s1,s2)*.55})`;  
    ctx.lineWidth=s2>0?16:9;ctx.beginPath();  
    if(s1>0)ctx.arc(W*.52,H*.54,115,-.7,.5);  
    else{ctx.moveTo(W*.64,H*.64);ctx.lineTo(W*.44,H*.42);}  
    ctx.stroke();  
   }  
   ctx.save();ctx.translate(mx0,my0);  
   ctx.fillStyle=iceGlove?'#0984e3':'#14171c';ctx.beginPath();  
   ctx.moveTo(18,18);ctx.lineTo(142,110);ctx.lineTo(106,140);ctx.lineTo(-4,38);  
   ctx.fill();drawSpikes(24,26);  
   ctx.fillStyle=iceGlove?'#00f2fe':'#2c3e50';ctx.beginPath();  
   ctx.ellipse(8,12,25,19,.5,0,6.28);ctx.fill();  
   ctx.fillStyle='#7f8fa6';ctx.fillRect(-8,0,22,7);ctx.translate(-14,-10);  
   if(drawT>0)ctx.rotate(-(1-dp)*Math.PI*2);  
   else if(spn>0){  
    if(spnType===0){const tiltM=Math.sin(prog*Math.PI);ctx.rotate(-tiltM*.65);ctx.scale(1,Math.cos(prog*Math.PI*2));}  
    else if(spnType===1){const air=Math.sin(prog*Math.PI);ctx.translate(-air*35,-air*135);ctx.rotate(prog*Math.PI*4);}  
    else ctx.rotate(Math.sin(prog*Math.PI*2)*.95);  
   }else if(swg1>0)ctx.rotate(-s1*1.4);  
   else if(swg2>0)ctx.rotate(.15-s2*.45);  
   ctx.rotate(.62);  
   ctx.fillStyle='#111';ctx.fillRect(-10,-7,50,20);  
   ctx.fillStyle='#1e272e';ctx.fillRect(38,-10,13,20);  
   ctx.fillStyle=s.ring;ctx.fillRect(35,-9,3,18);  
   ctx.fillStyle='#2c3e50';ctx.fillRect(-12,-9,48,18);  
   ctx.fillStyle='#111';for(let g=-6;g<=30;g+=7)ctx.fillRect(g,-9,2.5,18);  
   ctx.fillStyle=iceGlove?'#00f2fe':'#2f3640';ctx.beginPath();ctx.ellipse(12,2,18,12,.1,0,6.28);ctx.fill();  
   ctx.fillStyle='#1e272e';ctx.fillRect(-19,-18,8,37);  
   ctx.strokeStyle='#1e272e';ctx.lineWidth=4.5;ctx.beginPath();ctx.arc(-15,-23,7.5,0,6.28);ctx.stroke();  
   ctx.strokeStyle=s.ring;ctx.lineWidth=1.5;ctx.stroke();  
   ctx.fillStyle='#111';ctx.beginPath();  
   ctx.moveTo(-17,-11);ctx.lineTo(-112,-11);ctx.lineTo(-154,0);ctx.lineTo(-122,15);ctx.lineTo(-17,15);ctx.closePath();ctx.fill();  
   const mg=ctx.createLinearGradient(-19,0,-156,0);  
   mg.addColorStop(0,s.kBot);mg.addColorStop(.5,s.kMid);mg.addColorStop(1,s.kTop);  
   ctx.fillStyle=mg;ctx.beginPath();  
   ctx.moveTo(-19,-13);ctx.lineTo(-114,-13);ctx.lineTo(-156,-2);ctx.lineTo(-124,13);ctx.lineTo(-19,13);ctx.closePath();ctx.fill();  
   if(s.wb){ctx.save();ctx.clip();drawWeb(-55,0,26);drawWeb(-110,0,26);ctx.restore();}  
   ctx.fillStyle='rgba(0,0,0,.3)';ctx.beginPath();  
   ctx.moveTo(-19,-13);ctx.lineTo(-114,-13);ctx.lineTo(-156,-2);ctx.lineTo(-19,2);ctx.closePath();ctx.fill();  
   ctx.fillStyle='#1e272e';  
   for(let z=-106;z<=-30;z+=7){ctx.beginPath();ctx.moveTo(z,-13);ctx.lineTo(z+3.5,-17);ctx.lineTo(z+7,-13);ctx.fill();}  
   ctx.fillStyle='rgba(0,0,0,.55)';ctx.fillRect(-108,-4,82,5.5);  
   ctx.strokeStyle='rgba(255,255,255,.85)';ctx.lineWidth=2.2;ctx.beginPath();  
   ctx.moveTo(-19,11);ctx.lineTo(-124,11);ctx.lineTo(-156,-2);ctx.stroke();ctx.restore();  
  }  
  else{  
   const s1=Math.sin(swg1*Math.PI),s2=Math.sin(swg2*Math.PI);  
   const prog=spn>0?(1-spn):0,inspP=spn>0?Math.sin(prog*Math.PI):0;  
   const dp=drawT>0?(1-drawT):1;  
   for(let side=0;side<2;side++){  
    const isR=side===0,dir=isR?1:-1,hit1=(swg1>0&&sdH===side)?s1:0;  
    const dx0=(isR?W*.70:W*.30)+wbx*dir-inspP*65*dir-hit1*85*dir-s2*75*dir;  
    const dy0=H-54+wby+drawT*65-inspP*38-hit1*45-s2*62;  
    ctx.save();ctx.translate(dx0,dy0);if(!isR)ctx.scale(-1,1);  
    ctx.fillStyle=iceGlove?'#0984e3':'#14171c';ctx.beginPath();  
    ctx.moveTo(12,18);ctx.lineTo(110,115);ctx.lineTo(74,142);ctx.lineTo(-12,42);  
    ctx.fill();drawSpikes(20,28);  
    if(drawT>0)ctx.rotate((1-dp)*Math.PI*2);  
    else if(spn>0){  
     if(spnType===1){const air=Math.sin(prog*Math.PI);ctx.translate(-air*20,-air*115);ctx.rotate(prog*Math.PI*6);}  
     else ctx.rotate(prog*Math.PI*4);  
    }else if(hit1>0)ctx.rotate(-.25*hit1);  
    else if(s2>0)ctx.rotate(-.35*s2);  
    ctx.rotate(.52);ctx.fillStyle='#111';ctx.fillRect(-10,-22,12,44);  
    ctx.strokeStyle=s.ring;ctx.lineWidth=2;ctx.strokeRect(-10,-22,12,44);  
    ctx.fillStyle=iceGlove?'#00f2fe':'#2c3e50';ctx.beginPath();ctx.ellipse(-2,0,22,17,0,0,6.28);ctx.fill();  
    ctx.fillStyle='#7f8fa6';ctx.fillRect(-14,-11,16,6);  
    ctx.fillStyle='#1e272e';ctx.fillRect(-28,-5,18,10);  
    ctx.fillStyle='#111';ctx.beginPath();  
    ctx.moveTo(-26,-14);ctx.lineTo(-74,-17);ctx.lineTo(-114,2);ctx.lineTo(-74,21);ctx.lineTo(-26,18);ctx.closePath();ctx.fill();  
    const dg=ctx.createLinearGradient(-28,0,-116,0);  
    dg.addColorStop(0,s.kBot);dg.addColorStop(.5,s.kMid);dg.addColorStop(1,s.kTop);  
    ctx.fillStyle=dg;ctx.beginPath();  
    ctx.moveTo(-28,-16);ctx.lineTo(-76,-19);ctx.lineTo(-116,0);ctx.lineTo(-76,19);ctx.lineTo(-28,16);ctx.lineTo(-38,0);ctx.closePath();ctx.fill();  
    if(s.wb){ctx.save();ctx.clip();drawWeb(-70,0,28);ctx.restore();}  
    ctx.fillStyle='rgba(0,0,0,.3)';ctx.beginPath();  
    ctx.moveTo(-28,-16);ctx.lineTo(-76,-19);ctx.lineTo(-116,0);ctx.lineTo(-38,0);ctx.closePath();ctx.fill();  
    ctx.fillStyle='rgba(0,0,0,.48)';ctx.beginPath();  
    ctx.moveTo(-42,-5);ctx.lineTo(-82,-6);ctx.lineTo(-96,0);ctx.lineTo(-82,6);ctx.lineTo(-42,5);ctx.closePath();ctx.fill();  
    ctx.strokeStyle='rgba(255,255,255,.85)';ctx.lineWidth=2;ctx.beginPath();  
    ctx.moveTo(-76,-19);ctx.lineTo(-116,0);ctx.lineTo(-76,19);ctx.stroke();ctx.restore();  
   }  
  }  
  ctx.restore();  
 }  
 ctx.fillStyle='rgba(255,255,255,.85)';  
 for(let sn of snow){ctx.beginPath();ctx.arc(sn.x,sn.y,sn.r,0,6.28);ctx.fill();}  
 const rx=14,ry=52,cs=6;  
 ctx.fillStyle='rgba(0,0,0,.6)';ctx.fillRect(rx-2,ry-2,16*cs+4,16*cs+4);  
 ctx.strokeStyle='#7f8c8d';ctx.lineWidth=1.5;ctx.strokeRect(rx-2,ry-2,16*cs+4,16*cs+4);  
 for(let y=0;y<16;y++)for(let x=0;x<16;x++){  
  const c=cell(x,y);  
  if(c>0){  
   ctx.fillStyle=c===5?'#d4ac0d':(c===6?'#27ae60':'#95a5a6');  
   ctx.fillRect(rx+x*cs,ry+y*cs,cs,cs);  
  }  
 }  
 for(let b of bots){  
  if(b.hp>0){  
   ctx.fillStyle='#ff3f34';ctx.beginPath();  
   ctx.arc(rx+b.x*cs,ry+b.y*cs,2.8,0,6.28);ctx.fill();  
  }  
 }  
 ctx.fillStyle='#2ecc71';ctx.beginPath();ctx.arc(rx+px*cs,ry+py*cs,3,0,6.28);ctx.fill();  
 ctx.strokeStyle='#2ecc71';ctx.lineWidth=1.5;ctx.beginPath();  
 ctx.moveTo(rx+px*cs,ry+py*cs);  
 ctx.lineTo(rx+(px+Math.cos(ang)*1.8)*cs,ry+(py+Math.sin(ang)*1.8)*cs);ctx.stroke();  
 if(!scoped){  
  ctx.strokeStyle=hsT>.5?'#ff3f34':'#2ecc71';ctx.lineWidth=2;  
  const gap=5+rec*10+mvSpd*4+pz*18;ctx.beginPath();  
  ctx.moveTo(W/2-gap-8,H/2);ctx.lineTo(W/2-gap,H/2);  
  ctx.moveTo(W/2+gap,H/2);ctx.lineTo(W/2+gap+8,H/2);  
  ctx.moveTo(W/2,H/2-gap-8);ctx.lineTo(W/2,H/2-gap);  
  ctx.moveTo(W/2,H/2+gap);ctx.lineTo(W/2,H/2+gap+8);ctx.stroke();  
 }  
 if(hitM>0){  
  ctx.strokeStyle=hsT>.5?'#ff3f34':'#fff';ctx.lineWidth=2.5;  
  ctx.globalAlpha=Math.min(1,hitM*1.5);ctx.beginPath();  
  ctx.moveTo(W/2-11,H/2-11);ctx.lineTo(W/2-5,H/2-5);  
  ctx.moveTo(W/2+11,H/2-11);ctx.lineTo(W/2+5,H/2-5);  
  ctx.moveTo(W/2-11,H/2+11);ctx.lineTo(W/2-5,H/2+5);  
  ctx.moveTo(W/2+11,H/2+11);ctx.lineTo(W/2+5,H/2+5);  
  ctx.stroke();ctx.globalAlpha=1;  
 }  
 ctx.font='900 15px sans-serif';ctx.textAlign='center';  
 for(let dn of dmgNums){  
  ctx.globalAlpha=Math.max(0,dn.l);ctx.fillStyle='#000';ctx.fillText(dn.v,dn.x+1,dn.y+1);  
  ctx.fillStyle=dn.c;ctx.fillText(dn.v,dn.x,dn.y);  
 }  
 ctx.globalAlpha=1;  
 if(dmg>0){ctx.fillStyle=`rgba(231,76,60,${dmg*.35})`;ctx.fillRect(0,0,W,H);}  
}  
let lt=performance.now();  
function loop(now){  
 const dt=Math.min(.05,(now-lt)/1000);lt=now;  
 if(play){  
  for(let sn of snow){  
   sn.y+=sn.s*dt;sn.x+=Math.sin(now*.001+sn.d)*18*dt;  
   if(sn.y>H){sn.y=-5;sn.x=Math.random()*W;}  
  }  
  if(rndWait>0){  
   rndWait-=dt;  
   if(rndWait<=0){  
    rndWait=0;  
    if(rnd>=8){  
     const res=pW>bW?'ПОБЕДА ':(pW<bW?'ПОРАЖЕНИЕ ':'НИЧЬЯ ');  
     toLob(res+pW+':'+bW+' | Киллов: '+kl);  
    }else startRnd(rnd+1);  
   }  
  }  
  let kx=0,ky=0;  
  if(keys.KeyW||keys.ArrowUp)ky-=1;if(keys.KeyS||keys.ArrowDown)ky+=1;  
  if(keys.KeyA||keys.ArrowLeft)kx-=1;if(keys.KeyD||keys.ArrowRight)kx+=1;  
  if(kx||ky){const d=Math.hypot(kx,ky);kx/=d;ky/=d;}  
  const ix=jv.x||kx,iy=jv.y||ky;mvSpd=Math.hypot(ix,iy);  
  if(!editMode){  
   const spd=(scoped?2.1:4.2)*dt,fX=Math.cos(ang),fY=Math.sin(ang),rX=-fY,rY=fX;  
   const mx=(fX*(-iy)+rX*ix)*spd,my=(fY*(-iy)+rY*ix)*spd;  
   if(!wall(px+mx+(mx>0?.28:-.28),py))px+=mx;  
   if(!wall(px,py+my+(my>0?.28:-.28)))py+=my;  
  }  
  if(pz>0||vz>0){  
   pz+=vz*dt*.22;vz-=16*dt;  
   if(pz<=0){pz=0;vz=0;snd(90,45,.07,'triangle',.16);}  
  }  
  if(mvSpd>.1&&pz<=0){bob+=dt*11;stepT-=dt;if(stepT<=0){stepT=.36;sndStep();}}else stepT=0;  
  if(fir)atk();  
  if(rec>0)rec=Math.max(0,rec-dt*7);if(fls>0)fls=Math.max(0,fls-dt*14);  
  if(drawT>0)drawT=Math.max(0,drawT-dt*3.2);if(swg1>0)swg1=Math.max(0,swg1-dt*3.8);  
  if(swg2>0)swg2=Math.max(0,swg2-dt*2.4);if(dmg>0)dmg=Math.max(0,dmg-dt*2);  
  if(hitM>0)hitM=Math.max(0,hitM-dt*4);if(spn>0)spn=Math.max(0,spn-dt/spnDur);  
  if(hsT>0){hsT=Math.max(0,hsT-dt);hsEl.style.opacity=hsT>0?1:0;}  
  if(rel>0){  
   rel-=dt*.65;  
   if(rel<=0){rel=0;am=GUNS[gi].max;sndMag(false);$('am').innerText=am;}  
  }  
  for(let i=sparks.length-1;i>=0;i--){  
   let p=sparks[i];p.x+=p.vx;p.y+=p.vy;p.vy+=.35;p.life-=dt*4;  
   if(p.life<=0)sparks.splice(i,1);  
  }  
  for(let i=shells.length-1;i>=0;i--){  
   let s=shells[i];s.x+=s.vx;s.y+=s.vy;s.vy+=.45;s.r+=.25;  
   if(s.y>H+20)shells.splice(i,1);  
  }  
  for(let i=dmgNums.length-1;i>=0;i--){  
   let dn=dmgNums[i];dn.y-=dt*38;dn.l-=dt*1.5;  
   if(dn.l<=0)dmgNums.splice(i,1);  
  }  
  for(let b of bots){  
   if(b.hp<=0||editMode)continue;  
   const bdx=px-b.x,bdy=py-b.y,bd=Math.hypot(bdx,bdy),see=los(b.x,b.y,px,py);  
   if(see&&bd>2.4){  
    const bspd=2.0*dt,vx=(bdx/bd)*bspd,vy=(bdy/bd)*bspd;  
    if(!wall(b.x+vx+(vx>0?.25:-.25),b.y))b.x+=vx;  
    if(!wall(b.x,b.y+vy+(vy>0?.25:-.25)))b.y+=vy;  
    b.wk+=dt*9;  
   }else if(!see){  
    b.pt-=dt;if(b.pt<=0){b.pa=Math.random()*6.28;b.pt=1.5+Math.random()*2;}  
    const pspd=1.3*dt,vx=Math.cos(b.pa)*pspd,vy=Math.sin(b.pa)*pspd;  
    if(!wall(b.x+vx+(vx>0?.25:-.25),b.y))b.x+=vx;else b.pa+=2.2;  
    if(!wall(b.x,b.y+vy+(vy>0?.25:-.25)))b.y+=vy;else b.pa+=2.2;  
    b.wk+=dt*6;  
   }  
   if(see&&bd<12&&rndWait<=0){  
    b.cd-=dt;  
    if(b.cd<=0){  
     b.cd=1.3+Math.random()*.7;sndShot(.16,false);  
     if(Math.random()<.55){  
      hp=Math.max(0,hp-12);dmg=1;$('hp').innerText=hp;  
      if(hp<=0){  
       if(mode===1){sndLose();toLob('ВЫ ПОГИБЛИ! Убийств: '+kl);}  
       else endRnd(false);  
      }  
     }  
    }  
   }  
  }  
  draw();  
 }  
 requestAnimationFrame(loop);  
}  
requestAnimationFrame(loop);  
</script>  
</body>  
</html>  
