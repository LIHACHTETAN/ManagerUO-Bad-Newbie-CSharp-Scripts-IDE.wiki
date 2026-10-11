[Українська](API-UO-GlobalChatActiveChannel) · [Русский](RU-API-UO-GlobalChatActiveChannel) · [English](EN-API-UO-GlobalChatActiveChannel) · [Deutsch](DE-API-UO-GlobalChatActiveChannel) · [Français](FR-API-UO-GlobalChatActiveChannel) · [Italiano](IT-API-UO-GlobalChatActiveChannel) · [Español](ES-API-UO-GlobalChatActiveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatActiveChannel) · [日本語](JA-API-UO-GlobalChatActiveChannel) · [한국어](KO-API-UO-GlobalChatActiveChannel)

# UO.GlobalChatActiveChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GlobalChatActiveChannel();
```

ChatManager.CurrentChannelName を読み取ります。

## 引数

パラメータはありません。

## 戻り値

string - CurrentChannelName、またはチャンネルが選択されていない場合は空の行。

## 動作

- ChatManager.CurrentChannelName を読み取ります。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ChatManager.CurrentChannelName を読み取ります。

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ChatManager.CurrentChannelName を読み取ります。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
