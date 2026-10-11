[Українська](API-UO-Step) · [Русский](RU-API-UO-Step) · [English](EN-API-UO-Step) · [Deutsch](DE-API-UO-Step) · [Français](FR-API-UO-Step) · [Italiano](IT-API-UO-Step) · [Español](ES-API-UO-Step) · [繁體中文](ZH-TW-API-UO-Step) · [日本語](JA-API-UO-Step) · [한국어](KO-API-UO-Step)

# UO.Step

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。

## 引数

- `Direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `Running` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。

## 戻り値

int: 7 — ステップが確認されるか、ターンのみが実行されます。 5 — サーバーがステップを拒否しました。 4 — 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 — クライアントによってステップがブロックされました。 2 — キューがいっぱいです。 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。 true/false ではありません。たとえば、ゼロ以外のコード 5 は失敗を意味します。

## 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループでコマンドを繰り返さないでください。 UO.Wait: モーション キューとサーバーの速度には制限があります。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ステップイースト - ダイレクトスクリプト

**引数と実行の流れ：**

- Direction=2 — E、実行中=false — ステップ。
- 正確なコード 7 がチェックされます。動きを確認するには、前後のX/Yを比較してください。

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。回転と平行移動の区別 - スクリプト関数

**引数と実行の流れ：**

- Direction=0 — N。座標は呼び出しの前後に読み取られます。
- 回転時や故障時に位置が変わらない可能性があるため、別途結果が必要となります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。実行時のサーバー障害の処理 - スクリプト クラス

**引数と実行の流れ：**

- Direction=4 — S, Running=true.
- コード 5 - サーバー障害。 UO.Wait=250 ms はスクリプトの一時停止を指定しますが、次の試行が成功することを保証するものではありません。

## 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
