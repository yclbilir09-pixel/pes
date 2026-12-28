<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#3f6fb5">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>PES v9 – Physics Education Simulation</title>
<meta name="claude:search" content="Telefon için fizik eğitim oyunu: açılış ekranı, beş oyunluk seviye haritası, serbest düşme ve eğik düzlemde kayan cisim deneyleri. Sürüm 2: eğik düzlem oyunu telefon masada düzken yatay düzlemle başlar; telefonun kısa kenarı kaldırıldıkça düzlem eğilir, sürtünmesiz yüzeyde cisim a = g·sinθ ile kayar, sürtünmeli yüzeyde kayma açısından μ = tanθ bulunur. Öğrenci topu ekranda bir yüksekliğe sürükleyip bırakır; düşme süresi, çarpma hızı, stroboskop izi ve h–t grafikleri görünür. Ekran yüksekliği metre olarak ölçeklenir, beş zorluk seviyesi vardır. Sürüm 3: ses dalgaları oyunu eklendi; telefon sağa-sola sallanınca ivmeölçerden salınım frekansı ve genliği ölçülür, hoparlörden frekansı ve şiddeti buna göre değişen ses çalar, osiloskopta dalga görünür. Sürüm 4: ışığın dalga karakteri oyunu eklendi; telefon sallanınca salınım frekansı ekrandaki ışık panelinin rengini (kırmızıdan mora), genliği parlaklığını belirler; tayf şeridi, dalga boyu ve ışık frekansı gösterilir. Sürüm 5: çembersel hareket oyunu eklendi; öğrenci telefonu elinde tutup kolunu yatay ya da düşey düzlemde döndürür, jiroskop açısal hızı ölçer, çizgisel hız v = ω·r ve merkezcil ivme a = ω²·r gösterilir; son seviyelerde dönen noktanın gölgesiyle basit harmonik hareketin çembersel hareketin izdüşümü olduğu, hız ve ivmenin en büyük değerleri tahminle keşfedilir. Sürüm 7: serbest düşme oyununda telefon dik ve hareketsiz tutulunca ivmeölçerden yerel yerçekimi ivmesi g ölçülür ve Seviye 1–4’te bu değer kullanılır; sallayarak bırakma kaldırıldı. Sürüm 9: eğik düzlem oyununun 5. seviyesinde sarkan kütle 1 kg sabit, eğik düzlemdeki kutu 2 kg’dan başlar ve her yeni denemede 1 kg artar (6 kg’dan sonra 2 kg’a döner); kutu ortadan bırakılır, açıya göre aşağı kayar, yukarı çekilir ya da sürtünme yüzünden hiç kımıldamaz; öğrenci yönü ve ivmeyi tahmin eder.">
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
#mapTotal{display:none;margin:4px 12px 2px;padding:9px 12px;border-radius:12px;background:#fff8e1;border:1.5px solid var(--gold);text-align:center;font-size:15px;cursor:pointer}
#mapTotal.show{display:block}
#mapTotal b{font-size:19px}
.fin{background:#fff8e1;border:1.5px solid var(--gold);border-radius:12px;padding:10px;margin:10px 0 4px;text-align:center;font-size:15px;line-height:1.4}
.fin .big{font-size:28px;font-weight:800;color:#b07800}
.fin .btn{margin-top:8px}
.fintab td:last-child,.fintab th:last-child{white-space:nowrap}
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
.full4{position:absolute;inset:0;z-index:15;display:none;flex-direction:column;align-items:center;justify-content:flex-end;gap:10px;padding:0 0 calc(24px + env(safe-area-inset-bottom));background:#000;transition:background .08s linear}
.full4.show{display:flex}
#full4t{color:#fff;font-weight:700;font-size:15px;background:rgba(0,0,0,.45);padding:6px 12px;border-radius:20px}
.qz{margin:8px 0 12px}
.qz .qt{font-weight:700;font-size:14.5px;margin-bottom:4px;line-height:1.35}
.qz button.opt{display:block;width:100%;text-align:left;background:#f1f4fa;border:2px solid transparent;border-radius:10px;padding:9px 11px;margin:5px 0;font-size:14px;color:var(--ink)}
.qz button.opt.on{border-color:var(--blue);background:#e6eefb;font-weight:700}
.qnum label{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid var(--line);font-size:14.5px}
.qnum input{width:96px;padding:7px 8px;border:1px solid var(--line);border-radius:8px;font-size:16px}
.safe5 ul{text-align:left;font-size:14px;line-height:1.45;margin:0;padding-left:20px;max-width:340px}
.cmp5{width:100%;border-collapse:collapse;font-size:13.5px;margin:8px 0}
.cmp5 td,.cmp5 th{padding:5px 4px;border-bottom:1px solid var(--line);text-align:right}
.cmp5 td:first-child,.cmp5 th:first-child{text-align:left}
</style>
</head>
<body>
<div id="app">

<!-- ================= 1) AÇILIŞ EKRANI ================= -->
<section id="splash" class="screen active">
  <div class="titlebar">Physics Education Simulation <span style="color:#3f6fb5">v9</span></div>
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
  <div id="mapTotal"></div>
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
      <select id="gSel"><option value="olc" selected>Telefondan ölç</option><option value="10">g = 10 m/s²</option><option value="9.81">g = 9,81 m/s²</option></select></label>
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

<!-- ================= 5) OYUN 3: SES DALGALARI ================= -->
<section id="game3" class="screen">
  <div class="top">
    <button class="back" id="g3Back" aria-label="Geri">‹</button>
    <div class="gtitle">Oyun 3 · Ses dalgaları</div>
    <div class="chips" id="chips3"></div>
  </div>
  <div id="task3" class="task"></div>
  <div id="stageWrap3" class="stagew">
    <canvas id="cv3" class="cvs"></canvas>
    <div id="orient3" class="orient">📱 sensör bekleniyor</div>
    <div class="hud">
      <div class="hbox"><div class="k">salınım frekansı f</div><div class="v" id="fv3">–</div></div>
      <div class="hbox"><div class="k">salınım genliği A</div><div class="v" id="Av3">–</div></div>
      <div class="hbox t"><div class="k">🔊 ses frekansı</div><div class="v" id="sfv3">–</div></div>
      <div class="hbox t"><div class="k">🔊 ses şiddeti</div><div class="v" id="sdv3">–</div></div>
    </div>
  </div>
  <div class="ctrl">
    <div id="man3row" style="display:none">
      <div class="r1"><span style="width:20px"><b>f</b></span><input type="range" id="fsl3" min="0" max="6" step="0.1" value="2" style="flex:1"><span id="fsl3v" style="width:62px;text-align:right">2,0 Hz</span></div>
      <div class="r1"><span style="width:20px"><b>A</b></span><input type="range" id="Asl3" min="0" max="10" step="0.1" value="3" style="flex:1"><span id="Asl3v" style="width:62px;text-align:right">3,0 cm</span></div>
    </div>
    <div class="r1">
      <label style="flex:1"><input type="checkbox" id="man3"> Elle (kaydırıcı)</label>
      <span id="scale3" style="color:#6b7385;font-size:12px"></span>
    </div>
    <div class="r2">
      <button class="btn ghost" id="graphBtn3">📊 Grafik</button>
      <button class="btn drop" id="sndBtn3">🔇 SESİ KAPAT</button>
      <button class="btn ghost" id="setBtn3">⚙</button>
    </div>
  </div>

  <div class="sheet" id="graphSheet3"><div class="in">
    <h3>Ölçümlerim</h3>
    <div class="seg" id="gmode3"><button data-m="ff" class="on">ses frekansı – f</button><button data-m="dA">şiddet – A</button></div>
    <canvas id="gcv3" class="gcv"></canvas>
    <table><thead><tr><th>#</th><th>f (Hz)</th><th>A (cm)</th><th>ses (Hz)</th><th>şiddet (dB)</th><th>Sv.</th></tr></thead><tbody id="tbody3"></tbody></table>
    <div class="res"><div class="btns"><button class="btn ghost" id="clrBtn3">Kayıtları sil</button><button class="btn" data-close>Kapat</button></div></div>
  </div></div>
  <div class="sheet" id="resSheet3"><div class="in res" id="resIn3"></div></div>
  <div class="sheet" id="setSheet3"><div class="in set">
    <h3>Ayarlar</h3>
    <label>Frekans ölçeği
      <select id="k3"><option value="50">1 Hz → 50 Hz (görseldeki)</option><option value="100">1 Hz → 100 Hz</option><option value="200">1 Hz → 200 Hz</option></select></label>
    <label>Sese üst armonik ekle (telefon hoparlörü) <input type="checkbox" id="harm3" checked></label>
    <label>Hedefte kalma süresi
      <select id="hold3"><option value="2">2 s</option><option value="1.5">1,5 s</option><option value="3">3 s</option></select></label>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Nasıl ölçülüyor?</b> Telefonun ivmeölçeri sallama sırasında ivmeyi okur. İvme sinyalinin sıfırdan iki geçişi arasındaki süre yarım periyottur: f = 1 / (2·Δt). Basit harmonik harekette en büyük ivme a = (2πf)²·A olduğundan genlik A = a / (2πf)² ile bulunur.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Oyun ölçeği:</b> Gerçek ses kaynakları (gitar teli, hoparlör zarı) saniyede yüzlerce kez titreşir ve ses frekansı kaynağın kendi titreşim frekansına eşittir. Elin bu kadar hızlı titreşemez; bu yüzden oyun salınım frekansını seçilen sayıyla çarparak sese dönüştürür. Şiddet için 1 cm = 10 dB seçilmiştir. Gerçekte ses şiddeti genliğin karesiyle orantılıdır ve desibel ölçeği logaritmiktir (genlik 2 katına çıkınca yaklaşık 6 dB artar).</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Armonik:</b> Küçük telefon hoparlörleri 100–200 Hz’i zayıf çalar. Bu kutu açıkken sese üst armonikler eklenir; kulağın duyduğu perde yine aynı f’dir.</p>
    <div class="res"><div class="btns"><button class="btn" data-close>Tamam</button></div></div>
  </div></div>
</section>

<!-- ================= 6) OYUN 4: IŞIĞIN DALGA KARAKTERİ ================= -->
<section id="game4" class="screen">
  <div class="top">
    <button class="back" id="g4Back" aria-label="Geri">‹</button>
    <div class="gtitle">Oyun 4 · Işığın dalga karakteri</div>
    <div class="chips" id="chips4"></div>
  </div>
  <div id="task4" class="task"></div>
  <div id="stageWrap4" class="stagew">
    <canvas id="cv4" class="cvs"></canvas>
    <div id="orient4" class="orient">📱 sensör bekleniyor</div>
    <div class="hud">
      <div class="hbox"><div class="k">salınım frekansı f</div><div class="v" id="fv4">–</div></div>
      <div class="hbox"><div class="k">salınım genliği A</div><div class="v" id="Av4">–</div></div>
      <div class="hbox t"><div class="k">💡 ışığın rengi</div><div class="v" id="rv4">–</div></div>
      <div class="hbox t"><div class="k">💡 parlaklık</div><div class="v" id="pv4">–</div></div>
    </div>
  </div>
  <div class="ctrl">
    <div id="man4row" style="display:none">
      <div class="r1"><span style="width:20px"><b>f</b></span><input type="range" id="fsl4" min="0" max="8" step="0.05" value="2" style="flex:1"><span id="fsl4v" style="width:62px;text-align:right">2,0 Hz</span></div>
      <div class="r1"><span style="width:20px"><b>A</b></span><input type="range" id="Asl4" min="0" max="8" step="0.1" value="3" style="flex:1"><span id="Asl4v" style="width:62px;text-align:right">3,0 cm</span></div>
    </div>
    <div class="r1">
      <label style="flex:1"><input type="checkbox" id="man4"> Elle (kaydırıcı)</label>
      <span id="scale4" style="color:#6b7385;font-size:12px"></span>
    </div>
    <div class="r2">
      <button class="btn ghost" id="graphBtn4">📊 Grafik</button>
      <button class="btn drop" id="fullBtn4">💡 TAM EKRAN IŞIK</button>
      <button class="btn ghost" id="setBtn4">⚙</button>
    </div>
  </div>
  <div id="full4" class="full4"><div id="full4t"></div><button class="btn ghost mini" id="full4x">Kapat ✕</button></div>

  <div class="sheet" id="graphSheet4"><div class="in">
    <h3>Ölçümlerim</h3>
    <div class="seg" id="gmode4"><button data-m="nf" class="on">ışık frekansı – f</button><button data-m="pA">parlaklık – A</button><button data-m="pA2">parlaklık – A²</button></div>
    <canvas id="gcv4" class="gcv"></canvas>
    <table><thead><tr><th>#</th><th>f (Hz)</th><th>A (cm)</th><th>renk</th><th>λ (nm)</th><th>parlaklık</th><th>Sv.</th></tr></thead><tbody id="tbody4"></tbody></table>
    <div class="res"><div class="btns"><button class="btn ghost" id="clrBtn4">Kayıtları sil</button><button class="btn" data-close>Kapat</button></div></div>
  </div></div>
  <div class="sheet" id="resSheet4"><div class="in res" id="resIn4"></div></div>
  <div class="sheet" id="setSheet4"><div class="in set">
    <h3>Ayarlar</h3>
    <label>Renk ölçeği
      <select id="s4"><option value="1">Görseldeki: 2 Hz kırmızı, 4 Hz turuncu</option><option value="0.7">Kolay: mor ışık 4,5 Hz’de</option></select></label>
    <label>Hedefte kalma süresi
      <select id="hold4"><option value="2">2 s</option><option value="1.5">1,5 s</option><option value="3">3 s</option></select></label>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Nasıl ölçülüyor?</b> Oyun 3’teki gibi: ivmeölçer sallama sırasında ivmeyi okur. İvmenin sıfırdan geçişleri arasındaki süreden frekans f, basit harmonik hareketin a = (2πf)²·A bağıntısından genlik A bulunur.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Renk – oyun ölçeği:</b> Görünür ışığın frekansı yaklaşık 4×10¹⁴ Hz (kırmızı) ile 7,5×10¹⁴ Hz (mor) arasındadır; yani ışık saniyede yüz trilyonlarca kez titreşir. Elin bu kadar hızlı salınamaz. Oyun, salınım frekansını görünür tayfa eşler: yavaş salınım kırmızı, hızlandıkça turuncu, sarı, yeşil, mavi ve mor. Ekranda yazan dalga boyu ve ışık frekansı, o rengin gerçek değerleridir. Tayfın dışında kalan yavaş salınım <b>kızılötesi</b>, çok hızlı salınım <b>morötesi</b> bölgeye düşer; bu ışıkları gözümüz göremez, panel kararır.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Parlaklık:</b> Işığın şiddeti dalganın genliğinin karesiyle orantılıdır (I ∝ A²). Oyunda parlaklık = (A / 6 cm)² × %100 alınmıştır; 6 cm ve üstü en parlak durumdur. Renk yalnızca frekansa bağlıdır, parlaklık rengi değiştirmez.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>İpucu:</b> Ekranın parlaklığını telefon ayarlarından en yükseğe al, otomatik parlaklığı kapat. Tam ekran ışık düğmesi, bölgeyi bütün ekrana yayar.</p>
    <div class="res"><div class="btns"><button class="btn" data-close>Tamam</button></div></div>
  </div></div>
</section>

<!-- ================= 7) OYUN 5: ÇEMBERSEL VE HARMONİK HAREKET ================= -->
<section id="game5" class="screen">
  <div class="top">
    <button class="back" id="g5Back" aria-label="Geri">‹</button>
    <div class="gtitle">Oyun 5 · Çembersel ve harmonik hareket</div>
    <div class="chips" id="chips5"></div>
  </div>
  <div id="task5" class="task"></div>
  <div id="stageWrap5" class="stagew">
    <canvas id="cv5" class="cvs"></canvas>
    <div id="orient5" class="orient">📱 sensör bekleniyor</div>
    <div class="hud">
      <div class="hbox"><div class="k">açısal hız ω</div><div class="v" id="wv5">–</div></div>
      <div class="hbox"><div class="k">periyot T</div><div class="v" id="Tv5">–</div></div>
      <div class="hbox t" id="vb5"><div class="k">çizgisel hız v</div><div class="v" id="vv5">–</div></div>
      <div class="hbox t" id="ab5"><div class="k">merkezcil ivme a</div><div class="v" id="av5">–</div></div>
    </div>
    <div id="safe5" class="flat safe5">
      <div style="font-size:46px">🔄📱</div>
      <div><b>Önce güvenlik</b></div>
      <ul>
        <li>Telefonu avucunda <b>sıkıca</b> tut; kılıfında bilek kayışı varsa tak.</li>
        <li>Çevrende kol boyundan yakın kimse ve eşya olmasın.</li>
        <li>Kolunu dirsekten bükme, <b>düz</b> tut. Omzun dönme merkezi, kolun yarıçap r olur.</li>
        <li>Saniyede <b>en fazla 1–1,5 tur</b> döndür. Daha hızlısı telefonu elinden kaydırabilir.</li>
        <li>Tam tur atmak zorunda değilsin: ölçüm anlıktır, kolunun bir yay çizmesi de yeter (Seviye 4–5’te tam tur gerekir).</li>
      </ul>
      <button class="btn" id="safeOk5">Anladım, başla</button>
      <button class="btn ghost" id="safeMan5">Sensörsüz devam et (kaydırıcı)</button>
    </div>
  </div>
  <div class="ctrl">
    <div id="man5row" style="display:none">
      <div class="r1"><span style="width:20px"><b>ω</b></span><input type="range" id="wsl5" min="0" max="10" step="0.1" value="4" style="flex:1"><span id="wsl5v" style="width:80px;text-align:right">4,0 rad/s</span></div>
    </div>
    <div class="r1 wrap">
      <label>Kol r <input type="number" id="r5" min="0.2" max="1.2" step="0.01" value="0.65"> m</label>
      <label>Düzlem <select id="pl5"><option value="h">yatay</option><option value="v">düşey</option></select></label>
      <label><input type="checkbox" id="man5"> Elle</label>
    </div>
    <div class="r2">
      <button class="btn ghost" id="graphBtn5">📊 Grafik</button>
      <button class="btn drop" id="actBtn5">↺ SIFIRLA</button>
      <button class="btn ghost" id="setBtn5">⚙</button>
    </div>
  </div>

  <div class="sheet" id="graphSheet5"><div class="in">
    <h3>Ölçümlerim</h3>
    <div class="seg" id="gmode5"><button data-m="vw" class="on">v – ω</button><button data-m="aw2">a – ω²</button><button data-m="am">ölçülen – hesaplanan a</button></div>
    <canvas id="gcv5" class="gcv"></canvas>
    <table><thead><tr><th>#</th><th>ω (rad/s)</th><th>T (s)</th><th>v (m/s)</th><th>a=ω²r</th><th>a ölçülen</th><th>Sv.</th></tr></thead><tbody id="tbody5"></tbody></table>
    <div class="res"><div class="btns"><button class="btn ghost" id="clrBtn5">Kayıtları sil</button><button class="btn" data-close>Kapat</button></div></div>
  </div></div>
  <div class="sheet" id="resSheet5"><div class="in res" id="resIn5"></div></div>
  <div class="sheet" id="quizSheet5"><div class="in" id="quizIn5"></div></div>
  <div class="sheet" id="setSheet5"><div class="in set">
    <h3>Ayarlar</h3>
    <label>Hedefte kalma süresi
      <select id="hold5"><option value="2">2 s</option><option value="1.5">1,5 s</option><option value="3">3 s</option></select></label>
    <label>Hız uyarısı sınırı
      <select id="lim5"><option value="1.5">1,5 tur/s</option><option value="1">1 tur/s</option><option value="2">2 tur/s</option></select></label>
    <label>Hız ve ivme oklarını göster <input type="checkbox" id="arr5" checked></label>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Nasıl ölçülüyor?</b> Telefon elinde sabit durduğu için kolunla aynı açısal hızla döner. Jiroskop bu açısal hızı ω doğrudan ölçer (rad/s). Periyot T = 2π / ω, çizgisel hız v = ω·r, merkezcil ivme a = ω²·r = v² / r ile hesaplanır. Yarıçap r, omzundan telefonun ortasına kadar olan uzaklıktır; mezurayla ölçüp yukarıya yaz.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>İvmeölçer:</b> Ekranda “ivmeölçer” diye yazan değer, telefonun ivmeölçerinin yerçekimi çıkarılmış ölçümüdür. Düzgün dönerken a = ω²·r’ye yakın çıkmalıdır. Farkın nedenleri: r’nin tam ölçülememesi, ivmeölçerin telefonun tam ortasında olmaması, kolun tam düz kalmaması ve hızlanıp yavaşlarken eklenen teğetsel ivme.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Düşey düzlem:</b> Kolunu düşeyde çevirirken yerçekimi de işin içine girer: tepede yavaşlarsın, altta hızlanırsın, kolun altta daha çok çekilir. Bu yüzden ω tur boyunca biraz değişir ve ölçümler yatay düzleme göre daha dağınık çıkar.</p>
    <p style="font-size:13px;color:#6b7385;line-height:1.4"><b>Harmonik hareket:</b> Düzgün çembersel hareket yapan noktanın bir çap üzerindeki izdüşümü (gölgesi) basit harmonik hareket yapar: x = r·cos(ωt), v = −ω·r·sin(ωt), a = −ω²·r·cos(ωt). Gölgenin periyodu dönmenin periyoduna, genliği yarıçapa eşittir.</p>
    <div class="res"><div class="btns"><button class="btn" data-close>Tamam</button></div></div>
  </div></div>
</section>

<div class="sheet" id="finSheet"><div class="in res" id="finIn"></div></div>
<div class="toast" id="toast"></div>
</div>

<script>
"use strict";
/* =====================================================================
   PES – Physics Education Simulation
   Aşama 1: Açılış + seviye haritası   Aşama 2: Serbest düşme (5 seviye)
   Sürüm 3: Oyun 3 – ses dalgaları (salınım frekansı → ses frekansı, genlik → şiddet)
   Sürüm 4: Oyun 4 – ışığın dalga karakteri (salınım frekansı → renk, genlik → parlaklık)
   Sürüm 5: Oyun 5 – çembersel hareket (jiroskop ω → v = ω·r, a = ω²·r) ve izdüşümü basit harmonik hareket
   Sürüm 7: Oyun 1 – g telefonun ivmeölçerinden ölçülür (dik + hareketsiz, ~1,5 s ortalama); sallayarak bırakma kaldırıldı
   ===================================================================== */

/* ---------- yardımcılar ---------- */
const $ = s => document.querySelector(s);
const fmt = (x, d=2) => (Math.round(x*10**d)/10**d).toFixed(d).replace('.', ',');
const parseNum = s => parseFloat(String(s).replace(',', '.'));
function toast(msg, ms=2200){ const t=$('#toast'); t.textContent=msg; t.classList.add('show');
  clearTimeout(toast._h); toast._h=setTimeout(()=>t.classList.remove('show'), ms); }
function show(id){ document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('active', s.id===id));
  if(id==='game1') G.onShow(); if(id==='game2') G2.onShow(); if(id==='game3') G3.onShow(); else G3.mute(); if(id==='game4') G4.onShow(); else if(G4.full){ G4.full=false; $('#full4').classList.remove('show'); } if(id==='game5') G5.onShow(); if(id==='map') drawMap(); }

/* ---------- ilerleme kaydı (tarayıcıda) ---------- */
const LEVEL_COLORS = ['#14b04b','#5b8fd9','#e8262a','#8e44ad','#e3a008'];
const GAMES = [
  {id:1, name:'Serbest düşme', ready:true},
  {id:2, sid:'2b', name:'Eğik düzlemde hareket', ready:true},
  {id:3, name:'Ses dalgalarını keşfediyorum', ready:true},
  {id:4, name:'Işığın dalga karakteri', ready:true},
  {id:5, name:'Çembersel hareket', ready:true},
];
const Store = {
  key:'pes_progress_v1',
  data:{},
  load(){ try{ this.data = JSON.parse(localStorage.getItem(this.key)) || {}; }catch(e){ this.data = {}; } },
  save(){ try{ localStorage.setItem(this.key, JSON.stringify(this.data)); }catch(e){} },
  stars(game, lvl){ return (this.data[game]||{})[lvl] || 0; },
  setStars(game, lvl, s){ this.data[game] = this.data[game]||{}; if(s > (this.data[game][lvl]||0)){ this.data[game][lvl]=s; this.save(); } },
  unlocked(game, lvl){ return lvl===1 || this.stars(game, lvl-1) > 0; },
  /* v8: toplam yıldız. Her aşamanın EN İYİ sonucu sayılır (setStars yalnızca daha yüksek yıldızı kaydeder). */
  gameStars(game){ let t=0; for(let l=1;l<=5;l++) t += Math.min(3, Math.max(0, this.stars(game,l)|0)); return t; },
  gameDone(game){ for(let l=1;l<=5;l++) if(!(this.stars(game,l)>0)) return false; return true; },
  total(){ return GAMES.reduce((t,g)=>t+this.gameStars(g.sid||g.id), 0); },
  maxTotal(){ return GAMES.length*5*3; },   // 5 oyun × 5 aşama × 3 yıldız = 75
  doneCount(){ let n=0; GAMES.forEach(g=>{ for(let l=1;l<=5;l++) if(this.stars(g.sid||g.id,l)>0) n++; }); return n; },
  allDone(){ return GAMES.every(g=>this.gameDone(g.sid||g.id)); }
};
Store.load();

