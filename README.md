<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>EMIRG Group — AI &amp; supply chain consulting for Canadian operators</title>
<meta name="description" content="EMIRG Group helps Canadian manufacturers, 3PLs and distributors put AI to work in the systems they already run. Fixed-price readiness audits, no-rip-and-replace integration, and live supply chain visibility." />
<meta property="og:title" content="EMIRG Group — AI &amp; supply chain consulting" />
<meta property="og:description" content="Fixed-price AI readiness audits, integration into your existing ERP/TMS/WMS, and a live supply chain visibility platform. Built for Canadian mid-market operators." />
<meta property="og:type" content="website" />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;600;700;800;900&family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;450;500;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --black:      #060709;
    --panel:      #0C0E11;
    --panel-2:    #111418;
    --panel-3:    #161A1F;
    --line:       rgba(255,255,255,0.08);
    --line-2:     rgba(255,255,255,0.15);
    --line-3:     rgba(255,255,255,0.26);
    --white:      #FFFFFF;
    --text:       #CBD2DA;
    --text-dim:   #828C99;
    --text-faint: #58616C;
    --blue:       #0077FF;
    --blue-lit:   #7FB2FF;
    --green:      #00C896;
    --amber:      #F5A524;
    --red:        #FF6B6B;
    --maxw: 1200px;
    --gut: 36px;
  }

  html { scroll-behavior: smooth; scroll-padding-top: 76px; }
  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    *, *::before, *::after { animation-duration: 0.001ms !important; transition-duration: 0.001ms !important; }
  }

  body {
    background: var(--black);
    color: var(--text);
    font-family: 'IBM Plex Sans', system-ui, sans-serif;
    font-size: 16px; line-height: 1.6;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-rendering: optimizeLegibility;
    font-synthesis: none;
    overflow-x: hidden;
  }

  h1, h2, h3, h4 {
    font-family: 'Archivo', system-ui, sans-serif;
    color: var(--white); font-weight: 700;
    letter-spacing: -0.03em; line-height: 1.05;
    text-wrap: balance;
  }
  a { color: inherit; text-decoration: none; }
  ::selection { background: var(--blue); color: #fff; }
  :focus-visible { outline: 2px solid var(--blue-lit); outline-offset: 3px; }

  .wrap { max-width: var(--maxw); margin: 0 auto; padding: 0 var(--gut); }
  .mono {
    font-family: 'IBM Plex Mono', ui-monospace, monospace;
    font-size: 11px; letter-spacing: 0.15em; text-transform: uppercase;
    color: var(--text-faint); font-weight: 500;
  }

  /* ---------- scroll progress ---------- */
  #progress {
    position: fixed; top: 0; left: 0; height: 2px; width: 0%;
    background: linear-gradient(90deg, var(--blue), var(--blue-lit));
    z-index: 100; transition: width 0.08s linear;
  }

  /* ---------- nav ---------- */
  header {
    position: sticky; top: 0; z-index: 60;
    background: rgba(6,7,9,0.9);
    backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--line);
  }
  .nav { display: flex; align-items: center; justify-content: space-between; height: 72px; }
  .logo {
    font-family: 'Archivo', sans-serif; font-weight: 900; font-size: 15px;
    letter-spacing: 0.18em; color: var(--white);
  }
  .logo i { font-style: normal; color: var(--blue); }
  .nav-links { display: flex; align-items: center; gap: 32px; }
  .nav-links a { font-size: 13.5px; color: var(--text-dim); font-weight: 450; transition: color 0.15s ease; }
  .nav-links a:hover { color: var(--white); }
  .nav-cta {
    border: 1px solid var(--line-2); padding: 9px 18px; border-radius: 2px;
    font-size: 13px; color: var(--white) !important; font-weight: 500;
    transition: background 0.18s ease, border-color 0.18s ease;
  }
  .nav-cta:hover { background: var(--blue); border-color: var(--blue); }
  .nav-toggle { display: none; background: none; border: 0; color: var(--white); font-size: 21px; cursor: pointer; line-height: 1; padding: 6px; }

  /* ---------- buttons ---------- */
  .btn {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 26px; border-radius: 2px; font-size: 14px; font-weight: 500;
    border: 1px solid var(--line-2); color: var(--white); background: transparent;
    transition: background 0.18s ease, border-color 0.18s ease, transform 0.18s ease;
    cursor: pointer; font-family: inherit;
  }
  .btn:hover { background: rgba(255,255,255,0.055); border-color: var(--line-3); transform: translateY(-1px); }
  .btn-primary { background: var(--blue); border-color: var(--blue); }
  .btn-primary:hover { background: #1b87ff; border-color: #1b87ff; }
  .arw { transition: transform 0.18s ease; }
  .btn:hover .arw { transform: translateX(4px); }

  /* ---------- hero ---------- */
  .hero { padding: 112px 0 84px; position: relative; overflow: hidden; }
  .hero::before {
    content: ''; position: absolute; inset: 0;
    background:
      linear-gradient(to right, var(--line) 1px, transparent 1px) 0 0 / 120px 100%,
      linear-gradient(to bottom, var(--line) 1px, transparent 1px) 0 0 / 100% 120px,
      radial-gradient(ellipse 760px 420px at 76% 2%, rgba(0,119,255,0.16), transparent 68%);
    -webkit-mask-image: linear-gradient(to bottom, #000 0%, transparent 92%);
    mask-image: linear-gradient(to bottom, #000 0%, transparent 92%);
    opacity: 0.8; pointer-events: none;
  }
  .hero .wrap { position: relative; z-index: 1; }
  .hero-eyebrow { display: flex; align-items: center; gap: 12px; margin-bottom: 32px; flex-wrap: wrap; }
  .pulse-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--green); box-shadow: 0 0 10px var(--green); flex-shrink: 0; }
  h1 { font-size: clamp(42px, 6.6vw, 82px); font-weight: 800; max-width: 16ch; margin-bottom: 28px; }
  h1 em { font-style: normal; color: var(--blue-lit); }
  .hero-sub { font-size: clamp(16px, 1.55vw, 19px); max-width: 58ch; color: var(--text); line-height: 1.62; }
  .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 38px; }

  /* ---------- ticker ---------- */
  .ticker {
    margin-top: 54px; border: 1px solid var(--line); background: var(--panel);
    display: grid; grid-template-columns: auto 1fr; align-items: stretch;
  }
  .ticker-tag {
    display: flex; align-items: center; gap: 9px; padding: 0 20px;
    border-right: 1px solid var(--line); white-space: nowrap;
  }
  .ticker-items { display: flex; overflow-x: auto; scrollbar-width: none; }
  .ticker-items::-webkit-scrollbar { display: none; }
  .ti {
    padding: 15px 24px; border-right: 1px solid var(--line); white-space: nowrap;
    display: flex; align-items: baseline; gap: 10px; flex-shrink: 0;
  }
  .ti:last-child { border-right: 0; }
  .ti-k { font-family: 'IBM Plex Mono', monospace; font-size: 11px; letter-spacing: 0.08em; color: var(--text-faint); text-transform: uppercase; }
  .ti-v { font-family: 'Archivo', sans-serif; font-weight: 700; font-size: 15px; color: var(--white); letter-spacing: -0.015em; }
  .ti-v.g { color: var(--green); } .ti-v.a { color: var(--amber); } .ti-v.r { color: var(--red); }

  /* ---------- gap panel ---------- */
  .gap-panel { margin-top: 20px; border: 1px solid var(--line); background: var(--panel); padding: 36px var(--gut) 32px; }
  .gap-head { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 10px; margin-bottom: 30px; }
  .gap-row { margin-bottom: 24px; }
  .gap-label { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 10px; gap: 16px; }
  .gap-label > span:first-child { font-size: 14px; color: var(--text); }
  .gap-num { font-family: 'Archivo', sans-serif; font-weight: 800; letter-spacing: -0.035em; font-size: 24px; color: var(--white); }
  .gap-track { height: 3px; background: rgba(255,255,255,0.07); }
  .gap-fill { height: 100%; width: 0; transition: width 1.2s cubic-bezier(0.22,1,0.36,1); }
  .gap-fill.blue { background: var(--blue); }
  .gap-fill.green { background: var(--green); }
  .gap-foot { display: flex; align-items: center; gap: 16px; padding-top: 22px; border-top: 1px solid var(--line); flex-wrap: wrap; }
  .gap-badge {
    font-family: 'IBM Plex Mono', monospace; font-size: 11px; letter-spacing: 0.1em;
    color: var(--blue-lit); border: 1px solid rgba(0,119,255,0.42); padding: 5px 11px;
    text-transform: uppercase; white-space: nowrap;
  }
  .gap-foot p { font-size: 14px; color: var(--text-dim); flex: 1; min-width: 280px; }

  /* ---------- sections ---------- */
  section { padding: 104px 0; border-top: 1px solid var(--line); }
  .sec-head { margin-bottom: 56px; max-width: 760px; }
  .sec-head .mono { display: block; margin-bottom: 18px; }
  h2 { font-size: clamp(29px, 3.8vw, 44px); max-width: 19ch; }
  .sec-head p { margin-top: 20px; font-size: 16.5px; color: var(--text-dim); }

  .grid-line { display: grid; gap: 1px; background: var(--line); border: 1px solid var(--line); }
  .g3 { grid-template-columns: repeat(3, 1fr); }
  .g4 { grid-template-columns: repeat(4, 1fr); }
  .cell { background: var(--black); padding: 32px 30px; }

  .stat {
    font-family: 'Archivo', sans-serif; font-weight: 800; font-size: 38px; color: var(--white);
    letter-spacing: -0.04em; display: block; margin-bottom: 8px; line-height: 1;
  }
  .cell h3 { font-size: 17px; margin-bottom: 10px; letter-spacing: -0.02em; }
  .cell p { font-size: 14.5px; color: var(--text-dim); }

  /* ---------- fit list ---------- */
  .fit { display: grid; grid-template-columns: 1fr 1fr; gap: 1px; background: var(--line); border: 1px solid var(--line); margin-top: 20px; }
  .fit-col { background: var(--panel); padding: 30px 32px; }
  .fit-col h4 { font-size: 15px; margin-bottom: 18px; letter-spacing: -0.01em; }
  .fit-col h4 .mk { font-family: 'IBM Plex Mono', monospace; margin-right: 8px; }
  .fit-col.yes h4 .mk { color: var(--green); }
  .fit-col.no h4 .mk { color: var(--text-faint); }
  .fit-col ul { list-style: none; }
  .fit-col li { font-size: 14.5px; color: var(--text-dim); padding: 11px 0; border-top: 1px solid var(--line); }

  /* ---------- services ---------- */
  .ind-switch { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
  .ind-chip {
    font-family: 'IBM Plex Mono', monospace; font-size: 11.5px; letter-spacing: 0.06em;
    padding: 8px 14px; border: 1px solid var(--line); color: var(--text-dim);
    background: transparent; cursor: pointer; transition: all 0.15s ease;
  }
  .ind-chip:hover { border-color: var(--line-3); color: var(--white); }
  .ind-chip.on { background: var(--white); border-color: var(--white); color: #000; font-weight: 600; }
  .switch-hint { font-size: 13px; color: var(--text-faint); margin-bottom: 36px; }

  .svc {
    border: 1px solid var(--line); background: var(--panel); margin-bottom: 20px;
    transition: border-color 0.2s ease;
  }
  .svc:hover { border-color: var(--line-2); }
  .svc-top { display: grid; grid-template-columns: 1fr 1fr; }
  .svc-left { padding: 38px var(--gut); border-right: 1px solid var(--line); }
  .svc-right { padding: 38px var(--gut); background: var(--panel-2); }
  .svc-meta { display: flex; align-items: center; gap: 9px; flex-wrap: wrap; margin-bottom: 20px; }
  .tag {
    font-family: 'IBM Plex Mono', monospace; font-size: 10.5px; letter-spacing: 0.12em;
    text-transform: uppercase; padding: 5px 10px; border: 1px solid var(--line-2); color: var(--text-dim);
  }
  .tag.lit { color: var(--blue-lit); border-color: rgba(0,119,255,0.45); }
  .tag.pos { color: var(--green); border-color: rgba(0,200,150,0.4); }
  .svc h3 { font-size: clamp(24px, 2.6vw, 30px); margin-bottom: 16px; }
  .svc-why { font-size: 15px; color: var(--text); margin-bottom: 26px; }
  .svc-why strong { color: var(--white); font-weight: 600; }
  .steps { border-top: 1px solid var(--line); }
  .step { display: flex; gap: 18px; padding: 15px 0; border-bottom: 1px solid var(--line); }
  .step:last-child { border-bottom: 0; }
  .step-n { font-family: 'IBM Plex Mono', monospace; font-size: 11px; color: var(--text-faint); padding-top: 4px; flex-shrink: 0; letter-spacing: 0.08em; }
  .step-b { font-size: 14.5px; color: var(--text-dim); }
  .step-b b { color: var(--white); font-weight: 600; display: block; font-size: 15px; margin-bottom: 3px; letter-spacing: -0.012em; }
  .usecase { border-left: 2px solid var(--blue); padding: 6px 0 6px 20px; margin-bottom: 28px; }
  .usecase .mono { display: block; margin-bottom: 9px; color: var(--blue-lit); }
  .usecase p { font-size: 15px; color: var(--text); transition: opacity 0.22s ease; }
  .deliv { list-style: none; margin-top: 14px; }
  .deliv li { font-size: 14px; color: var(--text-dim); padding: 10px 0 10px 22px; position: relative; border-top: 1px solid var(--line); }
  .deliv li::before { content: ''; position: absolute; left: 0; top: 19px; width: 7px; height: 1px; background: var(--text-faint); }
  .svc-foot { display: flex; justify-content: space-between; align-items: center; gap: 20px; padding: 20px var(--gut); border-top: 1px solid var(--line); flex-wrap: wrap; }
  .price { font-size: 14px; color: var(--text-dim); }
  .price b { font-family: 'Archivo', sans-serif; color: var(--white); font-weight: 700; font-size: 19px; letter-spacing: -0.025em; }

  /* ---------- engagement timeline ---------- */
  .tl { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: var(--line); border: 1px solid var(--line); }
  .tl-step { background: var(--panel); padding: 30px 26px; position: relative; }
  .tl-step .mono { display: block; margin-bottom: 14px; color: var(--blue-lit); }
  .tl-step h4 { font-size: 16.5px; margin-bottom: 10px; letter-spacing: -0.02em; }
  .tl-step p { font-size: 14px; color: var(--text-dim); }
  .tl-bar { height: 2px; background: var(--blue); width: 0; transition: width 0.9s cubic-bezier(0.22,1,0.36,1); margin-bottom: 20px; }

  /* ---------- calculator ---------- */
  .calc { display: grid; grid-template-columns: 0.88fr 1.12fr; gap: 1px; background: var(--line); border: 1px solid var(--line); }
  .calc-in { background: var(--panel); padding: 36px var(--gut); }
  .calc-out { background: var(--panel-2); padding: 36px var(--gut); }
  .field { margin-bottom: 24px; }
  .field:last-child { margin-bottom: 0; }
  .field label { display: block; font-size: 13px; color: var(--text-dim); margin-bottom: 9px; }
  .field input, .field select, textarea {
    width: 100%; background: var(--black); border: 1px solid var(--line-2); color: var(--white);
    padding: 13px 15px; font-family: 'IBM Plex Sans', sans-serif; font-size: 15px;
    border-radius: 2px; appearance: none; transition: border-color 0.15s ease;
  }
  .field select {
    background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath fill='%23828C99' d='M0 0l5 6 5-6z'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 15px center; padding-right: 36px;
  }
  .field input:focus, .field select:focus, textarea:focus { border-color: var(--blue); outline: none; }
  .calc-line { display: flex; justify-content: space-between; align-items: baseline; gap: 16px; padding: 17px 0; border-bottom: 1px solid var(--line); }
  .calc-line:first-child { padding-top: 0; }
  .calc-line span { font-size: 14px; color: var(--text-dim); }
  .calc-line b { font-family: 'Archivo', sans-serif; font-size: 23px; color: var(--white); font-weight: 700; letter-spacing: -0.03em; white-space: nowrap; }
  .calc-line b.pos { color: var(--green); }
  .calc-note { font-size: 12.5px; color: var(--text-faint); margin-top: 20px; line-height: 1.6; }

  /* ---------- live signals ---------- */
  .live-badge { display: inline-flex; align-items: center; gap: 7px; font-family: 'IBM Plex Mono', monospace; font-size: 10.5px; letter-spacing: 0.12em; color: var(--green); text-transform: uppercase; }
  .live-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--green); animation: pulse 2.4s infinite; }
  @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.22; } }

  .signal-grid { display: grid; grid-template-columns: 1.3fr 1fr; gap: 1px; background: var(--line); border: 1px solid var(--line); }
  .signal-box { background: var(--panel); padding: 30px 32px; }
  .signal-head { display: flex; justify-content: space-between; align-items: center; gap: 14px; margin-bottom: 22px; }
  .signal-head h4 { font-size: 15px; letter-spacing: -0.01em; }
  .port-row, .fx-row { display: flex; justify-content: space-between; align-items: center; gap: 14px; padding: 13px 0; border-bottom: 1px solid var(--line); font-size: 14px; }
  .port-row:last-child, .fx-row:last-child { border-bottom: 0; }
  .port-name { color: var(--white); font-weight: 500; }
  .port-cond { color: var(--text-faint); font-size: 12.5px; font-family: 'IBM Plex Mono', monospace; margin-top: 2px; }
  .risk { font-family: 'IBM Plex Mono', monospace; font-size: 10.5px; letter-spacing: 0.1em; text-transform: uppercase; padding: 4px 9px; border: 1px solid currentColor; white-space: nowrap; }
  .risk.low { color: var(--green); } .risk.mod { color: var(--amber); } .risk.high { color: var(--red); }
  .fx-pair { font-family: 'IBM Plex Mono', monospace; color: var(--text-dim); font-size: 13px; letter-spacing: 0.04em; }
  .fx-val { font-family: 'Archivo', sans-serif; font-weight: 600; color: var(--white); font-size: 16px; letter-spacing: -0.015em; }
  .updated { font-size: 11.5px; color: var(--text-faint); margin-top: 18px; font-family: 'IBM Plex Mono', monospace; }
  .skel { font-size: 14px; color: var(--text-faint); }

  /* ---------- market ---------- */
  .brief-item { background: var(--panel); padding: 32px 30px; }
  .brief-item .mono { display: block; margin-bottom: 16px; }
  .brief-fig { font-family: 'Archivo', sans-serif; font-weight: 800; font-size: 42px; color: var(--white); letter-spacing: -0.045em; line-height: 1; margin-bottom: 6px; display: block; }
  .brief-fig.a { color: var(--amber); }
  .brief-fig.r { color: var(--red); }
  .brief-delta { font-family: 'IBM Plex Mono', monospace; font-size: 11.5px; color: var(--text-faint); margin-bottom: 16px; display: block; }
  .brief-item h4 { font-size: 17px; margin-bottom: 12px; letter-spacing: -0.022em; line-height: 1.26; }
  .brief-item p { font-size: 14.5px; color: var(--text-dim); }
  .source-note { font-size: 12.5px; color: var(--text-faint); margin-top: 24px; line-height: 1.65; }
  .source-note a { color: var(--text-dim); text-decoration: underline; text-underline-offset: 2px; }
  .source-note a:hover { color: var(--blue-lit); }

  /* ---------- principles ---------- */
  .prin { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1px; background: var(--line); border: 1px solid var(--line); }
  .prin-item { background: var(--panel); padding: 32px 34px; }
  .prin-item .mono { display: block; margin-bottom: 14px; color: var(--blue-lit); }
  .prin-item h4 { font-size: 18px; margin-bottom: 11px; letter-spacing: -0.025em; }
  .prin-item p { font-size: 14.5px; color: var(--text-dim); }

  /* ---------- faq ---------- */
  .faq { border: 1px solid var(--line); background: var(--panel); }
  details { border-bottom: 1px solid var(--line); }
  details:last-child { border-bottom: 0; }
  summary {
    list-style: none; cursor: pointer; padding: 22px var(--gut);
    display: flex; justify-content: space-between; align-items: center; gap: 20px;
    font-family: 'Archivo', sans-serif; font-weight: 600; font-size: 16.5px; color: var(--white);
    letter-spacing: -0.02em; transition: background 0.15s ease;
  }
  summary::-webkit-details-marker { display: none; }
  summary:hover { background: var(--panel-2); }
  summary::after {
    content: '+'; font-family: 'IBM Plex Mono', monospace; font-size: 19px;
    color: var(--text-faint); flex-shrink: 0; transition: transform 0.2s ease, color 0.2s ease;
  }
  details[open] summary::after { transform: rotate(45deg); color: var(--blue-lit); }
  .faq-body { padding: 0 var(--gut) 24px; font-size: 15px; color: var(--text-dim); max-width: 78ch; }

  /* ---------- contact ---------- */
  .contact { display: grid; grid-template-columns: 1fr 1fr; gap: 64px; align-items: start; }
  .contact h2 { margin-bottom: 22px; }
  .contact-p { font-size: 16.5px; color: var(--text-dim); margin-bottom: 34px; max-width: 44ch; }
  .contact-meta { border-top: 1px solid var(--line); }
  .contact-meta div { display: flex; justify-content: space-between; gap: 16px; padding: 13px 0; font-size: 14.5px; border-bottom: 1px solid var(--line); }
  .contact-meta span:first-child { color: var(--text-faint); }
  .contact-meta a, .contact-meta span:last-child { color: var(--white); text-align: right; }
  .contact-meta a:hover { color: var(--blue-lit); }
  form { border: 1px solid var(--line); background: var(--panel); padding: 34px var(--gut); }
  textarea { resize: vertical; min-height: 108px; }

  /* ---------- footer ---------- */
  footer { border-top: 1px solid var(--line); padding: 44px 0; }
  .foot { display: flex; justify-content: space-between; align-items: center; gap: 24px; flex-wrap: wrap; }
  .foot p { font-size: 13px; color: var(--text-faint); }
  .foot a:hover { color: var(--blue-lit); }

  /* ---------- reveal ---------- */
  .rev { opacity: 0; transform: translateY(16px); transition: opacity 0.65s ease, transform 0.65s cubic-bezier(0.22,1,0.36,1); }
  .rev.in { opacity: 1; transform: none; }
  @media (prefers-reduced-motion: reduce) { .rev { opacity: 1; transform: none; } }

  /* ---------- responsive ---------- */
  @media (max-width: 1040px) {
    .g3, .g4, .tl, .prin { grid-template-columns: repeat(2, 1fr); }
    .svc-top, .calc, .signal-grid, .contact { grid-template-columns: 1fr; }
    .svc-left { border-right: 0; border-bottom: 1px solid var(--line); }
    .contact { gap: 44px; }
  }
  @media (max-width: 760px) {
    :root { --gut: 22px; }
    .nav-links {
      position: fixed; inset: 72px 0 auto 0; background: var(--black);
      border-bottom: 1px solid var(--line); flex-direction: column; align-items: stretch;
      gap: 0; padding: 8px 22px 22px; display: none; max-height: calc(100vh - 72px); overflow-y: auto;
    }
    .nav-links.open { display: flex; }
    .nav-links a { padding: 15px 0; border-bottom: 1px solid var(--line); font-size: 15px; }
    .nav-cta { border: 1px solid var(--line-2); text-align: center; margin-top: 16px; }
    .nav-toggle { display: block; }
    .hero { padding: 68px 0 56px; }
    section { padding: 72px 0; }
    .g3, .g4, .tl, .prin, .fit { grid-template-columns: 1fr; }
    .ticker { grid-template-columns: 1fr; }
    .ticker-tag { border-right: 0; border-bottom: 1px solid var(--line); padding: 13px 22px; }
    .calc-line b { font-size: 20px; }
  }
