[Українська](API-UO-Mount) · [Русский](RU-API-UO-Mount) · [English](EN-API-UO-Mount) · [Deutsch](DE-API-UO-Mount) · [Français](FR-API-UO-Mount) · [Italiano](IT-API-UO-Mount) · [Español](ES-API-UO-Mount) · [繁體中文](ZH-TW-API-UO-Mount) · [日本語](JA-API-UO-Mount) · [한국어](KO-API-UO-Mount)

# UO.Mount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

請求安裝選定的安裝/項目。

## 參數

- `mount` - 可選的 serial 目標。如果沒有參數，則取LastTarget。這是ID，不是graphic/type。必須裝載活的mobile，且距離不超過一個單元格；該物品必須位於角色的物品欄中（例如，空靈坐騎）。庫存中的任意物品都無法安裝：伺服器決定。

## 傳回值

void - 無回傳值。作為單獨一行調用，不將結果與1/true進行比較。伺服器回應後檢查25層。

## 行為

- 此指令發送一個使用協定物件UO (0x06) 的請求，無需模擬滑鼠。它繞過了介面的常見double點擊處理程序：在戰爭模式下，請求不會被攻擊取代。
- 從層25讀取安裝狀態。伺服器資料改變後；從指揮返回並不能確認著陸/卸載完成。
- 重複的掛載/卸載請求會暫時合併：直到圖層變更、字元變更或5秒過去後才會傳送新請求。這可以防止腳本之間出現重複。
- 如果角色缺席、退出遊戲或角色死亡，則不會發送請求。所有權、可用性和座位的最終規則由服務員決定。
- 如果角色已經掛載，目標是0/self，被破壞，死亡，或在指定條件下不可用，則不會發送請求。地面上的物体被拒绝。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。不含參數登陸lasttarget－直接腳本

**參數與執行流程：**

- 無參數：使用LastTarget。 Print 不確認伺服器同意。

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。傳遞明確ID並檢查層 - 腳本函數

**參數與執行流程：**

- mount=目標，數字25指自訂角色圖層。如果已經騎行，則無需提出新請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。具有有限等待的完整函數 - 腳本類

**參數與執行流程：**

- 目標 — ID 目標。一個請求，則最多 20 等待 50 毫秒。 true/false 回傳我們的助手，UO.Mount 本身回傳 Unit。
- false表示該層在此期間沒有出現；伺服器回應仍可能較晚。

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
