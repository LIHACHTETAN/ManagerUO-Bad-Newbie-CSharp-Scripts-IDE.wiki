[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.BandageSelf();
```

將角色放置為UO.Wait目標並使用從背包中選擇的`0x0E21`類型繃帶。該操作由客戶端發送並由伺服器非同步執行。

## 參數

沒有參數。

## 傳回值

`void`。此方法不回到治療狀態，也不等待包紮完成。

## 行為

- 運行時設定目標`Self`，然後在背包中搜尋與任何hue最接近的類型`0x0E21`匹配的物品並使用它。如果未找到繃帶，搜尋會將其報告到系統日誌；搜尋結果不會返回呼叫腳本。治療的可能性和結果取決於角色的伺服器狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。使用背包中找到的繃帶為自己身上一次。 - 直接腳本

**參數與執行流程：**

- 使用背包中找到的繃帶為自己身上一次。

```csharp
UO.BandageSelf();
```

### 2。首先檢查連接，然後調度操作；呼叫不等待治療結束。 - 腳本功能

**參數與執行流程：**

- 首先檢查連接，然後調度操作；呼叫不等待治療結束。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。此程序僅報告繃帶的使用情況，並未報告治療的成功情況。 - 腳本類

**參數與執行流程：**

- 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
