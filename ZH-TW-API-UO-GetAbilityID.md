[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetAbilityID(object? arg0);
```

解析ID客戶端目錄中的武器能力名稱或數字字串。

## 參數

- `abilityName` - string：名稱AbilityData，枚舉能力名稱，或十進位ID。比較名稱時會刪除空格/標點符號，且不區分大小寫。

## 傳回值

int 1..AbilityData.Abilities.Length - 已知能力； 0 是未知名稱、空規範化字串或目錄外的數字 ID。

## 行為

- ResolveClassicUOAbilityId 先解析十進位 int，然後比較規範化的目錄和枚舉名稱。該命令不會啟動該能力或檢查與當前武器的兼容性。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。解析名稱 - 直接腳本

**參數與執行流程：**

- 數字代表的是目錄的ID，而不是能力的使用。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2。數字字串 - 腳本函數

**參數與執行流程：**

- 線 1 穿過解析器的數位路徑。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3。未知名称 - 脚本类

**參數與執行流程：**

- 缺少名稱會回傳 0。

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
