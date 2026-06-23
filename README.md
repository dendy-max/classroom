<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Classroom Word Match - English Learning Game</title>
<script src="https://cdn.tailwindcss.com"></script>
<style>
  /* ========== 全局与基础 ========== */
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body {
    width: 100%; height: 100%;
    font-family: 'Segoe UI', 'PingFang SC', system-ui, sans-serif;
    background: linear-gradient(135deg, #fef9ef 0%, #fdf2d5 50%, #fce4b8 100%);
    overflow-x: hidden;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }

  /* ========== 教室场景容器 ========== */
  .classroom-wrapper {
    position: relative;
    width: min(92vw, 760px);
    aspect-ratio: 16 / 10;
    margin: 0 auto;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 8px 40px rgba(0,0,0,.12), 0 2px 8px rgba(0,0,0,.08), inset 0 0 0 4px #d4b896;
    background: linear-gradient(to bottom,
      #fff8ec 0%, #fff8ec 60%,
      #e8d5b0 60%, #e8d5b0 62.5%,
      #c89d6e 62.5%, #c89d6e 100%);
  }

  /* ========== 可点击物品通用样式 ========== */
  .classroom-item {
    position: absolute;
    cursor: pointer;
    transition: filter 0.25s, transform 0.2s, box-shadow 0.25s;
    z-index: 5;
  }
  .classroom-item:hover {
    transform: scale(1.06);
    filter: brightness(1.08);
  }
  .classroom-item.selected {
    animation: pulse 0.8s ease-in-out infinite;
    filter: drop-shadow(0 0 10px #3b82f6) drop-shadow(0 0 20px #60a5fa);
    z-index: 10;
  }
  .classroom-item.matched {
    filter: drop-shadow(0 0 8px #10b981) drop-shadow(0 0 16px #34d399);
    cursor: default;
    animation: none;
  }
  .classroom-item.matched:hover {
    transform: none;
    filter: drop-shadow(0 0 8px #10b981) drop-shadow(0 0 16px #34d399);
  }
  /* 匹配后绿色叠加层 */
  .classroom-item.matched::after {
    content: ''; position: absolute; inset: 0; pointer-events: none;
    border-radius: inherit;
    background: rgba(16, 185, 129, 0.18);
    box-shadow: inset 0 0 16px rgba(16, 185, 129, 0.35);
  }

  @keyframes pulse {
    0%, 100% { filter: drop-shadow(0 0 8px #3b82f6) drop-shadow(0 0 16px #60a5fa); }
    50%      { filter: drop-shadow(0 0 16px #3b82f6) drop-shadow(0 0 28px #93c5fd); }
  }

  /* ========== 物品: 窗户 Window ========== */
  .window-item { left: 5.5%; top: 12%; width: 15%; height: 48%; }
  .window-frame {
    width: 100%; height: 100%;
    background: linear-gradient(180deg, #c9e8f5 0%, #a8d8ea 40%, #87ceeb 100%);
    border: 7px solid #a0784a;
    border-radius: 6px 6px 0 0;
    position: relative;
    box-shadow: inset 0 0 16px rgba(135,206,235,.5);
  }
  .window-frame::before {
    content: ''; position: absolute; left: 50%; top: 0; width: 5px; height: 100%;
    background: #a0784a; transform: translateX(-50%);
  }
  .window-frame::after {
    content: ''; position: absolute; left: 0; top: 50%; width: 100%; height: 4px;
    background: #a0784a; transform: translateY(-50%);
  }
  .window-curtain-l, .window-curtain-r {
    position: absolute; top: 0; width: 18%; height: 100%;
    background: linear-gradient(180deg, #fff 0%, #f5f0e8 50%, #e8e0d0 100%);
    opacity: 0.7; z-index: 1;
  }
  .window-curtain-l { left: 0; border-radius: 6px 0 0 0; }
  .window-curtain-r { right: 0; border-radius: 0 6px 0 0; }
  .window-sill {
    width: 110%; height: 10px; background: #b8864e;
    margin-left: -5%; border-radius: 3px;
    box-shadow: 0 3px 6px rgba(0,0,0,.2);
    z-index: 2; position: relative;
  }

  /* ========== 物品: 黑板 Blackboard ========== */
  .blackboard-item { left: 33%; top: 8%; width: 34%; height: 46%; }
  .blackboard-frame {
    width: 100%; height: 100%;
    background: #2d4a22;
    border: 10px solid #8b6914;
    border-radius: 8px;
    position: relative;
    box-shadow: inset 0 2px 8px rgba(0,0,0,.3);
  }
  .chalk-ledge {
    position: absolute; bottom: -16px; left: -10px; width: calc(100% + 20px);
    height: 14px; background: #c49a4a; border-radius: 4px;
    box-shadow: 0 4px 8px rgba(0,0,0,.25);
  }
  .chalk-marks {
    position: absolute; top: 22%; left: 18%; right: 18%; bottom: 28%;
    display: flex; flex-wrap: wrap; align-items: center; justify-content: center;
    gap: 4px; opacity: 0.55; pointer-events: none;
  }
  .chalk-mark {
    width: 22px; height: 3px; background: #f5f5f0; border-radius: 2px;
  }
  .chalk-mark:nth-child(odd) { width: 16px; }
  .chalk-mark:nth-child(3n) { width: 28px; align-self: flex-end; }

  /* ========== 物品: 门 Door ========== */
  .door-item { right: 5%; top: 10%; width: 15%; height: 52%; }
  .door-frame-outer {
    width: 100%; height: 100%;
    border: 6px solid #8b6914; border-radius: 6px 6px 0 0;
    background: #c8956a; position: relative;
  }
  .door-panel {
    position: absolute; left: 14%; right: 14%; background: #b0784a;
    border-radius: 4px; border: 2px solid #8b5e3c;
  }
  .door-panel-top { top: 10%; height: 26%; }
  .door-panel-mid { top: 42%; height: 26%; }
  .door-panel-bot { top: 74%; height: 16%; }
  .door-knob {
    position: absolute; right: 20%; top: 48%;
    width: 10px; height: 10px; background: #d4a83c;
    border-radius: 50%; box-shadow: 0 2px 4px rgba(0,0,0,.3);
  }

  /* ========== 物品: 书桌 Desk ========== */
  .desk-item { left: 26%; top: 64%; width: 38%; height: 24%; }
  .desk-top {
    width: 100%; height: 22%;
    background: linear-gradient(180deg, #e8cfa0 0%, #d4a86a 100%);
    border-radius: 8px 8px 2px 2px;
    box-shadow: 0 4px 10px rgba(0,0,0,.2);
  }
  .desk-legs {
    display: flex; justify-content: space-between; padding: 0 8% 0 10%;
    height: 78%;
  }
  .desk-leg {
    width: 12%; background: linear-gradient(180deg, #c49a4a 0%, #a07038 100%);
    border-radius: 0 0 4px 4px;
  }

  /* ========== 物品: 椅子 Chair ========== */
  .chair-item { left: 67%; top: 66%; width: 15%; height: 28%; }
  .chair-back {
    width: 100%; height: 42%;
    background: linear-gradient(180deg, #e8cfa0 0%, #d4a86a 100%);
    border-radius: 6px 6px 0 0;
    box-shadow: 0 -2px 6px rgba(0,0,0,.1);
  }
  .chair-seat {
    width: 100%; height: 16%;
    background: linear-gradient(180deg, #e8cfa0 0%, #d4a86a 100%);
    border-radius: 4px;
    box-shadow: 0 3px 6px rgba(0,0,0,.2);
  }
  .chair-legs {
    display: flex; justify-content: space-between; padding: 0 10% 0 14%;
    height: 42%;
  }
  .chair-leg {
    width: 18%; background: linear-gradient(180deg, #c49a4a 0%, #a07038 100%);
    border-radius: 0 0 3px 3px;
  }

  /* ========== 物品: 书包 Schoolbag ========== */
  .schoolbag-item { left: 9%; top: 58%; width: 13%; height: 20%; }
  .bag-body {
    width: 100%; height: 78%;
    background: linear-gradient(135deg, #5b9bd5 0%, #3b7ec4 40%, #2d62a0 100%);
    border-radius: 12px 12px 8px 8px;
    position: relative;
    box-shadow: 0 4px 8px rgba(0,0,0,.25);
  }
  .bag-pocket {
    position: absolute; left: 12%; right: 12%; bottom: 8%;
    height: 30%; background: #4a7eb5; border-radius: 6px;
    border: 2px solid #3a6590;
  }
  .bag-handle {
    width: 40%; height: 14%; background: #777;
    border-radius: 10px 10px 0 0;
    margin: 0 auto;
  }
  .bag-strap {
    position: absolute; top: 6%; width: 16%; height: 80%;
    background: #666; border-radius: 3px;
  }
  .bag-strap-l { left: 4%; transform: rotate(-2deg); }
  .bag-strap-r { right: 4%; transform: rotate(2deg); }

  /* ========== 物品: 放大镜 "have a look" ========== */
  .magnifier-item { left: 46%; top: 46%; width: 9%; height: 14%; }
  .magnifier-lens {
    width: 70%; aspect-ratio: 1;
    border: 6px solid #666;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, rgba(255,255,255,.7) 0%, rgba(176,224,230,.4) 40%, rgba(135,206,235,.25) 100%);
    position: absolute; top: 0; left: 0;
    box-shadow: 0 2px 6px rgba(0,0,0,.2);
  }
  .magnifier-handle {
    position: absolute; bottom: 0; right: -4%;
    width: 28%; height: 55%; background: linear-gradient(180deg, #777 0%, #555 100%);
    border-radius: 4px 4px 2px 2px;
    transform: rotate(15deg);
    transform-origin: top center;
    box-shadow: 2px 2px 4px rgba(0,0,0,.3);
  }

  /* ========== 单词卡片 ========== */
  .word-card {
    display: inline-flex; align-items: center; justify-content: center;
    padding: 10px 20px; min-width: 90px; min-height: 44px;
    background: #fff; border: 3px solid #e0d5c0;
    border-radius: 16px;
    font-size: clamp(14px, 2.2vw, 17px);
    font-weight: 700; color: #5a4020;
    cursor: pointer;
    transition: all 0.2s;
    box-shadow: 0 3px 8px rgba(0,0,0,.08);
    letter-spacing: 0.3px;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  .word-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 6px 16px rgba(0,0,0,.14);
    border-color: #c4a87c;
  }
  .word-card:active { transform: scale(0.95); }
  .word-card.correct {
    background: #d1fae5; border-color: #10b981;
    color: #065f46; box-shadow: 0 0 12px rgba(16,185,129,.4);
    cursor: default; pointer-events: none;
  }
  .word-card.wrong {
    background: #fee2e2; border-color: #ef4444;
    color: #991b1b; animation: shake 0.4s ease-in-out;
  }
  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-6px); }
    50% { transform: translateX(6px); }
    75% { transform: translateX(-4px); }
  }

  /* ========== 弹窗 Modal ========== */
  .modal-overlay {
    position: fixed; inset: 0; background: rgba(0,0,0,.55);
    display: flex; align-items: center; justify-content: center;
    z-index: 100; animation: fadeIn 0.3s ease;
  }
  .modal-overlay.hidden { display: none; }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
  .modal-card {
    background: #fff; border-radius: 24px; padding: 36px 28px;
    text-align: center; max-width: 400px; width: 90%;
    box-shadow: 0 20px 60px rgba(0,0,0,.3);
    animation: popIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }
  @keyframes popIn {
    from { transform: scale(0.7); opacity: 0; }
    to { transform: scale(1); opacity: 1; }
  }

  /* ========== 响应式微调 ========== */
  @media (max-width: 640px) {
    .classroom-wrapper {
      width: 98vw;
      border-radius: 12px;
      box-shadow: 0 4px 16px rgba(0,0,0,.1), inset 0 0 0 3px #d4b896;
    }
    .word-card {
      padding: 8px 14px; min-width: 70px; min-height: 38px;
      border-radius: 12px; font-size: 13px; border-width: 2px;
    }
    .window-frame { border-width: 4px; }
    .window-frame::before { width: 3px; }
    .window-frame::after { height: 3px; }
    .blackboard-frame { border-width: 6px; }
    .chalk-ledge { bottom: -10px; height: 10px; left: -6px; width: calc(100% + 12px); }
    .door-frame-outer { border-width: 4px; }
    .magnifier-lens { border-width: 4px; }
    .modal-card { padding: 24px 18px; }
  }

  @media (min-width: 1200px) {
    .classroom-wrapper { width: 760px; }
  }
</style>
</head>
<body class="flex flex-col items-center min-h-screen py-1 px-1">

<!-- ==================== 顶部栏: 标题 + 数据面板 ==================== -->
<header class="w-full max-w-[760px] flex flex-wrap items-center justify-between gap-2 px-3 py-2 mb-1">
  <h1 class="text-base sm:text-xl font-extrabold text-amber-900 tracking-tight whitespace-nowrap">
    🏫 Classroom Word Match
  </h1>
  <div class="flex items-center gap-3 sm:gap-5 text-sm sm:text-base font-semibold">
    <span class="flex items-center gap-1 bg-white/70 rounded-full px-3 py-1 shadow-sm">
      ⭐ Score: <strong id="score-display" class="text-emerald-600 min-w-[1.5rem] text-center">0</strong>
    </span>
    <span class="flex items-center gap-1 bg-white/70 rounded-full px-3 py-1 shadow-sm">
      ❓ Left: <strong id="remain-display" class="text-amber-600 min-w-[1rem] text-center">7</strong>
    </span>
  </div>
</header>

<!-- ==================== 教室场景 ==================== -->
<main class="classroom-wrapper" id="classroom">

  <!-- 窗户 -->
  <div class="classroom-item window-item" data-word="window" onclick="selectItem(this)" aria-label="window">
    <div class="window-frame item-body">
      <div class="window-curtain-l"></div>
      <div class="window-curtain-r"></div>
    </div>
    <div class="window-sill"></div>
  </div>

  <!-- 黑板 -->
  <div class="classroom-item blackboard-item" data-word="blackboard" onclick="selectItem(this)" aria-label="blackboard">
    <div class="blackboard-frame item-body">
      <div class="chalk-marks">
        <div class="chalk-mark"></div><div class="chalk-mark"></div><div class="chalk-mark"></div>
        <div class="chalk-mark"></div><div class="chalk-mark"></div><div class="chalk-mark"></div>
        <div class="chalk-mark"></div><div class="chalk-mark"></div>
      </div>
      <div class="chalk-ledge"></div>
    </div>
  </div>

  <!-- 门 -->
  <div class="classroom-item door-item" data-word="door" onclick="selectItem(this)" aria-label="door">
    <div class="door-frame-outer item-body">
      <div class="door-panel door-panel-top"></div>
      <div class="door-panel door-panel-mid"></div>
      <div class="door-panel door-panel-bot"></div>
      <div class="door-knob"></div>
    </div>
  </div>

  <!-- 书桌 -->
  <div class="classroom-item desk-item" data-word="desk" onclick="selectItem(this)" aria-label="desk">
    <div class="item-body" style="width:100%;height:100%;display:flex;flex-direction:column;">
      <div class="desk-top"></div>
      <div class="desk-legs">
        <div class="desk-leg"></div>
        <div class="desk-leg"></div>
        <div class="desk-leg"></div>
      </div>
    </div>
  </div>

  <!-- 椅子 -->
  <div class="classroom-item chair-item" data-word="chair" onclick="selectItem(this)" aria-label="chair">
    <div class="item-body" style="width:100%;height:100%;display:flex;flex-direction:column;">
      <div class="chair-back"></div>
      <div class="chair-seat"></div>
      <div class="chair-legs">
        <div class="chair-leg"></div>
        <div class="chair-leg"></div>
        <div class="chair-leg"></div>
      </div>
    </div>
  </div>

  <!-- 书包 -->
  <div class="classroom-item schoolbag-item" data-word="schoolbag" onclick="selectItem(this)" aria-label="schoolbag">
    <div class="item-body" style="width:100%;height:100%;display:flex;flex-direction:column;align-items:center;">
      <div class="bag-handle"></div>
      <div class="bag-body" style="position:relative;">
        <div class="bag-pocket"></div>
        <div class="bag-strap bag-strap-l"></div>
        <div class="bag-strap bag-strap-r"></div>
      </div>
    </div>
  </div>

  <!-- 放大镜: "have a look" -->
  <div class="classroom-item magnifier-item" data-word="have a look" onclick="selectItem(this)" aria-label="have a look">
    <div class="item-body" style="width:100%;height:100%;position:relative;">
      <div class="magnifier-lens"></div>
      <div class="magnifier-handle"></div>
    </div>
  </div>
</main>

<!-- ==================== 提示文字 ==================== -->
<p id="hint-text" class="text-sm text-amber-700/70 mt-2 mb-1 font-medium text-center min-h-[1.25rem]">
  👆 Click an item in the classroom, then match its word card below
</p>

<!-- ==================== 单词卡片区 ==================== -->
<section class="w-full max-w-[760px] px-1 mt-1">
  <div id="word-cards" class="flex flex-wrap justify-center gap-2 sm:gap-3">
    <!-- JS 动态生成 -->
  </div>
</section>

<!-- ==================== 通关弹窗 ==================== -->
<div class="modal-overlay hidden" id="modal-overlay">
  <div class="modal-card">
    <div class="text-5xl mb-3">🎉</div>
    <h2 class="text-xl sm:text-2xl font-extrabold text-amber-900 mb-2">Awesome Job!</h2>
    <div class="text-6xl mb-4" id="modal-stars">⭐⭐⭐</div>
    <p class="text-base text-gray-600 mb-1">Your total score</p>
    <p class="text-3xl font-extrabold text-emerald-600 mb-5" id="modal-score">70</p>
    <button onclick="resetGame()"
      class="px-8 py-3 bg-amber-500 hover:bg-amber-600 active:bg-amber-700
             text-white font-bold text-lg rounded-2xl shadow-lg
             transition-all hover:shadow-xl active:scale-95">
      🔄 Play Again
    </button>
  </div>
</div>

<!-- ==================== 游戏逻辑 ==================== -->
<script>
(function () {
  /* ===== 单词数据: 方便后续增减 ===== */
  const WORDS = [
    'window',
    'blackboard',
    'door',
    'desk',
    'chair',
    'schoolbag',
    'have a look'
  ];

  /* ===== 游戏状态 ===== */
  let matchedSet   = new Set();       // 已匹配的单词
  let selectedItem = null;           // 当前选中的教室物品 DOM
  let score        = 0;
  let totalWords   = WORDS.length;

  /* ===== DOM 引用 ===== */
  const classroom   = document.getElementById('classroom');
  const cardsContainer = document.getElementById('word-cards');
  const scoreDisplay   = document.getElementById('score-display');
  const remainDisplay  = document.getElementById('remain-display');
  const hintText       = document.getElementById('hint-text');
  const modalOverlay   = document.getElementById('modal-overlay');
  const modalStars     = document.getElementById('modal-stars');
  const modalScore     = document.getElementById('modal-score');

  /* ===== 初始化: 打乱卡片并渲染 ===== */
  function shuffle(arr) {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  function renderCards() {
    const shuffled = shuffle(WORDS);
    cardsContainer.innerHTML = '';
    shuffled.forEach(word => {
      const card = document.createElement('div');
      card.className = 'word-card';
      card.textContent = word;
      card.dataset.word = word;
      card.addEventListener('click', () => onCardClick(card, word));
      cardsContainer.appendChild(card);
    });
  }

  /* ===== 更新面板 ===== */
  function updatePanel() {
    scoreDisplay.textContent = score;
    remainDisplay.textContent = totalWords - matchedSet.size;
  }

  /* ===== 语音朗读 ===== */
  function speakWord(word) {
    if (!window.speechSynthesis) return;
    // 取消正在播放的语音
    speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(word);
    u.lang = 'en-US';
    u.rate = 0.85;
    u.pitch = 1.05;
    // 部分移动浏览器需要短暂延迟
    setTimeout(() => speechSynthesis.speak(u), 50);
  }

  /* ===== 选中教室物品 ===== */
  window.selectItem = function (itemEl) {
    if (matchedSet.has(itemEl.dataset.word)) return; // 已匹配则忽略

    // 清除上一个选中
    if (selectedItem && selectedItem !== itemEl) {
      selectedItem.classList.remove('selected');
    }

    // 切换当前选中
    if (selectedItem === itemEl) {
      itemEl.classList.remove('selected');
      selectedItem = null;
      hintText.textContent = '👆 Click an item in the classroom, then match its word card below';
    } else {
      itemEl.classList.add('selected');
      selectedItem = itemEl;
      hintText.textContent = '👇 Now click the matching word card below!';
      // 小震动反馈选中
      if (navigator.vibrate) navigator.vibrate(15);
    }
  };

  /* ===== 点击单词卡片 ===== */
  window.onCardClick = function (cardEl, word) {
    // 朗读单词
    speakWord(word);

    // 未选中物品则仅朗读
    if (!selectedItem) {
      hintText.textContent = '👆 First click an item in the classroom above!';
      cardEl.style.transform = 'scale(1.06)';
      setTimeout(() => { cardEl.style.transform = ''; }, 150);
      return;
    }

    const itemWord = selectedItem.dataset.word;

    if (word === itemWord) {
      // ---- 匹配成功 ----
      score += 10;
      matchedSet.add(word);
      updatePanel();

      // 物品变绿
      selectedItem.classList.remove('selected');
      selectedItem.classList.add('matched');
      // 卡片变绿
      cardEl.classList.add('correct');
      // 震动反馈
      if (navigator.vibrate) navigator.vibrate([20, 50, 20]);

      selectedItem = null;
      hintText.textContent = '✅ Correct! ' + (matchedSet.size < totalWords ? 'Keep going!' : '');

      // 检查是否全部完成
      if (matchedSet.size === totalWords) {
        setTimeout(showModal, 600);
      }
    } else {
      // ---- 匹配失败 ----
      cardEl.classList.add('wrong');
      if (navigator.vibrate) navigator.vibrate([30, 80, 30]);
      hintText.textContent = '❌ Not this one! Try again.';

      // 清除选中
      if (selectedItem) {
        selectedItem.classList.remove('selected');
        selectedItem = null;
      }

      // 短暂红色后恢复
      setTimeout(() => {
        cardEl.classList.remove('wrong');
      }, 450);
    }
  };

  /* ===== 通关弹窗 ===== */
  function showModal() {
    // 计算星星
    const pct = score / (totalWords * 10);
    let stars = '⭐';
    if (pct >= 1)      stars = '⭐⭐⭐';
    else if (pct >= 0.6) stars = '⭐⭐';

    modalStars.textContent = stars;
    modalScore.textContent = score;
    modalOverlay.classList.remove('hidden');
    hintText.textContent = '';
  }

  /* ===== 重置游戏 ===== */
  window.resetGame = function () {
    // 重置状态
    matchedSet.clear();
    selectedItem = null;
    score = 0;
    updatePanel();

    // 清除物品匹配状态
    classroom.querySelectorAll('.classroom-item').forEach(el => {
      el.classList.remove('selected', 'matched');
    });

    // 重新洗牌渲染卡片
    renderCards();

    // 隐藏弹窗
    modalOverlay.classList.add('hidden');
    hintText.textContent = '👆 Click an item in the classroom, then match its word card below';
  };

  /* ===== 点击教室空白处取消选中 ===== */
  classroom.addEventListener('click', function (e) {
    if (!e.target.closest('.classroom-item') && selectedItem) {
      selectedItem.classList.remove('selected');
      selectedItem = null;
      hintText.textContent = '👆 Click an item in the classroom, then match its word card below';
    }
  });

  /* ===== 启动 ===== */
  renderCards();
  updatePanel();

})();
</script>

</body>
</html>
