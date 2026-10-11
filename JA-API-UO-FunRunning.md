[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FunRunning(object? arg0);
```

指定された名前で登録されたC#-コールバックが実行されるかどうかを確認します。結果 1 は手動一時停止を有効にします。完了またはキャンセルされたタスクには 0 が与えられます。

## 引数

- `arg0` は、RegisterRoutine によって指定された文字列名です。端の周りの空白は削除されます。登録名の検索では大文字と小文字は区別されません。

## 戻り値

int: 1 - 条件が満たされています。0 - 条件が満たされていません。複数のチェックで必要な場合は、1 つの呼び出しの結果を保存します。

## 動作

- 登録とタスクは同じ実行に属します。別のキャラクター、プロファイル、またはその後の実行には独自のレジストリがあります。
- RegisterRoutine は、`Action`、`Func<Task>`、またはExec への文字列引数の配列を持つデリゲートを受け入れます。登録を削除するとコードは実行されず、名前をそれ以上検索できなくなります。
- メイン スクリプトは、そのヘルパーが必要な間、アクティブなままにしておく必要があります。完了後、タスクはキャンセルされ、登録とサブスクリプションが解放されます。
- FunRunning はマネージャーインデックスではありません。 GetScriptsList と GetScriptState は独立したファイルの起動について説明します。ローカル コールバックは別のインデックスを受け取りません。
- コールバック エラーは、次回のチェック時にメイン スクリプトに渡されます。 WaitAsync、UO.Wait、およびインストルメント化されたC# ループは、一時停止、キャンセル、およびイベント キューの処理をサポートします。

## アップロードされたC#-ファイル

ローカルのデリゲートに加えて、現在のマネージャーは、Child.csx::Main のようなキーを持つ明示的に読み込まれた C# エントリをサポートしています。 SubExists と FunRunning はそのようなキーを受け入れます。 CallSub は Args なしでファイルを実行し、Exec("exec Child.csx::Main 'north Gate' 42") は Args を渡します。スペースを含むキーは、Exec 内で引用符で囲まれます。一意の短い名前は許容されますが、あいまいな名前ではランダムなファイルが選択されません。ローカル登録が優先されます。ファイルの起動は、現在のワールド/マネージャー内で独自のコンテキストと有効期間を取得します。ローカル デリゲートは、それらを登録した実行に属します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。登録されたオブザーバーをオーバーレイなしで実行 - 直接スクリプト

**引数と実行の流れ：**

- まず、RegisterRoutine は名前を C# 関数に関連付けます。 FunRunning は、一時停止を含む、この実行のタスクをチェックします。メイン スクリプトは、ヘルパーが完了するまでアクティブなままです。

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

### 2。完了を待ってバックグラウンド作業の結果を読み取る - スクリプト関数

**引数と実行の流れ：**

- 非同期デリゲートは、`Interlocked` を介して共有カウンターを変更します。 FunRunning=0 の後、結果は `Volatile` を通じて読み取られます。これはローカル コールバックです。個別のインデックス GetScriptsList はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

### 3。登録された非同期ヘルパーのキャンセル - スクリプト クラス

**引数と実行の流れ：**

- Terminate は、現在の実行の登録済みタスクを選択します。 WaitAsync がキャンセル トークンを使用するのを待っています。 `finally` はクリーニングを実行します。キャンセルされたタスクのさらなるゲームアクションは許可されません。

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
