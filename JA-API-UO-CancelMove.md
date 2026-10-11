[Українська](API-UO-CancelMove) · [Русский](RU-API-UO-CancelMove) · [English](EN-API-UO-CancelMove) · [Deutsch](DE-API-UO-CancelMove) · [Français](FR-API-UO-CancelMove) · [Italiano](IT-API-UO-CancelMove) · [Español](ES-API-UO-CancelMove) · [繁體中文](ZH-TW-API-UO-CancelMove) · [日本語](JA-API-UO-CancelMove) · [한국어](KO-API-UO-CancelMove)

# UO.CancelMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CancelMove();
```

MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- MoveOff を呼び出し、ランタイム/マネージャーを MoveEnabled=false 状態にします。再び移動可能にするには、MoveOn が必要です。このコマンドは、すでに送信されたステップをロールバックしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。動きを拒否 - 直接スクリプト

**引数と実行の流れ：**

- 次のモーション コマンドは、オフになっている解像度を考慮します。

```csharp
UO.CancelMove();
```

### 2。再度移動を許可 - スクリプト機能

**引数と実行の流れ：**

- MoveOn は解像度を明示的に復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

### 3。接続なし時の保護停止 - スクリプト クラス

**引数と実行の流れ：**

- 接続の切断は、後続のステップを禁止する条件として使用されます。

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
