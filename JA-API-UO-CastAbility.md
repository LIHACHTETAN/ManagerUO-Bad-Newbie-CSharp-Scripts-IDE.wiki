[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.CastAbility(object? arg0);
```

UseAbility を介して、現在の武器の現在選択されている能力を切り替えます。すでに選択されている能力を再度呼び出すと、その選択が解除されます。

## 引数

- `abilityName` — ResolveClassicUOAbilityId によって解決される能力名または番号文字列。未知の値は 0 を与えます。
- `abilityId` - 1 からディレクトリ長 AbilityData までの int。能力は現在のキャラクターのプライマリまたはセカンダリと一致する必要があります。

## 戻り値

int 1 — クライアントは現在のプライマリ/セカンダリ能力を呼び出しました。 0 - キャラクターなし、不明 ID、または能力が現在の武器と一致しません。

## 動作

- 1 は、サーバーによるリソースのヒットまたはライトオフの成功ではなく、クライアント要求の受け入れを記述します。現在のプライマリ/セカンダリ能力ではないIDは、ディレクトリ内にある場合でも0を返します。
- GameActions.UsePrimaryAbility/UseSecondaryAbility 0x80 ビットを確認します。ビットがオフの場合、他のオプションの選択を解除し、選択した能力を送信します。すでに有効になっている場合は、ID 0 を送信して無効にします。次にビットが切り替わります。 1 を返すと、シャットダウンを含む、このクライアント ブランチへの呼び出しが確認されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アビリティ名の解決 - 直接スクリプト

**引数と実行の流れ：**

- カタログ内の入手可能性は、武器のマッチングとは別のものです。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。名前で呼び出す - スクリプト関数

**引数と実行の流れ：**

- 名前は ID に解決され、現在の武器と照合されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3。無効な ID - スクリプト クラス

**引数と実行の流れ：**

- ゼロはディレクトリの外にあり、アクティブ化せずに 0 を返します。

## 呪文 / 呪文

[呪文/呪文](JA-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
