# 挑工系統

# 系統基本資料

# 系統環境

### Photon OS 4.0 (VM)

IP Addr: 192.168.6.39

### 技術

採前後端技術分離+MySQL

- 前端：Next.js 14.x + React 18 (TypeScript)
- 後端：ASP.NET Core 6.0 C#
- 資料庫: MySQL 8.0 


### 網站發布使用domain:

- 挑工前台: https://picking.manstrong.com.tw
- 挑工後站:https://padmin.manstrong.com.tw
- 後端API: https://api.manstrong.com.tw/api

## 軟體架構

採用Docker 整合 3 個專案進行整合部署。


## 需求單狀態

由業務建立挑工需求單，送出需求單後，在後台由海外部人員進行處理作業。

1. 編輯中(0): 業務建立需求單後的狀態。
2. 申請中(1): 業務完成挑工後，送出需求單的狀態。
3. 媒合中(2): 海外部接收到挑工需求單後，進行詢問移工是否合意期間時的設定的狀態。
4. 已合意(3): 移工口頭答應，尚等文件簽回。
5. 結案(4): 海外部完成移工合意後，並且完成評工表回簽上傳後，開始進行移工引進流程，則狀態為結案。產生案件編號。
6. 中止(5): 海外部進行詢問移工合意失敗或由業務提出中止需求的狀態。

## 移工挑選紀錄

挑工需求單內移工挑選紀錄。

1. 正式(0): 業務進行替客挑工時，確認挑選此移工後，新增挑選清單後的初始狀態。
2. 歷史(1): 由海外部退回需求單，業務需要重新挑工，但此筆挑選資料保留。

## 挑選志願序

由業務進行替客挑工時，挑選移工的順序，並完成提交(申請中)。

1. 正選(0): 業務挑工。
2. 備選(1): 業務挑工。

# 移工履歷狀態

由系統或海外部人員進行變更移工履歷狀態。

1. 隱藏(Hide): 海外部自行設定。
2. 開放(Open): 由系統自動修改(業務取回挑工需求單)或海外部自行設定。
3. 中選(Chose): 當業務挑選此移工為正選後，並送出需求單後，需求單狀態為"申請中"時，由系統自動修改。
4. 合意(Match): 海外部自行設定。挑工需求單狀態為結案後，由系統或海外修改。
5. 已入境(Lab\_in): 海外部自行設定(引進案件流程結束)。
6. 退出(Something): 海外部自行設定。
7. 合意後退出(Leave): 海外部自行設定。
8. 刪除(Del)
9. 其他

## 失效狀態顯示條件:

1. 當挑選志願序為"備選(0)"
2. 履歷狀態"不為開放(Open)"
3. 移工挑選狀態為挑選(0)，則顯示失效。

# 操作更動狀態

## 退回 挑工需求單系統流程

由海外部進行修改。

1. 需求單狀態變成"編輯中"
2. 移工挑選狀態: 正選與備選移工的挑選狀態都變更為 "取消挑選(1)
3. 挑選志願序: 資料不變更。
4. 履歷狀態: 由海外部人員操作決定 隱藏、開放或退出。

## 提交 挑工需求單流程

由業務於\[前台 member\]操作

- API名稱：submitPickerRequire
- 操作：前站-業務權限-需求單管理。
- 狀態更動前檢查： 
    1. 業務權限
    2. 需求單狀態為"編輯中(0)"。
    3. 評工表必填欄位檢查。
    4. 挑選清單內有2份履歷，且皆為"開放(Open)"。
- 更動狀態： 
    1. 需求單狀態改為"申請中(1)"。
    2. 挑選清單內挑選狀態為"挑選(0)"且志願序為"正選(0)"，將該履歷狀態改為"中選(Chose)"。
    3. 寫需求單異動歷程記錄/移工履歷異動紀錄

## 取回 挑工需求單流程

由業務於\[前台 member\]操作

- API名稱：retrievePickerRequire
- 操作：前站-業務權限-需求單管理。
- 狀態更動前檢查： 
    1. 業務權限
    2. 需求單狀態為"申請中(1)"。
- 更動狀態： 
    1. 需求單狀態改為"編輯中(0)"。
    2. 挑選清單內挑選狀態為"挑選(0)"、志願序為"正選(0)"、履歷狀態為"中選(Chose)"，將該履歷狀態改為"開放(Open)"。
    3. 寫需求單異動歷程記錄/移工履歷異動紀錄。

## 更新 挑工需求單狀態流程

由海外部於\[後台 admin\]操作

- API名稱：updatePickerRequireState
- 流程狀態: 
    - 編輯中 (業務人員) : 退回需求單的狀態。由海外人員變更移工履歷狀態。
    - 申請中 (海外部人員): 業務送出需求單後的狀態。
    - 媒合中 (海外部人員): 不會變更移工履歷狀態(正選履歷狀態 = 中選)，並由海外詢問移工意願。
    - 結案: (海外部人員): 表示移工已合意，並已上傳已媒合女傭簽名的評工表後，完成確認與狀態變更為結案。系統自動變更移工履歷狀態=合意。並產生引進移工案件編號。
    - 中止 (海外部人員): 變更此狀態時，由海外人員變更移工履歷狀態。
- 操作：後台-挑工案件管理-案件需求作業。
- 狀態更動前檢查： 
    1. 管理權限 (目前未套用)
    2. 需求單狀態不能為 "編輯中(0)" (需由業務進行送出作業)
    3. 評工表必填欄位檢查。
    4. 挑選清單內有2份履歷，且皆為"開放(Open)"。
- 更動狀態： 
    1. 需求單狀態改為"申請中(1)"。
    2. 挑選清單內挑選狀態為"挑選(0)"且志願序為"正選(0)"，將該履歷狀態改為"中選(Chose)"。
    3. 寫需求單異動歷程記錄/移工履歷異動紀錄

# 後台管理- 功能列說明

<div id="bkmrk-%E6%9C%83%E5%93%A1%E8%B3%87%E6%96%99%E7%AE%A1%E7%90%86">會員資料管理</div>1. 會員申請審核(已建立，待測試)
2. 會員管理作業
3. 會員資料報表

<div id="bkmrk-%E7%A7%BB%E5%B7%A5%E5%B1%A5%E6%AD%B7%E7%AE%A1%E7%90%86">移工履歷管理</div>1. 新增移工履歷(已建立，待測試)
2. 移工履歷管理
3. 移工資料報表

<div id="bkmrk-%E6%8C%91%E5%B7%A5%E6%A1%88%E4%BB%B6%E7%AE%A1%E7%90%86">挑工案件管理</div>1. 挑工需求作業(已建立，待測試)
2. 案件進度管理
3. 案件資料報表

<div id="bkmrk-%E5%BC%95%E9%80%B2%E6%B5%81%E7%A8%8B%E7%AE%A1%E7%90%86">引進流程管理</div>1. 移工進度更新
2. 移工進度管理
3. 新增入境通知
4. 入境通知管理

<div id="bkmrk-%E7%B3%BB%E7%B5%B1%E7%AE%A1%E7%90%86">系統管理</div>1. 頁面選單設計
2. 網站角色管理(已建立、待導入角色管理)
3. 使用者權限

<div id="bkmrk-%E5%85%B6%E4%BB%96">其他</div>

# 後端API開發

<p class="callout info">資料夾說明</p>

**<span style="color: rgb(224, 62, 45);">\[wwwroot\]</span>**-&gt;公共資源，放可隨意讀取的圖片

**<span style="color: rgb(224, 62, 45);">\[App\_Code\]</span>**-&gt;共用類別、通用Function處理

**<span style="color: rgb(224, 62, 45);">\[Controllers\]</span>**-&gt;API呼叫

**<span style="color: rgb(224, 62, 45);">\[CustomExceptionMiddeware\]</span>**-&gt;中介池\[客製\]，目前用來處理錯誤訊息統一回覆格式

**<span style="color: rgb(224, 62, 45);">\[FileUpload\]</span>**-&gt;檔案上傳公共資料夾，目前未對其做安全性限制

**<span style="color: rgb(224, 62, 45);">\[Models\]</span>**-&gt;類別定義

**<span style="color: rgb(224, 62, 45);">\[ModuleFile\]</span>**-&gt;範本檔

**<span style="color: rgb(224, 62, 45);">\[Security\]</span>**-&gt;登入驗證相關

<p class="callout info">Controllers資料夾內層說明</p>

**<span style="color: rgb(224, 62, 45);">\[admin\]</span>**-&gt;後站API呼叫

\[acount\]-&gt;使用者/帳號查詢

\[agency\]-&gt;國內外供應商

\[picker\]-&gt;移工履歷/挑工作業/引進作業

\[websystem\]-&gt;系統選單/角色設計/使用者角色對應

**<span style="color: rgb(224, 62, 45);">\[member\]</span>**-&gt;前站API呼叫

**<span style="color: rgb(224, 62, 45);">\[common\]</span>**-&gt;公共資料/無敏感性資料 API呼叫 ex:地區/教育程度

<p class="callout info">資料庫連線</p>

所有資料庫連線資訊皆在appsetting.json

開發時，appsetting.json中參數

<div id="bkmrk-%C2%A0%22debugmode%22%3A-%7B-%C2%A0-%C2%A0-"><div> "DebugMode": {</div><div> "isOpen": false, <span style="color: rgb(224, 62, 45);">=&gt;要改成true,才能在開發環境透過192開頭的IP進行資料庫連線。</span></div><div> "//isOpen": "是否在開發模式，用於上方資料庫連線取哪一個連線字串"</div><div> }</div></div><div id="bkmrk-"></div><div id="bkmrk-%E5%9C%A8%E6%9B%B4%E6%96%B0%E7%A8%8B%E5%BC%8F%E7%A2%BC%E6%99%82%EF%BC%8C%E8%A9%B2%E5%8F%83%E6%95%B8%E8%A6%81%E7%B6%AD%E6%8C%81false%E3%80%82">在更新程式碼時，該參數要維持false。使正式build時取用的是docker內部IP(172開頭碼)</div><div id="bkmrk--0"></div><p class="callout info">認證說明</p>

使用JWT Token進行登入許可。  
使用AcionFilter進行登入驗證。JWT加密字串，在appsetting.json。

目前登入驗證分為admin/member \[ 管理平台(後台) / 前台\]

**<span style="color: rgb(224, 62, 45);">後台登入</span>**，取得該帳號的系統角色身份與可以瀏覽的選單資訊。

使用adminController繼承，該類別即可對該API進行後台登入驗證，並取得使用者資料。

**<span style="color: rgb(224, 62, 45);">前站登入</span>**，有SFOMS帳號者可以登入，只有單一身分。

使用memberController繼承，該類別即可對API進行前台登入驗證，並取得使用者資料。

<p class="callout info">FineReport開發</p>


<div id="bkmrk-%E6%BF%80%E6%B4%BB%E7%A2%BC%3A99c71029-6cd15bd"><div><div>激活碼:99c71029-6cd15bd56-d313-38a62f59892c</div><div>安裝檔案:公共槽/Tool/FineReport11.0&amp;套件安裝檔</div><div>設定工作區間</div><div>[https://help.fanruan.com/finereport-tw/doc-view-4019.html](https://help.fanruan.com/finereport-tw/doc-view-4019.html)</div><div> </div></div></div>[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-03/scaled-1680-/image.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-03/image.png)

<p class="callout success">目前使用</p>

- 挑工需求單報表\[開發ING\]
- 引進案件報表

限制只能用公司內部區域網路，故不符合社福加盟主使用。

- 內嵌在前端頁面
    
    使用iframe進行內嵌FineReport 頁面

```Javascript
const fineReportURL = 'http://192.168.6.74:8080/webroot/decision/view/report?viewlet=Picker%252F%25E6%258C%2591%25E5%25B7%25A5%25E9%259C%2580%25E6%25B1%2582%25E5%2596%25AE%25E4%25BD%259C%25E6%25A5%25AD_240216%25E7%25B5%2582%25E7%2589%2588.cpt&user_no=';

<iframe src={fineReportURL + userNo } width={'100%'} height={850}></iframe>

```

# 前站功能說明

<p class="callout info">訪客</p>

頁面瀏覽-\[首頁/國籍介紹\]

挑工清單，可以挑3位喜愛工人，並填寫基本資料。

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-05/scaled-1680-/xXdimage.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-05/xXdimage.png)

<p class="callout info">業務登入</p>

使用SFOMS系統帳號登入。

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-05/scaled-1680-/vNOimage.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-05/vNOimage.png)

<p class="callout success">\[業務功能列\]</p>

- **客戶申請查詢**

1. 督導指定業務拜訪，可從這裡查詢到該客戶當時填寫的基本資料及3名喜愛工人清單。
2. 可從該頁面查詢後，加入到替客挑工的挑選清單。

- **需求單管理**

1. 替客挑工需求單發起。需在AB1建立好資料，等系統同步時間後，再發起需求單。
2. 使用契約編號發起需求單，僅能使用業務自己所負責的契約編號。
3. 該契約編號並未限制只能發起一張需求單。\[怕有其他使用情境\]
4. 從該頁面可以點選需求單，進入替客挑工模式。

<p class="callout success">\[履歷卡片\]</p>

- **履歷詳細資料**

1. 履歷詳細資料顯示
2. 履歷PDF檔案瀏覽
3. YT影片-移工自我介紹影片瀏覽

- **替客挑工**

1. 替客挑工代入單號後，可新增該履歷進挑選清單。

- **TAG標示**

1. 指定工標示
2. YouTube影片標示

<p class="callout success">\[替客挑工功能列\]</p>

- **單號**

1. 從需求單列表中點選需求單帶入。
2. 單號點選時會進入到需求單主畫面。
3. 該畫面可以進行\[家庭成員修改/提交需求單/取回需求單/取消需求單\]
4. <span style="background-color: rgb(251, 238, 184);">提交需求單</span>：須滿足以下條件 
    1. 需求單須有核函申請的實辦件日期\[SA20/SH20\]。
    2. 評工表必填選項皆有資料。
    3. 挑選清單有首選/備選履歷，且兩份履歷皆為\[開放\]狀態。
5. <span style="background-color: rgb(251, 238, 184);">取回需求單</span>：需求單狀態須為\[申請中\]，才能取回。否則聯繫海外部進行退回。取回時將開放首選移工履歷。
6. <span style="background-color: rgb(251, 238, 184);">取消需求單</span>：情境為受照顧者往生、雇主違約...等，不再需要替客挑工。

- **評工表**

填寫評工表，除了選項設計有防呆。當未儲存時無法離開該頁面。必填選項在提交需求單時才檢查，原因是評工表的填寫非一次性能完成。

- **挑選清單**

首選/備選 移工履歷。在該頁面可以交換志願序。若挑選後未儲存在右下角會有紅色提示框。需到該頁面進行儲存。

<p class="callout info">會員登入</p>

待開發。

# 前站開發技術說明文件

<p class="callout info">資料夾說明</p>

\[<span style="color: rgb(224, 62, 45);">**components**</span>\] 元件資料夾，包含Layout也視為一個元件。

\[**<span style="color: rgb(224, 62, 45);">configs</span>**\] 無使用，設定檔，透過該程式取公共參數，後改用環境參數。

\[<span style="color: rgb(224, 62, 45);">**constants**</span>\] 定義類別

