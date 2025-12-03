# 資料表定義規則

# 資料表名稱定義

屬於系統類的表之命名，在table前贅加上"sys\_"或是"system\_"，如 : system\_role、sys\_role(系統角色)。

專案系統優化，如:挑工系統，後來增加旅宿業挑工之所需用的資料表之命名，在table前贅加上"industry\_"，如 : industry\_student(產學學生履歷資料)。

關聯表之命名，如:功能(menu)對應角色(role)，可命名為menu\_role 或 role\_menu。

事件表、歷史紀錄表之命名，可帶有log或history字眼。如 : picker\_require\_history(挑工需求單-進度歷程記錄)、permissions\_log(角色權限變更事件紀錄)。

通用資料表命名，如 : city(縣市)、nation(國籍資料)

# 依不同表單屬性，決定created_time、modified_time、created_by、modified_by

#### 依不同表單屬性，決定created\_time、modified\_time、created\_by、modified\_by欄位

<p class="callout info">事件紀錄、歷程記錄、歷史紀錄、流水帳，只需created\_by(建立人帳號)、created\_time(建立時間)，不須modified\_time(修改時間)、modified\_by(修改人帳號)</p>

舉例 : permissions\_log 角色權限事件紀錄

<table border="1" id="bkmrk-%E6%AC%84%E4%BD%8D-%E9%95%B7%E5%BA%A6-%E5%82%99%E8%A8%BB-%E9%A0%90%E8%A8%AD%E5%80%BC-id-int-" style="border-collapse: collapse; width: 94.591%; height: 210.359px;"><colgroup><col style="width: 15.3631%;"></col><col style="width: 19.6927%;"></col><col style="width: 42.745%;"></col><col style="width: 22.1991%;"></col></colgroup><tbody><tr style="height: 29.7969px;"><td style="height: 29.7969px;">欄位</td><td style="height: 29.7969px;">長度</td><td style="height: 29.7969px;">備註</td><td style="height: 29.7969px;">預設值</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">id</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">PK</td><td style="height: 57.7812px;">AUTO\_INCREMENT

NOT NULL

</td></tr><tr style="height: 46.5938px;"><td style="height: 46.5938px;">action</td><td style="height: 46.5938px;">varchar(50)</td><td style="height: 46.5938px;">動作\[調整使用者角色權限/新增使用者角色權限/調整系統角色權限/新增系統角色權限\]</td><td style="height: 46.5938px;">DEFAULT NULL</td></tr><tr style="height: 16.5938px;"><td style="height: 16.5938px;">content</td><td style="height: 16.5938px;">text</td><td style="height: 16.5938px;">紀錄內容</td><td style="height: 16.5938px;">DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">created\_time</span></td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">建立日期</td><td style="height: 29.7969px;">NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">created\_by</span></td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人員</td><td style="height: 29.7969px;">NOT NULL</td></tr></tbody></table>

<p class="callout info">user申請表單送出，須created\_time(建立時間)，不須created\_by(建立人帳號)，因為created\_by為系統自動建立；若須created\_by欄位，則可記錄為'系統建立'</p>

舉例 : industry\_application產學挑工申請單

<table border="1" id="bkmrk-%E6%AC%84%E4%BD%8D-%E9%95%B7%E5%BA%A6-%E5%82%99%E8%A8%BB-%E9%A0%90%E8%A8%AD%E5%80%BC-id-int--0" style="border-collapse: collapse; width: 100%; height: 629.516px;"><colgroup><col style="width: 24.9691%;"></col><col style="width: 24.9691%;"></col><col style="width: 24.9691%;"></col><col style="width: 24.9691%;"></col></colgroup><tbody><tr style="height: 35.3906px;"><td style="height: 35.3906px;">欄位

</td><td style="height: 35.3906px;">長度</td><td style="height: 35.3906px;">備註</td><td style="height: 35.3906px;">預設值</td></tr><tr style="height: 57.7812px;"><td style="height: 57.7812px;">id</td><td style="height: 57.7812px;">int</td><td style="height: 57.7812px;">PK</td><td style="height: 57.7812px;">AUTO\_INCREMENT

NOT NULL

</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">申請單單號</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">name</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">申請人</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">tel</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">連絡電話</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">email</td><td style="height: 29.7969px;">varchar(255)</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">信箱</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">city\_id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">縣市ID</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">region\_id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">地區ID</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">need\_nat</td><td style="height: 29.7969px;">varchar(10)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">需求國籍</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">where\_know</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">從哪裡得知</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">apply\_use</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">申請項目</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">fav\_lab\_num</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">喜愛的工人數量</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">file\_num</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">證明文件數量</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">created\_time</span></td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">資料建立時間</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">updated\_time</span></td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">修改時間</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">updated\_by</span></td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">修改人帳號</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">verify\_status</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">NOT NULL</td><td style="height: 29.7969px;">審核狀態</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">verify\_reason</td><td style="height: 29.7969px;">varchar(255)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">審核原因</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">sales\_user\_no</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">DEFAULT NULL</td><td style="height: 29.7969px;">指派業務人員帳號</td></tr></tbody></table>

