[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。

## 引数

- `Xdst` — 目的地の世界座標 X、0..65535。ここはserial やガンプ内の位置ではありません。
- `x` — 目的地の世界座標 X、0..65535。ここはserial やガンプ内の位置ではありません。
- `Ydst` — 目的地のワールド Y 座標、0..65535。
- `y` — 目的地のワールド Y 座標、0..65535。
- `Optimized` - true は斜めのトランジションを許可します。 false は、この互換性のある形式で 4 つの直線方向を残します。これは、MoveXY の Optimized の意味とは異なります。
- `Accuracy` — セル内の X と Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。

## 戻り値

`[x,y,z]` レコードの配列。各フィールドは int です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。空でない配列の場合のみ、ステップ数は ArrayLength(パス)-1 です。空の配列 `[]` は、完全な有効なパスが取得されていないことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。

## 動作

- チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行するには、NewMoveXY/MoveXYZ を使用し、自身の結果を確認します。
- 探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。
- 開いているノードは 4096 まで、ステップは 4096 までです。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。
- クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。
- 検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。
- SetBadLocation はセルを除外し、SetBadObject は適切に読み込まれたワールド オブジェクトの周囲の領域を除外します。リクエスト時のランタイム リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。
- 現在のカード、ソース X/Y/Z およびターゲット Z はキャラクターから取得されます。公差 Z=255。追加のモバイル/静的フィルターや、4 つの引数形式での非公開ドアの許可はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ステップ数を調べる - 直接スクリプト

**引数と実行の流れ：**

- Xdst - 東に 5 セル。 Ydstフォーマー。最適化 = true;精度=0。
- カウントには開始点が含まれます。減算 1 は、空でない配列をチェックした後にのみ実行されます。

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ルート座標の列挙 - スクリプト関数

**引数と実行の流れ：**

- ターゲット1445/1690; Optimized=false は対角線を除外します。 Accuracy=1 は、公差平方内の最も近いセルを解決します。
- ポイント[0]/[1]/[2] - X/Y/Z。 graphic、serial、またはサーフェスタイプではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。個々の移動コマンドの前にパスを確認する - スクリプト クラス

**引数と実行の流れ：**

- 最初のチームはパスのみをカウントします。 2 つ目は、動作を再度確認/実行します (コールバック=0、タイムアウト=5000)。
- 単に行く必要がある場合、予備の GetPathArray はオプションであり、作業が追加されます。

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
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
