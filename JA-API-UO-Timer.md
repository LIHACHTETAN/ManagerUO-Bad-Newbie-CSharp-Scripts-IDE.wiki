[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Timer();
```

現在のランタイムの実行時間を 10 分の 1 秒単位で読み取ります。独自の遅延やアクションマークに適しています。

## 引数

パラメータはありません。

## 戻り値

int 0..2147483647;単位は100ミリ秒です。 399 ms で 3 が返されます。これは時計の読み取り値であり、true/false や充電残量ではありません。

## 動作

- パラメータや引数を含むフォームはありません。空の括弧は時間を読み取るだけです。呼び出しは待機したり、タイマーを開始したり、ゲームにパケットを送信したりしません。
- オリジンはこのランタイム インスタンスに属します。新しい実行中のプロシージャは新しいクロックを受け取る場合があります。異なる実行の値を比較したり、絶対日付として保存したりすることはできません。 UO.Wait とスクリプトの一時停止中、リアルタイムは進み続けます。
- 10 の位の小数部は切り捨てられます。約 2485.5 日後、数値は 2147483647 に達し、オーバーフローすることなくそこに留まります。
- これはあなたの遅延であり、スキル/呪文のサーバーのクールダウンや成功の確認ではありません。このコマンドでは、移動、呪文、またはスクリプトに関するサーバー制限を回避することはできません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。操作の所要時間を測定する - 直接スクリプト

**引数と実行の流れ：**

- WaitAsync(250) は 250 ミリ秒をリクエストします。実際の遅延はさらに長くなる可能性があります。 2 つのマークの差を10.0 で割って秒を求めます。指示ステップ UO.Timer ～ 100 ms。

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2。すでに要求された十字線の待機を 3 秒に制限する - スクリプト関数

**引数と実行の流れ：**

- 限界30は、この関数の単位で与えられます。 UO.Wait(50) はチェック間の実行を解放します。 UO.Targeting は光景の存在を読み取ります。たとえば、キャストもターゲットも行いません。視界が現れない場合、サイクルは終了します。
- カウンタがリミット int で停止している場合でも、上限を追加チェックすると待機が終了します。スコープのステータスは繰り返し読み取られるため、読み取りごとに変化する場合があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。カスタムリトライ間隔関数 - スクリプトクラス

**引数と実行の流れ：**

- IntervalPassed(started,current,interval) は Main で完全に定義されています。 Interval=5 — このクロックの単位で 0.5 秒。負の間隔、反転、および上限の int は false を与えます。間隔を正確に達成すると、true が得られます。
- これはあなたの遅延であり、スキル/呪文のサーバーのクールダウンや成功の確認ではありません。このコマンドでは、移動、呪文、またはスクリプトに関するサーバー制限を回避することはできません。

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
