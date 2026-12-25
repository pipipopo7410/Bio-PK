# 生物雙人 PK Game v0.13.0（驗收版）

推推戰沿用原三種規則與題庫，加入炸彈熱度及陣地警示。
攻防戰雙方各十發，可單發或三連發，剩餘不足三顆時只能單發。各顆分別倒數 10、7、5 秒，答錯或超時扣一格。三連發使用當次同一題庫的三個選項。
分類奪寶戰共六輪，無倒數。五界、植物、動物、脊索動物與內分泌可擇一或二。把共用雙向卡拖至己方區域，每次正確加一、誤選扣一。

## 共用規範
- 共用浮動控制中心採現有 v2.0-b.4，Bio-PK 專屬重設範圍及房屋位置儲存不變。
- 正式版只在 https://pipipopo7410.github.io/Bio-PK/ 及 index.html 啟用重設，只清除 gg-bio-pk-coverage-v1；未知鏡像不開放重設。單檔測試版有獨立 preview key。
- 手動按「檢查更新」才查詢 version.json；完整安裝的 Service Worker 經確認才啟用，不清除練習紀錄。
- 離線快取保持獨立 scope；須同時更新 index.html、home-button.js、version.json、manifest.webmanifest、sw.js。圖示不變。

## 驗收 / 部署
- 原主分支未變更；驗收後才能將新版本合併 main 並由既有 Pages 部署。
- 單檔 HTML 可測試三種遊戲，不註冊 Service Worker。
- 完整 ZIP 的內容即為 Bio-PK repository 根目錄（不含 .git）。
- 已通過 JavaScript 語法檢查、資料庫關係與 3,100 次隨機奪寶盤面檢查，以及模擬 DOM 的新模式計分、攻守交換、全選判斷、搶答互斥、回合流程測試。
- 本機瀏覽器未能啟動，尚需在真實瀏覽器／實體 iPad 驗收版面、多點觸控、音效、原模式回歸及正式網域離線更新。
