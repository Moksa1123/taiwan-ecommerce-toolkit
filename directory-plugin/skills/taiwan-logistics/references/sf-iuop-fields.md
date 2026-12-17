# 順豐 IUOP 欄位與代碼表（台灣件）

> Directory edition: reference files and JSON data only, no scripts. Tools under `scripts/`, `examples/` and `tests/` ship in the full edition (npm package `taiwan-logistics-skill`).
> Keys and merchant IDs are set up by the user and passed into the code as parameters; they appear as fake values such as `YOUR_HASH_KEY`. Published sandbox keys are shown as `YOUR_TEST_KEY`; get them from the provider's official docs. Credential-type field names are shown as `<帳密欄位>`.

> 搭配 [sf-iuop-logistics-api.md](sf-iuop-logistics-api.md)（流程、加解密、錯誤處理）一起看；本檔只放欄位與代碼。
>
> **信任程度**：沒特別標的＝**官方文件**（openapi-portal.sf.global，2026-12-16 擷取，各表下方註明頁碼）。標「實測」的是客戶 ERP 串接實際打過（沙盒／正式＋日期）。標「推論」的是依文件或實測推得、沒直接驗證。
>
> 只收台灣島內件會用到的欄位。報關（`customsInfo`）、電商（`ecommerceInfo`）、BBD、子母件、清關證件這些跨境用的欄位只列名稱，細節看官方頁。本檔不放任何金鑰、客戶編碼、月結卡號、測試值。

## 1. 共用

| 項目 | 值 |
|---|---|
| header | `msgType`、`appKey`、`token`、`timestamp`、`nonce`、`signature`、`lang` 都必填 |
| `lang` 允許值 | `en`、`zh-CN`、`zh-HK`（繁體）。**文件沒有 `zh-TW`**，台灣用 `zh-HK`；送 `zh-HK` 沙盒、正式都正常（實測，ERP 2026-12-16） |
| body | 業務 JSON 加密後送，見 api 文件第 2 節 |
| 回應外層 | `apiResultCode`（0＝成功）、`apiErrorMsg`、`apiResultData`、`apiTimestamp` |
| 回應內層 | `success`（boolean）、`code`、`msg`、`data` |

取 token：`GET /openapi/api/token`，帶 `appKey`、`appSecret`，回 `accessToken`、`expireIn`（2 小時）。**取新 token 後舊的失效**。多套系統共用一組金鑰的話，官方給兩種做法：自行同步最新 token（例如 Redis 快取定時更新），或在「API 授權」為每套系統各申請一組金鑰（官方文件 secondMenu=75；舊 token 立刻失效另有實測，ERP 沙盒 2026-12-16）。

## 2. 建單 `IUOP_CREATE_ORDER`（secondMenu=77）

同一支也能**改單**：`orderOperateType=5`，只能在順豐收件前改。

