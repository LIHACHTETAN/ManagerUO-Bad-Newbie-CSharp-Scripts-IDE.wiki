[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ChangeJournalLength(object? arg0);
```

變更保留的客戶端日誌歷史記錄限制。

## 參數

- `newLength` — 要轉換為 int 的記錄數。運轉時間限制低於1； JournalManager 受上述常數限制。 MAX_JOURNAL_HISTORY_COUNT。

## 傳回值

void - 無回傳值。

## 行為

- 保存狀態。 JournalLength，然後呼叫SetJournalLength。 JournalManager 通过将最旧的条目删除到新的限制来减少现有历史记录。過濾條目和日誌顯示是獨立的機制。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 100記錄歷史 - 直接腳本

**參數與執行流程：**

- 新的限制限制了保存的記錄數量。

```csharp
UO.ChangeJournalLength(100);
```

### 2。極簡歷史 - 腳本函數

**參數與執行流程：**

- 當限制減少時，舊條目將被刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3。空輸入 - 腳本類

**參數與執行流程：**

- 零被歸一化為1，而不是清除日誌。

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
