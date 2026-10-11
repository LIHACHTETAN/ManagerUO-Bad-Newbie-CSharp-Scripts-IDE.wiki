[Українська](API-UO-GlobalChatJoinChannel) · [Русский](RU-API-UO-GlobalChatJoinChannel) · [English](EN-API-UO-GlobalChatJoinChannel) · [Deutsch](DE-API-UO-GlobalChatJoinChannel) · [Français](FR-API-UO-GlobalChatJoinChannel) · [Italiano](IT-API-UO-GlobalChatJoinChannel) · [Español](ES-API-UO-GlobalChatJoinChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatJoinChannel) · [日本語](JA-API-UO-GlobalChatJoinChannel) · [한국어](KO-API-UO-GlobalChatJoinChannel)

# UO.GlobalChatJoinChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

グローバル チャット チャネルへの参加を要求します。

## 引数

- `ChName` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 指定されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と参入許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グローバル チャット チャネルへの参加を要求します。

```csharp
UO.GlobalChatJoinChannel("General");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 指定されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と参入許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
