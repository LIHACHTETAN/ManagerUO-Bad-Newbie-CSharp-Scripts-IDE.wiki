[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

POST メソッドを使用してテキストを HTTP サービスに送信し、応答テキストを返します。たとえば、スクリプトでルートの停止を報告できます。これは既成の Telegram/Discord コマンドではありません。プロトコル、認証、およびリクエスト形式は個別のサポートが必要です。

## 引数

- `URL` - 必須 string: 完全なアドレス http:// または https://. example.com をサービスのアドレスに置き換えます。このリクエストにはゲームとゲームサーバーは必要ありません。ゲーム プロキシ プロファイルではなく、プロセスの通常のネットワーク接続が使用されます。
- `PostData` — リクエスト本文を持つ必須の string。 Content-Type: text/plain で UTF-8 によって送信されました。 charset=utf-8。フォームの自動エンコードや application/json への切り替えは行われません。 System.Text.Json.JsonSerializer.Serialize はテキストのみを生成します。サンプルサーバーは JSON を text/plain として正確に受け入れる必要があります。これらのコマンドを使用してカスタム ヘッダーを構成することはできません。

## 戻り値

string — 応答テキスト。 HTTP_Body() からもアクセスできます。これはbool ではなく、コード HTTP でもありません。空の文字列はエラーを示しませんが、空でない文字列はサーバー上の操作の成功を示しません。

## 動作

- 最後の応答は、スクリプトの現在のランタイムにのみ保存されます。このランタイムの次の GET/POST がこれを置き換えます。同時に実行されている他のスクリプトでは変更されません。回答はプロフィールに保存されません。次のリクエスト以降に必要な場合は、ボディとヘッダーを事前に変数にコピーしてください。
- GET/POST 実行中のスクリプト スレッドでの応答を待ちます。本文のリクエストと読み取りにかかる合計時間は 20 秒です。スクリプトを停止すると待機がキャンセルされます。 HTTP_Body/HTTP_Header 何も期待しません。 FileStream が転送された場合でも、ボディ全体がメモリにロードされます。これは、大きなファイルのストリーミング ダウンロードではありません。
- テキストは、応答の文字セットに従って、エンコードが存在しない/不明である - UTF-8 でデコードされます。答え HTTP 4xx/5xx も読み込まれます。ネットワーク エラーまたはタイムアウトが発生すると、クライアントはエラーを書き込み、本文とヘッダーが空になります。 Try/Catch は、予期される応答のチェックに代わるものではありません。スクリプトキャンセルはさらに延長されます。ローカル ファイルの書き込みまたは無効な引数エラーは、Try/Catch によってキャッチできます。
- POST は本文とヘッダーを更新し、同じ本文を文字列として返します。応答が空だからといって、POST を自動的に繰り返さないでください。サーバーがすでにアクションを実行している可能性があります。例の承認済み/ステータス チェックはサービスとの合意であり、HTTP 成功の組み込みの兆候ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。サービスの合意された応答を確認する - 直接スクリプト

**引数と実行の流れ：**

- サービスはテキスト「Route stop」を受け入れ、合意に基づいて「accepted」で応答します。 Main はこのテキストのみを含む true を返します。これはサービスのプロトコルのチェックであり、HTTP コードのチェックではありません。
- example.com のアドレスは例示的なものであり、そのようなサービスを提供するものではありません。それらを自分のものに置き換えてください。この例を実行すると、実際の HTTP クエリが作成されます。この例では、ゲーム アクションは実行されません。

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2。シリアル化された JSON を送信し、JSON 応答を解析する - スクリプト関数

**引数と実行の流れ：**

- System.Text.Json.JsonSerializer は辞書文字列をエスケープします。ステータス値はJSONを確認した後に読み取られます。デモのアドレスを実際のアドレスに置き換えます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3。次のリクエストまで応答を保存 - スクリプト クラス

**引数と実行の流れ：**

- firstReply と firstHeaders には答え POST が格納されます。後続の GET は内部バッファを置き換えますが、ローカル変数にはまだ最初の応答が含まれています。
- example.com のアドレスは例示的なものであり、そのようなサービスを提供するものではありません。それらを自分のものに置き換えてください。この例を実行すると、実際の HTTP クエリが作成されます。この例では、ゲーム アクションは実行されません。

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
