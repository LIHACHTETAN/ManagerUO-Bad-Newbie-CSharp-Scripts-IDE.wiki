[Українська](API-UO-StopBoat) · [Русский](RU-API-UO-StopBoat) · [English](EN-API-UO-StopBoat) · [Deutsch](DE-API-UO-StopBoat) · [Français](FR-API-UO-StopBoat) · [Italiano](IT-API-UO-StopBoat) · [Español](ES-API-UO-StopBoat) · [繁體中文](ZH-TW-API-UO-StopBoat) · [日本語](JA-API-UO-StopBoat) · [한국어](KO-API-UO-StopBoat)

# UO.StopBoat

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.StopBoat();
```

ボートに動きを止めるよう要求します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ボートに動きを止めるよう要求します。

```csharp
UO.StopBoat();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```
