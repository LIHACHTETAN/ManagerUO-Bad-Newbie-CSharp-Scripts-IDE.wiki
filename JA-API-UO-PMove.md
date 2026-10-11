[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

30 秒の制限付きで、個別のキーステップを介した X/Y への互換性のある移動コマンド。

## 引数

- `targetX` — ターゲットワールド X。
- `x` — ターゲットワールド X。
- `targetY` — ターゲットワールド Y。
- `y` — ターゲットワールド Y。
- `z` — 互換性のある 3 番目の引数は受け入れられますが、無視されます。高さを制御するには、MoveXYZ を使用します。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- これは、迂回路を完全に探索することなく、試行間に 75 ミリ秒の一時停止を挟んでターゲットに向かう単純な動きです。障害物のある新しいシナリオの場合は、NewMoveXY を使用します。
- 30 秒以内に正確な X/Y に到達しない場合、メッセージが表示されます。結果 void からは成功を得ることができません。座標を比較します。
- MoveOff はこのコマンドの主要なステップを無効にし、MoveOn は再び有効にします。 PMove はモーションをオフにしても、制限まで待つことができます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。次のセルを渡す - 直接スクリプト

**引数と実行の流れ：**

- x/y は宛先を指定します。 MoveOn は主要なステップを有効にします。
- PMove は数値を返しません。位置は個別に読み取られます。

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

### 2。座標による結果の確認 - スクリプト関数

**引数と実行の流れ：**

- 1445/1690 をアクセス可能なポイントに置き換えます。
- チェックでは両方の座標が比較されます。ユニットはUO.PMove(...)の場合には適していません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。第三引数と互換性のある形式はスクリプトクラスです

**引数と実行の流れ：**

- X/Y は現在のものと一致するため、移動する必要はありません。
- z=20 は無視され、最上階には上がりません。このためには、実際の階段ポイントを備えた MoveXYZ が必要です。

## 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```
