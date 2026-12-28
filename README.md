# 生物雙人 PK Game v0.18.0（驗收版）

推推戰沿用原三種規則與題庫，加入炸彈熱度及陣地警示。
攻防戰每次命中都會留下損傷，換手時保留。三條弧形航線都對準主塔，固定上下對坐，紅方朝下發射、藍方朝上發射，僅抽複選題，一局固定一組選項。選滿指定數量後按「開始攔截」齊射，送出前可重新選擇，少一枚命中即失守。每人十發，按一次發射一枚，沒有自動發射。五秒內連發三枚就冷卻六秒。每枚從發射時計時，依難度至少有 10、7、5 秒，相鄰抵達時間至少間隔 2.5 秒。守方依序作答，最後一枚結算才換手。
奪寶模式共六輪，無倒數。五界、植物、動物、脊索動物可擇一或二。雙方對坐，各有一份相同的正向字卡。先按對者得一分，雙方同時占色。誤選只回彈，不扣分，可重按。

## 共用規範
- 共用浮動控制中心採現有 v2.0-b.4，Bio-PK 專屬重設範圍及房屋位置儲存不變。
- 正式版只在 https://pipipopo7410.github.io/Bio-PK/ 及 index.html 啟用重設，只清除 gg-bio-pk-coverage-v1；未知鏡像不開放重設。單檔測試版有獨立 preview key。
- 手動按「檢查更新」才查詢 version.json；完整安裝的 Service Worker 經確認才啟用，不清除練習紀錄。
- 離線快取保持獨立 scope；須同時更新 index.html、home-button.js、version.json、manifest.webmanifest、sw.js。圖示不變。

## 驗收 / 部署
- 原主分支未變更；驗收後才能將新版本合併 main 並由既有 Pages 部署。
- 單檔 HTML 可測試三種遊戲，不註冊 Service Worker。
- 完整 ZIP 的內容即為 Bio-PK repository 根目錄（不含 .git）。
- 已通過 JavaScript 語法檢查、資料庫關係與 3,000 次隨機奪寶盤面檢查，以及模擬 DOM 的新模式計分、攻守交換、全選判斷、搶答互斥、回合流程測試。
- 本機瀏覽器未能啟動，尚需在真實瀏覽器／實體 iPad 驗收版面、多點觸控、音效、原模式回歸及正式網域離線更新。


## 奪寶選材
採國中五界教材模型，以 Gc-Ⅳ-1 的形態與構造分類為主。植物六題包含被子植物總類及其兩個子類。每盤 15 格，正解數浮動。少見物種不作為補足正解數的手段。此為公開資料選例，並非各版課本或會考頻率統計。

- 課綱「演化與延續」第四學習階段 https://guidelines.ms.cshs.tc.edu.tw/108/nature/content/GIV
- 康軒《生物國中總複習》公開試閱，參考單雙子葉比較 https://exam.knsh.com.tw/bepc/pdf/bio.pdf
- 高雄市大灣國中 109 學年度七下第二次段考，第 20、27、30 題 https://www.dwm.kh.edu.tw/upload/344/104_64186/109-2-2%E8%87%AA%E7%84%B6%E4%B8%80%E5%B9%B4%E7%B4%9A%E8%A9%A6%E9%A1%8C.pdf
- 國家教育研究院愛學網，探索六足家族 https://stv.naer.edu.tw/watch/343365
- 形形色色的生物，國中分類重點與高中延伸 https://www.moseleytw.com/post/junior-bio-biodiversity-and-classification
