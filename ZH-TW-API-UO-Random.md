[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

傳回一個隨機整數。新形式 UO.Random(min, max) 選擇從最小值到最大值（含）的數字。保留之前的形式UO.Random(max)：它從0到max−1進行選擇。結果可以儲存在變數中並用作延遲、座標、索引或條件。

## 參數

- `min` — 雙參數形式的第一個參數僅是包含的下界，是從 −2147483648 到 2147483647 的整數。可以是負數、零或正數。不應超過最大值。在單參數形式中沒有最小值，傳遞的數字表示最大值。
- `max` — 在雙參數形式中，第二個參數，包括從 −2147483648 到 2147483647 的上限 int。在前一種單參數形式中，單一參數，排除上限，從0到2147483647的整數；Random(0) 回傳0。不允許單參數形式的負最大值。

## 傳回值

int 是一個偽隨機整數。有兩個參數 min ≤ result ≤ max；兩個邊框都可能脫落。有一個正參數 0 ≤ 結果 < 最大值。重複之前抽出的號碼是可以接受的：團隊不會選擇沒有重複的號碼。

## 行為

- 僅支援兩種形式：UO.Random(max)和UO.Random(min, max)。不註冊不帶參數的呼叫。對於“從和到”範圍，請使用兩個參數。
- Random(5, 5) ​​總是回傳 5。 Random(10, 1) 報告範圍錯誤：邊界不會靜默交換。 Random(-10, -1) 是正確的，因為 −10 小於 −1。
- 兩個邊界都是整數int；對於小數，您可以選擇所需比例的整數單位，然後進行除法。例如，Random(0, 100) / 100.0給出從0到1的離散值，增量為0,01。
- 全范围 Random(-2147483648, 2147483647) 有效。该实现不会将 1 添加到 int 中的最大值，因此不会在上限溢出。對於寬範圍，使用丟棄額外的值，以便除法的餘數不會使選擇產生偏差。
- 呼叫在本地計算號碼，不發送資料包，本身不會暫停。對於隨機暫停，將結果傳遞給UO.Wait。您的腳本應保持伺服器所需的最小延遲。
- 如果多次需要相同的數字，請將結果儲存在 var 中。對 Random 的兩次單獨呼叫可能會傳回不同的值。此命令不檢查所選方格對於移動或轉移是否有效：這是由相應的遊戲命令檢查的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。從 1 到 6 的隨機數 - 直接腳本

**參數與執行流程：**

- min 變低=1，max 變高=6。剛好有六個可能的值：1、2、3、4、5 和 6。
- 卷存儲一個收到的號碼。 Print 正是顯示了這一點； Convert.ToString 將 int 轉換為字串。再次運行可能會給出相同的數字。

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2。 350 與 700 毫秒之間隨機暫停 - 腳本函數

**參數與執行流程：**

- min=350 和 max=700 定義啟用的延遲限制。結果，如350、512或700，被寫入延遲。
- UO.Wait 接收一個以毫秒為單位的延遲參數。暂停发生在UO.Wait； Random只计算数字。
- 根據伺服器的操作和要求選擇下限。如果下一個操作需要伺服器回應，則隨機延遲不能取代等待伺服器回應。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3。選擇三個操作之一作為條件 - 場景類

**參數與執行流程：**

- min=1，max=3：選擇是1、2 或3。每個分支對應於一個有效數字。
- 對Random的呼叫在if之前執行一次。如果您在每種情況下再次調用它，這些將是不同的選舉。
- 將 Print 替換為腳本中所需的操作，並保留這些操作的條件、範圍和伺服器回應檢查。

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。選擇背包內MassMove的位置 - 直接腳本

**參數與執行流程：**

- 首先Random：min=50，max=90，結果x。第二：min=60，max=100，結果y。這是容器內的兩個獨立座標，不是螢幕座標或地圖座標。
- 在MassMove延遲=350毫秒，數量=10整數項，type=0由第一次手動傳輸確定，目的地=backpack，x/y取自變數z=0。
- 命令後，用滑鼠將樣本從原始容器中拖出。 MassMove 的整個包含使用了一個選定的位置。隨機化每個單獨項目的位置需要一個具有單獨的 MoveItem 的循環，而不是對 MassMove 的單一呼叫。
- 在背包的可用区域内选择范围X/Y。伺服器可能會更改項目的位置。

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5。相對於原始座標的負偏移 - 腳本函數

**參數與執行流程：**

- 在這兩個呼叫中，min=−2 和 max=2：−2、−1、0、1、2 都是可能的。 GetX/GetY 讀取不含參數的字元座標。
- x/y 只是字元周圍正方形中的計算單元格。此範例不會開始移動或投擲物體。
- 隨機單元格可能無法通過或超出地圖邊界。在遊戲開始之前，使用適當的座標和路線檢查。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6。保持與 Random(max) 的兼容性 - 場景類

**參數與執行流程：**

- 在 Random(count) 中，只有 max=10：沒有上限，0..9 可能。數字10沒有出現。
- 在 Random(0, count−1) ​​min=0 和 max=9 中：有效範圍相同，但呼叫會做出新的獨立選擇。
- 對於索引選擇，計數必須為正。特殊兼容情况 Random(0)=0 并不意味着空集合在索引 0 处有元素。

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7。等界全範圍int - 直接腳本

**參數與執行流程：**

- min=7 和 max=7 給出單一結果 7。
- min=−100 和 max=−50 僅給出負數，包括兩個邊界。
- 最後一次呼叫覆蓋了整個帶符號的32位int。其結果可以是正數、負數或零。
- 邊界是從小到大的。對 Random(10, 1) ​​的錯誤呼叫停止，並顯示訊息 min must not equal max；它不需要用於反轉範圍。

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
