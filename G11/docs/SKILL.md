---
name: meal-merge-check
description: 核對菜單合併結果與營養達標判定
---
使用時機：菜單或合併表更新後。
輸入：data 三份 CSV 與合併 xlsx。
步驟：執行 `python src/check.py [檔案]`（相對於專案根目錄）。
輸出：列數、不符數、全達標數；失敗時代碼 1。
禁止：出現異常時不得略過繼續作圖。
限制：不驗證營養標示本身是否正確。
測試：見 tests.md 的 T01、T02。
