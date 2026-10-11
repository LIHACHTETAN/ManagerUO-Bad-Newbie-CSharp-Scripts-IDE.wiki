[Українська](API-UO-CancelWaitTarget) · [Русский](RU-API-UO-CancelWaitTarget) · [English](EN-API-UO-CancelWaitTarget) · [Deutsch](DE-API-UO-CancelWaitTarget) · [Français](FR-API-UO-CancelWaitTarget) · [Italiano](IT-API-UO-CancelWaitTarget) · [Español](ES-API-UO-CancelWaitTarget) · [繁體中文](ZH-TW-API-UO-CancelWaitTarget) · [日本語](JA-API-UO-CancelWaitTarget) · [한국어](KO-API-UO-CancelWaitTarget)

# UO.CancelWaitTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CancelWaitTarget();
```

清除準備好的十字準線響應。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

## 行為

- 已發送到伺服器的回覆不會被撤回。
- 開啟的遊標保持活動狀態；稍後可以手動處理。
- 此佇列對於客戶端來說是公共的：它的清除適用於所有流程的準備回應。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。不准备 - 直接脚本

**參數與執行流程：**

- 沒有爭論。
- 對self的待處理回應被刪除。

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

### 2。替换之前准备好的点脚本函数

**參數與執行流程：**

- 1445/1690/0 是世界上新點的範例。
- 在設定新目標之前，舊的答案將會被刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3。逾時後拒絕-腳本類

**參數與執行流程：**

- UO.Wait=1000 ms 是此範例的限制。
- 檢查的是剩餘隊列，不是技能成功。如果沒有伺服器十字線，下一個外部命令將不會收到舊的回應。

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
