[Українська](API-UO-DisconnectedTime) · [Русский](RU-API-UO-DisconnectedTime) · [English](EN-API-UO-DisconnectedTime) · [Deutsch](DE-API-UO-DisconnectedTime) · [Français](FR-API-UO-DisconnectedTime) · [Italiano](IT-API-UO-DisconnectedTime) · [Español](ES-API-UO-DisconnectedTime) · [繁體中文](ZH-TW-API-UO-DisconnectedTime) · [日本語](JA-API-UO-DisconnectedTime) · [한국어](KO-API-UO-DisconnectedTime)

# UO.DisconnectedTime

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DisconnectedTime();
```

最後にゲーム接続が失われたときのカレンダー スタンプを返します。これは切断を診断し、接続が完了するまでの時間を見積もるために必要であり、ログイン試行回数を決定するために必要ではありません。

## 引数

パラメータはありません。

## 戻り値

double: 1899-12-30 の日数 (小数部分を含む)。休憩後 - クライアントが停止に気づいた時間。最初のブレークの前は、セッション所有者が作成された時刻です。これはオフライン フラグやミリ秒ではありません。

## 動作

- 引数はありません。履歴は同じセッション所有者のスクリプトに共通です。遅い開始、一時停止、および終了 IDE ではマークは変わりません。新しいセッションプロセスにより、新しいストーリーが始まります。すべての接続のログではありません。
- キャラクターがワールドに表示されずにログイン試行が失敗した場合は、ログイン成功とみなされません。オフライン チェックを繰り返してもシャットダウン時間は変わりません。現在の状態には、ゼロ以外の日付ではなく UO.Connected() を使用します。
- クロックはコンピュータのローカル クロックから取得されます。差に 86400 を掛けるとカレンダーの秒が得られます。クロック/タイムゾーンを変更すると、結果が歪む可能性があります。タイムアウトの場合は、単調な Timer() を使用します。個々の呼び出しはアトミックなスナップショットを形成しません。同じマークは一意の ID 接続ではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1。完了した接続の継続時間を見積もる - 直接スクリプト

**引数と実行の流れ：**

- CompletedConnectionSeconds() は、完了した接続がない場合、または読み取り間で入力が変化した場合は秒を返すか、または -1 を返します。 86400 — 1 日の秒数。最後の入力/ブレーク ペアのみが再計算されます。この関数は、すべてのセッションの履歴を要約するわけではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。オフラインで少し待機した後のログイン要求 - スクリプト関数

**引数と実行の流れ：**

- 自動一時停止が有効になっている場合、このコントローラーはすぐに終了します。オフラインで作業するには、事前にオフにする必要があります。 UO.Wait(1000) オフライン後、前のブレークマークが再度チェックされます。 Connect は成功を保証するものではなく、自動再接続設定を置き換えるものでもありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。チェック間の休憩に注目してください - スクリプト クラス

**引数と実行の流れ：**

- previousLossと比較すると、すでに再突入が起こった後でもブレイクしていることがわかります。スクリプト実行中の30 秒制限監視、WaitAsync(250) はチェック間でスレッドを解放します。複数の割り込みを 1 つの通知にまとめることができます。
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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](JA-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
