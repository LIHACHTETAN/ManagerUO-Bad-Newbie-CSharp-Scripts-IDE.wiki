[Українська](API-UO-EquipLastWeapon) · [Русский](RU-API-UO-EquipLastWeapon) · [English](EN-API-UO-EquipLastWeapon) · [Deutsch](DE-API-UO-EquipLastWeapon) · [Français](FR-API-UO-EquipLastWeapon) · [Italiano](IT-API-UO-EquipLastWeapon) · [Español](ES-API-UO-EquipLastWeapon) · [繁體中文](ZH-TW-API-UO-EquipLastWeapon) · [日本語](JA-API-UO-EquipLastWeapon) · [한국어](KO-API-UO-EquipLastWeapon)

# UO.EquipLastWeapon

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.EquipLastWeapon();
```

最後に保存した右手と左手のアイテムの再装備を要求します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- Bridge には _lastRightHand と _lastLeftHand が格納されます。ゼロ以外の右 serial は Equip(OneHanded) に送信され、ゼロ以外の左 Equip(TwoHanded) ​​が送信されます。空のエントリはスキップされます。これらは 2 つの可能なリクエストであり、サーバーによるアトミックな確認されたリカバリではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。武器を復元 - 直接スクリプト

**引数と実行の流れ：**

- 保存されたブリッジ serial ハンドのみが使用されます。

```csharp
UO.EquipLastWeapon();
```

### 2。接続がある場合 - スクリプト関数

**引数と実行の流れ：**

- 接続テストは、リクエストが送信される前に実行されます。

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

### 3。回復手順 - スクリプトクラス

**引数と実行の流れ：**

- 完全に宣言されたヘルパーにより、ハンドのセットが 1 セット回復されます。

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
