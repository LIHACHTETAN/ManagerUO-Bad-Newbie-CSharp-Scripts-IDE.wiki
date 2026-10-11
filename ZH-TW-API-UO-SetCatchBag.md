[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## 參數

- `container` — 容器的序號，其保存的名稱「backpack」或「my」。 0 取消分配。如果沒有參數，則使用 lastobject - 最後應用的對象，而不是重置。如果名稱未解析為正數serial，則分配將被刪除。安裝本身不會檢查伺服器可用性和物件遷移的適用性。

## 傳回值

void：無回傳值。如果 UO.SetCatchBag(...)，則不能使用 var 結果 = UO.SetCatchBag(...)，或期望數字 1 作為確認。實際的移動由單獨的命令執行，例如Grab。

## 行為

- UO.SetCatchBag()和UO.SetReceivingContainer()具有不同的不帶參數的形式值：第一個採用lastobject，第二個重置容器。
- 明確重設：UO.UnsetCatchBag()、UO.UnsetReceivingContainer() 或 UO.SetCatchBag(0)。重置後，Grab 將使用其背包，無需單獨分配。
- 設定serial並不意味著伺服器將允許該項目放置在那裡。在實際傳輸過程中會檢查距離、存在性和可用性。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。明確分配你的背包 - 直接腳本

**參數與執行流程：**

- 單一容器參數接收字串“backpack”。運行時允許它在你的背包的serial中。
- 該呼叫寫在單獨的行上，沒有 var 結果，因為它會傳回 Unit。訊息Print描述了設置，並不確認項目的傳輸。

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2。選擇上次使用的容器 - 腳本功能

**參數與執行流程：**

- 此重載沒有參數：內部名稱為lastobject。
- 空括號並不意味著重置。只需雙擊即可預先選擇適當的容器。實際攜帶包的可用性取決於遊戲的當前狀態。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3。設定特定的serial，然後返回預設目的地-腳本類

**參數與執行流程：**

- 在第一次呼叫中，container=bag 包含十六進位字串 serial。 0x40001234是一個例子，你需要將其替換為你自己的值。
- 在第二次呼叫中，container=0取消分配它。以下沒有明確容器的 Grab 使用背包。
- 重設位於預期進位區塊之後。設定和重置不會傳回結果，也不會自行移動項目。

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
