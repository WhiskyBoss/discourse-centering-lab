# 篇章向心理論實驗室 Discourse Centering Lab

單一自包含 `index.html`，零外部相依（無 CDN、字體、圖片），繁體中文介面、行動裝置優先。

## 功能

- 實作 Centering Theory（Grosz, Joshi & Weinstein）：逐句計算前向中心 Cf（依語法功能／經典簡化／線性順序三種顯著性排序）、後向中心 Cb、優先中心 Cp。
- 轉移分類：Continue / Retain / Smooth Shift / Rough Shift，另含起始、建立中心與無中心斷裂；三種成本權重組，輸出連貫性分數、平均成本與逐句成本圖（canvas，已做 headless 防護）。
- 代詞規則檢查：若前句 Cf 中任一實體在本句以代詞／零代詞實現，Cb 也必須以代詞實現，違反時標記並加罰分。
- 代詞消解：實體標為 `?` 的歧義代詞會枚舉前句 Cf 候選先行詞（依 `@實體=性別` 登記與 `pron:男` 等限定過濾），逐一計算轉移成本 + 代詞規則罰分 + 顯著性罰分並排序，自動採用最佳解繼續追蹤。
- 五組預設篇章（經典延續、代詞歧義、粗糙轉移、代詞規則違反、斷裂篇章）與隨機打亂句序對照組。
- `window.__app` 暴露 `rankCf`、`computeCb`、`classifyTransition`、`pronounRule`、`interpretations`、`analyzeDiscourse`、`parseDiscourse` 供測試。

## 輸入格式

每行一句，提及以 `;` 分隔，格式 `文字|實體|角色|形式`（角色 subj/iobj/obj/obl/poss/other；形式 name/np/pron/zero/dem）。

## 免責聲明

非營利教育用途的教學示意模型：實體身分與語法角色需人工標註，未做自動指代解析；轉移成本為常見序位編碼，非原論文數值。分析結果僅供學習與實驗。
