[Українська](API-UO-GetStaticTileData) · [Русский](RU-API-UO-GetStaticTileData) · [English](EN-API-UO-GetStaticTileData) · [Deutsch](DE-API-UO-GetStaticTileData) · [Français](FR-API-UO-GetStaticTileData) · [Italiano](IT-API-UO-GetStaticTileData) · [Español](ES-API-UO-GetStaticTileData) · [繁體中文](ZH-TW-API-UO-GetStaticTileData) · [日本語](JA-API-UO-GetStaticTileData) · [한국어](KO-API-UO-GetStaticTileData)

# UO.GetStaticTileData

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

從tiledata讀取靜態擴充引用條目graphic。

## 參數

- `Tile` 是一個 Graphic/type 條目，而不是 serial，也不是單元格內的索引。靜態表由命令名稱本身選擇。

## 傳回值

有效 graphic 的 17 欄位數組。除名稱 (string) 之外的所有欄位 int：

- `[0] graphic` — graphic/type 記錄。
- `[1] flags` — 低位 32 標誌位。
- `[2] name` - 來自tiledata的名稱（string）。
- `[3] weight` — 來自tiledata的權重。
- `[4] layer`——設備層號。
- `[5] count`是tiledata中的Count字段，而不是世界上的項目數。
- `[6] animId` - ID 動畫。
- `[7] hue` — hue 來自tiledata。
- `[8] lightIndex`——光源索引。
- `[9] height` — 高度graphic，而非世界高度Z。
- `[10] wet` — 1 如果安裝濕式，否則 0.
- 若無法通行則`[11] impassable` — 1，否則0。
- `[12] surface` — 1 若是表面，否則0。
- `[13] foliage` — 1 如果是樹葉，否則0。
- `[14] door` — 1 如果是門，否則0。
- `[15] wall` — 1 若是牆壁，否則0。
- `[16] container` — 1（如果是容器），否則為 0。

對於無效的graphic，沒有引用屬性：傳回一個短數組`[переданный graphic, 0, ""]`。在閱讀屬性之前檢查完整長度。這不是 Pascal 記錄或物件清單。

## 行為

- 該指令讀取tiledata，且不需要世界上具有該graphic的項目。標誌描述資源；結果不會取代完整的路由檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取條目名稱 - 直接腳本

**參數與執行流程：**

- Tile 是所選表格的數字 graphic。
- data[2] 包含名稱。長度檢查將完整條目與無效graphic的短條目分開。

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。檢查單一布林標誌 - 腳本函數

**參數與執行流程：**

- data[11] 是一個單獨的不可存取欄位：1（滿足條件），0（不滿足條件）。
- 此檢查不考慮單元格中的其他物件或角色的能力。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。列印graphic和通用標誌掩碼-腳本類

**參數與執行流程：**

- data[0]重複發送的graphic，data[1]是通用標誌掩碼。
- 遮罩可以同時包含多個位元；它的數值不是serial。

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
