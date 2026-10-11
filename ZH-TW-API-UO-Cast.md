[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Cast(object? arg0);
```

請求使用名字咒語。恰好一個參數：spellName，例如UO.Cast("Heal")。單獨選擇目標：使用滑鼠使用出現的十字線或經過WaitTargetObject之前的Cast。接受請求並不確認效果成功。

## 參數

- `spellName` - 必填行 - 引號中的法術英文名稱：「Heal」、「Cure」、「Greater Heal」。名稱不隨介面一起翻譯。該字典還可以識別內建別名和拼字單字。數字ID（包括字串「29」）、目標、距離、惡名、maxZ 和等待不是 Cast 參數。 [所有姓名和學校](ZH-TW-Spell-Catalog)。

## 傳回值

int: 1/true——客戶端接受了請求；0/false - 名稱無法識別或請求被本地拒絕。你可以寫 if UO.Cast("Heal") { ... } 或與 1/true 比較。這些不是 ID 法術或治療/傷害的證明。缺少或額外的參數會導致錯誤。該命令並不期望咒語能夠瞄準並完成。

## 行為

- 單一形式：UO.Cast(spellName)。沒有第二個或後續的參數。搜尋目標、準備回應、等待和清除是透過單獨的命令執行的。
- 若要手動選擇，請清除先前的佇列CancelWaitTarget，呼叫Cast並用十字線點選所需的物件。 Cast 本身不會清除佇列：腳本可以提前準備好。
- 對於自動目標，先呼叫 WaitTargetObject(serial/alias)，然後呼叫 Cast(name)。這個指令可以讓你快速回應伺服器的瞄準。對於沒有範圍的法術，不要準備答案。
- 伺服器決定法術的可用性、資源、有效目標、範圍和效果。正面的結果僅確認當地接受了請求。
- 如果伺服器發生故障，準備好的佇列可能會保持無人值守。在有限等待或本地故障後刪除它CancelWaitTarget。不要與目標並行運行其他腳本。
- 接受的請求更新TicksSpell。 Cast不會等待HP被動畫化、治癒或改變。目錄ID解釋了內部協議，但不取代參數中的名稱。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。治癒：用滑鼠選擇目標-直接腳本

**參數與執行流程：**

- 治癒是Cast的唯一論點。啟動後，使用遊戲瞄準器選擇角色。檢查伺服器故障和遊戲結果。

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。治癒：為自己設定單獨的目標 - 腳本功能

**參數與執行流程：**

- self — 參數WaitTargetObject；治癒是Cast的唯一論點。 3000 - 在這個例子中瞄準三秒，並不能保證治療完成。最後刪除剩餘的回應並失敗。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選定盟友的完整功能 - 場景類

**參數與執行流程：**

- spellName，目標，cleanupDelayMs - 函數CastAtObject的參數，而非重載UO.Cast。在內部，Cast 僅接受 spellName。 ASC 將字串ID 轉換為數字； 4000 — 佇列清除延遲。 true 表示接受請求，而不是治療成功。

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
