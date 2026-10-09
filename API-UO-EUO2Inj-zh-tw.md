# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將基數 26 中的文字表示法 EasyUO 解碼為 A=0。

## 完整語法

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## 參數

- `easyValue` — 字串/值 EasyUO。字母轉換為大寫；非字母字元將被跳過。

## 傳回值

String — 產生的 serial 的 hex 字串 Injection。

## 行為

- 依序計算value=value*26+(letter-A)。 uint 累加器運行 unchecked，因此溢位會圍繞 32 位元。空字串和不帶字母的字串給出 0。不要尋找世界上的任何物體。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. EUO2Inj

將字母符號 EasyUO 解碼為基礎 26，其中 A=0。依序計算value=value*26+(letter-A)。 uint 累加器運行 unchecked，因此溢位會圍繞 32 位元。空字串和不帶字母的字串給出 0。不要尋找世界上的任何物體。

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `EUO2Inj`.

外部指令的結果：String - hex-接收到的serial的字串Injection。


## 範例

### 單字母值

```vb
# 單字母值
#
# 將基數 26 中的文字表示法 EasyUO 解碼為 A=0。
#
# String — 產生的 serial 的 hex 字串 Injection。

SUB Main()
    # B 編碼數字 1。

    # B 編碼數字 1。
    VAR value = UO.EUO2Inj('B')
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
# String — 產生的 serial 的 hex 字串 Injection。

SUB Main()
    # 大小寫並不重要；連字符和感嘆號被跳過。

    # 大小寫並不重要；連字符和感嘆號被跳過。
    VAR value = UO.EUO2Inj('b-!')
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
# String — 產生的 serial 的 hex 字串 Injection。

SUB Main()
    # A 編碼零；結果並沒有顯示找到了物件。

    # A 編碼零；結果並沒有顯示找到了物件。
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**參數與執行說明:**

- A 編碼零；結果並沒有顯示找到了物件。

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
