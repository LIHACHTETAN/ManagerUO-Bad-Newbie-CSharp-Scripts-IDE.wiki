[Українська](API-UO-UseOtherPaperdollScroll) · [Русский](RU-API-UO-UseOtherPaperdollScroll) · [English](EN-API-UO-UseOtherPaperdollScroll) · [Deutsch](DE-API-UO-UseOtherPaperdollScroll) · [Français](FR-API-UO-UseOtherPaperdollScroll) · [Italiano](IT-API-UO-UseOtherPaperdollScroll) · [Español](ES-API-UO-UseOtherPaperdollScroll) · [繁體中文](ZH-TW-API-UO-UseOtherPaperdollScroll) · [日本語](JA-API-UO-UseOtherPaperdollScroll) · [한국어](KO-API-UO-UseOtherPaperdollScroll)

# UO.UseOtherPaperdollScroll

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.UseOtherPaperdollScroll(object? arg0);
```

透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。

## 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ObjID 指的是字符，而不是ID 滾動按鈕。該呼叫不會讀取 paperdoll 結構，也不會等待它開啟。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ObjID 指的是字符，而不是ID 滾動按鈕。該呼叫不會讀取 paperdoll 結構，也不會等待它開啟。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
