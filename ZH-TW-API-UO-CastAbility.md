[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.CastAbility(object? arg0);
```

透過切換當前武器的選定能力 UseAbility：再次呼叫已選擇的能力會刪除選擇。

## 參數

- `abilityName` — 由ResolveClassicUOAbilityId解析的技能名稱或數字字串；未知值給出0。
- `abilityId` - int 從 1 到目錄長度 AbilityData。能力；該能力必須與當前角色的主要或次要能力相符。

## 傳回值

int 1 — 客戶端呼叫目前的主要/次要能力； 0 - 無角色，未知ID或能力與目前武器不符。

## 行為

- 1 描述了客戶端請求的接受，而不是伺服器成功命中或註銷資源。 ID不是目前的主/輔能力，即使它在目錄中也會回傳0。
- GameActions.UsePrimaryAbility/UseSecondaryAbility 檢查0x80 位。當該位元關閉時，取消選擇其他選項並傳送所選能力；當已啟用時，發送 ID 0 停用。然後該位被切換。返回 1 確認對此客戶端分支的調用，包括關閉。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。解決能力名稱 - 直接腳本

**參數與執行流程：**

- 目錄中的可用性與武器相符是分開的。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。按名稱呼叫 - 腳本函數

**參數與執行流程：**

- 該名稱解析為 ID 並根據當前武器進行檢查。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3。無效 ID - 腳本類

**參數與執行流程：**

- 零在目錄之外，返回0，無需激活。

## 咒語/咒語

[法術/法術](ZH-TW-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
