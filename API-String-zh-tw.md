# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將一個字元重複指定的次數。

## 完整語法

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## 參數

- `count` — 重複次數； <=0 給出一個空字串。非常大的數字需要大量記憶體。
- `value` — 字串形式只取value中的第一個UTF-16，空字串選擇NUL。數位形式將characterCode限制在範圍0..65535；這是一個 UTF-16 char，而不是具有完整 Unicode 代碼的 Chr。
- `characterCode` — 字串形式只取value中的第一個UTF-16，空字串選擇NUL。數位形式將characterCode限制在範圍0..65535；這是一個 UTF-16 char，而不是具有完整 Unicode 代碼的 Chr。

## 傳回值

String - count 重複一個 char。 "abc" 行僅重複 "a"，而不是整個文字。對於 BMP 之外的完整 Unicode 字符，此命令不能取代 Chr。

## 行為

- 在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。
- 線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. BasicString

將一個字元重複指定的次數。在本地運行，不訪問遊戲伺服器。原始字串不會改變：結果必須保存或傳遞。線位置和長度以 UTF-16 為單位計算。 BMP 以外的符號，例如 emoji，佔用兩個單位。這不是位元組數UTF-8。

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicString`.

#### 2. BasicString

`BasicString` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `BasicString`.

外部指令的結果：String - count 重複一個 char。 "abc" 行僅重複 "a"，而不是整個文字。對於 BMP 之外的完整 Unicode 字符，此命令不能取代 Chr。


## 範例

### 分割線

```vb
# 分割線
#
# 將一個字元重複指定的次數。
#
# String - count 重複一個 char。 "abc" 行僅重複 "a"，而不是整個文字。對於 BMP 之外的完整 Unicode 字符，此命令不能取代 Chr。

SUB Main()
    # count=5, value="-".
    # 預期結果：字串-----。 result 儲存表達式的結果；Print 只顯示它。

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- count=5, value="-".
- 預期結果：字串-----。 result 儲存表達式的結果；Print 只顯示它。

### 數字字元代碼

```vb
# 數字字元代碼
#
# 將一個字元重複指定的次數。
#
# String - count 重複一個 char。 "abc" 行僅重複 "a"，而不是整個文字。對於 BMP 之外的完整 Unicode 字符，此命令不能取代 Chr。

SUB Main()
    # characterCode=65 表示A，count=3。
    # 預期結果：字串 AAA。 result 儲存表達式的結果；Print 僅顯示它。

    # characterCode=65 表示A，count=3。
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- characterCode=65 表示A，count=3。
- 預期結果：字串 AAA。 result 儲存表達式的結果；Print 僅顯示它。

### 多字元字串

```vb
# 多字元字串
#
# 將一個字元重複指定的次數。
#
# String - count 重複一個 char。 "abc" 行僅重複 "a"，而不是整個文字。對於 BMP 之外的完整 Unicode 字符，此命令不能取代 Chr。

SUB Main()
    # 僅取 value 中的第一個單元 UTF-16。
    # 預期結果：字串 aaa。 result 儲存表達式的結果；Print 僅顯示它。

    # 僅取 value 中的第一個單元 UTF-16。
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 僅取 value 中的第一個單元 UTF-16。
- 預期結果：字串 aaa。 result 儲存表達式的結果；Print 僅顯示它。

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
