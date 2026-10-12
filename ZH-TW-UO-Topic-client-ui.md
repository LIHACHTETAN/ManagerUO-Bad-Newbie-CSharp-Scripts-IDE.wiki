[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# 客戶端UI

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

顯示訊息、服務視窗、顯示物件並開啟IDE。這些步驟不會取代向伺服器發送語音。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Print | [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](ZH-TW-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](ZH-TW-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](ZH-TW-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](ZH-TW-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](ZH-TW-UO-Topic-client-ui#uo-textclose) |
|簡單的阿甘| [UO.CloseSimpleGump](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](ZH-TW-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](ZH-TW-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 留言

[UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](ZH-TW-UO-Topic-client-ui#uo-fontcolor)

### 視窗

[UO.ClearInfoWindow](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](ZH-TW-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](ZH-TW-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](ZH-TW-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](ZH-TW-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](ZH-TW-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](ZH-TW-UO-Topic-client-ui#uo-snap)

### 物件顯示

[UO.Hide](ZH-TW-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](ZH-TW-UO-Topic-client-ui#uo-morph)

### 人物

[UO.AddFigure](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](ZH-TW-UO-Topic-client-ui#uo-clearfigures)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Print

[參數、結果及所有場景](ZH-TW-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[參數、結果及所有場景](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## 完整指令說明

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

<a name="uo-activatehandle-c-簽章"></a>
### C# 簽章

```csharp
void UO.ActivateHandle();
```

請求 Windows/SDL 將目前用戶端視窗置於最前面。沒有爭論或結果。這是一個視窗命令，而不是一個專案、技能或目標應用程式；實際焦點取決於視窗系統。

<a name="uo-activatehandle-參數"></a>
### 參數

沒有參數。

<a name="uo-activatehandle-傳回值"></a>
### 傳回值

`void`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

<a name="uo-activatehandle-行為"></a>
### 行為

- 客戶端透過SDL升起遊戲視圖視窗。該命令不會發送遊戲資料包或在世界中執行操作。最小化的視窗或視窗系統的限制可能會妨礙實際焦點。
- RequireGameView 需要 Client.Game。如果 ClassicUO 圖形視窗未打開，則橋會拋出 InvalidOperationException。 SDL_RaiseWindow 請求提升現有視窗；關於焦點的決定留給視窗系統。

<a name="uo-activatehandle-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-activatehandle-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1請求將客戶端視窗置於前台---直接腳本"></a>
#### 1。請求將客戶端視窗置於前台。 - 直接腳本

**參數與執行流程：**

- 請求將客戶端視窗置於前台。

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2連接到遊戲之前不要請求視窗焦點---腳本功能"></a>
#### 2。連接到遊戲之前不要請求視窗焦點。 - 腳本功能

**參數與執行流程：**

- 連接到遊戲之前不要請求視窗焦點。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3將視窗操作包裝到可重複使用的過程---腳本類"></a>
#### 3。將視窗操作包裝到可重複使用的過程。 - 腳本類

**參數與執行流程：**

- 將視窗操作包裝到可重複使用的過程。
- 透過輔助過程執行請求。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-activatehandle-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](ZH-TW-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](ZH-TW-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.AddFigure(object? figure);
```

將本地人物新增至 ClassicUO 世界地圖並返回其 ID。該數字儲存在客戶端，不會通知遊戲伺服器。

<a name="uo-addfigure-參數"></a>
### 參數

<a name="uo-addfigure-傳回值"></a>
### 傳回值

`int` 是相加數字的正ID。如果圖形資料不正確或卡片拒絕添加，則返回`0`。將收到的ID轉移到`UO.UpdateFigure`或`UO.RemoveFigure`。

<a name="uo-addfigure-行為"></a>
### 行為

- 為 `WorldMapGump` 建立本地圖形。支援直線、橢圓、矩形、方向箭頭和文字。 `fcWorld`座標遵循地圖變換和比例尺； `fcScreen` 是相對於地圖視窗測量的。將顯示所選面的形狀。

數組格式：`[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`：`0`直線、`1`橢圓、`2`長方形、`3`方向箭頭、`4`文本。 `coord`：`0`world、`1`螢幕。 `color` 使用 Delphi `TColor` (`0x00BBGGRR`) 位元組順序。對於具有世界座標和`x2=0,y2=0`的箭頭，起點是當前角色。採用歷史`brushColor`和`brushStyle`相容；視覺著色並不能保證與Delphi完全匹配。

該圖窗保留在客戶端集合中，直到被刪除/清除或進程結束。更改面只會隱藏屬於另一個面的圖形。
- 至少接受 9 字段。如果worldNum缺失，則使用目前卡；如果沒有文本，則採用空字串。種類僅限於0..4，座標 - 0..1；其他意義為0。負worldNum允許在任何面上顯示。在檢查 SetYokoMapFigure 之前，ID 計數器會遞增，因此被拒絕的件可能會在 ID 中留下間隙。採集WorldMapGump靜態進行中；一個管理器的常規腳本使用通用的持久運行時狀態。
- brushColor和brushStyle保存在條目中，但目前渲染器不使用它們。直線和矩形繪製為輪廓；橢圓由 32 線段組成。僅針對kind=4繪製文字簽名；其他類型不輸出。顏色以 COLORREF 0x00BBGGRR 格式指定輪廓。

<a name="uo-addfigure-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-addfigure-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1遊戲地圖上矩形的紅色輪廓---直接腳本"></a>
#### 1。遊戲地圖上矩形的紅色輪廓 - 直接腳本

**參數與執行流程：**

- kind=2 繪製紅色輪廓。保存具有值 Area 的文本字段，但对于这种类型，不会绘制标签；文本输出 kind=4。

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="uo-addfigure-2從角色到遊戲地圖上的點的箭頭---腳本函數"></a>
#### 2。從角色到遊戲地圖上的點的箭頭 - 腳本函數

**參數與執行流程：**

- 對於 world 座標和 x2=0,y2=0，箭頭的原點取自繪製時角色的位置。 kind=3 的值為 East 的文字不會輸出。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="uo-addfigure-3在當前面的兩點之間創建一條藍線---腳本類"></a>
#### 3。在當前面的兩點之間創建一條藍線。 - 腳本類

**參數與執行流程：**

- 在當前面的兩點之間創建一條藍線。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfigure-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**參數:** `figure` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](ZH-TW-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](ZH-TW-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](ZH-TW-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。

<a name="uo-charprint-參數"></a>
### 參數

- `id` 是物件的序列，而不是 graphic/type 或座標。三參數形式的UO.CharPrint還可以理解self、lasttarget和儲存的物件名稱。對於UO.ClientPrintEx中的SenderID，請使用數字，例如UO.Hex2Int(UO.GetSerial("self")）；字串別名不會被解析為物件。
- `color` 是UO hue，而不是RGB。取該數字的最低有效16位； 0x0044就是一個例子。 -1 變成 0xFFFF 而不是「任何顏色」的意思。這裡沒有使用顏色ConColor。

<a name="uo-charprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-charprint-行為"></a>
### 行為

- 該物件必須存在於載入的世界中且不能被刪除；不會繪製空白文字或遺失的目標。該命令不會從伺服器下載物件。伺服器和其他玩家不會收到此訊息。沒有遊戲窗口，世界上就看不到銘文；它不能取代管理器的系統日誌。
- UO.CharPrint(color, msg) 選擇他的角色。 UO.CharPrint(id, color, msg) 選擇指定物件。兩種形式都使用字體3。 UO.ClientPrintEx 需要按 SenderID、Color、Font、Text 順序排列的所有四個參數。
- 字體編號是 UO，而不是磅值或 Windows 字體名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](ZH-TW-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-charprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-charprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint---1---直接脚本"></a>
#### 1。 UO.CharPrint - 1 - 直接脚本

**參數與執行流程：**

- 第一種形式 CharPrint 將 Ready 置於其字元上方。 ClientPrintEx透過UO.Hex2Int(UO.GetSerial("self")接收它serial）並明確地將字體傳遞給3。銘文不包含任何遊戲模式。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--腳本函數"></a>
#### 2。 UO.CharPrint — 2 — 腳本函數

**參數與執行流程：**

- 目標 — 最後一個目標的serial。零意味著在此範例中沒有要標記的人。選定目標 - 僅本機簽章：目標未受到攻擊且活動伺服器目標未填入。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint---3---場景類"></a>
#### 3。 UO.CharPrint - 3 - 場景類

**參數與執行流程：**

- ShowWeightWarning 在下面完整聲明。她將重量與已知的正極限進行比較，只有在超載時才重寫她的角色；不會扔掉任何東西。轉換。 ToString 將權重轉換為文字。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**參數:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**參數:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**參數:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**參數:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-c-簽章"></a>
### C# 簽章

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

讀取或更改活動設定檔的透明度圓設定。

<a name="uo-circletrans-參數"></a>
### 參數

- `enabled` - int：0 停用，任何非零值啟用。如果沒有參數，則設定是唯讀的。

<a name="uo-circletrans-傳回值"></a>
### 傳回值

不含參數 int 1/0；帶參數的表單回傳 null。

<a name="uo-circletrans-行為"></a>
### 行為

- 在沒有設定檔的情況下閱讀給出0。沒有設定檔的條目會列印錯誤；如果有設定文件，則更改 UseCircleOfTransparency 並儲存設定檔。這是客戶端的視覺客製化。

<a name="uo-circletrans-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-circletrans-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 閱讀不會改變個人資料。

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2啟用透明度---腳本函數"></a>
#### 2。啟用透明度 - 腳本函數

**參數與執行流程：**

- 錄音時透明圈保持開啟。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3恢復先前的值---腳本類"></a>
#### 3。恢復先前的值 - 腳本類

**參數與執行流程：**

- 臨時更改設定後，將恢復已儲存的標誌。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ZH-TW-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ZH-TW-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**參數:** `enabled` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ZH-TW-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ZH-TW-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

<a name="uo-clearfigures-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearFigures();
```

刪除所有自訂地圖形狀及其運行時條目。

<a name="uo-clearfigures-參數"></a>
### 參數

沒有參數。

<a name="uo-clearfigures-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-clearfigures-行為"></a>
### 行為

- 清除 WorldMapGump.ClearYokoMapFigures 併狀態.MapFigures。底圖和UserStatics沒有改變。
- ClearYokoMapFigures 清除 WorldMapGump 正在進行的靜態收集，然後該指令清除 MapFigures 的運行時狀態。此清理範圍由整個客戶端集合決定，而不僅僅是呼叫腳本的名稱。
- 保留常規自訂地圖標籤 (userMarkers.usr)。

<a name="uo-clearfigures-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearfigures-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有自訂地圖形狀及其運行時條目。

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 為目前地圖建立本機形狀，然後刪除所有自訂形狀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](ZH-TW-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

<a name="uo-clearinfowindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearInfoWindow();
```

清除客戶端文字視窗的行。

<a name="uo-clearinfowindow-參數"></a>
### 參數

沒有參數。

<a name="uo-clearinfowindow-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-clearinfowindow-行為"></a>
### 行為

- TextClear清空緩衝區；如果視窗打開，則用空內容更新它。窗戶不一定會關閉。

<a name="uo-clearinfowindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearinfowindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 清除客戶端文字視窗的行。

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 清除先前新增的文字視窗行。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ZH-TW-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ClientHide(object? objID);
```

僅在ClassicUO顯示中隱藏serial已裝載的物品或其他角色，包括容器、紙娃娃和裝備的物品。

<a name="uo-clienthide-參數"></a>
### 參數

- `objID` — 特定載入物件的序號：int 或十六進位/十進位字串。這不是graphic/type。對於已儲存的名稱，請使用 GetSerial(name)。此參數為必填項；景象沒有出現。

<a name="uo-clienthide-傳回值"></a>
### 傳回值

發送橋指令後int1。歷史結果並不能確認物件的存在：即使對於未知的serial或self，網橋也會輸出失敗，並且運行時返回1。不要使用該值作為隱藏是否成功的測試。相容性元資料顯示object？ 。

<a name="uo-clienthide-行為"></a>
### 行為

- 僅需要一個參數。若要使用滑鼠選擇，請使用UO.Hide()。
- Hide(serial) ​​立即作用於已知的載入物件。傳遞特定堆疊/項目的serial，而不是graphic/type。無論數量如何，所選堆疊都會完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會改變。 FindType/GetContent還能找到。隱藏不是搜尋過濾器、遺留、刪除、隱藏技能或伺服器端不可見性。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從紙娃娃、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的圖層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格、土地和靜態。不存在的serial給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的取消隱藏指令。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

<a name="uo-clienthide-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clienthide-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1透過已知的-id-隱藏項目---直接腳本"></a>
#### 1。透過已知的 ID 隱藏項目 - 直接腳本

**參數與執行流程：**

- ObjID 是一個特定的項目，而不是它的type。它從顯示器上消失，保留在容器中。

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2隱藏找到的堆疊---腳本函數"></a>
#### 2。隱藏找到的堆疊 - 腳本函數

**參數與執行流程：**

- FindType 搜尋 backpack 中任意顏色的 graphic 0x0EED。返回的serial傳輸給ClientHide；整個堆疊被完全隱藏。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3使用命名物件---腳本類"></a>
#### 3。使用命名物件 - 腳本類

**參數與執行流程：**

- GetSerial 解析之前儲存的裝飾名稱。該物品必須先被裝載，例如打開其容器。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**參數:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ZH-TW-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

更新客戶端標籤LastTarget和/或LastAttack。

<a name="uo-clientmarkchar-參數"></a>
### 參數

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack； 3 - 兩者皆有。其他值列印錯誤。
- `id` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="uo-clientmarkchar-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-clientmarkchar-行為"></a>
### 行為

- ClientMarkChar 修改已儲存的目標而不發送攻擊或回應伺服器目標。後續命令可以使用新標籤。

<a name="uo-clientmarkchar-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clientmarkchar-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1更新lasttarget---直接腳本"></a>
#### 1。更新LastTarget - 直接腳本

**參數與執行流程：**

- 保存的目標成為你自己的角色。

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2更新兩個標籤---腳本函數"></a>
#### 2。更新兩個標籤 - 腳本函數

**參數與執行流程：**

- 後一個目標用於兩個客戶端標記。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3不正確的操作---腳本類"></a>
#### 3。不正確的操作 - 腳本類

**參數與執行流程：**

- 零不是操作集的一部分，會導致錯誤訊息。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**參數:** `actionIndex` (Any), `id` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](ZH-TW-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](ZH-TW-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientPrint(object? text);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-clientprint-參數"></a>
### 參數

<a name="uo-clientprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-clientprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 使用此腳本運行時的系統訊息的顏色：最初 0x0440, 變化 UO.ConColor。這是本地條目；命令名稱並不意味著發送到伺服器。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-clientprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clientprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。

<a name="uo-clientprintex-參數"></a>
### 參數

- `senderID` 是物件的序列，而不是 graphic/type 或座標。三參數形式的UO.CharPrint還可以理解self、lasttarget和儲存的物件名稱。對於UO.ClientPrintEx中的SenderID，請使用數字，例如UO.Hex2Int(UO.GetSerial("self")）；字串別名不會被解析為物件。
- `color` 是UO hue，而不是RGB。取該數字的最低有效16位； 0x0044就是一個例子。 -1 變成 0xFFFF 而不是「任何顏色」的意思。這裡沒有使用顏色ConColor。
- `font` — 字型編號UO，而非磅值或 Windows 字型名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。

<a name="uo-clientprintex-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-clientprintex-行為"></a>
### 行為

- 該物件必須存在於載入的世界中且不能被刪除；不會繪製空白文字或遺失的目標。該命令不會從伺服器下載物件。伺服器和其他玩家不會收到此訊息。沒有遊戲窗口，世界上就看不到銘文；它不能取代管理器的系統日誌。
- UO.CharPrint(color, msg) 選擇他的角色。 UO.CharPrint(id, color, msg) 選擇指定物件。兩種形式都使用字體3。 UO.ClientPrintEx 需要按 SenderID、Color、Font、Text 順序排列的所有四個參數。
- 字體編號是 UO，而不是磅值或 Windows 字體名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](ZH-TW-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-clientprintex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clientprintex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex---1---直接脚本"></a>
#### 1。 UO.ClientPrintEx - 1 - 直接脚本

**參數與執行流程：**

- 第一種形式 CharPrint 將 Ready 置於其字元上方。 ClientPrintEx透過UO.Hex2Int(UO.GetSerial("self")接收它serial）並明確地將字體傳遞給3。銘文不包含任何遊戲模式。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--腳本函數"></a>
#### 2。 UO.ClientPrintEx — 2 — 腳本函數

**參數與執行流程：**

- 目標 — 最後一個目標的serial。零意味著在此範例中沒有要標記的人。選定目標 - 僅本機簽章：目標未受到攻擊且活動伺服器目標未填入。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex---3---場景類"></a>
#### 3。 UO.ClientPrintEx - 3 - 場景類

**參數與執行流程：**

- ShowWeightWarning 在下面完整聲明。她將重量與已知的正極限進行比較，只有在超載時才重寫她的角色；不會扔掉任何東西。轉換。 ToString 將權重轉換為文字。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**參數:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](ZH-TW-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

關閉特定物件的指定類型的本機用戶端視窗。例如，您可以刪除角色的紙娃娃、他的狀態或背包視窗。該命令不會關閉遊戲用戶端，也不會回應伺服器的 Gump 按鈕。

<a name="uo-closeclientuiwindow-參數"></a>
### 參數

- `uiWindowType` — 強制數字視窗代碼：0 — 紙娃娃（裝備），1 — 角色狀態，2 — 個人資料，3 — 容器。這是四個代碼的單獨列表，不是 graphic/type 主體，也不是 ID 伺服器口令。其他號碼找不到該視窗。
- `id` — 窗口所属对象的序列：0..2 类型的self/serial 字符，3 类型的backpack/serial 容器。接受數字、十六進位字串或可解析的物件別名。這不是列表InfoGumps中的視窗號。未知的对象别名将转换为 0。

<a name="uo-closeclientuiwindow-傳回值"></a>
### 傳回值

void - 沒有價值。该调用写在单独的一行上，没有 var result = 和 if UO.CloseClientUIWindow(...)。如果沒有合適的開啟窗口，則不會發生任何事情；該命令不返回true/false。

<a name="uo-closeclientuiwindow-行為"></a>
### 行為

- 這兩個參數都是必要的。視窗類別和LocalSerial都會進行比較。用(3,self)呼叫並不代表背包：背包需要backpack。
- 繞過會影響此類開啟的、尚未銷毀的視窗/serial；遊戲執行緒上所有符合的視窗都關閉。其餘視窗保持開啟狀態。
- 介面關閉，物品不會從容器中移除，角色也不會從世界上消失。可以安全地重複一遍：如果視窗已經關閉，則沒有匹配項。
- 對於伺服器端對話框，研究[UO.CloseSimpleGump](ZH-TW-UO-Topic-client-ui#uo-closesimplegump)和[UO.NumGumpButton](ZH-TW-UO-Topic-gumps#uo-numgumpbutton)；該指令的程式碼0..3 不適用於此處。

<a name="uo-closeclientuiwindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-closeclientuiwindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1刪除你的紙娃娃---直接腳本"></a>
#### 1。刪除你的紙娃娃 - 直接腳本

**參數與執行流程：**

- 僅您角色的裝備視窗會關閉；他的狀態、個人資料和背包仍然是單獨的視窗。

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2使用完東西後關閉背包視窗-腳本功能"></a>
#### 2。使用完東西後關閉背包視窗-腳本功能

**參數與執行流程：**

- 如果背包沒有打開，該動作不會改變任何東西。此命令不會移動項目，也不傳回結果。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3刪除所選角色的狀態和個人資料---場景類別"></a>
#### 3。刪除所選角色的狀態和個人資料 - 場景類別

**參數與執行流程：**

- 1 - 狀態，2 - 個人資料。 id 是所選用mobile 的serial。 ASC(text,0) 這裡將字串serial解析為備用0的數字。使用者過程不承諾任何有關視窗存在的資訊；兩個呼叫都有單位。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientuiwindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**參數:** `uiWindowType` (Any), `id` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](ZH-TW-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

<a name="uo-closehandle-c-簽章"></a>
### C# 簽章

```csharp
void UO.CloseHandle();
```

透過 Client.Game.Exit 請求當前客戶端應用程式退出。

<a name="uo-closehandle-參數"></a>
### 參數

沒有參數。

<a name="uo-closehandle-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-closehandle-行為"></a>
### 行為

- CloseUO 被送到同一個橋接器。 CloseHandle。 exit是在遊戲執行緒上執行的；如果缺少 Client.Game，則不會執行任何操作。該命令不是關閉單獨的命令。

<a name="uo-closehandle-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-closehandle-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1終止客戶端---直接腳本"></a>
#### 1。終止客戶端 - 直接腳本

**參數與執行流程：**

- 該呼叫請求終止客戶端應用程式。

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2明確終止條件---腳本函數"></a>
#### 2。明確終止條件 - 腳本函數

**參數與執行流程：**

- 此範例顯示了受控條件；值 0 使客戶端保持開啟狀態。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3完成程式-腳本類"></a>
#### 3。完成程式-腳本類

**參數與執行流程：**

- 完全聲明的幫助程序允許明確退出啟用。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](ZH-TW-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](ZH-TW-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-c-簽章"></a>
### C# 簽章

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

本地關閉允許透過嚴格索引關閉的伺服器口令。

<a name="uo-closesimplegump-參數"></a>
### 參數

- `gumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。

<a name="uo-closesimplegump-傳回值"></a>
### 傳回值

void - 不回傳任何內容。結果不應解釋為伺服器或bool的確認。

<a name="uo-closesimplegump-行為"></a>
### 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 無效索引和 NoClose 不會改變任何內容。該命令不會將按鈕回應傳送到伺服器。這個答案，請使用SendGumpSelect。
- 關閉會修改清單和索引。若要批次關閉，請從最後一個索引遍歷清單到第一個索引。

<a name="uo-closesimplegump-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-closesimplegump-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1關閉第一個視窗-直接腳本"></a>
#### 1。關閉第一個視窗-直接腳本

**參數與執行流程：**

- 0是索引，不是ID。如果視窗禁止關閉，它將保持開啟。

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2關閉所有啟用的視窗---腳本功能"></a>
#### 2。關閉所有啟用的視窗 - 腳本功能

**參數與執行流程：**

- 反向遍歷減少了收盤後指數變化的影響。並行開啟新視窗時，請再次檢查清單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3關閉前儲存資訊-腳本類"></a>
#### 3。關閉前儲存資訊-腳本類

**參數與執行流程：**

- info[1] - 儲存的 GumpID。該操作不傳回任何內容，因此結果不會指派給變數。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**參數:** `gumpIndex` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](ZH-TW-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ColorPrint(object? color, object? msg);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-colorprint-參數"></a>
### 參數

- `color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低 16 位元。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。

<a name="uo-colorprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-colorprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-colorprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-colorprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**參數:** `color` (Any), `msg` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](ZH-TW-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-c-簽章"></a>
### C# 簽章

```csharp
void UO.ConColor(object? color);
```

為該腳本運行時的後續系統訊息設定 UO hue。

<a name="uo-concolor-參數"></a>
### 參數

- `color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低16位。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。

<a name="uo-concolor-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-concolor-行為"></a>
### 行為

- 影響後續的UO.ClientPrint、UO.AddToJournal和UO.AddToSystemJournal。不重新著色先前的行，不更改 SpeechHue 配置文件，並且在沒有顏色參數的情況下不更改 UO.Print 的顏色。舊的顏色獲取器不在這裡：將選定的常規hue儲存在其變數中。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-concolor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor---1---直接脚本"></a>
#### 1。 UO.ConColor - 1 - 直接脚本

**參數與執行流程：**

- 0x0044 成為下一條系統線的顏色。 ConColor本身不印任何東西。

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--腳本函數"></a>
#### 2。 UO.ConColor — 2 — 腳本函數

**參數與執行流程：**

- 正常的Print保留其0x03B2顏色，AddToJournal使用指定的0x0044。兩個訊息都是本地訊息。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor---3---場景類"></a>
#### 3。 UO.ConColor - 3 - 場景類

**參數與執行流程：**

- usualHue=0x0440顯然是選擇的正常顏色，而不是讀取的舊值。 try使用暫時的0x0035；`finally` 返回usualHue，然後下一行再次以正常顏色列印。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**參數:** `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](ZH-TW-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ConsolePrint(object? msg);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-consoleprint-參數"></a>
### 參數

<a name="uo-consoleprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-consoleprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。
- 儘管名稱中有控制台，但這是相同的本機遊戲輸出，而不是單獨的 Windows 終端。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-consoleprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-consoleprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**參數:** `msg` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](ZH-TW-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.FillInfoWindow(object? s);
```

向文字視窗新增一行並顯示它。

<a name="uo-fillinfowindow-參數"></a>
### 參數

- `s`——行文本；該值被轉換為string。

<a name="uo-fillinfowindow-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-fillinfowindow-行為"></a>
### 行為

- 先前累積的行將保留至 MaxTextWindowLines 限制。
- TextPrint 新增一行並顯示 YokoTextWindowGump 本身； TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器指南，也不是UO.GetInfo。

<a name="uo-fillinfowindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-fillinfowindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1顯示行---直接腳本"></a>
#### 1。顯示行 - 直接腳本

**參數與執行流程：**

- 文字被傳送到客戶端文字視窗。

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2來自變數的文字---腳本函數"></a>
#### 2。來自變數的文字 - 腳本函數

**參數與執行流程：**

- 此串由本地電流 HP 組成。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3連續兩行---腳本類"></a>
#### 3。連續兩行 - 腳本類

**參數與執行流程：**

- 第二個命令在第一個命令之後新增第二個命令。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**參數:** `s` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ZH-TW-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ZH-TW-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.FillNewWindow(object? s);
```

清除文字窗口，添加一行並顯示它。

<a name="uo-fillnewwindow-參數"></a>
### 參數

- `s`——行文本；該值被轉換為string。

<a name="uo-fillnewwindow-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-fillnewwindow-行為"></a>
### 行為

- 在TextPrint之前，TextClear被執行；先前累積的行將被刪除。
- TextPrint 新增一行並顯示 YokoTextWindowGump 本身； TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器指南，也不是UO.GetInfo。

<a name="uo-fillnewwindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-fillnewwindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1顯示行---直接腳本"></a>
#### 1。顯示行 - 直接腳本

**參數與執行流程：**

- 文字被傳送到客戶端文字視窗。

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2來自變數的文字---腳本函數"></a>
#### 2。來自變數的文字 - 腳本函數

**參數與執行流程：**

- 此串由本地電流 HP 組成。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3連續兩行---腳本類"></a>
#### 3。連續兩行 - 腳本類

**參數與執行流程：**

- 第二個命令替換內容：剩下的是第二個。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**參數:** `s` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ZH-TW-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ZH-TW-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ZH-TW-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-c-簽章"></a>
### C# 簽章

```csharp
void UO.FontColor(object? color);
```

將 hue 設定為此腳本的後續本地 UO.UOAMessage。不改變角色的語音顏色、正常UO.Print、InfoFindList或IDE主題。

<a name="uo-fontcolor-參數"></a>
### 參數

- `color` — 強制數字索引 hue 0..65535，例如 0x0044。這不是RGB。裡面存有int，當輸出減少到ushort時； -1並不意味著重置，而是變成65535。新運行時間的初始值為0x03B2。沒有論證就沒有形式。

<a name="uo-fontcolor-傳回值"></a>
### 傳回值

void：無結果、舊顏色或成功標誌。若要稍後恢復設置，請將選定的 hue 儲存在腳本變數中。

<a name="uo-fontcolor-行為"></a>
### 行為

- 只改變狀態。 FontColor，不列印訊息或發送網路封包。
- 有效到同一運行時間的下一個FontColor。另一個獨立的腳本有它自己的狀態。 UO.Print(text,color)直接設定顏色，不讀取FontColor。

<a name="uo-fontcolor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-fontcolor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1突出顯示庫存警報---直接腳本"></a>
#### 1。突出顯示庫存警報 - 直接腳本

**參數與執行流程：**

- 0x0021 — 索引hue；最終的色調取決於客戶的色調檔案。訊息本地可見；它不是由角色說出來的。

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-fontcolor-2通用顏色通知程式---腳本函數"></a>
#### 2。通用顏色通知程式 - 腳本函數

**參數與執行流程：**

- 完整通知接受文本和hue。最後安裝的 hue 保留用於該運行時的下一個 UOAMessage。這裡沒有內建的 FontColor() 可供閱讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-fontcolor-3恢復為已知基色---腳本類"></a>
#### 3。恢復為已知基色 - 腳本類

**參數與執行流程：**

- 0x03B2 — 新運行時的初始值FontColor。最後根據正常完成/錯誤處理準確地返回選定的基礎；它不會恢復未知的先前值。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**參數:** `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

<a name="uo-helprequest-c-簽章"></a>
### C# 簽章

```csharp
void UO.HelpRequest();
```

請求伺服器幫助選單。

<a name="uo-helprequest-參數"></a>
### 參數

沒有參數。

<a name="uo-helprequest-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-helprequest-行為"></a>
### 行為

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

<a name="uo-helprequest-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-helprequest-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求伺服器幫助選單。

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](ZH-TW-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-c-簽章"></a>
### C# 簽章

```csharp
void UO.Hide();
void UO.Hide(object? serial);
```

從 ClassicUO 畫面中刪除已載入的項目或其他角色。幫助去除乾擾物體；適用於容器內的物品和貿易、紙娃娃及其小型設備槽中的裝備物品。

<a name="uo-hide-參數"></a>
### 參數

- `serial` — 數字 serial 或其十六進位/十進位字串。這不是type。對於命名對象，首先透過GetSerial(name)取得數字字串。如果沒有參數，就會出現本地目標。

<a name="uo-hide-傳回值"></a>
### 傳回值

void - 無回傳值。結果不能指定為serial、graphic/type、數量或true/false。資訊輸出到介面/日誌而不是返回到腳本。

<a name="uo-hide-行為"></a>
### 行為

- Hide() 開啟本機十字準線並立即將控制權傳回給腳本。點擊紙娃娃上的物品、打開的容器中的物品或世界中的物體。 Escape 取消選擇。
- Hide(serial) ​​立即作用於已知的載入物件。傳遞特定堆疊/項目的serial，而不是graphic/type。無論數量如何，所選堆疊都會完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會改變。 FindType/GetContent還能找到。隱藏不是搜尋過濾器、遺留、刪除、隱藏技能或伺服器端不可見性。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從紙娃娃、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的圖層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格、土地和靜態。不存在的serial給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的取消隱藏指令。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

<a name="uo-hide-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-hide-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1隱藏打開的箱子中的物品---直接腳本"></a>
#### 1。隱藏打開的箱子中的物品 - 直接腳本

**參數與執行流程：**

- 沒有參數。點擊後，只有選取的項目消失；伺服器上寶箱的內容不會改變。

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2隱藏背包中找到的堆疊---腳本函數"></a>
#### 2。隱藏背包中找到的堆疊 - 腳本函數

**參數與執行流程：**

- Hide 接收搜尋結果的ID，而不是0x0EED。如果沒有結果，則不執行呼叫。 Hide 中的單位無法與true/false 進行比較。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3隱藏已儲存物件中的特定項目---腳本類"></a>
#### 3。隱藏已儲存物件中的特定項目 - 腳本類

**參數與執行流程：**

- 命名物件先透過GetSerial解析。檢查Exists意味著存在於記憶體中，未成功隱藏或可用於傳輸。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4從圖像中移除長袍將其保留---直接腳本"></a>
#### 4。從圖像中移除長袍，將其保留 - 直接腳本

**參數與執行流程：**

- 22 是层数，而不是serial 或type。首先ObjAtLayer接收serial，然后Hide隐藏该特定事物的图像。未執行物品的移除和轉移；重新開啟 paperdoll 不會取消隱藏它。

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hide-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-hide-uohide--uohide"></a>
#### `UO.Hide()` — `UO.Hide()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](ZH-TW-Runtime-Helpers-1#helper-1f4b2be49b03433e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](ZH-TW-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a name="uo-hide-uohideserial--uohideany"></a>
#### `UO.Hide(serial)` — `UO.Hide(Any)`

**參數:** `serial` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](ZH-TW-Runtime-Helpers-1#helper-1e0b78a06ab57ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ZH-TW-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-c-簽章"></a>
### C# 簽章

```csharp
void UO.Morph(object? @type);
```

本地更改目前角色的graphic。

<a name="uo-morph-參數"></a>
### 參數

- `type` - int body graphic 或由 ResolveType 解析的字串 type。 0恢復與第一個Morph一起保存的graphic；非零數減少為ushort。

<a name="uo-morph-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-morph-行為"></a>
### 行為

- Bridge.Morph沒有玩家不會改變任何東西。第一次呼叫時，它會儲存 _originalGraphic，然後將其指派給 Player.Graphic。即使 Player 遺失，運行時也會更新 ticksAnim=Timer。
- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該橋接函數檢查，並被縮減為 16 位元。

<a name="uo-morph-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-morph-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 本地更改目前角色的graphic。

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.Morph沒有玩家不會改變任何東西。第一次呼叫時，它會儲存 _originalGraphic，然後將其指派給 Player.Graphic。即使 Player 遺失，運行時也會更新 ticksAnim=Timer。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該橋接函數檢查，並被縮減為 16 位元。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**參數:** `type` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](ZH-TW-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](ZH-TW-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**參數:** `type` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](ZH-TW-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](ZH-TW-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-c-簽章"></a>
### C# 簽章

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-參數"></a>
### 參數

- `filePath` — 可選路徑。空白/空白－開啟編輯器而不選擇檔案；相對值從_manager.AutoloadPath解析，絕對值被保留。

<a name="uo-openide-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-openide-行為"></a>
### 行為

- Bridge.OpenIDE 準備要求的路徑，然後呼叫 Invoke YokoScriptEditorGump.Open(_world,請求)。文件中的腳本不是由 OpenIDE 指令執行。
- 編輯器是一個圖形窗口，而不是外部應用程式Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

<a name="uo-openide-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-openide-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 打開圖形編輯器C#IDE。

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.OpenIDE 準備要求的路徑，然後呼叫 Invoke YokoScriptEditorGump.Open(_world,請求)。文件中的腳本不是由 OpenIDE 指令執行。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 編輯器是一個圖形窗口，而不是外部應用程式Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](ZH-TW-Runtime-Helpers-B#helper-b5e0620052939f11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](ZH-TW-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**參數:** `filePath` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](ZH-TW-Runtime-Helpers-5#helper-5cf2a477abae6eea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](ZH-TW-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-c-簽章"></a>
### C# 簽章

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-print-參數"></a>
### 參數

- `color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低 16 位元。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。

<a name="uo-print-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-print-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-print-範例csx"></a>
### 範例.csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-print-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**參數:** `msg` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](ZH-TW-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**參數:** `msg` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](ZH-TW-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

按其刪除本機地圖圖形 ID.

<a name="uo-removefigure-參數"></a>
### 參數

- `figureID` - int ID，回AddFigure。這不是 serial 物品，也不是 ID 阿甘。

<a name="uo-removefigure-傳回值"></a>
### 傳回值

int — 橋接的結果。 RemoveMapFigure: 1/0 透過刪除的圖形的存在。無論橋接的結果如何，運行時條目都會被刪除。

<a name="uo-removefigure-行為"></a>
### 行為

- 先呼叫bridge.RemoveMapFigure，然後st​​ate.MapFigures.Remove(id)，再回橋接結果。未知 ID 不會建立形狀或觸發伺服器操作。
- 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。
- WorldMapGump 將圖片儲存在進程的靜態字典中。一個世界/設定檔的常規腳本/聊天/巨集使用公共GetPersistentState和計數器ID；各個管理器進程不共享圖紙。 World.Clear/YokoScripts.Clear 和載入設定檔狀態不會清除或還原此字典（載入程式僅恢復UserStatics）。因此，考慮到worldNum，圖紙可以在同一過程中保存世界/配置文件的變化；新狀態可以重新強調已經存在的ID繪圖。 ClearFigures 明確清除圖面和目前狀態記錄。成功-寫入/刪除數據，而不是顯示證明。

<a name="uo-removefigure-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-removefigure-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 按其刪除本機地圖圖形 ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 先呼叫bridge.RemoveMapFigure，然後st​​ate.MapFigures.Remove(id)，再回橋接結果。未知 ID 不會建立形狀或觸發伺服器操作。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**參數:** `figureID` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](ZH-TW-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ServerPrint(object? message);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-serverprint-參數"></a>
### 參數

<a name="uo-serverprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="uo-serverprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。
- 儘管伺服器的名稱或與網路訊息相似，但該命令僅列印本機文字。若要與世界對話，請使用UO.Say。
- [UO.Print](ZH-TW-UO-Topic-client-ui#uo-print) · [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint) · [UO.Say](ZH-TW-UO-Topic-speech-chat#uo-say) · [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

<a name="uo-serverprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-serverprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**參數:** `message` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](ZH-TW-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](ZH-TW-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetShowZ(object? stateValue);
```

更改本地標誌showZ運行時。

<a name="uo-setshowz-參數"></a>
### 參數

- `stateValue` - 0 關閉；任何非零整數包括。

<a name="uo-setshowz-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setshowz-行為"></a>
### 行為

- 將NumberConversions.ToInt之後的0或1的值賦給showZ。該函數本身不會改變座標，也不會發送資料包。
- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

<a name="uo-setshowz-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setshowz-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改本地標誌showZ運行時。

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 將NumberConversions.ToInt之後的0或1的值賦給showZ。該函數本身不會改變座標，也不會發送資料包。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**參數:** `stateValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](ZH-TW-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetSilentMode(object? value);
```

更改本地標誌SilentMode運行時。

<a name="uo-setsilentmode-參數"></a>
### 參數

- `value` - 0 關閉；任何非零整數包括。

<a name="uo-setsilentmode-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setsilentmode-行為"></a>
### 行為

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setsilentmode-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setsilentmode-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

<a name="uo-showjournal-c-簽章"></a>
### C# 簽章

```csharp
void UO.ShowJournal();
```

開啟本機客戶端日誌視窗。

<a name="uo-showjournal-參數"></a>
### 參數

沒有參數。

<a name="uo-showjournal-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-showjournal-行為"></a>
### 行為

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="uo-showjournal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-showjournal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 開啟本機客戶端日誌視窗。

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](ZH-TW-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-c-簽章"></a>
### C# 簽章

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

儲存客戶端圖形視窗的快照。

<a name="uo-snap-參數"></a>
### 參數

- `name` — 可選檔名。 .jpg/.jpeg 選擇JPEG，其他/無選擇PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `file` — 可選檔名。 .jpg/.jpeg 選擇JPEG，其他/無選擇PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `quality` — 可選 int，預設為100，僅限於1..100。影響JPEG； PNG 不使用有損質量。
- `includeUI` - 可選bool，預設true。 false 在沒有 UI 的情況下繪製世界/光線。

<a name="uo-snap-傳回值"></a>
### 傳回值

數位標誌int：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。如果沒有圖形窗口，RequireGameView會在TakeScreenshot之前拋出錯誤。

<a name="uo-snap-行為"></a>
### 行為

- TakeScreenshot寫入ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加_2/_3。不使用任意絕對路徑。
- 用UI讀取後台緩衝區；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG暫時設定FNA_GRAPHICS_JPEG_SAVE_QUALITY並恢復；PNGSaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

<a name="uo-snap-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-snap-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 儲存客戶端圖形視窗的快照。

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TakeScreenshot寫入ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加_2/_3。不使用任意絕對路徑。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 用UI讀取後台緩衝區；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG暫時設定FNA_GRAPHICS_JPEG_SAVE_QUALITY並恢復；PNGSaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ZH-TW-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ZH-TW-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**參數:** `name` (String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ZH-TW-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ZH-TW-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**參數:** `name` (String), `quality` (Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ZH-TW-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](ZH-TW-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**參數:** `file` (Any), `quality` (Any), `includeUI` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](ZH-TW-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](ZH-TW-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

<a name="uo-textclear-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextClear();
```

清除本機文字視窗的緩衝區。

<a name="uo-textclear-參數"></a>
### 參數

沒有參數。

<a name="uo-textclear-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-textclear-行為"></a>
### 行為

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="uo-textclear-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-textclear-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除本機文字視窗的緩衝區。

```csharp
UO.TextClear();
```

<a name="uo-textclear-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](ZH-TW-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ZH-TW-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

<a name="uo-textclose-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextClose();
```

關閉本機文字窗口，儲存緩衝區。

<a name="uo-textclose-參數"></a>
### 參數

沒有參數。

<a name="uo-textclose-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-textclose-行為"></a>
### 行為

- 設定 _textWindowOpen=false 並處理現有的 YokoTextWindowGump。 _textWindow清單沒有被清除； TextOpen將再次顯示其線條。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="uo-textclose-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-textclose-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 關閉本機文字窗口，儲存緩衝區。

```csharp
UO.TextClose();
```

<a name="uo-textclose-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 設定 _textWindowOpen=false 並處理現有的 YokoTextWindowGump。 _textWindow清單沒有被清除； TextOpen將再次顯示其線條。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](ZH-TW-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](ZH-TW-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

<a name="uo-textopen-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextOpen();
```

開啟本機文字視窗。

<a name="uo-textopen-參數"></a>
### 參數

沒有參數。

<a name="uo-textopen-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-textopen-行為"></a>
### 行為

- 儲存 _textWindowOpen=true 並調用 YokoTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="uo-textopen-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-textopen-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 開啟本機文字視窗。

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 儲存 _textWindowOpen=true 並調用 YokoTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](ZH-TW-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ZH-TW-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextPrint(object? text);
```

將一行新增至本機文字視窗並將其開啟。

<a name="uo-textprint-參數"></a>
### 參數

- `text` — 透過 ToString 發送文字；儲存為已傳送。

<a name="uo-textprint-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-textprint-行為"></a>
### 行為

- 在限制下，MaxTextWindowLines=2000 刪除舊行，然後新增文字或空白行，設定 _textWindowOpen=true 並顯示視窗。這不是日誌中的UO.Print，也不是對伺服器的講話。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="uo-textprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-textprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將一行新增至本機文字視窗並將其開啟。

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在限制下，MaxTextWindowLines=2000 刪除舊行，然後新增文字或空白行，設定 _textWindowOpen=true 並顯示視窗。這不是日誌中的UO.Print，也不是對伺服器的講話。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**參數:** `text` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](ZH-TW-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ZH-TW-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

取代現有本地地圖圖形的描述。

<a name="uo-updatefigure-參數"></a>
### 參數

- `figureID` - 狀態中的 int ID。 MapFigures 被AddFigure 接收。未知的ID給出0。
- `figure` — 帶 | 的陣列或字串：[kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。最少前 9 數字欄位； worldNum預設為當前地圖，文字預設為空。
- `figure[0] (kind)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetYokoMapFigure 返回0。
- `figure[1] (coord)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetYokoMapFigure 返回0。

<a name="uo-updatefigure-傳回值"></a>
### 傳回值

數位標誌 int: 1 - 解析成功並橋接。 SetMapFigure返回非零結果，之後記錄被更新； 0 - 無 ID，結構/數字文字欄位錯誤或橋接失敗。

<a name="uo-updatefigure-行為"></a>
### 行為

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。
- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。
- 種類：0直線，1橢圓（32輪廓線段），2矩形輪廓，3箭頭，4文本。 coord=0 — 轉換為地圖的世界座標，coord=1 — 相對於地圖繪製區域的像素。 x1/y1 和 x2/y2 - 末端/邊界；對於世界箭頭 x2=y2=0 設定玩家的起點和 x1/y1 的目標。顏色 — 0x00BBGGRR（次要byte紅色），輪廓顏色。 brushColor/brushStyle 已儲存，但渲染器不會讀取它們：沒有填充。 worldNum<0 在任何地圖上顯示，否則僅在指定地圖上顯示。文字是在地圖字體中的第一個點（非文字形狀的 +3 像素）繪製的，而不是輪廓顏色。
- WorldMapGump 將圖片儲存在進程的靜態字典中。一個世界/設定檔的常規腳本/聊天/巨集使用公共GetPersistentState和計數器ID；各個管理器進程不共享圖紙。 World.Clear/YokoScripts.Clear 和載入設定檔狀態不會清除或還原此字典（載入程式僅恢復UserStatics）。因此，考慮到worldNum，圖紙可以在同一過程中保存世界/配置文件的變化；新狀態可以重新強調已經存在的ID繪圖。 ClearFigures 明確清除圖面和目前狀態記錄。成功-寫入/刪除數據，而不是顯示證明。

<a name="uo-updatefigure-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-updatefigure-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 取代現有本地地圖圖形的描述。

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="uo-updatefigure-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updatefigure-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**參數:** `figureID` (Any), `figure` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](ZH-TW-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](ZH-TW-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](ZH-TW-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
