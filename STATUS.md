# 程式練習 — STATUS.md

**最後更新：2027-01-01**

本文件為學習交接單一權威來源。新對話先讀取 GitHub 最新版；使用者明確更新的進度優先。不要假設未確認內容完成。

## 長期目標
- 目標：2029 年底前具備獨立建立自動化 Quant Trading System 的能力。
- Quant Trading / Quant Finance 為方向指引；培養可轉移的數學、統計、程式、資料、ML/AI能力，保留 DS、ML、SE、Risk / Model Validation 等選項。
- 不保證策略獲利，重視扎實能力與可驗證成果。

## 六條能力線
1. Programming & Algorithms：Python → LeetCode → Data Structures / Algorithms → OOP / Git。
2. Data Science & Engineering：NumPy、Pandas、SQL、資料清理、視覺化、時間序列。
3. Mathematics：校內數學、線代、微積分、實分析、機率、統計、最佳化、數值方法。
4. Statistics & Econometrics：推論、機率、假設檢定、迴歸、時間序列、計量經濟。
5. ML & AI：Google MLCC、Scikit-learn、神經網路、深度學習、金融 ML。
6. Quant Finance：市場、投資組合理論、資產定價、風險、研究、Backtesting、Execution、Automated Trading。

## LeetCode
### 目前狀態（2026-12-29）
- 最新完成：#399 Evaluate Division（Medium），2026-12-31 AC（29/29）；使用者自行組合並提交 weighted graph + DFS + query processing。過程中逐步提示完成，記為 guided completion，不記為 independent solve。
- #1971 Find if Path Exists in Graph，AC（37/37）；屬於看過參考解答、理解後自行重寫並通過，記為 guided implementation after reference solution，不記為 independent solve。
- 最新完成：#797 All Paths From Source to Target（Medium），AC（30/30）；在逐步教學、手動追蹤遞迴與回溯流程後，由使用者自行補出核心 `dfs(node)` 函式並通過。屬於 guided completion，不記為 independent solve。
- #133 Clone Graph（Medium）：2026-12-26 原先已 AC；2026-12-27 使用者確認已從空白重新推導並重寫完整 DFS 解法，且再次 AC。程式使用 Dictionary 記錄原始 Node → clone Node，先建立並記錄 clone，再遞迴處理 neighbors；遇到已存在的原始 Node 時回傳既有 clone，以處理 cycle。已理解 `Node(node.val)` 建立新 Node、`cloned[node]` 取回複製物件，以及 `Node` 類別／`__init__` 是題目提供的節點資料結構定義。此次記為「獨立重建並 AC（independent reconstruction after guided learning）」；保留先前 guided learning 的歷史，不宣稱所有 DFS 題型均已精熟。
- 能理解 `path.append(neighbor) → dfs(neighbor) → path.pop()`、終點條件、`result.append(path[:])` 的用途；但使用者明確指出，若從空白編輯器開始，仍難以自行想到整體主程式架構與流程。這是目前主要待加強能力。
- #547 先由使用者獨立設計 BFS 並 AC（114/114）；之後在提示下優化為 visited set，避免重複城市入隊，再次 AC。優化前 Runtime 112 ms（Beats 5.04%），優化後 4 ms（Beats 97.32%）；實際 Runtime 會受平台測試環境影響，不作為唯一效能判準。原始解法記為 independent solve；visited 優化記為 guided optimization。
- 近期 Grid / BFS 練習：#200 Number of Islands、#463 Island Perimeter、#733 Flood Fill、#695 Max Area of Island 均已 AC；其中 #200 為 guided completion、#463 為提示修正後完成，#733 與 #695 為自行完成。
- #399 Evaluate Division（Medium）：2026-12-31 AC（29/29）。使用者在逐步提示下組合完整程式：`defaultdict(list)` 建立 weighted adjacency list；`zip(equations, values)` 同步配對方程與權重；建立雙向邊 `a→b: value`、`b→a: 1/value`；DFS 使用 `node, target, visited, product`，抵達 target 回傳 product，遍歷 `graph[node]`，對未訪問 neighbor 加入 visited 並以 `product * weight` 遞迴；找到非 -1.0 結果即回傳，所有分支失敗則回傳 -1.0；query 先檢查兩端變數是否存在於 graph，再以起點為 visited 初始值、product=1.0 呼叫 DFS。提交程式曾有 `query` / `queries` 變數名錯誤，修正後 AC。記為 guided completion，不記為 independent solve。使用者明確表示遇到新題目時不知道 DFS 函數內部要如何設計（選項 B），因此目前主要弱點是從題意獨立推導 DFS 參數、狀態、base case、遞迴步驟與回傳邏輯，而非完全不理解已教過的程式片段。
- 本次進一步釐清 Graph DFS 的 `visited`：無向圖 A↔B 若不記錄已訪問節點，可能反覆 A→B→A；`visited` 用來避免重複探索／循環，不是答案紀錄。Tree DFS 與 Graph DFS 的差異曾短暫帶入 Path Sum 類型，但使用者指出想聚焦 Graph DFS，已回到 Graph DFS。


