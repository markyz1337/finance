<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<script>
document.addEventListener('touchmove',e=>{if(e.touches.length>1)e.preventDefault()},{passive:false});
document.addEventListener('gesturestart',e=>e.preventDefault(),{passive:false});
</script>
<title>Finanțe 🇷🇴</title>
<link rel="apple-touch-icon" href="https://github.com/markyz1337/finance/raw/refs/heads/main/icon.png">
<link rel="icon" type="image/png" href="https://github.com/markyz1337/finance/raw/refs/heads/main/icon.png">
<meta name="apple-mobile-web-app-title" content="Finanțe 🇷🇴">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Outfit:wght@400;500;600;700&family=Syne:wght@400;500;600;700;800&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--gold:#c9a84c;--gold-l:#e8c97a;--gold-pale:#f5e4a8;--gold-dim:rgba(201,168,76,.12);--gold-border:rgba(201,168,76,.24);--bg:#06080e;--card:rgba(255,255,255,.036);--gborder:rgba(255,255,255,.085);--text:#ece8de;--dim:rgba(236,232,222,.48);--muted:rgba(236,232,222,.24);--green:#4ecda4;--green-dim:rgba(78,205,164,.10);--green-border:rgba(78,205,164,.22);--red:#e07070;--red-dim:rgba(224,112,112,.10);--red-border:rgba(224,112,112,.24);--blue:#7eb8f7;--blue-dim:rgba(126,184,247,.10);--blue-border:rgba(126,184,247,.22);--r:22px;--rsm:14px;--blur:blur(28px);--shadow:0 12px 48px rgba(0,0,0,.55)}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden}
body{font-family:'Outfit',sans-serif;background:var(--bg);color:var(--text);overscroll-behavior:none}
button,input,select{font-family:inherit}
body::before{content:'';position:fixed;inset:0;z-index:0;pointer-events:none;background:radial-gradient(ellipse 90% 60% at 5% -5%,rgba(201,168,76,.07),transparent 60%),radial-gradient(ellipse 65% 55% at 95% 105%,rgba(126,184,247,.05),transparent 55%),radial-gradient(ellipse 55% 50% at 50% 50%,rgba(78,205,164,.025),transparent 65%)}
.hidden{display:none!important}.tr{text-align:right}.row-gap{display:flex;align-items:center;gap:8px}.clickable{cursor:pointer}
#app{position:relative;z-index:1;width:100%;max-width:460px;margin:0 auto;height:100vh;display:flex;flex-direction:column}
.scroll-area{flex:1;overflow:hidden auto;padding-bottom:100px;-webkit-overflow-scrolling:touch;scrollbar-width:none}
.scroll-area::-webkit-scrollbar{display:none}
.panel{display:none;animation:fu .3s ease}.panel.on{display:block}
@keyframes fu{from{opacity:0;transform:translateY(7px)}}
@keyframes spin{to{transform:rotate(360deg)}}

/* ═══ fonturi + text cu gradient ═══ */
.lock-title,.hero-title,.panel-hdr-title,.mcttl,.gttl,.mat-bond-name,.bcname,.fttl,.bsb-ttl,.pay-month-name{font-family:'DM Serif Display',serif;letter-spacing:.02em}
.lock-title,.hero-title,.panel-hdr-title span,.fin-scope .hdr h1,.net-val,.wallet-total-num,.s-val{-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.lock-title,.hero-title{background-image:linear-gradient(160deg,var(--gold-pale),var(--gold-l) 45%,var(--gold));letter-spacing:.04em}

/* ═══ lock ═══ */
.lock-screen{position:fixed;inset:0;z-index:999;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center}
.lock-title{font-size:34px;margin-bottom:22px}
#lock-pin{width:140px;text-align:center;letter-spacing:.5em;font-size:22px;background:rgba(255,255,255,.04);border:1px solid var(--gborder);border-radius:14px;padding:14px;color:var(--text);outline:none}
#lock-error{color:var(--red);font-size:12px;margin-top:12px;height:14px}

/* ═══ header-e ═══ */
.dash-hero{padding:52px 20px 28px;text-align:center;background:radial-gradient(ellipse 100% 80% at 50% 0%,rgba(201,168,76,.08),transparent 70%)}
.hero-eyebrow{font-size:10px;letter-spacing:.28em;text-transform:uppercase;color:var(--gold);opacity:.7;margin-bottom:8px;font-weight:500}
.hero-title{font-size:52px;line-height:1;margin-bottom:6px;cursor:pointer}
.hero-sub{font-size:11px;color:var(--muted);letter-spacing:.16em;text-transform:uppercase}
.hero-line{width:40px;height:1px;background:linear-gradient(90deg,transparent,var(--gold),transparent);margin:14px auto 0;opacity:.5}
.panel-hdr{padding:52px 20px 20px}
.panel-hdr-title{font-size:34px}
.panel-hdr-title span{font-style:italic;background-image:linear-gradient(135deg,var(--gold-l),var(--gold))}

/* ═══ nav ═══ */
.nav{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);width:calc(100% - 40px);max-width:360px;background:rgba(10,12,22,.72);border:1px solid rgba(255,255,255,.1);backdrop-filter:blur(32px) saturate(180%);-webkit-backdrop-filter:blur(32px) saturate(180%);display:flex;padding:8px 6px;z-index:100;border-radius:100px;box-shadow:0 8px 40px rgba(0,0,0,.55),0 2px 8px rgba(0,0,0,.35),0 0 0 1px rgba(255,255,255,.04) inset,0 1px 0 rgba(255,255,255,.06) inset}
.nav-it{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;cursor:pointer;padding:7px 4px;transition:.2s;border-radius:80px;position:relative}
.nav-it.on{background:rgba(201,168,76,.12)}
.nav-ico{font-size:17px;transition:.2s;line-height:1}
.nav-lbl{font-size:10px;font-weight:500;letter-spacing:.04em;color:var(--muted);transition:color .2s}
.nav-it.on .nav-lbl{color:var(--gold)}
.nav-it.on .nav-ico{filter:drop-shadow(0 0 5px rgba(201,168,76,.8))}
.nav-badge{position:absolute;top:4px;right:calc(50% - 18px);min-width:17px;height:17px;border:2px solid rgba(10,12,22,.85);border-radius:50px;font-size:9px;font-weight:700;color:#fff;display:flex;align-items:center;justify-content:center;padding:0 4px;pointer-events:none;animation:badge-pop .25s cubic-bezier(.34,1.56,.64,1)}
.nav-badge.red{background:var(--red);box-shadow:0 2px 8px rgba(224,112,112,.45)}
.nav-badge.blue{background:var(--blue);box-shadow:0 2px 8px rgba(126,184,247,.45)}
.nav-badge.gold{background:linear-gradient(135deg,var(--gold-l),var(--gold));color:var(--bg);box-shadow:0 2px 8px rgba(201,168,76,.5);font-weight:800}
@keyframes badge-pop{from{transform:scale(0);opacity:0}}

/* ═══ carduri „sticlă" comune ═══ */
.goal-card,.month-card,.bc,.formwrap,.bonds-summary-bar,.pay-month-card{margin:0 14px 13px;border-radius:var(--r);backdrop-filter:var(--blur);-webkit-backdrop-filter:var(--blur);box-shadow:var(--shadow);position:relative;overflow:hidden}
.bc,.formwrap,.pay-month-card{background:var(--card);border:1px solid var(--gborder)}
.goal-card,.month-card,.bonds-summary-bar{--c:201,168,76;background:linear-gradient(145deg,rgba(var(--c),.09),rgba(var(--c),.02));border:1px solid rgba(var(--c),.24)}
.bc::before,.pay-month-card::before,.bonds-summary-bar::before,.goal-card::after{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,var(--k,var(--gold-l)),transparent)}
.bc::before,.pay-month-card::before{opacity:.5}
.month-card::before,.goal-card::before{content:'';position:absolute;border-radius:50%;pointer-events:none;background:radial-gradient(circle,rgba(var(--c),.12),transparent 70%)}

/* ═══ evenimente (cupon / maturitate) ═══ */
.events-panel{margin:0 14px 14px;display:flex;flex-direction:column;gap:10px}
.coupon-card-new{position:relative;background:linear-gradient(135deg,rgba(15,18,32,.95),rgba(10,12,22,.98));border:1px solid rgba(201,168,76,.22);border-radius:20px;overflow:hidden;box-shadow:0 16px 56px rgba(0,0,0,.6),0 0 0 1px rgba(201,168,76,.06) inset,0 1px 0 rgba(255,255,255,.05) inset}
.coupon-card-new::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 80% 60% at 10% 20%,rgba(201,168,76,.07),transparent 55%),radial-gradient(ellipse 50% 50% at 90% 80%,rgba(201,168,76,.04),transparent 50%);pointer-events:none}
.coupon-card-new::after{content:'';position:absolute;top:-1px;right:-1px;width:60px;height:60px;background:conic-gradient(from 225deg at 100% 0%,rgba(201,168,76,.18) 0deg,transparent 90deg);pointer-events:none}
.coupon-main-row{display:flex;align-items:center;gap:16px;padding:18px;position:relative;z-index:1}
.coupon-ring-wrap{position:relative;flex-shrink:0;width:72px;height:72px}
.coupon-ring-svg{width:72px;height:72px;transform:rotate(-90deg)}
.coupon-ring-bg,.coupon-ring-fill{fill:none;stroke-width:3}
.coupon-ring-bg{stroke:rgba(201,168,76,.1)}
.coupon-ring-fill{stroke:url(#couponGrad);stroke-linecap:round;transition:stroke-dashoffset 1s cubic-bezier(.4,0,.2,1)}
.coupon-ring-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.ring-ico{font-size:22px}
.coupon-ring-days{font-size:20px;font-weight:800;color:var(--gold-l);line-height:1;letter-spacing:-.03em}
.coupon-ring-lbl{font-size:7px;font-weight:600;color:rgba(201,168,76,.5);letter-spacing:.12em;text-transform:uppercase;margin-top:1px}
.coupon-content{flex:1;min-width:0}
.coupon-eyebrow{display:flex;align-items:center;gap:5px;margin-bottom:6px}
.coupon-ico-tag{width:18px;height:18px;background:rgba(201,168,76,.14);border:1px solid rgba(201,168,76,.28);border-radius:6px;display:flex;align-items:center;justify-content:center;font-size:10px;flex-shrink:0}
.coupon-label-text,.mat-eyebrow{font-size:9px;font-weight:700;letter-spacing:.18em;text-transform:uppercase;color:rgba(201,168,76,.55)}
.coupon-amount{font-size:26px;font-weight:800;color:var(--gold-l);letter-spacing:-.03em;line-height:1;margin-bottom:4px}
.coupon-from{font-size:11px;color:var(--dim);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:8px;max-width:180px}
.coupon-date-row{display:flex;align-items:center;gap:5px}
.coupon-date-dot{width:5px;height:5px;border-radius:50%;background:var(--gold);box-shadow:0 0 6px rgba(201,168,76,.6);animation:pulse-dot 2s ease-in-out infinite}
@keyframes pulse-dot{50%{opacity:.5;transform:scale(.7)}}
.coupon-date-txt{font-size:11px;color:rgba(201,168,76,.5);font-weight:500}
.coupon-content .event-empty{padding:4px 0 0;text-align:left}
.coupon-mat-strip{display:flex;align-items:center;gap:8px;padding:9px 18px;background:linear-gradient(90deg,rgba(224,112,112,.1),rgba(224,112,112,.05));border-top:1px solid rgba(224,112,112,.18);position:relative;z-index:1}
.coupon-mat-strip-ico,.coupon-mat-strip-return-ico{font-size:13px;line-height:1}
.coupon-mat-strip-label{font-size:10px;font-weight:700;color:rgba(224,112,112,.8);letter-spacing:.06em;flex:1}
.coupon-mat-strip-return{font-size:12px;font-weight:700;color:var(--blue);display:flex;align-items:center;gap:4px}
.coupon-mat-strip-return-ico{color:rgba(126,184,247,.7)}
.event-empty{text-align:center;padding:20px;font-size:12px;color:var(--muted)}
.maturity-card-new{position:relative;background:linear-gradient(135deg,rgba(14,10,12,.97),rgba(10,12,22,.98));border:1px solid rgba(224,112,112,.2);border-radius:20px;padding:16px 18px;overflow:hidden;box-shadow:0 12px 40px rgba(0,0,0,.55),0 0 0 1px rgba(224,112,112,.05) inset;display:flex;align-items:center;gap:14px}
.maturity-card-new::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 70% 80% at 95% 50%,rgba(224,112,112,.06),transparent 55%);pointer-events:none}
.maturity-card-new>*{position:relative;z-index:1}
.mat-icon-block{flex-shrink:0;width:52px;height:52px;border-radius:16px;background:rgba(224,112,112,.08);border:1px solid rgba(224,112,112,.22);display:flex;align-items:center;justify-content:center}
.mat-icon-inner{font-size:22px;line-height:1;animation:hourglass-rock 3s ease-in-out infinite}
@keyframes hourglass-rock{0%,100%{transform:rotate(-4deg)}50%{transform:rotate(4deg)}}
.mat-days-block{flex-shrink:0;text-align:center;padding:0 4px;border-right:1px solid rgba(224,112,112,.12);margin-right:2px;min-width:54px}
.mat-days-num{font-size:32px;font-weight:800;line-height:1;letter-spacing:-.04em}
.mat-days-lbl{font-size:7px;font-weight:700;letter-spacing:.16em;margin-top:2px}
.mat-info{flex:1;min-width:0}
.mat-eyebrow{color:rgba(224,112,112,.5);margin-bottom:4px}
.mat-bond-name{font-size:15px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:3px;line-height:1.2;letter-spacing:0}
.mat-bond-name.none{color:var(--muted);font-family:'Outfit',sans-serif;font-size:13px}
.mat-bond-meta{font-size:10px;color:var(--muted);margin-bottom:8px}
.mat-date-line{display:flex;align-items:center;gap:6px}
.mat-date-tick{width:3px;height:12px;border-radius:2px}
.mat-date-text{font-size:11px;font-weight:600;letter-spacing:.03em}
.maturity-card-new>.mat-expired-wrap{position:absolute;top:12px;right:14px;z-index:2}

