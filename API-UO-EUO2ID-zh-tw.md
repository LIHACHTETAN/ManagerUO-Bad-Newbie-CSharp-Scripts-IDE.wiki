# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將基數 26 中的文字表示法 EasyUO 解碼為 A=0。

## 完整語法

```text
UO.EUO2ID(EUO:Any) -> Any
```

## 參數

- `EUO` — 字串/值 EasyUO。字母轉換為大寫；非字母字元將被跳過。

## 傳回值

Integer — 接收到的 32 位數值；這不是 hex 字串。

## 行為

- 依序計算value=value*26+(letter-A)。 uint 累加器運行 unchecked，因此溢位會圍繞 32 位元。空字串和不帶字母的字串給出 0。不要尋找世界上的任何物體。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將字母符號 EasyUO 解碼為基礎 26，其中 A=0。依序計算value=value*26+(letter-A)。 uint 累加器運行 unchecked，因此溢位會圍繞 32 位元。空字串和不帶字母的字串給出 0。不要尋找世界上的任何物體。

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

`DecodeEasyUoId` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `DecodeEasyUoId`.

外部指令的結果：Integer - 結果為 32 位數值；這不是 hex 字串。


## 範例

### 單字母值

```vb
# 單字母值
#
# 將基數 26 中的文字表示法 EasyUO 解碼為 A=0。
#
# Integer — 接收到的 32 位數值；這不是 hex 字串。

SUB Main()
    # B 編碼數字 1。

    # B 編碼數字 1。
    VAR value = UO.EUO2ID('B')
    UO.Print(CStr(value))
END SUB
```

**參數與執行說明:**

- B 編碼數字 1。

### 非字母字符

```vb
# 非字母字符
#
# 將基數 26 中的文字表示法 EasyUO 解碼為 A=0。
#
# Integer — 接收到的 32 位數值；這不是 hex 字串。

SUB Main()
    # 大小寫並不重要；連字符和感嘆號被跳過。

    # 大小寫並不重要；連字符和感嘆號被跳過。
    VAR value = UO.EUO2ID('b-!')
    UO.Print(CStr(value))
END SUB
```

**參數與執行說明:**

- 大小寫並不重要；連字符和感嘆號被跳過。

### 空白條目

```vb
# 空白條目
#
# 將基數 26 中的文字表示法 EasyUO 解碼為 A=0。
#
# Integer — 接收到的 32 位數值；這不是 hex 字串。

SUB Main()
    # A 編碼零；結果並沒有顯示找到了物件。

    # A 編碼零；結果並沒有顯示找到了物件。
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**參數與執行說明:**

- A 編碼零；結果並沒有顯示找到了物件。

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