/* v8: tüm aşamalar bitince toplam yıldız / 75 */
const Finale = {
  justDone:false,
  // sonuç paneline (tüm aşamalar bittiyse) toplam yıldız kutusunu ekler
  note(sel){
    if(!Store.allDone()) return;
    const box=document.createElement('div'); box.className='fin';
    box.innerHTML = (this.justDone ? '🎉 <b>Tebrikler! Tüm aşamaları tamamladın.</b><br>' : '')
      + `Toplam yıldızın: <span class="big">${Store.total()} / ${Store.maxTotal()}</span> ★`
      + '<br><button class="btn ghost finOpen">Oyunlara göre gör</button>';
    const inEl=$(sel), b=inEl.querySelector('.btns'); inEl.insertBefore(box, b);
    box.querySelector('.finOpen').onclick=()=>this.open();
    this.justDone=false;
  },
  open(){
    const rows = GAMES.map(g=>`<tr><td>Oyun ${g.id} · ${g.name}</td><td>${Store.gameStars(g.sid||g.id)} / 15 ★</td></tr>`).join('');
    $('#finIn').innerHTML = `<h3>Toplam yıldız</h3>
      <div class="stars" style="font-size:30px">${Store.total()} / ${Store.maxTotal()} ★</div>
      <table class="fintab"><tr><th>Oyun</th><th>Yıldız</th></tr>${rows}</table>
      <p style="font-size:13.5px;color:var(--muted)">Bir aşamayı tekrar oynayabilirsin. Her aşamada en iyi sonucun sayılır; daha çok yıldız alırsan toplamın artar.</p>
      <div class="btns"><button class="btn" id="finClose">Kapat</button></div>`;
    $('#finSheet').classList.add('show');
    $('#finClose').onclick=()=>$('#finSheet').classList.remove('show');
  },
  // harita ekranındaki kart
  mapCard(){
    const c=$('#mapTotal'); if(!c) return;
    if(!Store.allDone()){ c.classList.remove('show'); c.innerHTML=''; return; }
    c.innerHTML = `🏆 Tüm aşamalar tamam · Toplam yıldız: <b>${Store.total()} / ${Store.maxTotal()}</b> ★`;
    c.classList.add('show'); c.onclick=()=>this.open();
  }
};
{ const _set = Store.setStars.bind(Store);
  Store.setStars = function(game, lvl, s){ const before=this.allDone(); _set(game, lvl, s); if(!before && this.allDone()) Finale.justDone=true; }; }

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
  Finale.mapCard();
  svg.querySelectorAll('.node').forEach(n=>n.addEventListener('click', ()=>{
    const id = +n.dataset.g;
    if(id===1) show('game1'); else if(id===2) show('game2'); else if(id===3) show('game3'); else if(id===4) show('game4'); else if(id===5) show('game5'); else toast(`Oyun ${id} bir sonraki aşamada eklenecek.`);
  }));
}

/* =====================================================================
   SENSÖRLER: yönelim (dik tutma) + ivmeölçer (Oyun 1: yerel g ölçümü)
   ===================================================================== */
const Sensors = {
  beta:null, gamma:null, has:false, motion:false, acc:[],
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
      // Yalnızca büyüklük kullanılır: |a| = √(ax²+ay²+az²). Tarayıcılar eksen yönü/işaretini
      // farklı verebilir; büyüklük bundan etkilenmez. Telefon hareketsizken |a| = yerel g.
      const m = Math.hypot(a.x, a.y, a.z); if(!isFinite(m)) return;
      this.motion = true; const t = performance.now();
      this.acc.push({t, m, up:this.upright()});
      while(this.acc.length && t - this.acc[0].t > 3000) this.acc.shift();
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
  {t:'Keşfet', d:'Topu parmağınla istediğin yüksekliğe sürükle, <b>BIRAK</b>’a bas (ya da topa dokun). Farklı <b>3 yükseklik</b> dene; süre ve hızın h ile nasıl değiştiğini grafikte incele.'},
  {t:'Süreyi tahmin et', d:'Yüksekliği seç, düşme süresini <b>bırakmadan önce</b> tahmin et.'},
  {t:'Hedef süre', d:'Top tam hedef sürede yere düşmeli. Gereken yüksekliği hesapla ve topu oraya yerleştir.'},
  {t:'Hedef çarpma hızı', d:'Top yere hedef hızla çarpmalı. Gereken yüksekliği hesapla ve topu oraya yerleştir.'},
  {t:'Gizemli gezegen', d:'Başka bir gezegendesin; g bilinmiyor ve hız göstergesi kapalı. Ölçümlerinden <b>g</b>’yi hesapla.'},
];
function starsFromErr(e){ return e<=0.03?3 : e<=0.07?2 : e<=0.15?1 : 0; }

const G = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  H:20, h:15, g:10, speed:1,
  phase:'ready', tStart:0, simT:0, tFall:0, vImpact:0, trace:[], barAng:0,
  level:1, target:null, planet:null, l1Heights:[], trials:[], gmode:'ht',
  noSensor:false, drag:null,
  gMode:'olc', gMeas:null, gMeasFail:null, gBad:null, gMeasStart:0, gMeasHint:false,

  init(){
    this.cv = $('#cv'); this.ctx = this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap'));
    this.bindUI(); this.buildChips(); this.setLevel(1);
    requestAnimationFrame(t=>this.loop(t));
  },
  onShow(){ this.resize(); this.buildChips(); this.keepAwake(); this.startGMeasure(); },

  /* ----- yerel g ölçümü (Seviye 1–4) -----
     Oyun 1 açılınca, telefon dik ve hareketsiz tutulduğunda ivmeölçerin
     |a| değeri ~1,5 s boyunca ortalanır. Hareketsiz telefonda |a| = g.
     Telefon oynarsa (std > 0,2 m/s²) ölçüm beklemeye devam eder. */
  G_MIN:9.0, G_MAX:10.6, G_FALLBACK:9.81, G_WIN:1500, G_SD:0.2,
  earthG(){
    if(this.gMode==='10') return 10;
    if(this.gMode==='9.81') return 9.81;
    if(this.gMeas!=null) return this.gMeas;
    if(this.gMeasFail) return this.G_FALLBACK;
    return null;                                   // henüz ölçülüyor
  },
  get gEarth(){ const g = this.earthG(); return g==null ? this.G_FALLBACK : g; },
  set gEarth(v){ /* v7: g, Ayarlar seçimi ve ölçümden gelir */ },
  measuring(){ return this.gMode==='olc' && this.gMeas==null && !this.gMeasFail; },
  startGMeasure(){
    if(this.gMode!=='olc') return;
    this.gMeas = null; this.gMeasFail = null; this.gBad = null; this.gMeasStart = performance.now(); this.gMeasHint = false;
    if(this.level<5){ this.g = this.gEarth; this.reset(); }
    this.renderTask();
  },
  failGMeasure(why){
    this.gMeasFail = why;
    if(this.level<5){ this.g = this.gEarth; this.reset(); if(this.level===3||this.level===4) this.newTarget(); }
    this.renderTask();
    toast(why==='aralik'
      ? `Ölçülen değer (${fmt(this.gBad,2)} m/s²) beklenen aralıkta değil. g = 9,81 m/s² kullanılıyor; “Yeniden ölç” ile tekrar dene.`
      : 'İvmeölçer okunamadı; g = 9,81 m/s² kullanılıyor.', 3600);
  },
  tickGMeasure(now){
    if(!this.measuring() || !$('#game1').classList.contains('active')) return;
    if(this.noSensor) return this.failGMeasure('sensor');
    if(!Sensors.motion){ if(now - this.gMeasStart > 3000) this.failGMeasure('sensor'); return; }
    if(this.phase!=='ready') return;
    const needUp = $('#uprightChk').checked && Sensors.has;
    const w = Sensors.acc.filter(a=>now - a.t <= this.G_WIN);
    if(w.length < 15 || now - w[0].t < this.G_WIN*0.8) return;     // yeterli örnek yok
    if(needUp && !w.every(a=>a.up)) return;                        // pencere boyunca dik değil
    const n = w.length, mean = w.reduce((s,a)=>s+a.m,0)/n;
    const sd = Math.sqrt(w.reduce((s,a)=>s+(a.m-mean)**2,0)/n);
    const spike = w.some(a=>Math.abs(a.m-mean) > 3*this.G_SD);      // tek tük sarsıntı
    if(sd > this.G_SD || spike){                                   // telefon hareket ediyor
      if(!this.gMeasHint && now - this.gMeasStart > 6000){ this.gMeasHint = true;
        toast('g ölçülüyor: telefonu bir yere dayayıp 2 saniye hareketsiz tut.', 3200); }
      return; }
    if(mean < this.G_MIN || mean > this.G_MAX){ this.gBad = mean; return this.failGMeasure('aralik'); }
    this.gMeas = Math.round(mean*100)/100;                        // ekranda görülen değer = kullanılan değer
    if(this.level<5){ this.g = this.gMeas; this.reset(); if(this.level===3||this.level===4) this.newTarget(); }
    this.renderTask();
    toast(`Ölçülen g = ${fmt(this.gMeas,2)} m/s²`, 2600);
  },
  gNote(){
    if(this.gMode==='olc'){
      if(this.gMeas!=null) return 'telefondan ölçüldü';
      if(this.gMeasFail) return 'ölçülemedi, varsayılan';
      return 'ölçülüyor…';
    }
    return 'Ayarlar’dan seçildi';
  },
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
    $('#gSel').onchange = e=>{ this.gMode = e.target.value; if(this.gMode==='olc' && this.gMeas==null) this.startGMeasure();
      if(this.level<5) this.g = this.gEarth; this.reset(); if(this.level>=3 && this.level<5) this.newTarget(); else this.renderTask(); };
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
    const gTxt = this.level<5 ? (this.measuring()
      ? ` <span style="color:#b45309">(g ölçülüyor: telefonu dik ve hareketsiz tut…)</span>`
      : ` <span style="color:#555">(g = ${fmt(this.g, this.g%1?2:0)} m/s², ${this.gNote()})</span>`
        + (this.gMode==='olc' ? ` <button class="btn ghost mini" id="gRe">Yeniden ölç</button>` : '')) : '';
    h += gTxt;
    if(this.level===2) h += `<div class="row">Tahminim: t = <input id="pred" inputmode="decimal" placeholder="?"> s</div>`;
    if(this.level===3) h += `<div class="row">🎯 Hedef süre: <b style="font-size:17px">${fmt(this.target)} s</b> <button class="btn ghost mini" id="nt">Yeni hedef</button></div>`;
    if(this.level===4) h += `<div class="row">🎯 Hedef çarpma hızı: <b style="font-size:17px">${fmt(this.target,1)} m/s</b> <button class="btn ghost mini" id="nt">Yeni hedef</button></div>`;
    if(this.level===5) h += `<div class="row">g = <input id="gAns" inputmode="decimal" placeholder="?"> m/s² <button class="btn mini" id="gChk">Kontrol et</button></div>`;
    $('#task').innerHTML = h;
    const nt = $('#nt'); if(nt) nt.onclick = ()=>{ this.reset(); this.newTarget(); };
    const gc = $('#gChk'); if(gc) gc.onclick = ()=>this.checkG();
    const gr = $('#gRe'); if(gr) gr.onclick = ()=>this.startGMeasure();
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
    if(this.level<5 && this.measuring()) return toast('g ölçülüyor: telefonu dik ve 1–2 saniye hareketsiz tut.');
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
    $('#resSheet').classList.add('show'); Finale.note('#resIn');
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
    this.tickGMeasure(now); this.updHud(); this.updOrient(); this.draw();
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
    o.textContent = (up ? `📱 dik ✓ (${Math.round(Sensors.beta)}°)` : `📱 eğik (${Math.round(Sensors.beta)}°)`)
      + (this.level<5 && this.measuring() ? ' · g ölçülüyor…' : '');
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
   Sürüm 9 – Seviye 5 (ipli sistem): m₂ (sarkan) = 1 kg sabit, m₁ (eğik düzlemde) = 2,3,4,5,6 kg
       (her yeni denemede +1 kg, 6'dan sonra 2'ye döner). μs = μk = μ (öğrenci tek μ bilir).
       Kutu düzlemin ORTASINDAN bırakılır, L/2 yol alır (yön ekrandan önceden anlaşılmasın diye).
       F = m₂g − m₁g sinθ  (artı: sarkan kütle kutuyu yukarı çeker),  fmax = μ m₁ g cosθ
       |F| ≤ fmax  → hareket yok
       F > fmax    → kutu YUKARI, sarkan kütle aşağı:  a = g(m₂ − m₁ sinθ − μ m₁ cosθ)/(m₁+m₂)
       F < −fmax   → kutu AŞAĞI, sarkan kütle yukarı:  a = g(m₁ sinθ − m₂ − μ m₁ cosθ)/(m₁+m₂)
   ===================================================================== */
