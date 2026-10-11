[Українська](API-UO-WaitTextEntry) · [Русский](RU-API-UO-WaitTextEntry) · [English](EN-API-UO-WaitTextEntry) · [Deutsch](DE-API-UO-WaitTextEntry) · [Français](FR-API-UO-WaitTextEntry) · [Italiano](IT-API-UO-WaitTextEntry) · [Español](ES-API-UO-WaitTextEntry) · [繁體中文](ZH-TW-API-UO-WaitTextEntry) · [日本語](JA-API-UO-WaitTextEntry) · [한국어](KO-API-UO-WaitTextEntry)

# UO.WaitTextEntry

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitTextEntry(object? arg0);
```

嘗試將文字寫入目前命令的文字條目。

## 參數

- `Value` — 透過 ToString 發送文字；儲存為已傳送。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1, "textentry", -1, Text(0))。 key=-1 不是普通的空索引：只有在現有欄位對應到 Gump 實作中的這類 ID 時才可以寫入。
- 不等待未來的 Gump，不打開提示，也不註冊鉤子。如果沒有符合字段，SetGumpValue 將顯示一則訊息。對於已知字段，將 SetGump 與顯式 ID/索引結合使用。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 嘗試將文字寫入目前命令的文字條目。

```csharp
UO.WaitTextEntry("Example");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1, "textentry", -1, Text(0))。 key=-1 不是普通的空索引：只有在現有欄位對應到 Gump 實作中的這類 ID 時才可以寫入。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不等待未來的 Gump，不打開提示，也不註冊鉤子。如果沒有符合字段，SetGumpValue 將顯示一則訊息。對於已知字段，將 SetGump 與顯式 ID/索引結合使用。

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```
