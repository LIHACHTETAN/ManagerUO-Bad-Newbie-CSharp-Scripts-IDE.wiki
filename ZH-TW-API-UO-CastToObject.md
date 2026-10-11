[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

放置一個等待的物體目標並按名稱或數字ID發送咒語。

## 參數

- `SpellName` - string 帶有咒語名稱，包括下劃線而不是空格，或數字 ID 表示橋接。 Cast。
- `ObjID` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

## 傳回值

int/boolean result 1 — 用戶端接受了 Cast 請求； 0 — 請求被拒絕。伺服器未確認該咒語是否成功。

## 行為

- 字串形式經過CastAtTarget；數字形式先放WaitTargetObject，然後橋接.Cast。如果Cast失敗，則取消待處理的目標。接受後，ticksSpell 就會更新。
- 橋拒絕非正spellId、無連接和死字符。計時器標記發送，而不是發送結束；對物件的影響結果取決於伺服器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。善待自己 - 直接腳本

**參數與執行流程：**

- Heal 使 self 成為下一個伺服器遊標的目標。

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2。數字 ID - 腳本函數

**參數與執行流程：**

- 數位形式將 ID 4傳遞給客戶端；1表示發送請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3。檢查選定的物件 - 腳本類

**參數與執行流程：**

- 本地存在檢查有助於避免使用丟失的lasttarget。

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
