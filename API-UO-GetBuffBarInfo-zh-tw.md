# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回目前角色的快照 buff icons。

## 完整語法

```text
UO.GetBuffBarInfo() -> Any
```

## 參數

沒有參數。

## 傳回值

Array 行格式為 type|graphic|remainingMilliseconds|text。 remainingMilliseconds=-1 為 Timer=uint.MaxValue；否則為 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。

## 行為

- 資料取自Player.BuffIcons.Values，無需向伺服器請求。 remainingMilliseconds 值是指客戶端定時器，可能已經過時；-1 表示無限期定時器，而不是錯誤。 Text 可以包含 |字符，因此預計不會恰好有四個素詞。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

傳回目前角色的快照 buff icons。此階段稱為`GetBuffBarInfo`。資料取自Player.BuffIcons.Values，無需向伺服器請求。 remainingMilliseconds值是指客戶端定時器，可能已經過時；-1 表示無限期定時器，而不是錯誤。 Text 可包含 |字符，因此預計不會恰好有四個素詞。

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

`GetBuffBarInfo` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetBuffBarInfo`.

外部指令的結果：Array 行，格式為 type|graphic|remainingMilliseconds|text。 remainingMilliseconds=-1 為 Timer=uint.MaxValue；否則為 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。


## 範例

### 顯示快照 buff bar

```vb
# 顯示快照 buff bar
#
# 傳回目前角色的快照 buff icons。
#
# Array 行格式為 type|graphic|remainingMilliseconds|text。 remainingMilliseconds=-1 為
# Timer=uint.MaxValue；否則為 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。

SUB Main()
    # 每行包含 type、graphic、計時器的剩餘部分和文字。

    # 每行包含 type、graphic、計時器的剩餘部分和文字。
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**參數與執行說明:**

- 每行包含 type、graphic、計時器的剩餘部分和文字。

### 已知數量 buffs

```vb
# 已知數量 buffs
#
# 傳回目前角色的快照 buff icons。
#
# Array 行格式為 type|graphic|remainingMilliseconds|text。 remainingMilliseconds=-1 為
# Timer=uint.MaxValue；否則為 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。

SUB Main()
    # 大小反映了目前客戶端圖示。

    # 大小反映了目前客戶端圖示。
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**參數與執行說明:**

- 大小反映了目前客戶端圖示。

### 休息後的新鏡頭

```vb
# 休息後的新鏡頭
#
# 傳回目前角色的快照 buff icons。
#
# Array 行格式為 type|graphic|remainingMilliseconds|text。 remainingMilliseconds=-1 為
# Timer=uint.MaxValue；否則為 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。

SUB Main()
    # 新的呼叫重新讀取目前集合；舊陣列仍然是快照。

    # 新的呼叫重新讀取目前集合；舊陣列仍然是快照。
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**參數與執行說明:**

- 新的呼叫重新讀取目前集合；舊陣列仍然是快照。

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
