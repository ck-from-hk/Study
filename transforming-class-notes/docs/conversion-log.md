# Conversion log

Baseline: fork `ck-from-hk/DeepTutor` @ `37d9d984683e014a17c01751baf391dbe2933eec`
(recorded in `../baseline.txt`, reused every round, no drift, no PR, no upload).
Upstream root `LICENSE` = Apache License 2.0 (verified 2026-12-25);
upstream root `NOTICE` = none at baseline. No upstream file, prompt, image or
asset text was copied verbatim in this round; logic/structure was converted
and re-implemented in JS. Per-item licence check still required before any
verbatim copy in later rounds.

| Date | Upstream source | Baseline | Local module | Method | Modification | Licence |
|---|---|---|---|---|---|---|
| 2026-12-25 | `deeptutor/core/context.py` (UnifiedContext, Attachment, WorkspaceRuntimeContext) | 37d9d984 | `index.html` buildContext/contextSummary | 直接轉換 | Python dataclass → JS object; sticky vs one-time references; server-only runtime fields dropped | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/core/stream.py`, `deeptutor/runtime/stream_bus.py` (StreamEventType, StreamBus) | 37d9d984 | StreamBus | 直接轉換 | Same typed events (stage_start/end, content, tool_call/result, sources, result, error, done); in-page log | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/core/capability_protocol.py` (CapabilityManifest, TurnCapability) | 37d9d984 | CAPABILITIES | 直接轉換 | Manifest name/label/stages for chat, deep_solve, deep_question, mastery, deep_research, visualize, reading, notes | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/runtime/orchestrator.py` (ChatOrchestrator) | 37d9d984 | Orchestrator.handle | 直接轉換 | One capability per turn, stage events, cancel via AbortController, local-mode retrieval fallback | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/runtime/registry/tool_registry.py`, `deeptutor/tools/{rag_tool,list_notebook,write_note,question_bank,ask_user}.py` | 37d9d984 | ToolRegistry + 9 local tools | 直接轉換／等價 | Whitelist + required-arg validation + settings toggles; exec/web_fetch/github/cron tools NOT converted (browser security) | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/knowledge/*`, `deeptutor/tools/rag_tool.py` | 37d9d984 | chunkSource + BM25 | 等價替代 | Stable chunk ids + heading path + citation gate; BM25 Chinese-bigram instead of multi-engine server RAG (vector/graph/rerank = later phase) | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/learning/{models,mastery,scheduler}.py` | 37d9d984 | masteryGate + scheduleNext | 直接轉換 | Deterministic gate (≥3 attempts, ≥80%); programmatic spaced-repetition interval | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/services/memory/*` (L1 trace, L2/L3 document) | 37d9d984 | memEvents/memFacts/memProfile | 直接轉換 | L1 append-only, L2 proposed→confirmed with evidence ids, L3 profile/recent/scope/preferences | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/notes/*`, `deeptutor/capabilities/{notes,reading,mastery,solve}/*`, `deeptutor/agents/{chat,question,research,visualize}/*` | 37d9d984 | Notes/Reading/Chat views + capability prompts | 改編 | Prompts rewritten for local material + [chunk:id] citation rule; no upstream prompt text copied | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/services/{task_board,calendar,persona,notebook}/*` | 37d9d984 | Tasks/.ics, Favorites, Persona | 直接轉換 | Local-only; no background push (no server) | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/knowledge/*` 多引擎 RAG、`deeptutor/learning/*` Mastery、`deeptutor/services/memory/*` Memory Graph、備份包 | 37d9d984 | graphSearch/rerankScore/masteryGraphSVG/memoryGraphSVG/zipStore/tcnZipBytes/importTcnZip (v0.3.0) | 等價替代 | BM25 種子沿共現詞/同標題/相鄰邊擴展＋確定性 rerank；放射 SVG 圖；零依賴 ZIP STORE 寫入（CRC 驗證匯入）；無上游文字複製 | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/knowledge/*` 文件匯入、`deeptutor/agents/visualize/*`、備份加密 | 37d9d984 | extractOOXML/extractPDFText/conceptMapSVG/encryptBackup (v0.2.0) | 等價替代 | 瀏覽器零依賴 ZIP+DecompressionStream 解析 OOXML、PDF 文字層抽取（OCR 後續）、標題樹概念圖、PBKDF2+AES-GCM 加密備份；無上游文字複製 | Apache-2.0; NOTICE |
| 2026-12-25 | `deeptutor/services/memory/consolidator/modes/{dedup,merge,audit}.py`、`deeptutor/knowledge/manager.py`（PageIndex provider）、`deeptutor/services/memory/evaluation_rag.py` | 37d9d984 | dedupFacts/auditMemory/consolidateMemory/l3Draft/pageIndexTree/pageIndexSearch/evalRetrieval/PROVIDER_PRESETS/testConnection (v0.4.0) | 等價替代 | LLM consolidator → 確定性 Jaccard dedup（證據合併、confirmed 升級）＋audit 只報告唔自動刪＋L3 草稿須人手儲存；PageIndex → 標題樹節點評分；評測 hit@k/MRR；無上游文字複製 | Apache-2.0; NOTICE |
| 2026-12-26 | `deeptutor/services/{file_io,path_service}.py`（工作區持久化）、`deeptutor/services/parsing/engines/{docling,mineru,paddle}`（OCR 解析引擎）、上游 served web app 部署形態 | 37d9d984 | opfsWrite/opfsRead/opfsSave/opfsLoadState/ocrBlocksToText/ocrImageFile/pwaFiles (v0.5.0) | 等價替代 | 伺服器工作區檔 → OPFS origin-private 備份（不含 key）；雲端/本機 OCR 引擎 → 瀏覽器原生 TextDetector（唔送出、不支援明示錯誤、唔假裝）；PWA manifest+SW+icon 匯出包（版本化 cache、只 cache same-origin GET）；無上游文字複製 | Apache-2.0; NOTICE |
| 2026-12-26 | `deeptutor/services/llm/local_provider.py`（本機推理路線）、`deeptutor/api/routers/voice.py`＋`services/voice`（TTS/STT 面）、`deeptutor/services/sandbox/*`（隔離 JS＋配額/逾時）、`capabilities/audio_overview`（稿→語音段） | 37d9d984 | llmRoute/llmChatWebLLM/splitSpeechText/speakText/startDictation/sandboxSource/runSandboxJS (v0.6.0) | 等價替代 | WebLLM 用戶填 module URL/model 先下載（預設關、零 CDN、neverSend 阻止下載）；語音用瀏覽器原生 TTS/STT（不支援明示、STT 供應商處理披露）；JS 沙箱 Blob Worker 遮蔽網絡＋3 秒逾時終止；無上游文字複製 | Apache-2.0; NOTICE |
| 2026-12-26 | `deeptutor/services/{file_io,path_service}.py`（工作區持久化/DB）、`deeptutor/services/sandbox/*`（隔離執行） | 37d9d984 | sqlLiteral/sqliteTables/buildSqliteScript/sqliteRoute/exportSqliteWasm/pyodideRoute/runPyodide (v0.7.0) | 等價替代 | SQL dump 零下載（真 sqlite3 匯入驗證）；SQLite WASM/Pyodide 用戶填 module URL 先下載（預設關、零 CDN、neverSend 阻止下載）；官方 SQLite OPFS VFS 需 COOP/COEP 故用記憶體 WASM 匯出；無上游文字複製 |

## v0.8.0 (2026-12-26, 18:00 round 1/2)
- Baseline unchanged: fork ck-from-hk/DeepTutor @ 37d9d984683e014a17c01751baf391dbe2933eec. Upstream read: skills/builtin SKILL.md frontmatter shape, services/mcp layout. No upstream text copied; no PR/upload.
- Skills: parseSkill/addSkill, enabled skills injected into system prompt below system rules; Settings import/toggle/delete.
- MCP HTTP client: JSON-RPC mcpCall/mcpListTools/mcpCallTool, JSON+SSE response parsing, Bearer token scrubbed from backup/embed/persist (unless keyPersist), neverSend blocks, stdio limit stated.
- index.html 132671 bytes sha256 4e03102cd8a86bec1e80169c7e6ca219aadf1efd2443a29dffc4692f6a05de03; logic tests 105/105.

## v0.9.0 (2026-12-26, 18:00 round 2/2)
- Baseline unchanged @ 37d9d984683e014a17c01751baf391dbe2933eec. Upstream read: services/manim_runtime.py (operator-selected Python; model output never a command), services/imagegen/base.py adapter shape. No upstream text copied; no PR/upload.
- Math Animator equivalent: compileExpr recursive-descent (no eval), plotPoints, mathAnimatorSVG progressive-draw + animateMotion; not Manim video, stated.
- Image generation: OpenAI-compatible /images/generations, user model/key, neverSend blocks. WebDAV: PUT/GET backup JSON, Basic auth, password scrubbed from backup/embed/persist.
- index.html 143883 bytes sha256 5e067d22a4e66b696c2f74786eff91023790f3e74e9ea95084a09e2ef7bddc57; logic tests 120/120.

## v0.10.0 (2026-12-27, Book local compiler)
- Baseline unchanged @ 37d9d984683e014a17c01751baf391dbe2933eec. Upstream read: deeptutor/book/models.py, blocks/section.py, blocks/text.py (outline-first, chapter/block, source anchors). No upstream text/prompt copied; no PR/upload.
- LLM chapter writer replaced by deterministic extractive compiler: heading-tree outline, note+BM25/graph chunk material, sentence provenance, Chinese/English keyphrases, LexRank centrality + TF-IDF centroid + query/cue/position scoring, MMR diversity selection, definitions/examples/cautions, cloze self-check, coverage/compression stats and warnings. Template text invents no facts; body sentences verbatim with note/chunk citations.
- UI: brief/standard/deep, include-sources toggle, editable outline titles, compile/recompile chapter or book, manual-edit overwrite guard, preview, cloze to question bank, Markdown/HTML export.
- Research/limits: docs/book-local-compiler.md. index.html 167792 bytes sha256 1e1148bb84b8ac1cd9479fd92513489f635a7c485607c4ed884d6202da94ebfe; logic tests 132/132; Chromium screenshot checked.

## v0.11.0 (2026-12-28, upstream-style shell + five VM-test fixes)
- Baseline unchanged @ 37d9d984683e014a17c01751baf391dbe2933eec. Style reference: upstream README workspace surfaces (Home / Learning / Resources / Personalization), capability pills, conversation-centred main column. Layout/colour only; no upstream frontend source, assets, logo or product name copied; no PR/upload.
- Shell: grouped left sidebar (workspace switcher in sidebar), top bar (breadcrumb/language/mode/save state), soft cards, tinted user bubble + plain assistant turns, rounded composer; <=820px sidebar becomes top bar + horizontally scrollable nav.
- Fixes: (1) select/input max-width:100% + min-width:0 (mobile 390px capSel/setEngine overflow); (2) decryptBackup wraps WebCrypto failure as 密碼錯誤或檔案損壞, import alerts never blank; (3) Book keyphrases: length-weighted n-grams, fragment/meta suppression (呼吸/吸作用 inside 呼吸作用, chunk src, 第一章, 改名), shifted-window cluster suppression, 選取比例 label; (4) localCapabilityText: deterministic capability-shaped extractive output (solve planning/evidence, mastery diagnose/teach/examine/gate, research decompose/by-source/gaps, reading quoted citations, notes outline, deep-question cloze); (5) dedupeHits by normalised chunk text in BM25/graph/PageIndex + seed duplicate guard.
- index.html 180607 bytes sha256 29feb17742717b0197719ddb73c32234ad6512668f880493fba3cba35b5b6a59; logic tests 138/138; VM Chromium desktop 1280 + mobile 390 + file:// 33/33 checks, zero page errors, screenshots viewed.

## v0.11.1 (2026-12-28, deep debug x2)
- Two independent passes: (1) static/logic/security audit of the whole file,
  (2) browser functional/fuzz test (161 checks, desktop+mobile). Findings
  fixed: stored-XSS via imported chat html/id interpolation; imported
  settings hijacking preserved secrets (security fields now preserved,
  imported skills disabled); corrupt state/backup half-replacing live state
  (normalizeState validates into a fresh object first, corrupt storage
  recovers instead of permanent blank); persist race/fallback/pagehide
  flush, IDB blocked timeout, savedAt newest-wins; zip-bomb/import size
  limits; neverSend bypasses (dictation, relative/http endpoint with key);
  cross-workspace skills/memory-profile; chat history duplication; mastery
  farming (needs 3 distinct correct) + practice double-submit; Book silent
  260-sentence truncation (even sampling), non-atomic compile, cloze
  options/masking; retrieval single-CJK PageIndex, long-paragraph chunking,
  cross-sentence bigrams, hybrid dedupe; question import/deep-question
  schema; export losses (sqlite evidence field, same-name notes, ICS/Anki
  escaping, URL secret scrubbing, embedded-HTML DOM); docx deleted-text,
  xlsx sheet order, XML entity range, PDF nested parens; MCP initialize
  handshake/session + fetch timeouts; WebDAV ETag/size; PWA SW ok-check/
  network-first, register only after pack export; sandbox globals frozen
  (fetch/XHR/importScripts/WebSocket/indexedDB/caches) with honest
  not-a-security-boundary note; long-name mobile overflow, nav scroll to
  active tab, empty-search feedback, settings validation.
- Not fully fixed (honest): English UI still shell-only i18n; prompt()
  password entry; Zip64 unsupported; STT vendor processing depends on
  browser; sandbox is same-origin Worker, not a full security boundary.
- index.html 203163 bytes sha256 fabefcc05a07d52728193b95636c2ec39c41962c0543e3a1879ac2b7cc690bec; logic tests 158/158; VM Chromium 22+5 checks, zero page errors, screenshots viewed. Real iPhone/endpoint still pending. No upload.
