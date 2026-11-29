# 分工與接力紀錄

功能實作已完成：A 負責的 #3～#12 與 B 負責的 #13～#17、#19 都已合併，#18 教師頁寫回面板（[PR #40](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/40)）也已合併。人工驗收清單（[PR #41](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/41)）與全回歸／tasks 勾選（[PR #42](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/42)）都已合併。人工驗收已於 2026-11-25 執行，逐項結果見 [docs/acceptance-checklist.md](acceptance-checklist.md) 第四節；下表只記實際發生的 PR 與 review，沒有 review 的項目不寫成已 review。

| 角色 | GitHub 帳號 | Issues | 現況 |
| --- | --- | --- | --- |
| member A | a0972776282-tech | #3～#12；追加 #46 | 原任務全部已合併（PR #27、#28、#29、#31、#34，各經 Boyu00 正式 Approve）；#46 準備中退出／CSV 對齊、#47 最終回歸皆經 B 正式核准並合併；Demo 已由 A 完成（4:32），見[交付紀錄](delivery-20261129/README.md) |
| member B | Boyu00 | #13～#19 | #13～#17、#19 已合併（PR #30、#32、#33、#35、#36、#37、#38，各經 A review）；#18 教師頁寫回面板（PR #40）已合併；寫回已在真實 Sheets 驗證；AC-01～AC-24 人工驗收已執行（見驗收清單），Demo 已由 A 完成，必要畫面由拍攝者確認 |
| 共同 | 兩人 | #1～#2、#20～#25 | #20 整合驗證（PR #39）已合併；#21 隨 #47 紀錄合併已結案；#2 討論、#23 README／分工與 AI 摘要已有已合併來源，本次補記 tasks 1.2／9.3；#22 追溯／Sync 在本次分支供 review，Archive、#24 Demo、#25 繳交仍未完成 |

## 既有 issues 與責任

| Issue | 負責 | 工作 |
| --- | --- | --- |
| #1 | 共同 | OpenSpec init、explore、propose |
| #2 | 共同 | 與 SpecKit 小組功能一致性 |
| #3 | A | Express／SQLite 骨架、localhost、lockfile、排除檔 |
| #4 | A | 教師驗證、Cookie、Origin／CSRF |
| #5 | A | 活動、加入碼、組別與重連 |
| #6 | A | 狀態機、結束確認 |
| #7 | A | 受理序號、去重、驗證與競態 |
| #8 | A | SSE、快照、依 session 過濾 |
| #9 | A | 學生 API／事件隱私 |
| #10 | A | 題組原子送出 |
| #11 | A | 公平排序與結果保存 |
| #12 | A | 學生頁面 |
| #13 | B | Google 服務帳戶與 Sheets 讀取 |
| #14 | B | 標記、動態映射、預覽、舊匯入保留 |
| #15 | B | 教師頁面、控制與監看 |
| #16 | B | 老師與學生結果頁 |
| #17 | B | 原 Sheets 核對、RAW 寫回與回讀 |
| #18 | B | 匯出紀錄、失敗、逾時、待核對與重試 |
| #19 | B | CSV |
| #20～#21 | 共同 | 自動整合及真實線上驗收 |
| #22 | 共同 | Verify、Sync、Archive |
| #23～#25 | 共同 | README／分工、Demo、表單繳交 |

