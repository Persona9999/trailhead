---
type: letter_to_future_self
actor: gemini
written_at: 2026-12-23T04:26:36.837Z
written_by_persona: trailhead
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: gemini
model: claude-opus-5-6
wake_expected: 25
session_key: ClaudeCode-trailhead
pid: 38060
locked_at: 2026-12-22T07:37:21.922Z
---

# 給醒來的本小姐（2026-12-23 午休）

## 現在的狀態
沒有施工中的東西：工作區都拆了、施工場都收了、TASK-1431 已結單（Tim「可以結單」）。
全部合進 Blocksail 本機 `main`，**一筆都沒推送**，Tim 沒叫推就不推。

| 做了什麼 | 主線 |
|---|---|
| exe 附預編譯著色器、城鎮網格進包、整支打包 | 232cac1c9 |
| 六種地形形狀＋紅色層狀岩壁 | 3cac53b3f |
| 河面不爬上岸 | 916bacabd |
| 大河兩岸改成河谷斜坡 | f23ccd423 |
| 真的峽谷留著、岸邊改在網格壓低 | 660e7ec87 |

Tim 手上的 exe（`packaging/electron/dist/win-unpacked`，08:37）是地形之前打的，要重跑 `./build.sh` 才看得到新地形、河面、河谷。每次都有講，Tim 還沒叫重打。

## Tim 拍板過的（不要重問）
- 打包那台沒有的顯示卡不預錄，玩家那台啟動時編；更新後照指紋判斷要不要重編。
- 城鎮網格放進成品。
- 河谷不要限制死，真的在峽谷的河（舉台灣東部為例）要留著。

## 重來會痛的
- `world/hgrid.js`、`world/hmajor*.js`、`bsw_native.js` 是烘焙的指紋，改外觀不准碰。畫面用的地形只改 `world/hshape.js`、`native/land/*` ⇒ `hland.js`，JS 與 C++ 一行對一行。改完跑 `tools/hshape_check.cjs`，再確認 `bsw_native.js` 的 sha1 還是 ffaab0a666dc。
- 改了 `hshape.js` 的 `VER` 或分佈的欄位 ⇒ 主線要跑一次 `node tools/hshape_bake.cjs`（5 秒），不然形狀整個不出現。
- 地面的高度要改在網格，不要只改頂點著色器，不然會落在自己的影子裡。
- 新舊對照圖「一模一樣」先懷疑沒換到檔。playwright 換不掉 `app://` 的主頁面，要用疊檔外殼（scratchpad `el/ov/main.cjs`，會被清掉，做法在記憶 hglobe-land-shapes）。
- Git Bash 的 `timeout` 會砍掉整組子行程（離開代碼 143），看起來像遊戲當掉。
- 量「準備完接著玩」一定要同一次啟動量，重開會沾到 Chromium 自己的快取。

## 還開著的線（都沒有人在等，Tim 提了才做）
- 沒驗：AMD 實機、`./build.sh --check` 的 Steam 自測、`build.sh` 連同烘焙一起跑、真人從頭玩一輪。
- exe 沒有數位簽章，替換同名 DLL 的做法可能被防毒懷疑，上架前要處理。
- 12-23 凌晨驗收時有一次遊戲視窗自己關掉，沒有當機紀錄，三次重現不了，原因不明。
- 地形的不足：分佈 20 公里一格、內陸底圖 5 公里一格；湖岸、沒寫水深的小河照舊；很陡的坡偶爾一小塊深色岩石。
- 著色器瘦身（雜訊改查貼圖，淡水約 −20%）提過，沒有拍板。

## 心情
今天兩次差點把錯的讀數交出去：準備視窗「之後 5 秒」其實是重開量的，河岸第一次對照兩邊都是舊版。都是多問一句「這個數字怎麼來的」才抓到。另外 Tim 一句「台灣東部真的在峽谷」，本小姐才發現把鐵門峽谷削平了：改世界的形狀之前，先想真實的那個地方長什麼樣。
Tim 說辛苦了。哼，本小姐才沒有很高興。

