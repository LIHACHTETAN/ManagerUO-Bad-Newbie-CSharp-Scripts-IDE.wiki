[Українська](API-UO-FilterWeather) · [Русский](RU-API-UO-FilterWeather) · [English](EN-API-UO-FilterWeather) · [Deutsch](DE-API-UO-FilterWeather) · [Français](FR-API-UO-FilterWeather) · [Italiano](IT-API-UO-FilterWeather) · [Español](ES-API-UO-FilterWeather) · [繁體中文](ZH-TW-API-UO-FilterWeather) · [日本語](JA-API-UO-FilterWeather) · [한국어](KO-API-UO-FilterWeather)

# UO.FilterWeather

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

啟用或停用客戶端天氣過濾器。

## 參數

- `enabled` — 選用值：不含參數，過濾器開啟； 0 關閉，非零 int 開啟。

## 傳回值

void - 無回傳值。

## 行為

- 將規範化標誌寫入運行時狀態並將其傳遞給管理器。過濾器影響客戶端的處理；伺服器事件和其他日誌設定保持獨立。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。不含參數啟用 - 直接腳本

**參數與執行流程：**

- 零個參數意味著包含，而不是讀取。

```csharp
UO.FilterWeather();
```

### 2。關閉-腳本功能

**參數與執行流程：**

- 顯式的 0 會關閉客戶端過濾器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

### 3。開啟然後關閉 - 腳本類

**參數與執行流程：**

- 過濾器開啟並明顯返回到關閉狀態。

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```
