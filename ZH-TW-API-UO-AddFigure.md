[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.AddFigure(object? arg0);
```

將本地人物新增至 ClassicUO 世界地圖並返回其 ID。該數字儲存在客戶端，不會通知遊戲伺服器。

## 參數

## 傳回值

`int` 是相加數字的正ID。如果圖形資料不正確或卡片拒絕添加，則返回`0`。將收到的ID轉移到`UO.UpdateFigure`或`UO.RemoveFigure`。

## 行為

- 為 `WorldMapGump` 建立本地圖形。支援直線、橢圓、矩形、方向箭頭和文字。 `fcWorld`座標遵循地圖變換和比例尺； `fcScreen` 是相對於地圖視窗測量的。將顯示所選面的形狀。

數組格式：`[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`：`0`直線、`1`橢圓、`2`長方形、`3`方向箭頭、`4`文本。 `coord`：`0`world、`1`螢幕。 `color` 使用 Delphi `TColor` (`0x00BBGGRR`) 位元組順序。對於具有世界座標和`x2=0,y2=0`的箭頭，起點是當前角色。採用歷史`brushColor`和`brushStyle`相容；視覺著色並不能保證與Delphi完全匹配。

該圖窗保留在客戶端集合中，直到被刪除/清除或進程結束。更改面只會隱藏屬於另一個面的圖形。
- 至少接受 9 字段。如果worldNum缺失，則使用目前卡；如果沒有文本，則採用空字串。種類僅限於0..4，座標 - 0..1；其他意義為0。負worldNum允許在任何面上顯示。在檢查 SetYokoMapFigure 之前，ID 計數器會遞增，因此被拒絕的件可能會在 ID 中留下間隙。採集WorldMapGump靜態進行中；一個管理器的常規腳本使用通用的持久運行時狀態。
- brushColor和brushStyle保存在條目中，但目前渲染器不使用它們。直線和矩形繪製為輪廓；橢圓由 32 線段組成。僅針對kind=4繪製文字簽名；其他類型不輸出。顏色以 COLORREF 0x00BBGGRR 格式指定輪廓。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。遊戲地圖上矩形的紅色輪廓 - 直接腳本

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

### 2。從角色到遊戲地圖上的點的箭頭 - 腳本函數

**參數與執行流程：**

- 對於 world 座標和 x2=0,y2=0，箭頭的原點取自繪製時角色的位置。 kind=3 的值為 East 的文字不會輸出。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3。在當前面的兩點之間創建一條藍線。 - 腳本類

**參數與執行流程：**

- 在當前面的兩點之間創建一條藍線。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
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
