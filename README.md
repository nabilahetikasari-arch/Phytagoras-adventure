<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pythagoras Adventure — The Journey to the Right Triangle Kingdom</title>
<meta name="description" content="Game edukasi matematika Teorema Pythagoras untuk siswa SMP kelas VIII">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
/* =========================================================
   STYLE.CSS (bagian CSS) — PYTHAGORAS ADVENTURE
   ========================================================= */
:root{--forest:#2f9e44;--forest-d:#1b6e2e;--leaf:#8ce99a;--sky:#4dabf7;--cream:#fff8e7;--cream-d:#f0dfbd;--brown:#a9734a;--brown-d:#5c3a1a;--yellow:#ffd43b;--yellow-d:#f08c00;--red:#e03131;--ink:#3b2a1a;--purple:#6741d9}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{margin:0;font-family:'Nunito',system-ui,sans-serif;font-size:17px;line-height:1.55;color:var(--ink);background:linear-gradient(180deg,#8fd3ff 0%,#d3f1ff 45%,#c8f2cf 100%) fixed;min-height:100vh;overflow-x:hidden}
h1,h2,h3,h4{font-family:'Fredoka',sans-serif;line-height:1.2;margin:0 0 .45em}
h2{font-size:clamp(1.35rem,3.5vw,1.9rem)}h3{font-size:clamp(1.12rem,3vw,1.4rem)}h4{font-size:1.1rem}
p{margin:.4em 0 .7em}
button,input,textarea{font:inherit;color:inherit}
button{cursor:pointer;font-family:'Fredoka',sans-serif}
button:disabled{cursor:not-allowed;opacity:.5}
.hidden{display:none!important}
.small{font-size:.9rem;opacity:.85}
.fred{font-family:'Fredoka',sans-serif}
.wrap{max-width:1080px;margin:0 auto}
.center{text-align:center}
ul{padding-left:1.3em;margin:.3em 0 .7em}

/* ---------- Tombol ---------- */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:52px;padding:12px 22px;font-size:1.08rem;font-weight:600;letter-spacing:.4px;border-radius:18px;border:3px solid var(--brown-d);box-shadow:0 6px 0 var(--brown-d);background:var(--cream);color:var(--ink);transition:transform .1s,box-shadow .1s,filter .2s;text-align:center;line-height:1.2}
.btn:hover:not(:disabled){filter:brightness(1.06);transform:translateY(-2px);box-shadow:0 8px 0 var(--brown-d)}
.btn:active:not(:disabled){transform:translateY(4px);box-shadow:0 2px 0 var(--brown-d)}
.btn-green{background:linear-gradient(#5fd37a,#2f9e44);color:#fff;text-shadow:0 2px 0 rgba(0,0,0,.25)}
.btn-yellow{background:linear-gradient(#ffe066,#fcc419)}
.btn-blue{background:linear-gradient(#74c0fc,#228be6);color:#fff;text-shadow:0 2px 0 rgba(0,0,0,.25)}
.btn-red{background:linear-gradient(#ff8787,#e03131);color:#fff;text-shadow:0 2px 0 rgba(0,0,0,.25)}
.btn-purple{background:linear-gradient(#b197fc,#7048e8);color:#fff;text-shadow:0 2px 0 rgba(0,0,0,.25)}
.btn-sm{min-height:44px;padding:8px 16px;font-size:.98rem;border-radius:14px;box-shadow:0 4px 0 var(--brown-d)}
.btn-block{width:100%}
.btn.pulse{animation:pulseBtn 1.2s ease-in-out infinite}
@keyframes pulseBtn{0%,100%{transform:scale(1)}50%{transform:scale(1.06)}}

/* ---------- Panel ---------- */
.panel{background:var(--cream);border:4px solid var(--brown);border-radius:24px;box-shadow:0 8px 0 rgba(92,58,26,.25);padding:20px}
.panel-lite{background:rgba(255,248,231,.92);border:3px solid var(--brown);border-radius:18px;padding:12px 16px}
@media(max-width:560px){.panel{padding:14px;border-radius:20px}}

/* ---------- Screen ---------- */
.screen{display:none;min-height:100vh;padding:20px 14px 48px}
.screen.active{display:block;animation:screenIn .45s ease}
body.has-hud .screen{padding-top:86px}
@keyframes screenIn{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}

/* ---------- HUD ---------- */
.hud{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;align-items:center;gap:8px;padding:8px 12px;background:linear-gradient(#37b24d,#237a35);border-bottom:4px solid var(--forest-d);box-shadow:0 4px 12px rgba(0,0,0,.2)}
.hud-btn{width:46px;height:46px;border-radius:14px;border:3px solid var(--brown-d);background:var(--cream);font-size:1.25rem;box-shadow:0 3px 0 var(--brown-d);display:grid;place-items:center;flex-shrink:0;padding:0}
.hud-btn:active{transform:translateY(2px);box-shadow:0 1px 0 var(--brown-d)}
.hud-title{flex:1;color:#fff;font-family:'Fredoka';font-weight:600;font-size:1.12rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0;text-shadow:0 2px 0 rgba(0,0,0,.25)}
.hud-chips{display:flex;gap:6px}
.chip{background:var(--cream);border:3px solid var(--brown-d);border-radius:999px;padding:4px 12px;font-family:'Fredoka';font-weight:600;white-space:nowrap;font-size:.95rem}
@media(max-width:720px){.hud-title{display:none}.hud-chips{flex:1;justify-content:center}.chip-time{display:none}}
@media(max-width:430px){.hud{gap:4px;padding:6px}.hud-btn{width:40px;height:40px;font-size:1.05rem;border-radius:12px}.chip{padding:3px 8px;font-size:.82rem}.chip-crystal{display:none}}

/* ---------- Loading & transisi ---------- */
#loading{position:fixed;inset:0;z-index:400;background:linear-gradient(#4dabf7,#2f9e44);display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;transition:opacity .5s;text-align:center;padding:20px}
#loading h2{text-shadow:0 3px 0 rgba(0,0,0,.25)}
.load-bar{width:220px;height:16px;border:3px solid #fff;border-radius:999px;overflow:hidden}
.load-bar i{display:block;height:100%;width:0;background:var(--yellow);animation:loadFill 1.2s ease forwards}
@keyframes loadFill{to{width:100%}}
#transition{position:fixed;inset:0;z-index:150;background:radial-gradient(circle,#37b24d,#1b5e20);display:flex;align-items:center;justify-content:center;flex-direction:column;color:#fff;clip-path:circle(0% at 50% 50%);transition:clip-path .5s ease;pointer-events:none;text-align:center;padding:20px}
#transition.show{clip-path:circle(150% at 50% 50%);pointer-events:all}
#transition h2{text-shadow:0 3px 0 rgba(0,0,0,.3)}

/* ---------- Animasi umum ---------- */
@keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-9px)}}
@keyframes spinY{0%,100%{transform:rotateY(0) scale(1)}50%{transform:rotateY(180deg) scale(1.12)}}
@keyframes sparkle{0%,100%{opacity:1;filter:drop-shadow(0 0 2px #fff)}50%{opacity:.75;filter:drop-shadow(0 0 10px #fff)}}
@keyframes shake{20%,60%{transform:translateX(-8px)}40%,80%{transform:translateX(8px)}}
@keyframes popIn{from{transform:scale(.7);opacity:0}to{transform:scale(1);opacity:1}}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
@keyframes drift{from{transform:translateX(-200px)}to{transform:translateX(110vw)}}
.crystal-spin{animation:spinY 2.6s ease-in-out infinite}
.sparkle{animation:sparkle 1.8s ease-in-out infinite}
.shake{animation:shake .4s}
.pop-in{animation:popIn .35s ease}
.bobbing{animation:bob 2.6s ease-in-out infinite}

/* ---------- Home ---------- */
.home{position:relative;overflow:hidden;display:flex;align-items:center}
.cloud{position:absolute;left:0;background:#fff;border-radius:999px;opacity:.85;animation:drift linear infinite;z-index:0}
.cloud::before,.cloud::after{content:'';position:absolute;background:#fff;border-radius:50%}
.cloud::before{width:55%;height:150%;left:15%;top:-60%}
.cloud::after{width:40%;height:120%;right:12%;top:-40%}
.home-grid{position:relative;z-index:1;display:grid;grid-template-columns:1.05fr 1fr;gap:24px;align-items:center;width:100%}
@media(max-width:860px){.home-grid{grid-template-columns:1fr;text-align:center}.home-art{order:-1;max-width:520px;margin:0 auto}}
.logo{font-family:'Fredoka';font-weight:700;font-size:clamp(2.3rem,7.5vw,4.6rem);line-height:.95;color:var(--yellow);-webkit-text-stroke:2px var(--brown-d);text-shadow:0 5px 0 var(--brown-d),0 12px 20px rgba(0,0,0,.25);letter-spacing:1px}
.logo span{color:#fff;display:block;font-size:.82em}
.subtitle{display:inline-block;margin:14px 0 6px;font-family:'Fredoka';font-weight:600;font-size:clamp(.98rem,2.6vw,1.3rem);background:var(--brown-d);color:var(--cream);padding:6px 16px;border-radius:12px;transform:rotate(-1.5deg)}
.home-desc{margin:12px 0}
.welcome{font-family:'Fredoka';font-weight:600;color:var(--forest-d);font-size:1.1rem}
.home-btns{display:grid;gap:14px;grid-template-columns:1fr 1fr;margin-top:16px}
.home-btns .main{grid-column:1/-1;font-size:1.3rem;min-height:62px}
@media(max-width:480px){.home-btns{grid-template-columns:1fr}}
.home-art{position:relative}
.home-art svg.island{width:100%;height:auto;display:block;filter:drop-shadow(0 12px 18px rgba(0,0,0,.2))}
.alex-home{position:absolute;width:26%;left:4%;bottom:4%;animation:bob 2.4s ease-in-out infinite}

/* ---------- Dialog / speech bubble ---------- */
.dialog{display:flex;gap:12px;align-items:flex-end;margin:12px 0;animation:fadeUp .4s ease}
.dialog .avatar{width:78px;height:104px;flex-shrink:0;animation:bob 3s ease-in-out infinite}
.bubble{position:relative;background:#fff;border:3px solid var(--brown-d);border-radius:20px;padding:10px 16px;flex:1;box-shadow:0 4px 0 rgba(0,0,0,.12);min-width:0}
.bubble::before{content:'';position:absolute;left:-15px;bottom:22px;border-style:solid;border-width:10px 15px 10px 0;border-color:transparent var(--brown-d) transparent transparent}
.bubble::after{content:'';position:absolute;left:-10px;bottom:24px;border-style:solid;border-width:8px 12px 8px 0;border-color:transparent #fff transparent transparent}
.bubble .who{font-family:'Fredoka';font-weight:600;color:var(--purple);font-size:.9rem}
@media(max-width:480px){.dialog .avatar{width:58px;height:78px}}

/* ---------- Story ---------- */
.story-scene{padding:0;overflow:hidden}
.story-scene svg{display:block;width:100%;height:auto}
.story-ctrl{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-top:12px}
.dots{display:flex;gap:6px}.dots i{width:12px;height:12px;border-radius:50%;background:#fff;border:2px solid var(--brown-d)}.dots i.on{background:var(--yellow)}
.st-crystal{transition:transform 2.2s cubic-bezier(.5,0,.3,1),opacity 2.2s}
.scatter .st-crystal{opacity:.9}
.st-hero{opacity:0;transition:opacity 1s,transform 1s;transform:translateY(20px)}
.heroes .st-hero{opacity:1;transform:none}
.story-text p{animation:fadeUp .6s ease}

/* ---------- Profile ---------- */
.profile-grid{display:grid;grid-template-columns:340px 1fr;gap:18px;align-items:start}
@media(max-width:820px){.profile-grid{grid-template-columns:1fr}}
.avatar-big{width:150px;height:200px;display:block;margin:0 auto 6px;animation:bob 2.6s ease-in-out infinite}
.text-input{width:100%;font-size:1.15rem;padding:12px 14px;border:3px solid var(--brown-d);border-radius:14px;min-height:52px;background:#fff}
.name-row{display:flex;gap:8px;flex-wrap:wrap;margin:6px 0}
.name-row .text-input{flex:1;min-width:160px}
.err{color:var(--red);font-weight:800}
.stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px;margin:10px 0}
.stat{background:#fff;border:3px solid var(--cream-d);border-radius:16px;padding:10px;text-align:center}
.stat b{display:block;font-family:'Fredoka';font-size:1.5rem;color:var(--forest-d);line-height:1.2}
.stat span{font-size:.88rem}
.bar{height:20px;background:#fff;border:3px solid var(--brown-d);border-radius:999px;overflow:hidden;margin:6px 0}
.bar>i{display:block;height:100%;background:linear-gradient(90deg,#51cf66,#94d82d);transition:width .6s ease}
.bar.sm{height:14px;border-width:2px}
.badges{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:10px;margin:8px 0}
.badge{display:flex;flex-direction:column;align-items:center;text-align:center;gap:4px;font-size:.9rem}
.badge-icon{width:68px;height:68px;border-radius:50%;display:grid;place-items:center;font-size:2rem;border:4px solid var(--brown-d);background:radial-gradient(circle at 35% 30%,#fff3bf,#fcc419);box-shadow:0 4px 0 var(--brown-d)}
.badge.off{filter:grayscale(1);opacity:.4}
.crystal-row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.crystal-row svg{width:34px;height:42px}
.crystal-row svg.off{filter:grayscale(1);opacity:.3}

/* ---------- Map ---------- */
.map-head{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:12px}
.map-title{color:#fff;-webkit-text-stroke:1px var(--brown-d);text-shadow:0 3px 0 var(--brown-d);font-size:clamp(1.6rem,4.5vw,2.4rem)}
.map-box{border-radius:28px;overflow:hidden;border:5px solid var(--brown-d);box-shadow:0 10px 0 rgba(92,58,26,.3)}
.map-svg{display:block;width:100%;height:auto}
.map-node{cursor:pointer}
.map-node .node-art{transition:transform .25s;transform-box:fill-box;transform-origin:center bottom}
.map-node:hover .node-art,.map-node:focus .node-art{transform:scale(1.1)}
.map-node.locked .node-art{filter:grayscale(.9) brightness(.85)}
.map-node.open .ring{animation:ringPulse 1.4s ease-in-out infinite;transform-box:fill-box;transform-origin:center}
@keyframes ringPulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(1.12)}}
.node-label{font-family:'Fredoka';font-weight:600;font-size:21px;fill:var(--brown-d)}
.map-alex{animation:bob 2s ease-in-out infinite}
.level-cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin-top:18px}
.level-card{display:flex;gap:10px;align-items:center;text-align:left;background:var(--cream);border:3px solid var(--brown-d);border-radius:18px;padding:10px;box-shadow:0 5px 0 var(--brown-d);font-family:'Nunito';transition:transform .15s}
.level-card:hover{transform:translateY(-3px)}
.level-card.locked{opacity:.7;background:#e9ecef}
.level-card.done{background:#ebfbee}
.level-card.open{background:#fff9db;outline:3px solid var(--yellow-d)}
.lc-icon{width:76px;height:66px;flex-shrink:0;background:#d3f9d8;border-radius:12px;border:2px solid var(--cream-d)}
.lc-icon svg{width:100%;height:100%}
.level-card h4{margin:0}
.lc-status{font-size:.85rem;font-weight:700}
.map-actions{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin-top:18px}

/* ---------- Level ---------- */
.level-banner{border-radius:24px;overflow:hidden;border:4px solid var(--brown-d);box-shadow:0 8px 0 rgba(92,58,26,.25);background:#fff}
.level-banner svg{display:block;width:100%;height:auto}
.scene-alex{animation:bob 2.4s ease-in-out infinite}
.level-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin:14px 0 6px}
.level-head h2{margin:0}
.lv-tag{display:inline-block;background:var(--brown-d);color:var(--cream);font-family:'Fredoka';padding:2px 12px;border-radius:999px;font-size:.9rem;margin-bottom:4px}
.goal{font-size:.95rem;margin-bottom:10px}
.steps{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.step-pill{min-height:44px;border-radius:999px;border:3px solid var(--brown-d);background:#fff;font-weight:600;padding:0 14px;font-size:.92rem}
.step-pill.done{background:#b2f2bb}
.step-pill.active{background:var(--yellow);box-shadow:0 0 0 3px #fff,0 0 0 6px var(--yellow-d)}
@media(max-width:640px){.step-name{display:none}}
.step-title{color:var(--forest-d)}
.level-nav{display:flex;justify-content:space-between;gap:10px;margin-top:18px;flex-wrap:wrap}

/* ---------- Misi ---------- */
.mission{margin-top:14px;background:#fffdf6}
.mission-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;border-bottom:3px dashed var(--cream-d);padding-bottom:10px;margin-bottom:10px}
.mission-head h3{margin:0}
.mission-tools{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
.hearts{font-size:1.35rem;letter-spacing:2px;white-space:nowrap}
.heart{display:inline-block;transition:all .3s}
.heart.lost{filter:grayscale(1);opacity:.3;transform:scale(.8)}
.mission-prompt{font-size:1.05rem;margin-bottom:8px}
.known{background:#e7f5ff;border:2px solid #74c0fc;border-radius:14px;padding:8px 14px;margin:8px 0}
.known ul{margin:.2em 0}
.hint-box{background:#fff9db;border:3px solid var(--yellow-d);border-radius:16px;padding:10px 14px;margin-top:12px;animation:fadeUp .3s}
.hint-line{padding:3px 0}
.feedback{border-radius:16px;padding:12px 16px;margin-top:12px;border:3px solid;animation:popIn .3s}
.feedback h4{margin:0 0 4px}
.feedback.ok{background:#ebfbee;border-color:#2f9e44}
.feedback.bad{background:#fff5f5;border-color:var(--red)}
.explain{background:#fff;border-radius:12px;padding:10px 14px;margin-top:8px;border:2px dashed #adb5bd}
.calc{font-family:'Fredoka';font-size:1.1rem;margin:4px 0}
.calc div{padding:2px 0}
.xp-note{font-family:'Fredoka';font-weight:600;color:var(--yellow-d)}
.mission-foot{margin-top:10px}
.locked-body{pointer-events:none}
.opts{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:10px}
.opt{min-height:54px;padding:10px 14px;border-radius:16px;border:3px solid var(--brown-d);background:#fff;font-size:1.04rem;text-align:left;box-shadow:0 4px 0 var(--brown-d);font-family:'Nunito';font-weight:700;transition:background .2s,transform .1s}
.opt:hover:not(:disabled){background:#fff3bf}
.opt.sel{background:#d0ebff;border-color:#1971c2}
.opt.right{background:#b2f2bb;border-color:#2f9e44;opacity:1}
.opt.wrong{background:#ffc9c9;border-color:var(--red)}
.num-row{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-top:8px}
.num-input{font-size:1.3rem;font-family:'Fredoka';padding:8px 14px;border:3px solid var(--brown-d);border-radius:14px;width:140px;min-height:52px;background:#fff;text-align:center}
.num-input:focus,.text-input:focus,textarea:focus{outline:4px solid #74c0fc}
.num-input.ok{border-color:#2f9e44;background:#ebfbee}
.num-input.bad{border-color:var(--red);background:#fff5f5}
.unit{font-family:'Fredoka';font-weight:600}
textarea.text-input{min-height:110px;resize:vertical;font-size:1rem}
.figure{background:#fff;border:3px solid var(--cream-d);border-radius:18px;padding:8px;margin:10px 0;display:flex;justify-content:center;align-items:center}
.figure svg{width:100%;max-width:440px;height:auto;display:block}
.figure .info-line{font-size:.95rem}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:16px;align-items:start}
@media(max-width:760px){.two-col{grid-template-columns:1fr}}
.seq-head{display:flex;flex-direction:column;gap:4px;margin-top:10px}
.seq-next{margin-top:12px;text-align:right}
.done-note{color:var(--forest-d);font-size:1.15rem}

/* SVG interaktif */
.tri-svg text.vtx{font-family:'Fredoka';font-weight:600;font-size:19px;fill:var(--brown-d)}
.tri-svg .slab,.ill text{font-family:'Fredoka';font-weight:600;font-size:17px;fill:#1864ab;paint-order:stroke;stroke:#fff;stroke-width:5px;stroke-linejoin:round}
.tri-svg .slab.unk,.ill text.unk{fill:var(--red);font-size:21px}
.side{stroke-width:6;stroke-linecap:round;transition:stroke .2s,stroke-width .2s}
.side-hit{stroke:transparent;stroke-width:28;stroke-linecap:round}
.clickable .side-g{cursor:pointer}
.clickable .side-g:hover .side{stroke:var(--yellow-d)!important;stroke-width:9}
.side-g.pick-ok .side{stroke:#2f9e44!important;stroke-width:9}
.side-g.pick-bad .side{stroke:var(--red)!important;stroke-width:9}
.locked-body .side-g{pointer-events:none}
.tri-info{min-height:28px;font-weight:700;color:var(--purple);text-align:center;margin-top:4px}
.ang{font-family:'Fredoka';font-weight:600;font-size:14px;fill:#1864ab}
.ang.r{fill:var(--red);font-size:15px}
.tri-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
@media(min-width:780px){.tri-grid{grid-template-columns:repeat(4,1fr)}}
.tri-card{background:#fff;border:3px solid var(--brown-d);border-radius:18px;padding:8px;box-shadow:0 4px 0 var(--brown-d);display:flex;flex-direction:column;align-items:center;font-weight:600;gap:2px}
.tri-card svg{width:100%;height:auto}
.tri-card:hover:not(:disabled){background:#fff9db}
.tri-card.right{background:#d3f9d8;border-color:#2f9e44;opacity:1}
.tri-card.wrong{background:#ffe3e3;border-color:var(--red)}

/* Persegi Pythagoras */
.pyth-svg text{font-family:'Fredoka';font-weight:600;paint-order:stroke;stroke:#fff;stroke-linejoin:round}
.sq{cursor:pointer;transform-box:fill-box;transform-origin:center}
.sq.pop{animation:sqPop .7s ease}
@keyframes sqPop{30%{transform:scale(1.07)}60%{transform:scale(.97)}}
.cell{fill:transparent}
.cell.lit{animation:cellLit .35s forwards}
@keyframes cellLit{to{fill:rgba(255,212,59,.8)}}
.explore-info{display:grid;gap:8px}
.explore-pill{background:#fff;border:3px solid var(--cream-d);border-radius:14px;padding:8px 12px;font-weight:700}
.explore-pill.seen{border-color:#2f9e44;background:#ebfbee}
.area-inputs{display:grid;gap:10px;margin:10px 0}
.area-row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;background:#fff;border:2px solid var(--cream-d);border-radius:14px;padding:8px 12px;font-weight:700}
.reveal .rv-item{animation:fadeUp .5s ease;margin:8px 0}
.rv-line.big{font-family:'Fredoka';font-size:clamp(1.5rem,5vw,2.1rem);text-align:center;color:var(--purple)}
.formula-box{font-family:'Fredoka';font-weight:700;font-size:clamp(1.6rem,6vw,2.4rem);text-align:center;background:#fff3bf;border:4px solid var(--yellow-d);border-radius:18px;padding:10px;margin:8px 0;color:var(--brown-d)}
.glow-box{animation:glowBox 2s ease-in-out infinite}
@keyframes glowBox{0%,100%{box-shadow:0 0 0 rgba(255,212,59,0)}50%{box-shadow:0 0 24px rgba(255,212,59,.9)}}
.theorem{background:#f3f0ff;border:3px solid #9775fa;border-radius:14px;padding:10px 14px;margin:8px 0}
input[type=range]{width:100%;height:36px;accent-color:var(--forest);cursor:pointer}
.ex-ctrl label{display:block;font-family:'Fredoka';font-weight:600;font-size:1.1rem;margin-bottom:6px}
.ex-calc{background:#fff;border:3px solid var(--cream-d);border-radius:14px;padding:10px 14px;margin:8px 0;font-weight:700}
.ex-calc .big{font-family:'Fredoka';font-size:1.4rem;color:var(--purple)}
.triple{background:#fff3bf;border-radius:10px;padding:4px 10px;margin-top:6px;display:inline-block;font-family:'Fredoka';animation:popIn .4s}
.ex-goal{background:#e7f5ff;border:3px solid #74c0fc;border-radius:14px;padding:10px 14px;margin-top:10px;font-weight:700}
.ex-goal.ok{background:#ebfbee;border-color:#2f9e44}

/* Drag & drop */
.dd-wrap{position:relative;max-width:460px;margin:0 auto}
.dd-wrap svg{display:block;width:100%;height:auto}
.dz{position:absolute;min-height:42px;border:3px dashed #868e96;border-radius:12px;background:rgba(255,255,255,.9);display:flex;align-items:center;justify-content:center;padding:2px;font-size:.78rem;color:#868e96;font-weight:700;text-align:center;transition:background .2s}
.dz.over{border-color:var(--yellow-d);background:#fff3bf}
.dz.ok{border-color:#2f9e44;border-style:solid;background:#ebfbee}
.dz.bad{border-color:var(--red);border-style:solid;background:#fff5f5}
.dd-tray{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;min-height:64px;padding:10px;border:3px dashed var(--cream-d);border-radius:16px;margin-top:12px;background:#fff}
.drag-chip{touch-action:none;user-select:none;-webkit-user-select:none;padding:8px 14px;border-radius:12px;border:3px solid var(--brown-d);font-family:'Fredoka';font-weight:600;cursor:grab;background:#ffe066;box-shadow:0 3px 0 var(--brown-d);white-space:nowrap}
.drag-chip.selected{outline:4px solid #339af0}
.drag-chip.dragging{opacity:.35}
.drag-chip.ghost{position:fixed;pointer-events:none;z-index:999;transform:translate(-50%,-50%) rotate(-4deg);opacity:.95;margin:0}
.dz .drag-chip{padding:3px 6px;font-size:.8rem;box-shadow:none;white-space:normal;text-align:center;line-height:1.1}
@media(max-width:480px){.dz{font-size:.68rem;min-height:38px}.dz .drag-chip{font-size:.72rem;padding:2px 4px}}

/* Jembatan */
.plank.new{animation:dropIn .7s cubic-bezier(.3,1.5,.6,1)}
@keyframes dropIn{from{transform:translateY(-90px);opacity:0}}
.plank{transform-box:fill-box}
.bridge-alex{transition:transform 2.4s ease-in-out}
.bridge-alex.crossed{transform:translateX(470px)}

/* Final challenge */
.fq-top{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.tag{display:inline-block;background:var(--purple);color:#fff;font-family:'Fredoka';padding:3px 12px;border-radius:999px;font-size:.9rem}
.fq-text{font-size:1.1rem;font-weight:700}
.radio-row{display:flex;gap:10px;flex-wrap:wrap;margin:6px 0 12px}
.radio-row label{display:flex;gap:8px;align-items:center;background:#fff;border:3px solid var(--brown-d);border-radius:14px;padding:8px 16px;font-weight:800;cursor:pointer;min-height:48px}
.radio-row input{width:22px;height:22px;accent-color:var(--forest)}
.rubric{list-style:none;padding:0}
.rubric li{padding:3px 0}
.score-big{font-family:'Fredoka';font-size:clamp(2.6rem,10vw,4rem);font-weight:700;color:var(--forest-d);line-height:1}
.review-card{margin-bottom:14px}
.review-card.ok{border-color:#2f9e44}
.review-card.bad{border-color:var(--red)}
.quote{background:#fff;border-left:5px solid #9775fa;padding:8px 12px;border-radius:8px;white-space:pre-wrap;font-style:italic}

/* Result */
.result-hero{text-align:center}
.predicate{display:inline-block;font-family:'Fredoka';font-weight:700;font-size:clamp(1.4rem,5vw,2rem);background:linear-gradient(#ffe066,#fcc419);border:4px solid var(--brown-d);border-radius:18px;padding:6px 20px;box-shadow:0 5px 0 var(--brown-d);margin:8px 0}

/* Modal */
.modal{position:fixed;inset:0;z-index:100;background:rgba(30,20,10,.6);display:none;align-items:center;justify-content:center;padding:12px}
.modal.open{display:flex;animation:fadeIn .25s}
@keyframes fadeIn{from{opacity:0}}
.modal-card{max-width:720px;width:100%;max-height:92vh;overflow:auto;position:relative;animation:popIn .35s ease}
.modal-close{position:absolute;top:10px;right:10px;width:44px;height:44px;border-radius:12px;border:3px solid var(--brown-d);background:#fff;font-size:1.2rem;z-index:2}
.modal-card h2{padding-right:46px}
.modal-btns{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:14px}
.switch-row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:12px 0;border-bottom:2px dashed var(--cream-d);font-weight:700}
.switch{position:relative;width:64px;height:36px;flex-shrink:0}
.switch input{opacity:0;width:0;height:0}
.switch span{position:absolute;inset:0;background:#ced4da;border:3px solid var(--brown-d);border-radius:999px;transition:.2s;cursor:pointer}
.switch span::before{content:'';position:absolute;width:24px;height:24px;left:3px;top:3px;background:#fff;border-radius:50%;transition:.2s;border:2px solid var(--brown-d)}
.switch input:checked+span{background:#51cf66}
.switch input:checked+span::before{transform:translateX(27px)}
.reward-top{text-align:center}
.reward-crystal{width:90px;height:112px}
.reward-row{display:flex;gap:20px;justify-content:center;align-items:center;flex-wrap:wrap;margin:10px 0}
.reward-xp{font-family:'Fredoka';font-size:1.3rem;text-align:center;background:#fff;border:3px solid var(--cream-d);border-radius:16px;padding:10px 18px}
.reward-xp b{font-size:2rem;color:var(--yellow-d)}
.warn{background:#fff4e6;border:3px solid #ff922b;border-radius:14px;padding:8px 12px;font-weight:700}

/* Buku pengetahuan */
.book-tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:8px;margin-bottom:8px;-webkit-overflow-scrolling:touch}
.book-tab{flex-shrink:0;border:3px solid var(--brown-d);background:#fff;border-radius:12px;padding:6px 12px;font-weight:600;min-height:44px}
.book-tab.active{background:var(--yellow)}
.book-page{animation:fadeUp .35s ease}
.book-page table{border-collapse:collapse;width:100%;background:#fff;margin:8px 0}
.book-page th,.book-page td{border:2px solid var(--cream-d);padding:6px 8px;text-align:center}
.book-page th{background:#fff3bf;font-family:'Fredoka'}
.example{background:#fff;border:3px solid #74c0fc;border-radius:14px;padding:10px 14px;margin:10px 0}

/* Toast, XP float, confetti */
.toast{position:fixed;left:50%;bottom:22px;transform:translate(-50%,120px);background:var(--brown-d);color:#fff;padding:12px 20px;border-radius:14px;z-index:300;font-family:'Fredoka';font-weight:500;transition:transform .3s;max-width:92vw;text-align:center;box-shadow:0 6px 18px rgba(0,0,0,.3)}
.toast.show{transform:translate(-50%,0)}
.xp-float{position:fixed;font-family:'Fredoka';font-weight:700;font-size:2rem;color:var(--yellow);-webkit-text-stroke:1.5px var(--brown-d);animation:xpUp 1.5s ease forwards;z-index:320;pointer-events:none;transform:translateX(-50%)}
@keyframes xpUp{0%{opacity:0;margin-top:10px}20%{opacity:1}100%{opacity:0;margin-top:-90px}}
.confetti{position:fixed;top:-20px;width:10px;height:14px;z-index:310;pointer-events:none;animation:fall linear forwards;border-radius:2px}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg)}}
</style>
</head>
<body>

<!-- ============ SVG SYMBOL: KARAKTER & KRISTAL (konsisten di semua level) ============ -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
<defs>
 <!-- ALEX: petualang dengan topi safari, ransel, buku catatan -->
 <symbol id="alex" viewBox="0 0 120 160">
  <ellipse cx="60" cy="154" rx="30" ry="5" fill="rgba(0,0,0,.18)"/>
  <rect x="27" y="70" width="66" height="52" rx="14" fill="#e8590c" stroke="#5c3a1a" stroke-width="3"/>
  <rect x="44" y="118" width="13" height="28" rx="5" fill="#8b5a2b" stroke="#5c3a1a" stroke-width="3"/>
  <rect x="63" y="118" width="13" height="28" rx="5" fill="#8b5a2b" stroke="#5c3a1a" stroke-width="3"/>
  <path d="M39 141 h20 v9 h-23 q0 -9 3 -9z" fill="#5c3a1a"/>
  <path d="M61 141 h20 q3 0 3 9 h-23z" fill="#5c3a1a"/>
  <rect x="38" y="74" width="44" height="50" rx="12" fill="#e9c46a" stroke="#5c3a1a" stroke-width="3"/>
  <path d="M47 77 L49 110" stroke="#c2410c" stroke-width="5" stroke-linecap="round"/>
  <path d="M73 77 L71 110" stroke="#c2410c" stroke-width="5" stroke-linecap="round"/>
  <rect x="39" y="108" width="42" height="7" fill="#8b5a2b"/>
  <rect x="56" y="107" width="8" height="9" rx="2" fill="#ffd43b" stroke="#5c3a1a" stroke-width="1.5"/>
  <path d="M42 84 Q26 78 22 62" stroke="#5c3a1a" stroke-width="13" fill="none" stroke-linecap="round"/>
  <path d="M42 84 Q26 78 22 62" stroke="#e9c46a" stroke-width="7" fill="none" stroke-linecap="round"/>
  <circle cx="22" cy="58" r="7" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="2.5"/>
  <path d="M78 84 Q92 90 88 102" stroke="#5c3a1a" stroke-width="13" fill="none" stroke-linecap="round"/>
  <path d="M78 84 Q92 90 88 102" stroke="#e9c46a" stroke-width="7" fill="none" stroke-linecap="round"/>
  <g transform="rotate(-12 90 104)">
   <rect x="78" y="90" width="28" height="32" rx="3" fill="#4dabf7" stroke="#1c4f82" stroke-width="2.5"/>
   <rect x="80" y="90" width="4" height="32" fill="#1c4f82"/>
   <text x="95" y="109" font-size="7.5" text-anchor="middle" fill="#fff" font-weight="bold" font-family="Arial">a²+b²</text>
  </g>
  <circle cx="86" cy="104" r="6.5" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="2.5"/>
  <circle cx="60" cy="50" r="24" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="3"/>
  <path d="M37 47 Q39 31 60 31 Q81 31 83 47 Q74 39 64 42 Q58 37 52 42 Q44 40 37 47z" fill="#7c4a1e"/>
  <ellipse cx="60" cy="33" rx="37" ry="8" fill="#d4a373" stroke="#5c3a1a" stroke-width="3"/>
  <path d="M40 33 Q41 11 60 11 Q79 11 80 33z" fill="#e9c46a" stroke="#5c3a1a" stroke-width="3"/>
  <rect x="41.5" y="25" width="37" height="6" fill="#8b5a2b"/>
  <circle cx="51" cy="52" r="3.6" fill="#3b2a1a"/><circle cx="69" cy="52" r="3.6" fill="#3b2a1a"/>
  <circle cx="52.2" cy="50.8" r="1.3" fill="#fff"/><circle cx="70.2" cy="50.8" r="1.3" fill="#fff"/>
  <ellipse cx="45" cy="60" rx="4" ry="2.5" fill="#ff8787" opacity=".6"/><ellipse cx="75" cy="60" rx="4" ry="2.5" fill="#ff8787" opacity=".6"/>
  <path d="M52 61 Q60 69 68 61" stroke="#3b2a1a" stroke-width="2.5" fill="none" stroke-linecap="round"/>
 </symbol>
 <!-- PROFESSOR PYTHAGORAS: kacamata, jenggot putih, toga, tongkat penunjuk -->
 <symbol id="prof" viewBox="0 0 120 160">
  <ellipse cx="60" cy="154" rx="32" ry="5" fill="rgba(0,0,0,.18)"/>
  <line x1="84" y1="112" x2="112" y2="36" stroke="#8b5a2b" stroke-width="4.5" stroke-linecap="round"/>
  <circle cx="112" cy="35" r="5.5" fill="#ffd43b" stroke="#5c3a1a" stroke-width="2"/>
  <path d="M30 150 L40 80 Q60 70 80 80 L90 150z" fill="#5f3dc4" stroke="#2b1a6b" stroke-width="3" stroke-linejoin="round"/>
  <path d="M52 78 L60 118 L68 78" fill="#fff" stroke="#2b1a6b" stroke-width="2"/>
  <path d="M44 120 L76 120" stroke="#ffd43b" stroke-width="3"/>
  <circle cx="86" cy="108" r="7" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="2.5"/>
  <circle cx="34" cy="112" r="7" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="2.5"/>
  <circle cx="60" cy="48" r="22" fill="#ffd8a8" stroke="#5c3a1a" stroke-width="3"/>
  <path d="M39 46 Q29 40 34 29 Q38 36 43 36z" fill="#fff" stroke="#adb5bd" stroke-width="2"/>
  <path d="M81 46 Q91 40 86 29 Q82 36 77 36z" fill="#fff" stroke="#adb5bd" stroke-width="2"/>
  <path d="M40 54 Q42 90 60 94 Q78 90 80 54 Q72 64 60 64 Q48 64 40 54z" fill="#fff" stroke="#adb5bd" stroke-width="2"/>
  <ellipse cx="60" cy="54" rx="4.5" ry="3.5" fill="#ffb38a"/>
  <path d="M49 61 Q55 56 60 60 Q65 56 71 61 Q65 65 60 62 Q55 65 49 61z" fill="#f1f3f5" stroke="#adb5bd" stroke-width="1.5"/>
  <circle cx="51" cy="46" r="7" fill="rgba(255,255,255,.5)" stroke="#3b2a1a" stroke-width="2.5"/>
  <circle cx="69" cy="46" r="7" fill="rgba(255,255,255,.5)" stroke="#3b2a1a" stroke-width="2.5"/>
  <line x1="58" y1="46" x2="62" y2="46" stroke="#3b2a1a" stroke-width="2.5"/>
  <circle cx="51" cy="46" r="2.6" fill="#3b2a1a"/><circle cx="69" cy="46" r="2.6" fill="#3b2a1a"/>
  <path d="M44 37 Q50 34 56 37" stroke="#fff" stroke-width="3" fill="none" stroke-linecap="round"/>
  <path d="M64 37 Q70 34 76 37" stroke="#fff" stroke-width="3" fill="none" stroke-linecap="round"/>
  <rect x="45" y="24" width="30" height="9" fill="#2b1a6b"/>
  <path d="M28 24 L60 12 L92 24 L60 34z" fill="#3b2a7a" stroke="#1a0f45" stroke-width="2" stroke-linejoin="round"/>
  <path d="M88 24 L91 40" stroke="#ffd43b" stroke-width="2"/><circle cx="91" cy="42" r="3.2" fill="#ffd43b"/>
 </symbol>
 <!-- KRISTAL -->
 <symbol id="crystal" viewBox="0 0 40 50">
  <polygon points="20,2 36,16 20,48 4,16" fill="currentColor" stroke="#3b2a1a" stroke-width="2" stroke-linejoin="round"/>
  <polygon points="20,2 27,16 20,48 13,16" fill="#fff" opacity=".35"/>
  <line x1="4" y1="16" x2="36" y2="16" stroke="#3b2a1a" stroke-width="1.5"/>
  <circle cx="13" cy="11" r="2" fill="#fff" opacity=".9"/>
 </symbol>
</defs>
</svg>

<!-- ============ LOADING ============ -->
<div id="loading">
 <svg width="90" height="112" class="crystal-spin" style="color:#63e6be"><use href="#crystal"/></svg>
 <h2>Memuat Math Island...</h2>
 <div class="load-bar"><i></i></div>
</div>
<div id="transition"><svg width="80" height="100" class="crystal-spin" style="color:#ffd43b"><use href="#crystal"/></svg><h2 id="transText">Memuat...</h2></div>

<!-- ============ HUD ============ -->
<header id="hud" class="hud hidden">
 <button class="hud-btn" data-nav="home" title="Beranda" aria-label="Beranda">🏠</button>
 <button class="hud-btn" data-nav="map" title="Peta" aria-label="Peta">🗺️</button>
 <div class="hud-title" id="hudTitle">Math Island</div>
 <div class="hud-chips">
  <span class="chip" title="Total XP">⭐ <b id="hudXP">0</b> XP</span>
  <span class="chip chip-crystal" title="Kristal">💎 <b id="hudCrystal">0</b>/5</span>
  <span class="chip chip-time" title="Waktu pengerjaan">⏱ <b id="hudTime">0:00</b></span>
 </div>
 <button class="hud-btn" data-open="book" title="Buku Pengetahuan" aria-label="Buku Pengetahuan">📖</button>
 <button class="hud-btn" data-nav="profile" title="Profil" aria-label="Profil">👤</button>
 <button class="hud-btn" data-open="settings" title="Pengaturan" aria-label="Pengaturan">⚙️</button>
</header>

<!-- ============ HOME ============ -->
<section id="screen-home" class="screen home active">
 <div class="cloud" style="top:7%;width:150px;height:46px;animation-duration:42s"></div>
 <div class="cloud" style="top:22%;width:110px;height:34px;animation-duration:55s;animation-delay:-20s"></div>
 <div class="cloud" style="top:60%;width:130px;height:40px;animation-duration:60s;animation-delay:-35s"></div>
 <div class="home-grid wrap">
  <div class="home-text">
   <h1 class="logo">PYTHAGORAS<span>ADVENTURE</span></h1>
   <div class="subtitle">The Journey to the Right Triangle Kingdom</div>
   <p class="home-desc panel-lite">Bergabunglah dengan <b>Alex</b> si penjelajah dan <b>Professor Pythagoras</b> menjelajahi <b>Math Island</b>! Pecahkan teka-teki segitiga siku-siku, temukan sendiri rahasia rumus <b>a² + b² = c²</b>, perbaiki jembatan, daki gunung misteri, dan kumpulkan <b>5 Kristal Pengetahuan</b>.</p>
   <p id="welcomeBack" class="welcome hidden"></p>
   <div class="home-btns">
    <button class="btn btn-green main" id="btnStart">🚀 MULAI PETUALANGAN</button>
    <button class="btn btn-yellow" id="btnContinue">▶ LANJUTKAN PERMAINAN</button>
    <button class="btn btn-blue" data-open="guide">📜 PANDUAN</button>
    <button class="btn" data-open="settings">🔊 PENGATURAN SUARA</button>
    <button class="btn" data-open="book">📖 BUKU PENGETAHUAN</button>
   </div>
   <p class="small" style="margin-top:14px">🎓 Media pembelajaran Matematika SMP Kelas VIII • Materi: Teorema Pythagoras</p>
  </div>
  <div class="home-art" id="homeArt"></div>
 </div>
</section>

<!-- ============ STORY ============ -->
<section id="screen-story" class="screen">
 <div class="wrap" style="max-width:900px">
  <div class="panel story-scene" id="storyScene"></div>
  <div class="dialog">
   <svg class="avatar" viewBox="0 0 120 160"><use href="#prof"/></svg>
   <div class="bubble"><div class="who">Professor Pythagoras</div><div class="story-text" id="storyText"></div></div>
  </div>
  <div class="story-ctrl">
   <button class="btn btn-sm" id="btnSkipStory">⏭ Lewati Cerita</button>
   <div class="dots" id="storyDots"></div>
   <button class="btn btn-green" id="btnStoryNext">LANJUTKAN ➜</button>
  </div>
 </div>
</section>

<!-- ============ PROFILE ============ -->
<section id="screen-profile" class="screen"><div class="wrap" id="profileBox"></div></section>
<!-- ============ MAP ============ -->
<section id="screen-map" class="screen"><div class="wrap" id="mapBox"></div></section>
<!-- ============ LEVEL ============ -->
<section id="screen-level" class="screen"><div class="wrap" id="levelBox"></div></section>
<!-- ============ RESULT ============ -->
<section id="screen-result" class="screen"><div class="wrap" id="resultBox" style="max-width:920px"></div></section>
<!-- ============ REVIEW ============ -->
<section id="screen-review" class="screen"><div class="wrap" id="reviewBox" style="max-width:920px"></div></section>

<!-- ============ MODAL: PANDUAN ============ -->
<div class="modal" id="modal-guide" role="dialog" aria-modal="true">
 <div class="modal-card panel">
  <button class="modal-close" data-close="modal-guide" aria-label="Tutup">✖</button>
  <h2>📜 Panduan Bermain</h2>
  <p><b>Tujuan:</b> Kumpulkan <b>5 Kristal Pengetahuan</b> dari lima wilayah Math Island dengan mempelajari Teorema Pythagoras.</p>
  <ol>
   <li>Tekan <b>MULAI PETUALANGAN</b>, baca ceritanya, lalu <b>isi namamu</b> (wajib).</li>
   <li>Pilih wilayah di <b>Peta</b>. Wilayah berikutnya terbuka setelah wilayah sebelumnya selesai 🔒.</li>
   <li>Setiap wilayah berisi beberapa <b>aktivitas</b>. Selesaikan satu per satu lalu tekan <b>LANJUT</b>.</li>
   <li>Selesaikan aktivitas terakhir untuk mendapat <b>Kristal</b> dan <b>Badge</b>.</li>
  </ol>
  <h4>❤️ Sistem Kesempatan</h4>
  <p>Setiap misi punya <b>3 kesempatan</b>. Benar pada percobaan ke-1 = XP penuh, ke-2 = ⅔ XP, ke-3 = ⅓ XP. Jika kesempatan habis, pembahasan ditampilkan dan kamu boleh <b>COBA LAGI</b> (maksimal ⅓ XP). Progres level sebelumnya tidak akan hilang.</p>
  <h4>💡 Petunjuk Bertahap</h4>
  <p>Tombol <b>PETUNJUK</b> memberi 3 petunjuk: (1) konsep, (2) rumus yang relevan, (3) langkah awal perhitungan.</p>
  <h4>⭐ XP & Nilai</h4>
  <p>Maksimal XP: Level 1 = 100, Level 2 = 150, Level 3 = 200, Level 4 = 250, Level 5 = 300 (total 1000). <b>Nilai akhir = Total XP ÷ 10</b>.</p>
  <h4>🏰 Final Challenge</h4>
  <p>Di Dragon Castle ada 10 soal ujian. Setiap soal hanya bisa diperiksa <b>satu kali</b>. Kamu boleh mengulang Final Challenge; nilai terbaik yang disimpan.</p>
  <h4>📖 Buku Pengetahuan & 💾 Penyimpanan</h4>
  <p>Buka Buku Pengetahuan kapan saja untuk mengulang materi. Progres tersimpan otomatis di perangkat ini (LocalStorage), jadi aman walau halaman di-refresh.</p>
  <div class="modal-btns"><button class="btn btn-green" data-close="modal-guide">SIAP BERPETUALANG!</button></div>
 </div>
</div>

<!-- ============ MODAL: PENGATURAN ============ -->
<div class="modal" id="modal-settings" role="dialog" aria-modal="true">
 <div class="modal-card panel" style="max-width:520px">
  <button class="modal-close" data-close="modal-settings" aria-label="Tutup">✖</button>
  <h2>⚙️ Pengaturan Suara</h2>
  <div class="switch-row"><span>🎵 Musik latar</span><label class="switch"><input type="checkbox" id="setMusic"><span></span></label></div>
  <div class="switch-row"><span>🔘 Efek tombol</span><label class="switch"><input type="checkbox" id="setClick"><span></span></label></div>
  <div class="switch-row"><span>✅ Efek jawaban benar</span><label class="switch"><input type="checkbox" id="setCorrect"><span></span></label></div>
  <div class="switch-row"><span>❌ Efek jawaban salah</span><label class="switch"><input type="checkbox" id="setWrong"><span></span></label></div>
  <h3 style="margin-top:18px">🗑️ Data Permainan</h3>
  <p class="small">Menghapus seluruh progres: nama, XP, kristal, badge, jawaban, dan nilai.</p>
  <button class="btn btn-red btn-block" id="btnReset">RESET GAME</button>
 </div>
</div>

<!-- ============ MODAL: BUKU ============ -->
<div class="modal" id="modal-book" role="dialog" aria-modal="true">
 <div class="modal-card panel" style="max-width:820px">
  <button class="modal-close" data-close="modal-book" aria-label="Tutup">✖</button>
  <h2>📖 Buku Pengetahuan</h2>
  <div id="bookBody"></div>
 </div>
</div>

<!-- ============ MODAL: KONFIRMASI ============ -->
<div class="modal" id="modal-confirm" role="dialog" aria-modal="true" style="z-index:120">
 <div class="modal-card panel" style="max-width:460px;text-align:center">
  <h2 id="confirmTitle" style="padding:0">Yakin?</h2>
  <p id="confirmMsg"></p>
  <div class="modal-btns"><button class="btn" id="confirmCancel">Batal</button><button class="btn btn-green" id="confirmOk">Ya</button></div>
 </div>
</div>

<!-- ============ MODAL: HADIAH ============ -->
<div class="modal" id="modal-reward" role="dialog" aria-modal="true">
 <div class="modal-card panel" style="max-width:560px"><div id="rewardBody"></div></div>
</div>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
/* =========================================================
   SCRIPT.JS (bagian JavaScript) — PYTHAGORAS ADVENTURE
   Struktur: 1 Utilitas • 2 Data & State • 3 Suara • 4 UI Helper
   5 Seni SVG • 6 Navigasi & Layar • 7 Mesin Misi • 8 Level 1-5
   9 Buku • 10 Hasil • 11 Inisialisasi
   ========================================================= */
'use strict';

/* ========== 1. UTILITAS ========== */
const $=(s,r=document)=>r.querySelector(s);
const $$=(s,r=document)=>Array.from(r.querySelectorAll(s));
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
function shuffle(arr){const a=arr.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function stripTags(s){return String(s).replace(/<[^>]*>/g,'');}
function parseNum(v){if(v==null)return NaN;v=String(v).trim().replace(/\s+/g,'').replace(',','.');if(v===''||!/^-?\d*\.?\d+$/.test(v))return NaN;return Number(v);}
function fmt(n){return String(Math.round(n*100)/100).replace('.',',');}
function near(a,b,t=0.01){return Math.abs(a-b)<=t;}
function fmtTime(ms){const t=Math.floor((ms||0)/1000),h=Math.floor(t/3600),m=Math.floor(t%3600/60),s=t%60;return (h?h+' jam ':'')+m+' menit '+s+' detik';}
function fmtClock(ms){const t=Math.floor((ms||0)/1000),h=Math.floor(t/3600),m=Math.floor(t%3600/60),s=t%60;return (h?h+':'+String(m).padStart(2,'0'):m)+':'+String(s).padStart(2,'0');}
function el(tag,cls,html){const e=document.createElement(tag);if(cls)e.className=cls;if(html!=null)e.innerHTML=html;return e;}

/* ========== 2. DATA & STATE ========== */
const LEVELS=[
 {id:1,name:'Triangle Village',crystal:'Kristal Segitiga',badge:'Triangle Expert',icon:'🔺',color:'#ff6b6b',maxXP:100,goal:'Mengenali segitiga siku-siku, sudut siku-siku, sisi alas, sisi tegak, dan sisi miring.'},
 {id:2,name:'Crystal Forest',crystal:'Kristal Rumus',badge:'Formula Finder',icon:'🧪',color:'#20c997',maxXP:150,goal:'Menemukan hubungan kuadrat panjang sisi segitiga siku-siku dan memahami asal rumus Teorema Pythagoras.'},
 {id:3,name:'Broken Bridge',crystal:'Kristal Perhitungan',badge:'Bridge Builder',icon:'🌉',color:'#339af0',maxXP:200,goal:'Menentukan panjang sisi segitiga siku-siku menggunakan Teorema Pythagoras.'},
 {id:4,name:'Mystery Mountain',crystal:'Kristal Aplikasi',badge:'Mountain Explorer',icon:'⛰️',color:'#9775fa',maxXP:250,goal:'Menerapkan Teorema Pythagoras dalam permasalahan kehidupan sehari-hari.'},
 {id:5,name:'Dragon Castle',crystal:'Kristal Pythagoras (Kristal Terakhir)',badge:'Pythagoras Master',icon:'👑',color:'#fcc419',maxXP:300,goal:'Mengukur pemahaman seluruh materi Teorema Pythagoras melalui Final Challenge.'}
];
const MAX_XP=1000;
const SAVE_KEY='pythagorasAdventure.save.v1';
function freshState(keep){return Object.assign({name:'',xp:0,unlocked:1,completed:[],badges:[],crystals:[],awarded:{},answers:{},stats:{correct:0,wrong:0},stepReached:{},final:null,finalLast:null,finalBest:null,l4set:null,timeMs:0,startedAt:null,finishedAt:null,lastScreen:'map',lastLevel:null,sound:{music:true,click:true,correct:true,wrong:true}},keep||{});}
function loadState(){try{const raw=localStorage.getItem(SAVE_KEY);if(raw){const d=JSON.parse(raw);const f=freshState();return Object.assign(f,d,{stats:Object.assign(f.stats,d.stats||{}),sound:Object.assign(f.sound,d.sound||{})});}}catch(e){console.warn('Gagal memuat data',e);}return freshState();}
let S=loadState();
function save(){try{localStorage.setItem(SAVE_KEY,JSON.stringify(S));}catch(e){console.warn('Gagal menyimpan',e);}}
function recalcXP(){S.xp=Object.values(S.awarded).reduce((a,b)=>a+b,0);}
function levelXP(n){return Object.entries(S.awarded).filter(([k])=>k.startsWith('L'+n+'.')).reduce((s,[,v])=>s+v,0);}
function awardXP(key,amount,srcEl){if(S.awarded[key]!=null)return 0;S.awarded[key]=amount;recalcXP();save();updateHUD();if(amount>0)floatXP('+'+amount+' XP',srcEl);return amount;}
function recordAnswer(key,value,ok){if(!S.answers[key])S.answers[key]=[];S.answers[key].push({v:String(value).slice(0,300),ok:!!ok,t:Date.now()});if(S.answers[key].length>8)S.answers[key].shift();if(ok)S.stats.correct++;else S.stats.wrong++;save();}
const RANKS=['Petualang Pemula','Penjelajah Muda','Pencari Kristal','Pembangun Jembatan','Pendaki Gunung','Ksatria Segitiga','Ahli Pythagoras'];
function playerLevel(){const lv=Math.min(11,1+Math.floor(S.xp/100));return{lv,rank:RANKS[Math.min(RANKS.length-1,Math.floor(S.xp/150))]};}

/* ========== 3. SUARA (Web Audio API, tanpa file eksternal) ========== */
const Sound={ctx:null,master:null,timer:null,step:0,
 init(){if(!this.ctx){const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return false;this.ctx=new AC();this.master=this.ctx.createGain();this.master.gain.value=.9;this.master.connect(this.ctx.destination);}if(this.ctx.state==='suspended')this.ctx.resume();return true;},
 tone(f,d=.15,type='sine',v=.12,w=0){if(!this.ctx)return;const t=this.ctx.currentTime+w;const o=this.ctx.createOscillator(),g=this.ctx.createGain();o.type=type;o.frequency.setValueAtTime(f,t);g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(v,t+.015);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(this.master);o.start(t);o.stop(t+d+.05);},
 click(){if(!S.sound.click||!this.init())return;this.tone(720,.07,'triangle',.09);},
 sparkle(){if(!S.sound.click||!this.init())return;[1200,1500,1800].forEach((f,i)=>this.tone(f,.12,'sine',.05,i*.05));},
 correct(){if(!S.sound.correct||!this.init())return;[523,659,784,1047].forEach((f,i)=>this.tone(f,.22,'triangle',.13,i*.08));},
 wrong(){if(!S.sound.wrong||!this.init())return;this.tone(240,.22,'square',.05);this.tone(180,.32,'square',.05,.16);},
 fanfare(){if(!S.sound.correct||!this.init())return;[523,523,659,784,659,784,1047].forEach((f,i)=>this.tone(f,.28,'triangle',.13,i*.12));},
 startMusic(){if(!S.sound.music||this.timer||!this.init())return;const mel=[523,659,784,659,587,698,880,698,523,659,784,1047,988,784,659,587];const bass=[131,131,175,175,147,147,196,196];this.timer=setInterval(()=>{const i=this.step++;if(i%4!==3)this.tone(mel[i%mel.length],.28,'triangle',.03);if(i%2===0)this.tone(bass[(i/2|0)%bass.length],.5,'sine',.045);},330);},
 stopMusic(){clearInterval(this.timer);this.timer=null;}
};

/* ========== 4. UI HELPER ========== */
function toast(msg,ms=2600){const t=$('#toast');t.textContent=msg;t.classList.add('show');clearTimeout(toast._t);toast._t=setTimeout(()=>t.classList.remove('show'),ms);}
function floatXP(text,srcEl){const d=el('div','xp-float',text);let x=innerWidth/2,y=innerHeight/2;if(srcEl&&srcEl.getBoundingClientRect){const r=srcEl.getBoundingClientRect();x=r.left+r.width/2;y=Math.min(Math.max(r.top+30,80),innerHeight-80);}d.style.left=x+'px';d.style.top=y+'px';document.body.appendChild(d);setTimeout(()=>d.remove(),1600);}
function confetti(n=80){const colors=['#ff6b6b','#ffd43b','#51cf66','#339af0','#cc5de8','#ff922b'];for(let i=0;i<n;i++){const c=el('i','confetti');c.style.left=Math.random()*100+'vw';c.style.background=colors[i%colors.length];c.style.animationDuration=(2+Math.random()*2)+'s';c.style.animationDelay=(Math.random()*.7)+'s';document.body.appendChild(c);setTimeout(()=>c.remove(),5200);}}
function openModal(id){$('#'+id).classList.add('open');}
function closeModal(id){$('#'+id).classList.remove('open');}
function confirmBox(title,msg,okText='Ya',cancelText='Batal',danger=false){return new Promise(res=>{$('#confirmTitle').textContent=title;$('#confirmMsg').innerHTML=msg;const ok=$('#confirmOk'),no=$('#confirmCancel');ok.textContent=okText;no.textContent=cancelText;ok.className='btn '+(danger?'btn-red':'btn-green');openModal('modal-confirm');const done=v=>{closeModal('modal-confirm');ok.onclick=no.onclick=null;res(v);};ok.onclick=()=>done(true);no.onclick=()=>done(false);});}
function profSay(html,who='Professor Pythagoras'){return `<div class="dialog"><svg class="avatar" viewBox="0 0 120 160"><use href="#prof"/></svg><div class="bubble"><div class="who">${who}</div><div>${html}</div></div></div>`;}

/* ========== 5. SENI SVG ========== */
let UID=0;
const r1=n=>Math.round(n*10)/10;
const pt=p=>r1(p[0])+','+r1(p[1]);
function unitVec(P,V){const dx=P[0]-V[0],dy=P[1]-V[1],l=Math.hypot(dx,dy)||1;return[dx/l,dy/l];}
function raMark(V,P,Q,s=14,color='#e03131',w=2.5){const u=unitVec(P,V),v=unitVec(Q,V);const p1=[V[0]+u[0]*s,V[1]+u[1]*s],p2=[p1[0]+v[0]*s,p1[1]+v[1]*s],p3=[V[0]+v[0]*s,V[1]+v[1]*s];return `<path d="M${pt(p1)} L${pt(p2)} L${pt(p3)}" fill="none" stroke="${color}" stroke-width="${w}"/>`;}

/* --- Ikon wilayah (berpusat di 0,0) --- */
function villageIcon(){return `<g><rect x="-50" y="-10" width="42" height="36" fill="#ffe8cc" stroke="#5c3a1a" stroke-width="3"/><polygon points="-56,-10 -2,-10 -56,-48" fill="#e03131" stroke="#5c3a1a" stroke-width="3" stroke-linejoin="round"/><rect x="-38" y="6" width="13" height="20" fill="#8b5a2b"/><rect x="5" y="-4" width="44" height="30" fill="#fff3bf" stroke="#5c3a1a" stroke-width="3"/><polygon points="0,-4 55,-4 55,-38" fill="#1971c2" stroke="#5c3a1a" stroke-width="3" stroke-linejoin="round"/><rect x="15" y="4" width="11" height="11" fill="#a5d8ff" stroke="#5c3a1a" stroke-width="2"/><rect x="32" y="8" width="10" height="18" fill="#8b5a2b"/></g>`;}
function forestIcon(){return `<g><rect x="-42" y="0" width="8" height="26" fill="#8b5a2b"/><circle cx="-38" cy="-12" r="22" fill="#2b8a3e" stroke="#1b5e20" stroke-width="3"/><rect x="30" y="2" width="8" height="24" fill="#8b5a2b"/><circle cx="34" cy="-8" r="18" fill="#37b24d" stroke="#1b5e20" stroke-width="3"/><rect x="-5" y="-6" width="10" height="32" fill="#8b5a2b"/><polygon points="0,-60 -28,-4 28,-4" fill="#2f9e44" stroke="#1b5e20" stroke-width="3" stroke-linejoin="round"/><use href="#crystal" x="8" y="2" width="18" height="24" style="color:#63e6be" class="sparkle"/><use href="#crystal" x="-26" y="6" width="14" height="19" style="color:#b197fc" class="sparkle"/></g>`;}
function bridgeIcon(){return `<g><path d="M-62 12 Q0 30 62 12 L62 32 Q0 50 -62 32z" fill="#4dabf7"/><rect x="-62" y="-4" width="22" height="34" rx="4" fill="#a9734a" stroke="#5c3a1a" stroke-width="3"/><rect x="40" y="-4" width="22" height="34" rx="4" fill="#a9734a" stroke="#5c3a1a" stroke-width="3"/><path d="M-42 -20 Q0 -6 42 -20" stroke="#8b5a2b" stroke-width="3" fill="none"/><line x1="-42" y1="-24" x2="-42" y2="-2" stroke="#5c3a1a" stroke-width="4"/><line x1="42" y1="-24" x2="42" y2="-2" stroke="#5c3a1a" stroke-width="4"/><rect x="-40" y="-4" width="12" height="7" fill="#d4a373" stroke="#5c3a1a" stroke-width="2"/><rect x="-26" y="-2" width="12" height="7" fill="#d4a373" stroke="#5c3a1a" stroke-width="2"/><rect x="16" y="-2" width="12" height="7" fill="#d4a373" stroke="#5c3a1a" stroke-width="2"/><rect x="-4" y="16" width="12" height="7" fill="#d4a373" stroke="#5c3a1a" stroke-width="2" transform="rotate(30 2 19)"/></g>`;}
function mountainIcon(){return `<g><polygon points="8,30 42,-22 76,30" fill="#9775fa" stroke="#3b2a7a" stroke-width="3" stroke-linejoin="round"/><polygon points="-62,30 -10,-56 42,30" fill="#7950f2" stroke="#3b2a7a" stroke-width="3" stroke-linejoin="round"/><polygon points="-10,-56 -25,-31 -17,-35 -10,-27 -2,-35 5,-31" fill="#fff"/><text x="-10" y="16" font-size="28" fill="#ffd43b" font-weight="bold" text-anchor="middle" font-family="Fredoka" stroke="#3b2a7a" stroke-width="1.5">?</text></g>`;}
function castleIcon(){return `<g><rect x="-40" y="-20" width="80" height="50" fill="#ced4da" stroke="#495057" stroke-width="3"/><path d="M-40 -20 v-8 h10 v8 h10 v-8 h10 v8 h10 v-8 h10 v8 h10 v-8 h10 v8" fill="#ced4da" stroke="#495057" stroke-width="3"/><rect x="-58" y="-46" width="24" height="76" fill="#adb5bd" stroke="#495057" stroke-width="3"/><polygon points="-62,-46 -46,-72 -30,-46" fill="#c92a2a" stroke="#5c3a1a" stroke-width="3" stroke-linejoin="round"/><rect x="34" y="-46" width="24" height="76" fill="#adb5bd" stroke="#495057" stroke-width="3"/><polygon points="30,-46 46,-72 62,-46" fill="#c92a2a" stroke="#5c3a1a" stroke-width="3" stroke-linejoin="round"/><path d="M-12 30 v-22 a12 12 0 0 1 24 0 v22z" fill="#5c3a1a"/><line x1="0" y1="-28" x2="0" y2="-52" stroke="#5c3a1a" stroke-width="3"/><polygon points="0,-52 18,-46 0,-40" fill="#ffd43b" stroke="#5c3a1a" stroke-width="2"/><rect x="-50" y="-30" width="8" height="10" fill="#495057"/><rect x="42" y="-30" width="8" height="10" fill="#495057"/></g>`;}
function dragonG(){return `<g><path d="M-14 -6 Q-40 -46 -2 -26 Q6 -48 14 -10" fill="#69db7c" stroke="#1b5e20" stroke-width="3" stroke-linejoin="round"/><path d="M-34 2 L-58 12 L-46 -4" fill="#40c057" stroke="#1b5e20" stroke-width="3" stroke-linejoin="round"/><ellipse cx="0" cy="0" rx="34" ry="15" fill="#40c057" stroke="#1b5e20" stroke-width="3"/><circle cx="36" cy="-12" r="13" fill="#40c057" stroke="#1b5e20" stroke-width="3"/><path d="M30 -24 l-3 -9 l8 6z M40 -24 l2 -9 l5 8z" fill="#ffd43b" stroke="#1b5e20" stroke-width="1.5"/><circle cx="40" cy="-14" r="3.5" fill="#fff"/><circle cx="41" cy="-14" r="1.8" fill="#000"/><path d="M44 -6 q6 2 9 -2" stroke="#1b5e20" stroke-width="2" fill="none"/></g>`;}
const ICONS={1:villageIcon,2:forestIcon,3:bridgeIcon,4:mountainIcon,5:castleIcon};
function treeG(x,y,s=1){return `<g transform="translate(${x} ${y}) scale(${s})"><rect x="-4" y="0" width="8" height="18" fill="#8b5a2b"/><circle cx="0" cy="-8" r="16" fill="#2f9e44" stroke="#1b5e20" stroke-width="3"/></g>`;}

/* --- Latar banner level --- */
function sceneSVG(n){
 if(n===3)return bridgeScene(bridgeCount(),-1,S.completed.includes(3));
 const bg={1:['#a5d8ff','#e7f5ff','#8ce99a','#51cf66'],2:['#38d9a9','#c3fae8','#2f9e44','#2b8a3e'],4:['#b197fc','#e5dbff','#9775fa','#7048e8'],5:['#ff922b','#ffe8cc','#868e96','#495057']}[n];
 const id='sc'+(++UID);
 const props={
  1:`<g transform="translate(330 128)">${villageIcon()}</g><g transform="translate(560 140) scale(.8)">${villageIcon()}</g>${treeG(450,140,1)}${treeG(700,145,.9)}${treeG(230,150,.8)}`,
  2:`<g transform="translate(300 130)">${forestIcon()}</g><g transform="translate(480 138) scale(.9)">${forestIcon()}</g><g transform="translate(660 135)">${forestIcon()}</g><use href="#crystal" x="400" y="40" width="24" height="30" style="color:#ffd43b" class="sparkle"/><use href="#crystal" x="580" y="30" width="20" height="25" style="color:#ff8787" class="sparkle"/>`,
  4:`<g transform="translate(330 120) scale(1.3)">${mountainIcon()}</g><g transform="translate(580 125) scale(1.1)">${mountainIcon()}</g><path d="M180 160 Q300 120 420 150" stroke="#fff" stroke-width="10" opacity=".35" fill="none"/><path d="M480 165 Q620 130 780 160" stroke="#fff" stroke-width="10" opacity=".35" fill="none"/>`,
  5:`<g transform="translate(470 112) scale(1.3)">${castleIcon()}</g><g transform="translate(680 60) scale(.9)" class="bobbing">${dragonG()}</g><use href="#crystal" x="456" y="10" width="28" height="35" style="color:#fcc419" class="sparkle"/>`
 }[n];
 return `<svg viewBox="0 0 800 200" preserveAspectRatio="xMidYMid slice" role="img" aria-label="${LEVELS[n-1].name}"><defs><linearGradient id="${id}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${bg[0]}"/><stop offset="1" stop-color="${bg[1]}"/></linearGradient></defs><rect width="800" height="200" fill="url(#${id})"/><circle cx="740" cy="40" r="24" fill="#ffe066" opacity=".9"/><path d="M0 150 Q200 112 400 145 T800 140 V200 H0z" fill="${bg[2]}"/><path d="M0 176 Q250 152 500 172 T800 168 V200 H0z" fill="${bg[3]}"/>${props}<use href="#alex" x="40" y="72" width="78" height="104" class="scene-alex"/></svg>`;
}

/* --- Adegan jembatan Level 3 (papan bertambah saat misi benar) --- */
const L3KEYS=['L3.A','L3.B','L3.C1','L3.C2','L3.C3','L3.C4'];
function bridgeCount(){return L3KEYS.filter(k=>S.awarded[k]!=null).length;}
function bridgeScene(count,newIdx,crossed){
 const id='br'+(++UID);let planks='';
 for(let i=0;i<6;i++){const x=240+i*54,cx=x+27,t=(cx-230)/340,y=(1-t)*(1-t)*120+2*(1-t)*t*158+t*t*120;
  planks+= i<count?`<rect class="plank ${i===newIdx?'new':''}" x="${x+2}" y="${r1(y-6)}" width="50" height="13" rx="3" fill="#d4a373" stroke="#5c3a1a" stroke-width="3"/>`:`<rect x="${x+2}" y="${r1(y-6)}" width="50" height="13" rx="3" fill="none" stroke="#fff" stroke-width="2.5" stroke-dasharray="6 5"/>`;}
 return `<svg viewBox="0 0 800 200" preserveAspectRatio="xMidYMid slice" role="img" aria-label="Broken Bridge"><defs><linearGradient id="${id}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#74c0fc"/><stop offset="1" stop-color="#e7f5ff"/></linearGradient></defs><rect width="800" height="200" fill="url(#${id})"/><polygon points="250,200 330,80 410,200" fill="#a5d8ff"/><polygon points="380,200 480,60 580,200" fill="#bac8ff"/><rect x="0" y="165" width="800" height="35" fill="#339af0"/><path d="M240 178 q20 -6 40 0 t40 0 t40 0 t40 0 t40 0 t40 0 t40 0 t40 0" stroke="#d0ebff" stroke-width="3" fill="none"/><polygon points="0,118 232,118 250,200 0,200" fill="#a9734a" stroke="#5c3a1a" stroke-width="3"/><polygon points="568,118 800,118 800,200 550,200" fill="#a9734a" stroke="#5c3a1a" stroke-width="3"/><rect x="0" y="110" width="232" height="12" fill="#51cf66"/><rect x="568" y="110" width="232" height="12" fill="#51cf66"/><line x1="232" y1="80" x2="232" y2="122" stroke="#5c3a1a" stroke-width="6"/><line x1="568" y1="80" x2="568" y2="122" stroke="#5c3a1a" stroke-width="6"/><path d="M232 84 Q400 128 568 84" stroke="#8b5a2b" stroke-width="3.5" fill="none"/><path d="M230 118 Q400 162 570 118" stroke="#8b5a2b" stroke-width="3" fill="none" stroke-dasharray="${count>=6?'0':'10 8'}"/>${planks}${treeG(60,95,1)}${treeG(740,95,1)}<use href="#alex" x="120" y="18" width="70" height="94" class="bridge-alex ${crossed?'crossed':''}"/><text x="400" y="34" text-anchor="middle" font-family="Fredoka" font-weight="700" font-size="22" fill="#5c3a1a">Papan jembatan: ${count}/6</text></svg>`;
}

/* --- Ilustrasi pulau di beranda --- */
function homeIslandSVG(){return `<svg class="island" viewBox="0 0 600 470" role="img" aria-label="Math Island"><ellipse cx="300" cy="300" rx="290" ry="150" fill="#74c0fc" opacity=".55"/><path d="M60 300 Q40 200 160 170 Q260 110 380 140 Q520 130 555 240 Q585 360 450 400 Q320 440 180 410 Q70 390 60 300z" fill="#ffe8a3" stroke="#ffe8a3" stroke-width="24" stroke-linejoin="round"/><path d="M60 300 Q40 200 160 170 Q260 110 380 140 Q520 130 555 240 Q585 360 450 400 Q320 440 180 410 Q70 390 60 300z" fill="#8ce99a" stroke="#51cf66" stroke-width="6"/><path d="M420 170 Q360 260 330 330 Q315 380 330 430" stroke="#4dabf7" stroke-width="16" fill="none" stroke-linecap="round"/><g transform="translate(440 210) scale(1.2)">${mountainIcon()}</g><g transform="translate(300 160) scale(1.05)">${castleIcon()}</g><g transform="translate(190 260) scale(.9)">${forestIcon()}</g><g transform="translate(450 330) scale(.8)">${villageIcon()}</g><g transform="translate(330 350) scale(.7)">${bridgeIcon()}</g><g transform="translate(140 110) scale(.6)" class="bobbing">${dragonG()}</g>${[[90,60,'#ff6b6b'],[230,40,'#20c997'],[380,50,'#339af0'],[500,80,'#9775fa'],[540,170,'#fcc419']].map(([x,y,c],i)=>`<use href="#crystal" x="${x}" y="${y}" width="30" height="38" style="color:${c};animation-delay:${i*.3}s" class="sparkle"/>`).join('')}</svg>`;}

/* --- Adegan cerita --- */
function storySceneSVG(){const cols=['#ff6b6b','#20c997','#339af0','#9775fa','#fcc419'];const fly=[[-260,-60],[-150,90],[0,-90],[160,90],[270,-50]];return `<svg viewBox="0 0 800 300" role="img" aria-label="Cerita Math Island"><defs><linearGradient id="stSky" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#4dabf7"/><stop offset="1" stop-color="#d0ebff"/></linearGradient></defs><rect width="800" height="300" fill="url(#stSky)"/><ellipse cx="400" cy="280" rx="380" ry="60" fill="#339af0"/><path d="M150 270 Q200 190 400 185 Q600 190 650 270z" fill="#8ce99a" stroke="#51cf66" stroke-width="5"/><g transform="translate(400 190) scale(1.1)">${castleIcon()}</g>${treeG(220,240,1)}${treeG(590,240,1)}${cols.map((c,i)=>`<use href="#crystal" class="st-crystal sparkle" x="${360+i*18}" y="60" width="26" height="33" style="color:${c}" data-fx="${fly[i][0]}" data-fy="${fly[i][1]}"/>`).join('')}<g class="st-hero"><use href="#alex" x="40" y="130" width="110" height="147"/></g><g class="st-hero"><use href="#prof" x="650" y="125" width="115" height="153"/></g></svg>`;}

/* --- Peta Math Island --- */
const ISLAND='M90 380 Q50 220 200 160 Q330 80 520 110 Q700 60 860 130 Q980 200 950 380 Q920 540 700 555 Q520 590 330 560 Q120 550 90 380Z';
const MAP_POS=[[170,430],[340,260],[540,440],[705,215],[850,385]];
function mapBase(){return `<defs><pattern id="waves" width="60" height="30" patternUnits="userSpaceOnUse"><path d="M0 15 Q15 5 30 15 T60 15" fill="none" stroke="rgba(255,255,255,.35)" stroke-width="3"/></pattern></defs><rect width="1000" height="600" fill="#339af0"/><rect width="1000" height="600" fill="url(#waves)"/><path d="${ISLAND}" fill="#ffe8a3" stroke="#ffe8a3" stroke-width="40" stroke-linejoin="round"/><path d="${ISLAND}" fill="#8ce99a" stroke="#51cf66" stroke-width="6"/><path d="M730 110 Q640 260 560 400 Q520 470 500 600" fill="none" stroke="#4dabf7" stroke-width="30" stroke-linecap="round"/><path d="M730 110 Q640 260 560 400 Q520 470 500 600" fill="none" stroke="#a5d8ff" stroke-width="6" stroke-dasharray="20 30"/><path d="M170 430 Q250 330 340 260 Q470 280 540 440 Q620 330 705 215 Q820 260 850 385" fill="none" stroke="#fff8e7" stroke-width="10" stroke-dasharray="4 18" stroke-linecap="round"/>${treeG(250,200,1)}${treeG(430,170,1.1)}${treeG(470,210,.9)}${treeG(620,480,1)}${treeG(300,480,1.1)}${treeG(760,490,.9)}${treeG(900,250,.9)}${treeG(140,330,.9)}${treeG(420,360,.8)}<ellipse cx="80" cy="80" rx="60" ry="18" fill="#fff" opacity=".7"/><ellipse cx="930" cy="560" rx="50" ry="14" fill="#fff" opacity=".6"/>`;}
function mapNode(l,pos,st){const[x,y]=pos;return `<g class="map-node ${st}" data-level="${l.id}" transform="translate(${x} ${y})" role="button" tabindex="0" aria-label="Level ${l.id} ${l.name} (${st==='done'?'selesai':st==='open'?'terbuka':'terkunci'})"><ellipse cx="0" cy="34" rx="70" ry="16" fill="rgba(0,0,0,.18)"/><ellipse class="ring" cx="0" cy="32" rx="68" ry="20" fill="none" stroke="${st==='open'?'#ffd43b':'transparent'}" stroke-width="6"/><g class="node-art">${ICONS[l.id]()}</g><g transform="translate(0 70)"><rect x="-92" y="-19" width="184" height="36" rx="12" fill="#fff8e7" stroke="#5c3a1a" stroke-width="3"/><text y="7" text-anchor="middle" class="node-label">${l.id}. ${l.name}</text></g><g transform="translate(56 -44)"><circle r="21" fill="${st==='done'?'#51cf66':st==='open'?'#ffd43b':'#adb5bd'}" stroke="#5c3a1a" stroke-width="3"/><text y="8" text-anchor="middle" font-size="21">${st==='done'?'✔':st==='open'?'★':'🔒'}</text></g>${st==='done'?`<use href="#crystal" x="-78" y="-66" width="28" height="35" style="color:${l.color}" class="sparkle"/>`:''}</g>`;}

/* --- Figur segitiga 3 persegi (Level 2, Buku) ---
   a = sisi tegak, b = sisi alas (satuan). Skala proporsional sesuai ukuran. */
function pythFigure(a,b,o={}){
 const id='pf'+(++UID),c=Math.hypot(a,b);
 const pad=Math.max(1.3,(a+b)*.12);
 const minX=-a-pad,minY=-(a+b)-pad,W=2*a+b+2*pad,H=a+2*b+2*pad;
 const C=[0,0],A=[0,-a],B=[b,0];
 const fs=Math.max(.55,(a+b)*.075),sw=Math.max(.05,(a+b)*.011);
 const deg=Math.atan2(a,b)*180/Math.PI;
 const P=p=>p.map(v=>+v.toFixed(3)).join(',');
 const poly=ps=>ps.map(P).join(' ');
 const sqs=[
  {k:'a',n:a,P0:C,e1:[0,-1],e2:[-1,0],fill:'#a5d8ff',stroke:'#1864ab'},
  {k:'b',n:b,P0:C,e1:[1,0],e2:[0,1],fill:'#b2f2bb',stroke:'#2b8a3e'},
  {k:'c',n:c,P0:A,e1:[b/c,a/c],e2:[a/c,-b/c],fill:'#ffd8a8',stroke:'#d9480f'}];
 let defs=`<defs><pattern id="${id}g" width="1" height="1" patternUnits="userSpaceOnUse"><path d="M1 0H0V1" fill="none" stroke="rgba(0,0,0,.3)" stroke-width="${sw*.6}"/></pattern><pattern id="${id}h" width="1" height="1" patternUnits="userSpaceOnUse" patternTransform="translate(0 ${-a}) rotate(${deg})"><path d="M1 0H0V1" fill="none" stroke="rgba(0,0,0,.3)" stroke-width="${sw*.6}"/></pattern></defs>`;
 const sqHTML=sqs.map(q=>{const n=q.n,P0=q.P0;const p2=[P0[0]+q.e1[0]*n,P0[1]+q.e1[1]*n],p3=[p2[0]+q.e2[0]*n,p2[1]+q.e2[1]*n],p4=[P0[0]+q.e2[0]*n,P0[1]+q.e2[1]*n];const ctr=[(P0[0]+p3[0])/2,(P0[1]+p3[1])/2];
  let cells='';if(o.cells&&Math.abs(n-Math.round(n))<1e-9){for(let i=0;i<n;i++)for(let j=0;j<n;j++){const q0=[P0[0]+q.e1[0]*i+q.e2[0]*j,P0[1]+q.e1[1]*i+q.e2[1]*j];cells+=`<polygon class="cell" style="animation-delay:${((i*Math.round(n)+j)*.05).toFixed(2)}s" points="${poly([q0,[q0[0]+q.e1[0],q0[1]+q.e1[1]],[q0[0]+q.e1[0]+q.e2[0],q0[1]+q.e1[1]+q.e2[1]],[q0[0]+q.e2[0],q0[1]+q.e2[1]]])}"/>`;}}
  const showA=o.areas===true||(Array.isArray(o.areas)&&o.areas.includes(q.k));
  const txt=showA?(fmt(n*n)+(o.unit?' '+o.unit+'²':'')):(o.qmark?'?':'');
  return `<g class="sq" data-sq="${q.k}"><polygon points="${poly([P0,p2,p3,p4])}" fill="${q.fill}"/><polygon points="${poly([P0,p2,p3,p4])}" fill="url(#${id}${q.k==='c'?'h':'g'})"/>${cells}<polygon points="${poly([P0,p2,p3,p4])}" fill="none" stroke="${q.stroke}" stroke-width="${sw*1.8}" stroke-linejoin="round"/><text class="sq-txt" x="${ctr[0].toFixed(3)}" y="${ctr[1].toFixed(3)}" font-size="${(fs*1.2).toFixed(3)}" text-anchor="middle" dominant-baseline="central" fill="${q.stroke}" stroke-width="${(fs*.22).toFixed(3)}">${txt}</text></g>`;}).join('');
 const m=Math.min(.5,a*.25,b*.25);
 const L=o.labels||{a:String(a),b:String(b),c:fmt(c)};
 const mid=[b/2,-a/2],inw=[-a/c,b/c];
 const lfs=fs*.85,lst=(fs*.2).toFixed(3);
 const labels=`<text x="${(fs*.3).toFixed(3)}" y="${(-a/2).toFixed(3)}" font-size="${lfs.toFixed(3)}" dominant-baseline="central" fill="#1864ab" stroke-width="${lst}">${L.a}</text><text x="${(b/2).toFixed(3)}" y="${(-fs*.35).toFixed(3)}" font-size="${lfs.toFixed(3)}" text-anchor="middle" fill="#2b8a3e" stroke-width="${lst}">${L.b}</text><text x="${(mid[0]+inw[0]*fs*.9).toFixed(3)}" y="${(mid[1]+inw[1]*fs*.9).toFixed(3)}" font-size="${lfs.toFixed(3)}" text-anchor="middle" dominant-baseline="central" fill="#d9480f" stroke-width="${lst}">${L.c}</text>`;
 return `<svg viewBox="${minX.toFixed(3)} ${minY.toFixed(3)} ${W.toFixed(3)} ${H.toFixed(3)}" class="pyth-svg" role="img" aria-label="Segitiga siku-siku dengan persegi pada setiap sisi">${defs}${sqHTML}<polygon points="${poly([C,A,B])}" fill="#fff3bf" stroke="#5c3a1a" stroke-width="${sw*2}" stroke-linejoin="round"/><path d="M0 ${-m} H${m} V0" fill="none" stroke="#e03131" stroke-width="${sw*1.3}"/>${labels}</svg>`;
}

/* --- Segitiga siku-siku berlabel (siku-siku di kiri bawah). Proporsional dengan a & b --- */
function triangleSVG(o){
 const a=o.a,b=o.b,W=o.w||360,H=o.h||250,pad=o.pad||62;
 const s=Math.min((W-2*pad)/b,(H-2*pad)/a);
 const tw=b*s,th=a*s,ox=(W-tw)/2+(o.shift||0),oy=(H+th)/2;
 const C=[ox,oy],B=[ox+tw,oy],A=[ox,oy-th];
 const nm=o.names||['A','B','C'],L=o.labels||{},info=o.info||{};
 const len=Math.hypot(tw,th),nx=th/len,ny=-tw/len,mid=[(A[0]+B[0])/2,(A[1]+B[1])/2];
 const col=k=>o.colors&&o.colors[k]?o.colors[k]:(o.unknown===k?'#e03131':'#5c3a1a');
 const side=(k,P,Q)=>`<g class="side-g" data-side="${k}" ${info[k]?`data-info="${esc(info[k])}"`:''}><line class="side-hit" x1="${r1(P[0])}" y1="${r1(P[1])}" x2="${r1(Q[0])}" y2="${r1(Q[1])}"/><line class="side" x1="${r1(P[0])}" y1="${r1(P[1])}" x2="${r1(Q[0])}" y2="${r1(Q[1])}" stroke="${col(k)}"/></g>`;
 const m=Math.min(16,tw/4,th/4);
 const lab=(k,x,y,anchor,base)=>L[k]?`<text class="slab ${o.unknown===k?'unk':''}" x="${r1(x)}" y="${r1(y)}" text-anchor="${anchor}" dominant-baseline="${base}">${L[k]}</text>`:'';
 return `<svg viewBox="0 0 ${W} ${H}" class="tri-svg ${o.clickable?'clickable':''}" role="img" aria-label="Segitiga siku-siku"><polygon points="${pt(A)} ${pt(B)} ${pt(C)}" fill="${o.fill||'#fff3bf'}"/>${side('a',A,C)}${side('b',C,B)}${side('c',A,B)}<path d="M${r1(ox)} ${r1(oy-m)} H${r1(ox+m)} V${r1(oy)}" fill="none" stroke="#e03131" stroke-width="2.5"/><text class="vtx" x="${r1(A[0])}" y="${r1(A[1]-10)}" text-anchor="middle">${nm[0]}</text><text class="vtx" x="${r1(B[0]+8)}" y="${r1(B[1]+20)}">${nm[1]}</text><text class="vtx" x="${r1(C[0]-8)}" y="${r1(C[1]+20)}" text-anchor="end">${nm[2]}</text>${lab('a',ox-12,oy-th/2,'end','central')}${lab('b',ox+tw/2,oy+24,'middle','central')}${lab('c',mid[0]+nx*16,mid[1]+ny*16,'start','auto')}</svg>`;
}
function bindTriInfo(container,infoEl){$$('.side-g[data-info]',container).forEach(g=>{g.addEventListener('click',()=>{$$('.side-g',container).forEach(x=>x.classList.remove('pick-ok'));g.classList.add('pick-ok');infoEl.textContent='👉 '+g.dataset.info;Sound.sparkle();});});}

/* --- Segitiga dari besar sudut (Level 1) --- */
function angleTriSVG(al,be){const ga=180-al-be,R=Math.PI/180;const len=Math.sin(be*R)/Math.sin(ga*R);let P=[[0,0],[1,0],[len*Math.cos(al*R),-len*Math.sin(al*R)]];const xs=P.map(p=>p[0]),ys=P.map(p=>p[1]);const mnx=Math.min(...xs),mxx=Math.max(...xs),mny=Math.min(...ys),mxy=Math.max(...ys);const s=Math.min(150/(mxx-mnx),105/(mxy-mny));const offx=25+(150-(mxx-mnx)*s)/2,offy=22+(105-(mxy-mny)*s)/2;P=P.map(p=>[offx+(p[0]-mnx)*s,offy+(p[1]-mny)*s]);const angs=[al,be,ga];const cen=[(P[0][0]+P[1][0]+P[2][0])/3,(P[0][1]+P[1][1]+P[2][1])/3];let marks='';angs.forEach((ag,i)=>{const V=P[i],u=unitVec(cen,V);if(ag===90)marks+=raMark(V,P[(i+1)%3],P[(i+2)%3],12);const d=ag<40?34:26;marks+=`<text x="${r1(V[0]+u[0]*d)}" y="${r1(V[1]+u[1]*d)}" text-anchor="middle" dominant-baseline="central" class="ang ${ag===90?'r':''}">${ag}°</text>`;});return `<svg viewBox="0 0 200 150"><polygon points="${P.map(pt).join(' ')}" fill="#fff3bf" stroke="#5c3a1a" stroke-width="3" stroke-linejoin="round"/>${marks}</svg>`;}

/* --- Ilustrasi kontekstual (proporsional) --- */
const lbl=(v,isUnk,u)=>isUnk?'?':fmt(v)+' '+u;
function illLadder(o){const u=o.unit||'m',gy=230,wx=260;const s=Math.min(200/o.d,190/o.h);const fx=wx-o.d*s,ty=gy-o.h*s;const vx=wx-fx,vy=ty-gy,L=Math.hypot(vx,vy),nx=-vy/L,ny=vx/L;let rungs='';const N=Math.max(4,Math.round(L/20));for(let i=1;i<N;i++){const t=i/N,x=fx+vx*t,y=gy+vy*t;rungs+=`<line x1="${r1(x-nx*7)}" y1="${r1(y-ny*7)}" x2="${r1(x+nx*7)}" y2="${r1(y+ny*7)}" stroke="#8b5a2b" stroke-width="4"/>`;}let bricks='';for(let y=40;y<230;y+=20)bricks+=`<line x1="260" y1="${y}" x2="300" y2="${y}" stroke="#c92a2a" stroke-width="1.5"/>`;const mx=(fx+wx)/2,my=(gy+ty)/2;
 return `<svg viewBox="0 0 400 270" class="ill" role="img" aria-label="Ilustrasi tangga bersandar pada tembok"><rect width="400" height="270" fill="#e7f5ff"/><rect x="0" y="230" width="400" height="40" fill="#8ce99a"/><line x1="0" y1="230" x2="400" y2="230" stroke="#2f9e44" stroke-width="3"/><rect x="260" y="20" width="40" height="210" fill="#ffa8a8" stroke="#5c3a1a" stroke-width="3"/>${bricks}<line x1="${r1(fx-nx*7)}" y1="${r1(gy-ny*7)}" x2="${r1(wx-nx*7)}" y2="${r1(ty-ny*7)}" stroke="#8b5a2b" stroke-width="5" stroke-linecap="round"/><line x1="${r1(fx+nx*7)}" y1="${r1(gy+ny*7)}" x2="${r1(wx+nx*7)}" y2="${r1(ty+ny*7)}" stroke="#8b5a2b" stroke-width="5" stroke-linecap="round"/>${rungs}<path d="M248 230 V218 H260" fill="none" stroke="#e03131" stroke-width="2.5"/><line x1="${r1(fx)}" y1="246" x2="260" y2="246" stroke="#1864ab" stroke-width="2" stroke-dasharray="5 4"/><text x="${r1((fx+260)/2)}" y="262" text-anchor="middle" class="${o.unk==='d'?'unk':''}">${lbl(o.d,o.unk==='d',u)}</text><line x1="312" y1="${r1(ty)}" x2="312" y2="230" stroke="#1864ab" stroke-width="2" stroke-dasharray="5 4"/><text x="318" y="${r1((ty+230)/2)}" dominant-baseline="central" class="${o.unk==='h'?'unk':''}">${lbl(o.h,o.unk==='h',u)}</text><text x="${r1(mx-nx*26)}" y="${r1(my-ny*26)}" text-anchor="end" class="${o.unk==='l'?'unk':''}">${lbl(o.l,o.unk==='l',u)}</text></svg>`;}
function illCable(o,tree){const u=o.unit||'m',gy=230,px=tree?120:110;const s=Math.min(220/o.d,180/o.h);const top=gy-o.h*s,sx=px+o.d*s;const vx=sx-px,vy=gy-top,L=Math.hypot(vx,vy),ox=vy/L,oy=-vx/L;const mx=(px+sx)/2,my=(top+gy)/2;
 const obj=tree?`<rect x="${px-7}" y="${r1(top)}" width="14" height="${r1(gy-top)}" fill="#8b5a2b" stroke="#5c3a1a" stroke-width="2"/><circle cx="${px-22}" cy="${r1(top+26)}" r="22" fill="#37b24d" stroke="#1b5e20" stroke-width="3"/><circle cx="${px+20}" cy="${r1(top+22)}" r="20" fill="#2f9e44" stroke="#1b5e20" stroke-width="3"/><circle cx="${px}" cy="${r1(top+6)}" r="18" fill="#40c057" stroke="#1b5e20" stroke-width="3"/>`:`<rect x="${px-5}" y="${r1(top)}" width="10" height="${r1(gy-top)}" fill="#868e96" stroke="#343a40" stroke-width="2"/><polygon points="${px+5},${r1(top+4)} ${px+40},${r1(top+14)} ${px+5},${r1(top+24)}" fill="#e03131" stroke="#5c3a1a" stroke-width="2"/>`;
 return `<svg viewBox="0 0 400 270" class="ill" role="img" aria-label="${tree?'Ilustrasi pohon dan tali':'Ilustrasi tiang dan kabel'}"><rect width="400" height="270" fill="#e7f5ff"/><rect x="0" y="230" width="400" height="40" fill="#8ce99a"/><line x1="0" y1="230" x2="400" y2="230" stroke="#2f9e44" stroke-width="3"/>${obj}<line x1="${px}" y1="${r1(top)}" x2="${r1(sx)}" y2="${gy}" stroke="${tree?'#d9480f':'#343a40'}" stroke-width="3.5"/><circle cx="${px}" cy="${r1(top)}" r="4" fill="#5c3a1a"/><polygon points="${r1(sx-6)},230 ${r1(sx+6)},230 ${r1(sx)},242" fill="#5c3a1a"/><path d="M${px+12} 230 V218 H${px}" fill="none" stroke="#e03131" stroke-width="2.5"/><line x1="${px-(tree?34:18)}" y1="${r1(top)}" x2="${px-(tree?34:18)}" y2="230" stroke="#1864ab" stroke-width="2" stroke-dasharray="5 4"/><text x="${px-(tree?40:24)}" y="${r1((top+230)/2)}" text-anchor="end" dominant-baseline="central" class="${o.unk==='h'?'unk':''}">${lbl(o.h,o.unk==='h',u)}</text><text x="${r1((px+sx)/2)}" y="258" text-anchor="middle" class="${o.unk==='d'?'unk':''}">${lbl(o.d,o.unk==='d',u)}</text><text x="${r1(mx+ox*18)}" y="${r1(my+oy*18)}" text-anchor="start" class="${o.unk==='l'?'unk':''}">${lbl(o.l,o.unk==='l',u)}</text></svg>`;}
function illTree(o){return illCable(o,true);}
function illField(o){const u=o.unit||'m';const s=Math.min(290/o.p,175/o.l);const w=o.p*s,h=o.l*s,x0=(400-w)/2+10,y0=(270-h)/2-8;const L=Math.hypot(w,h),nx=h/L,ny=-w/L;let stripes='';for(let i=0;i<w;i+=24)stripes+=`<rect x="${r1(x0+i)}" y="${r1(y0)}" width="${Math.min(12,w-i)}" height="${r1(h)}" fill="#69db7c"/>`;
 return `<svg viewBox="0 0 400 270" class="ill" role="img" aria-label="Ilustrasi lapangan persegi panjang dan diagonalnya"><rect width="400" height="270" fill="#d3f9d8"/><rect x="${r1(x0)}" y="${r1(y0)}" width="${r1(w)}" height="${r1(h)}" fill="#51cf66"/>${stripes}<rect x="${r1(x0)}" y="${r1(y0)}" width="${r1(w)}" height="${r1(h)}" fill="none" stroke="#fff" stroke-width="4"/><line x1="${r1(x0)}" y1="${r1(y0)}" x2="${r1(x0+w)}" y2="${r1(y0+h)}" stroke="#ffd43b" stroke-width="5" stroke-dasharray="10 6"/><path d="M${r1(x0+12)} ${r1(y0+h)} V${r1(y0+h-12)} H${r1(x0)}" fill="none" stroke="#e03131" stroke-width="2.5"/><text x="${r1(x0+w/2)}" y="${r1(y0+h+22)}" text-anchor="middle" class="${o.unk==='p'?'unk':''}">${lbl(o.p,o.unk==='p',u)}</text><text x="${r1(x0-8)}" y="${r1(y0+h/2)}" text-anchor="end" dominant-baseline="central" class="${o.unk==='l'?'unk':''}">${lbl(o.l,o.unk==='l',u)}</text><text x="${r1(x0+w/2+nx*16)}" y="${r1(y0+h/2+ny*16)}" text-anchor="start" class="${o.unk==='d'?'unk':''}">${lbl(o.d,o.unk==='d',u)}</text></svg>`;}
function illTravel(o){const u=o.unit||'km',dx=o.xdir==='barat'?-1:1,dy=o.ydir==='selatan'?1:-1;const s=Math.min(250/o.x,170/o.y);const w=o.x*s,h=o.y*s;const Sx=dx>0?(400-w)/2+10:(400+w)/2+10,Sy=dy<0?(270+h)/2:(270-h)/2;const K=[Sx+dx*w,Sy],E=[K[0],Sy+dy*h],Sp=[Sx,Sy];const mid=[(Sx+E[0])/2,(Sy+E[1])/2],away=unitVec(mid,K);
 return `<svg viewBox="0 0 400 270" class="ill" role="img" aria-label="Ilustrasi peta perjalanan"><rect width="400" height="270" fill="#d8f5a2"/>${treeG(40,240,.7)}${treeG(370,40,.7)}${treeG(360,250,.6)}<g transform="translate(36 40)"><circle r="18" fill="#fff" stroke="#5c3a1a" stroke-width="2"/><polygon points="0,-14 5,0 -5,0" fill="#e03131"/><polygon points="0,14 5,0 -5,0" fill="#868e96"/><text y="-22" text-anchor="middle" style="font-size:13px">U</text></g><line x1="${r1(Sx)}" y1="${r1(Sy)}" x2="${r1(K[0])}" y2="${r1(K[1])}" stroke="#c08552" stroke-width="12" stroke-linecap="round"/><line x1="${r1(K[0])}" y1="${r1(K[1])}" x2="${r1(E[0])}" y2="${r1(E[1])}" stroke="#c08552" stroke-width="12" stroke-linecap="round"/><line x1="${r1(Sx)}" y1="${r1(Sy)}" x2="${r1(E[0])}" y2="${r1(E[1])}" stroke="#e03131" stroke-width="4" stroke-dasharray="9 6"/>${raMark(K,Sp,E,13)}<circle cx="${r1(Sx)}" cy="${r1(Sy)}" r="9" fill="#339af0" stroke="#fff" stroke-width="3"/><circle cx="${r1(E[0])}" cy="${r1(E[1])}" r="9" fill="#e03131" stroke="#fff" stroke-width="3"/><text x="${r1(Sx)}" y="${r1(Sy+(dy<0?28:-16))}" text-anchor="middle" style="font-size:14px">${o.start||'Awal'}</text><text x="${r1(E[0])}" y="${r1(E[1]+(dy<0?-16:28))}" text-anchor="middle" style="font-size:14px">${o.end||'Tujuan'}</text><text x="${r1((Sx+K[0])/2)}" y="${r1(Sy+(dy<0?-12:24))}" text-anchor="middle" class="${o.unk==='x'?'unk':''}">${lbl(o.x,o.unk==='x',u)}</text><text x="${r1(K[0]+dx*12)}" y="${r1((K[1]+E[1])/2)}" text-anchor="${dx>0?'start':'end'}" dominant-baseline="central" class="${o.unk==='y'?'unk':''}">${lbl(o.y,o.unk==='y',u)}</text><text x="${r1(mid[0]+away[0]*22)}" y="${r1(mid[1]+away[1]*22)}" text-anchor="middle" dominant-baseline="central" class="${o.unk==='d'?'unk':''}">${lbl(o.d,o.unk==='d',u)}</text></svg>`;}

/* ========== 6. NAVIGASI & LAYAR ========== */
let current='home',LV=null;
const HUD_SCREENS=['profile','map','level','result','review'];
function updateHUD(){$('#hudXP').textContent=S.xp;$('#hudCrystal').textContent=S.crystals.length;$('#hudTime').textContent=fmtClock(S.timeMs);if(current!=='level'){$('#hudTitle').textContent={map:'🗺️ Peta Math Island',profile:'👤 Profil Petualang',result:'🏆 Hasil Akhir',review:'📋 Pembahasan'}[current]||'Math Island';}}
function show(name){$$('.screen').forEach(s=>s.classList.toggle('active',s.id==='screen-'+name));current=name;const hud=HUD_SCREENS.includes(name);$('#hud').classList.toggle('hidden',!hud);document.body.classList.toggle('has-hud',hud);window.scrollTo({top:0});if(name==='map'){S.lastScreen='map';S.lastLevel=null;save();}updateHUD();}
function inUnfinishedLevel(){return current==='level'&&LV&&!LV.finished&&!S.completed.includes(LV.n);}
async function navigate(target){
 if(inUnfinishedLevel()){const ok=await confirmBox('Tinggalkan misi?','Misi di level ini belum selesai. Aktivitas yang sudah selesai <b>tetap tersimpan</b>, tetapi soal yang sedang dikerjakan akan diulang dari awal.','Ya, tinggalkan','Tetap bermain');if(!ok)return;}
 if((target==='map'||target==='result'||target==='review')&&!S.name){toast('Isi nama pemain terlebih dahulu ya!');renderProfile();show('profile');return;}
 LV=null;
 if(target==='home'){renderHome();show('home');}
 else if(target==='map'){renderMap();show('map');}
 else if(target==='profile'){renderProfile();show('profile');}
 else if(target==='result'){renderResult();show('result');}
 else if(target==='review'){renderReview();show('review');}
}
async function transitionTo(text,fn){const t=$('#transition');$('#transText').textContent=text;t.classList.add('show');await sleep(550);fn();await sleep(400);t.classList.remove('show');}

/* --- Timer pengerjaan: berbasis Date.now(), tidak bergantung durasi animasi --- */
let lastTick=Date.now(),tickN=0;
function timerRunning(){return !!S.name&&!S.finishedAt&&['map','level','profile'].includes(current)&&document.visibilityState==='visible';}
setInterval(()=>{const now=Date.now(),d=now-lastTick;lastTick=now;if(timerRunning()&&d>0&&d<5000){S.timeMs+=d;if(++tickN%10===0)save();}$('#hudTime').textContent=fmtClock(S.timeMs);},1000);
document.addEventListener('visibilitychange',()=>{lastTick=Date.now();save();if(document.visibilityState==='hidden')Sound.stopMusic();else if(S.sound.music&&Sound.ctx)Sound.startMusic();});
window.addEventListener('beforeunload',e=>{save();if(inUnfinishedLevel()){e.preventDefault();e.returnValue='';}});

/* --- Beranda --- */
function renderHome(){const w=$('#welcomeBack'),c=$('#btnContinue');if(S.name){w.classList.remove('hidden');w.innerHTML=`👋 Selamat datang kembali, <b>${esc(S.name)}</b>! Kristal: ${S.crystals.length}/5 • XP: ${S.xp}`;c.disabled=false;c.title='';}else{w.classList.add('hidden');c.disabled=true;c.title='Belum ada progres tersimpan';}}
function continueGame(){if(!S.name){toast('Belum ada permainan tersimpan. Tekan MULAI PETUALANGAN!');return;}if(S.lastScreen==='level'&&S.lastLevel&&S.lastLevel<=S.unlocked)startLevel(S.lastLevel);else navigate('map');}

/* --- Cerita pembuka --- */
const STORY=[
 'Selamat datang di <b>Math Island</b>! Dahulu, pulau ini merupakan tempat yang damai. Namun, <b>lima kristal pengetahuan</b> yang menjaga keseimbangan pulau telah tersebar ke berbagai wilayah. Jembatan runtuh, jalan tertutup, dan gerbang kastil terkunci.',
 'Hanya petualang yang mampu memahami rahasia <b>Teorema Pythagoras</b> yang dapat mengembalikan keseimbangan pulau.',
 'Bersama <b>Alex</b> dan <b>Professor Pythagoras</b>, jelajahi lima wilayah, pecahkan teka-teki, dan kumpulkan seluruh kristal pengetahuan!'];
let storyIdx=0;
function startStory(){storyIdx=0;$('#storyScene').innerHTML=storySceneSVG();show('story');renderStory();}
function renderStory(){$('#storyText').innerHTML=`<p>${STORY[storyIdx]}</p>`;$('#storyDots').innerHTML=STORY.map((_,i)=>`<i class="${i<=storyIdx?'on':''}"></i>`).join('');const sc=$('#storyScene svg');
 if(storyIdx===0){setTimeout(()=>{$$('.st-crystal',sc).forEach(c=>{c.style.transform=`translate(${c.dataset.fx}px,${c.dataset.fy}px)`;});Sound.sparkle();},700);}
 if(storyIdx===2)sc.classList.add('heroes');
 $('#btnStoryNext').textContent=storyIdx<STORY.length-1?'LANJUTKAN ➜':'AYO MULAI! ➜';}
function storyNext(){if(storyIdx<STORY.length-1){storyIdx++;renderStory();}else endStory();}
function endStory(){renderProfile();show('profile');if(!S.name)setTimeout(()=>{const i=$('#nameInput');i&&i.focus();},400);}

/* --- Profil --- */
function renderProfile(){
 const pl=playerLevel(),pct=Math.round(S.completed.length/5*100);
 $('#profileBox').innerHTML=`<div class="profile-grid"><div class="panel center"><svg class="avatar-big" viewBox="0 0 120 160"><use href="#alex"/></svg><h2>Profil Petualang</h2><p class="small">Avatar: <b>Alex</b> si Penjelajah 🎒</p><div style="text-align:left"><label class="fred" for="nameInput">Nama Pemain <span style="color:#e03131">*</span></label><div class="name-row"><input id="nameInput" class="text-input" maxlength="24" placeholder="Tulis namamu..." value="${esc(S.name)}" autocomplete="off"></div><p class="err hidden" id="nameErr">⚠️ Nama wajib diisi sebelum memulai petualangan!</p><button class="btn btn-green btn-block" id="saveName">${S.name?'💾 SIMPAN & KE PETA':'✔ SIMPAN & MULAI PETUALANGAN'}</button></div></div>
 <div class="panel"><h3>⭐ Statistik</h3><div class="stat-grid"><div class="stat"><b>Lv ${pl.lv}</b><span>${pl.rank}</span></div><div class="stat"><b>${S.xp}</b><span>Total XP (maks ${MAX_XP})</span></div><div class="stat"><b>${S.crystals.length}/5</b><span>Kristal</span></div><div class="stat"><b>${fmtClock(S.timeMs)}</b><span>Waktu bermain</span></div></div>
 <p class="fred">Progres permainan: ${pct}%</p><div class="bar"><i style="width:${pct}%"></i></div><p class="fred">XP: ${S.xp} / ${MAX_XP}</p><div class="bar"><i style="width:${S.xp/MAX_XP*100}%;background:linear-gradient(90deg,#ffd43b,#f08c00)"></i></div>
 <h3 style="margin-top:14px">💎 Kristal</h3><div class="crystal-row">${LEVELS.map(l=>`<svg viewBox="0 0 40 50" class="${S.crystals.includes(l.id)?'sparkle':'off'}" style="color:${l.color}" title="${l.crystal}"><use href="#crystal"/></svg>`).join('')}</div>
 <h3 style="margin-top:14px">🏅 Badge</h3><div class="badges">${LEVELS.map(l=>`<div class="badge ${S.badges.includes(l.id)?'':'off'}"><div class="badge-icon">${l.icon}</div><b>${l.badge}</b></div>`).join('')}</div>
 <p class="small">✅ Jawaban benar: ${S.stats.correct} • ❌ Jawaban salah: ${S.stats.wrong}</p>
 <div class="modal-btns">${S.name?'<button class="btn btn-blue" data-nav="map">🗺️ KE PETA</button>':''}${S.completed.length===5?'<button class="btn btn-yellow" data-nav="result">🏆 HASIL AKHIR</button>':''}</div></div></div>`;
 const inp=$('#nameInput');
 const saveName=()=>{const v=inp.value.trim();if(!v){$('#nameErr').classList.remove('hidden');inp.classList.remove('shake');void inp.offsetWidth;inp.classList.add('shake');Sound.wrong();inp.focus();return;}S.name=v;if(!S.startedAt)S.startedAt=Date.now();save();toast('💾 Profil tersimpan! Selamat berpetualang, '+v+'!');navigate('map');};
 $('#saveName').onclick=saveName;inp.addEventListener('keydown',e=>{if(e.key==='Enter')saveName();});
}

/* --- Peta --- */
function levelStatus(n){return S.completed.includes(n)?'done':n<=S.unlocked?'open':'locked';}
function renderMap(){
 const curLv=Math.min(5,S.unlocked),[ax,ay]=MAP_POS[curLv-1];
 $('#mapBox').innerHTML=`<div class="map-head"><div><h2 class="map-title">🗺️ Peta Math Island</h2><p class="panel-lite" style="display:inline-block;margin:0">Halo, <b>${esc(S.name)}</b>! Pilih wilayah yang ingin kamu jelajahi.</p></div><div class="panel-lite"><div class="fred">Kristal Pengetahuan: ${S.crystals.length}/5</div><div class="crystal-row">${LEVELS.map(l=>`<svg viewBox="0 0 40 50" class="${S.crystals.includes(l.id)?'sparkle':'off'}" style="color:${l.color}"><use href="#crystal"/></svg>`).join('')}</div><div class="bar sm"><i style="width:${S.crystals.length*20}%"></i></div></div></div>
 <div class="map-box"><svg viewBox="0 0 1000 600" class="map-svg" role="img" aria-label="Peta lima wilayah">${mapBase()}${LEVELS.map((l,i)=>mapNode(l,MAP_POS[i],levelStatus(l.id))).join('')}<use href="#alex" x="${ax-150}" y="${ay-70}" width="66" height="88" class="map-alex"/></svg></div>
 <div class="level-cards">${LEVELS.map(l=>{const st=levelStatus(l.id);return `<button class="level-card ${st}" data-level="${l.id}"><div class="lc-icon"><svg viewBox="-75 -78 150 118">${ICONS[l.id]()}</svg></div><div><span class="small">Level ${l.id}</span><h4>${l.name}</h4><span class="lc-status">${st==='done'?`✅ Selesai • ${levelXP(l.id)}/${l.maxXP} XP`:st==='open'?'▶ Siap dimainkan':'🔒 Terkunci'}</span></div></button>`;}).join('')}</div>
 <div class="map-actions"><button class="btn btn-blue" data-open="book">📖 Buku Pengetahuan</button><button class="btn btn-yellow" id="mapResult" ${S.completed.length===5?'':'disabled title="Selesaikan kelima level dulu"'}>🏆 Hasil Akhir</button><button class="btn" data-nav="profile">👤 Profil</button><button class="btn" data-open="guide">📜 Panduan</button></div>`;
 $$('#mapBox [data-level]').forEach(n=>{n.addEventListener('click',()=>startLevel(+n.dataset.level));n.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();startLevel(+n.dataset.level);}});});
 const mr=$('#mapResult');mr.onclick=()=>navigate('result');
}

/* ========== 7. MESIN MISI ========== */
/* createMission: 3 kesempatan, petunjuk bertahap, XP berkurang tiap salah, pembahasan & coba lagi */
function createMission(parent,cfg){
 const box=el('div','mission panel');
 const replay=S.awarded[cfg.key]!=null;
 box.innerHTML=`<div class="mission-head"><h3>${cfg.title}</h3><div class="mission-tools"><span class="hearts" aria-label="Sisa kesempatan"></span><button class="btn btn-sm btn-yellow hint-btn">💡 PETUNJUK</button></div></div>${cfg.prompt?`<div class="mission-prompt">${cfg.prompt}</div>`:''}<div class="mission-body"></div><div class="hint-box hidden"></div><div class="feedback hidden"></div><div class="mission-foot"></div>`;
 parent.appendChild(box);
 const body=$('.mission-body',box),hintBox=$('.hint-box',box),fb=$('.feedback',box),foot=$('.mission-foot',box),hintBtn=$('.hint-btn',box),heartsEl=$('.hearts',box);
 let lives=3,hintIdx=0,done=false,retried=false;const hints=cfg.hints||[];
 const renderHearts=()=>{heartsEl.innerHTML=[0,1,2].map(i=>`<span class="heart ${i<lives?'':'lost'}">❤️</span>`).join('');};
 const updHint=()=>{hintBtn.textContent=hintIdx>=hints.length?'💡 Petunjuk habis':`💡 PETUNJUK (${hintIdx+1}/${hints.length})`;hintBtn.disabled=hintIdx>=hints.length||done;if(!hints.length)hintBtn.classList.add('hidden');};
 hintBtn.onclick=()=>{if(hintIdx>=hints.length)return;hintIdx++;hintBox.classList.remove('hidden');hintBox.innerHTML=hints.slice(0,hintIdx).map((h,i)=>`<div class="hint-line"><b>Petunjuk ${i+1}:</b> ${h}</div>`).join('');updHint();};
 const lock=()=>{body.classList.add('locked-body');$$('input,button,select,textarea',body).forEach(x=>x.disabled=true);};
 const build=()=>{body.innerHTML='';body.classList.remove('locked-body');cfg.render(body,api);};
 const api={el:box,body,get done(){return done;},
  submit(ok,msg='',value=''){if(done)return false;recordAnswer(cfg.key,value,ok);
   if(ok){done=true;lock();const amt=retried?Math.round(cfg.xp/3):Math.round(cfg.xp*lives/3);const got=awardXP(cfg.key,amt,box);Sound.correct();
    fb.className='feedback ok';fb.innerHTML=`<h4>🎉 ${cfg.okTitle||'Benar! Hebat!'}</h4>${msg?`<p>${msg}</p>`:''}${cfg.explain?`<div class="explain"><b>📘 Pembahasan:</b>${cfg.explain}</div>`:''}<p class="xp-note">${got?`⭐ +${got} XP diperoleh!`:(replay?'XP misi ini sudah kamu peroleh sebelumnya.':'')}</p>`;
    updHint();if(cfg.onSuccess)cfg.onSuccess(api);if(cfg.onDone)cfg.onDone(api);}
   else{lives--;renderHearts();Sound.wrong();box.classList.remove('shake');void box.offsetWidth;box.classList.add('shake');
    if(lives<=0){lock();fb.className='feedback bad';fb.innerHTML=`<h4>💔 Kesempatan habis!</h4>${msg?`<p>${msg}</p>`:''}<div class="explain"><b>📘 Pembahasan:</b>${cfg.explain||''}</div><p class="small">Pelajari pembahasan di atas, lalu coba lagi. XP maksimal setelah mencoba ulang: ${Math.round(cfg.xp/3)}.</p>`;foot.innerHTML='<button class="btn btn-blue retry">🔄 COBA LAGI</button>';$('.retry',foot).onclick=()=>{lives=3;retried=true;renderHearts();fb.className='feedback hidden';foot.innerHTML='';build();updHint();};}
    else{fb.className='feedback bad';fb.innerHTML=`<h4>❌ Belum tepat</h4><p>${msg||'Coba periksa lagi jawabanmu.'}</p><p class="small">Sisa kesempatan: ${lives} ❤️ — gunakan tombol PETUNJUK jika perlu.</p>`;}}
   save();return ok;}};
 renderHearts();updHint();build();return api;
}
function figHTML(f){return f?`<div class="figure">${typeof f==='function'?f():f}</div>`:'';}
/* Soal pilihan ganda */
function mcq(cfg){return Object.assign({},cfg,{render(body,api){body.insertAdjacentHTML('beforeend',figHTML(cfg.figure));const box=el('div','opts');(cfg.noShuffle?cfg.options:shuffle(cfg.options)).forEach(o=>{const b=el('button','opt',o.t);b.onclick=()=>{if(o.ok)b.classList.add('right');else{b.classList.add('wrong');b.disabled=true;}api.submit(!!o.ok,o.ok?(o.why||''):(o.why||'Pilihan itu belum tepat.'),stripTags(o.t));};box.appendChild(b);});body.appendChild(box);}});}
/* Soal isian angka */
function numQ(cfg){return Object.assign({},cfg,{render(body,api){body.insertAdjacentHTML('beforeend',figHTML(cfg.figure));const row=el('div','num-row',`<label class="fred">${cfg.label||'Jawaban'}:</label><input class="num-input" type="text" inputmode="decimal" placeholder="?" autocomplete="off" aria-label="Jawaban"><span class="unit">${cfg.unit||''}</span><button class="btn btn-green check">✔ PERIKSA</button>`);body.appendChild(row);const inp=$('input',row);const check=()=>{const v=parseNum(inp.value);if(isNaN(v)){toast('Masukkan jawaban berupa angka dulu ya! (contoh: 10 atau 2,4)');inp.focus();return;}const ok=near(v,cfg.answer,cfg.tol??0.01);inp.classList.toggle('ok',ok);inp.classList.toggle('bad',!ok);api.submit(ok,ok?(cfg.okMsg||''):(cfg.wrongMsg?cfg.wrongMsg(v):'Jawabanmu belum tepat.'),inp.value);};$('.check',row).onclick=check;inp.addEventListener('keydown',e=>{if(e.key==='Enter')check();});}});}
/* Umpan balik cerdas untuk kesalahan umum Pythagoras */
function pyWrong(v,o){if(o.find==='c'){const{a,b}=o;if(near(v,a+b))return 'Kamu menjumlahkan panjang sisinya langsung. Ingat, yang dijumlahkan adalah <b>kuadrat</b> sisi-sisinya.';if(near(v,a*a+b*b))return 'Hampir! Itu nilai <b>c²</b>. Jangan lupa menarik <b>akar kuadratnya</b>.';if(near(v,Math.sqrt(Math.abs(a*a-b*b))))return 'Sepertinya kamu mengurangkan. Untuk mencari <b>sisi miring</b>, kuadrat kedua sisi siku-siku <b>dijumlahkan</b>.';}else{const{c,k}=o;if(near(v,c-k))return 'Kamu mengurangkan panjang sisinya langsung. Yang dikurangkan adalah <b>kuadratnya</b>.';if(near(v,c*c-k*k))return 'Hampir! Itu nilai kuadratnya. Tarik <b>akar kuadratnya</b>.';if(near(v,Math.sqrt(c*c+k*k)))return 'Kamu menjumlahkan kuadratnya. Untuk mencari <b>sisi siku-siku</b>, gunakan <b>pengurangan</b>: (sisi miring)² − (sisi siku-siku)².';}if(v<=0)return 'Panjang sisi pasti bernilai positif.';return 'Jawabanmu belum tepat. Periksa kembali perhitungan kuadrat dan akarnya.';}
/* Pembahasan & petunjuk otomatis */
function solveC(p,q,u,n='c'){const s=p*p+q*q;return `<div class="calc"><div>${n}² = ${fmt(p)}² + ${fmt(q)}²</div><div>${n}² = ${fmt(p*p)} + ${fmt(q*q)}</div><div>${n}² = ${fmt(s)}</div><div>${n} = √${fmt(s)} = <b>${fmt(Math.sqrt(s))} ${u}</b></div></div>`;}
function solveL(c,k,u,n='a'){const s=c*c-k*k;return `<div class="calc"><div>${n}² = ${fmt(c)}² − ${fmt(k)}²</div><div>${n}² = ${fmt(c*c)} − ${fmt(k*k)}</div><div>${n}² = ${fmt(s)}</div><div>${n} = √${fmt(s)} = <b>${fmt(Math.sqrt(s))} ${u}</b></div></div>`;}
function hC(p,q,ctx){return[ctx||'Sisi yang ditanyakan berhadapan dengan sudut siku-siku, jadi itu adalah <b>sisi miring</b>.','Gunakan rumus Pythagoras: <b>c² = a² + b²</b>, lalu <b>c = √(a² + b²)</b>.',`Langkah awal: c² = ${fmt(p)}² + ${fmt(q)}² = ${fmt(p*p)} + ${fmt(q*q)} = ... Setelah itu tarik akarnya.`];}
function hL(c,k,ctx){return[ctx||'Sisi yang ditanyakan adalah <b>sisi siku-siku</b>, bukan sisi miring.','Gunakan rumus: <b>a² = c² − b²</b> (kuadrat sisi miring dikurangi kuadrat sisi siku-siku yang diketahui).',`Langkah awal: a² = ${fmt(c)}² − ${fmt(k)}² = ${fmt(c*c)} − ${fmt(k*k)} = ... lalu tarik akarnya.`];}
/* Rangkaian soal satu per satu */
function missionSequence(parent,list,onAll){let i=0;const wrap=el('div');parent.appendChild(wrap);
 const next=()=>{wrap.innerHTML=`<div class="seq-head fred">Soal ${i+1} dari ${list.length}<div class="bar sm"><i style="width:${i/list.length*100}%"></i></div></div>`;const cfg=list[i];
  createMission(wrap,Object.assign({},cfg,{onSuccess:cfg.onSuccess,onDone:()=>{const bar=$('.bar i',wrap);if(bar)bar.style.width=((i+1)/list.length*100)+'%';const f=el('div','seq-next');if(i<list.length-1){f.innerHTML='<button class="btn btn-blue">SOAL BERIKUTNYA ➜</button>';f.firstChild.onclick=()=>{i++;next();wrap.scrollIntoView({behavior:'smooth',block:'start'});};}else{f.innerHTML='<p class="fred done-note">✅ Semua soal selesai!</p>';if(onAll)onAll();}wrap.appendChild(f);}}));};
 next();}

/* --- Drag & drop (pointer events: mouse + layar sentuh, plus mode ketuk) --- */
function setupDragDrop(root,onChange){let selected=null;const tray=$('.dd-tray',root);
 const place=(chip,target)=>{if(target.classList.contains('dz')){const old=$('.drag-chip',target);if(old&&old!==chip)tray.appendChild(old);target.appendChild(chip);target.classList.remove('ok','bad');}else tray.appendChild(chip);chip.classList.remove('selected');selected=null;Sound.sparkle();onChange&&onChange();};
 $$('.drag-chip',root).forEach(chip=>{chip.addEventListener('pointerdown',e=>{if(root.classList.contains('locked-body'))return;e.preventDefault();const sx=e.clientX,sy=e.clientY;let ghost=null,moved=false;
  const mv=ev=>{if(!moved&&Math.hypot(ev.clientX-sx,ev.clientY-sy)>6){moved=true;ghost=chip.cloneNode(true);ghost.classList.add('ghost');ghost.classList.remove('selected');document.body.appendChild(ghost);chip.classList.add('dragging');}if(ghost){ghost.style.left=ev.clientX+'px';ghost.style.top=ev.clientY+'px';$$('.dz',root).forEach(z=>z.classList.remove('over'));const t=document.elementFromPoint(ev.clientX,ev.clientY);const z=t&&t.closest('.dz');if(z&&root.contains(z))z.classList.add('over');}};
  const up=ev=>{window.removeEventListener('pointermove',mv);window.removeEventListener('pointerup',up);window.removeEventListener('pointercancel',up);$$('.dz',root).forEach(z=>z.classList.remove('over'));chip.classList.remove('dragging');
   if(ghost){ghost.remove();const t=document.elementFromPoint(ev.clientX,ev.clientY);const z=t&&(t.closest('.dz')||t.closest('.dd-tray'));if(z&&root.contains(z))place(chip,z);}
   else{if(selected===chip){chip.classList.remove('selected');selected=null;}else{$$('.drag-chip',root).forEach(c=>c.classList.remove('selected'));chip.classList.add('selected');selected=chip;toast('Sekarang ketuk kotak tujuan untuk menempatkan label.',1600);}}};
  window.addEventListener('pointermove',mv);window.addEventListener('pointerup',up);window.addEventListener('pointercancel',up);});});
 $$('.dz',root).forEach(z=>z.addEventListener('click',e=>{if(selected&&!e.target.closest('.drag-chip'))place(selected,z);}));
 tray.addEventListener('click',e=>{if(selected&&!e.target.closest('.drag-chip'))place(selected,tray);});}

/* ========== PENGELOLA LEVEL ========== */
const LEVEL_DEFS={};
function startLevel(n){
 if(!S.name){navigate('profile');return;}
 if(n>S.unlocked){toast(`🔒 Selesaikan ${LEVELS[n-2].name} dulu untuk membuka ${LEVELS[n-1].name}!`);Sound.wrong();return;}
 transitionTo(`Memasuki ${LEVELS[n-1].name}...`,()=>{const def=LEVEL_DEFS[n];const done=S.completed.includes(n);LV={n,idx:done?0:Math.min(S.stepReached[n]||0,def.steps.length-1),finished:false};S.lastScreen='level';S.lastLevel=n;save();show('level');renderLevel();});
}
function renderLevel(){
 const n=LV.n,def=LEVEL_DEFS[n],meta=LEVELS[n-1],steps=def.steps,reached=S.stepReached[n]||0,comp=S.completed.includes(n);
 $('#hudTitle').textContent=`Level ${n}: ${meta.name}`;
 $('#levelBox').innerHTML=`<div class="level-banner" id="lvBanner">${sceneSVG(n)}</div><div class="level-head"><div><span class="lv-tag">Level ${n} • ${levelXP(n)}/${meta.maxXP} XP</span><h2>${meta.icon} ${meta.name}</h2></div><button class="btn btn-sm" data-nav="map">🗺️ Kembali ke Peta</button></div><div class="goal panel-lite">🎯 <b>Tujuan pembelajaran:</b> ${meta.goal}</div>
 <div class="steps">${steps.map((s,i)=>`<button class="step-pill ${i===LV.idx?'active':''} ${i<reached||comp?'done':''}" data-i="${i}" ${comp||i<=reached?'':'disabled'} title="${s.title}">${i<reached||comp?'✓':i+1}. <span class="step-name">${s.title}</span></button>`).join('')}</div>
 <div class="panel" id="stepArea"></div><div class="level-nav"><button class="btn btn-sm" id="lvPrev">⬅ Sebelumnya</button><button class="btn btn-green" id="lvNext"></button></div>`;
 $$('.step-pill').forEach(b=>b.onclick=()=>{LV.idx=+b.dataset.i;renderLevel();});
 const area=$('#stepArea'),step=steps[LV.idx],isLast=LV.idx===steps.length-1,next=$('#lvNext'),prev=$('#lvPrev');
 area.innerHTML=`<h3 class="step-title">Aktivitas ${LV.idx+1} dari ${steps.length}: ${step.title}</h3>`;
 prev.disabled=LV.idx===0;prev.onclick=()=>{LV.idx--;renderLevel();};
 next.textContent=isLast?'🏆 SELESAIKAN LEVEL':'LANJUT ➜';
 next.disabled=!(LV.idx<reached||comp);
 next.onclick=()=>{if(isLast)finishLevel(n);else{LV.idx++;renderLevel();}};
 step.render(area,()=>{const wasDisabled=next.disabled;if((S.stepReached[n]||0)<LV.idx+1)S.stepReached[n]=LV.idx+1;save();next.disabled=false;next.classList.add('pulse');const p=$(`.step-pill[data-i="${LV.idx}"]`);if(p)p.classList.add('done');const np=$(`.step-pill[data-i="${LV.idx+1}"]`);if(np)np.disabled=false;$('.lv-tag').textContent=`Level ${n} • ${levelXP(n)}/${meta.maxXP} XP`;if(wasDisabled)toast(isLast?'✅ Semua aktivitas selesai! Tekan SELESAIKAN LEVEL.':'✅ Aktivitas selesai! Tekan LANJUT untuk melanjutkan.');});
 window.scrollTo({top:0});
}
function finishLevel(n){
 const first=!S.completed.includes(n);
 if(first)S.completed.push(n);
 if(!S.crystals.includes(n))S.crystals.push(n);
 const badgeGot=n<5||(S.finalBest&&S.finalBest.score>=60);
 if(badgeGot&&!S.badges.includes(n))S.badges.push(n);
 S.unlocked=Math.max(S.unlocked,Math.min(5,n+1));
 if(n===4)S.l4set=null;
 if(S.completed.length===5&&!S.finishedAt)S.finishedAt=Date.now();
 if(LV)LV.finished=true;save();updateHUD();showReward(n,first,badgeGot);
}
const REWARD_MSG={1:'Luar biasa! Kamu sudah bisa mengenali sisi alas, sisi tegak, dan sisi miring. Sekarang kita ke Crystal Forest untuk menemukan rahasia rumusnya!',2:'Hebat! Kamu menemukan sendiri bahwa a² + b² = c². Rumus ini akan membantumu memperbaiki jembatan!',3:'Jembatan berhasil diperbaiki! Kamu sudah mahir menghitung sisi miring dan sisi siku-siku.',4:'Kamu berhasil menerapkan Teorema Pythagoras dalam kehidupan nyata. Gerbang Dragon Castle kini terbuka!',5:'Selamat! Kamu telah mengumpulkan kristal terakhir dan mengembalikan keseimbangan Math Island!'};
function showReward(n,first,badgeGot){const l=LEVELS[n-1];
 $('#rewardBody').innerHTML=`<div class="reward-top"><svg class="reward-crystal crystal-spin" viewBox="0 0 40 50" style="color:${l.color}"><use href="#crystal"/></svg><h2 style="padding:0">${first?'🎉 Level Selesai!':'🎉 Level Diselesaikan Lagi!'}</h2><p>Kamu mendapatkan <b>${l.crystal}</b>!</p></div><div class="reward-row"><div class="badge ${badgeGot?'':'off'}"><div class="badge-icon">${l.icon}</div><b>Badge ${l.badge}</b></div><div class="reward-xp"><b>${levelXP(n)}</b> / ${l.maxXP} XP<br><span class="small">dari level ini</span></div></div>${!badgeGot&&n===5?'<p class="warn">Badge Pythagoras Master membutuhkan nilai Final Challenge minimal 60. Ulangi Final Challenge untuk mendapatkannya!</p>':''}${profSay(REWARD_MSG[n])}<div class="modal-btns"><button class="btn" id="rwMap">🗺️ Kembali ke Peta</button>${n<5?`<button class="btn btn-green" id="rwNext">▶ Lanjut ke ${LEVELS[n].name}</button>`:''}${S.completed.length===5?'<button class="btn btn-yellow" id="rwResult">🏆 Lihat Hasil Akhir</button>':''}</div>`;
 openModal('modal-reward');Sound.fanfare();confetti();
 $('#rwMap').onclick=()=>{closeModal('modal-reward');navigate('map');};
 if($('#rwNext'))$('#rwNext').onclick=()=>{closeModal('modal-reward');LV=null;startLevel(n+1);};
 if($('#rwResult'))$('#rwResult').onclick=()=>{closeModal('modal-reward');navigate('result');};
}

/* ========== 8. LEVEL ========== */
function stepAlready(){return LV&&((S.stepReached[LV.n]||0)>LV.idx||S.completed.includes(LV.n));}

/* ---------------- LEVEL 1: TRIANGLE VILLAGE ---------------- */
LEVEL_DEFS[1]={steps:[
 {title:'Find the Right Triangle',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay(`Selamat datang di <b>Triangle Village</b>, ${esc(S.name)}! 🏡 Rumah-rumah di sini beratap segitiga. <b>Segitiga siku-siku</b> adalah segitiga yang salah satu sudutnya tepat <b>90°</b> (sudut siku-siku). Sudut siku-siku biasanya ditandai dengan <b>simbol kotak kecil</b> di pojoknya. Ayo temukan segitiga siku-siku!`));
  const kinds=[
   {name:'lancip',al:70,be:60,ok:false,msg:'Itu <b>segitiga lancip</b>: semua sudutnya kurang dari 90° (70°, 60°, 50°).'},
   {name:'siku-siku',al:50,be:40,ok:true,msg:'Segitiga ini memiliki sudut <b>90°</b> yang ditandai kotak kecil. 50° + 40° + 90° = 180°.'},
   {name:'tumpul',al:25,be:35,ok:false,msg:'Itu <b>segitiga tumpul</b>, karena ada sudut 120° (lebih dari 90°).'},
   {name:'sama sisi',al:60,be:60,ok:false,msg:'Itu <b>segitiga sama sisi</b>; semua sudutnya 60°, tidak ada yang 90°.'}];
  createMission(area,{key:'L1.find',title:'🔺 Temukan Segitiga Siku-Siku',xp:20,prompt:'Manakah segitiga yang memiliki sudut <b>90°</b>? Klik segitiganya!',
   hints:['Perhatikan besar sudut pada setiap segitiga. Cari sudut yang besarnya <b>tepat 90°</b>.','Sudut siku-siku ditandai dengan <b>simbol kotak kecil</b> berwarna merah, bukan lengkungan.','Jumlah sudut segitiga selalu 180°. Segitiga siku-siku memiliki satu sudut 90°, sehingga dua sudut lainnya berjumlah 90° (misalnya 50° + 40°).'],
   explain:'Segitiga siku-siku memiliki <b>satu sudut 90°</b>. Segitiga lain: <b>lancip</b> (semua sudut &lt; 90°), <b>tumpul</b> (ada sudut &gt; 90°), dan <b>sama sisi</b> (semua sudut 60°).',
   render(body,api){const grid=el('div','tri-grid');shuffle(kinds).forEach((k,i)=>{const b=el('button','tri-card',`${angleTriSVG(k.al,k.be)}<span>Segitiga ${'ABCD'[i]}</span>`);b.onclick=()=>{if(k.ok)b.classList.add('right');else{b.classList.add('wrong');b.disabled=true;}api.submit(k.ok,k.msg,'segitiga '+k.name);};grid.appendChild(b);});body.appendChild(grid);},
   onDone:done});}},
 {title:'Find the Hypotenuse',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Setiap segitiga siku-siku memiliki satu <b>sisi miring</b> atau <b>hipotenusa</b>. Sisi miring adalah sisi yang <b>berhadapan dengan sudut siku-siku</b>, dan selalu menjadi sisi <b>terpanjang</b>. Segitiga ABC di bawah sengaja diputar — hati-hati ya!'));
  const A=[70,55],B=[110,205],C=[335,145];
  const side=(k,P,Q)=>`<g class="side-g" data-side="${k}"><line class="side-hit" x1="${P[0]}" y1="${P[1]}" x2="${Q[0]}" y2="${Q[1]}"/><line class="side" x1="${P[0]}" y1="${P[1]}" x2="${Q[0]}" y2="${Q[1]}" stroke="#5c3a1a"/></g>`;
  const svg=`<svg viewBox="0 0 400 250" class="tri-svg clickable" role="img" aria-label="Segitiga ABC siku-siku di B"><polygon points="${pt(A)} ${pt(B)} ${pt(C)}" fill="#fff3bf"/>${side('AB',A,B)}${side('BC',B,C)}${side('AC',A,C)}${raMark(B,A,C,16)}<text class="vtx" x="58" y="45">A</text><text class="vtx" x="100" y="232">B</text><text class="vtx" x="348" y="152">C</text></svg>`;
  const msgs={AB:'<b>AB</b> menyentuh titik B (sudut siku-siku), jadi AB adalah <b>sisi siku-siku</b>, bukan sisi miring.',BC:'<b>BC</b> menyentuh titik B (sudut siku-siku), jadi BC adalah <b>sisi siku-siku</b>, bukan sisi miring.',AC:'<b>AC</b> berhadapan dengan sudut siku-siku di B, sehingga AC adalah <b>sisi miring (hipotenusa)</b> dan merupakan sisi terpanjang.'};
  createMission(area,{key:'L1.hypo',title:'📏 Klik Sisi Miringnya!',xp:20,prompt:'Segitiga ABC siku-siku di titik <b>B</b>. Klik sisi yang merupakan <b>sisi miring</b>.',
   hints:['Sisi miring (hipotenusa) adalah sisi yang <b>berhadapan</b> (di depan) dengan sudut siku-siku.','Temukan dulu tanda kotak merah. Sudut siku-siku ada di titik <b>B</b>. Dua sisi yang menyentuh B adalah sisi siku-siku.','Sisi miring adalah satu-satunya sisi yang <b>tidak menyentuh titik B</b>.'],
   explain:'Sudut siku-siku berada di B. Sisi AB dan BC mengapit sudut siku-siku (sisi siku-siku). Sisi yang berhadapan dengan sudut B adalah <b>AC</b>, jadi AC adalah sisi miring.',
   render(body,api){body.innerHTML=`<div class="figure">${svg}</div>`;$$('.side-g',body).forEach(g=>g.addEventListener('click',()=>{const k=g.dataset.side,ok=k==='AC';g.classList.add(ok?'pick-ok':'pick-bad');if(!ok)setTimeout(()=>g.classList.remove('pick-bad'),1200);api.submit(ok,msgs[k],k);}));},
   onDone:done});}},
 {title:'Match the Sides',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Pada segitiga siku-siku, sisi yang mendatar di bawah disebut <b>sisi alas</b>, sisi yang berdiri tegak disebut <b>sisi tegak</b>, dan sisi di depan sudut siku-siku disebut <b>sisi miring</b>. Pasangkan labelnya!'));
  createMission(area,{key:'L1.match',title:'🧩 Pasangkan Nama Sisi',xp:20,prompt:'Seret label ke kotak di samping sisi yang tepat. <span class="small">(Di HP: ketuk label, lalu ketuk kotak tujuan.)</span> Segitiga PQR siku-siku di Q.',
   hints:['Lihat posisi sudut siku-siku (kotak merah) di titik Q. Dua sisi yang menyentuh Q adalah sisi alas dan sisi tegak.','<b>Sisi alas</b> mendatar di bawah, <b>sisi tegak</b> berdiri tegak lurus terhadap alas (membentuk 90°).','<b>Sisi miring</b> adalah sisi terpanjang yang berhadapan dengan sudut siku-siku Q, yaitu sisi PR.'],
   explain:'<b>QR</b> = sisi alas (mendatar), <b>PQ</b> = sisi tegak (tegak lurus alas), <b>PR</b> = sisi miring (di depan sudut siku-siku Q, sisi terpanjang).',
   render(body,api){
    body.innerHTML=`<div class="dd-wrap"><svg viewBox="0 0 400 280" role="img" aria-label="Segitiga PQR siku-siku di Q"><polygon points="90,50 330,220 90,220" fill="#fff3bf"/><line x1="90" y1="50" x2="90" y2="220" stroke="#1864ab" stroke-width="6" stroke-linecap="round"/><line x1="90" y1="220" x2="330" y2="220" stroke="#2b8a3e" stroke-width="6" stroke-linecap="round"/><line x1="90" y1="50" x2="330" y2="220" stroke="#d9480f" stroke-width="6" stroke-linecap="round"/><path d="M90 202 H108 V220" fill="none" stroke="#e03131" stroke-width="2.5"/><text x="90" y="38" text-anchor="middle" font-family="Fredoka" font-weight="600" font-size="20" fill="#5c3a1a">P</text><text x="72" y="244" text-anchor="middle" font-family="Fredoka" font-weight="600" font-size="20" fill="#5c3a1a">Q</text><text x="345" y="244" text-anchor="middle" font-family="Fredoka" font-weight="600" font-size="20" fill="#5c3a1a">R</text></svg><div class="dz" data-zone="tegak" style="left:0;top:36%;width:21%">taruh di sini</div><div class="dz" data-zone="alas" style="left:35%;top:83%;width:30%">taruh di sini</div><div class="dz" data-zone="miring" style="left:55%;top:22%;width:30%">taruh di sini</div></div><div class="dd-tray">${shuffle([['alas','Sisi Alas'],['tegak','Sisi Tegak'],['miring','Sisi Miring']]).map(([v,t])=>`<div class="drag-chip" data-val="${v}">${t}</div>`).join('')}</div><div class="num-row" style="justify-content:center"><button class="btn btn-green check">✔ PERIKSA</button></div>`;
    setupDragDrop(body,()=>{$$('.dz',body).forEach(z=>{if(!$('.drag-chip',z))z.childNodes.length||(z.textContent='taruh di sini');else [...z.childNodes].forEach(nd=>{if(nd.nodeType===3)nd.remove();});});});
    $('.check',body).onclick=()=>{const zones=$$('.dz',body);if(zones.some(z=>!$('.drag-chip',z))){toast('Pasangkan ketiga label terlebih dahulu ya!');return;}let wrong=0;const tray=$('.dd-tray',body);const vals=[];zones.forEach(z=>{const c=$('.drag-chip',z),ok=c.dataset.val===z.dataset.zone;vals.push(z.dataset.zone+'='+c.dataset.val);z.classList.toggle('ok',ok);z.classList.toggle('bad',!ok);if(!ok){wrong++;}});
     if(wrong===0)api.submit(true,'Semua label sudah tepat!',vals.join(', '));else{setTimeout(()=>{zones.forEach(z=>{if(z.classList.contains('bad')){tray.appendChild($('.drag-chip',z));z.classList.remove('bad');z.textContent='taruh di sini';}});},900);api.submit(false,`Ada ${wrong} label yang belum tepat (kotak merah). Label yang salah dikembalikan ke tempatnya.`,vals.join(', '));}};
   },onDone:done});}},
 {title:'Quick Challenge',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Saatnya <b>Quick Challenge</b>! Jawab 5 pertanyaan singkat tentang unsur-unsur segitiga siku-siku. Setiap soal punya 3 kesempatan.'));
  const H=['Ingat kembali pengertian unsur-unsur segitiga siku-siku.'];
  missionSequence(area,[
   mcq({key:'L1.q1',title:'⚡ Soal 1',xp:8,prompt:'Besar sudut siku-siku adalah ...',options:[{t:'45°',why:'45° lebih kecil dari sudut siku-siku; itu sudut lancip.'},{t:'60°',why:'60° adalah sudut lancip.'},{t:'90°',ok:true,why:'Sudut siku-siku besarnya tepat 90°.'},{t:'180°',why:'180° adalah sudut lurus.'}],hints:[H[0],'Sudut siku-siku dibentuk oleh dua garis yang saling <b>tegak lurus</b>, seperti pojok buku.','Sudut lurus = 180°. Sudut siku-siku adalah setengahnya.'],explain:'Sudut siku-siku besarnya <b>90°</b> dan ditandai dengan simbol kotak kecil.'}),
   mcq({key:'L1.q2',title:'⚡ Soal 2',xp:8,prompt:'Segitiga PQR siku-siku di <b>Q</b>. Sisi miringnya adalah ...',figure:()=>triangleSVG({a:3,b:4,names:['P','R','Q'],w:320,h:220,pad:50}),options:[{t:'PQ',why:'PQ menyentuh titik Q, jadi PQ adalah sisi siku-siku.'},{t:'QR',why:'QR menyentuh titik Q, jadi QR adalah sisi siku-siku.'},{t:'PR',ok:true,why:'PR berhadapan dengan sudut siku-siku Q.'},{t:'Tidak ada',why:'Setiap segitiga siku-siku pasti memiliki sisi miring.'}],hints:[H[0],'Sisi miring berhadapan dengan sudut siku-siku.','Sudut siku-siku ada di Q. Cari sisi yang <b>tidak</b> memuat huruf Q.'],explain:'Sudut siku-siku di Q, sehingga sisi di depannya, yaitu <b>PR</b>, adalah sisi miring.'}),
   mcq({key:'L1.q3',title:'⚡ Soal 3',xp:8,prompt:'Sisi <b>terpanjang</b> pada segitiga siku-siku adalah ...',options:[{t:'Sisi alas',why:'Sisi alas adalah sisi siku-siku, selalu lebih pendek dari sisi miring.'},{t:'Sisi tegak',why:'Sisi tegak adalah sisi siku-siku, selalu lebih pendek dari sisi miring.'},{t:'Sisi miring (hipotenusa)',ok:true,why:'Sisi miring berhadapan dengan sudut terbesar (90°), sehingga paling panjang.'},{t:'Semua sisi sama panjang',why:'Segitiga siku-siku tidak mungkin memiliki tiga sisi sama panjang.'}],hints:[H[0],'Pada segitiga, sisi terpanjang selalu berhadapan dengan <b>sudut terbesar</b>.','Sudut terbesar pada segitiga siku-siku adalah 90°. Sisi apa yang berhadapan dengannya?'],explain:'Sudut terbesar pada segitiga siku-siku adalah 90°, dan sisi di depannya adalah <b>sisi miring</b>, sehingga sisi miring selalu terpanjang.'}),
   mcq({key:'L1.q4',title:'⚡ Soal 4',xp:8,prompt:'Dua sisi yang <b>mengapit</b> (membentuk) sudut siku-siku disebut ...',options:[{t:'Sisi siku-siku (alas dan tegak)',ok:true,why:'Benar, sisi alas dan sisi tegak membentuk sudut 90°.'},{t:'Sisi miring',why:'Sisi miring berada di depan sudut siku-siku, tidak mengapitnya.'},{t:'Diagonal',why:'Diagonal adalah istilah pada segi empat, bukan unsur segitiga.'},{t:'Garis bagi',why:'Garis bagi membagi sudut menjadi dua, bukan sisi segitiga.'}],hints:[H[0],'Lihat titik sudut siku-siku: ada dua sisi yang bertemu di titik itu.','Dua sisi itu adalah sisi alas dan sisi tegak.'],explain:'Sisi yang mengapit sudut siku-siku adalah <b>sisi siku-siku</b> (sisi alas dan sisi tegak).'}),
   mcq({key:'L1.q5',title:'⚡ Soal 5',xp:8,prompt:'Segitiga KLM siku-siku di <b>M</b>. Sisi-sisi siku-sikunya adalah ...',figure:()=>triangleSVG({a:4,b:3,names:['K','L','M'],w:320,h:220,pad:50}),options:[{t:'KL dan LM',why:'KL tidak menyentuh M; KL adalah sisi miring.'},{t:'KM dan LM',ok:true,why:'KM dan LM bertemu di titik M (sudut siku-siku).'},{t:'KL dan KM',why:'KL adalah sisi miring karena berhadapan dengan sudut M.'},{t:'Hanya KL',why:'KL adalah sisi miring, dan sisi siku-siku ada dua.'}],hints:[H[0],'Sisi siku-siku adalah dua sisi yang bertemu di titik sudut siku-siku.','Sudut siku-siku ada di M. Pilih dua sisi yang memuat huruf <b>M</b>.'],explain:'Sudut siku-siku di M, sehingga sisi yang mengapitnya adalah <b>KM</b> dan <b>LM</b>. Sisi KL adalah sisi miring.'})
  ],done);}}
]};

/* ---------------- LEVEL 2: CRYSTAL FOREST ---------------- */
const L345={labels:{a:'3 cm',b:'4 cm',c:'5 cm'}};
LEVEL_DEFS[2]={steps:[
 {title:'Explore the Triangle',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Selamat datang di <b>Crystal Forest</b>! 🌲 Lihat segitiga siku-siku ajaib ini. Sisi-sisinya <b>3 cm</b>, <b>4 cm</b>, dan <b>5 cm</b>. Pada setiap sisi dibangun sebuah <b>persegi</b>, dan setiap kotak kecil luasnya <b>1 cm²</b>. <b>Klik ketiga persegi</b> untuk menyelidikinya!'));
  const fig=el('div','figure',pythFigure(3,4,Object.assign({cells:true},L345)));area.appendChild(fig);
  const info=el('div','explore-info');area.appendChild(info);
  const seen=new Set();const names={a:'🟦 Persegi biru — dibangun pada sisi tegak 3 cm',b:'🟩 Persegi hijau — dibangun pada sisi alas 4 cm',c:'🟧 Persegi oranye — dibangun pada sisi miring 5 cm'};
  const tips={a:'Ada 3 baris dan 3 kolom kotak.',b:'Ada 4 baris dan 4 kolom kotak.',c:'Persegi ini miring, tetapi tetap tersusun dari 5 baris dan 5 kolom kotak.'};
  const renderInfo=()=>{info.innerHTML=['a','b','c'].map(k=>`<div class="explore-pill ${seen.has(k)?'seen':''}">${seen.has(k)?'✅':'🔍'} ${names[k]}${seen.has(k)?` <span class="small">— ${tips[k]} Hitung kotaknya!</span>`:''}</div>`).join('');};
  renderInfo();
  $$('.sq',fig).forEach(g=>g.addEventListener('click',()=>{const k=g.dataset.sq;g.classList.remove('pop');g.getBoundingClientRect();g.classList.add('pop');$$('.cell',g).forEach(c=>{c.classList.remove('lit');c.getBoundingClientRect();c.classList.add('lit');});Sound.sparkle();seen.add(k);renderInfo();
   if(seen.size===3&&!area.dataset.fin){area.dataset.fin='1';setTimeout(()=>{awardXP('L2.explore',15,fig);area.insertAdjacentHTML('beforeend',profSay('Bagus! Kamu sudah menyelidiki ketiga persegi. Apakah kamu sudah menghitung banyak kotak di setiap persegi? Di aktivitas berikutnya, kita akan menghitung <b>luasnya</b>.'));done();},900);}}));
  if(stepAlready())area.insertAdjacentHTML('beforeend','<p class="small">✅ Aktivitas ini sudah pernah kamu selesaikan. Kamu boleh menyelidikinya lagi atau tekan LANJUT.</p>');}},
 {title:'Calculate the Area',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Sekarang hitung <b>luas</b> setiap persegi. Kamu bisa menghitung kotak-kotaknya, atau memakai rumus luas persegi.'));
  createMission(area,{key:'L2.area',title:'🧮 Hitung Luas Persegi',xp:30,prompt:'Isilah luas masing-masing persegi (dalam cm²).',
   hints:['Luas persegi dapat dihitung dengan menghitung banyaknya kotak satuan (1 kotak = 1 cm²).','Rumus luas persegi: <b>L = s × s = s²</b> (s = panjang sisi persegi).','Untuk persegi biru bersisi 3 cm: L = 3 × 3 = ... cm². Lakukan hal yang sama untuk sisi 4 cm dan 5 cm.'],
   explain:'<div class="calc"><div>Luas persegi = sisi × sisi</div><div>🟦 3 × 3 = 9 cm²</div><div>🟩 4 × 4 = 16 cm²</div><div>🟧 5 × 5 = 25 cm²</div></div>',
   render(body,api){body.innerHTML=`<div class="figure">${pythFigure(3,4,Object.assign({qmark:true},L345))}</div><div class="area-inputs">${[['biru 🟦',3,9],['hijau 🟩',4,16],['oranye 🟧',5,25]].map(([c,s,ans])=>`<label class="area-row"><span>Luas persegi ${c} (sisi ${s} cm)</span><span><input class="num-input" data-ans="${ans}" type="text" inputmode="numeric" placeholder="?" aria-label="Luas persegi sisi ${s}"> cm²</span></label>`).join('')}</div><button class="btn btn-green check">✔ PERIKSA</button>`;
    $('.check',body).onclick=()=>{const ins=$$('input',body);if(ins.some(i=>isNaN(parseNum(i.value)))){toast('Isi ketiga luas persegi dengan angka dulu ya!');return;}let wrong=0,extra='';ins.forEach(i=>{const v=parseNum(i.value),ans=+i.dataset.ans,s=Math.sqrt(ans),ok=v===ans;i.classList.toggle('ok',ok);i.classList.toggle('bad',!ok);if(!ok){wrong++;if(v===2*s)extra=' Ingat, luas persegi = sisi × sisi, bukan sisi × 2.';else if(v===4*s)extra=' Sepertinya kamu menghitung keliling (4 × sisi). Luas = sisi × sisi.';}});const vals=ins.map(i=>i.value).join(', ');
     if(!wrong)api.submit(true,'Semua luas benar: 9 cm², 16 cm², dan 25 cm².',vals);else api.submit(false,`${wrong} jawaban belum tepat (kotak merah).${extra}`,vals);};},
   onSuccess(api){$('.figure',api.body).innerHTML=pythFigure(3,4,Object.assign({areas:true,unit:'cm'},L345));},onDone:done});}},
 {title:'Discover the Relationship',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Ini dia luas ketiga persegi. Perhatikan baik-baik angkanya... Apakah kamu melihat sesuatu yang istimewa? 🤔'));
  createMission(area,mcq({key:'L2.rel',title:'🔍 Temukan Hubungannya',xp:30,prompt:'Perhatikan luas ketiga persegi. <b>Apa hubungan antara luas dua persegi kecil dengan luas persegi terbesar?</b>',figure:()=>pythFigure(3,4,Object.assign({areas:true,unit:'cm'},L345)),
   options:[{t:'9 + 16 = 25 → luas dua persegi kecil <b>dijumlahkan</b> sama dengan luas persegi terbesar',ok:true,why:'Tepat sekali! 9 + 16 = 25.'},{t:'9 × 16 = 25 → luas dua persegi kecil <b>dikalikan</b> sama dengan luas persegi terbesar',why:'9 × 16 = 144, bukan 25.'},{t:'16 − 9 = 25 → <b>selisih</b> luas dua persegi kecil sama dengan luas persegi terbesar',why:'16 − 9 = 7, bukan 25.'},{t:'9 + 25 = 16 → luas persegi terkecil ditambah terbesar sama dengan persegi sedang',why:'9 + 25 = 34, bukan 16.'}],
   hints:['Bandingkan angka 9, 16, dan 25. Coba operasikan dua angka terkecil.','Coba jumlahkan, kalikan, atau kurangkan 9 dan 16. Mana yang hasilnya 25?','9 + 16 = ... ?'],
   explain:'Luas persegi pada sisi miring (25 cm²) <b>sama dengan jumlah</b> luas persegi pada kedua sisi siku-siku (9 cm² + 16 cm²).',onDone:done}));}},
 {title:'Discover the Formula',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Kamu menemukan bahwa <b>9 + 16 = 25</b>. Sekarang kita tuliskan hubungan itu dengan panjang sisinya. Tekan tombol untuk membuka rahasianya langkah demi langkah! ✨'));
  const lines=['<div class="rv-line">Panjang sisi siku-siku: <b>3 cm</b> dan <b>4 cm</b>. Sisi miring: <b>5 cm</b>.<br>Luas persegi = sisi², jadi 9 = 3², 16 = 4², dan 25 = 5².</div>','<div class="rv-line big">3² + 4² = 5²</div>','<div class="rv-line big">9 + 16 = 25 ✔</div>','<div class="rv-line">Jika kedua sisi siku-siku kita sebut <b>a</b> dan <b>b</b>, serta sisi miring kita sebut <b>c</b>, maka:</div><div class="formula-box glow-box">a² + b² = c²</div>','<ul><li><b>a</b> dan <b>b</b> = panjang <b>sisi siku-siku</b> (dua sisi yang membentuk sudut 90°).</li><li><b>c</b> = panjang <b>sisi miring</b> atau <b>hipotenusa</b> (sisi terpanjang, di depan sudut 90°).</li></ul><div class="theorem">📜 <b>Teorema Pythagoras:</b> Pada setiap segitiga siku-siku, kuadrat panjang sisi miring sama dengan jumlah kuadrat panjang kedua sisi siku-sikunya.</div>'];
  const box=el('div','reveal');area.appendChild(box);const btn=el('button','btn btn-purple','🔎 TAMPILKAN LANGKAH 1');area.appendChild(btn);let k=0;
  const quiz=()=>createMission(area,mcq({key:'L2.formula',title:'🧠 Uji Pemahaman Rumus',xp:25,prompt:'Sebuah segitiga siku-siku memiliki sisi siku-siku <b>p</b> dan <b>q</b>, serta sisi miring <b>r</b>. Hubungan yang benar adalah ...',
   options:[{t:'p² + q² = r²',ok:true,why:'Benar! Kuadrat sisi miring (r²) = jumlah kuadrat sisi siku-siku (p² + q²).'},{t:'p² + r² = q²',why:'r adalah sisi miring, jadi r² yang harus berdiri sendiri.'},{t:'p + q = r',why:'Yang dijumlahkan adalah kuadratnya, bukan panjang sisinya.'},{t:'r² + q² = p²',why:'p adalah sisi siku-siku, bukan sisi miring.'}],
   hints:['Hurufnya boleh berbeda, yang penting perannya. Mana sisi miringnya?','Bentuk umum: (sisi siku-siku)² + (sisi siku-siku)² = (sisi miring)².','Sisi miringnya r, sisi siku-sikunya p dan q. Jadi ...² + ...² = r².'],
   explain:'Karena r adalah sisi miring, maka <b>p² + q² = r²</b>. Nama huruf bisa berbeda, tetapi kuadrat sisi miring selalu sama dengan jumlah kuadrat dua sisi siku-siku.',onDone:done}));
  const showNext=()=>{box.insertAdjacentHTML('beforeend',`<div class="rv-item">${lines[k]}</div>`);k++;Sound.sparkle();if(k<lines.length)btn.textContent=`🔎 TAMPILKAN LANGKAH ${k+1}`;else{btn.remove();confetti(30);quiz();}};
  btn.onclick=showNext;
  if(stepAlready()){while(k<lines.length){box.insertAdjacentHTML('beforeend',`<div class="rv-item">${lines[k]}</div>`);k++;}btn.remove();quiz();}}},
 {title:'Interactive Triangle Explorer',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Saatnya bereksperimen! 🔬 Geser slider untuk mengubah panjang sisi <b>a</b> dan <b>b</b>. Perhatikan: apakah luas persegi pada sisi miring <b>selalu</b> sama dengan jumlah luas dua persegi lainnya?'));
  const wrap=el('div','two-col');wrap.innerHTML=`<div class="figure" id="exFig" style="min-height:240px"></div><div class="ex-ctrl"><label for="exA">Sisi tegak a = <b id="exAv">3</b> satuan</label><input type="range" id="exA" min="1" max="12" step="1" value="3"><label for="exB">Sisi alas b = <b id="exBv">4</b> satuan</label><input type="range" id="exB" min="1" max="12" step="1" value="4"><div class="ex-calc" id="exCalc" aria-live="polite"></div><button class="btn btn-sm" id="exReset">🔄 RESET</button><div class="ex-goal" id="exGoal"></div></div>`;
  area.appendChild(wrap);const qBox=el('div');area.appendChild(qBox);
  const A=$('#exA'),B=$('#exB');let goal=S.awarded['L2.goal']!=null,quizOk=false,quizShown=false;
  const finish=()=>{if(goal&&quizOk)done();};
  const showQuiz=()=>{if(quizShown)return;quizShown=true;createMission(qBox,numQ({key:'L2.c25',title:'🧠 Misi 2: Hitung Tanpa Slider',xp:25,prompt:'Slider hanya sampai 12, jadi sekarang gunakan rumus! Sebuah segitiga siku-siku memiliki sisi siku-siku <b>a = 15</b> dan <b>b = 20</b>. Berapa panjang sisi miring <b>c</b>?',label:'c',answer:25,unit:'satuan',hints:hC(15,20,'Sisi c adalah sisi miring. Kuadrat sisi miring = jumlah kuadrat dua sisi siku-siku.'),explain:solveC(15,20,'satuan'),wrongMsg:v=>pyWrong(v,{find:'c',a:15,b:20}),onDone:()=>{quizOk=true;finish();}}));};
  const renderGoal=()=>{const g=$('#exGoal');g.classList.toggle('ok',goal);g.innerHTML=goal?'✅ <b>Misi 1 selesai!</b> a = 6 dan b = 8 menghasilkan c = 10 (6² + 8² = 36 + 64 = 100 = 10²).':'🎯 <b>Misi 1:</b> Geser slider sampai sisi miring <b>c tepat 10 satuan</b>.';};
  const update=()=>{const a=+A.value,b=+B.value,c2=a*a+b*b,c=Math.sqrt(c2),exact=Number.isInteger(c);$('#exAv').textContent=a;$('#exBv').textContent=b;
   $('#exFig').innerHTML=pythFigure(a,b,{areas:true,labels:{a:'a='+a,b:'b='+b,c:'c='+(exact?c:fmt(c))}});
   $('#exCalc').innerHTML=`<div>🟦 Luas persegi a = a² = ${a}² = <b>${a*a}</b></div><div>🟩 Luas persegi b = b² = ${b}² = <b>${b*b}</b></div><div>🟧 Luas persegi c = a² + b² = ${a*a} + ${b*b} = <b>${c2}</b></div><div class="big">c = √${c2} ${exact?'= <b>'+c+'</b>':'≈ <b>'+fmt(c)+'</b>'}</div>${exact?`<span class="triple">✨ Tripel Pythagoras: ${[a,b,c].sort((x,y)=>x-y).join(', ')}</span>`:'<span class="small">c bukan bilangan bulat, dibulatkan 2 angka di belakang koma.</span>'}`;
   if(!goal&&exact&&c===10){goal=true;awardXP('L2.goal',25,$('#exGoal'));recordAnswer('L2.goal',`a=${a}, b=${b}`,true);Sound.correct();confetti(40);renderGoal();showQuiz();}};
  A.addEventListener('input',update);B.addEventListener('input',update);$('#exReset').onclick=()=>{A.value=3;B.value=4;update();Sound.sparkle();};
  renderGoal();update();if(goal)showQuiz();}}
]};

/* ---------------- LEVEL 3: BROKEN BRIDGE ---------------- */
function updateBridge(){const b=$('#lvBanner');if(!b||!LV||LV.n!==3)return;const c=bridgeCount();b.innerHTML=bridgeScene(c,c-1,false);if(c>=6)setTimeout(()=>{const a=$('.bridge-alex',b);if(a)a.classList.add('crossed');toast('🌉 Jembatan berhasil diperbaiki! Alex bisa menyeberang!');},500);}
function formulaQ(cfg){const base=mcq(cfg);return Object.assign({},base,{render(body,api){base.render(body,api);const fig=$('.figure',body),info=el('div','tri-info','👆 Klik sisi segitiga untuk melihat namanya.');fig.after(info);bindTriInfo(fig,info);}});}
LEVEL_DEFS[3]={steps:[
 {title:'Misi A: Find the Hypotenuse',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Oh tidak! 😱 Jembatan kayu menuju Mystery Mountain <b>runtuh</b>! Setiap jawaban benar akan memasang <b>papan jembatan</b> baru. Kita butuh 6 papan. Gunakan rumus yang kamu temukan di Crystal Forest: <b>a² + b² = c²</b>.'));
  createMission(area,numQ({key:'L3.A',title:'🔨 Misi A: Cari Sisi Miring',xp:50,prompt:'Sebuah segitiga siku-siku mempunyai sisi siku-siku <b>6 cm</b> dan <b>8 cm</b>. Tentukan panjang <b>sisi miringnya</b>.',figure:()=>triangleSVG({a:6,b:8,labels:{a:'6 cm',b:'8 cm',c:'c = ?'},unknown:'c'}),label:'c',answer:10,unit:'cm',hints:hC(6,8),explain:solveC(6,8,'cm')+'<p>Jadi, panjang sisi miringnya adalah <b>10 cm</b>.</p>',wrongMsg:v=>pyWrong(v,{find:'c',a:6,b:8}),onSuccess:updateBridge,onDone:done}));}},
 {title:'Misi B: Find the Missing Side',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Bagus! Sekarang tantangannya berbeda: yang diketahui adalah <b>sisi miring</b>. Hati-hati, untuk mencari <b>sisi siku-siku</b> kita menggunakan <b>pengurangan</b>!'));
  createMission(area,numQ({key:'L3.B',title:'🔨 Misi B: Cari Sisi yang Hilang',xp:50,prompt:'Diketahui sisi miring <b>13 cm</b> dan salah satu sisi siku-siku <b>5 cm</b>. Tentukan panjang sisi siku-siku lainnya.',figure:()=>triangleSVG({a:12,b:5,h:280,labels:{a:'a = ?',b:'5 cm',c:'13 cm'},unknown:'a'}),label:'a',answer:12,unit:'cm',hints:hL(13,5),explain:solveL(13,5,'cm')+'<p>Jadi, panjang sisi lainnya adalah <b>12 cm</b>.</p>',wrongMsg:v=>pyWrong(v,{find:'leg',c:13,k:5}),onSuccess:updateBridge,onDone:done}));}},
 {title:'Misi C: Choose the Correct Formula',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Empat papan terakhir! Kali ini kamu tidak perlu menghitung — cukup <b>pilih rumus yang tepat</b>. Klik sisi-sisi segitiga untuk melihat mana sisi miring dan mana sisi siku-siku. 🔍'));
  const H2='Jika mencari <b>sisi miring</b>: jumlahkan kuadrat dua sisi siku-siku. Jika mencari <b>sisi siku-siku</b>: kuadrat sisi miring dikurangi kuadrat sisi siku-siku yang lain.';
  missionSequence(area,[
   formulaQ({key:'L3.C1',title:'📐 Papan 3',xp:25,onSuccess:updateBridge,prompt:'Segitiga PQR siku-siku di <b>Q</b>, dengan PQ = 9 cm dan QR = 12 cm. Rumus yang tepat untuk mencari <b>PR</b> adalah ...',figure:()=>triangleSVG({a:9,b:12,names:['P','R','Q'],labels:{a:'9 cm',b:'12 cm',c:'?'},unknown:'c',clickable:true,info:{a:'PQ — sisi siku-siku (menyentuh sudut siku-siku Q)',b:'QR — sisi siku-siku (menyentuh sudut siku-siku Q)',c:'PR — sisi miring (berhadapan dengan sudut siku-siku Q)'}}),
    options:[{t:'PR² = PQ² + QR²',ok:true,why:'PR adalah sisi miring, jadi kuadratnya = jumlah kuadrat PQ dan QR.'},{t:'PR² = PQ² − QR²',why:'Untuk mencari sisi miring, kuadrat sisi siku-siku dijumlahkan, bukan dikurangkan.'},{t:'PR = PQ + QR',why:'Yang dijumlahkan adalah kuadratnya, bukan panjang sisinya.'},{t:'QR² = PR² − PQ²',why:'Rumus itu untuk mencari QR, padahal yang dicari PR.'}],
    hints:['Tentukan dulu: PR itu sisi miring atau sisi siku-siku? Klik sisi PR pada gambar.',H2,'PR berhadapan dengan sudut siku-siku Q, jadi PR adalah sisi miring → PR² = ...² + ...²'],
    explain:'PR adalah sisi miring, sehingga <b>PR² = PQ² + QR²</b> = 81 + 144 = 225, maka PR = √225 = 15 cm.'}),
   formulaQ({key:'L3.C2',title:'📐 Papan 4',xp:25,onSuccess:updateBridge,prompt:'Segitiga KLM siku-siku di <b>L</b>, dengan KM = 17 cm dan KL = 8 cm. Rumus yang tepat untuk mencari <b>LM</b> adalah ...',figure:()=>triangleSVG({a:8,b:15,names:['K','M','L'],labels:{a:'8 cm',b:'?',c:'17 cm'},unknown:'b',clickable:true,info:{a:'KL — sisi siku-siku (menyentuh sudut siku-siku L)',b:'LM — sisi siku-siku (menyentuh sudut siku-siku L)',c:'KM — sisi miring (berhadapan dengan sudut siku-siku L)'}}),
    options:[{t:'LM² = KM² + KL²',why:'LM adalah sisi siku-siku, jadi gunakan pengurangan.'},{t:'LM² = KM² − KL²',ok:true,why:'LM adalah sisi siku-siku: kuadrat sisi miring dikurangi kuadrat sisi siku-siku lainnya.'},{t:'LM² = KL² − KM²',why:'Urutannya terbalik: hasilnya negatif. Sisi miring yang dikuadratkan lebih dulu.'},{t:'LM = KM − KL',why:'Yang dikurangkan adalah kuadratnya, bukan panjang sisinya.'}],
    hints:['Tentukan dulu: LM itu sisi miring atau sisi siku-siku? Klik sisi LM pada gambar.',H2,'Sisi miringnya KM (di depan sudut L). Jadi LM² = KM² − ...²'],
    explain:'KM adalah sisi miring, LM sisi siku-siku, sehingga <b>LM² = KM² − KL²</b> = 289 − 64 = 225, maka LM = 15 cm.'}),
   formulaQ({key:'L3.C3',title:'📐 Papan 5',xp:25,onSuccess:updateBridge,prompt:'Segitiga XYZ siku-siku di <b>Z</b>, dengan XY = 10 cm dan YZ = 6 cm. Rumus yang tepat untuk mencari <b>XZ</b> adalah ...',figure:()=>triangleSVG({a:8,b:6,names:['X','Y','Z'],labels:{a:'?',b:'6 cm',c:'10 cm'},unknown:'a',clickable:true,info:{a:'XZ — sisi siku-siku (menyentuh sudut siku-siku Z)',b:'YZ — sisi siku-siku (menyentuh sudut siku-siku Z)',c:'XY — sisi miring (berhadapan dengan sudut siku-siku Z)'}}),
    options:[{t:'XZ² = XY² + YZ²',why:'XZ adalah sisi siku-siku, jadi gunakan pengurangan.'},{t:'XY² = XZ² − YZ²',why:'Rumus itu salah: XY adalah sisi miring sehingga XY² = XZ² + YZ².'},{t:'XZ² = XY² − YZ²',ok:true,why:'XZ adalah sisi siku-siku, XY sisi miring.'},{t:'XZ = XY − YZ',why:'Yang dikurangkan adalah kuadratnya.'}],
    hints:['Tentukan dulu: XZ itu sisi miring atau sisi siku-siku? Klik sisi XZ pada gambar.',H2,'Sisi miringnya XY (di depan sudut Z). Jadi XZ² = XY² − ...²'],
    explain:'XY adalah sisi miring, sehingga <b>XZ² = XY² − YZ²</b> = 100 − 36 = 64, maka XZ = 8 cm.'}),
   formulaQ({key:'L3.C4',title:'📐 Papan 6',xp:25,onSuccess:updateBridge,prompt:'Segitiga DEF siku-siku di <b>E</b>, dengan DE = 20 cm dan EF = 21 cm. Rumus yang tepat untuk mencari <b>DF</b> adalah ...',figure:()=>triangleSVG({a:20,b:21,names:['D','F','E'],labels:{a:'20 cm',b:'21 cm',c:'?'},unknown:'c',clickable:true,info:{a:'DE — sisi siku-siku (menyentuh sudut siku-siku E)',b:'EF — sisi siku-siku (menyentuh sudut siku-siku E)',c:'DF — sisi miring (berhadapan dengan sudut siku-siku E)'}}),
    options:[{t:'DF² = DE² − EF²',why:'DF adalah sisi miring, jadi kuadrat sisi siku-siku dijumlahkan.'},{t:'DF = DE + EF',why:'Yang dijumlahkan adalah kuadratnya.'},{t:'EF² = DF² − DE²',why:'Rumus itu untuk mencari EF, padahal yang dicari DF.'},{t:'DF² = DE² + EF²',ok:true,why:'DF adalah sisi miring.'}],
    hints:['Tentukan dulu: DF itu sisi miring atau sisi siku-siku? Klik sisi DF pada gambar.',H2,'DF berhadapan dengan sudut siku-siku E, jadi DF adalah sisi miring → DF² = ...² + ...²'],
    explain:'DF adalah sisi miring, sehingga <b>DF² = DE² + EF²</b> = 400 + 441 = 841, maka DF = √841 = 29 cm.'})
  ],done);}}
]};

/* ---------------- LEVEL 4: MYSTERY MOUNTAIN ---------------- */
const L4POOL=[
 {id:'cable1',type:'cable',title:'Kabel Penyangga Tiang Bendera',story:'Sebuah tiang bendera berdiri tegak lurus di atas tanah datar. Agar tidak roboh, sebuah kabel ditarik lurus dari puncak tiang ke sebuah patok di tanah.',known:['Tinggi tiang = 8 m','Jarak patok ke pangkal tiang = 6 m'],ask:'Berapa panjang kabel penyangga?',find:'c',p:8,q:6,ans:10,unit:'m',ctx:'Tiang dan tanah membentuk sudut siku-siku, sehingga kabel adalah <b>sisi miring</b>.',concl:'panjang kabel penyangga adalah <b>10 m</b>',ill:()=>illCable({h:8,d:6,l:10,unk:'l'})},
 {id:'cable2',type:'cable',title:'Patok Kabel Menara',story:'Sebuah menara pemancar setinggi 24 m berdiri tegak lurus di tanah datar. Menara ditopang kabel sepanjang 25 m yang diikat dari puncak menara ke patok di tanah.',known:['Tinggi menara = 24 m','Panjang kabel = 25 m'],ask:'Berapa jarak patok ke pangkal menara?',find:'leg',c:25,k:24,ans:7,unit:'m',ctx:'Kabel berhadapan dengan sudut siku-siku antara menara dan tanah, jadi kabel adalah <b>sisi miring</b>. Jarak patok adalah <b>sisi siku-siku</b>.',concl:'jarak patok ke pangkal menara adalah <b>7 m</b>',ill:()=>illCable({h:24,d:7,l:25,unk:'d'})},
 {id:'field1',type:'field',title:'Diagonal Lapangan',story:'Alex berlari lurus dari satu pojok lapangan berbentuk persegi panjang ke pojok yang berseberangan (melewati diagonal lapangan).',known:['Panjang lapangan = 40 m','Lebar lapangan = 30 m'],ask:'Berapa panjang diagonal lapangan?',find:'c',p:40,q:30,ans:50,unit:'m',ctx:'Panjang dan lebar persegi panjang saling tegak lurus, sehingga diagonal adalah <b>sisi miring</b>.',concl:'panjang diagonal lapangan adalah <b>50 m</b>',ill:()=>illField({p:40,l:30,d:50,unk:'d'})},
 {id:'field2',type:'field',title:'Jalan Setapak di Taman',story:'Sebuah taman berbentuk persegi panjang akan dibuatkan jalan setapak lurus dari satu pojok ke pojok seberangnya.',known:['Panjang taman = 24 m','Lebar taman = 7 m'],ask:'Berapa panjang jalan setapak tersebut?',find:'c',p:24,q:7,ans:25,unit:'m',ctx:'Panjang dan lebar taman saling tegak lurus, sehingga jalan setapak diagonal adalah <b>sisi miring</b>.',concl:'panjang jalan setapak adalah <b>25 m</b>',ill:()=>illField({p:24,l:7,d:25,unk:'d'})},
 {id:'ladder1',type:'ladder',title:'Tangga Perpustakaan Desa',story:'Sebuah tangga sepanjang 10 m disandarkan pada dinding gedung perpustakaan yang tegak lurus dengan tanah.',known:['Panjang tangga = 10 m','Jarak kaki tangga ke dinding = 6 m'],ask:'Berapa tinggi dinding yang dicapai ujung atas tangga?',find:'leg',c:10,k:6,ans:8,unit:'m',ctx:'Tangga berhadapan dengan sudut siku-siku antara dinding dan tanah, jadi tangga adalah <b>sisi miring</b>. Tinggi dinding adalah <b>sisi siku-siku</b>.',concl:'tinggi dinding yang dicapai tangga adalah <b>8 m</b>',ill:()=>illLadder({d:6,h:8,l:10,unk:'h'})},
 {id:'ladder2',type:'ladder',title:'Tangga Pemadam Kebakaran',story:'Petugas pemadam kebakaran memasang tangga lurus dari tanah ke sebuah jendela gedung. Dinding gedung tegak lurus dengan tanah.',known:['Tinggi jendela dari tanah = 24 m','Jarak kaki tangga ke dinding gedung = 7 m'],ask:'Berapa panjang tangga yang dibutuhkan?',find:'c',p:24,q:7,ans:25,unit:'m',ctx:'Dinding dan tanah membentuk sudut siku-siku, sehingga tangga adalah <b>sisi miring</b>.',concl:'panjang tangga yang dibutuhkan adalah <b>25 m</b>',ill:()=>illLadder({d:7,h:24,l:25,unk:'l'})},
 {id:'travel1',type:'travel',title:'Jarak Terpendek Bersepeda',story:'Alex bersepeda 8 km ke arah timur, lalu berbelok dan bersepeda 15 km ke arah utara.',known:['Jarak ke timur = 8 km','Jarak ke utara = 15 km'],ask:'Berapa jarak terpendek (garis lurus) dari posisi awal ke posisi akhir Alex?',find:'c',p:8,q:15,ans:17,unit:'km',ctx:'Arah timur dan utara saling tegak lurus, sehingga jarak terpendek adalah <b>sisi miring</b>.',concl:'jarak terpendeknya adalah <b>17 km</b>',ill:()=>illTravel({x:8,y:15,d:17,unk:'d',start:'Awal',end:'Akhir'})},
 {id:'travel2',type:'travel',title:'Perahu Nelayan',story:'Sebuah perahu nelayan berlayar 12 km ke arah barat, kemudian 5 km ke arah selatan.',known:['Jarak ke barat = 12 km','Jarak ke selatan = 5 km'],ask:'Berapa jarak perahu sekarang dari dermaga (garis lurus)?',find:'c',p:12,q:5,ans:13,unit:'km',ctx:'Arah barat dan selatan saling tegak lurus, sehingga jarak langsung ke dermaga adalah <b>sisi miring</b>.',concl:'jarak perahu dari dermaga adalah <b>13 km</b>',ill:()=>illTravel({x:12,y:5,d:13,unk:'d',xdir:'barat',ydir:'selatan',start:'Dermaga',end:'Perahu'})},
 {id:'tree1',type:'tree',title:'Tinggi Pohon Beringin',story:'Seutas tali direntangkan lurus dari puncak pohon ke sebuah patok di tanah. Pohon tumbuh tegak lurus terhadap tanah datar.',known:['Panjang tali = 17 m','Jarak patok ke pangkal pohon = 8 m'],ask:'Berapa tinggi pohon tersebut?',find:'leg',c:17,k:8,ans:15,unit:'m',ctx:'Tali berhadapan dengan sudut siku-siku antara pohon dan tanah, jadi tali adalah <b>sisi miring</b>. Tinggi pohon adalah <b>sisi siku-siku</b>.',concl:'tinggi pohon adalah <b>15 m</b>',ill:()=>illTree({h:15,d:8,l:17,unk:'h'})},
 {id:'tree2',type:'tree',title:'Tali Penyangga Pohon',story:'Sebuah pohon tegak lurus di tanah datar diberi tali penyangga yang ditarik lurus dari puncaknya ke patok di tanah.',known:['Tinggi pohon = 9 m','Jarak patok ke pangkal pohon = 12 m'],ask:'Berapa panjang tali yang dibutuhkan?',find:'c',p:9,q:12,ans:15,unit:'m',ctx:'Pohon dan tanah membentuk sudut siku-siku, sehingga tali adalah <b>sisi miring</b>.',concl:'panjang tali yang dibutuhkan adalah <b>15 m</b>',ill:()=>illTree({h:9,d:12,l:15,unk:'l'})}
];
function ctxQ(it,key,idx){const isC=it.find==='c';return numQ({key,title:`🏔️ Tantangan ${idx}: ${it.title}`,xp:30,prompt:`<p>${it.story}</p><div class="known"><b>Diketahui:</b><ul>${it.known.map(k=>`<li>${k}</li>`).join('')}</ul><b>Ditanya:</b> ${it.ask}</div>`,figure:it.ill,answer:it.ans,unit:it.unit,hints:isC?hC(it.p,it.q,it.ctx):hL(it.c,it.k,it.ctx),explain:`<p>${it.ctx}</p>`+(isC?solveC(it.p,it.q,it.unit,'x'):solveL(it.c,it.k,it.unit,'x'))+`<p>Jadi, ${it.concl}.</p>`,wrongMsg:v=>pyWrong(v,isC?{find:'c',a:it.p,b:it.q}:{find:'leg',c:it.c,k:it.k})});}
function getL4Set(){if(!S.l4set||S.l4set.length!==5){const types=['cable','field','ladder','travel','tree'];S.l4set=shuffle(types.map(t=>shuffle(L4POOL.filter(p=>p.type===t))[0].id));save();}return S.l4set.map(id=>L4POOL.find(p=>p.id===id));}
LEVEL_DEFS[4]={steps:[
 {title:'Misi A: The Ladder',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Selamat datang di <b>Mystery Mountain</b>! ⛰️ Di sini, Teorema Pythagoras dipakai untuk masalah <b>kehidupan nyata</b>. Kuncinya: temukan <b>segitiga siku-siku</b> yang tersembunyi, lalu tentukan mana <b>sisi miringnya</b>.'));
  createMission(area,numQ({key:'L4.A',title:'🪜 Misi A: Panjang Tangga',xp:50,prompt:'<p>Alex harus memanjat tembok batu. Ia menyandarkan tangga pada tembok yang tegak lurus dengan tanah.</p><div class="known"><b>Diketahui:</b><ul><li>Jarak kaki tangga ke tembok = 5 meter</li><li>Tinggi yang dicapai tangga = 12 meter</li></ul><b>Ditanya:</b> Berapa panjang tangga?</div>',figure:()=>illLadder({d:5,h:12,l:13,unk:'l'}),answer:13,unit:'meter',hints:hC(5,12,'Tembok dan tanah membentuk sudut siku-siku. Tangga berada di depan sudut siku-siku itu, jadi tangga adalah <b>sisi miring</b>.'),explain:'<p>Tembok ⟂ tanah, sehingga tangga adalah sisi miring.</p>'+solveC(5,12,'meter','x')+'<p>Jadi, panjang tangga adalah <b>13 meter</b>.</p>',wrongMsg:v=>pyWrong(v,{find:'c',a:5,b:12}),onDone:done}));}},
 {title:'Misi B: The Shortcut',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Alex ingin ke <b>Gua Kristal</b>. Jalur biasa berbelok membentuk sudut siku-siku. Ada <b>jalur pintas diagonal</b>! Berapa panjangnya?'));
  createMission(area,numQ({key:'L4.B',title:'🧭 Misi B: Jalan Pintas',xp:50,prompt:'<p>Dari Pos Pendakian, jalur biasa menuju Gua Kristal adalah berjalan ke timur lalu ke utara (kedua jalur saling tegak lurus). Ada jalur pintas diagonal langsung dari Pos ke Gua.</p><div class="known"><b>Diketahui:</b><ul><li>Jarak horizontal = 9 meter</li><li>Jarak vertikal = 12 meter</li></ul><b>Ditanya:</b> Tentukan panjang jalur diagonal.</div>',figure:()=>illTravel({x:9,y:12,d:15,unk:'d',start:'Pos',end:'Gua',unit:'m'}),answer:15,unit:'meter',hints:hC(9,12,'Jalur horizontal dan vertikal saling tegak lurus. Jalur diagonal berada di depan sudut siku-siku, jadi jalur diagonal adalah <b>sisi miring</b>.'),explain:'<p>Jalur horizontal ⟂ jalur vertikal, sehingga jalur diagonal adalah sisi miring.</p>'+solveC(9,12,'meter','d')+'<p>Jadi, panjang jalur diagonal adalah <b>15 meter</b> (lebih pendek 6 m dibanding jalur biasa 9 + 12 = 21 m).</p>',wrongMsg:v=>pyWrong(v,{find:'c',a:9,b:12}),onDone:done}));}},
 {title:'Misi C: Real-Life Challenge',render(area,done){
  area.insertAdjacentHTML('beforeend',profSay('Tantangan terakhir di gunung ini: <b>5 soal kehidupan nyata</b> yang dipilih acak! Baca soal dengan teliti, perhatikan ilustrasinya, lalu tentukan: yang dicari itu <b>sisi miring</b> atau <b>sisi siku-siku</b>?'));
  missionSequence(area,getL4Set().map((it,i)=>ctxQ(it,'L4.C'+(i+1),i+1)),done);}}
]};

/* ---------------- LEVEL 5: DRAGON CASTLE (FINAL CHALLENGE) ---------------- */
const FQ=[
 {cat:'Identifikasi Konsep',type:'mcq',q:'Segitiga PQR siku-siku di Q. Sisi miring segitiga tersebut adalah ...',fig:()=>triangleSVG({a:3,b:4,names:['P','R','Q'],w:320,h:220,pad:50}),opts:['PQ','QR','PR','Tidak ada sisi miring'],ans:2,explain:'Sisi miring berhadapan dengan sudut siku-siku. Sudut siku-siku di Q, maka sisi miringnya adalah <b>PR</b>.'},
 {cat:'Identifikasi Konsep',type:'mcq',q:'Pernyataan yang BENAR tentang sisi miring pada segitiga siku-siku adalah ...',opts:['Sisi terpendek pada segitiga siku-siku','Sisi terpanjang dan berhadapan dengan sudut siku-siku','Sisi yang membentuk (mengapit) sudut siku-siku','Selalu merupakan sisi alas'],ans:1,explain:'Sisi miring (hipotenusa) berhadapan dengan sudut 90° (sudut terbesar), sehingga selalu menjadi <b>sisi terpanjang</b>. Sisi yang mengapit sudut siku-siku adalah sisi siku-siku.'},
 {cat:'Pemahaman Rumus',type:'mcq',q:'Segitiga KLM siku-siku di L. Hubungan Pythagoras yang benar adalah ...',fig:()=>triangleSVG({a:3,b:4,names:['K','M','L'],w:320,h:220,pad:50}),opts:['KL² = KM² + LM²','KM² = KL² + LM²','LM² = KL² + KM²','KM = KL + LM'],ans:1,explain:'Sudut siku-siku di L, sehingga sisi miringnya KM. Maka <b>KM² = KL² + LM²</b>.'},
 {cat:'Pemahaman Rumus',type:'mcq',q:'Pada sebuah segitiga siku-siku, c adalah sisi miring, sedangkan a dan b adalah sisi siku-siku. Rumus untuk mencari b adalah ...',opts:['b² = a² + c²','b² = c² − a²','b² = a² − c²','b = c − a'],ans:1,explain:'Dari a² + b² = c², kedua ruas dikurangi a², sehingga <b>b² = c² − a²</b>. Untuk mencari sisi siku-siku digunakan pengurangan, dengan kuadrat sisi miring ditulis lebih dulu.'},
 {cat:'Perhitungan',type:'num',q:'Sebuah segitiga siku-siku memiliki sisi siku-siku 9 cm dan 12 cm. Berapa panjang sisi miringnya?',fig:()=>triangleSVG({a:9,b:12,labels:{a:'9 cm',b:'12 cm',c:'?'},unknown:'c'}),ans:15,unit:'cm',explain:solveC(9,12,'cm')},
 {cat:'Perhitungan',type:'num',q:'Sisi miring sebuah segitiga siku-siku adalah 26 cm dan salah satu sisi siku-sikunya 10 cm. Berapa panjang sisi siku-siku yang lain?',fig:()=>triangleSVG({a:24,b:10,h:270,labels:{a:'?',b:'10 cm',c:'26 cm'},unknown:'a'}),ans:24,unit:'cm',explain:solveL(26,10,'cm')},
 {cat:'Perhitungan',type:'num',q:'Segitiga ABC siku-siku di B dengan AB = 16 cm dan BC = 30 cm. Berapa panjang AC?',fig:()=>triangleSVG({a:16,b:30,names:['A','C','B'],labels:{a:'16 cm',b:'30 cm',c:'?'},unknown:'c'}),ans:34,unit:'cm',explain:solveC(16,30,'cm','AC')},
 {cat:'Kontekstual',type:'num',q:'Sebuah tangga sepanjang 2,5 m disandarkan pada dinding yang tegak lurus dengan lantai. Jarak kaki tangga ke dinding 0,7 m. Berapa tinggi dinding yang dicapai ujung tangga?',fig:()=>illLadder({d:.7,h:2.4,l:2.5,unk:'h'}),ans:2.4,unit:'m',explain:'<p>Tangga adalah sisi miring, tinggi dinding adalah sisi siku-siku.</p>'+solveL(2.5,.7,'m','t')},
 {cat:'Kontekstual',type:'num',q:'Sebuah kapal berlayar 12 km ke arah timur, kemudian 16 km ke arah utara. Berapa jarak kapal sekarang dari titik keberangkatan (garis lurus)?',fig:()=>illTravel({x:12,y:16,d:20,unk:'d',start:'Pelabuhan',end:'Kapal'}),ans:20,unit:'km',explain:'<p>Arah timur dan utara saling tegak lurus, sehingga jarak langsung adalah sisi miring.</p>'+solveC(12,16,'km','d')},
 {cat:'Penalaran',type:'reason',q:'Sebuah segitiga siku-siku memiliki sisi miring 25 cm. Salah satu sisi siku-sikunya 7 cm. Seorang siswa menyatakan bahwa sisi lainnya adalah <b>18 cm</b>. Apakah pernyataan tersebut benar? Jelaskan alasanmu.',fig:()=>triangleSVG({a:24,b:7,h:270,labels:{a:'?',b:'7 cm',c:'25 cm'},unknown:'a'}),ans:24,unit:'cm',explain:'<p>Pernyataan siswa tersebut <b>SALAH</b>.</p>'+solveL(25,7,'cm','x')+'<p>Pemeriksaan: jika sisi lainnya 18 cm, maka 18² + 7² = 324 + 49 = 373 ≠ 625 = 25². Siswa tersebut kemungkinan hanya mengurangkan panjang sisi (25 − 7 = 18), padahal yang dikurangkan seharusnya <b>kuadratnya</b>.</p>'}
];
function keyText(q){if(q.type==='mcq')return String.fromCharCode(65+q.ans)+'. '+q.opts[q.ans];if(q.type==='reason')return 'Pernyataan SALAH; sisi yang benar 24 cm (√(625 − 49) = √576 = 24).';return fmt(q.ans)+' '+q.unit;}
function reasonRubric(dec,v,txt){const items=[
 {label:'Keputusan tepat: pernyataan siswa SALAH',max:10,ok:dec==='salah'},
 {label:'Panjang sisi yang benar = 24 cm',max:10,ok:near(v,24)},
 {label:'Penjelasan menyebut kuadrat (mis. 25² = 625, 7² = 49, atau kata "kuadrat")',max:4,ok:/625|\b49\b|25\s*(²|\^\s*2|x\s*25|×\s*25)|kuadrat|pangkat/i.test(txt)},
 {label:'Penjelasan memakai pengurangan (mis. 625 − 49, atau kata "dikurangi/selisih")',max:3,ok:/kurang|selisih|\d\s*[-−]\s*\d|576/i.test(txt)},
 {label:'Penjelasan menyebut hasil (24, √576, akar) atau menguji 18 (18² + 7² = 373 ≠ 625)',max:3,ok:/\b24\b|akar|√|324|373|18\s*(²|\^)/i.test(txt)}];
 return{items,pts:items.reduce((s,it)=>s+(it.ok?it.max:0),0)};}
function rubricHTML(items){return `<div class="explain"><b>📝 Rubrik penilaian:</b><ul class="rubric">${items.map(it=>`<li>${it.ok?'✅':'⬜'} ${it.label} — <b>${it.ok?it.max:0}/${it.max}</b></li>`).join('')}</ul><p class="small">⚠️ Bagian penjelasan dinilai otomatis dengan <b>pencocokan kata kunci</b>, bukan pemahaman makna. Guru disarankan membaca ulang penjelasan siswa di halaman Pembahasan.</p></div>`;}
function setL5XP(points){const prev=levelXP(5);if(points>prev){Object.keys(S.awarded).filter(k=>k.startsWith('L5.')).forEach(k=>delete S.awarded[k]);S.awarded['L5.final']=points;recalcXP();save();updateHUD();floatXP('+'+(points-prev)+' XP');}}
function reviewHTML(run){return run.answers.map((a,i)=>{const q=FQ[i];return `<div class="panel review-card ${a.ok?'ok':'bad'}"><div class="fq-top"><span class="tag">${q.cat}</span><b>${a.ok?'✅ Benar':'❌ Belum tepat'} • ${a.pts}/30 poin</b></div><p class="fq-text">${i+1}. ${q.q}</p>${q.fig?`<div class="figure" style="max-width:340px;margin:8px auto">${q.fig()}</div>`:''}<p><b>Jawabanmu:</b> ${esc(a.value)}</p>${a.text?`<p><b>Penjelasanmu:</b></p><div class="quote">${esc(a.text)}</div>`:''}${a.rubric?rubricHTML(a.rubric):''}<p><b>Kunci jawaban:</b> ${keyText(q)}</p><div class="explain"><b>📘 Pembahasan:</b>${q.explain}</div></div>`;}).join('');}
LEVEL_DEFS[5]={steps:[{title:'Final Challenge',render(area,done){
 const box=el('div');area.appendChild(box);const revBox=el('div');area.appendChild(revBox);
 const intro=()=>{revBox.innerHTML='';const best=S.finalBest;box.innerHTML=profSay(`Inilah <b>Dragon Castle</b>! 🐉 Sang Naga penjaga hanya membuka gerbang bagi petualang yang benar-benar memahami Teorema Pythagoras. Kumpulkan semua yang telah kamu pelajari dan jawab <b>10 soal Final Challenge</b>. Semangat, ${esc(S.name)}!`)+`<div class="panel-lite"><h4>📋 Aturan Final Challenge</h4><ul><li>10 soal: 2 identifikasi konsep, 2 pemahaman rumus, 3 perhitungan, 2 kontekstual, dan 1 penalaran.</li><li>Soal ditampilkan satu per satu. Tombol <b>PERIKSA</b> aktif setelah kamu menjawab — tidak bisa melewati soal.</li><li>Setiap soal hanya diperiksa <b>satu kali</b>; setelah itu feedback dan pembahasan ditampilkan.</li><li>Setiap soal bernilai 30 poin (= 30 XP), total 300. Nilai Final = poin ÷ 3.</li><li>Soal penalaran dinilai dengan rubrik: keputusan (10), jawaban angka (10), dan kata kunci penjelasan (10).</li><li>Final Challenge boleh diulang; nilai & XP <b>terbaik</b> yang disimpan.</li><li>Badge <b>Pythagoras Master</b> diberikan jika nilai Final minimal <b>60</b>.</li></ul>${best?`<p class="fred">🏅 Nilai Final terbaikmu: ${best.score} (${best.points}/300 poin)</p>`:''}</div><div class="modal-btns"><button class="btn btn-red" id="fcStart">🐉 ${best?'ULANGI':'MULAI'} FINAL CHALLENGE</button></div>`;
  $('#fcStart').onclick=()=>{S.final={answers:[],done:false,startedAt:Date.now()};save();renderQ();};};
 const renderQ=()=>{revBox.innerHTML='';const i=S.final.answers.length;if(i>=FQ.length)return finishRun();const q=FQ[i];
  box.innerHTML=`<div class="fq-top"><span class="tag">${q.cat}</span><span class="fred">Soal ${i+1} dari ${FQ.length}</span></div><div class="bar"><i style="width:${i/FQ.length*100}%"></i></div><div class="mission panel"><p class="fq-text">${i+1}. ${q.q}</p>${q.fig?`<div class="figure">${q.fig()}</div>`:''}<div class="fq-ans"></div><div class="feedback hidden"></div><div class="num-row fq-foot"><button class="btn btn-green" id="fqCheck" disabled>✔ PERIKSA</button><span class="small" id="fqNote">Jawab soal terlebih dahulu untuk mengaktifkan tombol PERIKSA.</span></div></div>`;
  const ans=$('.fq-ans',box),chk=$('#fqCheck'),fb=$('.feedback',box);let getVal;
  if(q.type==='mcq'){let sel=null;ans.innerHTML=`<div class="opts">${q.opts.map((o,j)=>`<button class="opt" data-j="${j}">${String.fromCharCode(65+j)}. ${o}</button>`).join('')}</div>`;$$('.opt',ans).forEach(b=>b.onclick=()=>{$$('.opt',ans).forEach(x=>x.classList.remove('sel'));b.classList.add('sel');sel=+b.dataset.j;chk.disabled=false;});getVal=()=>{const ok=sel===q.ans;return{value:String.fromCharCode(65+sel)+'. '+q.opts[sel],ok,pts:ok?30:0,mark:()=>$$('.opt',ans)[sel].classList.add(ok?'right':'wrong')};};}
  else if(q.type==='num'){ans.innerHTML=`<div class="num-row"><label class="fred" for="fqNum">Jawaban:</label><input class="num-input" id="fqNum" type="text" inputmode="decimal" placeholder="?" autocomplete="off"><span class="unit">${q.unit}</span></div><p class="small">Gunakan koma atau titik untuk desimal (contoh: 2,4).</p>`;const inp=$('#fqNum');inp.addEventListener('input',()=>{chk.disabled=isNaN(parseNum(inp.value));});inp.addEventListener('keydown',e=>{if(e.key==='Enter'&&!chk.disabled)chk.click();});getVal=()=>{const v=parseNum(inp.value),ok=near(v,q.ans);return{value:inp.value.trim()+' '+q.unit,ok,pts:ok?30:0,mark:()=>inp.classList.add(ok?'ok':'bad')};};}
  else{ans.innerHTML=`<div class="quote">"Sisi lainnya adalah 18 cm." — pernyataan seorang siswa</div><p class="fred" style="margin-top:10px">a) Apakah pernyataan tersebut benar?</p><div class="radio-row"><label><input type="radio" name="fqDec" value="benar"> Benar</label><label><input type="radio" name="fqDec" value="salah"> Salah</label></div><p class="fred">b) Berapa panjang sisi siku-siku yang benar?</p><div class="num-row"><input class="num-input" id="fqNum" type="text" inputmode="decimal" placeholder="?" autocomplete="off" aria-label="Panjang sisi"><span class="unit">cm</span></div><p class="fred" style="margin-top:10px">c) Jelaskan alasanmu (tuliskan langkah perhitungannya):</p><textarea class="text-input" id="fqTxt" placeholder="Contoh: Untuk mencari sisi siku-siku, saya menghitung ..."></textarea><p class="small">Minimal 15 karakter. Penjelasan dinilai dengan rubrik kata kunci yang transparan.</p>`;
   const upd=()=>{chk.disabled=!$('input[name=fqDec]:checked',ans)||isNaN(parseNum($('#fqNum').value))||$('#fqTxt').value.trim().length<15;};ans.addEventListener('input',upd);ans.addEventListener('change',upd);
   getVal=()=>{const dec=$('input[name=fqDec]:checked',ans).value,raw=$('#fqNum').value.trim(),txt=$('#fqTxt').value.trim();const r=reasonRubric(dec,parseNum(raw),txt);return{value:`Pernyataan ${dec==='salah'?'SALAH':'BENAR'}; sisi yang benar = ${raw} cm`,ok:r.pts>=20,pts:r.pts,rubric:r.items,text:txt,mark:()=>{}};};}
  chk.onclick=()=>{const r=getVal();r.mark();$$('input,button.opt,textarea',ans).forEach(x=>x.disabled=true);chk.remove();$('#fqNote').remove();
   S.final.answers.push({value:r.value,ok:r.ok,pts:r.pts,rubric:r.rubric||null,text:r.text||null});recordAnswer('L5.q'+(i+1),r.value,r.ok);save();r.ok?Sound.correct():Sound.wrong();
   fb.className='feedback '+(r.ok?'ok':'bad');fb.innerHTML=`<h4>${r.ok?'🎉 Benar!':'❌ Belum tepat'} (${r.pts}/30 poin)</h4>${r.ok?'':`<p><b>Kunci jawaban:</b> ${keyText(q)}</p>`}${r.rubric?rubricHTML(r.rubric):''}<div class="explain"><b>📘 Pembahasan:</b>${q.explain}</div>`;
   const nb=el('button','btn btn-blue',i<FQ.length-1?'SOAL BERIKUTNYA ➜':'🏁 LIHAT HASIL FINAL');nb.onclick=()=>{renderQ();box.scrollIntoView({behavior:'smooth',block:'start'});};$('.fq-foot',box).appendChild(nb);};};
 const finishRun=()=>{const a=S.final.answers,points=a.reduce((s,x)=>s+x.pts,0),run={answers:a,points,score:Math.round(points/300*100),correct:a.filter(x=>x.ok).length,date:Date.now()};S.final.done=true;S.finalLast=run;if(!S.finalBest||points>S.finalBest.points)S.finalBest=run;setL5XP(points);save();summary();};
 const summary=()=>{const r=S.finalLast,best=S.finalBest;box.innerHTML=`<div class="center"><h3>🏁 Final Challenge Selesai!</h3><div class="score-big">${r.score}</div><p class="fred">Poin: ${r.points}/300 • Benar: ${r.correct}/10</p>${best&&best.date!==r.date?`<p class="small">Nilai terbaik tersimpan: ${best.score}</p>`:''}</div>${profSay(r.score>=60?'Luar biasa! 🎊 Sang Naga mengakui kehebatanmu dan gerbang kastil terbuka lebar. Klaim <b>kristal terakhir</b> dan badge <b>Pythagoras Master</b>!':'Gerbang kastil terbuka dan kamu tetap bisa mengklaim kristal terakhir. Namun, nilaimu belum mencapai 60 untuk badge <b>Pythagoras Master</b>. Pelajari pembahasan dan Buku Pengetahuan, lalu ulangi Final Challenge ya! 💪')}<div class="modal-btns"><button class="btn btn-yellow" id="fcClaim">🏆 KLAIM KRISTAL TERAKHIR</button><button class="btn btn-blue" id="fcReview">📋 LIHAT PEMBAHASAN</button><button class="btn" id="fcRetry">🔄 ULANGI FINAL</button></div>`;
  $('#fcClaim').onclick=()=>finishLevel(5);$('#fcReview').onclick=()=>{revBox.innerHTML='<h3 style="margin-top:16px">📋 Pembahasan Final Challenge</h3>'+reviewHTML(r);revBox.scrollIntoView({behavior:'smooth'});};$('#fcRetry').onclick=()=>{S.final={answers:[],done:false,startedAt:Date.now()};save();renderQ();};done();};
 if(S.final&&!S.final.done)renderQ();else if(S.final&&S.final.done&&S.finalLast&&!S.completed.includes(5))summary();else intro();}}]};

/* ========== 9. BUKU PENGETAHUAN ========== */
const BOOK=[
 {t:'1. Pengertian',h:()=>`<h3>Apa itu Teorema Pythagoras?</h3><p><b>Teorema Pythagoras</b> adalah aturan yang menyatakan hubungan antara panjang sisi-sisi pada <b>segitiga siku-siku</b>. Teorema ini dinamai dari <b>Pythagoras</b>, matematikawan Yunani yang hidup sekitar tahun 570–495 SM. Hubungan ini juga sudah dikenal oleh bangsa Babilonia, Mesir, India, dan Tiongkok kuno.</p><div class="theorem">📜 <b>Bunyi Teorema Pythagoras:</b> Pada setiap segitiga siku-siku, kuadrat panjang sisi miring sama dengan jumlah kuadrat panjang kedua sisi siku-sikunya.</div><div class="formula-box">a² + b² = c²</div><p>⚠️ Teorema ini <b>hanya berlaku untuk segitiga siku-siku</b>.</p><p>🔢 <b>Ingat kuadrat & akar:</b> 5² = 5 × 5 = 25, dan √25 = 5 karena 5 × 5 = 25.</p>`},
 {t:'2. Unsur Segitiga',h:()=>`<h3>Unsur-unsur Segitiga Siku-siku</h3><div class="figure">${triangleSVG({a:3,b:4,w:400,h:260,pad:84,labels:{a:'a (tegak)',b:'b (alas)',c:'c (miring)'},colors:{a:'#1864ab',b:'#2b8a3e',c:'#d9480f'}})}</div><ul><li><b>Sudut siku-siku</b>: sudut yang besarnya 90°, ditandai simbol kotak kecil (di titik C).</li><li><b>Sisi siku-siku</b>: dua sisi yang mengapit sudut siku-siku, yaitu <b>sisi alas</b> (b = BC) dan <b>sisi tegak</b> (a = AC).</li><li><b>Sisi miring (hipotenusa)</b>: sisi di depan sudut siku-siku (c = AB). Sisi miring selalu <b>terpanjang</b>.</li></ul><p>💡 <b>Cara cepat:</b> cari tanda kotak, lalu sisi yang <b>tidak menyentuh</b> sudut itu adalah sisi miring.</p>`},
 {t:'3. Visualisasi Rumus',h:()=>`<h3>Visualisasi Penemuan Rumus</h3><div class="figure">${pythFigure(3,4,{areas:true,unit:'cm',labels:{a:'3 cm',b:'4 cm',c:'5 cm'}})}</div><p>Jika pada setiap sisi segitiga siku-siku dibuat sebuah persegi:</p><ul><li>Persegi pada sisi 3 cm → luas 3² = <b>9 cm²</b></li><li>Persegi pada sisi 4 cm → luas 4² = <b>16 cm²</b></li><li>Persegi pada sisi miring 5 cm → luas 5² = <b>25 cm²</b></li></ul><div class="formula-box">9 + 16 = 25<br>3² + 4² = 5²</div><p>Luas persegi pada sisi miring <b>sama dengan jumlah</b> luas persegi pada kedua sisi siku-siku. Inilah asal rumus <b>a² + b² = c²</b>.</p>`},
 {t:'4. Mencari Sisi Miring',h:()=>`<h3>Rumus Mencari Sisi Miring</h3><div class="formula-box">c² = a² + b²<br>c = √(a² + b²)</div><div class="example"><b>Contoh 1:</b> Sisi siku-siku 6 cm dan 8 cm. Tentukan sisi miringnya.${solveC(6,8,'cm')}</div><div class="example"><b>Contoh 2:</b> Sisi siku-siku 5 cm dan 12 cm.${solveC(5,12,'cm')}</div><p>💡 Langkah: (1) kuadratkan kedua sisi siku-siku, (2) <b>jumlahkan</b>, (3) tarik akar kuadratnya.</p>`},
 {t:'5. Mencari Sisi Siku-siku',h:()=>`<h3>Rumus Mencari Sisi Siku-siku</h3><div class="formula-box">a² = c² − b² &nbsp;→&nbsp; a = √(c² − b²)<br>b² = c² − a² &nbsp;→&nbsp; b = √(c² − a²)</div><div class="example"><b>Contoh 1:</b> Sisi miring 13 cm, sisi siku-siku 5 cm. Tentukan sisi lainnya.${solveL(13,5,'cm')}</div><div class="example"><b>Contoh 2:</b> Sisi miring 10 cm, sisi siku-siku 6 cm.${solveL(10,6,'cm','b')}</div><p class="warn">⚠️ Saat mencari sisi siku-siku, gunakan <b>PENGURANGAN</b>, dan kuadrat sisi miring selalu ditulis <b>lebih dulu</b> (c² − b², bukan b² − c²).</p>`},
 {t:'6. Tripel Pythagoras',h:()=>`<h3>Tripel Pythagoras</h3><p><b>Tripel Pythagoras</b> adalah tiga bilangan asli yang memenuhi a² + b² = c². Tiga bilangan itu dapat menjadi panjang sisi segitiga siku-siku.</p><table><tr><th>a</th><th>b</th><th>c</th><th>Pemeriksaan</th></tr>${[[3,4,5],[5,12,13],[8,15,17],[7,24,25],[20,21,29],[9,40,41],[6,8,10],[9,12,15]].map(([a,b,c])=>`<tr><td>${a}</td><td>${b}</td><td>${c}</td><td>${a*a} + ${b*b} = ${c*c}</td></tr>`).join('')}</table><p>💡 <b>Kelipatan</b> tripel juga tripel: (3, 4, 5) × 2 = (6, 8, 10); (3, 4, 5) × 3 = (9, 12, 15).</p><div class="example"><b>Menentukan jenis segitiga</b> (c = sisi terpanjang):<ul><li>c² = a² + b² → segitiga <b>siku-siku</b></li><li>c² &lt; a² + b² → segitiga <b>lancip</b></li><li>c² &gt; a² + b² → segitiga <b>tumpul</b></li></ul>Contoh: 6, 7, 9 → 81 &lt; 36 + 49 = 85, jadi segitiga lancip.</div>`},
 {t:'7. Penerapan',h:()=>`<h3>Penerapan dalam Kehidupan Sehari-hari</h3><ul><li>🪜 Panjang tangga yang disandarkan ke dinding</li><li>🗼 Panjang kabel penyangga tiang atau menara</li><li>⚽ Jarak diagonal lapangan atau layar TV</li><li>🧭 Jarak terpendek perjalanan (navigasi)</li><li>🌳 Mengukur tinggi pohon atau bangunan</li></ul><div class="example"><b>Contoh:</b> Tangga bersandar pada tembok. Kaki tangga 5 m dari tembok, tinggi yang dicapai 12 m. Berapa panjang tangga?<div class="figure" style="max-width:360px;margin:8px auto">${illLadder({d:5,h:12,l:13,unk:'l'})}</div>${solveC(5,12,'m','x')}</div><div class="example"><b>Contoh:</b> Berjalan 8 km ke timur lalu 15 km ke utara. Jarak terpendeknya:<div class="figure" style="max-width:360px;margin:8px auto">${illTravel({x:8,y:15,d:17,unk:'d'})}</div>${solveC(8,15,'km','d')}</div><p>💡 Kunci: temukan <b>sudut siku-siku</b> dalam soal cerita, lalu tentukan sisi miringnya.</p>`}
];
let bookIdx=0;
function renderBook(){$('#bookBody').innerHTML=`<div class="book-tabs">${BOOK.map((b,i)=>`<button class="book-tab ${i===bookIdx?'active':''}" data-b="${i}">${b.t}</button>`).join('')}</div><div class="book-page">${BOOK[bookIdx].h()}</div><div class="level-nav"><button class="btn btn-sm" id="bkPrev" ${bookIdx===0?'disabled':''}>⬅ Sebelumnya</button><button class="btn btn-sm btn-green" id="bkNext" ${bookIdx===BOOK.length-1?'disabled':''}>Berikutnya ➜</button></div>`;
 $$('.book-tab').forEach(b=>b.onclick=()=>{bookIdx=+b.dataset.b;renderBook();});$('#bkPrev').onclick=()=>{bookIdx--;renderBook();};$('#bkNext').onclick=()=>{bookIdx++;renderBook();};const mc=$('#modal-book .modal-card');if(mc)mc.scrollTop=0;const at=$('.book-tab.active');if(at)at.scrollIntoView({block:'nearest',inline:'center'});}

/* ========== 10. HASIL AKHIR & PEMBAHASAN ========== */
function predicate(s){if(s>=90)return['Pythagoras Master','👑'];if(s>=80)return['Expert Explorer','🧭'];if(s>=70)return['Skilled Adventurer','⚔️'];if(s>=60)return['Beginner Explorer','🎒'];return['Keep Practicing','💪'];}
function renderResult(){
 const score=Math.round(S.xp/10),[pred,icon]=predicate(score),comp=S.completed.length*20,tot=S.stats.correct+S.stats.wrong;
 $('#resultBox').innerHTML=`<div class="panel result-hero"><svg class="avatar-big" viewBox="0 0 120 160"><use href="#alex"/></svg><h2>🏆 Hasil Akhir Petualangan</h2><p class="fred" style="font-size:1.35rem;margin:0">${esc(S.name)}</p><p class="small">Nilai Akhir</p><div class="score-big">${score}</div><p class="small">Nilai akhir = Total XP ÷ 10 (maksimal 1000 XP = 100)</p><div class="predicate">${icon} ${pred}</div>${comp<100?'<p class="warn">Belum semua level selesai. Selesaikan kelima level untuk hasil akhir yang lengkap.</p>':''}</div>
 <div class="panel" style="margin-top:16px"><div class="stat-grid"><div class="stat"><b>${S.xp}</b><span>Total XP / ${MAX_XP}</span></div><div class="stat"><b>${score}</b><span>Nilai akhir</span></div><div class="stat"><b>${S.stats.correct}</b><span>Jawaban benar</span></div><div class="stat"><b>${S.stats.wrong}</b><span>Jawaban salah</span></div><div class="stat"><b>${tot?Math.round(S.stats.correct/tot*100):0}%</b><span>Akurasi</span></div><div class="stat"><b style="font-size:1.05rem">${fmtTime(S.timeMs)}</b><span>Waktu pengerjaan</span></div><div class="stat"><b>${S.finalBest?S.finalBest.score:'-'}</b><span>Nilai Final Challenge</span></div><div class="stat"><b>${comp}%</b><span>Penyelesaian</span></div></div>
 <h3>💎 Kristal Pengetahuan (${S.crystals.length}/5)</h3><div class="crystal-row">${LEVELS.map(l=>`<div class="center" style="width:110px"><svg viewBox="0 0 40 50" style="width:44px;height:55px;color:${l.color}" class="${S.crystals.includes(l.id)?'sparkle':'off'}"><use href="#crystal"/></svg><div class="small">${l.crystal.replace(' (Kristal Terakhir)','')}</div></div>`).join('')}</div>
 <h3 style="margin-top:12px">🏅 Badge</h3><div class="badges">${LEVELS.map(l=>`<div class="badge ${S.badges.includes(l.id)?'':'off'}"><div class="badge-icon">${l.icon}</div><b>${l.badge}</b></div>`).join('')}</div>
 <h3 style="margin-top:12px">📊 XP per Level</h3>${LEVELS.map(l=>`<div class="fred">${l.id}. ${l.name}: ${levelXP(l.id)}/${l.maxXP} XP</div><div class="bar sm"><i style="width:${levelXP(l.id)/l.maxXP*100}%"></i></div>`).join('')}
 <h3 style="margin-top:12px">🎖️ Tabel Predikat</h3><p class="small">90–100: Pythagoras Master • 80–89: Expert Explorer • 70–79: Skilled Adventurer • 60–69: Beginner Explorer • &lt;60: Keep Practicing</p></div>
 <div class="modal-btns"><button class="btn btn-green" id="resPlay">🔄 MAIN LAGI</button><button class="btn btn-blue" data-nav="review">📋 LIHAT PEMBAHASAN</button><button class="btn btn-yellow" data-nav="map">🗺️ KEMBALI KE PETA</button></div>`;
 if(comp===100){confetti(60);Sound.fanfare();}
 $('#resPlay').onclick=async()=>{const ok=await confirmBox('Main lagi?','Seluruh progres (XP, kristal, badge, jawaban, nilai, dan waktu) akan dihapus dan petualangan dimulai dari Level 1. <b>Nama pemain tetap disimpan.</b>','Ya, main lagi','Batal',true);if(!ok)return;S=freshState({name:S.name,sound:S.sound,startedAt:Date.now()});save();updateHUD();toast('🔄 Petualangan baru dimulai!');navigate('map');};
}
function renderReview(){const run=S.finalLast;$('#reviewBox').innerHTML=`<div class="panel"><h2>📋 Pembahasan Final Challenge</h2>${run?`<p>Percobaan terakhir: <b>${run.score}</b> (${run.points}/300 poin, ${run.correct}/10 benar). Di bawah ini jawaban yang tersimpan beserta kunci dan pembahasannya.</p><p class="small">👩‍🏫 Catatan untuk guru: jawaban uraian siswa ditampilkan utuh agar dapat diperiksa ulang secara manual.</p>`:'<p>Belum ada pembahasan. Selesaikan <b>Final Challenge</b> di Dragon Castle terlebih dahulu.</p>'}</div><div style="margin-top:14px">${run?reviewHTML(run):''}</div><div class="modal-btns"><button class="btn btn-yellow" data-nav="result">🏆 Hasil Akhir</button><button class="btn" data-nav="map">🗺️ Peta</button><button class="btn btn-blue" data-open="book">📖 Buku Pengetahuan</button></div>`;}

/* ========== 11. PENGATURAN & INISIALISASI ========== */
const SET_MAP={setMusic:'music',setClick:'click',setCorrect:'correct',setWrong:'wrong'};
function syncSettings(){Object.entries(SET_MAP).forEach(([id,k])=>{$('#'+id).checked=!!S.sound[k];});}
function openPanel(name){if(name==='book'){renderBook();openModal('modal-book');}else if(name==='settings'){syncSettings();openModal('modal-settings');}else if(name==='guide')openModal('modal-guide');}
function init(){
 $('#homeArt').innerHTML=homeIslandSVG()+'<svg class="alex-home" viewBox="0 0 120 160" aria-label="Alex"><use href="#alex"/></svg>';
 renderHome();
 $('#btnStart').onclick=startStory;$('#btnContinue').onclick=continueGame;$('#btnStoryNext').onclick=storyNext;$('#btnSkipStory').onclick=endStory;
 document.addEventListener('click',e=>{const b=e.target.closest('button');if(b&&!b.disabled)Sound.click();const nav=e.target.closest('[data-nav]');if(nav){closeModal('modal-book');navigate(nav.dataset.nav);}const op=e.target.closest('[data-open]');if(op)openPanel(op.dataset.open);const cl=e.target.closest('[data-close]');if(cl)closeModal(cl.dataset.close);if(e.target.classList.contains('modal')&&['modal-guide','modal-settings','modal-book'].includes(e.target.id))closeModal(e.target.id);});
 document.addEventListener('keydown',e=>{if(e.key==='Escape')['modal-guide','modal-settings','modal-book'].forEach(closeModal);});
 Object.entries(SET_MAP).forEach(([id,k])=>{$('#'+id).addEventListener('change',ev=>{S.sound[k]=ev.target.checked;save();if(k==='music'){if(ev.target.checked)Sound.startMusic();else Sound.stopMusic();}toast((ev.target.checked?'🔊 ':'🔇 ')+ev.target.closest('.switch-row').firstElementChild.textContent+(ev.target.checked?' aktif':' nonaktif'),1500);});});
 $('#btnReset').onclick=async()=>{const ok=await confirmBox('Reset Game?','Semua data permainan (nama, XP, kristal, badge, jawaban, nilai, dan waktu) akan <b>dihapus permanen</b> dari perangkat ini. Lanjutkan?','Ya, hapus semua','Batal',true);if(!ok)return;S=freshState({sound:S.sound});save();LV=null;closeModal('modal-settings');renderHome();show('home');toast('🗑️ Data permainan telah direset.');};
 document.addEventListener('pointerdown',()=>{Sound.init();if(S.sound.music)Sound.startMusic();},{once:true});
 const hide=()=>{const l=$('#loading');l.style.opacity='0';setTimeout(()=>l.remove(),500);};
 Promise.race([document.fonts?document.fonts.ready:Promise.resolve(),sleep(1800)]).then(()=>setTimeout(hide,500));
}
init();
</script>
</body>
</html>
