[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ConnectedTime();
```

キャラクターがワールドに最後に成功したときのカレンダー スタンプを返します。同じタスクを続行する前に待機中または一時停止中に接続が変更されたかどうかを理解するのに役立ちます。

## 引数

パラメータはありません。

## 戻り値

double: 1899-12-30 の日数、小数部 - 時刻 (OLE 自動化日)。 0 は、このセッション所有者がまだワールドに入っていないことを意味します。切断後は、最後の入力マークが保持されます。 bool や秒単位の継続時間ではありません。

## 動作

- 引数はありません。履歴は同じセッション所有者のスクリプトに共通です。遅い開始、一時停止、および終了 IDE ではマークは変わりません。新しいセッションプロセスにより、新しいストーリーが始まります。すべての接続のログではありません。
- キャラクターがワールドに表示されずにログイン試行が失敗した場合は、ログイン成功とみなされません。オフライン チェックを繰り返してもシャットダウン時間は変わりません。現在の状態には、ゼロ以外の日付ではなく UO.Connected() を使用します。
- クロックはコンピュータのローカル クロックから取得されます。差に 86400 を掛けるとカレンダーの秒が得られます。クロック/タイムゾーンを変更すると、結果が歪む可能性があります。タイムアウトの場合は、単調な Timer() を使用します。個々の呼び出しはアトミックなスナップショットを形成しません。同じマークは一意の ID 接続ではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最初の入力を要求します - 直接スクリプト

**引数と実行の流れ：**

- 0 は、この特定のプロセスに入力がないかどうかをチェックします。 Connect は保存されたプロファイルを使用し、ログインのみを要求します。この例では、すでに終了した接続を意図的に復元しません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。新規ログイン後に予想されるターゲットをリセット - スクリプト関数

**引数と実行の流れ：**

- 30.0 — 数秒で予算を監視 Timer; 250 — 間隔UO.Wait (ミリ秒)。エントリマークを変更した後、CancelWaitTarget は前の遅延ターゲットをクリアします。新しい入力がない場合、ループはこのアクションなしで終了します。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。続行する前に接続をテストする - スクリプト クラス

**引数と実行の流れ：**

- SameConnection(ログイン)はboolを返します。マークを保存し、500 ミリ秒待ってから、接続がない場合や入力が変化した場合は続行を禁止します。これは再テストであり、将来のサーバーの可用性を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
