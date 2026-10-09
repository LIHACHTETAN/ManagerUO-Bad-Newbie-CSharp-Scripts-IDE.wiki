# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過相容解析器 CloseSimpleGump 關閉選定的伺服器 gump。

## 完整語法

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## 參數

- `gumpId` — 可選Integer/數值。解析器首先尋找符合的 server/local serial，然後尋找伺服器 gump 的索引。如果沒有參數，則傳遞 -1 並選擇最後一個 gump。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 名為 gumpId 的參數不保證只搜尋 ID。 CloseGumpUnsafe 為伺服器 gump 傳送按鈕 0，然後刪除本機視窗。如果未找到 gump，則不執行任何操作。這不是CancelMenu，也不是清除待處理的WaitGump。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

透過相容的 CloseSimpleGump 解析器關閉選定的伺服器 gump。此階段稱為`CloseSimpleGump`。名為 gumpId 的參數不保證只搜尋 ID。 CloseGumpUnsafe 為伺服器 gump 傳送按鈕 0，然後刪除本機視窗。如果未找到 gump，則不執行任何操作。這不是CancelMenu，也不是清除待處理的WaitGump。

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

`CloseSimpleGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

`ResolveGumpUnsafe` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

`CloseGumpUnsafe` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CloseGumpUnsafe`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 關閉最後一個gump

```vb
# 關閉最後一個gump
#
# 透過相容解析器 CloseSimpleGump 關閉選定的伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # 不含參數的形式選擇最後一個可用的伺服器 gump。

    # 不含參數的形式選擇最後一個可用的伺服器 gump。
    UO.CancelGump()
END SUB
```

**參數與執行說明:**

- 不含參數的形式選擇最後一個可用的伺服器 gump。

### 由已知 ID 關閉 gump

```vb
# 由已知 ID 關閉 gump
#
# 透過相容解析器 CloseSimpleGump 關閉選定的伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # 使用第一個gump的實際ID；該清單可能會在呼叫之間發生變化。

    # 使用第一個gump的實際ID；該清單可能會在呼叫之間發生變化。
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**參數與執行說明:**

- 使用第一個gump的實際ID；該清單可能會在呼叫之間發生變化。

### 顯式最後一個索引

```vb
# 顯式最後一個索引
#
# 透過相容解析器 CloseSimpleGump 關閉選定的伺服器 gump。
#
# Unit - 沒有回傳值。

SUB Main()
    # 值 -1 明確選擇解析器中的最後一個 gump。

    # 值 -1 明確選擇解析器中的最後一個 gump。
    UO.CancelGump(-1)
END SUB
```

**參數與執行說明:**

- 值 -1 明確選擇解析器中的最後一個 gump。

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