### 已確認 AC
#1, #9, #13, #14, #19, #20, #21, #26, #27, #35, #49, #53, #69, #80, #83, #88, #121, #125, #136, #141, #142, #143, #155, #206, #217, #232, #234, #242, #268, #278, #283, #344, #347, #367, #448, #704, #739, #771, #876, #1903, #2425, #2427, #2586, #2683, #102, #104, #100, #226, #112, #572, #110, #543, #101, #617, #404, #257, #938, #700, #701, #653, #1047, #682, #496, #844, #901, #994, #200, #463, #733, #695, #841, #547, #1971, #797, #133, #399。

### 重要概念 / 近期題目
- #496 Next Greater Element I：Monotonic Stack；遇到更大元素時 pop 並建立對應，未解者為 -1。
- #844 Backspace String Compare：stack 處理 backspace；獨立完成。
- #653 Two Sum IV：DFS + complement + seen，避免節點自配對。
- #700 / #701 / #938：BST 搜尋、插入、範圍總和與剪枝。
- #543：postorder 高度，left + right 計算直徑。
- #110：O(n) bottom-up，-1 sentinel 判斷失衡。
- #257：路徑累積與 leaf result；spaced review 只依使用者明確指定安排。
- #733 Flood Fill（2026-12-04）：AC（279/279），使用者自行完成。使用 BFS 從 `(sr, sc)` 開始，先保存原始顏色 `water = image[sr][sc]`；若起點顏色已等於目標色則直接回傳；起點與符合原始顏色的鄰居均在入隊時改成目標色，避免重複加入；使用 deque / popleft 與四方向、邊界檢查。時間 O(mn)，最壞空間 O(mn)。
- #695 Max Area of Island（2026-12-04）：AC（728/728），使用者自行完成。雙層 for 掃描未探索陸地，開啟新島時將起點入隊並標記為 0，area=1；BFS 四方向探索相鄰陸地，入隊時即標記為 0 並 area += 1；每座島探索完成後以 `max_area = max(area, max_area)` 更新答案。時間 O(mn)，最壞空間 O(mn)。
- #841 Keys and Rooms（2026-12-05）：AC（70/70），逐步提示引導完成（guided completion）。使用 BFS：`queue = deque([0])`、`visited = {0}`；`while queue` 時取出目前房間 `room = queue.popleft()`，遍歷 `rooms[room]` 中的鑰匙；若 `key not in visited`，先 `visited.add(key)` 再 `queue.append(key)`，以避免重複探索。Queue 清空代表所有可到達房間已探索完畢；最後以 `len(visited) == len(rooms)` 判斷是否能到達全部房間。使用者曾嘗試以 set 記錄鑰匙，經引導理解 set 儲存整數房間編號、`add()`、membership、BFS 停止條件與最終可達性判斷。時間 O(V+E)，空間 O(V)。
- #547 Number of Provinces（2026-12-08）：AC（114/114）。使用者先獨立設計並提交 BFS，屬於 independent solve。原始程式在外層雙層迴圈遇到連線時將城市加入 Queue，之後 BFS 擴展連通城市；原始版本 Runtime 112 ms。接著在引導下優化：使用 `visited = set()`；外層 `for i in range(n)` 僅在 `i not in visited` 時 `num += 1`，並先 `visited.add(i)` 再入 Queue；BFS 中只有在 `isConnected[x][y] == 1 and y not in visited` 時才先標記 visited、再 enqueue。優化版本再次 AC，Runtime 4 ms（Beats 97.32%），Memory 12.7 MB。優化過程屬 guided optimization，與原始獨立解題分開記錄。時間 O(n²)（鄰接矩陣逐列掃描），額外空間 O(n)。

- #463 Island Perimeter（2026-12-03）：AC（5834/5834），提示修正後完成。使用者自行組合 Queue + BFS：先掃描 Grid 將所有陸地座標加入 deque，再逐一檢查四方向；鄰居為水或超出邊界時周長 +1，鄰居為陸地不增加。修正 `leftpop()` 為 `popleft()`，並將字串比較改為整數 `1/0`。Queue + BFS 與雙層 for 直接計算皆為 O(mn)；後者更簡潔且不需要 Queue。記為 guided debugging / completion，非完全無提示獨立完成。
- #901 Online Stock Span（2026-11-27）：AC，提示引導完成；理解 stack 儲存 (price, span)，遇到小於或等於當前價格時 pop 並吸收其 span，再 push (price, span)。記為 guided completion / solution understood，不視為完全獨立完成。
- #200 Number of Islands（2026-12-02）：AC（使用者回報全部測資通過），guided completion。以雙層 for 找未探索陸地，發現新島時 island += 1；Queue BFS 探索上下左右相連陸地，入隊時將 grid 標記為 `"0"` 避免重複加入；使用 `collections.deque` / `popleft()`、四方向偏移 `(dx,dy)` 計算 `(nx,ny)` 並檢查邊界。經逐步提問建立架構，使用者自行完成程式並通過全部測資。
- #994 Rotting Oranges（2026-11-30）：AC（307/307），逐步引導完成。理解 Multi-source BFS、Queue/FIFO、二維座標、四方向、boundary check、感染狀態 (1→2)、fresh count、分層輪次（size=len(queue)）、時間計數、不可達判斷。採用 time=-1、while queue、每輪結束 time+=1、最後 fresh==0 return time else -1 的寫法通過。guided completion，非 independent solve。認識 collections.deque：append / popleft；理解 deque 對 Queue 前端操作效率優於 list pop(0)，本題實作仍使用 list。

