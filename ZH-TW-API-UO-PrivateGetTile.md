[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

在本地單元格的給定範圍內搜尋第一個 graphic。

## 參數

- `x` — 目前地圖的 int 世界座標。
- `y` — 目前地圖的 int 世界座標。
- `unknown` — 語法中保留了舊參數 int，但橋不使用它。
- `minTile` - int 包含邊界 graphic。順序不會自動改變； minTile>maxTile 不符。
- `maxTile` - int 包含邊界 graphic。順序不會自動改變； minTile>maxTile 不符。

## 傳回值

第一個匹配的string“0xXXXX”graphic； “0x0000” - 沒有匹配或地圖未加載。真實的graphic=0也有這樣的表示。

## 行為

- PrivateGetTile依map順序遍歷所有cell物件的TNext鏈，比較graphic>=minTile && graphic<=maxTile。只有靜態不過濾且不考慮hue/高度。
- 無探路者/伺服器請求。對於精確的結構化幾何，請使用GetWorldCell/ReadStaticsXY。遺失卡牌的守衛會回到先前不符的哨兵。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在本地單元格的給定範圍內搜尋第一個 graphic。

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- PrivateGetTile依map順序遍歷所有cell物件的TNext鏈，比較graphic>=minTile && graphic<=maxTile。只有靜態不過濾且不考慮hue/高度。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 無探路者/伺服器請求。對於精確的結構化幾何，請使用GetWorldCell/ReadStaticsXY。遺失卡牌的守衛會回到先前不符的哨兵。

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
