<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, viewport-fit=cover">
<title>MATRIXA — ماشین‌حساب ماتریس</title>
<meta name="theme-color" content="#0B0F14">
<meta name="description" content="Professional matrix calculator / ماشین‌حساب حرفه‌ای ماتریس">
<link rel="manifest" href="manifest.json">
<link rel="icon" href="icons/icon-192.png">
<link rel="apple-touch-icon" href="icons/icon-180.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="mobile-web-app-capable" content="yes">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0B0F14;
    --panel:#121821;
    --panel-alt:#161E29;
    --cell:#0F151D;
    --border:#243140;
    --border-soft:#1B2530;
    --accent:#5EEAD4;
    --accent-dim:#2E6E64;
    --accent-2:#F2A65A;
    --danger:#F2716B;
    --danger-bg:#2A1416;
    --text:#E7EDF2;
    --text-muted:#8CA0B3;
    --text-faint:#5A6C7C;
    --radius:10px;
    --sat:env(safe-area-inset-top);
    --sab:env(safe-area-inset-bottom);
  }
  *{box-sizing:border-box; -webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0; overscroll-behavior:none;}
  body{
    background:
      linear-gradient(var(--border-soft) 1px, transparent 1px) 0 0/40px 40px,
      linear-gradient(90deg, var(--border-soft) 1px, transparent 1px) 0 0/40px 40px,
      var(--bg);
    color:var(--text);
    font-family:'Vazirmatn', sans-serif;
    min-height:100vh;
    padding:calc(20px + var(--sat)) 14px calc(90px + var(--sab));
  }
  body::before{
    content:"";
    position:fixed; inset:0;
    background: radial-gradient(ellipse at top, rgba(94,234,212,0.05), transparent 55%);
    pointer-events:none;
  }
  .app{ max-width:760px; margin:0 auto; position:relative; }
  header{ text-align:center; margin-bottom:18px; padding-top:6px; position:relative; }
  .langSwitch{
    position:absolute; top:0; inset-inline-end:0;
    display:flex; background:var(--panel); border:1px solid var(--border); border-radius:8px; overflow:hidden;
  }
  .langSwitch button{
    background:transparent; border:none; color:var(--text-muted);
    font-family:'JetBrains Mono', monospace; font-size:12px; font-weight:700;
    padding:7px 12px; cursor:pointer;
  }
  .langSwitch button.active{ background:var(--accent-dim); color:var(--accent); }
  .eyebrow{
    font-family:'JetBrains Mono', monospace; font-size:11px; letter-spacing:2px;
    color:var(--accent); text-transform:uppercase; margin-bottom:10px; opacity:0.85;
  }
  h1{ font-size:24px; font-weight:800; margin:0 0 6px; letter-spacing:-0.3px; }
  header p{ color:var(--text-muted); font-size:13px; margin:0; line-height:1.7; padding:0 8px; }

  .tabs{ display:flex; gap:8px; background:var(--panel); border:1px solid var(--border); border-radius:12px; padding:5px; margin-bottom:16px; }
  .tab-btn{ flex:1; background:transparent; border:none; color:var(--text-muted); font-family:inherit; font-size:14px; font-weight:600; padding:12px 8px; border-radius:8px; cursor:pointer; transition:all .15s ease; }
  .tab-btn.active{ background:var(--accent-dim); color:var(--accent); }
  .tab-panel{ display:none; } .tab-panel.active{ display:block; }

  .card{ background:var(--panel); border:1px solid var(--border); border-radius:var(--radius); padding:16px; margin-bottom:14px; }
  .card-title{ font-size:13px; font-weight:700; color:var(--text-muted); margin:0 0 12px; display:flex; align-items:center; gap:8px; }
  .card-title .dot{ width:6px;height:6px;border-radius:50%; background:var(--accent); display:inline-block; }

  .op-grid{ display:flex; flex-wrap:wrap; gap:8px; }
  .op-btn{ font-family:'JetBrains Mono', monospace; background:var(--cell); border:1px solid var(--border); color:var(--text); padding:10px 14px; border-radius:8px; font-size:15px; font-weight:600; cursor:pointer; transition:all .15s ease; min-width:56px; }
  .op-btn span.label{ display:block; font-family:'Vazirmatn', sans-serif; font-size:10px; font-weight:500; color:var(--text-faint); margin-top:3px; }
  .op-btn:active{ transform:scale(0.97); }
  .op-btn.active{ background:var(--accent-dim); border-color:var(--accent); color:var(--accent); }
  .op-btn.active span.label{ color:var(--accent); opacity:0.8; }

  .unary-toggle, .scalar-row{ margin-top:14px; display:flex; align-items:center; gap:12px; flex-wrap:wrap; }
  .unary-toggle .lbl, .scalar-row .lbl{ font-size:13px; color:var(--text-muted); font-weight:600; }
  .seg{ display:flex; background:var(--cell); border:1px solid var(--border); border-radius:8px; overflow:hidden; }
  .seg button{ background:transparent; border:none; color:var(--text-muted); padding:9px 16px; font-family:'JetBrains Mono',monospace; font-size:13px; cursor:pointer; }
  .seg button.active{ background:var(--accent-dim); color:var(--accent); }
  .scalar-input{ width:110px; background:var(--cell); border:1px solid var(--border); color:var(--text); font-family:'JetBrains Mono', monospace; font-size:15px; text-align:center; padding:9px 10px; border-radius:8px; }
  .scalar-input:focus{ outline:2px solid var(--accent); outline-offset:1px; }

  .matrices-row{ display:flex; gap:14px; flex-wrap:wrap; }
  .matrix-panel{ flex:1 1 260px; background:var(--panel); border:1px solid var(--border); border-radius:var(--radius); padding:16px; }
  .matrix-panel.hidden{ display:none; }
  .panel-head{ display:flex; justify-content:space-between; align-items:center; margin-bottom:12px; }
  .panel-head .name{ font-family:'JetBrains Mono', monospace; font-weight:700; font-size:15px; color:var(--accent); }
  .dim-hint{ font-size:11px; color:var(--text-faint); font-family:'JetBrains Mono', monospace; }
  .size-controls{ display:flex; gap:14px; margin-bottom:14px; flex-wrap:wrap; }
  .stepper-group{ display:flex; align-items:center; gap:6px; }
  .stepper-group .lbl{ font-size:12px; color:var(--text-muted); margin-inline-start:2px; }
  .stepper{ display:flex; align-items:center; background:var(--cell); border:1px solid var(--border); border-radius:8px; }
  .stepper button{ width:32px; height:32px; background:transparent; border:none; color:var(--accent); font-size:16px; cursor:pointer; font-family:'JetBrains Mono',monospace; }
  .stepper .val{ width:26px; text-align:center; font-family:'JetBrains Mono',monospace; font-size:14px; }

  .bracket-row{ display:flex; align-items:stretch; gap:0; overflow-x:auto; padding-bottom:4px; direction:ltr; }
  .bracket{ flex:0 0 10px; width:10px; border-top:3px solid var(--accent); border-bottom:3px solid var(--accent); margin-top:2px; margin-bottom:2px; }
  .bracket.left{ border-left:3px solid var(--accent); border-radius:2px 0 0 2px; }
  .bracket.right{ border-right:3px solid var(--accent); border-radius:0 2px 2px 0; }
  .grid-wrap{ padding:6px 8px; }
  .cell-grid{ display:grid; gap:6px; direction:ltr; }
  .cell-grid input{ width:54px; height:42px; background:var(--cell); border:1px solid var(--border); border-radius:6px; color:var(--text); text-align:center; font-family:'JetBrains Mono', monospace; font-size:14px; direction:ltr; }
  .cell-grid input:focus{ outline:2px solid var(--accent); outline-offset:1px; border-color:var(--accent); }
  .cell-grid input.err{ border-color:var(--danger); }

  .compute-row{ display:flex; gap:10px; margin-top:4px; flex-wrap:wrap; }
  .btn-primary{ background:var(--accent); color:#062420; border:none; font-family:inherit; font-weight:700; font-size:14px; padding:13px 24px; border-radius:8px; cursor:pointer; transition:filter .15s; }
  .btn-primary:active{ transform:scale(0.98); }
  .btn-primary:disabled{ opacity:0.5; cursor:default; }
  .btn-ghost{ background:transparent; color:var(--text-muted); border:1px solid var(--border); font-family:inherit; font-size:13px; padding:13px 18px; border-radius:8px; cursor:pointer; }
  .hint-line{ font-size:12px; color:var(--text-faint); margin-top:10px; line-height:1.6; }
  .hint-line.ok{ color:var(--accent); } .hint-line.bad{ color:var(--danger); }

  .steps-card{ background:var(--panel-alt); border:1px solid var(--border); border-inline-start:3px solid var(--accent-2); border-radius:var(--radius); padding:16px 18px; margin-bottom:12px; }
  .steps-title{ font-size:12px; color:var(--accent-2); font-weight:700; margin-bottom:10px; display:flex; align-items:center; gap:6px; }
  .formula-box{ background:var(--cell); border:1px solid var(--border); border-radius:8px; padding:10px 14px; margin-bottom:12px; font-family:'JetBrains Mono', monospace; font-size:13px; color:var(--accent); direction:ltr; text-align:left; overflow-x:auto; white-space:nowrap; }
  .step-list{ display:flex; flex-direction:column; gap:8px; max-height:360px; overflow-y:auto; padding-inline-start:2px; }
  .step-item{ display:flex; flex-direction:column; gap:3px; padding:8px 10px; background:var(--cell); border-radius:7px; border:1px solid var(--border-soft); }
  .step-label{ font-size:11px; color:var(--text-muted); font-weight:600; }
  .step-formula{ font-family:'JetBrains Mono', monospace; font-size:13px; color:var(--text); direction:ltr; text-align:left; overflow-x:auto; white-space:nowrap; }
  .steps-note{ font-size:12px; color:var(--text-faint); margin-top:10px; line-height:1.7; }
  .steps-final{ margin-top:10px; padding-top:10px; border-top:1px dashed var(--border); font-family:'JetBrains Mono', monospace; font-size:14px; color:var(--accent-2); direction:ltr; text-align:left; overflow-x:auto; white-space:nowrap; }
  .steps-toggle{ display:flex; align-items:center; gap:8px; font-size:13px; color:var(--text-muted); cursor:pointer; user-select:none; padding:12px 4px; }
  .steps-toggle input{ accent-color: var(--accent); width:18px; height:18px; cursor:pointer; }

  #resultArea{ margin-top:16px; }
  .result-card{ background:var(--panel-alt); border:1px solid var(--accent-dim); border-radius:var(--radius); padding:18px; }
  .result-card.error{ border-color:var(--danger); background:var(--danger-bg); }
  .result-title{ font-size:12px; color:var(--text-muted); margin-bottom:12px; font-weight:600; }
  .result-error-text{ color:var(--danger); font-size:14px; line-height:1.8; }
  .result-cell{ display:flex; flex-direction:column; align-items:center; justify-content:center; background:var(--cell); border:1px solid var(--border); border-radius:6px; padding:8px 4px; min-height:44px; direction:ltr; }
  .result-cell .frac{ font-family:'JetBrains Mono', monospace; font-size:14px; color:var(--text); }
  .result-cell .dec{ font-family:'JetBrains Mono', monospace; font-size:10px; color:var(--text-faint); margin-top:2px; }
  .scalar-result{ font-family:'JetBrains Mono', monospace; font-size:34px; font-weight:700; color:var(--accent); text-align:center; padding:10px 0; direction:ltr; }
  .scalar-result .dec{ font-size:14px; color:var(--text-faint); margin-top:4px; }

  .upload-drop{ border:2px dashed var(--border); border-radius:12px; padding:34px 16px; text-align:center; cursor:pointer; transition:border-color .15s; }
  .upload-drop.drag{ border-color:var(--accent); }
  .upload-drop .icon{ font-size:30px; margin-bottom:10px; }
  .upload-drop .t1{ font-size:14px; font-weight:600; }
  .upload-drop .t2{ font-size:12px; color:var(--text-faint); margin-top:4px; }
  #previewWrap{ margin-top:14px; text-align:center; }
  #previewImg{ max-width:100%; max-height:280px; border-radius:8px; border:1px solid var(--border); }
  .banner{ background:var(--accent-dim); color:var(--accent); border-radius:8px; padding:10px 14px; font-size:13px; margin-bottom:14px; display:flex; align-items:center; gap:8px; }
  .spinner{ width:14px; height:14px; border:2px solid var(--text-faint); border-top-color:var(--accent); border-radius:50%; display:inline-block; animation:spin .7s linear infinite; }
  @keyframes spin{ to{ transform:rotate(360deg); } }

  .installBar{ position:fixed; left:0; right:0; bottom:0; z-index:50; background:var(--panel); border-top:1px solid var(--border); padding:10px 14px calc(10px + var(--sab)); display:none; align-items:center; justify-content:space-between; gap:10px; }
  .installBar.show{ display:flex; }
  .installBar span{ font-size:13px; color:var(--text-muted); }
  .installBar button{ background:var(--accent); color:#062420; border:none; font-weight:700; font-size:13px; padding:9px 16px; border-radius:8px; }

  @media (max-width:520px){ .matrices-row{ flex-direction:column; } h1{ font-size:21px; } }
</style>
</head>
<body>
<div class="app">
  <header>
    <div class="langSwitch" id="langSwitch">
      <button data-lang="fa" class="active">فا</button>
      <button data-lang="en">EN</button>
    </div>
    <div class="eyebrow" id="t-eyebrow"></div>
    <h1 id="t-h1"></h1>
    <p id="t-desc"></p>
  </header>

  <div class="tabs">
    <button class="tab-btn active" data-tab="manual" id="t-tabManual"></button>
    <button class="tab-btn" data-tab="image" id="t-tabImage"></button>
  </div>

  <section class="tab-panel active" id="tab-manual">
    <div id="extractBanner"></div>

    <div class="card">
      <div class="card-title"><span class="dot"></span><span id="t-opTitle"></span></div>
      <div class="op-grid" id="opGrid"></div>

      <div class="unary-toggle" id="unaryToggleRow" style="display:none;">
        <span class="lbl" id="t-applyTo"></span>
        <div class="seg" id="unarySeg">
          <button data-target="A" class="active">A</button>
          <button data-target="B">B</button>
        </div>
      </div>

      <div class="scalar-row" id="scalarRow" style="display:none;">
        <span class="lbl" id="t-scalarLabel"></span>
        <input type="text" class="scalar-input" id="scalarInput" value="2" inputmode="text">
      </div>
    </div>

    <div class="matrices-row">
      <div class="matrix-panel" id="panelA"></div>
      <div class="matrix-panel" id="panelB"></div>
    </div>

    <div class="compute-row">
      <button class="btn-primary" id="computeBtn"></button>
      <button class="btn-ghost" id="clearBtn"></button>
      <label class="steps-toggle">
        <input type="checkbox" id="showStepsToggle" checked>
        <span id="t-stepsToggle"></span>
      </label>
    </div>

    <div id="resultArea"></div>
  </section>

  <section class="tab-panel" id="tab-image">
    <div class="card">
      <div class="card-title"><span class="dot"></span><span id="t-uploadTitle"></span></div>
      <div class="upload-drop" id="dropZone">
        <div class="icon">📷</div>
        <div class="t1" id="t-dropT1"></div>
        <div class="t2" id="t-dropT2"></div>
      </div>
      <input type="file" id="fileInput" accept="image/*" style="display:none;">
      <div id="previewWrap" style="display:none;"><img id="previewImg"></div>
      <div class="compute-row" style="margin-top:14px;">
        <button class="btn-primary" id="extractBtn" disabled></button>
      </div>
      <div id="extractStatus" class="hint-line"></div>
    </div>
  </section>
</div>

<div class="installBar" id="installBar">
  <span id="t-installHint"></span>
  <button id="installBtn"></button>
</div>

<script>
/* ============== i18n ============== */
const I18N = {
  fa: {
    eyebrow: 'LINEAR ALGEBRA · دقیق و بدون خطای گرد شدن',
    h1: 'ماشین‌حساب ماتریس',
    desc: 'جمع، تفریق، ضرب، ترانهاده، معکوس و دترمینان — برای هر ابعادی. با ورود دستی یا آپلود عکس.',
    tabManual: 'ورود دستی', tabImage: 'آپلود عکس',
    opTitle: 'عملگر', applyTo: 'اعمال روی:', scalarLabel: 'ضریب k =',
    ops: { add:'جمع', subtract:'تفریق', multiply:'ضرب', transpose:'ترانهاده', inverse:'معکوس', determinant:'دترمینان', scalar:'ضرب عدد' },
    matrix:'ماتریس', row:'سطر', col:'ستون',
    computeBtn:'محاسبه', clearBtn:'پاک کردن مقادیر', stepsToggle:'نمایش مراحل حل و فرمول',
    uploadTitle:'آپلود عکس ماتریس', dropT1:'عکس را اینجا بکشید یا برای انتخاب کلیک کنید',
    dropT2:'می‌تواند شامل یک یا دو ماتریس و علامت عملگر (+ − × معکوس ترانهاده) باشد',
    extractBtn:'استخراج ماتریس از عکس', analyzing:'در حال تحلیل عکس...',
    selectImageErr:'لطفاً یک فایل تصویری انتخاب کنید.',
    resultWord:'نتیجه', errorTitle:'خطا', stepsPrefix:'📐 مراحل حل — ',
    installHint:'برنامه رو روی گوشی نصب کن', installBtn:'نصب برنامه',
    banner:'✓ ماتریس(ها) از عکس استخراج شد{op}. مقادیر را بررسی و در صورت نیاز اصلاح کنید، سپس «محاسبه» را بزنید.',
    bannerNoOp:' — لطفاً عملگر را از لیست بالا انتخاب کنید',
    extractFail:'استخراج اطلاعات از عکس ناموفق بود.',
    noTextResp:'پاسخی از سرویس تشخیص دریافت نشد.',
    parseFail:'پردازش پاسخ استخراج‌شده با خطا مواجه شد. لطفاً دوباره تلاش کنید یا مقادیر را دستی وارد کنید.',
    noMatrixFound:'نتوانستم ماتریسی را در عکس تشخیص دهم. لطفاً عکس واضح‌تری امتحان کنید یا مقادیر را دستی وارد کنید.',
    // math errors
    errDivZero:'تقسیم بر صفر', errInvalidNum:'عدد نامعتبر', errInvalidFrac:'کسر نامعتبر',
    errEmptyCell:(r,c)=>`خانه‌ی خالی در سطر ${r}، ستون ${c}`,
    errInvalidCell:(r,c,v)=>`مقدار نامعتبر در سطر ${r}، ستون ${c}: «${v}»`,
    errAddDim:(ar,ac,br,bc)=>`برای جمع، ابعاد دو ماتریس باید یکسان باشد (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errSubDim:(ar,ac,br,bc)=>`برای تفریق، ابعاد دو ماتریس باید یکسان باشد (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errMulDim:(ar,ac,br,bc)=>`برای ضرب A×B، تعداد ستون‌های A باید برابر تعداد سطرهای B باشد (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errDetSquare:(r,c)=>`دترمینان فقط برای ماتریس مربعی تعریف می‌شود (ابعاد فعلی: ${r}×${c})`,
    errDetTooBig:(n)=>`محاسبه دترمینان با بسط لاپلاس برای ماتریس‌های بزرگ‌تر از ${n}×${n} در این ابزار پشتیبانی نمی‌شود.`,
    errInvSquare:(r,c)=>`معکوس فقط برای ماتریس مربعی تعریف می‌شود (ابعاد فعلی: ${r}×${c})`,
    errSingular1:'این ماتریس معکوس‌پذیر نیست (دترمینان آن صفر است)',
    errSingularN:'این ماتریس وارون‌پذیر نیست؛ در حین انجام اعمال سطری مقدماتی یک سطر از سمت چپ ماتریس افزوده کاملاً صفر شد (دترمینان صفر است).',
    errUnknown:'خطای ناشناخته', errFileRead:'خواندن فایل ناموفق بود',
    // steps
    cell:(i,j)=>`خانه (${i}, ${j})`,
    addSubNote:(rows,cols)=>`ماتریس نتیجه ${rows}×${cols} خانه دارد؛ هر خانه مستقیماً از فرمول بالا به دست می‌آید.`,
    mulCellLabel:(i,j)=>`خانه (${i}, ${j}) = سطر ${i} از A · ستون ${j} از B`,
    mulNote:(ar,bc)=>`ماتریس نتیجه ${ar}×${bc} خانه دارد؛ هر خانه حاصل‌جمع ضرب سطر متناظر در A در ستون متناظر در B است.`,
    tCellLabel:(j,i)=>`خانه (${j}, ${i}) از نتیجه`,
    tNoteBig:'سطرها و ستون‌ها با هم جابه‌جا می‌شوند.', tNoteSmall:'سطر i از A، ستون i از نتیجه می‌شود.',
    scalarNote:'هر خانه در ضریب k ضرب می‌شود.',
    subVals:'جایگذاری مقادیر', det2Formula:'(فرمول مستقیم ماتریس ۲×۲)',
    termLabel:(j,sign)=>`جمله ${j} — حذف سطر ۱ و ستون ${j} ، علامت (−1)^(1+${j}) = ${sign}`,
    laplaceNote:'(بسط لاپلاس روی سطر اول)',
    invStep1:'گام ۱ — دترمینان', invStep2:'گام ۲ — ماتریس الحاقی (adj)', invStep3:'گام ۳ — تقسیم بر دترمینان',
    inv2Note:'(فرمول مستقیم ماتریس ۲×۲)', invOf:'معکوس',
    augInit:'ماتریس افزوده اولیه',
    swapRows:(a,b)=>`جابه‌جایی سطرها: R${a} ↔ R${b}`,
    normPivot:(r,f)=>`نرمال‌سازی پیوت: R${r} → R${r} ÷ (${f})`,
    elimRow:(r,f,p)=>`حذف درایه ستون پیوت: R${r} → R${r} − (${f})×R${p}`,
    invRRNote:(label)=>`وقتی سمت چپ ماتریس افزوده به ماتریس همانی I تبدیل شد، سمت راست همان ${label}⁻¹ است.`,
    resultCardTitle:(t,r,c)=>`${t} — نتیجه (${r}×${c})`,
  },
  en: {
    eyebrow: 'LINEAR ALGEBRA · exact, no rounding errors',
    h1: 'Matrix Calculator',
    desc: 'Add, subtract, multiply, transpose, invert and find determinants — any size. Manual entry or photo upload.',
    tabManual: 'Manual entry', tabImage: 'Upload photo',
    opTitle: 'Operator', applyTo: 'Apply to:', scalarLabel: 'Scalar k =',
    ops: { add:'Add', subtract:'Subtract', multiply:'Multiply', transpose:'Transpose', inverse:'Inverse', determinant:'Determinant', scalar:'Scalar ×' },
    matrix:'Matrix', row:'Row', col:'Column',
    computeBtn:'Calculate', clearBtn:'Clear values', stepsToggle:'Show solution steps',
    uploadTitle:'Upload a matrix photo', dropT1:'Drag a photo here or tap to choose',
    dropT2:'Can include one or two matrices and an operator sign (+ − × inverse transpose)',
    extractBtn:'Extract matrix from photo', analyzing:'Analyzing photo...',
    selectImageErr:'Please choose an image file.',
    resultWord:'Result', errorTitle:'Error', stepsPrefix:'📐 Solution steps — ',
    installHint:'Install this app on your phone', installBtn:'Install app',
    banner:'✓ Matrix/matrices extracted from photo{op}. Review the values and correct if needed, then tap "Calculate".',
    bannerNoOp:' — please choose an operator from the list above',
    extractFail:'Could not extract data from the photo.',
    noTextResp:'No response received from the recognition service.',
    parseFail:'Failed to process the extracted response. Please try again or enter values manually.',
    noMatrixFound:'Could not detect a matrix in the photo. Try a clearer photo or enter values manually.',
    errDivZero:'Division by zero', errInvalidNum:'Invalid number', errInvalidFrac:'Invalid fraction',
    errEmptyCell:(r,c)=>`Empty cell at row ${r}, column ${c}`,
    errInvalidCell:(r,c,v)=>`Invalid value at row ${r}, column ${c}: "${v}"`,
    errAddDim:(ar,ac,br,bc)=>`For addition, both matrices must have the same dimensions (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errSubDim:(ar,ac,br,bc)=>`For subtraction, both matrices must have the same dimensions (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errMulDim:(ar,ac,br,bc)=>`For A×B, the number of columns of A must equal the number of rows of B (A: ${ar}×${ac}, B: ${br}×${bc})`,
    errDetSquare:(r,c)=>`The determinant is only defined for square matrices (current size: ${r}×${c})`,
    errDetTooBig:(n)=>`Determinant via Laplace expansion is not supported for matrices larger than ${n}×${n} in this tool.`,
    errInvSquare:(r,c)=>`The inverse is only defined for square matrices (current size: ${r}×${c})`,
    errSingular1:'This matrix is not invertible (its determinant is zero)',
    errSingularN:'This matrix is not invertible; during elementary row reduction, a row of the augmented matrix became entirely zero (determinant is zero).',
    errUnknown:'Unknown error', errFileRead:'Failed to read the file',
    cell:(i,j)=>`Cell (${i}, ${j})`,
    addSubNote:(rows,cols)=>`The result matrix has ${rows}×${cols} cells; each cell follows directly from the formula above.`,
    mulCellLabel:(i,j)=>`Cell (${i}, ${j}) = row ${i} of A · column ${j} of B`,
    mulNote:(ar,bc)=>`The result has ${ar}×${bc} cells; each is the dot product of the matching row of A and column of B.`,
    tCellLabel:(j,i)=>`Cell (${j}, ${i}) of the result`,
    tNoteBig:'Rows and columns are swapped.', tNoteSmall:'Row i of A becomes column i of the result.',
    scalarNote:'Each cell is multiplied by k.',
    subVals:'Substituting values', det2Formula:'(direct 2×2 formula)',
    termLabel:(j,sign)=>`Term ${j} — remove row 1 and column ${j}, sign (−1)^(1+${j}) = ${sign}`,
    laplaceNote:'(Laplace expansion along the first row)',
    invStep1:'Step 1 — determinant', invStep2:'Step 2 — adjugate matrix (adj)', invStep3:'Step 3 — divide by determinant',
    inv2Note:'(direct 2×2 formula)', invOf:'Inverse',
    augInit:'Initial augmented matrix',
    swapRows:(a,b)=>`Swap rows: R${a} ↔ R${b}`,
    normPivot:(r,f)=>`Normalize pivot: R${r} → R${r} ÷ (${f})`,
    elimRow:(r,f,p)=>`Eliminate pivot column entry: R${r} → R${r} − (${f})×R${p}`,
    invRRNote:(label)=>`Once the left half of the augmented matrix becomes the identity I, the right half is ${label}⁻¹.`,
    resultCardTitle:(t,r,c)=>`${t} — ${I18N_EN_result_word} (${r}×${c})`,
  }
};
I18N.en.resultCardTitle = (t,r,c)=>`${t} — result (${r}×${c})`;

let LANG = localStorage.getItem('matrixa_lang') || 'fa';
function t(key){ return I18N[LANG][key]; }

/* ============== Fraction (exact, BigInt-based) ============== */
function gcdBig(a,b){ a=a<0n?-a:a; b=b<0n?-b:b; while(b){ [a,b]=[b,a%b]; } return a===0n?1n:a; }

class Frac{
  constructor(n,d=1n){
    n = BigInt(n); d = BigInt(d);
    if(d===0n) throw new Error(t('errDivZero'));
    if(d<0n){ n=-n; d=-d; }
    const g = gcdBig(n,d);
    this.n = n/g; this.d = d/g;
  }
  add(o){ return new Frac(this.n*o.d + o.n*this.d, this.d*o.d); }
  sub(o){ return new Frac(this.n*o.d - o.n*this.d, this.d*o.d); }
  mul(o){ return new Frac(this.n*o.n, this.d*o.d); }
  div(o){ if(o.n===0n) throw new Error(t('errDivZero')); return new Frac(this.n*o.d, this.d*o.n); }
  neg(){ return new Frac(-this.n, this.d); }
  isZero(){ return this.n===0n; }
  toString(){ return this.d===1n ? this.n.toString() : (this.n.toString()+'/'+this.d.toString()); }
  toDecimalString(maxDigits=6){
    let neg = this.n<0n;
    let n = neg? -this.n : this.n;
    let intPart = n / this.d;
    let rem = n % this.d;
    if(rem===0n) return (neg?'-':'')+intPart.toString();
    let digits='';
    for(let i=0;i<maxDigits && rem!==0n;i++){
      rem*=10n;
      digits += (rem/this.d).toString();
      rem = rem % this.d;
    }
    digits = digits.replace(/0+$/,'');
    if(digits==='') return (neg?'-':'')+intPart.toString();
    return (neg?'-':'')+intPart.toString()+'.'+digits+(rem!==0n?'…':'');
  }
}
const F0 = new Frac(0n,1n), F1 = new Frac(1n,1n);

function normalizeDigits(str){
  const fa = '۰۱۲۳۴۵۶۷۸۹', ar = '٠١٢٣٤٥٦٧٨٩';
  return String(str).replace(/[۰-۹]/g, d=>fa.indexOf(d)).replace(/[٠-٩]/g, d=>ar.indexOf(d)).replace(/,/g,'.').trim();
}

function decimalStrToFrac(s){
  let neg=false;
  if(s.startsWith('-')){ neg=true; s=s.slice(1); }
  else if(s.startsWith('+')){ s=s.slice(1); }
  if(!/^\d*\.?\d*$/.test(s) || s===''||s==='.') throw new Error(t('errInvalidNum'));
  let [ip, dp=''] = s.split('.');
  ip = ip===''?'0':ip;
  const den = 10n ** BigInt(dp.length);
  let num = BigInt((ip+dp)||'0');
  if(neg) num = -num;
  return new Frac(num, den);
}

function parseFrac(raw){
  let s = normalizeDigits(raw);
  if(s==='') throw new Error(t('errInvalidNum'));
  if(s.includes('/')){
    const parts = s.split('/');
    if(parts.length!==2) throw new Error(t('errInvalidFrac'));
    const a = decimalStrToFrac(parts[0].trim());
    const b = decimalStrToFrac(parts[1].trim());
    return a.div(b);
  }
  return decimalStrToFrac(s);
}

/* ============== Matrix ops on Frac[][] ============== */
function toFracMatrix(dataGrid){
  const R = dataGrid.length, C = dataGrid[0].length;
  const out = [];
  for(let r=0;r<R;r++){
    const row=[];
    for(let c=0;c<C;c++){
      const raw = dataGrid[r][c];
      if(raw===undefined || String(raw).trim()===''){
        const e = new Error(t('errEmptyCell')(r+1,c+1));
        e.cell=[r,c]; throw e;
      }
      try{
        row.push(parseFrac(raw));
      }catch(err){
        const e = new Error(t('errInvalidCell')(r+1,c+1,raw));
        e.cell=[r,c]; throw e;
      }
    }
    out.push(row);
  }
  return out;
}
function addMat(A,B){
  if(A.length!==B.length || A[0].length!==B[0].length) throw new Error(t('errAddDim')(A.length,A[0].length,B.length,B[0].length));
  return A.map((row,r)=> row.map((v,c)=> v.add(B[r][c])));
}
function subMat(A,B){
  if(A.length!==B.length || A[0].length!==B[0].length) throw new Error(t('errSubDim')(A.length,A[0].length,B.length,B[0].length));
  return A.map((row,r)=> row.map((v,c)=> v.sub(B[r][c])));
}
function mulMat(A,B){
  const ar=A.length, ac=A[0].length, br=B.length, bc=B[0].length;
  if(ac!==br) throw new Error(t('errMulDim')(ar,ac,br,bc));
  const out=[];
  for(let i=0;i<ar;i++){
    const row=[];
    for(let j=0;j<bc;j++){
      let s=F0;
      for(let k=0;k<ac;k++) s = s.add(A[i][k].mul(B[k][j]));
      row.push(s);
    }
    out.push(row);
  }
  return out;
}
function transposeMat(A){
  const r=A.length, c=A[0].length;
  const out=[];
  for(let j=0;j<c;j++){ const row=[]; for(let i=0;i<r;i++) row.push(A[i][j]); out.push(row); }
  return out;
}
function scalarMat(A,k){ return A.map(row=>row.map(v=>v.mul(k))); }
const MAX_COFACTOR_SIZE = 8;

function minorMat(M, ri, ci){
  const out=[];
  for(let r=0;r<M.length;r++){
    if(r===ri) continue;
    const row=[];
    for(let c=0;c<M[r].length;c++){
      if(c===ci) continue;
      row.push(M[r][c]);
    }
    out.push(row);
  }
  return out;
}
function detRecursive(M){
  const n = M.length;
  if(n===1) return M[0][0];
  if(n===2) return M[0][0].mul(M[1][1]).sub(M[0][1].mul(M[1][0]));
  let sum = F0;
  for(let j=0;j<n;j++){
    const a0j = M[0][j];
    if(a0j.isZero()) continue;
    const sign = (j%2===0) ? F1 : new Frac(-1n,1n);
    const cofactor = sign.mul(detRecursive(minorMat(M,0,j)));
    sum = sum.add(a0j.mul(cofactor));
  }
  return sum;
}
function determinantMat(A){
  const n=A.length;
  if(n!==A[0].length) throw new Error(t('errDetSquare')(n,A[0].length));
  if(n>MAX_COFACTOR_SIZE) throw new Error(t('errDetTooBig')(MAX_COFACTOR_SIZE));
  return detRecursive(A);
}

function gaussJordanInverse(A){
  const n = A.length;
  let M = A.map((row,i)=> [ ...row, ...Array.from({length:n}, (_,j)=> j===i ? F1 : F0) ]);
  const steps = [];
  const snap = ()=> M.map(row => row.map(v=>v.toString()));
  steps.push({ type:'init', matrix: snap() });
  for(let col=0; col<n; col++){
    let pivotRow = -1;
    for(let r=col; r<n; r++){ if(!M[r][col].isZero()){ pivotRow = r; break; } }
    if(pivotRow===-1){
      const e = new Error(t('errSingularN'));
      e.singularSteps = steps; throw e;
    }
    if(pivotRow !== col){
      const tmp = M[col]; M[col] = M[pivotRow]; M[pivotRow] = tmp;
      steps.push({ type:'swap', a:col+1, b:pivotRow+1, matrix: snap() });
    }
    const pivotVal = M[col][col];
    if(!(pivotVal.n===1n && pivotVal.d===1n)){
      M[col] = M[col].map(v=> v.div(pivotVal));
      steps.push({ type:'scale', row:col+1, factor: pivotVal, matrix: snap() });
    }
    for(let r=0; r<n; r++){
      if(r===col) continue;
      const factor = M[r][col];
      if(!factor.isZero()){
        M[r] = M[r].map((v,c)=> v.sub(factor.mul(M[col][c])));
        steps.push({ type:'eliminate', row:r+1, pivotRow:col+1, factor, matrix: snap() });
      }
    }
  }
  const inverse = M.map(row => row.slice(n));
  return { inverse, steps };
}
function inverseMat(A){
  const n=A.length;
  if(n!==A[0].length) throw new Error(t('errInvSquare')(n,A[0].length));
  if(n===1){
    if(A[0][0].isZero()) throw new Error(t('errSingular1'));
    return [[ F1.div(A[0][0]) ]];
  }
  if(n===2){
    const a=A[0][0], b=A[0][1], c=A[1][0], d=A[1][1];
    const det = a.mul(d).sub(b.mul(c));
    if(det.isZero()) throw new Error(t('errSingular1'));
    const adjugate = [[d, b.neg()],[c.neg(), a]];
    return adjugate.map(row=>row.map(v=>v.div(det)));
  }
  return gaussJordanInverse(A).inverse;
}

/* ============== Step-by-step solution generators ============== */
const MAX_STEP_CELLS = 16;
const MAX_STEP_MULT_CELLS = 12;

function joinSigned(fracs){
  return fracs.map((f,i)=>{
    const s = f.toString();
    if(i===0) return s;
    return s.startsWith('-') ? `− ${s.slice(1)}` : `+ ${s}`;
  }).join(' ');
}

function stepsAddSub(A,B,sign){
  const rows=A.length, cols=A[0].length, total=rows*cols;
  const opChar = sign==='+' ? '+' : '−';
  const items=[];
  if(total<=MAX_STEP_CELLS){
    for(let i=0;i<rows;i++) for(let j=0;j<cols;j++){
      const a=A[i][j], b=B[i][j];
      const r = sign==='+'? a.add(b) : a.sub(b);
      items.push({ label:t('cell')(i+1,j+1), formula:`${a.toString()} ${opChar} ${b.toString()} = ${r.toString()}` });
    }
  }
  return { formulaMain: `C(i,j) = A(i,j) ${opChar} B(i,j)`, items,
    note: total>MAX_STEP_CELLS ? t('addSubNote')(rows,cols) : null };
}
function stepsMultiply(A,B){
  const ar=A.length, ac=A[0].length, bc=B[0].length, total=ar*bc;
  const items=[];
  if(total<=MAX_STEP_MULT_CELLS){
    for(let i=0;i<ar;i++) for(let j=0;j<bc;j++){
      let sum=F0;
      for(let k=0;k<ac;k++){ sum=sum.add(A[i][k].mul(B[k][j])); }
      const termsStr = A[i].map((_,k)=>`${A[i][k].toString()}×${B[k][j].toString()}`).join(' + ');
      items.push({ label:t('mulCellLabel')(i+1,j+1), formula:`${termsStr} = ${sum.toString()}` });
    }
  }
  return { formulaMain: `C(i,j) = Σₖ A(i,k)·B(k,j)`, items,
    note: total>MAX_STEP_MULT_CELLS ? t('mulNote')(ar,bc) : null };
}
function stepsTranspose(A,label){
  const rows=A.length, cols=A[0].length, total=rows*cols;
  const items=[];
  if(total<=MAX_STEP_CELLS){
    for(let j=0;j<cols;j++) for(let i=0;i<rows;i++){
      items.push({ label:t('tCellLabel')(j+1,i+1), formula:`${label}ᵀ(${j+1},${i+1}) = ${label}(${i+1},${j+1}) = ${A[i][j].toString()}` });
    }
  }
  return { formulaMain: `${label}ᵀ(i,j) = ${label}(j,i)`, items,
    note: total>MAX_STEP_CELLS ? t('tNoteBig') : t('tNoteSmall') };
}
function stepsScalar(A,k,label){
  const rows=A.length, cols=A[0].length, total=rows*cols;
  const items=[];
  if(total<=MAX_STEP_CELLS){
    for(let i=0;i<rows;i++) for(let j=0;j<cols;j++){
      items.push({ label:t('cell')(i+1,j+1), formula:`${k.toString()} × ${A[i][j].toString()} = ${k.mul(A[i][j]).toString()}` });
    }
  }
  return { formulaMain: `(k·${label})(i,j) = k × ${label}(i,j) ,  k = ${k.toString()}`, items,
    note: total>MAX_STEP_CELLS ? t('scalarNote') : null };
}
function stepsDeterminant(A,label){
  const n=A.length;
  if(n===1){
    return { formulaMain:`det(${label}) = ${label}(1,1)`, items:[], note:null, value:A[0][0],
      finalLine:`det(${label}) = ${A[0][0].toString()}` };
  }
  if(n===2){
    const a=A[0][0], b=A[0][1], c=A[1][0], d=A[1][1];
    const det = a.mul(d).sub(b.mul(c));
    return {
      formulaMain: `det(${label}) = a·d − b·c   ${t('det2Formula')}`,
      items: [{ label:t('subVals'), formula:`(${a.toString()})×(${d.toString()}) − (${b.toString()})×(${c.toString()}) = ${a.mul(d).toString()} − ${b.mul(c).toString()}` }],
      note:null, value:det, finalLine:`det(${label}) = ${det.toString()}`
    };
  }
  const items=[]; const contributions=[]; let det=F0;
  for(let j=0;j<n;j++){
    const a0j = A[0][j];
    const minorDet = detRecursive(minorMat(A,0,j));
    const sign = (j%2===0) ? F1 : new Frac(-1n,1n);
    const contribution = a0j.mul(sign).mul(minorDet);
    det = det.add(contribution);
    contributions.push(contribution);
    items.push({
      label:t('termLabel')(j+1, sign.toString()==='1'?'+1':'−1'),
      formula:`${label}(1,${j+1}) × (${sign.toString()}) × det(Minor₁,${j+1}) = ${a0j.toString()} × (${sign.toString()}) × ${minorDet.toString()} = ${contribution.toString()}`
    });
  }
  return {
    formulaMain: `det(${label}) = Σⱼ ${label}(1,j)·Cⱼ ,  Cⱼ = (−1)^(1+j)·det(Minor₁,ⱼ)   ${t('laplaceNote')}`,
    items, note:null, value:det,
    finalLine:`det(${label}) = ${joinSigned(contributions)} = ${det.toString()}`
  };
}
function formatAugmented(rows, n){
  return '[ ' + rows.map(row=>{
    const left = row.slice(0,n).join('  ');
    const right = row.slice(n).join('  ');
    return `${left} | ${right}`;
  }).join('   ;   ') + ' ]';
}
function stepsInverseRowReduction(A,label){
  const n = A.length;
  const { steps } = gaussJordanInverse(A);
  const items = steps.map(s=>{
    if(s.type==='init') return { label:t('augInit'), formula: `[ ${label} | I ] = ${formatAugmented(s.matrix, n)}` };
    if(s.type==='swap') return { label:t('swapRows')(s.a,s.b), formula: formatAugmented(s.matrix, n) };
    if(s.type==='scale') return { label:t('normPivot')(s.row, s.factor.toString()), formula: formatAugmented(s.matrix, n) };
    return { label:t('elimRow')(s.row, s.factor.toString(), s.pivotRow), formula: formatAugmented(s.matrix, n) };
  });
  return { formulaMain: `[ ${label} | I ]  →  →  [ I | ${label}⁻¹ ]`, items, note: t('invRRNote')(label) };
}
function stepsInverse(A,label){
  const n=A.length;
  if(n===1){
    const detS = stepsDeterminant(A,label);
    return { formulaMain: `${label}⁻¹ = 1 / ${label}(1,1)`,
      items:[ ...detS.items, { label:t('invOf'), formula:`${label}⁻¹ = 1 / ${A[0][0].toString()} = ${F1.div(A[0][0]).toString()}` } ], note: null };
  }
  if(n===2){
    const a=A[0][0], b=A[0][1], c=A[1][0], d=A[1][1];
    const det = a.mul(d).sub(b.mul(c));
    const items=[
      { label:t('invStep1'), formula:`det(${label}) = (${a.toString()})×(${d.toString()}) − (${b.toString()})×(${c.toString()}) = ${det.toString()}` },
      { label:t('invStep2'), formula:`adj(${label}) = [ ${d.toString()}, ${b.neg().toString()} ; ${c.neg().toString()}, ${a.toString()} ]` },
      { label:t('invStep3'), formula:`${label}⁻¹ = (1/${det.toString()}) × adj(${label})` }
    ];
    return { formulaMain:`${label}⁻¹ = (1/(a·d−b·c)) × [ d, −b ; −c, a ]   ${t('inv2Note')}`, items, note:null };
  }
  return stepsInverseRowReduction(A,label);
}

/* ============== State ============== */
function makeGrid(r,c){ return Array.from({length:r},()=>Array.from({length:c},()=>'')); }
const state = {
  A: { rows:3, cols:3, data: makeGrid(3,3) },
  B: { rows:3, cols:3, data: makeGrid(3,3) },
  operation: 'add', unaryTarget: 'A', scalar: '2'
};
const OP_IDS = ['add','subtract','multiply','transpose','inverse','determinant','scalar'];
const OP_SYM = { add:'+', subtract:'−', multiply:'×', transpose:'Aᵀ', inverse:'A⁻¹', determinant:'det', scalar:'k·A' };
const OP_KIND = { add:'binary', subtract:'binary', multiply:'binary', transpose:'unary', inverse:'unary', determinant:'unary', scalar:'unary' };

/* ============== Rendering ============== */
function resizeMatrix(key, rows, cols){
  rows = Math.max(1, Math.min(12, rows));
  cols = Math.max(1, Math.min(12, cols));
  const old = state[key].data;
  const nd = makeGrid(rows, cols);
  for(let r=0;r<Math.min(rows, old.length);r++) for(let c=0;c<Math.min(cols, old[0].length);c++) nd[r][c] = old[r][c];
  state[key] = { rows, cols, data: nd };
}
function renderOpGrid(){
  const el = document.getElementById('opGrid');
  el.innerHTML = OP_IDS.map(id => `
    <button class="op-btn ${state.operation===id?'active':''}" data-op="${id}">
      ${OP_SYM[id]}<span class="label">${t('ops')[id]}</span>
    </button>`).join('');
}
function renderPanel(key){
  const st = state[key];
  const el = document.getElementById('panel'+key);
  let cellsHTML = '';
  for(let r=0;r<st.rows;r++) for(let c=0;c<st.cols;c++){
    const v = st.data[r][c] ?? '';
    cellsHTML += `<input type="text" inputmode="text" data-mat="${key}" data-r="${r}" data-c="${c}" value="${v.replace(/"/g,'&quot;')}">`;
  }
  el.innerHTML = `
    <div class="panel-head"><span class="name">${t('matrix')} ${key}</span><span class="dim-hint">${st.rows}×${st.cols}</span></div>
    <div class="size-controls">
      <div class="stepper-group"><span class="lbl">${t('row')}</span>
        <div class="stepper"><button data-act="rows-" data-mat="${key}">−</button><span class="val">${st.rows}</span><button data-act="rows+" data-mat="${key}">+</button></div></div>
      <div class="stepper-group"><span class="lbl">${t('col')}</span>
        <div class="stepper"><button data-act="cols-" data-mat="${key}">−</button><span class="val">${st.cols}</span><button data-act="cols+" data-mat="${key}">+</button></div></div>
    </div>
    <div class="bracket-row"><div class="bracket left"></div>
      <div class="grid-wrap"><div class="cell-grid" style="grid-template-columns:repeat(${st.cols}, 54px);">${cellsHTML}</div></div>
      <div class="bracket right"></div></div>`;
}
function currentOpDef(){ return { id: state.operation, kind: OP_KIND[state.operation], label: t('ops')[state.operation] }; }
function updateOperationUI(){
  const def = currentOpDef();
  const needsB = def.kind==='binary';
  const showB = needsB || (def.kind==='unary' && state.unaryTarget==='B');
  document.getElementById('panelB').classList.toggle('hidden', !showB);
  document.getElementById('unaryToggleRow').style.display = def.kind==='unary' ? 'flex' : 'none';
  document.getElementById('scalarRow').style.display = state.operation==='scalar' ? 'flex' : 'none';
  document.querySelectorAll('#unarySeg button').forEach(b=>{ b.classList.toggle('active', b.dataset.target===state.unaryTarget); });
}
function applyStaticText(){
  document.documentElement.lang = LANG;
  document.documentElement.dir = LANG==='fa' ? 'rtl' : 'ltr';
  document.getElementById('t-eyebrow').textContent = t('eyebrow');
  document.getElementById('t-h1').textContent = t('h1');
  document.getElementById('t-desc').textContent = t('desc');
  document.getElementById('t-tabManual').textContent = t('tabManual');
  document.getElementById('t-tabImage').textContent = t('tabImage');
  document.getElementById('t-opTitle').textContent = t('opTitle');
  document.getElementById('t-applyTo').textContent = t('applyTo');
  document.getElementById('t-scalarLabel').textContent = t('scalarLabel');
  document.getElementById('computeBtn').textContent = t('computeBtn');
  document.getElementById('clearBtn').textContent = t('clearBtn');
  document.getElementById('t-stepsToggle').textContent = t('stepsToggle');
  document.getElementById('t-uploadTitle').textContent = t('uploadTitle');
  document.getElementById('t-dropT1').textContent = t('dropT1');
  document.getElementById('t-dropT2').textContent = t('dropT2');
  document.getElementById('extractBtn').textContent = t('extractBtn');
  document.getElementById('t-installHint').textContent = t('installHint');
  document.getElementById('installBtn').textContent = t('installBtn');
  document.querySelectorAll('#langSwitch button').forEach(b=> b.classList.toggle('active', b.dataset.lang===LANG));
}
function renderAll(){ applyStaticText(); renderOpGrid(); renderPanel('A'); renderPanel('B'); updateOperationUI(); }

/* ============== Result + steps rendering ============== */
function matrixResultHTML(M, title){
  const rows=M.length, cols=M[0].length;
  let cells='';
  for(let r=0;r<rows;r++) for(let c=0;c<cols;c++){
    const f=M[r][c]; const dec=f.toDecimalString(); const showDec = dec !== f.toString();
    cells += `<div class="result-cell"><span class="frac">${f.toString()}</span>${showDec?`<span class="dec">≈ ${dec}</span>`:''}</div>`;
  }
  return `<div class="result-card"><div class="result-title">${t('resultCardTitle')(title,rows,cols)}</div>
    <div class="bracket-row"><div class="bracket left"></div>
      <div class="grid-wrap"><div class="cell-grid" style="grid-template-columns:repeat(${cols}, 70px);">${cells}</div></div>
      <div class="bracket right"></div></div></div>`;
}
function scalarResultHTML(f, title){
  const dec=f.toDecimalString(); const showDec = dec!==f.toString();
  return `<div class="result-card"><div class="result-title">${title}</div>
    <div class="scalar-result">${f.toString()}${showDec?`<div class="dec">≈ ${dec}</div>`:''}</div></div>`;
}
function errorHTML(msg){
  return `<div class="result-card error"><div class="result-title">${t('errorTitle')}</div><div class="result-error-text">${msg}</div></div>`;
}
function stepsHTML(steps, opTitle){
  if(!steps) return '';
  const itemsHTML = (steps.items||[]).map(it => `<div class="step-item"><div class="step-label">${it.label}</div><div class="step-formula">${it.formula}</div></div>`).join('');
  return `<div class="steps-card"><div class="steps-title">${t('stepsPrefix')}${opTitle}</div>
    <div class="formula-box">${steps.formulaMain}</div>
    ${itemsHTML ? `<div class="step-list">${itemsHTML}</div>` : ''}
    ${steps.note ? `<div class="steps-note">${steps.note}</div>` : ''}
    ${steps.finalLine ? `<div class="steps-final">${steps.finalLine}</div>` : ''}</div>`;
}
function compute(){
  const container = document.getElementById('resultArea');
  const wantSteps = document.getElementById('showStepsToggle').checked;
  try{
    const def = currentOpDef();
    let A=null,B=null;
    A = toFracMatrixSafe('A');
    if(def.kind==='binary' || state.unaryTarget==='B') B = toFracMatrixSafe('B');
    let steps=null, resultHTML='', opTitle=def.label;
    if(def.id==='add'){ steps = stepsAddSub(A,B,'+'); resultHTML = matrixResultHTML(addMat(A,B), 'A + B'); }
    else if(def.id==='subtract'){ steps = stepsAddSub(A,B,'-'); resultHTML = matrixResultHTML(subMat(A,B), 'A − B'); }
    else if(def.id==='multiply'){ steps = stepsMultiply(A,B); resultHTML = matrixResultHTML(mulMat(A,B), 'A × B'); }
    else {
      const target = state.unaryTarget;
      const M = target==='A' ? A : B;
      const label = target;
      if(def.id==='transpose'){ steps = stepsTranspose(M,label); resultHTML = matrixResultHTML(transposeMat(M), `${label}ᵀ`); }
      else if(def.id==='determinant'){ steps = stepsDeterminant(M,label); resultHTML = scalarResultHTML(determinantMat(M), `det(${label})`); }
      else if(def.id==='inverse'){ steps = stepsInverse(M,label); resultHTML = matrixResultHTML(inverseMat(M), `${label}⁻¹`); }
      else if(def.id==='scalar'){
        const k = parseFrac(normalizeDigits(document.getElementById('scalarInput').value));
        steps = stepsScalar(M,k,label);
        resultHTML = matrixResultHTML(scalarMat(M,k), `k·${label} (k=${k.toString()})`);
      }
    }
    container.innerHTML = (wantSteps ? stepsHTML(steps, opTitle) : '') + resultHTML;
  }catch(err){
    container.innerHTML = errorHTML(err.message || t('errUnknown'));
  }
}
function toFracMatrixSafe(key){
  document.querySelectorAll(`input[data-mat="${key}"]`).forEach(inp=>inp.classList.remove('err'));
  try{ return toFracMatrix(state[key].data); }
  catch(err){
    if(err.cell){
      const [r,c]=err.cell;
      const inp = document.querySelector(`input[data-mat="${key}"][data-r="${r}"][data-c="${c}"]`);
      if(inp) inp.classList.add('err');
    }
    throw err;
  }
}

/* ============== Events ============== */
document.getElementById('langSwitch').addEventListener('click', e=>{
  const btn = e.target.closest('button[data-lang]');
  if(!btn) return;
  LANG = btn.dataset.lang;
  localStorage.setItem('matrixa_lang', LANG);
  renderAll();
  document.getElementById('resultArea').innerHTML='';
});

document.querySelectorAll('.tab-btn').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('tab-'+btn.dataset.tab).classList.add('active');
  });
});
document.getElementById('opGrid').addEventListener('click', e=>{
  const btn = e.target.closest('.op-btn'); if(!btn) return;
  state.operation = btn.dataset.op;
  document.getElementById('resultArea').innerHTML='';
  updateOperationUI(); renderOpGrid();
});
document.getElementById('unarySeg').addEventListener('click', e=>{
  const btn = e.target.closest('button'); if(!btn) return;
  state.unaryTarget = btn.dataset.target; updateOperationUI();
});
document.getElementById('scalarInput').addEventListener('input', e=>{ state.scalar = e.target.value; });
['panelA','panelB'].forEach(id=>{
  document.getElementById(id).addEventListener('click', e=>{
    const btn = e.target.closest('button[data-act]'); if(!btn) return;
    const key = btn.dataset.mat; const act = btn.dataset.act;
    let {rows, cols} = state[key];
    if(act==='rows+') rows++; if(act==='rows-') rows--;
    if(act==='cols+') cols++; if(act==='cols-') cols--;
    resizeMatrix(key, rows, cols); renderPanel(key); updateOperationUI();
  });
  document.getElementById(id).addEventListener('input', e=>{
    const inp = e.target.closest('input[data-mat]'); if(!inp) return;
    const key=inp.dataset.mat, r=+inp.dataset.r, c=+inp.dataset.c;
    state[key].data[r][c] = inp.value; inp.classList.remove('err');
  });
});
document.getElementById('computeBtn').addEventListener('click', compute);
document.getElementById('clearBtn').addEventListener('click', ()=>{
  state.A.data = makeGrid(state.A.rows, state.A.cols);
  state.B.data = makeGrid(state.B.rows, state.B.cols);
  renderPanel('A'); renderPanel('B');
  document.getElementById('resultArea').innerHTML='';
});