const LEVELS2 = [
  {t:'Sürtünmesiz eğik düzlem', d:'Telefon masada düzken düzlem <b>yataydır</b>, kutu durur. Telefonun <b>kısa kenarlarından birini</b> yavaşça kaldır: düzlem eğik düzleme döner ve sürtünmesiz yüzeyde kutu en küçük eğimde bile kayar, <b>a = g·sinθ</b>. <b>3 farklı açıda</b> kaydır, sonra grafikte a – sinθ’ya bak. İstersen <b>TUT</b> ile kutuyu tutup açıyı ayarla, sonra <b>BIRAK</b>.'},
  {t:'Sürtünme ve kayma açısı', d:'Bu yüzey sürtünmeli. Telefonu düz konumdan <b>çok yavaş</b> kaldır: kutu bir açıya kadar durur, sonra kaymaya başlar. Bu kayma açısını (θk) oku, <b>μ = tan θk</b> ile sürtünme katsayısını hesapla ve birimini seç.'},
  {t:'Hedef süre', d:'Kutu tam hedef sürede alta ulaşmalı. Telefonun eğimini ayarla, sonra kaydır.'},
  {t:'Gizemli sürtünme', d:'Yüzeyin sürtünme katsayısı gizli. Ölçümlerinden <b>μ</b>’yü hesapla.'},
  {t:'İpli sistem', d:'Eğik düzlemdeki kutu (<b>m₁</b>), tepedeki makaradan sarkan <b>1 kg</b>’lık kütleye (<b>m₂</b>) iple bağlı. Kutu düzlemin <b>ortasından</b> bırakılır. Telefonla açıyı ayarla; kutunun <b>aşağı mı kayacağını</b>, sarkan kütle tarafından <b>yukarı mı çekileceğini</b> yoksa sürtünme yüzünden <b>hiç kımıldamayacağını</b> ve ivmeyi tahmin et, sonra KAYDIR. Her yeni denemede kutunun kütlesi <b>1 kg artar</b> (2 → 6 kg).'},
];
const D2R = Math.PI/180;
const G2 = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  L:4, mu:0, muS:0, n:1, m2:0, gE:10, g:10,
  theta:0, thSm:null, u0:[0,0,1], wrongEdge:false, flatOpen:false,
  phase:'ready', tStart:0, simT:0, tEnd:0, a:0, vEnd:0, trace:[], thRun:30,
  s:0, v:0, moving:false, held:false, tRun:0, sinInt:0, nextTr:0, thc:null, thcLast:null, lastNow:0,
  level:1, target:null, trials:[], l1Angles:[], gmode:'as', hide:false, hideMu:false,
  M5:[2,3,4,5,6], m5i:0, dir:'down', pred:0, predDir:'',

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
    if(this.level===5 && this.phase==='done'){ this.nextMass(); return; }
    this.phase==='ready'?this.release():this.reset();
  },
  syncStack(){ const s=$('#stack2'); [...s.options].forEach(o=>{ if(+o.value>3) o.remove(); });
    if(this.n>3){ const o=document.createElement('option'); o.textContent=this.n; s.appendChild(o); } s.value=this.n; },
  /* v9: seviye 5'te her yeni denemede kutunun kütlesi 1 kg artar (2→6, sonra yine 2) */
  nextMass(){ this.m5i=(this.m5i+1)%this.M5.length; this.n=this.M5[this.m5i]; this.syncStack();
    this.reset(); this.renderTask();
    toast(this.m5i===0?'Yeni tur: kutu yeniden 2 kg.':`Yeni deneme: kutu artık ${this.n} kg.`,2200); },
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
  setLevel(l, keepMass){
    this.level=l; this.l1Angles=[]; this.g=this.gE; this.thcLast=null; this.held=false;
    const R=(a,b,s)=>Math.round((a+Math.random()*(b-a))/s)*s;
    this.hideMu=false; this.hide=false;
    if(l===1){ this.mu=0; this.muS=0; this.m2=0; this.n=+$('#stack2').value||1; }
    if(l===2){ this.muS=+R(0.15,0.6,0.01).toFixed(2); this.mu=+(0.8*this.muS).toFixed(2); this.n=1; this.m2=0; this.hideMu=true; }
    if(l===3){ this.mu=0.2; this.n=1; this.m2=0; }
    if(l===4){ this.mu=+R(0.1,0.5,0.01).toFixed(2); this.n=1; this.m2=0; this.hide=true; this.hideMu=true; }
    if(l===5){ this.mu=0.1; if(!keepMass) this.m5i=0; this.n=this.M5[this.m5i]; this.m2=1; this.hide=true; }
    if(l>=3) this.muS = this.mu ? this.mu+0.05 : 0;
    if(l===5) this.muS=this.mu;   // v9: seviye 5'te tek μ (öğrencinin bildiği değer)
    $('#mu2').value=this.hideMu?'':this.mu; $('#hang2').value=this.m2;
    $('#stack2').disabled = l!==1; if(l!==1) this.syncStack();
    this.reset(); this.target=null; if(l===3) this.newTarget(); this.renderTask(); this.buildChips();
  },
  accel5(thDeg){ // v9: iki yönlü ipli sistem
    const t=thDeg*D2R, m1=this.n, m2=this.m2, g=this.g;
    const F=m2*g-m1*g*Math.sin(t), fmax=this.mu*m1*g*Math.cos(t);
    if(Math.abs(F)<=fmax) return {moves:false, dir:'rest', a:0, F, fmax};
    return {moves:true, dir:F>0?'up':'down', a:(Math.abs(F)-fmax)/(m1+m2), F, fmax}; },
  accel(thDeg){ if(this.level===5) return this.accel5(thDeg);
    const t=thDeg*D2R, m1=this.n, g=this.g;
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
    if(this.level===5) info.push(`m₁ = ${this.n} kg (eğik düzlemde, ${this.m5i+1}/${this.M5.length}. deneme)`, `m₂ = ${fmt(this.m2,0)} kg (sarkan)`, `kutunun yolu L/2 = ${fmt(this.L/2,1)} m`);
    h+=` <span style="color:#555">(${info.join(' · ')})</span>`;
    if(this.level===2) h+=`<div class="row">θk = <b id="thc2" style="font-size:16px">${this.thcLast==null?'?':Math.round(this.thcLast)+'°'}</b> · μ = <input id="ans2" inputmode="decimal" placeholder="?" style="width:70px">
      birimi <select id="unit2" style="padding:6px;border:1px solid #d6c98f;border-radius:8px;font-size:14px;background:#fff"><option value="">seç</option><option value="N">N</option><option value="Nkg">N/kg</option><option value="ms2">m/s²</option><option value="none">birimsiz</option></select>
      <button class="btn mini" id="chk2">Kontrol et</button> <button class="btn ghost mini" id="nt2">Yeni yüzey</button></div>`;
    if(this.level===3) h+=`<div class="row">🎯 Hedef süre: <b style="font-size:17px">${fmt(this.target)} s</b> <button class="btn ghost mini" id="nt2">Yeni hedef</button></div>`;
    if(this.level===4) h+=`<div class="row">μ = <input id="ans2" inputmode="decimal" placeholder="?"> <button class="btn mini" id="chk2">Kontrol et</button></div>`;
    if(this.level===5) h+=`<div class="row">Tahminim: <select id="dir2" style="padding:6px;border:1px solid #d6c98f;border-radius:8px;font-size:14px;background:#fff">
        <option value="">yön seç</option><option value="down">kutu aşağı kayar (m₂ yükselir)</option><option value="up">kutu yukarı çekilir (m₂ iner)</option><option value="rest">hareket etmez</option></select>
        a = <input id="pred2" inputmode="decimal" placeholder="?" style="width:70px"> m/s²</div>`;
    $('#task2').innerHTML=h;
    if($('#nt2')) $('#nt2').onclick=()=>{ if(this.level===2) this.setLevel(2); else { this.reset(); this.newTarget(); } };
    if($('#chk2')) $('#chk2').onclick=()=>this.check();
    if($('#dir2')) $('#dir2').onchange=e=>{ const r=e.target.value==='rest', p=$('#pred2'); p.disabled=r; if(r) p.value='0'; else if(p.value==='0') p.value=''; };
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
    if(this.level===5){ const d=($('#dir2')||{}).value; if(!d){ toast('Önce hareket yönünü tahmin et.'); return; }
      const p=d==='rest'?0:parseNum(($('#pred2')||{}).value); if(d!=='rest' && !(p>0)){ toast('Önce ivme tahminini yaz.'); return; }
      this.predDir=d; this.pred=p;
      const thR=Math.round(th), r5=this.accel5(thR); this.thRun=thR; this.dir=r5.dir; this.a=r5.a; this.r5=r5;   // ekranda görünen tam sayı açı kullanılır
      if(!r5.moves){ this.tEnd=0; this.vEnd=0; this.arrive(); return; }
      this.tEnd=Math.sqrt(this.L/this.a); this.vEnd=this.a*this.tEnd;       // yol L/2 → t = √(2·(L/2)/a)
      this.phase='sliding'; this.tStart=performance.now(); this.trace=[this.L/2];
      this.dtTr=G.niceStep(this.tEnd/8); this.nextTr=this.dtTr; return; }
    const r=this.accel(th);
    if(!r.moves){ toast(r.up?'Sarkan kütle kutuyu yukarı çekiyor; açıyı artır.':`Kutu kaymadı: sürtünme tutuyor (θ = ${Math.round(th)}°). Açıyı artır.`, 2600); return; }
    this.thRun=th; this.a=r.a; this.tEnd=Math.sqrt(2*this.L/this.a); this.vEnd=this.a*this.tEnd;
    this.phase='sliding'; this.tStart=performance.now(); this.trace=[0];
    this.dtTr=G.niceStep(this.tEnd/8); this.nextTr=this.dtTr;
  },
  arrive(){
    this.phase='done'; this.simT=this.tEnd;
    if($('#vib2').checked && navigator.vibrate) navigator.vibrate(60); G.click();
    this.trials.push({th:this.thRun, mu:this.mu, n:this.n, m2:this.m2, t:this.tEnd, v:this.vEnd, a:this.a, lvl:this.level, hide:this.hide, hideMu:this.hideMu, dir:this.level===5?this.dir:null});
    this.evaluate();
  },
  evaluate(){
    const L=this.level, t=this.tEnd;
    if(L===3){ const e=Math.abs(t-this.target)/this.target;
      return this.result(starsFromErr(e),`Hedef ${fmt(this.target)} s, senin süren <b>${fmt(t,3)} s</b> (θ = ${Math.round(this.thRun)}°). Hata: %${fmt(e*100,1)}<br><small>t = √(2L / a), a = g(sinθ − μ cosθ)</small>`); }
    if(L===5) return this.evaluate5();
    toast('Ölçüm kaydedildi. Hesaplayıp yaz ve “Kontrol et”e bas.',2600);
  },
  evaluate5(){
    const r=this.r5, g=this.g, m1=this.n, m2=this.m2, th=Math.round(this.thRun), d=this.dir;
    const NAME={down:'kutu aşağı kaydı, sarkan kütle yükseldi', up:'sarkan kütle indi, kutuyu yukarı çekti', rest:'sistem hiç kımıldamadı'};
    const PN={down:'kutu aşağı kayar', up:'kutu yukarı çekilir', rest:'hareket etmez'};
    const Gs=m1*g*Math.sin(this.thRun*D2R), W2=m2*g;
    const forces=`<small>θ = ${th}° · kutunun eğim boyunca ağırlık bileşeni m₁g·sinθ = <b>${fmt(Gs,1)} N</b> · sarkan kütlenin ağırlığı m₂g = <b>${fmt(W2,1)} N</b> · en büyük sürtünme μ·m₁g·cosθ = <b>${fmt(r.fmax,1)} N</b></small>`;
    const rule=`<small>Kural: |m₂g − m₁g·sinθ| ≤ μ·m₁g·cosθ ise hareket yok. Büyük olan taraf sistemi kendi yönüne çeker; sürtünme hep harekete <b>karşı</b> koyar.</small>`;
    const formula = d==='up' ? 'a = g(m₂ − m₁ sinθ − μ m₁ cosθ) / (m₁ + m₂)' : d==='down' ? 'a = g(m₁ sinθ − m₂ − μ m₁ cosθ) / (m₁ + m₂)' : 'a = 0';
    if(this.predDir!==d)
      return this.result(0,`Tahminin: <b>${PN[this.predDir]}</b>. Gerçekte <b>${NAME[d]}</b>${d==='rest'?'':`, a = ${fmt(this.a,2)} m/s²`}.<br>${forces}<br>${rule}`);
    if(d==='rest')
      return this.result(3,`Doğru! <b>${NAME[d]}</b>: iki çekişin farkı |${fmt(W2,1)} − ${fmt(Gs,1)}| = ${fmt(Math.abs(W2-Gs),1)} N, sürtünmenin karşılayabileceği en büyük değeri (${fmt(r.fmax,1)} N) aşmıyor.<br>${forces}<br>${rule}`);
    const e=Math.abs(this.pred-this.a)/this.a;
    return this.result(starsFromErr(e),`Yön doğru: <b>${NAME[d]}</b>. Tahminin ${fmt(this.pred,2)} m/s², gerçek ivme <b>${fmt(this.a,2)} m/s²</b>. Hata: %${fmt(e*100,1)}<br>${forces}<br><small>${formula}</small>`);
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
    $('#resSheet2').classList.add('show'); Finale.note('#resIn2'); const close=()=>$('#resSheet2').classList.remove('show');
    $('#r2a').onclick=()=>{ close(); this.reset(); if(L===3) this.newTarget(); if(L===5) this.nextMass(); else if(reroll) this.setLevel(L); };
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
      while(this.simT>=this.nextTr && this.nextTr<this.tEnd){ this.trace.push(this.s5(0.5*this.a*this.nextTr**2)); this.nextTr+=this.dtTr; }
      if(this.simT>=this.tEnd) this.arrive();
    }
    if($('#game2').classList.contains('active')){ this.hud(); this.draw(); }
    requestAnimationFrame(t=>this.loop(t));
  },
  s5(d){ return this.level!==5 ? d : this.L/2 + (this.dir==='up'?-d:this.dir==='down'?d:0); },   // v9: ortadan başla
  sNow(){ if(this.live()) return this.s;
    if(this.level===5) return this.phase==='ready'?this.L/2 : this.s5(this.phase==='done'?this.L/2 : Math.min(this.L/2,0.5*this.a*this.simT**2));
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
      $('#av2').textContent=(this.hide&&(this.level!==5||this.phase!=='done'))?'— gizli —' : this.phase!=='ready'?fmt(this.a,2)+' m/s²' : r.moves?fmt(r.a,2)+' m/s²':'0 (kaymaz)';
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
    const floor=H-30, tbl=this.level===5?Math.round(Math.max(70,0.32*(floor-120))):0, gY=floor-tbl, x0=58, maxW=W-x0-24, maxH=tbl?Math.max(60,gY-100):gY-120;
    const Lpx=Math.max(60,Math.min(maxW/Math.max(Math.cos(th),.01), maxH/Math.max(Math.sin(th),.01)));
    return {th, gY, floor, tbl, top:{x:x0, y:gY-Lpx*Math.sin(th)}, bot:{x:x0+Lpx*Math.cos(th), y:gY}, Lpx};
  },
  blockPos(s){ const g=this.geom(); s = s==null?this.sNow():s; const f=s/this.L, sz=this.level===5?24+this.n*2:26;
    const d=sz/2 + f*(g.Lpx - sz), cx=Math.cos(g.th), cy=Math.sin(g.th);
    const nx=Math.sin(g.th), ny=-Math.cos(g.th);   // yüzey normali (dışarı)
    return {x:g.top.x+cx*d+nx*sz/2, y:g.top.y+cy*d+ny*sz/2, sz, g}; },

  draw(){
    const c=this.ctx, W=this.W, H=this.Hpx; if(!W) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    const gr=c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eaf2ff'); gr.addColorStop(1,'#fff'); c.fillStyle=gr; c.fillRect(0,0,W,H);
    const g=this.geom(), th=g.th, deg=this.curTheta(), live=this.live();
    // zemin
    c.fillStyle='#3f6fb5'; c.fillRect(8,g.floor,W-16,6);
    if(g.tbl){ // v9: seviye 5'te düzlem bir masanın üstünde; sarkan kütle masanın kenarından sarkar
      c.fillStyle='#a1887f'; c.fillRect(g.top.x-2,g.gY,W-16-(g.top.x-2)+8,8);
      c.fillRect(g.top.x+4,g.gY+8,8,g.tbl-8); c.fillRect(W-24,g.gY+8,8,g.tbl-8); }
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
      // v9: ip uzamaz → kutu aşağı inerse sarkan kütle yükselir, kutu yukarı çıkarsa iner (ölçek temsilî)
      const hs0=14+this.m2*6, yMin=16, yMax=Math.max(yMin+20, g.floor-py-hs0-2), mid=(yMin+yMax)/2, amp=(yMax-yMin)/2;
      const drop=this.level===5 ? mid-(this.sNow()-this.L/2)/(this.L/2)*amp : Math.min(g.gY-py-30, 40+this.sNow()/this.L*g.Lpx*0.6);
      c.moveTo(px-8,py); c.lineTo(px-8,py+drop); c.stroke(); c.lineWidth=1;
      const hs=14+this.m2*6; c.fillStyle='#6d4c41'; c.fillRect(px-8-hs/2,py+drop,hs,hs);
      c.fillStyle='#fff'; c.font='10px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(fmt(this.m2,1),px-8,py+drop+hs/2);
    }
    // kutular (üst üste)
    c.save(); c.translate(b.x,b.y); c.rotate(th);
    if(this.level===5){ c.fillStyle='#5c7fa6'; c.fillRect(-b.sz/2,-b.sz/2,b.sz,b.sz); c.strokeStyle='#333'; c.strokeRect(-b.sz/2,-b.sz/2,b.sz,b.sz);
      c.fillStyle='#fff'; c.font='bold 11px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(this.n+' kg',0,0); }
    else for(let i=0;i<this.n;i++){ c.fillStyle=['#7f7f7f','#9c6b3f','#5c7fa6'][i]; c.fillRect(-b.sz/2,-b.sz/2-i*b.sz,b.sz,b.sz);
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
      if(this.level===5){ // v9: ip gerilmesi hep makaraya doğru; sürtünme yönü yalnız hareket sırasında (önceden yönü ele vermesin)
        arrow(b.x-Math.cos(th)*b.sz/2,b.y-Math.sin(th)*b.sz/2,-Math.cos(th)*34,-Math.sin(th)*34,'#7b3fb5','T');
        if(this.mu>0 && this.phase==='sliding'){ const sg=this.dir==='up'?1:-1; arrow(b.x+sg*Math.cos(th)*b.sz/2,b.y+sg*Math.sin(th)*b.sz/2,sg*Math.cos(th)*26,sg*Math.sin(th)*26,'#e3a008','f'); } }
      else if(this.mu>0 && deg>=1) arrow(b.x-Math.cos(th)*b.sz/2,b.y-Math.sin(th)*b.sz/2,-Math.cos(th)*28,-Math.sin(th)*28,'#e3a008','f');
    }
    c.fillStyle='#6b7385'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='alphabetic';
    if(live && this.phase==='ready' && deg<1 && !this.held) c.fillText('↑ telefonun kısa kenarını yavaşça kaldır', 12, g.floor+20);
    else if(live && this.phase==='ready') c.fillText(this.held?'kutu tutuluyor · BIRAK’a bas':'kutuya dokun = tut', 12, g.floor+20);
    else if(!live && this.phase==='ready') c.fillText(this.level===5?'yönü ve ivmeyi tahmin et · kutuya dokun = bırak':'kutuya dokun = kaydır', 12, g.floor+20);
    else if(this.level===5 && this.phase==='done') c.fillText('yeni deneme için “Yeniden” (kutu 1 kg ağırlaşır)', 12, g.floor+20);
  },

  renderTable(){
    $('#tbody2').innerHTML=this.trials.map((r,i)=>`<tr><td>${i+1}</td><td>${Math.round(r.th)}°</td><td>${r.hideMu?'?':fmt(r.mu,2)}</td>
      <td>${r.n}/${fmt(r.m2,1)}</td><td>${r.dir==='rest'?'—':fmt(r.t,3)}</td><td>${fmt(r.v,2)}</td><td>${r.lvl!==5?(r.hide?'?':fmt(r.a,2)) : r.dir==='rest'?'0 (durdu)':fmt(r.a,2)+(r.dir==='up'?' ↑':' ↓')}</td></tr>`).join('')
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


/* =====================================================================
   OYUN 3 – SES DALGALARI
   Öğrenci telefonu sağa-sola sallar. İvmeölçerden salınımın
       frekansı f : ivme sinyalinin sıfırdan geçişleri; iki geçiş sonrası = 1 periyot  →  f = 1 / T
       genliği  A : basit harmonik harekette a_tepe = (2πf)²·A  →  A = a_tepe / (2πf)²
                    (a_tepe: ivmenin f frekanslı bileşeninin tepe değeri)
   bulunur ve hoparlörden ses çalınır. Oyun ölçeği (öğretmenin görselindeki gibi):
       ses frekansı  f_ses = k · f      (k = 50:  2 Hz → 100 Hz,  4 Hz → 200 Hz)
       ses şiddeti   L     = 10 dB/cm · A   (3 cm → 30 dB,  5 cm → 50 dB)
   Gerçek ses kaynağında ses frekansı kaynağın kendi titreşim frekansına eşittir;
   el saniyede birkaç kez salınabildiği için oyun bu frekansı k ile çarpar.
   ===================================================================== */
const FC3 = 15;   // Hz: alçak geçiren süzgecin kesim frekansı
class SalinimOlcer {
  constructor(){ this.reset(); }
  reset(){ this.s=[]; this.g=null; this.lastT=null; this.f=0; this.A=0; this.rms=0; this.axis=0; }
  /* t: saniye, (x,y,z): m/s². yercekimiVar=true ise yavaş değişen kısım (yerçekimi) süzülür. */
  ekle(t, x, y, z, yercekimiVar){
    if(this.lastT!=null && t<=this.lastT) return;
    const dt = this.lastT==null ? 0.016 : Math.min(0.2, t-this.lastT); this.lastT = t;
    if(yercekimiVar){
      if(!this.g) this.g=[x,y,z];
      const al = 1-Math.exp(-dt/0.5);
      this.g[0]+=al*(x-this.g[0]); this.g[1]+=al*(y-this.g[1]); this.g[2]+=al*(z-this.g[2]);
      x-=this.g[0]; y-=this.g[1]; z-=this.g[2];
    }
    this.s.push({t,x,y,z});
    while(this.s.length && t-this.s[0].t > 3) this.s.shift();
  }
  /* Son 3 saniyeden f (Hz) ve A (cm) hesaplar. Düzenli salınım yoksa false. */
  hesapla(now){
    const s=this.s; this.f=0; this.A=0; this.rms=0;
    if(s.length<20 || now-s[s.length-1].t > 0.5) return false;
    // en çok değişen eksen (telefon hangi yönde sallanıyorsa)
    const K=['x','y','z'], m=[0,0,0], v=[0,0,0];
    for(const p of s){ m[0]+=p.x; m[1]+=p.y; m[2]+=p.z; }
    for(let i=0;i<3;i++) m[i]/=s.length;
    for(const p of s){ v[0]+=(p.x-m[0])**2; v[1]+=(p.y-m[1])**2; v[2]+=(p.z-m[2])**2; }
    const ax = v.indexOf(Math.max(v[0],v[1],v[2])), key=K[ax]; this.axis=ax;
    // alçak geçiren süzgeç: elin titremesini ve gürültüyü azaltır
    const RC = 1/(2*Math.PI*FC3), sig=[], ham=[]; let yy = s[0][key]-m[ax];
    for(let i=0;i<s.length;i++){ const d = i ? s[i].t-s[i-1].t : 0, al = d/(RC+d), v=s[i][key]-m[ax]; yy += al*(v-yy); sig.push(yy); ham.push(v); }
    let r=0; for(const q of sig) r+=q*q; r=Math.sqrt(r/sig.length);
    if(r < 0.5) return false;                         // sallama yok
    // sıfırdan geçişler (gürültüye karşı eşikli)
    const h=0.35*r; let st=0, tz=null; const cr=[];
    for(let i=1;i<sig.length;i++){
      const a=sig[i-1], b=sig[i];
      if((a<0)!==(b<0)) tz = s[i-1].t + (s[i].t-s[i-1].t)*(a/(a-b));
      if(b>h && st!==1){ if(st===-1 && tz!=null) cr.push(tz); st=1; }
      else if(b<-h && st!==-1){ if(st===1 && tz!=null) cr.push(tz); st=-1; }
    }
    if(cr.length<5) return false;                    // en az 2 tam periyot
    // periyot = iki geçiş sonrası (yarım periyotlar eşit olmasa da doğru)
    const P=[]; for(let i=2;i<cr.length;i++) P.push(cr[i]-cr[i-2]);
    const son=P.slice(-5).sort((a,b)=>a-b), T=son[son.length>>1];
    const f=1/T;
    if(!(f>=0.4 && f<=10)) return false;
    if(now-cr[cr.length-1] > Math.max(0.6, 1.5*T)) return false;   // sallama durdu
    // genlik: ivmenin f frekanslı bileşeni (tam sayıda periyot üzerinden Fourier katsayısı)
    const nP=Math.max(1, Math.min(Math.floor(2.5/T), 4)), t0=now-nP*T, w=2*Math.PI*f;
    let re=0, im=0, Tw=0;
    for(let i=1;i<sig.length;i++){ if(s[i-1].t<t0) continue; const d=s[i].t-s[i-1].t, tm=(s[i].t+s[i-1].t)/2, v=(ham[i]+ham[i-1])/2;
      re+=v*Math.cos(w*tm)*d; im+=v*Math.sin(w*tm)*d; Tw+=d; }
    if(Tw<0.5*nP*T) return false;
    const a1=2*Math.hypot(re,im)/Tw;                 // temel bileşenin tepe ivmesi (m/s²)
    this.f=f; this.rms=r; this.A=a1/(w*w)*100;          // A = a / (2πf)², cm
    return true;
  }
}

const LEVELS3 = [
  {t:'Keşif: frekans', d:g=>`Telefonu dik tut ve <b>sağa-sola</b> salla. Önce yavaş, sonra hızlı salla: hoparlörden gelen sesin <b>inceliği</b> nasıl değişiyor? <b>3 farklı ritim</b> dene; her ritmi yaklaşık <b>2 saniye düzenli</b> sürdür, oyun kendisi kaydeder.`},
  {t:'Keşif: genlik', d:g=>`Bu kez ritmini (frekansı) <b>aynı tut</b>, salınımın <b>genişliğini</b> değiştir: küçük, orta, büyük salınım. <b>3 farklı genlik</b> dene. Sesin inceliği mi değişiyor, şiddeti mi?`},
  {t:'Hedef frekans', d:g=>`Hoparlörden <b>hedef frekansta</b> ses gelmeli. Ses frekansı = ${g.k} × salınım frekansı. Kaç Hz sallaman gerektiğini hesapla, sonra sesi hedefte <b>${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye</b> tut.`},
  {t:'Hedef şiddet', d:g=>`Ses şiddeti hedef değerde olmalı. Şiddet = 10 dB/cm × genlik. Gereken <b>genliği</b> hesapla ve ${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye tut. Frekans serbest.`},
  {t:'Gizemli ses', d:g=>`Değerleri gizli bir ses var. <b>Dinle</b> ve osiloskoptaki kesikli dalgaya bak: dalgalar sık mı seyrek mi, büyük mü küçük mü? Aynı sesi sallayarak üret ve ${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye tut.`},
];
const ERR3 = e => e<=0.05?3 : e<=0.10?2 : e<=0.20?1 : 0;

const G3 = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  k:50, dbcm:10, harm:true, soundOn:true, tol:0.20, holdNeed:2,
  est:new SalinimOlcer(), lastMotion:-99, shownAt:0, manual:false, manShown:null, autoToast:false,
  f:0, A:0, ok:false, ph:0, ph2:0, lastNow:0,
  level:1, recs:[], trials:[], target:null, solved:false, hold:0, holdV:[], grace:0,
  stab:[], stabStart:0, lastWarn:0, errF:0, errA:0, gmode:'ff',
  ac:null, osc:null, gn:null, previewOn:false,

  init(){
    this.cv=$('#cv3'); this.ctx=this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap3'));
    window.addEventListener('devicemotion', e=>this.motion(e));
    document.addEventListener('visibilitychange', ()=>{ if(document.hidden) this.mute(); });
    this.bind(); this.setLevel(1);
    requestAnimationFrame(t=>this.loop(t));
  },
  active(){ return $('#game3').classList.contains('active'); },
  onShow(){ this.resize(); this.buildChips(); G.keepAwake(); this.audioInit(); this.est.reset(); this.shownAt=performance.now()/1000; this.autoToast=false; },
  resize(){ const r=$('#stageWrap3').getBoundingClientRect(); if(!r.width) return;
    this.dpr=Math.min(devicePixelRatio||1,3); this.cv.width=r.width*this.dpr; this.cv.height=r.height*this.dpr; this.W=r.width; this.Hpx=r.height; },

  /* ----- sensör ----- */
  motion(e){
    if(!this.active()) return;
    let a=e.acceleration, wg=false;
    if(!a || a.x==null){ a=e.accelerationIncludingGravity; wg=true; }
    if(!a || a.x==null) return;
    const now=performance.now()/1000; this.lastMotion=now;
    this.est.ekle(now, a.x, a.y||0, a.z||0, wg);
  },
  hasSensor(now){ return now-this.lastMotion < 1; },
  manualMode(now){ return this.manual || (!this.hasSensor(now) && now-this.shownAt > 1.5); },

  /* ----- ses (Web Audio) ----- */
  audioInit(){
    if(this.ac){ if(this.ac.state==='suspended') this.ac.resume(); return; }
    try{
      const A=this.ac=new (window.AudioContext||window.webkitAudioContext)();
      this.osc=A.createOscillator(); this.gn=A.createGain(); this.gn.gain.value=0;
      this.applyWave(this.osc); this.osc.frequency.value=100;
      this.osc.connect(this.gn).connect(A.destination); this.osc.start();
    }catch(e){ this.ac=null; }
  },
  applyWave(o){
    if(this.harm && this.ac.createPeriodicWave){
      const re=new Float32Array([0,0,0,0,0,0]), im=new Float32Array([0,1,.55,.35,.22,.14]);
      o.setPeriodicWave(this.ac.createPeriodicWave(re,im));
    } else o.type='sine';
  },
  mute(){ if(this.gn && this.ac) this.gn.gain.setTargetAtTime(0, this.ac.currentTime, 0.02); },
  audio(){
    if(!this.ac) return; const t=this.ac.currentTime;
    const live=this.soundOn && this.ok && !this.previewOn;
    this.gn.gain.setTargetAtTime(live ? this.vol(this.A) : 0, t, 0.04);
    if(this.ok) this.osc.frequency.setTargetAtTime(Math.max(20, this.k*this.f), t, 0.03);
  },
  vol(A){ return Math.min(1, Math.max(0, A)/10)*0.8; },          // ses dalgasının genliği ∝ salınım genliği
  playTone(fs, A, dur=1.6){
    this.audioInit(); if(!this.ac) return;
    const a=this.ac, o=a.createOscillator(), g=a.createGain(), t=a.currentTime, v=this.vol(A);
    this.applyWave(o); o.frequency.value=fs;
    g.gain.setValueAtTime(0,t); g.gain.linearRampToValueAtTime(v,t+0.05); g.gain.setValueAtTime(v,t+dur-0.1); g.gain.linearRampToValueAtTime(0,t+dur);
    o.connect(g).connect(a.destination); o.start(t); o.stop(t+dur+0.05);
    this.previewOn=true; clearTimeout(this._pv); this._pv=setTimeout(()=>{ this.previewOn=false; }, dur*1000);
  },
  chime(){
    if(!this.ac) return; const a=this.ac, t=a.currentTime;
    [660,880].forEach((fq,i)=>{ const o=a.createOscillator(), g=a.createGain(); o.frequency.value=fq;
      g.gain.setValueAtTime(0.25,t+i*0.12); g.gain.exponentialRampToValueAtTime(0.001,t+i*0.12+0.18);
      o.connect(g).connect(a.destination); o.start(t+i*0.12); o.stop(t+i*0.12+0.2); });
  },
  sndLbl(){ $('#sndBtn3').textContent = this.soundOn ? '🔇 SESİ KAPAT' : '🔊 SESİ AÇ'; },

  /* ----- arayüz ----- */
  bind(){
    $('#g3Back').onclick=()=>show('map');
    $('#man3').onchange=e=>{ this.manual=e.target.checked; this.resetHold(); this.stab=[]; };
    const sl=()=>{ $('#fsl3v').textContent=fmt(parseNum($('#fsl3').value),1)+' Hz'; $('#Asl3v').textContent=fmt(parseNum($('#Asl3').value),1)+' cm'; };
    $('#fsl3').oninput=sl; $('#Asl3').oninput=sl; sl();
    $('#sndBtn3').onclick=()=>{ this.audioInit(); this.soundOn=!this.soundOn; this.sndLbl(); };
    $('#graphBtn3').onclick=()=>{ this.renderTable(); $('#graphSheet3').classList.add('show'); this.drawGraph(); };
    $('#setBtn3').onclick=()=>$('#setSheet3').classList.add('show');
    $('#clrBtn3').onclick=()=>{ this.trials=[]; this.renderTable(); this.drawGraph(); };
    $('#k3').onchange=e=>{ this.k=+e.target.value; this.setLevel(this.level); };
    $('#harm3').onchange=e=>{ this.harm=e.target.checked; if(this.osc) this.applyWave(this.osc); };
    $('#hold3').onchange=e=>{ this.holdNeed=+e.target.value; this.resetHold(); this.renderTask(); };
    $('#gmode3').querySelectorAll('button').forEach(b=>b.onclick=()=>{
      $('#gmode3').querySelectorAll('button').forEach(x=>x.classList.toggle('on', x===b)); this.gmode=b.dataset.m; this.drawGraph(); });
  },
  buildChips(){
    const c=$('#chips3'); c.innerHTML='';
    for(let l=1;l<=5;l++){
      const b=document.createElement('button'); b.className='chip'; b.style.background=LEVEL_COLORS[l-1];
      const s=Store.stars(3,l); if(s) b.classList.add('done'); if(l===this.level) b.classList.add('on');
      b.innerHTML=(Store.unlocked(3,l)?l:'🔒')+(s?`<span class="st">${'★'.repeat(s)}</span>`:'');
      b.onclick=()=>{ if(!Store.unlocked(3,l)) return toast('Önce bir önceki seviyeyi geç.'); this.setLevel(l); };
      c.appendChild(b);
    }
  },
  setLevel(l){
    this.level=l; this.recs=[]; this.stab=[]; this.target=null; this.solved=false; this.resetHold();
    $('#scale3').textContent=`1 Hz → ${this.k} Hz · 1 cm → 10 dB`;
    if(l>=3) this.newTarget(); else this.renderTask();
    this.buildChips();
  },
  newTarget(){
    const pick=a=>a[Math.floor(Math.random()*a.length)];
    const fs=[2,2.5,3,3.5,4], As=[2,2.5,3,4,5,6];   // 100–200 Hz: telefon hoparlörü çok alçak sesleri zayıf çalar
    const old=this.target;
    for(let i=0;i<10;i++){
      if(this.level===3) this.target={f:pick(fs)};
      if(this.level===4) this.target={A:pick(As)};
      if(this.level===5) this.target={f:pick(fs), A:pick(As)};
      if(!old || JSON.stringify(old)!==JSON.stringify(this.target)) break;
    }
    this.solved=false; this.resetHold(); this.renderTask();
  },
  resetHold(){ this.hold=0; this.holdV=[]; this.grace=0; },
  tFs(){ return Math.round(this.k*this.target.f); },
  tDb(){ return Math.round(this.dbcm*this.target.A); },
  renderTask(){
    const L=LEVELS3[this.level-1]; let h=`<b>Seviye ${this.level} – ${L.t}.</b> ${L.d(this)}`;
    const lis=`<button class="btn ghost mini" id="pl3">▶ Dinle</button>`, nt=`<button class="btn ghost mini" id="nt3">Yeni hedef</button>`;
    if(this.level===3) h+=`<div class="row">🎯 Hedef ses frekansı: <b style="font-size:17px">${this.tFs()} Hz</b> ${lis} ${nt}</div>`;
    if(this.level===4) h+=`<div class="row">🎯 Hedef ses şiddeti: <b style="font-size:17px">${this.tDb()} dB</b> ${lis} ${nt}</div>`;
    if(this.level===5) h+=`<div class="row">🎯 Gizemli ses: <b style="font-size:17px">? Hz · ? dB</b> ${lis} ${nt.replace('Yeni hedef','Yeni ses')}</div>`;
    $('#task3').innerHTML=h;
    const p=$('#pl3'); if(p) p.onclick=()=>{ const t=this.target;
      this.playTone(t.f!=null ? this.k*t.f : this.k*2, t.A!=null ? t.A : 4); };
    const n=$('#nt3'); if(n) n.onclick=()=>this.newTarget();
  },

  /* ----- döngü ----- */
  loop(ms){
    const now=ms/1000, dt=Math.min(0.05, Math.max(0, now-(this.lastNow||now))); this.lastNow=now;
    if(this.active()){
      const t=performance.now()/1000;
      this.measure(t, dt); this.game(t, dt); this.audio(); this.hud(); this.orient(t); this.draw(dt);
    }
    requestAnimationFrame(x=>this.loop(x));
  },
  measure(now, dt){
    const man=this.manualMode(now);
    if(man!==this.manShown){ this.manShown=man; $('#man3row').style.display=man?'':'none';
      if(man && !this.manual && !this.autoToast){ this.autoToast=true; toast('Hareket sensörü verisi gelmiyor: kaydırıcılarla dene.', 2800); } }
    let f=0, A=0, ok=false;
    if(man){ f=parseNum($('#fsl3').value); A=parseNum($('#Asl3').value); ok = f>=0.3 && A>=0.1; }
    else if(this.est.hesapla(now)){ f=this.est.f; A=Math.min(30, this.est.A); ok=true; }
    if(ok){ const al = man ? 1 : 1-Math.exp(-dt/0.25);
      this.f = this.ok ? this.f+al*(f-this.f) : f; this.A = this.ok ? this.A+al*(A-this.A) : A; }
    this.ok=ok;
  },
  game(now, dt){
    if(this.level<=2) return this.explore(now);
    if(this.solved || !this.target) return;
    const t=this.target;
    this.errF = t.f!=null ? Math.abs(this.f-t.f)/t.f : 0;
    this.errA = t.A!=null ? Math.abs(this.A-t.A)/t.A : 0;
    const inBand = this.ok && !this.previewOn && this.errF<=this.tol && this.errA<=this.tol;
    if(inBand){ this.hold+=dt; this.grace=0; this.holdV.push({f:this.f, A:this.A}); }
    else if(this.hold>0){ this.grace+=dt; if(this.grace>0.4) this.resetHold(); }
    if(this.hold>=this.holdNeed) this.finishTarget();
  },
  explore(now){
    if(!this.ok){ this.stab=[]; this.stabStart=Math.max(this.stabStart, now); return; }
    if(!this.stab.length && now<this.stabStart) return;          // kayıttan sonra kısa ara
    if(!this.stab.length) this.stabStart=now;
    this.stab.push({t:now, f:this.f, A:this.A});
    while(this.stab.length && now-this.stab[0].t>1.5) this.stab.shift();
    if(now-this.stabStart < 1.5) return;
    const sp=a=>{ const mn=Math.min(...a), mx=Math.max(...a), me=a.reduce((x,y)=>x+y,0)/a.length; return {me, s:(mx-mn)/Math.max(me,1e-6)}; };
    const F=sp(this.stab.map(x=>x.f)), Am=sp(this.stab.map(x=>x.A));
    const L=this.level;
    const stable = L===1 ? F.s<=0.25 : (F.s<=0.35 && Am.s<=0.35);
    if(!stable) return;
    const dup = L===1 ? this.recs.some(r=>Math.abs(r.f-F.me)<0.5) : this.recs.some(r=>Math.abs(r.A-Am.me)<1.2);
    if(dup){ if(now-this.lastWarn>3){ this.lastWarn=now;
      toast(L===1 ? 'Bu ritmi zaten kaydettin; daha hızlı ya da daha yavaş salla.' : 'Bu genliği zaten kaydettin; daha dar ya da daha geniş salla.'); } return; }
    const r={f:F.me, A:Am.me, lvl:L}; this.recs.push(r); this.trials.push(r);
    this.stab=[]; this.stabStart=now+0.8; this.chime();
    const n=this.recs.length;
    toast(`Kayıt ${n}/3: f = ${fmt(r.f,1)} Hz, A = ${fmt(r.A,1)} cm → ${Math.round(this.k*r.f)} Hz, ${Math.round(this.dbcm*r.A)} dB`, 2600);
    if(n===3) setTimeout(()=>this.exploreDone(), 900);
  },
  exploreDone(){
    if(this.recs.length<3) return;
    const k=this.k, L=this.level;
    const list = [...this.recs].sort((a,b)=>L===1 ? a.f-b.f : a.A-b.A)
      .map(r=>`f = ${fmt(r.f,1)} Hz, A = ${fmt(r.A,1)} cm → <b>${Math.round(k*r.f)} Hz, ${Math.round(this.dbcm*r.A)} dB</b>`).join('<br>');
    if(L===1){
      this.result(3, `${list}<br><br>Hızlı salladıkça (frekans arttıkça) ses <b>inceldi (tizleşti)</b>, yavaşlayınca <b>kalınlaştı (pesleşti)</b>. Frekans, bir saniyedeki titreşim sayısıdır (birimi Hz). Fizikte sesin inceliğine–kalınlığına <b>sesin yüksekliği</b> denir ve frekansa bağlıdır.<br><small>Not: Elin saniyede yüzlerce kez titreşemez; oyun salınım frekansını ${k} ile çarpıp sese dönüştürdü. Gerçek bir ses kaynağında (gitar teli, hoparlör zarı) ses frekansı kaynağın kendi titreşim frekansına eşittir.</small>`);
    } else {
      const fs=this.recs.map(r=>r.f), mn=Math.min(...fs), mx=Math.max(...fs), same=(mx-mn)/((mx+mn)/2)<=0.3;
      const fl = same ? `Frekansı neredeyse aynı tuttun (${fmt(mn,1)}–${fmt(mx,1)} Hz), bu yüzden sesin inceliği değişmedi.` :
        `Frekansın da değişti (${fmt(mn,1)}–${fmt(mx,1)} Hz); bu yüzden sesin inceliği de biraz değişti. Bir dahaki sefere ritmini sabit tutmayı dene.`;
      this.result(3, `${list}<br><br>Genlik arttıkça ses <b>şiddetlendi</b> (daha gür duyuldu). ${fl} Dalganın genliği sesin <b>şiddetini</b> (taşıdığı enerjiyi) belirler; frekansı ise inceliğini.<br><small>Dikkat: Günlük dilde “sesi yükselt” şiddeti artır demektir; fizikte “sesin yüksekliği” frekansla ilgilidir. Oyundaki dB değeri 1 cm = 10 dB seçilmiş bir oyun ölçeğidir. Gerçekte ses şiddeti genliğin karesiyle orantılıdır ve desibel ölçeği logaritmiktir: genlik 2 katına çıkınca yaklaşık 6 dB artar.</small>`);
    }
  },
  finishTarget(){
    if(!this.holdV.length) return;
    const hv=this.holdV.slice(Math.floor(this.holdV.length*0.4)), n=hv.length;   // son %60: başlangıçtaki yaklaşma payı sayılmaz
    const mf=hv.reduce((s,v)=>s+v.f,0)/n, mA=hv.reduce((s,v)=>s+v.A,0)/n;
    const t=this.target, eF=t.f!=null?Math.abs(mf-t.f)/t.f:0, eA=t.A!=null?Math.abs(mA-t.A)/t.A:0;
    this.solved=true; this.chime(); this.trials.push({f:mf, A:mA, lvl:this.level});
    const k=this.k, L=this.level, pct=e=>'%'+fmt(e*100,1);
    if(L===3) return this.result(ERR3(eF), `Hedef <b>${this.tFs()} Hz</b>, senin sesin ortalama <b>${Math.round(k*mf)} Hz</b> (salınım ${fmt(mf,2)} Hz). Hata: ${pct(eF)}<br><small>Gerekli salınım frekansı: f = ${this.tFs()} / ${k} = ${fmt(t.f,1)} Hz, yani saniyede ${fmt(t.f,1)} gidiş-geliş. Periyot T = 1/f = ${fmt(1/t.f,2)} s.</small>`);
    if(L===4) return this.result(ERR3(eA), `Hedef <b>${this.tDb()} dB</b>, senin sesin ortalama <b>${Math.round(this.dbcm*mA)} dB</b> (genlik ${fmt(mA,1)} cm). Hata: ${pct(eA)}<br><small>Gerekli genlik: A = ${this.tDb()} / 10 = ${fmt(t.A,1)} cm. Genlik, salınımın denge noktasından en uç noktaya uzaklığıdır (iki uç arası 2A).</small>`);
    this.result(ERR3(Math.max(eF,eA)), `Gizemli ses: <b>${this.tFs()} Hz, ${this.tDb()} dB</b> (salınım ${fmt(t.f,1)} Hz, ${fmt(t.A,1)} cm).<br>Senin sesin: <b>${Math.round(k*mf)} Hz, ${Math.round(this.dbcm*mA)} dB</b>.<br>Frekans hatası ${pct(eF)}, şiddet hatası ${pct(eA)}<br><small>Osiloskopta dalgalar ne kadar sıksa frekans o kadar büyük; dalga ne kadar yüksekse genlik (şiddet) o kadar büyük.</small>`);
  },
  result(stars, html){
    const L=this.level; Store.setStars(3, L, stars); this.buildChips();
    const st=[1,2,3].map(i=>`<span class="${i<=stars?'':'off'}">★</span>`).join('');
    const pass=stars>0, last=L===5;
    $('#resIn3').innerHTML=`<h3>${pass?'Tebrikler!':'Biraz daha yaklaş!'}</h3><div class="stars">${st}</div><p>${html}</p>
      <div class="btns"><button class="btn ghost" id="rAgain3">Tekrar dene</button>
      ${pass&&!last?'<button class="btn" id="rNext3">Sonraki seviye ›</button>':''}
      ${pass&&last?'<button class="btn" id="rMap3">Haritaya dön</button>':''}</div>`;
    $('#resSheet3').classList.add('show'); Finale.note('#resIn3');
    const close=()=>$('#resSheet3').classList.remove('show');
    $('#rAgain3').onclick=()=>{ close(); L<=2 ? this.setLevel(L) : this.newTarget(); };
    if($('#rNext3')) $('#rNext3').onclick=()=>{ close(); this.setLevel(L+1); };
    if($('#rMap3')) $('#rMap3').onclick=()=>{ close(); show('map'); };
  },
  hud(){
    const ok=this.ok;
    $('#fv3').textContent = ok ? fmt(this.f,1)+' Hz' : '–';
    $('#Av3').textContent = ok ? fmt(this.A,1)+' cm' : '–';
    $('#sfv3').textContent = ok ? Math.round(this.k*this.f)+' Hz' : '–';
    $('#sdv3').textContent = ok ? Math.round(this.dbcm*this.A)+' dB' : '–';
  },
  orient(now){
    const o=$('#orient3'); let txt, bad=false;
    if(this.manualMode(now)) txt = this.manual ? '🎚 kaydırıcı modu' : '📱 sensör yok · kaydırıcı modu';
    else if(!this.hasSensor(now)){ txt='📱 sensör bekleniyor'; }
    else if(this.ok) txt='📳 salınım algılandı ✓';
    else { txt='📳 sağa-sola salla'; bad=true; }
    if(o.textContent!==txt) o.textContent=txt;
    o.classList.toggle('bad', bad);
  },

  /* ----- çizim ----- */
  rr(c,x,y,w,h,r){ c.beginPath(); c.moveTo(x+r,y); c.arcTo(x+w,y,x+w,y+h,r); c.arcTo(x+w,y+h,x,y+h,r); c.arcTo(x,y+h,x,y,r); c.arcTo(x,y,x+w,y,r); c.closePath(); },
  hint(){
    const t=this.target, L=this.level;
    if(L<=2){
      if(!this.ok) return {s:this.manualMode(performance.now()/1000)?'Kaydırıcılarla f ve A seç':'Telefonu sağa-sola salla', c:'#4a5366'};
      return {s:L===1?'Ritmini 2 saniye düzenli tut…':'Genliği 2 saniye sabit tut…', c:'#16723a'};
    }
    if(this.solved) return {s:'Hedefe ulaştın ✓', c:'#16723a'};
    if(!this.ok) return {s:'Salla ve sesi hedefe getir', c:'#4a5366'};
    const p=[];
    if(t.f!=null && this.errF>this.tol) p.push(this.f<t.f ? '⏩ daha hızlı salla (ses daha ince olmalı)' : '⏪ daha yavaş salla (ses daha kalın olmalı)');
    if(t.A!=null && this.errA>this.tol) p.push(this.A<t.A ? '↔ daha geniş salla (daha şiddetli)' : '→← daha dar salla (daha zayıf)');
    return p.length ? {s:p.join(' · '), c:'#b3261e'} : {s:'Hedefte! Böyle devam ✓', c:'#16723a'};
  },
  gauge(c, x, y, w, label, val, max, tgt, unit, nums){
    c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillText(label, x, y-5);
    c.fillStyle='#e3e7ef'; c.fillRect(x, y, w, 8);
    const X=v=>x+Math.min(1,Math.max(0,v/max))*w;
    if(tgt!=null){ c.fillStyle='rgba(20,176,75,.35)'; c.fillRect(X(tgt*(1-this.tol)), y, X(tgt*(1+this.tol))-X(tgt*(1-this.tol)), 8);
      c.fillStyle='#14b04b'; c.fillRect(X(tgt)-1, y-3, 2, 14); }
    if(this.ok){ const vx=X(val); c.fillStyle='#d23a2f'; c.beginPath(); c.moveTo(vx,y+9); c.lineTo(vx-6,y+19); c.lineTo(vx+6,y+19); c.fill(); }
    if(nums){ c.fillStyle='#6b7385'; c.textBaseline='top'; c.textAlign='left'; c.fillText('0', x, y+10); c.textAlign='right'; c.fillText(max+' '+unit, x+w, y+10); }
  },
  draw(dt){
    const c=this.ctx, W=this.W, H=this.Hpx; if(!W || H<120) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    const gr=c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eef4ff'); gr.addColorStop(1,'#ffffff'); c.fillStyle=gr; c.fillRect(0,0,W,H);
    const ok=this.ok, k=this.k, fs=k*this.f, dB=this.dbcm*this.A;
    const topH=Math.max(190, Math.min(240, H*0.44)), lw=Math.max(150, W-146);
    this.ph += 2*Math.PI*(ok?this.f:0)*dt; this.ph2 += 2*Math.PI*0.6*dt;

    // --- telefon (salınım) ---
    const pcx=lw*0.42, pcy=topH*0.34, pw=30, ph=54;
    const Av = ok ? Math.min(lw*0.32, 6+this.A*5) : 0, px=pcx + Av*Math.sin(this.ph);
    c.strokeStyle='#8a93a6'; c.setLineDash([4,4]); c.beginPath(); c.moveTo(pcx, pcy-ph/2-8); c.lineTo(pcx, pcy+ph/2+6); c.stroke(); c.setLineDash([]);
    c.fillStyle='#1d2433'; this.rr(c, px-pw/2, pcy-ph/2, pw, ph, 6); c.fill();
    c.fillStyle='#9fc3ff'; this.rr(c, px-pw/2+3, pcy-ph/2+6, pw-6, ph-14, 3); c.fill();
    // çift yönlü ok: salınım genişliği
    const ay=pcy+ph/2+16, a0=pcx-Av-pw/2-4, a1=pcx+Av+pw/2+4;
    c.strokeStyle='#1d2433'; c.fillStyle='#1d2433'; c.lineWidth=1.3; c.beginPath(); c.moveTo(a0,ay); c.lineTo(a1,ay); c.stroke();
    [[a0,1],[a1,-1]].forEach(([xx,d])=>{ c.beginPath(); c.moveTo(xx,ay); c.lineTo(xx+7*d,ay-4); c.lineTo(xx+7*d,ay+4); c.fill(); });
    c.lineWidth=1; c.font='11px system-ui'; c.fillStyle='#4a5366'; c.textAlign='center'; c.textBaseline='top';
    c.fillText('salınım', pcx, ay+6);

    // --- hoparlör ---
    const sx=Math.max(26, lw*0.16), sy=topH*0.80;
    c.fillStyle='#1d2433'; c.fillRect(sx-12, sy-7, 9, 14);
    c.beginPath(); c.moveTo(sx-3, sy-7); c.lineTo(sx+9, sy-16); c.lineTo(sx+9, sy+16); c.lineTo(sx-3, sy+7); c.closePath(); c.fill();
    const arcs = ok ? Math.max(1, Math.min(4, Math.ceil(dB/20))) : 0;
    c.strokeStyle='#1d2433'; c.lineWidth=3; c.lineCap='round';
    for(let i=0;i<arcs;i++){ c.globalAlpha=1-i*0.18; c.beginPath(); c.arc(sx+9, sy, 10+i*8, -0.7, 0.7); c.stroke(); }
    c.globalAlpha=1; c.lineWidth=1; c.lineCap='butt';
    c.textAlign='left'; c.textBaseline='middle'; const tx=sx+50;
    c.font='bold 14px system-ui'; c.fillStyle='#b3261e';
    c.fillText(ok?`${Math.round(fs)} Hz`:'sessiz', tx, sy-9);
    if(ok) c.fillText(`${Math.round(dB)} dB`, tx, sy+9);
    c.font='11px system-ui'; c.fillStyle='#4a5366'; c.textAlign='center'; c.fillText('hoparlör', sx, sy+28);

    // --- orta şerit: ipucu, kayıtlar / hedef göstergeleri ---
    let y=topH+6; const hn=this.hint();
    c.font='bold 14px system-ui'; c.fillStyle=hn.c; c.textAlign='center'; c.textBaseline='top';
    let hs=hn.s; while(c.measureText(hs).width>W-16 && hs.length>10) hs=hs.slice(0,-2); if(hs!==hn.s) hs+='…';
    c.fillText(hs, W/2, y); y+=26;
    const L=this.level, bx=12, bw=W-24;
    if(L<=2){
      for(let i=0;i<3;i++){ const r=this.recs[i], cx=bx+bw*(i+0.5)/3;
        c.fillStyle=r?LEVEL_COLORS[L-1]:'#e3e7ef'; c.beginPath(); c.arc(cx-38, y+8, 8, 0, 7); c.fill();
        c.fillStyle=r?'#fff':'#8a93a6'; c.font='bold 11px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(i+1, cx-38, y+8);
        c.fillStyle='#1d2433'; c.font='12px system-ui'; c.textAlign='left';
        c.fillText(r ? (L===1?`${Math.round(k*r.f)} Hz`:`${Math.round(this.dbcm*r.A)} dB`) : '—', cx-26, y+8); }
      const prog = this.stab.length ? Math.min(1,(performance.now()/1000-this.stabStart)/1.5) : 0;
      c.fillStyle='#e3e7ef'; c.fillRect(bx, y+22, bw, 5); c.fillStyle='#14b04b'; c.fillRect(bx, y+22, bw*prog, 5);
    } else if(this.target){
      const t=this.target;
      if(L===3) this.gauge(c, bx, y+8, bw, 'ses frekansı', fs, k*6, k*t.f, 'Hz', true);
      if(L===4) this.gauge(c, bx, y+8, bw, 'ses şiddeti', dB, 100, this.dbcm*t.A, 'dB', true);
      if(L===5){ const hw=(bw-14)/2;
        const close=e=>Math.max(0, 1-e/0.6);
        [['frekans eşleşmesi',this.errF],['şiddet eşleşmesi',this.errA]].forEach(([lab,e],i)=>{ const xx=bx+i*(hw+14);
          c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillText(lab, xx, y+3);
          c.fillStyle='#e3e7ef'; c.fillRect(xx, y+8, hw, 8);
          c.fillStyle = e<=this.tol ? '#14b04b' : '#e3a008'; if(ok && !this.solved) c.fillRect(xx, y+8, hw*close(e), 8);
          c.fillStyle='rgba(20,176,75,.5)'; c.fillRect(xx+hw*close(this.tol)-1, y+5, 2, 14); }); }
      // hedefte kalma çubuğu
      const p=Math.min(1, this.hold/this.holdNeed);
      c.fillStyle='#e3e7ef'; c.fillRect(bx, y+30, bw, 6); c.fillStyle='#e3a008'; c.fillRect(bx, y+30, bw*(this.solved?1:p), 6);
      c.fillStyle='#4a5366'; c.font='10.5px system-ui'; c.textAlign='right'; c.textBaseline='top';
      c.fillText(`hedefte kal: ${fmt(this.solved?this.holdNeed:this.hold,1)} / ${fmt(this.holdNeed,1)} s`, bx+bw, y+38);
    }

    // --- osiloskop ---
    const oy=topH+80, oh=H-oy-20, ox=8, ow=W-16; if(oh<60) return;
    c.fillStyle='#0f1b2d'; this.rr(c, ox, oy, ow, oh, 10); c.fill();
    const winMs=40*50/k, mid=oy+oh/2, amax=oh/2-16;
    c.strokeStyle='rgba(120,220,160,.15)';
    for(let i=1;i<8;i++){ const xx=ox+ow*i/8; c.beginPath(); c.moveTo(xx,oy+6); c.lineTo(xx,oy+oh-6); c.stroke(); }
    for(let i=1;i<4;i++){ const yy=oy+oh*i/4; c.beginPath(); c.moveTo(ox+6,yy); c.lineTo(ox+ow-6,yy); c.stroke(); }
    c.strokeStyle='rgba(120,220,160,.45)'; c.beginPath(); c.moveTo(ox+6,mid); c.lineTo(ox+ow-6,mid); c.stroke();
    c.fillStyle='rgba(200,230,215,.85)'; c.font='10.5px system-ui'; c.textAlign='left'; c.textBaseline='top';
    c.fillText('Ses dalgası (osiloskop)', ox+8, oy+5);
    c.textAlign='right'; c.fillText(`yatay: 0 – ${fmt(winMs, winMs%1?1:0)} ms`, ox+ow-8, oy+5);
    const wave=(f, A, col, dash)=>{
      const amp=Math.min(1, Math.max(0,A)/8)*amax; c.strokeStyle=col; c.lineWidth=2; c.setLineDash(dash||[]);
      c.beginPath(); for(let xx=0; xx<=ow-16; xx+=1.5){ const tms=xx/(ow-16)*winMs, yy=mid-amp*Math.sin(2*Math.PI*f*tms/1000 - this.ph2);
        xx?c.lineTo(ox+8+xx,yy):c.moveTo(ox+8+xx,yy); } c.stroke(); c.setLineDash([]); c.lineWidth=1; };
    if(L>=3 && this.target){ const t=this.target;
      wave(t.f!=null?k*t.f:(ok?fs:k*2), t.A!=null?t.A:(ok?this.A:4), '#7fb2ff', [6,5]); }
    if(ok) wave(fs, this.A, '#ff6b5e');
    c.font='10.5px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillStyle='#ff8c80';
    c.fillText('— senin sesin', ox+8, oy+oh-4);
    if(L>=3){ c.fillStyle='#9cc4ff'; c.fillText('- - hedef', ox+92, oy+oh-4); }
    c.fillStyle='rgba(200,230,215,.6)'; c.textAlign='right'; c.fillText('dalga yavaşlatılarak gösteriliyor', ox+ow-8, oy+oh-4);
    // ölçek notu
    c.fillStyle='#4a5366'; c.font='10.5px system-ui'; c.textAlign='center'; c.textBaseline='bottom';
    c.fillText(`Oyun ölçeği: 1 Hz salınım → ${k} Hz ses · 1 cm genlik → 10 dB`, W/2, H-3);
  },

  /* ----- grafik + tablo ----- */
  renderTable(){
    $('#tbody3').innerHTML=this.trials.map((r,i)=>`<tr><td>${i+1}</td><td>${fmt(r.f,2)}</td><td>${fmt(r.A,1)}</td><td>${Math.round(this.k*r.f)}</td><td>${Math.round(this.dbcm*r.A)}</td><td>${r.lvl}</td></tr>`).join('')
      || '<tr><td colspan="6" style="text-align:center;color:#888">Henüz ölçüm yok</td></tr>';
  },
  drawGraph(){
    const cv=$('#gcv3'), r=cv.getBoundingClientRect(), d=this.dpr; if(!r.width) return; cv.width=r.width*d; cv.height=r.height*d;
    const c=cv.getContext('2d'); c.setTransform(d,0,0,d,0,0); const W=r.width,H=r.height; c.clearRect(0,0,W,H);
    const m=this.gmode, k=this.k, ff=m==='ff';
    const X=p=>ff?p.f:p.A, Y=p=>ff?k*p.f:this.dbcm*p.A;
    const xmax=Math.max(ff?6:10, ...this.trials.map(X))*1.05, ymax=Math.max(ff?6*k:100, ...this.trials.map(Y))*1.05;
    const Lm=46,R=10,T=12,B=34,pw=W-Lm-R,ph=H-T-B, sx=x=>Lm+x/xmax*pw, sy=y=>T+ph-Math.min(y,ymax)/ymax*ph;
    c.font='11px system-ui'; c.fillStyle='#556';
    const xs=G.niceStep(xmax/6), ys=G.niceStep(ymax/5);
    c.textAlign='center'; c.textBaseline='top';
    for(let x=0;x<=xmax;x+=xs){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(sx(x),T); c.lineTo(sx(x),T+ph); c.stroke(); c.fillText(fmt(x,xs<1?1:0),sx(x),T+ph+4); }
    c.textAlign='right'; c.textBaseline='middle';
    for(let y=0;y<=ymax;y+=ys){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(Lm,sy(y)); c.lineTo(Lm+pw,sy(y)); c.stroke(); c.fillText(fmt(y,0),Lm-5,sy(y)); }
    c.strokeStyle='#556'; c.strokeRect(Lm,T,pw,ph);
    c.textAlign='center'; c.textBaseline='bottom'; c.fillText(ff?'salınım frekansı f (Hz)':'salınım genliği A (cm)',Lm+pw/2,H-1);
    c.save(); c.translate(11,T+ph/2); c.rotate(-Math.PI/2); c.textBaseline='middle'; c.fillText(ff?'ses frekansı (Hz)':'ses şiddeti (dB)',0,0); c.restore();
    c.strokeStyle='#3f6fb5'; c.lineWidth=2; c.beginPath(); c.moveTo(sx(0),sy(0)); c.lineTo(sx(xmax),sy(ff?k*xmax:this.dbcm*xmax)); c.stroke(); c.lineWidth=1;
    c.fillStyle='#3f6fb5'; c.textAlign='left'; c.textBaseline='top'; c.font='12px system-ui';
    c.fillText(ff?`ses frekansı = ${k} × f (oyun ölçeği)`:'şiddet = 10 dB/cm × A (oyun ölçeği)', Lm+6, T+4);
    this.trials.forEach(p=>{ c.fillStyle=LEVEL_COLORS[p.lvl-1]; c.beginPath(); c.arc(sx(X(p)),sy(Y(p)),4.5,0,7); c.fill(); });
    if(!this.trials.length){ c.fillStyle='#999'; c.textAlign='center'; c.textBaseline='middle'; c.fillText('Kayıt yaptıkça noktalar burada belirecek', Lm+pw/2, T+ph/2); }
  }
};

