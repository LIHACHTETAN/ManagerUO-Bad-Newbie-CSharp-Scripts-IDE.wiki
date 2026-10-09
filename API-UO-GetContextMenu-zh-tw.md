# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前上下文選單模型的項目字串。

## 完整語法

```text
UO.GetContextMenu() -> Any
```

## 參數

沒有參數。

## 傳回值

來自 ServerMenus.Context.GetYokoItems() 的 Array 行；如果沒有模型，則為空數組。

## 行為

- 不發送 RequestContextMenu 也不等待伺服器回應。要獲得新選單，請先單獨請求並等待模型出現。 ClearContextMenu 讀取後刪除模型。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取目前上下文選單模型的項目字串。此階段稱為`GetContextMenu`。不發送 RequestContextMenu 也不等待伺服器回應。要獲得新選單，請先單獨請求並等待模型出現。 ClearContextMenu讀取後刪除模型。

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 3. StringArray

`StringArray` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `StringArray`.

#### 4. GetContextMenu

`GetContextMenu` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetContextMenu`.

#### 5. GetYokoItems

`GetYokoItems` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `GetYokoItems`.

#### 6. GetYokoItems

`GetYokoItems` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `GetYokoItems`.

外部指令的結果：來自 ServerMenus.Context.GetYokoItems() 的 Array 行；如果沒有模型，則為空數組。


## 範例

### 讀取目前選單

```vb
# 讀取目前選單
#
# 讀取目前上下文選單模型的項目字串。
#
# 來自 ServerMenus.Context.GetYokoItems() 的 Array 行；如果沒有模型，則為空數組。

SUB Main()
    # 讀取現有模型。

    # 讀取現有模型。
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**參數與執行說明:**

- 讀取現有模型。

### 請求並稍後閱讀

```vb
# 請求並稍後閱讀
#
# 讀取目前上下文選單模型的項目字串。
#
# 來自 ServerMenus.Context.GetYokoItems() 的 Array 行；如果沒有模型，則為空數組。

SUB Main()
    # 500 ms - 範例暫停，不保證伺服器回應；空數組是可以接受的。

    # 500 ms - 範例暫停，不保證伺服器回應；空數組是可以接受的。
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**參數與執行說明:**

- 500 ms - 範例暫停，不保證伺服器回應；空數組是可以接受的。

### 清洗前的照片

```vb
# 清洗前的照片
#
# 讀取目前上下文選單模型的項目字串。
#
# 來自 ServerMenus.Context.GetYokoItems() 的 Array 行；如果沒有模型，則為空數組。

SUB Main()
    # 清除選單模型後儲存的陣列不會消失。

    # 清除選單模型後儲存的陣列不會消失。
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**參數與執行說明:**

- 清除選單模型後儲存的陣列不會消失。

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
