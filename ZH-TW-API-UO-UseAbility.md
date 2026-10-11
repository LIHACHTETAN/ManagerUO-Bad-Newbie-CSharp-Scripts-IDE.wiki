[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.UseAbility(object? arg0);
```

請求當前武器可用的能力。

## 參數

- `abilityName` - 能力名稱或int ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示ID。
- `abilityId` - 能力名稱或int ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示ID。

## 傳回值

數字標誌int: 1 - ID 匹配當前玩家的主/副能力，並調用相應的GameActions； 0 - 沒有玩家，未知 ID/或能力不屬於當前武器名稱或能力不屬於當前武器名稱。

## 行為

- 字串形式使用ResolveAbility；數字立即橋。 UseAbility。橋接從兩個當前能力中屏蔽0x80並匹配ID，然後呼叫UsePrimaryAbility或UseSecondaryAbility。
- 這是對本地請求的接受，而不是伺服器對命中、法力消耗或啟動的確認。可用的ID讀取為GetWeaponAbilities，活動名稱為GetActiveAbility。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求當前武器可用的能力。

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 字串形式使用ResolveAbility；數字立即橋。 UseAbility。橋接從兩個當前能力中屏蔽0x80並匹配ID，然後呼叫UsePrimaryAbility或UseSecondaryAbility。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是對本地請求的接受，而不是伺服器對命中、法力消耗或啟動的確認。可用的ID讀取為GetWeaponAbilities，活動名稱為GetActiveAbility。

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
