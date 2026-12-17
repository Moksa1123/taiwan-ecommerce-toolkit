# 順豐國際開放平台（IUOP）API——台灣件

> Directory edition: reference files and JSON data only, no scripts. Tools under `scripts/`, `examples/` and `tests/` ship in the full edition (npm package `taiwan-logistics-skill`).
> Keys and merchant IDs are set up by the user and passed into the code as parameters; they appear as fake values such as `YOUR_HASH_KEY`. Published sandbox keys are shown as `YOUR_TEST_KEY`; get them from the provider's official docs. Credential-type field names are shown as `<帳密欄位>`.

> **信任程度（照 skill 的 trust 欄）**
> - **實測**：報文加解密格式——已用官方 JS 範例附的已知密文解出（2026-12-15，客戶 ERP 串接）。
> - **官方文件**：網址、報文名稱、簽章演算法、路由操作碼，出自 openapi-portal.sf.global（2026-12-15 擷取）。
> - **實測（ERP 沙盒 2026-12-16）**：沙盒金鑰取得方式、增值服務代碼。
> - **實測（ERP 正式環境 2026-12-16，建完立刻取消）**：產品代碼、公司件必填、取消冪等（取消另在沙盒重測，結果一樣）。
> - **官方文件／順豐業務回信**：路由推送格式、金鑰、重推規則，token，路由查詢審核。推送簽章已用順豐的測試推送驗過（實測 2026-12-17），正式環境的真實貨況推送還沒驗證。
> - **推論／待確認**：其餘標「推論」的流程只對自建假伺服器測過。
>
> 本文件不放任何金鑰、帳號、客戶編碼、月結卡號。官方文件公開的沙盒公用金鑰也不要抄進程式碼庫。
>
> **逐欄位的請求／回應表、產品碼、增值服務碼、回應碼、錯誤碼、opCode 全表**在 [sf-iuop-fields.md](sf-iuop-fields.md)。

## 0. 先釐清：台灣件走 IUOP，不是豐橋

順豐有兩個開放平台：

| 平台 | 網址 | 台灣島內件 |
|---|---|---|
| 豐橋（大陸開放平台） | https://open.sf-express.com | 公開文件的產品類別表有「台灣島內件」 |
| **國際開放平台 IUOP** | https://openapi.sf.global（文件 https://openapi-portal.sf.global） | 公開文件只寫跨境，但**順豐台灣業務窗口發的是 IUOP 帳號**，技術窗口 2026-12-15 回信確認台灣本島件也走「國際快遞業務場景」 |

**實務結論（實測，ERP 正式環境 2026-12-16）**：台灣契約客戶向順豐台灣申請，拿到的是 IUOP 帳號，就照本文件接。客戶 ERP 已在 IUOP 正式環境用 `IUOP_CREATE_ORDER` 建台中→台中的島內件，被受理（建完立刻取消）。只看公開文件會以為要用豐橋，這是常見誤判。實際用哪個產品代碼，以順豐台灣的回覆為準。

另外，IUOP 文件的「海外本地件 API」（Domestic Express）只有馬來西亞、印尼、越南，**不含台灣**（官方文件，附錄 3），台灣件用國際快遞那組 `IUOP_*` 報文。

## 1. 環境

| 項目 | 值 | 信任 |
|---|---|---|
| 沙盒 | `http://api-ifsp-sit.sf.global`（只有 http） | 官方文件 |
| 正式 | `https://api-ifsp.sf.global` | 官方文件 |
| 取 token | `GET /openapi/api/token?appKey=…&appSecret=…` → `apiResultData.accessToken`、`expireIn`（7200 秒） | 官方文件 |
| 業務介面 | `POST /openapi/api/dispatch`（所有報文共用，用 header `msgType` 分） | 官方文件 |
| 憑證 | appKey、appSecret、AES 密鑰（43 字）在開放平台「應用列表 > 詳情」；客戶編碼、月結卡號在 IUOP 後台 | 官方文件 |

沙盒回 `1005`（App is not exist）＝金鑰錯，或順豐還沒把帳號開通「待調試」，要請順豐開。

**沙盒金鑰別從調試工具抄（實測，ERP 沙盒 2026-12-16）**：開放平台「調試工具」畫面上的 appKey／appSecret 是遮罩（中間是 `*`），照抄就回 `1005`。完整的公開測試值在文件「新手指引 → 測試環境授權信息」（`firstMenu=GUIDE&secondMenu=171`）。本 skill 只寫去哪裡找，不抄測試值。

## 2. 加解密與簽章