### 2.1 主體

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `customerCode` | String(50) | Y | 客戶編碼 |
| `orderOperateType` | Integer | N | 1 新增（預設）、5 改單 |
| `customerOrderNo` | String(64) | Y | 客戶訂單號，**不能與歷史單號重複** |
| `customerOrderNoTwo` | String(64) | N | 客戶訂單號 2（可重複） |
| `sfWaybillNo` | String(32) | N | 順豐運單號（要有「預分配訂單」權限才能帶，否則 123175） |
| `erpCode`／`erpName` | String | Y | 自建系統填 `0000`；第三方 ERP 找順豐技術拿 |
| `interProductCode` | String(32) | Y | 產品映射碼，見 5.1 |
| `parcelQuantity` | Int | Y | 包裹總件數；大於 1＝子母件（要權限，否則 137001） |
| `parcelTotalWeight`／`parcelWeightUnit` | Decimal／String | N | 總重，預設 KG |
| `parcelTotalLength`／`Width`／`Height`、`parcelVolumeUnit` | Decimal／String | N | 尺寸，台灣用 CM |
| `declaredCurrency` | String(10) | Y | 申報幣別，台灣件 `TWD`（推論；官方範例有 TWD） |
| `declaredValue` | — | — | **已下線**，申報價值改以 `parcelInfoList` 的 `amount × quantity` 為準 |
| `pickupType` | String(2) | N | 0 服務點自寄或自行聯繫收派員、1 上門收件；帶 1 時收派員可在現場列印面單，不必自己印，但一次取件數十到上百票時業務不建議（現場太慢）（順豐業務回信 2026-12-17，未實測） |
| `pickupAppointTime`／`pickupAppointTimeZone` | String | 條件 | `pickupType=1` 時必填，格式 `yyyy-MM-dd HH:mm` |
| `remark` | String(200) | N | 運單備註 |
| `paymentInfo` | 物件 | Y | 見 2.2 |
| `senderInfo`／`receiverInfo` | 物件 | Y | 見 2.3 |
| `parcelInfoList` | List | Y | 見 2.4 |
| `addServiceInfoList` | List | N | 見 2.5 |
| `labelModeSize` | Integer | N | 面單樣式，見 4 |
| `orderExtendInfo` | 物件 | N | `isSignBack`（簽回單）、`isSelfPick`（自取）、`isExpressCabinet`／`expressCabinetCode`（投智慧櫃）、`goodsAttribute`（1 帶磁、2 帶電、3 危險品，逗號分隔）等 |
| `localizedInfo` | Map | N | 本地化姓名地址，key 用 `localZhTW`（繁中）、`localZhCN`、`localJP`，value 有 `receiverName`、`receiverAddress`、`senderName`、`senderAddress`（secondMenu=229） |
| 跨境才用 | — | — | `customsInfo`、`ecommerceInfo`、`childInfoList`、`extendAttributeList`、`isBbd`、`bbdRelation`、`agentWaybillNo`、`isReturnRouteLabel` |

### 2.2 `paymentInfo`

| 欄位 | 必填 | 說明 |
|---|---|---|
| `payMethod` | Y | 運費：1 寄方付、2 收方付、3 第三方付 |
| `payMonthCard` | N | 月結卡號（月結時填，現金留空） |
| `taxPayMethod` | Y | 稅金付款方式；非跨境、無稅金時選 2 收方付即可 |
| `taxPayMonthCard` | 條件 | 稅金寄付或第三方付時必填 |

### 2.3 `senderInfo`／`receiverInfo`

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `company` | String(100) | N／條件 | **寄件方 `cargoType=2` 時實際上必填**，不帶回 124011（實測，ERP 正式 2026-12-16）；建議填公司登記全名，聯絡人放 `contact` |
| `contact` | String(100) | Y | 姓名 |
| `country` | String(5) | Y | 國家／地區代碼，台灣 `TW` |
| `postCode` | String(20) | Y | 郵遞區號 |
| `regionFirst` | String(128) | Y | 一級區劃（縣市） |
| `regionSecond` | String(128) | Y | 二級區劃（鄉鎮市區）；拆法見 api 文件 4.2 |
| `regionThird` | String(128) | N | 三級區劃 |
| `address` | String(200) | Y | 詳細地址；台灣地址直接送中文全址可建單（實測，ERP 沙盒＋正式 2026-12-16） |
| `email` | String(128) | N | |
| `telAreaCode`／`telNo` | String | 二擇一 | 市話；手機與市話至少填一個 |
| `phoneAreaCode`／`phoneNo` | String | 二擇一 | 手機；`GTS_QUERY_TRACK` 要用下單手機號末 4 碼 |
| `cargoType` | INT(1) | 條件 | 1 個人件、2 公司件。**寄件方在 CN／TW／KR 始發時必填**（缺了回 123057） |
| `certType`／`certCardNo` | String | 條件 | 證件；收件方只在**跨境件**寄到 ID／TW／KR 時必填，島內件不用 |
| 只收件方 | | | `regionFifth`／`regionSixth`（韓國用）、`contactI18n`／`addressI18n`、`receiverTaxAccount*` |
| 跨境才用 | | | `vat`、`eori`、`iossNo`、`lvgNo` |