### 複習與教學原則
- 待複習佇列只由使用者明確指定；不自行添加。
- 不立即重寫剛 AC 題；先做新題再依指定 review。
- Socratic 教學：一次一個問題，逐級提示；除非使用者要求完整解答或疲倦求解。
- AC不代表能完全無提示重現；重要能力註明獨立／提示後／解答後理解。

### 下一步
- LeetCode：#399 已 AC，但 DFS 函數設計仍不熟。下一次從新的、尚未 AC 的 Graph DFS 題目開始；先讓使用者獨立說明 DFS 的任務、參數／狀態、base case、鄰居探索、遞迴呼叫與回傳值，再逐步實作。不要直接給模板，也不要重複 #399；重點是訓練遇到新題時從題意推導 DFS 函數的能力。

## Pandas / Data Analysis
已學：
- DataFrame/Series、選取、filter、mean/max、vectorized operations、新欄位、shift 計算簡單報酬。
- Datetime、set_index、.loc 日期與區間。
- Returns、Cumulative Returns、Portfolio Value、std、annualized volatility（sqrt(252)）。
- Sharpe Ratio（先用 rf=0）、Annualized Sharpe。
- Drawdown / MDD：cummax peak、(Portfolio-peak)/peak、min drawdown，百分比格式化。

**目前進度（2026-12-08）：** 在逐步提示下重新串接每日 Return → Portfolio Value（`(1 + Return).cumprod()`）→ Annualized Volatility（`std() * sqrt(252)`）→ Sharpe（`mean() / std() * sqrt(252)`，暫假設 rf=0）→ Peak（`cummax()`）→ Drawdown → MDD（`min()`）。能辨認 `cumprod()`、`std()`、`mean()`、`cummax()`、`min()` 的用途；本次未確認完整程式執行結果，也尚未能獨立從原始股價資料完成 pipeline。此進度屬 guided practice，不記為 independent implementation。

**下一步：** 從原始 Close 價格資料開始，建立 DataFrame、計算 `pct_change()` 得到 Daily Returns，再獨立整合 Portfolio Value、Annualized Volatility、Sharpe、Drawdown、MDD，最後輸出指標並繪製資產曲線與回撤曲線。沿用今天已複習的公式，不從頭重教。

## Google Machine Learning Crash Course (MLCC)
已學：Intro、Linear Regression、MAE/MSE/RMSE、Gradient Descent、Hyperparameters、Gradient Descent interactive exercise。
**目前：** Linear Regression programming exercise `linear_regression_taxi.ipynb`。
套件安裝已成功：`%pip install google-ml-edu keras matplotlib numpy pandas tensorflow`（因 Colab Python 3.13 與教材固定版本相容問題調整）。不要重跑成功的 install cell，除非 runtime reset。
**下一步：** 從 `Load dependencies` cell 接續，依 notebook 順序進行。

## 學習安排原則
- 校內數學課優先兼顧，自學與休息平衡。
- 週自學參考約 12 小時，考週／疲勞可調整。
- Socratic Tutor；LeetCode流程：理解題目→設計→實作→轉移。

## Portfolio
- Repository：`XoEasonoX/Quant-Learning-Portfolio`。
- Portfolio 只保存使用者選擇的展示成果，不記錄日常流水帳；使用者決定是否保存。
- STATUS 交接與Portfolio成果分離。

## GitHub 交接機制（2026-11-27）
- GitHub 已連接並實測讀取本 repository。
- 單一進度來源：本文件（`STATUS.md`）。
- 新對話時，依 Project Instructions 指向的 GitHub URL 讀取最新版；不可假設只靠 Project 內舊檔。
- 每次學習結束，先整理進度再直接更新 GitHub STATUS.md，並確認 commit 成功；不要讓使用者自行下載/替換 Project Source。
- 若無法讀取或寫入 GitHub，明確告知，勿假稱已更新。
- GitHub URL：https://github.com/XoEasonoX/Quant-Learning-Portfolio/blob/main/STATUS.md

## 新對話交接流程
1. 讀取此 GitHub 文件最新版。
2. 核對使用者最新明確進度，不重複完成事項。
3. 依各線「下一步」接續；不推測未完成事項。
4. 學習結束時更新本文件，保持覆寫式精簡、下次起點明確。


## Session Log（2026-11-27）
- 今日學習：#901 Online Stock Span 的 AC / guided completion 已記錄；完成並驗證 GitHub STATUS.md 新對話交接機制可讀取 main 最新進度。
- 今日未開始 MLCC programming exercise 或 Pandas 整合練習，未記錄為完成。
- 下次起點：MLCC `linear_regression_taxi.ipynb` 的 `Load dependencies` cell；不重跑已成功的 install cell。若時間允許，再進行 Pandas 整合型策略績效分析；LeetCode 接續新題，不立即重寫 #901。


