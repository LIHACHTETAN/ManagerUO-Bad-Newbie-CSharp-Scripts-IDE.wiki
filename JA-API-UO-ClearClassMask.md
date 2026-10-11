[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

現在のスクリプト ランタイムの 1 つのカスタム機器ルールまたはすべてのルールを削除します。セットを再構成する前、または一時的な優先順位を無効にする前に役立ちます。

## 引数

- `name` — SetClassMask に渡されるオプションの名前。大文字と小文字は重要ではありません。引数を指定しないと、このランタイムのすべてのルールが削除されます。これは優先文字列ではありません。「mage|tank」はここでは許可されません。一度に 1 つずつ削除するか、引数なしで呼び出します。

## 戻り値

int — 削除されたルールの数。名前 1 は削除を意味し、0 - そのようなルールはありませんでした。引数がない場合、ブール型フラグではなく、0..N が返されます。したがって、全体的な結果を true ではなく > 0 と比較してください。

## 動作

- すでに送信された攻撃はキャンセルされず、スクリプトも停止されません。キャラクターの装備は変更されません。
- 削除されると、名前は次の AttackNearest には不明のままになります。 classMask からも削除するか、再度登録してください。不明な名前はすべての選択をブロックします。
- 他の人のランタイムとルールは影響を受けません。クラスを使用しない通常の検索の場合は、空の必須服装セットではなく、classMask=-1 を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。一時クラスを削除し、残りの 1 つである直接スクリプトを使用します。

**引数と実行の流れ：**

- 除去しても武器が切り替わったり、戦闘が終了したりすることはありません。さらなる分類を変更するだけです。

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。別のタスクのすべてのルールを再作成する - スクリプト関数

**引数と実行の流れ：**

- 削除されました — 削除されたルールの数。新しいセットは、クライアントを再起動せずに、同じランタイムで作成されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ルールをリセットし、通常の即時ターゲット - シナリオ クラスに移動します。

**引数と実行の流れ：**

- リモート名を渡さないでください。結果は 0 になります。 -1 は衣服のみを無効にします。他のフィルターは引き続き機能します。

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