### 2.1 報文加密（實測：已用官方範例密文解開）

格式和企業微信／微信公眾號的 `WXBizMsgCrypt` 同一套：

```
明文  = 16 字隨機英數 + 4 bytes 大端序「報文 UTF-8 長度」+ 報文 JSON + appKey
補齊  = PKCS7，但補到 32 的倍數（不是 16）
金鑰  = Base64 解碼（43 字 AES 密鑰 + "="）→ 32 bytes
IV    = 金鑰前 16 bytes
演算法 = AES-256-CBC，關掉函式庫的自動補齊
body  = Base64(密文)
```

解密反過來：去補齊 → 讀第 16–19 byte 的長度 → 取報文 → **尾端必須等於自己的 appKey**，不等就拒絕（不會把別人的回應當成自己的）。

常見錯誤：照一般 AES 用 16 位元組 PKCS7（函式庫預設）→ 順豐解不開。

### 2.2 請求簽章（官方文件）

```
signature = hex(SHA-256( sort([token, timestamp, nonce, 密文]).join("") ))   // 小寫
```

排序是一般字串排序（官方 JS 的 `Array.sort`，UTF-16 碼位）。header 帶 `appKey`、`token`、`timestamp`（毫秒）、`nonce`、`signature`、`msgType`、`lang`。`lang` 官方允許值只有 `en`、`zh-CN`、`zh-HK`，**沒有 `zh-TW`**，繁體用 `zh-HK`（官方文件）；送 `zh-HK` 沙盒、正式都正常（實測，ERP 2026-12-16）。

### 2.3 路由推送簽章（官方文件「運單軌跡推送」）

```
sign = Base64( MD5( key + 原始 body + key ) )
```

- 簽章放在推送請求的 header `sign`；key 在測試聯調時由順豐提供，聯調通過後再給正式 key（官方文件）。
- body 是**原始字串**拿去算簽章（先 parse 再序列化會對不上）；內容是 JSON 陣列，每次最多 20 筆（官方文件／順豐業務回信）。
- 接收端回應：`{"code":"0","data":[{"code","msg","trackUniqueId","sfWaybillNo"}]}`，逐筆回報（官方文件／順豐業務回信）。
- sign key **綁客戶編碼**：同一客戶編碼底下的多個應用推到同一個網址。測試、生產各一把 key，要提供兩個推送地址；可以是同一個網址，用 sign 分辨是哪個環境（順豐業務回信）。
- 推送不是後台自助設定：要把接收網址、月結卡號、正式客戶編碼等資料寄給對接客戶經理（抄送 open_intl@sf-express.com），聯調通過才上線；快遞 IUOP 預設只推 50、30、31、80 四個節點（官方文件）。來源 IP 清單只在接收端有防火牆時才需要放行（順豐業務回信）。
- 用**常數時間比對**（例 Node `crypto.timingSafeEqual`、PHP `hash_equals`）。
- **重推**：接收端沒回成功時，順豐每 10 分鐘重推一次，最多 6 次（順豐業務回信 2026-12-17）。所以接收端要能處理重複推送，用 `trackUniqueId` 去重（推論）。
- 聯調實測：順豐從測試環境推一筆（測試環境運單號、測試 key 簽章），客戶 ERP 接收端驗簽通過、回 200（實測 2026-12-17）。
- 推送內容的 `opCode` 有時是數字、有時是字串（推論，實作經驗），解析時一律轉字串再比。

## 3. 回應的兩層結構與錯誤處理

```
外層：{ apiResultCode, apiErrorMsg, apiResultData }
       apiResultCode == 0 才解密 apiResultData
內層（解密後）：{ success, code, msg, data }
       success=false → 業務退件（訊息是順豐原文）
```

| 情況 | 怎麼當 | 信任 |
|---|---|---|
| `apiResultCode` 型別 | 可能是數字也可能是字串，比對前先 `String()` | 推論 |
| 外層 `500`、`504`（系統異常／繁忙）、逾時、斷線、HTTP 5xx | **不確定順豐有沒有收下**，不能當明確退件；停在「送出中」，之後用訂單號查單確認 | 推論 |
| 外層其他碼（`502` 參數錯、`1004` 沒權限…） | 明確沒受理 | 推論 |
| token 失效 | 外層 `500`，訊息 `Access denied, token invalid`（和系統異常同碼，要看訊息）；清快取、重換一次再送 | 官方文件（附錄 13） |
| 內層 `success=false` | 業務退件，可給使用者改資料 | 官方文件 |

