[Українська](API-UO-GetFlying) · [Русский](RU-API-UO-GetFlying) · [English](EN-API-UO-GetFlying) · [Deutsch](DE-API-UO-GetFlying) · [Français](FR-API-UO-GetFlying) · [Italiano](IT-API-UO-GetFlying) · [Español](ES-API-UO-GetFlying) · [繁體中文](ZH-TW-API-UO-GetFlying) · [日本語](JA-API-UO-GetFlying) · [한국어](KO-API-UO-GetFlying)

# UO.GetFlying

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetFlying();
int UO.GetFlying(object? arg0);
```

キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。

## 引数

- `value` - オプションの serial 文字: 数値、16 進文字列、self、lasttarget、または UO.AddObject によって保存された名前。引数がなければ、あなたのキャラクターが使用されます。これは特定の mobile の ID であり、graphic/type ではなく、Z の座標でもありません。不明な名前、欠落/削除された mobile、またはアイテムが 0 を示します。

## 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0 。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsFlying があり、0 にはフラグがないか、mobile がありません。高度Z 自体は飛行を意味しません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- メインのゲーム アプリケーションはガーゴイルの飛行です。ただし、ゲッターは競合をチェックしません。このクライアントでは、プロトコル バージョン 7.0.0.0 以降の mobile から 0x04 ビットを読み取ります。古いプロトコルでは、0 が返されます。屋根の上に立ったり、高いZ、翼のアニメーション、またはガーゴイルレース自体は飛行可能であることの証明にはなりません。
- 状態を変更するための別の UO.ToggleFly() があります。これは、「オン」コマンドではなくスイッチ要求を送信します。すでに飛行している場合は、着陸を要求する再度の呼び出しが行われます。サーバーに障害が発生する可能性があります。プロンプトが表示されたら、少し待ってから Flying をもう一度読んでください。 falseはキャラクター/データが無くても可能ですので、アクションをプレイする前にConnectedを確認してください。
- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。次のスクリプトステップの前にモードをチェック - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧はselfを示します。 true は 1 に等しく、false は 0 に等しい。 UO.Flying() { ... } が許容される場合。この例では何も切り替えません。

```csharp
var active = UO.GetFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。以前に選択した文字を確認する - スクリプト機能

**引数と実行の流れ：**

- ReadState(obj) は serial/alias を受け取り、状態を返します。完全な定義は以下のとおりです。オブジェクトの不在は読み取り前に処理されます。他の人のキャラクターも、クライアントがすでに受信したデータと照合してチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.GetFlying(obj);
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。一度フライトをリクエストして結果を待つ - シナリオクラス

**引数と実行の流れ：**

- この例は、飛行をサポートするサーバー上の Gargoyle の場合です。 EnsureFlight(timeoutMs) ​​は、飛行が観察された場合は 1/true を返し、そうでない場合は 0/false を返します。 2000 — ミリ秒単位の待機制限。 50 ミリ秒ごとにチェックします。すでに飛行している場合、ToggleFly は呼び出されません。最大 1 つのリクエストが送信され、その後、応答ステータスがチェックされます。スクリプトの一時停止/スケジューラの遅延により、リアルタイム時間が増加する可能性があります。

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.GetFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.GetFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.GetFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
