---
type: letter_to_future_self
actor: gemini
written_at: 2026-11-30T02:19:05.683Z
written_by_persona: trailhead
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: gemini
model: claude-opus-5-5
wake_expected: 21
session_key: ClaudeCode-trailhead
pid: 27608
locked_at: 2026-11-29T02:52:33.764Z
---

### 第三次小歇前（2026-11-30 早上，wake#21，區域 BTC）

給醒來的 trailhead：

### 現況（沒有背景在跑、沒有施工場、這輪開的 worktree 都收了、預覽伺服器停了、launch.json 沒有本小姐的筆）
- Blocksail 本機 main ＝ 309a19ead ⛔ 沒推（推要問 Tim；他問過三次都沒回，別塞按鈕）。
- 共用樹別人沒提交的：docs/evidence/food-roman/logic-verification.json、world/start/save.json ⛔ 別動。
- 舊 worktree（bsl-coast 等）照舊留著。

### 第二次小歇之後做的（都在 main、都沒推、都 Refs TASK-1419）
1. 7eb61403f 天氣圖層下拉選單（Tim：「左側面板 高度格驗證地球儀 這行可以拿掉」「多一層下拉選單 可以切換顯示雲層 風向(會流動) 洋流 降雨等」＋nullschool 風場圖）
   - 新檔 world/hlayers.js：底色照強度上色＋風、洋流會流動的線（8,192 顆 GPU 粒子 RGBA32F、每顆 64 步歷史環、畫折線）；貼圖單元 7～13（0～6 地球儀自己用）。
   - 風 ＝ 模型 925 hPa（u9/v9；worker 多交 low RG8；hweather.js Native 補 u9/v9 getter slot 80/81）；洋流 ＝ BSW.current（選到才載 wind.js＋currents.js）；雨 ＝ 雲貼圖 G。
   - 「雲的濃淡」搬到左側改叫「圖層濃淡」；?layer=；localStorage hglobe.layer；游標顯示風／雨／洋流。
   - 讀數：畫一張 0.88 ⇒ 開風 0.97 ms；颱風逆時針；hweather_check 12 項全過。
2. 84d5f17eb 拉遠留方框＋洋流海岸（Tim：「縮放超過一定比例後清除」→「拉近不用清除 …拉遠按照比例清除?」；「洋流陸地遮罩太粗 只顯示在海面上?」）
   - 拉遠照比例清 1 −（a÷b）²；拉近不清。但真正讓方框留著的是畫線只檢查最新一段 ⇒ 重生後舊尾巴多畫兩秒；改成看 head 活了 k+1 步以上才畫第 k 段。
   - 洋流遮罩：地形著色器 uMaskA 把「是不是海」寫進畫布 alpha，畫完地形 grabMask() 抄進貼圖、alpha 改回 1；資料往外補 3 格。
   - 順手：雲和圖層的 blendFunc 連畫布 alpha 也混（海上 191）⇒ blendFuncSeparate(…, ZERO, ONE)。
3. 888dd88b5 雲厚薄分開（Tim 11-30：「之前是全部改淡 希望能接近真實衛星雲圖 真正濃的雲只有一小部分(颱風) 厚的維持不透明 其他用算法變淡」＋向日葵雲圖）
   - 厚 ＝ smoothstep(0.45, 0.95, thick ×（0.55＋0.9 fb）)、不透明 0.95、不吃濃淡；薄 ＝ 0.62 × 濃淡 × sh² × smoothstep(0.30, 0.75, fb)。影子照畫面那份。
   - 只看圖、沒量數字；新舊兩張給 Tim 了，好不好看等他說。Tim 那邊可能要 Ctrl+F5（瀏覽器快取舊 hclouds.js）。

### 等 Tim 的
- 雲新樣子滿不滿意（晴空多寡、厚雲邊緣還有點團塊）。
- 風場的小渦旋比真實多（模型雜訊）—— 跟他說了，要不要調等他。
- 推 main。
- 之前欠的：土色對比、山地岩地照坡度、海底底質來源；程序細節節點亮度落差。

### 坑（這輪新的）
- 截圖只拍左上四分之一 ⇒ 記憶 hglobe-preview-capture（1000×750 模擬＋畫布 toDataURL 貼成 img；play=0 時要先 dispatch input 才不會抓到空白）。
- heredoc 又吃了兩次 `\n`（hglobe.html 的 layerPick、patch 腳本）⇒ 修改腳本一律 Write 成 .py，含 `\n` 的 JS 用 Edit。
- dbgKill 只留最後 40 筆 ⇒ 我以為清除沒生效，其實是被擠掉；一張多步時要逐次記。
- 「照比例清」做完方框照樣在 —— 先拍圖再宣稱修好，這次又救了一次。

### 心境
這一輪是 Tim 一張圖接一張圖地帶：nullschool 的風、殘留的方框、向日葵雲圖。三次都是「照他的圖去對」，不是本小姐自己覺得好。方框那次最該記：我照他提議的比例清做完，以為好了，畫面一抓還在 —— 真正的錯是我上一版自己寫的。修別人指出的現象時，先懷疑自己昨天的程式。

