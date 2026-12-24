# SmilePay Payment API Reference

> 目錄精簡版：只含參考文件與 JSON 資料，不含腳本。文中提到 `scripts/`、`examples/`、`tests/` 的工具在完整版（npm 套件 `taiwan-payment-skill`）。
> 金鑰與商店代號由使用者在自己的系統設定後，以參數傳入程式；文中以 `YOUR_HASH_KEY` 這類假值表示。服務商公開的測試金鑰以 `YOUR_TEST_KEY` 表示，請到該服務商官方文件取得。帳密類欄位以 `<帳密欄位>` 表示。

速買配 (SmilePay) 金流 API 完整參考文件。

> 來源：速買配官方 WooCommerce 外掛兩個世代——
> **1.1.23**（`smilepay-module-for-woocommerce`，單一外掛）與 **4.3.3**（各付款方式分檔：`smilepayatm.php`、`smilepaycredit.php`…，附 ReadMe 修訂日期 2023/03/31）。
> 兩版不一致處逐項註明。速買配規格書需登入商家帳務後台，於左側選單「程式串接說明」取得。
> 另依**速買配客服回覆（2026-09-30）**補正 `Classif` 對照、銀聯檢核碼、測試卡與非公開 API 範圍；回覆中列出的三份 API 文件
> （背景取號 `pay_help_paydc_Background_api.ASP`、標準收款 `pay_help_paydc_api.ASP`、電子發票 `pay_help_paydc_einvoice_api.asp`）
> 位於 `ssl.smse.com.tw/pay_gr/`，未登入會導向商家登入頁。
> 2026-12-24 依**商家後台「程式串接說明」（要登入）**補上 `SmilePay_VerifyCode`、交易狀態查詢、更新商家驗證參數、通知重送與固定 IP 名單。
> 這批內容是整理重點，**都沒有實際呼叫過，也沒收過真實通知**；檢核碼的算法只用官方範例值核對過。

---

## 目錄

