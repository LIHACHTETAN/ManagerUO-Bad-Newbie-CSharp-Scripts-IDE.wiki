# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。

## 完整語法

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## 參數

- `gumpId` — 可選的第一個Integer的形式為（gumpId，identifier）和（gumpId，identifier，key）。 Integer 或數字字串：首先搜尋 GumpID/serial 的精確匹配，然後搜尋與 0 的索引。 -1 是該腳本選擇的 Gump，如果它不存在，則它是目前清單中的最後一個。其他負Integer保留32位元ID。這是一個選擇器，與 NumGump* 中嚴格的 GumpIndex 相反。
- `identifier` — String 不區分大小寫。傳回部分列出了所有支援的值和結果類型。未知名稱傳回空字串。
- `key` — 可選Integer，預設-1。索引為0的為button/text/object/command；這不是ID控制的。負索引和越界為 button 提供 0 或為文字欄位提供空字串。 identifier的其餘部分不使用key。

## 傳回值

結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen — 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本 key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0, string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- SelectGump/InfoGump 指定僅在目前runtime 中選擇的視窗。如果選定的視窗關閉，則使用目前清單中的最後一項，這不一定是時間上最新的項。
- textlen/text指的是可用的文字控件，不是伺服器包的原始字串池。 object/command 指的是整個即時控制樹。來自不同列表的索引不能混合。
- 每個呼叫分別讀取當前狀態。對於匹配的 serial、GumpID 和列表，請使用 GetGumpInfo。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetGump

讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。 SelectGump/InfoGump 指定僅在目前runtime 中選擇的視窗。如果選定的視窗關閉，則使用目前清單中的最後一項，這不一定是時間上最新的項。 textlen/text指的是可用的文字控件，不是伺服器包的原始字串池。 object/command 指的是整個即時控制樹。來自不同列表的索引不能混合。每個呼叫分別讀取當前狀態。對於匹配的 serial、GumpID 和列表，請使用 GetGumpInfo。

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGump`.

#### 2. GetGump

`GetGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGump`.

#### 3. GetGump

`GetGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGump`.

#### 4. GetGump

`GetGump` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetGumpValue`。

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetGump`.

#### 5. GetGumpValue

`GetGumpValue` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetGumpValue`.

外部命令的結果：結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen — 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本 key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0, string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.


## 範例

### 讀取所選視窗的ID

```vb
# 讀取所選視窗的ID
#
# 讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。
#
# 結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen —
# 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下；
# objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本
# key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0,
# string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.

SUB Main()
    # gumpid 和 serial 傳回 hex 中格式化的行；不需要額外的Hex。空白行表示讀取時沒有視窗。

    # gumpid 和 serial 傳回 hex 中格式化的行；不需要額外的Hex。空白行表示讀取時沒有視窗。
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**參數與執行說明:**

- gumpid 和 serial 傳回 hex 中格式化的行；不需要額外的Hex。空白行表示讀取時沒有視窗。

### 列表 ButtonID

```vb
# 列表 ButtonID
#
# 讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。
#
# 結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen —
# 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下；
# objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本
# key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0,
# string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.

SUB Main()
    # buttonlen — 按鈕數量； i 是從 0 到 count-1 的行的索引。 button - ID 為答案，而非圖形或索引。更換視窗時，請重新閱讀清單。

    # buttonlen — 按鈕數量； i 是從 0 到 count-1 的行的索引。 button - ID 為答案，而非圖形或索引。更換視窗時，請重新閱讀清單。
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- buttonlen — 按鈕數量； i 是從 0 到 count-1 的行的索引。 button - ID 為答案，而非圖形或索引。更換視窗時，請重新閱讀清單。

### 選擇後閱讀文本

```vb
# 選擇後閱讀文本
#
# 讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。
#
# 結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen —
# 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下；
# objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本
# key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0,
# string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - 例如 GumpID/serial，將 ID 替換為所需的形狀。 text 和 key=0 讀取第一個可用的文字控制項；這是與 button 不同的清單。
    # SelectGump 報告指定視窗不存在，但不阻塞後續讀取：如有必要，單獨檢查傳回的 gumpid。

    # 0x12345678 - 例如 GumpID/serial，將 ID 替換為所需的形狀。 text 和 key=0 讀取第一個可用的文字控制項；這是與 button 不同的清單。
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 0x12345678 - 例如 GumpID/serial，將 ID 替換為所需的形狀。 text 和 key=0 讀取第一個可用的文字控制項；這是與 button 不同的清單。
- SelectGump 報告指定視窗不存在，但不阻塞後續讀取：如有必要，單獨檢查傳回的 gumpid。

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
