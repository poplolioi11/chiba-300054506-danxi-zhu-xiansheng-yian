# 《丹溪朱先生醫案》上下卷（享保十七年刊，千葉大學附屬圖書館亥鼻分館，國書 300054506） / Danxi Zhu xiansheng yi'an — Medical Cases of Zhu Danxi, Japanese Edition of 1732

《丹溪朱先生醫案》上下卷按病類編排，將病者的姓名、年齡、症候、診治與轉歸寫成長短不一的醫案。千葉大學藏享保十七年（1732）刊本以中風開卷，另收咳嗽、噎塞、翻胃等門。卷內漢文旁的日文讀法與返點，可供研究朱丹溪醫案在日本的閱讀與傳播。

全冊 56 幅均有圖源定位，提供含小字的逐欄本和移除行間訓點的漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，共 1,248 個轉錄單位，附 1,665 筆校記。未經人工全文校訂。

The 1732 Japanese edition of Danxi Zhu xiansheng yi'an collects case narratives associated with the Chinese physician Zhu Danxi. It opens with cases of wind stroke and includes sections on cough and digestive complaints. The Chiba University copy preserves Japanese glosses and reading marks alongside the Chinese text, offering evidence for the circulation and reading of case literature in Edo Japan.

The dataset maps all 56 frames to the scans, with a marked transcription and a separate reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with 1,248 transcription units and 1,665 editorial decisions. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25420783) · [系列 DOI](https://doi.org/10.5281/zenodo.25420290) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054506) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054506/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054506-danxi-zhu-xiansheng-yian)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3–5 幅為序與目錄。序署張詡，目錄一欄上下分項，逐欄本按原實體欄記。
- 卷上從第 6 幅右面起，卷下從第 29 幅左面起。第 54 幅含草書跋與刊記，第 55 幅另有一跋，手題與印記見幅註。
- 第 54 幅是全冊辨識最不穩定的部分。遇連筆，「□」只標未知位置，不能據此推定原字數。第 4 幅的空框與第 9、10、11、13、38 幅的實墨方格也用「□」表示，詳見幅註與校記。正文保留舊式病名與用字，不作現代診斷或用量換算。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，原有疑讀照留。未加現代句讀。 共 1248 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The preface begins at 003 L. Juan 1 starts at 006 R and juan 2 at 029 L. For the colophon and postfaces see 054–055. R and L mark faces. Columns are numbered from right to left. For the complete marked text, consult columns.txt or book.json. The reading text and PDF omit bracketed glosses. Marks 〖 〗 indicate uncertain readings and □ marks illegible text. In the marked edition 〔㆐右〕 and 〔㆐左〕 represent short vertical strokes at the right and left respectively. The edition uses Unicode kanbun marks. Small text is enclosed in 〔 〕 with ｜ between parallel parts.

- [small-text.tsv](small-text.tsv) 列 3782 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 212 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 213 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>獨立留存兩份 AI 讀稿，按實體欄逐幅回圖，檢查異讀、訓點、折邊、透印與空白面並保存校記。由 AI 分段核圖後整合。先右後左。逐欄本以括號標示可辨的小字，閱讀本另列漢文。密集旁訓、計量用字和第 54 幅草書跋有難辨處，方名、數字與人名宜核原圖。</p><p>Two isolated AI readings were compared against each frame. Decisions cover variant readings, glosses, folds, show-through and blank faces. The marked text retains legible glosses and reading marks. A separate text supports continuous reading. AI readers reviewed sections before consolidation. Check the images for names, quantities, small glosses and the cursive postface in frame 054.</p>

## Notes

<p>「丹溪朱先生医案序」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 240。館題含「序」，本資料依卷首題名立目，包含正文、刊記與跋。圖像另依館方條件使用。此為歷史文獻。</p><p>Source DOI 10.20730/300054506, shelfmark 240. The catalogue title names the preface. The scans also contain both juan, a colophon and postfaces. No source images are distributed. Historical material only, not medical advice.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《丹溪朱先生醫案》上下卷（享保十七年刊，千葉大學附屬圖書館亥鼻分館，國書 300054506） / Danxi Zhu xiansheng yi'an — Medical Cases of Zhu Danxi, Japanese Edition of 1732*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25420783

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054506-danxi-zhu-xiansheng-yian/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
