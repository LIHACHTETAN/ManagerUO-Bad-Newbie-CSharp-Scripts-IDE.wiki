[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

HTTP/HTTPS にデータをロードします。サービスからの設定の読み取りまたはファイルの受信に適しています。ゲーム接続を管理したり、ダウンロードしたコードを実行したりしません。

## 引数

- `URL` - 必須 string: 完全なアドレス http:// または https://. example.com をサービスのアドレスに置き換えます。このリクエストにはゲームとゲームサーバーは必要ありません。ゲーム プロキシ プロファイルではなく、プロセスの通常のネットワーク接続が使用されます。
- `LStream` はオプションの標準です。NET System.IO.Stream、書き込み可能: たとえば、new System.IO.MemoryStream() または System.IO.File.Create(path)。これを使用しない場合、または 0/null を使用すると、テキストは HTTP_Body() となります。スレッドは元のバイトを受け取ります。シーク可能なストリームの場合、前のコンテンツはゼロにリセットされ、書き込みの前後の位置は 0 になります。シーク不可能なスレッドは、現在位置への書き込みを受け取ります。 File.Create 経由で FileStream を作成すると、ファイルはすぐに無効になります。親ディレクトリが存在する必要があります。不適切な引数または読み取り専用ストリームは、リクエストの前に拒否されます。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。結果をbool、ID、またはバイト数として使用することはできません。通常のリクエスト後のテキストは HTTP_Body() によって読み取られ、送信されたストリームからバイナリ データが読み取られます。

## 動作

- 最後の応答は、スクリプトの現在のランタイムにのみ保存されます。このランタイムの次の GET/POST がこれを置き換えます。同時に実行されている他のスクリプトでは変更されません。回答はプロフィールに保存されません。次のリクエスト以降に必要な場合は、ボディとヘッダーを事前に変数にコピーしてください。
- GET/POST 実行中のスクリプト スレッドでの応答を待ちます。本文のリクエストと読み取りにかかる合計時間は 20 秒です。スクリプトを停止すると待機がキャンセルされます。 HTTP_Body/HTTP_Header 何も期待しません。 FileStream が転送された場合でも、ボディ全体がメモリにロードされます。これは、大きなファイルのストリーミング ダウンロードではありません。
- テキストは、応答の文字セットに従って、エンコードが存在しない/不明である - UTF-8 でデコードされます。答え HTTP 4xx/5xx も読み込まれます。ネットワーク エラーまたはタイムアウトが発生すると、クライアントはエラーを書き込み、本文とヘッダーが空になります。 Try/Catch は、予期される応答のチェックに代わるものではありません。スクリプトキャンセルはさらに延長されます。ローカル ファイルの書き込みまたは無効な引数エラーは、Try/Catch によってキャッチできます。
- GET スレッドなしではテキストと見出しが更新されます。 GET はストリームを使用してバイトを書き込み、HTTP_Body をクリアしてヘッダーを保存します。空の応答/ネットワーク エラーでも、ストリームの内容は空のデータに置き換えられます。古いファイルを保存するには、まず MemoryStream にダウンロードしてデータを確認します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。範囲チェック付きのJSON構成の読み取り - 直接スクリプト

**引数と実行の流れ：**

- example.com - デモ アドレス;それをあなたのものと交換してください。 System.Text.Json は応答本文を読み取り、0 から 100 までの整数 minMana のみを受け入れます。空/無効な JSON の場合、デフォルト値 30 が与えられます。

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2。ファイルを保存する前にバイナリバイトをチェック - スクリプト関数

**引数と実行の流れ：**

- 標準の System.IO.MemoryStream が送信されます。応答の元のバイトを受け取ります。 HTTP_Body が空になります。既存の download.bin は、空ではないデータを受信した後にのみ置き換えられます。長さをチェックしても、内容が正しいことは証明されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3。バイナリ応答を FileStream - スクリプト クラスに直接ダウンロードします。

**引数と実行の流れ：**

- System.IO.File.Create はファイルを作成するか、すぐに null にします。 GET は元のバイトを書き込みます。応答が空の場合、ファイルは空のままになります。以前のバージョンを保存するには、まず前のスクリプトと同様に MemoryStream を使用します。を使用するとストリームが閉じられます。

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