</style>
</head>
<body>

<div id="progress"></div>

<header>
  <div class="wrap nav">
    <a href="#top" class="logo">EMIRG<i>.</i>GROUP</a>
    <nav class="nav-links" id="navlinks">
      <a href="#fit">Who it's for</a>
      <a href="#services">Services</a>
      <a href="#engagement">How it runs</a>
      <a href="#payback">Payback</a>
      <a href="#market">Why now</a>
      <a href="#faq">FAQ</a>
      <a href="#contact" class="nav-cta">Book a call</a>
    </nav>
    <button class="nav-toggle" id="navtoggle" aria-label="Toggle menu" aria-expanded="false">☰</button>
  </div>
</header>

<!-- ================= HERO ================= -->
<div class="hero" id="top">
  <div class="wrap">
    <div class="hero-eyebrow">
      <span class="pulse-dot"></span>
      <span class="mono">AI integration &amp; supply chain — Ontario, serving Canada</span>
    </div>

    <h1>Most operators have deployed AI. Few have a <em>plan</em>.</h1>

    <p class="hero-sub">
      EMIRG Group closes that gap for Canadian manufacturers, 3PLs and distributors — the companies
      too small for SAP or Blue Yonder and too complex for off-the-shelf tools. We start with a
      two-week audit, embed AI into the systems you already run, and give you a live view of your
      supply chain. No rip-and-replace. No enterprise price tag.
    </p>

    <div class="hero-actions">
      <a href="#contact" class="btn btn-primary">Book a 30-minute call <span class="arw">→</span></a>
      <a href="#services" class="btn">See how we work</a>
    </div>

    <!-- live ticker -->
    <div class="ticker rev">
      <div class="ticker-tag">
        <span class="live-badge"><span class="live-dot"></span>Signal</span>
      </div>
      <div class="ticker-items" id="ticker">
        <div class="ti"><span class="ti-k">Loading live market data</span></div>
      </div>
    </div>

    <!-- signature: the gap -->
    <div class="gap-panel rev">
      <div class="gap-head">
        <span class="mono">The opening — supply chain organizations surveyed</span>
        <span class="mono">Gartner, 2025–26</span>
      </div>

      <div class="gap-row">
        <div class="gap-label">
          <span>Have deployed generative AI in the supply chain</span>
          <span class="gap-num">72%</span>
        </div>
        <div class="gap-track"><div class="gap-fill blue" data-w="72"></div></div>
      </div>

      <div class="gap-row">
        <div class="gap-label">
          <span>Have a formal, documented AI strategy</span>
          <span class="gap-num">23%</span>
        </div>
        <div class="gap-track"><div class="gap-fill green" data-w="23"></div></div>
      </div>

      <div class="gap-foot">
        <span class="gap-badge">49-point gap</span>
        <p>The tools are already in the building. Governing them, measuring them and scaling the ones that work is the part nobody has staffed — and it's the part we do.</p>
      </div>
    </div>
  </div>