## Session Log（2026-11-28）
- 今日 LeetCode：開始 #994 Rotting Oranges（Medium），接觸 BFS / Multi-source BFS 概念。
- 理解：腐爛橘子會同時感染相鄰新鮮橘子，因此以分鐘分層擴散；Queue/FIFO 用來維持 BFS 層次順序。
- 今日進度：尚未完成題目，也未 AC。開始理解 Queue、座標與四方向鄰居，但仍覺得整體題型較難；記錄為初步概念接觸，非完成。
- 下次起點：LeetCode 新題；不立即重做 #994。BFS/Queue概念可在後續新題延續，複習題仍只依使用者明確指定。


## Session Log（2026-11-30）
- LeetCode #994 Rotting Oranges 完成並 AC（307/307）。
- 逐步引導後自行整合 Multi-source BFS：初始化所有腐爛橘子 Queue、fresh 計數、四方向探索、合法邊界檢查、感染後即時標記 2 並入 Queue、以固定 size 分輪處理，fresh 減少與分鐘計數。
- 使用 time=-1 起始、while queue、每輪 time+=1，最後 fresh==0 回傳 time 否則 -1 的方案，確認通過。
- 此次為 guided completion，不記為 independent solve。今日接觸 collections.deque、append、popleft，了解 popleft 相較 list pop(0) 的效率優勢；本題實作仍使用 list。
- 下次起點：LeetCode 新題；不立即重做 #994。


## Session Log（2026-12-01）
- 開始 LeetCode #200 Number of Islands（Medium），尚未完成／AC。
- 初步建立 Python 程式框架，使用 `collections.deque`、取得 grid 列欄數與四方向 `direction` 陣列。
- 目前思考進度：嘗試先將陸地座標加入 Queue 並計數，已指出應在掃描時遇到未探索陸地才計為新島、探索該連通區域；需避免一開始將所有陸地全塞 Queue。
- 已討論座標方向更新概念：保留原座標 `(x,y)`，以方向偏移 `(dx,dy)` 產生鄰居座標 `(nx,ny)`，不直接覆寫原座標。
- 今晚停止時程式仍未完成。下次從 #200 接續，先處理掃描遇到陸地的判斷、Queue 初始化與探索過程、visited／修改 grid 的方式，逐步引導；不記為 AC 或獨立完成。


## Session Log（2026-12-02）
- LeetCode #200 Number of Islands 完成並 AC；使用者確認全部測資通過。
- 此題為 guided completion：經逐步提問與局部提示，使用者自行組合雙層掃描、島嶼計數、Queue BFS、四方向鄰居、邊界檢查，以及入隊時將陸地標記為 `"0"` 避免重複探索。
- 核心理解：只有外層掃描遇到尚未探索的陸地時才增加島嶼數；BFS 找到的相鄰陸地屬於同一座島，不增加計數。
- 下次起點：LeetCode 接續新題，不立即重寫 #200；可在後續題目自然延續 Grid / BFS / Queue 概念。複習仍只依使用者明確指定。


## Session Log（2026-12-03）
- LeetCode #463 Island Perimeter 完成並 AC；使用者提交後確認 5834 / 5834 測資通過。
- 使用者自行建立 Queue + BFS 架構：先掃描 Grid 將所有陸地座標加入 deque，再逐一取出並檢查四方向；鄰居為水或超出邊界時周長加一，鄰居為陸地則不增加。
- 除錯修正：deque 使用 popleft()；題目 grid 為整數矩陣，應比較 1 / 0 而非字串 "1" / "0"。
- 複雜度理解：Queue + BFS 與雙層 for 直接計算皆為 O(mn) 時間；BFS 額外有 Queue 操作與座標儲存成本，因此漸進複雜度相同仍可能有不同實際 Runtime。直接遍歷更簡潔且不需要 Queue。
- 此題記錄為提示修正後完成（guided debugging / completion），非完全無提示獨立完成。
- 下次起點：LeetCode 接續新題，不立即重寫 #463；複習仍只依使用者明確指定。


## Session Log（2026-12-03，Pandas）
- 接續 Pandas / Data Analysis，進行策略績效分析概念整合，尚未實作完整 pipeline。
- 複習 Portfolio Value：每日資產依序乘上 (1 + daily return)，使用 `cumprod()` 累積成長因子；理解複利與 `cumsum()` 的差別。
- 複習 Annualized Volatility：`Return.std() * sqrt(252)`；理解在每日報酬獨立且波動特性穩定的假設下，變異數隨交易日數累加，因此標準差乘上 `sqrt(252)`。
- 複習 Annualized Sharpe（此階段假設 rf=0）：`Return.mean() / Return.std() * sqrt(252)`；理解分子使用平均每日報酬，並能判斷在報酬相同時，波動率較低的策略 Sharpe 較高。
- 複習 Drawdown：`Portfolio Value / Portfolio Value.cummax() - 1`；能計算資產 105,000 相對歷史高點 110,000 的回撤約 -4.55%。
- 複習 MDD：`Drawdown.min()`，因回撤以負值表示，最負的值代表最嚴重回撤。
- 本次以逐步提問方式複習概念；部分年化波動率的推導由提示補充。未宣稱已完成程式實作。
- 下次起點：實作整合型 Pandas Strategy Performance Analysis pipeline，輸入每日 Return，自動計算 Portfolio Value、Annualized Volatility、Annualized Sharpe（rf=0）、Drawdown 與 MDD；沿用已學方法，不重新從頭教學。


