# History_project
#this our history project at "EJ_KOSEN" 
<!DOCTYPE html>
<html dir="rtl" lang="ar">
 <head>
  <meta charset="utf-8"/>
  <meta content="width=device-width, initial-scale=1.0" name="viewport"/>
  <meta content="منصة تعليمية تفاعلية لاستكشاف تاريخ مصر القديمة وملوكها وأسراتها." name="description"/>
  <title>
   مجد مصر القديمة | موسوعة التاريخ المصري
  </title>
  <link href="https://fonts.googleapis.com" rel="preconnect"/>
  <link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&amp;family=Cinzel:wght@500;600;700&amp;display=swap" rel="stylesheet"/>
  <style>
   * {
    box-sizing:border-box;
    margin:0;
    padding:0
}
:root {
    --gold:#d6b16c;
    --gold2:#f0d9a7;
    --ink:#100e0b;
    --paper:#eee4d2;
    --muted:#b9ad99;
    --line:rgba(214,177,108,.24)
}
html {
    scroll-behavior:smooth;
    scroll-padding-top:90px
}
body {
    font-family:'Cairo',sans-serif;
    background:#100e0b;
    color:var(--paper);
    overflow-x:hidden
}
.site-bg {
    position:fixed;
    inset:0;
    z-index:-3;
    background:linear-gradient(135deg,#302313,#100e0b 60%,#21180d)
}
.bg-shade {
    position:fixed;
    inset:0;
    z-index:-2;
    background:linear-gradient(90deg,rgba(8,7,5,.82),rgba(8,7,5,.48) 55%,rgba(8,7,5,.35)),linear-gradient(180deg,rgba(8,7,5,.35),rgba(8,7,5,.8) 70%,#100e0b)
}
a {
    color:inherit;
    text-decoration:none
}
.topbar {
    height:82px;
    padding:0 7%;
    display:flex;
    align-items:center;
    justify-content:space-between;
    position:absolute;
    inset:0 0 auto;
    z-index:20;
    background:rgba(9,8,6,.55);
    border-bottom:1px solid var(--line);
    backdrop-filter:blur(12px)
}
.brand {
    display:flex;
    align-items:center;
    gap:12px
}
.brand-mark {
    font-size:36px;
    color:var(--gold)
}
.brand b {
    display:block;
    font-size:17px
}
.brand small {
    display:block;
    font:9px 'Cinzel',serif;
    letter-spacing:2px;
    color:var(--gold)
}
nav {
    display:flex;
    gap:27px
}
nav a {
    font-size:12px;
    color:#e2d7c4;
    transition:.2s
}
nav a:hover {
    color:var(--gold)
}
.menu-btn {
    display:none;
    background:none;
    border:1px solid var(--line);
    color:var(--gold);
    padding:8px 12px;
    font-size:20px
}
.hero {
    min-height:100vh;
    padding:150px 12% 105px;
    display:flex;
    align-items:center;
    position:relative
}
.hero-copy {
    max-width:690px
}
.eyebrow,.section-kicker {
    color:var(--gold);
    font-size:11px;
    letter-spacing:2px
}
.eyebrow {
    display:flex;
    align-items:center;
    gap:12px;
    margin-bottom:20px
}
.eyebrow i {
    width:28px;
    height:1px;
    background:var(--gold)
}
.hero h1 {
    font-size:clamp(38px,6vw,76px);
    line-height:1.35;
    font-weight:800
}
.hero h1 em {
    font-style:normal;
    color:var(--gold2)
}
.hero-copy>p {
    max-width:590px;
    color:#ded3c0;
    line-height:2.1;
    font-size:14px;
    margin-top:17px
}
.hero-actions {
    display:flex;
    gap:14px;
    flex-wrap:wrap;
    margin-top:29px
}
.btn {
    display:inline-flex;
    align-items:center;
    justify-content:center;
    gap:12px;
    padding:12px 22px;
    font:600 12px 'Cairo',sans-serif;
    cursor:pointer;
    transition:.25s;
    border:1px solid var(--gold)
}
.btn-gold {
    background:var(--gold);
    color:#1b150c
}
.btn-gold:hover {
    background:var(--gold2);
    transform:translateY(-3px)
}
.btn-outline {
    background:transparent;
    color:var(--gold2)
}
.btn-outline:hover {
    background:rgba(214,177,108,.12)
}
.hero-stats {
    display:flex;
    gap:30px;
    margin-top:52px
}
.hero-stats div {
    display:flex;
    flex-direction:column
}
.hero-stats strong {
    font:600 25px 'Cinzel',serif;
    color:var(--gold2)
}
.hero-stats span {
    font-size:10px;
    color:#d0c4b1
}
.hero-note {
    position:absolute;
    left:9%;
    bottom:22%;
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:9px;
    color:var(--gold2);
    opacity:.85
}
.hero-note span {
    font-size:60px
}
.hero-note b {
    font-size:12px
}
.hero-note small {
    font:8px 'Cinzel',serif;
    letter-spacing:1px
}
.scroll-cue {
    position:absolute;
    bottom:25px;
    right:50%;
    transform:translateX(50%);
    font-size:10px;
    color:#d9c9ad;
    display:flex;
    gap:12px;
    align-items:center
}
.section-wrap {
    padding:88px 9%;
    background:rgba(13,11,8,.96);
    border-top:1px solid rgba(214,177,108,.12)
}
.intro {
    text-align:center;
    background:rgba(16,14,10,.96)
}
.intro h2 {
    font-size:clamp(23px,3vw,36px);
    margin:13px 0
}
.intro p {
    max-width:720px;
    margin:auto;
    color:var(--muted);
    font-size:13px;
    line-height:2.2
}
.section-title {
    display:flex;
    justify-content:space-between;
    align-items:end;
    gap:25px;
    margin-bottom:30px
}
.section-title h2 {
    font-size:clamp(24px,3vw,37px);
    margin-top:7px
}
.section-title>p {
    max-width:390px;
    color:var(--muted);
    font-size:12px;
    line-height:2
}
.era-grid {
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:14px
}
.era-card {
    min-height:190px;
    text-align:right;
    padding:22px 18px;
    border:1px solid var(--line);
    background:linear-gradient(145deg,rgba(214,177,108,.1),rgba(255,255,255,.018));
    cursor:pointer;
    transition:.25s;
    color:var(--paper);
    font-family:inherit
}
.era-card:hover,.era-card.selected {
    border-color:var(--gold);
    transform:translateY(-5px);
    background:rgba(214,177,108,.12)
}
.era-card .era-no {
    font:11px 'Cinzel',serif;
    color:var(--gold)
}
.era-card h3 {
    font-size:16px;
    margin:17px 0 7px
}
.era-card p {
    font-size:11px;
    color:var(--muted);
    line-height:1.8
}
.era-card small {
    display:block;
    margin-top:12px;
    color:var(--gold2);
    font-size:10px
}
.filters {
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin:24px 0 12px
}
.search-box {
    flex:1;
    min-width:230px;
    display:flex;
    align-items:center;
    gap:9px;
    border:1px solid var(--line);
    padding:0 13px;
    background:rgba(255,255,255,.035)
}
.search-box span {
    font-size:23px;
    color:var(--gold)
}
input,select {
    font:12px 'Cairo',sans-serif;
    color:var(--paper);
    background:#19150f;
    border:1px solid var(--line);
    padding:11px 13px;
    outline:none
}
input {
    border:0;
    background:transparent;
    width:100%
}
input::placeholder {
    color:#a99c87
}
select {
    min-width:135px
}
.reset-btn {
    background:transparent;
    border:1px solid var(--line);
    color:var(--gold2);
    padding:0 17px;
    font:12px 'Cairo';
    cursor:pointer
}
.result-line {
    display:flex;
    justify-content:space-between;
    color:#9e927f;
    font-size:10px;
    padding:12px 2px 18px
}
.timeline-list {
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:12px
}
.king-card {
    display:flex;
    gap:15px;
    align-items:flex-start;
    text-align:right;
    padding:18px;
    border:1px solid rgba(214,177,108,.18);
    background:rgba(255,255,255,.025);
    cursor:pointer;
    transition:.2s;
    color:var(--paper);
    font-family:inherit
}
.king-card:hover {
    border-color:var(--gold);
    background:rgba(214,177,108,.08)
}
.king-index {
    flex:0 0 38px;
    height:38px;
    display:grid;
    place-items:center;
    border:1px solid var(--line);
    color:var(--gold);
    font:11px 'Cinzel',serif
}
.king-info {
    flex:1
}
.king-info h3 {
    font-size:15px;
    color:var(--gold2)
}
.king-meta {
    font-size:10px;
    color:var(--gold);
    margin:3px 0 7px
}
.king-info p {
    font-size:11px;
    color:#c0b5a4;
    line-height:1.9
}
.king-place {
    font-size:10px;
    color:#a99c87;
    margin-top:8px;
    display:block
}
.empty-state {
    grid-column:1/-1;
    text-align:center;
    padding:40px;
    color:var(--muted);
    border:1px dashed var(--line)
}
.quiz-section {
    background:linear-gradient(130deg,#21190f,#100e0b)
}
.quiz-card {
    display:grid;
    grid-template-columns:.8fr 1.2fr;
    gap:40px;
    align-items:start
}
.quiz-text h2 {
    font-size:30px;
    margin:12px 0
}
.quiz-text p {
    font-size:13px;
    color:var(--muted);
    line-height:2
}
.quiz-box {
    padding:25px;
    border:1px solid var(--line);
    background:rgba(0,0,0,.22)
}
.quiz-progress {
    height:7px;
    background:#332a1d;
    margin:0 0 20px;
    border-radius:9px;
    overflow:hidden
}
.quiz-progress span {
    display:block;
    height:100%;
    width:0;
    background:var(--gold);
    transition:width .25s
}
.quiz-top {
    display:flex;
    justify-content:space-between;
    color:var(--gold2);
    font-size:11px;
    margin-bottom:13px
}
.quiz-box>p {
    font-weight:700;
    margin-bottom:16px;
    line-height:1.9
}
.quiz-options {
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:9px
}
.quiz-options button {
    padding:11px;
    background:#211b12;
    border:1px solid var(--line);
    color:var(--paper);
    font:12px 'Cairo';
    cursor:pointer;
    text-align:right
}
.quiz-options button:hover:not(:disabled) {
    border-color:var(--gold)
}
.quiz-options button.correct {
    background:#25402d;
    border-color:#6eaa7b
}
.quiz-options button.wrong {
    background:#492522;
    border-color:#bd6c5e
}
.quiz-options button:disabled {
    cursor:default;
    opacity:.9
}
#quizFeedback {
    min-height:42px;
    padding-top:12px;
    font-size:12px;
    color:var(--gold2);
    line-height:1.8
}
.quiz-actions {
    display:flex;
    gap:10px;
    align-items:center;
    flex-wrap:wrap
}
.quiz-result {
    display:none;
    text-align:center;
    padding:15px 5px
}
.quiz-result.show {
    display:block
}
.score-number {
    font:700 48px 'Cinzel',serif;
    color:var(--gold2);
    margin:12px
}
.score-message {
    color:var(--muted);
    font-size:13px;
    line-height:2;
    margin-bottom:18px
}
.quiz-secondary {
    border:1px solid var(--line);
    background:transparent;
    color:var(--gold2);
    padding:11px 17px;
    font:12px 'Cairo';
    cursor:pointer
}
footer {
    text-align:center;
    padding:42px 15px;
    background:#090806;
    border-top:1px solid var(--line)
}
.footer-brand {
    font-size:20px;
    color:var(--gold2);
    font-weight:800
}
footer p {
    font-size:11px;
    color:var(--muted);
    margin:7px
}
footer small {
    font-size:10px;
    color:#837865
}
.modal-backdrop {
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.78);
    z-index:100;
    display:grid;
    place-items:center;
    padding:18px
}
.modal-backdrop[hidden] {
    display:none
}
.detail-modal {
    position:relative;
    width:min(570px,100%);
    padding:35px;
    background:#17130d;
    border:1px solid var(--gold);
    box-shadow:0 20px 70px #000;
    max-height:90vh;
    overflow:auto
}
.modal-close {
    position:absolute;
    left:15px;
    top:10px;
    border:0;
    background:none;
    color:var(--gold);
    font-size:28px;
    cursor:pointer
}
.modal-kicker {
    font-size:11px;
    color:var(--gold)
}
.detail-modal h2 {
    font-size:26px;
    margin:10px 0
}
.modal-meta {
    color:var(--gold2);
    font-size:11px;
    margin-bottom:20px
}
.detail-modal>p {
    font-size:13px;
    line-height:2.2;
    color:#d0c4b1
}
.modal-location {
    margin:20px 0;
    color:var(--gold2);
    font-size:12px
}
.references-section {
    background:rgba(16,14,10,.98)
}
.references-intro {
    padding:18px 20px;
    border-right:3px solid var(--gold);
    background:rgba(214,177,108,.07);
    margin-bottom:22px
}
.references-intro p,.references-note {
    font-size:12px;
    color:#c9bda9;
    line-height:2
}
.reference-list {
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:12px
}
.reference-item {
    display:flex;
    gap:15px;
    padding:20px;
    border:1px solid var(--line);
    background:rgba(255,255,255,.025)
}
.reference-number {
    font:14px 'Cinzel',serif;
    color:var(--gold);
    flex:0 0 28px
}
.reference-item h3 {
    font-size:14px;
    color:var(--gold2);
    line-height:1.8
}
.reference-item p {
    font-size:11px;
    color:var(--muted);
    line-height:1.9;
    margin:7px 0
}
.reference-item a {
    font-size:11px;
    color:var(--gold);
    text-decoration:underline;
    text-underline-offset:4px
}
.references-note {
    margin-top:18px
}
.ref-group {
    font-size:15px;
    color:var(--gold2);
    margin:28px 0 12px;
    padding-right:12px;
    border-right:3px solid var(--gold)
}
@media(max-width:650px) {
    .reference-list {
        grid-template-columns:1fr
    }
}
@media(max-width:950px) {
    .era-grid {
        grid-template-columns:repeat(3,1fr)
    }
    .hero-note {
        display:none
    }
}
@media(max-width:650px) {
    .topbar {
        height:70px;
        padding:0 5%
    }
    .menu-btn {
        display:block
    }
    nav {
        display:none;
        position:absolute;
        top:70px;
        right:0;
        left:0;
        background:#100e0b;
        padding:20px;
        flex-direction:column;
        gap:16px;
        border-bottom:1px solid var(--line)
    }
    nav.open {
        display:flex
    }
    .brand b {
        font-size:14px
    }
    .brand small {
        font-size:7px
    }
    .hero {
        padding:125px 7% 100px;
        min-height:95vh
    }
    .hero h1 {
        font-size:42px
    }
    .hero-copy>p {
        font-size:12px
    }
    .hero-stats {
        gap:18px
    }
    .hero-stats strong {
        font-size:19px
    }
    .hero-stats span {
        font-size:9px
    }
    .section-wrap {
        padding:65px 6%
    }
    .section-title {
        display:block
    }
    .section-title>p {
        margin-top:10px
    }
    .era-grid {
        grid-template-columns:1fr 1fr
    }
    .era-card {
        min-height:165px;
        padding:15px
    }
    .timeline-list {
        grid-template-columns:1fr
    }
    .filters>* {
        width:100%
    }
    .search-box {
        min-height:44px
    }
    .quiz-card {
        grid-template-columns:1fr;
        gap:22px
    }
    .quiz-text h2 {
        font-size:24px
    }
    .quiz-options {
        grid-template-columns:1fr 1fr
    }
}
  </style>
 </head>
 <body>
  <div class="site-bg">
  </div>
  <div class="bg-shade">
  </div>
  <header class="topbar">
   <a class="brand" href="#home">
    <span class="brand-mark">
     𓋹
    </span>
    <span>
     <b>
      مجد مصر القديمة
     </b>
     <small>
      ANCIENT EGYPT &bull; HISTORY ARCHIVE
     </small>
    </span>
   </a>
   <button aria-label="فتح القائمة" class="menu-btn" id="menuBtn">
    ☰
   </button>
   <nav id="nav">
    <a href="#home">
     الرئيسية
    </a>
    <a href="#eras">
     العصور
    </a>
    <a href="#timeline">
     الخط الزمني
    </a>
    <a href="#quiz">
     اختبر معلوماتك
    </a>
    <a href="#references">
     المراجع
    </a>
   </nav>
  </header>
  <main>
   <section class="hero" id="home">
    <div class="hero-copy">
     <span class="eyebrow">
      <i>
      </i>
      رحلة عبر آلاف السنين
      <i>
      </i>
     </span>
     <h1>
      حكاية أرض الملوك&hellip;
      <br/>
      <em>
       ومهد العظمة والخلود
      </em>
     </h1>
     <p>
      اكتشف ملوك مصر القديمة، وتعرّف على الأسرات والعصور، وتتبع أهم الأحداث التي صنعت واحدة من أعظم حضارات العالم.
     </p>
     <div class="hero-actions">
      <a class="btn btn-gold" href="#eras">
       ابدأ الرحلة &larr;
      </a>
      <a class="btn btn-outline" href="#timeline">
       استكشف الملوك
      </a>
     </div>
     <div class="hero-stats">
      <div>
       <strong id="kingCount">
        &mdash;
       </strong>
       <span>
        مدخلًا تاريخيًا في السجل
       </span>
      </div>
      <div>
       <strong id="eraCount">
        10
       </strong>
       <span>
        فترات معروضة
       </span>
      </div>
      <div>
       <strong id="questionCount">
        20
       </strong>
       <span>
        سؤالًا في الاختبار
       </span>
      </div>
     </div>
    </div>
    <div class="hero-note">
     <span>
      𓂀
     </span>
     <b>
      من النيل بدأت الحكاية
     </b>
     <small>
      THE STORY OF ANCIENT EGYPT
     </small>
    </div>
    <a class="scroll-cue" href="#eras">
     اكتشف المحتوى &darr;
    </a>
   </section>
   <section class="intro section-wrap">
    <div class="section-kicker">
     بوابتك إلى الماضي
    </div>
    <h2>
     التاريخ ليس أسماءً وتواريخ فقط
    </h2>
    <p>
     إنه قصة بناء الدولة، وصعود الملوك، وتطور العقائد، والتجارة، والعمارة، والصراعات التي غيّرت مسار مصر عبر العصور.
    </p>
   </section>
   <section class="eras-section section-wrap" id="eras">
    <div class="section-title">
     <div>
      <span class="section-kicker">
       رحلتنا التاريخية
      </span>
      <h2>
       العصور الرئيسية
      </h2>
     </div>
     <p>
      اختر عصرًا لعرض ملوكه وأبرز أحداثه.
     </p>
    </div>
    <div class="era-grid" id="eraGrid">
    </div>
   </section>
   <section class="timeline-section section-wrap" id="timeline">
    <div class="section-title">
     <div>
      <span class="section-kicker">
       من ملك إلى ملك
      </span>
      <h2>
       السجل الزمني للملوك
      </h2>
     </div>
     <p>
      ابحث بالاسم أو صفِّ النتائج حسب العصر والأسرة. التواريخ التفصيلية لحكم كثير من الملوك غير محسومة.
     </p>
    </div>
    <div class="filters">
     <label class="search-box">
      <span>
       &telrec;
      </span>
      <input id="searchInput" placeholder="ابحث عن ملك أو حدث أو موقع..." type="search"/>
     </label>
     <select aria-label="اختر العصر" id="eraFilter">
      <option value="">
       كل العصور
      </option>
     </select>
     <select aria-label="اختر الأسرة" id="dynastyFilter">
      <option value="">
       كل الأسرات
      </option>
     </select>
     <button class="reset-btn" id="resetFilters">
      إعادة ضبط
     </button>
    </div>
    <div class="result-line">
     <span id="resultCount">
     </span>
     <span>
      اضغط على البطاقة لقراءة التفاصيل
     </span>
    </div>
    <div class="timeline-list" id="timelineList">
    </div>
   </section>
   <section class="references-section section-wrap" id="references">
    <div class="section-title">
     <div>
      <span class="section-kicker">
       مصادر ومراجع
      </span>
      <h2>
       من أين جاءت المعلومات؟
      </h2>
     </div>
     <p>
      التواريخ قبل العصور المتأخرة تقريبية، وقد تختلف بين المراجع بسبب طبيعة الأدلة الأثرية وقوائم الملوك.
     </p>
    </div>
    <div class="references-intro">
     <p>
      <strong>
       منهج استخدام الأرقام:
      </strong>
      لا يعرض الموقع سنوات حكم دقيقة لكل ملك ما لم تكن مدعومة بدليل واضح. نطاقات العصور أدناه تقريبية، وليست تواريخ قطعية. عند اختلاف المراجع، نستخدم صيغة &laquo;حوالي&raquo; بدل تقديم رقم واحد باعتباره حقيقة نهائية. وقد اعتمدت القوائم على أكثر من مرجع، خصوصًا في عصري الانتقال الثاني والثالث.
     </p>
    </div>
    <h3 class="ref-group">
     المراجع الإلكترونية والمتحفية
    </h3>
    <div class="reference-list">
     <article class="reference-item">
      <span class="reference-number">
       01
      </span>
      <div>
       <h3>
        The Metropolitan Museum of Art &mdash; List of Rulers of Ancient Egypt and Nubia
       </h3>
       <p>
        مرجع متحفي يشرح مصادر قوائم الملوك وصعوبات بناء التسلسل الزمني، ويعرض نطاقات زمنية تقريبية للأسرات.
       </p>
       <a href="https://www.metmuseum.org/toah/hd/phar/hd_phar.htm" rel="noopener noreferrer" target="_blank">
        فتح مرجع متحف المتروبوليتان &nearrow;
       </a>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       02
      </span>
      <div>
       <h3>
        National Museums Scotland &mdash; Ancient Egyptian Chronology
       </h3>
       <p>
        يعرض تقسيمات تاريخ مصر القديمة وفق كتاب The Oxford History of Ancient Egypt، ويؤكد أن التواريخ القديمة تقريبية وأن الباحثين قد يختلفون فيها.
       </p>
       <a href="https://files.nms.ac.uk/production/Documents/Our-Impact/Collections-reviews/Ancient-Egyptian-collections/ancient-egyptian-collections-in-scottish-museums.pdf" rel="noopener noreferrer" target="_blank">
        فتح ملف التسلسل الزمني &nearrow;
       </a>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       03
      </span>
      <div>
       <h3>
        Pharaoh.se &mdash; Chronology in the Ancient World
       </h3>
       <p>
        مورد إلكتروني مفيد لتتبع قوائم الملوك والمصادر القديمة. يوضح الموقع نفسه أن ترتيب بعض الملوك ووجود بعضهم محل نقاش، وأنه ليس موقعًا أكاديميًا متخصصًا؛ لذلك يُستخدم كمصدر مساعد لا كمرجع وحيد.
       </p>
       <a href="https://pharaoh.se/library/chronology/" rel="noopener noreferrer" target="_blank">
        فتح Pharaoh.se &nearrow;
       </a>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       04
      </span>
      <div>
       <h3>
        Egipto Exclusivo &mdash; History of Egypt
       </h3>
       <p>
        مقدمة عامة مبسطة لتاريخ مصر، تصلح للقراءة التمهيدية، وليست بديلًا عن المراجع المتحفية أو الأكاديمية عند توثيق التواريخ والتفاصيل الدقيقة.
       </p>
       <a href="https://www.egiptoexclusivo.com/en/culture/egypt-history/" rel="noopener noreferrer" target="_blank">
        فتح Egipto Exclusivo &nearrow;
       </a>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       05
      </span>
      <div>
       <h3>
        UCLA Encyclopedia of Egyptology &mdash; Chronology of Ancient Egypt
       </h3>
       <p>
        موسوعة أكاديمية تابعة لجامعة كاليفورنيا، استُخدمت لمراجعة ترتيب الأسرات وأسماء الملوك والتواريخ التقريبية.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       06
      </span>
      <div>
       <h3>
        UCL Digital Egypt &mdash; Egyptian Chronology
       </h3>
       <p>
        مشروع تعليمي تابع لكلية الآثار بجامعة لندن، استُخدم لتحديد الفترات التاريخية وتسلسلها الزمني.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       07
      </span>
      <div>
       <h3>
        UCL Digital Egypt &mdash; Third Intermediate Period
       </h3>
       <p>
        مرجع لتاريخ الأسرات 21 إلى 25، والانقسام السياسي وظهور الأسرات المحلية، مع قائمة بأسماء الملوك والفترات التقريبية لحكمهم.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       08
      </span>
      <div>
       <h3>
        Ladynin, Ivan &mdash; Late Dynastic Period (UCLA Encyclopedia of Egyptology, 2013)
       </h3>
       <p>
        دراسة أكاديمية عن الأسرات 28 و29 و30، والفترة الأخيرة من الحكم المصري المستقل قبل عودة السيطرة الفارسية.
       </p>
      </div>
     </article>
    </div>
    <h3 class="ref-group">
     الكتب الأكاديمية والمراجع الحديثة
    </h3>
    <div class="reference-list">
     <article class="reference-item">
      <span class="reference-number">
       09
      </span>
      <div>
       <h3>
        Shaw, Ian (ed.) &mdash; The Oxford History of Ancient Egypt, Oxford University Press, 2000
       </h3>
       <p>
        كتاب أكاديمي شامل، يضم فصولًا متخصصة عن عصر الانتقال الثاني والدولة الحديثة وعصر الانتقال الثالث والعصر المتأخر.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       10
      </span>
      <div>
       <h3>
        نيكولاس غريمال &mdash; تاريخ مصر القديمة (Nicolas Grimal)
       </h3>
       <p>
        مرجع أكاديمي مهم في دراسة تاريخ مصر وتسلسل الأسرات.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       11
      </span>
      <div>
       <h3>
        سليم حسن &mdash; موسوعة مصر القديمة
       </h3>
       <p>
        من أهم المراجع العربية المتخصصة في الحضارة المصرية القديمة.
       </p>
      </div>
     </article>
    </div>
    <h3 class="ref-group">
     المصادر الأصلية والتاريخية القديمة
    </h3>
    <div class="reference-list">
     <article class="reference-item">
      <span class="reference-number">
       12
      </span>
      <div>
       <h3>
        بردية تورين للملوك (Turin King List)
       </h3>
       <p>
        ترجع إلى عصر الدولة الحديثة، وتتضمن أسماء عدد كبير من الملوك ومدد حكمهم، لكن أجزاء منها تالفة فلا تحتوي على سجل كامل.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       13
      </span>
      <div>
       <h3>
        حجر باليرمو (Palermo Stone)
       </h3>
       <p>
        لوحة من حجر البازلت تسجل أسماء الملوك وأحداثًا سنوية من العصور المبكرة حتى أجزاء من الأسرة الخامسة.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       14
      </span>
      <div>
       <h3>
        قوائم الملوك في المعابد
       </h3>
       <p>
        قائمة أبيدوس في معبد سيتي الأول، وقائمة الكرنك، وقائمة سقارة. تساعد في معرفة ترتيب الملوك، لكنها لا تسجل جميع الحكام دون استثناء.
       </p>
      </div>
     </article>
     <article class="reference-item">
      <span class="reference-number">
       15
      </span>
      <div>
       <h3>
        مانيتون السمنودي (Manetho)
       </h3>
       <p>
        كاهن ومؤرخ مصري عاش في العصر البطلمي خلال القرن الثالث قبل الميلاد، وألّف تاريخًا لمصر باللغة اليونانية وارتبط اسمه بتقسيم الملوك إلى أسرات. وصلتنا معلومات كتابه عبر اقتباسات لاحقة، لا عن نسخة أصلية كاملة.
       </p>
      </div>
     </article>
    </div>
    <p class="references-note">
     ملاحظة: المراجع أعلاه تدعم الإطار التاريخي العام والتسلسل الزمني. لا يعني إدراجها أن كل جملة في كل بطاقة منقولة حرفيًا منها؛ ينبغي إضافة مرجع متخصص لكل معلومة تفصيلية عند تحويل الموقع إلى بحث أكاديمي. كما أن بعض مراجع الويكيبيديا والصحافة يصلح للاستئناس العام فقط، ويجب مراجعته بمصادر أكاديمية وأثرية.
    </p>
   </section>
   <section class="quiz-section section-wrap" id="quiz">
    <div class="quiz-card">
     <div class="quiz-text">
      <span class="section-kicker">
       اختبر ذاكرتك
      </span>
      <h2>
       امتحان تاريخ مصر القديمة
      </h2>
      <p>
       أجب عن 20 سؤالًا متنوعًا حول الملوك والأسرات والأحداث والمواقع التاريخية. ستحصل على درجتك النهائية بعد إنهاء جميع الأسئلة.
      </p>
     </div>
     <div class="quiz-box" id="quizBox">
      <div class="quiz-progress">
       <span id="progressBar">
       </span>
      </div>
      <div class="quiz-top">
       <span id="questionNumber">
        السؤال 1 من 20
       </span>
       <span id="liveScore">
        الدرجة: 0
       </span>
      </div>
      <p id="quizQuestion">
      </p>
      <div class="quiz-options" id="quizOptions">
      </div>
      <div aria-live="polite" id="quizFeedback">
      </div>
      <div class="quiz-actions">
       <button class="btn btn-gold" hidden="" id="nextQuestion">
        السؤال التالي &larr;
       </button>
      </div>
      <div class="quiz-result" id="quizResult">
       <span class="section-kicker">
        نتيجة الامتحان
       </span>
       <h2>
        لقد أنهيت الاختبار!
       </h2>
       <div class="score-number" id="finalScore">
        0 / 20
       </div>
       <p class="score-message" id="scoreMessage">
       </p>
       <button class="btn btn-gold" id="restartQuiz">
        إعادة الامتحان &orarr;
       </button>
      </div>
     </div>
    </div>
   </section>
  </main>
  <footer>
   <div class="footer-brand">
    𓋹 مجد مصر القديمة
   </div>
   <p>
    منصة تعليمية لاستكشاف تاريخ الحضارة المصرية القديمة
   </p>
   <small>
    إعداد History Team &bull; EJ-KOSEN
   </small>
  </footer>
  <div class="modal-backdrop" hidden="" id="detailModal">
   <article aria-labelledby="modalKing" aria-modal="true" class="detail-modal" role="dialog">
    <button aria-label="إغلاق" class="modal-close" id="modalClose">
     &times;
    </button>
    <span class="modal-kicker" id="modalEra">
    </span>
    <h2 id="modalKing">
    </h2>
    <div class="modal-meta" id="modalMeta">
    </div>
    <p id="modalDescription">
    </p>
    <div class="modal-location">
     <span>
      &target;
     </span>
     <span id="modalPlace">
     </span>
    </div>
   </article>
  </div>
  <script>
   const HISTORY = [
{era:"العصر العتيق",dynasty:"1",king:"نعرمر (مينا)",description:"مؤسس الأسرة الأولى وموحّد القطرين؛ ارتبط اسمه بتوحيد مصر وباللوحة الشهيرة التي تسجل انتصاره. وتُنسب إليه تقاليد تأسيس منف، مع وجود نقاش تاريخي حول تفاصيل ذلك.",place:"منف وأبيدوس"},
{era:"العصر العتيق",dynasty:"1",king:"حور عحا",description:"عمل على تثبيت دعائم الوحدة السياسية، وترتبط به آثار ومنشآت دينية في بدايات الدولة المصرية.",place:"منف وأبيدوس"},
{era:"العصر العتيق",dynasty:"1",king:"جر",description:"شهد عهده نشاطًا عسكريًا وتجاريًا في مناطق الحدود، بما فيها النوبة وسيناء.",place:"أبيدوس وسيناء"},
{era:"العصر العتيق",dynasty:"1",king:"مريت نيت",description:"شخصية ملكية بارزة من الأسرة الأولى؛ ربما حكمت بصفتها وصية أو حاكمة، وما زال تحديد وضعها السياسي الدقيق موضع نقاش.",place:"أبيدوس"},
{era:"العصر العتيق",dynasty:"1",king:"دن",description:"ارتبط عهده بتطور الألقاب الملكية والإدارة وجباية الموارد، وتُظهر آثاره ازدهارًا في تنظيم الدولة.",place:"أبيدوس"},
{era:"العصر العتيق",dynasty:"2",king:"حتب سخم وى",description:"مؤسس الأسرة الثانية وفق الترتيب الشائع؛ ارتبط اسمه بمرحلة إعادة تنظيم الحكم بعد انتقال الأسرة.",place:"منف وسقارة"},
{era:"العصر العتيق",dynasty:"2",king:"ني نتر",description:"ملك من الأسرة الثانية؛ تشير الشواهد إلى إدارة أقاليم البلاد ومتابعة شؤون الضرائب والموارد.",place:"منف"},
{era:"العصر العتيق",dynasty:"2",king:"بر إيب سن",description:"تميّز باستخدام رمز الإله ست في شاراته الملكية بدل حورس، وهو ما يعكس سياقًا دينيًا وسياسيًا معقدًا.",place:"أبيدوس"},
{era:"العصر العتيق",dynasty:"2",king:"خع سخموي",description:"آخر ملوك الأسرة الثانية؛ ارتبط عهده بإعادة توحيد البلاد بعد اضطرابات، وله منشآت ملكية مهمة في أبيدوس.",place:"أبيدوس"},
{era:"الدولة القديمة",dynasty:"3",king:"زوسر",description:"صاحب المجموعة الجنائزية والهرم المدرج في سقارة، وهو علامة فارقة في تطور العمارة الحجرية. ارتبط المشروع بالمهندس إمحوتب.",place:"سقارة"},
{era:"الدولة القديمة",dynasty:"3",king:"سانخت (نب كا)",description:"من أوائل ملوك الأسرة الثالثة. تُنسب إلى عصره أنشطة لتأمين الحدود الشرقية واستغلال موارد سيناء، لكن تفاصيلها محدودة.",place:"سيناء"},
{era:"الدولة القديمة",dynasty:"4",king:"سنفرو",description:"مؤسس الأسرة الرابعة؛ ارتبطت به أهرامات ميدوم والهرم المنحني والهرم الأحمر، كما شهد عهده بعثات تجارية إلى الخارج.",place:"ميدوم ودهشور"},
{era:"الدولة القديمة",dynasty:"4",king:"خوفو",description:"صاحب الهرم الأكبر بالجيزة، أحد عجائب الدنيا السبع في العالم القديم.",place:"الجيزة"},
{era:"الدولة القديمة",dynasty:"4",king:"جدف رع",description:"ملك من الأسرة الرابعة؛ ارتبط هرمه بمنطقة أبو رواش، ويظهر في عهده بروز لقب ابن رع في الألقاب الملكية.",place:"أبو رواش"},
{era:"الدولة القديمة",dynasty:"4",king:"خفرع",description:"صاحب الهرم الثاني بالجيزة؛ ويرتبط عهده تقليديًا بتمثال أبي الهول ومجمعه الجنائزي.",place:"الجيزة"},
{era:"الدولة القديمة",dynasty:"4",king:"منكاورع",description:"صاحب الهرم الثالث بالجيزة، وهو أصغر أهرامات المجموعة الرئيسية.",place:"الجيزة"},
{era:"الدولة القديمة",dynasty:"5",king:"أوسركاف",description:"مؤسس الأسرة الخامسة؛ ارتبط عهده بتعاظم عبادة رع وبناء معبد للشمس في منطقة أبو صير.",place:"أبو صير"},
{era:"الدولة القديمة",dynasty:"5",king:"ساحو رع",description:"شهد عهده بعثات تجارية وبحرية إلى مناطق مثل بلاد بونت وشرق المتوسط، وتُظهر نقوش معبده نشاطًا خارجيًا واسعًا.",place:"أبو صير"},
{era:"الدولة القديمة",dynasty:"5",king:"ني أوسر رع",description:"شيّد معبدًا بارزًا للشمس في أبو غراب، واستكمل مشروعات ملكية في منطقة أبو صير.",place:"أبو غراب"},
{era:"الدولة القديمة",dynasty:"5",king:"ونيس (أوناس)",description:"أول ملك نُقشت متون الأهرام في هرمه بسقارة، وهي نصوص دينية جنائزية مهمة.",place:"سقارة"},
{era:"الدولة القديمة",dynasty:"6",king:"تتي",description:"مؤسس الأسرة السادسة؛ شهد عهده استمرار البعثات إلى المحاجر ونمو نفوذ حكام الأقاليم.",place:"سقارة"},
{era:"الدولة القديمة",dynasty:"6",king:"بيبي الأول",description:"ارتبط عهده بحملات عسكرية خارج الحدود، وتوثّق سيرة القائد وني نشاطًا عسكريًا في عصره.",place:"سيناء"},
{era:"الدولة القديمة",dynasty:"6",king:"مرن رع الأول",description:"اهتم بالجنوب وبمنطقة أسوان والنوبة، وتشير النقوش إلى أعمال مرتبطة بالملاحة والتجارة عبر الشلالات.",place:"أسوان"},
{era:"الدولة القديمة",dynasty:"6",king:"بيبي الثاني",description:"من أطول الملوك حكمًا وفق التقديرات الشائعة؛ شهد عهده نشاط بعثات إلى إفريقيا، ثم تزايدت تحديات سلطة الدولة المركزية.",place:"منف وأسوان"},
{era:"الاضمحلال الأول",dynasty:"7–8",king:"ملوك منف الغامضون",description:"تتابع عدد من الملوك في فترة ضعف سياسي، وتظل معلومات كثير منهم محدودة بسبب قلة الشواهد الأثرية.",place:"منف"},
{era:"الاضمحلال الأول",dynasty:"9",king:"خيتي الأول",description:"ارتبط بتأسيس نفوذ حكام إهناسيا في الشمال، وبمحاولات إعادة الأمن والسيطرة على مناطق الدلتا ومصر الوسطى.",place:"إهناسيا"},
{era:"الاضمحلال الأول",dynasty:"10",king:"مري كارع",description:"ملك من حكام إهناسيا؛ ارتبط اسمه بنص تعاليم الملك لمري كارع، وهو مصدر أدبي مهم عن الحكم.",place:"إهناسيا"},
{era:"الدولة الوسطى",dynasty:"11",king:"أنتف الأول والثاني والثالث",description:"أمراء طيبة الذين وسّعوا نفوذهم تدريجيًا خلال الصراع مع حكام الشمال، ومهّدوا لإعادة توحيد البلاد.",place:"طيبة وأبيدوس"},
{era:"الدولة الوسطى",dynasty:"11",king:"منتوحتب الثاني",description:"أعاد توحيد مصر ومهّد لقيام الدولة الوسطى؛ شُيّد له مجمع جنائزي مميز في الدير البحري.",place:"الدير البحري"},
{era:"الدولة الوسطى",dynasty:"12",king:"أمنمحات الأول",description:"مؤسس الأسرة الثانية عشرة؛ نقل مركز الحكم إلى إتج تاوي، وعمل على تقوية الحدود الشرقية.",place:"اللشت وإتج تاوي"},
{era:"الدولة الوسطى",dynasty:"12",king:"سنوسرت الأول",description:"عزز النفوذ جنوبًا، وشهد عهده مشروعات معمارية ودينية في مناطق منها الكرنك والفيوم.",place:"الكرنك"},
{era:"الدولة الوسطى",dynasty:"12",king:"سنوسرت الثاني",description:"ارتبط اسمه بمشروعات تطوير الفيوم وبهرمه في اللاهون، وبمدينة العمال القريبة منه.",place:"اللاهون والفيوم"},
{era:"الدولة الوسطى",dynasty:"12",king:"سنوسرت الثالث",description:"عزز السيطرة المصرية في النوبة وأقام تحصينات عند سمنة وقمنة؛ كما أعاد تنظيم الإدارة الإقليمية.",place:"سمنة وقمنة"},
{era:"الدولة الوسطى",dynasty:"12",king:"أمنمحات الثالث",description:"شهد عهده نشاطًا اقتصاديًا وزراعيًا كبيرًا في الفيوم، ويرتبط اسمه بمشروعات ري ومنشآت ملكية.",place:"الفيوم"},
{era:"الدولة الوسطى",dynasty:"12",king:"سبك نفرو",description:"حكمت في نهاية الأسرة الثانية عشرة، وتُعد من أبرز النساء اللاتي تولين العرش في مصر القديمة.",place:"الفيوم"},
{era:"الاضمحلال الثاني",dynasty:"13",king:"ملوك الأسرة الثالثة عشرة",description:"تعاقب عدد كبير من الملوك خلال الأسرة، وتفاوتت قوة السلطة المركزية؛ وتُنسب إلى بعضهم منشآت ملكية في سقارة.",place:"سقارة"},
{era:"الاضمحلال الثاني",dynasty:"15",king:"ساليتيس",description:"يُنسب إليه تأسيس حكم الهكسوس في مصر واتخاذ أواريس عاصمة لهم. وتبقى أسماء ملوك الهكسوس وترتيبهم موضع نقاش بين الباحثين.",place:"أواريس"},
{era:"الاضمحلال الثاني",dynasty:"15",king:"ششي",description:"من ملوك الهكسوس، وتوجد شواهد أثرية على امتداد نفوذه.",place:"أواريس"},
{era:"الاضمحلال الثاني",dynasty:"15",king:"خيان",description:"من أبرز ملوك الهكسوس؛ امتدت علاقاته التجارية والدبلوماسية إلى مناطق خارج مصر، وعُثر على آثار تحمل اسمه في أماكن بعيدة.",place:"أواريس"},
{era:"الاضمحلال الثاني",dynasty:"15",king:"أبوبي (أبوفيس)",description:"من أشهر ملوك الهكسوس، عاصر الملك سقنن رع. ارتبط اسمه بقصة أدبية مصرية قديمة تُعرف بقصة أبوفيس وسقنن رع وتتضمن حكاية فرس النهر. وهي نص أدبي وليست رسالة تاريخية أصلية عُثر عليها.",place:"أواريس وطيبة"},
{era:"الاضمحلال الثاني",dynasty:"15",king:"خامودي",description:"آخر ملوك الهكسوس المعروفين في التسلسل التقليدي؛ انتهى حكمهم بعد حملات أحمس الأول على أواريس.",place:"أواريس"},
{era:"الاضمحلال الثاني",dynasty:"16",king:"حكام الأسرة السادسة عشرة",description:"مجموعة من الحكام لا تزال طبيعة حكمهم وترتيبهم موضع خلاف. تشير دراسات إلى وجود حكام محليين في طيبة، بينما تختلف الآراء حول صلتهم بالهكسوس. من الأسماء المرتبطة بالفترة: جحوتي وسوبك حتب الثامن وسوبك إم ساف. ولا يصح الجزم بأنهم أسرة محلية واحدة.",place:"طيبة"},
{era:"الاضمحلال الثاني",dynasty:"17",king:"سوبك إم ساف الأول والثاني",description:"من حكام الأسرة السابعة عشرة في طيبة، وارتبط عهدهما بأعمال بناء وترميم.",place:"طيبة"},
{era:"الاضمحلال الثاني",dynasty:"17",king:"راهوتب",description:"من ملوك الأسرة السابعة عشرة، وشهد عهده استمرار الحكم المحلي في طيبة.",place:"طيبة"},
{era:"الاضمحلال الثاني",dynasty:"17",king:"سقنن رع (التاعا الثاني)",description:"دخل في الصراع مع الهكسوس، وتُظهر مومياؤه إصابات شديدة يُرجح ارتباطها بوفاته.",place:"طيبة"},
{era:"الاضمحلال الثاني",dynasty:"17",king:"كامس",description:"واصل الحرب ضد الهكسوس وهاجم مواقعهم وقوافلهم، ومهد الطريق لاستكمال التحرير. ولا يُنسب التحرير الكامل إليه ولا إلى سقنن رع؛ فقد اكتمل في عهد أحمس الأول.",place:"طيبة وأواريس"},
{era:"الدولة الحديثة",dynasty:"18",king:"أحمس الأول",description:"استكمل حرب التحرير وطرد الهكسوس من مصر، وأعاد توحيد البلاد وبدأ عصر الدولة الحديثة. تضعه بعض القوائم في ختام الأسرة 17 وبعضها في مطلع الأسرة 18.",place:"طيبة وأواريس"},
{era:"الدولة الحديثة",dynasty:"18",king:"أمنحتب الأول",description:"اهتم بتأمين حدود مصر وتوسيع نفوذها، وشهد عهده تطورًا في العمارة الملكية والجنائزية.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"18",king:"تحتمس الأول",description:"وسّع النفوذ المصري جنوبًا وشمالًا، ووصلت حملاته إلى مناطق في بلاد النوبة وبلاد الشام.",place:"النوبة وبلاد الشام"},
{era:"الدولة الحديثة",dynasty:"18",king:"تحتمس الثاني",description:"واجه تمردات في النوبة، وعمل على تثبيت سلطة مصر في المناطق التابعة لها.",place:"النوبة"},
{era:"الدولة الحديثة",dynasty:"18",king:"حتشبسوت",description:"أرسلت بعثة تجارية شهيرة إلى بلاد بونت، واهتمت بالتجارة والبناء، ومن أشهر آثارها معبد الدير البحري.",place:"الدير البحري"},
{era:"الدولة الحديثة",dynasty:"18",king:"تحتمس الثالث",description:"من أعظم القادة العسكريين المصريين؛ قاد حملات عديدة وانتصر في معركة مجدو، ووسع الإمبراطورية المصرية.",place:"مجدو وبلاد الشام"},
{era:"الدولة الحديثة",dynasty:"18",king:"أمنحتب الثاني",description:"قاد حملات عسكرية في بلاد الشام لتثبيت النفوذ المصري.",place:"بلاد الشام"},
{era:"الدولة الحديثة",dynasty:"18",king:"تحتمس الرابع",description:"صاحب لوحة الحلم الموجودة بين قدمي أبي الهول، وعمل على تعزيز العلاقات الدبلوماسية مع الميتانيين.",place:"الجيزة"},
{era:"الدولة الحديثة",dynasty:"18",king:"أمنحتب الثالث",description:"شهد عهده ازدهارًا اقتصاديًا ودبلوماسيًا، وشيّد منشآت ضخمة منها معبد الأقصر وتمثالا ممنون.",place:"الأقصر وغرب طيبة"},
{era:"الدولة الحديثة",dynasty:"18",king:"أمنحتب الرابع (إخناتون)",description:"دعا إلى عبادة آتون ونقل العاصمة إلى أخت آتون (تل العمارنة)، وأحدث تحولًا دينيًا وفنيًا كبيرًا. والأدق وصفها بثورة دينية ذات طابع خاص، لا بأول ديانة توحيدية بصورة قاطعة.",place:"تل العمارنة"},
{era:"الدولة الحديثة",dynasty:"18",king:"سمنخ كارع",description:"حكم لفترة قصيرة، ولا تزال هويته وعلاقته بأواخر عهد إخناتون موضع نقاش.",place:"تل العمارنة"},
{era:"الدولة الحديثة",dynasty:"18",king:"توت عنخ آمون",description:"أعاد الاعتبار لعبادة آمون والعبادات التقليدية والمراكز الدينية، واشتهر باكتشاف مقبرته عام 1922.",place:"وادي الملوك"},
{era:"الدولة الحديثة",dynasty:"18",king:"آي",description:"تولى الحكم بعد توت عنخ آمون، وكان من كبار رجال الدولة في عهده.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"18",king:"حور محب",description:"كان قائدًا عسكريًا قبل توليه العرش، وأصدر إصلاحات إدارية وقضائية لمكافحة الفساد وإعادة تنظيم الدولة. ولا يُنسب إليه إصدار أول قوانين مدنية في التاريخ.",place:"طيبة ومنف"},
{era:"الدولة الحديثة",dynasty:"19",king:"رمسيس الأول",description:"مؤسس الأسرة التاسعة عشرة، وكان من كبار قادة الجيش في عهد حور محب.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"19",king:"سيتي الأول",description:"أعاد توسيع النفوذ المصري في بلاد الشام وخاض حملات ضد الحيثيين، وأكمل أعمالًا معمارية كبرى في الكرنك.",place:"الكرنك وأبيدوس"},
{era:"الدولة الحديثة",dynasty:"19",king:"رمسيس الثاني",description:"حكم فترة طويلة وخاض معركة قادش ضد الحيثيين، وارتبط عهده بمعاهدة السلام المصرية الحيثية وشيّد معبدي أبو سمبل. المعاهدة من أقدم معاهدات السلام الدولية الموثقة، لكن لا يصح الجزم بأنها الأولى في تاريخ البشرية.",place:"أبو سمبل وقادش"},
{era:"الدولة الحديثة",dynasty:"19",king:"مرنبتاح",description:"واجه غزوات الليبيين ومجموعات من شعوب البحر، واشتهر بلوحة مرنبتاح أو لوحة النصر.",place:"الدلتا"},
{era:"الدولة الحديثة",dynasty:"19",king:"سيتي الثاني",description:"تولى الحكم وسط صراعات سياسية داخل الأسرة.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"19",king:"أمنمس (آمون مس)",description:"حكم في فترة مضطربة، وتداخلت فترة حكمه مع حكم سيتي الثاني بحسب بعض إعادة بناء التسلسل الزمني.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"19",king:"سبتاح",description:"تولى الحكم في أواخر الأسرة التاسعة عشرة.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"19",king:"توسرت",description:"حكمت في نهاية الأسرة وتُعد آخر حكامها.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"20",king:"ست نخت",description:"مؤسس الأسرة العشرين، أعاد الاستقرار السياسي بعد اضطرابات نهاية الأسرة التاسعة عشرة.",place:"طيبة"},
{era:"الدولة الحديثة",dynasty:"20",king:"رمسيس الثالث",description:"واجه هجمات شعوب البحر والليبيين ونجح في صدها، وبنى معبد مدينة هابو.",place:"مدينة هابو"},
{era:"الدولة الحديثة",dynasty:"20",king:"رمسيس الرابع إلى الحادي عشر",description:"شهدت هذه المرحلة تراجع القوة السياسية والاقتصادية، وازدياد نفوذ كهنة آمون، وإضراب عمال دير المدينة (أقدم إضراب عمالي موثق معروف)، وانتشار سرقة المقابر الملكية، وتزايد الانقسام حتى نهاية الدولة الحديثة.",place:"دير المدينة وطيبة"},
{era:"عصر الانتقال الثالث",dynasty:"21",king:"سمندس",description:"أسس حكمًا في شمال مصر واتخذ تانيس مركزًا للحكم.",place:"تانيس"},
{era:"عصر الانتقال الثالث",dynasty:"21",king:"أمنم نسو وأمنم أوب وأوسركون الأكبر وسي آمون",description:"من ملوك الأسرة الحادية والعشرين. وشهد العصر وجود مركز للحكم في تانيس شمالًا، وتزايد نفوذ كبار كهنة آمون في طيبة، وتقاسم النفوذ السياسي والإداري بين الشمال والجنوب.",place:"تانيس وطيبة"},
{era:"عصر الانتقال الثالث",dynasty:"21",king:"بسوسنس الأول",description:"من أشهر ملوك الأسرة، وعُثر على مقبرته الملكية وكنوزها في تانيس.",place:"تانيس"},
{era:"عصر الانتقال الثالث",dynasty:"21",king:"بسوسنس الثاني",description:"آخر ملوك الأسرة الحادية والعشرين.",place:"تانيس"},
{era:"عصر الانتقال الثالث",dynasty:"22",king:"ششنق الأول",description:"مؤسس الأسرة الليبية، أعاد تنظيم الحكم وقاد حملة عسكرية إلى بلاد الشام على مملكة يهوذا. ولا يوجد دليل أثري قاطع على أنه نهب هيكل سليمان تحديدًا.",place:"بوباستيس وبلاد الشام"},
{era:"عصر الانتقال الثالث",dynasty:"22",king:"أوسركون الأول",description:"اهتم بالمعابد والمنشآت الدينية.",place:"الدلتا"},
{era:"عصر الانتقال الثالث",dynasty:"22",king:"ملوك الأسرة الثانية والعشرين الآخرون",description:"منهم تاكلوت الأول وششنق الثاني وأوسركون الثاني (اهتم بالمشروعات المعمارية والدينية) وششنق الثالث (حكم في فترة شهدت تراجع وحدة البلاد) ثم ششنق الرابع وبامي وششنق الخامس. ولم تظل مصر موحدة طوال الأسرة، بل ظهرت مراكز حكم متزامنة.",place:"الدلتا"},
{era:"عصر الانتقال الثالث",dynasty:"23",king:"حكام الأسرة الثالثة والعشرين",description:"أبرزهم بادي باست الأول وأوسركون الرابع وإيوبوت الثاني وحكام محليون آخرون. تميز العصر بتعدد مراكز الحكم في الدلتا ومصر الوسطى، ووجود حكام متزامنين، وضعف السلطة المركزية.",place:"الدلتا ومصر الوسطى"},
{era:"عصر الانتقال الثالث",dynasty:"24",king:"تف ناخت",description:"أمير من سايس، سعى إلى توحيد حكام الدلتا تحت سلطته.",place:"سايس"},
{era:"عصر الانتقال الثالث",dynasty:"24",king:"باكنرع نف (بوكوريس)",description:"آخر ملوك الأسرة الرابعة والعشرين، واشتهر في الروايات القديمة بالحكمة والتشريعات. والأسرتان 23 و24 لكل منهما تسلسلها الخاص مع تزامن بين بعض الحكام.",place:"سايس"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"كاشتا",description:"من أوائل الحكام الكوشيين الذين بسطوا نفوذهم على أجزاء من مصر.",place:"نبتة وطيبة"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"بعنخي (بيا)",description:"أخضع عددًا من حكام الدلتا، وسجل انتصاراته في لوحة النصر بجبل البركل.",place:"جبل البركل"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"شباكا",description:"عزز الحكم الكوشي في مصر، وارتبط اسمه بحجر شباكا الذي يتضمن نصًا دينيًا يُعرف بنص لاهوت منف.",place:"منف"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"شبتكو",description:"واصل حكم الأسرة وعلاقاتها السياسية والعسكرية.",place:"مصر والنوبة"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"طهارقا",description:"من أقوى ملوك الأسرة، اهتم بالبناء في الكرنك وواجه التوسع الآشوري. وليس آخر ملوك الأسرة؛ فقد خلفه تانتاماني.",place:"الكرنك"},
{era:"عصر الانتقال الثالث",dynasty:"25",king:"تانتاماني",description:"آخر ملوك الأسرة في مصر، حاول استعادة السيطرة على البلاد بعد الغزو الآشوري.",place:"طيبة ونبتة"},
{era:"العصر المتأخر",dynasty:"26",king:"بسماتيك الأول",description:"أسس حكم الأسرة الصاوية وأعاد توحيد مصر، واستعان بجنود مرتزقة من اليونانيين والكاريين. لم يكن مجرد قائد طرد الآشوريين، بل أسس حكمًا مستقلًا بعد تراجع النفوذ الآشوري.",place:"سايس"},
{era:"العصر المتأخر",dynasty:"26",king:"نخاو الثاني",description:"اهتم بالتجارة والمشروعات المائية، وبدأ حفر قناة تربط النيل بالبحر الأحمر لم تكتمل في عهده وأكملها دارا الأول لاحقًا. وارتبط اسمه برحلة البحارة الفينيقيين حول إفريقيا وفق رواية هيرودوت.",place:"الدلتا"},
{era:"العصر المتأخر",dynasty:"26",king:"بسماتيك الثاني",description:"قاد حملة عسكرية إلى النوبة.",place:"النوبة"},
{era:"العصر المتأخر",dynasty:"26",king:"أبريس (وح إب رع)",description:"اهتم بالحملات الخارجية، وفقد العرش بعد اضطرابات وثورة عسكرية.",place:"سايس"},
{era:"العصر المتأخر",dynasty:"26",king:"أحمس الثاني (أمازيس)",description:"شهد عهده ازدهارًا اقتصاديًا وتجاريًا، وازدهرت العلاقات مع المدن اليونانية.",place:"سايس ونقراطيس"},
{era:"العصر المتأخر",dynasty:"26",king:"بسماتيك الثالث",description:"آخر ملوك الأسرة السادسة والعشرين، هُزم أمام الفرس بقيادة قمبيز الثاني في معركة بيلوزيوم عام 525 ق.م.",place:"بيلوزيوم"},
{era:"العصر المتأخر",dynasty:"27",king:"قمبيز الثاني",description:"احتل مصر عام 525 ق.م وبدأ الحكم الفارسي الأول.",place:"بيلوزيوم ومنف"},
{era:"العصر المتأخر",dynasty:"27",king:"دارا الأول",description:"اهتم بإدارة مصر، وأكمل مشروع القناة التي تربط النيل بالبحر الأحمر، وأقام منشآت دينية منها معبد هيبس.",place:"الواحات الخارجة والسويس"},
{era:"العصر المتأخر",dynasty:"27",king:"ملوك فرس آخرون",description:"شملت الأسرة السابعة والعشرون خشايارشا الأول، وأرتحششتا الأول الذي واصل الحكم، ثم خشايارشا الثاني (فترة قصيرة) ودارا الثاني في السنوات الأخيرة. وانتهى حكمها في مصر عام 404 ق.م.",place:"مصر"},
{era:"العصر المتأخر",dynasty:"28",king:"أميرتايوس",description:"الملك الوحيد في الأسرة الثامنة والعشرين، قاد حركة استقلال نجحت في إنهاء الحكم الفارسي الأول على مصر.",place:"سايس"},
{era:"العصر المتأخر",dynasty:"29",king:"نفريتس الأول",description:"مؤسس الأسرة التاسعة والعشرين، اهتم بتقوية الجيش وعقد التحالفات الخارجية.",place:"منديس"},
{era:"العصر المتأخر",dynasty:"29",king:"بسموتيس",description:"حكم لفترة قصيرة وسط صراعات على العرش.",place:"منديس"},
{era:"العصر المتأخر",dynasty:"29",king:"هاكور",description:"اهتم بالتحالفات العسكرية مع اليونانيين وبترميم المعابد.",place:"منديس والكرنك"},
{era:"العصر المتأخر",dynasty:"29",king:"نفريتس الثاني",description:"آخر ملوك الأسرة، حكم فترة قصيرة.",place:"منديس"},
{era:"العصر المتأخر",dynasty:"30",king:"نختنبو الأول",description:"مؤسس الأسرة الثلاثين، صد الهجوم الفارسي على مصر واهتم ببناء المعابد والمنشآت الدينية.",place:"سمنود"},
{era:"العصر المتأخر",dynasty:"30",king:"نخت حور حب (تيوس أو تاخوس)",description:"قاد حملة عسكرية ضد الفرس في بلاد الشام، لكنه فقد العرش بعد تمرد داخلي.",place:"بلاد الشام"},
{era:"العصر المتأخر",dynasty:"30",king:"نختنبو الثاني",description:"آخر ملوك مصر من الأسرات الفرعونية الوطنية، اهتم بالبناء الديني والفنون وحاول الدفاع عن مصر أمام الغزو الفارسي الثاني.",place:"سمنود وإدفو"},
{era:"الاحتلال الفارسي الثاني",dynasty:"31",king:"أرتحششتا الثالث",description:"أعاد الفرس احتلال مصر عام 343 ق.م في عهده، فبدأت الأسرة الحادية والثلاثون (الأسرة الفارسية الثانية). والأسرة 30 ليست آخر أسرة حكمت مصر؛ فقد تلتها الأسرة 31.",place:"مصر"},
{era:"الاحتلال الفارسي الثاني",dynasty:"31",king:"الإسكندر الأكبر",description:"دخل مصر عام 332 ق.م منهيًا الحكم الفارسي، ثم بدأت الدولة البطلمية بعد وفاته وتقسيم إمبراطوريته.",place:"منف والإسكندرية"}
];
const ERAS=[
{name:"العصر العتيق",period:"الأسرتان الأولى والثانية • حوالي 3000–2686 ق.م",desc:"توحيد القطرين وبدايات الدولة المركزية."},
{name:"الدولة القديمة",period:"الأسرات الثالثة إلى السادسة • حوالي 2686–2181 ق.م",desc:"عصر بناء الأهرامات وازدهار العمارة الملكية."},
{name:"الاضمحلال الأول",period:"الأسرات السابعة إلى العاشرة • حوالي 2181–2055 ق.م",desc:"انقسام سياسي وتنافس بين مراكز الحكم."},
{name:"الدولة الوسطى",period:"الأسرات الحادية عشرة والثانية عشرة • حوالي 2055–1650 ق.م",desc:"إعادة توحيد البلاد ونهضة الإدارة والاقتصاد."},
{name:"الاضمحلال الثاني",period:"الأسرات 13 إلى 17 (عصر الانتقال الثاني) • حوالي 1650–1550 ق.م",desc:"تعدد مراكز السلطة وصعود الهكسوس ثم حرب التحرير من طيبة."},
{name:"الدولة الحديثة",period:"الأسرات 18 إلى 20 • حوالي 1550–1069 ق.م",desc:"عصر الإمبراطورية: تحتمس الثالث وإخناتون ورمسيس الثاني."},
{name:"عصر الانتقال الثالث",period:"الأسرات 21 إلى 25 • حوالي 1069–664 ق.م",desc:"انقسام بين تانيس وطيبة، ثم الأسرة الليبية والحكم الكوشي."},
{name:"العصر المتأخر",period:"الأسرات 26 إلى 30 • 664–343 ق.م",desc:"النهضة الصاوية، والاحتلال الفارسي الأول، ثم آخر الأسرات الوطنية."},
{name:"الاحتلال الفارسي الثاني",period:"الأسرة 31 • 343–332 ق.م",desc:"عودة الفرس إلى مصر حتى دخول الإسكندر الأكبر."}
];
const eraGrid=document.getElementById("eraGrid"),timelineList=document.getElementById("timelineList"),searchInput=document.getElementById("searchInput"),eraFilter=document.getElementById("eraFilter"),dynastyFilter=document.getElementById("dynastyFilter"),resultCount=document.getElementById("resultCount");
document.getElementById("kingCount").textContent=HISTORY.length;
document.getElementById("eraCount").textContent=ERAS.length;
const unique=values=>[...new Set(values)];
function buildEraCards(){
 eraGrid.innerHTML=ERAS.map((era,i)=>`<button class="era-card" data-era="${era.name}"><span class="era-no">ERA ${String(i+1).padStart(2,"0")}</span><h3>${era.name}</h3><p>${era.period}</p><small>${HISTORY.filter(x=>x.era===era.name).length} مدخلًا تاريخيًا ←</small></button>`).join("");
 eraGrid.querySelectorAll(".era-card").forEach(card=>card.addEventListener("click",()=>{eraFilter.value=card.dataset.era;
renderTimeline();
document.getElementById("timeline").scrollIntoView({behavior:"smooth"});eraGrid.querySelectorAll(".era-card").forEach(c=>c.classList.toggle("selected",c===card));}));
}
function buildFilters(){ERAS.forEach(e=>eraFilter.add(new Option(e.name,e.name)));unique(HISTORY.map(x=>x.dynasty)).sort((a,b)=>Number(a.split("–")[0])-Number(b.split("–")[0])).forEach(d=>dynastyFilter.add(new Option("الأسرة "+d,d)));}
function renderTimeline(){
 const q=searchInput.value.trim().toLowerCase(),era=eraFilter.value,dynasty=dynastyFilter.value;
 const filtered=HISTORY.filter(x=>(!era||x.era===era)&&(!dynasty||x.dynasty===dynasty)&&(`${x.king} ${x.description} ${x.place} ${x.dynasty}`.toLowerCase().includes(q)));
 resultCount.textContent=`عرض ${filtered.length} من ${HISTORY.length} مدخلًا`;
 if(!filtered.length){timelineList.innerHTML='<div class="empty-state">لا توجد نتائج مطابقة. جرّب تغيير كلمات البحث أو الفلاتر.</div>';return;}
 timelineList.innerHTML=filtered.map(item=>`<button class="king-card" data-king="${HISTORY.indexOf(item)}"><span class="king-index">${String(HISTORY.indexOf(item)+1).padStart(2,"0")}</span><span class="king-info"><h3>${item.king}</h3><span class="king-meta">${item.era} • الأسرة ${item.dynasty}</span><p>${item.description}</p><span class="king-place">⌖ ${item.place}</span></span></button>`).join("");
 timelineList.querySelectorAll(".king-card").forEach(card=>card.addEventListener("click",()=>openKing(Number(card.dataset.king))));
}
function openKing(i){const x=HISTORY[i];
document.getElementById("modalEra").textContent=x.era;
document.getElementById("modalKing").textContent=x.king;
document.getElementById("modalMeta").textContent="الأسرة "+x.dynasty;
document.getElementById("modalDescription").textContent=x.description;
document.getElementById("modalPlace").textContent=x.place;
document.getElementById("detailModal").hidden=false;}
function closeModal(){document.getElementById("detailModal").hidden=true;}
document.getElementById("modalClose").addEventListener("click",closeModal);
document.getElementById("detailModal").addEventListener("click",e=>{if(e.target.id==="detailModal")closeModal();});
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeModal();});
[searchInput,eraFilter,dynastyFilter].forEach(el=>el.addEventListener("input",renderTimeline));
document.getElementById("resetFilters").addEventListener("click",()=>{searchInput.value="";eraFilter.value="";dynastyFilter.value="";eraGrid.querySelectorAll(".era-card").forEach(c=>c.classList.remove("selected"));
renderTimeline();});
document.getElementById("menuBtn").addEventListener("click",()=>document.getElementById("nav").classList.toggle("open"));
document.querySelectorAll("#nav a").forEach(a=>a.addEventListener("click",()=>document.getElementById("nav").classList.remove("open")));
const quiz=[
{q:"أي ملك ارتبط بالهرم المدرج في سقارة؟",a:["خوفو","زوسر","خفرع","سنفرو"],c:1,w:"زوسر هو صاحب المجموعة الجنائزية والهرم المدرج في سقارة."},
{q:"أين يقع الهرم الأكبر المنسوب إلى خوفو؟",a:["الجيزة","دهشور","ميدوم","أبيدوس"],c:0,w:"يقع الهرم الأكبر ضمن مجموعة أهرامات الجيزة."},
{q:"من الملك الذي أعاد توحيد مصر ومهّد للدولة الوسطى؟",a:["أبوبي","منتوحتب الثاني","بيبي الثاني","جدف رع"],c:1,w:"ارتبط منتوحتب الثاني بإعادة توحيد البلاد من طيبة."},
{q:"ما الموقع الذي ارتبط بعاصمة الهكسوس أواريس؟",a:["سقارة","اللشت","تل الضبعة","الكرنك"],c:2,w:"تقع أواريس في منطقة تل الضبعة بشرق الدلتا."},
{q:"أي ملك ارتبط بمعبد الشمس في أبو غراب؟",a:["ني أوسر رع","خفرع","نعرمر","سنوسرت الثالث"],c:0,w:"شيّد ني أوسر رع معبدًا بارزًا للشمس في أبو غراب."},
{q:"من يُنسب إليه توحيد مصر في بداية الأسرة الأولى؟",a:["نعرمر","خوفو","أمنمحات الأول","أحمس الثاني"],c:0,w:"يرتبط نعرمر تقليديًا بتوحيد القطرين وبدايات الأسرة الأولى."},
{q:"من هو المهندس المرتبط بالمجموعة الجنائزية للملك زوسر؟",a:["إمحوتب","سنموت","حِميونو","إينيني"],c:0,w:"يرتبط إمحوتب بتصميم المجموعة الجنائزية والهرم المدرج لزوسر."},
{q:"أي ملك بنى الهرم الأحمر والهرم المنحني؟",a:["خفرع","سنفرو","منكاورع","ونيس"],c:1,w:"ارتبطت مشروعات سنفرو الهرمية بميدوم ودهشور."},
{q:"ما اسم العاصمة القديمة التي ارتبطت بمركز الحكم في شمال مصر؟",a:["طيبة","منف","أسوان","إلفنتين"],c:1,w:"كانت منف مركزًا سياسيًا مهمًا في فترات مبكرة من التاريخ المصري."},
{q:"إلى أي أسرة ينتمي الملك خوفو؟",a:["الثالثة","الرابعة","الخامسة","السادسة"],c:1,w:"خوفو أحد ملوك الأسرة الرابعة في الدولة القديمة."},
{q:"أي ملك ارتبط بتعزيز السيطرة المصرية في النوبة وبناء حصون عند سمنة؟",a:["سنوسرت الثالث","زوسر","خيان","تتي"],c:0,w:"ارتبط سنوسرت الثالث بالتحصينات والسيطرة على مناطق النوبة."},
{q:"ما النصوص الدينية التي نُقشت لأول مرة في هرم الملك ونيس؟",a:["نصوص التوابيت","متون الأهرام","كتاب الموتى","نصوص الأبواب"],c:1,w:"يُعد هرم ونيس بسقارة أقدم هرم عُثر فيه على متون الأهرام."},
{q:"ما المنطقة التي ارتبطت بمعبد الكرنك؟",a:["طيبة","منف","أواريس","دهشور"],c:0,w:"يقع مجمع معابد الكرنك في طيبة، بالقرب من الأقصر الحالية."},
{q:"من مؤسس الأسرة الثانية عشرة وفق التسلسل الشائع؟",a:["سنوسرت الأول","أمنمحات الأول","منتوحتب الثاني","أمنمحات الثالث"],c:1,w:"أمنمحات الأول مؤسس الأسرة الثانية عشرة ونقل مركز الحكم إلى إتج تاوي."},
{q:"ما اسم الملكة التي حكمت في أواخر الأسرة الثانية عشرة؟",a:["حتشبسوت","نفرتيتي","سبك نفرو","تي"],c:2,w:"سبك نفرو حكمت في نهاية الأسرة الثانية عشرة."},
{q:"أي ملك انتصر في معركة مجدو ووسّع الإمبراطورية المصرية؟",a:["تحتمس الثالث","رمسيس الثاني","حور محب","سيتي الأول"],c:0,w:"يُعد تحتمس الثالث من أعظم القادة العسكريين المصريين وانتصر في معركة مجدو."},
{q:"أي ملك ارتبطت به معاهدة السلام المصرية الحيثية بعد معركة قادش؟",a:["مرنبتاح","رمسيس الثالث","رمسيس الثاني","سيتي الثاني"],c:2,w:"ارتبطت المعاهدة بعهد رمسيس الثاني، وهي من أقدم معاهدات السلام الدولية الموثقة."},
{q:"من آخر ملوك الأسرة الخامسة والعشرين الكوشية في مصر؟",a:["طهارقا","شباكا","تانتاماني","بعنخي"],c:2,w:"خلف تانتاماني طهارقا، فهو آخر ملوك الأسرة في مصر."},
{q:"في أي معركة هُزم بسماتيك الثالث أمام الفرس عام 525 ق.م؟",a:["قادش","بيلوزيوم","مجدو","أكتيوم"],c:1,w:"هُزم بسماتيك الثالث أمام قمبيز الثاني في معركة بيلوزيوم."},
{q:"من آخر ملوك مصر من الأسرات الفرعونية الوطنية؟",a:["نفريتس الثاني","نخاو الثاني","نختنبو الثاني","أميرتايوس"],c:2,w:"نختنبو الثاني آخر ملوك الأسرة الثلاثين، وبعدها عاد الفرس عام 343 ق.م."}
];
let quizIndex=0,score=0,answered=false;
document.getElementById("questionCount").textContent=quiz.length;
document.getElementById("questionNumber").textContent=`السؤال 1 من ${quiz.length}`;
function loadQuestion(){
 const item=quiz[quizIndex];answered=false;
 document.getElementById("questionNumber").textContent=`السؤال ${quizIndex+1} من ${quiz.length}`;
 document.getElementById("liveScore").textContent=`الدرجة: ${score}`;
 document.getElementById("progressBar").style.width=`${quizIndex/quiz.length*100}%`;
 document.getElementById("quizQuestion").textContent=item.q;
 document.getElementById("quizFeedback").textContent="";
 document.getElementById("nextQuestion").hidden=true;
 document.getElementById("quizOptions").innerHTML=item.a.map((v,i)=>`<button data-option="${i}">${v}</button>`).join("");
 document.querySelectorAll("#quizOptions button").forEach(btn=>btn.addEventListener("click",()=>chooseAnswer(Number(btn.dataset.option))));
}
function chooseAnswer(choice){
 if(answered)return;answered=true;
const item=quiz[quizIndex],correct=choice===item.c;
 if(correct)score++;
 document.querySelectorAll("#quizOptions button").forEach((b,i)=>{b.disabled=true;
if(i===item.c)b.classList.add("correct");
if(i===choice&&!correct)b.classList.add("wrong");});
 document.getElementById("liveScore").textContent=`الدرجة: ${score}`;
 document.getElementById("quizFeedback").textContent=(correct?"إجابة صحيحة! ":"إجابة غير صحيحة. ")+item.w;
 const next=document.getElementById("nextQuestion");next.hidden=false;next.textContent=quizIndex===quiz.length-1?"عرض النتيجة ←":"السؤال التالي ←";
 document.getElementById("progressBar").style.width=`${(quizIndex+1)/quiz.length*100}%`;
}
function finishQuiz(){
 document.getElementById("quizQuestion").hidden=true;
document.getElementById("quizOptions").hidden=true;
document.getElementById("quizFeedback").hidden=true;
document.getElementById("nextQuestion").hidden=true;
 const result=document.getElementById("quizResult");result.classList.add("show");
 document.getElementById("finalScore").textContent=`${score} / ${quiz.length}`;
 const pct=score/quiz.length;
 document.getElementById("scoreMessage").textContent=pct>=.9?"ممتاز! لديك معرفة قوية بتاريخ مصر القديمة.":pct>=.7?"أداء جيد جدًا! أنت تعرف الكثير، واصل التعلم.":pct>=.5?"نتيجة جيدة. راجع المعلومات وحاول مرة أخرى لتحسين درجتك.":"لا بأس! هذه فرصة للتعلم. راجع قسم الملوك ثم أعد الاختبار.";
}
document.getElementById("nextQuestion").addEventListener("click",()=>{if(quizIndex<quiz.length-1){quizIndex++;
loadQuestion();}else finishQuiz();});
document.getElementById("restartQuiz").addEventListener("click",()=>{quizIndex=0;score=0;
document.getElementById("quizQuestion").hidden=false;
document.getElementById("quizOptions").hidden=false;
document.getElementById("quizFeedback").hidden=false;
document.getElementById("quizResult").classList.remove("show");
loadQuestion();});
buildEraCards();
buildFilters();
renderTimeline();
loadQuestion();
  </script>
 </body>
</html>
