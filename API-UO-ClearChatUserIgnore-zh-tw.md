# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。

## 完整語法

```text
UO.ClearChatUserIgnore() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 刪除過濾器不會刪除歷史條目或取消 AddJournalIgnore 文字過濾器。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。此階段稱為`ClearChatUserIgnore`。刪除過濾器不會刪除歷史記錄條目或取消 AddJournalIgnore 文字過濾​​器。

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

`ClearChatUserIgnore` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

`ClearYokoIgnoredUsers` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `ClearYokoIgnoredUsers`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 清除狀態

```vb
# 清除狀態
#
# 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。

    # 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。
    UO.ClearChatUserIgnore()
END SUB
```

**參數與執行說明:**

- 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。

### 設定後清除

```vb
# 設定後清除
#
# 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 允許代表 Vendor 再次顯示訊息。

    # 允許代表 Vendor 再次顯示訊息。
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**參數與執行說明:**

- 允許代表 Vendor 再次顯示訊息。

### 重新清洗

```vb
# 重新清洗
#
# 刪除所有不區分大小寫的寄件者姓名過濾器 JournalManager。
#
# Unit - 沒有回傳值。

SUB Main()
    # 清除空集是可以接受的，並且不會建立新設定。

    # 清除空集是可以接受的，並且不會建立新設定。
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**參數與執行說明:**

- 清除空集是可以接受的，並且不會建立新設定。

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
