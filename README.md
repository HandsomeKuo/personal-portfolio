# personal-portfolio
---
### 版本控制紀錄說明
* **Git Revert 說明**：我在這次作業中使用 `git revert` 回復 `chore: add temporary test banner in footer` 這個 commit，原因是該次提交在頁尾誤加入了開發階段的臨時測試公告文字，為維持個人簡歷正式版面的專業度並完整保留版本修改軌跡，故採用 `git revert` 產生一筆反向提交將其安全還原。

* **A/B 版本實驗說明**：針對「專業技能區」分別開發了版本 A（`feature/skills-bars` 進度條版）與版本 B（`feature/skills-tags` 標籤雲版）。最終選擇合併**版本 A（進度條版）**，未採用版本 B；原因是進度條能更直觀呈現各項跨領域技能的熟練程度與比例差異，且與下方經歷時間軸的垂直結構在視覺上更為協調一致。