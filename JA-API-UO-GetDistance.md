[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

最大の X/Y 差に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。

## 引数

- `id` — 1 つの引数: serial またはロードされたオブジェクトのエイリアス、取得したい距離。
- `ObjID` — 1 つの引数: serial またはロードされたオブジェクトのエイリアス、取得したい距離。
- `x` — 2 つの引数: 世界の目的地。始まりはGetX(self)、GetY(self)です。
- `y` — 2 つの引数: 世界の目的地。始まりはGetX(self)、GetY(self)です。
- `id1` - 3 つの引数形式 - serial/座標が原点となるオブジェクトのエイリアス。
- `x1` — 4 つの引数形式での原点の座標。このフォームにはオブジェクトは必要ありません。
- `y1` — 4 つの引数形式での原点の座標。このフォームにはオブジェクトは必要ありません。
- `x2` — 3 つまたは 4 つの引数を持つフォームでは、終了座標。 2 番目のオブジェクトの serial と混同しないでください。
- `y2` — 3 つまたは 4 つの引数を持つフォームでは、終了座標。 2 番目のオブジェクトの serial と混同しないでください。

## 戻り値

int - max(abs(x2-x1), abs(y2-y1)): 隣接するセルまでの水平、垂直、対角線には距離 1 があります。高さ Z と障害物は考慮されません。未知の serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0) が使用されるため、最初に Exists(id1) を確認します。

## 動作

- 単一オブジェクト フォームでは、現在の World.RangeSize 範囲の中心と、移動するMob のステップ キューの最後の位置が使用されます。移動中はGetX/GetYによる計算結果と異なる場合があります。
- 座標フォームは渡された数値を使用して機能します。ゲーム座標の場合、範囲 0..65535 を使用します。極端な int 値と差分のオーバーフローはサポートされていない座標です。
- チームは目標が達成可能であることを約束しません。移動するには、MoveXY/NewMoveXY を実行し、その結果を確認する必要があります。壁があると実際のパスが長くなる可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Check range to target - direct script

**引数と実行の流れ：**

- ターゲットは type ではなく serial です。 Exists チェックは、未知のオブジェクトのゼロが近くのターゲットと間違われるのを防ぎます。
- distance<=2 は X/Y 範囲をチェックします。視認性と通過性は個別にチェックされます。

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 2点間の距離 - スクリプト関数

**引数と実行の流れ：**

- x1=100、y1=200、x2=103、y2=204。違いは3と4です。
- 結果は、7 ではなく、ユークリッド 5 ではなく、4 です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3。オブジェクトとキャラクターから開始 - スクリプト クラス

**引数と実行の流れ：**

- 2 つの x/y 引数は、self の現在位置を使用します。 3 つの引数 id1/x2/y2 を使用すると、開始オブジェクトを明示的に指定できます。
- 一定の位置では、両方の量は 3 に等しくなります。座標はマップの境界内にとどまる必要があります。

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
