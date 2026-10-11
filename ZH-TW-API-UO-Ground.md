[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Ground();
```

傳回搜尋容器參數或傳送目的地的特殊土地指示符。

## 參數

沒有參數。

## 傳回值

int，永远是0。这个零是有效的地面指示符，不是false，不是搜索错误，不是ID项目，graphic，地图编号或坐标。不要檢查Ground()作為成功的標誌；檢查傳遞該值的搜尋或傳輸結果。

## 行為

- 沒有參數。 Ground() 呼叫本身不搜尋任何東西，不移動任何東西，不開啟目標，不傳送資料包，也不改變先前搜尋的結果。進入遊戲前，同樣返回0。
- 發送 FindType、FindList、Count、FindTypeEx、FindTypesArrayEx、CountEx 或 MoveItem 指令到容器/目標位置。搜尋會看到載入的世界對象，但不會載入遠處的儲存格。用於傳輸到地面 X/Y/Z - 世界座標，而不是容器視窗像素。
- FindType(type, color) 仍然在庫存中尋找：第二個參數是顏色。對於土地，寫 FindType(type,顏色,UO.Ground())。在舊緊湊型FindType/MoveItem中，數字-1表示庫存；在相容的FindTypeEx/FindTypesArrayEx/CountEx - 1 也允許作為接地。使用UO.Ground()或明確名稱ground，請勿在未經檢查的情況下在不同指令之間傳遞數字名稱。
- 命令與上述範例之間的符號差異描述了該客戶端。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取土地符號 - 直接腳本

**參數與執行流程：**

- 目的地接收int0，Print輸出該數字。呼叫本身不會丟棄任何內容。

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2。找到地上的一堆金子 - 腳本函數

**參數與執行流程：**

- 0x0EED - 金色圖形；第二個-1表示任何hue。 Ground() 設定全域搜索，false 停用容器遞歸。如果沒有結果，FindTypeEx 回傳 1 serial 或 0。 != 0 檢查此serial。使用當前的FindDistance/FindVertical和列表Ignore。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。地球上找兩個圖的完整函數-腳本類

**參數與執行流程：**

- FindGroundTypes（firstType、secondType、半徑、高度）搜尋半徑=5、高度=10的黃金0x0EED和黑珍珠0x0F7A。宣告變數類型[1]建立兩個儲存格；顏色[0]和容器[0] - 各一個。整個堆疊算一個結果；類型/顏色是可選的，相交的容器不會重複ID。函數傳回已儲存的陣列serial；最終恢復了這兩個極限。每個ID的主要輸出。完整給出了功能代碼。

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4。將已知項目移至角色的儲存格 - 直接腳本

**參數與執行流程：**

- 將 0x40001001 替換為可用項目的 serial。 IsObjectExists 首先檢查已載入的物件。 MoveItem(物品、金額、目的地、X、Y、Z)：金額=0 - 整個堆棧、Ground() - 土地、GetX/GetY/GetZ - 角色的世界單元。若客戶端接受了轉帳請求，結果為1，否則為0。這是MoveItem的結果，而不是Ground()，也不是來自伺服器的傳送確認。

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
