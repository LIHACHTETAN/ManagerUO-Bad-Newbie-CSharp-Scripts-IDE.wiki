[Українська](API-UO-TargetToTile) · [Русский](RU-API-UO-TargetToTile) · [English](EN-API-UO-TargetToTile) · [Deutsch](DE-API-UO-TargetToTile) · [Français](FR-API-UO-TargetToTile) · [Italiano](IT-API-UO-TargetToTile) · [Español](ES-API-UO-TargetToTile) · [繁體中文](ZH-TW-API-UO-TargetToTile) · [日本語](JA-API-UO-TargetToTile) · [한국어](KO-API-UO-TargetToTile)

# UO.TargetToTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TargetToTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

立即使用圖塊座標回應已活動的伺服器目標。

## 參數

- `Tile` - 图形/type 平铺，0..65535，而不是 serial。零表示沒有指定圖形的座標目標。
- `X` — 目前地圖上的世界 X 座標，0..65535。這不是螢幕像素或阿甘座標。
- `x` — 目前地圖上的世界 X 座標，0..65535。這不是螢幕像素或阿甘座標。
- `Y` — 目前地圖上的世界 Y 座標，0..65535。
- `y` — 目前地圖上的世界 Y 座標，0..65535。
- `Z` - 遊戲點的高度，用於網路目標使用 -128..127。這不是地板或設備層。
- `z` - 遊戲點的高度，用於網路目標使用 -128..127。這不是地板或設備層。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

## 行為

- 如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用WaitTargetObject/WaitTargetTile/WaitTargetXYZ。
- 本地ClientRequest*和其他回調瞄準點不由此指令處理。
- graphic=0 的目標需要十字線；物體視線不接受地面。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。回覆開眼界-直接腳本

**參數與執行流程：**

- 這些參數給出了真實點的範例：將座標和 graphic 替換為所需值。
- 沒有任何內容添加到未來範圍隊列中。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。首先等待視線-腳本功能

**參數與執行流程：**

- 3000 — 最長等待時間（以毫秒為單位）；請求視線的動作必須事先執行。
- 僅在視線出現後才呼叫命令；遊戲操作可能會因伺服器故障而結束。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。檢查延遲回應 - 腳本類

**參數與執行流程：**

- CancelTarget 關閉舊的視線並清理隊列。
- 如果沒有新的範圍，挑戰就不會產生預期。隊列輸出保持0，除非另一個腳本已更改它。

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```
