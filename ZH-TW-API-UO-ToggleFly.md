[Українська](API-UO-ToggleFly) · [Русский](RU-API-UO-ToggleFly) · [English](EN-API-UO-ToggleFly) · [Deutsch](DE-API-UO-ToggleFly) · [Français](FR-API-UO-ToggleFly) · [Italiano](IT-API-UO-ToggleFly) · [Español](ES-API-UO-ToggleFly) · [繁體中文](ZH-TW-API-UO-ToggleFly) · [日本語](JA-API-UO-ToggleFly) · [한국어](KO-API-UO-ToggleFly)

# UO.ToggleFly

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ToggleFly();
```

請求切換您自己的石像鬼的飛行：從地面到飛行，從飛行到地面。這是一個動作，UO.Flying()只檢查狀態。該命令在需要某種模式的路由之前很有用。

## 參數

沒有參數。

## 傳回值

void - 沒有價值。這不是true/false或伺服器確認。處理完伺服器回應後，透過UO.Flying()查看實際結果。

## 行為

- 唯一的形式是UO.ToggleFly()，沒有ID、座標和參數true/false。與你的個性有關；無法更改其他mobile的航班。
- 使用子命令 0x0032 發送請求 0xBF。呼叫本身不會檢查種族、協議版本、伺服器權限或當前模式；在支援飛行的伺服器上為您自己的石像鬼選擇它。
- 伺服器可能會發生故障，狀態更新會稍後出現。不要在等待循環中呼叫ToggleFly：再次呼叫可能會取消先前的切換。發送一個請求並讀取 Flying，直到逾時。
- 高度Z和飛行標誌是不同的數據。 UO.Flying()回傳int1/true或0/false；如果沒有字元或舊協議，false也是可以的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。如有必要，啟用飛行並檢查結果 - 直接腳本

**參數與執行流程：**

- 此範例適用於支援飛行的伺服器上的 Gargoyle。如果觀察到飛行，則EnsureFlight(timeoutMs) ​​回傳1/true，否則回傳0/false。 2000 — 等待限制（以毫秒為單位）；每 50 毫秒檢查一次。如果您已經在飛行，則不會呼叫 ToggleFly。最多發送一個請求，然後檢查回應狀態。腳本暫停/調度程序延遲可以增加即時性。

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。僅在飛行期間請求登機 - 腳本函數

**參數與執行流程：**

- 最多40等待50毫秒，僅一個請求。 Connected 檢查可防止將關閉視為成功著陸。暫停腳本會增加實際時間。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。熱鍵的手動切換命令 - 腳本類

**參數與執行流程：**

- 將 Main 指派給一個鍵以進行一次切換請求。這不是EnsureFlight：在航班請求著陸時再次按下。一個按鍵重複或兩個並行腳本可以發送多個請求；這裡沒有安裝限制器。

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
