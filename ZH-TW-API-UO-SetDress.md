[Українська](API-UO-SetDress) · [Русский](RU-API-UO-SetDress) · [English](EN-API-UO-SetDress) · [Deutsch](DE-API-UO-SetDress) · [Français](FR-API-UO-SetDress) · [Italiano](IT-API-UO-SetDress) · [Español](ES-API-UO-SetDress) · [繁體中文](ZH-TW-API-UO-SetDress) · [日本語](JA-API-UO-SetDress) · [한국어](KO-API-UO-SetDress)

# UO.SetDress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

記住目前穿著的衣服和盔甲以供後續修復。

## 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

## 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

## 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- [UO.SetDress](ZH-TW-API-UO-SetDress) · [UO.Dress](ZH-TW-API-UO-Dress) · [UO.DressSavedSet](ZH-TW-API-UO-DressSavedSet) · [UO.SetArm](ZH-TW-API-UO-SetArm) · [UO.Arm](ZH-TW-API-UO-Arm) · [UO.DressSpeed](ZH-TW-API-UO-DressSpeed)
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接使用-直接腳本

**參數與執行流程：**

- 照片是現在拍攝的，當時必要的東西已經穿上了。挑戰不裝備背包中的物品。

```csharp
UO.SetDress("travel");
```

### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 不同的儲存庫中使用相同的名稱。 SetDress()也单独存储未命名集合；它不是对以前记录的名称的选择。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- SaveIfReady 檢查控制層：3 - 鞋子用於衣服，1 - 右手用於武器。如果為空，則不會覆蓋快照。回傳的1/0屬於助手，而非SetDress/SetArm。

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
