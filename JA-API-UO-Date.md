[Українська](API-UO-Date) · [Русский](RU-API-UO-Date) · [English](EN-API-UO-Date) · [Deutsch](DE-API-UO-Date) · [Français](FR-API-UO-Date) · [Italiano](IT-API-UO-Date) · [Español](ES-API-UO-Date) · [繁體中文](ZH-TW-API-UO-Date) · [日本語](JA-API-UO-Date) · [한국어](KO-API-UO-Date)

# UO.Date

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Date();
```

コンピューターのローカルカレンダーの日付をYYMMDDという数値で読み取ります。毎日の一連のアクティビティに名前を付けたり、日付の変更を検出したりするのに役立ちます。

## 引数

パラメータはありません。

## 戻り値

int YYMMDD: 2026-09-30 -> 260930。区切り文字や先頭のゼロは保存されません。これは期間でも、Unix 時間でも、true/false でもありません。

## 動作

- パラメータや引数を含むフォームはありません。空の括弧は時間を読み取るだけです。呼び出しは待機したり、タイマーを開始したり、ゲームにパケットを送信したりしません。
- RealTimeSource.Now は DateTime.Now と読み取られます。UTC、シャード時間、ゲーム クロックではなく、コンピューターのローカル日付/時間です。タイムゾーン、夏時間、手動による時計の変更は結果に影響します。通話ごとに異なる瞬間が捉えられます。
- 西暦の下 2 桁のみが保持されます。2000-01-01 と 2100-01-01 は両方とも 101 となります。世紀が違っても例外ではありません。個々のコール Date と Time は、真夜中の反対側に着信する場合があります。
- 遅延を計算するためにカレンダー コードを減算しないでください。 Timer() と 1 回の実行の 2 つのマークを使用します。カレンダーの時計が戻る可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。毎日のリソース収集シリーズに名前を付けます - 直接スクリプト

**引数と実行の流れ：**

- パラメータを指定しない呼び出しの結果は一度保存されます。 sessionLabel は、harvest-260930 のような文字列です。 Print は名前のみを表示します。ファイルは作成されず、リソースの収集は開始されません。

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

### 2。現地の日が変わるとシリーズを終了 - スクリプト機能

**引数と実行の流れ：**

- originalDate には元の日付が保存されます。 Timer は観測を 60 秒に制限し、UO.Wait(1000) は 1 秒に約 1 回チェックします。日付変更でメイン終了。この例では、午前 0 時を無期限に待機することはなく、サーバー上で日付が変わったことも主張しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。年、月、日の選択 - スクリプト クラス

**引数と実行の流れ：**

- MonthPart(スタンプ)は小数点以下切り捨て、MOD100は月を抽出した全体が表示されます。日 - 下 2 桁。 shortYear — 未完了の年。 260930 の場合、26、9、30 が得られます。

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```
