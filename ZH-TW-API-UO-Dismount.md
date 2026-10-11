[Українська](API-UO-Dismount) · [Русский](RU-API-UO-Dismount) · [English](EN-API-UO-Dismount) · [Deutsch](DE-API-UO-Dismount) · [Français](FR-API-UO-Dismount) · [Italiano](IT-API-UO-Dismount) · [Español](ES-API-UO-Dismount) · [繁體中文](ZH-TW-API-UO-Dismount) · [日本語](JA-API-UO-Dismount) · [한국어](KO-API-UO-Dismount)

# UO.Dismount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Dismount();
```

如果角色目前已安裝，則要求卸載。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。作為單獨一行調用，不將結果與1/true進行比較。伺服器回應後檢查25層。

## 行為

- 此指令發送一個使用協定物件UO (0x06) 的請求，無需模擬滑鼠。它繞過了介面的常見double點擊處理程序：在戰爭模式下，請求不會被攻擊取代。
- 從層25讀取安裝狀態。伺服器資料改變後；從指揮返回並不能確認著陸/卸載完成。
- 重複的掛載/卸載請求會暫時合併：直到圖層變更、字元變更或5秒過去後才會傳送新請求。這可以防止腳本之間出現重複。
- 如果角色缺席、退出遊戲或角色死亡，則不會發送請求。所有權、可用性和座位的最終規則由服務員決定。
- 如果25層為空，則沒有提示，紙娃娃也打不開。具有 graphic 0x3E96 的服務船物品不算是該團隊的普通坐騎。
- UO.Exec("dismount") 呼叫相同的處理程序並使用相同的重播保護。您無法在卸載行中傳遞參數：額外的參數會導致錯誤並且不會發送請求。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。請求卸載 - 直接腳本

**參數與執行流程：**

- 沒有參數。也沒有回傳值。

```csharp
UO.Dismount();
```

### 2。在請求之前檢查已安裝的項目是否存在 - 腳本功能

**參數與執行流程：**

- 騎乘 — 圖層項的ID，不是再呼叫Mount的目標。 Dismount 接受零個參數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ridden = UO.ObjAtLayer(25);
    if (Truth(ridden == 0))
    {
        UO.Print("No loaded mount layer");
        return null;
    }

    UO.Print("Mounted item ID: " + Convert.ToString(ridden));
    UO.Dismount();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的空層等待功能-腳本類

**參數與執行流程：**

- 如果該層已經為空或在預期內變為空，則 Helper 會傳回 true。它發送的請求不超過一個。
- 這是伺服器回應後對客戶端狀態的檢查，而不是UO.Dismount的回傳值。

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
        var dismounted = await TryDismount();
        UO.Print("Mount layer empty: " + Convert.ToString(dismounted));
        return null;
    }

    async Task<dynamic> TryDismount()
    {
        if (Truth(UO.ObjAtLayer(25) == 0))
        {
            return true;
        }

        UO.Dismount();
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) == 0))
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