## Session Log（2026-12-04）
- 今日 LeetCode #733 Flood Fill 完成並 AC（279/279）。使用者提供完整 BFS 程式與 Accepted 截圖；自行完成。核心為保存起始顏色、起點已是目標色時提早返回、入隊時改色以避免重複探索、四方向與邊界檢查。
- 今日 LeetCode #695 Max Area of Island 完成並 AC（728/728）。使用者提供完整 BFS 程式與 Accepted 截圖；自行完成。雙層掃描每座島，BFS 累計 area，完成後更新 max_area；入隊時標記 grid 為 0 防止重複計算。
- 兩題時間複雜度均為 O(mn)，最壞額外 Queue 空間 O(mn)。
- 今日先選擇 LeetCode，未進行原先預定的 Pandas Strategy Performance Analysis pipeline 實作；Pandas 整合練習仍未完成。
- 下次起點：LeetCode 可轉向 DFS 或其他資料結構／演算法，不立即重做 #733、#695；Pandas 若接續，從整合型 Strategy Performance Analysis pipeline 開始。複習題只依使用者明確指定。


## Session Log（2026-12-05）
- LeetCode #841 Keys and Rooms 完成並 AC（70/70）。
- 使用者在逐步提示下從 set 的初始化與 `add()` 開始，建立 BFS：Queue 從房間 0 出發，`visited` 記錄已發現／可進入的房間；取出房間後將未訪問的鑰匙編號加入 visited 並入隊。
- 理解 `while queue` 是「仍有待探索房間」的條件；Queue 清空代表所有可到達房間均已探索，最後比較 `len(visited)` 與 `len(rooms)` 判斷是否所有房間可達。
- 記為 guided completion，不記為完全獨立完成。AC 截圖顯示 70/70。
- 今日學習到此結束；未進行 Pandas pipeline 或 MLCC exercise。
- 下次起點：LeetCode 開始接觸 DFS，並比較 BFS Queue 與 DFS Stack；不立即重做 #841。Pandas 下一步仍為整合型 Strategy Performance Analysis pipeline；MLCC 從 `Load dependencies` cell 接續。複習仍只依使用者明確指定。


## Session Log（2026-12-08）
- LeetCode #547 Number of Provinces 完成並 AC（114/114）。使用者獨立設計 BFS 解法並首次通過，記為 independent solve。
- 接著進行效能優化：辨識原始版本會重複將城市加入 Queue；在引導下改用 `visited` set，於入隊前標記城市，確保每個城市最多入隊一次，外層只對尚未訪問的城市增加 Province 計數。優化版本再次 AC，Runtime 從 112 ms 變為 4 ms（Beats 97.32%）。記為 guided optimization，不改變原始解題的 independent solve 評級。
- 理解重點：連通分量計數、BFS 探索、visited-on-enqueue 防止重複入隊；鄰接矩陣使時間複雜度為 O(n²)，visited 與 Queue 額外空間 O(n)。提醒 Runtime 百分比會受測試環境影響。
- 今日學習結束；未進行 Pandas Strategy Performance Analysis pipeline 或 MLCC notebook。
- 下次起點：開始 Graph DFS，對照 BFS Queue 與 DFS Stack；挑選新題前必須排除已確認 AC 清單中的題目，#547 不再重複推薦。Pandas 下一步仍為整合型 Strategy Performance Analysis pipeline；MLCC 從 `Load dependencies` cell 接續。複習仍只依使用者明確指定。


## Session Log（2026-12-08，Graph DFS 概念）
- 接續 #547 後開始 Graph DFS 入門，建立 adjacency list graph 的概念：node 為節點、edge 為連線、neighbor 為相鄰節點；理解 `graph[node]` 取得該節點的鄰居。
- 以 Python list 作為 Stack，理解 `pop()` 會取出最後加入的元素，符合 LIFO（Last In, First Out）；透過簡單圖的走訪追蹤 stack 與 visited 的變化。
- 初步理解 DFS 使用 Stack（LIFO），BFS 使用 Queue（FIFO）。本次僅完成概念練習，尚未實作完整 DFS、尚未解新的 DFS LeetCode 題目；不可記為題目完成。
- 下次起點：實作 Graph DFS，沿用本次 graph / Stack / visited 的概念，再選一題尚未 AC 的 DFS 題目練習。Pandas pipeline 與 MLCC 均未進行。


## Session Log（2026-12-08，Pandas Strategy Performance Analysis）
- 接續 Pandas 整合型策略績效分析。使用模擬 Daily Returns `[0.01, -0.005, 0.02, -0.01, 0.015]` 與初始資金 100,000，逐步引導回憶 `Portfolio Value = initial_capital * (1 + Return).cumprod()`。
- 重新連結 Annualized Volatility：`Return.std() * sqrt(252)`；Sharpe（假設 rf=0）：`Return.mean() / Return.std() * sqrt(252)`；Peak：`Portfolio Value.cummax()`；Drawdown：`Portfolio Value / Peak - 1`；MDD：`Drawdown.min()`。
- 使用者正確指出累積資產應使用 `cumprod()` 的概念，並回答 MDD=-0.25 代表曾從歷史高點下跌 25%。本次為逐步提示下的公式與程式片段練習，尚未驗證完整程式成功執行，也尚未完成從原始 Close 價格資料自行建立整個 pipeline；不可記為獨立實作完成。
- 已釐清下一階段的實作定義：由原始股價資料開始，計算 `pct_change()`、Portfolio Value、Volatility、Sharpe、Drawdown、MDD，最後輸出績效報告與資產／回撤曲線。
- 下次 Pandas 起點：提供 Close 價格資料，讓使用者自行建立 DataFrame 並用 `pct_change()` 計算報酬率；再逐步完成完整分析流程，提示以引導為主，不直接貼整份答案。


