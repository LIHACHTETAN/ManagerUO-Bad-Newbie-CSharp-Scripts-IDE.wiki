[Українська](API-UO-GetBuffBarInfo) · [Русский](RU-API-UO-GetBuffBarInfo) · [English](EN-API-UO-GetBuffBarInfo) · [Deutsch](DE-API-UO-GetBuffBarInfo) · [Français](FR-API-UO-GetBuffBarInfo) · [Italiano](IT-API-UO-GetBuffBarInfo) · [Español](ES-API-UO-GetBuffBarInfo) · [繁體中文](ZH-TW-API-UO-GetBuffBarInfo) · [日本語](JA-API-UO-GetBuffBarInfo) · [한국어](KO-API-UO-GetBuffBarInfo)

# UO.GetBuffBarInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetBuffBarInfo();
```

現在のキャラクターのバフアイコンのスナップショットを返します。

## 引数

パラメータはありません。

## 戻り値

type|graphic|remainingMilliseconds|text 形式の文字列の配列。 remainingMilliseconds=-1 (Timer=uint.MaxValue); else max(0,Timer-Time.Ticks)。文字/アイコンなし - 空の配列。

## 動作

- データは、サーバーにリクエストせずに、Player.BuffIcons.Values から取得されます。値 remainingMilliseconds はクライアント タイマーを参照しており、古い可能性があります。 -1 はエラーではなく、無期限のタイマーを示します。テキストには | を含めることができます。したがって、正確に 4 つの単純な単語が含まれることは期待されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。バフバーのスナップショットを表示 - 直接スクリプト

**引数と実行の流れ：**

- 各行には、type、graphic、タイマーの残り、テキストが含まれます。

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。既知のバフの数 - スクリプト関数

**引数と実行の流れ：**

- サイズは現在のクライアント アイコンを反映しています。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。休憩後のフレッシュショット - スクリプトクラス

**引数と実行の流れ：**

- 新しい呼び出しは現在のセットを再読み込みします。古いアレイはスナップショットのままです。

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
