[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

將自訂靜態條目新增至本機腳本狀態。數字graphic用於探路器進行局部障礙物檢查；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留舊值，並且不會在路徑查找器中新增靜態。

## 參數

- `StaticItem` — 數字 graphic 或舊文字值。
- `WorldNum` - 用於記錄或本地靜態的卡片的索引。
- `graphic` — ID 從 `0` 到 `65535` 靜態。
- `z`——高度。当添加到探路器时，该值被限制在带符号byte的范围内。
- `hue` - hue；添加時，限制在`0`到`65535`的範圍內。
- `map` — 地圖索引；對於管理器處理，範圍僅限於`0`–`255`。
- `x` — 世界 X 用戶統計數據； int。管理器接受目前載入的地圖內的座標。
- `y` — 世界 Y 用戶統計數據； int。管理器接受目前載入的地圖內的座標。

## 傳回值

已建立條目的正ID。對於六參數形式，負的`graphic`、`x`、`y`或`map`，以及`graphic`高於`65535`，結果為`-1`。 ID可以傳遞給`UO.UserStaticExists`、`UO.RemoveUserStatic`或用於檢查/刪除舊記錄。傳回的 ID 本身並不確認靜態將在伺服器上可見或套用。

## 行為

- - `UO.AddUserStatic('tree', 0)` - 由於`tree`不是數字，因此在運行時狀態中保存一對原始值作為遺留記錄；探路者不使用它。
- 使用數字 graphic 的兩個參數呼叫會將 graphic 的靜態加到角色的目前座標，以及角色的 `z` 和 hue `0`。
- 六參數呼叫增加一個帶有給定 graphic、座標、海拔、hue 和地圖的靜態資料。尋路僅在活動地圖上並根據客戶端圖塊資料中的graphic標誌考慮它。

這些條目是腳本用戶端本地的：它們不會建立遊戲物件、發出網路請求或修改分片資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。將這對儲存為遺留資料；文字StaticItem不會對探路者造成障礙。 - 直接腳本

**參數與執行流程：**

- 將這對儲存為遺留資料；文字StaticItem不會對探路者造成障礙。

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2。數字graphic將會加入到角色在目前地圖上的位置。 - 腳本功能

**參數與執行流程：**

- 數字graphic將會加入到角色在目前地圖上的位置。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3。明確新增本地靜態graphic到指定位置和指定地圖。 - 腳本類

**參數與執行流程：**

- 明確新增本地靜態graphic到指定位置和指定地圖。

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