/* =====================================================================
   OYUN 4 – IŞIĞIN DALGA KARAKTERİ
   Öğrenci telefonu sağa-sola sallar. Oyun 3'teki SalinimOlcer ile
       salınım frekansı f (Hz) ve genliği A (cm) ölçülür.
   Ekrandaki ışık panelinin
       RENGİ      frekansa bağlıdır : f, görünür tayfa eşlenir (oyun ölçeği)
       PARLAKLIĞI genliğe bağlıdır  : I = (A / 6 cm)² × %100   (gerçekte I ∝ A²)
   Öğretmenin görselindeki gibi: 2 Hz, 3 cm → kırmızı, az parlak;
                                 4 Hz, 5 cm → turuncu, çok parlak.
   Gerçek görünür ışık: ν ≈ 4×10¹⁴ – 7,5×10¹⁴ Hz,  λ = c / ν ≈ 750 – 380 nm.
   ===================================================================== */
const ISIK = {
  /* Renk bantlarının sınırları (salınım frekansı, Hz; ölçek s ile çarpılır) ve gerçek dalga boyları (nm).
     kırmızı 1,0–3,4 · turuncu 3,4–4,6 · sarı 4,6–5,2 · yeşil 5,2–5,8 · mavi 5,8–6,4 · mor 6,4–7,0
     Görseldeki gibi 2 Hz kırmızının, 4 Hz turuncunun ortasına düşer. */
  edges:[1.0, 3.4, 4.6, 5.2, 5.8, 6.4, 7.0],
  lams:[750, 620, 590, 570, 495, 450, 380],
  names:['kırmızı','turuncu','sarı','yeşil','mavi','mor'],
  AMAX:6,                                       // cm: en parlak genlik
  /* f (Hz) → {band:-1 kızılötesi | 0..5 renk | 6 morötesi, lam: nm (görünürde), nu: THz} */
  of(f, s){
    const e=this.edges.map(x=>x*s), L=this.lams;
    if(!(f>=e[0])) return {band:-1, lam:null, nu:null};
    if(f>=e[6]) return {band:6, lam:null, nu:null};
    let i=0; while(i<5 && f>=e[i+1]) i++;
    const u=(f-e[i])/(e[i+1]-e[i]), lam=L[i]+u*(L[i+1]-L[i]);
    return {band:i, lam, nu:299792.458/lam};
  },
  bandOf(f, s){ return this.of(f,s).band; },
  name(b){ return b<0 ? 'kızılötesi' : b>5 ? 'morötesi' : this.names[b]; },
  bandRange(b, s){ return [this.edges[b]*s, this.edges[b+1]*s]; },
  bandCenter(b, s){ const r=this.bandRange(b,s); return (r[0]+r[1])/2; },
  /* dalga boyu → renk tonu (HSL hue, derece) */
  HUE:[[750,0],[700,0],[620,14],[605,26],[590,38],[580,52],[570,72],[545,108],[520,128],[495,178],[470,218],[450,246],[420,268],[380,280]],
  hue(lam){
    const H=this.HUE; if(lam>=H[0][0]) return 0; if(lam<=H[H.length-1][0]) return H[H.length-1][1];
    for(let i=0;i<H.length-1;i++){ const [l0,h0]=H[i],[l1,h1]=H[i+1];
      if(lam<=l0 && lam>=l1) return h0+(l0-lam)/(l0-l1)*(h1-h0); }
    return 0;
  },
  /* tam doygun renk (0..255), sonra parlaklık çarpanıyla karartılır */
  rgb(lam, k=1){
    const h=this.hue(lam)/60, x=1-Math.abs(h%2-1); let r,g,b;
    if(h<1){r=1;g=x;b=0;} else if(h<2){r=x;g=1;b=0;} else if(h<3){r=0;g=1;b=x;}
    else if(h<4){r=0;g=x;b=1;} else if(h<5){r=x;g=0;b=1;} else {r=1;g=0;b=x;}
    k=Math.max(0,Math.min(1,k)); return [Math.round(r*255*k), Math.round(g*255*k), Math.round(b*255*k)];
  },
  css(lam, k=1, a=1){ const [r,g,b]=this.rgb(lam,k); return `rgba(${r},${g},${b},${a})`; },
  /* parlaklık (%) ve ekrandaki ışıma çarpanı. Ekran rengi A/6 ile ölçeklenince
     yayılan ışık yaklaşık (A/6)^2,2 olur; yani I ∝ A² ile uyumludur. */
  bright(A){ const q=Math.min(1, Math.max(0,A)/this.AMAX); return 100*q*q; },
  glow(A){ return Math.min(1, Math.max(0,A)/this.AMAX); },
};

