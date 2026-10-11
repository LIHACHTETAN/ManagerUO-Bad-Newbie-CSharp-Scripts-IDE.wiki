[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ActivateHandle();
```

Windows/SDL に現在のクライアント ウィンドウを最前面に表示するよう要求します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。

## 引数

パラメータはありません。

## 戻り値

`void`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

## 動作

- クライアントは、SDL を介してゲーム ビュー ウィンドウを表示します。このコマンドは、ゲーム パケットを送信したり、ワールド内でアクションを実行したりしません。最小化されたウィンドウやウィンドウ システムの制限により、実際のフォーカスが妨げられる場合があります。
- RequireGameView には Client.Game が必要です。 ClassicUO グラフィックス ウィンドウが開いていない場合、ブリッジは InvalidOperationException をスローします。 SDL_RaiseWindow は、既存のウィンドウを上げることを要求します。フォーカスに関する決定はウィンドウ システムに委ねられます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。クライアント ウィンドウを最前面に表示するように要求します。 - 直接スクリプト

**引数と実行の流れ：**

- クライアント ウィンドウを最前面に表示するように要求します。

```csharp
UO.ActivateHandle();
```

### 2。ゲームに接続する前にウィンドウのフォーカスを要求しないでください。 - スクリプト機能

**引数と実行の流れ：**

- ゲームに接続する前にウィンドウのフォーカスを要求しないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。ウィンドウ アクションを再利用可能なプロシージャにラップします。 - スクリプトクラス

**引数と実行の流れ：**

- ウィンドウ アクションを再利用可能なプロシージャにラップします。
- 補助プロシージャを通じてリクエストを実行します。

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```