</div>

<!-- ================= WHO IT'S FOR ================= -->
<section id="fit">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Who we work with</span>
      <h2>Built for the mid-market, not scaled down from enterprise.</h2>
      <p>
        Vendor-neutral, senior-delivered, and priced at boutique rates instead of Big Four rates.
        The person who scopes your engagement is the person who delivers it.
      </p>
    </div>

    <div class="grid-line g3 rev">
      <div class="cell">
        <span class="stat" data-count="50" data-prefix="$" data-suffix="M">$50M</span>
        <h3>Up to roughly $50M revenue</h3>
        <p>From about $2M upward — manufacturers, 3PLs, freight forwarders and distributors with real operational complexity and no dedicated AI team.</p>
      </div>
      <div class="cell">
        <span class="stat" data-count="1000" data-suffix="">1,000</span>
        <h3>Up to about 1,000 employees</h3>
        <p>Large enough that manual planning is costing you money, small enough that a multi-year platform rollout isn't the answer.</p>
      </div>
      <div class="cell">
        <span class="stat" data-count="8">8</span>
        <h3>Industries served</h3>
        <p>3PL and freight, manufacturing, automotive, cold chain, retail and e-commerce, food and beverage, healthcare logistics, and customs.</p>
      </div>
    </div>

    <div class="fit rev">
      <div class="fit-col yes">
        <h4><span class="mk">✓</span>We're probably a fit if</h4>
        <ul>
          <li>Your planners rebuild the same forecast in Excel every week</li>
          <li>You find out a shipment is late from the customer, not your system</li>
          <li>You've bought AI features inside your ERP and nobody uses them</li>
          <li>Tariff and origin questions now change your landed cost materially</li>
          <li>You have data, but nobody has checked whether it's usable</li>
        </ul>
      </div>
      <div class="fit-col no">
        <h4><span class="mk">✕</span>We're probably not if</h4>
        <ul>
          <li>You want a chatbot on your website</li>
          <li>You're looking for the cheapest hourly rate available</li>
          <li>You need someone to replace your ERP — we work on top of it</li>
          <li>You want a model built with no access to your operational data</li>
          <li>You need the decision made this week with no discovery</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ================= SERVICES ================= -->