查單（`IUOP_QUERY_ORDER`）回應會帶回寄件公司名，可以用來確認建單時公司名有送對（實測，ERP 正式 2026-12-16）。

### 2.4 `parcelInfoList`（托寄物，必填欄位）

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `name` | String(100) | Y | 品名；不能純數字（126010）、模糊品名或違禁品會被擋（126043），純中文至少 2 字 |
| `unit` | String(32) | Y | 單位，例：個、件 |
| `amount` | Decimal | Y | 單件申報價值；保價金額不能大於 Σ(`amount × quantity`)（129022） |
| `quantity` | Decimal | Y | 數量 |
| `originCountry` | String(5) | Y | 原產地，例 `TW` |
| `weight` | Decimal | N | 單件重量（KG） |
| 其他 | | N | `eName`、`hsCode`、`brand`、`goodsCode`、`goodsUrl`、`goodsDesc`、`material`、`specifications` 等，跨境報關才重要 |

### 2.5 `addServiceInfoList`（增值服務）

| 欄位 | 說明 |
|---|---|
| `serviceCode` | 服務代碼，見 5.2 |
| `value`、`valueOne`～`valueFive` | 依服務代碼而定 |
| `materialInfoList`／`woodPkgList`／`assemblyInfoList` | 包裝物料、木箱、宅配延伸服務，一般用不到 |

### 2.6 回應 `data`

| 欄位 | 說明 |
|---|---|
| `customerOrderNo`、`sfWaybillNo` | 訂單號、運單號 |
| `labelUrl` | 運單列印網址；直接下載就是 PDF，沙盒、正式都拿得到（實測，ERP 2026-12-16）。沙盒的主機是 `iuop-uat.sit.sf-express.com:9000`（官方範例也是；實測，沙盒 2026-12-16） |
| `invoiceUrl`、`identityUploadUrl`、`customsDeclarationUrl` | 發票列印、證件上傳、線上申報（跨境用） |
| `childWaybillNoList`、`childInfoList` | 子單（子母件才有） |
| `routeLabelInfoList` | `destRouteLabel`（路由標籤）、`twoDimensionCode`、`codingMapping`；建單帶 `isReturnRouteLabel=1` 才回 |

## 3. 查單、取消

### 3.1 查單 `IUOP_QUERY_ORDER`（secondMenu=78）

請求：`customerCode`（必填）＋ `sfWaybillNo`、`customerOrderNo` 至少一個；兩個都帶時會檢查是不是同一張。

回應 `data` 是建單時的內容（運單號、產品碼、件數重量尺寸、寄收件人、托寄物、增值服務、付款資訊），**沒有訂單狀態欄位**。另有 `AgentOrderResult.status`（代理下單狀態：P 處理中、N 不需代理、F 失敗、S 成功、C 已取消、U 未知），只在有代理單時有意義。

實測（ERP 沙盒＋正式 2026-12-16）：
- 增值服務回來的代碼和送出時不同，順豐會轉成 `IN25`，另加 `IN100`、`IN15`。`IN25` 是從哪個代碼轉來的還不確定。
- 已取消的單用運單號查得到，`customerOrderNo` 會是「原號`_CANCEL_`時間戳」，可以拿來確認取消成功。

### 3.2 取消 `IUOP_CANCEL_ORDER`（secondMenu=80）

請求：`customerCode`（必填）＋ `sfWaybillNo` 或 `customerOrderNo` 二擇一。回應只有 `success`、`code`、`msg`。

實測（ERP 正式＋沙盒 2026-12-16）：可重複呼叫（冪等），同一張再取消一次也回成功；取消後原客戶訂單號可以再拿來建新單，不會撞號。

## 4. 面單（secondMenu=79、89、90）

