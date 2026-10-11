[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

## 引数

- `minX` — 長方形の最初の X 境界線が含まれます。 0…65535。
- `minY` — 長方形の最初の Y 境界線が含まれます。 0…65535。
- `maxX` — 2 番目に含まれる境界 X; 2 つの X のうち小さい方/大きい方が自動的に選択されます。
- `maxY` — 2 番目に含まれる境界 Y; 2 つの Y のうち小さい方/大きい方が自動的に選択されます。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

## 戻り値

レコードの配列。各 result[i] 要素の形式は次のとおりです。

1 つのレコードの 11 フィールドの配列。インデックスは 0 で始まります:

- `[0] kind` — string: 「ランド」、「静的」、または「object」。
- `[1] serial` - int: serial 動的アイテム。陸上/静的の場合は 0 です。
- `[2] graphic` - int: type グラフィックス。
- `[3] x`、`[4] y` - int: セルの世界座標。
- `[5] z` - int: ワールドのベースの高さ。
- `[6] hue` - int: 地面 0 に近い色。
- `[7] flags` - int: タイルデータ フラグの下位 32 ビット。
- `[8] name` - string: タイルデータからの名前。
- `[9] layer` - int: タイルデータからの機器のレイヤー、地面 0 の近く。静的インデックスではありません。
- `[10] height` - int: タイルデータからの高さ graphic、地面 0 付近。座標Zではありません。

ArrayLength(結果) - セルの数やルート ステップの数ではなく、レコードの数です。結果は空になる可能性があります。 1 つの x/y には、異なる Z を持つ複数のエントリを含めることができます。エントリ "object" には serial があります。エントリ「static」には使用可能な serial がありません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。
- 静的部分は GetStaticTiles を使用します。現在の選択にはマルチ/アイテムも含まれます。ワールド アイテムは、さらに「object」と serial として表示される場合があります。各エントリを一意の項目として扱わないでください。
- GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0…65535 / 0…255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。レコードのカウントとリスト - 直接スクリプト

**引数と実行の流れ：**

- GetWorldCell は 1 つのセルを読み取ります。この例の GetWorldTilesArray は、境界線が有効になっている正方形 3×3 を読み取ります。
- cell[i] は入れ子になった配列です。タイル[0] - カテゴリ、[2] - graphic、[5] - Z。

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。項目 serial を持つエントリのみを表示 - スクリプト関数

**引数と実行の流れ：**

- 領域はコンテナではなく座標によって選択されます。
- kind="object" チェックは、シリアル項目をグランド/静的項目から分離します。 [1]にはserialが含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。文字の高さでレコードを選択 - スクリプト クラス

**引数と実行の流れ：**

- tile[5] と GetZ() は同じワールド高さ単位で比較されます。
- 等価 Z はベースをフィルタリングしますが、フロア全体の通過可能性や一致を意味するものではありません。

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
