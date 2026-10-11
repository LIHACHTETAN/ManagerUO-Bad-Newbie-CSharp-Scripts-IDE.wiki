[Українська](API-UO-PartyCanLootMe) · [Русский](RU-API-UO-PartyCanLootMe) · [English](EN-API-UO-PartyCanLootMe) · [Deutsch](DE-API-UO-PartyCanLootMe) · [Français](FR-API-UO-PartyCanLootMe) · [Italiano](IT-API-UO-PartyCanLootMe) · [Español](ES-API-UO-PartyCanLootMe) · [繁體中文](ZH-TW-API-UO-PartyCanLootMe) · [日本語](JA-API-UO-PartyCanLootMe) · [한국어](KO-API-UO-PartyCanLootMe)

# UO.PartyCanLootMe

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.PartyCanLootMe(object? arg0);
```

更改是否允許隊伍成員從屍體上移除物品。

## 參數

- `Value` - 0 關閉；任何非零整數包括。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- PartyCanLoot本地設定Party.CanLoot並呼叫RequestPartyLootState（啟用）。非零值打開，0 關閉。伺服器仍然檢查規則。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改是否允許隊伍成員從屍體上移除物品。

```csharp
UO.PartyCanLootMe(1);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- PartyCanLoot本地設定Party.CanLoot並呼叫RequestPartyLootState（啟用）。非零值打開，0 關閉。伺服器仍然檢查規則。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
    return null;
}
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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```
