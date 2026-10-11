[Українська](API-UO-MFGI) · [Русский](RU-API-UO-MFGI) · [English](EN-API-UO-MFGI) · [Deutsch](DE-API-UO-MFGI) · [Français](FR-API-UO-MFGI) · [Italiano](IT-API-UO-MFGI) · [Español](ES-API-UO-MFGI) · [繁體中文](ZH-TW-API-UO-MFGI) · [日本語](JA-API-UO-MFGI) · [한국어](KO-API-UO-MFGI)

# UO.MFGI

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MFGI();
```

列印目前搜尋結果清單。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並以「|」連接各行分隔符號。不執行新的搜尋；空列表給出空字串。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 列印目前搜尋結果清單。

```csharp
UO.MFGI();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並以「|」連接各行分隔符號。不執行新的搜尋；空列表給出空字串。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```
