[Українська](API-UO-WaitGumpEntry) · [Русский](RU-API-UO-WaitGumpEntry) · [English](EN-API-UO-WaitGumpEntry) · [Deutsch](DE-API-UO-WaitGumpEntry) · [Français](FR-API-UO-WaitGumpEntry) · [Italiano](IT-API-UO-WaitGumpEntry) · [Español](ES-API-UO-WaitGumpEntry) · [繁體中文](ZH-TW-API-UO-WaitGumpEntry) · [日本語](JA-API-UO-WaitGumpEntry) · [한국어](KO-API-UO-WaitGumpEntry)

# UO.WaitGumpEntry

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

更改目前命令的最多三個文字輸入欄位。

## 參數

- `index` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index2` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index3` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `state` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `text` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `state2` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `text2` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `state3` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `text3` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "textentry", 選擇器, value)。所有註冊表格都是2、4或6參數。
- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改目前命令的最多三個文字輸入欄位。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "textentry", 選擇器, value)。所有註冊表格都是2、4或6參數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
