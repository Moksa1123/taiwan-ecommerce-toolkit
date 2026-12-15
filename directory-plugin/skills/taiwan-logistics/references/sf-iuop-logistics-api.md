# 順豐國際開放平台（IUOP）API——台灣件

> Directory edition: reference files and JSON data only, no scripts. Tools under `scripts/`, `examples/` and `tests/` ship in the full edition (npm package `taiwan-logistics-skill`).
> Keys and merchant IDs are set up by the user and passed into the code as parameters; they appear as fake values such as `YOUR_HASH_KEY`. Published sandbox keys are shown as `YOUR_TEST_KEY`; get them from the provider's official docs. Credential-type field names are shown as `<帳密欄位>`.

> **信任程度（照 skill 的 trust 欄）**
> - **實測**：報文加解密格式——已用官方 JS 範例附的已知密文解出（2026-12-15，客戶 ERP 串接）。
> - **官方文件**：網址、報文名稱、簽章演算法、路由操作碼，出自 openapi-portal.sf.global（2026-12-15 擷取）。
> - **推論／待確認**：其餘流程只對自建假伺服器測過；**沙盒尚未開通**（目前回 1005），產品代碼、token 失效碼、錯誤碼行為都要沙盒驗證。
>
> 本文件不放任何金鑰、帳號、客戶編碼、月結卡號。官方文件公開的沙盒公用金鑰也不要抄進程式碼庫。

## 0. 先釐清：台灣件走 IUOP，不是豐橋

順豐有兩個開放平台：

| 平台 | 網址 | 台灣島內件 |
|---|---|---|
| 豐橋（大陸開放平台） | https://open.sf-express.com | 公開文件的產品類別表有「台灣島內件」 |
| **國際開放平台 IUOP** | https://openapi.sf.global（文件 https://openapi-portal.sf.global） | 公開文件只寫跨境，但**順豐台灣業務窗口發的是 IUOP 帳號**，技術窗口 2026-12-15 回信確認台灣本島件也走「國際快遞業務場景」 |

**實務結論（推論，來源是順豐窗口回信，不是公開文件）**：台灣契約客戶向順豐台灣申請，拿到的是 IUOP 帳號，就照本文件接。只看公開文件會以為要用豐橋，這是常見誤判。實際用哪個平台、哪個產品代碼，以順豐台灣給的帳號與回覆為準。

## 1. 環境

| 項目 | 值 | 信任 |
|---|---|---|
| 沙盒 | `http://api-ifsp-sit.sf.global`（只有 http） | 官方文件 |
| 正式 | `https://api-ifsp.sf.global` | 官方文件 |
| 取 token | `GET /openapi/api/token?appKey=…&appSecret=…` → `apiResultData.accessToken`、`expireIn`（7200 秒） | 官方文件 |
| 業務介面 | `POST /openapi/api/dispatch`（所有報文共用，用 header `msgType` 分） | 官方文件 |
| 憑證 | appKey、appSecret、AES 密鑰（43 字）在開放平台「應用列表 > 詳情」；客戶編碼、月結卡號在 IUOP 後台 | 官方文件 |

沙盒回 `1005`（App is not exist）＝金鑰錯，或順豐還沒把帳號開通「待調試」，要請順豐開。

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

排序是一般字串排序（官方 JS 的 `Array.sort`，UTF-16 碼位）。header 帶 `appKey`、`token`、`timestamp`（毫秒）、`nonce`、`signature`、`msgType`、`lang`（例 `zh-HK`）。

### 2.3 路由推送簽章（官方文件「運單軌跡推送」）

```
sign = Base64( MD5( key + 原始 body + key ) )
```

- 簽章放在推送請求的 header `sign`；key 在測試聯調時由順豐提供，聯調通過後再給正式 key（官方文件）。
- 推送不是後台自助設定：要把接收網址、月結卡號、正式客戶編碼等資料寄給對接客戶經理（抄送 open_intl@sf-express.com），聯調通過才上線；快遞 IUOP 預設只推 50、30、31、80 四個節點（官方文件）。接收端有防火牆要放行文件列的推送 IP。
- 用**常數時間比對**（例 Node `crypto.timingSafeEqual`、PHP `hash_equals`）。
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
| token 失效 | 推論是外層 `"500"` 且訊息含 token；清快取、重換一次再送 | 推論（文件沒寫清楚，待沙盒） |
| 內層 `success=false` | 業務退件，可給使用者改資料 | 官方文件 |