const LEVELS4 = [
  {t:'Keşif: frekans ve renk', d:g=>`Telefonu dik tut ve <b>sağa-sola</b> salla, ekrandaki ışık paneline bak. Önce yavaş, sonra hızlı salla: ışığın <b>rengi</b> nasıl değişiyor? <b>3 farklı ritim</b> dene; her ritmi yaklaşık <b>2 saniye düzenli</b> sürdür, oyun kendisi kaydeder.`},
  {t:'Keşif: genlik ve parlaklık', d:g=>`Bu kez ritmini (frekansı) <b>aynı tut</b>, salınımın <b>genişliğini</b> değiştir: küçük, orta, büyük salınım. <b>3 farklı genlik</b> dene. Işığın rengi mi değişiyor, parlaklığı mı?`},
  {t:'Hedef renk', d:g=>`Panel <b>hedef renkte</b> ışımalı. Rengi ne belirliyordu, frekans mı genlik mi? Tayf şeridine bak, doğru hızda salla ve rengi <b>${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye</b> tut. Parlaklık serbest.`},
  {t:'Hedef parlaklık', d:g=>`Işık hedef parlaklıkta olmalı. Parlaklık = (A / 6 cm)² × %100. Gereken <b>genliği</b> hesapla ve ${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye tut. Renk serbest.`},
  {t:'Gizemli ışık', d:g=>`Soldaki <b>hedef lambanın</b> rengi ve parlaklığı gizli. Aynı ışığı sallayarak üret: rengini eşlemek için <b>ritmini</b>, parlaklığını eşlemek için <b>genişliğini</b> ayarla ve ${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye tut.`},
];
const ERRB4 = e => e<=0.4?3 : e<=0.7?2 : 1;            // renk: bant merkezine uzaklık / yarı genişlik
const ERRI4 = e => e<=0.10?3 : e<=0.20?2 : e<=0.30?1 : 0; // parlaklık: bağıl hata

const G4 = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  s:1, tolI:0.30, holdNeed:2,
  est:new SalinimOlcer(), lastMotion:-99, shownAt:0, manual:false, manShown:null, autoToast:false,
  f:0, A:0, ok:false, ph:0, lastNow:0, full:false,
  level:1, recs:[], trials:[], target:null, solved:false, hold:0, holdV:[], grace:0,
  stab:[], stabStart:0, lastWarn:0, inC:false, inI:false, eB:0, eI:0, gmode:'nf',

  init(){
    this.cv=$('#cv4'); this.ctx=this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap4'));
    window.addEventListener('devicemotion', e=>this.motion(e));
    this.bind(); this.setLevel(1);
    requestAnimationFrame(t=>this.loop(t));
  },
  active(){ return $('#game4').classList.contains('active'); },
  onShow(){ this.resize(); this.buildChips(); G.keepAwake(); this.est.reset(); this.shownAt=performance.now()/1000; this.autoToast=false; },
  resize(){ const r=$('#stageWrap4').getBoundingClientRect(); if(!r.width) return;
    this.dpr=Math.min(devicePixelRatio||1,3); this.cv.width=r.width*this.dpr; this.cv.height=r.height*this.dpr; this.W=r.width; this.Hpx=r.height; },

  /* ----- sensör (Oyun 3 ile aynı) ----- */
  motion(e){
    if(!this.active()) return;
    let a=e.acceleration, wg=false;
    if(!a || a.x==null){ a=e.accelerationIncludingGravity; wg=true; }
    if(!a || a.x==null) return;
    const now=performance.now()/1000; this.lastMotion=now;
    this.est.ekle(now, a.x, a.y||0, a.z||0, wg);
  },
  hasSensor(now){ return now-this.lastMotion < 1; },
  manualMode(now){ return this.manual || (!this.hasSensor(now) && now-this.shownAt > 1.5); },
  chime(){ G3.audioInit(); G3.chime(); },

  /* ----- arayüz ----- */
  bind(){
    $('#g4Back').onclick=()=>show('map');
    $('#man4').onchange=e=>{ this.manual=e.target.checked; this.resetHold(); this.stab=[]; };
    const sl=()=>{ $('#fsl4v').textContent=fmt(parseNum($('#fsl4').value),1)+' Hz'; $('#Asl4v').textContent=fmt(parseNum($('#Asl4').value),1)+' cm'; };
    $('#fsl4').oninput=sl; $('#Asl4').oninput=sl; sl();
    $('#fullBtn4').onclick=()=>{ this.full=true; $('#full4').classList.add('show'); };
    $('#full4x').onclick=e=>{ e.stopPropagation(); this.full=false; $('#full4').classList.remove('show'); };
    $('#graphBtn4').onclick=()=>{ this.renderTable(); $('#graphSheet4').classList.add('show'); this.drawGraph(); };
    $('#setBtn4').onclick=()=>$('#setSheet4').classList.add('show');
    $('#clrBtn4').onclick=()=>{ this.trials=[]; this.renderTable(); this.drawGraph(); };
    $('#s4').onchange=e=>{ this.s=+e.target.value; this.setLevel(this.level); };
    $('#hold4').onchange=e=>{ this.holdNeed=+e.target.value; this.resetHold(); this.renderTask(); };
    $('#gmode4').querySelectorAll('button').forEach(b=>b.onclick=()=>{
      $('#gmode4').querySelectorAll('button').forEach(x=>x.classList.toggle('on', x===b)); this.gmode=b.dataset.m; this.drawGraph(); });
  },
  buildChips(){
    const c=$('#chips4'); c.innerHTML='';
    for(let l=1;l<=5;l++){
      const b=document.createElement('button'); b.className='chip'; b.style.background=LEVEL_COLORS[l-1];
      const s=Store.stars(4,l); if(s) b.classList.add('done'); if(l===this.level) b.classList.add('on');
      b.innerHTML=(Store.unlocked(4,l)?l:'🔒')+(s?`<span class="st">${'★'.repeat(s)}</span>`:'');
      b.onclick=()=>{ if(!Store.unlocked(4,l)) return toast('Önce bir önceki seviyeyi geç.'); this.setLevel(l); };
      c.appendChild(b);
    }
  },
  setLevel(l){
    this.level=l; this.recs=[]; this.stab=[]; this.target=null; this.solved=false; this.resetHold();
    $('#scale4').textContent = this.s===1 ? '2 Hz kırmızı · 4 Hz turuncu' : 'kolay ölçek';
    if(l>=3) this.newTarget(); else this.renderTask();
    this.buildChips();
  },
  newTarget(){
    const pick=a=>a[Math.floor(Math.random()*a.length)];
    const bands=[0,1,2,3,4,5], As=[2.5,3,3.5,4,4.5,5];
    const old=this.target;
    for(let i=0;i<10;i++){
      if(this.level===3) this.target={b:pick(bands)};
      if(this.level===4) this.target={A:pick(As)};
      if(this.level===5) this.target={b:pick([0,1,2,3,4]), A:pick(As)};   // mor çok hızlı salınım ister; gizemli ışıkta yok
      if(!old || JSON.stringify(old)!==JSON.stringify(this.target)) break;
    }
    this.solved=false; this.resetHold(); this.renderTask();
  },
  resetHold(){ this.hold=0; this.holdV=[]; this.grace=0; },
  tI(){ return Math.round(ISIK.bright(this.target.A)); },
  swatch(b){ const lam=(ISIK.lams[b]+ISIK.lams[b+1])/2;
    return `<span style="display:inline-block;width:16px;height:16px;border-radius:4px;vertical-align:-3px;background:${ISIK.css(lam)};border:1px solid #0002"></span>`; },
  renderTask(){
    const L=LEVELS4[this.level-1]; let h=`<b>Seviye ${this.level} – ${L.t}.</b> ${L.d(this)}`;
    const nt=`<button class="btn ghost mini" id="nt4">Yeni hedef</button>`, t=this.target;
    if(this.level===3) h+=`<div class="row">🎯 Hedef renk: ${this.swatch(t.b)} <b style="font-size:17px">${ISIK.names[t.b]}</b> ${nt}</div>`;
    if(this.level===4) h+=`<div class="row">🎯 Hedef parlaklık: <b style="font-size:17px">%${this.tI()}</b> ${nt}</div>`;
    if(this.level===5) h+=`<div class="row">🎯 Gizemli ışık: <b style="font-size:17px">? renk · ? parlaklık</b> ${nt.replace('Yeni hedef','Yeni ışık')}</div>`;
    if(this.level===3 && t.b===5 && this.s===1) h+=`<div class="row" style="font-size:12.5px;color:#6b7385">Mor ışık çok hızlı salınım ister. Zorlanırsan ⚙ Ayarlar’dan kolay ölçeği seçebilirsin.</div>`;
    $('#task4').innerHTML=h;
    const n=$('#nt4'); if(n) n.onclick=()=>this.newTarget();
  },

  /* ----- döngü ----- */
  loop(ms){
    const now=ms/1000, dt=Math.min(0.05, Math.max(0, now-(this.lastNow||now))); this.lastNow=now;
    if(this.active()){
      const t=performance.now()/1000;
      this.measure(t, dt); this.game(t, dt); this.hud(); this.orient(t); this.draw(dt); this.fullUpd();
    }
    requestAnimationFrame(x=>this.loop(x));
  },
  measure(now, dt){
    const man=this.manualMode(now);
    if(man!==this.manShown){ this.manShown=man; $('#man4row').style.display=man?'':'none';
      if(man && !this.manual && !this.autoToast){ this.autoToast=true; toast('Hareket sensörü verisi gelmiyor: kaydırıcılarla dene.', 2800); } }
    let f=0, A=0, ok=false;
    if(man){ f=parseNum($('#fsl4').value); A=parseNum($('#Asl4').value); ok = f>=0.3 && A>=0.1; }
    else if(this.est.hesapla(now)){ f=this.est.f; A=Math.min(30, this.est.A); ok=true; }
    if(ok){ const al = man ? 1 : 1-Math.exp(-dt/0.25);
      this.f = this.ok ? this.f+al*(f-this.f) : f; this.A = this.ok ? this.A+al*(A-this.A) : A; }
    this.ok=ok;
  },
  colorErr(f, b){ const [a,c]=ISIK.bandRange(b,this.s); return Math.abs(f-(a+c)/2)/((c-a)/2); },  // ≤1: bandın içinde
  game(now, dt){
    if(this.level<=2) return this.explore(now);
    if(this.solved || !this.target) return;
    const t=this.target;
    this.eB = t.b!=null ? this.colorErr(this.f, t.b) : 0;
    this.eI = t.A!=null ? Math.abs(ISIK.bright(this.A)-ISIK.bright(t.A))/ISIK.bright(t.A) : 0;
    this.inC = t.b==null || this.eB<=1; this.inI = t.A==null || this.eI<=this.tolI;
    const inBand = this.ok && this.inC && this.inI;
    if(inBand){ this.hold+=dt; this.grace=0; this.holdV.push({f:this.f, A:this.A}); }
    else if(this.hold>0){ this.grace+=dt; if(this.grace>0.4) this.resetHold(); }
    if(this.hold>=this.holdNeed) this.finishTarget();
  },
  explore(now){
    if(!this.ok){ this.stab=[]; this.stabStart=Math.max(this.stabStart, now); return; }
    if(!this.stab.length && now<this.stabStart) return;
    if(!this.stab.length) this.stabStart=now;
    this.stab.push({t:now, f:this.f, A:this.A});
    while(this.stab.length && now-this.stab[0].t>1.5) this.stab.shift();
    if(now-this.stabStart < 1.5) return;
    const sp=a=>{ const mn=Math.min(...a), mx=Math.max(...a), me=a.reduce((x,y)=>x+y,0)/a.length; return {me, s:(mx-mn)/Math.max(me,1e-6)}; };
    const F=sp(this.stab.map(x=>x.f)), Am=sp(this.stab.map(x=>x.A));
    const L=this.level;
    const stable = L===1 ? F.s<=0.25 : (F.s<=0.35 && Am.s<=0.35);
    if(!stable) return;
    const dup = L===1 ? this.recs.some(r=>Math.abs(r.f-F.me)<0.6) : this.recs.some(r=>Math.abs(r.A-Am.me)<1.2);
    if(dup){ if(now-this.lastWarn>3){ this.lastWarn=now;
      toast(L===1 ? 'Bu ritmi zaten kaydettin; daha hızlı ya da daha yavaş salla.' : 'Bu genliği zaten kaydettin; daha dar ya da daha geniş salla.'); } return; }
    const r={f:F.me, A:Am.me, lvl:L, s:this.s}; this.recs.push(r); this.trials.push(r);
    this.stab=[]; this.stabStart=now+0.8; this.chime();
    const n=this.recs.length;
    toast(`Kayıt ${n}/3: f = ${fmt(r.f,1)} Hz, A = ${fmt(r.A,1)} cm → ${this.desc(r)}`, 2600);
    if(n===3) setTimeout(()=>this.exploreDone(), 900);
  },
  desc(r){ const o=ISIK.of(r.f,this.s);
    return `${ISIK.name(o.band)}${o.lam?` (λ ≈ ${Math.round(o.lam)} nm)`:''}, parlaklık %${Math.round(ISIK.bright(r.A))}`; },
  exploreDone(){
    if(this.recs.length<3) return;
    const L=this.level, s=this.s;
    const list=[...this.recs].sort((a,b)=>L===1 ? a.f-b.f : a.A-b.A)
      .map(r=>`f = ${fmt(r.f,1)} Hz, A = ${fmt(r.A,1)} cm → <b>${this.desc(r)}</b>`).join('<br>');
    const real=`<br><small>Gerçek görünür ışığın frekansı yaklaşık 4×10¹⁴ Hz (kırmızı) ile 7,5×10¹⁴ Hz (mor) arasındadır, yani saniyede yüz trilyonlarca titreşim. Elin bu kadar hızlı salınamaz; oyun salınım frekansını görünür tayfa eşleyen bir oyun ölçeği kullandı. Yazılan dalga boyları rengin gerçek değerleridir.</small>`;
    if(L===1){
      const nb=new Set(this.recs.map(r=>ISIK.bandOf(r.f,s))).size;
      const more = nb<2 ? '<br>Kayıtların hep aynı renkte kaldı; bir dahaki sefere daha hızlı sallayarak öteki renkleri de gör.' : '';
      this.result(3, `${list}<br><br>Yavaş salladığında ışık <b>kırmızı</b> oldu; hızlandıkça renk turuncu, sarı, yeşil, mavi ve mora doğru kaydı. Işığın <b>rengini frekansı</b> belirler: görünür ışıkta kırmızının frekansı en küçük, morunki en büyüktür. Frekans büyüdükçe dalga boyu küçülür (λ = c / f).${more}${real}`);
    } else {
      const bs=new Set(this.recs.map(r=>ISIK.bandOf(r.f,s)));
      const fs=this.recs.map(r=>r.f), mn=Math.min(...fs), mx=Math.max(...fs);
      const cl = bs.size===1 ? `Ritmini neredeyse aynı tuttun (${fmt(mn,1)}–${fmt(mx,1)} Hz), bu yüzden ışığın rengi değişmedi.` :
        `Ritmin de değişti (${fmt(mn,1)}–${fmt(mx,1)} Hz), bu yüzden renk de biraz kaydı. Bir dahaki sefere ritmini sabit tutmayı dene.`;
      const so=[...this.recs].sort((a,b)=>a.A-b.A), r0=so[0], r2=so[2];
      const kat = `Genlik ${fmt(r2.A/r0.A,1)} katına çıkınca parlaklık ${fmt(ISIK.bright(r2.A)/Math.max(0.1,ISIK.bright(r0.A)),1)} katına çıktı.`;
      this.result(3, `${list}<br><br>Genlik arttıkça ışık <b>parladı</b>. ${cl} Dalganın genliği ışığın <b>şiddetini</b> (parlaklığını, taşıdığı enerjiyi) belirler; rengini ise frekansı. Işık şiddeti genliğin <b>karesiyle</b> orantılıdır: ${kat} (Grafikte “parlaklık – A²” düz bir doğru verir.)${ISIK.bright(r2.A)>=99?'<br><small>6 cm ve üstü genlikte panel en parlak hâlindedir.</small>':''}`);
    }
  },
  finishTarget(){
    if(!this.holdV.length) return;
    const hv=this.holdV.slice(Math.floor(this.holdV.length*0.4)), n=hv.length;
    const mf=hv.reduce((a,v)=>a+v.f,0)/n, mA=hv.reduce((a,v)=>a+v.A,0)/n;
    const t=this.target, s=this.s;
    const eB = t.b!=null ? this.colorErr(mf, t.b) : 0;
    const eI = t.A!=null ? Math.abs(ISIK.bright(mA)-ISIK.bright(t.A))/ISIK.bright(t.A) : 0;
    this.solved=true; this.chime(); this.trials.push({f:mf, A:mA, lvl:this.level, s});
    const L=this.level, pct=e=>'%'+fmt(e*100,1), o=ISIK.of(mf,s);
    const sB = t.b!=null ? (eB<=1 ? ERRB4(eB) : 1) : 3, sI = t.A!=null ? Math.max(1, ERRI4(eI)) : 3;
    if(L===3){ const [a,c]=ISIK.bandRange(t.b,s);
      return this.result(sB, `Hedef renk <b>${ISIK.names[t.b]}</b>; senin ışığın ortalama <b>${ISIK.name(o.band)}</b>${o.lam?` (λ ≈ ${Math.round(o.lam)} nm, ν ≈ ${fmt(o.nu/100,2)}×10¹⁴ Hz)`:''}, salınım ${fmt(mf,2)} Hz.<br><small>Oyun ölçeğinde ${ISIK.names[t.b]} ışık için ${fmt(a,1)}–${fmt(c,1)} Hz arasında sallamak gerekir. Yıldızlar, bu aralığın ortasına ne kadar yakın kaldığına göre verilir. Daha hızlı salınım = daha büyük frekans = tayfta mora doğru.</small>`); }
    if(L===4) return this.result(sI, `Hedef parlaklık <b>%${this.tI()}</b>, senin ışığın ortalama <b>%${Math.round(ISIK.bright(mA))}</b> (genlik ${fmt(mA,1)} cm). Hata: ${pct(eI)}<br><small>Gerekli genlik: A = 6 cm × √(${this.tI()}/100) ≈ ${fmt(t.A,1)} cm. Genlik, salınımın denge noktasından en uç noktaya uzaklığıdır (iki uç arası 2A). Parlaklık genliğin karesiyle arttığı için genliği 2 katına çıkarmak parlaklığı 4 katına çıkarır.</small>`);
    this.result(Math.min(sB,sI), `Gizemli ışık: <b>${ISIK.names[t.b]}, parlaklık %${this.tI()}</b> (salınım ${fmt(ISIK.bandCenter(t.b,s),1)} Hz civarı, genlik ${fmt(t.A,1)} cm).<br>Senin ışığın: <b>${ISIK.name(o.band)}, parlaklık %${Math.round(ISIK.bright(mA))}</b> (${fmt(mf,1)} Hz, ${fmt(mA,1)} cm).<br><small>Rengi ritmin (frekans), parlaklığı salınımının genişliği (genlik) belirledi. İkisi birbirinden bağımsızdır: parlak kırmızı da olur, sönük mavi de.</small>`);
  },
  result(stars, html){
    const L=this.level; Store.setStars(4, L, stars); this.buildChips();
    const st=[1,2,3].map(i=>`<span class="${i<=stars?'':'off'}">★</span>`).join('');
    const pass=stars>0, last=L===5;
    if(this.full){ this.full=false; $('#full4').classList.remove('show'); }
    $('#resIn4').innerHTML=`<h3>${pass?'Tebrikler!':'Biraz daha yaklaş!'}</h3><div class="stars">${st}</div><p>${html}</p>
      <div class="btns"><button class="btn ghost" id="rAgain4">Tekrar dene</button>
      ${pass&&!last?'<button class="btn" id="rNext4">Sonraki seviye ›</button>':''}
      ${pass&&last?'<button class="btn" id="rMap4">Haritaya dön</button>':''}</div>`;
    $('#resSheet4').classList.add('show'); Finale.note('#resIn4');
    const close=()=>$('#resSheet4').classList.remove('show');
    $('#rAgain4').onclick=()=>{ close(); L<=2 ? this.setLevel(L) : this.newTarget(); };
    if($('#rNext4')) $('#rNext4').onclick=()=>{ close(); this.setLevel(L+1); };
    if($('#rMap4')) $('#rMap4').onclick=()=>{ close(); show('map'); };
  },
  cur(){ return ISIK.of(this.f, this.s); },
  hud(){
    const ok=this.ok, o=this.cur();
    $('#fv4').textContent = ok ? fmt(this.f,1)+' Hz' : '–';
    $('#Av4').textContent = ok ? fmt(this.A,1)+' cm' : '–';
    $('#rv4').textContent = ok ? ISIK.name(o.band) : '–';
    $('#pv4').textContent = ok ? '%'+Math.round(ISIK.bright(this.A)) : '–';
  },
  orient(now){
    const o=$('#orient4'); let txt, bad=false;
    if(this.manualMode(now)) txt = this.manual ? '🎚 kaydırıcı modu' : '📱 sensör yok · kaydırıcı modu';
    else if(!this.hasSensor(now)) txt='📱 sensör bekleniyor';
    else if(this.ok) txt='📳 salınım algılandı ✓';
    else { txt='📳 sağa-sola salla'; bad=true; }
    if(o.textContent!==txt) o.textContent=txt;
    o.classList.toggle('bad', bad);
  },
  /* tam ekran ışık katmanı */
  fullUpd(){
    if(!this.full) return;
    const o=this.cur(), el=$('#full4');
    el.style.background = this.ok && o.lam ? ISIK.css(o.lam, ISIK.glow(this.A)) : '#000';
    const tx = !this.ok ? 'salla…' : o.lam ? `${ISIK.name(o.band)} · %${Math.round(ISIK.bright(this.A))}` : `${ISIK.name(o.band)}: göz göremez`;
    const ft=$('#full4t'); if(ft.textContent!==tx) ft.textContent=tx;
  },

  /* ----- çizim ----- */
  rr(c,x,y,w,h,r){ c.beginPath(); c.moveTo(x+r,y); c.arcTo(x+w,y,x+w,y+h,r); c.arcTo(x+w,y+h,x,y+h,r); c.arcTo(x,y+h,x,y,r); c.arcTo(x,y,x+w,y,r); c.closePath(); },
  hint(){
    const t=this.target, L=this.level;
    if(L<=2){
      if(!this.ok) return {s:this.manualMode(performance.now()/1000)?'Kaydırıcılarla f ve A seç':'Telefonu sağa-sola salla', c:'#4a5366'};
      return {s:L===1?'Ritmini 2 saniye düzenli tut…':'Genliği 2 saniye sabit tut…', c:'#16723a'};
    }
    if(this.solved) return {s:'Hedefe ulaştın ✓', c:'#16723a'};
    if(!this.ok) return {s:'Salla ve ışığı hedefe getir', c:'#4a5366'};
    const p=[];
    if(t.b!=null && !this.inC){ const [a]=ISIK.bandRange(t.b,this.s);
      p.push(this.f<a ? '⏩ daha hızlı salla (renk mora doğru kaymalı)' : '⏪ daha yavaş salla (renk kırmızıya doğru kaymalı)'); }
    if(t.A!=null && !this.inI) p.push(this.A<t.A ? '↔ daha geniş salla (daha parlak)' : '→← daha dar salla (daha sönük)');
    return p.length ? {s:p.join(' · '), c:'#b3261e'} : {s:'Hedefte! Böyle devam ✓', c:'#16723a'};
  },
  lamp(c, x, y, w, h, lam, A, on, label, dash){
    c.fillStyle='#05070b'; this.rr(c, x, y, w, h, 10); c.fill();
    const ix=x+8, iy=y+8, iw=w-16, ih=h-34;
    if(on && lam){
      const k=ISIK.glow(A);
      c.save(); c.shadowColor=ISIK.css(lam, 1, 0.9*k); c.shadowBlur=30*k;
      c.fillStyle=ISIK.css(lam, k); this.rr(c, ix, iy, iw, ih, 6); c.fill(); c.restore();
    } else { c.fillStyle='#0d1118'; this.rr(c, ix, iy, iw, ih, 6); c.fill(); }
    if(dash){ c.strokeStyle='rgba(255,255,255,.55)'; c.setLineDash([5,4]); c.lineWidth=1.5; this.rr(c, ix-3, iy-3, iw+6, ih+6, 8); c.stroke(); c.setLineDash([]); c.lineWidth=1; }
    c.fillStyle='#e8ecf4'; c.font='bold 12px system-ui'; c.textAlign='center'; c.textBaseline='middle';
    c.fillText(label, x+w/2, y+h-13);
  },
  draw(dt){
    const c=this.ctx, W=this.W, H=this.Hpx; if(!W || H<120) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    const gr=c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eef1f7'); gr.addColorStop(1,'#ffffff'); c.fillStyle=gr; c.fillRect(0,0,W,H);
    const ok=this.ok, s=this.s, o=this.cur(), L=this.level, t=this.target;
    const topH=Math.max(190, Math.min(250, H*0.46)), lw=Math.max(150, W-146);
    this.ph += 2*Math.PI*0.5*dt;

    // --- ışık paneli (ekranda ışıyan bölge) ---
    const py=32, ph=topH-py-6;
    const curLbl = !ok ? 'ışık yok' : o.lam ? `${ISIK.name(o.band)} · ${Math.round(o.lam)} nm` : `${ISIK.name(o.band)} (görünmez)`;
    if(L===5 && t){
      const hw=(lw-14)/2, tl=(ISIK.lams[t.b]+ISIK.lams[t.b+1])/2;
      this.lamp(c, 8, py, hw, ph, tl, t.A, true, 'hedef lamba', true);
      this.lamp(c, 8+hw+6, py, hw, ph, o.lam, this.A, ok, ok?'senin ışığın':'ışık yok');
    } else this.lamp(c, 8, py, lw-8, ph, o.lam, this.A, ok, curLbl);

    // --- ipucu ---
    let y=topH+6; const hn=this.hint();
    c.font='bold 14px system-ui'; c.fillStyle=hn.c; c.textAlign='center'; c.textBaseline='top';
    let hs=hn.s; while(c.measureText(hs).width>W-16 && hs.length>10) hs=hs.slice(0,-2); if(hs!==hn.s) hs+='…';
    c.fillText(hs, W/2, y); y+=24;
    const bx=12, bw=W-24;

    // --- kayıtlar / hedef göstergeleri ---
    if(L<=2){
      for(let i=0;i<3;i++){ const r=this.recs[i], cx=bx+bw*(i+0.5)/3, ro=r?ISIK.of(r.f,s):null;
        c.fillStyle = r ? (ro.lam ? ISIK.css(ro.lam, Math.max(.35,ISIK.glow(r.A))) : '#333') : '#e3e7ef';
        c.beginPath(); c.arc(cx-40, y+9, 9, 0, 7); c.fill();
        c.fillStyle=r?'#fff':'#8a93a6'; c.font='bold 11px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(i+1, cx-40, y+9);
        c.fillStyle='#1d2433'; c.font='12px system-ui'; c.textAlign='left';
        c.fillText(r ? (L===1?ISIK.name(ro.band):`%${Math.round(ISIK.bright(r.A))}`) : '—', cx-27, y+9); }
      const prog = this.stab.length ? Math.min(1,(performance.now()/1000-this.stabStart)/1.5) : 0;
      c.fillStyle='#e3e7ef'; c.fillRect(bx, y+24, bw, 5); c.fillStyle='#14b04b'; c.fillRect(bx, y+24, bw*prog, 5);
    } else if(t){
      if(L===4){                                   // parlaklık göstergesi
        const gy=y+12, X=v=>bx+Math.min(1,Math.max(0,v/100))*bw, tb=ISIK.bright(t.A);
        c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillText('parlaklık', bx, gy-3);
        const g2=c.createLinearGradient(bx,0,bx+bw,0); g2.addColorStop(0,'#1a1a1a'); g2.addColorStop(1,'#fff6c8');
        c.fillStyle=g2; c.fillRect(bx, gy, bw, 8);
        c.fillStyle='rgba(20,176,75,.45)'; c.fillRect(X(tb*(1-this.tolI)), gy-2, X(tb*(1+this.tolI))-X(tb*(1-this.tolI)), 12);
        c.fillStyle='#14b04b'; c.fillRect(X(tb)-1, gy-4, 2, 16);
        if(ok){ const vx=X(ISIK.bright(this.A)); c.fillStyle='#d23a2f'; c.beginPath(); c.moveTo(vx,gy+9); c.lineTo(vx-6,gy+18); c.lineTo(vx+6,gy+18); c.fill(); }
        c.fillStyle='#6b7385'; c.textBaseline='bottom'; c.textAlign='right'; c.fillText('%100', bx+bw, gy-3);
      }
      if(L===5){ const hw=(bw-14)/2, cl=e=>Math.max(0,1-e);
        [['renk eşleşmesi', this.inC, cl(this.eB/2)],['parlaklık eşleşmesi', this.inI, cl(this.eI/(2*this.tolI))]].forEach(([lab,inn,v],i)=>{ const xx=bx+i*(hw+14);
          c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillText(lab, xx, y+9);
          c.fillStyle='#e3e7ef'; c.fillRect(xx, y+12, hw, 8);
          c.fillStyle = inn ? '#14b04b' : '#e3a008'; if(ok && !this.solved) c.fillRect(xx, y+12, hw*v, 8);
          c.fillStyle='rgba(20,176,75,.5)'; c.fillRect(xx+hw*0.5-1, y+9, 2, 14); }); }
      if(L===3){ c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='center'; c.textBaseline='middle';
        c.fillText('Hedef bandı aşağıdaki tayf şeridinde yeşil çerçeveyle gösteriliyor', W/2, y+12); }
      const p=Math.min(1, this.hold/this.holdNeed);
      c.fillStyle='#e3e7ef'; c.fillRect(bx, y+28, bw, 6); c.fillStyle='#e3a008'; c.fillRect(bx, y+28, bw*(this.solved?1:p), 6);
      c.fillStyle='#4a5366'; c.font='10.5px system-ui'; c.textAlign='right'; c.textBaseline='top';
      c.fillText(`hedefte kal: ${fmt(this.solved?this.holdNeed:this.hold,1)} / ${fmt(this.holdNeed,1)} s`, bx+bw, y+36);
    }
    y += 54;

    // --- tayf şeridi (salınım frekansı ekseni) ---
    const fmax=8*s, sxf=f=>bx+Math.min(1,Math.max(0,f/fmax))*bw, sy0=y+12, sh=16, e=ISIK.edges.map(v=>v*s);
    c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom';
    c.fillText('yavaş ← salınım frekansı → hızlı', bx, sy0-2);
    c.textAlign='right'; c.fillText('ışığın tayfı (oyun ölçeği)', bx+bw, sy0-2);
    c.fillStyle='#2b2f38'; c.fillRect(bx, sy0, sxf(e[0])-bx, sh);
    c.fillStyle='#3a2f4a'; c.fillRect(sxf(e[6]), sy0, bx+bw-sxf(e[6]), sh);
    for(let xx=Math.floor(sxf(e[0])); xx<Math.ceil(sxf(e[6])); xx++){
      const f=(xx-bx)/bw*fmax, oo=ISIK.of(f+1e-6, s); if(!oo.lam) continue;
      c.fillStyle=ISIK.css(oo.lam); c.fillRect(xx, sy0, 1.5, sh); }
    c.fillStyle='rgba(255,255,255,.8)'; c.font='9.5px system-ui'; c.textAlign='center'; c.textBaseline='middle';
    c.fillText('kızılötesi', (bx+sxf(e[0]))/2, sy0+sh/2);
    if(bx+bw-sxf(e[6])>40) c.fillText('morötesi', (sxf(e[6])+bx+bw)/2, sy0+sh/2);
    if(L===3 && t){ const [a,b]=ISIK.bandRange(t.b,s);
      c.strokeStyle='#14b04b'; c.lineWidth=3; c.strokeRect(sxf(a)-1, sy0-3, sxf(b)-sxf(a)+2, sh+6); c.lineWidth=1; }
    c.fillStyle='#6b7385'; c.font='10px system-ui'; c.textBaseline='top'; c.textAlign='center';
    for(let f=0; f<=fmax+1e-9; f+=1){ const xx=sxf(f); c.fillRect(xx, sy0+sh, 1, 3); c.fillText(fmt(f,0), xx, sy0+sh+4); }
    c.textAlign='right'; c.fillText('Hz', bx+bw, sy0+sh+14);
    if(ok){ const vx=sxf(this.f); c.fillStyle='#1d2433'; c.beginPath(); c.moveTo(vx, sy0-1); c.lineTo(vx-6, sy0-9); c.lineTo(vx+6, sy0-9); c.fill();
      c.fillRect(vx-1, sy0, 2, sh); }
    y = sy0+sh+30;

    // --- ışık dalgası (elektrik alanı) ---
    const oy=y, oh=H-oy-20, ox=8, ow=W-16; if(oh>=60){
      c.fillStyle='#0b0f18'; this.rr(c, ox, oy, ow, oh, 10); c.fill();
      const mid=oy+oh/2, amax=oh/2-16;
      c.strokeStyle='rgba(255,255,255,.18)'; c.beginPath(); c.moveTo(ox+6,mid); c.lineTo(ox+ow-6,mid); c.stroke();
      c.fillStyle='rgba(220,228,240,.85)'; c.font='10.5px system-ui'; c.textAlign='left'; c.textBaseline='top';
      c.fillText('Işık dalgası (elektrik alanı)', ox+8, oy+5);
      c.textAlign='right'; c.fillText('dalga boyları ölçekli büyütüldü', ox+ow-8, oy+5);
      const px700=(ow-16)/3.2;                         // 700 nm ekranda bu kadar piksel
      const wave=(lam, A, col, dash)=>{
        const amp=Math.min(1, Math.max(0,A)/ISIK.AMAX)*amax, wl=px700*lam/700;
        c.strokeStyle=col; c.lineWidth=2.2; c.setLineDash(dash||[]);
        c.beginPath(); for(let xx=0; xx<=ow-16; xx+=1.5){ const yy=mid-amp*Math.sin(2*Math.PI*xx/wl - this.ph*2*Math.PI);
          xx?c.lineTo(ox+8+xx,yy):c.moveTo(ox+8+xx,yy); } c.stroke(); c.setLineDash([]); c.lineWidth=1; };
      if(L>=3 && t){
        const tl = t.b!=null ? (ISIK.lams[t.b]+ISIK.lams[t.b+1])/2 : (ok&&o.lam?o.lam:560);
        wave(tl, t.A!=null?t.A:(ok?this.A:3), 'rgba(255,255,255,.55)', [6,5]); }
      if(ok && o.lam){
        wave(o.lam, this.A, ISIK.css(o.lam));
        // dalga boyu oku
        const wl=px700*o.lam/700, x0=ox+8+((this.ph%1)*wl+wl/4)%wl, ay=oy+oh-26;
        if(x0+wl<ox+ow-8){ c.strokeStyle='#cfd6e4'; c.fillStyle='#cfd6e4'; c.beginPath(); c.moveTo(x0,ay); c.lineTo(x0+wl,ay); c.stroke();
          [[x0,1],[x0+wl,-1]].forEach(([xx,d])=>{ c.beginPath(); c.moveTo(xx,ay); c.lineTo(xx+6*d,ay-3); c.lineTo(xx+6*d,ay+3); c.fill(); });
          c.font='10.5px system-ui'; c.textAlign='center'; c.textBaseline='bottom'; c.fillText(`λ ≈ ${Math.round(o.lam)} nm · ν ≈ ${fmt(o.nu/100,2)}×10¹⁴ Hz`, Math.min(ox+ow-90, Math.max(ox+90, x0+wl/2)), ay-3); }
      } else if(ok){ c.fillStyle='#cfd6e4'; c.font='12px system-ui'; c.textAlign='center'; c.textBaseline='middle';
        c.fillText(o.band<0 ? 'kızılötesi: dalga var ama gözümüz göremez' : 'morötesi: dalga var ama gözümüz göremez', W/2, mid); }
      c.font='10.5px system-ui'; c.textAlign='left'; c.textBaseline='bottom';
      c.fillStyle='rgba(220,228,240,.85)'; c.fillText('— senin ışığın', ox+8, oy+oh-4);
      if(L>=3){ c.fillStyle='rgba(255,255,255,.6)'; c.fillText('- - hedef', ox+98, oy+oh-4); }
    }
    c.fillStyle='#4a5366'; c.font='10.5px system-ui'; c.textAlign='center'; c.textBaseline='bottom';
    c.fillText(s===1 ? 'Oyun ölçeği: 2 Hz → kırmızı, 4 Hz → turuncu · parlaklık = (A/6 cm)²' : 'Kolay ölçek: 1,4 Hz → kırmızı, 2,8 Hz → turuncu, 4,5 Hz → mor · parlaklık = (A/6 cm)²', W/2, H-3);
  },

  /* ----- grafik + tablo ----- */
  renderTable(){
    $('#tbody4').innerHTML=this.trials.map((r,i)=>{ const o=ISIK.of(r.f,r.s||this.s);
      return `<tr><td>${i+1}</td><td>${fmt(r.f,2)}</td><td>${fmt(r.A,1)}</td><td>${ISIK.name(o.band)}</td><td>${o.lam?Math.round(o.lam):'–'}</td><td>%${Math.round(ISIK.bright(r.A))}</td><td>${r.lvl}</td></tr>`; }).join('')
      || '<tr><td colspan="7" style="text-align:center;color:#888">Henüz ölçüm yok</td></tr>';
  },
  drawGraph(){
    const cv=$('#gcv4'), r=cv.getBoundingClientRect(), d=this.dpr; if(!r.width) return; cv.width=r.width*d; cv.height=r.height*d;
    const c=cv.getContext('2d'); c.setTransform(d,0,0,d,0,0); const W=r.width,H=r.height; c.clearRect(0,0,W,H);
    const m=this.gmode, s=this.s, nf=m==='nf', a2=m==='pA2';
    const pts=this.trials.filter(p=>(p.s||s)===s).map(p=>{ const o=ISIK.of(p.f,s); return {x:nf?p.f:(a2?p.A*p.A:p.A), y:nf?o.nu:ISIK.bright(p.A), lvl:p.lvl, lam:o.lam}; }).filter(p=>p.y!=null);
    const xmax = nf ? 8*s : a2 ? Math.max(40, ...pts.map(p=>p.x))*1.05 : Math.max(8, ...pts.map(p=>p.x))*1.05;
    const ymin = nf ? 350 : 0, ymax = nf ? 820 : 105;
    const Lm=46,R=10,T=12,B=34,pw=W-Lm-R,ph=H-T-B, sx=x=>Lm+Math.min(x,xmax)/xmax*pw, sy=y=>T+ph-(Math.min(Math.max(y,ymin),ymax)-ymin)/(ymax-ymin)*ph;
    c.font='11px system-ui'; c.fillStyle='#556';
    const xs=G.niceStep(xmax/6), ys=nf?100:20;
    if(nf){ const e=ISIK.edges.map(v=>v*s);       // görünür bölge arka planı
      for(let i=0;i<6;i++){ const lm=(ISIK.lams[i]+ISIK.lams[i+1])/2; c.fillStyle=ISIK.css(lm,1,0.13); c.fillRect(sx(e[i]),T,sx(e[i+1])-sx(e[i]),ph); } c.fillStyle='#556'; }
    c.textAlign='center'; c.textBaseline='top';
    for(let x=0;x<=xmax+1e-9;x+=xs){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(sx(x),T); c.lineTo(sx(x),T+ph); c.stroke(); c.fillText(fmt(x,xs<1?1:0),sx(x),T+ph+4); }
    c.textAlign='right'; c.textBaseline='middle';
    for(let y=Math.ceil(ymin/ys)*ys;y<=ymax;y+=ys){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(Lm,sy(y)); c.lineTo(Lm+pw,sy(y)); c.stroke(); c.fillText(fmt(y,0),Lm-5,sy(y)); }
    c.strokeStyle='#556'; c.strokeRect(Lm,T,pw,ph);
    c.textAlign='center'; c.textBaseline='bottom'; c.fillText(nf?'salınım frekansı f (Hz)':a2?'genliğin karesi A² (cm²)':'salınım genliği A (cm)',Lm+pw/2,H-1);
    c.save(); c.translate(11,T+ph/2); c.rotate(-Math.PI/2); c.textBaseline='middle'; c.fillText(nf?'ışığın frekansı (×10¹² Hz)':'parlaklık (%)',0,0); c.restore();
    // oyun ölçeği eğrisi
    c.strokeStyle='#3f6fb5'; c.lineWidth=2; c.beginPath(); let st=false;
    for(let i=0;i<=200;i++){ const x=xmax*i/200; let y;
      if(nf){ const o=ISIK.of(x,s); if(!o.nu){ st=false; continue; } y=o.nu; }
      else y = a2 ? ISIK.bright(Math.sqrt(x)) : ISIK.bright(x);
      st ? c.lineTo(sx(x),sy(y)) : c.moveTo(sx(x),sy(y)); st=true; }
    c.stroke(); c.lineWidth=1;
    c.fillStyle='#3f6fb5'; c.textAlign='left'; c.textBaseline='top'; c.font='12px system-ui';
    c.fillText(nf?'görünür tayf: kırmızı → mor (oyun ölçeği)':a2?'parlaklık ∝ A²: doğru':'parlaklık = (A/6)² × %100', Lm+6, T+4);
    pts.forEach(p=>{ c.fillStyle=LEVEL_COLORS[p.lvl-1]; c.beginPath(); c.arc(sx(p.x),sy(p.y),4.5,0,7); c.fill(); });
    if(!pts.length){ c.fillStyle='#999'; c.textAlign='center'; c.textBaseline='middle'; c.fillText('Kayıt yaptıkça noktalar burada belirecek', Lm+pw/2, T+ph/2); }
  }
};

