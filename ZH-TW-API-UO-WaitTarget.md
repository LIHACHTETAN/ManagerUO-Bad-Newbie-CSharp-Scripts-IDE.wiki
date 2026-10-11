[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

將serial放入下一個目標請求的佇列中，或使用過濾器選擇目標。

## 參數

- `target` — 允許正數 serial/alias 直接設置，其他參數被忽略。 0或-1啟用搜尋；另一個數位哨兵取消下一個目標。
- `type` - 可選graphic/type或型別遮罩； -1無限制。命名型別由ResolveType/ParseTypeMask解析。
- `color` - 可選 hue：-1 或 0xFFFF，無限制。
- `distance` — 可選的單元格內最大距離；預設為GetFindDistance。解析ResolveCompactDistance允許根據搜尋設定使用特殊值。
- `notoriety` - 可選號碼/遮罩惡名。非空遮罩限制移動候選人；如果沒有它，手機和world物品都會被考慮。
- `nearest` - 可選bool，預設true：依距離排序，然後是serial。
- `maxZ` — 可選最大絕對值(Z-selfZ)，預設GetFindVertical。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 搜尋時，排除self、serial=0、常規忽略清單和選定的命名type過濾器；重複項被刪除。直接正值serial不會通過這些過濾器。
- 搜尋僅讀取載入的物件。沒有匹配/無效哨兵 - 訊息和 CancelNextTarget。成功的選擇呼叫WaitTargetObject並更新TicksTarget。 WaitTarget本身不使用該物品，不打開目標，也不等待伺服器處理它。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將serial放入下一個目標請求的佇列中，或使用過濾器選擇目標。

```csharp
UO.WaitTarget("self");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 搜尋時，排除self、serial=0、常規忽略清單和選定的命名type過濾器；重複項被刪除。直接正值serial不會通過這些過濾器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 搜尋僅讀取載入的物件。沒有匹配/無效哨兵 - 訊息和 CancelNextTarget。成功的選擇呼叫WaitTargetObject並更新TicksTarget。 WaitTarget本身不使用該物品，不打開目標，也不等待伺服器處理它。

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
