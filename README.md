<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#3f6fb5">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>PES v2 – Physics Education Simulation</title>
<meta name="claude:search" content="Telefon için fizik eğitim oyunu: açılış ekranı, beş oyunluk seviye haritası, serbest düşme ve eğik düzlemde kayan cisim deneyleri. Sürüm 2: eğik düzlem oyunu telefon masada düzken yatay düzlemle başlar; telefonun kısa kenarı kaldırıldıkça düzlem eğilir, sürtünmesiz yüzeyde cisim a = g·sinθ ile kayar, sürtünmeli yüzeyde kayma açısından μ = tanθ bulunur. Öğrenci topu ekranda bir yüksekliğe sürükleyip bırakır; düşme süresi, çarpma hızı, stroboskop izi ve h–t grafikleri görünür. Ekran yüksekliği metre olarak ölçeklenir, beş zorluk seviyesi vardır.">
<style>
:root{
  --blue:#3f6fb5; --blue-d:#2c5290; --ink:#1d2433; --muted:#6b7385; --bg:#f6f7fb; --card:#fff;
  --green:#14b04b; --lvl2:#5b8fd9; --red:#e8262a; --purple:#8e44ad; --gold:#e3a008;
  --teal:#0f5c63; --line:#dfe3ec;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;height:100%;background:#d9dde6;color:var(--ink);
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
  overscroll-behavior:none;touch-action:manipulation}
#app{position:relative;max-width:480px;height:100dvh;margin:0 auto;background:var(--bg);overflow:hidden;
  box-shadow:0 0 30px rgba(0,0,0,.15)}
