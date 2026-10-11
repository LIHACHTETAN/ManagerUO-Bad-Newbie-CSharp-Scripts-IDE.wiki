[Українська](API-UO-EquipLastWeapon) · [Русский](RU-API-UO-EquipLastWeapon) · [English](EN-API-UO-EquipLastWeapon) · [Deutsch](DE-API-UO-EquipLastWeapon) · [Français](FR-API-UO-EquipLastWeapon) · [Italiano](IT-API-UO-EquipLastWeapon) · [Español](ES-API-UO-EquipLastWeapon) · [繁體中文](ZH-TW-API-UO-EquipLastWeapon) · [日本語](JA-API-UO-EquipLastWeapon) · [한국어](KO-API-UO-EquipLastWeapon)

# UO.EquipLastWeapon

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.EquipLastWeapon();
```

請求重新裝備上次保存的右手和左手物品。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。

## 行為

- 橋存儲 _lastRightHand 和 _lastLeftHand。傳輸非零右serialEquip(OneHanded)，非零左Equip(TwoHanded)。空條目將被跳過。這是兩個可能的請求，而不是伺服器確認的原子恢復。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。恢復武器-直接腳本

**參數與執行流程：**

- 僅使用保存的橋serial手。

```csharp
UO.EquipLastWeapon();
```

### 2。如果有連接-腳本函數

**參數與執行流程：**

- 連線測試在發送請求之前執行。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。恢復過程 - 腳本類

**參數與執行流程：**

- 完全宣布的幫助者可以使一隻手恢復。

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```