\[**<span style="color: rgb(224, 62, 45);">contexts</span>**\] 共用function / 狀態管理 / fetchAction

\[<span style="color: rgb(224, 62, 45);">**pages**</span>\] 頁面(資料夾即route)

\[<span style="color: rgb(224, 62, 45);">**public**</span>\] 公共資源圖片...

\[<span style="color: rgb(224, 62, 45);">**styles**</span>\] 公共資源CSS設定

<p class="callout info">環境參數</p>

\[**.env.development**\] 當使用yarn dev時，使用該環境參數

\[**.env.production**\] 當使用yarn build發布時，使用該環境參數

<p class="callout info">狀態管理</p>

<p class="callout success">CountryFilterState.tsx</p>

使用zustand進行狀態管理。  
用於國籍選擇頁面時，上方Header選擇國籍切換時，可以傳入該參數到頁面中。  
觸發資料寫入：上方Header下拉式清單  
資料顯示：頁面篩選後資料

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-06/scaled-1680-/kARimage.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-06/kARimage.png)

<p class="callout success">laborcart.tsx</p>

使用useReducer、useContext進行狀態管理。  
用於訪客拜訪時，挑工清單中的喜愛工人清單。  
觸發資料寫入：移工履歷卡片中挑選按鈕。  
資料顯示：Header挑工清單icon顯示、挑工清單頁面。

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-06/scaled-1680-/1otimage.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-06/1otimage.png)

<p class="callout success">salesLaborCartStore.tsx</p>

使用zustand進行狀態管理。  
用於業務登入後，進行替客挑工。 挑工資料紀錄。  
觸發資料寫入：需求單列表資料元件中\[替客挑工\]按鈕、移工履歷元件上\[替客挑工\]按鈕  
資料顯示：替客挑工功能列、需求單號主畫面、挑選清單畫面。

