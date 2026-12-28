# Transforming class notes HTML

Transforming class notes HTML 係由 HKUDS（香港大學數據智能實驗室）的
DeepTutor 直接轉換及改編而成的本地 HTML+JavaScript 學習工具：
https://github.com/HKUDS/DeepTutor

DeepTutor 以 Apache License 2.0 授權。本專案係為本地、單人、瀏覽器使用而作的
衍生改編，與 HKUDS 無隸屬或背書關係。DeepTutor 及 HKUDS 名稱與商標屬其權利人
所有，此處僅用於說明作品來源。

歸屬、重用／改編部分與修改記錄見 NOTICE、ACKNOWLEDGEMENTS.md 及
docs/conversion-log.md。

Transforming class notes HTML is a local HTML+JavaScript learning tool
directly converted and adapted from DeepTutor by HKUDS
(HKU Data Intelligence Lab): https://github.com/HKUDS/DeepTutor

DeepTutor is licensed under the Apache License 2.0. This project is a
derivative adaptation for local, single-user, browser-based use. It is not
affiliated with or endorsed by HKUDS. DeepTutor and HKUDS names and trademarks
belong to their respective owners and are used here only to describe the
origin of the work.

See NOTICE, ACKNOWLEDGEMENTS.md, and docs/conversion-log.md for attribution,
reused or adapted parts, and modifications.

## 點用 / How to use

- 直接用瀏覽器開 `index.html`（雙擊／file://），或放上任何靜態網站（GitHub Pages 等）網上用；同一檔案，零依賴、零 CDN。
- 無 API：筆記、來源檢索（BM25／圖譜擴展＋rerank）、Book 本地抽取式編章、題庫、判分、間隔溫習、掌握路徑、記憶、閱讀、任務全部可用。
- 有 API：「設定／Save」填 OpenAI-compatible base URL、model、key（或本地 Ollama/LM Studio 端點），啟用 Chat／Deep Solve／Deep Question／Mastery／Research／Notes AI 生成。Key 只存本機，不入備份。
- Save 四層：自動儲存（IndexedDB）／Save As 寫回檔案（Chromium）／工作區資料夾匯出／完整備份 JSON／.tcn.zip 備份包／AES-GCM 加密備份匯入匯出，另可產生資料嵌入 HTML 副本。
- 注意：file:// 與網上版係不同 origin，資料不自動互通，用備份包搬運。

## 狀態 / Status

v0.11.1（2026-12-28）：深度除錯兩次（靜態／安全審計＋瀏覽器 fuzz）後修復：匯入 stored-XSS 與設定劫持、損壞存檔自救、persist 競態、zip bomb 上限、永不送出繞過、跨工作區隔離、Mastery 刷題、Book 截斷／原子編譯、檢索／匯出／MCP／WebDAV／PWA／沙箱等（詳見 docs/conversion-log.md v0.11.1；英文介面仍只譯外殼、沙箱非完整安全邊界）。
v0.11.0（2026-12-28）：介面改為上游式工作區外殼（左側分組導航 Home／Learning／Resources／Personalization、能力 pills、圓角 composer、手機橫捲導航；只借版面組織，唔用上游資產／logo／產品名）＋修 VM 實試五項：手機下拉溢出、加密備份錯誤密碼訊息、Book 關鍵詞碎詞／meta 詞、本地模式八能力按流程結構化區分（抽取式、唔假裝生成）、重複來源檢索去重。
v0.10.0（2026-12-27）：Book 章節免 API 本地編譯（標題樹大綱＋BM25/圖譜檢索＋LexRank 選句＋MMR 去重＋關鍵詞／定義／例子／注意／回顧／填空自測，正文原文逐句附引用，模板唔新增事實；簡要／標準／深入、重編、預覽、自測入題庫、Markdown/HTML 匯出，方法與限制見 docs/book-local-compiler.md）＋v0.9.0 地基：地基＋學習閉環＋Book/Flash Cards/Journal＋embedding 混合檢索
＋docx/pptx/xlsx/PDF 文字層匯入＋AES-GCM 加密備份＋概念圖＋圖譜擴展檢索/rerank
＋Mastery/記憶圖＋.tcn.zip 備份包＋記憶 consolidator（dedup/audit/L3 草稿）
＋PageIndex 標題樹搜尋＋檢索評測 hit@k/MRR＋provider presets/連線測試
＋OPFS 存取（設定頁存入／還原，不含 key）＋圖片 OCR 匯入（瀏覽器原生 TextDetector，
唔送出；不支援嘅瀏覽器明示錯誤，掃描 PDF 先匯出頁面圖片再 OCR）
＋PWA 包匯出（manifest+Service Worker+icon，https/localhost 放 index.html 旁可安裝／離線）
＋本機 WebLLM hook（設定頁揀 engine＋填 module URL/model id 先下載，預設關、唔自動去 CDN；
「永不送出」阻止下載）＋語音朗讀／語音輸入（瀏覽器原生 TTS/STT，不支援明示錯誤；
部分瀏覽器 STT 經供應商伺服器，介面已披露）＋JS 沙箱（隔離 Worker、遮蔽網絡、3 秒逾時終止）
＋SQLite SQL dump 匯出（零下載、sqlite3 可匯入、不含 key）＋SQLite WASM .sqlite 匯出掛鈎
（設定頁填 sql.js 式 module URL 先下載，唔自動去 CDN；官方 OPFS VFS 需 COOP/COEP，file:// 設唔到）
＋Pyodide Python 執行掛鈎（填 module/index URL 先下載，「永不送出」阻止下載，print 收集顯示）。
＋Skills（匯入 SKILL.md、啟用注入導師指示）＋MCP HTTP client（JSON-RPC tools/list／tools/call、SSE 回應、token 不入備份；stdio server 瀏覽器跑唔到，已明示）。
＋Math Animator 等價（安全表達式解析＋動畫 SVG，唔係 Manim 影片）＋生成圖片（自己 endpoint/key＋image model）＋WebDAV 備份同步（push/pull，secret 不入備份）。
未做（後續期數，唔假裝已做）：IM/Partners 連接、生成影片、GitHub 同步、matplotlib。Book 抽取式編章唔改寫事實、唔補材料以外知識，文筆受原文限制（已明示）。
見 docs/upstream-mapping.md。

## Licence

Apache License 2.0 全文見 LICENSE，歸屬見 NOTICE。
