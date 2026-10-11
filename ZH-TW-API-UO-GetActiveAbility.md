[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetActiveAbility();
```

讀取你的角色所啟動的戰鬥能力的名稱。

## 參數

沒有參數。

## 傳回值

string是啟動技能的英文名稱，例如ArmorIgnore。如果沒有啟動任何能力或缺少角色，則為字串「0」。這不是int、0、ID能力，也不是成功擊中的確認。

## 行為

- 讀取目前字元的PrimaryAbility/SecondaryAbility標誌。如果兩者都處於活動狀態，則選擇主要能力。在搜尋名稱之前，活動標誌會從號碼中刪除。
- 資料在本地讀取；吸氣劑本身不會活化該能力，也不消耗法力。攻擊後，伺服器可以解除啟動。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。展現主動能力－直接腳本

**參數與執行流程：**

- 沒有爭論；讀取當前客戶端的字元。
- 如果沒有激活，則列印字串0。

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2。僅在沒有啟動的主要能力時才啟動主要能力 - 腳本功能

**參數與執行流程：**

- 比較是與字串0進行的。 UsePrimaryAbility 單獨呼叫。
- 這是啟動請求，而不是成功攻擊的證明。可用性取決於武器和伺服器規則。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。將名稱轉換為 ID 能力 - 腳本類

**參數與執行流程：**

- GetAbilityID 接收 getter 回傳的名稱。
- ID 能力不是serial 武器或角色。首先，排除缺乏主動能力的情況。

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
