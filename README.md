# Study 學習工具

五個純前端、單一 HTML 檔案即可離線運作的學習工具，無須安裝任何相依套件或後端伺服器。

線上入口：https://ck-from-hk.github.io/Study/

## 工具

| 工具 | 說明 | 線上連結 |
|---|---|---|
| 小四普通話：四聲與半三聲（`pth.html`） | 互動音頻教材：點讀示範、聲調練習與測驗，配合瀏覽器語音合成朗讀普通話四聲與半三聲 | https://ck-from-hk.github.io/Study/pth.html |
| 香港常用紙張及樂譜 PDF 生成器（`paper/`） | 8 種格式（單行紙、方格紙、五線譜、DSE 作文紙等），1:1 實物毫米比例向量 PDF 匯出，詳見 [`paper/readme.md`](paper/readme.md) | https://ck-from-hk.github.io/Study/paper/ |
| 快快快樂清試卷 v0.96.1（`shijuanbao/`） | 清除試卷上的鉛筆、藍筆、紅筆等手寫筆跡，還原空白卷；全程在本機瀏覽器處理，離線可用 | https://ck-from-hk.github.io/Study/shijuanbao/ |
| 四則運算練習器（`四則運算/`） | 港式直式、填空與字母謎題工作紙產生器，附逐步解題教學與雙欄列印，詳見 [`四則運算/readme.md`](四則運算/readme.md) | https://ck-from-hk.github.io/Study/%E5%9B%9B%E5%89%87%E9%81%8B%E7%AE%97/ |
| Transforming class notes HTML v0.11.1（`transforming-class-notes/`） | 由 HKUDS DeepTutor 直接轉換改編（Apache-2.0）的本地學習工具：筆記、BM25/圖譜檢索、免 API Book 抽取式編章、題庫、間隔溫習、掌握路徑；無 API 可用，key 只存本機 | https://ck-from-hk.github.io/Study/transforming-class-notes/ |

## 使用方法

直接開啟上方連結，或下載本儲存庫後以任何現代瀏覽器（Chrome、Edge、Safari、Firefox）開啟 `index.html` 再選擇工具。所有工具皆可離線使用。

## 目錄結構

- `index.html` — 工具目錄頁
- `pth.html` — 小四普通話四聲互動音頻教材
- `paper/` — 紙張及樂譜 PDF 生成器
- `shijuanbao/` — 快快快樂清試卷 v0.96.1
- `四則運算/` — 四則運算練習器
- `transforming-class-notes/` — Transforming class notes HTML v0.11.1（Apache-2.0，見目錄內 LICENSE/NOTICE）

## 回報問題

如發現問題或有改進建議，歡迎在本儲存庫開 issue，並註明使用的瀏覽器與裝置。

## 授權條款

本專案採用 [MIT License](LICENSE) 授權，歡迎教師、家長與學生自由使用、分享及改進。
`transforming-class-notes/` 採 Apache License 2.0（衍生自 HKUDS DeepTutor），其餘工具 MIT。