renderAll();

/* ============== Image tab ============== */
const dropZone = document.getElementById('dropZone');
const fileInput = document.getElementById('fileInput');
const previewWrap = document.getElementById('previewWrap');
const previewImg = document.getElementById('previewImg');
const extractBtn = document.getElementById('extractBtn');
const extractStatus = document.getElementById('extractStatus');
let pendingFile = null;

dropZone.addEventListener('click', ()=> fileInput.click());
dropZone.addEventListener('dragover', e=>{ e.preventDefault(); dropZone.classList.add('drag'); });
dropZone.addEventListener('dragleave', ()=> dropZone.classList.remove('drag'));
dropZone.addEventListener('drop', e=>{
  e.preventDefault(); dropZone.classList.remove('drag');
  if(e.dataTransfer.files && e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]);
});
fileInput.addEventListener('change', ()=>{ if(fileInput.files && fileInput.files[0]) handleFile(fileInput.files[0]); });

function handleFile(file){
  if(!file.type.startsWith('image/')){
    extractStatus.textContent = t('selectImageErr'); extractStatus.className = 'hint-line bad'; return;
  }
  pendingFile = file;
  const url = URL.createObjectURL(file);
  previewImg.src = url; previewWrap.style.display='block';
  extractBtn.disabled = false; extractStatus.textContent = ''; extractStatus.className = 'hint-line';
}
function fileToBase64(file){
  return new Promise((resolve,reject)=>{
    const r = new FileReader();
    r.onload = ()=> resolve(r.result.split(',')[1]);
    r.onerror = ()=> reject(new Error(t('errFileRead')));
    r.readAsDataURL(file);
  });
}
extractBtn.addEventListener('click', async ()=>{
  if(!pendingFile) return;
  extractBtn.disabled = true;
  extractStatus.innerHTML = `<span class="spinner"></span> ${t('analyzing')}`;
  extractStatus.className = 'hint-line';
  try{
    const base64 = await fileToBase64(pendingFile);
    const mediaType = pendingFile.type || 'image/png';
    const prompt = `این تصویر یک یا دو ماتریس ریاضی را نشان می‌دهد که ممکن است با یک عملگر (مثل +، −، ×، معکوس، ترانهاده، دترمینان، یا ضرب در عدد) همراه باشند.
اعداد داخل ماتریس‌ها را با دقت کامل استخراج کن (می‌توانند صحیح، اعشاری یا کسری باشند).
فقط و فقط یک آبجکت JSON خام برگردان، بدون هیچ توضیح اضافه و بدون بک‌تیک مارک‌داون، دقیقاً با این ساختار:
{"matrixA": [["1","2"],["3","4"]], "matrixB": [["1","0"],["0","1"]] یا null اگر فقط یک ماتریس بود, "operation": یکی از "add","subtract","multiply","transpose","inverse","determinant","scalar" یا null اگر عملگر در تصویر مشخص نبود, "scalar": "عدد" یا null, "target": "A" یا "B" (فقط وقتی عملگر یک‌ماتریسی است، یعنی transpose/inverse/determinant/scalar، مشخص کن این عملگر باید روی کدام ماتریس اعمال شود؛ اگر فقط یک ماتریس در تصویر هست همیشه "A" بگذار)}
همه‌ی اعداد را به صورت رشته‌ی متنی دقیق برگردان، مثلا "3" یا "-2.5" یا "7/2".`;
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST", headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ model: "claude-sonnet-4-6", max_tokens: 1000,
        messages: [{ role:"user", content:[
          { type:"image", source:{ type:"base64", media_type: mediaType, data: base64 } },
          { type:"text", text: prompt } ] }] })
    });
    const data = await response.json();
    const textBlock = (data.content||[]).find(b=>b.type==='text');
    if(!textBlock) throw new Error(t('noTextResp'));
    let raw = textBlock.text.trim();
    raw = raw.replace(/^```json/i,'').replace(/^```/,'').replace(/```$/,'').trim();
    let parsed;
    try{ parsed = JSON.parse(raw); } catch(e){ throw new Error(t('parseFail')); }
    if(!Array.isArray(parsed.matrixA) || parsed.matrixA.length===0 || !Array.isArray(parsed.matrixA[0])){
      throw new Error(t('noMatrixFound'));
    }
    const cleanMat = m => m.map(row => row.map(v => normalizeDigits(String(v))));
    const mA = cleanMat(parsed.matrixA);
    resizeMatrix('A', mA.length, mA[0].length);
    for(let r=0;r<mA.length;r++) for(let c=0;c<mA[0].length;c++) state.A.data[r][c] = mA[r][c];
    if(Array.isArray(parsed.matrixB) && parsed.matrixB.length>0 && Array.isArray(parsed.matrixB[0])){
      const mB = cleanMat(parsed.matrixB);
      resizeMatrix('B', mB.length, mB[0].length);
      for(let r=0;r<mB.length;r++) for(let c=0;c<mB[0].length;c++) state.B.data[r][c] = mB[r][c];
    }
    const opSet = new Set(OP_IDS);
    let detectedOp = true;
    if(parsed.operation && opSet.has(parsed.operation)) state.operation = parsed.operation;
    else detectedOp = false;
    if(parsed.target==='A' || parsed.target==='B') state.unaryTarget = parsed.target;
    if(parsed.scalar){
      state.scalar = normalizeDigits(String(parsed.scalar));
      document.getElementById('scalarInput').value = state.scalar;
    }
    renderAll();
    document.getElementById('extractBanner').innerHTML =
      `<div class="banner">${t('banner').replace('{op}', detectedOp? '' : t('bannerNoOp'))}</div>`;
    document.querySelector('.tab-btn[data-tab="manual"]').click();
    extractStatus.textContent = '';
  }catch(err){
    extractStatus.textContent = err.message || t('extractFail');
    extractStatus.className = 'hint-line bad';
  }finally{ extractBtn.disabled = false; }
});

/* ============== PWA install + service worker ============== */
if('serviceWorker' in navigator){
  window.addEventListener('load', ()=>{ navigator.serviceWorker.register('service-worker.js').catch(()=>{}); });
}
let deferredInstallPrompt = null;
window.addEventListener('beforeinstallprompt', (e)=>{
  e.preventDefault();
  deferredInstallPrompt = e;
  document.getElementById('installBar').classList.add('show');
});
document.getElementById('installBtn').addEventListener('click', async ()=>{
  if(!deferredInstallPrompt) return;
  deferredInstallPrompt.prompt();
  await deferredInstallPrompt.userChoice;
  deferredInstallPrompt = null;
  document.getElementById('installBar').classList.remove('show');
});
window.addEventListener('appinstalled', ()=>{ document.getElementById('installBar').classList.remove('show'); });
</script>
</body>
</html>
