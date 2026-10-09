# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從用戶 Windows registry EasyUO 讀取一行。

## 完整語法

```text
UO.GetEasyUO(number:Any) -> String
```

## 參數

- `number` — Integer/NumberConversions.ToInt 轉換後的值。形成十進位名稱 registry value。

## 傳回值

String - 值 HKCU\Software\EasyUO\<number>；如果不存在，則檢查名稱 *<number>。如果沒有鍵/值或在 Windows 之外，則傳回空字串。

## 行為

- 閱讀不會創造鑰匙或進入遊戲世界。舊版 registry 介面與 GetGlobal 不同。系統存取錯誤registry可能會擴散；bridge中沒有單獨的catch。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetEasyUO

從用戶 Windows registry EasyUO 讀取一行。此階段稱為`GetEasyUO`。閱讀不會創造鑰匙或進入遊戲世界。舊版 registry 介面與 GetGlobal 不同。系統存取錯誤registry可能會擴散；bridge中沒有單獨的catch。

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetEasyUO`.

#### 2. GetEasyUO

`GetEasyUO` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetEasyUO`.

外部指令結果：String - 值 HKCU\Software\EasyUO\<number>；如果不存在，則檢查名稱 *<number>。如果沒有鍵/值或在 Windows 之外，則傳回空字串。


## 範例

### 讀取條目 1

```vb
# 讀取條目 1
#
# 從用戶 Windows registry EasyUO 讀取一行。
#
# String - 值 HKCU\Software\EasyUO\<number>；如果不存在，則檢查名稱 *<number>。如果沒有鍵/值或在 Windows 之外，則傳回空字串。

SUB Main()
    # 首先讀取名稱 1，然後讀取 *1。

    # 首先讀取名稱 1，然後讀取 *1。
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**參數與執行說明:**

- 首先讀取名稱 1，然後讀取 *1。

### 檢查空結果

```vb
# 檢查空結果
#
# 從用戶 Windows registry EasyUO 讀取一行。
#
# String - 值 HKCU\Software\EasyUO\<number>；如果不存在，則檢查名稱 *<number>。如果沒有鍵/值或在 Windows 之外，則傳回空字串。

SUB Main()
    # 空字串可以是沒有值或儲存的空文字。

    # 空字串可以是沒有值或儲存的空文字。
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**參數與執行說明:**

- 空字串可以是沒有值或儲存的空文字。

### 已存號碼

```vb
# 已存號碼
#
# 從用戶 Windows registry EasyUO 讀取一行。
#
# String - 值 HKCU\Software\EasyUO\<number>；如果不存在，則檢查名稱 *<number>。如果沒有鍵/值或在 Windows 之外，則傳回空字串。

SUB Main()
    # 此數字標識 registry value，而不是物件的 serial。

    # 此數字標識 registry value，而不是物件的 serial。
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**參數與執行說明:**

- 此數字標識 registry value，而不是物件的 serial。

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
