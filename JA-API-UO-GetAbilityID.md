[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetAbilityID(object? arg0);
```

ID クライアントディレクトリ内の武器能力名または数値文字列を解決します。

## 引数

- `abilityName` - string: 名前 AbilityData、列挙型の能力名、または 10 進数の ID。名前を比較する場合、スペース/句読点は削除され、大文字と小文字は区別されません。

## 戻り値

int 1..AbilityData.Abilities.Length - 既知の能力。 0 は、不明な名前、空の正規化された文字列、またはディレクトリ外の数値 ID です。

## 動作

- ResolveClassicUOAbilityId は最初に 10 進数の int を解析し、次に正規化されたディレクトリ名と enum 名を比較します。このコマンドは、能力を有効にしたり、現在の武器との互換性を確認したりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。名前解決 - 直接スクリプト

**引数と実行の流れ：**

- 数字はカタログのIDを表しており、能力の使用を表すものではありません。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2。数値文字列 - スクリプト関数

**引数と実行の流れ：**

- ライン 1 は、リゾルバの数値パスを通過します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3。不明な名前 - スクリプト クラス

**引数と実行の流れ：**

- 名前が欠落している場合は、0 が返されます。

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