| msgType | 用途 | 請求重點 | 回應 |
|---|---|---|---|
| `IUOP_PRINT_ORDER` | 同步取面單 | `customerCode`、`requestId`（每次唯一，可用 UUID）、`printType`（1 運單、2 發票）、`printWaybillNoDtoList`、`fileFormat`（PDF 或 ZPL）、`resolution`（ZPL 用，203／300 dpi） | `data.url` |
| `IUOP_ASYN_PRINT_ORDER` | 非同步送出 | 同上，但 `fileFormat` 只支援 PDF | `data.printRequestId` |
| `IUOP_ASYN_PRINT_RESULT` | 查非同步結果 | `customerCode`、`requestId`、`printRequestId` | `data.url` |

- `printWaybillNoDtoList` 每筆：`sfWaybillNo`、`isPrintSubParent`（0 否、1 印全部子母單；非子母單傳 1）、`singlePrintWaybillNoList`（`isPrintSubParent=0` 時必填）。
- `labelModeSize`：0＝100×210、1＝100×150（運單預設）、2／5／7／8＝100×45（BBD、參考編號用）。
- 實測：PDF 每頁一張，100×150 mm（MediaBox 284×426 pt）（ERP 沙盒 2026-12-16）。一般 A4 印表機要縮放，熱感標籤機選 100×150 紙（推論）。
- 不想自己印：建單帶 `pickupType=1`，收派員上門時現場列印；大量取件不建議（順豐業務回信 2026-12-17，未實測）。
- **建單回應已帶 `labelUrl`**，直接下載就是 PDF，一般不必另外取面單（實測，ERP 沙盒＋正式 2026-12-16）。
- 非同步列印實測（沙盒 2026-12-16）：查結果時處理中回 `302028`；兩次查詢間隔不到約 60 秒回 `302027`（太頻繁）；送出後約 2 分鐘才拿到網址；沙盒拿到的網址（`ibu-print.sit.sf-express.com`）下載回 404 HTML 而不是 PDF，正式環境未驗證。

## 5. 代碼

### 5.1 產品映射碼 `interProductCode`（附錄 2，secondMenu=61）

業務類型標「快遞 IUOP」的用 `IUOP_CREATE_ORDER`，標「電商 IECS」的用 `IECS_CREATE_ORDER`。台灣島內件可能用到的：

| 代碼 | 名稱 | 台灣島內件 |
|---|---|---|
| `INT0005` | 順豐特快 | 可受理（實測，ERP 正式 2026-12-16） |
| `INT0011` | 順豐標快 | 回 123296「該線路暫未開通此產品」（實測，同上；依客戶開通而定） |
| `INT0006` | 順豐特快（D 類） | 未測 |
| `INT0214` | 順豐特惠（D 類） | 未測 |
| `INT0014` | 國際特惠（包裹） | 回 123296（實測，同上） |

附錄 2 其他代碼都是國際線（國際標快、國際特惠、國際大件、國際重貨、電商標快等），島內件用不到。要用哪個代碼看合約，以順豐回覆為準。附錄 3「海外本地件」只有馬來西亞、印尼、越南，**不含台灣**，台灣件不要走本地件 API（secondMenu=201）。

### 5.2 增值服務 `serviceCode`（附錄 6，secondMenu=64）

| 代碼 | 名稱 | 參數 |
|---|---|---|
| `IN01`／`COD` | 代收貨款 | `value` 貨款金額（以到件地幣別計）、`valueOne` 月結卡號或協議號 |
| `IN02`／`SPP` | 保價 | `value` 保價金額，幣別同申報幣別，不能大於訂單總申報價值 |
| `IN162` | 要求遞送確認簽名 | 只傳代碼 |
| `IN16`、`IN23`、`IN38` | 國際偏遠、超長超重、國際住宅附加費 | 費用類 |
| `IN07`、`IN137`、`IN72`、`IN167` | 進口報關、出口報關、清關綜合服務費、國際代收稅金 | 跨境 |
| `IN102`、`IN123`、`IN96`、`IN171` | 特殊入倉、參展服務、電商操作費、國際處理費 | 費用類 |

