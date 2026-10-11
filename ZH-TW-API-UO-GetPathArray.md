[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

返回從角色目前位置到 X/Y 的路徑，而不執行移動。

## 參數

- `Xdst` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `x` — 目的地世界座標X，0..65535。這不是 serial 或阿甘內的位置。
- `Ydst` — 目的地的世界 Y 座標，0..65535。
- `y` — 目的地的世界 Y 座標，0..65535。
- `Optimized` - true 允許對角過渡； false 在這種相容形式中留下四個直線方向。這和MoveXY中的Optimized的意思不同。
- `Accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其中。值限制在0..20範圍內； 0 需要精確的 X/Y。

## 傳回值

記錄數組`[x,y,z]`，每個欄位為int。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅非空數組，步數為ArrayLength(path)-1。空數組`[]`意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

## 行為

- 團隊只計算路線；它不會開始移動或打開門。要執行，請使用NewMoveXY/MoveXYZ 並檢查它們自己的結果。
- 搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。
- 不再 4096 打開節點，僅此而已 4096 步驟。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。
- 在客戶端中，計算分為最多 32 個節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。
- 驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。
- SetBadLocation 排除单元格，SetBadObject 排除合适加载的世界对象周围的区域。使用请求时运行时列表的快照；其他发射的禁令不会被继承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任意 Z 作為有效的起始位置。
- 目前卡、源X/Y/Z和目標Z取自角色。公差Z=255。沒有額外的移動/靜態過濾器或四參數形式的關門許可。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。找出步數 - 直接腳本

**參數與執行流程：**

- Xdst - 東邊五個單元格； Ydst 前者；優化=true；準確度=0。
- 計數包括起點。僅在檢查非空數組後才執行減法 1。

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。枚舉路線座標 - 腳本函數

**參數與執行流程：**

- 目標1445/1690； Optimized=false 排除對角線；精度 =1 解析公差方塊中最接近的單元格。
- 點[0]/[1]/[2] - X/Y/Z。它不是 graphic、serial 或表面類型。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。在單一移動命令之前檢查路徑 - 腳本類

**參數與執行流程：**

- 第一隊只計算路徑。第二個再檢查/執行動作，回呼=0，超時=5000。
- 如果你只是需要走，初步的GetPathArray是可選的，並且增加了工作量。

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
