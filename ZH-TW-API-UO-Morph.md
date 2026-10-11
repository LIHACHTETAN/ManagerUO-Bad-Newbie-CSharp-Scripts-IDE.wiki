[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Morph(object? arg0);
```

本地更改目前角色的graphic。

## 參數

- `type` - int body graphic 或由 ResolveType 解析的字串 type。 0恢復與第一個Morph一起保存的graphic；非零數減少為ushort。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.Morph沒有玩家不會改變任何東西。第一次呼叫時，它會儲存 _originalGraphic，然後將其指派給 Player.Graphic。即使 Player 遺失，運行時也會更新 ticksAnim=Timer。
- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該橋接函數檢查，並被縮減為 16 位元。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 本地更改目前角色的graphic。

```csharp
UO.Morph("0x0190");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.Morph沒有玩家不會改變任何東西。第一次呼叫時，它會儲存 _originalGraphic，然後將其指派給 Player.Graphic。即使 Player 遺失，運行時也會更新 ticksAnim=Timer。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是本地外觀，而不是伺服器改造或種族/可用技能的變化。 ushort 以外的值不會被該橋接函數檢查，並被縮減為 16 位元。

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
