# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開啟伺服器 Gump 的詳細文字檢查器。

## 完整語法

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

## 參數

- `gump` — 可選視窗選擇器。 Integer 或數字字串：首先搜尋 GumpID/serial 的精確匹配，然後搜尋與 0 的索引。 -1 是該腳本選擇的 Gump，如果它不存在，則它是目前清單中的最後一個。其他負Integer保留32位元ID。這是一個選擇器，與 NumGump* 中嚴格的 GumpIndex 相反。

## 傳回值

Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 檢查器顯示 serial/GumpID、位置、尺寸、頁面、按鈕及其 ButtonID、開關、輸入欄位和控制樹。可以選擇和複製文字。
- 不帶參數的 InfoGump 使用所選/最後一個視窗。不含參數的InfoGumps顯示所有視窗的索引表和ID。這兩個指令的參數都會開啟一個視窗的詳細檢查器。
- 開啟詳細檢查器使被檢查的口令選擇為SendGumpSelect(buttonId)。如果沒有窗口，則顯示一則訊息；這不會傳回 Boolean。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. InfoGump

開啟伺服器 Gump 的詳細文字檢查器。

報名表：
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。

測試片段C#：
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InfoGump`.

#### 2. InfoGump

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

檢查器顯示 serial/GumpID、位置、尺寸、頁面、按鈕及其 ButtonID、開關、輸入欄位和控制樹。可以選擇和複製文字。

測試片段C#：
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `InfoGump`.

#### 3. ShowGumpInspector

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

不帶參數的 InfoGump 使用所選/最後一個視窗。不含參數的InfoGumps顯示所有視窗的索引表和ID。這兩個指令的參數都會開啟一個視窗的詳細檢查器。

測試片段C#：
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ShowGumpInspector`.

Unit - 不回傳任何內容。此結果不能解釋為伺服器或Boolean的確認。


## 範例

### 打開檢查器

```vb
# 打開檢查器
#
# 開啟伺服器 Gump 的詳細文字檢查器。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 無參數：InfoGump 顯示所選/最後一個窗口，InfoGumps 顯示窗口列表。

    UO.InfoGump()
END SUB
```

**參數與執行說明:**

- 無參數：InfoGump 顯示所選/最後一個窗口，InfoGumps 顯示窗口列表。

### 研究具體ID

```vb
# 研究具體ID
#
# 開啟伺服器 Gump 的詳細文字檢查器。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 0x87654321 是具有最高有效位元的 ID 的範例。精確比較，不被上一個替換
    # 視窗。

    UO.InfoGump(0x87654321)
END SUB
```

**參數與執行說明:**

- 0x87654321 是具有最高有效位元的 ID 的範例。它被精確地比較並且不被最後一個視窗取代。

### 查看列表，然後查看特定窗口

```vb
# 查看列表，然後查看特定窗口
#
# 開啟伺服器 Gump 的詳細文字檢查器。
#
# Unit - 不回傳任何內容。結果不能被解釋為來自伺服器的確認或
# Boolean.

SUB Main()
    # 第一次呼叫顯示列表。然後讀取第一個視窗的GumpID並詳細
    # 檢查員；如果ID相同，則選擇第一個匹配。

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**參數與執行說明:**

- 第一次呼叫顯示列表。然後讀取第一個視窗的GumpID並開啟詳細檢查器；如果ID相同，則選擇第一個符合。

---

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
