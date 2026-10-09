# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或目前清單的最後一個元素。

## 完整語法

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## 參數

- `identifier` — String 不區分大小寫。傳回部分列出了所有支援的值和結果類型。未知名稱傳回空字串。
- `key` — 可選Integer，預設-1。索引為0的為button/text/object/command；這不是ID控制的。負索引和越界為 button 提供 0 或為文字欄位提供空字串。 identifier的其餘部分不使用key。

## 傳回值

結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen — 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本 key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0, string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- SelectGump/InfoGump 指定僅在目前runtime 中選擇的視窗。如果選定的視窗關閉，則使用目前清單中的最後一項，這不一定是時間上最新的項。
- textlen/text指的是可用的文字控件，不是伺服器包的原始字串池。 object/command 指的是整個即時控制樹。來自不同列表的索引不能混合。
- 每個呼叫分別讀取當前狀態。對於匹配的 serial、GumpID 和列表，請使用 GetGumpInfo。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. LastGump

讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或目前清單的最後一個元素。

報名表：
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `LastGump`.

#### 2. LastGump

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

SelectGump/InfoGump 僅在目前 runtime 中設定所選視窗。如果選定的視窗關閉，則使用目前清單中的最後一項，這不一定是時間上最新的項。

測試片段C#：
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `LastGump`.

#### 3. GetGumpValue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

textlen/text指的是可用的文字控件，不是伺服器包的原始字串池。 object/command 指的是整個即時控制樹。來自不同列表的索引不能混合。

測試片段C#：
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

結果的類型取決於 identifier. Integer: buttonlen — 常規按鈕的數量； button — ButtonID 按索引 key; textlen — 可用文字元素的數量； injid — 目前視窗索引； replyed — 0 （不儲存回應歷史記錄）； inclient — 1 對於找到的即時窗口， 0 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String: serial 和 gumpid — hex-0xXXXXXXXXX行； text — 依索引排列的元素文本 key; object ——控制類型名稱； command — 控制項的描述（類型， page, ID、座標、尺寸和支援的欄位）。如果沒有窗口，則為數字 identifier 給 0, string - 空字串。 injid=0 也是一個有效的第一個索引：就其本身而言 0 並不能證明沒有窗口。這不是 Array 而不是 Pascal TGumpInfo.


## 範例

### 讀取所選視窗的ID

```vb
# 讀取所選視窗的ID
#
# 讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或
# 目前清單的最後一個元素。
#
# 結果的類型取決於identifier。 Integer：buttonlen — 常規按鈕數量；button—
# ButtonID 依索引 key; textlen — 可用文字元素的數量；injid - 目前索引
# 窗戶；replyed - 0（不儲存回應歷史記錄）；inclient - 1 用於找到的即時窗口，0
# 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String：serial 和
# gumpid - hex-字串0xXXXXXXXX；text — 索引 key 處的元素文字；object——型別名稱
# 控制； command - 控制的描述（類型、page、ID、座標、尺寸和支援的
# 字段）。如果沒有窗口，數字 identifier 給出 0，字串 - 空字串。 injid=0
# 也是有效的第一個索引：0 本身並不能證明不存在視窗。這不是
# Array 而不是 Pascal TGumpInfo。

SUB Main()
    # gumpid 和 serial 傳回 hex 中格式化的行；不需要額外的Hex。空
    # 線條表示閱讀時沒有視窗。

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**參數與執行說明:**

- gumpid 和 serial 傳回 hex 中格式化的行；不需要額外的Hex。空白行表示讀取時沒有視窗。

### 列表 ButtonID

```vb
# 列表 ButtonID
#
# 讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或
# 目前清單的最後一個元素。
#
# 結果的類型取決於identifier。 Integer：buttonlen — 常規按鈕數量；button—
# ButtonID 依索引 key; textlen — 可用文字元素的數量；injid - 目前索引
# 窗戶；replyed - 0（不儲存回應歷史記錄）；inclient - 1 用於找到的即時窗口，0
# 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String：serial 和
# gumpid - hex-字串0xXXXXXXXX；text — 索引 key 處的元素文字；object——型別名稱
# 控制； command - 控制的描述（類型、page、ID、座標、尺寸和支援的
# 字段）。如果沒有窗口，數字 identifier 給出 0，字串 - 空字串。 injid=0
# 也是有效的第一個索引：0 本身並不能證明不存在視窗。這不是
# Array 而不是 Pascal TGumpInfo。

SUB Main()
    # buttonlen — 按鈕數量； i 是從 0 到 count-1 的行的索引。 button - ID 為答案，不是
    # 圖形而不是索引。更換視窗時，請重新閱讀清單。

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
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
# 讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或
# 目前清單的最後一個元素。
#
# 結果的類型取決於identifier。 Integer：buttonlen — 常規按鈕數量；button—
# ButtonID 依索引 key; textlen — 可用文字元素的數量；injid - 目前索引
# 窗戶；replyed - 0（不儲存回應歷史記錄）；inclient - 1 用於找到的即時窗口，0
# 在缺席的情況下； objectcount — 即時控制的數量，包括嵌套控制項。 String：serial 和
# gumpid - hex-字串0xXXXXXXXX；text — 索引 key 處的元素文字；object——型別名稱
# 控制； command - 控制的描述（類型、page、ID、座標、尺寸和支援的
# 字段）。如果沒有窗口，數字 identifier 給出 0，字串 - 空字串。 injid=0
# 也是有效的第一個索引：0 本身並不能證明不存在視窗。這不是
# Array 而不是 Pascal TGumpInfo。

SUB Main()
    # 0x12345678 - 例如 GumpID/serial，將 ID 替換為所需的形狀。 text 和 key=0 先讀取
    # 可存取的文字控制項；這是與 button 不同的清單。
    # SelectGump 報告指定視窗不存在，但不阻塞後續讀取：當
    # 如有必要，請單獨檢查返回的gumpid。

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 0x12345678 - 例如 GumpID/serial，將 ID 替換為所需的形狀。 text 和 key=0 讀取第一個可用的文字控制項；這是與 button 不同的清單。
- SelectGump 報告指定視窗不存在，但不阻塞後續讀取：如有必要，單獨檢查傳回的 gumpid。

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
