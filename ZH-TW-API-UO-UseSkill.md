[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.UseSkill(object? arg0);
```

要求伺服器按名稱使用該技能。僅有一個參數：skillName。 UO.UseSkill("Hiding")試圖隱藏自己的性格。如果技能需要目標，請透過遊戲瞄準器選擇它，或提前使用單獨的命令WaitTargetObject選擇它。

## 參數

- `skillName` - 必填字串 - 技能的確切英文名稱，例如「隱藏」、「解剖」或「冥想」。大小寫並不重要；空格和底線不會自動修正。技能编号、serial、self、距离、恶名、maxZ、等待不在此转移。 [所有名字](ZH-TW-Skill-Catalog)。

## 傳回值

int: 1/true——客戶端接受了請求；0/false - 未知名稱或本地故障。這不是技能成功、技能成長或隱身的標誌。如需秘密閱讀Hidden()。你可以寫 if UO.UseSkill("Hiding") { ... } 或與 1/true 比較。缺少或額外的參數是呼叫錯誤。

## 行為

- 單一形式：UO.UseSkill(skillName)。沒有第二個或後續參數。搜尋、定位和等待由其他命令執行。
- 隱藏和冥想不需要選擇另一個物件。不要為他們準備WaitTargetObject：剩餘的爆發可能會對下一個外人的視線做出反應。
- 解剖學使用範圍。呼叫 UseSkill("Anatomy") 並用滑鼠選擇角色。要自動回應，先執行WaitTargetObject，然後執行UseSkill：這樣你就不會錯過伺服器的快速回應。
- UseSkill 不會建立或清除目標佇列。如果您已準備好回應，請在失敗/超時時清除它CancelWaitTarget。不要同時運行其他目擊場景。
- 中毒、挑釁和其他多步驟技能需要單獨處理額外的目標/工具。一個預先選擇的物體並不能完成任何技能。
- 字典中的名稱不保證無需工具即可使用。挖礦需要工具；咒語由Cast施展。規則和成功由伺服器決定。
- 接受的請求更新TicksSkill。團隊不期望隱身、效果、技能提升或隊列消耗。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。透過隱藏隱藏 - 直接腳本

**參數與執行流程：**

- 隱藏是唯一的論點。 UO.Wait(1000) 給予反應時間； Hidden 讀取接收到的標誌。從UseSkill返回1並不代表你已經逃脫。

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。解剖與單獨準備的目標 - 腳本功能

**參數與執行流程：**

- 解剖學是唯一參數 UseSkill；mobile 指的是WaitTargetObject。 ASC 將十六進位字串GetSerial 轉換為數字以進行範圍檢查。 1500 — 範例中等待的毫秒數。最後清空剩餘隊列；查看遊戲中的解剖學結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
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
```

### 3。冥想與法力觀察 - 腳本課

**參數與執行流程：**

- 冥想是沒有目的的。 before 儲存之前的法力，2000 是觀察期。法力增長可能還有其他原因；這並不是冥想的證明，也不是固定恢復率的承諾。

## 技能

[技能](ZH-TW-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
