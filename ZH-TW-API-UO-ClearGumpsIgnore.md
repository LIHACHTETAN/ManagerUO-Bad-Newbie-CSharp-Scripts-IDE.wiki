[Українська](API-UO-ClearGumpsIgnore) · [Русский](RU-API-UO-ClearGumpsIgnore) · [English](EN-API-UO-ClearGumpsIgnore) · [Deutsch](DE-API-UO-ClearGumpsIgnore) · [Français](FR-API-UO-ClearGumpsIgnore) · [Italiano](IT-API-UO-ClearGumpsIgnore) · [Español](ES-API-UO-ClearGumpsIgnore) · [繁體中文](ZH-TW-API-UO-ClearGumpsIgnore) · [日本語](JA-API-UO-ClearGumpsIgnore) · [한국어](KO-API-UO-ClearGumpsIgnore)

# UO.ClearGumpsIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ClearGumpsIgnore();
```

清除兩組被忽略的gump ID 和gump serial 運行時間。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。

## 行為

- 不關窗戶。一旦清除，GetGumpInfo可以再次返回之前忽略的gump的快照。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。清除狀態-直接腳本

**參數與執行流程：**

- 清除兩組被忽略的gump ID 和gump serial 運行時間。

```csharp
UO.ClearGumpsIgnore();
```

### 2。設定後清除-腳本功能

**參數與執行流程：**

- 刪除已新增的忽略規則。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```
