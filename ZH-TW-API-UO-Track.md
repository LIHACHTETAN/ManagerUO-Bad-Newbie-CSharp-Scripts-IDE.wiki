[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

建立或刪除指向座標的局部箭頭。幫助標記返回地點。不觸發追蹤技能，不搜尋生物，也不移動角色。

## 參數

- `flag` — 0 — 移除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。
- `flagRaw` — 0 — 移除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。
- `x` — 目前地圖上的單元座標，而非視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。
- `y` — 目前地圖上的單元座標，而非視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。

## 傳回值

void - 无值；该命令不会返回移动成功或bool。僅更改本地令牌。

## 行為

- 伺服器和本地箭頭是分開儲存的。 Track(0) 不會移除伺服器箭頭。如果沒有圖形，標記將被儲存並在視窗開啟時出現。關閉遊戲視窗不會刪除標記；斷開連接會清除它們。伺服器可以移動或移除其箭頭。座標並不能證明目標是可以實現的。
- 目前地圖上的單元座標，而不是視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。
- 0 — 刪除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接應用-直接腳本

**參數與執行流程：**

- UO.Track() 記住當前點：離開後，箭頭指向返回。該點不會隨著角色自動更新。

```csharp
UO.Track();
```

### 2。遊戲條件-場景功能

**參數與執行流程：**

- 在目前地圖上顯示指向1450,1690的局部箭頭。如果您已經在一個方格內，則 Track(0) ​​會將其刪除。替換你的座標。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- MarkIfDistant 函數使用相同的 X/Y 和距離：如果目標距離超過兩個單元格，則放置一個箭頭，否則將其刪除。整個函數如下圖所示；這裡沒有任何進展，也沒有成就的期望。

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
