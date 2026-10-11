[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Disconnect();
```

現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- 自動再接続がオフになっている場合、BeginScriptControlledDisconnect は、後の UO.Connect のために電話をかける作業者を保存します。マネージャーセッションはRequestDisconnectを受け取ります。
- スタンドアロン クライアントは Socket.Disconnect と PrepareForReconnect を呼び出します。グローバル再接続が有効になっている場合、保存されたシーンの遷移が明示的にスケジュールされます。 LoginScene ではポップアップをクリアし、Main に戻ります。
- void を返しても、再接続の結果は報告されません。接続ステータスは個別に読み取られます。自動再接続設定により、新しいログインを開始できます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。セッションの切断 - 直接スクリプト

**引数と実行の流れ：**

- このコマンドは、アクティブなトランスポートとインストールされているトランスポートの両方をキャンセルします。

```csharp
UO.Disconnect();
```

### 2。明示的再接続 - スクリプト関数

**引数と実行の流れ：**

- AR をオフにすると、発信者は Connect に自分自身を接続できます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。接続されたセッションのみを無効にする - スクリプト クラス

**引数と実行の流れ：**

- この条件では、現在のセッションのローカル フラグが使用されます。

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
