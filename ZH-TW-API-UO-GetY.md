[Українська](API-UO-GetY) · [Русский](RU-API-UO-GetY) · [English](EN-API-UO-GetY) · [Deutsch](DE-API-UO-GetY) · [Français](FR-API-UO-GetY) · [Italiano](IT-API-UO-GetY) · [Español](ES-API-UO-GetY) · [繁體中文](ZH-TW-API-UO-GetY) · [日本語](JA-API-UO-GetY) · [한국어](KO-API-UO-GetY)

# UO.GetY

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetY();
int UO.GetY(object? arg0);
```

讀取已載入物件或目前字元的 Y 欄位。

## 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。
- `ObjID` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

## 傳回值

int 是 Y 座標。對於未知對象，傳回0。零也是一個有效的座標。在世界物體的單元格中測量；這些不是螢幕像素。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。
- 對於地面上的角色或物體，這是世界座標。容器內的物品在口香糖內具有 X/Y 位置；該命令不會將它們轉換為所有者的世界座標。
- 讀取物件的當前座標。此命令不會將待處理步驟轉換為路徑計算。

## 範例.csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取您的座標 - 直接腳本

**參數與執行流程：**

- 不含參數的形式選擇目前字元 self。
- 位置包含座標Y，而不是serial。

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

### 2。與選定的字元比較 - 腳本功能

**參數與執行流程：**

- lasttarget 應表示地面上已加載的角色或物品。
- delta — 沿一個軸的差異。它不是路線的長度；而是路線的長度。該值可能為負數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。記住一點，稍後比較 - 腳本類

**參數與執行流程：**

- id="self" 是字元選擇的明確形式。 UO.Wait=500 毫秒。
- 比較僅顯示 Y 軸的變化。這裡不考慮其他軸或旋轉的變化。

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