/* ═══ luna aceasta ═══ */
.month-card{--c:78,205,164;padding:20px}
.month-card::before{top:-30px;right:-30px;width:100px;height:100px}
.mc-inner{margin-bottom:12px}
.mcttl{font-size:15px;color:var(--green)}
.mcttl-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.mctotal{font-size:32px;font-weight:700;color:var(--green);letter-spacing:-.02em;line-height:1}
.mcsub{font-size:10px;color:rgba(78,205,164,.6);margin-top:4px;letter-spacing:.05em}
.mc-pay-row{display:flex;justify-content:space-between;align-items:center;padding:7px 0}
.mc-pay-left{display:flex;align-items:center;gap:10px;min-width:0}
.mc-status-circle{width:24px;height:24px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-weight:700;border:1.5px solid}
.mc-status-circle.paid{background:rgba(78,205,164,.15);border-color:rgba(78,205,164,.45);box-shadow:0 0 8px rgba(78,205,164,.2)}
.mc-status-circle.pending{background:rgba(201,168,76,.12);border-color:rgba(201,168,76,.35);box-shadow:0 0 8px rgba(201,168,76,.15)}
.mc-status-circle.paid::after{content:'✓';font-size:11px;font-weight:800;color:var(--green)}
.mc-status-circle.pending::after{content:'◷';font-size:12px;color:var(--gold-l)}
.mc-pay-name{font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:140px}
.mc-pay-date{font-size:10px;color:var(--muted);margin-top:1px}
.mc-pay-amt{font-size:13px;font-weight:600;color:var(--green);flex-shrink:0}
.mc-pay-divider{height:1px;background:rgba(255,255,255,.05);margin:2px 0}
.mc-note{font-size:11px;color:var(--muted);margin-top:4px;padding-top:10px;border-top:1px solid rgba(255,255,255,.06)}
.mc-list{border-top:1px solid rgba(78,205,164,.15);margin-top:2px;padding-top:4px}

/* ═══ obiectiv (stările schimbă doar variabilele) ═══ */
.goal-card{--k:var(--gold-l);--k2:var(--gold);--k3:var(--gold-l);padding:20px;box-shadow:var(--shadow),0 0 0 1px rgba(var(--c),.07) inset;transition:border-color .5s,box-shadow .5s}
.goal-card::before{bottom:-40px;right:-40px;width:130px;height:130px}
.state-achieved{--c:78,205,164;--k:var(--green);--k2:var(--green);--k3:#7effd4}
.state-deficit{--c:224,112,112;--k:var(--red);--k2:var(--red);--k3:#ff9e9e}
.gttl{font-size:15px;margin-bottom:16px;display:flex;align-items:center;justify-content:space-between;gap:6px}
.gttl-left{display:flex;align-items:center;gap:6px}
.gttl,.gbig{color:var(--k)}.gpct,.goal-target-val{color:var(--k2)}
.gttl,.gbig,.gpct,.goal-target-val,.goal-earned-lbl{transition:color .4s}
:is(.state-achieved,.state-deficit) .goal-target-val{opacity:.75}
:is(.state-achieved,.state-deficit) .goal-earned-lbl{color:rgba(var(--c),.6)}
#goal-status-badge{font-family:'Outfit',sans-serif;font-weight:700;letter-spacing:.12em;text-transform:uppercase;transition:.4s}
.goal-main-row{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:10px;gap:8px}
.goal-earned-lbl,.goal-target-lbl,.gpr-lbl,.bclbl,.bcnl,.bcrl,.bsb-lbl{font-size:9px;color:var(--muted);letter-spacing:.1em;text-transform:uppercase;margin-bottom:4px}
.gbig{font-size:34px;font-weight:700;line-height:1;letter-spacing:-.02em}
.goal-target-block{text-align:right}
.goal-target-val{font-size:18px;font-weight:700;line-height:1}
.barwrap{background:rgba(255,255,255,.06);border-radius:50px;height:6px;overflow:hidden;margin-bottom:10px}
.barfill{height:100%;border-radius:50px;background:linear-gradient(90deg,var(--k2),var(--k3));transition:width .65s cubic-bezier(.4,0,.2,1)}
.goal-meta-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;flex-wrap:wrap;gap:6px}
.gpct{font-size:13px;font-weight:700}
.goal-protection-row{display:flex;align-items:center;justify-content:space-between;background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.07);border-radius:var(--rsm);padding:10px 14px;margin-bottom:14px;gap:10px}
.gpr-left{flex:1}
.gpr-val{font-size:14px;font-weight:700;color:var(--gold-l)}
.gpr-right{display:flex;align-items:center;gap:6px}
.pbtn{width:30px;height:30px;border-radius:50%;background:rgba(255,255,255,.05);border:1px solid var(--gborder);color:var(--text);font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:.2s;line-height:1;user-select:none}
.pbtn:active{background:var(--gold-dim);border-color:var(--gold-border)}
.protection-pct-inp{width:52px;background:rgba(255,255,255,.06);border:1px solid var(--gold-border);border-radius:8px;padding:6px 8px;color:var(--gold-l);font-size:14px;font-weight:700;text-align:center;outline:none}
.protection-pct-inp:focus{border-color:var(--gold);box-shadow:0 0 0 3px rgba(201,168,76,.1)}

/* ═══ supraviețuire ═══ */
.survival-box{background:rgba(255,255,255,.02);border:1px solid rgba(255,255,255,.05);border-radius:var(--rsm);padding:12px;margin-top:2px}
.survival-item{display:flex;justify-content:space-between;align-items:center;padding:6px 0;font-size:12px}
.survival-lbl{color:var(--dim);max-width:60%;line-height:1.3}
.survival-item.no-val .survival-lbl{max-width:100%}
.survival-val{font-weight:700;color:var(--green);text-align:right;max-width:40%}
.sv-phases{display:flex;gap:6px;padding:8px 0 4px}
.sv-phase,.sv-note{border-radius:10px;padding:10px 12px;font-size:11px;color:var(--dim);line-height:1.6;background:rgba(var(--c),.06);border:1px solid rgba(var(--c),.15)}
.sv-phase{flex:1;min-width:0}
.sv-phase b{color:var(--text)}
.sv-phase.g{--c:78,205,164}.sv-phase.b{--c:126,184,247}.sv-note.r{--c:224,112,112}.sv-note.y{--c:201,168,76}
.sv-phase .v-g{color:var(--green)}.sv-phase .v-b{color:var(--blue)}.v-r{color:var(--red)}.v-y{color:var(--gold-l)}
.sv-note-wrap{padding:8px 0 4px}
.sv-sep{border-bottom:1px solid rgba(255,255,255,.04);margin:8px 0}

