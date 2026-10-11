[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

透過單獨的關鍵步驟相容於 X/Y 移動命令，限制為 30 秒。

## 參數

- `targetX` — 目標世界 X。
- `x` — 目標世界 X。
- `targetY` — 目標世界 Y。
- `y` — 目標世界 Y。
- `z` — 第三個相容參數被接受但被忽略。若要控制高度，請使用 MoveXYZ。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 這是向目標的簡單移動，嘗試之間有 75 毫秒的暫停，無需全面搜索繞道。對於有障礙物的新場景，請使用NewMoveXY。
- 如果在 30 秒內未達到確切的 X/Y，則會顯示一則訊息。你不能從結果void獲得成功；比較座標。
- MoveOff 停用該指令的關鍵步驟，MoveOn 再次啟用它。關閉運動的 PMove 仍然可以等待到極限。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。傳遞下一個單元格 - 直接腳本

**參數與執行流程：**

- x/y 指定目的地。 MoveOn啟用關鍵步驟。
- PMove 不回傳數字：位置是單獨讀取的。

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

### 2。透過座標檢查結果 - 腳本函數

**參數與執行流程：**

- 將 1445/1690 替換為您可訪問的點。
- 檢查比較兩個座標；單位不適合 if UO.PMove(...)。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。與第三個參數相容的形式是腳本類

**參數與執行流程：**

- X/Y 與當前匹配，因此無需走。
- z=20 被忽略並且不會提升到頂層。為此，您需要帶有真實樓梯點的 MoveXYZ。

## 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```
