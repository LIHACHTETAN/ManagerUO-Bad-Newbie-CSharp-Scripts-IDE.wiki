[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

在地面/世界中搜尋給定graphic的物件並立即呼叫其應用程式。通常用於附近的物體，例如打開背包。此運行時的一個重要特點：搜尋是基於FindType，也可以找到具有相同body的mobile；這並不是嚴格意義上的僅項目選擇。對於具有明確半徑和最接近選擇的項目，請使用 UseType(..., ground, ...)。

## 參數

- `type` - 強制graphic。例如，0x0E75是背包。數字或數字十六進位字串；負數/0xFFFF — 任何graphic。 0x0190（男）、0x0191（女）等身材數值可以選擇mobile；不要用它們代替 type 項目。這種形式不會同時傳輸兩種類型。
- `color` - 可選hue，預設 - 1（任意）。負數/0xFFFF - 任意，0 - 僅hue 0。沒有其他參數：container、distance、nearest 和 maxZ 未加入此命令。

## 傳回值

找到的第一個物件的int - serial，傳遞給UseObject或0。這不是物件的數量，不是graphic，也不是true/false。可能會找到該對象，但伺服器可能不允許使用它。分別檢查id != 0和預期的遊戲效果。

## 行為

- 使用當前的FindDistance和FindVertical，並考慮Ignore。搜尋容器固定為ground，不遍歷嵌套內容。手機不包括self；壽命/知名度/知名度沒有單獨的限制。
- 使用所有搜尋匹配項更新 FindItem/FindCount/GetFoundItems，但僅套用第一個結果。不保證最接近的；世界物件在行動裝置之前被檢查。
- 不拾取背包中的物品，不移動角色，不等待伺服器回應或目標結束。如果沒有匹配，則列印一條訊息。若要在不執行操作的情況下進行搜索，請使用 [UO.FindType](ZH-TW-API-UO-FindType)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。打開標準類型的躺背包 - 直接腳本

**參數與執行流程：**

- 僅type；任何hue。使用當前的FindDistance/FindVertical。 bag - 第一個結果的ID，不一定是最接近的。只有當伺服器允許時，內容才會開啟。

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。在附近相同高度應用所需顏色的背包 - 腳本功能

**參數與執行流程：**

- 搜尋僅限於兩個單元格和相同的Z。以顏色0x0044為例：將其替換為您商品的hue。即使出現錯誤，設定也會恢復。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。具有显式搜索半径的完整功能 - 脚本类

**參數與執行流程：**

- radius 指定 FindDistance 而非第三個參數 UseFromGround。 3000 ms — 查看範例的時間，而不是確認開啟的時間；視窗類型 3 - 容器。此搜尋的結果保留在 Find* 中。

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