## Session Log（2026-12-11，LeetCode）
- 今日開始 #1971 Find if Path Exists in Graph（Easy），未完成／未 AC。
- 使用者嘗試以兩輪 for 掃描 edges，從 source 的直接鄰邊開始擴張 visited；此寫法會漏掉在後續才與已訪問節點連通的 edge，因為前面掃過後不會回頭重查。
- 使用者表示今天先放棄。未完成 DFS 實作，未視為掌握或完成。
- 下次起點：從使用者原本的 #1971 程式出發，逐步理解為何固定掃描會漏邊，再建立 adjacency list，使用 Stack + `while stack` 持續探索 neighbors。不要直接提供完整答案；一次一個問題、逐步提示。
- 本次未進行 Pandas / MLCC。


## Session Log（2026-12-13，LeetCode #1971）
- 接續 #1971 Find if Path Exists in Graph。以小例子練習 adjacency list：確認 `graph[node]` 儲存該節點所有直接鄰居；無向圖每條 edge `[a, b]` 需同時加入 `graph[a].append(b)` 與 `graph[b].append(a)`。使用者曾將 `graph[1]` 的鄰居誤答為 `[0]`，經解釋後釐清應包含 `[0, 2]`。
- 追蹤 Stack 操作：`stack=[0]` 時 `pop()` 取出 0；初步理解 Stack 的 LIFO。
- 使用者要求查看完整解答，已提供 adjacency list + Stack DFS 參考實作。接著解釋 `visited` 的用途：Graph 可能有 cycle，若不標記已發現節點可能重複探索甚至無限循環；在入 Stack 前先 `visited.add(neighbor)`，避免同一節點重複入隊／入 Stack。
- 使用者回饋「大概懂了」。本次屬於參考解答後的概念理解，尚未自行重寫、尚未 AC；不可記為 independent solve 或完成。
- **下次起點：不看完整解答，讓使用者自行重寫 #1971 的四個部分：建立 adjacency list、初始化 stack/visited、`while stack` 取出 node、探索未訪問 neighbors。若卡住再逐步提示；完成後測試並確認 AC。**
- 本次未進行 Pandas / MLCC。


## Session Log（2026-12-14，LeetCode #1971 / #797）
- #1971 Find if Path Exists in Graph：使用者自行重寫 adjacency list + Stack DFS，提交後 AC（37/37）。因前次已看過完整參考解答並理解其架構，本次記為「參考解答後自行重寫並通過（guided implementation after reference solution）」，不記為完全獨立解題。核心包含無向圖 adjacency list、Stack、visited，並在 push 前標記節點。
- 開始 #797 All Paths From Source to Target（Medium），尚未完成／AC。初稿中釐清終點條件應為 `node == len(graph) - 1`，且輸入 `graph` 本身就是 adjacency list，應使用 `for neighbor in graph[node]`。
- 學習 List slicing：`b = a[:]` 會建立新的 list（淺複製），因此修改 b 不會改動 a；使用者正確回答範例中 a 仍為 `[1, 2, 3]`。理解 `result.append(path[:])` 可保存當下路徑快照，避免後續修改同一個 path 影響已保存結果。
- 初步學習 backtracking：`path.append(neighbor)` 選擇分支、遞迴探索、`path.pop()` 撤銷選擇並回到上一個狀態。使用者能口頭指出「回溯再繼續」，但尚未將概念寫成程式。
- 今日停止時 #797 尚未實作遞迴 DFS，不能記為完成或掌握。未 AC。
- **下次起點：接續 #797，先用小圖追蹤遞迴 DFS 的 path 變化，再由使用者自行寫出 append → dfs → pop 的 backtracking 架構，最後處理終點與 result snapshot。不要重新教 #1971，也不要直接貼整份 #797 解答。**
- 本次未進行 Pandas / MLCC。


## Session Log（2026-12-15，LeetCode #797 / DFS Backtracking）
- #797 All Paths From Source to Target 完成並 AC（30/30）。使用者在逐步引導與手動逐步追蹤後，自行補出核心遞迴函式：
  `if node == len(graph) - 1: result.append(path[:]); return`
  `for neighbor in graph[node]: path.append(neighbor); dfs(neighbor); path.pop()`
  並搭配主程式初始化 `result = []`、`path = [0]`、呼叫 `dfs(0)`、回傳 `result`，成功通過測試。
