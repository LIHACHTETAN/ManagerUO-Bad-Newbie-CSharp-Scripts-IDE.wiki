[Українська](API-UO-ToggleFly) · [Русский](RU-API-UO-ToggleFly) · [English](EN-API-UO-ToggleFly) · [Deutsch](DE-API-UO-ToggleFly) · [Français](FR-API-UO-ToggleFly) · [Italiano](IT-API-UO-ToggleFly) · [Español](ES-API-UO-ToggleFly) · [繁體中文](ZH-TW-API-UO-ToggleFly) · [日本語](JA-API-UO-ToggleFly) · [한국어](KO-API-UO-ToggleFly)

# UO.ToggleFly

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ToggleFly();
```

自分のガーゴイルの飛行を地上から飛行、飛行から地上に切り替えるよう要求します。これはアクションであり、UO.Flying() はステータスを確認するだけです。このコマンドは、特定のモードを必要とするルートの前に役立ちます。

## 引数

パラメータはありません。

## 戻り値

void - 値なし。これはtrue/false やサーバーの確認ではありません。サーバー応答を処理した後、UO.Flying() を通じて実際の結果を確認してください。

## 動作

- 唯一の形式は ID、座標およびパラメータ true/false を含まない UO.ToggleFly() です。あなたのキャラクターに関連します。別のmobileのフライトは変更できません。
- サブコマンド 0x0032 を使用してリクエスト 0xBF を送信します。呼び出し自体は、競合、プロトコル バージョン、サーバーのアクセス許可、または現在のモードをチェックしません。フライト対応サーバー上の独自のガーゴイル用にそれを選択してください。
- サーバーに障害が発生する可能性があり、ステータスの更新は後で行われます。待機ループ内で ToggleFly を呼び出さないでください。再度呼び出すと、前の切り替えがキャンセルされる可能性があります。リクエストを 1 つ送信し、タイムアウトになるまで Flying を読み取ります。
- 高度Zと飛行標識は別データです。 UO.Flying() は、int 1/true または 0/false を返します。キャラ無しや旧プロトコルの場合はfalseも可能です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。必要に応じてフライトを有効にし、結果を確認します - 直接スクリプト

**引数と実行の流れ：**

- この例は、飛行をサポートするサーバー上の Gargoyle の場合です。 EnsureFlight(timeoutMs) ​​は、飛行が観察された場合は 1/true を返し、そうでない場合は 0/false を返します。 2000 — ミリ秒単位の待機制限。 50 ミリ秒ごとにチェックします。すでに飛行している場合、ToggleFly は呼び出されません。最大 1 つのリクエストが送信され、その後、応答ステータスがチェックされます。スクリプトの一時停止/スケジューラの遅延により、リアルタイム時間が増加する可能性があります。

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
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
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。飛行中のみ搭乗リクエスト - スクリプト機能

**引数と実行の流れ：**

- 40 は 50 ミリ秒間待機しますが、リクエストは 1 つだけです。 Connected チェックにより、切断が正常な着陸として受け入れられなくなります。スクリプトを一時停止すると、実際の時間が長くなる可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ホットキーの手動切り替えコマンド - スクリプト クラス

**引数と実行の流れ：**

- 1 つの切り替え要求に対して Main をキーに割り当てます。これは EnsureFlight ではありません: 飛行中にもう一度押すと着陸が要求されます。キーの繰り返しまたは 2 つの並列スクリプトで複数のリクエストを送信できます。ここにはリミッターは設置されていません。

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
