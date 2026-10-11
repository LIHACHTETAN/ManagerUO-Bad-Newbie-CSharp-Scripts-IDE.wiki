[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

2 つのワールド ポイント間のセル単位の距離、つまり X と Y の間の絶対差の最大値を計算します。

## 引数

- `Xfrom` — 開始点の X 座標。
- `Yfrom` — 開始点の Y 座標。
- `Xto` — X 割り当て座標。
- `Yto` — Y 割り当て座標。

## 戻り値

int — セル内の距離。有効な座標では負ではありません。 0 は同じ XY、1 - 1 つのセルを意味します。これは量であり、成功の兆候ではありません。別の比較距離 <= 2 は、bool true または false を返します。距離自体はintのままです。

## 動作

- 座標のみを計算します。バッチなし、待機なし、マップ読み込みなし、障害物チェックなし、Z なし、世界地図なし。チームは通行可能なルートを探索するものではなく、目標の達成を保証するものではありません。点は同じ座標系に属している必要があります。障害物を避けると道が長くなる可能性があります。
- 4 つのパラメータすべてが必要です。世界座標 int を文書化された範囲 0..65535 で送信します。 object?署名内の は、商品の ID ではなく、ユニバーサルアダプターを示します。これらのコマンドには、デフォルト値、胸部内の座標、5 番目の Z および 1 つのオブジェクトによるオーバーロードはありません。
- 式: Max(Abs(Xto-Xfrom)、Abs(Yto-Yfrom))。点を並べ替えても結果は同じになります。これはユークリッド距離、差の合計、障害物を迂回するときの歩数ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接計算 - 直接スクリプト

**引数と実行の流れ：**

- (100,100) ​​から (103,104) まで: 絶対的な差は 3 と 4 で、最大は 4 です。メインは int 4 を返します。
- int — セル内の距離。有効な座標では負ではありません。 0 は同じ XY、1 - 1 つのセルを意味します。これは量であり、成功の兆候ではありません。別の比較距離 <= 2 は、bool true または false を返します。距離自体はintのままです。
- 式: Max(Abs(Xto-Xfrom)、Abs(Yto-Yfrom))。点を並べ替えても結果は同じになります。これはユークリッド距離、差の合計、障害物を迂回するときの歩数ではありません。

```csharp
return UO.Dist(100,100,103,104);
```

### 2。結果を正しくチェックするのはスクリプトの機能です

**引数と実行の流れ：**

- (100,100) ​​から (101,99) までの距離は 1 です。距離 <=2 を個別に比較すると、true=1 が得られます。 Main は「1:1」を返します。最初の単位は距離で、2 番目の単位は比較の論理結果です。
- int — セル内の距離。有効な座標では負ではありません。 0 は同じ XY、1 - 1 つのセルを意味します。これは量であり、成功の兆候ではありません。別の比較距離 <= 2 は、bool true または false を返します。距離自体はintのままです。
- 式: Max(Abs(Xto-Xfrom)、Abs(Yto-Yfrom))。点を並べ替えても結果は同じになります。これはユークリッド距離、差の合計、障害物を迂回するときの歩数ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3。完全なスクリプト解析 - スクリプト クラス

**引数と実行の流れ：**

- UO.Dist は 4 を返します。 RebuildTileDistance は Abs を介して差を計算し、それらを比較して、大きい方を返します。4 も同様です。メインは「4:4」を返します。アシスタントは例で完全に示されており、別のエンジン コマンドではありません。
- int — セル内の距離。有効な座標では負ではありません。 0 は同じ XY、1 - 1 つのセルを意味します。これは量であり、成功の兆候ではありません。別の比較距離 <= 2 は、bool true または false を返します。距離自体はintのままです。
- 式: Max(Abs(Xto-Xfrom)、Abs(Yto-Yfrom))。点を並べ替えても結果は同じになります。これはユークリッド距離、差の合計、障害物を迂回するときの歩数ではありません。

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
