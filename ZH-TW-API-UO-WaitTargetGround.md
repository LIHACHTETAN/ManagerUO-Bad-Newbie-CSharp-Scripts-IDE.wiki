[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。

## 參數

- `type` - 圖形/type int，十六進位字串或名為type 的集合。這不是 serial 商品。
- `color` - 可選int hue；預設 -1 - 任何顏色。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 範圍：ground/容器選擇器1，無遞歸搜尋。 Bridge.FindType回傳找到的serial；當serial>0bridge.WaitTargetObject被呼叫時。這些方法不會直接更新運行時TicksTarget。
- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會改變一般FindItem/FoundItems；該指令不使用找到的項目，也不等待遊標。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 範圍：ground/容器選擇器1，無遞歸搜尋。 Bridge.FindType回傳找到的serial；當serial>0bridge.WaitTargetObject被呼叫時。這些方法不會直接更新運行時TicksTarget。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會改變一般FindItem/FoundItems；該指令不使用找到的項目，也不等待遊標。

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
