<!DOCTYPE html>  
<html lang="ja">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />  
  <title>CAR GO‼ ベータ版 — 軽貨物リアルタイム配車＆フリート管理</title>  
  
  <!-- iOS / PWA メタタグ -->  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />  
  <meta name="apple-mobile-web-app-title" content="CAR GO‼" />  
  <meta name="mobile-web-app-capable" content="yes" />  
  <meta name="theme-color" content="#ffffff" id="meta-theme-color" />  
  
  <!-- SVGアイコンをData URI化してApple Touch Icon / Faviconに設定 -->  
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='[http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='38' fill='%230f172a'/%3E%3Crect x='24' y='52' width='84' height='54](http://www.w3.org/2000/svg'%20viewBox='0%200%20180%20180'%3E%3Crect%20width='180'%20height='180'%20rx='38'%20fill='%230f172a'/%3E%3Crect%20x='24'%20y='52'%20width='84'%20height='54)' rx='10' fill='%23ffffff'/%3E%3Cpath d='M108 66h24l18 20v20h-42V66z' fill='%23e2e8f0'/%3E%3Crect x='115' y='73' width='16' height='14' rx='3' fill='%230f172a'/%3E%3Ccircle cx='52' cy='112' r='14' fill='%23f97316'/%3E%3Ccircle cx='128' cy='112' r='14' fill='%23f97316'/%3E%3Ctext x='90' y='152' text-anchor='middle' font-family='sans-serif' font-weight='900' font-size='24' fill='%23ffffff'%3ECAR GO%E2%80%BC%3C/text%3E%3C/svg%3E" />  
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='[http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%230f172a'/%3E%3Cpath d='M10 22h28v18H10zm28 5h8l7 7v6h-15V27z' fill='%23ffffff](http://www.w3.org/2000/svg'%20viewBox='0%200%2064%2064'%3E%3Crect%20width='64'%20height='64'%20rx='14'%20fill='%230f172a'/%3E%3Cpath%20d='M10%2022h28v18H10zm28%205h8l7%207v6h-15V27z'%20fill='%23ffffff)'/%3E%3Ccircle cx='19' cy='43' r='5' fill='%23f97316'/%3E%3Ccircle cx='45' cy='43' r='5' fill='%23f97316'/%3E%3C/svg%3E" />  
  
  <script src="https://cdn.tailwindcss.com"></script>  
  <script>  
    tailwind.config = {  
      darkMode: 'class',  
      theme: {  
        extend: {  
          colors: {  
            brand: {  
              50: '#fff7ed',  
              100: '#ffedd5',  
              500: '#f97316',  
              600: '#ea580c',  
              700: '#c2410c',  
            }  
          }  
        }  
      }  
    };  
  </script>  
  
  <style>  
    :root {  
      --sat: env(safe-area-inset-top, 0px);  
      --sab: env(safe-area-inset-bottom, 0px);  
    }  
    html, body {  
      height: 100%;  
      -webkit-tap-highlight-color: transparent;  
      overscroll-behavior-y: none;  
    }  
    .safe-top {  
      padding-top: calc(0.5rem + var(--sat));  
    }  
    .safe-bottom {  
      padding-bottom: calc(0.5rem + var(--sab));  
    }  
    .map-grid-light {  
      background-color: #f8fafc;  
      background-image:  
        linear-gradient(to right, rgba(148, 163, 184, 0.16) 1px, transparent 1px),  
        linear-gradient(to bottom, rgba(148, 163, 184, 0.16) 1px, transparent 1px),  
        radial-gradient(circle at 22% 28%, rgba(249, 115, 22, 0.08), transparent 40%),  
        radial-gradient(circle at 78% 68%, rgba(16, 185, 129, 0.08), transparent 42%);  
      background-size: 28px 28px, 28px 28px, 100% 100%, 100% 100%;  
    }  
    .dark .map-grid-light {  
      background-color: #0b1120;  
      background-image:  
        linear-gradient(to right, rgba(51, 65, 85, 0.35) 1px, transparent 1px),  
        linear-gradient(to bottom, rgba(51, 65, 85, 0.35) 1px, transparent 1px),  
        radial-gradient(circle at 22% 28%, rgba(249, 115, 22, 0.14), transparent 42%),  
        radial-gradient(circle at 78% 68%, rgba(16, 185, 129, 0.12), transparent 42%);  
      background-size: 28px 28px, 28px 28px, 100% 100%, 100% 100%;  
    }  
    @keyframes radarPulse {  
      0% { transform: scale(0.75); opacity: 0.75; }  
      100% { transform: scale(2.1); opacity: 0; }  
    }  
    .radar-ring {  
      animation: radarPulse 1.8s cubic-bezier(0, 0, 0.2, 1) infinite;  
    }  
  </style>  
</head>  
<body class="bg-white text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 select-none">  
  <div id="app" class="min-h-screen flex flex-col max-w-md mx-auto bg-white dark:bg-slate-950 shadow-xl border-x border-slate-200/80 dark:border-slate-800/80 relative">  
  
    <!-- ヘッダー -->  
    <header class="sticky top-0 z-30 safe-top bg-white/95 dark:bg-slate-950/95 backdrop-blur border-b border-slate-200 dark:border-slate-800 px-3.5 pb-2.5">  
      <div class="flex items-center justify-between gap-2">  
        <!-- ロゴ -->  
        <div class="flex items-center gap-2 min-w-0">  
          <div class="w-9 h-9 rounded-xl bg-slate-900 dark:bg-white flex items-center justify-center shrink-0 shadow-sm">  
            <svg class="w-6 h-6" viewBox="0 0 36 36" fill="none">  
              <rect x="3" y="10" width="18" height="12" rx="2.5" class="fill-white dark:fill-slate-900" />  
              <path d="M21 13h5l4 4.5V22h-9v-9z" class="fill-slate-200 dark:fill-slate-700" />  
              <circle cx="9.5" cy="24" r="3" fill="#f97316" />  
              <circle cx="25.5" cy="24" r="3" fill="#f97316" />  
            </svg>  
          </div>  
          <div class="leading-tight truncate">  
            <div class="flex items-center gap-1.5">  
              <span class="font-black tracking-tight text-base text-slate-900 dark:text-white">CAR GO‼</span>  
              <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-brand-100 text-brand-700 dark:bg-brand-500/20 dark:text-brand-300">BETA</span>  
            </div>  
            <p class="text-[10px] text-slate-500 dark:text-slate-400 truncate" id="header-subtext">軽貨物リアルタイム配車＆フリート管理</p>  
          </div>  
        </div>  
  
        <!-- 右側アクション：iPhoneベータ追加案内・ナイトモード -->  
        <div class="flex items-center gap-1.5 shrink-0">  
          <button  
            id="btn-open-install"  
            type="button"  
            class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-brand-500 hover:bg-brand-600 active:scale-95 text-white transition shadow-sm"  
          >  
            iPhone追加  
          </button>  
          <button  
            id="btn-toggle-theme"  
            type="button"  
            aria-label="ナイトモード切替"  
            class="w-8 h-8 rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-900 flex items-center justify-center text-slate-700 dark:text-amber-300 active:scale-95 transition"  
          >  
            <span id="theme-icon">🌙</span>  
          </button>  
        </div>  
      </div>  
  
      <!-- スタンドアロン（ホーム画面起動）検出バナー -->  
      <div id="standalone-banner" class="hidden mt-2 px-2.5 py-1 rounded-lg bg-emerald-50 dark:bg-emerald-950/50 border border-emerald-200 dark:border-emerald-800 text-[11px] font-semibold text-emerald-800 dark:text-emerald-300 flex items-center justify-between">  
        <span>📱 iPhoneホーム画面アプリとして起動中</span>  
        <span class="text-[10px] opacity-80">v0.9-beta</span>  
      </div>  
    </header>  
  
    <!-- メインコンテンツ領域 -->  
    <main id="main-content" class="flex-1 overflow-y-auto pb-24 px-3.5 pt-3 space-y-3.5"></main>  
  
    <!-- トースト通知 -->  
    <div id="toast" class="pointer-events-none fixed left-1/2 -translate-x-1/2 bottom-20 z-50 max-w-[90vw] w-max px-4 py-2.5 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-xs font-bold shadow-lg opacity-0 translate-y-2 transition-all duration-200"></div>  
  
    <!-- 下部固定タブバー（iPhone片手操作＆3モード連動） -->  
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-md z-30 safe-bottom bg-white/95 dark:bg-slate-950/95 backdrop-blur border-t border-slate-200 dark:border-slate-800 px-2 pt-1.5">  
      <div class="grid grid-cols-3 gap-1">  
        <button data-tab="shipper" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-xs font-bold transition">  
          <span class="text-base leading-none mb-1">📦</span>  
          <span>荷主配車</span>  
        </button>  
        <button data-tab="admin" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-xs font-bold transition">  
          <span class="text-base leading-none mb-1">🏢</span>  
          <span>本部管理</span>  
        </button>  
        <button data-tab="driver" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-xs font-bold transition relative">  
          <span class="text-base leading-none mb-1">🚚</span>  
          <span>ドライバー</span>  
          <span id="driver-offer-dot" class="hidden absolute top-1.5 right-6 w-2 h-2 rounded-full bg-brand-500 animate-ping"></span>  
        </button>  
      </div>  
    </nav>  
  
    <!-- iPhoneベータ版インストール案内モーダル -->  
    <div id="install-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-3">  
      <div class="w-full max-w-md rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 p-4 space-y-3.5 shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div class="flex items-center gap-2">  
            <span class="w-7 h-7 rounded-lg bg-brand-500 text-white font-black flex items-center justify-center text-sm">‼</span>  
            <h2 class="font-black text-sm text-slate-900 dark:text-white">iPhoneに「CAR GO‼」ベータ版を追加</h2>  
          </div>  
          <button id="btn-close-install" type="button" class="w-8 h-8 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-bold text-sm">✕</button>  
        </div>  
  
        <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">  
          iPhoneの <strong>Safari</strong> で開いた状態で以下の手順を行うと、ホーム画面にアイコンが追加され、全画面アプリのように起動できます。  
        </p>  
  
        <ol class="space-y-2 text-xs">  
          <li class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">  
            <span class="w-5 h-5 rounded-full bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-bold flex items-center justify-center shrink-0 text-[11px]">1</span>  
            <div>  
              <p class="font-bold text-slate-900 dark:text-white">Safariの共有ボタン（□↑）をタップ</p>  
              <p class="text-[11px] text-slate-500 dark:text-slate-400">画面下部（iPadや一部画面は上部）の共有アイコンを押します。</p>  
            </div>  
          </li>  
          <li class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">  
            <span class="w-5 h-5 rounded-full bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-bold flex items-center justify-center shrink-0 text-[11px]">2</span>  
            <div>  
              <p class="font-bold text-slate-900 dark:text-white">「ホーム画面に追加」を選択</p>  
              <p class="text-[11px] text-slate-500 dark:text-slate-400">メニューを下にスクロールして「ホーム画面に追加」をタップ。</p>  
            </div>  
          </li>  
          <li class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">  
            <span class="w-5 h-5 rounded-full bg-brand-500 text-white font-bold flex items-center justify-center shrink-0 text-[11px]">3</span>  
            <div>  
              <p class="font-bold text-slate-900 dark:text-white">右上の「追加」をタップして完了</p>  
              <p class="text-[11px] text-slate-500 dark:text-slate-400">ホーム画面の「CAR GO‼」アイコンからいつでも起動できます。</p>  
            </div>  
          </li>  
        </ol>  
  
        <div class="p-2.5 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/60 text-[11px] text-amber-900 dark:text-amber-200 leading-relaxed">  
          <strong>ベータ版メモ：</strong>現在この画面はブラウザ内ステートで動作しています。別のiPhoneでも触る場合は、このHTMLをHTTPSサーバー（GitHub Pages / Vercel / 自社Webサーバー等）に置くとURL共有だけで簡単にインストールできます。  
        </div>  
  
        <button id="btn-install-ok" type="button" class="w-full py-2.5 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-bold text-xs active:scale-[0.99] transition">  
          確認しました  
        </button>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    // テーマ（白ベース標準 / ナイトモード切替）の初期化  
    const THEME_KEY = 'cargo_beta_theme';  
    function applyTheme(mode) {  
      const html = document.documentElement;  
      const metaTheme = document.getElementById('meta-theme-color');  
      const icon = document.getElementById('theme-icon');  
      if (mode === 'dark') {  
        html.classList.add('dark');  
        metaTheme.setAttribute('content', '#020617');  
        icon.textContent = '☀️';  
      } else {  
        html.classList.remove('dark');  
        metaTheme.setAttribute('content', '#ffffff');  
        icon.textContent = '🌙';  
      }  
      localStorage.setItem(THEME_KEY, mode);  
    }  
  
    const savedTheme = localStorage.getItem(THEME_KEY) || 'light';  
    applyTheme(savedTheme);  
  
    document.getElementById('btn-toggle-theme').addEventListener('click', () => {  
      const isDark = document.documentElement.classList.contains('dark');  
      applyTheme(isDark ? 'light' : 'dark');  
    });  
  
    // ホーム画面起動（PWA standalone）検知  
    const isStandalone = window.matchMedia('(display-mode: standalone)').matches || window.navigator.standalone === true;  
    if (isStandalone) {  
      document.getElementById('standalone-banner').classList.remove('hidden');  
    }  
  
    // インストール案内モーダル制御  
    const installModal = document.getElementById('install-modal');  
    document.getElementById('btn-open-install').addEventListener('click', () => installModal.classList.remove('hidden'));  
    document.getElementById('btn-close-install').addEventListener('click', () => installModal.classList.add('hidden'));  
    document.getElementById('btn-install-ok').addEventListener('click', () => installModal.classList.add('hidden'));  
    installModal.addEventListener('click', (e) => {  
      if (e.target === installModal) installModal.classList.add('hidden');  
    });  
  
    // トースト通知  
    let toastTimer = null;  
    function showToast(msg) {  
      const el = document.getElementById('toast');  
      el.textContent = msg;  
      el.classList.remove('opacity-0', 'translate-y-2');  
      el.classList.add('opacity-100', 'translate-y-0');  
      clearTimeout(toastTimer);  
      toastTimer = setTimeout(() => {  
        el.classList.remove('opacity-100', 'translate-y-0');  
        el.classList.add('opacity-0', 'translate-y-2');  
      }, 2400);  
    }  
  
    // アプリ状態（荷主・本部・ドライバー連動）  
    const state = {  
      activeTab: 'shipper',  
      selectedDriverId: 'd1',  
      dispatching: false,  
      activeOrder: null,  
      orgFilter: 'ALL',  
      todaySales: 48600,  
      completedCount: 6,  
      drivers: [  
        { id: 'd1', name: '佐藤 健太', org: '自社直営', carType: '軽バン', plate: '姫路 480 あ 10-24', etaMin: 7, distKm: 2.1, status: 'available', x: 26, y: 34, fare: 5800 },  
        { id: 'd2', name: '高橋 誠', org: '播磨パートナー急便', carType: '軽バン', plate: '姫路 480 い 55-81', etaMin: 12, distKm: 3.8, status: 'available', x: 64, y: 28, fare: 6400 },  
        { id: 'd3', name: '山本 翔', org: '関西ロジ連携', carType: 'ホロ車', plate: '神戸 480 う 88-19', etaMin: 18, distKm: 5.4, status: 'soon', x: 48, y: 62, fare: 8200 },  
        { id: 'd4', name: '中村 拓也', org: '自社直営', carType: '冷蔵軽バン', plate: '姫路 480 え 31-07', etaMin: 25, distKm: 7.9, status: 'busy', x: 76, y: 68, fare: 9500 },  
      ],  
      pendingOffer: null,  
      driverJobStage: 'idle' // idle -> accepted -> picked -> delivered  
    };  
  
    const STATUS_META = {  
      available: { label: '空車・即集荷可', dot: 'bg-emerald-500', badge: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-950/60 dark:text-emerald-300 dark:border-emerald-800' },  
      soon: { label: 'もうすぐ空車', dot: 'bg-amber-400', badge: 'bg-amber-50 text-amber-700 border-amber-200 dark:bg-amber-950/60 dark:text-amber-300 dark:border-amber-800' },  
      busy: { label: '配送中', dot: 'bg-slate-400', badge: 'bg-slate-100 text-slate-600 border-slate-200 dark:bg-slate-800 dark:text-slate-400 dark:border-slate-700' },  
      offline: { label: 'オフライン', dot: 'bg-rose-500', badge: 'bg-rose-50 text-rose-700 border-rose-200 dark:bg-rose-950/60 dark:text-rose-300 dark:border-rose-800' }  
    };  
  
    function setTab(tab) {  
      state.activeTab = tab;  
      document.querySelectorAll('.nav-btn').forEach(btn => {  
        const active = btn.dataset.tab === tab;  
        btn.className = `nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-xs font-bold transition relative ${  
          active  
            ? 'bg-brand-500 text-white shadow-sm'  
            : 'text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-900'  
        }`;  
      });  
      const subMap = {  
        shipper: '依頼前に現在地・到着時間を確認して即配車',  
        admin: '自社・協力会社の車両・強制配車を一括管理',  
        driver: '稼働切替・オファー受注・集配ステータス報告'  
      };  
      document.getElementById('header-subtext').textContent = subMap[tab];  
      render();  
    }  
  
    document.querySelectorAll('.nav-btn').forEach(btn => {  
      btn.addEventListener('click', () => setTab(btn.dataset.tab));  
    });  
  
    // 荷主画面描画  
    function renderShipper() {  
      const selected = state.drivers.find(d => d.id === state.selectedDriverId) || state.drivers[0];  
      const availCount = state.drivers.filter(d => d.status === 'available').length;  
  
      const pinsHtml = state.drivers.map(d => {  
        const meta = STATUS_META[d.status] || STATUS_META.offline;  
        const isSel = d.id === selected.id;  
        return `  
          <button  
            type="button"  
            onclick="selectDriver('${d.id}')"  
            style="left:${d.x}%; top:${d.y}%;"  
            class="-translate-x-1/2 -translate-y-1/2 absolute flex flex-col items-center group transition-transform ${isSel ? 'scale-110 z-20' : 'z-10 hover:scale-105'}"  
          >  
            <span class="px-2 py-0.5 rounded-full text-[10px] font-black shadow border whitespace-nowrap ${  
              isSel  
                ? 'bg-brand-500 text-white border-brand-600'  
                : 'bg-white/95 dark:bg-slate-900/95 text-slate-800 dark:text-slate-100 border-slate-200 dark:border-slate-700'  
            }">  
              ${d.status === 'available' ? `約${d.etaMin}分` : meta.label.slice(0, 5)}  
            </span>  
            <span class="mt-0.5 w-7 h-7 rounded-full bg-white dark:bg-slate-900 border-2 ${isSel ? 'border-brand-500' : 'border-slate-300 dark:border-slate-600'} shadow flex items-center justify-center text-sm relative">  
              🚚  
              <span class="w-2.5 h-2.5 rounded-full ${meta.dot} ring-2 ring-white dark:ring-slate-900 absolute -top-0.5 -right-0.5"></span>  
            </span>  
          </button>  
        `;  
      }).join('');  
  
      if (state.dispatching) {  
        return `  
          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-6 text-center space-y-4">  
            <div class="relative w-20 h-20 mx-auto flex items-center justify-center">  
              <span class="radar-ring absolute inset-0 rounded-full bg-brand-500/30"></span>  
              <div class="w-14 h-14 rounded-full bg-brand-500 text-white flex items-center justify-center text-2xl shadow-lg">🚚</div>  
            </div>  
            <div>  
              <h2 class="font-black text-base">近くの空車ドライバーを探索中…</h2>  
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">集荷先周辺の自社・協力会社車両へオファーを送信しています</p>  
            </div>  
            <button type="button" onclick="cancelDispatch()" class="px-4 py-2 rounded-xl border border-slate-300 dark:border-slate-700 text-xs font-bold">  
              探索をキャンセル  
            </button>  
          </div>  
        `;  
      }  
  
      if (state.activeOrder) {  
        const ord = state.activeOrder;  
        return `  
          <div class="rounded-2xl border-2 border-brand-500 bg-white dark:bg-slate-900 p-4 space-y-3 shadow-sm">  
            <div class="flex items-center justify-between">  
              <span class="px-2.5 py-1 rounded-full text-[11px] font-black bg-brand-100 text-brand-700 dark:bg-brand-500/20 dark:text-brand-300">  
                マッチング成立・迎車中  
              </span>  
              <span class="text-xs font-black text-brand-600 dark:text-brand-400">到着目安 約${ord.etaMin}分</span>  
            </div>  
            <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 space-y-1.5 text-xs">  
              <div class="flex justify-between"><span class="text-slate-500">担当ドライバー</span><span class="font-bold">${ord.driverName}（${ord.org}）</span></div>  
              <div class="flex justify-between"><span class="text-slate-500">車両・ナンバー</span><span class="font-bold">${ord.carType} / ${ord.plate}</span></div>  
              <div class="flex justify-between"><span class="text-slate-500">集荷 → 配送</span><span class="font-bold">${ord.pickup} → ${ord.dropoff}</span></div>  
              <div class="flex justify-between"><span class="text-slate-500">概算運賃</span><span class="font-black text-sm text-slate-900 dark:text-white">¥${ord.fare.toLocaleString()}</span></div>  
            </div>  
            <button type="button" onclick="completeDemoOrder()" class="w-full py-2.5 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-bold text-xs">  
              配送完了テスト（新規依頼へ戻る）  
            </button>  
          </div>  
        `;  
      }  
  
      const sMeta = STATUS_META[selected.status] || STATUS_META.offline;  
  
      return `  
        <!-- ステータスサマリー -->  
        <div class="flex items-center justify-between px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-xs">  
          <div class="flex items-center gap-2">  
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>  
            <span class="font-bold">今すぐ集荷可能：<strong class="text-emerald-600 dark:text-emerald-400">${availCount}台</strong></span>  
          </div>  
          <button type="button" onclick="refreshLocations()" class="text-[11px] font-bold text-brand-600 dark:text-brand-400 active:opacity-70">  
            🔄 位置更新  
          </button>  
        </div>  
  
        <!-- リアルタイム現在地マップ -->  
        <div class="relative h-56 rounded-2xl border border-slate-200 dark:border-slate-800 map-grid-light overflow-hidden">  
          <div class="absolute top-2.5 left-2.5 z-10 px-2.5 py-1 rounded-lg bg-white/90 dark:bg-slate-900/90 border border-slate-200 dark:border-slate-700 text-[10px] font-bold">  
            📍 集荷基準地点周辺（タップで車両確認）  
          </div>  
          <!-- 自社ピン（集荷先目安） -->  
          <div style="left:50%; top:46%;" class="-translate-x-1/2 -translate-y-1/2 absolute z-10 flex flex-col items-center pointer-events-none">  
            <span class="px-2 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold shadow">集荷地</span>  
            <span class="mt-0.5 w-3.5 h-3.5 rounded-full bg-sky-500 ring-4 ring-sky-500/25"></span>  
          </div>  
          ${pinsHtml}  
        </div>  
  
        <!-- 選択中ドライバーカード -->  
        <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3.5 space-y-2.5">  
          <div class="flex items-start justify-between gap-2">  
            <div>  
              <div class="flex items-center gap-2">  
                <span class="font-black text-sm">${selected.name}</span>  
                <span class="px-2 py-0.5 rounded-full text-[10px] font-bold border ${sMeta.badge}">${sMeta.label}</span>  
              </div>  
              <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">${selected.org} ・ ${selected.carType}（${selected.plate}）</p>  
            </div>  
            <div class="text-right shrink-0">  
              <div class="text-sm font-black text-brand-600 dark:text-brand-400">約${selected.etaMin}分で到着</div>  
              <div class="text-[10px] text-slate-500">距離 ${selected.distKm}km</div>  
            </div>  
          </div>  
  
          <!-- 車両切替チップ -->  
          <div class="flex gap-1.5 overflow-x-auto pb-0.5">  
            ${state.drivers.map(d => `  
              <button  
                type="button"  
                onclick="selectDriver('${d.id}')"  
                class="px-2.5 py-1 rounded-lg text-[11px] font-bold whitespace-nowrap border transition ${  
                  d.id === selected.id  
                    ? 'bg-slate-900 dark:bg-white text-white dark:text-slate-900 border-slate-900 dark:border-white'  
                    : 'bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 border-slate-200 dark:border-slate-700'  
                }"  
              >  
                ${d.name}（${d.carType}）  
              </button>  
            `).join('')}  
          </div>  
        </div>  
  
        <!-- 急ぎの集荷依頼フォーム -->  
        <form onsubmit="submitShipperOrder(event)" class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3.5 space-y-2.5">  
          <h3 class="font-black text-xs text-slate-500 dark:text-slate-400 uppercase tracking-wider">今すぐ集荷を依頼</h3>  
          <div>  
            <label class="block text-[11px] font-bold mb-1">集荷場所</label>  
            <input id="inp-pickup" type="text" required value="兵庫県赤穂郡上郡町山野里（集荷拠点）" class="w-full px-3 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-brand-500" />  
          </div>  
          <div>  
            <label class="block text-[11px] font-bold mb-1">お届け先</label>  
            <input id="inp-dropoff" type="text" required placeholder="例：姫路市駅前町 / 神戸市中央区" value="姫路市南駅前町 納品口" class="w-full px-3 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:border-brand-500" />  
          </div>  
          <div class="grid grid-cols-2 gap-2">  
            <div>  
              <label class="block text-[11px] font-bold mb-1">希望車両</label>  
              <select id="inp-cartype" class="w-full px-2.5 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">  
                <option>軽バン</option>  
                <option>ホロ車</option>  
                <option>冷蔵軽バン</option>  
              </select>  
            </div>  
            <div>  
              <label class="block text-[11px] font-bold mb-1">概算料金（目安）</label>  
              <div class="px-3 py-2 rounded-xl text-xs font-black bg-brand-50 dark:bg-brand-950/40 text-brand-700 dark:text-brand-300 border border-brand-200 dark:border-brand-800">  
                ¥${selected.fare.toLocaleString()}（税込目安）  
              </div>  
            </div>  
          </div>  
          <button type="submit" class="w-full py-3 rounded-xl bg-brand-500 hover:bg-brand-600 active:scale-[0.99] text-white font-black text-sm shadow-md transition">  
            ⚡ 今すぐ配車依頼する  
          </button>  
        </form>  
      `;  
    }  
  
    // 本部管理画面描画  
    function renderAdmin() {  
      const orgs = ['ALL', ...Array.from(new Set(state.drivers.map(d => d.org)))];  
      const filtered = state.orgFilter === 'ALL' ? state.drivers : state.drivers.filter(d => d.org === state.orgFilter);  
      const avail = state.drivers.filter(d => d.status === 'available').length;  
  
      return `  
        <!-- 本部KPI -->  
        <div class="grid grid-cols-3 gap-2">  
          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3">  
            <div class="text-[10px] font-bold text-slate-500">空車 / 総車両</div>  
            <div class="text-base font-black mt-0.5">${avail} <span class="text-xs font-semibold text-slate-400">/ ${state.drivers.length}台</span></div>  
          </div>  
          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3">  
            <div class="text-[10px] font-bold text-slate-500">本日完了</div>  
            <div class="text-base font-black mt-0.5 text-emerald-600 dark:text-emerald-400">${state.completedCount}件</div>  
          </div>  
          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3">  
            <div class="text-[10px] font-bold text-slate-500">本日売上</div>  
            <div class="text-base font-black mt-0.5 text-brand-600 dark:text-brand-400">¥${state.todaySales.toLocaleString()}</div>  
          </div>  
        </div>  
  
        <!-- 協力会社フィルタ -->  
        <div class="flex gap-1.5 overflow-x-auto pb-0.5">  
          ${orgs.map(org => `  
            <button  
              type="button"  
              onclick="setOrgFilter('${org}')"  
              class="px-2.5 py-1.5 rounded-xl text-[11px] font-bold whitespace-nowrap border transition ${  
                state.orgFilter === org  
                  ? 'bg-slate-900 dark:bg-white text-white dark:text-slate-900 border-slate-900 dark:border-white'  
                  : 'bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border-slate-200 dark:border-slate-800'  
              }"  
            >  
              ${org === 'ALL' ? 'すべて（直営＋協力）' : org}  
            </button>  
          `).join('')}  
        </div>  
  
        <!-- 車両・協力会社一覧＆強制配車 -->  
        <div class="space-y-2">  
          ${filtered.map(d => {  
            const meta = STATUS_META[d.status] || STATUS_META.offline;  
            return `  
              <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3 flex items-center justify-between gap-2">  
                <div class="min-w-0">  
                  <div class="flex items-center gap-1.5">  
                    <span class="w-2 h-2 rounded-full ${meta.dot} shrink-0"></span>  
                    <span class="font-black text-xs truncate">${d.name}</span>  
                    <span class="text-[10px] px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-bold shrink-0">${d.org}</span>  
                  </div>  
                  <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-0.5 truncate">${d.carType} ・ 到着約${d.etaMin}分 ・ ${meta.label}</p>  
                </div>  
                <button  
                  type="button"  
                  onclick="forceAssign('${d.id}')"  
                  class="px-3 py-2 rounded-xl bg-brand-500 hover:bg-brand-600 active:scale-95 text-white text-[11px] font-black shrink-0 shadow-xs"  
                >  
                  ⚡ 強制配車  
                </button>  
              </div>  
            `;  
          }).join('')}  
        </div>  
  
        <!-- 新規協力会社・車両クイック追加 -->  
        <form onsubmit="addPartnerDriver(event)" class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-3.5 space-y-2">  
          <h3 class="font-black text-xs text-slate-500 dark:text-slate-400">＋ 協力会社・車両を追加</h3>  
          <div class="grid grid-cols-2 gap-2">  
            <input id="new-d-name" type="text" required placeholder="ドライバー名（例：鈴木 一郎）" class="px-2.5 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700" />  
            <input id="new-d-org" type="text" required placeholder="会社名（例：赤穂軽急便）" class="px-2.5 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700" />  
          </div>  
          <div class="flex gap-2">  
            <select id="new-d-car" class="px-2.5 py-2 rounded-xl text-xs bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">  
              <option>軽バン</option>  
              <option>ホロ車</option>  
              <option>冷蔵軽バン</option>  
            </select>  
            <button type="submit" class="flex-1 py-2 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-bold text-xs">  
              登録してマップ反映  
            </button>  
          </div>  
        </form>  
      `;  
    }  
  
    // ドライバー画面描画（自端末は佐藤 健太 d1として操作）  
    function renderDriver() {  
      const me = state.drivers[0];  
      const meta = STATUS_META[me.status] || STATUS_META.offline;  
  
      const offerCard = state.pendingOffer ? `  
        <div class="rounded-2xl border-2 border-brand-500 bg-brand-50/70 dark:bg-brand-950/30 p-4 space-y-3">  
          <div class="flex items-center justify-between">  
            <span class="px-2.5 py-0.5 rounded-full bg-brand-500 text-white text-[11px] font-black animate-pulse">新規配車オファー着信</span>  
            <span class="text-sm font-black text-brand-700 dark:text-brand-300">¥${state.pendingOffer.fare.toLocaleString()}</span>  
          </div>  
          <div class="text-xs space-y-1">  
            <p><span class="text-slate-500">集荷：</span><strong>${state.pendingOffer.pickup}</strong></p>  
            <p><span class="text-slate-500">配送：</span><strong>${state.pendingOffer.dropoff}</strong></p>  
          </div>  
          <div class="grid grid-cols-2 gap-2">  
            <button type="button" onclick="rejectOffer()" class="py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-900 font-bold text-xs">  
              辞退する  
            </button>  
            <button type="button" onclick="acceptOffer()" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-black text-xs shadow">  
              受注する  
            </button>  
          </div>  
        </div>  
      ` : '';  
  
      let jobActionHtml = '';  
      if (state.driverJobStage === 'accepted') {  
        jobActionHtml = `  
          <div class="rounded-2xl border border-sky-200 dark:border-sky-800 bg-sky-50/60 dark:bg-sky-950/30 p-3.5 space-y-2.5">  
            <p class="text-xs font-black text-sky-800 dark:text-sky-300">🚚 集荷先へ向かい中（受注済み）</p>  
            <button type="button" onclick="setJobStage('picked')" class="w-full py-2.5 rounded-xl bg-sky-600 text-white font-bold text-xs">  
              集荷完了・配送を開始する  
            </button>  
          </div>  
        `;  
      } else if (state.driverJobStage === 'picked') {  
        jobActionHtml = `  
          <div class="rounded-2xl border border-emerald-200 dark:border-emerald-800 bg-emerald-50/60 dark:bg-emerald-950/30 p-3.5 space-y-2.5">  
            <p class="text-xs font-black text-emerald-800 dark:text-emerald-300">📦 荷物積載・お届け先へ配送中</p>  
            <button type="button" onclick="setJobStage('delivered')" class="w-full py-2.5 rounded-xl bg-emerald-600 text-white font-black text-xs">  
              配達完了・精算確定する  
            </button>  
          </div>  
        `;  
      }  
  
      return `  
        <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-4 space-y-3">  
          <div class="flex items-center justify-between">  
            <div>  
              <div class="font-black text-sm">${me.name}（${me.carType}）</div>  
              <div class="text-[11px] text-slate-500">${me.org} ・ ${me.plate}</div>  
            </div>  
            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold border ${meta.badge}">${meta.label}</span>  
          </div>  
  
          <div class="grid grid-cols-3 gap-1.5 pt-1">  
            <button type="button" onclick="setDriverStatus('available')" class="py-2 rounded-xl text-xs font-bold border ${me.status === 'available' ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">  
              🟢 空車待機  
            </button>  
            <button type="button" onclick="setDriverStatus('soon')" class="py-2 rounded-xl text-xs font-bold border ${me.status === 'soon' ? 'bg-amber-500 text-white border-amber-500' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">  
              🟡 もうすぐ空車  
            </button>  
            <button type="button" onclick="setDriverStatus('offline')" class="py-2 rounded-xl text-xs font-bold border ${me.status === 'offline' ? 'bg-rose-600 text-white border-rose-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">  
              🔴 オフライン  
            </button>  
          </div>  
        </div>  
  
        ${offerCard}  
        ${jobActionHtml}  
      `;  
    }  
  
    function render() {  
      const container = document.getElementById('main-content');  
      if (state.activeTab === 'shipper') container.innerHTML = renderShipper();  
      else if (state.activeTab === 'admin') container.innerHTML = renderAdmin();  
      else container.innerHTML = renderDriver();  
  
      const dot = document.getElementById('driver-offer-dot');  
      if (state.pendingOffer) dot.classList.remove('hidden');  
      else dot.classList.add('hidden');  
    }  
  
    // インタラクション関数  
    window.selectDriver = (id) => {  
      state.selectedDriverId = id;  
      render();  
    };  
  
    window.refreshLocations = () => {  
      state.drivers.forEach(d => {  
        if (d.status !== 'offline') {  
          d.etaMin = Math.max(3, d.etaMin + (Math.random() > 0.5 ? 1 : -1));  
          d.x = Math.min(84, Math.max(16, d.x + (Math.random() * 6 - 3)));  
          d.y = Math.min(78, Math.max(20, d.y + (Math.random() * 6 - 3)));  
        }  
      });  
      showToast('周辺車両の現在地を更新しました');  
      render();  
    };  
  
    window.submitShipperOrder = (e) => {  
      e.preventDefault();  
      const pickup = document.getElementById('inp-pickup').value.trim();  
      const dropoff = document.getElementById('inp-dropoff').value.trim();  
      const carType = document.getElementById('inp-cartype').value;  
      const candidate = state.drivers.find(d => d.status === 'available') || state.drivers[0];  
  
      state.dispatching = true;  
      render();  
  
      setTimeout(() => {  
        state.dispatching = false;  
        state.activeOrder = {  
          driverName: candidate.name,  
          org: candidate.org,  
          carType,  
          plate: candidate.plate,  
          etaMin: candidate.etaMin,  
          fare: candidate.fare,  
          pickup,  
          dropoff  
        };  
        candidate.status = 'busy';  
        showToast(`${candidate.name}さんとマッチングしました！`);  
        render();  
      }, 1200);  
    };  
  
    window.cancelDispatch = () => {  
      state.dispatching = false;  
      render();  
    };  
  
    window.completeDemoOrder = () => {  
      if (state.activeOrder) {  
        state.todaySales += state.activeOrder.fare;  
        state.completedCount += 1;  
      }  
      state.activeOrder = null;  
      const first = state.drivers[0];  
      if (first.status === 'busy') first.status = 'available';  
      showToast('完了処理と売上計上を反映しました');  
      render();  
    };  
  
    window.setOrgFilter = (org) => {  
      state.orgFilter = org;  
      render();  
    };  
  
    window.forceAssign = (driverId) => {  
      const d = state.drivers.find(x => x.id === driverId);  
      if (!d) return;  
      d.status = 'busy';  
      state.pendingOffer = {  
        driverId: d.id,  
        pickup: '上郡町山野里 本部集荷場',  
        dropoff: '相生市〜姫路市 緊急便',  
        fare: d.fare  
      };  
      showToast(`${d.name}（${d.org}）へ強制配車オファーを送信`);  
      render();  
    };  
  
    window.addPartnerDriver = (e) => {  
      e.preventDefault();  
      const name = document.getElementById('new-d-name').value.trim();  
      const org = document.getElementById('new-d-org').value.trim();  
      const carType = document.getElementById('new-d-car').value;  
      if (!name || !org) return;  
  
      const newId = 'd' + (state.drivers.length + 1);  
      state.drivers.push({  
        id: newId,  
        name,  
        org,  
        carType,  
        plate: '姫路 480 さ 90-12',  
        etaMin: 10,  
        distKm: 3.2,  
        status: 'available',  
        x: 38 + Math.floor(Math.random() * 34),  
        y: 30 + Math.floor(Math.random() * 40),  
        fare: 6200  
      });  
      e.target.reset();  
      showToast(`${org}（${name}）を追加しました`);  
      render();  
    };  
  
    window.setDriverStatus = (status) => {  
      state.drivers[0].status = status;  
      showToast(`稼働ステータスを「${STATUS_META[status].label}」に変更`);  
      render();  
    };  
  
    window.acceptOffer = () => {  
      state.pendingOffer = null;  
      state.driverJobStage = 'accepted';  
      state.drivers[0].status = 'busy';  
      showToast('オファーを受注しました。集荷へ向かいます');  
      render();  
    };  
  
    window.rejectOffer = () => {  
      state.pendingOffer = null;  
      state.drivers[0].status = 'available';  
      showToast('オファーを辞退しました');  
      render();  
    };  
  
    window.setJobStage = (stage) => {  
      if (stage === 'delivered') {  
        state.todaySales += state.drivers[0].fare;  
        state.completedCount += 1;  
        state.drivers[0].status = 'available';  
        state.driverJobStage = 'idle';  
        showToast('配達完了！本部売上と完了件数に反映されました');  
      } else {  
        state.driverJobStage = stage;  
        showToast('集荷完了・配送を開始しました');  
      }  
      render();  
    };  
  
    // 初回描画  
    setTab('shipper');  
  </script>  
</body>  
</html>  
