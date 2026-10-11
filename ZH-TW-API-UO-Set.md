[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Set(object? arg0, object? arg1);
```

更改三個舊設定之一。

## 參數

- `name` — 不區分大小寫的字串：「finddistance」、「grabdelay」或「equipfordress」。未知的名字被默默無視。
- `value` - int 或 double/0x-文本。对于字符串形式TryStr2Int；不正确的文本变成0，而不是错误。
- `valueStr` - int 或 double/0x-文本。对于字符串形式TryStr2Int；不正确的文本变成0，而不是错误。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。
- 字串值先轉換為TryStr2Int，並使用fallback=0。因此，拼字錯誤可能會將0寫入識別的設定中。 Set本人不找東西，也不換衣服。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改三個舊設定之一。

```csharp
UO.Set("finddistance", 10);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 字串值先轉換為TryStr2Int，並使用fallback=0。因此，拼字錯誤可能會將0寫入識別的設定中。 Set本人不找東西，也不換衣服。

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
