[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## 參數

- `arg0`/layer - 設備層的整數。右手 - 1，左手 - 2。選擇一個真實的物品槽。
- `arg1` / type - 一個物品的整個graphic，例如匕首的0x0F51。這不是serial。在背包和嵌套容器的裝載內容中搜尋任何hue。

## 傳回值

如果客戶接受服裝請求，則此C#表格返回int：1，否則返回0。傳遞兩個整數（層數和graphic）；字串值選擇不同的運行時合約，不適合這種形式。呼叫不會等待伺服器確認。對於字串圖層名稱，請使用 [UO.EquipT](ZH-TW-API-UO-EquipT)，它傳回 void。

## 行為

- 兩個參數都是必需的。首先FindType尋找背包中的物品，然後Equip檢查其是否合適。搜尋更新整體結果FindItem/FindCount/GetFoundItems。如果有多個符合項，則選擇第一個適合搜尋的項目；品質、hue 或名稱沒有單獨的選擇。
- 客戶端檢查可穿戴標誌、物品的實際層（1..29）以及提起它的能力。必須加載該項目。伺服器另外決定是否允許佩戴；接受的本地請求並不證明成功。
- 如果缺少某個項目，null 表單將顯示訊息「未找到項目」；數字形式回傳0。若您需要依顏色/serial選擇特定項目，請單獨使用FindType和Equip。 [UO.Equip](ZH-TW-API-UO-Equip) 取得找到的項目的 ID。
- 在等待回應時，請勿同時開始另一個項目傳輸。檢查圖層變化而不是無休止地重複操作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。透過graphic請求匕首裝備 - 直接腳本

**參數與執行流程：**

- 兩個參數都是整數：匕首的層1和graphic。值1確認請求被客戶端而非伺服器接受。

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2。請求後檢查插槽 - 腳本函數

**參數與執行流程：**

- 等待並不能取代檢查：讀取層上的實際內容。該腳本不會無休止地重複傳輸。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3。僅在所需物品沒有時才佩戴 - 場景類

**參數與執行流程：**

- 首先檢查目前設備；一次請求後，驗證嘗試次數僅限二十次。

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
