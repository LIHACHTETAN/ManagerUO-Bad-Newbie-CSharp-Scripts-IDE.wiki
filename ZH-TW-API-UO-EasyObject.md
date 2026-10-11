[Українська](API-UO-EasyObject) · [Русский](RU-API-UO-EasyObject) · [English](EN-API-UO-EasyObject) · [Deutsch](DE-API-UO-EasyObject) · [Français](FR-API-UO-EasyObject) · [Italiano](IT-API-UO-EasyObject) · [Español](ES-API-UO-EasyObject) · [繁體中文](ZH-TW-API-UO-EasyObject) · [日本語](JA-API-UO-EasyObject) · [한국어](KO-API-UO-EasyObject)

# UO.EasyObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

儲存物件名稱，無需互動式目標查詢。

## 參數

- `name` — 運行時物件條目的名稱，解析為 string。
- `object` - 可選serial/連結。沒有它，GetLastObject 會被保留。

## 傳回值

void - 無回傳值。

## 行為

- State.Objects.Set 取代名稱條目。單參數形式使用最後使用的物件而不是LastTarget。該分支不會單獨檢查世界上物件的存在。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。儲存最後一個物件 - 直接腳本

**參數與執行流程：**

- 該名稱被賦予當前的LastObject。

```csharp
UO.EasyObject("last-used");
```

### 2。拯救自己——腳本功能

**參數與執行流程：**

- 雙參數形式保留了傳遞的serial。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

### 3。刪除臨時條目 - 腳本類

**參數與執行流程：**

- Forget 僅刪除已儲存的名稱關聯。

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```
