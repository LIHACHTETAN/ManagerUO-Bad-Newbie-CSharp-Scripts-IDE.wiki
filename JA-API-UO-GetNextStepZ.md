[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

指定された方向の次のステップの推定高さを計算します。

## 引数

- `CurrX` — 初期ワールド X、通常は UO.GetX()。
- `CurrY` — 初期ワールド Y、通常は UO.GetY()。
- `DestX` — X の目的地。特定のステップを確認するには、隣接するセルを通過します。
- `DestY` — Y の宛先。 DestX と組み合わせて、完全なルートではなく 1 つのステップの方向を設定します。
- `WorldNum` — カード/ファセット番号。 UO.WorldNum() を使用してください。現在ロードされているカードのみが読み取られます。
- `CurrZ` — 初期の高さ Z、通常は UO.GetZ();幾何学的計算では、範囲 -128..127 が使用されます。

## 戻り値

int — 次のステップの計算された Z。 0 と負の数値は有効な高さです。キャラクターまたは他のカード0が無効化された場合。このメソッドは、チェックが失敗した場合でも、チェックの Z コンポーネントを返します。番号自体は通過を確認するものではありません。フラグと高さを合わせて指定するには、IsWorldCellPassable を使用し、[0]/[1] を読み取ります。

## 動作

- このコマンドはローカル マップを読み取りますが、移動やターゲットをトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、旗、装備レイヤーはそれぞれ意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。
- 計算は一歩も進まず、ドアも開きません。ローカルのジオメトリをチェックします。サーバーが実際の動きを拒否する可能性があります。ブリッジが Z を返さない場合は、CurrZ が使用されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。東側の階段の推定高さを調べる - 直接スクリプト

**引数と実行の流れ：**

- 6 つのパラメータ: 元の X/Y、隣接する X/Y、マップおよび元の Z。 nextZ - 高さ、true/false ではありません。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2。真の高度からの分離旅行 0 - スクリプト関数

**引数と実行の流れ：**

- 通話は、既知の接続がある場合にのみ行われます。チェックと読み取りの間に接続が失われる可能性があります。 Z=0 はまだ成功コードではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。現在の高さから次のステップを確認する - スクリプトクラス

**引数と実行の流れ：**

- ソースセルとターゲットセルの座標は別々に送信されます。結果は、障害物があっても期待どおりの高さになります。パスフラグは別途IsWorldCellPassableを与えます。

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
