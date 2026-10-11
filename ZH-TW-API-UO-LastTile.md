[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

讀取最後儲存的圖塊目標。

## 參數

- `index` - 選修的 int 0..3: 0=graphic, 1=X, 2=Y, 3=Z。超出範圍 - 0。如果沒有索引，則傳回整個記錄的行。

## 傳回值

不含參數 string "graphic X Y Z" 帶小數字段；一個字段的索引 - int。缺失/短的條目以零填充。

## 行為

- NormalizeLastTile 將缺少的欄位補充為四個。該行不包含map/hue/serial。值 0 可以表示真實的 graphic/座標或無字段。
- 此指令僅讀取已儲存的圖塊目標；不建立目標或選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄存在檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取最後儲存的圖塊目標。

```csharp
UO.Print(UO.LastTile());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- NormalizeLastTile 將缺少的欄位補充為四個。該行不包含map/hue/serial。值 0 可以表示真實的 graphic/座標或無字段。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此指令僅讀取已儲存的圖塊目標；不建立目標或選擇新儲存格。 WaitTargetTile("lasttile") 使用單獨的記錄存在檢查。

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
