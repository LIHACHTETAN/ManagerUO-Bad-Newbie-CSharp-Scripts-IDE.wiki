# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 Integer 格式化為 hexadecimal serial 字串。

## 完整語法

```text
UO.Int2Hex(value:Any) -> String
```

## 參數

- `value` — Integer 或數字/hex-文字；透過溢位檢查將 Decimal 截斷為零。找不到物件別名。

## 傳回值

String "0xXXXXXXXX"：hex 八位數，全部為 32 位元 Integer。負值以二進制補碼表示。

## 行為

- NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是 serial 是否存在的測試。
- 要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Int2Hex

將 Integer 格式化為 hexadecimal serial 字串。

NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是 serial 是否存在的測試。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是 serial 是否存在的測試。

要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 功能 `ToInt`.

#### 3. ToHex

要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。

String "0xXXXXXXXX"：hex 八位數，全部為 32 位元 Integer。負值以二進制補碼表示。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 功能 `ToHex`.

要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將 Integer 格式化為 hexadecimal serial 字串。
#
# String "0xXXXXXXXX"：hex 八位數，全部為 32 位元 Integer。代表負值
# 在附加代碼中。

Sub Main()
    # 將 Integer 格式化為 hexadecimal serial 字串。

    # 將 Integer 格式化為 hexadecimal serial 字串。
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**參數與執行說明:**

- 將 Integer 格式化為 hexadecimal serial 字串。

### 顯式選項

```vb
# 顯式選項
#
# 將 Integer 格式化為 hexadecimal serial 字串。
#
# String "0xXXXXXXXX"：hex 八位數，全部為 32 位元 Integer。代表負值
# 在附加代碼中。

Sub Main()
    # NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如
    # -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是存在檢查
    # serial.

    # NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是 serial 是否存在的測試。
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**參數與執行說明:**

- NumberConversions.ToInt 進行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出 "0xFFFFFFFF"。無效的數字文字會導致錯誤；這不是 serial 是否存在的測試。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將 Integer 格式化為 hexadecimal serial 字串。
#
# String "0xXXXXXXXX"：hex 八位數，全部為 32 位元 Integer。代表負值
# 在附加代碼中。

Sub Main()
    # 要表示一個數字，轉換就足夠了；檢查物體是否存在 UO.Exists
    # 分別。

    # 要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**參數與執行說明:**

- 要表示一個數字，轉換就足夠了； UO.Exists 單獨檢查物件的存在。

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
