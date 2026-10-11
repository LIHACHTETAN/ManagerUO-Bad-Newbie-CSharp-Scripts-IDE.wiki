[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

計算指定方向下一步的估計高度。

## 參數

- `CurrX` — 初始世界 X，通常為 UO.GetX()。
- `CurrY` — 初始世界 Y，通常為 UO.GetY()。
- `DestX` — X 目的地。若要檢查某一特定步驟，請通過相鄰的儲存格。
- `DestY` — Y 目的地；它與 DestX 一起設定一步的方向，而不是完整的路線。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。
- `CurrZ` — 初始高度Z，通常為UO.GetZ()；幾何計算使用範圍 -128..127。

## 傳回值

int — 下一步計算的 Z； 0 和負數是有效高度。當角色或其他卡片0無效時。即使失敗，此方法也會傳回檢查的 Z 分量；數字本身並不確認通過。對於旗幟和高度，請使用 IsWorldCellPassable 並閱讀 [0]/[1]。

## 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 算計不邁一步，不開門。它檢查局部幾何形狀；伺服器可能會拒絕實際的移動。如果網橋不回傳 Z，則使用 CurrZ。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。找出東部台階的估計高度 - 直接腳本

**參數與執行流程：**

- 六個參數：原始 X/Y、鄰近 X/Y、地圖和原始 Z。 nextZ - 高度，非 true/false。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2。與真實高度分開的行程0 - 腳本函數

**參數與執行流程：**

- 僅當存在已知連線時才會進行通話。在檢查和讀取之間，連接可能會遺失；Z=0仍然不是成功代碼。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。從目前高度檢查下一步 - 腳本類

**參數與執行流程：**

- 來源單元格和目標單元格的座標分別傳輸。結果是預期高度，即使有障礙物；通道標誌分別給出 IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