查單回來的 `IN25`、`IN100`、`IN15` 不在附錄 6（實測，見 3.1）。代收貨款要月結帳號開通權限（129013），不是每個流向都支援代收（129010）、保價（129014）。

### 5.3 外層回應碼 `apiResultCode`（附錄 13，secondMenu=72）

| 碼 | 說明 |
|---|---|
| 0 | 成功 |
| 500 | 系統異常；**`Access denied, token invalid` 也是 500**，用訊息分辨 |
| 502 | 請求參數錯誤 |
| 504 | 系統繁忙，請稍後再試 |
| 505 | 請求報文格式不對 |
| 700、701、702、703 | 不支援的轉換類型、業務接口無回應、缺少映射配置、缺少映射配置的類 |
| 1001、1002、1003、1004 | App name 重複、用戶不存在、業務類型格式不對、沒權限 |
| 1005 | App is not exist（附錄沒列；金鑰錯或帳號沒開通，實測，見 api 文件第 1 節） |

### 5.4 內層業務錯誤碼（常見異常，secondMenu=169，節錄島內件相關）

| 碼 | 訊息 | 怎麼處理 |
|---|---|---|
| 2 | 權限不足 | 查 `customerCode` |
| 100024 | 客戶編碼不存在或已失效 | 查 `customerCode` |
| 123002 | 訂單資訊不存在 | 查單／取消時單號錯 |
| 123004、123248 | 快遞類型必填、產品映射碼錯誤 | 查 `interProductCode` |
| 123011、123058、127002 | 月結帳號無效或停用、未綁定、必填 | 查 `payMonthCard`，找順豐 |
| 123033、127015 | 該流向不支援到付、運費付款方式只支援某些值 | 改 `payMethod` |
| 123037、123296 | 此條線路暫未開通服務、該線路暫未開通此產品 | 換產品碼或問順豐（123296 不在官方表，實測） |
| 123039、129013 | 代收貨款卡號不合法、月結帳號沒開代收權限 | 查 `IN01` 的 `valueOne` |
| **123052** | 客戶訂單號與歷史訂單重複 | 兩種可能：真的用過，或其實已建單成功但沒收到回應。**官方建議用改單（`orderOperateType=5`）重送**：前者會報錯，後者會正常回傳原單 |
| 123057、124007 | 寄件類型必填、無效 | `senderInfo.cargoType` |
| 123060、123247 | 下單失敗請稍後重試、系統處理中 | 稍後重試，持續就找順豐技術支援 |
| 123112、123113、123232、123238 | 訂單狀態不允許改單、訂單鎖定中、不支援修改、已下發 | 改單時機已過 |
| 123254 | 改單太頻繁 | 稍後再試 |
| 124003、124036 | 寄件／到件人電話格式錯 | `phoneNo`／`telNo` |
| 124008、124030 | 寄件／到件聯絡人必填 | `contact` |
| 124011 | 寄件方公司名必填 | `senderInfo.company` |
| 124015、124039、124120、124121 | 郵遞區號必填、無效 | `postCode` |
| 124025、124052 | 地址必填 | `address` |
| 124095、124096 | 手機、市話至少填一個 | `phoneNo`／`telNo` |
| 124080、124149 | 寄件方、收件方統編號必填 | `certType`／`certCardNo` |
| 126008、126010、126043、126090 | 托寄物必填、不能純數字、模糊品名或違禁品、純中文至少 2 字 | `parcelInfoList.name` |
| 126011、126014、126016、126019 | 數量、單位、單價必填；金額或數量要真實 | `parcelInfoList` |
| 129022 | 保價聲明價值不能大於物品聲明價值 | `IN02` 的 `value` |
| 129030 | 增值服務重複勾選 | 每個代碼只帶一次 |
| 137001 | 沒有子母件權限，包裹數量不能大於 1 | `parcelQuantity=1`，一單多箱開多張 |
| 141005、141006、123156 | 帳號／月結帳號沒有該產品權限 | 找順豐客戶經理 |