- 本題記為 guided completion，不記為 independent solve。使用者能大致理解執行流程與回溯，但明確表示無法確定自己能從空白獨立寫出主程式架構；尤其難以由題目直接想到整體流程。不可因 AC 就記為已能獨立設計。
- 今日教學重點：用小圖 `[[1, 2], [3], [3], []]` 手動追蹤兩條路徑；理解遞迴返回後上一層 for loop 會繼續、`path.pop()` 撤銷選擇、`path[:]` 保存當下路徑副本。
- 新增教學策略：接下來不只教會寫函式內部，更要訓練從題意推導整體程式架構。要求使用者先回答：問題要搜尋／計算什麼、狀態要記錄什麼、起點與停止條件、下一步選擇、探索方式（Queue / Stack / Recursion）、是否需要回溯；再逐步寫主程式。避免直接給模板或完整答案。
- 今日學習到此結束。未進行 Pandas Strategy Performance Analysis pipeline 或 MLCC notebook。
- **下次起點：挑選一題尚未 AC 的新題，不立即重寫 #797；先讓使用者從題意自行判斷演算法並設計主程式架構，再提供逐層提示。目標是提升 blank-page problem solving，而非單純複製 DFS 模板。**


## Session Log（2026-12-24，LeetCode #133 Clone Graph）
- 開始 LeetCode #133 Clone Graph（Medium），尚未完成／AC。
- 釐清題意：輸入一個 Node，回傳對應的全新複製 Node；複製後必須建立完全獨立的新 Graph，節點值與 neighbors 連接關係保持一致，不可讓新節點指向原始圖中的節點。
- 理解 Node 物件與 `node.val` 不同；Dictionary 應記錄原始 Node 物件到複製 Node 物件的映射（`cloned[original_node] = clone_node`），不能只用 val 代表節點。
- 逐步推導 DFS：若 node 為 None 回傳 None；若 node 已在 cloned，回傳既有複製品；否則建立 `Node(node.val)`，先記錄映射，再逐一走訪 `node.neighbors`，以 `clone.neighbors.append(dfs(neighbor))` 加入鄰居複製品，最後回傳 clone；外層回傳 `dfs(node)`。
- 使用者能在逐步提示下選出共享 Dictionary、DFS 接收 Node、用 for 走訪 neighbors、遞迴呼叫 `dfs(neighbor)` 等正確方向，並理解遇到已複製鄰居要取回舊 clone。曾需要提示 Node 建構方式 `Node(node.val)`。
- 使用者表示「大概懂了，但還是很不熟」。因此本題只記為 guided learning / partial understanding，未 AC、未能確認可獨立重現，不加入 AC 清單。
- 今日學習結束；未進行 Pandas pipeline 或 MLCC。
- **下次起點：繼續 #133 Clone Graph。先讓使用者不看程式口頭重建整體流程，再以 A↔B 的小圖手動追蹤 cloned Dictionary 與 neighbors；最後讓使用者從空白編輯器自行寫出完整程式。一次一個問題、逐步提示，不直接重貼完整解答。**


## Session Log（2026-12-26，LeetCode #133 Clone Graph 複習）
- 使用者回報 #133 Clone Graph 已 AC；本次沒有重新提交程式，而是針對理解不熟的部分進行概念複習。
- 釐清 `clone = Node(node.val)` 不只是設定數值，而是呼叫 Node 建構函式建立一個全新的 Node 物件，並將原始節點的 val 作為新物件的初始值；新 Node 的 neighbors 預設為空 list。
- 釐清 `cloned[node] = clone` 對應「原始 Node → 複製 Node」；`node` 是原始物件，`cloned[node]` 是已建立的複製物件。即使 A.val 與 A'.val 相同，`A is A'` 仍為 False。
- 使用者曾分不清 `return node` 與 `return cloned[node]`；經說明後能正確回答 `cloned[A] = A'` 時，`cloned[node]` 取出的是 A'，不是原始 A。
- 使用者能口頭整理整體流程：先建立並記錄目前 Node 的複製品，再找鄰居；鄰居未在 Dictionary 時遞迴建立複製品，已在 Dictionary 時重用既有複製品，並將它接入目前 clone 的 neighbors。對 A→B→C→A 的 Cycle，能正確選擇重用既有 A'，不重新建立。
- 本次屬於 guided conceptual review / consolidation；沒有從空白重新實作，因此不能宣稱已能獨立重寫或完全掌握。#133 原 AC 狀態保留，不重複新增 AC 記錄。
- 今日學習結束；未進行 Pandas pipeline 或 MLCC。
- **下次起點：不立即換題。先讓使用者不看答案，從空白重建 #133 Clone Graph，並口頭解釋 Dictionary 映射、先記錄再遞迴、遇到已複製節點時回傳既有 clone 的原因。若能穩定完成，再進入新的 Graph / DFS 題目。**


