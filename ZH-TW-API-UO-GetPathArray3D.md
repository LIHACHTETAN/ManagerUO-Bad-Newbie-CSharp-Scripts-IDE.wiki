[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。

## 參數

- `startX` — 初始世界 X， 0..65535.
- `startY` — 初始世界 Y， 0..65535.
- `startZ` — 初始高度 -128..127。
- `finishX` — 目標世界 X，0..65535。
- `finishY` — 目標世界 Y，0..65535。
- `finishZ` — 目標高度 —128..127.
- `map` — 目前載入的卡片的編號，例如UO.WorldNum()。另一個地圖給出一個空數組，包括匹配的 X/Y/Z。
- `accuracyXY` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其中。值限制在0..20範圍內； 0 需要精確的 X/Y。
- `accuracyZ` — 高度公差：abs（實際 Z - 要求 Z），有限 0..255。零需要精確的高度； 255 實際上禁用 Z 限制。
- `run` - 必需的相容運行標誌。該請求不會移動任何東西；在這種形式中，Optimized 始終是true，因此運行不會改變單元格的順序或步驟數。
- `maxSteps` — 沒有起點的路徑邊數的可選限制。 0/陰性/缺席使用一般限制4096。這裡考慮的是細胞，與觀察到的NewMoveXY變化相反。
- `maxDistance` — 到目標的初始距離 max(abs(dx),abs(dy)) 的可選限制。 0/缺席會禁用它。這不是遍歷過程中允許的偏差，也不是找到的路徑的長度。
- `avoidMobiles` - true 排除 X/Y 載入的字符，self 除外，透過呼叫開始時的快照；不考慮該過濾器的高度。預設為false。正常的客戶許可檢查仍然適用。
- `avoidStatics` - true 排除具有任何靜態條目的單元格，即使是可遍歷的或處於不同高度的單元格。預設為false。這是嚴格的過濾，而不僅僅是禁止不可逾越的圍牆。
- `allowDoors` - true 允許透過找到的門磚進行試探性路徑，即使關閉的門未通過正常檢查。預設為false。門打不開；執行期間必須再次檢查訪問、Z 和磁導率。
- `allowDiagonal` - true/缺席允許八個方向進行角度檢查； false - 只有四個前進方向。

## 傳回值

記錄數組`[x,y,z]`，每個欄位為int。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅非空數組，步數為ArrayLength(path)-1。空數組`[]`意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

## 行為

- 團隊只計算路線；它不會開始移動或打開門。要執行，請使用NewMoveXY/MoveXYZ 並檢查它們自己的結果。
- 搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。
- 不再 4096 打開節點，僅此而已 4096 步驟。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。
- 在客戶端中，計算分為最多 32 個節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。
- 驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。
- SetBadLocation 排除单元格，SetBadObject 排除合适加载的世界对象周围的区域。使用请求时运行时列表的快照；其他发射的禁令不会被继承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任意 Z 作為有效的起始位置。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。具有精確公差的相同高度路徑 - 直接腳本

**參數與執行流程：**

- 前三個值是原來的X/Y/Z；接下來的三個是目的。
- map=WorldNum(), accuracyXY=0, accuracyZ=0 需要精確位置。 run=false 不會觸發步行。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。所有帶有過濾器的參數都是腳本函數

**參數與執行流程：**

- 目標 1445/1690/20；accuracyXY=1，accuracyZ=2； run=true 仍然是相容性標誌。
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false。數組可能為空。
- 門間隙是一個規劃假設；不保證開放和通過。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。閱讀達到的最後一點 - 腳本類

**參數與執行流程：**

- accuracyXY=2/accuracyZ=5解析最近的合適點； maxSteps=100。
- 最後是計劃中的最後一個條目，而不是角色的當前位置。球隊沒有動他。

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
