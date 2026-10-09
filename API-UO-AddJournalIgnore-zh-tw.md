# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

為遊戲日誌條目 ClassicUO 新增本地文字過濾器。

## 完整語法

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## 參數

- `Str` — 用於在日誌條目的文字中搜尋的非空白文字片段。

## 傳回值

`Unit`。該命令不傳回匹配數。

## 行為

- 文字的邊緣被切斷；不添加空行。檢查記錄時，以不區分大小寫的方式搜尋子字串。匹配的條目本地隱藏在客戶端日誌中；伺服器未收到過濾器。 `UO.ClearJournalIgnore()` 清除所有新增的文字篩選器。已顯示的項目在清除後不會恢復。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

為 ClassicUO 遊戲日誌條目新增本機文字篩選器。此階段稱為`AddJournalIgnore`。文字的邊緣被切斷；不添加空行。檢查記錄時，以不區分大小寫的方式搜尋子字串。匹配的條目本地隱藏在客戶端日誌中；伺服器未收到過濾器。 `UO.ClearJournalIgnore()` 清除所有新增的文字篩選器。已顯示的項目在清除後不會恢復。

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

`AddJournalIgnore` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

`AddYokoIgnoredText` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `AddYokoIgnoredText`.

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

外部指令結果：`Unit`。該命令不傳回匹配數。


## 範例

### 隱藏包含此短語的新貼文。

```vb
# 隱藏包含此短語的新貼文。
#
# 為遊戲日誌條目 ClassicUO 新增本地文字過濾器。
#
# `Unit`。該命令不傳回匹配數。

SUB Main()
    # 隱藏包含此短語的新貼文。

    # 隱藏包含此短語的新貼文。
    UO.AddJournalIgnore('You see')
END SUB
```

**參數與執行說明:**

- 隱藏包含此短語的新貼文。

### 過濾器搜尋不區分大小寫的子字串。

```vb
# 過濾器搜尋不區分大小寫的子字串。
#
# 為遊戲日誌條目 ClassicUO 新增本地文字過濾器。
#
# `Unit`。該命令不傳回匹配數。

SUB Main()
    # 過濾器搜尋不區分大小寫的子字串。

    # 過濾器搜尋不區分大小寫的子字串。
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**參數與執行說明:**

- 過濾器搜尋不區分大小寫的子字串。

### 多個呼叫添加獨立的文字過濾器。

```vb
# 多個呼叫添加獨立的文字過濾器。
#
# 為遊戲日誌條目 ClassicUO 新增本地文字過濾器。
#
# `Unit`。該命令不傳回匹配數。

SUB Main()
    # 多個呼叫添加獨立的文字過濾器。

    # 多個呼叫添加獨立的文字過濾器。
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**參數與執行說明:**

- 多個呼叫添加獨立的文字過濾器。

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
