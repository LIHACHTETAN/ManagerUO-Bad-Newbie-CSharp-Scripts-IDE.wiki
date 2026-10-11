[Українська](API-UO-GlobalChatChannelsList) · [Русский](RU-API-UO-GlobalChatChannelsList) · [English](EN-API-UO-GlobalChatChannelsList) · [Deutsch](DE-API-UO-GlobalChatChannelsList) · [Français](FR-API-UO-GlobalChatChannelsList) · [Italiano](IT-API-UO-GlobalChatChannelsList) · [Español](ES-API-UO-GlobalChatChannelsList) · [繁體中文](ZH-TW-API-UO-GlobalChatChannelsList) · [日本語](JA-API-UO-GlobalChatChannelsList) · [한국어](KO-API-UO-GlobalChatChannelsList)

# UO.GlobalChatChannelsList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

## 引数

パラメータはありません。

## 戻り値

名前でソートされたチャンネル名の文字列の配列。空のローカル テーブルは空の配列を生成します。

## 動作

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
