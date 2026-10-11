[Українська](API-UO-UseSecondaryAbility) · [Русский](RU-API-UO-UseSecondaryAbility) · [English](EN-API-UO-UseSecondaryAbility) · [Deutsch](DE-API-UO-UseSecondaryAbility) · [Français](FR-API-UO-UseSecondaryAbility) · [Italiano](IT-API-UO-UseSecondaryAbility) · [Español](ES-API-UO-UseSecondaryAbility) · [繁體中文](ZH-TW-API-UO-UseSecondaryAbility) · [日本語](JA-API-UO-UseSecondaryAbility) · [한국어](KO-API-UO-UseSecondaryAbility)

# UO.UseSecondaryAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.UseSecondaryAbility();
```

召喚額外的武器能力。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 召喚額外的武器能力。

```csharp
UO.UseSecondaryAbility();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
