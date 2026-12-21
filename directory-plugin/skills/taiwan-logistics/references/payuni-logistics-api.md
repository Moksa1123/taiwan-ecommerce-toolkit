# PAYUNi 物流 API

> Directory edition: reference files and JSON data only, no scripts. Tools under `scripts/`, `examples/` and `tests/` ship in the full edition (npm package `taiwan-logistics-skill`).
> Keys and merchant IDs are set up by the user and passed into the code as parameters; they appear as fake values such as `YOUR_HASH_KEY`. Published sandbox keys are shown as `YOUR_TEST_KEY`; get them from the provider's official docs. Credential-type field names are shown as `<帳密欄位>`.

統一金流 (PAYUNi) 物流：7-ELEVEN 大宗寄倉 (B2C)／店到店 (C2C)、黑貓宅配 (HOME)。

> **先分清楚商店開通時間**：2026-09-09 官方文件移除了獨立建物流單的 API。**新開通的商店只能隨交易建單**；
> **2026-09 前就開通的商店，舊版獨立建單 API 還能用**（使用者確認，實際使用中）——欄位與流程見 [舊版獨立建單 API](#舊版獨立建單-api2026-09-前開通的商店)。
> 不要一律說「已移除、不能用」。

來源：PAYUNi 官方文件 <https://docs.payuni.com.tw/web/#/7>（頁碼即網址 `#/7/{page}`：UPP 34、ATM 36、CVS 37、信用卡 Token 522、門市地圖 103、出貨單列印 123、物流單查詢 124、黑貓 269／270、超商貨態 Notify 291、黑貓貨態 Notify 274、物流貨態狀態碼 120、物流錯誤代碼 119、修改記錄 25）。
加解密另以官方外掛 PAYUNi_for_WooCommerce 1.2.8 與官方 PHP SDK 逐位元組比對（`tests/vectors/payuni.json`；1.2.9 的 `Encrypt`／`Decrypt`／`HashInfo` 與 1.2.8 相同）。

---

## 目錄

1. [API 一覽](#api-一覽)
2. [加密機制](#加密機制)
3. [建立物流單](#建立物流單)
   - [舊版獨立建單 API（2026-09 前開通的商店）](#舊版獨立建單-api2026-09-前開通的商店)
4. [門市地圖](#門市地圖)
5. [物流單查詢](#物流單查詢)
6. [列印](#列印)
7. [貨態通知](#貨態通知)
8. [代碼](#代碼)

---

## API 一覽

| 環境 | 基礎網址 |
|------|----------|
| 測試 | `https://sandbox-api.payuni.com.tw/api` |
| 正式 | `https://api.payuni.com.tw/api` |

| 功能 | 路徑 | Version | 方式 |
|------|------|---------|------|
| 超商門市地圖 | `/logistics/ship_map` | `1.1` | 前景 Form Post |
| 物流單查詢 | `/logistics/query` | `1.1` | 幕後 POST（header 帶 `User-Agent: payuni`） |
| 超商出貨單列印 | `/logistics/print_label` | `1.0` | 前景 Form Post |
| 黑貓：產宅配編號並下載託運單 PDF | `/home_delivery/get_obt_number_pdf` | `1.0` | 前景 Form Post |
| 黑貓：補下載託運單 PDF | `/home_delivery/download_pdf` | `1.0` | 前景 Form Post |

外層欄位一律為 `MerID`、`Version`、`EncryptInfo`、`HashInfo`；回應外層含 `Status`、`MerID`、`Version`、`EncryptInfo`、`HashInfo`，
業務結果（內層 `Status`／`Message`）在解密後的 EncryptInfo。

---

## 加密機制

```
EncryptInfo = hex( base64(AES-256-GCM 密文) + ":::" + base64(tag) )
HashInfo    = strtoupper( sha256( HashKey + EncryptInfo + HashIV ) )
```

- 明文為 `http_build_query(參數)`；Key = HashKey、nonce = HashIV（16 bytes）；tag 16 bytes
- 常見錯誤：少了最外層 hex、少了 base64 與 `:::`、HashKey 沒放最前面

### PHP 加密範例

與官方外掛相同的寫法（`openssl_encrypt` 的 options 傳 `0`，回傳值即為 base64 密文）：

<!-- verify: payuni -->
```php
<?php

class PayuniEncryption
{
    public function __construct(private string $hashKey, private string $hashIV) {}

    public function encrypt(array $params): string
    {
        $tag = '';
        $encrypted = openssl_encrypt(
            http_build_query($params),
            'aes-256-gcm',
            trim($this->hashKey),
            0,                      // 回傳 base64 密文
            trim($this->hashIV),
            $tag
        );
        return trim(bin2hex($encrypted . ':::' . base64_encode($tag)));
    }

    public function decrypt(string $encryptInfo): array
    {
        [$encryptData, $tag] = explode(':::', hex2bin($encryptInfo), 2);
        $plain = openssl_decrypt(
            $encryptData,
            'aes-256-gcm',
            trim($this->hashKey),
            0,
            trim($this->hashIV),
            base64_decode($tag)
        );
        if ($plain === false) {
            throw new RuntimeException('解密失敗：tag 驗證不通過（資料遭竄改或金鑰錯誤）');
        }
        parse_str($plain, $result);
        return $result;
    }

    public function hashInfo(string $encryptInfo): string
    {
        return strtoupper(hash('sha256', $this->hashKey . $encryptInfo . $this->hashIV));
    }
}
```

### Python 加密範例

<!-- verify: payuni -->
```python
"""PayUni AES-256-GCM 加密（與官方外掛逐位元組相同）"""

import base64
import hashlib
import hmac
from urllib.parse import urlencode, parse_qs

from Crypto.Cipher import AES


class PayuniEncryption:
    def __init__(self, hash_key: str, hash_iv: str):
        self.hash_key = hash_key
        self.hash_iv = hash_iv

    def encrypt(self, params: dict) -> str:
        cipher = AES.new(self.hash_key.encode(), AES.MODE_GCM, nonce=self.hash_iv.encode())
        encrypted, tag = cipher.encrypt_and_digest(urlencode(params).encode('utf-8'))
        return (base64.b64encode(encrypted) + b':::' + base64.b64encode(tag)).hex()

    def decrypt(self, encrypt_info: str) -> dict:
        encrypted_b64, tag_b64 = bytes.fromhex(encrypt_info).split(b':::', 1)
        cipher = AES.new(self.hash_key.encode(), AES.MODE_GCM, nonce=self.hash_iv.encode())
        # tag 不符會拋出 ValueError
        plain = cipher.decrypt_and_verify(base64.b64decode(encrypted_b64), base64.b64decode(tag_b64))
        return {k: v[0] for k, v in parse_qs(plain.decode('utf-8'), keep_blank_values=True).items()}

    def hash_info(self, encrypt_info: str) -> str:
        raw = self.hash_key + encrypt_info + self.hash_iv   # HashKey 在前
        return hashlib.sha256(raw.encode('utf-8')).hexdigest().upper()

    def verify(self, encrypt_info: str, hash_info: str) -> bool:
        return hmac.compare_digest(self.hash_info(encrypt_info), hash_info.upper())
```

完整可執行版本見 `examples/payuni-logistics-cvs-example.py`。

---

## 建立物流單

現行官方文件的建立方式是**在交易 API 一併建立**，成功後回傳 `ShipTradeNo`（UNi 物流序號），後續查詢、列印、通知都用它。
2026-09 前開通的商店另可用舊版獨立建單 API（本節最後）。

### 整合式支付頁 UPP（Version 2.0）

EncryptInfo 加入：

| 欄位 | 說明 |
|------|------|
| `ShipTag` | `1` = 啟用物流（含取貨不付款與取貨付款） |
| `Ship` | `1` = 貨到付款（7-ELEVEN 取貨付款；`LgsType=HOME` 時為黑貓宅配到付）；只帶 `Ship=1` 不帶 `ShipTag` 時僅有貨到付款 |
| `LgsType` | `B2C` 大宗寄倉、`C2C` 店到店、`HOME` 黑貓宅配 |
| `ShipType` | `1` 7-ELEVEN（B2C／C2C）、`2` 黑貓（HOME） |
| `GoodsType` | `1` 常溫、`2` 冷凍、`3` 冷藏（僅黑貓） |
| `Consignee` | 取件人姓名，長度 10：最長 5 個中文字、最短 2 個中文字或 4 個英文字，超商取件核對身分 |
| `ConsigneeMobile` | `09` 開頭手機，半形數字 |
| `ConsigneeAddress` | 黑貓收件地址，最長 120，縣市＋鄉鎮市區＋路街＋號(＋樓) |
| `ConsigneeFix`／`ConsigneeMobileFix`／`ConsigneeAddressFix` | `1` = 支付頁不可修改 |

啟用物流（`Ship=1` 或 `ShipTag=1`）時 `LgsType`、`ShipType`、`GoodsType`、`Consignee`、`ConsigneeMobile` 必填。走黑貓時 `ProdDesc` 不可含「文件、標單、明信片、郵簡、信函、資料、發票、訴訟文件、公文、身分證明文件、報名表、申請書、帳單、訂單、報價單、繳費單、通知單、保險單、文書」（page 34，2026-12 新增）。貨到付款與宅配貨到付款需先在 PAYUNi 平台申請物流審核開通。

回傳依付款方式：
- `PaymentType=5`（超商取貨付款）或純取貨（`ShipTag=1`）：`PartnerId`（B2C，3 碼）、`ShipTradeNo`、`GoodsType`、`LgsType`、`ShipType`、`ServiceType`（`1` 取貨付款／`3` 取貨不付款）、`ShipAmt`、`StoreID`、`StoreName`、`StoreAddr`、`Consignee`、`ConsigneeMobile`、`ConsigneeMail`
- `PaymentType=10`（宅配到付）：`TradeType`（固定 `1` 正物流）、`ShipTradeNo`、`GoodsType`、`LgsType=HOME`、`ShipType=2`、`ServiceType`、`ShipAmt`、`Consignee`、`ConsigneeMobile`、`ConsigneeTel`（有帶回 `00-00000000`，沒帶回 `-`）、`ConsigneeAddress`、`DeliveryTimeTag`、`ProductTypeId`（`0001` 一般食品…`0015` 其他）、`ProdDesc`

### 幕後交易 API（取貨不付款）

虛擬帳號、超商代碼、信用卡 Token、LINE Pay、街口、AFTEE 幕後 API 皆可帶：

| 欄位 | 說明 |
|------|------|
| `ServiceType` | 固定 `3`（取貨不付款） |
| `Consignee` | 長度 10（中文 5 字、英文 10 字），真實姓名 |
| `ConsigneeMobile` | 同上 |
| `LgsType`／`GoodsType`／`ShipType` | 同上 |
| `StoreID` | 超商（`ShipType=1`）取件門市代碼 |
| `ConsigneeAddress`、`DeliveryTimeTag` | 黑貓（`ShipType=2`）必填；配達時段 `01` 13 時前、`02` 14–18 時、`04` 不指定 |
| `ConsigneeTelAreaCode`／`ConsigneeTel` | 黑貓選填 |

有物流時 `UsrMail` 必填（視為收件人信箱）。

> 官方已於 2026-09-09 從文件目錄移除獨立的「建立超商物流單」「退貨便要號」「店到店物流單轉宅配資料提供」「建立宅配單」「呼叫黑貓」API，
> 「物流單修改」也一併移除（修改記錄 page 25）。**新開通的商店**只能如上在交易 API 一併建立；改取件門市用門市地圖 `Tag=4`。
> **2026-09 前開通的商店**舊版 API 還能用，見下一節。

### 舊版獨立建單 API（2026-09 前開通的商店）

> **信任程度**：欄位與流程＝**官方文件**（官方頁備份 `_studies/payuni/pages/web_#_7_{122,125,129,268,271,272}`，2026-05 擷取，
> 備份不進 repo）；「9 月前開通的商店還能用」＝**使用者確認（實際使用中）**。
> 新開通的商店不要用這組。第三方外掛 wpbr-payuni-shipping 1.6.4 用的 `/logistics/trade`、`/home_delivery/trade` 就是這組。

共通：幕後 HTTP POST，header 帶 `User-Agent: payuni`；外層 `MerID`、`Version`、`EncryptInfo`、`HashInfo`（加解密同本文件）。
**使用前要在 PAYUNi 後台開通物流服務，並申請【物流幕後 API 服務】與設定 IP，審核通過才能呼叫。** 不綁 PAYUNi 金流也能建單（純物流）。

| 功能 | 路徑 | Version | 官方頁 |
|---|---|---|---|
| 建立超商物流單（7-11 B2C／C2C） | `/logistics/trade` | `1.3` | 122 |
| 退貨便要號（7-11 C2B） | `/logistics/refund` | `1.0` | 125 |
| 物流單修改（未列印出貨單前） | `/logistics/update` | `1.1` | 129 |
| 建立宅配單（黑貓） | `/home_delivery/trade` | `1.2` | 268 |
| 呼叫黑貓（預約到府收件） | `/home_delivery/call_cat` | `1.0` | 271 |
| 建立宅配退貨單（黑貓） | `/home_delivery/refund` | `1.0` | 272 |

#### 建立超商物流單 `/logistics/trade`（1.3）

EncryptInfo：

| 欄位 | 必填 | 說明 |
|---|---|---|
| `MerID`、`Timestamp` | Y | `Timestamp` 為 `time()` |
| `MerTradeNo` | Y | ≤25，`[A-Za-z0-9_-]`，10 分鐘內不可重複 |
| `GoodsType` | Y | `1` 常溫、`2` 冷凍 |
| `LgsType` | Y | `B2C` 大宗寄倉、`C2C` 店到店 |
| `ShipType` | Y | `1` 7-ELEVEN |
| `TradeAmt` | Y | 取貨付款金額，上限 20,000；`ServiceType=3` 時為商品價值（遺失賠償依據） |
| `ServiceType` | Y | `1` 取貨付款、`3` 取貨不付款 |
| `StoreID` | Y | 取件門市代碼（6 碼） |
| `Consignee` | Y | 長度 10：最長 5 中文字、最短 2 中文字或 4 英文字，真實姓名 |
| `ConsigneeMobile` | Y | `09` 開頭手機 |
| `ConsigneeMail` | C | |
| `RefundStoreID`、`SenderName`、`SenderMobile` | C | 僅 C2C；退貨門市與退貨收件人，`SenderName`／`SenderMobile` 要一起帶；沒帶就用開通 C2C 時填的資料 |
| `NotifyURL` | C | 取貨付款完成取件通知（僅 80／443 port） |
| `CarrierType`、`CarrierInfo`、`InvBuyerName`、`ProdDesc`、`UsrMail` | Y/C | 要開發票才帶 |

回傳（EncryptInfo）：`Status`、`Message`、`MerTradeNo`、`TradeNo`、`TradeAmt`、`TradeStatus`（固定 0）、`PaymentType`（`5` 取貨付款；取貨不付款為 0）、
`PartnerId`、`GoodsType`、`LgsType`、`ShipType`、**`ShipTradeNo`**、`ShipAmt`、`StoreID`／`StoreName`／`StoreAddr`、`Consignee`、`ConsigneeMobile`、`ConsigneeMail`（有帶退貨門市／退貨人才回對應欄位）。
取貨付款完成會打 `NotifyURL`：`TradeStatus=1`、`ShipTradeNo`、`Odno`（8 碼出貨單編號）、`ShipAmt`、`PayTime` 等。

#### 建立宅配單 `/home_delivery/trade`（1.2）

使用前確認後台黑貓宅配已啟用；狀態「審核中」要再確認寄件人地址（地址錯取不到郵號就不能用）。

| 欄位 | 必填 | 說明 |
|---|---|---|
| `MerID`、`Timestamp`、`MerTradeNo` | Y | 同上 |
| `GoodsType` | Y | `1` 常溫、`2` 冷凍、`3` 冷藏 |
| `LgsType`／`ShipType` | Y | 固定 `HOME`／`2`（黑貓） |
| `TradeAmt` | Y | 30–20,000；`ServiceType=3` 時為商品價值 |
| `ServiceType` | Y | `1` 取貨付款、`3` 取貨不付款 |
| `DeliveryTimeTag` | Y | `01` 13 時前、`02` 14–18 時、`04` 不指定 |
| `Consignee` | Y | 長度 30（英數 1 位、中文／全形 2 位） |
| `ConsigneeMobile` | Y | `09` 開頭 |
| `ConsigneeTelAreaCode`／`ConsigneeTel` | C | 區碼 2–3 碼、號碼 ≤8 碼 |
| `ConsigneeAddress` | Y | ≤120，縣市＋鄉鎮市區＋路街＋號(＋樓) |
| `ProdDesc` | Y | 商品名稱 ≤20 位 |
| `NotifyURL` | C | 宅配到付完成取件通知 |
| 發票欄位 | Y/C | 同超商 |

回傳：`TradeNo`、`TradeStatus`（0）、`PaymentType=10`、`Gateway=1`（幕後 API）、`TradeType=1`（正物流）、**`ShipTradeNo`**、`GoodsType`、`ServiceType`、`ShipAmt`、
`Consignee`、`ConsigneeMobile`、`ConsigneeTel`（有帶回 `00-00000000`，沒帶回 `-`）、`ConsigneeAddress`、`DeliveryTimeTag`、`ProductTypeId`、`ProdDesc`。
到付完成 Notify 帶 `Odno`（12 碼）。貨態變更走本文件的黑貓貨態通知。

**黑貓出貨流程**：建宅配單 → 用 `ShipTradeNo` 產託運單 PDF（`/home_delivery/get_obt_number_pdf`，見「列印」）貼上包裹 → 出貨日呼叫黑貓。

#### 呼叫黑貓 `/home_delivery/call_cat`（1.0）

15:00 前預約，司機兩日內（通常 15:00–18:00）到指定地址收件。已是黑貓契約客戶、有約定收件時間的不用呼叫。

| 欄位 | 必填 | 說明 |
|---|---|---|
| `ContactName` | Y | ≤30 位 |
| `ContactMobile` 或 `ContactTelAreaCode`＋`ContactTel`（＋`ContactTelExt`） | 二擇一 | 區碼 2–4 碼、號碼與分機各 ≤8 碼 |
| `ContactAddress` | Y | ≤120 位 |
| `NormalQuantity`／`ColdQuantity`／`FreezeQuantity` | Y | 常溫／冷藏／冷凍件數；總和 >0，**一次只能有一個溫層 >0** |
| `IsContact`、`IsTrolley` | Y | 是否事先電聯、是否需推車（`Y`／`N`） |
| `Memo` | C | ≤100 位 |

回傳：`ErrorMsg`（成功回 `-`）、`CallTime`。

#### 退貨便要號 `/logistics/refund`（1.0）

僅開通 7-11 大宗寄倉 B2C 常溫的商店可用。帶 `ShipTradeNo` 或 `TradeNo`（對原單退貨）、`GoodsType=1`、`LgsType=C2B`、`ShipType=1`、`TradeAmt`（1–20,000）、
`ServiceType`（`4` 退貨付款，`ShipAmt` 1–999／`5` 退貨不付款，`ShipAmt=0`）、`ShopperName`（無 `ShipTradeNo` 時必填）、`ProcessType=1`。
回傳 `RefundODNO`（8 碼）＋`ValidationNo`（4 碼）＝ibon 退貨便代碼 12 碼，另有 `DeadlineDate`（逾期訂單取消）、`ShipTradeNo`。

#### 物流單修改 `/logistics/update`（1.1）

尚未列印出貨單的單才能改；退貨便與黑貓退貨單不支援。帶 `LgsType`（`B2C`／`C2C`／`HOME`）、`ShipTradeNo`，選填 `Consignee`、`ConsigneeMobile`、
`ConsigneeMail`（僅超商）、`ConsigneeAddress`（僅黑貓）。回傳修改前後的值（`Original*`）。

#### 建立宅配退貨單 `/home_delivery/refund`（1.0）

黑貓司機於 `ShipDate` 到退貨人地址收件。對原宅配單退貨帶 `ShipTradeNo`；不是原單則帶新的 `MerTradeNo`。
必填：`GoodsType`、`LgsType=HOME`、`ShipType=2`、`ServiceType=3`、`DeliveryTimeTag`、`Consignee`／`ConsigneeMobile`／`ConsigneeAddress`（收件人，會自動代入開通時的聯絡資訊）、
`Consignor`／`ConsignorMobile`／`ConsignorAddress`（退貨人＝取件地址）、`ProdDesc`、`Spec`（`1` 60cm、`2` 90cm、`3` 120cm、`4` 150cm，低溫不支援 4）、
`ShipDate`（YYYYMMDD，D+1～D+7；16:25 後申請至少 D+2）。回傳 `TradeType=2`、`ShipTradeNo`、`OBTNumber`（退貨編號）等。
（2026-09-09 移除公告沒有列這支，但現行目錄也沒有；同樣屬舊版，9 月前開通的商店可用。）

> **ERP 使用情境提醒**：訂單在別處付款、由 ERP 出貨的系統（POS 結帳、手動建單、另一家金流收款）——
> - **2026-09 前開通的商店**：ERP 可以用上面的舊版 API 自己開 7-11／黑貓單（使用者確認）。
> - **新開通的商店**：沒有獨立建單 API，ERP 自己開不了單，只能拿交易建立時回傳的 `ShipTradeNo` 做查詢、列印、收貨態通知；
>   要自己開單就改用可獨立建單的聚合商（ECPay、PayNow、SmilePay 等）或直連物流商（新竹物流、嘉里大榮 EDI、順豐 IUOP，見 `carrier-direct-access.md`）。

---

## 門市地圖

前景 Form Post 到 `/logistics/ship_map`（Version `1.1`）：

| EncryptInfo 欄位 | 必要 | 說明 |
|------|:---:|------|
| `MerID`／`Timestamp` | Y | |
| `MerKeyNo` | Y | 自訂編號，≤20；`Tag=4`、`5` 時帶 UNi 物流序號 |
| `GoodsType` | Y | `1` 常溫、`2` 冷凍 |
| `LgsType` | Y | `B2C`／`C2C` |
| `ShipType` | Y | `1` |
| `MapType` | Y | `1` 僅本島、`2` 含離島；冷凍固定 `2` |
| `MapReturnURL` | C | 有值時選完門市以前景導回 |
| `Tag` | Y | `2` 回傳門市、`3` 更新商店 C2C 退貨門市、`4` 更新物流單取件門市、`5` 更新單筆 C2C 退貨門市 |
| `MobileTag` | C | `Y` 手機版、`N` PC 版（預設） |

回傳 EncryptInfo 的 `MapJson` 為 JSON：`StoreType`（超商別，官方說明為 7-ELEVEN，未註明值與長度）、`StoreID`、`StoreName`、`Address`、`InsularArea`（`I` 本島／`O` 離島）。

門市關轉（貨態 `81`）後須以 `Tag=4` 重選門市：B2C 期限為通知日 +2 天 23:59，C2C 為 +6 天 23:59。

---

## 物流單查詢

`POST /logistics/query`，Version `1.1`：

| EncryptInfo 欄位 | 說明 |
|------|------|
| `MerID`／`Timestamp` | |
| `LgsType` | `B2C`、`C2C`、`HOME`、`C2B`（退貨便） |
| `ShipTradeNo` | B2C／C2C／HOME 必填 |
| `TradeType` | 黑貓：`1` 正物流（預設）、`2` 逆物流 |
| `ReturnOdno` | C2B 必填，12 碼（8 碼退貨便單號 + 4 碼驗證碼） |

`ShipTradeNo` 與 `ReturnOdno` 二擇一。以 `ShipTradeNo` 查詢的回傳：`PartnerId`（黑貓固定 `CAT`）、`MerTradeNo`、`TradeNo`、`ShipTradeNo`、`Odno`（超商 8 碼／黑貓 12 碼）、`GoodsType`、`LgsType`、`ShipType`、
`ServiceType`、`ShipAmt`、`Consignee`（隱碼）、`ConsigneeMobile`（隱碼）、`ShipStatus`、`PickupStoreType`（貨態 81 時：`1` 取件、`2` 退件門市）、
`ShipStatusDesc`、`ShipStatusTime`；B2C／C2C 另有 `StoreID`、`StoreName`，C2C 有 `ValidationNo`，黑貓有 `FileNo`（24 小時內有效）、`TradeType`、`ConsigneeAddress`。

以 `ReturnOdno`（C2B 退貨便）查詢的回傳：`PartnerId`、`RefundODNO`(8)、`ValidationNo`(4)、`LgsType=C2B`、`ShipType=1`、
`ServiceType`（`4` 退貨付款、`5` 退貨不付款）、`TradeAmt`（訂單價值）、`ShipAmt`（退貨付款金額）、`DeadlineDate`（繳費期限）、`ShipStatus`、`ShipStatusDesc`、`ShipStatusTime`。

7-ELEVEN 配送編號：B2C = `PartnerId`(3) + `Odno`(8)；C2C = `Odno`(8) + `ValidationNo`(4)；C2B = `RefundODNO`(8) + `ValidationNo`(4)。

---

## 列印

### 超商出貨單（`/logistics/print_label`，Version `1.0`）

| EncryptInfo 欄位 | 說明 |
|------|------|
| `MerID`／`Timestamp` | |
| `ShipTradeNo` | 最多 50 筆，半形逗號分隔 |
| `GoodsType`／`LgsType`（B2C／C2C）／`ShipType`（1） | |
| `ShipDate` | `YYYYMMDD`，B2C 不得為當日 |
| `LabelMode` | `1` A4（預設）、`2` 直立式 |

C2C 會跳轉至 7-ELEVEN 列印；B2C 由 PAYUNi 直接顯示。列印成功後以 Notify 回傳 `ApiType=Print`、`PartnerId`、`Odno`、`ValidationNo`。

### 黑貓託運單

`/home_delivery/get_obt_number_pdf`（Version `1.0`）：`ShipTradeNo`（逗號分隔）、`GoodsType`、`LgsType=HOME`、`ShipType=2`、
`ShipDate`、`DeliveryDate`（皆 `YYYYMMDD`，須晚於今日且非週日與國定假日）、`Spec`（`1` 60、`2` 90、`3` 120、`4` 150，低溫不支援 150）、
`HideProdDesc`（`Y`／`N`，預設 `N`）、`Memo`（≤100 位，中文與全形字算 2 位）；選填 `PostType`（`1` 前景）、`PrintType`（固定 `1`）。
`/home_delivery/download_pdf` 以 `FileNo` 補下載（24 小時內）；可帶 `ShipTradeNo`（逗號分隔）只取檔內特定幾筆。

---

## 貨態通知

Notify URL 在 PAYUNi 後台「物流設定」填寫（超商與黑貓各自設定）。**先驗 HashInfo 再解密。**

| 類型 | 解密後欄位 |
|------|-----------|
| 超商 B2C／C2C | `Status`、`Message`、`MerID`、`PartnerId`、`ShipTradeNo`、`LgsType`、`GoodsType`、`ShipType`、`Odno`（出貨單編號 8 碼；交貨便查詢系統 B2C 11 碼、C2C 12 碼）、`ShipStatus`、`PickupStoreType`（僅 81）、`ShipStatusDesc`、`ShipStatusTime`、`ApiType=ShipStatus` |
| 退貨便 C2B | 同上，以 `RefundODNO`、`ValidationNo` 取代 `ShipTradeNo` |
| 黑貓 | `Status`、`Message`、`MerID`、`TradeType`（`1` 正物流／`2` 逆物流）、`ShipTradeNo`、`OBTNumber`、`GoodsType`、`LgsType=HOME`、`ShipType=2`、`FileNo`、`ShipStatus`、`ShipStatusDesc`、`ShipStatusTime`、`ApiType=ShipStatus` |

---

## 代碼

### ShipStatus 物流貨態狀態碼（官方 120）

| 代碼 | 名稱 | 備註 |
|------|------|------|
| `91` | 未處理 | 尚未取得出貨單編號 |
| `92` | 處理中 | 僅超商；出貨單編號傳送至上游確認中 |
| `98` | 處理中（已接收） | 僅超商 B2C；已配出貨單編號，待傳物流中心 |
| `21` | 待出貨 | 等待商店出貨（僅大宗超商物流） |
| `22` | 物流驗收 | 僅大宗超商物流；物流中心驗收中 |
| `31` | 配送中 | 超商可能於此階段門市關轉；重選門市後由 `81` 變回 `31`，等超商通知後續貨態 |
| `32` | 待取貨 | 僅超商；包裹配達門市 |
| `33` | 異常訂單 | 配送過程異常 |
| `11` | 已取貨 | |
| `41` | 已取消 | 商店取消 |
| `43` | 賠償訂單 | |
| `44` | 包裹遺失 | 協尋 18 天未果，走遺失賠償 |
| `46` | 包裹拋棄 | 僅 C2C；賣家未取且逾期未提供宅配資料 |
| `51` | 一般退貨 | 店到店退貨／退貨便／黑貓退貨 |
| `52` | 買家未取 | |
| `53` | 廠退 | 僅超商大宗寄倉；退回物流中心／黑貓集貨所 |
| `55` | 賣家未取 | 僅 C2C |
| `56` | 已轉宅配退回 | 僅 C2C |
| `81` | 門市關轉 | 須期限內重選門市 |
| `82` | 待轉宅配退回 | 僅 C2C；須於保管期限內提供宅配資料 |

### 錯誤代碼

物流 API 錯誤代碼（官方 119，`API`、`HOME`、`LAB`… 等前綴共 476 碼）收在 `data/status-codes.csv`（`provider=payuni`、`category=error`）。