/* ═══ formulare + butoane ═══ */
.field{margin-bottom:12px}
.field label{display:block;font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--dim);margin-bottom:5px}
.field input,.field select,.search-inp{width:100%;background:rgba(255,255,255,.04);border:1px solid var(--gborder);color:var(--text);outline:none;transition:.2s;-webkit-appearance:none;appearance:none}
.field input,.field select{border-radius:var(--rsm);padding:11px 14px;font-size:16px}
.field input:focus,.field select:focus,.search-inp:focus{border-color:var(--gold);background:rgba(255,255,255,.065);box-shadow:0 0 0 3px rgba(201,168,76,.08)}
.field select option{background:#0c0f1e}
.btn{width:100%;padding:13px;border:none;border-radius:50px;font-size:14px;font-weight:600;cursor:pointer;transition:.2s;letter-spacing:.02em}
.btn-gold{background:linear-gradient(135deg,var(--gold-l),var(--gold),#9c7020);color:#050810;box-shadow:0 4px 20px rgba(201,168,76,.25)}
.btn-gold:active{transform:scale(.97);box-shadow:0 2px 10px rgba(201,168,76,.15)}
.btn-lock{width:auto;margin-top:10px;padding:11px 28px}
.btn-out{background:none;border:1px solid var(--gborder);color:var(--dim)}
.btn-out:active{background:rgba(255,255,255,.075)}
.btn-del,.btn-edt{border:1px solid;font-size:12px;font-weight:500;padding:8px 14px;border-radius:50px;cursor:pointer;transition:.2s}
.btn-del:active,.btn-edt:active{transform:scale(.96)}

/* ═══ obligațiuni ═══ */
.bc{padding:18px;transition:border-color .25s}
.bc.mat{--k:var(--red);border-color:var(--red-border)}
.bc.fut{--k:var(--blue);border-color:var(--blue-border)}
.bchd{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:14px}
.bcname{font-size:20px;color:var(--gold-l);line-height:1.2}
.bc-rate-box{text-align:right}
.bcrv{font-size:22px;font-weight:700;color:var(--green);letter-spacing:-.01em}
.bcgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:13px}
.bcval{font-size:13.5px;font-weight:500}
.bcval.g{color:var(--gold-l)}.bcval.grn{color:var(--green)}.bcval.blu{color:var(--blue)}
.divider-line{height:1px;background:var(--gborder);margin:0 0 13px}
.bcnext{background:rgba(201,168,76,.06);border:1px solid rgba(201,168,76,.16);border-radius:var(--rsm);padding:12px 14px;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center}
.bcndays{font-size:22px;font-weight:700;color:var(--gold);letter-spacing:-.01em}
.bcndl{font-size:9px;color:var(--muted)}
.mat-banner,.fut-banner{border:1px solid;border-radius:var(--rsm);padding:10px 14px;font-size:12px;text-align:center;margin-bottom:12px;font-weight:500}
.bcact{display:flex;gap:8px}
.bond-add-wrap{margin-bottom:13px}
.bond-add-btn{margin:0 14px;width:calc(100% - 28px)}
.formwrap{padding:0 18px;max-height:0;opacity:0;transition:max-height .38s cubic-bezier(.4,0,.2,1),padding .28s,opacity .28s}
.formwrap.open{max-height:1200px;opacity:1;padding:18px}
.fttl{font-size:20px;color:var(--gold-l);margin-bottom:16px}
.row2{display:flex;gap:9px}.row2 .field{flex:1}
.amt-field-wrap{position:relative}
.amt-field-wrap input{padding-right:44px!important}
.amt-autofill-btn{position:absolute;right:10px;top:50%;transform:translateY(-50%);width:30px;height:30px;border-radius:50%;background:var(--gold-dim);border:1px solid var(--gold-border);color:var(--gold-l);font-size:14px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:.2s}
.amt-autofill-btn:active{background:rgba(201,168,76,.25);transform:translateY(-50%) scale(.9)}
#autofill-hint{font-size:10px;color:rgba(201,168,76,.55);margin-top:5px;display:none;padding-left:2px}
#autofill-hint.on{display:block}
.bonds-summary-bar{--c:201,168,76;padding:18px 20px}
.bsb-ttl{font-size:13px;color:var(--gold-l);margin-bottom:14px;opacity:.8}
.bsb-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.bsb-val{font-size:19px;font-weight:700;letter-spacing:-.01em}
.bsb-val.gold{color:var(--gold-l)}.bsb-val.green{color:var(--green)}
.bsb-sub{font-size:10px;color:var(--muted);margin-top:2px}
.search-wrap{margin:0 14px 12px;position:relative}
.search-wrap::before{content:'🔍';position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:14px;pointer-events:none;filter:grayscale(1) opacity(.45)}
.search-inp{border-radius:50px;padding:11px 14px 11px 40px;font-size:14px}
.search-inp::placeholder{color:var(--muted)}
.search-clear{position:absolute;right:14px;top:50%;transform:translateY(-50%);background:none;border:none;color:var(--muted);font-size:16px;cursor:pointer;padding:4px;line-height:1;display:none}
.search-clear.vis{display:block}
.search-count{font-size:10px;color:var(--muted);text-align:center;padding:0 0 8px;letter-spacing:.06em}
#bonds-add-btn-wrap,#bonds-summary-bar{transition:opacity .22s,max-height .28s cubic-bezier(.4,0,.2,1),margin .28s;overflow:hidden}
#bonds-add-btn-wrap{max-height:80px}
.search-hidden{opacity:0;max-height:0!important;margin-top:0!important;margin-bottom:0!important;pointer-events:none}

/* ═══ plăți ═══ */
.pay-month-header{display:flex;justify-content:space-between;align-items:flex-start;padding:16px 18px 12px;border-bottom:1px solid var(--gold-border);background:linear-gradient(145deg,rgba(201,168,76,.07),rgba(201,168,76,.01))}
.pay-month-name{font-size:17px;color:var(--gold-l);margin-bottom:4px}
.pay-month-meta{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.pay-month-totals-block{text-align:right;min-width:110px}
.pay-month-total{font-size:21px;font-weight:700;color:var(--green);letter-spacing:-.02em;line-height:1}
.pay-month-total-lbl{font-size:9px;color:rgba(78,205,164,.5);letter-spacing:.08em;text-transform:uppercase;margin:3px 0 6px}
.pay-month-returned{display:flex;align-items:center;justify-content:flex-end;gap:4px;font-size:12px}
.pay-month-returned-amt{font-size:14px;font-weight:700;color:var(--blue)}
.pay-month-returned-lbl{font-size:9px;color:rgba(126,184,247,.5);letter-spacing:.06em;text-transform:uppercase;margin-top:2px}
.pay-month-body{padding:0 18px}
.pay-row{display:flex;justify-content:space-between;align-items:center;padding:11px 0;border-bottom:1px solid rgba(255,255,255,.048)}
.pay-row:last-child{border-bottom:none}
.pay-row-mat{border-bottom:1px solid rgba(224,112,112,.12)!important}
.pay-date{font-size:14px;font-weight:500}
.pay-bond{font-size:11px;color:var(--muted);margin-top:2px}
.pay-days{font-size:10px;color:var(--gold);margin-top:2px}
.pay-amt{font-size:16px;font-weight:600;color:var(--green)}
.pay-amt-mat{color:var(--red)!important}
.pay-final{font-size:9px;color:rgba(224,112,112,.5);margin-top:2px;letter-spacing:.05em}
.pay-dtotal{display:flex;justify-content:space-between;align-items:center;padding:8px 0 4px;border-top:1px solid var(--gold-border);margin-top:2px}
.pay-dtl{font-size:10px;color:var(--gold);font-weight:600;letter-spacing:.06em}
.pay-dtv{font-size:14px;font-weight:700;color:var(--gold-l)}
.pay-dret{font-size:10px;color:rgba(126,184,247,.7);margin-left:2px}
.empty{text-align:center;padding:48px 16px;color:var(--muted)}
.empty-ico{font-size:34px;margin-bottom:10px}
.empty p{font-size:13px;line-height:1.7}

/* ═══ pastile ═══ */
.mcbadge,.pay-month-badge,.goal-diff-badge,:where(#goal-status-badge),.mat-expired-badge,.mat-badge,.pay-returned-pill{display:inline-flex;align-items:center;gap:4px;border:1px solid transparent;border-radius:50px;padding:3px 10px;font-size:10px;font-weight:600}
.mcbadge{padding:5px 13px;font-size:12px}
.goal-diff-badge{gap:5px;padding:4px 12px;font-size:12px;transition:.4s}
.mat-expired-badge,.mat-badge{padding:3px 9px;font-size:9px;font-weight:700;letter-spacing:.08em;text-transform:uppercase}
.mat-badge{padding:2px 7px;vertical-align:middle;margin-left:5px}
.pay-returned-pill{padding:3px 9px;font-size:11px;margin-top:4px}
/* tonuri comune: fundal / chenar / text */
.mcbadge,.pay-month-badge,.surplus,.badge-achieved{background:var(--green-dim);border-color:var(--green-border);color:var(--green)}
.mat-expired-badge,.mat-badge,.mat-banner,.btn-del,.deficit,.badge-deficit{background:var(--red-dim);border-color:var(--red-border);color:var(--red)}
.pay-month-badge.gold,.btn-edt,.neutral{background:var(--gold-dim);border-color:var(--gold-border);color:var(--gold-l)}
.fut-banner,.pay-returned-pill{background:var(--blue-dim);border-color:var(--blue-border);color:var(--blue)}

/* ═══ toast, modal confirmare, FAB ═══ */
.toast{position:fixed;bottom:106px;left:50%;transform:translateX(-50%) translateY(12px);background:rgba(12,15,26,.97);border:1px solid var(--gborder);border-radius:50px;padding:10px 22px;font-size:12px;z-index:500;opacity:0;transition:.26s;white-space:nowrap;backdrop-filter:var(--blur);-webkit-backdrop-filter:var(--blur);pointer-events:none}
.toast.show{opacity:1;transform:translateX(-50%)}
.toast.ok{color:var(--green);border-color:var(--green-border)}
.toast.err{color:var(--red);border-color:var(--red-border)}
.overlay{position:fixed;inset:0;z-index:250;background:rgba(0,0,0,.78);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);display:flex;align-items:flex-end;justify-content:center;opacity:0;pointer-events:none;transition:opacity .24s}
.overlay.open{opacity:1;pointer-events:all}
.modal{background:#0a0d1c;border:1px solid var(--gborder);border-radius:var(--r) var(--r) 0 0;padding:24px 18px 36px;width:100%;max-width:460px;transform:translateY(32px);transition:transform .28s cubic-bezier(.4,0,.2,1)}
.overlay.open .modal{transform:none}
.mttl{font-size:18px;font-weight:600;margin-bottom:8px}
.mmsg{font-size:14px;color:var(--dim);margin-bottom:20px}
.mbtns{display:flex;gap:10px}.mbtns .btn{flex:1}
.fab-refresh{position:fixed;bottom:106px;right:calc(50% - 218px);width:46px;height:46px;border-radius:50%;background:linear-gradient(145deg,rgba(20,24,40,.92),rgba(12,15,26,.96));border:1px solid rgba(201,168,76,.3);backdrop-filter:blur(20px) saturate(180%);-webkit-backdrop-filter:blur(20px) saturate(180%);box-shadow:0 4px 24px rgba(0,0,0,.5),0 0 0 1px rgba(201,168,76,.06) inset,0 1px 0 rgba(255,255,255,.06) inset;cursor:pointer;display:flex;align-items:center;justify-content:center;z-index:99;transition:.32s cubic-bezier(.4,0,.2,1);overflow:hidden}
@media(max-width:460px){.fab-refresh{right:16px}}
.fab-refresh::before{content:'';position:absolute;inset:0;border-radius:50%;background:radial-gradient(circle at 35% 30%,rgba(201,168,76,.18),transparent 65%);pointer-events:none}
.fab-refresh.fab-hidden{opacity:0;transform:scale(.72) translateY(8px);pointer-events:none}
.fab-refresh:active{transform:scale(.88)}
.fab-refresh.loading{border-color:rgba(201,168,76,.55);background:linear-gradient(145deg,rgba(30,36,58,.96),rgba(18,22,38,.98));pointer-events:none}
.fab-svg{width:20px;height:20px;position:relative;z-index:1;flex-shrink:0}
.fab-svg circle{fill:none;stroke:rgba(201,168,76,.28);stroke-width:1.5}
.fab-svg path{fill:none;stroke:var(--gold-l);stroke-width:1.8;stroke-linecap:round}
.fab-svg .arrow-head{fill:var(--gold-l);stroke:none}
.fab-refresh.spinning .fab-svg{animation:spin .65s cubic-bezier(.4,0,.2,1)}

/* ═══ FINANȚE (nested sub .fin-scope) ═══ */
.fin-scope{font-family:'Syne',sans-serif;
/* --t = culoarea de bază (r,g,b), --l = varianta deschisă */
.ron{--t:79,142,247;--l:136,180,255}.eur{--t:245,200,66;--l:245,200,66}.sell{--t:62,207,142}.buy{--t:252,99,99}
.hdr-sub,.curr-btn,.rate-info-box,.input-converted-hint,.net-lbl,.net-val,.net-eur-sub,.rate-type-badge,.rate-desc,.rate-pair-lbl,.rate-pair-val,.rate-input-seg input,.rate-save-indicator,.wallet-total-scenario,.wallet-total-lbl,.wallet-total-num,.wallet-total-hint,.wallet-const-val,.ws-sub,.curr-chip,.total-mini-ron,.total-mini-eur,.cat-val,.cat-val-eur,.sub-val,.sub-val-eur,.s-val,.s-val-eur,.sort-badge,.input-curr-badge,.loader{font-family:'Space Mono',monospace}
.hdr{position:sticky;top:0;z-index:100;padding:14px 18px 12px;background:rgba(4,6,14,.88);backdrop-filter:blur(30px);border-bottom:1px solid rgba(255,255,255,.09)}
.hdr-inner,.card-hdr,.wallet-const-row,.total-mini-card{display:flex;align-items:center;justify-content:space-between}
.hdr h1{font-size:17px;font-weight:800;letter-spacing:-.5px;background-image:linear-gradient(130deg,#fff,#88b4ff 55%,#22d3ee)}
.hdr-sub{font-size:9px;color:#3d4f6e;letter-spacing:2.5px;text-transform:uppercase;margin-top:2px}
.live-badge{display:flex;align-items:center;gap:6px;background:rgba(62,207,142,.1);border:1px solid rgba(62,207,142,.22);border-radius:50px;padding:5px 12px;font-size:10px;font-weight:700;color:#3ecf8e;letter-spacing:.8px}
.live-dot,.dot{width:6px;height:6px;border-radius:50%;background:#3ecf8e;box-shadow:0 0 8px #3ecf8e;animation:fin-blink 2s infinite}
.dot{width:7px;height:7px;animation-duration:2.5s}
.dot-blue{background:#4f8ef7;box-shadow:0 0 10px #4f8ef7}
.dot-gold{background:#f5c842;box-shadow:0 0 10px #f5c842;animation-delay:.6s}
.main{position:relative;z-index:1;padding:18px 14px;display:flex;flex-direction:column;gap:16px;max-width:560px;margin:0 auto}
.card{background:rgba(255,255,255,.048);border:1px solid rgba(255,255,255,.09);border-radius:22px;backdrop-filter:blur(24px);box-shadow:0 32px 80px rgba(0,0,0,.6);overflow:hidden;animation:fin-fadeUp .55s cubic-bezier(.16,1,.3,1) .04s both}
.card:nth-child(2){animation-delay:.1s}.card:nth-child(3){animation-delay:.16s}
.card-hdr{padding:15px 18px 13px;border-bottom:1px solid rgba(255,255,255,.045);gap:8px}
.card-title{display:flex;align-items:center;gap:9px;font-size:10px;font-weight:700;letter-spacing:1.8px;color:#8899bb;text-transform:uppercase;flex-shrink:0}
.card-body{padding:16px 18px}
.fbtn{display:inline-flex;align-items:center;justify-content:center;gap:5px;padding:9px 18px;border-radius:50px;border:none;cursor:pointer;font-size:12px;font-weight:700;transition:.2s cubic-bezier(.16,1,.3,1);white-space:nowrap}
.fbtn-blue{background:linear-gradient(135deg,#4f8ef7,#88b4ff);color:#fff;box-shadow:0 4px 20px rgba(79,142,247,.32)}
.fbtn-blue:active{transform:scale(.95)}
.fbtn-ghost{background:rgba(255,255,255,.028);color:#8899bb;border:1px solid rgba(255,255,255,.09)}
.fbtn-ghost:active{background:rgba(255,255,255,.048);color:#eef2ff}
.fbtn-danger,.fbtn-lock{background:rgba(252,99,99,.09);color:#fc6363;border:1px solid rgba(252,99,99,.2)}
.fbtn-danger:active{background:rgba(252,99,99,.15)}
.fbtn-sm{padding:6px 14px;font-size:11px}
.fbtn-icon{padding:6px 9px;border-radius:10px}
.fbtn-block{width:100%;padding:14px;border-radius:16px;font-size:14px}
.fbtn-lock{border-radius:12px;font-size:11px;padding:4px 12px;gap:6px}
.fbtn-lock.unlocked{background:rgba(62,207,142,.1);color:#3ecf8e;border-color:rgba(62,207,142,.25)}
.currency-toggle{display:flex;gap:4px;background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.045);border-radius:10px;padding:3px}
.curr-btn{padding:5px 12px;border-radius:7px;border:1px solid transparent;cursor:pointer;font-size:10px;font-weight:700;color:#3d4f6e;background:none;transition:.18s}
.curr-btn.on{background:rgba(var(--t),.16);color:rgb(var(--l));border-color:rgba(var(--t),.28)}
.rate-info-box{display:flex;align-items:flex-start;gap:7px;background:rgba(255,255,255,.022);border:1px solid rgba(255,255,255,.065);border-radius:9px;padding:7px 10px;margin-top:7px;font-size:9.5px;color:#3d4f6e;line-height:1.55;transition:.2s}
.rate-info-box.on{border-color:rgba(var(--t),.22);background:rgba(var(--t),.045)}
.rate-info-icon{font-size:11px;margin-top:1px}
.rate-info-text{flex:1}
.rate-info-val{font-weight:700;color:#eef2ff}
.rate-info-formula{display:block;margin-top:2px;font-size:8.5px;opacity:.6}
.field-label{font-size:10px;font-weight:700;color:#8899bb;text-transform:uppercase;letter-spacing:1.2px;margin-bottom:8px}
.input-converted-hint{font-size:9px;color:#3d4f6e;margin-top:5px;padding-left:2px;transition:color .2s;min-height:13px}
.input-converted-hint.has-val{color:rgba(var(--l),.55)}
.net-banner{padding:24px 20px 20px;background:radial-gradient(ellipse 80% 100% at 50% 100%,rgba(245,200,66,.04),transparent 70%),rgba(255,255,255,.048)}
.net-center{text-align:center}
.net-lbl{font-size:9px;font-weight:700;text-transform:uppercase;letter-spacing:2px;color:#8899bb;margin-bottom:8px}
.net-val{font-size:44px;font-weight:800;letter-spacing:-2.5px;background-image:linear-gradient(135deg,#e03a3a,#c0282a 60%,#a01f22);filter:drop-shadow(0 0 18px rgba(200,40,42,.3))}
.net-eur-sub{font-size:11px;color:#3d4f6e;margin-top:6px}
.dual-rate-widget{margin-top:20px;display:flex;flex-direction:column;gap:8px}
.rate-card{display:flex;align-items:center;background:rgba(255,255,255,.032);border:1px solid rgba(var(--t),.15);border-radius:14px;overflow:hidden;box-shadow:0 4px 24px rgba(0,0,0,.3),inset 0 1px 0 rgba(255,255,255,.06)}
.rate-label-block{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:10px 12px;gap:3px;width:82px;flex-shrink:0;border-right:1px solid rgba(255,255,255,.07)}
.rate-type-badge{font-size:7.5px;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;padding:3px 7px;border-radius:5px;white-space:nowrap;width:68px;text-align:center;background:rgba(var(--t),.12);color:rgb(var(--t));border:1px solid rgba(var(--t),.2)}
.rate-desc{font-size:7px;color:#3d4f6e;text-align:center;margin-top:3px}
.rate-pairs{display:flex;align-items:center;flex:1}
.rate-pair-seg,.rate-input-seg{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;padding:10px 14px}
.rate-pair-lbl{font-size:7.5px;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;color:#3d4f6e;text-align:center;line-height:1.4}
.rate-pair-val{font-size:15px;font-weight:700;color:rgb(var(--t))}
.rate-pair-val.dim{font-size:13px;color:#8899bb}
.rate-divider-v{width:1px;background:rgba(255,255,255,.06);align-self:stretch}
.rate-input-seg{padding:8px 10px;flex:1;position:relative;cursor:text}
.rate-input-seg::after{content:'';position:absolute;bottom:5px;left:50%;transform:translateX(-50%);width:24px;height:1.5px;border-radius:2px;background:rgb(var(--t));opacity:.5}
.rate-input-seg input{background:none;border:none;padding:0;margin:0;font-size:15px;font-weight:700;width:58px;text-align:center;box-shadow:none;border-radius:0;color:rgb(var(--t));-webkit-text-fill-color:rgb(var(--t))}
.rate-input-seg input:focus{box-shadow:none;background:none;border:none}
.sell input:focus{--t:34,211,238}.buy input:focus{--t:255,144,144}
.rate-save-indicator{font-size:8px;color:#3ecf8e;margin-top:4px;text-align:center;opacity:0;transition:opacity .3s;letter-spacing:1px}
.rate-save-indicator.show{opacity:1}
& input[type=text],& input[type=number],& select{background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.09);border-radius:14px;color:#eef2ff;font-size:14px;font-weight:500;padding:11px 14px;width:100%;outline:none;transition:.2s;-webkit-appearance:none}
& input:focus,& select:focus{border-color:rgba(79,142,247,.55);box-shadow:0 0 0 3px rgba(79,142,247,.1);background:rgba(79,142,247,.035)}
& input.eur-mode{border-color:rgba(245,200,66,.35)}
& input.eur-mode:focus{border-color:rgba(245,200,66,.6);box-shadow:0 0 0 3px rgba(245,200,66,.08);background:rgba(245,200,66,.025)}
& select option{background:#0d1530}
.wallet-dual-totals{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:16px 0 6px}
.wallet-total-block{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:16px 12px;border-radius:18px;gap:6px;background:linear-gradient(145deg,rgba(var(--t),.11),rgba(var(--l),.05));border:1px solid rgba(var(--t),.22)}
.wallet-total-scenario{font-size:7.5px;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;padding:3px 9px;border-radius:20px;margin-bottom:2px;background:rgba(var(--t),.12);color:rgb(var(--l));border:1px solid rgba(var(--t),.2)}
.wallet-total-lbl{font-size:8px;color:#3d4f6e;text-transform:uppercase;letter-spacing:1.5px;text-align:center;line-height:1.4}
.wallet-total-num{font-weight:800;font-size:22px;letter-spacing:-1px;line-height:1;text-align:center;background-image:linear-gradient(135deg,#fff,rgb(var(--l)) 65%)}
.wallet-total-hint{font-size:9px;text-align:center;line-height:1.4;margin-top:2px;color:rgba(var(--l),.42)}
.wallet-const-row{padding:9px 12px;background:rgba(245,200,66,.045);border:1px solid rgba(245,200,66,.12);border-radius:11px;margin-bottom:6px}
.wallet-const-label{display:flex;align-items:center;gap:7px;font-size:12px;font-weight:600;color:#8899bb;flex:1;min-width:0;overflow:hidden}
.wallet-const-val{font-size:12px;font-weight:700;color:#f5c842}
.ws-sub{font-size:9px;color:#3d4f6e;margin-top:2px}
.ws-val-col{flex-shrink:0}
.empty-msg{color:#3d4f6e;font-size:12px;padding:12px 0;font-style:italic;text-align:center}
.curr-chip{display:inline-flex;align-items:center;justify-content:center;font-size:8px;font-weight:700;padding:2px 0;border-radius:5px;margin-right:5px;vertical-align:middle;width:36px;flex-shrink:0;background:rgba(var(--t),.1);color:rgba(var(--l),.65);border:1px solid rgba(var(--t),.18)}
.curr-chip.after-label{margin:0 0 0 5px}
.curr-chip.sm{font-size:7px}
.curr-chip.arrow{background:rgba(255,255,255,.055);color:#8899bb;border:1px solid rgba(255,255,255,.1);overflow:hidden;transition:.18s;height:18px;line-height:18px;padding:0}
.curr-chip.arrow.open{color:#88b4ff;background:rgba(79,142,247,.1);border-color:rgba(79,142,247,.2)}
.arrow-icon{display:inline-block;line-height:1;transition:transform .22s cubic-bezier(.16,1,.3,1)}
.curr-chip.arrow.open .arrow-icon{transform:rotate(90deg)}
.total-row{padding:10px 0 0;margin-top:4px}
.total-mini-card{background:rgba(245,200,66,.06);border:1px solid rgba(245,200,66,.14);border-radius:12px;padding:10px 14px}
.total-mini-lbl{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:1.2px;color:rgba(245,200,66,.5)}
.total-mini-right{display:flex;flex-direction:column;align-items:flex-end;gap:3px}
.total-mini-ron{font-size:15px;font-weight:700;color:#f5c842;letter-spacing:-.5px;line-height:1}
.total-mini-eur{font-size:9px;color:rgba(245,200,66,.4);line-height:1}
.divider{height:1px;background:rgba(255,255,255,.045);margin:12px 0}
.section-sep{font-size:9px;font-weight:700;text-transform:uppercase;letter-spacing:2px;color:#3d4f6e;margin:16px 0 10px;display:flex;align-items:center;gap:9px}
.section-sep::after{content:'';flex:1;height:1px;background:rgba(255,255,255,.045)}
.cat-item{margin-bottom:1px}
.cat-row,.sub-row{display:flex;align-items:center;gap:8px;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.045)}
.sub-row{padding:8px 0;border-bottom-color:rgba(255,255,255,.025)}
.sub-row:last-child{border-bottom:none}
.cat-clickable-zone{display:flex;align-items:center;gap:8px;flex:1;min-width:0}
.has-subcats{cursor:pointer}
.cat-lbl,.sub-lbl{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:flex;align-items:center}
.cat-lbl{font-size:13px;font-weight:700;color:#eef2ff}
.sub-lbl{font-size:12px;color:#8899bb}
.cat-val-wrap,.sub-val-wrap{text-align:right;flex-shrink:0}
.cat-val,.cat-val-eur,.sub-val,.sub-val-eur{white-space:nowrap;display:block}
.cat-val{font-size:12px;font-weight:700;color:#f5c842}
.cat-val-eur{font-size:9px;color:rgba(245,200,66,.5)}
.sub-val{font-size:11px;font-weight:700;color:#8899bb}
.sub-val-eur{font-size:9px;color:#3d4f6e}
.subcats{padding-left:22px;display:none}
.subcats.open{display:block}
.sum-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.sum-block{background:rgba(255,255,255,.028);border:1px solid rgba(255,255,255,.045);border-radius:16px;padding:14px 12px;text-align:center}
.s-lbl{font-size:8.5px;font-weight:700;text-transform:uppercase;letter-spacing:1.2px;color:#3d4f6e;margin-bottom:8px}
.s-val{font-size:16px;font-weight:800;background-image:linear-gradient(135deg,#fff,#f5c842)}
.s-val-eur{font-size:9px;color:#3d4f6e;margin-top:4px}
.row-actions{display:flex;gap:4px;flex-shrink:0}
.sort-badge{display:inline-flex;align-items:center;gap:4px;font-size:8px;font-weight:700;color:#3d4f6e;background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.07);border-radius:6px;padding:2px 7px;letter-spacing:.5px}
.amount-field-top{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.amount-field-top .field-label{margin-bottom:0}
.input-with-badge{position:relative}
.input-with-badge input{padding-right:48px}
.input-curr-badge{position:absolute;right:12px;top:50%;transform:translateY(-50%);font-size:10px;font-weight:700;pointer-events:none;color:rgba(var(--l),.6)}
.flex-row{display:flex;gap:10px;align-items:flex-end}
.flex-row>*{flex:1}
.loader{display:none;text-align:center;padding:20px;color:#3d4f6e;font-size:12px}
.loader.show{display:block}
.spinner{display:inline-block;width:16px;height:16px;border:2px solid rgba(255,255,255,.09);border-top-color:#4f8ef7;border-radius:50%;animation:spin .7s linear infinite;vertical-align:middle;margin-right:8px}
}
@keyframes fin-blink{50%{opacity:.25}}
@keyframes fin-fadeUp{from{opacity:0;transform:translateY(26px) scale(.988)}}
@keyframes fin-slideUp{from{transform:translateY(100%);opacity:0}}
.foverlay{display:none;position:fixed;inset:0;z-index:200;background:rgba(0,0,0,.7);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);align-items:flex-end;justify-content:center}
.foverlay.open{display:flex}
.fmodal{background:linear-gradient(180deg,#0d1530,#090f22);border:1px solid rgba(255,255,255,.09);border-radius:26px 26px 0 0;padding:24px 18px 48px;width:100%;max-width:460px;animation:fin-slideUp .3s cubic-bezier(.16,1,.3,1)}
.fmodal-handle{width:38px;height:4px;background:rgba(255,255,255,.09);border-radius:50px;margin:0 auto 22px}
.fmodal-title{font-size:17px;font-weight:800;margin-bottom:20px;letter-spacing:-.5px;color:#eef2ff}
.fmodal-fields{display:flex;flex-direction:column;gap:13px}
.fmodal-actions{display:flex;gap:10px;margin-top:20px}
.fmodal-actions .fbtn{flex:1;padding:14px;font-size:14px;border-radius:16px}
.fin-sensitive-action{display:none!important}
body.fin-unlocked .fin-sensitive-action{display:inline-flex!important}
body.fin-unlocked .has-act{margin-right:8px}
</style>
</head>
<body>

<div class="lock-screen" id="lock-screen">
  <div class="lock-title">BondFlow</div>
  <input type="password" inputmode="numeric" maxlength="4" id="lock-pin" placeholder="PIN" autocomplete="off" onkeydown="if(event.key==='Enter')checkLockPin()" oninput="if(this.value.length===4)checkLockPin()">
  <div id="lock-error"></div>
  <button class="btn btn-gold btn-lock" onclick="checkLockPin()">Intră</button>
</div>

<svg width="0" height="0" style="position:absolute"><defs><linearGradient id="couponGrad" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#f5e4a8"/><stop offset="100%" stop-color="#c9a84c"/></linearGradient></defs></svg>

<div id="app">
  <div class="scroll-area" id="scroll-area">

<!-- ══════════ FINANȚE ══════════ -->
<div class="panel on" id="panel-finance">
  <div class="fin-scope">
    <div class="hdr">
      <div class="hdr-inner">
        <div>
          <h1 class="clickable" onclick="finShow('mo-export')">România</h1>
          <div class="hdr-sub">Simulator Personal</div>
        </div>
        <div class="row-gap">
          <button id="fin-global-lock-btn" class="fbtn fbtn-lock" onclick="finHandleLockClick()">Blocat</button>
          <div class="live-badge"><span class="live-dot"></span>LIVE</div>
        </div>
      </div>
    </div>

    <div class="main">
      <div class="card net-banner">
        <div class="net-center">
          <div class="net-lbl">🧾 Media lunară a cheltuielilor</div>
          <div class="net-val" id="fin-net-val">0 lei</div>
          <div class="net-eur-sub" id="fin-net-val-eur">≈ 0 €</div>
        </div>
        <div class="dual-rate-widget" id="fin-rates"></div>
        <div class="rate-save-indicator" id="fin-rate-save-indicator">✓ Cursuri salvate</div>
      </div>

      <div class="card">
        <div class="card-hdr">
          <div class="card-title"><span class="dot dot-blue"></span>Portofelul Personal</div>
          <button class="fbtn fbtn-blue fbtn-sm fin-sensitive-action" onclick="finOpen('w')">+ Adaugă</button>
        </div>
        <div class="card-body">
          <div class="loader"><span class="spinner"></span>Se încarcă...</div>
          <div id="fin-wallet-list"></div>
          <div class="wallet-dual-totals">
            <div class="wallet-total-block ron">
              <span class="wallet-total-scenario">RON</span>
              <div class="wallet-total-lbl">Dacă tot capitalul<br>ar fi în lei</div>
              <div class="wallet-total-num" id="fin-wallet-total-ron">0</div>
              <div class="wallet-total-hint">RON + EUR × <span id="fin-hint-sell-rate">5.17</span></div>
            </div>
            <div class="wallet-total-block eur">
              <span class="wallet-total-scenario">EUR</span>
              <div class="wallet-total-lbl">Dacă tot capitalul<br>ar fi în euro</div>
              <div class="wallet-total-num" id="fin-wallet-total-eur">0</div>
              <div class="wallet-total-hint">EUR + RON ÷ <span id="fin-hint-buy-rate">5.37</span></div>
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-hdr">
          <div class="card-title"><span class="dot dot-gold"></span>Cheltuieli</div>
          <div class="row-gap">
            <span class="sort-badge"><svg width="9" height="9" viewBox="0 0 10 10" fill="none"><path d="M1 2.5h8M2.5 5h5M4 7.5h2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>ieftin → scump</span>
            <button class="fbtn fbtn-blue fbtn-sm fin-sensitive-action" onclick="finOpen('cat')">+ Categorie</button>
          </div>
        </div>
        <div class="card-body">
          <div class="loader"><span class="spinner"></span>Se încarcă...</div>
          <div class="section-sep">📅 Cheltuieli Anuale (o dată/an)</div>
          <div id="fin-annual-list"></div>
          <div class="total-row"><div class="total-mini-card"><div class="total-mini-lbl">Total anual direct</div><div class="total-mini-right"><div class="total-mini-ron" id="fin-annual-total">0 lei</div><div class="total-mini-eur" id="fin-annual-total-eur">≈ 0 €</div></div></div></div>
          <div class="divider"></div>
          <div class="section-sep">🗓 Cheltuieli Lunare</div>
          <div id="fin-monthly-list"></div>
          <div class="total-row"><div class="total-mini-card"><div class="total-mini-lbl">Total lunar direct</div><div class="total-mini-right"><div class="total-mini-ron" id="fin-monthly-total">0 lei</div><div class="total-mini-eur" id="fin-monthly-total-eur">≈ 0 €</div></div></div></div>
          <div class="sum-grid">
            <div class="sum-block"><div class="s-lbl">Media lunară totală</div><div class="s-val" id="fin-sum-monthly-avg">0 lei</div><div class="s-val-eur" id="fin-sum-monthly-avg-eur">≈ 0 €</div></div>
            <div class="sum-block"><div class="s-lbl">Total anual complet</div><div class="s-val" id="fin-sum-annual">0 lei</div><div class="s-val-eur" id="fin-sum-annual-eur">≈ 0 €</div></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ DASHBOARD ══════════ -->
<div class="panel" id="panel-dashboard">
  <div class="dash-hero">
    <div class="hero-eyebrow">Portofoliu personal</div>
    <div class="hero-title" onclick="finShow('mo-export')">BondFlow</div>
    <div class="hero-sub">Obligațiuni de Stat</div>
    <div class="hero-line"></div>
  </div>

  <div class="goal-card" id="goal-card">
    <div class="gttl">
      <div class="gttl-left"><span id="goal-card-ico">🎯</span><span>Obiectiv lunar</span></div>
      <span id="goal-status-badge"></span>
    </div>
    <div class="goal-main-row">
      <div><div class="goal-earned-lbl">CÂȘTIG LUNAR (ACTIV + AȘTEPTARE)</div><div class="gbig" id="g-cur">0 lei</div></div>
      <div class="goal-target-block"><div class="goal-target-lbl">OBIECTIV CU BUFFER</div><div class="goal-target-val" id="g-target">0 lei</div></div>
    </div>
    <div class="barwrap"><div class="barfill" id="g-bar" style="width:0%"></div></div>
    <div class="goal-meta-row">
      <div class="gpct" id="g-pct">0%</div>
      <div class="goal-diff-badge neutral" id="goal-diff-badge">— echilibru</div>
    </div>
    <div class="goal-protection-row">
      <div class="gpr-left">
        <div class="gpr-lbl">🛡️ Protecție buffer (%)</div>
        <div class="gpr-val" id="gpr-val-display">+0% → cheltuieli: 0 lei</div>
      </div>
      <div class="gpr-right">
        <button class="pbtn" onclick="changeProtection(-1)">−</button>
        <input type="number" class="protection-pct-inp" id="protection-pct" value="0" min="0" max="100" oninput="onProtectionInput()">
        <button class="pbtn" onclick="changeProtection(1)">+</button>
      </div>
    </div>
    <div class="field">
      <label>Total bani avuți (lei)</label>
      <input type="number" inputmode="decimal" id="survival-total-funds" placeholder="ex: 250000" oninput="calculateSurvival()">
    </div>
    <div class="survival-box hidden" id="survival-results-box"></div>
  </div>

  <div class="events-panel">
    <div class="coupon-card-new" id="coupon-card-new"></div>
    <div class="maturity-card-new" id="maturity-card-new"></div>
  </div>

  <div class="month-card">
    <div class="mcttl-row"><div class="mcttl">📅 Luna aceasta</div><div class="mcbadge" id="mc-badge">0 plăți</div></div>
    <div class="mc-inner"><div class="mctotal" id="mc-total">0 lei</div><div class="mcsub">de primit în <span id="mc-month">--</span></div></div>
    <div id="mc-breakdown"></div>
  </div>
</div>

<!-- ══════════ BONDS ══════════ -->
<div class="panel" id="panel-bonds">
  <div class="panel-hdr"><div class="panel-hdr-title">Obligațiunile <span>mele</span></div></div>
  <div class="bond-add-wrap" id="bonds-add-btn-wrap">
    <button class="btn btn-gold bond-add-btn" onclick="toggleForm()">+ Adaugă obligațiune</button>
  </div>
  <div class="formwrap" id="formwrap">
    <div class="fttl" id="fttl">Obligațiune nouă</div>
    <input type="hidden" id="eid">
    <div class="field">
      <label>Rata cuponului (%/an)</label>
      <input type="number" inputmode="decimal" id="f-rate" placeholder="ex: 6.85" step="0.01" enterkeyhint="next" oninput="updateAutofillHint()" onkeydown="formEnter(event,'f-rate')">
    </div>
    <div class="field">
      <label>Suma investită (lei)</label>
      <div class="amt-field-wrap">
        <input type="number" inputmode="decimal" id="f-amt" placeholder="ex: 25000" enterkeyhint="next" onkeydown="formEnter(event,'f-amt')">
        <button class="amt-autofill-btn" onclick="autofillAmount()" title="Completează automat suma necesară pentru obiectiv">↙</button>
      </div>
      <div id="autofill-hint"></div>
    </div>
    <div class="row2">
      <div class="field"><label>Data start</label><input type="text" id="f-start" inputmode="decimal" maxlength="10" placeholder="ZZ-LL-AAAA" enterkeyhint="next" oninput="formatDateInput(this)" onkeydown="formEnter(event,'f-start')"></div>
      <div class="field"><label>Maturitate</label><input type="text" id="f-mat" inputmode="decimal" maxlength="10" placeholder="ZZ-LL-AAAA" enterkeyhint="next" oninput="formatDateInput(this)" onkeydown="formEnter(event,'f-mat')"></div>
    </div>
    <div class="field">
      <label>Denumire</label>
      <input type="text" id="f-name" placeholder="ex: FIDELIS 2027" enterkeyhint="done" onkeydown="if(event.key==='Enter'){event.preventDefault();this.blur()}">
    </div>
    <div class="field">
      <label>Interval plată cupon</label>
      <select id="f-freq" onkeydown="formEnter(event,'f-freq')">
        <option value="6">La 6 luni</option><option value="3">La 3 luni</option><option value="12">La 12 luni</option><option value="1">Lunar</option>
      </select>
    </div>
    <div class="row2">
      <button class="btn btn-gold" onclick="saveBond()">Salvează</button>
      <button class="btn btn-out" onclick="cancelForm()">Anulează</button>
    </div>
  </div>
  <div class="search-wrap">
    <input class="search-inp" type="text" id="bond-search" placeholder="Caută obligațiune..." oninput="filterBonds()" autocomplete="off">
    <button class="search-clear" id="search-clear-btn" onclick="$('bond-search').value='';filterBonds()">✕</button>
  </div>
  <div class="search-count hidden" id="search-count"></div>
  <div class="bonds-summary-bar" id="bonds-summary-bar">
    <div class="bsb-ttl">💼 Sumar portofoliu (activ + așteptare)</div>
    <div class="bsb-grid">
      <div><div class="bsb-lbl">Total investit</div><div class="bsb-val gold" id="bsb-total">--</div><div class="bsb-sub" id="bsb-count">-- obligațiuni</div></div>
      <div><div class="bsb-lbl">Câștig lunar total</div><div class="bsb-val green" id="bsb-monthly">--</div><div class="bsb-sub" id="bsb-yearly">-- / an</div></div>
    </div>
  </div>
  <div id="bonds-list"></div>
</div>

<!-- ══════════ PAYMENTS ══════════ -->
<div class="panel" id="panel-payments">
  <div class="panel-hdr"><div class="panel-hdr-title">Plăți <span>viitoare</span></div></div>
  <div id="pay-list"></div>
</div>

  </div>
</div>

<!-- Modale Finanțe (toate generate din JS) -->
<div id="finance-modals"></div>

<button class="fab-refresh" id="fab-refresh" onclick="handleFabRefresh()" title="Actualizează datele" aria-label="Actualizează datele">
  <svg class="fab-svg" viewBox="0 0 22 22" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="9.5"/><path d="M 11 3.5 A 7.5 7.5 0 1 1 4.2 15"/><polygon class="arrow-head" points="4.2,15 1.6,12.2 5.8,12.6"/></svg>
</button>

<div class="nav">
  <div class="nav-it on" onclick="sw('finance',0)"><span class="nav-ico">💎</span><span class="nav-lbl">Finanțe</span></div>
  <div class="nav-it" onclick="sw('dashboard',1)"><span class="nav-ico">🏠</span><span class="nav-lbl">Acasă</span></div>
  <div class="nav-it" onclick="sw('bonds',2)" id="nav-bonds"><span class="nav-ico">📋</span><span class="nav-lbl">Obligațiuni</span></div>
  <div class="nav-it" onclick="sw('payments',3)"><span class="nav-ico">💰</span><span class="nav-lbl">Plăți</span></div>
</div>

<!-- Confirmare comună (obligațiuni + finanțe) -->
<div class="overlay" id="overlay">
  <div class="modal">
    <div class="mttl" id="ov-ttl">Confirmare</div>
    <div class="mmsg" id="ov-msg"></div>
    <div class="mbtns">
      <button class="btn btn-del" id="ov-ok">Șterge</button>
      <button class="btn btn-out" onclick="closeOv()">Anulează</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
'use strict';
const $=id=>document.getElementById(id), $$=s=>document.querySelectorAll(s);

/* ═════ SUPABASE ═════ */
const SB_URL='https://fndjrfieitieqzafhyzz.supabase.co', SB_KEY='sb_publishable_bHDKjiKAVHqW199ICw7i2g_O3olYMAr', USER_KEY='personal-main';
const SB_HEADERS={'Content-Type':'application/json',apikey:SB_KEY,Authorization:'Bearer '+SB_KEY};
async function sbFetch(method,table,query,body,prefer){
  const r=await fetch(`${SB_URL}/rest/v1/${table}?${query}`,{method,headers:prefer?{...SB_HEADERS,Prefer:prefer}:SB_HEADERS,body:body?JSON.stringify(body):undefined});
  if(!r.ok) throw new Error(await r.text());
  return method==='DELETE'||r.json();
}
const sbGet=(t,q='')=>sbFetch('GET',t,q);
const sbUpsert=(t,rows,c='id')=>sbFetch('POST',t,'on_conflict='+c,rows,'resolution=merge-duplicates,return=representation');
const sbDelete=(t,q)=>sbFetch('DELETE',t,q);

/* heartbeat — ține conexiunea caldă cât e aplicația vizibilă */
let _sbTimer=null;
const sbHeartbeat=()=>fetch(`${SB_URL}/rest/v1/bf_preferences?select=user_key&limit=1`,{method:'HEAD',headers:SB_HEADERS}).catch(()=>{});
function setHeartbeat(on){ clearInterval(_sbTimer); _sbTimer=on?(sbHeartbeat(),setInterval(sbHeartbeat,8000)):null; }
document.addEventListener('visibilitychange',()=>setHeartbeat(document.visibilityState==='visible'));

/* ═════ UTILITARE COMUNE ═════ */
const nf=o=>new Intl.NumberFormat('ro-RO',o);
const nf0=nf({maximumFractionDigits:0}), nf1=nf({maximumFractionDigits:1}), nf2=nf({minimumFractionDigits:2,maximumFractionDigits:2});
const n0=v=>nf0.format(+v||0), n1=v=>nf1.format(+v||0), fmt=v=>n0(v)+' lei';
const ymd=s=>s instanceof Date?new Date(s):new Date(s+'T00:00:00');
const fmtD=s=>s?ymd(s).toLocaleDateString('ro-RO',{day:'2-digit',month:'short',year:'numeric'}):'--';
const today0=()=>{ const d=new Date(); d.setHours(0,0,0,0); return d; };
const daysDiff=v=>{ const d=ymd(v); d.setHours(0,0,0,0); return Math.ceil((d-today0())/864e5); };
const pad=n=>String(n).padStart(2,'0');
const monthKey=d=>`${d.getFullYear()}-${pad(d.getMonth()+1)}`;
const monthName=d=>d.toLocaleDateString('ro-RO',{month:'long',year:'numeric'});
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'})[c]);
const flipDate=s=>s?s.split('-').reverse().join('-'):'';   // ZZ-LL-AAAA ⇄ AAAA-LL-ZZ
const obl=n=>`${n} obligațiun${n===1?'e':'i'}`;
const sumBy=(a,f)=>a.reduce((s,x)=>s+f(x),0);
const empty=(ico,txt)=>`<div class="empty"><div class="empty-ico">${ico}</div><p>${txt}</p></div>`;

let _toastTimer=null;
function toast(msg,type=''){
  const t=$('toast'); t.textContent=msg; t.className='toast show '+type;
  clearTimeout(_toastTimer); _toastTimer=setTimeout(()=>t.classList.remove('show'),2800);
}
const finToast=(m,t='ok')=>toast(m,t);

/* confirmare comună pentru orice ștergere */
function ask(title,msg,fn){
  $('ov-ttl').textContent=title; $('ov-msg').textContent=msg;
  $('ov-ok').onclick=()=>{ closeOv(); fn(); };
  $('overlay').classList.add('open');
}
const closeOv=()=>$('overlay').classList.remove('open');

/* ═════ BONDFLOW — stare ═════ */
let bonds=[], baseExpense=0, protectionPct=0, searchQuery='', protSaveTimer=null;
const BIRTH_DATE=new Date(2002,9,27);
const isMatured=b=>ymd(b.mat)<today0(), isNotStarted=b=>ymd(b.start)>today0(), isActive=b=>!isMatured(b)&&!isNotStarted(b);
const monthlyVal=b=>b.amt*b.rate/1200, couponVal=b=>monthlyVal(b)*b.freq;
const activeBonds=()=>bonds.filter(b=>!isMatured(b));
const monthlyGain=()=>sumBy(activeBonds(),monthlyVal), investedTotal=()=>sumBy(activeBonds(),b=>b.amt);
const effectiveGoal=()=>baseExpense>0?baseExpense*(1+protectionPct/100):0;
const goalGap=()=>{ const g=effectiveGoal(); return g>0?Math.max(0,g-monthlyGain()):0; };
const sortedBonds=()=>[...bonds.filter(isMatured),...bonds.filter(isNotStarted),...bonds.filter(isActive)];

/* calendar plăți (memoizat) */
const payCache=new Map();
function getPayDates(b){
  const key=`${b.id}|${b.start}|${b.mat}|${b.freq}`;
  if(payCache.has(key)) return payCache.get(key);
  const s=ymd(b.start), mat=ymd(b.mat), f=+b.freq, dates=[];
  for(let i=1;;i++){
    const tm=s.getMonth()+i*f, y=s.getFullYear()+Math.floor(tm/12), m=tm%12;
    const d=new Date(y,m,Math.min(s.getDate(),new Date(y,m+1,0).getDate()));
    if(d>mat) break;
    dates.push(d);
  }
  if(!dates.length||+dates[dates.length-1]!==+mat) dates.push(mat);
  payCache.set(key,dates);
  return dates;
}
const futurePays=b=>{ const t=today0(); return getPayDates(b).filter(d=>d>=t); };
const nextPay=b=>futurePays(b)[0]||null, paysLeft=b=>futurePays(b).length;

function formatYearsAndAge(y){
  const tm=Math.round(y*12), now=new Date();
  const age=(now.getFullYear()-BIRTH_DATE.getFullYear())*12+now.getMonth()-BIRTH_DATE.getMonth()-(now.getDate()<BIRTH_DATE.getDate()?1:0);
  const ani=Math.floor(tm/12), luni=tm%12, f=age+tm, fy=Math.floor(f/12), fm=f%12;
  const d=[ani&&`${ani} an${ani===1?'':'i'}`,luni&&`${luni} lun${luni===1?'ă':'i'}`].filter(Boolean).join(' și ')||'0 luni';
  return `${d} (până la ${fy} ani${fm?` și ${fm} lun${fm===1?'ă':'i'}`:''})`;
}

/* ═════ BONDFLOW — date ═════ */
async function reloadBonds(){
  const [prefs,rows]=await Promise.all([
    sbGet('bf_preferences',`user_key=eq.${USER_KEY}&select=protection_pct`),
    sbGet('bf_bonds',`user_key=eq.${USER_KEY}&order=created_at.asc`)
  ]);
  if(prefs.length) protectionPct=parseFloat(prefs[0].protection_pct)||protectionPct;
  $('protection-pct').value=protectionPct;
  bonds=rows.map(r=>({id:r.id,name:r.name,start:r.start_date,mat:r.mat_date,amt:parseFloat(r.amount),rate:parseFloat(r.rate),freq:String(r.freq)}));
  syncBonds();
}
function schedPrefs(){
  clearTimeout(protSaveTimer);
  protSaveTimer=setTimeout(()=>sbUpsert('bf_preferences',{user_key:USER_KEY,currency:'RON',survival_total:Math.max(0,parseFloat($('survival-total-funds').value)||0),protection_pct:protectionPct,updated_at:new Date().toISOString()},'user_key').catch(e=>console.error('Prefs save error:',e)),800);
}
/* totalul obligațiunilor → Finanțe, apoi re-randare tot ce depinde de obligațiuni */
function syncBonds(){
  finConst.amount=Math.round(investedTotal());
  finRender();   // include renderDash + calculateSurvival
  renderBonds();
  if($('panel-payments').classList.contains('on')) renderPayments();
}

/* ═════ BONDFLOW — buffer / obiectiv ═════ */
function changeProtection(d){ const i=$('protection-pct'); i.value=Math.max(0,Math.min(100,(parseFloat(i.value)||0)+d)); onProtectionInput(); }
function onProtectionInput(){
  const v=parseFloat($('protection-pct').value);
  protectionPct=v>=0?Math.min(100,v):0;
  renderDash(); updateAutofillHint(); schedPrefs();
}
function updateAutofillHint(){
  const h=$('autofill-hint'), rate=parseFloat($('f-rate').value), gap=goalGap(), on=gap>0&&rate>0;
  h.classList.toggle('on',on);
  if(on) h.textContent=`↙ Completează automat: ${fmt(gap/(rate/1200))} (pentru +${fmt(gap)}/lună la ${rate}%)`;
}
function autofillAmount(){
  const rate=parseFloat($('f-rate').value), gap=goalGap();
  if(effectiveGoal()<=0) return toast('⚠️ Niciun obiectiv disponibil din API');
  if(!(rate>0)) return toast('⚠️ Introdu mai întâi rata cuponului');
  if(gap<=0) return toast('🎉 Obiectivul e deja atins!');
  const need=Math.ceil(gap/(rate/1200));
  $('f-amt').value=need;
  toast(`✅ Sumă completată: ${fmt(need)}`);
}

/* ═════ BONDFLOW — dashboard ═════ */
function renderDash(){
  const monthly=monthlyGain(), goal=effectiveGoal(), diff=monthly-goal;
  updateNavBadge();
  $('gpr-val-display').textContent=`+${protectionPct}% buffer → `+(baseExpense>0?`cheltuieli: ${fmt(baseExpense)}`:'obiectiv din API');
  $('g-cur').textContent=fmt(monthly);
  $('g-target').textContent=goal>0?fmt(goal):'--';
  const pct=goal>0?Math.min(100,monthly/goal*100):0;
  $('g-bar').style.width=pct+'%';
  $('g-pct').textContent=pct.toFixed(0)+'%';
  const [bc,bt]=goal<=0?['neutral','— aștept obiectiv API']:Math.abs(diff)<1?['neutral','= exact pe țintă']:diff>0?['surplus',`+${fmt(diff)} surplus`]:['deficit',`−${fmt(-diff)} deficit`];
  const badge=$('goal-diff-badge'); badge.className='goal-diff-badge '+bc; badge.textContent=bt;
  const st=goal<=0?'':monthly>=baseExpense?'achieved':monthly>0&&monthly/goal<.5?'deficit':'';
  $('goal-card').className='goal-card'+(st?' state-'+st:'');
  $('goal-card-ico').textContent={achieved:'✅',deficit:'⚠️'}[st]||'🎯';
  const s=$('goal-status-badge'); s.textContent={achieved:'OBIECTIV ATINS',deficit:'DEFICIT'}[st]||''; s.className=st?'badge-'+st:'';
  renderCouponCard(); renderMaturityCard(); renderMonthCard(); calculateSurvival();
}

const RING_C=2*Math.PI*30;
const ring=(fill,center)=>`<div class="coupon-ring-wrap"><svg class="coupon-ring-svg" viewBox="0 0 72 72"><circle class="coupon-ring-bg" cx="36" cy="36" r="30"/>${fill}</svg><div class="coupon-ring-center">${center}</div></div>`;
function renderCouponCard(){
  const el=$('coupon-card-new'), head='<div class="coupon-eyebrow"><div class="coupon-ico-tag">🏷️</div><span class="coupon-label-text">Următorul cupon</span></div>';
  const active=bonds.filter(isActive);
  const all=active.map(b=>({bond:b,date:nextPay(b),amt:couponVal(b)})).filter(p=>p.date).sort((a,b)=>a.date-b.date);
  if(!all.length){
    el.innerHTML=`<div class="coupon-main-row">${ring('','<div class="ring-ico">🏷️</div>')}<div class="coupon-content">${head}<div class="event-empty">${active.length?'Nicio plată viitoare.':'Nicio obligațiune activă.'}</div></div></div>`;
    return;
  }
  const t=+all[0].date, same=all.filter(p=>+p.date===t), dys=daysDiff(all[0].date);
  const mat=same.filter(p=>+ymd(p.bond.mat)===t), off=RING_C*Math.max(0,Math.min(1,dys/180));
  el.innerHTML=`<div class="coupon-main-row">${ring(`<circle class="coupon-ring-fill" cx="36" cy="36" r="30" stroke-dasharray="${RING_C}" stroke-dashoffset="${off}"/>`,`<div class="coupon-ring-days">${dys}</div><div class="coupon-ring-lbl">zile</div>`)}
    <div class="coupon-content">${head}
      <div class="coupon-amount">${fmt(sumBy(same,p=>p.amt))}</div>
      <div class="coupon-from">${same.map(p=>esc(p.bond.name)).join(', ')}</div>
      <div class="coupon-date-row"><div class="coupon-date-dot"></div><span class="coupon-date-txt">${fmtD(all[0].date)}</span></div>
    </div></div>`+(mat.length?`<div class="coupon-mat-strip"><span class="coupon-mat-strip-ico">🔔</span><span class="coupon-mat-strip-label">Maturitate inclusă</span><span class="coupon-mat-strip-return"><span class="coupon-mat-strip-return-ico">↩</span>${fmt(sumBy(mat,p=>p.bond.amt))}</span></div>`:'');
}
function renderMaturityCard(){
  const el=$('maturity-card-new'), active=bonds.filter(isActive), exp=bonds.filter(isMatured).length;
  const badge=exp?`<div class="mat-expired-wrap"><div class="mat-expired-badge"><span>⚠️</span><span>${exp} expirate</span></div></div>`:'';
  if(!active.length){
    el.innerHTML=`${badge}<div class="mat-icon-block"><div class="mat-icon-inner">⏳</div></div><div class="mat-info"><div class="mat-eyebrow">Prima la maturitate</div><div class="mat-bond-name none">${exp?'Obligațiunile au expirat':'Nicio obligațiune activă'}</div></div>`;
    return;
  }
  const f=active.reduce((a,b)=>b.mat<a.mat?b:a), dys=daysDiff(f.mat);
  const [color,bg,border,tick]=dys>180?['rgba(236,232,222,.5)','rgba(255,255,255,.04)','rgba(255,255,255,.08)','rgba(236,232,222,.35)']
    :dys>60?['var(--gold-l)','rgba(201,168,76,.08)','rgba(201,168,76,.2)','var(--gold)']
    :['rgba(224,112,112,.9)','rgba(224,112,112,.12)','rgba(224,112,112,.22)','var(--red)'];
  el.innerHTML=`${badge}
    <div class="mat-icon-block" style="background:${bg};border-color:${border}"><div class="mat-icon-inner">⏳</div></div>
    <div class="mat-days-block" style="border-color:${border};color:${color}"><div class="mat-days-num">${dys}</div><div class="mat-days-lbl" style="opacity:.55">ZILE</div></div>
    <div class="mat-info">
      <div class="mat-eyebrow">Prima la maturitate</div>
      <div class="mat-bond-name">${esc(f.name)}</div>
      <div class="mat-bond-meta">${fmt(f.amt)} · ${f.rate}%/an</div>
      <div class="mat-date-line"><div class="mat-date-tick" style="background:${tick}"></div><span class="mat-date-text" style="color:${color}">${fmtD(f.mat)}</span></div>
    </div>`;
}
function renderMonthCard(){
  const now=new Date(), mk=monthKey(now), t=today0(), pays=[];
  bonds.forEach(b=>getPayDates(b).forEach(d=>{ if(monthKey(d)===mk) pays.push({name:b.name,date:d,amt:couponVal(b)}); }));
  pays.sort((a,b)=>a.date-b.date);
  $('mc-badge').textContent=pays.length+' plăți';
  $('mc-total').textContent=fmt(sumBy(pays,p=>p.amt));
  $('mc-month').textContent=monthName(now);
  $('mc-breakdown').innerHTML=pays.length
    ?`<div class="mc-list">${pays.map(p=>`<div class="mc-pay-row"><div class="mc-pay-left"><div class="mc-status-circle ${p.date<t?'paid':'pending'}"></div><div><div class="mc-pay-name">${esc(p.name)}</div><div class="mc-pay-date">${fmtD(p.date)}</div></div></div><div class="mc-pay-amt">${fmt(p.amt)}</div></div>`).join('<div class="mc-pay-divider"></div>')}</div>`
    :'<div class="mc-note">Nicio plată în această lună.</div>';
}
function updateNavBadge(){
  const nav=$('nav-bonds'), exp=bonds.filter(isMatured).length, pend=bonds.filter(isNotStarted).length;
  nav.querySelector('.nav-badge')?.remove();
  let cls='', txt='';
  if(exp){ cls='red'; txt=exp; }
  else if(pend){ cls='blue'; txt=pend; }
  else{ const n=bonds.filter(isActive).map(b=>b.mat).sort()[0], d=n&&daysDiff(n); if(d>0&&d<=365){ cls='gold'; txt=d+'d'; } }
  if(cls) nav.insertAdjacentHTML('beforeend',`<span class="nav-badge ${cls}">${txt}</span>`);
}

/* ═════ BONDFLOW — supraviețuire ═════ */
function calculateSurvival(){
  const total=Math.max(0,parseFloat($('survival-total-funds').value)||0), spent=baseExpense, box=$('survival-results-box');
  box.classList.toggle('hidden',!total||spent<=0);
  if(!total||spent<=0) return;
  const inv=investedTotal(), gain=monthlyGain(), cash=total-inv;
  let pace='∞ Nemărginit (Câștigul acoperă cheltuielile!)', phases='';
  if(gain<spent){
    const loss=spent-gain, y1=cash>0?cash/(loss*12):0, y2=inv/(spent*12);
    pace=formatYearsAndAge(y1+y2)+' total';
    phases=`<div class="sv-phases">
      <div class="sv-phase g">📦 <b>Faza 1</b> — cash neinvestit (${n0(cash)} lei) acoperă deficitul de ${n0(loss)} lei/lună cât timp obligațiunile rulează:<br><b class="v-g">${cash>0?formatYearsAndAge(y1):'0 luni'}</b></div>
      <div class="sv-phase b">💼 <b>Faza 2</b> — capitalul din obligațiuni (${n0(inv)} lei) folosit ca bani normali la ${n0(spent)} lei/lună:<br><b class="v-b">+${formatYearsAndAge(y2)}</b></div>
    </div>`;
  }
  const note=(c,txt)=>`<div class="sv-note-wrap"><div class="sv-note ${c}">${txt}</div></div>`;
  const lbl=txt=>`<div class="sv-sep"></div><div class="survival-item no-val"><div class="survival-lbl">${txt}</div></div>`;
  box.innerHTML=`<div class="survival-item"><div class="survival-lbl">⏱️ Durată supraviețuire în ritmul actual (cu câștiguri din obligațiuni):</div><div class="survival-val">${pace}</div></div>${phases}`
    +lbl('🛡️ Dacă pierzi totalul investit în obligațiuni, restul banilor cash îți ajung:')
    +note('r',cash<=0
      ?`🛡️ Tot capitalul tău (${n0(total)} lei) e mai mic sau egal cu suma investită în obligațiuni (${n0(inv)} lei).<br><b class="v-r">0 ani (toți banii tăi sunt investiți)</b>`
      :`📌 Cash rămas (${n0(total)} lei total − ${n0(inv)} lei investiți = ${n0(cash)} lei) împărțit la cheltuielile lunare de ${n0(spent)} lei/lună: <b class="v-y">${formatYearsAndAge(cash/(spent*12))}</b>`)
    +lbl('💸 Fără investiții, trăind doar din tot capitalul tău brut, banii îți ajung:')
    +note('y',`📌 Tot capitalul tău (${n0(total)} lei) împărțit la cheltuielile lunare de ${n0(spent)} lei/lună, fără niciun câștig din dobânzi:<br><b class="v-y">${formatYearsAndAge(total/(spent*12))}</b>`);
  schedPrefs();
}

/* ═════ BONDFLOW — listă obligațiuni ═════ */
function renderBonds(){
  const act=activeBonds(), m=monthlyGain();
  $('bonds-summary-bar').style.display=act.length?'':'none';
  if(act.length){
    $('bsb-total').textContent=fmt(investedTotal());
    $('bsb-count').textContent=obl(act.length);
    $('bsb-monthly').textContent=fmt(m);
    $('bsb-yearly').textContent=fmt(m*12)+' / an';
  }
  renderBondsList();
}
function filterBonds(){
  searchQuery=$('bond-search').value.trim().toLowerCase();
  const h=!!searchQuery;
  $('search-clear-btn').classList.toggle('vis',h);
  ['bonds-add-btn-wrap','bonds-summary-bar'].forEach(id=>$(id).classList.toggle('search-hidden',h));
  renderBondsList();
}
function renderBondsList(){
  const el=$('bonds-list'), cnt=$('search-count');
  cnt.classList.toggle('hidden',!searchQuery||!bonds.length);
  if(!bonds.length){ el.innerHTML=empty('📄','Nicio obligațiune adăugată.<br>Apasă butonul de mai sus.'); return; }
  const list=sortedBonds().filter(b=>b.name.toLowerCase().includes(searchQuery));
  if(searchQuery) cnt.textContent=list.length?`${list.length} din ${bonds.length} obligațiun${list.length===1?'e':'i'}`:`Niciun rezultat pentru "${searchQuery}"`;
  el.innerHTML=list.length?list.map(b=>bondCard(b,bonds.indexOf(b))).join(''):empty('🔍','Nicio obligațiune găsită.<br>Încearcă alt termen de căutare.');
}
function bondCard(b,ri){
  const mat=isMatured(b), fut=isNotStarted(b), next=!mat&&!fut&&nextPay(b), cv=couponVal(b), left=paysLeft(b);
  const cell=(l,v,c='')=>`<div><div class="bclbl">${l}</div><div class="bcval ${c}">${v}</div></div>`;
  return `<div class="bc ${mat?'mat':fut?'fut':''}">
    ${mat?'<div class="mat-banner">🔔 Obligațiunea a ajuns la maturitate — o poți șterge.</div>':fut?`<div class="fut-banner">⏳ Nu a început încă — start: ${fmtD(b.start)}</div>`:''}
    <div class="bchd"><div class="bcname">${esc(b.name)}</div><div class="bc-rate-box"><div class="bcrv">${b.rate}%</div><div class="bcrl">cupon/an</div></div></div>
    <div class="bcgrid">${cell('Sumă investită',fmt(b.amt),'g')}${cell('Câștig/lună',fmt(monthlyVal(b)),'grn')}${cell('Valoare cupon',fmt(cv),'blu')}${cell('Interval',b.freq==='1'?'Lunar':'La '+b.freq+' luni')}${cell('Plăți rămase',left)}${cell('Total rămas',fmt(left*cv),'g')}${cell('Primit până acum',fmt((getPayDates(b).length-left)*cv),'grn')}${cell('Maturitate',fmtD(b.mat))}</div>
    <div class="divider-line"></div>
    ${next?`<div class="bcnext"><div><div class="bcnl">Următoarea plată</div><div>${fmtD(next)}</div></div><div class="tr"><div class="bcndays">${daysDiff(next)}</div><div class="bcndl">zile rămase</div></div></div>`:''}
    <div class="bcact"><button class="btn-edt" onclick="editBond(${ri})">✏️ Editează</button><button class="btn-del" onclick="confirmDel(${ri})">🗑️ Șterge</button></div>
  </div>`;
}

/* ═════ BONDFLOW — plăți viitoare ═════ */
function renderPayments(){
  const el=$('pay-list'), rows=[], byMonth=new Map();
  bonds.forEach(b=>{
    const ds=getPayDates(b), last=ds[ds.length-1], v=couponVal(b);
    futurePays(b).forEach(d=>rows.push({date:d,bond:b,amt:v,isMat:d===last}));
  });
  if(!rows.length){ el.innerHTML=empty('📅','Nicio plată viitoare.<br>Adaugă obligațiuni mai întâi.'); return; }
  rows.sort((a,b)=>a.date-b.date).forEach(p=>{
    const mk=monthKey(p.date), dk=mk+'-'+pad(p.date.getDate());
    if(!byMonth.has(mk)) byMonth.set(mk,{date:p.date,days:new Map(),coupon:0,returned:0,names:new Set(),count:0});
    const m=byMonth.get(mk);
    if(!m.days.has(dk)) m.days.set(dk,[]);
    m.days.get(dk).push(p);
    m.coupon+=p.amt; m.count++; m.names.add(p.bond.name);
    if(p.isMat) m.returned+=p.bond.amt;
  });
  const cur=monthKey(new Date());
  el.innerHTML=[...byMonth].map(([mk,m])=>{
    const nm=monthName(m.date);
    const body=[...m.days].map(([dk,items])=>{
      const dys=daysDiff(dk);
      let h=items.map((it,i)=>{
        const dp=i?`<div class="pay-date" style="visibility:hidden">${fmtD(dk)}</div>`:`<div class="pay-date">${fmtD(dk)}</div><div class="pay-days">în ${dys} ${dys===1?'zi':'zile'}</div>`;
        return it.isMat
          ?`<div class="pay-row pay-row-mat"><div>${dp}<div class="pay-bond">${esc(it.bond.name)} <span class="mat-badge">maturitate</span></div><div class="pay-returned-pill"><span>↩</span>${fmt(it.bond.amt)} capital înapoiat</div></div><div class="tr"><div class="pay-amt pay-amt-mat">${fmt(it.amt)}</div><div class="pay-final">CUPON FINAL</div></div></div>`
          :`<div class="pay-row"><div>${dp}<div class="pay-bond">${esc(it.bond.name)}</div></div><div class="tr"><div class="pay-amt">${fmt(it.amt)}</div></div></div>`;
      }).join('');
      if(items.length>1){
        const ret=sumBy(items,i=>i.isMat?i.bond.amt:0);
        h+=`<div class="pay-dtotal"><div class="pay-dtl">Total ${fmtD(dk)}</div><div class="row-gap"><div class="pay-dtv">${fmt(sumBy(items,i=>i.amt))}</div>${ret?`<span class="pay-dret">+ ↩ ${fmt(ret)}</span>`:''}</div></div>`;
      }
      return h;
    }).join('');
    return `<div class="pay-month-card">
      <div class="pay-month-header">
        <div>
          <div class="pay-month-name">${mk===cur?'📅 ':''}${nm.charAt(0).toUpperCase()+nm.slice(1)}</div>
          <div class="pay-month-meta"><span class="pay-month-badge">💰 ${m.count} plăt${m.count===1?'ă':'i'}</span><span class="pay-month-badge gold">📋 ${obl(m.names.size)}</span></div>
        </div>
        <div class="pay-month-totals-block">
          <div class="pay-month-total">${fmt(m.coupon)}</div><div class="pay-month-total-lbl">CÂȘTIG CUPOANE</div>
          ${m.returned>0?`<div class="pay-month-returned"><span>↩</span><span class="pay-month-returned-amt">${fmt(m.returned)}</span></div><div class="pay-month-returned-lbl">capital înapoiat</div>`:''}
        </div>
      </div>
      <div class="pay-month-body">${body}</div>
    </div>`;
  }).join('');
}

/* ═════ BONDFLOW — formular ═════ */
const FORM_ORDER=['f-rate','f-amt','f-start','f-mat','f-name','f-freq'];
function formEnter(e,cur){
  if(e.key!=='Enter') return;
  e.preventDefault();
  const ci=FORM_ORDER.indexOf(cur);
  const firstEmpty=[...FORM_ORDER.slice(ci+1),...FORM_ORDER.slice(0,ci)].find(id=>!String($(id).value).trim());
  if(firstEmpty) $(firstEmpty).focus();
  else if(ci+1<FORM_ORDER.length) $(FORM_ORDER[ci+1]).focus();
  else saveBond();
}
function openForm(title){
  $('fttl').textContent=title;
  $('formwrap').classList.add('open');
  updateAutofillHint();
  setTimeout(()=>$('formwrap').scrollIntoView({behavior:'smooth',block:'start'}),60);
}
function toggleForm(){
  if($('formwrap').classList.contains('open')) return cancelForm();
  clearForm(); openForm('Obligațiune nouă');
  setTimeout(()=>$('f-rate').focus(),180);
}
function cancelForm(){ $('formwrap').classList.remove('open'); clearForm(); }
function clearForm(){
  ['f-name','f-start','f-mat','f-amt','f-rate','eid'].forEach(id=>$(id).value='');
  $('f-freq').value='6';
  $('autofill-hint').classList.remove('on');
}
function formatDateInput(input){
  const raw=input.value.replace(/\D/g,'').slice(0,8);
  const clamp=(s,max)=>s.length===2?pad(Math.min(max,Math.max(1,+s))):s;
  input.value=clamp(raw.slice(0,2),31)+(raw.length>2?'-'+clamp(raw.slice(2,4),12):'')+(raw.length>4?'-'+raw.slice(4,8):'');
}
async function saveBond(){
  const name=$('f-name').value.trim(), start=flipDate($('f-start').value.trim()), mat=flipDate($('f-mat').value.trim());
  const amt=parseFloat($('f-amt').value), rate=parseFloat($('f-rate').value), freq=$('f-freq').value, eid=$('eid').value;
  const fail=(id,msg)=>{ if(id) $(id).focus(); toast('⚠️ '+msg); };
  if(!rate) return fail(null,'Completează rata cuponului');
  if(!name) return fail('f-name','Completează denumirea');
  if(start.length!==10) return fail('f-start','Completează data de start (ZZ-LL-AAAA)');
  if(mat.length!==10) return fail('f-mat','Completează maturitatea (ZZ-LL-AAAA)');
  if(isNaN(amt)) return fail('f-amt','Completează suma investită');
  if(mat<=start) return fail('f-mat','Maturitatea trebuie să fie după data de start');
  const bond={id:eid||Date.now().toString(),name,start,mat,amt,rate,freq};
  const idx=bonds.findIndex(b=>String(b.id)===eid);
  if(!eid) bonds.push(bond); else if(idx>-1) bonds[idx]=bond;
  cancelForm(); syncBonds();
  try{ await sbUpsert('bf_bonds',{id:bond.id,user_key:USER_KEY,name,start_date:start,mat_date:mat,amount:amt,rate,freq:+freq,updated_at:new Date().toISOString()}); }
  catch(e){ console.error('Bond save error:',e); toast('⚠️ Eroare la salvare'); }
}
function editBond(i){
  const b=bonds[i];
  [['eid',b.id],['f-rate',b.rate],['f-name',b.name],['f-start',flipDate(b.start)],['f-mat',flipDate(b.mat)],['f-amt',b.amt],['f-freq',b.freq]].forEach(([k,v])=>$(k).value=v);
  openForm('Editează obligațiunea');
}
function confirmDel(i){
  const b=bonds[i];
  ask('Șterge obligațiunea',`Sigur vrei să ștergi "${b.name}"?`,async()=>{
    try{ await sbDelete('bf_bonds',`id=eq.${b.id}&user_key=eq.${USER_KEY}`); }
    catch(e){ console.error('Bond delete error:',e); }
    bonds.splice(bonds.indexOf(b),1);
    syncBonds(); toast('🗑️ Obligațiune ștearsă');
  });
}

/* ═════ NAVIGAȚIE, LOCK, EXPORT ═════ */
function sw(tab,idx){
  $$('.panel').forEach(p=>p.classList.toggle('on',p.id==='panel-'+tab));
  $$('.nav-it').forEach((n,i)=>n.classList.toggle('on',i===idx));
  $('scroll-area').scrollTop=0;
  ({payments:renderPayments,dashboard:renderDash,bonds:renderBonds})[tab]?.();
}
const LOCK_PIN='4579';
function checkLockPin(){
  if($('lock-pin').value===LOCK_PIN){ sessionStorage.setItem('bf_unlocked','1'); $('lock-screen').classList.add('hidden'); }
  else{ $('lock-error').textContent='PIN greșit'; $('lock-pin').value=''; }
}
function csvEscape(v){
  if(v==null) return '';
  const s=typeof v==='object'?JSON.stringify(v):String(v);
  return /[",\n]/.test(s)?'"'+s.replace(/"/g,'""')+'"':s;
}
async function exportTableCSV(table){
  try{
    const rows=await sbGet(table,'select=*');
    if(!rows||!rows.length) return toast('⚠️ Tabelul '+table+' este gol');
    const cols=Object.keys(rows[0]);
    const csv=[cols.join(','),...rows.map(r=>cols.map(c=>csvEscape(r[c])).join(','))].join('\n');
    const a=document.createElement('a');
    a.href=URL.createObjectURL(new Blob(['\ufeff'+csv],{type:'text/csv;charset=utf-8;'}));
    a.download=`${table}_${new Date().toISOString().slice(0,10)}.csv`;
    document.body.appendChild(a); a.click(); a.remove();
    URL.revokeObjectURL(a.href);
    toast('✅ '+table+'.csv descărcat');
  }catch(e){ console.error('Export error:',e); toast('⚠️ Eroare la export'); }
}

/* ═════ FAB REFRESH ═════ */
const fabEl=$('fab-refresh');
let fabScrollTimer=null;
$('scroll-area').addEventListener('scroll',()=>{
  fabEl.classList.add('fab-hidden');
  clearTimeout(fabScrollTimer);
  fabScrollTimer=setTimeout(()=>fabEl.classList.remove('fab-hidden'),800);
},{passive:true});
async function handleFabRefresh(){
  if(fabEl.classList.contains('loading')) return;
  fabEl.classList.add('spinning','loading');
  try{
    if($('panel-finance').classList.contains('on')) await finRefreshAll();
    else{ await reloadBonds(); await finLoadAll(); }
    toast('✅ Date actualizate');
  }catch(e){ console.error('Refresh error:',e); toast('⚠️ Eroare la actualizare'); }
  setTimeout(()=>fabEl.classList.remove('spinning','loading'),700);
}

/* ═════ FINANȚE — stare & utilitare ═════ */
const finState={wallet:[],categories:[]}, finConst={amount:0}, finModalCurrencyMode={};
const RATES={sell:5.17,buy:5.37};
let finIsLoading=false, finOpenSubs=new Set(), _finCatTimer=null, _finEurTimer=null;
const finGenId=()=>Date.now()*1000+Math.floor(Math.random()*1000);
const finRate=k=>parseFloat($('eur-rate-'+k).value)||RATES[k];
const finFmtEurSell=r=>'≈ '+n1(r/finRate('sell'))+' €';
const finCurr=e=>e.currency||e.originalCurrency||'ron';
const finNative=e=>e.nativeAmount!==undefined?e.nativeAmount:(e.amount||0);
const finRon=e=>finCurr(e)==='eur'?finNative(e)*finRate('buy'):finNative(e);       // cheltuieli: EUR la curs cumpărare
const finTotal=c=>c.subcats&&c.subcats.length?sumBy(c.subcats,finRon):finRon(c);
const finSortAsc=a=>[...a].sort((x,y)=>finTotal(x)-finTotal(y));
const finFindCat=id=>finState.categories.find(c=>String(c.id)===String(id));
const finShow=id=>$(id).classList.add('open'), finHide=id=>$(id).classList.remove('open');
const chip=(c,x='')=>`<span class="curr-chip ${c}${x}">${c.toUpperCase()}</span>`;
const finBtn=(cls,fn,ico)=>`<button class="fbtn fbtn-${cls} fbtn-sm fbtn-icon" onclick="${fn}">${ico}</button>`;
const finActs=(a,extra='')=>`<div class="row-actions fin-sensitive-action">${extra}${finBtn('ghost',`finOpen(${a})`,'✏️')}${finBtn('danger',`finDel(${a})`,'🗑')}</div>`;
const finEurLine=(e,cls)=>finCurr(e)==='eur'?`<span class="${cls}">= ${n1(finNative(e))} €</span>`:'';

/* ═════ FINANȚE — UI generat (cursuri + modale) ═════ */
const rateCard=(k,lbl,desc)=>`<div class="rate-card ${k}">
  <div class="rate-label-block"><span class="rate-type-badge">${lbl}</span><span class="rate-desc">${desc}</span></div>
  <div class="rate-pairs">
    <div class="rate-pair-seg"><span class="rate-pair-lbl">1 EUR</span><span class="rate-pair-val">=</span></div><div class="rate-divider-v"></div>
    <div class="rate-input-seg"><span class="rate-pair-lbl">Curs<br>${lbl}</span><input type="number" id="eur-rate-${k}" value="${RATES[k]}" inputmode="decimal" min="0" step="0.01" oninput="finOnEurRateChange()"></div><div class="rate-divider-v"></div>
    <div class="rate-pair-seg"><span class="rate-pair-lbl">Monedă</span><span class="rate-pair-val dim">RON</span></div>
  </div></div>`;
const fModal=(id,title,body,acts)=>`<div class="foverlay fin-scope" id="${id}"><div class="fmodal"><div class="fmodal-handle"></div><div class="fmodal-title">${title}</div>${body}<div class="fmodal-actions">${acts}</div></div></div>`;
const FIN_MODALS={
  w:  {t:['💰 Sursă / Cont','✏️ Editează Sursă'],lbl:'Etichetă',ph:'ex: 👝 Revolut',del:'această sursă',rate:1},
  cat:{t:['📂 Categorie Cheltuieli','✏️ Editează Categorie'],lbl:'Nume categorie',ph:'ex: 🏠 Chirie',del:'această categorie',type:1},
  sub:{t:['➕ Subcategorie','✏️ Editează Subcategorie'],lbl:'Nume',ph:'ex: 📶 SIM 1',del:'această subcategorie'}
};
const FIN_P=Object.keys(FIN_MODALS);
function finModalHTML(p){
  const m=FIN_MODALS[p];
  const amount=`<div>
    <div class="amount-field-top"><div class="field-label">Sumă</div>
      <div class="currency-toggle">${['ron','eur'].map(c=>`<button class="curr-btn ${c}" id="${p}-curr-${c}" onclick="finSetCurrencyMode('${p}','${c}')">${c.toUpperCase()}</button>`).join('')}</div>
    </div>
    <div class="input-with-badge"><input type="number" id="${p}-amount" inputmode="decimal" step="0.01" oninput="finUpdateHints('${p}')"><span class="input-curr-badge" id="${p}-curr-badge"></span></div>
    <div class="input-converted-hint" id="${p}-converted-hint"></div>
    ${m.rate?`<div class="rate-info-box" id="${p}-rate-info"><span class="rate-info-icon">ℹ️</span><span class="rate-info-text"></span></div>`:''}
  </div>`;
  const type=m.type?`<div><div class="field-label">Tip</div><select id="${p}-type"><option value="monthly">Lunară 🗓</option><option value="annual">Anuală 📅</option></select></div>`:'';
  return fModal('mo-'+p,'',`<input type="hidden" id="${p}-id"><input type="hidden" id="${p}-parent">
    <div class="fmodal-fields">
      <div><div class="field-label">${m.lbl}</div><input type="text" id="${p}-label" placeholder="${m.ph}"></div>
      ${type?`<div class="flex-row">${amount}${type}</div>`:amount}
    </div>`,
    `<button class="fbtn fbtn-ghost" onclick="finHide('mo-${p}')">Anulează</button><button class="fbtn fbtn-blue" id="${p}-save" onclick="finSave('${p}')">Adaugă</button>`);
}
function buildFinanceUI(){
  $('fin-rates').innerHTML=rateCard('sell','Vânzare','Portofel<br>EUR → LEI')+rateCard('buy','Cumpărare','Cheltuieli<br>LEI → EUR');
  $('finance-modals').innerHTML=fModal('mo-export','📦 Descarcă Backup (CSV)',
      `<div class="fmodal-fields">${['bf_bonds','bf_preferences','fd_settings'].map(t=>`<button class="fbtn fbtn-blue fbtn-block" onclick="exportTableCSV('${t}')">⬇️ ${t}.csv</button>`).join('')}</div>`,
      `<button class="fbtn fbtn-ghost fbtn-block" onclick="finHide('mo-export')">Închide</button>`)
    +FIN_P.map(finModalHTML).join('');
  $$('.foverlay').forEach(el=>el.addEventListener('click',e=>{ if(e.target===el) el.classList.remove('open'); }));
}
function finSetCurrencyMode(p,mode){
  const eur=mode==='eur', badge=$(p+'-curr-badge'), inp=$(p+'-amount');
  finModalCurrencyMode[p]=mode;
  $(p+'-curr-ron').classList.toggle('on',!eur);
  $(p+'-curr-eur').classList.toggle('on',eur);
  badge.textContent=eur?'€':'LEI'; badge.className='input-curr-badge '+mode;
  inp.className=eur?'eur-mode':''; inp.placeholder=eur?'ex: 150':'ex: 750';
  finUpdateHints(p);
}
/* hint conversie + caseta de info curs (un singur apel) */
function finUpdateHints(p){
  const eur=finModalCurrencyMode[p]==='eur', v=parseFloat($(p+'-amount').value), s=finRate('sell'), b=finRate('buy'), r=eur&&p==='w'?s:b;   // portofel EUR → vânzare; restul → cumpărare
  const h=$(p+'-converted-hint');
  h.textContent=v?(eur?`${nf0.format(v)} € × ${nf2.format(r)} = ${nf0.format(v*r)} lei`:`${nf0.format(v)} lei ÷ ${nf2.format(r)} = ${nf2.format(v/r)} €`):'';
  h.className='input-converted-hint'+(v?' has-val '+(eur?'eur':'ron'):'');
  const box=$(p+'-rate-info');
  if(!box) return;
  box.className='rate-info-box on '+(eur?'eur':'ron');
  box.lastElementChild.innerHTML=eur
    ?`Convertire EUR → LEI la curs <span class="rate-info-val">vânzare ${s}</span><span class="rate-info-formula">1 EUR × ${s} = ${s} lei</span>`
    :`Echivalent EUR la curs <span class="rate-info-val">cumpărare ${b}</span><span class="rate-info-formula">suma ÷ ${b} = € afișat</span>`;
}

/* ═════ FINANȚE — CRUD generic (w = sursă, cat = categorie, sub = subcategorie) ═════ */
function finList(p,parent){
  if(p==='w') return finState.wallet;
  if(p==='cat') return finState.categories;
  const c=finFindCat(parent);
  return c?(c.subcats||=[]):[];
}
function finOpen(p,id='',parent=''){
  const m=FIN_MODALS[p], e=id?finList(p,parent).find(x=>String(x.id)===String(id)):null;
  if(id&&!e) return;
  $(p+'-id').value=id; $(p+'-parent').value=parent;
  $('mo-'+p).querySelector('.fmodal-title').textContent=m.t[e?1:0];
  $(p+'-save').textContent=e?'Salvează':'Adaugă';
  $(p+'-label').value=e?e.label:'';
  if(e&&m.type) $(p+'-type').value=e.type;
  $(p+'-amount').value=e?finNative(e):'';
  finSetCurrencyMode(p,e?finCurr(e):'ron');
  finShow('mo-'+p);
}
async function finSave(p){
  const id=$(p+'-id').value, parent=$(p+'-parent').value, label=$(p+'-label').value.trim(), list=finList(p,parent);
  let e=id&&list.find(x=>String(x.id)===id);
  if(id&&!e) return;
  if(!e){
    if(!label||(p==='sub'&&!finFindCat(parent))) return;
    e={id:finGenId(),label};
    if(p==='cat') e.subcats=[];
    list.push(e);
  }
  Object.assign(e,{label:label||e.label,currency:finModalCurrencyMode[p]||'ron',nativeAmount:parseFloat($(p+'-amount').value)||0});
  delete e.amount; delete e.originalCurrency; delete e.originalAmount;
  if(FIN_MODALS[p].type) e.type=$(p+'-type').value;
  finHide('mo-'+p); finRender();
  finToast(id?'✅ Actualizat':'✅ Adăugat');
  if(p==='w') await finSaveWallet();
  else{ finScheduleCatSave(); finScrollTo(p==='cat'?e.id:parent,p==='sub'&&e.id); }
}
function finDel(p,id,parent){
  ask('Confirmare',`Sigur vrei să ștergi ${FIN_MODALS[p].del}?`,()=>{
    const list=finList(p,parent), i=list.findIndex(x=>String(x.id)===String(id));
    if(i<0) return;
    list.splice(i,1);
    finRender(); finToast('🗑 Șters');
    p==='w'?finSaveWallet():finScheduleCatSave();
  });
}
function finScrollTo(catId,subId){
  if(subId){ $('fin-subcats-'+catId)?.classList.add('open'); $('fin-arrow-badge-'+catId)?.classList.add('open'); }
  setTimeout(()=>(subId?document.querySelector(`[data-fin-sub-id="${subId}"]`):$('fin-cat-item-'+catId))?.scrollIntoView({behavior:'smooth',block:'center'}),80);
}
function finToggleSubMenu(id){
  const open=$('fin-subcats-'+id).classList.toggle('open');
  $('fin-arrow-badge-'+id)?.classList.toggle('open',open);
}

/* ═════ FINANȚE — încărcare / salvare ═════ */
const finPut=(key,val,err)=>sbUpsert('fd_settings',[{key,value:JSON.stringify(val)}],'key').catch(()=>finToast(err,'err'));
const finSaveWallet=()=>finPut('wallet_ron_data',finState.wallet,'Eroare salvare portofel');
const finSaveCats=()=>finPut('categories_ron_data',finState.categories,'Eroare salvare cheltuieli');
function finSaveRates(){
  const s=String(finRate('sell')), b=String(finRate('buy'));
  return finPut('salary_ron_data',{salary:'0',eur_rate_sell:s,eur_rate_buy:b,eur_rate:s},'Eroare salvare cursuri');
}
function finScheduleCatSave(){ clearTimeout(_finCatTimer); _finCatTimer=setTimeout(finSaveCats,800); }
async function finLoadAll(){
  if(finIsLoading) return;
  finIsLoading=true;
  $$('.loader').forEach(l=>l.classList.add('show'));
  try{
    const rows=await sbGet('fd_settings','key=in.(wallet_ron_data,salary_ron_data,categories_ron_data)');
    const get=k=>{ const r=rows.find(x=>x.key===k); return r&&r.value?JSON.parse(r.value):null; };
    const w=get('wallet_ron_data'), s=get('salary_ron_data'), c=get('categories_ron_data');
    if(Array.isArray(w)) finState.wallet=w.filter(x=>!x.isConstant);
    if(Array.isArray(c)) finState.categories=c;
    if(s){
      const v={sell:parseFloat(s.eur_rate_sell||s.eur_rate),buy:parseFloat(s.eur_rate_buy)};
      for(const k in v) if(v[k]>0) $('eur-rate-'+k).value=v[k];
    }
  }catch(e){ finToast('Eroare la încărcare: '+e.message,'err'); }
  finally{ $$('.loader').forEach(l=>l.classList.remove('show')); finIsLoading=false; }
  finRender();
}
async function finRefreshAll(){
  if(finIsLoading) return finToast('⏳ Se încarcă deja...');
  if(finState.categories.length) await finSaveCats();
  if(finState.wallet.length) await finSaveWallet();
  await finLoadAll();
}

/* ═════ FINANȚE — blocare, curs ═════ */
function finHandleLockClick(){
  const on=document.body.classList.toggle('fin-unlocked'), lb=$('fin-global-lock-btn');
  lb.classList.toggle('unlocked',on);
  lb.textContent=on?'Deblocat':'Blocat';
  finToast(on?'🔓 Acces deblocat cu succes':'🔒 Aplicația a fost blocată');
}
function finOnEurRateChange(){
  finRender();
  FIN_P.forEach(p=>finUpdateHints(p));
  clearTimeout(_finEurTimer);
  _finEurTimer=setTimeout(async()=>{
    await finSaveRates();
    const i=$('fin-rate-save-indicator');
    i.classList.add('show'); setTimeout(()=>i.classList.remove('show'),2000);
  },700);
}

/* ═════ FINANȚE — randare ═════ */
function finRender(){ finRenderWallet(); finRenderExpenses(); finRecalcAll(); }
function finRenderWallet(){
  const sell=finRate('sell'), buy=finRate('buy');
  const row=(label,curr,main,sub,act='')=>`<div class="wallet-const-row">
    <div class="wallet-const-label">${label}${chip(curr,' after-label')}</div>
    <div class="tr ws-val-col${act?' has-act':''}"><span class="wallet-const-val">${main}</span><div class="ws-sub">${sub}</div></div>${act}</div>`;
  const ron=v=>[fmt(v),n1(v/buy)+' EUR × '+buy];
  $('fin-wallet-list').innerHTML=row('<span>🏛</span><span>Obligațiuni</span>','ron',...ron(finConst.amount))
    +finState.wallet.map(w=>{
      const n=finNative(w), eur=finCurr(w)==='eur';
      return row(esc(w.label),eur?'eur':'ron',...(eur?[n0(n)+' EUR',n0(n*sell)+' lei / '+sell]:ron(n)),finActs(`'w','${w.id}'`));
    }).join('');
}
function finCatRow(c){
  const subs=c.subcats||[], has=subs.length>0, open=finOpenSubs.has(String(c.id));
  const lead=has?`<span class="curr-chip arrow${open?' open':''}" id="fin-arrow-badge-${c.id}"><span class="arrow-icon">&#9654;</span></span>`:chip(finCurr(c));
  const subRows=finSortAsc(subs).map(s=>`<div class="sub-row" data-fin-sub-id="${s.id}">
      <span class="sub-lbl">${chip(finCurr(s),' sm')} ${esc(s.label)}</span>
      <div class="sub-val-wrap"><span class="sub-val">${fmt(finRon(s))}</span>${finEurLine(s,'sub-val-eur')}</div>
      ${finActs(`'sub','${s.id}','${c.id}'`)}
    </div>`).join('');
  return `<div class="cat-item" id="fin-cat-item-${c.id}">
    <div class="cat-row">
      <div class="cat-clickable-zone${has?' has-subcats':''}"${has?` onclick="finToggleSubMenu('${c.id}')"`:''}><span class="cat-lbl">${lead} ${esc(c.label)}</span></div>
      <div class="cat-val-wrap"><span class="cat-val">${fmt(finTotal(c))}</span>${has?'':finEurLine(c,'cat-val-eur')}</div>
      ${finActs(`'cat','${c.id}'`,finBtn('ghost',`finOpen('sub','','${c.id}')`,'➕'))}
    </div>
    <div class="subcats${open?' open':''}" id="fin-subcats-${c.id}">${subRows}</div>
  </div>`;
}
function finRenderExpenses(){
  finOpenSubs=new Set([...$$('.subcats.open')].map(el=>el.id.slice(12)));   // păstrează subcategoriile deschise
  [['annual','anuală'],['monthly','lunară']].forEach(([t,w])=>{
    const l=finSortAsc(finState.categories.filter(c=>c.type===t));
    $(`fin-${t}-list`).innerHTML=l.length?l.map(finCatRow).join(''):`<div class="empty-msg">Nicio cheltuială ${w}.</div>`;
  });
}
function finRecalcAll(){
  const sell=finRate('sell'), buy=finRate('buy');
  let ron=finConst.amount, eur=ron/buy, annual=0, monthly=0;
  finState.wallet.forEach(w=>{
    const n=finNative(w);
    if(finCurr(w)==='eur'){ ron+=n*sell; eur+=n; } else { ron+=n; eur+=n/buy; }
  });
  $('fin-wallet-total-ron').textContent=fmt(ron);
  $('fin-wallet-total-eur').textContent=n1(eur)+' €';
  $('fin-hint-sell-rate').textContent=sell;
  $('fin-hint-buy-rate').textContent=buy;
  finState.categories.forEach(c=>{ const t=finTotal(c); if(c.type==='annual') annual+=t; else monthly+=t; });
  const avg=monthly+annual/12;
  [['annual-total',annual],['monthly-total',monthly],['sum-monthly-avg',avg],['sum-annual',annual+monthly*12],['net-val',avg]].forEach(([id,v])=>{
    $('fin-'+id).textContent=fmt(v);
    $('fin-'+id+'-eur').textContent=finFmtEurSell(v);
  });
  /* legătură directă cu tabul Acasă */
  baseExpense=avg;
  $('survival-total-funds').value=ron;
  renderDash();
}

/* ═════ INIT ═════ */
buildFinanceUI();
$('lock-screen').addEventListener('click',()=>$('lock-pin').focus());
if(sessionStorage.getItem('bf_unlocked')==='1') $('lock-screen').classList.add('hidden');
else setTimeout(()=>$('lock-pin').focus(),100);
reloadBonds().catch(e=>{ console.error('Load error:',e); toast('⚠️ Eroare la încărcarea datelor'); });
finLoadAll();
setHeartbeat(true);
</script>
</body>
</html>