<section id="services">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Services</span>
      <h2>Three engagements. Each one earns the next.</h2>
      <p>Most clients start with the audit and decide from there. Nothing commits you to the next step.</p>
    </div>

    <div class="ind-switch rev" id="indswitch" role="tablist" aria-label="Select your industry"></div>
    <p class="switch-hint rev">Pick your industry — the examples below change to match.</p>

    <!-- 01 -->
    <div class="svc rev">
      <div class="svc-top">
        <div class="svc-left">
          <div class="svc-meta">
            <span class="tag lit">Start here</span>
            <span class="tag">2 weeks</span>
            <span class="tag pos">Fixed price</span>
          </div>
          <h3>AI Readiness Audit</h3>
          <p class="svc-why">
            <strong>Why it exists:</strong> most operators don't need more AI hype — they need to know
            exactly where AI will pay back fastest in their operation, and what their data can actually
            support today. The audit answers that in two weeks, before anyone commits serious budget.
          </p>
          <div class="steps">
            <div class="step"><span class="step-n">01</span><div class="step-b"><b>Discover</b>Structured interviews and a systems walkthrough across ops, planning and IT.</div></div>
            <div class="step"><span class="step-n">02</span><div class="step-b"><b>Assess</b>Data quality, integration readiness and process maturity scored against benchmarks.</div></div>
            <div class="step"><span class="step-n">03</span><div class="step-b"><b>Prioritize</b>Every opportunity ranked by payback speed against implementation effort.</div></div>
            <div class="step"><span class="step-n">04</span><div class="step-b"><b>Roadmap</b>Executive readout with a sequenced 12-month plan and budget ranges.</div></div>
          </div>
        </div>
        <div class="svc-right">
          <div class="usecase">
            <span class="mono">In your industry</span>
            <p data-usecase="audit"></p>
          </div>
          <span class="mono">You receive</span>
          <ul class="deliv">
            <li>Data quality and systems assessment across key operational areas</li>
            <li>AI readiness scorecard with benchmarking</li>
            <li>Prioritized roadmap of quick wins against strategic investments</li>
            <li>Executive presentation of findings and recommendations</li>
          </ul>
        </div>
      </div>
      <div class="svc-foot">
        <span class="price">Typical engagement <b>$15K</b> CAD, fixed</span>
        <a href="#contact" class="btn">Scope an audit <span class="arw">→</span></a>
      </div>
    </div>

    <!-- 02 -->
    <div class="svc rev">
      <div class="svc-top">
        <div class="svc-left">
          <div class="svc-meta">
            <span class="tag lit">Core engagement</span>
            <span class="tag">8–16 weeks</span>
            <span class="tag pos">No rip-and-replace</span>
          </div>
          <h3>AI Integration Consulting</h3>
          <p class="svc-why">
            <strong>Why it exists:</strong> ripping out an ERP or WMS to "go AI" is expensive and usually
            unnecessary. We embed an AI decision layer on top of the systems you already run — so decisions
            that today need a planner's spreadsheet and gut feel become automated, auditable and faster.
          </p>
          <div class="steps">
            <div class="step"><span class="step-n">01</span><div class="step-b"><b>Connect</b>Read-only integrations to your ERP, TMS and WMS. Nothing gets replaced.</div></div>
            <div class="step"><span class="step-n">02</span><div class="step-b"><b>Pilot</b>The one or two highest-ROI decisions automated first, run in shadow mode.</div></div>
            <div class="step"><span class="step-n">03</span><div class="step-b"><b>Prove</b>AI recommendations measured against human decisions until accuracy is trusted.</div></div>
            <div class="step"><span class="step-n">04</span><div class="step-b"><b>Scale</b>Rollout across sites and workflows, with team training and handover.</div></div>
          </div>
        </div>
        <div class="svc-right">
          <div class="usecase">
            <span class="mono">In your industry</span>
            <p data-usecase="integration"></p>
          </div>
          <span class="mono">You receive</span>
          <ul class="deliv">
            <li>Current-state systems and data audit</li>
            <li>AI opportunity roadmap prioritized by ROI</li>
            <li>Pilot implementation of one to two highest-impact workflows</li>
            <li>Integration with your existing stack — no replacement required</li>
            <li>Team training and change management plan</li>
          </ul>
        </div>
      </div>
      <div class="svc-foot">
        <span class="price">Typical engagement from <b>$75K</b> CAD, phased</span>
        <a href="#contact" class="btn">Talk through scope <span class="arw">→</span></a>
      </div>
    </div>

    <!-- 03 -->
    <div class="svc rev">
      <div class="svc-top">
        <div class="svc-left">
          <div class="svc-meta">
            <span class="tag lit">Flagship platform</span>
            <span class="tag">10–14 weeks to live</span>
            <span class="tag pos">Retainer available</span>
          </div>
          <h3>Supply Chain Visibility Platform</h3>
          <p class="svc-why">
            <strong>Why it exists:</strong> when a shipment slips, most teams find out from an angry
            customer — not from their systems. The platform stitches carrier, port and warehouse data into
            one live view, predicts ETAs before they're missed, and pushes exceptions to the right person
            while there's still time to act.
          </p>
          <div class="steps">
            <div class="step"><span class="step-n">01</span><div class="step-b"><b>Unify</b>Multi-carrier and multi-tier feeds consolidated into one tracking record per order.</div></div>
            <div class="step"><span class="step-n">02</span><div class="step-b"><b>Predict</b>ETAs that account for port congestion, weather and carrier history.</div></div>
            <div class="step"><span class="step-n">03</span><div class="step-b"><b>Alert</b>Exceptions routed by rule — late, off-temp, stuck at customs — before SLAs break.</div></div>
            <div class="step"><span class="step-n">04</span><div class="step-b"><b>Report</b>Customer-facing dashboards that turn your visibility into a selling point.</div></div>
          </div>
        </div>
        <div class="svc-right">
          <div class="usecase">
            <span class="mono">In your industry</span>
            <p data-usecase="visibility"></p>
          </div>
          <span class="mono">You receive</span>
          <ul class="deliv">
            <li>Multi-carrier and multi-tier data integration</li>
            <li>Real-time dashboard with exception alerts</li>
            <li>Predictive ETA modeling</li>
            <li>Custom reporting for internal stakeholders and customers</li>
          </ul>
        </div>
      </div>
      <div class="svc-foot">
        <span class="price">Typical engagement from <b>$90K</b> CAD</span>
        <a href="#contact" class="btn">Request a walkthrough <span class="arw">→</span></a>
      </div>
    </div>

    <div class="sec-head rev" style="margin:68px 0 30px">
      <span class="mono">Add-on modules</span>
      <h2 style="font-size:clamp(22px,2.4vw,28px)">Delivered inside an integration or platform engagement.</h2>
    </div>
    <div class="grid-line g4 rev">
      <div class="cell"><h3>Demand Forecasting AI</h3><p>SKU-level forecasts that cut stockouts and excess inventory.</p></div>
      <div class="cell"><h3>Route Optimization</h3><p>Dynamic load and route planning. Fewer kilometres, fewer missed windows.</p></div>
      <div class="cell"><h3>Warehouse Automation Advisory</h3><p>Vendor-neutral automation ROI ranking for your facilities.</p></div>
      <div class="cell"><h3>Custom AI Development</h3><p>Purpose-built tools — document AI, custom models, internal apps.</p></div>
    </div>
  </div>
