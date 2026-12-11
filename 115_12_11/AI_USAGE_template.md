# 第 10 週 AI 使用與驗證紀錄

記錄本人實際操作。來源可填「教師模擬 AI」、「本人使用 AI」或「未使用真實 AI」。人工完成版先保存。

| 來源與目的 | 需求或 Prompt 摘要 | 採納／拒絕及理由 | 人工驗證與最小修正 |
|---|---|---|---|
| 本人使用GitHub Copilot，核對 Rover 實作 SampleSource 介面與 HeavyRover 多型覆寫及回歸測試邏輯| 確認 Rover 改為抽象類別並實作 SampleSource 後，StandardRover 與 HeavyRover 透過 exploreYield() 決定產量，以及 HeavyRover.drill() 獨立檢查 isStopped() 與 spendEnergy(8) 的設計是否符合規格；並確認 CompareMissions 執行 {1, 1, 2} 腳本與上週行為一致| 採納；Rover 保留共用探索流程並由子類別覆寫 exploreYield()，避免重複撰寫扣能源與計次邏輯；drill() 獨立檢查停止狀態並只消耗 8 格能源、增加 3 份樣本與計次，符合規格| 實際編譯並執行 CompareMissions跟驗證:CompareMissions 執行 {1, 1, 2} 時，一般探測車 3 步後為 最終能源=6, 樣本數=5, 行動次數=3 -> 任務成功, 電量百分比=30.0；重型探測車執行 2 步後即達標略過第 3 步，為 最終能源=8, 樣本數=6, 行動次數=2 -> 任務成功, 電量百分比=40.0，與上週完全一致|
---------------------------------------------------
Todo2:https://picgocloud.com/m/x8dq0dj4/3ad35693-16be-4a0e-bc4d-220aaee11ef6.png

