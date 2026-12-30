<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#17212B">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Messenjer">
<title>Raqamli messenjer</title>
<style>
  :root{
    --bg:#0E1621;--tg-side:#17212B;--tg-hdr:#17212B;--tg-out:#2B5278;--tg-in:#182533;--tg-accent:#5288C1;
    --card:#17212B;--card2:#23303E;--txt:#F5F7FA;--mut:#8D9BA8;--line:rgba(255,255,255,.11);
    --btn1:#2B7BB9;--btn2:#1D9BF0;--gold:#F59E0B
  }
  *{box-sizing:border-box;font-family:Cambria,Georgia,"Times New Roman",serif}
  html,body{margin:0;min-height:100%;background:var(--bg);color:var(--txt);overflow-x:hidden}
  body{
    background:
      radial-gradient(circle at 12% 10%,rgba(29,155,240,.18),transparent 36%),
      radial-gradient(circle at 88% 85%,rgba(82,136,193,.16),transparent 40%),
      var(--bg);
  }
  .wrap{width:100%;max-width:480px;min-height:100dvh;margin:0 auto;display:flex;flex-direction:column;background:var(--tg-side)}
  .wrap.desktop-shell{max-width:1180px;flex-direction:row;border-left:1px solid var(--line);border-right:1px solid var(--line);box-shadow:0 24px 70px rgba(0,0,0,.55)}
  .sidebar-pane{width:380px;min-width:320px;max-width:440px;display:flex;flex-direction:column;background:var(--tg-side);border-right:1px solid var(--line);height:100dvh;overflow-y:auto}
  .chat-pane{flex:1;min-width:0;display:flex;flex-direction:column;height:100dvh;background:var(--bg);position:relative}
  .empty-chat{margin:auto;text-align:center;color:var(--mut);padding:24px;font-size:1.05rem}

  .pad{padding:20px;display:flex;flex-direction:column;gap:16px;flex:1}
  .card{background:var(--card2);border:1px solid var(--line);border-radius:16px;padding:18px;display:flex;flex-direction:column;gap:14px}
  .section-box{background:var(--card2);border:1px solid var(--line);border-radius:16px;padding:16px;display:flex;flex-direction:column;gap:14px}
  .section-title{font-size:.95rem;font-weight:700;color:#93C5FD;letter-spacing:.02em}
  .field-group{display:flex;flex-direction:column;gap:6px}
  .field-label{font-size:.92rem;color:#CBD5E1;font-weight:600}

  h1,h2,h3,p{margin:0}
  .center{align-items:center;justify-content:center;text-align:center}
  .logo{
    width:82px;height:82px;border-radius:24px;display:grid;place-items:center;
    font-size:2.2rem;font-weight:700;color:#fff;
    background:linear-gradient(135deg,#2563EB,#0EA5E9);
    box-shadow:0 14px 30px rgba(29,155,240,.35)
  }
  input,select,button,textarea{font-family:inherit;font-size:1rem;border-radius:12px;border:1px solid var(--line);outline:none}
  input,select,textarea{width:100%;padding:13px 15px;background:#0F1824;color:var(--txt)}
  .auth-inp{padding:17px 18px;font-size:1.22rem;letter-spacing:.03em;border-radius:14px;border:1px solid rgba(100,181,246,.32)}
  .auth-inp::placeholder{font-size:1.1rem;color:#8EA4BA}
  input:focus,select:focus,textarea:focus{border-color:#60A5FA}
  textarea{resize:none;min-height:46px;max-height:120px}

  button{padding:13px 16px;font-weight:700;cursor:pointer;color:#fff;background:var(--card2);transition:transform .12s,opacity .15s,background .15s;min-height:46px}
  button:active{transform:scale(.98)}
  .auth-btn{padding:15px 18px;font-size:1.12rem;min-height:54px}
  .main{background:linear-gradient(135deg,var(--btn1),var(--btn2));border:none;box-shadow:0 10px 24px rgba(29,155,240,.28)}
  .ghost{background:rgba(82,136,193,.16);border:1px solid rgba(100,181,246,.35);color:#DCEEFF}
  .gold{background:linear-gradient(135deg,#D97706,#F59E0B);color:#111827;border:none}
  .danger{background:rgba(239,68,68,.18);border:1px solid rgba(248,113,113,.45);color:#FCA5A5}
  .fit{width:auto;padding:10px 14px;min-height:40px;font-size:.95rem}

  .row{display:flex;gap:10px;align-items:center}
  .row>*{flex:1;min-width:0}
  .row>.fit{flex:0 0 auto}
  .tabs{display:flex;gap:8px;padding:10px 14px;background:var(--tg-hdr);border-bottom:1px solid var(--line)}
  .tab{flex:1;min-height:40px;padding:8px 10px;font-size:.92rem;background:transparent;color:var(--mut);border:1px solid transparent;border-radius:10px}
  .tab.active{background:rgba(82,136,193,.22);color:#E0F2FE;border-color:rgba(100,181,246,.35)}

  .tg-topbar{padding:12px 14px;background:var(--tg-hdr);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:10;gap:10px}
  .item-open{display:flex;gap:11px;align-items:center;flex:1;min-width:0;cursor:pointer}
  .list{display:flex;flex-direction:column;gap:6px;padding:10px 12px}
  .item{display:flex;gap:12px;align-items:center;text-align:left;background:transparent;border:1px solid transparent;border-radius:14px;padding:11px 12px;width:100%}
  .item:hover{background:rgba(255,255,255,.05)}
  .item.active-chat{background:rgba(82,136,193,.24);border-color:rgba(100,181,246,.35)}

  .av{width:46px;height:46px;border-radius:50%;display:grid;place-items:center;font-weight:700;font-size:1.1rem;flex:0 0 auto;background:linear-gradient(135deg,#2563EB,#0EA5E9);color:#fff;object-fit:cover}
  .av.saved{background:linear-gradient(135deg,#0EA5E9,#0284C7)}
  .av.premium-av{background:linear-gradient(135deg,#f59e0b 0%,#ec4899 52%,#8b5cf6 100%);box-shadow:0 0 0 2px rgba(251,191,36,.5),0 8px 20px rgba(236,72,153,.35)}
  .premium-badge{display:inline-flex;align-items:center;padding:1px 7px;margin-left:6px;border-radius:999px;font-size:.72rem;font-weight:700;color:#1b1202;background:linear-gradient(135deg,#fde047,#f59e0b);vertical-align:middle}
  .status-dot{display:inline-block;width:8px;height:8px;border-radius:50%;background:#22C55E;margin-right:6px;vertical-align:middle}
  .status-dot.off{background:#64748B}

  .meta{display:flex;flex-direction:column;gap:2px;min-width:0;flex:1}
  .meta b{white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-size:1rem;color:#F8FAFC}
  .sub{color:var(--mut);font-size:.86rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .err{color:#F87171;font-size:.94rem;min-height:1.3em;text-align:center}
  .ok{color:#4ADE80;font-size:.94rem;min-height:1.3em;text-align:center}

  .msgs{flex:1;min-height:0;overflow-y:auto;padding:18px 16px;display:flex;flex-direction:column;gap:10px;position:relative;z-index:1}
  .msgs::before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.08;background-image:radial-gradient(#fff 1px,transparent 1px);background-size:22px 22px;z-index:0}

  .msg{max-width:75%;padding:10px 13px;border-radius:15px;background:rgba(24,37,51,.84);backdrop-filter:blur(10px);border:1px solid rgba(255,255,255,.14);word-break:break-word;display:flex;flex-direction:column;gap:5px;position:relative;z-index:1;user-select:none}
  .msg.me{align-self:flex-end;background:linear-gradient(145deg,rgba(82,136,193,.82),rgba(43,82,120,.9));border-color:rgba(210,235,255,.28);border-bottom-right-radius:4px}
  .msg:not(.me){border-bottom-left-radius:4px}
  .msg.premium-msg{background:linear-gradient(145deg,rgba(245,158,11,.24),rgba(236,72,153,.24),rgba(139,92,246,.28));border-color:rgba(251,191,36,.5)}
  .msg-sender{display:inline-block;align-self:flex-start;font-size:.76rem;font-style:italic;color:#EFF6FF;background:rgba(14,22,33,.52);border:1px solid rgba(255,255,255,.2);border-radius:4px;padding:1px 7px;cursor:pointer}
  .msg-sender.premium-sender{background:linear-gradient(135deg,rgba(245,158,11,.36),rgba(236,72,153,.36));border-color:rgba(251,191,36,.75);color:#FEF08A}
  .msg-quote{font-size:.82rem;padding:6px 9px;border-left:3px solid #60A5FA;background:rgba(0,0,0,.22);border-radius:6px;color:#DBEAFE}
  .msg-img{max-width:240px;border-radius:10px;display:block}
  .msg-file{font-size:.86rem;color:#BAE6FD;padding:6px 10px;background:rgba(0,0,0,.24);border-radius:8px}
  .msg-meta{display:flex;gap:6px;align-items:center;justify-content:flex-end;font-size:.75rem;opacity:.82}
  .reactions{display:flex;flex-wrap:wrap;gap:5px}
  .react-pill{font-size:.78rem;padding:2px 8px;border-radius:999px;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.16)}

  .sticker-card{display:inline-flex;flex-direction:column;align-items:center;gap:4px;padding:10px 14px;border-radius:16px;background:radial-gradient(circle at 30% 20%,rgba(251,191,36,.3),rgba(236,72,153,.2) 60%,rgba(14,22,33,.48));border:1px solid rgba(251,191,36,.55);animation:stickerFloat 2.4s ease-in-out infinite}
  .sticker-glyph{font-size:2.4rem;line-height:1.1;filter:drop-shadow(0 6px 14px rgba(245,158,11,.45))}
  .sticker-label{font-size:.74rem;color:#FDE68A;letter-spacing:.03em}
  @keyframes stickerFloat{0%,100%{transform:translateY(0) rotate(-1.5deg)}50%{transform:translateY(-7px) rotate(1.5deg)}}

  .sticker-tray{display:flex;gap:8px;overflow-x:auto;padding:8px 14px;background:var(--tg-hdr);border-top:1px solid var(--line);z-index:2}
  .sticker-pick{display:flex;flex-direction:column;align-items:center;gap:2px;min-height:auto;padding:6px 10px;border-radius:12px;background:rgba(255,255,255,.06);border:1px solid rgba(251,191,36,.35);font-size:1.25rem}
  .sticker-pick span{font-size:.68rem;color:#FDE68A}

  .typing-line{padding:0 16px 6px;font-size:.84rem;color:#93C5FD;min-height:1.2em;z-index:2}
  .reply-bar{padding:8px 14px;background:rgba(23,33,43,.95);border-top:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;gap:10px;font-size:.88rem;z-index:2}
  .tg-composer{padding:10px 12px;background:var(--tg-hdr);border-top:1px solid var(--line);z-index:2}

  .ctx-backdrop,.profile-backdrop{position:fixed;inset:0;z-index:90;background:rgba(5,9,15,.72);backdrop-filter:blur(7px);display:flex;align-items:center;justify-content:center;padding:18px}
  .ctx-card{width:100%;max-width:340px;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:14px;display:flex;flex-direction:column;gap:10px;box-shadow:0 20px 50px rgba(0,0,0,.6)}
  .ctx-reacts{display:flex;justify-content:space-around;gap:6px}
  .ctx-reacts button{flex:1;min-height:42px;padding:6px;font-size:1.2rem;border-radius:12px;background:rgba(255,255,255,.08)}

  .profile-card{width:100%;max-width:360px;border-radius:20px;overflow:hidden;background:var(--card);border:1px solid rgba(255,255,255,.16);box-shadow:0 24px 60px rgba(0,0,0,.65)}
  .profile-banner{padding:24px 18px 20px;display:flex;flex-direction:column;align-items:center;gap:10px;background:linear-gradient(135deg,#1e3a5f,#2b5278)}
  .profile-banner.premium-banner{background:linear-gradient(135deg,#78350f 0%,#9d174d 50%,#4c1d95 100%)}
  .profile-photo{width:94px;height:94px;border-radius:50%;display:grid;place-items:center;font-size:2.2rem;font-weight:700;color:#fff;background:linear-gradient(135deg,#64B5F6,#2563EB);border:3px solid rgba(255,255,255,.45);object-fit:cover}
  .profile-photo.premium-photo{border-color:#FDE047;box-shadow:0 0 28px rgba(251,191,36,.55)}
  .profile-body{padding:16px 18px;display:flex;flex-direction:column;gap:10px}
  .profile-row{display:flex;justify-content:space-between;gap:10px;padding:9px 12px;border-radius:10px;background:var(--card2);border:1px solid var(--line);font-size:.94rem}
  .stories-bar{display:flex;gap:10px;overflow-x:auto;padding:10px 12px;background:var(--tg-hdr);border-bottom:1px solid var(--line)}
  .story-chip{display:flex;flex-direction:column;align-items:center;gap:4px;min-width:64px;cursor:pointer;background:transparent;border:none;padding:2px}
  .story-ring{width:52px;height:52px;border-radius:50%;padding:2px;background:linear-gradient(135deg,#f59e0b,#ec4899,#8b5cf6);display:grid;place-items:center}
  .story-ring.seen{background:rgba(148,163,184,.35)}
  .story-ring .av{width:100%;height:100%;font-size:.95rem}
  .story-lbl{font-size:.74rem;color:#E2E8F0;max-width:68px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .quick-tpls{display:flex;gap:6px;overflow-x:auto;padding:6px 12px;background:rgba(23,33,43,.92);border-top:1px solid var(--line);z-index:2}
  .tpl-btn{min-height:auto;padding:6px 10px;font-size:.78rem;border-radius:999px;background:rgba(82,136,193,.18);border:1px solid rgba(100,181,246,.35);color:#DBEAFE;white-space:nowrap}
  .msg-trans{font-size:.82rem;padding:6px 9px;border-radius:8px;background:rgba(14,165,233,.16);border:1px solid rgba(125,211,252,.35);color:#E0F2FE}
  .voice-box{display:flex;flex-direction:column;gap:4px;padding:6px 8px;border-radius:10px;background:rgba(0,0,0,.22)}
  .install-banner{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:8px 12px;margin:8px 12px 0;border-radius:12px;background:rgba(29,155,240,.16);border:1px solid rgba(100,181,246,.35);font-size:.86rem}
</style>
</head>
<body>
<div id="app"></div>
<script>
// Inline SVG icon data URL for Web App Manifest & Apple Touch Icon
const APP_ICON_SVG = "data:image/svg+xml," + encodeURIComponent(
  '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">' +
  '<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#2563EB"/><stop offset="100%" stop-color="#0EA5E9"/></linearGradient></defs>' +
  '<rect width="512" height="512" rx="120" fill="url(#g)"/>' +
  '<path fill="#fff" d="M396 132L104 244c-14 5-13 25 1 29l72 23 28 89c4 13 21 16 29 6l40-49 77 56c11 8 27 2 30-11l45-226c3-14-10-26-24-21zM214 287l142-92-116 116-5 47-21-71z"/>' +
  '</svg>'
);

function setupPWA() {
  try {
    // Apple touch icon
    const appleIcon = document.createElement('link');
    appleIcon.rel = 'apple-touch-icon';
    appleIcon.href = APP_ICON_SVG;
    document.head.appendChild(appleIcon);

    // Dynamic Web App Manifest
    const manifest = {
      name: 'Raqamli messenjer',
      short_name: 'Messenjer',
      start_url: './',
      scope: './',
      display: 'standalone',
      orientation: 'portrait-primary',
      background_color: '#0E1621',
      theme_color: '#17212B',
      icons: [
        { src: APP_ICON_SVG, sizes: '192x192', type: 'image/svg+xml', purpose: 'any' },
        { src: APP_ICON_SVG, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
      ]
    };
    const blob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
    const manifestUrl = URL.createObjectURL(blob);
    const link = document.createElement('link');
    link.rel = 'manifest';
    link.href = manifestUrl;
    document.head.appendChild(link);

    // Service Worker for offline shell caching (only over http/https)
    if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost' || location.hostname === '127.0.0.1')) {
      const swCode = `
        const CACHE = 'rm-tg-pwa-v1';
        self.addEventListener('install', e => {
          e.waitUntil(caches.open(CACHE).then(c => c.addAll(['./'])).catch(() => {}));
          self.skipWaiting();
        });
        self.addEventListener('activate', e => {
          e.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))));
          self.clients.claim();
        });
        self.addEventListener('fetch', e => {
          if (e.request.method !== 'GET') return;
          e.respondWith(
            caches.match(e.request).then(cached => cached || fetch(e.request).then(res => {
              const copy = res.clone();
              caches.open(CACHE).then(c => c.put(e.request, copy)).catch(() => {});
              return res;
            }).catch(() => cached))
          );
        });
      `;
      const swBlob = new Blob([swCode], { type: 'application/javascript' });
      const swUrl = URL.createObjectURL(swBlob);
      navigator.serviceWorker.register(swUrl).catch(() => {});
    }
  } catch (e) {}
}

let deferredInstallPrompt = null;
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredInstallPrompt = e;
  if (me) render();
});
window.addEventListener('appinstalled', () => {
  deferredInstallPrompt = null;
  if (me) render();
});

const DB_KEY = 'rm_tg_db_v3';
const SES_KEY = 'rm_tg_ses_v3';
const PRES_KEY = 'rm_tg_pres_v3';
const bc = ('BroadcastChannel' in window) ? new BroadcastChannel('rm_tg_sync_v3') : null;

const WALLPAPERS = [
  { id: 'w1', name: 'Midnight', css: 'linear-gradient(160deg,#0f172a,#1e1b4b)' },
  { id: 'w2', name: 'Velvet', css: 'linear-gradient(160deg,#2e1065,#831843)' },
  { id: 'w3', name: 'Aurora', css: 'linear-gradient(160deg,#0f766e,#312e81)' },
  { id: 'w4', name: 'Sunset', css: 'linear-gradient(160deg,#7c2d12,#be185d)' },
  { id: 'w5', name: 'Cyber', css: 'linear-gradient(160deg,#0369a1,#6d28d9)' },
  { id: 'w6', name: 'Rose', css: 'linear-gradient(160deg,#4c0519,#9d174d)' }
];

const REACTIONS = ['👍', '❤️', '🔥', '😂'];
const PREMIUM_STICKERS = [
  { id: 'st_crown', glyph: '👑', label: 'VIP Qirol' },
  { id: 'st_rocket', glyph: '🚀', label: 'Turbo' },
  { id: 'st_gem', glyph: '💎', label: 'Olmos' },
  { id: 'st_fire', glyph: '⚡', label: 'Yashin' },
  { id: 'st_star', glyph: '🌟', label: 'Yulduz' }
];

const QUICK_TEMPLATES = [
  'Assalomu ALeykum!',
  'Vaaleykum assalom!',
  'Yaxshimisiz?',
  'Raxmat!!!',
  'Insha Alloh',
  'Masha Alloh',
  'Hop',
  'Rahmat, qabul qildim!',
  'Hozir ko‘rib chiqyapman.',
  '5 daqiqada bog‘lanaman.',
  'Ma’lumot uchun tashakkur!'
];

const TRANSLATE_DICT = {
  salom: { en: 'Hello', ru: 'Привет' },
  rahmat: { en: 'Thank you', ru: 'Спасибо' },
  yaxshi: { en: 'Good / OK', ru: 'Хорошо' },
  qandaysiz: { en: 'How are you?', ru: 'Как дела?' },
  ha: { en: 'Yes', ru: 'Да' },
  yoq: { en: 'No', ru: 'Нет' }
};

const seedUsers = {
  '77777': { id: '77777', name: 'ADMIN', username: 'admin', pinHash: '', legacyPin: '20006', p: true, photo: '', phone: '+998900000000', wallpaper: 'w1', privacy: 'everyone', twoFaEnabled: false, defaultTab: 'all', statusText: 'Tizim nazorati', savedAccounts: [] },
  '81461': { id: '81461', name: 'Otabek', username: 'otabek', pinHash: '', legacyPin: '12345', p: true, photo: '', phone: '+998901234567', wallpaper: 'w2', privacy: 'everyone', twoFaEnabled: false, defaultTab: 'all', statusText: 'Online • Premium', savedAccounts: ['77777', '92310'] },
  '92310': { id: '92310', name: 'Aziza', username: 'aziza', pinHash: '', legacyPin: '54321', p: false, photo: '', phone: '+998937654321', wallpaper: 'w1', privacy: 'everyone', twoFaEnabled: false, defaultTab: 'all', statusText: 'Aloqada', savedAccounts: [] }
};

function el(tag, text = '', cls = '', onClick = null) {
  const node = document.createElement(tag);
  if (text) node.textContent = text;
  if (cls) node.className = cls;
  if (onClick) node.onclick = onClick;
  return node;
}

function chatKey(a, b) {
  return [String(a), String(b)].sort().join('__');
}

function isValidUzbPhone(v) {
  return /^\+998\d{9}$/.test(String(v || '').trim());
}

function normalizePhone(v) {
  return String(v || '').replace(/\s+/g, '').trim();
}

function canAccessAccount(actor, target) {
  if (!actor || !target) return false;
  if (actor.id === target.id) return true;
  if (target.id === '77777' && actor.id !== '77777') return false;
  const aPhone = normalizePhone(actor.phone);
  const tPhone = normalizePhone(target.phone);
  return Boolean(aPhone && tPhone && aPhone === tPhone);
}

async function sha256(str) {
  const data = new TextEncoder().encode(String(str || ''));
  const buf = await crypto.subtle.digest('SHA-256', data);
  return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2, '0')).join('');
}

function normalizeUser(u, fallback = {}) {
  return {
    id: String(u.id),
    name: u.name || fallback.name || 'Foydalanuvchi',
    username: (u.username || '').toLowerCase().replace(/^@+/, ''),
    pinHash: u.pinHash || '',
    legacyPin: u.legacyPin || u.pin || '',
    p: Boolean(u.p),
    photo: u.photo || '',
    phone: u.phone || '',
    wallpaper: u.wallpaper || 'w1',
    privacy: u.privacy || 'everyone',
    twoFaEnabled: Boolean(u.twoFaEnabled),
    defaultTab: u.defaultTab || 'all',
    statusText: u.statusText || (u.p ? 'Premium faol' : 'Onlayn'),
    savedAccounts: Array.isArray(u.savedAccounts) ? u.savedAccounts : []
  };
}

function loadDB() {
  try {
    const raw = JSON.parse(localStorage.getItem(DB_KEY) || 'null');
    if (raw && raw.users) {
      Object.keys(raw.users).forEach(k => { raw.users[k] = normalizeUser(raw.users[k], seedUsers[k]); });
      raw.chats = raw.chats || {};
      raw.contacts = raw.contacts || {};
      raw.sessions = raw.sessions || {};
      raw.stories = raw.stories || {};
      return raw;
    }
  } catch (e) {}
  return { users: structuredClone(seedUsers), chats: {}, contacts: {}, sessions: {}, stories: {} };
}

let db = loadDB();
let me = null;
let activeTab = 'all';
let activeChat = null;
let forwardDraft = null;

const deviceId = 'dev_' + (localStorage.getItem('rm_dev_id') || (() => {
  const id = Math.random().toString(36).slice(2, 10);
  localStorage.setItem('rm_dev_id', id);
  return id;
})());

function save() {
  try {
    localStorage.setItem(DB_KEY, JSON.stringify(db));
    if (bc) bc.postMessage({ type: 'db_update', ts: Date.now() });
  } catch (e) {}
}

function readPresence() {
  try { return JSON.parse(localStorage.getItem(PRES_KEY) || '{}'); } catch (e) { return {}; }
}

function writePresence() {
  if (!me) return;
  const p = readPresence();
  p[me.id] = Date.now();
  try { localStorage.setItem(PRES_KEY, JSON.stringify(p)); } catch (e) {}
}

function isUserOnline(uid) {
  const p = readPresence();
  return Boolean(p[uid] && (Date.now() - p[uid] < 25000));
}

function registerDeviceSession(uid) {
  db.sessions[uid] = db.sessions[uid] || [];
  const existing = db.sessions[uid].find(s => s.deviceId === deviceId);
  if (existing) existing.lastActive = Date.now();
  else db.sessions[uid].push({ deviceId, label: navigator.platform || 'Brauzer', lastActive: Date.now() });
}

function saveSession() {
  try {
    localStorage.setItem(SES_KEY, JSON.stringify({ uid: me ? me.id : null }));
  } catch (e) {}
}

function makeAvatar(u) {
  if (!u) return el('div', '?', 'av');
  if (u.photo) {
    const img = document.createElement('img');
    img.src = u.photo;
    img.className = 'av' + (u.p ? ' premium-av' : '');
    return img;
  }
  const initials = (u.name || '?').trim().slice(0, 2).toUpperCase();
  return el('div', initials, 'av' + (u.p ? ' premium-av' : ''));
}

function makeMeta(title, sub, uid = null) {
  const m = el('div', '', 'meta');
  const b = el('b', title);
  const u = uid ? db.users[uid] : null;
  if (u && u.p) b.append(el('span', 'PREMIUM', 'premium-badge'));
  const s = el('span', sub || '', 'sub');
  if (uid) {
    const dot = el('span', '', 'status-dot' + (isUserOnline(uid) ? '' : ' off'));
    s.prepend(dot);
  }
  m.append(b, s);
  return m;
}

function openUserProfileModal(uid) {
  const u = db.users[uid];
  if (!u) return;
  const prev = document.querySelector('.profile-backdrop');
  if (prev) prev.remove();

  const backdrop = el('div', '', 'profile-backdrop');
  backdrop.onclick = e => { if (e.target === backdrop) backdrop.remove(); };

  const card = el('div', '', 'profile-card');
  const banner = el('div', '', 'profile-banner' + (u.p ? ' premium-banner' : ''));
  const photo = u.photo ? document.createElement('img') : el('div', (u.name || '?').slice(0, 2).toUpperCase(), 'profile-photo' + (u.p ? ' premium-photo' : ''));
  if (u.photo) {
    photo.src = u.photo;
    photo.className = 'profile-photo' + (u.p ? ' premium-photo' : '');
  }
  banner.append(photo, el('h2', u.name));
  if (u.p) banner.append(el('span', 'PREMIUM', 'premium-badge'));

  const body = el('div', '', 'profile-body');
  const rows = [
    ['ID raqam', u.id],
    ['Username', u.username ? '@' + u.username : 'Kiritilmagan'],
    ['Holat', u.statusText || (isUserOnline(u.id) ? 'Onlayn' : 'Oflayn')],
    ['Telefon', u.phone || 'Yashirin']
  ];
  rows.forEach(([k, v]) => {
    const r = el('div', '', 'profile-row');
    r.append(el('span', k, 'sub'), el('strong', v));
    body.append(r);
  });

  if (me && u.id !== me.id) {
    body.append(el('button', 'Xabar yozish', 'main', () => {
      activeChat = { mode: 'chat', key: chatKey(me.id, u.id), title: u.name, opts: { peerId: u.id } };
      backdrop.remove();
      render();
    }));
  }
  body.append(el('button', 'Yopish', 'ghost', () => backdrop.remove()));

  card.append(banner, body);
  backdrop.append(card);
  document.body.append(backdrop);
}

function copyToClipboard(txt, onDone) {
  try {
    const ta = document.createElement('textarea');
    ta.value = txt;
    ta.style.position = 'fixed';
    ta.style.opacity = '0';
    document.body.append(ta);
    ta.select();
    document.execCommand('copy');
    ta.remove();
    if (onDone) onDone();
  } catch (e) {}
}

function translateTextMock(txt, lang = 'en') {
  const clean = (txt || '').trim();
  if (!clean) return '';
  const words = clean.split(/\s+/).map(w => {
    const k = w.toLowerCase().replace(/[^a-zа-яёo‘g‘shch’]/gi, '');
    const entry = TRANSLATE_DICT[k];
    return entry ? entry[lang] : w;
  });
  return `[${lang.toUpperCase()}] ${words.join(' ')}`;
}

function openStoryModal(uid, stealth = false) {
  const u = db.users[uid];
  if (!u) return;
  const st = (db.stories && db.stories[uid]) || {
    text: u.p ? `${u.name}ning eksklyuziv Premium hikoyasi ✨` : `${u.name}ning hikoyasi`,
    ts: Date.now(),
    viewers: []
  };
  if (!stealth && me && uid !== me.id) {
    st.viewers = Array.from(new Set([...(st.viewers || []), me.id]));
    db.stories[uid] = st;
    save();
  }
  const prev = document.querySelector('.profile-backdrop');
  if (prev) prev.remove();
  const backdrop = el('div', '', 'profile-backdrop');
  backdrop.onclick = e => { if (e.target === backdrop) backdrop.remove(); };
  const card = el('div', '', 'profile-card');
  const banner = el('div', '', 'profile-banner' + (u.p ? ' premium-banner' : ''));
  banner.append(
    el('h2', u.name),
    el('span', stealth ? 'Yashirin ko‘rish yoqilgan 🕵️' : 'Hikoya', 'sub'),
    el('p', st.text)
  );
  const body = el('div', '', 'profile-body');
  if (me && uid === me.id) {
    const inp = el('input'); inp.placeholder = 'Yangi hikoya matni...'; inp.value = st.text;
    body.append(inp, el('button', 'Hikoyani yangilash', 'main', () => {
      db.stories[me.id] = { text: inp.value.trim() || 'Yangilangan hikoya', ts: Date.now(), viewers: st.viewers || [] };
      save();
      backdrop.remove();
      render();
    }));
  }
  body.append(el('div', `Ko‘rganlar: ${(st.viewers || []).length} ta`, 'sub'), el('button', 'Yopish', 'ghost', () => backdrop.remove()));
  card.append(banner, body);
  backdrop.append(card);
  document.body.append(backdrop);
}

function openMessageMenu(key, msg, onRefresh) {
  const prev = document.querySelector('.ctx-backdrop');
  if (prev) prev.remove();
  const backdrop = el('div', '', 'ctx-backdrop');
  backdrop.onclick = e => { if (e.target === backdrop) backdrop.remove(); };

  const card = el('div', '', 'ctx-card');
  card.append(el('b', `«${msg.n || msg.from}» xabari`));

  const reacts = el('div', '', 'ctx-reacts');
  REACTIONS.forEach(em => {
    reacts.append(el('button', em, '', () => {
      msg.reactions = msg.reactions || {};
      msg.reactions[em] = (msg.reactions[em] || 0) + 1;
      save();
      backdrop.remove();
      onRefresh();
    }));
  });
  card.append(reacts);

  card.append(el('button', 'Nusxalash', 'ghost', () => {
    copyToClipboard(msg.text || msg.transcript || (msg.sticker ? msg.sticker.label : ''), () => {
      backdrop.remove();
      onRefresh();
    });
  }));

  if (msg.text) {
    const trRow = el('div', '', 'row');
    trRow.append(
      el('button', 'EN Tarjima', 'ghost fit', () => {
        if (!me.p) return;
        msg.translation = translateTextMock(msg.text, 'en');
        save(); backdrop.remove(); onRefresh();
      }),
      el('button', 'RU Tarjima', 'ghost fit', () => {
        if (!me.p) return;
        msg.translation = translateTextMock(msg.text, 'ru');
        save(); backdrop.remove(); onRefresh();
      })
    );
    card.append(trRow);
  }

  card.append(el('button', 'Javob berish', 'ghost', () => {
    backdrop.remove();
    window.__setReplyDraft && window.__setReplyDraft({ id: msg.id, n: msg.n || msg.from, text: msg.text || (msg.sticker ? msg.sticker.label : '📎 Fayl') });
  }));

  card.append(el('button', 'Yo‘naltirish', 'ghost', () => {
    forwardDraft = { n: msg.n || msg.from, text: msg.text || '', sticker: msg.sticker || null, attachment: msg.attachment || null };
    backdrop.remove();
    onRefresh();
  }));

  if (msg.from === me.id && !msg.sticker) {
    card.append(el('button', 'Tahrirlash', 'ghost', () => {
      const ta = document.createElement('textarea');
      ta.value = msg.text || '';
      const saveBtn = el('button', 'Saqlash', 'main', () => {
        msg.text = ta.value.trim();
        msg.edited = true;
        save();
        backdrop.remove();
        onRefresh();
      });
      card.replaceChildren(el('b', 'Xabarni tahrirlash'), ta, saveBtn);
    }));
  }

  card.append(el('button', 'O‘chirish', 'danger', () => {
    const oneSide = el('button', 'Bir taraflama o‘chirish', 'ghost', () => {
      msg.deletedFor = Array.from(new Set([...(msg.deletedFor || []), me.id]));
      save();
      backdrop.remove();
      onRefresh();
    });
    const twoSide = el('button', 'Ikki taraflama o‘chirish', 'danger', () => {
      db.chats[key] = (db.chats[key] || []).filter(m => m.id !== msg.id);
      save();
      backdrop.remove();
      onRefresh();
    });
    card.replaceChildren(el('b', 'Qanday o‘chirilsin?'), oneSide, twoSide, el('button', 'Bekor qilish', 'ghost', () => backdrop.remove()));
  }));

  backdrop.append(card);
  document.body.append(backdrop);
}

function loginScreen() {
  const idInp = el('input'); idInp.placeholder = 'ID raqam (masalan: 81461)'; idInp.className = 'auth-inp'; idInp.inputMode = 'numeric';
  const pinInp = el('input'); pinInp.type = 'password'; pinInp.placeholder = 'Parol / PIN (5 xonali)'; pinInp.className = 'auth-inp'; pinInp.inputMode = 'numeric';
  const err = el('div', '', 'err');

  async function submitLogin() {
    err.textContent = '';
    const uid = idInp.value.trim();
    const pin = pinInp.value.trim();
    const u = db.users[uid];
    if (!u) { err.textContent = 'Bunday ID topilmadi.'; return; }
    const h = await sha256(pin);
    const ok = (u.pinHash && u.pinHash === h) || (u.legacyPin && u.legacyPin === pin);
    if (!ok) { err.textContent = 'ID yoki parol noto‘g‘ri.'; return; }
    if (!u.pinHash) u.pinHash = h;
    u.legacyPin = '';
    me = u;
    activeTab = me.defaultTab || 'all';
    registerDeviceSession(u.id);
    save();
    saveSession();
    writePresence();
    render();
  }

  const row = el('div', '', 'row');
  row.append(
    el('button', 'Yangi ID olish', 'ghost', registerScreen),
    el('button', 'ID ni unutdim', 'ghost', recoverScreen)
  );

  const card = el('div', '', 'card');
  card.append(
    el('div', '✈', 'logo'),
    el('h1', 'Raqamli messenjer'),
    el('p', 'ID va parol orqali kiring', 'sub'),
    idInp, pinInp,
    el('button', 'Kirish', 'main auth-btn', submitLogin),
    row,
    err
  );

  const wrap = el('div', '', 'wrap');
  const pad = el('div', '', 'pad center');
  pad.append(card);
  wrap.append(pad);
  document.getElementById('app').replaceChildren(wrap);
}

function registerScreen() {
  const nameInp = el('input'); nameInp.placeholder = 'Ismingiz';
  const userInp = el('input'); userInp.placeholder = 'Foydalanuvchi nomi (@username)';
  const phoneInp = el('input'); phoneInp.placeholder = '+998901234567'; phoneInp.value = '+998';
  const pinInp = el('input'); pinInp.type = 'password'; pinInp.placeholder = '5 xonali PIN'; pinInp.maxLength = 5; pinInp.inputMode = 'numeric';
  const err = el('div', '', 'err');

  const card = el('div', '', 'card');
  card.append(
    el('h2', 'Yangi ID olish'),
    nameInp, userInp, phoneInp, pinInp,
    el('button', 'Ro‘yxatdan o‘tish', 'main', async () => {
      const name = nameInp.value.trim();
      const username = userInp.value.trim().toLowerCase().replace(/^@+/, '');
      const phone = phoneInp.value.trim().replace(/\s+/g, '');
      const pin = pinInp.value.trim();
      if (!name || !/^\d{5}$/.test(pin)) { err.textContent = 'Ism va 5 xonali PIN kiriting.'; return; }
      if (!isValidUzbPhone(phone)) { err.textContent = 'Telefon faqat +998 bilan boshlanishi kerak (+998XXXXXXXXX).'; return; }
      let newId = String(Math.floor(10000 + Math.random() * 90000));
      while (db.users[newId]) newId = String(Math.floor(10000 + Math.random() * 90000));
      const u = normalizeUser({ id: newId, name, username, phone, pinHash: await sha256(pin), p: false });
      db.users[newId] = u;
      me = u;
      registerDeviceSession(newId);
      save();
      saveSession();
      render();
    }),
    el('button', 'Orqaga', 'ghost', loginScreen),
    err
  );
  const wrap = el('div', '', 'wrap');
  const pad = el('div', '', 'pad center');
  pad.append(card);
  wrap.append(pad);
  document.getElementById('app').replaceChildren(wrap);
}

function recoverScreen() {
  const phoneInp = el('input'); phoneInp.placeholder = '+998901234567'; phoneInp.value = '+998';
  const out = el('div', '', 'ok');
  const card = el('div', '', 'card');
  card.append(
    el('h2', 'ID ni tiklash'),
    phoneInp,
    el('button', 'Topish', 'main', () => {
      const ph = phoneInp.value.trim().replace(/\s+/g, '');
      if (!isValidUzbPhone(ph)) { out.textContent = '+998XXXXXXXXX formatida kiriting.'; return; }
      const found = Object.values(db.users).find(u => u.phone === ph);
      out.textContent = found ? `Sizning ID: ${found.id}` : 'Bu raqam topilmadi.';
    }),
    el('button', 'Orqaga', 'ghost', loginScreen),
    out
  );
  const wrap = el('div', '', 'wrap');
  const pad = el('div', '', 'pad center');
  pad.append(card);
  wrap.append(pad);
  document.getElementById('app').replaceChildren(wrap);
}

function buildSidebar() {
  const pane = el('div', '', 'sidebar-pane');
  const top = el('div', '', 'tg-topbar row');
  const meBtn = el('div', '', 'item-open', () => openUserProfileModal(me.id));
  meBtn.append(makeAvatar(me), makeMeta(me.name, `ID: ${me.id}${me.username ? ' • @' + me.username : ''}`, me.id));
  top.append(meBtn);
  if (me.id === '77777') top.append(el('button', 'Admin', 'gold fit', () => { activeChat = { mode: 'admin' }; render(); }));
  top.append(el('button', '⚙', 'ghost fit', () => { activeChat = { mode: 'settings' }; render(); }));
  top.append(el('button', 'Chiqish', 'ghost fit', () => { me = null; activeChat = null; saveSession(); render(); }));
  pane.append(top);

  const searchWrap = el('div', '', 'pad');
  searchWrap.style.padding = '10px 12px 6px';
  searchWrap.style.flex = '0 0 auto';
  const qInp = el('input');
  qInp.placeholder = 'Ism, ID, @username yoki xabar bo‘yicha qidir...';
  searchWrap.append(qInp);
  pane.append(searchWrap);

  const tabs = el('div', '', 'tabs');
  [['all', 'Barchasi'], ['dm', 'Shaxsiy'], ['unread', 'O‘qilmagan'], ['saved', 'Saqlangan']].forEach(([id, lbl]) => {
    const b = el('button', lbl, 'tab' + (activeTab === id ? ' active' : ''), () => { activeTab = id; render(); });
    tabs.append(b);
  });
  pane.append(tabs);

  const storiesBar = el('div', '', 'stories-bar');
  Object.values(db.users).forEach(u => {
    const st = db.stories && db.stories[u.id];
    const seen = st && Array.isArray(st.viewers) && st.viewers.includes(me.id);
    const chip = el('button', '', 'story-chip', () => openStoryModal(u.id, Boolean(me.p && u.id !== me.id)));
    const ring = el('div', '', 'story-ring' + (seen ? ' seen' : ''));
    ring.append(makeAvatar(u));
    chip.append(ring, el('span', u.id === me.id ? 'Sizning' : u.name, 'story-lbl'));
    storiesBar.append(chip);
  });
  pane.append(storiesBar);

  // PWA install prompt banner (when supported by browser)
  if (deferredInstallPrompt) {
    const banner = el('div', '', 'install-banner');
    banner.append(
      el('span', '📱 Ilovani telefonga/kompyuterga o‘rnating'),
      el('button', 'O‘rnatish', 'main fit', async () => {
        try {
          deferredInstallPrompt.prompt();
          await deferredInstallPrompt.userChoice;
        } catch (e) {}
        deferredInstallPrompt = null;
        render();
      })
    );
    pane.append(banner);
  }

  const list = el('div', '', 'list');
  Object.values(db.users).forEach(u => {
    const r = el('div', '', 'item');
    r.append(
      makeAvatar(u),
      makeMeta(u.name, `ID: ${u.id}${u.username ? ' • @' + u.username : ''}`, u.id),
      el('button', u.p ? 'Premium ✓' : 'Premium berish', u.p ? 'gold fit' : 'ghost fit', () => {
        u.p = !u.p;
        if (me.id === u.id) me.p = u.p;
        save();
        render();
      })
    );
    list.append(r);
  });
  pane.append(list);
  return pane;
}

function render() {
  if (!me) { loginScreen(); return; }
  if (activeChat && activeChat.mode === 'admin' && me.id !== '77777') {
    activeChat = null;
  }
  const isDesk = window.innerWidth >= 900;
  const wrap = el('div', '', 'wrap' + (isDesk ? ' desktop-shell' : ''));
  const sidebar = buildSidebar();

  if (isDesk) {
    wrap.append(sidebar);
    if (!activeChat) {
      const emp = el('div', '', 'chat-pane');
      emp.append(el('div', 'Suhbatni tanlang yoki qidiruvdan foydalaning', 'empty-chat'));
      wrap.append(emp);
    } else if (activeChat.mode === 'settings') {
      wrap.append(buildSettingsPane());
    } else if (activeChat.mode === 'admin') {
      wrap.append(buildAdminPane());
    } else {
      wrap.append(buildChatPane(activeChat.key, activeChat.title, activeChat.opts));
    }
  } else {
    if (!activeChat) {
      wrap.append(sidebar);
    } else if (activeChat.mode === 'settings') {
      const p = buildSettingsPane();
      p.firstChild.prepend(el('button', '‹ Orqaga', 'ghost fit', () => { activeChat = null; render(); }));
      wrap.append(p);
    } else if (activeChat.mode === 'admin') {
      const p = buildAdminPane();
      p.firstChild.prepend(el('button', '‹ Orqaga', 'ghost fit', () => { activeChat = null; render(); }));
      wrap.append(p);
    } else {
      const p = buildChatPane(activeChat.key, activeChat.title, activeChat.opts);
      p.firstChild.prepend(el('button', '‹ Orqaga', 'ghost fit', () => { activeChat = null; render(); }));
      wrap.append(p);
    }
  }
  document.getElementById('app').replaceChildren(wrap);
}

window.addEventListener('resize', () => { if (me) render(); });
window.addEventListener('storage', e => {
  if (e.key === DB_KEY) { db = loadDB(); if (me && db.users[me.id]) me = db.users[me.id]; if (me) render(); }
});
if (bc) bc.onmessage = () => { db = loadDB(); if (me && db.users[me.id]) me = db.users[me.id]; if (me) render(); };

setInterval(() => { if (me) writePresence(); }, 10000);

(function init() {
  setupPWA();
  try {
    const ses = JSON.parse(localStorage.getItem(SES_KEY) || 'null');
    if (ses && ses.uid && db.users[ses.uid]) {
      me = db.users[ses.uid];
      activeTab = me.defaultTab || 'all';
      registerDeviceSession(me.id);
      writePresence();
    }
  } catch (e) {}
  render();
})();
</script>
</body>
</html>