G.init();
G2.init();
G3.init();

/* =====================================================================
   OYUN 5 – ÇEMBERSEL HAREKET VE BASİT HARMONİK HAREKET
   Öğrenci telefonu avucunda tutar, kolunu düz tutarak omzu çevresinde
   (yatay ya da düşey düzlemde) döndürür. Telefon kolla birlikte döndüğü için
   jiroskobun ölçtüğü açısal hız kolun açısal hızıdır:
       ω = |rotationRate|  (rad/s)      T = 2π / ω      f = ω / 2π
       v = ω·r                          a = ω²·r = v² / r   (r: omuz–telefon)
   İvmeölçerin yerçekimsiz ölçümü |a| karşılaştırma için gösterilir.
   Seviye 4–5: noktanın yatay çap üzerindeki izdüşümü (gölge)
       x = r·cos θ,   v_x = −ω·r·sin θ,   a_x = −ω²·r·cos θ  → basit harmonik hareket
       v_max = ω·r (denge noktasında),  a_max = ω²·r (uçlarda)
   ===================================================================== */
const LEVELS5 = [
  {t:'Keşif: çembersel hareket ve çizgisel hız', d:g=>`Telefonu avucunda sıkıca tut, kolunu dirsekten bükmeden ${g.plane==='h'?'<b>yere paralel (yatay)</b>':'<b>düşey</b>'} düzlemde döndür; ekrandaki nokta senin telefonun. Yavaş, orta ve hızlı <b>3 farklı ritim</b> dene. Her ritmi yaklaşık <b>2 saniye düzenli</b> sürdür, oyun kendisi kaydeder. Kolunun uzunluğunu (omuzdan telefonun ortasına) aşağıya <b>r</b> olarak yaz.`},
  {t:'Keşif: merkezcil ivme', d:g=>`Hızın büyüklüğü sabit kalsa bile yönü her an değişiyor; öyleyse bir ivme var! Kolunu <b>3 farklı hızda</b> döndür ve merkeze doğru olan <b>mor ivme okunu</b> izle. Açısal hız 2 katına çıkınca ivme kaç katına çıkıyor? Her hızı yaklaşık <b>2 saniye</b> düzenli koru.`},
  {t:'Hedef çizgisel hız', d:g=>`Hedefteki çizgisel hızı tutturacak kadar hızlı döndür ve <b>${fmt(g.holdNeed,g.holdNeed%1?1:0)} saniye</b> koru. Önce gereken açısal hızı ve periyodu hesapla: ω = v / r, T = 2π / ω.`},
  {t:'Harmonik hareket: izdüşüm', d:g=>`Çemberin altındaki çizgide noktanın <b>gölgesi</b> (izdüşümü) hareket edecek. Önce gölgenin nasıl hareket edeceğini <b>tahmin et</b>. Sonra kolunu hep aynı yönde, düzenli döndürerek <b>3 tam tur</b> at ve gölgeyi izle.`},
  {t:'Harmonik hareket: hız ve ivme tahmini', d:g=>`Gölgenin hızı ve ivmesi nerede en büyük, nerede sıfır? Önce <b>tahmin et</b>. Sonra kolunu düzenli döndür; oyun açısal hızını ölçecek ve gölgenin <b>en büyük hızını</b> ve <b>en büyük ivmesini</b> tahmin etmeni isteyecek. Sonunda tahminlerini gerçek değerlerle karşılaştıracaksın.`},
];
const ERR5 = e => e<=0.04?3 : e<=0.08?2 : 1;
/* tahmin soruları: [soru, seçenekler, doğru indeks, açıklama] */
const Q5 = {
  l4a:[
    ['Telefon çemberde düzgün dönerken gölgesi (yatay çizgideki izdüşümü) nasıl hareket eder?',
     ['Sabit hızla bir uçtan öbür uca gidip gelir','Ortada en hızlıdır; uçlara yaklaştıkça yavaşlar ve uçta bir an durur','Uçlarda en hızlıdır; ortada yavaşlar'],1,
     'Gölge ortadan geçerken telefon tam yatay yönde gider, hızın tamamı gölgeye geçer. Uçlarda telefon dik yönde gider, gölge bir an durur.'],
    ['Gölgenin konum–zaman (x–t) grafiği nasıl görünür?',
     ['Düz çizgilerden oluşan zikzak (üçgen dalga)','Yumuşak, dalgalı bir eğri (sinüs eğrisi)','Sürekli yükselen düz bir çizgi'],1,
     'x = r·cos(ωt): gölgenin konumu zamanla sinüs (kosinüs) eğrisi çizer.'],
  ],
  l4b:[
    ['Gölge bir gidiş-dönüşü ne kadar sürede tamamlar?',
     ['Bir turun yarısı kadar','Bir tur kadar: gölgenin periyodu dönmenin periyoduna eşit','İki tur kadar'],1,
     'Telefon bir tur attığında gölge bir tam salınım yapar; periyotlar ve frekanslar eşittir.'],
    ['Gölgenin genliği (ortadan uca uzaklığı) neye eşittir?',
     ['Kol uzunluğu r','2r (çemberin çapı)','r / 2'],0,
     'Gölge −r ile +r arasında gider; genlik yarıçapa eşittir, iki uç arası 2r’dir.'],
  ],
  l5:[
    ['Gölgenin hızı nerede en büyüktür?',
     ['Uçlarda','Ortada (denge noktasında)','Her yerde aynıdır'],1,
     'Hız denge noktasında en büyüktür (v_max = ω·r); uçlarda sıfırdır.'],
    ['Gölgenin ivmesi nerede en büyüktür?',
     ['Uçlarda','Ortada (denge noktasında)','Her yerde aynıdır'],0,
     'İvme uçlarda en büyüktür (a_max = ω²·r); denge noktasından geçerken sıfırdır.'],
    ['Gölgenin ivmesinin yönü nedir?',
     ['Her zaman hareket yönündedir','Her zaman denge noktasına (ortaya) doğrudur','Her zaman sağa doğrudur'],1,
     'a = −ω²·x: ivme konumla zıt yönlüdür, hep denge noktasına doğrudur. Bu, merkezcil ivmenin izdüşümüdür.'],
  ],
};

