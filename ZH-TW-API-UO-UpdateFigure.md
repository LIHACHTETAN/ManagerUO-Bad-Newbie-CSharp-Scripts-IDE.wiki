[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

取代現有本地地圖圖形的描述。

## 參數

- `FigureID` - 狀態中的 int ID。 MapFigures 被AddFigure 接收。未知的ID給出0。
- `figure` — 帶 | 的陣列或字串：[kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。最少前 9 數字欄位； worldNum預設為當前地圖，文字預設為空。
- `figure[0] (kind)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetYokoMapFigure 返回0。
- `figure[1] (coord)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetYokoMapFigure 返回0。

## 傳回值

數位標誌 int: 1 - 解析成功並橋接。 SetMapFigure返回非零結果，之後記錄被更新； 0 - 無 ID，結構/數字文字欄位錯誤或橋接失敗。

## 行為

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。
- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。
- 種類：0直線，1橢圓（32輪廓線段），2矩形輪廓，3箭頭，4文本。 coord=0 — 轉換為地圖的世界座標，coord=1 — 相對於地圖繪製區域的像素。 x1/y1 和 x2/y2 - 末端/邊界；對於世界箭頭 x2=y2=0 設定玩家的起點和 x1/y1 的目標。顏色 — 0x00BBGGRR（次要byte紅色），輪廓顏色。 brushColor/brushStyle 已儲存，但渲染器不會讀取它們：沒有填充。 worldNum<0 在任何地圖上顯示，否則僅在指定地圖上顯示。文字是在地圖字體中的第一個點（非文字形狀的 +3 像素）繪製的，而不是輪廓顏色。
- WorldMapGump 將圖片儲存在進程的靜態字典中。一個世界/設定檔的常規腳本/聊天/巨集使用公共GetPersistentState和計數器ID；各個管理器進程不共享圖紙。 World.Clear/YokoScripts.Clear 和載入設定檔狀態不會清除或還原此字典（載入程式僅恢復UserStatics）。因此，考慮到worldNum，圖紙可以在同一過程中保存世界/配置文件的變化；新狀態可以重新強調已經存在的ID繪圖。 ClearFigures 明確清除圖面和目前狀態記錄。成功-寫入/刪除數據，而不是顯示證明。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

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

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
