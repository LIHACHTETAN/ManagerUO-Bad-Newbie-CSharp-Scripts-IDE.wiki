[Українська](API-UO-PredictedDirection) · [Русский](RU-API-UO-PredictedDirection) · [English](EN-API-UO-PredictedDirection) · [Deutsch](DE-API-UO-PredictedDirection) · [Français](FR-API-UO-PredictedDirection) · [Italiano](IT-API-UO-PredictedDirection) · [Español](ES-API-UO-PredictedDirection) · [繁體中文](ZH-TW-API-UO-PredictedDirection) · [日本語](JA-API-UO-PredictedDirection) · [한국어](KO-API-UO-PredictedDirection)

# UO.PredictedDirection

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.PredictedDirection();
```

在角色已排隊的步驟之後讀取預測方向側。

## 參數

沒有參數。

## 傳回值

int 方向 0..7，無運行位。 0 - 北方或缺乏性格。

## 行為

- 只有語法中顯示的函數是不帶參數的UO。沒有目標、serial、type、目標、距離或逾時參數。不是bool、ID或平鋪符號：1的數字並不意味著實現目標。
- GetEndPosition 讀取最後一個已新增的 Mobile.Step 的 X/Y/Z/方向。當佇列為空時，讀取角色的目前位置/方向。這是一次 O(1) ​​讀取：不檢索步驟、不發送運動和資料包、不計算路線、命令不等待成就。
- 世界目的地： 0 北， 1 東北， 2 東方， 3 東南， 4 南， 5 西南， 6 西方， 7 西北。螢幕是等距的。 Direction.Mask 移除運作標誌；速度不回。
- 這是當地的預測，而不是確認的抵達。新的/已完成的步驟、伺服器故障、佇列清理或傳送都可以改變它。單一元件呼叫不是原子的； X 匹配不能證明 Y/Z 匹配或伺服器確認。
- Invoke 在遊戲執行緒上執行讀取；工作執行緒正在等待管理器處理請求。取消腳本會中斷等待。不會新增暫停和額外的網路請求。
- 不含 IPredictedMovementBridge 的 IApiBridge 外部實作保留目前座標/方向的回退讀數。經典UO實現了隊列感知介面。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取一個元件 - 直接腳本

**參數與執行流程：**

- 預測儲存一次無參數呼叫； Convert.ToString 格式化日誌的數字。

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2。觀察預測變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(100) 將範例暫停100 毫秒。即使有中間運動，前後也可以重疊；這些讀數不會引發運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的比較功能-腳本類

**參數與執行流程：**

- 預期 - 座標/高度/方向的範例，而不是本機指令的參數。 PredictionEquals 檢查UO.Self()，讀取一次值，若相等則回傳1（滿足條件），否則回傳0（不滿足條件）。整個函數程式碼如下Main所示。一個組成部分的巧合並不意味著到達。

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
