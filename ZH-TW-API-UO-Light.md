[Українська](API-UO-Light) · [Русский](RU-API-UO-Light) · [English](EN-API-UO-Light) · [Deutsch](DE-API-UO-Light) · [Français](FR-API-UO-Light) · [Italiano](IT-API-UO-Light) · [Español](ES-API-UO-Light) · [繁體中文](ZH-TW-API-UO-Light) · [日本語](JA-API-UO-Light) · [한국어](KO-API-UO-Light)

# UO.Light

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

局部設定客戶端的整體照明。

## 參數

- `value` — 可選整數：0..30，僅限於此範圍。無參形式使用0；這是寫，不是讀。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight 分配Light.Overall 和Light.RealOverall byte 的限定值。
- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 局部設定客戶端的整體照明。

```csharp
UO.Light();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight 分配Light.Overall 和Light.RealOverall byte 的限定值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```
