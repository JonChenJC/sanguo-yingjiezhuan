# 協作分工

## 原則
貴的額度做難的、便宜的做量的、免費的做驗證的。所有產出進本 repo，Muse 統一驗收後更新公開版。

## 角色
- **Muse（總管）**：派工、驗收、整合、公開連結與 repo 同步。Jon 只跟 Muse 講需求。
- **Claude Code（$100 訂閱，額度最貴）**：只做最難的——戰鬥引擎、地圖 Tilemap、鏡頭、數值平衡。本機跑，改完 push 分支，Muse 驗 diff。
- **Google Antigravity（AI Pro）**：主力寫 code——UI/UX、關卡內容、劇情文本、測試。直接操作 repo，做量大不燒腦的活。
- **Flow / Nano Banana（AI Pro）**：美術專用——武將立繪、兵種 sprite、地圖背景、戰鬥特效。當前最大弱點：sprite 未逐兵種重畫、地圖非手繪背景。
- **ChatGPT（免費版）**：不寫 code，只當試玩員——公開連結＋試玩指令挑 bug、評平衡。報告須附證據（截圖/重現步驟），沒真玩不算數。

## 流程
1. Muse 開票寫明目標/輸入/邊界/產出/驗收。
2. 執行者開分支做完 push，PR 說明附測試結果。
3. Muse 驗 diff 與實玩，通過才 merge 並更新公開連結。
4. 密碼/token/個資不進 repo。