**token 要快取**：同一組 appKey 換新 token 後舊的就失效，別台主機或別的行程換過也一樣（官方文件；實測，ERP 沙盒 2026-12-16）。多台主機要共用同一份快取，不要各自換，並提早幾分鐘換；官方另一個做法是每套系統各申請一組金鑰（官方文件）。每日額度依 appKey 分開算（順豐業務回信）。

## 4. 使用的報文（msgType）

| msgType | 用途 | 重點 |
|---|---|---|
| `IUOP_CREATE_ORDER` | 建單 | 回 `sfWaybillNo`、`labelUrl`；`labelUrl` 直接下載就是 PDF，不必再走非同步列印（實測，ERP 沙盒＋正式 2026-12-16） |
| `IUOP_QUERY_ORDER` | 查單 | 用 `customerOrderNo` 或 `sfWaybillNo`；**回應沒有訂單狀態欄位** |
| `IUOP_CANCEL_ORDER` | 取消 | 文件沒列業務錯誤碼；**冪等**，對同一張連打兩次都回 `0`；取消後 `customerOrderNo` 會被改成「原號`_CANCEL_`時間戳」（實測，正式環境＋沙盒 2026-12-16） |
| `IUOP_ASYN_PRINT_ORDER` → `IUOP_ASYN_PRINT_RESULT` | 非同步列印面單 | 先拿 `printRequestId`，再查結果拿 PDF 網址。處理中回 `302028`；查太頻繁（間隔不到約 60 秒）回 `302027`；送出後約 2 分鐘才拿到網址。沙盒拿到的網址（`ibu-print.sit…`）下載回 404 HTML，正式環境未驗證（實測，沙盒 2026-12-16）。所以建單回應有 `labelUrl` 就用它；`labelModeSize` 預設 1＝100×150（另有 0＝100×210），實測出來是 100×150 mm（ERP 沙盒 2026-12-16）；同步版 `IUOP_PRINT_ORDER` 另支援 ZPL |
| `GTS_QUERY_TRACK` | 查路由（貨況，「通用查詢路由」） | 要帶**收件人手機末 4 碼**（`phoneNo`）、一次最多 10 張；正式環境要先在開放平台「關聯 API」送審核（官方文件／順豐業務回信）；平常靠路由推送 |

完整 msgType 清單在「附錄 1. 業務接口編碼列表」（2026-12-15 核對過上表名稱都在）；另有 `IUOP_QUERY_TRACK`（快遞查詢路由）、`IUOP_PRINT_ORDER`（同步打印面單），本次實作沒用。

### 4.1 建單欄位要點（各條標信任；沒標的是推論，依官方欄位說明＋順豐窗口回信）

- **產品代碼（實測，ERP 正式環境 2026-12-16）**：台灣本地宅配用 `interProductCode` = `INT0005`（順豐特快），可受理。`INT0011`、`INT0014` 回 `123296`「該線路暫未開通此產品」；能用哪些代碼看客戶開通了什麼，以順豐回覆為準。
- **公司件一定要帶公司名（實測，ERP 正式環境 2026-12-16）**：`cargoType=2` 時 `senderInfo.company` 必填，不帶回 `124011`「寄件方公司名必填」。
- `customerOrderNo` 不能重複、會印在運單上；`customerOrderNoTwo` 可重複。建議 `customerOrderNo` 用「前綴＋我方單號＋建單時間」，建單時算一次存起來（重新送出沿用），原單號放 `customerOrderNoTwo`。
- 本島件不支援子母件：`parcelQuantity` 只能 1，一單多箱要開多張。
- 沒有冷藏冷凍、不能指定時段或送達日。
- 代收貨款：`addServiceInfoList` 帶 `IN01`（`value` 金額、`valueOne` 月結卡號）；保價 `IN02`，保價金額不能大於申報價值（品項 `amount`）。查單回傳的增值服務代碼和送出時不同：順豐會轉成 `IN25`，還會自己加上 `IN100`、`IN15`；比對時不要拿送出的代碼逐一核對，也不要當成被改單（實測，ERP 沙盒 2026-12-16）。`IN25` 是從哪個代碼轉來的還不確定：那張測試單的保價和申報價值是同一個金額，分不出來。
- 自建系統 `erpCode`／`erpName` 填 `0000`。
- 地址要拆 `regionFirst`（縣市）、`regionSecond`（鄉鎮市區）：見 4.2。
- 手機放 `phoneNo`、市話放 `telNo`。

### 4.2 台灣地址拆縣市／區的陷阱（實作經驗，推論）