<p class="callout info">表與表之間的關聯表，只需modified\_time(修改時間)、modified\_by(修改人帳號)，不須created\_by(建立人帳號)、created\_time(建立時間)</p>

舉例 : sys\_role\_user 使用者角色關聯表

<table border="1" id="bkmrk-%E6%AC%84%E4%BD%8D-%E9%95%B7%E5%BA%A6-%E5%82%99%E8%A8%BB-%E9%A0%90%E8%A8%AD%E5%80%BC-id-int--1" style="border-collapse: collapse; width: 79.5515%;"><colgroup><col style="width: 24.7104%;"></col><col style="width: 24.1313%;"></col><col style="width: 25.6757%;"></col><col style="width: 25.6757%;"></col></colgroup><tbody><tr><td>欄位</td><td>長度</td><td>備註</td><td>預設值</td></tr><tr><td>id</td><td>int</td><td>PK</td><td>AUTO\_INCREMENT

NOT NULL

</td></tr><tr><td>user\_id</td><td>int</td><td>使用者ID</td><td>NOT NULL</td></tr><tr><td>role\_id</td><td>int</td><td>角色ID</td><td>NOT NULL</td></tr><tr><td><span style="color: rgb(248, 202, 198);">modified\_time</span></td><td>datetime</td><td>修改日期</td><td>DEFAULT NULL</td></tr><tr><td><span style="color: rgb(248, 202, 198);">modified\_by</span></td><td>varchar(20)</td><td>修改人員account</td><td>DEFAULT NULL</td></tr></tbody></table>

<p class="callout info">基本資料表、一般表單，須created\_by(建立人帳號)、created\_time(建立時間)、modified\_time(修改時間)、modified\_by(修改人帳號)</p>

舉例 : user 使用者

<table border="1" id="bkmrk-%E6%AC%84%E4%BD%8D-%E9%95%B7%E5%BA%A6-%E5%82%99%E8%A8%BB-%E9%A0%90%E8%A8%AD%E5%80%BC-id-int--2" style="border-collapse: collapse; width: 86.6755%; height: 367.563px;"><colgroup><col style="width: 20.2744%;"></col><col style="width: 19.6783%;"></col><col style="width: 34.59%;"></col><col style="width: 25.6098%;"></col></colgroup><tbody><tr style="height: 29.7969px;"><td style="height: 29.7969px;">欄位</td><td style="height: 29.7969px;">長度</td><td style="height: 29.7969px;">備註</td><td>預設值</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">id</td><td style="height: 29.7969px;">int</td><td style="height: 29.7969px;">PK</td><td>AUTO\_INCREMENT

NOT NULL

</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">account</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">使用者帳號(工號)，對照HRM的user\_id</td><td>NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">name</td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">姓名</td><td>NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">password</td><td style="height: 29.7969px;">varchar(50)</td><td style="height: 29.7969px;">密碼</td><td>DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;">last\_login\_time</td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">最後一次登入時間</td><td>DEFAULT NULL</td></tr><tr style="height: 10px;"><td style="height: 10px;">status</td><td style="height: 10px;">int</td><td style="height: 10px;">帳號狀態\[1:啟用0:關閉\]</td><td>NOT NULL

DEFAULT 1

</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">created\_time</span></td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">建立日期</td><td>NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">created\_by</span></td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">建立人員account</td><td>NOT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">modified\_time</span></td><td style="height: 29.7969px;">datetime</td><td style="height: 29.7969px;">修改日期</td><td>DEFAULT NULL</td></tr><tr style="height: 29.7969px;"><td style="height: 29.7969px;"><span style="color: rgb(248, 202, 198);">modified\_by</span></td><td style="height: 29.7969px;">varchar(20)</td><td style="height: 29.7969px;">修改人員account</td><td>DEFAULT NULL</td></tr></tbody></table>

<p class="callout warning">created\_by(建立人帳號) : 欄位屬性 varchar(20)，預設NOT NULL。created\_time(建立時間) : 欄位屬性 datetime，預設NOT NULL。</p>

<p class="callout warning">modified\_by(修改人帳號) : 欄位屬性 varchar(20)，預設DEFAULT NULL。modified\_time(修改時間) : 欄位屬性 datetime，預設DEFAULT NULL。</p>