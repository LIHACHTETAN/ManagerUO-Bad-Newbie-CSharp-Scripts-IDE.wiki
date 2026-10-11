[Українська](API-UO-TicksSpell) · [Русский](RU-API-UO-TicksSpell) · [English](EN-API-UO-TicksSpell) · [Deutsch](DE-API-UO-TicksSpell) · [Français](FR-API-UO-TicksSpell) · [Italiano](IT-API-UO-TicksSpell) · [Español](ES-API-UO-TicksSpell) · [繁體中文](ZH-TW-API-UO-TicksSpell) · [日本語](JA-API-UO-TicksSpell) · [한국어](KO-API-UO-TicksSpell)

# UO.TicksSpell

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.TicksSpell();
```

讀取保存的標記TicksSpell。

## 參數

沒有參數。

## 傳回值

int — 標記 UO.Timer 從運行時開始算起十分之一秒。 0 — 標記尚未設定或事件發生在前十分之一秒內；它不是毫秒或日曆時間。

## 行為

- 返回字段ticksSpell。由成功受理的Cast/CastAtTarget更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。
- UO.Timer() - 此標記以十分之一秒為單位計算年齡。不比較不同運行時間之間的分數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取保存的標記TicksSpell。

```csharp
var stamp = UO.TicksSpell();
UO.Print(stamp);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 返回字段ticksSpell。由成功受理的Cast/CastAtTarget更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksSpell();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- UO.Timer() - 此標記以十分之一秒為單位計算年齡。不比較不同運行時間之間的分數。

## 咒語/咒語

[法術/法術](ZH-TW-Spell-Catalog)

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
        var before = UO.TicksSpell();
        UO.Wait(250);
        var after = UO.TicksSpell();
        UO.Print(before = after);
        return null;
    }
}
```
