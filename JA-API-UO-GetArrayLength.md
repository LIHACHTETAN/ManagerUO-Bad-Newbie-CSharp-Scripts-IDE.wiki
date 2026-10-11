[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

限られた反復と安全なインデックス読み取りのために、直接の配列セルをカウントします。

## 引数

## 戻り値

int >= 0。空の配列と別の種類の値は 0 を返します。結果だけでは型をチェックできません。これは数量であり、bool や最後の指数ではありません。

## 動作

- ローカル チェック: サーバーにリクエストを送信せず、項目を移動したり、配列を変更したりしません。例には、ライブ インベントリではなくトレーニング データが含まれています。
- 値のタイプをチェックし、走査または合計を行わずに Array.Length を読み取ります。変数値(2)を宣言すると、空のセルを含む 3 つのセル (インデックス 0..2) が作成されます。
- ネストされた要素は再帰的にカウントされません。文字列の場合は Len があり、リスト/辞書の場合は Count があります。 UO.GetArrayLength は、同じローカル チェックの互換性のある名前です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。限定されたリストから数量を追加 - 直接スクリプト

**引数と実行の流れ：**

- 変数 amount(2) ​​を宣言すると、3 つのエントリが作成されます。ループはインデックス 0..2 を反復し、150 を返します。量は、ArrayLength ではなく、サイクルによって追加されます。
- ローカル チェック: サーバーにリクエストを送信せず、項目を移動したり、配列を変更したりしません。例には、ライブ インベントリではなくトレーニング データが含まれています。

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2。ポイントと座標フィールドを個別にカウントする - スクリプト関数

**引数と実行の流れ：**

- ルートには 2 つの配列ポイントがあり、それぞれに 3 つの座標セルがあります。結果は 6 ではなく、2|3 になります。キャラクターは動きません。
- ローカル チェック: サーバーにリクエストを送信せず、項目を移動したり、配列を変更したりしません。例には、ライブ インベントリではなくトレーニング データが含まれています。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3。最初のインデックスの確認 - スクリプト クラス

**引数と実行の流れ：**

- この行は 0 を与えます。 Main はインデックスにアクセスする前にルートを返しません。このチェックは空の配列にも適していますが、これらのケースは区別されません。
- ローカル チェック: サーバーにリクエストを送信せず、項目を移動したり、配列を変更したりしません。例には、ライブ インベントリではなくトレーニング データが含まれています。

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
