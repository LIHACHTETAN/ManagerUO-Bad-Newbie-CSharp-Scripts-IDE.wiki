[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

從以下路徑中排除並查詢由graphic和hue所選的載入世界物件周圍的單元格路徑。

## 參數

- `ObjType` - 項目的圖形/type，0..65535。 0xFFFF 或 -1 允許任何型別。這不是serial特定實例。
- `Color` — 項目的色調，0..65535。 0xFFFF或-1允許任何顏色； 0 恰好意味著 hue 0。
- `Radius` — 單元內的半徑，0..255 包括在內。 0 排除項目單元格。 R 排除其周圍的方形 max(abs(dx),abs(dy)) <= R，包括對角線單元格。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 需要參數。不適當的範圍會導致腳本錯誤，而不是靜默數字截斷。
- 規則在目前運行時累積。組合匹配規則：最大半徑應用於一項。 ClearBadObjectList 刪除了所有這些規則。
- 考慮使用 Container=0 載入的動態項目，包括用戶端可存取的門。此過濾器不會選擇容器內的項目、NPC 和地圖靜態資料。對於字元使用avoidMobiles，對於單一單元格使用SetBadLocation。
- 當您啟動 MoveXY/NewMoveXY/MoveXYZ/PMove 或 GetPathArray/GetPathArray3D 時，將建立專案的規則和位置的快照。世界和清單的進一步改變不會改變這個快照；新的發射會收到新的資料。
- 過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。 X/Y 規則沒有單獨的 Z 限制。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。繞過某種類型的物件 - 直接腳本

**參數與執行流程：**

- ObjType=0x398C - 範例graphic：替換為伺服器上的障礙物類型。 Color=0xFFFF選擇任意顏色； Radius=1 消除每個匹配項周圍的 3×3 正方形。
- NewMoveXY 向東移動 5 個單元格，X/Y 精確，步行，無回調，超時=5000 毫秒。 ok=1表示達到目標； 0 不確認繞過。

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2。檢查路徑的顏色準確，無需移動 - 腳本功能

**參數與執行流程：**

- Color=0x0044 僅選擇 hue，Radius=0 僅排除該項目所佔用的單元格。 ClearBadObjectList 刪除了先前的類型和顏色規則。
- GetPathArray 回傳條目 [x,y,z]，包括原點。空數組意味著在給定當前約束的情況下沒有完整路徑。角色仍留在原地。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。暫時排除世界上任何物體的單元格 - 腳本類

**參數與執行流程：**

- ObjType=-1 和 Color=-1 都是通配符。 Radius=0 排除所有加載的世界物品的單元格，但不排除 NPC 或袋子中的內容。
- 清理適用於未來的請求。已接收到的路徑被保存；這是座標數組，而不是活動路線。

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
