<!DOCTYPE html><html lang="es"><head><meta charset="utf-8"><title>Counter Strike 3D · Táctico 5v5</title>
<meta name="claude:search" content="Shooter táctico 3D en primera persona para móvil con controles táctiles: joystick, apuntado por arrastre y botones. Equipos de 5 contra 5, bomba que plantar y desactivar, economía, tienda de armas y bots. Incluye una página con las normas.">
<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;700&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{color-scheme:dark;--bg:#0d1117;--p:#161d27;--l:#2a3647;--t:#e8eef5;--m:#8a9bb0;--ac:#f5a524;--ct:#4aa3ff;--tt:#ff6b4a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}
body{position:relative;height:100%;margin:0;background:var(--bg);color:var(--t);font:15px system-ui,sans-serif;overflow:hidden;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
.scr{position:absolute;inset:0;display:none}.scr.on{display:flex}
button{font:inherit;color:var(--t);background:var(--p);border:1px solid var(--l);border-radius:12px;padding:12px 18px}
button:disabled{opacity:.35}
.big{background:var(--ac);color:#111;font-weight:800;border:0;min-width:230px;padding:14px}

h1{margin:0;letter-spacing:.12em;font-size:clamp(26px,7vw,46px);color:var(--ac)}
.row{display:flex;gap:10px}.sd{min-width:120px;font-weight:700}.sd.sel{outline:3px solid var(--ac)}
#normas.on{display:block;overflow-y:auto;touch-action:pan-y;padding:16px;background:rgba(7,10,15,.93)}
.doc{max-width:720px;margin:0 auto;line-height:1.5}.doc h2{color:var(--ac);margin:22px 0 6px}
table{border-collapse:collapse;width:100%;font-size:13px;display:block;overflow-x:auto}td,th{border:1px solid var(--l);padding:5px 8px;text-align:left;white-space:nowrap}
#game.on{display:block;touch-action:none}#game{touch-action:none}
#c{width:100%;height:100%;display:block}#vg{inset:0;background:radial-gradient(ellipse at center,transparent 55%,rgba(0,0,0,.5) 100%)}#grn{inset:0;opacity:.09;mix-blend-mode:overlay;background-size:128px}
#lz,#rz{position:absolute;top:0;bottom:0;width:50%}#lz{left:0}#rz{right:0}
.hud{position:absolute;pointer-events:none}
#jb,#jk{position:fixed;border-radius:50%;display:none;pointer-events:none}
#jb{width:100px;height:100px;border:2px solid #fff6}#jk{width:44px;height:44px;background:#fff8}
#ch{left:50%;top:50%;width:80px;height:80px;margin:-40px}#ch svg,#xpv svg{display:block;width:100%;height:100%}
.dfs{flex-wrap:wrap}.seg.dfs .df{flex:1 1 30%}#p_set,#p_play{overflow-y:auto;touch-action:pan-y}#p_set>*{flex-shrink:0}
#xpv{width:80px;height:80px;margin:0 auto;border-radius:14px;background:linear-gradient(135deg,#8fb6d8 0 50%,#6b6358 50%)}.xc{width:34px;height:34px;border-radius:50%;border:2px solid #0006;padding:0}.xc.on{outline:3px solid #fff}#xcol{width:44px;height:34px;padding:0;border:0;background:none}
#dm{inset:0;background:radial-gradient(transparent 35%,#8b0008);opacity:0;transition:opacity .15s}
#rd{left:8px;top:8px;border:1px solid var(--l)}
#top{top:8px;left:50%;transform:translateX(-50%);display:flex;gap:12px;background:#000b;padding:6px 14px;border-radius:10px;font-weight:800}
#sl{color:var(--ct)}#sr{color:var(--tt)}
#bn{top:22%;width:100%;text-align:center;font-size:clamp(20px,5vw,32px);font-weight:800;text-shadow:0 2px 6px #000;opacity:0;transition:opacity .3s}
#hint{top:46px;width:100%;text-align:center;font-size:13px;color:var(--ac);text-shadow:0 1px 4px #000}
#pr{top:calc(50% + 30px);left:30%;height:6px;background:var(--ac);border-radius:3px}
#st{left:12px;bottom:12px;font-weight:800;font-size:17px;text-shadow:0 1px 4px #000;line-height:1.35}
#am{left:50%;transform:translateX(-50%);bottom:10px;font-weight:800;text-align:center;text-shadow:0 1px 4px #000;font-size:13px}
#feed{right:8px;top:8px;text-align:right;font-size:12px;text-shadow:0 1px 3px #000}
#btns{position:absolute;right:10px;top:70px;display:grid;grid-template-columns:50px 50px;gap:8px}
#game .rb{width:50px;height:50px;border-radius:50%;padding:0;background:#000a;font-size:20px;touch-action:none}
#bF,#bE{position:absolute;border-radius:50%;padding:0;font-weight:800;touch-action:none}
#bF{right:18px;bottom:22px;width:84px;height:84px;background:#d33;border:0;font-size:30px}
#bE{right:116px;bottom:34px;width:64px;height:64px;background:var(--ac);color:#111;font-size:11px;border:0}
#end,#pz{position:absolute;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;gap:10px;background:#000c;padding:12px;text-align:center;overflow-y:auto}
#buy{position:absolute;left:24%;right:24%;top:44px;max-height:calc(100% - 60px);display:none;flex-direction:column;align-items:center;gap:8px;background:#000d;padding:10px;border-radius:12px;text-align:center;overflow-y:auto;touch-action:pan-y}
#buy .big{min-width:0;width:100%;padding:10px}
.gr{display:grid;grid-template-columns:repeat(2,1fr);gap:6px;width:100%}.gr button{padding:8px 4px;font-size:12px}.gr button{display:flex;flex-direction:column;gap:2px}.gr small{color:var(--m)}
#fb{inset:0;background:#fff;opacity:0}#hm{left:50%;top:50%;width:18px;height:18px;margin:-9px;border:2px solid #fff;transform:rotate(45deg);opacity:0}
#gr{position:absolute;left:8px;top:116px;display:flex;flex-direction:column;gap:8px}#game .gb{width:46px;height:46px;border-radius:12px;padding:0;background:#000a;font-size:20px;position:relative;touch-action:none}.gb i{position:absolute;right:3px;bottom:0;font:700 12px system-ui;font-style:normal;color:var(--ac)}
#sb{inset:50px 10%;display:none;flex-direction:column;background:#000d;padding:10px 14px;border-radius:12px;font-size:13px;overflow:hidden}
.df{padding:8px 14px;font-weight:700}.df.sel{outline:3px solid var(--ac)}
#bC,#bA,#bJ{position:absolute;border-radius:50%;padding:0;width:54px;height:54px;background:#000a;font-size:20px;touch-action:none}#bC{right:96px;bottom:106px}#bJ{right:168px;bottom:112px;background:rgba(0,0,0,.65)}#bA{right:22px;bottom:118px}
#scp{inset:0;display:none;background:linear-gradient(#000,#000) 50% 50%/1px 60vmin no-repeat,linear-gradient(#000,#000) 50% 50%/60vmin 1px no-repeat,radial-gradient(circle at 50% 50%,transparent 0,transparent 30vmin,#000 30.4vmin)}
#ch.ad svg .l{display:none}#ch.ad svg .ads{display:block}svg .ads{display:none}
.dn{position:absolute;font-weight:800;font-family:system-ui;text-shadow:0 1px 3px #000;transform:translate(-50%,-50%);pointer-events:none;white-space:nowrap}

#menu{--sl:max(16px,env(safe-area-inset-left,0px));--sr:max(16px,env(safe-area-inset-right,0px));--f:'Rajdhani',Inter,system-ui,sans-serif;font-family:Inter,system-ui,sans-serif}
#menu.on{display:block;z-index:5;background:linear-gradient(90deg,rgba(5,8,13,.92) 0%,rgba(5,8,13,.6) 42%,rgba(5,8,13,.15) 100%),linear-gradient(0deg,rgba(5,8,13,.7),transparent 38%)}
#normas{z-index:5}#game{z-index:1}
body.m #c{filter:blur(2.5px) brightness(.72) saturate(1.2)}
body.m #game>*:not(#c){display:none!important}
.grow{flex:1}
#mtop{position:absolute;top:10px;left:var(--sl);right:var(--sr);display:flex;align-items:center;gap:10px;z-index:3}
.chip{display:flex;align-items:center;gap:8px;padding:8px 14px;border-radius:999px;background:rgba(12,16,24,.65);backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);border:1px solid rgba(255,255,255,.14);font:700 15px var(--f);letter-spacing:.04em;color:var(--t)}
#coins b{color:#ffcf5a;font-size:19px}.ic{width:22px;height:22px;flex:none}
#prof{display:flex;align-items:center;gap:10px}#av{width:42px;height:42px;border-radius:12px;background:linear-gradient(135deg,#4aa3ff,#1d3f7a);display:grid;place-items:center;font:700 17px var(--f);border:1px solid rgba(255,255,255,.25)}
#prof b{font:700 16px var(--f);letter-spacing:.08em}#prof small{color:var(--m);font-size:11px}.xpw{width:110px;height:5px;border-radius:3px;background:rgba(255,255,255,.15);margin:3px 0}.xpw i{display:block;height:100%;border-radius:3px;background:linear-gradient(90deg,#4aa3ff,#7cc4ff)}
.pane{position:absolute;inset:64px 0 0 0;display:none;padding:0 var(--sr) clamp(12px,4vh,26px) var(--sl)}.pane.on{display:flex}
#p_home{justify-content:space-between;align-items:flex-end}
#hero{max-width:46%}.kick{color:var(--ac);font:700 12px var(--f);letter-spacing:.3em}
#hero h1{margin:4px 0 8px;font:700 clamp(34px,13vh,72px)/.92 var(--f);letter-spacing:.06em;color:#fff;text-shadow:0 4px 30px rgba(0,0,0,.6)}
#hero p{margin:0 0 10px;color:#b7c4d4;font-size:clamp(12px,3.3vh,15px)}.tags{display:flex;gap:6px;flex-wrap:wrap}.tags span{padding:4px 10px;border-radius:6px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.12);font:600 12px var(--f);letter-spacing:.08em;text-transform:uppercase;color:#cfd8e3}
#nav{width:clamp(230px,36vw,350px);display:flex;flex-direction:column;gap:clamp(6px,1.8vh,10px)}
.nb{display:flex;align-items:center;gap:12px;width:100%;height:clamp(46px,12vh,62px);padding:0 18px;border-radius:14px;background:rgba(14,19,28,.72);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1px solid rgba(255,255,255,.12);font:700 clamp(15px,3.7vh,20px) var(--f);letter-spacing:.1em;text-transform:uppercase;text-align:left;color:var(--t);transition:transform .08s,background .15s}
.nb svg{width:26px;height:26px;flex:none}.nb:active{transform:scale(.97);background:rgba(30,40,58,.85)}
.nb small{display:block;font:500 11px Inter,system-ui;letter-spacing:0;text-transform:none;opacity:.75;margin-top:1px}
.nb.pri{height:clamp(62px,19vh,92px);background:linear-gradient(135deg,#ffb02e,#f5801f);color:#1a1205;font-size:clamp(20px,5.4vh,29px);border:0;box-shadow:0 8px 28px rgba(245,165,36,.35)}
.back{align-self:flex-start;padding:7px 14px;border-radius:10px;background:rgba(14,19,28,.75);font:700 14px var(--f);letter-spacing:.08em;border:1px solid rgba(255,255,255,.14)}
#menu h2{margin:0;font:700 clamp(20px,5vh,28px) var(--f);letter-spacing:.16em;color:#fff}
.pane.col{flex-direction:column;gap:clamp(6px,1.8vh,12px)}
.ph{display:flex;align-items:center;gap:14px}
.pcols{display:flex;gap:clamp(10px,2vw,22px);flex:1;min-height:0}.pcol{flex:1;display:flex;flex-direction:column;gap:8px}.pcol>small{font:700 12px var(--f);letter-spacing:.25em;color:var(--m)}
.sides{display:flex;flex-direction:column;gap:8px;flex:1}
.sides .sd{flex:1;display:flex;align-items:center;gap:12px;text-align:left;padding:0 16px;min-width:0;border-radius:14px;background:rgba(14,19,28,.75);font:700 clamp(14px,3.6vh,19px) var(--f);letter-spacing:.06em}
.sides .sd small{display:block;font:500 11px Inter,system-ui;letter-spacing:0;color:var(--m);margin-top:2px}.sides .sd svg{width:34px;height:34px;flex:none}
.sides .sd[data-s=CT]{border-left:4px solid var(--ct)}.sides .sd[data-s=T]{border-left:4px solid var(--tt)}
.sides .sd.sel{outline:2px solid var(--ac);background:rgba(245,165,36,.12)}
.seg{display:flex;gap:6px}.seg .df{flex:1;padding:10px 6px;border-radius:10px;font:700 15px var(--f);letter-spacing:.06em;background:rgba(14,19,28,.75)}
.mapc{flex:1;border-radius:14px;padding:14px;background:linear-gradient(135deg,rgba(74,163,255,.18),rgba(245,165,36,.16)),rgba(14,19,28,.75);border:1px solid rgba(255,255,255,.12)}
.mapc b{font:700 20px var(--f);letter-spacing:.1em}.mapc p{margin:6px 0 0;color:#b7c4d4;font-size:12px;line-height:1.4}
#play{align-self:flex-end;min-width:0;width:100%;padding:0;height:clamp(52px,14vh,66px);border-radius:14px;font:700 clamp(18px,4.6vh,24px) var(--f);letter-spacing:.14em;background:linear-gradient(135deg,#ffb02e,#f5801f);box-shadow:0 8px 28px rgba(245,165,36,.35)}
.ibody{display:flex;gap:12px;flex:1;min-height:0}
.wlist{display:flex;flex-direction:column;gap:6px;width:clamp(120px,19vw,160px);overflow-y:auto;touch-action:pan-y}.wt{padding:10px 8px;border-radius:10px;background:rgba(14,19,28,.75);font:700 14px var(--f);letter-spacing:.05em;text-align:left}.wt.on{outline:2px solid var(--ac);background:rgba(245,165,36,.12)}
.iprev{width:clamp(170px,26vw,250px);flex:none;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;border-radius:14px;background:radial-gradient(circle at 50% 40%,rgba(255,255,255,.12),rgba(14,19,28,.75) 70%);border:1px solid rgba(255,255,255,.12);padding:8px}
.iprev canvas{width:100%;height:auto}.iprev b{font:700 17px var(--f);letter-spacing:.05em;text-align:center}.iprev span{font:700 12px var(--f);letter-spacing:.2em;text-transform:uppercase}.stl{display:flex;flex-wrap:wrap;gap:4px;justify-content:center;margin-top:4px}.stl button{padding:5px 8px;border-radius:8px;background:rgba(14,19,28,.75);font:700 11px var(--f);letter-spacing:.04em;border:1px solid rgba(255,255,255,.12)}.stl button.on{outline:2px solid var(--ac);background:rgba(245,165,36,.14)}
.sgrid{flex:1;display:grid;grid-template-columns:repeat(auto-fill,minmax(106px,1fr));gap:8px;overflow-y:auto;align-content:start;touch-action:pan-y}
.sk{position:relative;display:flex;flex-direction:column;align-items:center;gap:2px;padding:8px 6px;border-radius:12px;background:rgba(14,19,28,.8);border:1px solid rgba(255,255,255,.1);border-bottom:3px solid var(--rc);box-shadow:inset 0 -26px 34px -28px var(--rc)}
.sk canvas{width:100%;height:auto}.sk b{font:700 13px var(--f);letter-spacing:.04em}.sk small{font-size:10px;color:var(--rc)}.sk em{position:absolute;top:4px;right:6px;font:700 9px var(--f);letter-spacing:.1em;font-style:normal;color:#7dffb0}
.sk.lk{opacity:.5}.sk.lk em{font-size:13px;color:#fff}.sk.eq{outline:2px solid #7dffb0}
#cases{display:flex;gap:clamp(10px,2vw,20px);flex:1;min-height:0}
.case{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;padding:12px;border-radius:16px;text-align:center;background:radial-gradient(circle at 50% 30%,rgba(255,255,255,.1),rgba(14,19,28,.8) 65%);border:1px solid rgba(255,255,255,.12);border-bottom:3px solid var(--cc)}
.case svg{width:clamp(50px,16vh,86px);height:auto;stroke:var(--cc);filter:drop-shadow(0 0 14px var(--cc))}.case b{font:700 clamp(17px,4.5vh,22px) var(--f);letter-spacing:.12em;text-transform:uppercase}.case small{color:var(--m);font-size:11px}
.odds{display:flex;flex-wrap:wrap;gap:3px 10px;justify-content:center;font:700 11px var(--f);letter-spacing:.04em}
.case .big{min-width:0;width:100%;padding:0;height:clamp(40px,10vh,50px);border-radius:12px;font:700 clamp(14px,3.5vh,17px) var(--f);letter-spacing:.1em}
#roll{position:absolute;inset:0;z-index:10;display:none;flex-direction:column;align-items:center;justify-content:center;background:rgba(5,8,13,.92)}#roll.on{display:flex}
.rwin{position:relative;overflow:hidden;width:min(760px,92%);height:150px;border-radius:14px;background:rgba(10,14,20,.85);border:1px solid rgba(255,255,255,.12)}
.rptr{position:absolute;left:50%;top:0;bottom:0;width:3px;margin-left:-1px;background:var(--ac);z-index:2;box-shadow:0 0 10px var(--ac)}
#rollst{display:flex;height:100%;will-change:transform}.rc{flex:none;width:130px;display:flex;flex-direction:column;align-items:center;justify-content:center;border-bottom:4px solid var(--rc);box-shadow:inset 0 -30px 40px -30px var(--rc)}.rc canvas{width:110px;height:auto}.rc small{font-size:10px;color:var(--m)}.rc b{font:700 12px var(--f);letter-spacing:.05em}
#rollres{position:absolute;inset:0;display:none;align-items:center;justify-content:center;background:rgba(5,8,13,.94)}#rollres:not(:empty){display:flex}
.rr{display:flex;flex-direction:column;align-items:center;gap:6px;padding:16px 22px;border-radius:18px;background:radial-gradient(circle at 50% 30%,rgba(255,255,255,.12),rgba(14,19,28,.9) 70%);border:1px solid var(--rc);box-shadow:0 0 50px -8px var(--rc)}.rr canvas{width:min(260px,60vw);height:auto}.rr b{font:700 22px var(--f);letter-spacing:.08em}.rr span{font:700 14px var(--f);letter-spacing:.25em;text-transform:uppercase}.rr small{color:#b7c4d4}.rr .big{min-width:200px;border-radius:12px}
.srow{display:flex;align-items:center;gap:14px;padding:12px 16px;border-radius:14px;background:rgba(14,19,28,.75);border:1px solid rgba(255,255,255,.1)}.srow label{flex:1;font:700 16px var(--f);letter-spacing:.08em;text-transform:uppercase}.srow input[type=range]{flex:2;accent-color:var(--ac);height:30px}.srow output{width:52px;text-align:right;font:700 14px var(--f);color:var(--ac)}
.qseg{display:flex;gap:6px;flex:2}.qb{flex:1;padding:9px 4px;border-radius:10px;font:700 14px var(--f)}.qb.on{outline:2px solid var(--ac);background:rgba(245,165,36,.14)}
#sreset{align-self:flex-start;border-color:#7a2d2d;color:#ff9b9b}
#toast{position:absolute;left:50%;bottom:16px;transform:translateX(-50%);padding:10px 18px;border-radius:12px;background:rgba(10,14,20,.92);border:1px solid rgba(255,255,255,.2);font:700 14px var(--f);letter-spacing:.05em;opacity:0;pointer-events:none;transition:opacity .2s;z-index:12}
#rot{display:none;position:absolute;inset:0;z-index:20;background:rgba(7,10,15,.97);align-items:center;justify-content:center;flex-direction:column;gap:12px;text-align:center;font:700 22px Rajdhani,system-ui;letter-spacing:.1em}
@media (orientation:portrait){#menu #rot{display:flex}}
#bM{position:absolute;left:156px;top:8px;width:40px;height:40px;border-radius:10px;padding:0;background:#000a;font-size:18px;touch-action:none}
#cg{left:50%;top:60%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:4px}
.cg{font:800 19px Rajdhani,system-ui;color:#ffd35c;text-shadow:0 2px 6px #000;animation:cup 1.8s forwards;white-space:nowrap}.cg small{font:600 12px Inter,system-ui;color:#fff;margin-left:6px}
@keyframes cup{0%{opacity:0;transform:translateY(10px)}12%{opacity:1;transform:none}80%{opacity:1}100%{opacity:0;transform:translateY(-16px)}}
.eb{display:flex;flex-direction:column;gap:3px;min-width:240px;font:600 14px Inter,system-ui}.eb div{display:flex;justify-content:space-between;gap:16px}.eb b{color:#ffd35c}.et{border-top:1px solid #fff3;margin-top:4px;padding-top:4px;font-weight:800}
.lnk{padding:10px;border-radius:10px;font:700 14px var(--f);letter-spacing:.06em;background:rgba(14,19,28,.75);border:1px solid rgba(255,255,255,.14)}

/* ===== controles táctiles: estética y ergonomía (pulgar derecho en arco alrededor del disparo) ===== */
#game{--sr:max(14px,env(safe-area-inset-right,0px));--sl:max(14px,env(safe-area-inset-left,0px));--b:clamp(46px,14vmin,62px);--b2:clamp(40px,12.5vmin,54px);--fb:clamp(70px,23vmin,100px)}
#game button.tb,#game .gb{display:grid;place-items:center;padding:0;color:#fff;background:radial-gradient(circle at 35% 26%,rgba(255,255,255,.22),rgba(255,255,255,.03) 48%),rgba(12,17,26,.58);border:2px solid rgba(255,255,255,.3);box-shadow:0 4px 14px rgba(0,0,0,.42),inset 0 0 0 1px rgba(255,255,255,.06);touch-action:none;-webkit-tap-highlight-color:transparent;transition:transform .06s,background .12s,border-color .12s,box-shadow .12s;font-family:Inter,system-ui,sans-serif}
#game button.tb{position:absolute;border-radius:50%}
#game button.tb svg,#game .gb svg{width:52%;height:52%;fill:none;stroke:currentColor;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round;pointer-events:none}
#game button.tb:active,#game .gb:active{transform:scale(.9);background:rgba(60,78,108,.82)}
#game button.tb.on{border-color:#f5a524;color:#ffd27a;box-shadow:0 0 0 2px rgba(245,165,36,.25),0 0 16px rgba(245,165,36,.55)}
#game #bF{width:var(--fb);height:var(--fb);right:calc(var(--sr) + 1vmin);bottom:5vmin;background:radial-gradient(circle at 35% 26%,#ff9b84,#d63a2c 55%,#9c1f18);border-color:rgba(255,205,195,.75);box-shadow:0 6px 22px rgba(214,58,44,.5),inset 0 0 0 1px rgba(255,255,255,.12)}
#game #bF svg{width:44%;height:44%;stroke-width:2.1}#game #bF:active{background:radial-gradient(circle at 35% 26%,#ff8a70,#b82c20 60%,#7c1710)}
#game #bJ{width:clamp(42px,13.5vmin,60px);height:clamp(42px,13.5vmin,60px);right:calc(var(--sr) + 2.1vmin);bottom:30.4vmin}
#game #bA{width:clamp(40px,12.5vmin,56px);height:clamp(40px,12.5vmin,56px);right:calc(var(--sr) + 16.7vmin);bottom:28.4vmin}
#game #bC{width:clamp(40px,12.5vmin,56px);height:clamp(40px,12.5vmin,56px);right:calc(var(--sr) + 27.1vmin);bottom:20vmin}
#game #bE{width:clamp(50px,16vmin,72px);height:clamp(50px,16vmin,72px);right:calc(var(--sr) + 24.8vmin);bottom:3.1vmin;display:none;flex-direction:column;align-items:center;justify-content:center;gap:2px;background:linear-gradient(135deg,#ffb02e,#f5801f);color:#1a1205;border-color:#ffe0ac;box-shadow:0 6px 20px rgba(245,165,36,.45)}
#game #bE svg{width:36%;height:36%}#game #bE span{font:800 9px Inter,system-ui,sans-serif;letter-spacing:.04em}#game #bE.dim{opacity:.5;filter:saturate(.35)}
#game #bR,#game #bQ{width:var(--b2);height:var(--b2);right:calc(var(--sr) + 1vmin)}#game #bR{bottom:50vmin}#game #bQ{bottom:64vmin}
#game #bQ .ik,#game #bF .ik{display:none}#game #bQ[data-k=knife] .ik,#game #bF[data-k=knife] .ik{display:block}#game #bQ[data-k=knife] .ig,#game #bF[data-k=knife] .ig{display:none}
#game #bM{left:calc(var(--sl) + 148px);top:8px;width:34px;height:34px;border-radius:10px}
#trc{position:absolute;top:8px;right:var(--sr);display:flex;gap:6px;align-items:center}
#game #trc button.tb{position:relative;width:34px;height:34px;border-radius:10px}#game #trc #fsg{width:28px;height:28px;opacity:.72}
#game #gr{left:var(--sl);top:116px;display:flex;flex-direction:column;gap:8px}
#game .gb{position:relative;width:var(--b);height:calc(var(--b) * .8);border-radius:14px}
#game .gb i{position:absolute;top:-6px;right:-6px;min-width:19px;height:19px;border-radius:10px;background:#f5a524;color:#1a1205;font:800 11px/19px Inter,system-ui,sans-serif;text-align:center;font-style:normal;box-shadow:0 2px 6px rgba(0,0,0,.4)}
#game #feed{right:calc(var(--sr) + 14.5vmin);top:48px}
.fs{display:grid;place-items:center;width:34px;height:34px;padding:0;flex:none;border-radius:10px;color:#cfd8e3;background:rgba(12,16,24,.55);border:1px solid rgba(255,255,255,.18);-webkit-tap-highlight-color:transparent}
.fs svg{width:17px;height:17px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}.fs .exit{display:none}.fs.in .enter{display:none}.fs.in .exit{display:block}
#game .fs{width:28px;height:28px}
/* HUD táctico */
#game{--hf:"Barlow Condensed","Roboto Condensed","Arial Narrow",system-ui,sans-serif;--hb:rgba(24,30,28,.78);--hi:#eef2e6;--hk:#5fd6c4}
#game #st,#game #am,#game #top,#game #feed,#game #sb,#game #buy,#game #bn,#game #hint{font-family:var(--hf);color:var(--hi);text-shadow:none}
#game #st{width:clamp(150px,24vw,230px);font-size:13px;line-height:1.1}
#st .cash{font-size:22px;font-weight:700;color:var(--hk);margin-bottom:4px;text-shadow:0 1px 3px #000}#st .cash small{font-size:12px;color:#ffcf5a;margin-left:8px}
#st .vr{display:grid;grid-template-columns:1fr auto;align-items:end;background:var(--hb);padding:3px 10px 6px;margin-top:3px;clip-path:polygon(0 0,calc(100% - 10px) 0,100% 10px,100% 100%,0 100%)}
#st .vr b{font-size:26px;line-height:1}#st u,#am u{grid-column:1/-1;display:block;height:4px;background:#ffffff26;text-decoration:none}
#st u i,#am u i{display:block;height:100%;background:var(--hi)}#st .arm i{background:var(--hk)}#st .low b{color:#ff6257}#st .low i{background:#ff6257}
#game #am{min-width:120px;background:var(--hb);padding:4px 16px 7px;border-bottom:2px solid var(--hk)}
#am span{display:block;font-size:13px}#am b{display:block;font-size:32px;line-height:1.05}#am em{font-style:normal;font-size:17px;opacity:.6;margin-left:8px}
#game #top{background:var(--hb);border-radius:0;gap:0;padding:0;align-items:stretch;font-size:22px;font-weight:700;clip-path:polygon(0 0,100% 0,calc(100% - 10px) 100%,10px 100%)}
#top span{padding:3px 16px;min-width:30px;text-align:center}#top #tm{background:#0007;min-width:58px}
#top #sl,#top #sr{color:var(--hi);border-bottom:3px solid var(--ct)}#top #sr{border-color:var(--tt)}
#top #sl::before{content:"CT ";font-size:12px}#top #sr::after{content:" T";font-size:12px}
#game #rd{border:2px solid var(--hk);border-radius:2px;background:var(--hb)}
#game #feed{font-size:14px}#feed div{background:var(--hb);padding:2px 8px;margin-bottom:2px;width:fit-content;margin-left:auto}
#game #sb,#game #buy{background:rgba(24,30,28,.94);border-radius:0;border-top:3px solid var(--hk)}
#game #buy button{border-radius:2px;font-family:var(--hf);font-size:15px}
#game #bn{transform:translateY(-14px) scale(1.15);transition:opacity .3s,transform .3s}#game #bn[style*="opacity: 1"]{transform:none}
@media (prefers-reduced-motion:reduce){#game #bn{transform:none;transition:opacity .3s}}
#st .cash{white-space:nowrap}
@media (max-height:500px){#game #st{left:calc(var(--sl) + var(--b) + 14px);width:120px;bottom:8px}#st .cash{font-size:17px}#st .vr{padding:1px 8px 4px}#st .vr b{font-size:19px}}

/* ===== botones ===== */
button{cursor:pointer;-webkit-tap-highlight-color:transparent;background:linear-gradient(180deg,#2b374b,#161e2c);border:1px solid rgba(255,255,255,.16);box-shadow:inset 0 1px 0 rgba(255,255,255,.14),0 3px 0 #070a10,0 6px 14px rgba(0,0,0,.35);transition:transform .08s,filter .15s,box-shadow .15s,border-color .15s}
button:disabled{cursor:default}
button:focus-visible{outline:2px solid #ffd27a;outline-offset:2px}
@media (hover:hover){button:not(:disabled):hover{filter:brightness(1.18);border-color:rgba(255,200,110,.6)}}
button:not(:disabled):active{transform:translateY(3px);box-shadow:inset 0 2px 6px rgba(0,0,0,.45),0 0 0 #070a10}
#menu .nb:not(.pri),#menu .back,#menu .lnk,#menu .chip,#menu .fs,#menu .seg .df,#menu .qb,#menu .wt,#menu .stl button,#menu .sides .sd{background:linear-gradient(180deg,rgba(52,66,90,.94),rgba(17,23,35,.94))}
#menu .sides .sd[data-s=CT]{border-left:5px solid var(--ct)}#menu .sides .sd[data-s=T]{border-left:5px solid var(--tt)}
#menu .nb:not(.pri){border-left:4px solid rgba(245,165,36,.75)}
#menu .seg .df.sel,#menu .qb.on,#menu .wt.on,#menu .stl button.on,#menu .sides .sd.sel{outline:0;color:#ffe2ad;border-color:#f5a524;background:linear-gradient(180deg,rgba(120,83,24,.96),rgba(62,42,14,.96));box-shadow:inset 0 1px 0 rgba(255,220,160,.3),0 0 0 1px #f5a524,0 0 16px rgba(245,165,36,.45)}
button.big,#menu .nb.pri,#menu #play,#buy button.big,#game #buy button.big{position:relative;overflow:hidden;color:#1d1203;border:1px solid #ffd48a;background:linear-gradient(180deg,#ffc552,#f7931e 60%,#e5750f);box-shadow:inset 0 1px 0 rgba(255,255,255,.55),0 4px 0 #8a4706,0 9px 24px rgba(245,150,30,.4)}
button.big:disabled{filter:grayscale(.7)}
button.big::after,#menu .nb.pri::after{content:"";position:absolute;top:0;bottom:0;width:30%;left:-45%;transform:skewX(-20deg);background:linear-gradient(90deg,transparent,rgba(255,255,255,.45),transparent);animation:shine 3.6s infinite}
@keyframes shine{0%,65%{left:-45%}100%{left:130%}}
@media (prefers-reduced-motion:reduce){button.big::after,#menu .nb.pri::after{display:none}}
#menu #sreset{background:linear-gradient(180deg,#5a2430,#2c1016);border-color:#a0414f;color:#ffc2c2}
#menu #xreset{align-self:flex-start}
#menu .sk{box-shadow:inset 0 -26px 34px -28px var(--rc),0 3px 0 #070a10}
#game #buy button:not(.big),#end button:not(.big),#pz button:not(.big){border-radius:8px;background:linear-gradient(180deg,#354440,#1b2422);border-color:rgba(95,214,196,.4)}
#game button.tb,#game .gb{box-shadow:0 0 0 3px rgba(0,0,0,.28),0 6px 16px rgba(0,0,0,.45),inset 0 2px 1px rgba(255,255,255,.3),inset 0 -6px 12px rgba(0,0,0,.35)}
#game #bF{box-shadow:0 0 0 4px rgba(120,20,12,.45),0 8px 24px rgba(214,58,44,.55),inset 0 3px 2px rgba(255,255,255,.35),inset 0 -10px 18px rgba(0,0,0,.3)}
#game button.tb.on{box-shadow:0 0 0 3px rgba(245,165,36,.4),0 0 18px rgba(245,165,36,.65),inset 0 -6px 12px rgba(0,0,0,.35)}
.xc{box-shadow:0 3px 0 #070a10}
/* ===== marcador ===== */
#game #sb{inset:46px 6% 8px;padding:0;overflow:auto;border-radius:14px;border:1px solid rgba(255,255,255,.14);border-top:3px solid var(--hk);background:rgba(10,15,22,.95);box-shadow:0 18px 50px rgba(0,0,0,.6)}
.sbh{display:flex;align-items:center;justify-content:center;gap:22px;padding:5px 10px;text-align:center;background:linear-gradient(90deg,rgba(74,163,255,.16),transparent,rgba(255,107,74,.16))}
.sbh>span{font-size:34px;font-weight:800;min-width:42px}.sbh>span.ct{color:var(--ct)}.sbh>span.t{color:var(--tt)}
.sbh b{display:block;letter-spacing:.24em;font-size:15px}.sbh small{display:block;font-size:11px;opacity:.7}.sbh p{margin:2px 0 0;display:flex;gap:3px;justify-content:center;min-height:13px}
.sbh p i{width:13px;height:13px;border-radius:3px;font:800 9px/13px system-ui;font-style:normal}.sbh p i.w{background:#2f9e6b}.sbh p i.l{background:#a63d3d}
#sb table,.endsb table{display:table;width:100%;border-collapse:collapse;font-size:13px;line-height:1.25}
#sb td,#sb th,.endsb td,.endsb th{border:0;padding:1px 7px;text-align:center;white-space:nowrap}
#sb td:first-child,#sb th:first-child,.endsb td:first-child,.endsb th:first-child{text-align:left;width:34%}
tr.th th{font-size:11px;letter-spacing:.08em;padding-top:3px;padding-bottom:3px}tr.th em{font-style:normal;opacity:.6;font-weight:400}
tbody.ct tr.th{background:rgba(74,163,255,.24);color:#bfe0ff}tbody.t tr.th{background:rgba(255,107,74,.24);color:#ffd0c4}
tbody tr:not(.th):nth-child(odd){background:rgba(255,255,255,.045)}
tbody tr.me{background:rgba(245,165,36,.2)!important;box-shadow:inset 3px 0 0 #f5a524}
tr.dead td{opacity:.45}td i{display:inline-block;width:15px;font-style:normal;font-size:10px;color:#6fe0a8}tr.dead td i{color:#ff7a6e}
td.k{font-weight:800;font-size:15px}td.mn{color:#7fe3a1}.mvp{font-size:10px;color:#ffd35c}
.endsb{width:min(720px,100%);flex-shrink:0;overflow-x:auto;border-radius:12px;background:rgba(10,15,22,.92);border:1px solid rgba(255,255,255,.14)}
#end{justify-content:safe center;touch-action:pan-y}
</style><style>
:is(#menu,#buy,#end,#pz,#normas,#roll) button:not(.big):not(.pri):not(.xc):not(.sk){border-radius:10px;border:1px solid #ffffff24;border-bottom:3px solid #05080d;background:linear-gradient(180deg,#34435c,#182133);color:#eef3fb;font-weight:700;box-shadow:inset 0 1px 0 #ffffff2e,0 4px 10px #0006;text-shadow:0 1px 2px #0008;transition:transform .08s,filter .12s}
:is(#menu,#buy,#end,#pz) button:is(.on,.sel):not(.xc):not(.sk):not(.big):not(.pri){background:linear-gradient(180deg,#ffd978,#f09a14);color:#1d1203;border-color:#ffe3a3;border-bottom-color:#8a4f00;text-shadow:none;box-shadow:inset 0 1px 0 #fff8,0 0 16px #f5a52466;outline:0}
:is(#menu,#buy,#end,#pz) button.sd.sel svg{stroke:#1d1203}
:is(#menu,#buy,#end,#pz) button:is(.big,.pri){border-radius:12px;border-bottom:4px solid #8a4f00;text-transform:uppercase;letter-spacing:.08em;box-shadow:inset 0 2px 0 #fff7,0 6px 20px #f5a52455}
button:not(:disabled):active{transform:translateY(2px) scale(.98)}
#game button:is(.tb,.gb){border:2px solid #ffffff55}#game button:is(.tb,.gb):active{border-color:#ffc14d}
.xi{width:22px;height:22px;display:block;margin:0 auto 4px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round}
#p_set #xpv{position:sticky;top:0;z-index:5;width:104px;height:104px;border:2px solid #f5a524;box-shadow:0 8px 20px #000a}
#sb table,.endsb table{border-collapse:separate;border-spacing:0 3px;padding:2px 8px;font-variant-numeric:tabular-nums}
#sb tbody,.endsb tbody{--tc:#4aa3ff}#sb tbody.t,.endsb tbody.t{--tc:#ff6b4a}
#sb tr.th th,.endsb tr.th th{padding:7px;font-size:11px;color:var(--tc);border-bottom:2px solid var(--tc);background:linear-gradient(180deg,transparent,color-mix(in srgb,var(--tc) 18%,transparent))}
#sb td,.endsb td{padding:4px 7px;background:#ffffff0b}#sb tbody tr:nth-child(odd) td,.endsb tbody tr:nth-child(odd) td{background:#ffffff13}
#sb td:first-child,.endsb td:first-child{border-left:3px solid var(--tc);border-radius:6px 0 0 6px}#sb td:last-child,.endsb td:last-child{border-radius:0 6px 6px 0}
#sb td:first-child i,.endsb td:first-child i{display:inline-block;width:20px;height:20px;margin-right:7px;border-radius:5px;background:var(--tc);color:#08101c;font:800 11px/20px system-ui;text-align:center;font-style:normal}
#sb tr.me td,.endsb tr.me td{background:#f5a52440;color:#ffe9bd;font-weight:700}
#sb tr.dead td,.endsb tr.dead td{opacity:.45}
#sb td.k,.endsb td.k{font-size:17px;font-weight:800;color:#fff}
#sb td.dm,.endsb td.dm{background-image:linear-gradient(var(--tc),var(--tc));background-size:var(--p) 3px;background-position:left bottom;background-repeat:no-repeat}
#sb td.mn,.endsb td.mn{color:#7ee2a0;font-weight:700}
.mvp{background:#ffcf5a;color:#1d1203;border-radius:4px;padding:1px 5px;font-size:10px}
#game button{transition:none}
#menu button.sd.sel *{color:#1d1203;opacity:1}
#prof{cursor:pointer}#nav{overflow-y:auto}.pane.xp{overflow-y:auto;touch-action:pan-y}.pane.xp>*{flex-shrink:0}#accw{display:flex;flex-direction:column;gap:10px;max-width:520px;width:100%;margin:0 auto}
.card{display:flex;gap:14px;align-items:center;padding:14px;border-radius:14px;background:#0e131cdd;border:1px solid #ffffff22}.card b{display:block;font-size:22px}.bigav{width:64px;height:64px;border-radius:16px;display:grid;place-items:center;font-size:34px}
#aname,#acode{font:inherit;color:#fff;background:#0b1018;border:1px solid #ffffff33;border-radius:10px;padding:10px;user-select:text;-webkit-user-select:text}
.pick{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}.pa{font-size:22px;width:44px;height:44px;padding:0!important}#menu button.pk{width:36px;height:36px;border-radius:50%}#menu button.pk.on{outline:3px solid #fff!important}
#passw{text-align:center;display:flex;flex-direction:column;align-items:center}#passw .tier{flex:none;width:min(280px,90%)}.track{display:flex;gap:10px;overflow-x:auto;padding:6px 2px 14px;touch-action:pan-x pan-y}.tier{flex:0 0 130px;display:flex;flex-direction:column;align-items:center;gap:6px;padding:12px 8px;border-radius:14px;background:#0e131cdd;border:2px solid #ffffff1a;opacity:.6}.tier.un{opacity:1;border-color:var(--cc);box-shadow:inset 0 -30px 40px -30px var(--cc)}.tier i{font-size:38px;font-style:normal;filter:drop-shadow(0 0 10px var(--cc))}.tier b{color:var(--cc);font-size:13px}.tier button{width:100%;padding:8px 2px!important;font-size:12px}
.duo{display:flex;gap:8px}#menu .duo button.nb{flex:1;justify-content:center;font-size:12px;padding:8px 4px}@media (max-height:500px){#nav{gap:6px!important}#menu #nav>button.nb{min-height:0;padding-top:7px;padding-bottom:7px}}
#p_mp small.mpl{display:block;margin:8px 0 3px;letter-spacing:.12em;opacity:.7;font-weight:700}
#mpcode{flex:1;min-width:0;font:800 22px var(--f);letter-spacing:.3em;text-transform:uppercase;text-align:center;color:#fff;background:#0b1018;border:1px solid #ffffff33;border-radius:10px;padding:10px;user-select:text;-webkit-user-select:text}
.mpbig{font:800 46px var(--f);letter-spacing:.35em;text-align:center;padding:10px;border-radius:12px;background:#0b1018;border:1px dashed #ffffff44;user-select:text;-webkit-user-select:text}
#mpstat{min-height:1.4em;font-size:14px;opacity:.95;padding:6px 0}
/* botón de disparo más grande (y con zona táctil extra) */
#game{--fb:clamp(80px,28vmin,122px)}
#game #bF::after{content:"";position:absolute;inset:-14px;border-radius:50%}
#game #bJ{bottom:33.5vmin}
#game #bA{right:calc(var(--sr) + 19vmin);bottom:31.5vmin}
#game #bC{right:calc(var(--sr) + 29.5vmin)}
#game #bE{right:calc(var(--sr) + 30vmin)}
/* disparo grande y botones en dos arcos alrededor del pulgar derecho */
#game{--fb:clamp(96px,31vmin,136px);--k:clamp(44px,13vmin,58px);--cx:calc(var(--sr) + 6px + var(--fb) / 2);--cy:calc(4vmin + var(--fb) / 2);--r1:calc(var(--fb) / 2 + var(--k) / 2 + 11px);--r2:calc(var(--r1) + var(--k) + 10px)}
#game #bF{right:calc(var(--sr) + 6px);bottom:4vmin}
#game :is(#bC,#bA,#bJ,#bE,#bR,#bV,#bQ){width:var(--d);height:var(--d);--d:var(--k);right:calc(var(--cx) + var(--r) * var(--c) - var(--d) / 2);bottom:calc(var(--cy) + var(--r) * var(--n) - var(--d) / 2)}
#game #bC{--r:var(--r1);--c:.999;--n:.035}
#game #bA{--r:var(--r1);--c:.707;--n:.707}
#game #bJ{--r:var(--r1);--c:.035;--n:.999}
#game #bE{--r:var(--r2);--c:.999;--n:.035;--d:calc(var(--k) * 1.18)}
#game #bR{--r:var(--r2);--c:.906;--n:.423}
#game #bV{--r:var(--r2);--c:.669;--n:.743}
#game #bQ{--r:var(--r2);--c:.326;--n:.946}
#game #bR.dim{opacity:.35}
#skn{position:absolute;left:50%;top:17%;transform:translateX(-50%);display:none;text-align:center;pointer-events:none;white-space:nowrap;text-shadow:0 2px 6px #000;padding:4px 18px;border-bottom:3px solid var(--rc)}
#skn b{display:block;font-size:18px;color:#fff}#skn span{font-size:13px;color:var(--rc)}
</style></head><body>
<div id="menu" class="scr on">
<div id="mtop"><div id="prof"><div id="av">OP</div><div><b>OPERADOR</b><div class="xpw"><i id="xpb"></i></div><small id="plvl">Nivel 1</small></div></div><div class="grow"></div><button id="rules" class="chip">📖 Normas</button><button id="fsm" class="fs" aria-label="Pantalla completa"><svg class="enter" viewBox="0 0 24 24"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></svg><svg class="exit" viewBox="0 0 24 24"><path d="M9 4v5H4M15 4v5h5M9 20v-5H4M15 20v-5h5"/></svg></button><div id="coins" class="chip"><svg class="ic" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9" fill="#f5a524" stroke="#b8791a" stroke-width="2"/><circle cx="12" cy="12" r="5.5" fill="none" stroke="#b8791a" stroke-width="1.6"/></svg><b id="cn">0</b></div></div>
<div id="p_home" class="pane on"><div id="hero"><small class="kick">TÁCTICO 5V5 · PRIMERA PERSONA</small><h1>COUNTER<br>STRIKE</h1><p>Planta o desactiva la bomba en las calles de Plaza Vieja.</p><div class="tags"><span>Plaza Vieja</span><span>8 rondas</span><span>Economía y compras</span></div></div>
<nav id="nav"><button class="nb pri" data-go="play"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><circle cx="12" cy="12" r="8"/><path d="M12 1v5M12 18v5M1 12h5M18 12h5"/></svg><span>Jugar<small>Partida 5v5 · Plantar y desactivar</small></span></button><button class="nb" data-go="mp"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c3 3 3 15 0 18M12 3c-3 3-3 15 0 18"/></svg><span>Multijugador<small>Online · sala con código · 1v1 o 5v5</small></span></button>
<button class="nb" data-go="inv"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9a6 6 0 0 1 12 0v11H6z"/><path d="M9 13h6M9 17h6"/></svg>Inventario / Skins</button>
<button class="nb" data-go="cases"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7l9-4 9 4v10l-9 4-9-4z"/><path d="M3 7l9 4 9-4M12 11v10"/></svg>Tienda / Cajas</button>
<button class="nb" data-go="set"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9l2.1 2.1M17 17l2.1 2.1M19.1 4.9L17 7M7 17l-2.1 2.1"/></svg>Ajustes</button></nav></div>
<div id="p_play" class="pane col"><div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>PREPARAR PARTIDA</h2></div>
<div class="pcols"><div class="pcol"><small>ELIGE TU BANDO</small><div class="sides"><button class="sd sel" data-s="CT"><svg viewBox="0 0 24 24" fill="none" stroke="#4aa3ff" stroke-width="2" stroke-linejoin="round"><path d="M12 2l8 3v6c0 5-3.5 9-8 11-4.5-2-8-6-8-11V5z"/></svg><span>ANTITERRORISTAS<small>Defiende los sitios y desactiva la bomba</small></span></button><button class="sd" data-s="T"><svg viewBox="0 0 24 24" fill="none" stroke="#ff6b4a" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="14" r="7"/><path d="M12 7V3M9 3h6"/></svg><span>TERRORISTAS<small>Planta la bomba y defiéndela</small></span></button></div></div>
<div class="pcol"><small>DIFICULTAD DE LOS BOTS</small><div class="seg dfs"><button class="df" data-d="0">Recluta</button><button class="df" data-d="1">Fácil</button><button class="df sel" data-d="2">Normal</button><button class="df" data-d="3">Difícil</button><button class="df" data-d="4">Experto</button><button class="df" data-d="5">Leyenda</button></div><div class="mapc"><b id="mapn"></b><div id="maps" class="seg" style="flex-wrap:wrap;margin:8px 0"></div><p id="mapd" style="margin:0"></p></div><button class="lnk" data-go="inv">🎨 EQUIPAR SKINS</button><button class="big" id="play">COMENZAR PARTIDA</button></div></div></div>
<div id="p_mp" class="pane col xp"><div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>MULTIJUGADOR ONLINE</h2></div>
<div class="card"><div><b id="mpnick">Jugador</b><small>Tu nombre en la partida (cámbialo en Mi cuenta)</small></div></div>
<div id="mpidle"><small class="mpl">MODO</small><div class="seg" id="mpmode"><button class="df sel" data-n="5">5v5 · tú + 4 bots contra tu rival + 4 bots</button><button class="df" data-n="1">1v1</button></div>
<small class="mpl">TU BANDO (tu rival juega el contrario)</small><div class="seg" id="mpside"><button class="df sel" data-s="CT">Antiterroristas</button><button class="df" data-s="T">Terroristas</button></div>
<div id="mpdifw"><small class="mpl">DIFICULTAD DE LOS BOTS</small><div class="seg" id="mpdif" style="flex-wrap:wrap"><button class="df" data-md="0">Recluta</button><button class="df" data-md="1">Fácil</button><button class="df sel" data-md="2">Normal</button><button class="df" data-md="3">Difícil</button><button class="df" data-md="4">Experto</button><button class="df" data-md="5">Leyenda</button></div></div>
<small class="mpl">MAPA (al cambiarlo se recarga la página)</small><div class="seg" id="mpmaps" style="flex-wrap:wrap"></div>
<button class="big" id="mpcreate" style="margin-top:8px">CREAR SALA</button>
<small class="mpl">¿TU AMIGO YA CREÓ UNA SALA?</small><div style="display:flex;gap:8px"><input id="mpcode" maxlength="5" placeholder="CÓDIGO" autocomplete="off" autocapitalize="characters"><button class="big" id="mpjoin" style="width:42%">UNIRSE</button></div></div>
<div id="mphost" style="display:none"><small class="mpl">CÓDIGO DE LA SALA</small><div class="mpbig" id="mpbig">-----</div><button class="big" id="mpstart" disabled style="margin-top:8px">COMENZAR PARTIDA</button></div>
<div id="mpstat"></div><button class="lnk" id="mpleave" style="display:none">SALIR DE LA SALA</button></div>
<div id="p_inv" class="pane col"><div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>INVENTARIO · SKINS</h2></div><div class="ibody"><div id="invw" class="wlist"></div><div class="iprev"><canvas id="invc" width="300" height="130"></canvas><b id="invn"></b><span id="invr"></span><div id="invs" class="stl"></div></div><div id="invg" class="sgrid"></div></div></div>
<div id="p_cases" class="pane col"><div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>TIENDA / CAJAS</h2></div><div id="cases"></div></div>
<div id="p_set" class="pane col"><div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>AJUSTES</h2></div>
<div class="srow"><label>Sensibilidad de cámara</label><input type="range" id="ssens" min=".5" max="2" step=".05"><output id="sensv"></output></div>
<div class="srow"><label>Calidad gráfica</label><div class="qseg"><button class="qb" data-q="0">Baja</button><button class="qb" data-q="1">Media</button><button class="qb" data-q="2">Alta</button></div></div>
<div class="srow"><label>Volumen</label><input type="range" id="svol" min="0" max="1" step=".05"><output id="volv"></output></div>
<h3>Mira</h3>
<div id="xpv"></div>
<div class="srow"><label>Forma</label><div class="qseg" style="flex-wrap:wrap"><button class="qb xs" data-s="c">Cruz</button><button class="qb xs" data-s="cp">Cruz + punto</button><button class="qb xs" data-s="t">En T</button><button class="qb xs" data-s="p">Punto</button><button class="qb xs" data-s="o">Círculo</button></div></div>
<div class="srow"><label>Color</label><div class="qseg" style="flex-wrap:wrap"><button class="xc" data-c="#33ff33" style="background:#33ff33" aria-label="Color #33ff33"></button><button class="xc" data-c="#00e5ff" style="background:#00e5ff" aria-label="Color #00e5ff"></button><button class="xc" data-c="#ffee00" style="background:#ffee00" aria-label="Color #ffee00"></button><button class="xc" data-c="#ff3344" style="background:#ff3344" aria-label="Color #ff3344"></button><button class="xc" data-c="#ff4dd2" style="background:#ff4dd2" aria-label="Color #ff4dd2"></button><button class="xc" data-c="#ffffff" style="background:#ffffff" aria-label="Color #ffffff"></button><input type="color" id="xcol" aria-label="Otro color"></div></div>
<div class="srow"><label>Tamaño</label><input type="range" class="xr" data-x="len" min="2" max="20" step="1"><output id="x_len"></output></div>
<div class="srow"><label>Grosor</label><input type="range" class="xr" data-x="w" min="1" max="6" step="1"><output id="x_w"></output></div>
<div class="srow"><label>Separación</label><input type="range" class="xr" data-x="gap" min="0" max="14" step="1"><output id="x_gap"></output></div>
<div class="srow"><label>Opacidad</label><input type="range" class="xr" data-x="op" min="0.2" max="1" step="0.05"><output id="x_op"></output></div>
<div class="srow"><label>Borde negro</label><div class="qseg"><button class="qb xb" data-b="1">Sí</button><button class="qb xb" data-b="0">No</button></div></div>
<button id="xreset">Mira por defecto</button>
<h3>Guardado</h3><div class="srow" id="svinfo" style="flex-direction:column;align-items:flex-start;gap:2px"></div>
<button id="sreset">Restablecer progreso</button></div>
<div id="roll"><div class="rwin"><div class="rptr"></div><div id="rollst"></div></div><div id="rollres"></div></div>
<div id="toast"></div><div id="rot">↻<div>Gira el móvil en horizontal</div></div>
</div>

<div id="normas" class="scr"><div class="doc"><button onclick="location.hash=''">← Volver</button>
<h1 style="font-size:28px;margin-top:14px">Normas del juego</h1>
<h2>Objetivo</h2><p>Dos equipos de 5 (tú + 4 bots aliados contra 5 bots). Los <b>Terroristas (T)</b> deben plantar la bomba en el sitio A o B y defenderla hasta que explote, o eliminar a todos los CT. Los <b>Antiterroristas (CT)</b> deben eliminar a todos los T antes de que planten, o desactivar la bomba.</p>
<h2>Partida y rondas</h2><p>Gana el primer equipo que consiga <b>8 rondas</b> (15 como máximo). Tras la ronda 7 los equipos <b>cambian de bando</b> y todos vuelven a empezar con $800. Cada ronda tiene <b>8 s de compra</b> (puedes moverte, no disparar) y después <b>115 s</b> de ronda. Si se acaba el tiempo sin bomba plantada, ganan los CT. Quien muere no revive hasta la siguiente ronda y pierde su equipo; quien sobrevive lo conserva.</p>
<h2>La bomba</h2><p>Un T al azar la lleva. Si muere, la suelta y otro T puede recogerla pasando por encima. Se planta dentro de un sitio (círculo naranja con su letra) manteniendo <b>E</b> durante <b>3,2 s</b>. Explota a los <b>40 s</b>. Desactivarla requiere mantener E junto a ella <b>10 s</b> (<b>5 s</b> con kit).</p>
<h2>Economía</h2><p>Empiezas con $800. Máximo: $16.000.</p><table><tr><th>Evento</th><th>Dinero</th></tr><tr><td>Eliminar a un rival</td><td>+$300</td></tr><tr><td>Plantar la bomba</td><td>+$300</td></tr><tr><td>Ganar la ronda</td><td>+$3.250</td></tr><tr><td>Perder la ronda</td><td>+$1.400, +$500 por cada derrota seguida (hasta +$2.000)</td></tr><tr><td>Chaleco</td><td>$650 (absorbe la mitad del daño)</td></tr><tr><td>Kit de desactivación (CT)</td><td>$400</td></tr><tr><td>Granada frag / flash / humo</td><td>$300 / $200 / $300</td></tr></table>
<h2>Armas</h2><table id="wt"></table><h2>Puntería</h2><p>Las balas del jugador salen del <b>centro exacto de la cámara</b> y viajan en <b>línea recta</b> hacia donde apunta la mirilla: sin dispersión ni desvío aleatorio, ni al moverte, ni al agacharte, ni al mantener el gatillo. El retroceso solo levanta la cámara después de cada disparo, así que el siguiente tiro sale hacia donde esté entonces la mirilla. La escopeta lanza todos sus perdigones por la misma línea. Los bots, en cambio, sí tienen imprecisión.</p><h2>Daño por zona</h2><p>Cada bala hace un daño distinto según dónde impacte: <b>pies y piernas ×0,5</b>, <b>pecho y torso ×1</b>, <b>cabeza ×3,5</b>. Al acertar verás el número de daño flotando sobre el enemigo (amarillo y grande = cabeza). Cifras por bala (la escopeta, por perdigón; 6 perdigones por disparo), sin contar la pérdida por distancia ni el chaleco:</p><table id="dt"></table>
<h2>Cómo juegan los bots</h2><p><b>Red de waypoints:</b> el mapa tiene una red de puntos (abiertos, de cobertura, túneles y posiciones elevadas). Cada bot calcula su propia ruta con algo de azar y evitando los caminos que ya usan sus compañeros, así que salen por sitios distintos en lugar de ir en grupo.</p><p><b>Atacantes (T):</b> un bot lleva la bomba, va a una posición de cobertura junto al sitio y espera a que el sitio esté despejado y a que sus compañeros hayan entrado. Entonces planta. Si ve una amenaza, aborta y se retira a cubierto. El resto tiene roles: <i>entrada</i> (despeja el sitio), <i>apoyo</i> (cubre desde cobertura), <i>flanqueo</i> (rodea por un camino alternativo) y <i>sigilo</i> (vigila otro sitio y entra tarde). Si el portador muere y suelta la bomba, el bot más cercano la recoge. Tras plantar, cada atacante busca su propia posición con línea de visión a la bomba, se agacha tras cobertura y cambia de ángulo; algunos se lanzan a impedir la desactivación.</p><p><b>Defensores (CT):</b> dos defienden el sitio A y el B desde cobertura, uno controla el centro y otros rotan hacia donde se ve contacto. Con la bomba plantada, cada CT va a una posición de cobertura distinta con vista a la bomba. Un desactivador (con kit si lo hay) espera a que no haya amenazas visibles y avanza; si el tiempo apremia, se lanza igualmente. Si ya no da tiempo, los demás se ponen a salvo.</p><p><b>Compras:</b> cada bot tiene su propio dinero y compra al inicio de la ronda según su presupuesto: pistola y chaleco o utilidad en las rondas de pistola, ahorro si el equipo va justo, subfusil o escopeta con presupuesto medio, rifle (y a veces francotirador) con presupuesto alto, más chaleco, kit de desactivación y granadas. En el marcador ves el arma y el dinero de tu equipo.</p><h2>Monedas, cajas y skins</h2><p><b>Monedas 🪙:</b> se guardan en tu móvil. Ganas <b>25</b> por eliminación (<b>35</b> por headshot, <b>45</b> con cuchillo), <b>60</b> por plantar la bomba tú mismo y <b>80</b> por desactivarla (20 y 25 si lo hace un compañero), <b>20</b> por ronda ganada y <b>150</b> por ganar la partida (50 si pierdes). Al terminar verás el desglose.</p><p><b>Cuchillo:</b> cámbialo con el botón 🔫 (rueda entre tu arma principal, la pistola y el cuchillo). Se ataca con el botón rojo de disparo (corto alcance, golpe de tajo en arco). Hace <b>70</b> de daño de frente y <b>200</b> por la espalda. El chaleco reduce el daño; el de un bot solo te frena si tú también llevas chaleco. Con él equipado te mueves un 15 % más rápido que con la pistola y un 25 % más que con el rifle, y no puedes apuntar con zoom.</p><p><b>Tienda / Cajas:</b> gasta monedas en cajas para conseguir skins de armas y cuchillo. Las skins pueden ser de color liso, metal, camuflaje o neón, y tienen rareza <b>Común, Rara, Épica o Legendaria</b>. Las repetidas te devuelven monedas. En <b>Inventario / Skins</b> tocas una skin desbloqueada para equiparla antes de empezar la partida.</p><h2>Esconderse y apuntar</h2><p><b>Agacharse (⬇):</b> bajas la cámara, te mueves a la mitad de velocidad. Las cajas llegan a media altura: <b>agachado quedas totalmente oculto tras ellas</b>, pero de pie te ven y te pueden disparar por encima. <b>Apuntar (🎯):</b> zoom, arma centrada y menor velocidad. El francotirador usa mira telescópica. Se cancela al recargar o cambiar de arma. En PC: C agacharse, clic derecho apuntar.</p><p><b>Mapas.</b> Elige mapa en «Preparar partida»: Plaza Vieja, Puerto, Bazar, Fábrica, Villa y Estación nevada. Cada uno tiene su propia ambientación, bases y sitios, y todos se pueden recorrer por dentro de los edificios. <b>Plaza Vieja.</b> Una ciudad de unas tres veces el tamaño del primer mapa, con avenidas largas, callejones estrechos, dos túneles con arcos, una plaza central con estrado y rampas. Casi todos los edificios se pueden <b>entrar</b>: tienen <b>puertas</b>, habitaciones, pasillos y <b>ventanas</b>. Las ventanas tienen alféizar: de pie ves y disparas a través de ellas; si te agachas quedas oculto tras el muro. En varios edificios hay <b>escaleras</b> a una entreplanta o balcón con ventanas altas (el taller sobre el patio B, el almacén del centro, la casa del reloj y el hotel). El <b>Sitio A</b> es una plataforma elevada en el noreste, con tres rampas y una caseta cerrada. El <b>Sitio B</b> es otra plataforma elevada en el suroeste (se sube por el túnel, por el oeste o por el este) y está vigilada desde el balcón del taller. En las avenidas hay <b>muros con puerta y ventana</b> que parten el recorrido, y <b>puentes</b> con cobertura para flanquear desde arriba. Los antiterroristas aparecen en un patio amurallado del noroeste y los terroristas en otro del sureste. Cajas, muros bajos, camiones, barriles y columnas bloquean vista y balas según su altura. Las balas pasan por las aberturas y van exactamente hacia donde apunta tu mira.</p><h2>Granadas</h2><p><b>Frag 💥:</b> explota a los 1,7 s y hace daño en área si hay línea directa. <b>Flash 💫:</b> ciega durante unos segundos a quien la mire de frente. <b>Humo ☁️:</b> crea una nube durante 14 s que bloquea la visión de todos, incluidos los bots. Máximo una de cada tipo; rebotan en las paredes.</p><h2>Controles en móvil</h2><p><b>Pulgar izquierdo:</b> arrastra en la mitad izquierda para moverte (joystick). <b>Pulgar derecho:</b> arrastra en la mitad derecha para mirar a donde quieras.<br><b>Botón rojo grande (abajo a la derecha):</b> disparar, o atacar si llevas el cuchillo. Alrededor de él, al alcance del pulgar: <b>salto</b> (justo encima), <b>apuntar</b> (en diagonal), <b>agacharse</b> y el botón naranja de <b>acción</b>, que solo aparece cuando eres el portador de la bomba o un antiterrorista con la bomba plantada: mantenlo pulsado dentro del sitio o junto a la bomba (se ve atenuado si aún no puedes usarlo).<br><b>Borde derecho:</b> cambiar de arma (rueda entre principal, pistola y cuchillo) y recargar. <b>Arriba a la derecha, pequeños:</b> pantalla completa, tienda (solo en fase de compra) y marcador. <b>Izquierda:</b> granadas frag, flash y humo, con su contador. <b>☰</b> es la pausa. El botón de pantalla completa también está en el menú principal.<br><b>PC:</b> WASD, ratón (clic para capturarlo), clic disparar, espacio saltar, C agacharse, R, E, Q, B, 1/2/3 granadas, Tab marcador.</p>
<h2>Consejos</h2><p>El radar solo muestra enemigos que tu equipo ve. Si vas justo de dinero, compra chaleco y pistola. Los CT con kit desactivan el doble de rápido.</p>
<p style="color:var(--m);font-size:13px">Juego original inspirado en las mecánicas del género de shooters tácticos de desactivación de bombas. No usa mapas, armas ni marcas de ningún juego existente.</p>
<button onclick="location.hash=''">← Volver</button></div></div>

<div id="game" class="scr"><canvas id="c"></canvas><div id="lz"></div><div id="rz"></div><div id="jb"></div><div id="jk"></div>
<div class="hud" id="vg"></div><div class="hud" id="grn"></div><div class="hud" id="ch"></div><div class="hud" id="dm"></div><div class="hud" id="scp"></div><div class="hud" id="fb"></div><div class="hud" id="hm"></div><canvas class="hud" id="rd" width="140" height="99"></canvas>
<div class="hud" id="top"><span id="sl">0</span><span id="tm">0:00</span><span id="sr">0</span></div><div class="hud" id="bn"></div><div class="hud" id="hint"></div><div class="hud" id="pr"></div><div class="hud" id="feed"></div><div class="hud" id="cg"></div>
<div class="hud" id="st"></div><div class="hud" id="am"></div>
<button id="bM" class="tb sm" aria-label="Pausa"><svg viewBox="0 0 24 24"><path d="M8 5v14M16 5v14"/></svg></button>
<div id="trc"><button id="fsg" class="tb sm fs" aria-label="Pantalla completa"><svg class="enter" viewBox="0 0 24 24"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></svg><svg class="exit" viewBox="0 0 24 24"><path d="M9 4v5H4M15 4v5h5M9 20v-5H4M15 20v-5h5"/></svg></button><button id="bB" class="tb sm" aria-label="Tienda"><svg viewBox="0 0 24 24"><path d="M5 8h14l-1 12H6z"/><path d="M9 8a3 3 0 0 1 6 0"/></svg></button><button id="bS" class="tb sm" aria-label="Marcador"><svg viewBox="0 0 24 24"><path d="M5 20V10M12 20V4M19 20v-7"/></svg></button></div>
<div id="gr"><button class="gb" id="g_he" aria-label="Granada"><i>0</i><svg viewBox="0 0 24 24"><circle cx="12" cy="14" r="6"/><path d="M10 8V5h4v3M14 5l3-2"/></svg></button><button class="gb" id="g_fl" aria-label="Flash"><i>0</i><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3.5"/><path d="M12 2v4M12 18v4M2 12h4M18 12h4M5 5l3 3M16 16l3 3M19 5l-3 3M8 16l-3 3"/></svg></button><button class="gb" id="g_sm" aria-label="Humo"><i>0</i><svg viewBox="0 0 24 24"><path d="M7 18h10a3.5 3.5 0 0 0 .4-7A5.5 5.5 0 0 0 7 9.5 4.3 4.3 0 0 0 7 18z"/></svg></button></div>
<button id="bQ" class="tb mid" data-k="gun" aria-label="Cambiar arma"><svg class="ig" viewBox="0 0 24 24"><path d="M3 10h13l2-2h3v4h-2l-1 2h-4l-1 3H8l1-3H3z"/></svg><svg class="ik" viewBox="0 0 24 24"><path d="M4 20l9-9 5-5 2 2-5 9-3 3z"/><path d="M8 16l-3 3"/></svg></button><button id="bR" class="tb mid" aria-label="Recargar"><svg viewBox="0 0 24 24"><path d="M20 11a8 8 0 1 0-2.3 5.7"/><path d="M20 4v7h-7"/></svg></button>
<button id="bV" class="tb" aria-label="Mostrar arma"><svg viewBox="0 0 24 24"><path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3"/></svg></button><div id="skn"><b></b><span></span></div><button id="bC" class="tb" aria-label="Agacharse"><svg viewBox="0 0 24 24"><path d="M6 10l6 6 6-6"/><path d="M6 5l6 6 6-6"/></svg></button><button id="bA" class="tb" aria-label="Apuntar"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5"/><circle cx="12" cy="12" r="3.2"/><path d="M12 1.5v4M12 18.5v4M1.5 12h4M18.5 12h4"/></svg></button><button id="bJ" class="tb" aria-label="Saltar"><svg viewBox="0 0 24 24"><path d="M6 14l6-6 6 6"/><path d="M6 19l6-6 6 6"/></svg></button><button id="bE" class="tb act" aria-label="Acción"><svg viewBox="0 0 24 24"><circle cx="11" cy="14" r="6"/><path d="M15 9l2-3M17 6l2 1M18 4l1.5-1"/></svg><span id="bEl">PLANTAR</span></button><button id="bF" class="tb fire" data-k="gun" aria-label="Disparar"><svg class="ig" viewBox="0 0 24 24"><path d="M12 3c3 2.5 4 6 4 9v8H8v-8c0-3 1-6.5 4-9z"/><path d="M8 16h8"/></svg><svg class="ik" viewBox="0 0 24 24"><path d="M5 19l11-11 3 3-9 9z"/><path d="M14 4l6 6"/></svg></button>
<div class="hud" id="sb"></div><div id="buy"></div><div id="end"></div><div id="pz"></div></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
const $=s=>document.getElementById(s),cv=$('c');
const W=2400,H=1700,CS=25,GW=W/CS,GH=H/CS,S=.05;
const walls=[],FOOT=[],ROOFS=[],FLOORS=[];
const mB=(x,y,w,h,hh,st)=>{walls.push([x,y,w,h,'B',hh,st]);if(hh>=100)FOOT.push([x,y,w,h])},mP=(x,y,w,h,t)=>walls.push([x,y,w,h,t]),
mCl=(x,y,rows)=>rows.forEach((r,j)=>[...r].forEach((ch,i)=>{if(ch!=' ')mP(x+i*45,y+j*45,45,45,ch)})),
mBar=(x,y,n)=>{for(let i=0;i<n;i++)mP(x+(i%2)*32,y+i*20,28,28,'o')};
const TW=20;
/* pared recta con aberturas: d=puerta (hueco), v=ventana baja (alféizar 28 px), u=ventana de planta alta */
function wRun(x,y,L,hz,hh,st,gaps){let pos=0;const sg=(o,l,k)=>{if(l<=0)return;const rx=hz?x+o:x,ry=hz?y:y+o,rw=hz?l:TW,rh=hz?TW:l;
if(k=='d')walls.push([rx,ry,rw,rh,'V',hh,st,0,70,true]);else if(k=='v')walls.push([rx,ry,rw,rh,'V',hh,st,24,64,false]);else if(k=='u')walls.push([rx,ry,rw,rh,'V',hh,st,24,100,false]);else walls.push([rx,ry,rw,rh,'B',hh,st,true])};
(gaps||[]).slice().sort((a,b)=>a[0]-b[0]).forEach(g=>{sg(pos,g[0]-pos);sg(g[0],g[1],g[2]);pos=g[0]+g[1]});sg(pos,L-pos)}
function bld(x,y,w,h,hh,st,o){o=o||{};if(!o.nofoot)FOOT.push([x,y,w,h]);ROOFS.push([x,y,w,h,hh,st,o.b||0]);FLOORS.push([x+TW,y+TW,w-2*TW,h-2*TW,o.f||'t',o.b||0]);
wRun(x,y,w,true,hh,st,o.n);wRun(x,y+h-TW,w,true,hh,st,o.s);wRun(x,y+TW,h-2*TW,false,hh,st,(o.w||[]).map(g=>[g[0]-TW,g[1],g[2]]));wRun(x+w-TW,y+TW,h-2*TW,false,hh,st,(o.e||[]).map(g=>[g[0]-TW,g[1],g[2]]));
(o.iv||[]).forEach(a=>wRun(a[0],a[1],a[2],false,hh,st,a[3]));(o.ih||[]).forEach(a=>wRun(a[0],a[1],a[2],true,hh,st,a[3]))}
/* ===== kit de mapas: helpers de simetría (giro 180°) y utilidades ===== */
const MR=(x,y,w,h)=>[W-x-w,H-y-h,w,h],fg=(g,L)=>(g||[]).map(a=>[L-a[0]-a[1],a[1],a[2]]),DF={x:'X',X:'x',y:'Y',Y:'y'};
const outer=()=>{mB(0,0,W,20,88,3);mB(0,H-20,W,20,88,3);mB(0,0,20,H,88,3);mB(W-20,0,20,H,88,3)};
function mk(){const PLAT=[],RAMPS=[],AWN=[];const awn=(x,y,w)=>AWN.push([x,y,w,0],[W-x-w,H-y-18,w,0]);
const mirO=(o,w,h)=>({n:fg(o.s,w),s:fg(o.n,w),w:fg(o.e,h),e:fg(o.w,h),iv:(o.iv||[]).map(a=>[W-a[0]-TW,H-a[1]-a[2],a[2],fg(a[3],a[2])]),ih:(o.ih||[]).map(a=>[W-a[0]-a[2],H-a[1]-TW,a[2],fg(a[3],a[2])]),f:o.f,b:o.b,nofoot:o.nofoot});
const bldm=(x,y,w,h,hh,st,o)=>{o=o||{};bld(x,y,w,h,hh,st,o);const m=MR(x,y,w,h);bld(m[0],m[1],w,h,hh,st,mirO(o,w,h))};
const wallm=(x,y,L,hz,hh,st,gaps)=>{wRun(x,y,L,hz,hh,st,gaps);const m=hz?[W-x-L,H-y-TW]:[W-x-TW,H-y-L];wRun(m[0],m[1],L,hz,hh,st,fg(gaps,L))};
const mPm=(x,y,w,h,t)=>{mP(x,y,w,h,t);const m=MR(x,y,w,h);mP(m[0],m[1],w,h,t)};
const mCm=(x,y,rows)=>{mCl(x,y,rows);const n=Math.max(...rows.map(r=>r.length)),m=MR(x,y,n*45,rows.length*45);mCl(m[0],m[1],rows.slice().reverse().map(r=>r.padEnd(n,' ').split('').reverse().join('')))};
const mBm=(x,y,n)=>{for(let i=0;i<n;i++)mPm(x+(i%2)*32,y+i*20,28,28,'o')};
const addP=(x,y,w,h,z,t)=>{const m=MR(x,y,w,h);PLAT.push(t?[x,y,w,h,z,t]:[x,y,w,h,z],t?[m[0],m[1],w,h,z,t]:[m[0],m[1],w,h,z])};
const addR=(x,y,w,h,d,z0,z1,st)=>{const m=MR(x,y,w,h);RAMPS.push([x,y,w,h,d,z0,z1,st],[m[0],m[1],w,h,DF[d],z0,z1,st])};
/* fila de contenedores/objetos: positivo = nº de piezas, negativo = hueco en px */
const nrow=(x,y,spec,t,w,h)=>{t=t||'n';w=w||110;h=h||45;spec.forEach(s=>{if(s<0)x+=-s;else for(let i=0;i<s;i++){mPm(x,y,w,h,t);x+=w}})};
const ncol=(x,y,spec,t,w,h)=>{t=t||'n';w=w||45;h=h||110;spec.forEach(s=>{if(s<0)y+=-s;else for(let i=0;i<s;i++){mPm(x,y,w,h,t);y+=h}})};
const tidy=()=>{const sol=walls.filter(w=>(w[4]=='B'||w[4]=='V')&&!w[9]&&w[7]!==true),pr=walls.filter(w=>w[4]!='B'&&w[4]!='V');
const ovl=(a,b)=>a[0]<b[0]+b[2]&&a[0]+a[2]>b[0]&&a[1]<b[1]+b[3]&&a[1]+a[3]>b[1];
for(const p of pr){for(const q of sol){const ox=Math.min(p[0]+p[2],q[0]+q[2])-Math.max(p[0],q[0]),oy=Math.min(p[1]+p[3],q[1]+q[3])-Math.max(p[1],q[1]);
let d=null;if(ox>8&&oy<=0&&oy>-30)d=[0,p[1]<q[1]?-oy:oy];else if(oy>8&&ox<=0&&ox>-30)d=[p[0]<q[0]?-ox:ox,0];
if(d){const t=[p[0]+d[0],p[1]+d[1],p[2],p[3]];if(!pr.some(o=>o!==p&&ovl(t,o))&&!sol.some(o=>o!==q&&ovl(t,o))){p[0]=t[0];p[1]=t[1]}}}}
/* poda: sin cajas dentro de muros, encima de otras ni delante de las puertas */
const doors=walls.filter(w=>w[9]),keep=[];for(const p of pr){let bad=sol.some(q=>ovl(p,q));if(!bad)bad=keep.some(o=>ovl(p,o));
if(!bad)for(const d of doors){const hz=d[2]>d[3],z=hz?[d[0]-8,d[1]-46,d[2]+16,d[3]+92]:[d[0]-46,d[1]-8,d[2]+92,d[3]+16];if(ovl(p,z)){bad=true;break}}
if(bad)walls.splice(walls.indexOf(p),1);else keep.push(p)}};
/* relleno: cajas, barriles y coches en huecos libres (con 38 px de holgura a cualquier muro, rampa o sitio), con semilla fija */
const scatter=(n,seed,sites)=>{let r=seed>>>0;const rnd=()=>(r=(Math.imul(r,1664525)+1013904223)>>>0)/4294967296;
const sh=[['c'],['k'],['cc'],['ck'],['kc'],['c','k'],['k','c']],pad=38,ex=[[0,0,430,210],[W/2-60,H/2-60,120,120]];let placed=0,tries=0;
const ovl=(a,b)=>a[0]<b[0]+b[2]&&a[0]+a[2]>b[0]&&a[1]<b[1]+b[3]&&a[1]+a[3]>b[1];
while(placed<n&&tries++<n*60){const rows=sh[rnd()*sh.length|0],cw=Math.max(...rows.map(q=>q.length))*45,ch=rows.length*45,x=Math.round((40+rnd()*(W-80-cw))/5)*5,y=Math.round((40+rnd()*(H/2-80-ch))/5)*5;
const rc=[x-pad,y-pad,cw+2*pad,ch+2*pad];if(y+ch+pad>H/2-10)continue;
if(ex.some(e=>ovl(rc,e)))continue;if(walls.some(w=>!w[9]&&ovl(rc,w)))continue;
if(PLAT.some(p=>ovl(rc,p))||RAMPS.some(p=>ovl(rc,p)))continue;
if((sites||[]).some(q=>Math.hypot(q.x-(x+cw/2),q.y-(y+ch/2))<q.r+cw/2+30||Math.hypot(W-q.x-(x+cw/2),H-q.y-(y+ch/2))<q.r+cw/2+30))continue;
mCm(x,y,rows);placed++}};
return{scatter,PLAT,RAMPS,AWN,awn,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy}}
const baseWalls=K=>{K.wallm(20,150,150,true,100,3,[[55,70,'d']]);K.wallm(380,20,150,false,100,3,[[35,80,'d']])};
function MAP_PLAZA(){outer();const K=mk(),{PLAT,RAMPS,bldm,wallm,mPm,mCm,addP,addR}=K;
/* ---- BASES: patios amurallados con dos salidas cada uno (CT noroeste, T sureste) ---- */
wallm(20,150,150,true,100,3,[[55,70,'d']]);wallm(380,20,150,false,100,3,[[35,80,'d']]);
/* ---- NORTE: dos casas con callejón, torre-hotel (entreplanta), casa del reloj (entreplanta), casas del noreste ---- */
bld(170,170,160,370,130,0,{n:[[50,60,'v']],s:[[40,70,'d']],w:[[90,60,'v'],[250,60,'v']],e:[[210,80,'d']],ih:[[190,350,120,[[20,70,'d']]]],f:'w'});
bld(410,170,150,370,130,1,{n:[[40,60,'v']],s:[[40,70,'d']],w:[[210,80,'d']],e:[[90,60,'v'],[250,60,'v']],ih:[[430,350,110,[[20,70,'d']]]],f:'t'});
bld(710,170,290,370,150,2,{n:[[40,60,'u'],[190,60,'u']],s:[[100,80,'d']],w:[[210,80,'d'],[60,60,'v']],e:[[70,80,'d'],[240,60,'v']],ih:[[730,440,250,[[30,70,'d'],[160,70,'d']]]],f:'t'});
bld(1000,170,400,370,150,3,{n:[[60,60,'u'],[280,60,'v']],s:[[90,80,'d'],[230,60,'v'],[310,60,'v']],w:[[70,80,'d']],iv:[[1200,190,330,[[190,80,'d']]]],ih:[[1220,350,160,[[70,70,'d']]]],f:'w'});
bld(1400,170,290,150,130,1,{n:[[50,60,'v'],[190,60,'v']],s:[[40,70,'d']],e:[[40,60,'v']],iv:[[1545,190,110,[[30,70,'d']]]],f:'w'});
bld(1400,400,290,140,130,2,{n:[[100,70,'d']],s:[[40,60,'v'],[200,60,'v']],e:[[50,60,'v']],f:'t'});
/* ---- CENTRO: habitación junto al túnel B, pasillo, almacén con entreplanta, casetas, edificios largos del este ---- */
bld(170,690,160,320,150,2,{n:[[50,60,'v']],s:[[50,60,'v']],w:[[70,60,'v'],[210,60,'v']],e:[[70,80,'d']],ih:[[190,870,120,[[20,70,'d']]]],f:'w'});
bld(460,690,100,320,150,2,{w:[[70,80,'d']],e:[[60,60,'v'],[220,60,'v']],f:'t'});
bld(710,690,290,320,140,2,{n:[[60,60,'u'],[180,60,'u']],s:[[90,80,'d']],e:[[110,80,'d']],w:[[70,60,'v'],[210,60,'v']],f:'t'});
bld(1400,690,290,120,130,3,{n:[[40,60,'v'],[190,60,'v']],s:[[100,70,'d']],w:[[30,60,'d']],e:[[30,60,'v']],f:'t'});
mB(1400,940,290,70,150,3);
bld(1840,690,390,130,140,0,{n:[[50,60,'v'],[160,60,'v'],[270,60,'v']],s:[[150,80,'d']],e:[[30,60,'v']],w:[[30,70,'d']],f:'w'});
bld(1840,900,390,110,130,2,{n:[[150,80,'d']],s:[[60,60,'v'],[200,60,'v'],[300,60,'v']],e:[[20,60,'v']],f:'t'});
/* ---- SUR: taller con balcón, casas con callejón, casa estrecha (pasadizo N-S), hotel, garaje ---- */
bld(170,1290,540,240,140,0,{n:[[90,80,'d'],[200,60,'u'],[350,80,'d']],w:[[110,70,'d']],s:[[150,60,'v'],[300,80,'d'],[430,60,'v']],iv:[[440,1310,200,[[90,80,'d']]]],f:'w'});
bld(710,1160,120,370,130,1,{n:[[30,60,'d']],w:[[60,60,'v'],[250,60,'v']],e:[[100,70,'d']],s:[[30,60,'v']],ih:[[730,1340,80,[[10,60,'d']]]],f:'w'});
bld(910,1160,90,370,130,1,{n:[[15,60,'d']],s:[[15,60,'d']],w:[[100,70,'d']],e:[[220,70,'d']],f:'t'});
bld(1000,1160,400,370,170,2,{w:[[220,70,'d']],n:[[60,60,'u'],[140,60,'u'],[250,80,'d']],s:[[40,60,'v'],[150,80,'d'],[290,60,'v']],ih:[[1020,1370,360,[[30,70,'d'],[160,70,'d'],[290,70,'d']]]],iv:[[1130,1390,120,[]],[1260,1390,120,[]]],f:'t'});
bld(1400,1160,290,370,130,3,{n:[[60,80,'d'],[180,60,'v']],e:[[140,80,'d'],[40,60,'v'],[250,60,'v']],s:[[60,80,'d']],ih:[[1420,1340,250,[[20,70,'d'],[180,70,'d']]]],f:'t'});
bld(1840,1160,150,370,130,2,{n:[[40,70,'d']],w:[[90,60,'v'],[250,60,'v']],e:[[210,80,'d']],ih:[[1860,1340,110,[[20,70,'d']]]],f:'w'});
bld(2070,1160,160,370,130,0,{n:[[50,70,'d']],e:[[90,60,'v'],[250,60,'v']],w:[[210,80,'d']],ih:[[2090,1340,120,[[25,70,'d']]]],f:'t'});
/* caseta del sitio A */
bld(2150,215,100,120,100,3,{w:[[30,60,'d']],n:[[20,60,'v']],s:[[20,60,'v']],e:[[30,60,'v']],f:'w',b:30,nofoot:true});
mB(1790,188,470,18,60,3);
/* ---- PUERTAS DE CALLE: muros con puerta y ventana que parten las avenidas en tramos (se asoma uno por la ventana) ---- */
wallm(950,540,150,false,110,3,[[15,60,'d'],[105,45,'v']]);   /* calle mayor oeste */
wallm(1030,20,150,false,110,3,[[40,70,'d'],[120,26,'v']]);   /* calle norte */
wallm(560,250,150,true,100,3,[[40,70,'d']]);                 /* carril entre casa y torre */
wallm(1750,20,150,false,110,3,[[20,70,'d'],[110,30,'v']]);     /* calle norte este */
wallm(2230,900,150,true,110,3,[[40,70,'d'],[120,26,'v']]);     /* carril este */
wallm(1010,610,340,true,100,3,[[50,70,'d'],[160,50,'v'],[270,60,'d']]); /* pared de la calle mayor del centro */
/* ---- PLATAFORMAS Y RAMPAS: sitio A (NE), sitio B elevado (SO), puentes sobre las avenidas y plaza ---- */
PLAT.push([1790,200,470,270,30],[1150,800,100,100,30],[1020,190,160,110,40,'wood'],[730,710,250,70,40,'wood'],[190,1310,250,80,40,'wood'],[1020,1180,200,60,40,'wood'],[730,190,150,110,40,'wood']);
RAMPS.push([1690,260,100,100,'x',0,30],[1900,470,120,100,'Y',0,30],[2130,470,110,100,'Y',0,30],[1060,815,90,70,'x',0,30],[1250,815,90,70,'X',0,30],
[1030,300,70,120,'Y',0,40,true],[740,780,70,120,'Y',0,40,true],[200,1390,70,120,'Y',0,40,true],[1030,1240,70,120,'Y',0,40,true],[740,300,70,120,'Y',0,40,true]);
/* sitio B elevado: tres rampas (túnel, oeste, este) */
PLAT.push([230,1070,330,160,30]);RAMPS.push([345,980,100,90,'y',0,30],[140,1105,90,90,'x',0,30],[560,1105,90,90,'X',0,30]);
/* puente sobre la calle mayor este y su gemelo al sur */
addP(1460,570,190,70,30,'wood');addR(1370,570,90,70,'x',0,30);addR(1650,570,90,70,'X',0,30);
addP(1250,50,230,70,30,'wood');addR(1160,50,90,70,'x',0,30);addR(1480,50,90,70,'X',0,30);mPm(1290,60,150,12,'l');
addP(1900,1050,190,70,30,'wood');addR(1810,1050,90,70,'x',0,30);addR(2090,1050,90,70,'X',0,30);
/* ---- ATREZO ---- */
mCl(1230,200,['cc']);mCl(1310,430,['c','k']);mP(1100,290,80,12,'l');mP(1174,200,12,90,'l');mP(1260,480,22,22,'p');
mCl(815,830,['cc']);mCl(895,925,['k']);mP(810,774,170,12,'l');
mP(270,1384,170,12,'l');mCl(590,1390,['cc','ck']);mP(1100,1234,120,12,'l');mP(1214,1190,12,50,'l');
mCl(1600,1200,['c']);mCl(1535,1400,['c']);mBar(1600,1455,2);
mCl(1030,700,['cc','kc']);mCl(1230,700,['ck','cc']);mCl(1030,910,['kc','cc']);mCl(1290,910,['cc','ck']);mP(1160,810,80,12,'l');
mCl(1820,210,['cck']);mP(1960,420,100,12,'l');mP(2090,420,100,12,'l');mP(1800,440,22,22,'p');mP(2220,440,22,22,'p');mCl(2170,380,['ck']);
/* B: parapeto, cajas y columnas sobre la plataforma */
mB(230,1214,330,16,60,3);mCl(275,1085,['cc']);mP(345,1130,70,12,'l');mP(520,1130,22,22,'p');mP(260,1190,22,22,'p');mCl(470,1080,['c']);

/* calles */
mCl(900,28,['cc']);mBar(600,35,2);mBar(2000,35,2);
mCl(30,300,['c']);mCl(30,800,['k']);mBar(35,1300,2);mCl(570,900,['c']);mCl(1700,1000,['c']);mCl(1795,1250,['k']);mCl(2325,700,['c','k']);mCl(2240,1400,['c']);
mCl(1745,640,['cc']);mBar(620,570,2);
mCl(1590,1020,['cc']);
mP(1500,1600,130,55,'v');mCl(700,1540,['ck']);mBar(400,1620,2);mBar(2100,1620,2);mCl(1850,1540,['ck']);mP(300,1540,130,55,'v');
/* extras en los carriles que antes estaban vacíos (simétricos) */
mCm(60,520,['c']);mCm(2325,540,['k']);mPm(470,40,120,50,'v');mCm(60,1000,['k']);
const AWN=[[250,540,130,0],[855,540,150,1],[1545,540,150,0],[855,1010,150,1],[2035,1010,170,0]];
const TUN=[{ns:1,x:330,y:690,w:130,l:320,st:2,hh:150},{ns:0,x:1400,y:810,w:130,l:290,st:3,hh:150}];
const PLAZ=[[1000,690,400,320],[170,1010,540,280],[20,20,360,150],[2020,1530,360,150]];
const LANES=[[20,95,2380,95],[20,615,2380,615],[20,1085,2380,1085],[20,1605,2380,1605],[95,20,95,1680],[635,20,635,1680],[1765,20,1765,1680],[2305,20,2305,1680]];
const sites=[{n:'A',x:2030,y:335,r:80},{n:'B',x:395,y:1150,r:78}];
const spawn={CT:[60,60],T:[2230,1590]};

/* tidy: cajas, barriles y columnas a menos de 30 px de un muro se pegan a él (sin huecos inútiles) */
(function(){const sol=walls.filter(w=>(w[4]=='B'||w[4]=='V')&&!w[9]&&w[7]!==true),pr=walls.filter(w=>w[4]!='B'&&w[4]!='V');
const ovl=(a,b)=>a[0]<b[0]+b[2]&&a[0]+a[2]>b[0]&&a[1]<b[1]+b[3]&&a[1]+a[3]>b[1];
for(const p of pr){for(const q of sol){const ox=Math.min(p[0]+p[2],q[0]+q[2])-Math.max(p[0],q[0]),oy=Math.min(p[1]+p[3],q[1]+q[3])-Math.max(p[1],q[1]);
let d=null;if(ox>8&&oy<=0&&oy>-30)d=[0,p[1]<q[1]?-oy:oy];else if(oy>8&&ox<=0&&ox>-30)d=[p[0]<q[0]?-ox:ox,0];
if(d){const t=[p[0]+d[0],p[1]+d[1],p[2],p[3]];if(!pr.some(o=>o!==p&&ovl(t,o))&&!sol.some(o=>o!==q&&ovl(t,o))){p[0]=t[0];p[1]=t[1]}}}}})();

return{PLAT,RAMPS,TUN,PLAZ,LANES,AWN,sites,spawn,theme:'plaza',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}
function MAP_PUERTO(){outer();const K=mk(),{PLAT,RAMPS,AWN,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy,scatter}=K;baseWalls(K);
/* dos buques: el sitio A en cubierta al noreste y el B en el del suroeste (se sube por pasarelas) */
addP(1520,50,780,170,40);addR(1640,220,110,130,'Y',0,40);addR(2120,220,110,130,'Y',0,40);addR(1380,70,140,100,'x',0,40);
mPm(1520,52,780,12,'l');mPm(2288,64,12,156,'l');mPm(1520,208,120,12,'l');mPm(1750,208,370,12,'l');mPm(2230,208,58,12,'l');
bldm(2150,70,130,110,100,3,{w:[[25,60,'d']],s:[[35,60,'d']],n:[[35,60,'v']],e:[[25,60,'v']],f:'w',b:40,nofoot:true});
mPm(1560,80,110,45,'n');mPm(1980,150,110,45,'n');mPm(2050,80,45,60,'n');mPm(1700,90,45,45,'k');
/* naves y oficinas */
bldm(150,330,300,220,130,2,{n:[[60,60,'v'],[190,60,'v']],s:[[110,80,'d']],e:[[50,80,'d'],[140,60,'v']],w:[[90,80,'d']],iv:[[300,350,180,[[60,70,'d']]]],f:'t'});
bldm(1250,300,330,280,140,3,{n:[[40,60,'u'],[230,60,'u']],s:[[130,80,'d']],w:[[100,80,'d']],e:[[60,80,'d'],[150,60,'v']],f:'w'});
addP(1270,320,150,80,40,'wood');addR(1280,400,70,120,'Y',0,40,true);
bldm(180,640,200,130,120,0,{n:[[70,60,'d']],s:[[70,60,'d']],e:[[35,60,'v']],w:[[35,60,'d']],f:'w'});
bldm(1650,640,200,130,120,1,{n:[[70,60,'d']],s:[[70,60,'v']],e:[[35,60,'d']],w:[[35,60,'v']],f:'t'});
/* aduana en el centro (autosimétrica) */
bld(1050,760,300,180,120,1,{n:[[20,60,'v'],[110,80,'d'],[220,60,'v']],s:[[20,60,'v'],[110,80,'d'],[220,60,'v']],w:[[50,80,'d']],e:[[50,80,'d']],f:'t'});
/* patios de contenedores con pasillos */
nrow(560,330,[2,-90,3]);nrow(560,425,[1,-90,2,-90,1]);nrow(560,520,[3,-90,2]);nrow(1800,370,[2,-100,1]);nrow(1800,460,[1,-100,2]);nrow(1680,560,[2,-120,2]);
nrow(700,60,[2,-120,2]);nrow(300,215,[1]);
mPm(1420,200,40,40,'p');mPm(480,230,40,40,'p');mPm(900,200,40,40,'p');mPm(1100,640,40,40,'p');mPm(2000,700,40,40,'p');
/* atrezo y vallas con puerta */
wallm(620,170,160,false,100,3,[[40,70,'d']]);bldm(700,640,160,120,120,2,{n:[[50,60,'d']],s:[[50,60,'v']],e:[[30,60,'v']],w:[[30,60,'d']],f:'w'});bldm(1500,660,150,110,110,0,{n:[[45,60,'v']],s:[[45,60,'d']],w:[[25,60,'d']],e:[[25,60,'v']],f:'t'});
mCm(280,590,['c']);mCm(850,640,['kc']);mCm(1500,640,['ck']);mCm(130,250,['k']);mBm(440,590,2);mBm(2000,560,2);mCm(1830,600,['c']);
scatter(14,11,[{x:1830,y:135,r:78},{x:570,y:1565,r:78}]);
tidy();
return{PLAT,RAMPS,TUN:[],PLAZ:[[20,20,360,150],[2020,1530,360,150],[1050,760,300,180]],LANES:[[20,605,2380,605],[20,1095,2380,1095],[95,20,95,1680],[2305,20,2305,1680]],AWN,
sites:[{n:'A',x:1830,y:135,r:78},{n:'B',x:570,y:1565,r:78}],spawn:{CT:[60,60],T:[2230,1590]},theme:'puerto',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}
function MAP_BAZAR(){outer();const K=mk(),{PLAT,RAMPS,AWN,awn,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy,scatter}=K;baseWalls(K);
/* manzanas de casas bajas separadas por callejones de 80 px */
bldm(170,190,150,150,120,0,{n:[[45,60,'v']],s:[[45,60,'d']],e:[[45,60,'d']],w:[[45,60,'v']],f:'w'});
bldm(400,190,180,150,120,1,{n:[[60,60,'v']],s:[[60,60,'d']],w:[[45,60,'d']],e:[[45,60,'v']],f:'t'});
bldm(660,190,150,150,130,2,{n:[[45,60,'v']],s:[[45,60,'d']],w:[[45,60,'v']],e:[[45,60,'d']],f:'w'});
bldm(890,190,190,150,120,0,{n:[[40,60,'v'],[100,60,'v']],s:[[70,60,'d']],w:[[45,60,'d']],iv:[[980,210,110,[[20,70,'d']]]],f:'t'});
bldm(1160,190,260,150,130,3,{n:[[50,60,'u'],[150,60,'u']],s:[[100,80,'d']],w:[[45,60,'d']],e:[[45,60,'v']],f:'w'});
bldm(170,420,190,130,120,1,{n:[[60,60,'d']],s:[[60,60,'v']],e:[[35,60,'d']],w:[[35,60,'v']],f:'t'});
bldm(440,420,140,130,120,3,{n:[[40,60,'v']],s:[[40,60,'d']],w:[[35,60,'d']],e:[[35,60,'d']],f:'w'});
bldm(660,420,200,130,130,0,{n:[[70,60,'d']],s:[[70,60,'v']],e:[[35,60,'v']],w:[[35,60,'d']],iv:[[760,440,90,[[10,70,'d']]]],f:'t'});
bldm(940,420,140,130,120,2,{n:[[40,60,'d']],s:[[40,60,'d']],w:[[35,60,'v']],e:[[35,60,'d']],f:'w'});
bldm(1160,420,200,130,120,1,{n:[[70,60,'v']],s:[[70,60,'d']],w:[[35,60,'d']],e:[[35,60,'v']],f:'t'});
/* patio del sitio A: recinto con tres puertas, columnas y puestos */
wallm(1560,190,700,true,110,2,[[240,80,'d'],[500,60,'v']]);wallm(1560,210,350,false,110,2,[[110,80,'d']]);
wallm(1580,540,680,true,110,2,[[100,80,'d'],[300,50,'v'],[460,80,'d']]);wallm(2240,210,330,false,110,2,[[140,60,'v']]);
mPm(1620,250,36,36,'p');mPm(2170,250,36,36,'p');mPm(1620,460,36,36,'p');mPm(2170,460,36,36,'p');mCm(2090,290,['ck']);mCm(1650,330,['k']);mPm(1860,230,150,12,'l');
/* azoteas elevadas con escaleras */
addP(900,640,200,90,40,'wood');addR(780,650,120,70,'x',0,40,true);addR(1100,650,120,70,'X',0,40,true);mPm(920,650,160,12,'l');
addP(280,640,160,90,40,'wood');addR(160,650,120,70,'x',0,40,true);mPm(300,650,120,12,'l');
/* casas del sur-oeste/centro y fuente central (autosimétrica) */
bldm(520,640,150,130,120,2,{n:[[45,60,'d']],s:[[45,60,'v']],w:[[35,60,'d']],e:[[35,60,'v']],f:'w'});
bldm(1500,660,160,130,120,0,{n:[[50,60,'v']],s:[[50,60,'d']],w:[[35,60,'d']],e:[[35,60,'d']],f:'t'});
mPm(1150,800,100,100,'p');
/* callejones con puerta, puestos y carros */
wallm(620,350,70,false,100,3,[[10,50,'d']]);wallm(1100,350,70,false,100,3,[[10,50,'d']]);wallm(1440,350,100,false,100,3,[[20,60,'d']]);
mCm(360,350,['k']);mCm(560,350,['c']);mCm(850,350,['ck']);mCm(1000,570,['cc']);mCm(1300,570,['k']);mCm(90,560,['c']);mCm(2300,420,['k']);mBm(130,360,2);mBm(1470,580,2);mCm(740,580,['kc']);mCm(1040,740,['c']);
awn(170,340,150);awn(400,340,180);awn(660,340,150);awn(890,340,190);awn(1160,340,260);awn(170,550,190);awn(440,550,140);awn(940,550,140);
scatter(16,7,[{x:1900,y:380,r:80},{x:500,y:1320,r:80}]);
tidy();
return{PLAT,RAMPS,TUN:[],PLAZ:[[20,20,360,150],[2020,1530,360,150],[1550,200,700,350],[150,1150,700,350]],LANES:[],AWN,
sites:[{n:'A',x:1900,y:380,r:80},{n:'B',x:500,y:1320,r:80}],spawn:{CT:[60,60],T:[2230,1590]},theme:'bazar',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}
function MAP_FABRICA(){outer();const K=mk(),{PLAT,RAMPS,AWN,awn,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy,scatter}=K;baseWalls(K);
/* naves grandes con pasarelas elevadas */
bldm(170,260,420,300,150,3,{n:[[60,60,'u'],[200,60,'u'],[320,60,'u']],s:[[60,80,'d'],[250,80,'d']],e:[[100,80,'d'],[200,60,'v']],w:[[100,80,'d']],iv:[[430,400,140,[[20,70,'d']]]],f:'t'});
addP(190,280,200,80,40,'wood');addR(200,360,70,120,'Y',0,40,true);mPm(190,290,180,12,'l');
bldm(700,190,520,330,160,3,{n:[[60,60,'u'],[200,60,'u'],[340,60,'u'],[420,60,'u']],s:[[100,80,'d'],[330,80,'d']],w:[[120,80,'d']],e:[[120,80,'d'],[200,60,'v']],f:'t'});
addP(720,210,480,70,40,'wood');addR(740,280,80,120,'Y',0,40,true);addR(1100,280,80,120,'Y',0,40,true);mPm(740,220,440,12,'l');
mPm(900,420,50,50,'p');mPm(1000,420,50,50,'p');mPm(850,350,50,12,'l');mPm(1050,350,100,12,'l');
/* plataforma elevada del sitio A con sala de control */
addP(1700,190,500,260,40);addR(1580,300,120,90,'x',0,40);addR(1800,450,100,120,'Y',0,40);addR(2090,450,100,120,'Y',0,40);
mPm(1700,190,500,14,'l');mPm(1760,260,70,70,'p');mPm(2000,240,12,100,'l');mPm(1900,430,100,12,'l');mCm(2100,370,['ck']);
bldm(2080,210,100,100,100,2,{w:[[30,60,'d']],s:[[30,60,'v']],n:[[30,60,'v']],e:[[30,60,'v']],f:'t',b:40,nofoot:true});
/* depósitos, camiones de carga y vagones */
mPm(1300,230,70,70,'p');mPm(1420,230,70,70,'p');mPm(1300,350,70,70,'p');mPm(1420,350,70,70,'p');mPm(1250,320,200,12,'l');
nrow(250,610,[3]);nrow(250,700,[2,-120,1]);mPm(620,620,130,55,'v');mPm(780,720,130,55,'v');
bldm(900,600,260,170,130,2,{n:[[60,60,'v'],[160,60,'v']],s:[[90,80,'d']],w:[[45,80,'d']],e:[[45,80,'d']],f:'w'});
bldm(1350,620,200,150,130,0,{n:[[40,60,'d']],s:[[40,60,'v'],[110,60,'v']],w:[[35,60,'v']],e:[[35,60,'d']],f:'t'});
bldm(1650,600,150,130,120,3,{n:[[45,60,'d']],s:[[45,60,'v']],w:[[35,60,'d']],e:[[35,60,'v']],f:'w'});
/* foso central elevado (autosimétrico) */
PLAT.push([1100,780,200,140,30]);addR(1000,800,100,100,'x',0,30);mPm(1130,800,140,12,'l');
/* vallas con puerta, cajas y barriles */
wallm(620,20,150,false,100,3,[[40,70,'d']]);wallm(1500,20,150,false,100,3,[[40,70,'d'],[120,26,'v']]);wallm(2250,560,130,true,100,3,[[20,70,'d']]);
mCm(450,215,['c']);mCm(1120,50,['ck']);mCm(100,400,['k']);mBm(600,610,2);mBm(1650,500,2);mCm(2300,300,['c']);mCm(900,540,['cc']);mCm(1220,560,['k']);mCm(60,600,['kc']);
awn(900,770,260);awn(170,560,420);
scatter(18,5,[{x:1950,y:320,r:80},{x:450,y:1380,r:80}]);
tidy();
return{PLAT,RAMPS,TUN:[],PLAZ:[[20,20,360,150],[2020,1530,360,150]],LANES:[[20,590,2380,590],[20,1110,2380,1110]],AWN,
sites:[{n:'A',x:1950,y:320,r:80},{n:'B',x:450,y:1380,r:80}],spawn:{CT:[60,60],T:[2230,1590]},theme:'fabrica',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}
function MAP_VILLA(){outer();const K=mk(),{PLAT,RAMPS,AWN,awn,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy,scatter}=K;baseWalls(K);
/* mansión central (autosimétrica) con dos entreplantas */
bld(900,650,600,400,150,1,{n:[[40,60,'u'],[130,60,'u'],[250,100,'d'],[390,60,'u'],[480,60,'u']],s:[[40,60,'u'],[130,60,'u'],[250,100,'d'],[390,60,'u'],[480,60,'u']],w:[[60,60,'v'],[170,80,'d'],[280,60,'v']],e:[[60,60,'v'],[170,80,'d'],[280,60,'v']],
iv:[[1090,670,360,[[140,80,'d']]],[1290,670,360,[[140,80,'d']]]],f:'w'});
PLAT.push([920,670,140,120,40,'wood'],[1340,910,140,120,40,'wood']);addR(930,790,70,120,'Y',0,40,true);
/* invernaderos (sitios): salas acristaladas con ventanas bajas por todas partes */
bldm(1800,200,360,220,110,0,{n:[[40,60,'v'],[130,60,'v'],[220,60,'v'],[290,40,'v']],s:[[40,60,'v'],[140,80,'d'],[250,60,'v']],w:[[80,80,'d']],e:[[80,80,'d']],f:'w'});
/* casas de jardín, garaje y cabaña */
bldm(450,200,220,160,120,1,{n:[[50,60,'v'],[130,60,'v']],s:[[80,60,'d']],w:[[50,60,'d']],e:[[50,60,'v']],f:'t'});
bldm(170,420,200,150,120,2,{n:[[70,60,'d']],s:[[70,60,'v']],e:[[45,60,'d']],w:[[45,60,'v']],f:'w'});
bldm(1050,200,260,150,130,3,{n:[[50,60,'v'],[150,60,'v']],s:[[100,60,'d']],w:[[45,60,'d']],e:[[45,60,'d']],f:'w'});
bldm(1450,400,180,130,110,0,{n:[[55,60,'d']],s:[[55,60,'v']],w:[[35,60,'v']],e:[[35,60,'d']],f:'t'});
bldm(520,430,260,140,120,1,{n:[[40,60,'v'],[140,60,'v']],s:[[100,60,'d']],w:[[40,60,'d']],e:[[40,60,'d']],f:'t'});
/* setos: laberinto bajo del jardín (30 px) con pasos */
nrow(800,420,[2,-90,2],'h',100,24);nrow(780,520,[1,-100,3],'h',100,24);ncol(1330,230,[1,-70,2],'h',24,100);ncol(1400,430,[2],'h',24,100);nrow(250,640,[2,-90,2],'h',100,24);nrow(1560,620,[2,-90,2],'h',100,24);
nrow(300,100,[2,-100,3],'h',100,24);nrow(1250,100,[3,-100,2],'h',100,24);nrow(700,640,[2,-80,1],'h',100,24);
/* fuentes, estatuas, bancos y verjas con puerta */
mPm(1150,420,70,70,'p');mPm(860,60,50,50,'p');mPm(2000,560,50,50,'p');mPm(450,640,40,40,'p');
wallm(1700,540,300,true,100,3,[[100,80,'d']]);wallm(100,600,200,true,100,3,[[60,70,'d']]);wallm(2300,700,130,true,100,3,[[30,70,'d']]);
mCm(1650,40,['ck']);mCm(40,350,['c']);mCm(300,590,['k']);mCm(1000,560,['cc']);mCm(2300,460,['k']);mBm(1560,545,2);mCm(2100,600,['c']);mCm(700,320,['k']);mPm(1700,120,100,12,'l');
scatter(18,9,[{x:1980,y:310,r:80},{x:420,y:1390,r:80}]);
tidy();
return{PLAT,RAMPS,TUN:[],PLAZ:[[20,20,360,150],[2020,1530,360,150],[900,650,600,400]],LANES:[],AWN,
sites:[{n:'A',x:1980,y:310,r:80},{n:'B',x:420,y:1390,r:80}],spawn:{CT:[60,60],T:[2230,1590]},theme:'villa',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}
function MAP_NIEVE(){outer();const K=mk(),{PLAT,RAMPS,AWN,awn,bldm,wallm,mPm,mCm,mBm,addP,addR,nrow,ncol,tidy,scatter}=K;baseWalls(K);
/* dos trenes paralelos con pasos entre vagones y andenes elevados */
nrow(300,740,[3,-70,2],'n',160,45);nrow(1250,740,[2,-70,2],'n',160,45);
addP(200,660,900,60,30);addR(100,665,100,50,'x',0,30);addR(1100,665,100,50,'X',0,30);mPm(300,670,200,12,'l');mPm(700,670,200,12,'l');
/* estación y salas */
bldm(800,200,400,270,140,3,{n:[[50,60,'u'],[150,60,'u'],[250,60,'u'],[330,40,'u']],s:[[60,80,'d'],[260,80,'d']],w:[[70,80,'d']],e:[[70,80,'d']],f:'t'});
addP(820,220,160,70,40,'wood');addR(830,290,70,120,'Y',0,40,true);
/* almacén de carga (sitio A) con ventanas y dos puertas */
bldm(1750,200,420,260,140,1,{n:[[60,60,'v'],[180,60,'v'],[300,60,'v']],s:[[70,80,'d'],[250,80,'d']],w:[[90,80,'d']],e:[[90,80,'d']],f:'t'});
/* cabañas y refugios */
bldm(170,200,170,140,120,2,{n:[[50,60,'v']],s:[[50,60,'d']],e:[[40,60,'d']],w:[[40,60,'v']],f:'w'});
bldm(420,200,200,150,120,0,{n:[[60,60,'v']],s:[[70,60,'d']],w:[[45,60,'d']],e:[[45,60,'v']],f:'w'});
bldm(1350,200,220,150,120,2,{n:[[60,60,'v']],s:[[70,60,'d']],w:[[45,60,'v']],e:[[45,60,'d']],f:'t'});
bldm(170,440,200,130,120,3,{n:[[70,60,'d']],s:[[70,60,'v']],e:[[35,60,'d']],w:[[35,60,'v']],f:'t'});
bldm(560,440,220,140,120,1,{n:[[50,60,'v'],[130,60,'v']],s:[[80,60,'d']],w:[[40,60,'d']],e:[[40,60,'d']],f:'w'});
bldm(1450,440,200,130,110,0,{n:[[60,60,'d']],s:[[60,60,'v']],w:[[35,60,'v']],e:[[35,60,'d']],f:'w'});
bldm(1850,520,200,120,110,2,{n:[[50,60,'v']],s:[[50,60,'d']],w:[[30,60,'d']],e:[[30,60,'v']],f:'t'});
/* montones de nieve (bajos), cajas de carga y barriles */
nrow(900,500,[2,-100,2],'h',100,24);nrow(300,610,[2,-120,2],'h',100,24);ncol(2260,400,[2],'h',24,100);nrow(1250,500,[1,-100,2],'h',100,24);ncol(700,300,[1],'h',24,100);
mPm(1400,630,110,45,'n');mPm(880,625,110,45,'n');mPm(660,560,45,45,'k');mPm(2200,600,110,45,'n');
wallm(1100,560,150,true,100,3,[[40,70,'d']]);wallm(620,170,150,false,100,3,[[40,70,'d']]);wallm(1700,20,150,false,100,3,[[40,70,'d'],[120,26,'v']]);
mCm(100,540,['c']);mCm(1000,100,['ck']);mCm(1500,120,['k']);mBm(750,590,2);mCm(2300,300,['k']);mCm(40,330,['c']);
awn(800,470,400);awn(1750,460,420);
scatter(18,3,[{x:1960,y:340,r:80},{x:440,y:1360,r:80}]);
tidy();
return{PLAT,RAMPS,TUN:[],PLAZ:[[20,20,360,150],[2020,1530,360,150]],LANES:[[20,770,2380,770],[20,930,2380,930]],AWN,
sites:[{n:'A',x:1960,y:340,r:80},{n:'B',x:440,y:1360,r:80}],spawn:{CT:[60,60],T:[2230,1590]},theme:'nieve',bases:{CT:[20,20,360,150],T:[2020,1530,360,150]}}}

/* ===== ambientación de cada mapa ===== */
const MAPS=[{n:'Plaza Vieja',d:'Ciudad mediterránea de calles anchas, túneles y plaza central. Sitios elevados al noreste y suroeste.',e:'🏛️'},
{n:'Puerto',d:'Muelle con patios de contenedores y naves. Los sitios están sobre la cubierta de dos barcos: se sube por pasarelas.',e:'⚓'},
{n:'Bazar',d:'Zoco de callejones estrechos, casitas, azoteas con escaleras y dos patios amurallados como sitios.',e:'🏜️'},
{n:'Fábrica',d:'Complejo industrial con naves de pasarelas elevadas, depósitos y plataformas de carga.',e:'🏭'},
{n:'Villa',d:'Jardines con setos bajos, una gran mansión central con entreplantas e invernaderos como sitios.',e:'🌿'},
{n:'Estación nevada',d:'Estación de tren bajo la nieve: dos trenes con andenes elevados, cabañas y almacenes de carga.',e:'❄️'}];
const THEMES={
plaza:{},
puerto:{fogc:0x9fb0bd,fogn:24,fogf:100,sky:['#46607a','#7f9bb3','#aebfcc','#c9d2d8','#b7c4cd','#b7c4cd'],hemi:[0xbfd0e0,0x6a7480,.8],sun:[0xffe2c0,.75],ground:'#4a5258',paver:'#8a9096',fac:['#efe6d4','#e0a890','#b3bcc4','#d2d9de'],bar:['#a33a2a','#2f5d8a','#c9a227'],cont:['#8f3a2e','#c25a3f','#74281f','#5a1e18']},
bazar:{fogc:0xe3c79a,fogn:30,fogf:110,sky:['#3f86c8','#7fb3dd','#f0d9a8','#f3dfae','#e3c79a','#e3c79a'],hemi:[0xfff0cf,0xc9a064,.95],sun:[0xffd9a0,1],ground:'#c4a574',paver:'#d1b98c',fac:['#ffe6bd','#f2b98c','#e3b784','#ecd0a6'],bar:['#8a3b2a','#2e6f6a','#b8862e'],cont:['#8a6a3a','#a8844a','#7a5a2e','#5c4222']},
fabrica:{fogc:0x8f9a8c,fogn:24,fogf:100,sky:['#3d4a44','#6d7c74','#9aa89d','#b3bdb0','#a0ab9f','#a0ab9f'],hemi:[0xb8c8b8,0x5a5f58,.72],sun:[0xe8f0d0,.7],ground:'#4b4f4d',paver:'#74786f',fac:['#c4c8c4','#b5a690','#9aa19b','#a6b2b6'],bar:['#c9a21f','#7a2d2d','#3d5f7a'],cont:['#7a8a96','#566470','#3e4a54','#2e3841']},
villa:{fogc:0xcfe0c0,fogn:32,fogf:115,sky:['#2f78c8','#6fb0e6','#bfe0f0','#e4efe0','#cfe0c0','#cfe0c0'],hemi:[0xdff0ff,0x7a9a58,.92],sun:[0xfff6dc,1],ground:'#5d8a45',paver:'#c9c1ac',fac:['#f4ecd6','#ead6b4','#d3c6ab','#dde3e4'],bar:['#7a4a2a','#4d6b3a','#8a8f6a'],cont:['#6a7a5a','#8a9a7a','#566a48','#3e5234'],hedge:0x3f7a35},
nieve:{fogc:0xdde6ee,fogn:20,fogf:92,sky:['#6f93b8','#a7c3dc','#dbe7f1','#eef3f7','#dde6ee','#dde6ee'],hemi:[0xeaf3ff,0xcfd9e3,1],sun:[0xf4f8ff,.85],ground:'#e2e9ee',paver:'#c8d1d8',fac:['#d9c7aa','#b87a60','#9aa0a6','#dde2e6'],bar:['#3a5f8a','#a33b30','#2e6a4a'],cont:['#3a5f8a','#a33b30','#6a7a86','#2a3a4a'],hedge:0xe9f0f5}};
const MAP_ID=(()=>{try{let v;const n=/^ob_map:(\d+)$/.exec(window.name);if(n)v=+n[1];else v=+localStorage.getItem('ob_map');return v>=0&&v<MAPS.length?v:0}catch(e){return 0}})();
const MAPFNS=[MAP_PLAZA,MAP_PUERTO,MAP_BAZAR,MAP_FABRICA,MAP_VILLA,MAP_NIEVE];
const MD=MAPFNS[MAP_ID]();
const {PLAT,RAMPS,TUN,PLAZ,LANES,AWN,sites,spawn}=MD;
const THEME=THEMES[MD.theme]||{};
function gh(x,y){let h=0;for(const p of PLAT)if(x>=p[0]&&x<=p[0]+p[2]&&y>=p[1]&&y<=p[1]+p[3])h=Math.max(h,p[4]);for(const r of RAMPS)if(x>=r[0]&&x<=r[0]+r[2]&&y>=r[1]&&y<=r[1]+r[3]){const d=r[4],t=d=='x'?(x-r[0])/r[2]:d=='X'?1-(x-r[0])/r[2]:d=='y'?(y-r[1])/r[3]:1-(y-r[1])/r[3];h=Math.max(h,r[5]+(r[6]-r[5])*t)}return h}
const HT={c:30,l:26,k:46,o:30,v:50,p:88,n:58,h:30},ZM={pies:.5,pecho:1,cabeza:3.5};
walls.forEach(w=>{w.base=gh(w[0]+w[2]/2,w[1]+w[3]/2);w.hh=w.base+(w[4]=='B'||w[4]=='V'?w[5]:HT[w[4]]||88);if(w[4]=='V'){w.win=[w[7],w[8]];w.nc=!!w[9]}});
/* salto bajo, como en el juego real: ~22 px (1,1 u) de altura y ~0,5 s en el aire */
const JV=202,JG=640,STEP=7,REACH=34;
/* altura que bloquea cada obstáculo (en ventanas, el alféizar; los muros altos nunca se superan) */
const topZ=w=>w[4]=='V'?w.base+w.win[0]:w[4]=='B'&&w[5]>=70?1e9:w.hh;
function near(x,y,r,f){const gx0=Math.max(0,(x-r)/50|0),gx1=Math.min(WGW-1,(x+r)/50|0),gy0=Math.max(0,(y-r)/50|0),gy1=Math.min(WGH-1,(y+r)/50|0);for(let gy=gy0;gy<=gy1;gy++)for(let gx=gx0;gx<=gx1;gx++){const l=WG[gy*WGW+gx];if(l)for(const w of l){if(w.nc)continue;if(w[4]=='o'||w[4]=='p'){if(Math.hypot(x-w[0]-w[2]/2,y-w[1]-w[3]/2)<w[2]/2+r)f(w)}else{const dx=Math.max(w[0]-x,0,x-w[0]-w[2]),dy=Math.max(w[1]-y,0,y-w[1]-w[3]);if(dx*dx+dy*dy<r*r)f(w)}}}}
const floorZ=(x,y,z)=>{let g=gh(x,y);near(x,y,11,w=>{const t=topZ(w);if(t<=z+STEP&&t>g)g=t});return g};
const blockedAt=(x,y,z)=>{let b=gh(x,y)>z+STEP;near(x,y,11,w=>{if(topZ(w)>z+STEP)b=true});return b};
function climb(u,dx,dy){const n=Math.hypot(dx,dy);if(!n||!(u.jz>2||u.vz>0))return;const x=u.x+dx/n*18,y=u.y+dy/n*18;if(x<20||y<20||x>W-20||y>H-20)return;let t=gh(x,y);near(x,y,11,w=>t=Math.max(t,topZ(w)));if(t<=u.fz+STEP||t>u.fz+REACH||blockedAt(x,y,t))return;u.cl={t:0,x0:u.x,y0:u.y,z0:u.fz,x1:x,y1:y,z1:t};u.vz=0;sfx('jump',u,400)}
function vert(u,dt){if(u.cl){const c=u.cl;c.t=Math.min(1,c.t+dt/.32);const a=Math.min(1,c.t/.65),b=Math.max(0,(c.t-.45)/.55);u.fz=c.z0+(c.z1-c.z0)*a;u.x=c.x0+(c.x1-c.x0)*b;u.y=c.y0+(c.y1-c.y0)*b;u.gz=u.fz;u.jz=0;if(c.t>=1)u.cl=null;return}
const g=u.human?floorZ(u.x,u.y,u.fz==null?gh(u.x,u.y):u.fz):gh(u.x,u.y);if(u.fz==null){u.fz=g;u.vz=0}
if(u.vz>0||u.fz>g+.01){u.vz=(u.vz||0)-JG*dt;u.fz+=u.vz*dt;if(u.vz<=0&&u.fz-g<=3){u.fz=g;u.vz=0}else if(u.fz<=g){u.fz=g;u.vz=0}}else{u.fz=g;u.vz=0}
u.gz=u.fz;u.jz=u.fz-g}
const WP={pistola:{n:'Pistola',p:0,d:24,rate:.32,mag:12,res:36,sp:.04,rng:520,mv:1,len:.6,dsc:'Inicial'},smg:{n:'Subfusil',p:1200,d:17,rate:.07,mag:30,res:90,sp:.1,rng:420,mv:1.05,len:.9,dsc:'Cadencia alta'},esco:{n:'Escopeta',p:1100,d:14,pel:6,rate:.8,mag:8,res:32,sp:.14,rng:260,mv:.98,len:1.1,dsc:'Letal de cerca'},rifle:{n:'Rifle de asalto',p:2700,d:30,rate:.1,mag:30,res:90,sp:.05,rng:700,mv:.92,len:1.2,dsc:'Potente y preciso'},sniper:{n:'Francotirador',p:4750,d:105,rate:1.3,mag:5,res:20,sp:.005,rng:1100,mv:.8,len:1.5,dsc:'Un tiro, gran daño'},knife:{n:'Cuchillo',p:0,d:70,rate:.55,mag:1,res:0,sp:0,rng:30,mv:1.15,len:.5,melee:true,dsc:'Cuerpo a cuerpo'}};
$('wt').innerHTML='<tr><th>Arma</th><th>Precio</th><th>Daño</th><th>Disp/s</th><th>Cargador</th><th>Alcance</th></tr>'+Object.values(WP).filter(w=>!w.melee).map(w=>`<tr><td>${w.n}</td><td>$${w.p}</td><td>${w.d}${w.pel?'×'+w.pel:''}</td><td>${(1/w.rate).toFixed(1)}</td><td>${w.mag}/${w.res}</td><td>${w.rng}</td></tr>`).join('');
const WGW=Math.ceil(W/50),WGH=Math.ceil(H/50),WG=new Array(WGW*WGH);
walls.forEach(w=>{for(let gy=w[1]/50|0;gy<=Math.min(WGH-1,(w[1]+w[3])/50|0);gy++)for(let gx=w[0]/50|0;gx<=Math.min(WGW-1,(w[0]+w[2])/50|0);gx++)(WG[gy*WGW+gx]||(WG[gy*WGW+gx]=[])).push(w)});
const wallAt=(x,y)=>{if(x<0||y<0||x>=W||y>=H)return undefined;const l=WG[(y/50|0)*WGW+(x/50|0)];if(!l)return undefined;for(const w of l)if(x>w[0]&&x<w[0]+w[2]&&y>w[1]&&y<w[1]+w[3]){if((w[4]=='o'||w[4]=='p')&&Math.hypot(x-w[0]-w[2]/2,y-w[1]-w[3]/2)>w[2]/2)continue;return w}};
const solid=(x,y)=>!!wallAt(x,y);
const hitW=(x,y,r)=>{const gx0=Math.max(0,(x-r)/50|0),gx1=Math.min(WGW-1,(x+r)/50|0),gy0=Math.max(0,(y-r)/50|0),gy1=Math.min(WGH-1,(y+r)/50|0);for(let gy=gy0;gy<=gy1;gy++)for(let gx=gx0;gx<=gx1;gx++){const l=WG[gy*WGW+gx];if(l)for(const w of l){if(w.nc)continue;if(w[4]=='o'||w[4]=='p'){const q=w[2]/2+r;if(Math.hypot(x-w[0]-w[2]/2,y-w[1]-w[3]/2)<q)return true;continue}const dx=Math.max(w[0]-x,0,x-w[0]-w[2]),dy=Math.max(w[1]-y,0,y-w[1]-w[3]);if(dx*dx+dy*dy<r*r)return true}}return false};
const inSite=u=>sites.some(s=>Math.hypot(u.x-s.x,u.y-s.y)<s.r);
const angd=(a,b)=>{let d=b-a;while(d>Math.PI)d-=2*Math.PI;while(d<-Math.PI)d+=2*Math.PI;return d};
const turn=(a,b,m)=>{const d=angd(a,b);return Math.abs(d)<m?b:a+Math.sign(d)*m};
const blk=new Uint8Array(GW*GH),gz0=new Float32Array(GW*GH);for(let i=0;i<blk.length;i++){const cx=(i%GW+.5)*CS,cy=((i/GW|0)+.5)*CS;blk[i]=hitW(cx,cy,14)?1:0;gz0[i]=gh(cx,cy)}
const fields={};
function field(tx,ty){const k=(tx/CS|0)+','+(ty/CS|0);if(fields[k])return fields[k];const d=new Int16Array(GW*GH).fill(-1),q=[(ty/CS|0)*GW+(tx/CS|0)];d[q[0]]=0;
for(let h=0;h<q.length;h++){const c=q[h],cx=c%GW,cy=c/GW|0;for(const[dx,dy]of[[1,0],[-1,0],[0,1],[0,-1]]){const nx=cx+dx,ny=cy+dy;if(nx<0||ny<0||nx>=GW||ny>=GH)continue;const n=ny*GW+nx;if(d[n]<0&&!blk[n]&&Math.abs(gz0[n]-gz0[c])<=9){d[n]=d[c]+1;q.push(n)}}}return fields[k]=d}
function follow(b,tx,ty){const d=field(tx,ty),cx=b.x/CS|0,cy=b.y/CS|0,c0=cy*GW+cx;let best=null,bv=1e9;for(let dx=-1;dx<=1;dx++)for(let dy=-1;dy<=1;dy++){const nx=cx+dx,ny=cy+dy;if(nx<0||ny<0||nx>=GW||ny>=GH)continue;const n=ny*GW+nx;if(Math.abs(gz0[n]-gz0[c0])>9)continue;const v=d[n];if(v>=0&&v<bv){bv=v;best=[nx,ny]}}return best?Math.atan2((best[1]+.5)*CS-b.y,(best[0]+.5)*CS-b.x):null}
function los(a,b){const n=Math.hypot(b.x-a.x,b.y-a.y)/10|0,ea=(a.gz||0)+(a.cr?21:32),eb=(b.gz||0)+(b.cr?21:32);for(let i=1;i<n;i++){const x=a.x+(b.x-a.x)*i/n,y=a.y+(b.y-a.y)*i/n,z=ea+(eb-ea)*i/n;if(z<gh(x,y))return false;const w=wallAt(x,y);if(w&&z<=w.hh&&!(w.win&&z>=w.base+w.win[0]&&z<=w.base+w.win[1]))return false;if(G&&G.sm&&G.sm.some(m=>Math.hypot(m.x-x,m.y-y)<55))return false}return true}

/* ===== 3D ===== */
let R,sc,cam,vm,guns={},sun,sky,bombM,dropM,ready=false,sunS,clouds,dust,fLight,holeTex,pGeo,pMat;
const trm=()=>new THREE.LineBasicMaterial({color:0xffe08a});
const TX={fac:[],bar:[]},TCc={};
const cvs=(w,h)=>{const c=document.createElement('canvas');c.width=w;c.height=h;return c};
const ST=c=>{const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.anisotropy=8;t.encoding=THREE.sRGBEncoding;return t};
function TC(t,rx,ry){const k=t.uuid+'|'+rx+'|'+ry;if(TCc[k])return TCc[k];const c=t.clone();c.needsUpdate=true;c.repeat.set(rx,ry);c.bm=t.bm;return TCc[k]=c}
const lin=c=>new THREE.Color(c).convertSRGBToLinear();
const Lm=o=>{o=Object.assign({roughness:.88,metalness:0,envMapIntensity:.5},o);if(o.map&&o.map.bm){o.bumpMap=o.map.bm;o.bumpScale=.04}if(o.color!=null)o.color=lin(o.color);if(o.emissive!=null)o.emissive=lin(o.emissive);return new THREE.MeshStandardMaterial(o)};
const PB=(r,m)=>({roughness:r,metalness:m});
/* ===== cielo procedural ===== */
function skyMat(env){const S3=c=>lin(c),th=MD.theme,cov={puerto:.72,fabrica:.78,nieve:.66,bazar:.22,villa:.4}[th]??.45,sk=THEME.sky||['#2b63ad','#5f9ad6','#a9cdea'];
return new THREE.ShaderMaterial({side:THREE.BackSide,depthWrite:false,fog:false,uniforms:{t:{value:0},env:{value:env},cov:{value:cov},top:{value:S3(sk[0])},mid:{value:S3(sk[1])},hor:{value:S3(THEME.fogc||0xd9cdb4)},gnd:{value:S3(THEME.ground||'#585a5e')},sc:{value:S3((THEME.sun||[0xfff0d6])[0])},sd:{value:new THREE.Vector3(26,32,16).normalize()}},
vertexShader:'varying vec3 d;void main(){d=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
fragmentShader:`uniform float t,env,cov;uniform vec3 top,mid,hor,gnd,sc,sd;varying vec3 d;
float h(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453);}
float n(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(h(i),h(i+vec2(1,0)),f.x),mix(h(i+vec2(0,1)),h(i+1.),f.x),f.y);}
float fbm(vec2 p){float v=0.,a=.5;for(int i=0;i<5;i++){v+=a*n(p);p=p*2.03+7.1;a*=.5;}return v;}
void main(){vec3 v=normalize(d);float y=max(v.y,0.),s=max(dot(v,sd),0.);
vec3 c=mix(hor,mid,smoothstep(0.,.22,y));c=mix(c,top,smoothstep(.2,.8,y));
c+=sc*(pow(s,8.)*.18+pow(s,90.)*.45);
vec2 p=v.xz/(y+.16)*1.3+vec2(t*.008,t*.003);float f=fbm(p),k=smoothstep(1.-cov*.85,1.2-cov*.6,f)*smoothstep(.02,.2,y);
vec3 cl=mix(vec3(.95),mid*.8+.12,smoothstep(.45,.85,fbm(p*1.7+3.)))+sc*pow(s,6.)*.35;
c=mix(c,cl,k*.92);c+=sc*smoothstep(.9993,.9997,s)*12.*(1.-k);
if(env>.5&&v.y<0.)c=mix(hor,gnd,smoothstep(0.,.25,-v.y));
gl_FragColor=vec4(c,1.);
#include <encodings_fragment>
}`})}
/* sol que sigue al jugador, ajustado a la rejilla de texels para que las sombras no tiemblen */
function sunAt(x,y,z){const d=new THREE.Vector3(26,32,16),n=d.clone().normalize(),r=new THREE.Vector3(0,1,0).cross(n).normalize(),u=n.clone().cross(r),p=new THREE.Vector3(x,y,z),tx=56/sun.shadow.mapSize.x,a=p.dot(r),b=p.dot(u);
p.addScaledVector(r,Math.round(a/tx)*tx-a).addScaledVector(u,Math.round(b/tx)*tx-b);sun.target.position.copy(p);sun.position.copy(p).add(d);sky.material.uniforms.t.value=performance.now()/1000}
const M=(c,o)=>Lm(Object.assign({color:c},o||{}));
const GC={};
let LP=false,RND=false;
function rbox(w,h,d){if(!RND)return gc('b'+[w,h,d],()=>new THREE.BoxGeometry(w,h,d));const k=[w,h,d].join();if(GC[k])return GC[k];const mn=Math.min(w,h,d);if(mn<.03)return GC[k]=new THREE.BoxGeometry(w,h,d);
const r=Math.min(mn*.34,.06),g=new THREE.BoxGeometry(w,h,d,5,5,5),p=g.attributes.position,nr=g.attributes.normal,v=new THREE.Vector3(),c=new THREE.Vector3(),H=[w/2,h/2,d/2];
for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i);['x','y','z'].forEach((a,j)=>{const n=Math.round((v[a]/H[j]+1)*2.5),m=H[j];v[a]=[-m,-m+r*.4,-m+r,m-r,m-r*.4,m][n];c[a]=Math.max(-m+r,Math.min(m-r,v[a]))});
v.sub(c).normalize();nr.setXYZ(i,v.x,v.y,v.z);v.multiplyScalar(r).add(c);p.setXYZ(i,v.x,v.y,v.z)}return GC[k]=g}
function msh(g,mat,par,x,y,z,sh){const m=new THREE.Mesh(g,mat);m.position.set(x,y,z);if(sh){m.castShadow=true;m.receiveShadow=true}par.add(m);return m}
const gc=(k,f)=>{if(LP)k='L'+k;return GC[k]||(GC[k]=f())};
function cyl(r1,r2,h,mat,par,x,y,z,ax,sh){const m=msh(gc('c'+[r1,r2,h],()=>new THREE.CylinderGeometry(r1,r2,h,LP?7:16)),mat,par,x,y,z,sh);if(ax=='z')m.rotation.x=Math.PI/2;if(ax=='x')m.rotation.z=Math.PI/2;return m}
function ball(rx,ry,rz,mat,par,x,y,z,sh){const m=msh(gc('s',()=>new THREE.SphereGeometry(1,LP?8:18,LP?6:14)),mat,par,x,y,z,sh);m.scale.set(rx,ry,rz);return m}
function lathe(pts,mat,par,x,y,z,sh){return msh(gc('l'+pts,()=>new THREE.LatheGeometry(pts.map(p=>new THREE.Vector2(p[0],p[1])),LP?8:18)),mat,par,x,y,z,sh)}
function limb(a,b,l,mat,par,x,y,z,sh){const h=l/2;return lathe([[0,-h-b*.6],[b*.8,-h-b*.3],[b,-h],[(a+b)*.55,0],[a*1.08,h*.5],[a,h],[a*.75,h+a*.35],[0,h+a*.55]],mat,par,x,y,z,sh)}
function arm(p,q,mat,par){const a=new THREE.Vector3(...p),d=new THREE.Vector3(...q).sub(a),l=d.length(),m=limb(.062,.04,l,mat,par,0,0,0);m.position.copy(a).addScaledVector(d,.5);m.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),d.normalize())}
function box(w,h,d,x,y,z,mat,par,sh){const m=new THREE.Mesh(rbox(w,h,d),mat);m.position.set(x,y,z);if(sh){m.castShadow=true;m.receiveShadow=true}par.add(m);return m}
function ltex(t){const c=cvs(128,128),x=c.getContext('2d');x.font='bold 100px system-ui';x.textAlign='center';x.fillStyle='#f5a524';x.fillText(t,64,100);const q=new THREE.CanvasTexture(c);q.encoding=THREE.sRGBEncoding;return q}
function texConcrete(){const c=cvs(256,256),x=c.getContext('2d'),g=x.createLinearGradient(0,0,0,256);g.addColorStop(0,'#c1beb6');g.addColorStop(1,'#b3b0a8');x.fillStyle=g;x.fillRect(0,0,256,256);x.strokeStyle='#8f8c85';x.lineWidth=3;x.strokeRect(1.5,1.5,253,253);x.strokeStyle='rgba(255,255,255,.28)';x.lineWidth=1;x.strokeRect(5,5,246,246);[[40,40],[216,40],[40,216],[216,216]].forEach(p=>{x.fillStyle='#8a877f';x.beginPath();x.arc(p[0],p[1],3,0,7);x.fill()});return c}
function texWood(){const c=cvs(256,256),x=c.getContext('2d');x.fillStyle='#7a4d26';x.fillRect(0,0,256,256);const cl=['#a8723c','#9c6a37','#b07a42','#a06d39'];for(let i=0;i<4;i++){x.fillStyle=cl[i];x.fillRect(16,16+i*56,224,54);x.fillStyle='rgba(60,35,15,.2)';for(let k=0;k<5;k++)x.fillRect(16,22+i*56+k*10,224,1.2);x.fillStyle='rgba(40,22,8,.55)';x.fillRect(16,16+i*56+54,224,2)}x.fillStyle='#8a5a2c';x.fillRect(0,0,256,16);x.fillRect(0,240,256,16);x.fillRect(0,0,16,256);x.fillRect(240,0,16,256);x.strokeStyle='#6d441d';x.lineWidth=12;x.beginPath();x.moveTo(16,16);x.lineTo(240,240);x.stroke();x.fillStyle='#454a50';[[8,8],[248,8],[8,248],[248,248]].forEach(p=>{x.beginPath();x.arc(p[0],p[1],7,0,7);x.fill()});return c}
function texCont(){const c=cvs(256,256),x=c.getContext('2d');for(let i=0;i<16;i++){const g=x.createLinearGradient(i*16,0,i*16+16,0);const tc=THEME.cont||['#3f5a44','#5a7a5f','#3a5240','#2f4235'];g.addColorStop(0,tc[0]);g.addColorStop(.5,tc[1]);g.addColorStop(1,tc[2]);x.fillStyle=g;x.fillRect(i*16,0,16,256)}x.fillStyle=(THEME.cont||['','','','#2f4235'])[3];x.fillRect(0,0,256,14);x.fillRect(0,242,256,14);x.fillStyle='rgba(0,0,0,.25)';x.fillRect(126,14,4,228);x.fillStyle='rgba(255,255,255,.12)';x.fillRect(0,14,256,3);return c}
function texBarrel(h){const c=cvs(128,256),x=c.getContext('2d'),g=x.createLinearGradient(0,0,128,0);g.addColorStop(0,'rgba(0,0,0,.35)');g.addColorStop(.35,'rgba(255,255,255,.18)');g.addColorStop(1,'rgba(0,0,0,.35)');x.fillStyle=h;x.fillRect(0,0,128,256);[20,128,236].forEach(y=>{x.fillStyle='rgba(0,0,0,.35)';x.fillRect(0,y-5,128,10);x.fillStyle='rgba(255,255,255,.15)';x.fillRect(0,y-5,128,2)});x.fillStyle=g;x.fillRect(0,0,128,256);return c}
function texPaver(){const c=cvs(256,256),x=c.getContext('2d');x.fillStyle=THEME.paver||'#b9ae98';x.fillRect(0,0,256,256);x.strokeStyle='#8f8672';x.lineWidth=3;for(let i=0;i<=256;i+=128){x.beginPath();x.moveTo(i,0);x.lineTo(i,256);x.stroke();x.beginPath();x.moveTo(0,i);x.lineTo(256,i);x.stroke()}x.fillStyle='rgba(255,255,255,.1)';for(let i=0;i<2;i++)for(let k=0;k<2;k++)x.fillRect(i*128+4,k*128+4,120,6);return c}
function texStripe(){const c=cvs(128,64),x=c.getContext('2d');for(let i=0;i<8;i++){x.fillStyle=i%2?'#efe6d2':'#b53a32';x.fillRect(i*16,0,16,64)}return c}
function texFacade(st,pl){const c=cvs(256,224),x=c.getContext('2d'),cl=[['#dcc9a3','#4f6b4a'],['#c98a5e','#3d4f66'],['#8f8579','#6b4a2a'],['#b4b6b6','#2f3a45']][st];
if(st==2){x.fillStyle='#8f8579';x.fillRect(0,0,256,224);const bh=224/10;for(let r=0;r<10;r++)for(let k=-1;k<5;k++){const v=Math.sin(r*7.1+k*3.3)*.5+.5;x.fillStyle='hsl('+(12+v*6)+','+(42+v*8)+'%,'+(40+v*7)+'%)';x.fillRect(k*64+(r%2)*32+2,r*bh+2,60,bh-4)}}
else if(st==3){x.fillStyle=cl[0];x.fillRect(0,0,256,224);x.strokeStyle='rgba(0,0,0,.25)';x.lineWidth=2;x.strokeRect(1,1,254,222);x.beginPath();x.moveTo(128,0);x.lineTo(128,224);x.stroke()}
else{x.fillStyle=cl[0];x.fillRect(0,0,256,224)}
if(THEME.fac){x.globalCompositeOperation='multiply';x.fillStyle=THEME.fac[st];x.fillRect(0,0,256,224);x.globalCompositeOperation='source-over'}x.fillStyle='rgba(0,0,0,.2)';x.fillRect(0,204,256,20);x.fillStyle='rgba(255,255,255,.2)';x.fillRect(0,0,256,6);
if(pl)return c;const wx=88,wy=52,ww=80,wh=118;x.fillStyle=st==2?'#d8cdb8':'#f1ece0';x.fillRect(wx-8,wy-8,ww+16,wh+16);
const g=x.createLinearGradient(0,wy,0,wy+wh);g.addColorStop(0,'#2a3648');g.addColorStop(1,'#587089');x.fillStyle=g;x.fillRect(wx,wy,ww,wh);
x.fillStyle='#f1ece0';x.fillRect(wx+ww/2-2,wy,4,wh);x.fillRect(wx,wy+wh/2-2,ww,4);
x.fillStyle=cl[1];x.fillRect(wx-34,wy-6,26,wh+12);x.fillRect(wx+ww+8,wy-6,26,wh+12);x.fillStyle='rgba(0,0,0,.25)';for(let i=0;i<8;i++){x.fillRect(wx-34,wy-6+i*(wh+12)/8,26,2);x.fillRect(wx+ww+8,wy-6+i*(wh+12)/8,26,2)}
x.fillStyle='#d8d2c2';x.fillRect(wx-12,wy+wh+8,ww+24,8);return c}
function texAsphalt(){const c=cvs(256,256),x=c.getContext('2d');x.fillStyle=THEME.ground||'#585a5e';x.fillRect(0,0,256,256);x.fillStyle='rgba(255,255,255,.035)';for(let i=0;i<50;i++)x.fillRect(Math.random()*256,Math.random()*256,2,2);x.strokeStyle='rgba(0,0,0,.14)';x.lineWidth=2;x.strokeRect(0,0,256,256);return c}
function texDash(){const c=cvs(64,16),x=c.getContext('2d');x.fillStyle='rgba(226,219,190,.75)';x.fillRect(0,5,36,6);return c}
function texFloorW(){const c=cvs(256,256),x=c.getContext('2d');for(let i=0;i<8;i++){x.fillStyle=['#a47a4a','#9a7243','#ae8250','#a07848'][i%4];x.fillRect(0,i*32,256,32);x.fillStyle='rgba(40,22,8,.5)';x.fillRect(0,i*32+30,256,2);const o=(i%2)*96;x.fillRect(o+60,i*32,2,32);x.fillRect((o+190)%256,i*32,2,32)}return c}
function texFloorT(){const c=cvs(256,256),x=c.getContext('2d');x.fillStyle='#bfb8a8';x.fillRect(0,0,256,256);for(let i=0;i<4;i++)for(let j=0;j<4;j++){x.fillStyle=(i+j)%2?'#c9c2b2':'#b3ab99';x.fillRect(i*64+2,j*64+2,60,60)}return c}
function texSky(){const c=cvs(1024,512),x=c.getContext('2d'),g=x.createLinearGradient(0,0,0,512);[0,.28,.43,.5,.52,1].map((p,i)=>[p,(THEME.sky||['#2b63ad','#5f9ad6','#a9cdea','#e6e2d2','#d9cdb4','#d9cdb4'])[i]]).forEach(a=>g.addColorStop(a[0],a[1]));x.fillStyle=g;x.fillRect(0,0,1024,512);
const sg=x.createRadialGradient(419,94,0,419,94,90);sg.addColorStop(0,'rgba(255,255,240,1)');sg.addColorStop(.12,'rgba(255,244,205,.95)');sg.addColorStop(.35,'rgba(255,230,170,.35)');sg.addColorStop(1,'rgba(255,230,170,0)');x.fillStyle=sg;x.fillRect(0,0,1024,512);
for(let i=0;i<16;i++){const cx=Math.random()*1024,cy=95+Math.random()*115,s=.6+Math.random()*.9;for(let k=0;k<7;k++){const px=cx+(k-3)*28*s+Math.random()*14,py=cy+Math.random()*12-6,r=(28+Math.random()*26)*s,cg=x.createRadialGradient(px,py,0,px,py,r);cg.addColorStop(0,'rgba(255,255,255,.55)');cg.addColorStop(1,'rgba(255,255,255,0)');x.fillStyle=cg;x.beginPath();x.ellipse(px,py,r*1.5,r*.55,0,0,7);x.fill()}}return c}
function texFloor(){const c=cvs(2048,1024),x=c.getContext('2d');x.scale(2048/W,1024/H);x.fillStyle='#585a5e';x.fillRect(0,0,W,H);
for(let i=0;i<14;i++){const px=Math.random()*W,py=Math.random()*H,g=x.createRadialGradient(px,py,0,px,py,26+Math.random()*30);g.addColorStop(0,'rgba(20,20,22,.22)');g.addColorStop(1,'rgba(20,20,22,0)');x.fillStyle=g;x.fillRect(px-70,py-70,140,140)}
x.strokeStyle='rgba(225,218,190,.55)';x.lineWidth=3;x.setLineDash([36,30]);[[20,75,1380,75],[20,395,1380,395],[20,925,1380,925],[75,20,75,980],[485,20,485,980],[915,20,915,980],[1325,20,1325,980]].forEach(l=>{x.beginPath();x.moveTo(l[0],l[1]);x.lineTo(l[2],l[3]);x.stroke()});x.setLineDash([]);
x.fillStyle='#bdb3a2';walls.forEach(w=>{if(w[4]=='B')x.fillRect(w[0]-16,w[1]-16,w[2]+32,w[3]+32)});
const pav=(rx,ry,rw,rh,col,j)=>{x.fillStyle=col;x.fillRect(rx,ry,rw,rh);x.strokeStyle='rgba(60,50,35,.28)';x.lineWidth=1.4;for(let a=rx;a<=rx+rw;a+=j){x.beginPath();x.moveTo(a,ry);x.lineTo(a,ry+rh);x.stroke()}for(let b=ry;b<=ry+rh;b+=j){x.beginPath();x.moveTo(rx,b);x.lineTo(rx+rw,b);x.stroke()}};
pav(540,440,320,220,'#b9a98c',40);pav(20,640,410,140,'#bcae92',35);pav(1100,860,280,120,'#b3a88f',40);
x.fillStyle='rgba(74,163,255,.2)';x.fillRect(20,20,300,110);x.strokeStyle='#4aa3ff';x.lineWidth=4;x.strokeRect(24,24,292,102);
x.fillStyle='rgba(255,107,74,.2)';x.fillRect(1100,860,280,120);x.strokeStyle='#ff6b4a';x.strokeRect(1104,864,272,112);return c}
function siteTex(L){const c=cvs(256,256),x=c.getContext('2d');x.fillStyle='rgba(245,165,36,.18)';x.fillRect(8,8,240,240);x.strokeStyle='#f5a524';x.lineWidth=10;x.strokeRect(12,12,232,232);x.strokeStyle='rgba(255,255,255,.7)';x.lineWidth=3;x.strokeRect(24,24,208,208);
[[12,12],[196,12],[12,196],[196,196]].forEach(p=>{x.fillStyle='#f5a524';x.fillRect(p[0],p[1],48,48);x.fillStyle='rgba(20,20,20,.55)';for(let i=0;i<4;i++)x.fillRect(p[0]+i*12,p[1],6,48)});
x.font='bold 150px system-ui';x.textAlign='center';x.textBaseline='middle';x.lineWidth=8;x.strokeStyle='rgba(0,0,0,.45)';x.strokeText(L,128,136);x.fillStyle='rgba(255,255,255,.92)';x.fillText(L,128,136);return c}
/* ===== guantes, materiales y manos compartidos ===== */
let GLV,GLF,GLK;const GLP={pl:[],cf:[]};
function mats(){if(GLV)return;GLV=M(0x1b1d22,PB(.8,.05));GLF=M(0x1b1d22,PB(.8,.05));GLK=M(0x15171a,PB(.65,0))}
const GST=[{id:'tactico',n:'Táctico',pl:1,cuff:.11,tips:0},{id:'deportivo',n:'Deportivo',pl:0,cuff:.07,tips:0},{id:'motero',n:'Motero',pl:1,cuff:.19,tips:0},{id:'sindedos',n:'Sin dedos',pl:1,cuff:.09,tips:1}];
/* mano enguantada para armas de fuego: palma, 4 dedos con yemas, pulgar y placa de nudillos */
function hand(g,ex,p,n){const x=p[0],y=p[1],z=p[2];
ball(.04,.044,.052,GLV,g,x+(n?-.012:.012),y-.012,z);
for(let i=0;i<4;i++){const fy=y+.01-i*.021,fz=z-.03+(n?i*.008:0),fx=n?x+.012:x;limb(.0115,.0095,.05,GLV,g,fx,fy,fz).rotation.z=Math.PI/2;ball(.0105,.0105,.0105,GLF,g,fx+(n?.03:-.03),fy-.003,fz)}
limb(.012,.01,.04,GLV,g,x+(n?.03:-.028),y+.028,z-.005).rotation.x=Math.PI/2;ball(.0105,.0105,.0105,GLF,g,x+(n?.03:-.028),y+.028,z-.03);
GLP.pl.push(box(.008,.05,.045,x+(n?-.058:.058),y-.012,z-.004,GLK,ex))}
/* puño del guante en la muñeca: la longitud depende del estilo */
function cuff(ex,p,q){const a=new THREE.Vector3(...p),d=new THREE.Vector3(...q).sub(a).normalize(),m=new THREE.Mesh(gc('cf',()=>new THREE.CylinderGeometry(.056,.049,.09,14)),GLV);m.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),d);m.userData={p:a,d};m.position.copy(a).addScaledVector(d,.045);GLP.cf.push(m);ex.add(m)}
const MZ={pistola:-.36,smg:-.78,esco:-.93,rifle:-1,sniper:-1.15};
function worldUV(g,ms){g.traverse(o=>{if(!o.isMesh||!ms.includes(o.material)||/Cylinder|Lathe|Sphere/.test(o.geometry.type))return;const q=o.geometry.clone(),p=q.attributes.position,n=q.attributes.normal,uv=q.attributes.uv,c=o.position;
for(let i=0;i<p.count;i++){const x=p.getX(i)+c.x,y=p.getY(i)+c.y,z=p.getZ(i)+c.z,ax=Math.abs(n.getX(i)),ay=Math.abs(n.getY(i)),az=Math.abs(n.getZ(i));if(ax>=ay&&ax>=az)uv.setXY(i,z*4,y*4);else if(ay>=az)uv.setXY(i,z*4,x*4);else uv.setXY(i,x*4,y*4)}o.geometry=q})}
function mkGun(k){mats();const g=new THREE.Group(),ex=new THREE.Group(),L=WP[k].len,d=M(0x2b2e34,PB(.34,.8)),ac=M(0x4a3a2a),dk=M(0x15171a,PB(.42,.8)),mt=M(0x7d838c,PB(.28,.95)),rb=M(0x0e0f11,PB(.92,0)),gl=M(0x1c3a52,{roughness:.04,metalness:.9,envMapIntensity:1.6}),sl=M(0x2d3a4f),dm=M(0xffffff,{emissive:0xffffff,emissiveIntensity:1.4,roughness:.5}),rd=M(0xb3261e,PB(.55,0));g.add(ex);
const B=(w,h,e,x,y,z,m,rx,rz)=>{const b=box(w,h,e,x,y,z,m,g);if(rx)b.rotation.x=rx;if(rz)b.rotation.z=rz;return b},
Z=(r1,r2,h,m,x,y,z,ax)=>cyl(r1,r2,h,m,g,x,y,z,ax||'z'),
DOT=(x,y,z)=>{const m=msh(gc('dot',()=>new THREE.BoxGeometry(.005,.005,.005)),dm,g,x,y,z);return m},
grip=(mat,hh)=>{hh=hh||.12;const gp=new THREE.Group();gp.position.set(0,-.105,-.035);gp.rotation.x=-.28;g.add(gp);box(.044,hh,.058,0,0,0,mat,gp);for(let i=0;i<7;i++)box(.0455,.0035,.06,0,-hh/2+.014+i*(hh-.03)/7,0,dk,gp);box(.046,.01,.062,0,-hh/2,0,dk,gp);return gp},
guard=()=>{msh(gc('tg',()=>new THREE.TorusGeometry(.03,.005,8,18,Math.PI)),dk,g,0,-.062,-.1).rotation.set(Math.PI,Math.PI/2,0);B(.008,.03,.008,0,-.07,-.095,mt,.3)},
sights=(top,zf,zr)=>{const fh=.056-top;if(fh>.003)B(.016,fh+.004,.03,0,top+fh/2,zf,dk);B(.012,.04,.016,0,.072,zf,dk);DOT(0,.085,zf+.009);B(.05,.012,.03,0,.052,zr,dk);[-1,1].forEach(e=>{B(.01,.034,.014,e*.018,.068,zr,dk);DOT(e*.018,.076,zr+.0085)})},
mag=(z0,w)=>{for(let i=0;i<4;i++){B(w,.046,.072,0,-.085-i*.04,z0-i*i*.006,dk,i*.11);B(w+.002,.004,.074,0,-.062-i*.04,z0-i*i*.006,mt,i*.11)}};
if(k=='pistola'){
B(.046,.05,.31,0,.028,-.155,d);B(.04,.036,.03,0,.026,-.325,d);Z(.011,.011,.04,mt,0,.026,-.355);
B(.042,.032,.27,0,-.012,-.135,dk);B(.03,.012,.1,0,-.034,-.2,dk);
for(let i=0;i<6;i++)B(.049,.04,.004,0,.03,-.02-i*.009,dk);for(let i=0;i<4;i++)B(.049,.04,.004,0,.03,-.2-i*.009,dk);
B(.004,.022,.07,.024,.04,-.12,rb);B(.004,.01,.03,.023,-.005,-.12,mt);B(.008,.016,.014,0,.048,.004,dk);Z(.004,.004,.012,mt,.023,-.045,-.06,'x');
sights(.053,-.282,-.012);grip(ac);guard()}
else if(k=='smg'){
B(.06,.068,.42,0,.01,-.21,d);B(.056,.04,.3,0,-.04,-.16,dk);B(.03,.01,.4,0,.048,-.2,dk);for(let z=-.04;z>-.4;z-=.03)B(.036,.01,.014,0,.054,z,dk);
Z(.03,.03,.3,d,0,.012,-.57);for(let i=0;i<6;i++)Z(.0315,.0315,.008,dk,0,.012,-.44-i*.045);for(let i=0;i<5;i++)[-1,1].forEach(e=>B(.004,.02,.03,e*.03,.012,-.47-i*.05,rb));
Z(.014,.014,.08,mt,0,.012,-.75);Z(.019,.019,.04,dk,0,.012,-.775);
B(.064,.05,.2,0,-.02,-.36,ac);for(let i=0;i<4;i++)B(.066,.006,.012,0,-.046,-.3-i*.04,dk);
mag(-.2,.042);Z(.005,.005,.26,mt,.032,.01,.15);Z(.005,.005,.26,mt,-.032,.01,.15);B(.07,.012,.012,0,.01,.28,mt);B(.05,.09,.016,0,-.015,.285,rb);
B(.01,.012,.04,-.037,.022,-.12,mt);B(.004,.03,.08,.031,.02,-.15,rb);
sights(.042,-.423,-.03);grip(ac);guard()}
else if(k=='esco'){
B(.062,.085,.3,0,0,-.15,d);B(.004,.03,.09,.032,-.01,-.12,rb);
Z(.017,.017,.62,mt,0,.022,-.6);Z(.016,.016,.5,dk,0,-.022,-.56);Z(.021,.021,.012,mt,0,-.022,-.81);B(.012,.006,.55,0,.042,-.6,dk);Z(.019,.019,.025,mt,0,.022,-.905);ball(.006,.006,.006,mt,g,0,.046,-.9);
B(.066,.056,.22,0,-.016,-.48,ac);for(let i=0;i<6;i++)B(.068,.058,.005,0,-.016,-.4-i*.032,dk);
for(let i=0;i<5;i++){Z(.0105,.0105,.05,rd,-.056,.004,-.05-i*.024,'x');Z(.0112,.0112,.012,mt,-.036,.004,-.05-i*.024,'x')}
const sg=new THREE.Group();sg.position.set(0,-.025,.2);sg.rotation.x=.08;g.add(sg);box(.05,.105,.3,0,0,0,ac,sg);box(.054,.12,.022,0,-.012,.16,rb,sg);
sights(.044,-.52,-.03);grip(ac,.1);guard()}
else if(k=='rifle'){
B(.06,.07,.4,0,.012,-.2,d);B(.056,.06,.32,0,-.042,-.14,dk);B(.052,.05,.1,0,-.085,-.16,dk);
B(.066,.064,.34,0,.008,-.57,d);for(let i=0;i<5;i++)[-1,1].forEach(e=>B(.004,.016,.03,e*.034,.008,-.45-i*.06,rb));B(.07,.07,.012,0,.008,-.745,dk);
B(.028,.01,.62,0,.052,-.3,dk);for(let z=-.04;z>-.58;z-=.028)B(.034,.01,.014,0,.056,z,dk);
Z(.011,.011,.2,mt,0,.012,-.84);B(.026,.026,.03,0,.016,-.76,dk);Z(.017,.017,.07,mt,0,.012,-.965);[-1,1].forEach(e=>{B(.004,.02,.045,e*.016,.012,-.965,rb);B(.02,.004,.045,0,.012+e*.016,-.965,rb)});
mag(-.264,.042);
Z(.022,.022,.2,dk,0,0,.12);B(.052,.1,.17,0,-.02,.25,ac);B(.044,.02,.14,0,.043,.24,ac);B(.056,.115,.02,0,-.022,.345,rb);
B(.045,.012,.025,0,.056,.0,mt);B(.004,.03,.09,.031,.012,-.15,rb);B(.004,.014,.02,.031,-.03,-.03,mt);Z(.005,.005,.012,mt,.03,-.06,-.1,'x');
sights(.04,-.564,-.03);grip(ac);guard()}
else{
B(.062,.08,.34,0,.004,-.17,d);B(.03,.01,.3,0,.05,-.17,dk);
Z(.015,.013,.7,mt,0,.015,-.69);Z(.024,.024,.09,dk,0,.015,-1.085);for(let i=0;i<3;i++)[-1,1].forEach(e=>B(.006,.016,.012,e*.024,.015,-1.06-i*.02,rb));
B(.058,.06,.34,0,-.02,-.5,ac);[-1,1].forEach(e=>Z(.005,.005,.22,mt,e*.034,-.07,-.52));B(.08,.012,.02,0,-.06,-.43,dk);
const sg=new THREE.Group();sg.position.set(0,-.02,.22);sg.rotation.x=.05;g.add(sg);box(.05,.11,.34,0,0,0,ac,sg);box(.046,.03,.15,0,.062,0,ac,sg);box(.056,.13,.022,0,-.01,.18,rb,sg);
Z(.014,.014,.14,mt,0,.012,.06);Z(.006,.006,.07,mt,.045,.02,.01,'x');ball(.014,.014,.014,mt,g,.082,.02,.01);B(.044,.08,.1,0,-.07,-.19,dk);
const z=-.24*L;Z(.026,.026,.24,dk,0,.11,z);Z(.04,.027,.07,dk,0,.11,z-.15);Z(.036,.036,.004,gl,0,.11,z-.186);Z(.028,.035,.06,dk,0,.11,z+.145);Z(.024,.024,.004,gl,0,.11,z+.176);Z(.014,.014,.025,mt,0,.142,z,'y');Z(.012,.012,.025,mt,.034,.11,z,'x');[-.07,.07].forEach(o=>B(.02,.05,.025,0,.073,z+o,mt));
grip(ac);guard()}
const hz=-.32*L-.05,ps=k=='pistola',rp=[0,-.08,-.035],lp=ps?[-.034,-.092,-.02]:[-.025,-.07,hz],ra=[[.02,-.1,.02],[.14,-.22,.46]],la=ps?[[-.05,-.105,0],[-.2,-.26,.34]]:[[-.05,-.09,hz+.04],[-.24,-.24,.3]];
hand(g,ex,rp,0);hand(g,ex,lp,1);arm(ra[0],ra[1],sl,g);arm(la[0],la[1],sl,g);cuff(ex,ra[0],ra[1]);cuff(ex,la[0],la[1]);
const fl=new THREE.Mesh(new THREE.SphereGeometry(.09,8,6),new THREE.MeshBasicMaterial({color:0xffd35c}));fl.position.set(0,.015,MZ[k]-.06);g.add(fl);g.userData.fl=fl;g.userData.sk={d,ac};g.userData.ex=ex;worldUV(g,[d,ac]);
g.position.set(.2,-.2,-.42);g.visible=false;vm.add(g);return g}
/* ===== texturas procedurales con relieve y desgaste ===== */
let NZ;const TXN=512;
function noise(){if(NZ)return NZ;NZ=new Float32Array(TXN*TXN);for(let f=4,a=.5;f<=256;f*=2,a*=.55){const g=new Float32Array(f*f).map(Math.random),st=TXN/f;for(let y=0;y<TXN;y++){const Y=y/st|0,v=y/st-Y;for(let x=0;x<TXN;x++){const X=x/st|0,u=x/st-X,p=g[Y*f+X],q=g[Y*f+(X+1)%f],r=g[(Y+1)%f*f+X],t=g[(Y+1)%f*f+(X+1)%f];NZ[y*TXN+x]+=a*(p+(q-p)*u+(r-p+(p-q-r+t)*u)*v-.5)}}}return NZ}
function bricks(){const c=cvs(TXN,TXN),x=c.getContext('2d'),h=cvs(TXN,TXN),y=h.getContext('2d');x.fillStyle='#b5aa98';x.fillRect(0,0,TXN,TXN);y.fillStyle='#333';y.fillRect(0,0,TXN,TXN);
for(let r=0;r<16;r++)for(let k=-1;k<8;k++){const X=k*64+(r%2)*32+3,Y=r*32+3;x.fillStyle='hsl('+(9+Math.random()*13)+','+(38+Math.random()*18)+'%,'+(30+Math.random()*16)+'%)';x.fillRect(X,Y,59,27);y.fillStyle='#bbb';y.fillRect(X,Y,59,27)}return[c,h]}
/* modo: 0 suelo/hormigón, 1 ladrillo, 2 yeso desconchado, 3 metal oxidado, 4 madera */
function TT(src,mode,tint){const n=noise(),c=cvs(TXN,TXN),x=c.getContext('2d'),h=cvs(TXN,TXN),y=h.getContext('2d'),B=mode==1||mode==2?bricks():null;
x.drawImage(mode==1?B[0]:src,0,0,TXN,TXN);const I=x.getImageData(0,0,TXN,TXN),d=I.data,H=y.createImageData(TXN,TXN),e=H.data,bc=B&&B[0].getContext('2d').getImageData(0,0,TXN,TXN).data,bh=B&&B[1].getContext('2d').getImageData(0,0,TXN,TXN).data;
for(let i=0;i<TXN*TXN;i++){const j=i*4,a=n[i],b=n[(i+97*TXN+211)%(TXN*TXN)],g=Math.random()-.5;let m=1+a*(mode==4?.35:.5)+g*.13,z=(d[j]+d[j+1]+d[j+2])/3+a*90+g*50;
if(mode==1)z=bh[j]+a*60+g*40;
if(mode==2){if(b>.17){d[j]=bc[j];d[j+1]=bc[j+1];d[j+2]=bc[j+2];z=bh[j]*.6+g*30}else{z=215+a*45+g*22;if(b>.145)m*=.66}}
if(mode==3){const s=n[(i%TXN)+((i/TXN/9|0)+40)*TXN],k=Math.max(0,Math.min(.75,(b-.13)*6+(s-.24)*2));d[j]+=(122+a*80-d[j])*k;d[j+1]+=(62+a*50-d[j+1])*k;d[j+2]+=(30-d[j+2])*k;z=150+k*(g*35)+a*18}
if(tint){m*=1-Math.max(0,(i/TXN/TXN)-.82)*1.6}
d[j]*=m;d[j+1]*=m;d[j+2]*=m;e[j]=e[j+1]=e[j+2]=z;e[j+3]=255}
x.putImageData(I,0,0);y.putImageData(H,0,0);
if(mode==0||mode==2&&tint==3){x.strokeStyle='rgba(25,20,15,.45)';y.strokeStyle='#222';for(let k=0;k<4;k++){let px=Math.random()*TXN,py=Math.random()*TXN;x.beginPath();y.beginPath();x.moveTo(px,py);y.moveTo(px,py);for(let q=0;q<9;q++){px+=Math.random()*26-13;py+=Math.random()*20;x.lineTo(px,py);y.lineTo(px,py)}x.stroke();y.stroke()}}
const t=ST(c);t.bm=new THREE.CanvasTexture(h);t.bm.wrapS=t.bm.wrapT=THREE.RepeatWrapping;t.bm.anisotropy=8;return t}
/* ===== ventanas en relieve ===== */
const WIN=[];
function addWin(px,pz,bw,bd,b0,H){if(H<2.8)return;const rows=Math.max(1,Math.round(H/3.5));[[bw,bd,0],[bd,bw,1]].forEach(f=>{const len=f[0];if(len<2.6)return;const n=Math.max(1,Math.round(len/4));
for(let i=0;i<n;i++)for(let r=0;r<rows;r++)[-1,1].forEach(e=>{const o=(i+.5)*len/n-len/2,q=e*f[1]/2;WIN.push({x:px+(f[2]?q:o),y:b0+(r+.55)*H/rows,z:pz+(f[2]?o:q),a:f[2]?e*Math.PI/2:(e>0?0:Math.PI),sh:len/n>=2.6})})})}
function flushWin(){const fr=Lm({color:0xd8d0bd,roughness:.7}),gl=Lm({color:0x182634,roughness:.08,metalness:.25,envMapIntensity:1.2}),sl=Lm({color:0xa89f8e}),sm=Lm({color:{puerto:0x33475c,bazar:0x2d6d68,nieve:0x6b3a2c,fabrica:0x555a52}[MD.theme]||0x46633f,roughness:.65}),o=new THREE.Object3D(),p=new THREE.Object3D();o.add(p);
const part=(w,h,d,x,y,z,m,sh)=>{const L=sh?WIN.filter(a=>a.sh):WIN;if(!L.length)return;const im=new THREE.InstancedMesh(rbox(w,h,d),m,L.length);p.position.set(x,y,z);L.forEach((a,i)=>{o.position.set(a.x,a.y,a.z);o.rotation.y=a.a;o.updateMatrixWorld(true);im.setMatrixAt(i,p.matrixWorld)});im.castShadow=im.receiveShadow=true;im.frustumCulled=false;sc.add(im)};
part(1,1.4,.04,0,0,.01,gl);[-.53,0,.53].forEach(x=>part(x?.09:.05,1.45,.1,x,0,.03,fr));[-.72,.2,.72].forEach(y=>part(1.15,Math.abs(y)>.5?.09:.05,.1,0,y,.03,fr));
part(1.32,.1,.24,0,-.8,.09,sl);part(1.3,.17,.14,0,.84,.05,sl);[-.8,.8].forEach(x=>{part(.42,1.42,.06,x,0,.04,sm,true);for(let k=-1;k<2;k++)part(.34,.07,.04,x,k*.42,.08,sm,true)})}
function bake(){sc.updateMatrixWorld(true);const B=new Map(),old=[];sc.traverse(o=>{if(!o.isMesh||o.isInstancedMesh||o===sky||[].concat(o.material).some(m=>m.transparent||!m.isMeshStandardMaterial))return;old.push(o);
const g=o.geometry.index?o.geometry.toNonIndexed():o.geometry.clone();g.applyMatrix4(o.matrixWorld);const c=new THREE.Vector3().setFromMatrixPosition(o.matrixWorld),zone=Math.floor(c.x/48)+','+Math.floor(c.z/48);
(Array.isArray(o.material)?g.groups:[{start:0,count:g.attributes.position.count,materialIndex:-1}]).forEach(q=>{const m=q.materialIndex<0?o.material:o.material[q.materialIndex],k=[zone,o.castShadow,o.receiveShadow,m.color.getHex(),m.map&&m.map.uuid,m.roughness,m.metalness,m.envMapIntensity].join();
let b=B.get(k);if(!b)B.set(k,b={m,o,a:{position:[],normal:[],uv:[]}});for(const n in b.a){const t=g.attributes[n],z=t.itemSize;for(let i=q.start*z;i<(q.start+q.count)*z;i++)b.a[n].push(t.array[i])}});g.dispose()});
old.forEach(o=>o.parent.remove(o));B.forEach(b=>{const g=new THREE.BufferGeometry();for(const n in b.a)g.setAttribute(n,new THREE.Float32BufferAttribute(b.a[n],n=='uv'?2:3));const m=new THREE.Mesh(g,b.m);m.castShadow=b.o.castShadow;m.receiveShadow=b.o.receiveShadow;sc.add(m)})}
function mkArch(px,pz,gw,hh,th,ns,st){const w=gw*S,H=hh*S,ro=w/2-.35,ys=1.55,sh=new THREE.Shape();sh.moveTo(-w/2,0);sh.lineTo(-ro,0);sh.lineTo(-ro,ys);sh.absarc(0,ys,ro,Math.PI,0,true);sh.lineTo(ro,0);sh.lineTo(w/2,0);sh.lineTo(w/2,H);sh.lineTo(-w/2,H);sh.lineTo(-w/2,0);
const m=new THREE.Mesh(new THREE.ExtrudeGeometry(sh,{depth:th*S,bevelEnabled:false}),Lm({map:TC(TX.fac[st],.25,1/3.5)}));m.castShadow=m.receiveShadow=true;m.position.set(px,0,pz);if(!ns)m.rotation.y=Math.PI/2;sc.add(m)}
let STONE;const MC={};
function pmat(st,len,h){const k=st+'|'+Math.max(1,Math.round(len/4))+'|'+Math.max(1,Math.round(h/3.5));return MC[k]||(MC[k]=Lm({map:TC(TX.pl[st],Math.max(1,Math.round(len/4)),Math.max(1,Math.round(h/3.5)))}))}
function mkHollow(w){const t=w[4],st=w[6],bw=w[2]*S,bd=w[3]*S,px=(w[0]+w[2]/2)*S,pz=(w[1]+w[3]/2)*S,b0=w.base*S,Ht=(w.hh-w.base)*S;
const piece=(y0,y1)=>{const h=y1-y0;if(h<=.01)return;const mx=pmat(st,bw,h),mz=pmat(st,bd,h),m=new THREE.Mesh(new THREE.BoxGeometry(bw,h,bd),[mz,mz,mx,mx,mx,mx]);m.position.set(px,b0+y0+h/2,pz);m.castShadow=m.receiveShadow=true;sc.add(m)};
if(t=='B'){piece(0,Ht);addWin(px,pz,bw,bd,b0,Ht);return}const lo=w[7]*S,hi=w[8]*S;if(lo>0){piece(0,lo);box(bw+.1,.1,bd+.16,px,b0+lo+.05,pz,STONE,sc)}piece(hi,Ht);if(lo>0)box(bw+.1,.1,bd+.16,px,b0+hi-.05,pz,STONE,sc)}
function mkStairs(L,Wd,Ht){const g=new THREE.Group(),n=Math.max(4,Math.round(Ht/.3)),m=Lm({map:TC(TX.conc,1,1)});for(let i=0;i<n;i++){const h=(i+1)*Ht/n;box(L/n,h,Wd,(i+.5)*L/n,h/2,Wd/2,m,g,true)}return g}
function mkWalls(){STONE=Lm({color:0xd2c9b6});const roofM=Lm({color:0x4a4c50}),stone=Lm({color:0xd2c9b6}),dark=Lm({color:0x7a7568});
walls.forEach((w,i)=>{const t=w[4],bw=w[2]*S,bd=w[3]*S,px=(w[0]+w[2]/2)*S,pz=(w[1]+w[3]/2)*S,b0=w.base*S,H=(w.hh-w.base)*S;
if(t=='V'||(t=='B'&&w[7]===true)){mkHollow(w)}else if(t=='B'){const st=w[6],ry=Math.max(1,Math.round(H/3.5)),mx=Lm({map:TC(TX.fac[st],Math.max(1,Math.round(bw/4)),ry)}),mz=Lm({map:TC(TX.fac[st],Math.max(1,Math.round(bd/4)),ry)});
const m=new THREE.Mesh(new THREE.BoxGeometry(bw,H,bd),[mz,mz,roofM,roofM,mx,mx]);m.position.set(px,b0+H/2,pz);m.castShadow=m.receiveShadow=true;sc.add(m);addWin(px,pz,bw,bd,b0,H);
box(bw+.22,.2,bd+.22,px,b0+H+.1,pz,stone,sc,true);box(bw+.08,.45,bd+.08,px,b0+.22,pz,dark,sc);
if(i>3)[[-1,-1],[1,-1],[-1,1],[1,1]].forEach(c=>box(.34,H,.34,px+c[0]*(bw/2-.05),b0+H/2,pz+c[1]*(bd/2-.05),stone,sc,true))}
else if(t=='o'){const r=bw/2,m=new THREE.Mesh(new THREE.LatheGeometry([[0,-.5],[.93,-.5],[1,-.47],[.93,-.43],[.94,-.2],[1,-.17],[.94,-.14],[.94,.14],[1,.17],[.94,.2],[.93,.43],[1,.47],[.93,.5],[0,.49]].map(p=>new THREE.Vector2(p[0]*r,p[1]*H)),24),Lm({map:TX.bar[i%3],roughness:.58,metalness:.2}));m.position.set(px,b0+H/2,pz);m.castShadow=m.receiveShadow=true;sc.add(m);const lid=new THREE.Mesh(new THREE.CylinderGeometry(bw/2*.9,bw/2*.9,.05,14),Lm({color:0x3a3d42,roughness:.55,metalness:.5}));lid.position.set(px,b0+H+.02,pz);sc.add(lid)}
else if(t=='p'){const m=new THREE.Mesh(new THREE.CylinderGeometry(bw/2,bw/2,H,16),Lm({map:TC(TX.conc,2,2)}));m.position.set(px,b0+H/2,pz);m.castShadow=m.receiveShadow=true;sc.add(m);box(bw+.3,.3,bw+.3,px,b0+.15,pz,stone,sc,true);box(bw+.3,.3,bw+.3,px,b0+H-.15,pz,stone,sc,true)}
else if(t=='n'){box(bw,H,bd,px,b0+H/2,pz,Lm({map:TC(TX.cont,Math.max(1,Math.round(Math.max(bw,bd)/3)),1),color:[0xffffff,0xe0a890,0xa8c0e0,0xe0d890][i%4],roughness:.68,metalness:.12}),sc,true);box(bw+.1,.12,bd+.1,px,b0+H+.06,pz,dark,sc);const ax=bw>=bd,L=ax?bw:bd,D=ax?bd:bw,n=Math.floor((L-.2)/.28),rm=Lm({color:[0x6f8573,0xa8644c,0x5d7694,0xa89a50][i%4],roughness:.65,metalness:.12});
for(let k=0;k<n;k++)[-1,1].forEach(e=>{const o=(k-(n-1)/2)*.28;box(ax?.11:.07,H-.3,ax?.07:.11,px+(ax?o:e*D/2),b0+H/2,pz+(ax?e*D/2:o),rm,sc,true)})}
else if(t=='h'){box(bw,H,bd,px,b0+H/2,pz,Lm({color:THEME.hedge||0x3f7a35}),sc,true);const n=Math.min(160,Math.round((bw*bd+2*H*(bw+bd))*20)),im=new THREE.InstancedMesh(new THREE.IcosahedronGeometry(.11,0),Lm({color:THEME.hedge||0x4c8c3e}),n),o=new THREE.Object3D();
for(let k=0;k<n;k++){const q=[Math.random()-.5,Math.random()-.5,Math.random()-.5];q[k%3]=k%3==1?.5:(k%2?.5:-.5);o.position.set(px+q[0]*bw,b0+H/2+q[1]*H,pz+q[2]*bd);o.rotation.set(Math.random()*3,Math.random()*3,0);o.scale.setScalar(.6+Math.random()*.8);o.updateMatrix();im.setMatrixAt(k,o.matrix)}im.frustumCulled=false;sc.add(im)}
else if(t=='v'){const al=bw>=bd,L=al?bw:bd,D=al?bd:bw,g=new THREE.Group();g.position.set(px,b0,pz);if(!al)g.rotation.y=Math.PI/2;sc.add(g);
box(L*.64,H-.55,D,-L*.18,.55+(H-.55)/2,0,Lm({map:TC(TX.cont,Math.max(1,L*.64/3),1),roughness:.62,metalness:.1}),g,true);box(L*.3,H-.9,D*.92,L*.35,.55+(H-.9)/2,0,Lm({color:0x3f5b45,roughness:.36,metalness:.15}),g,true);box(L*.1,.5,D*.8,L*.5,1.7,0,Lm({color:0x1d2a3a,roughness:.08,metalness:.3,envMapIntensity:1.2}),g);box(L,.25,D*.8,0,.45,0,Lm({color:0x222326,roughness:.68,metalness:.25}),g);
[[-.28,1],[-.28,-1],[.34,1],[.34,-1]].forEach(a=>{const wh=new THREE.Mesh(new THREE.CylinderGeometry(.42,.42,.3,12),Lm({color:0x18191b}));wh.rotation.x=Math.PI/2;wh.position.set(L*a[0],.42,a[1]*(D/2-.1));g.add(wh);const z=a[1]*(D/2+.06),st=Lm({color:0x9aa0a8,roughness:.3,metalness:.9});msh(new THREE.TorusGeometry(.33,.09,10,24),Lm({color:0x111214,roughness:.95}),g,L*a[0],.42,z-a[1]*.05,true);cyl(.2,.2,.05,st,g,L*a[0],.42,z,'z');cyl(.07,.07,.1,st,g,L*a[0],.42,z,'z')})}
else if(t=='l'){box(bw,H,bd,px,b0+H/2,pz,Lm({map:TC(TX.conc,Math.max(1,Math.round(Math.max(bw,bd)/2)),1)}),sc,true)}
else{box(bw,H,bd,px,b0+H/2,pz,Lm({map:TC(TX.wood,1,t=='k'?2:1)}),sc,true);const wm=Lm({color:0x80552e,roughness:.8}),e=.09,y=b0+H/2;
[-1,1].forEach(a=>{[-1,1].forEach(c=>{box(e,H+.02,e,px+a*(bw-e)/2+a*.02,y,pz+c*(bd-e)/2+c*.02,wm,sc,true);box(bw,e,e,px,y+a*(H-e)/2+a*.015,pz+c*bd/2,wm,sc,true);box(e,e,bd,px+c*bw/2,y+a*(H-e)/2+a*.015,pz,wm,sc,true)})})}});
ROOFS.forEach(r=>{const bw=r[2]*S,bd=r[3]*S,hh=(r[4]+(r[6]||0))*S,cx=(r[0]+r[2]/2)*S,cz=(r[1]+r[3]/2)*S;box(bw+.24,.28,bd+.24,cx,hh+.14,cz,Lm({color:0x5a554b}),sc,true);box(bw+.36,.12,bd+.36,cx,hh,cz,STONE,sc,true)});
{const mt=Lm({color:0x9aa0a4,roughness:.55,metalness:.35}),dk=Lm({color:0x2c2f33,roughness:.7,metalness:.1});ROOFS.forEach((r,i)=>{const bw=r[2]*S,bd=r[3]*S,y=(r[4]+(r[6]||0))*S+.28,cx=(r[0]+r[2]/2)*S,cz=(r[1]+r[3]/2)*S;
cyl(.07,.07,y,dk,sc,cx+bw/2+.08,y/2,cz+bd/2-.3);if(bw<3||bd<3)return;
if(i%2){box(1.2,.7,.9,cx-bw/5,y+.35,cz,mt,sc,true);cyl(.3,.3,.06,dk,sc,cx-bw/5,y+.73,cz)}else{cyl(.7,.7,1.2,mt,sc,cx+bw/5,y+.9,cz,'y',true);cyl(.05,.75,.35,dk,sc,cx+bw/5,y+1.68,cz);[-.4,.4].forEach(o=>box(.1,.35,1,cx+bw/5+o,y+.15,cz,dk,sc))}})}
const cm=Lm({color:0xb9ae98});
TUN.forEach(t=>{const hh=t.hh;if(t.ns){const cx=(t.x+t.w/2)*S;mkArch(cx,t.y*S,t.w,hh,20,1,t.st);mkArch(cx,(t.y+t.l-20)*S,t.w,hh,20,1,t.st);box(t.w*S,hh*S-4.6,(t.l-40)*S,cx,(4.6+hh*S)/2,(t.y+t.l/2)*S,cm,sc,true)}
else{const cz=(t.y+t.w/2)*S;mkArch(t.x*S,cz,t.w,hh,20,0,t.st);mkArch((t.x+t.l-20)*S,cz,t.w,hh,20,0,t.st);box((t.l-40)*S,hh*S-4.6,t.w*S,(t.x+t.l/2)*S,(4.6+hh*S)/2,cz,cm,sc,true)}});
flushWin();
AWN.forEach(a=>{const m=new THREE.Mesh(new THREE.BoxGeometry(a[2]*S,.07,.9),Lm({map:TC(TX.stripe,Math.max(2,a[2]/12),1),color:a[3]?0xaac8ff:0xffffff}));m.position.set(a[0]*S,2.55,a[1]*S+.45);m.rotation.x=.28;m.castShadow=true;sc.add(m)})}
function init3d(){R=new THREE.WebGLRenderer({canvas:cv,antialias:true});R.setPixelRatio(Math.min(devicePixelRatio||1,1.25));R.shadowMap.enabled=true;R.shadowMap.type=THREE.PCFSoftShadowMap;R.outputEncoding=THREE.sRGBEncoding;R.toneMapping=THREE.ACESFilmicToneMapping;R.toneMappingExposure=MD.theme=='nieve'?.52:.64;
sc=new THREE.Scene();sc.fog=new THREE.Fog(THEME.fogc||0xd9cdb4,THEME.fogn||28,THEME.fogf||105);cam=new THREE.PerspectiveCamera(72,1,.1,170);cam.rotation.order='YXZ';sc.add(cam);
TX.conc=TT(texConcrete(),0);TX.wood=TT(texWood(),4);TX.cont=TT(texCont(),3);TX.paver=TT(texPaver(),0);TX.stripe=ST(texStripe());TX.bar=(THEME.bar||['#2f5d8a','#b5482a','#4d6b3a']).map(c=>TT(texBarrel(c),3));TX.pl=[0,1,2,3].map(i=>TT(texFacade(i,true),i==2?1:i==3?0:2,1));TX.fac=TX.pl;TX.fw=TT(texFloorW(),4);TX.ft=TT(texFloorT(),0);
sky=new THREE.Mesh(new THREE.SphereGeometry(140,32,20),skyMat(0));sky.renderOrder=10;sc.add(sky);
{const es=new THREE.Scene(),pm=new THREE.PMREMGenerator(R);es.add(new THREE.Mesh(new THREE.SphereGeometry(50,32,20),skyMat(1)));sc.environment=pm.fromScene(es,.02).texture;pm.dispose()}
{const h=THEME.hemi||[0xcfe2ff,0xb89a6e,.85];sc.add(new THREE.HemisphereLight(h[0],h[1],h[2]*.45))}
{const q=THEME.sun||[0xfff0d6,.9];sun=new THREE.DirectionalLight(q[0],q[1]*2.3)}sun.castShadow=true;sun.shadow.bias=-.0003;sun.shadow.normalBias=.035;sun.shadow.mapSize.set(1024,1024);const shc=sun.shadow.camera;shc.left=shc.bottom=-28;shc.right=shc.top=28;shc.far=130;sc.add(sun,sun.target);
const fillL=new THREE.DirectionalLight(0xaec8ff,.25);fillL.position.set(-20,15,-10);sc.add(fillL);
const at=TT(texAsphalt(),0);at.repeat.set(W*S/4,H*S/4);
const fl=new THREE.Mesh(new THREE.PlaneGeometry(W*S,H*S),Lm({map:at,roughness:{puerto:.38,fabrica:.55,nieve:.65}[MD.theme]||.95}));fl.rotation.x=-Math.PI/2;fl.position.set(W*S/2,0,H*S/2);fl.receiveShadow=true;sc.add(fl);
const flat=(x,y,w,h,mat,yy)=>{const m=new THREE.Mesh(new THREE.PlaneGeometry(w*S,h*S),mat);m.rotation.x=-Math.PI/2;m.position.set((x+w/2)*S,yy,(y+h/2)*S);m.receiveShadow=true;sc.add(m);return m};
const dash=ST(texDash());LANES.forEach(l=>{const hz=l[1]==l[3],len=hz?l[2]-l[0]:l[3]-l[1],m=new THREE.Mesh(new THREE.PlaneGeometry(len*S,.6),Lm({map:TC(dash,len*S/3,1),transparent:true}));m.rotation.x=-Math.PI/2;if(!hz)m.rotation.z=Math.PI/2;m.position.set((hz?(l[0]+l[2])/2:l[0])*S,.008,(hz?l[1]:(l[1]+l[3])/2)*S);sc.add(m)});
FOOT.forEach(f=>flat(f[0]-16,f[1]-16,f[2]+32,f[3]+32,Lm({map:TC(TX.paver,Math.max(1,(f[2]+32)*S/2),Math.max(1,(f[3]+32)*S/2))}),.012));
FLOORS.forEach(f=>flat(f[0],f[1],f[2],f[3],Lm({map:TC(f[4]=='w'?TX.fw:TX.ft,Math.max(1,f[2]*S/2),Math.max(1,f[3]*S/2)),roughness:f[4]=='w'?.55:.4}),.026+(f[5]||0)*S));
PLAZ.forEach(q=>flat(q[0],q[1],q[2],q[3],Lm({map:TC(TX.paver,q[2]*S/2,q[3]*S/2)}),.02));
{const bs=MD.bases;flat(bs.CT[0],bs.CT[1],bs.CT[2],bs.CT[3],Lm({color:0x4aa3ff,transparent:true,opacity:.28}),.03);flat(bs.T[0],bs.T[1],bs.T[2],bs.T[3],Lm({color:0xff6b4a,transparent:true,opacity:.28}),.03)}
const trim=Lm({color:0xcfc6b2});
PLAT.forEach(p=>{const bw=p[2]*S,bd=p[3]*S,hh=p[4]*S,px=(p[0]+p[2]/2)*S,pz=(p[1]+p[3]/2)*S,sd=Lm({map:TC(TX.conc,Math.max(1,Math.round(Math.max(bw,bd)/2)),1)}),tp=Lm({map:TC(p[5]=='wood'?TX.fw:TX.paver,Math.max(1,bw/2),Math.max(1,bd/2))});
const m=new THREE.Mesh(new THREE.BoxGeometry(bw,hh,bd),[sd,sd,tp,sd,sd,sd]);m.position.set(px,hh/2,pz);m.castShadow=m.receiveShadow=true;sc.add(m);
[-1,1].forEach(e=>{box(bw+.14,.14,.12,px,hh,pz+e*(bd/2),trim,sc);box(.12,.14,bd,px+e*(bw/2),hh,pz,trim,sc)})});
RAMPS.forEach(r=>{const d=r[4],hz=d=='x'||d=='X',L=(hz?r[2]:r[3])*S,Wd=(hz?r[3]:r[2])*S,sh=new THREE.Shape();sh.moveTo(0,0);sh.lineTo(L,0);sh.lineTo(L,r[6]*S);sh.lineTo(0,r[5]*S);sh.lineTo(0,0);
const m=r[7]?mkStairs(L,Wd,r[6]*S):new THREE.Mesh(new THREE.ExtrudeGeometry(sh,{depth:Wd,bevelEnabled:false}),Lm({map:TC(TX.conc,.5,.5)}));m.castShadow=m.receiveShadow=true;
if(d=='x')m.position.set(r[0]*S,0,r[1]*S);else if(d=='X'){m.rotation.y=Math.PI;m.position.set((r[0]+r[2])*S,0,(r[1]+r[3])*S)}else if(d=='y'){m.rotation.y=-Math.PI/2;m.position.set((r[0]+r[2])*S,0,r[1]*S)}else{m.rotation.y=Math.PI/2;m.position.set(r[0]*S,0,(r[1]+r[3])*S)}sc.add(m)});
mkWalls();bake();
sites.forEach(a=>{const gy=gh(a.x,a.y)*S,tx=ST(siteTex(a.n)),pl=new THREE.Mesh(new THREE.PlaneGeometry(7.4,7.4),new THREE.MeshBasicMaterial({map:tx,transparent:true,opacity:.95,depthWrite:false}));pl.rotation.x=-Math.PI/2;pl.position.set(a.x*S,gy+.04,a.y*S);sc.add(pl);
const p=new THREE.Mesh(new THREE.CylinderGeometry(.07,.07,7.5,8),new THREE.MeshBasicMaterial({color:0xf5a524,transparent:true,opacity:.4}));p.position.set(a.x*S,gy+3.75,a.y*S);sc.add(p);
const l=new THREE.Sprite(new THREE.SpriteMaterial({map:ltex(a.n),fog:false}));l.scale.set(2.5,2.5,1);l.position.set(a.x*S,gy+7.8,a.y*S);sc.add(l)});
const bn=(n,x,y,z,sz,ry)=>{const m=new THREE.Mesh(new THREE.PlaneGeometry(sz,sz),new THREE.MeshBasicMaterial({map:ST(siteTex(n)),transparent:true}));m.position.set(x,y,z);m.rotation.y=ry;sc.add(m)};

bombM=new THREE.Group();box(.6,.28,.4,0,0,0,M(0x3b3f2a),bombM);box(.1,.05,.1,.15,.16,0,new THREE.MeshBasicMaterial({color:0xff2222}),bombM);bombM.visible=false;sc.add(bombM);
dropM=new THREE.Mesh(new THREE.BoxGeometry(.5,.3,.35),new THREE.MeshBasicMaterial({color:0xffd35c}));dropM.visible=false;sc.add(dropM);
dust=new THREE.Points(new THREE.BufferGeometry().setAttribute('position',new THREE.BufferAttribute(new Float32Array(240*3).map(()=>Math.random()*30-15),3)),new THREE.PointsMaterial({color:0xfff2cf,size:.07,transparent:true,opacity:.5,depthWrite:false}));sc.add(dust);
const rg=(c0,c1)=>{const c=cvs(128,128),x=c.getContext('2d'),g=x.createRadialGradient(64,64,0,64,64,64);g.addColorStop(0,c0);g.addColorStop(1,c1);x.fillStyle=g;x.fillRect(0,0,128,128);return new THREE.CanvasTexture(c)};
holeTex=rg('rgba(20,15,10,.95)','rgba(20,15,10,0)');pGeo=new THREE.SphereGeometry(.035,4,3);pMat={wall:new THREE.MeshBasicMaterial({color:0xffe9a0}),floor:new THREE.MeshBasicMaterial({color:0xcdb98a}),body:new THREE.MeshBasicMaterial({color:0x8a1010})};
vm=new THREE.Group();cam.add(vm);fLight=new THREE.PointLight(0xffc870,0,14);fLight.position.set(.2,-.1,-.8);cam.add(fLight);RND=true;for(const k in WP)guns[k]=k=='knife'?mkKnife():mkGun(k);RND=false;for(const k in guns)merge(guns[k],'gun'+k,guns[k].userData.fl).forEach(o=>o.castShadow=false);ready=true;applyAllSkins();applyQuality()}
let camoT,camoC;
function camoTex(a,b,c){const n=64,cn=document.createElement('canvas');cn.width=cn.height=n;const x=cn.getContext('2d');x.fillStyle=a;x.fillRect(0,0,n,n);[b,c].forEach(col=>{x.fillStyle=col;for(let i=0;i<9;i++){x.beginPath();x.ellipse(Math.random()*n,Math.random()*n,6+Math.random()*9,3+Math.random()*6,Math.random()*3,0,7);x.fill()}});const t=new THREE.CanvasTexture(cn);t.wrapS=t.wrapT=THREE.RepeatWrapping;return t}
/* ===== Soldados articulados: paletas por equipo, jerarquía y animación procedural ===== */
const UM={},AR={r:[.122,.6,-.225,1.829],l:[1.019,0,.512,.484]};
function umats(team){if(UM[team])return UM[team];const ct=team=='CT',P=ct?{u:0x1f3b6e,u2:0x142a52,vest:0x0c1424,helm:0x101b30,acc:0x4aa3ff}:{u:0x7a1f2a,u2:0x561520,vest:0x1c0a0f,helm:0x2e0d14,acc:0xff4a3a};
return UM[team]={P,vest:M(P.vest,PB(.95,0)),helm:M(P.helm,PB(.55,.08)),acc:M(P.acc,{emissive:P.acc,emissiveIntensity:.9}),boot:M(0x111316),glove:M(0x1b1d22),skin:M(0xd6ac84),dark:M(0x1a1c20,PB(.85,0)),steel:M(0x1a1c20,PB(.45,.6)),wood:M(0x4a3a2a),plate:M(ct?0x1a2438:0x2a1418,PB(.7,.05)),visor:M(ct?0x1a2c4a:0x2a1010,{emissive:ct?0x1b3a66:0x400a0a,emissiveIntensity:.6,roughness:.12,metalness:.4})}}
const MG={};let MKG,GFM;
function tmats(team){const m=umats(team);if(!m.cl){m.cl=M(m.P.u);m.cl2=M(m.P.u2);m.hit=[M(m.P.u,{emissive:0x992222}),M(m.P.u2,{emissive:0x992222})];
[m.cl,m.cl2,...m.hit,m.vest,m.helm,m.acc,m.boot,m.glove,m.skin,m.dark,m.steel,m.wood,m.plate,m.visor].forEach(q=>q.flatShading=true)}return m}
function merge(g,key,skip){const by=new Map();g.children.filter(o=>o.isMesh&&o!==skip).forEach(o=>{if(!by.has(o.material))by.set(o.material,[]);by.get(o.material).push(o)});const out=[];
by.forEach((L,mat)=>{const k=key+mat.uuid;if(!MG[k]){const P=[],Nr=[],U=[];L.forEach(o=>{o.updateMatrix();const q=o.geometry.index?o.geometry.toNonIndexed():o.geometry.clone();q.applyMatrix4(o.matrix);P.push(...q.attributes.position.array);Nr.push(...q.attributes.normal.array);U.push(...q.attributes.uv.array);q.dispose()});
MG[k]=new THREE.BufferGeometry().setAttribute('position',new THREE.Float32BufferAttribute(P,3)).setAttribute('normal',new THREE.Float32BufferAttribute(Nr,3)).setAttribute('uv',new THREE.Float32BufferAttribute(U,2))}
L.forEach(o=>g.remove(o));out.push(msh(MG[k],mat,g,0,0,0,true))});return out}
function hurt(u,v){if(u.hurtOn===v)return;u.hurtOn=v;u.cm.forEach(a=>a[0].material=v?a[2]:a[1])}
function mkUnit(u){LP=true;const ct=u.team=='CT',m=tmats(u.team),P=m.P,cl=m.cl,cl2=m.cl2,gp=new THREE.Group(),root=new THREE.Group(),hip=new THREE.Group(),tor=new THREE.Group();gp.add(root);root.add(hip);hip.add(tor);
u.th=[];u.kn=[];u.sh=[];u.el=[];u.dd=Math.random()<.5?-1:1;
ball(.22,.13,.15,cl2,hip,0,.02,0,true);box(.46,.07,.3,0,.08,0,m.dark,hip);
[0,1].forEach(i=>{const th=new THREE.Group(),kn=new THREE.Group();th.position.set(i?.13:-.13,0,0);kn.position.set(0,-.44,0);th.add(kn);hip.add(th);
limb(.11,.078,.34,cl2,th,0,-.21,0,true);limb(.082,.058,.32,cl2,kn,0,-.2,0,true);ball(.08,.095,.05,m.vest,kn,0,0,-.075);
cyl(.075,.085,.14,m.boot,kn,0,-.34,0);box(.16,.11,.28,0,-.41,-.045,m.boot,kn,true);box(.17,.03,.3,0,-.46,-.045,m.dark,kn);box(.09,.14,.07,i?.1:-.1,-.18,0,m.dark,th);u.th.push(th);u.kn.push(kn)});
lathe([[0,0],[.19,.02],[.185,.14],[.24,.36],[.26,.5],[.21,.6],[.08,.66],[0,.67]],cl,tor,0,0,0,true).scale.z=.64;
lathe([[.2,.12],[.225,.15],[.27,.38],[.272,.5],[.23,.56]],m.vest,tor,0,0,0,true).scale.z=.72;
box(.3,.27,.05,0,.38,-.18,m.plate,tor);
[-.13,.13].forEach(x=>{box(.05,.26,.03,x,.48,-.19,m.vest,tor);box(.035,.08,.01,x,.47,-.21,m.acc,tor)});
[-.13,0,.13].forEach(x=>{box(.1,.14,.08,x,.18,-.19,m.dark,tor);box(.104,.035,.085,x,.245,-.19,m.vest,tor)});
if(ct){box(.12,.2,.09,.15,.45,.2,m.dark,tor);cyl(.008,.012,.3,m.dark,tor,.18,.68,.22)}else{box(.3,.36,.15,0,.34,.24,m.dark,tor,true);cyl(.06,.06,.32,m.vest,tor,0,.55,.25,'x')}
[-1,1].forEach(e=>{ball(.11,.1,.11,cl,tor,e*.27,.57,0,true);box(.012,.09,.09,e*.377,.54,0,m.acc,tor)});
const hd=new THREE.Group();hd.position.set(0,.74,0);tor.add(hd);cyl(.065,.075,.13,m.skin,hd,0,-.13,0);
ball(.135,.17,.15,ct?m.skin:m.helm,hd,0,0,0,true);[-1,1].forEach(e=>{ball(.016,.011,.008,m.dark,hd,e*.048,.018,-.145);ball(.022,.038,.018,m.skin,hd,e*.135,-.01,0)});
if(ct){ball(.028,.04,.032,m.skin,hd,0,-.025,-.147);const hm=msh(gc('hm',()=>new THREE.SphereGeometry(.19,10,5,0,Math.PI*2,0,Math.PI*.55)),m.helm,hd,0,.035,.008,true);hm.scale.set(1,.95,1.08);
box(.25,.055,.05,0,.085,-.185,m.visor,hd);[-1,1].forEach(e=>{cyl(.05,.05,.055,m.dark,hd,e*.17,-.02,.01,'x');box(.012,.14,.012,e*.12,-.09,-.055,m.dark,hd)})}
else{ball(.1,.027,.03,m.skin,hd,0,.02,-.132);[-.048,.048].forEach(x=>ball(.014,.009,.008,m.dark,hd,x,.02,-.16));
msh(gc('hb',()=>new THREE.TorusGeometry(.137,.022,4,10)),m.acc,hd,0,.08,0).rotation.x=Math.PI/2;ball(.075,.05,.04,m.vest,hd,0,-.08,-.12)}
[1,-1].forEach(e=>{const sh=new THREE.Group(),el=new THREE.Group();sh.position.set(e*.26,.58,0);el.position.set(0,-.3,0);sh.add(el);tor.add(sh);
limb(.078,.058,.22,cl,sh,0,-.15,0,true);ball(.066,.066,.07,m.vest,el,0,0,.012);limb(.062,.043,.21,cl,el,0,-.15,0);ball(.052,.068,.06,m.glove,el,0,-.33,0);u.sh.push(sh);u.el.push(el)});
const gn=new THREE.Group();gn.position.set(.04,.5,0);tor.add(gn);box(.065,.1,.4,0,0,-.33,m.steel,gn,true);cyl(.036,.036,.24,m.steel,gn,0,.008,-.64,'z');cyl(.014,.014,.2,m.steel,gn,0,.015,-.86,'z');cyl(.022,.022,.06,m.steel,gn,0,.015,-.97,'z');
box(.05,.1,.18,0,-.015,-.04,m.wood,gn);for(let i=0;i<3;i++)box(.042,.06,.075,0,-.08-i*.045,-.42-i*i*.01,m.steel,gn).rotation.x=i*.17;box(.045,.11,.055,0,-.095,-.24,m.steel,gn).rotation.x=-.28;cyl(.025,.025,.14,m.steel,gn,0,.085,-.3,'z');
const gf=new THREE.Mesh(new THREE.SphereGeometry(.09,6,4),GFM||(GFM=new THREE.MeshBasicMaterial({color:0xffd35c})));gf.position.set(0,.015,-1.05);gf.visible=false;gn.add(gf);u.gn=gn;u.gf=gf;
u.cm=[];u.hurtOn=false;[hip,...u.th,...u.kn,tor,hd,...u.sh,...u.el,gn].forEach((g,i)=>merge(g,u.team+i,gf).forEach(o=>{const j=[cl,cl2].indexOf(o.material);if(j>=0)u.cm.push([o,o.material,m.hit[j]])}));LP=false;
MKG=MKG||{};const mk=new THREE.Mesh(MKG.g||(MKG.g=new THREE.ConeGeometry(.13,.28,4)),MKG[u.team]||(MKG[u.team]=new THREE.MeshBasicMaterial({color:P.acc,depthTest:false})));mk.rotation.x=Math.PI;mk.position.y=2.3;mk.renderOrder=10;mk.visible=false;gp.add(mk);u.mk=mk;
u.root=root;u.hip=hip;u.tor=tor;u.hd=hd;u.mesh=gp;sc.add(gp)}
/* animación: caminar/correr, agacharse con rodillas flexionadas (sin aplastar) y caída hacia atrás al morir */
function poseUnit(u,dt){u.cf=(u.cf||0)+((u.cr?1:0)-(u.cf||0))*Math.min(1,dt*9);u.dp=u.alive?0:Math.min(1,(u.dp||0)+dt/.75);
const p=u.dp,e=1-Math.pow(1-p,3),live=1-e,mv=(u.mvd||0)*live,ph=u.ph||0,cf=u.cf*live,L1=.44,L2=.42,t1=1.35*cf,t2=2*cf;
u.hip.position.y=L1*Math.cos(t1)+L2*Math.cos(t1-t2)+.04+Math.abs(Math.sin(ph))*.035*mv*(1-cf);u.hip.position.z=L1*Math.sin(t1)+L2*Math.sin(t1-t2);
const A=.8*mv*(1-.6*cf),air=Math.min(1,(u.jz||0)/8);
for(let i=0;i<2;i++){const sg=i?-1:1,s=Math.sin(ph+i*Math.PI),kb=Math.max(0,Math.sin(ph+i*Math.PI+1.3))*mv*(1-cf);
u.th[i].rotation.x=t1+s*A*(1-air)+air*(i?.7:.3)+.35*e*(i?.6:-.4);u.kn[i].rotation.x=-(t2+kb*(1-air))-air*1.0-.5*e*(i?1:.4);u.th[i].rotation.z=sg*(.1*cf+.22*e)}
const lean=.14*mv+.2*cf;u.tor.rotation.x=-lean;u.tor.rotation.y=Math.sin(ph)*.12*mv;u.hd.rotation.x=lean*.8-.5*e;u.hd.rotation.y=-u.tor.rotation.y*.7;
const rec=u.fl>0?.1:0,sw=Math.sin(ph*2)*.05*mv;
[AR.r,AR.l].forEach((a,i)=>{const sg=i?-1:1;u.sh[i].rotation.set(a[0]*live+sw+rec*live+.2*e,a[1]*live,a[2]*live+sg*.8*e);u.el[i].rotation.x=a[3]*live+.3*e});
u.gn.position.set(.04+.35*e,.5-.22*e,0);u.gn.rotation.z=1.2*e;u.gn.rotation.x=rec*.6;u.gf.visible=u.fl>0&&u.alive;
if(u.alive){const T=performance.now()/1000+(u.n0||(u.n0=Math.random()*9)),still=1-mv;u.fn=u.hf>0?1:Math.max(0,(u.fn||0)-dt*5);
u.tor.rotation.x+=Math.sin(T*2)*.025*still+.32*u.fn;u.hd.rotation.x+=.28*u.fn;u.hd.rotation.y+=Math.sin(T*.7)*.4*still*(u.fl>0?0:1)}
u.root.rotation.x=Math.PI/2*e*(1+.05*Math.sin(Math.PI*p));u.root.rotation.z=.22*u.dd*e;u.root.position.y=.16*e;u.root.position.z=.2*e}
const clr=()=>{[...G.tr,...G.fx,...G.gn,...G.sm].forEach(t=>t.m&&sc.remove(t.m));G.tr=[];G.fx=[];G.gn=[];G.sm=[];(G.dn||[]).forEach(n=>n.el&&n.el.remove());G.dn=[];[...(G.pt||[]),...(G.holes||[])].forEach(o=>sc.remove(o.m));G.pt=[];G.holes=[];G.imp=[];(G.gore||[]).forEach(o=>sc.remove(o.m));G.gore=[];G.bq=[];(G.bp||[]).forEach(p=>sc.remove(p.m));G.bp=[];G.us.forEach(u=>u.pool=null)};

/* niveles de bot: rt reacción (s), tr giro, e0 error al verte, em error mínimo, st s. en afinar, bs dispersión, dm daño, pz pausa entre ráfagas */
const BD=[{rt:.75,tr:3,e0:.34,em:.12,st:1.4,bs:.15,dm:.45,pz:.65},{rt:.55,tr:4,e0:.27,em:.085,st:1.2,bs:.125,dm:.55,pz:.52},{rt:.4,tr:5,e0:.21,em:.06,st:1,bs:.1,dm:.65,pz:.42},{rt:.3,tr:6,e0:.15,em:.04,st:.8,bs:.075,dm:.78,pz:.33},{rt:.22,tr:7,e0:.1,em:.025,st:.6,bs:.055,dm:.9,pz:.24},{rt:.15,tr:8.5,e0:.07,em:.014,st:.45,bs:.04,dm:1,pz:.16}];
let dif=2,G,side='CT',run=false,last=0,cw=0,ch=0,ac;
const NET={on:false,host:false,guest:false,n:5,hostSide:'CT',ev:[],conn:null,acc:0,q(e){if(this.host&&this.conn)this.ev.push(e)},send(m){try{if(this.conn&&this.conn.open)this.conn.send(m)}catch(e){}}};let NID=0;
function fxp(o,k){G.fx.push(o);NET.q({t:'bm',k,x:o.x,y:o.y})}
const inp={act:false,fire:false},keys={},mouse={d:false},st={l:null,r:null};
const names=['Tú','Bravo','Cobra','Delta','Eco','Fénix','Gato','Halcón','Índigo','Jaguar'];
/* ---- sonido sintetizado ---- */
let mix=null,nbuf=null;const sfxLast={};
function audio(){ac=ac||new AudioContext();if(ac.state=='suspended'&&ac.resume)ac.resume();if(!mix){mix=ac.createDynamicsCompressor();mix.threshold.value=-14;mix.ratio.value=6;mix.release.value=.18;mix.connect(ac.destination);nbuf=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate);const d=nbuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1}return ac}
function env(g,t,v,att,dur){g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(Math.max(.0002,v),t+att);g.gain.exponentialRampToValueAtTime(.0001,t+att+dur)}
function nz(out,v,dur,type,f0,f1,dt=0,att=.002,q=.8){const t=ac.currentTime+dt,s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=nbuf;s.loop=true;f.type=type;f.Q.value=q;f.frequency.setValueAtTime(f0,t);f.frequency.exponentialRampToValueAtTime(f1,t+att+dur);env(g,t,v,att,dur);s.connect(f);f.connect(g);g.connect(out);s.start(t,Math.random()*1.5);s.stop(t+att+dur+.02)}
function tone(out,v,dur,type,f0,f1,dt=0,att=.002){const t=ac.currentTime+dt,o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(f0,t);o.frequency.exponentialRampToValueAtTime(f1,t+att+dur);env(g,t,v,att,dur);o.connect(g);g.connect(out);o.start(t);o.stop(t+att+dur+.02)}
/* salida con volumen, distancia y dirección respecto al jugador */
function bus(at,range){let v=CFG.vol*.6,pan=0,cut=18000;const h=G&&G.h;if(at&&h&&at!==h){const dx=at.x-h.x,dy=at.y-h.y,d=Math.hypot(dx,dy);if(d>range)return null;const k=1-d/range;v*=k*k;cut=600+k*k*12000;if(d>1)pan=(-dx*Math.sin(h.a)+dy*Math.cos(h.a))/d*.8}
const g=ac.createGain(),f=ac.createBiquadFilter();g.gain.value=v;f.type='lowpass';f.frequency.value=cut;g.connect(f);if(ac.createStereoPanner){const p=ac.createStereoPanner();p.pan.value=pan;f.connect(p);p.connect(mix)}else f.connect(mix);return g}
const GUNS={pistola:[.55,.11,3200,190,.09],smg:[.45,.08,4200,170,.06],rifle:[.65,.14,2800,140,.11],esco:[.9,.28,1800,100,.22],sniper:[1,.42,2400,80,.32]};
const SFX={
boom:o=>{nz(o,1,1.1,'lowpass',2200,70);tone(o,1,.7,'sine',110,28);nz(o,.6,.08,'highpass',1500,800);nz(o,.25,.9,'bandpass',600,200,.15,.05)},
c4:o=>{nz(o,1,2.4,'lowpass',3000,45);tone(o,1,1.6,'sine',90,22);tone(o,.6,.8,'triangle',60,25,.12);nz(o,.8,.12,'highpass',2000,700);nz(o,.3,1.8,'bandpass',900,120,.3,.1)},
flash:o=>{nz(o,.9,.18,'highpass',3000,1500);tone(o,.3,1.4,'sine',3600,3400,.03)},
smoke:o=>{nz(o,.2,.15,'lowpass',900,200);nz(o,.35,2,'highpass',2500,1200,.05,.15)},
throw:o=>{nz(o,.25,.04,'highpass',4000,3000);nz(o,.3,.2,'bandpass',500,1800,.08,.06)},
swing:o=>nz(o,.45,.14,'bandpass',600,3200,0,.04,2),
stab:o=>{nz(o,.6,.1,'lowpass',1400,200);tone(o,.5,.1,'sine',160,55)},
step:o=>{const r=.85+Math.random()*.3;nz(o,.6,.06,'lowpass',750*r,180);tone(o,.3,.05,'sine',95*r,50)},
jump:o=>nz(o,.2,.12,'bandpass',500,900,0,.02),
magout:o=>{nz(o,.35,.03,'bandpass',2600,2000,0,.002,4);nz(o,.2,.08,'bandpass',900,500,.06)},
magin:o=>{nz(o,.45,.04,'bandpass',1600,1100,0,.002,3);tone(o,.15,.05,'square',220,120)},
bolt:o=>{nz(o,.4,.03,'highpass',3000,2500);nz(o,.45,.04,'bandpass',2200,1500,.09,.002,4)},
hit:o=>tone(o,.22,.05,'triangle',1500,900),
head:o=>{tone(o,.3,.22,'sine',2350,2300);tone(o,.15,.15,'sine',3500,3450);nz(o,.2,.03,'highpass',3000,3000)},
hurt:o=>{tone(o,.5,.14,'sine',130,60);nz(o,.3,.09,'lowpass',900,250)},
beep:o=>tone(o,.28,.07,'square',1850,1850),
planted:o=>[0,.14,.28].forEach((t,i)=>tone(o,.22,.1,'square',900+i*300,900+i*300,t)),
win:o=>[523,659,784,1047].forEach((f,i)=>tone(o,.25,.28,'triangle',f,f,i*.11,.01)),
lose:o=>[392,330,262,196].forEach((f,i)=>tone(o,.25,.34,'triangle',f,f*.97,i*.15,.01))
};
function sfx(n,at,range=1100,gap=0){try{if(!CFG.vol||(FF&&(n=='step'||n=='beep')))return;audio();if(gap){const k=n+(at?at.idx:'');if(ac.currentTime-(sfxLast[k]||-9)<gap)return;sfxLast[k]=ac.currentTime}const o=bus(at,range);if(o)SFX[n](o)}catch(e){}}
function shotSnd(u){try{if(!CFG.vol)return;audio();const o=bus(u,1600);if(!o)return;const[v,d,c,f,b]=GUNS[u.gun]||GUNS.pistola,r=.94+Math.random()*.12;nz(o,v*.55,.03,'highpass',2500*r,1800);nz(o,v,d,'lowpass',c*r,220);tone(o,v*.8,b,'triangle',f*r,40);nz(o,v*.12,d*3,'bandpass',900,300,.04,.02);if(u.gun=='esco'){SFX.magin(bus(u,500)||o)}}catch(e){}}
/* pitidos de interfaz */
function snd(f,d){try{audio();const o=bus();tone(o,.12,Math.max(.03,d),'sine',Math.max(40,f),Math.max(40,f*.7))}catch(e){}}
/* pasos, recarga y cuenta atrás de la bomba */
function sndTick(dt){for(const u of G.us){const moved=u.sx==null?0:Math.hypot(u.x-u.sx,u.y-u.sy);u.sx=u.x;u.sy=u.y;if(!u.alive)continue;
if(moved<30&&!u.cr&&(u.jz||0)<1){u.walk=(u.walk||0)+moved;if(u.walk>48){u.walk=0;sfx('step',u,u.human?1100:480)}}
if(u===G.h){const r=u.rl||0,p=u.prl||0;if(r>0&&p<=0)sfx('magout');if(p>.8&&r<=.8&&r>0)sfx('magin');if(p>.3&&r<=.3&&r>0)sfx('bolt');u.prl=r}}
if(G.bomb&&G.phase=='live'){G.bomb.bp=(G.bomb.bp||0)-dt;if(G.bomb.bp<=0){G.bomb.bp=Math.max(.12,G.bomb.t/40);sfx('beep',G.bomb,2600)}}}
function banner(t,ms=2500){const b=$('bn');b.textContent=t;b.style.opacity=1;clearTimeout(b.h);b.h=setTimeout(()=>b.style.opacity=0,ms)}

function newMatch(){if(G){clr();G.us.forEach(u=>sc.remove(u.mesh))}const en=side=='CT'?'T':'CT';G={sc:{CT:0,T:0},rn:0,loss:{CT:0,T:0},hist:[],us:[],tr:[],feed:[],fx:[],bomb:null,drop:null,carrier:null,pp:0,df:0,need:10,phase:'',t:0,clock:0,gn:[],sm:[],dn:[],imp:[],pt:[],holes:[],heat:new Array(140).fill(0)};
const NN=NET.on?NET.n:5,gt=NET.guest;let bi=1;for(let i=0;i<NN*2;i++){const mine=i<NN,u={d:0,as:0,hsk:0,dm:0,hb:{},team:gt?(mine?NET.hostSide:side):(mine?side:en),human:gt?i==NN:i==0,remote:!!(NET.host&&i==NN),name:NET.on?((i==0||i==NN)?(i==0?NET.hostNick:NET.guestNick):names[bi++]):names[i],money:800,alive:false,k:0,x:0,y:0,a:0,pri:null,ar:0,kit:false,am:{},gun:'pistola',cd:0,rl:0,hf:0,fl:0,rt:0,ox:0,oy:0,g:{he:0,fl:0,sm:0},bl:0,kick:0,idx:i,sv:0,ep:0,spd:.8+Math.random()*.3};mkUnit(u);G.us.push(u)}
G.os=side;G.h=G.us[gt?NN:0];if(gt){G.phase='freeze';G.t=8;G.hot={CT:null,T:null};G.h.svSeen=G.h.epSeen=null;G.h.am={pistola:[12,36],knife:[1,0]};G.h.hp=60}else newRound()}
const GP={he:[300,'Granada frag'],fl:[200,'Flash'],sm:[300,'Humo']};
function buyI(u,k){if(NET.guest){NET.send({t:'buy',k});return}if(GP[k]){u.money-=GP[k][0];u.g[k]++;return}if(k=='ar'){u.money-=650;u.ar=100}else if(k=='kit'){u.money-=400;u.kit=true}else{u.money-=WP[k].p;u.pri=k;u.gun=k;u.am[k]=[WP[k].mag,WP[k].res]}}
function botBuy(u){const c=u.team=='CT',m=u.money,team=G.us.filter(t=>t.team==u.team),avg=team.reduce((a,t)=>a+t.money,0)/team.length,pr=G.rn==1||G.rn==8,
can=k=>u.money>=(k=='ar'?650:k=='kit'?400:GP[k]?GP[k][0]:WP[k].p),buy=k=>{if(can(k)){buyI(u,k);return true}return false};
if(pr){if(u.money>=650&&(Math.random()<.65||!c))buy('ar');else if(c)buy('kit');if(!u.g.fl)buy('fl');if(c&&!u.kit)buy('kit');return}
if(avg<2300&&m<3500&&Math.random()<.6){if(!u.ar&&m>=1300&&Math.random()<.35)buy('ar');return}
if(!u.pri){let w=null;if(m>=5400&&Math.random()<.25)w='sniper';else if(m>=3350)w='rifle';else if(m>=1100)w=Math.random()<.6?'smg':'esco';if(w)buy(w)}
if(!u.ar)buy('ar');if(c&&!u.kit)buy('kit');
for(const k of(c?['sm','fl','he']:['fl','he','sm']))if(!u.g[k]&&u.money>=GP[k][0]+400&&Math.random()<.65)buy(k)}
function newRound(){G.rn++;G.phase='freeze';G.t=8;G.bomb=null;G.drop=null;G.pp=0;G.df=0;clr();const c={CT:0,T:0};
G.us.forEach(u=>{if(!u.alive){u.pri=null;u.ar=0;u.kit=false;u.g={he:0,fl:0,sm:0}}u.bl=0;u.hb={};const s=spawn[u.team],n=c[u.team]++;u.x=s[0]+(n%3)*34;u.y=s[1]+(n/3|0)*34;u.gz=u.gzs=u.gzg=u.fz=gh(u.x,u.y);u.vz=0;u.jz=0;u.cl=null;u.alive=true;u.hp=60;u.pitch=0;u.cr=false;u.ads=false;u.a=Math.atan2(H/2-u.y,W/2-u.x);u.gun=u.pri||'pistola';u.am={pistola:[12,36],knife:[1,0]};if(u.pri)u.am[u.pri]=[WP[u.pri].mag,WP[u.pri].res];u.cd=u.rl=0;u.tgt=null;u.dest=null;u.visited=0;u.alT=0;u.burst=0;u.sd=1;u.planting=u.defusing=false;u.ox=Math.random()*80-40;u.oy=Math.random()*80-40;if(!u.human&&!u.remote)botBuy(u);u.sv++;u.ep++;u.rin=null});
const ts=G.us.filter(u=>u.team=='T'&&!u.human&&!u.remote);G.carrier=NET.on?(()=>{const tl=G.us.filter(u=>u.team=='T');return tl[Math.random()*tl.length|0]})():(G.h.team=='T'&&Math.random()<.35?G.h:ts[Math.random()*ts.length|0]);G.tsite=sites[Math.random()*2|0];let ci=0;
G.us.forEach(u=>u.site=u.team=='CT'?sites[ci++%2]:G.tsite);assignAI();
banner(`Ronda ${G.rn} · ${G.carrier===G.h?'¡Llevas la bomba!':'Fase de compra'}`);openBuy()}

function openBuy(){if(G.phase!='freeze'||!G.h.alive)return;const h=G.h;let s=`<h3 style="margin:0">Tienda · $${h.money}</h3><div class="gr">`;
for(const k in WP){if(k=='pistola'||WP[k].melee)continue;const w=WP[k];s+=`<button data-k="${k}" ${h.money<w.p||h.pri==k?'disabled':''}><b>${w.n}</b><small>$${w.p} · ${w.dsc}</small></button>`}
s+=`<button data-k="ar" ${h.money<650||h.ar>=100?'disabled':''}><b>Chaleco</b><small>$650</small></button>`;
if(h.team=='CT')s+=`<button data-k="kit" ${h.money<400||h.kit?'disabled':''}><b>Kit desactivación</b><small>$400</small></button>`;
for(const k in GP)s+=`<button data-k="${k}" ${h.money<GP[k][0]||h.g[k]?'disabled':''}><b>${GP[k][1]}</b><small>$${GP[k][0]}</small></button>`;$('buy').innerHTML=s+'</div><button class="big" data-k="ok">Listo</button>';$('buy').style.display='flex'}
const closeBuy=()=>$('buy').style.display='none';
$('buy').onclick=e=>{const b=e.target.closest('button');if(!b)return;if(b.dataset.k=='ok')return closeBuy();buyI(G.h,b.dataset.k);snd(500,.08);openBuy()};

function halftime(){side=side=='CT'?'T':'CT';const t=G.sc.CT;G.sc.CT=G.sc.T;G.sc.T=t;G.loss={CT:0,T:0};G.us.forEach(u=>{u.team=u.team=='CT'?'T':'CT';sc.remove(u.mesh);mkUnit(u);u.dl=0;u.money=800;u.alive=false;u.pri=null;u.ar=0;u.kit=false;u.g={he:0,fl:0,sm:0}});setTimeout(()=>banner('Cambio de bando',3000),60)}
function win(team,why){if(G.phase!='live')return;G.phase='end';NET.q({t:'win',team,why});G.t=4.5;G.sc[team]++;G.hist.push(team==side);setTimeout(()=>sfx(team==side?'win':'lose'),why=='La bomba ha explotado'?1400:250);if(team==side)earn(20,'Ronda ganada');const o=team=='CT'?'T':'CT';G.loss[o]++;G.loss[team]=0;
G.us.forEach(u=>u.money=Math.min(16000,u.money+(u.team==team?3250:1400+500*Math.min(G.loss[u.team]-1,4))));banner(`${team==side?'¡Ronda ganada!':'Ronda perdida'} · ${why}`,4000)}
function endMatch(){if(NET.host){NET.q({t:'end'});netHostSend()}run=false;if(document.pointerLockElement)document.exitPointerLock();const w=G.sc[side]>=8;{const t=SAVE.st=SAVE.st||{};t.played=(t.played||0)+1;if(w)t.won=(t.won||0)+1;t.k=(t.k||0)+(G.h.k||0);t.d=(t.d||0)+(G.h.d||0);t.hs=(t.hs||0)+(G.h.hsk||0);save()}earn(w?150:50,w?'Victoria en la partida':'Partida jugada');const rw=G.earned||0;$('end').innerHTML=`<h1>${w?'VICTORIA':'DERROTA'}</h1><div>CT ${G.sc.CT} - ${G.sc.T} T</div><div style="color:var(--m)">Tus eliminaciones: ${G.h.k}</div><div class="endsb">${sbHTML()}</div><div class="eb">${Object.entries(G.ebr||{}).map(e=>`<div>${e[0]}<b>+${e[1]}</b></div>`).join('')}<div class="et">Total<b>+${rw} 🪙</b></div></div><button class="big" id="rv">Revancha</button><button id="mn">Menú</button>`;$('end').style.display='flex';side=G.os;$('rv').onclick=()=>startGame(G.os);$('mn').onclick=()=>{$('end').style.display='none';show('menu')};if(NET.on)netEndUI()}

/* ---- sangre (v2: realista) ---- */
let BL=null;
function bloodInit(){if(BL)return BL;
const cv=n=>{const c=document.createElement('canvas');c.width=c.height=n;return c},rnd=Math.random;
const blob=(x,cx,cy,R,k)=>{const ph=[rnd()*7,rnd()*7,rnd()*7],am=[.22,.14,.09];x.beginPath();for(let i=0;i<=48;i++){const a=i/48*6.2832;let r=R;for(let h=0;h<3;h++)r*=1+am[h]*k*Math.sin(a*(h+2)+ph[h]);x[i?'lineTo':'moveTo'](cx+Math.cos(a)*r,cy+Math.sin(a)*r)}x.closePath();x.fill()};
const dot=(x,px,py,r)=>{x.beginPath();x.arc(px,py,r,0,7);x.fill()};
const tex=c=>{const t=new THREE.CanvasTexture(c);t.anisotropy=4;return t};
/* salpicadura direccional: mancha + gotas alargadas hacia +x */
const splat=()=>{const c=cv(128),x=c.getContext('2d');x.fillStyle='#8f0509';blob(x,40,64,9+rnd()*7,1);
for(let i=0;i<20;i++){const d=14+rnd()*i*3.4,a=(rnd()-.5)*(.9-i*.02),px=40+Math.cos(a)*d,py=64+Math.sin(a)*d,r=1+rnd()*(4-i*.12);
x.save();x.translate(px,py);x.rotate(a);x.beginPath();x.ellipse(0,0,r*(1.4+rnd()*1.8),r,0,0,7);x.fill();x.restore();if(rnd()<.35){x.beginPath();x.moveTo(px,py);x.lineTo(40+Math.cos(a)*(d-8),64+Math.sin(a)*(d-8));x.lineWidth=r*.8;x.strokeStyle='#8f0509';x.stroke()}}
for(let i=0;i<40;i++){const a=(rnd()-.5)*1.6,d=20+rnd()*66;x.globalAlpha=.8;dot(x,40+Math.cos(a)*d,64+Math.sin(a)*d,.5+rnd()*1.3)}
x.globalAlpha=.35;x.fillStyle='#d23a3a';dot(x,36,60,3);return tex(c)};
/* gota suelta al caer: pequeña mancha redonda con corona */
const drop=()=>{const c=cv(64),x=c.getContext('2d');x.fillStyle='#8a0408';blob(x,32,32,8+rnd()*6,1.6);for(let i=0;i<9;i++){const a=rnd()*7,d=14+rnd()*14;dot(x,32+Math.cos(a)*d,32+Math.sin(a)*d,.7+rnd()*1.6)}return tex(c)};
/* charco: forma irregular, borde más oscuro, centro profundo y reflejo húmedo */
const pool=()=>{const c=cv(256),x=c.getContext('2d');x.fillStyle='#4e0205';blob(x,128,128,92,1.15);for(let i=0;i<4;i++){const a=rnd()*7;blob(x,128+Math.cos(a)*40,128+Math.sin(a)*40,38+rnd()*24,1.5)}
for(let i=0;i<5;i++){const a=rnd()*7,d=88+rnd()*20;dot(x,128+Math.cos(a)*d,128+Math.sin(a)*d,3+rnd()*6)}
const g=x.createRadialGradient(128,128,4,128,128,86);g.addColorStop(0,'rgba(190,14,20,.8)');g.addColorStop(.55,'rgba(130,6,10,.55)');g.addColorStop(1,'rgba(60,0,3,0)');x.fillStyle=g;x.globalCompositeOperation='source-atop';x.fillRect(0,0,256,256);x.globalCompositeOperation='source-over';
const hl=x.createRadialGradient(98,92,1,98,92,34);hl.addColorStop(0,'rgba(255,200,200,.5)');hl.addColorStop(1,'rgba(255,200,200,0)');x.fillStyle=hl;x.save();x.translate(98,92);x.rotate(-.6);x.scale(1.6,.7);x.translate(-98,-92);x.fillRect(40,40,120,120);x.restore();return tex(c)};
/* mancha en pared con regueros */
const wall=()=>{const c=cv(128),x=c.getContext('2d');x.fillStyle='#7c0509';blob(x,64,34,16+rnd()*8,1.2);for(let i=0;i<14;i++){const a=rnd()*7,d=16+rnd()*30;dot(x,64+Math.cos(a)*d,34+Math.sin(a)*d*.8,1+rnd()*3.2)}
for(let i=0;i<4;i++){const px=48+rnd()*32,L=20+rnd()*70,w=1.8+rnd()*2.4;x.fillRect(px-w/2,34,w,L);dot(x,px,34+L,w*.95+.6)}return tex(c)};
const mat=(t,o=.93,col=0xffffff)=>new THREE.MeshBasicMaterial({map:t,transparent:true,opacity:o,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-4,color:col});
BL={geo:new THREE.PlaneGeometry(1,1).rotateX(-Math.PI/2),wgeo:new THREE.PlaneGeometry(1,1),pgeo:new THREE.SphereGeometry(1,5,4),
pmat:new THREE.MeshBasicMaterial({color:0xa5070c}),mist:new THREE.MeshBasicMaterial({color:0xc41018,transparent:true,opacity:.7}),
splat:[0,1,2,3].map(i=>mat(splat(),.95,[0xffffff,0xe8b0b0,0xffffff,0xcc8888][i])),drop:[0,1,2].map(()=>mat(drop(),.92)),pool:[0,1,2].map(()=>pool()),wall:[0,1,2].map(()=>mat(wall(),.9))};return BL}
function decal(x,y,size,mat,lift,rot){if(wallAt(x,y))return null;const m=new THREE.Mesh(BL.geo,mat);m.position.set(x*S,gh(x,y)*S+lift,y*S);m.rotation.y=rot==null?Math.random()*7:rot;m.scale.set(size*S,1,size*S);sc.add(m);const o={m};G.gore.push(o);if(G.gore.length>420)sc.remove(G.gore.shift().m);return o}
function wallDecal(x,y,z,a,size){const m=new THREE.Mesh(BL.wgeo,BL.wall[Math.random()*3|0]);m.position.set((x-Math.cos(a)*1.4)*S,z*S,(y-Math.sin(a)*1.4)*S);m.rotation.y=Math.atan2(-Math.cos(a),-Math.sin(a));m.scale.set(size*S,size*S,1);sc.add(m);G.gore.push({m});if(G.gore.length>420)sc.remove(G.gore.shift().m)}
function bloodTick(dt){bloodInit();G.bp=G.bp||[];G.gore=G.gore||[];G.bq=G.bq||[];const pick=a=>a[Math.random()*a.length|0],R=Math.random;
for(const h of G.bq){const hard=h.d>50,n=hard?22:12,P=new THREE.Vector3;
for(let i=0;i<n;i++){const big=i<n*.35,sp=(big?1.5:2.5)+R()*(hard?5:3.4),sd=(R()-.5)*.9,m=new THREE.Mesh(BL.pgeo,i%3?BL.pmat:BL.mist);m.position.set(h.x*S,h.z*S,h.y*S);sc.add(m);
const r=big?.017+R()*.012:.007+R()*.008;G.bp.push({m,r,vx:Math.cos(h.a+sd)*sp,vy:(R()-.25)*(hard?3.6:2.2),vz:Math.sin(h.a+sd)*sp,t:2.5,mist:i%3==0})}
for(let i=0;i<(hard?4:2);i++){const d=8+R()*(hard?85:50),a=h.a+(R()-.5)*.7;decal(h.x+Math.cos(a)*d,h.y+Math.sin(a)*d,(14+R()*(hard?30:16)),pick(BL.splat),.012+R()*.01,-a)}
if(hard&&R()<.7||R()<.2){for(let d=14;d<170;d+=9){const px=h.x+Math.cos(h.a)*d,py=h.y+Math.sin(h.a)*d;if(wallAt(px,py)){wallDecal(px,py,h.z+(R()-.5)*18,h.a,18+R()*(hard?26:14));break}}}}
G.bq=[];
if(G.bp.length>380)G.bp.splice(0,G.bp.length-380).forEach(p=>sc.remove(p.m));
G.bp=G.bp.filter(p=>{p.t-=dt;const m=p.m,py=m.position;p.vy-=9.8*dt;if(p.mist)p.vx*=1-1.8*dt,p.vz*=1-1.8*dt;py.x+=p.vx*dt;py.y+=p.vy*dt;py.z+=p.vz*dt;
const gx=py.x/S,gy=py.z/S,g=gh(gx,gy)*S;let dead=p.t<=0;
if(!dead&&py.y<=g+.01){dead=true;if(!p.mist&&R()<.7)decal(gx,gy,2.2+p.r*260,pick(BL.drop),.008+R()*.01,Math.atan2(p.vz,p.vx)*-1)}
else if(!dead&&wallAt(gx,gy))dead=true;
if(dead){sc.remove(m);return false}
const sp=Math.hypot(p.vx,p.vy,p.vz);m.scale.set(p.r*(p.mist?.8:1),p.r*(p.mist?.8:1),p.r*(1+Math.min(4,sp*.8)*(p.mist?.3:1)));m.lookAt(py.x+p.vx,py.y+p.vy,py.z+p.vz);return true});
for(const u of G.us){if(u.alive){u.pool=null;continue}if(u.hp>0)continue;
if(u.pool==null){const o=decal(u.x,u.y,8,new THREE.MeshBasicMaterial({map:pick(BL.pool),transparent:true,opacity:.97,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-6,color:0xff5a5a}),.02);u.pool=o||false;u.pt0=0;u.pa=0}
if(u.pool){u.pa+=dt;if(u.pt0<1){u.pt0=Math.min(1,u.pt0+dt/9);const e=1-Math.pow(1-u.pt0,3),s=(8+54*e)*S;u.pool.m.scale.set(s*1.08,1,s*.92)}
const k=Math.min(1,u.pa/40),c=u.pool.m.material.color;c.setRGB(1-.42*k,.35-.12*k,.35-.12*k)}}}
/* salpicaduras en la pantalla: manchas irregulares que resbalan */
function screenBlood(d){const dm=$('dm');if(!dm)return;const n=Math.min(5,1+d/16|0);for(let i=0;i<n;i++){const e=document.createElement('div'),s=60+Math.random()*120,side=Math.random()<.5,edge=Math.random()*25,pos=Math.random()*65;
let bg=[];for(let k=0;k<12;k++){const R=k?s*(.03+Math.random()*.08):s*.3,px=k?10+Math.random()*80:50,py=k?10+Math.random()*80:50;bg.push(`radial-gradient(circle ${R.toFixed(1)}px at ${px.toFixed(1)}% ${py.toFixed(1)}%,rgba(${k?110:150},0,8,.95) 0%,rgba(${k?110:150},0,8,.95) 72%,rgba(60,0,3,.9) 86%,rgba(60,0,3,0) 100%)`)}
e.className='hud';e.style.cssText=`position:absolute;pointer-events:none;width:${s}px;height:${s}px;${side?'left':'right'}:${edge}%;top:${pos}%;background:${bg};border-radius:${40+Math.random()*20}% ${40+Math.random()*20}% ${40+Math.random()*20}% ${40+Math.random()*20}%;z-index:1`;
const dr=document.createElement('div');dr.style.cssText=`position:absolute;left:${35+Math.random()*30}%;top:55%;width:${5+Math.random()*5}px;height:${40+Math.random()*60}%;border-radius:0 0 8px 8px;background:linear-gradient(rgba(110,0,6,.95),rgba(80,0,4,.95))`;e.appendChild(dr);
dm.parentNode.insertBefore(e,dm);e.animate([{opacity:1,transform:'translateY(0)'},{opacity:1,offset:.5},{opacity:0,transform:`translateY(${70+Math.random()*90}px)`}],{duration:4600,easing:'ease-in',fill:'forwards'});setTimeout(()=>e.remove(),4700)}}
function dmg(e,by,d,hs){if(NET.guest){if(by===G.h&&e.team!=by.team&&e.alive){by.hmk=.15;sfx(hs?'head':'hit',null,0,.04);NET.send({t:'hit',e:e.idx,d:Math.round(d*10)/10,hs:hs?1:0})}return}const was=e.alive;if(by.human&&e.team!=by.team)by.hmk=.15;if(!e.human&&e.alive){e.alT=1.5;e.alA=Math.atan2(by.y-e.y,by.x-e.x)}if(e.ar>0&&!(by.human&&!e.human&&by.ar<=0)){e.ar=Math.max(0,e.ar-d*.5);d*=hs?.9:.5}if(by.team!=e.team){const q=Math.max(0,Math.min(e.hp,d));by.dm+=q;e.hb[by.idx]=(e.hb[by.idx]||0)+q}e.hp-=d;e.hf=.15;if(was&&d>0){G.bq.push({x:e.x,y:e.y,z:(e.gz||0)+(hs?36:24),a:Math.atan2(e.y-by.y,e.x-by.x),d});if(e.human)screenBlood(d);NET.q({t:'bl',e:e.idx,x:e.x,y:e.y,z:(e.gz||0)+(hs?36:24),a:Math.atan2(e.y-by.y,e.x-by.x),d})}if(by.human&&e.team!=by.team)sfx(hs?'head':'hit',null,0,.04);if(e.human)sfx('hurt',null,0,.08);
if(e.hp<=0){e.alive=false;e.hp=0;e.d++;G.hot[e.team]={x:by.x,y:by.y,t:G.clock};if(by.team!=e.team){by.k++;if(hs)by.hsk++;G.us.forEach(a=>{if(a!==by&&a.team==by.team&&e.hb[a.idx]>=20)a.as++})}if(by.human&&e.team!=by.team)earn(by.gun=='knife'?45:hs?35:25,by.gun=='knife'?'Eliminación con cuchillo':hs?'Headshot':'Eliminación');if(by.remote&&e.team!=by.team)NET.q({t:'earn',a:by.gun=='knife'?45:hs?35:25,l:by.gun=='knife'?'Eliminación con cuchillo':hs?'Headshot':'Eliminación'});by.money=Math.min(16000,by.money+300);G.feed.unshift({t:5,s:`${by.name} ${hs?'⌖':'▸'} ${e.name}`,c:by.team=='CT'?'var(--ct)':'var(--tt)'});G.feed.length=Math.min(G.feed.length,4);NET.q({t:'fd',s:G.feed[0].s,c:G.feed[0].c});
if(e===G.carrier){G.drop={x:e.x,y:e.y};G.carrier=null}if(e===G.h)banner('Has muerto · espectando',2500)}}
function throwG(u,k){if(NET.guest){if(u===G.h&&u.alive&&G.phase=='live'&&u.g[k])NET.send({t:'gr',k});return}if(!u.alive||G.phase!='live'||!u.g[k])return;u.g[k]--;const c=Math.cos(u.a),s=Math.sin(u.a);G.gn.push({id:++NID,x:u.x+c*16,y:u.y+s*16,vx:c*400,vy:s*400,t:k=='fl'?1.3:k=='sm'?1.1:1.7,k,own:u});sfx('throw',u,700)}
function boom(o){if(o.k=='sm'){G.sm.push({id:++NID,x:o.x,y:o.y,t:14,age:0});sfx('smoke',o,1300);return}
if(o.k=='fl'){fxp({x:o.x,y:o.y,t:.4,c:0xffffff},'fl');G.us.forEach(u=>{if(!u.alive)return;const d=Math.hypot(u.x-o.x,u.y-o.y);if(d<500&&los(o,u)){const f=Math.abs(angd(u.a,Math.atan2(o.y-u.y,o.x-u.x)))<1.3?1:.35;u.bl=Math.max(u.bl,(3.2-d/250)*f)}});sfx('flash',o,1600);return}
fxp({x:o.x,y:o.y,t:0},'he');sfx('boom',o,2200);G.us.forEach(u=>{const d=Math.hypot(u.x-o.x,u.y-o.y);if(u.alive&&d<170&&los(o,u))dmg(u,o.own,110*(1-d/170),false)})}
function melee(u,gun){if(u.cd>0)return;u.cd=gun.rate;u.fl=.2;u.swd=-(u.swd||1);if(NET.on)netMelee(u);let hit=false;
for(const e of G.us){if(!e.alive||e.team==u.team)continue;const dx=e.x-u.x,dy=e.y-u.y,d=Math.hypot(dx,dy);if(d>gun.rng+8||Math.abs(angd(u.a,Math.atan2(dy,dx)))>.9||Math.abs((e.gz||0)-(u.gz||0))>14||!los(u,e))continue;
const back=Math.abs(angd(e.a,u.a))<1,dd=back?200:70;hit=true;if(u.human)G.dn.push({x:e.x,y:e.y,z:(e.gz||0)+24,txt:dd,zn:back?'cabeza':'pecho',t:1.1});dmg(e,u,dd,false);break}
sfx('swing',u,600);if(hit)sfx('stab',u,600)}
/* hitboxes 3D pegadas a las articulaciones del modelo: siguen agacharse, saltar y andar */
function rayUnits(u,o,d,max){const ray=new THREE.Ray(o,d),A=new THREE.Vector3(),B=new THREE.Vector3(),P=new THREE.Vector3();let best=null;
for(const e of G.us){if(!e.alive||e.team==u.team||!e.mesh)continue;e.mesh.position.set(e.x*S,e.gzs*S,e.y*S);e.mesh.rotation.y=-e.a-Math.PI/2;e.mesh.updateMatrixWorld(true);let head=null,body=null;
const cap=(j,a,b,r,zn)=>{A.set(...a).applyMatrix4(j.matrixWorld);B.set(...b).applyMatrix4(j.matrixWorld);let q;if(A.distanceToSquared(B)<1e-6){q=ray.distanceSqToPoint(A);ray.closestPointToPoint(A,P)}else q=ray.distanceSqToSegment(A,B,P);if(q>r*r)return;const t=Math.max(0,o.distanceTo(P)-Math.sqrt(r*r-q)),h={e,t,zn};if(zn=='cabeza')head=h;else if(!body||t<body.t)body=h};
cap(e.hd,[0,.02,0],[0,.02,0],.18,'cabeza');
[-.09,.09].forEach(x=>cap(e.tor,[x,.1,0],[x,.48,0],.17,'pecho'));cap(e.hip,[-.1,.02,0],[.1,.02,0],.15,'pecho');
for(let i=0;i<2;i++){cap(e.sh[i],[0,0,0],[0,-.3,0],.085,'pecho');cap(e.el[i],[0,0,0],[0,-.33,0],.07,'pecho');
cap(e.th[i],[0,-.04,0],[0,-.44,0],.11,'pies');cap(e.kn[i],[0,0,0],[0,-.4,0],.09,'pies');cap(e.kn[i],[0,-.42,0],[0,-.42,-.14],.08,'pies')}
const h=head&&(!body||head.t<=body.t+.12)?head:body;if(h&&h.t<max&&(!best||h.t<best.t))best=h}
return best}
const RL={pistola:1.6,smg:2.1,esco:2.8,rifle:2.5,sniper:3},DRW={pistola:.35,smg:.5,esco:.6,rifle:.7,sniper:1,knife:.25};
function shoot(u){const gun=WP[u.gun],am=u.am[u.gun];if(gun.melee)return melee(u,gun);if(u.cd>0||u.rl>0)return;if(am[0]<=0){if(am[1]>0)u.rl=RL[u.gun];return}
am[0]--;u.sn=G.clock-(u.ls||-9)<gun.rate+.22?u.sn+1:0;u.ls=G.clock;u.cd=gun.rate;u.fl=.06;u.burst=Math.min(8,(u.burst||0)+1);const NEV=[];const bl=BD[dif],bs=u.human?0:bl.bs*(.5+(u.mvd||0))*(1+u.burst*.06)*(u.cr?.7:1);
const hc=u.human&&ready,ba=hc?-cam.rotation.y-Math.PI/2:u.a,pt=hc?cam.rotation.x:(u.pitch||0),ox=hc?cam.position.x/S:u.x,oy=hc?cam.position.z/S:u.y;

G.us.forEach(e=>{if(e.alive&&e.team!=u.team&&!e.human&&Math.hypot(e.x-u.x,e.y-u.y)<650){e.alT=1.5;e.alA=Math.atan2(u.y-e.y,u.x-e.x);if(!e.tgt&&Math.random()<.4)e.inv={x:u.x,y:u.y,t:G.clock+6}}});
for(let p=0;p<(gun.pel||1);p++){me=u.human||u.remote,q=p*1.2566,pr_=p?.035:0,a=me?ba+Math.cos(q)*pr_:ba+(u.ae||0)+(Math.random()-.5)*2*(gun.sp+bs),pp=me?pt+Math.sin(q)*pr_:pt,ez=hc?cam.position.y/S:(u.gz||0)+28,r=gun.rng,dT=u.tgt?Math.max(1,Math.hypot(u.tgt.x-u.x,u.tgt.y-u.y)):1,sl=(u.human||!u.tgt)?0:((u.tgt.gz||0)+24-ez)/dT+(Math.random()-.5)*1.2*(u.em||0);let x=ox,y=oy,e=null,len=0,z=0,kind='';
let hb=null,hl=0;if(u.human){const d=new THREE.Vector3(Math.cos(a),Math.tan(pp),Math.sin(a)),k=d.length();hb=rayUnits(u,new THREE.Vector3(ox*S,ez*S,oy*S),d.divideScalar(k),r*S*k);if(hb)hl=hb.t/k/S}
for(;len<r;len+=4){x=ox+Math.cos(a)*len;y=oy+Math.sin(a)*len;const on=hb&&len>=hl;if(on){len=hl;x=ox+Math.cos(a)*len;y=oy+Math.sin(a)*len}z=u.human?ez+Math.tan(pp)*len:ez+sl*len+(Math.random()-.5)*10;const gg=gh(x,y);if(z<=gg){z=gg;kind='floor';break}const w=wallAt(x,y);if(w&&z<=w.hh&&!(w.win&&z>=w.base+w.win[0]&&z<=w.base+w.win[1])){kind='wall';break}if(on){e=hb.e;kind='body';break}if(!u.human)e=G.us.find(t=>t.alive&&t.team!=u.team&&Math.hypot(t.x-x,t.y-y)<11&&z>(t.gz||0)&&z<(t.gz||0)+(t.cr?27:38));if(e){kind='body';break}}
let mx=ox+Math.cos(ba)*18-Math.sin(ba)*4,my=oy+Math.sin(ba)*18+Math.cos(ba)*4,mz=ez-5;
if(hc){const g=guns[u.gun];g.updateWorldMatrix(true,true);const v=g.userData.fl.getWorldPosition(new THREE.Vector3());mx=v.x/S;my=v.z/S;mz=v.y/S}
G.tr.push({x1:mx,y1:my,x2:x,y2:y,z1:mz,z2:Math.max(.5,z),t:.08});if(kind&&(u.human||Math.hypot(x-G.h.x,y-G.h.y)<500))G.imp.push({x,y,z:Math.max(.3,z),k:kind,a:ba});NEV.push([G.tr[G.tr.length-1],kind?{x,y,z:Math.max(.3,z),k:kind,a:ba}:null]);
if(e){const k=e.cr?.7:1;let zn;if(u.human){zn=hb.zn}else{const q=Math.random();zn=q<.04?'cabeza':q<.2?'pies':'pecho'}
const m=zn=='cabeza'?(u.human?ZM.cabeza:2.5):ZM[zn],dd=gun.d*m*(1-.35*len/r)*(u.human?1:BD[dif].dm);
if(u.human)G.dn.push({x,y,z,txt:Math.round(dd),zn,t:1.1});dmg(e,u,dd,zn=='cabeza')}}
if(u.human)u.kick=Math.min(.1,(u.kick||0)+.015);if(NET.on)netShot(u,NEV);shotSnd(u);if(am[0]==0&&am[1]>0)u.rl=RL[u.gun]}
function mvU(u,dx,dy){if(u.cl)return;const fz=u.fz==null?gh(u.x,u.y):u.fz,nx=u.x+dx;
if(u.human){if(!blockedAt(nx,u.y,fz))u.x=nx;if(!blockedAt(u.x,u.y+dy,fz))u.y+=dy;climb(u,dx,dy);return}if(!hitW(nx,u.y,11)&&gh(nx,u.y)<=fz+7)u.x=nx;const ny=u.y+dy;if(!hitW(u.x,ny,11)&&gh(u.x,ny)<=fz+7)u.y=ny}

function fixP(d){const ok=(x,y)=>x>40&&y>40&&x<W-40&&y<H-40&&!blk[(y/CS|0)*GW+(x/CS|0)];if(ok(d.x,d.y))return d;for(let r=25;r<300;r+=25)for(let a=0;a<6.28;a+=.6){const x=d.x+Math.cos(a)*r,y=d.y+Math.sin(a)*r;if(ok(x,y)){d.x=x;d.y=y;return d}}return d}
/* ---- red de nodos (waypoints): o=abierto, c=cobertura, s=sitio, t=túnel, p=posición elevada ---- */
let ND=[],N={},NG=[],STAGE=[[],[]],LURK=[[],[]],MIDN=[],HUBS=[];
function buildGraph(){const d0=field(spawn.CT[0]+10,spawn.CT[1]+10),ci=(x,y)=>(y/CS|0)*GW+(x/CS|0);
const inTun=(x,y)=>TUN.some(t=>t.ns?(x>t.x&&x<t.x+t.w&&y>t.y&&y<t.y+t.l):(x>t.x&&x<t.x+t.l&&y>t.y&&y<t.y+t.w)),nearProp=(x,y)=>walls.some(w=>w[4]&&w[4]!='B'&&w[4]!='V'&&Math.hypot(w[0]+w[2]/2-x,w[1]+w[3]/2-y)<62);
sites.forEach(q=>{N[q.n]=ND.length;ND.push([q.x,q.y,'s'])});
for(let y=60;y<H-20;y+=100)for(let x=60;x<W-20;x+=100){const i=ci(x,y);if(blk[i]||d0[i]<0||sites.some(q=>Math.hypot(q.x-x,q.y-y)<80))continue;ND.push([x,y,gh(x,y)>5?'p':inTun(x,y)?'t':nearProp(x,y)?'c':'o'])}
const n=ND.length,Dm=[];
for(let i=0;i<n;i++){const f=field(ND[i][0],ND[i][1]);Dm[i]=ND.map(q=>{const v=f[(q[1]/CS|0)*GW+(q[0]/CS|0)];return v<0?1e9:v*CS})}
NG=ND.map(()=>[]);const link=(i,j)=>{if(i==j||Dm[i][j]>=1e9||NG[i].some(e=>e.j==j))return;NG[i].push({j,d:Dm[i][j]});NG[j].push({j:i,d:Dm[i][j]})};
for(let i=0;i<n;i++)ND.map((_,j)=>j).filter(j=>j!=i).sort((a,b)=>Dm[i][a]-Dm[i][b]).slice(0,5).forEach(j=>link(i,j));
const comp=ND.map((_,i)=>i),fnd=i=>comp[i]==i?i:(comp[i]=fnd(comp[i]));NG.forEach((l,i)=>l.forEach(e=>{comp[fnd(i)]=fnd(e.j)}));
for(let it=0;it<n;it++){let b=null;for(let i=0;i<n;i++)for(let j=i+1;j<n;j++)if(fnd(i)!=fnd(j)&&Dm[i][j]<1e9&&(!b||Dm[i][j]<Dm[b[0]][b[1]]))b=[i,j];if(!b)break;link(b[0],b[1]);comp[fnd(b[0])]=fnd(b[1])}
const dS=(i,q)=>Math.hypot(ND[i][0]-q.x,ND[i][1]-q.y),ids=ND.map((_,i)=>i).filter(i=>i>=sites.length);
sites.forEach((q,k)=>{STAGE[k]=ids.filter(i=>dS(i,q)>70&&dS(i,q)<320);LURK[1-k]=ids.filter(i=>dS(i,q)>150&&dS(i,q)<480)});
const cx=1200,cy=850;MIDN=ids.filter(i=>Math.hypot(ND[i][0]-cx,ND[i][1]-cy)<330);HUBS=ids.filter(i=>{const d=Math.hypot(ND[i][0]-cx,ND[i][1]-cy);return d>300&&d<620})}
buildGraph();
const nodeP=i=>({x:ND[i][0],y:ND[i][1],gz:gh(ND[i][0],ND[i][1]),cr:ND[i][2]=='c'});
function nearNode(x,y){let b=0,bd=1e9;for(let i=0;i<ND.length;i++){const d=Math.hypot(ND[i][0]-x,ND[i][1]-y);if(d<bd){bd=d;b=i}}return b}
function hashN(u,i,j){const h=Math.imul(i+1,73856093)^Math.imul(j+1,19349663)^Math.imul(u.idx+1,83492791)^Math.imul(G.rn+1,-1640531535);return((h>>>0)%1000)/1000}
/* Dijkstra con ruido individual y penalización por rutas ya usadas por compañeros => cada bot sale por un camino distinto */
function planPath(u,goal,avoid,quiet){const n=ND.length,start=nearNode(u.x,u.y),dist=new Array(n).fill(1e9),prev=new Array(n).fill(-1),done=new Array(n).fill(false);dist[start]=0;
for(let it=0;it<n;it++){let a=-1,b=1e9;for(let i=0;i<n;i++)if(!done[i]&&dist[i]<b){b=dist[i];a=i}if(a<0)break;done[a]=true;if(a==goal)break;
for(const e of NG[a]){const key=a<e.j?a+'-'+e.j:e.j+'-'+a;const c=quiet?e.d:e.d*(1+.9*hashN(u,a,e.j))*(1+(G.use[u.team+key]||0)*.5)+(avoid&&avoid.has(key)?600:0);if(dist[a]+c<dist[e.j]){dist[e.j]=dist[a]+c;prev[e.j]=a}}}
const path=[];let c=goal;if(prev[c]<0&&c!=start)return[goal];while(c>=0){path.unshift(c);c=prev[c]}
if(!quiet)for(let k=0;k+1<path.length;k++){const a=path[k],b=path[k+1],key=a<b?a+'-'+b:b+'-'+a;G.use[u.team+key]=(G.use[u.team+key]||0)+1}
return path}
function pickFrom(u,list){const used=new Set(G.us.filter(t=>t!==u&&t.alive&&t.team==u.team&&t.goal!=null).map(t=>t.goal)),ids=list.map(n=>typeof n=='number'?n:N[n]),free=ids.filter(i=>!used.has(i)),a=free.length?free:ids;return a[Math.random()*a.length|0]}
function go(u,goal,avoid){u.path=planPath(u,goal,avoid);u.pi=0;u.goal=goal;u.mode='go';u.arr=false}
function walkTo(u,x,y,dt,k){const a=follow(u,x,y);if(a==null)return[0,0];u.la=a;u.a=turn(u.a,a,6*dt);return[Math.cos(a)*(k||1),Math.sin(a)*(k||1)]}
function followPath(u,dt){if(!u.path||u.pi>=u.path.length)return null;const nd=ND[u.path[u.pi]],d=Math.hypot(nd[0]-u.x,nd[1]-u.y);
if(d<30){u.pi++;u.stk=0;return u.pi>=u.path.length?null:[0,0]}
u.stk=(u.stk||0)+dt;if(u.stk>3){u.stk=0;if(Math.hypot(u.x-(u.lx||0),u.y-(u.ly||0))<10){u.pi++;return[0,0]}u.lx=u.x;u.ly=u.y}
return walkTo(u,nd[0],nd[1],dt,1)}
function holdPos(u,dt,fx,fy){if(!u.arr){u.arr=true;u.ba=Math.atan2(fy-u.y,fx-u.x);u.scan=Math.random()*6}if(u.goal!=null&&ND[u.goal]&&ND[u.goal][2]=='c')u.cr=true;u.scan+=dt;u.a=turn(u.a,u.ba+Math.sin(u.scan*.8+u.idx)*.9,1.6*dt);return[0,0]}
function threatNear(team,x,y,rad){return G.us.some(e=>e.alive&&e.team!=team&&Math.hypot(e.x-x,e.y-y)<rad&&G.us.some(m=>m.alive&&m.team==team&&Math.hypot(m.x-e.x,m.y-e.y)<750&&los(m,e)))}
/* ---- ATACANTES (T) ---- */
function planCarrier(u){const si=G.tsite==sites[0]?0:1;u.site=G.tsite;u.stage=pickFrom(u,STAGE[si]);go(u,u.stage)}
function carrierAI(u,dt,site){
if(u.mode=='go'){const v=followPath(u,dt);if(v)return v;u.mode='stage';u.stageT=G.clock;u.arr=false}
if(u.mode=='stage'){const near=G.us.some(t=>t!==u&&t.alive&&t.team=='T'&&Math.hypot(t.x-site.x,t.y-site.y)<230),clear=!threatNear('T',site.x,site.y,380),el=G.clock-u.stageT;
if(clear&&el>4&&(near||el>22))u.mode='plant';else return holdPos(u,dt,site.x,site.y)}
if(u.mode=='plant'){if(threatNear('T',site.x,site.y,340)){go(u,u.stage);return[0,0]}
const px=site.x+Math.cos(u.idx*1.7)*28,py=site.y+Math.sin(u.idx*1.7)*28;if(!inSite(u)&&Math.hypot(px-u.x,py-u.y)>22)return walkTo(u,px,py,dt,1);u.planting=true;return[0,0]}
return[0,0]}
function tExecute(u,dt){
if(!G.carrier&&G.drop){const f=G.us.filter(t=>t.alive&&t.team=='T'&&!t.human&&!t.remote).sort((a,b)=>Math.hypot(a.x-G.drop.x,a.y-G.drop.y)-Math.hypot(b.x-G.drop.x,b.y-G.drop.y))[0];if(f===u)return walkTo(u,G.drop.x,G.drop.y,dt,1)}
if(u===G.carrier&&u.role!='carry'){u.role='carry';planCarrier(u)}
const site=G.tsite,si=site==sites[0]?0:1;
if(u.role=='carry')return carrierAI(u,dt,site);
if(u.mode=='go'){const v=followPath(u,dt);if(v)return v;u.mode='hold';u.holdT=(u.role=='lurk'?15:u.role=='entry'?6:8)+Math.random()*9;u.arr=false}
if(u.mode=='hold'){u.holdT-=dt;if(u.holdT>0)return holdPos(u,dt,site.x,site.y);const list=STAGE[si];
if(u.role=='entry')go(u,Math.random()<.4?N[si?'B':'A']:pickFrom(u,list));else if(u.role=='lurk'){u.role='support';go(u,pickFrom(u,list))}else go(u,pickFrom(u,u.role=='flank'?list.concat([si?'B':'A']):list))}
return[0,0]}
function assignPost(u){const b=G.bomb,bp={x:b.x,y:b.y,gz:gh(b.x,b.y),cr:false},used=new Set(G.us.filter(t=>t!==u&&t.alive&&t.team=='T'&&t.goal!=null).map(t=>t.goal));let c=[];
for(let i=0;i<ND.length;i++){const d=Math.hypot(ND[i][0]-b.x,ND[i][1]-b.y);if(d>90&&d<430&&!used.has(i)&&los(nodeP(i),bp))c.push(i)}
if(!c.length)c=[nearNode(b.x+Math.cos(u.idx*1.3)*120,b.y+Math.sin(u.idx*1.3)*120)];go(u,c[Math.random()*c.length|0])}
function tPost(u,dt){const b=G.bomb;if(u.postFor!==b){u.postFor=b;assignPost(u);u.rush=Math.random()<.6}
if(G.df>0&&u.rush&&Math.hypot(u.x-b.x,u.y-b.y)<650&&u.hp>15)return walkTo(u,b.x,b.y,dt,1);
if(u.mode=='go'){const v=followPath(u,dt);if(v)return v;u.mode='hold';u.holdT=6+Math.random()*8;u.arr=false}
if(u.mode=='hold'){u.holdT-=dt;if(u.holdT>0)return holdPos(u,dt,b.x,b.y);assignPost(u)}
return[0,0]}
/* ---- DEFENSORES (CT) ---- */
function ctNext(u){if(u.role=='holdA')return pickFrom(u,STAGE[0]);if(u.role=='holdB')return pickFrom(u,STAGE[1]);if(u.role=='mid')return pickFrom(u,MIDN);return pickFrom(u,HUBS)}
function ctDefend(u,dt){const h=G.hot.CT;
if(u.role=='rot'&&h&&G.clock-h.t<18&&G.clock-(u.rotT||-99)>14){const si=Math.hypot(h.x-sites[0].x,h.y-sites[0].y)<Math.hypot(h.x-sites[1].x,h.y-sites[1].y)?0:1;go(u,pickFrom(u,STAGE[si]));u.rotT=G.clock}
if(u.mode=='go'){const v=followPath(u,dt);if(v)return v;u.mode='hold';u.holdT=12+Math.random()*20;u.arr=false}
if(u.mode=='hold'){u.holdT-=dt;if(u.holdT>0)return holdPos(u,dt,spawn.T[0],spawn.T[1]);go(u,ctNext(u))}
return[0,0]}
function ctStage(u){const b=G.bomb,bp={x:b.x,y:b.y,gz:gh(b.x,b.y),cr:false},used=new Set(G.us.filter(t=>t!==u&&t.alive&&t.team=='CT'&&t.goal!=null).map(t=>t.goal));let c=[];
for(let i=0;i<ND.length;i++){const d=Math.hypot(ND[i][0]-b.x,ND[i][1]-b.y);if(d>150&&d<470&&!used.has(i)&&los(nodeP(i),bp))c.push(i)}
if(!c.length)for(let i=0;i<ND.length;i++){const d=Math.hypot(ND[i][0]-b.x,ND[i][1]-b.y);if(d>120&&d<520&&!used.has(i))c.push(i)}
if(!c.length)c=[nearNode(b.x,b.y)];go(u,c[Math.random()*c.length|0])}
function ctRetake(u,dt){const b=G.bomb;if(u.retFor!==b){u.retFor=b;ctStage(u)}
if(!G.defuser||!G.defuser.alive||G.defuser.team!='CT'){const cs=G.us.filter(t=>t.alive&&t.team=='CT'&&!t.human&&!t.remote).sort((a,c)=>(c.kit?1:0)-(a.kit?1:0)||Math.hypot(a.x-b.x,a.y-b.y)-Math.hypot(c.x-b.x,c.y-b.y));G.defuser=cs[0]||null}
const d=Math.hypot(u.x-b.x,u.y-b.y);
if(!u.saved&&b.t<6&&G.df<=0&&d>200){const far=ND.map((n,i)=>i).filter(i=>Math.hypot(ND[i][0]-b.x,ND[i][1]-b.y)>600);if(far.length)go(u,far[Math.random()*far.length|0]);u.saved=true}
if(G.defuser===u&&!u.saved){const need=u.kit?5:10,crit=b.t<need+d/130+7,safe=!threatNear('CT',b.x,b.y,420);
if(d<40&&(safe||crit||u.d0)){u.defusing=true;u.d0=true;return[0,0]}
if(u.mode=='go'){const v=followPath(u,dt);if(v&&!crit)return v;u.mode=crit?'rush':'hold';u.arr=false}
if(u.mode=='hold'&&(safe||crit))u.mode='rush';
if(u.mode=='rush'){if(!safe&&!crit&&d>140)u.mode='hold';else return walkTo(u,b.x,b.y,dt,1)}
return holdPos(u,dt,b.x,b.y)}
if(u.mode=='go'){const v=followPath(u,dt);if(v)return v;u.mode='hold';u.arr=false}
return holdPos(u,dt,b.x,b.y)}
function botNav(u,dt){const c=u.team=='CT';u.planting=u.defusing=false;
if(u.inv&&!G.bomb&&G.clock<u.inv.t&&u!==G.carrier){if(Math.hypot(u.inv.x-u.x,u.inv.y-u.y)>70)return walkTo(u,u.inv.x,u.inv.y,dt,.8);u.inv=null}
if(G.bomb)return c?ctRetake(u,dt):tPost(u,dt);
return c?ctDefend(u,dt):tExecute(u,dt)}
function assignAI(){G.use={};G.hot={CT:null,T:null};G.defuser=null;
G.us.forEach(u=>{u.mode=null;u.path=null;u.goal=null;u.pi=0;u.postFor=null;u.retFor=null;u.inv=null;u.saved=false;u.d0=false;u.rush=null;u.stk=0;u.lx=u.x;u.ly=u.y;u.delay=Math.random()*2.5;u.arr=false;u.role=null});
const si=G.tsite==sites[0]?0:1,sn=si?'B':'A',lurkN=LURK[si];
const tb=G.us.filter(u=>u.team=='T'&&!u.human&&!u.remote),others=tb.filter(u=>u!==G.carrier),roles=['entry','entry','support','flank','lurk'].sort(()=>Math.random()-.5);
others.forEach((u,i)=>{u.role=roles[i%roles.length]});G.carrier.role='carry';
tb.forEach(u=>{u.site=G.tsite;if(u.role=='carry')planCarrier(u);else if(u.role=='entry')go(u,N[sn]);else if(u.role=='support')go(u,pickFrom(u,STAGE[si]));
else if(u.role=='flank'){const g=pickFrom(u,STAGE[si]),qp=planPath(u,N[sn],null,true),av=new Set();for(let k=0;k+1<qp.length;k++){const a=qp[k],b=qp[k+1];av.add(a<b?a+'-'+b:b+'-'+a)}go(u,g,av)}
else go(u,pickFrom(u,lurkN))});
const cb=G.us.filter(u=>u.team=='CT'&&!u.human&&!u.remote),cr=['holdA','holdB'].concat(['mid','rot','rot'].sort(()=>Math.random()-.5)).slice(0,cb.length).sort(()=>Math.random()-.5);
cb.forEach((u,i)=>{u.role=cr[i];if(u.role=='holdA')go(u,pickFrom(u,STAGE[0]));else if(u.role=='holdB')go(u,pickFrom(u,STAGE[1]));else if(u.role=='mid')go(u,pickFrom(u,MIDN));else go(u,pickFrom(u,HUBS))})}
function upd(u,dt){if(u.remote)return updRemote(u,dt);if(!u.alive)return;vert(u,dt);u.cd-=dt;u.hf-=dt;u.fl-=dt;u.bl=Math.max(0,u.bl-dt);u.hmk=(u.hmk||0)-dt;u.burst=Math.max(0,(u.burst||0)-dt*5);u.alT=(u.alT||0)-dt;if(u.ads&&u.rl>0)u.ads=false;
if(u.rl>0){u.rl-=dt;if(u.rl<=0){const am=u.am[u.gun],n=Math.min(WP[u.gun].mag-am[0],am[1]);am[0]+=n;am[1]-=n}}
let mx=0,my=0,fire=false;
if(u.human){let sx=0,sy=0;if(st.l){sx=(st.l.x-st.l.x0)/45;sy=(st.l.y-st.l.y0)/45;const l=Math.hypot(sx,sy);if(l>1){sx/=l;sy/=l}}
sx+=(keys.d?1:0)-(keys.a?1:0);sy+=(keys.s?1:0)-(keys.w?1:0);const l=Math.hypot(sx,sy);if(l>1){sx/=l;sy/=l}
const c=Math.cos(u.a),s=Math.sin(u.a);mx=-sy*c-sx*s;my=-sy*s+sx*c;fire=inp.fire||mouse.d;if(inp.jump&&!u.cl&&!(u.vz>0)&&(u.jz||0)<.5){u.vz=JV;sfx('jump',u,400)}
const can=(u===G.carrier&&!G.bomb&&inSite(u))||(G.bomb&&u.team=='CT'&&Math.hypot(u.x-G.bomb.x,u.y-G.bomb.y)<45);if(inp.act&&can){mx=my=0;fire=false;u.planting=u.defusing=true}else u.planting=u.defusing=false}
else{u.planting=u.defusing=false;const bl=BD[dif];u.pz=(u.pz||0)-dt;let best=null,bd=1e9;
if(!u.bl&&G.phase=='live')for(const e of G.us)if(e.alive&&e.team!=u.team){const dx=e.x-u.x,dy=e.y-u.y,d=Math.hypot(dx,dy);if(d<650&&d<bd&&(d<110||Math.abs(angd(u.a,Math.atan2(dy,dx)))<1.25)&&los(u,e)){bd=d;best=e}}
if(best){G.hot[u.team]={x:best.x,y:best.y,t:G.clock};if(u.tgt!==best){u.tgt=best;u.rt=(bl.rt+Math.random()*.2)*(u.alT>0?.65:1);u.em=bl.e0;u.ae=(Math.random()<.5?-1:1)*bl.e0*(.6+Math.random()*.6);u.aet=u.ae;u.ak=0;u.bn=0}
/* error de puntería: empieza grande, se afina poco a poco y empeora si alguien se mueve o salta */
const floor=bl.em*(1+(best.mvd||0)+((best.jz||0)>1?1:0)+(u.mvd||0)*.5);u.em+=(floor-u.em)*Math.min(1,dt/bl.st);u.ak-=dt;if(u.ak<=0){u.ak=.25+Math.random()*.3;u.aet=(Math.random()*2-1)*u.em*1.5}u.ae+=(u.aet-u.ae)*Math.min(1,dt*6);u.rt-=dt;const ta=Math.atan2(best.y-u.y,best.x-u.x);u.a=turn(u.a,ta,bl.tr*dt);
fire=u.rt<=0&&Math.abs(angd(u.a,ta))<.1&&bd<WP[u.gun].rng*.9;
if(bd>150&&Math.random()<dt*.2){const k=['he','fl','sm'].find(k=>u.g[k]);if(k)throwG(u,k)}
u.sp=(u.sp||0)-dt;if(u.sp<=0){if(u.sd){u.sd=0;u.sp=.45+Math.random()*.6}else{u.sd=Math.random()<.5?1:-1;u.sp=.2+Math.random()*.3}}
u.cr=!u.sd&&bd>180;if(u.sd){mx=-Math.sin(ta)*u.sd;my=Math.cos(ta)*u.sd;if(bd>150)fire=false}else if(bd>420){mx=Math.cos(ta)*.7;my=Math.sin(ta)*.7}
if(u.rl>0||u.hp<22){for(const k of[1.57,-1.57,2.4,-2.4,3.14]){const x=u.x+Math.cos(ta+k)*70,y=u.y+Math.sin(ta+k)*70;if(!hitW(x,y,12)&&!los({x,y,gz:u.gz,cr:u.cr},best)){mx=Math.cos(ta+k);my=Math.sin(ta+k);u.cr=false;break}}}
u.alT=1.2;u.alA=ta}
else{u.tgt=null;u.cr=false;
if(G.phase!='live'||u.bl>0){}
else if(u.alT>0){u.a=turn(u.a,u.alA,3*dt)}
else if(!G.bomb&&u!==G.carrier&&G.hot[u.team]&&G.clock-G.hot[u.team].t<3.5&&Math.hypot(G.hot[u.team].x-u.x,G.hot[u.team].y-u.y)<500&&Math.hypot(G.hot[u.team].x-u.x,G.hot[u.team].y-u.y)>130){const q=G.hot[u.team],v=walkTo(u,q.x,q.y,dt,.95);mx=v[0];my=v[1]}
else if(u.delay>0){u.delay-=dt}
else{const v=botNav(u,dt);mx=v[0];my=v[1]}}}
if(!u.human){for(const o of G.us)if(o!==u&&o.alive){const dx=u.x-o.x,dy=u.y-o.y,d=Math.hypot(dx,dy);if(d<46&&d>.1){mx+=dx/d*(46-d)/46*1.3;my+=dy/d*(46-d)/46*1.3}}const ml=Math.hypot(mx,my);if(ml>1){mx/=ml;my/=ml}u.vx=(u.vx||0)+(mx-(u.vx||0))*Math.min(1,dt*7);u.vy=(u.vy||0)+(my-(u.vy||0))*Math.min(1,dt*7);mx=u.vx;my=u.vy}else{const vx=u.vx||0,vy=u.vy||0,r=Math.min(1,dt*(mx*vx+my*vy<0?24:mx||my?11:14));u.vx=vx+(mx-vx)*r;u.vy=vy+(my-vy)*r;if(!u.planting&&!u.defusing){mx=u.vx;my=u.vy}else u.vx=u.vy=0}const sp=(u.human?150:135*(u.spd||1))*WP[u.gun].mv*(u.cr?.5:1)*(u.ads?.65:1);mvU(u,mx*sp*dt,my*sp*dt);
if(fire&&G.phase=='live'&&(u.human||!(u.pz>0))){const n=u.am[u.gun]&&u.am[u.gun][0];shoot(u);
if(!u.human&&WP[u.gun].rate<.4&&u.am[u.gun]&&u.am[u.gun][0]<n&&++u.bn>=(u.bm||4)){u.bn=0;u.bm=3+(Math.random()*4|0);u.pz=BD[dif].pz*(.7+Math.random()*.6)}}}

function update(dt){G.clock+=dt;
G.feed.forEach(f=>f.t-=dt);G.feed=G.feed.filter(f=>f.t>0);
G.tr.forEach(t=>t.t-=dt);G.tr=G.tr.filter(t=>{if(t.t>0)return true;if(t.m){sc.remove(t.m);t.m.geometry.dispose()}return false});
G.fx.forEach(f=>f.t+=dt);G.fx=G.fx.filter(f=>{if(f.t<.7)return true;if(f.m){sc.remove(f.m);f.m.geometry.dispose();f.m.material.dispose()}return false});
G.gn=G.gn.filter(o=>{o.t-=dt;const nx=o.x+o.vx*dt,ny=o.y+o.vy*dt;if(hitW(nx,o.y,5))o.vx*=-.5;else o.x=nx;if(hitW(o.x,ny,5))o.vy*=-.5;else o.y=ny;const f=Math.max(0,1-1.6*dt);o.vx*=f;o.vy*=f;if(o.t>0)return true;if(o.m)sc.remove(o.m);boom(o);return false});
G.sm=G.sm.filter(o=>{o.t-=dt;o.age+=dt;if(o.t>0)return true;if(o.m){sc.remove(o.m);o.m.children.forEach(q=>{q.geometry.dispose();q.material.dispose()})}return false});
G.t-=dt;
if(G.phase=='end'){if(G.t<=0){if(G.sc.CT>=8||G.sc.T>=8)endMatch();else{if(G.rn==7)halftime();newRound()}}return}
if(G.phase=='freeze'&&G.t<=0){G.phase='live';G.t=115;closeBuy();banner('¡A por ellos!',1200)}
G.us.forEach(u=>{if(!u.alive)vert(u,dt);upd(u,dt)});
sndTick(dt);
if(G.phase!='live')return;
if(!G.carrier&&G.drop&&!G.bomb){const p=G.us.find(u=>u.alive&&u.team=='T'&&Math.hypot(u.x-G.drop.x,u.y-G.drop.y)<34);if(p){G.carrier=p;G.drop=null}}
const c=G.carrier;
if(c&&c.alive&&!G.bomb){if(c.planting&&inSite(c)){G.pp+=dt;if(G.pp>=3.2){G.bomb={x:c.x,y:c.y,t:40};c.money=Math.min(16000,c.money+300);earn(c.human?60:(c.team==side?20:0),c.human?'Plantar la bomba':'Bomba plantada');G.carrier=null;G.pp=0;banner('¡Bomba plantada!',2500);sfx('planted')}}else G.pp=0}
if(G.bomb){G.bomb.t-=dt;const df=G.us.filter(u=>u.alive&&u.team=='CT'&&u.defusing&&Math.hypot(u.x-G.bomb.x,u.y-G.bomb.y)<45);
if(df.length){G.need=df.some(u=>u.kit)?5:10;G.df+=dt;if(G.df>=G.need){const hd=df.some(u=>u.human);earn(hd?80:(side=='CT'?25:0),hd?'Desactivar la bomba':'Bomba desactivada');return win('CT','Bomba desactivada')}}else G.df=0;
if(G.bomb.t<=0){fxp({x:G.bomb.x,y:G.bomb.y,t:0},'c4');G.us.forEach(u=>{const d=Math.hypot(u.x-G.bomb.x,u.y-G.bomb.y);if(u.alive&&d<220){u.hp=0;u.alive=false;u.d++}});sfx('c4',null);return win('T','La bomba ha explotado')}}
const al=t=>G.us.some(u=>u.alive&&u.team==t);
if(!al('CT'))win('T','Equipo CT eliminado');else if(!al('T')&&!G.bomb)win('CT','Equipo T eliminado');else if(!G.bomb&&G.t<=0)win('CT','Se acabó el tiempo')}

function render(dt){const h=G.h,f=h.alive?h:G.us.find(u=>u.alive&&u.team==side)||h;
G.us.forEach(u=>{if(u.human&&(u.cl||u.jz>.5||u.gz>gh(u.x,u.y)+.5)){u.gzg=(u.gz||0)-(u.jz||0);u.gzs=u.gz||0;return}if(u.gzg==null)u.gzg=u.gz||0;u.gzg+=(((u.gz||0)-(u.jz||0))-u.gzg)*Math.min(1,dt*14);u.gzs=u.gzg+(u.jz||0)});
const bob=Math.sin(f.ph||0)*(f.mvd||0);f.cf=(f.cf||0)+((f.cr?1:0)-(f.cf||0))*Math.min(1,dt*10);
h.at=(h.at||0)+((h.ads?1:0)-(h.at||0))*Math.min(1,dt*12);const tf=72+((h.gun=='sniper'?20:h.gun=='esco'?60:48)-72)*h.at;if(Math.abs(cam.fov-tf)>.1){cam.fov=tf;cam.updateProjectionMatrix()}
$('scp').style.display=h.alive&&h.gun=='sniper'&&h.at>.8?'block':'none';$('ch').style.opacity=h.ads&&h.gun=='sniper'?0:1;$('ch').classList.toggle('ad',!!h.ads);$('ch').style.transform='';
cam.position.set(f.x*S,f.gzs*S+1.62-.55*f.cf+Math.abs(bob)*.05,f.y*S);cam.rotation.y=-f.a-Math.PI/2;
h.kick=(h.kick||0)*.86;cam.rotation.x=h===f?h.kick+(h.pitch||0):0;
sky.position.copy(cam.position);sunAt(f.x*S,f.gzs*S,f.y*S);
vm.visible=true;cam.rotation.z=0;for(const k in guns)guns[k].visible=h.alive&&k==h.gun&&!(h.gun=='sniper'&&h.at>.6);const g=guns[h.gun],rl=h.rl>0?Math.sin(Math.min(1,1-h.rl/RL[h.gun])*Math.PI):0,fl=h.fl>0;
g.position.set(.2*(1-h.at)+bob*.012,-.2+h.at*.08-Math.abs(bob)*.012*(1-h.at)-rl*.18,-.42+h.at*.12+(fl?.07:0));g.rotation.x=rl*.7+(fl?.05:0);g.userData.fl.visible=fl;if(h.gun=='knife'){const p=Math.min(1,Math.max(0,1-h.fl/.2)),d=h.swd||1,sw=fl?Math.sin(Math.PI*p):0;g.rotation.x=-.25-.55*sw;g.rotation.y=fl?d*(.8-1.5*p):0;g.rotation.z=fl?d*(1.1-2.2*p):0;g.position.x+=fl?d*(.18-.5*p):0;g.position.z-=.28*sw;g.position.y+=.04*sw}else{g.rotation.y=0;g.rotation.z=0}
const tl=guns.knife&&guns.knife.userData.trail;if(tl){const on=h.alive&&h.gun=='knife'&&fl;tl.visible=!!on;if(on){const p=Math.min(1,Math.max(0,1-h.fl/.2)),d=h.swd||1;tl.material.opacity=.6*Math.sin(Math.PI*p);tl.scale.x=d;tl.rotation.z=.3+d*(.8-1.4*p)}}
/* animaciones en primera persona */
if(h.alive){const k=dt*60,T=performance.now()/1000,dec=(v,t)=>Math.max(0,(v||0)-dt/t);
if(h.lg!==h.gun){h.lg=h.gun;h.draw=1;h.insp=h.gun=='knife'?{t:-.25}:null}h.draw=dec(h.draw,.3);
const air=(h.jz||0)>1&&!h.cl;if(h.wasAir&&!air)h.land=1;h.wasAir=air;h.land=dec(h.land,.25);
h.lift=(h.lift||0)+((air?Math.max(-1,Math.min(1,(h.vz||0)/JV)):0)-(h.lift||0))*Math.min(1,.2*k);
if(h.hp<h.lhp)h.shk=1;h.lhp=h.hp;if(G.fx.some(e=>e.t<.25&&!e.c&&Math.hypot(e.x-h.x,e.y-h.y)<450))h.shk=1;h.shk=dec(h.shk,.35);
const lat=(h.x-(h.px==null?h.x:h.px))*-Math.sin(h.a)+(h.y-(h.py==null?h.y:h.py))*Math.cos(h.a);
h.roll=(h.roll||0)+(Math.max(-1,Math.min(1,lat/(dt*150+1e-6)))-(h.roll||0))*Math.min(1,.15*k);
const dip=Math.sin(Math.PI*h.land),cl=h.cl?Math.sin(Math.PI*h.cl.t):0,still=(1-(h.mvd||0))*(1-h.at),br=Math.sin(T*1.9)*still,d2=h.draw*h.draw;
cam.position.y-=dip*.13;cam.rotation.z=-h.roll*.02+Math.sin(T*55)*h.shk*.03+cl*.09;cam.position.y+=Math.sin(T*47)*h.shk*.04;
g.position.y+=br*.006-d2*.3-cl*.4-dip*.06-h.lift*.05*(1-h.at);g.position.x+=Math.cos(T*.95)*.004*still-h.roll*.018*(1-h.at);
g.rotation.x+=-h.draw*.9-cl*.7+h.lift*.12*(1-h.at);g.rotation.z+=-h.roll*.07*(1-h.at)+rl*.6+cl*.5
{const sq=skinOf(h.gun),us=g.userData.sk;if(us&&isG(sq))us.d.emissiveIntensity=.65+.3*Math.sin(T*2.2)}
/* inspección: cuchillo con trucos de muñeca / armas con giro */
{const kb=guns.knife&&guns.knife.userData.kb;if(kb){kb.position.set(0,0,0);kb.rotation.set(0,0,0)}}
if(h.insp&&(fl||rl>0||h.ads||h.draw>.5))h.insp=null;
if(h.insp){const I=h.insp;I.t+=dt;const t=I.t;
const sm=x=>{x=Math.min(1,Math.max(0,x));return x*x*(3-2*x)},seg=(a,b)=>sm((t-a)/(b-a)),TAU=Math.PI*2;
if(h.gun=='knife'){const D=5.2;if(t<0){}else if(t>D)h.insp=null;else{
const up=seg(0,.7)-seg(4.4,D);                        /* el brazo sube con calma */
const turn=seg(.8,1.4)-2*seg(1.7,2.4)+seg(2.6,3);     /* la muñeca enseña una cara y luego la otra */
const spin=seg(2.9,3.6);                              /* el cuchillo gira entre los dedos */
const toss=Math.min(1,Math.max(0,(t-3.75)/.6)),air=4*toss*(1-toss); /* pequeño lanzamiento */
const flick=Math.sin(Math.PI*seg(3.6,3.9)),land=Math.sin(Math.PI*seg(4.3,4.6));
g.position.x+=-.11*up;g.position.y+=.07*up+.025*flick-.02*land;g.position.z+=.04*up;
g.rotation.x+=-.12*up+.14*flick-.08*land;g.rotation.y+=.55*up;g.rotation.z+=.25*up+.85*turn;
const kb=g.userData.kb,ang=TAU*(spin+seg(3.75,4.35));  /* solo gira la hoja, no el brazo */
kb.rotation.x=ang;kb.position.set(0,.03*Math.sin(ang)+.17*air,.03*(1-Math.cos(ang)))}}
else{const D=4.8;if(t>D)h.insp=null;else{const a=seg(0,.8)-seg(4,D),f=seg(1.9,2.9);
g.position.x+=-.13*a;g.position.y+=.06*a+.004*a*Math.sin(t*2);g.position.z+=.03*a;
g.rotation.y+=(-.65+.08*Math.sin(t*1.4))*a;g.rotation.z+=(.4-.95*f)*a;g.rotation.x+=-.08*a}}}
/* balanceo del arma al mover la vista */
{const ya=h.a-(h.la==null?h.a:h.la),pi=(h.pitch||0)-(h.lp==null?(h.pitch||0):h.lp);h.la=h.a;h.lp=h.pitch||0;
h.swy=(h.swy||0)+(Math.max(-.12,Math.min(.12,ya*2.2))-(h.swy||0))*Math.min(1,dt*9);h.swp=(h.swp||0)+(Math.max(-.1,Math.min(.1,pi*2.2))-(h.swp||0))*Math.min(1,dt*9);
const k2=1-h.at*.8;g.rotation.y+=h.swy*k2;g.rotation.x+=-h.swp*k2;g.position.x+=-h.swy*.25*k2;g.position.y+=h.swp*.2*k2}
}
G.us.forEach(u=>{const m=u.mesh,dx=u.x-(u.px==null?u.x:u.px),dy=u.y-(u.py==null?u.y:u.py);u.px=u.x;u.py=u.y;u.mvd=Math.min(1,Math.hypot(dx,dy)/(dt*140+1e-6));u.ph=(u.ph||0)+Math.hypot(dx,dy)*.09;
m.position.set(u.x*S,u.gzs*S,u.y*S);m.rotation.y=-u.a-Math.PI/2;m.visible=u!==f;u.mk.visible=u.team==side&&u.alive&&u!==f;
poseUnit(u,dt);hurt(u,u.hf>0)});
bombM.visible=!!G.bomb;if(G.bomb){bombM.position.set(G.bomb.x*S,gh(G.bomb.x,G.bomb.y)*S+.15,G.bomb.y*S);bombM.children[1].visible=Math.floor(G.clock*(G.bomb.t<10?6:2))%2==0}
dropM.visible=!!G.drop;if(G.drop)dropM.position.set(G.drop.x*S,gh(G.drop.x,G.drop.y)*S+.2,G.drop.y*S);
G.tr.forEach(t=>{if(!t.m){t.m=new THREE.Line(new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(t.x1*S,(t.z1||26)*S,t.y1*S),new THREE.Vector3(t.x2*S,(t.z2||26)*S,t.y2*S)]),trm());sc.add(t.m)}});
G.fx.forEach(e=>{if(!e.m){e.m=new THREE.Mesh(new THREE.SphereGeometry(1,14,10),new THREE.MeshBasicMaterial({color:e.c||0xff9632,transparent:true}));e.m.position.set(e.x*S,1+gh(e.x,e.y)*S,e.y*S);sc.add(e.m)}e.m.scale.setScalar(.1+e.t*20);e.m.material.opacity=Math.max(0,.8-e.t)});
G.gn.forEach(o=>{if(!o.m){o.m=new THREE.Mesh(new THREE.SphereGeometry(.18,8,6),M(o.k=='he'?0x3b5a2a:o.k=='fl'?0xdddddd:0x7a7f88));sc.add(o.m)}o.m.position.set(o.x*S,.3+gh(o.x,o.y)*S,o.y*S)});
G.sm.forEach(o=>{if(!o.m){o.m=new THREE.Group();for(let i=0;i<7;i++){const q=new THREE.Mesh(new THREE.SphereGeometry(1.5+Math.random(),8,6),Lm({color:0xcfd2d6,roughness:1,transparent:true,opacity:.93}));q.position.set((Math.random()-.5)*2.4,.8+Math.random()*2.4,(Math.random()-.5)*2.4);o.m.add(q)}o.m.position.set(o.x*S,gh(o.x,o.y)*S,o.y*S);sc.add(o.m)}o.m.scale.setScalar(Math.max(.05,Math.min(1,o.age*1.4)))});
dust.position.copy(cam.position);dust.rotation.y+=dt*.03;fLight.intensity=h.alive&&h.fl>0?2.4:0;
bloodTick(dt);
G.imp.forEach(o=>{const n=o.k=='body'?0:o.k=='wall'?7:5;for(let i=0;i<n;i++){const m=new THREE.Mesh(pGeo,pMat[o.k]);m.position.set(o.x*S,o.z*S,o.y*S);sc.add(m);G.pt.push({m,vx:(Math.random()-.5)*3-Math.cos(o.a)*1.5,vy:Math.random()*2.5,vz:(Math.random()-.5)*3-Math.sin(o.a)*1.5,gy:gh(o.x,o.y)*S,t:.35+Math.random()*.2})}
if(o.k=='wall'){const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:holeTex,transparent:true,depthWrite:false}));sp.scale.set(.2,.2,1);sp.position.set((o.x-Math.cos(o.a)*1.2)*S,o.z*S,(o.y-Math.sin(o.a)*1.2)*S);sc.add(sp);G.holes.push({m:sp});if(G.holes.length>50)sc.remove(G.holes.shift().m)}});G.imp=[];
G.pt=G.pt.filter(p=>{p.t-=dt;if(p.t<=0){sc.remove(p.m);return false}p.vy-=7*dt;p.m.position.x+=p.vx*dt;p.m.position.y=Math.max(p.gy+.02,p.m.position.y+p.vy*dt);p.m.position.z+=p.vz*dt;p.m.scale.setScalar(Math.max(.1,p.t/.5));return true});
G.dn=G.dn.filter(n=>{n.t-=dt;if(n.t<=0){n.el&&n.el.remove();return false}
if(!n.el){const el=document.createElement('div');el.className='dn';el.textContent=(n.zn=='cabeza'?'⌖ ':'')+n.txt;el.style.color=n.zn=='cabeza'?'#ffd23a':n.zn=='pies'?'#b8c0c8':'#fff';el.style.fontSize=n.zn=='cabeza'?'26px':n.zn=='pies'?'15px':'19px';n.ox=(Math.random()-.5)*30;$('game').appendChild(el);n.el=el}
const v=new THREE.Vector3(n.x*S,n.z*S+(1.1-n.t)*.6,n.y*S).project(cam);n.el.style.display=v.z>1?'none':'block';n.el.style.left=(v.x*.5+.5)*cw+n.ox+'px';n.el.style.top=(-v.y*.5+.5)*ch+'px';n.el.style.opacity=Math.min(1,n.t*3);return true});
R.render(sc,cam);if(fr%4==0)radar(f)}
let RDB=null;
function radar(f){const x=$('rd').getContext('2d'),rs=140/W;x.clearRect(0,0,140,99);if(!RDB){RDB=document.createElement('canvas');RDB.width=140;RDB.height=99;const x=RDB.getContext('2d');x.fillStyle='#000b';x.fillRect(0,0,140,99);x.fillStyle='#4b4a3c';PLAT.concat(RAMPS).forEach(p=>x.fillRect(p[0]*rs,p[1]*rs,p[2]*rs,p[3]*rs));x.fillStyle='#8a7a5a';walls.forEach(w=>{if(!w.nc)x.fillRect(w[0]*rs,w[1]*rs,Math.max(1.5,w[2]*rs),Math.max(1.5,w[3]*rs))});}
x.drawImage(RDB,0,0);
x.fillStyle='#ccc8';G.sm.forEach(m=>{x.beginPath();x.arc(m.x*rs,m.y*rs,5,0,7);x.fill()});
x.font='bold 10px system-ui';x.fillStyle='#f5a524';sites.forEach(a=>x.fillText(a.n,a.x*rs-3,a.y*rs+3));
const mates=G.us.filter(u=>u.alive&&u.team==side);
G.us.forEach(u=>{if(!u.alive||!(u.team==side||mates.some(m=>Math.hypot(m.x-u.x,m.y-u.y)<720&&los(m,u))))return;x.fillStyle=u===G.h?'#fff':u.team=='CT'?'#4aa3ff':'#ff6b4a';x.beginPath();x.arc(u.x*rs,u.y*rs,u===G.h?3.2:2.5,0,7);x.fill();if(u===G.h){x.strokeStyle='#fff';x.beginPath();x.moveTo(u.x*rs,u.y*rs);x.lineTo(u.x*rs+Math.cos(u.a)*8,u.y*rs+Math.sin(u.a)*8);x.stroke()}});
if(G.bomb){x.fillStyle='#f33';x.fillRect(G.bomb.x*rs-2,G.bomb.y*rs-2,4,4)}}

/* ===== marcador ===== */
function sbHTML(){const pts=u=>u.k*2+u.as+u.dm/200,top=G.us.reduce((a,u)=>pts(u)>pts(a)?u:a),mine=G.sc[side];
const team=t=>{const own=t==side,l=G.us.filter(u=>u.team==t).sort((a,b)=>pts(b)-pts(a));
return `<tbody class="${t.toLowerCase()}"><tr class="th"><th>${t=='CT'?'ANTITERRORISTAS':'TERRORISTAS'}${own?' · tu equipo':''} <em>${l.filter(u=>u.alive).length}/${l.length} vivos</em></th><th title="Eliminaciones">E</th><th title="Muertes">M</th><th title="Asistencias">A</th><th>HS%</th><th>Daño</th><th>Arma</th><th>Dinero</th></tr>`+
l.map(u=>`<tr class="${u.human?'me':''}${u.alive?'':' dead'}"><td><i>${u.alive?u.name[0]:'✕'}</i>${u.name}${u===top&&pts(u)>0?' <b class="mvp">★ MVP</b>':''}${own&&u===G.carrier?' 💣':''}${own&&u.kit?' 🧰':''}</td><td class="k">${u.k}</td><td>${u.d}</td><td>${u.as}</td><td>${u.k?Math.round(100*u.hsk/u.k):0}%</td><td class="dm" style="--p:${Math.round(100*u.dm/Math.max(1,...G.us.map(x=>x.dm)))}%">${Math.round(u.dm)}</td><td>${own?WP[u.pri||'pistola'].n:'—'}</td><td class="mn">${own?'$'+u.money:'—'}</td></tr>`).join('')+'</tbody>'};
return `<div class="sbh"><span class="${side.toLowerCase()}">${mine}</span><div><b>MARCADOR</b><small>${MAPS[MAP_ID].n} · Ronda ${G.rn} · Gana quien llegue a 8</small><p>${G.hist.map(w=>`<i class="${w?'w':'l'}" title="${w?'Ganada':'Perdida'}">${w?'✓':'✕'}</i>`).join('')}</p></div><span class="${side=='CT'?'t':'ct'}">${G.sc[side=='CT'?'T':'CT']}</span></div><table>${team(side)}${team(side=='CT'?'T':'CT')}</table>`}
function setH(e,h){if(e._h!==h){e._h=h;e.innerHTML=h}}
function setT(e,t){t=String(t);if(e._t!==t){e._t=t;e.textContent=t}}
function hud(){const h=G.h,am=h.am[h.gun];
setT($('sl'),G.sc.CT);setT($('sr'),G.sc.T);
setT($('tm'),G.bomb?'💣 '+Math.ceil(G.bomb.t):(G.phase=='freeze'?'🛒 ':'')+(t=>(t/60|0)+':'+String(t%60).padStart(2,'0'))(Math.max(0,Math.ceil(G.t))));
const row=(n,v,max,c)=>`<div class="vr ${c}"><span>${n}</span><b>${Math.ceil(v)}</b><u><i style="width:${Math.min(100,v/max*100)}%"></i></u></div>`;
setH($('st'),`<div class="cash">$${h.money}<small>+${G.earned||0} monedas</small></div>`+row('Salud',h.hp*100/60,100,h.hp<=20?'low':'')+row('Chaleco',h.ar,100,'arm'));
{const w=WP[h.gun];setH($('am'),`<span>${w.n}${h.rl>0?' · recargando':''}</span>`+(w.melee?'<b>—</b>':`<b>${am[0]}<em>${am[1]}</em></b><u><i style="width:${am[0]/w.mag*100}%"></i></u>`))}
$('dm').style.opacity=h.hf>0?.6:0;
let hint='';if(!h.alive)hint='Espectando a tu equipo';else if(h===G.carrier&&!G.bomb)hint='Llevas la bomba: ve a A o B (círculo naranja) y mantén E';else if(h.team=='CT'&&G.bomb)hint='¡Bomba plantada! Mantén E junto a ella';else if(h.team=='T'&&G.bomb)hint='Defiende la bomba';
setT($('hint'),hint);
$('pr').style.width=(G.pp?G.pp/3.2:G.df?G.df/G.need:0)*40+'%';
$('fb').style.opacity=Math.min(1,h.bl*.9);$('bC').classList.toggle('on',!!h.cr);$('bR').classList.toggle('dim',h.gun=='knife');
{const e=$('skn'),on=!!(h.alive&&h.insp&&h.insp.t>=0);e.style.display=on?'block':'none';if(on){const q=skinOf(h.gun),k=h.gun=='knife'&&(KS.find(z=>z.id==SAVE.ks)||KS[0]);e.style.setProperty('--rc',(q&&RAR[q.r]||{}).c||'#ccc');setT(e.firstChild,k?k.n:WP[h.gun].n);setT(e.lastChild,q&&q.n||'')}}$('bA').classList.toggle('on',!!h.ads);$('bJ').classList.toggle('on',(h.jz||0)>1);$('bQ').dataset.k=$('bF').dataset.k=h.gun=='knife'?'knife':'gun';
{const car=h===G.carrier&&!G.bomb,near=!!G.bomb&&h.team=='CT'&&Math.hypot(h.x-G.bomb.x,h.y-G.bomb.y)<70,be=$('bE');be.style.display=h.alive&&(car||(G.bomb&&h.team=='CT'))?'flex':'none';be.classList.toggle('dim',car?!inSite(h):!near);setT($('bEl'),car?'PLANTAR':'DESACTIVAR');}$('hm').style.opacity=h.hmk>0?1:0;
for(const k of['he','fl','sm']){const b=$('g_'+k);setT(b.firstElementChild,h.g[k]);b.style.opacity=h.g[k]?1:.35}
$('sb').style.display=sbOn?'flex':'none';if(sbOn&&(fr%15==0||!$('sb').dataset.t)){const t=sbHTML();if(t!==$('sb').dataset.t){$('sb').dataset.t=t;$('sb').innerHTML=t}}
setH($('feed'),G.feed.map(f=>`<div style="color:${f.c}">${f.s}</div>`).join(''))}

function show(id){const m=id=='menu'||id=='normas';document.body.classList.toggle('m',m);['menu','normas','game'].forEach(x=>$(x).classList.toggle('on',x==id||(x=='game'&&m)));
if(m){if(id=='menu'&&G){clr();G.us.forEach(u=>sc.remove(u.mesh));G=null}startMenuBg();if(id=='menu'){refreshTop();paneShow('home')}}else stopMenuBg()}
function resize(){cw=cv.clientWidth;ch=cv.clientHeight;if(!ready)return;R.setSize(cw,ch,false);cam.aspect=cw/ch;cam.updateProjectionMatrix()}
function startGame(s){side=s;$('end').style.display='none';show('game');if(!ready)init3d();resize();newMatch();R.compile(sc,cam);run=true;last=performance.now();requestAnimationFrame(loop)}
function loop(t){if(!run)return;if(t-last<10){requestAnimationFrame(loop);return}const dt=Math.min(.05,(t-last)/1000);last=t;if(!paused||NET.on){if(NET.guest)netGuestUpdate(dt);else{const k=ffK(dt);for(let i=0;i<k;i++)update(dt)}netTick(dt)}adapt();render(dt);hud();requestAnimationFrame(loop)}
addEventListener('resize',()=>(run||mloop)&&resize());
document.querySelectorAll('.sd').forEach(b=>b.onclick=()=>{document.querySelectorAll('.sd').forEach(x=>x.classList.remove('sel'));b.classList.add('sel');side=b.dataset.s});
document.querySelectorAll('.df[data-d]').forEach(b=>b.onclick=()=>{document.querySelectorAll('.df[data-d]').forEach(x=>x.classList.remove('sel'));b.classList.add('sel');dif=+b.dataset.d;CFG.dif=dif;save()});
$('play').onclick=()=>startGame(side);
/* selector de mapas: se guarda la elección y se recarga la página (el mapa se construye al cargar) */
(function(){const bx=$('maps');if(!bx)return;$('mapn').textContent=MAPS[MAP_ID].e+' '+MAPS[MAP_ID].n.toUpperCase();$('mapd').textContent=MAPS[MAP_ID].d+' Gana quien llegue a 8 rondas.';
MAPS.forEach((m,i)=>{const b=document.createElement('button');b.className='df'+(i==MAP_ID?' sel':'');b.style.cssText='flex:1 1 30%;font-size:13px;padding:7px 4px';b.textContent=m.e+' '+m.n;b.onclick=()=>{if(i==MAP_ID)return;window.name='ob_map:'+i;try{localStorage.setItem('ob_map',i);localStorage.setItem('ob_reopen','play')}catch(e){}location.reload()};bx.appendChild(b)});
document.querySelector('#hero .tags span').textContent=MAPS[MAP_ID].n;document.querySelector('#hero p').textContent='Planta o desactiva la bomba en el mapa '+MAPS[MAP_ID].n+'.';
try{const r=localStorage.getItem('ob_reopen');if(r){localStorage.removeItem('ob_reopen');paneShow(r)}}catch(e){}})();
$('rules').onclick=()=>location.hash='normas';
addEventListener('hashchange',()=>show(location.hash=='#normas'?'normas':run?'game':'menu'));

/* ===== Entrada táctil ===== */
const jb=$('jb'),jk=$('jk'),lz=$('lz'),rz=$('rz');
lz.addEventListener('pointerdown',e=>{st.l={id:e.pointerId,x0:e.clientX,y0:e.clientY,x:e.clientX,y:e.clientY};lz.setPointerCapture(e.pointerId);jb.style.cssText=`display:block;left:${e.clientX-50}px;top:${e.clientY-50}px`;jk.style.cssText=`display:block;left:${e.clientX-22}px;top:${e.clientY-22}px`;snd(1,.01)});
lz.addEventListener('pointermove',e=>{const s=st.l;if(!s||s.id!=e.pointerId)return;s.x=e.clientX;s.y=e.clientY;let dx=s.x-s.x0,dy=s.y-s.y0;const l=Math.hypot(dx,dy);if(l>45){dx*=45/l;dy*=45/l}jk.style.left=s.x0+dx-22+'px';jk.style.top=s.y0+dy-22+'px'});
const lup=e=>{if(st.l&&st.l.id==e.pointerId){st.l=null;jb.style.display=jk.style.display='none'}};
lz.addEventListener('pointerup',lup);lz.addEventListener('pointercancel',lup);
rz.addEventListener('pointerdown',e=>{st.r={id:e.pointerId,x:e.clientX,y:e.clientY};rz.setPointerCapture(e.pointerId)});
rz.addEventListener('pointermove',e=>{const s=st.r;if(!s||s.id!=e.pointerId||!G)return;if(G.h.alive){const k=G.h.ads?cam.fov/72:1;G.h.a+=(e.clientX-s.x)*.01*k*CFG.sens;G.h.pitch=Math.max(-1.3,Math.min(1.3,(G.h.pitch||0)-(e.clientY-s.y)*.008*k*CFG.sens))}s.x=e.clientX;s.y=e.clientY});
const rup=e=>{if(st.r&&st.r.id==e.pointerId)st.r=null};rz.addEventListener('pointerup',rup);rz.addEventListener('pointercancel',rup);
const held=[];const act=(id,f)=>{const b=$(id);b.addEventListener('pointerdown',e=>{e.preventDefault();held.push({id:e.pointerId,f});f(1)});['pointerup','pointercancel','lostpointercapture','pointerleave'].forEach(n=>b.addEventListener(n,e=>{if(n=='pointerleave'&&e.pointerType!='mouse')return;for(let i=held.length;i--;)if(held[i].id==e.pointerId){held[i].f(0);held.splice(i,1)}}))};
const relAll=()=>{inp.act=inp.fire=inp.jump=false;st.l=st.r=null;jb.style.display=jk.style.display='none';held.length=0};
addEventListener('touchend',e=>{if(!e.touches.length)relAll()});addEventListener('blur',relAll);
act('bE',v=>inp.act=!!v);act('bF',v=>inp.fire=!!v);
const insp=()=>{const h=G.h;if(!h.alive||h.rl>0||h.draw>=.3)return;h.ads=false;h.insp=h.insp&&h.insp.t>=0?null:{t:0}},rel=()=>{const h=G.h;if(h.alive&&h.gun!='knife'&&!h.rl&&h.am[h.gun][0]<WP[h.gun].mag&&h.am[h.gun][1]>0)h.rl=RL[h.gun]},sw=()=>{const h=G.h,l=[h.pri,'pistola','knife'].filter(Boolean),i=l.indexOf(h.gun);h.gun=l[(i+1)%l.length];h.rl=0;h.ads=false;h.cd=DRW[h.gun];h.sn=0;snd(420,.04)};
act('bR',v=>v&&rel());act('bV',v=>v&&insp());act('bQ',v=>v&&sw());act('bB',v=>{if(!v)return;if(G.phase=='freeze'&&G.h.alive)openBuy();else banner('La tienda solo abre en la fase de compra',1600)});act('bJ',v=>inp.jump=!!v);act('bC',v=>{if(v&&G.h.alive)G.h.cr=!G.h.cr});act('bA',v=>{if(v&&G.h.alive&&G.h.rl<=0&&G.h.gun!='knife')G.h.ads=!G.h.ads});
/* PC */
cv.addEventListener('mousedown',e=>{if(document.pointerLockElement!=cv)cv.requestPointerLock();else if(e.button==2){if(G.h.alive&&G.h.rl<=0&&G.h.gun!='knife')G.h.ads=!G.h.ads}else mouse.d=true});
addEventListener('mouseup',()=>mouse.d=false);
addEventListener('mousemove',e=>{if(document.pointerLockElement==cv&&G&&G.h.alive){G.h.a+=e.movementX*.003*CFG.sens;G.h.pitch=Math.max(-1.3,Math.min(1.3,(G.h.pitch||0)-e.movementY*.003*CFG.sens))}});
addEventListener('keydown',e=>{const k=e.key.toLowerCase();if(k.length==1&&'wasd'.includes(k))keys[k]=1;if(!run)return;if(e.code=='Space'){e.preventDefault();inp.jump=true}if(k=='e')inp.act=true;if(k=='r')rel();if(k=='f')insp();if(k=='q')sw();if(k=='b')openBuy();if(k=='c')G.h.cr=!G.h.cr});
addEventListener('keyup',e=>{const k=e.key.toLowerCase();keys[k]=0;if(k=='e')inp.act=false;if(e.code=='Space')inp.jump=false});
document.addEventListener('contextmenu',e=>e.preventDefault());
$('dt').innerHTML='<tr><th>Arma</th><th>Pies</th><th>Pecho</th><th>Cabeza</th></tr>'+Object.values(WP).filter(w=>!w.melee).map(w=>`<tr><td>${w.n}</td><td>${Math.round(w.d*ZM.pies)}</td><td>${w.d}</td><td>${Math.round(w.d*ZM.cabeza)}</td></tr>`).join('');
let sbOn=false;
['he','fl','sm'].forEach(k=>act('g_'+k,v=>v&&G&&throwG(G.h,k)));act('bS',v=>{if(v)sbOn=!sbOn});
addEventListener('keydown',e=>{if(e.key=='Tab'){e.preventDefault();sbOn=true}if(run&&e.key.length==1&&'123'.includes(e.key))throwG(G.h,['he','fl','sm'][+e.key-1])});addEventListener('keyup',e=>{if(e.key=='Tab')sbOn=false});

/* ===== Progreso, skins, cajas y ajustes ===== */
let paused=false,mloop=false,mfr=0,rolling=false,invW='rifle';
const SKEY='opbomba_save_v2',RAR=[{n:'Común',c:'#9aa7b5'},{n:'Rara',c:'#4aa3ff'},{n:'Épica',c:'#c084fc'},{n:'Legendaria',c:'#f5a524'}];
const SKL=[{id:'base',n:'Estándar',r:0,t:'color',c1:0x2b2e34,c2:0x4a3a2a},
{id:'arena',n:'Arena',r:0,t:'color',c1:0x8d7a55,c2:0x5a4630},{id:'pizarra',n:'Pizarra',r:0,t:'color',c1:0x4a5568,c2:0x2a303a},{id:'oliva',n:'Verde militar',r:0,t:'color',c1:0x4b5d3a,c2:0x2e3a22},
{id:'cobalto',n:'Cobalto pulido',r:1,t:'metal',c1:0x2f6fd0,c2:0x142a52},{id:'acero',n:'Acero cepillado',r:1,t:'metal',c1:0xaab4c0,c2:0x39424d},{id:'bosque',n:'Camuflaje bosque',r:1,t:'camo',cs:['#3d5a2a','#2a3d1c','#6b7a3e'],c2:0x2a2f1c},{id:'desierto',n:'Camuflaje desierto',r:1,t:'camo',cs:['#b8a070','#8c7548','#d6c39a'],c2:0x5a4a2c},
{id:'carmesi',n:'Carmesí metálico',r:2,t:'metal',c1:0xc02a2a,c2:0x3a0f0f},{id:'turquesa',n:'Neón turquesa',r:2,t:'neon',c1:0x1de9d0,c2:0x06201e},{id:'magenta',n:'Neón magenta',r:2,t:'neon',c1:0xff3dcb,c2:0x240820},{id:'urbano',n:'Camuflaje urbano',r:2,t:'camo',cs:['#5a6068','#3a3f46','#8a9098'],c2:0x23262b},
{id:'negro',n:'Negro mate',r:0,t:'color',c1:0x1b1d21,c2:0x0d0d10},{id:'marino',n:'Azul marino',r:0,t:'color',c1:0x1e3a5f,c2:0x0f1c30},
{id:'carbono',n:'Fibra de carbono',r:1,t:'carbon',c1:0x1a1c20,c2:0x3a3d44},{id:'hexa',n:'Panal táctico',r:1,t:'hex',c1:0x38bdf8,c2:0x0f2433},{id:'atardecer',n:'Atardecer',r:1,t:'fade',c1:0xff7a3c,c2:0x6a1b9a},{id:'digital',n:'Camuflaje digital',r:1,t:'digital',cs:['#4a5d6e','#2b3944','#8aa0b3'],c2:0x1c242b},
{id:'tigre',n:'Tigre de Bengala',r:2,t:'stripes',c1:0xf59e0b,c2:0x1a1208},{id:'hielo',n:'Hielo ártico',r:2,t:'ice',c1:0x9fe7ff,c2:0x2a6f9a},{id:'lava',n:'Lava fundida',r:2,t:'lava',c1:0xff5a14,c2:0x1a0600},
{id:'dragon',n:'Escamas de dragón',r:3,t:'scales',c1:0x22c55e,c2:0x052e16,em:0x0a3d1a},{id:'galaxia',n:'Galaxia',r:3,t:'galaxy',c1:0x7c3aed,c2:0x060818},{id:'holo',n:'Holográfica',r:3,t:'holo',c1:0xff6ad5,c2:0x1d1033,em:0x2a1a55},
{id:'nieve',n:'Camuflaje nieve',r:1,t:'snow',c1:0xdfe5ea,c2:0x8794a0},
{id:'damasco',n:'Acero damasco',r:2,t:'damascus',c1:0x9aa3ad,c2:0x22262b},{id:'titanio',n:'Titanio anodizado',r:2,t:'titanium',c1:0x3b82f6,c2:0xa855f7},{id:'circuito',n:'Circuito',r:2,t:'circuit',c1:0x39ff88,c2:0x04140b},
{id:'templado',n:'Templado de colores',r:3,t:'casehard',c1:0x2b5fa8,c2:0x2a1d0a,only:['knife']},{id:'doppler',n:'Doppler',r:3,t:'doppler',c1:0xe0457b,c2:0x0a0a14,only:['knife']},{id:'web',n:'Telaraña carmesí',r:3,t:'web',c1:0xc01830,c2:0x1a0508,only:['knife']},
{id:'gcuero',n:'Cuero negro',r:0,t:'leather',c1:0x1f1d1b,c2:0x3a3632,only:['glove']},{id:'gmarron',n:'Cuero marrón',r:0,t:'leather',c1:0x6b4426,c2:0x2a1a0e,only:['glove']},{id:'gtela',n:'Tela táctica',r:0,t:'knit',c1:0x3a4048,c2:0x1a1d22,only:['glove']},
{id:'gverde',n:'Cuero oliva',r:1,t:'leather',c1:0x4b5d3a,c2:0x1f2716,only:['glove']},{id:'gazul',n:'Punto azul',r:1,t:'knit',c1:0x2f5fb0,c2:0x12264a,only:['glove']},{id:'grojo',n:'Cuero carrera',r:2,t:'leather',c1:0xb3202a,c2:0x1a1a1a,only:['glove']},
{id:'oro',n:'Oro imperial',r:3,t:'metal',c1:0xe6b422,c2:0x5a3f08,em:0x4a3300},{id:'plasma',n:'Plasma violeta',r:3,t:'neon',c1:0xa855ff,c2:0x120626,em:0x5b1fa8}];
const isG=q=>q.t=='neon'||q.t=='lava'||q.t=='galaxy'||q.t=='circuit';
SKL.forEach(q=>{if(q.cs)q.c1=parseInt(q.cs[0].slice(1),16)});
let SAVE={coins:1500,xp:0,own:{},eq:{},ks:'tactico',gs:'tactico',cfg:{sens:1,q:1,vol:.8},acc:null,pass:{},pref:{},st:{}};
try{const r2=localStorage.getItem(SKEY),r1=localStorage.getItem('opbomba_save_v1'),o=JSON.parse(r2||r1||'null');if(o){SAVE.coins=typeof o.coins=='number'?o.coins:1500;SAVE.xp=o.xp||0;SAVE.acc=o.acc||null;SAVE.pass=o.pass||{};SAVE.pref=o.pref||{};SAVE.st=o.st||{};SAVE.t=o.t||0;SAVE.uid=o.uid||null;window.__bt=o.t||0;SAVE.cfg=Object.assign(SAVE.cfg,o.cfg||{});if(r2){SAVE.own=o.own||{};SAVE.eq=o.eq||{};SAVE.ks=o.ks||'tactico';SAVE.gs=o.gs||'tactico'}}}catch(e){}
const CFG=SAVE.cfg;
if(![0,1,2].includes(CFG.q))CFG.q=1;
function save(){if(window.__noSave)return;SAVE.t=Date.now();try{SAVE.pref=SAVE.pref||{};SAVE.pref.map=localStorage.getItem('ob_map')}catch(e){}let s;try{s=JSON.stringify(SAVE);localStorage.setItem(SKEY,s)}catch(e){}if(typeof idbPut=='function')idbPut(s||JSON.stringify(SAVE));if(window.__cq)window.__cq()}
const hex=n=>'#'+n.toString(16).padStart(6,'0');
const DEF={glove:'gcuero'},owns=(k,id)=>id=='base'||id==DEF[k]||!!SAVE.own[k+':'+id];
const skinOf=k=>SKL.find(q=>q.id==(SAVE.eq[k]||DEF[k]||'base'))||SKL[0];
function earn(n,why){if(!n||!G)return;SAVE.coins+=n;SAVE.xp+=n;G.earned=(G.earned||0)+n;G.ebr=G.ebr||{};G.ebr[why]=(G.ebr[why]||0)+n;save();
const el=document.createElement('div');el.className='cg';el.innerHTML='+'+n+' 🪙<small>'+why+'</small>';$('cg').appendChild(el);setTimeout(()=>el.remove(),1800)}
/* texturas de las skins (patrones) */
const SC={},TXs={};
function brushed(x){for(let y=0;y<128;y+=.5){x.fillStyle=(Math.random()<.5?'rgba(255,255,255,':'rgba(0,0,0,')+Math.random()*.07+')';x.fillRect(0,y,128,.5)}}
function skinCan(q){if(SC[q.id])return SC[q.id];if(q.t=='color')return null;const c=document.createElement('canvas');c.width=c.height=256;const x=c.getContext('2d');x.scale(2,2);
if(q.t=='metal'){x.fillStyle=hex(q.c1);x.fillRect(0,0,128,128);brushed(x)}
else if(q.t=='camo'){x.fillStyle=q.cs[0];x.fillRect(0,0,128,128);[q.cs[1],q.cs[2],q.cs[1]].forEach(col=>{x.fillStyle=col;for(let i=0;i<9;i++){x.beginPath();x.ellipse(Math.random()*128,Math.random()*128,10+Math.random()*18,5+Math.random()*10,Math.random()*3,0,7);x.fill()}})}
else if(q.t=='carbon'){for(let i=0;i<16;i++)for(let j=0;j<16;j++){const a=(i+j)%2;x.fillStyle=a?'#202228':'#0b0c0f';x.fillRect(j*8,i*8,8,8);x.fillStyle='rgba(255,255,255,'+(a?.1:.04)+')';x.fillRect(j*8,i*8,8,3)}const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,'rgba(255,255,255,.22)');g.addColorStop(.5,'rgba(255,255,255,0)');g.addColorStop(1,'rgba(0,0,0,.35)');x.fillStyle=g;x.fillRect(0,0,128,128);x.fillStyle=hex(q.c2);x.globalAlpha=.5;x.fillRect(0,60,128,3);x.globalAlpha=1}
else if(q.t=='hex'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);const r=12,hh=r*Math.sqrt(3);for(let row=-1;row<10;row++)for(let col=-1;col<10;col++){const cx=col*r*1.5,cy=row*hh+(col%2?hh/2:0);x.beginPath();for(let k=0;k<6;k++){const a=k*Math.PI/3;x.lineTo(cx+(r-1)*Math.cos(a),cy+(r-1)*Math.sin(a))}x.closePath();if(Math.random()<.3){x.globalAlpha=.3;x.fillStyle=hex(q.c1);x.fill();x.globalAlpha=1}x.strokeStyle=hex(q.c1);x.lineWidth=1.6;x.stroke()}}
else if(q.t=='fade'){const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,hex(q.c1));g.addColorStop(1,hex(q.c2));x.fillStyle=g;x.fillRect(0,0,128,128);for(let i=0;i<500;i++){x.fillStyle=Math.random()<.5?'rgba(255,255,255,.06)':'rgba(0,0,0,.07)';x.fillRect(Math.random()*128,Math.random()*128,2,2)}const g2=x.createLinearGradient(0,0,0,128);g2.addColorStop(0,'rgba(255,255,255,.3)');g2.addColorStop(.35,'rgba(255,255,255,0)');x.fillStyle=g2;x.fillRect(0,0,128,128)}
else if(q.t=='digital'){x.fillStyle=q.cs[0];x.fillRect(0,0,128,128);for(let i=0;i<16;i++)for(let j=0;j<16;j++){const r=Math.random();if(r<.35){x.fillStyle=q.cs[1];x.fillRect(j*8,i*8,8,8)}else if(r<.55){x.fillStyle=q.cs[2];x.fillRect(j*8,i*8,8,8)}}}
else if(q.t=='stripes'){x.fillStyle=hex(q.c1);x.fillRect(0,0,128,128);x.fillStyle='rgba(255,255,255,.12)';x.fillRect(0,0,128,128);x.fillStyle=hex(q.c2);for(let i=0;i<8;i++){const px=i*18+Math.random()*6,L=[],R2=[];for(let y=0;y<=128;y+=14){const o=(Math.random()-.5)*12;L.push([px+o,y]);R2.push([px+o+4+Math.random()*7,y])}x.beginPath();L.forEach((p,k)=>k?x.lineTo(p[0],p[1]):x.moveTo(p[0],p[1]));R2.reverse().forEach(p=>x.lineTo(p[0],p[1]));x.closePath();x.fill()}}
else if(q.t=='ice'){const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,hex(q.c1));g.addColorStop(1,hex(q.c2));x.fillStyle=g;x.fillRect(0,0,128,128);x.strokeStyle='rgba(255,255,255,.7)';x.lineWidth=1;for(let i=0;i<14;i++){x.beginPath();let px=Math.random()*128,py=Math.random()*128;x.moveTo(px,py);for(let k=0;k<4;k++){px+=(Math.random()-.5)*50;py+=(Math.random()-.5)*50;x.lineTo(px,py)}x.stroke()}x.fillStyle='rgba(255,255,255,.8)';for(let i=0;i<40;i++)x.fillRect(Math.random()*128,Math.random()*128,1.5,1.5)}
else if(q.t=='lava'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);x.lineCap='round';for(let pass=0;pass<2;pass++){x.strokeStyle=pass?'#ffd27a':hex(q.c1);x.lineWidth=pass?1.2:4;x.shadowColor=hex(q.c1);x.shadowBlur=pass?0:8;for(let i=0;i<9;i++){x.beginPath();let px=Math.random()*128,py=Math.random()*128;const sx=px,sy=py;x.moveTo(px,py);for(let k=0;k<5;k++){px+=(Math.random()-.5)*40;py+=(Math.random()-.5)*40;x.lineTo(px,py)}x.stroke()}}x.shadowBlur=0}
else if(q.t=='galaxy'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);['#7c3aed','#2563eb','#ec4899','#7c3aed'].forEach(col=>{const cx=Math.random()*128,cy=Math.random()*128,g=x.createRadialGradient(cx,cy,0,cx,cy,50);g.addColorStop(0,col+'aa');g.addColorStop(1,col+'00');x.fillStyle=g;x.fillRect(0,0,128,128)});for(let i=0;i<70;i++){x.fillStyle='rgba(255,255,255,'+(.4+Math.random()*.6)+')';const z=Math.random()<.12?2.2:1;x.fillRect(Math.random()*128,Math.random()*128,z,z)}}
else if(q.t=='scales'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);for(let row=0;row<18;row++)for(let col=-1;col<9;col++){const cx=col*16+(row%2?8:0),cy=row*7,g=x.createRadialGradient(cx,cy-3,1,cx,cy,10);g.addColorStop(0,hex(q.c1));g.addColorStop(1,hex(q.c2));x.fillStyle=g;x.beginPath();x.arc(cx,cy,9,0,Math.PI);x.fill();x.strokeStyle='rgba(0,0,0,.55)';x.lineWidth=1;x.stroke()}}
else if(q.t=='holo'){const g=x.createLinearGradient(0,0,128,64);for(let i=0;i<=8;i++)g.addColorStop(i/8,'hsl('+(i*60)%360+',85%,62%)');x.fillStyle=g;x.fillRect(0,0,128,128);x.fillStyle='rgba(255,255,255,.16)';for(let i=-4;i<10;i++){x.beginPath();x.moveTo(i*16,0);x.lineTo(i*16+8,0);x.lineTo(i*16-24,128);x.lineTo(i*16-32,128);x.fill()}const g2=x.createLinearGradient(0,0,0,128);g2.addColorStop(0,'rgba(255,255,255,.35)');g2.addColorStop(.5,'rgba(255,255,255,0)');g2.addColorStop(1,'rgba(0,0,0,.3)');x.fillStyle=g2;x.fillRect(0,0,128,128)}
else if(q.t=='leather'){x.fillStyle=hex(q.c1);x.fillRect(0,0,128,128);for(let i=0;i<2600;i++){x.fillStyle='rgba('+(Math.random()<.5?'255,255,255':'0,0,0')+','+(.03+Math.random()*.07)+')';x.fillRect(Math.random()*128,Math.random()*128,1.6,1.6)}
x.strokeStyle='rgba(0,0,0,.28)';x.lineWidth=1;for(let i=0;i<7;i++){x.beginPath();let px=Math.random()*128,py=Math.random()*128;x.moveTo(px,py);for(let k=0;k<4;k++){px+=(Math.random()-.5)*50;py+=(Math.random()-.5)*14;x.lineTo(px,py)}x.stroke()}
const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,'rgba(255,255,255,.14)');g.addColorStop(.5,'rgba(255,255,255,0)');g.addColorStop(1,'rgba(0,0,0,.25)');x.fillStyle=g;x.fillRect(0,0,128,128);
x.setLineDash([4,3]);x.strokeStyle='rgba(232,216,178,.8)';x.lineWidth=1.3;x.strokeRect(9,9,110,110);x.setLineDash([])}
else if(q.t=='knit'){x.fillStyle=hex(q.c1);x.fillRect(0,0,128,128);for(let i=0;i<32;i++){x.fillStyle=i%2?'rgba(0,0,0,.28)':'rgba(255,255,255,.1)';x.fillRect(i*4,0,2,128)}for(let y=0;y<128;y+=4)for(let i=0;i<32;i++){x.fillStyle='rgba(0,0,0,.18)';x.fillRect(i*4+(y/4%2)*2,y,2,1)}}
else if(q.t=='damascus'){const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,hex(q.c1));g.addColorStop(1,hex(q.c2));x.fillStyle=g;x.fillRect(0,0,128,128);for(let i=0;i<34;i++){x.strokeStyle=i%2?'rgba(215,221,229,'+(.25+Math.random()*.3)+')':'rgba(20,22,26,.6)';x.lineWidth=1+Math.random()*3;x.beginPath();const y0=i*4+Math.random()*3,a=2+Math.random()*5,f=.05+Math.random()*.07,ph=Math.random()*6;for(let px=0;px<=128;px+=4){const yy=y0+Math.sin(px*f+ph)*a+Math.sin(px*f*2.7+ph*2)*a*.5;px?x.lineTo(px,yy):x.moveTo(px,yy)}x.stroke()}}
else if(q.t=='casehard'){const g=x.createLinearGradient(0,0,128,128);g.addColorStop(0,'#6a5a3a');g.addColorStop(1,'#2a2418');x.fillStyle=g;x.fillRect(0,0,128,128);['#2b5fa8','#7a3fa0','#d9a63a','#2b5fa8','#3aa07a','#d9a63a'].forEach(col=>{for(let i=0;i<7;i++){const cx=Math.random()*128,cy=Math.random()*128,r=12+Math.random()*30,gr=x.createRadialGradient(cx,cy,0,cx,cy,r);gr.addColorStop(0,col+'cc');gr.addColorStop(1,col+'00');x.fillStyle=gr;x.fillRect(0,0,128,128)}})}
else if(q.t=='doppler'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);['#e0457b','#2a7bd9','#8a3fe0','#e0457b','#1fa4c9'].forEach(col=>{for(let i=0;i<4;i++){const cx=Math.random()*128,cy=Math.random()*128,r=22+Math.random()*34,gr=x.createRadialGradient(cx,cy,0,cx,cy,r);gr.addColorStop(0,col+'ee');gr.addColorStop(1,col+'00');x.fillStyle=gr;x.fillRect(0,0,128,128)}});x.strokeStyle='rgba(0,0,0,.35)';x.lineWidth=3;for(let i=0;i<6;i++){x.beginPath();const y0=Math.random()*128;for(let px=0;px<=128;px+=6){const yy=y0+Math.sin(px*.08+i)*10;px?x.lineTo(px,yy):x.moveTo(px,yy)}x.stroke()}}
else if(q.t=='web'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);const g=x.createRadialGradient(64,64,5,64,64,90);g.addColorStop(0,hex(q.c1));g.addColorStop(1,'#2a0710');x.fillStyle=g;x.fillRect(0,0,128,128);x.strokeStyle='rgba(8,2,4,.9)';for(let i=0;i<22;i++){x.lineWidth=.8+Math.random()*1.6;x.beginPath();let px=Math.random()*128,py=Math.random()*128;x.moveTo(px,py);for(let k=0;k<6;k++){px+=(Math.random()-.5)*60;py+=(Math.random()-.5)*60;x.lineTo(px,py)}x.stroke()}}
else if(q.t=='titanium'){const g=x.createLinearGradient(0,0,128,0);g.addColorStop(0,hex(q.c1));g.addColorStop(.5,hex(q.c2));g.addColorStop(1,hex(q.c1));x.fillStyle=g;x.fillRect(0,0,128,128);brushed(x)}
else if(q.t=='snow'){x.fillStyle=hex(q.c1);x.fillRect(0,0,128,128);['#aeb9c4','#7d8896','#c8d1da'].forEach(col=>{x.fillStyle=col;for(let i=0;i<9;i++){x.beginPath();x.ellipse(Math.random()*128,Math.random()*128,8+Math.random()*16,4+Math.random()*9,Math.random()*3,0,7);x.fill()}})}
else if(q.t=='circuit'){x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);x.strokeStyle=hex(q.c1);x.lineWidth=2;x.shadowColor=hex(q.c1);x.shadowBlur=6;for(let i=0;i<16;i++){x.beginPath();let px=(Math.random()*8|0)*16+8,py=(Math.random()*8|0)*16+8;x.moveTo(px,py);for(let k=0;k<4;k++){if(k%2)py+=((Math.random()*3|0)-1)*16;else px+=((Math.random()*3|0)-1)*16;x.lineTo(px,py)}x.stroke();x.fillStyle=hex(q.c1);x.beginPath();x.arc(px,py,3,0,7);x.fill()}x.shadowBlur=0}
else{x.fillStyle=hex(q.c2);x.fillRect(0,0,128,128);x.strokeStyle=hex(q.c1);x.lineWidth=4;x.shadowColor=hex(q.c1);x.shadowBlur=10;for(let i=-2;i<6;i++){x.beginPath();x.moveTo(i*32,0);x.lineTo(i*32+64,64);x.lineTo(i*32,128);x.stroke()}x.fillStyle=hex(q.c1);[[20,20],[100,100],[100,28],[28,100]].forEach(p=>{x.beginPath();x.arc(p[0],p[1],3,0,7);x.fill()})}
if(!isG(q)&&q.t!='metal'&&q.t!='titanium'){for(let i=0;i<22;i++){x.strokeStyle=Math.random()<.5?'rgba(255,255,255,.16)':'rgba(0,0,0,.2)';x.lineWidth=.5;x.beginPath();const px=Math.random()*128,py=Math.random()*128;x.moveTo(px,py);x.lineTo(px+(Math.random()-.5)*44,py+(Math.random()-.5)*8);x.stroke()}for(let i=0;i<140;i++){x.fillStyle='rgba(0,0,0,'+Math.random()*.1+')';x.fillRect(Math.random()*128,Math.random()*128,1,1)}}
return SC[q.id]=c}
function texFor(q){if(TXs[q.id])return TXs[q.id];const t=new THREE.CanvasTexture(skinCan(q));t.wrapS=t.wrapT=THREE.RepeatWrapping;t.encoding=THREE.sRGBEncoding;return TXs[q.id]=t}
/* ===== acabados: rugosidad, metal y relieve por tipo de skin ===== */
const FIN={metal:[.34,.85,0],camo:[.7,.05,.4],color:[.48,.3,.25],carbon:[.3,.1,.7],hex:[.45,.2,.6],fade:[.32,.55,.2],digital:[.7,.05,.25],stripes:[.6,.05,.25],ice:[.15,.1,.4],lava:[.6,.05,.8],scales:[.38,.4,1.1],galaxy:[.35,.15,.15],holo:[.2,.85,.15],neon:[.45,.1,.25],damascus:[.32,.85,.35],casehard:[.32,.8,.2],doppler:[.24,.7,.15],web:[.35,.3,.4],titanium:[.3,.9,0],snow:[.75,0,.25],leather:[.75,0,.9],knit:[.92,0,1.2]};
/* cepillado fino para el metal: varía el brillo en vetas, sin relieve */
let BR;
function brushTex(){if(BR)return BR;const c=cvs(256,256),x=c.getContext('2d');x.fillStyle='rgb(228,228,228)';x.fillRect(0,0,256,256);for(let y=0;y<256;y++){const v=200+Math.random()*55|0;x.fillStyle='rgba('+v+','+v+','+v+',.7)';x.fillRect(0,y,256,1)}BR=new THREE.CanvasTexture(c);BR.wrapS=BR.wrapT=THREE.RepeatWrapping;BR.anisotropy=8;return BR}

const BT={};let GT;
function grainTex(){if(GT)return GT;const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d'),I=x.createImageData(128,128);for(let i=0;i<128*128;i++){const v=118+Math.random()*40;I.data[i*4]=I.data[i*4+1]=I.data[i*4+2]=v;I.data[i*4+3]=255}x.putImageData(I,0,0);GT=new THREE.CanvasTexture(c);GT.wrapS=GT.wrapT=THREE.RepeatWrapping;GT.repeat.set(3,3);return GT}
/* mapa de relieve: luminosidad de la textura + grano fino */
function bumpFor(q){if(BT[q.id])return BT[q.id];const can=skinCan(q);if(!can)return BT[q.id]=grainTex();const c=document.createElement('canvas');c.width=c.height=256;const x=c.getContext('2d');x.drawImage(can,0,0,256,256);const I=x.getImageData(0,0,256,256),d=I.data;
for(let i=0;i<d.length;i+=4){const l=d[i]*.3+d[i+1]*.59+d[i+2]*.11,v=Math.max(0,Math.min(255,128+(l-128)*1.15+(Math.random()-.5)*10));d[i]=d[i+1]=d[i+2]=v;d[i+3]=255}
x.putImageData(I,0,0);const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.anisotropy=4;return BT[q.id]=t}
function skinMat(d,q,soft){const tx=q.t!='color'?texFor(q):null,f=FIN[q.t]||FIN.color,nt=isG(q);
d.map=tx;d.color.setHex(tx?0xffffff:q.c1).convertSRGBToLinear();d.emissiveMap=nt?tx:null;d.emissive.setHex(nt?0xffffff:(q.em||0)).convertSRGBToLinear();d.emissiveIntensity=nt?.9:(q.em?1:0);
d.roughness=f[0];d.metalness=f[1];d.envMapIntensity=.4+f[1]*.8;d.bumpMap=f[2]?bumpFor(q):null;d.bumpScale=f[2];d.roughnessMap=f[1]>=.7?brushTex():null;
if(q.id=='negro'){d.roughness=.75;d.metalness=.05;d.envMapIntensity=.45}
if(soft){/* guantes: tela o cuero; solo las skins metálicas conservan un leve satinado */const mt=q.t=='metal';d.roughness=mt?.5:Math.max(f[0],.7);d.metalness=mt?.25:0;d.envMapIntensity=.4;d.roughnessMap=null}d.needsUpdate=true}
function applyGlove(){mats();const q=skinOf('glove'),s=GST.find(z=>z.id==SAVE.gs)||GST[0],nt=isG(q);skinMat(GLV,q,true);skinMat(GLF,q,true);
GLK.color.setHex(nt?q.c1:q.c2).convertSRGBToLinear();GLK.emissive.setHex(nt?q.c1:0).convertSRGBToLinear();GLK.emissiveIntensity=nt?.6:0;GLK.bumpMap=grainTex();GLK.bumpScale=1.5;GLK.needsUpdate=true;
if(s.tips){GLF.map=null;GLF.emissiveMap=null;GLF.color.setHex(0xd6ac84).convertSRGBToLinear();GLF.emissive.setHex(0);GLF.emissiveIntensity=0;GLF.roughness=.65;GLF.metalness=0;GLF.envMapIntensity=.4;GLF.bumpMap=grainTex();GLF.needsUpdate=true}
GLP.pl.forEach(m=>m.visible=!!s.pl);GLP.cf.forEach(m=>{m.scale.y=s.cuff/.09;m.position.copy(m.userData.p).addScaledVector(m.userData.d,s.cuff/2)})}
function applySkin(k){const q=skinOf(k);if(k=='glove')return applyGlove();const u=guns[k]&&guns[k].userData.sk;if(!u)return;const nt=isG(q);skinMat(u.d,q);
u.ac.color.setHex(nt?q.c1:q.c2).convertSRGBToLinear();u.ac.emissive.setHex(nt?q.c1:0).convertSRGBToLinear();u.ac.emissiveIntensity=nt?.6:0;u.ac.bumpMap=grainTex();u.ac.bumpScale=1.4;u.ac.needsUpdate=true}
function applyAllSkins(){buildKnife();for(const k in WP)applySkin(k);applySkin('glove')}
/* ===== cuchillos: perfil de hoja (en metros, x = a lo largo, y = ancho) y empuñadura por estilo ===== */
const KS=[
{id:'tactico',n:'Táctico',th:.011,fu:[.05,.22],cmd:[['m',0,.02],['l',.25,.02],['q',.33,.019,.37,-.004],['q',.2,-.032,.03,-.024],['l',0,-.022]]},
{id:'karambit',n:'Karambit',th:.011,fu:null,cmd:[['m',0,.022],['b',.1,.034,.21,0,.2,-.15],['b',.15,-.055,.08,-.016,0,-.012]]},
{id:'bayoneta',n:'Bayoneta',th:.012,fu:[.04,.3],cmd:[['m',0,.026],['l',.06,.026],['l',.07,.03],['l',.08,.026],['l',.09,.03],['l',.1,.026],['l',.11,.03],['l',.12,.026],['l',.13,.03],['l',.14,.026],['l',.22,.026],['q',.33,.02,.4,-.002],['q',.22,-.03,0,-.026]]},
{id:'daga',n:'Daga',th:.014,fu:null,cmd:[['m',0,.017],['l',.38,.001],['l',.4,0],['l',.38,-.001],['l',0,-.017]]},
{id:'navaja',n:'Navaja',th:.01,fu:null,cmd:[['m',0,.018],['l',.2,.018],['q',.26,.016,.29,-.006],['q',.15,-.026,0,-.02]]},
{id:'kukri',n:'Kukri',th:.013,fu:[.05,.3],cmd:[['m',0,.018],['l',.12,.018],['b',.22,.02,.32,.07,.46,0],['b',.36,-.045,.2,-.075,.1,-.045],['l',0,-.026]]}];
const KH={
tactico:(k,m)=>{box(.04,.056,.2,0,0,.01,m.ac,k);for(let i=0;i<6;i++)box(.044,.06,.008,0,0,-.06+i*.028,m.dk,k);box(.072,.034,.014,0,0,-.108,m.mt,k);cyl(.023,.019,.03,m.mt,k,0,0,.13,'z')},
karambit:(k,m)=>{box(.036,.05,.13,0,0,0,m.ac,k);for(let i=0;i<3;i++)box(.04,.01,.02,0,-.026,-.04+i*.035,m.dk,k);const t=new THREE.Mesh(gc('kr',()=>new THREE.TorusGeometry(.03,.006,8,20)),m.mt);t.rotation.y=Math.PI/2;t.position.set(0,-.012,.115);k.add(t);box(.04,.056,.016,0,0,-.075,m.mt,k)},
bayoneta:(k,m)=>{box(.042,.058,.2,0,0,.01,m.ac,k);for(let i=0;i<8;i++)box(.046,.062,.006,0,0,-.07+i*.024,m.dk,k);box(.09,.016,.018,0,-.004,-.108,m.mt,k);const t=new THREE.Mesh(gc('kb',()=>new THREE.TorusGeometry(.013,.004,8,14)),m.mt);t.position.set(0,.03,-.098);k.add(t);box(.03,.02,.03,0,-.02,.128,m.mt,k)},
daga:(k,m)=>{cyl(.017,.017,.2,m.ac,k,0,0,.01,'z');for(let i=0;i<9;i++)cyl(.0195,.0195,.006,m.dk,k,0,0,-.08+i*.022,'z');box(.1,.012,.014,0,0,-.108,m.mt,k);[-1,1].forEach(e=>ball(.009,.009,.009,m.mt,k,e*.05,0,-.108));ball(.024,.024,.024,m.mt,k,0,0,.125)},
navaja:(k,m)=>{[-1,1].forEach(e=>box(.012,.054,.17,e*.019,0,.015,m.ac,k));box(.012,.044,.17,0,0,.015,m.mt,k);cyl(.01,.01,.05,m.mt,k,0,0,-.085,'x');box(.022,.01,.16,0,.03,.015,m.mt,k);cyl(.007,.007,.045,m.mt,k,0,.028,-.12,'x')},
kukri:(k,m)=>{cyl(.026,.02,.16,m.ac,k,0,0,.04,'z');cyl(.027,.027,.02,m.mt,k,0,0,-.098,'z');box(.06,.05,.02,0,0,.14,m.mt,k)}};
function kShape(cmd){const s=new THREE.Shape();cmd.forEach(c=>c[0]=='m'?s.moveTo(c[1],c[2]):c[0]=='l'?s.lineTo(c[1],c[2]):c[0]=='q'?s.quadraticCurveTo(c[1],c[2],c[3],c[4]):s.bezierCurveTo(c[1],c[2],c[3],c[4],c[5],c[6]));return s}
function kGeo(st){return gc('kb'+st.id,()=>{const gm=new THREE.ExtrudeGeometry(kShape(st.cmd),{depth:st.th,bevelEnabled:true,bevelThickness:st.th*.35,bevelSize:st.th*.45,bevelSegments:2,curveSegments:10});gm.translate(0,0,-st.th/2);const uv=gm.attributes.uv;for(let i=0;i<uv.count;i++)uv.setXY(i,uv.getX(i)*3.5,uv.getY(i)*3.5);return gm})}
/* (re)construye la hoja y la empuñadura del estilo elegido; se llama al iniciar y al cambiar de estilo */
function buildKnife(g){g=g||guns.knife;if(!g||!g.userData.kb)return;const kb=g.userData.kb,m=g.userData.km,st=KS.find(z=>z.id==SAVE.ks)||KS[0],r=RND;RND=true;
while(kb.children.length)kb.remove(kb.children[0]);
const bl=new THREE.Mesh(kGeo(st),m.d);bl.rotation.y=Math.PI/2;bl.position.set(0,0,-.105);kb.add(bl);
if(st.fu){const a=st.fu[0],b=st.fu[1];[-1,1].forEach(e=>{const f=box(.002,.008,b-a,e*(st.th*.85+.0006),.004,-.105-(a+b)/2,m.dk,kb);f.castShadow=false})}
KH[st.id](kb,m);RND=r}
/* mano enguantada sujetando el cuchillo */
function knifeHand(g,ex){ball(.038,.034,.06,GLV,g,.018,.006,.065);
for(let i=0;i<4;i++){const z=i*.024;limb(.0125,.0105,.06,GLV,g,.004,-.032,z).rotation.z=Math.PI/2;ball(.0115,.0115,.0115,GLF,g,-.03,-.018,z)}
limb(.013,.011,.05,GLV,g,-.004,.032,-.03).rotation.x=Math.PI/2;ball(.012,.012,.012,GLF,g,-.004,.032,-.058);
GLP.pl.push(box(.01,.04,.055,.058,.004,.065,GLK,ex))}
function mkKnife(){mats();const g=new THREE.Group(),ex=new THREE.Group(),kb=new THREE.Group(),d=M(0xb8c0c8,PB(.18,1)),ac=M(0x2b2e34,PB(.6,.2)),dk=M(0x15171a,PB(.5,.6)),mt=M(0x8a9098,PB(.3,.95)),sl=M(0x2d3a4f);
g.add(ex);g.add(kb);g.userData.kb=kb;g.userData.km={d,ac,dk,mt};
knifeHand(g,ex);const a0=[.02,-.01,.09],a1=[.13,-.2,.55];arm(a0,a1,sl,g);cuff(ex,a0,a1);
const fl=new THREE.Mesh(new THREE.SphereGeometry(.01,4,4),new THREE.MeshBasicMaterial({color:0xffffff}));fl.visible=false;g.add(fl);g.userData.fl=fl;g.userData.sk={d,ac};const trl=new THREE.Mesh(new THREE.RingGeometry(.22,.26,24,1,0,1.7),new THREE.MeshBasicMaterial({color:0xffffff,transparent:true,opacity:0,side:2,depthWrite:false}));trl.position.set(0,-.05,-.55);trl.visible=false;vm.add(trl);g.userData.trail=trl;
g.position.set(.2,-.2,-.42);g.visible=false;vm.add(g);buildKnife(g);return g}
let fr=0;
function adapt(){if(++fr%3==0)R.shadowMap.needsUpdate=true}
function applyQuality(){if(!ready)return;R.setPixelRatio([.8,1,1.25][CFG.q]);R.shadowMap.autoUpdate=false;R.shadowMap.needsUpdate=true;
sc.traverse(o=>{[].concat(o.material||[]).forEach(m=>{if(m.map&&m.map.bm){const b=m.map.bm;if(m.bumpMap!==b){m.bumpMap=b;m.needsUpdate=true}}})});sun.castShadow=CFG.q>0;const z=CFG.q>1?2048:1024;if(sun.shadow.mapSize.x!=z){sun.shadow.mapSize.set(z,z);if(sun.shadow.map){sun.shadow.map.dispose();sun.shadow.map=null}}resize()}
/* dibujo 2D de armas y cuchillo para el inventario */
function drawGun(c2,k,q){const x=c2.getContext('2d'),w=c2.width,h=c2.height,can=skinCan(q),nt=isG(q);x.clearRect(0,0,w,h);x.save();x.translate(w/2,h/2);const s2=w/290;x.scale(s2,s2);
const fill=can?x.createPattern(can,'repeat'):hex(q.c1),cc=hex(nt?q.c1:q.c2),DK='#16181c',MT='#9aa1aa';
x.shadowColor=nt?hex(q.c1):q.em?hex(q.em):'rgba(0,0,0,.6)';x.shadowBlur=nt||q.em?16:6;
const R=(c,X,Y,W,H,r,rot)=>{x.save();if(rot){x.translate(X+W/2,Y+H/2);x.rotate(rot);X=-W/2;Y=-H/2}x.fillStyle=c;x.beginPath();if(x.roundRect)x.roundRect(X,Y,W,H,r||2);else x.rect(X,Y,W,H);x.fill();x.restore()},
GL=(X,Y,W)=>{x.save();x.shadowBlur=0;x.fillStyle='rgba(255,255,255,.22)';x.fillRect(X+2,Y+1.5,W-4,2.5);x.restore()};
if(k=='knife'){const st=KS.find(z=>z.id==SAVE.ks)||KS[0],sc=520,len=Math.max(...st.cmd.map(c=>c[c.length-2])),X0=-len*sc/2+55,Y0=st.id=='karambit'?-26:2,p=new Path2D();
cmdPath(p,st.cmd);const q2=new Path2D();q2.addPath(p,new DOMMatrix([sc,0,0,-sc,X0,Y0]));
const hl=st.id=='kukri'?120:st.id=='daga'?100:st.id=='navaja'?96:105;R(cc,X0-hl,Y0-12,hl,24,8);
if(st.id=='karambit'){x.strokeStyle=MT;x.lineWidth=5;x.beginPath();x.arc(X0-hl-8,Y0+4,16,0,7);x.stroke()}
if(st.id=='bayoneta'||st.id=='tactico'){x.fillStyle=DK;for(let i=0;i<6;i++)x.fillRect(X0-hl+12+i*14,Y0-12,5,24)}
if(st.id=='daga'){x.fillStyle=DK;for(let i=0;i<8;i++)x.fillRect(X0-hl+8+i*11,Y0-12,4,24)}
R(MT,X0-4,Y0-22,8,44,2);
x.fillStyle=fill;x.fill(q2);x.save();x.shadowBlur=0;x.strokeStyle='rgba(255,255,255,.55)';x.lineWidth=1.2;x.stroke(q2);x.restore()}
else if(k=='glove'){const gs=GST.find(z=>z.id==SAVE.gs)||GST[0],ch=gs.cuff*300;
R(fill,-38,30,76,ch,6);R(DK,-38,30,76,4,2);
const fx=[-33,-17,-1,15],fh=[46,54,56,48];fx.forEach((X,i)=>{R(fill,X,-62+(54-fh[i]),16,fh[i]+8,8);if(gs.tips)R('#d6ac84',X,-62+(54-fh[i]),16,14,8)});
R(fill,-38,-12,76,50,14);R(fill,-58,-4,24,40,10,-.5);if(gs.tips)R('#d6ac84',-62,6,14,14,7);
if(gs.pl){R(cc,-34,-14,68,12,5);GL(-34,-14,68)}
x.save();x.shadowBlur=0;x.strokeStyle='rgba(0,0,0,.35)';x.lineWidth=1.2;[-17,-1,15].forEach(X=>{x.beginPath();x.moveTo(X,-8);x.lineTo(X,22);x.stroke()});x.restore();GL(-38,-12,76)}
else if(k=='pistola'){R(fill,-44,-20,92,22,4);GL(-44,-20,92);R(DK,-40,2,70,10,2);R(cc,-42,8,22,42,4,.16);R(DK,-14,12,22,3,1);R(MT,46,-14,10,10,1);R(DK,38,-27,6,8,1);R(DK,-46,-27,8,8,1);x.fillStyle=DK;for(let i=0;i<5;i++)x.fillRect(-46+i*4,-18,2,16);R(DK,-44,-4,92,2,1)}
else if(k=='smg'){R(MT,-112,-4,50,3,1);R(MT,-112,8,50,3,1);R(DK,-116,-8,7,26,2);R(fill,-62,-16,96,30,4);GL(-62,-16,96);R(DK,-60,-24,90,7,2);R(cc,30,-6,46,24,4);R(fill,36,-14,64,20,4);R(DK,-20,12,16,50,3,.15);R(cc,-50,14,18,34,4,.22);R(MT,98,-9,22,9,1);R(DK,92,-26,5,12,1);R(DK,-56,-28,10,6,1);x.fillStyle=DK;for(let i=0;i<5;i++)x.fillRect(46+i*10,-10,5,5)}
else if(k=='esco'){R(cc,-130,-12,74,28,6,.05);R(DK,-134,-14,8,32,2);R(fill,-58,-18,54,30,4);GL(-58,-18,54);R(MT,-6,-16,128,8,1);R(DK,-6,-3,104,8,1);R(cc,26,-8,52,20,4);x.fillStyle=DK;for(let i=0;i<6;i++)x.fillRect(32+i*8,-8,3,20);R(cc,-50,14,16,32,3,.2);for(let i=0;i<5;i++){R('#b3261e',-54+i*7,-14,5,11,1);R(MT,-54+i*7,-4,5,3,1)}R(DK,100,-20,5,9,1)}
else if(k=='rifle'){R(cc,-138,-12,52,28,4);R(DK,-142,-14,8,32,2);R(DK,-90,-6,28,10,2);R(fill,-64,-18,74,32,4);GL(-64,-18,74);R(DK,-60,12,68,14,3);R(DK,-22,26,20,44,4,.12);R(cc,-54,14,18,36,4,.22);R(fill,10,-15,72,28,4);x.fillStyle=DK;for(let i=0;i<5;i++)x.fillRect(18+i*12,-6,6,6);R(DK,-62,-26,144,6,2);R(MT,80,-6,38,8,1);R(DK,114,-9,20,14,2);R(DK,94,-28,5,14,1);R(DK,-54,-30,9,10,1)}
else{R(cc,-142,-10,74,32,6);R(DK,-146,-12,8,36,2);R(fill,-68,-18,62,28,4);GL(-68,-18,62);R(MT,-8,-10,140,8,1);R(DK,126,-13,17,15,3);R(cc,-6,-5,72,20,4);R('#6cc3ff',-44,-44,5,16,1);R(DK,-40,-42,100,14,6);R(DK,-50,-44,14,18,4);R(DK,56,-46,20,22,5);R('#6cc3ff',76,-42,3,14,1);R(DK,-26,-28,8,10,1);R(DK,36,-28,8,10,1);R(MT,-72,-24,22,5,2);R(DK,-26,10,16,20,2);R(cc,-58,12,16,34,3,.18);R(DK,16,18,54,4,1)}
x.restore()}
function cmdPath(p,cmd){cmd.forEach(c=>c[0]=='m'?p.moveTo(c[1],c[2]):c[0]=='l'?p.lineTo(c[1],c[2]):c[0]=='q'?p.quadraticCurveTo(c[1],c[2],c[3],c[4]):p.bezierCurveTo(c[1],c[2],c[3],c[4],c[5],c[6]));p.closePath()}
let tt=0;function toast(m){const t=$('toast');t.textContent=m;t.style.opacity=1;clearTimeout(tt);tt=setTimeout(()=>t.style.opacity=0,2000)}
function refreshTop(){$('cn').textContent=SAVE.coins.toLocaleString('es-ES');const lv=1+Math.floor(Math.sqrt(SAVE.xp/150)),b0=150*(lv-1)**2,b1=150*lv**2;$('plvl').textContent='Nivel '+lv;$('xpb').style.width=Math.max(4,100*(SAVE.xp-b0)/(b1-b0))+'%'}
function paneShow(id){document.querySelectorAll('.pane').forEach(p=>p.classList.toggle('on',p.id=='p_'+id));if(id=='inv')renderInv();if(id=='cases')renderCases();if(id=='set')renderSet()}
/* ---- inventario ---- */
const WN=k=>k=='glove'?'Guantes':WP[k].n,skinsFor=k=>SKL.filter(q=>(!q.only||q.only.includes(k))&&!(k=='glove'&&q.id=='base'));
function renderInv(){const eq=skinOf(invW),L2=skinsFor(invW),n=L2.filter(q=>owns(invW,q.id)).length;
$('invw').innerHTML=[...Object.keys(WP),'glove'].map(k=>`<button class="wt${k==invW?' on':''}" data-w="${k}">${WN(k)}</button>`).join('');
$('invn').textContent=WN(invW)+' — '+eq.n;$('invr').textContent=RAR[eq.r].n+' · '+n+'/'+L2.length;$('invr').style.color=RAR[eq.r].c;drawGun($('invc'),invW,eq);
const sl=invW=='knife'?KS:invW=='glove'?GST:[],cur=invW=='knife'?SAVE.ks:SAVE.gs;$('invs').innerHTML=sl.map(z=>`<button class="${z.id==cur?'on':''}" data-s="${z.id}">${z.n}</button>`).join('');
$('invg').innerHTML=L2.map(q=>`<button class="sk${q.id==eq.id?' eq':''}${owns(invW,q.id)?'':' lk'}" data-id="${q.id}" style="--rc:${RAR[q.r].c}"><canvas width="160" height="72"></canvas><b>${q.n}</b><small>${RAR[q.r].n}</small>${owns(invW,q.id)?(q.id==eq.id?'<em>EQUIPADA</em>':''):'<em>🔒</em>'}</button>`).join('');
[...$('invg').children].forEach((b,i)=>drawGun(b.querySelector('canvas'),invW,L2[i]))}
$('invw').onclick=e=>{const b=e.target.closest('[data-w]');if(b){invW=b.dataset.w;renderInv()}};
$('invs').onclick=e=>{const b=e.target.closest('[data-s]');if(!b)return;if(invW=='knife'){SAVE.ks=b.dataset.s;buildKnife();applySkin('knife')}else if(invW=='glove'){SAVE.gs=b.dataset.s;applyGlove()}save();renderInv();snd(700,.06)};
$('invg').onclick=e=>{const b=e.target.closest('[data-id]');if(!b)return;const id=b.dataset.id;if(owns(invW,id)){SAVE.eq[invW]=id;save();applySkin(invW);renderInv();snd(700,.06);toast('✔ Equipada: '+WN(invW)+' · '+skinOf(invW).n)}else toast('🔒 Consíguela abriendo cajas en la tienda')};
/* ---- tienda / cajas ---- */
const CASES=[{id:0,n:'Caja Táctica',cost:500,w:[70,24,5,1],c:'#4aa3ff',d:'Skins de armas, cuchillo y guantes',pool:null},{id:1,n:'Caja Élite',cost:1500,w:[30,45,20,5],c:'#c084fc',d:'Más probabilidades de épicas y legendarias',pool:null},{id:2,n:'Caja Cuchillo',cost:900,w:[45,38,13,4],c:'#f5a524',d:'Solo skins de cuchillo',pool:['knife']},{id:3,n:'Caja Guantes',cost:800,w:[40,38,16,6],c:'#34d399',d:'Solo skins de guantes',pool:['glove']}];
const rollTier=w=>{let r=Math.random()*w.reduce((a,b)=>a+b,0);for(let i=0;i<w.length;i++){r-=w[i];if(r<0)return i}return 0};
function dropItem(c){const ks=c.pool||[...Object.keys(WP),'glove'],t=rollTier(c.w),k=ks[Math.random()*ks.length|0],list=skinsFor(k).filter(q=>q.r==t&&q.id!='base');return{k,q:list[Math.random()*list.length|0]}}
function renderCases(){$('cases').innerHTML=CASES.map(c=>`<div class="case" style="--cc:${c.c}"><svg viewBox="0 0 24 24" fill="none" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7l9-4 9 4v10l-9 4-9-4z"/><path d="M3 7l9 4 9-4M12 11v10"/></svg><b>${c.n}</b><small>${c.d}</small><div class="odds">${c.w.map((p,i)=>`<span style="color:${RAR[i].c}">${RAR[i].n} ${p}%</span>`).join('')}</div><button class="big" data-c="${c.id}" ${SAVE.coins<c.cost?'disabled':''}>ABRIR · ${c.cost} 🪙</button></div>`).join('')}
$('cases').onclick=e=>{const b=e.target.closest('[data-c]');if(b)openCase(+b.dataset.c)};
function openCase(ci,free){const c=CASES[ci];if((!free&&SAVE.coins<c.cost)||rolling)return;rolling=true;if(!free)SAVE.coins-=c.cost;save();refreshTop();
const res=dropItem(c),strip=[];for(let i=0;i<46;i++)strip.push(i==40?res:dropItem(c));
const st=$('rollst');st.innerHTML=strip.map(it=>`<div class="rc" style="--rc:${RAR[it.q.r].c}"><canvas width="220" height="100"></canvas><small>${WN(it.k)}</small><b>${it.q.n}</b></div>`).join('');
[...st.children].forEach((el,i)=>drawGun(el.querySelector('canvas'),strip[i].k,strip[i].q));
$('rollres').innerHTML='';$('roll').classList.add('on');st.style.transition='none';st.style.transform='translateX(0)';
const off=40*130+65-st.parentElement.clientWidth/2+(Math.random()-.5)*60;
requestAnimationFrame(()=>requestAnimationFrame(()=>{st.style.transition='transform 5s cubic-bezier(.1,.7,.12,1)';st.style.transform='translateX('+(-off)+'px)'}));setTimeout(()=>finishRoll(res),5250)}
function finishRoll(res){let msg;if(owns(res.k,res.q.id)){const rf=[30,80,250,800][res.q.r];SAVE.coins+=rf;msg='Duplicada · +'+rf+' monedas'}else{SAVE.own[res.k+':'+res.q.id]=true;msg='¡Nueva skin añadida a tu inventario!'}save();refreshTop();
$('rollres').innerHTML=`<div class="rr" style="--rc:${RAR[res.q.r].c}"><canvas id="rrc" width="520" height="230"></canvas><b>${WN(res.k)} — ${res.q.n}</b><span style="color:${RAR[res.q.r].c}">${RAR[res.q.r].n}</span><small>${msg}</small><button class="big" id="rok">ACEPTAR</button></div>`;drawGun($('rrc'),res.k,res.q);snd(res.q.r>=2?900:600,.25);
$('rok').onclick=()=>{$('roll').classList.remove('on');rolling=false;renderCases();if($('p_pass').classList.contains('on'))paneShow('pass')}}
/* ---- mira personalizada ---- */
const XD={s:'c',c:'#33ff33',len:8,w:2,gap:5,op:1,b:1},XC=Object.assign({},XD,CFG.x||{});
function xhSvg(){const{s:t,c,len,w,gap,op,b}=XC,o=b?2:0;let sh=[];const rc=(x,y,W,H)=>sh.push(`x="${x}" y="${y}" width="${W}" height="${H}"`);
if(t=='c'||t=='cp'||t=='t'){rc(-gap-len,-w/2,len,w);rc(gap,-w/2,len,w);rc(-w/2,gap,w,len);if(t!='t')rc(-w/2,-gap-len,w,len)}
if(t=='cp'||t=='t')rc(-w/2,-w/2,w,w);
let g=sh.map(a=>`<rect ${a} fill="${c}" stroke="#000" stroke-width="${o}" paint-order="stroke"/>`).join('');
const dot=r=>(b?`<circle r="${r+1}" fill="#000"/>`:'')+`<circle r="${r}" fill="${c}"/>`;
if(t=='p')g=dot(Math.max(w,len/3));
if(t=='o'){const r=gap+len;g=(b?`<circle r="${r}" fill="none" stroke="#000" stroke-width="${w+2}"/>`:'')+`<circle r="${r}" fill="none" stroke="${c}" stroke-width="${w}"/>`+dot(w/1.5)}
return `<svg viewBox="-40 -40 80 80"><g opacity="${op}"><g class="l">${g}</g><g class="ads">${dot(2.5)}</g></g></svg>`}
function xhApply(){const h=xhSvg();$('ch').innerHTML=h;$('xpv').innerHTML=h;document.querySelectorAll('.xr').forEach(i=>{const k=i.dataset.x;i.value=XC[k];$('x_'+k).textContent=k=='op'?Math.round(XC[k]*100)+'%':XC[k]});
document.querySelectorAll('.xs').forEach(e=>e.classList.toggle('on',e.dataset.s==XC.s));document.querySelectorAll('.xc').forEach(e=>e.classList.toggle('on',e.dataset.c==XC.c));document.querySelectorAll('.xb').forEach(e=>e.classList.toggle('on',+e.dataset.b==XC.b));$('xcol').value=XC.c}
function xhSet(k,v){XC[k]=v;CFG.x=XC;save();xhApply()}
document.querySelectorAll('.xr').forEach(i=>i.oninput=()=>xhSet(i.dataset.x,+i.value));
$('p_set').addEventListener('click',e=>{const b=e.target.closest('.xs,.xc,.xb');if(!b)return;if(b.matches('.xs'))xhSet('s',b.dataset.s);else if(b.matches('.xc'))xhSet('c',b.dataset.c);else xhSet('b',+b.dataset.b);snd(520,.04)});
{const l='<path d="M2 12h6M16 12h6M12 16v6"/>',u='<path d="M12 2v6"/>',p='<circle cx="12" cy="12" r="2" fill="currentColor"/>',ic={c:l+u,cp:l+u+p,t:l+p,p:'<circle cx="12" cy="12" r="4" fill="currentColor"/>',o:'<circle cx="12" cy="12" r="8"/>'+p};
document.querySelectorAll('.xs').forEach(b=>b.insertAdjacentHTML('afterbegin',`<svg class="xi" viewBox="0 0 24 24">${ic[b.dataset.s]}</svg>`))}
$('xcol').oninput=e=>xhSet('c',e.target.value);
if(BD[CFG.dif]){dif=CFG.dif;document.querySelectorAll('.df[data-d]').forEach(x=>x.classList.toggle('sel',+x.dataset.d==dif))}
$('xreset').onclick=()=>{Object.assign(XC,XD);CFG.x=XC;save();xhApply()};xhApply();
/* ---- ajustes ---- */
function renderSet(){$('ssens').value=CFG.sens;$('svol').value=CFG.vol;$('sensv').textContent=CFG.sens.toFixed(2)+'×';$('volv').textContent=Math.round(CFG.vol*100)+'%';document.querySelectorAll('.qb[data-q]').forEach(b=>b.classList.toggle('on',+b.dataset.q==CFG.q));$('sreset').textContent='Restablecer progreso';$('sreset').dataset.s=''}
$('ssens').oninput=e=>{CFG.sens=+e.target.value;save();renderSet()};$('svol').oninput=e=>{CFG.vol=+e.target.value;save();renderSet();snd(500,.05)};
document.querySelectorAll('.qb[data-q]').forEach(b=>b.onclick=()=>{CFG.q=+b.dataset.q;save();applyQuality();renderSet()});
$('sreset').onclick=()=>{if($('sreset').dataset.s!='1'){$('sreset').dataset.s='1';$('sreset').textContent='¿Seguro? Pulsa de nuevo para borrar';return}SAVE.coins=1500;SAVE.xp=0;SAVE.own={};SAVE.eq={};SAVE.pass={};save();applyAllSkins();refreshTop();renderSet();toast('Progreso restablecido')};
$('menu').addEventListener('click',e=>{const b=e.target.closest('[data-go]');if(b){try{navigator.vibrate&&navigator.vibrate(8)}catch(x){}snd(520,.04);paneShow(b.dataset.go)}});
/* ===== Fondo del menú: cámara aérea sobre el mapa ===== */
function menuLoop(t){if(!mloop)return;requestAnimationFrame(menuLoop);if(mfr++%3)return;const a=t/1000*.04,cx=W*S/2,cz=H*S/2;
cam.position.set(cx+Math.cos(a)*48,15+Math.sin(a*1.7)*1.5,cz+Math.sin(a)*30);cam.lookAt(cx+Math.cos(a+1.3)*14,2.2,cz+Math.sin(a+1.3)*9);
sky.position.copy(cam.position);sunAt(cx,0,cz);if(mfr<8)R.shadowMap.needsUpdate=true;dust.position.copy(cam.position);vm.visible=false;fLight.intensity=0;R.render(sc,cam)}
function startMenuBg(){if(!ready)init3d();resize();cam.fov=58;cam.updateProjectionMatrix();if(!mloop){mloop=true;requestAnimationFrame(menuLoop)}}
function stopMenuBg(){mloop=false}
/* ===== Pausa ===== */
$('bM').onclick=()=>{if(!run)return;paused=true;relAll();$('pz').innerHTML='<h1>'+(NET.on?'MENÚ · la partida sigue':'PAUSA')+'</h1><button class="big" id="pc">Continuar</button><button id="px">Salir al menú</button>';$('pz').style.display='flex';
$('pc').onclick=()=>{paused=false;$('pz').style.display='none'};$('px').onclick=()=>{paused=false;run=false;if(NET.on)netLeave();$('pz').style.display='none';closeBuy();show('menu')}};

/* ===== Pantalla completa (botón discreto en el menú y durante la partida) ===== */
const fsOn=()=>!!(document.fullscreenElement||document.webkitFullscreenElement);
function fsMsg(m){if(run)banner(m,2600);else toast(m)}
function toggleFS(){const d=document,e=d.documentElement;try{if(fsOn()){(d.exitFullscreen||d.webkitExitFullscreen).call(d);return}
const rq=e.requestFullscreen||e.webkitRequestFullscreen;if(!rq){fsMsg('Este navegador no permite pantalla completa. En iPhone: Compartir → Añadir a pantalla de inicio');return}
const lock=()=>{try{screen.orientation&&screen.orientation.lock&&screen.orientation.lock('landscape').catch(()=>{})}catch(x){}},pr=rq.call(e);
if(pr&&pr.then)pr.then(lock).catch(()=>fsMsg('No se pudo activar la pantalla completa aquí'));else lock()}catch(x){fsMsg('Pantalla completa no disponible')}}
const fsIcon=()=>document.querySelectorAll('.fs').forEach(b=>b.classList.toggle('in',fsOn()));
['fullscreenchange','webkitfullscreenchange'].forEach(n=>document.addEventListener(n,()=>{fsIcon();setTimeout(()=>{if(run||mloop)resize()},150)}));
$('fsm').onclick=toggleFS;$('fsg').onclick=toggleFS;
/* ===== Cuenta y cajas de nivel ===== */
{const AV=['🎯','💀','🦊','🐺','🦅','🐉','🥷','🤖','👑','🔥'],CL=['#2f6fc4','#c2412d','#2f8f5b','#7c3aed','#b7791f','#334155'];
const lvl=()=>1+Math.floor(Math.sqrt(SAVE.xp/150)),xpAt=l=>150*(l-1)**2,rew=l=>{if(l%5==0)return 1;const h=(l*7919+13)%100;return h<60?0:h<75?2:h<90?3:1},
pend=()=>{const r=[];for(let i=2;i<=lvl();i++)if(!SAVE.pass[i])r.push(i);return r};
const clean=t=>String(t||'').replace(/[<>&"'`]/g,'').trim().slice(0,14);
let av=SAVE.acc?SAVE.acc.av:AV[0],col=SAVE.acc?SAVE.acc.col:CL[0];
let stored=true;try{localStorage.setItem('ob_t','1');localStorage.removeItem('ob_t')}catch(e){stored=false}
const pane=(id,title)=>{const d=document.createElement('div');d.id='p_'+id;d.className='pane col xp';d.innerHTML=`<div class="ph"><button class="back" data-go="home">‹ VOLVER</button><h2>${title}</h2></div><div id="${id}w"></div>`;$('menu').appendChild(d)};
pane('acc','MI CUENTA');pane('pass','CAJAS DE NIVEL');
$('nav').insertAdjacentHTML('beforeend','<div class="duo"><button class="nb" data-go="pass">🎁 CAJAS DE NIVEL</button><button class="nb" data-go="acc">👤 MI CUENTA</button></div>');
$('prof').dataset.go='acc';
function renderAcc(){const a=SAVE.acc,l=lvl();$('accw').innerHTML=`<div class="card"><div class="bigav" style="background:${col}">${av}</div><div><b>${a?a.name:'Sin cuenta'}</b><small>Nivel ${l} · ${SAVE.xp} XP · faltan ${xpAt(l+1)-SAVE.xp} para el ${l+1}</small></div></div>
<input id="aname" maxlength="14" placeholder="Nombre de jugador" value="${a?a.name:''}">
<div class="pick">${AV.map(x=>`<button class="pa${x==av?' on':''}" data-av="${x}">${x}</button>`).join('')}</div>
<div class="pick">${CL.map(x=>`<button class="pk${x==col?' on':''}" data-col="${x}" style="background:${x}" aria-label="Color ${x}"></button>`).join('')}</div>
<button class="big" id="asave">${a?'Guardar perfil':'Crear cuenta'}</button>
<small>${stored?'La cuenta se guarda en este navegador. Para llevarla a otro dispositivo, copia el código y cárgalo allí.':'⚠ Este navegador no deja guardar: copia el código antes de cerrar.'}</small>
<textarea id="acode" rows="2" placeholder="Código de cuenta"></textarea><div class="pick"><button id="aexp">Copiar mi código</button><button id="aimp">Cargar código</button></div>`}
function renderPass(){const q=pend(),n=lvl()+1,i=q.length?q[0]:n,c=CASES[rew(i)];
$('passw').innerHTML=`<div class="tier un" style="--cc:${c.c}"><small>${q.length?'¡Has subido al nivel '+i+'!':'Próxima caja: nivel '+n}</small><i>🎁</i><b>${c.n}</b><small>${q.length?c.d:'Te faltan '+(xpAt(n)-SAVE.xp)+' XP'}</small>${q.length?`<button class="big" data-t="${i}">Abrir caja${q.length>1?' ('+q.length+')':''}</button>`:''}</div><p>Cada nivel te da una caja. Los múltiplos de 5 dan siempre una Caja Élite.</p>`}
const rt=refreshTop;refreshTop=()=>{rt();const a=SAVE.acc;$('prof').querySelector('b').textContent=a?a.name:'CREAR CUENTA';$('av').textContent=a?a.av:'OP';$('av').style.background=a?a.col:'';
const n=pend().length;$('nav').querySelector('[data-go=pass]').textContent='🎁 CAJAS DE NIVEL'+(n?` (${n})`:'')};
const ps=paneShow;paneShow=id=>{ps(id);if(id=='acc')renderAcc();if(id=='pass')renderPass()};
const nm=newMatch;newMatch=(...x)=>{nm(...x);if(SAVE.acc)G.h.name=SAVE.acc.name};
const sh=show;show=id=>{sh(id);if(id=='menu'&&pend().length)paneShow('pass')};
const en=earn;earn=(...x)=>{const l=lvl();en(...x);if(lvl()>l)banner('¡Nivel '+lvl()+'! Tienes una caja nueva',2600)};
$('passw').onclick=e=>{const b=e.target.closest('[data-t]');if(!b||b.disabled||rolling)return;const i=+b.dataset.t;SAVE.pass[i]=1;save();openCase(rew(i),true);renderPass()};
$('accw').onclick=e=>{const b=e.target.closest('button');if(!b)return;const name=$('aname').value;
if(b.dataset.av||b.dataset.col){av=b.dataset.av||av;col=b.dataset.col||col;renderAcc();$('aname').value=name;return}
if(b.id=='asave'){const n=clean(name);if(!n)return toast('Escribe un nombre');SAVE.acc={name:n,av,col};save();refreshTop();renderAcc();toast('Perfil guardado')}
if(b.id=='aexp'){if(!SAVE.acc)return toast('Crea la cuenta primero');const t=$('acode');t.value=btoa(unescape(encodeURIComponent(JSON.stringify(SAVE))));t.select();try{document.execCommand('copy');toast('Código copiado')}catch(x){toast('Copia el texto seleccionado')}}
if(b.id=='aimp'){try{const o=JSON.parse(decodeURIComponent(escape(atob($('acode').value.trim())))),n=clean(o.acc.name);if(!n)throw 0;
av=AV.includes(o.acc.av)?o.acc.av:AV[0];col=CL.includes(o.acc.col)?o.acc.col:CL[0];
Object.assign(SAVE,{acc:{name:n,av,col},xp:Math.max(0,+o.xp||0),coins:Math.max(0,+o.coins||0),own:Object.assign({},o.own),eq:Object.assign({},o.eq),pass:Object.assign({},o.pass),ks:String(o.ks||'tactico'),gs:String(o.gs||'tactico')});
save();applyAllSkins();refreshTop();renderAcc();toast('Cuenta cargada')}catch(x){toast('Ese código no es válido')}}};
refreshTop()}
show(location.hash=='#normas'?'normas':'menu');

/* ===================== MULTIJUGADOR ONLINE (PeerJS) =====================
   El anfitrión ejecuta toda la partida (bots incluidos) y envía el estado ~20 veces/s.
   El invitado mueve y apunta a su personaje en local, envía su posición y sus acciones
   (disparos acertados, compras, granadas) y dibuja el estado que recibe del anfitrión. */
const NP='opbomba-cs1-',NVER=1,nr1=v=>Math.round(v*10)/10,nr2=v=>Math.round(v*100)/100,nwr=d=>((d+Math.PI)%(2*Math.PI)+2*Math.PI)%(2*Math.PI)-Math.PI;
Object.assign(NET,{role:null,conn:null,peer:null,code:'',hostNick:'Anfitrión',guestNick:'Invitado',cfg:{n:5,hs:'CT',dif:2},acc:0});
const mpNick=()=>(SAVE.acc&&SAVE.acc.name)||'Jugador';
function mpSay(t,bad){const e=$('mpstat');if(e){e.textContent=t;e.style.color=bad?'#ff8a7a':''}}
function mpUI(s){$('mpidle').style.display=s=='idle'?'':'none';$('mphost').style.display=s=='host'?'':'none';$('mpleave').style.display=s=='idle'?'none':'';if(s=='idle')$('mpstart').disabled=true}
function mpCleanup(){try{NET.conn&&NET.conn.close()}catch(e){}try{NET.peer&&NET.peer.destroy()}catch(e){}NET.conn=null;NET.peer=null;NET.role=null;NET.on=NET.host=NET.guest=false;NET.code='';NET.ev=[];mpUI('idle')}
function netLeave(){try{NET.send({t:'bye'})}catch(e){}mpCleanup();mpSay('')}
const mpCode=()=>{const a='ABCDEFGHJKLMNPQRSTUVWXYZ23456789';let c='';for(let i=0;i<5;i++)c+=a[Math.random()*a.length|0];return c};
function mpHostLobby(){NET.send({t:'L',v:NVER,map:MAP_ID,n:NET.cfg.n,hs:NET.cfg.hs,dif:NET.cfg.dif,nick:mpNick()})}
function mpCreate(){
 if(typeof Peer==='undefined')return mpSay('No se pudo cargar PeerJS. Comprueba tu conexión a internet y recarga la página.',1);
 mpCleanup();mpSay('Creando sala…');
 const go=tries=>{const code=mpCode();let p;try{p=new Peer(NP+code)}catch(e){return mpSay('Este navegador no soporta conexiones directas (WebRTC).',1)}
  NET.peer=p;
  p.on('open',()=>{NET.code=code;NET.role='host';$('mpbig').textContent=code;mpUI('host');mpSay('Sala creada. Dile el código a tu amigo y espera a que se una…')});
  p.on('connection',c=>{if(NET.conn){c.on('open',()=>{try{c.send({t:'full'})}catch(e){}setTimeout(()=>{try{c.close()}catch(e){}},300)});return}
   NET.conn=c;c.on('open',()=>mpHostLobby());c.on('data',netHostData);c.on('close',netHostLost);c.on('error',netHostLost)});
  p.on('error',e=>{if(e.type=='unavailable-id'&&tries<6){try{p.destroy()}catch(x){}go(tries+1)}else{mpSay('Error de conexión ('+e.type+'). Inténtalo de nuevo.',1);if(!NET.code)mpUI('idle')}})};
 go(0)}
function mpJoin(code){
 code=String(code||'').toUpperCase().replace(/[^A-Z0-9]/g,'');if(code.length<4)return mpSay('Escribe el código de la sala.',1);
 if(typeof Peer==='undefined')return mpSay('No se pudo cargar PeerJS. Comprueba tu conexión a internet y recarga la página.',1);
 mpCleanup();mpSay('Conectando con la sala '+code+'…');NET.code=code;
 let p;try{p=new Peer()}catch(e){return mpSay('Este navegador no soporta conexiones directas (WebRTC).',1)}
 NET.peer=p;
 p.on('open',()=>{const c=p.connect(NP+code,{reliable:true});NET.conn=c;
  const to=setTimeout(()=>{mpSay('No se pudo conectar con la sala '+code+'. Puede que tu red bloquee las conexiones directas.',1);mpCleanup()},15000);
  c.on('open',()=>{clearTimeout(to);NET.role='guest';mpUI('join');mpSay('Conectado a la sala '+code+'…');c.send({t:'hello',v:NVER,nick:mpNick()})});
  c.on('data',netGuestData);c.on('close',netGuestLost);c.on('error',()=>{})});
 p.on('error',e=>{mpSay(e.type=='peer-unavailable'?'No existe ninguna sala con ese código.':'Error de conexión ('+e.type+').',1);mpCleanup()})}
function mpStart(){
 if(NET.role!='host'||!NET.conn||!NET.conn.open)return;
 const c=NET.cfg;NET.n=c.n;NET.hostSide=c.hs;side=c.hs;dif=c.dif;NET.hostNick=mpNick();
 NET.send({t:'go',n:NET.n,hs:c.hs,dif:c.dif,hn:NET.hostNick,gn:NET.guestNick});
 NET.on=true;NET.host=true;NET.guest=false;NET.acc=0;startGame(side)}
function netRematch(){if(!NET.conn||!NET.conn.open)return;NET.send({t:'go',n:NET.n,hs:NET.hostSide,dif,hn:NET.hostNick,gn:NET.guestNick});side=NET.hostSide;NET.on=true;NET.host=true;NET.acc=0;startGame(side)}
function netEndUI(){
 if(NET.guest){const b=$('rv');b.textContent='Esperando al anfitrión…';b.disabled=true}else $('rv').onclick=netRematch;
 $('mn').onclick=()=>{$('end').style.display='none';netLeave();show('menu')}}
/* ---------- anfitrión ---------- */
function netHostData(m){
 if(!m||!m.t)return;
 if(m.t=='hello'){if(m.v!==NVER){NET.send({t:'bye',why:'ver'});return mpSay('Un jugador con otra versión del juego intentó entrar.',1)}
  let nk=String(m.nick||'Invitado').slice(0,14);if(nk==mpNick())nk+='·2';NET.guestNick=nk;$('mpstart').disabled=false;mpHostLobby();mpSay(nk+' se ha unido. Pulsa COMENZAR PARTIDA.');return}
 if(m.t=='bye')return netHostLost();
 if(!NET.on||!G)return;
 const u=G.us[NET.n];if(!u||!u.remote)return;
 switch(m.t){
  case 'in':if(m.sv===u.sv&&m.ep===u.ep&&u.alive&&WP[m.g]){const f=m.f|0;u.rin={x:m.x,y:m.y,a:m.a,p:m.p,z:m.z,j:m.j,f,g:m.g};if(u.tx==null){u.x=m.x;u.y=m.y;u.a=m.a}u.tx=m.x;u.ty=m.y;u.ta=m.a}break;
  case 'buy':{if(!u.alive||G.phase!='freeze')break;const k=m.k;let ok=false;
   if(GP[k])ok=u.money>=GP[k][0]&&!u.g[k];else if(k=='ar')ok=u.money>=650&&u.ar<100;else if(k=='kit')ok=u.team=='CT'&&u.money>=400&&!u.kit;
   else if(WP[k]&&k!='pistola'&&!WP[k].melee)ok=u.money>=WP[k].p&&u.pri!=k;
   if(ok){buyI(u,k);u.sv++}break}
  case 'gr':throwG(u,m.k);break;
  case 'hit':{const e=G.us[m.e];if(!e||!u.alive||!e.alive||e.team==u.team||G.phase!='live')break;dmg(e,u,Math.max(0,Math.min(250,+m.d||0)),!!m.hs);break}
  case 'sh':applyShot(NET.n,m.a);break;
  case 'ml':u.fl=.2;u.swd=-(u.swd||1);sfx('swing',u,600);break}}
function netHostLost(){
 NET.conn=null;
 if(NET.on&&G&&run){const u=G.us[NET.n];if(u){u.remote=false;u.rin=null}NET.on=NET.host=false;NET.ev=[];banner('Tu rival se ha desconectado: ahora lo controla un bot',3500)}
 else if(NET.role=='host'){mpSay('El jugador se ha desconectado. Esperando a otro…');$('mpstart').disabled=true}}
function updRemote(u,dt){
 u.hf-=dt;u.fl-=dt;u.bl=Math.max(0,u.bl-dt);u.hmk=(u.hmk||0)-dt;u.burst=Math.max(0,(u.burst||0)-dt*5);
 if(!u.alive)return;const r=u.rin;if(!r)return;
 const k=Math.min(1,dt*16);u.x+=(r.x-u.x)*k;u.y+=(r.y-u.y)*k;u.a+=nwr(r.a-u.a)*k;
 u.pitch=r.p;u.gz=u.fz=r.z;u.jz=r.j;u.cr=!!(r.f&1);u.ads=!!(r.f&2);u.planting=!!(r.f&4);u.defusing=!!(r.f&8);u.gun=r.g}
function netSnap(){
 const g=G,me=g.us[NET.n];
 return{t:'S',ph:g.phase,tt:nr1(g.t),rn:g.rn,sc:[g.sc.CT,g.sc.T],pp:nr2(g.pp),df:nr2(g.df),nd:g.need,cr:g.carrier?g.carrier.idx:-1,
  b:g.bomb?[nr1(g.bomb.x),nr1(g.bomb.y),nr1(g.bomb.t)]:0,d:g.drop?[nr1(g.drop.x),nr1(g.drop.y)]:0,
  ma:me?me.am:null,
  u:g.us.map(u=>[nr1(u.x),nr1(u.y),nr2(u.a),nr2(u.pitch||0),nr1(u.gz||0),nr1(u.jz||0),Math.round(u.hp),Math.round(u.ar||0),u.alive?1:0,u.gun,
   (u.cr?1:0)|(u.ads?2:0)|(u.planting?4:0)|(u.defusing?8:0)|(u.kit?16:0),u.money,u.k,u.d,u.as,Math.round(u.dm),u.hsk,nr2(u.bl||0),nr2(Math.max(0,u.hf||0)),u.sv,u.ep,u.pri||'',u.team=='T'?1:0,''+u.g.he+u.g.fl+u.g.sm]),
  gn:g.gn.map(o=>[o.id,nr1(o.x),nr1(o.y),o.k,o.own?o.own.idx:-1]),sm:g.sm.map(o=>[o.id,nr1(o.x),nr1(o.y),nr1(o.t),nr2(o.age)]),
  ev:NET.ev.splice(0)}}
function netHostSend(){if(NET.conn&&NET.conn.open&&G)NET.send(netSnap())}
/* ---------- invitado ---------- */
function netGuestData(m){
 if(!m||!m.t)return;
 switch(m.t){
  case 'L':if(m.v!==NVER){mpSay('El anfitrión usa otra versión del juego.',1);mpCleanup();return}
   if(m.map!==MAP_ID){try{sessionStorage.setItem('ob_net_join',NET.code)}catch(e){}window.name='ob_map:'+m.map;try{localStorage.setItem('ob_map',m.map);localStorage.setItem('ob_reopen','mp')}catch(e){}mpSay('Cargando el mapa '+MAPS[m.map].n+'…');location.reload();return}
   NET.hostNick=m.nick;mpSay(`Sala ${NET.code} · ${MAPS[m.map].n} · ${m.n==1?'1v1':'5v5 con 4 bots por equipo'} · juegas de ${m.hs=='CT'?'terrorista':'antiterrorista'} · esperando al anfitrión…`);break;
  case 'full':mpSay('La sala ya está llena.',1);mpCleanup();break;
  case 'bye':mpSay(m.why=='ver'?'Versión distinta del juego.':'El anfitrión ha cerrado la sala.',1);netGuestLost();break;
  case 'go':NET.n=m.n;NET.hostSide=m.hs;NET.hostNick=m.hn;NET.guestNick=m.gn;side=m.hs=='CT'?'T':'CT';dif=m.dif;NET.on=true;NET.guest=true;NET.host=false;NET.acc=0;startGame(side);break;
  case 'S':if(NET.guest&&G&&run)netApply(m);break}}
function netGuestLost(){
 const was=NET.on&&run;run=false;closeBuy();if(document.pointerLockElement)document.exitPointerLock();
 $('pz').style.display='none';$('end').style.display='none';mpCleanup();
 if(was){show('menu');paneShow('mp');mpSay('Se ha perdido la conexión con el anfitrión.',1);toast('Se ha perdido la conexión')}else mpSay('Desconectado de la sala.',1)}
function netSendIn(){const h=G.h;if(!h.alive||h.svSeen==null)return;
 NET.send({t:'in',sv:h.svSeen,ep:h.epSeen,x:nr1(h.x),y:nr1(h.y),a:nr2(h.a),p:nr2(h.pitch||0),z:nr1(h.gz||0),j:nr1(h.jz||0),f:(h.cr?1:0)|(h.ads?2:0)|(h.planting?4:0)|(h.defusing?8:0),g:h.gun})}
function netTick(dt){if(!NET.on||!G)return;NET.acc+=dt;if(NET.host){if(NET.acc>=.05){NET.acc=0;netHostSend()}}else if(NET.guest&&NET.acc>=.033){NET.acc=0;netSendIn()}}
function netGuestUpdate(dt){
 G.clock+=dt;
 G.feed.forEach(f=>f.t-=dt);G.feed=G.feed.filter(f=>f.t>0);
 G.tr.forEach(t=>t.t-=dt);G.tr=G.tr.filter(t=>{if(t.t>0)return true;if(t.m){sc.remove(t.m);t.m.geometry.dispose()}return false});
 G.fx.forEach(f=>f.t+=dt);G.fx=G.fx.filter(f=>{if(f.t<.7)return true;if(f.m){sc.remove(f.m);f.m.geometry.dispose();f.m.material.dispose()}return false});
 G.sm.forEach(o=>o.age+=dt);G.t-=dt;if(G.bomb)G.bomb.t-=dt;
 const k=Math.min(1,dt*14);
 G.gn.forEach(o=>{o.x+=(o.tx-o.x)*k;o.y+=(o.ty-o.y)*k});
 G.us.forEach(u=>{if(u!==G.h){if(u.tx!=null){u.x+=(u.tx-u.x)*k;u.y+=(u.ty-u.y)*k;u.a+=nwr(u.ta-u.a)*k}u.fl-=dt;u.hf-=dt;u.bl=Math.max(0,(u.bl||0)-dt);u.burst=Math.max(0,(u.burst||0)-dt*5)}if(!u.alive)vert(u,dt)});
 if(G.phase!='end')upd(G.h,dt);
 sndTick(dt)}
function netApply(s){
 const h=G.h;let flipped=false;
 s.u.forEach((a,i)=>{const u=G.us[i];if(!u)return;const tm=a[22]?'T':'CT';if(u.team!=tm){u.team=tm;sc.remove(u.mesh);mkUnit(u);if(u===h){side=tm;flipped=true}}});
 const newRound=s.rn!==G.rn;if(newRound){G.rn=s.rn;clr()}
 const oph=G.phase,hadBomb=!!G.bomb,mon=h.money;
 G.phase=s.ph;G.t=s.tt;G.sc.CT=s.sc[0];G.sc.T=s.sc[1];G.pp=s.pp;G.df=s.df;G.need=s.nd;
 G.carrier=s.cr>=0?G.us[s.cr]:null;G.bomb=s.b?{x:s.b[0],y:s.b[1],t:s.b[2]}:null;G.drop=s.d?{x:s.d[0],y:s.d[1]}:null;
 s.u.forEach((a,i)=>{const u=G.us[i];if(!u)return;
  u.hp=a[6];u.ar=a[7];u.alive=!!a[8];u.money=a[11];u.k=a[12];u.d=a[13];u.as=a[14];u.dm=a[15];u.hsk=a[16];u.kit=!!(a[10]&16);u.g={he:+a[23][0],fl:+a[23][1],sm:+a[23][2]};
  u.bl=Math.max(u===h?(u.bl||0):0,a[17]);u.hf=Math.max(u===h?(u.hf||0):0,a[18]);
  if(u===h){
   if(u.epSeen!==a[20]){u.epSeen=a[20];u.svSeen=a[19];u.x=a[0];u.y=a[1];u.a=a[2];u.pitch=0;u.gz=u.gzs=u.gzg=u.fz=a[4];u.vz=0;u.jz=0;u.cl=null;u.cr=false;u.ads=false;u.rl=0;u.cd=0;u.hb={};u.planting=u.defusing=false;u.px=u.py=null;u.gun=a[9];u.pri=a[21]||null;u.am=s.ma}
   else if(u.svSeen!==a[19]){u.svSeen=a[19];u.gun=a[9];u.pri=a[21]||null;u.am=s.ma;u.rl=0;u.ads=false}
  }else{
   u.pri=a[21]||null;u.gun=a[9];u.pitch=a[3];u.gz=u.fz=a[4];u.jz=a[5];u.cr=!!(a[10]&1);u.ads=!!(a[10]&2);u.planting=!!(a[10]&4);u.defusing=!!(a[10]&8);
   u.tx=a[0];u.ty=a[1];u.ta=a[2];if(u.epSeen!==a[20]){u.epSeen=a[20];u.x=a[0];u.y=a[1];u.a=a[2]}}});
 /* granadas y humo: se conservan las mallas por id */
 {const old=new Map(G.gn.map(o=>[o.id,o]));G.gn=s.gn.map(a=>{let o=old.get(a[0]);if(o){old.delete(a[0]);o.tx=a[1];o.ty=a[2]}else{o={id:a[0],x:a[1],y:a[2],tx:a[1],ty:a[2],k:a[3]};if(G.us[a[4]])sfx('throw',G.us[a[4]],700)}return o});old.forEach(o=>o.m&&sc.remove(o.m))}
 {const old=new Map(G.sm.map(o=>[o.id,o]));G.sm=s.sm.map(a=>{let o=old.get(a[0]);if(o){old.delete(a[0]);o.t=a[3];o.age=a[4]}else{o={id:a[0],x:a[1],y:a[2],t:a[3],age:a[4]};sfx('smoke',o,1300)}return o});
  old.forEach(o=>{if(o.m){sc.remove(o.m);o.m.children.forEach(q=>{q.geometry.dispose();q.material.dispose()})}})}
 /* cambios de fase */
 if(newRound){banner(`Ronda ${G.rn} · ${G.carrier===G.h?'¡Llevas la bomba!':'Fase de compra'}`);if(flipped)setTimeout(()=>banner('Cambio de bando',3000),60);openBuy()}
 else if(oph=='freeze'&&s.ph=='live'){closeBuy();banner('¡A por ellos!',1200)}
 else if($('buy').style.display=='flex'&&h.money!==mon)openBuy();
 if(!hadBomb&&G.bomb&&!newRound){banner('¡Bomba plantada!',2500);sfx('planted')}
 s.ev.forEach(netEv)}
function applyShot(idx,a){const u=G.us[idx];if(!u)return;u.fl=.06;u.burst=Math.min(8,(u.burst||0)+1);
 a.forEach(e=>{G.tr.push({x1:e[0],y1:e[1],x2:e[2],y2:e[3],z1:e[4],z2:e[5],t:.08});if(e.length>6&&Math.hypot(e[6]-G.h.x,e[7]-G.h.y)<500)G.imp.push({x:e[6],y:e[7],z:e[8],k:['body','wall','floor'][e[9]],a:e[10]})});shotSnd(u)}
function netShot(u,NEV){
 const a=NEV.map(([t,i])=>[nr1(t.x1),nr1(t.y1),nr1(t.x2),nr1(t.y2),nr1(t.z1),nr1(t.z2)].concat(i?[nr1(i.x),nr1(i.y),nr1(i.z),i.k=='body'?0:i.k=='wall'?1:2,nr2(i.a)]:[]));
 if(NET.host)NET.q({t:'sh',i:u.idx,a});else if(NET.guest&&u===G.h)NET.send({t:'sh',a})}
function netMelee(u){if(NET.host)NET.q({t:'ml',i:u.idx});else if(NET.guest&&u===G.h)NET.send({t:'ml'})}
function netEv(e){
 switch(e.t){
  case 'sh':if(G.us[e.i]!==G.h)applyShot(e.i,e.a);break;
  case 'ml':{const u=G.us[e.i];if(u&&u!==G.h){u.fl=.2;u.swd=-(u.swd||1);sfx('swing',u,600)}break}
  case 'bl':{(G.bq=G.bq||[]).push({x:e.x,y:e.y,z:e.z,a:e.a,d:e.d});const v=G.us[e.e];if(v===G.h){screenBlood(e.d);sfx('hurt',null,0,.08)}if(v)v.hf=Math.max(v.hf||0,.15);break}
  case 'fd':G.feed.unshift({t:5,s:e.s,c:e.c});G.feed.length=Math.min(G.feed.length,4);break;
  case 'earn':earn(e.a,e.l);break;
  case 'bm':{const p={x:e.x,y:e.y};if(e.k=='fl'){G.fx.push({x:e.x,y:e.y,t:.4,c:0xffffff});sfx('flash',p,1600)}else if(e.k=='he'){G.fx.push({x:e.x,y:e.y,t:0});sfx('boom',p,2200)}else{G.fx.push({x:e.x,y:e.y,t:0});sfx('c4',null)}break}
  case 'win':{const w=e.team==side;G.hist.push(w);setTimeout(()=>sfx(w?'win':'lose'),e.why=='La bomba ha explotado'?1400:250);if(w)earn(20,'Ronda ganada');banner(`${w?'¡Ronda ganada!':'Ronda perdida'} · ${e.why}`,4000);break}
  case 'end':endMatch();break}}
/* ---------- interfaz del menú ---------- */
{const bind=(id,attr,fn)=>$(id).addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;[...$(id).children].forEach(x=>x.classList.toggle('sel',x===b));fn(b.dataset[attr])}),
 push=()=>{if(NET.role=='host'&&NET.conn&&NET.conn.open)mpHostLobby()};
 bind('mpmode','n',v=>{NET.cfg.n=+v;$('mpdifw').style.display=v==1?'none':'';push()});
 bind('mpside','s',v=>{NET.cfg.hs=v;push()});
 bind('mpdif','md',v=>{NET.cfg.dif=+v;push()});
 const bx=$('mpmaps');MAPS.forEach((m,i)=>{const b=document.createElement('button');b.className='df'+(i==MAP_ID?' sel':'');b.style.cssText='flex:1 1 30%;font-size:13px;padding:7px 4px';b.textContent=m.e+' '+m.n;
  b.onclick=()=>{if(i==MAP_ID)return;window.name='ob_map:'+i;try{localStorage.setItem('ob_map',i);localStorage.setItem('ob_reopen','mp')}catch(e){}location.reload()};bx.appendChild(b)});
 $('mpcreate').onclick=mpCreate;$('mpjoin').onclick=()=>mpJoin($('mpcode').value);$('mpstart').onclick=mpStart;$('mpleave').onclick=()=>{netLeave();mpSay('Has salido de la sala.')};
 $('mpcode').oninput=e=>e.target.value=e.target.value.toUpperCase().replace(/[^A-Z0-9]/g,'');
 const ps=paneShow;paneShow=id=>{ps(id);if(id=='mp')$('mpnick').textContent=mpNick()};
 try{const j=sessionStorage.getItem('ob_net_join');if(j){sessionStorage.removeItem('ob_net_join');paneShow('mp');setTimeout(()=>mpJoin(j),300)}}catch(e){}}

/* ===================== GUARDADO PERMANENTE =====================
   Todo se guarda solo: localStorage + copia en IndexedDB (si borran uno se recupera del otro),
   almacenamiento persistente pedido al navegador y copia de seguridad en archivo. */
function idbOpen(){return new Promise((ok,ko)=>{try{const r=indexedDB.open('cs_save',1);r.onupgradeneeded=()=>r.result.createObjectStore('kv');r.onsuccess=()=>ok(r.result);r.onerror=()=>ko(r.error)}catch(e){ko(e)}})}
function idbPut(s){idbOpen().then(d=>{const t=d.transaction('kv','readwrite');t.objectStore('kv').put(s,'save');t.oncomplete=()=>d.close()}).catch(()=>{})}
function idbGet(){return idbOpen().then(d=>new Promise(ok=>{const q=d.transaction('kv').objectStore('kv').get('save');q.onsuccess=()=>{d.close();ok(q.result||null)};q.onerror=()=>{d.close();ok(null)}})).catch(()=>null)}
function applyBackup(o){window.__noSave=true;const s=JSON.stringify(o);try{localStorage.setItem(SKEY,s);if(o.pref&&o.pref.map!=null)localStorage.setItem('ob_map',o.pref.map)}catch(e){}idbPut(s)}
function svInfo(){const t=SAVE.st||{},kd=(t.d?(t.k/t.d).toFixed(2):(t.k||0));$('svinfo').innerHTML='<span>'+(typeof cs!='undefined'&&cs?'Tu progreso se guarda solo en tu cuenta (☁).':'Tu progreso se guarda solo en este navegador. Entra en Mi cuenta para guardarlo en la nube.')+'</span><small>Partidas: '+(t.played||0)+' · Victorias: '+(t.won||0)+' · Bajas: '+(t.k||0)+' · Muertes: '+(t.d||0)+' · K/D: '+kd+'</small>'}
{
 /* ajustes que antes no se recordaban: bando y opciones del multijugador */
 const P=SAVE.pref=SAVE.pref||{};SAVE.st=SAVE.st||{};
 document.querySelectorAll('.sd').forEach(b=>b.addEventListener('click',()=>{P.side=b.dataset.s;save()}));
 if(P.side){const b=document.querySelector('.sd[data-s="'+P.side+'"]');b&&b.click()}
 const pick=(id,attr,v)=>{const b=[...$(id).children].find(x=>x.dataset[attr]==String(v));b&&b.click()};
 if(P.mp){pick('mpmode','n',P.mp.n);pick('mpside','s',P.mp.hs);pick('mpdif','md',P.mp.dif)}
 ['mpmode','mpside','mpdif'].forEach(id=>$(id).addEventListener('click',()=>{P.mp={n:NET.cfg.n,hs:NET.cfg.hs,dif:NET.cfg.dif};save()}));
 /* guardar al salir y cada 30 s */
 addEventListener('pagehide',()=>save());document.addEventListener('visibilitychange',()=>{if(document.hidden)save()});setInterval(save,30000);
 /* almacenamiento persistente + recuperar si el navegador borró localStorage */
 (async()=>{try{if(navigator.storage&&navigator.storage.persist)await navigator.storage.persist()}catch(e){}
  const cur=localStorage.getItem(SKEY),m=await idbGet();
  let tc=0,tm=0;try{tc=cur?JSON.parse(cur).t||0:0}catch(e){}try{tm=m?JSON.parse(m).t||0:0}catch(e){}
  if(m&&!cur&&!sessionStorage.getItem('ob_restored')){try{sessionStorage.setItem('ob_restored','1')}catch(e){}applyBackup(JSON.parse(m));location.reload();return}
  save();if(typeof cOn=='function'&&cOn()&&cs)cSync(false).catch(()=>cStatus('err'))})()}


/* ===== avance rápido: si no queda ningún jugador real vivo, los bots juegan a ×4 ===== */
let FFon=true,FF=false;
function ffK(dt){const live=G.phase=='live'&&!G.us.some(u=>(u.human||u.remote)&&u.alive);
 if(live)G.dT=(G.dT||0)+dt;else G.dT=0;
 const f=FFon&&live&&G.dT>1.5;FF=f;const p=$('ffp');p.style.display=live&&G.dT>1.5?'block':'none';p.textContent=FFon?'⏩ Avance rápido ×4 · toca para velocidad normal':'▶ Velocidad normal · toca para avance rápido';return f?4:1}
{const p=document.createElement('div');p.id='ffp';p.className='hud';p.style.cssText='display:none;top:62px;left:50%;transform:translateX(-50%);z-index:5;pointer-events:auto;cursor:pointer;background:#0b1018cc;color:#fff;border:1px solid #ffffff44;border-radius:20px;padding:6px 14px;font:700 14px system-ui,sans-serif;white-space:nowrap';
 p.onclick=()=>{FFon=!FFon};$('game').appendChild(p)}
/* ===================== CUENTA EN LA NUBE (Supabase) =====================
   Con tu correo y contraseña, todo el progreso (nivel, monedas, skins, mira, ajustes, estadísticas…)
   se guarda solo en tu cuenta y se carga en cualquier dispositivo donde entres.
   Para activarlo hay que rellenar estas dos líneas (ver README.md): */
const CLOUD={url:'',key:''};
/* ================================================================ */
const cOn=()=>!!(CLOUD.url&&CLOUD.key);
let cs=null,cReady=false,cTimer=null,cLast=0,cState='idle';
try{cs=JSON.parse(localStorage.getItem('cs_sess')||'null')}catch(e){}
const cH=t=>({apikey:CLOUD.key,'Content-Type':'application/json',Authorization:'Bearer '+(t||CLOUD.key)});
function cErr(j,st){const m=String(j&&(j.msg||j.error_description||j.message||j.error)||'').toLowerCase();
 if(m.includes('invalid login'))return 'Correo o contraseña incorrectos';
 if(m.includes('already registered')||m.includes('already been'))return 'Ese correo ya tiene cuenta: pulsa Entrar';
 if(m.includes('password')&&(m.includes('6')||m.includes('short')||m.includes('least')))return 'La contraseña debe tener al menos 6 caracteres';
 if(m.includes('email')&&(m.includes('invalid')||m.includes('valid')))return 'Ese correo no es válido';
 if(m.includes('rate')||st==429)return 'Demasiados intentos: espera un poco';
 if(m.includes('confirm'))return 'Confirma tu correo antes de entrar';
 return (j&&(j.msg||j.error_description||j.message))||'No se pudo completar la operación'}
async function cAuth(path,body){let r;try{r=await fetch(CLOUD.url+'/auth/v1/'+path,{method:'POST',headers:cH(),body:JSON.stringify(body)})}catch(e){throw Object.assign(new Error('Sin conexión con el servidor'),{net:true})}
 const j=await r.json().catch(()=>({}));if(!r.ok)throw Object.assign(new Error(cErr(j,r.status)),{status:r.status});return j}
function cSetSess(j){cs={access:j.access_token,refresh:j.refresh_token,exp:j.expires_at||Math.floor(Date.now()/1000)+(j.expires_in||3600),id:j.user.id,email:j.user.email};try{localStorage.setItem('cs_sess',JSON.stringify(cs))}catch(e){}}
async function cTok(){if(!cs)return null;
 if(cs.exp-60<Date.now()/1000){try{cSetSess(await cAuth('token?grant_type=refresh_token',{refresh_token:cs.refresh}))}catch(e){if(e.status>=400&&e.status<500){cs=null;cReady=false;try{localStorage.removeItem('cs_sess')}catch(x){}cStatus('out')}return null}}
 return cs&&cs.access}
async function cPull(){const t=await cTok();if(!t)throw new Error('sin sesión');const r=await fetch(CLOUD.url+'/rest/v1/saves?select=data,updated_at&user_id=eq.'+cs.id,{headers:cH(t)});if(!r.ok)throw new Error('pull '+r.status);const a=await r.json();return a[0]||null}
async function cPush(keep){const t=await cTok();if(!t||!cReady)return;SAVE.uid=cs.id;const body=JSON.stringify({user_id:cs.id,data:SAVE,updated_at:new Date().toISOString()});
 const r=await fetch(CLOUD.url+'/rest/v1/saves?on_conflict=user_id',{method:'POST',headers:Object.assign(cH(t),{Prefer:'resolution=merge-duplicates,return=minimal'}),body,keepalive:!!keep&&body.length<60000});if(!r.ok)throw new Error('push '+r.status);cLast=Date.now()}
function cStatus(s){cState=s;const e=$('cstat');if(e)e.textContent=cStatTxt()}
const cStatTxt=()=>!cs?'':cState=='syncing'?'Sincronizando…':cState=='err'?'⚠ Sin conexión: se guardará en cuanto vuelva':cState=='ok'?'☁ Guardado automático ✓'+(cLast?' · '+new Date(cLast).toLocaleTimeString('es-ES',{hour:'2-digit',minute:'2-digit'}):''):'';
let cDirty=false;
function cQueue(){if(!cOn()||!cs)return;if(!cReady){cDirty=true;return}clearTimeout(cTimer);cTimer=setTimeout(cFlush,2500)}
async function cFlush(){if(!cs||!cReady)return;cStatus('syncing');try{await cPush();cStatus('ok')}catch(e){cStatus('err');clearTimeout(cTimer);cTimer=setTimeout(cFlush,15000)}}
const hasProg=()=>SAVE.xp>0||Object.keys(SAVE.own||{}).length>0||SAVE.coins!=1500;
/* sincronización: la nube manda salvo que este navegador tenga datos más nuevos de esta misma cuenta */
async function cSync(explicit){
 cStatus('syncing');const row=await cPull();
 if(!row){SAVE.uid=cs.id;cReady=true;cDirty=false;await cPush();cStatus('ok');return 'up'}
 const cd=row.data||{},ct=cd.t||0,mine=SAVE.uid===cs.id,lt=explicit?(SAVE.t||0):(window.__bt||0);
 if(!mine||ct>lt+1000){
  if(explicit&&!mine&&hasProg()&&!confirm('Esta cuenta ya tiene progreso guardado.\n\nSi continúas, se cargará ese progreso y se reemplazará el de este navegador.'))return 'cancel';
  cReady=false;applyBackup(Object.assign({},cd,{uid:cs.id}));try{localStorage.setItem('cs_sess',JSON.stringify(cs))}catch(e){}location.reload();return 'down'}
 cReady=true;if(lt>ct+1000||cDirty){cDirty=false;await cPush()}cStatus('ok');return 'same'}
async function cLogin(mail,pass,reg){
 mail=String(mail||'').trim().toLowerCase();if(!mail||!pass)throw new Error('Escribe tu correo y tu contraseña');
 const j=await cAuth(reg?'signup':'token?grant_type=password',{email:mail,password:pass});
 if(!j.access_token){throw new Error('Te hemos enviado un correo: confírmalo y luego pulsa Entrar')}
 cSetSess(j);const r=await cSync(true);if(r=='cancel'){cLogoutLocal();throw new Error('Inicio de sesión cancelado')}return r}
function cLogoutLocal(){cs=null;cReady=false;clearTimeout(cTimer);try{localStorage.removeItem('cs_sess')}catch(e){}}
function cloudUI(){
 const w=$('accw');if(!w||$('cloudbox'))return;
 const ac=$('acode');if(ac){const sm=ac.previousElementSibling,pk=ac.nextElementSibling;if(cOn()){ac.remove();pk&&pk.remove();if(sm)sm.textContent=cs?'Tu progreso se guarda solo en tu cuenta.':'Inicia sesión aquí abajo para guardar tu progreso en tu cuenta.'}}
 const d=document.createElement('div');d.id='cloudbox';d.style.cssText='display:flex;flex-direction:column;gap:8px;margin-top:6px;border-top:1px solid #ffffff22;padding-top:10px';
 if(!cOn())d.innerHTML='<small>☁ La cuenta en la nube todavía no está activada en esta copia del juego (mira el README para activarla). Mientras tanto, el progreso se guarda en este navegador.</small>';
 else if(cs)d.innerHTML=`<div class="card"><div style="font-size:28px">☁</div><div><b>${cs.email.replace(/</g,'')}</b><small id="cstat">${cStatTxt()}</small></div></div><button id="clogout">Cerrar sesión</button>`;
 else d.innerHTML='<small>Entra o crea una cuenta para que todo tu progreso se guarde solo y lo tengas en cualquier dispositivo.</small><input id="cmail" type="email" placeholder="Correo" autocomplete="email" autocapitalize="off"><input id="cpass" type="password" placeholder="Contraseña (mínimo 6)" autocomplete="current-password"><div class="pick"><button class="big" id="clogin">Entrar</button><button id="creg">Crear cuenta nueva</button></div><small id="cmsg" style="min-height:1.3em"></small>';
 w.appendChild(d)}
{
 const css=document.createElement('style');css.textContent='#cmail,#cpass{font:inherit;color:#fff;background:#0b1018;border:1px solid #ffffff33;border-radius:10px;padding:10px;user-select:text;-webkit-user-select:text}#cmodal{position:absolute;inset:0;z-index:30;background:#000c;display:none;align-items:center;justify-content:center;padding:16px}#cmodal>div{max-width:380px;width:100%;background:#121a26;border:1px solid #ffffff33;border-radius:16px;padding:18px;display:flex;flex-direction:column;gap:10px;text-align:center}';document.head.appendChild(css);
 const act=async(reg)=>{const m=$('cmsg'),b=[$('clogin'),$('creg')];b.forEach(x=>x&&(x.disabled=true));m.style.color='';m.textContent=reg?'Creando cuenta…':'Entrando…';
  try{await cLogin($('cmail').value,$('cpass').value,reg);m.textContent='';const w=$('cloudbox');if(w)w.remove();cloudUI();refreshTop();toast('Sesión iniciada: tu progreso se guarda solo')}
  catch(e){m.style.color='#ff8a7a';m.textContent=e.message}finally{b.forEach(x=>x&&(x.disabled=false))}};
 $('accw').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;
  if(b.id=='clogin')act(false);else if(b.id=='creg')act(true);
  else if(b.id=='clogout'){if(!confirm('¿Cerrar sesión en este dispositivo? Tu progreso queda guardado en tu cuenta.'))return;cLogoutLocal();$('cloudbox').remove();cloudUI();refreshTop();toast('Sesión cerrada')}});
 $('accw').addEventListener('keydown',e=>{if(e.key=='Enter'&&(e.target.id=='cmail'||e.target.id=='cpass'))act(false)});
 new MutationObserver(()=>{if(!$('cloudbox'))cloudUI()}).observe($('accw'),{childList:true});
 const ps=paneShow;paneShow=id=>{ps(id);if(id=='acc')cloudUI();if(id=='set')svInfo()};
 const rt=refreshTop;refreshTop=()=>{rt();if(cOn()&&cs)$('plvl').textContent+=' · ☁'};
 /* aviso al entrar si aún no hay sesión */
 if(cOn()&&!cs){let skip=false;try{skip=sessionStorage.getItem('cs_skip')}catch(e){}
  if(!skip){const m=document.createElement('div');m.id='cmodal';m.innerHTML='<div><b style="font-size:20px">Guarda tu progreso en tu cuenta</b><small>Entra o crea una cuenta gratis y tu nivel, skins y ajustes se guardarán solos, en cualquier dispositivo.</small><button class="big" id="cm_go">Entrar o crear cuenta</button><button id="cm_no">Ahora no</button></div>';
   $('menu').appendChild(m);m.style.display='flex';$('cm_go').onclick=()=>{m.remove();paneShow('acc')};$('cm_no').onclick=()=>{m.remove();try{sessionStorage.setItem('cs_skip','1')}catch(e){}}}}
 addEventListener('pagehide',()=>{if(cs&&cReady&&cTimer){clearTimeout(cTimer);cPush(true).catch(()=>{})}});
 window.__cq=cQueue;
 if(cs&&cOn()){cStatus('syncing')}
 refreshTop()}

</script></body></html>
