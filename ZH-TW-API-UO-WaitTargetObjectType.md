[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

## 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `type` - 第二項的圖形/type，int/十六進位/命名為type。
- `color` - 第二科目可選hue; -1 預設為任意。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 允許第一個 serial 到 GetObject；第二個查找FindType(type,顏色,1,-1,false)。如果兩者都是正數，則呼叫bridge.WaitTargetObject(first,second)。目標的順序保持不變。
- 如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新TicksTarget，也不使用該項目。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 允許第一個 serial 到 GetObject；第二個查找FindType(type,顏色,1,-1,false)。如果兩者都是正數，則呼叫bridge.WaitTargetObject(first,second)。目標的順序保持不變。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果至少有一個目標缺失/非積極 - 訊息和 CancelNextTarget，則兩個目標均未設定。該分支不更新TicksTarget，也不使用該項目。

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
