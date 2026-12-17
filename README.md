# 超商與速食午餐組合的營養達標分析
成果首頁：G11/index.htm

## 資料夾
analysis（R 分析）、src（Python 核對）、tests、data、results、docs、G11（網站、報告、簡報、影片）

## 執行（在專案根目錄）
    pip install -r requirements.txt
    python src/analyze_meals.py
    python src/check.py
    python tests/test_check.py
    streamlit run app.py
    Rscript analysis/analysis_and_plots.R

尚待完成：非作者重跑紀錄、LICENSE。

## 成員
分工：尹家琳負責資料與 Python（審查盧以芹）；盧以芹負責統計、R 繪圖與測試（審查歐宥宜）；歐宥宜負責 AI Skill、網站、報告、簡報與影片整合（審查尹家琳）。

## 環境與已知問題
AI 測試環境：Linux、Python 3.12.3、R 4.3.3（非組員電腦）。R 套件版本見 renv.lock。各程式執行時間約 1 分鐘內。
R 還原：`Rscript -e 'renv::restore(lockfile="renv.lock")'`。分析不需網路（安裝套件除外）。
已知問題：一餐門檻為假設值；菜單數值未逐項對照官網。
R 需在 UTF-8 語系執行（C 語系會因中文欄名失敗；Linux/Mac 可設 LANG=C.UTF-8）。
