[Українська](API-UO-GetARStatus) · [Русский](RU-API-UO-GetARStatus) · [English](EN-API-UO-GetARStatus) · [Deutsch](DE-API-UO-GetARStatus) · [Français](FR-API-UO-GetARStatus) · [Italiano](IT-API-UO-GetARStatus) · [Español](ES-API-UO-GetARStatus) · [繁體中文](ZH-TW-API-UO-GetARStatus) · [日本語](JA-API-UO-GetARStatus) · [한국어](KO-API-UO-GetARStatus)

# UO.GetARStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetARStatus();
```

現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int 1 — 自動再接続が有効になります。 0 — 無効。

## 動作

- SessionControl.AutoReconnect が優先されます。 SessionControl がない場合は、設定.GlobalSettings.再接続が使用されます。これは設定であり、現在の接続の状態や試行回数ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 読み取りが接続されません。

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

### 2。接続へのマップ - スクリプト関数

**引数と実行の流れ：**

- AR 設定と実際の接続は 2 つの別個の値です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

### 3。 AR がオフの場合の手動接続 - シナリオクラス

**引数と実行の流れ：**

- 自動再接続が無効になっている場合、Connect は手動で許可されます。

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
