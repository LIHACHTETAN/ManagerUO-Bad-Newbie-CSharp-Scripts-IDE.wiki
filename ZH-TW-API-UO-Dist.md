[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

計算兩個世界點之間的像元距離：X 和 Y 之間的最大絕對差。

## 參數

- `Xfrom` — 起點的 X 座標。
- `Yfrom` — 起點的 Y 座標。
- `Xto` — X 分配座標。
- `Yto` — Y 分配座標。

## 傳回值

int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。

## 行為

- 僅計算座標：沒有批次，沒有等待，沒有地圖加載，沒有障礙物檢查，沒有Z，也沒有世界地圖。團隊不尋找可行的路線，也不保證目標的實現。這些點必須屬於同一座標系；避開障礙物可以延長道路。
- 所有四個參數都是必需的。發送記錄範圍 0..65535 內的世界座標 int。 object？簽名中的 表示通用適配器，而不是該商品的ID。這些指令沒有預設值、箱子內的座標、第五個Z和一個物件的重載。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接計算-直接腳本

**參數與執行流程：**

- 由(100,100)到(103,104)：絕對差為3和4，最大為4。主要回報int4。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

```csharp
return UO.Dist(100,100,103,104);
```

### 2。正確檢查結果是腳本的功能

**參數與執行流程：**

- 由(100,100)到(101,99)的距離是1。距離<=2的單獨比較給出true=1。 Main回傳「1:1」：第一個單位是距離，第二個單位是比較的邏輯結果。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3。完整腳本解析-腳本類

**參數與執行流程：**

- UO.Dist 回傳4。 RebuildTileDistance透過Abs計算差異，比較並傳回較大的值，4也是如此。主要返回“4:4”。該助手在範例中完整顯示，並且不是另一個引擎命令。
- int — 單元格中的距離，有效座標為非負值。 0 表示相同的XY、1 - 一個單元格。這是一個數量，而不是成功的標誌。單獨的比較距離 <= 2 回傳 bool true 或 false；距離本身仍為int。
- 公式：Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom))。當您重新排列點時，結果是相同的。這不是歐幾裡得距離，不是差值總和，也不是繞過障礙物時的步數。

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
