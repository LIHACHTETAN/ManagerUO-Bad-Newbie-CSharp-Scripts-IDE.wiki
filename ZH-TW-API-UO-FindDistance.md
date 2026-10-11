[Українська](API-UO-FindDistance) · [Русский](RU-API-UO-FindDistance) · [English](EN-API-UO-FindDistance) · [Deutsch](DE-API-UO-FindDistance) · [Français](FR-API-UO-FindDistance) · [Italiano](IT-API-UO-FindDistance) · [Español](ES-API-UO-FindDistance) · [繁體中文](ZH-TW-API-UO-FindDistance) · [日本語](JA-API-UO-FindDistance) · [한국어](KO-API-UO-FindDistance)

# UO.FindDistance

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

讀取或修改預設水平搜尋半徑。

## 參數

- `value` - 可選int。不帶爭論——閱讀；值——設定。值限制在0..255範圍內；負數變為0而非無限制。在新的運行時中：18；恢復的狀態可能包含不同的值。小數被截斷為零；數字字串 double/0x 也是可接受的。使用int來避免隱式轉換。

## 傳回值

不含參數：int是目前限制（單元格中的距離），找不到ID、物件數量或bool。 0的意思是零極限，不是失敗。有值：void——無值；這不是 true/false 或舊設定。安裝後，讀取FindDistance()以找出儲存的值。

## 行為

- 距離：距離客戶端範圍目前參考點的max(abs(dx),abs(dy))；對角線的正方形算 1。邊框已開啟。對於0，只有位於相同 X/Y 上的物件才適用。對於移動移動設備，距離會考慮步驟隊列的最終位置。
- 該設定儲存在目前腳本的執行時間；它的過程使用單一值。獨立的運行時有單獨的設定。讀取和寫入不會觸發搜尋、清除FindItem/FindCount/GetFoundItems、傳送封包、移動角色或載入遠端物件。
- FindTypeEx 和 FindTypesArrayEx 在地面搜尋時使用這些限制，但不在容器內搜尋。其餘過濾器是type、hue、Ignore 以及是否存在已載入物件。 FindAtCoord 忽略這兩個限制。在擴展命令中，明確距離/maxZ可以覆蓋設定；此類參數中的 -1 表示採用該設置，而不是將設定本身設為 -1。 FindList 在搜尋容器時也會過濾Z；指定的容器例外不適用於它。
- 在臨時搜尋之前，請儲存該值並將其恢復到Finally。安裝不會自動取消。最後可以正常完成並捕捉腳本錯誤；緊急停止不能用作清潔機制。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取、設定和範圍限制 - 直接腳本

**參數與執行流程：**

- previous 儲存實際設定。 value:=5 設定正常限值； 1000 顯示255 的極限。 Print 將結果作為不帶參數的單獨呼叫讀取。終於恢復以前的樣子了。

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

### 2。臨時地面搜尋 - 腳本功能

**參數與執行流程：**

- previous 保存呼叫程式碼的設定。 5僅改FindDistance；第二個限制不變。 0x0EED - 金色圖形，-1 - 任何 hue，Container=-1 - 世界，false - 無容器遞歸。 id - 一個serial； != 0 檢查可用性。 FindCount 計算整個物件/堆疊。最後恢復設置，而不是結果列表。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。全功能CountGroundInRange——腳本類

**參數與執行流程：**

- CountGroundInRange(graphic,半徑,高度)儲存兩個限制，設定半徑=5和高度=10，找出graphic=0x0EED並回傳FindCount()。堆疊被視為一個物件。完整的函數在Main之後給出。最後，即使透過返回退出，也會恢復這兩個限制；搜尋結果仍然可用。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
