[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

選択したセルの地上 1 レコードの拡張レコードを返します。

## 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。
- `index` — 結果 GetStaticTiles のレコードのシーケンス番号 (0 で始まる)。これは graphic ではなく、Z ではなく、また機器の層でもありません。 3 引数の形式では、インデックスが 3 番目になります。 4 の形式で、引数は 3 番目にマップされ、4 番目にインデックスが付けられます。

## 戻り値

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

空の配列 `[]` は、エントリがない、またはアクセスできないカード/セルを意味します。 GetStaticTileAt の場合、負のインデックスまたは大きすぎるインデックスは `[]` も生成します。インデックス オーバーフローでは、他の人のエントリは選択されません。

## 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 type、Z とレイヤーを個別に読み取る - 直接スクリプト

**引数と実行の流れ：**

- x/y — 文字の位置。カードが下げられ、自動的に選択されます。 GetStaticTileAtの場合、index=0は最初のエントリを意味します。
- フィールド [2]、[5]、[9] は異なる意味を持っています。 11 の長さを確認した後、すべて読み取り専用になります。

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。名前と身長を取得 graphic - スクリプト関数

**引数と実行の流れ：**

- 同じ座標が使用されます。 GetStaticTileAt はインデックス=0 を読み取ります。
- tile[8] は名前文字列、tile[10] は Z ベースではなく、タイルデータからの高さの寸法です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 typeと座標によるターゲットの準備 - シナリオクラス

**引数と実行の流れ：**

- WaitTargetTile は、2…5 フィールドから graphic、x、y、z を受け取ります。
- これは次のターゲットへの準備にすぎません。この例では、ツールや呪文はトリガーされません。静的な値の serial=0 をアイテムの ID として渡すことはできません。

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
