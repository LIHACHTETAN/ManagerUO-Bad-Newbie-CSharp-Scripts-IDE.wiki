[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## 參數

- `layer`——設備層。線「Rhand」是右手（1），「Lhand」是左手（2）；數字也是可以接受的。所有可識別的名稱都列在圖層表中。字串“1”不會替換數字1：未知的字串名稱會導致錯誤。選擇事物本身的實際層：此指令不會變更其有效槽。
- `type` - 一個 graphic 物品，例如 0x0F51 - 一把匕首。它不是特定事物的serial，也不是身體mobile的graphic。數字或數字十六進位字串。不指定顏色：搜尋任意hue；遞歸搜尋包括背包中已載入的子容器。 -1/0xFFFF，因為這裡的通配符搜尋對於選擇武器幾乎沒有用：將採取第一個可能與圖層不匹配的東西。

## 傳回值

void：此C#形式不傳回值。不要將其呼叫分配給變量，也不要在 if 中使用它。若要測試是否接受兩個整數參數的請求，請使用 UO.Equipt。在這兩種情況下，請在伺服器通過ObjAtLayer和GetType回應後檢查實際設備。

## 行為

- 兩個參數都是必需的。首先FindType尋找背包中的物品，然後Equip檢查其是否合適。搜尋更新整體結果FindItem/FindCount/GetFoundItems。如果有多個符合項，則選擇第一個適合搜尋的項目；品質、hue 或名稱沒有單獨的選擇。
- 客戶端檢查可穿戴標誌、物品的實際層（1..29）以及提起它的能力。必須加載該項目。伺服器另外決定是否允許佩戴；接受的本地請求並不證明成功。
- 如果缺少某個項目，void 表單將顯示訊息「未找到項目」；數字形式回傳0。若您需要依顏色/serial選擇特定項目，請單獨使用FindType和Equip。 [UO.Equip](ZH-TW-API-UO-Equip) 取得找到的項目的 ID。
- 在等待回應時，請勿同時開始另一個項目傳輸。檢查圖層變化而不是無休止地重複操作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。透過字串圖層名稱裝備匕首 - 直接腳本

**參數與執行流程：**

- 右手線選擇右手圖層。匕首必须放在装满物品的背包中才能拿到。任何顏色；參數的數量始終是兩個。

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。處理數字表單失敗 - 腳本函數

**參數與執行流程：**

- 1 - 層，0x0F51 - type。字串C#形式EquipT回傳void；請求的接受不能透過其結果來驗證。 300 ms - 例如短暫等待；之後沒有任何東西並不能證明伺服器確實故障。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。功能齊全：穿上等待想要的type-場景類

**參數與執行流程：**

- timeoutMs=2000 指定最長等待時間（以毫秒為單位）。每50毫秒檢查一次不會發送重新裝備。這個自訂函數的true表示客戶端已經在圖層上看到了想要的type；這是比傳回的 Equipt 請求接受更強的檢查。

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
