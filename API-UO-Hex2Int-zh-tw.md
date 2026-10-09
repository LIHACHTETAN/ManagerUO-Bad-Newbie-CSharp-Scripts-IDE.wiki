# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將數值或數字文字轉換為 Integer。

## 完整語法

```text
UO.Hex2Int(value:Any) -> Integer
```

## 參數

- `value` — Integer、Decimal、decimal-文本或 hex-帶有 0x 的文字。邊緣和標誌周圍允許有空格。這裡不允許使用別名字串 "self"/"lasttarget"。

## 傳回值

Integer 與 32 位元； hex 0xFFFFFFFF 給出 -1。透過範圍檢查將 Decimal 截斷為零。 NumberConversions.ToInt 中的 Array 和 Unit 給出 0。

## 行為

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出 FormatException，不支援的類型 - InvalidCastException；溢出 Decimal - 轉換錯誤。
- 反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Hex2Int

將數值或數字文字轉換為 Integer。

儘管有這個名稱，十進位文字仍然被接受。無效文字給出 FormatException，不支援的類型 - InvalidCastException；溢出 Decimal - 轉換錯誤。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Hex2Int`.

#### 2. ToInt

儘管有這個名稱，十進位文字仍然被接受。無效文字給出 FormatException，不支援的類型 - InvalidCastException；溢出 Decimal - 轉換錯誤。

反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 功能 `ToInt`.

#### 3. TryStr2Int

反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。

Integer 與 32 位元； hex 0xFFFFFFFF 給出 -1。透過範圍檢查將 Decimal 截斷為零。 NumberConversions.ToInt 中的 Array 和 Unit 給出 0。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 功能 `TryStr2Int`.

反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將數值或數字文字轉換為 Integer。
#
# Integer 與 32 位元； hex 0xFFFFFFFF 給出 -1。透過範圍檢查將 Decimal 截斷為零。
# NumberConversions.ToInt 中的 Array 和 Unit 給出 0。

Sub Main()
    # 將數值或數字文字轉換為 Integer。

    # 將數值或數字文字轉換為 Integer。
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**參數與執行說明:**

- 將數值或數字文字轉換為 Integer。

### 顯式選項

```vb
# 顯式選項
#
# 將數值或數字文字轉換為 Integer。
#
# Integer 與 32 位元； hex 0xFFFFFFFF 給出 -1。透過範圍檢查將 Decimal 截斷為零。
# NumberConversions.ToInt 中的 Array 和 Unit 給出 0。

Sub Main()
    # 儘管有這個名稱，十進位文字仍然被接受。錯誤的文字給出 FormatException，
    # 不支援的類型-InvalidCastException；溢出 Decimal - 轉換錯誤。

    # 儘管有這個名稱，十進位文字仍然被接受。無效文字給出 FormatException，不支援的類型 - InvalidCastException；溢出 Decimal - 轉換錯誤。
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**參數與執行說明:**

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出 FormatException，不支援的類型 - InvalidCastException；溢出 Decimal - 轉換錯誤。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將數值或數字文字轉換為 Integer。
#
# Integer 與 32 位元； hex 0xFFFFFFFF 給出 -1。透過範圍檢查將 Decimal 截斷為零。
# NumberConversions.ToInt 中的 Array 和 Unit 給出 0。

Sub Main()
    # 反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。

    # 反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**參數與執行說明:**

- 反向格式化 - UO.Int2Hex。變換並不能證明對象的存在。

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
