[Українська](API-UO-GetWeaponAbilities) · [Русский](RU-API-UO-GetWeaponAbilities) · [English](EN-API-UO-GetWeaponAbilities) · [Deutsch](DE-API-UO-GetWeaponAbilities) · [Français](FR-API-UO-GetWeaponAbilities) · [Italiano](IT-API-UO-GetWeaponAbilities) · [Español](ES-API-UO-GetWeaponAbilities) · [繁體中文](ZH-TW-API-UO-GetWeaponAbilities) · [日本語](JA-API-UO-GetWeaponAbilities) · [한국어](KO-API-UO-GetWeaponAbilities)

# UO.GetWeaponAbilities

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。

## 參數

沒有參數。

## 傳回值

當前武器的積極intID能力數組。高位標誌0x80被移除；零值被排除。沒有 Player - 空數組。

## 行為

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。返回可用的 ID，而不是活動模式的事實，也不是名稱。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。返回可用的 ID，而不是活動模式的事實，也不是名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
