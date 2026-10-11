[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

ゲームサーバーの応答遅延を読み取ります。引数を指定しないと、最後の次元が使用されます。タイムアウトを指定すると、新しい応答が要求されます。

## 引数

- `timeout` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。

## 戻り値

int、ミリ秒。値 >= 0 – 測定値。 0 ms も許容されます。 -1 - 測定なし: 引数のあるフォームの場合、リクエストが完了しなかったか、応答が時間通りに受信されませんでした。これは bool ではありません。 0 を失敗、-1 を成功とみなすことはできません。

## 動作

- GetPing() は何も送信せず、すぐに最後の ServerPing を読み取ります。古い値自体は、接続が現在機能していることを証明するものではありません。これは最後のサーバー エコー測定であり、平滑化/バックアップ TCP インジケーター ping や ICMP Ping (ホスト) ではありません。 GetPing(タイムアウト) は、新しい応答を待ってから、最後のサーバー測定値を読み取ります。
- 待機すると、ゲームのアクションを確認するのではなく、呼び出しスクリプトが遅延します。このコマンドは再接続せず、ネットワーク設定も変更しません。サーバーが echo に応答しない場合があります: 失敗自体は、接続が切断されたことを証明するものではありません。タイミングはフローのスケジューリングにも依存します。すべてのフレームでアクティブなチェックを呼び出さないでください。スクリプトを停止すると待機が中断されます。
- [UO.GetPing](JA-API-UO-GetPing) · [UO.CheckLag](JA-API-UO-CheckLag) · [UO.IsOnline](JA-API-UO-IsOnline)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 GetPing - 1 - 直接スクリプト

**引数と実行の流れ：**

- 新しいネットワーク要求なしでキャッシュを読み取ります。この例では、50 または 200 ミリ秒を選択して、250 ミリ秒のしきい値でスクリプト自体を待機します。未知の次元は個別に処理されます。これらの数値は設定例であり、ユニバーサル サーバーの制限ではありません。

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GetPing — 2 — スクリプト関数

**引数と実行の流れ：**

- 1000 — 新しい応答を待機する最大時間 (ミリ秒)。 -1 で手順は終了します。測定が成功した場合は、非表示が要求されます。エコー応答は、スキルの使用が成功したことを証明するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 GetPing - 3 - シナリオクラス

**引数と実行の流れ：**

- MeanPing(サンプル、timeoutMs) ​​は完全に表示されます: 3 は 500 ミリ秒で試行されます。失敗した測定は平均から除外されます。成功したものがない場合は、-1 が返されます。サンプルは1–10に限定されます。 UO.Wait(100) は、試行間のリクエスト率を減らします。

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
