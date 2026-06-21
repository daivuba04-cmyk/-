<html lang="zh-Hant-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="武伯大 Vũ Bá Đại - 中國文學研究者、漢喃字研究者、華語教學學習者、古箏演奏者。在語言、文化與科技之間，探索知識與人生的更多可能。">
  <meta name="theme-color" content="#12171a">
  <title>武伯大 Vũ Bá Đại ｜ 個人品牌網站</title>
  
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@300;400;500;600&family=Noto+Serif+TC:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    /* ==========================================
       1. 全域變數與書院風重設 (Reset & Variables)
       ========================================== */
    :root {
      --paper-white: #F8F5EF;
      --ink-black: #12171a;
      --ink-deep: #1c2327;
      --bronze-gold: #B08D57;
      --bamboo-green: #4F6F52;
      --overlay-dark: rgba(0, 0, 0, 0.5);
      --font-serif: "Noto Serif TC", "Georgia", serif;
      --font-display: "Instrument Serif", "Noto Serif TC", serif;
      --font-sans: "Inter", "PingFang TC", "Microsoft JhengHei", sans-serif;
      --transition-smooth: all 0.6s cubic-bezier(0.25, 1, 0.5, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: var(--ink-black);
      color: var(--paper-white);
      font-family: var(--font-sans);
      -webkit-font-smoothing: antialiased;
    }

    .scroll-container {
      width: 100%;
      height: 100vh;
      overflow-y: scroll;
      scroll-snap-type: y mandatory;
      scroll-behavior: smooth;
      scrollbar-width: none;
      -ms-overflow-style: none;
      position: relative;
      z-index: 1;
    }

    .scroll-container::-webkit-scrollbar {
      display: none;
    }

    /* ==========================================
       2. 電影級背景影片與半透明遮罩
       ========================================== */
    .video-bg-container {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: -2;
      pointer-events: none;
      overflow: hidden;
    }

    .video-bg-container video {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .video-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      background-color: var(--overlay-dark);
      z-index: -1;
      pointer-events: none;
    }

    /* ==========================================
       3. 玻璃擬態古典導覽列 (Navbar)
       ========================================== */
    header {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 100;
      background: rgba(18, 23, 26, 0.65);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(176, 141, 87, 0.15);
      transition: var(--transition-smooth);
    }

    .navbar {
      max-width: 1400px;
      margin: 0 auto;
      padding: 18px 32px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.8rem;
      letter-spacing: 1px;
      color: var(--paper-white);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo span {
      color: var(--bronze-gold);
      font-size: 0.85rem;
      border: 1px solid var(--bronze-gold);
      padding: 2px 8px;
      border-radius: 4px;
      font-family: var(--font-sans);
      font-weight: 400;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 24px;
      align-items: center;
    }

    .nav-links a {
      color: rgba(248, 245, 239, 0.65);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 400;
      transition: var(--transition-smooth);
      position: relative;
      padding: 6px 0;
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      width: 0;
      height: 1px;
      background-color: var(--bronze-gold);
      transition: var(--transition-smooth);
      transform: translateX(-50%);
    }

    .nav-links a:hover,
    .nav-links a.active {
      color: var(--bronze-gold);
    }

    .nav-links a:hover::after,
    .nav-links a.active::after {
      width: 100%;
    }

    .nav-cta {
      border: 1px solid var(--bronze-gold);
      padding: 6px 18px !important;
      border-radius: 30px;
      background: rgba(176, 141, 87, 0.05);
    }

    .nav-cta:hover {
      background: var(--bronze-gold) !important;
      color: var(--ink-black) !important;
    }

    .menu-toggle {
      display: none;
      flex-direction: column;
      gap: 6px;
      cursor: pointer;
      background: none;
      border: none;
      padding: 4px;
    }

    .menu-toggle span {
      display: block;
      width: 25px;
      height: 2px;
      background-color: var(--paper-white);
      transition: var(--transition-smooth);
    }

    /* ==========================================
       4. 滾動區塊設定 (Section Layouts)
       ========================================== */
    .section {
      width: 100%;
      height: 100vh;
      scroll-snap-align: start;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      box-sizing: border-box;
      padding: 100px 24px 40px;
      overflow: hidden;
    }

    .section-content {
      max-width: 1200px;
      width: 100%;
      max-height: 80vh;
      overflow-y: auto;
      scrollbar-width: none;
      padding: 10px;
      overflow-x: hidden;
    }

    .section-content::-webkit-scrollbar {
      display: none;
    }

    /* Animation Classes */
    .anim-up { opacity: 0; transform: translateY(50px); transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.25, 1, 0.5, 1); }
    .anim-down { opacity: 0; transform: translateY(-40px); transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.25, 1, 0.5, 1); }
    .anim-left { opacity: 0; transform: translateX(-50px); transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.25, 1, 0.5, 1); }
    .anim-right { opacity: 0; transform: translateX(50px); transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.25, 1, 0.5, 1); }
    .anim-zoom { opacity: 0; transform: scale(0.85); transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.25, 1, 0.5, 1); }

    .section.active .anim-up, .section.active .anim-down, 
    .section.active .anim-left, .section.active .anim-right { opacity: 1; transform: translate(0, 0); }
    .section.active .anim-zoom { opacity: 1; transform: scale(1); }

    .delay-100 { transition-delay: 0.1s; }
    .delay-200 { transition-delay: 0.2s; }
    .delay-300 { transition-delay: 0.3s; }
    .delay-400 { transition-delay: 0.4s; }
    .delay-500 { transition-delay: 0.5s; }

    /* ==========================================
       5. 新東方書院排版元素
       ========================================== */
    .shuyuan-title {
      font-family: var(--font-serif);
      font-size: clamp(2.2rem, 3.8vw, 3.2rem);
      font-weight: 700;
      color: var(--paper-white);
      margin-bottom: 20px;
      line-height: 1.25;
      border-left: 3px solid var(--bronze-gold);
      padding-left: 16px;
    }

    .shuyuan-subtitle {
      font-family: var(--font-serif);
      font-size: clamp(1.05rem, 1.8vw, 1.35rem);
      color: var(--bronze-gold);
      margin-bottom: 28px;
      letter-spacing: 2px;
    }

    .classic-para {
      font-size: 1rem;
      line-height: 1.85;
      color: rgba(248, 245, 239, 0.85);
      margin-bottom: 18px;
      text-align: justify;
    }

    .gold-highlight {
      color: var(--bronze-gold);
      font-weight: 600;
    }

    /* ==========================================
       6. 各 Section 客製化樣式
       ========================================== */
    .home-hero { text-align: center; max-width: 950px; }
    .hero-avatar { width: 160px; height: 160px; border-radius: 50%; object-fit: cover; border: 2px solid var(--bronze-gold); box-shadow: 0 10px 30px rgba(0,0,0,0.6); margin: 0 auto 24px; display: block; transition: var(--transition-smooth); }
    .hero-avatar:hover { transform: scale(1.05); box-shadow: 0 12px 35px rgba(176, 141, 87, 0.4); }
    .home-hero .shuyuan-title { border-left: none; padding-left: 0; letter-spacing: 3px; }
    .hero-btn-group { margin-top: 36px; display: flex; justify-content: center; gap: 16px; flex-wrap: wrap; }

    .btn-classic {
      font-family: var(--font-serif); font-size: 1rem; padding: 10px 32px;
      text-decoration: none; border-radius: 2px; transition: var(--transition-smooth);
      letter-spacing: 2px; display: inline-block;
    }
    .btn-classic.gold { background-color: var(--bronze-gold); color: var(--ink-black); border: 1px solid var(--bronze-gold); }
    .btn-classic.gold:hover { background-color: transparent; color: var(--bronze-gold); box-shadow: 0 0 15px rgba(176, 141, 87, 0.25); }
    .btn-classic.outline { border: 1px solid rgba(248, 245, 239, 0.3); color: var(--paper-white); }
    .btn-classic.outline:hover { border-color: var(--bronze-gold); color: var(--bronze-gold); }

    .about-grid { display: grid; grid-template-columns: 1.3fr 1fr; gap: 40px; align-items: start; }
    .about-text { border-right: 1px dashed rgba(176, 141, 87, 0.15); padding-right: 32px; }
    .about-meta { display: flex; flex-direction: column; gap: 20px; }
    .meta-box { background: rgba(28, 35, 39, 0.5); border: 1px solid rgba(176, 141, 87, 0.12); padding: 20px; border-radius: 4px; }
    .meta-box h3 { font-family: var(--font-serif); color: var(--bronze-gold); margin-bottom: 10px; font-size: 1.15rem; }
    .meta-box ul { list-style-type: none; padding-left: 0; }
    .meta-box li { margin-bottom: 6px; font-size: 0.9rem; color: rgba(248, 245, 239, 0.85); display: flex; align-items: center; gap: 8px; }
    .meta-box li::before { content: '✦'; color: var(--bronze-gold); font-size: 0.75rem; }

    .video-wrapper {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%;
      height: 0;
      overflow: hidden;
      border-radius: 4px;
      border: 1px dashed rgba(176, 141, 87, 0.4);
      background: rgba(18, 23, 26, 0.5);
      margin-top: 40px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
      transition: var(--transition-smooth);
    }
    .video-wrapper:hover {
      border-style: solid;
      border-color: var(--bronze-gold);
      background: rgba(18, 23, 26, 0.7);
    }
    .video-wrapper iframe,
    .video-wrapper .video-placeholder {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: rgba(248, 245, 239, 0.6);
      text-align: center;
    }
    .video-wrapper .video-placeholder svg {
      width: 48px;
      height: 48px;
      margin-bottom: 12px;
      fill: var(--bronze-gold);
      opacity: 0.7;
      transition: var(--transition-smooth);
    }
    .video-wrapper:hover .video-placeholder svg {
      opacity: 1;
      transform: scale(1.1);
    }

    .timeline { position: relative; max-width: 950px; margin: 20px auto 0; padding-left: 28px; border-left: 1px dashed var(--bronze-gold); }
    .timeline-item { position: relative; margin-bottom: 24px; }
    .timeline-item::before { content: ''; position: absolute; left: -34px; top: 6px; width: 10px; height: 10px; border-radius: 50%; background-color: var(--bronze-gold); border: 2px solid var(--ink-black); transition: var(--transition-smooth); }
    .timeline-item:hover::before { transform: scale(1.4); background-color: var(--paper-white); box-shadow: 0 0 8px var(--bronze-gold); }
    .timeline-chapter { font-family: var(--font-serif); font-size: 1.05rem; color: var(--bronze-gold); margin-bottom: 4px; }
    .timeline-title { font-size: 1.2rem; font-weight: 600; margin-bottom: 6px; color: var(--paper-white); }
    .timeline-desc { font-size: 0.9rem; line-height: 1.7; color: rgba(248, 245, 239, 0.8); }

    .cards-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-top: 15px; }
    .classic-card { background: rgba(28, 35, 39, 0.45); border: 1px solid rgba(176, 141, 87, 0.12); padding: 24px; border-radius: 4px; transition: var(--transition-smooth); position: relative; }
    .classic-card::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 3px; background-color: var(--bronze-gold); transform: scaleX(0); transition: var(--transition-smooth); transform-origin: left; }
    .classic-card:hover { transform: translateY(-4px); border-color: rgba(176, 141, 87, 0.35); background: rgba(28, 35, 39, 0.65); box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3); }
    .classic-card:hover::before { transform: scaleX(1); }
    .card-icon { font-size: 1.8rem; color: var(--bronze-gold); margin-bottom: 15px; }
    .card-title { font-family: var(--font-serif); font-size: 1.25rem; color: var(--paper-white); margin-bottom: 12px; }
    .card-list { list-style-type: none; padding-left: 0; }
    .card-list li { font-size: 0.9rem; margin-bottom: 6px; color: rgba(248, 245, 239, 0.8); display: flex; align-items: center; gap: 6px; }
    .card-list li::before { content: '•'; color: var(--bamboo-green); }

    /* AI 共用樣式 */
    .ai-textarea { width: 100%; background: rgba(18, 23, 26, 0.6); border: 1px solid rgba(176, 141, 87, 0.2); border-radius: 4px; padding: 10px; color: var(--paper-white); font-family: var(--font-sans); font-size: 0.9rem; resize: none; transition: var(--transition-smooth); }
    .ai-textarea:focus { outline: none; border-color: var(--bronze-gold); box-shadow: 0 0 8px rgba(176, 141, 87, 0.15); }
    .ai-submit-btn { background: var(--bronze-gold); color: var(--ink-black); border: none; font-family: var(--font-serif); font-weight: 600; border-radius: 2px; cursor: pointer; transition: var(--transition-smooth); display: flex; align-items: center; justify-content: center; }
    .ai-submit-btn:hover:not(:disabled) { background-color: #c9a46a; box-shadow: 0 4px 12px rgba(176, 141, 87, 0.3); }
    .ai-submit-btn:disabled { opacity: 0.7; cursor: not-allowed; }
    .ai-response-area { background: rgba(18, 23, 26, 0.4); border: 1px solid rgba(176, 141, 87, 0.15); border-radius: 4px; padding: 16px; overflow-y: auto; font-size: 0.92rem; line-height: 1.7; color: rgba(248, 245, 239, 0.9); scrollbar-width: thin; scrollbar-color: var(--bronze-gold) rgba(0,0,0,0.1); }

    .culture-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: start; }
    .ai-console-card { background: rgba(28, 35, 39, 0.65); border: 1px solid rgba(176, 141, 87, 0.25); padding: 24px; border-radius: 4px; display: flex; flex-direction: column; gap: 16px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45); }
    .ai-console-header { font-family: var(--font-serif); color: var(--bronze-gold); font-size: 1.25rem; font-weight: 600; border-bottom: 1px dashed rgba(176, 141, 87, 0.25); padding-bottom: 10px; display: flex; align-items: center; gap: 8px; }
    .ai-suggestions { display: flex; gap: 8px; flex-wrap: wrap; }
    .ai-chip { background: rgba(176, 141, 87, 0.1); border: 1px solid rgba(176, 141, 87, 0.3); padding: 6px 12px; border-radius: 20px; font-size: 0.8rem; color: var(--paper-white); cursor: pointer; transition: var(--transition-smooth); }
    .ai-chip:hover { background: var(--bronze-gold); color: var(--ink-black); border-color: var(--bronze-gold); }

    .spinner { animation: rotate 2s linear infinite; width: 18px; height: 18px; }
    .spinner .path { stroke: var(--ink-black); stroke-linecap: round; animation: dash 1.5s ease-in-out infinite; }
    @keyframes rotate { 100% { transform: rotate(360deg); } }
    @keyframes dash { 0% { stroke-dasharray: 1, 150; stroke-dashoffset: 0; } 50% { stroke-dasharray: 90, 150; stroke-dashoffset: -35; } 100% { stroke-dasharray: 90, 150; stroke-dashoffset: -124; } }

    .guzheng-showcase { display: grid; grid-template-columns: 1.2fr 1fr; gap: 40px; align-items: center; }
    .guzheng-illustration { width: 100%; height: 280px; border: 1px solid rgba(176, 141, 87, 0.15); border-radius: 4px; display: flex; flex-direction: column; align-items: center; justify-content: center; background: rgba(28, 35, 39, 0.4); position: relative; overflow: hidden; }
    .guzheng-illustration svg { width: 65%; height: auto; stroke: var(--bronze-gold); opacity: 0.8; transition: var(--transition-smooth); }
    .guzheng-illustration:hover svg { transform: scale(1.03); opacity: 1; }

    .portfolio-grid { display: grid; grid-template-columns: 1.5fr 1fr; gap: 30px; }
    .portfolio-tabs { display: flex; flex-direction: column; gap: 15px; }
    .portfolio-item { padding: 16px 20px; background: rgba(28, 35, 39, 0.4); border-left: 3px solid var(--bronze-gold); border-top: 1px solid rgba(176, 141, 87, 0.08); border-right: 1px solid rgba(176, 141, 87, 0.08); border-bottom: 1px solid rgba(176, 141, 87, 0.08); transition: var(--transition-smooth); }
    .portfolio-item:hover { background: rgba(28, 35, 39, 0.65); transform: translateX(4px); }
    .portfolio-tag { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 1px; color: var(--bronze-gold); margin-bottom: 4px; font-weight: 600; }
    .portfolio-name { font-family: var(--font-serif); font-size: 1.1rem; color: var(--paper-white); margin-bottom: 6px; }

    .skills-container { display: flex; flex-direction: column; gap: 12px; }
    .skill-bar-group { margin-bottom: 6px; }
    .skill-info { display: flex; justify-content: space-between; font-size: 0.85rem; margin-bottom: 4px; color: rgba(248, 245, 239, 0.85); }
    .skill-track { width: 100%; height: 5px; background: rgba(248, 245, 239, 0.1); border-radius: 3px; overflow: hidden; }
    .skill-fill { height: 100%; background: linear-gradient(90deg, var(--bamboo-green), var(--bronze-gold)); border-radius: 3px; width: 0%; transition: width 1.5s ease-in-out; }

    .consolidated-grid { display: grid; grid-template-columns: 1fr 1.1fr 1fr; gap: 24px; align-items: start; }
    .gallery-container h3, .future-container h3, .contact-container h3 { font-family: var(--font-serif); color: var(--bronze-gold); font-size: 1.15rem; margin-bottom: 12px; border-bottom: 1px solid rgba(176, 141, 87, 0.2); padding-bottom: 6px; }
    .gallery-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    .gallery-item { position: relative; background: rgba(28, 35, 39, 0.6); border: 1px solid rgba(176, 141, 87, 0.1); border-radius: 4px; height: 85px; display: flex; flex-direction: column; align-items: center; justify-content: center; transition: var(--transition-smooth); cursor: pointer; padding: 4px; text-align: center; }
    .gallery-item:hover { border-color: var(--bronze-gold); background: rgba(28, 35, 39, 0.9); transform: scale(1.03); }
    .gallery-emoji { font-size: 1.3rem; margin-bottom: 2px; }
    .gallery-label { font-size: 0.72rem; color: rgba(248, 245, 239, 0.8); }

    .future-stages { display: flex; flex-direction: column; gap: 8px; }
    .future-card { background: rgba(28, 35, 39, 0.5); border: 1px solid rgba(176, 141, 87, 0.12); padding: 10px 14px; border-radius: 4px; }
    .future-card-title { font-family: var(--font-serif); font-size: 0.9rem; color: var(--bronze-gold); font-weight: 600; margin-bottom: 2px; }
    .future-card-desc { font-size: 0.82rem; color: rgba(248, 245, 239, 0.8); line-height: 1.5; }

    .contact-form-mini { background: rgba(28, 35, 39, 0.4); padding: 14px; border: 1px solid rgba(176, 141, 87, 0.1); border-radius: 4px; }
    .form-group { margin-bottom: 8px; }
    .form-input-mini { width: 100%; background: rgba(18, 23, 26, 0.6); border: none; border-bottom: 1px solid rgba(248, 245, 239, 0.2); padding: 6px 0; color: var(--paper-white); font-family: var(--font-sans); font-size: 0.85rem; transition: var(--transition-smooth); }
    .form-input-mini:focus { outline: none; border-color: var(--bronze-gold); }
    textarea.form-input-mini { min-height: 45px; resize: none; }
    .btn-submit-mini { width: 100%; background: var(--bronze-gold); color: var(--ink-black); border: none; padding: 8px; font-family: var(--font-serif); font-size: 0.9rem; font-weight: 600; cursor: pointer; transition: var(--transition-smooth); letter-spacing: 1px; margin-top: 4px; }
    .btn-submit-mini:hover:not(:disabled) { background-color: #c9a46a; }

    .contact-socials-mini { display: flex; justify-content: space-around; margin-top: 10px; }
    .social-icon-mini { color: rgba(248, 245, 239, 0.6); text-decoration: none; font-size: 1.1rem; transition: var(--transition-smooth); }
    .social-icon-mini:hover { color: var(--bronze-gold); transform: translateY(-2px); }

    .master-footer { text-align: center; margin-top: 24px; border-top: 1px solid rgba(176, 141, 87, 0.1); padding-top: 12px; }
    .master-footer p { font-family: var(--font-serif); font-size: 1rem; color: var(--bronze-gold); letter-spacing: 1px; }
    .master-copyright { font-size: 0.72rem; color: rgba(248, 245, 239, 0.4); margin-top: 4px; }

    .music-sprite { position: fixed; bottom: 24px; right: 24px; z-index: 99; display: flex; align-items: center; gap: 10px; }
    .music-tooltip { background: rgba(18, 23, 26, 0.85); border: 1px solid var(--bronze-gold); padding: 6px 12px; border-radius: 4px; font-size: 0.75rem; color: var(--paper-white); white-space: nowrap; pointer-events: none; opacity: 0; transform: translateX(10px); transition: var(--transition-smooth); }
    .music-sprite:hover .music-tooltip { opacity: 1; transform: translateX(0); }
    .music-btn { width: 46px; height: 46px; border-radius: 50%; background: rgba(18, 23, 26, 0.7); border: 1px solid var(--bronze-gold); display: flex; align-items: center; justify-content: center; cursor: pointer; box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3); transition: var(--transition-smooth); }
    .music-btn svg { width: 18px; height: 18px; fill: var(--bronze-gold); transition: var(--transition-smooth); }
    .music-sprite.playing .music-btn { animation: pulse-gold 2s infinite ease-in-out; }
    .music-sprite.playing .music-btn svg { animation: rotate-music 12s linear infinite; }

    @keyframes pulse-gold {
      0%, 100% { box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3); }
      50% { box-shadow: 0 4px 20px rgba(176, 141, 87, 0.5); }
    }

    @keyframes rotate-music {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    /* Responsive Design */
    @media (max-width: 1100px) {
      .consolidated-grid { grid-template-columns: 1fr 1fr; gap: 20px; }
      .contact-container { grid-column: span 2; }
    }
    @media (max-width: 950px) {
      .about-grid, .guzheng-showcase, .portfolio-grid, .culture-grid { grid-template-columns: 1fr; gap: 24px; }
      .about-text { border-right: none; padding-right: 0; }
      .section-content { max-height: 78vh; }
    }
    @media (max-width: 768px) {
      .menu-toggle { display: flex; }
      .nav-links { position: fixed; top: 70px; left: 0; width: 100%; background: rgba(18, 23, 26, 0.98); flex-direction: column; padding: 24px 0; gap: 16px; border-bottom: 1px solid rgba(176, 141, 87, 0.2); transform: translateY(-120%); transition: var(--transition-smooth); z-index: 99; }
      .nav-links.open { transform: translateY(0); }
      .navbar { padding: 14px 20px; }
      .logo { font-size: 1.5rem; }
      .shuyuan-title { font-size: 1.85rem; }
      .btn-classic { padding: 8px 24px; font-size: 0.9rem; }
      .music-sprite { bottom: 16px; right: 16px; }
      .music-tooltip { display: none; }
      .translation-workspace { grid-template-columns: 1fr !important; }
      #translateBtn { flex-direction: row !important; padding: 10px !important; }
      .contact-btn-group { flex-direction: column; }
    }
    @media (max-width: 680px) {
      .consolidated-grid { grid-template-columns: 1fr; gap: 16px; }
      .contact-container { grid-column: span 1; }
    }
  </style>
</head>
<body>

  <!-- 背景影片層 -->
  <div class="video-bg-container">
    <video src="https://s33.aconvert.com/convert/p3r68-cdx67/jp4xo-debyb.mp4" autoplay="" muted="" loop="" playsinline=""></video>
  </div>
  <div class="video-overlay"></div>

  <!-- 導覽列 -->
  <header id="header">
    <div class="navbar">
      <a href="#home" class="logo" onclick="scrollToSection(event, 'home')">
        武伯大 <span>Vũ Bá Đại</span>
      </a>
      <button class="menu-toggle" id="menuToggle" aria-label="切換選單">
        <span></span>
        <span></span>
        <span></span>
      </button>
      <nav class="nav-links" id="navLinks">
        <a href="#home" onclick="scrollToSection(event, 'home')">首頁</a>
        <a href="#about" onclick="scrollToSection(event, 'about')" class="active">關於我</a>
        <a href="#journey" onclick="scrollToSection(event, 'journey')">旅程</a>
        <a href="#research" onclick="scrollToSection(event, 'research')">研究與學習</a>
        <a href="#culture" onclick="scrollToSection(event, 'culture')">東方文化</a>
        <a href="#arts" onclick="scrollToSection(event, 'arts')">藝術與修養</a>
        <a href="#portfolio" onclick="scrollToSection(event, 'portfolio')">代表作品</a>
        <a href="#consolidated" class="nav-cta" onclick="scrollToSection(event, 'consolidated')">聯繫我</a>
      </nav>
    </div>
  </header>

  <!-- 滾動容器 -->
  <div class="scroll-container" id="scrollContainer">

    <!-- PAGE 1: Home -->
    <section class="section" id="home">
      <div class="section-content home-hero">
        <img src="https://i.urusai.cc/C9AaA.png" alt="武伯大 Vũ Bá Đại 個人照片" class="hero-avatar anim-zoom">
        <h1 class="shuyuan-title anim-down delay-100">武伯大 ｜ 尋覓學識的燈火</h1>
        <p class="shuyuan-subtitle anim-up delay-200">在語言、文化與科技之間，探索知識與人生的更多可能。</p>
        <p class="classic-para anim-up delay-300" style="text-align: center; max-width: 800px; margin: 0 auto 28px;">
          「從越南海防市的農村到台灣的大學校園，從稻田旁的童年到中國文學的殿堂，我始終相信：語言不只是溝通工具，更是理解世界的方法。歡迎來到我的數位書房。」
        </p>
        <div class="hero-btn-group anim-up delay-400">
          <a href="#about" class="btn-classic gold" onclick="scrollToSection(event, 'about')">探訪書房</a>
          <a href="#portfolio" class="btn-classic outline" onclick="scrollToSection(event, 'portfolio')">瀏覽作品</a>
        </div>
      </div>
    </section>

    <!-- PAGE 2: About Me -->
    <section class="section active" id="about">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">關於我 ｜ About Me</h2>
        <div class="about-grid">
          <div class="about-text anim-left delay-200">
            <h3 class="shuyuan-subtitle" style="margin-bottom: 14px;">知識與生命的價值觀</h3>
            <p class="classic-para">
              我並不認為知識只是考試與分數。真正有價值的知識，應該能幫助人理解自己、理解他人、理解這個世界。
            </p>
            <p class="classic-para">
              因此我關注文學、語言、文化、教育以及科技。期望透過跨領域學習，創造更多可能，並在跨文化對話中搭建理解的橋樑。
            </p>
          </div>
          <div class="about-meta anim-right delay-400">
            <div class="meta-box">
              <h3>我的身份 ｜ Identities</h3>
              <ul>
                <li>中國文學研究者與古籍探索者</li>
                <li>漢喃字研究者 &amp; 數位人文實踐者</li>
                <li>華語教學學習者 &amp; 東方文化愛好者</li>
                <li>古箏演奏者 &amp; 跨文化對話使者</li>
              </ul>
            </div>
            <div class="meta-box">
              <h3>個人特質 ｜ Virgo</h3>
              <ul>
                <li>處女座：重視細節、追求極致與準確</li>
                <li>喜歡深度分析與文獻校勘</li>
                <li>保持好奇心，並在生活中持續學習</li>
              </ul>
            </div>
          </div>
        </div>
        <div class="video-wrapper anim-up delay-500">
          <div class="video-placeholder">
            <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M5 3v18h14V3H5zm10 13h-2v-2h2v2zm0-4h-2V7h2v5z" fill="currentColor"/>
            </svg>
            <span>📺 影像紀錄預留區</span>
          </div>
          <span style="font-family: var(--font-serif); font-size: 1.15rem; color: var(--bronze-gold); letter-spacing: 2px;">武伯大 ｜ 影像紀錄</span>
        </div>
      </div>
    </section>

    <!-- PAGE 3: Journey -->
    <section class="section" id="journey">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">我的旅程 ｜ Journey</h2>
        <div class="timeline">
          <div class="timeline-item anim-up delay-100">
            <div class="timeline-chapter">第一章 ✦ 農村少年</div>
            <div class="timeline-title">河流、田野與易理啟蒙</div>
            <div class="timeline-desc">出生於越南海防市農村。父親精研地理與風水，母親躬耕於稻麥。自然四季與家學薰陶，構成我最初對文字底蘊的感知。</div>
          </div>
          <div class="timeline-item anim-up delay-200">
            <div class="timeline-chapter">第二章 ✦ 責任與成長</div>
            <div class="timeline-title">重點班長與服務陪伴</div>
            <div class="timeline-desc">高中考入重點班，並擔任班長職務。在陪伴同窗的過程中，我初次理解：領導並非命令，而是真誠的服務與陪伴。</div>
          </div>
          <div class="timeline-item anim-up delay-300">
            <div class="timeline-chapter">第三章 ✦ 跨海而來</div>
            <div class="timeline-title">六年的星光與微光</div>
            <div class="timeline-desc">來到台灣工作六年。白天埋頭勞動，夜晚挑燈自學，並協助越南朋友翻譯、學習華語，逐漸確立對語言教育的終身熱情。</div>
          </div>
          <div class="timeline-item anim-up delay-400">
            <div class="timeline-chapter">第四章 ✦ 重返校園</div>
            <div class="timeline-title">高階華語與靜宜中文</div>
            <div class="timeline-desc">取得華語文能力測驗（TOCFL）高階級，成功考入靜宜大學中國文學系深造，在古典殿堂中重新定義自我。</div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 4: Research -->
    <section class="section" id="research">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">研究與學習 ｜ Research</h2>
        <p class="classic-para anim-up delay-100">我立足於古典經典，並嘗試用數位工具與現代教學法活化人文火種。</p>
        <div class="cards-grid">
          <div class="classic-card anim-zoom delay-200">
            <div class="card-icon">📖</div>
            <h3 class="card-title">漢喃字研究</h3>
            <ul class="card-list">
              <li>探尋越南古代「喃字」經典文獻</li>
              <li>理解漢字文化圈的深層歷史脈絡</li>
              <li>研究古典古籍、中越文學交流與解讀</li>
            </ul>
          </div>
          <div class="classic-card anim-zoom delay-300">
            <div class="card-icon">🎓</div>
            <h3 class="card-title">華語教育</h3>
            <ul class="card-list">
              <li>語言教學���僅是知識傳授，更是文化理解</li>
              <li>探索跨文化教學方法與教材結構優化</li>
              <li>實踐數位華語教學，提升學習者成效</li>
            </ul>
          </div>
          <div class="classic-card anim-zoom delay-400">
            <div class="card-icon">💻</div>
            <h3 class="card-title">數位人文</h3>
            <ul class="card-list">
              <li>將經典人文學研究結合現代數位科技</li>
              <li>運用 AI 工具研發自動化古文解釋工具</li>
              <li>探索引入教育科技與數位典籍的全新可能</li>
            </ul>
          </div>
        </div>

        <!-- AI Demo Feature: Mock Response -->
        <div class="classic-card anim-up delay-500" style="grid-column: 1 / -1; margin-top: 15px; display: flex; flex-direction: column; gap: 12px; padding: 20px;">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
            <h3 class="card-title" style="margin-bottom: 0;">✨ 數位人文實驗室 ｜ AI 示範</h3>
            <span style="font-size: 0.75rem; color: var(--ink-black); background: var(--bronze-gold); padding: 4px 10px; border-radius: 20px; font-weight: 600;">演示版本</span>
          </div>
          <p class="classic-para" style="font-size: 0.85rem; margin-bottom: 4px;">※ 此為示範版本，實際部署需配置 Gemini API 金鑰。</p>
          <div class="translation-workspace" style="display: grid; grid-template-columns: 1fr auto 1fr; gap: 16px; align-items: stretch;">
            <textarea id="modernTextInput" class="ai-textarea" placeholder="輸入現代白話文示例..." style="height: 90px;"></textarea>
            <button id="translateBtn" class="ai-submit-btn" style="flex-direction: column; padding: 10px 16px; gap: 4px;" onclick="showDemoResponse()">
              <span style="font-size: 1.2rem;">✨</span>
              <span style="font-size: 0.85rem;">示範</span>
            </button>
            <div id="classicalOutput" class="ai-response-area" style="height: 90px; min-height: auto; max-height: 90px;">
              <span style="color: rgba(176, 141, 87, 0.7); font-style: italic;">點擊「示範」按鈕查看效果...</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 5: Oriental Culture -->
    <section class="section" id="culture">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">東方文化 ｜ Oriental Studies</h2>
        
        <div class="culture-grid">
          <div class="anim-left delay-200" style="display: flex; flex-direction: column; gap: 16px;">
            <p class="classic-para" style="margin-bottom: 10px;">東方哲理並非神祕的預測，而是歷代文明在星空與大地之間，摸索出的生命指引與心靈反思工具。</p>
            
            <div class="classic-card" style="padding: 18px 24px;">
              <h3 class="card-title" style="font-size: 1.15rem; margin-bottom: 6px;">☯ 《易經》哲思</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">研讀六十四卦中的時位與變化，在變動不居的客觀宇宙規律中，掌握決策的哲學智慧與人生指引。</p>
            </div>
            <div class="classic-card" style="padding: 18px 24px;">
              <h3 class="card-title" style="font-size: 1.15rem; margin-bottom: 6px;">✨ 紫微斗數</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">從命盤十二宮位中，觀察古人對於性格演化、命運契機與個體生涯發展規律的細緻邏輯與哲學歸納。</p>
            </div>
            <div class="classic-card" style="padding: 18px 24px;">
              <h3 class="card-title" style="font-size: 1.15rem; margin-bottom: 6px;">🃏 塔羅與民俗信仰</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">結合西洋圖像心理學（塔羅）與東方傳統民間信仰研究，探索人類如何建立心靈寄託、安撫不安並理解文化歷史。</p>
            </div>
          </div>

          <div class="ai-console-card anim-right delay-400">
            <div class="ai-console-header">
              <span>✨ AI 數位書僮 ｜ 示範版本</span>
            </div>
            
            <p class="classic-para" style="font-size: 0.85rem; margin-bottom: 0; color: rgba(248, 245, 239, 0.75);">
              ※ 此為示範版本。實際部署時可連接真實 Gemini API 進行互動。
            </p>

            <div class="ai-suggestions">
              <span class="ai-chip" onclick="showDemoAIResponse('易理')">✨ 易理解疑</span>
              <span class="ai-chip" onclick="showDemoAIResponse('漢喃字')">✨ 古典喃字解讀</span>
              <span class="ai-chip" onclick="showDemoAIResponse('科技對話')">✨ 科技與經典</span>
            </div>

            <div class="ai-input-group">
              <textarea id="aiQueryInput" class="ai-textarea" placeholder="向 AI 書僮提問..."></textarea>
              <button id="aiSubmitBtn" class="ai-submit-btn" style="padding: 10px 20px; gap: 8px;" onclick="submitDemoQuery()">
                <span>✨ 示範回應</span>
              </button>
            </div>

            <div id="aiResponseBox" class="ai-response-area">
              <span style="color: rgba(176, 141, 87, 0.7); font-style: italic;">點擊快捷選項或輸入問題後按鈕獲得示範回應...</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 6: Arts & Music -->
    <section class="section" id="arts">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">藝術與修養 ｜ Arts &amp; Music</h2>
        <div class="guzheng-showcase">
          <div class="anim-left delay-200">
            <h3 class="shuyuan-subtitle" style="margin-bottom: 12px;">弦音清幽 ✦ 意在琴外</h3>
            <p class="classic-para">
              在快節奏的生活洪流中，古箏是我沉澱與傾聽的避風港。當指尖彈撥琴弦，我不僅在傾聽旋律的起伏，更在靜聽内心的獨白與對話。
            </p>
            <p class="classic-para">
              我相信藝術的力量在於，讓人撥開資訊的喧囂，重新細緻地感受生活的溫度、自然的四季變化與經典的美感。
            </p>
          </div>
          <div class="guzheng-illustration anim-right delay-400">
            <svg viewBox="0 0 200 100" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M10 50 C 40 40, 160 40, 190 50" stroke-dasharray="0" stroke-width="2" stroke-linecap="round"></path>
              <path d="M10 55 C 40 45, 160 45, 190 55" stroke-width="1.2" stroke-dasharray="1 3"></path>
              <path d="M10 45 C 40 35, 160 35, 190 45" stroke-width="1.2" stroke-dasharray="1 3"></path>
              <polygon points="50,42 55,32 60,42" stroke-width="1.2"></polygon>
              <polygon points="80,40 85,30 90,40" stroke-width="1.2"></polygon>
              <polygon points="110,40 115,30 120,40" stroke-width="1.2"></polygon>
              <polygon points="140,43 145,33 150,43" stroke-width="1.2"></polygon>
              <circle cx="100" cy="45" r="32" stroke="var(--bronze-gold)" stroke-width="0.5" stroke-dasharray="4 4"></circle>
            </svg>
            <p class="classic-para" style="font-size: 0.8rem; color: var(--bronze-gold); margin-top: 10px; margin-bottom: 0;">【 獨坐琴房 ｜ 弦音幽遠 】</p>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 7: Portfolio -->
    <section class="section" id="portfolio">
      <div class="section-content">
        <h2 class="shuyuan-title anim-down">代表作品 ｜ Portfolio</h2>
        <div class="portfolio-grid">
          <div class="portfolio-tabs anim-left delay-200">
            <div class="portfolio-item">
              <div class="portfolio-tag">學術與論文 ✦ RESEARCH</div>
              <h3 class="portfolio-name">文學研究報告 &amp; 漢喃字校勘研究筆記</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">
                整理古典中國文學史專題，校勘喃字古籍，探索早期中越語文交流規律，曾參與華語教學理論競賽並獲獎。
              </p>
            </div>
            <div class="portfolio-item">
              <div class="portfolio-tag">文學創作 ✦ CREATIVE</div>
              <h3 class="portfolio-name">《聖陳大王降壇除邪》及文化評論散文</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">
                代表作品《聖陳大王降壇除邪》，揉合常民信仰與細緻敘事；撰寫多篇經典閱讀心得與深厚的中越文化評論。
              </p>
            </div>
            <div class="portfolio-item">
              <div class="portfolio-tag">數位與程式 ✦ DIGITAL</div>
              <h3 class="portfolio-name">AI 古文翻譯解釋器構想與 Python 專案</h3>
              <p class="classic-para" style="font-size: 0.85rem; line-height: 1.6; margin-bottom: 0;">
                透過 Python 進行語料初探，構建適合非母語者的 AI 古文自動斷句與釋義解釋器框架，並親自設計數位個人站。
              </p>
            </div>
          </div>
          
          <div class="skills-container anim-right delay-400">
            <h3 class="shuyuan-subtitle" style="margin-bottom: 8px;">專業能力 ｜ Skills</h3>
            
            <div class="skill-bar-group">
              <div class="skill-info"><span>中國文學 &amp; 經典詮釋</span><span>85%</span></div>
              <div class="skill-track"><div class="skill-fill" data-width="85%" style="width: 85%;"></div></div>
            </div>
            <div class="skill-bar-group">
              <div class="skill-info"><span>文言文翻譯 &amp; 古籍解讀</span><span>90%</span></div>
              <div class="skill-track"><div class="skill-fill" data-width="90%" style="width: 90%;"></div></div>
            </div>
            <div class="skill-bar-group">
              <div class="skill-info"><span>漢喃字研究 &amp; 校勘</span><span>80%</span></div>
              <div class="skill-track"><div class="skill-fill" data-width="80%" style="width: 80%;"></div></div>
            </div>
            <div class="skill-bar-group">
              <div class="skill-info"><span>華語教學與教材研發</span><span>90%</span></div>
              <div class="skill-track"><div class="skill-fill" data-width="90%" style="width: 90%;"></div></div>
            </div>
            <div class="skill-bar-group">
              <div class="skill-info"><span>AI 工具與數位人文研發</span><span>75%</span></div>
              <div class="skill-track"><div class="skill-fill" data-width="75%" style="width: 75%;"></div></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 8: Consolidated Master Section -->
    <section class="section" id="consolidated">
      <div class="section-content" style="max-height: 84vh;">
        <h2 class="shuyuan-title anim-down" style="margin-bottom: 12px;">生活、未來與書簡 ｜ Master Panel</h2>
        
        <div class="consolidated-grid">
          
          <!-- 1. 生活紀錄展示 -->
          <div class="gallery-container anim-up delay-100">
            <h3>生活紀錄 ｜ Gallery</h3>
            <div class="gallery-grid">
              <div class="gallery-item">
                <span class="gallery-emoji">🏫</span>
                <span class="gallery-label">校園生活</span>
              </div>
              <div class="gallery-item">
                <span class="gallery-emoji">🤝</span>
                <span class="gallery-label">國際交流</span>
              </div>
              <div class="gallery-item">
                <span class="gallery-emoji">🏆</span>
                <span class="gallery-label">競賽活動</span>
              </div>
              <div class="gallery-item">
                <span class="gallery-emoji">✈️</span>
                <span class="gallery-label">旅行足跡</span>
              </div>
              <div class="gallery-item">
                <span class="gallery-emoji">📚</span>
                <span class="gallery-label">研究紀錄</span>
              </div>
              <div class="gallery-item">
                <span class="gallery-emoji">🎵</span>
                <span class="gallery-label">古箏演奏</span>
              </div>
            </div>
          </div>

          <!-- 2. 未來方向 -->
          <div class="future-container anim-up delay-300">
            <h3>未來願景 ｜ Future Vision</h3>
            <div class="future-stages">
              <div class="future-card">
                <div class="future-card-title">短期 ✦ 奠定學術基石</div>
                <div class="future-card-desc">圓滿完成中文學業，持續考取相關華語教學證照，並厚實漢喃古文典籍解讀能力。</div>
              </div>
              <div class="future-card">
                <div class="future-card-title">中期 ✦ 深耕華語教學</div>
                <div class="future-card-desc">投入專業華語教育實務，深化漢喃字跨國研究，並經營有溫度的文人個人品牌。</div>
              </div>
              <div class="future-card">
                <div class="future-card-title">長期 ✦ 文化傳播使者</div>
                <div class="future-card-desc">推動跨文化理解與交流，推廣精緻華語教育，促進東亞漢字文化圈經典數位化。</div>
              </div>
            </div>
          </div>

          <!-- 3. 聯繫我 -->
          <div class="contact-container anim-up delay-500">
            <h3>遞交書簡 ｜ Contact Me</h3>
            <form class="contact-form-mini" onsubmit="handleFormSubmit(event)">
              <div class="form-group">
                <input type="text" id="name" class="form-input-mini" required="" placeholder="您的稱呼 ｜ Name">
              </div>
              <div class="form-group">
                <input type="email" id="email" class="form-input-mini" required="" placeholder="信箱 ｜ Email">
              </div>
              <div class="form-group">
                <textarea id="message" class="form-input-mini" required="" placeholder="留言內容 ｜ Message"></textarea>
              </div>
              
              <div class="contact-btn-group" style="display: flex; gap: 8px; margin-top: 4px;">
                <button type="submit" class="btn-submit-mini" style="flex: 1; margin-top: 0;">傳送書簡 ｜ Send</button>
                <button type="button" class="btn-submit-mini" style="flex: 1; margin-top: 0; background: rgba(176, 141, 87, 0.15); border: 1px solid var(--bronze-gold); color: var(--bronze-gold);" onclick="generateDemoPoem()" id="poemBtn">✨ 賜贈藏頭詩</button>
              </div>
            </form>
            
            <div class="contact-socials-mini">
              <a href="mailto:daivuba04@gmail.com" class="social-icon-mini" title="Email Me">✉</a>
              <a href="https://github.com/daivuba04-cmyk" target="_blank" rel="noopener noreferrer" class="social-icon-mini" title="GitHub">🐙</a>
              <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="social-icon-mini" title="Instagram">📸</a>
              <a href="https://threads.net" target="_blank" rel="noopener noreferrer" class="social-icon-mini" title="Threads">💬</a>
            </div>
          </div>

        </div>

        <!-- 4. 網站底層名言與版權宣告 -->
        <div class="master-footer">
          <p>「學而不厭，誨人不倦。如果人生是一條路，學習便是照亮道路的燈火。」</p>
          <div class="master-copyright">武伯大 © 2026 ｜ 靜宜大學中國文學系 ｜ 版權所有</div>
        </div>

      </div>
    </section>

  </div>

  <!-- 音樂精靈 -->
  <div class="music-sprite" id="musicSprite">
    <div class="music-tooltip" id="musicTooltip">清音已歇</div>
    <button class="music-btn" onclick="toggleMusic()" aria-label="播放背景音樂">
      <svg viewBox="0 0 24 24">
        <path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"></path>
      </svg>
    </button>
  </div>

  <!-- 背景音樂 -->
  <audio id="bgMusic" src="https://www.image2url.com/r2/default/audio/1781572063351-c72e570c-3dcf-4d17-8c40-4f4b899fa154.mp3" loop=""></audio>

  <script>
    /* ==========================================
       1. 手機響應式選單開關
       ========================================== */
    const menuToggle = document.getElementById('menuToggle');
    const navLinks = document.getElementById('navLinks');

    menuToggle.addEventListener('click', () => {
      navLinks.classList.toggle('open');
      menuToggle.classList.toggle('active');
    });

    /* ==========================================
       2. 平滑跳轉與錨點滾動
       ========================================== */
    const scrollContainer = document.getElementById('scrollContainer');
    const sections = document.querySelectorAll('.section');
    const headerLinks = document.querySelectorAll('.nav-links a');

    function scrollToSection(event, sectionId) {
      event.preventDefault();
      const targetSection = document.getElementById(sectionId);
      if (targetSection) {
        navLinks.classList.remove('open');
        menuToggle.classList.remove('active');
        targetSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    scrollContainer.addEventListener('scroll', () => {
      let currentSectionId = '';
      const containerHeight = scrollContainer.clientHeight;
      const scrollTop = scrollContainer.scrollTop;

      sections.forEach(section => {
        const sectionTop = section.offsetTop;
        if (scrollTop >= (sectionTop - containerHeight / 2)) {
          currentSectionId = section.getAttribute('id');
        }
      });

      headerLinks.forEach(link => {
        link.classList.remove('active');
        if (link.getAttribute('href') === `#${currentSectionId}`) {
          link.classList.add('active');
        }
      });

      sections.forEach(section => {
        const sectionTop = section.offsetTop;
        if (scrollTop >= (sectionTop - containerHeight / 1.5) && scrollTop < (sectionTop + containerHeight / 1.5)) {
          section.classList.add('active');
          if (section.id === 'portfolio') {
            triggerSkillsAnimation();
          }
        } else {
          section.classList.remove('active');
        }
      });
    });

    function triggerSkillsAnimation() {
      const fills = document.querySelectorAll('.skill-fill');
      fills.forEach(fill => {
        const targetWidth = fill.getAttribute('data-width');
        fill.style.width = targetWidth;
      });
    }

    /* ==========================================
       3. 背景音樂精靈邏輯
       ========================================== */
    const bgMusic = document.getElementById('bgMusic');
    const musicSprite = document.getElementById('musicSprite');
    const musicTooltip = document.getElementById('musicTooltip');

    function toggleMusic() {
      if (bgMusic.paused) {
        bgMusic.play().then(() => {
          musicSprite.classList.add('playing');
          musicTooltip.textContent = "古箏古意 ✦ 現正播放中 ♫";
          musicTooltip.style.opacity = '1';
        }).catch(err => {
          console.log("音樂播放需要使用者互動");
        });
      } else {
        bgMusic.pause();
        musicSprite.classList.remove('playing');
        musicTooltip.textContent = "清音已歇";
        musicTooltip.style.opacity = '1';
      }

      setTimeout(() => {
        musicTooltip.style.opacity = '0';
      }, 3000);
    }

    /* ==========================================
       4. 自訂對話框
       ========================================== */
    function showCustomDialog(title, contentHtml) {
      const dialog = document.createElement('div');
      dialog.style.position = 'fixed';
      dialog.style.top = '50%';
      dialog.style.left = '50%';
      dialog.style.transform = 'translate(-50%, -50%)';
      dialog.style.background = 'var(--ink-deep)';
      dialog.style.border = '2px solid var(--bronze-gold)';
      dialog.style.padding = '32px 40px';
      dialog.style.zIndex = '1000';
      dialog.style.borderRadius = '4px';
      dialog.style.boxShadow = '0 12px 35px rgba(0,0,0,0.65)';
      dialog.style.textAlign = 'center';
      dialog.style.fontFamily = 'var(--font-serif)';
      dialog.style.minWidth = '300px';
      dialog.style.maxWidth = '500px';

      dialog.innerHTML = `
        <h3 style="color: var(--bronze-gold); margin-bottom: 12px; font-size: 1.35rem; letter-spacing: 1px;">${title}</h3>
        <div style="color: var(--paper-white); line-height: 1.6; font-size: 0.95rem;">
          ${contentHtml}
        </div>
        <button onclick="this.parentElement.remove()" style="margin-top: 24px; background: var(--bronze-gold); border: none; padding: 6px 24px; cursor: pointer; color: var(--ink-black); font-family: var(--font-serif); font-size: 0.9rem; letter-spacing: 1px; border-radius: 2px; transition: var(--transition-smooth);" onmouseover="this.style.backgroundColor='#c9a46a'" onmouseout="this.style.backgroundColor='var(--bronze-gold)'">合上書簡</button>
      `;

      document.body.appendChild(dialog);
    }

    /* ==========================================
       5. 聯絡表單
       ========================================== */
    function handleFormSubmit(event) {
      event.preventDefault();
      const name = document.getElementById('name').value;
      const email = document.getElementById('email').value;

      showCustomDialog("書簡已封存傳遞 ✦", `
        感謝 <span style="color: var(--bronze-gold); font-weight: 600;">${name}</span> 閣下的來信。<br><br>
        我會盡快在案頭處理，並回覆至您的信箱：<br>
        <span style="color: var(--bronze-gold);">${email}</span>
      `);
      event.target.reset();
    }

    /* ==========================================
       6. 示範 AI 回應（無需 API）
       ========================================== */
    function showDemoResponse() {
      const input = document.getElementById('modernTextInput').value.trim();
      const output = document.getElementById('classicalOutput');
      
      if (!input) {
        output.innerHTML = '<span style="color: #b05757;">✨ 請先輸入現代白話文。</span>';
        return;
      }

      const demoResponses = {
        '今天': '今日烈日驕陽，天色澄澈如洗，凡塵一時沉寂。',
        '星': '滿天星斗璀璨，猶如天地之靈珠閃爍，宇宙浩瀚無垠。',
        '美麗': '景物秀麗，令人心曠神怡，唯美與寧靜交織其間。'
      };

      let response = '書僮略有所悟，敬獻文言一則...';
      for (const key in demoResponses) {
        if (input.includes(key)) {
          response = demoResponses[key];
          break;
        }
      }

      output.innerHTML = `<span style="color: var(--paper-white); font-size: 1.05rem; line-height: 1.8;">${response}</span>`;
    }

    function showDemoAIResponse(type) {
      const responses = {
        '易理': '《易經》曰：「變化無窮，道貫於始終。」人生如卦象變化，唯有順應自然之理，方能通達吉祥。願君於人生十字路口，細觀時勢，慎思明辨，必得妙策。',
        '漢喃字': '喃字乃越南古人創造之方塊字，融合漢字結構與越南語音。其後有《玉篇》、《南越通史》等典籍傳承。研究喃字，乃探尋東亞漢字文化圈之歷史脈絡。',
        '科技對話': 'AI 與經典並非對立，反為融合。數位工具可助我們校勘古籍、詮釋經義、推廣文化。技術服侍人文，使古典煥發新生。'
      };

      document.getElementById('aiResponseBox').innerHTML = `<span style="color: var(--paper-white); line-height: 1.8;">${responses[type] || '書僮沉思中...'}</span>`;
    }

    function submitDemoQuery() {
      const query = document.getElementById('aiQueryInput').value.trim();
      const response = document.getElementById('aiResponseBox');

      if (!query) {
        response.innerHTML = '<span style="color: #b05757;">✨ 請先提問。</span>';
        return;
      }

      response.innerHTML = '<span style="color: rgba(176, 141, 87, 0.9); font-style: italic;">✨ 書僮正在思索中...</span>';
      
      setTimeout(() => {
        response.innerHTML = '<span style="color: var(--paper-white); line-height: 1.8;">書僮謝過問詢。此為示範版本，實際部署可連接真實 AI 服務進行深度對話。</span>';
      }, 800);
    }

    /* ==========================================
       7. 藏頭詩示範
       ========================================== */
    function generateDemoPoem() {
      const nameInput = document.getElementById('name').value.trim();
      if (!nameInput) {
        showCustomDialog("請先留名 ✦", "請先於「您的稱呼」欄位輸入您的名字。");
        return;
      }

      const demoPoem = `${nameInput.charAt(0)}德如玉淨，寧靜致遠心。<br>${nameInput.charAt(1) || '文'}采風流世間稀。`;
      showCustomDialog(`贈 ${nameInput} ✦ 藏頭詩示範`, demoPoem);
    }

  </script>

</body>
</html>
