[Українська](API-UO-GetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-GetPauseScriptOnDisconnectStatus)

# UO.GetPauseScriptOnDisconnectStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。

## 引数

パラメータはありません。

## 戻り値

int 1 — PauseScriptsOnDisconnect が有効。 0 - 無効。

## 動作

- 個々のスクリプトの現在の一時停止ではなく、マネージャー フラグを読み取ります。通話自体は一時停止または一時停止解除されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- この値はマネージャーの設定を表します。

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

### 2。別途接続確認 - スクリプト機能

**引数と実行の流れ：**

- 構成フラグと接続は独立して読み取られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

### 3。値の保存 - スクリプト クラス

**引数と実行の流れ：**

- 変数には、読み取り時の設定のスナップショットが含まれています。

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
