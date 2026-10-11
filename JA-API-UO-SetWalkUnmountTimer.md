[Українська](API-UO-SetWalkUnmountTimer) · [Русский](RU-API-UO-SetWalkUnmountTimer) · [English](EN-API-UO-SetWalkUnmountTimer) · [Deutsch](DE-API-UO-SetWalkUnmountTimer) · [Français](FR-API-UO-SetWalkUnmountTimer) · [Italiano](IT-API-UO-SetWalkUnmountTimer) · [Español](ES-API-UO-SetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-SetWalkUnmountTimer) · [日本語](JA-API-UO-SetWalkUnmountTimer) · [한국어](KO-API-UO-SetWalkUnmountTimer)

# UO.SetWalkUnmountTimer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

歩行ステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。

## 引数

- `Value` — 必要な整数のミリ秒。範囲 400..2000; 0 や負の値を含む小さな値は 400 まで増加し、大きな値は 2000 まで減少します。

## 戻り値

void - 値がありません。別回線でお電話ください。適用された間隔を読み取るには、UO.GetWalkUnmountTimer() を使用します。これはサーバーによるステップの確認ではありません。

## 動作

- この設定は歩行モードに適用されます。標準および最小許容値は 400 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。標準テンポに戻す - 直接スクリプト

**引数と実行の流れ：**

- 値=400 — ミリ秒。この呼び出しはその後の移動を設定しますが、ルートは開始されません。

```csharp
UO.SetWalkUnmountTimer(400);
```

### 2。 1 つのモーション リクエストを一時的に遅くする - スクリプト機能

**引数と実行の流れ：**

- 値=500 は、標準間隔に 100 ミリ秒を追加します。この変更は歩行にのみ適用されます。たとえば、自由な方向を選択します。
- UO.Step は Direction=2 および Running=false を取得します。コード 7 は方向転換のみを意味します。他のコードはtrue/falseではありません。 `finally` は、通常のシャットダウンまたはエラー処理時に以前の設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。値が低すぎる場合の保護をチェックする - スクリプト クラス

**引数と実行の流れ：**

- 適用後の値=1は400と等しくなります。この例では文字は移動せず、元の間隔に戻します。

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```
