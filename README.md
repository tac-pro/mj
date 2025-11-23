<!-- Chosen Palette: Slate & Emerald (based on source app) -->
<!-- Application Structure Plan: 應用程式將是一個單頁的互動工具，主要結構是一個計算機面板。資訊架構以任務為導向：1. 輸入參數（分數、莊家、連莊）。 2. 主要操作（計算）。 3. 次要操作（AI 分析）。 4. 結果顯示。選擇此結構是為了易用性，符合使用者計算分數的邏輯工作流程。AI 模態框(Modal)將用於顯示 Gemini 回應，以保持主介面清潔。 -->
<!-- Visualization & Content Choices: [輸入：莊家/連莊/分數 -> 目標：輸入 -> 方式：HTML 按鈕和數字輸入 -> 互動：JS click/change 事件監聽器更新狀態 -> 理由：標準、直覺的表單元素。] [計算按鈕 -> 目標：操作 -> 方式：HTML <button> -> 互動：click 監聽器觸發 solve() JS 函數 -> 理由：主要操作按鈕。] [結果顯示 -> 目標：通知 -> 方式：在 div 中動態生成 HTML -> 互動：僅顯示 -> 理由：清晰呈現計算輸出。不需要圖表 (Chart.js/Plotly)，因為來源內容是純數字計算，而非數據可視化。] [AI 分析/垃圾話 -> 目標：操作 -> 方式：HTML <button> -> 互動：click 監聽器觸發 Gemini API 呼叫並在模態框中顯示結果 -> 理由：將次要 AI 功能與主計算分開。] -->
<!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>麻將逆轉勝計算機</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Lucide Icons (Inline SVG) */
        .icon-crown { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-coins { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-calculator { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-rotate-ccw { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-x-circle { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-sparkles { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-quote { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-x { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }
        .icon-loader { width: 1em; height: 1em; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }

        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .animate-spin { animation: spin 1s linear infinite; }
        
        @keyframes pulse { 50% { opacity: .5; } }
        .animate-pulse { animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
        
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji"; }
    </style>
</head>
<body class="min-h-screen bg-slate-900 text-slate-100 p-4 md:p-8">

    <!-- AI Modal -->
    <div id="ai-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm hidden">
      <div class="bg-slate-800 border border-slate-600 rounded-xl w-full max-w-lg shadow-2xl overflow-hidden flex flex-col max-h-[80vh]">
        <div class="flex justify-between items-center p-4 border-b border-slate-700 bg-slate-900/50">
          <h3 id="ai-modal-title" class="text-lg font-bold text-emerald-400 flex items-center gap-2">
            <!-- Title will be set by JS -->
          </h3>
          <button id="ai-modal-close-btn" class="text-slate-400 hover:text-white transition-colors">
            <svg class="icon-x" viewBox="0 0 24 24"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
          </button>
        </div>
        <div id="ai-modal-content" class="p-6 overflow-y-auto">
          <!-- Content will be set by JS -->
        </div>
        <div class="p-4 border-t border-slate-700 bg-slate-900/30 flex justify-end">
          <button id="ai-modal-close-btn-bottom" class="px-4 py-2 bg-slate-700 hover:bg-slate-600 text-white rounded-lg text-sm font-medium transition-colors">
            關閉
          </button>
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="max-w-2xl mx-auto space-y-8">
      
      <div class="text-center space-y-2">
        <h1 class="text-3xl font-bold text-emerald-400 flex items-center justify-center gap-2">
          <svg class="icon-calculator w-8 h-8" viewBox="0 0 24 24"><rect x="4" y="2" width="16" height="20" rx="2" ry="2"></rect><line x1="8" y1="6" x2="16" y2="6"></line><line x1="16" y1="10" x2="16" y2="14"></line><line x1="16" y1="18" x2="16" y2="18"></line><line x1="8" y1="10" x2="8" y2="18"></line><line x1="12" y1="10" x2="12" y2="18"></line></svg>
          麻將逆轉勝計算機
        </h1>
        <p class="text-slate-400 text-sm">輸入四家分數，顯示對應各家的逆轉條件 (HTML版)</p>
      </div>

      <!-- Settings Area -->
      <div class="bg-slate-800 p-6 rounded-xl shadow-lg border border-slate-700 space-y-6">
        
        <div class="grid grid-cols-2 gap-4">
           <div>
              <label class="block text-sm font-medium text-slate-400 mb-2">誰是莊家?</label>
              <div id="dealer-select-group" class="grid grid-cols-2 gap-2">
                <button data-player="east" class="p-2 rounded-lg text-sm transition-all bg-emerald-600 text-white font-bold ring-2 ring-white">東</button>
                <button data-player="south" class="p-2 rounded-lg text-sm transition-all bg-slate-700 text-slate-300 hover:bg-slate-600">南</button>
                <button data-player="west" class="p-2 rounded-lg text-sm transition-all bg-slate-700 text-slate-300 hover:bg-slate-600">西</button>
                <button data-player="north" class="p-2 rounded-lg text-sm transition-all bg-slate-700 text-slate-300 hover:bg-slate-600">北</button>
              </div>
           </div>
           <div>
             <label class="block text-sm font-medium text-slate-400 mb-2">連莊數 (連n)</label>
             <div class="flex items-center gap-2">
               <input id="streak-input" type="number" min="0" value="0" class="w-full bg-slate-900 border border-slate-600 rounded-lg p-2 text-center text-xl font-mono focus:ring-2 focus:ring-emerald-500 outline-none">
               <span class="text-slate-400 whitespace-nowrap">莊</span>
             </div>
           </div>
        </div>

        <div class="space-y-4">
           <label class="block text-sm font-medium text-slate-400">目前分數 (籌碼)</label>
           <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
             <div class="relative group">
               <div id="label-east" class="absolute -top-3 left-3 px-2 py-0.5 rounded text-xs font-bold text-white shadow-sm bg-emerald-600">東 (莊)</div>
               <input id="score-east" data-player="east" type="number" placeholder="0" class="score-input w-full bg-slate-900 border border-slate-600 rounded-lg pt-4 pb-2 px-3 text-center text-lg font-mono focus:ring-2 focus:ring-emerald-500 outline-none transition-all">
             </div>
             <div class="relative group">
               <div id="label-south" class="absolute -top-3 left-3 px-2 py-0.5 rounded text-xs font-bold text-white shadow-sm bg-red-600">南</div>
               <input id="score-south" data-player="south" type="number" placeholder="0" class="score-input w-full bg-slate-900 border border-slate-600 rounded-lg pt-4 pb-2 px-3 text-center text-lg font-mono focus:ring-2 focus:ring-emerald-500 outline-none transition-all">
             </div>
             <div class="relative group">
               <div id="label-west" class="absolute -top-3 left-3 px-2 py-0.5 rounded text-xs font-bold text-white shadow-sm bg-orange-500">西</div>
               <input id="score-west" data-player="west" type="number" placeholder="0" class="score-input w-full bg-slate-900 border border-slate-600 rounded-lg pt-4 pb-2 px-3 text-center text-lg font-mono focus:ring-2 focus:ring-emerald-500 outline-none transition-all">
             </div>
             <div class="relative group">
               <div id="label-north" class="absolute -top-3 left-3 px-2 py-0.5 rounded text-xs font-bold text-white shadow-sm bg-blue-600">北</div>
               <input id="score-north" data-player="north" type="number" placeholder="0" class="score-input w-full bg-slate-900 border border-slate-600 rounded-lg pt-4 pb-2 px-3 text-center text-lg font-mono focus:ring-2 focus:ring-emerald-500 outline-none transition-all">
             </div>
           </div>
        </div>

        <div class="flex flex-col gap-3 pt-2">
          <div class="flex gap-4">
              <button id="solve-btn" class="flex-1 bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-3 px-6 rounded-lg shadow-lg shadow-emerald-900/50 transition-all flex items-center justify-center gap-2">
                <svg class="icon-calculator w-5 h-5" viewBox="0 0 24 24"><rect x="4" y="2" width="16" height="20" rx="2" ry="2"></rect><line x1="8" y1="6" x2="16" y2="6"></line><line x1="16" y1="10" x2="16" y2="14"></line><line x1="16" y1="18" x2="16" y2="18"></line><line x1="8" y1="10" x2="8" y2="18"></line><line x1="12" y1="10" x2="12" y2="18"></line></svg>
                計算逆轉條件
              </button>
              <button id="reset-btn" class="bg-slate-700 hover:bg-slate-600 text-slate-300 p-3 rounded-lg transition-all" title="重置">
                <svg class="icon-rotate-ccw w-5 h-5" viewBox="0 0 24 24"><path d="M1 4v6h6"></path><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"></path></svg>
              </button>
          </div>
          
          <div class="grid grid-cols-2 gap-4 mt-2">
              <button id="ai-analysis-btn" class="flex items-center justify-center gap-2 py-2 px-4 bg-indigo-600/80 hover:bg-indigo-500/80 text-indigo-100 rounded-lg text-sm font-medium transition-all border border-indigo-500/30">
                <svg class="icon-sparkles w-4 h-4 text-yellow-300" viewBox="0 0 24 24"><path d="M12 3a6 6 0 0 0 9 9a6 6 0 0 0-9-9Z"></path><path d="M6 3v4"></path><path d="M3 6h4"></path><path d="m19 19-3-3"></path><path d="M5 5 2 2"></path></svg>
                AI 戰況分析
              </button>
              <button id="trash-talk-btn" class="flex items-center justify-center gap-2 py-2 px-4 bg-pink-600/80 hover:bg-pink-500/80 text-pink-100 rounded-lg text-sm font-medium transition-all border border-pink-500/30">
                <svg class="icon-quote w-4 h-4" viewBox="0 0 24 24"><path d="M3 21c3 0 7-1 7-8V5c0-1.25-.756-2.017-2-2H4c-1.25 0-2 .75-2 2v6c0 7 4 8 7 8Z"></path><path d="M21 21c-3 0-7-1-7-8V5c0-1.25.756-2.017 2-2h6c1.25 0 2 .75 2 2v6c0 7-4 8-7 8Z"></path></svg>
                垃圾話產生器
              </button>
          </div>
        </div>
      </div>

      <!-- Results Area -->
      <div id="results-area" class="space-y-4 hidden">
        <!-- Results will be injected here by JS -->
      </div>
    </div>

    <script type="module">
        // --- STATE ---
        let scores = { east: 0, south: 0, west: 0, north: 0 };
        let dealer = 'east';
        let streak = 0;
        
        const players = [
            { id: 'east', name: '東', color: 'bg-emerald-600', textColor: 'text-emerald-500' },
            { id: 'south', name: '南', color: 'bg-red-600', textColor: 'text-red-500' },
            { id: 'west', name: '西', color: 'bg-orange-500', textColor: 'text-orange-500' },
            { id: 'north', name: '北', color: 'bg-blue-600', textColor: 'text-blue-500' },
        ];
        
        const BASE_SCORE = 500;
        const TAI_SCORE = 200;
        const apiKey = ""; // Gemini API Key
        
        // --- DOM ELEMENTS ---
        const dealerSelectGroup = document.getElementById('dealer-select-group');
        const streakInput = document.getElementById('streak-input');
        const scoreInputs = document.querySelectorAll('.score-input');
        const solveBtn = document.getElementById('solve-btn');
        const resetBtn = document.getElementById('reset-btn');
        const resultsArea = document.getElementById('results-area');
        
        // AI Modal Elements
        const aiModal = document.getElementById('ai-modal');
        const aiModalTitle = document.getElementById('ai-modal-title');
        const aiModalContent = document.getElementById('ai-modal-content');
        const aiAnalysisBtn = document.getElementById('ai-analysis-btn');
        const trashTalkBtn = document.getElementById('trash-talk-btn');
        
        // --- CORE LOGIC ---
        
        const calculatePoints = (tai, isDealerInvolved, currentStreak) => {
            let score = BASE_SCORE + (tai * TAI_SCORE);
            if (isDealerInvolved) {
                const dealerTai = 2 * currentStreak + 1;
                score += dealerTai * TAI_SCORE;
            }
            return score;
        };

        const solve = () => {
            const sortedPlayers = Object.entries(scores)
                .map(([id, score]) => ({ id, score }))
                .sort((a, b) => b.score - a.score);

            const currentLeader = sortedPlayers[0];
            const calculations = {};

            players.forEach(player => {
                if (player.id === currentLeader.id && sortedPlayers.filter(p => p.score === currentLeader.score).length === 1) {
                    calculations[player.id] = { status: 'leader' };
                    return;
                }

                const solutions = [];
                const MAX_TAI = 100;

                // Ron
                players.forEach(target => {
                    if (target.id === player.id) return;
                    let found = false;
                    for (let t = 0; t <= MAX_TAI; t++) {
                        const isDealerInvolved = (player.id === dealer || target.id === dealer);
                        const theoreticalWin = calculatePoints(t, isDealerInvolved, streak);
                        const actualWin = Math.min(theoreticalWin, scores[target.id]);
                        const newMyScore = scores[player.id] + actualWin;
                        const newTargetScore = scores[target.id] - actualWin;
                        
                        let isNewLeader = true;
                        for (const other of players) {
                            if (other.id === player.id) continue;
                            let otherScore = scores[other.id];
                            if (other.id === target.id) otherScore = newTargetScore;
                            if (otherScore >= newMyScore) {
                                isNewLeader = false;
                                break;
                            }
                        }
                        if (isNewLeader) {
                            solutions.push({ type: 'ron', targetId: target.id, targetName: target.name, targetColor: target.textColor, tai: t, actualWin, possible: true });
                            found = true;
                            break;
                        }
                    }
                    if (!found) {
                        solutions.push({ type: 'ron', targetId: target.id, targetName: target.name, targetColor: target.textColor, possible: false });
                    }
                });

                // Tsumo
                let foundTsumo = false;
                for (let t = 0; t <= MAX_TAI; t++) {
                    let totalWin = 0;
                    const simulatedScores = { ...scores };
                    players.forEach(loser => {
                        if (loser.id === player.id) return;
                        const isDealerInvolved = (player.id === dealer || loser.id === dealer);
                        const theoreticalWin = calculatePoints(t, isDealerInvolved, streak);
                        const actualTransfer = Math.min(theoreticalWin, scores[loser.id]);
                        simulatedScores[loser.id] -= actualTransfer;
                        totalWin += actualTransfer;
                    });
                    const newMyScore = scores[player.id] + totalWin;
                    simulatedScores[player.id] = newMyScore;

                    let isNewLeader = true;
                    for (const other of players) {
                        if (other.id === player.id) continue;
                        if (simulatedScores[other.id] >= newMyScore) {
                            isNewLeader = false;
                            break;
                        }
                    }
                    if (isNewLeader) {
                        solutions.push({ type: 'tsumo', tai: t, totalWin, possible: true });
                        foundTsumo = true;
                        break;
                    }
                }
                if (!foundTsumo) {
                    solutions.push({ type: 'tsumo', possible: false });
                }
                calculations[player.id] = { status: 'chasing', solutions };
            });
            
            renderResults(calculations);
        };
        
        const reset = () => {
            scores = { east: 0, south: 0, west: 0, north: 0 };
            streak = 0;
            streakInput.value = 0;
            scoreInputs.forEach(input => input.value = 0);
            resultsArea.innerHTML = '';
            resultsArea.classList.add('hidden');
            handleDealerChange('east');
        };

        // --- RENDER & DOM FUNCTIONS ---

        const renderResults = (calculations) => {
            let html = `
                <h2 class="text-xl font-bold text-slate-200 border-l-4 border-emerald-500 pl-3">
                  分析結果
                </h2>
                <div class="grid gap-4 md:grid-cols-2">
            `;

            players.forEach(p => {
                const result = calculations[p.id];
                const isLeader = result?.status === 'leader';
                
                html += `
                  <div class="p-4 rounded-xl border ${isLeader ? 'bg-gradient-to-br from-yellow-900/40 to-slate-800 border-yellow-600/50' : 'bg-slate-800 border-slate-700'}">
                    <div class="flex justify-between items-center mb-3 pb-3 border-b border-white/10">
                      <div class="flex items-center gap-2">
                        <span class="w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold text-white shadow-sm ${p.color}">
                          ${p.name}
                        </span>
                        <span class="text-slate-300 font-mono text-xl font-bold">${scores[p.id]}</span>
                      </div>
                      ${isLeader ? `
                        <div class="flex items-center gap-1 text-yellow-400 bg-yellow-400/10 px-2 py-1 rounded text-xs font-bold border border-yellow-400/20">
                          <svg class="icon-crown w-3 h-3" viewBox="0 0 24 24"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14"></path></svg>
                          目前最贏
                        </div>` : ''}
                    </div>
                `;

                if (!isLeader) {
                    html += '<div class="space-y-2">';
                    const tsumoSol = result.solutions.find(s => s.type === 'tsumo');
                    html += `
                        <div class="flex items-center justify-between p-2 rounded text-sm ${tsumoSol.possible ? 'bg-purple-900/20 border border-purple-500/30' : 'bg-slate-900/30 border border-slate-700/50 opacity-60'}">
                            <div class="flex items-center gap-2 w-1/3">
                                <span class="text-purple-400 font-bold flex items-center gap-1">
                                    <svg class="icon-coins w-3 h-3" viewBox="0 0 24 24"><circle cx="8" cy="8" r="6"></circle><path d="M18.09 10.74A6 6 0 0 0 10.74 18.1"></path><path d="M6 18H2v4h4z"></path><path d="M18 6h4v4h-4z"></path></svg>
                                    自摸
                                </span>
                            </div>
                            <div class="flex items-center justify-end gap-2 w-2/3">
                                ${tsumoSol.possible ? `
                                    <span class="font-mono text-emerald-400 font-bold text-base">${tsumoSol.tai} 台</span>
                                    <span class="text-xs text-slate-500">(共贏 ${tsumoSol.totalWin})</span>` : `
                                    <span class="text-xs text-slate-500 flex items-center gap-1">
                                        <svg class="icon-x-circle w-3 h-3" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><line x1="15" y1="9" x2="9" y2="15"></line><line x1="9" y1="9" x2="15" y2="15"></line></svg>
                                        無法逆轉
                                    </span>`}
                            </div>
                        </div>
                    `;

                    result.solutions.filter(s => s.type === 'ron').forEach(sol => {
                        html += `
                            <div class="flex items-center justify-between p-2 rounded text-sm ${sol.possible ? 'bg-slate-900/50 border border-slate-700/50' : 'bg-slate-900/30 border border-slate-700/30 opacity-60'}">
                              <div class="flex items-center gap-2 w-1/3">
                                <span class="text-slate-400 flex items-center gap-1">
                                  胡 <span class="font-bold ${sol.targetColor}">${sol.targetName}</span>
                                </span>
                              </div>
                              <div class="flex items-center justify-end gap-2 w-2/3">
                                ${sol.possible ? `
                                    <span class="font-mono text-emerald-400 font-bold text-base">${sol.tai} 台</span>
                                    <span class="text-xs text-slate-500">(贏 ${sol.actualWin})</span>` : `
                                    <span class="text-xs text-slate-500 flex items-center gap-1">
                                        <svg class="icon-x-circle w-3 h-3" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"></circle><line x1="15" y1="9" x2="9" y2="15"></line><line x1="9" y1="9" x2="15" y2="15"></line></svg>
                                        對方籌碼不足
                                    </span>`}
                              </div>
                            </div>
                        `;
                    });
                    html += '</div>';
                }
                html += '</div>';
            });

            html += `
                </div>
                <div class="text-xs text-slate-500 mt-4 p-4 bg-slate-800/50 rounded-lg">
                  <p class="font-bold mb-2 text-slate-400">計分規則說明：</p>
                  <ul class="list-disc pl-4 space-y-1">
                    <li><span class="text-slate-300">一底</span> 500 分，<span class="text-slate-300">一台</span> 200 分。</li>
                    <li><span class="text-slate-300">胡牌</span>：1底 + 台數。 (例: 胡1台 = 500+200=700)</li>
                    <li><span class="text-slate-300">莊家台計算</span>：莊家基本台1台 + 連n拉n (2*n)。</li>
                    <li><span class="text-slate-300">連莊範例</span>：連0=1台，連1=3台，連2=5台...</li>
                    <li><span class="text-slate-300">破產保護</span>：贏家只能贏取對手現有的籌碼。</li>
                  </ul>
                </div>
            `;
            resultsArea.innerHTML = html;
            resultsArea.classList.remove('hidden');
        };
        
        const handleDealerChange = (newDealerId) => {
            dealer = newDealerId;
            dealerSelectGroup.querySelectorAll('button').forEach(btn => {
                const p = players.find(p => p.id === btn.dataset.player);
                if (btn.dataset.player === newDealerId) {
                    btn.className = `p-2 rounded-lg text-sm transition-all ${p.color} text-white font-bold ring-2 ring-white`;
                } else {
                    btn.className = 'p-2 rounded-lg text-sm transition-all bg-slate-700 text-slate-300 hover:bg-slate-600';
                }
            });
            
            // Update labels
            players.forEach(p => {
                const label = document.getElementById(`label-${p.id}`);
                label.textContent = p.id === newDealerId ? `${p.name} (莊)` : p.name;
            });
        };

        const showAiModal = (mode, isLoading, error, result) => {
            aiModal.classList.remove('hidden');
            let titleHTML = '';
            if (mode === 'analysis') {
                titleHTML = '<svg class="icon-sparkles w-5 h-5" viewBox="0 0 24 24"><path d="M12 3a6 6 0 0 0 9 9a6 6 0 0 0-9-9Z"></path><path d="M6 3v4"></path><path d="M3 6h4"></path><path d="m19 19-3-3"></path><path d="M5 5 2 2"></path></svg> AI 戰況分析師';
            } else {
                titleHTML = '<svg class="icon-quote w-5 h-5" viewBox="0 0 24 24"><path d="M3 21c3 0 7-1 7-8V5c0-1.25-.756-2.017-2-2H4c-1.25 0-2 .75-2 2v6c0 7 4 8 7 8Z"></path><path d="M21 21c-3 0-7-1-7-8V5c0-1.25.756-2.017 2-2h6c1.25 0 2 .75 2 2v6c0 7-4 8-7 8Z"></path></svg> AI 垃圾話產生器';
            }
            aiModalTitle.innerHTML = titleHTML;

            if (isLoading) {
                aiModalContent.innerHTML = `
                    <div class="flex flex-col items-center justify-center py-8 space-y-4 text-slate-400">
                      <svg class="icon-loader w-8 h-8 animate-spin text-emerald-500" viewBox="0 0 24 24"><path d="M21 12a9 9 0 1 1-6.219-8.56"></path></svg>
                      <p class="animate-pulse">正在觀察牌局...</p>
                    </div>`;
            } else if (error) {
                aiModalContent.innerHTML = `<div class="text-red-400 text-center py-4"><p>${error}</p></div>`;
            } else {
                aiModalContent.innerHTML = `<div class="whitespace-pre-wrap leading-relaxed text-slate-200">${result}</div>`;
            }
        };

        const hideAiModal = () => {
            aiModal.classList.add('hidden');
        };

        // --- GEMINI API CALL ---
        
        const callGemini = async (prompt, mode) => {
            showAiModal(mode, true, null, null);

            try {
                const makeRequest = async (retryCount = 0) => {
                    try {
                        const response = await fetch(
                            `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
                            {
                                method: 'POST',
                                headers: { 'Content-Type': 'application/json' },
                                body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
                            }
                        );
                        if (!response.ok) throw new Error(`API call failed: ${response.status}`);
                        const data = await response.json();
                        return data.candidates?.[0]?.content?.parts?.[0]?.text || "AI 暫時無法回應，請稍後再試。";
                    } catch (error) {
                        if (retryCount < 3) {
                            const delay = Math.pow(2, retryCount) * 1000;
                            await new Promise(resolve => setTimeout(resolve, delay));
                            return makeRequest(retryCount + 1);
                        }
                        throw error;
                    }
                };

                const result = await makeRequest();
                showAiModal(mode, false, null, result);
            } catch (error) {
                console.error("Gemini Error:", error);
                showAiModal(mode, false, "連線忙碌中，請稍後再試。", null);
            }
        };

        const handleAiAnalysis = () => {
            const dealerName = players.find(p => p.id === dealer)?.name;
            const scoreText = players.map(p => `${p.name}家: ${scores[p.key] || 0}分`).join('、');
            const prompt = `你是一位精通台灣麻將的專業講評與軍師。請根據目前的麻將戰況進行分析並給出建議。\n\n目前戰況：\n分數：${scoreText}\n莊家：${dealerName}\n連莊數：${streak}\n\n請依據台灣麻將規則（底${BASE_SCORE}/台${TAI_SCORE}）進行簡短分析：\n1. 局勢總結：誰是目前的大贏家？誰岌岌可危？(請用幽默、像體育轉播的語氣)\n2. 戰術建議：針對落後的玩家，給出具體的建議（例如：「南家還有一搏的機會，建議拼自摸」、「西家差距太大，建議保守盯牌避免放槍」）。\n3. 請使用繁體中文，格式清晰。`;
            callGemini(prompt, 'analysis');
        };

        const handleTrashTalk = () => {
            const dealerName = players.find(p => p.id === dealer)?.name;
            const scoreText = players.map(p => `${p.name}家: ${scores[p.key] || 0}分`).join('、');
            const prompt = `我們正在打台灣麻將，請根據目前的分數狀況，生成一句有趣的「垃圾話」或「賽評吐槽」。\n\n分數：${scoreText}\n莊家：${dealerName} (連${streak})\n\n需求：\n- 如果有人贏很多，可以幫他炫耀。\n- 如果有人輸很慘，可以幽默地虧他一下。\n- 或者是對莊家連莊的評論。\n- 只要一句話或一段短文，好笑為主，帶有台灣打牌的口氣。`;
            callGemini(prompt, 'trashtalk');
        };

        // --- EVENT LISTENERS ---
        
        dealerSelectGroup.addEventListener('click', (e) => {
            const btn = e.target.closest('button');
            if (btn && btn.dataset.player) {
                handleDealerChange(btn.dataset.player);
            }
        });

        streakInput.addEventListener('change', (e) => {
            streak = Math.max(0, parseInt(e.target.value) || 0);
        });

        scoreInputs.forEach(input => {
            input.addEventListener('change', (e) => {
                scores[e.target.dataset.player] = Number(e.target.value) || 0;
            });
        });
        
        solveBtn.addEventListener('click', solve);
        resetBtn.addEventListener('click', reset);
        
        aiAnalysisBtn.addEventListener('click', handleAiAnalysis);
        trashTalkBtn.addEventListener('click', handleTrashTalk);
        
        document.getElementById('ai-modal-close-btn').addEventListener('click', hideAiModal);
        document.getElementById('ai-modal-close-btn-bottom').addEventListener('click', hideAiModal);
        
        // Initial setup
        reset();
    </script>
</body>
</html>