</section>

<!-- ================= ENGAGEMENT ================= -->
<section id="engagement">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">How it runs</span>
      <h2>What the first month actually looks like.</h2>
      <p>No long procurement cycle, no discovery phase that bills for three months before you see anything.</p>
    </div>

    <div class="tl rev">
      <div class="tl-step">
        <div class="tl-bar" data-w="100"></div>
        <span class="mono">Day 0</span>
        <h4>A 30-minute call</h4>
        <p>You describe where planning breaks down. We say whether this is work we should do, work you can do yourself, or work for someone else.</p>
      </div>
      <div class="tl-step">
        <div class="tl-bar" data-w="100"></div>
        <span class="mono">Week 1</span>
        <h4>Scope and fixed price</h4>
        <p>A one-page scope with a fixed fee, named deliverables and a decision date. If it's an audit, we can usually start the following week.</p>
      </div>
      <div class="tl-step">
        <div class="tl-bar" data-w="100"></div>
        <span class="mono">Weeks 2–3</span>
        <h4>Discovery on site and in the data</h4>
        <p>Interviews with ops, planning and IT, plus a read-only look at your actual records — not a questionnaire about them.</p>
      </div>
      <div class="tl-step">
        <div class="tl-bar" data-w="100"></div>
        <span class="mono">Week 4</span>
        <h4>Readout and ranked roadmap</h4>
        <p>An executive session with findings, a scored opportunity list and budget ranges. Yours to keep and act on, with or without us.</p>
      </div>
    </div>

    <p class="source-note">
      Canadian SMEs can sometimes offset part of a first engagement through federal innovation programs.
      We'll flag what you might qualify for during scoping — we're not advisors on those programs, but we
      know which ones come up.
    </p>
  </div>
</section>

<!-- ================= PAYBACK ================= -->
<section id="payback">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Estimate the payback</span>
      <h2>What would this return in your operation?</h2>
      <p>
        Enter what you spend annually in the area you'd want to fix. Efficiency assumptions are anchored to
        published benchmarks — McKinsey puts average logistics cost reduction for AI adopters near 12.7% and
        inventory reduction near 20.3%, with forecast error improving 20–50%.
      </p>
    </div>

    <div class="calc rev">
      <div class="calc-in">
        <div class="field">
          <label for="calc-service">Where it hurts most</label>
          <select id="calc-service">
            <option value="audit">AI Readiness Audit — find the fastest payback</option>
            <option value="integration" selected>AI Integration — automate planning decisions</option>
            <option value="visibility">Visibility Platform — see shipments in real time</option>
            <option value="forecast">Demand Forecasting — stockouts and excess stock</option>
            <option value="route">Route Optimization — fuel, hours, missed windows</option>
            <option value="warehouse">Warehouse Automation Advisory</option>
          </select>
        </div>
        <div class="field">
          <label for="calc-spend">Your annual spend in that area (CAD)</label>
          <input type="number" id="calc-spend" value="1200000" min="0" step="10000" />
        </div>
        <div class="field">
          <label for="calc-size">Company size</label>
          <select id="calc-size">
            <option value="0.55">Under 100 employees</option>
            <option value="1" selected>100–1,000 employees</option>
            <option value="2">1,000+ employees</option>
          </select>
        </div>
      </div>

      <div class="calc-out">
        <div class="calc-line"><span>Estimated annual savings</span><b class="pos" id="r-savings">—</b></div>
        <div class="calc-line"><span>Estimated investment</span><b id="r-invest">—</b></div>
        <div class="calc-line"><span>Payback period</span><b id="r-payback">—</b></div>
        <div class="calc-line"><span>Three-year net return</span><b class="pos" id="r-net">—</b></div>
        <p class="calc-note" id="r-note"></p>
      </div>
    </div>
  </div>
</section>

<!-- ================= SIGNALS ================= -->
<section id="signals">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Signal desk</span>
      <h2>The kind of visibility we build, running live on this page.</h2>
      <p>Conditions at major ports and reference exchange rates, pulled live. A small sample of the monitoring layer our platform clients see across their own shipments.</p>
    </div>

    <div class="signal-grid rev">
      <div class="signal-box">
        <div class="signal-head">
          <h4>Port conditions</h4>
          <span class="live-badge"><span class="live-dot"></span>Live</span>
        </div>
        <div id="ports"><p class="skel">Loading port conditions…</p></div>
        <p class="updated" id="ports-updated"></p>
      </div>

      <div class="signal-box">
        <div class="signal-head">
          <h4>FX reference — base CAD</h4>
          <span class="live-badge"><span class="live-dot"></span>Live</span>
        </div>
        <div id="fx"><p class="skel">Loading rates…</p></div>
        <p class="updated" id="fx-updated"></p>
      </div>
    </div>
    <p class="source-note">
      Weather from Open-Meteo, used here as a proxy for disruption risk. Rates are European Central Bank
      reference rates via Frankfurter. Neither is a substitute for carrier or booking data — client
      deployments run on your own carrier, port and warehouse feeds.
    </p>
  </div>
