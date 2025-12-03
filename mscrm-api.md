# MSCRM API



# API規範說明

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%91%BC%E5%8F%AB%E8%88%87%E5%9B%9E%E5%82%B3-%E8%A1%8C%E7%82%BA-%E6%A0%BC%E5%BC%8F-%E6%8F%90%E4%BA%A4%E5%8F%83%E6%95%B8%E8%AA%AA" style="border-collapse: collapse; border: none; width: 786px;" width="717"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td colspan="4" style="width: 785px; border: 1pt solid black; padding: 5pt;" valign="top" width="717"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API呼叫與回傳</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 196.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">行為</span>

</td><td style="width: 140.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="82"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">格式</span>

</td><td style="width: 252.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="290"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">提交參數說明</span>

</td><td style="width: 196.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="230"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">範例</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 196.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫前後站</span><span lang="EN-US" style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API</span>

<span lang="EN-US" style="mso-ansi-language: EN-US;">(POST)</span>

</td><td style="width: 140.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="82">form

</td><td style="width: 252.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">前端使用form提交參數</span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">參數規則:為資料庫欄位名→依資料庫命名法(全小寫),用底線分隔</span>

<span style="font-size: 12.0pt; line-height: 115%;"> </span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API命名規則:首單字，動詞全小寫，後面單字首字母大寫，ex:getLaborList</span>

</td><td style="width: 196.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">參數範例:first\_code</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 196.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫前後站登入</span><span lang="EN-US" style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API</span>

<span lang="EN-US" style="mso-ansi-language: EN-US;">(POST)</span>

</td><td style="width: 140.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="82">JSONObj

</td><td style="width: 252.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">針對登入驗證，使用JSONObj，因為若使用套件有較好的相容性。</span>

</td><td style="width: 196.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 196.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫共用</span><span lang="EN-US" style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API</span>

<span lang="EN-US" style="mso-ansi-language: EN-US;">(GET)</span>

</td><td style="width: 140.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="82"><span lang="EN-US" style="mso-ansi-language: EN-US;"> </span>

</td><td style="width: 252.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料無個資或敏感性資料，全使用GET</span>

</td><td style="width: 196.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr><tr style="mso-yfti-irow: 5; mso-yfti-lastrow: yes;"><td style="width: 196.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API回傳</span>

</td><td style="width: 140.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="82">JSONObj

</td><td style="width: 252.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="290"><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">htmlCode (int):200</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">、</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">404....</span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"> </span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">在成功呼叫</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">下</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(htmlCode-200)</span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">一律回傳此</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">jsonObj</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">格式</span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;">{</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">code</span>":<span style="color: #9900ff;"> <span style="color: rgb(185, 106, 217);">\[int\]</span></span></span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結果狀態代碼</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">message</span>":<span style="color: #9900ff;"> <span style="color: rgb(185, 106, 217);">\[string\]</span></span></span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結果狀態訊息</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">dataTime</span>": <span style="color: rgb(185, 106, 217);">\[datetime\]</span></span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">api</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">時間</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219); background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">data</span>": <span style="color: rgb(185, 106, 217);">\[jsonObj/jsonArray\]</span></span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">回傳資料</span>

<span style="font-size: 12.0pt; line-height: 115%;">}</span>

<span style="font-size: 12.0pt; line-height: 115%;"> </span>

</td><td style="width: 196.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="230"><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; mso-ansi-language: EN-US;">{</span>

<span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">code</span>": "0",</span>

<span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">message</span>": null,</span>

<span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">dataTime</span>": "2022-08-16T10:36:35.2024454+08:00",</span>

<span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 10.0pt; line-height: 115%;">"<span style="color: rgb(53, 152, 219);">data</span>": \[</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"name": </span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">"基隆市"</span><span style="font-size: 10.0pt; line-height: 115%;">,</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"autoNo": 2</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>},....</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 10.0pt; line-height: 115%;">}</span>

<span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr></tbody></table>

# API回傳-固定參數說明

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%9B%9E%E5%82%B3-%E5%9B%BA%E5%AE%9A%E5%8F%83%E6%95%B8%E8%AA%AA%E6%98%8E-htmlsta" style="width: 754px; border-collapse: collapse; border: none; height: 1192.47px;" width="877"><tbody><tr style="height: 38.375px;"><td colspan="4" style="width: 773px; border: 1pt solid windowtext; padding: 5pt; height: 38.375px;" valign="top">**<span lang="EN-US">API</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">回傳</span><span lang="EN-US">-</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">固定參數說明</span>**

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">htmlStatus </span>

