# Account 帳號整合驗證平台

# 簡介

## 目的

- 整合萬通內部資訊系統，進行整合驗證登入，以達到只需一組帳號，即可登入各資訊系統。
- 提供資訊部管理各資訊系統使用者資訊與狀態，方便人員到職或離職帳號管控。
- 透過同步HRM2系統使用者狀態，可以快速進行人員計行各資訊系統帳號管理。

## 專案升級評估

### 升級版本 React 19 + Next.js 15.1

- 原版本React 18 + Next.js 14.2.3

## 流程說明

### 新增帳號

1. 從Employee 資料表抓取HRM2 的使用者清單。
2. 選擇使用者後，選擇要開通的系統別(例: 挑工、CRM)，進行新增帳號(新增帳號預設狀態為: 1 =&gt; 啟用中)。
3. 此時會呼叫對應系統的API(新增使用者API)，進行新增使用者資料到該系統 (該系統預設使用者權限: 未啟用)。
4. 完成新增帳號作業，帳號資料表(account)新增使用者資料、系統別資料表(system\_list)新增系統。密碼預設: &lt;同帳號&gt;。

註1: 未選取開通的系統別也可以進行新增帳號。

### 修改帳號資料

1. 帳號資料來源與狀態為HRM2，並且會透過同步資料的方式進行更新，所以不需要另外修改使用者資料。

### 登入系統

1. 當新增帳號與開啟系統別之後，資訊人員需到該系統進行設定權限與啟用(系統預設使用者權限: 未啟用)。
2. 設定完權限與啟用後，就可以進行登入作業。
3. 使用者於開通的系統輸入帳號密碼進行登入，登入驗證階段會呼叫帳號整合平台的API進行認證。
4. 帳號整合平台會比對帳號資料表(account) 的使用者與系統別資料表(system\_list)進行驗證。
5. 驗證成功後，產生該系統所屬的Token，並包含驗證成功訊息回傳給登入的系統別。
6. 取得驗證成功與Token後，就可以使用該Token與後端通訊。

註: Token 到期時間預設為 24hr

### 帳號鎖定與關閉

1. 員工帳號狀態可進行停用，當進行停用後，此員工所有的資訊系統都無法進行登入(status: 0:未啟用; 1:啟用; 2:停用)。
2. 帳號關閉則依照HRM2上面使用者工作狀態(job\_status)決定。 在職中: 1 =&gt; 帳號啟用中，可登入。 已離職: 2 =&gt; 帳號停用，不可登入。 留職停薪: 3 =&gt; 帳號停用，不可登入。
3. 是否可登入各系統別狀態，則可透過&lt;員工帳號管理&gt;的登入系統別進行設定，目前先\[不會針對個別系統別\]進行啟用或鎖定作業。 (此執行作業會呼叫該系統API進行鎖定與啟用設定)

### 帳號狀態與查詢

1. 帳號狀態(在職狀態)會在每天多個時段進行與HRM2同步作業(資料主要為個人基本資料與在職狀態)。 例: 該人員當日HRM2早上設定離職，則中午系統進行資料同步後，會變更為: 2 =&gt; 已離職。
2. 查詢帳號資料時，則會抓取帳號管理的基本資料進行檢視。如要修改人員個人資料，則需要登入HRM2進行修改。

# 平台功能

## 平台說明

目前平台會分多階段進行開發，資訊系統管理功能。後續，會在2025年過年後，依照系統導入進度加入帳號權限與角色管理。

## 功能模組說明

1. 帳號管理功能 =&gt; /account 已新增的帳號目前預設不可刪除，可進行帳號停用(status: 2) 帳號管理角色有: admin 系統管理員 (目前預設權限與owner相同) owner 資訊系統負責人 user 一般使用者
2. 資訊系統管理 =&gt; /info-system
3. 管理者設定 =&gt; /admin
4. 登入 =&gt; /login
5. 儀錶板 =&gt; /dashboard

# 後端 API 說明

## API 說明

\[系統別管理功能\] SystemGroup

1. 查詢服務系統別清單API (挑工、考勤打卡與CRM) =&gt; /getSystemList
2. 建立新的服務系統別API =&gt; /createSystem
3. 修改(移除)服務系統別API =&gt; /updateSystem

