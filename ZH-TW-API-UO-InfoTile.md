[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

顯示有​​關目前地圖的陸地/靜態物件的資訊。

## 參數

- `x` — 世界座標 X。在單一參數形式中，Y 取自角色。
- `y` — 世界座標 Y。兩個參數指定 X/Y；此指令沒有 Z 或地圖參數。

## 傳回值

void - 無回傳值。結果不能指定為serial、graphic/type、數量或true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- 不帶參數的互動式命令開啟了地面/靜態的範圍；項目或角色的選擇被拒絕。所選圖塊顯示在視窗和日誌中。
- 不含參數的常規腳本會在沒有範圍的情況下讀取角色的 X/Y。座標形狀專門針對指定單元格的陸地：它們不會選擇靜態 Z 層。
- 在命令模式下，找到的土地也會顯示在視窗中。在正常的腳本中，訊息會輸出到日誌中。若要讀取數組中的靜態記錄，請使用GetStaticTileData/GetWorldCell。
- 必須載入地圖。如果沒有土地，則不會傳回物件 - 將顯示一則訊息。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。人物下的地面——直接腳本

**參數與執行流程：**

- 沒有爭論；在過程中，X/Y 取自角色。
- 這是資訊的輸出，而不是數組或層數。

```csharp
UO.InfoTile();
```

### 2。給定的單元格是一個腳本函數

**參數與執行流程：**

- x=1445, y=1690 — 目前卡片的儲存格。
- 該命令描述了該單元的接地；對於靜態對象，您需要互動式選擇或API讀取靜態。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3。沿 X 的相鄰單元 - 場景類

**參數與執行流程：**

- 僅傳輸x； Y 仍然是角色的座標。
- 高度和地圖未指定為參數。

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
