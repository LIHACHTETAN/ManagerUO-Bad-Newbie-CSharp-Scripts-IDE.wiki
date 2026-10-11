[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

對直接數組單元進行計數以進行有限迭代和安全索引讀取。

## 參數

## 傳回值

int>=0。空數組和另一個值給出0：僅結果無法檢查類型。這是一個數量，不是bool，也不是最後一個索引。

## 行為

- 本機檢查：不向伺服器發送請求，不移動項目或修改陣列。這些範例包含訓練數據，而不是即時庫存。
- 檢查值的類型並讀取 Array.Length，而不進行遍歷或求和。宣告變數值（2）建立三個單元格，索引0..2，包括空白單元格。
- 嵌套元素不進行遞歸計數。對於字串，有 Len，對於列表/字典，有它們的 Count。 UO.GetArrayLength 是同一本地檢查的相容名稱。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。從有限列表中添加數量 - 直接腳本

**參數與執行流程：**

- 宣告變數金額（2）會建立三個條目。此循環迭代索引 0..2 並傳回 150。數量是按週期添加的，而不是ArrayLength 添加的。
- 本機檢查：不向伺服器發送請求，不移動項目或修改陣列。這些範例包含訓練數據，而不是即時庫存。

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2。分別計算點和座標字段 - 腳本函數

**參數與執行流程：**

- 路線中有兩個數組點，每個數組點有三個座標單元。結果是 2|3，而不是 6。角色不動。
- 本機檢查：不向伺服器發送請求，不移動項目或修改陣列。這些範例包含訓練數據，而不是即時庫存。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3。檢查第一個索引 - 腳本類

**參數與執行流程：**

- 該線給出0； Main 在訪問索引之前不返回任何路由。此檢查也適用於空數組，但不區分這些情況。
- 本機檢查：不向伺服器發送請求，不移動項目或修改陣列。這些範例包含訓練數據，而不是即時庫存。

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