</section>

<!-- ================= WHY NOW ================= -->
<section id="market">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Why now · reviewed 5 November 2026</span>
      <h2>Three conditions making this a decision for this quarter.</h2>
    </div>

    <div class="grid-line g3 rev">
      <div class="brief-item">
        <span class="mono">Trade</span>
        <span class="brief-fig r">50%</span>
        <span class="brief-delta">Section 338 · on ~US$20B of Canadian goods</span>
        <h4>Origin compliance no longer guarantees anything</h4>
        <p>The U.S. declined to renew CUSMA on July 1, 2026, triggering annual reviews, and the Section 338 tariffs in force since August 22 apply whether or not a good qualifies under the agreement. Section 232 duties on autos, steel and aluminum remain. Knowing your classification and origin position per SKU now changes landed cost directly — and has to be re-run every review cycle.</p>
      </div>
      <div class="brief-item">
        <span class="mono">Freight</span>
        <span class="brief-fig a">$4,429</span>
        <span class="brief-delta">Per FEU · −3% w/w · week ending 29 Oct 2026</span>
        <h4>Rates are high, volatile and about to be tested</h4>
        <p>Drewry's World Container Index sits near $4,429 per 40ft container, with Shanghai–Los Angeles at $7,514 and Shanghai–New York at $9,631. The U.S. National Retail Federation forecasts an 11% month-on-month drop in November ocean imports. Swings this size are exactly what routing and visibility work is built to absorb.</p>
      </div>
      <div class="brief-item">
        <span class="mono">Capital</span>
        <span class="brief-fig">2.50%</span>
        <span class="brief-delta">Raised 28 Oct 2026 · next decision 9 Dec</span>
        <h4>Borrowing just got more expensive</h4>
        <p>The Bank of Canada raised its policy rate to 2.50% on October 28, after holding at 2.25% since October 2025. Capital-heavy fixes — new systems, new warehouse automation — got costlier to finance. Operational efficiency work that pays back inside a year did not.</p>
      </div>
    </div>

    <p class="source-note">
      Figures from Bank of Canada rate announcements, Drewry World Container Index reporting via Container
      News and Freshplaza, USTR and White House trade notices, the USMCA joint-review record, and Gartner
      supply chain AI survey coverage. Current as of November 5, 2026. Trade and freight conditions are
      moving quickly this quarter — verify before quoting any figure to a client.
    </p>
  </div>
</section>

<!-- ================= PRINCIPLES ================= -->
<section id="principles">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">How we work</span>
      <h2>Four commitments we'd rather lose work than break.</h2>
    </div>

    <div class="prin rev">
      <div class="prin-item">
        <span class="mono">01</span>
        <h4>Vendor-neutral, and paid only by you</h4>
        <p>We take no referral fees or commissions from software vendors. If the right answer is a tool we didn't build, we'll name it — and if the right answer is to do nothing this year, we'll say that too.</p>
      </div>
      <div class="prin-item">
        <span class="mono">02</span>
        <h4>Fixed price before work starts</h4>
        <p>Scope, fee and deliverables agreed in writing before the first interview. No hourly creep, and no invoice that surprises you at the end of a phase.</p>
      </div>
      <div class="prin-item">
        <span class="mono">03</span>
        <h4>Read-only until you say otherwise</h4>
        <p>We connect to your systems without write access during discovery and piloting. AI recommendations run in shadow mode against your team's real decisions until the accuracy earns your trust.</p>
      </div>
      <div class="prin-item">
        <span class="mono">04</span>
        <h4>You keep everything</h4>
        <p>Models, documentation, integration code and the roadmap are yours, with IP assigned in the contract. The goal is that your team can run it without us — including if you'd rather not keep us.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= FAQ ================= -->
<section id="faq">
  <div class="wrap">
    <div class="sec-head rev">
      <span class="mono">Common questions</span>
      <h2>The things operators ask on the first call.</h2>
    </div>

    <div class="faq rev">
      <details>
        <summary>Do we have to replace our ERP or WMS?</summary>
        <div class="faq-body">No. The integration work sits on top of what you already run — read-only connections to your ERP, TMS or WMS, with the AI layer making recommendations against that data. Replacing a core system is a multi-year project with its own risks; if that genuinely is what you need, we'll tell you, but it isn't what we sell.</div>
      </details>
      <details>
        <summary>Our data is a mess. Is it too early for this?</summary>
        <div class="faq-body">That's the most common starting condition, and it's precisely what the audit measures. Rather than guessing, we score data quality and integration readiness against benchmarks and tell you which opportunities your data can support today and which need cleanup first. Plenty of mid-market operators turn out to have AI-ready data in at least one area without knowing it.</div>
      </details>
      <details>
        <summary>How do you handle our operational data and security?</summary>
        <div class="faq-body">Discovery and piloting run on read-only access, scoped to the systems in the engagement. Data handling, retention and confidentiality terms are set in the MSA before any connection is made, and we work within your security review process rather than around it. If your IT team needs a specific control in place first, that goes in the scope.</div>
      </details>
      <details>
        <summary>What size company is too small?</summary>
        <div class="faq-body">Below roughly $2M in revenue, the economics usually don't work — the payback on even a fixed-price audit takes too long against the spend you're trying to optimize. We'll say so on the first call rather than selling you an engagement that won't return. Above that, the question is complexity, not headcount.</div>
      </details>
      <details>
        <summary>Can we stop after the audit?</summary>
        <div class="faq-body">Yes, and some clients do. The audit is a standalone deliverable: a scorecard, a ranked opportunity list and a 12-month roadmap with budget ranges. It's written so you can take it to another firm, to an internal team, or to your board. Nothing in it commits you to the next engagement.</div>
      </details>
      <details>
        <summary>How quickly do engagements start?</summary>
        <div class="faq-body">An audit can usually start within a week or two of a signed scope. Integration and platform work depends on system access and your team's availability — realistically three to four weeks from signature to kickoff. We hold a small number of concurrent engagements deliberately, so lead time varies; we'll give you a real date, not an optimistic one.</div>
      </details>
      <details>
        <summary>What do the prices on this page actually cover?</summary>
        <div class="faq-body">They're typical starting points for a mid-market engagement, not quotes. The audit is genuinely fixed at the stated fee for a standard scope. Integration and platform figures move with the number of systems, sites and workflows involved, which is what scoping establishes. You'll have a firm number before anything starts.</div>
      </details>
    </div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<section id="contact">
  <div class="wrap contact">
    <div class="rev">
      <span class="mono" style="display:block;margin-bottom:18px">Get started</span>
      <h2>Start with a conversation, not a proposal.</h2>
      <p class="contact-p">
        Tell us where planning breaks down today. If an audit is the right next step we'll say so, and
        if it isn't, we'll tell you that too.
      </p>
      <div class="contact-meta">
        <div><span>Email</span><a href="mailto:info@emirg-group.com">info@emirg-group.com</a></div>
        <div><span>Based in</span><span>Ontario, Canada</span></div>
        <div><span>Serving</span><span>Canada, nationally</span></div>
        <div><span>First response</span><span>Within one business day</span></div>
        <div><span>Call length</span><span>30 minutes, no deck</span></div>
      </div>
    </div>

    <form id="contact-form" class="rev">
      <div class="field">
        <label for="f-name">Your name</label>
        <input type="text" id="f-name" required autocomplete="name" />
      </div>
      <div class="field">
        <label for="f-company">Company</label>
        <input type="text" id="f-company" required autocomplete="organization" />
      </div>
      <div class="field">
        <label for="f-email">Work email</label>
        <input type="email" id="f-email" required autocomplete="email" />
      </div>
      <div class="field">
        <label for="f-industry">Industry</label>
        <select id="f-industry"></select>
      </div>
      <div class="field">
        <label for="f-msg">What's breaking down today?</label>
        <textarea id="f-msg" placeholder="e.g. Our planners rebuild the forecast in Excel every week and we still miss delivery windows."></textarea>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%; justify-content:center; margin-top:4px">Send enquiry <span class="arw">→</span></button>
      <p class="calc-note" id="form-note">Opens in your email client, addressed to info@emirg-group.com.</p>
    </form>
  </div>