完整表（含跨境清關、英文填寫、韓國日本地址等）見官方頁。

## 6. 路由

### 6.1 路由查詢 `GTS_QUERY_TRACK`（secondMenu=145）

請求：

| 欄位 | 必填 | 說明 |
|---|---|---|
| `billNoType` | N | 1 順豐運單號（預設）、2 代理運單號 |
| `sfWaybillNoList` | Y | 運單號，一次最多 10 個 |
| `phoneNo` | Y | 下單時手機號的**末 4 碼** |

回應 `data[]`：`sfWaybillNo`、`code`、`msg`、`trackDetailItems[]`。每筆軌跡：`opCode`、`reasonCode`、`sfWaybillNo`、`trackCountry`、`trackRegionFirst`、`trackRegionSecond`、`trackAddr`、`trackPostCode`、`localTm`（當地時間 `yyyy-MM-dd HH:mm:ss`）、`gmt`、`trackOutRemark`、`extendAttach4`（opCode 99 時：1 轉寄、2 退回、3 簽收後轉寄、4 簽收後退回）。

**開通**（關聯 API 指引，secondMenu=181）：登入 openapi.sf.global →「應用列表」→ 應用的「詳情」→「關聯 API」勾選要用的接口；狀態顯示「待審核」就聯繫順豐客服。正式環境要先審核通過才能用（也見順豐業務回信）。

### 6.2 路由推送（運單軌跡推送，secondMenu=92）

申請：把資料寄給對接客戶經理並抄送 open_intl@sf-express.com，主旨「XXX 公司運單軌跡推送測試聯調」，聯調通過才上線正式環境。要提供：

| 資料 | 說明 |
|---|---|
| 客戶公司名稱 | 正式名稱，最好附英文簡稱 |
| 順豐月結卡號 | |
| 正式環境下單帳號的客戶編碼 | IUOP 後台「管理中心 → 基本信息」；**只有用這個客戶編碼下的單才會推** |
| 業務類型 | 快遞 IUOP 或電商 IECS |
| 測試、正式環境推送地址 | 兩個都要給，可以是同一個網址（用 sign 分辨，順豐業務回信） |
| 路由描述語言 | 快遞支援中文、英文、繁體中文、日文 |
| 測試運單號（選填） | 快遞 IUOP 預設推 50、30、31、80 四個節點 |

推送請求：`POST`，header `Content-Type: application/json`、`sign`。簽章算法見 api 文件 2.3；官方說驗不驗簽由客戶自選，建議驗。測試聯調時給一把 key，聯調通過後再給正式 key。接收端有防火牆才需要放行官方頁列的推送來源 IP。

body：JSON 陣列，一次最多 20 筆；同一次可能混不同運單，而且**順序不保證**。每筆欄位：

| 欄位 | 說明 |
|---|---|
| `trackUniqueId` | 這筆路由的唯一 id（拿來去重） |
| `opCode`、`opCodeTranslation` | 路由操作碼、描述 |
| `reasonCode`、`reasonCodeTranslation` | 原因代碼、描述 |
| `sfWaybillNo` | 運單號 |
| `trackCountry`、`trackProvince`、`trackCity`、`trackAddr`、`trackPostCode` | 發生地點 |
| `localTm`、`gmt` | 當地時間、時區 |
| `trackRemark` | 對外描述 |
| `otherInfo` | 只在 opCode 99 時有：1 轉寄、2 退回、3 部分攔截、45 簽收後轉寄、46 簽收後退回 |

注意：推送的 `otherInfo` 和查詢的 `extendAttach4` 編號意思不同（3、4／45、46）。

回應：`{"code":"0","msg":"","data":[{"code":"0","msg":"","trackUniqueId":"…","sfWaybillNo":"…"}]}`。外層 `code` 0＝全部或部分成功、1＝全部失敗；`data` 逐筆 0 成功、1 失敗。

