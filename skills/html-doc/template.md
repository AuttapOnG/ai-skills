# html-doc template

Copy the HTML below into a new file (for example `reports/<name>.html`), keep its CSS and theme script, and replace the example content. It is one self-contained file: no build step, opens by double-click, and can be published as is.

````html
<title>Doc Title</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Geist:wght@400;500;600&family=Geist+Mono:wght@400;500&display=swap" rel="stylesheet" media="print" onload="this.media='all'">
<style>
/* VOICE work, a review-style document
   IDEA answer first, then the evidence
   PICTURE the answer card in the first screen
   COLOUR white page, near-black ink, green decided, amber open, orange changed
   TYPE Geist + Geist Mono
   LAYOUT sticky nav; headline left, answer card right; stat tiles; sections of tables and cards */
:root{color-scheme:light dark;--bg:light-dark(#ffffff,#141517);--soft:light-dark(#f4f5f7,#1c1e21);--ink:light-dark(#111214,#ececee);--mute:light-dark(#5a5e66,#a3a6ad);--line:light-dark(#e1e3e7,#33363b);--card:light-dark(#ffffff,#1a1c1f);--ok:light-dark(#0b6b3a,#5fd394);--okbg:light-dark(#e6f4ec,#13301f);--warn:light-dark(#8a5300,#f0b860);--warnbg:light-dark(#fff4dc,#33270f);--acc:light-dark(#b33800,#ff8a50);--accbg:light-dark(#fff1ea,#33200f)}
:root[data-theme=light]{color-scheme:light !important}:root[data-theme=dark]{color-scheme:dark !important}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Geist,system-ui,sans-serif;overflow-x:clip}
.pad{padding-left:max(5vw,16px,env(safe-area-inset-left,0px));padding-right:max(5vw,16px,env(safe-area-inset-right,0px))}
.wrap{max-width:1180px;margin:0 auto}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;gap:20px;min-height:52px;flex-wrap:wrap;padding-block:6px}
nav b{font-weight:600;font-size:15px;margin-right:6px}
nav a{color:var(--mute);text-decoration:none;font-size:14px}
nav a:hover{color:var(--ink)}
nav .sp{flex:1}
button.theme{font:500 13px Geist,sans-serif;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:8px;padding:7px 12px;cursor:pointer;min-height:36px}
.hero{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:40px;align-items:center;padding-block:48px 28px}
h1{font-size:clamp(32px,4.2vw,50px);line-height:1.05;letter-spacing:-.02em;margin:0 0 16px;font-weight:600}
h2{font-size:clamp(24px,2.6vw,30px);line-height:1.15;letter-spacing:-.01em;margin:0 0 10px;font-weight:600}
h3{font-size:16px;margin:0 0 8px;font-weight:600}
.lead{font-size:17px;margin:0 0 14px}
.meta{color:var(--mute);font-size:14px;margin:0}
a{color:inherit;text-underline-offset:3px}
.answers{background:var(--card);border:1px solid var(--line);border-radius:12px;box-shadow:0 1px 3px rgba(0,0,0,.06);padding:6px 20px}
.qa{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:4px 14px;padding:13px 0;border-bottom:1px solid var(--line)}
.qa:last-child{border-bottom:0}
.qa b{font-weight:600;font-size:15px}
.qa p{grid-column:1/-1;margin:0;font-size:14px;color:var(--mute)}
.chip{display:inline-flex;align-items:center;gap:6px;font-size:13px;font-weight:600;padding:4px 11px;border-radius:99px;white-space:nowrap;align-self:start}
.chip.ok{background:var(--okbg);color:var(--ok)}
.chip.open{background:var(--warnbg);color:var(--warn)}
.chip.chg{background:var(--accbg);color:var(--acc)}
.chip.same,.chip.rem{background:var(--soft);color:var(--mute)}
.tiles{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;padding-bottom:40px}
.tile{border:1px solid var(--line);border-radius:12px;padding:16px 18px;background:var(--card)}
.tile .n{font-size:30px;font-weight:600;letter-spacing:-.02em;line-height:1.1}
.tile .l{font-size:14px;color:var(--mute);margin-top:4px}
section{padding-block:36px;border-top:1px solid var(--line);scroll-margin-top:60px}
p{margin:0 0 12px}
.sub{color:var(--mute);margin:0 0 18px}
ul,ol{margin:0 0 12px;padding-left:22px}
li{margin-bottom:6px}
code{font-family:"Geist Mono",monospace;font-size:14px;overflow-wrap:anywhere}
pre{background:var(--soft);border-radius:8px;padding:14px 16px;font:13px/1.55 "Geist Mono",monospace;margin:0 0 12px;white-space:pre-wrap;overflow-wrap:anywhere}
.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.grid3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px 20px;box-shadow:0 1px 3px rgba(0,0,0,.05)}
.card h3 span{color:var(--mute);font-weight:400}
.card ul,.card ol{margin:0;font-size:15px}
.card.new{border-color:var(--acc)}
.repo{font-family:"Geist Mono",monospace;font-size:14px;font-weight:500;display:block;margin:10px 0 4px}
.repo.new{color:var(--acc)}
.scroll{overflow-x:auto;border:1px solid var(--line);border-radius:12px}
table{border-collapse:collapse;width:100%;font-size:15px}
th,td{text-align:left;padding:11px 14px;border-bottom:1px solid var(--line);vertical-align:top}
tr:last-child td{border-bottom:0}
th{font-weight:600;font-size:13px;color:var(--mute);background:var(--soft)}
tr.rem td{color:var(--mute)}
.def{color:var(--mute);font-size:15px}
.gap{border:1px solid var(--warn);background:var(--warnbg);border-radius:12px;padding:16px 20px;margin-top:20px}
.gap p{margin:0}
@media(max-width:900px){.hero,.grid2,.grid3{grid-template-columns:minmax(0,1fr)}.tiles{grid-template-columns:repeat(2,minmax(0,1fr))}nav a{display:none}}
@media(max-width:600px){table{font-size:13px}th,td{padding:8px 10px}.stack thead{display:none}.stack tr{display:grid;padding-block:8px;border-bottom:1px solid var(--line)}.stack td{display:block;border:0;padding:3px 10px}.stack td::before{content:attr(data-l) ": ";color:var(--mute);font-size:13px}}
</style>