</section>

<footer>
  <div class="wrap foot">
    <span class="logo">EMIRG<i>.</i>GROUP</span>
    <p>AI integration and supply chain innovation · Ontario, Canada</p>
    <p><a href="mailto:info@emirg-group.com">info@emirg-group.com</a> · &copy; <span id="year"></span></p>
  </div>
</footer>

<script>
/* ================= industry use cases ================= */
const INDUSTRIES = ['3PL / Freight Forwarding','Manufacturing','Automotive Supply Chain','Cold Chain','Retail / E-commerce','Food & Beverage','Healthcare Logistics','Customs / Trade Compliance'];

const USE_CASES = {
  audit: {
    '3PL / Freight Forwarding': 'For a 3PL, the audit maps how quote generation, carrier selection and track-and-trace are handled today — and scores which one automation would pay back fastest given your TMS data quality.',
    'Manufacturing': 'For a manufacturer, the audit benchmarks demand planning, production scheduling and supplier lead-time data — the three areas where mid-market plants most often have AI-ready data without knowing it.',
    'Automotive Supply Chain': 'For automotive suppliers, the audit focuses on line-down risk: how early your systems can see a disrupted inbound part, and whether your EDI and supplier data can support predictive alerts.',
    'Cold Chain': 'For cold chain operators, the audit maps temperature data capture, excursion response workflows and spoilage accounting — quantifying what better prediction would save per lane.',
    'Retail / E-commerce': 'For retail and e-commerce, the audit scores forecast accuracy by category, fulfillment cost per order and returns data quality — usually surfacing quick wins in reorder automation.',
    'Food & Beverage': 'For food and beverage distributors, the audit evaluates shelf-life-aware planning, seasonal forecast accuracy and traceability data, with first-expired-first-out automation potential ranked.',
    'Healthcare Logistics': 'For healthcare logistics, the audit reviews compliance data trails, temperature-controlled lane monitoring and expiry management — mapping where AI reduces risk, not just cost.',
    'Customs / Trade Compliance': 'For customs and trade teams, the audit assesses HS classification consistency, document processing volume and audit-trail completeness — where document AI usually has dramatic payback.'
  },
  integration: {
    '3PL / Freight Forwarding': 'For a 3PL, the first automated decision is usually carrier selection or spot-quote pricing — pulling from your TMS and rate tables so quotes go out in minutes with margin protected.',
    'Manufacturing': 'For a manufacturer, we typically automate reorder points and safety stock first. The AI layer reads your ERP consumption data and recommends, then places, replenishment orders.',
    'Automotive Supply Chain': 'For automotive suppliers, the pilot is usually inbound disruption alerts — the AI layer watches supplier ASNs and carrier feeds to flag at-risk parts days before a line stoppage.',
    'Cold Chain': 'For cold chain, we start with excursion-risk routing: the AI layer scores each lane and load combination for temperature risk before dispatch, not after the claim.',
    'Retail / E-commerce': 'For retail and e-commerce, the pilot is usually automated replenishment by store or channel — the AI layer converts forecasts into purchase orders your team approves in one click.',
    'Food & Beverage': 'For food and beverage, we automate shelf-life-aware allocation first — the AI layer decides which stock ships where based on remaining life and demand, cutting spoilage write-offs.',
    'Healthcare Logistics': 'For healthcare logistics, the first workflow is usually compliance-safe exception handling — the AI layer routes temperature or chain-of-custody exceptions with a full audit trail.',
    'Customs / Trade Compliance': 'For customs teams, the pilot is document AI: commercial invoices and packing lists read, classified and matched to declarations automatically, with humans reviewing only the exceptions.'
  },
  visibility: {
    '3PL / Freight Forwarding': 'For a 3PL, the platform becomes a customer-facing differentiator — branded tracking portals and proactive delay notifications that win RFPs against bigger competitors.',
    'Manufacturing': 'For a manufacturer, the platform focuses on inbound visibility: every component shipment tied to a production order, so planners see line impact the moment an ETA slips.',
    'Automotive Supply Chain': 'For automotive, the platform tracks multi-tier — not just your suppliers, but theirs — surfacing the tier-2 disruption that would otherwise reach you as a missed delivery.',
    'Cold Chain': 'For cold chain, every shipment carries live temperature alongside location. One screen shows what is late and what is warming, ranked by product value at risk.',
    'Retail / E-commerce': 'For retail and e-commerce, the platform links inbound POs to promise dates, so customer service sees delays before customers do and merchandising sees them before stockouts.',
    'Food & Beverage': 'For food and beverage, the platform pairs location with remaining shelf life — flagging loads that will arrive with too little life left to sell, while rerouting is still possible.',
    'Healthcare Logistics': 'For healthcare logistics, the platform provides regulator-ready chain of custody: every handoff, temperature reading and exception logged and exportable for audits.',
    'Customs / Trade Compliance': 'For customs-heavy flows, the platform tracks clearance status alongside physical movement, showing which shipments are stuck in documentation against those physically delayed.'
  }
};

let activeIndustry = INDUSTRIES[0];

function renderIndustries() {
  const wrap = document.getElementById('indswitch');
  wrap.innerHTML = '';
  INDUSTRIES.forEach(name => {
    const b = document.createElement('button');
    b.className = 'ind-chip' + (name === activeIndustry ? ' on' : '');
    b.textContent = name;
    b.type = 'button';
    b.setAttribute('role', 'tab');
    b.setAttribute('aria-selected', name === activeIndustry ? 'true' : 'false');
    b.addEventListener('click', () => { activeIndustry = name; renderIndustries(); renderUseCases(); });
    wrap.appendChild(b);
  });
  const sel = document.getElementById('f-industry');
  if (sel && !sel.options.length) {
    INDUSTRIES.forEach(n => { const o = document.createElement('option'); o.textContent = n; sel.appendChild(o); });
  }
}

function renderUseCases() {
  ['audit','integration','visibility'].forEach(key => {
    const el = document.querySelector('[data-usecase="' + key + '"]');
    if (!el) return;
    el.style.opacity = '0';
    setTimeout(() => { el.textContent = USE_CASES[key][activeIndustry] || ''; el.style.opacity = '1'; }, 140);
  });
}

/* ================= payback calculator ================= */
const SERVICE_MODEL = {
  audit:       { base: 15000, eff: 5,
                 note: 'The audit doesn\'t generate the savings — it identifies and sizes them. The figure reflects quick wins a typical audit surfaces in the first year.' },
  integration: { base: 75000, eff: 12,
                 note: 'Based on automating one to two high-volume planning decisions, in line with the ~12.7% average logistics cost reduction McKinsey reports for AI adopters. Savings usually begin partway through the pilot.' },
  visibility:  { base: 90000, eff: 8,
                 note: 'Savings here come from avoided expedites, fewer SLA penalties and less manual chasing. Customer retention gains are real but not counted above.' },
  forecast:    { base: 80000, eff: 15,
                 note: 'Assumes savings split between reduced stockouts and lower carrying cost on excess inventory; published forecast-error reductions range from 20% to 50%.' },
  route:       { base: 70000, eff: 12,
                 note: 'Assumes savings across fuel, driver hours and missed delivery windows on your current network.' },
  warehouse:   { base: 40000, eff: 18,
                 note: 'Reflects the payback on the automation investments the advisory ranks — not the advisory fee alone.' }
};

const money = n => '$' + Math.round(n).toLocaleString('en-CA');

function updateCalc() {
  const key = document.getElementById('calc-service').value;
  const spend = Math.max(0, Number(document.getElementById('calc-spend').value) || 0);
  const sizeMult = Number(document.getElementById('calc-size').value);
  const m = SERVICE_MODEL[key];

  const savings = spend * (m.eff / 100);
  const invest = m.base * sizeMult;
  const net3 = (savings * 3) - invest;
  const months = savings > 0 ? invest / (savings / 12) : 0;

  document.getElementById('r-savings').textContent = savings > 0 ? money(savings) + ' / yr' : '—';
  document.getElementById('r-invest').textContent = money(invest);
  document.getElementById('r-payback').textContent =
    savings <= 0 ? '—' : (months < 1 ? 'Under 1 month' : (months > 60 ? 'Over 5 years' : months.toFixed(1) + ' months'));

  const netEl = document.getElementById('r-net');
  netEl.textContent = net3 >= 0 ? money(net3) : '−' + money(Math.abs(net3));
  netEl.classList.toggle('pos', net3 >= 0);

  document.getElementById('r-note').textContent =
    m.note + ' Assumes a ' + m.eff + '% efficiency gain on the spend entered. Illustrative only — real scoping happens on a call.';
}

