[Українська](API-UO-GetWeaponAbilities) · [Русский](RU-API-UO-GetWeaponAbilities) · [English](EN-API-UO-GetWeaponAbilities) · [Deutsch](DE-API-UO-GetWeaponAbilities) · [Français](FR-API-UO-GetWeaponAbilities) · [Italiano](IT-API-UO-GetWeaponAbilities) · [Español](ES-API-UO-GetWeaponAbilities) · [繁體中文](ZH-TW-API-UO-GetWeaponAbilities) · [日本語](JA-API-UO-GetWeaponAbilities) · [한국어](KO-API-UO-GetWeaponAbilities)

# UO.GetWeaponAbilities

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。

## 引数

パラメータはありません。

## 戻り値

現在の武器の正の int ID 能力の配列。ハイフラグ 0x80 は削除されます。ゼロ値は除外されます。プレーヤーなし - 空の配列。

## 動作

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で保存します。アクティブなモードの事実や名前ではなく、利用可能な ID を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で保存します。アクティブなモードの事実や名前ではなく、利用可能な ID を返します。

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

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
