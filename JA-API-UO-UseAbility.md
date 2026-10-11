[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.UseAbility(object? arg0);
```

現在の武器で利用可能な能力をリクエストします。

## 引数

- `abilityName` — 能力名または int ID 1..AbilityData.Abilities.Length。名前は正規化されます。文字/数字のみが大文字で保存され、比較されます。数字テキストはIDを意味します。
- `abilityId` — 能力名または int ID 1..AbilityData.Abilities.Length。名前は正規化されます。文字/数字のみが大文字で保存され、比較されます。数字テキストはIDを意味します。

## 戻り値

数値フラグ int: 1 - ID は現在のプレーヤーの主/副能力と一致し、対応する GameActions が呼び出されます。 0 - プレイヤーなし、不明 ID/名前または能力は現在の武器に属していません。

## 動作

- 文字列形式では ResolveAbility が使用されます。数値を直ちにブリッジします。UseAbility。ブリッジは 2 つの現在の能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を呼び出します。
- これはローカルリクエストの受け入れであり、サーバーによるヒット、マナ消費、またはアクティベーションの確認ではありません。使用可能な ID は GetWeaponAbilities と読み取られ、アクティブ名は GetActiveAbility です。
- GameActions は、能力選択ビット 0x80 を切り替えます。すでに選択されている能力は ID 0 を送信し、選択を解除します。それ以外の場合、両方の選択ビットがクリアされ、選択された ID が送信され、そのビットがローカルに設定されます。したがって、再度呼び出すと機能がオフになる可能性があります。ローカルの変更は、成功したヒットやサーバーの確認を意味するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の武器で利用可能な能力をリクエストします。

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 文字列形式では ResolveAbility が使用されます。数値を直ちにブリッジします。UseAbility。ブリッジは 2 つの現在の能力から 0x80 をマスクし、ID と一致させてから、UsePrimaryAbility または UseSecondaryAbility を呼び出します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これはローカルリクエストの受け入れであり、サーバーによるヒット、マナ消費、またはアクティベーションの確認ではありません。使用可能な ID は GetWeaponAbilities と読み取られ、アクティブ名は GetActiveAbility です。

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