/* ================= live: ports ================= */
const PORTS = [
  { name: 'Vancouver',   lat: 49.29, lon: -123.11 },
  { name: 'Montreal',    lat: 45.55, lon: -73.54 },
  { name: 'Los Angeles', lat: 33.74, lon: -118.27 },
  { name: 'Rotterdam',   lat: 51.95, lon: 4.14 },
  { name: 'Shanghai',    lat: 31.23, lon: 121.47 },
  { name: 'Singapore',   lat: 1.26,  lon: 103.82 }
];

const WX = {0:'Clear',1:'Mainly clear',2:'Partly cloudy',3:'Overcast',45:'Fog',48:'Freezing fog',51:'Light drizzle',53:'Drizzle',55:'Dense drizzle',61:'Light rain',63:'Rain',65:'Heavy rain',66:'Freezing rain',67:'Heavy freezing rain',71:'Light snow',73:'Snow',75:'Heavy snow',80:'Light showers',81:'Showers',82:'Violent showers',85:'Snow showers',86:'Heavy snow showers',95:'Thunderstorm',96:'Storm with hail',99:'Severe storm'};
const SEVERE = [65,66,67,75,82,86,95,96,99];

function riskLevel(code, wind) {
  if (SEVERE.includes(code) || wind >= 50) return ['High', 'high'];
  if (wind >= 30 || [63,73,81,85].includes(code)) return ['Moderate', 'mod'];
  return ['Normal', 'low'];
}

let portState = null;

async function loadPorts() {
  const el = document.getElementById('ports');
  try {
    const results = await Promise.all(PORTS.map(async p => {
      const r = await fetch('https://api.open-meteo.com/v1/forecast?latitude=' + p.lat + '&longitude=' + p.lon + '&current_weather=true');
      if (!r.ok) throw new Error('fetch failed');
      const d = await r.json();
      return { p, cw: d.current_weather };
    }));

    el.innerHTML = results.map(({ p, cw }) => {
      const [label, cls] = riskLevel(cw.weathercode, cw.windspeed);
      return '<div class="port-row"><div><div class="port-name">' + p.name + '</div>' +
             '<div class="port-cond">' + (WX[cw.weathercode] || 'Conditions') + ' · ' + Math.round(cw.temperature) + '°C · ' + Math.round(cw.windspeed) + ' km/h</div></div>' +
             '<span class="risk ' + cls + '">' + label + '</span></div>';
    }).join('');

    document.getElementById('ports-updated').textContent =
      'Updated ' + new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

    const elevated = results.filter(({ cw }) => riskLevel(cw.weathercode, cw.windspeed)[1] !== 'low').length;
    portState = { total: results.length, elevated };
    renderTicker();
  } catch (e) {
    el.innerHTML = '<p class="skel">Port conditions are unavailable right now. Refresh the page to try again.</p>';
  }
}

/* ================= live: fx ================= */
let fxState = null;

async function loadFX() {
  const el = document.getElementById('fx');
  try {
    const r = await fetch('https://api.frankfurter.dev/v1/latest?base=CAD&symbols=USD,EUR,GBP,CNY,MXN');
    if (!r.ok) throw new Error('fetch failed');
    const d = await r.json();
    el.innerHTML = Object.entries(d.rates).map(([k, v]) =>
      '<div class="fx-row"><span class="fx-pair">CAD → ' + k + '</span><span class="fx-val">' + v.toFixed(4) + '</span></div>'
    ).join('');
    document.getElementById('fx-updated').textContent = 'ECB reference rates, ' + (d.date || 'today');
    fxState = { usd: d.rates.USD, eur: d.rates.EUR, date: d.date };
    renderTicker();
  } catch (e) {
    el.innerHTML = '<p class="skel">Exchange rates are unavailable right now. Refresh the page to try again.</p>';
  }
}

/* ================= hero ticker ================= */
function renderTicker() {
  const items = [];
  if (fxState) {
    items.push({ k: 'CAD / USD', v: fxState.usd.toFixed(4), c: '' });
    items.push({ k: 'CAD / EUR', v: fxState.eur.toFixed(4), c: '' });
  }
  if (portState) {
    const cls = portState.elevated === 0 ? 'g' : (portState.elevated > 2 ? 'r' : 'a');
    items.push({ k: 'Ports at elevated risk', v: portState.elevated + ' of ' + portState.total, c: cls });
  }
  items.push({ k: 'BoC policy rate', v: '2.50%', c: '' });
  items.push({ k: 'Drewry WCI / FEU', v: '$4,429', c: 'a' });

  if (!items.length) return;
  document.getElementById('ticker').innerHTML = items.map(i =>
    '<div class="ti"><span class="ti-k">' + i.k + '</span><span class="ti-v ' + i.c + '">' + i.v + '</span></div>'
  ).join('');
}

/* ================= contact form ================= */
document.getElementById('contact-form').addEventListener('submit', e => {
  e.preventDefault();
  const v = id => document.getElementById(id).value.trim();
  const body = encodeURIComponent(
    'Name: ' + v('f-name') + '\nCompany: ' + v('f-company') + '\nEmail: ' + v('f-email') +
    '\nIndustry: ' + document.getElementById('f-industry').value + '\n\n' + v('f-msg')
  );
  window.location.href = 'mailto:info@emirg-group.com?subject=' +
    encodeURIComponent('Enquiry from ' + v('f-company')) + '&body=' + body;
  document.getElementById('form-note').textContent = 'Your email client should now be open with the message ready to send.';
});

/* ================= nav ================= */
const toggle = document.getElementById('navtoggle');
const links = document.getElementById('navlinks');
toggle.addEventListener('click', () => {
  const open = links.classList.toggle('open');
  toggle.setAttribute('aria-expanded', String(open));
  toggle.textContent = open ? '✕' : '☰';
});
links.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
  links.classList.remove('open');
  toggle.textContent = '☰';
  toggle.setAttribute('aria-expanded', 'false');
}));

/* ================= scroll progress ================= */
const bar = document.getElementById('progress');
let ticking = false;
window.addEventListener('scroll', () => {
  if (ticking) return;
  ticking = true;
  requestAnimationFrame(() => {
    const max = document.documentElement.scrollHeight - window.innerHeight;
    bar.style.width = (max > 0 ? (window.scrollY / max) * 100 : 0) + '%';
    ticking = false;
  });
}, { passive: true });

/* ================= reveal + counters ================= */
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

function countUp(el) {
  const target = Number(el.dataset.count);
  if (!target || reduceMotion) return;
  const prefix = el.dataset.prefix || '';
  const suffix = el.dataset.suffix || '';
  const dur = 1100;
  const start = performance.now();
  const fmt = n => prefix + Math.round(n).toLocaleString('en-CA') + suffix;
  function frame(now) {
    const p = Math.min((now - start) / dur, 1);
    el.textContent = fmt(target * (1 - Math.pow(1 - p, 3)));
    if (p < 1) requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
}

const io = new IntersectionObserver(entries => {
  entries.forEach(en => {
    if (!en.isIntersecting) return;
    en.target.classList.add('in');
    en.target.querySelectorAll('.gap-fill, .tl-bar').forEach(f => { f.style.width = (f.dataset.w || 100) + '%'; });
    en.target.querySelectorAll('[data-count]').forEach(countUp);
    io.unobserve(en.target);
  });
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('.rev').forEach(el => io.observe(el));

/* ================= init ================= */
document.getElementById('year').textContent = new Date().getFullYear();
['calc-service','calc-spend','calc-size'].forEach(id =>
  document.getElementById(id).addEventListener('input', updateCalc));

renderIndustries();
renderUseCases();
updateCalc();
renderTicker();
loadPorts();
loadFX();
</script>
</body>
</html>
