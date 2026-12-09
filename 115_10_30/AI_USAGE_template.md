# 第四週 AI 使用紀錄

每欄簡短填寫，不必貼完整對話。沒用 AI，第一欄填「未使用」及原因，其餘免填；課堂測試仍要完成。使用模擬建議時，第一欄寫「教師模擬建議，未使用 AI 服務」，其餘依本人操作填寫。

| 欄位 | 記錄 |
|---|---|
| 使用工具 | GitHub Copilot |
| 使用目的與提問摘要 | 協助完成 RoverMission.java 中 runMission 的 switch 各指令邏輯（如 case 1 Explore 檢查能源是否足夠扣 6 並加 2 份樣本與計次，以及 Scan、Charge、Return 邏輯）與電量百分比計算。 |
| AI 建議與本人處理 | 採納 AI 針對 if (energy >= 6) 判斷與狀態變數更新的建議；確認電量百分比使用浮點數除法計算（避免整數除法變成 0.0），並保留教師原本提供的框架與提示訊息。 |
| 實際驗證結果 |執行 RoverMission 程式，初始狀態顯示 energy=7, samples=0, actionCount=0, battery=35.0 與預期相符；接續測試輸入指令 1（Explore）與能源不足等情境，結果皆與實作講義測試表一致。 |

只記錄實際發生的操作。AI 宣稱正確不能取代編譯執行。不要上傳個資、密碼、憑證或未授權資料。

## 完整填寫範例（虛構／模擬）

以下假設學生真的做過表列操作，用於示範填寫；不是你的執行紀錄，也不是與 AI 的真實對話。提交時刪除本範例，保留上方本人紀錄。

| 欄位 | 虛構填寫示範 |
|---|---|
| 使用工具 | 教師模擬建議，未使用 AI 服務 |
| 使用目的與提問摘要 | 檢查「指令固定 0–3，所以 counts 不需範圍檢查」；沒有向真實 AI 提問 |
| AI 建議與本人處理 | 我拒絕這個建議：日誌也記無效指令。我恢復 command >= 0 && command < counts.length，再累加 counts[command] |
| 實際驗證結果 | 副本使用 {3,9,0}，修改前在 counts[9] 越界；恢復檢查後 counts=[1,0,0,1]、steps=3、ok=0、rejected=2、ignored=0，結果 RETURNED。重測 {1,1,2} 得 6/5/3 SUCCESS；完整輸出記在 LAB_REPORT F3 |
------------------------------------------------------------------------------
Todo1:https://picgocloud.com/m/x8dq0dj4/6e0cf4b7-1b70-47d3-91c2-7dd51c35a7a6.png
Todo2:https://picgocloud.com/m/x8dq0dj4/f1e9fd58-455b-4fe7-976f-fc9503cf91ef.png
Todo3:https://picgocloud.com/m/x8dq0dj4/461395d8-1199-4799-9712-7e934d1d064d.png
Todo4&5:https://picgocloud.com/m/x8dq0dj4/37b70bb9-ec10-4d0a-803e-8e4658f8653c.png