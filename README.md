# abda04
تطبيق استعراض الخطوط ورسم حروف مخصصة
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مِعيار — استوديو الخطوط المتقدم</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&family=Tajawal:wght@400;500;700&family=Amiri:wght@400;700&family=Reem+Kufi:wght@400;600&family=Aref+Ruqaa:wght@400;700&family=Lateef&family=Fraunces:opsz,wght@9..144,300;9..144,600&family=Almarai:wght@400;700&family=JF+Flat&family=Droid+Arabic+Kufi&family=Droid+Arabic+Naskh&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  * {margin:0;padding:0;box-sizing:border-box;}
  :root {--primary:#6366f1;--secondary:#ec4899;--accent:#f59e0b;--bg-dark:#0f172a;--bg-darker:#020617;--glass-light:rgba(255,255,255,0.1);--glass-border:rgba(255,255,255,0.2);--text-dark:#f1f5f9;--text-muted:#cbd5e1;--bg-light:#f8fafc;--text-light:#1e293b;--text-light-muted:#64748b;}
  body {font-family:'Tajawal',sans-serif;transition:all 0.3s ease;background:var(--bg-dark);color:var(--text-dark);min-height:100vh;}
  body.light-mode {background:var(--bg-light);color:var(--text-light);}
  .glass {background:var(--glass-light);backdrop-filter:blur(10px);border:1px solid var(--glass-border);border-radius:16px;}
  body.light-mode .glass {background:rgba(255,255,255,0.7);border-color:rgba(0,0,0,0.1);}
  header {padding:20px;text-align:center;position:relative;overflow:hidden;}
  header::before {content:'';position:absolute;top:-50%;right:-50%;width:200%;height:200%;background:radial-gradient(circle,rgba(99,102,241,0.1) 0%,transparent 70%);animation:float 8s ease-in-out infinite;}
  @keyframes float {0%,100%{transform:translate(0,0)}50%{transform:translate(30px,30px)}}
  .header-content {position:relative;z-index:1;}
  h1 {font-family:'Fraunces',serif;font-size:clamp(28px,8vw,42px);font-weight:700;margin-bottom:8px;background:linear-gradient(135deg,var(--primary),var(--secondary));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
  .subtitle {font-size:13px;color:var(--text-muted);font-family:'IBM Plex Mono',monospace;letter-spacing:2px;text-transform:uppercase;}
  body.light-mode .subtitle {color:var(--text-light-muted);}
  .top-controls {display:flex;gap:12px;justify-content:center;padding:20px;flex-wrap:wrap;}
  .btn-icon {width:44px;height:44px;border-radius:12px;border:none;background:var(--glass-light);color:var(--text-dark);cursor:pointer;font-size:20px;transition:all 0.3s ease;display:flex;align-items:center;justify-content:center;backdrop-filter:blur(10px);}
  .btn-icon:hover {background:rgba(99,102,241,0.2);transform:translateY(-2px);}
  body.light-mode .btn-icon {color:var(--text-light);background:rgba(0,0,0,0.05);}
  .tabs {display:flex;gap:8px;padding:20px;justify-content:center;flex-wrap:wrap;}
  .tab-btn {padding:10px 20px;border:none;border-radius:12px;background:var(--glass-light);color:var(--text-muted);cursor:pointer;font-size:14px;font-family:'Tajawal',sans-serif;font-weight:600;transition:all 0.3s ease;backdrop-filter:blur(10px);}
  .tab-btn.active {background:linear-gradient(135deg,var(--primary),var(--secondary));color:white;transform:scale(1.05);}
  .tab-btn:hover {transform:translateY(-2px);}
  body.light-mode .tab-btn {background:rgba(0,0,0,0.05);color:var(--text-light-muted);}
  .panel {display:none;padding:20px;}
  .panel.active {display:block;animation:slideIn 0.3s ease;}
  @keyframes slideIn {from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
  textarea,input[type="text"],select {width:100%;padding:12px 16px;border-radius:12px;border:1px solid var(--glass-border);background:var(--glass-light);color:var(--text-dark);font-family:'IBM Plex Mono',monospace;font-size:14px;margin-bottom:12px;backdrop-filter:blur(10px);transition:all 0.3s ease;}
  textarea:focus,input:focus,select:focus {outline:none;border-color:var(--primary);background:rgba(99,102,241,0.1);box-shadow:0 0 20px rgba(99,102,241,0.2);}
  body.light-mode textarea,body.light-mode input[type="text"],body.light-mode select {background:rgba(0,0,0,0.05);border-color:rgba(0,0,0,0.1);color:var(--text-light);}
  .chips {display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px;}
  .chip {padding:8px 16px;border-radius:20px;border:1px solid var(--glass-border);background:var(--glass-light);color:var(--text-muted);cursor:pointer;font-size:13px;font-family:'IBM Plex Mono',monospace;transition:all 0.3s ease;backdrop-filter:blur(10px);}
  .chip:hover {background:rgba(99,102,241,0.2);border-color:var(--primary);}
  .chip.active {background:linear-gradient(135deg,var(--primary),var(--secondary));color:white;border-color:var(--primary);}
  body.light-mode .chip {background:rgba(0,0,0,0.05);color:var(--text-light-muted);}
  .grid {display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:16px;margin-bottom:20px;}
  .card {padding:20px;border-radius:16px;transition:all 0.3s ease;position:relative;overflow:hidden;}
  .card::before {content:'';position:absolute;top:0;left:0;right:0;bottom:0;background:linear-gradient(135deg,rgba(99,102,241,0.1),rgba(236,72,153,0.1));opacity:0;transition:opacity 0.3s ease;}
  .card:hover {transform:translateY(-8px);}
  .card:hover::before {opacity:1;}
  .card-content {position:relative;z-index:1;}
  .font-name {font-size:18px;font-weight:600;margin-bottom:4px;}
  .font-info {font-size:12px;color:var(--text-muted);font-family:'IBM Plex Mono',monospace;margin-bottom:12px;}
  body.light-mode .font-info {color:var(--text-light-muted);}
  .specimen {font-size:24px;line-height:1.4;margin-bottom:8px;word-wrap:break-word;}
  .star-btn {position:absolute;top:16px;right:16px;background:none;border:none;font-size:24px;cursor:pointer;opacity:0.6;transition:all 0.3s ease;z-index:2;}
  .star-btn:hover {opacity:1;transform:scale(1.2);}
  .settings-grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;}
  .theme-option {padding:16px;border-radius:12px;border:2px solid var(--glass-border);background:var(--glass-light);cursor:pointer;text-align:center;font-size:13px;transition:all 0.3s ease;font-weight:600;}
  .theme-option:hover {border-color:var(--primary);}
  .theme-option.active {border-color:var(--primary);background:rgba(99,102,241,0.2);transform:scale(1.05);}
  input[type="range"] {width:100%;height:6px;border-radius:3px;background:var(--glass-light);outline:none;-webkit-appearance:none;margin-bottom:12px;}
  input[type="range"]::-webkit-slider-thumb {-webkit-appearance:none;appearance:none;width:18px;height:18px;border-radius:50%;background:linear-gradient(135deg,var(--primary),var(--secondary));cursor:pointer;transition:all 0.2s ease;}
  input[type="range"]::-webkit-slider-thumb:hover {transform:scale(1.2);box-shadow:0 0 15px rgba(99,102,241,0.5);}
  input[type="range"]::-moz-range-thumb {width:18px;height:18px;border-radius:50%;background:linear-gradient(135deg,var(--primary),var(--secondary));cursor:pointer;border:none;}
  body.theme-blue-dark {--bg-dark:#0f172a;--primary:#3b82f6;}
  body.theme-purple-dark {--bg-dark:#1e1b4b;--primary:#a855f7;}
  body.theme-pink-dark {--bg-dark:#1f0f2e;--primary:#ec4899;--secondary:#f43f5e;}
  body.theme-gradient {background:linear-gradient(135deg,#667eea 0%,#764ba2 100%);}
  .empty {text-align:center;padding:40px 20px;color:var(--text-muted);font-family:'IBM Plex Mono',monospace;font-size:14px;}
  footer {text-align:center;padding:20px;font-size:12px;color:var(--text-muted);border-top:1px solid var(--glass-border);font-family:'IBM Plex Mono',monospace;}
  body.light-mode footer {border-color:rgba(0,0,0,0.1);color:var(--text-light-muted);}
  @media (max-width:640px) {.grid {grid-template-columns:1fr}h1 {font-size:24px}.tabs {gap:4px}.tab-btn {padding:8px 16px;font-size:12px}}
  .upload-btn {padding:12px 20px;background:linear-gradient(135deg,var(--primary),var(--secondary));color:white;border:none;border-radius:12px;cursor:pointer;font-weight:600;transition:all 0.3s ease;font-family:'Tajawal',sans-serif;}
  .upload-btn:hover {transform:translateY(-2px);box-shadow:0 10px 25px rgba(99,102,241,0.3);}
  #fileInput {display:none;}
  .control-label {font-size:12px;color:var(--text-muted);font-family:'IBM Plex Mono',monospace;margin-bottom:6px;display:block;font-weight:600;text-transform:uppercase;letter-spacing:0.5px;}
  body.light-mode .control-label {color:var(--text-light-muted);}
  .value-display {display:inline-block;margin-left:4px;color:var(--primary);font-weight:700;}
</style>
</head>
<body class="light-mode">

<header>
  <div class="header-content">
    <div class="subtitle">✨ Font Specimen Studio Premium ✨</div>
    <h1>مِعيار Meaayar</h1>
    <p style="color:var(--text-muted);font-size:14px;margin-top:8px;">استوديو الخطوط المتقدم - تصميم عصري احترافي</p>
  </div>
</header>

<div class="top-controls">
  <button class="btn-icon" id="themeToggle" title="تغيير الوضع">🌙</button>
  <button class="btn-icon" id="settingsBtn" title="الإعدادات">⚙️</button>
</div>

<div class="tabs">
  <button class="tab-btn active" data-tab="browse">📚 استعراض</button>
  <button class="tab-btn" data-tab="settings">🎨 الإعدادات</button>
  <button class="tab-btn" data-tab="design">✏️ التصميم</button>
</div>

<div class="panel active" id="panel-browse">
  <div style="padding:20px;display:flex;flex-direction:column;gap:16px;">
    <textarea id="previewText" placeholder="اكتب هنا النص اللي تحب تختبره..." style="min-height:80px;">التصميم الجيد هو أبسط تفسير ممكن</textarea>

    <div>
      <label class="control-label">🔤 نوع الخط</label>
      <div class="chips" id="filterRow">
        <button class="chip active" data-filter="all">الكل</button>
        <button class="chip" data-filter="ar">عربي</button>
        <button class="chip" data-filter="en">إنجليزي</button>
      </div>
    </div>

    <input type="text" id="searchBox" placeholder="🔍 ابحث عن خط...">
    
    <label class="upload-btn" for="fileInput" style="text-align:center;">+ رفع خط مخصص</label>
    <input type="file" id="fileInput" accept=".ttf,.otf,.woff,.woff2">

    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div>
        <label class="control-label">حجم: <span class="value-display" id="sizeVal">28</span>px</label>
        <input type="range" id="sizeRange" min="14" max="60" value="28">
      </div>
      <div>
        <label class="control-label">تباعد: <span class="value-display" id="spaceVal">0</span>px</label>
        <input type="range" id="spaceRange" min="-2" max="10" value="0">
      </div>
    </div>

    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div>
        <label class="control-label">السطر: <span class="value-display" id="lineVal">1.25</span></label>
        <input type="range" id="lineRange" min="0.9" max="2.2" step="0.05" value="1.25">
      </div>
      <div>
        <label class="control-label">السُمك</label>
        <select id="weightSelect">
          <option value="300">خفيف</option>
          <option value="400" selected>عادي</option>
          <option value="600">ثقيل</option>
          <option value="800">جداً ثقيل</option>
        </select>
      </div>
    </div>
  </div>

  <div class="grid" id="fontGrid"></div>
  <div class="empty" id="emptyMsg" style="display:none;">لا توجد خطوط مطابقة</div>
</div>

<div class="panel" id="panel-settings">
  <div style="padding:20px;">
    <h2 style="margin-bottom:20px;font-size:20px;">🎨 اختر الثيم</h2>
    
    <div class="settings-grid">
      <div class="theme-option active" data-theme="light-mode">☀️ فاتح</div>
      <div class="theme-option" data-theme="theme-blue-dark">🔵 أزرق</div>
      <div class="theme-option" data-theme="theme-purple-dark">💜 بنفسجي</div>
      <div class="theme-option" data-theme="theme-pink-dark">🌸 وردي</div>
      <div class="theme-option" data-theme="theme-gradient">🌈 تدرج</div>
    </div>

    <h2 style="margin-top:30px;margin-bottom:16px;font-size:18px;">ℹ️ عن التطبيق</h2>
    <div class="glass" style="padding:16px;margin-bottom:20px;">
      <p style="font-size:13px;line-height:1.6;">
        <strong>مِعيار</strong> استوديو خطوط احترافي:
        <br>✨ 12+ خط عربي مجاني
        <br>⚙️ أدوات متقدمة
        <br>🎨 تصميم عصري
        <br>🌙 Dark/Light Mode
        <br>💾 رفع خطوط مخصصة
      </p>
    </div>
  </div>
</div>

<div class="panel" id="panel-design">
  <div style="padding:20px;">
    <h2 style="margin-bottom:16px;">✏️ رسم وتصميم</h2>
    <div class="glass" style="padding:16px;text-align:center;color:var(--text-muted);">
      <p>🚀 هذه الميزة قادمة قريباً...</p>
    </div>
  </div>
</div>

<footer>Made with ❤️ | مِعيار Meaayar © 2026</footer>

<script>
const fonts=[{name:'Cairo',family:"'Cairo',sans-serif",cat:'ar'},{name:'Tajawal',family:"'Tajawal',sans-serif",cat:'ar'},{name:'Amiri',family:"'Amiri',serif",cat:'ar'},{name:'Reem Kufi',family:"'Reem Kufi',sans-serif",cat:'ar'},{name:'Aref Ruqaa',family:"'Aref Ruqaa',serif",cat:'ar'},{name:'Lateef',family:"'Lateef',serif",cat:'ar'},{name:'Almarai',family:"'Almarai',sans-serif",cat:'ar'},{name:'JF Flat',family:"'JF Flat',sans-serif",cat:'ar'},{name:'Droid Arabic Kufi',family:"'Droid Arabic Kufi',sans-serif",cat:'ar'},{name:'Droid Arabic Naskh',family:"'Droid Arabic Naskh',serif",cat:'ar'},{name:'Fraunces',family:"'Fraunces',serif",cat:'en'},{name:'IBM Plex Mono',family:"'IBM Plex Mono',monospace",cat:'en'}];
let favs=new Set(),activeFilter='all',searchTerm='',isDarkMode=false;
document.getElementById('themeToggle').addEventListener('click',()=>{isDarkMode=!isDarkMode;document.body.classList.toggle('light-mode');document.getElementById('themeToggle').textContent=isDarkMode?'☀️':'🌙';});
document.querySelectorAll('.theme-option').forEach(opt=>{opt.addEventListener('click',()=>{document.querySelectorAll('.theme-option').forEach(o=>o.classList.remove('active'));opt.classList.add('active');const theme=opt.dataset.theme;document.body.className=theme;if(isDarkMode)document.body.classList.add('light-mode');});});
document.querySelectorAll('.tab-btn').forEach(btn=>{btn.addEventListener('click',()=>{document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));btn.classList.add('active');document.getElementById('panel-'+btn.dataset.tab).classList.add('active');});});
const grid=document.getElementById('fontGrid'),previewText=document.getElementById('previewText'),sizeRange=document.getElementById('sizeRange'),spaceRange=document.getElementById('spaceRange'),lineRange=document.getElementById('lineRange'),weightSelect=document.getElementById('weightSelect');
[sizeRange,spaceRange,lineRange,weightSelect].forEach(el=>{el.addEventListener('input',render);});
previewText.addEventListener('input',render);
function render(){const text=previewText.value||'نص تجريبي';let list=fonts.filter(f=>{if(activeFilter!=='all'&&activeFilter!==f.cat)return false;return!searchTerm||f.name.toLowerCase().includes(searchTerm.toLowerCase());});grid.innerHTML='';document.getElementById('emptyMsg').style.display=list.length?'none':'block';const size=sizeRange.value+'px',spacing=spaceRange.value+'px',lh=lineRange.value,weight=weightSelect.value;list.forEach(f=>{const card=document.createElement('div');card.className='card glass';card.innerHTML=`<button class="star-btn" data-name="${f.name}">★</button><div class="card-content"><div class="font-name">${f.name}</div><div class="font-info">${f.cat==='ar'?'ARABIC':'LATIN'}</div><div class="specimen" style="font-family:${f.family};font-size:${size};letter-spacing:${spacing};line-height:${lh};font-weight:${weight};direction:${f.cat==='ar'?'rtl':'ltr'};">${text}</div></div>`;grid.appendChild(card);});grid.querySelectorAll('.star-btn').forEach(btn=>{const name=btn.dataset.name;if(favs.has(name))btn.textContent='★';btn.addEventListener('click',()=>{favs.has(name)?favs.delete(name):favs.add(name);render();});});}
document.getElementById('filterRow').addEventListener('click',e=>{if(e.target.classList.contains('chip')){document.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));e.target.classList.add('active');activeFilter=e.target.dataset.filter;render();}});
document.getElementById('searchBox').addEventListener('input',e=>{searchTerm=e.target.value;render();});
document.getElementById('fileInput').addEventListener('change',async(e)=>{const file=e.target.files[0];if(!file)return;const buf=await file.arrayBuffer(),fam='Custom_'+file.name.replace(/[^a-zA-Z0-9]/g,'_');try{const fontFace=new FontFace(fam,buf);await fontFace.load();document.fonts.add(fontFace);fonts.unshift({name:file.name.replace(/\.[^.]+$/,''),family:`'${fam}'`,cat:'ar'});render();}catch(err){alert('خطأ في تحميل الخط!');}});
sizeRange.addEventListener('input',e=>{document.getElementById('sizeVal').textContent=e.target.value;});
spaceRange.addEventListener('input',e=>{document.getElementById('spaceVal').textContent=e.target.value;});
lineRange.addEventListener('input',e=>{document.getElementById('lineVal').textContent=e.target.value;});
render();
</script>
</body>
</html>