1. [基本說明](#基本說明)
2. [API 端點總覽](#api-端點總覽)
3. [環境資訊](#環境資訊)
4. [認證方式](#認證方式)
5. [通用參數](#通用參數)
6. [訂單建立 (取號類)](#訂單建立-取號類)
7. [ATM 虛擬帳號](#atm-虛擬帳號)
8. [超商條碼 (Barcode)](#超商條碼-barcode)
9. [7-11 ibon 代碼繳費](#7-11-ibon-代碼繳費)
10. [全家 FamiPort 代碼繳費](#全家-famiport-代碼繳費)
11. [信用卡 (一次付清)](#信用卡-一次付清)
12. [信用卡分期](#信用卡分期)
13. [銀聯/國際信用卡 (Union)](#銀聯國際信用卡-union)
14. [付款結果通知 (Roturl)](#付款結果通知-roturl)
15. [SmilePay_VerifyCode 檢核碼（HMAC-MD5）](#smilepay_verifycode-檢核碼hmac-md5)
16. [Mid_smilepay 簽章驗證](#mid_smilepay-簽章驗證)
17. [訂單查詢與退款](#訂單查詢與退款)
18. [錯誤代碼](#錯誤代碼)
19. [支付方式對照表](#支付方式對照表)
20. [常見問題排解](#常見問題排解)

---

## 基本說明

**速買配 (SmilePay)** 是台灣老牌金流服務商，提供整合型的收款平台，主要特色：

- 一支 API (`SPPayment.asp`) 涵蓋多種非同步付款方式 (ATM、超商代碼、條碼、ibon、FamiPort)
- 信用卡 / 銀聯卡走另一支 `mtmk_utf.asp` 結帳頁端點
- 回應格式為 **XML** (非 JSON)，需以 `simplexml_load_string` 或同等方式解析
- 通知 (Roturl) 是明碼欄位，附兩個檢核欄位：**`SmilePay_VerifyCode`（HMAC-MD5）** 與 **`Mid_smilepay`（數值加權）**，兩個分開驗
- 部分中文欄位 (`Errdesc`、`Process_time`、`Address`) 可能以 **BIG-5** 編碼回傳，需做轉碼

### 與其他金流的差異

| 特性 | SmilePay | ECPay | NewebPay |
|------|----------|-------|----------|
| 編碼 | UTF-8 (送出) / BIG-5 (部分通知欄位) | UTF-8 | UTF-8 |
| 回應格式 | XML | application/x-www-form-urlencoded | JSON |
| 簽章 | 請求帶 Verify_key；通知驗 SmilePay_VerifyCode 與 Mid_smilepay | SHA256 CheckMacValue | AES + SHA256 |
| 端點分離 | 取號/結帳分兩支 API | 統一 AioCheckOut | 統一 MPG |

---

## API 端點總覽

### 取號 / 訂單建立

| 功能 | 端點 |
|------|------|
| 訂單建立 (ATM/條碼/ibon/FamiPort) | `https://ssl.smse.com.tw/api/SPPayment.asp` |
| 信用卡 / 銀聯 結帳頁 (GET / Form) | `https://ssl.smse.com.tw/ezpos/mtmk_utf.asp` |

### 查詢 / 設定

| 功能 | 端點 |
|------|------|
| 查交易狀態 | `https://ssl.smse.com.tw/api/SPPayment_QueryStatus.asp` |
| 更新商家驗證參數 | `https://ssl.smse.com.tw/api/SPPayment_UpdateMid.asp` |

用法見[訂單查詢與退款](#訂單查詢與退款)。

### 通知端點 (由商店實作，速買配回呼)

| 用途 | 商店端範例路徑 |
|------|----------------|
| 一般取號類付款結果 | `?wc-api=roturl` (WooCommerce 範例) |
| 信用卡 / 銀聯付款結果 | `?wc-api=credit_roturl` |

> **重要**：所有 API 均為 HTTPS。`SPPayment.asp` 採 `application/x-www-form-urlencoded` POST，`mtmk_utf.asp` 同時支援 GET querystring (常用) 與 POST。

---

## 環境資訊

### 測試環境帳號 (官方公開測試參數)

```
Dcvc        : 107
Rvg2c       : 1
Verify_key  : YOUR_TEST_KEY
mid         : 1111
```

> 出處：速買配官方 WooCommerce 外掛 1.1.23 測試模式內建的參數（`admin/class-smilepay-logistic.php`）。正式上線時請改用商店後台核發的 `Dcvc` / `Rvg2c` / `Verify_key` / `mid`。
>
> 2026-12-21 實測：ATM、超商條碼、ibon、FamiPort 取號成功。付款方式與合約期由速買配控制，之後可能被關閉或過期：
>
> | Status | 意思 | 處理 |
> |---|---|---|
> | `-3005` | 速買配沒有開通這個付款方式 | 請速買配開通 |
> | `-3002` | 商家帳號已過期 | 向速買配確認帳號效期 |

### 正式環境

正式環境 URL 與測試環境相同 (`ssl.smse.com.tw`)，差異只在於使用的 `Dcvc` / `Verify_key` 等帳號參數。
申請正式帳號後，請至速買配商店後台 → 金流設定取得實際參數。

### 測試卡號

試用帳號（`Dcvc=107`）發動信用卡交易時，`mtmk_utf.asp` 會導向測試刷卡頁 `ssl.smse.com.tw/PAY_TEST/smilepay_evpos_TestVisa_utf.ASP`，頁面上列出測試卡（SmilePay 客服回覆 2026-09-30；測試頁內容 2026-10-03 查核）：

| 項目 | 值 |
|---|---|
| 卡號 | `1111-1111-1111-1234` |
| 到期日 | `01-18` |
| 末三碼 | `222` |

其他卡號一律以授權失敗處理。

> 2026-12-21 查核：試用帳號的測試刷卡頁顯示「很抱歉，暫停使用」，不再列出測試卡。是否只是暫停、恢復時間未公告；測不了時向速買配客服確認。

---

## 認證方式

SmilePay 並不採用 ECPay 的 SHA256 摘要驗證；而是以「**帳號參數三件組 + 服務端校驗**」進行。

### 1. 帳號驗證 (送出時)

每次呼叫 `SPPayment.asp` / `mtmk_utf.asp` 都需要帶上：

| 欄位 | 說明 | 必填 |
|------|------|------|
| `Dcvc` | 商店代號 | ● |
| `Rvg2c` | 收款銀行代號 / 路由碼 (`1` 為預設) | ● |
| `Verify_key` | 商店驗證金鑰 (32 碼大寫 hex) | ● |

> 三項擇一錯誤即會在 XML 回應的 `Status` 收到非 `1` 的錯誤代碼。

### 2. 通知驗章 (回呼時)

速買配在 Roturl 回呼會帶兩個檢核欄位，商家要各自重算後比對，避免假通知：

| 欄位 | 算法 | 說明 |
|------|------|------|
| `SmilePay_VerifyCode` | [HMAC-MD5](#smilepay_verifycode-檢核碼hmac-md5) | 金鑰含 `Verify_key`，強度較高，優先驗 |
| `Mid_smilepay` | [數值加權](#mid_smilepay-簽章驗證) | 結果最多 3 位數字，容易被猜中，不適合單獨當依據 |

兩個欄位並存、分開驗。**`SmilePay_VerifyCode` 驗失敗就拒收，不可改用 `Mid_smilepay` 放行。**

### 3. 固定 IP 名單（選用）

商家後台「API 安全性設定」可登記自己的主機 IP（2026-12-24 後台說明，未實測）：

| 項目 | 內容 |
|------|------|
| 數量 | 最多 3 個固定 IP |
| 影響的 API | `SPPayment.asp`、`C2CPayment.asp`、`C2CPaymentU.asp`，含 `/api_test/` 底下的 |
| 不在名單 | 請求被擋；同一 IP 在 10 分鐘內被擋 5 次，會暫停連線速買配所有服務 |
| 誰能改 | 只有主帳號，要經 Email 驗證 |

- 主機沒有固定出口 IP（浮動 IP、多數 serverless 平台）就不要設，否則取號會中斷
- 換主機、加機器之前先更新名單；取號突然全部失敗時，先查出口 IP 是否還在名單內
- 這份名單管的是「商家呼叫速買配」，不能用來驗證「速買配送來的通知」

### 安全性建議

- `Verify_key`、`Dcvc` 僅可保存於後端，**不要寫進前端 JS**
- Roturl 必須 HTTPS；有 `SmilePay_VerifyCode` 就一定要驗，`Mid_smilepay` 也一律驗證
- 訂單金額需以「成立訂單時保存的金額」為準，不可信賴回呼裡的 `Amount`

---

## 通用參數

以下為 `SPPayment.asp` 取號類請求共用的欄位。所有金額為整數新台幣 (TWD)，不可有小數。

### 必填欄位

| 參數 | 類型 | 長度 | 說明 |
|------|------|------|------|
| `Dcvc` | String | 7 | 商店代號 |
| `Rvg2c` | String | 1 | 收款銀行 / 路由 |
| `Verify_key` | String | 32 | 驗證金鑰 |
| `Pay_zg` | String | 2 | 付款方式代碼 (見[支付方式對照表](#支付方式對照表)) |
| `Data_id` | String | 20 | 商店訂單編號 (需唯一) |
| `Amount` | Integer | - | 訂單金額 (整數) |
| `Pur_name` | String | 20 | 訂購人姓名 (UTF-8) |
| `Mobile_number` | String | 15 | 訂購人手機 |
| `Email` | String | 60 | 訂購人 Email |

### 選填 / 條件必填

| 參數 | 類型 | 長度 | 說明 |
|------|------|------|------|
| `Tel_number` | String | 15 | 市話 (常以手機帶入) |
| `Address` | String | 100 | 收件地址 (UTF-8) |
| `od_sob` | String | 49 | 商品名稱 / 品項摘要 (`product*qty｜...`) |
| `Deadline_date` | String | 10 | 繳費期限 `YYYY/MM/DD` (條碼/ATM/ibon/FamiPort 必填) |
| `Roturl` | String | 200 | 付款結果通知網址 (商家端) |
| `Roturl_status` | String | 30 | 通知狀態識別字串 (商家自訂，例如 `woook1.1.23`) |
| `Remark` | String | 100 | 訂單備註 |
| `Invoice_num` | String | 20 | 發票買受人統編 / 載具 (報表匯出用) |

### 訂單編號 (`Data_id`) 注意事項

- 僅允許英數字
- 同一個 Dcvc 下不可重複
- 當前訂單若取號失敗，可使用同一筆 `Data_id` 重打；若已成功取號則需換新編號

### 商品名稱 (`od_sob`) 注意事項

- WooCommerce 模組以 `品名*數量｜品名*數量` 串接，超出長度截斷
- 4.3.3 的取號類（ATM／條碼／ibon／FamiPort）`od_sob` 直接帶訂單編號；信用卡帶 `品名*數量,` 串接並截 49 字元
- 取號類 (`SPPayment.asp`) 限制 **45 個字元**
- 結帳頁 (`mtmk_utf.asp`) 限制 **49 個字元**
- 中文以 UTF-8 計算，建議事先 `mb_substr` 截斷避免亂碼

---

## 訂單建立 (取號類)

### 流程

```
┌─────────┐  POST application/x-www-form-urlencoded  ┌─────────┐
│  商店   │ ───────────────────────────────────────▶ │ SmilePay│
│         │           Verify_key + Pay_zg            │         │
└─────────┘                                          └─────────┘
     ▲                                                    │
     │              XML <SmilePay>...</SmilePay>          │
     └────────────────────────────────────────────────────┘
```

### 共用回應 (XML)

成功時 HTTP 200，body 為 XML：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SmilePay>
  <Status>1</Status>
  <Desc>OK</Desc>
  <Data_id>20260507001</Data_id>
  <SmilePayNO>2401234567</SmilePayNO>
  <Amount>1500</Amount>
  <PayEndDate>2026/05/14</PayEndDate>
  <!-- 依 Pay_zg 不同還會有：AtmBankNo / AtmNo / Barcode1~3 / IbonNo / FamiNO -->
</SmilePay>
```

### 共用回應欄位

| 欄位 | 說明 |
|------|------|
| `Status` | `1` = 成功；其他為錯誤碼 |
| `Desc` | 處理結果描述 (錯誤時為錯誤訊息) |
| `Data_id` | 商店訂單編號 (原值回傳) |
| `SmilePayNO` | 速買配金流追蹤碼 (10 碼) |
| `Amount` | 訂單金額 |
| `PayEndDate` | 繳費期限 |

### 失敗時的處理

當 `Status != 1` 時，建議：

1. 將該訂單標記為 `failed`
2. 訂單備註寫入 `Status` + `Desc`
3. 不要重發 (避免重複扣 API 配額)

```python
import requests
import xml.etree.ElementTree as ET

resp = requests.post(
    "https://ssl.smse.com.tw/api/SPPayment.asp",
    data=post_data,
    timeout=30,
)
root = ET.fromstring(resp.text)
status = root.findtext("Status")
desc = root.findtext("Desc")

if status != "1":
    raise RuntimeError(f"SmilePay 取號失敗：{status} / {desc}")
```

---

## ATM 虛擬帳號

### Pay_zg 設定

```
Pay_zg = 2
```

### 額外欄位

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `Deadline_date` | String | ● | 繳費期限 `YYYY/MM/DD`，最大 720 天 |

> 1.1.23：設定值不是小於 720 的數字時，用「下單日 + 7 天」。
> 4.3.3：設定天數不在範圍時送出空的 `Deadline_date`；回傳 `PayEndDate` 為 ` 23:59:59`（無日期）時，外掛顯示為「無繳費期限」（`smilepayatm.php` `thankyou_page`）。

### ATM 回應欄位

| 欄位 | 說明 |
|------|------|
| `AtmBankNo` | 銀行代碼 (3 碼) |
| `AtmNo` | 虛擬帳號 (14~16 碼) |
| `Amount` | 應繳金額 |
| `PayEndDate` | 繳費期限 |
| `SmilePayNO` | 金流追蹤碼 |

### 範例 Request

```
POST /api/SPPayment.asp HTTP/1.1
Host: ssl.smse.com.tw
Content-Type: application/x-www-form-urlencoded

Dcvc=107&Rvg2c=1&Verify_key=YOUR_TEST_KEY
&Pay_zg=2&Pur_name=%E7%8E%8B%E5%B0%8F%E6%98%8E
&Mobile_number=0912345678&Email=test%40example.com
&Data_id=ORD20260507001&od_sob=%E5%95%86%E5%93%81A*1
&Amount=1500&Deadline_date=2026/05/14
&Roturl=https%3A%2F%2Fshop.example.com%2Fcallback%2Froturl
&Roturl_status=woook1.1.23
```

### 範例 Response

```xml
<SmilePay>
  <Status>1</Status>
  <Desc>OK</Desc>
  <Data_id>ORD20260507001</Data_id>
  <SmilePayNO>2410287654</SmilePayNO>
  <AtmBankNo>012</AtmBankNo>
  <AtmNo>9221234567890123</AtmNo>
  <Amount>1500</Amount>
  <PayEndDate>2026/05/14</PayEndDate>
</SmilePay>
```

### 金額限制 (一般商家設定)

- 最低：8 元 (模組預設)
- 最高：20,000 元 (模組預設)
- 實際上限請依速買配後台、收款銀行規範

---

## 超商條碼 (Barcode)

### Pay_zg 設定

```
Pay_zg = 3
```

可至 7-11、全家、萊爾富、OK 四大超商列印條碼繳費。

### 額外欄位

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `Deadline_date` | String | ● | 繳費期限 `YYYY/MM/DD`；1.1.23 限 < 50 天（設定預設 7，超出範圍改用 50），4.3.3 限 1–50 天（超出範圍改用 50） |

### Barcode 回應欄位

| 欄位 | 說明 |
|------|------|
| `Barcode1` | 第 1 段條碼 |
| `Barcode2` | 第 2 段條碼 |
| `Barcode3` | 第 3 段條碼 |
| `Amount` | 應繳金額 |
| `PayEndDate` | 繳費期限 |
| `SmilePayNO` | 金流追蹤碼 |

### 顯示繳費單

商家通常會以三段條碼產出可列印的繳費單頁面，必填欄位：

- `barcode1` / `barcode2` / `barcode3`
- `pay_end_date` (`YYYY/MM/DD`)
- `customer_hotline` (商家客服電話，貼條碼用)
- `amount`、`order_id`、`products`

### 金額限制

- 最低：8 元
- 最高：20,000 元 (各大超商限制)

---

## 7-11 ibon 代碼繳費

### Pay_zg 設定

```
Pay_zg = 4
```

於 7-11 ibon 機台或 LifeET 輸入代碼繳費。

### 額外欄位

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `Deadline_date` | String | ● | 繳費期限 `YYYY/MM/DD`；1.1.23 限 < 7 天、4.3.3 限 < 6 天，超出範圍兩版都改用 6 天 |

### ibon 回應欄位

| 欄位 | 說明 |
|------|------|
| `IbonNo` | ibon 繳費代碼 |
| `Amount` | 應繳金額 |
| `PayEndDate` | 繳費期限 |
| `SmilePayNO` | 金流追蹤碼 |

### 金額限制

- 最低：8 元
- 最高：20,000 元

---

## 全家 FamiPort 代碼繳費

### Pay_zg 設定

```
Pay_zg = 6
```

於全家 FamiPort 機台 (亦可在 LifeET) 輸入代碼繳費。

### 額外欄位

| 參數 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `Deadline_date` | String | ● | 繳費期限 `YYYY/MM/DD`；1.1.23 限 < 7 天、4.3.3 限 < 6 天，超出範圍兩版都改用 6 天 |

### FamiPort 回應欄位

| 欄位 | 說明 |
|------|------|
| `FamiNO` | FamiPort 繳費代碼 |
| `Amount` | 應繳金額 |
| `PayEndDate` | 繳費期限 |
| `SmilePayNO` | 金流追蹤碼 |

### 金額限制

- 最低：8 元
- 最高：20,000 元

---

## 信用卡 (一次付清)

### 端點與流程

信用卡並非 API 取號，而是 **將消費者導向 SmilePay 結帳頁**：

```
GET https://ssl.smse.com.tw/ezpos/mtmk_utf.asp?Dcvc=...&Pay_zg=1&Data_id=...
```

商店端流程：

1. 後端組好參數 → `http_build_query` 產生 querystring
2. 將 querystring 接到 `mtmk_utf.asp?` 後
3. 把網址當成 redirect URL 回傳給前端 (例如 WooCommerce `process_payment` 回 `redirect`)
4. 消費者於 SmilePay 頁面輸入卡號、3D 驗證
5. 結束後 SmilePay 以 querystring 帶結果到 `Roturl`

### Pay_zg 設定

```
Pay_zg = 1
```

### 必填欄位 (mtmk_utf.asp)

| 欄位 | 說明 |
|------|------|
| `Dcvc` / `Rvg2c` / `Verify_key` | 帳號驗證 |
| `Pay_zg` | `1` |
| `Pur_name` | 持卡人姓名 (UTF-8) |
| `Mobile_number` / `Tel_number` | 聯絡電話 |
| `Email` | Email |
| `Address` | 帳單地址 (建議帶) |
| `Data_id` | 商店訂單編號 |
| `od_sob` | 商品名稱 (49 字內) |
| `Amount` | 整數金額 |
| `Roturl` | 付款結果 URL，可附 querystring (如 `?Payment_title=...`) |
| `Roturl_status` | 通知識別字串 |
| `Remark` | 備註 |
| `Invoice_num` | 發票統編 / 載具 |

### 結帳頁 redirect 範例

```python
from urllib.parse import urlencode

base = "https://ssl.smse.com.tw/ezpos/mtmk_utf.asp"
params = {
    "Dcvc": "107",
    "Rvg2c": "1",
    "Verify_key": "YOUR_TEST_KEY",
    "Pay_zg": "1",
    "Pur_name": "王小明",
    "Mobile_number": "0912345678",
    "Email": "test@example.com",
    "Data_id": "ORD20260507002",
    "od_sob": "商品A*1",
    "Amount": 1500,
    "Roturl": "https://shop.example.com/wc-api/credit_roturl?Payment_title=信用卡",
    "Roturl_status": "woook1.1.23",
}
redirect_url = f"{base}?{urlencode(params)}"
```

### 信用卡通知 (`credit_roturl`) 額外欄位

| 欄位 | 說明 |
|------|------|
| `Classif` | `A` = 刷卡（完整對照見 [Classif 通知類型](#classif-通知類型)） |
| `Response_id` | `1` = 成功；其他為失敗 |
| `Smseid` | 速買配金流追蹤碼 |
| `Amount` | 授權金額 |
| `Process_date` | 授權日期 |
| `Process_time` | 授權時間 (可能是 BIG-5) |
| `Address` | 帳單地址 (BIG-5) |
| `Errdesc` | 失敗原因 (BIG-5) |
| `Payment_title` | 付款方式名稱 (商店帶入後再回傳) |
| `Mid_smilepay` | 校驗碼 (見[Mid_smilepay 簽章驗證](#mid_smilepay-簽章驗證)) |

### 成功判斷

```python
if classif == "A" and response_id == "1" and amount == order.total:
    order.status = "processing"  # 授權成功
else:
    order.status = "failed"
```

> 模組以 `Amount == 訂單金額` 為通過條件，金額若不符會落入失敗分支，避免被改價攻擊。

**兩版外掛差異**

- 結帳頁是瀏覽器轉址，兩版都把 `Verify_key` 放在 querystring，消費者可在網址列看到（4.3.3 `smilepaycredit.php` `credit_create_order`；1.1.23 `class-smilepay-payment-base.php`）。4.3.3 的銀聯轉址則不帶 `Verify_key`（`smilepayunion.php` `thankyou_page`）。
- `mtmk_utf.asp` 目前不需要 `Verify_key`，但日後版本將要求帶入，串接時應先預留（SmilePay 客服回覆 2026-09-30）。
- 1.1.23 的 `credit_roturl` 會驗 `Mid_smilepay`；**4.3.3 的 `credit_roturl` 不驗**，只比對金額。自行實作時一律驗章。
- 4.3.3 沒有分期；`Stage` 只見於 1.1.23。
- `credit_roturl` 處理完即 `wp_redirect` 到訂單完成頁（兩版相同），代表它同時是消費者的返回網址。

---

## 信用卡分期

### Pay_zg 設定

```
Pay_zg = 1   ← 與一次付清相同
Stage  = 3   ← 額外帶入分期數
```

### 額外欄位

| 欄位 | 類型 | 必填 | 說明 |
|------|------|------|------|
| `Stage` | Integer | ● | 分期期數，常見 `3 / 6 / 12 / 18 / 24` |

### 分期支援

模組預設提供：

- 3 期
- 6 期
- 12 期
- 18 期
- 24 期

> 實際支援期數視速買配與發卡銀行協議；若送出未開通的期數，速買配結帳頁會擋下並回失敗 `Errdesc`。

### 範例

```python
params = {
    # 與信用卡相同
    "Dcvc": "107", "Rvg2c": "1", "Verify_key": "...",
    "Pay_zg": "1",
    "Stage": 6,                # ← 6 期
    "Data_id": "ORD20260507003",
    "Amount": 12000,
    # ...
}
redirect_url = "https://ssl.smse.com.tw/ezpos/mtmk_utf.asp?" + urlencode(params)
```

### 注意事項

- 分期下單建議設最低消費金額 (模組預設 8，但實務上多為 1,000 元以上才符合銀行政策)
- 銀聯卡不支援分期
- 同一筆訂單僅能擇一：一次付清 / 分期

---

## 銀聯/國際信用卡 (Union)

### Pay_zg 設定

```
Pay_zg = 11
```

### 端點

走 `mtmk_utf.asp` (與信用卡相同)，差別只在 `Pay_zg=11`。

### 欄位

與[信用卡 (一次付清)](#信用卡-一次付清) 相同，**不支援 `Stage` 分期**。

### 注意事項

- 銀聯卡需向 SmilePay 申請開通
- 部分銀聯卡會走國際 3D Secure 驗證，回傳時間較長
- `Errdesc` 可能以 BIG-5 編碼，務必轉碼後才寫入訂單備註

**4.3.3 的銀聯通知**（`smilepay_respond.php` `smilepay_respond`）

- 通知帶 `Classif=A` 與 **`Foreign=U`**，以此區分銀聯與一般信用卡
- 失敗通知為 `Amount=0` 且 `Response_id=0`；成功為 `Response_id=1`
- 失敗通知驗 `Mid_smilepay` 時，金額用**訂單金額**而不是通知的 `0`：SmilePay 客服回覆 2026-09-30確認「無論交易成功或失敗，`Mid_smilepay` 均以訂單金額計算」。4.3.3 的做法正確，1.1.23 一律用通知的 `Amount` 是錯的
- ReadMe：銀聯非即時回傳，約 5～20 分鐘後才會收到結果

---

## 付款結果通知 (Roturl)

SmilePay 在消費者完成付款 (取號類) 或刷卡 (信用卡 / 銀聯) 後，會以 **GET / POST** 帶 querystring 通知商家。

### 通知通道

| 付款方式 | 觸發時機 | 推薦對應 endpoint |
|----------|----------|-------------------|
| ATM | 入帳成功後 | `?wc-api=roturl` |
| 條碼 / ibon / FamiPort | 超商繳費後 | `?wc-api=roturl` |
| 信用卡 / 分期 | 結帳頁授權結束後 | `?wc-api=credit_roturl` |
| 銀聯 | 結帳頁授權結束後 | `?wc-api=credit_roturl` |

### 取號類通知 (`roturl`) 欄位

| 欄位 | 說明 |
|------|------|
| `Classif` | 通知類型 (見下表) |
| `Data_id` | 商店訂單編號 |
| `Smseid` | 速買配金流追蹤碼 |
| `Amount` | 入帳金額 |
| `Process_date` | 入帳日期 `YYYY/MM/DD` |
| `Process_time` | 入帳時間 `HH:MM:SS` (可能 BIG-5) |
| `Mid_smilepay` | 校驗碼（數值加權） |
| `SmilePay_VerifyCode` | 檢核碼（HMAC-MD5，32 位大寫十六進位）；不帶的情況見[下方](#smilepay_verifycode-檢核碼hmac-md5) |

### Classif 通知類型

官方對照（SmilePay 客服回覆 2026-09-30）：

| 值 | 交易方式 |
|----|------|
| `A` | 刷卡（4.3.3 外掛以 `Foreign=U` 區分銀聯） |
| `B` | 虛擬帳號 |
| `C` | 超商代收 |
| `D` | CVS 代碼繳費 |
| `E` | 7-11 ibon |
| `F` | FamiPort |
| `L` | LifeET |
| `O` | 黑貓貨到收現 |
| `P` | 黑貓宅配 |
| `Q` | 黑貓逆物流 |
| `T` | C2C 取貨付款 |
| `U` | C2C 純取貨 |
| `V` | B2C 取貨付款 |
| `W` | B2C 純取貨 |
| `R` | C2B 客付 |
| `S` | C2B 場付 |

> 4.3.3 外掛（`smilepay_respond.php` `smilepay_respond`）只處理 `A`/`B`/`C`/`D`/`E`/`F`/`T`/`V`/`O`，其中 `D` 未對應任何付款模組。
> 1.1.23 對 `T`、`O` 直接改為 completed，其餘改為 processing；4.3.3 對 `T` 改為 completed，其餘 processing。

### 商店回應格式

成功處理後須回應一個指定字串，例如：

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<Roturlstatus>woook1.1.23</Roturlstatus>
```

回應的字串需與商家在送出訂單時填的 `Roturl_status` 一致；速買配收到對應字串後即視為通知成功，否則會重送。

重送規則（商家後台說明 2026-12-24，未實測）：最多 8 次，任何一次回對就停。

| 第幾次 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 間隔 | 立即 | 60 秒 | 5 分 | 15 分 | 30 分 | 60 分 | 90 分 | 180 分 |

- 同一筆會收到多次，用 `Smseid` 去重；已處理過的通知直接回同一個成功字串，不要重複入帳
- 8 次都沒回對就不會再送，要自己用 `SPPayment_QueryStatus.asp` 補查

4.3.3 送出 `Roturl_status=woook`，成功時回 `<Roturlstatus>woook</Roturlstatus>`（1.1.23 為 `woook1.1.23`），兩版都遵守這個對應。

### 失敗訊息範例

```
<Roturlstatus>無Classif!!</Roturlstatus>           ← 缺欄位
<Roturlstatus>金額有小數點!!</Roturlstatus>         ← 金額異常
<Roturlstatus>未付款或金額為0</Roturlstatus>        ← 金額為空
<Roturlstatus>查無訂單!!</Roturlstatus>             ← Data_id 找不到
<Roturlstatus>Mid_smilepay不符合!!</Roturlstatus>   ← 簽章驗證失敗
```

### 通知處理檢查清單

- [ ] 必要欄位都存在 (`Classif` / `Data_id` / `Amount` / `Smseid` / `Mid_smilepay`)
- [ ] `Amount` 是整數 (沒有小數)
- [ ] 訂單存在且尚未進入「處理中 / 已完成」
- [ ] 有帶 `SmilePay_VerifyCode` 時重新計算後相符；不符就拒收，不看 `Mid_smilepay`
- [ ] `Mid_smilepay` 重新計算後相符
- [ ] 沒帶 `SmilePay_VerifyCode` 時，用 `SPPayment_QueryStatus.asp` 反查後才入帳
- [ ] 入帳金額 = 原訂單金額 (信用卡分支特別重要)
- [ ] BIG-5 欄位轉成 UTF-8 後再儲存

---

## SmilePay_VerifyCode 檢核碼（HMAC-MD5）

> 來源：速買配商家後台「程式串接說明」（要登入，2026-12-24 查閱）。算法以官方範例值核對過，**還沒收過真實通知**。

付款通知和物流狀態通知都會帶這個欄位，物流的日期取法不同，見物流 skill 的速買配文件。

### 計算方式

| 步驟 | 內容 |
|------|------|
| 1. 金鑰 | `Verify_key`、半形冒號、4 位數的商家驗證參數，三段直接相接 |
| 2. 訊息 | JSON 陣列，依序放 `Smseid`、`Amount`、`Process_date` 三個**字串**，中間不留空白 |
| 3. 結果 | HMAC-MD5，轉成 32 位大寫十六進位 |

- 商家驗證參數就是下一節的 `mid`，在後台「基本資料管理」設定；開頭的 `0` 要保留，所以用字串存
- `Amount` 是整數字串，不補零、不加千分位、不帶小數，但在 JSON 裡要加引號
- `Process_date` 收到的是 `YYYY/MM/DD`，計算前改成 8 碼 `YYYYMMDD`

### Python 實作

<!-- verify: smilepay-verifycode -->
```python
import hashlib
import hmac
import json
import re


def calc_verify_code(verify_key: str, mid: str, smseid: str, amount, process_date: str) -> str:
    """計算 SmilePay_VerifyCode；mid 是後台的商家驗證參數（4 位數字）"""
    if not verify_key or not smseid or not re.fullmatch(r'[0-9]{4}', mid):
        raise ValueError('Verify_key、Smseid 不可空白，商家驗證參數要 4 位數字')
    if not re.fullmatch(r'0|[1-9][0-9]*', str(amount)):
        raise ValueError('Amount 要是整數')
    if not re.fullmatch(r'[0-9]{8}|[0-9]{4}/[0-9]{2}/[0-9]{2}', process_date):
        raise ValueError('Process_date 要是 YYYY/MM/DD 或 YYYYMMDD')
    message = json.dumps([smseid, str(amount), process_date.replace('/', '')],
                         separators=(',', ':'), ensure_ascii=False)
    key = f'{verify_key}:{mid}'.encode('utf-8')
    return hmac.new(key, message.encode('utf-8'), hashlib.md5).hexdigest().upper()


def check_verify_code(form: dict, verify_key: str, mid: str):
    """True 通過；False 要拒收；None 是通知沒帶這個欄位"""
    received = form.get('SmilePay_VerifyCode')
    if received is None:
        return None
    try:
        expected = calc_verify_code(verify_key, mid, form['Smseid'], form['Amount'], form['Process_date'])
    except (KeyError, ValueError):
        return False
    return hmac.compare_digest(expected.encode('utf-8'), received.encode('utf-8'))
```

### 驗證結果怎麼處理

| 結果 | 處理 |
|------|------|
| 通過 | 接著驗 `Mid_smilepay`，再比對訂單與金額 |
| 不符 | 拒收並記錄。**不可改驗 `Mid_smilepay` 放行** |
| 沒帶欄位 | 只能驗 `Mid_smilepay`；另用 `SPPayment_QueryStatus.asp` 反查確認後才入帳 |

### 什麼時候不帶或不能用

- 在商家後台**手動回傳**的付款通知不帶這個欄位
- 商家**沒有設定驗證參數**時，這個欄位無效；上線前先到後台設好
- 更換驗證參數後，**舊訂單仍用舊值計算**，新值只用在之後建立的訂單。建單時把當時的值跟訂單一起存

### 待確認

- 刷卡失敗通知用 `0` 還是訂單金額計算：官方範例程式用收到的 `Amount`（失敗時為 `0`），文件沒有明寫。注意 `Mid_smilepay` 不論成敗都用訂單金額，兩者可能不同

---

## Mid_smilepay 簽章驗證

`Mid_smilepay` 是 SmilePay 防止假通知的數值校驗碼，和上一節的 `SmilePay_VerifyCode` 並存。演算法取自 SmilePay 官方 WooCommerce 外掛
1.1.23 的 `check_mid()`，並以其原始碼產生的標準答案驗證（`tests/vectors/smilepay.json`）。

### 演算法

1. 取 `Smseid` 末 4 碼（PHP `substr($smseid, -4, 4)`）→ `r1 r2 r3 r4`；
   非數字、或 `Smseid` 不足 4 碼時**缺少的後段**，都以 `9` 取代
2. `Amount` 補零至 8 碼 (左補) → `str1`
3. 串接：`str = mid + str1 + r1 + r2 + r3 + r4` (16 碼，mid 為 4 碼)
4. 將 16 碼依索引切：偶數位 (0,2,4...14) 加總為 `even`，奇數位 (1,3,5...15) 加總為 `odd`
5. `Mid_smilepay = even * 9 + odd * 3`

### Python 實作

<!-- verify: smilepay-mid -->
```python
import hmac


def calc_mid_smilepay(mid: str, amount: int, smseid: str) -> int:
    """計算 SmilePay Mid_smilepay 校驗碼（與官方外掛 check_mid() 相同）"""
    r_all = (smseid or '')[-4:]
    # 不足 4 碼時是「後面」缺位補 9；只接受 ASCII 數字（PHP is_numeric 不認其他 Unicode 數字）
    r = [r_all[i] if i < len(r_all) and r_all[i] in '0123456789' else '9' for i in range(4)]
    s = f"{mid}{str(amount).zfill(8)}{''.join(r)}"
    if len(s) != 16:
        raise ValueError('mid 必須為 4 碼')
    even = sum(int(s[i]) for i in range(0, 16, 2))
    odd = sum(int(s[i]) for i in range(1, 16, 2))
    return even * 9 + odd * 3


def verify_callback(mid, amount, smseid, mid_smilepay_received) -> bool:
    return hmac.compare_digest(str(calc_mid_smilepay(mid, amount, smseid)), str(mid_smilepay_received))
```

### 注意

- `mid` 為商家的「金流 mid」，也就是後台「基本資料管理」的商家驗證參數（4 位數字）；測試模式為 `1111`
- 若商店尚未設定 `mid`，模組會跳過驗章 → 上線前**務必填入**
- 一旦驗章失敗，回應 `<Roturlstatus>Mid_smilepay不符合!!</Roturlstatus>` 並結束處理

---

## 訂單查詢與退款

- `SPPayment_Modify.asp` **不是對外公開的 API**，速買配不提供其規格（SmilePay 客服回覆 2026-09-30）。外掛兩版都未使用。
- 退款沒有公開的 API，到商家後台處理。

以下兩支依商家後台說明整理（要登入，2026-12-24），**都沒有實際呼叫過**。

### 查交易狀態：SPPayment_QueryStatus.asp

以前「回送到 Roturl、要求再送一次通知」的查法已停用，改用這支主動查。

```
POST https://ssl.smse.com.tw/api/SPPayment_QueryStatus.asp
```

| 參數 | 必填 | 說明 |
|------|------|------|
| `Dcvc` | ● | 商店代號 |
| `Rvg2c` | ● | 參數碼 |
| `Verify_key` | ● | 驗證金鑰 |
| `Data_id` | △ | 商店訂單編號；和 `Smseid` 擇一 |
| `Smseid` | △ | 速買配追蹤碼；和 `Data_id` 擇一 |

- 回應是 XML。成功時的欄位和付款通知相同；失敗時 `Status` 為 `0`，另帶 `ErrorCode`、`ErrorMsg`
- 也接受 GET，但 `Verify_key` 會留在網址和存取紀錄，請用 POST
- 適合用在沒收到通知、通知沒帶 `SmilePay_VerifyCode`、對帳時確認單筆；不要短時間輪詢
- **待確認**：還沒付款時回什麼、`ErrorCode` 有哪些值，官方都沒寫。看不懂的回應一律當作未付款，不要入帳

### 更新商家驗證參數：SPPayment_UpdateMid.asp

更新 `Mid_smilepay` 和 `SmilePay_VerifyCode` 計算用的 4 位數字。

```
POST https://ssl.smse.com.tw/api/SPPayment_UpdateMid.asp
```

| 參數 | 必填 | 說明 |
|------|------|------|
| `Dcvc` | ● | 商店代號 |
| `Rvg2c` | ● | 參數碼 |
| `Verify_key` | ● | 驗證金鑰 |
| `Mid_smilepay` | ● | 新的商家驗證參數，剛好 4 位數字，保留開頭的 `0` |

- 回應是 XML：`Status` 為 `1`、`Desc` 為 `OK` 代表成功；負數見[錯誤代碼](#錯誤代碼)
- 只收 POST；只能更新，不能查目前的值
- **只對更新之後建立的訂單生效**。更新前的訂單，通知仍用舊值計算，接收端要依訂單取對應的值
- 拿到 `Verify_key` 的人就能改這個值，金鑰外洩時兩種檢核都會失效

---

## 錯誤代碼

XML 回應的 `Status`：**只有 `1` 代表成功**（官方 WooCommerce 模組 1.1.23 即以 `Status == "1"` 判斷取號成功，失敗時顯示 `Status` 與 `Desc`）。

> 速買配未公開金流錯誤代碼表，官方模組也只判斷 `1`。
> 收到非 `1` 時請以 `Desc` 文字判斷並完整記錄；需要代碼表請向速買配技術窗口索取。

錯誤回應同樣是 XML，`Status` 為負數。例：不帶參數呼叫 `SPPayment.asp`（2026-11-17 實測）：

```xml
<?xml version="1.0" encoding="utf-8" ?><SmilePay><Status>-2003</Status><Desc>Pay_zg Error</Desc><Rvg2c></Rvg2c><Dcvc></Dcvc><SmilePayNO></SmilePayNO><PayEndDate></PayEndDate><Data_id></Data_id><Amount>0</Amount></SmilePay>
```

### SPPayment_UpdateMid.asp 錯誤碼

來源：商家後台說明（要登入，2026-12-24），未實測。

| Status | Desc | 意思 | 處理 |
|--------|------|------|------|
| `-2001` | `Dcvc or Rvg2c or Verify_key Error` | 三個參數有缺，或 `Dcvc`、`Rvg2c` 不是數字 | 補齊參數 |
| `-2002` | `Verify_key is Error` | `Verify_key` 錯誤 | 核對後台的金鑰 |
| `-2007` | `Mid_smilepay Error` | 新值不是剛好 4 位數字 | 改成 4 位數字，前後不要有空白 |
| `-2020` | `Request method must be POST` | 沒有用 POST | 改用 POST，參數放 body |
| `-3001` | `Dcvc Fail` | 找不到商家帳號，或帳號已停用 | 核對 `Dcvc`、`Rvg2c`，仍不行就洽速買配 |
| `-9998` | `Server Unknown` | 速買配端處理失敗 | 稍後再試 |

### Roturl 自訂錯誤訊息 (商家回給 SmilePay)

以下為官方模組 `class-smilepay-payment.php` 在 Roturl 驗證失敗時回給速買配的訊息：

| 訊息 | 觸發條件 |
|------|----------|
| `<Roturlstatus>無Classif!!</Roturlstatus>` | 通知缺欄位 |
| `<Roturlstatus>金額有小數點!!</Roturlstatus>` | Amount 非整數 |
| `<Roturlstatus>未付款或金額為0</Roturlstatus>` | Amount 為空或 0 |
| `<Roturlstatus>查無訂單!!</Roturlstatus>` | Data_id 不存在 |
| `<Roturlstatus>Mid_smilepay不符合!!</Roturlstatus>` | 簽章驗證失敗 |

4.3.3（`smilepay_respond.php`）失敗時直接輸出純文字、不包 `<Roturlstatus>`：

| 訊息 | 觸發條件 |
|------|----------|
| `No Information` | 缺 `Classif` |
| `Not Paid` | `Amount` 為空或 0（銀聯失敗通知除外） |
| `Order Error` | 訂單不存在或金額不符 |
| `MID Error` | `Mid_smilepay` 驗證失敗 |
| `Repeat Respond` | 訂單已是 processing |
| `Not Found Order!` | 銀聯通知找不到訂單 |

---

## 支付方式對照表

### Pay_zg 一覽

| Pay_zg | 名稱 | 端點 | 備註 |
|--------|------|------|------|
| `1` | 信用卡 (一次付清) | `mtmk_utf.asp` | 走結帳頁 |
| `1` + `Stage` | 信用卡分期 | `mtmk_utf.asp` | `Stage=3/6/12/18/24` |
| `2` | ATM 虛擬帳號 | `SPPayment.asp` | 取號類 |
| `3` | 超商條碼 | `SPPayment.asp` | 4 大超商 |
| `4` | 7-11 ibon | `SPPayment.asp` | LifeET 通用 |
| `6` | 全家 FamiPort | `SPPayment.asp` | LifeET 通用 |
| `11` | 銀聯 / 國際信用卡 | `mtmk_utf.asp` | 不支援分期 |

> 速買配尚有其他 Pay_zg (如 LINE Pay、行動支付等)；WooCommerce 模組僅實作上述 7 種。

### 付款回應欄位對照

| Pay_zg | 顯示給消費者的欄位 |
|--------|---------------------|
| `1` (信用卡) | 結帳頁授權即完成；通知含 `Smseid` / `Amount` / `Process_date` |
| `2` (ATM) | `AtmBankNo` + `AtmNo` |
| `3` (條碼) | `Barcode1` / `Barcode2` / `Barcode3` |
| `4` (ibon) | `IbonNo` |
| `6` (FamiPort) | `FamiNO` |
| `11` (銀聯) | 結帳頁授權即完成 |

### 銀行代碼 (`AtmBankNo`)

ATM 虛擬帳號的 `AtmBankNo` 為 3 碼財金代碼，常見：

| 代碼 | 銀行 |
|------|------|
| `004` | 臺灣銀行 |
| `005` | 土地銀行 |
| `007` | 第一銀行 |
| `008` | 華南銀行 |
| `009` | 彰化銀行 |
| `012` | 台北富邦 |
| `013` | 國泰世華 |
| `017` | 兆豐銀行 |
| `806` | 元大銀行 |
| `807` | 永豐銀行 |
| `808` | 玉山銀行 |
| `812` | 台新銀行 |
| `822` | 中國信託 |

> 速買配的 ATM 代收銀行由 `Rvg2c` 決定；發給消費者的虛擬帳號其銀行代碼會在 `AtmBankNo` 回傳。

---

## 常見問題排解

### 1. 取號失敗，`Desc` 指出帳號／驗證碼錯誤

**檢查**：
- `Dcvc` / `Rvg2c` / `Verify_key` 是否與後台核發一致
- 是否誤用測試 / 正式環境參數
- `Verify_key` 是否大寫 hex (32 碼)

### 2. 取號失敗，`Desc` 指出訂單編號重複

**檢查**：
- 同一商店是否曾經以該 `Data_id` 成功取號
- 訂單編號產生器是否包含時間戳 + 隨機字串

```python
import secrets, time
order_id = f"ORD{int(time.time())}{secrets.token_hex(2).upper()}"  # 例如 ORD17150000001A2B
```

### 3. Roturl 收到通知，但 `Mid_smilepay` 對不上

**檢查**：
- `mid` 是否為「金流 mid」，不是「商店 Dcvc」
- `Amount` 是否從 `$_REQUEST` 帶入整數，沒有經過格式化
- `Smseid` 末 4 碼是否含字母 (需替換為 `9`)
- 訂單是否在更換商家驗證參數之前建立 (舊訂單要用舊值算)

`SmilePay_VerifyCode` 對不上時另外檢查：`Process_date` 是否已轉成 8 碼、JSON 裡是否多了空白、`Amount` 是否加了引號、結果是否為大寫。

### 4. 中文亂碼 (`Errdesc` / `Process_time` / `Address`)

**原因**：SmilePay 部分通知欄位以 BIG-5 編碼。

**處理**：

```python
def big5_to_utf8(text: str | bytes) -> str:
    if isinstance(text, str):
        text = text.encode("latin1", errors="ignore")
    return text.decode("big5", errors="ignore")
```

### 5. 信用卡通知 `Classif=A` 但 `Response_id != 1`

**原因**：授權失敗。

**處理**：將 `Errdesc` BIG-5 轉碼後寫入訂單備註，提示消費者重新下單或更換卡片。

### 6. 條碼 / ibon / FamiPort 已成功取號但顯示「失敗」

**檢查**：
- 是否誤把「**取號成功**」當成「**消費者已付款**」
- 取號回應 `Status=1` 只代表「**繳費單已開立**」，實際入帳要等 `Roturl` 通知

### 7. 信用卡結帳頁長時間沒跳轉回來

**原因**：消費者中斷流程 / 銀行 3D 驗證逾時。

**處理**：
- 給予「重新刷卡」按鈕，重新組 `mtmk_utf.asp` redirect
- 不要在前端顯示「付款成功」，必須等 `Roturl` 通知再標記完成

### 8. 已上線後，金額限制與後台設定不一致

**檢查**：
- WooCommerce 模組以「設定值」+「速買配規範」雙重限制
- 雙方擇嚴：例如商家設 50,000，但 ATM 後台僅 20,000，仍會被速買配端擋下

---

## 官方資源

- **官方網站**：https://www.smilepay.net/
- **金流系統**：https://www.smse.com.tw/
- **API 規格書**：商家帳務後台左側選單「程式串接說明」（需登入）；客服回覆列出的公開版位於 `ssl.smse.com.tw/pay_gr/pay_help_paydc_Background_api.ASP`、`pay_help_paydc_api.ASP`、`pay_help_paydc_einvoice_api.asp`，未登入會導向登入頁
- **客服**：+886-37-376006、service@smilepay.net（訊航科技，外掛 4.3.3 ReadMe）

