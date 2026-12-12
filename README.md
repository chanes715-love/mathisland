# 畢業大冒險・數學島 — 登入紀錄版（GitHub Pages）

學生點開就能玩的登入紀錄版，和練習版分開：

- 練習版（不記名、不存紀錄）：https://chanes715-love.github.io/math-island/
- 登入紀錄版（本儲存庫）：https://chanes715-love.github.io/mathisland/

## 玩法

- 先輸入姓名、班級、學校 Google 帳號（結尾必須是 `@dns.chanes.tc.edu.tw`）
- 6 座主題島、共 18 題，每題三層提示，答錯可重試，依提示與答錯次數給星星
- 每答完一題，紀錄會透過 Google Apps Script 寫進老師的「數學島作答紀錄」試算表，欄位為日期時間、姓名、班級、Google 帳號、關卡、題目、答對/答錯、提示次數、星星、花費時間（秒）、總分
- 送出失敗時紀錄會先留在學生瀏覽器裡，之後自動重送

## 說明

登入是手動輸入帳號加網域檢查，不是真正的 Google OAuth 身分驗證。Apps Script 接收端部署在老師的 Google 帳號下，執行身分為老師、存取權為所有人，網站才能在學生未登入 Google 的情況下送出紀錄。
