[Українська](API-UO-MoverStop) · [Русский](RU-API-UO-MoverStop) · [English](EN-API-UO-MoverStop) · [Deutsch](DE-API-UO-MoverStop) · [Français](FR-API-UO-MoverStop) · [Italiano](IT-API-UO-MoverStop) · [Español](ES-API-UO-MoverStop) · [繁體中文](ZH-TW-API-UO-MoverStop) · [日本語](JA-API-UO-MoverStop) · [한국어](KO-API-UO-MoverStop)

# UO.MoverStop

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MoverStop();
```

パスファインダーの自動ルートを停止します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- ローカル自動移動を削除します。すでに送信されたステップとサーバーの確認は取り消されません。
- これは TerminateAll ではありません: 残りのスクリプト行と他のプロシージャの実行は続行されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ルートの削除 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- コマンドは成功コードを返しません。

```csharp
UO.MoverStop();
```

### 2。ルートがアクティブな場合のみ停止 - スクリプト関数

**引数と実行の流れ：**

- Move() は自動移動を読み取ります。
- Print — ローカル スクリプト メッセージ。サーバーの確認ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。動きを止めて位置を確認 - スクリプトクラス

**引数と実行の流れ：**

- UO.Wait=100 ミリ秒により、クライアントは次のイベントを処理できます。
- 停止後、座標は個別に読み取られます。この遅延によって、すべてのネットワーク確認応答が受信されることが保証されるわけではありません。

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
