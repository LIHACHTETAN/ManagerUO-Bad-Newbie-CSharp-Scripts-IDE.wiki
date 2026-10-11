[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

あるワールドポイントから別のワールドポイントへの方向を計算します。キャラクターは動きません。

## 引数

- `Xfrom` — 開始点の X 座標。
- `Yfrom` — 開始点の Y 座標。
- `Xto` — X 割り当て座標。
- `Yto` — Y 割り当て座標。

## 戻り値

int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。

## 動作

- 座標のみを計算します。バッチなし、待機なし、マップ読み込みなし、障害物チェックなし、Z なし、世界地図なし。チームは通行可能なルートを探索するものではなく、目標の達成を保証するものではありません。点は同じ座標系に属している必要があります。障害物を避けると道が長くなる可能性があります。
- 4 つのパラメータすべてが必要です。世界座標 int を文書化された範囲 0..65535 で送信します。 object?署名内の は、商品の ID ではなく、ユニバーサルアダプターを示します。これらのコマンドには、デフォルト値、胸部内の座標、5 番目の Z および 1 つのオブジェクトによるオーバーロードはありません。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接計算 - 直接スクリプト

**引数と実行の流れ：**

- 出発地 (100,100)、目的地 (101,100): X は増加しますが、Y は変化しません。メインは int 2 - 東に戻ります。移動コマンドは呼び出されません。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2。結果を正しくチェックするのはスクリプトの機能です

**引数と実行の流れ：**

- 両方の点が等しい (100,100)。 direct=100 は一致を意味するため、Main は string 「すでにそこにあります」を返します。異なる時点では、別のブランチが機能します。チェックされているのは、true ではなく、100 です。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なスクリプト解析 - スクリプト クラス

**引数と実行の流れ：**

- (20,20) から (19,21) に進む場合、X は減少し、Y は増加します: UO.CalcDir は 5 を返します。 RebuildDirection はこのアルゴリズムのすべての分岐を示し、5 も与えます。メインは「5:5」を返します。 4 つのアシスタント パラメータはすべて同じ座標の意味を持ちます。
- int — 方向コード: 0=北、1=北東、2=東、3=南東、4=南、5=南西、6=西、 7=北西。マッチングポイントは100を与えます。それは bool ではありません。 0 は北を意味し、失敗ではありません。 1 は成功ではなく北東を意味します。 100 をステップコマンドに指示として渡さないでください。
- 元の座標が目的の座標から減算され、差の符号がチェックされます。 Y を減らすと北、X を増やすと東になります。両方の座標が変化する場合、差の大きさに関係なく対角線が選択されます。両方の差がゼロの場合 - 100。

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