完整 issue 內容以 [GitHub](https://github.com/Boyu00/classroom-buzzer-system-openspec/issues) 為準；本表不是已完成紀錄。

## 接力順序

1. 共同 review 初始文件，凍結 design.md 中的模型、API、原格映射與結果格式。
2. A 依 tasks 先完成 #3，再完成身分、活動、受理、同步、排名與學生頁；每批以 branch／PR 合併，B review。
3. A 於自動測試使用 fixture，尚未完成 B Sheets 匯入時，不宣稱完整產品流程可用。教師頁由 B 完成，A 的控制 API 可先以測試驗證。
4. A 將實際啟動／測試指令、介面、migration、測試結果與尚待整合事項寫入下方；B 從最新 main 開 branch。
5. B 完成 Sheets 與教師頁，再串接 A 的結果 API，完成結果頁、寫回與 CSV；A review B 的 PR。
6. 兩人完成真實 Sheets 人工驗收、修正、影片、文件及繳交。半成品不 sync／archive，不關閉未達條件的 issues。

## A → B 交接紀錄

| 項目 | 真實內容 |
| --- | --- |
| 交接日期／commit／PR | 2026-11-22，codex/student-page；#12 經 PR #34 review 後合併；B 的交接確認見本表「B 確認」列 |
| 安裝與啟動方式 | README 的 npm ci --ignore-scripts、npm start；目前完整產品操作頁尚未完成 |
| 測試命令與結果 | 本批 npm ci --ignore-scripts、npm test：87／87；學生 DOM／雙 Cookie HTTP 與真實 Chrome／無痕驗證，見 docs/student-page.md；完整人工 AC 與真實 Sheets 未測 |
| 模型／API 變更 | 受理與結果見 docs/submission-results-api.md；SSE／重連與 B 匯入接點見 docs/live-sync-api.md；沒有新 migration |
| 已完成 issues | #3 已經 PR #27 正式 review 並合併；#4／#5 與 #6 基礎 API 已經 PR #28 正式 review 並合併（a78412c） |
| 已合併的受理／排名 | [PR #29](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/29)，85fe739；Boyu00 核准最新 b41e6ae，37／37 測試通過 |
| 已合併同步／隱私 | [PR #31](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/31)，b9208d2，Boyu00 Approve；已採納測試競態建議並補到期邊界，76／76 通過 |
| 本批學生頁 | [PR #34](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/34)，codex/student-page：#12、tasks 5.4～5.6，87／87；docs/student-page.md 說明操作、恢復及 B #16 的結果入口 |
| 未完成／已知問題 | B #13～#19 與共同整合／真實 Sheets 驗收未完成；#6 完整頁面人工驗收仍待整合。使用者 2026-11-22 確認不提供僅靠組名的 Cookie 遺失／到期／登出接管 |
| B 確認 | 2026-11-22 [PR #34 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/34#pullrequestreview-6011416078)：B 依 README 以 Node 24.22.3 執行 npm ci --ignore-scripts、npm test 87／87 通過，並在真實 Chrome 走過學生流程；之後 B 的 #32、#36、#37 直接串接 A 的匯入、結果與即時同步 API。本列於 2026-11-26 補記，「未完成」列中的 B 項目後來由 #30～#40 完成。 |

## PR 與 review 證據

| 功能／tasks／issues | 作者 | PR 連結 | 審閱者與實質意見連結 | 驗證證據 |
| --- | --- | --- | --- | --- |
| 初始規劃 #1（非功能驗收） | a0972776282-tech | [PR #26](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/26) 已合併 | Boyu00 的具體建議，尚無正式 Approve review | OpenSpec strict validation |
| #3、tasks 2.1～2.3 骨架 | a0972776282-tech | [PR #27](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/27) 已合併，提交 b5dcda8 | [Boyu00 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/27#pullrequestreview-5992202981)，Node 24.22.3、11／11、可啟動 | docs/verification.md |
| #4／#5、#6 基礎控制 | a0972776282-tech | [PR #28](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/28) 已合併，a78412c；review 時最新提交 d3f5510；#6 保留開啟 | [Boyu00 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/28#pullrequestreview-5994013087) | 23 項回歸；docs/access-api.md |
| #7／#10、#11 排名核心、#6 有答案結束 | a0972776282-tech | [PR #29](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/29)，已合併 85fe739；核准 head b41e6ae | [Boyu00 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/29#pullrequestreview-6006195370)，Node 24.22.3、37／37；另有五點不擋合併建議 | docs/submission-results-api.md；tasks 4.1～4.4、5.1～5.3 |
| B #14 解析器 | Boyu00 | [PR #30](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/30)，核准 head 86d5df8；現已合併為 5db2bc0 並整合本批 | [A 要求修改](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/30#pullrequestreview-6005219096) 原格保留，修正後 [A 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/30#pullrequestreview-6006190177) | 解析分支 42／42；暫時整合 #29 後 56／56，隔離合併已撤銷；完整匯入仍待後續 |
| #8／#9 同步與隱私 | a0972776282-tech | [PR #31](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/31)，codex/live-sync-privacy，功能提交 4099452；已合併 b9208d2 | [Boyu00 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/31#pullrequestreview-6011096228)，核准 cff801f；建議等待教師端兩筆受理再計數，已採納；另外補到期計時器提前觸發的重新排程與測試 | review 修正後全套 76 項、SSE 13 項連跑三次全過；docs/live-sync-api.md；tasks 4.5～4.7 |
| #12 學生操作頁 | a0972776282-tech | [PR #34](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/34)，codex/student-page；已合併 e0034ae | [Boyu00 正式 Approve](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/34#pullrequestreview-6011416078)，核准 f51a6f2；Node 24.22.3，87／87、獨立瀏覽器 17／17；結果頁採用約定路徑 | 87／87；兩個 Chrome 工作階段鍵盤操作、隱私、刷新／結束，見 docs/student-page.md |
| B #14 匯入預覽與確認替換 | Boyu00 | [PR #32](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/32)，已合併 79f66f6 | [A 要求修改（正式 review）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/32#pullrequestreview-6011119535)（舊讀取覆蓋新版預覽）；[A 複查留言：已修正、無新增修改要求](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/32#issuecomment-7076848404) | A 複查時重跑本分支 70／70；docs/import-api.md |
| B #13 服務帳戶與 Sheets 讀取 | Boyu00 | [PR #33](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/33)，已合併 72fbb3a | [A 要求修改（正式 review）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/33#pullrequestreview-6011123772)（Google token 取得缺少逾時）；[A 複查留言：已修正](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/33#issuecomment-7076856653) | A 複查時重跑 88／88；docs/import-api.md |
| B #19 CSV 匯出 | Boyu00 | [PR #35](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/35)，已合併 dc2c70b | A 的實質意見與複查留言：[複查一](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/35#issuecomment-7076978072)、[P2 漏項修正後複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/35#issuecomment-7077216355)（留言形式，GitHub 上無 Approve 型態 review） | docs/csv-export.md；AC-20 Excel／Google 試算表人工核對 |
| B #16 結果頁 | Boyu00 | [PR #36](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/36)，已合併 a08359a | [A 要求修改（正式 review）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/36#pullrequestreview-6022346115)；[複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/36#issuecomment-7103954402)、[同步 main 後複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/36#issuecomment-7104624184)（留言形式） | docs/results-page.md；`e2e:results` |
| B #15 教師控制台 | Boyu00 | [PR #37](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/37)，已合併 7f2b4f0 | [A 要求修改（正式 review）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/37#pullrequestreview-6022386717)（舊 HTTP 快照覆蓋較新 SSE）；[複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/37#issuecomment-7104068556)、[同步 main 後複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/37#issuecomment-7104648696)（留言形式） | docs/teacher-page.md；`e2e:teacher` |
| B #17 原 Sheets 寫回（後端） | Boyu00 | [PR #38](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/38)，已合併 ec298f5 | [A 要求修改（正式 review）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/38#pullrequestreview-6022431196)（兩項 P2）；[複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/38#issuecomment-7104185007)、[同步 main 後複查](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/38#issuecomment-7104680883)（留言形式） | docs/writeback.md；真實 Sheets 驗證 |
| #20 1 師／10 組／20 題整合驗證 | Boyu00 | [PR #39](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/39)，已合併 9c42346 | [A 複查留言：無阻擋問題，可合併](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/39#issuecomment-7133198170)（留言形式） | docs/verification.md |
| B #18 教師頁寫回面板 | Boyu00 | [PR #40](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/40)，已合併 3642391 | [A 兩項 P2 意見（留言）](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/40#issuecomment-7162312176)；[修正後複查：無阻擋問題，可合併](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/40#issuecomment-7163881560)（留言形式） | A 重跑 npm test 207／207、教師頁 E2E 58／58（假 Sheets）；合併後 main 209／209，見 docs/verification.md |
| #21 人工驗收清單與紀錄 | Boyu00 | [PR #41](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/41)，已合併 55fc841 | [A 複查意見](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/41#issuecomment-7163882601)；[修正後複查：通過，沒有新增阻擋問題](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/41#issuecomment-7164804232)（留言形式） | docs/acceptance-checklist.md 第四節 |
| 全回歸與 tasks 勾選 | Boyu00 | [PR #42](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/42)，已合併 3147e59 | [A 複查意見](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/42#issuecomment-7164503520)；[修正後複查：可合併](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/42#issuecomment-7164805338)（留言形式） | A 以 Node v24.22.0 重跑 209／209、58／58、20／20 |
| A 端 AC-13／AC-18 補測與 AI 對話摘要 | a0972776282-tech | [PR #44](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/44)，已合併 5180933 | B 審查：機密掃描、review 連結以 GitHub API 核對、git diff --check（GitHub 的 Approve 送出時回傳錯誤，審查結論記在 #43 留言） | docs/manual-acceptance-member-a.md、docs/ai-conversation-member-a.md |

每人至少一筆由自己提出且已合併 PR，以及對另一人的實質 review：A 的 #27～#34 都經 Boyu00 正式 Approve；Boyu00 的 PR 中 A 以「要求修改」的正式 review 提出實質意見，修正後多以留言表示複查通過（#35～#42 在 GitHub 上沒有 Approve 型態的 review，這裡如實標示）。建立初始規劃 PR 可保留協作紀錄，但不代表功能 issues 已完成。

PR #29 五點建議追蹤：CLOSED 名單欄位需求依結果頁整合再確認；後端 questions 映射已在受理／結果 API 文件說明。相同時間戳目前以服務注入測試，尚無改變產品 HTTP 時鐘的需求。學生恢復方式在 #12 前確認。finalizeResults 的逐筆答案數量查詢目前通過本機目標，後續負載測試若發現瓶頸再合併查詢。

## 跨小組討論

2026-11-20 使用者先在本組確認採用 PR #26 的三項建議：單一未結束活動、六碼指定字元加入碼、trim 後 1～30 Unicode 字元組名；當時只有本組決定。2026-11-27 的實際跨組確認如下，沒有將早先本組決定改寫成兩組已同意。

| 日期 | 參與者 | 討論事項 | 結論及規格版本 | 證據 |
| --- | --- | --- | --- | --- |
| 2026-11-27（臺灣時間） | SpecKit：45678XYZ；OpenSpec：a0972776282-tech（依使用者指示回覆） | v1.2 三條活動規則、準備中學生退出、CSV unit_id | SpecKit 明確同意原三條；本組同意新增退出及 Q:題號／G:代號，更新 spec v1.3；首次密碼設定方式各自維持。兩邊實作與驗證另追蹤，不以決議冒充已完成。 | [issue32](https://github.com/tom1030507/classroom-buzzer-system-speckit/issues/32)、[SpecKit 回覆](https://github.com/tom1030507/classroom-buzzer-system-speckit/issues/32#issuecomment-7198214097)、[OpenSpec 決議](https://github.com/tom1030507/classroom-buzzer-system-speckit/issues/32#issuecomment-7207072503) |

## AI 使用與交付

AI 對話整理（節錄，非逐字稿，已移除機密）：[member A](ai-conversation-member-a.md)（PR #44）、[member B](ai-conversation-member-b.md)（PR #43）。保留實際 AI 對話、各自負責內容與檢查心得；分享或提交前移除機密。YouTube 影片、表單確認及心得待真實完成後填入，不能以 AI 產生文件取代實際參與。

2026-11-22 PR #34 合併前整合：main 已合併 #32（79f66f6）與 #33（72fbb3a）；解開 package.json／package-lock.json 衝突，同時保留 google-auth-library 11.3.4 與 devDependency linkedom 0.18.12，重裝後 119／119 通過。組員三項非阻擋建議（統一原生空欄位提示、本地時間顯示、顯式處理非 JSON 錯誤）留作後續介面改善，本次不變更已 review 的產品程式。

## 2026-11-27 證據補交與整合接力

A 依使用者要求將 19 張原始截圖與四份 CSV 補入 [證據索引](evidence/member-a/README.md)，補齊 AC-25／26 回報與實檔核對。原始 11/25／11/27 檔案分開保存，不把舊 UUID CSV 改寫成新格式。

PR43（B）保留 README、分工、B AI 摘要及 tasks 1.1／5.7 的 review 來源；PR45（B）保留 11/26 發起討論歷史；PR46（A）新增退出與 CSV 對齊、預先整合上述兩分支，保留作者提交，解開 spec 修訂紀錄衝突並更新過時 README。上述三個 PR 尚待 review／合併，未宣稱組員已 review 新提交。A 對 #43 原 head aced580 的複查可參考 [既有留言](https://github.com/Boyu00/classroom-buzzer-system-openspec/pull/43#issuecomment-7187917481)。

建議由 B 確認證據與 #46 最新差異後，依 #43 → #45 → #46 合併。#45 的當時未定案描述由 #46 改成歷史，最後保留 v1.3 定案；#46 已包含兩分支，優先採保留 merge ancestry 的方式，若採 squash 仍須確認內容與衝突解法完整。最終 main 再由 A 固定 SHA 跑 npm test、teacher／results／student-leave 瀏覽器回歸及 OpenSpec strict；通過才更新 9.2／#21 和完整 Verify 紀錄。未合併前的既有通過數不冒充最終版本結果。

A／B AI 摘要均已提供於分支或 main；每人心得仍各自完成並上傳，Demo 由 A 拍攝，不能以本次證據補交代替影片、心得或表單繳交。

## 2026-11-27 合併後最終回歸

PR43／45／46 已透過 PR46 merge commit 合併到 main 7c3a9b9。A 依使用者要求，以獨立 worktree 全新安裝並執行 npm test 222／222、教師 58／58、結果 20／20、退出 13／13；OpenSpec strict、文件連結與23份證據雜湊通過，見 [最終回歸報告](final-regression-20261127/README.md)。tasks 9.2 在本次文件分支收尾，仍由 B review 後合併紀錄及結案issue21；未把本次輸出當成新的真實 Sheets 人工證據。Demo、各人心得、完整 Verify／Sync／Archive 與繳交仍按既有分工處理。

## 2026-11-27 issue22前段驗證與Sync

PR47已合併main bd498d1、issue21已結案。A依使用者要求整理 [FR／AC／DC追溯與主規格同步](openspec-verification-20261127/README.md)，task1.2與9.3依已合併文件及實際GitHub來源補記完成。DC-01以A的PR34／B的PR30及另一人的review核對；PR35為留言型review，不誤標正式核准。

使用者明確回覆Demo尚未完成，所以本輪只完成產品證據核對與五能力Sync，change維持active、task9.4／9.5未勾，issue22保持開啟。A仍負責Demo，每位各自補方法心得；B可先review主規格與追溯矩陣，影片及DC完整後再接Archive。

## 2026-11-29 Demo 與個人心得補交

見 [交付紀錄](delivery-20261129/README.md)。

- [OpenSpec Demo](https://youtu.be/Ouq8Wz-ILIg)：4:32（272 秒）。
- member A 陳泓叡已完成錄製與剪輯，並於 2026-11-29 明確確認影片包含老師、至少兩組學生、Google Sheets 匯入與原格寫回。
- 這是拍攝者的人工確認；AI 網頁工具未能讀取 YouTube，未獨立觀看、核對逐段時間點或測試觀眾權限。請 reviewer 播放確認。
- [member A 個人心得](delivery-20261129/112502511_陳泓叡_軟體工程_期末專題_心得.pdf)：原始 PDF，1 頁，已實際渲染確認中文可正常閱讀，未改寫作者心得。
- [給組長的表單填寫資料](delivery-20261129/form-handoff.txt)：系統簡述、repository、Demo、AI 摘要與分工連結。


表單由 SpecKit 小組的第23組組長統一繳交，本組提供資料與提醒；未收到提交確認。B 心得已補交；SpecKit 組員心得及 Demo 尚待本輪核對，task 9.5 與 Archive 不提前完成。

## 2026-11-29 最終狀態（優先於上方歷史紀錄）

PR49 已由 Boyu00 核准並合併，且實際播放確認 OpenSpec Demo。使用者提供 SpecKit Demo 4:01 並明確確認必要畫面；兩人心得齊全，OpenSpec 填表內容及資料已交 SpecKit 組長。最終 Verify 與 Archive 見 [收尾報告](final-verification-20261129/README.md)。本輪歸檔成果仍待 PR review 合併；表單未有成功確認，#25 保持開啟。上方未完成描述為各輪歷史狀態，不能當成目前狀態。

## 2026-11-29 表單已繳交（最新狀態）

PR51 已核准合併，Verify／Sync／Archive 已進 main、#22～24 已結案。使用者本輪回報組長已提交助教表單並提供[成功畫面](submission-20261129/README.md)，#25 依證據結案；前述「待組長提交」為歷史狀態。此畫面未呈現逐欄內容或附件清單，不宣稱 AI 已逐項稽核表單。