**token 要快取**：同一組 appKey 換新 token 後舊的會失效（別的行程換過也一樣），多行程要共用快取，並提早幾分鐘換。

## 4. 使用的報文（msgType）

| msgType | 用途 | 重點 |
|---|---|---|
| `IUOP_CREATE_ORDER` | 建單 | 回 `sfWaybillNo`、可能有 `labelUrl` |
| `IUOP_QUERY_ORDER` | 查單 | 用 `customerOrderNo` 或 `sfWaybillNo`；**回應沒有訂單狀態欄位** |
| `IUOP_CANCEL_ORDER` | 取消 | 文件沒列業務錯誤碼 |
| `IUOP_ASYN_PRINT_ORDER` → `IUOP_ASYN_PRINT_RESULT` | 非同步列印面單 | 先拿 `printRequestId`，等幾秒再查結果拿 PDF 網址；只有 10×15 標籤（`labelModeSize=1`） |
| `GTS_QUERY_TRACK` | 查路由（貨況，「通用查詢路由」） | 要帶**收件人手機末 4 碼**（`phoneNo`）、一次最多 10 張、要先申請審核；平常靠路由推送 |

完整 msgType 清單在「附錄 1. 業務接口編碼列表」（2026-12-15 核對過上表名稱都在）；另有 `IUOP_QUERY_TRACK`（快遞查詢路由）、`IUOP_PRINT_ORDER`（同步打印面單），本次實作沒用。

### 4.1 建單欄位要點（推論，依官方欄位說明＋順豐窗口回信，未沙盒驗）

- `customerOrderNo` 不能重複、會印在運單上；`customerOrderNoTwo` 可重複。建議 `customerOrderNo` 用「前綴＋我方單號＋建單時間」，建單時算一次存起來（重新送出沿用），原單號放 `customerOrderNoTwo`。
- 本島件不支援子母件：`parcelQuantity` 只能 1，一單多箱要開多張。
- 沒有冷藏冷凍、不能指定時段或送達日。
- 代收貨款：`addServiceInfoList` 帶 `IN01`（`value` 金額、`valueOne` 月結卡號）；保價 `IN02`，保價金額不能大於申報價值（品項 `amount`）。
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

- **建單被明確退件** → 先用 `customerOrderNo` 查單；查得到＝早就收下了（重新送出、兩人同時按），接上原本那張。
- **建單結果不確定**（第 3 節） → 不要自動重建，停在送出中，使用者按重新送出時才走上一條。
- **取消被拒** → 再查單：查得到＝真的不能取消（例如已收件）；查單也被業務層拒絕（查無）＝順豐沒有這張，可以作廢；查單連不上＝不能當沒有。已取消的單查單會回什麼，待沙盒確認。

## 6. 路由操作碼（opCode）歸類

來源：openapi-portal.sf.global「附錄 14. 路由操作碼」。只歸類台灣本島件會遇到、意思明確的；清關、航空、倉儲類只記歷程不改狀態。

| 狀態 | opCode（例） |
|---|---|
| 已收件 | 50、54、43、655、700、950 |
| 轉運中 | 30、31、302、304、36、46、47、634、845、830、831、130、642、643 |
| 派送中 | 44、204、880、122、123、630 |
| 已簽收 | 80 |
| 異常 | 70、33、833、77 |
| 退回中 | 631、648；99 看 `otherInfo`／`extendAttach4`：2、4、46 退回，1、3、45 轉寄 |
| 只記歷程 | 8000、135、84、98、51、951 |

歸類原則（建議，推論）：表外的新代碼記警告、不要猜；只有 80 算送達。

## 7. 待順豐確認（2026-12-15）

- 台灣本島件的產品代碼（`interProductCode`）。
- 開放平台上客戶編碼顯示國別 CN 是否正確。
- 每日 1,500 筆額度、路由推送金鑰，是否和同一客戶的其他系統（例如官網外掛）共用。
- token 失效碼、已取消訂單的查單回應、面單網址需不需要登入。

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
