[Українська](API-UO-SetDressSpeed) · [Русский](RU-API-UO-SetDressSpeed) · [English](EN-API-UO-SetDressSpeed) · [Deutsch](DE-API-UO-SetDressSpeed) · [Français](FR-API-UO-SetDressSpeed) · [Italiano](IT-API-UO-SetDressSpeed) · [Español](ES-API-UO-SetDressSpeed) · [繁體中文](ZH-TW-API-UO-SetDressSpeed) · [日本語](JA-API-UO-SetDressSpeed) · [한국어](KO-API-UO-SetDressSpeed)

# UO.SetDressSpeed

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetDressSpeed(object? arg0);
```

在換衣服請求之間設定暫停。

## 參數

- `delayms` - int，毫秒。該值僅限於10..10000（含）。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- SetDressSpeed 保存狀態。 DressSpeed = max(10, min(10000, 延遲))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。
- 小於10的值變為10，大於10000的值變為10000。團隊不穿脫物品。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在換衣服請求之間設定暫停。

```csharp
UO.SetDressSpeed(250);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- SetDressSpeed 保存狀態。 DressSpeed = max(10, min(10000, 延遲))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 小於10的值變為10，大於10000的值變為10000。團隊不穿脫物品。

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```
