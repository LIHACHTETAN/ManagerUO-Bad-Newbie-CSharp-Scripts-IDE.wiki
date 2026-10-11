[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

計算從一個世界點到另一個世界點的方向。角色不動。

## 參數

- `Xfrom` — 起點的 X 座標。
- `Yfrom` — 起點的 Y 座標。
- `Xto` — X 分配座標。
- `Yto` — Y 分配座標。

## 傳回值

int — 方向代碼： 0=北， 1=東北， 2=東， 3=東南， 4=南， 5=西南， 6=西， 7=西北。匹配點給出 100。這不是 bool: 0 意味著北方，而不是失敗； 1 意味著東北，而不是成功。不要傳遞它 100 步驟命令作為方向。

## 行為

- 僅計算座標：沒有批次，沒有等待，沒有地圖加載，沒有障礙物檢查，沒有Z，也沒有世界地圖。團隊不尋找可行的路線，也不保證目標的實現。這些點必須屬於同一座標系；避開障礙物可以延長道路。
- 所有四個參數都是必需的。發送記錄範圍 0..65535 內的世界座標 int。 object？簽名中的 表示通用適配器，而不是該商品的ID。這些指令沒有預設值、箱子內的座標、第五個Z和一個物件的重載。
- 從目標座標中減去原始座標，然後檢查差異的符號。減少 Y 為北，增加 X 為東。如果兩個座標都發生變化，則無論差異大小如何，都會選擇對角線。如果兩個差值都為零 - 100。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接計算-直接腳本

**參數與執行流程：**

- 出發地（100,100），目的地（101,100）：X增加，Y不變。主要往返 int 2 - 东。未調用移動命令。
- int — 方向代碼： 0=北， 1=東北， 2=東， 3=東南， 4=南， 5=西南， 6=西， 7=西北。匹配點給出 100。這不是 bool: 0 意味著北方，而不是失敗； 1 意味著東北，而不是成功。不要傳遞它 100 步驟命令作為方向。
- 從目標座標中減去原始座標，然後檢查差異的符號。減少 Y 為北，增加 X 為東。如果兩個座標都發生變化，則無論差異大小如何，都會選擇對角線。如果兩個差值都為零 - 100。

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2。正確檢查結果是腳本的功能

**參數與執行流程：**

- 兩點相等 (100,100)。 Direction=100 表示匹配，因此 Main 返回 string「已經在那裡」。在不同的時間點，另一個分支將會起作用。檢查的是100，而不是true。
- int — 方向代碼： 0=北， 1=東北， 2=東， 3=東南， 4=南， 5=西南， 6=西， 7=西北。匹配點給出 100。這不是 bool: 0 意味著北方，而不是失敗； 1 意味著東北，而不是成功。不要傳遞它 100 步驟命令作為方向。
- 從目標座標中減去原始座標，然後檢查差異的符號。減少 Y 為北，增加 X 為東。如果兩個座標都發生變化，則無論差異大小如何，都會選擇對角線。如果兩個差值都為零 - 100。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整腳本解析-腳本類

**參數與執行流程：**

- 當由(20,20)到(19,21)時，X減少，Y增加：UO.CalcDir返回5。 RebuildDirection 顯示了該演算法的所有分支，並給出了 5。主要返回“5:5”。四個輔助參數的座標意義相同。
- int — 方向代碼： 0=北， 1=東北， 2=東， 3=東南， 4=南， 5=西南， 6=西， 7=西北。匹配點給出 100。這不是 bool: 0 意味著北方，而不是失敗； 1 意味著東北，而不是成功。不要傳遞它 100 步驟命令作為方向。
- 從目標座標中減去原始座標，然後檢查差異的符號。減少 Y 為北，增加 X 為東。如果兩個座標都發生變化，則無論差異大小如何，都會選擇對角線。如果兩個差值都為零 - 100。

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
