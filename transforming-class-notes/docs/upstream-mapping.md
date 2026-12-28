# Upstream mapping (baseline 37d9d984683e014a17c01751baf391dbe2933eec)

| Upstream | Local | Status |
|---|---|---|
| UnifiedContext / ChatOrchestrator / StreamBus / ToolRegistry / CapabilityRegistry | buildContext / Orchestrator / StreamBus / ToolRegistry / CAPABILITIES | 直接轉換 v0.1 |
| Chat / Deep Solve / Deep Question / Mastery / Deep Research / Reading / Notes | capability stages + prompts + deterministic gates | 直接轉換 v0.1（需 LLM API 先生成；無 API 本地檢索） |
| Visualize | 本地 SVG bar chart＋概念圖（標題樹） | 等價 v0.2；matplotlib 後續 |
| Knowledge Center 多引擎 RAG | BM25 + 向量混合 + 圖譜擴展（共現詞/同標題/相鄰）+ rerank + chunk 引用 gate | 等價 v0.4（PageIndex 標題樹＋hit@k/MRR 評測） |
| Notebook / Question Bank / Practice / 間隔溫習 | 筆記 CRUD、題庫、判分、scheduleNext、Anki 匯出 | 直接轉換 v0.1 |
| Mastery Path | topic + evidence gate + 主題圖 SVG | 直接轉換 v0.3 |
| 三層記憶 + Memory Graph | L1/L2/L3 + 證據鏈 + 記憶圖 SVG | 直接轉換 v0.4（consolidator dedup/audit/L3 草稿，確定性、唔自動刪） |
| Immersive Reading | 段落選取→筆記/問答、收藏 | 直接轉換 v0.1（highlight 持久化後續） |
| Task Board / Calendar / Favorites / Persona | 任務、.ics、收藏、persona prompt | 直接轉換 v0.1 |
| Save 四層 | IndexedDB autosave / Save As / 工作區資料夾 / 備份 JSON / 嵌入 HTML / AES-GCM 加密備份 / .tcn.zip 備份包 / OPFS / SQLite SQL dump＋WASM .sqlite 匯出 | v0.7（WASM 用戶填 module URL 先下載；OPFS VFS 需 COOP/COEP，file:// 不可用，已明示） |
| Book | 大綱草稿→批准→本地抽取式編章（LexRank＋MMR）→blocks 可編輯／預覽／自測入題庫→Markdown/HTML 匯出 | 等價 v0.10（免 API、唔下載模型；正文原文附引用，模板唔新增事實；抽象改寫仍可選 WebLLM/API） |
| Flash Cards / Journal | 筆記 Q:/A: 生成卡；學習日誌 | 直接轉換 v0.1 |
| Math Animator / 音頻概覽 | 音頻概覽等價：回覆分段朗讀 v0.6；Math Animator 等價 v0.9（安全表達式＋動畫 SVG） | 唔係 Manim 影片，明示 |
| 本機 LLM（WebLLM/Transformers.js）、embedding、search API | provider presets＋/models 連線測試 v0.4；WebLLM hook v0.6（用戶填 module URL/model、首次送出先下載、neverSend 阻止下載） | 等價 v0.6（真 WebGPU/model 未驗） |
| PDF/DOCX/PPTX/XLSX 解析、OCR | docx/pptx/xlsx（ZIP+XML，CRC 驗證）＋PDF 文字層（FlateDecode Tj/TJ）v0.2 | 圖片 OCR v0.5（原生 TextDetector，唔送出）；掃描 PDF 先匯出頁圖再 OCR；CID 無 ToUnicode 可能亂碼（已明示） |
| Pyodide/JS 沙箱、Skills、Partners、MCP HTTP、WebDAV/GitHub 同步、語音、生成媒體 | JS 沙箱 v0.6（Blob Worker、遮蔽 fetch/XHR/WebSocket、逾時終止）；語音 v0.6（原生 TTS/STT，STT 供應商處理已披露） | Pyodide 掛鈎 v0.7（填 URL 先下載）；Skills v0.8（SKILL.md 匯入／啟用注入）；MCP HTTP v0.8（JSON-RPC tools/list/call，stdio 不可）；WebDAV 同步＋生成圖片 v0.9；GitHub 同步/生成影片後續 |
| Served web app 部署／離線 | PWA 包匯出（manifest+SW+icon）v0.5，https/localhost 安裝離線；file:// 單檔不變 | 等價 v0.5 |
| 多用戶/admin/auth、IM、任意 exec、CLI/SDK/WebSocket、Manim 影片、.doc | 不轉換 | 真正限制，明示（見計劃 14.7） |
