# Du1
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="claude:search" content="دوزان آلات موسيقية من المتصفح بشريط نغمات متحرك ومؤشر في المنتصف، مع وضع كروماتيك ومقامات الراست والبياتي والحجاز.">
<title>دوزن المقام</title>
<style>
 body{font-family:system-ui,sans-serif;background:#0f1b2b;color:#eef3fa;margin:0 auto;max-width:600px;padding:12px;text-align:center}
 canvas{width:100%;display:block;border-radius:12px;background:#fff;margin-bottom:12px}
 select,input,button{font:inherit;padding:6px;margin:3px;border-radius:8px;border:1px solid #567;background:#1b2b42;color:inherit}
 input{width:5em}
 #start{background:#1f9d8b;border-color:#1f9d8b;padding:8px 40px}
 #hz{font:bold 34px ui-monospace,monospace;direction:ltr}
 #info{min-height:1.6em}
 body{background:radial-gradient(circle at top,#22395c,#0a1320 70%) fixed;min-height:100vh}
 canvas{box-sizing:border-box;border:3px solid #5b7aa6;box-shadow:0 8px 24px #0008}
 #note{font:bold 64px Georgia,serif;line-height:1.2;transition:color .2s,text-shadow .2s}
 body.ok #note{color:#5ee3a1;text-shadow:0 0 24px #5ee3a1}
 body.ok #tape{border-color:#5ee3a1}
 #start{border-radius:30px;font-weight:bold}
 #cheer{font-size:30px;font-weight:bold;min-height:1.7em;color:#5ee3a1}
 #zero[aria-pressed=true]{background:#12873f;border-color:#5ee3a1}
 body.zero.ok{background:radial-gradient(circle at top,#168a4a,#062414 70%) fixed}
 body.zero.ok #tape,body.zero.ok #trace{background:#d6ffe4;border-color:#5ee3a1;box-shadow:0 0 30px #5ee3a1}
 [aria-pressed=true]{background:#1f9d8b;border-color:#5ee3a1}
 #grid{display:grid;grid-template-columns:repeat(6,1fr);gap:6px;direction:ltr;margin:14px 0}
 #grid button{height:48px;margin:0;padding:0}
 #grid button.now{outline:3px solid #ffd166}
 #bpm{width:90%}
 #play{font-size:22px;padding:10px 40px}
 .hint{font-size:14px;opacity:.8}
 #note,#strings button{direction:ltr;unicode-bidi:isolate}
</style>
</head>
<body>
<div><button id="tabT" aria-pressed="true">🎯 الدوزان</button><button id="tabR" aria-pressed="false">🥁 الإيقاعات</button></div>
<div id="tuner">
<canvas id="tape" height="200"></canvas>
<canvas id="trace" height="420"></canvas>
<div id="note">—</div>
<div id="hz">--- Hz</div>
<div id="info">اضغط ابدأ، أو المس نغمة في الشريط لتسمعها</div>
<button id="start">ابدأ</button>
<select id="mic" aria-label="المايك"><option value="">المايك الافتراضي</option></select>
<button id="zero" aria-pressed="false">🎯 خليك عالصفر</button>
<label>ضبط ربع التون (سنت) <input id="sika" type="number" value="0" step="1" min="-40" max="40"></label>
<div id="cheer" aria-live="polite"></div>
<div><label>أوتار <select id="inst"></select></label>
<label>كابو <select id="capo"><option value="0">بدون</option><option>1</option><option>2</option><option>3</option><option>4</option><option>5</option><option>6</option><option>7</option></select></label>
<label><input id="hold" type="checkbox" style="width:auto"> صوت مستمر</label>
<p id="customBox" hidden><label>ترددات أوتارك (Hz) <input id="custom" style="width:14em" placeholder="110 147 196"></label></p>
<div id="strings"></div></div>
<div>
<label>المقام <select id="maqam"></select></label>
<label>السماح <select id="tol"><option value="3">±3</option><option value="5">±5</option><option value="10" selected>±10</option></select></label>
<label>تنعيم <select id="smooth"><option value="3">خفيف</option><option value="7" selected>متوسط</option><option value="13">قوي</option></select></label>
<label>تردد لا <input id="a4" type="number" value="440" step="0.1" min="220" max="880"></label>
</div>
</div>
<div id="rhythms" hidden>
<h2>🥁 الإيقاعات الخليجية</h2>
<div id="list"></div>
<div id="grid"></div>
<p>السرعة: <b id="bpmv">100</b><br><input id="bpm" type="range" min="40" max="220" value="100"></p>
<button id="play">▶️ تشغيل</button>
<button id="tap">👆 دق السرعة</button>
<p class="hint">🔴 دم · 🔵 تك · ⚪ تك خفيف. المس أي مربع تعدّل الإيقاع.</p>
</div>
<script>
const $=id=>document.getElementById(id);
const all=["Do","Do♯","Re","Re♯","Mi","Fa","Fa♯","Sol","Sol♯","La","La♯","Si"];
const MAQAMAT={
 "كروماتيك":all.map((n,i)=>[i*100,n]),
 "راست":[[0,"Do"],[200,"Re"],[350,"Mi𝄲"],[500,"Fa"],[700,"Sol"],[900,"La"],[1050,"Si𝄲"]],
 "بياتي":[[0,"Do"],[200,"Re"],[350,"Mi𝄲"],[500,"Fa"],[700,"Sol"],[900,"La"],[1000,"Si♭"]],
 "حجاز":[[0,"Do"],[200,"Re"],[300,"Mi♭"],[600,"Fa♯"],[700,"Sol"],[900,"La"],[1000,"Si♭"]]
};
Object.keys(MAQAMAT).forEach(k=>$("maqam").add(new Option(k,k)));
const a4=()=>{const v=+$("a4").value;return v>=220&&v<=880?v:440};
const c4=()=>a4()*2**(-9/12);
const notes=()=>MAQAMAT[$("maqam").value].map(([t,n])=>[n.includes("𝄲")?t+(+$("sika").value||0):t,n]);
function nearest(c){
 let best;
 const o=Math.floor(c/1200);
 for(let k=o-1;k<=o+1;k++) for(const [t,n] of notes()){const x=k*1200+t; if(!best||Math.abs(c-x)<Math.abs(c-best.x)) best={x,n};}
 return best;
}
let pos=200, goal=200, trail=[], hist=[];
function glide(){ if(Math.abs(goal-pos)>0.05){pos=Math.abs(goal-pos)>300?goal:pos+(goal-pos)*0.25; draw();} requestAnimationFrame(glide); }
const PX=1.1;
function fit(id){const c=$(id),w=c.clientWidth||360;if(c.width!==w*2){c.width=w*2;}const g=c.getContext("2d");g.setTransform(2,0,0,2,0,0);return [g,w,c.height/2];}
function draw(){
 let [g,w,h]=fit("tape"); const mid=w/2, tol=tolv();
 g.clearRect(0,0,w,h); g.fillStyle="#1b2b42"; g.fillRect(0,0,w,24);
 g.direction="ltr"; g.textAlign="center"; g.textBaseline="middle";
 const span=mid/PX+100;
 for(let c=Math.ceil((pos-span)/20)*20;c<pos+span;c+=20){
  const x=mid-(c-pos)*PX; g.fillStyle="#9ab"; g.fillRect(x,28,1,c%100?8:14); g.fillRect(x,h-(c%100?8:14),1,14);
 }
 g.font="bold 34px Georgia,serif"; g.fillStyle="#14213d";
 const o=Math.floor(pos/1200);
 for(let k=o-1;k<=o+1;k++) for(const [t,n] of notes()) g.fillText(n,mid-(k*1200+t-pos)*PX,h/2+10);
 let fade=g.createLinearGradient(0,0,w,0);
 fade.addColorStop(0,"rgba(15,27,43,.75)"); fade.addColorStop(.22,"rgba(15,27,43,0)"); fade.addColorStop(.78,"rgba(15,27,43,0)"); fade.addColorStop(1,"rgba(15,27,43,.75)");
 g.fillStyle=fade; g.fillRect(0,0,w,h);
 const needle=document.body.classList.contains("ok")?"#12a152":"#e5383b";
 g.shadowColor=needle; g.shadowBlur=10; g.fillStyle=needle; g.fillRect(mid-1.5,0,3,h); g.shadowBlur=0;
 [g,w,h]=fit("trace"); const m=w/2, k=w/120;
 g.clearRect(0,0,w,h); g.fillStyle="#dcf5e8"; g.fillRect(m-tol*k,0,2*tol*k,h);
 g.fillStyle="#ccd5e0"; g.fillRect(m,0,1,h); for(let y=30;y<h;y+=30) g.fillRect(0,y,w,1);
 g.strokeStyle="#1f6f9d"; g.lineWidth=2; g.beginPath(); let pen=false;
 trail.forEach((d,i)=>{const y=(trail.length-1-i)*2; if(d===null){pen=false;return} const x=m-d*k; pen?g.lineTo(x,y):g.moveTo(x,y); pen=true;});
 g.stroke();
}
function push(d){trail.push(d); if(trail.length>105) trail.shift();}
function big(t,ok){ $("note").textContent=t; document.body.classList.toggle("ok",ok); }
const isZero=()=>$("zero").getAttribute("aria-pressed")==="true";
const tolv=()=>isZero()?3:+$("tol").value;
let since=0;
function cheer(ok){
 if(!ok||!isZero()){since=0; $("cheer").textContent=""; return;}
 since=since||performance.now();
 const t=(performance.now()-since)/1000;
 $("cheer").textContent=t>4?"🏆👑 أسطورة! 🔥🔥🔥":t>2?"🔥🔥 ثابت يا وحش! 💪":t>0.8?"🤩👏 كمّل لا تتحرك!":"🎯✅ صفر!";
}
$("zero").onclick=()=>{$("zero").setAttribute("aria-pressed",!isZero()); document.body.classList.toggle("zero",isZero()); cheer(false); draw();};
function show(f){
 const c=1200*Math.log2(f/c4()), n=nearest(c), d=c-n.x, tol=tolv();
 cheer(Math.abs(d)<=tol);
 goal=c; big(n.n,Math.abs(d)<=tol); push(Math.max(-60,Math.min(60,d)));
 $("hz").textContent=f.toFixed(1)+" Hz";
 $("info").textContent=n.n+"  "+(d>0?"+":"")+d.toFixed(1)+" سنت "+(Math.abs(d)<=tol?"✔ مضبوط":(d>0?"أرخِ":"شدّ"));
 $("info").style.color=Math.abs(d)<=tol?"#5ee3a1":"#ffd166";
}
function detectPitch(buf, sr){
 let mean=0; for(const v of buf) mean+=v; mean/=buf.length;
 let rms=0; for(const v of buf) rms+=(v-mean)**2;
 if(Math.sqrt(rms/buf.length)<0.003) return -1;
 const max=Math.ceil(sr/50), W=buf.length-max, d=new Float32Array(max+1);
 d[0]=1; let sum=0;
 for(let t=1;t<=max;t++){let s=0; for(let i=0;i<W;i++){const x=buf[i]-buf[i+t]; s+=x*x;} sum+=s; d[t]=sum?s*t/sum:1;}
 let t=Math.floor(sr/2000);
 while(t<max && d[t]>=0.12) t++;
 if(t>=max) return -1;
 while(t+1<max && d[t+1]<d[t]) t++;
 const a=d[t-1], b=d[t], c=d[t+1], den=a-2*b+c;
 return sr/(t + (den ? 0.5*(a-c)/den : 0));
}

let ctx=null, stream=null, muteUntil=0;
const audio=()=>ctx=ctx||new (window.AudioContext||window.webkitAudioContext)();
$("tape").onclick=e=>{
 const r=$("tape").getBoundingClientRect(), n=nearest(pos+(r.left+r.width/2-e.clientX)/PX);
 audio().resume();
 const o=ctx.createOscillator(), g=ctx.createGain(), t=ctx.currentTime;
 o.type="triangle"; o.frequency.value=c4()*2**(n.x/1200);
 g.gain.setValueAtTime(0.4,t); g.gain.exponentialRampToValueAtTime(0.0001,t+1.5);
 o.connect(g); g.connect(ctx.destination); o.start(t); o.stop(t+1.5);
 muteUntil=performance.now()+1800; hist=[]; goal=n.x; big(n.n,false);
};
function stop(msg){
 if(stream) stream.getTracks().forEach(x=>x.stop()); stream=null;
 $("start").textContent="ابدأ"; cheer(false); document.body.classList.remove("ok"); draw(); $("info").textContent=msg||"متوقف";
}
$("start").onclick=async()=>{
 if(stream){stop();return;}
 $("start").disabled=true;
 try{
  audio();
  stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false,channelCount:1,...($("mic").value&&{deviceId:{exact:$("mic").value}})}});
  await ctx.resume();
  const an=ctx.createAnalyser(); an.fftSize=8192;
  const hp=ctx.createBiquadFilter(); hp.type="highpass"; hp.frequency.value=45;
  const lp=ctx.createBiquadFilter(); lp.type="lowpass"; lp.frequency.value=2500;
  ctx.createMediaStreamSource(stream).connect(hp).connect(lp).connect(an);
  navigator.mediaDevices.enumerateDevices().then(list=>{const cur=$("mic").value; $("mic").length=1; list.filter(d=>d.kind==="audioinput"&&d.deviceId&&d.deviceId!=="default").forEach((d,i)=>$("mic").add(new Option(d.label||"مايك "+(i+1),d.deviceId))); $("mic").value=cur;}).catch(()=>{});
  let fresh=true;
  const buf=new Float32Array(an.fftSize), mine=stream; let last=0;
  hist=[]; $("start").textContent="إيقاف"; $("info").textContent="اعزف نغمة…";
  (function loop(now){
   if(stream!==mine) return;
   requestAnimationFrame(loop);
   if(!now||now-last<60||now<muteUntil) return;
   last=now; an.getFloatTimeDomainData(buf);
   const f=detectPitch(buf,ctx.sampleRate);
   if(f>=50&&f<=2000&&fresh){fresh=false; muteUntil=now+100; return;}
   if(f<50||f>2000){fresh=true; push(null); hist=[]; cheer(false); document.body.classList.remove("ok"); draw(); return;}
   if(hist.length&&Math.abs(1200*Math.log2(f/hist[hist.length-1]))>60) hist=[];
   hist.push(f); while(hist.length>+$("smooth").value) hist.shift();
   if(hist.length>2){
    const med=[...hist].sort((x,y)=>x-y)[hist.length>>1];
    const good=hist.filter(x=>Math.abs(1200*Math.log2(x/med))<12);
    show(good.reduce((p,x)=>p+x,0)/good.length);
   }
   draw();
  })();
 }catch(e){stop("ما قدرت أشغّل المايك. افتح الرابط في المتصفح واسمح له");}
 $("start").disabled=false;
};
$("mic").onchange=()=>{if(stream){stop(); $("start").click();}};
$("maqam").onchange=$("tol").onchange=draw; window.onresize=draw;
draw(); glide();
</script>
<script>
const R={"خبيتي":[2,"D-TkD-T-"],"سامري":[3,"D-kD-kT-kk-k"],"خماري":[3,"D-TT-kD-T-k-"],"دوسري":[3,"D--D-kT--k-k"],"عرضة":[2,"D---D---T-k-"],"ليوة":[3,"D-kT-kD-DT-k"],"بندري":[2,"D-kDk-T-"],"صوت عربي":[2,"D-kkT-D-DkT-"],"صوت شامي":[2,"DkkTkkD-TkkkTk--"]};
const KEY="rhythms", ICON={D:"🔴",T:"🔵",k:"⚪","-":""};
try{const o=JSON.parse(localStorage.getItem(KEY));for(const n in o) if(R[n]) R[n][1]=o[n];}catch(e){}
let name="خبيتي", step=0, next=0, timer=null, noise=null;
function grid(){
 $("grid").innerHTML="";
 [...R[name][1]].forEach((h,i)=>{const c=document.createElement("button"); c.textContent=ICON[h]; c.setAttribute("aria-label","ضربة "+(i+1));
  c.onclick=()=>{const p=[...R[name][1]]; p[i]="DTk-"[("DTk-".indexOf(p[i])+1)%4]; R[name][1]=p.join(""); c.textContent=ICON[p[i]];
   try{localStorage.setItem(KEY,JSON.stringify(Object.fromEntries(Object.entries(R).map(([n,v])=>[n,v[1]]))))}catch(e){}};
  $("grid").append(c);});
}
Object.keys(R).forEach(n=>{const b=document.createElement("button"); b.textContent=n; b.setAttribute("aria-pressed",n===name);
 b.onclick=()=>{name=n; step=0; [...$("list").children].forEach(x=>x.setAttribute("aria-pressed",x===b)); grid();}; $("list").append(b);});
function hit(h,t){
 if(h==="-") return;
 const g=ctx.createGain(); g.connect(ctx.destination);
 const len=h==="D"?0.35:0.1;
 g.gain.setValueAtTime(h==="D"?1:h==="T"?0.7:0.25,t); g.gain.exponentialRampToValueAtTime(0.001,t+len);
 let src;
 if(h==="D"){src=ctx.createOscillator(); src.frequency.setValueAtTime(150,t); src.frequency.exponentialRampToValueAtTime(60,t+0.2); src.connect(g);}
 else{src=ctx.createBufferSource(); src.buffer=noise; const f=ctx.createBiquadFilter(); f.type="bandpass"; f.frequency.value=2500; src.connect(f); f.connect(g);}
 src.start(t); src.stop(t+len);
}
function tick(){
 while(next<ctx.currentTime+0.15){
  const [div,p]=R[name]; step%=p.length;
  hit(p[step],next);
  const i=step; setTimeout(()=>{if(timer)[...$("grid").children].forEach((c,j)=>c.classList.toggle("now",i===j))},Math.max(0,(next-ctx.currentTime)*1000));
  next+=60/(+$("bpm").value)/div; step++;
 }
}
function halt(){clearInterval(timer); timer=null; $("play").textContent="▶️ تشغيل"; [...$("grid").children].forEach(c=>c.classList.remove("now"));}
$("play").onclick=async()=>{
 if(timer){halt();return;}
 audio(); await ctx.resume(); if(timer) return;
 if(!noise){noise=ctx.createBuffer(1,ctx.sampleRate/5,ctx.sampleRate); const d=noise.getChannelData(0); for(let i=0;i<d.length;i++) d[i]=Math.random()*2-1;}
 step=0; next=ctx.currentTime+0.05; timer=setInterval(tick,25); $("play").textContent="⏹️ إيقاف";
};
$("bpm").oninput=()=>$("bpmv").textContent=$("bpm").value;
function tab(r){ $("rhythms").hidden=!r; $("tuner").hidden=r; $("tabR").setAttribute("aria-pressed",r); $("tabT").setAttribute("aria-pressed",!r);
 if(r){ if(stream) stop(); } else { halt(); draw(); } }
$("tabR").onclick=()=>tab(true); $("tabT").onclick=()=>tab(false);
grid();
</script>
<script>
const INST={"العود":[-24,-19,-15,-10,-5,0],"الكمان العربي":[-5,2,7,14],"الكمان الغربي":[-5,2,9,16],"الجيتار":[-20,-15,-10,-5,-1,4],"جيتار Drop D":[-22,-15,-10,-5,-1,4],"البيس":[-32,-27,-22,-17],"اليوكليلي":[7,0,4,9],"مخصص":[]};
Object.keys(INST).forEach(k=>$("inst").add(new Option(k,k)));
let drone=null, droneBtn=null;
function hush(){ if(!drone) return; drone.stop(); drone=null; droneBtn.setAttribute("aria-pressed",false); muteUntil=performance.now()+300; }
function strings(){
 hush(); $("strings").innerHTML="";
 const own=$("inst").value==="مخصص"; $("customBox").hidden=!own;
 const list=own?$("custom").value.split(/[\s,،]+/).map(Number).filter(f=>f>=30&&f<=2000).map(f=>12*Math.log2(f/c4())):INST[$("inst").value];
 list.forEach(base=>{const b=document.createElement("button");
  const label=()=>{const st=base+(+$("capo").value); const k=Math.round(st); return all[((k%12)+12)%12]+(4+Math.floor(k/12));};
  b.textContent=label();
  b.onclick=async()=>{const again=droneBtn===b&&drone; hush(); if(again) return;
   const st=base+(+$("capo").value), hold=$("hold").checked;
   audio(); await ctx.resume(); const o=ctx.createOscillator(), g=ctx.createGain(), t=ctx.currentTime;
   o.type="triangle"; o.frequency.value=c4()*2**(st/12); g.gain.setValueAtTime(0.4,t);
   if(!hold) g.gain.exponentialRampToValueAtTime(0.001,t+2);
   o.connect(g); g.connect(ctx.destination); o.start(t);
   if(hold){hush(); drone=o; droneBtn=b; b.setAttribute("aria-pressed",true); muteUntil=Infinity;} else {o.stop(t+2); muteUntil=performance.now()+2300;}
   hist=[]; $("maqam").value="كروماتيك"; goal=st*100; big(all[((Math.round(st)%12)+12)%12],false); draw();};
  $("strings").append(b);});
}
["capo","custom","a4"].forEach(id=>$(id).addEventListener("change",strings));
$("hold").onchange=hush;
$("tabR").addEventListener("click",hush);
const SET=["custom","capo","sika","maqam","tol","smooth","a4","inst","bpm"];
SET.forEach(id=>{try{const v=localStorage.getItem("set-"+id); if(v) $(id).value=v;}catch(e){}
 $(id).addEventListener("change",()=>{try{localStorage.setItem("set-"+id,$(id).value)}catch(e){}});});
$("bpmv").textContent=$("bpm").value;
if(!$("inst").value) $("inst").selectedIndex=0;
$("inst").addEventListener("change",strings); strings(); draw();
$("sika").addEventListener("input",draw);
let taps=[];
$("tap").onclick=()=>{const n=performance.now(); if(taps.length&&n-taps[taps.length-1]>2000) taps=[]; taps.push(n); taps=taps.slice(-5);
 if(taps.length>1){$("bpm").value=Math.round(60000*(taps.length-1)/(n-taps[0])); $("bpm").oninput(); $("bpm").dispatchEvent(new Event("change"));}};
async function awake(){try{if(document.visibilityState==="visible") await navigator.wakeLock.request("screen");}catch(e){}}
document.addEventListener("click",awake,{once:true}); document.addEventListener("visibilitychange",awake);
</script>
</body>
</html>
