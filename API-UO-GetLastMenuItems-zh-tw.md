# UO.GetLastMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取已開啟的舊伺服器選單的項目。

## 完整語法

```text
UO.GetLastMenuItems() -> Any
```

## 參數

沒有參數。

## 傳回值

Array線。項目名稱/描述行 GetYokoItems。缺少合適的選單會導致空數組。

## 行為

- 選擇照片 ServerMenus 的最後一個選單。該命令不會開啟選單，不會放置 hook 並且不會選擇該項目。這不是上下文選單，也不是常規伺服器 gump。
- 此順序對應於模型的點。此清單是一個快照；後續選單變更不會更新已儲存的陣列。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取已開啟的舊伺服器選單的項目。此階段稱為`GetLastMenuItems`。選擇ServerMenus快照的最後一個選單。該指令不會開啟選單，不會放置 hook 並且不會選擇該項目。這不是上下文選單，也不是常規伺服器 gump。此順序對應於模型的點。此清單是一個快照；後續選單變更不會更新已儲存的陣列。

```csharp
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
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

#### 4. GetLastMenuItems

`GetLastMenuItems` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLastMenuItems`.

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

外部指令的結果：Array 行。項目名稱/描述行 GetYokoItems。缺少合適的選單會導致空數組。


## 範例

### 顯示所有項目

```vb
# 顯示所有項目
#
# 讀取已開啟的舊伺服器選單的項目。
#
# Array線。項目名稱/描述行 GetYokoItems。缺少合適的選單會導致空數組。

SUB Main()
    # 空數組是循環安全的。

    # 空數組是循環安全的。
    VAR items = UO.GetLastMenuItems()
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**參數與執行說明:**

- 空數組是循環安全的。

### 第一點

```vb
# 第一點
#
# 讀取已開啟的舊伺服器選單的項目。
#
# Array線。項目名稱/描述行 GetYokoItems。缺少合適的選單會導致空數組。

SUB Main()
    # 索引 0 在檢查大小後只讀。

    # 索引 0 在檢查大小後只讀。
    VAR items = UO.GetLastMenuItems()
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**參數與執行說明:**

- 索引 0 在檢查大小後只讀。

### 關閉前儲存快照

```vb
# 關閉前儲存快照
#
# 讀取已開啟的舊伺服器選單的項目。
#
# Array線。項目名稱/描述行 GetYokoItems。缺少合適的選單會導致空數組。

SUB Main()
    # 取消伺服器選單後，陣列仍然可用。

    # 取消伺服器選單後，陣列仍然可用。
    VAR items = UO.GetLastMenuItems()
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**參數與執行說明:**

- 取消伺服器選單後，陣列仍然可用。

---

[ru](API-UO-GetLastMenuItems) · [en](API-UO-GetLastMenuItems-en) · [uk](API-UO-GetLastMenuItems-uk) · [de](API-UO-GetLastMenuItems-de) · [fr](API-UO-GetLastMenuItems-fr) · [it](API-UO-GetLastMenuItems-it) · [es](API-UO-GetLastMenuItems-es) · [zh-tw](API-UO-GetLastMenuItems-zh-tw) · [ja](API-UO-GetLastMenuItems-ja) · [ko](API-UO-GetLastMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