\[使用者帳號資料表\] AccountGroup

1. 查詢使用者帳號使用者清單 =&gt; /getAccountList
2. 新增使用者帳號資訊 =&gt; /createAccount
3. 修改使用者帳號資訊 =&gt; /updateAccount

# API

#API

# 登入

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 810px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">後站登入</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/login</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">No</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[Request body\]\[JsonObject\]</span>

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

</td><td style="width: 90.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~64</span>

</td><td style="width: 83.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 12.0pt; color: blue;"> </span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: rgb(185, 106, 217);">jsonObj</span>):{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: #3598db;">account</span>": "<span style="color: rgb(185, 106, 217);">string</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,使用者帳號(工號),對照HRM的user\_id</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">department</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,部門</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">role</span>": "<span style="color: rgb(185, 106, 217);">int</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,系統角色\[1:系統管理員(admin) 2: 資訊人員(owner), 3: 一般使用者(user)\]</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">token</span>"(<span style="color: rgb(185, 106, 217);">jsonObj</span>): {</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">access\_token</span>": "<span style="color: rgb(185, 106, 217);">string</span>, token",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">expires\_in</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,token</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">存活時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">小時</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">)\[</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">預設</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">24</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">小時</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">expires\_time</span>":"<span style="color: rgb(185, 106, 217);">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">, token</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">過期時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>}</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">

</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">1.帳號或密碼錯誤!

2.帳號已被停用。

</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115">  
</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 查詢服務系統別清單API (挑工、考勤打卡與CRM)

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">查詢服務系統別清單API (挑工、考勤打卡與CRM)</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/system/getSystemList</span>"</span>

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

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;">  
</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span>: </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">\[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">pid</span>": <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">int</span></span></span></span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,專案編號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統名稱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">systemCode</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,專案代號或系統代號",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">systemType</span>": "<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">int</span></span></span></span></span>,系統類型(1:套裝系統; 2:自開發系統)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">systemTypeName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,系統類型(1:套裝系統; 2:自開發系統)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">port</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,port號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">apiUrl</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,系統API服務網址</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">status</span>": "<span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">int</span></span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,系統狀態(0:未啟用; 1:啟用中; 2:已停用)</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">statusTxt</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,系統狀態(0:未啟用; 1:啟用中; 2:已停用)",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">description</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,說明",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdBy</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,建立者帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">createdByName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,建立者",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedBy</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedByName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,建立時間",</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">>



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 建立新的服務系統別API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立新的服務系統別API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/system/createSystem</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 341.375px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*pid</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">專案編號</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 47.9062px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 47.9062px;"><span style="color: rgb(53, 152, 219);">\*systemCode</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">專案代號或系統代號</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">  
</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*name</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">系統名稱</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 37.9062px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 37.9062px;"><span style="color: rgb(53, 152, 219);">\*systemType</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 37.9062px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 37.9062px;">系統類型</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 37.9062px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 37.9062px;">(1:套裝系統; 2:自開發系統)</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">port</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 47.9062px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 47.9062px;"><span style="color: rgb(53, 152, 219);">\*apiUrl</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">系統API服務網址</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">  
</td></tr><tr style="height: 47.9062px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 47.9062px;"><span style="color: rgb(53, 152, 219);">\*status</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">系統狀態</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 47.9062px;">(0:未啟用; 1:啟用中; 2:已停用)</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">description</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">說明</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>":</span><span style="font-family: 'Arial Unicode MS'; font-size: 14pt;">{</span>

<span style="font-size: 18.6667px;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統名稱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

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

# 修改服務系統別API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px; height: 916.719px;" width="686"><tbody><tr style="height: 22.75px;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 22.75px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 22.75px;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">修改服務系統別API</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/system/updateSystem</span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="height: 335.828px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 335.828px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 335.828px;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*name</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">系統名稱</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*systemType</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">系統類型</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">(1:套裝系統; 2:自開發系統)</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">port</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*apiUrl</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">系統API服務網址</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*status</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">系統狀態</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">(0:未啟用; 1:啟用中; 2:已停用)</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">description</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">說明</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*id</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr></tbody></table>

