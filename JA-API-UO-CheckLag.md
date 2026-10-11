[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。

## 引数

- `timeout` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `timeoutMS` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `retries` - 再試行 - 追加の繰り返し数ではなく、試行の合計数。 int に変換され、以下から 1 に制限されます。たとえば、(250、3) - 250 ミリ秒で最大 3 回の試行。応答が成功すると、チェックが早期に完了します。

## 戻り値

数値フラグ int: 1 (条件が満たされた) - 新しい応答を受信しました。 0 (条件が満たされていない) - リクエストは不可能か、制限時間が経過しています。単一パラメータ登録 object?実際にはこれ int を返します。これは ping 値や試行回数ではありません。

## 動作

- CheckLag() は 1 回試行し、最大 10000 ミリ秒待機します。 CheckLag(timeoutMS) - 指定された期待値での 1 回の試行。 CheckLag(タイムアウト、再試行) は、成功するか試行の合計回数がなくなるまでチェックを繰り返します。
- 待機すると、ゲームのアクションを確認するのではなく、呼び出しスクリプトが遅延します。このコマンドは再接続せず、ネットワーク設定も変更しません。サーバーが echo に応答しない場合があります: 失敗自体は、接続が切断されたことを証明するものではありません。タイミングはフローのスケジューリングにも依存します。すべてのフレームでアクティブなチェックを呼び出さないでください。スクリプトを停止すると待機が中断されます。
- [UO.GetPing](JA-API-UO-GetPing) · [UO.CheckLag](JA-API-UO-CheckLag) · [UO.IsOnline](JA-API-UO-IsOnline)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 CheckLag - 1 - 直接スクリプト

**引数と実行の流れ：**

- パラメーターのないフォームは、最大 10 秒まで待機することができます。 true は新鮮なエコー応答を意味します。非表示は別のコマンドによって呼び出され、ゲームの仕組みによってオーバーライドできます。

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 CheckLag — 2 — スクリプト関数

**引数と実行の流れ：**

- 250 — 1 回の試行を待機中、3 — 試行の合計数。成功した場合、それ以上の試行は行われません。 0 ではスクリプトは続行されません。これは、250 ミリ秒の ping 測定や追加の 3 回の繰り返しではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 CheckLag - 3 - シナリオクラス

**引数と実行の流れ：**

- CanContinue(timeoutMs, 試行) は最初に UO.IsOnline をチェックし、次に最新の答えをチェックします。 false と 0 は、この述語と同等です。 500 ミリ秒と 2 試行は個別に指定されます。この機能は自動再接続をトリガーしません。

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