先去掉開頭郵遞區號與「台灣／臺灣」，再用「2 字＋市/縣」「1–3 字＋區/鄉/鎮/市」拆。懶惰比對會把**市底下的鎮區、市區**拆錯：

| 地址 | 錯誤結果 | 正確 |
|---|---|---|
| 桃園市平鎮區… | 平鎮 ／ 區… | 平鎮區 |
| 高雄市前鎮區… | 前鎮 ／ 區… | 前鎮區 |
| 臺南市新市區… | 新市 ／ 區… | 新市區 |
| 新竹縣竹北市區運路 | （補「區」就錯） | 竹北市 ／ 區運路 |

規則：只有第一段是「市」、第二段以鎮或市結尾、後面緊接「區」時才把「區」補進第二段；縣底下沒有區，不能吃掉。拆不出來就請使用者補完整地址，不要猜。

## 5. 冪等與取消的判斷（建議，推論）

文件缺兩樣東西：取消、查單都沒列業務錯誤碼；查單回應沒有訂單狀態。所以：

- **建單回 `123052`（客戶訂單號重複）** → 官方建議改用改單（`orderOperateType=5`，同一個 `customerOrderNo`）重送：如果其實已建單成功只是沒收到回應，會正常回傳原單；如果單號真的被別張用過，會報錯（官方文件，常見異常響應）。
- **建單被其他原因明確退件** → 也可以先用 `customerOrderNo` 查單；查得到＝早就收下了（重新送出、兩人同時按），接上原本那張。
- **建單結果不確定**（第 3 節） → 不要自動重建，停在送出中，使用者按重新送出時才走上一條。
- **取消**是冪等的（實測，第 4 節）：重按作廢直接再送一次取消即可，已取消過的也回 `0`，不必先查單判斷。
- **取消被拒** → 再查單：查得到而且 `customerOrderNo` 不是「原號`_CANCEL_`時間戳」＝真的不能取消（例如已收件）；查單也被業務層拒絕（查無）＝順豐沒有這張，可以作廢；查單連不上＝不能當沒有。已取消的單照樣查得到，`customerOrderNo` 已被改名，所以用原號查會查不到，要改用 `sfWaybillNo` 查（推論，依實測的改名行為）。

## 6. 路由操作碼（opCode）歸類

來源：openapi-portal.sf.global「附錄 14. 路由操作碼」。只歸類台灣本島件會遇到、意思明確的；清關、航空、倉儲類只記歷程不改狀態。

| 狀態 | opCode（例） |
|---|---|
| 已收件 | 50、54、43、655、700、950 |
| 轉運中 | 30、31、302、304、36、46、47、634、845、830、831、130、642、643 |
| 派送中 | 44、204、880、122、123、630 |
| 已簽收 | 80 |
| 異常 | 70、33、833、77 |
| 退回中 | 631、648；99 要看子代碼，推送和查詢的編號不同：推送 `otherInfo` 2、46 退回，1、45 轉寄，3 部分攔截；查詢 `extendAttach4` 2、4 退回，1、3 轉寄 |
| 只記歷程 | 8000、135、84、98、51、951 |

歸類原則（建議，推論）：表外的新代碼記警告、不要猜；只有 80 算送達。

## 7. 待順豐確認（2026-12-16 更新）

- 產品代碼：`INT0005` 實測可用（4.1），順豐尚未正式回覆台灣本島件該用哪個代碼。
- 開放平台上客戶編碼顯示國別 CN 是否正確。
- 已解決：token 失效碼（第 3 節，官方附錄 13）；每日額度依 appKey 分開算、推送 sign key 綁客戶編碼（第 2.3、3 節，依順豐業務回信）；取消後的查單行為（第 4 節，實測）；`GTS_QUERY_TRACK` 開通方式（sf-iuop-fields.md 6.1）；建單回的 `labelUrl` 不需登入、直接下載就是 PDF（第 4 節，實測）；推送重推規則（第 2.3 節，順豐業務回信 2026-12-17）。

## 8. 官方來源

- 接入指南（環境、憑證）— https://openapi-portal.sf.global/document?firstMenu=GUIDE&secondMenu=171 、https://openapi-portal.sf.global/document?firstMenu=GUIDE&secondMenu=172
- 創建物流訂單 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=77
- 查詢物流訂單 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=78
- 獲取發貨面單 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=79
- 取消物流訂單 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=80
- 路由查詢 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=145
- 運單軌跡推送 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=92
- 加解密樣例代碼 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=106
- 業務接口編碼列表（msgType）— https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=60
- 路由操作碼附錄 — https://openapi-portal.sf.global/document?firstMenu=API&secondMenu=132