</td></tr><tr style="height: 89.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 89.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt; height: 89.3125px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>": </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">{</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統名稱",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

</td></tr><tr style="height: 247.266px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 247.266px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 247.266px;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="height: 64.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 64.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 64.3125px;" valign="top" width="571">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 查詢使用者帳號使用者清單API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">查詢使用者帳號使用者清單API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/account/getAccountList</span>"</span>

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

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;">  
</td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span>: </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">\[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: #3598db;">account</span>": <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">string</span></span></span></span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,帳號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,姓名",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">email</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,信箱",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">role</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統角色 0:系統管理員(admin)1:代理管理員 2: 資訊人員(owner), 3: 一般使用者(user)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">roleName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,系統角色",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">jobStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,在職狀態(1:在職2:離職3:留職停薪)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">jobStatusName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,在職狀態(1:在職2:離職3:留職停薪)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">status</span>": "<span style="color: #b96ad9;">int</span></span>,帳號狀態(0:未啟用; 1:啟用中; 2:已停用)",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">companyId</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,公司編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">companyName</span>": "<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">string</span></span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,公司</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">departmentName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,部門名稱",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">departmentShortName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,部門簡稱",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,建立時間",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedBy</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedByName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">useSystem</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,資訊系統權限",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: #3598db;">roleInfo</span>"<span style="font-size: 14.0pt;"><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span></span>: \[</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> {</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> <span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> "<span style="color: rgb(53, 152, 219);">systemCode</span>":"<span style="color: rgb(185, 106, 217);">string</span>,專案代號或系統代號",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> "<span style="color: rgb(53, 152, 219);">name</span>":"<span style="color: rgb(185, 106, 217);">string</span>,系統名稱",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> "<span style="color: rgb(53, 152, 219);">roleSet</span>":"<span style="color: rgb(185, 106, 217);">int</span>,(1:有權限;0:沒有權限)</span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;">",</span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> "<span style="color: rgb(53, 152, 219);">isLock</span>":"<span style="color: rgb(185, 106, 217);">int</span>,是否鎖定(0:未鎖定; 1:鎖定)",</span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">lastLoginTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,最後登入時間",</span> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">modifiedBy</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedByName</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改者",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> },...</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> \]</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 取得HRM員工基本資料API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得HRM員工基本資料API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/employee/getEmployeeInfo</span>"</span>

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

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*userId</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">員工HRM2帳號</span></td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span>: </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">\[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">userId</span>": <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">int</span></span></span></span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,員工HRM2帳號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">employeeName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,員工姓名",</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">jobStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,在職狀態 (1:在職2:離職3:留職停薪)",</span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">jobStatusName</span>": "<span style="color: rgb(185, 106, 217);">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,在職狀態 (1:在職2:離職3:留職停薪)",</span> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">companyId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,HRM公司編號",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">companyName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,公司",</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"><span lang="EN-US"> "<span style="color: rgb(53, 152, 219);">departmentName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US">,部門</span><span lang="EN-US">",</span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">departmentShortName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,部門簡稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">email</span>": "<span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">string</span></span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,信箱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">updatedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">1.員工不存在於HRM中，請確認。</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 新增使用者帳號資訊API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">新增使用者帳號資訊API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/account/createAccount</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 316.219px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*account</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">使用者帳號</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*name</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">姓名</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*companyId</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">公司編號</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 32.875px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 32.875px;"><span style="color: rgb(53, 152, 219);">\*departmentName</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 32.875px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 32.875px;">部門</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 32.875px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 32.875px;">  
</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*email</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">信箱</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr><tr style="height: 81.5px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 81.5px;"><span style="color: rgb(53, 152, 219);">\*role</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.5px;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.5px;">系統角色</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.5px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.5px;">系統角色。0:系統管理員(admin)1:代理管理員 2: 資訊人員(owner), 3: 一般使用者(user) </td></tr><tr style="height: 42.0938px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 42.0938px;"><span style="color: rgb(53, 152, 219);">systemCode</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 42.0938px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 42.0938px;">資訊系統代碼</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 42.0938px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 42.0938px;">格式 :

<span style="color: rgb(224, 62, 45);">"MSCRM,PICKING"</span>

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*source</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">int</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">帳號來源</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">帳號來源: 0:系統; 1:HRM2<span style="color: rgb(53, 152, 219);">(預設)</span>; 2:自定義

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>":</span><span style="font-family: 'Arial Unicode MS'; font-size: 14pt;">{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">account</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,帳號",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,姓名"</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">1.此帳號已存在。

</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# [X]查詢User使用者帳號資訊API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">查詢User使用者帳號資訊API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/account/getAccountInfo</span>"</span>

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

</td></tr><tr><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*account</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: #b96ad9;">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">員工HRM2帳號</span></td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: #3598db;">data</span>":</span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">{</span></span></span>

<span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">accountInfo</span>"<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span>: </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">\[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">account</span>": <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">int</span></span></span></span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,員工HRM2帳號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,員工姓名",</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">jobStatus</span>": "<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,在職狀態 (1:在職2:離職3:留職停薪)",</span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">jobStatusName</span>": "<span style="color: rgb(185, 106, 217);">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,在職狀態 (1:在職2:離職3:留職停薪)",</span> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">status</span>": "<span style="color: rgb(185, 106, 217);">int</span>,帳號狀態(0:未啟用; 1:啟用中; 2:已停用)",</span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">companyId</span>": "<span style="color: rgb(185, 106, 217);">int</span></span>,HRM公司編號",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">companyName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span>,公司",</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"><span lang="EN-US"> "<span style="color: rgb(53, 152, 219);">departmentName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US">,部門</span><span lang="EN-US">",</span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">departmentShortName</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,部門簡稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">email</span>": "<span style="mso-spacerun: yes;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="color: rgb(185, 106, 217);">string</span></span></span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,信箱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">role</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,角色",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,建立時間",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\],</span>

<span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">role</span>"<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;"><span style="color: rgb(185, 106, 217);">jsonArray</span></span></span></span>: </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">\[</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> {</span></span></span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">systemCode</span>": <span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,專案代號或系統代號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統名稱",</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">roleSet</span>": "<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,系統權限 (1:有0:無)",</span> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> "<span style="color: rgb(53, 152, 219);">isLock</span>": "<span style="color: rgb(185, 106, 217);">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,啟用狀態 (1:啟用0:不啟用)",</span> </span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">modifiedTime</span>": "<span style="mso-spacerun: yes;"><span style="color: rgb(185, 106, 217);">string</span></span></span>,修改時間",</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">},...</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span><span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> }</span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">  
</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 修改使用者帳號資訊API

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px; height: 916.719px;" width="686"><tbody><tr style="height: 22.75px;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 22.75px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 22.75px;" valign="top" width="571">#### 修改使用者帳號資訊API

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/account/updateAccount</span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="height: 335.828px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 335.828px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 335.828px;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 176.562px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 86.4375px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 51.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 96.7969px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 68.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 316.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr><td style="width: 86.4375px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">\*jsonString</span></td><td style="width: 51.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 96.7969px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(224, 62, 45);">Json String</span></td><td style="width: 68.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 316.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(224, 62, 45);">字串格式:</span>

<span style="color: rgb(53, 152, 219);">'{"account":"admin",</span>  
<span style="color: rgb(53, 152, 219);"> "name":"系統管理員",</span>  
<span style="color: rgb(53, 152, 219);"> "role":1,</span>  
<span style="color: rgb(53, 152, 219);"> "status":0,</span>  
<span style="color: rgb(53, 152, 219);"> "roleInfo":\[</span>  
<span style="color: rgb(53, 152, 219);"> {</span>  
<span style="color: rgb(53, 152, 219);"> "systemCode":"MSCRM",</span>  
<span style="color: rgb(53, 152, 219);"> "updateFlag":1</span>  
<span style="color: rgb(53, 152, 219);"> },</span>  
<span style="color: rgb(53, 152, 219);"> {</span>  
<span style="color: rgb(53, 152, 219);"> "systemCode":"ATTEND",</span>  
<span style="color: rgb(53, 152, 219);"> "updateFlag":3</span>  
<span style="color: rgb(53, 152, 219);"> }</span>  
<span style="color: rgb(53, 152, 219);"> \]</span>  
<span style="color: rgb(53, 152, 219);">}'</span>