.screen{position:absolute;inset:0;display:none;flex-direction:column;
  padding:env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
.screen.active{display:flex}
.titlebar{flex:none;text-align:center;font-weight:700;font-size:18px;padding:14px 10px 10px;letter-spacing:.2px}
.titlebar::after{content:"";display:block;height:5px;background:var(--blue);margin:10px -10px 0;border-radius:2px}
.footbar{flex:none;height:5px;background:var(--blue);margin:0 0 14px}
button{font:inherit;border:0;cursor:pointer}
.btn{background:var(--blue);color:#fff;border-radius:12px;padding:12px 18px;font-weight:700;font-size:16px}
.btn:active{background:var(--blue-d)}
.btn.ghost{background:#e8edf7;color:var(--blue-d)}
.btn:disabled{opacity:.45}
.toast{position:absolute;left:50%;bottom:90px;transform:translateX(-50%);background:rgba(20,25,35,.92);color:#fff;
  padding:10px 16px;border-radius:10px;font-size:14px;z-index:50;opacity:0;transition:opacity .25s;pointer-events:none;
  max-width:86%;text-align:center}
.toast.show{opacity:1}

/* ---------- AÇILIŞ ---------- */
#splash .stage{position:relative;flex:1}
#splash .cat{position:absolute;width:118px;height:118px}
#splash .cat svg{width:100%;height:100%;animation:bob 2.6s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(6px)}}
#splash .q{position:absolute;left:8%;top:46%;font-size:15px;max-width:40%}
#splash .k{position:absolute;right:6%;top:66%;font-size:15px;max-width:42%}
#splash .start{position:absolute;left:50%;bottom:18px;transform:translateX(-50%);white-space:nowrap}
#splash .faller{position:absolute;left:50%;top:-120px;width:70px;height:70px;margin-left:-35px;opacity:.0}
#splash.dropping .faller{animation:catfall 1.1s cubic-bezier(.55,0,1,.45) forwards}
@keyframes catfall{0%{top:-80px;opacity:1;transform:rotate(180deg)}100%{top:100%;opacity:1;transform:rotate(0)}}

/* ---------- SEVİYE HARİTASI ---------- */
#map .stage{flex:1;position:relative;overflow:auto}
#map svg{width:100%;height:auto;display:block}
#map .node{cursor:pointer}
#map .lbl{font-size:13px;fill:var(--ink)}
#map .legend{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;font-size:12px;color:var(--muted);padding:4px 8px 8px}
#map .legend i{display:inline-block;width:11px;height:11px;border-radius:50%;vertical-align:-1px;margin-right:4px}

/* ---------- OYUN 1 ---------- */
.screen .top{flex:none;display:flex;align-items:center;gap:6px;padding:8px 8px 6px;background:var(--card);border-bottom:1px solid var(--line)}
.screen .back{background:none;font-size:22px;padding:4px 8px;color:var(--blue-d)}
.screen .gtitle{font-weight:700;font-size:15px;flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.chips{display:flex;gap:4px}
.chip{width:30px;height:30px;border-radius:50%;font-weight:700;font-size:13px;color:#fff;opacity:.35;position:relative}
.chip.on{opacity:1;outline:3px solid #1d2433;outline-offset:1px}
.chip.done{opacity:1}
.chip .st{position:absolute;bottom:-9px;left:50%;transform:translateX(-50%);font-size:8px;color:var(--gold);white-space:nowrap;letter-spacing:-1px}
#task,.task{flex:none;background:#fffbe9;border-bottom:1px solid #f0e3b0;padding:8px 10px;font-size:13.5px;line-height:1.35}
#task b,.task b{color:#7a5200}
#task .row,.task .row{display:flex;gap:6px;align-items:center;margin-top:6px;flex-wrap:wrap}
#task input,.task input{width:90px;padding:6px 8px;border:1px solid #d6c98f;border-radius:8px;font-size:15px}
.mini{padding:6px 10px;font-size:13px;border-radius:8px}
#stageWrap,.stagew{flex:1;position:relative;min-height:0}
#cv,.cvs{position:absolute;inset:0;width:100%;height:100%;touch-action:none}
.hud{position:absolute;right:8px;top:8px;display:flex;flex-direction:column;gap:6px;pointer-events:none}
.hbox{background:rgba(255,255,255,.94);border:1px solid var(--line);border-radius:10px;padding:5px 9px;min-width:116px;
  font-variant-numeric:tabular-nums;box-shadow:0 1px 3px rgba(0,0,0,.06)}
.hbox .k{font-size:11px;color:var(--muted)}
.hbox .v{font-size:19px;font-weight:700}
.hbox.t .v{color:#b3261e}
#orient,.orient{position:absolute;left:50px;top:8px;font-size:12px;padding:4px 8px;border-radius:20px;background:#e7f6ec;color:#16723a;pointer-events:none}
#orient.bad,.orient.bad{background:#fde8e8;color:#a11}
.flat{position:absolute;inset:0;display:none;align-items:center;justify-content:center;flex-direction:column;gap:12px;background:rgba(246,247,251,.96);text-align:center;padding:22px;font-size:16px;z-index:6}
.flat.show{display:flex}
.flat .ph2{font-size:50px;transform:perspective(200px) rotateX(55deg)}
.flat .finfo{font-variant-numeric:tabular-nums;font-weight:700;color:#16723a}
#tiltWarn{position:absolute;inset:0;display:none;align-items:center;justify-content:center;flex-direction:column;gap:12px;
  background:rgba(246,247,251,.93);text-align:center;padding:24px;font-size:16px;z-index:5}
#tiltWarn.show{display:flex}
#tiltWarn .ph{font-size:54px;animation:tilt 1.6s ease-in-out infinite}
@keyframes tilt{0%,100%{transform:rotate(-70deg)}50%{transform:rotate(0)}}
.ctrl{flex:none;background:var(--card);border-top:1px solid var(--line);padding:8px 8px calc(8px + env(safe-area-inset-bottom))}
.ctrl .r1{display:flex;gap:8px;align-items:center;font-size:13px;margin-bottom:8px}
.ctrl .r1 label{display:flex;align-items:center;gap:5px}
.ctrl input[type=number]{width:62px;padding:6px;border:1px solid var(--line);border-radius:8px;font-size:15px}
.ctrl select{padding:6px;border:1px solid var(--line);border-radius:8px;font-size:14px;background:#fff}
.ctrl .r2{display:flex;gap:8px}
.ctrl .r1.wrap{flex-wrap:wrap;gap:6px 10px}
.ctrl .r2 .btn{flex:1;white-space:nowrap;padding:12px 8px}
#dropBtn,.ctrl .r2 .drop{flex:2;background:#d23a2f}
#dropBtn:active,.drop:active{background:#a82c23}

/* panel */
.sheet{position:absolute;inset:0;background:rgba(10,15,25,.45);display:none;align-items:flex-end;z-index:20}
.sheet.show{display:flex}
.sheet .in{background:#fff;width:100%;max-height:86%;overflow:auto;border-radius:18px 18px 0 0;padding:14px 14px calc(14px + env(safe-area-inset-bottom))}
.sheet h3{margin:2px 0 10px;font-size:17px}
.seg{display:inline-flex;background:#eef1f7;border-radius:10px;padding:3px;margin-bottom:8px}
.seg button{background:none;padding:6px 12px;border-radius:8px;font-size:13px;color:var(--muted)}
.seg button.on{background:#fff;color:var(--ink);font-weight:700;box-shadow:0 1px 2px rgba(0,0,0,.1)}
#gcv,.gcv{width:100%;height:240px;display:block;border:1px solid var(--line);border-radius:10px}
table{width:100%;border-collapse:collapse;font-size:13px;font-variant-numeric:tabular-nums;margin-top:10px}
th,td{padding:5px 4px;border-bottom:1px solid var(--line);text-align:right}
th:first-child,td:first-child{text-align:left}
.res{text-align:center}
.res .stars{font-size:38px;letter-spacing:4px;color:var(--gold);margin:6px 0}
.res .stars .off{color:#ddd}
.res p{margin:6px 0;font-size:14.5px;line-height:1.4}
.res .btns{display:flex;gap:8px;margin-top:12px}
.res .btns .btn{flex:1}
.set label{display:flex;justify-content:space-between;align-items:center;padding:9px 0;border-bottom:1px solid var(--line);font-size:14.5px}
</style>
</head>
<body>
<div id="app">

<!-- ================= 1) AÇILIŞ EKRANI ================= -->
<section id="splash" class="screen active">
  <div class="titlebar">Physics Education Simulation <span style="color:#3f6fb5">v2</span></div>
  <div class="stage" id="splashStage">
    <div class="q">Kedi nasıl dört ayak üstüne düşer?</div>
    <div class="k">Fizik yasaları doğayı anlamak için bir kılavuzdur.</div>
    <div class="faller" id="faller"></div>
    <button class="btn start" id="startBtn">Dokun ve başla ▶</button>
  </div>
  <div class="footbar"></div>
</section>

<!-- ================= 2) SEVİYE HARİTASI ================= -->
<section id="map" class="screen">
  <div class="titlebar">Physics Education Simulation</div>
  <div class="stage"><svg id="mapSvg" viewBox="0 0 320 560"></svg></div>
  <div class="legend">
    <span><i style="background:var(--green)"></i>Seviye 1</span>
    <span><i style="background:var(--lvl2)"></i>2</span>
    <span><i style="background:var(--red)"></i>3</span>
    <span><i style="background:var(--purple)"></i>4</span>
    <span><i style="background:var(--gold)"></i>5</span>
  </div>
  <div class="footbar"></div>
</section>

<!-- ================= 3) OYUN 1: SERBEST DÜŞME ================= -->
<section id="game1" class="screen">
  <div class="top">
    <button class="back" id="g1Back" aria-label="Geri">‹</button>
    <div class="gtitle">Oyun 1 · Serbest düşme</div>
    <div class="chips" id="chips"></div>
  </div>
  <div id="task"></div>
  <div id="stageWrap">
    <canvas id="cv"></canvas>
    <div id="orient">📱 sensör bekleniyor</div>
    <div class="hud">
      <div class="hbox"><div class="k">yükseklik h</div><div class="v" id="hv">–</div></div>
      <div class="hbox t"><div class="k">⏱ düşme süresi t</div><div class="v" id="tv">0.000 s</div></div>
      <div class="hbox"><div class="k">anlık hız v</div><div class="v" id="vv">0.00 m/s</div></div>
    </div>
    <div id="tiltWarn"><div class="ph">📱</div><div><b>Telefonu dik tutun</b><br>Deney, telefon düşey konumdayken çalışır.</div>
      <button class="btn ghost" id="noSensorBtn">Sensörsüz devam et</button></div>
  </div>
  <div class="ctrl">
    <div class="r1">
      <label>Ekran yüksekliği <input type="number" id="Hin" min="0.5" max="5000" step="0.5" value="20"> m</label>
      <label>Hız <select id="spd"><option value="1">1×</option><option value="0.5">½×</option><option value="0.25">¼×</option><option value="0.1">1/10×</option></select></label>
    </div>
    <div class="r2">
      <button class="btn ghost" id="graphBtn">📊 Grafik</button>
      <button class="btn" id="dropBtn">BIRAK</button>
      <button class="btn ghost" id="setBtn">⚙</button>
    </div>
  </div>

  <!-- grafik + tablo -->
  <div class="sheet" id="graphSheet"><div class="in">
    <h3>Ölçümlerim</h3>
    <div class="seg" id="gmode"><button data-m="ht" class="on">h – t</button><button data-m="ht2">h – t²</button><button data-m="vt">v – t</button></div>
    <canvas id="gcv"></canvas>
    <table><thead><tr><th>#</th><th>h (m)</th><th>t (s)</th><th>v (m/s)</th><th>g</th></tr></thead><tbody id="tbody"></tbody></table>
    <div class="res"><div class="btns"><button class="btn ghost" id="clrBtn">Kayıtları sil</button><button class="btn" data-close>Kapat</button></div></div>
  </div></div>

  <!-- sonuç -->
  <div class="sheet" id="resSheet"><div class="in res" id="resIn"></div></div>

  <!-- ayarlar -->
  <div class="sheet" id="setSheet"><div class="in set">
    <h3>Ayarlar</h3>
    <label>Yerçekimi ivmesi (Seviye 1–4)
      <select id="gSel"><option value="10">g = 10 m/s²</option><option value="9.81">g = 9,81 m/s²</option></select></label>
    <label>Telefonu sallayınca bırak <input type="checkbox" id="shakeChk" checked></label>
    <label>Dik tutma zorunlu <input type="checkbox" id="uprightChk" checked></label>
    <label>Stroboskop izi bırak <input type="checkbox" id="traceChk" checked></label>
    <label>Çarpmada titreşim <input type="checkbox" id="vibChk" checked></label>
    <div class="res"><div class="btns"><button class="btn" data-close>Tamam</button></div></div>
  </div></div>
</section>

<!-- ================= 4) OYUN 2: EĞİK DÜZLEM ================= -->
<section id="game2" class="screen">
  <div class="top">
    <button class="back" id="g2Back" aria-label="Geri">‹</button>
    <div class="gtitle">Oyun 2 · Eğik düzlem (v2)</div>
    <div class="chips" id="chips2"></div>
  </div>
  <div id="task2" class="task"></div>
  <div id="stageWrap2" class="stagew">
    <canvas id="cv2" class="cvs"></canvas>
    <div id="orient2" class="orient">📱 sensör bekleniyor</div>
    <div class="hud">
      <div class="hbox"><div class="k">eğim açısı θ</div><div class="v" id="thv2">–</div></div>
      <div class="hbox t"><div class="k">⏱ kayma süresi t</div><div class="v" id="tv2">0,000 s</div></div>
      <div class="hbox"><div class="k">anlık hız v</div><div class="v" id="vv2">0,00 m/s</div></div>
      <div class="hbox"><div class="k">ivme a</div><div class="v" id="av2">–</div></div>
    </div>
    <div id="flat2" class="flat"><div class="ph2">📱</div>
      <div><b>1. Telefonu masaya düz koy</b><br>Ekran yukarı baksın, telefon dik (portre) dursun. Sonra aşağıdaki düğmeye bas.</div>
      <div id="flatInfo" class="finfo">Sensör verisi bekleniyor…</div>
      <button class="btn" id="flatOk">Düz duruyor · sıfırla</button>
      <div style="font-size:14px;color:#4a5366"><b>2.</b> Sonra telefonun <b>kısa kenarlarından birini</b> yavaş yavaş kaldır: ekrandaki yatay düzlem eğik düzleme dönüşecek.</div>
      <button class="btn ghost" id="flatSkip">Sensörsüz devam et (kaydırıcı)</button>
    </div>
  </div>
  <div class="ctrl">
    <div class="r1 wrap">
      <label>L <input type="number" id="Lin2" min="0.2" max="500" step="0.1" value="4"> m</label>
      <label>μ <input type="number" id="mu2" min="0" max="1" step="0.05" value="0" disabled></label>
      <label>Kutu <select id="stack2"><option>1</option><option>2</option><option>3</option></select></label>
      <label>İp <select id="hang2" disabled><option value="0">yok</option><option value="0.5">0,5 kg</option><option value="1">1 kg</option><option value="2">2 kg</option></select></label>
    </div>
    <div class="r1">
      <label style="flex:1"><input type="checkbox" id="man2"> Elle açı</label>
      <input type="range" id="ang2" min="0" max="89" step="1" value="30" style="flex:2">
      <button class="btn ghost mini" id="cal2" title="Telefonu masaya düz koyup yeniden sıfırla">Düz koy · sıfırla</button>
    </div>
    <div class="r2">
      <button class="btn ghost" id="graphBtn2">📊 Grafik</button>
      <button class="btn drop" id="dropBtn2">KAYDIR</button>
      <button class="btn ghost" id="setBtn2">⚙</button>
    </div>
  </div>

  <div class="sheet" id="graphSheet2"><div class="in">
    <h3>Ölçümlerim</h3>
    <div class="seg" id="gmode2"><button data-m="as" class="on">a – sinθ</button><button data-m="tth">t – θ</button></div>
    <canvas id="gcv2" class="gcv"></canvas>
    <table><thead><tr><th>#</th><th>θ</th><th>μ</th><th>m₁/m₂</th><th>t (s)</th><th>v (m/s)</th><th>a</th></tr></thead><tbody id="tbody2"></tbody></table>
    <div class="res"><div class="btns"><button class="btn ghost" id="clrBtn2">Kayıtları sil</button><button class="btn" data-close>Kapat</button></div></div>
  </div></div>
  <div class="sheet" id="resSheet2"><div class="in res" id="resIn2"></div></div>
  <div class="sheet" id="setSheet2"><div class="in set">
    <h3>Ayarlar</h3>
    <label>Yerçekimi ivmesi
      <select id="gSel2"><option value="10">g = 10 m/s²</option><option value="9.81">g = 9,81 m/s²</option></select></label>
    <label>Kuvvet oklarını göster <input type="checkbox" id="frc2" checked></label>
    <label>Stroboskop izi bırak <input type="checkbox" id="trace2" checked></label>
    <label>Varışta titreşim <input type="checkbox" id="vib2" checked></label>
    <p style="font-size:13px;color:#6b7385;line-height:1.4">Açı ölçümü: telefon masaya düz konup “Düz koy · sıfırla” ile 0° yapılır. Kısa kenarlardan biri kaldırılınca, telefon yüzeyinin sıfırlandığı duruşla yaptığı açı θ olarak okunur (iki kısa kenar da olur). Seviye 1–2’de kutu açıyı canlı izler; seviye 3–5’te açı KAYDIR anında sabitlenir.</p>
    <div class="res"><div class="btns"><button class="btn" data-close>Tamam</button></div></div>
  </div></div>
</section>

<div class="toast" id="toast"></div>
</div>

<script>
"use strict";
/* =====================================================================
   PES – Physics Education Simulation
   Aşama 1: Açılış + seviye haritası   Aşama 2: Serbest düşme (5 seviye)
   ===================================================================== */

/* ---------- yardımcılar ---------- */
const $ = s => document.querySelector(s);
const fmt = (x, d=2) => (Math.round(x*10**d)/10**d).toFixed(d).replace('.', ',');
const parseNum = s => parseFloat(String(s).replace(',', '.'));
function toast(msg, ms=2200){ const t=$('#toast'); t.textContent=msg; t.classList.add('show');
  clearTimeout(toast._h); toast._h=setTimeout(()=>t.classList.remove('show'), ms); }
function show(id){ document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('active', s.id===id));
  if(id==='game1') G.onShow(); if(id==='game2') G2.onShow(); if(id==='map') drawMap(); }

/* ---------- ilerleme kaydı (tarayıcıda) ---------- */
const LEVEL_COLORS = ['#14b04b','#5b8fd9','#e8262a','#8e44ad','#e3a008'];
const GAMES = [
  {id:1, name:'Serbest düşme', ready:true},
  {id:2, sid:'2b', name:'Eğik düzlemde hareket', ready:true},
  {id:3, name:'Ses dalgalarını keşfediyorum'},
  {id:4, name:'Işık bir dalga mıdır?'},
  {id:5, name:'Çembersel hareket'},
];
const Store = {
  key:'pes_progress_v1',
  data:{},
  load(){ try{ this.data = JSON.parse(localStorage.getItem(this.key)) || {}; }catch(e){ this.data = {}; } },
  save(){ try{ localStorage.setItem(this.key, JSON.stringify(this.data)); }catch(e){} },
  stars(game, lvl){ return (this.data[game]||{})[lvl] || 0; },
  setStars(game, lvl, s){ this.data[game] = this.data[game]||{}; if(s > (this.data[game][lvl]||0)){ this.data[game][lvl]=s; this.save(); } },
  unlocked(game, lvl){ return lvl===1 || this.stars(game, lvl-1) > 0; }
};
Store.load();

/* ---------- özgün vektör kedi çizimi ---------- */
function catSVG(){
  return `<svg viewBox="-60 -60 120 120" xmlns="http://www.w3.org/2000/svg">
   <circle r="56" fill="#0f5c63" opacity=".95"/>
   <g stroke="#7a4a1a" stroke-width="2" stroke-linecap="round">
    <path d="M18 14 C 40 20, 48 2, 40 -14" fill="none" stroke="#c9822f" stroke-width="7"/>
    <ellipse cx="0" cy="6" rx="28" ry="17" fill="#e0a050"/>
    <path d="M-10 -6 l4 22 M0 -9 l3 24 M10 -8 l2 22" stroke="#b06d25" stroke-width="3"/>
    <line x1="-18" y1="18" x2="-22" y2="34" stroke="#e0a050" stroke-width="7"/>
    <line x1="-6" y1="20" x2="-6" y2="36" stroke="#e0a050" stroke-width="7"/>
    <line x1="10" y1="20" x2="12" y2="36" stroke="#e0a050" stroke-width="7"/>
    <line x1="20" y1="18" x2="26" y2="33" stroke="#e0a050" stroke-width="7"/>
    <circle cx="-30" cy="-6" r="15" fill="#e0a050"/>
    <path d="M-41 -14 l-4 -16 l12 8 Z M-24 -19 l4 -15 l6 14 Z" fill="#e0a050"/>
   </g>
   <circle cx="-35" cy="-8" r="2.4" fill="#1d2433"/><circle cx="-25" cy="-8" r="2.4" fill="#1d2433"/>
   <path d="M-32 -1 q2 2 4 0" stroke="#1d2433" stroke-width="1.5" fill="none"/>
  </svg>`;
}
(function buildSplash(){
  const st = $('#splashStage');
  // tasarımdaki gibi: 4 kare, kedi ters (sırt üstü) konumdan dört ayak üstüne döner
  const poses = [{x:'22%',y:'2%',r:200},{x:'44%',y:'20%',r:130},{x:'42%',y:'50%',r:60},{x:'26%',y:'74%',r:0}];
  poses.forEach((p,i)=>{
    const d=document.createElement('div'); d.className='cat'; d.style.left=p.x; d.style.top=p.y;
    d.style.transform=`rotate(${p.r}deg)`; d.innerHTML=catSVG();
    d.firstChild.style.animationDelay=(i*0.25)+'s'; st.appendChild(d);
  });
  $('#faller').innerHTML = catSVG();
})();

$('#startBtn').addEventListener('click', async ()=>{
  await Sensors.request();          // iOS izin penceresi kullanıcı dokunuşuyla açılmalı
  $('#splash').classList.add('dropping');
  setTimeout(()=>show('map'), 900);
});

/* ---------- seviye haritası ---------- */
function drawMap(){
  const svg = $('#mapSvg');
  const pos = [[85,70],[215,165],[85,265],[215,360],[85,455]];
  let h = '';
  for(let i=0;i<pos.length-1;i++){
    h += `<line x1="${pos[i][0]+30}" y1="${pos[i][1]+30}" x2="${pos[i+1][0]-4}" y2="${pos[i+1][1]+6}" stroke="#333" stroke-width="1.5" stroke-dasharray="5 5"/>`;
  }
  GAMES.forEach((g,gi)=>{
    const [x,y] = pos[gi];
    const sizes = [26,19,13,9,6], step = [0,15,27,36,43];
    let circles = '';
    for(let l=0;l<5;l++){
      const done = Store.stars(g.sid||g.id, l+1) > 0;
      circles += `<circle cx="${x+step[l]}" cy="${y+step[l]}" r="${sizes[l]}" fill="${LEVEL_COLORS[l]}" opacity="${done?1:(g.ready?.28:.15)}" ${done?'stroke="#fff" stroke-width="1.5"':''}/>`;
    }
    const tx = gi%2===0 ? x-30 : x-40, ty = y+64;
    h += `<g class="node" data-g="${g.id}">${circles}
      <rect x="${x-40}" y="${y-35}" width="110" height="110" fill="transparent"/>
      <text class="lbl" x="${tx}" y="${ty}" font-weight="700">Oyun ${g.id}${g.ready?'':' 🔒'}</text>
      <text class="lbl" x="${tx}" y="${ty+16}">${g.name}</text></g>`;
  });
  svg.innerHTML = h;
  svg.querySelectorAll('.node').forEach(n=>n.addEventListener('click', ()=>{
    const id = +n.dataset.g;
    if(id===1) show('game1'); else if(id===2) show('game2'); else toast(`Oyun ${id} bir sonraki aşamada eklenecek.`);
  }));
}

/* =====================================================================
   SENSÖRLER: yönelim (dik tutma) + ivmeölçer (sallayınca bırakma)
   ===================================================================== */
const Sensors = {
  beta:null, gamma:null, has:false, lastShake:0, onShake:null,
  async request(){
    try{
      if(typeof DeviceOrientationEvent!=='undefined' && DeviceOrientationEvent.requestPermission) await DeviceOrientationEvent.requestPermission();
      if(typeof DeviceMotionEvent!=='undefined' && DeviceMotionEvent.requestPermission) await DeviceMotionEvent.requestPermission();
    }catch(e){ /* izin verilmezse sensörsüz mod */ }
    if(this._bound) return; this._bound = true;
    window.addEventListener('deviceorientation', e=>{
      if(e.beta==null) return; this.has = true; this.beta = e.beta; this.gamma = e.gamma;
    });
    window.addEventListener('devicemotion', e=>{
      const a = e.accelerationIncludingGravity; if(!a || a.x==null) return;
      const m = Math.hypot(a.x, a.y, a.z);
      // dinlenmede |a| ≈ 9,8 m/s²; belirgin sapma = sallama/titreşim
      if(Math.abs(m-9.81) > 7 && performance.now()-this.lastShake > 1200){
        this.lastShake = performance.now(); this.onShake && this.onShake();
      }
    });
  },
  // Telefon dik: beta ≈ 90° (portre) ve yana yatıklık küçük
  upright(){ if(this.beta==null) return null;
    return Math.abs(Math.abs(this.beta)-90) < 20 && Math.abs(this.gamma||0) < 30; }
};

/* =====================================================================
   OYUN 1 – SERBEST DÜŞME
   Fizik:  y(t) = h − ½ g t² ;  t_düşme = √(2h/g) ;  v_çarpma = g·t = √(2gh)
   Ölçek:  ekranın zemin→tepe yüksekliği = H metre (kullanıcı belirler)
   ===================================================================== */
const PLANETS = [
  {n:'Ay', g:1.62},{n:'Mars', g:3.71},{n:'Merkür', g:3.70},{n:'Venüs', g:8.87},
  {n:'Jüpiter', g:24.79},{n:'Satürn', g:10.44},{n:'Neptün', g:11.15},{n:'Plüton', g:0.62},{n:'Titan', g:1.35}
];
const LEVELS = [
  {t:'Keşfet', d:'Topu parmağınla istediğin yüksekliğe sürükle, <b>BIRAK</b>’a bas (ya da topa dokun / telefonu salla). Farklı <b>3 yükseklik</b> dene; süre ve hızın h ile nasıl değiştiğini grafikte incele.'},
  {t:'Süreyi tahmin et', d:'Yüksekliği seç, düşme süresini <b>bırakmadan önce</b> tahmin et.'},
  {t:'Hedef süre', d:'Top tam hedef sürede yere düşmeli. Gereken yüksekliği hesapla ve topu oraya yerleştir.'},
  {t:'Hedef çarpma hızı', d:'Top yere hedef hızla çarpmalı. Gereken yüksekliği hesapla ve topu oraya yerleştir.'},
  {t:'Gizemli gezegen', d:'Başka bir gezegendesin; g bilinmiyor ve hız göstergesi kapalı. Ölçümlerinden <b>g</b>’yi hesapla.'},
];
function starsFromErr(e){ return e<=0.03?3 : e<=0.07?2 : e<=0.15?1 : 0; }

const G = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  H:20, h:15, gEarth:10, g:10, speed:1,
  phase:'ready', tStart:0, simT:0, tFall:0, vImpact:0, trace:[], barAng:0,
  level:1, target:null, planet:null, l1Heights:[], trials:[], gmode:'ht',
  noSensor:false, drag:null,

  init(){
    this.cv = $('#cv'); this.ctx = this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap'));
    this.bindUI(); this.buildChips(); this.setLevel(1);
    Sensors.onShake = ()=>{ if($('#game1').classList.contains('active') && $('#shakeChk').checked) this.release('sallama'); };
    requestAnimationFrame(t=>this.loop(t));
  },
  onShow(){ this.resize(); this.buildChips(); this.keepAwake(); },
  async keepAwake(){ try{ if('wakeLock' in navigator && !this._wl) this._wl = await navigator.wakeLock.request('screen'); }catch(e){} },

  /* ----- geometri ----- */
  resize(){
    const r = $('#stageWrap').getBoundingClientRect(); if(!r.width) return;
    this.dpr = Math.min(window.devicePixelRatio||1, 3);
    this.cv.width = r.width*this.dpr; this.cv.height = r.height*this.dpr;
    this.W = r.width; this.Hpx = r.height;
  },
  get groundY(){ return this.Hpx - 28; },
  get topY(){ return 22; },
  get ppm(){ return (this.groundY - this.topY) / this.H; },       // piksel / metre
  yToPx(y){ return this.groundY - y*this.ppm; },
  ballR(){ return 14; },
  ballX(){ return this.W*0.40; },

  /* ----- arayüz ----- */
  bindUI(){
    $('#g1Back').onclick = ()=>show('map');
    $('#Hin').addEventListener('change', e=>{
      let v = parseNum(e.target.value); if(!(v>0)) v = 20; v = Math.min(5000, Math.max(0.5, v));
      e.target.value = v; const ratio = this.h/this.H; this.H = v; this.h = Math.min(v*0.98, ratio*v);
      this.reset(); if(this.level>=3) this.newTarget();
    });
    $('#spd').onchange = e=>{ this.speed = +e.target.value; };
    $('#dropBtn').onclick = ()=>{ this.phase==='ready' ? this.release('düğme') : this.reset(); };
    $('#graphBtn').onclick = ()=>{ this.renderTable(); $('#graphSheet').classList.add('show'); this.drawGraph(); };
    $('#setBtn').onclick = ()=>$('#setSheet').classList.add('show');
    $('#clrBtn').onclick = ()=>{ this.trials = []; this.renderTable(); this.drawGraph(); };
    $('#gSel').onchange = e=>{ this.gEarth = +e.target.value; if(this.level<5) this.g = this.gEarth; this.reset(); if(this.level>=3 && this.level<5) this.newTarget(); };
    $('#noSensorBtn').onclick = ()=>{ this.noSensor = true; };
    document.querySelectorAll('[data-close]').forEach(b=>b.onclick=()=>b.closest('.sheet').classList.remove('show'));
    document.querySelectorAll('.sheet').forEach(s=>s.addEventListener('click', e=>{ if(e.target===s) s.classList.remove('show'); }));
    $('#gmode').querySelectorAll('button').forEach(b=>b.onclick=()=>{
      $('#gmode').querySelectorAll('button').forEach(x=>x.classList.toggle('on', x===b)); this.gmode=b.dataset.m; this.drawGraph(); });

    // sürükle = yükseklik seç ; kısa dokunuş = bırak
    const cv = this.cv;
    cv.addEventListener('pointerdown', e=>{
      const p = this.pt(e); const by = this.yToPx(this.h) - this.ballR();
      const nearBall = Math.hypot(p.x-this.ballX(), p.y-by) < 46;
      const nearLine = Math.abs(p.x-this.ballX()) < 60;
      if(!(nearBall || nearLine)) return;
      if(this.phase!=='ready') this.reset();
      this.drag = {x0:p.x, y0:p.y, t0:performance.now(), moved:false, nearBall};
      cv.setPointerCapture(e.pointerId);
    });
    cv.addEventListener('pointermove', e=>{
      if(!this.drag) return; const p = this.pt(e);
      if(Math.abs(p.y-this.drag.y0) > 6) this.drag.moved = true;
      if(this.drag.moved){
        const y = (this.groundY - (p.y + this.ballR())) / this.ppm;
        this.h = Math.max(this.H*0.02, Math.min(this.H*0.98, y));
      }
    });
    const up = ()=>{ if(!this.drag) return;
      const tap = !this.drag.moved && performance.now()-this.drag.t0 < 350 && this.drag.nearBall;
      this.drag = null; if(tap) this.release('dokunma'); };
    cv.addEventListener('pointerup', up); cv.addEventListener('pointercancel', up);
  },
  pt(e){ const r = this.cv.getBoundingClientRect(); return {x:e.clientX-r.left, y:e.clientY-r.top}; },

  buildChips(){
    const c = $('#chips'); c.innerHTML='';
    for(let l=1;l<=5;l++){
      const b = document.createElement('button'); b.className='chip'; b.style.background=LEVEL_COLORS[l-1];
      const s = Store.stars(1,l); if(s) b.classList.add('done'); if(l===this.level) b.classList.add('on');
      b.innerHTML = (Store.unlocked(1,l)?l:'🔒') + (s?`<span class="st">${'★'.repeat(s)}</span>`:'');
      b.onclick = ()=>{ if(!Store.unlocked(1,l)) return toast('Önce bir önceki seviyeyi geç.'); this.setLevel(l); };
      c.appendChild(b);
    }
  },

  setLevel(l){
    this.level = l; this.l1Heights = []; this.planet = null;
    this.g = this.gEarth;
    if(l===5){ this.planet = PLANETS[Math.floor(Math.random()*PLANETS.length)]; this.g = this.planet.g; }
    this.reset(); this.target = null; if(l===3||l===4) this.newTarget();
    this.renderTask(); this.buildChips();
  },
  newTarget(){
    // ulaşılabilir hedef: h ∈ [0,25H ; 0,9H]
    const hT = this.H*(0.25 + Math.random()*0.65);
    if(this.level===3) this.target = Math.round(Math.sqrt(2*hT/this.g)*100)/100;           // s
    if(this.level===4) this.target = Math.round(Math.sqrt(2*this.g*hT)*10)/10;             // m/s
    this.renderTask();
  },
  renderTask(){
    const L = LEVELS[this.level-1]; let h = `<b>Seviye ${this.level} – ${L.t}.</b> ${L.d}`;
    const gTxt = this.level<5 ? ` <span style="color:#555">(g = ${fmt(this.g, this.g%1?2:0)} m/s²)</span>` : '';
    h += gTxt;
    if(this.level===2) h += `<div class="row">Tahminim: t = <input id="pred" inputmode="decimal" placeholder="?"> s</div>`;
    if(this.level===3) h += `<div class="row">🎯 Hedef süre: <b style="font-size:17px">${fmt(this.target)} s</b> <button class="btn ghost mini" id="nt">Yeni hedef</button></div>`;
    if(this.level===4) h += `<div class="row">🎯 Hedef çarpma hızı: <b style="font-size:17px">${fmt(this.target,1)} m/s</b> <button class="btn ghost mini" id="nt">Yeni hedef</button></div>`;
    if(this.level===5) h += `<div class="row">g = <input id="gAns" inputmode="decimal" placeholder="?"> m/s² <button class="btn mini" id="gChk">Kontrol et</button></div>`;
    $('#task').innerHTML = h;
    const nt = $('#nt'); if(nt) nt.onclick = ()=>{ this.reset(); this.newTarget(); };
    const gc = $('#gChk'); if(gc) gc.onclick = ()=>this.checkG();
  },

  /* ----- deney akışı ----- */
  reset(){ this.phase='ready'; this.simT=0; this.trace=[]; this.barAng=0; $('#dropBtn').textContent='BIRAK'; this.updHud(); },
  canRelease(){
    if(!$('#uprightChk').checked || this.noSensor || !Sensors.has) return true;
    return Sensors.upright();
  },
  release(src){
    if(this.phase!=='ready') return;
    if(!this.canRelease()) return toast('Önce telefonu dik tut.');
    if(this.level===2){
      const p = parseNum(($('#pred')||{}).value);
      if(!(p>0)) { toast('Önce süre tahminini yaz.'); $('#pred') && $('#pred').focus(); return; }
      this.prediction = p;
    }
    this.phase='falling'; this.tStart = performance.now(); this.simT = 0; this.trace=[{t:0,y:this.h}];
    this.tFall = Math.sqrt(2*this.h/this.g); this.vImpact = this.g*this.tFall;
    this.h0 = this.h; $('#dropBtn').textContent='…';
    const dtTrace = this.niceStep(this.tFall/10); this.dtTrace = dtTrace; this.nextTrace = dtTrace;
  },
  niceStep(x){ const p = 10**Math.floor(Math.log10(x)), m = x/p; return (m<1.5?1:m<3.5?2:m<7.5?5:10)*p; },
  land(){
    this.phase='landed'; this.simT = this.tFall; $('#dropBtn').textContent='Yeniden';
    if($('#vibChk').checked && navigator.vibrate) navigator.vibrate(70);
    this.click();
    this.trials.push({h:this.h0, t:this.tFall, v:this.vImpact, g:this.g, lvl:this.level});
    this.evaluate();
  },
  click(){ try{ const A = this.ac || (this.ac = new (window.AudioContext||window.webkitAudioContext)());
    const o=A.createOscillator(), g=A.createGain(); o.frequency.value=160; g.gain.setValueAtTime(.35,A.currentTime);
    g.gain.exponentialRampToValueAtTime(.001,A.currentTime+.15); o.connect(g).connect(A.destination); o.start(); o.stop(A.currentTime+.16);}catch(e){} },

  /* ----- seviye değerlendirme ----- */
  evaluate(){
    const L = this.level, t = this.tFall, v = this.vImpact;
    if(L===1){
      if(!this.l1Heights.some(x=>Math.abs(x-this.h0) < this.H*0.05)) this.l1Heights.push(this.h0);
      const n = this.l1Heights.length;
      if(n<3) return toast(`Güzel! ${n}/3 farklı yükseklik denendi.`);
      if(n===3) this.result(3, `Üç farklı yükseklik denedin. Yükseklik 4 katına çıkınca süre yalnızca <b>2 katına</b> çıkar mı? Grafikte <b>h – t²</b> görünümüne bak: noktalar bir doğru üzerinde ise h ∝ t² demektir. Eğim = g/2.`);
      return;
    }
    if(L===2){ const e = Math.abs(this.prediction - t)/t;
      return this.result(starsFromErr(e), `Tahminin <b>${fmt(this.prediction)} s</b>, ölçülen süre <b>${fmt(t,3)} s</b>. Hata: %${fmt(e*100,1)}<br><small>İpucu: t = √(2h / g)</small>`); }
    if(L===3){ const e = Math.abs(t - this.target)/this.target;
      return this.result(starsFromErr(e), `Hedef ${fmt(this.target)} s, senin süren <b>${fmt(t,3)} s</b>. Hata: %${fmt(e*100,1)}<br><small>Gerekli yükseklik: h = ½·g·t² = ${fmt(0.5*this.g*this.target**2)} m</small>`); }
    if(L===4){ const e = Math.abs(v - this.target)/this.target;
      return this.result(starsFromErr(e), `Hedef ${fmt(this.target,1)} m/s, çarpma hızın <b>${fmt(v,2)} m/s</b>. Hata: %${fmt(e*100,1)}<br><small>Gerekli yükseklik: h = v² / (2g) = ${fmt(this.target**2/(2*this.g))} m</small>`); }
    if(L===5) toast('Ölçümün kaydedildi. g’yi hesaplayıp yaz ve “Kontrol et”e bas.', 2800);
  },
  checkG(){
    const a = parseNum(($('#gAns')||{}).value);
    if(!(a>0)) return toast('Önce g değerini yaz.');
    if(!this.trials.some(x=>x.lvl===5 && x.g===this.g)) return toast('Önce en az bir düşme ölçümü yap.');
    const e = Math.abs(a - this.g)/this.g;
    this.result(starsFromErr(e), `Senin değerin ${fmt(a,2)} m/s², gerçek değer <b>${fmt(this.g,2)} m/s²</b>. Hata: %${fmt(e*100,1)}<br>Bu gezegen: <b>${this.planet.n}</b>!<br><small>Yöntem: g = 2h / t²</small>`, true);
  },
  result(stars, html, newPlanet){
    const L = this.level; Store.setStars(1, L, stars); this.buildChips();
    const st = [1,2,3].map(i=>`<span class="${i<=stars?'':'off'}">★</span>`).join('');
    const pass = stars>0, last = L===5;
    $('#resIn').innerHTML = `<h3>${pass?'Tebrikler!':'Biraz daha yaklaş!'}</h3><div class="stars">${st}</div><p>${html}</p>
      <div class="btns"><button class="btn ghost" id="rAgain">Tekrar dene</button>
      ${pass&&!last?'<button class="btn" id="rNext">Sonraki seviye ›</button>':''}
      ${pass&&last?'<button class="btn" id="rMap">Haritaya dön</button>':''}</div>`;
    $('#resSheet').classList.add('show');
    const close = ()=>$('#resSheet').classList.remove('show');
    $('#rAgain').onclick = ()=>{ close(); this.reset(); if(L===3||L===4) this.newTarget(); if(newPlanet) this.setLevel(5); };
    if($('#rNext')) $('#rNext').onclick = ()=>{ close(); this.setLevel(L+1); };
    if($('#rMap')) $('#rMap').onclick = ()=>{ close(); show('map'); };
  },

  /* ----- döngü ----- */
  loop(now){
    if(this.phase==='falling'){
      this.simT = (now - this.tStart)/1000 * this.speed;
      while(this.simT >= this.nextTrace && this.nextTrace < this.tFall){
        this.trace.push({t:this.nextTrace, y:this.h0 - 0.5*this.g*this.nextTrace**2}); this.nextTrace += this.dtTrace; }
      this.barAng = Math.min(Math.PI/2, ((now-this.tStart)/1000)*14);
      if(this.simT >= this.tFall) this.land();
    } else if(this.phase==='landed'){ this.barAng = Math.PI/2; }
    this.updHud(); this.updOrient(); this.draw();
    requestAnimationFrame(t=>this.loop(t));
  },
  curY(){ if(this.phase==='ready') return this.h;
    if(this.phase==='landed') return 0;
    return Math.max(0, this.h0 - 0.5*this.g*this.simT**2); },
  updHud(){
    const y = this.curY(), t = this.phase==='ready'?0:this.simT, v = this.g*t;
    $('#hv').textContent = fmt(this.phase==='ready'?this.h:this.h0, 2) + ' m';
    $('#tv').textContent = fmt(t,3) + ' s';
    $('#vv').textContent = this.level===5 ? '— gizli —' : fmt(v,2) + ' m/s';
  },
  updOrient(){
    const o = $('#orient'), need = $('#uprightChk').checked && !this.noSensor;
    if(!Sensors.has){ o.textContent = '📱 sensör yok (dokunmatik mod)'; o.className=''; $('#tiltWarn').classList.remove('show'); return; }
    const up = Sensors.upright();
    o.textContent = up ? `📱 dik ✓ (${Math.round(Sensors.beta)}°)` : `📱 eğik (${Math.round(Sensors.beta)}°)`;
    o.className = up ? '' : 'bad';
    $('#tiltWarn').classList.toggle('show', need && !up && this.phase==='ready');
  },

  /* ----- çizim ----- */
  draw(){
    const c = this.ctx, W = this.W, H = this.Hpx; if(!W) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    // gökyüzü
    const gr = c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eaf2ff'); gr.addColorStop(1,'#ffffff');
    c.fillStyle = gr; c.fillRect(0,0,W,H);
    // cetvel (metre)
    const step = this.niceStep(this.H/8), x0 = 40;
    c.strokeStyle='#9aa3b5'; c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='right'; c.textBaseline='middle';
    c.beginPath(); c.moveTo(x0, this.groundY); c.lineTo(x0, this.topY); c.stroke();
    for(let m=0; m<=this.H+1e-9; m+=step/5){
      const y = this.yToPx(m), major = Math.abs(m/step - Math.round(m/step)) < 1e-6;
      c.beginPath(); c.moveTo(x0, y); c.lineTo(x0 - (major?9:4), y); c.stroke();
      if(major){ c.fillText(fmt(m, step<1?1:0), x0-11, y);
        c.save(); c.strokeStyle='rgba(120,140,180,.12)'; c.beginPath(); c.moveTo(x0,y); c.lineTo(W,y); c.stroke(); c.restore(); }
    }
    c.save(); c.translate(11, this.topY+4); c.fillStyle='#4a5366'; c.textAlign='left'; c.fillText('m', -2, 0); c.restore();
    // zemin
    c.fillStyle='#3f6fb5'; c.fillRect(x0, this.groundY, W-x0-6, 6);
    c.fillStyle='#c7cfdd'; for(let x=x0; x<W-6; x+=10){ c.fillRect(x, this.groundY+6, 5, 3); }

    const bx = this.ballX(), r = this.ballR();
    const hRel = this.phase==='ready' ? this.h : this.h0;
    const yBar = this.yToPx(hRel);
    // düşüş doğrultusu
    c.setLineDash([4,5]); c.strokeStyle='#8a93a6'; c.beginPath(); c.moveTo(bx, yBar); c.lineTo(bx, this.groundY); c.stroke(); c.setLineDash([]);
    // h ok işareti
    c.strokeStyle='#1d2433'; c.fillStyle='#1d2433'; c.lineWidth=1.2;
    const ax = bx - 48; c.beginPath(); c.moveTo(ax, yBar); c.lineTo(ax, this.groundY); c.stroke();
    [[yBar,1],[this.groundY,-1]].forEach(([yy,d])=>{ c.beginPath(); c.moveTo(ax,yy); c.lineTo(ax-4,yy+6*d); c.lineTo(ax+4,yy+6*d); c.fill(); });
    c.font='bold 13px system-ui'; c.textAlign='right'; c.fillText('h', ax-6, (yBar+this.groundY)/2);
    c.lineWidth=1;
    // menteşeli çubuk (basınca aşağı döner)
    const px = bx - 34, len = 72;
    c.save(); c.translate(px, yBar); c.rotate(this.barAng);
    c.fillStyle='#3f6fb5'; c.fillRect(0,-3,len,6); c.restore();
    c.fillStyle='#1d2433'; c.beginPath(); c.arc(px, yBar, 4, 0, 7); c.fill();
    // stroboskop izi
    if($('#traceChk').checked && this.trace.length){
      this.trace.forEach((p,i)=>{ const yy = this.yToPx(p.y) - r;
        c.fillStyle='rgba(150,135,80,.28)'; c.beginPath(); c.arc(bx, yy, r, 0, 7); c.fill();
        c.fillStyle='#6b7385'; c.font='10px system-ui'; c.textAlign='left';
        if(i>0) c.fillText(fmt(p.t, this.dtTrace<0.1?2:1)+' s', bx+r+4, yy); });
    }
    // top
    const yb = this.yToPx(this.curY()) - r;
    const bg = c.createRadialGradient(bx-4, yb-5, 2, bx, yb, r); bg.addColorStop(0,'#c9b878'); bg.addColorStop(1,'#8c7a3a');
    c.fillStyle=bg; c.beginPath(); c.arc(bx, yb, r, 0, 7); c.fill();
    c.fillStyle='#1d2433'; c.font='bold 12px system-ui'; c.textAlign='left'; c.fillText('top', bx+r+5, yb-8);
    if(this.phase==='ready'){ c.fillStyle='#6b7385'; c.font='11px system-ui'; c.fillText('↕ sürükle · dokun = bırak', bx+r+5, yb+7); }
    // ölçek etiketi
    c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left';
    c.fillText(`Ölçek: ekran = ${fmt(this.H, this.H%1?1:0)} m`, x0+6, this.groundY+18);
  },

  /* ----- grafik + tablo ----- */
  renderTable(){
    $('#tbody').innerHTML = this.trials.map((r,i)=>`<tr><td>${i+1}</td><td>${fmt(r.h)}</td><td>${fmt(r.t,3)}</td>
      <td>${r.lvl===5?'?':fmt(r.v)}</td><td>${r.lvl===5?'?':fmt(r.g,r.g%1?2:0)}</td></tr>`).join('') ||
      '<tr><td colspan="5" style="text-align:center;color:#888">Henüz ölçüm yok</td></tr>';
  },
  drawGraph(){
    const cv = $('#gcv'), r = cv.getBoundingClientRect(), d = this.dpr; cv.width = r.width*d; cv.height = r.height*d;
    const c = cv.getContext('2d'); c.setTransform(d,0,0,d,0,0); const W=r.width, H=r.height;
    c.clearRect(0,0,W,H);
    const m = this.gmode, g = this.g;
    const data = this.trials.filter(x=>x.g===g);
    const X = p => m==='ht2' ? p.t*p.t : p.t;
    const Y = p => m==='vt' ? p.v : p.h;
    const xl = m==='ht2'?'t² (s²)':'t (s)', yl = m==='vt'?'v (m/s)':'h (m)';
    let xmax = Math.max(m==='ht2'?2*this.H/g:Math.sqrt(2*this.H/g), ...data.map(X)) * 1.05;
    let ymax = Math.max(m==='vt'?Math.sqrt(2*g*this.H):this.H, ...data.map(Y)) * 1.05;
    const L=46,R=10,T=12,B=34, pw=W-L-R, ph=H-T-B;
    const sx = x => L + x/xmax*pw, sy = y => T + ph - y/ymax*ph;
    c.strokeStyle='#ccd'; c.fillStyle='#556'; c.font='11px system-ui'; c.lineWidth=1;
    const xs = this.niceStep(xmax/5), ys = this.niceStep(ymax/5);
    c.textAlign='center'; c.textBaseline='top';
    for(let x=0;x<=xmax;x+=xs){ c.beginPath(); c.moveTo(sx(x),T); c.lineTo(sx(x),T+ph); c.strokeStyle='#eef'; c.stroke(); c.fillText(fmt(x, xs<1?1:0), sx(x), T+ph+4); }
    c.textAlign='right'; c.textBaseline='middle';
    for(let y=0;y<=ymax;y+=ys){ c.beginPath(); c.moveTo(L,sy(y)); c.lineTo(L+pw,sy(y)); c.strokeStyle='#eef'; c.stroke(); c.fillText(fmt(y, ys<1?1:0), L-5, sy(y)); }
    c.strokeStyle='#556'; c.strokeRect(L,T,pw,ph);
    c.textAlign='center'; c.textBaseline='bottom'; c.fillText(xl, L+pw/2, H-1);
    c.save(); c.translate(11, T+ph/2); c.rotate(-Math.PI/2); c.textBaseline='middle'; c.fillText(yl,0,0); c.restore();
    // kuramsal eğri
    if(this.level!==5){
      c.strokeStyle='#3f6fb5'; c.lineWidth=2; c.beginPath();
      for(let i=0;i<=100;i++){ const x = xmax*i/100; const t = m==='ht2'?Math.sqrt(x):x;
        const y = m==='vt' ? g*t : 0.5*g*t*t; i?c.lineTo(sx(x),sy(y)):c.moveTo(sx(x),sy(y)); }
      c.stroke();
      c.fillStyle='#3f6fb5'; c.textAlign='left'; c.textBaseline='top'; c.font='12px system-ui';
      c.fillText(m==='vt'?`v = g·t  (eğim = g = ${fmt(g,2)})`: m==='ht2'?`h = ½g·t²  (eğim = g/2 = ${fmt(g/2,2)})`:'h = ½·g·t²', L+6, T+4);
    }
    // ölçümler
    c.fillStyle='#d23a2f';
    data.forEach(p=>{ if(this.level===5 && m==='vt') return; c.beginPath(); c.arc(sx(X(p)), sy(Y(p)), 4.5, 0, 7); c.fill(); });
    if(!data.length){ c.fillStyle='#999'; c.textAlign='center'; c.textBaseline='middle'; c.fillText('Bırakma yaptıkça noktalar burada belirecek', L+pw/2, T+ph/2); }
  }
};

/* =====================================================================
   OYUN 2 – EĞİK DÜZLEMDE KAYAN CİSİM  (versiyon 2)
   Açı ölçümü: telefon masaya düz konup "sıfırlanır" (yukarı yön u0 kaydedilir).
   Sonra kısa kenarı kaldırılınca telefon yüzeyinin masayla açısı:
       θ = arccos( u · u0 ),   u = (−sinγ·cosβ , sinβ , cosβ·cosγ)
   Seviye 1–2 (canlı): kutu, o anki θ ile her karede hareket eder.
       Kayma koşulu: tanθ > μs      İvme: a = g(sinθ − μk cosθ)
   Seviye 3–5: açı KAYDIR anında sabitlenir (sürüm 1'deki gibi).
       a = g·(m₁ sinθ − μk m₁ cosθ − m₂) / (m₁ + m₂) ,  t = √(2L/a)
   ===================================================================== */
const LEVELS2 = [
  {t:'Sürtünmesiz eğik düzlem', d:'Telefon masada düzken düzlem <b>yataydır</b>, kutu durur. Telefonun <b>kısa kenarlarından birini</b> yavaşça kaldır: düzlem eğik düzleme döner ve sürtünmesiz yüzeyde kutu en küçük eğimde bile kayar, <b>a = g·sinθ</b>. <b>3 farklı açıda</b> kaydır, sonra grafikte a – sinθ’ya bak. İstersen <b>TUT</b> ile kutuyu tutup açıyı ayarla, sonra <b>BIRAK</b>.'},
  {t:'Sürtünme ve kayma açısı', d:'Bu yüzey sürtünmeli. Telefonu düz konumdan <b>çok yavaş</b> kaldır: kutu bir açıya kadar durur, sonra kaymaya başlar. Bu kayma açısını (θk) oku, <b>μ = tan θk</b> ile sürtünme katsayısını hesapla ve birimini seç.'},
  {t:'Hedef süre', d:'Kutu tam hedef sürede alta ulaşmalı. Telefonun eğimini ayarla, sonra kaydır.'},
  {t:'Gizemli sürtünme', d:'Yüzeyin sürtünme katsayısı gizli. Ölçümlerinden <b>μ</b>’yü hesapla.'},
  {t:'İpli sistem', d:'Kutular, makaradan sarkan bir kütleye iple bağlı. Kaydırmadan önce <b>ivmeyi tahmin et</b>.'},
];
const D2R = Math.PI/180;
const G2 = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  L:4, mu:0, muS:0, n:1, m2:0, gE:10, g:10,
  theta:0, thSm:null, u0:[0,0,1], wrongEdge:false, flatOpen:false,
  phase:'ready', tStart:0, simT:0, tEnd:0, a:0, vEnd:0, trace:[], thRun:30,
  s:0, v:0, moving:false, held:false, tRun:0, sinInt:0, nextTr:0, thc:null, thcLast:null, lastNow:0,
  level:1, target:null, trials:[], l1Angles:[], gmode:'as', hide:false, hideMu:false,

  init(){
    this.cv=$('#cv2'); this.ctx=this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap2'));
    try{ const u=JSON.parse(localStorage.getItem('pes_v2_flat')); if(Array.isArray(u)&&u.length===3) this.u0=u; }catch(e){}
    this.bind(); this.setLevel(1);
    requestAnimationFrame(t=>this.loop(t));
  },
  onShow(){ this.resize(); this.buildChips(); G.keepAwake(); this.showFlat(); },
  resize(){ const r=$('#stageWrap2').getBoundingClientRect(); if(!r.width) return;
    this.dpr=Math.min(devicePixelRatio||1,3); this.cv.width=r.width*this.dpr; this.cv.height=r.height*this.dpr; this.W=r.width; this.Hpx=r.height; },
  live(){ return this.level<=2; },

  /* ----- açı: telefonun yukarı yön vektörü ----- */
  upVec(){ const b=Sensors.beta*D2R, g=(Sensors.gamma||0)*D2R;
    return [-Math.sin(g)*Math.cos(b), Math.sin(b), Math.cos(b)*Math.cos(g)]; },
  tiltFrom(u0){ const u=this.upVec(), d=u[0]*u0[0]+u[1]*u0[1]+u[2]*u0[2];
    return Math.acos(Math.max(-1,Math.min(1,d)))/D2R; },

  /* ----- başlangıç: telefonu düz koy + sıfırla ----- */
  showFlat(){ this.flatOpen=true; $('#flat2').classList.add('show'); },
  hideFlat(){ this.flatOpen=false; $('#flat2').classList.remove('show'); },
  async calibrate(){
    await Sensors.request();               // iOS: izin penceresi dokunuşla açılır
    for(let i=0;i<8 && Sensors.beta==null;i++) await new Promise(r=>setTimeout(r,100));
    if(Sensors.beta==null){ $('#man2').checked=true; this.theta=0; $('#ang2').value=0; this.hideFlat(); this.reset();
      return toast('Sensör bulunamadı. Açıyı alttaki kaydırıcıyla vereceksin.',3000); }
    this.u0=this.upVec(); try{ localStorage.setItem('pes_v2_flat',JSON.stringify(this.u0)); }catch(e){}
    $('#man2').checked=false; this.thSm=0; this.theta=0; this.hideFlat(); this.reset();
    toast('Sıfırlandı: bu duruş = 0°. Şimdi kısa kenarlardan birini yavaşça kaldır.',3200);
  },

  bind(){
    $('#g2Back').onclick=()=>show('map');
    $('#flatOk').onclick=()=>this.calibrate();
    $('#flatSkip').onclick=()=>{ $('#man2').checked=true; this.theta=0; $('#ang2').value=0; this.hideFlat(); this.reset();
      toast('Elle açı modu: kaydırıcıyı yavaşça sağa çek.',2600); };
    $('#Lin2').onchange=e=>{ let v=parseNum(e.target.value); if(!(v>0)) v=4; v=Math.min(500,Math.max(0.2,v)); e.target.value=v; this.L=v; this.reset(); if(this.level===3) this.newTarget(); else this.renderTask(); };
    $('#stack2').onchange=e=>{ this.n=+e.target.value; this.reset(); };
    $('#ang2').oninput=e=>{ if(this.manual()) this.theta=+e.target.value; };
    $('#man2').onchange=()=>{ if(this.manual()) this.theta=+$('#ang2').value; };
    $('#cal2').onclick=()=>this.showFlat();
    $('#dropBtn2').onclick=()=>this.mainAction();
    $('#graphBtn2').onclick=()=>{ this.renderTable(); $('#graphSheet2').classList.add('show'); this.drawGraph(); };
    $('#setBtn2').onclick=()=>$('#setSheet2').classList.add('show');
    $('#clrBtn2').onclick=()=>{ this.trials=[]; this.renderTable(); this.drawGraph(); };
    $('#gSel2').onchange=e=>{ this.gE=+e.target.value; this.g=this.gE; this.reset(); if(this.level===3) this.newTarget(); else this.renderTask(); };
    $('#gmode2').querySelectorAll('button').forEach(b=>b.onclick=()=>{
      $('#gmode2').querySelectorAll('button').forEach(x=>x.classList.toggle('on',x===b)); this.gmode=b.dataset.m; this.drawGraph(); });
    this.cv.addEventListener('pointerdown', e=>{
      const r=this.cv.getBoundingClientRect(), p={x:e.clientX-r.left,y:e.clientY-r.top};
      const b=this.blockPos(); if(Math.hypot(p.x-b.x,p.y-b.y)<50) this.mainAction();
    });
  },
  mainAction(){
    if(this.live()){ if(this.phase==='ready') this.held=!this.held; else this.reset(); return; }
    this.phase==='ready'?this.release():this.reset();
  },
  manual(){ return $('#man2').checked || !Sensors.has; },
  curTheta(){ return (this.live() || this.phase==='ready') ? this.theta : this.thRun; },

  buildChips(){
    const c=$('#chips2'); c.innerHTML='';
    for(let l=1;l<=5;l++){
      const b=document.createElement('button'); b.className='chip'; b.style.background=LEVEL_COLORS[l-1];
      const s=Store.stars('2b',l); if(s) b.classList.add('done'); if(l===this.level) b.classList.add('on');
      b.innerHTML=(Store.unlocked('2b',l)?l:'🔒')+(s?`<span class="st">${'★'.repeat(s)}</span>`:'');
      b.onclick=()=>{ if(!Store.unlocked('2b',l)) return toast('Önce bir önceki seviyeyi geç.'); this.setLevel(l); };
      c.appendChild(b);
    }
  },
  setLevel(l){
    this.level=l; this.l1Angles=[]; this.g=this.gE; this.thcLast=null; this.held=false;
    const R=(a,b,s)=>Math.round((a+Math.random()*(b-a))/s)*s;
    this.hideMu=false; this.hide=false;
    if(l===1){ this.mu=0; this.muS=0; this.m2=0; this.n=+$('#stack2').value||1; }
    if(l===2){ this.muS=+R(0.15,0.6,0.01).toFixed(2); this.mu=+(0.8*this.muS).toFixed(2); this.n=1; this.m2=0; this.hideMu=true; }
    if(l===3){ this.mu=0.2; this.n=1; this.m2=0; }
    if(l===4){ this.mu=+R(0.1,0.5,0.01).toFixed(2); this.n=1; this.m2=0; this.hide=true; this.hideMu=true; }
    if(l===5){ this.mu=0.1; this.n=R(1,3,1); this.m2=[0.5,1][Math.floor(Math.random()*2)]; this.hide=true; }
    if(l>=3) this.muS = this.mu ? this.mu+0.05 : 0;
    $('#mu2').value=this.hideMu?'':this.mu; $('#hang2').value=this.m2;
    $('#stack2').disabled = l!==1; if(l!==1) $('#stack2').value=this.n;
    this.reset(); this.target=null; if(l===3) this.newTarget(); this.renderTask(); this.buildChips();
  },
  accel(thDeg){ const t=thDeg*D2R, m1=this.n, g=this.g;
    const drive=m1*g*Math.sin(t)-this.m2*g, holdS=this.muS*m1*g*Math.cos(t);
    if(drive<=holdS) return {moves:false, up: -drive>holdS};
    return {moves:true, a:(drive-this.mu*m1*g*Math.cos(t))/(m1+this.m2)}; },
  newTarget(){ // 25°–65° arası bir açıyla ulaşılabilir hedef süre
    const th=25+Math.random()*40, a=this.accel(th).a; this.target=Math.round(Math.sqrt(2*this.L/a)*100)/100; this.renderTask(); },
  renderTask(){
    const L=LEVELS2[this.level-1]; let h=`<b>Seviye ${this.level} – ${L.t}.</b> ${L.d}`;
    const info=[`g = ${fmt(this.g,this.g%1?2:0)} m/s²`, `L = ${fmt(this.L,1)} m`];
    if(this.level===1) info.push('μ = 0');
    if(this.level>1) info.push(this.hideMu?'μ = ?':`μ = ${fmt(this.mu,2)}`);
    if(this.level===5) info.push(`m₁ = ${this.n} kg (kutular)`, `m₂ = ${fmt(this.m2,1)} kg (sarkan)`);
    h+=` <span style="color:#555">(${info.join(' · ')})</span>`;
    if(this.level===2) h+=`<div class="row">θk = <b id="thc2" style="font-size:16px">${this.thcLast==null?'?':Math.round(this.thcLast)+'°'}</b> · μ = <input id="ans2" inputmode="decimal" placeholder="?" style="width:70px">
      birimi <select id="unit2" style="padding:6px;border:1px solid #d6c98f;border-radius:8px;font-size:14px;background:#fff"><option value="">seç</option><option value="N">N</option><option value="Nkg">N/kg</option><option value="ms2">m/s²</option><option value="none">birimsiz</option></select>
      <button class="btn mini" id="chk2">Kontrol et</button> <button class="btn ghost mini" id="nt2">Yeni yüzey</button></div>`;
    if(this.level===3) h+=`<div class="row">🎯 Hedef süre: <b style="font-size:17px">${fmt(this.target)} s</b> <button class="btn ghost mini" id="nt2">Yeni hedef</button></div>`;
    if(this.level===4) h+=`<div class="row">μ = <input id="ans2" inputmode="decimal" placeholder="?"> <button class="btn mini" id="chk2">Kontrol et</button></div>`;
    if(this.level===5) h+=`<div class="row">Tahminim: a = <input id="pred2" inputmode="decimal" placeholder="?"> m/s²</div>`;
    $('#task2').innerHTML=h;
    if($('#nt2')) $('#nt2').onclick=()=>{ if(this.level===2) this.setLevel(2); else { this.reset(); this.newTarget(); } };
    if($('#chk2')) $('#chk2').onclick=()=>this.check();
  },

  reset(){ this.phase='ready'; this.simT=0; this.trace=[]; this.s=0; this.v=0; this.moving=false;
    this.tRun=0; this.sinInt=0; this.nextTr=0; this.thc=null; this.thMin=99; },

  /* ----- seviye 1–2: canlı fizik ----- */
  slips(th){ return th>1 && Math.tan(th*D2R) > this.muS; },
  liveStep(dt){
    const th=this.theta, t=th*D2R, g=this.g;
    if(this.phase==='ready'){
      this.thMin=Math.min(this.thMin,th);
      if(this.held || !this.slips(th)) return;
      this.phase='sliding'; this.moving=true; this.thc=th; this.trace=[0]; this.nextTr=0.25;
      if(this.level===2 && this.thMin>3) toast('Kayma açısı ölçülemedi: önce telefonu düz koy, sonra yavaşça kaldır.',3000);
      else if(this.level===2){ this.thcLast=th; const e=$('#thc2'); if(e) e.textContent=Math.round(th)+'°';
        toast(`Kutu θ = ${Math.round(th)}° iken kaymaya başladı!`,2600); }
    }
    if(this.phase!=='sliding') return;
    if(!this.moving){ if(this.slips(th)) this.moving=true; else { this.tRun+=dt; return; } }
    const a=g*(Math.sin(t)-this.mu*Math.cos(t));
    this.v+=a*dt; if(this.v<=0){ this.v=0; this.moving=false; }
    this.s+=this.v*dt; this.tRun+=dt; this.sinInt+=Math.sin(t)*dt;
    while(this.tRun>=this.nextTr && this.trace.length<60){ this.trace.push(this.s); this.nextTr+=0.25; }
    if(this.s>=this.L){ this.s=this.L; this.arriveLive(); }
  },
  arriveLive(){
    this.phase='done'; const tt=this.tRun, sAvg=this.sinInt/tt, thEff=Math.asin(Math.min(1,sAvg))/D2R, aAvg=this.v/tt;
    if($('#vib2').checked && navigator.vibrate) navigator.vibrate(60); G.click();
    this.thRun=thEff; this.tEnd=tt; this.vEnd=this.v; this.a=aAvg;
    this.trials.push({th:thEff, mu:this.mu, n:this.n, m2:0, t:tt, v:this.v, a:aAvg, lvl:this.level, hide:false, hideMu:this.hideMu});
    if(this.level===1){
      if(!this.l1Angles.some(x=>Math.abs(x-thEff)<5)) this.l1Angles.push(thEff);
      const k=this.l1Angles.length;
      if(k<3) return toast(`Güzel! Ortalama θ = ${Math.round(thEff)}°, a = ${fmt(aAvg,2)} m/s². ${k}/3 farklı açı.`,2800);
      if(k===3) this.result(3,'Telefon masada düzken kutu durdu; düzlem eğilince kaydı. Açı büyüdükçe ivme arttı. Sürtünmesiz düzlemde <b>a = g·sinθ</b>: grafikte <b>a – sinθ</b> noktaları eğimi g olan doğru üzerinde. Kutu sayısını değiştirmek ivmeyi değiştirdi mi? (Kütle sadeleşir!)<br><small>Not: Kayarken açı değiştiyse tabloda ortalama θ yazılır.</small>');
      return;
    }
    toast('Kutu alta ulaştı. θk’dan μ’yü hesapla, birimini seç ve “Kontrol et”e bas.',3000);
  },

  /* ----- seviye 3–5: açı kayma anında sabit ----- */
  release(){
    if(this.phase!=='ready') return;
    const th=this.theta;
    if(this.level===5){ const p=parseNum(($('#pred2')||{}).value); if(!(p>0)){ toast('Önce ivme tahminini yaz.'); return; } this.pred=p; }
    const r=this.accel(th);
    if(!r.moves){ toast(r.up?'Sarkan kütle kutuyu yukarı çekiyor; açıyı artır.':`Kutu kaymadı: sürtünme tutuyor (θ = ${Math.round(th)}°). Açıyı artır.`, 2600); return; }
    this.thRun=th; this.a=r.a; this.tEnd=Math.sqrt(2*this.L/this.a); this.vEnd=this.a*this.tEnd;
    this.phase='sliding'; this.tStart=performance.now(); this.trace=[0];
    this.dtTr=G.niceStep(this.tEnd/8); this.nextTr=this.dtTr;
  },
  arrive(){
    this.phase='done'; this.simT=this.tEnd;
    if($('#vib2').checked && navigator.vibrate) navigator.vibrate(60); G.click();
    this.trials.push({th:this.thRun, mu:this.mu, n:this.n, m2:this.m2, t:this.tEnd, v:this.vEnd, a:this.a, lvl:this.level, hide:this.hide, hideMu:this.hideMu});
    this.evaluate();
  },
  evaluate(){
    const L=this.level, t=this.tEnd;
    if(L===3){ const e=Math.abs(t-this.target)/this.target;
      return this.result(starsFromErr(e),`Hedef ${fmt(this.target)} s, senin süren <b>${fmt(t,3)} s</b> (θ = ${Math.round(this.thRun)}°). Hata: %${fmt(e*100,1)}<br><small>t = √(2L / a), a = g(sinθ − μ cosθ)</small>`); }
    if(L===5){ const e=Math.abs(this.pred-this.a)/this.a;
      return this.result(starsFromErr(e),`Tahminin ${fmt(this.pred,2)} m/s², gerçek ivme <b>${fmt(this.a,2)} m/s²</b>. Hata: %${fmt(e*100,1)}<br><small>a = g(m₁ sinθ − μ m₁ cosθ − m₂) / (m₁ + m₂)</small>`); }
    toast('Ölçüm kaydedildi. Hesaplayıp yaz ve “Kontrol et”e bas.',2600);
  },
  check(){
    const v=parseNum(($('#ans2')||{}).value); if(!(v>=0)) return toast('Önce değeri yaz.');
    if(this.level===2){
      if(this.thcLast==null) return toast('Önce telefonu yavaşça kaldırıp kutunun kaymaya başladığı açıyı bul.');
      const unit=($('#unit2')||{}).value; if(!unit) return toast('μ’nün birimini de seç.');
      const thk=Math.round(this.thcLast), ref=Math.tan(thk*D2R), e=Math.abs(v-ref)/ref, uOk=unit==='none';
      let st=starsFromErr(e); if(!uOk) st=Math.min(st,1);
      return this.result(st,`Kayma açısı θk = <b>${thk}°</b>, tan ${thk}° = <b>${fmt(ref,2)}</b>. Senin değerin ${fmt(v,2)} → hata %${fmt(e*100,1)}.<br>
        Bu yüzeyin statik sürtünme katsayısı μ = <b>${fmt(this.muS,2)}</b>.<br>
        <small>Kaymanın eşiğinde m·g·sinθ = μ·m·g·cosθ → <b>μ = tanθk</b> (m ve g sadeleşir).</small><br>
        ${uOk?'✔ ':'✘ Seçtiğin birim doğru değil. '}<b>μ birimsizdir:</b> μ = f / N, iki kuvvetin oranıdır (N / N). tanθ da iki uzunluğun oranıdır (m / m).`, true);
    }
    const last=[...this.trials].reverse().find(x=>x.lvl===this.level); if(!last) return toast('Önce en az bir kaydırma yap.');
    if(this.level===4){ const e=Math.abs(v-this.mu)/this.mu;
      this.result(starsFromErr(e),`Senin değerin ${fmt(v,2)}, gerçek μ = <b>${fmt(this.mu,2)}</b>. Hata: %${fmt(e*100,1)}<br><small>a = 2L/t², sonra μ = tanθ − a / (g·cosθ)</small>`, true); }
  },
  result(stars, html, reroll){
    const L=this.level; Store.setStars('2b',L,stars); this.buildChips();
    const st=[1,2,3].map(i=>`<span class="${i<=stars?'':'off'}">★</span>`).join(''), pass=stars>0, last=L===5;
    $('#resIn2').innerHTML=`<h3>${pass?'Tebrikler!':'Biraz daha yaklaş!'}</h3><div class="stars">${st}</div><p>${html}</p>
      <div class="btns"><button class="btn ghost" id="r2a">Tekrar dene</button>
      ${pass&&!last?'<button class="btn" id="r2n">Sonraki seviye ›</button>':''}${pass&&last?'<button class="btn" id="r2m">Haritaya dön</button>':''}</div>`;
    $('#resSheet2').classList.add('show'); const close=()=>$('#resSheet2').classList.remove('show');
    $('#r2a').onclick=()=>{ close(); this.reset(); if(L===3) this.newTarget(); if(reroll||L===5) this.setLevel(L); };
    if($('#r2n')) $('#r2n').onclick=()=>{ close(); this.setLevel(L+1); };
    if($('#r2m')) $('#r2m').onclick=()=>{ close(); show('map'); };
  },

  loop(now){
    const dt=Math.min(0.05,Math.max(0,(now-(this.lastNow||now))/1000)); this.lastNow=now;
    this.wrongEdge=false;
    if(Sensors.beta!=null && !$('#man2').checked && !this.flatOpen){
      const raw=Math.max(0,Math.min(89,this.tiltFrom(this.u0)));
      this.thSm = this.thSm==null?raw:this.thSm+0.15*(raw-this.thSm);   // yumuşatma
      this.theta=this.thSm; $('#ang2').value=Math.round(this.theta);
      const u=this.upVec(); this.wrongEdge = this.theta>8 && Math.abs(u[0]-this.u0[0]) > Math.abs(u[1]-this.u0[1]);
    }
    $('#ang2').disabled=!this.manual();
    if(this.flatOpen && Sensors.beta!=null){ const tl=this.tiltFrom([0,0,1]);
      $('#flatInfo').textContent = tl<8 ? `Masaya göre eğim: ${Math.round(tl)}° ✓ düz` : `Masaya göre eğim: ${Math.round(tl)}° – telefonu düz koy`; }
    if(this.live()){ if(!this.flatOpen) this.liveStep(dt); }
    else if(this.phase==='sliding'){
      this.simT=(now-this.tStart)/1000;
      while(this.simT>=this.nextTr && this.nextTr<this.tEnd){ this.trace.push(0.5*this.a*this.nextTr**2); this.nextTr+=this.dtTr; }
      if(this.simT>=this.tEnd) this.arrive();
    }
    if($('#game2').classList.contains('active')){ this.hud(); this.draw(); }
    requestAnimationFrame(t=>this.loop(t));
  },
  sNow(){ if(this.live()) return this.s;
    return this.phase==='ready'?0 : this.phase==='done'?this.L : Math.min(this.L,0.5*this.a*this.simT**2); },
  hud(){
    const th=this.curTheta(), live=this.live();
    $('#thv2').textContent=Math.round(th)+'°';
    if(live){
      const t=th*D2R, aNow=this.moving?this.g*(Math.sin(t)-this.mu*Math.cos(t)):0;
      $('#tv2').textContent=fmt(this.tRun,3)+' s';
      $('#vv2').textContent=fmt(this.v,2)+' m/s';
      $('#av2').textContent=this.phase==='done'?'ort. '+fmt(this.a,2)+' m/s²' : this.moving?fmt(aNow,2)+' m/s²':'0 (duruyor)';
      $('#dropBtn2').textContent=this.phase==='ready'?(this.held?'BIRAK':'TUT 📌'):'Yeniden';
    } else {
      const t=this.phase==='ready'?0:this.simT;
      $('#tv2').textContent=fmt(t,3)+' s';
      $('#vv2').textContent=fmt(this.phase==='ready'?0:this.a*t,2)+' m/s';
      const r=this.accel(th);
      $('#av2').textContent=this.hide?'— gizli —' : this.phase!=='ready'?fmt(this.a,2)+' m/s²' : r.moves?fmt(r.a,2)+' m/s²':'0 (kaymaz)';
      $('#dropBtn2').textContent=this.phase==='ready'?'KAYDIR':this.phase==='sliding'?'…':'Yeniden';
    }
    const o=$('#orient2'); let bad=false, txt;
    if(!Sensors.has) txt='📱 sensör yok · kaydırıcıyla açı';
    else if($('#man2').checked) txt='✋ elle açı modu';
    else if(this.wrongEdge){ txt='↺ uzun kenarı değil, kısa kenarı kaldır'; bad=true; }
    else txt = th<1 ? '📱 yatay düzlem' : '📱 eğik düzlem';
    o.textContent=txt; o.classList.toggle('bad',bad);
  },
  geom(){ // eğik düzlem üçgeni: üst köşe solda, alt köşe sağda
    const th=this.curTheta()*D2R, W=this.W, H=this.Hpx;
    const gY=H-30, x0=58, maxW=W-x0-24, maxH=gY-120;
    const Lpx=Math.max(60,Math.min(maxW/Math.max(Math.cos(th),.01), maxH/Math.max(Math.sin(th),.01)));
    return {th, gY, top:{x:x0, y:gY-Lpx*Math.sin(th)}, bot:{x:x0+Lpx*Math.cos(th), y:gY}, Lpx};
  },
  blockPos(s){ const g=this.geom(); s = s==null?this.sNow():s; const f=s/this.L, sz=26;
    const d=sz/2 + f*(g.Lpx - sz), cx=Math.cos(g.th), cy=Math.sin(g.th);
    const nx=Math.sin(g.th), ny=-Math.cos(g.th);   // yüzey normali (dışarı)
    return {x:g.top.x+cx*d+nx*sz/2, y:g.top.y+cy*d+ny*sz/2, sz, g}; },

  draw(){
    const c=this.ctx, W=this.W, H=this.Hpx; if(!W) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    const gr=c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eaf2ff'); gr.addColorStop(1,'#fff'); c.fillStyle=gr; c.fillRect(0,0,W,H);
    const g=this.geom(), th=g.th, deg=this.curTheta(), live=this.live();
    // zemin
    c.fillStyle='#3f6fb5'; c.fillRect(8,g.gY,W-16,6);
    // düzlem
    c.fillStyle='#d9dfea'; c.strokeStyle='#3f6fb5'; c.lineWidth=4;
    c.beginPath(); c.moveTo(g.top.x,g.top.y); c.lineTo(g.bot.x,g.bot.y); c.lineTo(g.top.x,g.gY); c.closePath(); c.fill();
    c.beginPath(); c.moveTo(g.top.x,g.top.y); c.lineTo(g.bot.x,g.bot.y); c.stroke(); c.lineWidth=1;
    // sürtünmeli yüzey dokusu
    if(this.mu>0){ c.strokeStyle='rgba(60,60,60,.35)'; const n=Math.floor(g.Lpx/9);
      for(let i=1;i<n;i++){ const f=i/n, x=g.top.x+(g.bot.x-g.top.x)*f, y=g.top.y+(g.bot.y-g.top.y)*f;
        c.beginPath(); c.moveTo(x,y); c.lineTo(x-5*Math.sin(th)-3*Math.cos(th), y+5*Math.cos(th)-3*Math.sin(th)); c.stroke(); } }
    // açı yayı
    c.strokeStyle='#1d2433'; c.beginPath(); c.arc(g.bot.x,g.bot.y,34,Math.PI,Math.PI+th,false); c.stroke();
    c.fillStyle='#1d2433'; c.font='bold 14px system-ui'; c.textAlign='right'; c.textBaseline='bottom';
    c.fillText(deg<1?'yatay düzlem (θ = 0°)':'θ='+Math.round(deg)+'°', g.bot.x-38, g.bot.y-4);
    // seviye 2: kayma açısı işareti
    if(this.level===2 && this.thcLast!=null){ const k=this.thcLast*D2R;
      c.setLineDash([5,4]); c.strokeStyle='#b3261e'; c.beginPath(); c.moveTo(g.bot.x,g.bot.y); c.lineTo(g.bot.x-70*Math.cos(k),g.bot.y-70*Math.sin(k)); c.stroke(); c.setLineDash([]);
      c.fillStyle='#b3261e'; c.font='bold 12px system-ui'; c.textAlign='right'; c.textBaseline='middle';
      c.fillText('θk = '+Math.round(this.thcLast)+'°', g.bot.x-74*Math.cos(k)-4, g.bot.y-74*Math.sin(k)-8); }
    // L etiketi
    c.save(); c.translate((g.top.x+g.bot.x)/2,(g.top.y+g.bot.y)/2); c.rotate(th); c.textAlign='center'; c.textBaseline='top';
    c.font='13px system-ui'; c.fillStyle='#2c5290'; c.fillText(`L = ${fmt(this.L,1)} m`,0,10); c.restore();
    // iz
    if($('#trace2').checked) this.trace.forEach(s=>{ const b=this.blockPos(s);
      c.save(); c.translate(b.x,b.y); c.rotate(th); c.fillStyle='rgba(120,120,120,.22)'; c.fillRect(-b.sz/2,-b.sz/2,b.sz,b.sz); c.restore(); });
    // ip + makara + sarkan kütle
    const b=this.blockPos();
    if(this.m2>0){
      const px=g.top.x-6, py=g.top.y-8;
      c.fillStyle='#555'; c.beginPath(); c.arc(px,py,8,0,7); c.fill();
      c.strokeStyle='#8a6d3b'; c.lineWidth=2; c.beginPath(); c.moveTo(b.x-Math.cos(th)*b.sz/2,b.y-Math.sin(th)*b.sz/2); c.lineTo(px+4,py-6);
      const drop=Math.min(g.gY-py-30, 40+this.sNow()/this.L*g.Lpx*0.6);
      c.moveTo(px-8,py); c.lineTo(px-8,py+drop); c.stroke(); c.lineWidth=1;
      const hs=14+this.m2*6; c.fillStyle='#6d4c41'; c.fillRect(px-8-hs/2,py+drop,hs,hs);
      c.fillStyle='#fff'; c.font='10px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(fmt(this.m2,1),px-8,py+drop+hs/2);
    }
    // kutular (üst üste)
    c.save(); c.translate(b.x,b.y); c.rotate(th);
    for(let i=0;i<this.n;i++){ c.fillStyle=['#7f7f7f','#9c6b3f','#5c7fa6'][i]; c.fillRect(-b.sz/2,-b.sz/2-i*b.sz,b.sz,b.sz);
      c.strokeStyle='#333'; c.strokeRect(-b.sz/2,-b.sz/2-i*b.sz,b.sz,b.sz); }
    // tutucu (TUT)
    if(live && this.held && this.phase==='ready'){ c.fillStyle='#d23a2f'; c.fillRect(b.sz/2+2,-b.sz/2,5,b.sz); }
    c.restore();
    // kuvvet okları (tek kutu için ölçeksiz şema)
    if($('#frc2').checked && this.phase!=='done'){
      const arrow=(x,y,dx,dy,col,lbl)=>{ c.strokeStyle=col; c.fillStyle=col; c.lineWidth=2.2; c.beginPath(); c.moveTo(x,y); c.lineTo(x+dx,y+dy); c.stroke();
        const a=Math.atan2(dy,dx); c.beginPath(); c.moveTo(x+dx,y+dy); c.lineTo(x+dx-8*Math.cos(a-.4),y+dy-8*Math.sin(a-.4)); c.lineTo(x+dx-8*Math.cos(a+.4),y+dy-8*Math.sin(a+.4)); c.fill();
        c.font='bold 12px system-ui'; c.textAlign='left'; c.textBaseline='middle'; c.fillText(lbl,x+dx+4,y+dy); c.lineWidth=1; };
      const k=46; arrow(b.x,b.y,0,k,'#d23a2f','mg');
      arrow(b.x,b.y,k*0.8*Math.sin(th), -k*0.8*Math.cos(th),'#14803c','N');
      if(this.mu>0 && deg>=1) arrow(b.x-Math.cos(th)*b.sz/2,b.y-Math.sin(th)*b.sz/2,-Math.cos(th)*28,-Math.sin(th)*28,'#e3a008','f');
    }
    c.fillStyle='#6b7385'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='alphabetic';
    if(live && this.phase==='ready' && deg<1 && !this.held) c.fillText('↑ telefonun kısa kenarını yavaşça kaldır', 12, g.gY+20);
    else if(live && this.phase==='ready') c.fillText(this.held?'kutu tutuluyor · BIRAK’a bas':'kutuya dokun = tut', 12, g.gY+20);
    else if(!live && this.phase==='ready') c.fillText('kutuya dokun = kaydır', 12, g.gY+20);
  },

  renderTable(){
    $('#tbody2').innerHTML=this.trials.map((r,i)=>`<tr><td>${i+1}</td><td>${Math.round(r.th)}°</td><td>${r.hideMu?'?':fmt(r.mu,2)}</td>
      <td>${r.n}/${fmt(r.m2,1)}</td><td>${fmt(r.t,3)}</td><td>${fmt(r.v,2)}</td><td>${r.hide?'?':fmt(r.a,2)}</td></tr>`).join('')
      || '<tr><td colspan="7" style="text-align:center;color:#888">Henüz ölçüm yok</td></tr>';
  },
  drawGraph(){
    const cv=$('#gcv2'), r=cv.getBoundingClientRect(), d=this.dpr; cv.width=r.width*d; cv.height=r.height*d;
    const c=cv.getContext('2d'); c.setTransform(d,0,0,d,0,0); const W=r.width,H=r.height; c.clearRect(0,0,W,H);
    const m=this.gmode, g=this.g, data=this.trials.filter(x=>!x.hide && x.m2===0);
    const X=p=>m==='as'?Math.sin(p.th*D2R):p.th, Y=p=>m==='as'?p.a:p.t;
    const xmax=m==='as'?1:90, ymax=Math.max(m==='as'?g:Math.sqrt(2*this.L/(g*Math.sin(15*D2R))), ...data.map(Y))*1.05;
    const Lm=46,R=10,T=12,B=34,pw=W-Lm-R,ph=H-T-B, sx=x=>Lm+x/xmax*pw, sy=y=>T+ph-Math.min(y,ymax)/ymax*ph;
    c.font='11px system-ui'; c.fillStyle='#556';
    const xs=m==='as'?0.2:15, ys=G.niceStep(ymax/5);
    c.textAlign='center'; c.textBaseline='top';
    for(let x=0;x<=xmax+1e-9;x+=xs){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(sx(x),T); c.lineTo(sx(x),T+ph); c.stroke(); c.fillText(m==='as'?fmt(x,1):x+'°',sx(x),T+ph+4); }
    c.textAlign='right'; c.textBaseline='middle';
    for(let y=0;y<=ymax;y+=ys){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(Lm,sy(y)); c.lineTo(Lm+pw,sy(y)); c.stroke(); c.fillText(fmt(y,ys<1?1:0),Lm-5,sy(y)); }
    c.strokeStyle='#556'; c.strokeRect(Lm,T,pw,ph);
    c.textAlign='center'; c.textBaseline='bottom'; c.fillText(m==='as'?'sinθ':'θ',Lm+pw/2,H-1);
    c.save(); c.translate(11,T+ph/2); c.rotate(-Math.PI/2); c.textBaseline='middle'; c.fillText(m==='as'?'a (m/s²)':'t (s)',0,0); c.restore();
    // sürtünmesiz kuram
    c.strokeStyle='#3f6fb5'; c.lineWidth=2; c.beginPath();
    for(let i=1;i<=100;i++){ const x=xmax*i/100, s=m==='as'?x:Math.sin(x*D2R), a=g*s, y=m==='as'?a:Math.sqrt(2*this.L/a);
      i>1?c.lineTo(sx(x),sy(y)):c.moveTo(sx(x),sy(y)); } c.stroke(); c.lineWidth=1;
    c.fillStyle='#3f6fb5'; c.textAlign='left'; c.textBaseline='top'; c.font='12px system-ui';
    c.fillText(m==='as'?`μ = 0 için a = g·sinθ (eğim g = ${fmt(g,2)})`:`μ = 0 için t = √(2L / g sinθ)`, Lm+6, T+4);
    data.forEach(p=>{ c.fillStyle=p.mu>0?'#e3a008':'#d23a2f'; c.beginPath(); c.arc(sx(X(p)),sy(Y(p)),4.5,0,7); c.fill(); });
    c.fillStyle='#6b7385'; c.textAlign='right'; c.textBaseline='bottom';
    c.fillText('● kırmızı: μ = 0   ● sarı: sürtünmeli', Lm+pw-4, T+ph-4);
  }
};

G.init();
G2.init();
</script>
</body>
</html>