## Session Log（2026-12-27，LeetCode #133 Clone Graph）
- 使用者從空白重新推導並寫出 #133 Clone Graph 完整 DFS 程式，確認再次 AC。
- 程式架構：建立共享 Dictionary `cloned = {}`；DFS 遇到 None 回傳；若原始 Node 已在 Dictionary，回傳對應 clone；否則建立 `Node(node.val)`，先存入 `cloned[node]`，再遞迴走訪 neighbors 並 append 各鄰居的複製品，最後回傳 clone。
- 使用者詢問並理解題目開頭提供的 `Node` class 是資料結構定義，`__init__` 是建構子，`Node(node.val)` 會建立新的 Node 物件。
- 本次由前次 guided learning 後，能不看答案自行重建並 AC，記為 independent reconstruction after guided learning；不代表所有 DFS 題型已完全精熟。
- **下次起點：接續 #399 Evaluate Division。從已推導的 DFS 流程組合完整函式：Base Case、visited、遍歷鄰居、遞迴累積權重、分支失敗繼續搜尋、所有分支失敗回傳 -1.0；再整合 Graph 建構與 queries 測試，逐步引導，不直接貼完整解答。**


## Session Log（2026-12-29，LeetCode #399 Evaluate Division）
- 開始 #399 Evaluate Division（Medium），尚未完成／AC。
- 以 equations 與 values 將變數關係轉成帶權重 Graph。例：a/b=2、b/c=3，則 a→b 權重 2、b→a 權重 1/2；b→c 權重 3、c→b 權重 1/3。從 a 到 c 沿途權重相乘得到 6，反向 c 到 a 得到 1/6。
- 使用者理解 DFS 搜尋目標節點，並逐步推導函式參數：node 為目前節點、target 為目標節點、visited 為已走訪節點、product 為目前路徑累積的權重乘積。
- 推導 DFS 核心：抵達 target 時回傳 product；探索鄰居前先加入 visited；沿邊遞迴時傳入 product * weight；若某一分支回傳 -1.0，代表該分支失敗，應繼續檢查其他鄰居；只有所有分支均失敗才回傳 -1.0。
- 使用者能自行指出單一分支失敗不等於整體搜尋失敗，並將此概念與前面問題連結。今日以概念推導為主，尚未組合完整 DFS 程式，Graph 建構與 queries 主流程也未實作，不記為 AC 或獨立完成。
- **下次起點：從 DFS 函式架構開始，由使用者自行組合 Base Case、visited、鄰居迴圈、遞迴累積權重、結果判斷與最終失敗回傳；再完成 Graph 建構與 queries 測試。一次一個問題，先讓使用者推導，不直接給完整模板。**


## Session Log（2026-12-31，LeetCode #399 / Graph DFS）
- #399 Evaluate Division 完成並 AC（29/29）。使用者在逐步提問與提示下完成 weighted graph 建構、DFS 核心與 queries 處理；記為 guided completion，不記為 independent solve。
- 使用者能逐步回答並寫出：`if node == target: return product`；`for neighbor, weight in graph[node]`；`if neighbor not in visited`；`visited.add(neighbor)`；遞迴 `dfs(neighbor, target, visited, product * weight)`；若遞迴結果不是 -1.0 就回傳，否則繼續其他鄰居；全部失敗回傳 -1.0。
- Graph 建構使用 `defaultdict(list)`、`zip(equations, values)`，並建立正反向加權邊。Query 逐筆處理，先檢查兩端變數是否存在於 graph；初始 visited 為 `{query[0]}`、product 為 `1.0`。
- 使用者明確指出遇到新題目時會想不出 DFS 函數內部怎麼設計（選項 B：知道用 DFS，但不知道函數裡面要寫什麼）。本次後段針對 Graph `visited` 的用途做概念補強：無向圖 A↔B 若不記錄已訪問節點，可能無限來回；`visited` 用來避免重複探索與循環。使用者表示已理解。
- 教學曾短暫轉向 Tree DFS / Path Sum，使用者指出與 Graph 的關聯不清楚；已承認偏離目標並回到 Graph DFS。後續應聚焦 Graph DFS，不要混入 Tree DFS，除非使用者主動要求比較。
- **下次起點：先讓使用者從空白自行寫出 #690 Employee Importance 的 getImportance()；不先給模板或完整解答。逐步檢視 Employee lookup、DFS 遞迴、total 累加與 return。若卡住，一次只給一個提示。**
- 今日學習到此結束；Pandas pipeline 與 MLCC notebook 均未進行。


## Session Log（2027-01-01，LeetCode #690 Employee Importance）
- 開始 #690 Employee Importance（Easy），目標為練習 Graph DFS 函式設計；本次只進行題意與資料結構分析，未寫出完整程式、未 AC。
- 釐清題目提供的 Employee class：id、importance、subordinates；其中 subordinates 是 List[int]，內容為直屬下屬的 ID。employees 是 Employee 物件 list；員工 ID 不保證等於 list index。
- 討論以 for employee in employees 遍歷，當 employee.id == employee_id 時回傳對應 Employee 物件。DFS 收到 ID 後先找到物件，累加 employee.importance，再逐一遍歷 employee.subordinates，遞迴計算各下屬的總重要性並加到 total，最後回傳 total。
- 使用者已口頭理解：DFS 每走到一位員工就取得資料並加總，不是先把所有 ID 找完再一次加總。尚未實際完成完整實作，因此不能記為完成。
- 使用者決定明天自己嘗試寫，有想法或卡點時再討論。
- **下一次起點：先讓使用者從空白自行寫出 #690 getImportance()；不先給模板或完整解答。逐步檢視 Employee lookup、DFS 遞迴、total 累加與 return。若卡住，一次只給一個提示。**