<span style="color: rgb(224, 62, 45);">參數說明:</span>

<span style="color: rgb(206, 212, 217);">account - string 帳號，</span>

<span style="color: rgb(206, 212, 217);">name - string 姓名，</span>

<span style="color: rgb(206, 212, 217);">role - int 系統角色\[0:系統管理員(admin)1:代理管理員 2: 資訊人員(owner), 3: 一般使用者(user)\]， </span><span style="color: rgb(206, 212, 217);">status - int 帳號狀態\[0:未啟用; 1:啟用中; 2:已停用\]</span>

<span style="color: rgb(206, 212, 217);"><span style="color: rgb(53, 152, 219);"> --</span></span>

<span style="color: rgb(206, 212, 217);">systemCode - string 專案代號或系統代號，</span>

<span style="color: rgb(206, 212, 217);">updateFlag - int 0:不做任何處理; </span>

<span style="color: rgb(206, 212, 217);"> 1:\[insert,未啟用(鎖定)\]; </span>

<span style="color: rgb(206, 212, 217);"> 2:\[insert,啟用(未鎖定)\]; </span>

<span style="color: rgb(206, 212, 217);"> 3:\[update,未啟用(鎖定)\];</span>

<span style="color: rgb(206, 212, 217);"> 4:\[update,啟用(未鎖定)\]</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 89.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 89.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt; height: 89.3125px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>": </span><span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">{</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"> "<span style="color: rgb(53, 152, 219);">account</span>": "<span style="color: rgb(185, 106, 217);">string</span>,帳號",</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,姓名",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

</td></tr><tr style="height: 247.266px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 247.266px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 247.266px;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**



<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="height: 64.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 64.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt; height: 64.3125px;" valign="top" width="571">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 密碼重置

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token (經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%BE%8C%E7%AB%99%E7%99%BB%E5%85%A5-post%2Fget-" style="border-collapse: collapse; border: none; width: 919px;" width="686"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 174.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 634.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="571">#### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">密碼重置API</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_tzq8p0uufqgn"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/account/resetPassword</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt;"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: red; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Yes</span></span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 688px; height: 316.219px;" width="515"><tbody><tr style="height: 35.3125px;"><td style="width: 167.438px; border: 1pt solid black; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

</td><td style="width: 72.4375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 104.797px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="103"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 136.375px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="121"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 138.141px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 35.3125px;" valign="top" width="111"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 31.1094px;"><td style="width: 167.438px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 31.1094px;"><span style="color: rgb(53, 152, 219);">\*account</span></td><td style="width: 72.4375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;"><span style="color: rgb(185, 106, 217);">string</span></td><td style="width: 104.797px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">使用者帳號</td><td style="width: 136.375px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td><td style="width: 138.141px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 31.1094px;">  
</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 634.5px; border: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>":</span><span style="font-family: 'Arial Unicode MS'; font-size: 14pt;">{</span>

<span style="font-size: 18.6667px;"> <span style="font-size: 14.0pt;">"<span style="color: #3598db;">table\_name</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,紀錄資料表名稱(attend\_log)",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: #3598db;">rowcount</span>": "<span style="color: rgb(185, 106, 217);">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,更新資料筆數",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">processing\_time</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,處理時間",</span></span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> <span style="font-size: 18.6667px;"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">err\_msg</span>": "<span style="color: rgb(185, 106, 217);">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,錯誤訊息",</span></span> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> <span style="font-size: 14.0pt;">}</span></span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">> **<span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> 範例:</span></span><span lang="EN-US" style="font-size: 9pt; font-family: 'Courier New'; color: rgb(230, 126, 35); background: rgb(51, 51, 51);"><span style="mso-spacerun: yes;"> </span></span>**


<span style="color: white; font-family: 'Courier New'; font-size: 9pt;"> </span>  
</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:1)</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="571">1.使用者帳號不存在。

2.使用者帳號已被停用，請聯絡系統管理員。

</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes;"><td style="width: 174.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 634.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="571"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>
