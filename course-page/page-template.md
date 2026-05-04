# Interactive Course Page — HTML Template Reference

This document is the definitive reference for generating a self-contained interactive tutorial page. Follow this template exactly when building `page.html` from `content.json`.

## Design Language

Dark glassmorphism style with cosmic aesthetic:
- Deep navy background (#0c1021) with amber gold (#f59e0b) + purple (#8b5cf6) accents
- Multi-color accent system for module variety
- Five-font system: Noto Serif SC (serif), LXGW WenKai + Inter + Noto Sans SC (body text), JetBrains Mono (numbers/code)
- Glassmorphism cards with backdrop-filter blur
- Canvas neural constellation animation in hero
- All UI text in Chinese

---

## Complete HTML Structure

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{course_title}}</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=LXGW+WenKai:wght@300;400;700&family=Noto+Sans+SC:wght@300;400;500;600;700;900&family=Noto+Serif+SC:wght@600;700;900&family=JetBrains+Mono:wght@400;500&display=swap');

        :root {
            --bg: #0c1021; --bg2: #111633; --bg3: #171d3b;
            --sf: #151a32; --sf2: #1c2240;
            --bd: rgba(255,255,255,.06); --bd2: rgba(255,255,255,.1);
            --t: #f8fafc; --t2: rgba(255,255,255,.6); --t3: rgba(255,255,255,.35);
            --ac: #f59e0b; --ac2: #fbbf24; --pp: #8b5cf6; --bl: #60a5fa; --or: #fb923c; --rd: #f87171; --pk: #f472b6; --gn: #34d399;
            --r: 16px; --r2: 24px;
        }

        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }

        body {
            font-family: 'LXGW WenKai', 'Inter', 'Noto Sans SC', sans-serif;
            background: var(--bg); color: var(--t); line-height: 1.7;
            -webkit-font-smoothing: antialiased; overflow-x: hidden;
        }

        ::selection { background: var(--ac); color: var(--bg); }

        /* ── SIDEBAR ── */
        .sidebar {
            --sb-w: 280px;
            position: fixed; top: 0; left: 0; width: var(--sb-w); height: 100vh;
            background: rgba(10,13,28,.97); backdrop-filter: blur(32px);
            border-right: 1px solid var(--bd); z-index: 100;
            display: flex; flex-direction: column; overflow: hidden;
        }
        .sb-header { padding: 36px 28px 28px; border-bottom: 1px solid var(--bd); flex-shrink: 0; position: relative; }
        .sb-header::after { content: ''; position: absolute; bottom: 0; left: 28px; right: 28px; height: 1px; background: linear-gradient(90deg, var(--ac), var(--pp), transparent); opacity: .3; }
        .sb-logo { font-family: 'Noto Serif SC', serif; font-size: 16px; font-weight: 700; line-height: 1.5; color: var(--t); }
        .sb-logo em { font-style: normal; background: linear-gradient(135deg, var(--ac), var(--ac2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .sb-nav { flex: 1; overflow-y: auto; padding: 8px 0; }
        .sb-nav::-webkit-scrollbar { width: 0; }
        .sb-mod { display: flex; align-items: center; gap: 8px; padding: 28px 28px 8px; font-size: 12px; font-weight: 700; letter-spacing: 1px; color: var(--t3); text-decoration: none; transition: color .3s; }
        .sb-mod:hover { color: var(--t2); }
        .sb-mod.active { color: var(--ac); }
        .sb-mod::before { content: attr(data-num); font-family: 'JetBrains Mono', monospace; font-size: 10px; font-weight: 600; padding: 2px 6px; border-radius: 5px; background: rgba(255,255,255,.04); border: 1px solid rgba(255,255,255,.06); color: var(--t3); letter-spacing: 0; flex-shrink: 0; transition: all .3s; line-height: 1.4; }
        .sb-mod:hover::before { border-color: rgba(255,255,255,.12); color: var(--t2); }
        .sb-mod.active::before { background: rgba(245,158,11,.1); border-color: rgba(245,158,11,.25); color: var(--ac); }
        .sb-nav a.sb-link { display: flex; align-items: center; padding: 6px 28px 6px 48px; font-size: 13px; color: var(--t3); text-decoration: none; transition: all .3s; position: relative; line-height: 1.6; }
        .sb-nav a.sb-link::before { content: ''; position: absolute; left: 32px; top: 50%; transform: translateY(-50%); width: 4px; height: 4px; border-radius: 50%; background: rgba(255,255,255,.08); transition: all .3s; }
        .sb-nav a.sb-link:hover { color: var(--t2); }
        .sb-nav a.sb-link:hover::before { background: rgba(255,255,255,.25); }
        .sb-nav a.sb-link.active { color: var(--ac); font-weight: 500; background: linear-gradient(90deg, rgba(245,158,11,.06), transparent); }
        .sb-nav a.sb-link.active::before { background: var(--ac); box-shadow: 0 0 6px var(--ac); }
        .sb-footer { padding: 20px 28px; border-top: 1px solid var(--bd); flex-shrink: 0; position: relative; }
        .sb-footer::before { content: ''; position: absolute; top: 0; left: 28px; right: 28px; height: 1px; background: linear-gradient(90deg, transparent, var(--pp), transparent); opacity: .2; }
        .sb-prog-track { height: 3px; background: var(--bd2); border-radius: 2px; overflow: hidden; }
        .sb-prog-fill { height: 3px; background: linear-gradient(90deg, var(--ac), var(--pp)); width: 0%; transition: width .4s; border-radius: 2px; }
        .sb-prog-label { font-family: 'JetBrains Mono', monospace; font-size: 10px; color: var(--t3); margin-top: 10px; letter-spacing: .1em; }
        .main { margin-left: 280px; min-height: 100vh; }
        .menu-btn { display: none; position: fixed; top: 16px; left: 16px; z-index: 200; background: var(--sf); border: 1px solid var(--bd); border-radius: 12px; width: 40px; height: 40px; cursor: pointer; color: var(--t2); font-size: 16px; align-items: center; justify-content: center; }
        .overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,.6); backdrop-filter: blur(4px); z-index: 99; }

        /* ── HERO ── */
        .hero {
            min-height: 100vh; display: flex; align-items: center; justify-content: center;
            position: relative; overflow: hidden; padding: 120px 40px;
            background: radial-gradient(ellipse 80% 50% at 50% -20%, rgba(245,158,11,.08), transparent),
                        radial-gradient(ellipse 60% 40% at 80% 100%, rgba(139,92,246,.06), transparent), var(--bg);
        }
        .hero-canvas { position: absolute; inset: 0; opacity: .4; }
        .glass-float { position: absolute; border-radius: 20px; background: rgba(255,255,255,.03); backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,.06); }
        .gf1 { width: 200px; height: 120px; top: 12%; left: 8%; transform: rotate(-6deg); animation: gfloat1 8s ease-in-out infinite; }
        .gf2 { width: 160px; height: 100px; top: 18%; right: 10%; transform: rotate(4deg); animation: gfloat2 10s ease-in-out infinite; }
        .gf3 { width: 180px; height: 90px; bottom: 15%; left: 12%; transform: rotate(3deg); animation: gfloat1 12s ease-in-out infinite reverse; }
        .gf4 { width: 140px; height: 80px; bottom: 20%; right: 8%; transform: rotate(-5deg); animation: gfloat2 9s ease-in-out infinite; }
        .gf-inner { padding: 16px; font-size: 11px; color: var(--t3); letter-spacing: .5px; font-weight: 500; }
        .gf-inner .gf-icon { font-size: 20px; margin-bottom: 8px; display: block; }
        .gf-inner .gf-val { font-size: 22px; font-weight: 800; color: var(--t2); letter-spacing: -1px; }
        @keyframes gfloat1 { 0%,100%{transform:translateY(0) rotate(-6deg)} 50%{transform:translateY(-18px) rotate(-4deg)} }
        @keyframes gfloat2 { 0%,100%{transform:translateY(0) rotate(4deg)} 50%{transform:translateY(-14px) rotate(6deg)} }
        .hero-lines { position: absolute; inset: 0; overflow: hidden; }
        .h-line { position: absolute; height: 1px; left: -20%; right: -20%; background: linear-gradient(90deg, transparent, rgba(245,158,11,.12) 30%, rgba(139,92,246,.08) 70%, transparent); animation: hline 6s linear infinite; }
        .h-line:nth-child(1) { top: 25%; animation-delay: 0s; animation-duration: 7s; }
        .h-line:nth-child(2) { top: 50%; animation-delay: -2s; animation-duration: 9s; opacity: .6; }
        .h-line:nth-child(3) { top: 75%; animation-delay: -4s; animation-duration: 8s; opacity: .4; }
        @keyframes hline { 0%{transform:translateX(-10%)} 100%{transform:translateX(10%)} }
        .hero-c { position: relative; text-align: center; max-width: 900px; z-index: 2; }
        .hero-tag { display: inline-flex; align-items: center; gap: 8px; padding: 8px 20px; border: 1px solid rgba(245,158,11,.15); border-radius: 100px; font-size: 13px; font-weight: 500; color: var(--t2); margin-bottom: 48px; background: rgba(245,158,11,.04); backdrop-filter: blur(8px); }
        .hero-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--ac); box-shadow: 0 0 12px var(--ac); animation: pulse 2s infinite; }
        @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.4} }
        .hero h1 { font-family: 'Noto Serif SC', serif; font-size: clamp(48px, 7vw, 88px); font-weight: 900; line-height: 1.1; letter-spacing: -3px; margin-bottom: 32px; }
        .hero h1 em { font-style: normal; background: linear-gradient(135deg, var(--ac), var(--ac2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .hero-sub { font-size: 20px; color: var(--t2); font-weight: 300; max-width: 600px; margin: 0 auto 64px; }
        .hero-stats { display: flex; justify-content: center; gap: 64px; flex-wrap: wrap; }
        .stat-n { font-size: 48px; font-weight: 900; letter-spacing: -2px; background: linear-gradient(180deg, var(--t), var(--t3)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .stat-l { font-size: 12px; color: var(--t3); text-transform: uppercase; letter-spacing: 2px; font-weight: 600; margin-top: 4px; }
        .hero-scroll { position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%); display: flex; flex-direction: column; align-items: center; gap: 8px; color: var(--t3); font-size: 11px; letter-spacing: 2px; }
        .scroll-line { width: 1px; height: 40px; background: linear-gradient(180deg, var(--t3), transparent); animation: sd 2s infinite; }
        @keyframes sd { 0%{opacity:0;transform:translateY(-10px)} 50%{opacity:1} 100%{opacity:0;transform:translateY(10px)} }

        /* ── SECTIONS ── */
        .sec { padding: 140px 40px; max-width: 900px; margin: 0 auto; }
        .ch-lab { display: inline-flex; align-items: center; gap: 10px; margin-bottom: 24px; }
        .ch-n { font-size: 13px; font-weight: 700; letter-spacing: 3px; }
        .ch-line { width: 40px; height: 1px; background: var(--bd2); }
        .sec h2 { font-family: 'Noto Serif SC', serif; font-size: clamp(36px, 6vw, 64px); font-weight: 900; line-height: 1.15; letter-spacing: -2px; margin-bottom: 24px; }
        .sec h2 em { font-style: normal; background: linear-gradient(135deg, var(--ac), var(--ac2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .sec-d { font-size: 17px; color: var(--t2); font-weight: 300; max-width: 640px; line-height: 1.8; margin-bottom: 64px; }
        .divider { height: 1px; background: var(--bd); max-width: 900px; margin: 0 auto; }

        /* ── SECTION LABELS ── */
        .sec-label { font-size: 20px; color: var(--t); letter-spacing: 0; font-weight: 700; margin-bottom: 32px; padding-left: 16px; border-left: 3px solid var(--ac); line-height: 1.4; }

        /* ── CARDS ── */
        .card { background: var(--sf); border: 1px solid var(--bd); border-radius: var(--r2); padding: 32px; transition: .4s; position: relative; overflow: hidden; }
        .card:hover { border-color: var(--bd2) !important; transform: translateY(-2px); box-shadow: 0 8px 32px rgba(0,0,0,.3); }
        .card h3 { font-size: 20px; font-weight: 700; margin-bottom: 10px; letter-spacing: -.3px; }
        .card h4 { font-size: 15px; font-weight: 600; margin-bottom: 8px; }
        .card p { font-size: 14px; color: var(--t2); line-height: 1.8; }
        .g3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; }
        .g2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .g4 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .ci { width: 48px; height: 48px; border-radius: 12px; display: flex; align-items: center; justify-content: center; margin-bottom: 20px; font-size: 22px; }
        .tag { display: inline-block; font-size: 11px; font-weight: 700; padding: 4px 12px; border-radius: 100px; letter-spacing: .5px; margin-bottom: 14px; }
        .pill { padding: 4px 14px; border-radius: 100px; font-size: 12px; font-weight: 600; border: 1px solid var(--bd); color: var(--t2); display: inline-block; }
        .pills { display: flex; flex-wrap: wrap; gap: 8px; margin: 12px 0; }

        /* ── FLOW ── */
        .flow { display: flex; align-items: center; gap: 0; margin: 40px 0; flex-wrap: wrap; justify-content: center; }
        .flow-n { background: var(--sf); border: 1px solid var(--bd); border-radius: var(--r); padding: 18px 24px; text-align: center; min-width: 130px; transition: .3s; }
        .flow-n:hover { border-color: var(--ac); }
        .flow-n h4 { font-size: 14px; font-weight: 700; margin-bottom: 4px; }
        .flow-n p { font-size: 12px; color: var(--t3); margin: 0; }
        .flow-a { color: var(--t3); font-size: 20px; padding: 0 8px; flex-shrink: 0; }

        /* ── QUOTE ── */
        .quote { border-left: 2px solid var(--ac); padding: 20px 28px; margin: 36px 0; background: rgba(245,158,11,.04); border-radius: 0 var(--r2) var(--r2) 0; }
        .quote p { font-size: 16px; font-weight: 500; color: var(--t); line-height: 1.8; margin: 0; }
        .quote .qt-src { font-size: 13px; color: var(--t3); margin-top: 8px; font-weight: 400; }

        /* ── KEY POINTS ── */
        .key-points { border-left: 2px solid var(--pp); padding: 20px 28px; margin: 36px 0; background: rgba(139,92,246,.04); border-radius: 0 var(--r2) var(--r2) 0; }
        .kp-title { font-size: 12px; font-weight: 700; letter-spacing: 2px; color: var(--pp); margin-bottom: 16px; }
        .key-points ul { list-style: none; }
        .key-points li { padding: 6px 0; padding-left: 16px; position: relative; font-size: 14px; color: var(--t2); line-height: 1.7; }
        .key-points li::before { content: ''; position: absolute; left: 0; top: 14px; width: 4px; height: 4px; background: var(--pp); border-radius: 50%; }

        /* ── WARN BOX ── */
        .warn { border-left: 2px solid var(--or); padding: 20px 28px; margin: 36px 0; background: rgba(251,146,60,.04); border-radius: 0 var(--r2) var(--r2) 0; }
        .warn-title { font-size: 12px; font-weight: 700; letter-spacing: 2px; color: var(--or); margin-bottom: 12px; }
        .warn p { font-size: 14px; color: var(--t2); line-height: 1.7; }

        /* ── TABLE ── */
        .tbl { width: 100%; border-collapse: collapse; margin: 32px 0; font-size: 14px; }
        .tbl th { text-align: left; padding: 14px 16px; font-weight: 700; font-size: 12px; letter-spacing: 1px; color: var(--t3); border-bottom: 1px solid var(--bd2); background: var(--sf); }
        .tbl td { padding: 14px 16px; border-bottom: 1px solid var(--bd); color: var(--t2); line-height: 1.6; }
        .tbl tr:hover td { background: rgba(245,158,11,.02); }
        .tbl td:first-child { color: var(--t); font-weight: 600; }

        /* ── CONTENT BODY ── */
        .content-body p { margin-bottom: 28px; color: var(--t2); line-height: 2; font-size: 16px; text-indent: 2em; }
        .content-body p:last-child { margin-bottom: 0; }
        .content-body strong { font-weight: 700; color: var(--t); background: linear-gradient(to bottom, transparent 55%, rgba(245,158,11,.25) 55%); padding: 0 2px; border-radius: 2px; }

        /* ── LIST ── */
        .content-body ul, .content-body ol { margin: 16px 0; padding-left: 20px; }
        .content-body li { color: var(--t2); font-size: 14px; line-height: 1.8; margin-bottom: 6px; }

        /* ── EXERCISES ── */
        .exercise {
            margin: 36px 0; padding: 32px;
            background: var(--sf); border: 1px solid var(--bd); border-radius: var(--r2);
            transition: border-color .3s;
        }
        .exercise:hover { border-color: var(--bd2); }

        .ex-label {
            font-size: 12px; font-weight: 700; letter-spacing: 2px;
            color: var(--ac); margin-bottom: 16px;
        }

        .q-text {
            font-family: 'Noto Serif SC', serif; font-size: 17px; font-weight: 600;
            margin-bottom: 24px; color: var(--t); line-height: 1.6;
        }

        /* Choice options */
        .opts { display: flex; flex-direction: column; gap: 0; }

        .exercise label {
            display: flex; align-items: center;
            padding: 14px 0; border-bottom: 1px solid var(--bd);
            cursor: pointer; transition: all .25s;
            color: var(--t2); font-size: 14px;
        }
        .exercise label:last-of-type { border-bottom: none; }
        .exercise label:hover { padding-left: 8px; color: var(--t); }
        .exercise label input[type="radio"] { display: none; }

        .opt-mark {
            display: inline-flex; align-items: center; justify-content: center;
            width: 28px; height: 28px; border: 1px solid var(--bd2);
            border-radius: 50%; color: var(--t3);
            font-family: 'JetBrains Mono', monospace; font-size: 11px; font-weight: 500;
            margin-right: 16px; flex-shrink: 0; transition: all .25s;
        }
        .exercise label:hover .opt-mark { border-color: var(--ac); color: var(--ac); }

        .exercise label.correct { color: var(--gn); }
        .exercise label.correct .opt-mark { background: var(--gn); border-color: var(--gn); color: var(--bg); }
        .exercise label.incorrect { color: var(--rd); }
        .exercise label.incorrect .opt-mark { background: var(--rd); border-color: var(--rd); color: var(--bg); }

        /* Fill input */
        .fill-row { display: flex; align-items: center; gap: 16px; }

        .exercise input[type="text"] {
            padding: 12px 0; border: none; border-bottom: 1px solid var(--bd2);
            font-size: 15px; width: 320px; background: transparent;
            color: var(--t); transition: border-color .25s;
            font-family: 'Inter', 'Noto Sans SC', sans-serif; outline: none; font-weight: 300;
        }
        .exercise input[type="text"]::placeholder { color: var(--t3); font-weight: 300; }
        .exercise input[type="text"]:focus { border-bottom-color: var(--ac); }

        .exercise button {
            padding: 10px 28px; background: var(--ac); color: var(--bg);
            border: none; border-radius: var(--r); font-size: 13px; font-weight: 600;
            cursor: pointer; transition: all .3s;
            font-family: 'Inter', 'Noto Sans SC', sans-serif; letter-spacing: .04em;
        }
        .exercise button:hover { background: var(--ac2); }
        .exercise button:active { transform: scale(0.97); }

        /* Feedback */
        .feedback {
            display: none; margin-top: 16px; padding: 12px 0;
            font-size: 13px; font-weight: 400; border-top: 1px solid var(--bd);
        }
        .feedback.correct { display: block; color: var(--gn); }
        .feedback.incorrect { display: block; color: var(--rd); }

        /* ── DIAGRAMS ── */
        .diagram {
            margin: 36px 0; padding: 40px 40px 36px;
            background: var(--sf); border: 1px solid var(--bd); border-radius: var(--r2);
            text-align: center; position: relative; overflow: hidden;
        }
        .diagram-label {
            font-size: 12px; font-weight: 700; letter-spacing: 2px;
            color: var(--ac); margin-bottom: 24px; text-align: left;
        }
        .diagram svg { max-width: 100%; height: auto; display: block; margin: 0 auto; }

        /* ── SECTION DIVIDER ── */
        .section-divider { width: 48px; height: 1px; background: var(--bd2); margin: 0 0 72px; }

        /* ── BTT ── */
        .btt { position: fixed; bottom: 32px; right: 32px; width: 48px; height: 48px; border-radius: 50%; background: var(--sf); border: 1px solid var(--bd); display: flex; align-items: center; justify-content: center; cursor: pointer; z-index: 50; opacity: 0; pointer-events: none; transition: .3s; font-size: 14px; color: var(--t3); }
        .btt.visible { opacity: 1; pointer-events: auto; }
        .btt:hover { background: var(--ac); border-color: var(--ac); color: var(--bg); }

        /* ── FOOTER ── */
        .page-footer { padding: 80px 40px; text-align: center; font-size: 12px; color: var(--t3); letter-spacing: 1px; }
        .footer-mark { font-family: 'Noto Serif SC', serif; font-size: 18px; color: var(--t); margin-bottom: 12px; }
        .footer-mark em { font-style: normal; background: linear-gradient(135deg, var(--ac), var(--pp)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        /* ── SCROLL REVEAL ── */
        .rv { opacity: 1; transform: none; transition: opacity .8s ease, transform .8s ease; }
        html.js-ready .rv { opacity: 0; transform: translateY(40px); }
        html.js-ready .rv.v { opacity: 1; transform: none; }

        /* ── RESPONSIVE ── */
        @media (max-width: 768px) {
            .menu-btn { display: flex; }
            .sidebar { transform: translateX(-100%); transition: transform .4s cubic-bezier(.4,0,.2,1); }
            .sidebar.open { transform: translateX(0); }
            .sidebar.open ~ .overlay { display: block; }
            .main { margin-left: 0; }
            .hero { padding: 100px 20px; }
            .hero-stats { gap: 32px; }
            .sec { padding: 80px 20px; }
            .g3, .g2, .g4 { grid-template-columns: 1fr; }
            .flow { flex-direction: column; }
            .flow-a { transform: rotate(90deg); }
            .tbl { font-size: 12px; }
            .tbl th, .tbl td { padding: 10px 8px; }
            .fill-row { flex-direction: column; align-items: stretch; }
            .exercise input[type="text"] { width: 100%; }
            .exercise button { align-self: flex-start; }
        }
    </style>
</head>
<body>

<!-- ── SIDEBAR ── -->
<button class="menu-btn" id="menuBtn">&#9776;</button>
<div class="overlay" id="overlay"></div>

<aside class="sidebar" id="sidebar">
    <div class="sb-header">
        <div class="sb-logo">{{sidebar_logo_line1}} <em>{{sidebar_logo_line2}}</em></div>
    </div>
    <nav class="sb-nav">
        <!-- For each module: -->
        <a class="sb-mod" data-num="{{zero_padded_moduleIdx}}" href="#m{{moduleIdx}}">{{module_short_name}}</a>
        <!-- For each section in that module: -->
        <a class="sb-link" href="#s{{moduleIdx}}-{{sectionIdx}}">{{section_title}}</a>
    </nav>
    <div class="sb-footer">
        <div class="sb-prog-track"><div class="sb-prog-fill" id="progFill"></div></div>
        <div class="sb-prog-label"><span id="progCount">0</span> / {{total_sections}} 小节</div>
    </div>
</aside>

<!-- ── MAIN ── -->
<main class="main">

<!-- ── HERO ── -->
<section class="hero">
<canvas class="hero-canvas" id="heroCanvas"></canvas>
<div class="hero-lines"><div class="h-line"></div><div class="h-line"></div><div class="h-line"></div></div>
<!-- 4 floating glass elements with course-relevant labels -->
<div class="glass-float gf1"><div class="gf-inner"><span class="gf-icon">&#9671;</span>{{gf1_label}}<div class="gf-val">{{gf1_value}}</div></div></div>
<div class="glass-float gf2"><div class="gf-inner"><span class="gf-icon">&#9674;</span>{{gf2_label}}<div class="gf-val">{{gf2_value}}</div></div></div>
<div class="glass-float gf3"><div class="gf-inner"><span class="gf-icon">&#9651;</span>{{gf3_label}}<div class="gf-val">{{gf3_value}}</div></div></div>
<div class="glass-float gf4"><div class="gf-inner"><span class="gf-icon">&#9670;</span>{{gf4_label}}<div class="gf-val">{{gf4_value}}</div></div></div>
<div class="hero-c">
    <div class="hero-tag"><span class="hero-dot"></span> {{hero_tag_text}}</div>
    <h1>{{title_line1}}<br><em>{{title_line2_italic}}</em></h1>
    <p class="hero-sub">{{course_description}}</p>
    <div class="hero-stats">
        <div><div class="stat-n">{{module_count_padded}}</div><div class="stat-l">MODULES</div></div>
        <div><div class="stat-n">{{section_count}}</div><div class="stat-l">SECTIONS</div></div>
        <div><div class="stat-n">{{exercise_count}}</div><div class="stat-l">EXERCISES</div></div>
    </div>
</div>
<div class="hero-scroll"><span>SCROLL</span><div class="scroll-line"></div></div>
</section>

<!-- For each module: -->
<div class="divider"></div>
<section class="sec" id="m{{moduleIdx}}">
<div class="rv">
    <div class="ch-lab"><span class="ch-n" style="color:var(--{{module_color}})">MODULE {{zero_padded_moduleIdx}}</span><span class="ch-line"></span></div>
    <h2>{{module_title_line1}}<br><em>{{module_title_line2}}</em></h2>
    <p class="sec-d">{{module_description}}</p>
</div>

<!-- For each section in that module: -->
<div class="rv" id="s{{moduleIdx}}-{{sectionIdx}}">
    <p class="sec-label"><span style="font-family:JetBrains Mono,monospace;font-size:16px;color:var(--ac);font-weight:500;margin-right:8px">{{moduleIdx}}.{{sectionIdx}}</span>{{section_title}}</p>
    <div class="content-body">
        <!-- Render section.content: split into 2-3 short paragraphs at sentence boundaries -->
        <!-- Each paragraph gets text-indent:2em automatically via CSS -->
        <!-- Wrap KEY concepts in <strong> tags for amber underline highlight effect -->
        <!-- Only bold the truly important insights, not every term occurrence -->
        <p>Paragraph content with <strong>key insight</strong> highlighted.</p>
    </div>

    <!-- OPTIONAL: Diagram (if the section content warrants a visual) -->
    <div class="diagram">
        <div class="diagram-label">图示 — {{diagram_description}}</div>
        <!-- SVG diagram here — see SVG Guidelines below -->
    </div>

    <!-- Key points -->
    <div class="key-points">
        <div class="kp-title">核心要点</div>
        <ul>
            <li>{{key_point}}</li>
        </ul>
    </div>

    <!-- For each exercise: -->

    <!-- Choice exercise -->
    <div class="exercise" data-type="choice" data-answer="{{correct_index}}">
        <div class="ex-label">练习</div>
        <p class="q-text">{{question_text}}</p>
        <div class="opts">
            <label onclick="checkChoice(this,0)"><input type="radio" name="ex-{{moduleIdx}}-{{sectionIdx}}-{{exerciseIdx}}"><span class="opt-mark">A</span>{{option_text}}</label>
            <label onclick="checkChoice(this,1)"><input type="radio" name="ex-{{moduleIdx}}-{{sectionIdx}}-{{exerciseIdx}}"><span class="opt-mark">B</span>{{option_text}}</label>
            <label onclick="checkChoice(this,2)"><input type="radio" name="ex-{{moduleIdx}}-{{sectionIdx}}-{{exerciseIdx}}"><span class="opt-mark">C</span>{{option_text}}</label>
            <label onclick="checkChoice(this,3)"><input type="radio" name="ex-{{moduleIdx}}-{{sectionIdx}}-{{exerciseIdx}}"><span class="opt-mark">D</span>{{option_text}}</label>
        </div>
        <div class="feedback"></div>
    </div>

    <!-- Fill exercise -->
    <div class="exercise" data-type="fill" data-answer="{{correct_answer}}">
        <div class="ex-label">练习</div>
        <p class="q-text">{{question_text_with_blank}}</p>
        <div class="fill-row"><input type="text" placeholder="请输入答案"><button onclick="checkFill(this)">提交</button></div>
        <div class="feedback"></div>
    </div>

    <!-- Between sections (except after last section in module): -->
    <div class="section-divider"></div>
</div>

</section>

<!-- After all modules: -->
<div class="divider"></div>
<div class="page-footer">
    <div class="footer-mark">{{title_line1}} <em>{{title_line2_italic}}</em></div>
    <div style="font-size:12px;color:var(--t3);letter-spacing:1px;margin-top:8px">{{module_count}} 个模块 · {{section_count}} 个小节 · {{exercise_count}} 道练习</div>
</div>

</main>

<button class="btt" id="btt" onclick="window.scrollTo({top:0,behavior:'smooth'})">&#8593;</button>

<script>
document.documentElement.classList.add('js-ready');

// Scroll-reveal animation
var obs = new IntersectionObserver(function(entries) {
    entries.forEach(function(e) { if (e.isIntersecting) e.target.classList.add('v'); });
}, { threshold: 0.1 });
document.querySelectorAll('.rv').forEach(function(el) { obs.observe(el); });

// Scroll-based active section tracking + progress
window.addEventListener('scroll', function() {
    var h = document.documentElement;
    var btt = document.getElementById('btt');
    btt.classList.toggle('visible', h.scrollTop > 500);

    var allSubs = document.querySelectorAll('[id^="s"]');
    var activeId = '';
    allSubs.forEach(function(s) {
        if (window.scrollY >= s.offsetTop - 200) activeId = s.id;
    });

    var activeMod = '';
    document.querySelectorAll('.sec').forEach(function(s) {
        if (window.scrollY >= s.offsetTop - 200) activeMod = s.id;
    });

    document.querySelectorAll('.sb-link').forEach(function(l) {
        l.classList.toggle('active', l.getAttribute('href') === '#' + activeId);
    });
    document.querySelectorAll('.sb-mod').forEach(function(m) {
        m.classList.toggle('active', m.getAttribute('href') === '#' + activeMod);
    });

    var visited = 0;
    allSubs.forEach(function(s) {
        if (window.scrollY >= s.offsetTop - 300) visited++;
    });
    var total = allSubs.length;
    var pct = (visited / total) * 100;
    document.getElementById('progFill').style.width = pct + '%';
    document.getElementById('progCount').textContent = visited;
});

// Choice exercise check
function checkChoice(label, idx) {
    var ex = label.closest('.exercise');
    var ans = parseInt(ex.dataset.answer);
    var labels = ex.querySelectorAll('label');
    var fb = ex.querySelector('.feedback');
    labels.forEach(function(l) { l.classList.remove('correct','incorrect'); l.style.pointerEvents = 'none'; });
    if (idx === ans) {
        label.classList.add('correct');
        fb.textContent = '\u2713 回答正确';
        fb.className = 'feedback correct';
    } else {
        label.classList.add('incorrect');
        labels[ans].classList.add('correct');
        fb.textContent = '\u2717 回答错误，正确答案已标记';
        fb.className = 'feedback incorrect';
    }
}

// Fill exercise check
function checkFill(btn) {
    var ex = btn.closest('.exercise');
    var input = ex.querySelector('input[type="text"]');
    var ans = ex.dataset.answer;
    var fb = ex.querySelector('.feedback');
    if (input.value.trim() === ans.trim()) {
        fb.textContent = '\u2713 回答正确';
        fb.className = 'feedback correct';
    } else {
        fb.textContent = '\u2717 正确答案：' + ans;
        fb.className = 'feedback incorrect';
    }
}

// Mobile: sidebar toggle
(function() {
    var btn = document.getElementById('menuBtn');
    var sidebar = document.getElementById('sidebar');
    var overlay = document.getElementById('overlay');
    if (!btn || !sidebar) return;
    btn.addEventListener('click', function() { sidebar.classList.toggle('open'); });
    overlay.addEventListener('click', function() { sidebar.classList.remove('open'); });
    document.querySelectorAll('.sb-link, .sb-mod').forEach(function(l) {
        l.addEventListener('click', function() {
            if (window.innerWidth <= 768) sidebar.classList.remove('open');
        });
    });
})();

// Fill: submit on Enter key
document.querySelectorAll('.exercise[data-type="fill"] input[type="text"]').forEach(function(i) {
    i.addEventListener('keypress', function(e) { if (e.key === 'Enter') i.parentElement.querySelector('button').click(); });
});

// ── Neural constellation canvas ──
(function() {
    var cv = document.getElementById('heroCanvas');
    if (!cv) return;
    var ctx = cv.getContext('2d');
    var nodes = [], mouse = { x: -999, y: -999 };
    var NUM = 60, DIST = 140;

    function resize() {
        cv.width = cv.parentElement.offsetWidth;
        cv.height = cv.parentElement.offsetHeight;
    }
    resize();
    window.addEventListener('resize', resize);

    for (var i = 0; i < NUM; i++) {
        nodes.push({
            x: Math.random() * cv.width,
            y: Math.random() * cv.height,
            vx: (Math.random() - 0.5) * 0.3,
            vy: (Math.random() - 0.5) * 0.3,
            r: Math.random() * 2 + 1
        });
    }

    cv.parentElement.addEventListener('mousemove', function(e) {
        var rect = cv.getBoundingClientRect();
        mouse.x = e.clientX - rect.left;
        mouse.y = e.clientY - rect.top;
    });
    cv.parentElement.addEventListener('mouseleave', function() { mouse.x = -999; mouse.y = -999; });

    function draw() {
        ctx.clearRect(0, 0, cv.width, cv.height);
        for (var i = 0; i < NUM; i++) {
            var n = nodes[i];
            n.x += n.vx; n.y += n.vy;
            if (n.x < 0 || n.x > cv.width) n.vx *= -1;
            if (n.y < 0 || n.y > cv.height) n.vy *= -1;

            var dm = Math.hypot(n.x - mouse.x, n.y - mouse.y);
            if (dm < 200) {
                n.vx += (n.x - mouse.x) * 0.00005;
                n.vy += (n.y - mouse.y) * 0.00005;
            }

            ctx.beginPath();
            ctx.arc(n.x, n.y, n.r, 0, Math.PI * 2);
            ctx.fillStyle = 'rgba(245,158,11,' + (0.3 + n.r * 0.1) + ')';
            ctx.fill();

            for (var j = i + 1; j < NUM; j++) {
                var m = nodes[j];
                var d = Math.hypot(n.x - m.x, n.y - m.y);
                if (d < DIST) {
                    ctx.beginPath();
                    ctx.moveTo(n.x, n.y);
                    ctx.lineTo(m.x, m.y);
                    ctx.strokeStyle = 'rgba(139,92,246,' + (0.15 * (1 - d / DIST)) + ')';
                    ctx.stroke();
                }
            }
        }
        requestAnimationFrame(draw);
    }
    draw();
})();
</script>

</body>
</html>
```

---

## Template Variables

| Variable | Source | Example |
|----------|--------|---------|
| `{{course_title}}` | `content.json` → `title` | AI大模型通用原理 |
| `{{sidebar_logo_line1}}` | First part of title | AI |
| `{{sidebar_logo_line2}}` | Key phrase (rendered with gradient) | 大模型原理 |
| `{{title_line1}}` | Title before the em keyword | AI大模型 |
| `{{title_line2_italic}}` | Key phrase rendered in gradient accent | 通用原理 |
| `{{hero_tag_text}}` | Short course descriptor | 交互式课程 |
| `{{course_description}}` | One-sentence summary | 从技术体系到训练流程... |
| `{{module_short_name}}` | Short label for sidebar (2-6 chars) | AI技术体系 |
| `{{module_color}}` | CSS variable name for module accent | ac, pp, bl, or, rd, gn, pk, ac2 |
| `{{module_title_line1}}` | First line of module h2 | AI |
| `{{module_title_line2}}` | Second line (rendered with gradient) | 技术体系概览 |
| `{{module_description}}` | One-sentence module summary | 人工智能的层级包含关系 |
| `{{moduleIdx}}` | 1-based module index | 1, 2, 3 |
| `{{sectionIdx}}` | 1-based section index within module | 1, 2, 3 |
| `{{diagram_description}}` | From `section.diagram.description` | Transformer 结构示意 |
| `{{total_sections}}` | Total section count | 15 |
| `{{module_count}}` | Number of modules | 5 |
| `{{section_count}}` | Number of sections | 15 |
| `{{exercise_count}}` | Total number of exercises | 20 |
| `{{gf1_label}}` - `{{gf4_label}}` | Glass float labels (course keywords) | LLM, Transformer |
| `{{gf1_value}}` - `{{gf4_value}}` | Glass float values (subtitles) | 大语言模型, 注意力机制 |

## Module Color Cycling

Assign colors to modules in rotating order for visual variety:

| Module | Color Variable | CSS Value |
|--------|---------------|-----------|
| 1 | `--ac` | #f59e0b (amber) |
| 2 | `--pp` | #8b5cf6 (purple) |
| 3 | `--or` | #fb923c (orange) |
| 4 | `--bl` | #60a5fa (blue) |
| 5 | `--ac` | #f59e0b (amber, repeat) |
| 6 | `--pp` | #8b5cf6 (purple, repeat) |
| 7 | `--ac2` | #fbbf24 (gold) |
| 8 | `--rd` | #f87171 (red) |

For module h2 titles, the second line uses `<em>` with the default amber gradient. To use a different gradient for variety, apply inline style:
```html
<span style="background:linear-gradient(135deg,var(--pp),var(--bl));-webkit-background-clip:text;-webkit-text-fill-color:transparent">标题</span>
```

## Content Rendering Rules

1. **Paragraphs**: Split `section.content` into 2-3 short paragraphs at sentence boundaries (after 。！？；). Each paragraph auto-indents via `text-indent:2em`
2. **Bold/highlight**: Deep-read the content and wrap ONLY the truly key insights in `<strong>` tags — the CSS applies an amber underline-highlight effect. Bold sparingly: 2-4 per section, only the core insight. Not every occurrence of a term.
3. **Key points**: Render as `<li>` items inside `.key-points > ul`. Each item gets a purple dot via CSS `::before`
4. **Tables**: Use `.tbl` class for data tables. First column auto-styled as bold white text
5. **Flows**: Use `.flow` + `.flow-n` + `.flow-a` (→) for process/pipeline diagrams
6. **Cards**: Use `.card` in `.g2` or `.g3` grids for comparison/category content
7. **Quotes**: Use `.quote` for highlighted statements or insights
8. **Warnings**: Use `.warn` with `.warn-title` for cautionary notes
9. **Section labels**: Use `<p class="sec-label">` with a `<span>` for the number in JetBrains Mono amber: `<span style="font-family:JetBrains Mono,monospace;font-size:16px;color:var(--ac);font-weight:500;margin-right:8px">1.1</span>标题文字`
10. **Section dividers**: Place `<div class="section-divider"></div>` between sections within the same module. Do NOT place one after the last section before a new module header
11. **Scroll reveal**: Wrap each section and module header intro in `<div class="rv">`
12. **Sidebar module labels**: Use `data-num` attribute for zero-padded module index badge: `<a class="sb-mod" data-num="01" href="#m1">模块名</a>`
13. **Exercise names**: Must be unique. Format: `ex-{{moduleIdx}}-{{sectionIdx}}-{{exerciseIdx}}` (exerciseIdx is 0-based)
14. **Choice options**: Use ABCD marks. Support 3 or 4 options per the content.json data
15. **Font system**: Body text uses LXGW WenKai (霞鹜文楷) for elegant Chinese reading; titles use Noto Serif SC; numbers/code use JetBrains Mono

## SVG Diagram Guidelines

When generating diagrams for sections that benefit from visual explanation:

**Style rules (dark theme):**
- Use the dark color palette: `var(--sf)` (card bg), `var(--bd)` (borders), `var(--t)` (white text), `var(--t2)` (muted text), `var(--t3)` (dim text)
- Accent fills: `rgba(245,158,11,.1)` (amber tint), `rgba(139,92,246,.1)` (purple tint), `rgba(96,165,250,.1)` (blue tint)
- Rounded shapes: `rx="14"` to `rx="20"` for pill shapes
- Drop shadows: `feDropShadow dx="0" dy="2" stdDeviation="3" flood-opacity="0.15"`
- Arrow markers: thin chevron-style, stroke only (no filled triangles), color `var(--t3)`
- Text: use `'Inter','Noto Sans SC',sans-serif` for labels, `'JetBrains Mono',monospace` for numbers/codes
- **All labels in Chinese**. English technical terms as secondary subtitles only (smaller, lighter)
- Each diagram's SVG IDs must be prefixed with a unique namespace (e.g., `g1-`, `g2-`) to avoid conflicts
- Use `fill="#151a32"` for shape backgrounds, `stroke="rgba(255,255,255,.1)"` for borders

**Do NOT create diagrams for every section.** Only add a diagram when the concept has a clear visual structure (flow, comparison, hierarchy, spatial relationship). Text-heavy or list-oriented sections are better served by key points alone.
