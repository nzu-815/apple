<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#fff8f3" />
  <title>蘋果變色便利貼｜App × 機身整合運作模擬系統</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" />
  <style>
    :root {
      --bg: #fff8f3;
      --paper: #fffdfb;
      --ink: #34302f;
      --muted: #89817d;
      --red: #e85d63;
      --red2: #f28b86;
      --blue: #77b8d9;
      --yellow: #f2c45e;
      --green: #72c49a;
      --line: #f0e5df;
      --shadow: 0 12px 34px rgba(141, 98, 80, 0.12);
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: ui-rounded, 'Inter', 'Noto Sans TC', system-ui, sans-serif;
      background: linear-gradient(145deg, #fff8f1 0%, #fff2f3 52%, #f1f6ff 100%);
      color: var(--ink);
      min-height: 100vh;
    }

    /* 手機 App 專屬暖色柔感樣式 (保留原 apple_color_sticky_app 風格) */
    .phone-screen {
      background: linear-gradient(145deg, #fff8f1, #fff2f3 55%, #f3f7ff);
      color: var(--ink);
    }
    .app-card {
      background: rgba(255, 255, 255, 0.88);
      border: 1px solid #ffffff;
      box-shadow: 0 8px 22px rgba(141, 98, 80, 0.08);
      backdrop-filter: blur(10px);
    }
    .app-primary-btn {
      background: linear-gradient(110deg, var(--red), #f17d79);
      color: #ffffff;
      box-shadow: 0 6px 14px rgba(232, 93, 99, 0.28);
      transition: filter 0.18s ease, transform 0.18s ease;
    }
    .app-primary-btn:hover {
      filter: brightness(1.04);
      transform: translateY(-1px);
    }
    .app-chip {
      background: #fff7f3;
      border: 1px solid var(--line);
      color: #847a75;
      transition: all 0.18s ease;
    }
    .app-chip.active {
      background: #ffe9e6;
      color: #d84e58;
      border-color: #ffd4cf;
      font-weight: 700;
    }
    .app-task {
      position: relative;
      overflow: hidden;
      border: 1px solid var(--line);
      transition: background-color 0.25s ease, transform 0.18s ease;
    }
    .app-task::before {
      content: "";
      position: absolute;
      left: 0;
      top: 0;
      bottom: 0;
      width: 5px;
      background: var(--task-color, #72c49a);
    }
    .app-bar {
      height: 7px;
      border-radius: 999px;
      background: linear-gradient(90deg, #70c99b 0% 35%, #f3ce67 65%, #e96a6a 100%);
      position: relative;
    }
    .app-bar i {
      position: absolute;
      top: -3px;
      width: 3px;
      height: 13px;
      background: #4b4542;
      border-radius: 4px;
      left: var(--progress, 0%);
      transition: left 0.25s ease;
    }
    .app-toggle {
      width: 42px;
      height: 24px;
      background: #dcd6d2;
      border-radius: 999px;
      padding: 3px;
      transition: background 0.2s ease;
      cursor: pointer;
    }
    .app-toggle::after {
      content: "";
      display: block;
      width: 18px;
      height: 18px;
      background: #ffffff;
      border-radius: 50%;
      transition: transform 0.2s ease;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
    }
    .app-toggle.on {
      background: #72c49a;
    }
    .app-toggle.on::after {
      transform: translateX(18px);
    }
    .app-calendar-day {
      background: #fffaf7;
      border: 1px solid var(--line);
      border-radius: 10px;
      min-height: 54px;
      padding: 4px;
      font-size: 11px;
    }
    .app-calendar-day.today {
      border: 2px solid #ed8a85;
      background: #fff3f1;
    }

    /* 機器剖面動態動畫 */
    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes spinFast {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes sprayFall {
      0% { transform: translateY(0) scale(0.8); opacity: 0.92; }
      100% { transform: translateY(42px) scale(1.3); opacity: 0; }
    }
    @keyframes windFlow {
      0% { stroke-dashoffset: 36; opacity: 0.2; }
      50% { opacity: 0.95; }
      100% { stroke-dashoffset: 0; opacity: 0.2; }
    }
    @keyframes blePulse {
      0% { transform: scale(0.8); opacity: 0.9; }
      100% { transform: scale(1.9); opacity: 0; }
    }
    @keyframes heaterGlow {
      0%, 100% { filter: drop-shadow(0 0 3px #f97316); opacity: 0.85; }
      50% { filter: drop-shadow(0 0 10px #ef4444); opacity: 1; }
    }

    .anim-spin-slow {
      transform-box: fill-box;
      transform-origin: center;
      animation: spinSlow 4.2s linear infinite;
    }
    .anim-spin-fast {
      transform-box: fill-box;
      transform-origin: center;
      animation: spinFast 0.42s linear infinite;
    }
    .anim-spray {
      animation: sprayFall 0.55s ease-in infinite;
    }
    .anim-wind {
      stroke-dasharray: 12 6;
      animation: windFlow 0.7s linear infinite;
    }
    .anim-ble {
      transform-box: fill-box;
      transform-origin: center;
      animation: blePulse 1.1s ease-out infinite;
    }
    .anim-heater {
      animation: heaterGlow 0.5s ease-in-out infinite;
    }
    .smooth-transform {
      transition: transform 0.72s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.35s ease;
    }
    .part-hotspot {
      cursor: pointer;
      transition: filter 0.2s ease;
    }
    .part-hotspot:hover {
      filter: drop-shadow(0 0 6px rgba(232, 93, 99, 0.75));
    }

    /* 細緻捲軸 */
    ::-webkit-scrollbar { width: 5px; height: 5px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #e2d5ce; border-radius: 999px; }
  </style>
</head>
<body class="flex flex-col">

  <!-- ==================== 頂部系統導覽列 ==================== -->
  <header class="bg-white/90 backdrop-blur-md border-b border-[#f0e5df] sticky top-0 z-30 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-[#ffaaa0] to-[#e85d63] flex items-center justify-center text-white text-xl shadow-md shadow-rose-300/50">
          🍎
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-black text-[#34302f] tracking-tight flex items-center gap-2">
            蘋果變色便利貼｜App × 機身整合運作模擬
            <span class="hidden md:inline-block text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-[#fff0ed] text-[#d94f58] border border-[#ffd4cf]">
              軟硬雙向同步原型
            </span>
          </h1>
          <p class="text-xs text-[#89817d]">
            手機 App 任務管理 × 藍牙溫濕度補償 × 切半蘋果雙艙剖面 × 實體氧化倒數牆
          </p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button id="btnOpenLayerModal" class="px-3 py-2 rounded-xl bg-[#fff7f3] hover:bg-[#ffe9e6] border border-[#f0e5df] text-[#5e5551] text-xs font-bold transition cursor-pointer flex items-center gap-1.5">
          <span>📄</span> 複合塗層紙捲結構
        </button>
        <button id="btnDownloadHtml" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shadow-sm transition cursor-pointer flex items-center gap-1.5">
          <span>⬇</span> 下載 index.html
        </button>
        <button id="btnQuickDemo" class="app-primary-btn px-3.5 py-2 rounded-xl text-xs font-bold cursor-pointer flex items-center gap-1.5">
          <span>⚡</span> 一鍵連線並示範列印
        </button>
      </div>
    </div>
  </header>

  <!-- 輕量提示 Toast 容器 -->
  <div id="toastContainer" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 flex flex-col items-center gap-2 pointer-events-none"></div>

  <!-- ==================== 主體互動舞台 ==================== -->
  <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-5 flex-1 space-y-6">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- ==================== 左欄：整合後的手機 App 模擬器 ==================== -->
      <section class="lg:col-span-5 flex flex-col items-center">
        <div class="w-full max-w-[430px] bg-[#2a2625] rounded-[2.6rem] p-3 shadow-2xl border-4 border-[#3f3937] relative">
          <!-- 聽筒動態島 -->
          <div class="w-28 h-5 bg-[#171514] rounded-full mx-auto mb-2 flex items-center justify-center gap-2">
            <span class="w-2 h-2 rounded-full bg-[#35302e]"></span>
            <span class="w-10 h-1.5 rounded-full bg-[#35302e]"></span>
          </div>

          <!-- 手機螢幕內部 (保留原 apple_color_sticky_app 介面與完整功能) -->
          <div class="phone-screen rounded-[2rem] overflow-hidden flex flex-col h-[690px] border border-[#f0e5df] relative">

            <!-- App 頂部標題與藍牙狀態列 -->
            <div class="px-4 pt-3.5 pb-2.5 bg-white/80 backdrop-blur border-b border-[#f0e5df] flex items-center justify-between gap-2 shrink-0">
              <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-8 h-8 rounded-xl bg-gradient-to-br from-[#ffaaa0] to-[#e85d63] flex items-center justify-center text-white text-base shadow-sm shrink-0">
                  🍎
                </div>
                <div class="min-w-0">
                  <div class="text-sm font-black text-[#34302f] leading-tight truncate">蘋果變色便利貼</div>
                  <div class="text-[10px] text-[#89817d] truncate">讓時間看得見，任務不拖延</div>
                </div>
              </div>
              <button id="deviceBadge" onclick="switchAppView('printer')" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-[#fff8f3] border border-[#f0e5df] text-[#7a706c] hover:bg-[#ffe9e6] transition cursor-pointer shrink-0 flex items-center gap-1.5">
                <span id="deviceDot" class="w-2 h-2 rounded-full bg-slate-400"></span>
                <span id="deviceBadgeText">尚未連線</span>
              </button>
            </div>

            <!-- App 主內容捲動區 -->
            <div class="flex-1 overflow-y-auto px-3.5 py-3.5 space-y-
