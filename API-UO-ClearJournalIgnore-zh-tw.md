# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除所有文字過濾器 JournalManager。

## 完整語法

```text
UO.ClearJournalIgnore() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 刪除過濾器不會刪除歷史記錄或取消 AddChatUserIgnore 名稱過濾器。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除所有 JournalManager 文字過濾器。此階段稱為`ClearJournalIgnore`。刪除過濾器不會刪除歷史記錄或取消 AddChatUserIgnore 名稱過濾器。

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

`ClearJournalIgnore` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

`ClearYokoIgnoredText` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `ClearYokoIgnoredText`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除所有文字過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除所有文字過濾器 JournalManager。

    # 刪除所有文字過濾器 JournalManager。
    UO.ClearJournalIgnore()
END SUB
```

**參數與執行說明:**

- 刪除所有文字過濾器 JournalManager。

### 設定後清除

```vb
# 設定後清除
#
# 刪除所有文字過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 允許再次顯示文字 You see。

    # 允許再次顯示文字 You see。
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**參數與執行說明:**

- 允許再次顯示文字 You see。

### 重新清洗

```vb
# 重新清洗
#
# 刪除所有文字過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
