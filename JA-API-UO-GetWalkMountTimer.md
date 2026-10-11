[Українська](API-UO-GetWalkMountTimer) · [Русский](RU-API-UO-GetWalkMountTimer) · [English](EN-API-UO-GetWalkMountTimer) · [Deutsch](DE-API-UO-GetWalkMountTimer) · [Français](FR-API-UO-GetWalkMountTimer) · [Italiano](IT-API-UO-GetWalkMountTimer) · [Español](ES-API-UO-GetWalkMountTimer) · [繁體中文](ZH-TW-API-UO-GetWalkMountTimer) · [日本語](JA-API-UO-GetWalkMountTimer) · [한국어](KO-API-UO-GetWalkMountTimer)

# UO.GetWalkMountTimer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetWalkMountTimer();
```

馬に乗って歩く 1 歩の設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。

## 引数

パラメータはありません。

## 戻り値

int から 200 から 2000 まで - ミリ秒単位で設定された間隔。デフォルトは200です。これは回数であり、true/false、ID、および通過したセルの数ではありません。

## 動作

- 設定はライディングモードに適用されます。標準および最小許容値は 200 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。現在の間隔を確認する - 直接スクリプト

**引数と実行の流れ：**

- UO.GetWalkMountTimer() は引数なしで呼び出されます。 delayMs — 馬に乗って歩く間隔。他のモードはここでは測定されません。

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2。短距離ルートに対する遅延の寄与を推定 - シナリオ機能

**引数と実行の流れ：**

- Steps=5 は評価するステップ数であり、コマンド パラメータではありません。乗算では、設定された遅延の寄与のみが得られます。到着時間やルートのタイムアウトを約束するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3。以前に追加された速度低下を削除する - スクリプト クラス

**引数と実行の流れ：**

- 以前は 200 ミリ秒と比較されます。標準間隔が設定され、他の 3 つのモードは保存されます。キャラクターはチャレンジ自体からはどこにも移動しません。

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