</td><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">回應資訊</span>

</td></tr><tr style="height: 36.7031px;"><td rowspan="5" style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 234.313px;" valign="top"><span lang="EN-US"> </span>

<span lang="EN-US"> </span>

<span lang="EN-US">200</span>

</td><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 36.7031px;" valign="top"><span lang="EN-US">Response body</span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">code</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">message</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">data</span>

</td></tr><tr style="height: 60.0938px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 60.0938px;" valign="top"><span lang="EN-US">0</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 60.0938px;" valign="top"><span lang="EN-US">null</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 60.0938px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">該</span><span lang="EN-US">API</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">須回傳的資料</span><span lang="EN-US">(jsonObj/jsonArray)</span>

</td></tr><tr style="height: 61.0938px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0938px;" valign="top"><span lang="EN-US">1</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0938px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">各</span><span lang="EN-US">api</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">自定的錯誤訊息</span><span lang="EN-US">(</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">可直接顯示訊息給使用者看的</span><span lang="EN-US">)</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0938px;" valign="top">  
</td></tr><tr style="height: 37.7031px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">2 (api call api </span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">失敗</span><span lang="EN-US">)</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">登入失敗</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">null</span>

</td></tr><tr style="height: 37.7031px;"><td rowspan="7" style="border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 226.234px; width: 193.25px;" valign="top"><span lang="EN-US">401</span>

  
<span lang="EN-US">  
</span>

</td><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">在</span><span lang="EN-US">ActionFilter</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">處理，因為需要有</span><span lang="EN-US">2</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">種</span><span lang="EN-US">Token</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">驗證方式</span>

</td></tr><tr style="height: 36.7031px;"><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 36.7031px;" valign="top"><span lang="EN-US">Response body</span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">code</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">message</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">data</span>

</td></tr><tr style="height: 37.7031px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">1</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">需要驗證。</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top">  
</td></tr><tr style="height: 37.7031px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">2</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">Token </span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">逾期或失效。</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 37.7031px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">3</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">你擁有的角色無權限拜訪。</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top">  
</td></tr><tr><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt;"><span lang="EN-US">6</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt;"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">Token 內容錯誤(Index was outside the bounds of the array)。</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt;">  
</td></tr><tr style="height: 37.7031px;"><td rowspan="3" style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 115.141px;" valign="top"><span lang="EN-US">400</span>

</td><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span lang="EN-US">Response body(</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">尚未設計統一回覆格式</span><span lang="EN-US">)</span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">code</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">message</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">data</span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 37.7031px;"><td rowspan="9" style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 460.25px;" valign="top"><span lang="EN-US">500</span>

</td><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 37.7031px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">在</span><span lang="EN-US">Exception Middleware</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">中統一處理</span><span lang="EN-US"> try….catch….</span>

</td></tr><tr style="height: 36.7031px;"><td colspan="3" style="width: 579.75px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 36.7031px;" valign="top"><span lang="EN-US">Response body</span>

</td></tr><tr style="height: 108.844px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 108.844px;" valign="top"><span lang="EN-US">code</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 108.844px;" valign="top"><span lang="EN-US">message</span>

<span lang="EN-US">(</span><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">在除錯模式才會顯示，否則為空值避免竊取資訊</span><span lang="EN-US">)</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 108.844px;" valign="top"><span lang="EN-US">data</span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">1</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">Exception.Message</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 61.0625px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US">2</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US">MySqlException.Message</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">3</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">FormatException</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">4</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">FileNotFoundException</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 61.0625px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US">5</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US">IndexOutOfRangeException</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 61.0625px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 38.7188px;"><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">6</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US">OutOfMemoryException</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 38.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 39.7188px;"><td style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 39.7188px;" valign="top">  
</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span lang="EN-US">7</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">寫入資料庫有錯誤</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr><tr style="height: 39.7188px;"><td style="width: 193.25px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 5pt; height: 39.7188px;" valign="top">  
</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span lang="EN-US">8</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span style="font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin;">建立檔案讀寫有錯誤</span>

</td><td style="width: 193.25px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 5pt; height: 39.7188px;" valign="top"><span lang="EN-US"> </span>

</td></tr></tbody></table>

# API - 登入

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 173px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 629px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">後站登入</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/login</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">No</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[Request body\]\[JsonObject\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="515"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 67.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 67.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 77.25pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 90.75pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 83.25pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 67.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*account</span>

</td><td style="width: 67.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 77.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">帳號</span>

</td><td style="width: 90.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~20</span>

</td><td style="width: 83.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 12.0pt; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 67.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*password</span>

</td><td style="width: 67.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 77.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">密碼</span>

</td><td style="width: 90.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~50</span>

</td><td style="width: 83.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 12.0pt; color: blue;"> </span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: rgb(185, 106, 217);">jsonObj</span>):{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: #3598db;">account</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,使用者帳號(工號),對照HRM的user\_id</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">company</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,公司名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">department</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,部門</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">email</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">電子郵件</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">system</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,登入系統代號 (MSCRM 客戶關係系統 : MSCRM)</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">roleId</span>": "<span style="color: #b96ad9;">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,角色ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">roleName</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,角色</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">token</span>"(<span style="color: rgb(185, 106, 217);">jsonObj</span>): {</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">access\_token</span>": "<span style="color: rgb(185, 106, 217);">string</span>, token",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">expires\_in</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,token</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">存活時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">小時</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">)\[</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">24</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">小時</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">expires\_time</span>":"<span style="color: rgb(185, 106, 217);">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">, token</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">過期時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>},</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: blue;"><span style="color: rgb(53, 152, 219);">menuItems(</span></span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: rgb(53, 152, 219);">)</span>": \[</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">level</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能層級</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">icon</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ICON"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">url</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: blue;"><span style="color: rgb(53, 152, 219);">subItems(</span></span><span style="color: rgb(185, 106, 217);">jsonArray</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">子選單</span><span lang="EN-US" style="font-size: 14pt; color: rgb(53, 152, 219);">)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">": \[{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>, </span></span>

<span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">level</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能層級</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">icon</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ICON",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">url</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL",</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: blue;"><span style="color: rgb(53, 152, 219);">subItems(</span></span><span style="color: rgb(185, 106, 217);">jsonArray</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">子選單</span><span lang="EN-US" style="font-size: 14pt; color: rgb(53, 152, 219);">)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">": \[{</span>

<span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">level</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,功能層級</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">icon</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">頁籤</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ICON",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">url</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: blue;"><span style="color: rgb(53, 152, 219);">subItems(</span></span><span style="color: rgb(185, 106, 217);">jsonArray</span></span>,<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">子選單</span><span lang="EN-US" style="font-size: 14pt; color: rgb(53, 152, 219);">)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">": \[\]</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> }\]</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">}\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}\]</span>

<span style="font-size: 14.0pt;"> </span>

<span style="color: rgb(236, 202, 250);"><span style="font-size: 14pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">\*該</span><span style="font-size: 14pt;">menuItems</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">最多為3層級</span></span>

<span style="color: rgb(236, 202, 250);"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">\*可依sys\_menu表的status開關功能 ex:功能維護中時使用</span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例一:</span></span>**
> 
> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 功能全開</span></span>**



> **<span style="color: rgb(230, 126, 35);">範例二:</span>**
> 
> **<span style="color: rgb(230, 126, 35);">部分功能(status)關閉 </span>**


<span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white; background: #333333;"> </span>

</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//帳號或密碼錯誤。</span>

```json
{
  "code": 1,
  "message": "帳號或密碼錯誤。",
  "dataTime": "2024-08-07T11:44:11.0597021+08:00",
  "data": null
}
```

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//在職狀態不為在職</span>

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//帳號已被停用。</span>

<span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;"> </span>

```json
{
  "code": 1,
  "message": "帳號已被停用。",
  "dataTime": "2024-08-07T11:44:53.1600563+08:00",
  "data": null
}
```

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//資訊系統已關閉。</span>

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//無資訊系統使用權限。</span>

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//帳號不存在。</span>

<span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;"> </span>

```json
{
  "code": 1,
  "message": "帳號不存在。",
  "dataTime": "2024-08-07T11:44:53.1600563+08:00",
  "data": null
}
```

<span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//登入失敗 (api call api失敗所造成)</span>

```json
{
  "code": 2,
  "message": "登入失敗",
  "dataTime": "2024-08-07T11:44:53.1600563+08:00",
  "data": null
}
```

</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 173px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

#### 依權限取的功能選單，SQL SELECT 出來的資料如下:

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2024-08/scaled-1680-/image.png)](http://192.168.6.30:6875/uploads/images/gallery/2024-08/image.png)

#### 新增/修改user資料及user登入token機制

![](http://192.168.6.30:6875/uploads/images/gallery/2024-08/embedded-image-omohillr.png)

# API - 取得所有客戶基本資料清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得所有客戶基本資料清單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/getCustomerLists</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sector</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">產業別</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">\[factory:製造業、natural:農漁工、industry:旅宿業\]</span></span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">name</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶名稱</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~150，最多150</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;"> 可為空值</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">unifiedNumber</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">統一證號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~10，最多10\[坊間好像8碼\]</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;"> 可為空值</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusStatus</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶狀態</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">預設-1 \[-1:全部、1:有效客戶、5:締約客戶\]</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">maintainSalesName</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">維護業務</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~4</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">可為空值</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*first</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-第N筆資料開始</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*count</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-返回M筆資料</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*isOverSix</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">超過六個月</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">預設0 \[-1:全(包含超過及不超過資料)1:超過、0:沒超過\]</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>": </span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">total</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料</span></span>總筆數,</span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">lists</span>"<span style="color: rgb(185, 106, 217);">jsonArray</span>: \[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態\[1:有效客戶、5:締約客戶\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatusName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">isOpen</span>": "<span style="color: #b96ad9;">int</span></span>,公司開立與否(未開立0；已開立1)",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">visitCount</span>": "<span style="color: rgb(185, 106, 217);">int</span>,拜訪次數",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">lastServiceTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,最後一次拜訪時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">overSixTag</span>": "<span style="color: #b96ad9;">int</span>,超過6個月tag -1:全(包含超過及不超過資料)1:超過、0:沒超過"</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

客戶資料API 參數定義

sector : factory  
name :   
unifiedNumber :   
cusStatus : -1  
maintainSalesName :  
first: 0  
count : 10  
isOverSix : 0

  
\---

客戶管理 &gt; 客戶基本資料

sector : factory  
name : 關鍵字  
unifiedNumber : 關鍵字  
cusStatus : -1 or 1 or 5  
maintainSalesName : 關鍵字 ex:林易學  
first: 0  
count : 10  
isOverSix : 0

\---

業務管理 &gt; 業務\_自己客戶清單

sector : factory  
name :   
unifiedNumber :   
cusStatus : -1 or 1 or 5  
maintainSalesName :Ｐerｓon２0240９03  
first: 0  
count : 10  
isOverSix : 0 or 1

\---

業務管理 &gt; 業務\_所有客戶清單

sector : factory  
name : 關鍵字  
unifiedNumber : 關鍵字  
cusStatus : -1 or 1 or 5  
maintainSalesName : 關鍵字 ex:林易學  
first: 0  
count : 10  
isOverSix : 0 or 1

# API - 取得單一客戶詳細基本資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px; height: 1654.28px;" width="686"><tbody><tr style="height: 74.7344px;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 74.7344px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 74.7344px;" valign="top" width="571">#### 取得單一客戶詳細基本資料

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/getCustomerDetails</span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="height: 150.297px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 150.297px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 150.297px;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="color: #3598db;"><span style="font-size: 16px;">\*no</span></span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt; color: rgb(149, 165, 166);">可從客戶資料管理列表取得</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 514.312px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 514.312px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt; height: 514.312px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusType</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶別\[1:自然人、5:公司法人\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusTypeName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶別名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態\[1:有效客戶、5:締約客戶\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatusName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">isOpen</span>": "<span style="color: #b96ad9;">int</span></span>,公司開立與否(未開立0；已開立1)",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">factoryNo</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,工廠登記證號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sex</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,性別\[0:不適用1:男2:女\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sexName</span>":<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(185, 106, 217);">string</span></span>,性別\[0:不適用1:男2:女\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">postalCode</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,郵遞區號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">address</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,地址",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel1</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話1",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel2</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話2",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">fax</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,傳真機",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">email</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,Email",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">introducer</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,介紹人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">remark</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,備註",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">intermediary</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,現有仲介",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNation</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,外勞國籍\[01:泰國、02:菲律賓、03:印尼、05:越南\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNationName</span>":<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(185, 106, 217);">string</span></span>,外勞國籍\[01:泰國、02:菲律賓、03:印尼、05:越南\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,外勞人數",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborProtectionNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,勞保人數",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sendNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,派遣人數",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務姓名",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">lastServiceTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,最後拜訪紀錄時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,建立時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span></span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedName</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改者姓名",</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 693.375px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 693.375px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 693.375px;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="height: 64.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 64.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 64.3125px;" valign="top" width="571">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 拜訪紀錄端-取得所有客戶基本資料清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">拜訪紀錄端-取得所有客戶基本資料清單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/service/getCustomerListsBySales</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sector</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">產業別</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">\[factory:製造業、natural:農漁工、industry:旅宿業\]</span></span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">name</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶名稱</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~150，最多150</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;"> 可為空值</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">unifiedNumber</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">統一證號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~10，最多10\[坊間好像8碼\]</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;"> 可為空值</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusStatus</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶狀態</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">預設-1 \[-1:全部、1:有效客戶、5:締約客戶\]</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">maintainSalesName</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">維護業務</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~4</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">可為空值</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*first</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-第N筆資料開始</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*count</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-返回M筆資料</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*isOverSix</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">超過六個月</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">預設0 \[-1:全(包含超過及不超過資料)1:超過、0:沒超過\]</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>": </span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">total</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料</span></span>總筆數,</span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">lists</span>"<span style="color: rgb(185, 106, 217);">jsonArray</span>: \[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態\[1:有效客戶、5:締約客戶\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatusName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">isOpen</span>": "<span style="color: #b96ad9;">int</span></span>,公司開立與否(未開立0；已開立1)",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">visitCount</span>": "<span style="color: rgb(185, 106, 217);">int</span>,拜訪次數",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">lastServiceTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,最後一次拜訪時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">overSixTag</span>": "<span style="color: #b96ad9;">int</span>,超過6個月tag -1:全(包含超過及不超過資料)1:超過、0:沒超過"</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

客戶資料API 參數定義

sector : factory  
name :   
unifiedNumber :   
cusStatus : -1  
maintainSalesName :  
first: 0  
count : 10  
isOverSix : 0

  
\---

客戶管理 &gt; 客戶基本資料

sector : factory  
name : 關鍵字  
unifiedNumber : 關鍵字  
cusStatus : -1 or 1 or 5  
maintainSalesName : 關鍵字 ex:林易學  
first: 0  
count : 10  
isOverSix : 0

\---

業務管理 &gt; 業務\_自己客戶清單

sector : factory  
name :   
unifiedNumber :   
cusStatus : -1 or 1 or 5  
maintainSalesName :Ｐerｓon２0240９03  
first: 0  
count : 10  
isOverSix : 0 or 1

\---

業務管理 &gt; 業務\_所有客戶清單

sector : factory  
name : 關鍵字  
unifiedNumber : 關鍵字  
cusStatus : -1 or 1 or 5  
maintainSalesName : 關鍵字 ex:林易學  
first: 0  
count : 10  
isOverSix : 0 or 1

# API - 取得單一客戶內客戶開發拜訪紀錄

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px; height: 1654.28px;" width="686"><tbody><tr style="height: 74.7344px;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 74.7344px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 74.7344px;" valign="top" width="571">#### 取得單一客戶內客戶開發拜訪紀錄  


</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/service/getCustomerServiceDetails</span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="height: 150.297px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 150.297px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 150.297px;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 123.001px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 87.688px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 87.688px;" valign="top" width="90"><span style="color: #3598db;"><span style="font-size: 16px;">\*no</span></span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 87.688px;" valign="top" width="90"><span style="color: #b96ad9;"><span style="font-size: 16px;">string</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 87.688px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 87.688px;" valign="top" width="121"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 87.688px;" valign="top" width="111"><span style="font-size: 12pt; color: rgb(149, 165, 166);">可從業務維護的客戶開發拜訪紀錄之客戶清單取得</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 514.312px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 514.312px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt; height: 514.312px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">factoryNo</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,工廠登記證號",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">postalCode</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,郵遞區號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">address</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,地址",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel1</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話1",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel2</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話2",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span></span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span> <span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">serviceData</span><span style="color: blue;"><span style="color: rgb(53, 152, 219);">(</span></span><span style="color: rgb(185, 106, 217);">JSONArray</span><span style="color: rgb(53, 152, 219);">)</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">": \[拜訪紀錄</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>":<span style="color: rgb(185, 106, 217);">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶拜訪紀錄ID</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusNo</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">serviceDate</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪日期(西元)",</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">startTime</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪時間(起)",</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">endTime</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪時間(訖)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">method</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,拜訪方式\[1:親訪、2:電訪\]",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">methodName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪方式名稱",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">visitor</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪對象",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">item</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,拜訪項目\[1:一般拜訪\]",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">itemName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,拜訪項目名稱",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">process</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,處理經過",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">result</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,處理結果",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">belief</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,客戶意見",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">remark</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,備註",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">salesNo</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,建立者業務帳號",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">salesName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,建立者業務",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,建立時間",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,修改時間",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 693.375px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 693.375px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 693.375px;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="height: 64.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 64.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 64.3125px;" valign="top" width="571">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# [通用API]-以姓名關鍵字搜尋維護業務欄位

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">以姓名關鍵字搜尋維護業務欄位</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/common/getSalesNameLists</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">name</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">業務姓名</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">userId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,使用者ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">account</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,帳號,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,姓名",</span><span style="font-size: 14.0pt;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">departmentName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,部門名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">salesName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,部門+姓名",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 新增客戶資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">新增客戶資料</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/createCustomer</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sector</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">產業別</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">\[factory:製造業、natural:農漁工、industry:旅宿業\]</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*name</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶名稱</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusStatus</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶狀態</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為1</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:有效客戶、5:締約客戶\]

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*isOpen</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">公司開立與否</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為1</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">\[未開立0；已開立1\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">unifiedNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">統一證號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">factoryNo</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">工廠登記證號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">tel1</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">電話1</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">tel2</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">電話2</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">fax</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">傳真機</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">email</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">Email</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">postalCode</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">郵遞區號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">address</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">地址</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">remark</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">備註</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborProtectionNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">勞保人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為0</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">sendNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">派遣人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為0</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborNation</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">預估的外勞國籍</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">預估的外勞人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為0</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">intermediary</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">現有仲介</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">introducer</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">介紹人</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusType</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為5</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">\[1:自然人、5:公司法人\]

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">contact</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">聯絡人</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶名稱,</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: #3598db;">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 修改客戶資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">修改客戶資料</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/updateCustomer</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*no</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">string</span></span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sector</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">產業別</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[factory:製造業、natural:農漁工、industry:旅宿業\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*name</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶名稱</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusStatus</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶狀態</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:有效客戶、5:締約客戶\]

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*isOpen</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">公司開立與否</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">\[未開立0；已開立1\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">unifiedNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">統一證號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">factoryNo</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">工廠登記證號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">tel1</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">電話1</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">tel2</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">電話2</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">fax</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">傳真機</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">email</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">Email</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">postalCode</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">郵遞區號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">address</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">地址</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">remark</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">備註</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">maintainSales</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">維護業務帳號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborProtectionNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">勞保人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">sendNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">派遣人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborNation</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">預估的外勞國籍</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">laborNumber</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">預估的外勞人數</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">intermediary</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">現有仲介</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">introducer</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">介紹人</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusType</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">\[1:自然人、5:公司法人\]

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">contact</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">聯絡人</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號",</span></span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶名稱"</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">effectRow</span>":"<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,更新筆數</span></span>" </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 刪除客戶資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">刪除(隱藏)客戶資料</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/deleteCustomer</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*no</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">客戶編號</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*sector</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">產業別</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[factory:製造業、natural:農漁工、industry:旅宿業\]</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: #3598db;">no</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號,</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,執行成功筆數</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**

<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 新增業務拜訪紀錄

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">新增業務拜訪紀錄</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/service/createCustomerServiceDetails</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*no</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*serviceDate</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪日期(西元)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*startTime</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪時間(起)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*endTime</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪時間(訖)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">method</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪方式</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為1</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:親訪、2:電訪\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">visitor</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪對象</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">item</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪項目</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設為1</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:一般拜訪\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">process</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">處理經過</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">result</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">處理結果</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">belief</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶意見</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">remark</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">備註</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">effectRow</span>":"<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,新增筆數</span></span>" </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 修改業務拜訪紀錄

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### 修改業務拜訪紀錄

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/service/updateCustomerServiceDetails</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*serviceDate</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪日期(西元)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*startTime</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪時間(起)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*endTime</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪時間(訖)</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">method</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪方式</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:親訪、2:電訪\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">visitor</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪對象</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">item</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪項目</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[1:一般拜訪\]

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">process</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">處理經過</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">result</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">處理結果</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">belief</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶意見</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">remark</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">備註</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*id</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">拜訪紀錄ID</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*no</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span><span style="font-size: 18.6667px;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">effectRow</span>":"<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改筆數</span></span>" </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 刪除業務拜訪紀錄

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">刪除(隱藏)拜訪紀錄</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/service/deleteCustomerServiceDetails</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*no</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">客戶編號</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*id</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">拜訪紀錄ID</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"> </span><span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,執行成功筆數</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得系統角色清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得系統角色清單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/role/getRoleLists</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleCode</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色唯一碼,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色名稱,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleDesc</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色說明,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立時間,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdBy</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立者帳號,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdByName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立者姓名,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改時間,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedBy</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改者帳號,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedByName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改者姓名,</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> \]</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得使用者列表

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得使用者列表</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/role/getUserLists</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">name</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">使用者名稱</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">可為空值</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">account</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">帳號(員工編號)</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">可為空值</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: rgb(53, 152, 219);">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: rgb(53, 152, 219);">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">userRoleId</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,關聯表ID<span style="color: rgb(224, 62, 45);">\[若無則為0\]</span>,</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">userId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,使用者ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">account</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,帳號,</span></span> </span></span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,姓名,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleId</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色ID<span style="color: rgb(224, 62, 45);">\[未設定角色 角色ID為0\]</span>,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleCode</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色唯一碼,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色名稱,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleDesc</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,角色說明,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">companyName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,公司名稱,</span></span> </span></span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">departmentName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,部門名稱,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">email</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,信箱,</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">status</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,帳號啟用狀態\[0:未啟用; 1:啟用中\],</span></span> </span></span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立時間,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdBy</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立者帳號,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">createdByName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立者姓名,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改時間,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedBy</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改者帳號,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedByName</span>": "<span style="color: #b96ad9;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,修改者姓名,</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> \]</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# [X]API - 修改使用者帳號啟用狀態(啟用/不啟用)

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">修改使用者帳號啟用狀態(啟用/不啟用)</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/role/updateUserStatus</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*userId</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">使用者ID</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*status</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">狀態</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">\[0:未啟用; 1:啟用中\]</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,執行成功筆數</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 使用者綁定單一角色

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">使用者綁定單一角色</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/role/updateUserRole</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*userRoleId</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">使用者&lt;-&gt;角色(關聯)ID</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*userId</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">使用者ID</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="color: rgb(53, 152, 219);">\*roleId</span></td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">角色ID</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,成功執行筆數</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 變更密碼

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">變更密碼</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/password/changePassword</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 600.312px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 184.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 55.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 137.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 103.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*account</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">帳號</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*oldPassword</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">舊密碼</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr><tr style="height: 35.3125px;"><td style="width: 184.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*newPassword</span>

</td><td style="width: 55.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 137.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">新密碼</span>

</td><td style="width: 103.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span><span style="font-size: 18.6667px;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: #3598db;">effectRow</span>": "<span style="color: #b96ad9;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,</span></span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得農漁工所有客戶基本資料清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得農漁工所有客戶基本資料清單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/getCustomerListsByNatural</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sector</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">產業別</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">\[factory:製造業、natural:農漁工、industry:旅宿業\]</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusType</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">預設5 \[1:自然人、5:公司法人\]</span></span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">name</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶名稱</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~150，最多150</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;">可為空值</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(53, 152, 219);">unifiedNumber</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">統一證號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~10，最多10\[坊間好像8碼\]</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt;">可為空值</span>

<span style="font-size: 12pt;">\[依<span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別判斷使用此參數\]</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">identification</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">身分證</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~10，最多10</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt;">可為空值</span>

<span style="font-size: 12pt;">\[依<span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別判斷使用此參數\]</span></span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*cusStatus</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶狀態</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">預設-1 \[-1:全部、1:有效客戶、5:締約客戶\]</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">maintainSalesName</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">維護業務</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~4</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;"><span style="font-size: 12pt;">可為空值</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*first</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-第N筆資料開始</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*count</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;"><span style="font-size: 16px;">int</span></span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">頁數-返回M筆資料</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: blue;"><span style="color: rgb(206, 212, 217);">  
</span></span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*isOverSix</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">超過六個月</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">預設0 \[-1:全(包含超過及不超過資料)1:超過、0:沒超過\]</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>": </span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">total</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料</span></span>總筆數,</span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">lists</span>"<span style="color: rgb(185, 106, 217);">jsonArray</span>: \[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusType</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,客戶別\[1:自然人、5:公司法人\]",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusTypeName</span>": <span style="color: rgb(185, 106, 217);">string</span></span>,客戶別名稱<span style="font-size: 14.0pt;">,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態\[1:有效客戶、5:締約客戶\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatusName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">isOpen</span>": "<span style="color: #b96ad9;">int</span></span>,公司開立與否(未開立0；已開立1)",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">identification</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,身分證號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">visitCount</span>": "<span style="color: rgb(185, 106, 217);">int</span>,拜訪次數",</span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">lastServiceTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,最後一次拜訪時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">overSixTag</span>": "<span style="color: #b96ad9;">int</span>,超過6個月tag -1:全(包含超過及不超過資料)1:超過、0:沒超過"</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得單一農漁工客戶詳細基本資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px; height: 1654.28px;" width="686"><tbody><tr style="height: 74.7344px;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 74.7344px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 74.7344px;" valign="top" width="571">#### 取得單一農漁工客戶詳細基本資料

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/customer/getCustomerDetailsByNatural</span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="height: 150.297px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 150.297px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 150.297px;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="color: #3598db;"><span style="font-size: 16px;">\*no</span></span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(185, 106, 217);">string</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="121"></td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12pt; color: rgb(149, 165, 166);">可從客戶資料管理列表取得</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 514.312px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 514.312px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt; height: 514.312px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">cusId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶ID,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sector</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別\[factory:製造業、natural:農漁工、industry:旅宿業\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sectorName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,產業別名稱",</span>

<span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusType</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶別\[1:自然人、5:公司法人\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusTypeName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶別名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態\[1:有效客戶、5:締約客戶\]",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusStatusName</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶狀態名稱</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">isOpen</span>": "<span style="color: #b96ad9;">int</span></span>,公司開立與否(未開立0；已開立1)",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">unifiedNumber</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,統一證號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">identification</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,身分證號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">factoryNo</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,工廠登記證號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sex</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,性別\[0:不適用1:男2:女\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sexName</span>":<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(185, 106, 217);">string</span></span>,性別\[0:不適用1:男2:女\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">postalCode</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,郵遞區號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">address</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,地址",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel1</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話1",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel2</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,電話2",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">fax</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,傳真機",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">email</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,Email",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contact</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,聯絡人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">introducer</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,介紹人",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">remark</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,備註",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">intermediary</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,現有仲介",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNation</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,外勞國籍\[01:泰國、02:菲律賓、03:印尼、05:越南\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNationName</span>":<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(185, 106, 217);">string</span></span>,外勞國籍\[01:泰國、02:菲律賓、03:印尼、05:越南\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,外勞人數",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">laborProtectionNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,勞保人數",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">sendNumber</span>": "<span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">int</span></span></span>,派遣人數",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">devName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,開發業務姓名",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainSales</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">maintainName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,維護業務姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">lastServiceTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,最後拜訪紀錄時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,建立時間",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改時間",</span></span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedName</span>": "<span style="color: rgb(185, 106, 217);">string</span>,修改者姓名",</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 693.375px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 693.375px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 693.375px;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="height: 64.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 64.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 64.3125px;" valign="top" width="571">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得農漁工資格條件

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得農漁工資格條件</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/common/getConditions</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">cusType</span>

</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; color: rgb(185, 106, 217);">int</span>

</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS';">客戶別</span>

</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">\[1:自然人、5:公司法人\]

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">code</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,代號,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,名稱",</span><span style="font-size: 14.0pt;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# API - 取得農漁工農糧條件

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得農漁工農糧條件</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/common/getAfConditions</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"> </td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"> </td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"> </td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"> </td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"> </td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: rgb(185, 106, 217);">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">code</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,代號,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,名稱",</span><span style="font-size: 14.0pt;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>
