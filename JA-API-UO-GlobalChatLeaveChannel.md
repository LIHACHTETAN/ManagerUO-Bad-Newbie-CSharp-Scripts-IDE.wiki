[Українська](API-UO-GlobalChatLeaveChannel) · [Русский](RU-API-UO-GlobalChatLeaveChannel) · [English](EN-API-UO-GlobalChatLeaveChannel) · [Deutsch](DE-API-UO-GlobalChatLeaveChannel) · [Français](FR-API-UO-GlobalChatLeaveChannel) · [Italiano](IT-API-UO-GlobalChatLeaveChannel) · [Español](ES-API-UO-GlobalChatLeaveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatLeaveChannel) · [日本語](JA-API-UO-GlobalChatLeaveChannel) · [한국어](KO-API-UO-GlobalChatLeaveChannel)

# UO.GlobalChatLeaveChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.GlobalChatLeaveChannel();
```

グローバル チャット チャネルからの退出を要求します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グローバル チャット チャネルからの退出を要求します。

```csharp
UO.GlobalChatLeaveChannel();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```