[![image.png](http://192.168.6.30:6875/uploads/images/gallery/2023-06/scaled-1680-/ebTimage.png)](http://192.168.6.30:6875/uploads/images/gallery/2023-06/ebTimage.png)

<p class="callout info">套件(資源庫)使用</p>

- react-multi-carousel  
    首頁-履歷卡片左右滑動顯示  
    [https://github.com/YIZHUANG/react-multi-carousel](https://github.com/YIZHUANG/react-multi-carousel)
- react-paginate  
    國籍介紹-履歷卡片-分頁切換功能  
    [https://github.com/AdeleD/react-paginate#readme](https://github.com/AdeleD/react-paginate#readme)
- react-hook-form  
    表單填寫送出給API，運用多功能  
    [https://react-hook-form.com/](https://react-hook-form.com/)
- Styled Icons  
    免費ICON取用，已元件化  
    [https://styled-icons.dev/?s=](https://styled-icons.dev/?s=)
- ReactStrap  
    將BootStrap的做法元件化  
    [https://reactstrap.github.io/?path=/docs/components-alert--colors](https://reactstrap.github.io/?path=/docs/components-alert--colors)
- react-device-detect  
    偵測裝置，判斷是否行動裝置  
    [https://yarnpkg.com/package/react-device-detect](https://yarnpkg.com/package/react-device-detect)
- yup  
    驗證填入項目是否符合規則，同JS的yup資源庫  
    [https://www.npmjs.com/package/yup?activeTab=readme#api](https://www.npmjs.com/package/yup?activeTab=readme#api)
- React-toastify  
    彈跳提醒視窗  
    [https://fkhadra.github.io/react-toastify/introduction/](https://fkhadra.github.io/react-toastify/introduction/)

<div id="bkmrk--2">  
</div>

# 文件說明

<div class="ts-wiki-page-content-parent" id="bkmrk-api%E8%AA%AA%E6%98%8E%E6%96%87%E4%BB%B6%E2%86%92https%3A%2F%2Fdocs"><div class="ts-wiki-page-content"><div acc-role-dom="canvas-section" class="page-sections" role="application"><div class="wiki-section-and-add" ng-repeat="wikiSection in wikiPageCtrl.canvas.selectedPage.sections"><div aria-label="最後一個區段: 文件說明。 按下 Enter 以編輯區段標題、按向下鍵以顯示新增區段按鈕，而按下 ESC 以返回先前的功能表。" class="ts-wiki-section" id="bkmrk-api%E8%AA%AA%E6%98%8E%E6%96%87%E4%BB%B6%E2%86%92https%3A%2F%2Fdocs-0" ng-attr-calling-screen-focus="{{(wikiSectionCtrl.isFirst) ? 'first-section' : undefined}}" ng-class="{'ts-wiki-section-editing': wikiSection.editing && wikiSectionCtrl.editorReady, 'ts-wiki-section-locked': wikiSection.locked}" simple-focus="wikiSectionCtrl.constructAriaLabelForSection($event, wikiSection.title)" tabindex="-1"><div acc-role-dom="canvas-inside-section" class="wiki-canvas-inside-section"><div class="ts-wiki-section-view" ng-if="!wikiSection.editing || !wikiSectionCtrl.editorReady"><div class="ts-wiki-viewer" ng-class="{'ts-wiki-viewer-section-locked': wikiSection.locked}"><div class="ts-wiki-viewer-content-and-marker"><div acc-role-dom="canvas-inside-section" aria-labelledby="wiki-viewer-content-5" class="ts-wiki-viewer-content html" compile="wikiViewerCtrl.contentToRender" data-clickable-element="" data-tid="wiki-viewer-content-5" id="bkmrk-api%E8%AA%AA%E6%98%8E%E6%96%87%E4%BB%B6%E2%86%92https%3A%2F%2Fdocs-1" ng-class="::{'default-cursor' : wikiViewerCtrl.shouldShowDefaultCursor}" simple-focus="wikiViewerCtrl.setAriaLabelledbyForSectionContent($event)" tabindex="-1"><div>API說明文件→[https://docs.google.com/document/d/1FP5DEkuugnJbzFYdzHtbNEvQBegOWF8l4qW4t-K7bWQ/edit?usp=sharing](https://docs.google.com/document/d/1FP5DEkuugnJbzFYdzHtbNEvQBegOWF8l4qW4t-K7bWQ/edit?usp=sharing "https://docs.google.com/document/d/1fp5dekuugnjbzfydzhtbnevqbegowf8l4qw4t-k7bwq/edit?usp=sharing")</div><div> </div><div>資料庫TableSchema→[https://docs.google.com/spreadsheets/d/19hRXx1eAKaPUbhU\_mJciXVsRmfy8aw-cgnLezzK4\_lo/edit?usp=sharing](https://docs.google.com/spreadsheets/d/19hRXx1eAKaPUbhU_mJciXVsRmfy8aw-cgnLezzK4_lo/edit?usp=sharing "https://docs.google.com/spreadsheets/d/19hrxx1eakapubhu_mjcixvsrmfy8aw-cgnlezzk4_lo/edit?usp=sharing")</div><div> </div><div>轉存表格化PDF檔案注意事項→[https://docs.google.com/document/d/1H0tvUj1jMqMQhSw5HRKX9ZkQ9DOezGYmQ1zl6S1d5G0/edit?usp=sharing](https://docs.google.com/document/d/1H0tvUj1jMqMQhSw5HRKX9ZkQ9DOezGYmQ1zl6S1d5G0/edit?usp=sharing "https://docs.google.com/document/d/1h0tvuj1jmqmqhsw5hrkx9zkq9doezgymq1zl6s1d5g0/edit?usp=sharing")</div></div></div><div class="acc-hidden-element"><span aria-label="按 Enter 鍵即可編輯區段內容。" id="bkmrk-"></span><span aria-label="按 Enter 鍵即可編輯區段標題。" id="bkmrk--0"></span></div></div></div></div></div><div class="post-section" data-tid="canvas-post-section-5"><div class="add-section"><div class="add-section-button"></div></div></div></div></div></div></div>

# 容器指令(docker)

# docker指令

## 容器重新部屬:(因為設定了dockerFile)

1. 把目前掛載全部stop並移除掛載 docker-compose down
2. 重新打包映像檔並直接掛載 docker-compose up --build -d
3. 刪除none-images(不必要的映像檔) docker rmi $(docker images -f "dangling=true" -q)

## 其他docker指令

1. 目前docker掛載的映像檔 掛載狀態 docker-compose ps
2. 把目前掛載全部stop並移除掛載 docker-compose down
3. 目前有的映像檔資訊 docker images
4. 從上方指令列出的資訊，找出ID並刪除，backend會有2個，一個是build一個是發行 docker rmi 映像檔ID
5. cd到專案目錄 cd backend
6. build映像檔，picking/backend是指定名稱v1是版號，會抓取目錄底下的Dockerfile執行 docker build -t picking/backend:v1 . docker build -t picking/member:v1 . docker build -t picking/admin:v1 .
7. 移動到上層目錄 cd ..
8. 目前docker有的映像檔，掛載並啟動 docker-compose up -d
9. 目前docker掛載的映像檔，確認掛載狀態 docker-compose ps

## 查看後端log值

- docker logs backend\_v1
- docker logs member\_v1

# 挑工專案目錄

- \[picking/member\]-前站
- \[picking/admin\]-後站
- \[picking/backend\]-後端API

# 技術討論紀錄

\[2023.01.04 C# API 筆記\] 使用DateTime.ToShortDateString()→會轉出"2023/01/01"，但是反斜線會導致瀏覽器在接收時，轉換成"01/01/2023"，導致前端日期欄位設定時無法接收 故須使用強制指定格式方式DateTime.ToString("yyyy-MM-dd")，使用-符號

\[2023.01.12-技術討論 紀錄\]

1. PDF欄位核取框的命名規則改為"-"做字串後面參數值的拆分
2. PDF檔案製作細節再做成文件
3. 對於日期的顯示，目前先按挖空整行，由程式塞值"yyyy年MM月dd日"。之後政府表單若日期為表尾需拆3欄時再另行做共用function
4. 重新對需求單內的挑選清單欄位作定義，改為正式與歷史。
5. 移工履歷狀態值，在移工履歷管理內，僅有開放與隱藏，讓海外部人員操作，其他狀態皆由需求單做操作修改。
6. 呈上移工履歷管理內，履歷非\[開放、隱藏\]，不得在該介面直接修改，需到需求單管理內做推關或退回。
7. 系統流程圖修改，判斷節點不應使用否定肯定句、將目前的狀態定義修改上去。
8. 挑工系統進度會議PPT，前部分由致泰說明、後部分展示由佩芸說明。
9. API部分，由致泰先將需要的API名稱列出，再由力偉跟佩芸認領開發。
10. 評工表欄位新增"hope\_other\_content"，API開發與前站修改。 11.判斷業務為利豐或萬通國際須詢問apple。
11. co\_s有資料新增，需重新倒入。co\_g co\_d co\_o co\_s需列入排程更新中

---

\[2022.12.26-技術討論 紀錄\]

- MySQL 8.0 以上資料庫編碼 排序字符集

- utf8mb4\_unicode\_ci 和 utf8mb4\_general\_ci

1. 準確性 utf8mb4\_unicode\_ci 是基於標準的 Unicode 來排序和比較，能夠在各種語言之間精確排序 utf8mb4\_general\_ci 沒有實現 Unicode 排序規則，在遇到某些特殊語言或者字符集，排序結果可能不一致。 但是絕大多數情況下，這些特殊字符的順序並不需要那麼精確。
2. 性能 utf8mb4\_general\_ci 在比較和排序的時候更快 utf8mb4\_unicode\_ci 在特殊情況下，Unicode 排序規則為了能夠處理特殊字符的情況，實現了略微複雜的排序算法。 但是在絕大多數情況下，不會發生此類複雜比較。相比選擇哪一種 collation，使用者更應該關心字符集與排序規則在 db 裡需要統一。
3. utf8mb4\_0900\_ai\_ci 推薦用 utf8mb4\_unicode\_ci，但是用 utf8mb4\_general\_ci 也沒啥問題。

- MySQL 8.0 默認的是 utf8mb4\_0900\_ai\_ci，屬於 utf8mb4\_unicode\_ci 中的一種，具體含義如下：

uft8mb4 表示用 UTF-8 編碼方案，每個字符最多佔 4 個字節。 0900 指的是 Unicode 校對算法版本。 （Unicode 歸類算法是用於比較符合 Unicode 標準要求的兩個 Unicode 字符串的方法）。 ai 指的是口音不敏感。也就是說，排序時 e，è，é，ê 和 ë 之間沒有區別。 ci 表示不區分大小寫。也就是說，排序時 p 和 P 之間沒有區別。 utf8mb4 已成為默認字符集，在 MySQL 8.0.1 及更高版本中將 utf8mb4\_0900\_ai\_ci 作為默認排序規則。以前，utf8mb4\_general\_ci 是默認排序規則。由於 utf8mb4\_0900\_ai\_ci 排序規則現在是默認排序規則，因此默認情況下新表格可以存儲基本多語言平面之外的字符。現在可以默認存儲表情符號。如果需要重音靈敏度和區分大小寫，則可以使用 utf8mb4\_0900\_as\_cs 代替。

# 挑工系統優化-旅宿挑工

<div id="bkmrk-%23%23%23-%E5%84%AA%E5%8C%96%E7%B3%BB%E7%B5%B1%E4%B8%BB%E8%A6%81%E4%BF%AE%E6%94%B9%E7%B3%BB%E7%B5%B1%E5%88%86%E9%A1%9E-%5B%E6%95%B4%E5%90%88"><div>  
</div><div><div>系統優化目標</div><div>* 建立整合帳號管理平台進行帳號管理與認證。</div><div>* 可進行一對多挑工，並且可設定多個正取與備取。</div><div>* 後台管理- 新增客戶資料管理功能(新增、修改、刪除與設定挑選工人數)</div><div>* 可進行挑選學生移工或社福移工。</div><div>* 現階段評估由業務人員至旅宿業者登入業務帳號進行協助挑工。</div><div>* 開發旅宿業者專有前端挑工Web App。</div>  
<div>\## 資料表擴增欄位</div><div>* 因應旅宿業者挑工需求，進行資料表欄位新增與優化，以符合未來的設計。</div><div>* 預計新增客戶資料表、客戶類型資料表、使用者資料資料表。</div><div>* 針對帳號整合平台新增資料庫與相關資料表。</div><div>  
</div></div><div>\## 優化系統主要修改系統分類</div>  
<div>[整合帳號平台](新增)- 新開發系統平台，可進行帳號管理與系統登入認證使用。</div><div> * 自動同步HRM2 員工與帳號狀態</div><div> * 管理使用者所負責的系統清單。登入時經由此欄位進行系統認證。</div><div> * 使用者基本資料管理、系統使用者狀態(使用中 or 停用)</div><div>* 每一個使用者可使用的系統各自有自己的密碼。</div>  
<div>[旅宿業務挑工](新增)- 新開發一套前台Web App，提供給業務到旅宿業者端進行協助挑工。</div><div> * 顯示學生移工頁面，可參照原業務挑工頁面。</div><div> * 挑工與清單管理，可進行一對多挑工，並且管理多個挑選移工清單。挑工時，可設定正取或備取。</div><div> * 送單與進度管理，針對以挑選移工進行管理，並且完成後，進行確認送單作業。 此時挑工狀態會轉為[申請中]。</div>  
<div>[後台管理平台]</div><div> * 新增旅宿客戶管理，可新增旅宿業者相關資料，並綁定業務人員。</div><div> * 新增使用者帳號管理，預計規劃帶入HRM2資料進行新增。</div><div> * 移工登錄與管理新增移工身分欄位: 學生移工</div><div> * 挑工需求作業，新增旅宿業者挑工分類、與客戶角色。</div><div> * 網站角色管理功能修改角色功能並整合使用者帳號管理。</div><div> * 因應未來IFOMS與SFOMS 系統轉移到聘軒，進行帳號與角色對應調整(規劃下一個階段)。</div>  
<div>[後端API服務]</div><div> * 調整同步SFOMS 資料庫的相關資料表，轉由開發API或讀取聘軒匯出的Excel進行同步更新。</div><div> * 新增旅宿業務挑工相關API</div><div> * 新增後台管理-旅宿客戶管理API</div><div> * 新增後台管理-使用者帳號管理API</div><div> * 調整移工履歷管理API</div><div> * 調整使用者角色管理API</div>  
  
<div>\## 挑工系統優化各階段排程</div>  
<div>[階段1] 評估與規劃階段(包含相關人員分配) [5/21~]</div><div> 1.1 系統優化討論議題</div><div> * 依照目前需求，可需要進行相關討論議題如下:</div><div> 1. 新旅宿業者挑工流程與規則。</div><div> 2. 萬通人力帳號建立來源與權限管理 =&gt; 導入整合帳號平台</div><div> 3. 旅社業者資料建立流程與資料內容</div>  
<div> 1.2 確認系統使用者角色</div><div> 旅宿業者挑工: 業務人員</div><div> 旅宿挑工需求單管理員: 海外部人員</div><div> 旅宿挑工客戶資料管理: 海外部人員</div><div> 外籍工讀生引進管理: 海外部人員</div><div> 系統帳號管理: 資訊部人員</div><div> 系統角色與權限管理: 資訊部人員</div><div> </div><div> 1.3 開發人員分配 </div><div> 旅宿挑工前台Web App : 善筠</div><div> 挑工系統後台管理修改: 致泰</div><div> 挑工系統後端API服務開發: 雅文</div><div> 整合帳號管理平台: 致泰</div>  
<div>[階段2] 系統架構調整與旅宿挑工頁面設計 [6/7~]</div><div>[階段3] 功能與流程實作開發(可能需要定期討論) [7月~]</div><div>[階段4] 功能展示與測試 [預計9月底~]</div></div>

# 挑工系統優化-資料表

<p class="callout info">industry\_student</p>

> #### 學生履歷
> 
> <table border="1" style="border-collapse: collapse; width: 100%; height: 920.282px;"><colgroup><col style="width: 24.934%;"></col><col style="width: 24.934%;"></col><col style="width: 24.934%;"></col><col style="width: 24.934%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 20.7812px;"><td style="height: 20.7812px;">id</td><td style="height: 20.7812px;">int</td><td style="height: 20.7812px;">PK</td><td style="height: 20.7812px;">AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">no</td><td style="height: 29.7969px;">varchar(30)</td><td style="height: 29.7969px;">仲介學生編號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">ename</td><td style="height: 29.7969px;">varchar(50)</td><td style="height: 29.7969px;">學生姓名</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">nation</td><td style="height: 29.7969px;">varchar(2)</td><td style="height: 29.7969px;">國籍編號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">birthday</td><td style="height: 29.7969px;">date</td><td style="height: 29.7969px;">出生日期</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">education</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">教育程度</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">marry</td><td style="height: 29.7969px;">tinyint</td><td style="height: 29.7969px;">婚姻狀況</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">oagency</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">國外仲介</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">source\_from</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">資料來源</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">resume\_status</td><td style="height: 29.7969px;">varchar(12)</td><td style="height: 29.7969px;">履歷狀態</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">height</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">身高</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">weight</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">體重</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">passport</td><td style="height: 29.7969px;">tinyint</td><td style="height: 29.7969px;">護照狀態</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">ischool\_date</td><td style="height: 29.7969px;">date</td><td style="height: 29.7969px;">受訓日期</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">oschool\_date</td><td style="height: 29.7969px;">date</td><td style="height: 29.7969px;">結訓日期</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">resume\_start</td><td style="height: 29.7969px;">date</td><td style="height: 29.7969px;">履歷開放日</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">resume\_end</td><td style="height: 29.7969px;">date</td><td style="height: 29.7969px;">履歷關閉日</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">file1\_type</td><td style="height: 29.7969px;">varchar(40)</td><td style="height: 29.7969px;">檔案一格式</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">file2\_type</td><td style="height: 29.7969px;">varchar(40)</td><td style="height: 29.7969px;">檔案二格式</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">abroad\_fee</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">國外辦件費</td><td style="height: 29.7969px;">DEFAULT '0'</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">come\_tw</td><td style="height: 29.7969px;">tinyint</td><td style="height: 29.7969px;">來台經驗</td><td style="height: 29.7969px;">DEFAULT '0'</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">work\_id\_state</td><td style="height: 29.7969px;">tinyint</td><td style="height: 29.7969px;">ID狀態</td><td style="height: 29.7969px;">DEFAULT '0'</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">video\_url</td><td style="height: 29.7969px;">varchar(200)</td><td style="height: 29.7969px;">影片連結</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">最近異動時間</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">異動人</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">異動人帳號</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">建立時間</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人帳號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">Iagency</td><td style="height: 29.7969px;">varchar(12)</td><td style="height: 29.7969px;">\[X\]國內仲介</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 : </span>
> 
> <span style="color: rgb(53, 152, 219);">updated\_time =&gt; modified\_time</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by =&gt; modified\_by</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by\_no =&gt; modified\_by\_no</span>

<p class="callout info">industry\_require</p>

> #### 產學需求單
> 
> <table border="1" style="border-collapse: collapse; width: 100%; height: 499.313px;"><colgroup><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">id</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">PK</td><td style="height: 57.7812px;">AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">需求單號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">customer\_id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">接單申請客戶ID</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 63.3906px;"><td style="height: 63.3906px;">process\_status</td><td style="height: 63.3906px;">tinyint</td><td style="height: 63.3906px;">需求單狀態0:編輯中1:申請中2:媒合中3:已合意4:結案5:中止</td><td style="height: 63.3906px;">NOT NULL</td></tr><tr style="height: 46.5938px;"><td style="height: 46.5938px;">apply\_role</td><td style="height: 46.5938px;">varchar(10)</td><td style="height: 46.5938px;">哪個角色提出申請sales:業務</td><td style="height: 46.5938px;">NOT NULL</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">is\_upload\_evaluate</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">是否已上傳回簽評工表</td><td style="height: 57.7812px;">NOT NULL
> 
> DEFAULT '0'
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">負責業務帳號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_name</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">負責業務</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">資料建立時間</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">資料最後更新時間</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">修改人</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">修改人帳號</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">需要created\_by、created\_by\_no</span>  
> <span style="color: rgb(53, 152, 219);">updated\_time =&gt; modified\_time</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by =&gt; modified\_by</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by\_no =&gt; modified\_by\_no</span>

<p class="callout info">industry\_student\_status</p>

> #### 挑工履歷狀態異動
> 
> <table border="1" style="border-collapse: collapse; width: 100%;"><colgroup><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr><td>id</td><td>int</td><td>PK</td><td>AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr><td>student\_id</td><td>int</td><td>履歷ID</td><td>NOT NULL</td></tr><tr><td>resume\_status</td><td>varchar(12)</td><td>履歷狀態 Hide:隱藏 Open:開放 Chose:中選 Match:合意 Lab\_in:已入境 Something:退出 Leave:合意後退出</td><td>NOT NULL</td></tr><tr><td>result</td><td>varchar(255)</td><td>修改原因</td><td>DEFAULT NULL</td></tr><tr><td>updated\_time</td><td>datetime</td><td>更新時間</td><td>NOT NULL</td></tr><tr><td>updated\_by</td><td>varchar(20)</td><td>更新人</td><td>NOT NULL</td></tr><tr><td>updated\_by\_no</td><td>varchar(20)</td><td>更新人帳號</td><td>NOT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">updated 改為 created ，沒有 updated</span>  
> <span style="color: rgb(53, 152, 219);">=&gt;created\_by、created\_by\_no、created\_time</span>

<p class="callout info">industry\_require\_student</p>

> #### 學生需求單-工人清單
> 
> <table border="1" style="border-collapse: collapse; width: 100%;"><colgroup><col style="width: 24.967%;"></col><col style="width: 15.2044%;"></col><col style="width: 34.7295%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr><td>id</td><td>int</td><td>PK</td><td>AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr><td>ir\_id</td><td>int</td><td>學生需求單ID \[industry\_require\]</td><td>NOT NULL</td></tr><tr><td>is\_id</td><td>int</td><td>學生履歷ID\[industry\_student\]</td><td>NOT NULL</td></tr><tr><td>pick\_status</td><td>tinyint</td><td>挑選狀態\[0挑選1取消\]</td><td>NOT NULL</td></tr><tr><td>choose\_type</td><td>int</td><td>挑選正取或備取\[0正取1備取\]</td><td>NOT NULL</td></tr><tr><td>choose\_index</td><td>int</td><td>挑選志願序\[從1開始\]</td><td>NOT NULL</td></tr><tr><td>evaluate\_file</td><td>varchar(50)</td><td>評工表檔案名稱</td><td>DEFAULT NULL</td></tr><tr><td>created\_time</td><td>datetime</td><td>資料建立時間</td><td>NOT NULL</td></tr><tr><td>updated\_time</td><td>datetime</td><td>資料最後更新時間</td><td>DEFAULT NULL</td></tr><tr><td>updated\_by</td><td>varchar(20)</td><td>修改人</td><td>DEFAULT NULL</td></tr><tr><td>updated\_by\_no</td><td>varchar(20)</td><td>修改人帳號</td><td>DEFAULT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">created 改為 updated ，沒有 created</span>  
> <span style="color: rgb(53, 152, 219);">created\_time 刪除</span>

<p class="callout info">customer (暫時用)</p>

> #### 客戶資料表(暫時用)
> 
> <table border="1" style="border-collapse: collapse; width: 100%; height: 482.344px;"><colgroup><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">PK</td><td style="height: 29.7969px;">AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">cus\_name</td><td style="height: 29.7969px;">varchar(150)</td><td style="height: 29.7969px;">客戶名稱</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">cus\_no</td><td style="height: 29.7969px;">varchar(15)</td><td style="height: 29.7969px;">客戶編號</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">contact\_name</td><td style="height: 29.7969px;">varchar(50)</td><td style="height: 29.7969px;">聯絡人</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">tel</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">電話</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">address</td><td style="height: 29.7969px;">varchar(200)</td><td style="height: 29.7969px;">地址</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">負責業務ID</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_name</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">負責業務</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">verify\_status</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">審核狀態\[0:待審核1:審核通過2:審核失敗\]</td><td style="height: 29.7969px;">NOT NULL
> 
> DEFAULT '0'
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">最近異動時間</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">異動人</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">異動人帳號</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">建立時間</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人帳號</td><td style="height: 29.7969px;">NOT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">updated\_time =&gt; modified\_time</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by =&gt; modified\_by</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by\_no =&gt; modified\_by\_no</span>

<p class="callout info">industry\_require\_history</p>

> #### 產學需求單-進度歷程記錄
> 
> <table border="1" style="border-collapse: collapse; width: 100%; height: 348.344px;"><colgroup><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">id</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">PK</td><td style="height: 57.7812px;">AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr style="height: 46.5938px;"><td style="height: 46.5938px;">ir\_id</td><td style="height: 46.5938px;">int</td><td style="height: 46.5938px;">學生需求單ID \[industry\_require\]</td><td style="height: 46.5938px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">process\_status</td><td style="height: 29.7969px;">tinyint</td><td style="height: 29.7969px;">需求單狀態 0:編輯中 1:申請中 2:處理中 3:結案 4:中止</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">result</td><td style="height: 29.7969px;">varchar(255)</td><td style="height: 29.7969px;">修改原因</td><td style="height: 29.7969px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">更新時間</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">修改人</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">修改人帳號</td><td style="height: 29.7969px;">NOT NULL</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">updated 改為 created ，沒有 updated</span>  
> <span style="color: rgb(53, 152, 219);">=&gt;created\_by、created\_by\_no、created\_time</span>

<p class="callout info">industry\_application</p>

> #### 產學挑工申請單
> 
> <table border="1" style="border-collapse: collapse; width: 100%; height: 629.516px;"><colgroup><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col><col style="width: 24.967%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位
> 
> </td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">id</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">PK</td><td style="height: 57.7812px;">AUTO\_INCREMENT
> 
> NOT NULL
> 
> </td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">申請單單號</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">name</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">申請人</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">tel</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">連絡電話</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">email</td><td style="height: 29.7969px;">varchar(255)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">信箱</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">city\_id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">縣市ID</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">region\_id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">地區ID</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">need\_nat</td><td style="height: 29.7969px;">varchar(10)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">需求國籍</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">where\_know</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">從哪裡得知</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">apply\_use</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">申請項目</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">fav\_lab\_num</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">喜愛的工人數量</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">file\_num</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">證明文件數量</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">created\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">資料建立時間</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">修改時間</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">修改人</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">updated\_by\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">修改人帳號</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">verify\_status</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">審核狀態</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">verify\_reason</td><td style="height: 29.7969px;">varchar(255)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">審核原因</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">指派業務人員帳號</td></tr></tbody></table>
> 
> <span style="color: rgb(53, 152, 219);">\[2024-08-08\] 資料欄位定義 :</span>
> 
> <span style="color: rgb(53, 152, 219);">外部使用者申請，不需要 created\_by，若需要 created\_by 為 sys</span>  
> <span style="color: rgb(53, 152, 219);">updated\_time =&gt; modified\_time</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by =&gt; modified\_by</span>  
> <span style="color: rgb(53, 152, 219);">updated\_by\_no =&gt; modified\_by\_no</span>

# 挑工系統優化-資料表 CREATE TABLE 指令

> #### == 學生履歷 ==
> 
> CREATE TABLE industry\_student (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',  
>  no varchar(30) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '仲介學生編號',  
>  ename varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '學生姓名',  
>  nation varchar(2) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '國籍編號',  
>  birthday date NOT NULL COMMENT '出生日期',  
>  education int NOT NULL COMMENT '教育程度',  
>  marry tinyint NOT NULL COMMENT '婚姻狀況',  
>  oagency varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '國外仲介',  
>  source\_from int NOT NULL COMMENT '資料來源',  
>  resume\_status varchar(12) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '履歷狀態',  
>  height int NOT NULL COMMENT '身高',  
>  weight int NOT NULL COMMENT '體重',  
>  passport tinyint(1) NOT NULL COMMENT '護照狀態',  
>  ischool\_date date DEFAULT NULL COMMENT '受訓日期',  
>  oschool\_date date DEFAULT NULL COMMENT '結訓日期',  
>  resume\_start date DEFAULT NULL COMMENT '履歷開放日',  
>  resume\_end date DEFAULT NULL COMMENT '履歷關閉日',  
>  file1\_type varchar(40) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '檔案一格式',  
>  file2\_type varchar(40) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '檔案二格式',  
>  abroad\_fee int DEFAULT '0' COMMENT '國外辦件費',  
>  come\_tw tinyint(1) DEFAULT '0' COMMENT '來台經驗',  
>  work\_id\_state tinyint(1) DEFAULT '0' COMMENT 'ID狀態',  
>  video\_url varchar(200) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '影片連結',  
>  updated\_time datetime DEFAULT NULL COMMENT '最近異動時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '異動人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '異動人帳號',  
>  created\_time datetime NOT NULL COMMENT '建立時間',  
>  created\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '建立人',  
>  created\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '建立人帳號',  
>  Iagency varchar(12) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '\[X\]國內仲介',  
>  PRIMARY KEY (id)  
> ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='挑工履歷-工人資料' ROW\_FORMAT=DYNAMIC;

> #### == 產學需求單 ==
> 
> CREATE TABLE industry\_require (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',  
>  no varchar(20) NOT NULL COMMENT '需求單號',  
>  customer\_id int NOT NULL COMMENT '接單申請客戶ID',  
>  process\_status tinyint NOT NULL COMMENT '需求單狀態0:編輯中1:申請中2:媒合中3:已合意4:結案5:中止',  
>  apply\_role varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '哪個角色提出申請sales:業務',  
>  is\_upload\_evaluate int NOT NULL DEFAULT '0' COMMENT '是否已上傳回簽評工表',  
>  sales\_user\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '負責業務帳號',  
>  sales\_user\_name varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '負責業務',  
>  created\_time datetime NOT NULL COMMENT '資料建立時間',  
>  updated\_time datetime DEFAULT NULL COMMENT '資料最後更新時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人帳號',  
>  PRIMARY KEY (id)  
> ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='挑工需求單';

> #### == 挑工履歷狀態異動 ==
> 
> CREATE TABLE industry\_student\_status (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',  
>  student\_id int NOT NULL COMMENT '履歷ID',  
>  resume\_status varchar(12) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '履歷狀態 Hide:隱藏 Open:開放 Chose:中選 Match:合意 Lab\_in:已入境 Something:退出 Leave:合意後退出',  
>  result varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改原因',  
>  updated\_time datetime NOT NULL COMMENT '更新時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '更新人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '更新人帳號',  
>  PRIMARY KEY (id)  
> )ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='挑工履歷狀態異動' ;

> #### == 學生需求單-工人清單 == 
> 
> CREATE TABLE industry\_require\_student (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',   
>  ir\_id int NOT NULL COMMENT '學生需求單ID \[industry\_require\]',  
>  is\_id int NOT NULL COMMENT '學生履歷ID\[industry\_student\]',  
>  pick\_status tinyint NOT NULL COMMENT '挑選狀態\[0挑選1取消\]',  
>  choose\_type int NOT NULL COMMENT '挑選正取或備取\[0正取1備取\]',  
>  choose\_index int NOT NULL COMMENT '挑選志願序\[從1開始\]',  
>  evaluate\_file varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '評工表檔案名稱',  
>  created\_time datetime NOT NULL COMMENT '資料建立時間',  
>  updated\_time datetime DEFAULT NULL COMMENT '資料最後更新時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人帳號',  
>  PRIMARY KEY (id)  
> )ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='學生需求單-工人清單' ;

> #### == 客戶資料表 (暫時用) ==
> 
> CREATE TABLE customer (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',   
>  cus\_name varchar(150) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '客戶名稱',  
>  cus\_no varchar(15) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '客戶編號',  
>  contact\_name varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '聯絡人',  
>  tel varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '電話',  
>  address varchar(200) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '地址',  
>  sales\_user\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '負責業務ID',  
>  sales\_user\_name varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '負責業務',  
>  verify\_status int DEFAULT 0 COMMENT '審核狀態\[0:待審核1:審核通過2:審核失敗\]',  
>  updated\_time datetime DEFAULT NULL COMMENT '最近異動時間'  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '異動人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '異動人帳號',  
>  created\_time datetime NOT NULL COMMENT '建立時間',  
>  created\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '建立人',  
>  created\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '建立人帳號',  
>  PRIMARY KEY (id)  
> ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='客戶資料表' ROW\_FORMAT=DYNAMIC;

> #### == 產學需求單-進度歷程記錄==
> 
> CREATE TABLE industry\_require\_history (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',   
>  ir\_id int NOT NULL COMMENT '學生需求單ID \[industry\_require\]',   
>  process\_status tinyint NOT NULL COMMENT '需求單狀態 0:編輯中 1:申請中 2:處理中 3:結案 4:中止',   
>  result varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改原因',  
>  updated\_time datetime NOT NULL COMMENT '更新時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '修改人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '修改人帳號',  
>  PRIMARY KEY (id)  
> )ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='產學需求單-進度歷程記錄' ;

> #### == 產學挑工申請單 ==
> 
> CREATE TABLE industry\_application (  
>  id int AUTO\_INCREMENT NOT NULL COMMENT 'ID值',   
>  no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '申請單單號',  
>  name varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '申請人',  
>  tel varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '連絡電話',  
>  email varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci NOT NULL COMMENT '信箱',  
>  city\_id int NOT NULL COMMENT '縣市ID',  
>  region\_id int NOT NULL COMMENT '地區ID',  
>  need\_nat varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '需求國籍',  
>  where\_know varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '從哪裡得知',  
>  apply\_use varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '申請項目',  
>  fav\_lab\_num int NOT NULL COMMENT '喜愛的工人數量',  
>  file\_num int NOT NULL COMMENT '證明文件數量',  
>  created\_time datetime NOT NULL COMMENT '資料建立時間',  
>  updated\_time datetime DEFAULT NULL COMMENT '修改時間',  
>  updated\_by varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人',  
>  updated\_by\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '修改人帳號',  
>  verify\_status int NOT NULL DEFAULT 0 COMMENT '審核狀態',  
>  verify\_reason varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '審核原因',  
>  sales\_user\_no varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci DEFAULT NULL COMMENT '指派業務人員帳號',  
>  PRIMARY KEY (id)  
> )ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4\_0900\_ai\_ci COMMENT='產學挑工申請單' ;

# 挑工系統優化-後端專案資料夾Controllers內層說明

\[admin\]-&gt;後站API呼叫

1. \[acount\]-&gt;使用者/帳號查詢
2. \[agency\]-&gt;國內外供應商
3. \[customer\]-&gt;客戶
4. <span style="color: rgb(224, 62, 45);">\[industry\]-&gt;學生履歷/學生挑工作業/引進作業 (旅宿挑工)</span>
5. \[picker\]-&gt;移工履歷/挑工作業/引進作業
6. \[reports\]-&gt;表單文件
7. \[websystem\]-&gt;系統選單/角色設計/使用者角色對應

\[member\]-&gt;前站API呼叫

<span style="color: rgb(224, 62, 45);">\[industry\]-&gt;前站API呼叫 (旅宿挑工)</span>

\[common\]-&gt;公共資料/無敏感性資料 API呼叫 ex:地區/教育程度

# 挑工系統優化-前台(業務登入)UI與API關係圖

<img width="2019" height="1127" alt="image" src="https://github.com/user-attachments/assets/41a6d8fd-c034-4c66-912d-d7e511d0074f" />

#### UI 初步構想


<img width="2197" height="1579" alt="image" src="https://github.com/user-attachments/assets/d75c5596-c321-4ad6-a6f7-e5b30e42837a" />


#### 評工表按鈕、挑選清單按鈕UI

<img width="1412" height="532" alt="image" src="https://github.com/user-attachments/assets/87cd6e1a-3e9b-4ce0-80ca-14bbd4ae8321" />


# 挑工系統優化-技術討論紀錄



# 挑工流程優化-旅宿挑工API

#前台API#後台API

# API規範說明

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%91%BC%E5%8F%AB%E8%88%87%E5%9B%9E%E5%82%B3-%E8%A1%8C%E7%82%BA-%E6%A0%BC%E5%BC%8F-%E6%8F%90%E4%BA%A4%E5%8F%83%E6%95%B8%E8%AA%AA" style="border-collapse: collapse; border: none; width: 814px; height: 844.766px;" width="717"><tbody><tr style="height: 37.7031px;"><td colspan="4" style="width: 765px; border: 1pt solid black; padding: 5pt; height: 37.7031px;" valign="top" width="717"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API呼叫與回傳</span>

</td></tr><tr style="height: 33.3125px;"><td style="width: 191.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 33.3125px;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">行為</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 33.3125px;" valign="top" width="82"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">格式</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 33.3125px;" valign="top" width="290"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">提交參數說明</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 33.3125px;" valign="top" width="230"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">範例</span>

</td></tr><tr style="height: 193.438px;"><td style="width: 191.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 193.438px;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫前後站API</span>

(POST)

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 193.438px;" valign="top" width="82">form

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 193.438px;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">前端使用form提交參數</span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">參數規則:為資料庫欄位名→依資料庫命名法(全小寫),用底線分隔</span>

<span style="font-size: 12.0pt; line-height: 115%;"> </span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API命名規則:首單字，動詞全小寫，後面單字首字母大寫，ex:getLaborList</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 193.438px;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">參數範例:first\_code</span>

</td></tr><tr style="height: 81.4844px;"><td style="width: 191.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 81.4844px;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫前後站登入API</span>

(POST)

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.4844px;" valign="top" width="82">JSONObj

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.4844px;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">針對登入驗證，使用JSONObj，因為若使用套件有較好的相容性。</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 81.4844px;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr><tr style="height: 59.0938px;"><td style="width: 191.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 59.0938px;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫共用API</span>

(GET)

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 59.0938px;" valign="top" width="82"></td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 59.0938px;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料無個資或敏感性資料，全使用GET</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 59.0938px;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr><tr style="height: 439.734px;"><td style="width: 191.25px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 439.734px;" valign="top" width="115"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API回傳</span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 439.734px;" valign="top" width="82">JSONObj

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 439.734px;" valign="top" width="290"><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">htmlCode (int):200、404....</span>

<span style="font-size: 12.0pt; line-height: 115%;"> </span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">在成功呼叫API下(htmlCode-200)</span>

<span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">一律回傳此jsonObj格式</span>

<span style="font-size: 12.0pt; line-height: 115%;">{</span>

<span style="font-size: 12.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"succ":\[boolean\]</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">成功/失敗取得資料,</span>

<span style="font-size: 12.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"code": \[int\]</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結果狀態代碼,</span>

<span style="font-size: 12.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"message": \[string\]</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結果狀態訊息,</span>

<span style="font-size: 12.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"dataTime": \[datetime\]</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">呼叫api時間,</span>

<span style="font-size: 12.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">data</span>": \[jsonObj/jsonArray\]</span><span style="font-size: 12.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">回傳資料</span>

<span style="font-size: 12.0pt; line-height: 115%;">}</span>

<span style="font-size: 12.0pt; line-height: 115%;"> </span>

</td><td style="width: 191.25px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 439.734px;" valign="top" width="230"><span style="font-size: 10.0pt; line-height: 115%;">{</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"succ": true,</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"code": "0",</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"message": null,</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"dataTime": "2022-08-16T10:36:35.2024454+08:00",</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"data": \[</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"name": </span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">"基隆市"</span><span style="font-size: 10.0pt; line-height: 115%;">,</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>"autoNo": 2</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>},....</span>

<span style="font-size: 10.0pt; line-height: 115%;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 10.0pt; line-height: 115%;">}</span>

<span style="font-size: 10.0pt; line-height: 115%;"> </span>

</td></tr></tbody></table>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%9B%9E%E5%82%B3-%E5%9B%BA%E5%AE%9A%E5%8F%83%E6%95%B8%E8%AA%AA%E6%98%8E-htmlsta" style="border-collapse: collapse; border: none; width: 945px;" width="676"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes; height: 21.0pt;"><td colspan="5" style="width: 810.002px; border: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="676">## <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">API回傳-固定參數說明</span>

</td></tr><tr style="mso-yfti-irow: 1; height: 20.0pt;"><td style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 20pt;" valign="top" width="119"><span style="font-size: 10.0pt; line-height: 115%;">htmlStatus </span>

</td><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 20pt;" valign="top" width="557"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">回應資訊</span>

</td></tr><tr style="mso-yfti-irow: 2; height: 21.0pt;"><td rowspan="5" style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119">200

</td><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="color: white;">Response body</span>

</td></tr><tr style="mso-yfti-irow: 3; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="78"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">succ</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="54"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">code</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">message</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">data</span>

</td></tr><tr style="mso-yfti-irow: 4; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">true

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">0

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">null

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">該API須回傳的資料(jsonObj/jsonArray)</span>

</td></tr><tr style="mso-yfti-irow: 5; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"></td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"></td></tr><tr style="mso-yfti-irow: 6; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">2

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">各api自定的錯誤訊息(可直接顯示訊息給使用者看的)</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225">null

</td></tr><tr style="mso-yfti-irow: 7; height: 21.0pt;"><td rowspan="6" style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119">401

</td><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">在ActionFilter處理，因為需要有2種Token驗證方式</span>

</td></tr><tr style="mso-yfti-irow: 8; height: 21.0pt;"><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="color: white;">Response body</span>

</td></tr><tr style="mso-yfti-irow: 9; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="78"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">succ</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="54"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">code</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">message</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">data</span>

</td></tr><tr style="mso-yfti-irow: 10; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">1

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需要驗證。</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"></td></tr><tr style="mso-yfti-irow: 11; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">2

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span lang="EN-US" style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Token </span><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">逾期或失效。</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span lang="EN-US" style="mso-ansi-language: EN-US;"> </span>

</td></tr><tr style="mso-yfti-irow: 12; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">3

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">你擁有的角色無權限拜訪。</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"></td></tr><tr style="mso-yfti-irow: 13; height: 21.0pt;"><td rowspan="3" style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119">400

</td><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="color: white;">Response body</span><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white; background: #A31515;">(尚未設計統一回覆格式)</span>

</td></tr><tr style="mso-yfti-irow: 14; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="78"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">succ</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="54"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">code</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">message</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">data</span>

</td></tr><tr style="mso-yfti-irow: 15; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 16; height: 21.0pt;"><td rowspan="9" style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119">500

</td><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">在Exception Middleware中統一處理 try….catch….</span>

</td></tr><tr style="mso-yfti-irow: 17; height: 21.0pt;"><td colspan="4" style="width: 648.014px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 21pt;" valign="top" width="557"><span style="color: white;">Response body</span>

</td></tr><tr style="mso-yfti-irow: 18; height: 54.7pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 54.7pt;" valign="top" width="78"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">succ</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 54.7pt;" valign="top" width="54"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">code</span>

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 54.7pt;" valign="top" width="200"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">message</span>

<span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white; background: #A31515;">(在除錯模式才會顯示，否則為空值避免竊取資訊)</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 54.7pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;">data</span>

</td></tr><tr style="mso-yfti-irow: 19; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">1

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">Exception.Message

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 20; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">2

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">MySqlException.Message

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 21; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">3

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">FormatException

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 22; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">4

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">FileNotFoundException

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 23; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">5

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">IndexOutOfRangeException

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 24; height: 21.0pt;"><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78">false

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">6

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200">OutOfMemoryException

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 25; height: 21.0pt;"><td style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">7

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">寫入資料庫有錯誤</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 26; mso-yfti-lastrow: yes; height: 21.0pt;"><td style="width: 161.988px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 21pt;" valign="top" width="119"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="78"></td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="54">8

</td><td style="width: 161.988px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="200"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立檔案讀寫有錯誤</span>

</td><td style="width: 162.05px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 21pt;" valign="top" width="225"><span style="font-size: 12.0pt; line-height: 115%; color: blue;"> </span>

</td></tr></tbody></table>

# 後台管理API-新增挑工學生履歷

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E6%96%B0%E5%A2%9E%E6%8C%91%E5%B7%A5%E5%A4%96%E5%8B%9E%E5%B1%A5%E6%AD%B7-post%2F" style="border-collapse: collapse; border: none; width: 826px; height: 2365.25px;" width="715"><tbody><tr style="height: 68.1406px;"><td style="width: 163px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 68.1406px;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 658px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 68.1406px;" valign="top" width="605">##### <span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">新增挑工學生履歷</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><a name="_p49tb4e1jq2t"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: rgb(224, 62, 45);">/industry/createIndustryWorkers</span>"</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="height: 1796.94px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 1796.94px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">params</span>

<span style="font-size: 12.0pt; color: blue;"> </span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 1796.94px;" valign="top" width="605"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; width: 684px;" width="587"><thead><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 140.6px; border: 1pt solid black; background: blue; padding: 5pt;" valign="top" width="131"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 83.6px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 127.6px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 129.6px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 153.6px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr></thead><tbody><tr style="mso-yfti-irow: 1;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*no</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">仲介外勞編號</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~30</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*ename</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">外勞姓名</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~20</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*nation</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍編號</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~2</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">02:菲律賓</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">03:印尼</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">05:越南</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*birthday</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">出生日期</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*education</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API-</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度】中</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">option\_no</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*marry</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">婚姻狀況</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(149, 165, 166);">0:單身</span>

<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(149, 165, 166);">1:已婚</span>

<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(149, 165, 166);">2:離婚</span>

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*oagency</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外仲介商</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~30</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【API-國外仲介】中sup\_no</span>

</td></tr><tr style="mso-yfti-irow: 8; height: 22.75pt;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 22.75pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sourceFrom</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 22.75pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int </span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 22.75pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料來源</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 22.75pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 22.75pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料表-option\_item</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:門市招募</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">2:直聘工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">3:指定工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">4:回鍋工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">5:赴海外挑工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">6:新工</span>

</td></tr><tr style="mso-yfti-irow: 9;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*resumeStatus</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~12</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Hide:隱藏</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Open:開放</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Chose:中選</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Match:合意</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Lab\_in:已入境</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Something:退出</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Leave:合意後退出</span>

</td></tr><tr style="mso-yfti-irow: 10;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*height</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 11;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*weight</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 12;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">ischoolDate</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">受訓日期</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 13;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">oschoolDate</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結訓日期</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 14;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeStart</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷開放日期</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 15;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeEnd</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷結束日期</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 16;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">passport</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">護照狀態</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:未完成</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:已完成</span>

</td></tr><tr style="mso-yfti-irow: 17;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">comeTw</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:否</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:是</span>

</td></tr><tr style="mso-yfti-irow: 18;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">workIdState</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">ID狀態</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:未完成</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:已完成</span>

</td></tr><tr style="mso-yfti-irow: 19;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">abroadFee</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int || null</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外辦件費</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 20;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">studentFiles</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">object\[\]</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">外勞檔案資料</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">物件陣列</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;">file\_title</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">必須填\[照片/履歷表\]</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">需一次送2物件</span>

</td></tr><tr style="mso-yfti-irow: 21;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">videoUrl</span>

</td><td style="width: 83.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 127.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">影片連結</span>

</td><td style="width: 129.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~200</span>

</td><td style="width: 153.6px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 22; mso-yfti-lastrow: yes; height: 22.0pt;"><td style="width: 140.6px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 22pt;" valign="top" width="131"><span style="font-size: 12.0pt; color: blue;"> </span>

</td><td colspan="4" style="width: 494.4px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 22pt;" valign="top" width="456"><span style="font-size: 12pt; color: rgb(236, 240, 241);">\[{</span>

<span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> </span><span style="color: rgb(236, 240, 241);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">file\_title</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">": "<span style="color: rgb(132, 63, 161);">string</span>,檔案名稱"\[</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">照片/履歷表</span><span style="font-size: 12pt; color: rgb(236, 240, 241);">\],</span>

<span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> </span><span style="color: rgb(236, 240, 241);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">file</span><span style="font-size: 12pt; color: rgb(236, 240, 241);">": "</span><span style="font-size: 12.0pt; color: #9900ff;">file</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">,檔案"</span>

<span style="font-size: 12pt; color: rgb(236, 240, 241);">}\]</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 98.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 98.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 98.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>:</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷id</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

</td></tr><tr style="height: 204.297px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 204.297px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 204.297px;" valign="top" width="605">


</td></tr><tr style="height: 56.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 56.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 56.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 163px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 658px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 後台管理API-挑工學生履歷清單

<span style="font-size: 14.0pt; line-height: 115%;"> </span><span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E6%8C%91%E5%B7%A5%E5%A4%96%E5%8B%9E%E5%B1%A5%E6%AD%B7%E6%B8%85%E5%96%AE-post%2F" style="border-collapse: collapse; width: 802px; height: 1961.19px; border-width: initial; border-spacing: 0px; border-style: solid;" width="749"><tbody><tr style="height: 48.625px;"><td style="width: 171.5px; border-width: initial; border-style: solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 48.625px;" valign="top" width="109"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 640.5px; border-width: initial; border-style: solid solid solid none; border-image: initial; padding: 0px; height: 48.625px;" valign="top" width="640">##### <span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑工學生履歷清單</span>

</td></tr><tr style="height: 24px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 24px;" valign="top" width="109"><a name="_z8sdrompxfh9"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="height: 24px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 24px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 24px;" valign="top" width="640"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/industry/getIndustryWorkersList</span>"</span>

</td></tr><tr style="height: 24px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 24px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="height: 714.562px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 714.562px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">params</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 714.562px;" valign="top" width="640"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">no</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生履歷編號</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">ename</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生</span>英文名</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; color: blue;"> </span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">nation</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">02:菲律賓</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">03:印尼</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">05:越南</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeDate</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷逾期時間</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷關閉日期&lt;=該參數</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeStatus</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Hide:隱藏</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Open:開放</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Chose:中選</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Match:合意</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Lab\_in:已入境</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Something:退出</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Leave:合意後退出</span>

</td></tr><tr style="mso-yfti-irow: 6; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeStart</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷開放日期</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷開放日期=該參數</span>

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeEnd</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷關閉日期</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷結束日期=該參數</span>

</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">createdTime</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期&gt;=該參數</span>

</td></tr><tr style="mso-yfti-irow: 9; mso-yfti-lastrow: yes; height: 22.0pt;"><td colspan="5" style="width: 427.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.0pt;" valign="top" width="570"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">若不以該參數為搜尋條件，請送空值或不傳送該參數。</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">清單資料全列為皆不送各參數或全部參數皆為空值，直接post。</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 402px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 402px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 402px;" valign="top" width="640"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生</span>履歷id,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生履歷</span>編號,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生</span>英文名,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國籍\[01:泰國02:菲律賓03:印尼05:越南\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,年齡,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">marry</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,婚姻狀態\[<span style="color: rgb(236, 240, 241);">0:單身1:已婚2:離婚</span></span><span style="font-size: 12.0pt;">\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">passport</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,護照狀態\[<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:未完成1:已完成</span></span><span style="font-size: 12.0pt;">\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">workIdState</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,ID狀態\[<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:未完成1:已完成</span></span><span style="font-size: 12.0pt;">\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStatus</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷狀態\[Hide:隱藏Open:開放Chose:中選Match:合意Lab\_in:已入境Something:退出Leave:合意後退出\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,來台經驗\[0無1有\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">abroadFee</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國外辦件費,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStart</span>":<span style="color: #9900ff;">date</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷開放日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeEnd</span>":<span style="color: #9900ff;">date</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷關閉日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>":<span style="color: #9900ff;">datetime</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立日期</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 655px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 655px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 655px;" valign="top" width="640">

</td></tr><tr style="height: 45px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 45px;" valign="top" width="109"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 45px;" valign="top" width="640"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="height: 24px;"><td style="width: 171.5px; border-width: initial; border-style: none solid solid; border-image: initial; background: rgb(255, 153, 0); padding: 0px; height: 24px;" valign="top" width="109"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 640.5px; border-width: initial; border-style: none solid solid none; padding: 0px; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 後台管理API-挑工學生履歷明細

<span style="font-size: 12.0pt; line-height: 115%;"> </span><span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E6%8C%91%E5%B7%A5%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7%E6%98%8E%E7%B4%B0-post%2F" style="border-collapse: collapse; width: 812px; border-spacing: 0px; height: 1697.89px;" width="746"><tbody><tr style="height: 55.8281px;"><td style="width: 143.797px; border: solid; background: rgb(255, 153, 0); padding: 0pt; height: 55.8281px;" valign="top" width="106"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 679.172px; border-width: initial; border-style: solid solid solid none; border-color: initial; border-image: initial; padding: 0pt; height: 55.8281px;" valign="top" width="640">##### <span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑工學生履歷明細</span>

</td></tr><tr style="height: 24px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 24px;" valign="top" width="106"><a name="_oyyyc2ugblpo"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="height: 24px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 24px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 24px;" valign="top" width="640"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/industry/getIndustryWorkerItem</span>"</span>

</td></tr><tr style="height: 24px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 24px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="height: 180.062px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 180.062px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">params</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 180.062px;" valign="top" width="640"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="color: #3598db;"><span style="font-size: 16px;">id</span></span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷id</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1以上整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【API-挑工外勞履歷清單】中 id</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 696px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 696px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 696px;" valign="top" width="640"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷id,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷編號,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,外勞英文名,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國籍代號\[01:泰國02:菲律賓03:印尼05:越南\],</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 12.0pt;"> "<span style="color: rgb(53, 152, 219);">birthday</span>":<span style="color: #9900ff;">date||null</span></span>,生日,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,教育程度代號\[對應API-教育程度\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">marry</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,婚姻狀態代號\[<span style="color: rgb(255, 255, 255);">0:單身1:已婚2:離婚</span></span><span style="font-size: 12.0pt;">\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">oagency</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國外仲介代號\[對應API-國外仲介\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">iagency</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國內仲介代號\[對應API-國內仲介\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sourceFrom</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,資料來源\[1:門市招募2:直聘工3:指定工4:回鍋工5:赴海外挑工6:新工\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStatus</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷狀態\[Hide:隱藏Open:開放Chose:中選Match:合意Lab\_in:已入境Something:退出Leave:合意後退出\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ischoolDate</span>":<span style="color: #9900ff;">date||null</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,受訓日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">oschoolDate</span>":<span style="color: #9900ff;">date||null</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,結訓日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStart</span>":<span style="color: #9900ff;">date||null</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷開放日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeEnd</span>":<span style="color: #9900ff;">date||null</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷關閉日期,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">passport</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,護照狀態\[<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:未完成1:已完成</span></span><span style="font-size: 12.0pt;">\],</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">file\_JPG</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,照片檔案路徑,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">file\_PDF</span>":<span style="color: #9900ff;">string</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷檔案路徑,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">height</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">無</span><span lang="EN-US" style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">有</span><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">workIdState</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,id</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">狀態</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[<span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">未完成</span><span lang="EN-US" style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">已完成</span><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">abroadFee</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外辦件費</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">videoUrl</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">自我介紹影片</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">updatedTime</span>":<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">最近異動日期</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>":<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdBy</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立人員</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdByNo</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立人帳號</span>

<span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 12.0pt;">}</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 625px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 625px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 625px;" valign="top" width="640">

</td></tr><tr style="height: 45px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 45px;" valign="top" width="106"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 45px;" valign="top" width="640"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="height: 24px;"><td style="width: 143.797px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt; height: 24px;" valign="top" width="106"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 679.172px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt; height: 24px;" valign="top" width="640"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 後台管理API-編輯挑工學生履歷

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E7%B7%A8%E8%BC%AF%E6%8C%91%E5%B7%A5%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7-post%2F" style="border-collapse: collapse; border: none; height: 2240.64px;" width="715"><tbody><tr style="height: 56.1406px;"><td style="width: 82.5pt; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 56.1406px;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 453.75pt; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 56.1406px;" valign="top" width="605">##### <span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">編輯挑工學生履歷</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><a name="_qw3sh41ldk2z"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: rgb(186, 55, 42);">/</span><span style="color: rgb(224, 62, 45);">industry</span><span style="color: red;">/updateIndustryWorker</span>"</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="height: 1642.31px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 1642.31px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">params</span>

<span style="font-size: 12.0pt; color: blue;"> </span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 1642.31px;" valign="top" width="605"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="587"><thead><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 98.25pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 55.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 88.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 90.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 108.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr></thead><tbody><tr style="mso-yfti-irow: 1;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*id</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷ID</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*no</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷編號</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~30</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*ename</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生英文姓名</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~20</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*nation</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍編號</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~2</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">02:菲律賓</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">03:印尼</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">05:越南</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*birthday</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">出生日期</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*education</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API-</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度】中</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">option\_no</span>

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*marry</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">婚姻狀況</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">0:單身</span>

<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">1:已婚</span>

<span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">2:離婚</span>

</td></tr><tr style="mso-yfti-irow: 8;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*oagency</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外仲介商</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~30</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【API-國外仲介】中sup\_no</span>

</td></tr><tr style="mso-yfti-irow: 9; height: 22.75pt;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.75pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*sourceFrom</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.75pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int </span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.75pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料來源</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.75pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 22.75pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料表-option\_item</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:門市招募</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">2:直聘工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">3:指定工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">4:回鍋工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">5:赴海外挑工</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">6:新工</span>

</td></tr><tr style="mso-yfti-irow: 10;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*height</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 11;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*weight</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 12;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">ischoolDate</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">受訓日期</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">送空值或未送該參數將清除該日期</span>

</td></tr><tr style="mso-yfti-irow: 13;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">oschoolDate</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結訓日期</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">送空值或未送該參數將清除該日期</span>

</td></tr><tr style="mso-yfti-irow: 14;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeStart</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷開放日期</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">送空值或未送該參數將清除該日期</span>

</td></tr><tr style="mso-yfti-irow: 15;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">resumeEnd</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">date || null</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷結束日期</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">日期格式的字串</span>

<span style="font-size: 12.0pt;">"2022-01-01"</span>

<span style="font-size: 12.0pt;">"2022/01/01"</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">送空值或未送該參數將清除該日期</span>

</td></tr><tr style="mso-yfti-irow: 16;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">passport</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">護照狀態</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:未完成</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:已完成</span>

</td></tr><tr style="mso-yfti-irow: 17;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">comeTw</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:否</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:是</span>

</td></tr><tr style="mso-yfti-irow: 18;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">workIdState</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">ID狀態</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:未完成</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:已完成</span>

</td></tr><tr style="mso-yfti-irow: 19;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">abroadFee</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">intl</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外辦件費</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於0整數</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 20; mso-yfti-lastrow: yes;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">videoUrl</span>

</td><td style="width: 55.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="74"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 88.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="118"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">影片連結</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~200</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr></tbody></table>

<span style="font-size: 12pt; line-height: 150%; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">不修改該值請傳原資料對應</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態與檔案更新請使用別支API</span>

</td></tr><tr style="height: 119.312px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 119.312px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 119.312px;" valign="top" width="605"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>:</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷id,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">effectRow</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,影響資料筆數</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

</td></tr><tr style="height: 225.312px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 225.312px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 225.312px;" valign="top" width="605">
</td></tr><tr style="height: 56.3125px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 56.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 56.3125px;" valign="top" width="605"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 82.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 35.3125px;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="605"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 後台管理API-編輯挑工學生履歷檔案

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E7%B7%A8%E8%BC%AF%E6%8C%91%E5%B7%A5%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7%E6%AA%94%E6%A1%88-pos" style="border-collapse: collapse; width: 822px; border-spacing: 0px; border: initial none initial;" width="749"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 132px; border: solid; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 653px; border-width: initial; border-style: solid solid solid none; border-color: initial; border-image: initial; padding: 0pt;" valign="top" width="635">##### <span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">編輯挑工學生履歷檔案</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><a name="_800ftlknemyq"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: rgb(224, 62, 45);">/industry</span><span style="color: red;"><span style="color: rgb(224, 62, 45);">/</span>updateIndustryWorkerFiles</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">params</span>

<span style="font-size: 12.0pt; color: blue;"> </span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" style="border-collapse: collapse; width: 710px; height: 288.25px; border-width: 1px; border-spacing: 0px;" width="587"><thead><tr style="height: 56.3125px;"><td style="width: 116.2px; border-width: 1px; border-style: solid; border-image: initial; background: blue; padding: 0pt; height: 56.3125px;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 81.2px; border-width: 1px; border-style: solid solid solid none; border-image: initial; background: blue; padding: 0pt; height: 56.3125px;" valign="top" width="69"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 111.2px; border-width: 1px; border-style: solid solid solid none; border-image: initial; background: blue; padding: 0pt; height: 56.3125px;" valign="top" width="99"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 172.2px; border-width: 1px; border-style: solid solid solid none; border-image: initial; background: blue; padding: 0pt; height: 56.3125px;" valign="top" width="160"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 167.2px; border-width: 1px; border-style: solid solid solid none; border-image: initial; background: blue; padding: 0pt; height: 56.3125px;" valign="top" width="155"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr></thead><tbody><tr style="height: 35.3125px;"><td style="width: 116.2px; border-width: 1px; border-style: none solid solid; border-image: initial; padding: 0pt; height: 35.3125px;" valign="top" width="104"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*id</span>

</td><td style="width: 81.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 35.3125px;" valign="top" width="69"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 111.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 35.3125px;" valign="top" width="99"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷ID</span>

</td><td style="width: 172.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 35.3125px;" valign="top" width="160"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 167.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 35.3125px;" valign="top" width="155"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="height: 98.3125px;"><td style="width: 116.2px; border-width: 1px; border-style: none solid solid; border-image: initial; padding: 0pt; height: 98.3125px;" valign="top" width="104"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*studentFiles</span>

</td><td style="width: 81.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 98.3125px;" valign="top" width="69"><span style="font-size: 12.0pt; color: #9900ff;">object\[\]</span>

</td><td style="width: 111.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 98.3125px;" valign="top" width="99"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生檔案資料</span>

</td><td style="width: 172.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 98.3125px;" valign="top" width="160"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">物件陣列</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可送1個或2個物件</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">指定物件的file\_title須為指定文字</span>

</td><td style="width: 167.2px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 98.3125px;" valign="top" width="155"><span style="font-size: 12.0pt;">file\_title</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">必須填\[照片/履歷表\]</span>

</td></tr><tr style="height: 98.3125px;"><td style="width: 116.2px; border-width: 1px; border-style: none solid solid; border-image: initial; padding: 0pt; height: 98.3125px;" valign="top" width="104"><span style="font-size: 12.0pt; color: blue;"> </span>

</td><td colspan="4" style="width: 531.8px; border-width: 1px; border-style: none solid solid none; padding: 0pt; height: 98.3125px;" valign="top" width="483"><span style="font-size: 12pt; color: rgb(236, 240, 241);">\[{</span>

<span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> </span><span style="color: rgb(236, 240, 241);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">file\_title</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">": "string,檔案名稱"\[</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">照片/履歷表</span><span style="font-size: 12pt; color: rgb(236, 240, 241);">\],</span>

<span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> </span><span style="color: rgb(236, 240, 241);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">file</span><span style="font-size: 12pt; color: rgb(236, 240, 241);">": "</span><span style="font-size: 12.0pt; color: #9900ff;">file</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">,檔案"</span>

<span style="font-size: 12pt; color: rgb(236, 240, 241);">}\]</span>

</td></tr></tbody></table>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷內容與狀態更新請使用別支API</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>:</span>

<span style="font-size: 12.0pt;">{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">id</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷ID,</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">effectFile</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,影響檔案數</span>

<span style="font-size: 12.0pt;">}</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">//查無資料或資料庫回應時間過長。</span>

```json
{
    "succ": false,
    "code": "2",
    "message": "查無資料或資料庫回應時間過長。",
    "dataTime": "2024-07-11T15:30:12.6365455+08:00",
    "data": null
}
```

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 132px; border-width: initial; border-style: none solid solid; border-color: initial; border-image: initial; background: rgb(255, 153, 0); padding: 0pt;" valign="top" width="114"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 653px; border-width: initial; border-style: none solid solid none; border-color: initial; padding: 0pt;" valign="top" width="635"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 後台管理API-編輯挑工學生履歷狀態

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/admin</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：後站Token(經Login取得)</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E7%B7%A8%E8%BC%AF%E6%8C%91%E5%B7%A5%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7%E7%8B%80%E6%85%8B-pos" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="715"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 82.5pt; border: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 453.75pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605">##### <span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">編輯挑工學生履歷狀態</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><a name="_7fkibqtv8xjy"></a><span style="font-size: 12.0pt; color: white;">POST/GET</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">URL</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span lang="EN-US" style="font-size: 12.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: rgb(186, 55, 42);">/</span><span style="color: rgb(224, 62, 45);">industry</span><span style="color: red;">/updateIndustryWorkerStatus</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Token</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12.0pt;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">params</span>

<span style="font-size: 12.0pt; color: blue;"> </span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="587"><thead><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 98.25pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 67.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 76.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="102"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 90.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 108.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr></thead><tbody><tr style="mso-yfti-irow: 1;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*id</span>

</td><td style="width: 67.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12.0pt; color: #9900ff;">int\[\]</span>

</td><td style="width: 76.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="102"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷IDs</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt;"> </span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*resumeStatus</span>

</td><td style="width: 67.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 76.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="102"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度1~12</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Hide:隱藏</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Open:開放</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Chose:中選</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Match:合意</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Lab\_in:已入境</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Something:退出</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">Leave:合意後退出</span>

</td></tr><tr style="mso-yfti-irow: 3; mso-yfti-lastrow: yes;"><td style="width: 98.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="131"><span style="font-size: 12pt; color: rgb(53, 152, 219);">result</span>

</td><td style="width: 67.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="90"><span style="font-size: 12pt; color: rgb(132, 63, 161);">string||null</span>

</td><td style="width: 76.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="102"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">異動原因</span>

</td><td style="width: 90.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="120"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度0~225</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可為空值</span>

</td><td style="width: 108.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="144"><span style="font-size: 12.0pt;"> </span>

</td></tr></tbody></table>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷內容與檔案更新請使用別支API</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Return</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>:</span>

<span style="font-size: 12.0pt;">{</span>

<span style="font-size: 12.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">effectRow</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,影響資料筆數</span>

<span style="font-size: 12.0pt;">}</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">Sample</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; color: white;">ErrorCode</span>

<span style="font-size: 12.0pt; color: white;">(code:2)</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 82.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="110"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 453.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="605"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(未登入)API-學生履歷開放清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E7%A7%BB%E5%B7%A5%E5%B1%A5%E6%AD%B7%E9%96%8B%E6%94%BE%E6%B8%85%E5%96%AE-post%2F" style="border-collapse: collapse; border: none; width: 848px;" width="671"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 159px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 599.994px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="556"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷開放清單(看更多履歷)</span></td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_6eavfblwvp5m"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/getStudentsList</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span style="font-size: 14.0pt;">No</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

<span style="font-size: 14.0pt; color: blue;"> </span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromData\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="529"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 129.0pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="172"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 53.25pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="71"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 66.75pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="89"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 72.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="96"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 75.75pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="101"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 129.0pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="172"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*nation</span>

</td><td style="width: 53.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="71"><span style="font-size: 14.0pt; color: #9900ff;">string</span>

</td><td style="width: 66.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="89"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">國家編號</span>

</td><td style="width: 72.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="96"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">字串長度為1~2之間</span>

</td><td style="width: 75.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="101"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">-1:不分類</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">02:菲律賓</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">03:印尼</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">05:越南</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 129.0pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="172"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*comeTw</span>

</td><td style="width: 53.25pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="71"><span style="font-size: 14.0pt; color: #9900ff;">int</span>

</td><td style="width: 66.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="89"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">來台經驗</span>

</td><td style="width: 72.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="96"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">僅能輸入範圍-1~0</span>

</td><td style="width: 75.75pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="101"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">-1:不分類</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0:無</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">1:有</span>

</td></tr><tr><td style="width: 129pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 14pt; color: rgb(53, 152, 219);">no</span>

</td><td style="width: 53.25pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 14.0pt; color: #9900ff;">string</span>

</td><td style="width: 66.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(236, 240, 241);">學生履歷編號</span>

</td><td style="width: 72pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td><td style="width: 75.75pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">未送該參數→不查詢該條件</span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: #9900ff;">jsonArray</span>):\[{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">studentId</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生英文</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">birthday</span>": "<span style="color: #9900ff;">date</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">生日</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">年齡</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">educationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">height</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">photoFile</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">照片</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL"</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">boolean</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(null</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">為</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">false)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStatus</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sourceFrom</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">":"<span style="color: rgb(185, 106, 217);">int</span>,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來源<span lang="EN-US">\[</span><span lang="EN-US">1:</span>門市招募<span lang="EN-US">2:</span>直聘工<span lang="EN-US">3:</span>指定工<span lang="EN-US">4:</span>回鍋工<span lang="EN-US">5:</span>赴海外挑工<span lang="EN-US">6:</span>新工<span lang="EN-US">\]</span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">videoUrl</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">影片連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>

<span style="font-size: 14.0pt;">}\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556">
</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 159px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 599.994px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="556"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API - 學生履歷詳細資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7%E8%A9%B3%E7%B4%B0%E8%B3%87%E6%96%99-post%2F" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 802px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 161.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 650.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷詳細資料</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_kzom4unvgodx"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/getStudentWorkerItem</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*studentId</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷id</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1以上整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取【API-學生外勞履歷清單】中id</span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">studentId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷ID,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷編號,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,英文名,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,國籍代號\[</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國02:菲律賓03:印尼05:越南</span><span style="font-size: 14.0pt;">\],</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">birthday</span>":<span style="color: #9900ff;">date</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">出生日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">年紀</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度代號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">對應</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API-</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">educationName</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">marry</span>": <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">婚姻狀態代號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS';">0:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS';">單身</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS';">1:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS';">已婚</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS';">2:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS';">離婚</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">oagency</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外仲介代號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">對應</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API-</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外仲介</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">supCname</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外仲介</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">iagency</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國內仲介代號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">對應</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API-</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國內仲介</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sourceFrom</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">資料來源</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">1:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">門市招募</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">2:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">直聘工</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">3:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">指定工</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">4:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">回鍋工</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">5:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">赴海外挑工</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">6:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">新工</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStatus</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Hide:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">隱藏</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Open:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">開放</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Chose:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">中選</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Match:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">合意</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Lab\_in:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">已入境</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Something:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">退出</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">Leave:</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">合意後退出</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ischoolDate</span>":<span style="color: #9900ff;">date||null</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">受訓日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">oschoolDate</span>":<span style="color: #9900ff;">date||null</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">結訓日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStart</span>":<span style="color: #9900ff;">date||null</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷開放日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeEnd</span>":<span style="color: #9900ff;">date||null</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷關閉日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">passport</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">護照狀態</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">未完成</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">已完成</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">fileJPG</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">照片檔案路徑</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">filePDF</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷檔案路徑</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">height</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>“<span style="color: rgb(53, 152, 219);">videoUrl</span>”:<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">影片連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">無</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">有</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">workIdState</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,id</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">狀態</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">\[</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">未完成</span><span lang="EN-US" style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 10pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">已完成</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\],</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">abroadFee</span>":<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國外辦件費</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">updatedTime</span>":<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">最近異動日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>":<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdBy</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立人員</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdByNo</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立人帳號</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 161.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 650.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API - 取得登入者業務綁定的客戶清單 [暫時客戶資料表]

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E5%BE%97%E7%99%BB%E5%85%A5%E8%80%85%E6%A5%AD%E5%8B%99%E7%B6%81%E5%AE%9A%E7%9A%84%E5%AE%A2%E6%88%B6%E6%B8%85%E5%96%AE" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 816px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 150.219px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 670.766px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">取得登入者業務綁定的客戶清單 \[暫時客戶資料表\]</span></span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_bw7r07a5g5bt"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">getCustomerListsSales</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="color: rgb(53, 152, 219);">cusNo</span></td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="color: rgb(132, 63, 161);">string</span></td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122">客戶編號</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104">  
</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150">可送空值或無送該值</td></tr><tr><td style="width: 91.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="color: rgb(53, 152, 219);">cusName</span></td><td style="width: 54pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="color: rgb(132, 63, 161);">string</span></td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">客戶名稱</span></td><td style="width: 78pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">可送空值或無送該值</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">"<span lang="EN-US" style="font-size: 12pt; line-height: 115%; font-family: Aptos, sans-serif; color: rgb(53, 152, 219);">customerId</span>":</span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 14.0pt; color: #9900ff;">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,接單申請客戶ID,</span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusNo</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶編號</span><span style="font-size: 14.0pt;">,</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span lang="EN-US" style="font-size: 12pt; line-height: 115%; font-family: Aptos, sans-serif; color: rgb(53, 152, 219);">cusName</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶名稱(XX民宿)</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">contactName</span>": <span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,聯絡人(林OO)</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">tel</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,電話</span><span style="font-size: 14.0pt;">,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">address</span>": <span style="color: #9900ff;">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,地址</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">email</span>":<span style="color: #9900ff;">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,email</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cityName</span>":<span style="color: #9900ff;">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,地區-縣市</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">regionName</span>":<span style="color: #9900ff;">string</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,地區-區</span>,</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">salesUserNo</span>": <span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,負責業務帳號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">salesUserName</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,負責業務</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">createdTime</span>":<span style="color: rgb(132, 63, 161);">datetime</span></span>,建立時間,</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> </span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> <span style="font-family: Arial Unicode MS;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">updatedTime</span>":<span style="color: rgb(132, 63, 161);">datetime</span></span>,最近異動時間,</span></span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">
</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API - 產生(新增)產學需求單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E7%94%A2%E7%94%9F%28%E6%96%B0%E5%A2%9E%29%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE-po" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 896px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 157px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 646px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">產生(新增)產學需求單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_n5szxvhoxsl2"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">createIndustryRequire</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*customerId</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; color: rgb(53, 152, 219);">接單申請客戶ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">從API-<span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">取得登入者業務綁定的客戶清單</span></span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irNo</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單號,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API - 取得產學需求單基本資料

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E5%BE%97%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE%E5%9F%BA%E6%9C%AC%E8%B3%87%E6%96%99-po" style="margin-left: 1.5pt; border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 83.25pt; border: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 450.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得產學需求單基本資料</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><a name="_aosbrw4ptgry"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">getIndustryRequireItem</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*irId</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 14.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-<span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">產生</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">(</span><span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">新增</span><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">)</span><span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">產學需求單</span></span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irId</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irNo</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單單號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">customerId</span>":"<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,接單申請客戶ID",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">processStatus</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,處理狀態</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\[0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止</span><span style="font-size: 14.0pt;">\]",</span><span style="font-size: 18.6667px;"> </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,建立需求單日期",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">updatedTime</span>": "<span style="color: #9900ff;">datetime</span></span>,需求單最後更新時間",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">cusNo</span>": "<span style="color: #9900ff;">string</span></span>,客戶編號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cusName</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,客戶名稱 (XXX民宿)",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">contactName</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,聯絡人(林OO)",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">tel</span>": "<span style="color: #9900ff;">string</span></span>,電話",</span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"> "<span style="color: rgb(53, 152, 219);">address</span>": "<span style="color: #9900ff;">string</span></span>,地址",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">laborData(</span><span style="color: #9900ff;">JSONArray</span><span style="color: rgb(53, 152, 219);">)</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">": \[ </span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選工人清單</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irsId</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">isId</span>:" <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,"學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">pickStatus</span>": <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選狀態<span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;"><span style="mso-spacerun: yes;"> </span>\[</span><span lang="EN-US" style="font-size: 12pt; line-height: 115%; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span><span style="font-size: 12pt; line-height: 115%; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">挑選</span><span lang="EN-US" style="font-size: 12pt; line-height: 115%; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 12pt; line-height: 115%; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">取消挑選</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">\]</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">-</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">此</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">API</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">只會回傳狀態</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">0<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span></span></span></span>

<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">chooseType</span>":" <span style="color: rgb(132, 63, 161);">int</span>,挑選正取或備取\[0正取1備取\]",</span></span></span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">chooseIndex</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">":" <span style="color: rgb(132, 63, 161);">int</span>,挑選志願序\[從1開始\]</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">birthday</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">生日</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">年齡</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">educationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">height</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">fileJPG</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">照片</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">boolean</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(null</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">為</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">false)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">resumeStatus</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷狀態<span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">\[</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Hide:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">隱藏</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Open:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">開放</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Chose:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">中選</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Match:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">合意</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Lab\_in:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">已入境</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Something:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">退出</span><span lang="EN-US" style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Leave:</span><span style="font-size: 10.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">合意後退出</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">\]</span>"</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> },...</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> \]</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-儲存產學需求單挑選工人清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E4%BF%AE%E6%94%B9%E6%8C%91%E5%B7%A5%E9%9C%80%E6%B1%82%E5%96%AE%E6%8C%91%E9%81%B8%E6%B8%85%E5%96%AE-po" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 780px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 133.828px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 645.172px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600">儲存產學需求單挑選工人清單</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_dzv6a2oebr4m"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">updateIndustryRequireLaborList</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*irId</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單號</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-取得產學需求單基本資料得知</span>

</td></tr><tr style="mso-yfti-irow: 2; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*rightIds</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int\[\]</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">正取學生履歷ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-學生履歷開放清單得知</span>

</td></tr><tr><td style="width: 91.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">\*readyIds</span>

</td><td style="width: 54pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: #9900ff;">int\[\]</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">備取學生履歷ID</span>

</td><td style="width: 78pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt;">  
</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">  
</span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid white; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonObject</span><span style="color: #212121;">)</span>: </span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irNo</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單號,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">processStatus</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單狀態</span><span style="font-size: 10.0pt;">\[0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止</span><span style="font-size: 10.0pt;">\]</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 133.828px; border-top: none; border-left: 1pt solid black; border-bottom: 1pt solid black; border-right: 1pt solid white; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: white; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Sample</span></td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid white; border-right: 1pt solid white; background: black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//檢查挑選履歷狀態須為開放。</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "提交錯誤，SUSI履歷狀態不為開放",
  "dataTime": "2024-06-28T16:42:40.5013058+08:00",
  "data": null
}
```

 <span style="font-size: 14.0pt; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//檢查需求單狀態須為編輯模式，否則不能提交修改。</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "提交錯誤，需求單不為編輯狀態。",
  "dataTime": "2024-06-28T16:34:49.6411009+08:00",
  "data": null
}
```

<span style="font-size: 14pt; color: rgb(186, 55, 42);"> //查不到需求單</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "查詢需求單錯誤，請提供單號給系統管理員查詢。",
  "dataTime": "2024-06-28T16:39:47.2897029+08:00",
  "data": null
}
```

<span style="color: rgb(186, 55, 42);">//檢查正取數量最小須為1</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "提交錯誤，正取最小數量需為1。",
  "dataTime": "2024-06-28T16:42:40.5013058+08:00",
  "data": null
}
```

<span style="color: rgb(186, 55, 42);"> //檢查備取數量最小須為1</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "提交錯誤，備取最小數量需為1。",
  "dataTime": "2024-06-28T16:42:40.5013058+08:00",
  "data": null
}
```

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 133.828px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 645.172px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-提交產學需求單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E6%8F%90%E4%BA%A4%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE-post%2Fg" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 840px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 143px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 632px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">提交產學需求單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_bcsv6ticuhr2"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">updateIndustryRequire</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*irId</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 14.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-取得產學需求單基本資料</span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="font-size: 14pt; color: rgb(53, 152, 219);">irId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial',sans-serif; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; color: white; mso-ansi-language: ZH-TW; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">Sample</span></td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//檢查需求單狀態與存在與否</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "查無需求單。",
  "dataTime": "2024-06-28T17:19:11.4773461+08:00",
  "data": null
}
```

```json
{
  "succ": false,
  "code": "2",
  "message": "需求單狀態不為[編輯中]，無法提交。",
  "dataTime": "2024-06-28T17:18:45.0894484+08:00",
  "data": null
}
```

<span style="font-size: 14.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//\*檢查需求單的契約編碼，是否有核函實辦件日期</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">{</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"succ"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">false</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"code"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">"2"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"message"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;">"查無需求單。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;"> "接單申請作業，該契約編號已做修刪。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;"> "該契約編號，查無指定流程的辦件日期。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;"> "該契約編號，尚未建立案件管理管制作業。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;"> "流程:SA20(SH20)無實辦件日"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"dataTime"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">"2023-01-04T11:06:08.4267987+08:00"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"data"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">null</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">}</span>

<span style="font-size: 14.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #d36363;">//檢查挑選履歷</span>

```json
{
  "succ": false,
  "code": "2",
  "message": "挑選清單空白。",
  "dataTime": "2024-06-28T17:24:35.5796156+08:00",
  "data": null
}
```

```json
{
  "succ": false,
  "code": "2",
  "message": "正取人數數量未滿1位。",
  "dataTime": "2024-06-28T17:24:35.5796156+08:00",
  "data": null
}
```

```json
{
  "succ": false,
  "code": "2",
  "message": "備取人數數量未滿1位。",
  "dataTime": "2024-06-28T17:24:35.5796156+08:00",
  "data": null
}
```

```json
{
  "succ": false,
  "code": "2",
  "message": "挑選清單，第1位履歷不為開放模式。請移除重新挑選。",
  "dataTime": "2024-06-28T17:24:35.5796156+08:00",
  "data": null
}
```

 <span style="color: rgb(211, 99, 99); font-family: Gungsuh, serif; font-size: 14pt;">//\*檢查評工表</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">{</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"succ"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">false</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"code"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">"2"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"message"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Gungsuh',serif; mso-bidi-font-family: Gungsuh; color: #ce9178;">"評工表無資料" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;">"評工表基本資料欄位\[受照顧者年紀\]、\[受照顧者身高\]、\[受照顧者體重\]，有未填值或值未大於0。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;"> "評工表基本資料欄位\[受照顧者疾病\]，未填值。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;"> "評工表基本資料欄位\[核函類別\]為重招函，需填寫\[預計離境日\]"<span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">|| </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;">"評工表基本資料欄位\[核函類別\]為遞補，需填寫\[遞補效期\]" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;"> "評工表一般工作內容，至少選填1項。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;"> "評工表住宿條件，需填入工作環境的房間數與坪數。" </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: white;">||</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: #ce9178;"> "評工表住宿條件，\[工作環境\]選擇其他說明不得空。"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"dataTime"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">"2023-01-04T11:04:43.1808806+08:00"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #9cdcfe;">"data"</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">:</span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #ce9178;">null</span>

<span style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">}</span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 143px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 632px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-提交後取回產學需求單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E6%8F%90%E4%BA%A4%E5%BE%8C%E5%8F%96%E5%9B%9E%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE-pos" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 820px; height: 823.702px;" width="711"><tbody><tr style="height: 69.1406px;"><td style="width: 138px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt; height: 69.1406px;" valign="top" width="111">##### <span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 627px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt; height: 69.1406px;" valign="top" width="600">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">提交後取回產學需求單</span></span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="111"><a name="_y5uxq98pnp5a"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">retrieveIndustryRequire</span></span>"</span>

</td></tr><tr style="height: 39.3125px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="height: 196.375px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 196.375px;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 196.375px;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irId </span></span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 14.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-取得產學需求單基本資料</span>

</td></tr></tbody></table>

</td></tr><tr style="height: 139.312px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 139.312px;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 139.312px;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="font-size: 14pt; color: rgb(53, 152, 219);"><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irId</span></span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="height: 196.312px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 196.312px;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 196.312px;" valign="top" width="600">

</td></tr><tr><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">  
</td></tr><tr style="height: 39.3125px;"><td style="width: 138px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt; height: 39.3125px;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 627px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 39.3125px;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-取消產學需求單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E6%B6%88%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE-post%2Fg" style="margin-left: 1.5pt; border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 83.25pt; border: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 450.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取消產學需求單</span></td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><a name="_8pot8pz01v6v"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">cancelIndustryRequire</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irId </span></span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 14.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單ID</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於1整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可從API-取得產學需求單基本資料</span>

</td></tr><tr style="mso-yfti-irow: 2; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 14pt; color: rgb(53, 152, 219);">result</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 14.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取消原因</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">0~255字串</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt;"> </span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="font-size: 14pt; color: rgb(53, 152, 219);"><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irId</span></span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID</span>

<span style="font-size: 14.0pt; line-height: 150%;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">succ</span>":<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,異動資料筆數 </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">(正常2筆)</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600">

</td></tr><tr><td style="width: 83.25pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

<span style="font-size: 14.0pt; color: white;">  
</span>

</td><td style="width: 450pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">```json
{
  "succ": false,
  "code": "2",
  "message": "查無需求單。",
  "dataTime": "2024-07-01T14:01:33.7765642+08:00",
  "data": null
}
```

```json
{
  "succ": false,
  "code": "2",
  "message": "需求單狀態不為[編輯中]，無法提交。",
  "dataTime": "2024-07-01T14:01:12.0489998+08:00",
  "data": null
}
```

<span lang="EN-US" style="font-size: 9.0pt; line-height: 150%; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro; mso-ansi-language: EN-US;">  
</span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 83.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 450.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-取得產學需求單清單

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E5%BE%97%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE%E6%B8%85%E5%96%AE-post" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 828px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 140px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 629px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得產學需求單清單</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_lk7ihlz28y8z"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/getIndustryRequireListSales</span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">irNo</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單號</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可送空值或無送該值</span>

</td></tr><tr><td style="width: 91.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">cusName</span>

</td><td style="width: 54pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;">##### <span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 14.0pt;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">客戶名稱</span></span></span>

</td><td style="width: 78pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt;">  
</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可送空值或無送該值</span>

</td></tr><tr><td style="width: 91.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt;"><span style="font-size: 12pt; color: rgb(53, 152, 219);">cusNo</span>

</td><td style="width: 54pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">客戶編號</span>

</td><td style="width: 78pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt;">  
</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可送空值或無送該值</span>

</td></tr><tr style="mso-yfti-irow: 2; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);">processStatus</span>

</td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">int</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">處理狀態</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">大於-1的整數</span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">可送空值或無送該值</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">-1:不分類</span>

<span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">【0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止】</span>

</td></tr></tbody></table>

<span style="font-size: 14pt; font-family: 'Arial Unicode MS';">取該業務建立的需求單列表</span>

<span style="font-size: 14pt; font-family: 'Arial Unicode MS';">若以上參數皆未送，或皆送空值。(查詢範圍鎖定建立日期2年內資料)</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irNo</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單單號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">customerId</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,接單申請客戶ID",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">processStatus</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單狀態</span>

<span style="mso-spacerun: yes;"> </span><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">【0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止】</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">cusNo</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span></span>

<span style="font-size: 14.0pt;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">cusName</span>": "<span style="color: #9900ff;">string</span></span>,客戶名稱(XXX民宿)",</span></span>

<span style="font-size: 14.0pt;"><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">contactName</span>": "<span style="color: #9900ff;">string</span></span>,聯絡人(林OO)",</span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 140px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 629px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 通用API-台灣縣市_旅宿

<span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">URL：</span><span style="font-size: 14.0pt; line-height: 115%;">API ServerUrl+"<span style="color: red;">/common</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：無須Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%B0%E7%81%A3%E7%B8%A3%E5%B8%82-url-url%2B%22" style="border-collapse: collapse; border: none; width: 915px;" width="600"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 193.5px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 563.5px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="485">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">台灣縣市</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_th49rfch2oq"></a><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">URL+"<span style="color: red;">/getIndustryCitys</span>"</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">X</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: #9900ff;">jsonArray</span>):\[{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> </span><span style="color: rgb(255, 255, 255);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">name</span><span style="font-size: 12pt;">": "</span><span style="font-size: 12.0pt; color: #9900ff;">string</span><span style="font-size: 12.0pt;">,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">縣市名稱</span><span style="font-size: 12pt; color: rgb(255, 255, 255);">",</span>

<span style="font-size: 12.0pt; color: #333333;"><span style="mso-spacerun: yes;"> <span style="color: rgb(255, 255, 255);"> </span></span><span style="color: rgb(255, 255, 255);">"</span></span><span style="font-size: 12pt; color: rgb(53, 152, 219);">autoNo</span><span style="font-size: 12pt; color: rgb(255, 255, 255);">": </span><span style="font-size: 12.0pt;">"<span style="color: #9900ff;">int</span>,</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">縣市ID</span><span style="font-size: 12pt; color: rgb(255, 255, 255);">"</span>

<span style="font-size: 14.0pt;">}\]</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="485">
</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 7; mso-yfti-lastrow: yes;"><td style="width: 193.5px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 563.5px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 通用API-台灣縣市區域_旅宿

<span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">URL：</span><span style="font-size: 14.0pt; line-height: 115%;">API ServerUrl+"<span style="color: red;">/common</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：無須Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%B0%E7%81%A3%E7%B8%A3%E5%B8%82%E5%8D%80%E5%9F%9F-url-url" style="border-collapse: collapse; border: none; width: 921px;" width="600"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 195px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 565px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="485">##### <span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">台灣縣市區域</span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><a name="_5dg0obg0vy7x"></a><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/getIndustryCityRegions</span>"</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14pt; color: rgb(53, 152, 219);">cityId</span><span style="font-size: 14.0pt;">:\[<span style="color: #9900ff;">int</span>\]</span><span style="font-size: 14pt; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">縣市ID</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: #9900ff;">jsonArray</span>):\[{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span><span style="background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;"><span style="mso-spacerun: yes;"> </span></span></span><span style="font-size: 12pt; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">pkId</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">,區域ID",</span>

<span style="font-size: 12pt; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">region</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">,區域名稱",</span>

<span style="font-size: 12pt; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">cityId</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">,縣市ID",</span>

<span style="font-size: 12pt; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">regionCode</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">,郵遞區號"</span>

<span style="font-size: 14.0pt;">}\]</span>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; background: rgb(51, 51, 51); padding: 5pt;" valign="top" width="485">

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 7; mso-yfti-lastrow: yes;"><td style="width: 195px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 565px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="485"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(未登入)API-學生履歷開放清單_國籍總覽[*目前不使用]

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%AD%B8%E7%94%9F%E5%B1%A5%E6%AD%B7%E9%96%8B%E6%94%BE%E6%B8%85%E5%96%AE_%E5%9C%8B%E7%B1%8D%E7%B8%BD%E8%A6%BD-" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="671"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 86.25pt; border: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span></td><td style="width: 417.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生履歷開放清單\_國籍總覽(10筆)</span></td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><a name="_amlpcasuaa9w"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-size: 14.0pt;">POST</span></td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">URL</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/getStudentsListAllNat</span>"</span></td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Token</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-size: 14.0pt;">No</span></td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">params</span><span style="font-size: 14.0pt; color: blue;"> </span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromData\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="529"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 85.0pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="113"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 59.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="79"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 99.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="132"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 76.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="101"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes;"><td style="width: 85.0pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="113"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\*nationNos</span>

</td><td style="width: 59.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="79"><span style="font-size: 14.0pt; color: #9900ff;">string\[\]</span>

</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 14pt; font-family: 'Arial Unicode MS'; color: rgb(255, 255, 255);">國家ID</span>

</td><td style="width: 99.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="132"><span style="font-size: 10.0pt;"> </span>

</td><td style="width: 76.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="101"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">01:泰國</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">02:菲律賓</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">03:印尼</span>

<span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">05:越南</span>

</td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Return</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"(<span style="color: #9900ff;">jsonArray</span>):\[{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nationNo</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">, 國家ID",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">totalStudents</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,學生履歷張數,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">studentData</span>"(<span style="color: #9900ff;">jsonArray, </span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: red;">最多10筆資料</span><span style="font-size: 14.0pt;">): \[{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">id</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生履歷</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生履歷</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生英文</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">birthday</span>": "<span style="color: #9900ff;">date</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">生日</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">年齡</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">educationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">height</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">photoFile</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">照片</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">boolean</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(null</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">為</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">false)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">resumeStatus</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">履歷狀態</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">sourceFrom</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">":"<span style="color: rgb(185, 106, 217);">int</span>,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來源</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(1:門市招募2:直聘工3:指定工4:回鍋工5:赴海外挑工6:新工</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">videoUrl</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">影片連結</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">"</span>

<span style="font-size: 14.0pt;">}\]</span>

<span style="font-size: 14.0pt;">}\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">Sample</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556">


</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; color: white;">ErrorCode</span><span style="font-size: 14.0pt; color: white;">(code:2)</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556">  
</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 86.25pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; background: #FF9900; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="115"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span></td><td style="width: 417.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="556"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-取得某客戶的所有產學需求單清單[*棄用]

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E5%BE%97%E7%99%BB%E5%85%A5%E8%80%85%E6%A5%AD%E5%8B%99%E7%B6%81%E5%AE%9A%E7%9A%84%E5%AE%A2%E6%88%B6%E6%B8%85%E5%96%AE" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 816px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 150.219px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 670.766px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';"><span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">取得某客戶的所有產學需求單清單</span></span>

</td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_bw7r07a5g5bt"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">getCustomerIndustryRequireLists</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; mso-table-layout-alt: fixed; border: none; mso-border-alt: solid black 1.0pt; mso-yfti-tbllook: 1536; mso-padding-alt: 0cm 5.4pt 0cm 5.4pt; mso-border-insideh: 1.0pt solid black; mso-border-insidev: 1.0pt solid black;" width="570"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 91.5pt; border: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78.0pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border: solid black 1.0pt; border-left: none; mso-border-left-alt: solid black 1.0pt; background: blue; padding: 5.0pt 5.0pt 5.0pt 5.0pt;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="mso-yfti-irow: 1; mso-yfti-lastrow: yes; height: 23.5pt;"><td style="width: 91.5pt; border: solid black 1.0pt; border-top: none; mso-border-top-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122"><span style="color: rgb(53, 152, 219);">\*<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">customerId</span></span></td><td style="width: 54.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="72"><span style="color: rgb(132, 63, 161);">int</span></td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="122">接單申請客戶ID</td><td style="width: 78.0pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="104">大於1整數</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; mso-border-top-alt: solid black 1.0pt; mso-border-left-alt: solid black 1.0pt; padding: 5.0pt 5.0pt 5.0pt 5.0pt; height: 23.5pt;" valign="top" width="150"><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">從API-<span style="font-size: 12.0pt; line-height: 115%; font-family: '新細明體',serif; mso-ascii-font-family: Aptos; mso-ascii-theme-font: minor-latin; mso-fareast-theme-font: minor-fareast; mso-hansi-font-family: Aptos; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">取得登入者業務綁定的客戶清單</span></span></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irId</span>":</span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: #d4d4d4;"> </span><span style="font-size: 14.0pt; color: #9900ff;">int</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID</span><span style="font-size: 9.0pt; font-family: 'Courier New'; mso-fareast-font-family: 'Courier New'; color: gainsboro;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">irNo</span>": <span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單號</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">customerId</span>": <span style="font-size: 14.0pt; color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,接單申請客戶ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">cusName</span>": <span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">contactName</span>":<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,聯絡人</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">salesUserNo</span>":<span style="font-size: 14.0pt; color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,負責業務帳號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">salesUserName</span>":<span style="color: #9900ff;">string</span></span>,負責業務,</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">verifyStatus</span>":<span style="font-size: 14.0pt; color: #9900ff;">int</span></span>,客戶資料審核狀態\[0:待審核1: 審核通過2: 審核失敗\],</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">processStatus</span>":<span style="color: #843fa1;">tinyint</span></span>,需求單狀態 \[0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止\]",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">applyRole</span>":<span style="color: #9900ff;">string</span></span>,哪個角色提出申請 sales:業務,</span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> <span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">isUploadEvaluate</span>":<span style="font-size: 14.0pt; color: #9900ff;">int</span></span>,是否已上傳回簽評工表\[0:無1:有\],</span></span></span>

<span style="font-family: Arial Unicode MS;"><span style="font-size: 18.6667px;"> </span></span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">}</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">
</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 150.219px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 670.766px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>

# 前台(業務登入)API-取得產學需求單挑選工人清單[*目前不使用]

<span lang="EN-US" style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL</span><span style="font-size: 16.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">：</span><span lang="EN-US" style="font-size: 14.0pt; line-height: 115%; mso-ansi-language: EN-US;">API ServerUrl+"<span style="color: red;">/industry</span>"</span>

<span style="font-size: 14.0pt; line-height: 115%; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">認證：前站Token</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" id="bkmrk-api%E5%90%8D%E7%A8%B1-%E5%8F%96%E5%BE%97%E7%94%A2%E5%AD%B8%E9%9C%80%E6%B1%82%E5%96%AE%E6%8C%91%E9%81%B8%E5%B7%A5%E4%BA%BA%E6%B8%85%E5%96%AE-" style="margin-left: 1.5pt; border-collapse: collapse; border: none; width: 896px;" width="711"><tbody><tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes;"><td style="width: 157px; border: 1pt solid black; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">API名稱</span>

</td><td style="width: 646px; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; padding: 5pt;" valign="top" width="600"><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">取得產學需求單挑選工人清單</span></td></tr><tr style="mso-yfti-irow: 1;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><a name="_lk7ihlz28y8z"></a><span style="font-size: 14.0pt; color: white;">POST/GET</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">POST</span>

</td></tr><tr style="mso-yfti-irow: 2;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">URL</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">URL+"<span style="color: red;">/sales/<span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">getIndustryRequireLaborList</span></span>"</span>

</td></tr><tr style="mso-yfti-irow: 3;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Token</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; color: red;">Yes</span>

</td></tr><tr style="mso-yfti-irow: 4;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">params</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14pt; color: rgb(53, 152, 219);">\[FromForm\]</span>

<table border="1" cellpadding="0" cellspacing="0" class="MsoNormalTable" style="border-collapse: collapse; border: none; height: 238.937px;" width="570"><tbody><tr style="height: 56.3125px;"><td style="width: 91.5pt; border: 1pt solid black; background: blue; padding: 5pt; height: 56.3125px;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數名</span>

<span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">\*為必送參數</span>

</td><td style="width: 54pt; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 56.3125px;" valign="top" width="72"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">型態</span>

</td><td style="width: 91.5pt; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 56.3125px;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">說明</span>

</td><td style="width: 78pt; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 56.3125px;" valign="top" width="104"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">限制</span>

</td><td style="width: 112.5pt; border-top: 1pt solid black; border-right: 1pt solid black; border-bottom: 1pt solid black; border-image: initial; border-left: none; background: blue; padding: 5pt; height: 56.3125px;" valign="top" width="150"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">參數意義</span>

</td></tr><tr style="height: 35.3125px;"><td style="width: 91.5pt; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; padding: 5pt; height: 35.3125px;" valign="top" width="122"><span style="font-size: 12pt; color: rgb(53, 152, 219);"><span lang="EN-US" style="font-size: 12.0pt; line-height: 115%; font-family: 'Aptos',sans-serif; mso-ascii-theme-font: minor-latin; mso-fareast-font-family: 新細明體; mso-fareast-theme-font: minor-fareast; mso-hansi-theme-font: minor-latin; mso-bidi-font-family: 'Times New Roman'; mso-bidi-theme-font: minor-bidi; mso-ansi-language: EN-US; mso-fareast-language: ZH-TW; mso-bidi-language: AR-SA;">\*irId</span></span>

</td><td style="width: 54pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="72"><span style="font-size: 12.0pt; color: #9900ff;">string</span>

</td><td style="width: 91.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="122"><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">需求單號</span>

</td><td style="width: 78pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="104"><span style="font-size: 10.0pt;"> </span>

</td><td style="width: 112.5pt; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt; height: 35.3125px;" valign="top" width="150"></td></tr></tbody></table>

</td></tr><tr style="mso-yfti-irow: 5;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Return</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">data</span>"<span style="color: #212121;">(</span><span style="color: #9900ff;">jsonArray</span><span style="color: #212121;">)</span>: \[</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>{</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irId</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單ID,</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irNo</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單單號",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">customerId</span>": "<span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,接單申請客戶ID",</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">processStatus</span>": <span style="color: #9900ff;">int</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,需求單狀態</span>

<span style="mso-spacerun: yes;"> </span><span style="font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">【0:編輯中 1:申請中 2:媒合中 3:已合意 4:結案 5:中止】</span><span style="font-size: 14.0pt;">,</span>

<span style="font-size: 14.0pt;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">cusNo</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span></span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span></span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">cusName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,客戶名稱(XX民宿)</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">contactName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,聯絡人(林OO)</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">tel</span>": "<span style="color: #9900ff;">string</span></span>,電話",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">address</span>": "<span style="color: #9900ff;">string</span></span>,地址",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">salesUserNo</span>": "<span style="color: #9900ff;">string</span></span>,負責業務帳號",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">applyRole</span>": "<span style="color: #9900ff;">string</span></span>,哪個角色提出申請 sales:業務",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"> <span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">"<span style="color: rgb(53, 152, 219);">verifyStatus</span>": "<span style="font-size: 14.0pt;"><span style="color: #9900ff;">int</span></span></span>,客戶資料審核狀態<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">\[0:待審核1:審核通過2:審核失敗\]</span>",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立日期</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">laborData(</span><span style="color: #9900ff;">JSONArray</span><span style="color: rgb(53, 152, 219);">)</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">": \[ </span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選工人清單</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>{</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">irsId</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選工人清單</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">isId</span>:" <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,"學生履歷ID</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">pickStatus</span>": <span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選狀態</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>\[</span><span lang="EN-US" style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">0:</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">挑選</span><span lang="EN-US" style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">1:</span><span style="font-size: 12pt; font-family: 'Arial Unicode MS'; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial;">取消挑選</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">\]</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">-</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">此</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">API</span><span style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">只會回傳狀態</span><span lang="EN-US" style="font-size: 10.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">0</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">chooseType</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">":" <span style="color: rgb(132, 63, 161);">int</span>,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選志願序\[0正取1備取\]</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;"><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"> "<span style="color: rgb(53, 152, 219);">chooseIndex</span></span>":" <span style="color: rgb(132, 63, 161);">int</span>,<span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">挑選志願序\[從1開始\]</span>",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">no</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,仲介學生編號</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">ename</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">學生姓名</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nation</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">編號",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">birthday</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">生日</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">old</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">年齡</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">nationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">國籍</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">education</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">ID",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">createdTime</span>": "<span style="color: #9900ff;">datetime</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">建立時間</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">educationName</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">教育程度</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">weight</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">體重</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">height</span>": "<span style="color: #9900ff;">int</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,學生</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">身高</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">fileJPG</span>": "<span style="color: #9900ff;">string</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">照片</span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">URL",</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span>"<span style="color: rgb(53, 152, 219);">comeTw</span>":<span style="color: #9900ff;">boolean</span></span><span lang="EN-US" style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">,</span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">來台經驗</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">(null</span><span style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">為</span><span lang="EN-US" style="font-size: 12.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; mso-ansi-language: EN-US;">false)</span><span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;">,</span>

<span lang="EN-US" style="font-size: 14.0pt; mso-ansi-language: EN-US;"><span style="mso-spacerun: yes;"> </span></span><span style="font-size: 14.0pt;">"<span style="color: rgb(53, 152, 219);">resumeStatus</span>": "<span style="color: #9900ff;">string</span></span><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">,履歷狀態"</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},...</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>},.....</span>

<span style="font-size: 14.0pt;"><span style="mso-spacerun: yes;"> </span>\]</span>

</td></tr><tr style="mso-yfti-irow: 6;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">Sample</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600">

</td></tr><tr style="mso-yfti-irow: 7;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; color: white;">ErrorCode</span>

<span style="font-size: 14.0pt; color: white;">(code:2)</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt;"> </span>

</td></tr><tr style="mso-yfti-irow: 8; mso-yfti-lastrow: yes;"><td style="width: 157px; border-right: 1pt solid black; border-bottom: 1pt solid black; border-left: 1pt solid black; border-image: initial; border-top: none; background: rgb(255, 153, 0); padding: 5pt;" valign="top" width="111"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS'; color: white;">建立日期</span>

</td><td style="width: 646px; border-top: none; border-left: none; border-bottom: 1pt solid black; border-right: 1pt solid black; padding: 5pt;" valign="top" width="600"><span style="font-size: 14.0pt; font-family: 'Arial Unicode MS'; mso-fareast-font-family: 'Arial Unicode MS'; mso-bidi-font-family: 'Arial Unicode MS';">架站建立</span>

</td></tr></tbody></table>
