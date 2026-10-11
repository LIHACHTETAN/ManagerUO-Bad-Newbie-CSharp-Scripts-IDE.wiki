[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetActiveAbility();
```

キャラクターの有効化された戦闘能力の名前を読み取ります。

## 引数

パラメータはありません。

## 戻り値

string は起動型能力の英語名です (例: Armor Ignore)。能力がアクティブ化されていない場合、またはキャラクターが欠落している場合は、文字列「0」。これは int 0 や ID の能力ではなく、ヒットの成功を確認するものでもありません。

## 動作

- 現在のキャラクターのPrimaryAbility/SecondaryAbility フラグが読み取られます。両方がアクティブな場合は、主な能力が選択されます。アクティビティ フラグは、名前が検索される前に番号から削除されます。
- データはローカルで読み取られます。ゲッター自体は能力を起動せず、マナを消費しません。攻撃後、サーバーはアクティベーションを削除できます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アクティブな能力を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。現在のクライアントの文字が読み取られます。
- アクティベーションがない場合は、文字列 0 が出力されます。

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2。アクティブなアビリティがない場合にのみプライマリ アビリティをアクティブにする - スクリプト関数

**引数と実行の流れ：**

- 比較は文字列 0 で行われます。 UsePrimaryAbilityは別途呼び出されます。
- これはアクティベーションリクエストであり、ストライクの成功を証明するものではありません。利用可能かどうかは武器とサーバーのルールによって異なります。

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

### 3。名前を ID 能力に変換 - スクリプト クラス

**引数と実行の流れ：**

- GetAbilityID は、ゲッターによって返された名前を受け取ります。
- ID の能力は、serial の武器やキャラクターではありません。まず、アクティブな能力の欠如は除外されます。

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
