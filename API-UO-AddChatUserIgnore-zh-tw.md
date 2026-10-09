# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。

## 完整語法

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## 參數

- `UserName` — 記錄寄件人的姓名。空值或包含空格的值將被忽略；邊緣空間被移除。

## 傳回值

`Unit`。該命令不會傳回新增成功的訊息。

## 行為

- 寄件者姓名比較不區分大小寫。來自符合名稱的訊息被本機日誌過濾器隱藏；這不會阻止伺服器上的玩家。 `UO.ClearChatUserIgnore()` 清除整個本機名稱清單。清除過濾器不會恢復已從顯示中排除的記錄。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。此階段稱為`AddChatUserIgnore`。寄件者姓名比較不區分大小寫。來自符合名稱的訊息被本機日誌過濾器隱藏；這不會阻止伺服器上的玩家。 `UO.ClearChatUserIgnore()` 清除整個本機名稱清單。清除過濾器不會恢復已從顯示中排除的記錄。

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

`AddChatUserIgnore` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

`AddYokoIgnoredUser` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

`ShouldDisplay` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `ShouldDisplay`.

外部指令結果：`Unit`。該命令不會傳回新增成功的訊息。


## 範例

### 在目前租用戶中隱藏此名稱下的新日誌條目。

```vb
# 在目前租用戶中隱藏此名稱下的新日誌條目。
#
# 將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。
#
# `Unit`。該命令不會傳回新增成功的訊息。

SUB Main()
    # 在目前租用戶中隱藏此名稱下的新日誌條目。

    # 在目前租用戶中隱藏此名稱下的新日誌條目。
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**參數與執行說明:**

- 在目前租用戶中隱藏此名稱下的新日誌條目。

### 透過字串變數傳遞名稱。

```vb
# 透過字串變數傳遞名稱。
#
# 將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。
#
# `Unit`。該命令不會傳回新增成功的訊息。

SUB Main()
    # 透過字串變數傳遞名稱。

    # 透過字串變數傳遞名稱。
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**參數與執行說明:**

- 透過字串變數傳遞名稱。

### 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。

```vb
# 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。
#
# 將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。
#
# `Unit`。該命令不會傳回新增成功的訊息。

SUB Main()
    # 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。

    # 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**參數與執行說明:**

- 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