<nav class="pad"><div class="wrap">
  <b>Short doc name</b>
  <a href="#one">Section one</a><a href="#two">Section two</a><a href="#decisions">Decisions</a>
  <span class="sp"></span>
  <button class="theme" id="theme" type="button">Theme: light</button>
</div></nav>

<div class="pad"><div class="wrap">
  <div class="hero">
    <div>
      <h1>The finding, as one or two sentences.</h1>
      <p class="lead">Why this matters and what is proposed, in two or three lines, with the one link the reader needs.</p>
      <p class="meta">Draft for the team · DATE · project · who decides</p>
    </div>
    <div class="answers" aria-label="Answers in short">
      <p class="meta" style="padding-top:12px">Proposed by NAME; the team confirms them on DATE.</p>
      <div class="qa"><b>Question the reader asks first?</b><span class="chip ok">Short answer</span><p>One line of why.</p></div>
      <div class="qa"><b>Second question?</b><span class="chip ok">Short answer</span><p>One line of why.</p></div>
      <div class="qa"><b>Still undecided question?</b><span class="chip open">Open</span><p>Who answers, and when.</p></div>
    </div>
  </div>
  <div class="tiles">
    <div class="tile"><div class="n">5</div><div class="l">a count that is true as written</div></div>
    <div class="tile"><div class="n">0</div><div class="l">say its scope, e.g. "for the pilot"</div></div>
    <div class="tile"><div class="n">1</div><div class="l">third figure</div></div>
    <div class="tile"><div class="n">1</div><div class="l">question open</div></div>
  </div>
</div></div>

<main class="pad"><div class="wrap">

<section id="one">
  <h2>Each heading states the section's point</h2>
  <p class="sub">One line of context.</p>
  <div class="grid2">
    <div class="card"><h3>Before <span>· label</span></h3><ul><li>short item</li><li>short item</li></ul></div>
    <div class="card new"><h3>After <span>· label</span></h3><ul><li>short item</li><li>short item</li></ul></div>
  </div>
</section>

<section id="two">
  <h2>A table when items share columns</h2>
  <div class="scroll"><table class="stack">
    <thead><tr><th>Item</th><th>Today</th><th>Proposed</th><th></th></tr></thead>
    <tbody>
      <tr><td data-l="Item"><b>Thing</b></td><td data-l="Today">What it does now.</td><td data-l="Proposed">What changes.</td><td data-l="Change"><span class="chip chg">changed</span></td></tr>
      <tr><td data-l="Item"><b>Other</b></td><td data-l="Today">What it does now.</td><td data-l="Proposed">Same.</td><td data-l="Change"><span class="chip same">same</span></td></tr>
      <tr class="rem"><td data-l="Item"><b>Gone</b></td><td data-l="Today">What it does now.</td><td data-l="Proposed">Not needed.</td><td data-l="Change"><span class="chip rem">removed</span></td></tr>
    </tbody>
  </table></div>
</section>

<section id="decisions">
  <h2>Decisions to confirm, questions to answer</h2>
  <div class="grid3">
    <div class="card"><h3>1. Decision</h3><span class="chip ok">Decided</span><p style="margin-top:10px">What and why, in two lines.</p></div>
    <div class="card"><h3>2. Decision</h3><span class="chip ok">Decided</span><p style="margin-top:10px">What and why.</p></div>
    <div class="card"><h3>3. Question</h3><span class="chip open">Open</span><p style="margin-top:10px">What is unknown, and the default meanwhile.</p></div>
  </div>
  <div class="gap"><p><b>Known gap.</b> What it blocks, and the fix.</p></div>
</section>

</div></main>

<script>
{
  const root=document.documentElement,btn=document.getElementById('theme');
  const order=['light','dark','auto'];
  let mode='light';
  try{mode=localStorage.getItem('theme')||'light'}catch(e){}
  const apply=()=>{if(mode==='auto'){root.removeAttribute('data-theme');root.style.removeProperty('color-scheme')}else{root.setAttribute('data-theme',mode);root.style.setProperty('color-scheme',mode,'important')}btn.textContent='Theme: '+mode};
  apply();
  btn.addEventListener('click',()=>{mode=order[(order.indexOf(mode)+1)%3];try{localStorage.setItem('theme',mode)}catch(e){}apply()});
}
</script>
````