接收端建議：
- 測試 key 簽的只記錄、回成功，不寫入貨況；正式 key 簽的才套用；聯調結束就移除測試 key（推論，客戶 ERP 採用）。
- 自測時用正確簽章、測試 key 簽章、錯誤簽章各打一次自己的接收端，確認三種結果分得開（客戶 ERP 2026-12-16 在自己的接收端這樣測過）。
- 聯調實測：順豐從測試環境推一筆（測試環境運單號、測試 key 簽章），客戶 ERP 接收端驗簽通過、回 200（實測 2026-12-17）。正式環境的第一筆真實貨況推送還沒驗證。

**重推**：接收端沒回成功時，順豐每 10 分鐘重推一次，最多 6 次（官方文件沒寫；順豐業務回信 2026-12-17）。接收端要能處理重複推送，用 `trackUniqueId` 去重（推論）。

### 6.3 路由操作碼 opCode 全表（附錄 14，secondMenu=132）

狀態歸類見 api 文件第 6 節；這裡是原始代碼表。

| 類別 | opCode：說明 |
|---|---|
| 收件 | 50 已收件、51 一票多件子件、54 上門收件、43 收件入倉、655 合作點收件、700 拍照收件、701 一票多件拍照收件、950 快速收件、651 SLC 已攬件、607 代理收件、41 交收件聯 |
| 運輸 | 30 已裝車準備發往、31 到達、302 車輛發車、304 離開經停點、36 封車、10 發車、11 到車、105 航空起飛、106 航空落地、405 船舶離港、406 船舶到港、845 快件交接、46 二程接駁收件、47 二程接駁派件、634 港澳台二程接駁派件、649 代理轉運、656／657 合作點與順豐交接、664 客戶接觸點交接 |
| 派送 | 44 派送途中、204 派件責任交接、880 上門派件、122 加時區域派件出倉、123 正送往順豐店／站、130 到達順豐店／站、630 落地配派件出倉、642 門市上架、643 門市轉移、125 派件至豐巢、126 取消派件取出豐巢、632 儲物櫃交接、678 到達驛站、679 驛站完成派件、658 合作點已派件、676 順 PHONE 車、677 順手派 |
| 簽收 | 80 已簽收、8000 官網可查簽收人、935 外配簽收 |
| 異常／滯留 | 70 異常件、33 滯留件入倉、34 滯留件出倉、833 滯留件入倉、77 中轉滯留、66 中轉批量滯留、611 理貨異常、934 外配異常 |
| 退回／轉寄 | 99 轉寄／退回中（看 `otherInfo`／`extendAttach4`）、631 新單退回、648 已退回／轉寄（新單號）、660 合作點退件給客戶 |
| 清關（跨境） | 14、15、16、17、18、604、605、606、612、613、614、619、620、621、623 |
| 倉儲 | 201、202、205、206、208、646、647、830、831 |
| 第三方 | 626 到轉第三方快遞、627 寄轉第三方快遞、924 第三方路由、98 代理路由信息 |
| 晨配／外配 | 64、65、86、87、921、930、931、932、933 |
| 其他 | 135 信息記錄、140 國際件特殊通知、84 重量複核、75 混建包複核、951 一票多件子件 |

679（驛站完成派件）、935（外配簽收）字面上也像送達，但 api 文件的歸類只把 80 當送達；遇到時先記歷程，等實際出現再決定（推論）。

## 7. 官方來源

除 api 文件第 8 節已列的頁面外，本檔另用到：

- 國際件產品映射碼 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=61
- 海外本地件產品映射碼 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=201
- 增值服務聲明 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=64
- 響應碼 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=72
- 本地化參數 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=229
- Access Token 接口 — https://openapi-portal.sf.global/document?firstMenu=DOC&secondMenu=75
- 國際快遞常見異常響應 — https://openapi-portal.sf.global/question?secondMenu=169
- 關聯 API 指引 — https://openapi-portal.sf.global/document?firstMenu=GUIDE&secondMenu=181
- 異步打印面單／結果查詢 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=89 、https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=90
