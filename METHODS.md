# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 4 冊、113 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。依原刻直欄由右至左分面分欄轉錄。原書可辨的墨圈、片假名旁訓、返點、書名小注、版心欄及框題分層保留。閱讀 TXT 保留版序和可辨原句讀，部分旁訓與雙行小字由資料欄位定位。p0012R與p0033R等幅的背面淡影依來源位置標出，未混錄為本面正文。p0017L分三節的直欄表依原欄保留。

本機國立國會圖書館古典籍 OCR 嘗試處理113幅，109幅生成文字候選，四幅無字外封底未生成候選。逐幅查原圖的字形、款題、旁訓和原刻句讀，以影像作裁定；疑讀仍留在欄位及字位。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 113 canvases were inspected against the source images with AI assistance. Local NDLOCR attempted all 113 scans and generated candidates for 109. Four unlettered back covers produced no candidates. The images were reviewed for letterforms, headings, glosses, punctuation, and reading order; remaining uncertainties are located by scan and column.The transcription follows the printed pages and columns from right to left. It distinguishes original ink stops, katakana reading glosses, return marks, small source citations, running titles, and boxed headings. The reading TXT retains page order and legible original punctuation. Readers can locate the glosses and small-type notes in the structured files. Printed show-through and ink marks were considered separately from the text on each face. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000919) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000919/manifest.json)