const G5 = {
  cv:null, ctx:null, W:0, Hpx:0, dpr:1,
  r:0.65, plane:'h', holdNeed:2, tol:0.12, fLim:1.5, arrows:true,
  rate:null, gyroT:-99, acc:null, accT:-99, u:null, ws:0, wsign:0, aM:0, aMok:false,
  shownAt:0, manual:false, manShown:null, autoToast:false, safeShown:false,
  w:0, ok:false, th:0, turns:0, dir:0, lastNow:0, buf:[], lastWarn:0,
  level:1, recs:[], trials:[], target:null, solved:false, hold:0, holdV:[], grace:0, err:0, inB:false,
  stab:[], stabStart:0, stage:'', ans:{}, spinTurns:0, w0:0, pred:null, simT:0, showT:0, resShown:false, gmode:'vw',

  init(){
    this.cv=$('#cv5'); this.ctx=this.cv.getContext('2d');
    new ResizeObserver(()=>this.resize()).observe($('#stageWrap5'));
    window.addEventListener('devicemotion', e=>this.motion(e));
    this.bind(); this.setLevel(1);
    requestAnimationFrame(t=>this.loop(t));
  },
  active(){ return $('#game5').classList.contains('active'); },
  onShow(){ this.resize(); this.buildChips(); G.keepAwake(); this.shownAt=performance.now()/1000; this.autoToast=false;
    if(!this.safeShown) $('#safe5').classList.add('show'); },
  resize(){ const r=$('#stageWrap5').getBoundingClientRect(); if(!r.width) return;
    this.dpr=Math.min(devicePixelRatio||1,3); this.cv.width=r.width*this.dpr; this.cv.height=r.height*this.dpr; this.W=r.width; this.Hpx=r.height; },

  /* ----- sensör ----- */
  motion(e){
    if(!this.active()) return;
    const now=performance.now()/1000, rr=e.rotationRate;
    if(rr && (rr.alpha!=null || rr.beta!=null || rr.gamma!=null)){
      const D=Math.PI/180;                         // tarayıcılar derece/saniye verir
      this.rate=[(rr.beta||0)*D, (rr.gamma||0)*D, (rr.alpha||0)*D]; this.gyroT=now;
    }
    const a=e.acceleration;
    if(a && a.x!=null){ this.acc=[a.x, a.y||0, a.z||0]; this.accT=now; }
  },
  hasSensor(now){ return now-this.gyroT < 1; },
  manualMode(now){ return this.manual || (!this.hasSensor(now) && now-this.shownAt > 1.5 && !$('#safe5').classList.contains('show')); },
  chime(){ G3.audioInit(); G3.chime(); },

  /* ----- arayüz ----- */
  bind(){
    $('#g5Back').onclick=()=>show('map');
    $('#safeOk5').onclick=()=>{ this.safeShown=true; $('#safe5').classList.remove('show'); this.shownAt=performance.now()/1000; };
    $('#safeMan5').onclick=()=>{ this.safeShown=true; this.manual=true; $('#man5').checked=true; $('#safe5').classList.remove('show'); };
    $('#man5').onchange=e=>{ this.manual=e.target.checked; this.resetRun(); };
    const sl=()=>{ $('#wsl5v').textContent=fmt(parseNum($('#wsl5').value),1)+' rad/s'; };
    $('#wsl5').oninput=sl; sl();
    $('#r5').addEventListener('change', e=>{ let v=parseNum(e.target.value); if(!(v>0)) v=0.65; v=Math.min(1.2, Math.max(0.2, v));
      e.target.value=v; this.r=v; if(this.level===3) this.newTarget(); else this.renderTask(); });
    $('#pl5').onchange=e=>{ this.plane=e.target.value; this.renderTask(); };
    $('#actBtn5').onclick=()=>this.action();
    $('#graphBtn5').onclick=()=>{ this.renderTable(); $('#graphSheet5').classList.add('show'); this.drawGraph(); };
    $('#setBtn5').onclick=()=>$('#setSheet5').classList.add('show');
    $('#clrBtn5').onclick=()=>{ this.trials=[]; this.renderTable(); this.drawGraph(); };
    $('#hold5').onchange=e=>{ this.holdNeed=+e.target.value; this.resetHold(); this.renderTask(); };
    $('#lim5').onchange=e=>{ this.fLim=+e.target.value; if(this.level===3) this.newTarget(); };
    $('#arr5').onchange=e=>{ this.arrows=e.target.checked; };
    $('#gmode5').querySelectorAll('button').forEach(b=>b.onclick=()=>{
      $('#gmode5').querySelectorAll('button').forEach(x=>x.classList.toggle('on', x===b)); this.gmode=b.dataset.m; this.drawGraph(); });
  },
  buildChips(){
    const c=$('#chips5'); c.innerHTML='';
    for(let l=1;l<=5;l++){
      const b=document.createElement('button'); b.className='chip'; b.style.background=LEVEL_COLORS[l-1];
      const s=Store.stars(5,l); if(s) b.classList.add('done'); if(l===this.level) b.classList.add('on');
      b.innerHTML=(Store.unlocked(5,l)?l:'🔒')+(s?`<span class="st">${'★'.repeat(s)}</span>`:'');
      b.onclick=()=>{ if(!Store.unlocked(5,l)) return toast('Önce bir önceki seviyeyi geç.'); this.setLevel(l); };
      c.appendChild(b);
    }
  },
  setLevel(l){
    this.level=l; this.recs=[]; this.target=null; this.solved=false; this.ans={}; this.pred=null; this.w0=0; this.resShown=false;
    this.stage = l>=4 ? 'ask' : '';
    this.resetRun();
    const h=l>=4; $('#vb5').style.display=h?'none':''; $('#ab5').style.display=h?'none':'';
    if(l===3) this.newTarget(); else this.renderTask();
    this.buildChips();
    if(l>=4 && this.active() && this.safeShown) setTimeout(()=>this.openQuiz(l===4?'l4a':'l5'), 350);
  },
  resetRun(){ this.stab=[]; this.stabStart=0; this.turns=0; this.spinTurns=0; this.dir=0; this.buf=[]; this.resetHold(); },
  resetHold(){ this.hold=0; this.holdV=[]; this.grace=0; },
  action(){
    const L=this.level, st=this.stage;
    if(L<=3){ this.resetRun(); toast('Sayaç ve ölçüm sıfırlandı.'); return; }
    if(st==='ask') return this.openQuiz(L===4?'l4a':'l5');
    if(st==='q2') return this.openQuiz('l4b');
    if(st==='num') return this.openNum();
    this.setLevel(L);                                   // spin / show: baştan
  },
  actLabel(){
    const L=this.level, st=this.stage;
    const s = L<=3 ? '↺ SIFIRLA' : st==='ask' ? '❓ TAHMİN ET' : st==='q2' ? '❓ SORULAR' : st==='num' ? '✏️ TAHMİN GİR' : '↺ BAŞTAN';
    const b=$('#actBtn5'); if(b.textContent!==s) b.textContent=s;
  },
  newTarget(){
    const pick=a=>a[Math.floor(Math.random()*a.length)], r=this.r, wmax=2*Math.PI*Math.min(this.fLim,1.3);
    const cand=[];
    // Yalnız çizgisel hız hedefi; periyot 2–5 s olacak şekilde, kol uzunluğuna göre (her r için aynı zorluk)
    const vLo=2*Math.PI*r/5, vHi=2*Math.PI*r/2;
    for(let k=Math.ceil(vLo*10-1e-9); k<=Math.floor(vHi*10+1e-9); k++){ const v=k/10, w=v/r; if(w<=wmax) cand.push({k:'v', val:v}); }
    if(!cand.length) cand.push({k:'v', val:Math.max(0.1, Math.round(2*Math.PI*r/3*10)/10)});
    const old=this.target;
    for(let i=0;i<12;i++){ this.target=pick(cand); if(!old || old.k!==this.target.k || old.val!==this.target.val) break; }
    this.solved=false; this.resetHold(); this.renderTask();
  },
  renderTask(){
    const L=this.level, Lv=LEVELS5[L-1], t=this.target; let h=`<b>Seviye ${L} – ${Lv.t}.</b> ${Lv.d(this)}`;
    if(L===3 && t) h+=`<div class="row">🎯 Hedef: <b style="font-size:17px">${t.k==='v'?`v = ${fmt(t.val,1)} m/s`:`a = ${fmt(t.val,0)} m/s²`}</b> <span style="color:#6b7385">(r = ${fmt(this.r,2)} m)</span> <button class="btn ghost mini" id="nt5">Yeni hedef</button></div>`;
    if(L>=4){
      const st=this.stage;
      const msg = st==='ask' ? 'Adım 1: tahminlerini yap.' :
        st==='spin' ? (L===4 ? 'Adım 2: hep aynı yönde düzenli döndür, 3 tam tur at.' : 'Adım 2: kolunu düzenli döndür; oyun ω’yı ölçecek.') :
        st==='q2' ? 'Adım 3: gördüklerine göre iki soruyu yanıtla.' :
        st==='num' ? `Adım 3: ω = ${fmt(this.w0,2)} rad/s ölçüldü. Gölgenin en büyük hızını ve ivmesini tahmin et.` :
        st==='show' ? 'Adım 4: gölgenin hızını ve ivmesini izle, tahminlerinle karşılaştır.' : '';
      const bt = st==='ask' ? `<button class="btn mini" id="qz5">Tahmin et</button>` : st==='q2' ? `<button class="btn mini" id="qz5">Soruları aç</button>` : st==='num' ? `<button class="btn mini" id="qz5">Tahmin gir</button>` : '';
      h+=`<div class="row"><b>${msg}</b> ${bt}</div>`;
    }
    $('#task5').innerHTML=h;
    const n=$('#nt5'); if(n) n.onclick=()=>this.newTarget();
    const q=$('#qz5'); if(q) q.onclick=()=>this.action();
    this.actLabel();
  },

  /* ----- tahmin pencereleri ----- */
  openQuiz(key){
    const qs=Q5[key]; this.ans[key]=this.ans[key]||[];
    const A=this.ans[key];
    const head = key==='l4b' ? 'Gözlemine göre yanıtla' : 'Tahminin ne?';
    let h=`<h3>${head}</h3>`;
    qs.forEach((q,i)=>{ h+=`<div class="qz"><div class="qt">${i+1}. ${q[0]}</div>`+
      q[1].map((o,j)=>`<button class="opt${A[i]===j?' on':''}" data-q="${i}" data-o="${j}">${'ABC'[j]}) ${o}</button>`).join('')+`</div>`; });
    h+=`<div class="res"><div class="btns"><button class="btn ghost" data-close>Vazgeç</button><button class="btn" id="qOk5">${key==='l4b'?'Yanıtla':'Tahminimi kaydet'}</button></div></div>`;
    const box=$('#quizIn5'); box.innerHTML=h;
    box.querySelectorAll('.opt').forEach(b=>b.onclick=()=>{ const i=+b.dataset.q, j=+b.dataset.o; A[i]=j;
      box.querySelectorAll(`.opt[data-q="${i}"]`).forEach(x=>x.classList.toggle('on', +x.dataset.o===j)); });
    box.querySelector('[data-close]').onclick=()=>$('#quizSheet5').classList.remove('show');
    $('#qOk5').onclick=()=>{
      if(qs.some((q,i)=>A[i]==null)) return toast('Her soruya bir yanıt seç.');
      $('#quizSheet5').classList.remove('show');
      if(key==='l4b') return this.finishL4();
      this.stage='spin'; this.resetRun(); this.renderTask();
      toast(this.level===4 ? 'Tahminin kaydedildi. Şimdi 3 tam tur döndür!' : 'Tahminin kaydedildi. Şimdi düzenli döndür!', 2600);
    };
    $('#quizSheet5').classList.add('show');
  },
  openNum(){
    const w=this.w0, r=this.r, p=this.pred||{};
    const box=$('#quizIn5');
    box.innerHTML=`<h3>Sayısal tahmin</h3>
      <p style="font-size:14px;line-height:1.4;margin:4px 0 8px">Ölçülen açısal hız <b>ω = ${fmt(w,2)} rad/s</b> (T = ${fmt(2*Math.PI/w,2)} s), kol uzunluğu <b>r = ${fmt(r,2)} m</b>. Gölge bu dönmenin izdüşümü.</p>
      <div class="qnum">
        <label>Gölgenin en büyük hızı v<sub>max</sub> <span><input type="text" inputmode="decimal" id="pv5" value="${p.v!=null?fmt(p.v,2):''}"> m/s</span></label>
        <label>Gölgenin en büyük ivmesi a<sub>max</sub> <span><input type="text" inputmode="decimal" id="pa5" value="${p.a!=null?fmt(p.a,1):''}"> m/s²</span></label>
      </div>
      <p style="font-size:12.5px;color:#6b7385;line-height:1.4">İpucu: Gölge ortadan geçerken telefon hangi yönde ve hangi hızla gidiyordu? Gölge uçtayken telefonun ivmesi hangi yöndeydi?</p>
      <div class="res"><div class="btns"><button class="btn ghost" data-close>Vazgeç</button><button class="btn" id="nOk5">Tahminimi kaydet</button></div></div>`;
    box.querySelector('[data-close]').onclick=()=>$('#quizSheet5').classList.remove('show');
    $('#nOk5').onclick=()=>{
      const v=parseNum($('#pv5').value), a=parseNum($('#pa5').value);
      if(!(v>=0) || !(a>=0)) return toast('İki tahmini de sayı olarak yaz.');
      this.pred={v, a}; $('#quizSheet5').classList.remove('show');
      this.stage='show'; this.simT=0; this.showT=0; this.buf=[]; this.resShown=false; this.renderTask();
    };
    $('#quizSheet5').classList.add('show');
  },

  /* ----- döngü ----- */
  loop(ms){
    const now=ms/1000, dt=Math.min(0.05, Math.max(0, now-(this.lastNow||now))); this.lastNow=now;
    if(this.active()){
      const t=performance.now()/1000;
      this.measure(t, dt); this.game(t, dt); this.hud(); this.orient(t); this.draw(dt);
    }
    requestAnimationFrame(x=>this.loop(x));
  },
  measure(now, dt){
    const man=this.manualMode(now);
    if(man!==this.manShown){ this.manShown=man; $('#man5row').style.display=man?'':'none';
      if(man && !this.manual && !this.autoToast){ this.autoToast=true; toast('Jiroskop verisi gelmiyor: kaydırıcıyla dene.', 2800); } }
    let sig=0, mag=0, have=false;
    if(man){ mag=parseNum($('#wsl5').value); sig=mag; have=true; }
    else if(this.hasSensor(now) && this.rate){
      const v=this.rate; mag=Math.hypot(v[0],v[1],v[2]); have=true;
      // dönme ekseni (telefona göre sabit): işareti hizalanmış yavaş ortalama
      if(mag>1){ let s=v.map(x=>x/mag);
        if(!this.u) this.u=s.slice();
        else { if(s[0]*this.u[0]+s[1]*this.u[1]+s[2]*this.u[2]<0) s=s.map(x=>-x);
          const k=1-Math.exp(-dt/0.8); for(let i=0;i<3;i++) this.u[i]+=k*(s[i]-this.u[i]);
          const n=Math.hypot(...this.u)||1; this.u=this.u.map(x=>x/n); } }
      sig = this.u ? v[0]*this.u[0]+v[1]*this.u[1]+v[2]*this.u[2] : mag;
    }
    if(have){ const al = man ? 1 : 1-Math.exp(-dt/0.15); this.ws += al*(mag-this.ws); }
    else this.ws=0;
    this.wsign=sig;
    // ivmeölçer (yerçekimsiz) büyüklüğü
    if(!man && now-this.accT<1 && this.acc){ const m=Math.hypot(...this.acc), al=1-Math.exp(-dt/0.3);
      this.aM = this.aMok ? this.aM+al*(m-this.aM) : m; this.aMok=true; } else this.aMok=false;
    this.w=this.ws; this.ok = have && this.w>=0.8;
    // konum açısı ve tur sayacı
    if(have){
      this.th += sig*dt;
      if(Math.abs(sig)>1){ const d=Math.sign(sig);
        if(this.dir && d!==this.dir){ this.spinTurns=0;
          if(this.level===4 && this.stage==='spin' && now-this.lastWarn>2.5){ this.lastWarn=now; toast('Yön değişti: hep aynı yönde döndür.'); } }
        this.dir=d; this.spinTurns += Math.abs(sig)*dt/(2*Math.PI); }
      this.turns += Math.abs(sig)*dt/(2*Math.PI);
    }
    let th=this.th, sg=sig;
    if(this.level===5 && this.stage==='show'){ th=this.w0*this.simT; sg=this.w0; }
    const x=Math.cos(th), sn=Math.sin(th);
    this.buf.push({t:now, v:this.ok?this.v():0, a:this.ok?this.a():0, x:this.r*x, vx:-sg*this.r*sn, ax:-sg*sg*this.r*x, ok:this.ok});
    while(this.buf.length && now-this.buf[0].t>6) this.buf.shift();
  },
  v(){ return this.w*this.r; },
  a(){ return this.w*this.w*this.r; },
  fast(){ return this.ok && this.w/(2*Math.PI) > this.fLim; },
  game(now, dt){
    const L=this.level;
    if(L<=2) return this.explore(now);
    if(L===3) return this.target3(dt);
    if(this.stage==='spin'){
      if(L===4 && this.spinTurns>=3){ this.chime(); this.trials.push(this.rec(4)); this.stage='q2'; this.renderTask(); setTimeout(()=>this.openQuiz('l4b'), 500); }
      if(L===5) this.measureW0(now);
    }
    if(L===5 && this.stage==='show'){
      this.simT+=dt; this.showT+=dt;
      if(!this.resShown && this.showT >= Math.max(3.5, 3*2*Math.PI/this.w0)){ this.resShown=true; this.finishL5(); }
    }
  },
  rec(lvl){ return {w:this.w, r:this.r, v:this.v(), a:this.a(), aM:this.aMok?this.aM:null, lvl, pl:this.plane}; },
  stableW(now, minW){
    if(!this.ok || this.fast() || this.w<minW){ this.stab=[]; this.stabStart=Math.max(this.stabStart, now); return null; }
    if(!this.stab.length && now<this.stabStart) return null;
    if(!this.stab.length) this.stabStart=now;
    this.stab.push({t:now, w:this.w, aM:this.aMok?this.aM:null});
    while(this.stab.length && now-this.stab[0].t>1.5) this.stab.shift();
    if(now-this.stabStart < 1.5) return null;
    const ws=this.stab.map(x=>x.w), mn=Math.min(...ws), mx=Math.max(...ws), me=ws.reduce((a,b)=>a+b,0)/ws.length;
    const lim = this.plane==='v' ? 0.40 : 0.30;
    if((mx-mn)/me > lim) return null;
    const am=this.stab.filter(x=>x.aM!=null).map(x=>x.aM);
    return {w:me, aM: am.length>this.stab.length/2 ? am.reduce((a,b)=>a+b,0)/am.length : null};
  },
  explore(now){
    const s=this.stableW(now, 1.5); if(!s) return;
    const L=this.level;
    if(this.recs.some(r=>Math.abs(r.w-s.w)<0.8)){
      if(now-this.lastWarn>3){ this.lastWarn=now; toast('Bu hızı zaten kaydettin; daha hızlı ya da daha yavaş döndür.'); } return; }
    const r={w:s.w, r:this.r, v:s.w*this.r, a:s.w*s.w*this.r, aM:s.aM, lvl:L, pl:this.plane};
    this.recs.push(r); this.trials.push(r); this.stab=[]; this.stabStart=now+0.8; this.chime();
    const n=this.recs.length;
    toast(L===1 ? `Kayıt ${n}/3: ω = ${fmt(r.w,1)} rad/s, T = ${fmt(2*Math.PI/r.w,2)} s → v = ${fmt(r.v,2)} m/s`
               : `Kayıt ${n}/3: ω = ${fmt(r.w,1)} rad/s → a = ω²r = ${fmt(r.a,1)} m/s²`, 2600);
    if(n===3) setTimeout(()=>this.exploreDone(), 900);
  },
  exploreDone(){
    if(this.recs.length<3) return;
    const L=this.level, so=[...this.recs].sort((a,b)=>a.w-b.w), r0=so[0], r2=so[2];
    const pl = this.plane==='v' ? '<br><small>Düşey düzlemde dönerken yerçekimi de işin içine girer: tepede yavaşlar, altta hızlanırsın. Bu yüzden ω tur boyunca biraz değişir.</small>' : '';
    if(L===1){
      const list=so.map(r=>`ω = ${fmt(r.w,2)} rad/s · T = ${fmt(2*Math.PI/r.w,2)} s → <b>v = ${fmt(r.v,2)} m/s</b>`).join('<br>');
      return this.result(3, `${list}<br><br>Hızlı döndürdükçe bir turun süresi (periyot <b>T</b>) kısaldı, <b>açısal hız ω</b> ve <b>çizgisel hız v</b> büyüdü. Telefon bir turda çemberin çevresi kadar yol alır: 2πr = ${fmt(2*Math.PI*this.r,2)} m. Bu yüzden <b>v = 2πr / T = ω·r</b>. Açısal hız ω = 2π / T, bir saniyede taranan açıdır (radyan/saniye).<br>Kolunun her noktası aynı ω ile döner, ama dirseğin gibi merkeze yakın noktalar küçük çember çizdiği için daha yavaş gider. Hızın büyüklüğü sabit kalsa da <b>yönü</b> her an değişir: yeşil hız oku hep çembere teğettir.${pl}`);
    }
    const kw=r2.w/r0.w, ka=r2.a/r0.a;
    const list=so.map(r=>`ω = ${fmt(r.w,2)} rad/s → <b>a = ω²r = ${fmt(r.a,1)} m/s²</b>${r.aM!=null?` · ivmeölçer ${fmt(r.aM,1)}`:''}`).join('<br>');
    const ms=so.filter(r=>r.aM!=null);
    let cmp='';
    if(ms.length){ const q=ms.reduce((s,r)=>s+r.aM/r.a,0)/ms.length;
      cmp=`<br>İvmeölçerin ölçtüğü değerler, ω²r ile hesaplananların ortalama <b>%${Math.round(q*100)}</b>’i kadar. ${Math.abs(q-1)<=0.2?'Çok iyi bir uyum!':'Fark büyükse r’yi yeniden ölç; ivmeölçer telefonun tam ortasında olmayabilir, kol da tam düz kalmayabilir.'}`; }
    this.result(3, `${list}<br><br>Merkezcil ivme her an çemberin merkezine (omzuna) doğrudur; hızın büyüklüğünü değil <b>yönünü</b> değiştirir. Büyüklüğü <b>a = v² / r = ω²·r</b>. Senin kayıtlarında ω ${fmt(kw,1)} katına çıkınca a ${fmt(ka,1)} katına çıktı (${fmt(kw,1)}² ≈ ${fmt(kw*kw,1)}). Yani açısal hız 2 katına çıkınca merkezcil ivme 4 katına çıkar.${cmp}<br><small>Grafikte “a – ω²” düz bir doğru verir, eğimi r’dir.</small>${pl}`);
  },
  target3(dt){
    if(this.solved || !this.target) return;
    const t=this.target, val = t.k==='v' ? this.v() : this.a();
    this.err=Math.abs(val-t.val)/t.val; this.inB = this.ok && !this.fast() && this.err<=this.tol;
    if(this.inB){ this.hold+=dt; this.grace=0; this.holdV.push({w:this.w, aM:this.aMok?this.aM:null}); }
    else if(this.hold>0){ this.grace+=dt; if(this.grace>0.4) this.resetHold(); }
    if(this.hold>=this.holdNeed) this.finish3();
  },
  finish3(){
    if(!this.holdV.length) return;
    const hv=this.holdV.slice(Math.floor(this.holdV.length*0.4)), mw=hv.reduce((a,v)=>a+v.w,0)/hv.length, r=this.r, t=this.target;
    const val = t.k==='v' ? mw*r : mw*mw*r, e=Math.abs(val-t.val)/t.val;
    const am=hv.filter(v=>v.aM!=null).map(v=>v.aM);
    this.solved=true; this.chime(); this.trials.push({w:mw, r, v:mw*r, a:mw*mw*r, aM:am.length?am.reduce((a,b)=>a+b,0)/am.length:null, lvl:3, pl:this.plane});
    const need = t.k==='v' ? t.val/r : Math.sqrt(t.val/r);
    const how = t.k==='v' ? `ω = v / r = ${fmt(t.val,1)} / ${fmt(r,2)} ≈ ${fmt(need,2)} rad/s` : `ω = √(a / r) = √(${fmt(t.val,0)} / ${fmt(r,2)}) ≈ ${fmt(need,2)} rad/s`;
    this.result(ERR5(e), `Hedef ${t.k==='v'?`v = ${fmt(t.val,1)} m/s`:`a = ${fmt(t.val,0)} m/s²`}; senin ortalaman <b>${t.k==='v'?fmt(val,2)+' m/s':fmt(val,1)+' m/s²'}</b> (ω = ${fmt(mw,2)} rad/s, T = ${fmt(2*Math.PI/mw,2)} s). Hata: %${fmt(e*100,1)}<br><small>Gereken açısal hız: ${how}, yani her ${fmt(2*Math.PI/need,2)} saniyede bir tur. ${t.k==='a'?'İvme ω’nın karesiyle arttığı için hızı biraz artırmak ivmeyi çok artırır.':'Çizgisel hız ω ile doğru orantılıdır.'}</small>`);
  },
  measureW0(now){
    const s=this.stableW(now, 2.5); if(!s) return;
    this.w0=s.w; this.trials.push({w:s.w, r:this.r, v:s.w*this.r, a:s.w*s.w*this.r, aM:s.aM, lvl:5, pl:this.plane});
    this.chime(); this.stage='num'; this.renderTask(); setTimeout(()=>this.openNum(), 400);
  },
  quizSummary(key){
    const qs=Q5[key], A=this.ans[key]||[]; let n=0;
    const rows=qs.map((q,i)=>{ const ok=A[i]===q[2]; if(ok) n++;
      return `<div style="text-align:left;margin:6px 0">${ok?'✅':'❌'} <b>${q[0]}</b><br>Senin yanıtın: ${A[i]!=null?q[1][A[i]]:'–'}${ok?'':`<br>Doğrusu: <b>${q[1][q[2]]}</b>`}<br><small>${q[3]}</small></div>`; }).join('');
    return {n, rows};
  },
  finishL4(){
    const a=this.quizSummary('l4a'), b=this.quizSummary('l4b'), n=a.n+b.n;
    const stars = n>=4 ? 3 : n===3 ? 2 : 1;
    this.result(stars, `${n}/4 doğru.<br>${a.rows}${b.rows}<br><b>Düzgün çembersel hareketin izdüşümü basit harmonik harekettir.</b> Gölgenin konumu x = r·cos(ωt): genliği r, periyodu dönmenin periyodu T = 2π/ω kadardır. Bir yay ucundaki kütle ya da bir sarkaç da (küçük açılarda) aynı biçimde salınır.`);
  },
  finishL5(){
    const q=this.quizSummary('l5'), w=this.w0, r=this.r, vm=w*r, am=w*w*r, p=this.pred||{v:0,a:0};
    const ev=Math.abs(p.v-vm)/vm, ea=Math.abs(p.a-am)/am, sc=e=>e<=0.10?1:e<=0.25?0.5:0;
    const tot=q.n+sc(ev)+sc(ea), stars = tot>=4.5 ? 3 : tot>=3 ? 2 : 1;
    this.result(stars, `${q.rows}
      <table class="cmp5"><tr><th></th><th>tahminin</th><th>gerçek</th><th>fark</th></tr>
      <tr><td>v<sub>max</sub> (m/s)</td><td>${fmt(p.v,2)}</td><td><b>${fmt(vm,2)}</b></td><td>%${fmt(ev*100,0)}</td></tr>
      <tr><td>a<sub>max</sub> (m/s²)</td><td>${fmt(p.a,1)}</td><td><b>${fmt(am,1)}</b></td><td>%${fmt(ea*100,0)}</td></tr></table>
      Gölge denge noktasından geçerken telefon tam yatay gider; hızının tamamı gölgeye geçer: <b>v<sub>max</sub> = ω·r = ${fmt(w,2)} × ${fmt(r,2)} = ${fmt(vm,2)} m/s</b>. Uçlarda gölge bir an durur (v = 0).<br>
      Gölge uçtayken telefonun merkezcil ivmesi tam yatay, merkeze doğrudur; ivmenin tamamı gölgeye geçer: <b>a<sub>max</sub> = ω²·r = ${fmt(am,1)} m/s²</b>. Denge noktasında ivme sıfırdır.<br>
      <small>Basit harmonik harekette x = r·cos(ωt), v = −ω·r·sin(ωt), a = −ω²·x. Hız ile ivme çeyrek periyot kaydırılmıştır: biri en büyükken öbürü sıfırdır.</small>`);
  },
  result(stars, html){
    const L=this.level; Store.setStars(5, L, stars); this.buildChips();
    const st=[1,2,3].map(i=>`<span class="${i<=stars?'':'off'}">★</span>`).join('');
    const pass=stars>0, last=L===5;
    $('#resIn5').innerHTML=`<h3>${pass?'Tebrikler!':'Biraz daha yaklaş!'}</h3><div class="stars">${st}</div><div style="font-size:14.5px;line-height:1.4;text-align:left">${html}</div>
      <div class="btns"><button class="btn ghost" id="rAgain5">Tekrar dene</button>
      ${pass&&!last?'<button class="btn" id="rNext5">Sonraki seviye ›</button>':''}
      ${pass&&last?'<button class="btn" id="rMap5">Haritaya dön</button>':''}</div>`;
    $('#resSheet5').classList.add('show'); Finale.note('#resIn5');
    const close=()=>$('#resSheet5').classList.remove('show');
    $('#rAgain5').onclick=()=>{ close(); L===3 ? this.newTarget() : this.setLevel(L); };
    if($('#rNext5')) $('#rNext5').onclick=()=>{ close(); this.setLevel(L+1); };
    if($('#rMap5')) $('#rMap5').onclick=()=>{ close(); show('map'); };
  },
  hud(){
    const ok=this.ok, w=this.level===5&&this.stage==='show' ? this.w0 : this.w, on=ok||(this.level===5&&this.stage==='show');
    $('#wv5').textContent = on ? fmt(w,2)+' rad/s' : '–';
    $('#Tv5').textContent = on ? fmt(2*Math.PI/w,2)+' s' : '–';
    $('#vv5').textContent = ok ? fmt(this.v(),2)+' m/s' : '–';
    $('#av5').textContent = ok ? fmt(this.a(),1)+' m/s²' : '–';
  },
  orient(now){
    const o=$('#orient5'); let txt, bad=false;
    if(this.manualMode(now)) txt = this.manual ? '🎚 kaydırıcı modu' : '📱 jiroskop yok · kaydırıcı modu';
    else if(!this.hasSensor(now)) txt='📱 sensör bekleniyor';
    else if(this.fast()){ txt='⚠ çok hızlı, yavaşla!'; bad=true; }
    else if(this.ok) txt='🔄 dönme algılandı ✓';
    else { txt='🔄 kolunu döndür'; bad=true; }
    if(o.textContent!==txt) o.textContent=txt;
    o.classList.toggle('bad', bad);
  },
  hint(){
    const L=this.level, now=performance.now()/1000, man=this.manualMode(now);
    if(this.fast()) return {s:`⚠ Çok hızlı! Saniyede en fazla ${fmt(this.fLim,1)} tur`, c:'#b3261e'};
    if(L<=2){
      if(!this.ok) return {s:man?'Kaydırıcıyla ω seç':'Kolunu düz tutarak döndür', c:'#4a5366'};
      return {s:'Bu hızı 2 saniye düzenli koru…', c:'#16723a'};
    }
    if(L===3){
      if(this.solved) return {s:'Hedefe ulaştın ✓', c:'#16723a'};
      if(!this.ok) return {s:'Döndür ve hedefi tuttur', c:'#4a5366'};
      const t=this.target, val=t.k==='v'?this.v():this.a();
      if(this.inB) return {s:'Hedefte! Böyle devam ✓', c:'#16723a'};
      return {s: val<t.val ? '⏩ daha hızlı döndür' : '⏪ daha yavaş döndür', c:'#b3261e'};
    }
    const st=this.stage;
    if(st==='ask') return {s:'Önce tahmin et (❓ düğmesi)', c:'#4a5366'};
    if(st==='spin'){
      if(!this.ok) return {s:man?'Kaydırıcıyla ω seç':'Kolunu düzenli döndür', c:'#4a5366'};
      return L===4 ? {s:`Tam tur: ${fmt(Math.min(3,this.spinTurns),1)} / 3`, c:'#16723a'} : {s:'Hızını 2 saniye sabit tut…', c:'#16723a'};
    }
    if(st==='q2') return {s:'Soruları yanıtla (❓ düğmesi)', c:'#4a5366'};
    if(st==='num') return {s:'Tahminini gir (✏️ düğmesi)', c:'#4a5366'};
    return {s:`ω = ${fmt(this.w0,2)} rad/s ile dönme gösteriliyor`, c:'#16723a'};
  },

  /* ----- çizim ----- */
  arrow(c, x0, y0, x1, y1, col, w=3){
    const L=Math.hypot(x1-x0,y1-y0); if(L<3) return;
    const ux=(x1-x0)/L, uy=(y1-y0)/L, hl=Math.min(10, L*0.45);
    c.strokeStyle=col; c.fillStyle=col; c.lineWidth=w; c.beginPath(); c.moveTo(x0,y0); c.lineTo(x1-ux*hl*0.8, y1-uy*hl*0.8); c.stroke();
    c.beginPath(); c.moveTo(x1,y1); c.lineTo(x1-ux*hl-uy*hl*0.5, y1-uy*hl+ux*hl*0.5); c.lineTo(x1-ux*hl+uy*hl*0.5, y1-uy*hl-ux*hl*0.5); c.closePath(); c.fill(); c.lineWidth=1;
  },
  strip(c, x, y, w, h, key, ymax, col, label, signed, lines){
    c.fillStyle='#fff'; c.fillRect(x,y,w,h); c.strokeStyle='#dfe3ec'; c.strokeRect(x,y,w,h);
    const mid = signed ? y+h/2 : y+h-4, sc = (signed ? h/2-4 : h-8)/ymax;
    c.strokeStyle='#c8cedb'; c.beginPath(); c.moveTo(x,mid); c.lineTo(x+w,mid); c.stroke();
    (lines||[]).forEach(([val,lc,dash,lab])=>{ [val, signed?-val:null].forEach(vv=>{ if(vv==null) return; const yy=mid-vv*sc; if(yy<y||yy>y+h) return;
      c.strokeStyle=lc; c.setLineDash(dash?[5,4]:[]); c.lineWidth=1.5; c.beginPath(); c.moveTo(x,yy); c.lineTo(x+w,yy); c.stroke(); c.setLineDash([]); c.lineWidth=1; });
      if(lab){ c.fillStyle=lc; c.font='10px system-ui'; c.textAlign=dash?'center':'right'; c.textBaseline=dash?'top':'bottom';
        c.fillText(lab, dash?x+w*0.55:x+w-3, mid-val*sc+(dash?1:-1)); } });
    const B=this.buf; if(B.length>1){ const t1=B[B.length-1].t, span=6;
      c.strokeStyle=col; c.lineWidth=2; c.beginPath(); let st=false;
      for(const p of B){ const xx=x+w-(t1-p.t)/span*w; if(xx<x) continue; let yy=mid-Math.max(-ymax*1.05,Math.min(ymax*1.05,p[key]))*sc;
        if(!p.ok && key!=='x' && key!=='vx' && key!=='ax'){ st=false; continue; }
        st?c.lineTo(xx,yy):c.moveTo(xx,yy); st=true; }
      c.stroke(); c.lineWidth=1; }
    c.fillStyle='#4a5366'; c.font='bold 11px system-ui'; c.textAlign='left'; c.textBaseline='top'; c.fillText(label, x+4, y+3);
  },
  draw(dt){
    const c=this.ctx, W=this.W, H=this.Hpx; if(!W || H<140) return;
    c.setTransform(this.dpr,0,0,this.dpr,0,0); c.clearRect(0,0,W,H);
    const gr=c.createLinearGradient(0,0,0,H); gr.addColorStop(0,'#eef1f7'); gr.addColorStop(1,'#ffffff'); c.fillStyle=gr; c.fillRect(0,0,W,H);
    const L=this.level, harm=L>=4, st=this.stage, show5=L===5 && st==='show', r=this.r;
    const ok = this.ok || show5, w = show5 ? this.w0 : this.w;
    let th = this.th, ws = this.wsign;
    if(show5){ th=this.w0*this.simT; ws=this.w0; }
    const hudW=136, areaW=W-hudW-16;
    const topH=Math.max(150, Math.min(240, H*(harm?0.40:0.46)));
    const R=Math.max(36, Math.min(areaW/2-14, (topH-44)/2));
    const cx=8+areaW/2, cy=30+R;
    // çember ve kol
    c.strokeStyle='#b9c3d6'; c.setLineDash([4,4]); c.lineWidth=1.5; c.beginPath(); c.arc(cx,cy,R,0,7); c.stroke(); c.setLineDash([]); c.lineWidth=1;
    const px=cx+R*Math.cos(th), py=cy-R*Math.sin(th);
    c.strokeStyle=ok?'#e0a050':'#d6dbe5'; c.lineWidth=7; c.lineCap='round'; c.beginPath(); c.moveTo(cx,cy); c.lineTo(px,py); c.stroke(); c.lineCap='butt'; c.lineWidth=1;
    c.fillStyle='#1d2433'; c.beginPath(); c.arc(cx,cy,5,0,7); c.fill();
    c.fillStyle='#6b7385'; c.font='10.5px system-ui'; c.textAlign='center'; c.textBaseline='top'; c.fillText('omuz', cx, cy+6);
    // r etiketi
    const mx=cx+(px-cx)*0.42, my=cy+(py-cy)*0.42, nx=-Math.sin(th), ny=-Math.cos(th), sgn=ny>0?-1:1;
    c.fillStyle='#7a4a1a'; c.font='bold 11px system-ui'; c.textBaseline='middle'; c.fillText(`r = ${fmt(r,2)} m`, mx+nx*16*sgn, my+ny*16*sgn);
    // telefon
    c.save(); c.translate(px,py); c.rotate(-th); c.fillStyle='#1d2433'; G4.rr(c,-7,-11,14,22,3); c.fill(); c.fillStyle=ok?'#7fb3ff':'#9aa3b5'; G4.rr(c,-5,-8,10,16,2); c.fill(); c.restore();
    // oklar
    if(ok && this.arrows && !(harm && st==='ask')){
      const d = ws>=0 ? 1 : -1, tx=-Math.sin(th)*d, ty=-Math.cos(th)*d;      // teğet (ekran koordinatı)
      const vl=Math.min(R*1.3, (w*r)/6*R*1.1), al=Math.min(R*0.92, (w*w*r)/40*R);
      this.arrow(c, px, py, px+tx*vl, py+ty*vl, '#14b04b');
      this.arrow(c, px, py, px+(cx-px)/R*al, py+(cy-py)/R*al, '#8e44ad');
      if(!harm){ c.font='bold 11px system-ui'; c.textAlign='center'; c.textBaseline='middle';
        c.fillStyle='#14b04b'; c.fillText('v', px+tx*(vl+10), py+ty*(vl+10)); }
    }
    c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='top';
    c.fillText(this.plane==='h' ? 'üstten görünüş' : 'yandan görünüş', 8, 6);
    if(!harm || st==='spin'){ c.fillText(`tur: ${fmt(this.turns,1)}`, 8, 20); }
    if(this.arrows && !(harm && st==='ask')){ c.font='bold 11px system-ui'; c.fillStyle='#14b04b'; c.fillText('➜ hız', 8, harm&&st!=='spin'?20:34);
      c.fillStyle='#8e44ad'; c.fillText('➜ ivme', 50, harm&&st!=='spin'?20:34); }
    if(!harm && this.aMok && this.ok){ c.fillStyle='#8e44ad'; c.textAlign='left'; c.textBaseline='bottom';
      c.fillText(`ivmeölçer: ${fmt(this.aM,1)} m/s²`, 8, topH-2); }
    let y=topH+4;

    // gölge ekseni (seviye 4–5)
    if(harm){
      const ys=cy+R+16; y=ys+30;
      c.strokeStyle='#4a5366'; c.lineWidth=1.5; c.beginPath(); c.moveTo(cx-R-10,ys); c.lineTo(cx+R+10,ys); c.stroke(); c.lineWidth=1;
      c.fillStyle='#4a5366'; c.font='10px system-ui'; c.textAlign='center'; c.textBaseline='top';
      [[-1,'−r'],[0,'0'],[1,'+r']].forEach(([k,lb])=>{ c.fillRect(cx+k*R-0.5, ys-4, 1, 8); c.fillText(lb, cx+k*R, ys+5); });
      if(st==='ask'){ c.fillStyle='#8a93a6'; c.font='bold 16px system-ui'; c.textBaseline='bottom'; c.fillText('gölge ?', cx, ys-4); }
      else {
        const sx=cx+R*Math.cos(th);
        c.strokeStyle='rgba(29,36,51,.35)'; c.setLineDash([3,3]); c.beginPath(); c.moveTo(px,py); c.lineTo(sx,ys); c.stroke(); c.setLineDash([]);
        c.fillStyle='#d23a2f'; c.beginPath(); c.arc(sx,ys,7,0,7); c.fill();
        if(show5 && this.arrows){
          const vx=-ws*r*Math.sin(th), ax=-ws*ws*r*Math.cos(th), vl=R*1.1/6, al=R/40;
          this.arrow(c, sx, ys-12, sx+Math.max(-R*1.4,Math.min(R*1.4,vx*vl*1.1/1)), ys-12, '#14b04b', 2.5);
          this.arrow(c, sx, ys+12, sx+Math.max(-R,Math.min(R,ax*al)), ys+12, '#8e44ad', 2.5);
        }
      }
    }

    // ipucu
    const hn=this.hint(); c.font='bold 14px system-ui'; c.fillStyle=hn.c; c.textAlign='center'; c.textBaseline='top';
    let hs=hn.s; while(c.measureText(hs).width>W-16 && hs.length>10) hs=hs.slice(0,-2); if(hs!==hn.s) hs+='…';
    c.fillText(hs, W/2, y); y+=22;
    const bx=10, bw=W-20;

    if(L<=2){
      for(let i=0;i<3;i++){ const rc=this.recs[i], xx=bx+bw*(i+0.5)/3;
        c.fillStyle = rc ? LEVEL_COLORS[L-1] : '#e3e7ef'; c.beginPath(); c.arc(xx-44, y+9, 9, 0, 7); c.fill();
        c.fillStyle=rc?'#fff':'#8a93a6'; c.font='bold 11px system-ui'; c.textAlign='center'; c.textBaseline='middle'; c.fillText(i+1, xx-44, y+9);
        c.fillStyle='#1d2433'; c.font='12px system-ui'; c.textAlign='left';
        c.fillText(rc ? (L===1?`v=${fmt(rc.v,2)}`:`a=${fmt(rc.a,1)}`) : '—', xx-31, y+9); }
      const prog = this.stab.length ? Math.min(1,(performance.now()/1000-this.stabStart)/1.5) : 0;
      c.fillStyle='#e3e7ef'; c.fillRect(bx, y+24, bw, 5); c.fillStyle='#14b04b'; c.fillRect(bx, y+24, bw*prog, 5);
      y+=38;
    } else if(L===3 && this.target){
      const t=this.target, vmax=t.val*2, X=v=>bx+Math.min(1,Math.max(0,v/vmax))*bw, gy=y+12;
      c.fillStyle='#4a5366'; c.font='11px system-ui'; c.textAlign='left'; c.textBaseline='bottom'; c.fillText(t.k==='v'?'çizgisel hız v (m/s)':'merkezcil ivme a (m/s²)', bx, gy-3);
      c.fillStyle='#e3e7ef'; c.fillRect(bx, gy, bw, 8);
      c.fillStyle='rgba(20,176,75,.45)'; c.fillRect(X(t.val*(1-this.tol)), gy-2, X(t.val*(1+this.tol))-X(t.val*(1-this.tol)), 12);
      c.fillStyle='#14b04b'; c.fillRect(X(t.val)-1, gy-4, 2, 16);
      if(this.ok){ const vx=X(t.k==='v'?this.v():this.a()); c.fillStyle='#d23a2f'; c.beginPath(); c.moveTo(vx,gy+9); c.lineTo(vx-6,gy+18); c.lineTo(vx+6,gy+18); c.fill(); }
      c.fillStyle='#6b7385'; c.textAlign='right'; c.fillText(fmt(vmax,t.k==='v'?1:0), bx+bw, gy-3);
      const p=Math.min(1, this.hold/this.holdNeed);
      c.fillStyle='#e3e7ef'; c.fillRect(bx, gy+24, bw, 6); c.fillStyle='#e3a008'; c.fillRect(bx, gy+24, bw*(this.solved?1:p), 6);
      c.fillStyle='#4a5366'; c.font='10.5px system-ui'; c.textAlign='right'; c.textBaseline='top';
      c.fillText(`hedefte kal: ${fmt(this.solved?this.holdNeed:this.hold,1)} / ${fmt(this.holdNeed,1)} s`, bx+bw, gy+32);
      y+=56;
    }

    // zaman grafikleri
    const rest=H-y-16; if(rest<50) return;
    if(L<=3){
      const h2=Math.min(90,(rest-8)/2), vmx=Math.max(3, ...this.buf.map(p=>p.v))*1.1, amx=Math.max(20, ...this.buf.map(p=>p.a))*1.1;
      const lv = L===3&&this.target&&this.target.k==='v' ? [[this.target.val,'#14b04b',true,'hedef']] : [];
      const la = L===3&&this.target&&this.target.k==='a' ? [[this.target.val,'#8e44ad',true,'hedef']] : [];
      this.strip(c, bx, y, bw, h2, 'v', vmx, '#14b04b', 'v – t (son 6 s)', false, lv);
      this.strip(c, bx, y+h2+8, bw, h2, 'a', amx, '#8e44ad', 'a – t (son 6 s)', false, la);
    } else if(st==='ask'){
      c.fillStyle='#8a93a6'; c.font='13px system-ui'; c.textAlign='center'; c.textBaseline='top';
      c.fillText('Grafikler tahmininden sonra açılacak', W/2, y+10);
    } else if(L===4 || !show5){
      const h1=Math.min(110, rest);
      this.strip(c, bx, y, bw, h1, 'x', r*1.15, '#d23a2f', 'gölgenin konumu x – t', true, [[r,'#6b7385',true,'±r']]);
    } else {
      const h2=Math.min(95,(rest-8)/2), vm=this.w0*r, am=this.w0*this.w0*r, p=this.pred||{};
      const lv=[[vm,'#14b04b',false,`v_max = ωr = ${fmt(vm,2)}`]], la=[[am,'#8e44ad',false,`a_max = ω²r = ${fmt(am,1)}`]];
      if(p.v!=null) lv.push([p.v,'#e3a008',true,`tahmin ${fmt(p.v,2)}`]);
      if(p.a!=null) la.push([p.a,'#e3a008',true,`tahmin ${fmt(p.a,1)}`]);
      this.strip(c, bx, y, bw, h2, 'vx', Math.max(vm, p.v||0)*1.2, '#14b04b', 'gölgenin hızı v – t (m/s)', true, lv);
      this.strip(c, bx, y+h2+8, bw, h2, 'ax', Math.max(am, p.a||0)*1.2, '#8e44ad', 'gölgenin ivmesi a – t (m/s²)', true, la);
    }
  },

  /* ----- grafik + tablo ----- */
  renderTable(){
    $('#tbody5').innerHTML=this.trials.map((p,i)=>`<tr><td>${i+1}</td><td>${fmt(p.w,2)}</td><td>${fmt(2*Math.PI/p.w,2)}</td><td>${fmt(p.v,2)}</td><td>${fmt(p.a,1)}</td><td>${p.aM!=null?fmt(p.aM,1):'–'}</td><td>${p.lvl}</td></tr>`).join('')
      || '<tr><td colspan="7" style="text-align:center;color:#888">Henüz ölçüm yok</td></tr>';
  },
  drawGraph(){
    const cv=$('#gcv5'), rc=cv.getBoundingClientRect(), d=this.dpr||1; if(!rc.width) return; cv.width=rc.width*d; cv.height=rc.height*d;
    const c=cv.getContext('2d'); c.setTransform(d,0,0,d,0,0); const W=rc.width,H=rc.height; c.clearRect(0,0,W,H);
    const m=this.gmode;
    const pts=this.trials.filter(p=>m!=='am'||p.aM!=null).map(p=>({x: m==='vw'?p.w : m==='aw2'?p.w*p.w : p.a, y: m==='vw'?p.v : m==='aw2'?p.a : p.aM, lvl:p.lvl, r:p.r}));
    const xmax = Math.max(m==='vw'?8:m==='aw2'?50:40, ...pts.map(p=>p.x))*1.08;
    const ymax = Math.max(m==='vw'?5:40, ...pts.map(p=>p.y))*1.08;
    const Lm=44,R=10,T=12,B=34,pw=W-Lm-R,ph=H-T-B, sx=x=>Lm+Math.min(x,xmax)/xmax*pw, sy=y=>T+ph-Math.min(Math.max(y,0),ymax)/ymax*ph;
    c.font='11px system-ui'; c.fillStyle='#556';
    const xs=G.niceStep(xmax/6), ys=G.niceStep(ymax/5);
    c.textAlign='center'; c.textBaseline='top';
    for(let x=0;x<=xmax+1e-9;x+=xs){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(sx(x),T); c.lineTo(sx(x),T+ph); c.stroke(); c.fillText(fmt(x,xs<1?1:0),sx(x),T+ph+4); }
    c.textAlign='right'; c.textBaseline='middle';
    for(let y=0;y<=ymax+1e-9;y+=ys){ c.strokeStyle='#eef'; c.beginPath(); c.moveTo(Lm,sy(y)); c.lineTo(Lm+pw,sy(y)); c.stroke(); c.fillText(fmt(y,ys<1?1:0),Lm-5,sy(y)); }
    c.strokeStyle='#556'; c.strokeRect(Lm,T,pw,ph);
    c.textAlign='center'; c.textBaseline='bottom';
    c.fillText(m==='vw'?'açısal hız ω (rad/s)':m==='aw2'?'ω² (rad²/s²)':'hesaplanan a = ω²r (m/s²)',Lm+pw/2,H-1);
    c.save(); c.translate(11,T+ph/2); c.rotate(-Math.PI/2); c.textBaseline='middle';
    c.fillText(m==='vw'?'çizgisel hız v (m/s)':m==='aw2'?'merkezcil ivme a (m/s²)':'ivmeölçer a (m/s²)',0,0); c.restore();
    const k = m==='am' ? 1 : this.r;
    c.strokeStyle='#3f6fb5'; c.lineWidth=2; c.beginPath(); c.moveTo(sx(0),sy(0)); c.lineTo(sx(xmax),sy(k*xmax)); c.stroke(); c.lineWidth=1;
    c.fillStyle='#3f6fb5'; c.textAlign='left'; c.textBaseline='top'; c.font='12px system-ui';
    c.fillText(m==='vw'?`v = ω·r (eğim r = ${fmt(this.r,2)} m)`:m==='aw2'?`a = ω²·r (eğim r = ${fmt(this.r,2)} m)`:'eşitlik doğrusu: ölçülen = hesaplanan', Lm+6, T+4);
    pts.forEach(p=>{ c.fillStyle=LEVEL_COLORS[p.lvl-1]; c.beginPath(); c.arc(sx(p.x),sy(p.y),4.5,0,7); c.fill(); });
    if(!pts.length){ c.fillStyle='#999'; c.textAlign='center'; c.textBaseline='middle';
      c.fillText(m==='am'?'İvmeölçer verisi olan kayıt yok':'Kayıt yaptıkça noktalar burada belirecek', Lm+pw/2, T+ph/2); }
  }
};
G4.init();
G5.init();
</script>
</body>
</html>
