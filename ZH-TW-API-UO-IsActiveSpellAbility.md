[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

检查服务器是否已报告所选能力/法术的活动状态。在重新激活引導能力之前很有用。它不会打开任何东西，不会施放或选择目标。

## 參數

- `SpellName` - 唯一必要的參數：法術目錄中的英文名稱或整個ID。例如，「Confidence」和402代表同一個武士道咒語。大小寫並不重要；名稱中的底線替換為空格。數軸也被識別。不要傳遞ID角色、type物品或技能編號。

## 傳回值

int: 1 - 伺服器報告此ID的活動狀態； 0 - 現在沒有這樣的活動狀態。在 C# 中檢查數值結果：if (UO.IsActiveSpellAbility(402) != 0) { ... }。這是邏輯符號，而不是上次施法的次數、時間或結果。未知名稱，1…65535之外的ID並且沒有結果狀態也給出0。

## 行為

- 此清單更新伺服器套件0xBF/0x25：啟用新增ID，停用則刪除它。無需圖形視窗和螢幕上的拼字按鈕即可運作。關閉視窗保存狀態；斷開連線會將其清除。答案0並不能證明該角色無法施展該咒語。伺服器應發送此狀態；這並不是對所有增益的通用檢查。對於即時治療/召回，這樣的例子並不能確認施法是否成功。法術的持續時間、剩餘法力、可用性和成功率並不由該命令決定。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。使用 ID 檢查狀態 - 直接腳本

**參數與執行流程：**

- 402 - ID 信心。活動變數包含1或0； true 這裡相當於1。該訊息描述了接收到的狀態，而不是投射嘗試的結果。

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。不重複主動能力-腳本功能

**參數與執行流程：**

- 「信心」－同樣的ID402。 Cast 僅接受名稱。如果沒有active狀態則發送一次請求；它不保證在伺服器上成功。不要在快速循環中運行此程式碼片段；伺服器回應可能會延遲。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。等待有限制的確認 - 腳本類

**參數與執行流程：**

- 拼字 - 姓名或 ID；預期 - true 表示啟用， false 表示停用； timeoutMs — 等待限制（以毫秒為單位）。 Main 等待 500 毫秒，每隔 25 毫秒檢查一次，且不投射任何內容。如果符合則該函數傳回 true，否則傳回 false。這是當地國家的有限期望，並不是其改變原因的證明；如果腳本暫停或負載不足，實際時間可能會增加。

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
