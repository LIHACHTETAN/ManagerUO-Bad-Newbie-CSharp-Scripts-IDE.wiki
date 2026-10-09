# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。

## 完整語法

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## 參數

- `serialValue` — 透過 NumberConversions.ToInt 進行編號，然後是 unsigned uint，保留位。對於別名，首先取得 GetSerial/Hex2Int。

## 傳回值

String - 常規基數 26，其中 A=0..Z=25。零給出 "A"。這不是 hex 或物件名稱。

## 行為

- 演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是專案自己的換算，不是Excel A1列號。
- EUO2Inj 對 hex 字串執行反向轉換。編碼不會建立對象，也不會向客戶端請求對象。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Inj2EUO

將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。

演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是專案自己的換算，不是Excel A1列號。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Inj2EUO`.

#### 2. EUO2Inj

演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是專案自己的換算，不是Excel A1列號。

String - 常規基數 26，其中 A=0..Z=25。零給出 "A"。這不是 hex 或物件名稱。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `EUO2Inj`.

EUO2Inj 對 hex 字串執行反向轉換。編碼不會建立對象，也不會向客戶端請求對象。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。
#
# String - 常規基數 26，其中 A=0..Z=25。零給出 "A"。這不是 hex 或物件名稱。

Sub Main()
    # 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。

    # 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**參數與執行說明:**

- 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。

### 顯式選項

```vb
# 顯式選項
#
# 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。
#
# String - 常規基數 26，其中 A=0..Z=25。零給出 "A"。這不是 hex 或物件名稱。

Sub Main()
    # 演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是你自己的
    # 項目轉換，不是 Excel A1 列號。

    # 演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是專案自己的換算，不是Excel A1列號。
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**參數與執行說明:**

- 演算法在左側插入字母 A + value % 26，並將 uint 除以 26 為零。這是專案自己的換算，不是Excel A1列號。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將 32 位元數字 serial 編碼為 EasyUO 的字母 A..Z。
#
# String - 常規基數 26，其中 A=0..Z=25。零給出 "A"。這不是 hex 或物件名稱。

Sub Main()
    # EUO2Inj 對 hex 字串執行反向轉換。編碼不會創建對象，也不會
    # 從客戶端請求它。

    # EUO2Inj 對 hex 字串執行反向轉換。編碼不會建立對象，也不會向客戶端請求對象。
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**參數與執行說明:**

- EUO2Inj 對 hex 字串執行反向轉換。編碼不會建立對象，也不會向客戶端請求對象。

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
