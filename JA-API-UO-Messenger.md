[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.Messenger(object? arg0);
```

テキスト通知と Telegram、Discord、または Viber メッセージの受信用のオブジェクトを作成します。たとえば、スクリプトはリソース収集の終了を通知したり、事前に指定されたユーザーからの停止要求をチェックしたりできます。オブジェクトを作成してもボットにはまだ接続されておらず、何も送信されません。

## 引数

- `provider` - string: 「テレグラム」、「ディスコード」、または「バイバー」;大文字と小文字は重要ではありません。それ以外の値ではエラーが発生します。

## 戻り値

オブジェクトMessenger。これはboolでもIDでもありません。このオブジェクトのID メッセージ、送信者、チャットは常に string: 文字列と比較され、Convert.ToInt32/Convert.ToDouble によって変換されません。

## 動作

- `Provider() → string`; `Connected() → 1/0` (true/false): プロバイダーと最後の認証チェックの結果。 Connected は、現時点でインターネットが利用できることを保証するものではありません。
- `Connect(token) → null`: ボットトークンをチェックします。 `ConnectFromFile(path) → null`: UTF-8 トークンをファイルから最大 1024 バイトまで読み取ります。相対パスは、現在のスクリプト フォルダーから計算されます。再接続にはDisconnectが必要です。 Try/Catch でエラーをキャッチできます。
- `Disconnect() → null`: ローカル受信を停止し、トークンとカーソルをクリアします。オブジェクトは再度接続できます。 `Dispose() → null`: オブジェクトを完全に閉じます。
- `SendMessage(text, recipient) → string`: ID がメッセージを受信しました。パラメータ - テキストおよび文字列チャット ID Telegram、チャンネル ID Discord または ID Viber 加入者。長さ制限: それぞれ4096/2000/7000。 Viber JSON ≤30000 バイトも。空白のテキストは禁止されています。 Discord では、全員や役割についてのメンションは作成されません。
- `WatchChannel(channelId) → null`: Discord、現在の最後のメッセージを記憶し、後続のメッセージのみを読み取ります。 `WatchChannel(channelId, afterMessageId) → null`: 指定された文字列 ID の後に始まります。 『0』には歴史が含まれています。オブジェクトあたり最大 32 チャンネル。
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 タイムアウト。範囲 0..20 秒。空の配列は、利用可能なテキスト メッセージがないことを意味します。 Telegram は long ポーリングを使用し、Discord は選択されたチャネルをポーリングし、Viber は Webhook キューを読み取ります。ネットワーク要求には最大 30 秒かかる場合があります。
- 各MessengerMessage: `Id()`、`SenderId()`、`SenderName()`、`ChatId()`、`Text()` → string。チャネルからの Telegram 投稿には SenderId が含まれない場合があります。ボットからの添付ファイル、テキスト以外のイベント、Discord メッセージは返されません。
- `RetryAfter() → int`: サービスを制限した後に待機する秒数。この期間が終了するまで、新しい HTTP-リクエストは実行されません。失敗後の送信は自動的には繰り返されません。サーバーはすでにメッセージを受信して​​いる可能性があります。
- `StartReceiver(localPort, publicHttpsUrl) → int`: Viber のみ。ポート 1..65535、ビジー状態のローカル ポートを返します。パブリック HTTPS アドレスは /viber/ で終わり、事前に元の本文と署名ヘッダーを付けて POST を 127.0.0.1:port/viber/ に転送する必要があります。このメソッドは、Webhook を Viber に登録します。
- 個人アカウントのパスワードではなく、ボット トークンが必要です。既存の Webhook を含む Telegram は削除されずに拒否されます。 Discord にはチャンネルの読み取り/送信権限と、アクセス可能なテキストの MESSAGE_CONTENT が必要です。 Viber は登録ユーザーに送信します。
- Receive は、スタック全体を解析した後でのみカーソルを保存します。 Telegram/Discord はリクエストごとに最大 100 エントリを返します。 call 後続のパケットを再度受信します。第 2 引数 WatchChannel を指定しない Discord は古い話をスキップします。
- Viber はソース本体の HMAC-SHA256 をチェックします。キュー - 100 メッセージ、繰り返される ID は、最後の 2048 配信用に保存されます。オーバーフローにより、サービスによる再試行のために HTTP 503 が与えられます。 Content-Length を持つ HTTPS プロキシが必要です。ローカル入力のチャンク化されたリクエストは拒否されます。
- トークンは、プロファイル、エラー テキスト、引数履歴 Connect には記録されません。デバッガに表示されるスクリプト変数に保存しないようにするには、ConnectFromFile を使用します。トークン ファイルを公開しないでください。
- プロシージャ内にオブジェクトを作成します。同時に 32 を超えてはなりません。使用/破棄すると、より早く解放されます。スクリプトが完了、失敗、または停止すると、そのすべてのメッセンジャー オブジェクトが閉じられます。 Viber レシーバーを閉じても、Webhook はサービスから削除されません。
- これはテキスト インターフェイスです。受信したテキストをコードとして実行したり、ゲーム アカウントを接続したりしません。送信者を信頼するための条件は、スクリプト自体によって設定されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。電報：作業完了後の通知 - ダイレクトスクリプト

**引数と実行の流れ：**

- telegram-token.txt をスクリプトの横に配置し、12345678 をチャット ID に置き換えます。この例では、1 つの通知を送信し、文字列 ID を返します。サーバー応答を受信して​​も、人間による読み取りが確認されるわけではありません。
- 独自のボット設定が必要です。例はローカル テストの回答を使用してテストされます。実際のユーザーには送信されませんでした。

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2。 Discord: 選択したユーザーからのリクエストを停止 - スクリプト機能

**引数と実行の流れ：**

- チャンネルとID を許可する送信者を入力してください。 true は、この小切手が彼からテキスト ストップを受け取ったことを意味します。例自体は動きを止めるものではありません。この結果は、独自のデューティ サイクル条件で使用できます。
- 独自のボット設定が必要です。例はローカル テストの回答を使用してテストされます。実際のユーザーには送信されませんでした。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3。 JSON ファイルから受信機設定をロード - スクリプト クラス

**引数と実行の流れ：**

- System.Text.Json はローカル ポート/publicUrl を読み取ります。トークンは別のローカル ファイルに保存されます。この例では実際のディスパッチは実行されません。任意の受信テキストではなく、信頼できる SenderId がチェックされます。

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
