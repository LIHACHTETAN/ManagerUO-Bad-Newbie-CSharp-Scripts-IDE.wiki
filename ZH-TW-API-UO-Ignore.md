[Українська](API-UO-Ignore) · [Русский](RU-API-UO-Ignore) · [English](EN-API-UO-Ignore) · [Deutsch](DE-API-UO-Ignore) · [Français](FR-API-UO-Ignore) · [Italiano](IT-API-UO-Ignore) · [Español](ES-API-UO-Ignore) · [繁體中文](ZH-TW-API-UO-Ignore) · [日本語](JA-API-UO-Ignore) · [한국어](KO-API-UO-Ignore)

# UO.Ignore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

從正常搜尋忽略清單中新增或刪除serial。

## 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `stateValue` — 可選模式。數字0關閉，非零開啟。 「off」、「false」（不區分大小寫）和「0」行被關閉；任何其他行包括。沒有模式參數 - 新增。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Ignore(id) 呼叫bridge.Ignore(serial)，它將serial加到State.IgnoredSerials。 Ignore(id,stateValue) ​​選擇Ignore 或 Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。
- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 從正常搜尋忽略清單中新增或刪除serial。

```csharp
UO.Ignore("lasttarget");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Ignore(id) 呼叫bridge.Ignore(serial)，它將serial加到State.IgnoredSerials。 Ignore(id,stateValue) ​​選擇Ignore 或 Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
