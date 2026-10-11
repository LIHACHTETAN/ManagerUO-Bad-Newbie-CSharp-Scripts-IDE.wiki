[Українська](API-UO-KeyPress) · [Русский](RU-API-UO-KeyPress) · [English](EN-API-UO-KeyPress) · [Deutsch](DE-API-UO-KeyPress) · [Français](FR-API-UO-KeyPress) · [Italiano](IT-API-UO-KeyPress) · [Español](ES-API-UO-KeyPress) · [繁體中文](ZH-TW-API-UO-KeyPress) · [日本語](JA-API-UO-KeyPress) · [한국어](KO-API-UO-KeyPress)

# UO.KeyPress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

合成一次或多次虛擬按鍵操作。

## 參數

- `key` - int 虛擬鍵 Windows，簡化為 byte。它不是字串，也不是ID目標。
- `count` — 可選重複次數，預設為1。 0/負 - 無需按下或等待。
- `delay` - 每次按下（包括最後一次按下）後可選的毫秒暫停；預設為105。透過網橋傳輸。 Wait，不受此功能進一步限制。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。
- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成一次或多次虛擬按鍵操作。

```csharp
UO.KeyPress(0x70);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
